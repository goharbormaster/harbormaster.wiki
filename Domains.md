# Domains

Domains group clusters. A cluster belongs to the domain set in its
configuration (`clusterDomain`), and domain records add a description,
explicit user/group membership and per-domain scope for barrelmen.

## The Domains view

Header → **Domains** lists every domain seen in the fleet (derived from
cluster records) plus stored records. Each card shows cluster and node
counts and the clusters inside it.

- **Inspect** opens the domain detail: clusters, installed apps, operating
  users (from job history), and the domain's barrelmen scope.
- **Settings** edits a managed domain record: description, users, groups,
  local groups.
- **Delete** removes a managed record (only when no cluster references it).

## Managed vs derived

- *Derived*: a domain that exists because a cluster's config names it
  (`k8s.local`, `prod.example.com`, ...).
- *Managed*: a stored record you create in the UI (or `POST /api/domains`)
  - it can exist before any cluster and carries membership.

Imported clusters without a domain show as `external`; clusters with no
domain at all show as `default`.

## Membership rules

Strict by user kind:

- **Managed users** - explicit user IDs plus `localGroups`.
- **OIDC/LDAP users** - IdP `groups` only.

Membership grants no extra permissions - it scopes domain-scoped things
(apps, barrelmen, job visibility via groups).

## Per-domain barrelmen

Each domain has its own alerting scope (Settings → or the domain detail):
barrelmen configured there only route that domain's alerts. Scopes never
inherit - see [Barrelmen and Alerting](Barrelmen-and-Alerting).

## API

`GET /api/domains`, `POST /api/domains`, `GET/PUT/DELETE /api/domains/{domain}`
(`domains:read` / `domains:write`). `PUT` uses pointer semantics: omitted
fields keep their value, explicit empty clears.

## CLI

```bash
harbormaster domain list
harbormaster domain inspect <domain>
```
