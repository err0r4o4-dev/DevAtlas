# DevAtlas UI/UX and Design System

## Design Status

| Confirmed | Proposal for review |
| --- | --- |
| Modern Developer + Minimal; premium, clean, developer-focused | A documentation-first shell with a steady reading column, quiet neutral surfaces and mint for actions and selection |
| Responsive, Dark/Light Mode, persistent sidebar navigation and keyboard-accessible search | Persistent sidebar at desktop widths, on-demand drawer at narrow widths, right Table of Contents when space permits |
| Syntax highlighting, accessible components, Reading Mode and Interactive Playground | Semantic theme tokens, WCAG 2.2 AA target, editable examples with traceable expected output |
| Use existing UI references if present | No reference was present in the initial workspace inventory. Breakpoints, accents and typography below are proposed. |

## Design Principles

- Prioritize scanning, reading and resuming work. Keep heading, current context and the next relevant action visible.
- Use progressive disclosure for environment, evidence, conflicts and advanced filters. Show meaning with text as well as color.
- Preserve navigation context when jumping from a handbook page to a tool, catalog entry or lab. Make canonical deep links shareable according to resource permissions.
- Show an explicit verification date or status when an answer depends on a version, region, pricing, runtime or license.

## Visual Identity

Use quiet neutral backgrounds, restrained borders, a single mint accent family and consistent focus treatment. Pair substantial readable headings with a compact navigation hierarchy. Use familiar icons with accessible names where actions lack visible labels. Use readable code and result panels as functional visuals.

### Color Tokens

| Semantic token | Light | Dark | Role |
| --- | --- | --- | --- |
| canvas | `#F7FAF8` | `#111614` | Main page background |
| surface | `#FFFFFF` | `#19211E` | Sidebar, settings panels and cards |
| text | `#192520` | `#EDF5F0` | Body and headings |
| muted | `#4D6058` | `#AABAB2` | Metadata and secondary labels |
| divider | `#D2DED6` | `#35453D` | Decorative separators |
| control-border | `#667A70` | `#73877C` | Boundaries of inputs and controls |
| accent | `#14643C` | `#86EFAC` | Primary action, current link and highlights |
| on-accent | `#FFFFFF` | `#13241A` | Text and icons inside the action fill |
| focus | `#087341` | `#86EFAC` | Visible outer focus outline |
| danger | `#A82329` | `#FFB1AF` | Error text and destructive action indicators |
| warning | `#795014` | `#FFD38B` | Stale, conflict or quota indicators |
| success | `#176741` | `#9CE4B5` | Success status |

Mint `#86EFAC` is the candidate brand accent in dark mode. A deeper companion shade supports legible primary controls and links in light mode. Interactive states use semantic color changes. Use an offset outline where accent and focus are similar. Text, component borders, syntax tokens and all state combinations must pass contrast checks before tokens are approved.

### Typography

| Role | Proposal |
| --- | --- |
| UI and body | Inter, Noto Sans Thai, platform sans-serif fallback. Base 16px/1.6; 14px/1.45 for navigation and metadata. Verify Thai line breaks and glyph density if Q02 includes Thai. |
| Headings | 32, 26 and 20px at desktop; 26, 22 and 18px at narrow widths. Use relative units and allow wrapping. |
| Code | IBM Plex Mono with platform monospace fallback; 14px/1.55. Use theme-specific syntax colors and preserve plain-text copy. |
| Prose width | Aim for 68–74 characters per line for Latin prose; test Thai and mixed scripts in narrow and wide reading layouts. |

### Spacing and Grid

Use a 4px base scale (4, 8, 12, 16, 24, 32, 48, 64). Primary layout uses 16px, 24px and 32px gutters across narrow, medium and wide widths. Candidate radii are 6px for controls and 10px for panels or overlays. Align navigation and reading content at each breakpoint. Use up to 4, 8 and 12 flexible columns for listing/tool surfaces. Keep the app shell separate from the prose width cap.

## Responsive Layout

| CSS viewport | Layout |
| --- | --- |
| Below 768px | Header with nav, search and current context; sidebar drawer; single reading column; in-page Table of Contents disclosure; Playground editor/preview/output tabs |
| 768px to 1023px | Flexible reading area with drawer or collapsible rail, stacked panels where space is tight, break long labels |
| 1024px to 1279px | Persistent sidebar about 232px; reading content centered; Table of Contents as in-page disclosure; split Playground when the editor remains usable |
| 1280px and above | Sidebar about 248px and optional Table of Contents about 200px; reading column capped; expanded tool screens can use the main grid |

At 360px and 390px, essential actions stay reachable without page-level horizontal overflow. Code and legitimately two-dimensional tables may use a labeled, keyboard-accessible scroll region. Offer wrapping where it preserves meaning. Test text zoom at 200% and reflow at 320 CSS px. On resizing from a drawer to a sidebar, restore focus or move it to the equivalent visible control. Reading Mode collapses peripheral panels and preserves the current anchor when toggled.

## Navigation

- Keep primary groups predictable. Use semantic landmarks, Skip to Content, breadcrumbs on detail pages, visible current item and contextual cross-links.
- Open Global Search with a visible control or `Ctrl+K` / `Cmd+K` when available. Scope keyboard handling to avoid stealing editor or system shortcuts. Support arrow keys, Enter and Escape within the results dialog, and return focus to the invoker.
- Preserve a filterable, deep-linkable results page alongside the transient command dialog. Show result type, title, matched field, version and visibility if relevant.
- Treat private or unauthorized data as absent in navigation and suggestions. Show a clear session recovery path when the user loses access.

## Sitemap

Route names are proposals. Module coverage and phase owners are in [PLANS.md](PLANS.md#module-map).

| Group | Tentative routes | Modules |
| --- | --- | --- |
| Read | `/handbook`, `/knowledge`, `/knowledge/manage` | M01, M02 |
| Explore | `/technology`, `/compare`, `/stacks`, `/compatibility`, `/cloud` | M03, M04, M05, M06, M18 |
| Learn | `/roadmaps`, `/tutorials`, `/playground` | M08, M09, M07 |
| Work | `/projects`, `/audit`, `/ai` | M11, M10, M12 |
| Library | `/library/prompts`, `/library/prompts/build`, `/library/agents`, `/library/templates`, `/library/snippets` | M13, M14, M15, M16, M17 |
| Personal | `/saved`, `/settings`, `/progress` | M19, M21 |
| Global | `/search` plus search dialog | M20 |

## User Flows

```mermaid
flowchart LR
  Search["Search or browse"] --> Read["Read a versioned guide"]
  Read --> Catalog["Inspect related technology"]
  Catalog --> Compare["Compare or check a stack"]
  Compare --> Project["Save a project stack"]
  Read --> Lab["Open tutorial or lab"]
  Lab --> Run["Run or view expected output"]
  Run --> Progress["Record progress"]
  Read --> Saved["Save bookmark or note"]
```

- **Publish.** Open a draft, validate metadata and license, preview rendered content, review and publish the chosen revision. Show link/search freshness and preserve edits if validation fails.
- **Choose a stack.** Pick variants from Catalog, compare and run compatibility checks. Show unknowns or conflicts beside evidence and allow a dated snapshot to be saved.
- **Audit a project.** Select an authorized asset, pick checks, review limits and start. Show status, read evidence with remediation links, and retry failed checks within current limits.
- **Build or use AI assets.** Open a library revision, fill prompt variables and preview. For approved provider actions, show context and cost before confirming. Preserve the preview if execution fails or is unavailable.

## Screen Specifications

| Surface | Primary content and action | Specific recovery |
| --- | --- | --- |
| Handbook and knowledge | Breadcrumb, title, revision, headings, reading actions, references and code examples. Authoring uses editor, existing revision metadata and preview. | Missing revision offers a safe link to the latest visible revision. Failed saves preserve draft and show conflicts. |
| Catalog, Compare, Compatibility | Filterable list, technology versions, comparison criteria and per-rule result. Narrow screens allow compact item switching and criterion-by-criterion view. | Reset filters, choose a verified version, inspect source when evidence is stale or contradictory. |
| Stack Builder and projects | Select versions, inspect issues, save named snapshot, manage artifacts and audit entry points. | Retain feature selections on failed save, validate import errors per item and retry with permission. |
| Roadmaps and labs | Prerequisite list with optional graph summary, steps, exercise inputs, progress and relevant runs. | Expose prerequisites and resume last saved step. Offer expected output when execution is unavailable. |
| Audit Center | Scope, check selector, run timeline, evidence and remediation. | Distinguish authorization, unsupported input and failed checks. Preserve selection for safe retries. |
| AI, prompt and agent library | Filter by type/version, inspect permissions and sources, edit variables and review provider payload/actions. | Preserve inputs when provider is disabled, throttled or unavailable. Offer offline preview when available. |
| Template and snippet library | Language, tags, preview, version, license, copy/export and supported run entry point. | Indicate missing variables, unavailable revision and overwrite decision before import. |
| Cloud Directory | Region, offer limits, eligibility, verified date and official source. | Indicate stale offers and unknown limits with links to verify. |
| Saved, Settings and Progress | Private bookmarks/notes, preference settings, theme, learning history and progress. | Preserve edits during transient failure and announce whether settings were persisted. |
| Search | Query input, filter groups, keyboard selection and result snippets with context. | Give spelling/filter recovery and a retry if the index is unavailable. |

## Components and Micro-interactions

| Component | Behavior |
| --- | --- |
| Actions, links and inputs | Visible hover, pressed and `:focus-visible` feedback. Transition color, border color and opacity only where they change. Use native disabled or pending semantics and a clear completion response. |
| Sidebar, disclosure and navigation drawer | Show selected state and current hierarchy. Animate entry and exit with opacity/translate when mounted, restore focus on dismissal and expose expanded state. |
| Dialog, dropdown, popover and toast | Fade with subtle position/scale on entry; animate mounted exit; keep keyboard focus immediate. Dismiss or restore focus correctly, use announcements suitable to status urgency. |
| Editor, tabs, code block and comparison table | Keep copy, run, wrap and export accessible. Provide selected tab semantics and transient copy feedback. Offer compact comparison without loss of evidence. |
| Forms, filter chips and sortable lists | Use visible labels and inline issues; show loading and success states. Show permitted drop targets and insertion feedback. Provide keyboard and single-pointer reorder controls. |

Proposed timings are 120ms for press/hover, 180ms ease-out for popover/toast entry, 220ms ease-out for drawer/dialog entry, and 100–140ms for exits. Transition opacity, color and transform-related properties. Reduced motion removes translate/scale or scrolling animation and retains immediate or brief color/opacity feedback. Keep controls responsive during animation.

## Theme and Reading Mode

Support System, Light and Dark. Persist preference across visits where storage is available and initialize theme without a disruptive flash. Syntax, status and focus tokens need counterparts in both modes. Reading Mode keeps heading anchors, code copy and inline references. Return focus and scroll position after toggling and after back navigation where possible.

## Loading, Empty, Error and Recovery

| State | Treatment |
| --- | --- |
| Loading | Reserve layout space. Preserve previous data only while it is valid for the same query and access scope. Mark pending operations and announce progress without repeating frames. |
| Empty | Explain the specific reason and offer an actionable next step such as clear filters, start a note or choose a supported runtime. |
| Error | Inline actionable text near the field or affected region. Provide a safe retry or correction path. Preserve unsent work and show failure severity in plain language. |
| Success | Confirm persisted actions where useful, update dependent state and announce via a polite status region. |
| Unavailable / stale | Explain disabled feature, offline mode, stale source or permissions. Offer appropriate recovery, safe reference or recorded output. |

## Playground Design

Desktop uses Code and Preview panels with a collapsible output area. On narrow widths use Editor, Preview and Output tabs with a reachable Run/Cancel action. The header shows language/runtime, source revision, allowed limits and the current run. Provide reset with confirmation for edits, accessible plain-text mode, expected output and differences, stdout/stderr, status and timestamps when available. Keyboard users need a documented way to move focus out of editors.

Run state announces Queued, Running or Cancel requested, then terminal state with actionable details. For unsupported runtime, quota, timeout or network restrictions, keep source editable and offer recorded output where available. Keep input/preview separated from application privileges as specified in [ARCHITECTURE.md](ARCHITECTURE.md#interactive-playground).

## Accessibility

Target WCAG 2.2 AA. Provide semantic controls and names, visible and unobscured focus, logical reading order, modal escape/focus restoration, labels and inline validation, alternative text and textual diagram summaries. Use 4.5:1 contrast for normal text, 3:1 for large text and applicable non-text UI contrasts. Target 44×44 CSS px for key touch controls and meet WCAG 2.5.8 where it applies. Provide status text in addition to visual signals, respect reduced motion and forced colors, and avoid keyboard traps.

Future acceptance needs automation and real-browser manual scenarios at 360px, 390px and 1280px. Cover long/short content, text zoom and 320 CSS px reflow, keyboard, screen reader, focus restoration and reduced motion, loading, empty, error and recovery states. Record emulation or real device in evidence. Phase 0 supplies design specifications. [WCAG 2.2](https://www.w3.org/TR/WCAG22/), [WAI-ARIA Authoring Practices](https://www.w3.org/WAI/ARIA/apg/)
