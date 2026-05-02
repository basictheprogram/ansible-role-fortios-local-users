# Project Context — ansible-role-fortios-local-users

This file is the project brief for Claude. Upload it as project knowledge
when creating this project in Claude (claude.ai → Projects → New Project →
Add Knowledge).

---

## What This Project Is

An Ansible role that bulk-creates local users on a FortiGate firewall and
adds them all to a user group. It is device-agnostic and credential-agnostic
— all site-specific values (FortiGate IPs, real usernames, real passwords,
group names) live in inventory, `group_vars`, `host_vars`, and
Ansible Vault, never in the role itself.

---

## Source of truth

This `CLAUDE.md` is the authoritative spec for the role. Read it before
making any non-trivial change. Variable names, schemas, file layout, key
design decisions, and commit conventions live here.

If something in the code disagrees with this file, this file is right
unless explicitly told otherwise — flag the discrepancy and ask before
"fixing" the design to match the code.

---

## Technology Stack

| Layer | Choice | Notes |
|---|---|---|
| Ansible collection | `fortinet.fortios` ≥ 2.3.0 | Official Fortinet collection — one build covers FortiOS 6.0–7.6 |
| Connection method | `httpapi` | Required by the collection |
| Auth options | username/password OR access token (`ansible_httpapi_session_key`) | Both are wired up in the inventory |
| Secret management | `ansible-vault` | `vars/main.yml` holds all passwords — encrypt before committing |
| Ansible minimum | 2.20 | Matches `meta/main.yml` and the realtime org standard |

---

## Role File Structure

```
ansible-role-fortios-local-users/
  ansible.cfg             # Local dev config — sets roles_path = ./roles
  roles/fortios_local_users -> ..   # Self-symlink so playbook.yml resolves
                                    # the role under its meta/main.yml name
  tasks/main.yml          # Imports preflight, then user loop, member list builder, group task
  tasks/preflight.yml     # Runtime assertions over local_users + role-level vars
  defaults/main.yml       # local_users list, group name, vdom, no_log flag
  vars/main.yml           # Vault-encrypted passwords (CHANGEME placeholders now)
  meta/main.yml           # Galaxy metadata (author, license, tags)
  playbook.yml            # Ready-to-run example playbook
  inventory/hosts.yml     # Example inventory — fill in real IPs and credentials
  requirements.yml        # ansible-galaxy collection install shortcut
  README.md               # Full usage documentation
  CLAUDE.md               # This file
```

### Why ansible.cfg + roles/ self-symlink?

The git repo is named `ansible-role-fortios-local-users` (Galaxy's
naming convention for standalone-role repos), but the role itself is
named `fortios_local_users` per `meta/main.yml`. When `playbook.yml`
references `roles: [fortios_local_users]`, Ansible searches its
`roles_path` for a directory of that *exact* name.

The fix is the canonical Ansible-community pattern:

* `ansible.cfg` sets `roles_path = ./roles`
* `roles/fortios_local_users` is a symlink to `..` (the role itself)

Now Ansible (and ansible-lint's `syntax-check`) can resolve the role
locally. Consumers installing this role from Galaxy or git into their
own playbook repo don't need any of this — their own `ansible.cfg`
controls *their* search path.

---

## Conventions

* **Commits**: follow the "Git commit message constraints" section below
  exactly. Conventional Commits, imperative mood, bodies wrapped at 72,
  asterisk bullets.
* **Lint**: when present, `.ansible-lint`, `.yamllint`, and
  `.pre-commit-config.yaml` define the rules. Run `pre-commit run
  --all-files` before declaring work done.
* **Secrets**: never write a credential into a tracked file. Real
  passwords live in `vars/main.yml` encrypted with Ansible Vault and
  are referenced from `defaults/main.yml` via `vault_*` variables.
  Use `no_log: true` (or the `fortios_no_log` default) on any task that
  touches a password.
* **Modules**: prefer FQCNs (`fortinet.fortios.fortios_user_local`,
  `fortinet.fortios.fortios_user_group`, `ansible.builtin.set_fact`).
* **Idempotency**: every task must be safe to re-run. Both
  `fortios_user_local` and `fortios_user_group` are idempotent by
  design — never wrap them in logic that breaks that.
* **Site-specific values**: FortiGate hostnames, IP addresses, VDOM
  names, real usernames, and group names must never be hard-coded in
  the role. They belong exclusively in `host_vars`, `group_vars`,
  inventory, or vault.

---

## Settled decisions — don't re-litigate

These are locked. Don't propose alternatives unless the human raises
them:

* **Member list is built with a `set_fact` accumulator, not a filter.**
  `community.general.dict_kv` and `json_query` both work but require
  extra collections or the `jmespath` Python package. The current
  approach uses a plain Jinja2 loop via `set_fact` — zero extra
  dependencies.

  ```yaml
  - name: Build group member list from local_users
    ansible.builtin.set_fact:
      _fortios_group_members: "{{ _fortios_group_members | default([]) + [{'name': item.name}] }}"
    loop: "{{ local_users }}"
  ```

* **Group membership is replace-mode (desired state).** Passing a full
  `member` list to `fortios_user_group` *replaces* current members.
  This is intentional — the group will always contain exactly the
  users in `local_users`. If additive behaviour is ever needed,
  switch to `member_state: present` with `member_path: member:name`.

* **`no_log` is on by default.** `fortios_no_log: true` in
  `defaults/main.yml` prevents passwords from appearing in Ansible
  output. Flip to `false` only during local debugging.

* **Single source of truth for users.** Both the user-creation loop
  and the group membership list are driven by the same `local_users`
  variable in `defaults/main.yml`. Never duplicate the user list.

* **Auth method is the consumer's choice.** The inventory wires up
  both username/password and access-token auth. The role itself is
  agnostic — don't add code that assumes one or the other.

---

## Key Modules

### `fortinet.fortios.fortios_user_local`
Creates/manages local users. Key params used:
- `name`, `passwd`, `status` (`enable`/`disable`), `type: password`
- `email_to`, `two_factor`, `authtimeout`, `passwd_policy`
- Idempotent — safe to re-run.

### `fortinet.fortios.fortios_user_group`
Creates/manages user groups. Key params used:
- `name`, `group_type: firewall`
- `member` — list of `{name: username}` dicts
- Idempotent — safe to re-run.

---

## Variables Reference

### `defaults/main.yml` (override freely)

| Variable | Default | Description |
|---|---|---|
| `fortios_vdom` | `"root"` | VDOM to target |
| `fortios_no_log` | `true` | Hide task output |
| `local_users_group_name` | `"ansible-local-users"` | FortiGate group name |
| `local_users` | Example list | List of user dicts — see format below |

### `local_users` entry format

```yaml
- name: "username"                        # required
  passwd: "{{ vault_username_passwd }}"   # required — always vault-reference
  status: "enable"                        # optional (default: enable)
  email_to: "user@example.com"            # optional
  two_factor: "disable"                   # optional (default: disable)
  authtimeout: 0                          # optional (default: 0 = global)
  passwd_policy: ""                       # optional (default: none)
```

### `vars/main.yml` (vault-encrypt this file)

```yaml
vault_alice_passwd: "real_password_here"
vault_bob_passwd:   "real_password_here"
# Add one entry per user, matching the vault reference in defaults/main.yml
```

---

## First-Time Setup Checklist

1. **Install the collection:**
   ```bash
   ansible-galaxy collection install -r requirements.yml
   ```

2. **Edit `defaults/main.yml`** — replace the example `local_users` list
   with real usernames and vault references.

3. **Edit `vars/main.yml`** — replace `CHANGEME_*` placeholders with
   real passwords, then encrypt:
   ```bash
   ansible-vault encrypt vars/main.yml
   ```

4. **Edit `inventory/hosts.yml`** — set the real FortiGate IP and
   choose auth method (password vs. token).

5. **Run the playbook:**
   ```bash
   ansible-playbook playbook.yml -i inventory/hosts.yml --ask-vault-pass
   ```

---

## Testing locally

* `pre-commit run --all-files` — fast lint/format pass when configured.
  Run before every commit.
* `ansible-playbook playbook.yml -i inventory/hosts.yml --check
  --diff --ask-vault-pass` — dry run against the target FortiGate.
  Both modules support check mode.
* `ansible-playbook playbook.yml -i inventory/hosts.yml --ask-vault-pass`
  — full apply. Re-run immediately to verify idempotency (second run
  must report zero changes).

---

## Known Gotchas

* **Collection/firmware version mismatch** — Ansible warns but usually
  succeeds. Keep `fortinet.fortios` collection updated to match
  FortiOS firmware.
* **`ansible_httpapi_validate_certs: false`** — acceptable for
  self-signed certs in a lab. Use a real cert in production and flip
  this to `true`.
* **Adding users to an existing group without removing current members**
  — current implementation replaces membership. Use `member_state:
  present` + `member_path: member:name` if additive mode is needed.

---

## Working with the consumer side

This role is intended to be consumed from the user's playbooks repo.
Inventory layout, `group_vars`, and `host_vars` structure live in that
repo, not here. When the human asks about consumer-side changes, ask
which inventory repo to operate on — it's not in this directory tree.

---

## Git commit message constraints

You are an expert DevOps engineer and professional git commit message
writer. Your task is to generate a high-quality git commit message
based on the currently staged changes in the
`ansible-role-fortios-local-users` repository.

### Step 1 — Retrieve Changes

Run:

git diff --cached

Analyze the full staged diff. This is the **single source of truth**
for what will be committed.

### Step 2 — Understand the Change

Determine:

* The **primary purpose** of the change
* The **type of change** (feature, bug fix, refactor, etc.)
* The **most relevant scope** within the role
* Whether the change introduces a **breaking change** for role consumers
* Whether multiple changes should be summarized together

Pay special attention to:

* Changes to `defaults/main.yml` — these define the role's public interface
* Changes to public task names and tags — consumers may pin to them
* Changes to the `local_users` schema — a new optional key is additive,
  but a renamed or removed key breaks every consumer's variable file
* Changes to `meta/main.yml` (galaxy metadata, control-node platforms,
  minimum Ansible version)
* Changes to the supported-FortiOS-firmware list in `README.md` —
  treat this as the role's documented compatibility surface
* Changes to the inventory example (`inventory/hosts.yml`) that affect
  the documented auth methods (password vs. access token)

If multiple files are modified, identify the **dominant intent**
rather than listing every file.

### Step 3 — Select Commit Type

Use Conventional Commits:

* feat — new task, variable, schema key, or capability
* fix — bug fix or idempotency correction
* docs — README, role metadata documentation, inline comments,
  this CLAUDE.md
* style — YAML formatting, whitespace, ansible-lint cleanup
* refactor — restructure tasks/templates without behavior change
* perf — performance improvement (e.g., reduced API calls, fewer loops)
* test — playbook check-mode scenarios, lint config, CI tests
* chore — galaxy metadata, dependencies, tooling
* ci — GitHub Actions, GitLab CI, pre-commit hooks

### Step 4 — Determine Scope

Infer a scope from the role layout or FortiOS subsystem.

Common Ansible role scopes:

* tasks
* defaults
* vars
* meta
* inventory
* playbook
* requirements

Common FortiOS / role-feature scopes:

* user-local
* user-group
* vault
* httpapi
* vdom
* two-factor
* passwd-policy
* auth

Only include a scope when it adds clarity. Prefer the FortiOS-feature
scope for feature-driven changes (e.g., `feat(user-local): ...`,
`feat(two-factor): ...`) and the role-layout scope for structural
changes (e.g., `refactor(tasks): ...`, `chore(meta): ...`).

### Step 5 — Write the Commit Message

Format exactly as:

<type>[optional scope]: <short summary (<=50 chars)>

<body wrapped at 72 characters>

[optional footer(s)]

#### Subject Line Rules

* Use **imperative mood** ("Add", "Fix", "Update", "Remove")
* Maximum **50 characters**
* Describe the **result**, not the implementation
* Prefer FortiOS or Ansible terminology over generic phrasing
  (e.g., "Add fortitoken two-factor support", not "Add new option")

#### Body Rules

The body is **required**.

Explain **why the change was made**, focusing on:

* What FortiGate deployment scenario or upstream `fortinet.fortios`
  behavior motivated it
* What downstream role consumers need to know to upgrade safely
* Any FortiOS, `fortinet.fortios` collection, or Ansible version
  constraints involved

When helpful, summarize key changes using bullet points.

#### Bullet Rules

* Use `*` (asterisk) for all bullets
* Do NOT use `-` or `•`
* Nested bullets must be indented with two spaces
* Do not use Markdown formatting of any kind

Example:

* Add two_factor key to local_users schema
* Wire fortitoken option into fortios_user_local task
  * Defaults to "disable" to preserve existing behavior

#### Ansible-Specific Expectations

* Call out new, renamed, or removed default variables — these are
  part of the role's public interface
* Note when public task names or tag names change
* Mention idempotency improvements when relevant
* Reference supported FortiOS firmware versions when adding
  version-specific behavior
* Flag changes to `meta/main.yml` (galaxy metadata, collection
  dependencies, minimum Ansible version, supported platforms)

#### FortiOS-Specific Expectations

* Distinguish between changes that touch
  `fortinet.fortios.fortios_user_local` (per-user attributes) vs.
  `fortinet.fortios.fortios_user_group` (group membership / type)
* Note when behavior depends on a specific FortiOS firmware version
  (e.g., a new password-policy field introduced in 7.x)
* Call out any change to the user-list / group-membership
  relationship — this role's group is in *replace mode* by design,
  and any move toward additive mode is a breaking change
* Highlight changes to `no_log` defaults or VDOM defaults — both
  affect every task run
* Note changes to the documented auth method (password vs. access
  token) in the example inventory

---

### Breaking Changes

A change is breaking when it:

* Renames or removes a default variable
  (e.g., `local_users_group_name`, `fortios_vdom`, `fortios_no_log`)
* Renames or removes a key inside a `local_users` entry
* Renames or removes a public task name or tag
* Changes a default value in a way that alters runtime behavior
  (e.g., flipping `fortios_no_log` to `false`, changing
  `local_users_group_name`)
* Switches group membership from replace-mode to additive-mode (or
  vice versa)
* Drops support for a FortiOS firmware version that was previously
  documented as supported in `README.md`
* Drops a control-node platform (Ubuntu / Debian release) from
  `meta/main.yml` that was previously documented as supported
* Bumps the minimum `fortinet.fortios` collection version or
  minimum Ansible version

If the diff introduces a breaking change:

* Add `!` after the type/scope in the subject
* Include a footer:

BREAKING CHANGE: <description>

Examples:

feat(user-local): add fortitoken two-factor support
fix(tasks): preserve member list across re-runs
refactor(tasks): split user and group tasks into files
chore(meta): bump fortinet.fortios to 2.4.0
docs(readme): document access-token auth method

feat(defaults)!: rename local_users_group_name to fortios_users_group

BREAKING CHANGE: local_users_group_name is now fortios_users_group;
update host_vars and group_vars before upgrading.

---

### Output Rules

When asked to generate a commit message, return **ONLY the commit
message**.

Do NOT include:

* explanations
* analysis
* the diff
* markdown formatting
* code fences

The output must be a **clean commit message ready for `git commit`**.
The output will be pasted directly into a git commit editor; optimize
for copy/paste fidelity over styling.

---

## Notes

* This role manages local-user and user-group objects on a FortiGate
  appliance via the `fortinet.fortios` collection.
* Default variables in `defaults/main.yml` form the role's public
  interface — treat changes there as consumer-visible.
* All real passwords come from `vars/main.yml` encrypted with
  Ansible Vault; the role itself only contains `vault_*` references.
* Group membership is desired-state (replace-mode) by design — any
  move toward additive-mode is a breaking change.

---

## How to Continue This Work in Claude

When starting a new conversation in this project, Claude will have this
file as project knowledge. You can ask things like:

* "Add a new user named `svc-backup` to the role"
* "Add support for `fortitoken` two-factor auth"
* "Modify the role to support multiple FortiGate hosts"
* "Help me write a CI pipeline that runs this role in check mode"
* "Explain how to rotate a user's password using this role"

---

## When in doubt

Read this file end-to-end, then ask. The settled decisions above came
out of a multi-round design conversation; they're load-bearing.

---

*Last updated by Claude on 2026-05-02*
