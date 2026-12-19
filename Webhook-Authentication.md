# Webhook Authentication

HarborMaster can act as the authenticator for its managed clusters' apiservers: the apiserver calls HarborMaster's TokenReview endpoint to validate users, and HarborMaster mints short-lived kubeconfigs for them.

## How it works

1. Cluster provisioning writes a webhook kubeconfig on the nodes
   (`/etc/kubernetes/webhook.kubeconfig`) pointing at HarborMaster with a
   shared secret bearer token.
2. The apiserver's authentication webhook sends `TokenReview` requests to
   `POST /api/webhook/tokenreview` (unauthenticated by design - it only
   answers for HarborMaster-minted tokens and API tokens).
3. HarborMaster answers with the user identity and groups.
4. For operators, HarborMaster mints per-cluster kubeconfigs carrying
   short-lived HS256 tokens (24h TTL).

## Enabling it

- **At cluster creation**: the webhook section in the create form
  (`url` = HarborMaster's reachable address, optional CA data,
  insecure skip verify for labs).
- **On an existing cluster**: Cluster Settings → webhook auth.

The cluster must be able to reach HarborMaster's URL.

## Getting a kubeconfig

Cluster detail → **Kubeconfig** (or the webhook kubeconfig button,
`POST /api/clusters/{id}/webhook-kubeconfig`) mints a fresh short-lived
kubeconfig for the signed-in user. Permissions: `clusters:kubeconfig`.

## Notes

- The signing key is custodied in Quartermaster (system record); the legacy
  file is imported on first start.
- Tokens are per cluster and expire in 24h - mint a new kubeconfig.
- The same endpoint also accepts personal API tokens (hash-compared).

## Troubleshooting

- **apiserver rejects all users** - the webhook URL must be reachable from
  nodes; check `journalctl -u kube-apiserver` on a control plane.
- **x509 errors** - supply the CA data (or enable insecure skip verify in a
  lab).
- **Unauthorized in HarborMaster** - you need `clusters:kubeconfig`.
