# notes

Runbooks and reference material for the homelab.

| Path | What it is |
|---|---|
| [`kubectl.md`](kubectl.md) | **The wiki.** Every cluster command: access, inspection, logs, secrets and sealing (with the full secret inventory), Argo CD, CNPG dump/restore, Longhorn, certificates, network policies, cleanup. |
| [`guides/bootstrap.md`](guides/bootstrap.md) | Step-by-step build of a new cluster, from Ansible to a converged GitOps state, plus the endpoint matrix. |
| [`guides/app_config.md`](guides/app_config.md) | How to manage app config the GitOps way: env vars vs. a mounted ConfigMap. |
| [`guides/patch_running_cluster.md`](guides/patch_running_cluster.md) | One-time hardening of the running cluster: secrets encryption, firewall, NFS exports, Cloudflare exposure, with tests and rollbacks. |
| [`guides/jellyfin_home_lan.md`](guides/jellyfin_home_lan.md) | Exposing Jellyfin to the main home LAN (OPNsense port forward + dedicated Traefik entrypoint). |
| [`guides/disk_swap_balthazar_casper.md`](guides/disk_swap_balthazar_casper.md) | Moving a 1TB disk from balthazar into casper's RAID 5: drain and power off both nodes, copy of balthazar's boot SSD to a new SSD with `dd` from the laptop, mdadm disk replacement and rebuild. |
| [`backup-plan.md`](backup-plan.md) | Plan to move the Borg backup from the cron job on magi to a Kubernetes CronJob (borgmatic + kube-state-metrics). |
| [`improvements.md`](improvements.md) | Prioritized list of security and reliability improvements from the full repo review. |
| [`security/`](security/) | Security audits and their open findings. |

Conventions: reusable kubectl and kubeseal commands go in `kubectl.md`, and guides link to its sections instead of copying them. One-time procedures (like `patch_running_cluster.md`) keep their commands inline, so they can be followed top to bottom.
