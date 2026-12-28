# COCKPIT.md — mechanical instruments beside the agent-authored PR

Every surface a reviewer reads on a factory PR — body, gate report, ledger
— is written by the agent being supervised. The cockpit is the app-side
check that computes state mechanically and posts it as one PR comment, so
the human steers from numbers where a machine can produce them and reads
the narrative as a claim, not as evidence. It adds instruments and no new
policy: every threshold it reads is an existing kit rule. The kit ships
this page and [examples/cockpit-paths.yaml](examples/cockpit-paths.yaml);
each app implements the check.

## Reading order

Four steps for a human reviewing a factory pull request:

1. **The cockpit comment.** Computed from the repository and the diff, not authored by the supervised agent — start where the narrative is checkable.
2. **"Decisions needed"** ([PR-NOTES.md](PR-NOTES.md)). The only place an edit to a protected path is authorised, and the list of choices the merge would make.
3. **The first pointer of the review path.** The author's honest ranking; if you read one file, this is it.
4. **The diff of the top risk area** ([PR-NOTES.md](PR-NOTES.md)). Where the change concentrates risk; the narrative is judged against code, not against itself.

## Instruments

| Instrument | What it tells the human | Evidence source | Derived |
|---|---|---|---|
| Gate | Whether the named gate passed on this exact commit | Check-run conclusions for the head SHA | Mechanical |
| Protected paths | Whether the PR touched rule docs, guards, workflows, the identity plugin, thresholds or the list itself — and whether each is named under "Decisions needed" | Diff of base to head against the base-branch list ([examples/cockpit-paths.yaml](examples/cockpit-paths.yaml)); PR body | Mechanical |
| Rejections (backstop) | Failed `build` runs on this PR's commits, in order | Check-run history per commit | Mechanical; CI-only |
| Test churn | Test files added, modified and deleted; assertion lines removed; added skip-or-focus lines; test titles removed | Diff of the test paths | Mechanical counts; the meaning is the human's |
| Ledger flags | `human_interventions` above 1, `guardrail_failures` of 10 or more, `fix_commits` above 0 | Diff of `slice-metrics.yaml` | Mechanical, on an agent-written file |
| Review path | 3–5 pointers that resolve; stated estimates that sum correctly | PR body and base file tree | Mechanical |
| Scope | Files changed but not named in the brief | Brief backticked paths against the diff | Mechanical, heuristic; optional |
| Demo | Whether counter-examples were exercised | Session transcript | Model-judged; never shown as mechanical |
| Supervision | Whether the lead and the executor ran the same configuration, and whether a run elevated above the default carries a recorded human decision | `lead_model`, `agent_model`, `agent` in the ledger entry for this PR's brief | Mechanical comparison on an agent-written file |

Counts are heuristics; what they mean is the human's to judge.

## Verdict

Red only for conditions the kit already calls a stop or a defect: a failed
required check; a protected-path edit not named under "Decisions needed";
two consecutive failed `build` runs with no human-authored comment after
the second. Amber for what the kit calls review material: assertion lines
removed, ledger thresholds, files outside brief scope, any open decision,
the lead and the executor on the same configuration, an elevated run with
no recorded human decision. Green otherwise. *Consecutive* and the colour
assignment are conventions of the plan that produced this page, not kit
text.

The verdict is advisory: the check reports success whenever it completes,
and human approval is the only block on a merge. One evidence-gated
exception: until calibration shows a protected-path edit that was not
named under "Decisions needed" on a real PR, such an edit is a red
advisory verdict; if calibration shows one, it becomes a failing check.

## Steering commands

These already exist in the kit; this page documents them and invents none.

| Command | When | Recovery if work is in progress |
|---|---|---|
| Sign off, or choose an option | Before the executor is dispatched ([DESIGN-REVIEW.md](DESIGN-REVIEW.md)) | Not applicable |
| Adjudicate a conflict with the brief | When the executor or lead has stopped ([PLAN-FORMAT.md](PLAN-FORMAT.md)) | Resume cold from the first unticked step |
| Stop | Any time | Interrupt the session; committed ticks and commits are the resume point; the lead amends the brief in the same change before redispatching |
| Request changes | PR open | Fix commits ride the branch; a new head commit re-runs the cockpit |
| Approve and merge | PR open, checks green | Server-enforced |
| Launch or defer a full review | At a scheduled gate ([FULL-REVIEW.md](FULL-REVIEW.md)) | Per that doc |

A pull-request comment does not reach a running session. The reliable stop
is interrupting the lead session; the comment is the durable record.

## Workflow constraints

Binding for the app's workflow file:

1. Runs on `pull_request_target` with types opened, synchronize, reopened, edited — the review-path instrument reads the body, and `edited` avoids the stale-snapshot trap ([PR-NOTES.md](PR-NOTES.md)).
2. Skips unless the head repository is this repository.
3. Never checks out, imports or executes PR-branch code; fetches the head SHA for diffing only. No later workflow executes PR content.
4. Never interpolates PR-controlled text into a shell block — title, body, branch name, commit messages, author name, file paths or contents; passes PR data through quoted environment variables.
5. Checks out the base at the event's base SHA, not a branch name that may advance, and runs the instrument from that checkout.
6. Reads the protected-path list from the base checkout only.
7. Reads the diff as data (`git fetch` plus `git diff`, or the files API with pagination), NUL-delimited because filenames are untrusted.
8. Treats everything from the PR as untrusted input: parses ledger YAML with a size cap and no custom tags; on a parse failure an instrument reports "could not read", never a value.
9. Requests only `contents: read`, `pull-requests: write`, `checks: write` — no secrets, no id-token, no persisted credentials.
10. Uses one concurrency group per PR with cancel-in-progress, one check run named `cockpit` per head SHA, one upserted comment carrying a stable marker.
11. Sets a job timeout and pins actions to a commit SHA.
12. Concludes success whenever the job completes; an instrument crash is reported as a distinct "instrument error" in the summary and comment. The only conclusion failure is the evidence-gated exception under Verdict.

One setting sits outside the file: GitHub restricts the `pull_request_target` trigger on public repositories until the repository admin allows it in the Actions policy. The repository admin must allow the trigger under Settings, Actions, Policies: a policy, enforced, with an event rule that permits `pull_request_target` for the cockpit workflow file only. Until then the workflow fails at startup on every run, with no job and no comment ([AGENT-IDENTITY.md](AGENT-IDENTITY.md)).

## What the cockpit cannot see

- Steering given in the lead session's chat — chat is not a brief ([PLAN-FORMAT.md](PLAN-FORMAT.md)).
- Which session authored a commit — lead and executor share one machine identity ([AGENT-IDENTITY.md](AGENT-IDENTITY.md)).
- Local gate rejections — the second-rejection rule lives in [FACTORY.md](FACTORY.md) and mostly fires on local runs; the in-session count stays with the app's session extractor, which has under-counted.
- Actual reading time — the review path's time-cost promise is testable ([PR-NOTES.md](PR-NOTES.md)), but nothing records the reading.
- A protected-path edit the agent does name — reading "Decisions needed" remains the control ([PR-NOTES.md](PR-NOTES.md)).

## Status

In calibration: every reported value is compared against the human's own reading on real PRs before anything becomes blocking. Reference implementation: `stack-orrery/scripts/cockpit.mjs` and `stack-orrery/.github/workflows/cockpit.yml`. The cockpit check becomes a required check only after calibration.
