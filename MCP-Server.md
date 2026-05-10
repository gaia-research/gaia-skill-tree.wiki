# MCP Server

The Gaia MCP server connects the skill registry directly to AI coding tools — Claude Code, Cursor, VS Code, and any other MCP-compatible agent. Once connected, your agent can look up skills, get fusion recommendations, and propose new skills without leaving the editor.

---

## Quick Install

| Agent | Install command |
|---|---|
| Claude Code | `claude mcp add gaia -- npx @gaia-registry/mcp-server` |
| Any MCP client | Command: `npx`, args: `@gaia-registry/mcp-server` |

Set `GAIA_USER=your-github-username` in your environment. Optionally set `GITHUB_TOKEN` to enable PR tools.

---

## Manual Config

Add to your MCP client config (e.g. `~/.claude/claude_desktop_config.json`):

```json
{
  "mcpServers": {
    "gaia": {
      "command": "npx",
      "args": ["@gaia-registry/mcp-server"],
      "env": {
        "GAIA_USER": "your-github-username",
        "GITHUB_TOKEN": "your-github-token"
      }
    }
  }
}
```

### Build from source

```bash
cd packages/mcp
npm install
npm run build
node dist/index.js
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

Returns skill definition (name, type, level, description), prerequisites graph, named implementations, and semantically similar skills.

### `gaia_suggest`

Called with the current agent context. Returns extra or ultimate skills that are one or two prerequisites away from being unlocked, given the skills already demonstrated.

### `gaia_my_tree`

```
gaia_my_tree()
```

Returns the user's unlocked skills, pending combinations, and stats from `skill-trees/{username}.json`.

### `gaia_propose`

```
gaia_propose({
  type: "fusion",
  candidateResult: "knowledge-harvest",
  detectedSkills: ["web-scrape", "extract-entities", "embed-text"]
})
```

Opens a draft PR against the registry with the proposed skill or fusion.

---

## Resources

The MCP server also exposes two resources:

| URI | Description |
|---|---|
| `gaia://registry` | The full canonical graph (`registry/gaia.json`) |
| `gaia://tree/{username}` | A specific user's skill tree (`skill-trees/{username}.json`) |

---

## Architecture

The MCP server is a TypeScript ESM module (`packages/mcp/src/`):

```
packages/mcp/src/
├── index.ts              ← Entry point, MCP server setup
├── graph/
│   ├── loader.ts         ← Loads registry/gaia.json
│   ├── namedLoader.ts    ← Loads registry/named-skills.json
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
- The server reads pre-computed `registry/similarity.json` for semantic search. It never runs the embedding model itself.
- Named skills are served from the in-memory index (`registry/named-skills.json`), loaded once at startup.
- All file paths use `fileURLToPath`/`dirname` (not `__dirname`) because the server is ESM.

---

## Environment Variables

| Variable | Required | Description |
|---|---|---|
| `GAIA_USER` | Recommended | GitHub username; used by `gaia_my_tree` and PR tools |
| `GITHUB_TOKEN` | Optional | Enables `gaia_propose` to open PRs |
