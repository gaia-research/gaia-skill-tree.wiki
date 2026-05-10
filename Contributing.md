# Contributing

Thanks for helping improve the Gaia skill graph.

This page is a **contributor quickstart**. Detailed policy, reviewer playbooks, and deep troubleshooting live here in the wiki.

---

## 1) Pick your workflow

### A) Submit discovered skills (recommended)

```bash
gaia push
```

Useful variants:

```bash
gaia push --dry-run
gaia push --no-pr
python3 scripts/validate_intake.py
```

Use this when proposing skills via `registry-for-review/skill-batches/*.json`.

### B) Update the canonical graph directly

1. Fork the repo.
2. Edit `registry/gaia.json` (`skills` and/or `edges`).
3. Validate:
   ```bash
   python3 scripts/validate.py
   ```
4. Open a PR using the right template in `.github/PULL_REQUEST_TEMPLATE/`.

---

## 2) What files are source-of-truth?

- ✅ `registry/gaia.json` (canonical graph)
- ✅ `registry-for-review/skill-batches/*.json` (intake batches)
- ❌ Do not hand-edit generated docs/graph projections produced by docs/build pipelines.

---

## 3) Branch naming (copy/paste)

| Prefix | Use for | Scope |
|---|---|---|
| `schema/...` | schema + terminology changes | `registry/schema/` only |
| `cli/...` | CLI / package code | `src/gaia_cli/`, `packages/`, `tests/` |
| `docs/...` | markdown/docs content | `docs/`, `*.md` |
| `design/...` | website UI assets | `docs/` HTML/CSS/JS |
| `review/gaia-push/...` | intake PRs | `registry-for-review/` |
| `review/meta/...` | registry curation | `registry/` (excluding schema) |
| `infra/...` | CI/tooling/config | `.github/`, `scripts/`, config |
| `dev/...` | experiments | unrestricted |
| `feat/...`, `fix/...` | general changes | unrestricted (schema rules still enforced) |

Hard rule: any schema file change must come from a `schema/...` branch.

---

## 4) Naming + evidence minimums

### Naming

- Skill IDs: `kebab-case` (`web-scrape`, `parse-json`)
- Display names: Title Case
- Skill types in graph: `basic`, `extra`, `ultimate`
- Keep skills vendor-agnostic

### Evidence by star level

Use star notation for all new and updated registry entries. Roman numeral labels are legacy-only and must not appear in `level` values.

| Level value | Rank label | Evidence floor |
|---|---|---|
| `0★` | Basic | no evidence required |
| `1★` | Awakened | no evidence required |
| `2★` | Named | ≥ 1 Tier C |
| `3★` | Evolved | ≥ 1 Tier B |
| `4★` | Hardened | ≥ 1 Tier B/A |
| `5★` | Transcendent | ≥ 1 Tier B/A |
| `6★` | Transcendent ★ | Tier A + peer review |

Legacy mapping for reviewers: `0`/`I` → `0★`/`1★`, `II` → `2★`, `III` → `3★`, `IV` → `4★`, `V` → `5★`, and `VI` → `6★`.

### Ultimate (`ultimate`) requirements

- At least 3 Tier A/B evidence items
- 2 maintainer approvals
- Must be `validated` at merge

### Demerits and effective level

- Demerits are allowed only on claimed levels `2★` and above.
- Allowed demerit IDs are canonical and schema-validated: `niche-integration`, `experimental-feature`, `heavyweight-dependency`.
- Each demerit lowers runtime potential by one star level (effective level), floored at `1★`.
- Named skill claims stay constrained by canonical level requirements; demerits do not bypass evidence floors.

---

## 5) PR checklist (copy/paste)

- [ ] Correct branch prefix
- [ ] Edited only source-of-truth files
- [ ] Validation command(s) passed
- [ ] Evidence meets level/type requirements
- [ ] PR template selected
- [ ] PR title format:
  ```
  [type] skill-name — short description
  ```

Examples:
- `[basic] parse-csv — add CSV parsing primitive`
- `[extra] autonomous-debug — compose debug workflow`
- `[reclassify] web-scrape — promote with new evidence`

---

## 6) Automated workflow (Agent slash commands)

The repository ships internal agent skills in `.agents/skills/` that automate the full contribution cycle when used with Claude Code or compatible agents.

### `/gaia-curate` — add new skills to the registry

Runs the complete curation pipeline end-to-end:

1. Reads the current graph to avoid duplicates.
2. Researches candidate skills with Class A/B evidence.
3. Presents a draft review table — you classify each candidate as `accept`, `rename`, `duplicate`, `needs-evidence`, or `reject`.
4. Writes and runs the generation script, validates the DAG, regenerates derived files, and opens a PR.

### `/gaia-draft-curate` — triage pending intake batches

A lighter read-only triage command for reviewing skill batches submitted via `gaia push`.

### `/gaia-triage` — repo hygiene guardrails

Internal skill used by reviewers to apply hygiene guardrails before approving PRs. Checks for scope violations, duplicate IDs, and schema issues.

### `/gaia-audit` and `/gaia-meta-audit`

- `/gaia-audit` — use before approving PRs that demote, declassify, remap, dispute, or re-promote a specific skill.
- `/gaia-meta-audit` — builds queues for stale links, unsupported promotions, possible duplicates, and broad mapping quality checks.

> These slash commands live in `.agents/skills/` and are loaded automatically by Claude Code when you open the repo.

---

## 7) FAQ

**Q: I ran `gaia push`. Are proposed skills already in the DAG?**
No. Intake batches are review artifacts until accepted skills are promoted into `registry/gaia.json`.

**Q: Where should long-form guidance go?**
In the [Wiki](https://github.com/mbtiongson1/gaia-skill-tree/wiki).

---

## 8) Helpful links

- [README quickstart](https://github.com/mbtiongson1/gaia-skill-tree#readme)
- [Docs site](https://gaia.tiongson.co/)
- [Wiki](https://github.com/mbtiongson1/gaia-skill-tree/wiki) · [Wiki git repo](https://github.com/mbtiongson1/gaia-skill-tree.wiki.git)

---

## 9) Demotion and Reclassification Criteria

Use this section for reviewer decisions when a skill should be demoted, remapped, or declassified.

A review is required when evidence shows a skill is:
- **outdated** (implementation or evidence no longer reflects current behavior),
- **superseded** (a better canonical mapping or replacement now exists),
- **overpromoted** (current level exceeds demonstrated evidence tier), or
- supported by **insufficient usage evidence** for its assigned rank.

Reviewer workflow:
- Reviewers should use `/gaia-audit` before approving PRs that demote, declassify, remap, dispute, or re-promote a specific skill.
- Reviewers should use `/gaia-meta-audit` to build queues for stale links, unsupported promotions, possible duplicates, and broad mapping quality checks.
