# Semantic Search

`gaia skills search` lets you find named skills by name or description. For local embedding-based search across the full generic skill graph, the embeddings pipeline is available for registry development installs.

---

## Searching Named Skills (All Users)

```bash
gaia skills search "autonomous research agent"
gaia skills search "code debugging"
gaia skills list
gaia skills info karpathy/autoresearch
```

No setup required. Works with any install (`pip install gaia-cli` or npm).

---

## Embedding-Based Search (Registry Dev)

For semantic similarity search across all generic and named skills, install the embeddings extra from a local registry clone:

```bash
pip install -e ".[embeddings]"
```

This adds `sentence-transformers` and `numpy`. The model (`all-MiniLM-L6-v2`, ~90 MB) downloads on first use and is cached locally.

Generate embeddings from the registry root:

```bash
python3 scripts/computeEmbeddings.py
```

Re-run whenever new skills are added to `registry/gaia.json`. The pre-commit hook does this automatically for registry changes if you've installed it via `bash scripts/install-git-hooks.sh`.

---

## How It Works

1. Each skill is encoded as `"{name}: {description}"` using `all-MiniLM-L6-v2`.
2. Vectors are stored in `registry/similarity.json`.
3. Queries are encoded with the same model and ranked by cosine similarity.

The MCP server reads pre-computed similarity data from `registry/similarity.json` — it never runs the model itself.

---

## Model Details

| Property | Value |
|---|---|
| Model | `all-MiniLM-L6-v2` |
| Dimensions | 384 |
| Max sequence length | 256 tokens |
| Size on disk | ~90 MB (downloaded once, cached) |
| Inference device | CPU by default; GPU if available |
| Network | Fully local after first model download |

---

## Troubleshooting

**`gaia skills search` returns no results:**
Try a different query — the search is substring/fuzzy for the `skills` subcommand. For semantic search, you need the embeddings install.

**Embeddings are stale (new skills not appearing):**
Re-run `python3 scripts/computeEmbeddings.py`. The file is keyed by generation date, not a hash, so stale results won't be detected automatically.
