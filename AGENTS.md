# DevAtlas Project Instructions

## Project Scope

- Maintain DevAtlas as a language- and platform-agnostic Personal Software Engineering Knowledge Platform.
- Use [PLANS.md](PLANS.md) for requirements, full scope and Phase gates.
- Complete Phase 0 as documentation and planning.
- Begin Phase 1 implementation only after the user approves G0.

## Development Workflow

1. Read [README.md](README.md), the relevant module and gate in [PLANS.md](PLANS.md), and the matching task in [TODO.md](TODO.md).
2. Check applicable decisions in [ARCHITECTURE.md](ARCHITECTURE.md#architecture-decision-records) and UI behavior in [DESIGN.md](DESIGN.md) when relevant.
3. Check workspace state and preserve existing work before editing.
4. Limit changes to the approved task and preserve published behavior outside its scope.
5. Inspect and run the relevant quality checks, then record verified evidence.

## Tech Stack

| Layer | Tool |
| --- | --- |
| Phase 0 documentation | Markdown and Mermaid |
| Local verification | PowerShell 7 |
| Application, storage and deployment | Pending G0; see [ARCHITECTURE.md](ARCHITECTURE.md#proposed-technology-stack) |

- Apply framework and language conventions after the stack is approved and the project has source files.
- Do not introduce a framework or dependency without user approval.

## Project Structure

- Keep Phase 0 deliverables at the root as mapped in [README.md](README.md#repository-structure).
- Keep architecture decisions in [ARCHITECTURE.md](ARCHITECTURE.md#architecture-decision-records).
- Keep sequencing and acceptance gates in [PLANS.md](PLANS.md).
- Keep task status and evidence in [TODO.md](TODO.md).
- Update [README.md](README.md) with real source paths and commands when the bootstrap task creates them.
- Make build-related edits in their source files when a build pipeline exists.

## Architecture and Coding Rules

- Respect domain ownership and use stable, versioned references across modules.
- Validate data at trust boundaries and reuse domain logic across entry points.
- Preserve authorized behavior for existing IDs and revisions when changing a contract or recognized format.
- Keep module boundaries and external side effects explicit in the approved design.
- Return actionable errors using stable error codes where a contract exists.
- Keep internal diagnostics out of user-facing errors.

## Styling and Design Rules

- Use semantic tokens and component behavior from [DESIGN.md](DESIGN.md) after the design proposal is approved.
- Support keyboard use, readable reflow, focus restoration, reduced motion and clear async feedback in new UI.
- Preserve revision and source context on language, technology and decision screens.

## Content Rules

- Follow the content model and lifecycle in [ARCHITECTURE.md](ARCHITECTURE.md#content-model).
- Record official references, license, covered version and last-verified date where applicable.
- Treat undefined compatibility, license and provider limits as unknown until verified.
- Validate Markdown and typed embeds before publishing.

## Debugging Rules

- Reproduce the reported behavior when feasible.
- Trace the input, contract and affected state before proposing a cause.
- Fix the smallest verified cause and check the surrounding behavior.
- Preserve failing and passing evidence for the relevant task.

## Skill Selection

| Situation | Preferred Skill |
| --- | --- |
| Root project documentation | `scaffold-project-docs` |
| Bug diagnosis | `superpowers:systematic-debugging` |
| Implementation with a test target | `superpowers:test-driven-development` |
| UI specification and accessibility | `ui-ux-pro-max:ui-ux-pro-max` and `web-quality-skills:accessibility` |
| Completion evidence | `superpowers:verification-before-completion` |
| Phase report | `task-report` |

- Follow the requested root-document layout when applying a scaffold skill.
- Apply skills within the authorized task scope.

## Dependency and Security Rules

- Keep Phase 0 free of dependency installation, cloud provisioning and paid service activation.
- Keep runtime variables tied to confirmed configuration and use empty sample values in `.env.example`.
- Treat content, uploads, code runs and AI output as untrusted inputs.
- Check caller access before reading projects, notes, search results, runs or artifacts.
- Enable runner and provider integrations only after their gates and applicable authorization.
- Use the approved provider and execution limits recorded in the relevant ADR.

## Quality Gates

Run this Phase 0 root inventory check from the workspace root:

```powershell
$phaseZeroFiles = @('README.md', 'AGENTS.md', 'CLAUDE.md', 'PLANS.md', 'DESIGN.md', 'ARCHITECTURE.md', 'TODO.md', '.env.example', '.gitignore')
$missingPhaseZeroFiles = @($phaseZeroFiles | Where-Object { -not (Test-Path -LiteralPath $_ -PathType Leaf) })
if ($missingPhaseZeroFiles.Count -gt 0) {
    throw ('Missing Phase 0 files: ' + ($missingPhaseZeroFiles -join ', '))
}
$phaseZeroFiles | ForEach-Object { Get-Item -LiteralPath $_ -Force }
```

- Verify Markdown structure, internal links, Diagram syntax and scope coverage for documentation changes.
- Verify private-data permissions, functional behavior and failure paths with targeted checks when there is code to exercise.
- Require applicable checks to pass before marking the task complete.
- Do not suppress a check failure to pass a gate.
- Record PASS, FAIL, BLOCKED or NOT APPLICABLE with evidence or a reason.
- Report any blocked check with the command, reason and impact.
- Phase 0 currently has no application test suite.
- Use the actual build, lint and test commands once bootstrap introduces them.

## Completion Checklist

- Confirm the deliverables satisfy the approved task and current Phase.
- Reconcile changed Module IDs, ADRs, milestones and tracker evidence.
- Check references, security-sensitive changes and project scope.
- Obtain independent review when required and authorized.
- Report changed files, evidence and any unmet check or gate.
