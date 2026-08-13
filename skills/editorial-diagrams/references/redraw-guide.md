# Redrawing Mermaid and draw.io Sources

Preserve the model. Replace the presentation. The user's source is a specification, not a style reference.

## Mermaid (.mmd)

1. **Read the source** (`flowchart TD`, `sequenceDiagram`, `stateDiagram-v2`, `gantt`, `erDiagram`, `pie`, `graph LR`, etc.). Identify the real structure: nodes, edges, direction, labels, lanes, containment, cardinality, durations.
2. **Map to a catalog type** from [diagram-types.md](diagram-types.md). Example: `flowchart` with decisions → Flowchart; `gantt` → Gantt; `stateDiagram` → State machine; `erDiagram` → ER.
3. **Rebuild as editorial SVG:**
   - Lay out the nodes yourself on the 8px grid; do not reproduce Mermaid's auto-layout quirks (crossing edges, arbitrary angles).
   - Re-type labels: sentence case titles, uppercase micro-labels, muted metadata.
   - Apply brand tokens from [brand-extraction.md](brand-extraction.md) or the user's brand.
   - Keep every node and edge; drop only Mermaid's default styling artifacts.
4. **Detail level:** ask only if the user did not specify: keep-all (full labels + sub-steps), standard (main nodes + edges), minimal (skeleton). Default: standard.

## draw.io / diagrams.net (.drawio / .drawio.svg / .drawio.png)

1. **Source formats:** `.drawio` (XML) or `.drawio.svg` (SVG with embedded mxGraphModel). Extract `<mxCell>` elements: vertexes (`vertex="1"`) with `value` labels, edges (`edge="1"`) with `source`/`target` and labels.
2. **Parse the model:** node list (id → label), edge list (source → target → label), group/container cells (`parent` attributes), swimlane cells.
3. **Rebuild as editorial SVG:**
   - Containers → Nested/Layer/Zone; swimlanes → Swimlane; plain boxes+arrows → Flowchart/Architecture per content.
   - Ignore the source `style` attribute entirely. Keep only structural shape kind (rounded/diamond/cylinder/hexagon) where it carries meaning (process/database/decision).
   - Apply brand tokens + editorial rules.
4. **Verify:** every source vertex has a visual counterpart. Count source vertexes vs output nodes and confirm equal (or note deliberate merges).

## General redraw rules

- Never paste the source's rendered output; always rebuild.
- Preserve labels verbatim unless the user asks for rewording; truncate only with an ellipsis + note.
- Keep the source's direction/reading order (top-down vs left-right) unless the destination argues otherwise.
- Offer the three variants only when asked; default: light for docs/print, dark for slides, editorial for published.
