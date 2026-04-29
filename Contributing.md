# Contributing

Thank you for helping map the frontier of AI agent capability.

---

## Contribution Types

| PR Type | Template | What You're Changing |
|---|---|---|
| New Intrinsic Skill (`atomic`) | `new_atomic_skill.md` | Adding a primitive capability to `gaia.json` |
| New Extra Skill (`composite`) | `new_composite_skill.md` | Adding a skill with 2+ prerequisites to `gaia.json` |
| New fusion recipe | `new_fusion.md` | Adding edge records to `gaia.json` |
| Reclassification | `reclassification.md` | Changing level or rarity of an existing skill |
| New user tree | `new_user_tree.md` | Registering your first skill tree in `users/` |
| Batch skill intake | `gaia push` | Submitting skills detected from your agent's code |
| Named skill | `gaia name` | Publishing a real implementation under your GitHub identity |

---

## Automated Workflow (Claude Code)

If you have [Claude Code](https://claude.ai/code) installed, the repository ships two slash commands that automate the full contribution cycle.

### `/gaia-curate` — add new skills to the registry

Runs the complete curation pipeline end-to-end:

1. Reads the current graph to avoid duplicates.
2. Researches candidate skills with Class A/B evidence.
3. Presents a draft review table — you classify each candidate as `accept`, `rename`, `duplicate`, `needs-evidence`, or `reject`.
4. Writes and runs the generation script, validates the DAG, regenerates derived files, and opens a PR.

```
/gaia-curate
```

### `/gaia-draft-curate` — triage pending intake batches

A lighter, read-only triage command for reviewing skill batches submitted via `gaia push`:

1. Pulls latest and scans `intake/skill-batches/*.json`.
2. Checks GitHub for open `draft-skills` PRs.
3. Presents each proposed skill for classification.
4. Optionally hands off to `/gaia-curate` to promote accepted skills into `graph/gaia.json`.

```
/gaia-draft-curate
```

Run `/gaia-draft-curate` first when contributors have pushed new intake batches. Use `/gaia-curate` when you're adding skills from your own research.

> These slash commands live in `.claude/skills/` and are loaded automatically by Claude Code when you open the repo.

---

## Naming Conventions

- **Skill IDs** use `kebab-case`: `web-scrape`, `parse-json`, `autonomous-debug`.
- **Display names** use Title Case: "Web Scrape", "Parse JSON", "Autonomous Debug".
- **No vendor names** in IDs or definitions — skills must be agent-agnostic.
- **No abbreviations** unless universally understood (`html`, `json`, `api` are fine; `nlp` should be `natural-language-processing`).
- **No duplicates.** Search `gaia.json` before submitting. If significant overlap exists, consider a reclassification PR instead.

---

## Evidence Requirements

### Evidence Classes

| Class | Standard | Example |
|---|---|---|
| **A** | Peer-reviewed paper or rigorous public benchmark with reproducible methodology | arXiv paper with code and eval |
| **B** | Reproducible open-source demo with logs, inputs, and outputs archived | GitHub repo with demo script and output logs |
| **C** | Credible vendor or community demo | Blog post with screenshots |

### Minimum Evidence by Level

| Level | Rank | Minimum |
|---|---|---|
| I | Awakened | None |
| II | Named | 1× Class C |
| III | Evolved | 1× Class B |
| IV | Transcendent | 1× Class B or A |
| V | Transcendent | 1× Class A |
| VI | Transcendent ★ | Peer-reviewed + 2 independent evaluators |

### Legendary Skills

- Minimum **3 Class A or B** evidence sources.
- **2 maintainer approvals** before merge.
- `status: "validated"` required at merge.

---

## Batch Skill Intake (Recommended First Step)

```bash
# From the repo where your agent lives
gaia push --dry-run   # preview
gaia push             # write intake + open PR
```

The batch enters the [[Skill Lifecycle]] and is triaged by maintainers. You don't need to touch `gaia.json` directly.

---

## Canonical Graph Changes

For skills you want to add directly (not via intake):

1. **Fork** the repository.
2. **Edit `graph/gaia.json`** — the only file humans edit.
   - Add your skill to the `skills` array.
   - Add edges to the `edges` array if applicable.
3. **Do NOT** edit files in `skills/`, `registry.md`, or `combinations.md` — these are generated.
4. **Validate locally:**
   ```bash
   python3 scripts/validate.py
   ```
5. **Open a PR** using the appropriate template from `.github/PULL_REQUEST_TEMPLATE/`.

### PR Title Format

```
[type] Skill Name — brief description
```

Examples:
```
[atomic] parse-csv — adds CSV parsing as a primitive Intrinsic Skill
[composite] autonomous-debug — combines code-generation + execute-bash + error-interpretation
[reclassify] web-scrape — upgrade from Awakened (II) to Named (III) with new evidence
```

---

## Reviewer Rubric

| Criterion | Question |
|---|---|
| **Correctness** | Is the definition precise, clear, and non-overlapping? |
| **Compositional validity** | Do the prerequisites plausibly produce the claimed emergent behavior? |
| **Evidence quality** | Are sources reproducible, relevant, and correctly classified? |
| **Classification quality** | Are level and rarity justified with rationale? |
| **Graph integrity** | Does the change introduce cycles, missing references, or orphaned nodes? |
| **Naming** | Does the ID follow kebab-case? Is it agent-agnostic? |

---

## Common Rejection Reasons

| Reason | Fix |
|---|---|
| Duplicate | Search `gaia.json` before submitting |
| Vendor-specific definition | Rewrite without naming a specific model or product |
| Insufficient evidence | Upgrade evidence class or lower level claim |
| Invalid graph (cycle, missing ref) | Run `python3 scripts/validate.py` locally |
| Inflated rarity | Back rarity with prevalence data |
| Ambiguous definition | Tighten the description so it's falsifiable |
| Hand-edited generated files | Only edit `graph/gaia.json` |
| Legendary without approval bar | Prepare 3 Class A/B sources before submitting |
