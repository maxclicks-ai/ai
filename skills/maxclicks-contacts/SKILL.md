---
name: maxclicks-contacts
description: Create, import, update, filter, look up, or delete contacts, customers, users, or business objects (records) in maxclicks, and erase a person by email for a privacy (GDPR) request. Use for CRM/contact-list operations against the maxclicks API, CLI, SDKs, or MCP server.
---

# Managing contacts and objects in maxclicks

**Coverage:** read the `maxclicks` entry skill for current REST coverage and client limits.

Builds on the **maxclicks** skill (auth, tool choice, and the schema-based data model). Read that first if you have not. This skill covers the concrete record operations: discover, upsert/create, list with filters and cursors, look up by email, get/update/delete, bulk loading, reading a contact audit trail, and erasing a person by email.

Contacts and objects are both **records** under a schema. Contacts (a contact schema) can receive email; objects (an object schema) are any other business entity (products, companies). Everything below applies to both, except the audit trail, which is contacts only.

## Step 1: Discover the schema and its attributes (always first)

The schema is the contract every record write is validated against. Read it first: **undefined attribute keys on a record write are silently dropped** (returned as a `warnings` entry, not an error), so learn the real keys before writing.

```bash
maxclicks whoami                          # confirm the bound space
maxclicks schemas list --type contact     # find the contact schema slug, e.g. "students"
maxclicks attributes list students        # the exact custom keys you may set
```

Only set keys that appear in `attributes list` plus the base fields below. If a key you need does not exist, confirm the design with the user and add it over the API, under the same rules as the app:

```bash
maxclicks attributes create students --data '{"key":"plan","label":"Plan","definition":{"type":"string","nullable":true}}'
maxclicks schemas create --data '{"type":"object","name":"Order","namePlural":"Orders","slug":"orders","attributes":[{"key":"total","label":"Total","definition":{"type":"decimal","nullable":true}}]}'
```

A required (not nullable) attribute on a schema that already has records answers `409 setup_change_unsupported`: add it as nullable. A key and a slug never change, so choose them with care. Before changing or deleting an attribute, run `maxclicks attributes usages <schema> <key>`: a conversion or a deletion of an attribute in use answers `409 entity_in_use` with one line per use. A schema is deleted only in the app.

## Step 2: Write a record (prefer upsert)

Records are **flat**: base fields and custom keys sit at the top level, with no `data`/`attributes` wrapper.

- Contact base fields: `email`, `firstName`, `lastName`, `fullName`, `avatarUrl`, `userId`, `phone`, `notes`, `tags: [...]`, `subscriptions: [...]`, `topicIds: [...]`, plus the write-only `consent: {...}`.
- Object base fields: `externalId`, `notes`, `tags: [...]`.

`subscriptions` (channels, today only `email`) and `topicIds` are both writable on a record write. A contact created without `subscriptions` is unsubscribed, and the response warns how to subscribe it. Adding `email` to `subscriptions`, on create or update, requires `consent` with a `source` saying where and how the person agreed, or the write fails with `400 consent_source_required` and writes nothing; removing a channel needs no consent. Send only consent the person actually gave. `consent` is write-only: it is recorded with the request id in the contact's audit trail, and reads never return it. Its fields are bounded (`source` up to 200 characters, `text` 2,000, `url` 2,048, `userAgent` 512, `ipAddress` an IP literal, optional `capturedAt` and `optInLevel` of `single` or `double`), and an out-of-bounds field fails the write instead of being cut. `topicIds` is checked against the caller's own space: an id belonging to another space fails the whole write with `400 topic_not_found` rather than silently linking. Get the ids from `maxclicks topics list` (see the `maxclicks-topics` skill).

Prefer `upsert` (idempotent, create-or-update by identity) over `create` (fails with `identifier_conflict` (409) if the identity already exists).

```bash
# Create-or-update by identity (preferred)
maxclicks records upsert students --data '{"email":"ada@example.com","firstName":"Ada","plan":"premium","tags":["beta"]}'

# Object by externalId
maxclicks records upsert products --data '{"externalId":"sku_42","name":"Deluxe Widget"}'

# Subscribe a contact who opted in, with the evidence of that consent
maxclicks records upsert students --data '{"email":"ada@example.com","subscriptions":["email"],"consent":{"source":"newsletter signup form","optInLevel":"single"}}'

# Strict create (use only when you require insert-or-fail)
maxclicks records create students --data '{"email":"grace@example.com"}'

# Both create and upsert accept --idempotency-key for safe retries (replays the original record):
maxclicks records upsert students --data '{"email":"ada@example.com"}' --idempotency-key "signup-ada-2026-07-18"
```

The **identity cascade** decides which existing record an upsert matches:
- Contact: `id` > `userId` > `email` > `phone`.
- Object: `id` > `externalId`.

Conflicting identifier updates (e.g. setting an `email` another contact already holds) are **skipped and reported in `warnings`**, not failed. Always read the warnings on writes: the CLI prints the response `warnings` array, and the SDKs hand them to the client-level `onWarning` callback (see the loop below).

TypeScript SDK:

```ts
import { Maxclicks } from 'maxclicks'
const mc = new Maxclicks(process.env.MAXCLICKS_API_KEY!)

const attributes = await mc.attributes.list('students')  // discover first
const contact = await mc.records.upsert('students', {
  email: 'ada@example.com',
  firstName: 'Ada',
  plan: 'premium',
  tags: ['beta'],
})
```

## Step 3: List, get, update, delete

```bash
maxclicks records list students --all              # every record, walked by cursor (no 10,000 cap)
maxclicks records list students --tag vip --subscribed email --created-after 2026-11-01T00:00:00Z
maxclicks records get students <recordId>
maxclicks records update students <recordId> --data '{"notes":"VIP","phone":null}'   # null clears a field
maxclicks records delete students <recordId>
```

`update` targets a known record id and patches it; omit a key to leave it unchanged, send explicit `null` to clear a nullable field.

**Filters** narrow a list and combine with AND: `email`, `phone`, `userId`, `tag` (all listed tags), `subscribed` (`email` or `none`) and the `createdAfter`, `createdBefore`, `updatedAfter`, `updatedBefore` ranges on a contact schema; `externalId`, `tag` and the ranges on an object schema. They are fixed fields, not a query language: a custom attribute is filtered with a segment (`maxclicks-segments`). An unknown filter is ignored with a warning, so read the warnings; a filter of the other record type (`email` on an object schema, `externalId` on a contact schema) answers `400 filter_not_supported` instead of returning every record.

**Paging.** Offset pages (`--limit`/`--offset`) stop at 10,000 records. Cursor paging has no cap and is stable while records are added: `--pagination cursor` starts it, `--cursor <nextCursor>` continues, and `--all` walks every page by cursor. In the Node SDK, `records.list(schema, { pagination: 'cursor' })` returns a `CursorPage` to iterate with `for await`; an offset page's `pagination.nextCursor` lets you switch to cursor paging from where you are. In MCP, `list_records` takes `pagination: "cursor"` and `cursor`.

## Look a person up by email

```bash
maxclicks contacts find-by-email ada@example.com    # every contact schema; writes nothing
```

`mc.contacts.findByEmail(email)` and the MCP tool `find_contacts_by_email` do the same. It returns the matching contacts of every contact schema (at most 50), each with its `schemaSlug`, and an empty list when nobody has the address. Never use an upsert to check whether a person exists: an upsert creates the contact it does not find.

## Deletion status

A record DELETE returns `{ operationId, status, canCancel, message }`, not a completed-erasure guarantee. It requires an `Idempotency-Key`; the CLI and the Node client generate one when you pass none, and the CLI prints it. Preserve the complete operation id and poll it until `completed`: `maxclicks records deletion-status <operationId>`, `mc.records.getDeletion(operationId)` or `GET /record-deletions/{operationId}`. `pending` means cleanup remains; `blocked` needs reconciliation. Incomplete operations return HTTP 202. While `canCancel` is true, before removal begins, the original requester can stop it with `maxclicks records cancel-deletion <operationId>` or `mc.records.cancelDeletion(operationId)`.

## Bulk loading

**Use batch upsert for a migration.** `maxclicks records batch-upsert <schema> --file contacts.json` (Node `records.batchUpsert`, MCP `upsert_records_batch`) upserts up to 500 records per request with the `upsert` matching rules, and the CLI and the SDK split a longer list into chunks under keys derived from one base key. Every record must name an identity (`id`, `userId`, `email` or `phone` for a contact; `id` or `externalId` for an object) or it fails alone with `identity_required`. One bad record never fails the batch: each result carries `status` (`created`, `updated`, `failed`, `unmatched`, `conflict`, `not_attempted`), the record `id`, warnings as `{ code, field }` and, when it was not written, a stable `code` with a fixed sentence, never the record itself. If a call fails or times out, run it again with the same `--idempotency-key` and the same file: completed chunks replay and nothing is written twice. Send the `not_attempted` records again under a new key. A record that leaves an AI auto-filled attribute empty without naming its record by `id` fails with `ai_autofill_requires_single_write`: supply the value or use `upsert`. Loaded contacts stay unsubscribed unless a row carries `subscriptions` with that person's `consent`. Batches are limited to 2 calls a second per key, and the sends of workflows the records start count toward the key's daily send cap.

Warnings on a single-record write are not attached to the returned record; register the SDK's `onWarning` callback to see them:

```ts
import { Maxclicks } from 'maxclicks'

const mc = new Maxclicks({
  apiKey: process.env.MAXCLICKS_API_KEY,
  onWarning: (warnings, context) => console.warn(context.path, warnings),
})

const rows = [
  { email: 'ada@example.com', firstName: 'Ada', plan: 'premium' },
  { email: 'grace@example.com', firstName: 'Grace', plan: 'free' },
]

for (const row of rows) {
  try {
    await mc.records.upsert('students', row)
  } catch (error) {
    console.error('failed', row.email, error)   // record failure and retry with the same logical-operation key
  }
}
```

```python
from maxclicks import Maxclicks
mc = Maxclicks()  # reads MAXCLICKS_API_KEY
for row in rows:
    mc.records.upsert("students", row)
```

```bash
jq -c '.[]' contacts.json | while read -r row; do
  maxclicks records upsert students --data "$row"
done
```

**For a real CSV bulk load, point the user at the app's import flow** (Settings, Schemas, Import). It takes the file directly, maps columns to attributes with the schema in front of the user, reports progress, and produces a per-row failure log to fix and re-upload. Driving a file that size through a per-record loop instead means no column mapping, no resumable progress, and one HTTP call per row. Once the import has run, everything in this skill reads and updates the resulting records normally.

## Read a contact's consent audit trail (contacts only)

```bash
maxclicks records audit-trail students <contactId> --all
maxclicks records audit-trail students <contactId> --channel email
```

Returns consent events (subscribed, unsubscribed, topic changes, suppressions) for legal compliance. A subscription change made over the API appears with actor type `api`, the API key id, and the `consent` sent with it, minus the IP address and user agent. Subscription, suppression and unsuppression entries also carry `context.requestId`, the request that made the change, and `context.actor`, who made it (`type` such as `member`, `api key`, `oauth connection`, `maxinja exchange`, `integration`, `workflow run` or `contact`, a `label`, and that kind's ids); a member whose only name is an email address is labelled `Member`. Older entries may lack them. Objects have no audit trail.

## Erase a person by email (privacy requests)

When someone asks to be erased, for example under the GDPR, erase them by email address with an Admin key:

```bash
maxclicks contacts erase ada@example.com --idempotency-key gdpr-request-4512
maxclicks records deletion-status <erasure.operation.operationId>     # poll until completed
```

```ts
const erasure = await mc.contacts.erase({ emails: ['ada@example.com'] }, { idempotencyKey: 'gdpr-request-4512' })
if (erasure.operation) await mc.records.getDeletion(erasure.operation.operationId)
```

The MCP tool is `erase_contacts_by_email`. What it does:

1. **Stops marketing first.** Each address gets an erasure stop: a `legal` suppression that stops every marketing email to it at once, also when no contact matched; a transactional email is stopped only by bounces, so send none to an erased address. It cannot be removed through the API, the MCP server or an integration (`403 suppression_reason_not_removable`); only a workspace Admin in the app can. Keep `suppress` at its default `true`.
2. **Deletes every contact with the address, in every contact schema**, through one record deletion: `erasure.operation` (null when nothing matched). Poll it like any record deletion; while `canCancel` is true the requester can cancel it, and once removal begins it cannot be undone.
3. **Hides the erased address from the email reads**, which answer its emails as not found.

Read `matched` (contacts per address), `suppressed` and `remaining.bareAddressEmailCount`, and tell the requester what the erasure does not cover: transactional emails sent to the address without a contact, and values inside event payloads.

- **Batch the addresses** (up to 100 per call). Each erasure pauses event intake while it drains; a second erasure meanwhile answers `409 deletion_in_progress`, so wait and retry.
- **More than 1,000 matching contacts** answer `413 erasure_too_large`: split the addresses.
- **Keep the key.** The same key with the same addresses answers the same operation again (`replayed: true`, without `matched`), so a retry after a timeout never erases twice. The CLI prints the key on success and on failure; the MCP tool returns it.

## Suppression list and batch operations

`maxclicks suppressions create`/`delete` (admin key) are already covered in the `maxclicks-email` skill. Listing and batch create/remove round out the group:

```bash
maxclicks suppressions list --all
maxclicks suppressions list --identifier ada@example.com     # the suppression(s) for one address
maxclicks suppressions batch-add --data '{"suppressions":[{"identifier":"a@example.com","reason":"manual"},{"identifier":"b@example.com","reason":"legal"}]}'
maxclicks suppressions batch-remove --data '{"ids":["supp_1","supp_2"]}'
```

There is no fetch-one-suppression call: `list --identifier <email>` is how you look a single address up. Both batch commands take 1 to 100 items, always respond `200` with per-item results (an already-suppressed identifier comes back as `exists`, not a failure), and accept `--idempotency-key`. Removal, single or batch, needs Write as well as Admin and removes only `manual` suppressions: any other reason fails its item with `403 suppression_reason_not_removable`, because a member lifts a `legal` suppression in the app, on the contact's page.

## Gotchas

- **Discover before you write.** Undefined attribute keys are dropped and surfaced only as a warning; the write otherwise "succeeds". Run `attributes list <schema>` first, and read the warnings on every write (CLI: the `warnings` array in the printed body; SDK: the `onWarning` callback).
- **Records are flat.** No `data`/`attributes`/`properties` wrapper. Custom keys sit beside base fields.
- **Add a missing attribute; never stuff it into `notes`.** `attributes create` adds one (nullable on a populated schema). Changing or deleting one in use is refused with `entity_in_use`; check `attributes usages` first. A schema is deleted only in the app.
- **`source` and `emailStatistics` are read-only.** The platform sets them (`source` is forced to `api` on every write through these endpoints). `subscriptions` and `topicIds`, by contrast, *are* writable, but subscribing to `email` needs `consent.source` (`400 consent_source_required` otherwise), and a contact created without `subscriptions` starts unsubscribed. A `topicIds` entry from another space fails the write with `400 topic_not_found`.
- **Bulk work goes through `records batch-upsert`**, 500 per request with stable keys; a user with a CSV can also use the app's import flow.
- **Read before you write, without writing.** Check whether a person exists with `contacts find-by-email`; narrow a list with its filters; walk a large schema by cursor rather than stopping at the 10,000 offset cap.
- **Erasure is irreversible and Admin-only.** It leaves an erasure stop that only an Admin in the app removes, and it does not reach bare-address transactional emails or event payloads.
- **Upsert merges by identity; conflicting identifier updates are skipped, not failed**, and reported in `warnings`. Prefer `upsert` over `create` for idempotent bulk loads.
- **`null` means clear.** In `update`/`upsert`, an explicit `null` clears a nullable field; omitting the key leaves it unchanged.
- **`schema` is a slug or an id.** Slugs (`students`, `products`) are the ergonomic choice.
