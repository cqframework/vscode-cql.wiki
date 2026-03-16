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

| Class | Role |
| --- | --- |
| `CqlLanguageServer` | LSP server root; wires document and workspace services |
| `CqlTextDocumentService` | Handles hover, diagnostics, formatting, go-to-definition, symbols, references |
| `CqlWorkspaceService` | Dispatches `workspace/executeCommand` (Execute CQL, View ELM, Call Graph) |
| `CqlCompilationManager` | Compiles CQL on each request (no caching) |

Plugin discovery uses `ServiceLoader`; the debug plugin (`plugin/debug/`) registers
`CqlLanguageServerPluginFactory` via `@AutoService`.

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
- Trigger **Execute CQL**, **View ELM**, and **View Call Graph** via the Command Palette.
- Confirm go-to-definition (F12) and document symbols (Ctrl+Shift+O) resolve correctly.

## Branching Strategy

This project uses **trunk-based branching**. `master` is the trunk — the single
long-lived branch. All work happens on short-lived branches that merge back to `master`
via pull request. There is no `develop`, `release`, or `hotfix` tier.

### Feature Branches

- Always branch from `master`. Never commit directly to `master`.
- Branch naming:
  - `feature/<name>` for new features
  - `bugfix/<name>` for bug fixes
- Keep PRs small and focused on a single concern. When a feature is large, split it into
  multiple focused PRs rather than one large PR — reviews are faster and easier to revert.
- Check your current branch before starting work:

  ```sh
  git branch --show-current
  ```

- When one feature depends on another that has not yet merged, stack branches:

  ```sh
  git checkout feature/first-feature
  git checkout -b feature/second-feature
  ```

  Rebase the stacked branch onto `master` after the base PR merges.

### Releases

Both sub-projects follow the same snapshot-based release flow:

- `master` always carries a `SNAPSHOT` version (e.g., `1.2.0-SNAPSHOT`).
- When the team decides to release, a build is cut from `master` and published at the
  release version (e.g., `1.1.0`) — to Maven Central for `cql-language-server`, to the
  VS Code Marketplace for `vscode-cql`.
- `master` is immediately bumped to the next minor SNAPSHOT (`1.2.0-SNAPSHOT`) in
  `pom.xml` / `package.json` respectively.
- There are no release branches — releases are point-in-time cuts from the trunk.
- Releases are unscheduled and at the discretion of the primary development team.

### Dev Sandbox

`dev-sandbox` is an ephemeral integration branch — outside the trunk-based flow — used
to combine multiple in-flight feature branches for shared experimentation before any of
them are merged.

#### Creating dev-sandbox

```sh
# In cql-language-server
cd cql-language-server
git checkout master && git pull origin master
git checkout -b dev-sandbox

# In vscode-cql
cd ../vscode-cql
git checkout master && git pull origin master
git checkout -b dev-sandbox
```

#### Merging a Feature Branch for Testing

```sh
git checkout dev-sandbox
git merge feature/<name>
```

Repeat for each feature branch you want to test together.

#### Resetting dev-sandbox Back to master

When you are done testing or want a clean slate:

```sh
git checkout dev-sandbox
git reset --hard master
```

`dev-sandbox` can be pushed to origin to share an in-progress integration environment
with other developers. Force-push is expected when resetting back to master:

```sh
git push --force origin dev-sandbox
```
