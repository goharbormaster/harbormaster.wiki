# Node Management

Node operations for one cluster live in its **Nodes** tab (and partially in the cluster header).

## The Nodes tab

- Live node list from the apiserver: name, roles, status, kubelet version,
  internal IP, CPU/memory capacity and usage.
- **Cordon / uncordon**, **drain**, and **delete** per node
  (`nodes:manage`).
- Bare-metal hosts of the cluster are managed here too: add a host
  (hostname, address, SSH credentials, labels, notes), edit or remove it.
  Bare-metal hosts are fixed capacity and never autoscaled.

## Adding a node

**Add Node** provisions one more VM with the same drydock and joins it to
the cluster (prepare → kubeadm join). You choose the role (control plane or
worker) and per-node schema values. The join runs as a job.

With existing machines instead: use the bare-metal/manual path or deploy
onto existing VMs from Cluster Management.

## Removing a node

Delete asks for confirmation and runs: drain (if asked) → kubeadm reset on
the node → VM deletion through the drydock. Bulk delete supports several
nodes at once. The last control plane cannot be removed.

## Power operations

Start / stop / reboot act on the cluster's VMs through the drydock
(not available for `existing` clusters, where VMs are user-managed).

## CLI

```bash
harbormaster cluster nodes list <cluster>
harbormaster cluster nodes add <cluster> --role worker --count 1
harbormaster cluster nodes delete <cluster> --node harbor-worker-01
```

(Exact subcommands: `harbormaster cluster --help`.)

## Tips

- Draining respects PodDisruptionBudgets; a stuck drain keeps the job
  running - cancel it from the Jobs view if needed.
- Node names follow `<cluster>-<role>-NN` unless you set them.
- Autoscaler-managed workers appear/disappear through
  [Node Autoscaling](Node-Autoscaling) - don't delete them mid-scale job.
