---
title: "Unit 3: MetaData Pipelines"
description: Attach structured MetaData key/value attributes to GH2 data items upstream, transform data downstream, and verify metadata survival across save and reopen.
sidebar:
  order: 5
---

Download the live-verified workbook: [unit-03-metadata-pipelines.ghz](/rook-release/downloads/gh2/unit-03-metadata-pipelines.ghz).

## First-Class Item MetaData in GH2

Unlike Grasshopper 1 (where labels and attributes normally lived on separate parallel lists that drifted out of sync across tree operations), Grasshopper 2 attaches **MetaData** entries directly to each individual `Pear` item flowing through a wire.

In `unit-03-metadata-pipelines.ghz`, upstream items carry explicit keys (`rook_unit` and `material_tag`), travel through downstream geometry/data transformation components, and preserve their keys at the final output port.

## Verification Checklist

- Confirm upstream MetaData keys (`rook_unit`, `material_tag`) appear in `gh2_inspect_output` on the seed parameter.
- Confirm those exact keys and values survive downstream transformation without creating parallel attribute lists.
- Save, reopen in Rhino 9, run `gh2_edit(ops=[], solve=True)`, and verify the downstream MetaData remains intact with `0` component errors in `gh2_errors`.

:::tip[Try it — paste to your agent]
```text
Open unit-03-metadata-pipelines.ghz in Rhino 9, trigger a solve with gh2_edit(ops=[], solve=True), and inspect the downstream output with gh2_inspect_output to verify that rook_unit and material_tag MetaData survived intact.
```
:::

**Previous:** [Unit 2 — Data Trees & Modifiers](/rook-release/modules/grasshopper2/unit-02-datatrees-and-modifiers/) | **Next:** [Unit 4 — Rhino Referencing & Self-Contained Fallbacks](/rook-release/modules/grasshopper2/unit-04-rhino-referencing/).
