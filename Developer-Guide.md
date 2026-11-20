# CQL Developer Guide

This guide covers build setup, architecture, branch workflow, and local integration
testing for contributors to the CQL VS Code extension and language server.
For debugging the extension, language server, compiler/engine, and clinical-reasoning, see
[Debugging Overview](Debugging-Overview).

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
| `src/java-support/javaServiceInstaller.ts` | Downloads the language server JAR from Maven Central |
| `src/cql-language-server/` | LSP client setup and language server process startup |
| `src/java-support/` | JAR install and Java process launch helpers |
| `src/model/` | CQL project / IG layout detection, test config models |
| `src/commands/` | Command implementations (execute, view ELM, debug test case, logs) |
| `src/cql-explorer/` | CQL Explorer tree view and test case/resource operations |
| `src/debug/` | DAP client: debug adapter factory, AST tree view, step granularity toggle |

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
| `CqlCompilationManager` | Compiles CQL and caches ELM per source URI (invalidated on document change or when the npm/IG context changes) |
| `CompilerOptionsManager` | Reads compiler options from each project's `input/cql/cql-options.json` (cached per project root) |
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
| `VirtualSourceCommandContribution` | Serves source for libraries with no workspace file (e.g. `FHIRHelpers`) |

**Debugger (DAP)**

| Class | Role |
| --- | --- |
| `CqlDebugServer` | DAP endpoint: launch, breakpoints, stepping, variables, ad-hoc `evaluate`, and completions for the Debug Console |
| `DebugSession` | Owns the TCP socket the DAP client connects to; closes it after the session exits |
| `StreamingBreakpointHandler` | Engine hook that pauses evaluation and implements step in/over/out and CQL/AST granularity |

The extension's `CqlDebugAdapterDescriptorFactory` asks the language server to start a session
(`org.opencds.cqf.cql.debug.startDebugSession`) and connects to the returned port with
`DebugAdapterServer`.

**Content services**

| Class | Role |
| --- | --- |
| `FederatedContentService` | Combines open-editor and on-disk content with a priority order |
| `ActiveContentService` | Tracks content of currently open editors |
| `FileContentService` | Reads CQL source from disk, honoring library resolution config |

## Build & Test Setup

### Prerequisites

- Java 17 or later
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
> run `mvn package` and copy the JAR into `vscode-cql/dist/java-support/jars/`, then restart the extension to pick up changes.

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

The extension loads `vscode-cql/dist/java-support/jars/cql-ls-server-<version>.jar`, where
`<version>` is `javaDependencies.cql-language-server.version` in `package.json`. It downloads
the JAR from <https://repo1.maven.org/maven2/> only if that file isn't already in
`dist/java-support/jars/`. To test against a locally built JAR:

1. Build the language server:

   ```sh
   cd cql-language-server
   mvn package -DskipTests
   ```

2. Copy the JAR into the extension's JAR folder:

   ```sh
   cp ls/server/target/cql-ls-server-<version>.jar ../vscode-cql/dist/java-support/jars/
   ```

3. Make sure `javaDependencies.cql-language-server.version` in `vscode-cql/package.json`
   equals `<version>`. If you change it to a `-SNAPSHOT` version, the copied file must exist,
   because a SNAPSHOT can't be downloaded from Maven Central.

4. Press **F5** in `vscode-cql/`, or restart the Extension Development Host.

### End-to-End Verification

After launching the dev host:

- Open a `.cql` file — diagnostics and hover should work.
- Trigger **Execute CQL** via the Command Palette, and **View ELM** (JSON, XML, AST) via the editor right-click menu.
- Confirm go-to-definition (F12), document symbols (Ctrl+Shift+O), and find references (Shift+F12) resolve correctly.
- Open the CQL Explorer, select a test case, and run **Debug Test Case** (via the editor right-click menu or the CQL Explorer) to verify the DAP debug session launches.
- Run **Show CQL Extension and Language Server Logs** to confirm the language server started cleanly.

## Extension Packaging

The extension is compiled with `tsc`. The build scripts are:

| Script | Purpose |
| --- | --- |
| `npm run compile` | Compile TypeScript (`tsc -p ./`) |
| `npm run watch` | Incremental rebuild on every file change (`tsc -watch -p ./`); use during the F5 dev loop |
| `npm run package` | Cleans `dist` (`scripts/clean-dist.js`), then runs `vsce package --out build`. Builds the VSIX **without** the language server JAR, which is downloaded on first run |
| `npm run package:local` | Compile + `scripts/download-jar.js` + `vsce package` with `.vscodeignore.local`. A fat VSIX that bundles the JAR for internal distribution — see [Release Guide](Release-Guide) |
| `npm test` | Run the extension tests (`vscode-test`) |

`vscode:prepublish` (`npm run compile`) runs automatically when `vsce package` or
`vsce publish` is invoked — no manual step needed.

esbuild bundling is in progress on a feature branch and is not part of 1.0.0.

## Versioning Conventions

Both sub-projects use `semver`. The rules below affect every PR that bumps a version number.

### VSCode Extension

- **Even minor** (`1.0.x`, `1.2.x`) — release versions, published to the VS Code Marketplace
- **Odd minor** (`1.1.x`, `1.3.x`) — pre-release versions, published with `--pre-release`
- Prerelease version suffixes (e.g. `-alpha`) are not supported by the Marketplace

Development happens on pre-release versions. The patch component (`x`) is incremented on
each published pre-release. See the [Release Guide](Release-Guide) for the full publish workflow.

### CQL Language Server

- `master` always carries a `-SNAPSHOT` version (e.g. `5.1.0-SNAPSHOT`)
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
  - `task/<name>` for non-feature changes: docs, CI/CD, version bumps, etc.
- Keep PRs small and focused on a single concern.
- Check your current branch before starting work:

  ```sh
  git branch --show-current
  ```

For release procedures and publishing steps, see the
[Release Guide](Release-Guide).
