# Markdown Project Logger

> Log every AI agent task, research deep dive, design spec, code update, and audit as clean, **bookmark-ready Markdown documents** inside your local project folder — built for **Claude Code**, **Antigravity**, **Cursor**, **Windsurf**, and any locally based AI IDE.

<p align="center">
  <a href="SKILL.md">
    <img src="https://img.shields.io/badge/Download-SKILL.md-FF5722?style=for-the-badge&logo=markdown&logoColor=white" alt="Download SKILL.md" />
  </a>
  <br />
  <sub>Opens <code>SKILL.md</code> directly so you can download just the single skill file (no need to download <code>Marketing/</code>) · Click <strong>Download raw file</strong> on GitHub to save</sub>
</p>

<p align="center">
  <a href="Marketing/markdown-logging-promo-16x9.mp4">
    <img src="Marketing/

https://github.com/user-attachments/assets/5073ad66-5af8-49f6-9e88-dab5ea4252be

" alt="Markdown Logging Skill — Promo Video" width="800" />
  </a>
  <br />
  <sub><a href="Marketing/markdown-logging-promo-16x9.mp4">Watch the full 1080p 60fps promo video with sound</a></sub>
</p>

`markdown-project-logger` is a **single-file AI agent skill** ([`SKILL.md`](SKILL.md)) with zero runtime dependencies. Drop it into your local AI IDE once, answer a quick one-time project setup checklist, and every agent keeps its own structured, searchable Markdown trail inside its dedicated project subfolder.

---

## Why Markdown Project Logger?

- **4-Phase Session Loop** — Every session follows *Detect & Read → One-Time Setup Check → Execute & Reference → Log & Maintain*, so nothing gets lost or overwritten.
- **One-Time Project Onboarding** — Asks once at the start of a project whether to enable logging, whether each agent subfolder gets a `README.md`, and which core files you want. Saves your choices under `## Markdown Logging Setup` so it never re-asks.
- **Dedicated Multi-Agent Subfolders** — Each agent keeps its own workspace folder (e.g., `app assistant/`, `repo assistant/`, `Figma agent/`, `app research/`, `side quest rendering/`) with its own independent logs, instructions, and notes.
- **Primary IDE Memory + Separate `MEMORY.md`** — Treats the IDE's built-in memory as **primary** while also reading a user-editable `MEMORY.md`. If they ever conflict, the agent stops and asks you which one to follow before acting.
- **Smart Audit & Research Handling** — Automatically logs updates to enabled core files, asks briefly before creating a separate `research/NN-<topic>.md` or `audit-NN-<topic>.md` when not explicitly requested, and resolves *"fix the errors from the audit"* to the latest numbered audit (including `audit-NN-final.md`) or the exact number you name.
- **Built for Sidebar Bookmarks & Fast Reading** — Enforces a single `# H1` and strict `##` / `###` hierarchy, adds a `## Contents` TOC with anchor links on longer docs, auto-indexes `research/` and `planning/` via `00-index.md` past 8–10 files, and rolls over logs past ~300 lines into `archive/`.
- **Explicit Opt-Out Only** — Stays active by default and only skips logging when you explicitly ask (e.g., *"don't log this"*).

---

## Visual Showcase

All previews below are rendered from a hypothetical demo project (**TrailNote**, a fictional offline-first hiking journal app) so you can see how the Markdown docs, logs, audits, and design specs look in practice.

### 1. Project Folder Structure & Session Log

| Structured Agent Subfolders | Session & Research Log with Sidebar Bookmarks |
| :---: | :---: |
| ![Structured Agent Subfolders](Marketing/folder-structure-preview.png) | ![Session and Research Log Preview](Marketing/session-log-preview.png) |
| *Dedicated subfolders per agent with `README.md`, `INSTRUCTIONS.md`, `MEMORY.md`, `LOG.md`, `research/`, `planning/`, and audits.* | *Sample `TrailNote/app-research/SESSION_LOG.md` showing clean IDE Outline bookmarks on the left.* |

### 2. Numbered Audits & Design Spec

| Numbered Audit Report (`audit-03-final.md`) | Design Tokens & Spec (`design-spec.md`) |
| :---: | :---: |
| ![Audit Report Preview](Marketing/audit-report-preview.png) | ![Design Spec Preview](Marketing/design-spec-preview.png) |
| *Numbered verification logs (`audit-02`, `audit-03-final`) with status, passing checks, and follow-up polish items.* | *Sample `TrailNote/ui-designer/design-spec.md` tracking color tokens, icons, and transitions.* |

---

## How It Works

### 1. One-Time Onboarding (Never Re-Asked)

At the start of a project, the skill checks whether a `## Markdown Logging Setup` block already exists in `INSTRUCTIONS.md`, `MEMORY.md`, or `README.md`. If not, it asks once:

1. **Enable logging?** Do you want to use Markdown logging in this project? *(If no, no log files are created.)*
2. **Folder `README.md`?** Should each agent/role subfolder have its own `README.md` explaining what that folder and agent are for?
3. **Core files to create** (pick any or `"all"`): `INSTRUCTIONS.md`, `MEMORY.md`, `LOG.md` / `SESSION_LOG.md`, `design-spec.md`, `code_updates.md`, plus `research/` and `planning/` subfolders.

### 2. Memory & Conflict Protocol

| Memory Layer | Role | When It Conflicts |
| :--- | :--- | :--- |
| **IDE Built-in Memory** | **Primary** memory | Agent pauses and asks you which one to follow before acting, since someone may have manually edited `MEMORY.md`. |
| **`MEMORY.md`** | Separate, user-editable Markdown memory | Always read before tasks; never silently overwritten. |

### 3. Smart Audit & Research Triggers

| User Request | Agent Behavior |
| :--- | :--- |
| *"Make an audit MD of these differences"* | Creates `audit-NN-<slug>.md` immediately without asking. |
| *"Find the differences / errors"* (no file requested) | Asks briefly: *"Want me to save these findings as `audit-NN-<topic>.md`?"* |
| *"Research competitor X"* (no file requested) | Asks briefly: *"Want me to save this as `research/NN-<topic>.md`?"* |
| *"Fix the errors from the audit"* | Finds the latest audit by highest number `NN` (including `audit-NN-final.md`). |
| *"Fix the errors in audit #2"* | Opens the exact matching `audit-02-*.md` file. |
| Follow-up re-audit after `audit-05-final.md` | Creates `audit-06-<slug>.md` unless you ask to update the existing file. |

---

## Complete File & Naming Reference

| File / Pattern | Purpose | Auto-Maintenance |
| :--- | :--- | :--- |
| `README.md` | Explains what the agent/folder is for and links to its core docs. | Updated when major docs are added. |
| `INSTRUCTIONS.md` | Agent role, responsibilities, operating rules, and `## Markdown Logging Setup`. | Checked every session; never re-asks setup. |
| `MEMORY.md` | User-editable persistent Markdown memory (separate from IDE memory). | Updated when lasting decisions/facts are made. |
| `LOG.md` / `SESSION_LOG.md` | Running dated log of tasks completed and files changed. | Rolls over older months to `archive/LOG-YYYY-MM.md` after ~300 lines. |
| `design-spec.md` | Color tokens, typography, iconography, transitions, and screen specs. | Updated when design tokens or layouts change. |
| `code_updates.md` | Running log of git pulls, commit ranges, file counts, and changes. | Rolls over older months to `archive/code_updates-YYYY-MM.md` after ~300 lines. |
| `research/NN-<topic>.md` | Numbered deep dives (competitors, tech stacks, references). | Auto-increments `01-`, `02-`, `03-`, … |
| `planning/NN-<topic>.md` | Numbered roadmaps, architecture specs, and archived items. | Auto-increments `01-`, `02-`, `03-`, … |
| `audit-NN-<topic>.md` | Numbered comparisons, bug hunts, and final sign-offs (`audit-NN-final.md`). | Auto-increments `01-`, `02-`, `03-`, … |
| `<subfolder>/00-index.md` | Lightweight 1-line-per-file index for faster lookup. | Created and maintained once a folder exceeds 8–10 files. |

---

## Sidebar Bookmarks & Readability Rules

Every Markdown document generated by this skill follows strict formatting rules so IDEs (VS Code, Antigravity, Obsidian, GitHub) render clean outline bookmarks:

- **Single `# H1` title** at the top of every file.
- **Logical `## H2` → `### H3` hierarchy** (never skips heading levels).
- **`## Contents` Table of Contents** with clickable anchor links on any file with **4+ major sections** or **~60+ lines**.
- **Scannable structure** using bullet points, **bold lead-ins**, compact tables, and clickable links instead of walls of text.

---

## Installation & Usage

Because [`SKILL.md`](SKILL.md) is a self-contained single-file skill (full workflow + all 10 ready-to-use templates in **Appendix A**), installation takes one file copy.

### 1. Antigravity / Gemini
- **Project-local (Workspace):** `<your-project>/.agents/skills/markdown-project-logger/SKILL.md`
- **Global:** `~/.gemini/config/skills/markdown-project-logger/SKILL.md`

### 2. Claude Code
- **Project-local (Workspace):** `<your-project>/.claude/skills/markdown-project-logger/SKILL.md`
- **Global:** `~/.claude/skills/markdown-project-logger/SKILL.md`

### 3. Cursor, Windsurf & Other Local AI IDEs
Copy [`SKILL.md`](SKILL.md) into your IDE's rules or skills folder and reference it in your workspace instructions.

### 4. Example Prompts
- *"Set up Markdown logging for this project."*
- *"Research the top 3 competitors for this app."*
- *"Compare these outputs and find any differences."*
- *"Fix the errors you found in the latest audit."*
- *"Fix the errors in audit #2."*
- *"Don't log this one."*

---

## Repository Contents

```text
Logging skill/
├── README.md                              # Overview, visual showcase, reference tables, and setup guide
├── SKILL.md                               # Complete single-file skill (rules, workflow + Appendix A templates)
└── Marketing/                             # Preview screenshots & promo video (hypothetical TrailNote demo)
    ├── markdown-logging-promo-16x9.mp4    # Full 1080p 60fps promo video with sound
    ├── promo-poster.png                   # Promo video cover frame linked in README
    ├── folder-structure-preview.png       # Agent subfolder layout overview
    ├── session-log-preview.png            # Demo SESSION_LOG.md with outline bookmarks
    ├── audit-report-preview.png           # Demo audit-02 & audit-03-final verification view
    └── design-spec-preview.png            # Demo design-spec.md color tokens & rules
```
