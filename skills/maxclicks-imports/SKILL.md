---
name: maxclicks-imports
description: Route a bulk load of contacts or objects into maxclicks. Use when asked to import a CSV, migrate a contact list, or backfill thousands of records. A file a person holds goes through the app's CSV importer; data already in your program goes through batch upsert, 500 records per request.
---

# Bulk-loading contacts and objects into maxclicks

**Coverage:** read the `maxclicks` entry skill for current REST coverage and client limits.

Builds on the `maxclicks` skill and `maxclicks-contacts` (read those first for the schema-based data model and the shape of a single record write).

**There are no import operations on the current Public API.** Do not invent `/imports`, CLI import commands or SDK methods. CSV import is an app workflow; a programmatic migration uses batch upsert instead (`POST /schemas/{schema}/records/batch`, 500 records per request).

So a bulk-load request splits two ways, and picking the right side is most of this skill's job.

## The user has a CSV file: route them to the app

Use the target schema's CSV import flow in the maxclicks app. Review its column mapping, sample headers and per-row failures there; do not guess a deep app URL.

Your job over the API is the preparation and the verification, not the load itself:

```bash
maxclicks whoami                          # confirm the bound space
maxclicks schemas list --type contact     # find the schema slug, e.g. "students"
maxclicks attributes list students        # the exact keys the CSV headers must match
```

Hand them that attribute list before they build the file: a header that matches no attribute is dropped silently on write, so a mismatched column turns into missing data rather than an error. Afterwards, confirm the load landed with `maxclicks records list students --all`.

## The data is already in your program: batch upsert

When the records come from a database query, another API, or a file you have already parsed, there is nothing to upload and nothing to route. Send them in batches: `records batch-upsert` upserts up to 500 records per request with the `upsert` matching rules, and the CLI and the Node SDK split any longer list into chunks under keys derived from one base key.

```bash
maxclicks records batch-upsert students --file students.json --idempotency-key migration-2026-11-students
# -> { idempotencyKey, chunks, summary: { created, updated, failed, unmatched, conflict, not_attempted }, results }
```

```ts
import { Maxclicks } from 'maxclicks'
const mc = new Maxclicks({ apiKey: process.env.MAXCLICKS_API_KEY })

const result = await mc.records.batchUpsert('students', rows, { idempotencyKey: 'migration-2026-11-students' })
const failed = result.results.filter(item => item.status === 'failed')
const notAttempted = result.results.filter(item => item.status === 'not_attempted').map(item => rows[item.index])
```

- **Every record names an identity** (`id`, `userId`, `email` or `phone` for a contact; `id` or `externalId` for an object). One without fails alone with `identity_required`, which is what keeps a re-send from creating duplicates.
- **One bad record never fails the batch.** Read every result: `failed` carries a stable `code` and a fixed sentence (never the submitted value), `conflict` means the record's identifiers belong to different records, and `unmatched` means its `id` matches no record.
- **Retry with the same key.** If a call fails or times out, run it again with the same base key and the same records: the chunks that completed replay their results and nothing is written twice. Records the server had no time for come back `not_attempted`: send those under a new key.
- **AI auto-fill needs single writes.** A record that leaves an AI auto-filled attribute empty without naming its record by `id` fails with `ai_autofill_requires_single_write`: supply the value, or write that record with `records upsert` and an idempotency key.

Limits that decide how fast a load runs:

- **2 batch requests per second, per API key** (the `recordBatch` bucket): 1,000 records a second at 500 per batch. Exceeding it returns `429` with a `Retry-After` header; the Node SDK and the CLI send chunks one at a time, and the SDK waits out a short `Retry-After`. Single writes share a separate bucket of 25 per second.
- **Each written record starts its workflows and webhooks** like a single write, and the sends of the runs a key's writes start count toward that key's daily send cap; runs over the cap wait for the reset. Warn the user before loading thousands of contacts into a schema a sending workflow watches.
- **Credits are checked per record** when a single write runs AI auto-fill, and running out fails that record with `402 insufficient_credits`. On a long load, treat a 402 as stop-and-report: the remaining rows will all fail the same way.

## Gotchas

- **Discover attributes before building either path.** Undefined keys on a record write are dropped and reported in `warnings`, not rejected, on the CSV path and the batch path alike.
- **Read the warnings on every write.** A conflicting identifier update (an `email` another contact already holds) is skipped and reported there (`identifier_update_skipped` on a batch item), not failed, so a load can finish "successfully" with records that did not take the value you sent.
- **Prefer `upsert` over `create` for a load.** `create` fails with `409 identifier_conflict` on anything already present, which makes a resumed run collapse.
- **A batch key is the batch's identity.** Reuse the same base key only for the same records in the same order; a changed body under it answers `422 idempotency_key_reused`. For a single `records upsert`, derive the key from the row's own identity so a retry replays that row.
- **Loaded contacts start unsubscribed.** A contact created without `subscriptions` cannot receive marketing email. Send `"subscriptions": ["email"]` with `"consent": { "source": ..., "capturedAt": ... }` only for people your own records show opted in, and never invent it; a row that subscribes without `consent.source` fails with `400 consent_source_required`.
- **Events are not imported.** Events are fired, never loaded or updated: use `maxclicks events fire-batch <schema>` for a backfill (see `maxclicks-events`).
