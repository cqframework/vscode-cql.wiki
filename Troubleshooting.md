# Troubleshooting

Common failure scenarios and fixes for the CQL VS Code extension.

> See also: [User Guide](User-Guide) · [Developer Guide](Developer-Guide)

## Reading the Language Server Output Log

The CQL Language Server writes diagnostic output — startup messages, compilation errors,
and stack traces — to a dedicated VS Code output channel. Check this first for any issue.

**To open it:**

1. Open the Output panel: **View → Output** (macOS: `Cmd+Shift+U`, Windows/Linux: `Ctrl+Shift+U`).
2. Click the channel dropdown (top-right of the Output panel) and select
   **CQL Language Server**.

**What to look for:**

- On activation: confirms the JAR path and Java version being used.
- Compilation errors: CQL syntax or library resolution failures appear here before
  diagnostics show in the editor.
- Stack traces: Java exceptions from the language server are printed in full, including
  the root cause — often more informative than the VS Code notification.
- Silent failures: if a command (Execute CQL, View ELM, etc.) produces no output,
  the log usually explains why.

> **Tip:** If the channel does not appear in the dropdown, the extension has not yet
> activated. Open any `.cql` file to trigger activation, then check the channel again.

## JAR won't download / "version not found"

- Check that the version in `package.json` `javaDependencies` is published to Maven Central.
- For SNAPSHOTs: the Sonatype Central snapshot repo must have a build for that version;
  verify by running the curl command from the [Developer Guide](Developer-Guide#testing-with-a-published-snapshot).
- Clear the cached JAR: delete the local file at `~/.cql/` (Windows: `%USERPROFILE%\.cql\`)
  and reload VS Code.

## Extension activates but language server does not start

- Verify Java 21+ is on `PATH`: `java -version`
- Check the **CQL Language Server** output panel for stack traces.
- On macOS: if using asdf or similar version managers, ensure the shell VS Code launches
  inherits the version manager's PATH (add to `~/.zshenv` not `~/.zshrc`).
- On Linux: version managers that modify PATH via shell init (nvm, pyenv, sdkman) must
  be initialized in a login-shell config (`~/.profile` or `~/.bash_profile`), not only
  in `~/.bashrc`, so VS Code's process inherits the updated PATH.
- On Windows: most version managers (e.g. Jabba, Scoop, winget) install to the system
  or user PATH. If VS Code does not pick up a newly installed Java, restart VS Code
  after the PATH change — it does not inherit PATH changes made in an already-open session.

## Hover / diagnostics / go-to-definition not working

- Ensure the file is saved to disk (unsaved buffers may not compile).
- Check workspace trust: VS Code may have opened the folder as untrusted.
- Check the CQL Language Server output panel for compilation errors.
- Try **Developer: Reload Window** (`Cmd/Ctrl+Shift+P`).

## Execute CQL returns no results / empty output

- Verify test data is in `input/tests/<LibraryName>/<patient-folder>/` and files are
  named by resource type or resource ID.
- Check that the patient folder name matches the `Patient.id` in the FHIR resources.
- Mixed `Id only` + `Type and Id` file naming in the same folder is not supported —
  pick one convention consistently.

## SNAPSHOT version re-downloads on every activation

This is intentional: SNAPSHOT artifacts are not cached (the installer always re-resolves
the latest timestamped build). Pin to a stable release version to avoid this.

## Debugger won't launch ("No debug adapter found" or session never starts)

- Verify `.vscode/launch.json` has `"type": "cql"` and includes `"context": "Patient"`.
- Ensure the CQL file is saved before pressing F5.
- Check the Debug Console for error output from the DAP server.

## Debugger pauses but Variables panel is empty

This can happen if the breakpoint is on a line that the evaluator has not yet reached.
Try moving the breakpoint to a different `define` line.
