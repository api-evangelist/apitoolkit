# APIToolkit (Monoscope)

<!-- API-EVANGELIST-PROVENANCE:BEGIN -->
> ### About this repository
>
> **This is not our API.** This repository is an independent, third-party profile of a company's
> **publicly available** API surface, maintained by [API Evangelist](https://apievangelist.com).
> API Evangelist does not operate, host, resell, or support this company's APIs, and is not
> affiliated with or endorsed by the company unless stated on the profile.
>
> **Where the information came from.** Everything here is assembled from material a member of the
> public can reach with a browser and no credentials — the company's own website, developer portal
> and documentation, the specifications it publishes for public use (OpenAPI, AsyncAPI, JSON Schema,
> `apis.json`, `llms.txt` and similar), its public repositories, and its public status, pricing and
> changelog pages. **Nothing here is obtained by breaching a system, defeating an access control, or
> using credentials of any kind.**
>
> **The rating is an independent assessment.** The Kin Score and Agent Readiness rating are
> independently calculated scores of a company's *public* API artifacts, produced by API Evangelist
> against a published rubric. They are not certifications, endorsements, security assessments, or
> audits, and they score published artifacts — not the quality, safety, or security of the software.
>
> **Corrections, re-scores, and removal are free.** No partnership, contract, or purchase is
> required, and you do not need to justify the request.
>
> - **Something wrong?** Open an issue on this repository, or email
>   [info@apievangelist.com](mailto:info@apievangelist.com).
> - **Published something new?** Ask for a re-score and we will re-run the rating.
> - **Want the listing taken down?** Say so and we will honor it. The profile is reduced to your
>   company name, a factual description, and a link to your own site, and the company is recorded as
>   **unrated** — never scored zero for having asked.
>
> **Response times.** Acknowledgement within **one business day**; removal or restriction within
> **two business days**; corrections and re-scores within **five business days**.
>
> **Not from the company, and here with a question?** You are welcome here — we would rather be the
> front line and point you the right way than have a good report go nowhere. What this repository
> can answer is narrow, though, so it is worth knowing who you are actually looking for:
>
> - **A question about how the API works, an account, billing, or a bug in the service** — that is
>   the company's own support, not us. We profile this API; we do not operate it and cannot see
>   your account.
> - **A bug in an open-source project we only catalog** — file it on that project's own repository.
>   This has happened with a real and correct bug report that reached us instead of the people who
>   could fix it, which helped nobody.
> - **Anything about this listing itself** — the description, the tags, the rating, a missing or
>   wrong artifact — is ours. Open an issue here.
> - **Not sure, or something general about API Evangelist or APIs.io** — open an issue on the
>   [APIs.io Inbox](https://github.com/api-search/inbox) and we will route it.
>
> **This repository contains no software, and we will never ask you to download anything.** There is
> no build, release, installer, or binary here — only text and machine-readable API descriptions, so
> there is nothing here that can be "corrupt" or need "repairing". Any issue, comment, or email
> claiming otherwise and offering a download link is not from us and is hostile. Do not follow the
> link; it is a lure. Report it to GitHub and, if you like, tell us at
> [info@apievangelist.com](mailto:info@apievangelist.com) so we can take it down.
>
> **On a security or compliance team?** Email
> [info@apievangelist.com](mailto:info@apievangelist.com) with *security* in the subject line and
> you will get a person, not a form. We will tell you exactly which public URLs this profile was
> built from so your team can see the same surface we did, and we will take the listing down on
> request while you work through it.
>
> Full detail: **[Where this data comes from](https://apievangelist.com/about/where-our-data-comes-from)**
<!-- API-EVANGELIST-PROVENANCE:END -->

APIToolkit (now Monoscope) is an open-source-friendly API observability and monitoring platform that helps teams find and fix production issues before customers notice. It unifies logs, traces, metrics, errors, monitors, and session replay across 17+ framework SDKs and 780+ OpenTelemetry integrations. The platform exposes a REST API (api.monoscope.tech/api/v1) for programmatic access to metrics, telemetry schema, and monitors, plus a hosted MCP server with ~50 auto-derived tools and workflow tools (analyze_issue, find_error_patterns, search_events_nl) and four Claude Code skills (investigate, triage, kql-reference, instrument) so agents can drive observability from the terminal or any LLM client. The apitoolkit.io domain now redirects to monoscope.tech.

**Areas:** AI Observability · API Analytics · API Catalog · API Management · API Monitoring · API Testing · Breaking Changes · CLI · Debugging · Developer Tools · Error Tracking · LLM Observability

## APIToolkit (Monoscope) on APIs.io

Everything profiled for APIToolkit (Monoscope) is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/apitoolkit/](https://apis.io/providers/apitoolkit/)** — or go straight to one of the APIs or properties below.

### APIs (7)

- [Monoscope MCP Server](https://apis.io/apis/apitoolkit/monoscope-mcp/) — Hosted Model Context Protocol endpoint exposing approximately 50 auto-derived REST tools plus workflow tools (analyze_issue, find_error_patterns,…
- [Monoscope CLI](https://apis.io/apis/apitoolkit/monoscope-cli/) — Terminal-based client for Monoscope. Same auth, same primitives, same JSON as the REST API and MCP server. Drives investigate, triage, KQL, and…
- [Testkit (YAML API Testing DSL)](https://apis.io/apis/apitoolkit/testkit/) — MIT-licensed Rust testing tool by the APItoolkit/Monoscope team that uses a simplified YAML DSL for defining API test scenarios and browser automation.…
- [TimeFusion (Timeseries Engine)](https://apis.io/apis/apitoolkit/timefusion/) — Rust-based timeseries database for events, logs, traces, and metrics using a PostgreSQL dialect over S3 / Delta Lake storage. Underpins Monoscope's…
- [APIToolkit (Monoscope) Metrics API](https://apis.io/apis/apitoolkit/apitoolkit-metrics-api/) — Query timeseries and aggregate metric data.
- [APIToolkit (Monoscope) Monitors API](https://apis.io/apis/apitoolkit/apitoolkit-monitors-api/) — List monitors and their evaluation status.
- [APIToolkit (Monoscope) Schema API](https://apis.io/apis/apitoolkit/apitoolkit-schema-api/) — Retrieve telemetry field schema for a project.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [APIToolkit (Monoscope) Agentic Access](https://apis.io/agentic-access/apitoolkit/apitoolkit-agentic-access/)

#### JSON Schema (6)

The data models the API reads and writes.

- [MetricsResponse](https://apis.io/schemas/apitoolkit/apitoolkit-metrics-response/)
- [MonitorsResponse](https://apis.io/schemas/apitoolkit/apitoolkit-monitors-response/)
- [SchemaResponse](https://apis.io/schemas/apitoolkit/apitoolkit-schema-response/)
- [MetricPoint](https://apis.io/schemas/apitoolkit/monoscope-platform-metric-point/)
- [Monitor](https://apis.io/schemas/apitoolkit/monoscope-platform-monitor/)
- [SchemaField](https://apis.io/schemas/apitoolkit/monoscope-platform-schema-field/)

#### JSON Structure (2)

Data models expressed in JSON Structure.

- [Monoscope Platform Metric Point Structure](https://apis.io/json-structure/apitoolkit/monoscope-platform-metric-point-structure/)
- [Monoscope Platform Monitor Structure](https://apis.io/json-structure/apitoolkit/monoscope-platform-monitor-structure/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Apitoolkit Context](https://apis.io/jsonld/apitoolkit/apitoolkit-context/)

#### Vocabulary (1)

The provider's domain terms, defined.

- [APIToolkit (Monoscope) Vocabulary](https://apis.io/vocabularies/apitoolkit/apitoolkit-vocabulary/)

#### Examples (4)

Example requests and responses.

- [Monoscope Platform Gettelemetryschema Example](https://apis.io/examples/apitoolkit/monoscope-platform-getTelemetrySchema-example/)
- [Monoscope Platform Listmonitors Example](https://apis.io/examples/apitoolkit/monoscope-platform-listMonitors-example/)
- [Monoscope Platform Monitor Example](https://apis.io/examples/apitoolkit/monoscope-platform-monitor-example/)
- [Monoscope Platform Querymetrics Example](https://apis.io/examples/apitoolkit/monoscope-platform-queryMetrics-example/)

#### Collections (7)

Postman and Open Collection request collections.

- [Monoscope Platform Metrics API](https://apis.io/collections/apitoolkit/open-apitoolkit-metrics-api/)
- [Monoscope Platform Metrics Monitors API](https://apis.io/collections/apitoolkit/open-apitoolkit-monitors-api/)
- [Monoscope Platform Metrics Schema API](https://apis.io/collections/apitoolkit/open-apitoolkit-schema-api/)
- [Monoscope Platform API](https://apis.io/collections/apitoolkit/open-monoscope-platform/)
- [Monoscope Platform Metrics API](https://apis.io/collections/apitoolkit/postman-apitoolkit-metrics-api/)
- [Monoscope Platform Metrics Monitors API](https://apis.io/collections/apitoolkit/postman-apitoolkit-monitors-api/)
- [Monoscope Platform Metrics Schema API](https://apis.io/collections/apitoolkit/postman-apitoolkit-schema-api/)

#### Governance rules (3)

Spectral rulesets for the provider's contracts.

- [APIToolkit (Monoscope) — jsonschema rules](https://apis.io/rules/apitoolkit/apitoolkit-jsonschema-spectral-rules/)
- [APIToolkit (Monoscope) API Rules](https://apis.io/rules/apitoolkit/apitoolkit-rules/)
- [APIToolkit (Monoscope) — monoscope platform rules](https://apis.io/rules/apitoolkit/monoscope-platform-rules/)

#### Security (2)

Authentication, trust centre, and vulnerability disclosure.

- [APIToolkit (Monoscope) Authentication](https://apis.io/security/apitoolkit/apitoolkit-authentication/)
- [APIToolkit (Monoscope) Domain Security](https://apis.io/security/apitoolkit/apitoolkit-domain-security/)

#### Plans and pricing (2)

Published plans, tiers and prices.

- [APIToolkit (Monoscope) Plans Pricing](https://apis.io/plans/apitoolkit/apitoolkit-plans-pricing/)
- [APIToolkit (Monoscope) Price Estimates](https://apis.io/plans/apitoolkit/apitoolkit-price-estimates/)

#### Rate limits (1)

Published request limits.

- [APIToolkit (Monoscope) Rate Limits](https://apis.io/rate-limits/apitoolkit/apitoolkit-rate-limits/)

#### FinOps (1)

What the API costs to run, by operation.

- [APIToolkit (Monoscope) Finops](https://apis.io/finops/apitoolkit/apitoolkit-finops/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://monoscope.tech/)
- [Documentation](https://monoscope.tech/docs/)
- [Getting started](https://monoscope.tech/docs/onboarding/)
- [API reference](https://monoscope.tech/docs/api-reference/)
- [Pricing](https://monoscope.tech/pricing/)
- [Blog](https://monoscope.tech/blog/)
- [Terms of service](https://monoscopehq.com/terms-and-conditions/)
- [Privacy policy](https://monoscopehq.com/privacy-policy/)
- [GitHub](https://github.com/monoscope-tech)
- [Status](https://status.monoscope.tech/)

## API Evangelist rating

**Kin Score 41.3** — developing · rubric 0.25.0 · scored 2026-10-23

| Facet | Score |
|---|---|
| Discoverability | 57.1 |
| Contract quality | 56.9 |
| Contract governance | 27.3 |
| Operational transparency | 34.2 |
| Developer ergonomics | 48.8 |
| Access clarity | 18.4 |

**Agent readiness 25.8** — agent-aware

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | na |
| MCP Server | — |
| Auth Clarity | bearer (partial credit) |
| Idempotency | na |
| Error Semantics | — |
| OpenAPI Examples | — |
| Rate Limit Signal | verified |
| Event Surface Described | — |
| Agent Skills | — |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | na |
| Delegated Identity | — |
| Protected Resource Metadata | — |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | na |
| Operation Distinctiveness | na |

**Regulatory alignment 16.7** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/apitoolkit/](https://apis.io/providers/apitoolkit/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for APIToolkit (Monoscope): the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/apitoolkit/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
