# PLAN-FORMAT.md — briefs and plans

A **brief** is the unit an executor works from. Its file is the single
source of truth for the work; chat history is not.

## When a plan exists

Feature work beyond ~3 tasks gets a committed plan at
`docs/plans/<feature>.md`, created before code. Smaller work may live in
the PR description — but anything that must survive a session boundary is a
plan file.

## Shape

```
# <feature> plan
**For agentic workers:** <any required spec/skill that travels with this
plan — executors read both; the spec is binding on every task below.>

## Hard rules        (only what this feature forbids; link out, don't restate)
## Steps             (checkbox tasks, below)
```

## Checkbox tasks

- Syntax: `- [ ] **Step N: imperative, file-specific action**`. Steps are
  numbered, name their files, and each ends in a commit or a named verify
  command. A step can be skipped _visibly_ (left unticked with a reason);
  a paragraph of prose can be missed silently — so the tracking lives in
  steps, not prose.
- A tick (`- [x]`) means the step's commit exists on the branch. Ticking
  ahead of the commit is a plan defect; the plan-tick checker requires
  every tick's claim to be evidenced in the diff.
- **Backticked tokens in step lines:** inside `- [ ]` / `- [x]` checkbox
  lines, reserve backticks for repo-relative file paths (or shell commands
  containing spaces). Do not wrap dotted domain literals (such as mini-IP
  addresses `10.20` or version numbers `1.2`) in backticks inside a step
  line, or the plan-tick checker will treat them as missing file paths.
- Sub-steps get their own checkboxes; never bury two verifiable actions in
  one step.

**Style note:** before restyling briefs, read the STE-brief experiment
report — `stack-orrery/experiments/ste-briefs/REPORT.md` — recommendation:
**do not adopt controlled-language briefs** (inconclusive under its
pre-registered rule; the observed quality losses came from brief-contract
defects, not prose style).

## Boundary contracts and counter-examples

A boundary contract that conditions on input — routing tables, narrative
machines, component responses, geometry families — is specified by its
branch conditions, not its happy path. Every such contract names at least
one **counter-example** the mechanism must treat differently ("a GET trace
keeps the Stage 4 story — no async 202"), and the brief's test list pins
that counter-example by name. A contract written only as the happy-case
script is a brief defect: the executor implements exactly what is written,
and the un-named branches are fabricated (or absent) versions of whatever
the happy case said.

The same discipline covers manifest references: every manifest field, id,
or test-ref named by a brief must be satisfiable in the repo's actual
manifest grammar. An unsatisfiable clause (C19's "story with the next
unused id" — storymap ids live on tasks, not stories) is a Step-1 brief
defect, handled as an authoring and human-review discipline — not a
mechanical prose checker. Registered as `DL-6` in stack-orrery's defect
register.

Satisfiability includes observability: every pin named by a brief —
positive or negative — must be assertable through a surface the same
brief permits. A counter-example whose only observation surface the brief
forbids (stack-orrery R3d's "crowd-tick labels survive relabel": the
brief froze the module, routed truth through a store reader that filters
hop-0 entries out, and assigned the rendered list to e2e) is the same
Step-1 brief defect. Registered as `DL-8` in stack-orrery's defect
register; the DL-8 row names this clause back (reciprocal pairing).

## Brief preflight

Before dispatch, the lead session runs `npm run preflight -- <brief>` (the
app's `scripts/preflight-brief.mjs`): lead-side, read-only, printing PASS or
FAIL per named cause. It resolves backticked step paths, `file::title` refs
against `test/**` / `e2e/**`, the permitted observation surface of each
`NAMED NEGATIVE:` clause, and the Step 1 line's preflight record. A FAIL
**blocks dispatch** (amend the brief and re-sign), not the gate; the PASS is
recorded in the brief's Step 1 line. Named negatives it catches before
dispatch: R3d's hop-0 relabel negative (`js/panel/journey-log.js` frozen, no
permitted observation surface) and R5a's false §2 premise. This is the
mechanical form of [DESIGN-REVIEW.md](DESIGN-REVIEW.md)'s
premise/observability dry-run; a preflight that edits the brief or reports
PASS with an unresolved contract is itself a defect.

## Cold-resume & sub-agent dispatch contract

Session context lives in the plan file, not in chat history. Once the human
design gate passes and Step 1 (the brief + any `DESIGN.md` amendment) is
committed, the lead session spawns a fresh sub-agent on the project's
configured executor model (asked of the human at bootstrap and recorded in
the app's `AGENTS.md` / `FACTORY.md`) to execute the remaining steps cold
from the brief. On resume — of a sub-agent, a new session, a new model, or a
different executor — read the plan and its Step-0 references first, then
continue from the first unticked step.
Updating the plan (ticks, newly discovered steps, decided questions) happens
in the same change that advances the work. If the plan's text conflicts
with a reviewer finding or a fresh recollection of the code, the plan loses
only by human adjudication (see [FACTORY.md](FACTORY.md) human gates) —
executors do not silently reinterpret the brief.

## Status precedence

Where plan status is summarized (dashboards, reports): explicit status >
whole-plan progress > checkbox counts. Positive whole-word completion
values are `done`, `complete`, `completed`, `shipped`; negated forms do not
complete a plan. Fenced or indented examples are never metadata.
