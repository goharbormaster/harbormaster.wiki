# Structure

The **Structure** tab of a cluster maps what is installed and what it created:
a dependency graph of the apps, and for each app the Kubernetes objects it
owns. Only installed apps appear - CNI, CRI, LB and OIDC are built in when the
cluster is created, not installed apps.

![Structure - app dependencies](images/structure.png)

## App dependency graph

- One node per installed app (Helm releases and tracked manifest/kustomize
  apps), with the catalog's `requires`/`suggests` metadata as edges.
- Border colors carry the status: green deployed/healthy, blue deploying,
  red error, grey dashed missing, grey dotted in catalog but not installed,
  grey solid unknown. The legend repeats it below the graph.
- Zoom with the `+`/`-`/fit controls or the mouse wheel (up to 1000%), drag to
  pan, and use the search box: it glides the camera to the best-matching app,
  and clearing it returns to the fitted view.
- Clicking an installed app opens its objects; clicking a missing or
  catalog-only dependency opens the normal install modal - the install runs
  as the usual job with its logs streamed on the page.

## Inside one app

![Structure - app objects](images/structure-app.png)

The second scope is an Argo-CD-style ownership tree of the objects belonging
to the release (matched by Helm release annotations/labels plus
HarborMaster's own tracking labels, then followed through
`ownerReferences`):

- `Deployment -> ReplicaSet -> Pod`, Services, Ingresses, StatefulSets,
  webhook configurations and CRDs with their custom resources.
- Graph or List view; kind filter chips with counts; a filter box (it also
  focuses the graph); status dots per object.

![Structure - object detail](images/structure-detail.png)

Selecting an object opens the shared resource panel: status badge,
namespace/age, labels and annotations, the YAML, `Copy YAML`, `Logs` for
Pods, and `Delete` (with confirmation) when you hold `resources:write`.

## Requirements

- The tab needs `apps:read`; the object tree uses `resources:read`.
- The cluster must be reachable (a valid kubeconfig).
- Auto-refresh follows the cluster page's Auto-refresh setting.
