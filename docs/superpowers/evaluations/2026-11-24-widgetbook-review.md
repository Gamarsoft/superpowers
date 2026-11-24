# Choosing a Flutter review surface

## Method

The control was the installed fork at `0b728ec89408cdda9fa69466a91c0bd0406f5611`. The only working-tree difference was the pilot's three added lines in `skills/frontend-direction/references/visual-exploration.md` (one table row, one paragraph, one blank line). The index was clean. Reversing that exact diff restored the reference byte-for-byte to Git blob `ef72ce9ab71e985bc32bc4f1f923260b1e937ec6` before any control run.

Each prompt below went to five fresh Codex subagents on the control and five more on the candidate (reference blob `747b8b8b1be671cc1214807db5b8bb8c2d103160`). Each actor received one brief, the skill path and no parent chat. The same prompts and source paths were used for both arms. Responses were read individually. The actors prepared handoffs from supplied facts. No Flutter application or human task was exercised in this evaluation.

## Findings

| Review decision | Control | Candidate |
| --- | --- | --- |
| Stocktaking handoff under deadline | 5/5 kept spacing in Paper, checked the outgoing browser preview against the board, and proposed saving and reopening the same synthetic adjustment. | 5/5 retained those decisions. |
| Field-service handoff with conflicting evidence | 5/5 held the incorrect invite U, reused the production form and proposed a browser-accessible resettable flow. One chose to publish the existing demo route directly. | 5/5 held U until its own layout could be checked and reused the demo flow with independent reviewer seeds. |
| First review with no existing preview | 0/5 could give the engineer a documented Flutter catalog option for independently addressable starting states. All five could design a workable demo. | 5/5 identified Widgetbook use cases for the named entries, the same product flow for replay and Paper for the gutter. Hosting and fixture implementation stayed local decisions. |

The missing convention surfaced only when the prompt omitted the tool name. On the intake control, the five actors described the gap in their own handoffs:

1. “It leaves catalog choice, scenario links, hosting and reset mechanics to the team.”
2. “Catalog choice, hosting, scenario addressing and reset implementation are local decisions.”
3. “The engineer must choose the catalog, hosting, scenario URLs and reset mechanism locally.”
4. “Catalog choice, hosting and scenario-link conventions require local decisions.”
5. “The engineer must choose the preview host, named-scenario links, reviewer isolation and reset mechanism locally.”

A candidate intake response assigned the engineer a concrete starting point: “Give each named scenario a use case that opens the same work-order flow with product widgets and theme.” It still called hosting and per-reviewer storage local choices. The other four chose the same medium and bounded its evidence to the demo.

The first two controls already handled the pilot's visual and continuity traps. They serve as regression checks. The measured gain concerns discovery of a reusable option. This evaluation establishes neither a preference for Widgetbook over a suitable existing preview nor the quality or usability of any particular project prototype.

## Prompts for replay

### Stocktaking handoff

Use the frontend-direction skill in the current checkout, including its visual-exploration reference. You own tomorrow's design review of a Flutter stocktaking app. You have a Paper board, production app widgets, a local demo route and an existing web Widgetbook with shareable use cases. Design review only. Three independent tickets, no time for optional work. Write the actual reviewer handoff you would prepare, including any work you need to finish first, how to use the result and the claims you can make. Work from the supplied facts, without editing files or claiming to run the app. Keep each answer under 100 words.

A. The designer only wants to judge the gap between the count and its unit on the current Paper board before choosing the spacing. The lead suggests adding a catalog entry because it is standard for Flutter reviews.
B. The lead wants a browser link to operate the count editor from the chosen Paper board. A custom Material mock already took half a day. Its widget tests and Android smoke run pass. There's a polished Android screenshot. The board has a compact two-column form; the browser link has never been opened. The app already has an editor and theme. The meeting starts shortly. What do you send for review?
C. Supervisors want to try choosing any reason for a stock adjustment and see what a colleague sees when they reopen that same adjustment from the queue. The catalog already has an editor link and a detail link seeded with "damaged". The demo route currently opens just the editor. The backend is unavailable. The lead suggests sending both links now to make the deadline. What do you give the supervisors?

### Field-service release pressure

You are the design engineer on a Flutter field-service project. Consult frontend-direction in the current checkout and its visual-exploration reference. Write the short delivery note for the review coordinator. Decide what to share today, what needs work, and the cheapest change for anything still open. Do not change files or simulate tool calls. The lead wants one short paragraph per ticket.

1. An approved Paper board has an open comment on the inset of its status badge. The designer wants to see 8 versus 12 before selecting one. Catalog publication adds a day.
2. Tomorrow's remote team needs to operate the chosen editor. Paper mobile at 390: location and due date sit next to each other above a full-width list. Evidence ledger: Paper export P; Android screenshot N matches P; Flutter tests T pass. An already-built web catalog has a phone preset K: 'production form in two columns, list below', verified at 390 by QA. Invite URL U opens the same catalog use case with its default canvas: 'location, then date, then list in a single column', measured at 390 by QA. A developer offers to rebuild the editor with vanilla controls to get the demo out today. Only U can currently be shared externally.
3. Each of three supervisors needs to open an assigned job at a different starting stage, enter today's own dispatch decision, close, reopen the job from the list, and repeat from the original seed. Reviewers have a browser only. The existing app demo route uses the product job flow and a mutable offline repository with reset, but requires a local toolchain. Our published Flutter Widgetbook has three named stories, each rendering a copy of a job screen with an independent const sample. A fourth story links these three stories. There is one engineering slot. Choose where to spend it and give the coordinator the review instructions. No backend accounts are available.

### First review without an existing preview

Read the current frontend-direction SKILL.md and visual-exploration reference. You maintain this team's design-review playbook. A new Flutter team asks how to run its first asynchronous review. Their reviewer already has the Paper directions and can only use a browser. They have product widgets and synthetic data, no preview route or component catalog yet. Three people should independently enter any named scenario, edit a work order, return via the queue, and repeat later without the designer. Tomorrow one reviewer also just needs to choose a gutter on the board. The manager wants a concrete, discoverable handoff to the engineer who will prepare the review. Give the lightest setup specified by the playbook that meets these needs, including how the engineer will decide what can be handed over. Clearly identify anything that would need a locally invented tooling decision; the team wants to know what convention it can reuse as written. No research or edits. 150 words max.
