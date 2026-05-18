# Named Skills

Named skills are real contributor implementations of generic skills in the registry. They give identity to abstract capabilities: instead of a generic "web scrape" skill, you get `karpathy/autoresearch` — a specific, installable, attributable implementation.

---

## Concept

The registry has two layers:

| Layer | Location | What it is |
|---|---|---|
| **Generic** | `registry/nodes/**/*.json` | Abstract skill definition — vendor-agnostic, evidence-backed |
| **Named** | `registry/named/{contributor}/{skill}.md` | Real implementation by a named contributor |

A named skill is always linked to a generic skill via `genericSkillRef`. Many named skills can map to the same generic skill — they form a **bucket**.

---

## Bucket System

Each generic skill has a bucket of named implementations. The first contributor to publish in a bucket gets `origin: true`.

```
generic: autonomous-debug
  └── bucket:
        ├── devin-ai/autonomous-swe  (origin: true, level: 3★)
        └── your-name/my-debugger   (origin: false, level: 2★)
```

`registry/named-skills.json` is the generated index of all buckets, keyed by `genericSkillRef`.

---

## Browsing Named Skills

```bash
gaia skills list
gaia skills search "autonomous research"
gaia skills info karpathy/autoresearch
```

---

## Installing a Named Skill

```bash
gaia skills install karpathy/autoresearch
gaia skills install karpathy/autoresearch --global   # install to ~/.gaia/skills/
gaia skills install karpathy/autoresearch --local    # install to project .gaia/skills/
```

---

## Uninstalling

```bash
gaia skills uninstall karpathy/autoresearch
```

---

## Publishing Your Own Named Skill

### Prerequisite

The generic skill must already be **awakened** (1★ or above in the registry nodes). If it isn't, push it first with `gaia push`.

### Step 1 — Propose from the registry

```bash
gaia propose web-search --target yourname/my-skill
```

Or interactively:

```bash
gaia propose
```

This creates `registry/named/yourname/my-skill.md` with YAML frontmatter.

### Step 2 — Edit the generated file

```yaml
---
id: yourname/my-skill
name: My Skill
contributor: yourname
origin: true            # true only if first in this bucket
genericSkillRef: web-search
status: awakened
level: 2★               # 2★ or above
description: A concrete implementation of X that does Y.
links:
  github: https://github.com/yourname/my-skill-repo
createdAt: 2026-05-11
updatedAt: 2026-05-11
---

## Overview
...
```

Fill in a real description and add links to your implementation. Contributors must always submit with `status: awakened`. Only reviewers may promote to `status: named`.

### Step 3 — Open a PR

Push your branch and open a PR. CI validates:
- Frontmatter against `registry/schema/namedSkill.schema.json`
- `genericSkillRef` resolves to a skill ID in the registry nodes
- At most one `origin: true` per bucket
- `level` (rank) is `2★` or above

---

## Named Skill File Format

Full schema: `registry/schema/namedSkill.schema.json`.

| Field | Required | Type | Notes |
|---|---|---|---|
| `id` | ✓ | string | `contributor/skill-name` pattern |
| `name` | ✓ | string | Display name, Title Case |
| `contributor` | ✓ | string | GitHub username |
| `origin` | ✓ | boolean | `true` = first in this bucket |
| `genericSkillRef` | ✓ | string | Must match an ID in the registry nodes |
| `status` | ✓ | `awakened` or `named` | Contributors submit as `awakened`; reviewers promote to `named` |
| `title` | — | string | Reviewer-assigned RPG epithet. Must not be set by contributors. |
| `catalogRef` | — | string | Reviewer-assigned back-link to real skill catalog. Must not be set by contributors. |
| `level` | ✓ | `2★`–`6★` | Minimum Named rank; `0★`/`1★` is generic-only |
| `description` | ✓ | string | At least 10 characters |
| `links.github` | — | URI | Link to the implementation repo |
| `links.docs` | — | URI | Link to documentation |
| `createdAt` | ✓ | date | ISO 8601 |
| `updatedAt` | ✓ | date | ISO 8601 |
