# OIDC Cluster Connections

Connect a Kubernetes cluster whose API server authenticates via OIDC exec credentials, and let HarborMaster broker the refresh.

## When you need it

The kubeconfig has an `exec:` credential plugin (`kubelogin`, `aws`,
`gcloud`, `oidc-login`, ...) instead of a static token. HarborMaster can't
run those plugins itself, so it brokers the OIDC login and injects the
resulting token.

## Connecting

Cluster Management → **Add Cluster** → the OIDC/exec path (`POST
/api/clusters/oidc/connect`):

1. Provide the cluster name, server URL, issuer, client ID (and optional
   CA data / insecure skip verify).
2. HarborMaster registers the cluster and starts the broker login flow.
3. Sign in at the IdP when prompted; the redirect returns to the broker
   callback.
4. The cluster becomes usable with the brokered token; refresh tokens are
   kept in the credential store and renewed as needed.

Permissions: `clusters:create` to connect, `clusters:read` to use.

## Exec-plugin kubeconfigs (without broker)

If your kubeconfig already contains a working exec credential and you just
want HarborMaster to inspect it, import it normally - the exec plugin runs
on the server if installed there (cloud CLIs ship in the Docker image).

Static OIDC tokens (`id-token`/`id_token` in the kubeconfig) import
cleanly too.

## Apiserver OIDC at provision time

Separate feature: when *creating* a cluster you can enable OIDC on its
apiserver (issuer, client ID, username/groups claims). Users then log into
that cluster with IdP tokens. Configure it in the create form's OIDC section
(provider app fields drive the flags).

## CLI

```bash
harbormaster cluster oidc connect --name demo --server https://api.example.com --issuer https://idp/realms/x --client-id harbormaster
```

(Exact flags: `harbormaster cluster --help`.)

## Troubleshooting

- **401 from the cluster** - token expired and broker refresh failed; re-run
  the connection to re-login.
- **Redirect mismatch** - register the exact broker callback URL at the IdP.
- **x509 errors** - provide the CA data or enable insecure skip verify for
  the cluster connection only (not globally).
