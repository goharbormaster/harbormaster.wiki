# Creating a Cluster

The create dialog provisions Kubernetes on new VMs (or existing ones) with
a drydock plugin and kubeadm over SSH. It is review-first: nothing deploys
until you submit.

![Create cluster form](images/create-cluster.png)

## Before you start

- A drydock plugin installed and configured for your hypervisor/cloud
  (see [Drydocks](Drydocks)).
- SSH access to the VMs the drydock creates (user + password or key, or a
  Quartermaster credential reference).
- Optionally a cluster blueprint to prefill everything
  (see [Blueprints](Blueprints)).

## The form, section by section

1. **Platform** - pick the drydock; its connection fields render from the
   plugin schema.
2. **Cluster name and domain** - the name is the display identity (the ID
   is generated); the domain groups the cluster in the Domains view.
3. **Kubernetes version, pod CIDR** - defaults are sane; the pod CIDR must
   match your CNI defaults (Calico suggests `192.168.0.0/16`).
4. **Runtime** - CNI (Flannel default, Calico, Cilium, Antrea, Kube-router,
   custom manifest), CRI (containerd default, CRI-O, cri-dockerd) and
   storage CSI (default None). Each runtime app may declare fields; the
   CSI also has a values YAML editor.
5. **Node pools** - control plane, worker and LB: counts, CPU, RAM, extra
   disks (LVM or parted layouts, mount points, per-disk drydock params) and
   network interfaces. Counts snap to the supported presets
   (CP 1/3/5/7/9, LB 0/1/2).
6. **SSH** - user, password or key (or Quartermaster reference). Choose
   whether node-level overrides are needed.
7. **OIDC / webhook / autoscaler** - optional apiserver OIDC, webhook token
   authentication, node autoscaler.
8. **Apps to install after deploy** - pick catalog apps; each can be viewed
   and configured (fields + values YAML), and required dependencies are
   added automatically. Apps install once the cluster is up and require
   `apps:install`.

## Submitting

The deploy runs as a job: VM creation → IP resolution → kubeadm bootstrap
(primary control plane, kube-vip, CNI) → joins → kubeconfig fetch → CSI
install → blueprint apps. Watch it in the job log pane or in
[Jobs](Jobs-and-History); you can leave the page and reattach later.

![Cluster creation process](images/demo-create.gif)

## Existing VMs instead of a drydock

Choose the existing-VM path and list nodes (name, IP, role, SSH
credentials). HarborMaster bootstraps Kubernetes on them without creating
VMs; the record's platform becomes `existing`.

## CLI

```bash
harbormaster cluster create -f cluster.yaml --conn baseURL=http://127.0.0.1:8697
harbormaster status --cluster demo
harbormaster cluster kubeconfig --name demo --out demo.kubeconfig
```

`cluster.yaml` is a bare `ClusterConfig` (see `examples/cluster.example.yaml`
and [CLI Reference](CLI-Reference)).

## Troubleshooting

- **VM creation failed** - drydock connection/credentials; the job log has
  the plugin error.
- **IP resolution timeout** - VMs booted but no address; check the
  hypervisor network/DHCP.
- **kubeadm init failed** - the log includes `crictl ps -a` diagnostics;
  usually CRI not running or a bad pod CIDR.
- **CNI apply failed** - the install script retries; check node egress to
  the manifest URL.
