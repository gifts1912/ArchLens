# Codebase Graph & Blast Radius · ArchLens

**Local codebase dependency graph, N-hop refactor blast radius analyzer, Tarjan SCC circular dependency & layer-violation audit, and PageRank onboarding tour across Cursor, Claude Code, Codex, DeepSeek Harness, VS Code, and Antigravity.**

ArchLens keeps codebase indexing and architectural analysis 100% on your machine using deterministic static analysis — zero cloud uploads, zero LLM token burn, and zero native C++ addons.

## Features

- **Polyglot Static Indexer**: Indexes TypeScript, JavaScript, Python, Go, and Rust modules, exported symbols, `tsconfig.json` `paths` aliases, HTTP routes, SQL/ORM tables, and test links.
- **N-Hop Refactor Blast Radius (`0..100`)**: Traces reverse caller/importer impact cones by hop distance, impacted HTTP routes & DB tables, covering test files, and untested high-fan-in hotspots.
- **Architecture Health Audit**: Runs Tarjan's strongly connected components (SCC) algorithm for circular dependency cycles, checks layer boundary rules (`ui -> db`, `core -> cli`), flags God modules, and detects dead unused exports.
- **5-Step Centrality Onboarding Tour**: Uses PageRank centrality to generate a guided walkthrough across entrypoints, routes, core engines, persistence, and tests.

## Commands

- **ArchLens: Open Dependency Graph & Blast Radius Studio** (`archlens.openStudio`)
- **ArchLens: Analyze Active File Blast Radius** (`archlens.blastActiveFile`)
- **ArchLens: Audit Workspace Architecture Health** (`archlens.auditWorkspace`)
- **ArchLens: Rate 5 Stars ⭐** (`archlens.rateExtension`)

## Privacy & Pricing

- 100% local static codebase analysis; your source code never leaves your machine.
- Free for your first 5 codebases, without sign-in. After that Pro is a one-time purchase: ¥19.9 lifetime in mainland China (WeChat Pay) or $5 lifetime elsewhere (card), both with a 7-day full refund.
- Documentation: https://zhiyuanv.com/archlens.html · Privacy Policy: https://zhiyuanv.com/software.html#archlens-privacy
- **Companion Tool — [NoteHandoff](https://zhiyuanv.com/notehandoff.html?from=archlens_vscode)**: Save architecture decisions & refactor notes into a local SQLite/Markdown second brain shared across VS Code, Cursor & Claude Code (`inkmap.noterecall-vscode`).
