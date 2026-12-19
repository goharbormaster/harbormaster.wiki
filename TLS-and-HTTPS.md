# TLS and HTTPS

`harbormaster serve` speaks HTTPS when a certificate and key are configured, and plain HTTP otherwise.

## Quick start

```bash
harbormaster serve \
  --tls-cert /etc/harbormaster/server.crt \
  --tls-key /etc/harbormaster/server.key
```

or with environment variables:

```bash
export HARBORMASTER_TLS_CERT_FILE=/etc/harbormaster/server.crt
export HARBORMASTER_TLS_KEY_FILE=/etc/harbormaster/server.key
```

Both files are required together - setting only one refuses to start with a
clear error. Minimum TLS version is 1.2, and the session cookie is
automatically marked `Secure`.

## Ports

- Plain HTTP: `:8080` (default).
- TLS: `:8443` - an address still on port 8080 is moved to 8443
  automatically. Any other explicit port is kept.

## Reverse proxy alternative

Beyond loopback you can put nginx/Traefik/Caddy in front instead and keep
the server on `127.0.0.1:8080`. Forward `X-Forwarded-Proto` so generated
URLs use https. Both approaches work; direct TLS needs no proxy.

## Managing the certificate in the UI

**Settings → Server & Logging → TLS certificate**:

- Shows the served certificate: subject, issuer, expiry date and a
  warning/critical badge with days left.
- **Import certificate** - upload the PEM certificate and key. They are
  written to `<data-dir>/tls/server.crt` and `server.key` (key `0600`) and
  applied on the next server start (`requiresRestart`).
- **Thresholds** - warning/critical windows in days (default 30/14).

## Expiry alerts

The server checks the certificate every 6 hours and dispatches a barrelman
alert through the global scope when it enters the warning or critical
window (one alert per severity per day):

- warning: fewer than `warnDays` (default 30) remaining
- critical: fewer than `criticalDays` (default 14) remaining

## Troubleshooting

- **Starts on http despite the flags** - a persisted settings file can no
  longer clear flag-configured TLS; if it still happens, check you are
  running the rebuilt binary and that both flags are present.
- **Certificate not trusted** - use a CA-signed cert; self-signed certs
  need `-k`/`--insecure` in clients or the CA imported.
- **Browser warns after import** - restart the server; the old cert is
  still served until then (the UI shows "restart to apply").
