# Settings

**Settings** (header) is the server-wide configuration UI. Every save validates the whole candidate config first, then persists and applies it live - except the fields flagged **restart required**.

## Tabs

| Tab | What you configure |
|---|---|
| Server & Logging | Listen address, log level, store DSN, job retention, metrics exporter, **TLS certificate**, CLI connection helper |
| OIDC Provider (SSO) | Issuer URL, client ID/secret, redirect URL, groups claim, scopes |
| LDAP (Directory) | Server URL(s), bind DN/password, base DNs, filters, attributes, StartTLS |
| Local User | The bootstrap administrator's profile fields |
| Users & Groups | Managed users, groups, permissions, tokens |
| User Sessions | Session lifetime, Redis backend |
| Apps / Repositories | App repository sources, Helm repo overrides, image registry mirror |
| Updates / Pluto / Trivy | Update cadence, scanner binary paths and auto-download |
| Node Autoscaling | Global autoscaler defaults |
| Drydocks | Per-plugin settings rendered from each plugin's schema |
| Barrelmen | Global alerting scope |
| Authentication & Groups | Group mapping from OIDC/LDAP, token group, default group |

## How settings are stored

Persisted on the selected store: `settings.json` in the data directory
(JSON store) or the `hm_settings` SQL table. Sections mirror the env layer
(see `docs/settings.md` in the Documentation view).

## Precedence

1. Built-in defaults
2. Environment variables
3. Persisted settings (this UI)
4. Explicit `serve` flags (re-applied last, so flags win)

## Secrets

Passwords, tokens and keys are **write-only**: the UI shows a sentinel
(`********`) and saving it back keeps the stored value. They are never
returned by the API. Prefer environment or Quartermaster references over
inline plaintext.

## TLS certificate

Settings → Server & Logging → **TLS certificate** shows the served
certificate (subject, issuer, expiry with a warning/critical badge),
tunes the expiry-alert thresholds (default 30/14 days) and imports a
replacement pair. Imported files go to `<data-dir>/tls/` and apply on the
next start. See [TLS and HTTPS](TLS-and-HTTPS).

## Restart-required fields

- `server.addr`
- `server.tlsCertFile` / `server.tlsKeyFile`
- `storage.storeDSN`

The UI lists them in the header notice when they differ from the running
values.

## API

`GET /api/settings` (redacted) and `PUT /api/settings` (`settings:read` /
`settings:write`); `GET/PUT /api/settings/tls` for the certificate card.
