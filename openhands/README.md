# OpenHands (Agent Canvas) on Kubernetes

This folder contains everything needed to deploy **Agent Canvas 1.54.0** — the
self-hosted, single-tenant OpenHands deployment (web UI + agent-server +
automations in one all-in-one image) — on Kubernetes, protected in front by
**oauth2-proxy** authenticating against a **GitHub organization**.

This guide is intentionally **cloud-agnostic**: it works on any Kubernetes
cluster (managed or not) that has an nginx ingress controller, cert-manager
and a block StorageClass. Cluster-specific values are shown as examples to
adapt, not to copy blindly.

## Architecture

```
Internet
   │  https://agent.logora.com
   ▼
nginx Ingress (TLS via cert-manager)
   │  auth_url / auth_signin (auth_request)
   ▼
oauth2-proxy ── GitHub OAuth (org "Logora") → only org members pass
   │
   ▼
Agent Canvas (StatefulSet, PVC for persistent state)
```

- **Agent Canvas**: official Helm chart, deployed as a `StatefulSet` (UI +
  agent-server + automations) with one `PersistentVolumeClaim`.
- **oauth2-proxy**: GitHub OAuth gateway; only members of the GitHub org
  `Logora` can reach the UI.
- **Dedicated node**: both workloads are pinned to a dedicated, tainted
  node so agent code execution does not compete with (or get evicted by)
  your other applications.

### Automation workspaces and text retention (1.32.0+)

Agent Canvas 1.32.0 (openhands-automation 1.25.x) deletes a run's workspace
as soon as the run reaches a terminal state, unless the automation has
`keep_alive=true`. This deployment intentionally leaves `keep_alive` unset:
automation conversations are **not resumable**, only their text is kept.

`AUTOMATION_WORKSPACE_RETENTION_SECONDS=0` disables the watchdog's periodic
sweep (`if workspace_retention_seconds > 0`). Terminal workspaces are kept
until the hourly `openhands-cleanup` CronJob removes them after a 24 h grace
period — intentional, so a finished run can still be inspected after the fact.
Cost: roughly one day of automation workspaces on the PVC (against 10 minutes
before).

The conversation transcript (`~/.openhands/agent-canvas/conversations/<id>/`,
`meta.json` + `events/*.json`) remains readable in the UI until the
`Nettoyage horaire conversations inactives` automation deletes it. Its
`RETENTION_DAYS` constant is the retention knob — it is independent from
`AUTOMATION_WORKSPACE_RETENTION_SECONDS`.

`openhands-cleanup` and `openhands-cleanup-bash-events` are backstops for
leftover workspaces/bash events (crashed or non-terminalized runs, and data
predating 1.32.0). The hourly `openhands-cleanup` no longer correlates with
conversations: it deletes a workspace only when the matching `automation_runs`
row is terminal (COMPLETED/FAILED/CANCELLED/SKIPPED), `completed_at` is older
than 24 h, and nothing in the directory changed for 24 h. Workspaces with no
row or an unknown/non-terminal status are always kept. Do not set
`keep_alive=true` unless resumable automation conversations are explicitly
wanted.

`openhands-cleanup-monitor-workspaces` (nightly, `05:15`) purges the review
scratch dirs `~/.openhands/workspaces/monitor-workspaces/<org>__<repo>-<n>/`
created by the PR review / triage runs (one or two git clones each, ~3.7 GB
for 114 dirs in Dec 2026). A dir is deleted only when all of these hold:
no existing conversation uses it (its `workspace.working_dir`, plus — for a
non-terminal conversation — any path cited in its `events/*.json`); nothing
in the tree changed for 7 days; and every git repo inside it (root plus up to
two levels, e.g. `api/`, `admin/`) is clean, has no stash, and has no local
commit missing from all remotes. `finished`/`error`/`stuck` count as terminal
(the SDK's `is_terminal()`), so `paused`/`idle`/`running` protect their dir.
The job runs with `DRY_RUN=0` (real deletion) since the manual dry-run of
2026-12-10 was reviewed. Set it back to `DRY_RUN=1` to only print the inventory.

### Automation run timeout (1.32.0+)

`AUTOMATION_MAX_RUN_DURATION=3600` raises the ceiling for the per-automation
`timeout` (image default: 1800 s). It is a **validation ceiling**, not a
default: a run resolves to `min(automation.timeout, max_run_duration)`, so
raising it does not lengthen any existing automation — the stored `timeout`
must be raised explicitly (UI, or `PATCH /api/automation/v1/{id}` with
`{"timeout": 3600}`). Automations created without a timeout fall back to
`AUTOMATION_DEFAULT_RUN_DURATION` (600 s), unaffected by this ceiling.

Worst-case run lifetime is `timeout + AUTOMATION_RUN_TIMEOUT_MARGIN` (default
120 s). Watch capacity: automation runs share the `OH_MAX_CONCURRENT_RUNS`
slots with UI conversations, so hour-long automations hold a slot twice as
long as under the former 30-minute ceiling.

## Prerequisites

- Kubernetes **1.24+**
- **Helm 3.x** and `kubectl` configured against the target cluster
- **nginx ingress controller** installed
- **cert-manager** installed (automatic TLS)
- A **ReadWriteOnce block StorageClass** for the PVC (update
  `persistence.storageClassName` in `values.yaml` — OVH example:
  `csi-cinder-high-speed`)
- A **GitHub OAuth App** (see below)
- An **OpenRouter API key**

## Setup

### 1. GitHub OAuth App

1. GitHub → **Settings → Developer settings → OAuth Apps → New OAuth App**.
2. Set:
   - **Homepage URL**: `https://agent.logora.com`
   - **Authorization callback URL**: `https://agent.logora.com/oauth2/callback`
3. Copy the **Client ID** and **Client Secret** into your local `.env`
   (see `.env.example`).
4. Membership is restricted to the **`Logora`** org via `--github-org=Logora`
   in `oauth2-proxy/deployment.yaml`. Adjust if you want a different org or
   team.

### 2. Namespace and secrets

```bash
kubectl create namespace openhands
```

Create the secrets from a `.env` file (copy `.env.example` first and fill
it in):

```bash
# LLM credentials (OpenRouter)
kubectl create secret generic openhands-llm \
  --namespace openhands --from-env-file=.env

# GitHub OAuth credentials for oauth2-proxy
kubectl -n openhands create secret generic openhands-github-oauth \
  --from-literal=OAUTH2_PROXY_CLIENT_ID="$(grep OAUTH2_PROXY_CLIENT_ID .env | cut -d= -f2)" \
  --from-literal=OAUTH2_PROXY_CLIENT_SECRET="$(grep OAUTH2_PROXY_CLIENT_SECRET .env | cut -d= -f2)" \
  --from-literal=OAUTH2_PROXY_COOKIE_SECRET="$(grep OAUTH2_PROXY_COOKIE_SECRET .env | cut -d= -f2)"
```

> All secrets can instead be created out of band (Vault, SealedSecrets,
> your GitOps operator) and simply referenced by name — the manifests only
> read them via `secretKeyRef`.

### 3. Dedicated node

Pin everything to a dedicated node so agent workloads are isolated:

```bash
# Label + taint the target node (replace <node-name>)
kubectl label node <node-name> node-role.openhands.infra=true
kubectl taint nodes <node-name> openhands=true:NoSchedule
```

> **Persistence caveat**: a taint/label applied with `kubectl` is lost if
> the node is later **replaced** by your provider (maintenance, resize,
> autoscaling). To make it survive, define the taint/label at the **node
> pool template** level if your provider supports it (e.g. OVH
> `template.metadata` on the node pool, or your cloud's equivalent). A node
> **reboot** alone does not lose a kubectl-applied taint (it lives in etcd).
>
> Keep `min_nodes` = `max_nodes` on the pool if you don't want the node
> scaled down/replaced unnecessarily.

### 4. Install Agent Canvas

There is **no published Helm repo** — the chart lives in the OpenHands
source tree. Clone it and install from the local path:

```bash
git clone --branch v1.54.0 --depth 1 \
  https://github.com/OpenHands/OpenHands.git
cd OpenHands

helm install agent-canvas ./helm/agent-canvas \
  --namespace openhands \
  --values /path/to/openhands/values.yaml
```

Upgrade later with:

```bash
helm upgrade agent-canvas ./helm/agent-canvas \
  --namespace openhands --values /path/to/openhands/values.yaml
```

> **Upgrading from a release older than 1.32.0**: back up
> `~/.openhands/automation/automations.db` (or snapshot the PVC) first.
> Alembic migration 034 is additive; rolling back below 1.32.0 requires
> restoring the pre-upgrade database because those releases do not know
> revision 034. Upgrades from 1.32.0 onwards apply their own additive
> migrations the same way.

> **Upgrading 1.46.0 → 1.54.0** (2026-12-14) : no chart template change —
> `helm/agent-canvas` only moves `appVersion` (verified by diff) and
> `docker/entrypoint.sh` is unchanged. The image pins move to
> `openhands-automation` 1.40.0, `openhands-agent-server` 1.69.0 and
> extensions 0.46.0. Two **additive** automation migrations run at startup:
> 044 (`effective_at`, `dedupe_key`, `dimensions` on outcomes) and 045
> (`dirty_generation` on `automation_git_sync_state`). `automation_runs` is
> untouched, so the `openhands-cleanup` correlation query still applies.
> Rolling back to 1.46.0 leaves those columns in place (harmless) but the
> alembic head 045 is unknown to 1.46.0 — snapshot the PVC first if a
> rollback must stay possible. Notable: all SDK ACP providers are now
> surfaced in Settings → Agents, with generalized model discovery.
>
> **Upgrading 1.33.0 → 1.46.0** (2026-11-26, rev 28) : no database
> migration and no chart template change — `helm/agent-canvas` only moves
> `appVersion` (verified by diff; `values.yaml` upstream is byte-identical,
> only `NOTES.txt` wording changed). The image pins move to
> `openhands-automation` 1.36.0, `openhands-agent-server` 1.64.1 and
> extensions 0.44.0. The `automation_runs` schema keeps `status`,
> `completed_at` and `created_at`, so the hourly `openhands-cleanup`
> correlation query still applies. Notable entrypoint hardening in this
> range (no env removed): preflight writability checks (fail fast),
> `AUTOMATION_KV_SECRET` pinned in `automation-kv-secret.txt` on first
> start (seeded with the session key — no rotation on upgrade), and the
> session key is now passed via env instead of process args.
> No PVC snapshot was taken (policy: snapshot only on breaking changes).
> Historical caveat: revision 034 was introduced by 1.32.0, so rolling back
> below 1.31.0 requires restoring the pre-upgrade database.

### 5. Deploy oauth2-proxy

```bash
kubectl apply -f oauth2-proxy/service.yaml
kubectl apply -f oauth2-proxy/deployment.yaml
kubectl apply -f oauth2-proxy/ingress.yaml
```

## Verification

```bash
kubectl -n openhands rollout status statefulset/agent-canvas
kubectl -n openhands get pvc,pod,svc,ingress
kubectl -n openhands get pods -l app=openhands-oauth2-proxy

# Confirm the dedicated node scheduling
kubectl -n openhands get pods -o wide
```

Browse to `https://agent.logora.com` — you should be redirected to GitHub
login and only members of the `Logora` org get through.

## LLM model

The LLM is configured in the **Agent Canvas UI** (Settings → LLM), which
stores it durably on the PVC (`~/.openhands`) and survives restarts/upgrades.

Suggested starter (OpenRouter):

- **Provider**: OpenRouter (OpenAI-compatible / LiteLLM)
- **Base URL**: `https://openrouter.ai/api/v1`
- **Model**: `openrouter/deepseek/deepseek-v4-flash-0731` (OpenRouter model
  ID for DeepSeek v4 Flash)
- **API key**: an OpenRouter key `sk-or-…`

For heavier agentic coding you can switch to a stronger model, e.g.
`openrouter/anthropic/claude-opus-5` (Claude Opus 5), in the UI at any time.
OpenRouter exposes every model under the `openrouter/<id>` prefix.

To configure purely via environment instead of the UI, uncomment the
`config.extraEnv` block at the top of `values.yaml` (it references the
`openhands-llm` secret) and run the `helm upgrade` above.

## Runtime concurrency

`config.extraEnv` sets two related caps:

- `OH_MAX_CONCURRENT_RUNS=12` — the agent-server's hard limit for concurrent
  conversations, shared between the UI and automations. Past it the server
  answers 429 and has no queue of its own.
- `AUTOMATION_MAX_CONCURRENT_RUNS=6` — automations-only cap, enforced by the
  automation service dispatcher, which counts RUNNING runs and admits at most
  the remaining headroom per poll (`dispatcher.py`,
  `dispatch_pending_runs`). The rest stay PENDING in `automation_runs`, which
  acts as the queue, and start as slots free. Keeping it below the
  agent-server cap stops automations from taking every slot and drawing 429s.

Requires **openhands-automation >= 1.33.0** (first release with
`max_concurrent_runs`), shipped by **Agent Canvas >= 1.43.0**. On an older
build `pydantic-settings` ignores the variable silently, leaving automations
uncapped: check the running version with
`curl -s $AUTOMATION_URL/api/automation/openapi.json | jq -r .info.version`.

Two consequences worth knowing in local mode (this deployment, i.e.
`AUTOMATION_AGENT_SERVER_URL` unset):

- The 6-hour `AUTOMATION_DEFER_MAX_AGE_SECONDS` ceiling does **not** apply.
  `deferred_until` is only written on `ConcurrencyLimitReachedError`, raised
  by the cloud backend alone; here a capped run simply stays PENDING with no
  age limit. Watch the backlog with
  `GET /api/automation/v1/{automation_id}/runs`.
- A 429 at conversation start is **not** retried: the run is marked FAILED
  (provisioning retries only cover sandbox acquisition). The automation cap is
  what keeps runs away from that edge.

## ACP agent: OpenCode

Agent Canvas can drive an external agent over ACP instead of the native
OpenHands agent. OpenCode is offered on self-hosted backends only (not on
OpenHands Cloud). The agent choice is **per backend** (this single pod): it
applies to every conversation started afterwards; running conversations keep
the agent they started with.

1. **Settings → Agents**: Agent = **ACP**, Preset = **OpenCode**. Replace the
   default command with a pinned one, so a new OpenCode release never lands
   in production unannounced:
   `npx -y opencode-ai@1.19.6 acp`
2. **Credentials**: OpenCode manages its own LLM — the OpenRouter key and model
   in Settings → LLM are **not** passed to it, and Canvas ignores custom base
   URLs for OpenCode. Add credentials as global secrets in **Settings →
   Secrets** (the secret name is the env var exported to the OpenCode
   process):
   - `OPENROUTER_API_KEY` (OpenCode's native OpenRouter provider), then pick
     the custom model ID `openrouter/anthropic/claude-opus-5`; or
   - `OPENCODE_API_KEY` / `OPENCODE_AUTH_CONTENT` (contents of
     `~/.local/share/opencode/auth.json`) for OpenCode Zen.
   Without any credential OpenCode silently falls back to OpenCode Zen's free
   models (`opencode/big-pickle`) — do not run production like that.
3. The npm cache lives on the PVC (`npm_config_cache` in `values.yaml`), so the
   package is downloaded once, not after every pod restart.

Verify before relying on it (not documented upstream): scheduled and
Slack-triggered automations pick up the ACP agent, `GITHUB_TOKEN` is
available to OpenCode for `git push` / `gh pr`, and memory stays within the
10Gi limit at 12 concurrent runs (one extra Node process per conversation).
Rollback: Settings → Agents → OpenHands.

## GitHub integration & PR automation

### GitHub token (required)

OpenHands (OSS) authenticates to GitHub via a Personal Access Token. Add it
in the UI: **Settings → Integrations → GitHub Token**.

1. Create a **fine-grained PAT** (Developer settings → Personal access
   tokens → Fine-grained tokens), owned by the `Logora` org.
2. Scope it to the repositories you want.
3. Permissions (all "Read and write" unless noted):
   - Contents (create branches / commits / push)
   - Pull requests (open/manage PRs)
   - Issues (comment on tickets)
   - Metadata (read-only, mandatory)
4. If the org enforces it, click **Enable SSO** next to the org.
5. Paste the token in **Settings → Integrations → GitHub Token** and save.

OpenHands exports this as `GITHUB_TOKEN` into the agent shell, so `git push`,
`gh pr`, comments and PRs all work from the workspace.

### Auto-PR on @mention (issues / PRs)

Trigger: when the bot is @mentioned in a comment on an **issue or a
pull-request**, the agent works on it and opens a PR. The most robust
self-contained approach for OSS is a **repository GitHub Actions workflow**
(runs where the code lives, no need to expose a webhook to Agent Canvas).

A ready-to-adapt template is provided in
[`github-action/auto-pr-on-mention.yml`](./github-action/auto-pr-on-mention.yml).
To enable it in a repository:

1. Copy the file to `<repo>/.github/workflows/auto-pr-on-mention.yml`.
2. Make sure the workflow's `@mention` (e.g. `@openhands` / `/openhands`)
   matches how your team summons the agent.
3. Complete the agent invocation step in the workflow (the placeholder) to
   actually run the agent against the referenced issue/PR and open a PR.
4. If the repository uses a service account bot to push, create a token with
   `repo` scope and store it as an Actions secret instead of relying on the
   default `GITHUB_TOKEN`.

The token from [Settings → Integrations → GitHub Token](#github-token-required)
is what the agent itself uses inside Agent Canvas to push/PR from its
conversations.

## Uninstall

```bash
# Remove the Helm release (PVC is retained by StatefulSet — delete explicitly to reset)
helm uninstall agent-canvas -n openhands
kubectl -n openhands delete pvc -l app.kubernetes.io/instance=agent-canvas

# Remove oauth2-proxy
kubectl delete -f oauth2-proxy/ingress.yaml
kubectl delete -f oauth2-proxy/deployment.yaml
kubectl delete -f oauth2-proxy/service.yaml

# Delete secrets + namespace
kubectl -n openhands delete secret openhands-llm openhands-github-oauth
kubectl delete namespace openhands

# Remove the node taint/label if no longer needed
kubectl taint nodes <node-name> openhands=true:NoSchedule-
kubectl label node <node-name> node-role.openhands.infra-
```

## Troubleshooting

- **WebSocket disconnects / UI drops mid-turn**: the ingress closes idle
  streams. Ensure the read/send timeout annotations (`proxy-read-timeout`,
  `proxy-send-timeout`) are set to at least `3600`.
- **Auth loop / 401**: check the GitHub OAuth App callback URL matches
  exactly, and that the requesting user is a member of the `Logora` org.
  Check oauth2-proxy logs: `kubectl -n openhands logs -l app=openhands-oauth2-proxy`.
- **Pod stuck Pending**: `kubectl -n openhands describe pod <pod>` — usually
  a missing/unschedulable StorageClass or the dedicated node not having the
  expected taint/label (see the persistence caveat above).
- **OOMKill / restarts**: check `kubectl -n openhands top pods` and increase
  `resources.limits.memory` in `values.yaml`.
- **500 `No space left on device` (`Errno 28`)**: the 20Gi PVC
  (`data-agent-canvas-0`, shared by `workspace` + `.openhands`) is full.
  Diagnose and clean without downtime:
  ```bash
  kubectl -n openhands exec statefulset/agent-canvas -- df -h /home/openhands/workspace
  kubectl -n openhands exec statefulset/agent-canvas -- du -h -d 2 /home/openhands/workspace | sort -rh | head
  kubectl -n openhands exec statefulset/agent-canvas -- du -h -d 2 /home/openhands/.openhands | sort -rh | head
  ```
  Usual culprits: cloned test fixtures (e.g. `tests/data_static`, re-clone
  with sparse-checkout instead), `node_modules` (reinstallable), old
  `agent-canvas/conversations` / `bash_events`. If usage keeps exceeding
  ~85%, expand the PVC instead — the StorageClass allows online expansion:
  bump `persistence.size` in `values.yaml`, `helm upgrade`, then
  `kubectl -n openhands patch pvc data-agent-canvas-0 -p '{"spec":{"resources":{"requests":{"storage":"50Gi"}}}}'`.
- **500 `No space left on device` (`Errno 28`) with free GBs left**: the
  filesystem is out of **inodes** (`df -i` shows 100% `IUse%`), not bytes.
  Automation runs leave workdirs in
  `~/.openhands/workspaces/automation-runs/<run-id>`. Two layers reclaim them:
  the native watchdog sweep (terminal run + 10 min) and, hourly, the
  `openhands-cleanup` CronJob (see `./cleanup/`) for pre-1.32.0 residue and
  workspaces the native sweep missed. CronJob policy: `automation_runs.status`
  terminal AND `completed_at` > 24 h AND no file mtime < 24 h. Conversation
  references are ignored on purpose (automation conversations are not
  resumable since 1.32.0); a workspace without a run row or with a
  non-terminal status is always kept. (Incident 2026-10-14: the former
  "keep 5 newest" policy deleted workdirs of 192 live conversations -> bash
  FileNotFoundError on resume. Never purge on recency alone without checking
  the run status.)
  Manual fallback:
  ```bash
  kubectl -n openhands exec statefulset/agent-canvas -- df -i /home/openhands/.openhands
  kubectl create job --from=cronjob/openhands-cleanup -n openhands openhands-cleanup-manual
  ```
  `agent-canvas/bash_events/` (store global des sorties bash, non purgé par le
  `DELETE` des conversations) est purgé quotidiennement par
  `openhands-cleanup-bash-events` (corrélation : seuls les command-id non
  référencés par une conversation existante, +24h — 277k fichiers / ~760 Mo
  récupérés le 2026-10-14, inodes 71 % → 50 %). Même job, même corrélation
  pour les workspaces abandonnés (non référencés, inactifs 7j, git propre) —
  hors `automation-runs` (horaire) et `automation-state` (jamais touché).
  Attention : les conversations référencent des workspaces aussi dans leurs
  `events/*.json`, pas seulement `meta.json` (`working_dir`) — toute
  corrélation meta-only produit des faux orphelins (vécu : 67 faux positifs,
  sauvés par la garde 7j).
  `monitor-workspaces/` (ateliers de revue de PR) est purgé à part, chaque
  nuit à 05:15, par `openhands-cleanup-monitor-workspaces` (dry-run par
  défaut, voir la section précédente) :
  ```bash
  kubectl create job --from=cronjob/openhands-cleanup-monitor-workspaces \
    -n openhands openhands-cleanup-monitor-workspaces-manual
  kubectl -n openhands logs job/openhands-cleanup-monitor-workspaces-manual
  ```
  Remaining inode hogs (Oct 2026, tous référencés donc conservés) :
  Secondary cleanup (only if pressure returns): `node_modules` in the
  cloned workspaces (reinstallable via `pnpm install`) and the duplicated
  `.pnpm-store` copies (`pnpm store prune`). Never delete
  `agent-canvas/conversations` without a backup — that is user data.

## Security notes

- Agent Canvas (open-source) is **unauthenticated, single-tenant**: all
  agents share one pod/filesystem. **oauth2-proxy** provides the access
  control, but the pod itself is still shared state — treat the namespace
  as trusted.
- The agent server can read/write the pod filesystem and run shell commands.
  Do not grant `rbac` unless you explicitly want the agent to mutate the
  cluster, and scope it to specific namespaces only.
- OpenHands' own "native GitHub auth" (SSO/RBAC, per-user isolation) is a
  commercial (**Enterprise**) feature, not part of this open-source chart.
