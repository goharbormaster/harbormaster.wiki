# CLI Reference

One binary is both server and client: `harbormaster` (short brand: h10r).

## Contexts (kubectl-style)

```bash
harbormaster config set-context home --server http://127.0.0.1:8080 --token <api-token> --current
harbormaster config use-context home
harbormaster config get-contexts
```

Stored in a per-user config file. `HARBORMASTER_TOKEN` / `--token` also work.

## Commands

| Command | Purpose |
|---|---|
| `serve` | Run the server (see flags below) |
| `cluster` | Create/register/list/inspect/delete clusters, nodes, apps, kubeconfig, power |
| `drydock` | List/install/remove drydock plugins, show their schema |
| `barrelman` | List/install/remove barrelmen, send test alerts |
| `credential` | Quartermaster entries (create/list/rotate/delete) |
| `as-code` | `export`, `plan`, `validate`, `apply` a `harbor.yaml` |
| `config` | Contexts and client configuration |
| `status` | Follow a cluster's running job |
| `completion` | Shell completion (`bash`, `zsh`, `fish`, `powershell`) |

## serve flags (most used)

| Flag | Env | Default | Meaning |
|---|---|---|---|
| `--addr` | `HARBORMASTER_ADDR` | `:8080` (`:8443` with TLS) | Listen address |
| `--store` | `HARBORMASTER_STORE` | `harbormaster.db` | Entity store DSN |
| `--data-dir` | - | `.` | Data directory |
| `--log-level` | - | `info` | Log level |
| `--tls-cert` / `--tls-key` | `HARBORMASTER_TLS_CERT_FILE` / `_KEY_FILE` | - | Serve HTTPS |
| `--auth-username` / `--auth-password` | `HARBORMASTER_AUTH_USERNAME` / `_PASSWORD` | - | Web UI login |
| `--auth-token` | `HARBORMASTER_TOKEN` | - | Static bearer token |
| `--quartermaster-key` / `--quartermaster-key-file` | `HARBORMASTER_QUARTERMASTER_KEY` / `_FILE` | - | Vault master key (required) |
| `--detached` | `HARBORMASTER_DETACHED` | `false` | Background server |

Full flag list: `harbormaster serve --help`.

## Common examples

```bash
# start locally with login
harbormaster serve --addr 127.0.0.1:8080 \
  --auth-username admin --auth-password 'a-long-password' \
  --quartermaster-key "$(openssl rand -hex 32)"

# provision from a config file
harbormaster cluster create -f cluster.yaml --conn baseURL=http://127.0.0.1:8697

# follow the deploy job
harbor status --cluster demo

# install runtime plugins by name
harbormaster drydock install proxmox
harbormaster barrelman install telegram

# fleet as code
harbormaster export -o harbor.yaml
harbormaster plan -f harbor.yaml
harbormaster apply -f harbor.yaml --yes
```
