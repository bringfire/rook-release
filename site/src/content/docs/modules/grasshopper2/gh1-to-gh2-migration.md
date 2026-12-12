---
title: GH1 to GH2 Migration Guide
description: Practical mapping from Grasshopper 1 (.gh/.ghx) and gh_* tools to Grasshopper 2 (.ghz) and Rook's gh2_* tool surface on Rhino 9.
sidebar:
  order: 2
---

Grasshopper 2 replaces XML/binary `.gh`/`.ghx` storage with structured `.ghz` ZIP archives containing GH2 document/data streams, replaces `GH_Structure` branches with Trees and Twigs, attaches first-class MetaData directly to items, and introduces modernized C# and Python 3 script components.

## Tool Surface Mapping

| Workflow Concept | Grasshopper 1 (`gh_*`) | Grasshopper 2 (`gh2_*`) | Key Difference in GH2 |
|---|---|---|---|
| Archive Inspection (Offline) | Live-only (`gh_snapshot`, `gh_structure_query`; no offline archive reader) | `gh2_graphroots_snapshot(path=...)` + offline reader (`rook_gh2_reader` / `Rook.Gh2.Reader.Cli`) | Reads `.ghz` ZIP archive topology and streams cleanly without Rhino |
| Live Catalog & Search | `gh_library`, `gh_batch_component_info` | `gh2_library`, `gh2_knowledge_query` | Resolves `io_id` component identifiers and local SQLite FTS5 notes |
| Live State & Epochs | `gh_snapshot`, `gh_status` | `gh2_snapshot` | Returns `doc_identity` + monotonic `expected_epoch` per document |
| Canvas Mutation | `gh_edit` | `gh2_edit`, `gh2_undo` | Batch ops (`add_object`, `connect`, `set_slider`, `set_modifiers`, `create_group`) |
| Rhino Binding | `gh_set_reference`, `gh_get_reference` | `gh2_reference` | Binds Rhino 9 object GUIDs into unwired reference-capable inputs |
| Scripting | `gh_create_script`, `gh_update_script` | `gh2_create_script`, `gh2_update_script` | Wire-preserving edits across C# and Python 3 script bodies |
| Reuse & Encapsulation | `gh_cluster` | `gh2_cluster` | Generates boundary pins while preserving internal and external wires |
| Diagnostics & Output | `gh_errors`, `gh_inspect_output` | `gh2_errors`, `gh2_inspect_output` | Reports structured `errors[]` plus twig paths, item values, and MetaData |
| Baking & Lineage | `gh_bake_output` | `gh2_bake`, `gh2_provenance` | Stamps `<= 512 B` `rook.provenance.v1` JSON on Rhino 9 objects and tracks `replace` supersession |
| GraphRoots Export | None (GH2-only feature) | `gh2_graphroots_snapshot`, `gh2_graphroots_push` | Live and offline GraphRoots snapshots produce matching canonical graphs |

## Five Habits to Adjust Early

1. **Always inspect scalar outputs numerically:** Geometry values serialize via `ToString()`. Wire a scalar measurement component (`MeasureLength`, radius, or area) when an automated test or agent needs an exact numeric check.
2. **Respect slider domains:** New GH2 sliders default to `[0, 1]`. Passing an out-of-range value to `set_slider` is rejected cleanly; stay within bounds or update the slider range explicitly.
3. **Solve after reopening `.ghz` files:** Reopened `.ghz` documents initially report phase `Expired` until solved with `gh2_edit(ops=[], solve=True)`.
4. **Separate Rhino 9 awareness from GH2 selection:** Only pick `gh2_*` for `.ghz` paths, active GH2 docs, or explicit GH2 tasks.
5. **Pair `doc_identity` with `expected_epoch`:** Every mutating edit checks the current epoch to prevent blind overwrites after interactive canvas changes.

Next: [Unit 1 — Basics, Library Resolution & Undoable Editing](/rook-release/modules/grasshopper2/unit-01-basics-and-editing/).
