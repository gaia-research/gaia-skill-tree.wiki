# MCP Server

The Gaia MCP server connects the skill registry directly to AI coding tools — Claude Code, Cursor, VS Code, and any other MCP-compatible agent. Once connected, your agent can look up skills, get fusion recommendations, and propose new skills without leaving the editor.

> **Status: In Development** — `@gaia-registry/mcp-server` is not yet published to npm. Run it locally from `mcp-server/`.

---

## Quick Connect (Local)

Add to your MCP client config (e.g. `~/.claude/claude_desktop_config.json` for Claude Code):

```json
{
  "mcpServers": {
    "gaia": {
      "command": "node",
      "args": ["/path/to/gaia-skill-tree/mcp-server/dist/index.js"],
      "env": {
        "GAIA_USER": "your-github-username",
        "GAIA_REGISTRY": "/path/to/gaia-skill-tree"
      }
    }
  }
}
```

### Build from source

```bash
cd mcp-server
npm install
npm run build
```

---

## Once Published (Future)

When `@gaia-registry/mcp-server` is on npm:

```json
{
  "mcpServers": {
    "gaia": {
      "command": "npx",
      "args": ["@gaia-registry/mcp-server"],
      "env": { "GAIA_USER": "your-github-username" }
    }
  }
}
```

---

## Available Tools

| Tool | Description |
|---|---|
| `gaia_lookup` | Search skills by ID or fuzzy name. Returns the skill definition, prerequisites, named implementations, and related skills. |
| `gaia_suggest` | Get fusion recommendations from the current context (open files, detected skill tokens). |
| `gaia_scan_context` | Detect skills from connected tools and project signals — similar to `gaia scan` but inline. |
| `gaia_my_tree` | View the configured user's skill tree and stats. |
| `gaia_propose` | Claim a fusion or propose a novel skill — opens a PR against the registry. |

---

## Tool Details

### `gaia_lookup`

```
gaia_lookup("web scrape")
gaia_lookup("rag-pipeline")
```

Returns:
- Skill definition (name, type, level, description)
- Prerequisites graph
- Named implementations from `graph/named/` that implement this skill
- Semantically similar skills (from `graph/similarity.json` if available)

### `gaia_suggest`

Called with the current agent context. Returns composite or legendary skills that are one or two prerequisites away from being unlocked, given the skills already demonstrated.

### `gaia_my_tree`

```
gaia_my_tree()
```

Returns the user's unlocked skills, pending combinations, and stats from `users/{username}.json`.

### `gaia_propose`

```
gaia_propose({ type: "fusion", candidateResult: "knowledge-harvest", detectedSkills: ["web-scrape", "extract-entities", "embed-text"] })
```

Opens a draft PR against the registry with the proposed skill or fusion.

---

## Resources

The MCP server also exposes two resources:

| URI | Description |
|---|---|
| `gaia://registry` | The full canonical graph (`graph/gaia.json`) |
| `gaia://tree/{username}` | A specific user's skill tree (`users/{username}.json`) |

---

## Architecture

The MCP server is a TypeScript ESM module (`mcp-server/src/`):

```
mcp-server/src/
├── index.ts              ← Entry point, MCP server setup
├── graph/
│   ├── loader.ts         ← Loads gaia.json
│   ├── namedLoader.ts    ← Loads graph/named/index.json
│   ├── search.ts         ← Generic + named skill search, embedding similarity
│   └── types.ts          ← TypeScript interfaces for all data shapes
└── tools/
    ├── lookup.ts         ← gaia_lookup implementation
    ├── suggest.ts        ← gaia_suggest implementation
    ├── scan.ts           ← gaia_scan_context implementation
    ├── tree.ts           ← gaia_my_tree implementation
    └── propose.ts        ← gaia_propose implementation
```

**Key design decisions:**
- The server reads pre-computed `graph/embeddings.json` and `graph/similarity.json` for semantic search. It never runs the embedding model itself — run `gaia embed` to refresh those files.
- Named skills are served from the in-memory index (`graph/named/index.json`), loaded once at startup with a module-level cache.
- All file paths use `fileURLToPath`/`dirname` (not `__dirname`) because the server is ESM.
