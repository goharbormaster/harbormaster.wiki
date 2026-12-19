# Blueprints

A **blueprint** is a saved, reusable cluster specification: drydock
platform and connection, node pools, Kubernetes version, CNI/CRI/CSI with
fields and values, OIDC/webhook/autoscaler settings and an app set. It is
not a live cluster - starting a cluster from it opens the create form
prefilled for review.

## The Blueprints view

Header → **Blueprints** lists the builtin starter blueprints first, then
yours:

![Blueprints view](images/blueprints.png)

| Builtin | Shape |
|---|---|
| Single-node starter | One control plane that also runs workloads, metrics-server |
| HA production | 3 CP, 3 workers, 1 LB, Cilium + metrics-server, ingress-nginx, cert-manager |
| Edge / lightweight | 1 CP + 1 worker, Calico, CRI-O |

Builtins are read-only: **View**, **Create cluster** and **Export YAML**
work; save a copy to edit.

## Creating and editing

- **New blueprint** opens the editor: name, description, drydock platform,
  Kubernetes version, cluster name/domain, pod CIDR, SSH user, node pools
  (the same editor as the create-cluster view), CNI/CRI/CSI pickers, and
  **Apps to install after deploy**.
- The app picker mirrors the cluster Apps tab: search, add, remove, and
  **View** (read-only) or **Configure** each app's declared fields and
  values YAML. Required dependencies are added automatically.
- **View** opens the editor read-only; **Edit** reopens it editable.
- Off-list pool counts snap to the nearest preset; unused spec fields are
  pruned on load.

![Blueprint editor](images/blueprints-editor.png)

## Using a blueprint

- **Create cluster** on a card jumps to Cluster Management with the create
  dialog prefilled - review, adjust, submit. It never deploys directly.
- The app set is preselected in **Apps to install after deploy**; apps
  install after the deploy succeeds (requires `apps:install`). Failed
  installs stay pending for the next deploy.

## Saving from a cluster

Cluster → **Settings** → **Save as blueprint**: captures the stored cluster
configuration, platform and drydock connection. Plaintext SSH
passwords/keys are never stored - only Quartermaster references.

## Import / export

- **Export YAML** downloads `<name>.blueprint.yaml`.
- **Import YAML** reads `.yaml`/`.yml`/`.json` and creates a blueprint.

## Permissions and API

`blueprints:read` / `blueprints:write`.

| Route | Permission |
|---|---|
| `GET /api/blueprints` | blueprints:read |
| `POST /api/blueprints` | blueprints:write |
| `GET/PUT/DELETE /api/blueprints/{id}` | read / write |

Storage is the shared entity store (`blueprints.json` or the `blueprints`
SQL table via schema migration 2).
