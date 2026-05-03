# AGENTS.md

## Repo purpose

Decision tracking + evaluation runs for the ops layer that supports `assay-hostops`
consumers. Records candidate analysis, comparative measurements, and the decided
architecture. Live deploy code lives elsewhere.

## Writing style

- Concise. No verbose framing, no duplicate TL;DR + Why sections.
- No human-time estimates. Quantify in concrete units (file count, LOC, MB binary
  delta, measured benchmark numbers).
- No "for our N hosts" or "current deployment is small" reasoning. Architecture
  decisions evaluate candidates on properties that matter at production scale.
- Strip client / operator / domain references on every pass. Use generic terms
  (`the controller`, `the host`, `consumer apps`, `the operator`).

## Markdown formatting

`dprint fmt` is the formatter; config is `dprint.json` at repo root. Run after every
markdown write or edit.

## Empirical claims

When numbers appear in plans (binary sizes, dep deltas, LOC, latency), attach a
methodology and link to the measurement notes under `benchmarks/`. Estimates are
labelled as such; measured values cite the procedure.
