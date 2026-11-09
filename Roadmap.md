# CQL Tooling — Roadmap

Last updated: 2026-11-09

## Current Release

| Component | Version | Released |
| --- | --- | --- |
| `vscode-cql` (VS Code extension) | v1.0.0 | 2026-11-07 |
| `cql-language-server` (Maven Central) | v5.0.0 | 2026-10-28 |

The 1.0.0 release promotes the features developed through the 0.9.x pre-releases to stable.
Both projects keep a detailed `CHANGELOG.md` in their repositories; this page only
summarizes direction. See the [Release Guide](Release-Guide) for how versions are cut.

## Repos

| Repo | Description |
| --- | --- |
| `cql-language-server` | Kotlin/Maven LSP server (diagnostics, hover, navigation, commands, DAP debugger) |
| `vscode-cql` | TypeScript VS Code extension (LSP client, CQL Explorer, DAP client) |

## Delivered

| Feature | Language server | Extension |
| --- | --- | --- |
| Kotlin migration, Spring Boot removed | v4.3.0 | v0.9.1 |
| CQL Explorer (libraries, test cases, results) | — | v0.9.2 |
| Single-module server, compilation cache, structured Execute CQL RPC and batch optimization | v4.5.0 | v0.9.3 |
| Library resolution (project, workspace, npm packages, bundled FHIRHelpers) | v4.6.0 | v0.9.4 |
| Code navigation: go to definition, document symbols, find all references | v4.6.0–v4.7.0 | v0.9.4 |
| CQL engine upgrade; CQL debugger (DAP) with Variables panel and AST view | v4.8.0+ | v0.9.5–v0.9.6 |
| Configuration editor, test case parameters, individual result files | — | v0.9.3–v0.9.6 |
| Debug Console with ad-hoc CQL evaluation and code completion, step-operand breakpoints | v5.0.0 | v1.0.0 |
| Upgrade to CQL engine 5.5.0 | v5.0.0 | v1.0.0 |
| Download progress and recovery for the language server JAR | — | v1.0.0 |

## Planned

These are directions, not commitments, and have no scheduled dates.

| Area | Description |
| --- | --- |
| Test case validation | Structural, reference, and patient-linkage checks on test case resources before execute or debug. Not part of 1.0.0. |
| Code completion | Language-server completion for CQL (the Debug Console already has expression completion). |
| Value set validation | Diagnostics for unresolved or invalid value set references. |
| Workspace-wide Find References | Extend Find All References across every project in the workspace. |
| Kotlin Multiplatform / JavaScript | Move the language server to the KMP CQL engine so the extension can run without Java. This is the 2026 team goal. |
| Open VSX | Publish the extension to the [Open VSX Registry](https://open-vsx.org/). |
| Release automation | Automate Marketplace and Maven Central publishing in CI/CD. |

## Next Versions

The next extension pre-release will be `v1.1.0` (odd minor), with the language server
moving to the next `-SNAPSHOT` minor. See the [Release Guide](Release-Guide#release-cycle).
