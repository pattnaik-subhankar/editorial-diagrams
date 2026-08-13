# Diagram Type Catalog

Pick the type that matches the structure of the content. Read only the section for the type you chose. Every type ships as inline SVG in a single self-contained HTML file, in three variants (minimal light, minimal dark, full editorial).

## 1. Flowchart
- **Structure:** nodes + decision branches + direction
- **Anatomy:** process boxes, diamond decisions, labeled arrows, start/end caps
- **When:** decision logic, process walkthroughs, error paths

## 2. Architecture
- **Structure:** components + connections + boundaries
- **Anatomy:** component blocks, connection lines, optional zone grouping
- **When:** system overviews, deployment diagrams, integration maps

## 3. Sequence
- **Structure:** actors/lifelines + messages over time
- **Anatomy:** vertical lifelines, horizontal message arrows, activation bars
- **When:** API flows, protocol walks, request/response stories

## 4. State machine
- **Structure:** states + transitions + guards
- **Anatomy:** state nodes, arrowed transitions labeled with events, initial/final markers
- **When:** UI state flows, workflow engines, lifecycle models

## 5. ER / data model
- **Structure:** entities + fields + relations
- **Anatomy:** entity tables (name row + field rows), key markers, cardinality lines
- **When:** schemas, database designs, data dictionaries

## 6. Timeline
- **Structure:** events on a time axis
- **Anatomy:** horizontal/vertical axis, event ticks, alternating labels, period spans
- **When:** roadmaps, history, release plans, project phases

## 7. Swimlane
- **Structure:** lanes (roles/systems) + steps that cross lanes
- **Anatomy:** horizontal lanes with headers, step nodes, crossing connectors
- **When:** cross-functional processes, handoffs between teams/systems

## 8. Quadrant (2x2)
- **Structure:** two axes + positioned items
- **Anatomy:** four named quadrants, axis labels, positioned cards/dots
- **When:** prioritization, positioning, trade-off maps

## 9. Consultant 2x2
- **Structure:** like quadrant but each cell is a named scenario
- **Anatomy:** four cells with titles + short descriptions
- **When:** scenario matrices, strategy grids

## 10. Nested
- **Structure:** hierarchy by containment
- **Anatomy:** outer containers holding inner items, depth by nesting
- **When:** folder structures, taxonomies, bounded contexts

## 11. Tree
- **Structure:** parent-child relationships
- **Anatomy:** root, fanning children, connector lines
- **When:** decision trees, file trees, dependency trees

## 12. Org chart
- **Structure:** ownership + reporting lines
- **Anatomy:** role cards (name/title), solid reporting lines, optional dotted advisory lines
- **When:** team structures, RACI overviews, reporting lines

## 13. Venn
- **Structure:** set overlap
- **Anatomy:** circles, overlap regions, region labels
- **When:** overlap analysis, audience/feature intersection

## 14. Layer stack
- **Structure:** stacked abstractions
- **Anatomy:** horizontal bands, labels, optional connection arrows
- **When:** tech stacks, OSI-style models, dependency layers

## 15. Pyramid / funnel
- **Structure:** ranked hierarchy or drop-off
- **Anatomy:** narrowing bands; width = rank/volume
- **When:** priority ladders, conversion funnels, capability pyramids

## 16. Radar / spider
- **Structure:** multi-axis quantitative comparison
- **Anatomy:** N axes from a center, value polygon, axis labels
- **When:** skill matrices, multi-criteria comparison (3-5 axes)

## 17. Loop / flywheel
- **Structure:** stations around a hub, cycles
- **Anatomy:** circular station layout, directional arrows, optional shared-memory hub with dashed write-backs
- **When:** growth loops, feedback cycles, recurring systems

## 18. IT current-state
- **Structure:** legacy landscape + modernization targets
- **Anatomy:** legacy boxes, target groups, migration arrows, risk markers
- **When:** legacy modernization, portfolio rationalization (the before state)

## 19. Gantt
- **Structure:** tasks + time spans + dependencies
- **Anatomy:** task rows, date header, horizontal bars, dependency arrows, today marker
- **When:** project schedules, delivery plans

## 20. Bar chart
- **Structure:** quantitative comparison across categories
- **Anatomy:** category axis, value bars, gridlines (minimal), value labels
- **When:** discrete comparisons, rankings by magnitude

## 21. Line chart
- **Structure:** continuous trends over time
- **Anatomy:** time axis, one or few series, trend emphasis, no chartjunk
- **When:** trends, growth curves, before/after series

## 22. Scatter plot
- **Structure:** distribution/correlation between two variables
- **Anatomy:** two axes, point marks, optional trend line
- **When:** correlation, clustering, outlier spotting

## 23. Network
- **Structure:** nodes + links with zones
- **Anatomy:** device/service nodes, links, security zone boundaries
- **When:** network topology, service mesh maps

## 24. Mind map
- **Structure:** central topic + radiating subtopics
- **Anatomy:** center node, branch lines with labels, organic layout
- **When:** brainstorming, topic exploration

## 25. Kanban / board
- **Structure:** columns + cards
- **Anatomy:** column headers, card stacks, WIP limits optional
- **When:** workflow states, backlog views

## 26. Roadmap
- **Structure:** themes + time bands
- **Anatomy:** horizontal bands (now/next/later), theme rows, item chips
- **When:** product roadmaps, initiative plans

## 27. Sankey-style flow
- **Structure:** weighted flows between stages
- **Anatomy:** stage columns, bands whose width encodes volume
- **When:** allocation, conversion drop-off, traffic flows

## 28. Heatmap-style grid
- **Structure:** rows x columns with intensity
- **Anatomy:** grid cells shaded by value, legend, axis labels
- **When:** risk matrices, effort/impact grids

## 29. Customer journey
- **Structure:** stages + touchpoints + emotion
- **Anatomy:** stage columns, touchpoint rows, emotion curve overlay
- **When:** experience mapping, funnel walkthroughs

## 30. Decision matrix
- **Structure:** options x criteria with scores
- **Anatomy:** option rows, criteria columns, scored cells, total row
- **When:** vendor selection, option comparison

## Data-platform types (when the content is a data stack)
- **High-level:** end-to-end data stack on a container cluster
- **Process:** multi-actor sequential process with data handoffs
- **Medallion:** multi-tier data storage with quality levels and access policies (bronze/silver/gold)
- **Data flow:** role-scoped data flow: who does what at each pipeline step
- **DP integration:** integration topology: sources → core → consumers
- **DP security matrix:** per-role / per-component access permissions matrix

## Selection shortcut
- Direction/flow → Flowchart, Sequence, Swimlane, Data flow
- Hierarchy → Tree, Nested, Org chart, Layer stack, Pyramid
- Position/compare → Quadrant, Consultant 2x2, Radar, Decision matrix
- Time → Timeline, Gantt, Roadmap, Customer journey, Line
- Sets/overlap → Venn
- Cycles → Loop
- Systems → Architecture, Network, ER, State machine, IT current-state, High-level
- Volume → Funnel, Sankey, Bar
- Board/states → Kanban, State machine
- Data platform → High-level, Process, Medallion, Data flow, DP integration, DP security matrix

## Complexity budget
- Target density 4/10. Above ~7 true-complexity nodes: split into overview + detail. Above 9 nodes: probably two diagrams.
- If a 3-column table communicates the same thing, pick the table.
- If two types seem useful, pick the dominant axis; a semantic pattern adds behavior primitives, not a second layout grammar.

## Variants
Every type can ship as: **minimal light** (white bg, near-black ink, one accent), **minimal dark** (near-black bg, light ink, one accent), **full-editorial** (brand palette, background fills, meaningful flourishes).