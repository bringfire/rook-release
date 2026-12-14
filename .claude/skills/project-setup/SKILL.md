---
name: project-setup
description: |
  Bootstrap a user's project directory for Rook by creating or merging Rook
  agent instructions into the client's workspace instruction file (CLAUDE.md
  for Claude Code, AGENTS.md or GEMINI.md for Antigravity and Codex). Use when
  user mentions: "project setup", "setup project", "init project", "bootstrap
  project", "add Rook to my project", "setup CLAUDE.md", "setup AGENTS.md",
  "configure project for Rook", or when working in a directory that has no
  Rook context in its workspace instructions.
---

# Project Setup

Bootstrap the current project directory so your coding client has Rook context
when working here.

- **Claude Code / Claude Desktop:** creates or merges `./CLAUDE.md` from `%LOCALAPPDATA%\Rook\CLAUDE.md` (and reminds Claude Code users to run `/init` if `.claude/` is missing).
- **Antigravity / Codex:** creates or merges `./AGENTS.md` (or updates `./GEMINI.md` if you already use one in Antigravity) from `%LOCALAPPDATA%\Rook\AGENTS.md`.

## Prerequisites

- Rook must be installed (Claude Code in `~/.claude.json`, Claude Desktop in `%APPDATA%\Claude\claude_desktop_config.json`, Codex in `~/.codex/config.toml`, or Antigravity plugin in `~\.gemini\config\plugins\rook\`)
- The current working directory should be the user's project folder,
  NOT the Rook install directory (`%LOCALAPPDATA%\Rook`)

## Workflow

### Step 0: Detect State

Check the current directory and target instruction file:

1. What is the current working directory? If it's the Rook install root
   (`%LOCALAPPDATA%\Rook` or the Rook source repo), warn the user:
   "You're already in the Rook directory — this skill is for setting up
   your own project folders. cd to your project first."

2. Choose the workspace instruction file based on client context (ask briefly
   if ambiguous):
   - **Claude Code / Claude Desktop:** `./CLAUDE.md` using `%LOCALAPPDATA%\Rook\CLAUDE.md` (fallback in Rook repo: `installer/CLAUDE.md`)
   - **Codex:** `./AGENTS.md` using `%LOCALAPPDATA%\Rook\AGENTS.md` (fallback in Rook repo: `installer/AGENTS.md`)
   - **Antigravity:** `./GEMINI.md` if `./GEMINI.md` already exists, otherwise `./AGENTS.md`, using `%LOCALAPPDATA%\Rook\AGENTS.md` (fallback in Rook repo: `installer/AGENTS.md`)

3. Does the target instruction file exist?
   - **No** → Step 1A (create from template)
   - **Yes** → check if it already contains Rook instructions (search
     for the marker `<!-- rook-begin -->`)
     - **Marker found** → tell user "Rook instructions already present
       in {filename}" and update between markers if upgrading, or skip to Step 2
     - **No marker** → Step 1B (merge into existing)

### Step 1A: Create Instruction File (no existing file)

Read the canonical template for the target client (`%LOCALAPPDATA%\Rook\CLAUDE.md` for Claude Code / Claude Desktop, or `%LOCALAPPDATA%\Rook\AGENTS.md` for Antigravity / Codex; fallback to `installer/CLAUDE.md` or `installer/AGENTS.md` inside the Rook repo).

Write the new file (`./CLAUDE.md` or `./AGENTS.md`) with this structure:

```markdown
<!-- rook-begin -->
{contents of the Rook instruction template}
<!-- rook-end -->
```

Tell the user: "Created {filename} with Rook agent instructions. You can
add your own project-specific notes above or below the Rook section."

### Step 1B: Merge into Existing Instruction File

The user already has a `{filename}` with their own content. Append the Rook
section at the end:

```markdown

{existing file content unchanged}

<!-- rook-begin -->
{contents of the Rook instruction template}
<!-- rook-end -->
```

**Rules:**
- NEVER modify the user's existing content
- Always append at the end, never prepend
- Use the `<!-- rook-begin -->` / `<!-- rook-end -->` markers so future
  updates can find and replace just the Rook section

Tell the user: "Appended Rook agent instructions to your existing
{filename}. Your project-specific content is untouched."

### Step 2: Client-Specific Project Config

- **If Claude Code:** check if `.claude/` directory exists in the project.
  - **If `.claude/` does not exist:** Tell the user to run `/init` in
    Claude Code to create the project configuration (`.claude/` with settings
    and allowed tools).
  - **If `.claude/` already exists:** Skip this step — project config
    is already initialized.
- **If Claude Desktop, Antigravity, or Codex:** No `/init` step is needed — project instructions are picked up from `./CLAUDE.md` (Claude Desktop) or `./AGENTS.md` / `./GEMINI.md` (Antigravity / Codex).

### Step 3: Confirm

Print a summary:

```
Project setup complete for {directory name}:
  [OK] {filename} — Rook agent instructions {created / merged / updated}
  [OK] {Client config status}

Next steps:
  1. Open a Rhino file from this project
  2. Ask your assistant to run rhino_ping (and rhino_sessions if multiple Rhinos are open)
  3. You're connected — Rook knows your project context
```

## Updating Rook Instructions

If the user runs `project-setup` again in a directory that already has
the Rook markers, replace the content between `<!-- rook-begin -->` and
`<!-- rook-end -->` with the latest template. This lets users update
their Rook instructions after a Rook upgrade without losing their own
project notes.

## Key Principles

- **Never clobber user content.** The markers isolate the Rook section.
  Everything outside the markers belongs to the user.
- **Idempotent.** Running the skill twice should produce the same result
  as running it once (update in place via markers).
- **No Rhino dependency.** This skill runs without Rhino — it's pure
  file operations. Don't call `rhino_ping` or any MCP tools.
