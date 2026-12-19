---
name: maxclicks-segments
description: Preview, create, update, list, count, inspect, or delete maxclicks segments, AI-generated contact filters defined by a natural-language prompt. Use for audience definitions and saved filters; preview a condition before you commit it.
---

# Building segments in maxclicks

**Coverage:** read the `maxclicks` entry skill for current REST coverage and client limits.

Builds on the `maxclicks` skill (read it first). A **segment** is a named, reusable contact filter scoped to one contact schema. You describe the filter in plain English; the server generates and stores a query/check expression from it, evaluated fresh on every read. This is the flagship natural-language domain, read `references/requirements.md` (in the `maxclicks` skill) before writing a `requirements` string.

## Step 1: Discover the contact schema

A segment always targets one contact schema. Find its slug first:

```bash
maxclicks whoami
maxclicks schemas list --type contact
maxclicks attributes list students     # know the real attribute keys before naming them in the prompt
```

## Step 2: Preview the condition, then commit it

```bash
maxclicks segments preview \
  --contact-schema students \
  --requirements "Contacts whose plan attribute equals premium, who have not opened any email in the last 30 days, and who are not already unsubscribed."
# -> { requirements, conditionDescriptionMarkdown, matchingCount, sampleContactIds, proposal }

maxclicks segments create \
  --name "Lapsed premium" \
  --contact-schema students \
  --proposal "<the proposal the preview printed>" \
  --description "Premium contacts going cold"
```

A preview is a **slow, billed AI call** (roughly 10-90s, rate-limited on the AI bucket, 10/min per key, counted toward the key's daily AI spend cap) that saves nothing. It returns `conditionDescriptionMarkdown` (a human-readable summary), the live `matchingCount` and up to 10 matching contact ids (read them with `records get`), never the generated code. Show the user the description and the count; if they look right, `create --proposal` commits exactly that condition with no second AI call. A proposal is opaque and lasts 30 minutes. `segments create --requirements '<text>'` still generates and saves in one call, without the preview.

Name real schema/attribute keys in the prompt (from Step 1) and state comparisons explicitly (thresholds, date windows, counts). See `references/requirements.md` for the full phrasing guide.

## Step 3: List, get, count, and preview matches

```bash
maxclicks segments list --all
maxclicks segments get seg_01hx...
maxclicks segments count seg_01hx...              # live matching count, recomputed on every call
maxclicks segments contacts seg_01hx... --all      # every matching contact, newest first, walked by cursor (100/page)
```

`count` and `contacts` are always live, computed at call time, not cached from creation. Use `count` to check size before wiring a segment into a broadcast or webhook; a segment with `matchingCount` from Step 2 can already be stale by the time you act on it.

## Step 4: Change a segment

```bash
# Rename it or change its description: always allowed, no AI call
maxclicks segments update seg_01hx... --name "Lapsed premium (60d)"

# Change its condition: preview it for this segment, show the user, then commit
maxclicks segments preview --segment-id seg_01hx... \
  --requirements "Contacts whose plan attribute equals premium, who have not opened any email in the last 60 days."
maxclicks segments update seg_01hx... --proposal "<the proposal the preview printed>"
```

A condition never changes while the segment is in use. When the segment is a broadcast's audience, a workflow step's segment or a webhook's condition, or another segment, attribute, broadcast, workflow step or webhook references it in an expression, a condition change answers **`409 segment_in_use`** with one line per use in `error.issues`; nothing changed. Then either remove the use, or create a new segment with the new condition and repoint what should use it (create first, so the space never lacks a working segment). A proposal previewed before the segment changed (a member edited it meanwhile) answers `409 segment_changed`: preview again. `--requirements` on `update` generates and commits in one call instead of the preview.

## Step 5: Delete

```bash
maxclicks segments delete seg_01hx...
```

Delete is blocked with **HTTP 409 `segment_in_use`** if the segment is referenced as a broadcast audience, a workflow trigger filter, a webhook condition, or by another generated expression (a segment can reference another segment). Read the error and remove or repoint the referencing entity first; the API will not cascade-delete those references for you. Integration-owned segments (non-null `integrationVendorName`) return `403 segment_integration_owned` on delete, only the owning integration can remove them.

## Using a segment elsewhere

Once created, reference the segment by id, not by re-describing its filter:

- Broadcast audience: `maxclicks broadcasts update <id> --data '{"audience":{"type":"segment","segmentId":"seg_01hx..."}}'` (see `maxclicks-broadcasts`).
- Webhook condition: `maxclicks webhooks update <id> --data '{"condition":{"type":"segment","segmentId":"seg_01hx..."}}'` (see `maxclicks-webhooks`).
- Workflow trigger filter: bound to the segment in the app, on the trigger step (see `maxclicks-workflows`).
- A segment can itself reference other segments inside its `requirements` prompt ("contacts in the Teenage boys segment who also...").

## Gotchas

- **`segments preview`, and `create` or `update` with `--requirements`, are slow and billed.** They hit the AI rate bucket (10/min per key), take up to ~90s and count toward the key's daily AI spend cap; over it they answer `429 api_key_ai_spend_cap_reached`, which is not worth retrying before 00:00 UTC. `create --proposal` makes no AI call. Do not retry a create blindly on a timeout; pass `--idempotency-key`, or `segments list` first to see whether it actually landed.
- **The generated expression is never returned**, on any endpoint, at any permission level. `conditionDescriptionMarkdown` is the only human-readable artifact; treat it, not your original prompt, as the contract to review (the model may have refined the wording).
- **`matchingCount` on a preview, a create or a condition change is a snapshot, not live.** Call `segments count <id>` whenever you need the current number.
- **A segment in use keeps its condition.** `segment_in_use` on an update lists each use; a rename still works.
- **`segments contacts` is capped at 100 per page** regardless of the `--limit` you pass. Offset paging stops at 10,000 contacts; `--all` walks every page by cursor, so it reaches the full set. Page by hand with `--pagination cursor`, then `--cursor <nextCursor>` (Node: `segments.listContacts(id, { pagination: 'cursor' })`).
- **Delete fails while referenced.** `409 segment_in_use` means something else (broadcast, workflow, webhook, another segment) still points at it; there is no force-delete.
- **Get the prompt right before you send it.** There is no partial-edit of the generated condition and no cheap re-roll: every preview is a fresh billed generation. Read `references/requirements.md` and confirm the criteria with the user first, then commit the preview they saw.
