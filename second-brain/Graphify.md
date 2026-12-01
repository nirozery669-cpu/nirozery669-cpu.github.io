---
type: tool
tags: [claude-code, skill, knowledge-graph]
created: 2026-12-01
updated: 2026-12-01
repo: https://github.com/Graphify-Labs/graphify
version: d249de3
license: Apache-2.0
summary: Maps a codebase into a queryable knowledge graph, so you query it instead of grepping
---
# Graphify
`/graphify` maps the project (code via tree-sitter locally; docs, PDFs and images go through the model) into a graph you can query.
**Requires the CLI** (Python 3.11+):
```
uv tool install graphifyy    # or: pipx install graphifyy
graphify install
```
**Downloaded:** `.claude/skills/graphify`
Part of [[Claude Plugins MOC]].
