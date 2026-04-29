# Named Skills

Named skills are real contributor implementations of generic skills in the registry. They give identity to abstract capabilities: instead of a generic "web scrape" skill, you get `karpathy/autoresearch` — a specific, installable, attributable implementation.

---

## Concept

The registry has two layers:

| Layer | Location | What it is |
|---|---|---|
| **Generic** | `graph/gaia.json` | Abstract skill definition — vendor-agnostic, evidence-backed |
| **Named** | `graph/named/{contributor}/{skill}.md` | Real implementation by a named contributor |

A named skill is always linked to a generic skill via `genericSkillRef`. Many named skills can map to the same generic skill — they form a **bucket**.

---

## Bucket System

Each generic skill has a bucket of named implementations. The first contributor to publish in a bucket gets `origin: true`.

```
generic: autonomous-debug
  └── bucket:
        ├── devin-ai/autonomous-swe  (origin: true, level: III)
        └── your-name/my-debugger   (origin: false, level: II)
```

`graph/named/index.json` is the generated index of all buckets, keyed by `genericSkillRef`.

---

## Installing a Named Skill

```bash
gaia install karpathy/autoresearch
```

This:
1. Copies the skill file to the global cache (`~/.gaia/skills/karpathy/autoresearch.md`).
2. Creates a reference in your repo (`.gaia/named-skills/karpathy/autoresearch.md` — symlink on Unix, file copy on Windows).
3. Updates `.gaia/install-manifest.json` with the install record.

```bash
gaia install --list        # show all installed skills
```

---

## Syncing Installed Skills

```bash
gaia sync
```

Pulls the latest version of every installed named skill from the registry. Compares SHA-256 checksums and updates any changed files.

---

## Uninstalling

```bash
gaia uninstall karpathy/autoresearch
```

Removes the repo reference and updates the manifest. The global cache is left intact.

---

## Publishing Your Own Named Skill

### Prerequisite

The generic skill must already be **awakened** (Level I in `gaia.json`). If it isn't, push it first with `gaia push`.

### Step 1 — Promote from an intake batch

```bash
gaia name intake/skill-batches/batch-abc.json 0 yourname/my-skill
```

Arguments:
- `batch-abc.json` — the intake batch file
- `0` — 0-based index of the skill in `proposedSkills`
- `yourname/my-skill` — your GitHub username and a slug for the skill

This creates `graph/named/yourname/my-skill.md`.

### Step 2 — Edit the generated file

The generated file has this frontmatter:

```yaml
---
id: yourname/my-skill
name: My Skill
contributor: yourname
origin: true            # true only if first in this bucket
genericSkillRef: the-generic-skill-id
status: named
level: II               # II or above
description: A concrete implementation of X that does Y.
links:
  github: https://github.com/yourname/my-skill-repo
tags: [tag1, tag2]
createdAt: 2026-04-29
updatedAt: 2026-04-29
---

## Overview
...
```

Fill in a real description, add links to your implementation, and set tags.

### Step 3 — Open a PR

Push your branch and open a PR. CI will:
- Validate the frontmatter against `schema/namedSkill.schema.json`.
- Check that `genericSkillRef` resolves to a skill in `gaia.json`.
- Confirm at most one `origin: true` per bucket.
- Confirm `level` is II or above.

---

## Named Skill File Format

Full schema defined in `schema/namedSkill.schema.json`.

| Field | Required | Type | Notes |
|---|---|---|---|
| `id` | ✓ | string | `contributor/skill-name` pattern |
| `name` | ✓ | string | Display name, Title Case |
| `contributor` | ✓ | string | GitHub username |
| `origin` | ✓ | boolean | `true` = first in this bucket |
| `genericSkillRef` | ✓ | string | Must match an ID in `gaia.json` |
| `status` | ✓ | `awakened` or `named` | Use `named` for published implementations |
| `level` | ✓ | `II`–`VI` | Level I is reserved for generic skills only |
| `description` | ✓ | string | At least 10 characters |
| `links.github` | — | URI | Link to the implementation repo |
| `links.docs` | — | URI | Link to documentation |
| `tags` | — | string[] | Searchable tags |
| `createdAt` | ✓ | date | ISO 8601 |
| `updatedAt` | ✓ | date | ISO 8601 |

---

## Searching Named Skills

With embeddings installed:

```bash
gaia search "autonomous research paper synthesis"
```

Returns both generic skills and named implementations ranked by semantic similarity.
