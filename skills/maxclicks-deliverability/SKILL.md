---
name: maxclicks-deliverability
description: Add and verify a maxclicks sending domain (the work-email domain or a subdomain of it), read its DNS records and warm-up ramp, create and list sender profiles, read the workspace's sending health and reputation holds, and follow a new workspace's setup status. Use before sending any email from a new domain, when DNS/SPF/DKIM/DMARC setup needs checking, when sends pause for reputation or a warming domain, or when a template or broadcast needs a verified "from" address.
---

# Domains and senders in maxclicks

**Coverage:** read the `maxclicks` entry skill for current REST coverage and client limits.

Builds on the `maxclicks` skill (read it first). Domains and senders pair together: a **domain** is a business domain (`example.com`) with DNS-verified sending capability; a **sender** is a saved `{code, name}` slug on top of a verified domain (`support@example.com`, "Support Team"). A template's `from` field points at either a domain (with a manual `code`/`name`) or a saved sender. At least one verified domain is required before any email can send.

**The work-email domain is added here; any other domain in the app.** `domains create` adds the requester's own work-email domain or a subdomain of it (the registrable domain of the name must be the one of the key owner's email, or of the member who approved the connection): any other name answers `403 domain_outside_work_email`, and a member adds it in the app (`https://app.maxclicks.ai`). Adding a domain reserves that name globally and provisions AWS SES resources (an email identity, transactional and marketing configuration sets, a return-path subdomain), so the workspace holds at most 20 domains and at most 3 unverified ones added over the API (`409 domain_registration_limit`), and an API-added domain left unverified for 14 days is released. Your job: add the domain, tell the user exactly what to put in their DNS provider, verify it once the records are published, then create a sender and a topic.

## A new workspace's setup

```bash
maxclicks setup status                         # readyToSend and nextStep
maxclicks domains create mail.acme.com         # prints the DNS records to publish
maxclicks domains verify dom_01hx...           # again later while DNS propagates
maxclicks senders create --name 'Acme' --code hello --domain-id dom_01hx...
maxclicks topics create --name 'Product news'
maxclicks setup status                         # readyToSend: true
```

A person creates the workspace and authorizes the connection. Use setup status to check the verified domain, sender and topic. Follow nextStep and check readyToSend before sending.

## Domains

### List

```bash
maxclicks whoami                # confirm the space
maxclicks domains list --all
```

Each item carries `id`, `name`, `customReturnPath`, `verificationStarted`, `verifiedForSending` and `ramp`. `list` omits `records`.

### Get one, with its DNS records

```bash
maxclicks domains get dom_01hx...
```

`get` is the only place the DNS `records` array appears, and it is live-checked at request time. Each record is `{ type, name, value, priority, status }`, where `status` is one of `not started`, `pending`, `success`, `failed`, `temporary failure`. Read the failing ones back to the user verbatim (name and value are exact strings, do not paraphrase or re-case them) so they can fix just those entries at their DNS provider.

The pattern for "is this domain ready to send?":

1. `domains list` to find the domain by `name` and take its `id`.
2. `domains get <id>` and check `verifiedForSending`.
3. If it is `false`, walk the `records` array and report every record whose `status` is not `success`, with its `type`, `name`, and `value`.
4. Once the user says the records are published, `domains verify <id>` checks them now and starts verification. A domain verifies only when its **own DKIM records** resolve: a verified parent domain does not verify a subdomain.

Verification is not instant. After the records are added at the DNS provider, propagation can take minutes to hours (up to 72) before `verifiedForSending` flips to `true`, and `get` and `verify` re-check live on every call. Call `verify` again later rather than concluding from one failed check that the setup is wrong.

## Warm-up ramps

A new domain warms up from its first verification, and the warm-up belongs to its **registrable domain** (`example.com` for `mail.example.com`), shared by every subdomain in every workspace: its stage is its least advanced domain's, a newly verified subdomain joins at it, and it advances only while no workspace of it had a hold that day. So verifying more subdomains or opening another workspace does not multiply the first day's limit. `ramp` is `{ stage, capToday, remainingToday, usedLast24Hours, nextIncreaseAt }`, or null when the domain is not warming up: `capToday` and `remainingToday` are the shared limit and what is left of it, and `usedLast24Hours` is this workspace's own use. The schedule: it sends to 200 recipients in its first rolling 24 hours, then 500, 1,000, 2,000, 5,000, 10,000, 20,000 and 50,000, one stage a day while the workspace has no reputation hold and stays under the warning rates, and is uncapped after the last stage. Past today's limit a broadcast waits until its `rampWaitUntil` (nothing is lost), and a marketing template send answers `429 domain_ramp_limit` with `Retry-After`: send again with the same key then. Transactional template sends and workflow steps count toward the limit but are never refused; a broadcast is held to it whatever its `transactional` flag. Plan a large first campaign over several days.

## Sending health and reputation holds

```bash
maxclicks sending health
```

It answers the complaint and hard-bounce rates over the last 24 hours and 7 days against the thresholds, **as fractions** (0.0008 is 0.08%): the complaint rate is complaints over delivered emails, the hard-bounce rate permanent bounces over sent. It also gives `remainingComplaintBudget`, the open holds with their reasons, `providerSendingEnabled` and each domain's ramp. Complaints come from the providers' feedback loops, **which do not include Gmail**: a low rate here says nothing about Gmail, whose own Postmaster Tools are read in Google's console.

The workspace is **held** when the 7-day complaint rate reaches 0.08% (at least 2 complaints and 2,000 delivered), the 24-hour complaint rate 0.3% (at least 2 complaints), the 7-day hard-bounce rate 4% (at least 500 sent), one broadcast passes 5% hard bounces after 200 accepted, or the email provider disables sending. While a hold is open, every broadcast pauses (`pausedFor: reputation`) whatever its `transactional` flag, a marketing template send answers `409 sending_paused` with the reason, and a marketing workflow step waits; a transactional template send or workflow step continues unless the provider disabled sending. Nothing fails: held emails read `pending`. Only a workspace Admin releases a hold, in the app under Settings > Sending health, after fixing the cause: no API call, CLI command or MCP tool releases one. Tell the user the hold's reason and what to fix (a list that was not opted in, an old list full of dead addresses). A release restarts each warming domain one stage lower.

Three soft bounces in a row to the same address, with no delivery between them, suppress it (`SOFT_BOUNCE_CONSECUTIVE`); that suppression also stops transactional mail, and a workspace Admin removes it in the app.

## Senders

A sender is a convenience: a saved local-part plus display name on a domain, so content does not have to spell out `{ type: "domain", domainId, code, name }` every time.

```bash
maxclicks senders list --all
```

Each sender carries `id`, `name`, `description`, `code` (the local part), `domainId`, and `email`. There is no get-by-id: list and filter locally. `senders create --name <n> --code <local part> --domain-id <id>` adds one (`409 duplicate_sender` for an address that exists); the domain need not be verified yet, but nothing is sent from it until it is, and the first sender on the default domain becomes the default sender.

`email` is derived (`code`@domain), not a field anyone sets directly, so it changes only when the underlying `code` or `domainId` changes.

## Reading a template's sender

`templates.get` echoes the template's `from` in one of two shapes:

```jsonc
// A verified domain plus a manual local part and display name:
{ "type": "domain", "domainId": "dom_01hx...", "code": "support", "name": "Support Team" }

// A saved sender profile:
{ "type": "sender", "senderId": "send_01hx..." }
```

Both give you an id, not a human-readable address. Resolve it: `domains get <domainId>` for the first shape, or match `senderId` against `senders list` for the second. A `from` of `null` means the template falls back to the space's default sender/domain at send time.

Which sender a template or broadcast uses is set with its content, in the app or with the authoring commands (`templates create|update`, `broadcasts create|update-email`) by `senderId` or by domain and local part. See `maxclicks-templates` and `maxclicks-broadcasts`.

## Gotchas

- **Verify before you send.** `templates send` against a template whose domain is not verified (directly or through a sender on it) fails with `422 domain_not_verified`. `broadcasts send` runs its own readiness gate (`422 broadcast_invalid`, with an `issues[]` array) that includes having a usable sender. Check `verifiedForSending: true` first rather than discovering it at send time.
- **`list` omits DNS records; `get` includes them.** Do not expect `domains list` to hand you the SPF/DKIM/DMARC values, fetch the specific domain.
- **DNS propagation is not instant.** A `get` right after the records are added can still show `verifiedForSending: false` and records `pending`; re-check later rather than assuming failure.
- **Verification can go backwards.** A previously verified domain flips back to `verifiedForSending: false` if its DNS records are removed or changed at the provider. Read the current value, do not cache it across a long-running job.
- **A warming domain is not broken.** `429 domain_ramp_limit` and a broadcast's `rampWaitUntil` are the warm-up working as designed; retry after the time given, never in a loop.
- **A reputation hold is a person's call.** Report `sending health`'s hold reason; do not try to route around it by marking a broadcast transactional (it does not exempt a broadcast) or by sending from another domain.
- **Only the work-email domain is added over the API.** `domains create` takes the requester's work-email domain or a subdomain of it; for any other domain (`403 domain_outside_work_email`) point the user at `https://app.maxclicks.ai`. There is no update or delete of a domain or sender here.
- **Unverified API domains are released.** Three unverified domains added over the API block a fourth (`409 domain_registration_limit`), and each is released 14 days after it was added unless it verified. Verify one before adding another.
- **A sender's `email` is derived** (`code`@domain), not a field you set.
- **There is no get-by-id for senders.** `senders list --all` and filter client-side on `code`, `email`, or `domainId`.
