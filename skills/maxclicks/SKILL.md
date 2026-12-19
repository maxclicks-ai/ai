---
name: maxclicks
description: >-
  Work with the maxclicks email, CRM, and automation platform: read, create and
  change schemas and attributes; manage contacts, objects, and records, one at a
  time or 500 per call; fire and query events; create, generate, preview and
  send templates; preview and generate segments from natural language; create,
  preview, schedule, send, stop, and measure broadcasts; draft, publish, trigger
  and observe workflows; manage webhooks and suppressions;
  set up a new workspace's sending (its work-email domain, verification, senders
  and topics); measure a broadcast's or workflow step's lift against a holdout;
  look a person up or erase them by
  email; read what happened to each email; read the price list and estimate a
  broadcast's cost before sending;
  manage API keys; read the activity log; read sending health, reputation holds
  and domain warm-up; or build a maxclicks integration.
  Use whenever a task mentions maxclicks, or involves its API, CLI (`maxclicks`),
  Node.js SDK (or the unpublished Python, Go, PHP/Laravel, Ruby, Java, Rust and
  Elixir previews), or MCP server.
allowed-tools: Bash Read WebFetch WebSearch
---

# Working with maxclicks

maxclicks is an AI-first email, CRM, and workflow-automation platform. This skill teaches you to drive it reliably: authenticate, pick the right tool, respect the schema-based data model, and avoid the non-obvious mistakes.

## The shape of the API (internalize this first)

The contract documents **118 functional operations across 22 resource groups**. The Node SDK covers these operations, the CLI all but the three unauthenticated form and email endpoints (115), and the MCP server those minus browser identity binding and API key creation (114 tools, `templates.generate` as two: `generate_template` and `refine_template`). Each operation's `x-maxclicks` entry in the OpenAPI contract names its SDK method, CLI command and MCP tool. The authoring boundary is:

> **Build campaigns end to end.** A live write can send email, start a workflow or activate a webhook immediately. Act only on explicit launch instructions. Keep drafts and previews unsent. Retry the same operation with the same idempotency key and inputs.

A person creates the workspace and authorizes the connection. Use setup status to check the verified domain, sender and topic. Follow nextStep and check readyToSend before sending.

> Use a preview to check rendered content, eligibility and cost before sending. A preview writes nothing and cannot prove delivery.

> **`transactional`:** Only for messages the recipient needs whatever their consent (a receipt, a password reset). A transactional email reaches contacts who unsubscribed or complained and suppressed addresses, erasure stops included; only bounces stop it. Whoever writes the content sets it. Set it only for such messages.

> **Sending is protected.** A workspace whose complaint or bounce rates pass the pause thresholds, or whose sending the email provider disabled, is held: every broadcast pauses (`pausedFor: reputation`) and a marketing template send answers `409 sending_paused` with the reason. Marking an email transactional does not exempt a broadcast from a reputation hold or a domain ramp; only a transactional template send or workflow step continues, and not when the provider disabled sending. Tell the user the reason and that a workspace Admin releases the hold in the app; nothing over the API can. A new domain warms up from its first verification: past today's limit a broadcast waits until `rampWaitUntil`, and a marketing template send answers `429 domain_ramp_limit` with `Retry-After` (send again with the same key then). The limit belongs to the registrable domain (`example.com` for `mail.example.com`), shared by every subdomain in every workspace: a domain's `ramp.remainingToday` is what is left of it, and `usedLast24Hours` the workspace's own use. `sending health` (`GET /v1/sending/health`) shows the rates, as fractions, the holds and the ramps; complaint rates do not include Gmail.

> **Previews before a domain is verified are free, up to an allowance.** A workspace with no credits whose first domain is not verified previews, and renders the samples of its API writes, on a dry-run allowance of 50 rendered samples or 1 credit; each preview's `funding` and `whoami`'s `dryRunAllowance` say what is left, and past it a preview answers `402 dry_run_allowance_exhausted`. Sends always need credits.

> **Measure lift against a holdout.** `broadcasts update <id> --data '{"holdout":{"percent":10},"conversion":{"event":"purchase","windowHours":168}}'` holds out 10% of the eligible recipients (one group per address) and compares the rate at which both groups fire a native event over 7 days; nobody is held out until both are set. `broadcasts lift <id>` and `workflows lift <id>` read the result. Report it from `summary`, which never claims a lift whose interval includes zero, and never claim one yourself. Only native events fired with a `contactId` count, and only when both their `occurredAt` and the time maxclicks received them fall inside the window. A workspace may start new marketing broadcasts with a default share (`whoami`'s `space.defaultHoldout`), which only a workspace Admin sets, in the app.

> **What calls cost.** API and MCP calls carry no per-call fee; you pay for what they do (renders, previews, sends), within your keys' daily caps. `pricing` (`GET /v1/pricing`) reads the price list: the plan, contact packs, email overage per 1,000 and the render rate card, with `pricingMode`. Until a flat price per render is published it is `cost plus`: every render price is `null` and each AI generation is billed at its cost times `costMultiplier`. `broadcasts estimate <id>` computes what sending a broadcast would cost and need without rendering anything or reading a contact's record; it counts renders as a maximum, and under cost plus a broadcast that renders per recipient has no maximum (`cost.maximumTotalCredits` is `null`). Report the estimate as it states it: never present `knownSubtotalCredits` as the whole cost.

> **Every key has daily caps.** 10 credits of AI spend and 1,000 envelope recipients a day by default, shared by the keys a key created. Over one, a call answers `429 api_key_ai_spend_cap_reached` or `api_key_send_cap_reached`: tell the user, because the caps reset at 00:00 UTC and only a workspace Admin raises one, in the app. Never sleep its `Retry-After` and retry. `whoami` shows the caps and today's use.

Use `references/api-reference.md` as the verified operation map and check the current server/OpenAPI source when a newer contract is needed. Do not guess an endpoint or SDK method. Public REST capability and client coverage are separate facts.

## Pick the right tool

**Installation:** `npm install maxclicks` for Node, `npm install @maxclicks/browser` for the browser and `npm install -g maxclicks-cli` for the CLI. The MCP server is hosted at `https://mcp.maxclicks.ai/mcp` and also runs locally with `npx -y maxclicks-mcp`. The Python, Go, PHP, Ruby, Java, Rust and Elixir clients are unpublished previews, so a package of that name on PyPI, Packagist, RubyGems, Maven Central, crates.io or Hex is not an official maxclicks release. `@maxclicks/ai` contains private skill/plugin source, not a runtime AI SDK.

1. **REST:** use `https://api.maxclicks.ai/v1` and the verified HTTP map for the current contract.
2. **CLI/SDK:** the CLI commands below cover every authenticated operation. Application code uses the Node SDK, which covers every operation, or direct HTTP; the other language clients are previews that lag the contract (see `references/sdks.md`).
3. **MCP:** connect to `https://mcp.maxclicks.ai/mcp` using OAuth or run the local server with an API key.

## Authenticate

An API key is required for everything except the public form/email endpoints and the platform status feed. It is scoped to one space; create one in the app at `https://app.maxclicks.ai`, or with `maxclicks login`, which shows a code to type in the browser. A key holds scopes, `read` always, `write` unless left out and `admin` only when granted, within its owner's role, and it may expire. A call missing a scope answers `403 insufficient_scope`, one its owner lacks `403 permission_required`, and an expired key `401 api_key_expired`.

- CLI: `maxclicks config set-key <key>` (stored at `~/.config/maxclicks/config.json`), or set `MAXCLICKS_API_KEY`, or pass `--api-key`. `--profile <name>` keeps several spaces side by side. `maxclicks login --scopes read write admin` asks for Admin too.
- SDK: pass the key to the client, or set `MAXCLICKS_API_KEY`.
- Confirm with `maxclicks whoami`; it returns the key with its scopes, expiry, last use and daily limits, its user, the bound space, and the membership role. **Run this first** to confirm you are pointed at the right space and allowed to do what the task needs.

Never print or commit the key. Use `--base-url https://api-stage.maxclicks.ai/v1` (or `MAXCLICKS_BASE_URL`) for staging.

## The data model (read this before writing anything)

maxclicks is **schema-based**. Every contact, object, and event belongs to a **schema** (identified by id or slug):

- **Discover before you write.** Run `maxclicks schemas list` and `maxclicks attributes list <schema>` to learn which schemas and attribute keys exist. Do not guess attribute keys.
- **Records are flat.** Set base fields and custom attribute keys at the top level of the record object, not nested under a `data` key. Example: `{ "email": "a@b.com", "firstName": "Ada", "plan": "premium" }`.
- **Contacts vs objects.** Both are "records" under a schema. Contacts (a contact schema) can receive email; objects (an object schema) are any other business entity. Contacts identify by `id` > `userId` > `email` > `phone`; objects by `id` > `externalId`.
- **Prefer `upsert` for identity-based synchronization.** It creates or updates the same record; use a stable supported idempotency key to replay one logical write without repeating its side effects. `create` fails if the identity already exists.
- **If an attribute key you need does not exist**, that is a schema-design decision: confirm it with the user, then add it with `maxclicks attributes create <schema> --data '{"key":...,"label":...,"definition":{"type":...,"nullable":true}}'` (on a schema that has records, as nullable), or create a whole schema with `maxclicks schemas create`. Writing an undefined key is silently dropped, not rejected.
- **Before changing or deleting an attribute**, run `maxclicks attributes usages <schema> <key>` and show the user what uses it: a conversion or a deletion of an attribute in use answers `409 entity_in_use` with one line per use. Presentation changes and widening always apply. A schema's slug and an attribute's key never change.
- **Migrating a list?** `maxclicks records batch-upsert <schema> --file contacts.json` sends 500 records per call, each naming an identity, under stable keys; rerun with the same `--idempotency-key` to retry without duplicates.

## CLI command map

CLI writes that send email, publish, resume or activate a webhook use idempotency keys. Keep the key for retries.

```
maxclicks whoami                                                          # key, scopes, expiry, space (its defaultHoldout), role
maxclicks config set-key <key> | show | path
maxclicks login [--scopes <scope...>] | logout

maxclicks schemas list [--type contact|object|event] [--all]
maxclicks schemas get|usages <schema>
maxclicks schemas create --data '<json>' [--idempotency-key <key>]        # with its stored attributes; slug is permanent
maxclicks schemas update <schema> --data '<json>'                         # name, plural, description
maxclicks attributes list <schema> [--all]
maxclicks attributes get|usages <schema> <key>                            # usages: the preview for update and delete
maxclicks attributes create <schema> --data '<json>'                      # a stored definition, or requirements (billed)
maxclicks attributes update <schema> <key> --data '<json>'                # conversions refused while in use
maxclicks attributes delete <schema> <key>                                # refused while in use

maxclicks records list <schema> [--email <e>] [--tag <t...>] [--subscribed email|none] [--created-after <iso>] [--cursor <c>] [--all]
maxclicks records get <schema> <id>
maxclicks records create <schema> --data '<json>' [--idempotency-key <key>]
maxclicks records upsert <schema> --data '<json>' [--idempotency-key <key>]
maxclicks records batch-upsert <schema> --file <path> [--idempotency-key <key>]   # chunks of 500, stable keys
maxclicks records update <schema> <id> --data '<json>'
maxclicks records delete <schema> <id> [--idempotency-key <key>]         # prints the deletion operation
maxclicks records deletion-status <operationId>
maxclicks records cancel-deletion <operationId>
maxclicks records audit-trail <schema> <id> [--channel email] [--all]     # contacts only

maxclicks contacts find-by-email <email>                                  # every contact schema, no write
maxclicks contacts erase <email...> [--idempotency-key <key>]             # admin key; GDPR erasure by email

maxclicks events fire <schema> --data '<json>'
maxclicks events fire-batch <schema> --data '<json-array>' [--on-error abort]
maxclicks events status <schema> <id>                                     # readiness of an accepted event
maxclicks events identify --data '<json>'                                 # bind an anonymous browser identity
maxclicks events list --schema <schema> [--from <iso>] [--to <iso>] [--cursor <c>] [--all]

maxclicks segments list [--all]
maxclicks segments preview --contact-schema <schema> --requirements '<text>'   # count, sample ids, proposal; saves nothing
maxclicks segments create --name <name> --contact-schema <schema> --proposal <p>   # or --requirements '<text>'
maxclicks segments update <id> [--name <n>] [--proposal <p> | --requirements '<text>']   # refused while in use
maxclicks segments get|count|contacts <id> [--all]                       # contacts: --pagination cursor past 10,000
maxclicks segments delete <id>

maxclicks broadcasts list [--all]
maxclicks broadcasts get|get-email <id>
maxclicks broadcasts create --data '<json>' [--from-template <templateId> | --body-file <f> --subject <s>]   # a draft; schedules nothing
maxclicks broadcasts update-email <id> --body-file <f> --subject <s> --if-content-revision <rev>   # refused while scheduled
maxclicks broadcasts preview <id> [--contact <id>] [--judge]
maxclicks broadcasts estimate <id>                                        # cost and capacity; renders nothing, reads no recipient
maxclicks broadcasts delete <id>                                          # a draft never prepared for sending
maxclicks broadcasts update <id> --data '<json>' [--idempotency-key <key>]   # name/description/audience/scheduledFor/holdout/conversion
maxclicks broadcasts send <id> [--data '{"scheduledFor":"<iso>"}'] [--idempotency-key <key>]
maxclicks broadcasts stop <id> [--idempotency-key <key>]
maxclicks broadcasts runs <id> [--all]                                    # a person retries failed recipients in the app
maxclicks broadcasts metrics <id>
maxclicks broadcasts lift <id>                                            # lift against the holdout; read summary

maxclicks templates list [--all]
maxclicks templates get <id>                                              # contentRevision, readiness, CC and BCC
maxclicks templates create --data '<json>' --body-file <f.mjml> --subject <s>   # raw MJML or HTML; made-up sampleData
maxclicks templates update <id> --body-file <f> --subject <s> --if-content-revision <rev>   # live edit
maxclicks templates preview <id> --contact <id> [--samples '<json>'] [--judge]   # 1 to 3 samples; writes nothing
maxclicks templates delete <id>                                           # a template never sent
maxclicks templates send <templateId> --data '<json>' [--idempotency-key <key>]   # prints the key it used
maxclicks templates generate --requirements '<text>' [--template <id>] [--wait]   # a generation job; billed; asks no person
maxclicks templates generation get|cancel <id>

maxclicks webhooks list|get|delete|rotate-secret ...
maxclicks webhooks create|update ... [--idempotency-key <key>]

maxclicks suppressions list [--identifier <email>] [--all]              # admin key
maxclicks suppressions create --identifier <email> --reason manual|legal [--notes <text>]
maxclicks suppressions delete <id>                                        # manual only; write and admin
maxclicks suppressions batch-add --data '<json>' [--idempotency-key <key>]
maxclicks suppressions batch-remove --data '<json>' [--idempotency-key <key>]

maxclicks workflows list|get <id>
maxclicks workflows create --name <name>                                  # an empty draft
maxclicks workflows add-step <id> --type '<type>' [--from-step <stepId> --slot <key>]
maxclicks workflows refine-step <id> <stepId> --requirements '<text>'     # billed; asks no person
maxclicks workflows link|unlink ... ; delete-step <id> <stepId>
maxclicks workflows get-draft <id>                                        # steps, links, slot keys, issues
maxclicks workflows get-step-email|update-step-email|preview-step-email <id> <stepId> ...
maxclicks workflows publish <id> [--idempotency-key <key>]
maxclicks workflows delete <id>                                           # a workflow never published
maxclicks workflows trigger <reference> --data '<json>' [--idempotency-key <key>]
maxclicks workflows runs <id> [--all]
maxclicks workflows get-run <id> <runId> [--history-before <index>]   # page back through step history
maxclicks workflows pause <id>
maxclicks workflows unpause <id> [--idempotency-key <key>]
maxclicks workflows lift <id> [--version-id <versionId>]                  # each measured send step, read live

maxclicks emails get <emailId>                                           # outcome: dispatch, delivery, opens, clicks
maxclicks emails list [--recipient <e>] [--origin-type <t> --origin-id <id>] [--status <s...>] [--all]
maxclicks emails list-events <emailId>

maxclicks setup status
maxclicks pricing                                                         # plan, contact packs, email overage, render rate card
maxclicks domains list [--all]
maxclicks domains get <id>                                                # with its warm-up ramp
maxclicks domains create <name> [--idempotency-key <key>]                 # your work-email domain or a subdomain
maxclicks domains verify <id>                                             # verified once its own DKIM resolves
maxclicks sending health                                                  # rates (fractions), open holds, ramps
maxclicks senders list [--all]
maxclicks senders create --name <n> --code <local part> --domain-id <id>
maxclicks topics list|get <id>
maxclicks topics create --name <n> [--description <d>] [--private]

maxclicks keys list|get|revoke <id>                                       # admin key
maxclicks keys create [--name <n>] [--scopes <s...>] [--expires-at <iso>] # prints the secret once
maxclicks keys update <id> [--scopes <s...>] [--expires-at <iso>] [--daily-send-cap <n>]   # narrows only
maxclicks audit list [--api-key-id me] [--entity-type <t> --entity-id <id>] [--all]
maxclicks audit get <id>
maxclicks status [--hours <n>]                                            # public send status, no key needed

maxclicks api <METHOD> <path> [--data '<json>']         # raw escape hatch
maxclicks docs [query]
```

No CLI command creates a workspace, releases a sending hold, sets the workspace's default holdout, adds a CC or BCC address, writes rich-editor content, builds a whole workflow from one description, deletes a schema or a prepared campaign, creates imports, raises a key's caps, removes a legal suppression. Those are app workflows. The three unauthenticated form and email endpoints have no CLI command. A failed command prints `{ "error": { status, code, type, message, requestId, issues } }` to stderr and exits 1 (a cap refusal also prints `resetsAt`); non-fatal API warnings go to stderr as one `{ "warnings": [...] }` line, so stdout keeps only the outcome.

Task-specific skills exist for the larger domains: `maxclicks-contacts` (records), `maxclicks-events`, `maxclicks-email` (send + suppressions), `maxclicks-templates`, `maxclicks-adaptyle` (content language), `maxclicks-segments`, `maxclicks-broadcasts`, `maxclicks-deliverability` (domains + senders), `maxclicks-topics`, `maxclicks-workflows`, `maxclicks-webhooks`. Load the relevant one for anything beyond a single quick call; this skill is the entry point and the map above is for orientation, not a substitute for the task skill's gotchas.

## Golden path

```bash
maxclicks whoami                                  # confirm the space
maxclicks schemas list --type contact             # find the contact schema slug
maxclicks attributes list students                # learn the attribute keys
maxclicks records upsert students --data '{"email":"ada@example.com","firstName":"Ada","tags":["beta"]}'
maxclicks events fire purchase-completed --data '{"eventId":"ord_123","amount":42}'
maxclicks templates create --data '{"transactional":false,"expectedDataRepresentation":[{"key":"contact","type":"record","schema":"students"}],"recipientDataPath":["contact"],"sampleData":{"contact":{"id":"con_sample_sam","fullName":"Sam Rivera","firstName":"Sam","lastName":"Rivera","avatarUrl":null,"userId":null,"email":"sam@example.com","phone":null,"subscriptions":["email"],"topicIds":[],"notes":null,"tags":[]}}}' --body-file welcome.mjml --subject 'Welcome, {{ contact.firstName }}'
maxclicks templates preview tpl_01hx... --contact con_01hx...   # what a send would do, written nowhere
maxclicks templates send tpl_01hx... --data '{"contact":{"email":"ada@example.com"}}'
```

## Gotchas

Load `references/gotchas.md` before anything non-trivial. The highest-value ones:

- **Do not invent schema/attribute keys.** Always `schemas list` + `attributes list` first. Writing an undefined attribute key is silently ignored (returned as a warning), not applied.
- **Contacts start unsubscribed.** A contact created without `subscriptions` gets no marketing email. To subscribe one, send `subscriptions: ["email"]` with `consent: { source, ... }` describing how the person agreed; without `consent.source` the write fails with `400 consent_source_required`. Never invent consent the person did not give.
- **Event acceptance returns a durable receipt**: `{ accepted: 1, id, eventId, isDuplicate, readinessAtAcceptance }`. Poll `GET /events/{schema}/{id}/status` using the returned maxclicks `id` for current readiness. Neither acceptance nor readiness proves downstream completion. Preserve `eventId`, payload and `occurredAt` across retries.
- **Template sends expose an outcome, not delivery proof.** Read `emailId`, `status` and `error`. `sent` means provider acceptance; HTTP 200 `failed` can include unknown provider outcomes. Preserve the email id and original operation key and reconcile before another send: `maxclicks emails get <emailId>` reads what happened since (dispatch, delivery, bounce, opens and clicks, never the content). Pre-send validation/eligibility failures use HTTP errors.
- **Webhook signing secrets appear on create/rotate responses and their idempotent replays**, never normal get/list responses. Save them securely and treat replay bodies as secrets.
- **Batch events**: `events fire-batch --on-error abort` returns HTTP 422 with a `failedIndex` when the first item is invalid. That is a normal result to read, not an error to retry.
- A live write can send email, start a workflow or activate a webhook immediately. Act only on explicit launch instructions. Keep drafts and previews unsent. Retry the same operation with the same idempotency key and inputs.
- **Suppressions, erasure by email and API key management require the Admin scope and permission**, and removing a suppression also requires Write; other authenticated writes require Write and resource reads require Read. Only a manual suppression is removed over the API: a member lifts a legal one in the app. A key holds read and write unless created otherwise. `GET /me` accepts any valid key, including an unbound key, and names its scopes.
- **Look a person up with `contacts find-by-email`, never with an upsert**, which creates a missing contact. Erasing a person (`contacts erase`) is irreversible once removal begins, leaves an erasure stop on the address that only an Admin in the app removes, and is covered in `maxclicks-contacts`.
- **Offset paging stops at 10,000 rows.** Use filters to narrow a records list, and cursor paging to walk a large one.
- **A daily cap refusal is not a rate limit.** `api_key_ai_spend_cap_reached` and `api_key_send_cap_reached` last until 00:00 UTC or an Admin's raise in the app: report them, never loop.
- **Template sends are checked for claims.** A send by a key whose email claims something the recipient's record does not support answers `422 template_send_unsupported_claim` with `error.issues` naming each claim, and sends nothing: fix the data or the content and send under a new key. `409 template_quality_hold` means AI-written content made such a claim, and no send of it goes out until the template is edited. A name, email or phone the caller supplies is its own payload, never a claim on its own.
- **A template generation is a job.** `templates generate` (`POST /v1/template-generations`) answers `202` with a queued generation; poll `templates generation get <id>` until it is `completed`, `failed`, `interrupted` or `cancelled` (the CLI's `--wait` and the SDK's `generateAndWait` do it). It asks no person, reads no record values, uses credits, and a workspace runs two at a time (`409 template_generation_limit`). Preview its template before any send.
- **A held workspace answers `sending_paused`, a warming domain `domain_ramp_limit`.** Neither failed anything: the held email reads `pending`. Report the hold's reason; only a workspace Admin releases it, in the app. Retry a ramp wait with the same key after `Retry-After`.
- **Content changes need `ifContentRevision`.** Read the template, broadcast email or step email, pass its `contentRevision`; a stale one answers `409 template_changed`. `sampleData` must be made up (`400 sample_data_not_synthetic` for a contact's address).
- **Forty-one REST operations accept `Idempotency-Key`**, and the go-live writes and `records.batchUpsert` require it. Recorded results can include errors and webhook secrets; unresolved outcomes require reconciliation. Events instead deduplicate by `eventId`, and identity changes by `operationId` plus alias revision. See the exact operation list and client coverage in `references/api-reference.md`.
- **A person retries failed broadcast recipients in the app** ("Retry recipients"), and re-checks a campaign paused for quality there. No API call, CLI command or MCP tool does either: report the failures and the pause to the user.
- **`maxclicks audit list --api-key-id me`** (`GET /v1/audit-entries?apiKeyId=me`) shows everything your key did, and filtering by a broadcast shows why it returned to draft (`broadcast.unscheduled`).
- **Every response carries `X-Request-Id`, and an error body repeats it as `error.requestId`.** Report it with any failure you hand to a person.
- **A lift is read from its `summary`.** `final` means the window closed and the result is frozen; `collecting` numbers are provisional; `insufficient` has counts without intervals. Never call an interval that includes zero a lift.
- **Setup is ordered.** Domain, verification (DNS can take hours: call `domains verify` again later), sender, topic; `setup status` names the next. `409 domain_registration_limit` means three domains added over the API are still unverified: verify one first.
- **Preview a segment before you commit it.** `segments preview` shows the count and sample contacts and returns a `proposal` that `create` or `update` commits exactly. A condition change on a segment in use answers `segment_in_use`.
- **Writing a natural-language `requirements` field** (segments, evaluated attributes, webhook custom filters)? Read `references/requirements.md` first: how to phrase it, what is never returned, and how referenced entities get locked.

## Natural-language filters

Two operations take a plain-English `requirements` string and have an AI model generate a stored, server-side filter expression: `segments.create`, and `webhooks.create`/`webhooks.update` with a `condition` of `{ "type": "custom filter", "requirements": "..." }`. They share one rate bucket (10/minute per key), they cost credits, and they take roughly 10 to 90 seconds. The generated code is never returned; what you get back is a human-readable description to review. `references/requirements.md` is the contract.

## Working with email content

**Sending** a template (`templates send`) is covered above and in `maxclicks-email`. `maxclicks-templates` covers creating, previewing, changing and deleting a template (its content, sender, `recipientDataPath`, `expectedDataRepresentation`, `transactional` flag and `communicationTopicId`) and sending against it; `maxclicks-broadcasts` covers a broadcast's email, and `maxclicks-workflows` a workflow's steps. **Adaptyle**, the manifest/prompt/hidden-block content language layered over Liquid with MJML or HTML bodies, is `maxclicks-adaptyle`: load it when the task is writing or reasoning about the content itself.

## Building an integration

When the task is to write maxclicks into an app (not a one-off), read `references/sdks.md`, choose the SDK for the project's language, and follow the same data-model rules (discover schemas and attributes, upsert by identity, keep records flat). For webhooks you receive, verify the signature with the secret you saved at create time. For deeper questions, `maxclicks docs <topic>` prints the documentation links, `references/api-reference.md` has the full surface, `references/requirements.md` covers the natural-language fields, and the versioned contract is in the `maxclicks-openapi` repository (`openapi.yaml`). Check the matching source/release; a guessed public spec URL is not an API contract.
