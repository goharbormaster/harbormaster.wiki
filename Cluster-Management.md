# Cluster Management

The **Cluster Management** view is the fleet home: every registered cluster
with its live health, domain, platform, node count, search and filters.

![Clusters view](images/clusters.png)

## Reading the list

Each row shows the cluster name (and short ID), its **effective status**,
domain, platform, node count and actions.

Statuses you will see:

| Status | Meaning |
|---|---|
| *registered* | Record exists; Kubernetes not deployed yet |
| *provisioning* | A deploy/upgrade job is running |
| *ready* | Cluster is up and reachable |
| *running* / *stopped* | VM power state of a provisioned cluster |
| *degraded* | Reachable, but some nodes are NotReady |
| *cleaned* | K8s state reset; VMs may still exist |
| *failed* | Last lifecycle job failed (details in Jobs) |
| *destroying* | A destroy/clean job is running |

The badge is the *effective* status: a running job is mirrored into it,
and readiness is probed against the apiserver (cached; unreachable
clusters degrade rather than disappear).

## Actions

- **Click a row** - open the cluster detail page.
- **Inspect** - quick summary (kubectl-style overview) without leaving the page.
- **Kubeconfig** - download the stored kubeconfig.
- **Delete** - unregister the record (with optional node cleanup).

Per-cluster lifecycle actions (deploy, clean, start, stop, reboot, destroy)
are on the detail page (see [Cluster Settings](Cluster-Settings) and the
cluster header).

## Creating entries

- **Add Cluster** imports a kubeconfig or deploys onto existing VMs.
- **Create Cluster** provisions new VMs through a drydock - see
  [Creating a Cluster](Creating-a-Cluster).
- **Import** also works with OIDC exec-plugin kubeconfigs (kubelogin,
  aws-iam-authenticator, ...) - see [OIDC Cluster Connections](OIDC-Cluster-Connections).

Duplicate names are allowed: the cluster **ID** is the identity, and
name lookups that match several clusters return an ambiguity error (409).

## CLI equivalents

```bash
harbormaster cluster list
harbormaster cluster get <name-or-id>
harbormaster cluster kubeconfig --name <name> --out demo.kubeconfig
harbormaster status --cluster <name>     # follow a running job
harbormaster cluster delete <name>
```

## Tips

- Use **domains** to group clusters (see [Domains](Domains)) - filters and
  permissions follow them.
- The list polls every 2 seconds; use the status filter to find
  non-ready clusters fast.
- Job history for every cluster is in [Jobs and History](Jobs-and-History).
