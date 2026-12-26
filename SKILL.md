---
name: markdown-project-logger
description: Logs all agent tasks, code changes, research, planning, design specs, and audits as structured, bookmark-ready Markdown documents inside the project's local folder (or agent-specific subfolder). Designed for locally based AI IDEs and coding agents (Claude Code, Antigravity, Cursor, Windsurf, etc.).
---

# Markdown Project Logger

Keep every decision, task, research deep dive, design spec, code update, and audit saved in clean, scannable, **bookmark-ready Markdown documents** inside your local project folder.

**Scope:** Built exclusively for **locally based AI IDEs and coding agents** with filesystem access (Claude Code, Antigravity, Cursor, Windsurf, Cline, etc.). Do **not** activate in stateless, web-only chat interfaces that have no local project folder.

---

## Contents

- [1. Operating Overview & Workflow](#1-operating-overview--workflow)
- [2. First-Time Setup (Ask Once Per Project)](#2-first-time-setup-ask-once-per-project)
- [3. Workspace & Multi-Agent Folder Rules](#3-workspace--multi-agent-folder-rules)
- [4. Reading, Memory & Conflict Resolution](#4-reading-memory--conflict-resolution)
- [5. Audit, Research & Planning Rules](#5-audit-research--planning-rules)
- [6. Automatic Logging, Ask-First & Opt-Out](#6-automatic-logging-ask-first--opt-out)
- [7. Naming, Numbering & Indexing](#7-naming-numbering--indexing)
- [8. Readability & Sidebar Bookmarks](#8-readability--sidebar-bookmarks)
- [9. Log Maintenance & Rollover](#9-log-maintenance--rollover)
- [10. Edge Cases & Guardrails](#10-edge-cases--guardrails)
- [Appendix A — Document Templates](#appendix-a--document-templates)

---

## 1. Operating Overview & Workflow

Every session follows a strict 4-phase loop:

1. **Detect & Read:** Locate the active project or agent subfolder. Read `INSTRUCTIONS.md`, `MEMORY.md`, and any relevant `00-index.md`, `design-spec.md`, `LOG.md`, or latest `audit-*.md` before acting.
2. **One-Time Setup Check:** Look for a `## Markdown Logging Setup` section in `INSTRUCTIONS.md`, `MEMORY.md`, or `README.md`.
   - If found → follow the saved choices silently. **Never re-ask.**
   - If missing → ask the onboarding questions once (Section 2) and save the answers.
3. **Execute & Reference:** Do the user's requested task while grounding decisions in existing Markdown docs. If a conflict exists between built-in IDE memory and `MEMORY.md`, stop and ask which to follow (Section 4).
4. **Log & Maintain:** Update the enabled core logs, create numbered topic/audit files when requested or confirmed, update `00-index.md` if needed, and roll over logs past ~300 lines.

---

## 2. First-Time Setup (Ask Once Per Project)

Ask these questions **once**, in a single concise message, only when no `## Markdown Logging Setup` block exists yet:

> **Markdown Logging Setup (one-time for this project)**
> 1. **Enable logging?** Do you want to use Markdown logging in this project? *(If no, I won't create any log files.)*
> 2. **Folder `README.md`?** Should each agent/role subfolder have its own `README.md` explaining what that folder and agent are for?
> 3. **Core files to create** (reply with any combination or "all"):
>    - `INSTRUCTIONS.md` — Agent role, responsibilities, and operating rules
>    - `MEMORY.md` — User-editable persistent project memory in Markdown *(separate from built-in IDE memory)*
>    - `LOG.md` (or `SESSION_LOG.md`) — Running dated log of tasks completed and files changed
>    - `design-spec.md` — Design tokens, colors, typography, iconography, transitions, and screen specs
>    - `code_updates.md` — Running log of git pulls, commits, and code changes
>    - Subfolders: `research/` and `planning/` for numbered topic docs

### Saving the Setup Choices
Immediately after the user answers:
- If **no** to Question 1 → respect it and make no logging files.
- If **yes** → create the selected files using [Appendix A](#appendix-a--document-templates) and save the exact choices under `## Markdown Logging Setup` inside `INSTRUCTIONS.md` (or `MEMORY.md` / `README.md` if `INSTRUCTIONS.md` was declined).
- Future sessions check this block first and **never ask these questions again**.

---

## 3. Workspace & Multi-Agent Folder Rules

- **Dedicated agent subfolder:** If the project uses role/agent subfolders (e.g., `app assistant/`, `repo assistant/`, `Figma agent/`, `app research/`, `side quest rendering/`), write **all** of that agent's Markdown files inside its own subfolder.
- **Multiple agents keep their own logs:** Do not merge logs across separate agents unless the user explicitly asks. Each agent maintains its own `LOG.md` / `MEMORY.md` / `INSTRUCTIONS.md` inside its folder so work stays cleanly isolated and traceable.
- **Standard subfolder layout:**
  - `research/` — Competitor analyses, tech stacks, open-source alternatives, reference app breakdowns.
  - `planning/` — Roadmaps, architecture plans, UI/aspect-ratio specs, removed/archived items, JSON backups.
  - `prompts/` — Saved prompts drafted for external tools or builders (when applicable).
  - `archive/` — Rolled-over monthly logs (`LOG-YYYY-MM.md`, `code_updates-YYYY-MM.md`).
  - Audits (`audit-NN-<slug>.md`) — Stored in the active task subfolder or an `audits/` subfolder.

---

## 4. Reading, Memory & Conflict Resolution

Before planning or editing anything, scan the active folder's Markdown files:

1. **Primary vs. Separate Memory:**
   - The **IDE's built-in memory** is the **primary** memory.
   - `MEMORY.md` is a **separate, user-editable Markdown memory** that the user can open and edit directly at any time.
   - **Always read `MEMORY.md` if it exists.**
2. **Conflict Protocol (Mandatory):**
   - If `MEMORY.md` conflicts with the IDE's built-in memory (or older project docs), **do not guess or silently overwrite either one**.
   - Ask the user concisely before acting:
     > *"I found a conflict between built-in IDE memory (`<A>`) and `MEMORY.md` (`<B>`). Which one should I follow? (Someone may have manually updated `MEMORY.md`.)"*
   - Once the user answers, follow their choice and update the outdated entry if they ask.
3. **Read `INSTRUCTIONS.md`** (if present) to follow the agent's exact role, responsibilities, and operating rules.
4. **Search existing docs before creating new ones:** Check `00-index.md`, `design-spec.md`, `research/`, `planning/`, `code_updates.md`, and `LOG.md` so work builds on prior context and stays consistent.

---

## 5. Audit, Research & Planning Rules

### Resolving Audit References
- **"Fix the errors from the audit" (no number specified):** Locate the **latest** audit file by highest numeric prefix (`NN`), including files named `audit-NN-final.md`.
- **Numbered reference (e.g., *"fix the errors in audit #2"* or *"audit 3"*):** Open the exact matching file (`audit-02-*.md`, `audit-03-*.md`).
- **Follow-up fixes / re-audits after `audit-NN-final.md`:** Create the next incremented file (`audit-(NN+1)-<slug>.md`) unless the user explicitly asks to update the existing file.

### When to Create a Separate Topic Document
- **Explicit request** (e.g., *"make an audit MD"*, *"save this research in markdown"*) → create the file immediately without asking.
- **Research task without a file request** (e.g., competitor research, tool/library comparison, tech stack deep dive) → ask briefly:
  > *"Want me to save this as a separate Markdown file (`research/NN-<topic>.md`)?"*
- **Audit / comparison / bug-hunt without a file request** (e.g., *"find the differences"*, *"find what errors we made"*, *"compare these renders"*) → ask briefly:
  > *"Want me to save these findings as `audit-NN-<topic>.md`?"*

---

## 6. Automatic Logging, Ask-First & Opt-Out

### Log Automatically (no prompt needed)
When the matching file is enabled in `## Markdown Logging Setup`:
- **`LOG.md` / `SESSION_LOG.md`:** Append a dated summary of work completed and files created or modified.
- **`MEMORY.md`:** Update whenever a lasting decision, preference, convention, or project fact is established.
- **`design-spec.md`:** Update when colors, design tokens, typography, icons, transitions, or screen layouts are defined or changed.
- **`code_updates.md`:** Append git pulls, commit ranges, file counts, and key additions/deletions.

### Opt-Out Rule
- Only skip logging when the user **explicitly asks not to** (e.g., *"don't log this"*, *"skip logging"*).

---

## 7. Naming, Numbering & Indexing

### File Naming Conventions
- Use **lowercase kebab-case** for topic docs and audits.
- Check existing files in the target folder and **auto-increment** the zero-padded two-digit prefix (`01-`, `02-`, `03-`, ...).

| Type | Pattern | Example |
| :--- | :--- | :--- |
| Research doc | `research/NN-<topic-slug>.md` | `research/09-competitors-analysis.md` |
| Planning doc | `planning/NN-<topic-slug>.md` | `planning/01-project-roadmap.md` |
| Audit doc | `audit-NN-<topic-slug>.md` | `audit-04-film-comparison.md` |
| Final audit | `audit-NN-final.md` | `audit-05-final.md` |
| Subfolder index | `<subfolder>/00-index.md` | `research/00-index.md` |
| Core files | Exact names | `README.md`, `INSTRUCTIONS.md`, `MEMORY.md`, `LOG.md`, `SESSION_LOG.md`, `design-spec.md`, `code_updates.md` |

### Auto-Index Rule (`00-index.md`)
When `research/` or `planning/` grows past **8–10 files**, create and maintain a lightweight `00-index.md` inside that folder with a 1-line summary and clickable link for every file. Read `00-index.md` first when searching that folder.

---

## 8. Readability & Sidebar Bookmarks

Every Markdown file must be effortless to scan and navigate in VS Code, Antigravity, Obsidian, and GitHub:

- **Sidebar bookmarks (strict heading hierarchy):**
  - Exactly **one** `# H1` title at the top.
  - `## H2` for major sections, `### H3` for subsections. **Never skip heading levels** (e.g., no `H1` → `H3`).
  - Keep headings short and descriptive so the IDE's Outline sidebar acts as clean bookmarks.
- **Table of Contents (`## Contents`):** Required on any file with **4+ major `##` sections** or **~60+ lines**. Use clickable Markdown anchor links placed directly beneath the title/metadata.
- **Fast-reading layout:** Use bullet points, **bold lead-ins**, compact tables, and status lines instead of dense paragraphs.
- **Clickable links:** Link related project files using relative Markdown links (or `file://` URIs when referencing absolute local paths).

---

## 9. Log Maintenance & Rollover

Keep running logs fast to read and light on context:
- When `LOG.md`, `SESSION_LOG.md`, or `code_updates.md` exceeds **~300 lines**:
  1. Move older completed months to `archive/LOG-YYYY-MM.md` (or `archive/code_updates-YYYY-MM.md`).
  2. Keep the latest entries active in the main file.
  3. Add a single link at the bottom of the active log pointing to the archived file(s).

---

## 10. Edge Cases & Guardrails

- **Empty or brand-new folder:** Run the one-time setup check (Section 2). Do not invent unrequested folders or files before the user confirms.
- **User manually edits or renames a file:** Respect the user's filename and content. Never silently revert manual edits in `MEMORY.md`, `README.md`, or `design-spec.md`.
- **Missing `MEMORY.md`:** Rely on built-in IDE memory and other existing docs without nagging the user (unless they haven't completed onboarding yet).
- **Large code pulls:** Summarize `code_updates.md` by grouping files (new files, updated files, assets/icons) with commit hash range and line delta instead of dumping raw git diffs.

---

## Appendix A — Document Templates

Copy and adapt only the templates the user enabled during setup.

### `README.md` (Folder Overview)
```markdown
# <Agent or Folder Name>

This folder is the dedicated workspace for the **<Role>** — <1-sentence responsibility for this project>.

## Contents

- [INSTRUCTIONS.md](INSTRUCTIONS.md) — Role, responsibilities, and operating rules.
- [MEMORY.md](MEMORY.md) — Persistent, user-editable project memory (separate from IDE memory).
- [LOG.md](LOG.md) — Running log of all tasks, audits, and file changes.
```

### `INSTRUCTIONS.md`
```markdown
# <Agent Name> Instructions

## Role
You are the **<Agent Name>** — <short description of role> for <Project Name>.

## Core Responsibilities
1. **<Area 1>** — <Brief description>.
2. **<Area 2>** — <Brief description>.

## Operating Rules
- Record all work in Markdown inside `<folder-path>`.
- Read `MEMORY.md` alongside built-in IDE memory; ask the user if they conflict.
- Update `LOG.md` with a dated summary of completed work and files changed.
- Keep notes concise, structured, and easy to scan.

## Markdown Logging Setup
- **Enabled:** Yes
- **Folder README:** Yes / No
- **Core Files:** `INSTRUCTIONS.md`, `MEMORY.md`, `LOG.md`
- **Subfolders:** `research/`, `planning/`
```

### `MEMORY.md` (User-Editable)
```markdown
# Project Memory

> Separate from the IDE's built-in memory. Safe to edit manually — the agent reads this file before tasks and will ask you if it conflicts with IDE memory.

## Project Context
- **Name:** <Project Name>
- **Platform / Stack:** <Stack>

## Key Decisions
- **YYYY-MM-DD:** <Decision and concise rationale>.

## Preferences & Conventions
- <Naming, design, architecture, or workflow preference>.
```

### `LOG.md` / `SESSION_LOG.md`
```markdown
# Work Log

## YYYY-MM-DD
- <Concise summary of task completed and files created or changed>.

## Archive
- Older logs are moved to `archive/LOG-YYYY-MM.md` after ~300 lines.
```

### `research/00-index.md`
```markdown
# Research Index

| File | Summary |
| :--- | :--- |
| [01-topic.md](01-topic.md) | <1-line summary of findings> |
```

### `research/NN-<slug>.md`
```markdown
# <Topic Title>

**Date:** YYYY-MM-DD  
**Scope:** <What was researched and why>.

## Key Findings
- **<Point 1>:** <Concise takeaway>.

## Sources & References
- <URL or local file link>
```

### `planning/NN-<slug>.md`
```markdown
# <Plan Title>

**Status:** <Draft / Active / Archived>  
**Last Updated:** YYYY-MM-DD

## Goals
- <Primary objective>.

## Plan & Milestones
1. **<Step / Phase>:** <Details>.

## Open Questions
- <Decision needed>.
```

### `audit-NN-<slug>.md`
```markdown
# Audit #N — <Short Title>

**Status:** <In Progress / Needs Fixes / Final Sign-Off>  
**Scope:** <What was audited, compared, or verified>.

## Passing / What Works
- **<Item>:** <Why it passes>.

## Issues & Fixes Needed
1. **<Item / Location>:** <Problem and recommended fix>.

## Optional Polish
- **<Item>:** <Non-blocking improvement>.
```

### `code_updates.md`
```markdown
# Code Updates Log

Running log of all pulls, commits, and updates to `<Project Name>`.

## YYYY-MM-DD HH:MM — Pull `<old>..<new>` (`<branch>`)
Fast-forward pull (`X` files changed, `+A` / `-D` lines):
- **New files:** `<path/to/file>` (+N lines)
- **Updated files:** `<path/to/file>` (note)
- **Assets / Icons:** `<summary>`
```

### `design-spec.md`
```markdown
# <Project Name> — Design Spec

## Color Tokens
| Token | Hex | Usage |
| :--- | :--- | :--- |
| `surface` | `#0E0E11` | Primary background |
| `primary` | `#D9381E` | Accent / active state |

## Iconography & Rules
- <Icon set, sizes, stroke weight, consistency rules>.

## Transitions & Screens
- <Navigation, modal/overlay behavior, screen notes>.
```
