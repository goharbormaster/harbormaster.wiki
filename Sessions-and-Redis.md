# Sessions and Redis

Login sessions persist in the selected entity store so restarts and upgrades no longer log everyone out.

## Default: entity store

Sessions live in the same store as everything else:

- JSON backend: `sessions.json` next to the cluster store.
- SQL backend: the `hm_sessions` table.

Expired sessions and sessions of disabled/deleted users are dropped at startup. Direct group grants on a session survive restarts.

## Optional: Redis / Valkey

For multi-instance or high-churn setups, point sessions at Redis:

```bash
export HARBORMASTER_REDIS_URL=redis://user:pass@redis.example.com:6379/0
export HARBORMASTER_REDIS_KEY_PREFIX=hm:session:
export HARBORMASTER_REDIS_PING_TIMEOUT=5s
```

or edit **Settings → User Sessions** (Redis URL is stored as a secret;
restart required after changing it). `rediss://` enables TLS.

Keys are `<prefix><session-id>` with TTL expiry. Redis is always optional
and operator-provided - HarborMaster never requires it.

## Session lifetime

`HARBORMASTER_SESSION_TTL` (default 12h) or Settings → User Sessions →
session lifetime. Applies to new sessions; existing ones keep their expiry.

## Troubleshooting

- **Everyone logged out after restart** - you were still on a legacy ephemeral store; sessions now persist in the entity store. Check the store DSN is stable.
- **Redis errors at startup** - the ping check fails fast; verify URL/credentials or unset the variable.
- **Wrong sessions in Redis** - two installations sharing one Redis need different key prefixes.
- Sessions and running jobs are in-memory; never run two servers against one data directory (see [High Availability and Backup](High-Availability-and-Backup)).
