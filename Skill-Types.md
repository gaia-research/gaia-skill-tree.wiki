# Skill Types

Every skill in Gaia belongs to one of three types. The type determines how the skill is acquired, what evidence is required, and how it combines with other skills.

---

## Overview

| Symbol | Schema value | Display Name | Description |
|---|---|---|---|
| ○ | `basic` | **Basic Skill** | Primitive, indivisible capability — the genome of every agent |
| ◇ | `extra` | **Extra Skill** | Emerges from combining 2+ prerequisite skills |
| ◉ | `unique` | **Unique Skill** | Elite graph-isolated basic capability with no prerequisites |
| ◆ | `ultimate` | **Ultimate Skill** | High-complexity emergent capability with strict evidence requirements |

---

## Basic — Basic Skill ○

Basic skills are the building blocks of everything else. They represent a single, irreducible capability that an agent either has or doesn't.

**Rules:**
- No prerequisites (`prerequisites` must be empty).
- Can be a prerequisite for extra or ultimate skills.
- 0★/1★ requires no evidence — it just needs to be catalogued.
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

The full list is in [[Skill Catalogue]].

---

## Extra — Extra Skill ◇

Extra skills emerge when an agent demonstrates multiple basic (or other extra) skills working together in a coherent pipeline.

**Rules:**
- Must have **2 or more** prerequisites listed in `registry/gaia.json`.
- The prerequisite set must plausibly produce the claimed emergent behavior.
- Evidence requirements start at 3★ (Evolved).

**Examples:**

| ID | Name | Prerequisites |
|---|---|---|
| `rag-pipeline` | RAG Pipeline | Retrieve · Chunk Document · Embed Text · Score Relevance |
| `research` | Research | Web Search · Summarize · Cite Sources |
| `autonomous-debug` | Autonomous Debug | Code Generation · Execute Bash · Error Interpretation |
| `web-scrape` | Web Scrape | Web Search · Parse HTML · Extract Entities |
| `plan-and-execute` | Plan and Execute | Route Intent · Plan and Decompose · Tool Select |
| `conversational-agent` | Conversational Agent | Question Answer · Memory Manage · Route Intent |

The full list (with prerequisites) is in [[Skill Catalogue]].

---

## Unique — Unique Skill ◉

Unique skills are basic skills that have reached an elite rank (4★+), are completely graph-isolated (no prerequisites, no derivatives referenced as prerequisites by other nodes), and carry a distinct identity.

**Rules:**
- Must have no prerequisites (`prerequisites` must be empty).
- Must have reached rank `4★` or above.
- Must be completely **graph-isolated** (has 0 prerequisites and 0 derivatives referenced as prerequisites by other nodes).
- Retains its primitive, basic capability structure but has achieved elite status.

**Examples:**

| ID | Name | Rarity | Description |
|---|---|---|---|
| `semantic-cache` | Semantic Cache | rare | Stores LLM responses keyed by embedding similarity to serve semantically equivalent queries from cache |
| `feed-monitoring` | Feed Monitoring | common | Monitors RSS, Atom, blog, or other recurring content feeds, tracks read state, and discovers updates |
| `few-shot-learning` | Few-Shot Learning | common | Conditions a language model on a small number of input-output demonstrations within the prompt |

The full list is in [[Skill Catalogue]].

---

## Ultimate — Ultimate Skill ◆

Ultimate skills represent the apex of agent capability. They are rare by definition — the evidence bar is strict and maintainer review is required.

**Rules:**
- Must have **3 or more** prerequisites, which are typically extra skills.
- Requires a minimum of **3 Class A or B** evidence sources.
- Requires **2 maintainer approvals** before merge.
- Must have `status: "validated"` at merge (never `provisional`).
- Found in fewer than 1% of known agents.

**Canonical ultimates:**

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

- **New basic**: the definition must be indivisible — if it can be decomposed into 2 distinct capabilities, it's an extra skill.
- **New extra**: list every prerequisite; the combination must produce emergent behavior that no single prerequisite alone provides.
- **New ultimate**: prepare 3 Class A/B evidence sources before submitting.

→ See [[Contributing]] for the full submission process.
