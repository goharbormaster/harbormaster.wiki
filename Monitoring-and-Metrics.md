# Monitoring and Metrics

The **Monitoring** view (header) visualizes the fleet at three scopes with KPI cards, charts and live trends. The same snapshot feeds the Prometheus exporter, so the dashboard and `/metrics` agree.

![Monitoring dashboard](images/monitoring.png)

## Scopes

- **Whole HarborMaster** - all clusters: totals for clusters, nodes, CPU
  and memory capacity, running jobs; breakdowns by status/platform/domain,
  nodes by role, job history by result, and a per-cluster capacity table.
- **Domain** - the same widgets for one domain's clusters
  (`domains:read` required).
- **Cluster** - configured capacity plus live utilization when the
  apiserver is reachable: CPU/memory gauges, running/total pods, a
  CPU+memory trend and the live node table.

## Where the numbers come from

- **Capacity** per cluster is the summed VM-pool allocation. Clusters with
  no VM pools (external/imported or bare-metal) are probed at most once a
  minute for the nodes' allocatable CPU/memory (one cheap nodes list,
  cached per cluster) - the table shows real hardware capacity and falls
  back to `n/a` only when the apiserver is unreachable.
- **Live utilization** in cluster scope comes from `/api/clusters/{id}/quick`
  (kubelet stats via metrics-server when present).
- Fleet aggregates come from `GET /api/monitoring/overview` (10s poll,
  server-cached snapshot).

## Prometheus exporter

`GET /metrics` serves Prometheus text exposition when enabled in
**Settings → Server & Logging** (`HARBORMASTER_PROMETHEUS_ENABLED`). It requires the same authentication as the API and returns 404 when disabled.

Series include cluster inventory gauges (nodes, CPU/memory, status), job
counts and durations, HTTP request counters/histograms, Go runtime/process
metrics, plugin and barrelman state. Scrape it from Prometheus:

```yaml
scrape_configs:
  - job_name: harbormaster
    authorization:
      credentials_file: /etc/prometheus/harbormaster.token
    static_configs:
      - targets: ["harbormaster.example.com:8080"]
```

## Tips

- Click a cluster in the capacity table to jump to its scope.
- Use domains to compare groups of clusters.
- The exporter is read-only and cheap: snapshots are cached (10s TTL) and
  singleflighted.
