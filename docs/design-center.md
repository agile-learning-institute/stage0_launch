# Stage0 Launch design center proposal

Start with a question a team wants to answer. A workshop produces a decision, an artifact or a next experiment. Keep the original outcome visible through implementation and revisit it with the people who will use the result.

## One local service, multiple clients

Package Launch as a local container with a mounted launchpad. Serve the built SPA, HTTP API and MCP from the same service. A voice client can start a workshop and a facilitator can resume it visually without copying chat history.

| Proposed location | Responsibility |
| --- | --- |
| `api/` | HTTP routes and MCP tools translate requests into the same domain operations. Check access, validate schemas and enforce lifecycle rules once. |
| `spa/` | Browse workshops by date and title, inspect interview records and schedule cards, edit specifications using schema-driven forms, start or join an exercise and show its current view. |
| `skills/` | Package versioned Markdown instructions and their tool requirements. Expose a catalog and readable instructions through MCP. A client chooses its model and voice interface. |

For each [record type](../src/schemas/), offer create, list, read, update and delete. For example, HTTP PUT and an MCP update tool both accept a project, record ID, expected revision and replacement document. Return the same validated revision or field errors. Reject stale writes and let the user compare changes. Keep mutations such as start workshop, join, publish approved observations, archive and launch services separate from editing a document. Starting the same schedule twice should return the existing workshop. Preview external effects and require approval before execution.

Before bootstrap, keep drafts in the selected launchpad. Once the umbrella exists, store reviewed product, architecture and catalog files under its Specifications directory. Propose a Workshops directory for templates, schedules, approved workshop records and references. Scope paths to the selected project. Write atomically and show the diff for review. Keep private transcripts outside shared Git history in access-controlled storage with agreed retention. Only include authorized references or redacted exports. Saving locally does not authorize a commit, push or issue.

## Start or resume

After [setup](../skills/setup/SKILL.md), inspect the mount. If several umbrellas exist, ask which to open. If files are incomplete, show what is missing before offering recovery.

- **Empty launchpad.** Ask “Who will use this product?” Wait. Ask what they need to accomplish. Check fit, then collect product name, slug, CLI, organization and hosting choices one at a time. Summarize in plain language and invite corrections. Validate Product and the minimum Architecture and Catalog needed for bootstrap. Preview repositories and permissions. On approval create the umbrella and launch the schema tooling. Verify both before scheduling design work.
- **Existing project.** Load specifications, outstanding actions, latest workshop and delivery links. Offer to resume the last exercise or schedule the next one. Never rerun bootstrap just because a session ended.

Identify stakeholders and roles. For each role, use empathy mapping, big ideas and prioritization to select a journey. Refine its requirements, data dictionaries, domain ownership and dependencies. Review the resulting specification diff before launching selected services. Run a [walkthrough](pilot.md), trace approved changes through delivery and repeat against the original outcome. Record a baseline, owner, next review and evidence of improvement. If the change fails to help, reopen the question.

## From template to workshop

The branch defines nine JSON Schemas. Product, Architecture and Catalog describe the system. Engineer describes a team member. Schedule stores name, start, participants and optional description. Template requires a name and an ordered exercises array. The following values are shared by Template exercises and Workshop exercise skills.

`stakeholders`, `empathy_map`, `big_ideas`, `prioritization`, `journey`, `interview`, `practice`, `retrospective`

Proposed start behavior copies each template entry in order to a distinct exercise, including repetitions. Resolve its skill by matching Skill.name and pin the version for resumption. Report missing or ambiguous matches before starting. A Skill requires only name. Its description and observe, reflect and make instructions are optional. Workshop requires name, started, stage and transcripts. Exercises and their skill fields are optional. No schema enforces skill lookup or links Schedule to Template.

| Exercise view | Facilitator and participant activity |
| --- | --- |
| Observe | Display the task and private notes. Run individual breakouts using the interview method when useful. Share only approved observations. |
| Reflect | Bring the group back to cluster observations, compare interpretations and preserve disagreement. |
| Make | Show the emerging artifact, decisions, assigned actions and unanswered questions. Confirm what carries forward. |

Interview can occupy its own template slot or support Observe within another skill. A journey exercise stays a journey during a breakout. Workshop.stage allows only active and archived. The three views need a separate progress record. Transcript records turns by speaker, time and text. Workshop holds transcript references at workshop level, with observations and actions on individual exercises. Exercise IDs, private access, evidence links, skill versions, coverage, phase checkpoints and delivery history are proposed companion data. Keep these out of closed schema objects until contracts evolve.

A first implementation should prove that starting via MCP and reopening via HTTP preserves order and revision, that private turns stay hidden from group clients, and that a restart resumes the same exercise without duplicating actions.
