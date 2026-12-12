---
name: grasshopper2
description: >
  Use when working with Grasshopper 2 (.ghz archives), an active Grasshopper 2
  document in Rhino 9, explicit Grasshopper 2 authoring/editing/scripting/clusters,
  gh2_bake provenance/GraphRoots workflows, or GH2 knowledge queries.
---

# Grasshopper 2 Workflow

## Generation Routing (Never Guess by Rhino Version)

Rhino 9 can host **both** Grasshopper 1 (`.gh` / `.ghx`) and Grasshopper 2 (`.ghz`). Select the `gh2_*` tool surface **only** by Grasshopper generation:

- target file or artifact is `.ghz`;
- active Grasshopper document is Grasshopper 2 (verified via `gh2_snapshot` / target selection); or
- the user explicitly asks for Grasshopper 2 (`gh2_*`).

Never map "Rhino 9" blindly to `gh2_*`. Use `gh_*` tools for Grasshopper 1 `.gh` / `.ghx` definitions even when hosted inside Rhino 9 (`Gh2PolicyGuard` enforces separation).

## Stage Authorization Guard

Always honor the caller's stage boundaries:

- **When invoked from a read-only `design` or `plan` stage:** Use **only** the strict read-only four-tool allowlist — `gh2_knowledge_query`, `gh2_library`, `gh2_snapshot`, and `gh2_provenance` — with zero mutations or knowledge writes. Do **not** call `gh2_edit`, `gh2_create_script`, `gh2_update_script`, `gh2_reference`, `gh2_cluster`, `gh2_bake`, `gh2_undo`, mutating `gh2_document` actions, `gh2_knowledge_index`, or `gh2_record_learning`.
- **Execution stage:** Bounded mutations are authorized only when explicitly executing an approved brief, design, or plan.

## Pre-Flight Knowledge & Live Admission

1. **Advisory knowledge first:** Call `gh2_knowledge_query` for Grasshopper 2 idioms, modifiers, scripting patterns, or known caveats. Treat knowledge hits as advisory only; live host metadata always wins.
2. **Admit live target and epoch:** Call `gh2_library` to resolve exact component `io_id`s (do not guess names) and call `gh2_snapshot` to obtain `doc_identity`, `expected_epoch`, and live topology.
3. **Reopened `.ghz` documents:** Freshly reopened `.ghz` files start in phase `Expired` until solved once with `gh2_edit(ops=[], solve=True)`.

## Authoring, Editing & Verification

- **Canvas mutations (`gh2_edit`):** Pass `(doc_identity, expected_epoch)` on every mutating call. Keep `set_slider` values within the slider's declared domain (`[0, 1]` by default unless configured otherwise). Use `set_modifiers` (`flatten`, `graft`, `simplify`) and `create_group` (`OpenColor.Family` swatches such as `"Blue"`).
- **Undo (`gh2_undo`):** Use fresh epoch tokens and verify state recovery via `gh2_inspect_output`.
- **Scripts (`gh2_create_script`, `gh2_update_script`):** Edit C# and Python 3 script bodies in place with `gh2_update_script(doc_identity=..., expected_epoch=..., object_id=..., body=...)` to preserve existing downstream wires; resolve pin names from live metadata and use explicit types in C# bodies.
- **Rhino referencing (`gh2_reference`):** Bind Rhino 9 object GUIDs only to **unwired** reference-capable input parameters, and pair live reference flows with self-contained fallbacks where appropriate.
- **Clusters (`gh2_cluster`):** Verify returned generated boundary pin names/IDs plus internal and external wire continuity.
- **Post-edit check:** Run `gh2_errors` (confirm `errors == []`) and `gh2_inspect_output`. When inspecting geometry quantitatively, wire a scalar measurement component (`MeasureLength`, radius, area) rather than relying on geometry `ToString()` strings.
- **Offline `.ghz` topology:** Use `gh2_graphroots_snapshot(path=...)` or the offline reader API/CLI (`rook_gh2_reader.extract_topology` / `Rook.Gh2.Reader.Cli topology <file> --table gh2/contracts/examined-types-table.json --limits gh2/contracts/limits.json`) without a running Rhino process.

## Baking, Provenance & GraphRoots

- **Tracked baking (`gh2_bake`):** Provide a caller-assigned UUIDv4 `execution_id`, `bake_key`, and `update_mode` (`"replace"` or `"append"`). `update_mode="replace"` supersedes prior Rhino 9 objects under the same `bake_key` and returns `deletedRhinoGuids`.
- **Staleness checks (`gh2_provenance`):** Use `verify_live=True` to check `rook.provenance.v1` (`<= 512 B` UserString stamps) against the SQLite WAL provenance ledger (`fresh` vs `stale` / `superseded_by_rebake`).
- **GraphRoots export:** Use `gh2_graphroots_snapshot` to inspect canonical graph snapshots (live and offline snapshots match cleanly) and `gh2_graphroots_push(output_path=...)` for local bundle export.

## Recording Learnings (Explicit Only)

Never call `gh2_record_learning` automatically after routine execution. Write a durable user note via `gh2_record_learning` (or rebuild via `gh2_knowledge_index`) **only** when explicitly requested by the user or when persisting a verified, reusable GH2 discovery.
