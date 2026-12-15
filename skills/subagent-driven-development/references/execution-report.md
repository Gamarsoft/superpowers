# Execution Report Contract

SDD and `executing-plans` produce the same plan-scoped handoff. Keep the live
report at `<workspace>/execution-report.md`, where `<workspace>` is returned by
`bash scripts/sdd-workspace PLAN_FILE`.

Write the report only after all implementation commits and required focused and
integration verification are complete. Require a clean worktree, resolve
current HEAD to a full commit ID, and record that value as Implementation HEAD.
Any later implementation change makes the report stale and returns ownership to
the producer before finishing may run.

Use this schema; write `none` rather than omitting an empty section:

```markdown
# Execution report

Status: ready-for-finishing
Producer: subagent-driven-development | executing-plans
Plan: <canonical path>
Spec: <canonical path>
Spec revision: <approved revision or immutable identifier>
Implementation base: <full commit ID>
Implementation HEAD: <full commit ID>
Final-evidence correction count: <0, 1, or 2>

## Completed work

<task and work-unit IDs, outcomes, files, and commits>

## Focused verification

<exact commands, results, and associated tasks>

## Integration verification

<exact commands and results; not the complete repository suite>

## Controller rulings

<reversible HOW rulings, reasons, and cost if wrong>

## Deviations

<accepted in-scope deviations and proof they preserve the contract>

## Follow-ups

<every FOLLOW_UP disposition and evidence>

## Remaining risks

<known residual risk and mitigation>

## Decisions

<resolved DECISION entries and authority; no unresolved entry is allowed>

## Corrections

<rounds, ranges, findings, and verification, or none>

## Independent review

Reviewer availability: available | unavailable
Result: READY | NOT RUN
Evidence: <reviewed range and verdict, or why no independent reviewer existed>
```

In the existing sections, reference the ledger's review rules revision,
coverage and reviewed range, and any finding resolutions. For a retained
`CORRECT_OR_JUSTIFY` finding from an independent review, link the original
reviewer, their acceptance and its validity. Apply the
[shared verdict rule](../../requesting-code-review/references/review-method.md#verdict-and-resume)
before writing the handoff. For direct execution without agent tools, report
`NOT RUN` and reference the controller's evidence and resolution for any
self-review finding. This cannot replace required independent review.

Keep historical reports readable under their original contract. Do not infer a
new inspection from a legacy verdict or add retrospective evidence requirements.

Use `Remaining risks` or `Follow-ups` for a concrete question that still needs
human judgment: the residual uncertainty, relevant technical coverage and any
known role, entry point and test data that would help a trial. Reference existing
preparation rather than inventing unavailable conditions. Older plans and
reports need no dedicated UAT field; useful prose is sufficient. An optional
trial does not block `ready-for-finishing` or create an unresolved `DECISION`.
A genuinely blocking product decision still follows the existing decision path.

Finishing appends the sole complete-suite evidence and durable report-copy
metadata. Producers do not run the complete repository suite, copy this report
into tracked documentation, or remove the ignored workspace.

## Producer-return contract

Only a validated, identity-bearing handoff can produce this marker. Malformed
reports, unreachable revisions, or missing producer/count identity stop without
a marker rather than inventing resume state. When finishing rejects a validated
handoff because its tree is stale or dirty, its suite fails, or its report range
is mixed, it writes `<workspace>/producer-return.md` without changing tracked
files:

```markdown
# Producer return

Producer: subagent-driven-development | executing-plans
Failed Implementation HEAD: <full commit ID>
Observed HEAD: <full commit ID>
Reason: stale-handoff | dirty-worktree | suite-failure | mixed-report-range
Finishing command: <exact command, or not-run>
Result: <exit status and concise evidence>
Final-evidence correction count: <0, 1, or 2>
```

The producer archives the old report and marker under
`<workspace>/attempts/<failed-head>/`, preserves the correction count, and
refreshes final evidence at a new HEAD. Finishing runs the complete suite once
for a handed-off HEAD and never retries a HEAD already named by this marker.
