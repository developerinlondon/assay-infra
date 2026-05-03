# 02 · assay-ops · Implementation spec

**Status:** spec
**Date:** 2026-05-03
**Predecessor:** [`01-ops-layer-evaluation.md`](./01-ops-layer-evaluation.md) — established
the runtime substrate (peace), SSH transport (duxcore), and Item library scope.
**Code home:** `/opt/code/assay/crates/assay-ops/` — sibling crate in the assay workspace,
released alongside `assay` and `assay-engine`.

## Purpose

`assay-ops` is the imperative state-convergence tool for `assay-hostops` deployments.
Two entry points:

- **CLI** — `assay-ops {bootstrap, apply, diff, clean, plan, lint}` for direct
  invocation from a controller. Covers fresh-host bootstrap from a laptop / CI
  runner / bastion, plus ad-hoc local convergence.
- **Library** — embedded by `assay-engine` activity workers. The
  `assay_ops.converge` activity calls `assay_ops::run_flow(flow_id, params,
  state_dir) -> FlowOutcome` against a peace flow. Each engine activity is one
  flow run.

Both entry points share the same flow definitions, Item library, transport, and
state storage.

## Crate structure

```
crates/assay-ops/
├── Cargo.toml
├── src/
│   ├── main.rs                       CLI entry (clap)
│   ├── lib.rs                        library API for engine activity workers
│   ├── cli/
│   │   ├── bootstrap.rs              `assay-ops bootstrap -i ... -f bootstrap.yaml`
│   │   ├── apply.rs                  `assay-ops apply -f flow.yaml [--dry-run] [--diff]`
│   │   ├── diff.rs                   `assay-ops diff -f flow.yaml`
│   │   ├── clean.rs                  `assay-ops clean -f flow.yaml`
│   │   ├── plan.rs                   `assay-ops plan -f flow.yaml` — render execution graph
│   │   └── lint.rs                   `assay-ops lint -f flow.yaml` — schema check + dry resolve
│   ├── runtime/
│   │   ├── mod.rs                    flow loader; peace runtime wiring
│   │   ├── flow_def.rs               `FlowDefinition` (YAML-parsed)
│   │   ├── flow_run.rs               flow → peace `Flow` + `ItemGraph`
│   │   └── outcome.rs                `FlowOutcome` (apply summary, diffs, errors)
│   ├── transport/
│   │   ├── mod.rs                    `Transport` trait
│   │   ├── local.rs                  in-process exec via `tokio::process`
│   │   └── ssh.rs                    duxcore wrapper (later: russh swap)
│   ├── inventory/
│   │   ├── mod.rs                    `Inventory` (parsed)
│   │   └── parser.rs                 starts from duxcore's hostlist parser
│   ├── items/
│   │   ├── mod.rs                    re-exports + Item registration
│   │   ├── apt.rs
│   │   ├── systemd.rs
│   │   ├── service.rs
│   │   ├── file.rs
│   │   ├── copy.rs
│   │   ├── template.rs
│   │   ├── lineinfile.rs
│   │   ├── user.rs
│   │   ├── group.rs
│   │   ├── package.rs
│   │   ├── restic.rs
│   │   ├── tailscale.rs
│   │   ├── command.rs
│   │   ├── get_url.rs
│   │   ├── unarchive.rs
│   │   ├── set_vars.rs
│   │   ├── assert.rs
│   │   ├── wait_for.rs
│   │   └── pause.rs
│   ├── flows/                        reusable flow definitions shipped with the binary
│   │   ├── bootstrap.yaml            install assay + assay-engine + assay-ops + hostops
│   │   ├── upgrade_stack.yaml        upgrade pinned versions in place
│   │   └── teardown.yaml             clean removal
│   └── engine_activity.rs            `assay_ops.converge` activity registration helper
├── examples/
│   ├── bootstrap_one_host.rs         minimal embedding example
│   └── apply_in_engine.rs            embedding inside an assay-engine activity worker
├── tests/
│   ├── items/                        per-item unit tests against test containers
│   ├── flows/                        end-to-end flow tests
│   └── transport/                    duxcore + local transport tests
└── README.md
```

## CLI surface

```
assay-ops bootstrap -i <inventory.yaml> [-l <host-pattern>] [--flow bootstrap]
  Fresh-host install. Default flow `bootstrap.yaml` shipped in the binary;
  override with `--flow path/to/flow.yaml`.

assay-ops apply -f <flow.yaml> [-i <inventory.yaml>] [--dry-run] [--diff]
                [--profile <name>] [--state-dir <path>]
  Converge a flow against the configured target (local by default, or remote
  hosts via -i). --dry-run reports planned changes without applying. --diff
  emits the structured state diff as YAML.

assay-ops diff -f <flow.yaml> [...]
  Equivalent to `apply --dry-run --diff`.

assay-ops clean -f <flow.yaml> [...]
  Run each Item's `state_clean` to remove what the flow installed.

assay-ops plan -f <flow.yaml> [...]
  Render the resolved Item DAG. Useful for review before apply.

assay-ops lint -f <flow.yaml>
  Parse + schema-check + resolve params without contacting hosts.
```

Global flags: `--profile`, `--state-dir`, `--log-level`, `--quiet`, `--no-color`.

## Library API

```rust
// crates/assay-ops/src/lib.rs

pub use peace::cfg::Item;            // re-exports for downstream item authors

pub struct FlowSpec {
    pub flow_id: String,
    pub params: serde_yaml::Value,    // resolved against the flow's Params type
    pub state_dir: PathBuf,
    pub profile: String,
    pub transport: TransportSpec,     // Local OR Ssh { host, auth }
}

pub struct FlowOutcome {
    pub status: ExecutionStatus,      // Applied | NoChange | Failed | Interrupted
    pub diffs: Vec<ItemDiff>,
    pub errors: Vec<ItemError>,
    pub history_path: PathBuf,        // peace's per-run history dir
}

pub async fn run_flow(spec: FlowSpec) -> Result<FlowOutcome, OpsError>;
pub async fn dry_run(spec: FlowSpec) -> Result<FlowOutcome, OpsError>;
pub async fn diff(spec: FlowSpec)    -> Result<FlowOutcome, OpsError>;
pub async fn clean(spec: FlowSpec)   -> Result<FlowOutcome, OpsError>;

// Helper for engine activity registration.
pub fn register_engine_activity(
    engine_client: &assay_engine::Client,
) -> Result<(), OpsError>;
```

`assay-engine` activity workers call `register_engine_activity` once at boot, then
the engine dispatches `assay_ops.converge` activities to that worker; each call
maps to one `run_flow` invocation.

## Item authoring conventions

Every Item in `src/items/` follows the same shape:

- `Params` struct — `serde::Deserialize`, validated on flow load.
- `State` enum or struct — what `state_current` discovers. `serde::Serialize`
  for peace's YAML state files.
- `StateDiff` enum — the changes between current and goal. Drives the diff
  output and the `apply` decision.
- `apply()` — the imperative action. Reuses logic ported from the corresponding
  rash module's `Module::run`. Calls `Transport::run_cmd` rather than `tokio::process`
  directly so local + SSH paths share one implementation.
- `state_current()` — query the live state via `Transport::run_cmd` (e.g. `dpkg-query`,
  `systemctl is-active`).
- `state_goal()` — derive from `Params`; pure, no IO.
- `state_diff()` — compare current and goal; pure.
- `apply_check()` — return `ApplyCheck::ExecRequired` or `::ExecNotRequired` based
  on the diff. Drives idempotency (peace skips items where the diff is empty).
- `apply_dry()` — call `apply` but route `Transport` calls through a recording stub
  that captures intended commands without executing.
- `state_clean()` — produce the goal-state for "absent" / removal; applied via
  `clean` subcommand.

Each Item is one Rust file in `src/items/`. Shared command-formatting helpers
live in `src/items/util.rs`.

## Transport abstraction

```rust
#[async_trait]
pub trait Transport: Send + Sync {
    async fn run_cmd(
        &mut self,
        cmd: &str,
        privilege: Privilege,
    ) -> Result<CmdResult, TransportError>;

    async fn put_file(
        &mut self,
        local: &Path,
        remote: &Path,
        mode: u32,
    ) -> Result<(), TransportError>;

    async fn get_file(
        &mut self,
        remote: &Path,
        local: &Path,
    ) -> Result<(), TransportError>;
}

pub enum Privilege { Usual, WithSudo, AsUser(String) }
```

Two implementations:

- `transport::local` — in-process via `tokio::process::Command`. `put_file` /
  `get_file` are local fs copy. Used when `assay-ops` runs on the target host
  itself.
- `transport::ssh` — duxcore `HostHandler` wrapper. `run_cmd` is a direct
  passthrough; `put_file` / `get_file` are the gap (duxcore exposes only command
  exec). Day-1: implement them via `cat <<HEREDOC` for text files and
  `base64 -d` for binaries (works for small files; documented limit ~few hundred
  KB). Day-N upgrade: swap to `russh` which has native SFTP, or add SFTP
  directly via `ssh2`.

Items always go through `Transport`. They don't call `tokio::process` directly.
This keeps local + remote paths uniform.

## Inventory format

```yaml
# inventory.yaml
vars:
  global_var: value

hosts:
  host-a:
    address: 10.20.0.10
    user: ops
    auth:
      ssh_key: ~/.ssh/ops_ed25519
    vars:
      role: web

  host-b:
    address: 10.20.0.11
    user: ops
    auth:
      ssh_key: ~/.ssh/ops_ed25519
    vars:
      role: db

groups:
  web:
    hosts: [host-a]
    vars:
      service_port: 80
  db:
    hosts: [host-b]
```

Day-1 reuses duxcore's hostlist parser (it already supports `vars` + `hosts` +
`groups` with layered overrides). Extensions added incrementally:

- Vault-decrypted secrets (referenced by path in vars; decrypted at flow-load time
  via assay-engine's vault module).
- Dynamic inventory (script that emits the YAML; akin to ansible's
  `inventory_plugins`).

## Flow definition format

```yaml
# flows/bootstrap.yaml
id: bootstrap
description: Install the assay stack on a fresh host

params:
  assay_version: { type: string, required: true }
  engine_version: { type: string, required: true }
  ops_version: { type: string, required: true }
  hostops_version: { type: string, required: true }
  app_name: { type: string, required: true }
  app_version: { type: string, required: true }

items:
  - id: install_assay
    type: get_url
    params:
      url: "https://github.com/developerinlondon/assay/releases/download/v{{params.assay_version}}/assay-x86_64-unknown-linux-musl"
      dest: /usr/local/bin/assay
      mode: "0755"
      checksum_url: "{{ url }}.sha256"

  - id: install_engine
    type: get_url
    params:
      url: "https://github.com/developerinlondon/assay/releases/download/v{{params.engine_version}}/assay-engine-x86_64-unknown-linux-musl"
      dest: /usr/local/bin/assay-engine
      mode: "0755"
    depends_on: [install_assay]

  - id: engine_unit
    type: template
    params:
      src: templates/assay-engine.service
      dest: /etc/systemd/system/assay-engine.service
      vars: { ... }
    depends_on: [install_engine]

  - id: engine_started
    type: systemd
    params:
      name: assay-engine.service
      state: started
      enabled: true
    depends_on: [engine_unit]

  # ... assay-ops, assay-hostops, app, app unit, app started ...

post_apply:
  - assert: { condition: "http.code('http://127.0.0.1:8080/healthz') == 200" }
```

The flow's `params` block is what becomes the `Params` Rust type for the flow at
runtime. The `items` list is loaded into a peace `ItemGraph` with explicit
`depends_on` edges; missing edges where outputs feed inputs are inferred at lint.

## State storage layout

```
/var/lib/assay-ops/                    system-wide deploys (root-owned, 0700)
├── profiles/
│   └── <profile>/                     default: "default"
│       ├── flows/
│       │   └── <flow_id>/
│       │       ├── states_current.yaml  peace's current state
│       │       ├── states_goal.yaml     peace's goal state
│       │       ├── states_diff.yaml     latest computed diff
│       │       ├── params.yaml          last-applied params
│       │       └── history/
│       │           └── <ts>-<run-id>/   per-run record
│       └── inventory.yaml             cached inventory snapshot at last apply
└── lock/                              flock per profile to prevent concurrent applies

$XDG_DATA_HOME/assay-ops/              per-user runs (e.g. controller laptop)
└── (same shape under user home)
```

Layout follows peace's `<profile>/<flow>/` model (verified in
`/opt/forks/peace/crate/resource_rt/src/paths.rs`); we fix the root location and
add per-profile flock to make concurrent local-and-engine-driven applies safe.

## CLI examples

```
# Fresh-host install (controller-side)
assay-ops bootstrap -i inventory.yaml -l host-a

# Dry-run an upgrade against the current host
assay-ops apply -f flows/upgrade_stack.yaml --dry-run --diff

# Engine-driven (called by activity worker; not user-facing)
# (library API; equivalent to)
assay-ops apply -f flows/<workflow-derived-flow>.yaml --profile engine-<workflow-id>

# Lint a flow before commit
assay-ops lint -f flows/my_custom_flow.yaml
```

## Initial item library — by phase

Phase 0 (skeleton): no items; smoke tests for crate structure, transport facade,
and CLI scaffolding.

Phase 1 (first end-to-end): `command`, `file`, `copy`, `template`, `assert`,
`pause`. Enough to write a smoke-test flow that drops a file on a host and
asserts contents.

Phase 2 (host bootstrap): + `get_url`, `unarchive`, `systemd`, `service`,
`set_vars`, `wait_for`. Enough to land `flows/bootstrap.yaml` end-to-end.

Phase 3 (config management): + `apt`, `package`, `lineinfile`, `user`, `group`.
Covers ongoing host config workflows the engine will dispatch.

Phase 4 (managed services): + `restic`, `tailscale`. Covers backups + tunnel
management for `assay-hostops` consumers.

Each phase's items ship with unit tests against a debian throwaway container in
CI, plus a flow-level smoke test in `tests/flows/`.

## Engine activity integration

`assay-engine` workflow handlers (Lua) yield activities of type
`assay_ops.converge`. The activity worker is a Rust process that registered itself
via `assay_ops::register_engine_activity` at boot.

Activity worker boot, simplified:

```rust
let engine = assay_engine::Client::connect(&cfg.engine_url, &cfg.token).await?;
assay_ops::register_engine_activity(&engine)?;
engine.listen(WorkerOpts {
    queue: cfg.queue,
    namespace: cfg.namespace,
}).await?;
```

When an activity arrives, the worker invokes `assay_ops::run_flow(spec)` with the
flow + params + state dir derived from the activity input. Flow outcome
(`Applied`, `NoChange`, `Failed`, plus diffs / errors) is the activity result the
engine persists.

The activity worker is a separate binary `assay-ops worker --queue <q>` rather
than the consumer-app process embedding everything (xandar pattern). Reasons:

- Item application can be CPU- or IO-heavy; isolating it from the dashboard
  process keeps HTTP latency unaffected.
- The worker can scale replicas independently of the dashboard.
- The activity worker only needs to depend on `assay-ops` — no Lua VM, no
  dashboard surface, no consumer-app code.

If a deployment is small enough that the activity worker can co-locate with the
consumer-app process, that's a future optimization. Day-1 ships them separate.

## Testing strategy

| Layer                    | Where                    | What                                                                                                              |
| ------------------------ | ------------------------ | ----------------------------------------------------------------------------------------------------------------- |
| Per-Item unit tests      | `tests/items/<item>.rs`  | Each Item: state_current/goal/diff against a debian/alpine throwaway container; idempotent rerun; clean restores. |
| Transport tests          | `tests/transport/`       | local + ssh paths against a sshd-in-container fixture; privilege escalation; put/get_file fallback paths.         |
| Flow-level smoke tests   | `tests/flows/`           | Run each shipped flow end-to-end against a fresh container; verify post-conditions; verify rerun is no-op.        |
| Library API tests        | `tests/lib_api.rs`       | `run_flow` / `dry_run` / `diff` / `clean` direct invocations; embedding shape.                                    |
| CLI tests                | `tests/cli.rs`           | `assay-ops` subcommand argument parsing + exit codes (assert, snapshot).                                          |
| Engine integration smoke | assay-engine's tests-e2e | Workflow that schedules `assay_ops.converge` activity; verify result lifecycle.                                   |

## Phasing

Five implementation phases:

| Phase | Deliverable                                                                                                                                                             |
| ----- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 0     | Crate skeleton in assay workspace; CLI scaffolding; transport facade with local impl; phase-0 smoke test.                                                               |
| 1     | First six items (command, file, copy, template, assert, pause); first flow runs end-to-end on a local container.                                                        |
| 2     | duxcore SSH transport implementation; bootstrap flow + the items it needs; remote install of assay + engine + ops on a fresh debian container.                          |
| 3     | apt + package + lineinfile + user + group items; ongoing-config flows; engine activity registration + first end-to-end engine→ops integration.                          |
| 4     | restic + tailscale items; backups + tunnel flows; backups page integration with `assay-hostops` (read-only view of `restic snapshots --json`).                          |
| 5     | Hardening: russh transport swap evaluation; vault-integrated secrets resolution; orchestrator engine + remote_converge / engine-relay dispatch modes; release pipeline. |

Each phase ships its own crate version (semver patch bumps within a phase, minor
bumps between phases until 1.0).

## Open questions

1. **russh vs ssh2 (duxcore) for SSH transport.** duxcore is the day-1 choice for
   pragmatism; russh is the eventual goal for static-musl builds and native SFTP.
   Decide the swap point during phase 5 hardening.
2. **File-transfer cap on duxcore-backed transport.** `cat <<HEREDOC` works for
   small text files but caps practically around a few hundred KB and fails on
   binaries. Items needing larger transfers (`get_url`, `unarchive` source
   files) bypass via direct download from URL on the target rather than push
   from controller.
3. **Inventory schema extensions.** Vault-decrypted secrets and dynamic inventory
   are deferred to phase 5+. Initial schema mirrors duxcore's parser.
4. **Activity worker placement.** Separate binary by default. If small deploys
   want to co-locate with the consumer app, expose a `assay-ops::lib::activity`
   integration point that an assay-Lua consumer can invoke from a Lua worker.
5. **Idempotency of `command` Item.** `command` is the escape hatch and pure
   imperative. We require a `creates` / `removes` / `condition` parameter so it
   participates in diff semantics; otherwise it always runs (documented).
6. **Flow versioning.** Flows pinned to assay-ops major.minor. Cross-version
   flow compatibility tests in CI.
7. **Concurrent runs against the same flow.** Per-profile flock prevents
   concurrent local applies. Engine-dispatched runs go through the engine's
   queue which is single-claim per task. Cross-source coordination is the
   per-profile flock.
8. **Rolling-deploy semantics for fleet flows.** A fleet-level flow that
   converges N hosts wants serial-or-parallel-with-bounded-concurrency. Peace's
   fn_graph runs items in parallel; we'd model "host A" and "host B" as
   independent items with a synchronization Item between waves. Spec the
   pattern in phase 5.
