# factory-kit

The factory is a process for building software with AI executors: features
arrive as vertical **slices**, each slice is delivered from a pre-decided
**brief**, and conformance is enforced by named, machine-checkable gates —
manifests, guardrail scripts, tests — rather than by reviewer vigilance.
Humans own design and the merge; executors execute mechanically and never
route around a gate. This repo is the process contract: the vocabulary, the
spec formats, and the rules that every app repo instantiates. It holds prose
and spec examples only — no shared code, ever (see Coupling below).

## Repo index

| Repo | Role |
|---|---|
| `factory-kit` (this repo) | Process contract: vocabulary, spec formats, worked manifest examples. |
| `VitaTrack` | First instantiation. Its factory layer lives in its own repo (`docs/factory/`, `shards.yaml`, `storymap.yaml`) — pre-dates this kit. |
| `stack-orrery` | Second instantiation: a static-JS system-design simulator built by the factory, from the factory. |

## Vocabulary

These meanings are locked. Changing one is a kit change, not a local one.

- **factory** — the process itself: brief → slice → gates → DoD → human merge.
- **slice** — a vertical feature unit owning its logic end-to-end: a folder,
  a manifest entry, a story-map entry, its tests. *Not* "shard": `shard` is
  reserved for its systems meaning (the orrery simulates sharded databases;
  a database shard is never a feature unit).
- **slices.yaml** — the slice manifest. Every app repo owns exactly one.
  Which roles exist inside a slice is app-defined; the meta-rules that keep
  the manifest honest are factory-readable and identical everywhere
  ([SLICES.md](SLICES.md)).
- **brief** — the unit an executor works from: a committed plan document
  ([PLAN-FORMAT.md](PLAN-FORMAT.md)) that is the single source of truth for
  the work. Chat context is not a brief.
- **tier** — the strength-and-price class a rule or ledger records in place
  of a model name, defined in [FACTORY.md](FACTORY.md).

## The docs

- [SLICES.md](SLICES.md) — slice-manifest meta-grammar (fields + meta-rules).
- [PLAN-FORMAT.md](PLAN-FORMAT.md) — briefs and plans: checkbox ticks, cold resume, sub-agent dispatch.
- [DESIGN-REVIEW.md](DESIGN-REVIEW.md) — pre-briefing design-before-code checklist (`DL-002` fact-check + guardrail dry-run).
- [DEBT-REGISTER.md](DEBT-REGISTER.md) — technical-debt register: open / closed / defect shapes + human-intervention capture.
- [METRICS.md](METRICS.md) — slice metrics, intervention ledger, and OpenCode session telemetry.
- [BATCH-OPS.md](BATCH-OPS.md) — long mechanical loops: fresh session driven by a committed `STATE.md` handoff; the lead stays a consumer that reads RESULTS.
- [FULL-REVIEW.md](FULL-REVIEW.md) — the periodic deep review: trigger (start-of-month or cadence count, human-approved, never auto-fired), the four-phase pipeline (map → briefs → verified reviews → ranked assessment), findings→register wiring, capability-tier model contract.
- [PR-NOTES.md](PR-NOTES.md) — PR-body shape: decision half on top, record collapsed, review path with time cost, risk map, decisions needed.
- [CLAIM-LANGUAGE.md](CLAIM-LANGUAGE.md) — CHECKS / PINS / DOCUMENTS for guarantee-comments.
- [TEST-RULES.md](TEST-RULES.md) — the testing line: no-mock, no-double-200, entry-point coverage, click-through arrival.
- [AGENT-IDENTITY.md](AGENT-IDENTITY.md) — pointer to the machine GitHub identity runbook, now in [opencode-identity](https://github.com/awingrove/opencode-identity/blob/main/docs/agent-identity.md).
- [COCKPIT.md](COCKPIT.md) — the cockpit check: mechanically computed instruments posted beside an agent-authored PR.
- [FACTORY.md](FACTORY.md) — the process contract: DoD per slice, human gates, executor contract.
- [DESIGN.md](DESIGN.md) — the design-contract pattern (tokens + component rules), format not content.
- [examples/](examples/) — worked stubs:
  [.NET MVC `slices.yaml`](examples/slices-dotnet-mvc.yaml),
  [static JS `slices.yaml`](examples/slices-static-js.yaml),
  [`slice-metrics.yaml`](examples/slice-metrics.yaml).

## Coupling

Each app repo **points at this repo; it never owns a copy of these docs.**
Enforcement scripts are per-app (they must run inside that app's CI), copied
from kit examples where examples exist; the kit itself carries no runnable
code. When an app and the kit disagree, the disagreement is resolved — by
fixing the app, or by fixing the kit in the same change (the kit is
load-bearing, not aspirational) — never by silently diverging.
