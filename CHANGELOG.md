# Changelog

Major changes to the homelab only: new deployments, removed services and architecture-level decisions.
Small fixes, typos and Renovate version bumps are left out; `git log` has those.
Newest first.

---

## 2026-12-30: Cascading deletion for stateless Helm services

**What**
- Added `resources-finalizer.argocd.argoproj.io` to the `descheduler`, `kured`, `keda`, `falco`, `pushgateway` and `lastgasp` Applications.

**Why**
- Pruning an `Application` without the finalizer removes only the `Application` and leaves the chart's resources running as orphans. Components that hold data, CRDs or keys, plus `traefik` and `kube-prometheus-stack`, stay without it on purpose, see "GitOps" in `README.md`.

---

## 2026-12-21: SMART disk monitoring

**What**
- `infrastructure/prometheus-smartctl-exporter`: `prometheus-smartctl-exporter` chart in `monitoring`, with ServiceMonitor (`instance` relabeled to the node IP), alert rules and the `storage/smartctl` Grafana dashboard.
- `ansible/provision/08_smart.yml`: installs `smartmontools` on every node and configures `smartd` to schedule a short self-test daily at 02:00 and a long self-test on the first Sunday of the month at 00:00.

**Why**
- Drive failures on the nodes were only visible after the fact. The exporter exposes SMART health and attributes to Prometheus.
- The exporter only reads SMART data and never starts a self-test, so the self-test log stays empty without a scheduler on the host. `smartd` is the native scheduler and needs no privileged pod.

---

## 2026-12-02: k3s control-plane monitors disabled

**What**
- `kubeScheduler`, `kubeControllerManager` and `kubeProxy` set to `enabled: false` in the kube-prometheus-stack values. This removes their Services, ServiceMonitors and alert rules.

**Why**
- `KubeSchedulerDown`, `KubeControllerManagerDown` and `KubeProxyDown` fired as critical alerts since install. k3s runs these components inside the k3s process, not as pods, and binds their metrics ports to `127.0.0.1`. The chart's Services select pods that don't exist, have no endpoints, and the `absent(up{job=...})` alerts fire.
- Scraping them would need `bind-address=0.0.0.0` on every node plus firewall rules for 10257/10259/10249. Their metric families are already exposed by the `apiserver` and `kubelet` jobs.

---

## 2026-12-02: Prometheus query latency fix

**What**
- Prometheus memory request 512Mi to 1Gi, limit 1Gi to 2Gi.
- k3s duplicate metric families are kept on one job only: control-plane families (`apiserver_*`, `etcd_*`, `scheduler_*`, `workqueue_*`, `rest_client_*`, controller metrics) are dropped on the `kubelet` job, node-local families (`kubelet_*`, `storage_operation_*`, `csi_operations_*`, `prober_*`) and `scheduler_plugin_execution_duration_seconds_bucket` are dropped on the `apiserver` job.
- Chart rule groups `kubeApiserverAvailability`, `kubeApiserverBurnrate`, `kubeApiserverHistogram` and `kubeApiserverSlos` are disabled. `kubernetes-system-apiserver` alerts stay on.
- New "Prometheus sizing" section in `infrastructure/kube-prometheus-stack/README.md` with the checks to run when dashboards slow down.

**Why**
- Grafana panels on `stats.internal.fferrando.cc` took 10 to 30s or failed with `Client.Timeout exceeded` from the Prometheus datasource. Grafana itself was idle.
- Prometheus ran at its 1Gi limit (about 820Mi Go heap, 186k head series after the new scrape targets of the sectorized dashboards), so TSDB blocks did not fit in page cache. It read about 2.3 MB/s from the Longhorn volume on HDD, and every range query waited on cold reads.
- About 47k series on the `kubelet` job duplicated the `apiserver` job. The Secrets & Access 401/403 panel (`apiserver_request_total` without a job filter) counted every request twice.
- The 30d apiserver SLO rules run on a 3d retention: `code_verb:apiserver_request_total:increase30d` took about 80s per evaluation and the burnrate group missed about 240 iterations per day.

---

## 2026-12-02: Sectorized Grafana dashboards

**What**
- The single 78-panel "K3s Homelab Overview" ConfigMap is split into 20 private dashboards under `infrastructure/kube-prometheus-stack/dashboards/`, one ConfigMap each, in Grafana folders by sector: `1. Cluster Health` (Nodes, Workloads), `2. Storage` (Longhorn, PVC Capacity), `3. Data` (CNPG Databases, Backups), `4. Network` (Traefik Ingress, Cloudflare Tunnel, Certificates), `5. Security` (Falco, lastgasp, Secrets & Access), `6. Monitoring` (Prometheus & Alerting), `7. Platform` (Argo CD, Operators & Autoscaling), `8. Applications` (Services Overview, Service Detail, Forgejo, Forgejo CI Runners, kubecraft).
- A "Homelab Overview" landing page keeps the old dashboard UID and is the Grafana default home dashboard. It shows one status tile per sector, each linking to the sector dashboard.
- Every existing panel was moved to a sector dashboard; new panels cover node load, IO, temperature and clock offset, workload health, Longhorn performance, PVC fill projection, Postgres TPS/cache/WAL, Borg step exit codes, per-application traffic and latency, certificates, alerts and Argo CD.
- Grafana sidecar: `folderAnnotation: grafana_folder` with `foldersFromFilesStructure`.
- New scrape targets: Argo CD (all components), CNPG operator, sealed-secrets, cloudflared (PodMonitor) and Forgejo (`/metrics` behind a sealed bearer token, since the route is public). NetworkPolicies admit Prometheus where needed.

**Why**
- The single dashboard was slow to load and covered only part of the cluster. Argo CD, the Cloudflare tunnel, sealed-secrets, the CNPG operator and the applications had no view at all.
- Applications without native metrics are now covered generically (kube-state-metrics, cAdvisor, volume stats, Traefik per-service metrics) through one table and a drill-down dashboard.

---

## 2026-12-01: Self-hosted Renovate for the Forgejo repositories

**What**
- New app `apps/renovate`: Renovate 45.10.0 as an hourly CronJob (`15 * * * *`, `concurrencyPolicy: Forbid`) in the `renovate` namespace (PSS `restricted`).
- Platform `forgejo` against the in-cluster Service (`gitUrl: endpoint`), so API calls and clones skip the Cloudflare tunnel and its rate limit.
- Repository selection by access: `autodiscover` processes every repository the `renovate` Forgejo user can push to. A repository is added by adding the bot as a collaborator; the first run opens an onboarding PR with `config:recommended`.
- Docker `hostRules` with the bot token for images in the Forgejo registry (`git.fferrando.cc`, `git.internal.fferrando.cc`).
- SealedSecret `renovate-credentials`: Forgejo token and an optional github.com token for release notes and GitHub datasources.
- `apps/forgejo/networkpolicy.yaml` admits the `renovate` namespace.

**Why**
- The hosted Renovate app only covers the GitHub repositories. The projects hosted on Forgejo had no automated dependency updates.
- Selection through collaborator access keeps the list of repositories out of Git: adding or removing one is a Forgejo setting, not a commit.

---

## 2026-11-28: Shared Actions cache for the cluster runners

**What**
- New `apps/forgejo-runner/cache-server.yaml`: Deployment `forgejo-runner-cache` running `forgejo-runner cache-server` (runner 13.2.2) on a 20Gi `longhorn-single-replica` PVC, Service on 4001.
- The runner config sets `cache.external_server` to that Service. Each runner pod's cache proxy forwards `actions/cache` requests to it, authenticated with the existing runner secret (`cache.secret_url: file:/secrets/token`).
- Network policy: runner pods may reach the cache server on 4001; the cache server accepts only runner pods.
- Retention is the cache server's built-in GC (newest entry per key, unused entries removed after 7 days).

**Why**
- Each one-job runner pod ran an internal cache server on its emptyDir, so caches were deleted at pod exit and `actions/cache@v4` never restored anything.

---

## 2026-11-27: Forgejo Actions runners on the cluster (KEDA)

**What**
- New infrastructure component `infrastructure/keda`: KEDA 2.21.1 (Helm, namespace `keda`, wave -2), operator metrics with a ServiceMonitor.
- New app `apps/forgejo-runner`: a KEDA `ScaledJob` with the `forgejo-runner` scaler. KEDA polls Forgejo for pending jobs with the `docker` label and starts one Job per pending job, at most 4 at a time. Each Job runs `forgejo-runner one-job` (runner 13.2.2) with a privileged Docker-in-Docker native sidecar limited to 4 CPU / 4Gi. dockerd creates the CI containers under the sidecar's own cgroup (`--cgroup-parent`): privileged containers share the host cgroup namespace, and by default the CI containers landed in `/sys/fs/cgroup/docker` at the node root, unlimited (seen as an 8-core spike on balthazar). No pods run while the queue is empty.
- One shared runner identity (`k3s`), registered offline with a shared secret. Credentials and the KEDA admin token are in one SealedSecret.
- The ScaledJob uses `rollout.strategy: gradual`, so a change to it no longer deletes running Jobs (and their CI jobs).
- The external VM runner stays registered with the same label; a job runs on whichever runner takes it first.
- `apps/forgejo/networkpolicy.yaml` admits the `forgejo-runner` and `keda` namespaces.
- The runner egress policy allows the Traefik pods on 8443, so CI jobs reach the registry at `git.internal.fferrando.cc` (it resolves to the ServiceLB node IPs, which the LAN exclusion blocked).
- `ci/check_manifests.py` now scans `ScaledJob` pod templates; the runner ScaledJob is allowlisted for `privileged`.
- Falco exceptions for the runners (`rules-forgejo-runner.yaml`): CI job containers inside DinD carry no k8s metadata, so they are matched by their cgroup path (`.scope/ci/<docker id>`) and exempted from "Drop and execute new binary" and from `systemd-sysusers` reading `/etc/shadow`. `dockerd` in the `dind` sidecar is exempted from "Clear Log Activities" (layer extraction under `/var/lib/docker`) and "Packet socket created in container". The KEDA operator, admission webhooks and metrics apiserver join the k8s API allowlist.
- The Grafana overview dashboard gains a "Forgejo CI Runners" row: pending jobs, active runners, succeeded/failed Jobs, OOM kills, KEDA scaler errors, runner pods per node, CPU and memory per runner against the limits, and Job duration.

**Why**
- CI ran on one VM runner, one job at a time. The cluster has idle capacity, and parallel jobs shorten pipelines.
- KEDA with ephemeral Jobs uses no resources while idle and gives every CI job a clean Docker daemon. A static pool of 4 runners would hold 4 DinD daemons around permanently.
- `forgejo-runner` has no Kubernetes backend, so DinD (and a `privileged` namespace) is required in any setup.

---

## 2026-11-16: Weekly CNPG backups with an automated restore test

**What**
- CronJob `pg-backup` (`apps/database`, Sunday 05:30): logical backup of every database on `homelab-db` (`pg_dump -Fc` per database plus globals without role passwords) to a new NFS PVC on `casper:/mnt/vault/data/backups/pg_db`. Keeps 8 weekly backups.
- CronJob `pg-restore-test` (Sunday 06:30): restores the newest backup into a throwaway Postgres inside the pod and fails unless every table's row count matches the manifest recorded in the dump's own snapshot. Also fails if the newest backup is older than 8 days.
- New read-only role `backup` (`pg_read_all_data`), password in a SealedSecret.
- `ansible/provision/06_nfs.yml` creates the backup directory, owned by uid 26.
- The Grafana "Host & DB Backups" row (overview and public dashboards) gains status, age and duration panels for both CronJobs, from kube-state-metrics. The unused `backup_dump_bytes` query was removed.

**Why**
- The database had no scheduled backup, only a manual `pg_dump` procedure.
- A backup counts only if it restores, so the restore is tested every week rather than assumed.
- CNPG's native backups need an object store (Barman Cloud plugin) or VolumeSnapshots plus a Longhorn backup target, and neither exists here. Plain dump files on NFS also end up in the existing Borg backup of `/mnt/vault`.

## 2026-11-10: lastgasp 0.2.0 and journal shipping

**What**
- lastgasp chart and images moved from `0.1.5` to `0.2.0`.
- Agents now ship the node journal (`warning` and more severe, 200 lines/s) through the `lastgasp-agent-journal` image, reading `/run/log/journal` only (`persistent: false`). Agent memory limit raised from 128Mi to 192Mi for journalctl.
- Server records are capped at 2GiB (`retainBytes`) in addition to the 720h retention.
- Not enabled: `agent.pmsg` (the AlmaLinux kernel has no `CONFIG_PSTORE_PMSG`) and `server.netconsole` (needs the server pinned to one node and per-node `modprobe.d` config).

**Why**
- Userspace errors before a hang (OOM kills, systemd unit failures, storage errors) were not captured. The nodes keep the journal in RAM only, so it was lost on every reboot.
- The lastgasp database shares `homelab-db` with other apps; a size cap bounds its growth.

## 2026-11-06: RomM

**What**
- New app `apps/romm`: RomM 5.4.1 (ROM manager), internal only at `rom.internal.fferrando.cc` (namespace `romm`, PSS `restricted`).
- Database on the shared CNPG cluster (`ROMM_DB_DRIVER=postgresql`, role and database `romm`) instead of the MariaDB container of the upstream compose; the database NetworkPolicy admits the `romm` pod on 5432.
- ROMs and BIOS files come from the NFS `data` share: only `Filippo/Games/Roms` and `Filippo/Games/Bios` are mounted, as `/romm/library/roms` and `/romm/library/bios`.
- Runs as the image's `romm` user (uid 1000) with a read-only root filesystem. The stock entrypoint works unchanged once `/tmp` and `/etc/nginx/conf.d` are emptyDirs. Service env var injection is disabled (`enableServiceLinks: false`): the `romm` Service would set `ROMM_PORT`, which RomM uses as its listen port. Resources, assets, config and the internal Valkey data live on one `longhorn` PVC (10Gi).
- Egress to the internet for the keyless metadata providers (Hasheous, LaunchBox, PlayMatch).

**Why**
- Browse and play the ROM collection already stored on the NAS. CNPG avoids running a second database engine in the cluster.

## 2026-11-05: anvil website

**What**
- New app `apps/anvil`: the anvil project website, served at `anvil.fferrando.cc` through the Cloudflare tunnel (namespace `anvil-website`, PSS `restricted`).
- Same layout as `apps/portfolio`: unprivileged nginx (uid 101), read-only root filesystem, per-visitor rate limit on the public IngressRoute, ingress only from Traefik.
- The image `git.fferrando.cc/anvil/website:<YYYYMMDD-HHMM>` is built by CI in the `anvil/website` repository and pushed to the Forgejo registry; Renovate bumps it with the same date-tag versioning rule as the portfolio.

**Why**
- anvil needed a public landing page. A prerendered static site needs no database, no egress and no persistent storage.

## 2026-10-29: App hardening and vibravid persistence

**What**
- filebrowser, hedgedoc, jellyfin, vaultwarden and vibravid run non-root with a read-only root filesystem and all capabilities dropped; their namespaces now enforce PSS `restricted`. Writable runtime paths are emptyDirs.
- filebrowser and vaultwarden listen on 8080; their Services still expose 80.
- vibravid: the DB, Django secret key, `Conf`, cache and downloaded tools are mounted from subPaths of the `vibravid-config` PVC at the paths the upstream `docker-compose.yml` persists. The root entrypoint is bypassed.

**Why**
- Trivy findings in the GitHub Security tab (KSV-0014, KSV-0012, KSV-0117 and related).
- vibravid's `VIBRAVID_CONFIG_DIR`/`DB_DIR`/`LOGS_DIR` env vars are docker-compose host-side variables that the app never reads: its SQLite DB and settings lived in the container layer and were lost on every restart.

## 2026-10-17: Jellyfin on the main home LAN

**What**
- New Traefik entrypoint `home-lan` (8444), exposed on ServiceLB. Only the `jellyfin-internal` IngressRoute is bound to it.
- OPNsense forwards WAN `443` (source `192.168.1.0/24`) to `192.168.10.102:8444`; Cloudflare DNS points `jellyfin.internal.fferrando.cc` at the OPNsense WAN IP (DNS only).

**Why**
- Devices on the main home LAN (TV) streamed through the Cloudflare Tunnel. They now reach Jellyfin directly, without exposing any other `*.internal` service.

## 2026-10-12: Pushgateway persistence

**What**
- The Pushgateway writes its metrics to `/data/pushgateway.data` (every minute) on a 100Mi `longhorn-single-replica` PVC.

**Why**
- Metrics were kept only in memory. A Kured reboot after patching rescheduled the pod and wiped all Borg backup metrics; Grafana showed no data until the next backup run.

## 2026-10-12: CI on every push and pull request

**What**
- Added `.github/workflows/ci.yml` with six jobs: gitleaks over the full Git history, a repo policy check (`ci/check_manifests.py`), strict kubeconform on all manifests, `helm template` of every chart Application plus kubeconform on the output (`ci/render_charts.py`), an Ansible syntax check, and a report-only trivy misconfiguration scan uploaded to the GitHub Security tab.
- `.gitleaks.toml` allows SealedSecret ciphertext by value pattern, so a plaintext secret in a sealed-secret file is still caught.
- `ansible/requirements.yml` pins the Ansible collections.
- Actions are pinned to commit SHAs and tools to exact image tags; Renovate updates them, including the `pip` pins and the Helm version through two new custom managers.
- Pinned `redis:alpine` to `redis:8.10.2-alpine` in LibrePhotos (the version already running).

**Why**
- Changes, including Renovate PRs, reached the cluster without any check: a broken chart bump or a plaintext Secret would only show up after Argo CD applied it.
- The repo is public: the first full-history scan confirmed that no secret has ever been committed (all 36 matches were SealedSecret ciphertext).

## 2026-10-11: Ansible split, firewall and NFS lockdown, k3s upgrades

**What**
- Split the four monolithic playbooks into `ansible/provision/01..07` (os, firewall, tailscale, k3s, argocd, nfs, backups) and `ansible/maintenance/` (patch_os, upgrade_k3s, prune_images), with `site.yml` and `patch_cluster.yml` as entry points. Every playbook is idempotent; the Tailscale and Kured-sentinel tasks no longer report changes on every run.
- Firewall: only the node IPs, pod/service CIDRs and `tailscale0` are trusted. The rest of the LAN keeps `ssh`, `cockpit`, `6443` and the ServiceLB ports; kubelet, etcd, flannel and NFS are closed to it.
- NFS: the rw shares are exported only to the node IPs, and `/mnt/vault` is exported `ro,root_squash` only to the backup host.
- k3s is pinned (`k3s_version` in `group_vars/all.yml`). `patch_cluster.yml` now also upgrades it, node by node, and Renovate opens one PR per Kubernetes minor. New installs run with `--secrets-encryption`.
- Argo CD bootstrap is skipped when Argo CD already exists, so a re-run can't fight its self-management.
- Fixed the backup playbook's host (`magi.rdfilippo.homelab` did not exist; it now targets the new `borg_backup` group).

**Why**
- Any LAN device could reach every node port, and write to the NFS shares as root.
- `dnf update` never upgraded k3s: the binary isn't an RPM.
- Smaller playbooks can be run and tested one concern at a time.

## 2026-10-11: Argo CD manages itself

**What**
- Added the `argocd` Application (`infrastructure/argocd/application.yaml`, wave -5) for the `argo-cd` Helm chart `10.9.0` (Argo CD `v3.5.2`, the version already running), with `infrastructure/argocd/values.yaml`.
- Moved `server.insecure` from the hand-written `argocd-cmd-params-cm` in `argocd-ingress.yaml` into the chart values.
- `ansible/02_bootstrap_cluster.yml` now renders the same chart, version and values with `helm template` instead of applying the floating `stable` manifest.
- Prune is disabled and there is no resources finalizer, so Argo CD can't delete itself.
- One-time migration: the chart's pod selectors differ from the upstream manifests' (and are immutable), so the old Deployments/StatefulSet were deleted with `--cascade=orphan` before the first sync.

**Why**
- Argo CD was installed once from the floating `stable` manifest and never upgraded or tracked in Git.
- The Helm chart matches how every other infrastructure component is deployed (Application + `values.yaml`) and lets Renovate track it.

## 2026-10-10: Security hardening pass

**What**
- Added **egress** NetworkPolicies to every app namespace and to `cloudflared`. Each namespace can now reach only DNS, its own pods, the CNPG cluster on 5432 (if it uses the DB) and, where needed, the public internet. Private ranges (LAN/NAS, nodes, pod/service CIDRs, tailnet) are excluded.
- Made `apps/database/networkpolicy.yaml` stricter. Port 5432 now accepts only the specific pods that hold DB credentials (matched by namespace and pod label), not whole namespaces. For kubecraft this is the manager only, because game servers run user code.
- Disabled Traefik cross-namespace references (`allowCrossNamespace: false`). The shared rate-limit middleware in the `traefik` namespace was removed, and each app now defines its own `public-ratelimit` middleware.
- Set resource requests and limits on every pod, including Helm-managed ones (cert-manager, CNPG operator, Falco, kube-prometheus-stack, kured, pushgateway, sealed-secrets, Traefik).
- Set `primaryUpdateMethod: switchover` on the CNPG cluster.
- Lastgasp agents no longer run privileged. `/dev/kmsg` is now handed to them as a device resource by the new `generic-device-plugin` DaemonSet.

**Why**
- A security audit found that a compromised pod could reach anything on the LAN or in the cluster. Egress rules limit the blast radius.
- Cross-namespace middlewares let any namespace attach to another namespace's objects.
- Pods without limits could starve nodes.
- During a rolling update, CNPG restarted the primary in place and blocked writes for about 3 minutes. Switchover promotes a replica first.

## 2026-10-09: kubecraft (Minecraft server manager)

**What**
- Deployed kubecraft from its own Helm chart, published on the Forgejo OCI registry, into the `minecraft` namespace. It has a CNPG database, a public management UI at `mine.fferrando.cc` (with a rate limit on the login path), mc-router as a LoadBalancer with scale-to-zero after 15 minutes, and Prometheus metrics with a Grafana dashboard.
- Added a playit.gg tunnel for player traffic.

**Why**
- To self-host on-demand Minecraft servers.
- playit is needed because the Cloudflare tunnel cannot carry raw TCP game traffic.

## 2026-10-08: Public Grafana dashboards

**What**
- Anonymized copies of the homelab overview dashboard and a portfolio dashboard are now exposed through Grafana "Shared dashboards" at `status.fferrando.cc`.
- Only the public-dashboard paths are routed. They have their own rate limit, and their CSP allows embedding only from `fferrando.cc`.
- The internal Grafana UI now sends `X-Frame-Options: DENY`.

**Why**
- To show live cluster stats on the portfolio homepage without exposing the Grafana login or the query API.
- Every query aggregates away node, IP, pod and namespace labels, because the public API returns full series labels.

## 2026-10-08: lastgasp (node kernel-log collector)

**What**
- Deployed lastgasp from its own Helm chart on the Forgejo OCI registry.
- Agents on every node read `/dev/kmsg` and send it over UDP to a server that stores it in CNPG. The internal UI is at `lastgasp.internal.fferrando.cc`. Metrics, PrometheusRules and a row in the overview dashboard were added.
- Registered the Forgejo OCI Helm repository in Argo CD (`infrastructure/lastgasp/repository.yaml`).

**Why**
- To keep the kernel messages a node emits right before it hangs or crashes, which are otherwise lost on reboot.

## 2026-09-23: Network policies, Falco IDS, dashboard auth

**What**
- Added ingress NetworkPolicies to every namespace: only the namespace itself and Traefik can reach app pods, and the database accepts only its clients and Prometheus.
- Deployed **Falco** with the modern eBPF driver and Falcosidekick, with metrics in Prometheus. Custom rules whitelist known-good behaviour: CNPG WAL archiving, controllers that talk to the k8s API, Forgejo sshd and binary updates.
- Put the Traefik dashboard behind basic auth (sealed secret).

**Why**
- Until this point any pod could talk to any other pod.
- Falco adds runtime intrusion detection. The exceptions keep its alerts actionable instead of noisy.

## 2026-09-11: Forgejo outgoing mail

**What:** Configured the Forgejo mailer to use Resend SMTP. The credentials are in a sealed secret.
**Why:** For registration, notification and password-reset emails.

## 2026-09-10: Documentation

**What:** Added the root `README.md` (architecture, stack, bootstrap) and moved notes into `notes/`.

## 2026-09-03: Descheduler, DB anti-affinity, pinned images

**What**
- Deployed the descheduler as a CronJob that runs every 2 hours.
- Changed CNPG pod anti-affinity to `required`.
- Pinned every container image to an explicit tag.
- Renamed the Ansible maintenance playbooks to `patch_cluster.yml` and `prune_cached_images.yml`.

**Why**
- After kured reboots, pods piled up on the nodes that stayed up. The descheduler rebalances them.
- Two DB replicas must never share a node, even during a reboot. A pending replica is acceptable.
- Pinned tags let Renovate open version-bump PRs.

## 2026-09-01: Dashboards as code, vibravid

**What**
- Added Grafana dashboards as ConfigMaps that the Grafana sidecar loads.
- Enabled metrics for CNPG (PodMonitor) and cert-manager.
- Deployed **vibravid**, a video downloader that writes into the media NFS share.

**Why**
- Dashboards in Git survive Grafana restarts.
- Files that vibravid downloads appear directly in Jellyfin.

## 2026-08-31: Renovate, kured, LibrePhotos

**What**
- Added Renovate (`renovate.json`) for automated dependency PRs on images and Helm charts. Codeberg sources are polled through a mirror to get around Codeberg's anti-bot policy.
- Added the `patch_cluster` Ansible playbook for OS updates and **kured**, which drains and reboots nodes one at a time, every day between 01:00 and 05:00. The drain settings are tuned for Longhorn volume handoff and CNPG failover.
- Deployed **LibrePhotos** (backend, frontend, proxy, redis) over the NFS photo folders. It replaced **Lychee**, which was tried the same day and removed after permission and import problems.

**Why**
- To keep images, charts and the OS patched without manual work.
- To have a self-hosted photo library.

## 2026-08-30: Automated DB provisioning, FileBrowser Quantum, failed experiments

**What**
- Per-app databases are now declared in Git as CNPG `DatabaseRole` + `Database` resources. The password comes from a SealedSecret in the `database` namespace, and a copy goes to the app namespace. Hedgedoc, Vaultwarden, Jellyfin and Forgejo were migrated to this pattern.
- Deployed **FileBrowser Quantum** as a web file manager over the NFS media and data shares.
- Tried and removed **Seafile**, **Baïkal** and **vdirsyncer** (calendar sync).

**Why**
- Creating roles and databases by hand with `psql` was not GitOps.
- Seafile and Baïkal/vdirsyncer did not fit well enough to keep.

## 2026-08-29: Hedgedoc, Vaultwarden, Jellyfin

**What**
- Deployed **Hedgedoc**: public at `doc.fferrando.cc` with registration disabled.
- Deployed **Vaultwarden**: internal only, signups disabled.
- Deployed **Jellyfin** with the PostgreSQL-backed image, media mounted read-only from NFS.

**Why:** To self-host notes, passwords and media streaming on the shared HA Postgres.

## 2026-08-28: GitOps reconciliation working, first apps

**What**
- Got the Argo CD app-of-apps working end to end. `system/root-app.yaml` creates `root-infrastructure` (wave -1) and `root-apps` (wave 1), and sync waves order the CRDs, secrets, certs and workloads.
- Moved the Cloudflare and tunnel tokens into Sealed Secrets.
- Added Prometheus metrics for Traefik and Longhorn.
- Deployed **Forgejo**: data on NFS, SSH through the Traefik `ssh` entrypoint.
- Deployed **portfolio** at `fferrando.cc`.
- Cloudflared now forwards to Traefik's `cf-public` entrypoint over plain HTTP, because TLS terminates at Cloudflare.

**Why:** To have a fully declarative cluster with no hand-applied manifests.

## 2026-08-21: Monitoring stack

**What:** Deployed kube-prometheus-stack (Prometheus, Grafana, Alertmanager) and Pushgateway, with internal IngressRoutes.
**Why:** For cluster observability. The Pushgateway receives metrics from the Borg backup jobs that Ansible runs on the hosts.

## 2026-08-20: Initial cluster

**What**
- Ansible playbooks for OS prep, the k3s HA bootstrap (embedded etcd, 3 servers + 1 agent), Borg backups and NFS shares.
- Core infrastructure: Argo CD, Traefik (DaemonSet), cert-manager with Let's Encrypt DNS-01 via Cloudflare, Sealed Secrets and cloudflared.
- **Longhorn** for block storage, with 3 replicas by default.
- **CloudNativePG**: a 3-instance HA Postgres cluster (`homelab-db`).
- The DB runs on a `longhorn-single-replica` StorageClass.

**Why**
- To have the whole homelab as code from day one.
- CNPG already replicates at the Postgres level, so 3 Longhorn replicas under each of 3 DB instances would mean 9 copies of the data and wasted I/O.
