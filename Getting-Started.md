# Getting Started

This guide takes you from a fresh install to your first managed cluster.

## 1. Sign in

Open the UI (default <http://127.0.0.1:8080>) and sign in with the local
administrator (`HARBORMASTER_AUTH_USERNAME` / `HARBORMASTER_AUTH_PASSWORD`),
a managed user, LDAP, or **Sign in with SSO** when OIDC is configured.

![Login screen](images/login.png)

The first sign-in starts a short guided tour; skip it or replay it from
User Settings later.

## 2. Choose how clusters enter the fleet

There are three ways, all from **Cluster Management**:

- **Import** an existing Kubernetes cluster with its kubeconfig
  (Kubernetes API only - no agent is installed).
- **Connect** an external cluster through OIDC exec credentials
  (see [OIDC Cluster Connections](OIDC-Cluster-Connections)).
- **Create** a cluster end to end with a drydock plugin (see
  [Creating a Cluster](Creating-a-Cluster)).

The fastest first step is importing:

1. Click **Add Cluster** → paste a kubeconfig (or upload it) → **Import**.
2. The cluster appears in the list; click it to open its detail page.

## 3. Inspect and operate

Cluster detail tabs: **Overview & Health**, **Nodes**, **Apps**,
**Update**, **Vulnerabilities**, **Resources**, **Barrelmen**, **Logs**,
**Settings**.

- **Nodes** - live node status, capacity, cordon/drain/delete.
- **Apps** - install catalog apps (Helm/Kustomize/manifest) and see installed releases.
- **Resources** - browse any resource kind, edit YAML, stream pod logs.

Lifecycle actions (deploy, clean, start, stop, reboot, destroy) live on the
cluster header; each runs as a job with live logs you can reattach to from
the [Jobs](Jobs-and-History) view.

## 4. Install your first app

1. Open the cluster → **Apps**.
2. Pick an app (for example Nginx Ingress Controller) → **Install**.
3. Adjust fields/values → confirm. The install runs as a job with logs.

## 5. Try the CLI

```bash
harbormaster config set-context home --server http://127.0.0.1:8080 --token <your-api-token> --current
harbormaster cluster list
harbormaster status --cluster <name>
```

Create an API token under **User Settings → API tokens** (or use
`HARBORMASTER_TOKEN`).

## 6. Where to go next

- [Creating a Cluster](Creating-a-Cluster) - provisioning with drydocks.
- [Blueprints](Blueprints) - save and reuse cluster specs.
- [Monitoring and Metrics](Monitoring-and-Metrics) - fleet dashboards.
- [HarborMaster as Code](HarborMaster-as-Code) - declare the fleet in `harbor.yaml`.

## Troubleshooting

- Nothing in the clusters list? Check the API is reachable
  (`/healthz`) and you have `clusters:read`.
- Imported cluster shows *Degraded*? Some nodes are NotReady -
  inspect the Nodes tab.
