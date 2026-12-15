# Shared review method

Use this contract for code reviews within the calling workflow. Specification
and plan-readiness reviews have their own dispositions.

## Inspect the change

Read the requirements and complete recorded diff. Trace changed behavior through
its callers, consumers, state, and error paths. Inspect relevant unchanged code
when it establishes those contracts; do not audit unrelated code. Treat reports
and test summaries as claims. When a report claims automated test coverage, inspect the actual test source,
assertions, fixtures, and relevant mocks. If that source is unavailable, mark
Test adequacy NOT CHECKED and request the missing artifact. Implementation
equivalence and a prose test summary cannot establish assertion quality.
Distinguish reported results from independently observed results. Revisit files when tracing a dependency requires it.

Apply `profile-selection.md` to the actual changed files and named risks. Plan
selections are inputs, not an exhaustive list. Record each selected path, its
predicate, and the files or behavior it covers. Read the selected checklists.
A reviewer who discovers an omitted applicable profile reads and applies it in
this same review, recording the addition. This does not create another gate.

## Baseline coverage

Apply every row to the review's scope, including ordinary work units. For a
non-code change, check the affected instructions or artifact contracts and mark
code-only checks N/A with a concrete reason.

| Area | Inspection required |
| --- | --- |
| Contract and behavior | Map acceptance criteria to implementation paths. Check missing and extra behavior, return values, state transitions, and preserved invariants. |
| Failure paths | Trace failed I/O, rejected inputs, exceptions, partial writes, cleanup, and recovery where present. Verify errors reach the correct caller and cannot become false success. |
| Boundary conditions | Inspect empty, missing, zero, limit, duplicate, and malformed inputs relevant to the contract. Check identity, isolation, and shared state when present. |
| Compatibility and integration | Trace affected callers and consumers, data shapes, defaults, configuration, and deployment assumptions. Check ordering, retries, concurrency, or migrations when changed behavior depends on them. |
| Test adequacy | Read assertions, fixtures, and mocks for changed behavior. Identify a plausible regression the tests would catch and a relevant failure or boundary they exercise. Check required TDD and integration evidence; a passing command alone does not prove coverage. |
| Maintainability | Inspect responsibility boundaries, duplicated rules, hidden coupling, and misleading abstractions. Check the implementer's required post-GREEN observation against the code, including the decision to keep it. If required but missing, vague, or contradicted, mark NOT CHECKED and request specific evidence from the implementer. |

Use specialist checklists to deepen applicable areas. Their smell lists are
questions to investigate, not automatic defects or new requirements. Missing
memoization, alerts, retries, or an abstraction is not itself proof of failure.

## Coverage output

Before the findings table, return:

Area / selected profile section | CHECKED / N/A / NOT CHECKED | Evidence | Finding IDs

Include one row for each baseline area and each relevant section of a selected
profile. Group inapplicable profile sections with a shared concrete reason.
CHECKED cites file:line, an inspected assertion, a traced path, or an evidence
artifact and explains what was established. A checklist path alone is not
coverage. N/A explains why the area does not apply. NOT CHECKED names missing
access or evidence and its impact; never disguise it as PASS or N/A.

## Findings

Use these dispositions and keep each finding's ID. Give a location, proof,
candidate causal connection, concrete consequence and smallest required
resolution for findings that require action. Preserve follow-ups and rejected
findings with their reasons. When empty, write `none`.

| Disposition | Meaning |
| --- | --- |
| `BLOCKING` | Proved defect caused by the change that threatens a contract or guarantee. Correct and verify it. |
| `DECISION` | Observable WHAT or protected, destructive, or external authority outside the controller's delegation. Obtain the decision. |
| `CORRECT_OR_JUSTIFY` | A weakness introduced or worsened by this change, with localized proof, a concrete consequence and a causal link. Correct it, justify it, or do both. |
| `FOLLOW_UP` | Unchanged debt or an adjacent improvement outside this delivery. Preserve it without expanding scope. |
| `INVALID` | Unsupported, contradicted, already covered, or preference only. Record why. |

For a shared rule, trace the changes that would need to stay in sync. Adding
another copy of a policy that must change together increases that cost even
when all copies behave correctly today. Resemblance alone proves nothing.
A broken guarantee is `BLOCKING`. Missing evidence is incomplete coverage.

## Justification

Require a verified constraint, a realistic alternative, the cost of retaining
the design and of changing it, guarantees preserved, and supporting evidence.
Apply this also to any weakness left by a partial correction. Passing tests
or the cost of revalidating callers alone cannot justify retention.

For an independent finding, only its original reviewer can accept its
justification. They may accept it, reject it with a specific reason, or withdraw
an unsupported finding. If unreachable, keep it open unless a correction is
verified. For a finding from self-review in direct execution without agent tools,
the controller assesses their own justification on the same evidence and records
independent review as `NOT RUN`. That assessment cannot replace required review.

Attach the outcome, evidence, valid scope and reason to reopen to the finding.
A factual clarification without code change uses no correction turn. Repeating
a rejected justification does not extend the exchange.

## Verdict and resume

Return `READY` only with complete applicable coverage and no unresolved
`BLOCKING`, `DECISION`, or `CORRECT_OR_JUSTIFY`. Otherwise return
`NOT READY` with the outstanding finding or evidence. The same condition
gates handoff even if a report claims readiness.

On resume, use the recorded rules revision or explicitly reconcile versions,
findings, coverage and counters. Stop a handoff if rules are incompatible or
a disposition is unknown. A rollback preserves open findings. Read older
reviews under their original contract without reclassifying their findings or
retroactively requiring new evidence.

## Correction and final review scope

For correction review, apply this method only to open findings, the fix diff,
and affected dependencies. Scope the coverage table accordingly; reference prior
coverage for unaffected areas. Re-evaluate profiles for fix-introduced behavior
and retain applicable prior selections. Do not restart the whole unit review.

For final integration, use the cumulative diff to trace whole-feature paths and
cross-unit contracts. Prior unit evidence can support unchanged local checks;
cite it with its reviewed range and verify later changes have not invalidated
it. Inspect the combined behavior directly. Unit READY verdicts alone do not
establish integration coverage.
