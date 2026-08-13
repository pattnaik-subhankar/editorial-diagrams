---
name: editorial-diagrams
description: Create branded architecture, IT current-state, flowchart, sequence, state machine, ER/data model, timeline, swimlane, quadrant, radar/spider, loop/flywheel, nested, tree, org chart, layer stack, Venn, pyramid/funnel, bar, line, scatter, Gantt, high-level, process, medallion, data flow, DP integration, DP security matrix, mind map, kanban, roadmap, sankey-style flow, heatmap grid, customer journey, or decision matrix diagrams as standalone self-contained HTML with inline SVG (optional PNG export). Redraw .drawio/.drawio.svg or Mermaid .mmd sources at a chosen size/detail; onboard brand tokens from a website in about 60 seconds; apply semantic patterns, callouts, or optional accessible motion. Use when the user asks for any diagram, chart, or a redraw of an existing diagram file.
license: MIT
metadata:
  author: Subhankar Pattnaik
  version: "1.0.0"
---

# Editorial Diagrams

Create visual diagrams as self-contained HTML files with inline SVG and CSS, following an opinionated editorial design system. No build step, no JavaScript by default, no external images, fonts, or CDNs.

## 0. First-use style gate

Before generating the first diagram in a new project, verify the style guide is customized. Do not silently ship default-skinned diagrams into a branded project.

Open the tokens in this skill. If they are still the shipped defaults, pause and ask the user:

> "First diagram in this project. The style guide is still at default. Options: (a) pull from a website URL, (b) extract from an installed skill's token files, (c) extract from a local folder / design-system directory, (d) paste tokens manually, (e) proceed with the default for now."

Then branch:
- **(a)** follow [references/brand-extraction.md](references/brand-extraction.md) (site URL flow).
- **(b)/(c)** ask which skill or folder, glob for CSS/JSON/MD token files, map to semantic roles.
- **(d)** accept the user's tokens.
- **(e)** proceed; remind them onboarding can run later.

Once customized, skip this gate on subsequent runs.

## 1. Philosophy

**The highest-quality move is usually deletion.**

- Every node represents a distinct idea. Two nodes that always travel together are one node.
- Every connection carries information. If the relationship is obvious from layout, remove the line.
- The accent color is editorial, not a flag. 1-2 focal nodes per diagram. Accent on 5 nodes erases the signal.
- The diagram is done when nothing can be removed.

**Target density: 4/10.** Above ~7 nodes of true complexity, split into an overview + detail. Above 9 nodes, it is probably two diagrams.

## 2. When to use

Use for any of the visual types when a reader learns more from a visual than from prose, a table, or a bulleted list.

**Do not use for:**
- Quick unicode diagrams: use plain text.
- Lists of things: use a table or bullets.
- Simple before/after: use a table.
- One-shape "diagrams": write the sentence.

Before drawing, ask: *Would the reader learn more from this than from a well-written paragraph?* If no, do not draw.

## 3. Selection: semantic pattern first, then visual type

When behavior, state, enforcement, or risk carries the meaning, first pick a semantic pattern, then choose the nearest visual type for layout. If no pattern matches, choose the type directly.

| Behavioral trigger | Semantic pattern | Nearest type |
|---|---|---|
| Fan-in, queue depth, finite capacity, bottleneck | Fan-in queue / bottleneck | Data flow |
| Repeated input/governance/output slots across stages | Stage framework with semantic slots | Process |
| Conversation or loose input becomes a structured durable artifact | Unstructured input → structured artifact | Data flow |
| Two rule traces with pass/fail/skipped and first divergence | Paired policy-evaluation traces | Flowchart |
| Trust boundaries plus permitted/forbidden ingress or deploy paths | Secure paved road | Architecture |
| Controls grouped by where they are enforced | Governance / control catalog | Layer stack |
| Defenses compensate prior gaps; residual risk propagates | Compensating security layers | Layer stack |

The pattern owns semantic primitives and a tighter budget; the type owns layout grammar. Use motion only when requested; static remains the default.

## 4. Workflow

1. **Clarify intent** (one question max): who looks at this, what should they conclude?
2. **Select:** semantic pattern (if behavior/risk), then visual type from [references/diagram-types.md](references/diagram-types.md). Read only the section for the chosen type.
3. **Brand:** run the style gate (section 0) once, then [references/brand-extraction.md](references/brand-extraction.md) (~60 seconds). No site and no tokens: use the default palette and say so.
4. **Draft:** lay out on an 8px rhythm grid, apply the design rules, then do one deletion pass.
5. **Output:** save as `kebab-case-name.html` (single self-contained file). Offer minimal-light / minimal-dark / full-editorial variants only when the user wants options; otherwise ship the variant that fits the destination (docs/print → light, slides/screens → dark, published → editorial). PNG export (optional): headless-browser screenshot at 2x, same self-contained rules.
6. **Quality gates (always):**
   - Self-contained: no `http(s)://` references anywhere in the file.
   - Open test: render (headless screenshot if available), check no overflow, cut labels, or overlap.
   - Contrast: body text AA 4.5:1, display text 3:1, accent checked too.
   - Print: `@media print` renders clean.

## 5. Output contract

- Single `.html`; all SVG inline in the body.
- No `<script>` unless the user opts into accessible motion (then: `prefers-reduced-motion` respected, motion off by default).
- System font stack by default: `ui-sans-serif, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif` (or the brand stack).
- CSS custom properties at the top of one `<style>` block: `--ink, --muted, --bg, --surface, --line, --accent, --accent-ink, --font-display, --font-body`.
- Responsive: SVG `viewBox` + `max-width: 100%`; legible at 360px.
- Dark and light variants must each be complete.

## 6. Design rules

- **Typography:** max two sizes plus a caps/label style. Headings set hierarchy; labels stay muted.
- **Shapes:** one geometry per diagram (sharp for technical/editorial, small radii for friendly). Never mix.
- **Lines:** consistent stroke weight; arrows only where direction matters; orthogonal for flow, curved for organic.
- **Spacing:** 8px rhythm; equal gutters; outer padding min 24px.
- **Color:** neutral base, one accent (rarely a second, desaturated). No rainbow palettes. Fill only for meaning.
- **Labels:** sentence case titles, uppercase+letterspaced micro-labels. Nothing below 10px.
- **Alignment:** every node shares at least one axis with a neighbor.
- **No library slop:** no default drop shadows, no Mermaid palette, no emoji-as-icons.

## 7. Redrawing Mermaid or draw.io

Follow [references/redraw-guide.md](references/redraw-guide.md). Preserve the model (nodes, edges, lanes, containment, cardinality, durations); replace the presentation. Never render the source's default styling. Ask for format/size/detail only if unspecified.

## 8. References

- [references/diagram-types.md](references/diagram-types.md) — full type catalog; read only the chosen type's section
- [references/brand-extraction.md](references/brand-extraction.md) — the 60-second brand read (site/skill/folder/paste flows)
- [references/redraw-guide.md](references/redraw-guide.md) — Mermaid and draw.io redraw procedures
- [templates/editorial-template.html](templates/editorial-template.html) — starter scaffold with light/dark/editorial tokens