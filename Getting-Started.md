# Getting Started

This page takes you from zero to your first skill scan in five steps.

---

## Prerequisites

- Python 3.10 or newer
- pip
- git

---

## Step 1 — Clone the registry

```bash
git clone https://github.com/mbtiongson1/gaia-skill-tree.git
cd gaia-skill-tree
```

---

## Step 2 — Install the CLI

The `gaia` command is installed as a Python package entry point.

```bash
# Core install — gives you gaia init, scan, push, name, install, sync, uninstall
pip install -e .
```

**Strongly recommended — enables semantic search:**

```bash
pip install -e ".[embeddings]"
gaia embed   # ~30 seconds, run once; re-run when the skill graph changes
```

> **Why?** `gaia search` finds skills by *meaning* (not just keywords) using a local sentence-transformers model. `gaia push` also uses it to suggest matching named-skill buckets. The model runs fully locally — no API key, no network call after the first download.

Verify the install:

```bash
gaia --help
```

---

## Step 3 — Initialize your project

Run this inside the repository you want Gaia to scan — not inside the registry clone itself.

```bash
cd /path/to/your-project
gaia init
```

This creates `.gaia/config.json`:

```json
{
  "gaiaUser": "your-github-username",
  "gaiaRegistryRef": "https://github.com/mbtiongson1/gaia-skill-tree",
  "scanPaths": ["src", "scripts"],
  "autoPromptCombinations": false
}
```

**Edit before scanning:**
- Set `gaiaUser` to your GitHub username.
- Set `scanPaths` to the directories that contain your agent's code.

---

## Step 4 — Scan your repo

```bash
gaia scan
```

Gaia walks your `scanPaths`, matches code patterns against the canonical skill graph, and prints:

- Detected canonical skills
- Combination candidates (skills that unlock a composite or legendary when combined)

---

## Step 5 — Submit a batch

Preview what would be submitted:

```bash
gaia push --dry-run
```

When you're happy:

```bash
gaia push
```

This writes an intake record under `intake/skill-batches/` in the registry and opens a draft PR for maintainer review.

---

## What Happens Next

Your batch enters the [[Skill Lifecycle]]:

```
gaia push → intake PR (pending) → reviewed → awakened → named
```

Maintainers triage intake PRs and promote accepted skills into `graph/gaia.json`.

---

## Common First Commands

| What you want to do | Command |
|---|---|
| See your unlocked skills | `gaia tree` |
| See your skill stats | `gaia status` |
| Search for a skill | `gaia search "autonomous research"` |
| Install a named skill | `gaia install karpathy/autoresearch` |
| Preview a batch without writing | `gaia push --dry-run` |

→ See [[CLI Reference]] for the full command list.
