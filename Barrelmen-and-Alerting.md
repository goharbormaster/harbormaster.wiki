# Barrelmen and Alerting

Barrelmen deliver HarborMaster alerts to notification channels (Slack,
Telegram, email, webhook, PagerDuty, Discord, syslog, ...). Configuration exists in three **independent scopes** - global, per domain, per cluster - and **there is no inheritance** between them.

## Scopes explained

- **Global** (Settings → Barrelmen): server-wide alerts - settings changes,
  plugin installs, TLS expiry, cluster events without a domain-specific
  scope.
- **Per domain** (Domains → domain detail): only that domain's alerts.
- **Per cluster** (cluster → Barrelmen tab): only that cluster's alerts.

If a scope should deliver, it must add and configure the barrelman
itself (same plugin, different connection values are common - e.g.
different Slack channels per scope), enable it, and have matching rules.

![Barrelmen view](images/barrelmen.png)

## Adding a barrelman

1. Install the plugin binary (Barrelmen view → Install, or
   `harbormaster barrelman install <repo-or-name>`; `barrelmen:manage`).
2. Open the scope editor, add the barrelman, fill its connection fields
   (webhook URL, bot token, chat ID, SMTP...).
3. Use **Send test alert** to verify delivery.
4. Add **routing rules**: match events (job.started, job.failed,
   autoscaler.scale-up, vuln.scan-completed, tls.certificate-expiring...),
   severities (info/warning/critical), clusters/domains, and targets
   (which barrelmen receive it).
5. Optionally set a **message template** and **reminder interval**.

## Message templates

The host renders a template into `alert.Body` before delivery; titles stay
as generated. Typical placeholders: cluster name, event, severity, job
action, error text.

## What generates alerts

- Job lifecycle (started, completed, failed, cancelled)
- Cluster imported/deleted/degraded/recovered, power on/off, settings saved
- App install/update/uninstall results (`app.installed`,
  `app.install-failed`, `app.updated`, `app.uninstalled`)
- Node actions (cordon, uncordon, drain, remove)
- Autoscaler scale events
- Vulnerability and Pluto scan completion
- TLS certificate nearing expiry (warning/critical at configured days)
- Administration: users, groups, API tokens, Quartermaster credentials,
  settings and directory group mapping
- Failed sign-ins and lockouts (`auth.login-failed`, `auth.locked-out`)
- Barrelman delivery failures (`barrelman.delivery-failed`)
- Drydock/barrelman plugin installs and removals, bare-metal host changes,
  domain records

## Delivery behavior

Failures never fail the underlying job: the host retries once and logs
delivery errors with rule/target context. Delivery counts are exported on `/metrics` and summarized in Monitoring.

## Permissions

`barrelmen:read|write` (global), `barrelmen:domain:read|write`,
`barrelmen:cluster:read|write`, plus `barrelmen:manage` for plugin
install/remove.

## Troubleshooting

- No alerts? Check the scope is **enabled**, a rule matches the event, and
  the target list includes your barrelman.
- Test alert fails? The error text from the channel (Slack 404, Telegram
  chat not found, SMTP auth) is shown - it is usually a token/channel
  mismatch.
- Domain-scoped alerts not firing? The cluster must resolve to that domain
  (see [Domains](Domains)).
