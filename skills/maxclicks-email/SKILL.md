---
name: maxclicks-email
description: Send an email or a stored template to a contact through maxclicks. Use when a task involves sending transactional or marketing email, template sends, or email suppression via the maxclicks API, CLI, or SDKs.
---

# Sending email and templates with maxclicks

**Coverage:** read the `maxclicks` entry skill for current REST coverage and client limits.

Builds on the `maxclicks` skill (read it first for auth, the CLI/SDK/raw split, and the schema-based data model). This skill covers **sending**: a stored **template**, and managing email **suppressions** (the do-not-contact list). For finding a template and reading the data shape it expects, see the `maxclicks-templates` skill. For the content language inside a template (the Adaptyle + Liquid subject/body), see the `maxclicks-adaptyle` skill.

## Sending a template

maxclicks does not send arbitrary HTML inline in the send call. You send a **stored template** by its `templateId` with a **data payload** keyed by the properties the template expects.

Procedure:

1. `maxclicks whoami` to confirm the space.
2. Get the `templateId` from the user, `maxclicks templates list --all`, or create the template with `maxclicks templates create` (see `maxclicks-templates`), then read its contract with `maxclicks templates get <id>`. Preview it for the recipient with `maxclicks templates preview <id> --contact <contactId>` to see what the send would do, writing nothing.
3. Build the `--data` payload matching the template's `expectedDataRepresentation`. The recipient lives inside this payload, typically as a `contact` property carrying at least an identifier: `{ "contact": { "email": "ada@example.com" } }`. Other properties (objects, JSON values) are keyed by whatever the template declares.
4. Send and inspect the result. `POST /templates/{templateId}/send` returns `{ emailId, status, error }`. `sent` means provider acceptance, not inbox delivery. HTTP 200 `failed` can represent refusal, cancellation or an unknown provider outcome, so it does not prove another send is safe. Preserve the email id and original operation key and reconcile before a replacement send. Pre-send validation/eligibility failures use HTTP errors. A template with no email channel can return null result fields.
5. Read what happened later with the email id: `maxclicks emails get <emailId>` (or `mc.emails.get(emailId)`, MCP `get_email`). It returns `status`, `dispatch` (accepted or refused, with a stable failure `code` such as `recipient_suppressed` or `consent_missing`), provider acceptance, delivery, a bounce's type and enhanced status code, complaints, opens and clicked links by host and path, and each send attempt. `maxclicks emails list-events <emailId>` gives the timeline. These reads never return the subject, the body, provider text, a recipient's IP address or user agent, or a link's query string.

The Node SDK returns that result, and the CLI prints it with `templateId` and the `idempotencyKey` it used, exiting 1 on `failed`. The PHP and Ruby previews discard it.

The `contact` object is a flat record (base fields and defined custom attribute keys at the top level, no `data` wrapper). Sending it can create-or-update that contact as a side effect: passing `{ "contact": { "email": "ada@example.com", "firstName": "Ada" } }` upserts Ada's `firstName` while sending. Only pass keys you intend to persist. Undefined attribute keys are dropped with a warning.

A live write can send email, start a workflow or activate a webhook immediately. Act only on explicit launch instructions. Keep drafts and previews unsent. Retry the same operation with the same idempotency key and inputs.

Claim checks still apply. A critical claim returns `template_send_unsupported_claim`. Inspect `error.issues` and fix the template. A noncritical flag allows sending.

**The send is held or paced to protect the workspace's reputation.** While a reputation hold is open, a marketing send answers `409 sending_paused` (SMTP `451`) with the hold's reason and reserves nothing; the same key sends once a workspace Admin released the hold in the app. A sending domain still warming up answers `429 domain_ramp_limit` (SMTP `451`) with `Retry-After` once today's limit is reached: send again with the same key after it. A transactional send continues through both, except when the email provider disabled sending. `maxclicks sending health` shows the hold and the ramp.

**Each send counts toward the key's daily caps.** A new send identity counts its envelope recipients (the contact plus every CC and BCC address the template copies) toward the send cap, 1,000 a day by default, and its rendering toward the AI spend cap; a retry of an admitted identity counts nothing again. Over a cap the send answers `429 api_key_send_cap_reached` or `api_key_ai_spend_cap_reached` (SMTP `451`) and sends nothing. Its `Retry-After` points at 00:00 UTC: tell the user, do not loop. After the reset, or once a workspace Admin raised the cap in the app, the same key, template and data send.

**Cc and Bcc are a member's.** A template's Reply to, Cc and Bcc are set in the app's editor; the API reads them (`secondaryRecipients`) and its writes carry none. An agent never adds a Cc or Bcc address that is not a workspace member's: such a write is refused with `403 secondary_recipients_not_allowed`, so ask the user to add the address in the editor. Every Cc and Bcc copy is a recipient for the send cap.

A contact the send creates without `subscriptions` is unsubscribed, so a marketing template to a new address answers `422 recipient_not_subscribed`; a transactional template still sends. To subscribe the contact in the same call, put `"subscriptions": ["email"]` and `"consent": { "source": ... }` in its data. Without `consent.source` the send answers `400 consent_source_required` and creates neither the contact nor an email.

### Examples

CLI:

```bash
maxclicks whoami
maxclicks templates send tmpl_welcome_01 --data '{"contact":{"email":"ada@example.com"}}'

# a template that also expects a product and a plain value:
maxclicks templates send tmpl_receipt_02 \
  --data '{"contact":{"email":"ada@example.com"},"product":{"externalId":"prod_123"},"total":42}'
```

TypeScript SDK:

```ts
import { Maxclicks } from 'maxclicks'

const mc = new Maxclicks(process.env.MAXCLICKS_API_KEY!)
const result = await mc.templates.send('tmpl_welcome_01', {
  data: { contact: { email: 'ada@example.com' } },
}, { idempotencyKey: 'welcome-ada-2026-09-26' })
if (result.status !== 'sent') console.error(result.emailId, result.status, result.error)
```

Python preview (unpublished, built from source):

```python
from maxclicks import Maxclicks

mc = Maxclicks()  # reads MAXCLICKS_API_KEY
mc.templates.send(
    "tmpl_welcome_01",
    data={"contact": {"email": "ada@example.com"}},
    idempotency_key="welcome-ada-2026-09-26",
)
```

## Where templates come from

Templates are created and changed over the API from raw MJML or HTML content (`maxclicks templates create|update`, see `maxclicks-templates`), or in the app's editor. Read one before you send it, and preview it for the real recipient:

```bash
maxclicks templates list --all
maxclicks templates get tmpl_welcome_01
maxclicks templates preview tmpl_welcome_01 --contact con_01hx...
```

`get` returns the whole send contract: `expectedDataRepresentation` and `recipientDataPath` (the data shape `send` expects), `transactional` and `communicationTopicId` (which live on the template, not on the send call, see Gotchas below), `from`, and the `content` as raw `subject`/`body`. Read it before building a payload. Full field reference: the `maxclicks-templates` skill. For the content language itself (the manifest/prompt/hidden-block syntax, Liquid + the data model, MJML vs HTML bodies): the `maxclicks-adaptyle` skill.

If a task needs a template that does not exist yet, or an existing one changed, say so and hand the user the app, then come back to `get` and `send`.

## Managing suppressions

A suppression puts an email identifier on the space's do-not-contact list. Marketing sends to a suppressed identifier are skipped; transactional sends are skipped only for bounce-type suppressions. Use suppressions to honor manual opt-outs or legal requirements.

- Create needs `--identifier <email>` and `--reason manual|legal` (only those two reasons are settable from the API; bounce and complaint suppressions are created by the platform). `--notes` is optional. Choose `legal` for a stop that no key, connected app or integration may lift.
- Delete (unsuppress) takes the suppression `id` returned by create, and removes **only a `manual` suppression**. A `legal` one answers `403 suppression_reason_not_removable` ("A legal suppression can be removed only by a workspace member in the app, on the contact's page."): tell the user a member lifts it there.
- Suppressions require an **admin** key, and removing one also needs **write** (`403 permission_required` otherwise).

### Examples

CLI:

```bash
maxclicks suppressions create --identifier ada@example.com --reason manual --notes "asked to stop"
maxclicks suppressions delete supp_abc123
```

TypeScript SDK:

```ts
const supp = await mc.suppressions.create({ identifier: 'ada@example.com', reason: 'manual' })
await mc.suppressions.delete(supp.id)
```

List and the batch forms round out the group:

```bash
maxclicks suppressions list --all
maxclicks suppressions list --identifier ada@example.com   # look one identifier up
maxclicks suppressions batch-add --data '{"suppressions":[{"identifier":"a@example.com","reason":"manual"}]}'
maxclicks suppressions batch-remove --data '{"ids":["supp_1","supp_2"]}'
```

There is no get-one endpoint: list with `--identifier` is how you check whether an address is suppressed. Both batch forms take 1 to 100 items, always answer `200` with per-item `results` plus a `summary`, and accept an `--idempotency-key`.

## Gotchas

- **A successful HTTP call does not guarantee delivery.** Read status and preserve emailId. `sent` means provider acceptance; `failed` can include an unknown outcome. Report the observed result, read later outcomes with `emails get`, and reconcile unknown outcomes (`dispatch.decision: unknown`, status `unconfirmed`) without creating a fresh operation key.
- **Opens and clicks are not proof a person engaged.** Opens are always flagged `machineProne` (mail privacy proxies open mail automatically) and clicks include security scanners.
- **The CLI prints the send body.** `maxclicks templates send` prints `emailId`, `status` and `error` with `templateId` and the `idempotencyKey` it used, and exits 1 on `failed`.
- **Warnings are in the response body, in the `warnings` array**, alongside `data`, same envelope as every other endpoint. The SDKs surface these for you, so read them.
- **`send` requires an `Idempotency-Key`.** Keep it and the request body unchanged on retries. The Node SDK and the CLI generate one when you pass none; pass your own (`{ idempotencyKey }`, `--idempotency-key`) when a retry can come from another process. A recorded error may replay, and a new key can create a duplicate send. A send refused before rendering is final for its key: retrying it answers `422 template_send_failed`, so correct the input and use a new key.
- **Pre-send validation/eligibility failures use HTTP errors.** `email_limit_reached` (402), `domain_not_verified`/`marketing_requires_contact`/`recipient_not_subscribed`/`recipient_suppressed` (422), `sending_paused` (409), `domain_ramp_limit` (429), and `template_not_sendable`/`invalid_data`/`consent_source_required` (400) are distinct from HTTP 200 `failed`. Do not infer provider outcome or retry safety from a generic failed result.
- **Transactional vs marketing, and the communication topic, are baked into the template, not the send call.** You cannot override them at send time. `transactional` and `communicationTopicId` are fields on the template itself, read them with `maxclicks templates get <id>` and change them with `maxclicks templates update` (a change a send carries, so it needs `--if-content-revision`, and the next send uses that content). `transactional` is only for messages the recipient needs whatever their consent (a receipt, a password reset): a transactional email reaches contacts who unsubscribed or complained and suppressed addresses, erasure stops included; only bounces stop it.
- **Sending records into the platform mutates them.** The `contact` (and any object) inside `--data` is upserted by identity as a side effect of the send. Keep the payload to identifiers plus fields you actually want written.
- **Read the template before you send it.** `expectedDataRepresentation` is the payload contract and it can change whenever someone edits the template; a mismatch is `invalid_data` (400). See `maxclicks-templates` for the read-then-send loop.
- **Suppressions need an admin key**; a plain write key returns 403, and removing one needs write as well. Confirm with `maxclicks whoami`. `delete` removes only a `manual` suppression: a `legal`, unsubscribe, hard-bounce or complaint suppression returns `suppression_reason_not_removable` (403), per item in a batch. A member lifts a `legal` one in the app, on the contact's page. The `legal` erasure stop that a contact erasure (`maxclicks contacts erase`) writes is refused the same way: only a workspace Admin in the app removes it.
- **A cap refusal is not a rate limit.** `api_key_send_cap_reached` and `api_key_ai_spend_cap_reached` wait for 00:00 UTC or an Admin's raise; report them instead of retrying.
- **Bounce-suppressed identifiers block even transactional email.** Only `manual` and `legal` suppressions leave transactional sending open; you cannot create a bounce/complaint suppression from the API to test this.
