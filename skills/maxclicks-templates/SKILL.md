---
name: maxclicks-templates
description: Create, generate, change, preview, delete and send maxclicks email templates. Use when a task needs to write a template from raw MJML or HTML content, have one designed from requirements, see what a send would do before sending it, learn the data shape and recipient a template expects, or send it to a contact.
---

# Authoring, previewing and sending maxclicks templates

**Coverage:** read the `maxclicks` entry skill for current REST coverage and client limits.

Builds on the `maxclicks` skill (read it first). A **template** is a stored, reusable message definition: email content plus the data shape it expects (`expectedDataRepresentation`), the recipient path, sender, and topic.

Templates are authored over the API from **raw MJML or HTML content**: every write is checked before it lands, a preview shows what a send would do, the activity log records each change. The rich editor is the app's: content written there reads back here as raw text, and replacing it with raw content is a deliberate, irreversible step.

For the content **language** inside `subject`/`body` (Adaptyle + Liquid syntax), load `maxclicks-adaptyle`. For the send response contract and the suppression list, load `maxclicks-email`.

## The loop: create, preview, send

### Step 1: Discover the data you render from

```bash
maxclicks whoami
maxclicks schemas list --type contact
maxclicks attributes list customers
maxclicks senders list
```

Every Liquid path in the content must exist in the data representation, and every key inside a record must be a real base field or attribute key.

### Step 2: Create

```bash
maxclicks templates create --data '{
  "name": "Order receipt",
  "transactional": true,
  "from": { "type": "sender", "senderId": "snd_01hx..." },
  "expectedDataRepresentation": [
    { "key": "contact", "type": "record", "schema": "customers" },
    { "key": "order", "type": "json", "jsonSchema": { "type": "object", "properties": { "number": { "type": "string" } } } }
  ],
  "recipientDataPath": ["contact"],
  "sampleData": {
    "contact": { "id": "con_sample_sam", "fullName": "Sam Rivera", "firstName": "Sam", "lastName": "Rivera", "avatarUrl": null, "userId": null,
                 "email": "sam@example.com", "phone": null, "subscriptions": ["email"], "topicIds": [], "notes": null, "tags": [] },
    "order": { "number": "A-1042" }
  }
}' --body-file receipt.mjml --subject 'Your order {{ order.number }} is confirmed'
```

- **`content`** is `{ bodyFormat: "mjml" | "html", subject, body }`, written whole: the subject and the body go together, never one alone. Anything else (a rich-editor document) answers `400 invalid_content`. The CLI's `--body-file` reads the body from a file and `--subject` gives the subject.
- **`transactional`**: Only for messages the recipient needs whatever their consent (a receipt, a password reset). A transactional email reaches contacts who unsubscribed or complained and suppressed addresses, erasure stops included; only bounces stop it. Whoever writes the content sets it. A newsletter or a promotion is marketing, with a `communicationTopicId`.
- **`sampleData`** must be made up: invented names, addresses and values, never a real person's. It is not erased with a contact, so a string holding the address of a contact in the workspace answers `400 sample_data_not_synthetic` and nothing is written. A record in it is whole: a contact carries `id`, `fullName`, `firstName`, `lastName`, `avatarUrl`, `userId`, `email`, `phone`, `subscriptions`, `topicIds`, `notes` and `tags` (null or empty where it has none) and every custom attribute that is not nullable; a missing field answers `400` naming it. Leave it out to have it generated, which is an AI call (credits, the `ai` rate bucket, the key's AI spend cap).
- Everything is checked before anything is written: another invalid field answers `400 invalid_template`, an id outside the workspace `404`. After the write the email renders once with its sample data, and `readiness` reports the result: a failed sample render still answers `201`, with `readiness.sendable: false` and the issue to fix.
- The write carries **no CC, BCC or reply-to**: only a member adds one, in the app. `templates get` returns the ones a member set as `secondaryRecipients`, and every CC and BCC address receives a copy of every send.

### Step 3: Preview before you send

```bash
maxclicks templates preview tmpl_01hx... --contact con_01hx... --samples '[{"data":{"contact":{"email":"grace@example.com"},"order":{"number":"A-2001"}}}]' --judge
```

Use a preview to check rendered content, eligibility and cost before sending. A preview writes nothing and cannot prove delivery.

Before the workspace's first domain is verified, a workspace with no credits previews on a free **dry-run allowance** (50 rendered samples or 1 credit, whichever comes first), which also pays for the sample render and generated sample data of `templates create` and `update`: each preview's `funding` says whether the workspace's credits or the allowance paid and what is left, `whoami` shows `dryRunAllowance`, and past it a preview answers `402 dry_run_allowance_exhausted` (add credits in the app). Sends always need credits.

### Step 4: Send

```bash
maxclicks templates send tmpl_01hx... --data '{"contact":{"email":"ada@example.com"},"order":{"number":"A-2001"}}'
```

Minimal identifiers are enough for record properties: the platform finds-or-creates the record, reads it back in full, expands it, and renders. JSON properties must be supplied whole. Full send contract (response shape, warnings, upsert-as-side-effect, the pre-send error table): `maxclicks-email`.

## Generating a template from requirements

When the user describes the email rather than writing its MJML, start a **template generation**: the template specialist designs the email, renders it with made-up sample data, checks it and iterates, as maxinja does in the app.

```bash
maxclicks templates generate --requirements 'A welcome email for new coffee subscribers: greet them by first name, explain how to pause a delivery, link to their account.' \
  --expectations 'One column, under 150 words.' --wait
maxclicks templates generation get tgn_01hx...       # later, if --wait ended while it was still running
maxclicks templates preview tmpl_01hx... --contact con_01hx...
```

- It is a **job**: `POST /v1/template-generations` answers `202` with a queued generation, and you poll `GET /v1/template-generations/{id}` until `completed`, `failed`, `interrupted` or `cancelled` (the CLI's `--wait`, the SDK's `generateAndWait`, and the MCP `generate_template`, which waits up to a bound and then returns the id). A completed one names `templateId`, `readiness` and a `preview` (subject, preview text, thumbnail).
- With `--template <id>` (`templateId`; MCP `refine_template`) it refines that template **in place**: a live edit, like `templates update`, so ask the user before refining a template in use.
- **No person is asked**: the specialist proceeds from the requirements and lists what is missing in its `report`. Put everything it needs (purpose, audience, the data fields to use, tone, what to avoid) in the requirements and expectations. It reads no record values and fetches no URL from the requirements; its sample data is made up.
- It uses the workspace's **credits** (never the dry-run allowance) and counts toward the key's AI spend cap. A workspace runs two at a time (`409 template_generation_limit`: wait for one). One passing its 15-minute deadline reads `interrupted` and keeps the template it had written. One whose sample data fails three times in a row reads `completed` with `warnings` holding `template_sample_data_missing` while its template has no sample data: add made-up `sampleData` with a template update, or start a new generation. `templates generation cancel <id>` stops it at its next step. Generations are kept 30 days.
- A generated template is new content like any other: preview it.

## Changing a template

```bash
maxclicks templates get tmpl_01hx...            # note contentRevision
maxclicks templates update tmpl_01hx... --body-file receipt.mjml --subject 'Order {{ order.number }} confirmed' \
  --if-content-revision 9b1c4e0f...
```

- A change to anything a send carries (content, `transactional`, topic, sender, data representation, recipient path, expansions, brand kit, AI settings) needs `ifContentRevision`, the `contentRevision` you last read. When the template changed since, including after a brand or kit edit, the update answers `409 template_changed` and writes nothing: read it again and retry. `name`, `description` and `sampleData` need no revision.
- Raw content over a template written in the app's rich editor answers `409 rich_content_conversion_required` unless `convertRichToRaw: true` (`--convert-rich-to-raw`), which cannot be undone: ask the user first.
- **Edits are live.** The next send uses the saved template.
- `templates delete` removes a template that was never sent; a sent one answers `409 template_already_sent` and is kept.

## Claim checks on sends

A send by a key, a connected app, SMTP or an integration is checked for claims before anything is sent or asked. It is judged when the email renders text of six words or more that the request supplied, or that an agent wrote into the record within the last 24 hours, and when AI-written content is among its first 20 judged sends or falls in the 1% rolling sample.

- A claim about the recipient's history, preferences, relationship or eligibility that only the request or an agent's recent write supports, that nothing supports, or that the record contradicts is **critical**: `422 template_send_unsupported_claim`, `error.issues` naming each claim, and nothing is sent. The same key keeps that answer: correct the data or the content and send under a new key.
- A name, email address or phone the caller supplies is its own payload, never a claim on its own: "Hi Jane, welcome" to a contact the same request creates passes.
- When a critical claim came from AI-generated text, the content is **held**: every further send of it answers `409 template_quality_hold` until the template is edited with `templates update`, and the workspace's Admins are told.
- A noncritical flag allows the message to proceed.
- `templates preview --judge` shows the same verdict before you send. The list of a template's verdicts is read in the app, on the template's Quality tab.

## Worked example

A template whose `get` returns (abridged):

```jsonc
{
  "id": "tmpl_01hx...",
  "name": "Order receipt",
  "transactional": true,
  "recipientDataPath": ["contact"],
  "expectedDataRepresentation": [
    { "key": "contact", "type": "record", "schema": "customers", "isArray": false, "description": null },
    { "key": "order", "type": "json", "jsonSchema": { "type": "object" }, "description": null }
  ],
  "communicationTopicId": null,
  "contentRevision": "9b1c4e0f...",
  "readiness": { "sendable": true, "issues": [] },
  "secondaryRecipients": { "cc": [], "bcc": [], "replyTo": [] }
}
```

TypeScript SDK:

```ts
import { Maxclicks } from 'maxclicks'

const mc = new Maxclicks(process.env.MAXCLICKS_API_KEY!)
const preview = await mc.templates.preview('tmpl_01hx...', { samples: [{ contactId: 'con_01hx...' }] })
console.log(preview.samples[0].rendered?.subject)
const { emailId, status, error } = await mc.templates.send('tmpl_01hx...', {
  data: { contact: { email: 'ada@example.com' }, order: { id: 'ord_123', total: 42 } },
})
```

## Gotchas

- **`get` before `send`, every time you are not certain of the payload.** `expectedDataRepresentation` is the contract; a mismatch is `invalid_data` (400), and it changes whenever someone edits the template.
- **The data keys are the template's keys, not the schema's names.** A record property keyed `recipient` pointing at the `students` schema means your payload needs `{"recipient": {...}}`, not `{"students": ...}` and not `{"contact": ...}`.
- **`schema` on a record property always reads back as the slug**, never the id, whatever was stored.
- **`transactional`/`communicationTopicId` cannot be overridden at send time.** They are properties of the template, changed with `templates update`.
- **Sending mutates the records in the payload.** Every record property in `--data` is upserted by identity as a side effect before rendering. Keep the payload to identifiers plus fields you actually intend to persist.
- **`content` reads back raw even for rich-editor templates.** Writing raw content back over one needs `convertRichToRaw`, which replaces the editor's form for good.
- **A held workspace or a warming domain refuses marketing sends without failing them.** `409 sending_paused` names the reputation hold's reason: only a workspace Admin releases it, in the app, and then the same key sends. `429 domain_ramp_limit` means the sending domain reached today's warm-up limit: retry with the same key after `Retry-After`. A transactional template continues through both, except when the provider disabled sending. `sending health` shows the hold and the ramp.
- **Errors to expect**: `template_not_found` (404); on writes `invalid_content`, `invalid_template`, `sample_data_not_synthetic` (400), `template_changed`, `rich_content_conversion_required`, `template_already_sent` (409), `secondary_recipients_not_allowed` (403); on `send` `invalid_data`, `template_not_sendable`, `consent_source_required` (400), `template_send_unsupported_claim` (422), `template_quality_hold` and `sending_paused` (409), `domain_ramp_limit` (429), plus the eligibility set (`email_limit_reached` 402, `domain_not_verified`/`marketing_requires_contact`/`recipient_not_subscribed`/`recipient_suppressed` 422). See `maxclicks-email`.
- **A contact the send creates is unsubscribed.** A marketing template to a new address answers `recipient_not_subscribed` unless the contact data carries `subscriptions` with `consent`; see `maxclicks-email`.
- **`send` requires an `Idempotency-Key`; the Node SDK and the CLI generate one when you pass none.** Keep it and the payload unchanged for retries. Recorded errors may replay; a failed or unknown provider outcome does not make a replacement send safe. Preserve emailId and reconcile first.
