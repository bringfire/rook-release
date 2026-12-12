---
title: "Unit 2: Data Trees, Twigs & Persisted Modifiers"
description: Apply flatten, graft, and simplify parameter modifiers with gh2_edit, verify live twig structures before and after reopen, and inspect persisted modifiers offline.
sidebar:
  order: 4
---

Download the live-verified workbook: [unit-02-datatrees-and-modifiers.ghz](/rook-release/downloads/gh2/unit-02-datatrees-and-modifiers.ghz).

## Trees, Twigs & Persisted Modifiers

In Grasshopper 2, every data structure is a tree composed of addressed **twigs** (such as `{0}`, `{1}`, `{2}`), each holding items and optional MetaData. Input and output ports carry persistent modifiers (`graft`, `flatten`, `simplify`) that reshape incoming or outgoing twigs automatically during solve.

## Live & Offline Parity Checks

Offline `.ghz` topology extraction reads **persisted graph structure** (objects, wires, and port modifiers), whereas evaluated twig outputs come from solving the graph inside Rhino 9:

1. **Apply modifiers live:** Call `gh2_edit` with `set_modifiers` targeting the downstream parameter ports (`graft` to fan 3 items into twigs `{0}`, `{1}`, `{2}`; `flatten` to collapse back into `{0}`; `simplify` on a nested twig).
2. **Verify immediately:** Inspect twig paths via `gh2_inspect_output` (`twigs[].items`) on both the grafted branch (`["{0}", "{1}", "{2}"]`) and the flattened comparison branch (`["{0}"]`).
3. **Save, reopen, and re-solve:** Remember that a freshly reopened `.ghz` starts in phase `Expired`. Run `gh2_edit(ops=[], solve=True)` before re-reading `gh2_inspect_output`.
4. **Verify offline without Rhino:** Inspect the saved `.ghz` offline using the `rook_gh2_reader.extract_topology` Python API (or `Rook.Gh2.Reader.Cli topology`) and check `ports[].modifiers` to confirm `flatten`, `graft`, and `simplify` flags persisted on disk, alongside `gh2_graphroots_snapshot(path=...)` for canonical graph structure.

:::tip[Try it — paste to your agent]
```text
Open unit-02-datatrees-and-modifiers.ghz in Rhino 9, solve with gh2_edit(ops=[], solve=True), compare the grafted and flattened twig paths with gh2_inspect_output, and verify persisted parameter modifiers in the saved archive using gh2_snapshot and rook_gh2_reader.extract_topology.
```
:::

**Previous:** [Unit 1 — Basics & Editing](/rook-release/modules/grasshopper2/unit-01-basics-and-editing/) | **Next:** [Unit 3 — MetaData Pipelines](/rook-release/modules/grasshopper2/unit-03-metadata-pipelines/).
