# Cluster Settings

The **Settings** tab of a cluster edits its stored configuration without recreating VMs. Changes persist immediately; **Apply & Re-deploy now** re-bootstraps Kubernetes with them (destructive - existing workloads are reset).

![Cluster settings tab](images/cluster-settings.png)

## What you can change

- **Kubernetes version** - target for re-bootstrap or the Update tab upgrade.
- **CNI / CRI / CSI** - runtime selections; CRI/CSI fields and CSI values too.
- **Pod CIDR, control VIP, network interface.**
- **SSH credentials** - user, password/key, or Quartermaster references
  (blank keeps the stored secret).
- **Node autoscaler** settings (per cluster, see [Node Autoscaling](Node-Autoscaling)).
- **OIDC** apiserver settings and **webhook auth**.
- **Save as blueprint** - capture the stored config as a reusable
  [Blueprint](Blueprints).

## Saving vs applying

- **Save** persists the settings. Most take effect on the next deploy or
  re-bootstrap.
- **Apply & Re-deploy now** (checkbox) confirms and immediately cleans +
  redeploys Kubernetes with the new settings. Use it when switching runtime,
  CIDR or version.

The API is `PUT /api/clusters/{id}/settings` (permission
`clusters:settings`); fields omitted keep their stored values, explicit
empty clears them (pointer semantics for secrets and lists).

## Related operations

- **Clean Cluster** - kubeadm-reset the nodes (record stays, status *cleaned*).
- **Destroy** - optionally clean nodes first, then unregister and delete VMs.
- **Kubernetes upgrade** - in-place, stepwise, from the **Update** tab
  (see [Updates and Upgrades](Updates-and-Upgrades)).

## Troubleshooting

- Settings don't seem to apply? Check whether the item is restart/apply
  required - the header notice lists fields that differ from the running
  values.
- Re-deploy fails? The job log has the kubeadm errors; the cluster record
  keeps the previous nodes for a retry.
