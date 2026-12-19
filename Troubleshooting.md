# Troubleshooting

Common problems and where to look. The server log (stdout, `journalctl`, or `<data-dir>/harbormaster.log` in detached mode) and the job log pane usually name the exact cause.

## Server won't start

| Symptom | Cause / fix |
|---|---|
| `no credential key configured` | Set the Quartermaster key (`HARBORMASTER_QUARTERMASTER_KEY`, `_FILE`, or `--quartermaster-key`). It is required. |
| `refusing to serve on non-loopback address ... without authentication` | Configure login or a token, or bind `127.0.0.1`. |
| `TLS needs both a certificate and a key` | Pass both `--tls-cert` and `--tls-key`. |
| Port already in use | Another instance runs - check `Get-NetTCPConnection`/`ss -ltnp`; the default is 8080 (8443 with TLS). |
| `quartermaster signing-key import failed` | The stored credential was encrypted with a different Quartermaster key. Restore the original key. |

## Can't sign in

- Local admin comes from `HARBORMASTER_AUTH_USERNAME`/`_PASSWORD` (flags override env).
- Managed users need a password set in Users & Groups; LDAP/OIDC users need
  the directory reachable (`Settings → Authentication`).
- Too many failed attempts trip the login throttle - wait, then retry.
- Check `/api/auth/providers` to see which login methods the server offers.

## Cluster problems

- **Import fails**: kubeconfig must be valid and the API reachable from the
  server; exec-plugin credentials must be available server-side.
- **Cluster shows Degraded**: some nodes NotReady - Nodes tab shows why.
- **Deploy job fails**: read the job log - VM creation (drydock
  credentials/network), IP resolution (DHCP/network), kubeadm init (CRI or
  pod CIDR), CNI apply (node egress). See [Creating a Cluster](Creating-a-Cluster).
- **Duplicate cluster name errors**: two clusters share a name - use the ID
  (`409 ambiguous cluster reference`).

## Apps

- **Install fails**: check `apps:install`, the values YAML and the job log;
  required dependencies are auto-installed unless forced.
- **App missing from the catalog**: the catalog is read from
  `<data-dir>/apps` - regenerate with `make apps` / copy the tree, restart.
- **Readme images missing**: the app README references external files the
  catalog doesn't embed.

## Plugins (drydocks/barrelmen)

- **Plugin not found**: check `<data-dir>/plugins/<family>/<os>/<arch>/` and
  restart after manual copies.
- **Install by name fails**: the plugin index may not list it - use the repo
  slug (`goharbormaster/drydock-x`).
- **Windows build errors**: stop the running server before replacing `.exe`/
  `.hdp` files - they are locked.

## Autoscaling

See [Node Autoscaling](Node-Autoscaling): no placeholder pods means the
cluster is unreachable or autoscaling is off; no scale-up means demand,
thresholds, max workers or cooldown.

## Credentials / Quartermaster

- `cipher: message authentication failed` = wrong key.
- A credential can't be deleted = still referenced by a cluster (409).

## Barrelmen

- Nothing delivered: check the scope is enabled, rules match, and the
  target barrelman is configured; use **Send test alert** and read the
  channel error.

## UI oddities

- After an upgrade: hard-refresh (the embedded SPA caches chunks).
- Documentation images: badges need internet access to the image hosts;
  animated GIFs ship inside the binary.
- Still stuck? **Jobs** has the full history, and `GET /metrics` + logs
  make a good bug report - open an issue with the drydock plugin, versions
  and reproduction steps.
