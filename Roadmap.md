# CQL Tooling — Branch Integration Roadmap - 2026/04/02

## Overview

Twelve releases are planned across two repos: `cql-language-server` and `vscode-cql`.
Two are released; three are complete and pending PR; seven are planned.
`cql-language-server` publishes to Maven Central first; `vscode-cql` follows as a pre-release (`v0.9.X`).
The official stable release is `v0.10.0`.
The sequence below keeps conflicts minimal: later branches are rebased onto master after
each earlier PR merges.

## Repos

| Repo | Description |
|------|-------------|
| `cql-language-server` | Kotlin/Maven LSP server (diagnostics, hover, commands) |
| `vscode-cql` | TypeScript VS Code extension (LSP client, UI, DAP client) |

## PR Sequence

| # | Feature | `cql-language-server` branch | `vscode-cql` branch | LS version | Ext version | Status | Notes |
|---|---------|------------------------------|---------------------|-----------|------------|--------|-------|
| 1 | Kotlin migration | `feature/kotlin-migration` | version bump only | v4.3.0 | v0.9.1 | Released | Converts server Java → Kotlin, removes Spring Boot. No extension code changes — just a JAR version bump after publish. |
| 2 | CQL Explorer | no change | `feature/cql-explorer` | — | v0.9.2 | Released | Adds logical view of CQL project that groups cql, test cases, test results by library. |
| 2b | Explorer filtering bugfix | no change | `bugfix/explorer-filtering` | — | v0.9.3 | Complete — pending PR | Bugfix for CQL Explorer filtering behavior. Extension-only change. |
| 3 | Module consolidation | `feature/single-module-consolidation` | version bump only | v4.5.0 | v0.9.4 | Complete — pending PR | 6 Maven modules → 1. Removes `core/`, `debug/server/`, `debug/service/`, `plugin/debug/`, `ls/service/`. |
| 4 | CQL compilation cache | `feature/cql-compilation-cache` | none | v4.6.0 | v0.9.5 | Planned | Caches compiled ELM per library; invalidates on file save using a reverse dependency index. Server-only. Prerequisite for #9 (Find All References). |
| 5 | Execute CQL RPC refactor | `feature/execute-cql-rpc` | `feature/execute-cql-rpc` | v4.7.0 | v0.9.6 | Planned | Replaces CLI arg array with structured JSON request/response. Enables clean programmatic consumption. Design doc: `execute-cql-rpc-refactor.md`. Both repos need implementation. |
| 6 | Execute CQL optimization | `feature/execute-cql-optimization` | `feature/execute-cql-optimization` | v4.8.0 | v0.9.7 | Planned | Shared terminology repo + compile-once per batch. Eliminates redundant value set loading and library compilation. Stacked on `feature/execute-cql-rpc`. |
| 7 | Cross-directory library search | `feature/cross-directory-library-search` | none | v4.9.0 | v0.9.8 | Planned | Server-only: Execute CQL now discovers CQL libraries across all workspace directories via `FederatedContentService`. |
| 8 | Code navigation | `feature/code-navigation` | `feature/code-navigation` | v4.10.0 | v0.9.9 | Planned | Go-to-definition and document symbols. Extension adds `wordPattern` for quoted CQL identifiers. |
| 9 | Find All References | TBD | none | v4.11.0 | v0.9.10 | Planned | Builds on the reverse dependency index from #4. Finds all CQL references to a definition across the workspace. |
| 10 | CQL engine upgrade | `feature/cql-engine-upgrade` | none | v4.12.0 | v0.9.11 | Planned | Upgrades `clinical_quality_language` 4.2.0 → 4.5.0 and `cqf-fhir` 4.0.0 → 4.4.2. Enables trace-based debugging. Stacked on `feature/cql-debugger` (rebase needed to detach — see Developer Guide). Waiting on v4.7 release before merging debugger. |
| 11 | CQL debugger | `feature/cql-debugger` | `feature/cql-debugger` | v4.13.0 | v0.9.12 | Planned | DAP debugger for step-through CQL evaluation. Extension adds launch config, debug adapter factory, and debug command. Stacked on `feature/kotlin-migration` (merged — rebase needed). Will rebase onto `feature/cql-engine-upgrade` to include v4.7 engine improvements. |
| — | Official release | — | — | — | v0.10.0 | Planned | All pre-release features promoted to stable. |
