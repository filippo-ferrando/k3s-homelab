# forgejo

[Forgejo](https://forgejo.org) Git forge. Besides hosting repositories, it serves as the container registry for the `portfolio` and `anvil/website` images and as the OCI Helm registry for the `kubecraft` and `lastgasp` charts. Forgejo Actions jobs run on the autoscaled cluster runners in [`apps/forgejo-runner`](../forgejo-runner) and on an external VM runner.

- **Namespace:** `forgejo` (PSS enforce `baseline`, warn `restricted`)
- **URLs:** `https://git.internal.fferrando.cc` (LAN), `https://git.fferrando.cc` (Cloudflare tunnel, rate-limited), SSH on Traefik port `2222`
- **Database:** `forgejo` on `homelab-db`

## Files

| File | Wave | Description |
|---|---|---|
| `namespace.yaml` | -3 | Namespace. |
| `db_secret.yaml` | 0 | SealedSecret `forgejo-db-credentials` (`username`, `password`) in the `database` namespace, used by the CNPG role. |
| `deployment_secret.yaml` | 0 | The same credentials sealed for the `forgejo` namespace, read by the pod. |
| `sealed-metrics-token.yaml` | - | SealedSecret `forgejo-metrics-token` (`token`): bearer token for `/metrics`, read by the pod and by the ServiceMonitor. `/metrics` is reachable through the public route, so it must stay protected. |
| `resend-secrets.yaml` | - | SealedSecret `forgejo-resend-credentials` (`smtp-user`, `smtp-password`) for the Resend SMTP mailer. |
| `volume.yaml` | 0 | Static NFS PV + PVC `forgejo-data` pointing at `192.168.10.101:/mnt/vault/git`, mounted at `/data` (repos + app data). |
| `private-certficate.yaml` | 2 | cert-manager Certificate for `git.internal.fferrando.cc`. |
| `db.yaml` | 3, 4 | CNPG `DatabaseRole` `forgejo` + `Database` `forgejo`. |
| `deployment.yaml` | 5 | Forgejo 17, configured entirely through `FORGEJO__*` env vars: Postgres, Resend SMTP mailer (`git@fferrando.cc`), Actions default URL `https://github.com`, Prometheus metrics (`FORGEJO__metrics__ENABLED`, token from `forgejo-metrics-token`). |
| `service.yaml` | 5 | ClusterIP: `3000` (http) and `22` (ssh), labelled `app: forgejo` for the ServiceMonitor. |
| `servicemonitor.yaml` | 6 | Scrapes `/metrics` on the http port every 60s with the bearer token (Grafana "Forgejo" dashboard). |
| `ingressroute.yaml` | 6 | Internal route, public route with `public-ratelimit`, and an `IngressRouteTCP` on the Traefik `ssh` entrypoint for git over SSH. |
| `networkpolicy.yaml` | - | Ingress from own namespace, Traefik, `forgejo-runner` (runner API), `keda` (pending-jobs API), `renovate` (API and git over HTTP) and Prometheus on 3000 (metrics). Egress to DNS, own namespace, CNPG on 5432 and the public internet (mirrors, Resend, Actions). |

**Prerequisites:** NFS export `/mnt/vault/git`, the `homelab-db` cluster, and a 5432 allow entry for `app: forgejo` in `apps/database/networkpolicy.yaml`.
