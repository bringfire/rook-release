---
title: "Unit 4: Rhino Referencing & Self-Contained Fallbacks"
description: Bind Rhino 9 geometry into unwired Grasshopper 2 reference-capable parameters using gh2_reference alongside resilient self-contained fallback branches.
sidebar:
  order: 6
---

Download the live-verified workbook: [unit-04-rhino-referencing.ghz](/rook-release/downloads/gh2/unit-04-rhino-referencing.ghz).

## Live Referencing with Resilient Fallbacks

Production Grasshopper 2 definitions frequently pull geometry from an open Rhino 9 document while keeping deterministic defaults for offline or clean-document validation.

`unit-04-rhino-referencing.ghz` demonstrates both patterns in one canvas:

- **Live Reference Branch:** An unwired reference-capable Curve parameter bound to a Rhino 9 object via `gh2_reference`, feeding `MeasureLength` (verified length `12.0` when bound to a test line of length `12.0`).
- **Self-Contained Fallback Branch:** An internal `Slider` value (`0.6`) feeding an independent geometry/numeric path so the archive continues to evaluate with `0` errors even when the Rhino object is absent or opened in a blank `.3dm`.

## Workflow Rules

1. Target only **unwired** reference-capable parameters with `gh2_reference`; never overwrite driven input wires silently.
2. Supply explicit Rhino 9 object GUIDs returned by Rhino read/create tools and guard every mutation with `(doc_identity, expected_epoch)`.
3. Verify both the bound branch (`gh2_inspect_output`) and `gh2_errors` (`0` errors) before and after testing missing-reference fallback behavior.

:::tip[Try it — paste to your agent]
```text
Open unit-04-rhino-referencing.ghz in Rhino 9, bind a newly drawn test curve GUID to the reference curve parameter using gh2_reference, solve with gh2_edit(ops=[], solve=True), and verify the measured curve length and fallback branch output with gh2_inspect_output.
```
:::

**Previous:** [Unit 3 — MetaData Pipelines](/rook-release/modules/grasshopper2/unit-03-metadata-pipelines/) | **Next:** [Unit 5 — C# and Python 3 Scripting](/rook-release/modules/grasshopper2/unit-05-scripting-csharp-py3/).
