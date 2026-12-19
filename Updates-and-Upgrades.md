# Updates and Upgrades

The cluster **Update** tab and Settings → Updates manage three things: app updates, Kubernetes upgrades and deprecation/security scans.

## App updates

- The tab lists installed Helm releases with newer catalog/chart versions
  and a per-app **Update** action.
- Updating runs a job (Helm upgrade with the stored values).
- Update availability also shows as badges in the Apps tab.

## Kubernetes in-place upgrades

- Pick the target version → HarborMaster upgrades stepwise (kubeadm
  upgrade plan/apply): control planes first, then workers, draining and
  uncordoning nodes as it goes.
- Before upgrading it runs a **Pluto** compatibility scan: resources using
  apiVersions removed in the target version are reported and block the
  upgrade until acknowledged.
- The upgrade is a job with live logs; nodes are upgraded one at a time.

## Pluto (deprecation scans)

Settings → Pluto: binary path/auto-download. Scan a cluster from the
Update tab: the report lists deprecated/removed apiVersions per
resource/release. Scans also run automatically before upgrades and can be
scheduled from cluster settings.

## Trivy (vulnerability scans)

Settings → Trivy: binary path/auto-download. See
[Vulnerability Scanning](Vulnerability-Scanning).

## Updating HarborMaster itself

- The header shows an update badge when a newer release exists
  (`GET /api/update-check`, cached; cadence in Settings → Updates).
- Docker: pull the new image and recreate the container.
- Helm: `helm upgrade harbormaster oci://.../harbormaster -n harbormaster`.
- systemd/binary: stop the service, replace the binary, start.
- Persisted settings and data live in your store/data dir - upgrades keep
  them (back up first, see [High Availability and Backup](High-Availability-and-Backup)).

## Tips

- Upgrade drydocks/barrelmen separately: `harbormaster drydock install goharbormaster/drydock-x` installs the latest release.
- Kubernetes upgrades need SSH access and healthy nodes; a Degraded
  cluster should be fixed first.
