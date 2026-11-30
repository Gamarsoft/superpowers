---
name: guided-uat
description: Use when someone asks to try a change, test a delivered version, run human acceptance or resume a trial — « fais-moi essayer », « guide-moi pour la recette », « tester cette version », retour utilisateur ou reprise après correction. Applies to native Codex work, Superpowers handoffs and existing GSD context.
---

# Guided UAT

Help your human partner decide whether an identified version meets their needs. Spend human time on questions that require their observation or judgment. **Scope agreement, observed results and the global acceptance decision are three separate facts.**

Use the person's language and familiar product terms. Keep the conversation short; free text is enough. Browser control, screenshots and structured choices are optional.

## Establish the question

Use accessible conversation, approved decisions/spec, diff, report, UX evidence and runtime results. Distinguish expected behavior, implementation, verified behavior and remaining uncertainty. On a diff without a plan, inferred intent stays a hypothesis. Ask a targeted question when a contradiction changes the expected result or scope. Reuse an existing explanation; use `explain-work` when the change needs explaining.

For each possible journey, identify what decision a human trial could change. Weigh business impact, roles, visibility, novelty, consequences, relevant technical coverage, remaining uncertainty and human effort. A missing technical proof may need its technical owner rather than a human rerun. Web, mobile, API, infrastructure and internal tools all need a task suited to the actual judgment.

**Zero is a valid recommendation.** When an internal export change already has representative evidence for identical rows, order and agreed timing, with no changed business grouping or interface, recommend no human manipulation. Explain why and ask confirmation of that empty scope. Do not invent an export, timing or comparison task to fill the session. If grouping changes, a judgment on anonymized excerpts may be useful.

## Propose, then wait

The scope proposal contains, in this order:

1. The change and the human question that remains.
2. The proposed journey(s), why they matter and a realistic time range.
3. Significant exclusions; only useful priority distinctions: essential conditions acceptance, recommended reduces useful uncertainty, optional adds insight.
4. A direct request to approve that scope. **End the turn here.**

No manipulation instructions or state-changing preparation before explicit scope agreement, even for a one-minute fix with ready fixtures. Naming the journey is enough; save the steps for after approval. An explicit request to try a version starts scope selection; it does not approve your proposal. Choosing the UAT invitation at a handoff also still needs a scope proposal.

If the person adds or removes a journey, present the revised scope and wait for agreement again. If they reject it, offer an alternative or stop as requested. Confirm an explicitly requested empty scope too; its summary says “aucune recette humaine effectuée”. A delivery handoff with no useful human question needs no spontaneous invitation.

> « Le filtre “À traiter” se perdait au retour d’une fiche. La navigation interne est déjà vérifiée. Je propose seulement le retour système d’Android, environ une minute. La position de défilement reste hors périmètre. Ce périmètre te convient ? »
>
> Wait for agreement. Then give the system-back action and the expected retained filter.

## Prepare and guide the approved trial

Establish the actual served build/version, environment, entry point, role and data. A traceable mobile/backend build ID works. A local HEAD or responsive port alone does not identify served source; account for dirty changes. Reuse approved design/runtime evidence with its fixture limits.

After agreement, prepare a permitted local runtime and reproducible synthetic data as needed. Follow project permissions, use test-account references, mask sensitive data and isolate external effects. A forbidden access blocks that journey; report it or propose an authorized environment. Unknown version provenance permits an exploratory observation with an explicit attribution limit. Production, destructive or external operations require their own authorization.

Keep the observed action or judgment with the person. Present one coherent journey, then wait for their free response before proceeding:

| Question | Guidance after scope agreement |
| --- | --- |
| Precise regression or business rule | Give the critical action and its expected result. |
| UX discovery | Give a realistic goal and starting context. Keep the route, menu names, direct links and hints for a request for help. Record any help provided. |

For discovery: « Un client te demande le justificatif de sa dernière réservation. Retrouve-le comme tu le ferais au comptoir. » Do not reveal where it lives, even when the team offers a shortcut. A developer's trial describes that person's experience.

## Interpret the response without promoting it

| What arrived | What it establishes |
| --- | --- |
| “Oui pour ces deux vues, hors notifications” | Scope approved; both results still awaiting observation. Give the first agreed task and wait. |
| “OK” after a clear task | May confirm that current journey only. |
| “Ça marche, mais…” | Preserve the success and the separate difficulty, preference or discrepancy. |
| “Suivant”, silence, image alone, automated pass | No human confirmation and no global acceptance. Preserve uncertainty; respect skip/stop or continue an independent approved journey. |

Attribute observations to the person, version, role and conditions actually known. A screenshot can support a visible fact; it does not establish an unshown permission, action, version or acceptance. If no image is accessible, say so. Never turn scope agreement into a fictional observation.

Compare an apparent discrepancy with the approved expectation and known preconditions. Distinguish defect, usability difficulty, preference, new request, product question and environment problem. Ask only when ambiguity changes the result or next step. Preserve partial, blocked, skipped and deferred journeys. A confirmed filter does not validate scroll position or the entire version.

## Summarize and obtain the decision

Give a short account of version/environment, approved scope and exclusions, attributed human observations, help, discrepancies, limits and agreed follow-ups. Keep unknowns explicit. The responsible person's global decision remains pending until they explicitly accept, reject or accept with named reservations for the whole scope.

An essential journey may remain blocked while the person explicitly accepts with a reservation. Record both the accepted risk and the blocked journey; do not mark it passed or forbid that decision. A successful current journey alone supplies no global verdict.

Acceptance authorizes no correction, ticket publication, Git action, merge, deployment or other external operation. Those need their own instruction and process. Return to the owning delivery workflow for its integration choices.

## Resume with provenance

A small closed trial can stay in chat. A pause requiring reliable resumption, transfer, correction to revalidate or reservation to follow needs a proportionate durable note. Use `document-work` at an appropriate authorized destination, outside the Git tree controlled by `finishing` during branch completion. Link it. If none is available, provide one copyable note and state that it must be carried to the next chat.

The note retains version/environment, approved scope/exclusions, who observed what, unknown/blocked points, help, decision/reservations and next journey. After compaction or chat transfer, reread available provenance and check the revision. Missing observations stay unknown.

After A → B, preserve A's observations and decision on A. Establish the change's impact and propose only affected or uncertain dependent journeys on B, with a time estimate and exclusions. **Wait for fresh scope agreement before B's first manipulation.** An unchanged journey's historical evidence stays attributed to A; B is not accepted by inheritance. Recheck claimed access availability during preparation.

## Coexist with the delivery workflow

This personal skill works without a plan or execution report and does not orchestrate implementation. Reuse Superpowers handoff identities: Implementation HEAD and the later report-only commit are distinct. A correction returns to the producer for an updated handoff; finishing owns its suite and Git menu.

For an existing GSD phase, consult accessible `SUMMARY.md`, `VERIFICATION.md` and `UAT.md` only as evidence. `source: automated` remains technical evidence; an unattributed pass remains unknown; a named human's G4 observation stays on G4. Neither an empty response nor “next” proves success here. GSD alone owns its files, statuses and transitions: do not write or invoke its workflow to conduct this trial.

Use `visual-explainer` only when a representation helps the decision, preserving evidence and uncertainty. Supports never replace the person's observations.

## Common traps

| Temptation | Required response |
| --- | --- |
| “Everything is ready; the deadline is near.” | Propose the useful scope and wait. |
| “They agreed, so it passed.” | Record scope agreement; await an observation. |
| “Green tests need a human rerun.” | Select by residual human uncertainty; zero can be right. |
| “They said next; close it.” | Preserve the unconfirmed result and pending global decision. |

Before each reply, check: am I about to give steps before agreement, attribute an unreported result, inherit acceptance across versions or act externally from a verdict? Stop and restore the appropriate boundary.
