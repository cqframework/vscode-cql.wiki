# CQL Developer Guide

> See also: [User Guide](User-Guide) · [UAT Script](UAT-Script) · [Troubleshooting](Troubleshooting)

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

By default the extension downloads the JAR version specified in `package.json` from Maven
Central (stable) or Sonatype Central snapshots (SNAPSHOT versions). The extension does
**not** read from the local Maven repository (`~/.m2`). Downloaded JARs are cached in the
extension's compiled output directory:

| OS | JAR cache path |
| --- | --- |
| macOS / Linux | `vscode-cql/dist/java-support/jars/` |
| Windows | `vscode-cql\dist\java-support\jars\` |

To test against a locally built JAR without publishing it:

1. Build the fat JAR:

   ```sh
   cd cql-language-server
   mvn package -DskipTests
   ```

   The shaded JAR is written to `ls/service/target/cql-ls-service-<version>.jar`.

2. Copy the JAR into the extension's JAR cache directory, keeping the same filename:

   ```sh
   # macOS / Linux
   cp ls/service/target/cql-ls-service-<version>.jar \
      ../vscode-cql/dist/java-support/jars/

   # Windows (PowerShell)
   Copy-Item ls\service\target\cql-ls-service-<version>.jar `
             ..\vscode-cql\dist\java-support\jars\
   ```

3. Update `vscode-cql/package.json` to match the version you built:

   ```json
   "javaDependencies": {
     "cql-language-server": {
       "version": "<your-local-version>"
     }
   }
   ```

4. Press **F5** in `vscode-cql/` to launch the Extension Development Host.

The extension checks whether the JAR already exists in the cache directory before
downloading. Because you placed it there manually, it skips the download and uses your
local build directly.

### Testing with a Published SNAPSHOT

The language server publishes SNAPSHOT builds to the Sonatype Central snapshots
repository after each merge to `master`. You can inspect available versions and
resolve the current timestamped artifact before wiring the extension to it.

**List all published SNAPSHOT versions:**

```sh
curl -s "https://central.sonatype.com/repository/maven-snapshots/org/opencds/cqf/cql/ls/cql-ls-service/maven-metadata.xml"
```

**Inspect the latest timestamped build for a specific SNAPSHOT version:**

```sh
curl -s "https://central.sonatype.com/repository/maven-snapshots/org/opencds/cqf/cql/ls/cql-ls-service/<version>-SNAPSHOT/maven-metadata.xml"
```

> On Windows, `curl` is available in PowerShell 7+, Windows Terminal, and Git Bash.
> It is NOT available in the legacy Command Prompt (`cmd.exe`) — use PowerShell or
> Git Bash to run these commands.

Replace `<version>` with the version you want (e.g. `4.3.0`). The response
contains a `<snapshotVersions>` block with the timestamped artifact value
(e.g. `4.3.0-20260317.123456-1`) that will be downloaded when the extension
activates.

To wire the extension to a SNAPSHOT, set
`javaDependencies.cql-language-server.version` in `vscode-cql/package.json` to
`<version>-SNAPSHOT` (e.g. `4.3.0-SNAPSHOT`) and press **F5**. The extension
resolves the latest timestamped build automatically on each activation — no
caching.

**How SNAPSHOTs are published:**

Every push to `master` triggers `.github/workflows/build.yml` in `cql-language-server/`.
The workflow:

1. Checks out the repo and sets up Temurin JDK 21 with Maven cache.
2. Configures Maven server credentials (`OSSRH_USERNAME` variable + `OSSRH_TOKEN` secret)
   for `server-id: central`.
3. Runs `./mvnw --batch-mode -no-transfer-progress --update-snapshots deploy -Ppackage`,
   which builds the fat JAR and uploads artifacts to Sonatype Central via
   `central-publishing-maven-plugin`. (On Windows, replace `./mvnw` with `mvnw.cmd`.)
4. `<autoPublish>true</autoPublish>` + `<waitUntil>published</waitUntil>` — the job blocks
   until the artifact is fully available in the snapshots repository.
5. Publishes JUnit test reports and uploads coverage to Codecov.

The result is that every merged PR produces a new timestamped SNAPSHOT build within minutes.

### End-to-End Verification

After launching the dev host:

- Open a `.cql` file — diagnostics and hover should work.
- Trigger **Execute CQL**, **View ELM**, and **View Call Graph** via the Command Palette.
- Confirm go-to-definition (F12) and document symbols (Windows/Linux: Ctrl+Shift+O,
  macOS: Cmd+Shift+O) resolve correctly.

For a complete structured walkthrough, see the [UAT Script](UAT-Script).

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

The two sub-projects use different versioning models but share the same trunk-based
release philosophy: no release branches, point-in-time cuts from `master`, unscheduled
at the discretion of the primary development team.

**`cql-language-server` (Maven)**

- `master` always carries a `SNAPSHOT` version (e.g., `4.3.0-SNAPSHOT`).
- Every push to `master` publishes a timestamped SNAPSHOT build automatically (see
  [How SNAPSHOTs are published](#testing-with-a-published-snapshot) above).
- To cut a stable release: set the version in `pom.xml` to the release version
  (e.g., `4.3.0`), run `./mvnw deploy -Ppackage` (Windows: `mvnw.cmd deploy -Ppackage`),
  then immediately bump to the next SNAPSHOT (`4.4.0-SNAPSHOT`).

**`vscode-cql` (VS Code Marketplace)**

- `master` carries a plain semver version (e.g., `0.7.13`) — no `-SNAPSHOT` suffix.
- Pre-release builds are published to the VS Code Marketplace using the `--pre-release`
  flag (`npm run publish:prerelease`). **The `--pre-release` flag is the only thing that
  determines the channel** — the Marketplace has no automatic detection based on version
  numbers. The odd/even minor convention (`0.7.x` pre-release, `0.8.x` stable) is a
  developer convention only, used to keep the two version tracks from colliding. You can
  publish a pre-release from any branch with any semver version.
- Version numbers are **globally unique across both channels** — you cannot publish the
  same version as both stable and pre-release (unlike Maven's SNAPSHOT model).
- Pre-release builds wire to the `<version>-SNAPSHOT` language server artifact; stable
  releases wire to a tagged LS release version.
- To publish a pre-release:

  ```sh
  vsce login cqframework
  npm run publish:prerelease
  ```

- To publish a stable release:
  1. Set `javaDependencies.cql-language-server.version` in `package.json` to the
     released LS version.
  2. Update `CHANGELOG.md`.
  3. `vsce login cqframework && npm run publish`
  4. Create a GitHub release tag `vX.X.X`.
  5. Bump `version` in `package.json` for the next dev cycle.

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
