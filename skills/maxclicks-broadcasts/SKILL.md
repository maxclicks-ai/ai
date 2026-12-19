---
name: maxclicks-broadcasts
description: Create a maxclicks broadcast with its email, preview it with its audience's eligibility, point it at its audience, schedule, send or stop it, and measure the result, its lift against a holdout included. Use for "build and send this newsletter/promo now or at a time", "stop that campaign", retargeting a broadcast at a segment, or reporting on a mass send's opens, clicks, and bounces.
---

# Creating, previewing, sending, and measuring broadcasts in maxclicks

**Coverage:** read the `maxclicks` entry skill for current REST coverage and client limits.

Builds on the `maxclicks` skill (read it first) and, for the audience, the `maxclicks-segments` skill. A **broadcast** is a one-shot mass email to a contact schema's audience.

A broadcast can be created, previewed and sent over the API. A live write can send email, start a workflow or activate a webhook immediately. Act only on explicit launch instructions. Keep drafts and previews unsent. Retry the same operation with the same idempotency key and inputs.

## Step 0: Create the broadcast with its email

```bash
# Copy a template's email whole (content, sender, CC, BCC, reply-to, transactional, topic, AI settings):
maxclicks broadcasts create --data '{"name":"Spring sale","contactSchema":"customers","audience":{"type":"segment","segmentId":"seg_01hx..."}}' \
  --from-template tmpl_01hx...

# Or write the email here, from raw MJML or HTML:
maxclicks broadcasts create --data '{"name":"Spring sale","contactSchema":"customers","audience":{"type":"all"},
  "email":{"transactional":false,"communicationTopicId":"top_01hx...","from":{"type":"sender","senderId":"snd_01hx..."},
  "sampleData":{"customers":{"id":"con_sample_sam","fullName":"Sam Rivera","firstName":"Sam","lastName":"Rivera","avatarUrl":null,"userId":null,"email":"sam@example.com","phone":null,"subscriptions":["email"],"topicIds":[],"notes":null,"tags":[]}}}}' --body-file sale.mjml --subject 'Spring sale, {{ customers.firstName }}'
```

`create` writes a draft and schedules nothing. A template whose data is not exactly one contact of the broadcast's schema answers `422 invalid_template`; a segment of another schema `400 invalid_broadcast`.

- **`transactional`**: Only for messages the recipient needs whatever their consent (a receipt, a password reset). A transactional email reaches contacts who unsubscribed or complained and suppressed addresses, erasure stops included; only bounces stop it. Whoever writes the content sets it. A newsletter or a promotion is marketing, with a topic. Marking an email transactional does not exempt a broadcast from a reputation hold or a domain ramp: every broadcast is a bulk send.
- **The data key.** A broadcast's email addresses its recipient by the contact schema's slug made an identifier (`customers` gives `{{ customers.firstName }}`, never `{{ contact.firstName }}`); `broadcasts get-email` returns it as `dataKey`.
- **`sampleData`** must be made up, never a real person's: one whole invented contact under the data key: `id`, `fullName`, `firstName`, `lastName`, `avatarUrl`, `userId`, `email`, `phone`, `subscriptions`, `topicIds`, `notes` and `tags` (null or empty where it has none) and every custom attribute that is not nullable; a missing field answers `400` naming it. A contact's address answers `400 sample_data_not_synthetic`. Without it the sample is generated (an AI call).
- The email carries **no CC, BCC or reply-to** unless it is copied from a template, which keeps exactly the addresses a member set there. Only a member adds one, in the app.

Read and change the email with `get-email` and `update-email`, under `maxclicks-templates`' rules: complete content, `--if-content-revision` with the `contentRevision` you read (`409 template_changed` when stale), `--convert-rich-to-raw` for raw content over a rich-editor email. A scheduled broadcast answers `409 broadcast_armed`: stop it, edit, then send it again. One that started sending answers `409 broadcast_already_sending`.

`delete` removes a draft that was never prepared for sending, with its email, at once and without pausing the workspace. A scheduled broadcast answers `409 broadcast_armed` (stop it first), a started one `409 broadcast_already_sent`, and a campaign prepared for sending `409 broadcast_prepared`: deleting it erases recipient data, so a member deletes it in the app.

## Preview before you send

```bash
maxclicks broadcasts preview bc_01hx...                    # up to 3 contacts picked from the audience
maxclicks broadcasts preview bc_01hx... --contact con_01hx... --judge
```

Use a preview to check rendered content, eligibility and cost before sending. A preview writes nothing and cannot prove delivery.

## Estimate the cost before sending

```bash
maxclicks broadcasts estimate bc_01hx...                   # renders nothing, spends no credit, reads no recipient
maxclicks pricing                                          # the price list and the pricing mode in force
```

`estimate` answers the preview's `estimate` without rendering a sample: it measures the email from the template's stored sample data and never reads a contact's record (without sample data the content counts as `recipient-dependent`, reason `template_sample_data_missing`). Renders are counted from the audience's matched contacts as a maximum, because eligibility, the holdout and a pilot stop only lower it; with a holdout plan the reasons name its share and the expected renders. Email overage is counted in envelope recipients, as the preview counts them. `cost.pricing.mode` is `cost plus` until a flat price per render is published: each AI generation is billed at its cost times `costMultiplier`, so content that renders per recipient has no bound and `cost.maximumTotalCredits` is `null`. Under a flat price, `pricing.price` is the price per render and `maximumTotalCredits` bounds the send. Tell the user the figure the estimate states and its reasons; never present `knownSubtotalCredits` as the whole cost. API and MCP calls carry no per-call fee; you pay for what they do (renders, previews, sends), within your keys' daily caps.

## Step 1: Find the broadcast and check its state

```bash
maxclicks whoami
maxclicks broadcasts list --all
maxclicks broadcasts get bc_01hx...
```

`get` returns the state that decides everything you can do next:

- **`schedulingStatus`**: `none`, `draft`, `send now`, or `send at`. The last two mean the sending pipeline has it; treat the broadcast as immutable from then on.
- **`hasContent`** (boolean): whether it has an email. `false` means `send` will be rejected by the readiness gate. Read the email itself with `get-email`; `readiness` and `contentRevision` summarize it here.
- **`audience`**: `{ "type": "all" }`, `{ "type": "segment", "segmentId": "..." }`, or `{ "type": "custom filter", "requirements": "...", "conditionDescriptionMarkdown": "..." }`. The custom filter's `requirements` and human-readable condition are readable, so you can report exactly who a broadcast targets; the generated expression itself stays server-side.
- **`contactSchemaId`/`contactSchemaSlug`**, **`scheduledFor`**, **`sendingStartedAt`**, **`sendingFinishedAt`**, **`failureReason`**.
- **`pausedFor`** and **`pauseReason`**: null, or why a started send is paused and what releases it. `credits` resumes on its own once credits are added; `quality review`, `quality failure` and `quality recheck` need a person in the app's Quality review; `content expired` means the campaign's emails state time-relative facts (days since signup, the send date) and their send drifted more than 12 hours past the time those facts were computed for, so it stopped rather than send stale numbers. `reputation` means the workspace's sending reputation is held (complaint or bounce rates past the pause thresholds, or the provider disabled sending): it paused without failing a recipient, whatever its email's `transactional` flag, and only a workspace Admin releases the hold, in the app under Settings > Sending health (`maxclicks sending health` shows it). Resuming any pause is a person's action in the app (Re-check campaign for `content expired`); report the reason rather than retrying `send`.
- **`rampWaitUntil`**: null, or when a sending domain that is still warming up sends the campaign's next recipients. A new domain sends to 200 recipients in its first 24 hours, rising one stage a day; the rest of the campaign waits and goes out then, with nothing lost.

## Step 2: Retarget or reschedule

```bash
maxclicks broadcasts update bc_01hx... --data '{"audience":{"type":"all"}}'
maxclicks broadcasts update bc_01hx... --data '{"audience":{"type":"segment","segmentId":"seg_01hx..."}}'
maxclicks broadcasts update bc_01hx... --data '{"name":"July product update v2","scheduledFor":null}'
```

Only `name`, `description`, `audience`, and `scheduledFor` are updatable, and at least one must be present. The two audience shapes above are the only ones settable here: everyone in the broadcast's contact schema, or a saved segment (find one with `maxclicks segments list --all`, see `maxclicks-segments`).

A **`custom filter` audience is set in the app**, where the person sending reviews the generated condition before it selects the recipients of a mass send. If a task asks for a one-off natural-language audience, either point the user at the app or save a reusable segment instead and set it here by `segmentId`.

`update` changes the audience or scheduled time of an armed campaign immediately. Use `send` to arm a draft. Preserve the same idempotency key when retrying.

## Step 3: Send

```bash
# Send now:
maxclicks broadcasts send bc_01hx...

# Schedule for later:
maxclicks broadcasts send bc_01hx... --data '{"scheduledFor":"2026-08-01T14:00:00Z"}'
```

`send` moves the broadcast to `send now`/`send at` and answers `202`; the actual sending is asynchronous. It runs the same readiness gate the app enforces before letting a broadcast go out: missing content, no verified sender, empty audience, and so on. The CLI prints `{ idempotencyKey, broadcast }`; the API requires that key.

Recipients are counted as envelopes: each contact once plus once per CC and BCC address the email copies, and the threshold adds the same requester's other broadcasts of the same content in the last 24 hours. Splitting an audience into smaller broadcasts does not avoid it.

Daily caps apply when scheduling and again at send time. Check the remaining send and AI budget. After a cap refusal, wait for the reset at 00:00 UTC or ask an Admin to change the limit.

## Stopping a send

```bash
maxclicks broadcasts stop bc_01hx...
```

Use `stop` to cancel a scheduled broadcast or stop further sending. Sent email cannot be recalled. Send again only on explicit instruction. Resolve quality holds in the app.

**The gate can reject with `422 broadcast_invalid`, carrying `issues[]`.** Read every issue in the array (there can be more than one problem at once) and fix each before retrying; this is a normal validation result, not a transient error. Content issues are fixed with `update-email`; a sender or domain that is not set up is fixed in the app.

## Step 4: Measure

```bash
maxclicks broadcasts runs bc_01hx... --all       # one reduced run record per recipient contact
maxclicks broadcasts metrics bc_01hx...          # aggregated sent/delivered/opens/clicks/bounces
```

A run carries `contactId` (null once the contact was deleted), `erased`, `contactEmail`, `status` (`sent`, `failed`, or `pending`), `failureReason`, and an `email` object (`id`, `sentAt`, `opensCount`, `clicksCount`, `bounced`, `complained`) or `null`.

For one recipient's full outcome, read the email: `maxclicks emails get <email.id>` returns dispatch (accepted or refused, with a stable failure `code`), provider acceptance, delivery, the bounce type and enhanced status code, complaint, opens and clicked links, never the content. `maxclicks emails list --origin-type broadcast --origin-id bc_01hx... --status bounced --all` lists every bounced email of the campaign.

`metrics` returns `email` with `sent`, `delivered`, `bounced`, `deliveryDelays`, `rejected`, `failed`, `complained`, `unsubscribed`, `opens`, `uniqueOpens`, `clicks`, `uniqueClicks`. The `email` key is **omitted entirely** when the broadcast never had content, so check for it rather than assuming zeros.

## Measure lift against a holdout

```bash
maxclicks broadcasts update bc_01hx... --data '{"holdout":{"percent":10},"conversion":{"event":"purchase","windowHours":168}}'
maxclicks broadcasts lift bc_01hx...       # before the send: planning; afterwards: the lift and its summary
```

A holdout keeps a share of the eligible recipients (1% to 50%) out of the send, one group per address, so the same address never gets the email through a second contact. `conversion` names a native event schema (id or slug) and a window of 24 to 720 hours; nobody is held out until both are set. Setting the plan never arms the broadcast, and it is refused once sending started (`409 broadcast_already_sending`), for a transactional email and for a collected event (`400 invalid_broadcast`).

`lift` answers `{ lift, planning }`. Before the send, `planning` gives the audience, how many would be held out and the smallest absolute lift the test could detect at the baseline rate it states: say so when the audience is too small to show a realistic effect. Afterwards `lift` holds each group's `assigned`, `converted` and `rate` with its interval, `absoluteLift` and `relativeLift` with their intervals, a `pValue`, and `summary`. Rates and lifts are fractions (0.018 is 1.8 points). The window starts at the first accepted send and ends `windowHours` after the last, so a campaign the ramp spreads over days gives everyone the whole window. Only native events fired with a `contactId` count, and only when both their `occurredAt` and the time maxclicks received them fall inside the window: fire the conversion from your server with the contact's id when it happens.

`status`: `disabled` (no complete plan), `not_started`, `collecting` (provisional), `final` (frozen, never changes again), `insufficient` (a group too small: counts without intervals). **Report `summary`, which never claims a lift whose interval includes zero, and never claim one yourself from the numbers.** A new marketing broadcast may already carry the workspace's default share (`whoami`'s `space.defaultHoldout`, set only by an Admin in the app); it holds nobody out until you set its conversion.

## Gotchas

- **Read and change the email with `get-email` and `update-email`, never with `update`.** `update` changes only the name, description, audience, schedule and measurement plan.
- **A `custom filter` audience can be read but not set.** `update` accepts only `all` and `segment`. Reach for a saved segment when you need a filter over the API.
- **`send`'s 422 gate carries an array, not a single error.** `broadcast_invalid` issues can include several simultaneous problems (no content, no audience, sender not verified); fix all of them, not just the first.
- **`update` is rejected once sending has started** (`409 broadcast_already_sending`). Once a broadcast is `send now`/`send at` and picked up by the pipeline, treat it as immutable; a follow-up send is a new broadcast.
- **`202` means accepted, not delivered.** Sending is asynchronous and per-recipient; poll `runs`/`metrics` and the email reads for what actually happened.
- **A scheduled campaign's time-relative facts are computed for its send time**, even when its emails are prepared hours ahead. If the send slips more than 12 hours, it pauses as `content expired` instead of sending them; a person re-checks it in the app.
- **Metrics and runs are read-only observability**, not a retry mechanism; a `failed` run does not automatically retry. A person retries failed recipients in the app ("Retry recipients"); no API call, CLI command or MCP tool does, so report the failed recipients and their reasons to the user.
- Keep stopped broadcasts stopped until explicitly asked to send again.
- **A held workspace starts no campaign.** While a reputation hold is open, a broadcast you send or schedule pauses as `reputation` before it renders anything, so it spends no credits, and one already sending parks. Check `maxclicks sending health` before a large send: a campaign larger than a warming domain's limit for today goes out over several days.
- **A cap refusal is not transient.** `api_key_send_cap_reached` and `api_key_ai_spend_cap_reached` last until 00:00 UTC or an Admin's raise; do not retry in a loop.
- Check the error code and current campaign status before retrying. A send that already started cannot be edited.
