# HarborMaster as Code

Declare the fleet in one `harbor.yaml` file and use export → plan → apply, locally or in CI.

## The spec

```yaml
version: 1
settings:
  updates:
    checkIntervalMinutes: 60
domains:
  - name: prod.example.com
    description: Production
    localGroups: [platform-admins]
clusters:
  - name: demo
    domain: prod.example.com
    provision:
      kubernetesVersion: v1.35
      cni: cilium
      cri: containerd
      csi: longhorn
      sshUser: root
      sshPassword: ${SSH_PASSWORD}
    pools:
      controlPlane: { count: 3, cpu: 2, ram: 4096 }
      worker: { count: 3, cpu: 4, ram: 8192 }
apps:
  - appId: ingress-nginx
    cluster: demo
```

Secrets stay as `${ENV}` references - export never writes them.

## Workflow

```bash
harbormaster export -o harbor.yaml    # redacted live state
harbormaster plan -f harbor.yaml      # diff; exit code 2 when changes exist
harbormaster validate -f harbor.yaml  # schema + env expansion only
harbormaster apply -f harbor.yaml     # apply reviewed changes
```

`plan` exiting 2 on drift makes it a perfect CI gate: open a PR when the
fleet differs from the spec.

## What apply covers

- Cluster creation/update via the settings endpoint (no apply-now):
  domain, provision scalars (version/CNI/CRI/CSI/VIP/CIDR/interface/SSH),
  node autoscaler, OIDC, webhook auth, drydock connection values.
- Domains, app repositories, updates/Pluto/Trivy, plugins.
- Apps install/uninstall per cluster.

Not every settings section is covered yet (see the roadmap); unsupported
sections are ignored rather than errors. Prune is opt-in.

## Apply semantics

- Only fields present in the spec are sent, merged over live values -
  unspecified settings (and server-preserved secrets) survive.
- Cluster `update` goes through the normal settings API; nothing is
  re-provisioned unless the spec says so.
- `--yes` skips the confirmation prompt; in CI use it together with a
  reviewed plan.

## Tips

- Keep `harbor.yaml` in git, one file per environment, with secrets in
  your secret manager.
- Run `plan` in a scheduled workflow and alert on drift.
- Exit codes: `0` no changes, `2` changes, `1` error - branch your CI on them.
