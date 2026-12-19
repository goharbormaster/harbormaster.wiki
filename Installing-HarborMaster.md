# Installing HarborMaster

HarborMaster is one Go binary that serves the UI, the REST API and the
CLI. You need one instance per fleet (running jobs are in-memory; scale
the host, not replicas) and network reachability to the clusters it
manages (SSH 22 for provisioning, Kubernetes API 6443 for management).

You need a **Quartermaster key** (32 bytes, hex or base64) for every
install - the server refuses to start without it. Generate one with
`openssl rand -hex 32` and back it up with your data: credentials are
unreadable without it.

## Option 1 - Docker (fastest)

```bash
docker run -d --name harbormaster -p 127.0.0.1:8080:8080 \
  -v harbormaster-data:/data \
  -e HARBORMASTER_AUTH_USERNAME=admin \
  -e HARBORMASTER_AUTH_PASSWORD='choose-a-password' \
  -e HARBORMASTER_QUARTERMASTER_KEY="$(openssl rand -hex 32)" \
  ghcr.io/goharbormaster/harbormaster:latest \
  serve --data-dir /data
```

The image bundles the UI, `helm`/`kubectl`/`git`, Pluto, Trivy and the cloud
exec authenticators.

Open <http://127.0.0.1:8080> and sign in.

## Option 2 - Helm (inside a cluster)

```bash
helm install harbormaster oci://ghcr.io/goharbormaster/charts/harbormaster \
  -n harbormaster --create-namespace \
  --set image.repository=ghcr.io/goharbormaster/harbormaster \
  --set image.tag=1.1.0 \
  --set secrets.authToken="$(openssl rand -hex 24)" \
  --set secrets.quartermasterKey="$(openssl rand -hex 32)" \
  --set ingress.enabled=true \
  --set ingress.hosts[0].host=harbormaster.example.com
```

In-cluster mode can manage the cluster it runs in (it uses the pod's
service account) as well as imported ones.

## Option 3 - systemd

Build or download the binary, install a unit that runs:

```bash
harbormaster serve --addr 127.0.0.1:8080 --data-dir /var/lib/harbormaster
```

with `HARBORMASTER_AUTH_USERNAME`, `HARBORMASTER_AUTH_PASSWORD` and
`HARBORMASTER_QUARTERMASTER_KEY` in the environment file. Put a TLS
reverse proxy in front beyond loopback (or use `--tls-cert`/`--tls-key`,
see [TLS and HTTPS](TLS-and-HTTPS)).

## Option 4 - Docker Compose from a checkout

```bash
docker compose -f deploy/docker/docker-compose.yml up -d
```

The compose file also defines optional Postgres and MySQL services for
the SQL store and integration tests.

## After installing

- Health probe: `curl http://127.0.0.1:8080/healthz` returns `{"status":"ok"}`.
- Sign in, then follow [Getting Started](Getting-Started).
- Store data survives restarts in the data directory (JSON files by
  default, or Postgres/MySQL with `HARBORMASTER_STORE`).

## Common flags and env

| Flag | Env | Default | Meaning |
|---|---|---|---|
| `--addr` | `HARBORMASTER_ADDR` | `:8080` (`:8443` with TLS) | Listen address |
| `--store` | `HARBORMASTER_STORE` | `harbormaster.db` | Entity store DSN (file, `postgres://`, `mysql://`) |
| `--data-dir` | - | `.` | Data directory (apps, kubeconfigs, plugins, settings) |
| `--log-level` | - | `info` | `debug`, `info`, `warn`, `error` |
| `--tls-cert` / `--tls-key` | `HARBORMASTER_TLS_CERT_FILE` / `_KEY_FILE` | - | Serve HTTPS |
| `--detached` | `HARBORMASTER_DETACHED` | `false` | Background server, logs to `<data-dir>/harbormaster.log` |

Full list: `harbormaster serve --help` or the [CLI Reference](CLI-Reference).

## Troubleshooting

- **Refuses to bind a non-loopback address**: configure authentication
  (`HARBORMASTER_TOKEN` or username/password) or bind `127.0.0.1`.
- **"no credential key configured"**: set the Quartermaster key.
- **UI loads but API 401s**: check the session cookie / token, see
  [Authentication and RBAC](Authentication-and-RBAC).
