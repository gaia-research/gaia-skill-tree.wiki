# Contributing

Thanks for helping improve the Gaia skill graph.

This page is a **contributor quickstart**. Detailed policy, reviewer playbooks, and deep troubleshooting live here in the wiki.

---

## 1) Pick your workflow

### A) Submit discovered skills (recommended)

\`\`\`bash
gaia push
\`\`\`

Use this when proposing skills via \`registry-for-review/skill-batches/*.json\`. Maintainers will promote these into the modular registry.

### B) Update the canonical graph directly

1. Fork the repo.
2. Edit or add individual JSON files in \`registry/nodes/\`.
3. Validate:
   \`\`\`bash
   python3 scripts/validate.py
   \`\`\`
   Note: The validator now checks the \`registry/nodes/\` directory by default.
4. Open a PR. The pre-commit hooks will automatically handle \`gaia.json\` assembly and doc regeneration.

---

## 2) What files are source-of-truth?

- ✅ \`registry/nodes/**/*.json\` (**The ONLY source for skills**)
- ✅ \`registry-for-review/skill-batches/*.json\` (intake batches)
- ❌ **DO NOT** edit \`registry/gaia.json\` directly — it is now an auto-generated artifact.
- ❌ Do not hand-edit generated docs/graph projections produced by build pipelines.

---

## 3) Branch naming (copy/paste)

| Prefix | Use for | Scope |
|---|---|---|
| \`schema/...\` | schema + terminology changes | \`registry/schema/\` only |
| \`cli/...\` | CLI / package code | \`src/gaia_cli/\`, \`packages/\`, \`tests/\` |
| \`docs/...\` | markdown/docs content | \`docs/\`, \`*.md\` |
| \`design/...\` | website UI assets | \`docs/\` HTML/CSS/JS |
| \`review/gaia-push/...\` | intake PRs | \`registry-for-review/\` |
| \`review/meta/...\` | registry curation | \`registry/\` (excluding schema) |
| \`infra/...\` | CI/tooling/config | \`.github/\`, \`scripts/\`, config |
| \`dev/...\` | experiments | unrestricted |

Hard rule: any schema file change must come from a \`schema/...\` branch.

---

## 4) Naming + evidence minimums

... (rest of the file content remains largely similar, just ensured consistency with modular paths)
