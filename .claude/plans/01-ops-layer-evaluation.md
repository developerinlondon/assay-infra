# 01 · Ops layer architecture

**Status:** spec
**Date:** 2026-05-03
**Scope:** ops layer for `assay-hostops` consumer applications. Drives host bootstrap from a
controller, ongoing host configuration management, and integration with `assay-engine`
workflows for orchestrated multi-step operations.

## Decision

Build a new tool — **`assay-ops`** — that combines the best of the candidates evaluated:

- **Runtime substrate:** [peace](https://github.com/azriel91/peace)'s `Item` trait + `fn_graph`
  executor. Provides framework-level idempotent / resumable / diffable / type-safe execution
  with concurrent DAG-based runs.
- **SSH transport:** [duxcore](https://crates.io/crates/duxcore)'s thin `ssh2`-backed
  transport. `HostConnectionInfo` + `HostHandler::run_cmd(cmd, privilege)` with `Usual` /
  `WithSudo` / `AsUser` privilege levels.
- **Item library:** curated peace Items mirroring core
  [rash](https://github.com/rash-sh/rash) module functionality. Initial set: `apt`,
  `systemd`, `service`, `file`, `copy`, `template`, `lineinfile`, `user`, `group`, `package`,
  `restic`, `tailscale`, `command`, `get_url`, `unarchive`, `set_vars`, `assert`,
  `wait_for`, `pause`. ~12-20 items.
- **CLI + library API:** CLI for direct invocation from a controller; library API for
  `assay-engine` activity workers to invoke as an Item-based activity.

Reasons rejected:

- **ansible** — python on the controller, per-task idempotency only, no production-grade
  workflow properties.
- **rash standalone** — local-only, no SSH transport, ships a heavy dep tail
  (`aws-sdk-s3` ~5-10 MB and friends), no resumability or diff semantics.
- **dux standalone** — CLI in maintenance; thin module set; YAML-driven; per-module
  idempotency only. We use the underlying `duxcore` library; we don't depend on the dux CLI.
- **peace alone** — framework only, no off-the-shelf Items for our domain, no built-in SSH.
  We wrap it.
- **regent** — same-author successor to dux, library-first, serializable `RegentTask` for
  distribution, currently v0.4.1 and very active. Tracked as a potential substrate
  replacement once mature; not the day-1 choice because peace is more mature.

## Why a new binary, not absorbed into assay

Estimated binary delta if absorbed:

| Component                           | Delta         |
| ----------------------------------- | ------------- |
| peace runtime + fn_graph + state_rt | ~5-10 MB      |
| `ssh2` C-wrapper transport          | ~2-3 MB       |
| Item library (12-20 items, Rust)    | ~2-4 MB       |
| **Total**                           | **~10-20 MB** |

Too much for the assay binary, which targets a lean Lua runtime. `assay-ops` ships as a
separate binary in the assay workspace (Cargo workspace member crate), released alongside
assay and assay-engine.

## Architecture

```
CONTROLLER (laptop / CI / bastion)
  /usr/local/bin/assay-ops              CLI: bootstrap, apply, diff, clean
  inventory.yaml                        host list + connection params
  flows/*.yaml                          peace flows defined by Item composition
  ops/<flow>/                           per-flow state, history, profile dirs

  assay-ops bootstrap -i inventory.yaml -f flows/bootstrap.yaml
    └─ duxcore SSH to each host
       └─ install assay + assay-engine + assay-hostops + <app> + systemd units

ON A MANAGED HOST
  /usr/local/bin/assay                  assay runtime
  /usr/local/bin/assay-engine           workflow + auth + vault sidecar (also worker)
  /usr/local/bin/assay-ops              local converge runner (no SSH needed)
  /opt/assay-hostops/                   shared dashboard library
  /opt/<app>/                           consumer app
  /var/lib/assay-ops/                   peace state (current/goal/diff per flow)
  /etc/systemd/system/assay-engine.service
  /etc/systemd/system/<app>.service

CONTROL FLOW (post-bootstrap)
  user clicks "install package" in dashboard
    → POST /api/workflows/start { kind: "package_install", params: { ... } }
    → assay-engine schedules workflow, persists event log, dispatches to worker
    → worker (in-engine-process or separate) replays Lua handler
    → handler yields ScheduleActivity { name: "assay_ops.converge", input: { flow, params } }
    → activity worker invokes `assay-ops` library with the flow + params
       → peace executor converges Item DAG (state-discovery → diff → apply)
       → returns { outcome, state_diff } to engine
    → engine logs result, marks workflow complete, signals dashboard via SSE
```

## Component responsibilities

| Component       | Owns                                                                         |
| --------------- | ---------------------------------------------------------------------------- |
| `assay`         | Lua runtime; HTTP server; dashboard composition; system builtins             |
| `assay-engine`  | Workflow scheduler + workers; auth; vault; durable event log; persistence    |
| `assay-hostops` | Read-only dashboard library (containers, services, logs, audit, snapshots)   |
| `assay-ops`     | Imperative state convergence: SSH bootstrap; peace Items for declarative ops |
| `<app>`         | Application composition (brand, pages, services, entry point)                |

`assay-engine` and `assay-ops` are complementary, not overlapping:

- `assay-engine` runs **Temporal-style replay workflows** — long-lived, retryable,
  durable-event-log, signals, sleep, child workflows. Imperative orchestration of steps.
- `assay-ops` runs **Nix-style declarative flows** — state-discover, compute diff, converge.
  Idempotent, resumable, diffable. Pure local execution via peace.

Bridge: `assay-engine` workflows schedule `assay-ops.converge(flow, params)` activities
when they need declarative state convergence. The two compose; neither subsumes the other.

## Bootstrap flow

```
assay-ops bootstrap -i inventory.yaml [-l host-pattern]
```

1. Parse `inventory.yaml` (host addresses + connection params + per-host vars).
2. For each host (parallel via fn_graph):
   - Open SSH session via duxcore.
   - Run a peace flow `bootstrap.yaml` that installs:
     - `assay` binary at `/usr/local/bin/assay`
     - `assay-engine` binary + `/etc/systemd/system/assay-engine.service` +
       `/etc/assay-engine/engine.toml`
     - `assay-ops` binary at `/usr/local/bin/assay-ops` (so post-bootstrap can run it
       locally, no SSH back to controller for ops)
     - `assay-hostops` lua tree at `/opt/assay-hostops/` (pinned version)
     - Consumer app lua tree at `/opt/<app>/`
     - `/etc/systemd/system/<app>.service`
     - Bootstrap secrets (admin token for engine, etc.)
3. Enable + start systemd units (`assay-engine.service`, `<app>.service`).
4. Verify dashboard is reachable on `127.0.0.1:8080`.
5. Surface tunnel/proxy hint (operator wires up tailscale serve or cloudflared
   separately).

## Ongoing ops flow

After bootstrap, hosts have `assay-ops` installed locally. Ongoing operations dispatch
through `assay-engine`:

```
DASHBOARD                 ENGINE                       OPS WORKER (on-host)
   |                         |                              |
   | POST /api/workflows     |                              |
   |------------------------>|                              |
   |                         |--- claim_workflow_task ----->|
   |                         |                              |
   |                         |   replay handler             |
   |                         |   yield ScheduleActivity     |
   |                         |<-----------------------------|
   |                         |                              |
   |                         |--- dispatch activity ------->|
   |                         |   "assay_ops.converge"       |
   |                         |                              |
   |                         |       peace.run(flow)        |
   |                         |       ├─ state-discover      |
   |                         |       ├─ compute diff        |
   |                         |       └─ apply (idempotent)  |
   |                         |                              |
   |                         |<--- activity result ---------|
   |                         |   { outcome, state_diff }    |
   |                         |                              |
   | SSE: workflow_complete  |                              |
   |<------------------------|                              |
```

The dashboard never invokes `assay-ops` directly. Always through an `assay-engine`
workflow. This buys durability, retry, audit, replay-safety.

## Workflow execution architecture

Two-tier model: **per-host engine always**; **orchestrator engine only when fleet ops
demand it.**

### Per-host engine (always present after bootstrap)

```
managed host
├── assay                                    runtime, dashboard
├── assay-engine                             scheduler + workers + activity workers
├── assay-ops                                library invoked by activity workers; CLI
└── /var/lib/assay-ops/                      peace state per flow
```

- **Scheduler.** Elected leader via postgres advisory lock (sqlite is single-instance).
  Polls every 15s; evaluates cron; marks PENDING workflows.
- **Workers.** Poll `/workflow-tasks/poll`, claim a workflow, replay its handler,
  yield commands back. Multiple workers parallel on one queue.
- **Activity workers.** For `assay-ops` activities, the worker invokes the `assay-ops`
  library against a peace flow locally. Same process as engine workers (small deploys)
  or separate processes (scale + isolation).
- **Recovery.** `dispatch_recovery.rs` background loop releases stale leases (30s
  heartbeat) so a crashed worker doesn't block the queue.

Host-local workflows run end-to-end on the host. If the host is down, only its workflows
pause; other hosts continue independently. The dashboard on each host can surface its
own workflow status without depending on a central component.

### Orchestrator engine (added when fleet ops demand it)

A designated controller host runs an additional `assay-engine` instance with its own
DB and queue. Fleet workflows (rolling upgrade across hosts, multi-host migration,
fleet-wide backup verification) live here. Activities reach managed hosts in one of two
dispatch modes.

**SSH dispatch mode** (simpler, default for fleet ops):

```
ORCHESTRATOR ENGINE                       MANAGED HOST
   |                                          |
   | yield ScheduleActivity                   |
   |   "remote_converge"                      |
   |   { host: "host-x", flow, params }       |
   |                                          |
   |--- duxcore SSH session --- ssh ----+    |
   |                                    |    |
   |                                    +-->  /usr/local/bin/assay-ops apply ...
   |                                          (peace flow runs locally on target)
   |<-- captured stdout + exit code ---+      |
   |                                          |
   | activity result returned to workflow     |
```

Activity worker on the orchestrator uses duxcore to run `assay-ops apply` remotely.
No assumption that the target host's engine is healthy or reachable on a network port.

**Engine-relay dispatch mode** (more powerful, durable across the boundary):

```
ORCHESTRATOR ENGINE                       MANAGED HOST'S ENGINE
   |                                          |
   | yield ScheduleActivity                   |
   |   "relay_workflow"                       |
   |   { host: "host-x", workflow, input }    |
   |                                          |
   |--- POST /api/workflows/start ---------->|
   |                                          |
   |                                          | runs workflow locally;
   |                                          | persists own event log
   |                                          |
   |<-- SSE / poll for completion ----------- |
   |                                          |
   | child workflow outcome surfaces in       |
   | orchestrator's event log + dashboard     |
```

Orchestrator schedules a child workflow on the target host's engine via HTTP. That
workflow runs locally on the target with full durability; orchestrator awaits the
result. Both engines maintain their own event logs; the chain is fully audited.

### Mode selection

- **SSH mode** for activities that don't need their own durability story (one-shot
  config drops, package installs, file pushes). Simpler dispatch, no inter-engine API.
- **Engine-relay mode** for activities that need durability on the target side
  (long-running migrations, multi-step host-local workflows, anything where the
  orchestrator might restart while the target is still working).

Default to SSH; escalate to engine-relay when a workflow's needs warrant it.

### Pre-bootstrap (no engine yet)

`assay-ops bootstrap` runs from any controller — laptop, CI runner, bastion. Uses
duxcore SSH directly; peace flow runs _locally on the controller_ with Items that
invoke remote shell. Bootstrap leaves `assay`, `assay-engine`, `assay-ops`,
`assay-hostops`, and the consumer app installed under systemd. From that point the
host is engine-driven.

## Scaling model

### Workers are singletons per process, decoupled from dashboard users

Each consumer-app process spawns **one** worker coroutine via
`async.spawn(workflow_registry.start)` at boot. That coroutine loops on
`wf.listen({queue})` indefinitely, claiming one workflow at a time. Adding
dashboard users does not spawn additional workers — HTTP requests share `http.serve`,
worker work is independent.

```
<app> process (one)
├── http.serve              ← all dashboard users share this
├── async.spawn(wf.listen)  ← ONE worker coroutine, lives for process lifetime
                              never spawns more, never accumulates
```

A pod / process restart drops the worker coroutine; the new process starts a fresh
one. No leak surface tied to user count.

While a worker is busy on a task it does not poll for the next one. So if a workflow
takes T seconds and only one process replica is running, the next workflow on that
queue waits T seconds. The mitigations are below.

### Multi-customer = multi-deployment, not multi-tenant

Each customer runs their own deployment of the stack on their own infrastructure: own
engine, own workers, own dashboard, own database. Same code, separate state. No
shared queue, no shared DB, no namespace collisions across customers.

```
customer A's hosts             customer B's hosts             customer C's hosts
┌──────────────────┐           ┌──────────────────┐           ┌──────────────────┐
│ host-1           │           │ host-1           │           │ host-1           │
│  engine          │           │  engine          │           │  engine          │
│  worker          │           │  worker          │           │  worker          │
│  dashboard       │           │  dashboard       │           │  dashboard       │
│ host-2           │           └──────────────────┘           │ host-2           │
│ host-3           │                                          └──────────────────┘
│ orchestrator     │
└──────────────────┘
```

The engine's `namespace` parameter on `wf.listen({queue, namespace})` is used inside
a single deployment to scope queues to logical environments (e.g. `host-1` /
`host-2` / `staging`). It is not a multi-tenancy boundary; cross-customer isolation
is by deployment.

A future hosted control-plane offering — customers' orchestrators registering with a
central service for cross-customer admin / billing / license — is a separate product
layer and out of scope for the assay-ops architecture.

### Growth levers, in order of escalation

Within a single customer deployment, the four scaling levers, ordered by when they
start to matter:

| Load growing                            | Lever                         | What changes                                                                                                                                   |
| --------------------------------------- | ----------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| More concurrent dashboard users         | Add replicas of the app pod   | More HTTP capacity. Each replica also adds a worker; queue throughput scales.                                                                  |
| Slow workflows blocking fast ones       | Split queues by workflow type | E.g. `host-fast` for sub-second tasks, `host-slow` for migrations; workers subscribe to specific queues; light tasks don't queue behind heavy. |
| Worker work competing with HTTP latency | Split worker into its own pod | Dedicated worker pods (`replicas: N`) poll the engine; dashboard pods only serve HTTP. Same xandar pattern, two pod kinds instead of one.      |
| Engine itself becomes a bottleneck      | Run engine HA                 | Postgres advisory lock elects one scheduler; multiple engine API replicas behind a service; workers + dashboard hit the service.               |

### Day-1 shape

Per managed host, two systemd units:

- **`assay-engine.service`** — generic engine binary, sqlite or postgres backend.
- **`<app>.service`** — the consumer app process, embedding both `http.serve`
  (dashboard) and `async.spawn(wf.listen{queue})` (worker) in one assay VM.

For a customer with 100 hosts: 100 engines, 100 workers, 100 dashboards. Each host
operates independently. Cross-host coordination is the orchestrator's job, not the
per-host engines'.

### Orchestrator scaling

A designated controller host runs the orchestrator engine + worker for fleet
operations. Same scaling levers apply — replica count of the orchestrator's worker
process scales fleet-workflow throughput; queue splitting separates fast fleet ops
from slow migrations; HA the engine when one instance is no longer enough.

The orchestrator's queue is **separate** from per-host queues. Per-host engines have
their own queues (`<host>-ops`); the orchestrator has a fleet queue (`<customer>-fleet`).
Workers subscribe to one or the other.

## Replacement mapping vs ansible

The combination of `assay-engine` + `assay-ops` + `assay-hostops` replaces what ansible
covers today:

| ansible                             | assay-* equivalent                                               |
| ----------------------------------- | ---------------------------------------------------------------- |
| `ansible-playbook -i inventory ...` | `assay-ops apply -i inventory.yaml -f flows/*.yaml`              |
| Roles                               | Peace flows (Item composition)                                   |
| Modules (apt, systemd, file, …)     | Peace Items (rash module logic ported into Item `apply` hooks)   |
| Inventory file                      | `inventory.yaml` (duxcore parser to start)                       |
| Variables                           | Peace `Params` types (typed; checked at compile time)            |
| Templates (jinja2)                  | minijinja in the `template` Item                                 |
| `become: true`                      | duxcore `Privilege::WithSudo`                                    |
| ansible-pull (host self-manages)    | Per-host engine + scheduled workflow                             |
| AWX / Tower / Semaphore             | `assay-hostops` dashboard + engine workflow pages                |
| `--check` / `--diff`                | peace `apply_dry()` (framework-level, not per-module convention) |
| Idempotency                         | Framework-level via peace, not per-module convention             |
| Handlers (notify / listen)          | Peace Item `apply_check` + dependency edges in fn_graph          |

Capabilities net new vs ansible:

- **Resumable runs.** ansible: none; peace: framework-level — partially-applied flows
  resume where interrupted.
- **Durable orchestration.** ansible playbooks are one-shot; assay-engine workflows
  persist event logs, retry, replay-safely.
- **Type-safe parameters.** ansible YAML free-strings → peace Rust types (referential
  parameters between Items checked at compile time).
- **Dashboard integration.** Workflow status surfaces directly in the dashboard via the
  shared engine; ansible has no first-class dashboard.

Trade-offs accepted:

- **12-20 curated Items vs ansible's thousands.** The heavy tail (cloud-provider plugins,
  niche service plugins) isn't in scope for this product. Items can grow over time.
- **Day-0 maturity vs decades of ansible.** We pay this for production-grade workflow
  properties ansible doesn't deliver.

## Item library

Initial peace Items, written in Rust, ported from the corresponding rash modules:

| Item         | What it manages                                          | Privilege |
| ------------ | -------------------------------------------------------- | --------- |
| `apt`        | Debian/Ubuntu package install/upgrade/remove             | WithSudo  |
| `systemd`    | Unit installation, timer creation, enable/start/restart  | WithSudo  |
| `service`    | start/stop/restart/enable/disable for a named unit       | WithSudo  |
| `file`       | Mode, owner, symlink, removal of files and dirs          | varies    |
| `copy`       | Drop a file with mode/owner; from controller-side source | varies    |
| `template`   | Render a template (minijinja) and drop the result        | varies    |
| `lineinfile` | Edit one or more lines in a config file                  | varies    |
| `user`       | System user create/remove + shell/groups/home            | WithSudo  |
| `group`      | System group create/remove + members                     | WithSudo  |
| `package`    | Distro-agnostic wrapper over apt/dnf/pacman              | WithSudo  |
| `restic`     | Repo init, schedule, run, prune, restore                 | WithSudo  |
| `tailscale`  | tailscale up/down + auth key                             | WithSudo  |
| `command`    | Execute an arbitrary command (escape hatch)              | varies    |
| `get_url`    | Download a file from URL with checksum verify            | varies    |
| `unarchive`  | Extract tar/gz/bz2/xz/zip                                | varies    |
| `set_vars`   | Set flow-scoped variables                                | n/a       |
| `assert`     | Verify a condition; fail flow if not met                 | n/a       |
| `wait_for`   | Block until a port / file / command condition is met     | n/a       |
| `pause`      | Sleep for a duration                                     | n/a       |

Each Item ports the imperative apply logic from the corresponding rash module into a
peace `apply()` hook, plus implements `state_current()`, `state_goal()`, `state_diff()`,
`apply_dry()`, and `apply_check()` — the methods that turn a one-shot module into an
idempotent, diffable, resumable Item.

## Comparison reference

For the record, what the candidates offer on the properties that mattered:

| Property                                | ansible   | rash       | dux         | peace               | regent        | **assay-ops**             |
| --------------------------------------- | --------- | ---------- | ----------- | ------------------- | ------------- | ------------------------- |
| Single binary on controller             | ✗         | ✓          | ✓           | N/A (lib)           | N/A (lib)     | ✓                         |
| No python on controller                 | ✗         | ✓          | ✓           | ✓                   | ✓             | ✓                         |
| Remote orchestration (SSH)              | ✓         | ✗          | ✓           | bring-your-own      | ✓             | ✓ (duxcore)               |
| Idempotent execution                    | per-task  | per-module | per-module  | **framework-level** | per-attribute | **framework-level**       |
| Resumable after interrupt               | ✗         | ✗          | ✗           | **✓**               | depends       | **✓**                     |
| Diff (current vs goal, dry-run)         | partial   | ✗          | ✗           | **✓**               | partial       | **✓**                     |
| Type-safe parameters                    | ✗         | ✗          | ✗           | **✓**               | ✓             | **✓**                     |
| Concurrent execution graph              | ✓ (forks) | ✓          | ✓ (rayon)   | **✓ (fn_graph)**    | depends       | **✓**                     |
| Out-of-box module / item count          | thousands | ~180       | 8           | 4                   | 8             | 12-20 (curated)           |
| Library API (drivable from another bin) | ✗         | ✗          | via duxcore | ✓                   | ✓             | ✓                         |
| Serializable tasks for distribution     | n/a       | ✗          | ✗           | ✗                   | **✓**         | ✓ (via peace state files) |
| Mature & active                         | ✓         | ✓          | maintenance | ✓                   | pre-release   | (we drive)                |

`assay-ops` inherits production-grade properties from peace's framework, SSH transport from
duxcore (a stable library underneath a maintenance-mode CLI), and item logic from rash
(largest ready-to-port reservoir). Regent is tracked as a potential substrate replacement
once it stabilizes; its `RegentTask` shape is closer to a distribution-ready unit of work
than peace's local-only `flow` artifact, which may matter at fleet scale.

## Repo and crate layout

`assay-ops` lives in the assay workspace as a sibling crate:

```
assay/                                  (existing workspace)
├── Cargo.toml                          workspace members += assay-ops
├── crates/
│   ├── assay/
│   ├── assay-auth/
│   ├── assay-dashboard/
│   ├── assay-domain/
│   ├── assay-engine/
│   ├── assay-vault/
│   ├── assay-workflow/
│   └── assay-ops/                      NEW
│       ├── Cargo.toml
│       ├── src/
│       │   ├── main.rs                 CLI entry
│       │   ├── lib.rs                  library API for assay-engine activities
│       │   ├── transport/              duxcore wrapper
│       │   ├── items/                  peace Item implementations
│       │   ├── flows/                  reusable flow definitions
│       │   └── inventory.rs            inventory parser
│       ├── examples/
│       └── tests/
```

This evaluation repo (`assay-infra`) holds the design + benchmarks + comparative
playbooks, not the production tool. Once `assay-ops` lands in the assay workspace and
ships, this repo's role narrows to comparative-runs archive and future-substrate
evaluation.

## Methodology — measurements (action items)

1. **Build peace example.** `cargo build --release` of `envman` in `/opt/forks/peace`.
   Record stripped binary size and the peace runtime portion of it.
2. **Build duxcore standalone.** `cargo build --release` in `/opt/forks/duxcore`.
   Record stripped size of the lib + its example bin; subtract overhead to estimate
   the transport-only cost. Also build dux at `/opt/forks/dux` for the CLI overhead
   comparison.
3. **Build assay standalone (baseline).** `cargo build --release -p assay-lua` in
   `/opt/code/assay`.
4. **Prototype one Item end-to-end.** `apt` is the pilot. Apply / state_current /
   state_goal / state_diff / apply_dry / apply_check / clean. Run against a throwaway
   container or nspawn machine. Validate idempotent rerun, dry-run output, and
   diff-only-changed-paths behaviour. Measure the `assay-ops` binary size delta vs.
   peace baseline.
5. **Bootstrap pilot.** Write a minimal peace flow that installs `assay` + a stub
   service unit on a fresh debian container. Drive it via `assay-ops bootstrap` over
   SSH. Verify the host comes up correctly, and `assay-ops apply` re-run is a no-op.
6. **Engine integration pilot.** Define an `assay_ops.converge` activity in
   `assay-engine`. Run a workflow that schedules it. Measure end-to-end latency from
   workflow start to activity result.
7. **Track regent.** Re-evaluate at v0.5+ or first tagged release. If the substrate
   shape (serializable tasks, distribution-ready) outpaces what we'd get from peace,
   consider migrating.

## Open questions

1. **`russh` vs `ssh2` for transport.** duxcore uses `ssh2` (libssh2 C-wrapper), which
   means a `libssh2` dynamic dependency or a vendored static build. `russh` is pure
   Rust. For static-musl builds, `russh` is cleaner. Decision deferred; ship with
   duxcore initially, swap if static-build pain arises.
2. **File transfer for Items.** duxcore exposes only command exec, no SFTP/SCP. Items
   that ship a file (`copy`, `template`) currently have to use `cat` + heredoc through
   exec channels (the same workaround dux's `lineinfile` uses). For binary file
   transfer, this is impractical. Either add SFTP via `ssh2` directly, or use russh's
   sftp.
3. **Inventory format.** duxcore has a hostlist YAML parser. Reuse it, or define a
   richer inventory schema (groups, vars, vault-decrypted secrets)? Defer; start with
   duxcore's parser and extend if needed.
4. **State storage location.** peace stores state under `.peace/<profile>/<flow>/`.
   Move to `/var/lib/assay-ops/<profile>/<flow>/` for system-wide deploys; respect
   `$XDG_DATA_HOME` for per-user runs.
5. **Activity worker placement.** Same-process as engine worker (low-overhead) or
   separate process (isolation, restart independence)? Engine already supports remote
   worker pools via HTTP polling; mirror that for activity workers if warranted.
6. **Privilege model in Items.** Each Item declares its escalation needs in its
   `Params` type. Engine-side activity dispatch passes through to peace; peace passes
   to duxcore via the `Privilege` enum. Document this end-to-end.
