# WikiClaude — LLM-Maintained Personal Knowledge Base

## Built from Karpathy's LLM Wiki idea

Andrej Karpathy dropped this as a pure "idea file" instead of code — because in the age of LLM agents, the idea is what matters.

I turned it into a ready-to-run WikiClaude setup:
- Paste once into Claude
- Get a persistent, auto-updating Obsidian wiki
- Full git + GitHub sync on every ingest

No hosted app. No subscription. You own everything.

→ [Karpathy's original post](https://x.com/karpathy/status/2040470801506541998)  
→ [His gist (the exact idea file)](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)

If you're a builder, researcher, or anyone who reads a lot and wants their knowledge to compound — this is for you.

---

A persistent, compounding wiki maintained entirely by Claude. You source. Claude synthesizes, cross-references, and keeps everything current.

> Obsidian is the IDE. Claude is the programmer. The wiki is the codebase.

---

## What's actually in this wiki right now

**Domain:** Canadian AI policy + Atlantic Canada economic development + AI startup ecosystem.

**2 sources ingested → 24 interlinked pages** across 4 folders in 2 sessions.

### The most interesting things WikiClaude found

**Volta is both the venue and a beneficiary.**
The federal government announced $8.5M in AI funding *at* Volta's Halifax office — and Volta itself received $557,000 of that money (non-repayable, RAII). The wiki flagged this as a potential conflict-of-interest worth watching: the same org that hosts startups is also being paid to support them.

**The ecosystem has a clear three-layer structure the press release never stated.**
WikiClaude synthesized this from the project list:
1. **Commercial startups** (repayable grants — growth capital): FLOQER, trophi.ai, CharliAI, Event Temple, AGADA, Kardio Diagnostix
2. **Ecosystem enablers** (non-repayable — mission-driven): Volta, Digital Nova Scotia, Dalhousie University
3. **Anchor institutions** (non-repayable, largest amounts): Université de Moncton ($1.82M)

**A healthtech AI cluster is quietly forming in Halifax.**
Two separate companies — AGADA Biosciences (AI lab services) and Kardio Diagnostix (cardiac AI, pursuing Health Canada/FDA approval) — both received REGI funding in the same round. Neither press release mentioned the other. The wiki connected them.

**Université de Moncton got the biggest single grant ($1.82M) and nobody led with that.**
The headline was "$8.5M for 40 projects" — but the single largest check went to a francophone university in New Brunswick, not to any Halifax startup. The average grant is ~$212K. The range is $124K to $1.82M — a 14x spread that the press release buried.

**PEI is completely absent.**
The Atlantic Canada Opportunities Agency covers 4 provinces. The 40-project list visible so far shows zero PEI organizations. The wiki flagged this as a genuine open question.

---

## Why this is different from RAG

Most LLM + document setups are **retrieval systems**: the LLM searches raw files and regenerates answers from scratch every time. Nothing accumulates.

WikiClaude is a **compilation system**: when you add a source, Claude reads it, extracts the knowledge, and integrates it into a persistent wiki — updating entity pages, noting contradictions, building the synthesis *once*. The next time you ask, the answer already exists.

| RAG | WikiClaude |
|-----|------------|
| Rediscovers knowledge every query | Builds knowledge once, queries instantly |
| Raw documents only | Structured, interlinked pages |
| No contradiction detection | Contradictions flagged on ingest |
| No accumulated synthesis | Overview compounds with every source |
| Scales poorly (more docs = slower) | Scales with index.md + search |

---

## How to use WikiClaude

### `INGEST: <source>`
Paste article text, a URL content, notes, or name a file in `Raw/`. Claude will:
- Write a source summary page in `Wiki/_sources/`
- Create or update entity pages (people, orgs, places)
- Create or update concept pages (ideas, frameworks, programs)
- Update `Wiki/overview.md` if the big picture shifts
- Append to `Wiki/log.md`
- Update `Wiki/index.md`
- Output the `git commit` command

A single source typically touches **8–15 pages**.

### `QUERY: <question>`
Ask anything. Claude reads the index, pulls relevant pages, synthesizes an answer with `[[wiki link]]` citations, and offers to file it back as a new page so the insight isn't lost to chat history.

### `LINT`
Health check the whole wiki. Claude looks for:
- Contradictions between pages
- Orphan pages (no inbound links)
- Concepts mentioned but missing their own page
- Broken `[[wiki links]]`
- Stale claims superseded by newer sources
- Gaps worth a web search

---

## Folder structure

```
WikiClaude/
├── CLAUDE.md              ← LLM schema: all conventions, workflows, templates
├── README.md              ← this file
├── Raw/                   ← drop source documents here (immutable)
└── Wiki/
    ├── index.md           ← full content catalog (LLM reads this first)
    ├── log.md             ← append-only operation history
    ├── overview.md        ← high-level synthesis (grows with every ingest)
    ├── _sources/          ← one summary page per ingested source
    ├── _entities/         ← people, orgs, companies, places
    └── _concepts/         ← ideas, frameworks, programs, theories
```

---

## Current wiki contents

### Sources (2)
- `2026-03-03-acoa-ai-85m-40-projects` — announcement-level: $8.5M, 40 projects, Atlantic Canada
- `2026-03-03-acoa-40-projects-full-list` — project-level: all 40 recipients with amounts

### Entities (16)
People: Evan Solomon, Sean Fraser, Shannon Miedema  
Gov/Ecosystem: ACOA, Volta, Digital Nova Scotia, Dalhousie University, Université de Moncton  
Startups: trophi.ai, AGADA Biosciences, CharliAI, Chick Pick, Event Temple, FLOQER Inc., LEXA Intelligence, Kardio Diagnostix

### Concepts (4)
Regional Artificial Intelligence Initiative · Regional Economic Growth through Innovation · AI Adoption for SMEs · Atlantic Canada AI Ecosystem

---

## Setup

### 1. Clone

```bash
git clone https://github.com/Lameda12/my-llm-wiki.git
cd my-llm-wiki
```

### 2. Open in Obsidian

Open Obsidian → **Open folder as vault** → select `WikiClaude/`

Recommended settings:
- Files & Links → Default location for new notes: `Wiki/`
- Files & Links → Automatically update internal links: **ON**
- Editor → Strict line breaks: **OFF**

### 3. Recommended plugins

| Plugin | Why |
|--------|-----|
| **Graph view** (core) | See the link network grow in real time |
| **Backlinks** (core) | See what connects to each page |
| **Dataview** | Query pages like a database (`TABLE`, `LIST`) |
| **Obsidian Web Clipper** | Clip articles directly to `Raw/` as markdown |
| **Templater** | Auto-apply page templates from CLAUDE.md |

### 4. Start ingesting

```
INGEST: [paste any article, press release, paper, or notes]
```

---

## Git sync workflow

WikiClaude outputs exact git commands after every operation:

```bash
git add -A
git commit -m "INGEST: Source Title — N pages"
git push
```

Commit prefix conventions:

| Prefix | Operation |
|--------|-----------|
| `SETUP:` | Initial scaffold |
| `INGEST:` | Source processed |
| `QUERY:` | Filed query answer |
| `LINT:` | Health check pass |
| `SCHEMA:` | CLAUDE.md updated |

---

## The schema file

`CLAUDE.md` is what makes this a disciplined wiki maintainer instead of a generic chatbot. It contains:
- Page templates for every type (source, entity, concept)
- Exact step-by-step workflows for INGEST, QUERY, LINT
- Naming conventions and wiki link rules
- Obsidian callout conventions (`[!warning] Contradiction`, `[!note] Updated`)
- Git commit rules

You and Claude co-evolve `CLAUDE.md` as you figure out what works for your domain.

---

*Built on the [LLM Wiki pattern](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) by Andrej Karpathy.*  
*Maintained by [WikiClaude](https://github.com/Lameda12/my-llm-wiki) — Claude as wiki programmer.*
