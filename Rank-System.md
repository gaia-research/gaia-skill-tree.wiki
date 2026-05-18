# Rank System

Skills rank up through evidence, not declaration. A skill's rank tells you how well-validated it is and what confidence you can have in any agent that demonstrates it.

---

## The Seven Ranks

| Stars | Rank | Evidence Floor | What it means |
|---|---|---|---|
| 0★ | **Basic** | None | Unawakened — catalogued but not yet demonstrated |
| 1★ | **Awakened** | None | Foundation tier — first catalogued demonstration |
| 2★ | **Named** | ≥ 1 Tier C | First confirmed real-world demonstration |
| 3★ | **Evolved** | ≥ 1 Tier B | Reproducible and fully documented |
| 4★ | **Hardened** | ≥ 1 Tier B/A | Failure modes known; battle-tested |
| 5★ | **Transcendent** | ≥ 1 Tier A | Composable and self-improving |
| 6★ | **Transcendent ★** | Tier A + peer review | Apex — peer-reviewed, named to the contributor who unlocked it |

> **Legacy mapping (reviewers only):** `0`/`I` → `0★`/`1★`, `II` → `2★`, `III` → `3★`, `IV` → `4★`, `V` → `5★`, `VI` → `6★`. Do not use Roman numeral labels in new or updated entries.

---

## Evidence Classes

| Class | Standard | Typical Example |
|---|---|---|
| **A** | Peer-reviewed paper or rigorous public benchmark with reproducible methodology | arXiv paper with code and eval harness |
| **B** | Reproducible open-source demo with archived inputs, outputs, and logs | GitHub repo with demo script and output logs |
| **C** | Credible vendor or community demo with limited independent reproducibility | Blog post or product page with screenshots |

---

## How Ranks Work in Practice

### 0★ — Basic

The skill exists in `registry/gaia.json` but has not yet been demonstrated. All newly accepted skills that lack initial evidence start here. Available for agents to target.

### 1★ — Awakened

The skill is catalogued and at least one agent has demonstrated it. No formal evidence required. All newly accepted skills with any demonstration start here.

### 2★ — Named

A Class C evidence source confirms a real agent performing this skill. Contributors can publish a named implementation under their GitHub identity once a skill reaches 2★.

### 3★ — Evolved

Class B evidence — a reproducible demo with logs. The threshold at which extra skills are typically accepted into the graph.

### 4★ — Hardened

At least one Class B or A source exists and known failure modes are documented. The skill has been used in production or near-production conditions.

### 5★ — Transcendent

A Class A source confirms the skill. The skill composes reliably with others and shows signs of self-improvement.

### 6★ — Transcendent ★

The apex rank. Peer-reviewed evidence plus independent evaluators. The skill is named to the contributor who unlocked it.

---

## Demerit System

Demerits reduce a skill's *effective rank* (the stars axis) — the runtime ceiling for progression — without changing the claimed rank. They are schema-validated and must be canonical IDs.

| Demerit ID | Label | Effect |
|---|---|---|
| `niche-integration` | Niche integrations | Effective rank − 1★ |
| `experimental-feature` | Experimental features | Effective rank − 1★ |
| `heavyweight-dependency` | Heavyweight dependencies | Effective rank − 1★ |

**Rules:**
- Demerits are only valid on skills at **2★ and above**. A 1★ or 0★ skill may not carry demerits.
- Effective rank is floored at **1★** regardless of how many demerits are applied.
- Each demerit ID may appear at most **once** per skill (`uniqueItems: true`).
- Named skill claims remain constrained by canonical rank requirements — demerits do not bypass evidence floors.
- Demerits are shown on skill plaques via `gaia appraise`.

---

## Ultimate Skills and Ranks

Ultimate skills (`◆`) have additional rank requirements beyond the table above:

- Minimum **3 Class A or B** evidence sources to be accepted at any rank.
- **2 maintainer approvals** required before merge.
- Must reach `status: "validated"` (not `provisional`) at merge.
- Rank 6★ is only achievable after peer review by at least two independent evaluators outside the submitter's organization.

---

## Unique Skills and Ranks

Unique skills (`◉`) are basic skills that have reached an elite rank:

- Must be at **4★ or above** to be eligible for promotion to unique status.
- Must be completely **graph-isolated** (has 0 prerequisites and 0 derivatives referenced by other nodes).

---

## Rarity

Rarity is separate from rank and reflects how common a skill is across the known agent population:

| Rarity | Description |
|---|---|
| `common` | Found in the majority of capable agents |
| `uncommon` | Found in a significant minority |
| `rare` | Found in a small fraction (<20%) |
| `epic` | Found in fewer than 5% of agents |
| `legendary` | Found in fewer than 1% of agents |

> **Note:** Rarity must be grounded in prevalence data, not declared. Inflated rarity is a common rejection reason.

---

## Upgrading a Skill's Rank

To upgrade an existing skill from one rank to the next:

1. Submit a **reclassification PR** using the `reclassification.md` PR template.
2. Include the new evidence entry in the `evidence` array in the corresponding skill file under `registry/nodes/`.
3. Justify the upgrade in the PR description against the evidence floor table above.

→ See [[Contributing#Canonical Graph Changes]] for the full PR process.
