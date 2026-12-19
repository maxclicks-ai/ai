---
name: maxclicks-workflows
description: Draft a maxclicks workflow one step at a time and publish it, start it via its incoming-webhook step, then list, inspect, pause, or unpause workflows and their runs. Use when a task needs to build or change an automation, kick off a maxclicks workflow with a payload from an external system, or check whether a run actually did anything.
---

# Draft, publish, trigger and observe maxclicks workflows

**Coverage:** read the `maxclicks` entry skill for current REST coverage and client limits.

Builds on the `maxclicks` skill (read that first for auth, tool choice, and the schema-based data model). This skill covers drafting a workflow one step at a time and publishing it, starting a run through its **incoming-webhook** trigger step, and the read/lifecycle operations around it.

## What you can and cannot do here

- You can draft a workflow step by step and publish it over the API.
- **You CAN start a run** of a published workflow by posting a payload to its incoming-webhook step reference.
- **You CAN list and observe workflows and their runs, and pause or unpause a workflow** (see "Observability and lifecycle" below).
- **You CAN measure a send step's lift against a holdout**: its refinement sets the plan and `workflows lift` reads each measured step.
- **You CANNOT build a whole workflow from one description** (maxinja does that in the app), or edit a published version in place: you change the draft, and a publish replaces the live version.

## Drafting a workflow

```bash
maxclicks workflows create --name 'Welcome series'                                         # an empty draft
maxclicks workflows add-step wf_01hx... --type 'incoming webhook'                          # the trigger
maxclicks workflows refine-step wf_01hx... wfs_TRIGGER --requirements 'Receive a new signup with the email and first name.'
maxclicks workflows get-draft wf_01hx...                                                   # steps, slot keys, issues
maxclicks workflows add-step wf_01hx... --type 'send email' --from-step wfs_TRIGGER --slot next
maxclicks workflows update-step-email wf_01hx... wfs_SEND --data '{"transactional":false}' \
  --body-file welcome.mjml --subject 'Welcome, {{ contact.firstName }}'
maxclicks workflows preview-step-email wf_01hx... wfs_SEND --contact con_01hx...
maxclicks workflows publish wf_01hx...
```

- **One step at a time.** `add-step` takes a type (`incoming webhook`, `record upserted`, `event fired`, `find records`, `ai`, `if else`, `delay`, `upsert records`, `send email`, `http request` and the rest) and, with `--from-step` and `--slot`, links it from a slot of an existing step. `link` and `unlink` connect and disconnect slots; `delete-step` removes a step with its links. Read slot keys and issues with `get-draft`; generated expressions are never returned, only each step's requirements and description.
- **Refine with requirements.** `refine-step` has a model write the step's configuration from plain language, as maxinja does in the app. It takes up to a minute and costs credits. It asks no person: its `report` says what is missing, and `refusals` lists what it was not allowed to do, writing none of it. It never adds a CC or BCC address (`secondary_recipients_not_allowed`) and never turns an email written in the rich editor into raw content (`rich_content_conversion_required`; convert it first with `update-step-email --convert-rich-to-raw`). Past its time limit it answers `409 agent_run_time_limit`, keeping the work saved so far.
- **A send-email step's email** is written from raw MJML or HTML with `update-step-email`; its first write needs `transactional` and `content`, later content changes need `--if-content-revision`. `transactional` is only for messages the recipient needs whatever their consent (a receipt, a password reset): a transactional email reaches contacts who unsubscribed or complained and suppressed addresses, erasure stops included. `preview-step-email` renders it for 1 to 3 samples, writing nothing.
- Publishing activates the new version and resumes a paused workflow. Validate the draft, check unresolved issues and publish only when requested.
- **Draft edits never touch the live version.** A step of a published version answers `409 workflow_draft_required`; the published version keeps running until the next publish. `delete` removes a workflow that was never published (`409 workflow_published` otherwise: pause it, and a member deletes it in the app).
- **A send step can hold out a share of its contacts.** `refine-step ... --requirements 'Hold out 20% and measure purchase over 7 days.'` sets the step's `holdout` (1% to 50%) and `conversion` (a native event schema and a window of 1 to 30 days), which `get-draft` shows on the step. A collected event is refused, and a transactional template or a recipient that is not a contact is a publish error. Each contact lands in one group at its first entry and keeps it when it enters again; a held-out contact continues the journey without the email. Once published, `maxclicks workflows lift <id> [--version-id <v>]` reads each measured step's lift, live (no freeze): each contact's window starts when it reached the step, and only closed windows count. Report each step's `lift.summary`, which never claims a lift whose interval includes zero.
- **A run an agent started** (a key, a connected app or an integration triggered it or wrote the record that started it) subscribes a contact only when its upsert step maps a `consent` object from the trigger, and its send-email steps are claim-checked like a template send: a step whose email states something about the recipient that only the trigger payload supports fails without sending, naming the claim.

## The procedure

1. **Confirm the space** with `maxclicks whoami` (keys are space-scoped).
2. **Get the reference id.** The `<reference>` is the incoming-webhook step's reference id, shown on that step in the workflow editor in the app. It does not come from any list/get endpoint here, so ask the user for it if you do not have it.
3. **Shape the payload** to the step's configured JSON schema. The body is validated against that schema server-side; a mismatch is rejected. Payload fields are whatever the step defines; there is no fixed record shape here. If the workflow's later steps look records up, keep those records flat (see the `maxclicks` skill) and discover schemas/attributes with `schemas list` / `attributes list` before referencing keys.
4. **Trigger it.** Success returns `{ "data": {} }`. The call only **starts** a run; it does not return the run, its id, or any result.
5. **Confirm it landed** with `workflows runs <workflow id>`, since the trigger response tells you nothing about the run.

Triggering needs a **write**-capable key, not just read: the run it starts can send email, spend credits, call AI, mutate contacts and objects, and issue outbound HTTP requests.

## CLI

```bash
maxclicks whoami                                  # confirm the space
# reference id comes from the workflow's incoming-webhook step in the app:
maxclicks workflows trigger onboarding-signup --data '{"email":"ada@example.com","plan":"premium"}'
# empty payload is allowed if the step's schema needs no input:
maxclicks workflows trigger nightly-recompute
```

The CLI prints `{ "triggered": true, "reference": "onboarding-signup" }` on success (a local confirmation, not a run object). A validation or auth failure prints the `{ "error": {...} }` envelope to stderr.

## SDK (TypeScript)

```ts
import { Maxclicks, MaxclicksError } from 'maxclicks'

const mc = new Maxclicks(process.env.MAXCLICKS_API_KEY!)

try {
  // Returns nothing meaningful: the run is started, not returned.
  await mc.workflows.trigger('onboarding-signup', {
    email: 'ada@example.com',
    plan: 'premium',
  })
} catch (e) {
  if (e instanceof MaxclicksError) {
    // e.status / e.message: e.g. payload failed the step's JSON schema
  }
}
```

## Python preview (unpublished, built from source)

```python
from maxclicks import Maxclicks, MaxclicksError

mc = Maxclicks()  # reads MAXCLICKS_API_KEY

try:
    mc.workflows.trigger("onboarding-signup", {"email": "ada@example.com", "plan": "premium"})
except MaxclicksError as e:
    # e.status / e.message
    ...
```

## Retry-safety

The trigger endpoint accepts an `Idempotency-Key` header, which is the right way to make a retried external webhook delivery safe: reuse the upstream event's own id as the key and a redelivery replays instead of starting a second run. The Node SDK accepts `{ idempotencyKey }` as the third `trigger` argument and the CLI accepts `--idempotency-key`; the previews expose different options, so check the installed signature. `maxclicks api` cannot set headers, so from plain HTTP send the header yourself:

```bash
curl -X POST https://api.maxclicks.ai/v1/workflows/onboarding-signup \
  -H "Authorization: Bearer $MAXCLICKS_API_KEY" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: evt_from_the_upstream_system" \
  -d '{"email":"ada@example.com"}'
```

A replayed call comes back with an `Idempotent-Replay` header.

## Raw escape hatch

```bash
maxclicks api POST /workflows/onboarding-signup --data '{"email":"ada@example.com"}'
```

## Observability and lifecycle

List and get workflows and their runs, and pause or unpause a workflow:

```bash
maxclicks workflows list --all
maxclicks workflows get wf_01hx...
maxclicks workflows runs wf_01hx... --all
maxclicks workflows get-run wf_01hx... run_01hx...
maxclicks workflows get-run wf_01hx... run_01hx... --history-before 100   # the previous nextHistoryBeforeIndex
maxclicks workflows pause wf_01hx...
maxclicks workflows unpause wf_01hx...
```

The same operations exist on the Node SDK: `mc.workflows.list()`, `.get(id)`, `.listRuns(id)`, `.getRun(id, runId, { historyBefore })`, `.pause(id)`, `.unpause(id)`.

A `Workflow` carries `name`, `description`, `paused`, `published` and `isDirty`. A run carries status, version, failure reason, parent-run context, `stepCount` and a window of at most 100 `stepHistory` rows, each with an `index`. GET run initially returns the latest window. Pass non-null `nextHistoryBeforeIndex` as `history_before` to read older rows. A failed run can have null `failureReason` when the failed step is outside that window. The Node SDK takes it as `getRun(id, runId, { historyBefore })`, the CLI as `--history-before <index>` and the MCP tool as `historyBefore`.

A history row's `warning` is a fixed sentence when the step completed but left something undone: an upsert step of a run that a key, a connected app or an integration started says how many contacts it did not subscribe, because such a run subscribes a contact only with a consent object mapped from its trigger.

Resuming releases held deliveries and starts new runs. Never resume from a request to inspect or edit a workflow.

This is how you confirm a trigger actually did something: list runs for the workflow and inspect the run's status and step history, instead of relying on side effects or the app's run history. A history row's `emailId` names the email a send-email step created there (null for other steps); `maxclicks emails get <emailId>` then shows whether it was accepted, delivered, bounced, opened or clicked, never its content. Pausing stops the workflow from starting new runs (runs already in progress finish normally); it does not touch steps, and a paused workflow's trigger reference stops matching (see the gotcha below).

## Gotchas

- **The trigger only starts a run; it does not return it.** There is no run id, status, or output in the trigger response (`data` is an empty object). Use `maxclicks workflows runs <id>` to find and inspect the run afterward, rather than assuming the trigger call tells you anything beyond "accepted."
- **The `<reference>` is the incoming-webhook step's reference id.** `get-draft` shows it as the step's `reference` once the workflow is published; the workflow editor in the app shows it too.
- **A 404 on trigger is ambiguous.** `workflow_step_not_found` covers a missing reference, a duplicate one, a workflow that is not published, a step whose request JSON schema was never filled in, and a paused workflow. If a reference that used to work starts 404ing, check `workflows get` for `paused: true` and `published` before assuming the reference is wrong.
- Unpublished edits do not affect the version triggers use until you publish.
- **The payload is validated against the step's JSON schema.** A field the schema does not allow, or a missing required field, is rejected with a validation error. Match the schema the user configured; do not assume a contact/record shape.
- **Trigger failures use the standard JSON error envelope.** Inspect the response code/message; preserve operation metadata on an unknown idempotency outcome instead of forcing another run.
- **A successful trigger does not mean the workflow succeeded.** It means the run was accepted and started. Downstream steps run asynchronously and can still fail; check the run's `status` and `failureReason` rather than assuming success from the trigger's 2xx.
- **Triggering is a write operation.** A read-only caller gets a 403; the run can spend credits and send mail, so it is gated accordingly.
- **Configure steps from requirements, never from expressions.** Expressions never cross the API: a refinement writes them server-side, and `get-draft` returns each step's requirements and description instead.
