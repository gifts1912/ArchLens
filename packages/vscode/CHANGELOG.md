# Changelog

## 0.1.2 (2026-12-12)

- Syntax errors name the file. Blast radius, layer checks, and dead exports match the December real-use test.

## 0.1.1 (2026-12-11)

- New store title "Codebase Graph & Blast Radius · ArchLens", with a description and search keywords picked by what people type in each store.
- Refreshed demo GIFs and social preview.

## 0.1.0 (2026-12-09)

- Initial release of **Codebase Graph & Blast · ArchLens** across VS Code, Open VSX, Cursor, Claude Code, Codex, DeepSeek Harness (`dsh-archlens`), Google Antigravity, and npm (`archlens-mcp`).
- Polyglot static codebase indexer for TypeScript, JavaScript, Python, Go, and Rust (`tsconfig.json` `paths`, exported symbols, HTTP routes, SQL/ORM tables, and test links).
- N-hop reverse blast radius engine (`0..100` Blast Risk Score, impacted routes/tables, covering tests, untested hotspots, and git-diff support).
- Deterministic architecture health engine using Tarjan SCC circular dependency detection, layer boundary rules, God-module coupling metrics, and dead export detection.
- PageRank centrality 5-step onboarding tour and interactive bilingual Studio UI.
