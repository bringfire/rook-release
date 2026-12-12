---
title: "Unit 5: C# and Python 3 Scripting"
description: Create and update Grasshopper 2 C# and Python 3 script components via gh2_create_script and gh2_update_script without breaking downstream wires.
sidebar:
  order: 7
---

Download the live-verified workbook: [unit-05-scripting-csharp-py3.ghz](/rook-release/downloads/gh2/unit-05-scripting-csharp-py3.ghz).

## Wire-Preserving Script Editing

Both C# and Python 3 are first-class script components in Grasshopper 2. Modifying an existing script body must leave existing canvas wires intact so downstream logic keeps solving cleanly.

In `unit-05-scripting-csharp-py3.ghz`:

- A typed **C#** script feeds a **Python 3** script in series through 3 canvas wires into the downstream numeric output (`15.5` initial opened baseline).
- Calling `gh2_update_script(doc_identity=..., expected_epoch=..., object_id=..., body=...)` updates the C# and Python 3 script bodies in place (`15.5 -> 17.0`) while preserving all `3` connected wire endpoints verbatim.

## Best Practices

- Keep C# script bodies strongly typed without assuming implicit `using System;` aliases beyond what the script template provides, or qualify namespaces explicitly (e.g., typed `double` arithmetic `y = x * 2.0;`).
- Resolve script parameter names from the live `gh2_create_script` / `gh2_snapshot` pin metadata rather than hardcoding `out` or positional indices.
- Check `gh2_errors` immediately after `gh2_update_script` to catch compile diagnostics before inspecting downstream values.

:::tip[Try it — paste to your agent]
```text
Open unit-05-scripting-csharp-py3.ghz, solve it, record the connected wire endpoints around the C# and Python 3 script components from gh2_snapshot, update the Python 3 body using gh2_update_script, and confirm gh2_errors is empty while the numeric output updates cleanly and all 3 wires remain attached.
```
:::

**Previous:** [Unit 4 — Rhino Referencing](/rook-release/modules/grasshopper2/unit-04-rhino-referencing/) | **Next:** [Unit 6 — Clusters, Boundary Pins & Groups](/rook-release/modules/grasshopper2/unit-06-clusters-and-groups/).
