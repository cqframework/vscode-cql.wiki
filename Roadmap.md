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

| # | Feature | LS version | Ext version | Status | Notes |
|---|---------|-----------|------------|--------|-------|
| 1 | Kotlin migration | v4.3.0 | v0.9.1 | Released | Server only. Converts server Java → Kotlin, removes Spring Boot. |
| 2 | CQL Explorer | — | v0.9.2 | Released | Extension only. Adds logical view of CQL project that groups CQL, test cases, and test results by library. |
| 2b | Explorer filtering bugfix | — | v0.9.3 | Complete — pending PR | Extension only. Bugfix for CQL Explorer filtering behavior. |
| 3 | Module consolidation | v4.5.0 | v0.9.4 | Complete — pending PR | Server only. 6 Maven modules → 1. Removes `core/`, `debug/server/`, `debug/service/`, `plugin/debug/`, `ls/service/`. |
| | Release | v4.5.0 | v0.9.4 | | |
| 4 | CQL compilation cache | v4.6.0-SNAPSHOT | v0.9.5-SNAPSHOT | Planned | Server only. Caches compiled ELM per library; invalidates on file save using a reverse dependency index. Prerequisite for #9. |
| 5 | Execute CQL RPC refactor | v4.6.0-SNAPSHOT | v0.9.5-SNAPSHOT | Planned | Replaces CLI arg array with structured JSON request/response. Enables clean programmatic consumption. Design doc: `execute-cql-rpc-refactor.md`. |
| 6 | Execute CQL optimization | v4.6.0-SNAPSHOT | v0.9.5-SNAPSHOT | Planned | Shared terminology repo + compile-once per batch. Eliminates redundant value set loading and library compilation. Stacked on #5. |
| | Release | v4.6.0 | v0.9.5 | | |
| 7 | Cross-directory library search | v4.7.0-SNAPSHOT | v0.9.6-SNAPSHOT | Planned | Server only. Execute CQL now discovers CQL libraries across all workspace directories via `FederatedContentService`. |
| 8 | Code navigation | v4.7.0-SNAPSHOT | v0.9.6-SNAPSHOT | Planned | Go-to-definition and document symbols. Extension adds `wordPattern` for quoted CQL identifiers. |
| 9 | Find All References | v4.7.0-SNAPSHOT | v0.9.6-SNAPSHOT | Planned | Server only. Builds on the reverse dependency index from #4. Finds all CQL references to a definition across the workspace. |
| | Release | v4.7.0 | v0.9.6 | | |
| 10 | CQL engine upgrade | v4.8.0-SNAPSHOT | v0.9.7-SNAPSHOT | Planned | Server only. Upgrades `clinical_quality_language` 4.2.0 → 4.5.0 and `cqf-fhir` 4.0.0 → 4.7. Enables trace-based debugging. Waiting on v4.7 release. |
| 11 | CQL debugger | v4.8.0-SNAPSHOT | v0.9.7-SNAPSHOT | Planned | DAP debugger for step-through CQL evaluation. Extension adds launch config, debug adapter factory, and debug command. Stacked on #10. |
| — | Official release | — | v0.10.0 | Planned | All pre-release features promoted to stable. |
