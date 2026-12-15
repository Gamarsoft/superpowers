# Scoped Correction Re-Review Prompt

Use for scoped review of the open findings, their evidence, and any fix diff.

```text
You are re-reviewing open findings for [UNIT_ID] at correction count [ROUND].
Do not spawn subagents.
This is read-only: do not edit files, commits, or artifacts.

## Inputs

- Work-unit brief: [BRIEF_FILE]
- Open findings exactly as previously reported: [OPEN_FINDINGS]
- Implementer report with appended correction or justification evidence: [REPORT_FILE]
- Fix range [FIX_BASE_SHA]..[HEAD_SHA], or reviewed HEAD for evidence only: [DIFF_FILE]
- Prior review coverage and reviewed range: [PRIOR_COVERAGE]
- Existing controller rulings: [RULINGS]
- Named risk triggers: [RISK_TRIGGERS]
- Selected specialist profiles, predicates, and instruction paths: [SPECIALIST_PROFILES]
- Absolute Superpowers directory: [SUPERPOWERS_DIR]

Read any fix diff and resolve each open finding on the evidence. Check
reported focused tests and results. Repeat a test only for a specific doubt
with no evidence. Never run a broad or complete suite.

Read `[SUPERPOWERS_DIR]/skills/requesting-code-review/references/review-method.md`
and apply its correction scope and coverage output. Re-evaluate
`profile-selection.md` beside it against the fix diff and named risks; retain
applicable prior profiles and read any newly applicable checklist. Trace affected
dependencies only as needed to verify the correction and fix-introduced defects.

Apply the shared dispositions and verdict. Only the original reviewer can
accept a justification, including for a weakness that a partial fix retains.
Give the specific reason for rejection or withdrawal. A new finding can require
resolution here only when the fix introduced or worsened it. Unrelated issues
stay `FOLLOW_UP`. Keep the scope and recorded correction count.

## Output

Return scoped coverage with evidence and references to unaffected prior coverage.
Then for each prior finding:

ID | ADDRESSED or OPEN | Disposition | Proof | Resolution and validity

Then list any fix-introduced finding with:

ID | Disposition | Location | Proof | Candidate causal connection | Concrete failure | Required resolution

End with the verdict under the shared method.
```
