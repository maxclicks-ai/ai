# maxclicks skills

Agent Skills that teach an AI agent to build on maxclicks. Each folder is one skill: a `SKILL.md` (frontmatter + instructions) plus any `references/`.

They describe the current **Public API v1 source contract: 118 functional operations across 22 resource groups**. The Node SDK wraps all of it and the CLI and MCP server nearly all of it; the entry skill records what each covers, and the other language clients are unpublished previews. The organizing principle across every skill: an agent builds a campaign end to end over the API (templates, broadcasts and workflow drafts, schemas, attributes and segments, each with its preview), stays within each key's daily caps and launches only when requested.

- `maxclicks`: the umbrella skill (auth, the shape of the surface, the data model, CLI/SDK/API map, gotchas, the natural-language `requirements` contract). Start here.
- `maxclicks-contacts`: manage contacts and objects (records) and read a contact's consent audit trail.
- `maxclicks-events`: fire events to trigger automations, and read the event history back.
- `maxclicks-email`: send templates and manage the suppression list.
- `maxclicks-templates`: create, change, preview and delete templates from raw MJML or HTML content, understand their expected data shape and recipient path, and send against them under the claim check.
- `maxclicks-adaptyle`: Adaptyle, the manifest/prompt/hidden-block content language over Liquid, with MJML or HTML bodies.
- `maxclicks-segments`: generate AI-defined contact filters from natural-language `requirements`, then count and list their contacts.
- `maxclicks-broadcasts`: create a broadcast with its email, preview its audience's eligibility, schedule, send or stop it, and read its runs and metrics.
- `maxclicks-deliverability`: add and verify the work-email domain, read sending domains (including their live DNS records), create and read sender profiles, follow a new workspace's setup status, and check sending readiness.
- `maxclicks-topics`: create and read communication topics (consent-scoped marketing groupings).
- `maxclicks-imports`: choose the app's CSV importer or a throttled, resumable `records upsert` loop; there is no public imports endpoint.
- `maxclicks-workflows`: draft a workflow step by step and publish it, trigger it, observe its runs, and pause or unpause it.
- `maxclicks-webhooks`: manage outgoing webhooks (including natural-language custom filters) and verify signatures.

These are the skill sources. Generate `.well-known/skills/index.json` with `npm run build:index`. Hosted installation at `https://maxclicks.ai/.well-known/skills/index.json` additionally requires deployment of every advertised skill/reference file. Verify those files before claiming the hosted installation works.

Install: see the [repository README](../README.md).
