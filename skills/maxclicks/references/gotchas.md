# maxclicks gotchas

Non-obvious facts that will bite you if you assume otherwise. Read before any non-trivial task.

## The surface

- **The contract has 118 functional operations across 22 groups.** The Node SDK covers all 118, the CLI 115 and the MCP server 114 tools; each operation's `x-maxclicks` entry in the OpenAPI contract names its SDK method, CLI command and MCP tool. Never guess a route.
- A live write can send email, start a workflow or activate a webhook immediately. Act only on explicit launch instructions. Keep drafts and previews unsent. Retry the same operation with the same idempotency key and inputs.
- Use a preview to check rendered content, eligibility and cost before sending. A preview writes nothing and cannot prove delivery.
- **Content changes need the revision you read.** Pass the `contentRevision` of `templates get`, `broadcasts get-email` or `workflows get-step-email` as `ifContentRevision`; a stale one, also after a brand or kit edit, answers `409 template_changed` and writes nothing. Raw content over a rich-editor email needs `convertRichToRaw`, which cannot be undone: ask the user first.
- **Sample data is made up.** It is not erased with a contact, so a contact's address in it answers `400 sample_data_not_synthetic`. Invent names, addresses and values.
- **`transactional` is not a delivery setting.** Only for messages the recipient needs whatever their consent (a receipt, a password reset). A transactional email reaches contacts who unsubscribed or complained and suppressed addresses, erasure stops included; only bounces stop it. Whoever writes the content sets it. Set it only for receipts, password resets and messages like them.

- **A key holds scopes.** `read` always, `write` unless it was created without it, `admin` only when granted, each within its owner's current role. `403 insufficient_scope` means the key lacks the scope; `403 permission_required` means its owner does; `401 api_key_expired` means it expired. `whoami` shows the scopes and expiry.
- **A key has daily caps: 10 credits of AI spend and 1,000 envelope recipients a day by default.** `429 api_key_ai_spend_cap_reached` or `api_key_send_cap_reached` is not a rate limit: `Retry-After` points at 00:00 UTC, hours away. Do not sleep it or loop; tell the user the message (the cap, today's use, the reset and how to raise it). Only a workspace Admin raises a cap, in the app, with a passkey; the API only lowers one. A key created by a key shares its root key's caps. `whoami` shows the caps and today's use. The caps cover the key's AI, template sends, the broadcasts it arms (checked again when they start) and the runs its writes start.
- **A held workspace is not broken.** When complaint or bounce rates pass the pause thresholds, or the provider disabled sending, every broadcast pauses (`pausedFor: reputation`), marketing template sends answer `409 sending_paused` and marketing workflow steps wait; the held email reads `pending`, never failed. Marking an email transactional does not exempt a broadcast from a reputation hold or a domain ramp. Read `sending health` and tell the user the reason: only a workspace Admin releases a hold, in the app. Rates there are fractions, and complaint rates do not include Gmail.
- **A new domain warms up.** From its first verification it sends to 200 recipients in the first 24 hours, rising one stage a day. Past the limit a broadcast waits until `rampWaitUntil` and a marketing template send answers `429 domain_ramp_limit` with `Retry-After`: send again with the same key then, never in a tight loop.
- **Previews before the first domain is verified are free, up to an allowance.** With no credits, previews and the sample renders of API writes run on a dry-run allowance (50 rendered samples or 1 credit); `funding` on each preview and `dryRunAllowance` on `whoami` say what is left, and past it previews answer `402 dry_run_allowance_exhausted`. Sends always need credits.
- **A template generation is a job, not a call.** `templates generate` answers `202` at once; poll until `completed`, `failed`, `interrupted` or `cancelled`. Two run at a time per workspace. It asks no person and reads no record values, so put everything it needs in the requirements.
- **Reads are not decoration.** `schemas list`, `attributes list`, `templates get`, `domains list`, `senders list` and `topics list` exist precisely so you can discover ids, keys and readiness before writing or sending.

## Data model

- **Undefined attribute keys are dropped, not rejected.** If you set a custom key that is not a defined attribute on the schema, the write succeeds but that key is ignored (surfaced as a `warnings` entry). Always `attributes list <schema>` first and only set defined keys, adding a missing one with `attributes create`. Read the `warnings` array on every write.
- **A required attribute cannot be added to a schema that has records.** It answers `409 setup_change_unsupported`: add it as nullable. A schema's slug and type, and an attribute's key, never change.
- **Changing or deleting an attribute in use is refused.** Run `attributes usages <schema> <key>` first and show the user `blocking`: a conversion or a deletion of an attribute in use answers `409 entity_in_use` with one line per use in `issues`, and `complete: false` counts as in use (a deletion is then refused with `entity_in_use`, `setup_change_compatibility_unavailable` or `setup_change_record_preparation_pending`). Presentation changes (labels, option labels and colors, order) and widening (new options, wider bounds, nullable) always apply.
- **Records are flat, not nested.** Custom attributes go at the top level of the record object, alongside base fields. There is no `data`/`attributes`/`properties` wrapper.
- **`schema` is an id OR a slug.** Slugs are the ergonomic choice (`students`, `products`, `purchase-completed`).
- **Contact identity cascade:** `id` > `userId` > `email` > `phone`. Object identity: `id` > `externalId`. `upsert` merges by this cascade; conflicting identifier updates are skipped and reported in `warnings` rather than failing the whole call.
- **`url`, `email` and `phone` are not attribute types.** They are `format` values on `type: string`. And there is no `object` or `object array` type: nested structures are `type: json` with a `jsonSchema`. Expect this when reading a definition.
- **An `evaluated` attribute is computed, not stored.** Its generated expression is never returned. Create one from plain-language `requirements` (billed, counted toward the AI spend cap); never send an expression. Its calculation does not change over the API.

## Writes

- **Use `upsert` for identity-based synchronization.** Repeating an upsert finds the same record but can repeat side effects. A supported stable idempotency key replays one logical operation.
- **`update` and `upsert` treat explicit `null` as "clear this field".** Omit a key to leave it unchanged; send `null` to clear a nullable field.
- **`source` and `emailStatistics` are read-only**; the platform manages them. `subscriptions` is writable, but only with consent: a contact created without it is unsubscribed, and a write that adds `email` must carry `consent.source` or it fails with `400 consent_source_required` and writes nothing. `consent` is write-only and lands in the contact's audit trail.
- **Forty-one REST operations accept `Idempotency-Key`; see the exact table in `references/api-reference.md`.** The go-live writes and `records.batchUpsert` require it (`400 idempotency_key_required`). A cap refusal is never recorded, so the same key runs the call again after the reset. Replays return recorded status/body, including recorded errors and webhook secrets. Changed input returns `422 idempotency_key_reused`; active work returns `409 idempotency_conflict`; unknown outcomes require reconciliation. Completed entries expire after 24 hours, unresolved entries do not. Record deletion and contact erasure instead answer the same operation again for the same key, and API key creation answers the key it created without its secret. Node exposes the key on all forty-one and generates it where the API requires it and for `templates.generate`; CLI flags cover thirty-five. Do not infer full server support from a client option.
- **Migrate a list with batch upsert, not 50,000 single writes.** `records batch-upsert` (or `records.batchUpsert`) sends 500 records per call, each naming an identity, under keys derived from one base key; rerun with the same key and records to retry without writing anything twice. One bad record never fails the batch; read each `status`, and send the `not_attempted` ones again under a new key. A record that needs AI auto-fill fails with `ai_autofill_requires_single_write`.

## Deletion

Record DELETE returns `{ operationId, status, canCancel, message }`. Poll `GET /record-deletions/{operationId}` until `completed`; `pending` is unfinished and `blocked` needs reconciliation. The Node SDK and the CLI follow this contract. The language previews still describe the older deleted-record shape and send no deletion key, which the API refuses.

- **Erase a person by email, not record by record.** `POST /contacts/erasures` (Admin) deletes every contact with the addresses, in every contact schema, through one deletion operation, and first leaves an erasure stop on each address that stops marketing email (a transactional email is stopped only by bounces) and that only an Admin in the app removes. Removing that stop over the API answers `403 suppression_reason_not_removable`.
- **Only a manual suppression is removed over the API.** A `legal` one, an unsubscribe, a bounce or a complaint answers `403 suppression_reason_not_removable`: a member lifts a legal suppression in the app, on the contact's page. Removing needs `write` as well as `admin`. Batch the addresses (up to 100): each erasure pauses intake while it drains, and a second one meanwhile answers `409 deletion_in_progress`. More than 1,000 matches answer `413 erasure_too_large`.
- **An erasure does not reach everything.** Transactional emails sent to an address without a contact stay (counted in `remaining.bareAddressEmailCount`, hidden from email reads), and so do values inside event payloads.

## Events

- **Event acceptance returns a durable receipt (HTTP 202).** `{ accepted: 1, id, eventId, isDuplicate, readinessAtAcceptance }` records the original acceptance. Poll `GET /events/{schema}/{id}/status` with the maxclicks `id` for current `pending`, `ready`, `failed` or `outcome_unknown` readiness. Neither acceptance nor readiness proves downstream completion.
- **Use a stable `eventId` and unchanged occurrence input.** Events use this instead of an idempotency header. Reusing it with changed normalized payload or explicit occurredAt returns `409 event_id_conflict`; erased occurrences return `409 event_erased`.
- **Batch abort is HTTP 422 with a data result.** Validation/admission failure rolls back new acceptances, marks earlier new results `rolled_back`, and reports `failedIndex`; existing duplicates remain existing and later items are not attempted. Continue mode commits each item independently, so read every result even on HTTP 200.
- **`events list` contains ready events and uses cursors.** No offset or totalCount; follow `pagination.nextCursor`. It requires one schema, defaults to seven days, and clamps windows above 90 days. Workflow run history separately has a `history_before` cursor, and each history entry's `emailId` names the email a send-email step created.
- **Events are immutable.** PATCH/DELETE guards return `405 events_immutable`. Inspect accepted occurrences by their status route and use the list for ready history.

## Email

- **Template send results need interpretation.** `sent` means provider acceptance, not delivery. HTTP 200 `failed` includes refusals, cancellation and unknown provider outcomes; it does not prove non-delivery. Preserve emailId and the original operation key and reconcile before a replacement send. Pre-send validation/eligibility problems use HTTP errors; a template with no email channel can return null fields.
- **Not every client hands that body back.** The Node SDK returns it, and the CLI prints `emailId`, `status` and `error` with `templateId` and the `idempotencyKey` it used, exiting 1 on `failed`. The PHP and Ruby previews return void.
- **A contact the send creates is unsubscribed.** A marketing template to a new address answers `422 recipient_not_subscribed` unless the contact data carries `subscriptions` with `consent`; data that subscribes without `consent.source` answers `400 consent_source_required` and creates nothing. A send refused before rendering is final for its key: retrying it answers `422 template_send_failed`, so correct the input and use a new key.
- **`status: sent` does not guarantee delivery.** It records provider acceptance; use the later delivery/bounce evidence to establish what happened: `emails get <emailId>` (or `emails.get`) returns dispatch, delivery, bounce, complaint, opens and clicks.
- **Email reads never show content or recipient device data.** No subject, body, provider text, IP address, user agent or link query string; a failure is a stable `code` with a fixed message. Opens are always `machineProne` and clicks include security scanners, so neither proves a person engaged. An email to an address that carries an erasure stop answers `404 email_not_found`.
- **A paused broadcast says why.** `pausedFor` is `credits`, a quality hold, or `content expired` (time-relative facts would be out of date at send); `pauseReason` explains it. Resuming is a person's action in the app.
- Use `stop` to cancel a scheduled broadcast or stop further sending. Sent email cannot be recalled. Send again only on explicit instruction. Resolve quality holds in the app.

- **A template send is checked for claims.** A send by a key whose email claims something about the recipient that their record does not support (only the request or an agent's write in the last 24 hours backs it, nothing does, or the record contradicts it) answers `422 template_send_unsupported_claim`, `error.issues` naming each claim, and sends nothing; the same key keeps that answer, so fix the data or the content and send under a new key. A name, email or phone you supply is your own payload, never a claim on its own. `409 template_quality_hold` means AI-written content made such a claim: no send of it goes out until the template is edited. Noncritical flags allow sending.
- **Sending has a side effect on your data.** Records referenced by the send `data` are upserted before rendering, so sending a template with extra fields on a contact also updates that contact.
- **Marketing vs transactional and the topic are properties of the template's content, not of the send call.** You cannot override them at send time; they are set when the template is written, in the app or with `templates create|update`.
- **Broadcast content is not editable over the API.** `broadcasts update` accepts only `name`, `description`, `audience` and `scheduledFor`, and is rejected once sending has started (`409 broadcast_already_sending`). A broadcast's `audience` over the API is `{ "type": "all" }` or `{ "type": "segment", "segmentId": ... }`; a custom-filter audience can be read but only set in the app.
- **`broadcasts send` returns 202 and sends asynchronously.** A readiness failure is `422 broadcast_invalid` carrying an `issues[]` array: read the issues and report them, they name exactly what the broadcast is missing.

## Segments

- **Preview before you commit.** `segments preview` generates the condition and returns the count, up to 10 sample contact ids and a `proposal`, saving nothing; `segments create --proposal` or `segments update <id> --proposal` commits exactly that within 30 minutes. A preview is billed like a create. `segment_changed` means the segment changed after the preview: preview again.
- **A segment in use keeps its condition.** A condition change on a segment a broadcast, a workflow or a webhook uses, or an expression references, answers `409 segment_in_use` with one line per use; a rename still works. Create a new segment instead.
- **`matchingCount` on the create or update response is a snapshot**, not a live field. Call `segments count` for the current value.
- **`segments contacts` hard-caps `limit` at 100** regardless of what you request, and lists newest first. Offset paging stops at 10,000 contacts; page by cursor for a larger segment.
- **Deleting a segment in use fails with `409 segment_in_use`** when it backs a broadcast audience, workflow trigger, or webhook condition.

## Webhooks

- **The signing secret appears on create/rotate responses and their idempotent replays.** Normal get/list never returns it. Save it securely; rotating invalidates the old secret.
- **Webhook create, update, delete and rotate support idempotency on the REST server.** Protect recorded/replayed secret bodies. Client helpers may lack header options; use direct HTTP when needed.
- **Integration-owned webhooks** (non-null `integrationVendorName`) cannot be updated, deleted, or rotated via the API (`403 webhook_integration_owned`).
- **`schemaId` is required for every trigger except `email event`;** `emailEventTypes` is required (and only used) when `trigger` is `email event`.
- **`trigger` and `schemaId` are immutable on update** (`400 webhook_immutable_field`). `update` changes `url`, `emailEventTypes`, `condition` and `status` only.
- **A `custom filter` condition is an AI call** on both create and update, in the 10/minute `ai` bucket, and costs credits. On read it reduces to `{ "type": "custom filter", "description": ... }`; the generated check expression is never returned.
- **`status` can go to `circuit breaker` on its own.** The platform trips it after repeated delivery failures, so a webhook that "stopped working" may just need investigation plus a `status: "live"` update.

## Workflows

- **Workflow trigger failures use the standard JSON error envelope.** A successful response contains `data: {}` and means a run was created, not completed.
- **The `<reference>` is the incoming-webhook step's reference id**, configured on the workflow in the app, not the workflow id. `404 workflow_step_not_found` covers a missing, duplicate, unpublished or paused-workflow step indistinguishably, so a 404 does not necessarily mean you have the wrong reference.
- **`trigger` needs Write permission.** The run can send email, spend credits, mutate records and issue HTTP requests. A stable supported idempotency key prevents a repeated trigger from creating another run.
- **Workflows are built and published in the app.** There is no create, add-step, edit-step, publish or delete operation. The API lists, gets, triggers, pauses, unpauses, and reads runs. `pause` stops new runs; in-flight runs finish normally. `isDirty` on a workflow means it has unpublished changes, which is a useful thing to report to a user whose trigger "does nothing".

## Auth and permissions

- **Every response carries `X-Request-Id`, and an error body repeats it as `error.requestId`.** Quote it when you report a failure. Clients can name themselves with `X-Maxclicks-Client`, `X-Maxclicks-Agent-Session`, `X-Maxclicks-Agent-Client` and `X-Maxclicks-Tool`; those headers are recorded as reported and never authorize anything.
- **Authenticated resource reads need Read; writes need Write; suppression operations, contact erasure and API key management need Admin**, each as a scope of the key and a permission of its owner. `GET /me` accepts any valid key, including an unbound key. A 403 is `insufficient_scope` (the key lacks the scope), `permission_required` (its owner lacks the permission) or a workspace mismatch.
- Keys are space-scoped and hold scopes within their owner's membership: `read` always, `write` unless left out, `admin` only when granted, and they may expire. If `whoami` shows the wrong space or too few scopes, switch keys or profiles. A key minted from a key over the API (Admin) is never wider or longer-lived than its creator; widening a key is an Admin's action in the app, with a passkey, and no MCP tool creates a key.

## Pagination and limits

- `offset` above 10000 is rejected with `400 offset_too_large`, and offset pagination sets `hasMore` false at that cap. `records list` and `segments contacts` continue by cursor (`pagination=cursor`, then `cursor`), and their CLI `--all` does so; the other offset lists stop at the cap. `events list`, `emails list` and `audit list` page by cursor only.
- **Records list filters are fixed fields, not a query language:** `email`, `phone`, `userId`, `tag`, `subscribed`, `externalId` and created or updated ranges. Filter on a custom attribute with a segment. To check whether a person exists, use `contacts find-by-email`, which writes nothing.
- `limit` is clamped to 1..200 with a warning rather than rejected.
- Rate buckets are per key: reads 100/second, writes 25/second, AI-backed writes 10/minute, record batches 2/second. Honor a rate limit's Retry-After as seconds or an HTTP date, subject to the operation's retry-safety contract; never sleep a cap refusal's.
- Request bodies over 10 MB return `413 payload_too_large`.
