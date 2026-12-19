# High Availability and Backup

## Topology

HarborMaster currently runs as a **single server instance**. Running jobs and
job logs are in-memory; sessions live in the store (or Redis); the entity
store holds the durable state.

- Scale **up** (CPU/RAM), not out. See the sizing table in `INSTALL.md`.
- Never point two instances at one data directory or store - they would
  fight over state.
- Active-passive HA (shared store, standby takeover) is planned on the
  roadmap; until then, a restart is the failover.

For many clusters, the SQL store (Postgres/MySQL) is the right backend - it
also lets you back up with standard database tooling.

## What to back up

1. **The entity store** - JSON files in the data dir or the SQL database
   (clusters, users, groups, tokens, sessions, jobs, domains, barrelmen
   scopes, quartermasters, blueprints, settings).
2. **The data directory** - `apps/`, `kubeconfigs/`, `plugins/`,
   `credentials/`, themes, settings file.
3. **The Quartermaster key** - credentials are unreadable without it.
   Store it in your secret manager, not next to the backup.

## Backup examples

```bash
# JSON store: stop the server (or accept a hot copy), then archive
tar czf harbormaster-backup.tgz -C /var/lib/harbormaster .

# SQL store
pg_dump "$HARBORMASTER_STORE" > harbormaster.sql
```

Docker: back up the mounted volume plus the key.

## Restore

1. Stop the server.
2. Restore the data dir / database.
3. Provide the same `HARBORMASTER_QUARTERMASTER_KEY`.
4. Start and verify `/healthz` and sign-in.

## Upgrade safety

Upgrades keep your store and data dir; versioned SQL schema migrations run
automatically at startup (forward-only, advisory-locked). Back up before
upgrading anyway - migrations don't roll back.
