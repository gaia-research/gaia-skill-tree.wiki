# Skill Types

Every skill in Gaia belongs to one of three types. The type determines how the skill is acquired, what evidence is required, and how it combines with other skills.

---

## Overview

| Symbol | Machine ID | Display Name | Description |
|---|---|---|---|
| ○ | `atomic` | **Intrinsic Skill** | Primitive, indivisible capability — the genome of every agent |
| ◇ | `composite` | **Extra Skill** | Emerges from combining 2+ prerequisite skills |
| ◆ | `legendary` | **Ultimate Skill** | High-complexity emergent capability with strict evidence requirements |

---

## Atomic — Intrinsic Skill ○

Atomic skills are the building blocks of everything else. They represent a single, irreducible capability that an agent either has or doesn't.

**Rules:**
- No prerequisites.
- Can be a prerequisite for composite or legendary skills.
- Level I (Awakened) requires no evidence — it just needs to be catalogued.
- Higher ranks require evidence like any other skill.

**Examples from the canonical graph:**

| ID | Name | Description |
|---|---|---|
| `tokenize` | Tokenize | Splits input text into discrete tokens |
| `retrieve` | Retrieve | Fetches relevant documents from an index |
| `code-generation` | Code Generation | Produces source code from a specification |
| `embed-text` | Embed Text | Converts text into a dense vector representation |
| `web-search` | Web Search | Issues queries to a web search engine |
| `math-reason` | Math Reason | Solves mathematical problems step by step |
| `computer-use` | Computer Use | Controls a GUI via screenshots and keyboard/mouse actions |
| `hypothesis-generate` | Hypothesis Generation | Proposes testable scientific hypotheses |

The full list of 49 atomics is in [[Skill Catalogue]].

---

## Composite — Extra Skill ◇

Composite skills emerge when an agent demonstrates multiple atomic (or other composite) skills working together in a coherent pipeline.

**Rules:**
- Must have 2 or more prerequisites listed in `gaia.json`.
- The prerequisite set must plausibly produce the claimed emergent behavior.
- Evidence requirements start at Level III (Evolved).

**Examples:**

| ID | Name | Prerequisites |
|---|---|---|
| `rag-pipeline` | RAG Pipeline | Retrieve · Chunk Document · Embed Text · Score Relevance |
| `research` | Research | Web Search · Summarize · Cite Sources |
| `autonomous-debug` | Autonomous Debug | Code Generation · Execute Bash · Error Interpretation |
| `web-scrape` | Web Scrape | Web Search · Parse HTML · Extract Entities |
| `plan-and-execute` | Plan and Execute | Route Intent · Plan and Decompose · Tool Select |
| `conversational-agent` | Conversational Agent | Question Answer · Memory Manage · Route Intent |

The full list of 22 composites (with prerequisites) is in [[Skill Catalogue]].

---

## Legendary — Ultimate Skill ◆

Legendary skills represent the apex of agent capability. They are rare by definition — the evidence bar is strict and maintainer review is required.

**Rules:**
- Must have 2+ prerequisites, which are typically composites.
- Requires a minimum of **3 Class A or B** evidence sources.
- Requires **2 maintainer approvals** before merge.
- Must have `status: "validated"` at merge (never `provisional`).
- Found in fewer than 1% of known agents.

**The 7 canonical legendaries:**

| ID | Display Name | Prerequisites |
|---|---|---|
| `autonomous-research-agent` | Wisdom King: Autonomous Research Agent | Research · Knowledge Harvest · Ghostwrite |
| `recursive-self-improvement` | True Sage: Recursive Self-Improvement | Autonomous Debug · Evaluate Output · Plan and Execute |
| `multi-agent-orchestration-v` | Grand Conductor: Multi-Agent Orchestration | Plan and Execute · Route Intent · Tool Select |
| `full-stack-developer` | True Craftsman: Full-Stack Developer | Code Review Pipeline · Automated Testing · Refactor Code |
| `autonomous-data-scientist` | True Oracle: Autonomous Data Scientist | Data Analysis · Math Reason · Research |
| `real-time-voice-assistant` | True Herald: Real-Time Voice Assistant | Voice Agent · Memory Manage · Plan and Execute |
| `scientific-discovery` | True Dragon: Autonomous Scientific Discovery | Hypothesis Generation · Research · Math Reason |

---

## Adding a New Skill

- **New atomic**: the definition must be indivisible — if it can be decomposed into 2 distinct capabilities, it's a composite.
- **New composite**: list every prerequisite; the combination must produce emergent behavior that no single prerequisite alone provides.
- **New legendary**: prepare 3 Class A/B evidence sources before submitting.

→ See [[Contributing]] for the full submission process.
