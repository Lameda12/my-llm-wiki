# WikiClaude — LLM-Maintained Personal Knowledge Base

A persistent, compounding wiki maintained entirely by Claude. You source. Claude synthesizes, cross-references, and keeps everything current.

Inspired by [Andrej Karpathy's LLM Wiki idea](https://gist.github.com/karpathy/TODO).

---

## Why this is different from RAG

Most LLM + document setups are **retrieval systems**: the LLM searches raw files and answers from scratch every time. Nothing accumulates.

WikiClaude is a **compilation system**: when you add a source, Claude reads it, extracts the knowledge, and integrates it into a persistent wiki — updating entity pages, revising concept summaries, flagging contradictions. The synthesis already exists the next time you ask a question. Knowledge compounds.

> Obsidian is the IDE. Claude is the programmer. The wiki is the codebase.

---

## How to use WikiClaude

### `INGEST: <source>`
Drop a source (article text, PDF content, notes) and Claude will:
- Write a source summary page
- Create/update entity and concept pages
- Update the overview
- Append to the log
- Give you the `git commit` commands

### `QUERY: <question>`
Ask anything. Claude searches the wiki, synthesizes an answer with citations, and offers to file it back as a new page.

### `LINT`
Run a health check: contradictions, orphan pages, stale claims, missing links, data gaps. All fixed in-place.

---

## Folder structure

```
WikiClaude/
├── CLAUDE.md              ← LLM schema (conventions, workflows, git rules)
├── README.md              ← this file
├── Raw/                   ← your source documents (immutable)
└── Wiki/
    ├── index.md           ← content catalog (updated every ingest)
    ├── log.md             ← append-only operation history
    ├── overview.md        ← high-level synthesis
    ├── _sources/          ← one summary page per source
    ├── _entities/         ← people, orgs, products, places
    └── _concepts/         ← ideas, frameworks, theories
```

---

## Setup

### 1. Clone this repo

```bash
git clone https://github.com/Lameda12/my-llm-wiki.git
cd my-llm-wiki
```

### 2. Open in Obsidian

- Open Obsidian → **Open folder as vault** → select the `WikiClaude/` folder
- Recommended settings:
  - **Files & Links → Default location for new notes:** `Wiki/`
  - **Files & Links → Automatically update internal links:** ON
  - **Editor → Strict line breaks:** OFF

### 3. Recommended Obsidian plugins

| Plugin | Purpose |
|--------|---------|
| **Graph view** (core) | Visualize page connections |
| **Backlinks** (core) | See what links to each page |
| **Dataview** | Query wiki pages as a database |
| **Obsidian Web Clipper** | Convert web articles to markdown for `Raw/` |
| **Templater** | Auto-fill page templates |
| **Calendar** | Navigate log entries by date |

### 4. Add sources

Put source files (`.md`, `.txt`, `.pdf` text) in `Raw/`, then tell Claude:
```
INGEST: <paste article text or say "Raw/filename.md">
```

---

## GitHub sync workflow

WikiClaude outputs exact git commands after every operation. The standard pattern:

```bash
git add -A
git commit -m "INGEST: Article Title"
git push
```

Commit prefix conventions:
- `SETUP:` — initial scaffold
- `INGEST:` — source processed
- `QUERY:` — filed query answer
- `LINT:` — health check pass
- `SCHEMA:` — CLAUDE.md updated

---

## Quick-start examples

```
INGEST: [paste a Wikipedia article about your topic]

QUERY: What are the three most important claims across all sources?

LINT

QUERY: Compare [concept A] and [concept B] — file the answer back
```

---

## The schema

The file `CLAUDE.md` is the brain of the system. It tells Claude:
- How to structure every type of page
- What to do on INGEST, QUERY, and LINT
- Naming conventions and wiki link rules
- Git commit conventions

You and Claude co-evolve `CLAUDE.md` over time. Edit it when you want to change behavior.

---

*WikiClaude — built on the [LLM Wiki pattern](https://gist.github.com/karpathy/TODO) by Andrej Karpathy.*
