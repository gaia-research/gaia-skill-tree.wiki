# Skill Lifecycle

How a skill travels from a developer's repo to the canonical graph.

---

## Overview

```
Your Repo                    Registry
─────────────────────────────────────────────────────────
gaia scan          →  detects skills in your code
gaia push          →  intake/skill-batches/<id>.json  (pending)
                             │
                    Maintainer reviews PR
                             │
                       ┌─────▼──────┐
                       │  awakened  │   ← accepted into the graph at Level I
                       └─────┬──────┘
                             │
                    gaia name <batch> <index> <contributor/skill>
                             │
                       ┌─────▼──────┐
                       │   named    │   ← contributor claims it (Level II+)
                       └────────────┘
                             │
                    Evidence accumulates
                             │
                    Level III → IV → V → VI ★
```

---

## Stage 1: Pending

When you run `gaia push`, Gaia writes a batch intake record to `intake/skill-batches/` and opens a draft PR. Each proposed skill in the batch has `"lifecycle": "pending"`.

The batch includes:
- **Detected canonical skills** — skills already in `gaia.json` that your code demonstrates.
- **Proposed new skills** — capabilities detected that don't yet exist in the graph.
- **Named-skill suggestions** — semantically similar named implementations from `graph/named/` (requires `gaia embed` to be run).

---

## Stage 2: Awakened

A maintainer reviews the intake PR. Each proposed skill is classified as one of:

| Decision | Meaning |
|---|---|
| `accept` | The skill is valid; promote it to `gaia.json` at Level I |
| `rename` | Accept with a different ID or name |
| `duplicate` | The skill already exists under another ID |
| `needs-evidence` | Concept is valid but the evidence bar isn't met yet |
| `reject` | The skill is out of scope, vendor-specific, or not falsifiable |

Accepted skills are added to `graph/gaia.json` with `level: "I"` and `status: "provisional"` in a separate canonical graph PR. Their lifecycle field is updated to `"awakened"`.

---

## Stage 3: Named

Once a skill is awakened, the contributor who discovered it (or anyone else) can publish a named implementation:

```bash
gaia name intake/skill-batches/batch-abc.json 0 yourname/my-skill
```

This creates `graph/named/yourname/my-skill.md` with YAML frontmatter. The first person to publish a named implementation for a skill bucket gets `origin: true`.

Named skills must be Level II or above. Level I is reserved for generic, unclaimed skills.

→ See [[Named Skills]] for full details.

---

## Stage 4: Rank Progression

After a skill is in the graph, its rank advances through evidence:

1. Submit a **reclassification PR** with new evidence entries in `gaia.json`.
2. CI validates the evidence class and level combination.
3. A maintainer approves; the skill's `level` field is updated.

Legendary skills (`◆`) require 3 Class A/B sources and 2 maintainer approvals to be accepted at any rank.

---

## Lifecycle Field Values

| Value | Where it appears | Meaning |
|---|---|---|
| `pending` | Intake batch JSON | Proposed, not yet reviewed |
| `awakened` | Intake batch JSON + `gaia.json` | Accepted by maintainer, Level I |
| `named` | Intake batch JSON + `graph/named/` | Contributor has claimed the implementation |

---

## Diagram: Full Path for `autonomous-debug`

```
Developer writes a debugger agent
       ↓
gaia push  →  batch-xyz.json
  { id: "autonomous-debug", lifecycle: "pending",
    prereqs: ["code-generation","execute-bash","error-interpretation"] }
       ↓
Maintainer: accept
       ↓
graph/gaia.json updated:
  { id: "autonomous-debug", type: "composite", level: "I",
    prerequisites: ["code-generation","execute-bash","error-interpretation"] }
       ↓
gaia name batch-xyz.json 0 devin-ai/autonomous-swe
       ↓
graph/named/devin-ai/autonomous-swe.md
  { origin: true, level: "III", genericSkillRef: "autonomous-debug" }
       ↓
Evidence PR → level III → IV → ...
```
