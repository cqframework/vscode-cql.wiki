# CQL Developer Guide

This guide covers build setup, architecture, branch workflow, and local integration
testing for contributors to the CQL VS Code extension and language server.

## Architecture Overview

The project is split into two sub-projects that communicate over stdio:

```text
vscode-cql (TypeScript VS Code extension)
       │  JSON-RPC / stdio (LSP)
       ▼
cql-language-server (fat JAR, Kotlin/JVM)
```

### vscode-cql

| File | Role |
| --- | --- |
| `src/extension.ts` | Extension entry point; activates LSP client and registers commands |
| `src/cql-service/javaServiceInstaller.ts` | Downloads the language server JAR from Maven Central |

The extension spawns the language server JAR as a child process and communicates with
it via JSON-RPC over stdio using the Language Server Protocol (LSP).

### cql-language-server

The language server is written in **Kotlin** with no dependency injection framework.
`Main.kt` manually wires the full object graph and launches the LSP listener over stdio.

**Entry point**

| File | Role |
| --- | --- |
| `ls/server/src/main/kotlin/.../service/Main.kt` | Wires all beans; launches LSP over stdio |

**Core services**

| Class | Role |
| --- | --- |
| `CqlLanguageServer` | LSP server root; connects client and dispatches to document/workspace services |
| `CqlTextDocumentService` | Handles hover, diagnostics, formatting, go-to-definition, symbols, references |
| `CqlWorkspaceService` | Dispatches `workspace/executeCommand` to registered `CommandContribution`s |
| `DiagnosticsService` | Pushes diagnostics to the client on document change events |

**Managers**

| Class | Role |
| --- | --- |
| `CqlCompilationManager` | Compiles CQL and caches ELM per source URI (invalidated on document change) |
| `CompilerOptionsManager` | Reads compiler options from workspace configuration |
| `IgContextManager` | Loads and caches FHIR IG context |
| `LibraryResolutionManager` | Resolves CQL library dependencies across workspace and NPM packages |

**Providers**

| Class | Role |
| --- | --- |
| `HoverProvider` | Hover markup for expressions and definitions |
| `FormattingProvider` | Document formatting |
| `DefinitionProvider` | Go-to-definition (F12) |
| `DocumentSymbolProvider` | Document symbols / outline (Ctrl+Shift+O) |
| `ReferencesProvider` | Find all references (Shift+F12) |
| `FederatedLibrarySourceProvider` | Unified library resolution: workspace → NPM → bundled FHIRHelpers |

**Commands**

| Class | Role |
| --- | --- |
| `ExecuteCqlCommandContribution` | Executes CQL; returns structured JSON results |
| `ViewElmCommandContribution` | Generates ELM (JSON, XML, or AST view) |
| `DebugCommandContribution` | Launches a DAP debug session for a CQL test case |
| `GetVersionInfoCommandContribution` | Returns language server and engine version info |

**Content services**

| Class | Role |
| --- | --- |
| `FederatedContentService` | Combines open-editor and on-disk content with a priority order |
| `ActiveContentService` | Tracks content of currently open editors |
| `FileContentService` | Reads CQL source from disk, honoring library resolution config |

## Build & Test Setup

### Prerequisites

- Java 11 or later
- Maven 3.8 or later
- Node.js 20 or later

### Language Server

```sh
cd cql-language-server

# Run all tests
mvn test

# Build fat JAR (skip tests)
mvn package -DskipTests

# Build and install to local Maven repo
mvn install -DskipTests
```

> **Note:** `mvn test` does NOT update the running JAR used by the extension. You must
> run `mvn package` or `mvn install` and then restart the extension to pick up changes.

### VS Code Extension

```sh
cd vscode-cql
npm install
npm run compile
```

## Extension Development Workflow

### Running the Extension in Dev Mode

1. Open `vscode-cql/` as a workspace in VS Code.
2. Press **F5** to launch the Extension Development Host with the extension loaded.
3. Open a CQL file in the dev host to trigger language server activation.

### Wiring a Locally-Built JAR

By default the extension downloads the JAR version specified in `package.json`. To test
against a locally built JAR:

1. Build and install the language server:

   ```sh
   cd cql-language-server
   mvn install -DskipTests
   ```

2. Update the version in `vscode-cql/package.json` to match the built JAR:

   ```json
   "javaDependencies": {
     "cql-language-server": {
       "version": "<your-local-version>"
     }
   }
   ```

3. Press **F5** in `vscode-cql/` to launch with the new JAR.

### End-to-End Verification

After launching the dev host:

- Open a `.cql` file — diagnostics and hover should work.
- Trigger **Execute CQL** and **View ELM** (JSON, XML, AST) via the Command Palette.
- Confirm go-to-definition (F12), document symbols (Ctrl+Shift+O), and find references (Shift+F12) resolve correctly.
- Open the CQL Explorer, select a test case, and run **Debug Test Case** to verify the DAP debug session launches.
- Run **Show CQL Extension and Language Server Logs** to confirm the language server started cleanly.

## Extension Packaging

The extension uses **esbuild** to bundle all TypeScript source into a single
`dist/extension.js` at build time. This replaces the previous approach of compiling with
`tsc` and shipping the full `node_modules/` tree.

### Why esbuild / Tree-Shaking

esbuild statically analyzes every `import`/`require()` reachable from `src/extension.ts`
and inlines only the code that is actually used. Exports that nothing imports — including
large swaths of transitive dependencies — are dropped entirely from the output. This is
called **tree-shaking**.

The practical effect: `node_modules/` does not need to be included in the VSIX at all,
because every dependency has already been baked into `dist/extension.js` at build time.
This drops the packaged extension from ~377 MB (plain `tsc` + `node_modules`) down to
approximately 1–2 MB.

### Build Scripts

| Script | Purpose |
| --- | --- |
| `npm run compile` | Dev build — fast, includes source maps, no minification |
| `npm run watch` | Incremental rebuild on every file change (use during F5 dev loop) |
| `npm run package:local` | Fat VSIX for internal distribution — see [Release Guide](Release-Guide) |

The underlying `esbuild.js` script accepts two flags that the npm scripts pass through:

- `--production` — enables minification and disables source maps
- `--watch` — enables incremental rebuild mode

`vscode:prepublish` (`node esbuild.js --production`) runs automatically when
`vsce package` or `vsce publish` is invoked — no manual step needed.

## Versioning Conventions

Both sub-projects use `semver`. The rules below affect every PR that bumps a version number.

### VSCode Extension

- **Even minor** (`0.2.x`, `0.4.x`) — release versions, published to the VS Code Marketplace
- **Odd minor** (`0.3.x`, `0.5.x`) — pre-release versions, published with `--pre-release`
- Prerelease version suffixes (e.g. `-alpha`) are not supported by the Marketplace

Development happens on pre-release versions. The patch component (`x`) is incremented on
each published pre-release. See the [Release Guide](Release-Guide) for the full publish workflow.

### CQL Language Server

- `master` always carries a `-SNAPSHOT` version (e.g. `4.10.0-SNAPSHOT`)
- Releases are point-in-time cuts from `master` — no release branches
- After a release cut, `master` is immediately bumped to the next SNAPSHOT

## Branching Strategy

This project uses **trunk-based branching**. `master` is the trunk — the single
long-lived branch. All work happens on short-lived branches that merge back to `master`
via pull requests. There is no `develop`, `release`, or `hotfix` tier.

- Always branch from `master`. Never commit directly to `master`.
- Branch naming:
  - `feature/<name>` for new features
  - `bugfix/<name>` for bug fixes
  - `hotfix/<name>` for hotfixes
  - `task/<name>` for non-feature changes: docs, CI/CD, version bumps, etc.
- Keep PRs small and focused on a single concern.
- Check your current branch before starting work:

  ```sh
  git branch --show-current
  ```

For release procedures, hotfix branching, and publishing steps, see the
[Release Guide](Release-Guide).
