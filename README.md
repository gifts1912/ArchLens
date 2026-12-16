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

Install **Codebase Graph & Blast Radius · ArchLens** (`inkmap.archlens-vscode`) from the [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=inkmap.archlens-vscode) or [Open VSX](https://open-vsx.org/extension/inkmap/archlens-vscode).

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
- **Try before you subscribe**: the built-in example in the Studio runs without Pro and without signing in, so you see the full graph, blast radius, audit and tour first. Analyzing your own code needs Pro.
- **Pricing**: Pro subscription: ¥3.9 / month in mainland China (WeChat Pay) or $19.9 / year elsewhere (card), renewing automatically. New subscribers get a 7-day free trial after signing in and subscribing (nothing is charged until day 7); cancel any time and keep access to the end of the paid period. Earlier one-time purchases remain valid forever.

## Links

- Homepage: https://zhiyuanv.com/archlens.html
- Pricing & All Products: https://zhiyuanv.com/software.html#archlens
- Issues & Support: https://github.com/gifts1912/ArchLens/issues
- Privacy Policy: https://zhiyuanv.com/software.html#archlens-privacy

---

## More Local-First Tools by Zhiyuan Vision

- **[AI Notes, Memo & Second Brain · NoteRecall](https://www.zhiyuanv.com/en/noterecall.html?utm_source=github_crosspromo)** ([GitHub](https://github.com/gifts1912/NoteRecall)) — Native macOS, Windows & Linux desktop app + local `stdio` MCP server. Keep plain-text Markdown notes in `~/NoteRecall` and your own LLM API keys strictly in `~/.noterecall` (zero cloud upload, GDPR / UK-GDPR / PIPEDA / PDPA friendly), with confirm-before-filing capture, per-item TODO progress, and character-verified date-cited Q&A (`brew install --cask gifts1912/tap/noterecall`).
- **[Inkmap](https://www.zhiyuanv.com/en/inkmap.html?utm_source=github_crosspromo)** ([GitHub](https://github.com/gifts1912/InkMap)) — Two-way editable Markdown mind map, logic chart & Mermaid visual canvas.
- **[ClaimDiff](https://www.zhiyuanv.com/en/claimdiff.html?utm_source=github_crosspromo)** ([GitHub](https://github.com/gifts1912/ClaimDiff)) — Feature-grouped AI git diff verification & split-commit studio.
- **[WarmPass](https://www.zhiyuanv.com/en/warmpass.html?utm_source=github_crosspromo)** ([GitHub](https://github.com/gifts1912/WarmPass)) — Cross-agent (<1,500-token) live coding session handoff across Cursor, Claude Code, Codex & Antigravity.

