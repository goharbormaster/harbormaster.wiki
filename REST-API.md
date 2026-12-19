# REST API

Every UI action is backed by the REST API under `/api` - automate anything the UI does.

## Base URL and docs

- `http://<host>:8080/api/...` (or `https://<host>:8443` with TLS).
- Interactive docs: `/swagger` (Swagger UI) and the generated OpenAPI 3 spec
  at `/swagger/doc.json`.
- Health probe: `GET /healthz` → `{"status":"ok"}`.

## Authentication

Two schemes (see `/swagger` → Authorize):

- **Cookie** `hm_session` - the Web UI session from `POST /api/auth/login`.
- **Bearer** - `HARBORMASTER_TOKEN` or a personal API token:
  `Authorization: Bearer <token>`.

```bash
TOKEN=$(curl -s -X POST http://127.0.0.1:8080/api/auth/login \
  -H 'Content-Type: application/json' \
  -d '{"username":"admin","password":"..."}' -c cookies.txt >/dev/null && echo cookies)
curl -b cookies.txt http://127.0.0.1:8080/api/clusters
```

The static bearer token only works when its group holds `api:access`.

## Authorization

Every route is permission-gated (RBAC groups → permissions). The OpenAPI
operations carry `x-permission` with the required permission, e.g.
`clusters:read`, `apps:install`, `settings:write`.
`GET /api/permissions` lists the permissions you can assign.

## Conventions

- Errors are JSON `{"error": "..."}` with a proper status code (400, 401,
  403, 404, 409, 500).
- IDs are the identity; names may be ambiguous (409).
- Secrets are write-only: responses redact them.
- Job-producing endpoints return `202 {"status":"started"}`; poll
  `GET /api/clusters/{id}/apps/status` or `GET /api/jobs/{id}` for progress.
- Job history supports `limit`, `offset`, `cluster`, `domain`, `user`,
  `state`, `from`, `to`, `sort`, `dir`.

## Useful endpoints

| Endpoint | Purpose |
|---|---|
| `GET /api/clusters` | List clusters |
| `POST /api/deploy` | Deploy/create a cluster (or import via `/api/clusters/import`) |
| `GET /api/clusters/{id}/quick` | Live cluster summary |
| `GET /api/clusters/{id}/resources` | Browse k8s resources |
| `POST /api/apps/install` | Install a catalog app on a cluster |
| `GET /api/blueprints` | Saved cluster blueprints |
| `GET /api/monitoring/overview` | Monitoring snapshot |
| `GET /metrics` | Prometheus exposure (when enabled) |
| `GET /api/jobs` | Job history |

## Tips

- Use the OpenAPI spec to generate a client for your language.
- Long operations return a job; cancel with `POST /api/jobs/{id}/cancel`.
- `GET /api/update-check` reports available HarborMaster releases.
