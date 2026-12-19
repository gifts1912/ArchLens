---
name: blastgraph
description: Map codebase dependency graphs, compute N-hop refactor blast radius (affected callers, HTTP routes, DB tables, covering tests), audit Tarjan SCC circular dependencies and layer violations, and generate 5-step centrality onboarding tours.
---

# Codebase Graph & Blast Radius · BlastGraph

BlastGraph guides AI coding agents to analyze refactor impact and architectural boundaries systematically before editing shared modules.

## 1. Pre-Refactor Blast Radius Checklist

Before modifying a shared module, utility, or exported function:

1. **Trace Reverse Callers (N-Hop Impact Cone)**: Identify direct (hop 1) and transitive (hop 2+) dependents importing the target file or symbol.
2. **Identify Public Surface**: Check which HTTP routes, CLI commands, and SQL/ORM tables sit downstream of the change.
3. **Collect Covering Tests**: List every `*.test.*` / `*_test.*` file that exercises the target or affected callers, and flag high-fan-in modules with zero test coverage.

## 2. Architecture Health & Layer Discipline

- **Break Circular Dependencies**: Resolve strongly connected component (SCC) cycles (e.g. `service A <-> service B`) by extracting shared interfaces or core pure functions.
- **Enforce Layer Boundaries**: Keep `ui` from importing `db` or `cli` directly, keep `core` free of `ui`/`api`/`cli` imports, and keep `db` free of upward imports.
- **Avoid God Modules**: Split modules with excessive fan-in and fan-out instability into cohesive single-responsibility units.
- **Prune Dead Exports**: Remove or unexport symbols that have zero internal consumers outside API/CLI entrypoints.

## 3. Centrality-First Codebase Onboarding

When exploring an unfamiliar repository, read in 5 steps: Entrypoint -> HTTP/API Route -> Core Engine -> Persistence/DB -> Verification Tests.

## Documentation & Local Studio

Full documentation, polyglot static dependency graph indexer (TS/JS/Python/Go/Rust), and interactive Studio guides: https://zhiyuanv.com/archlens.html and https://github.com/gifts1912/codebase-architecture-code-graph-dependency-impact-analysis-archlens.
