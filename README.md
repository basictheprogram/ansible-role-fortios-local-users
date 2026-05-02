# ansible-role-fortios-local-users

An Ansible role that bulk-creates local users on a FortiGate appliance and adds them all to a user group, using the official `fortinet.fortios` collection.

## Requirements

- Ansible ≥ 2.20
- `fortinet.fortios` collection ≥ 2.3.0

```bash
ansible-galaxy collection install -r requirements.yml
```

### Supported FortiOS firmware

This role is tested against the FortiOS major releases below. A single
`fortinet.fortios` build covers all of them; Ansible will warn if a
parameter doesn't exist on your firmware version but will generally
still succeed.

| FortiOS version | Status    | Notes                                             |
|-----------------|-----------|---------------------------------------------------|
| 6.0             | Supported | Oldest release covered by `fortinet.fortios`.     |
| 6.2             | Supported |                                                   |
| 6.4             | Supported |                                                   |
| 7.0             | Supported |                                                   |
| 7.2             | Supported |                                                   |
| 7.4             | Supported |                                                   |
| 7.6             | Supported | Newest release covered at the time of writing.    |

Dropping a row from this table is a breaking change for role consumers —
see `CLAUDE.md` for the commit-message convention that applies.

## Role Variables

### `defaults/main.yml` — override freely

| Variable | Default | Description |
|---|---|---|
| `fortios_vdom` | `"root"` | VDOM to target |
| `fortios_no_log` | `true` | Suppress task output (keeps passwords out of logs) |
| `local_users_group_name` | `"ansible-local-users"` | Name of the FortiGate user group |
| `local_users` | See below | List of user definitions |

#### `local_users` list format

```yaml
local_users:
  - name: "alice"              # required — FortiGate username
    passwd: "{{ vault_alice_passwd }}"  # required — reference a vault var
    status: "enable"           # optional (default: enable) — enable | disable
    email_to: "alice@example.com"  # optional — for password-reset emails
    two_factor: "disable"      # optional (default: disable)
    authtimeout: 0             # optional (default: 0 = global default), minutes
    passwd_policy: ""          # optional — name of a password policy object
```

### `vars/main.yml` — encrypt with ansible-vault

Holds the actual passwords referenced from `local_users`:

```yaml
vault_alice_passwd: "s3cret!"
vault_bob_passwd:   "an0ther!"
```

## Vault Setup

```bash
# Set real passwords in vars/main.yml, then encrypt:
ansible-vault encrypt roles/fortios_local_users/vars/main.yml

# Edit later:
ansible-vault edit roles/fortios_local_users/vars/main.yml

# Run playbook with vault password prompt:
ansible-playbook playbook.yml -i inventory/hosts.yml --ask-vault-pass

# Or with a vault password file (useful in CI):
ansible-playbook playbook.yml -i inventory/hosts.yml \
  --vault-password-file ~/.vault_pass
```

## Inventory / Connection

The `fortinet.fortios` collection connects via `httpapi`. Set these in your inventory or `group_vars`:

```yaml
ansible_network_os: fortinet.fortios.fortios
ansible_connection: httpapi
ansible_httpapi_use_ssl: true
ansible_httpapi_validate_certs: false  # true in production
```

**Authentication — pick one:**

```yaml
# Option A: username / password
ansible_user: admin
ansible_password: "{{ vault_fortigate_password }}"

# Option B: API access token
ansible_httpapi_session_key: "{{ vault_fortigate_token }}"
```

## Usage

```bash
ansible-playbook playbook.yml -i inventory/hosts.yml --ask-vault-pass
```

To target a specific host:

```bash
ansible-playbook playbook.yml -i inventory/hosts.yml \
  --limit fortigate-01 --ask-vault-pass
```

## How It Works

1. **User creation loop** — iterates over `local_users` and calls `fortinet.fortios.fortios_user_local` for each entry. The module is idempotent: existing users are updated in place, new users are created.

2. **Member list construction** — a `set_fact` accumulator builds `[{name: alice}, {name: bob}, ...]` from the same `local_users` list, avoiding duplication.

3. **Group task** — calls `fortinet.fortios.fortios_user_group` once with the full member list. Passing the complete list **replaces** group membership, so the group will always contain exactly the users defined in `local_users`. If you need additive membership (preserve existing members), switch to `member_state: present` with `member_path: member:name`.

## Role Structure

```
ansible-role-fortios-local-users/
  ansible.cfg          # local dev config — sets roles_path = ./roles
  roles/
    fortios_local_users -> ..    # self-symlink so playbook.yml resolves
                                  # the role under its meta/main.yml name
  tasks/
    main.yml           # imports preflight, then user loop, member list builder, group task
    preflight.yml      # runtime assertions over local_users + role-level vars
  defaults/
    main.yml           # local_users list, group name, connection defaults
  vars/
    main.yml           # vault-encrypted passwords
  meta/
    main.yml           # galaxy metadata (author, license, tags)
  playbook.yml         # example playbook (uses the self-symlink to find the role)
```

> **Why the self-symlink?** The git repo is named
> `ansible-role-fortios-local-users` (Galaxy convention for standalone
> role repos), but the role itself is `fortios_local_users` per
> `meta/main.yml`. The `ansible.cfg` + `roles/fortios_local_users -> ..`
> pair lets `playbook.yml` find the role under its real name when run
> from this repo. Consumers installing the role into their own
> playbooks repo don't need any of this — their own `ansible.cfg`
> controls their search path.

## Known Gotchas

- **Collection / firmware version mismatch** — Ansible will warn if a parameter in the module doesn't exist on your FortiOS version, but execution usually succeeds. Keep both updated to minimise noise.
- **Group membership is replaced** — passing a full `member` list overwrites existing members. Intentional for a "desired-state" approach; see above if you need additive behaviour.
- **`no_log: true`** is set on the user-creation task by default. Disable (`fortios_no_log: false`) only during debugging, never in production.
- **`ansible_httpapi_validate_certs: false`** is fine on a lab with a self-signed cert. Use a valid cert and flip this to `true` in production.

## License

MIT
