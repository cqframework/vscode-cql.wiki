# CQL Tooling — Branch Integration Roadmap - 2026/03/19

## Overview

Five features are ready (or nearly ready) to land across two repos:
`cql-language-server` and `vscode-cql`. Each feature is a focused PR pair.
The sequence below keeps conflicts minimal: later branches are rebased onto
master after each earlier PR merges.

## Repos

| Repo | Description |
|------|-------------|
| `cql-language-server` | Java/Kotlin LSP server (diagnostics, hover, commands) |
| `vscode-cql` | TypeScript VS Code extension (LSP client, UI, DAP client) |

## PR Sequence

| # | Feature | `cql-language-server` branch | `vscode-cql` branch | Notes |
|---|---------|------------------------------|---------------------|-------|
| 1 | Kotlin migration | `feature/kotlin-migration` | version bump only | Converts server Java → Kotlin, removes Spring Boot. No extension code changes — just a JAR version bump after publish. Released in 0.9.1 |
| 2 | CQL Explorer | no change | `feature/cql-explorer` | Adds logical view of CQL project that groups cql, test cases, test results by library.  Released in 0.9.2 |
| 3 | Cross-directory library search | `feature/cross-directory-library-search` | none | Server-only: Execute CQL now discovers CQL libraries across all workspace directories, not just the active file's directory. |
| 4 | Code navigation | `feature/code-navigation` | `feature/code-navigation` | Go-to-definition and document symbols. Extension adds `wordPattern` for quoted CQL identifiers. |
| 5 | CQL debugger | `feature/cql-debugger` | `feature/cql-debugger` | DAP debugger for step-through CQL evaluation. Extension adds launch config, debug adapter factory, and debug command. |
| 6 | Execute CQL RPC refactor | `feature/execute-cql-rpc` | `feature/execute-cql-rpc` | Replaces CLI arg array with structured JSON request/response. Enables clean programmatic consumption. Both repos need implementation. |

## Rebase Strategy

`cql-language-server` branches 2–4 are stacked on `feature/kotlin-migration`.
After PR #1 merges, each is rebased before its own PR is opened:

```sh
# from cql-language-server/
git rebase --onto master feature/kotlin-migration feature/cross-directory-library-search
git rebase --onto master feature/kotlin-migration feature/code-navigation
git rebase --onto master feature/kotlin-migration feature/cql-debugger
```

`vscode-cql` branches for features 3 and 4 are already based on master — no rebase needed.

Feature 5 (`execute-cql-rpc`) has no prior commits in either repo — both branches start
fresh from master after PR #1 lands.

## Known Conflict Areas

| File | Features | Notes |
|------|----------|-------|
| `cql-language-server/…/main.kt` | code-navigation, cql-debugger, execute-cql-rpc | Each wires a new command contribution; conflicts are single-line additions |
| `vscode-cql/package.json` | kotlin-migration (version bump), cql-debugger (DAP config) | Easy to resolve; non-overlapping sections |

## Verification Checklist (per feature, after rebase)

**cql-language-server:**

- [ ] `mvn compile` — no errors
- [ ] `mvn test` — all tests pass
- [ ] `mvn package -DskipTests` — fat jar builds

**vscode-cql:**

- [ ] `npm run compile` — no errors
- [ ] Update `package.json` `javaDependencies.cql-language-server.version` to match built JAR
- [ ] Press F5 — smoke-test the feature end-to-end in the extension host
