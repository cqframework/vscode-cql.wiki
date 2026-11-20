# Debugging the Extension

This page covers debugging the TypeScript side of vscode-cql: commands, tree views, the LSP
client, and the DAP client that powers the CQL debugger. For the Kotlin language server, see
[Debugging the Language Server](Debugging-the-Language-Server).

## Run the extension under the debugger

1. Open the `vscode-cql/` folder as a workspace in VS Code.
2. Run `npm install` once.
3. Open **Run and Debug** and choose **Run Extension**, then press **F5**.

This starts the `npm: watch` task (a TypeScript watch build), then opens a second VS Code
window, the **Extension Development Host**, with your working copy of the extension loaded and
all other extensions disabled. The host opens
`src/__test__/resources/simple-project`, a small CQL project.

To use your own CQL project instead, edit the first entry in `args` of the **Run Extension**
configuration in `.vscode/launch.json`, or use **File → Open Folder** in the development host.

> **Why F5 matters for the language server:** when the extension host is started under a
> debugger, the extension automatically launches the language server JVM with a JVM debug port
> open on 1044 and verbose logging. A plain VS Code window does not do this. See
> [Debugging the Language Server](Debugging-the-Language-Server).

## Set breakpoints

- Set breakpoints in the `.ts` files under `src/` in the window where you pressed F5. Source
  maps are enabled, so breakpoints bind to the TypeScript, not the compiled `dist/` output.
- The `watch` task rebuilds on save. After a change, reload the development host with
  **Developer: Reload Window** to pick it up.
- If a breakpoint shows as unbound (gray), the build is probably stale or `dist/` is not being
  produced. Check the `watch` task's terminal for compile errors.

### Good places to start

| Symptom | Look in |
| --- | --- |
| Extension doesn't activate | `src/extension.ts` |
| Language server doesn't start, or starts with the wrong JAR | `src/cql-language-server/languageServerStarter.ts`, `src/java-support/` |
| A command does nothing | `src/commands/` (Execute CQL, View ELM, Debug Test Case, logs) |
| CQL Explorer shows the wrong test cases | `src/cql-explorer/`, `src/model/` |
| The CQL debugger won't start or disconnects | `src/debug/` (the debug adapter factory asks the language server to start a session, then connects to the returned port) |

## Logs

The extension writes to its own output channel, separate from the language server's.

| Command (Command Palette) | Shows |
| --- | --- |
| **CQL: Show CQL Extension Logs** | The TypeScript client's log |
| **CQL: Show CQL Language Server Logs** | The language server's log file |
| **CQL: Show CQL Extension and Language Server Logs** | Both side by side |

The extension logs the exact `java` command line it uses to start the server, including the
JAR path. When the server runs the wrong version, that line is the first place to look.

To see the raw LSP (JSON-RPC) messages between the extension and the server, add this to your
`settings.json`:

```json
{
  "cql.trace.server": "verbose"
}
```

Valid values are `off`, `messages`, and `verbose`. The setting is not declared in the
extension's `package.json`, so it doesn't appear in the Settings UI; it is read by the
language client library. The trace appears in the extension's log channel. It covers LSP
only, not the DAP traffic used by the CQL debugger.

## Run the extension tests

The **Extension Tests** configuration in `.vscode/launch.json` runs the tests under the VS Code
test runner with a debugger attached, after compiling. From a terminal:

```sh
cd vscode-cql
npm run compile
npm test
```

To debug a single test, set a breakpoint in the test file and run **Extension Tests** from
**Run and Debug**.

On the first run, `npm test` downloads a copy of VS Code into `.vscode-test/`, so it needs
network access. On headless Linux (such as CI) it also needs a virtual display such as
`xvfb`. The test configuration in `.vscode-test.js` uses a hard-coded `/tmp` user-data
directory, which works on macOS and Linux but not on Windows as written.

The `npm: watch` and `npm: compile` pre-launch tasks come from the `watch` and `compile`
scripts in `package.json`. VS Code detects them automatically, so there is no matching entry
in `.vscode/tasks.json`.

## Common problems

| Problem | Likely cause |
| --- | --- |
| Breakpoints never hit | Debugging the wrong window. Breakpoints in `src/` are hit by code running in the Extension Development Host, not the window where the source is open. |
| Changes don't appear | The development host has the old build loaded. Reload it, and confirm `npm: watch` is running without errors. |
| Server features missing but the extension is active | The language server failed to start. Open the extension log and look at the `java` command line and any error that follows. |
| Old server behavior after rebuilding the language server | `mvn test` does not update the JAR the extension runs. Rebuild with `mvn package`, copy the JAR into `dist/java-support/jars/`, and restart. See the [Developer Guide](Developer-Guide). |
