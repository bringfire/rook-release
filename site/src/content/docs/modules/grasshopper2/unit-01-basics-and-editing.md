---
title: "Unit 1: Basics, Library Resolution & Undoable Editing"
description: Resolve GH2 component io_ids via gh2_library, build a parametric circle-and-length chain, mutate sliders with expected_epoch concurrency, and verify gh2_undo.
sidebar:
  order: 3
---

Download the live-verified workbook: [unit-01-basics-and-editing.ghz](/rook-release/downloads/gh2/unit-01-basics-and-editing.ghz).

## What You Will Practice

- Creating a clean GH2 document (`gh2_document(action="new")`) and saving `.ghz` archives.
- Looking up exact `io_id` component identifiers with `gh2_library` (never guessing class names).
- Wiring a `Slider` -> `CircleRadius` -> `MeasureLength` numeric verification chain.
- Mutating slider values safely with `(doc_identity, expected_epoch)` optimistic concurrency and rolling back cleanly with `gh2_undo`.

## Key Component Identities

Rather than guessing internal component names, resolve them live from `gh2_library`:

| Role | Display / Tool Query | Verified GH2 Component Name | Notes |
|---|---|---|---|
| Numeric Parameter | `Slider` | Numeric Slider | Default `[0, 1]` domain |
| Circle Generator | `CircleRadius` | Circle by Radius (`Rd` input port) | Produces planar circle geometry |
| Numeric Output | `MeasureLength` | Curve Length (`Vl` output port) | Exposes exact circumference float for `gh2_inspect_output` |

## Step-by-Step Verification Flow

1. **Snapshot the initial canvas:** Call `gh2_snapshot` to record `doc_identity` and `expected_epoch`.
2. **Read baseline numeric output:** Call `gh2_inspect_output` on `MeasureLength` (`0.5` slider radius gives `2 * pi * 0.5 = 3.14159265...`).
3. **Apply an epoch-guarded slider edit:** Call `gh2_edit` with `set_slider` setting `value: 0.8` inside the slider's `[0, 1]` bounds. Re-inspect `MeasureLength` to confirm `5.02654824...`.
4. **Undo cleanly:** Refresh epoch if needed, call `gh2_undo`, and re-check `gh2_inspect_output` to verify the scalar length returns to `3.14159265...` with `0` errors in `gh2_errors`.

:::tip[Try it — paste to your agent]
```text
Open unit-01-basics-and-editing.ghz in Rhino 9, run gh2_edit(ops=[], solve=True) if the document is Expired, record the MeasureLength output via gh2_inspect_output, update the radius slider to 0.8 using gh2_edit with doc_identity and expected_epoch, verify the increased circumference, and then call gh2_undo to restore 3.14159.
```
:::

**Next:** [Unit 2 — Data Trees, Twigs & Persisted Modifiers](/rook-release/modules/grasshopper2/unit-02-datatrees-and-modifiers/) | **Overview:** [Grasshopper 2 Module](/rook-release/modules/grasshopper2/).
