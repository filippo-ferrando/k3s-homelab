# kube-prometheus-stack

Prometheus, Grafana, Alertmanager, node-exporter, kube-state-metrics and the Prometheus operator. Prometheus picks up every ServiceMonitor/PodMonitor in every namespace (no label selector).

- **Namespace:** `monitoring`
- **URLs:** `https://stats.internal.fferrando.cc` (Grafana, LAN), `https://status.fferrando.cc` (public shared dashboards only, Cloudflare tunnel)

## Files

| File | Wave | Description |
|---|---|---|
| `namespace.yaml` | -3 | Namespace. |
| `application.yaml` | -1 | Argo CD Application for the chart, with values from this repo. `ServerSideApply=true` for the large CRDs. |
| `values.yaml` | - | Prometheus retention 3d / 3GiB on 7Gi `longhorn-single-replica`, memory request 1Gi / limit 2Gi (see [Prometheus sizing](#prometheus-sizing)), cluster-wide monitor selection. k3s runs every control-plane component in one process, so the `apiserver` job and each node's kubelet `/metrics` expose the same metric families: heavy apiserver/etcd/workqueue histograms are dropped on both jobs, control-plane families (`apiserver_*`, `etcd_*`, `scheduler_*`, `workqueue_*`, `rest_client_*`, controller metrics) are dropped on the `kubelet` job, and node-local families (`kubelet_*`, `storage_operation_*`, `csi_operations_*`, `prober_*`) plus `scheduler_plugin_execution_duration_seconds_bucket` are dropped on the `apiserver` job. The chart's apiserver SLO rule groups (`kubeApiserverAvailability`, `kubeApiserverBurnrate`, `kubeApiserverHistogram`, `kubeApiserverSlos`) are disabled: they use 30d windows on a 3d retention and the availability group took about 80s per evaluation. The `kubeScheduler`, `kubeControllerManager` and `kubeProxy` monitors are disabled: k3s embeds these components in the k3s process (no pods, metrics bound to `127.0.0.1`), so the chart's Services had no endpoints and the `absent()` alerts `KubeSchedulerDown`, `KubeControllerManagerDown` and `KubeProxyDown` fired permanently. node-exporter runs as root with SELinux type `spc_t` + `DAC_READ_SEARCH` so filesystem metrics work on `--selinux` k3s nodes. Grafana has persistence and `allow_embedding: true`, the dashboard sidecar maps the `grafana_folder` annotation to a Grafana folder (`folderAnnotation` + `foldersFromFilesStructure`), and `dashboards/home.yaml` is the default home dashboard. Resource limits for every component. |
| `certificate.yaml` | 2 | Certificate for `stats.internal.fferrando.cc`. |
| `ingressroute.yaml` | 2 | Internal Grafana route with the `grafana-ui-deny-frame` middleware. |
| `ingressroute-public.yaml` | 2 | Public route on `cf-public` that matches **only** `/public-dashboards/`, `/api/public/` and `/public/`. Login, `/d/*`, the datasource API and Explore never leave the LAN. |
| `middleware-grafana-embed-headers.yaml` | - | `grafana-public-embed` (CSP `frame-ancestors https://fferrando.cc`) and `grafana-ui-deny-frame` (`X-Frame-Options: DENY`). Framing is controlled per route here, because Grafana's own header is disabled. |
| `middleware-ratelimit-grafana-public.yaml` | - | 300/min (burst 150) per `Cf-Connecting-Ip`. A shared dashboard makes about 55 requests per load, too many for the standard 60/min limit. |
| `networkpolicy.yaml` | - | Ingress only from `monitoring` and Traefik. |
| `dashboards/` | - | Private dashboards, one ConfigMap each, grouped by sector. See [Dashboards](#dashboards). |
| `dashboard-homelab-public.yaml` | - | Anonymized dashboard for public sharing, derived from the former single overview dashboard. Every query aggregates away node/IP/namespace/pod/PVC/DB labels (the CNPG backup panels keep only the `cronjob` name). |
| `dashboard-portfolio-public.yaml` | - | Public, anonymized portfolio pod dashboard, embedded on the `fferrando.cc` homepage. |

## Dashboards

Every file in `dashboards/` is a ConfigMap labelled `grafana_dashboard: "1"`. The `grafana_folder` annotation sets the Grafana folder; `home.yaml` has no annotation and stays in General. All private dashboards carry the `homelab-sector` tag, which feeds the "Homelab" links dropdown at the top of each one (time range is kept when switching).

| Folder | File | UID | Content |
|---|---|---|---|
| General | `home.yaml` | `dccd1a3b-...` (unchanged) | Homelab Overview, the landing page: cluster status, one status tile per sector that links to its dashboard, firing alerts, pods not ready, node table. |
| 1. Cluster Health | `cluster/nodes.yaml` | `homelab-nodes` | CPU, memory, requests committed, load per core, filesystem and inodes, disk IO, network errors, temperature, NTP offset, pods per node, pressure conditions, kured. |
| 1. Cluster Health | `cluster/workloads.yaml` | `homelab-workloads` | Degraded Deployments/StatefulSets/DaemonSets, CrashLoopBackOff, OOM kills, failed Jobs, restarts, waiting and terminated containers, top pods, CPU throttling, memory vs limit. `$namespace` filter. |
| 2. Storage | `storage/longhorn.yaml` | `homelab-longhorn` | Volume robustness, disks, engine state, node storage used vs scheduled, volume size, IOPS/throughput/latency, manager and instance-manager resources. |
| 2. Storage | `storage/pvc.yaml` | `homelab-pvc` | PVC usage and inodes, PVCs not Bound, 7-day fill projection (`predict_linear`). |
| 2. Storage | `storage/smartctl.yaml` | `homelab-smartctl` | Physical disks only (Longhorn iSCSI volumes, `scsi_vendor="IET"`, are filtered out): SMART health, temperature, reallocated and pending sectors, capacity, power-on time, non-zero error attributes. |
| 3. Data | `data/cnpg.yaml` | `homelab-cnpg` | Instances, primary, replicas, replication lag, connections vs `max_connections`, TPS, cache hit ratio, rows, deadlocks, WAL, XID age, checkpoints, operator reconciles. |
| 3. Data | `data/backups.yaml` | `homelab-backups` | Borg status, age, duration, step exit codes and Pushgateway freshness; Postgres backup and restore-test CronJobs; Longhorn backups. |
| 4. Network | `network/traefik.yaml` | `homelab-traefik` | Requests, 4xx/5xx ratio, per-namespace traffic and errors, latency percentiles, connections, bandwidth, config reloads, served TLS certs. |
| 4. Network | `network/cloudflared.yaml` | `homelab-cloudflared` | Tunnel HA connections, edge locations, requests and errors, status codes, QUIC RTT and loss, origin latency, `cf-public` entrypoint. |
| 4. Network | `network/certificates.yaml` | `homelab-certificates` | cert-manager certificates (expiry, renewal, ready), ClusterIssuers, ACME requests, controller errors. |
| 5. Security | `security/falco.yaml` | `homelab-falco` | Events by priority, rule, namespace, node and pod; kernel and output drops; Falcosidekick pipeline; Falco resources. |
| 5. Security | `security/lastgasp.yaml` | `homelab-lastgasp` | Agents, incidents, packets, buffers, server health, logins. `$host` filter. |
| 5. Security | `security/access.yaml` | `homelab-access` | SealedSecrets sync and unseal errors, Traefik 401/403 and 429 per namespace, Kubernetes API 401/403, Argo CD and lastgasp logins. |
| 6. Monitoring | `monitoring/prometheus.yaml` | `homelab-prometheus` | Firing and pending alerts, down targets, scrape duration and series per job, head series, TSDB size vs retention, rule failures, Alertmanager notifications, monitoring stack resources. |
| 7. Platform | `platform/argocd.yaml` | `homelab-argocd` | Applications by sync and health status, failed syncs, reconcile time, Git requests, repo server and controller health. |
| 7. Platform | `platform/operators.yaml` | `homelab-operators` | Controller Deployments and restarts, KEDA scalers, CronJobs (descheduler, Longhorn, backups, Renovate), CNPG and cert-manager controller errors, evicted pods. |
| 8. Applications | `applications/services.yaml` | `homelab-services` | One row per app namespace: pods, restarts, CPU, memory, PVC, Traefik req/s, 5xx ratio, p95. A click on the namespace opens Service Detail. |
| 8. Applications | `applications/service-detail.yaml` | `homelab-service-detail` | One application (`$namespace`): pods, resources vs requests/limits, throttling, network, PVC, HTTP codes, latency, routes. |
| 8. Applications | `applications/forgejo.yaml` | `homelab-forgejo` | Forgejo `/metrics` (repositories, users, issues), HTTP via Traefik, runtime, `forgejo` database. |
| 8. Applications | `applications/forgejo-runners.yaml` | `homelab-forgejo-runners` | KEDA queue, active runners, success ratio, OOM kills, runner CPU/memory, Job duration, start delay, ephemeral storage. |
| 8. Applications | `applications/kubecraft.yaml` | `kubecraft-overview` | kubecraft servers, players, resources, manager and mc-router metrics. |

Applications without native metrics (Vaultwarden, Jellyfin, HedgeDoc, LibrePhotos, RomM, Filebrowser, Vibravid, Anvil, Portfolio, Renovate) are covered by kube-state-metrics, cAdvisor, kubelet volume stats and Traefik per-service metrics. Traefik names services `<namespace>-<route>-<hash>@kubernetescrd`; the Applications dashboards map them back to a namespace with `label_replace`, listing hyphenated namespaces (`anvil-website`, `forgejo-runner`, ...) explicitly. A new hyphenated app namespace must be added to that regex and to the namespace list in `applications/services.yaml`.

Scrape targets added for these dashboards: Argo CD (`infrastructure/argocd/values.yaml`), CNPG operator (`infrastructure/cloudnative-pg`), sealed-secrets (`infrastructure/sealed-secrets`), cloudflared (`infrastructure/cloudflared/podmonitor.yaml`) and Forgejo (`apps/forgejo/servicemonitor.yaml`).

Dashboards are GitOps-managed: edits made in the UI are lost on restart. Export the JSON and update the ConfigMap instead. The Grafana admin password must be changed on first login. See `notes/guides/app_config.md`.

## Prometheus sizing

Grafana queries Prometheus with a 30s timeout. Range queries stay fast only while recent TSDB blocks fit in page cache, because the volume is `longhorn-single-replica` on HDD (15 to 35 ms per read). Prometheus 3 sets `GOMEMLIMIT` from the container memory limit, so the limit must cover the Go heap plus page cache for the blocks.

At a 1Gi limit with about 186k head series, the heap used about 820Mi, the working set sat at the limit, Prometheus read about 2.3 MB/s from disk continuously, and dashboard queries took 10 to 30s or timed out. The fix was the 2Gi limit, the per-job drops of the k3s duplicate metric families and the removal of the apiserver SLO rule groups (see `values.yaml`).

Checks when dashboards get slow again (Prometheus & Alerting dashboard, or Explore):

| Query | Healthy |
|---|---|
| `prometheus_tsdb_head_series` | well below the level that last caused trouble (186k at 1Gi) |
| `container_memory_working_set_bytes{pod="prometheus-kube-prometheus-stack-prometheus-0",container="prometheus"}` | clearly below the 2Gi limit |
| `rate(container_fs_reads_bytes_total{pod="prometheus-kube-prometheus-stack-prometheus-0"}[30m])` | close to 0 |
| `max(prometheus_rule_group_last_duration_seconds)` | a few seconds at most |
| `increase(prometheus_rule_group_iterations_missed_total[1d])` | 0 |
| `topk(10, count by (job)({__name__=~".+"}))` | shows which job to trim |

In Grafana logs, `Client.Timeout exceeded while awaiting headers` on `/api/v1/query_range` means Prometheus is the bottleneck, not Grafana.
