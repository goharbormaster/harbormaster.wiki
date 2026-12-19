# App Catalog

Catalog apps are the platform components you install onto clusters: Helm charts, Kustomize bundles and plain manifests - ingress, GitOps, storage, observability, databases, security tools and more. The catalog is generated from `scripts/apps.yaml` and extended by your own app repositories.

## Browsing

Header → **Apps** (the catalog) or a cluster → **Apps** tab:

![App catalog](images/apps.png)

- Cards show name, category, type, version and README.
- Filter by category, search by name/description.
- The cluster tab lists **installed applications** (Helm releases and
  tracked manifest apps) above the available catalog.

## Installing on a cluster

1. Cluster → **Apps** → pick an app → **Install** (`apps:install`).
2. Choose namespace and release name, fill declared **fields** and edit
   the **values YAML** if needed.
3. Install runs as a job; logs stream in the pane. Dependencies declared
   by the app (`requires`, any-of groups) are installed first unless you
   force-skip.

Uninstall from the installed list (`apps:uninstall`); manifest apps are
removed by their tracking labels.

![App installation](images/demo-manage.gif)

## App repositories

Settings → Apps (or `POST /api/apps/repositories/sync`) adds external
catalog sources - git URLs or local directories with an `apps/` tree.
Synced apps appear as read-only *Remote* entries, refreshed by the
`plugin-index-sync`-style sync or manually.

## Uploading your own app

Apps → **Upload App** (`apps:catalog`): a `.tgz` bundle or an
`app.yaml` + README + icon. The manifest format is documented in
`docs/apps-structure.md`: `type` (`helm`, `manifest`, `kustomize`, `cni`,
`cri`, `csi`, `oidc`, `lb`), Helm coordinates, `installScript`, `fields`,
`requires`, `suggests`, `values`, `readme`.

## Provisioning-managed types

`cni`, `cri`, `lb`, `oidc` are selected during cluster provisioning, not
installed from the Apps tab. `csi` storage drivers are both: installable
normally *and* selectable in the Storage (CSI) picker at cluster create/
settings.

## CLI

```bash
harbormaster cluster apps list <cluster>
harbormaster cluster apps install <cluster> <app-id>
harbormaster cluster apps uninstall <cluster> --namespace ns --release name
```

(or `harbormaster apps --help` for the catalog commands.)

## Tips

- App readmes render in the detail modal (raw HTML badges included).
- Update badges in the **Update** tab show newer chart versions.
- Requirement groups: suggestions are warnings; hard requirements are
  installed automatically.
