# DevAtlas Technical Architecture

Phase 0 specification. Module scope and acceptance criteria are in [PLANS.md](PLANS.md#module-map). Boundaries, contracts and stack below are proposals pending the relevant gate. This document is the source of truth for technical decisions and records their approval status in [Architecture Decision Records](#architecture-decision-records).

## System Context

The personal user reads and authors knowledge, records learning, compares technologies and works on projects. A future hosted profile can expose published content if approved. Official documentation, package metadata and cloud offer pages are sources for catalog evidence. Execution and AI integrations are gated boundaries.

```mermaid
flowchart LR
  User["Owner or approved reader"] --> Web["Web UI"]
  Web --> App["Application services and access policy"]
  App --> Data["Content revisions and domain records"]
  App --> Search["Search projections"]
  App --> Storage["Asset and artifact store"]
  Sources["Official references"] --> App
  App --> Jobs["Authorized job queue"]
  Jobs --> Runner["Isolated execution worker"]
  Runner --> Storage
  App --> AI["Gated AI adapter"]
  AI --> Provider["Approved provider"]
```

Arrows represent requests or data movement. Execution jobs and outbound provider requests are available only after their gates. Neither path receives an application-wide credential or direct database access.

## Architectural Style

Recommend a modular monolith for domain services and the web app at first, with the execution plane isolated from the application process and datastore. Keep typed module contracts and storage ownership so search indexing, workers and ingestion can scale separately when justified by measurements.

| Option | Strength | Cost and fit |
| --- | --- | --- |
| A. Next.js App Router + TypeScript modular app | One runtime for the web and core API, supports server/client component boundaries, good fit for content plus application workflows | Enforce imports and cache boundaries explicitly. Run an isolated worker for code execution. Recommended if interactive personal workflows lead. [Next.js App Router](https://nextjs.org/docs/app) |
| B. Astro content shell + FastAPI | Content collections support schema validation. An explicit Python service can publish OpenAPI contracts and serve workflows | Adds two runtimes and an integration boundary. Good fit if static publishing or Python-first application logic leads. [Astro Content Collections](https://docs.astro.build/en/guides/content-collections/), [FastAPI Features](https://fastapi.tiangolo.com/features/) |
| C. Separate services by domain | Independent scaling, ownership and deployment of domain services | More operational overhead, distributed consistency and observability. Reconsider if usage or team boundaries justify it. |

## Proposed Technology Stack

| Layer | Recommended starting point | Alternative or trigger |
| --- | --- | --- |
| App and HTTP | Option A with a typed service layer | Option B for docs-first publishing or separately owned API |
| Content | Markdown with versioned structured metadata and typed embeds; repository-authored source for the pilot, with import/export and DB-backed publishing candidates | CMS-first revisions if in-app authoring is primary. Each entry has one editable source of truth. |
| Data and search | PostgreSQL with relational constraints and FTS for a hosted profile | SQLite + FTS5 for local single-owner profile. Benchmark Thai/English/code relevance before considering a separate index. [PostgreSQL Text Search](https://www.postgresql.org/docs/current/textsearch-controls.html), [SQLite FTS5](https://www.sqlite.org/fts5.html) |
| Jobs | Durable queue with leases and idempotent processing when execution is enabled | A database-backed job table can support early volume. Broker or hosted queues require throughput or operational justification and approval. |
| Storage | Local files for local profile, private object storage for hosted | Choose the storage backend and retention by deployment profile. Store metadata and refs with owner scope. |
| Identity | Local OS boundary for loopback-only single-user profile, established OIDC/session integration for hosted | Hosted identity decision at G1. Adopt maintained implementations. |
| Runtime and infra | Browser tier for eligible examples, separately hosted Linux worker for approved runtimes, local setup first | gVisor or Firecracker evaluated at G2. Hosting, deployment target and versions remain TBD. |
| Test and observability | Select unit, integration, browser-test tooling at bootstrap. Use structured logs, metrics and traces across job/provider boundaries. | Adopt telemetry backend after retention and cost are agreed. |

## Module Boundaries

| Domain | Modules | Owns | Consumes |
| --- | --- | --- | --- |
| Content | M01, M02 | Taxonomy, entries, revisions, publish status, sources, content-linked assets | Catalog and Learning IDs for cross-links |
| Technology | M03, M04, M06, M18 | Ecosystems, versions, comparison dimensions, compatibility evidence, cloud offer snapshots | Public provenance references |
| Stack & Projects | M05, M11 | Stack snapshots, project membership/ownership, attachments and import metadata | Technology version IDs and compatibility reports |
| Learning & Personal | M08, M09, M19, M21 | Roadmap graphs, tutorials/lab submissions, progress, notes, bookmarks, preferences | Versioned Content refs, Catalog IDs and Execution result refs |
| Execution & Audit | M07, M10 | Job/run status, policy, outputs, audit checks and evidence | Approved content/example, workspace artifact and runtime refs |
| Reusable Assets & AI | M12, M13, M14, M15, M16, M17 | Prompt, skill, MCP, instructions, template/snippet records, AI traces and configuration | Workspace context, content, technology and execution refs |
| Discovery | M20 | Index projections, relevance metrics and indexing status | Authorized projections from all participating domains |

Use stable IDs and explicit versioned references across domains. Domains perform their own writes through application interfaces. Link consumers resolve dependency IDs when reading; optional backlinks do not authorize the linked resource or require reverse writes. Private policies apply to both ends.

## Frontend Architecture

Use layout-level navigation, reader routes, lazy editor and playground surfaces, and explicit async states. Proposed routes and component patterns are in [DESIGN.md](DESIGN.md#sitemap). Store shareable query/filter state in the URL, keep transient editor state local, and persist approved preferences and learning progress through application services. Escape code samples and render validated content blocks. Load authenticated and generated content through authoritative access checks.

## Backend Architecture

HTTP entry points validate transport data and call application services that perform resource authorization and use owning repositories. Domain services own transitions and enforce invariants. Use transactions for mutation and durable projection/outbox records when writes need downstream indexing. Side effects such as asset deletion and index updates use retryable handlers with idempotency keys. Keep failure codes stable and operator detail in redacted logs.

## Database Architecture

Relational model proposal. Physical schema, indexes, migrations and database policies follow the approved platform.

| Model | Semantics and constraints |
| --- | --- |
| Principal, workspace, access grants | Stable identifiers and ownership; project write rights derive from policy. Future membership is gated by Q01. |
| Content entry, revision, taxonomy, entity link | Slug redirects resolve stable IDs. Revision is immutable after publication. Draft updates use optimistic concurrency. Typed links can pin a revision. |
| Technology, technology version, ecosystem edge, compatibility rule | Typed edges support multiple ecosystems. Store original version strings and matching scheme. Uniqueness includes product and context, and evidence carries official source and verified date. |
| Stack snapshot, comparison, cloud offer | Store input refs, evidence and region/as-of context. A snapshot remains reproducible as underlying metadata changes. |
| Roadmap, node, prerequisite, progress, bookmark, note | Prerequisite DAG; progress uniqueness per owner/target/revision; private records scope to owner. |
| Example, lab, run, audit report, artifact | Jobs snapshot owner, target revision, tool/runtime version and limits. Output with expiry and resource association. |
| Prompt, asset revision, AI request | Capture prompt/template versions and approved context refs; retain minimal request metadata according to policy. |
| Projection, outbox | Rebuildable index with tombstones and idempotent update keys. Delete and visibility changes invalidate projections. |

Index foreign keys and principal-scoped query paths as measurements justify. Use a non-owner application DB role and evaluate PostgreSQL RLS as defense in depth if hosted; verify behavior with the service role and restore procedures. [PostgreSQL Row Security](https://www.postgresql.org/docs/current/ddl-rowsecurity.html)

## Content Model

| Part | Fields or blocks |
| --- | --- |
| Entry identity | Stable ID, slug, locale, content type, title, taxonomy, audience level, authorship and visibility |
| Revision metadata | Revision ID, schema version, editorial status, Version (covered subject), Last Verified Date, Official References, License, versioned links to assets or examples |
| Foundations | Overview, How It Works, Use Cases, Prerequisites |
| Procedure | Installation, Configuration, Step-by-Step Guide, Source Code, Live Demo, Expected Output |
| Practice and quality | Best Practices, Anti-patterns, Exercises, Troubleshooting, Audit Checklist |
| Evaluation | Alternatives, Compatibility, Pricing & Limits |
| Media | Markdown, fenced Code Blocks with language, Images with alt text, Tables, Diagrams with summaries and Interactive Examples via typed references |

An article template declares applicable sections and allows explicit unknown or inapplicable fields. Verified date is recorded for checked claims; draft entries can have pending review. Source links and license metadata attach to revisions and imported assets. Use allowlisted renderer behavior, sanitize rendered markup and treat executable examples as separate runtime requests. Never execute imported Markdown as application code.

Proposed lifecycle is Draft → Review → Published → Archived. Rollback republishes a known revision through an authorized operation and reindexes it. Use archive, redirect or explicit unavailable states for linked entries. Export portable Markdown and structured metadata with revision IDs and checksums where appropriate.

## API Design

Define schema-validated HTTP contracts for external and browser interactions, using an agreed versioning policy when exposed. Paths below describe proposed resource conventions, not implemented routes.

| Surface | Contract sketch |
| --- | --- |
| Content and Catalog | GET entries, revisions and versions by stable reference, with filters and cursor pagination. Authenticated writes use revision preconditions. Publish emits projection updates. |
| Stack and compatibility | Evaluate pinned versions and platform context; return status, evidence refs and rule revision. Save stack snapshots with validated refs. |
| Search | Return typed results, pagination and index freshness within caller scope. Redact sensitive fields before result generation. |
| Projects, notes and progress | Scope by principal and resource. Use optimistic concurrency for competing edits and idempotency for repeated progress or import submissions. |
| Runs and audits | Submit a job with idempotency key, then poll or stream by run ID. Check authorization again for status, cancel and artifact access. |
| Prompts and AI | Render variable substitutions deterministically. Approve provider payload and action separately; return data, provenance and usage where policy allows. |

Return machine-readable error codes, field issues when safe, request IDs, and suitable validation, permission, conflict, rate or unavailable statuses. Error bodies exclude secrets, internal paths and policy detail that exposes private resources.

## Authentication and Authorization

Local-only proposal binds to loopback and depends on a trusted OS user and an approved local origin policy. Validate Host/Origin and protect mutation endpoints from browser-driven requests; establish stronger isolation where machines are shared. Hosted proposal uses an established identity provider and server-managed secure sessions, with CSRF protection on cookie-authenticated mutations. Derive owner identity server-side, apply access checks to resources and job execution, and invalidate sessions or projections when access changes. Require separate scopes for authoring, publishing, importing and running work as justified by Q01. Public access is an explicit decision.

## Search Architecture

Start with title, tags, technology aliases, headings and visible body fields. Tune rankings with representative Thai, English, exact symbol/version and code queries once locale is agreed. Maintain index freshness and stale indicators. Apply current authorization to the candidate set before ranking, counts, facets and snippets. For asynchronous projections, check visibility against authoritative data before using stale candidates, including after an unpublish or access revocation. Rebuild from domain records with reconciliation. Consider a dedicated engine only if corpus, relevance or latency tests expose a gap. [PostgreSQL Text Search](https://www.postgresql.org/docs/current/textsearch-controls.html), [SQLite FTS5](https://www.sqlite.org/fts5.html)

## Interactive Playground

| Tier | Use | Boundaries |
| --- | --- | --- |
| Browser | Eligible web examples with controlled output and a separately sandboxed preview | Dedicated origin or opaque sandbox origin, restrictive CSP, no app credentials, limited messaging validated by frame/source and schema. Require a termination strategy for supported runtimes. |
| Server | Allowlisted curated languages, versions and lab dependencies | Queue immutable job inputs to a separate runner and enforce execution budget, output bounds, cancellation, and artifact expiry. |
| Expected output | Unsupported versions, offline paths, or disabled runner | Show fixture output and requirements; the UI identifies it as recorded. |

Suggested job states are queued, running, succeeded, failed, timed out and canceled. A cancel request is acknowledged separately from the final canceled state. Use leases and compare-and-set transitions to prevent duplicate finalization and charge attribution. Verify quota, kill handling and cleanup before rollout. [MDN iframe sandbox](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/iframe)

## Sandbox and Execution Isolation

Assume all code, tool reads and artifacts are untrusted. Server workers use an isolated workload identity and per-run filesystem, read-only base images, pinned runtimes, no host mounts or app secrets, bounded CPU/memory/PIDs/time/disk/output and denied network egress by default. Prebuild approved dependencies. Separate the runner network from application and storage control planes. Deliver only scoped inputs and accept size-limited outputs through the service boundary. Audit logs capture job ID, policy revision and outcome. Use a kill switch and reject jobs when enforcement is unhealthy.

gVisor’s application kernel is a candidate where supported runtimes and hosts fit. Firecracker microVMs give a VM boundary when suitable Linux/KVM infrastructure and image operations are available. Compare workload compatibility, startup overhead, patch/cleanup responsibilities, observability and cost with a threat model and isolation tests at G2. [gVisor Security Architecture](https://gvisor.dev/docs/architecture_guide/intro/), [Firecracker Design](https://github.com/firecracker-microvm/firecracker/blob/main/docs/design.md)

## AI Integration

Use an adapter for an approved provider with local fixture tests. The user selects project context and sees intended data use, provider and estimated usage before a provider request. Keep secrets server-side, minimize payloads and retention, and track actual usage where the provider supplies it. Treat imported prompts, documents, analysis outputs and tool responses as untrusted data. Catalog entries describe tools and capabilities. External actions require explicit user approval, least-privilege scopes and validated outputs. Apply quotas, rate limits and budget stops; ambiguous billing outcomes retain request evidence for reconciliation.

## Caching and File Storage

Cache public content and catalog reads by revision and locale. Evict on publish/archive. Private reads stay uncached across principals, unless scoped caching is approved and invalidation tested. Separate asset metadata from bytes. Validate size, type and allowed content before storing uploads; serve private derivatives only after access checks with scoped, short-lived downloads when appropriate. Expire run outputs and use reconciliation for orphaned blobs. Keep user data export and restore usable in the selected profile.

## Security Architecture

Threat model covers untrusted content, private search leaks, uploaded files, runaway execution, provider payloads, tool permissions and dependency provenance. Apply input validation, output encoding, trusted dependency pinning, rate limits, least privilege, restricted credentials, safe logging and access tests. Keep audit functions defensive and user-scoped. Threats and controls remain acceptance items at G1–G4. Use synthetic fixtures for permission and isolation tests.

## Observability

Use structured event logs and trace IDs across web, index and job boundaries. Measure publish/index lag, search latency and no-result rate, queue age, run duration/timeout/cancel rates, errors, resource consumption, storage and provider spend. Redact prompts, code, credential values and identifiers as required by retention policy. Track restore evidence, alert ownership and threshold settings in release runbooks after G0.

## Infrastructure and Deployment

| Profile | Topology | Trade-off |
| --- | --- | --- |
| Local | Web service, local storage and database; runner disabled until G2 | Low operating cost and portable data; availability and device backups are owner-managed |
| Self-hosted | App, database, private asset store and separate worker boundary on approved infrastructure | Full control; more time for patching, recovery, monitoring and network setup |
| Managed | Approved app host, managed DB/object store, isolated worker platform when supported | Lower maintenance for managed tiers; recurring costs, region and portability constraints |

Pick a deployment profile at G0. Establish development/staging/production separation where the profile requires it. Use health/readiness checks, reversible migrations for supported rollback, backups and restore drills. Approve target, version, impact and rollback before a real deployment.

## Scalability and Cost

Measure content/search growth and workload frequency before adding infrastructure. Scale indexing and job worker concurrency separately, using queue backpressure and per-owner budgets. Estimate cost from compute hours, database/storage size, backup retention, egress, search operations, and runtime/model usage. Include variability of regional prices/free tiers. Real limits and pricing stay TBD until provider and usage assumptions are approved.

## Technology Compatibility

Store technology, version, operating system, architecture, related runtime, and evidence as separate typed attributes. Support ecosystem-specific version norms, exact or range-based constraints, and prerequisites when known. Return compatible, incompatible, unknown or conflicting with citations to evidence and an as-of value. Keep unknown and stale inputs visible and reproducible in stack snapshots. Compare candidates on platform support, licensing, maintainer overhead, cost and Thai/English/code search quality.

## Architecture Decision Records

These are proposed ADRs. Record accepted option, rationale, approver/date, trade-offs and revisit trigger in the same entry when approved.

| ADR | Decision | Proposed or conditional option | Consequence and revisit trigger | Gate |
| --- | --- | --- | --- | --- |
| ADR-001 | App and API | Option A, modular Next.js app | Single runtime. Revisit for docs-first priority or separate API ownership. | G0 |
| ADR-002 | Content source, DB and search | Git-authored pilot content, PostgreSQL/FTS hosted or SQLite/FTS5 local | Keep content exportable, select one write authority per entry and benchmark search before external indexing. Revisit for browser-first editorial workflow or relevance gaps. | G0 |
| ADR-003 | Deployment | Local-first development; local-only vs hosted target pending Q01/Q06 | Local footprint first; runner and public hosting choices affect operational profile. | G0 |
| ADR-004 | Execution boundary | Browser tier and allowlisted isolated Linux workers; gVisor vs Firecracker TBD | Requires runtime matrix, cost baseline, threat model and independent verification. | G2 |
| ADR-005 | AI and tool policy | Offline-first catalog; adapter for an explicitly approved provider | Approve context scope, retention, budgets and side effects before enabling. | G3 |
| ADR-006 | Identity and access | Local OS boundary or hosted OIDC/session integration by profile | Requires owner model, explicit publishing scope and resource-policy tests. | G1 |
