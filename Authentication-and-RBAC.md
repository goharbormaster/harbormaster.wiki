# Authentication and RBAC

HarborMaster signs people in with local accounts, LDAP and OIDC, and authorizes with **groups that carry permissions**.

## Identities

| Kind | How |
|---|---|
| Local administrator | `HARBORMASTER_AUTH_USERNAME` / `HARBORMASTER_AUTH_PASSWORD` at startup |
| Managed users | Created in Settings → Users & Groups (password login) |
| LDAP | Active Directory / OpenLDAP (Settings → Authentication → LDAP) |
| OIDC | Keycloak, Authentik, Dex, Zitadel, Google, Entra ID (Settings → OIDC) |
| Static bearer token | `HARBORMASTER_TOKEN`, resolves through a group |

Auth is required unless the server binds loopback only. Cookies:
`hm_session`, `HttpOnly` + `SameSite`, `Secure` on HTTPS.

## The permission model

`identity → local groups → permissions`

- Builtin groups: `admin` (all), `operator`, `user` - permission presets.
- Custom groups: pick any permissions in the group editor.
- Builtin groups cannot be deleted.
- The group editor lists every permission from `AllPermissions`
  (clusters, apps, barrelmen scopes, quartermaster, jobs, settings, users,
  blueprints, ...).

Common permissions: `clusters:read|create|deploy|delete|settings|power|kubeconfig`,
`apps:read|install|uninstall|catalog`, `drydocks:read|manage`,
`barrelmen:*`, `jobs:read|cancel`, `settings:read|write`,
`users:read|write`, `quartermaster:read|write|use`, `blueprints:read|write`,
`api:access`.

## Tokens and CLI access

- **Personal API tokens**: User Settings → API tokens
  (`POST /api/auth/tokens`), used as `Authorization: Bearer <token>`.
- The static `HARBORMASTER_TOKEN` resolves through `HARBORMASTER_TOKEN_GROUP`
  (default `admin`), and that group must hold `api:access`.

## Directory group mapping

OIDC/LDAP group names map onto local groups in **Settings → Authentication
& Groups → Group mapping**: one row per `IdP group → local group`, and the
local group's permissions are inherited at login. Unmapped users fall back
to the default group (builtin `user`, `HARBORMASTER_DEFAULT_GROUP`), or are
denied when *require mapped group* is on.

## Managing users and groups

Settings → Users & Groups: create managed users, set passwords, mint/revoke
tokens, and edit groups (permissions, members). Tables support multi-select
and bulk removal; builtin groups are protected.

## Authoritative docs

`docs/auth.md` (connect OIDC/LDAP step by step) and `docs/security.md`
(permission table, secret handling) ship in the Documentation view.
