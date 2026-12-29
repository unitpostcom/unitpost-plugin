# Automations

Read this before you create, change, publish or debug an automation (a journey that starts from an event, a
segment, a topic or a manual enrollment), and before you call `events_emit`. The same guide is the MCP resource
`unitpost://automations/guide`.

Contents: [Build order](#build-in-this-order) · [Graph rules](#graph-rules) · [Conditions](#conditions) ·
[Guards](#guards-that-already-apply) · [Custom events](#custom-events) · [Examples](#examples) ·
[Errors](#errors-and-debugging) · [Rules for a coding agent](#for-the-users-own-coding-agent)

A condition here compares a contact field or event key. Read the field's type first
(`contact_fields_list`): a Yes/No field is `eq` with `true` or `false`, and `is_set` when any answer will do.

<!-- generated:automations (packages/contracts automations/ai-context.ts via npm run automations:ai-context; do not edit) -->
## Automations (event-driven journeys)

An automation is a trigger, then blocks (send, wait, branch, update a contact, call a webhook), then exits, plus a policy (re-entry, frequency cap, goal, exit conditions). It is built as a draft, validated, dry-run and published. The tools are `automations_*`, `automation_runs_*`, `event_definitions_list` and `events_emit`; REST under `/api/v1/automations` and `/api/v1/events`. Ids are `atm_` (automation) and `run_` (run).

### Build in this order

On MCP the core automations tools are in the default list; dry runs, the publish preview, your event list, stats, retries and archive are in the `automations` toolset: connect with `?toolsets=default,automations` (or `all`).

1. Look before you build: Read the block catalog, the blueprints and the custom events the backend already sends (with their payload keys). Find the real template, topic or segment ids. Never invent an id or an event name. Pick the sender yourself whenever the workspace has a verified domain, in this order: (1) the address the person named; (2) else the saved sender on a verified domain that the workspace already uses for this kind of email (the From of its recent campaigns for marketing, of its recent sends for transactional); (3) else `Workspace or brand name <hello@the-verified-domain>`. Never an address on a domain that isn't verified: when the person named one there, leave the sender out and say that domain still needs verifying, rather than swapping in another address; with no verified domain at all, leave it out and say what to set up. When you picked it, say so in your hand-off as its own line: "Heads up: this sends from {sender}. Change it if that's wrong." (`automations_catalog`, `automations_blueprints`, `event_definitions_list`, `email_templates_list`, `email_domains_list`, `email_campaigns_list`)
2. Save a draft: Start from a blueprint when one fits. Otherwise send the whole graph in one create call. Leave re-entry to the trigger's default unless the person asked for something else. On a custom-event trigger, runs per person at once is the person's call (readiness asks, `runs_per_person`): ask whether an event for someone already in the journey should start its own run or be ignored, and set `maxConcurrentRunsPerSubject` from their answer (1 for one run per person; up to 10 for a run per event, with each wait and the goal matched to `{{event.data.<key>}}`). For a once-ever journey (a welcome, onboarding or trial series) also set `reEntry: "never"`. Never set it on your own to make the item go away. A policy read back over the API or MCP lists the fields that came from defaults in `policy_defaults`: leave those out when you send the policy back, or they become choices. A draft never sends anything, and edits replace the graph and the policy whole. (`automations_create`, `automations_update`)
3. Validate until clean: Validate, fix every error by its node_id and path, and validate again until ok is true (ok is false only with errors). You can check a proposed graph before saving it. Then read readiness: blockers, what the person or their developer still has to provide, and what will surprise them. Relay every needs_input and heads_up item to the person, one line each and counted, before you publish: they are the facts they agree to. A needs_input item owned by the user is a question (`runs_per_person`: one run per person, or one per event?): ask it, set what they answer, and validate again before publishing. (`automations_validate`)
4. Dry run for one contact: Walk the draft for a real or made-up contact: which messages they would get, when, and which branch they would take. Nothing is sent. (`automations_simulate`)
5. Preview an enrollment (manual trigger only): For a manual-enrollment automation, check whether a contact can be enrolled now and which rule would stop it, before enrolling anyone. (`automation_runs_enroll_preview`)
6. Publish only when asked: Go live only when the person asks and readiness.ready is true: only a blocker refuses a publish, needs_input and heads_up items don't. Read the publish preview first when people are mid-journey (it doesn't repeat readiness: validate first). For a segment or topic trigger, `?backfill=true` on the preview says how many people already in it a backfill would start; ask, then pass that count as `backfill_count`. Publishing needs the automations:publish capability. (`automations_publish_preview`, `automations_publish`)
7. Watch the first runs: Read the runs to see who entered and why someone didn't. A run's step timeline names the block it stopped at and the reason. (`automation_runs_list`, `automation_runs_get`)

Ask the person before anything that can send: publishing, resuming, enrolling, retrying runs, skipping a wait, and emitting a test event. Drafts, validation and dry runs never send. The tools that can send: `automations_publish`, `automations_resume`, `automation_runs_enroll`, `automation_runs_retry`, `automation_runs_retry_failed`, `automation_runs_skip_wait`, `events_emit`, `events_emit_batch`.

### Graph rules

- Exactly one trigger. Block ids are short strings you choose. Omit `layout`.
- Wire every handle of a multi-path block: Wait for event has `event` and `timeout`, If / else has `yes` and `no`, Multi-branch has `b1`..`bN` and `else`. End unused paths in an Exit block. No loops.
- Durations are ISO 8601 (`PT4H`, `P2D`). A clock time ("10:00 their time", "next Monday at 9") is a Wait until block.
- To time a step from a date ("3 days before the trial ends"), use Wait until with `relativeTo` (a date contact field or a key of the trigger event, an `offset` and a `direction`). Its exact shape, daylight saving, re-timing when the date changes, and `onMissingDate` / `onPassed` are under "Graph rules" in `unitpost://automations/guide`: read them before you build one.
- An email's type is its template's (marketing or transactional); don't set `transactional` on the block. To change it, change the template's type with `email_templates_update { category }`, never the block: it changes every send of that template, so check `email_templates_usage` (in the `templates` toolset) and ask first. A `topicId` needs a marketing template; a fixed `to` needs a transactional one.
- Data paths start with `contact.`, `handle.`, `event.`, `steps.<id>.output.` or `run.`. For the exact paths one block may read, call `automations_catalog` with `automation_id` and `node_id`.
- `automations_update`: `definition` and `policy` each replace the stored value whole: read the automation first and send it back changed. A policy field left out goes back to its default, so a goal or re-entry you don't resend is dropped; leave `policy` out to keep it. Keep a block's `id` when you change its settings: on a live automation a new id is a removed block for the people waiting on it.

### Conditions

The operators, dates (a missing one matches no date operator), segment and topic membership, the read-only email engagement fields and exit rules are under "Conditions" in `unitpost://automations/guide`: read them before you write one; validate and publish refuse a segment or topic that doesn't exist.

### Guards that already apply

- **They apply on their own; you never build them:** no loops from its own sends; auto-replies don't start runs; hourly run limit; runs per person at once; no run when every message would skip; bulk edits that start automations; re-entry follows the trigger; marketing frequency cap; longest wait; runs end on their own; step budget; live-run ceilings; hourly start limit; steps run at a set pace; a broken step pauses the automation; changes that would break it are refused; a step that reaches nobody emails you; call webhook requests are signed; people already in a segment or topic; consent on every send; timing is a block, not a setting; only new triggers enter, unless you backfill. Each one's exact rule and limit is under "Safety rules" in the MCP resource `unitpost://automations/guide`: read it before you tell the user what an automation will or won't do.
- **Many runs at once.** When one trigger starts many runs at once, count runs times action blocks against that pace and tell the person how long the last run waits for its first step.
- **Texts.** A marketing text needs the contact's recorded SMS consent and waits for the recipient's local quiet hours; transactional texts are not held. The default cap is 1 marketing text per contact per 24 hours (`maxSmsPerSubjectPerDay`).

### Custom events

Keep secrets (tokens, one-time codes, passwords, sign-in links) out of event data and pass `idempotency_key`. How to name one (platform prefixes are refused), how it finds or makes a contact, its size and rate limits, and how it becomes a trigger are under "Custom events" in `unitpost://automations/guide`: read them before you emit one (`events_emit`) or tell the user's backend how to.

### Examples

Complete `automations_create` bodies that validate are under "Worked examples" in `unitpost://automations/guide`, and `automations_blueprints` returns ready drafts. Replace the ids and the sender with real ones.

### Errors and debugging

- Validate answers `errors[]` with `code`, `node_id` and `path`; publish refuses with `422 validation_error` and the same codes in `details[]`, or `409 conflict` when people are on removed blocks (read `automations_publish_preview`, ask, pass `removed_blocks`).
- Why didn't someone get an email: `automation_runs_list` with `contact_id`, then `automation_runs_get`. The step timeline names the block and the reason; a send step's `message_id` is the `email_…` (or `sms_…`) id `email_get` reads for delivery.
- Why did a run fail: `automation_runs_list` with `status: failed`, then `automation_runs_get`: `failed_node_id` names the block and that step's `error` says why. Once the cause is fixed, `automation_runs_retry` continues one run from that block and `automation_runs_retry_failed` every run that failed since a time. 3 failed runs in a row at one block pause the automation (`error_threshold`, the last run held; skipped runs don't reset the count): resume it once the cause is fixed, or publish the fix, which also continues the held run.
- A delete, archive, rename or template edit that a live automation depends on answers `409 resource_in_use`, each automation in `error.details` (`atm_…: name (where)`): change the automation and publish it first, or leave the resource as it is.
- Paused automations: `dependency_unhealthy`, `billing`, `blocked`, `throttled`, `needs_commerce` resume on their own once the cause clears; `user`, `dependency_broken`, `error_threshold`, `budget_exhausted`, `workspace_closed`, `sending_paused` need a resume (fix the cause first; for `dependency_broken` a publish of the changed automation works too); `workspace_suspended`, `staff` need Unitpost support.
- Pause, unpublish, archive and delete each switch an automation off differently (what happens to runs in progress, and whether it can come back): read "Switching it off" in `unitpost://automations/guide` before you call one. When the person says "turn it off" or "stop it", ask which of these they mean, and say how many people are mid-journey.
- To retire an automation, archive it (`automations_archive`): it switches off at once, its runs in progress are canceled, it becomes read-only, and it is deleted for good 30 days later unless unarchived (`automations_unarchive`, back switched off: paused if it was published, else a draft). `automations_delete` is permanent and can't be undone: use it only when the person asks to delete for good.
- Retry a failed run (`automation_runs_retry`) only after fixing its cause; it continues from the failed block and never re-sends what went out. A `409` with `send_unconfirmed` means nobody can tell whether that email went out: the run stays failed.

Full references as MCP resources: `unitpost://automations/guide`, `unitpost://automations/blocks`, `unitpost://automations/paths`, `unitpost://automations/errors`. Guides: `https://www.unitpost.com/guides/automations`; API reference: `https://www.unitpost.com/docs/automations`.

### For the user's own coding agent

When the user wants their repo's agent to follow these rules, offer the block for their AGENTS.md or CLAUDE.md under "Give your coding agent the rules" on `https://www.unitpost.com/docs/automations`.
<!-- /generated:automations -->
