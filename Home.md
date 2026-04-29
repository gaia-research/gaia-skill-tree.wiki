# Gaia — AI Agent Skill Registry

> The open, evidence-backed skill graph for AI agents — collect, evolve, and fuse capabilities into something legendary.

Gaia is a community-maintained map of every capability an AI agent can demonstrate. Skills start as atomic primitives, combine into composites, and fuse into legendary emergent abilities. Everything is tracked in a single versioned JSON graph, with evidence requirements and contributor attribution at every step.

---

## Quick Navigation

| Topic | Description |
|---|---|
| [[Getting Started]] | Install the CLI, run your first scan, submit your first batch |
| [[Skill Types]] | Atomic, Composite, and Legendary — what they mean and when to use them |
| [[Rank System]] | How skills level up from Awakened (I) to Transcendent ★ (VI) |
| [[Skill Catalogue]] | All 78 skills in the canonical graph with IDs, types, and prerequisites |
| [[Named Skills]] | Real contributor implementations — install, publish, and sync them |
| [[Skill Lifecycle]] | How a skill travels from `gaia push` to the canonical graph |
| [[CLI Reference]] | Every `gaia` command with arguments and examples |
| [[Semantic Search]] | `gaia embed` + `gaia search` — find skills by meaning |
| [[Contributing]] | How to add skills, name implementations, and pass review |
| [[Schema Reference]] | JSON schema for `gaia.json`, named skills, batches, and config |
| [[MCP Server]] | Connect Gaia directly to Claude Code, Cursor, or any MCP-compatible agent |
| [[FAQ]] | Common questions and gotchas |

---

## The Graph at a Glance

```
GAIA SKILL TREE  v1.0.0
═══════════════════════════════════════════════════════════════════

◆ Wisdom King: Autonomous Research Agent  [Transcendent ★]
  ├─ ◇ Research  ← Web Search · Summarize · Cite Sources
  │  └─ ○ (3 atomic prerequisites)
  ├─ ◇ Knowledge Harvest  ← Web Scrape · Extract Entities · Embed Text
  │  └─ ◇ Web Scrape  ← Web Search · Parse HTML · Extract Entities
  └─ ◇ Ghostwrite  ← Research · Write Report · Audience Model

◆ True Sage: Recursive Self-Improvement  [Transcendent ★]
  ├─ ◇ Autonomous Debug  ← Code Generation · Execute Bash · Error Interpretation
  ├─ ○ Evaluate Output
  └─ ◇ Plan and Execute  ← Route Intent · Plan Decompose · Tool Select

→ 49 atomic · 22 composite · 7 legendary · 78 total
```

---

## Repository Layout

```
gaia-skill-tree/
├── graph/gaia.json          ← CANONICAL source — the only file humans edit
├── graph/named/             ← Named skill implementations (contributor/skill.md)
├── graph/named/index.json   ← GENERATED bucket index
├── graph/embeddings.json    ← GENERATED semantic vectors
├── intake/                  ← Skill proposals submitted by gaia push
├── skills/                  ← GENERATED skill pages
├── users/                   ← Personal skill trees by GitHub username
├── src/gaia_cli/            ← Python package source for the gaia CLI (pip-installable)
├── pyproject.toml           ← Package metadata and optional dependencies ([embeddings])
├── scripts/                 ← Validation and projection scripts
├── plugin/                  ← TypeScript wrapper + GitHub Action
├── mcp-server/              ← TypeScript MCP server
├── schema/                  ← JSON Schema definitions
├── docs/                    ← Design docs + tutorial page
└── .github/                 ← CI workflows and PR templates
```

---

*Graph is canonical. Everything else is a shadow.*
