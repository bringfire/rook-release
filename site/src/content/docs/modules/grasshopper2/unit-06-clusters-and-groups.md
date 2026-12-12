---
title: "Unit 6: Clusters, Boundary Pins & Groups"
description: Organize root-canvas components into color-tagged groups and encapsulate subgraphs into reusable Grasshopper 2 clusters with boundary pins and offline topology parity.
sidebar:
  order: 8
---

Download the live-verified workbook: [unit-06-clusters-and-groups.ghz](/rook-release/downloads/gh2/unit-06-clusters-and-groups.ghz).

## Canvas Groups & Cluster Encapsulation

Grasshopper 2 groups use named `OpenColor.Family` swatches (such as `"Blue"` or `"Green"`), created cleanly through `gh2_edit` `create_group` operations.

To package reusable subgraph logic into a single node:

1. Select connected components on the root canvas and invoke `gh2_cluster(name="Unit06FacadeCell")`.
2. Inspect the returned generated boundary pin names/IDs and confirm both internal cluster wires and external root-canvas wires stay valid.
3. Verify the evaluated cluster output (`13.0` in `unit-06-clusters-and-groups.ghz`).
4. Inspect the saved `.ghz` offline using `gh2_graphroots_snapshot(path=...)` (and `rook_gh2_reader.extract_topology` / `Rook.Gh2.Reader.Cli topology`) — multi-document `.ghz` cluster definitions expose both the root document and embedded cluster document (`2` topology docs total).

:::tip[Try it — paste to your agent]
```text
Inspect unit-06-clusters-and-groups.ghz offline with gh2_graphroots_snapshot(path=...) and rook_gh2_reader.extract_topology to verify all 2 embedded documents (root canvas plus cluster internals), then open it in Rhino 9, solve with gh2_edit(ops=[], solve=True), and check the cluster output with gh2_inspect_output.
```
:::

**Previous:** [Unit 5 — C# and Python 3 Scripting](/rook-release/modules/grasshopper2/unit-05-scripting-csharp-py3/) | **Next:** [Unit 7 — Baking, Provenance & GraphRoots](/rook-release/modules/grasshopper2/unit-07-baking-provenance-graphroots/).
