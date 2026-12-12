---
title: Knowledge Store & Agent Workflow
description: Understand Rook's hybrid GH2 SQLite FTS5 knowledge store, offline-by-default indexing, user-note shadowing, and generation-routed agent skills.
sidebar:
  order: 10
---

Rook pairs executable `.ghz` verification with a local, offline-first Grasshopper 2 knowledge base isolated strictly from Grasshopper 1 notes.

![GH2 Hybrid Knowledge Pipeline](/rook-release/assets/gh2/gh2-knowledge-flow.svg)

## Three Single-Purpose Knowledge Tools

| Tool | Profile Availability | What It Does |
|---|---|---|
| `gh2_knowledge_query` | `full`, `readonly` | Searches rebuildable `DELETE`-mode SQLite FTS5 (`recipes`, `components`, `struggles`, `topics`, local Rhino 9 docs, user learnings). Falls back read-only to bundled and user notes when the SQLite index is unbuilt; searches FTS5 once indexed. |
| `gh2_knowledge_index` | `full` | Rebuilds `<data_dir>/gh2-knowledge.sqlite3` from bundled clean-room notes + local Rhino 9 corpus (`include_live_library=False` by default for deterministic offline builds). |
| `gh2_record_learning` | `full` | Persists an authoritative user-authored note in `<data_dir>/gh2-user-notes/` and updates FTS5 immediately. Matching `note_id` shadows bundled curated notes. |

## Strict Clean-Room Isolation

- **Bundled wheel assets stay clean-room:** Rook ships authored notes and executable curriculum `.ghz` files only. Installed Rhino 9 `.spec`, `.term`, `.topic`, and XML docs are parsed strictly locally on the user's machine during indexing.
- **Knowledge never overrules live state:** `gh2_knowledge_query` helps agents discover idioms, caveats, and component categories early, while live `gh2_library` and `gh2_snapshot` always remain authoritative for ports, domains, and `doc_identity` / `expected_epoch`.
- **Execution stays clean:** `.agents/skills/grasshopper2/SKILL.md` keeps `design` and `plan` workflows strictly read-only and never auto-writes to `gh2_record_learning` after routine execution.

:::tip[Try it — paste to your agent]
```text
Search gh2_knowledge_query for datatree modifiers and slider domain pitfalls before editing any .ghz definition, then admit live component io_ids with gh2_library.
```
:::

**Previous:** [Unit 7 — Baking, Provenance & GraphRoots](/rook-release/modules/grasshopper2/unit-07-baking-provenance-graphroots/) | **Overview:** [Grasshopper 2 Module](/rook-release/modules/grasshopper2/).
