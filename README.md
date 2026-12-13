# S&P Global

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

S&P Global (NYSE SPGI) is the parent of S&P Global Ratings, S&P Global Market Intelligence, S&P Dow Jones Indices, S&P Global Commodity Insights (Platts), S&P Global Mobility, and S&P Global Sustainable1. Its public developer surface is anchored by Kensho Technologies (a wholly-owned S&P Global AI subsidiary) which ships REST APIs for the S&P Global LLM-ready API (kFinance), Extract, NERD, Scribe, and the Grounding Agent, plus the S&P Capital IQ Pro and Marketplace data products distributed through the S&P Global Marketplace.

**Areas:** Capital IQ · Commodity Insights · Credit Ratings · Document Extraction · ESG · Financial Data · Index Data · LLM · MCP · Market Intelligence · Mobility · Named Entity Recognition

## S&P Global on APIs.io

Everything profiled for S&P Global is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/sp-global/](https://apis.io/providers/sp-global/)** — or go straight to one of the APIs or properties below.

### APIs (12)

- [S&P Global LLM-Ready API (kFinance)](https://apis.io/apis/sp-global/kensho-llm-ready-api/) — REST API and Model Context Protocol server exposing S&P Capital IQ Financials, Market Data, Business Relationships, Earnings Call Transcripts, Company…
- [Kensho Extract API](https://apis.io/apis/sp-global/kensho-extract-api/) — Transforms unstructured PDF and image documents into machine-readable JSON, identifying titles, subtitles, paragraphs, tables, and footers in natural…
- [Kensho NERD API](https://apis.io/apis/sp-global/kensho-nerd-api/) — Named-Entity Recognition and Disambiguation REST service linking text mentions to S&P Capital IQ company identifiers and to Wikimedia entities (people,…
- [Kensho Scribe Batch API v2](https://apis.io/apis/sp-global/kensho-scribe-batch-v2-api/) — Asynchronous audio and video transcription REST API. POST a media file to start a transcription job, then poll the transcription ID for completion.…
- [Kensho Scribe Real Time API](https://apis.io/apis/sp-global/kensho-scribe-realtime-api/) — Real-time streaming transcription over a WebSocket at wss://scribe.kensho.com/ws. Clients send an Authenticate message with a Kensho OIDC access token, then…
- [Kensho Scribe Batch API v1](https://apis.io/apis/sp-global/kensho-scribe-batch-v1-api/) — Legacy v1 batch transcription endpoint (POST /api/v1/transcription). Superseded by the v2 batch API which decouples submission from result retrieval.…
- [Kensho Grounding Agent (Alpha)](https://apis.io/apis/sp-global/kensho-grounding-agent/) — Data retrieval service that translates natural-language queries into structured retrieval tasks across S&P Global AI-ready datasets. Returns answers with…
- [S&P Capital IQ Pro](https://apis.io/apis/sp-global/sp-capital-iq-pro/) — Flagship desktop and API platform for S&P Global Market Intelligence — company fundamentals, ownership, transactions, estimates, news, screening, charting,…
- [S&P Global Marketplace](https://apis.io/apis/sp-global/sp-marketplace/) — Data and analytics catalog spanning S&P Global business units (Market Intelligence, Ratings, Commodity Insights/Platts, Mobility, Sustainable1, Indices, Dow…
- [S&P Capital IQ Market Intelligence API](https://apis.io/apis/sp-global/market-intelligence/) — Comprehensive financial data API providing access to fundamental data, industry-specific and segment data, valuations and pricing, S&P Global Credit Ratings…
- [S&P Global Marketplace Catalog API](https://apis.io/apis/sp-global/marketplace-catalog/) — API providing programmatic access to the S&P Global Marketplace catalog of premium fundamental and alternative datasets. Enables discovery and integration…
- [S&P Global Funding Rounds API](https://apis.io/apis/sp-global/sp-global-funding-rounds-api/) — The Funding Rounds API from S&P Global, for funding rounds.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### AsyncAPI (1)

Event-driven and webhook contracts.

- [Kensho Scribe Real Time API](https://apis.io/asyncapis/sp-global/kensho-scribe-realtime-asyncapi/)

#### Event channels (1)

Individual events and webhooks the provider emits.

- [/](https://apis.io/channels/sp-global/untitled/)

#### MCP servers (2)

Model Context Protocol servers that expose the API to agents.

- [kFinance MCP server (stdio, SSE, streamable-http transports)](https://apis.io/servers/sp-global/kfinance-mcp-server-stdio-sse-streamable-http-transports/)
- [spglobal-kfinance](https://apis.io/servers/sp-global/spglobal-kfinance/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [S&P Global Agentic Access](https://apis.io/agentic-access/sp-global/sp-global-agentic-access/)

#### JSON Schema (20)

The data models the API reads and writes.

- [Kensho Extract Extraction](https://apis.io/schemas/sp-global/kensho-extract-extraction/)
- [Kensho LLM-ready API Analyst Recommendation](https://apis.io/schemas/sp-global/kensho-llmready-analyst-recommendation/)
- [Kensho LLM-ready API Auditor](https://apis.io/schemas/sp-global/kensho-llmready-auditor/)
- [Kensho LLM-ready API Company Info](https://apis.io/schemas/sp-global/kensho-llmready-company-info/)
- [Kensho LLM-ready API Cusip](https://apis.io/schemas/sp-global/kensho-llmready-cusip/)
- [Kensho LLM-ready API Earnings](https://apis.io/schemas/sp-global/kensho-llmready-earnings/)
- [Kensho LLM-ready API Estimate](https://apis.io/schemas/sp-global/kensho-llmready-estimate/)
- [Kensho NERD Annotation](https://apis.io/schemas/sp-global/kensho-nerd-annotation/)
- [Kensho Scribe Transcription](https://apis.io/schemas/sp-global/kensho-scribe-transcription/)
- [AuditorRequest](https://apis.io/schemas/sp-global/sp-global-auditor-request/)
- [AuditorResponse](https://apis.io/schemas/sp-global/sp-global-auditor-response/)
- [jsonOptions](https://apis.io/schemas/sp-global/sp-global-json-options/)
- [jsonTranscript](https://apis.io/schemas/sp-global/sp-global-json-transcript/)
- [mpfdOptions](https://apis.io/schemas/sp-global/sp-global-mpfd-options/)
- [nerd_job_response](https://apis.io/schemas/sp-global/sp-global-nerd-job-response/)
- [Output](https://apis.io/schemas/sp-global/sp-global-output/)
- [PollTranscriptionResponse](https://apis.io/schemas/sp-global/sp-global-poll-transcription-response/)
- [RoundsOfFunding](https://apis.io/schemas/sp-global/sp-global-rounds-of-funding/)
- [transcriptionId](https://apis.io/schemas/sp-global/sp-global-transcription-id/)
- [vttTranscript](https://apis.io/schemas/sp-global/sp-global-vtt-transcript/)

#### JSON Structure (9)

Data models expressed in JSON Structure.

- [Kensho Extract Extraction Structure](https://apis.io/json-structure/sp-global/kensho-extract-extraction-structure/)
- [Kensho Llmready Analyst Recommendation Structure](https://apis.io/json-structure/sp-global/kensho-llmready-analyst-recommendation-structure/)
- [Kensho Llmready Auditor Structure](https://apis.io/json-structure/sp-global/kensho-llmready-auditor-structure/)
- [Kensho Llmready Company Info Structure](https://apis.io/json-structure/sp-global/kensho-llmready-company-info-structure/)
- [Kensho Llmready Cusip Structure](https://apis.io/json-structure/sp-global/kensho-llmready-cusip-structure/)
- [Kensho Llmready Earnings Structure](https://apis.io/json-structure/sp-global/kensho-llmready-earnings-structure/)
- [Kensho Llmready Estimate Structure](https://apis.io/json-structure/sp-global/kensho-llmready-estimate-structure/)
- [Kensho Nerd Annotation Structure](https://apis.io/json-structure/sp-global/kensho-nerd-annotation-structure/)
- [Kensho Scribe Transcription Structure](https://apis.io/json-structure/sp-global/kensho-scribe-transcription-structure/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Sp Global Context](https://apis.io/jsonld/sp-global/sp-global-context/)

#### Vocabulary (1)

The provider's domain terms, defined.

- [S&P Global Vocabulary](https://apis.io/vocabularies/sp-global/sp-global-vocabulary/)

#### Examples (75)

Example requests and responses.

- [Kensho Extract Get V3 Extractions Download Url Request Id Example](https://apis.io/examples/sp-global/kensho-extract-get-v3-extractions-download-url-request-id-example/)
- [Kensho Extract Get V3 Extractions Request Id Example](https://apis.io/examples/sp-global/kensho-extract-get-v3-extractions-request-id-example/)
- [Kensho Extract Post V3 Extractions Example](https://apis.io/examples/sp-global/kensho-extract-post-v3-extractions-example/)
- [Kensho Extract Post V3 Extractions Upload Url Example](https://apis.io/examples/sp-global/kensho-extract-post-v3-extractions-upload-url-example/)
- [Kensho Extract Put V3 Extractions Upload Complete Example](https://apis.io/examples/sp-global/kensho-extract-put-v3-extractions-upload-complete-example/)
- [Kensho Llmready Auditors Create Example](https://apis.io/examples/sp-global/kensho-llmready-auditors-create-example/)
- [Kensho Llmready Ciqpro Retrieve Example](https://apis.io/examples/sp-global/kensho-llmready-ciqpro-retrieve-example/)
- [Kensho Llmready Cusip To Identification Triple Example](https://apis.io/examples/sp-global/kensho-llmready-cusip-to-identification-triple-example/)
- [Kensho Llmready Fundinground Info Advisors Investor Retrieve Example](https://apis.io/examples/sp-global/kensho-llmready-fundinground-info-advisors-investor-retrieve-example/)
- [Kensho Llmready Fundinground Info Advisors Target Retrieve Example](https://apis.io/examples/sp-global/kensho-llmready-fundinground-info-advisors-target-retrieve-example/)
- [Kensho Llmready Fundinground Info Retrieve Example](https://apis.io/examples/sp-global/kensho-llmready-fundinground-info-retrieve-example/)
- [Kensho Llmready Fundingrounds Investor Retrieve Example](https://apis.io/examples/sp-global/kensho-llmready-fundingrounds-investor-retrieve-example/)
- [Kensho Llmready Fundingrounds Target Retrieve Example](https://apis.io/examples/sp-global/kensho-llmready-fundingrounds-target-retrieve-example/)
- [Kensho Llmready Get Analyst Recommendations Example](https://apis.io/examples/sp-global/kensho-llmready-get-analyst-recommendations-example/)
- [Kensho Llmready Get Companies By Business Relationships Example](https://apis.io/examples/sp-global/kensho-llmready-get-companies-by-business-relationships-example/)
- [Kensho Llmready Get Companies By Gics Code Example](https://apis.io/examples/sp-global/kensho-llmready-get-companies-by-gics-code-example/)
- [Kensho Llmready Get Companies By Industry Code Example](https://apis.io/examples/sp-global/kensho-llmready-get-companies-by-industry-code-example/)
- [Kensho Llmready Get Companies By Location Example](https://apis.io/examples/sp-global/kensho-llmready-get-companies-by-location-example/)
- [Kensho Llmready Get Companies By Simple Industry Example](https://apis.io/examples/sp-global/kensho-llmready-get-companies-by-simple-industry-example/)
- [Kensho Llmready Get Company Information Example](https://apis.io/examples/sp-global/kensho-llmready-get-company-information-example/)
- [Kensho Llmready Get Competitors From Company 2 Example](https://apis.io/examples/sp-global/kensho-llmready-get-competitors-from-company-2-example/)
- [Kensho Llmready Get Competitors From Company Example](https://apis.io/examples/sp-global/kensho-llmready-get-competitors-from-company-example/)
- [Kensho Llmready Get Consensus Target Price Example](https://apis.io/examples/sp-global/kensho-llmready-get-consensus-target-price-example/)
- [Kensho Llmready Get Cusip Example](https://apis.io/examples/sp-global/kensho-llmready-get-cusip-example/)
- [Kensho Llmready Get Earnings Calls Dates Example](https://apis.io/examples/sp-global/kensho-llmready-get-earnings-calls-dates-example/)
- …and 50 more published on APIs.io

#### Collections (78)

Postman and Open Collection request collections.

- [Kensho Extract API](https://apis.io/collections/sp-global/open-kensho-extract/)
- [LLM-ready API](https://apis.io/collections/sp-global/open-kensho-llmready/)
- [NERD Service API](https://apis.io/collections/sp-global/open-kensho-nerd/)
- [Scribe Batch API](https://apis.io/collections/sp-global/open-kensho-scribe-batch-v1/)
- [Scribe Batch API](https://apis.io/collections/sp-global/open-kensho-scribe-batch-v2/)
- [Kensho Extract annotations-async API](https://apis.io/collections/sp-global/open-sp-global-annotations-async-api/)
- [Kensho Extract annotations-async Auditors API](https://apis.io/collections/sp-global/open-sp-global-auditors-api/)
- [Kensho Extract annotations-async Ciqpro API](https://apis.io/collections/sp-global/open-sp-global-ciqpro-api/)
- [Kensho Extract annotations-async Company Groups API](https://apis.io/collections/sp-global/open-sp-global-company-groups-api/)
- [Kensho Extract annotations-async Competitors API](https://apis.io/collections/sp-global/open-sp-global-competitors-api/)
- [Kensho Extract annotations-async Cusip API](https://apis.io/collections/sp-global/open-sp-global-cusip-api/)
- [Kensho Extract annotations-async Earnings API](https://apis.io/collections/sp-global/open-sp-global-earnings-api/)
- [Kensho Extract annotations-async Estimates API](https://apis.io/collections/sp-global/open-sp-global-estimates-api/)
- [Kensho Extract annotations-async Extractions API](https://apis.io/collections/sp-global/open-sp-global-extractions-api/)
- [Kensho Extract annotations-async Fundinground API](https://apis.io/collections/sp-global/open-sp-global-fundinground-api/)
- [Kensho Extract annotations-async Fundingrounds API](https://apis.io/collections/sp-global/open-sp-global-fundingrounds-api/)
- [Kensho Extract annotations-async Id API](https://apis.io/collections/sp-global/open-sp-global-id-api/)
- [Kensho Extract annotations-async Ids API](https://apis.io/collections/sp-global/open-sp-global-ids-api/)
- [Kensho Extract annotations-async Info API](https://apis.io/collections/sp-global/open-sp-global-info-api/)
- [Kensho Extract annotations-async Isin API](https://apis.io/collections/sp-global/open-sp-global-isin-api/)
- [Kensho Extract annotations-async Latest API](https://apis.io/collections/sp-global/open-sp-global-latest-api/)
- [Kensho Extract annotations-async Line Item API](https://apis.io/collections/sp-global/open-sp-global-line-item-api/)
- [Kensho Extract annotations-async Market Cap API](https://apis.io/collections/sp-global/open-sp-global-market-cap-api/)
- [Kensho Extract annotations-async Merger API](https://apis.io/collections/sp-global/open-sp-global-merger-api/)
- [Kensho Extract annotations-async Mergers API](https://apis.io/collections/sp-global/open-sp-global-mergers-api/)
- …and 53 more published on APIs.io

#### Overlays (40)

OpenAPI overlays, including conversational phrasing for each operation.

- [S&P Global Annotations Async Api Phrasing Overlay](https://apis.io/overlays/sp-global/sp-global-annotations-async-api-phrasing-overlay/)
- [S&P Global Auditors Api Phrasing Overlay](https://apis.io/overlays/sp-global/sp-global-auditors-api-phrasing-overlay/)
- [S&P Global Ciqpro Api Phrasing Overlay](https://apis.io/overlays/sp-global/sp-global-ciqpro-api-phrasing-overlay/)
- [S&P Global Company Groups Api Phrasing Overlay](https://apis.io/overlays/sp-global/sp-global-company-groups-api-phrasing-overlay/)
- [S&P Global Competitors Api Phrasing Overlay](https://apis.io/overlays/sp-global/sp-global-competitors-api-phrasing-overlay/)
- [S&P Global Cusip Api Phrasing Overlay](https://apis.io/overlays/sp-global/sp-global-cusip-api-phrasing-overlay/)
- [S&P Global Earnings Api Phrasing Overlay](https://apis.io/overlays/sp-global/sp-global-earnings-api-phrasing-overlay/)
- [S&P Global Estimates Api Phrasing Overlay](https://apis.io/overlays/sp-global/sp-global-estimates-api-phrasing-overlay/)
- [S&P Global Extract Overlay](https://apis.io/overlays/sp-global/sp-global-extract-overlay/)
- [S&P Global Extractions Api Phrasing Overlay](https://apis.io/overlays/sp-global/sp-global-extractions-api-phrasing-overlay/)
- [S&P Global Funding Rounds Api Phrasing Overlay](https://apis.io/overlays/sp-global/sp-global-funding-rounds-api-phrasing-overlay/)
- [S&P Global Fundinground Api Phrasing Overlay](https://apis.io/overlays/sp-global/sp-global-fundinground-api-phrasing-overlay/)
- [S&P Global Id Api Phrasing Overlay](https://apis.io/overlays/sp-global/sp-global-id-api-phrasing-overlay/)
- [S&P Global Ids Api Phrasing Overlay](https://apis.io/overlays/sp-global/sp-global-ids-api-phrasing-overlay/)
- [S&P Global Info Api Phrasing Overlay](https://apis.io/overlays/sp-global/sp-global-info-api-phrasing-overlay/)
- [S&P Global Isin Api Phrasing Overlay](https://apis.io/overlays/sp-global/sp-global-isin-api-phrasing-overlay/)
- [S&P Global Latest Api Phrasing Overlay](https://apis.io/overlays/sp-global/sp-global-latest-api-phrasing-overlay/)
- [S&P Global Line Item Api Phrasing Overlay](https://apis.io/overlays/sp-global/sp-global-line-item-api-phrasing-overlay/)
- [S&P Global Llmready Overlay](https://apis.io/overlays/sp-global/sp-global-llmready-overlay/)
- [S&P Global Market Cap Api Phrasing Overlay](https://apis.io/overlays/sp-global/sp-global-market-cap-api-phrasing-overlay/)
- [S&P Global Merger Api Phrasing Overlay](https://apis.io/overlays/sp-global/sp-global-merger-api-phrasing-overlay/)
- [S&P Global Mergers Api Phrasing Overlay](https://apis.io/overlays/sp-global/sp-global-mergers-api-phrasing-overlay/)
- [S&P Global Nerd Overlay](https://apis.io/overlays/sp-global/sp-global-nerd-overlay/)
- [S&P Global Price Chart Api Phrasing Overlay](https://apis.io/overlays/sp-global/sp-global-price-chart-api-phrasing-overlay/)
- [S&P Global Pricing Api Phrasing Overlay](https://apis.io/overlays/sp-global/sp-global-pricing-api-phrasing-overlay/)
- …and 15 more published on APIs.io

#### Governance rules (3)

Spectral rulesets for the provider's contracts.

- [S&P Global — asyncapi rules](https://apis.io/rules/sp-global/sp-global-asyncapi-spectral-rules/)
- [S&P Global — jsonschema rules](https://apis.io/rules/sp-global/sp-global-jsonschema-spectral-rules/)
- [S&P Global API Rules](https://apis.io/rules/sp-global/sp-global-rules/)

#### Security (2)

Authentication, trust centre, and vulnerability disclosure.

- [S&P Global Authentication](https://apis.io/security/sp-global/sp-global-authentication/)
- [S&P Global Domain Security](https://apis.io/security/sp-global/sp-global-domain-security/)

#### OAuth scopes (1)

The permissions the API asks for.

- [S&P Global Scopes](https://apis.io/scopes/sp-global/sp-global-scopes/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [S&P Global Plans Pricing](https://apis.io/plans/sp-global/sp-global-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [S&P Global Rate Limits](https://apis.io/rate-limits/sp-global/sp-global-rate-limits/)

#### FinOps (1)

What the API costs to run, by operation.

- [S&P Global Finops](https://apis.io/finops/sp-global/sp-global-finops/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://www.spglobal.com)
- [Documentation](https://docs.kensho.com)
- [Getting started](https://docs.kensho.com/authentication/personal-token)
- [Sign up](https://www.marketplace.spglobal.com/en/sign-up)
- [Support](https://www.spglobal.com/market-intelligence/en/contact-us)
- [Blog](https://www.spglobal.com/en/research-insights)
- [Terms of service](https://www.spglobal.com/en/terms-of-use)
- [Privacy policy](https://www.spglobal.com/en/privacy/privacy-policy-english)
- [Status](https://status.kensho.com)

## API Evangelist rating

**Kin Score 58.7** — strong · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 71.7 |
| Contract quality | 68.7 |
| Contract governance | 45.5 |
| Operational transparency | 33.3 |
| Developer ergonomics | 89.3 |
| Access clarity | 28.7 |

**Agent readiness 63.7** — agent-ready (gated down from agent-native)

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | — |
| MCP Server | verified |
| Auth Clarity | served (partial credit) |
| Idempotency | — |
| Error Semantics | verified |
| OpenAPI Examples | verified |
| Rate Limit Signal | derived (partial credit) |
| Event Surface Described | verified |
| Agent Skills | yes |
| Well Known Catalog | yes |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | served (partial credit) |
| Protected Resource Metadata | verified |
| Dynamic Client Registration | yes |
| Agentic Commerce | — |
| Pagination Ratio | na |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | na |

**Regulatory alignment 26.4** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/sp-global/](https://apis.io/providers/sp-global/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for S&P Global: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/sp-global/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
