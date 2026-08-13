# Editorial Diagrams

**Self-contained HTML + SVG editorial diagrams. No build step. No Mermaid-slop.**

An agent skill that produces diagrams a designer wouldn't hate: flowcharts, architecture, org charts, Gantt, sequence, state machines, ER models, timelines, swimlanes, quadrants, radar, loops, pyramids, Venn, and more. Every output is one self-contained `.html` file with inline SVG, CSS custom-property brand tokens, print-safe layout, and zero external dependencies.

## What it does

- **36 diagram types** with a selection shortcut (flow, hierarchy, time, systems, sets, cycles, volume, boards, data platform)
- **Three variants per type:** minimal light, minimal dark, full-editorial
- **Brand read in ~60 seconds:** pulls palette + fonts from a website's CSS and derives working tokens (`--ink`, `--muted`, `--bg`, `--surface`, `--line`, `--accent`, `--accent-ink`)
- **Redraws Mermaid (.mmd) and draw.io (.drawio / .drawio.svg)** sources: preserves the model, replaces the presentation
- **Semantic patterns** for behavior-driven diagrams: fan-in queue, stage framework, secure paved road, compensating security layers, paired policy traces, governance catalog, unstructured-input-to-artifact
- **Optional accessible motion** (static remains the default) and optional PNG export

## Install

```bash
npx skills add pattnaik-subhankar/editorial-diagrams
```

Works with OpenClaw, Claude Code, Codex, and other agents that load SKILL.md knowledge packs.

## Design philosophy

- Deletion is the highest-quality move. Every node earns its place.
- The accent color is editorial, not a flag: 1-2 focal nodes per diagram.
- Target density 4/10. Above ~7 complex nodes, split into overview + detail.
- If a 3-column table says it better, use the table.

## License

MIT
