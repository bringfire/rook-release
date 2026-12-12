---
title: "Unit 7: Baking, Provenance & GraphRoots"
description: Execute Replace-mode baking with execution_id and bake_key provenance tracking, verify live stale vs fresh status, and export canonical GraphRoots bundles.
sidebar:
  order: 9
---

Download the live-verified workbook: [unit-07-baking-provenance-graphroots.ghz](/rook-release/downloads/gh2/unit-07-baking-provenance-graphroots.ghz).

![GH2 Bake Provenance & GraphRoots Loop](/rook-release/assets/gh2/gh2-provenance-loop.svg)

## Supersession & Live Staleness Verification

Every `gh2_bake` call records a UUIDv4 `execution_id`, a logical `bake_key`, and an `update_mode` (`"replace"` or `"append"`). On each baked Rhino 9 object, Rook attaches a compact (`<= 512 B`) `rook.provenance.v1` UserString alongside an entry in the SQLite WAL provenance ledger:

1. **First bake (`execution_id: <uuid4-1>`):** Bakes geometry into Rhino 9 under `bake_key` with `update_mode: "replace"`. `gh2_provenance(verify_live=True)` reports `status: "fresh"`.
2. **Second bake (`execution_id: <uuid4-2>`, same `bake_key`, `update_mode: "replace"`):** Replaces the previous baked geometry in Rhino 9 and returns the superseded object GUIDs in `deletedRhinoGuids`.
3. **Inspect supersession:** `gh2_provenance(verify_live=True)` reports `status: "stale"` with `"superseded_by_rebake"` in `reasons` for the first bake, and `status: "fresh"` for the second bake.

## Canonical GraphRoots Parity

Running `gh2_graphroots_snapshot` against a saved `.ghz` open in Rhino 9 produces the exact same canonical GraphRoots structure as offline `.ghz` parsing (`live == offline`), and `gh2_graphroots_push(output_path=...)` writes an inspection-ready local JSON bundle cleanly with zero external network side effects.

:::tip[Try it — paste to your agent]
```text
Open unit-07-baking-provenance-graphroots.ghz in Rhino 9, bake twice using the same bake_key with update_mode="replace" and distinct UUIDv4 execution_id values, inspect gh2_provenance(verify_live=True) to compare stale vs fresh status, and run gh2_graphroots_snapshot to confirm live and offline graph parity.
```
:::

**Previous:** [Unit 6 — Clusters & Groups](/rook-release/modules/grasshopper2/unit-06-clusters-and-groups/) | **Next:** [Knowledge Store & Agent Workflow](/rook-release/modules/grasshopper2/knowledge-and-provenance-workflow/).
