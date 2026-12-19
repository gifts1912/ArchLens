# Codebase Graph & Blast Radius · ArchLens (`dsh-archlens`)

**If I change this function, what else is affected?** Pick a file in the DeepSeek Harness sidebar and ArchLens lists the callers, HTTP routes and database tables it reaches, and the tests to run afterwards.

![The code architecture graph in ArchLens: which modules depend on which, and what a change reaches](https://raw.githubusercontent.com/gifts1912/codebase-architecture-code-graph-dependency-impact-analysis-archlens/main/packages/harness/screenshots/04-impact-en.png)

To try it, choose “Try Demo” on the welcome strip. Your first 5 codebases are free, without sign-in.

## What it helps with

- **Before a change**: see the blast radius. Starting from a file or function, it lists who uses it, step by step, with a 0–100 risk score.
- **An unfamiliar codebase**: look at the architecture and dependency graph, then follow a 5-step tour from the entry point to the core modules.
- **Cleaning up architecture**: find circular dependencies, imports that cross layers (UI code reaching into the database), modules too much depends on, and exports no other file uses.
- **Working with an agent**: “Copy Agent Brief” gives your agent the result, so it knows the boundaries before it edits. You can also ask in the chat what a change would affect.

## Supported code

TypeScript, JavaScript, Python, Go and Rust, including `tsconfig` path aliases.

Everything runs on your computer: no source upload, no model tokens. It reads static references, so calls decided at run time (reflection, paths built from strings) are not seen.

## Install

```bash
dsh plugin --profile web add dsh-archlens
```

For the desktop app use `desktop` instead of `web`, then restart DeepSeek Harness.

After 5 codebases, Pro is a one-time $5 (¥19.9 in mainland China) with a 7-day full refund.

Homepage: https://zhiyuanv.com/archlens.html
