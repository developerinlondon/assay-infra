# assay-infra

Architecture and evaluation tracking for `assay-ops` — the new ops layer that supports
`assay-hostops` consumer applications.

## What `assay-ops` is

A new Cargo workspace member crate in the assay repo, shipped as a separate binary
alongside `assay` and `assay-engine`. Combines:

- [peace](https://github.com/azriel91/peace) — `Item` trait + `fn_graph` executor for
  framework-level idempotent / resumable / diffable / type-safe ops execution.
- [duxcore](https://crates.io/crates/duxcore) — thin `ssh2`-backed SSH transport (later
  swappable to `russh` for pure-Rust static builds).
- Curated peace Items mirroring core [rash](https://github.com/rash-sh/rash) modules
  — `apt`, `systemd`, `file`, `copy`, `template`, `lineinfile`, `user`, `group`,
  `package`, `restic`, `tailscale`, `command`, `get_url`, `unarchive`, `set_vars`,
  `assert`, `wait_for`, `pause`.

CLI for direct invocation from a controller; library API for `assay-engine` to invoke as
activities.

## Why a new tool

ansible / rash / dux on their own each fail one of the production-grade properties. peace
provides framework-level idempotency + resumability + diff but no SSH and no off-the-shelf
ops items. duxcore provides SSH but no framework. rash provides items but no transport
and no diff/resumability. The combination is the right tool — **and it doesn't exist
yet, so we build it.**

[regent](https://github.com/regent-project/regent-sdk) is the dux author's library-first
successor and is tracked as a potential substrate replacement once it stabilizes (v0.4.1
today, very active). Its serializable `RegentTask` shape is a strong fit for fleet-scale
distribution.

## Status

Spec written. Architecture in
[`.claude/plans/01-ops-layer-evaluation.md`](./.claude/plans/01-ops-layer-evaluation.md).

## Layout

```
assay-infra/
├── .claude/plans/        architecture + future plans
├── playbooks/            comparative runs (rash, dux, ansible) of the same workflow
├── peace_items/          experimental peace Item prototypes
├── benchmarks/           binary-size + run-time measurement notes
└── docs/                 evaluation notes, alternative-substrate tracking
```

## Reference

- `developerinlondon/assay-hostops` — dashboard library `assay-ops` supports
- `developerinlondon/knowhere` — first consumer application
- `/opt/forks/{rash,dux,duxcore,peace,regent-sdk}` — local clones of evaluated tools
- `/opt/code/assay` — assay workspace where `assay-ops` will land as a sibling crate
