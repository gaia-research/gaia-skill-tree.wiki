# Rank System

Skills level up through evidence, not declaration. A skill's rank tells you how well-validated it is and what confidence you can have in any agent that demonstrates it.

---

## The Six Ranks

| Level | Rank | Evidence Floor | What it means |
|---|---|---|---|
| I | **Awakened** | None | Foundation tier — catalogued and available |
| II | **Named** | 1× Class C | First confirmed demonstration |
| III | **Evolved** | 1× Class B | Reproducible, fully documented |
| IV | **Transcendent** | 1× Class B or A | Failure modes known; battle-tested |
| V | **Transcendent** | 1× Class A | Composable and self-improving |
| VI | **Transcendent ★** | Class A | Apex — peer-reviewed, named to the contributor who unlocked it |

---

## Evidence Classes

| Class | Standard | Typical Example |
|---|---|---|
| **A** | Peer-reviewed paper or rigorous public benchmark with reproducible methodology | arXiv paper with code and eval harness |
| **B** | Reproducible open-source demo with archived inputs, outputs, and logs | GitHub repo with demo script and output logs |
| **C** | Credible vendor or community demo with limited independent reproducibility | Blog post or product page with screenshots |

---

## How Ranks Work in Practice

### Level I — Awakened

The skill exists in `gaia.json` and is available for agents to demonstrate. No evidence is required yet. All newly accepted skills start here.

### Level II — Named

Someone has submitted a Class C evidence source showing a real agent performing this skill. At this point, a contributor can also [[Named Skills|publish a named implementation]] under their GitHub identity.

### Level III — Evolved

The skill has a Class B evidence source — a reproducible demo with logs. This is the threshold at which composite skills are typically accepted.

### Level IV — Transcendent

At least one Class B or A source exists AND the known failure modes have been documented. The skill has been used in production or near-production conditions.

### Level V — Transcendent

A Class A source confirms the skill. The skill composes reliably with others and shows signs of self-improvement (e.g., the agent can tune or improve its own pipeline for this skill).

### Level VI — Transcendent ★

The apex rank. Peer-reviewed evidence. The skill is named to the contributor who unlocked it. There is typically only one Transcendent ★ holder per skill.

---

## Legendary Skills and Ranks

Legendary skills (`◆`) have additional rank requirements:

- Minimum **3 Class A or B** evidence sources to be accepted at any rank.
- **2 maintainer approvals** required before merge.
- Must reach `status: "validated"` (not `provisional`) at merge.
- Rank VI is only achievable after peer review by at least two independent evaluators outside the submitter's organization.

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
2. Include the new evidence entry in the `evidence` array in `gaia.json`.
3. Justify the upgrade in the PR description against the evidence floor table above.

→ See [[Contributing#Canonical Graph Changes]] for the full PR process.
