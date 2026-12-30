# renovate

Self-hosted [Renovate](https://docs.renovatebot.com) for the repositories on the Forgejo instance (`git.fferrando.cc`). A CronJob runs Renovate once per hour. Each run processes every repository the `renovate` Forgejo user has write access to and opens PRs for outdated dependencies.

The `k3s-homelab` repository itself is on GitHub and stays on the hosted Renovate app, configured by the root `renovate.json`. This instance does not touch it.

- **Namespace:** `renovate` (PSS enforce `restricted`)
- **Image:** `renovate/renovate` (slim: tools such as `node` or `python` are installed on demand under `/opt/containerbase` when a lock file update needs them)
- **Schedule:** `15 * * * *` (Europe/Rome), one run at a time, killed after 50 minutes
- **Forgejo account:** `renovate` (regular user, not an admin)

## Repository selection

Renovate runs with `autodiscover: true`. Forgejo returns the repositories the bot user owns or collaborates on, and Renovate skips mirrors, repositories where it cannot push and repositories with pull requests disabled.

- **Add a repository:** repository Settings > Collaborators, add `renovate` with `Write` access. For an organization, add `renovate` to a team with write access to the repositories. The next run opens an onboarding PR that adds `renovate.json` (`extends: config:recommended`). Nothing else happens in that repository until the onboarding PR is merged.
- **Remove a repository:** remove the `renovate` collaborator. Close its open Renovate PRs and delete the `renovate/*` branches by hand.
- **Pause a repository** without removing access: set `"enabled": false` in its `renovate.json`.

Per-repository behaviour (grouping, schedules, automerge, labels) is configured in that repository's `renovate.json`. The global configuration in `config.yaml` only sets the platform, discovery, onboarding and registry credentials.

## How a run works

1. The CronJob starts one pod. Renovate reads `/config/config.js` and authenticates to Forgejo with the token in `RENOVATE_TOKEN`.
2. API calls and git clones go to `http://forgejo.forgejo.svc.cluster.local:3000` (`gitUrl: endpoint`), not through the Cloudflare tunnel and its `public-ratelimit` middleware.
3. Datasource lookups (Docker Hub, ghcr.io, npm, PyPI, github.com, ...) go to the internet. Images in the Forgejo registry use the `hostRules` in `config.yaml` with the bot token: `git.fferrando.cc` through the internet and the Cloudflare tunnel, `git.internal.fferrando.cc` through Traefik on 8443.
4. The working copies and the cache live in an emptyDir on `/tmp` (5Gi), and the tools installed at runtime in an emptyDir on `/opt/containerbase` (5Gi), so every run starts clean.

`github.com` lookups (release notes, `github-tags`, `github-releases`) are limited to 60 requests per hour without a token. The optional `github-com-token` key raises that limit.

## Files

| File | Wave | Description |
|---|---|---|
| `namespace.yaml` | -3 | Namespace, PSS `restricted`. |
| `secrets.yaml` | 0 | SealedSecret `renovate-credentials`: `forgejo-token` (token of the `renovate` Forgejo user) and `github-com-token` (optional, read-only github.com token). |
| `config.yaml` | 0 | ConfigMap `renovate-config` with `config.js`: platform `forgejo`, in-cluster endpoint, `gitUrl: endpoint`, autodiscover, onboarding with `config:recommended`, docker `hostRules` for `git.fferrando.cc` and `git.internal.fferrando.cc`. |
| `cronjob.yaml` | 5 | CronJob `renovate`, hourly at minute 15, `concurrencyPolicy: Forbid`, `activeDeadlineSeconds: 3000`. Non-root (uid and gid 12021), read-only root filesystem, all capabilities dropped. Requests 100m / 512Mi, limits 2 CPU / 2Gi. |
| `networkpolicy.yaml` | - | No ingress. Egress to DNS, Forgejo on 3000, the Traefik pods on 8443 (registry at `git.internal.fferrando.cc`) and the public internet (not the LAN, nodes, pods or tailnet). |

**Prerequisites:** the `renovate` Forgejo user and its token sealed in `secrets.yaml`, and the ingress entry for the `renovate` namespace in `apps/forgejo/networkpolicy.yaml`.

**Token scopes** (Forgejo access token of the `renovate` user): `write:repository`, `write:issue`, `read:user`, `read:organization`, `read:package`.

The root filesystem is read-only. The slim image installs tools into `/opt/containerbase` at runtime, so that path is a writable emptyDir. The volume hides the image's own copy of the directory: the entrypoint initializes it at every start and downloads `jq` again, which adds a few seconds per run.

## Checks

```bash
kubectl get cronjob,jobs,pods -n renovate
kubectl create job -n renovate --from=cronjob/renovate renovate-manual   # run now
kubectl logs -n renovate job/renovate-manual -f
kubectl delete job -n renovate renovate-manual
```

A repository that does not show up in the log as `Repository started` is not visible to the bot: check the collaborator access and that pull requests are enabled on it.
