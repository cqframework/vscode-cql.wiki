# CQL Tooling — Branch Integration Roadmap - 2026/04/02

## Overview

Ten features are in various stages across two repos: `cql-language-server` and `vscode-cql`.
Two are released; five are complete and pending PR; three are planned.
The sequence below keeps conflicts minimal: later branches are rebased onto master after
each earlier PR merges.

## Repos

| Repo | Description |
|------|-------------|
| `cql-language-server` | Kotlin/Maven LSP server (diagnostics, hover, commands) |
| `vscode-cql` | TypeScript VS Code extension (LSP client, UI, DAP client) |

## PR Sequence

| # | Feature | `cql-language-server` branch | `vscode-cql` branch | Status | Notes |
|---|---------|------------------------------|---------------------|--------|-------|
| 1 | Kotlin migration | `feature/kotlin-migration` | version bump only | Released | Converts server Java → Kotlin, removes Spring Boot. No extension code changes — just a JAR version bump after publish. Released in 0.9.1 |
| 2 | CQL Explorer | no change | `feature/cql-explorer` | Released | Adds logical view of CQL project that groups cql, test cases, test results by library. Released in 0.9.2 |
| 3 | Module consolidation | `feature/single-module-consolidation` | version bump only | Complete — pending PR | 6 Maven modules → 1. Removes `core/`, `debug/server/`, `debug/service/`, `plugin/debug/`, `ls/service/`. Targets v4.5.0. |
| 4 | CQL compilation cache | `feature/cql-compilation-cache` | none | Planned | Caches compiled ELM per library; invalidates on file save using a reverse dependency index. Server-only. Prerequisite for #11 (Find All References). |
| 5 | Cross-directory library search | `feature/cross-directory-library-search` | none | Planned | Server-only: Execute CQL now discovers CQL libraries across all workspace directories via `FederatedContentService`. Target: 0.10.0 |
| 6 | Code navigation | `feature/code-navigation` | `feature/code-navigation` | Planned | Go-to-definition and document symbols. Extension adds `wordPattern` for quoted CQL identifiers. Target: 0.10.0 |
| 7 | Find All References | TBD | none | Planned | Builds on the reverse dependency index from #4. Finds all CQL references to a definition across the workspace. |
| 8 | CQL engine upgrade | `feature/cql-engine-upgrade` | none | Planned | Upgrades `clinical_quality_language` 4.2.0 → 4.5.0 and `cqf-fhir` 4.0.0 → 4.4.2. Enables trace-based debugging. Stacked on `feature/cql-debugger` (rebase needed to detach — see Rebase Strategy). Waiting on v4.7 release before merging debugger. |
| 9 | CQL debugger | `feature/cql-debugger` | `feature/cql-debugger` | Planned | DAP debugger for step-through CQL evaluation. Extension adds launch config, debug adapter factory, and debug command. Stacked on `feature/kotlin-migration` (merged — rebase needed). Will rebase onto `feature/cql-engine-upgrade` to include v4.7 engine improvements. |
| 10 | Execute CQL RPC refactor | `feature/execute-cql-rpc` | `feature/execute-cql-rpc` | Planned | Replaces CLI arg array with structured JSON request/response. Enables clean programmatic consumption. Design doc: `execute-cql-rpc-refactor.md`. Both repos need implementation. |
| 11 | Execute CQL optimization | `feature/execute-cql-optimization` | `feature/execute-cql-optimization` | Planned | Shared terminology repo + compile-once per batch. Eliminates redundant value set loading and library compilation. Stacked on `feature/execute-cql-rpc`. |

## Rebase Strategy

`feature/kotlin-migration` has merged to master. Stacked `cql-language-server` branches need
rebasing before their PRs open:

```sh
# from cql-language-server/
git rebase --onto master feature/kotlin-migration feature/cross-directory-library-search
git rebase --onto master feature/kotlin-migration feature/code-navigation
git rebase --onto master feature/kotlin-migration feature/cql-debugger
```

Before opening the engine upgrade PR (#8), detach it from `feature/cql-debugger`:

```sh
git rebase --onto master feature/cql-debugger feature/cql-engine-upgrade
```

After feature #8 merges, rebase `feature/cql-debugger` onto the updated master (now includes engine upgrade):

```sh
git rebase --onto master feature/kotlin-migration feature/cql-debugger
```

After feature #10 merges, `feature/execute-cql-optimization` can open a PR.

`vscode-cql` branches for features 5 and 6 are already based on master — no rebase needed.

Features 10 (`execute-cql-rpc`) and 11 (`execute-cql-optimization`) have no prior commits —
both start fresh from master.

## Known Conflict Areas

| File | Features | Notes |
|------|----------|-------|
| `cql-language-server/…/main.kt` | code-navigation, cql-debugger, execute-cql-rpc | Each wires a new command contribution; conflicts are single-line additions |
| `vscode-cql/package.json` | cql-debugger (DAP config), execute-cql-rpc (command ID update) | Non-overlapping sections; easy to resolve |

## Verification Checklist (per feature, after rebase)

**cql-language-server:**

- [ ] `mvn compile` — no errors
- [ ] `mvn test` — all tests pass
- [ ] `mvn package -DskipTests` — fat jar builds

**vscode-cql:**

- [ ] `npm run compile` — no errors
- [ ] Update `package.json` `javaDependencies.cql-language-server.version` to match built JAR
- [ ] Press F5 — smoke-test the feature end-to-end in the extension host
