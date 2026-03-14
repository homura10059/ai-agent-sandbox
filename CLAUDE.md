# CLAUDE.md — AI Assistant Guide for ai-agent-sandbox

This file documents the repository structure, conventions, and workflows for AI assistants and developers working in this codebase.

## Project Overview

**ai-agent-sandbox** is a TypeScript pnpm monorepo. It currently contains one app:

- **`mcp-server-sample`** — A [Model Context Protocol (MCP)](https://modelcontextprotocol.io) server that exposes a `summarize_text` tool. When connected to Claude, it allows Claude to summarize arbitrary text using an extractive summarization algorithm.

The server communicates over **stdio** using the MCP protocol. It has no REST API, no database, and no persistent state.

## Repository Structure

```
ai-agent-sandbox/
├── CLAUDE.md                        # This file
├── README.md                        # Minimal project root readme
├── biome.json                       # Biome linter/formatter config (replaces ESLint + Prettier)
├── package.json                     # Root workspace config and scripts
├── pnpm-workspace.yaml              # pnpm workspace definition (apps/* included)
├── pnpm-lock.yaml                   # Lockfile — always commit this
├── .node-version                    # Specifies Node.js 23.5.0
└── apps/
    └── mcp-server-sample/
        ├── package.json             # App dependencies and scripts
        ├── tsconfig.json            # TypeScript config (strict, ESM, NodeNext)
        ├── README.md                # App-level documentation (Japanese)
        └── src/
            └── index.ts             # Single entry point — all server logic
```

Build output goes to `apps/mcp-server-sample/dist/` (git-ignored).

## Development Commands

Run these from the **repo root** unless specified otherwise.

### Root-level (runs across all workspace packages)

```bash
pnpm install          # Install all workspace dependencies
pnpm build            # Compile TypeScript in all packages
pnpm dev              # Run all packages in dev mode (tsx, no compile step)
pnpm lint             # Lint all packages with Biome
pnpm format           # Format all packages with Biome
pnpm clean            # Remove dist/ artifacts in all packages
```

### Per-package (from `apps/mcp-server-sample/` or using filter flag)

```bash
pnpm run dev          # Run directly via tsx (no build required — use during development)
pnpm run build        # Compile src/ → dist/ via tsc
pnpm run start        # Run compiled dist/index.js
```

Using the workspace filter from root:

```bash
pnpm -F mcp-server-sample dev
pnpm -F mcp-server-sample build
```

> **Note:** There are no tests yet. The `test` script is a placeholder that exits with an error.

## Architecture

### MCP Server Pattern

The app follows a two-class architecture:

```
TextSummarizer          — Pure business logic, no I/O
TextProcessingServer    — MCP server wrapper; registers tools, handles requests, manages lifecycle
```

**Data flow for a `summarize_text` call:**

```
Claude → MCP (stdio) → TextProcessingServer.CallToolRequestSchema handler
       → TextSummarizer.summarize(text, maxSentences)
       → splitIntoSentences → calculateWordFrequency → scoreSentence (per sentence)
       → top N sentences by score, restored to original order
       → MCP response → Claude
```

### Summarization Algorithm (TextSummarizer)

1. Split text on `.`, `!`, `?`
2. Calculate word frequency across the full text
3. Score each sentence using a weighted formula:
   - **50%** — sum of word frequencies in the sentence
   - **30%** — length score (favors sentences with 10–20 words)
   - **position multiplier** — 1.5× for first/last sentence, 1.2× for top/bottom 20%, 1.0× for middle
4. Select top N sentences and return them in original order

### Tool Schema

The MCP tool exposed is `summarize_text`:

| Parameter      | Type   | Required | Default | Constraints |
|----------------|--------|----------|---------|-------------|
| `text`         | string | yes      | —       | —           |
| `max_sentences`| number | no       | 3       | 1–10        |

## Code Conventions

### TypeScript

- **Strict mode enabled** — no implicit `any`, strict null checks, etc.
- **ES Modules** (`"type": "module"` in package.json) — always use explicit `.js` extensions in import paths, even when importing `.ts` files:
  ```ts
  import { Foo } from './foo.js'; // correct — NOT './foo' or './foo.ts'
  ```
- **Module resolution**: `NodeNext` — follow Node.js ESM resolution rules.
- **Target**: ES2020

### Naming

| Entity       | Convention  | Example                  |
|--------------|-------------|--------------------------|
| Classes      | PascalCase  | `TextSummarizer`         |
| Methods      | camelCase   | `scoreSentence()`        |
| Variables    | camelCase   | `wordFrequency`          |
| Files        | kebab-case  | `mcp-server-sample`      |
| MCP tools    | snake_case  | `summarize_text`         |

### Error Handling

- Use `McpError` with the `ErrorCode` enum from `@modelcontextprotocol/sdk/types.js` for MCP-level errors.
- For tool execution errors, return a response object with `isError: true` rather than throwing — this surfaces the error message to Claude gracefully.
- Log errors to **stderr** via `console.error()`. Never write to stdout — it is reserved for MCP protocol messages.

### Comments and Documentation

- Public methods should have JSDoc comments.
- Inline comments for non-obvious logic are welcome.
- The existing codebase uses Japanese for comments and documentation — match the language of the file you are editing, or use English if adding new files.

### General

- Keep classes focused: business logic in one class, MCP protocol handling in another.
- Validate inputs explicitly at the MCP handler boundary; trust internal method inputs.
- Clamp/sanitize numeric parameters at the entry point rather than deep in business logic.

## Linting and Formatting (Biome)

This project uses [Biome](https://biomejs.dev) instead of ESLint + Prettier.

**Configuration** (`biome.json`):

| Setting           | Value           |
|-------------------|-----------------|
| Indentation       | 2 spaces        |
| Line width        | 100 characters  |
| Quotes            | Double (`"`)    |
| Semicolons        | Always required |
| Trailing commas   | ES5 style       |
| Import sorting    | Enabled (auto)  |
| Recommended rules | Enabled         |

Run `pnpm format` to auto-fix formatting. Run `pnpm lint` to check for issues. Never configure `.eslintrc` or `.prettierrc` files — Biome handles both.

## Adding a New App to the Monorepo

1. Create a new directory under `apps/`, e.g., `apps/my-new-app/`
2. Add a `package.json` with `name`, `version`, and relevant scripts (`build`, `dev`, `lint`, `format`, `clean`)
3. Add a `tsconfig.json` — copy from `apps/mcp-server-sample/tsconfig.json` as a starting point
4. The workspace already picks up `apps/*` automatically (see `pnpm-workspace.yaml`)
5. Run `pnpm install` from the root to link the new package

## Key Files Reference

| File | Purpose |
|------|---------|
| `biome.json` | Linter and formatter configuration |
| `package.json` (root) | Workspace scripts; run these for cross-package operations |
| `apps/mcp-server-sample/src/index.ts` | All application logic — single source file |
| `apps/mcp-server-sample/tsconfig.json` | TypeScript compiler settings |
| `apps/mcp-server-sample/package.json` | App dependencies and per-package scripts |
| `.node-version` | Pins Node.js to 23.5.0 — use a version manager that respects this file |
| `pnpm-lock.yaml` | Always commit this; never delete or regenerate without cause |

## Toolchain Versions

| Tool       | Version  | Notes                                  |
|------------|----------|----------------------------------------|
| Node.js    | 23.5.0   | Specified in `.node-version`           |
| pnpm       | ≥10.10.0 | Use pnpm, not npm or yarn              |
| TypeScript | ^5.8.x   | Per `apps/mcp-server-sample/package.json` |
| Biome      | ^1.4.x   | Per root `package.json`                |

## What Does Not Exist Yet

- **Tests** — no test framework is set up; `test` scripts are placeholders
- **CI/CD** — no GitHub Actions or other pipeline configuration
- **Docker** — no Dockerfile or container setup
- **Environment variables** — no `.env` files; the server takes no runtime configuration
