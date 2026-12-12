---
title: Grasshopper 2 Module
description: Offline-first .ghz topology inspection, live Rhino 9 canvas authoring, scripting, clusters, bake provenance, GraphRoots snapshots, and hybrid local knowledge for Grasshopper 2.
sidebar:
  order: 1
---

Rook supports **Grasshopper 2 (`.ghz`)** natively alongside Grasshopper 1 through 21 dedicated `gh2_*` MCP tools. Offline inspection, GraphRoots topology export, and local knowledge lookup work without a running Rhino process, while live canvas authoring, scripting, and provenance-tracked baking talk directly to Rhino 9 through Rook's native/managed bridge.

![Rook Grasshopper 2 Architecture](/rook-release/assets/gh2/gh2-architecture.svg)

## Routing by Generation, Not Rhino Version

Rhino 9 can host **both** Grasshopper 1 (`.gh` / `.ghx`) and Grasshopper 2 (`.ghz`). Rook routes tools by **Grasshopper generation**, never by assuming that Rhino 9 means Grasshopper 2:

- Use `gh2_*` tools when working with a `.ghz` archive, an active Grasshopper 2 document, or an explicit Grasshopper 2 workflow.
- Continue using `gh_*` tools for Grasshopper 1 `.gh` / `.ghx` definitions, even inside Rhino 9.
- See the [GH1 to GH2 Migration Guide](/rook-release/modules/grasshopper2/gh1-to-gh2-migration/) for exact mapping between `gh_*` and `gh2_*` concepts.

## 21 Tools Across 3 Profiles

| Profile | Included `gh2_*` Tools | Intended Use |
|---|---|---|
| `full` | All 21 `gh2_*` tools | Interactive authoring, editing, scripting, baking, and indexing |
| `readonly` | Offline readers, `gh2_knowledge_query`, `gh2_library`, `gh2_snapshot`, `gh2_errors`, `gh2_inspect_output`, `gh2_provenance`, `gh2_graphroots_snapshot` | Design review, audit, planning, and safe inspection |
| `lean` | Top-level `rook_tools_search` discovery | Minimal initial context window with on-demand admission |

## 7-Unit Executable Curriculum

Every unit below ships with a live-verified `.ghz` example checked for both Rhino 9 execution and byte-identical C#/Python offline topology parity:

1. [Unit 1 — Basics, Library Resolution & Undoable Editing](/rook-release/modules/grasshopper2/unit-01-basics-and-editing/)
2. [Unit 2 — Data Trees, Twigs & Persisted Modifiers](/rook-release/modules/grasshopper2/unit-02-datatrees-and-modifiers/)
3. [Unit 3 — MetaData Pipelines](/rook-release/modules/grasshopper2/unit-03-metadata-pipelines/)
4. [Unit 4 — Rhino Referencing & Self-Contained Fallbacks](/rook-release/modules/grasshopper2/unit-04-rhino-referencing/)
5. [Unit 5 — C# and Python 3 Scripting](/rook-release/modules/grasshopper2/unit-05-scripting-csharp-py3/)
6. [Unit 6 — Clusters, Boundary Pins & Groups](/rook-release/modules/grasshopper2/unit-06-clusters-and-groups/)
7. [Unit 7 — Baking, Provenance & GraphRoots](/rook-release/modules/grasshopper2/unit-07-baking-provenance-graphroots/)

For how the hybrid SQLite FTS5 knowledge store and agent skill work together, see [Knowledge Store & Agent Workflow](/rook-release/modules/grasshopper2/knowledge-and-provenance-workflow/).

:::tip[Try it — paste to your agent]
```text
Query gh2_knowledge_query for slider editing and provenance baking idioms, then inspect the active Grasshopper 2 document with gh2_snapshot before proposing any changes.
```
:::
