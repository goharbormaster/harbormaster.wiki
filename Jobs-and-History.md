# Jobs and History

Every long-running operation in HarborMaster - deploy, clean, destroy,
start/stop/reboot, kubernetes upgrade, app install/update/uninstall, scale,
vulnerability scan, diagnostics - runs as a **job** with live logs and a
persisted history record.

![Jobs view](images/jobs.png)

## The Jobs view

Header → **Jobs** lists job history with filters:

- **Cluster**, **Domain**, **User**, **Result** (running/completed/failed/
  cancelled), **From/To** dates.
- Sortable columns, page size and paging.
- Each row shows action, state badge, duration and start time.
- Click the state badge to open the log tail of the job; click the user to
  see their details.

Filters and sorting apply to the JSON/CSV export too (`jobs:read`).

## Live job logs

While a job runs, the cluster detail page shows its log pane and progress
stage. Multiple operators can watch the same job; leaving the page does
not cancel it - operations use background contexts.

## Cancelling

Running jobs can be cancelled (`jobs:cancel`) from the cluster page or the
Jobs view. Cancel stops the job's context and its background commands.

## Job visibility

Job records carry the runner's identity (user, subject, provider, groups)
and cluster at start. Users with `settings:write` or `users:write` see
every job; others see their own jobs and jobs run by members of their
groups.

## Retention

History is bounded by **storage.jobsRetentionDays** (Settings → Server &
Logging; `HARBORMASTER_JOBS_RETENTION_DAYS`; 0 = unlimited): old records
are pruned at startup, on settings save and opportunistically after writes.

## Export

- **Export JSON** - full records plus recorded settings-change audit events
  (the latter only for `settings:read` holders).
- **Export CSV** - flat columns (id, cluster, clusterId, domain, user,
  subject, provider, action, appId, appName, state, startedAt, finishedAt,
  error, groups).

API: `GET /api/jobs`, `GET /api/jobs/export?format=json|csv`,
`GET /api/jobs/{id}`, `POST /api/jobs/{id}/cancel`.

## One job per cluster

Mutating cluster operations are serialized per cluster (`409` if one is
already running) - a deploy and a destroy cannot overlap on the same
cluster. App installs share the same job engine.
