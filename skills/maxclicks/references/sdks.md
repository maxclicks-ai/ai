# maxclicks SDKs

maxclicks publishes one language client, the Node.js SDK (`maxclicks` on npm), plus the browser client (`@maxclicks/browser`), the CLI (`maxclicks-cli`) and the MCP server (`maxclicks-mcp`), all on npm since 29 October 2026. The Node SDK follows the current REST contract and implements every operation, including event readiness, server-side identity changes, record-deletion status and workflow-history paging. The Python, Go, PHP, Ruby, Java, Rust and Elixir clients are unpublished previews built against the 13 August 2026 operation set: they lack those four newer capabilities, and the current API refuses their record delete, which sends no deletion key, and any template send made without an idempotency key.

**Installation:** `npm install maxclicks` for Node and `npm install @maxclicks/browser` for the browser; `npm install -g maxclicks-cli` for the CLI, and `npx -y maxclicks-mcp` runs the MCP server locally. The previews are not on PyPI, Packagist, RubyGems, Maven Central, crates.io or Hex, so a package there under a maxclicks name is not an official release. Use a preview from its source only to evaluate it, and check each method against the contract. `@maxclicks/ai` is private skill/plugin content, not a runtime AI SDK.

Use application-language code or direct HTTP; do not shell out to the CLI from an application. For the current wire contract, `references/api-reference.md` takes precedence over an older SDK return type.

## Differences to check before using a client

- The REST server accepts `Idempotency-Key` on 37 operations and requires it on `templates.send`, `records.delete`, `records.batchUpsert`, `contacts.erase` and the go-live writes (`broadcasts.send`, `workflows.publish`, `workflows.unpause`, `webhooks.create`, and `broadcasts.update` and `webhooks.update` when they go live). The Node client accepts `{ idempotencyKey }` on all 37 and generates a key for those that require one when none is passed; a generated key covers only that call's own retries, so pass your own when you may retry later. `apiKeys.create` sends its creation identity only when given and is never retried. The previews expose different subsets and send no key on the go-live writes, which the API now refuses; inspect their method signatures. Direct HTTP covers supported server operations that lack a client option.
- Template sends return `emailId`, `status` and `error`; HTTP 200 `failed` can include unknown provider outcomes, so preserve the original operation and reconcile before a replacement send. The PHP and Ruby previews discard the send body.
- Node `events.fire` returns the acceptance receipt (`id`, `eventId`, `isDuplicate`, `readinessAtAcceptance`); `events.status(schema, id)` reads readiness. `eventIdentities.identify(input)` binds or unbinds a browser identity, `records.delete` returns the deletion operation that `records.getDeletion` and `records.cancelDeletion` follow, and `workflows.getRun(id, runId, { historyBefore })` pages step history.
- Node errors carry `requestId`, `issues` and the idempotency key where applicable.
- Node has `apiKeys`, `auditEntries` and `setup` resources.
- A call over the key's daily caps throws `MaxclicksSpendCapError` (code `api_key_ai_spend_cap_reached` or `api_key_send_cap_reached`, with `capKind`, `cap`, `used` and `resetsAt`) at once and is never retried; the client cuts any other `Retry-After` sleep to a minute. With another client, never sleep a cap refusal's `Retry-After`: it points at 00:00 UTC.
- Node warnings are delivered via the `onWarning` callback, not attached to an individual returned record. Ordinary offset lists return a `Page` with `.all()`, which stops at the 10,000-row offset cap. `records.list(schema, { pagination: 'cursor' })`, `segments.listContacts(id, { pagination: 'cursor' })`, `emails.list()` and `auditEntries.list()` return a `CursorPage`, which iterates with `for await` past any size. `events.list` returns its plain cursor envelope.

## Node / TypeScript (`maxclicks`, npm)

```ts
import { Maxclicks, MaxclicksError, MaxclicksNotFoundError } from 'maxclicks'

const mc = new Maxclicks(process.env.MAXCLICKS_API_KEY!)

const me = await mc.me()
const contact = await mc.records.upsert('students', { email: 'ada@example.com', firstName: 'Ada' })
await mc.events.fire('purchase-completed', { eventId: 'ord_123', amount: 42 })
const result = await mc.templates.send(templateId, { data: { contact: { email: 'ada@example.com' } } })
if (result.status === 'failed') console.error(result.error)

// Offset lists return a Page, capped at 10,000 rows; a CursorPage walks a list of any size.
for await (const record of await mc.records.list('students', { pagination: 'cursor' })) console.log(record.id)
const people = await mc.contacts.findByEmail('ada@example.com') // every contact schema, no write
if (result.emailId) console.log((await mc.emails.get(result.emailId)).status)

try {
  await mc.records.get('students', 'missing')
} catch (e) {
  if (e instanceof MaxclicksNotFoundError) { /* 404 */ }
}
```

Errors throw a typed `MaxclicksError` subclass. Inspect the status, code, message and request ID. Reuse the original operation key when retrying.

## Python preview (source only, not on PyPI)

```python
from maxclicks import Maxclicks, MaxclicksNotFoundError

client = Maxclicks()  # reads MAXCLICKS_API_KEY
client.records.upsert("students", {"email": "ada@example.com", "firstName": "Ada"})

for record in client.records.list("students"):  # iterates all pages
    print(record["id"])

client.events.fire("purchase_completed", {"eventId": "evt_123", "amount": 49.0})
result = client.templates.send("tpl_welcome", data={"contact": {"email": "ada@example.com"}}, idempotency_key="send-42")
```

Snake_case methods; typed exceptions; zero required deps (stdlib `urllib`); ships `py.typed`. Check each method's `idempotency_key` parameter; it does not imply support for every current REST write.

## Go preview (source only, no tagged release)

```go
client := maxclicks.New(maxclicks.WithAPIKey(os.Getenv("MAXCLICKS_API_KEY")))
ctx := context.Background()

contact, err := client.Records.Upsert(ctx, "students", maxclicks.RecordInput{"email": "ada@example.com"})
var apiErr *maxclicks.APIError
if errors.As(err, &apiErr) { /* apiErr.Status, apiErr.Code */ }

res, err := client.Templates.Send(ctx, templateID, map[string]any{"contact": map[string]any{"email": "ada@example.com"}},
    maxclicks.WithIdempotencyKey("send-42"))
```

Standard library only; `(T, error)` returns; `context.Context` first; iterators for pagination. Per-call `RequestOption`s carry the idempotency key.

## PHP + Laravel preview (source only, not on Packagist)

```php
$mc = new Maxclicks\Maxclicks(getenv('MAXCLICKS_API_KEY'));
$contact = $mc->records->upsert('students', ['email' => 'ada@example.com', 'firstName' => 'Ada']);
echo $contact['favoriteColor'];   // unknown custom keys are preserved
$mc->templates->send('tpl_welcome', ['contact' => ['email' => 'ada@example.com']], 'send-42');
```

PHP 8.1+, PSR-18 HTTP, typed exceptions. Laravel: the package auto-registers a `Maxclicks` facade and a `config/maxclicks.php`; set `MAXCLICKS_API_KEY` in `.env`. Note `templates->send()` returns void.

## Ruby preview (source only, not on RubyGems)

```ruby
client = Maxclicks::Client.new(api_key: ENV["MAXCLICKS_API_KEY"])
contact = client.records.upsert("students", { "email" => "ada@example.com" })
client.records.list("students").each { |record| puts record.id }   # auto-pages
client.templates.send_template("tpl_welcome", data: { "contact" => { "email" => "ada@example.com" } },
                               idempotency_key: "send-42")
```

Ruby 2.7+. `send_template` is the primary name (`send` is aliased, since `send` is a core Object method); it returns void.

## Java preview (source only, not on Maven Central)

```java
Maxclicks mc = Maxclicks.builder().apiKey(System.getenv("MAXCLICKS_API_KEY")).build();
MaxclicksRecord contact = mc.records().upsert("students", Map.of("email", "ada@example.com", "firstName", "Ada"));
TemplateSendResponse result = mc.templates().send(templateId, Map.of("contact", Map.of("email", "ada@example.com")), "send-42");
```

Java 17+, `java.net.http`; unchecked `MaxclicksException` hierarchy; `Page<T>` is `Iterable<T>`; typed accessors like `getString(key)` for custom attributes.

## Rust preview (source only, not on crates.io)

```rust
let client = maxclicks::Client::new(std::env::var("MAXCLICKS_API_KEY")?)?;
let contact = client.records().upsert(
    "students",
    &serde_json::json!({ "email": "ada@example.com", "firstName": "Ada" }),
    None, // optional Idempotency-Key
)?;
for record in client.records().list_all("students") { println!("{}", record?.id); }
```

`reqwest` blocking; `Result<T, MaxclicksError>` via `thiserror`; `serde` models with `#[serde(flatten)]` for custom keys. Supported methods take an explicit `Option<&str>` idempotency argument; check the installed signature.

## Elixir preview (not on Hex, source not public)

```elixir
client = Maxclicks.new(api_key: System.get_env("MAXCLICKS_API_KEY"))

{:ok, me} = Maxclicks.me(client)
{:ok, contact} = Maxclicks.Records.upsert(client, "students", %{"email" => "ada@example.com", "firstName" => "Ada"})
{:ok, result} =
  Maxclicks.Templates.send(client, template_id, %{"contact" => %{"email" => "ada@example.com"}},
    idempotency_key: "send-42"
  )
```

Elixir 1.15+. `{:ok, result}` / `{:error, %Maxclicks.Error{}}` with `!` variants that raise; lazy `Stream` auto-pagination; swappable transport (Finch by default, with its own pool, so nothing goes in your supervision tree).

## Choosing

- Writing into an app: the Node.js SDK, or direct HTTP from any other language. The previews lag the contract.
- One-off terminal or agent task: the `maxclicks` CLI (`npm install -g maxclicks-cli`) for the commands it implements, or direct HTTP. The public form and email endpoints have no CLI command.
- Connect to `https://mcp.maxclicks.ai/mcp` with OAuth, or use `npx -y maxclicks-mcp` with an API key.

All SDKs preserve unknown custom-attribute keys on records and events, so schema-specific fields round-trip even where the SDK has no typed field for them.
