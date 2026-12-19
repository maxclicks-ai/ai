# The full loop: draft, validate, save, preview, send

End-to-end walkthrough tying this skill (content) to `maxclicks-templates` (creating a template and reading its send contract), `maxclicks-email` (sending and suppressions), and `maxclicks-contacts`/the `maxclicks` skill (schema discovery). Every step runs over the API.

## 1. Confirm the space and discover the schema

```bash
maxclicks whoami
maxclicks schemas list --type contact       # find the contact schema slug, e.g. "students"
maxclicks attributes list students          # the exact custom keys you may reference in Liquid
```

Every `{{ contact.<key> }}` you plan to write must resolve against a real base field or a key that shows up here. Do not guess.

## 2. Decide the data representation and recipient path

List every property your content needs, then write out the `expectedDataRepresentation` the template will need. A single `contact` record property is the common case; add `json` properties for anything else (an order, a cart, a featured article) and `record`+`isArray: true` properties for lists of related records (top picks, recent orders). `recipientDataPath` points at whichever property is the contact or bare email address the send actually goes to, almost always `["contact"]`.

This is not decoration: it is the contract `templates send` validates every payload against, and the reason a `{{ }}` reference resolves at send time. It goes into `templates create` with the content.

## 3. Decide transactional vs marketing, and the topic

`transactional: true` only for messages the recipient needs whatever their consent (receipts, password resets, account notices): a transactional email reaches contacts who unsubscribed or complained and suppressed addresses, erasure stops included, and only bounces stop it; `transactional: false` plus a communication topic for anything that requires marketing consent (newsletters, promotions, digests). `maxclicks topics list --all` gives you the space's topics. This is a property of the template, decided once, not something a caller can override per send (see the main SKILL.md Section 8).

## 4. Write the content

Pick `bodyFormat: "mjml"` or `"html"` (Section 7 of the main SKILL.md, and `mjml-and-html.md`), then write `subject` and `body`: deterministic Liquid for anything known and mechanical, prompt tags only where wording genuinely benefits from judgment, hidden blocks for static boilerplate. Start from one of the six templates in `examples.md` and adapt it rather than writing from a blank page.

## 5. Validate by inspection, then save it

Run the checklist in the main SKILL.md Section 9 (unique hidden ids, prompt count and nesting within limits, manifest at the very start if present, every delimiter closed, every `{{ }}` reference declared), then save the template:

```bash
maxclicks templates create --data '{"name":"Welcome","transactional":false,"communicationTopicId":"top_01hx...",
  "from":{"type":"sender","senderId":"snd_01hx..."},
  "expectedDataRepresentation":[{"key":"contact","type":"record","schema":"students"}],"recipientDataPath":["contact"],
  "sampleData":{"contact":{"id":"con_sample_sam","fullName":"Sam Rivera","firstName":"Sam","lastName":"Rivera","avatarUrl":null,"userId":null,"email":"sam@example.com","phone":null,"subscriptions":["email"],"topicIds":[],"notes":null,"tags":[]}}}' \
  --body-file welcome.mjml --subject '<<<Write a short, warm subject welcoming {{ contact.firstName }}.>>>'
```

`sampleData` must be made up: it is not erased with a contact, so a contact's address in it answers `400 sample_data_not_synthetic`. A record in it is whole: a contact carries `id`, `fullName`, `firstName`, `lastName`, `avatarUrl`, `userId`, `email`, `phone`, `subscriptions`, `topicIds`, `notes` and `tags` (null or empty where it has none) and every custom attribute that is not nullable; a missing field answers `400` naming it. Invalid content answers `400 invalid_content` and nothing is written; the answer's `readiness` reports the sample render.

## 6. Preview, then send it for real

```bash
maxclicks templates preview <templateId> --contact <contactId> --judge   # renders for a real recipient, writes nothing
maxclicks templates send <templateId> --data '{"contact":{"email":"ada@example.com"}}'
```

The preview shows the rendered email, whether the send would reach the recipient (and every reason it would not), the cost estimate and, with `--judge`, the claim check result.

`send` returns `{ emailId, status, error }`, with warnings alongside `data` (see `maxclicks-email`; the CLI prints it with the `idempotencyKey` it used and exits 1 on `failed`). `sent` means provider acceptance, not delivery. HTTP 200 `failed` may include an unknown provider outcome; preserve the email id and original operation key and reconcile before sending again. Pre-send validation/eligibility failures use HTTP errors. A template without an email channel can return null result fields. Sending upserts the `contact` (and any other record properties) inside `--data` as a side effect, keep that payload to identifiers plus fields you actually want written (see `maxclicks-contacts` for the identity cascade).

## 7. Iterate

Edit the content, the data representation, the recipient path, the transactional flag or the topic with `maxclicks templates update <templateId> ... --if-content-revision <contentRevision>`, the revision you last read (`409 template_changed` when someone changed it since). Edits are live: the next send uses that content. Re-run `get` after any edit, since a changed `expectedDataRepresentation` changes what your payload must satisfy. For a variant to A/B against, create a second template rather than mutating the one already in use.

## Where this hands off

- **`maxclicks-templates`**: creating, previewing and changing a template, and reading its send contract (`expectedDataRepresentation`, `recipientDataPath`, `from`, `transactional`).
- **`maxclicks-email`**: `send` and suppressions.
- **`maxclicks-contacts`**: schema/attribute discovery, the record identity cascade, and what happens when `send` upserts a record as a side effect.
- **`maxclicks` skill's `references/requirements.md`**: if you also need a segment or a webhook filter to route these emails, not this skill's concern, but the same natural-language-`requirements` discipline applies there.
