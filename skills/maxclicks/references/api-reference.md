# maxclicks API reference (CLI + SDK + HTTP)

The current Public API v1 source contract: **22 resource groups, 118 functional operations**, spec version 1.1.0 (checked 25 November 2026). Base URL `https://api.maxclicks.ai/v1`. Auth: `Authorization: Bearer <api_key>` on everything except the public form/email endpoints and the platform status feed.

A live write can send email, start a workflow or activate a webhook immediately. Act only on explicit launch instructions. Keep drafts and previews unsent. Retry the same operation with the same idempotency key and inputs.

**Coverage:** the SDK column is the Node client (`maxclicks` 1.2.0), which covers these operations operations, and the CLI column is `maxclicks-cli` 1.1.0, which covers every authenticated one. Run `maxclicks --version` and upgrade if an option below is missing. Each operation's `x-maxclicks` entry in the OpenAPI contract names its SDK method, CLI command and MCP tool. The other language clients are unpublished previews; check one's source before translating a method signature.

## Envelopes and conventions

- Success: `{ "data": <payload>, "warnings"?: [ ... ] }`. Paginated offset-based lists: `{ "data": [ ... ], "pagination": { "limit", "offset", "totalCount", "hasMore" }, "warnings"?: [ ... ] }`; an offset page of `records.list` or `segments.listContacts` also carries `nextCursor`. A cursor page uses `{ "limit", "nextCursor", "hasMore" }`, no `offset`, no `totalCount`: `events.list`, `emails.list` and `auditEntries.list` always, `records.list` and `segments.listContacts` with `pagination=cursor`.
- Error: `{ "error": { "type": "invalid_request_error" | "api_error", "code": <string|null>, "message": <string>, "issues"?: [ ... ], "spendCap"?: { kind, cap, used, requested, resetsAt, sharedWithApiKeyId }, "requestId": <string> } }`. `type` is `invalid_request_error` for every 4xx and `api_error` for every 5xx. `issues` appears on validation gates and setup refusals (one line per use), and `spendCap` on a cap refusal. Event batch abort uses a 422 `data` envelope; an unresolved idempotency persistence failure can omit `error.type`.
- Every response carries an `X-Request-Id` header, and `error.requestId` repeats it; quote it when you report a failure. A client may send `X-Maxclicks-Client`, `X-Maxclicks-Agent-Session`, `X-Maxclicks-Agent-Client` and `X-Maxclicks-Tool`; they are recorded as reported and never authorize anything.
- Pagination: `limit` default 50, clamped to 1..200 with a warning; `offset` default 0. **`offset` above 10000 is rejected with `400 offset_too_large`**, not clamped, and `hasMore` becomes false when the next page would reach the cap. To read past it, page by cursor where the list allows it: `pagination=cursor` starts on `records.list` and `segments.listContacts`, then pass each `pagination.nextCursor` as `cursor` (`400 invalid_cursor` for a cursor the list did not issue, `400 invalid_pagination` for `pagination=offset` with a cursor). Cursor pages have no cap, and rows created meanwhile never shift a page. The other offset lists are bounded by their cap; narrow the query instead.
- Rate limits per key, four buckets: `read` 100/second (every `GET`), `write` 25/second (every other `POST`/`PATCH`/`DELETE`), `ai` 10/minute (the LLM-backed calls: `segments.preview`, `segments.create` and `segments.update` with `requirements`, `attributes.create` with `requirements`, `webhooks.create`/`webhooks.update` when they carry a `custom filter` condition, `workflows.refineStep`, a template or broadcast write whose sample data is generated or whose content holds an Adaptyle prompt, and a preview with `judge` or of Adaptyle content), and `recordBatch` 2/second (`records.batchUpsert`). On a rate-limit 429 honor `Retry-After`, which can be seconds or an HTTP date. Retry only when the operation and client make doing so safe. Events also have shared occurrence, backlog and receipt-storage admission limits.
- **Daily caps per key.** A `429 api_key_ai_spend_cap_reached` or `429 api_key_send_cap_reached` is not a rate limit: its `Retry-After` is the seconds until the caps reset at 00:00 UTC. Never sleep it and retry; tell the user what the message says (the cap, today's use, the reset and how to raise it). The Node client throws `MaxclicksSpendCapError` at once and caps any other `Retry-After` sleep at a minute. See section 17.
- Beyond the usual codes, four appear here: `402` (`insufficient_credits` on an AI call or a schema with AI auto-fill; `email_limit_reached` on `templates.send`), `405` (`events_immutable`), `413` (`payload_too_large`, body over 10 MB), `415` (`unsupported_media_type`). `400` also covers `malformed_json`. Schema and attribute writes refuse with `409` and a stable code: `entity_in_use`, `stored_values_incompatible`, `setup_change_required`, `setup_change_unsupported`, `history_rewrite_unsupported`, `concurrent_record_write`, `concurrent_setup_change`, `duplicate_attribute_key`. Authoring writes refuse with `409 template_changed` (a stale `ifContentRevision`: read again and retry with its `contentRevision`), `409 rich_content_conversion_required` (raw content over a rich-editor email without `convertRichToRaw`), `400 invalid_content` (only `mjml` or `html` content), `400 sample_data_not_synthetic` (sample data holding a contact's address) and `403 secondary_recipients_not_allowed` (only a member adds a CC or BCC address). `402 insufficient_credits` says "This workspace has no credits left. Add credits in Settings > Billing, then retry."; `402 dry_run_allowance_exhausted` means a workspace with no credits whose first domain is not verified used its free preview allowance; `503 platform_ai_budget_exhausted` means the platform's daily budget for free previews is spent. A held workspace answers a marketing template send with `409 sending_paused`, and a warming domain past today's limit with `429 domain_ramp_limit` and `Retry-After` (section 21).
- Path values (schema slug, ids) are URL-encoded for you by the CLI and SDKs.
- `Perm` below is the permission the call needs (`read` / `write` / `admin`), both as a scope of the key and as a permission of its owner in the space. A key holds `read` always, `write` unless it was created without it, and `admin` only when granted; a missing scope answers `403 insufficient_scope`, a permission the owner lacks `403 permission_required`, and an expired key `401 api_key_expired`. The five suppression operations, `contacts.erase` and the API key operations require `admin` (a key may revoke itself); removing a suppression also requires `write`.

## Idempotency: 41 REST operations

These operations accept `Idempotency-Key`. `records.delete`, `records.batchUpsert`, `contacts.erase` and `templates.send` require it, and so do the go-live writes: `broadcasts.send`, `workflows.publish`, `workflows.unpause` and `webhooks.create` always, `broadcasts.update` and `webhooks.update` when the change goes live (`400 idempotency_key_required` without it). `apiKeys.create` takes it as an optional creation identity:

| Operation | HTTP |
| --- | --- |
| `records.create` | `POST /schemas/{schema}/records` |
| `records.upsert` | `POST /schemas/{schema}/records/upsert` |
| `records.delete` | `DELETE /schemas/{schema}/records/{id}` |
| `records.batchUpsert` | `POST /schemas/{schema}/records/batch` |
| `schemas.create` | `POST /schemas` |
| `schemas.update` | `PATCH /schemas/{schema}` |
| `attributes.create` | `POST /schemas/{schema}/attributes` |
| `attributes.update` | `PATCH /schemas/{schema}/attributes/{key}` |
| `attributes.delete` | `DELETE /schemas/{schema}/attributes/{key}` |
| `contacts.erase` | `POST /contacts/erasures` |
| `suppressions.batchCreate` | `POST /contacts/suppressions/batch` |
| `suppressions.batchDelete` | `POST /contacts/suppressions/batch-remove` |
| `suppressions.delete` | `DELETE /contacts/suppressions/{id}` |
| `segments.create` | `POST /segments` |
| `segments.update` | `PATCH /segments/{id}` |
| `segments.delete` | `DELETE /segments/{id}` |
| `domains.create` | `POST /domains` |
| `senders.create` | `POST /senders` |
| `topics.create` | `POST /topics` |
| `broadcasts.create` | `POST /broadcasts` |
| `broadcasts.updateEmail` | `PATCH /broadcasts/{id}/email` |
| `broadcasts.update` | `PATCH /broadcasts/{id}` |
| `broadcasts.send` | `POST /broadcasts/{id}/send` |
| `broadcasts.stop` | `POST /broadcasts/{id}/stop` |
| `templates.create` | `POST /templates` |
| `templates.update` | `PATCH /templates/{id}` |
| `templates.send` | `POST /templates/{templateId}/send` |
| `templates.generate` | `POST /template-generations` |
| `webhooks.create` | `POST /webhooks` |
| `webhooks.update` | `PATCH /webhooks/{id}` |
| `webhooks.delete` | `DELETE /webhooks/{id}` |
| `webhooks.rotateSecret` | `POST /webhooks/{id}/rotate-secret` |
| `workflows.trigger` | `POST /workflows/{workflowStepReference}` |
| `workflows.pause` | `POST /workflows/{id}/pause` |
| `workflows.unpause` | `POST /workflows/{id}/unpause` |
| `workflows.create` | `POST /workflows` |
| `workflows.createStep` | `POST /workflows/{id}/steps` |
| `workflows.createLink` | `POST /workflows/{id}/links` |
| `workflows.updateStepEmail` | `PATCH /workflows/{id}/steps/{stepId}/email` |
| `workflows.publish` | `POST /workflows/{id}/publish` |
| `apiKeys.create` | `POST /api-keys` |

Previews (`templates.preview`, `broadcasts.preview`, `workflows.previewStepEmail`) and `workflows.refineStep` take no key: a preview renders real recipients and is never cached.

A key is at most 256 characters and belongs to one logical operation. It is scoped to the calling API key, method and resolved path, with a canonical request-body fingerprint. Keep that key, path and body unchanged on retries. Changed input returns `422 idempotency_key_reused`; active work returns `409 idempotency_conflict`. Replays return the recorded status/body with `Idempotent-Replay: true`. Recorded results can include errors and signing secrets: do not assume any 4xx/5xx is safe to execute again, and protect replayed webhook responses.

A refusal by the key's daily caps is never recorded: the same key runs the call again after the reset or a raise. Completed operation records expire after 24 hours. Unresolved operations remain for reconciliation and can return `idempotency_outcome_unknown`; preserve any `Operation-Id`, original key and body, and reconcile before starting a replacement operation. Upserting the same identity does not alone prevent repeated side effects.

Event acceptance uses a stable `eventId` instead. Event identity changes use a UUID `operationId` with `expectedAliasRevision`. Record deletion and contact erasure require an `Idempotency-Key` that names the attempt and answer with a pollable deletion `operationId`; they do not replay through the response cache described above. `apiKeys.create` never stores its secret: a repeat with the same key and body answers the key it created with `key: null` and `keyShownOnce: true`.

**Client support.** The Node SDK, MCP and CLI generate a key for live operations when omitted. Supply your own stable key for safe retries.

## 1. Meta (1)

| Op | CLI | SDK | HTTP | Perm |
| --- | --- | --- | --- | --- |
| Whoami | `maxclicks whoami` | `me()` | `GET /me` | any valid key |

Returns `{ apiKey: { id, name, keyDisplay, createdAt, kind, scopes, expiresAt, lastUsedAt, limits: { dailyAiSpendCapCredits, aiSpendUsedTodayCredits, dailySendCap, sendsUsedToday, resetsAt, sharedWithApiKeyId } }, user: { id, email, name }, space: { id, slug, name, defaultHoldout: { percent } | null } | null, role: { name, label, description } | null, oauth: { clientId, resource, scopes, expiresAt } | null }`; `oauth` is set only for an OAuth access token. `apiKey.kind` is `api key` or `connected app`, and `scopes` lists what the key holds. `role.name` is `admin`, `non-paid admin`, or `member`. Run this first to confirm which space the key is bound to. `space.defaultHoldout` is the holdout share every new marketing broadcast of the workspace starts with; only a workspace Admin sets it, in the app, and no API call writes it (the Public API writes no workspace setting).

## 2. Schemas (5)

| Op | CLI | SDK | HTTP | Perm |
| --- | --- | --- | --- | --- |
| List | `maxclicks schemas list [--type contact\|object\|event] [--all]` | `schemas.list({ type, limit, offset })` | `GET /schemas` | read |
| Get | `maxclicks schemas get <schema>` | `schemas.get(schema)` | `GET /schemas/{schema}` | read |
| Create | `maxclicks schemas create --data '<json>'` | `schemas.create(params)` | `POST /schemas` (201, Idem) | write |
| Update | `maxclicks schemas update <schema> --data '<json>'` | `schemas.update(schema, params)` | `PATCH /schemas/{schema}` (Idem) | write |
| Usages | `maxclicks schemas usages <schema>` | `schemas.usages(schema)` | `GET /schemas/{schema}/usages` | read |

`Schema` = `{ id, type: contact|object|event, slug, name, namePlural, description, integrationVendorName, attributeCount, createdAt, updatedAt }`. `attributeCount` counts custom attributes only, base attributes excluded. `{schema}` accepts an id or a slug; slugs are the ergonomic choice.

`create` takes `{ type, name, namePlural, slug, description?, attributes?: [{ key, label, description?, definition }] }` and creates the schema with its stored attributes in one change: all of it or nothing. Add an evaluated attribute afterwards with `attributes.create`. `update` takes `name`, `namePlural` and `description`; a slug or a type never changes (`400 schema_immutable_field`). A name or slug another schema uses answers `409`. A schema an integration owns answers `403 definition_integration_owned` (its records stay writable). **A schema is deleted only in the app**, and `usages` (`{ blocking, warnings, complete, incompleteReason }`) says what uses one.

## 3. Attributes (6)

| Op | CLI | SDK | HTTP | Perm |
| --- | --- | --- | --- | --- |
| List | `maxclicks attributes list <schema> [--all]` | `attributes.list(schema, { limit, offset })` | `GET /schemas/{schema}/attributes` | read |
| Create | `maxclicks attributes create <schema> --data '<json>'` | `attributes.create(schema, params)` | `POST /schemas/{schema}/attributes` (201, Idem) | write (**AI** iff `requirements`) |
| Get | `maxclicks attributes get <schema> <key>` | `attributes.get(schema, key)` | `GET /schemas/{schema}/attributes/{key}` | read |
| Update | `maxclicks attributes update <schema> <key> --data '<json>'` | `attributes.update(schema, key, params)` | `PATCH /schemas/{schema}/attributes/{key}` (Idem) | write |
| Delete | `maxclicks attributes delete <schema> <key>` | `attributes.delete(schema, key)` | `DELETE /schemas/{schema}/attributes/{key}` (Idem) | write |
| Usages | `maxclicks attributes usages <schema> <key>` | `attributes.usages(schema, key)` | `GET /schemas/{schema}/attributes/{key}/usages` | read |

Base attributes first, then custom ones. `Attribute` = `{ id, key, label, description, sequence, definition, integrationVendorName, createdAt, updatedAt }`. `id` is an `attr_`-prefixed id for custom attributes and `base:<key>` for platform base attributes; `sequence` is null for base attributes.

`definition.type` is one of `string`, `number`, `decimal`, `boolean`, `date time`, `date only`, `time only`, `string array`, `json`, `evaluated`. Two traps worth internalizing:

- **`url`, `email` and `phone` are not types.** They are `format` values on `type: string`. With `multiLine` false or absent the formats are `plain text`, `email`, `phone`, `url`; with `multiLine: true` they are `plain text` or `code`.
- **There is no `object` or `object array` type.** Nested structures are `type: json` with a `jsonSchema`.

`nullable` is present on every stored definition and absent on `evaluated`. An `evaluated` attribute is computed rather than stored (an AI-generated expression run server-side); its generated expression is never returned by any endpoint at any permission level.

**Writing attributes.** `create` takes `{ key, label, description?, definition }` for a stored attribute, or `{ key, label, description?, requirements }` for an evaluated one, whose calculation a model generates (billed, the `ai` bucket, counted toward the key's AI spend cap); never send an expression or an evaluated definition yourself. A required (not nullable) attribute on a schema that has records answers `409 setup_change_unsupported`: add it as nullable. An aggregate attribute is created only in the app.

`update` changes `label`, `description`, `sequence` and the stored `definition`. Presentation (labels, an option's label or color, order) and widening (new options, wider bounds, nullable, plain text, multi-line, decimals) apply at once. Any other definition change is a **conversion**: refused with `409 entity_in_use` (one line per use in `error.issues`) while anything uses the attribute, and with `409 stored_values_incompatible` when stored values do not fit. An evaluated or aggregate calculation does not change here (`setup_change_unsupported`), apart from switching an aggregate on or off with `definition.valueSource.enabled`. A key never changes. `delete` removes the attribute and its value on every record, refused while in use, and refused on an event schema that has events (`history_rewrite_unsupported`).

**Read `usages` first.** It is the preview: `{ blocking: [{ kind, id, name, detail, reason, schemaId }], warnings: [...], complete, incompleteReason }`. `blocking` holds what refuses a conversion or a deletion; `warnings` (a webhook receiver, an integration that writes it, an AI instruction) never refuse. The check fails closed: a rule it cannot prove unaffected reads `may read`, and `complete: false` counts as in use. Read the attributes before writing records, so your writes only set keys that exist.

## 4. Records: contacts and objects (12)

| Op | CLI | SDK | HTTP | Perm |
| --- | --- | --- | --- | --- |
| List | `maxclicks records list <schema> [filters] [--cursor <c>] [--all]` | `records.list(schema, { ...filters, limit, offset })` or `{ pagination: 'cursor' }` | `GET /schemas/{schema}/records` | read |
| Find by email | `maxclicks contacts find-by-email <email> [--limit <n>]` | `contacts.findByEmail(email, { limit })` | `GET /contacts?email=` | read |
| Erase by email | `maxclicks contacts erase <email...> [--no-suppress] [--idempotency-key <key>]` | `contacts.erase({ emails, suppress }, { idempotencyKey })` | `POST /contacts/erasures` (Idem required) | admin |
| Get | `maxclicks records get <schema> <id>` | `records.get(schema, id)` | `GET /schemas/{schema}/records/{id}` | read |
| Create | `maxclicks records create <schema> --data '<json>' [--idempotency-key <key>]` | `records.create(schema, input)` | `POST /schemas/{schema}/records` (201, Idem) | write |
| Upsert | `maxclicks records upsert <schema> --data '<json>' [--idempotency-key <key>]` | `records.upsert(schema, input)` | `POST /schemas/{schema}/records/upsert` (Idem) | write |
| Batch upsert | `maxclicks records batch-upsert <schema> --file <path> [--idempotency-key <key>]` | `records.batchUpsert(schema, records, { idempotencyKey })` | `POST /schemas/{schema}/records/batch` (1-500, Idem required) | write |
| Update | `maxclicks records update <schema> <id> --data '<json>'` | `records.update(schema, id, input)` | `PATCH /schemas/{schema}/records/{id}` | write |
| Delete | `maxclicks records delete <schema> <id> [--idempotency-key <key>]` | `records.delete(schema, id, { idempotencyKey })` | `DELETE /schemas/{schema}/records/{id}` (Idem required) | write |
| Audit trail | `maxclicks records audit-trail <schema> <id> [--channel email] [--all]` | `records.auditTrail(schema, id, { channel, limit, offset })` | `GET /schemas/{schema}/records/{id}/audit-trail` | read |
| Deletion status | `maxclicks records deletion-status <operationId>` | `records.getDeletion(operationId)` | `GET /record-deletions/{operationId}` | read |
| Cancel deletion | `maxclicks records cancel-deletion <operationId>` | `records.cancelDeletion(operationId)` | `POST /record-deletions/{operationId}/cancel` | write |

Records are **flat**: `{ id?, email, firstName, lastName, fullName, avatarUrl, userId, phone, notes, tags: [...], subscriptions: ["email"], consent: { source, ... }, topicIds: [...], <customKey>: <value> }` for contacts; `{ externalId, notes, tags, <customKey> }` for objects. There is no `data`/`attributes`/`properties` wrapper.

`create` fails when the identity already exists; `upsert` matches by `id > userId > email > phone` (contact) or `id > externalId` (object). `update`/`upsert` with an explicit `null` clears a nullable field; omit a key to leave it unchanged. `source` and `emailStatistics` are platform-managed and not settable. `subscriptions` is settable with consent: a contact created without it is unsubscribed (the response carries a warning), and a write that adds `email` must carry `consent`, or it fails with `400 consent_source_required` and writes nothing. `consent` takes `source` (required, at most 200 characters) and optional `capturedAt`, `text` (2,000), `url` (2,048), `ipAddress` (an IP literal), `userAgent` (512) and `optInLevel` (`single` or `double`); an out-of-bounds field is refused, never truncated. It is write-only and recorded with the request id in the contact's audit trail, and no attribute can be named `consent`. Removing a channel needs no consent. Conflicting identifier updates on `upsert` are skipped and reported in `warnings` rather than failing the call. Audit trail is contacts only, newest first, and strips `ipAddress`/`userAgent` from the returned `context`.

**List filters** combine with AND: `email`, `phone`, `userId`, `tag` (repeat it to require several), `subscribed` (`email` or `none`), `createdAfter`, `createdBefore`, `updatedAfter`, `updatedBefore` on a contact schema; `externalId`, `tag` and the ranges on an object schema. An unknown query key is ignored with a warning; custom attributes are not filterable (use a segment). In cursor mode the list walks a schema of any size, oldest first; the CLI's `--all` and the Node `CursorPage` do the paging.

**Batch upsert** (`POST /schemas/{schema}/records/batch`) takes `{ "records": [1 to 500 record inputs] }` with a required `Idempotency-Key`, and upserts each with the `upsert` matching rules. Every record must name an identity (a contact's `id`, `userId`, `email` or `phone`; an object's `id` or `externalId`) or it fails alone with `identity_required`, so a re-send under a new key never duplicates one. One bad record never fails the call: the answer is `{ results: [{ index, status: created|updated|failed|unmatched|conflict|not_attempted, id, warnings: [{ code, field }], error: { code, message, retryable } | null }], summary }`, with no record body or submitted value in it. A record that needs AI auto-fill fails with `ai_autofill_requires_single_write` (supply the value, or use `upsert` with a key), consent follows the `upsert` rules per record, and records the call had no time for come back `not_attempted`: send those under a new key. A retry with the same key and body replays the same results. The `recordBatch` bucket allows 2 calls a second per key. The Node client and the CLI take any number of records and send chunks of 500 under keys derived from one base key, so rerunning with the same key and records writes nothing twice.

**Find by email** (`GET /contacts?email=&limit=`) returns the contacts with that address in every contact schema, at most 50, each with `schemaId` and `schemaSlug`, without writing anything. Use it, never an upsert, to check whether a person exists.

**Erase by email** (`POST /contacts/erasures`, Admin) takes `{ "emails": [1 to 100 addresses], "suppress": true }` and a required `Idempotency-Key` (1 to 128 characters: a leading letter or digit, then letters, digits, `_`, `.`, `:` or `-`). With `suppress` (the default) each address first gets a `legal` suppression marked as an **erasure stop**, which stops marketing email at once (a transactional email is stopped only by bounces), also when no contact matched; no API, MCP, SMTP or integration call removes it, and in the app only an Admin can. Every contact with one of the addresses, in every contact schema, is then deleted by one record deletion. The answer is `202` (or `200` when no contact matched or a replayed operation finished) with `{ operation, replayed, matched: [{ email, contactCount }], suppressed, remaining: { bareAddressEmailCount } }`; `operation` is a deletion status to poll like a record deletion, null when nothing matched. The same key with the same addresses answers the same operation again with `replayed: true` and no `matched`; different addresses under one key are a different erasure. It does not remove transactional emails sent to an address without a contact (counted in `remaining`) or values inside event payloads; the email reads stop serving the erased address. Errors: `400 idempotency_key_required` (the attempt key is missing or malformed), `413 erasure_too_large` (more than 1,000 matching contacts: split the addresses), `409 deletion_in_progress` (a deletion is draining: retry later with the same key), `403` without Admin. Each erasure pauses intake while it drains, so batch addresses into one call.

**Deletion is asynchronous.** The `Idempotency-Key` is 1 to 128 characters: a leading letter or digit, then letters, digits, `_`, `.`, `:` or `-`. Preserve it and `{ operationId, status, canCancel, message }` from DELETE, then poll `GET /record-deletions/{operationId}` using the URL-encoded full operation id until `status` is `completed`. `pending` means cleanup remains; `blocked` needs reconciliation. HTTP 202 indicates an incomplete operation and 200 a completed one; a 2xx alone does not establish erasure. A retried DELETE after completion can return 404, so keep the operation id. Only the original requester, with current write permission, can cancel, and only while `canCancel` is true, before removal begins; after that, cancel returns 409. Poll until `cancelled`, and use a new key for a later deletion of the same record.

## 5. Suppressions (5, admin key)

| Op | CLI | SDK | HTTP | Perm |
| --- | --- | --- | --- | --- |
| List | `maxclicks suppressions list [--identifier <email>] [--all]` | `suppressions.list({ identifier, limit, offset })` | `GET /contacts/suppressions` | admin |
| Create | `maxclicks suppressions create --identifier <email> --reason manual\|legal [--notes <text>]` | `suppressions.create(input)` | `POST /contacts/suppressions` (201) | admin |
| Batch create | `maxclicks suppressions batch-add --data '<json>' [--idempotency-key <key>]` | `suppressions.batchCreate(inputs)` | `POST /contacts/suppressions/batch` (1-100, Idem) | admin |
| Batch delete | `maxclicks suppressions batch-remove --data '<json>' [--idempotency-key <key>]` | `suppressions.batchDelete(ids)` | `POST /contacts/suppressions/batch-remove` (1-100, Idem) | admin and write |
| Delete | `maxclicks suppressions delete <id>` | `suppressions.delete(id)` | `DELETE /contacts/suppressions/{id}` | admin and write |

Only `manual` and `legal` are settable reasons, and **only `manual` is removable over the API**: deleting any other reason returns `403 suppression_reason_not_removable` ("A <reason> suppression can be removed only by a workspace member in the app, on the contact's page."), per item in a batch. A `legal` suppression is a stop a member placed so that no key, connected app or integration can lift it; only a member lifts it, in the app. `unsubscribed`, `hard_bounce`, `soft_bounce_consecutive` and `spam_complaint` are system-applied and read-only. The erasure stop a contact erasure wrote answers "This suppression records an erasure request and cannot be removed through the API."; only an Admin in the app removes it. Removing needs the `write` permission as well as `admin` (`403 permission_required` before any lookup). Suppressions are stored by hashed identifier, never by contact, and the raw identifier is never returned (only `identifierHash`). `list` includes global suppressions alongside space-scoped ones, since both block sends. `affectedContactCount` appears only on create responses.

Batch bodies are **wrapped objects, not bare arrays**: `{ "suppressions": [{ identifier, reason, notes? }, ...] }` for batch create, `{ "ids": ["<id>", ...] }` for batch remove. Both always respond `200` with per-item results and a summary; an already-existing suppression comes back as `exists`, not as a failure. Single create is not idempotency-aware; single delete supports `Idempotency-Key`.

## 6. Events and source identity (5)

| Op | CLI / source client | HTTP | Perm |
| --- | --- | --- | --- |
| List ready events | `maxclicks events list --schema <schema>` / `events.list({ schema, from, to, cursor, limit })` | `GET /events?schema=<id-or-slug>` | read |
| Accept one event | `maxclicks events fire <schema> --data '<json>'` / `events.fire(schema, input)` | `POST /events/{schema}` | write |
| Accept batch | `maxclicks events fire-batch <schema> --data '<json-array>'` / `events.fireBatch(schema, events, { onError })` | `POST /events/{schema}/batch` | write |
| Current readiness | `maxclicks events status <schema> <id>` / `events.status(schema, id)` | `GET /events/{schema}/{id}/status` | read |
| Bind/unbind browser identity | `maxclicks events identify --data '<json>'` / `eventIdentities.identify(input)` | `POST /event-identities` | write |

Server event input is flat: `{ eventId?, occurredAt?, contactId?, objectId?, <customKey> }`. `contactId` and `objectId` are mutually exclusive subjects; any `id` on input is ignored. Normalized input is capped at 256 KiB. `occurredAt` must be within the previous 366 days or five minutes into the future.

Single acceptance returns HTTP 202 with `data: { accepted: 1, id, eventId, isDuplicate, readinessAtAcceptance }`. `readinessAtAcceptance` is the immutable original `pending` or `ready` state. Retry the same `eventId` and normalized input/explicit `occurredAt` to recover the receipt with `isDuplicate: true`; a changed input returns `409 event_id_conflict`, and erased occurrences return `409 event_erased`. Missing `eventId` is generated, so retain the receipt.

Poll `GET /events/{schema}/{id}/status` using the receipt's **maxclicks id**, not the caller's `eventId`. Current `readinessState` can be `pending`, `ready`, `failed` or `outcome_unknown`. It includes timestamps, definition revision, subjects and `data` (raw accepted values before readiness, prepared values when ready). Acceptance and readiness do not prove workflow, webhook or email completion.

Batch bodies are `{ "events": [...], "onError": "continue"|"abort" }`, with 1 to 500 events. `continue` commits each event independently; read every result even on HTTP 200. Accepted items carry their receipts, and admission failures can carry `retryAfterMilliseconds`. `abort` rolls back new acceptances on a validation/admission failure, marks them `rolled_back`, leaves existing duplicate occurrences intact, and returns HTTP 422 with `data.results`, `data.summary`, and `data.failedIndex`; later items are not attempted. Read that result rather than retrying the whole batch blindly.

`events.list` contains **ready** events, not every accepted event. It requires one `schema`, defaults to a seven-day window, and clamps spans over 90 days with a warning. Follow `pagination.nextCursor`; there is no offset/totalCount. Pending and failed occurrences belong in the status endpoint. Events are immutable; the PATCH/DELETE guards return `405 events_immutable`.

**Browser identity:** `POST /event-identities` requires all six fields: `sourceId`, `subjectSchemaId` (contact schema id), `anonymousId`, `contactId` (or null to unbind), UUID `operationId`, and decimal-string `expectedAliasRevision`. An enabled contact track definition must match the source and schema. Keep the returned `identityRevision` for that alias's next change; use `"0"` only for a new alias. Reuse the operation id and unchanged body for retries. Revision/input conflicts or erased aliases return 409. A server-held Write-authorized key is required; never put it in browser code. Browser `identify()` delegates to an authenticated application backend, and `track()` returns local enqueue state. The browser collector endpoint must be provisioned separately, not guessed from the public REST host.

## 7. Domains (4)

| Op | CLI | SDK | HTTP | Perm |
| --- | --- | --- | --- | --- |
| List | `maxclicks domains list [--all]` | `domains.list({ limit, offset })` | `GET /domains` | read |
| Get | `maxclicks domains get <id>` | `domains.get(id)` | `GET /domains/{id}` | read |
| Create | `maxclicks domains create <name>` | `domains.create({ name, customReturnPath? })` | `POST /domains` (201, Idem) | write |
| Verify | `maxclicks domains verify <id>` | `domains.verify(id)` | `POST /domains/{id}/verify` | write |

`Domain` = `{ id, createdAt, updatedAt, name, customReturnPath, verificationStarted, verifiedForSending, rampStage, rampStartedAt, ramp, records? }`. `ramp` is the warm-up of the domain's registrable domain after its first verification, `{ stage, capToday, remainingToday, usedLast24Hours, nextIncreaseAt }`, or null when it is not warming up (section 21). `records` (live-checked DNS records) is present on `get`, `create` and `verify` and omitted on `list`, so call `get` when you need to show someone what to add to their DNS.

**Create.** Over the API only the requester's own work-email domain or a subdomain of it can be added: the registrable domain of the name (`example.com` for `mail.example.com`) must be the registrable domain of the key owner's email address, or of the member who approved the connection. Any other name answers `403 domain_outside_work_email` ("Over the API you can add only your own work-email domain or its subdomains. Add other domains in the app."), checked before anything else, so no call can probe which names other workspaces hold. Then `409 domain_already_added` (this workspace has it), `409 domain_unavailable` (held elsewhere) and `409 domain_removal_pending` (still being released after a deletion: try again in a few minutes). A workspace holds up to 20 domains (`409 domain_limit_reached`) and at most 3 unverified ones added over the API (`409 domain_registration_limit`: verify one first); an API-added domain still unverified 14 days after it was added is released, and its name is free again once the provider cleanup finishes. `400 invalid_domain` for a name with no registrable domain.

**Verify.** `verify` checks the DNS records with the email provider now and answers the domain with each record's status; the first call starts its verification. A domain is verified (`verifiedForSending: true`) only once its **own DKIM records** resolve, which records `domain.verified` and starts its warm-up ramp, at the registrable domain's stage when another domain of it is already warming up. DNS changes can take up to 72 hours to be seen: call it again later, which is safe. `404 domain_not_found`. A verified domain is required before it, or any sender on it, can send. See the `maxclicks-deliverability` skill.

## 8. Senders (2)

| Op | CLI | SDK | HTTP | Perm |
| --- | --- | --- | --- | --- |
| List | `maxclicks senders list [--all]` | `senders.list({ limit, offset })` | `GET /senders` | read |
| Create | `maxclicks senders create --name <n> --code <c> --domain-id <id>` | `senders.create({ name, code, domainId, description? })` | `POST /senders` (201, Idem) | write |

`Sender` = `{ id, createdAt, updatedAt, name, description, code, domainId, email }`. A sender is a saved `{ code, name, domainId }` on a domain of the workspace; `code` is the email local part and `email` is the derived `code@domain`. The domain need not be verified for `create`, but nothing is sent from it until it is; the first sender on the default domain becomes the default sender. `400 invalid_sender`, `404 domain_not_found`, `409 duplicate_sender` (the same address exists). Read them here to pick a `senderId`.

## 9. Topics (3)

| Op | CLI | SDK | HTTP | Perm |
| --- | --- | --- | --- | --- |
| List | `maxclicks topics list [--all]` | `topics.list({ limit, offset })` | `GET /topics` | read |
| Get | `maxclicks topics get <id>` | `topics.get(id)` | `GET /topics/{id}` | read |
| Create | `maxclicks topics create --name <n> [--description <d>] [--color <c>] [--private]` | `topics.create({ name, description?, color?, channel?, private? })` | `POST /topics` (201, Idem) | write |

`Topic` = `{ id, createdAt, updatedAt, name, description, color, channel, private }`. `channel` is `email` (the only channel today). `private` topics only appear on the contact preferences page when the contact has been granted access. `create` answers `400 invalid_topic`, `409 topic_name_conflict` (the channel has a topic of that name) and `503 space_quiesced` while the workspace is closed for maintenance (retry later with the same key). Read topics to resolve a `topicIds` value on a record, or to understand a template's `communicationTopicId`. See the `maxclicks-topics` skill.

## 10. Segments (8, the natural-language domain)

| Op | CLI | SDK | HTTP | Perm |
| --- | --- | --- | --- | --- |
| List | `maxclicks segments list [--all]` | `segments.list({ limit, offset })` | `GET /segments` | read |
| Preview | `maxclicks segments preview --contact-schema <schema> --requirements '<text>'` (or `--segment-id`) | `segments.preview({ contactSchema \| segmentId, requirements })` | `POST /segments/preview` | write (**AI**) |
| Create | `maxclicks segments create --name <name> --contact-schema <schema> --proposal <p>` (or `--requirements '<text>'`) | `segments.create({ name, contactSchema, proposal \| requirements, description })` | `POST /segments` (201, Idem) | write (**AI** iff `requirements`) |
| Get | `maxclicks segments get <id>` | `segments.get(id)` | `GET /segments/{id}` | read |
| Update | `maxclicks segments update <id> [--name] [--description] [--proposal \| --requirements]` | `segments.update(id, params)` | `PATCH /segments/{id}` (Idem) | write (**AI** iff `requirements`) |
| Count | `maxclicks segments count <id>` | `segments.count(id)` | `GET /segments/{id}/count` | read |
| List contacts | `maxclicks segments contacts <id> [--pagination cursor] [--cursor <c>] [--all]` | `segments.listContacts(id, { limit, offset })` or `{ pagination: 'cursor' }` | `GET /segments/{id}/contacts` | read |
| Delete | `maxclicks segments delete <id>` | `segments.delete(id)` | `DELETE /segments/{id}` | write |

**Preview, then commit.** `preview` takes `{ requirements, contactSchema }` for a new segment, or `{ requirements, segmentId }` for a change, generates the condition (an AI call, the `ai` bucket, roughly 10 to 90 seconds, counted toward the key's AI spend cap) and saves nothing: `{ requirements, conditionDescriptionMarkdown, matchingCount, sampleContactIds (up to 10), proposal }`. Show the user the count and the condition; then `create` with `{ name, contactSchema, proposal, description? }`, or `update` with `{ proposal }`, commits exactly that condition with no second AI call. A proposal is opaque and lasts 30 minutes; one altered, expired or from another workspace or schema answers `400 invalid_segment_proposal`, and one previewed for another segment, for a create, or before the segment changed answers `409 segment_changed` (preview again). `create` and `update` also accept `requirements` instead, generating in the call. Errors: `schema_not_found`, `invalid_segment`, `segment_generation_failed` (422), `segment_name_conflict` (409), `insufficient_credits` (402), `api_key_ai_spend_cap_reached` (429).

`Segment` = `{ id, createdAt, updatedAt, name, description, contactSchemaId, contactSchemaSlug, requirements, conditionDescriptionMarkdown, integrationVendorName, matchingCount? }`. The generated query/check expressions are never returned; `conditionDescriptionMarkdown` is the human-readable contract to review. `matchingCount` is present only when the segment was created or its condition just changed, a live count at that moment, not kept in sync: call `segments.count` (which returns `{ count, total }`) for the current value.

`segments.listContacts` returns the matching contacts newest first and hard-caps `limit` at 100 regardless of what you request. Offset paging stops at 10,000 contacts; `pagination=cursor` (CLI `--pagination cursor`, and `--all`) walks a segment of any size. Delete errors: `segment_integration_owned` (403), `segment_in_use` (409, when it backs a broadcast audience, workflow trigger, or webhook condition).

**Updating a segment.** `update` renames it, changes its description, or changes its condition. A condition never changes while the segment is in use: a segment that is a broadcast's audience, a workflow step's segment or a webhook's condition, or that an expression references, answers `409 segment_in_use` with one line per use in `error.issues`; remove the use or create a new segment. A rename always works. An integration-owned segment answers `403 segment_integration_owned`. See `references/requirements.md` and the `maxclicks-segments` skill.

## 11. Broadcasts (14)

| Op | CLI | SDK | HTTP | Perm |
| --- | --- | --- | --- | --- |
| List | `maxclicks broadcasts list [--all]` | `broadcasts.list({ limit, offset })` | `GET /broadcasts` | read |
| Create | `maxclicks broadcasts create --data '<json>' [--from-template <id> \| --body-file <f> --subject <s>]` | `broadcasts.create(params)` | `POST /broadcasts` (201, Idem) | write |
| Get | `maxclicks broadcasts get <id>` | `broadcasts.get(id)` | `GET /broadcasts/{id}` | read |
| Delete | `maxclicks broadcasts delete <id>` | `broadcasts.delete(id)` | `DELETE /broadcasts/{id}` | write |
| Get email | `maxclicks broadcasts get-email <id>` | `broadcasts.getEmail(id)` | `GET /broadcasts/{id}/email` | read |
| Update email | `maxclicks broadcasts update-email <id> ...` | `broadcasts.updateEmail(id, params)` | `PATCH /broadcasts/{id}/email` (Idem) | write |
| Preview | `maxclicks broadcasts preview <id> [--contact <id>] [--judge]` | `broadcasts.preview(id, { samples?, judge? })` | `POST /broadcasts/{id}/preview` | write |
| Estimate | `maxclicks broadcasts estimate <id>` | `broadcasts.estimate(id)` | `POST /broadcasts/{id}/estimate` | read |
| Update | `maxclicks broadcasts update <id> --data '<json>'` | `broadcasts.update(id, params)` | `PATCH /broadcasts/{id}` (Idem; required when it re-arms) | write |
| Send | `maxclicks broadcasts send <id> [--data '{"scheduledFor":"<iso>"}']` | `broadcasts.send(id, { scheduledFor })` | `POST /broadcasts/{id}/send` (202, Idem required) | write |
| Stop | `maxclicks broadcasts stop <id>` | `broadcasts.stop(id)` | `POST /broadcasts/{id}/stop` (Idem) | write |
| List runs | `maxclicks broadcasts runs <id> [--all]` | `broadcasts.listRuns(id, { limit, offset })` | `GET /broadcasts/{id}/runs` | read |
| Metrics | `maxclicks broadcasts metrics <id>` | `broadcasts.getMetrics(id)` | `GET /broadcasts/{id}/metrics` | read |
| Lift | `maxclicks broadcasts lift <id>` | `broadcasts.getLift(id)` | `GET /broadcasts/{id}/lift` | read |

Create a draft, preview it and then use `send` to schedule it.

**Create.** `create` takes `{ name?, description?, contactSchema (id or slug), audience, email }` and writes a draft with its email in one change; it schedules nothing. `email` is written inline, `{ transactional, communicationTopicId?, from?, content: { bodyFormat: mjml|html, subject, body }, sampleData?, aiModel?, aiThinking? }`, or copied whole from a template with `{ fromTemplateId }`: content, sender, CC, BCC, reply-to, transactional, topic and AI settings. A template whose data is not exactly one contact of that schema answers `422 invalid_template`; a segment of another schema answers `400 invalid_broadcast`. `transactional`: Only for messages the recipient needs whatever their consent (a receipt, a password reset). A transactional email reaches contacts who unsubscribed or complained and suppressed addresses, erasure stops included; only bounces stop it. Whoever writes the content sets it. `sampleData` must be made up (`400 sample_data_not_synthetic`); without it the sample is generated, an AI call.

**Email.** `getEmail` answers `{ emailTemplateId, transactional, communicationTopicId, from, content (raw), editor: rich|raw, contentRevision, secondaryRecipients: { cc, bcc, replyTo }, readiness: { sendable, issues } }`. `updateEmail` follows `templates.update`'s rules (complete content, `ifContentRevision` for a change a send carries, `convertRichToRaw`); it answers `409 broadcast_armed` while the broadcast is scheduled (stop it, edit, send again) and `409 broadcast_already_sending` once sending started. The writes carry no CC, BCC or reply-to: only a member adds one, in the app.

**Preview.** Use a preview to check rendered content, eligibility and cost before sending. A preview writes nothing and cannot prove delivery.

**Estimate.** `estimate` computes what sending the broadcast would cost and need, writing nothing and rendering nothing: no model runs and no credit is spent. It answers the preview's `estimate` (`SendEstimate`, below) and reads no recipient: it measures the email from the template's stored sample data, and content without sample data is estimated as `recipient-dependent` with the reason `template_sample_data_missing`. Renders are counted from the audience's matched contacts as a maximum (eligibility, the holdout and a pilot stop only lower it); with a holdout plan the reasons name its share and the expected renders. Email overage is counted in envelope recipients (contacts times one plus the distinct CC and BCC addresses), as the preview counts them. It is in the `write` rate bucket because it counts the audience over the whole population, is never cached and takes no `Idempotency-Key`. Errors: `404 broadcast_not_found`, `404 broadcast_email_not_found`, `409 broadcast_audience_pending`.

`SendEstimate` (the `estimate` of every preview, and the `estimate` answer) = `{ version, needsAi: proven-static|proven-ai|recipient-dependent, audienceCount, cost: { totalCredits, maximumTotalCredits, knownSubtotalCredits, reasons, pricing: { mode: flat|cost plus, price, costMultiplier } }, timing, dailyQuota, ... }`. A null credit figure is missing evidence, never free work. `pricing.mode` is `cost plus` until a flat price per render is published: each AI generation is billed at its cost times `costMultiplier`, `price` is null, and a broadcast that renders per recipient has no bound, so `maximumTotalCredits` is null. Under `flat`, `price` is `{ tier, band, pricePerRenderMicros, rateCardVersion }` (the campaign's frozen price once it was prepared), `maximumTotalCredits` bounds the send, and `totalCredits` is set only when every part is exact (a single recipient, never a broadcast's render count). A warming domain's ramp days are in `timing.reasons`.

**Delete.** A draft can be deleted before preparation. A prepared campaign is deleted in the app.

`Broadcast` = `{ id, createdAt, updatedAt, name, description, contactSchemaId, contactSchemaSlug, schedulingStatus, scheduledFor, sendingStartedAt, sendingFinishedAt, failureReason, audience, hasContent, pausedFor, pauseReason, rampWaitUntil, contentRevision, readiness, measurement }`. `schedulingStatus` is `none` / `draft` / `send now` / `send at`. Read the email itself with `getEmail`. `pausedFor` is null or why a started send is paused: `credits` (resumes once credits are added), `quality review`, `quality failure`, `quality recheck`, `content expired` (a pre-rendered campaign stating time-relative facts would go out more than 12 hours after the time they were computed for), or `reputation` (the workspace's sending reputation is held, whatever the email's `transactional` flag: only a workspace Admin releases the hold, in the app); `pauseReason` is the sentence explaining it. Resuming a paused send is a person's action in the app; the API cannot do it. `rampWaitUntil` is when a warming domain sends the campaign's next recipients, or null.

`update` accepts only `name`, `description`, `audience`, `scheduledFor`, `holdout` and `conversion`, at least one of them, and is rejected once sending has started (`409 broadcast_already_sending`). `schedulingStatus` only ever changes through `send`. The email is changed with `updateEmail`. Changing an armed broadcast's `audience` or `scheduledFor` arms it again for the new state. A broadcast whose send failed before it started answers `409 broadcast_failed` to a schedule or audience change: send it again with `send`.

**Measure lift.** `update`'s `holdout: { percent } | null` (1 to 50, at most two decimals) holds out that share of the eligible recipients, sent nothing, one group per address; `conversion: { event, windowHours } | null` names a native event schema (id or slug) and a window of 24 to 720 hours. Nobody is held out until both are set; a plan change does not arm the broadcast, and the caps count the whole audience. A transactional email answers `400 invalid_broadcast` ("Holdouts measure marketing sends. This broadcast's email is transactional."), and so does a collected event or a schema that is not a native event schema ("Fire the conversion as a native event with contactId; collected events cannot be measured yet."); a started send answers `409 broadcast_already_sending`. `measurement` on the broadcast is `{ holdout: { percent } | null, conversion: { eventSchemaId, windowHours } | null, frozenAt } | null`. A workspace Admin may set a default share in the app (`GET /me`'s `space.defaultHoldout`), which every new marketing broadcast starts with and which holds nobody out until its conversion is set.

`lift` answers `{ lift, planning }`. `lift` = `{ status: disabled|not_started|collecting|final|insufficient, conversion, windowStartsAt, windowEndsAt, arms: { treatment, holdout } | null, absoluteLift, relativeLift, pValue, method, frozenAt, summary }`, each arm `{ assigned, converted, rate, interval: { lower, upper } | null }` and each lift `{ estimate, lower, upper }`, as fractions (0.018 is 1.8 points), with 95% intervals (Wilson per arm, Newcombe for the difference, Katz for the ratio; Fisher's exact test when an expected count is below 5). Every recipient counts in its assigned group until its contact is erased (intention to treat). The window starts at the first accepted send and ends `windowHours` after the last. Only native events with a `contactId` count, and only when both `occurredAt` and the time maxclicks received them fall in the window. `collecting` is provisional; `final` is frozen and never changes, even after an erasure; `insufficient` has counts without intervals. **Report `summary`, which never claims a lift whose interval includes zero.** `planning` = `{ audienceCount, expectedHoldout, minimumDetectableEffect, baselineRate }` while the broadcast has a holdout and has not started, null afterwards.

`audience` on input is `{ "type": "all" }` or `{ "type": "segment", "segmentId": "<id>" }`. A `custom filter` audience can be read back but **cannot be set over the API**: it is authored in the app so a human reviews the generated condition before it drives a mass send.

`send` without a body sends now. Supply `scheduledFor` to schedule it. Check progress separately after acceptance.

Daily caps apply when scheduling and again at send time. Check the remaining send and AI budget. After a cap refusal, wait for the reset at 00:00 UTC or ask an Admin to change the limit.

Use `stop` to cancel a scheduled broadcast or stop further sending. Sent email cannot be recalled. Send again only on explicit instruction. Resolve quality holds in the app.

`listRuns` gives one reduced run record per recipient contact: `{ id, contactId, erased, contactEmail, status, failureReason, email }`, where `email` is a summary with the email `id` to read in full with `emails.get`. A person retries failed recipients in the app ("Retry recipients"); no API operation does, so report them to the user. `metrics` returns aggregated send/open/click/bounce counts, with `email` omitted entirely when the broadcast has no content yet. See the `maxclicks-broadcasts` skill.

## 12. Templates (10)

| Op | CLI | SDK | HTTP | Perm |
| --- | --- | --- | --- | --- |
| List | `maxclicks templates list [--all]` | `templates.list({ limit, offset })` | `GET /templates` | read |
| Create | `maxclicks templates create --data '<json>' [--body-file <f> --subject <s>]` | `templates.create(params)` | `POST /templates` (201, Idem) | write |
| Get | `maxclicks templates get <id>` | `templates.get(id)` | `GET /templates/{id}` | read |
| Update | `maxclicks templates update <id> ... [--if-content-revision <rev>]` | `templates.update(id, params)` | `PATCH /templates/{id}` (Idem) | write |
| Delete | `maxclicks templates delete <id>` | `templates.delete(id)` | `DELETE /templates/{id}` | write |
| Preview | `maxclicks templates preview <id> --contact <id> [--samples '<json>'] [--judge]` | `templates.preview(id, { samples, judge? })` | `POST /templates/{id}/preview` | write |
| Send | `maxclicks templates send <templateId> --data '<json>'` | `templates.send(templateId, { data })` | `POST /templates/{templateId}/send` (Idem) | write |
| Generate | `maxclicks templates generate --requirements '<text>' [--template <id>] [--wait]` | `templates.generate(params)`, `templates.generateAndWait(params, options)` | `POST /template-generations` (202, Idem, ai bucket) | write |
| Get generation | `maxclicks templates generation get <id>` | `templates.getGeneration(id)` | `GET /template-generations/{id}` | read |
| Cancel generation | `maxclicks templates generation cancel <id>` | `templates.cancelGeneration(id)` | `POST /template-generations/{id}/cancel` | write |

`Template` = `{ id, createdAt, updatedAt, name, description, transactional, contentFormat: mjml|html|null, contentEditor: rich|raw|null, content: { subject, body } | null, from, recipientDataPath, expectedDataRepresentation, communicationTopicId, contentRevision, readiness: { sendable, issues }, secondaryRecipients: { cc, bcc, replyTo } | null }`. `from` is either `{ type: "domain", domainId, code, name? }` or `{ type: "sender", senderId }`. `recipientDataPath` is an array of property-key segments pointing at the contact or email address inside the payload. Whether a message is transactional and which topic it belongs to are properties of the template, not of the send call: you cannot override them at send time. `secondaryRecipients` are the addresses a member set: read here, written only by a member in the app.

**Create** takes `{ name?, description?, transactional, communicationTopicId?, from?, content: { bodyFormat: mjml|html, subject, body }, expectedDataRepresentation, recipientDataPath, attributeExpansions?, sampleData?, aiModel?, aiThinking?, brandKitId? }`. Everything is checked before anything is written: invalid content answers `400 invalid_content` (raw `mjml` or `html` only; the rich editor is the app's), another invalid field `400 invalid_template`, an id outside the workspace `404`. After the write the email renders once with its sample data; a failed sample render still answers `201` with `readiness.sendable: false` and its issue. `transactional`: Only for messages the recipient needs whatever their consent (a receipt, a password reset). A transactional email reaches contacts who unsubscribed or complained and suppressed addresses, erasure stops included; only bounces stop it. Whoever writes the content sets it. `sampleData` must be made up, never a real person's: it is not erased with a contact, so a contact's address answers `400 sample_data_not_synthetic`. Without it the sample is generated (an AI call in the `ai` bucket).

**Update** takes the same fields, all optional, plus `ifContentRevision` and `convertRichToRaw`. A change to anything `contentRevision` covers (content, transactional, topic, sender, data, recipient path, expansions, brand kit, AI settings; a brand or kit edit changes it too) needs `ifContentRevision`; a stale one answers `409 template_changed` and writes nothing: read again and retry. Raw content over a rich-editor email answers `409 rich_content_conversion_required` unless `convertRichToRaw: true`, which cannot be undone. Edits are live, with no draft: the next send uses the saved content. **Delete** removes a template never sent (`409 template_already_sent` otherwise).

**Preview.** Supply one to three samples and optional `judge`. Use a preview to check rendered content, eligibility and cost before sending. A preview writes nothing and cannot prove delivery.

**Generate** (`POST /template-generations`) takes `{ templateId?: string|null, requirements (text, 1 to 8,000 characters), expectations?, model? }` and answers `202` with the queued generation: `{ id, status: queued|running|completed|failed|interrupted|cancelled, templateId, report, readiness, preview: { subject, previewText, thumbnailUrl } | null, placeholderImages, warnings: [{ code, message }], createdAt, startedAt, finishedAt, error }`. The template specialist designs the email, renders it with made-up sample data, checks it and iterates; with `templateId` it refines that template in place, a live edit like `update`. Poll `GET /template-generations/{id}` until the status is final (`readiness` and `preview` are read from the template as it is now). No person is asked: the report lists what the requirements left open. It reads no record values and fetches no URL from the requirements. It uses the workspace's credits (never the dry-run allowance) and counts toward the key's AI spend cap; a workspace runs two at a time (`409 template_generation_limit`), and one passing its 15-minute deadline reads `interrupted`, keeping its partial template. One whose sample data fails three times in a row stops trying and reads `completed` with the template it saved; `warnings` then holds `template_sample_data_missing` (read live, so it clears once the template has sample data): add made-up `sampleData` with `PATCH /templates/{id}` or start a new generation. `POST /template-generations/{id}/cancel` stops a queued one at once and a running one at its next step (`409 template_generation_finished` once final). Generations are kept 30 days. Preview the result before any send.

`send` body is `{ "data": { ... } }`, keyed by the template's `expectedDataRepresentation` properties. Minimal identifiers suffice for record properties (`{ "contact": { "email": "ada@example.com" } }`); the platform finds-or-creates the record, reads it back, then renders. **That upsert is a real side effect:** sending a template with extra fields on a contact updates that contact.

The send returns `{ emailId, status, error }` with any warnings alongside `data`. `sent` means provider acceptance, not inbox delivery. HTTP 200 `failed` can represent refusal, cancellation or an unknown provider outcome: it does not prove non-delivery or make another send safe. Preserve `emailId` and the original operation key, and reconcile before any replacement send: `emails.get` reads what has happened to that email since (section 16). A template with no email channel can return null fields. Pre-send validation and eligibility failures throw as real HTTP errors instead: `email_limit_reached` (402), `sending_paused` (409), `domain_ramp_limit` (429), `render_failure_budget_exhausted` (429, only under a flat render price: the workspace's failed renders reached today's ceiling; the same key sends after the next 00:00 UTC), `domain_not_verified` / `marketing_requires_contact` / `recipient_not_subscribed` / `recipient_suppressed` (422), `template_not_sendable` / `invalid_data` / `consent_source_required` (400).

Contact data follows the record rules: a contact the send creates without `subscriptions` is unsubscribed, so a marketing template to a new address answers `422 recipient_not_subscribed` while a transactional one sends. Data that subscribes without `consent.source` answers `400 consent_source_required` and creates neither the contact nor an email. A send refused before rendering is final for its `Idempotency-Key`: retrying that key answers `422 template_send_failed`, so correct the input and use a new key.

Claim checks still apply. A critical claim returns `template_send_unsupported_claim`. Inspect `error.issues` and fix the template. A noncritical flag allows sending.

Each new send identity counts its envelope recipients (the contact plus every CC and BCC copy) toward the key's daily send cap, and its rendering toward the AI spend cap; a retry of an admitted identity counts nothing again. Over a cap it answers `429 api_key_send_cap_reached` or `api_key_ai_spend_cap_reached` (SMTP: `451`), and the same key and input send after the reset or a raise.

The Node SDK returns that body, and the CLI prints it with `templateId` and the `idempotencyKey` it used, exiting 1 on `failed`. The PHP and Ruby previews return void.

For the content language itself (Adaptyle manifests, prompt tags, hidden blocks, Liquid, MJML vs HTML) see the `maxclicks-adaptyle` skill.

## 13. Webhooks, outgoing (6)

| Op | CLI | SDK | HTTP | Perm |
| --- | --- | --- | --- | --- |
| List | `maxclicks webhooks list [--all]` | `webhooks.list({ limit, offset })` | `GET /webhooks` | read |
| Create | `maxclicks webhooks create --data '<json>'` | `webhooks.create(params)` | `POST /webhooks` (201, Idem required) | write (**AI** iff `custom filter`) |
| Get | `maxclicks webhooks get <id>` | `webhooks.get(id)` | `GET /webhooks/{id}` | read |
| Update | `maxclicks webhooks update <id> --data '<json>'` | `webhooks.update(id, params)` | `PATCH /webhooks/{id}` | write (**AI** iff regenerating a `custom filter`) |
| Delete | `maxclicks webhooks delete <id>` | `webhooks.delete(id)` | `DELETE /webhooks/{id}` | write |
| Rotate secret | `maxclicks webhooks rotate-secret <id>` | `webhooks.rotateSecret(id)` | `POST /webhooks/{id}/rotate-secret` | write |

Create params: `{ url, trigger, schemaId?, emailEventTypes?, condition? }`.

- `trigger` is one of `contact upserted`, `contact deleted`, `object upserted`, `object deleted`, `event fired`, `email event`.
- `schemaId` (an id or slug) is required for every trigger **except** `email event`.
- `emailEventTypes` is required, non-empty, and only used when `trigger` is `email event`. Values: `scheduled`, `sending failed`, `sent`, `rejected`, `unsubscribed`, `bounced`, `complained`, `delivered`, `opened`, `clicked`, `delivery delayed`.
- `condition` is `{ type: "none" }`, `{ type: "segment", segmentId }`, or `{ type: "custom filter", requirements }`. The last one is a natural-language filter generated server-side (AI bucket, credits checked first); see `references/requirements.md`.

`update` accepts `url`, `emailEventTypes`, `condition` and `status` (`live` or `paused`), at least one. Trigger and schema are **not** updatable (`400 webhook_immutable_field`).

Activating a webhook immediately allows workspace data to be sent to its URL. Check the destination and filter first. Reuse the same Idempotency-Key for retries. Save the signing secret on create or rotate.

On read a webhook is `{ id, createdAt, updatedAt, url, trigger, emailEventTypes, schemaId, condition, status, totalCalls, failedCalls, failedCallsInARow, lastCalledAt, lastCallErrorMessage, integrationVendorName }`. `status` is `live` / `paused` / `circuit breaker` (the platform trips the breaker after repeated failures). A custom filter reduces on read to `{ type: "custom filter", description }`; the generated check expression is never returned.

`signatureVerificationSecret` is returned on create and rotate-secret, including idempotent replay of those responses; normal get/list never returns it. Save it securely, protect replay bodies, and remember rotating invalidates the old secret instantly. A non-null `integrationVendorName` means the webhook is integration-owned and cannot be updated, deleted, or rotated (`403 webhook_integration_owned`).

## 14. Workflows (20)

| Op | CLI | SDK | HTTP | Perm |
| --- | --- | --- | --- | --- |
| List | `maxclicks workflows list [--all]` | `workflows.list({ limit, offset })` | `GET /workflows` | read |
| Create | `maxclicks workflows create --name <name>` | `workflows.create({ name, description? })` | `POST /workflows` (201, Idem) | write |
| Get | `maxclicks workflows get <id>` | `workflows.get(id)` | `GET /workflows/{id}` | read |
| Delete | `maxclicks workflows delete <id>` | `workflows.delete(id)` | `DELETE /workflows/{id}` | write |
| Get draft | `maxclicks workflows get-draft <id>` | `workflows.getDraft(id)` | `GET /workflows/{id}/draft` | read |
| Add step | `maxclicks workflows add-step <id> --type <type> [--from-step <id> --slot <key>]` | `workflows.createStep(id, { type, incomingLink? })` | `POST /workflows/{id}/steps` (201, Idem) | write |
| Delete step | `maxclicks workflows delete-step <id> <stepId>` | `workflows.deleteStep(id, stepId)` | `DELETE /workflows/{id}/steps/{stepId}` | write |
| Refine step | `maxclicks workflows refine-step <id> <stepId> --requirements <text>` | `workflows.refineStep(id, stepId, { requirements, expectations? })` | `POST /workflows/{id}/steps/{stepId}/refine` | write (**AI**) |
| Link | `maxclicks workflows link <id> --from-step <id> --slot <key> --to-step <id>` | `workflows.createLink(id, { fromStepId, slotKey, toStepId })` | `POST /workflows/{id}/links` (201, Idem) | write |
| Unlink | `maxclicks workflows unlink <id> <linkId>` | `workflows.deleteLink(id, linkId)` | `DELETE /workflows/{id}/links/{linkId}` | write |
| Get step email | `maxclicks workflows get-step-email <id> <stepId>` | `workflows.getStepEmail(id, stepId)` | `GET /workflows/{id}/steps/{stepId}/email` | read |
| Update step email | `maxclicks workflows update-step-email <id> <stepId> ...` | `workflows.updateStepEmail(id, stepId, params)` | `PATCH /workflows/{id}/steps/{stepId}/email` (Idem) | write |
| Preview step email | `maxclicks workflows preview-step-email <id> <stepId> --contact <id>` | `workflows.previewStepEmail(id, stepId, { samples, judge? })` | `POST /workflows/{id}/steps/{stepId}/email/preview` | write |
| Publish | `maxclicks workflows publish <id>` | `workflows.publish(id)` | `POST /workflows/{id}/publish` (Idem required) | write |
| Trigger | `maxclicks workflows trigger <reference> --data '<json>'` | `workflows.trigger(reference, body)` | `POST /workflows/{workflowStepReference}` (Idem) | write |
| Pause | `maxclicks workflows pause <id>` | `workflows.pause(id)` | `POST /workflows/{id}/pause` | write |
| Unpause | `maxclicks workflows unpause <id>` | `workflows.unpause(id)` | `POST /workflows/{id}/unpause` (Idem required) | write |
| List runs | `maxclicks workflows runs <id> [--all]` | `workflows.listRuns(id, { limit, offset })` | `GET /workflows/{id}/runs` | read |
| Get run | `maxclicks workflows get-run <id> <runId> [--history-before <index>]` | `workflows.getRun(id, runId, { historyBefore })` | `GET /workflows/{id}/runs/{runId}` | read |
| Lift | `maxclicks workflows lift <id> [--version-id <v>]` | `workflows.getLift(id, { versionId? })` | `GET /workflows/{id}/lift` | read |

**Drafting.** A workflow is drafted one step at a time: `create` an empty draft, `createStep` with a type (and `incomingLink: { stepId, slotKey }` to link it from a slot), `createLink` to connect a slot to a step, `refineStep` to configure a step from plain-language `requirements`, and `updateStepEmail` to write a send-email step's email from raw content (its first write needs `transactional` and `content`; later content changes need `ifContentRevision`). `getDraft` answers `{ id, name, description, paused, isDirty, publishedVersion, steps: [{ id, type, label, requirements, descriptionMarkdown, slots: [{ key, label }], hasEmail, reference, holdout, conversion }], links: [{ id, fromStepId, slotKey, toStepId }], issues }`; generated expressions are never returned. A step of a published version answers `409 workflow_draft_required`; a missing step, slot or link answers `404 workflow_step_not_found`, `workflow_slot_not_found` or `workflow_link_not_found`. A refinement takes up to a minute, asks no person (its `report` says what is missing) and lists in `refusals` what it was not allowed to do, writing none of it: it never adds a CC or BCC address (`secondary_recipients_not_allowed`) and never turns a rich-editor email into raw content (`rich_content_conversion_required`). Past its time limit it answers `409 agent_run_time_limit`, keeping the work saved so far. Building a whole workflow from one description is done with maxinja in the app.

**Step holdouts.** A send-email step's `refineStep` requirements can set a holdout (`holdout: { percent }`, 1 to 50) and the conversion to measure (`conversion: { eventSchemaId, windowHours }`, a native event schema and 24 to 720 hours), which `getDraft` shows on the step (null on other steps), never with its seed. A collected event is refused, and a transactional template or a recipient that is not a contact is a publish error. Each contact lands in one group at its first entry to the published step and keeps it when it enters again; a held-out contact continues the journey without the email, rendering, charge or email-event continuation. `getLift` (`GET /workflows/{id}/lift`, optional `versionId`) answers `{ workflowId, versionId, steps: [{ stepId, label, lift }] }` for each send step of the version with a plan, at most 50, each `lift` shaped as a broadcast's. Each contact's window starts when it reached the step; only closed windows count, the numbers are read live and never frozen, and the status is `not_started` until a contact reaches the step, then `collecting` while the version is published or a window is open. `404 workflow_not_found`, and `404 workflow_version_not_found` for a `versionId` that is not a version of the workflow.

**Publish.** Publishing activates the new version and resumes a paused workflow. Validate the draft, check unresolved issues and publish only when requested. Requires Idempotency-Key. Check for workflow_invalid and workflow_not_dirty.

`Workflow` = `{ id, createdAt, updatedAt, name, description, paused, isDirty, published }` (`isDirty` means it has unpublished changes). `WorkflowRun` includes status, version, failure reason and a bounded `stepHistory` window (at most 100 rows). Each history row has an `index`, an `emailId`, the email a send-email step created there (null for other steps), to read with `emails.get`, and a `warning`, a fixed sentence when the step completed but left something undone (an upsert step of a run that a key, a connected app or an integration started says how many contacts it did not subscribe, because such a run subscribes a contact only with a consent object mapped from its trigger); `stepCount`, parent-run fields and `nextHistoryBeforeIndex` provide additional context. Pass the non-null cursor as `history_before` to GET run to inspect older history. A failed run can have a null `failureReason` in a window that omits the failed step. The Node client passes it as `workflows.getRun(id, runId, { historyBefore })`, the CLI as `--history-before <index>` and the MCP tool as `historyBefore`.

`trigger`'s path segment is the **incoming-webhook step's `workflowStepReference`**, not a workflow id. The body is arbitrary JSON validated server-side against that step's configured JSON schema, and the response `data` is an empty object. It needs `write` permission (the run it starts can send email, spend credits, call AI, mutate records, and issue outbound HTTP requests) and it supports `Idempotency-Key`, which is the right way to make a retried external webhook delivery safe.

Trigger failures use the standard JSON error envelope. `404 workflow_step_not_found` covers a missing, duplicate, unpublished *or paused-workflow* step indistinguishably. `400 invalid_request_body` means the body failed the step's JSON schema.

Resuming releases held deliveries and starts new runs. Never resume from a request to inspect or edit a workflow.

## 15. Forms (2, unauthenticated REST; SDK wrappers)

| Op | SDK | HTTP |
| --- | --- | --- |
| Submit | `forms.submit(formId, { contact, emailMarketingConsent?, captchaToken? })` | `POST /forms/{formId}/submit` |
| Confirm double opt-in | `forms.confirmDoubleOptIn(formId, token)` | `GET /forms/{formId}/confirm/{token}` (302) |

Public: the tenant is derived from the form, not from an API key. `submit` validates required fields, CAPTCHA and consent, then either upserts the contact (`{ contactId }`) or, on a double opt-in form when the visitor opted in to email, stores a pending record and emails a confirmation link (`{ status: "verification_pending" }`). A declined-consent submission always takes the direct path even on a double opt-in form. Rate limits: 10/60s per IP and 120/60s per form, both failing open, plus a separate per-recipient cap on confirmation emails.

`confirmDoubleOptIn` is a browser navigation target: it always redirects (302) to the hosted result page, including on every failure path (missing token, expired token, unpublished form), so there is no JSON error to parse. Rarely needed from an agent.

## 16. Emails (4)

| Op | CLI | SDK | HTTP | Perm |
| --- | --- | --- | --- | --- |
| Get outcome | `maxclicks emails get <emailId>` | `emails.get(emailId)` | `GET /emails/{emailId}` | read |
| List outcomes | `maxclicks emails list [filters] [--cursor <c>] [--all]` | `emails.list({ ...filters, cursor, limit })` (a `CursorPage`) | `GET /emails` | read |
| Timeline | `maxclicks emails list-events <emailId>` | `emails.listEvents(emailId)` | `GET /emails/{emailId}/events` | read |
| One-click unsubscribe | none (unauthenticated) | `emails.unsubscribeOneClick(emailId)` | `POST /emails/{emailId}/unsubscribe` (302) | none |

`EmailOutcome` = `{ id, createdAt, origin: { type: broadcast|template|workflow step|test, id, name, stepId, runId }, contactId, recipient, transactional, communicationTopicId, scheduledFor, status, dispatch: { decision: accepted|refused|pending|unknown, checkedAt, failure: { code, message } | null }, provider: { messageId, acceptedAt, sentAt }, delivery: { deliveredAt, delayed, bounce: { type, subType, at, statusCode } | null, complaint: { at, feedbackType } | null }, engagement: { opens: { count, firstAt, machineProne: true }, clicks: { count, firstAt, links: [{ host, path, count }] }, unsubscribedAt }, attempts: [{ status, errorCode, startedAt, settledAt }] }`. `status` is `pending`, `unconfirmed`, `failed`, `sent`, `rejected`, `bounced`, `complained`, `delivered`, `opened`, `clicked` or `delayed`, a summary rather than the latest event; `sent` is provider acceptance and `delivered` delivery feedback, neither proves inbox placement, and `unconfirmed` must be reconciled before any resend. A failure `code` is stable (`recipient_suppressed`, `consent_missing`, `sender_domain_unverified`, `provider_rejected`, `outcome_unknown`, `render_failed`, `quota_exhausted`, `content_expired`, `envelope_changed`, `send_stopped`, `superseded`, more later) with one fixed message; a `pending` email may carry the reason it waits (`quota_exhausted`, `content_expired`). `statusCode` is an enhanced status code such as `5.1.1`, or null. Opens are always `machineProne` (mail privacy proxies open mail), and clicks are not filtered for security scanners.

The reads never return the subject, the body, provider text (diagnostic codes, SMTP responses), a recipient's IP address or user agent, or a link's query string; content is read in the app. `emails.list` filters by `contactId`, `recipient`, `originType` with `originId` (the broadcast, template or workflow, not a run), `status` (repeatable) and `createdAfter`/`createdBefore`; it is newest first and cursor-only, `limit` up to 200. `listEvents` returns at most 200 events oldest first, each `{ type: attempt|delivery|delay|bounce|complaint|open|click|unsubscribe, at, link: { host, path } | null, bounceType, statusCode, attempt: { status, errorCode } | null }`. `404 email_not_found` covers a missing id, another workspace's email, an erased email, an email whose contact, campaign or workspace is being deleted, and an email sent to an address that carries an erasure stop: the list leaves those out and a `recipient` filter for such an address returns an empty page.

The one-click unsubscribe is the RFC 8058 target, form-encoded with `List-Unsubscribe=One-Click`. It unsubscribes the linked contact from a topic or the whole email channel, then redirects to the hosted result page. No rate limit at all.

## 17. API keys (5, admin key)

| Op | CLI | SDK | HTTP | Perm |
| --- | --- | --- | --- | --- |
| List | `maxclicks keys list [--all]` | `apiKeys.list({ limit, offset })` | `GET /api-keys` | admin |
| Create | `maxclicks keys create [--name] [--scopes] [--expires-at]` | `apiKeys.create(params, { idempotencyKey? })` | `POST /api-keys` (201) | admin |
| Get | `maxclicks keys get <id>` | `apiKeys.get(id)` | `GET /api-keys/{id}` | admin |
| Narrow | `maxclicks keys update <id> [--scopes] [--expires-at] [--daily-ai-spend-cap] [--daily-send-cap]` | `apiKeys.update(id, params)` | `PATCH /api-keys/{id}` | admin |
| Revoke | `maxclicks keys revoke <id>` | `apiKeys.revoke(id)` | `DELETE /api-keys/{id}` | admin, or the key itself |

`ApiKey` = `{ id, name, kind: api key|connected app, owner: { userId, label }, scopes, expiresAt, lastUsedAt, createdAt, createdViaApiKeyId, client: { id, name, host, verified } | null, limits: { dailyAiSpendCapCredits, dailySendCap, sharedWithApiKeyId }, usage: { aiSpendUsedTodayCredits, sendsUsedToday, resetsAt } }`; a secret is never returned here. `create` mints a key for the calling key's owner, never wider (scopes within the calling key's, `read` included) and never longer-lived (no later than its expiry, at most 90 days ahead when it has none), and returns the plaintext once in `key` with `keyShownOnce: false`, under `Cache-Control: no-store`. An OAuth connection gets `403 api_key_creation_not_allowed`, and a wider request `409 api_key_widening_requires_app`. `update` only narrows: widening is an Admin's action in the app, confirmed with a passkey. `revoke` also revokes every key created from it. No MCP tool creates a key.

**Daily caps.** Every key and connected app has two caps, on by default: AI spend (10 credits a day) and sends (1,000 envelope recipients a day, each CC and BCC copy counted). They cover the AI the key's requests reserve, its template sends (SMTP included), the broadcasts it arms (admitted when they start, with their AI estimate; their renders count but a started send is never cut off), and the AI and sends of workflow runs its writes start, which wait for the reset rather than fail. Members, maxinja and integrations are not capped here. A key created by a key shares its root key's caps (`limits.sharedWithApiKeyId`), so minting keys never multiplies a budget. Over a cap a call answers `429 api_key_ai_spend_cap_reached` or `api_key_send_cap_reached` with `error.spendCap` and `Retry-After` until 00:00 UTC. `update` with `limits` only lowers a cap; raising one is an Admin's action in the app, confirmed with a passkey (`409 api_key_widening_requires_app`), and a key created by a key answers `409 api_key_limits_shared`. A new key never starts above the defaults. `GET /me` and the key rows report each key's caps and today's use.

## 19. Activity (2)

| Op | CLI | SDK | HTTP | Perm |
| --- | --- | --- | --- | --- |
| List | `maxclicks audit list [filters] [--all]` | `auditEntries.list({ ...filters, cursor, limit })` (a `CursorPage`) | `GET /audit-entries` | read |
| Get | `maxclicks audit get <id>` | `auditEntries.get(id)` | `GET /audit-entries/{id}` | read |

`AuditEntry` = `{ id, createdAt, surface, actor: { kind, label, userId, apiKeyId, oauthClientId, assistantExchangeId, integration, workflowRunId }, action, entity: { type, id, count }, summary, outcome: succeeded|refused|failed, requestId, reported: { client, agentSession, agentClient, tool } }`. Filters: `actorKind`, `apiKeyId` (`me` for the calling key), `assistantExchangeId`, `reportedAgentSession` (one agent session's calls), `entityType` with `entityId`, `requestId`, `action`, `from`, `to`; newest first, `limit` up to 100. Entries hold configuration names and counts, never record data or an IP address; a refusal's summary is its code; an API call is one `api.request` or `api.read` entry with its route pattern and status. Kept 400 days.

## 20. Status (1, unauthenticated)

| Op | CLI | SDK | HTTP | Perm |
| --- | --- | --- | --- | --- |
| Send status | `maxclicks status [--hours <n>]` | `status.getSends({ hours })` | `GET /status/sends` | none |

`{ generatedAt, windowHours, ratesOnly, lastAcceptedAt, hours: [{ hourStart, customer: { accepted, errored, deferred, errorRate, volumeBand, insufficientVolume } }], platform: { day, accepted, errored, errorRate } }`: every workspace's customer sends together, per hour, `hours` 1 to 72 (default 24). A send refused by policy (a suppressed recipient, for example) is not an error. While `ratesOnly`, counts are null and `volumeBand` is set; an hour with too few sending workspaces reads `insufficientVolume`. Cached for a minute; the page is `https://maxclicks.ai/status`.

## 21. Sending health (1, read-only)

| Op | CLI | SDK | HTTP | Perm |
| --- | --- | --- | --- | --- |
| Health | `maxclicks sending health` | `sending.getHealth()` | `GET /sending/health` | read |

`SendingHealth` = `{ last24Hours, last7Days, thresholds: { warn: { complaintRate, hardBounceRate }, pause: { sevenDayComplaintRate, sevenDayMinimumComplaints, sevenDayMinimumDelivered, dayComplaintRate, dayMinimumComplaints, sevenDayHardBounceRate, sevenDayMinimumSent, broadcastBounceSpikeRate, broadcastBounceSpikeMinimumAccepted } }, remainingComplaintBudget, openHolds, providerSendingEnabled, domains: [{ id, name, ramp }] }`; each window is `{ sent, delivered, hardBounces, complaints, complaintRate, hardBounceRate }`. **Every rate and threshold is a fraction** (0.0008 is 0.08%): the complaint rate is complaints over delivered, the hard-bounce rate permanent bounces over sent. Complaints come from the providers' feedback loops, which do not include Gmail. A hold is `{ id, kind: complaint_rate|bounce_rate|broadcast_bounce_spike|provider_disabled, domainId, reason, evidence, openedAt, providerReenabledAt }`.

**Holds.** The pause thresholds: a 7-day complaint rate of 0.08% with at least 2 complaints and 2,000 delivered, a 24-hour complaint rate of 0.3% with at least 2 complaints, a 7-day hard-bounce rate of 4% with at least 500 sent, or one broadcast past 5% hard bounces after 200 accepted; and the provider disabling the workspace. While a hold is open every broadcast pauses (`pausedFor: reputation`) without failing a recipient, whatever its email's `transactional` flag; a marketing template send answers `409 sending_paused` with the reason and reserves nothing; a transactional template send or workflow send step continues, except under `provider_disabled`; a marketing workflow send step waits for the release. A held email reads `pending`. Only a workspace Admin releases a hold, in the app under Settings > Sending health, with a typed acknowledgment; no API call, CLI command or MCP tool does, because releasing a hold placed for a person's judgment stays a person's decision. The same template send key then sends.

**Ramps.** The ramp belongs to the domain's registrable domain (`example.com` for `mail.example.com`), shared by every subdomain in every workspace: its stage is its least advanced domain's, a newly verified domain joins at it, and it advances only while no workspace of it had a hold open or released that day. `capToday` and `remainingToday` are the shared limit and what is left of it; `usedLast24Hours` is this workspace's own use, and no read names another workspace. From its first verification a domain sends to a growing number of recipients each rolling 24 hours (200 on the first day, then 500, 1,000, 2,000, 5,000, 10,000, 20,000 and 50,000), one stage a day while the workspace has no hold and stays under the warning rates, then uncapped. A broadcast past today's limit waits until `rampWaitUntil`; a marketing template send answers `429 domain_ramp_limit` with `Retry-After` (retry with the same key then); a transactional template send or workflow step counts but is never refused. A release restarts each ramped domain one stage lower.

## 22. Setup (1)

| Op | CLI | SDK | HTTP | Perm |
| --- | --- | --- | --- | --- |
| Status | `maxclicks setup status` | `setup.get()` | `GET /setup` | read |

`SetupStatus` includes the checklist, readyToSend and nextStep.

A person creates the workspace and authorizes the connection. Use setup status to check the verified domain, sender and topic. Follow nextStep and check readyToSend before sending.

## 23. Pricing (1)

| Op | CLI | SDK | HTTP | Perm |
| --- | --- | --- | --- | --- |
| Get | `maxclicks pricing` | `pricing.get()` | `GET /pricing` | read |

`Pricing` = `{ pricingMode: flat|cost plus, costMultiplier, plan: { monthlyPrice, includedContacts, includedMonthlyEmails }, contactPacks: { monthlyPrice, contactsPerPack }, emailOverage: { pricePerThousand, quoteUnit }, renders: { rateCardVersion, quoteUnit, includes, tiers: [{ tier: standard|premium, models, bands: [{ band: compact|large, maximumAuthoredBodyBytes, pricePerThousand }] }] } }`, in credits (one credit is one unit of the workspace's currency). Only contacts are billed; contacts past the plan's come in packs. While `pricingMode` is `cost plus` every `pricePerThousand` is null and each AI generation is billed at its cost times `costMultiplier`. Under `flat` each accepted render is charged once at its tier and band's price, frozen when the send is prepared, corrections and judgments included; a failed render is not charged, and a body larger than the large band is billed cost plus. Under a flat price the platform's cost of failed renders counts against the key's daily AI spend cap and a per-workspace daily ceiling: past it a template send answers `429 render_failure_budget_exhausted` with `Retry-After` at the next 00:00 UTC (the same key sends after it). **API and MCP calls carry no per-call fee;** you pay for what they do (renders, previews, sends), within your keys' daily caps (section 17).

## Raw escape hatch

`maxclicks api <METHOD> <path> [--data '<json>']` sends an authenticated request to any path and returns `{ status, body }`. Use it for the three public endpoints the CLI does not wrap, or when you need the full response body of a command whose CLI wrapper summarizes it. It sends only `Authorization`, `Accept`, `Content-Type` and `X-Maxclicks-Client`, so it cannot carry an `Idempotency-Key`.

Only call verified routes from the matching contract. For public form/email requests and custom headers, direct HTTP gives precise control; the CLI raw helper always sends its configured Authorization header.
