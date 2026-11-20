# Debugging the Language Server

This page covers debugging the CQL language server, a Kotlin application that the extension
starts as a JVM child process. The compiler, engine, and clinical-reasoning run inside this same
JVM, so the attach procedure here is also the foundation for debugging them.

## Run your own build of the server

The extension runs the JAR at
`vscode-cql/dist/java-support/jars/cql-ls-server-<version>.jar`, where `<version>` is
`javaDependencies.cql-language-server.version` in `vscode-cql/package.json`. It downloads from
Maven Central only if that file is missing. To debug your changes you must put your own build in
that location.

1. Build the server:

   ```sh
   cd cql-language-server
   mvn package -DskipTests
   ```

2. Copy it over the JAR the extension loads:

   ```sh
   cp ls/server/target/cql-ls-server-<version>.jar ../vscode-cql/dist/java-support/jars/
   ```

3. Make sure `<version>` matches `javaDependencies.cql-language-server.version` in
   `vscode-cql/package.json`. A `-SNAPSHOT` version cannot be downloaded, so the copied file
   must exist.

4. Start the extension with **F5** from `vscode-cql/` (see [Debugging the Extension](Debugging-the-Extension)).

> `mvn test` does **not** update the JAR the extension runs. Always `mvn package` and copy.

## Attach a JVM debugger

When the extension host runs under a debugger (F5), it starts the server with these JVM
options:

```text
-agentlib:jdwp=transport=dt_socket,server=y,suspend=n,address=1044,quiet=y
-Dlog.level=ALL
```

`suspend=n` means the server starts normally and waits for a debugger to attach. The port
is **only open when the extension host was started under a debugger**. A plain VS Code window
does not open it.

### IntelliJ IDEA

1. Open `cql-language-server` as a Maven project.
2. **Run → Edit Configurations → + → Remote JVM Debug**.
3. Set **Host** to `localhost` and **Port** to `1044`, with the default debugger mode
   (**Attach to remote JVM**).
4. Press F5 in `vscode-cql/`, open a CQL file so the server starts, then run the
   Remote JVM Debug configuration.

### VS Code (Java)

Add an attach configuration to a launch file in the language server workspace:

```json
{
  "type": "java",
  "name": "Attach to CQL LS",
  "request": "attach",
  "hostName": "localhost",
  "port": 1044
}
```

### Debugging server startup

`suspend=n` is too late to catch startup code such as `Main.kt`. For that, temporarily change
the line in `src/cql-language-server/languageServerStarter.ts` to the `suspend=y` form shown in
the comment next to it. The server then **waits for a debugger before running**, so the
extension will appear to hang until you attach. Revert the change afterward.

### Set the suspend policy to "thread"

By default most IDEs suspend **all threads** when a breakpoint hits. That freezes the LSP and
DAP threads too, and VS Code will time out or report the server as unresponsive. For
breakpoints you hit during a normal session, set the breakpoint's suspend policy to **Thread**
(IntelliJ: right-click the breakpoint → **Suspend: Thread**).

## Where to put breakpoints

| To investigate | Start in |
| --- | --- |
| A request is handled wrongly (hover, definition, symbols, references, formatting) | `CqlTextDocumentService` and the matching `*Provider` class |
| Diagnostics are wrong or missing | `DiagnosticsService`, `CqlCompilationManager` |
| A command misbehaves | `CqlWorkspaceService`, which dispatches to `*CommandContribution` classes (Execute CQL, View ELM, Debug) |
| A library can't be found | `FederatedLibrarySourceProvider`, `LibraryResolutionManager` |
| Compiler options aren't applied | `CompilerOptionsManager` |
| The CQL debugger: launch, breakpoints, stepping, variables, Debug Console | `CqlDebugServer` |
| The debugger's socket or session lifecycle | `DebugSession` |
| Engine pause/step behavior | `StreamingBreakpointHandler`, which implements the engine's `BreakpointHandler` interface. The engine calls its `onBeforeExpression(elm, state)` before every expression, and it parks the evaluation thread in `waitForResume()` when a CQL breakpoint or step hits |

All sources are under
`cql-language-server/ls/server/src/main/kotlin/org/opencds/cqf/cql/`.

### Combining CQL breakpoints with JVM breakpoints

This is the most useful technique for engine problems:

1. Attach the JVM debugger as above.
2. Set a JVM breakpoint at the top of `StreamingBreakpointHandler.onBeforeExpression` (suspend
   policy: Thread). The engine calls this before **every** expression, so make it conditional
   or it will fire thousands of times. Useful conditions:
   - `elm.getLocalId().equals("123")` for one ELM node (get the `localId` from **View ELM**
     with annotations enabled)
   - `elm.getClass().getSimpleName().equals("Retrieve")` for one kind of node
   - `state.getCurrentLibrary().getIdentifier().getId().equals("MyLibrary")` for one library
3. Run the CQL library and let it reach the node. The JVM debugger stops with the stack
   showing how the engine arrived at it.
4. **Step out** of `onBeforeExpression` to return to the engine code that called it, then
   **step into** the evaluation of that node to see what the engine does.

You can also use the CQL debugger and the JVM debugger together: set a CQL breakpoint in VS
Code on the expression you care about. When it hits, the engine thread is parked in
`StreamingBreakpointHandler.waitForResume()`, and a JVM breakpoint (or pausing the thread) there
shows the stack at that CQL node. The engine is waiting at that point, so to step into the
engine, resume from VS Code and use the conditional breakpoint above.

For stepping into `clinical_quality_language` or `clinical-reasoning` source instead of
decompiled classes, the server needs a local build of those projects. See the two pages for
those projects.

## Logs

The server logs to a file whose location the extension passes with `-DLOG_FILE`. Open it with
**CQL: Show CQL Language Server Logs**. Under F5 the level is set to `ALL`.

To raise the level outside F5, run the server yourself with `-Dlog.level=DEBUG`, or edit the
`logback.xml` bundled in `ls/server/src/main/resources/`.

> **Never print to stdout.** The server's stdout is the LSP channel. A stray `println` (or a
> misconfigured logger writing to stdout) corrupts the protocol and the connection fails or
> hangs. Use the logger, which writes to a file and to stderr.

## Debug with unit tests

Often the fastest way to debug the server is not to attach at all, but to write or run a unit
test.

```sh
cd cql-language-server

# Run everything
mvn test

# Run one test class
mvn test -Dtest=HoverProviderTest
```

The reactor has a single module (`ls/server`), so no `-pl` flag is needed.

- Tests instantiate classes directly. There is no dependency injection framework. See
  `HoverProviderTest` for the pattern.
- Test CQL fixtures live in
  `ls/server/src/test/resources/org/opencds/cqf/cql/ls/server/`, and `TestContentService`
  resolves libraries by name from there.
- Debug a test from your IDE by running it under the debugger. No attach is needed.
- DAP behavior has its own tests under
  `ls/server/src/test/kotlin/org/opencds/cqf/cql/debug/`.

## Gotchas

- **TrackBack is 1-indexed; LSP positions are 0-indexed.** Off-by-one errors in hover,
  definition, and diagnostics are usually this. Converting LSP to TrackBack is `line+1`,
  `char+1`. Converting a TrackBack range start to LSP is `line-1`, `char-1`; the end is
  `line-1`, `char`.
- **The compiled result is cached per source URI.** `CqlCompilationManager` drops the entry
  (and the entries of libraries that depend on it) when a document changes or a watched file
  changes. An IG context change is handled lazily: the entry is recompiled when its stored
  generation no longer matches the IG context's. A stale-looking result may be a cache entry
  that wasn't invalidated.
- **A debug session that hangs forever** when a client makes a request after the session has
  exited is the symptom of an old server build (before the socket-close fix, released in
  5.0.0). Check the server version.
