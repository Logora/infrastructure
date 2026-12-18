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

### Automation workspaces

Automation conversations are **not resumable**: only their transcript is kept
(`~/.openhands/agent-canvas/conversations/<id>/`), until the
`Nettoyage horaire conversations inactives` automation deletes it
(`RETENTION_DAYS`). Do not set `keep_alive=true` on automations.

Run workspaces live in `~/.openhands/workspaces/automation-runs/<run-id>`:

- `AUTOMATION_WORKSPACE_RETENTION_SECONDS=0` disables the watchdog's periodic
  sweep, so a run that completed normally keeps its workspace for inspection.
- The hourly `openhands-cleanup` CronJob deletes it once the `automation_runs`
  row is terminal (COMPLETED/FAILED/CANCELLED/SKIPPED), `completed_at` is older
  than 24 h and nothing in the directory changed for 24 h. A workspace with no
  row or a non-terminal status is always kept.
- Exception: when the watchdog itself ends a run (timeout, missing callback),
  it deletes the workspace immediately.

`openhands-cleanup-monitor-workspaces` (nightly, `05:15`) purges the PR review /
triage scratch dirs `~/.openhands/workspaces/monitor-workspaces/<org>__<repo>-<n>/`.
A dir is deleted only when no existing conversation uses it (its
`workspace.working_dir`, plus any path cited in the `events/*.json` of a
non-terminal conversation), nothing changed for 7 days, and every git repo
inside it (root plus two levels) is clean, has no stash and no unpushed commit.
`DRY_RUN=1` only prints the inventory.

`openhands-cleanup-machine-jobs` (nightly, `05:45`) purges the job workspaces of
the state machine (Logora/agent `machine/`),
`~/.openhands/workspaces/machine-jobs/<org>_<repo>_<n>_<kind>_<YYYYMMDDTHHMMSS>/`.
Each holds a full clone (up to ~150 000 files) plus `resultat.json`. Once a job
is older than 24 h (from the timestamp in its name) and neither the dir nor its
direct entries changed for 24 h, everything except `resultat.json` is deleted;
the emptied dir is removed after 30 days. `DRY_RUN=1` only prints the inventory.

### Conversation worktrees

With the **worktree** execution environment, each conversation works in
`~/.openhands/conversation-worktrees/<conversation-uuid>/<repo>/`, a
`git worktree` of the base repository on the conversation's own branch.
`OH_CONVERSATION_WORKTREE_ROOT` puts that root on the PVC: the agent-server
default (`/tmp/conversation-worktrees`) is lost on pod restart and counts
against `ephemeral-storage`.

- Worktrees are purged like conversations: when the
  `Nettoyage horaire conversations inactives` automation deletes a
  conversation (`DELETE /api/conversations/{id}`), the agent-server removes its
  worktree and runs `git worktree prune`. The branch stays in the base repo, so
  committed work is kept.
- `openhands-cleanup-conversation-worktrees` (nightly, `04:00`) catches the
  orphans: a worktree dir with no conversation left (no `conversations/<id>`,
  no `working_dir` inside it, forks included), unchanged for 24 h and with a
  clean tree. It deletes it and prunes the base repo. Uncommitted changes and
  unreadable repos are always kept. `DRY_RUN=1` only prints the inventory.
- `openhands-cleanup-bash-events` never deletes a base repository that still
  has registered worktrees or a local branch absent from its remotes.

### User skills

The `Import des skills` automation writes the Logora skills to
`~/.agents/skills` every hour, from the `Logora/agent` repository. OpenHands
loads them at conversation launch, and OpenCode reads that directory too.
`~/.agents` is mounted from the PVC (`subPath: openhands/home-agents`, also
visible at `~/.openhands/home-agents`), so the skills survive a pod restart.
Without it the directory was on the container's ephemeral disk: after each
restart the agents ran without skills until the next hourly import.

To refresh the skills without waiting for the cron:

```bash
kubectl -n openhands exec statefulset/agent-canvas -- sh -c \
  'curl -s -X POST -H "Authorization: Bearer $AUTOMATION_LOCAL_API_KEY" \
   http://127.0.0.1:18001/api/automation/v1/<import-automation-id>/dispatch'
```

### Automation run timeout

`AUTOMATION_MAX_RUN_DURATION=3600` is a **ceiling**, not a default: a run's
timeout is `min(automation.timeout, 3600)`. Raising an automation to one hour
means setting its own `timeout` (UI, or `PATCH /api/automation/v1/{id}` with
`{"timeout": 3600}`). Without a timeout a run gets 600 s. Worst-case lifetime
is `timeout + 120 s` margin, holding one concurrency slot throughout.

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

> **Before upgrading**, snapshot the PVC (or back up
> `~/.openhands/automation/automations.db`): automation releases apply
> additive alembic migrations at startup, and an older release cannot start on
> a newer schema, so a rollback means restoring that backup. The chart itself
> usually only moves `appVersion`: diff `helm/agent-canvas` between tags to
> confirm.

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

To seed it from the environment instead, add `LLM_MODEL`, `LLM_BASE_URL` and
`LLM_API_KEY` (from the `openhands-llm` secret) to `config.extraEnv` in
`values.yaml`; the seed only applies on first boot.

## Runtime concurrency

`config.extraEnv` sets two caps:

- `OH_MAX_CONCURRENT_RUNS=10`: concurrent conversations on the agent-server,
  shared by the UI and automations. Past it the server answers 429.
- `AUTOMATION_MAX_CONCURRENT_RUNS=6`: concurrent automation runs. The
  dispatcher admits only the remaining headroom per poll (at most
  `AUTOMATION_DISPATCHER_BATCH_SIZE=3` runs per pass); the rest stay
  PENDING in `automation_runs` and start as slots free. This keeps room for
  the UI (4 of 10 slots), because a 429 at conversation start fails the run
  without retry.

In local mode (`AUTOMATION_AGENT_SERVER_URL` unset) PENDING runs have no age
limit. Watch the backlog with `GET /api/automation/v1/{automation_id}/runs`.

Memory hygiene (following the 2026-12-15 OOMKill of `agent-canvas-0`):

- `OH_CONVERSATION_IDLE_TTL_SECONDS=60`: the eviction loop
  (`max(60, TTL/2)` s cadence) unloads finished/inactive conversations and
  frees their resident OpenCode process trio (~350 MiB PSS per ACP session).
  Evicted conversations re-hydrate from the PVC; a conversation is never
  evicted while running, while a UI subscriber is attached, or while a
  conversation-scoped bash command runs.
- `PYTHONMALLOC=malloc` and `MALLOC_ARENA_MAX=2`: system malloc and bounded
  glibc arenas for the long-lived Python servers (measured ~1.2 GiB of
  private PSS), limiting page retention after peaks.
- Pod memory limit raised from 10 Gi to 12 Gi: the dedicated node has
  13.4 GiB allocatable (15.2 GiB capacity) and hosts only agent-canvas,
  oauth2-proxy (128 Mi) and kube-system (~330 Mi of limits), leaving
  ~1.4 GiB allocatable of margin. Requests stay at 2 Gi, so scheduling is
  unchanged.

## ACP agent: OpenCode

Agent Canvas can drive an external agent over ACP instead of the native
OpenHands agent. OpenCode is offered on self-hosted backends only (not on
OpenHands Cloud). The agent choice is **per backend** (this single pod): it
applies to every conversation started afterwards; running conversations keep
the agent they started with.

1. **Settings → Agents**: Agent = **ACP**, Preset = **OpenCode**. Replace the
   default command with:
   `env npm_config_cache=/home/openhands/.openhands/npm-cache npx -y opencode-ai@1.19.6 acp`
   - the version is pinned, so a new OpenCode release never lands in
     production unannounced;
   - the npm cache is set for this process only and lives on the PVC: OpenCode
     is downloaded once, not after every pod restart, while the agents' own
     `npm install` keep using the ephemeral `~/.npm`. To upgrade OpenCode,
     change the version; to reclaim space, delete that directory.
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

Verify before relying on it (not documented upstream): scheduled and
Slack-triggered automations pick up the ACP agent, `GITHUB_TOKEN` is
available to OpenCode for `git push` / `gh pr`, and memory stays within the
12Gi limit at 10 concurrent runs (one extra Node process per conversation).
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
  Automation workspaces are reclaimed by `openhands-cleanup` (hourly, see
  [Automation workspaces](#automation-workspaces)). Never purge on recency
  alone without checking the run status: live conversations would lose their
  workdir (`FileNotFoundError` on resume).
  ```bash
  kubectl -n openhands exec statefulset/agent-canvas -- df -i /home/openhands/.openhands
  kubectl create job --from=cronjob/openhands-cleanup -n openhands openhands-cleanup-manual
  ```
  `agent-canvas/bash_events/` (bash outputs, not removed when a conversation
  is deleted) and abandoned workspaces (unreferenced, idle 7 days, clean git)
  are purged daily by `openhands-cleanup-bash-events`. Conversations reference
  workspaces in their `events/*.json` too, not only `meta.json`: any
  correlation must read both. `machine-jobs/` (state-machine job clones) is purged nightly by
  `openhands-cleanup-machine-jobs`; this is the usual cause of inode exhaustion
  when it stops running. `monitor-workspaces/` is purged nightly:
  ```bash
  kubectl create job --from=cronjob/openhands-cleanup-monitor-workspaces \
    -n openhands openhands-cleanup-monitor-workspaces-manual
  kubectl -n openhands logs job/openhands-cleanup-monitor-workspaces-manual
  ```
  If pressure returns: `node_modules` in cloned workspaces (`pnpm install`
  restores them) and duplicated `.pnpm-store` copies (`pnpm store prune`).
  Never delete `agent-canvas/conversations` without a backup: it is user data.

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
