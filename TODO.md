# DevAtlas Task Tracker

Phase entry and exit criteria are in [PLANS.md](PLANS.md). Each task uses the Module IDs in the [Module Map](PLANS.md#module-map). Dependencies refer to preceding tracker tasks or decision gates. Priority levels are Critical, High and Normal. Mark a checkbox only after the acceptance evidence is recorded. A blocked phase may still contain Planned tasks.

## P0

[Phase 0](PLANS.md#phase-0) · Documentation and decisions

- [x] **P0-01 · Foundation · Critical · Verified** — Prepare the nine Phase 0 root files.
  - Dependencies: None.
  - Acceptance: Required files, requirement coverage, internal links, stages, ADR statuses, syntax, scope and secret hygiene checked. Record current verification and independent review separately.
  - Evidence: Verified nine root files, seven Markdown documents, two Mermaid flowcharts, 67 relative links and anchors, coverage of 21 modules and 29 topics, ignore fixtures and secret scan. Independent review passed after the quality-gate wording and G4 task sequence were corrected.
- [ ] **P0-02 · Foundation · Critical · Awaiting approval** — Record Phase 1 scope and decisions.
  - Dependencies: P0-01.
  - Acceptance: G0 questions addressed for the initial slice, ADR-001–003 approved for the selected profile, and authorization for implementation recorded.

## P1

[Phase 1](PLANS.md#phase-1) · Foundation and knowledge

- [ ] **P1-01 · Foundation · Critical · Blocked by G0** — Bootstrap the approved stack and versioned schema workflow.
  - Dependencies: P0-02, G0.
  - Acceptance: Document real setup, test, lint and build commands, local configuration and migration/recovery path; run them on the approved profile.
- [ ] **P1-02 · M02 · Critical · Planned** — Implement content revisions, editorial lifecycle and validated rendering.
  - Dependencies: P1-01.
  - Acceptance: A mixed-media reference entry follows draft/preview/publish/restore rules, and unsafe imported markup is handled as data.
- [ ] **P1-03 · M01 · High · Planned** — Build the handbook shell and versioned reading experience.
  - Dependencies: P1-02.
  - Acceptance: Keyboard and touch navigation reach the same topics, open stable section links and keep reading context.
- [ ] **P1-04 · M03 · High · Planned** — Build Catalog and versioned ecosystem records.
  - Dependencies: P1-01.
  - Acceptance: Seed fixtures represent at least two ecosystems and a shared technology; filters and evidence open correct versioned detail.
- [ ] **P1-05 · M20 · High · Planned** — Index approved Content and Catalog projections.
  - Dependencies: P1-02, P1-04.
  - Acceptance: Approved search corpus returns typed results with keyboard navigation; publish/archive/rebuild produce coherent results.

## P2

[Phase 2](PLANS.md#phase-2) · Decision tools and personal learning

- [ ] **P2-01 · Foundation · Critical · Planned** — Confirm and verify access model for personal modules.
  - Dependencies: P1-01; G1 before enabling private features.
  - Acceptance: Approved ADR-006 and policy matrix cover identity, roles, imports, storage and search; positive and negative authorization tests pass.
- [ ] **P2-02 · M04 · High · Planned** — Compare versioned Catalog entries.
  - Dependencies: P1-04.
  - Acceptance: Comparison shows criteria, known and missing facts, versions and source links at desktop and narrow widths.
- [ ] **P2-03 · M06 · High · Planned** — Implement compatibility evidence and version evaluation.
  - Dependencies: P1-04.
  - Acceptance: Fixtures cover compatible, incompatible, unknown and conflicting outcomes with platform/version context and reproducible rule references.
- [ ] **P2-04 · M05 · High · Planned** — Build and save stack snapshots.
  - Dependencies: P1-04, P2-01, P2-03.
  - Acceptance: Saved stack reopens with pinned versions and evidence, rejects unauthorized writes and surfaces conflicts.
- [ ] **P2-05 · M08 · High · Planned** — Add versioned Learning Roadmaps.
  - Dependencies: P1-02.
  - Acceptance: Validate prerequisite graph and cycle rejection, display ordered steps and link to correct content revisions.
- [ ] **P2-06 · M19 · High · Planned** — Persist bookmarks and private notes.
  - Dependencies: P1-02, P1-04, P2-01.
  - Acceptance: Notes and bookmarks survive reload, resolve their target or a meaningful archived state, and respect owner scope in reads and search.
- [ ] **P2-07 · M21 · High · Planned** — Persist settings and learning progress.
  - Dependencies: P2-01, P2-05.
  - Acceptance: Keep theme choices and progress after reload; repeated or concurrent completion does not inflate progress.
- [ ] **P2-08 · M20 · High · Planned** — Extend Search to eligible decision and personal records.
  - Dependencies: P1-05, P2-01, P2-04, P2-05, P2-06.
  - Acceptance: Scope filters, snippets, counts, cache and invalidation are tested with distinct principals, revoked access and archived records.

## P3

[Phase 3](PLANS.md#phase-3) · Execution and project quality

- [ ] **P3-01 · M11 · High · Planned** — Add workspaces, stack references and approved artifact import.
  - Dependencies: P2-01, P2-04.
  - Acceptance: Project CRUD and artifact ingest/download enforce owner policy; reject invalid input and verify cancellation or cleanup of failed uploads.
- [ ] **P3-02 · M07 · Critical · Planned** — Approve runtime isolation and build Playground.
  - Dependencies: P1-02, P1-04; G2 before enabling runtime.
  - Acceptance: Supported runtime examples run and cancel; evidence covers limits, terminal states, cleanup, isolation, browser mode and recorded fallback.
- [ ] **P3-03 · M09 · High · Planned** — Connect tutorials, labs, runs and progress.
  - Dependencies: P1-02, P2-05, P2-07, P3-02.
  - Acceptance: Lab uses a pinned example revision, reports expected versus produced output and updates progress once.
- [ ] **P3-04 · M10 · High · Planned** — Build Software Audit Center for authorized defensive checks.
  - Dependencies: P1-02, P1-04, P3-01; G2 for isolated executable checks.
  - Acceptance: Authorized fixture yields versioned findings and source evidence with remediation links; partial, canceled and failed runs remain inspectable under access policy.
- [ ] **P3-05 · M20 · High · Planned** — Index approved tutorial and workspace projections.
  - Dependencies: P2-08, P3-01, P3-03, P3-04.
  - Acceptance: Search returns permitted projects/labs or reports according to policy after deletion, archive and access changes.

## P4

[Phase 4](PLANS.md#phase-4) · AI workspace and reusable assets

- [ ] **P4-01 · M13 · High · Planned** — Build the versioned Prompt Library.
  - Dependencies: P1-02.
  - Acceptance: Search/filter and open prompt revisions with variable schema, provenance and access checks.
- [ ] **P4-02 · M14 · High · Planned** — Add Prompt Builder and export.
  - Dependencies: P4-01.
  - Acceptance: Variable validation, preview and export agree for the pinned prompt revision; validation failures preserve user input.
- [ ] **P4-03 · M15 · High · Planned** — Catalog Agent Instructions, Skills and MCP metadata.
  - Dependencies: P1-04; G3 before any tool integration.
  - Acceptance: Entries display capabilities, permissions, version, license and trust status; viewing metadata triggers no external action.
- [ ] **P4-04 · M12 · Critical · Planned** — Enable gated AI workspace with approved context and tools.
  - Dependencies: P3-01, P4-01, P4-02, P4-03; G3 for providers and tool execution.
  - Acceptance: Mock flow verifies context preview, redaction, output validation, permission and usage limits; record provider verification separately after approval.
- [ ] **P4-05 · M16 · Normal · Planned** — Add versioned templates with export and workspace import.
  - Dependencies: P1-02, P1-04, P3-01.
  - Acceptance: Variables, license and a preview are checked before export; import detects collisions and asks before overwriting.
- [ ] **P4-06 · M17 · Normal · Planned** — Add snippet browsing, copy and run entry points.
  - Dependencies: P1-02, P1-04, P3-02.
  - Acceptance: Code is syntax-highlighted and copyable; compatible examples open in Playground with the correct language and revision.
- [ ] **P4-07 · M18 · Normal · Planned** — Curate cloud and free-tier snapshots.
  - Dependencies: P1-04.
  - Acceptance: Offer fixtures show provider, region, eligibility, quota, billing caveats, official source and freshness.
- [ ] **P4-08 · M20 · High · Planned** — Index approved library, catalog and AI workspace data.
  - Dependencies: P3-05, P4-01, P4-03, P4-04, P4-05, P4-06, P4-07.
  - Acceptance: Results omit sensitive prompt payloads and secrets, enforce permission, and resolve correct versions.

## P5

[Phase 5](PLANS.md#phase-5) · Full release readiness

- [ ] **P5-01 · All modules · Critical · Planned** — Verify functional, design and taxonomy coverage.
  - Dependencies: P4-08 and completed module acceptance checks across P1–P4.
  - Acceptance: Evidence maps all 21 modules, 29 topics and ecosystem categories to agreed coverage. Verify browser scenarios for 360px, 390px, 1280px and accessibility states.
- [ ] **P5-02 · Foundation · Critical · Planned** — Verify operations, cost, security and recovery.
  - Dependencies: P3-02, P4-04, P5-01.
  - Acceptance: Measured budgets, quotas, policy tests, backup/restore, migration recovery, redacted logs and independent review satisfy G4.
- [ ] **P5-03 · All modules · Critical · Planned** — Prepare the release package for decision.
  - Dependencies: P5-01, P5-02.
  - Acceptance: Assemble release evidence and rollout/rollback runbook with proposed target and version. Submit them for G4 review.
- [ ] **P5-04 · All modules · Critical · Planned** — Record release approval and handoff.
  - Dependencies: P5-03, G4.
  - Acceptance: Record owner sign-off for the release evidence, target, version and rollout/rollback plan. Any deployment requires separate authorization and recorded verification.
