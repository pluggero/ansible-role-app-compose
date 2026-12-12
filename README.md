# ansible-role-app-compose

[![CI](https://github.com/pluggero/ansible-role-app-compose/actions/workflows/ci.yml/badge.svg)](https://github.com/pluggero/ansible-role-app-compose/actions/workflows/ci.yml) [![Ansible Galaxy downloads](https://img.shields.io/ansible/role/d/pluggero/app_compose?label=Galaxy%20downloads&logo=ansible&color=%23096598)](https://galaxy.ansible.com/ui/standalone/roles/pluggero/app_compose)

Render a Docker Compose stack (`compose.yml`, `.env`, and optional extra config
files) into a directory on a target host and deploy it with
`community.docker.docker_compose_v2`. Built for GitOps pipelines: one
possible way among several to deploy an application, generic and agnostic of
any specific project's directory layout, secrets backend, or compose
topology — all of that is resolved by the caller and passed in as plain role
variables.

## Requirements

**Collections:**

- `community.docker` (provides `docker_compose_v2`)

**On the target host:**

- Docker Engine and Docker Compose CLI >= 2.18.0, installed by the caller. The role checks but never installs them.

## Role Variables

Available variables are listed below, along with default values (see
`defaults/main.yml`) and full type/choice constraints (see
`meta/argument_specs.yml`).

### Required

| Variable | Type | Description |
| --- | --- | --- |
| `app_compose_app_name` | str | Application name; used to derive `app_compose_dir` and `app_compose_project_name`. |
| `app_compose_source_compose_file` | path | Path to a compose file or Jinja2 template, rendered into `<app_compose_dir>/compose.yml` (mode `0640`). Use `app_compose_secrets` for secrets, not this file. |
| `app_compose_secrets` | dict | Secret key/value pairs merged into `.env`. Wins over `app_compose_env_vars` on key collision. `no_log: true`. |

### Optional

| Variable | Default | Description |
| --- | --- | --- |
| `app_compose_dir` | `/opt/{{ app_compose_app_name }}` | Deploy directory on the target host. |
| `app_compose_env_vars` | `{}` | Plain (non-secret) key/value pairs merged into `.env`. |
| `app_compose_extra_templates` | `[]` | List of `{src, dest, mode}`. Each `dest` is relative to `app_compose_dir`. Lets a caller add e.g. a reverse-proxy config without this role knowing anything about reverse proxies. |
| `app_compose_extra_files` | `[]` | List of `{src or content, dest, mode}`, copied without Jinja. `src` ending in `/` copies a directory; `content` writes one file. |
| `owner` / `group` (item key) | root | Owner/group name or numeric ID string, e.g. `"65534"`. Both lists. |
| `secret` (item key) | `false` | Hide content from all output. Needs a mode without "other" access. Both lists. |
| `app_compose_rollback` | `false` | Roll back `.env` to the previous deploy instead of rendering a new one. See [Rollback](#rollback). |
| `app_compose_pull_policy` | `always` | One of `always`, `missing`, `never`, `build`. Passed to `docker_compose_v2`'s `pull`. |
| `app_compose_wait_timeout` | `120` | Seconds to wait for the stack to report healthy. |
| `app_compose_project_name` | `{{ app_compose_app_name }}` | Compose project name passed to `docker_compose_v2`. |
| `app_compose_recreate` | undefined | `auto`, `always` or `never`, passed to `docker_compose_v2`'s `recreate`. Undefined: `always` if config changed, else `auto`. |

Entry points: `render` writes files and sets `app_compose_config_changed`; `deploy` deploys; `main` runs both.

### Vault Variables

This role takes no vault variables directly — `app_compose_secrets` is a
plain dict and the caller decides where its values come from. The expected
pattern is to source it from Ansible Vault in your own inventory/group vars:

```yaml
app_compose_secrets:
  DB_PASSWORD: "{{ vault_myapp_db_password }}"
  API_KEY: "{{ vault_myapp_api_key }}"
```

## Example Playbook

```yaml
- hosts: app_servers
  roles:
    - role: pluggero.app_compose
      vars:
        app_compose_app_name: myapp
        app_compose_source_compose_file: files/myapp/compose.yml.j2
        app_compose_env_vars:
          LOG_LEVEL: info
        app_compose_secrets:
          DB_PASSWORD: "{{ vault_myapp_db_password }}"
        app_compose_extra_templates:
          - src: files/myapp/caddy.conf.j2
            dest: caddy/Caddyfile
            mode: "0640"
```

Non-root container reading a secret file:

```yaml
app_compose_extra_templates:
  - src: files/myapp/credentials.conf.j2
    dest: secrets/credentials.conf
    owner: "65534"  # container UID
    mode: "0600"
    secret: true
# compose.yml: user: "65534:65534"
#   volumes: ["./secrets/credentials.conf:/run/secrets/credentials.conf:ro"]
```

Static files without templating:

```yaml
app_compose_extra_files:
  - src: files/prometheus/rules.yml
    dest: prometheus/rules.yml
    mode: "0640"
  - src: files/grafana/dashboards/
    dest: grafana/dashboards/
    mode: "0640"
```

Compose file-based secret for a read-only, non-root container:

```yaml
app_compose_extra_files:
  - content: "{{ vault_api_token }}"
    dest: secrets/api_token
    owner: "65534"
    mode: "0400"
    secret: true
# compose.yml: services.app: {user: "65534", read_only: true, secrets: [api_token]}
#              secrets: {api_token: {file: ./secrets/api_token}}
```

Environment-sourced secrets don't work here: Compose rejects them for `read_only` services.

Multi-host app deployed as a unit:

```yaml
- hosts: cluster
  vars:
    app_compose_app_name: myapp
    app_compose_source_compose_file: files/myapp/compose.yml.j2
    app_compose_secrets: "{{ vault_myapp_secrets }}"
  tasks:
    - ansible.builtin.include_role:
        name: pluggero.app_compose
        tasks_from: render

    - ansible.builtin.set_fact:
        myapp_any_changed: "{{ ansible_play_hosts | map('extract', hostvars, 'app_compose_config_changed') | select | list | length > 0 }}"

    - ansible.builtin.include_role:
        name: pluggero.app_compose
        tasks_from: deploy
      vars:
        app_compose_recreate: "{{ 'always' if myapp_any_changed else 'auto' }}"
```

## Security

- **Secrets:** `secret: true` items use `no_log` and `diff: false`; content never appears in any output. Mode must be a quoted octal without "other" access, e.g. `"0600"`.
- **Ownership:** root unless `owner`/`group` is set. The role creates no users or groups; the caller provides them. Parent directories stay root `0750`.
- **Paths:** `dest` must be relative, without `..`, not `compose.yml`/`.env`/`.env.previous`, and unique across both lists.

## Limitations

- Files removed from the lists are not deleted on the host; any file change recreates the whole stack.

## Rollback

Set `app_compose_rollback: true` to skip rendering a new `.env` and instead
swap the current `.env` with the previously deployed `.env.previous`:

```yaml
- hosts: app_servers
  roles:
    - role: pluggero.app_compose
      vars:
        app_compose_app_name: myapp
        app_compose_source_compose_file: files/myapp/compose.yml.j2
        app_compose_secrets: "{{ app_compose_secrets_unused_in_rollback | default({}) }}"
        app_compose_rollback: true
```

Notes:

- `app_compose_secrets` is still required by the role's argument spec even
  in rollback mode (pass `{}` or your usual secrets dict — it is not used to
  render anything when rolling back).
- The role fails loudly if there is no `.env.previous` to roll back to —
  deploy normally at least once first.
- The swap is a true toggle: running with `app_compose_rollback: true` twice
  in a row swaps back to the config you just rolled back from.
- `compose.yml`, `app_compose_extra_templates` and `app_compose_extra_files` are still deployed
  during a rollback run; only `.env` handling changes.

## License

MIT

## Author Information

This role was created in 2026 by pluggero.
