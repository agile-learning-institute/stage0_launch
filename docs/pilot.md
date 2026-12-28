# Mentor Hub pilot · finding a learning resource

This is a rehearsal with synthetic evidence. It makes no claim about observed product behavior.

## Read the design before planning the session

Group the umbrella's architecture, journey descriptions, API contracts and UI components by owning microservice. Select Discovery. Record the revisions and compare the [Discovery component inventory](https://github.com/mentor-forge/mentorhub_discovery_spa/blob/main/README.md) with the running build. Resolve discrepancies or mark them unknown before preparing tasks.

| Boundary | Current responsibility to verify |
| --- | --- |
| Discovery SPA | Resources card grid, Search by Name, following a card link |
| Discovery API | Authorized list filtering and the link returned for each card |
| Shared SPA utilities | Role-aware navigation and cross-application URLs |
| Destination journey | The detail screen after handoff. Record its actual owner from the link. |

Use the [Developer Edition guide](https://github.com/mentor-forge/mentorhub/blob/main/CONTRIBUTING.md) to open the signed-in portal. Verify Resources access for both test accounts and seed enough cards to allow comparison. Record the build and data set. The question is how each person finds and evaluates a resource. Leave the change list empty.

## Run one journey twice

Select a **mentee** looking for material to learn a topic and a **mentor** looking for material to recommend. Both use Resources but may judge suitability differently. Confirm each goal with the participant. Use separate private sessions and reset the starting state between them.

| Step | Mentee task | Mentor task |
| --- | --- | --- |
| 1. Start at the portal | Find where to look for learning material | Find where to look for material for a learner |
| 2. Browse Resources | Choose a candidate for your topic | Choose a candidate for the learner's level |
| 3. Follow a card | Decide whether it fits your needs | Decide whether you would recommend it |
| 4. Return to the list | Consider another option | Compare with another recommendation |

Reveal one task at a time. Before each action ask what the participant expects. Watch without directing clicks. Immediately capture persona, step, screen and owner, action, expected result, visible result, participant response and evidence reference. Ask what the result means before advancing. If blocked, record the point of failure and leave later steps unobserved. Keep each persona's account distinct.

Use the [template](examples/Template.json) to start a [journey workshop](examples/Workshop.json). The [journey skill](examples/Skill.json) uses a private interview during Observe. An interview could also be scheduled as a separate exercise. The [transcript](examples/Transcript.json) illustrates a permitted private record. Its start time serves as the example reference by convention.

## Listening sheet

The facilitator keeps this separate from the spoken guide. Start all rows open.

| ID | Information needed | Listen or watch for | Sufficient evidence |
| --- | --- | --- | --- |
| N1 | Participant's intended outcome | Comparisons, reasons for choosing a card | Participant describes the task |
| N2 | Expected return state | Where they expect to resume | Their own prediction before returning |
| N3 | Observed return state | Visible card, scroll position, recovery steps | Direct observation with build and step, or explicitly labeled report |
| N4 | Impact | Extra work, exceptions, acceptable alternatives | Concrete consequence, including no impact |

Proposed private row schema per need

- `need_id` and `coverage` with values open, partial, covered, disputed or skipped
- `evidence[]` with source kind (turn, direct observation or approved note), reference, speaker or observer, timestamp and exact excerpt or factual description
- `inference`, `counterevidence`, `follow_up`, `confirmation` (unconfirmed, corrected or confirmed) and `share_scope` (private by default)

Coverage measures whether the need was answered. Confirmation and permission to share are independent. Map approved facts to Workshop exercise observations using observation, participant and summary. Keep the private evidence index separate.

## Participant guide

Ask one question, then wait. Use the probes only if needed.

1. N1 — “What are you trying to do on this page?” Probe with “How do you choose what to open?”
2. N2 — Before each action ask “What do you expect to happen next?”
3. N3 — Let them act. Ask “What happened?” Follow with “Can you show me where you are now?”
4. N4 — “How does that affect what you do next?” Save desired changes for group review.

## Worked reflection

In the mentee excerpt, turn 1 covers N1 and turn 2 covers N2. Turn 3 reports a return to the top. N3 is partial until an observer records the build and reproduces the step. N4 covers the extra scrolling. Its significance remains open. The idea that the SPA lost its state is an unconfirmed inference. A changed result order could also explain the experience.

In self-directed reflection, retain both explanations. In participant-confirmed reflection, ask whether the summary captures the experience and record corrections. Share only the approved account. In group Reflect compare expected and observed states by step and persona. For example, a mentor may have returned without difficulty. Ask “What, if anything, should change?” Preserve dissent and allow a no-change decision. In Make agree on the desired return behavior, assign reproduction and decide which drafts to keep.

## Illustrative review outcome and issue drafts for Mike

Only after review, suppose the group asks to resume comparison without searching again. Measure unaided continuation before and after delivery. These alternatives depend on reproduction and belong outside the participant guide.

- **Preserve the return position** in `mentorhub_discovery_spa`. If reproduced with unchanged data, open a card below the fold and return via browser Back. The original card must be visible without manual scrolling and the existing result order must be retained. Cover the round trip in a browser test.
- **Stabilize result ordering** in `mentorhub_discovery_api` only if repeated equivalent requests on unchanged data show order drift. Require identical ordered IDs across requests including tied sort values and no duplicates across adjacent pages. Add a service test. Drop this draft if ordering is stable.

Attach redacted evidence, build, reproduction steps and dependencies. Mike reviews the drafts before anyone files them. After approval, use each repository's issue naming convention, create an issue-linked feature branch, test and open a linked PR for review. Record the issue, branch, PR and build against the workshop action. Repeat the same journey with Mike for acceptance. Record pass or remaining gaps before merge approval. Verify the deployed result and compare the outcome with baseline at the next workshop.
