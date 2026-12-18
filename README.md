# Codebase Graph & Blast Radius · ArchLens

[![gifts1912/ArchLens MCP server](https://glama.ai/mcp/servers/gifts1912/ArchLens/badges/score.svg)](https://glama.ai/mcp/servers/gifts1912/ArchLens)

> **Local codebase dependency graph, N-hop refactor blast radius analyzer, Tarjan SCC circular dependency & layer-violation audit, and PageRank onboarding tour for TypeScript, JavaScript, Python, Go, and Rust — 100% locally.**

![ArchLens Demo](assets/demo-archlens-en.gif)

## Features

When AI coding agents refactor shared utilities or navigate unfamiliar repositories, three failures recur: missing transitive callers across modules, overlooking downstream HTTP routes, DB tables, and covering tests, and introducing circular dependencies or forbidden layer imports (`ui -> db`, `core -> cli`).

ArchLens runs 100% locally on Node.js >= 24 with zero cloud indexing or LLM token burn:

- **Polyglot Static Indexer (`archlens_index`)**: Parses TypeScript, JavaScript, Python, Go, and Rust imports/exports, resolves `tsconfig.json` `paths` aliases, and extracts HTTP routes, SQL/ORM tables, and `*.test.*` coverage links.
- **N-Hop Refactor Blast Radius (`archlens_blast_radius`)**: Computes reverse caller impact cones by hop distance for target files, exported symbols, or current git-diff paths, reporting affected routes, DB tables, covering tests, untested high-fan-in hotspots, and a `0..100` Blast Risk Score.
- **Architecture Health Audit (`archlens_audit_architecture`)**: Runs Tarjan's strongly connected components (SCC) algorithm for circular dependency cycles, checks layer boundary rules (`ui -> db`, `core -> cli`), flags God modules, and detects dead unused exports (an export no other file imports; a call inside the same file does not count, files of one Go package count as importing each other). Files that look malformed (unbalanced brackets) are named in the audit summary, because their imports and exports may be incomplete.
- **Centrality Onboarding Tour (`archlens_onboarding_tour`)**: Computes PageRank centrality to generate a 5-step guided tour across entrypoints, routes, core engines, persistence, and tests.
- **Local Visual Studio (`archlens_open`)**: Opens a `127.0.0.1` Studio with an interactive SVG Dependency & Cycle Graph, Blast Radius Cone Explorer, Architecture Audit tables, 1-click zero-setup demo (`?demo=1`), and `<archlens_brief>` copy for coding agents.

## Install

### DeepSeek Harness (`dsh`)

```bash
dsh plugin --profile web add dsh-archlens
```

### Claude Code / Codex / Cursor / Antigravity (CLI + MCP)

```bash
npx -y archlens-mcp@latest install --hosts claude-code
npx -y archlens-mcp@latest install --hosts codex
npx -y archlens-mcp@latest install --hosts cursor
npx -y archlens-mcp@latest install --hosts antigravity
```

### VS Code / Cursor / Windsurf / TRAE

Install **Codebase Graph & Blast Radius · ArchLens** (`inkmap.archlens-codebase-graph`) from the [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=inkmap.archlens-codebase-graph) or [Open VSX](https://open-vsx.org/extension/inkmap/archlens-codebase-graph).

### ChatGPT & OpenAI Codex (Universal Agent Plugin & GitHub Marketplace)

- **ChatGPT Web & Desktop (`chatgpt.com/plugins`)**: Download [`archlens-chatgpt-plugin.zip`](https://github.com/gifts1912/ArchLens/releases/latest/download/archlens-chatgpt-plugin.zip) and upload it via **Add → Upload plugin archive**.
- **Codex CLI & GitHub Marketplace**:

```bash
codex plugin marketplace add gifts1912/ArchLens
```

## Example

Index a polyglot repository, trace N-hop refactor blast radius for a shared engine file, audit circular dependencies, and launch the local Studio from the CLI:

```bash
npx -y archlens-mcp@latest index --repo .
npx -y archlens-mcp@latest blast --repo . --target src/core/pricing-engine.ts --hops 4
npx -y archlens-mcp@latest audit --repo .
npx -y archlens-mcp@latest tour --repo . --steps 5
npx -y archlens-mcp@latest serve --open
```

## Configuration

Add ArchLens directly to any MCP client (`mcp.json` / `.cursor/mcp.json` / `.mcp.json`):

```json
{
  "mcpServers": {
    "archlens": {
      "command": "npx",
      "args": ["-y", "archlens-mcp@latest", "mcp"]
    }
  }
}
```

Optional environment variables:

- `ARCHLENS_HOME`: Overrides local state directory (default `~/.archlens`).
- `ARCHLENS_LOCALE`: Forces the edition (`zh` or `en`): Studio language, price and payment method. Without it the edition follows your system language and time zone. Tool results returned to agents (MCP/CLI JSON `summary`, `reason`) are always English; the Studio renders them in Chinese for `zh`.
- `ARCHLENS_NO_BROWSER=1`: Disables auto-opening the browser when `archlens serve` starts.

## Pricing & Privacy

- **100% Local**: Zero cloud code uploads, zero LLM API calls, zero native C++ addons.
- **Free for your first 5 codebases**: no sign-in needed. Indexing, blast radius, audit and tour of the same codebase within two hours are one use. The built-in example in the Studio never counts and stays free.
- **Pro**: once the free uses are used up, new code needs Pro. ¥19.9 one-time lifetime in mainland China (WeChat Pay; the payment code is shown at once and Pro unlocks on payment) or $5 one-time lifetime elsewhere (card), both with a 7-day full refund. Earlier purchases remain valid forever.

## Links

- Homepage: https://zhiyuanv.com/archlens.html
- Pricing & All Products: https://zhiyuanv.com/software.html#archlens
- Issues & Support: https://github.com/gifts1912/ArchLens/issues
- Privacy Policy: https://zhiyuanv.com/software.html#archlens-privacy

## Companion Local-First Tools

- [**NoteHandoff**](https://zhiyuanv.com/notehandoff.html?from=archlens_readme) — Local AI notes, memo & second brain: save refactor plans & architecture decisions into `~/NoteHandoff` and query them with verbatim date-verified citations.
- [**ClaimDiff**](https://zhiyuanv.com/claimdiff.html?from=archlens_readme) — Verify AI coding claims against real `git diff` hunks before merging.
- [**WarmPass**](https://zhiyuanv.com/warmpass.html?from=archlens_readme) — Instant cross-agent session handoff across Cursor, Claude Code, Codex & VS Code.
