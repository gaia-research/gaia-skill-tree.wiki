# Skill Catalogue

Complete list of canonical skills in the registry.

> The canonical source of truth is always the modular node files under `registry/nodes/**/*.json`, consolidated into `registry/gaia.json`. If this page disagrees with the nodes, the nodes win. All IDs use `kebab-case`.

---

## Basic Skills ○

Primitive building blocks. No prerequisites.

| ID | Name | Description |
|---|---|---|
| `api-call` | API Call | Invokes an external REST or GraphQL API and processes the response |
| `audience-model` | Audience Model | Adapts content style and complexity for a specific target audience |
| `chain-of-thought` | Chain-of-Thought Reasoning | Produces step-by-step reasoning traces before arriving at a conclusion |
| `chunk-document` | Chunk Document | Splits a document into overlapping or non-overlapping segments for downstream retrieval |
| `cite-sources` | Cite Sources | Attributes claims to source documents with proper reference formatting |
| `classify` | Classify | Assigns categorical labels to an input based on learned or rule-based criteria |
| `code-execution` | Code Execution | Runs code in a sandboxed environment and captures stdout, stderr, and return values |
| `code-generation` | Code Generation | Produces source code from a natural-language or formal specification |
| `computer-use` | Computer Use | Controls a GUI application via screenshots and keyboard/mouse actions |
| `data-visualize` | Data Visualize | Generates charts or graphs from structured data |
| `detect-anomaly` | Detect Anomaly | Identifies data points that deviate significantly from expected patterns |
| `diff-content` | Diff Content | Computes and presents the difference between two versions of text or code |
| `embed-text` | Embed Text | Converts text into a dense vector representation for similarity search |
| `error-interpretation` | Error Interpretation | Reads stack traces and error messages and identifies the root cause |
| `evaluate-output` | Evaluate Output | Scores or critiques a generated output against a rubric or reference |
| `execute-bash` | Execute Bash | Runs shell commands and returns their output |
| `extract-entities` | Extract Entities | Identifies and extracts named entities (people, places, concepts) from text |
| `format-output` | Format Output | Transforms data into a specified output format (Markdown, JSON, CSV, etc.) |
| `generate-sql` | Generate SQL | Translates natural language queries into syntactically correct SQL |
| `generate-test` | Generate Test | Writes unit or integration tests for a given function or module |
| `generate-text` | Generate Text | Produces fluent natural language text given a prompt or context |
| `hypothesis-generate` | Hypothesis Generation | Proposes testable scientific hypotheses from observations or literature |
| `image-caption` | Image Caption | Generates a natural language description of an image |
| `image-generate` | Image Generate | Creates images from a text prompt |
| `logical-inference` | Logical Inference | Derives conclusions from premises using deductive or abductive reasoning |
| `math-reason` | Math Reason | Solves mathematical problems step by step with symbolic or numeric methods |
| `memory-manage` | Memory Manage | Stores, retrieves, and updates information across conversation turns or sessions |
| `parse-html` | Parse HTML | Extracts structured content from raw HTML documents |
| `parse-json` | Parse JSON | Extracts structured data from JSON-formatted input |
| `parse-pdf` | Parse PDF | Extracts text and structure from PDF documents |
| `plan-decompose` | Plan and Decompose | Breaks a complex goal into an ordered sequence of subtasks |
| `question-answer` | Question Answer | Answers factual or open-ended questions from context or world knowledge |
| `rank` | Rank | Orders candidate items by relevance, quality, or fitness for an objective |
| `refactor-code` | Refactor Code | Restructures existing code to improve readability or performance without changing behavior |
| `retrieve` | Retrieve | Fetches relevant documents or passages from an indexed corpus |
| `route-intent` | Route Intent | Classifies user intent and dispatches the request to the appropriate handler |
| `score-relevance` | Score Relevance | Assigns a relevance score to a document-query pair |
| `self-critique` | Self-Critique | Evaluates its own previous output and identifies errors or improvements |
| `sentiment-analysis` | Sentiment Analysis | Detects the emotional tone or opinion polarity in text |
| `speech-to-text` | Speech to Text | Transcribes spoken audio into written text |
| `structured-output` | Structured Output Generation | Produces output that strictly conforms to a schema (JSON, XML, etc.) |
| `summarize` | Summarize | Condenses a long document or conversation into key points |
| `text-to-speech` | Text to Speech | Converts written text into synthesized spoken audio |
| `tokenize` | Tokenize | Splits input text into discrete tokens for downstream processing |
| `tool-select` | Tool Select | Chooses the most appropriate tool from a set given the current task context |
| `tool-use` | Tool Use | Calls external tools via function-calling or plugin interfaces |
| `translate` | Translate | Converts text from one natural language to another |
| `web-search` | Web Search | Issues queries to a web search engine and returns ranked results |
| `write-report` | Write Report | Composes a structured multi-section written report on a given topic |

---

## Extra Skills ◇

Emerge from combining 2+ prerequisite skills.

| ID | Name | Prerequisites |
|---|---|---|
| `autonomous-debug` | Autonomous Debug | Code Generation · Execute Bash · Error Interpretation |
| `browser-automation` | Browser Automation | Web Search · Computer Use |
| `code-review-pipeline` | Code Review Pipeline | Code Generation · Diff Content · Evaluate Output |
| `content-moderation` | Content Moderation | Classify · Sentiment Analysis · Extract Entities |
| `conversational-agent` | Conversational Agent | Question Answer · Memory Manage · Route Intent |
| `data-analysis` | Data Analysis | Generate SQL · Data Visualize · Summarize |
| `document-analyst` | Document Analyst | Parse JSON · Extract Entities · Summarize · Format Output |
| `document-digitization` | Document Digitization | Parse PDF · Extract Entities · Format Output |
| `ghostwrite` | Ghostwrite | Research · Write Report · Audience Model |
| `knowledge-graph-build` | Knowledge Graph Construction | Extract Entities · Logical Inference |
| `knowledge-harvest` | Knowledge Harvest | Web Scrape · Extract Entities · Embed Text |
| `multimodal-reasoning` | Multimodal Reasoning | Image Caption · Question Answer · Logical Inference |
| `plan-and-execute` | Plan and Execute | Route Intent · Plan and Decompose · Tool Select |
| `rag-pipeline` | RAG Pipeline | Retrieve · Chunk Document · Embed Text · Score Relevance |
| `re-act-reasoning` | ReAct Reasoning | Plan and Decompose · Tool Use |
| `registry-curation` | Registry Curation | Research · Code Generation · Execute Bash |
| `research` | Research | Web Search · Summarize · Cite Sources |
| `text-to-sql-pipeline` | Text-to-SQL Pipeline | Generate SQL · Parse JSON · Format Output |
| `translation-pipeline` | Translation Pipeline | Translate · Sentiment Analysis · Audience Model |
| `automated-testing` | Automated Testing | Generate Test · Execute Bash · Error Interpretation |
| `voice-agent` | Voice Agent | Speech to Text · Question Answer · Text to Speech |
| `web-scrape` | Web Scrape | Web Search · Parse HTML · Extract Entities |

---

## Unique Skills ◉

Elite basic capabilities that have achieved high stars (4★+) and are graph-isolated (no prerequisites, no derivatives referenced as prerequisites by other nodes).

| ID | Name | Description |
|---|---|---|
| `feed-monitoring` | Feed Monitoring | Monitors RSS, Atom, blog, or other recurring content feeds, discovers updates, tracks read state, and surfaces new signals for downstream agent workflows. |
| `few-shot-learning` | Few-Shot Learning | Conditions a language model on a small number of input-output demonstrations within the prompt, enabling task adaptation without weight updates. |
| `fine-tune` | Fine-Tune | Adapts a pre-trained model to a new task or domain by updating model weights using parameter-efficient methods such as LoRA, QLoRA, or full supervised fine-tuning, without retraining from scratch. |
| `self-consistency` | Self-Consistency | Samples multiple independent reasoning paths for the same problem and selects the answer by majority vote, improving robustness without any additional training. |
| `semantic-cache` | Semantic Cache | Stores LLM responses keyed by embedding similarity so that semantically equivalent queries are served from cache, reducing inference latency and token cost without sacrificing answer quality. |

---

## Ultimate Skills ◆

The apex of the graph. Each requires strict evidence and 2 maintainer approvals.

| ID | Display Name | Prerequisites |
|---|---|---|
| `autonomous-data-scientist` | True Oracle: Autonomous Data Scientist | Data Analysis · Math Reason · Research |
| `autonomous-research-agent` | Wisdom King: Autonomous Research Agent | Research · Knowledge Harvest · Ghostwrite |
| `full-stack-developer` | True Craftsman: Full-Stack Developer | Code Review Pipeline · Automated Testing · Refactor Code |
| `multi-agent-orchestration-v` | Grand Conductor: Multi-Agent Orchestration | Plan and Execute · Route Intent · Tool Select |
| `real-time-voice-assistant` | True Herald: Real-Time Voice Assistant | Voice Agent · Memory Manage · Plan and Execute |
| `recursive-self-improvement` | True Sage: Recursive Self-Improvement | Autonomous Debug · Evaluate Output · Plan and Execute |
| `scientific-discovery` | True Dragon: Autonomous Scientific Discovery | Hypothesis Generation · Research · Math Reason |
