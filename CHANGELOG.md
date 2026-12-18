# Changelog

## Unreleased

## 0.1.6 (2026-12-17)

- Fixed: in VS Code, links in the panel (the website, buying, other tools) did nothing. They now open in your browser after VS Code asks once.

## 0.1.5 (2026-12-17)

- Fixed: the ArchLens panel did not open in newer DeepSeek Harness versions (0.3.0 and its previews).
- Inside Claude, ArchLens no longer sends any usage counts.
- Free for your first 5 codebases, without sign-in. Indexing, blast radius, audit and tour of the same codebase within two hours are one use; the built-in example never counts.
- Buying shows the WeChat Pay code at once, also inside Claude and Antigravity. Pro unlocks on payment; linking an email comes afterwards.

## 0.1.4 (2026-12-15)

- Domestic edition detection now selects Domestic (¥3.9 / month, WeChat Pay) whenever Chinese appears anywhere in the OS preferred language list (macOS `AppleLanguages`, Windows `User Profile\Languages` / `LocaleName`, Linux `LANGUAGE`), even when not the primary language, with `navigator.languages` fallback in client scripts.
- Replaced the paywall and account panel bundle link with NoteRecall cross-promotion (`https://www.zhiyuanv.com/noterecall.html`).

## 0.1.3 (2026-12-14)

- Pro is now a subscription: ¥3.9 / month in mainland China (WeChat Pay) or $19.9 / year elsewhere (card), with a 7-day free trial for first-time subscribers; cancel any time. The one-time purchase is no longer sold; earlier one-time purchases remain valid forever.
- The 7-day trial without an account is gone. The built-in demo results stay free, and the subscribe page can be closed.
- Refunds: full refund within 7 days of any charge.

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
