# UAT Script: CQL Language Server + VS Code Extension

## Context

This script provides step-by-step manual UAT procedures for the CQL VS Code extension
(`vscode-cql`) and its backing language server (`cql-language-server`). It covers all
active user-facing features. Tests are grouped by feature area; each section lists
preconditions, steps, and pass/fail criteria.

---

## 1. Prerequisites

### 1.1 Environment Setup

- VS Code 1.90+ installed
- Java 17+ on PATH (required to run the language server JAR)
- This extension loaded in VS Code (either from VSIX or via F5 dev mode from `vscode-cql/`)

### 1.2 Test Workspace

Create or open a folder with the following structure:

```
my-cql-project/
├── input/
│   ├── cql/
│   │   ├── TestLib.cql           ← main library under test
│   │   └── HelperLib.cql         ← included helper library
│   └── tests/
│       ├── TestLib/
│       │   ├── patient-001/
│       │   │   └── TestLib-v0.1.000-IPPPass-BasicCase.json
│       │   └── patient-002/
│       │       └── TestLib-v0.1.000-IPPFail-ExcludedCase.json
│       └── config.json           ← (optional) test exclusions
```

**Sample `TestLib.cql`** (save as `input/cql/TestLib.cql`):

```cql
library TestLib version '0.1.000'

using FHIR version '4.0.1'

include FHIRHelpers version '4.0.1' called FHIRHelpers
include HelperLib version '1.0.000' called Helper

codesystem "SNOMED-CT": 'http://snomed.info/sct'
valueset "Encounter Types": 'http://example.com/valueset/encounter-types'

parameter "Measurement Period" Interval<DateTime>
  default Interval[@2023-01-01, @2023-12-31]

context Patient

define "Initial Population":
  exists "Qualifying Encounters"

define "Qualifying Encounters":
  [Encounter: "Encounter Types"] E
    where E.period overlaps "Measurement Period"

define "Patient Age":
  AgeInYears()

define function "IsAdult"(age Integer):
  age >= 18
```

**Sample `HelperLib.cql`** (save as `input/cql/HelperLib.cql`):

```cql
library HelperLib version '1.0.000'

using FHIR version '4.0.1'

define "Is Active Patient":
  Patient.active = true
```

---

## 2. Server Startup

### TC-001: Language Server Starts

**Steps:**

1. Open VS Code
2. Open the `my-cql-project` folder (File → Open Folder)
3. Open `input/cql/TestLib.cql`
4. Watch the status bar (bottom-right)

**Expected:**

- Status bar shows spinning `$(sync~spin) CQL` while server starts
- Within ~10 seconds, changes to `$(check) CQL` with "Server Ready" tooltip
- No error dialogs appear
- **FAIL** if status bar shows `$(error) CQL` or an error dialog appears

### TC-002: Server Log Accessible

> **Command Palette shortcut** (applies throughout this document):
> macOS: `Cmd+Shift+P` — Windows / Linux: `Ctrl+Shift+P`

**Steps:**

1. Open Command Palette
2. Run `Show CQL Language Server Logs`

**Expected:**

- A `.log` file opens in the editor with server startup output
- Log should contain no ERROR-level exceptions during startup
- **FAIL** if command is missing or log file cannot be opened

### TC-003: Client Log Accessible

**Steps:**

1. Open Command Palette
2. Run `CQL: Open Client Logs`

**Expected:**

- The VS Code client log file opens
- **FAIL** if command is missing or file not found

### TC-004: Open Both Logs at Once

**Steps:**

1. Open Command Palette
2. Run `Show CQL Extension and Language Server Logs`

**Expected:**

- Both server log AND client log open simultaneously, side by side (two editor columns)
- **FAIL** if only one opens, or they open in the same column

---

## 3. Syntax Highlighting

### TC-005: CQL Syntax Highlighting Applied

**Steps:**

1. Open `input/cql/TestLib.cql`
2. Visually inspect the file

**Expected:**

- Keywords (`library`, `using`, `include`, `define`, `context`, `parameter`, `function`) are highlighted
- String literals (`'0.1.000'`, `'http://...'`) have a distinct color
- Comments (`//` and `/* */`) are muted/greyed
- Identifiers in double-quotes (`"Initial Population"`) are highlighted
- Types (`Integer`, `DateTime`, `Interval`) are highlighted
- **FAIL** if entire file appears as plain text (no color)

### TC-006: Code Snippets Available

**Steps:**

1. Open a new `.cql` file
2. Type `define func` and wait for IntelliSense, OR press Ctrl+Space

**Expected:**

- Snippet suggestions appear for MostRecent function, IssuedWithin function, PerformedWithin function
- Selecting a snippet inserts template code with tab stops
- **FAIL** if no snippets appear

---

## 4. Diagnostics (Real-Time Error Reporting)

### TC-007: Clean File Has No Errors

**Steps:**

1. Open `TestLib.cql` (valid content from setup above)
2. Wait 1–2 seconds after file opens

**Expected:**

- No red/yellow squiggles in the file
- Problems panel (View → Problems) shows no CQL errors
- **FAIL** if there are unexpected errors on a valid file

### TC-008: Syntax Error Appears Immediately

**Steps:**

1. In `TestLib.cql`, add a deliberate syntax error on a new line:

   ```cql
   define "Broken":
     this is not valid cql syntax !!!
   ```

2. Wait ~300ms (debounce period)

**Expected:**

- Red squiggle appears under the invalid text
- Problems panel shows a CQL error with file name, line number, and message
- Error message is human-readable (e.g., "mismatched input")
- **FAIL** if no squiggle appears, or error line number is off by 1 or more

### TC-009: Undefined Reference Error

**Steps:**

1. In `TestLib.cql`, add:

   ```cql
   define "Bad Ref":
     "NonExistentExpression"
   ```

2. Wait for diagnostics

**Expected:**

- Error squiggle on `"NonExistentExpression"`
- Error message indicates undefined identifier
- **FAIL** if no error reported

### TC-010: Fixing Error Clears Squiggle

**Precondition:** TC-008 passed — TestLib.cql still contains the syntax error added in that test.

**Steps:**

1. Delete the invalid line added in TC-008
2. Wait ~300ms

**Expected:**

- Squiggle disappears
- Problems panel entry clears
- **FAIL** if stale error remains after fix

### TC-011: Closing File Clears Diagnostics

**Precondition:** TC-008 passed — TestLib.cql has at least one error squiggle visible.

**Steps:**

1. Close the editor tab for `TestLib.cql`

**Expected:**

- Problems panel entry for `TestLib.cql` disappears
- **FAIL** if errors remain after file is closed

---

## 5. Hover

### TC-012: Hover Over Expression Definition

**Steps:**

1. In `TestLib.cql`, hover over the word `Population` in `"Initial Population"`
   on the `define` line

**Expected:**

- A hover popup appears within ~1 second
- Shows the return type (e.g., `Boolean`)
- **FAIL** if no popup, or popup shows nothing

### TC-013: Hover Over Expression Reference

**Steps:**

1. In `TestLib.cql`, find the line:

   ```cql
   exists "Qualifying Encounters"
   ```

2. Hover over `"Qualifying Encounters"` (the reference, not the define)

**Expected:**

- Hover shows the type of `"Qualifying Encounters"` (e.g., `List<FHIR.Encounter>`)
- **FAIL** if no popup

### TC-014: Hover Over Function Call

**Steps:**

1. Hover over `AgeInYears()` in the `"Patient Age"` definition

**Expected:**

- Hover shows the return type of `AgeInYears` (e.g., `Integer`)
- **FAIL** if no popup

### TC-015: Hover Over Keyword/Whitespace Shows Nothing

**Steps:**

1. Hover over the `define` keyword on a blank line or over whitespace

**Expected:**

- No hover popup appears, or popup is empty/dismissed immediately
- **FAIL** if VS Code crashes or throws an error

---

## 6. Document Formatting

### TC-016: Format Document Reformats CQL

**Steps:**

1. Introduce inconsistent indentation in `TestLib.cql`, e.g.:

   ```cql
   define "Messy":
         exists   "Qualifying Encounters"
   ```

2. Right-click in the editor → **Format Document**
   (or Shift+Alt+F / Shift+Option+F)

**Expected:**

- File is reformatted to consistent CQL style
- Indentation normalized
- No data lost (same logical content)
- **FAIL** if formatting is not applied, or content is corrupted

### TC-017: Format with Syntax Errors Shows Error Message

**Steps:**

1. Add a deliberate syntax error to `TestLib.cql` (from TC-008)
2. Try to format: right-click → Format Document

**Expected:**

- An error notification appears: "Unable to format CQL due to syntax errors. Please fix the errors and try again."
- File is NOT modified
- **FAIL** if no error message, or if file content is corrupted

---

## 7. View ELM

### TC-018: View ELM as XML

**Steps:**

1. Open a valid `TestLib.cql` (no errors)
2. Right-click in the editor
3. Select **View ELM - XML**

**Expected:**

- A new editor tab opens with the ELM representation in XML format
- Tab is syntax-highlighted as XML
- Content contains `<library>` root element with `<statements>`, `<def>` elements
- **FAIL** if command is missing from menu, nothing opens, or content is empty

### TC-019: View ELM as JSON

**Steps:**

1. Right-click in a valid `TestLib.cql`
2. Select **View ELM - JSON**

**Expected:**

- A new editor tab opens with the ELM representation in JSON format
- Tab is syntax-highlighted as JSON
- Content is valid JSON with `"library"`, `"statements"` keys
- **FAIL** if command is missing, nothing opens, or content is not JSON

### TC-020: View ELM on File with Errors

**Steps:**

1. Add a syntax error to `TestLib.cql`
2. Right-click → **View ELM - XML**

**Expected:**

- Command either produces partial ELM or shows a user-facing error notification
- VS Code does NOT crash
- **FAIL** if the extension crashes or throws an unhandled exception

---

## 8. Execute CQL

### TC-021: Execute CQL Against Test Data

**Precondition:** Test case bundles are present in `input/tests/TestLib/`.
Each bundle is a FHIR Transaction bundle with patient data and a `MeasureReport`.

**Steps:**

1. Open `TestLib.cql`
2. Right-click in the editor
3. Select **Execute CQL**

**Expected:**

- Progress bar / notification appears indicating execution in progress
- After completion: file `input/tests/results/TestLib.txt` is created (or appended to)
- Results file contains evaluation output for each test case
- Each test case result shows expression values (e.g., `"Initial Population" = true`)
- Elapsed time appears in the output
- **FAIL** if no results file is created, or execution throws unhandled error

### TC-022: Execute CQL — Select Test Cases

**Steps:**

1. Right-click `TestLib.cql` → **Execute CQL - Select Test Cases**

**Expected:**

- A multi-select quick-pick dialog appears
- Each test case name is listed with optional description on second line
- Select 1 of the 2 test cases, press Enter
- Only the selected test case is executed
- Results file shows only results for the selected case
- **FAIL** if all test cases are executed despite selection, or dialog does not appear

### TC-023: Execute CQL Remembers Selection

**Precondition:** TC-022 passed — one test case was selected and executed in that session.

**Steps:**

1. Right-click `TestLib.cql` → **Execute CQL - Select Test Cases**

**Expected:**

- Quick-pick dialog opens with the previously-selected test case pre-checked
- **FAIL** if previous selection is lost

### TC-024: Execute CQL — Select Libraries

**Steps:**

1. Open Command Palette
2. Run **CQL: Execute CQL - Select Libraries**

**Expected:**

- A quick-pick dialog lists available CQL libraries in the workspace
- Select one or more libraries, press Enter
- Each selected library's test cases run sequentially
- Progress bar shows per-library progress
- **FAIL** if dialog does not appear or no libraries are listed

### TC-025: Execute CQL with Missing Test Data

**Steps:**

1. Create an empty test directory with no bundle JSON file inside:

   **macOS / Linux** — run in a terminal from the workspace root:

   ```sh
   mkdir -p input/tests/TestLib/empty-patient
   ```

   **Windows** — run in PowerShell from the workspace root:

   ```powershell
   New-Item -ItemType Directory -Path "input\tests\TestLib\empty-patient"
   ```

   Alternatively on any platform: create the folder via VS Code's Explorer panel
   (right-click `input/tests/TestLib` → New Folder → name it `empty-patient`).

2. Execute CQL

**Expected:**

- Execution completes without crashing
- Results file shows 0 test cases run or a graceful "no test data found" message
- **FAIL** if VS Code crashes or throws an unhandled exception

### TC-026: Execute CQL — Excluded Test Cases

**Precondition:** Create `input/tests/config.json`:

```json
{
  "excluded": [
    {
      "libraryName": "TestLib",
      "caseId": "patient-002",
      "reason": "Excluded for demo"
    }
  ]
}
```

**Steps:**

1. Execute CQL on `TestLib.cql`

**Expected:**

- Results file shows `patient-002` skipped with the exclusion reason
- `patient-001` is still executed normally
- **FAIL** if excluded test case is run anyway, or exclusion reason is not shown

---

## 9. View Call Graph

> **Note:** This feature is on the `feature/cql-call-graph` branch.
> Skip this section if testing the `master` branch.

### TC-027: View Call Graph

**Steps:**

1. Open a valid `TestLib.cql`
2. Right-click in the editor
3. Select **View Call Graph**

**Expected:**

- A new editor tab opens with plain-text call graph output
- Output starts with library name, model, context
- Shows `Includes:`, `Code Systems:`, `Valuesets:`, `Codes:` sections
- Shows a tree of `define` expressions and their callees
- Unused includes/valuesets/codes marked with `* Not Used Locally *`
- **FAIL** if command is missing, nothing opens, or content is empty

### TC-028: Call Graph Cross-Library References

**Precondition:** TC-027 passed — the call graph output tab is open.

**Steps:**

1. In the call graph output, find an expression that calls something from `HelperLib`

**Expected:**

- The callee is shown as `HelperLib.someExpression` (external ref format)
- External refs are listed after local refs in each node's children
- **FAIL** if cross-library callees are missing or cause errors

---

## 10. CQL Debugger

> **Note:** This feature is on the `feature/cql-debugger` branch (stacked on
> `feature/kotlin-migration`). Skip this section if testing `master`.

### TC-029: Debug Launch Configuration

**Precondition:** Create `.vscode/launch.json` in the test workspace:

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "type": "cql",
      "name": "Debug CQL",
      "request": "launch",
      "cqlFileUri": "${file}",
      "libraryName": "TestLib",
      "fhirVersion": "R4",
      "context": "Patient",
      "contextValue": "patient-001"
    }
  ]
}
```

**Steps:**

1. Open `TestLib.cql`
2. Click in the gutter to set a breakpoint on the `"Initial Population"` define line
3. Press F5 (or Run → Start Debugging → Debug CQL)

**Expected:**

- Debug session starts (debug toolbar appears)
- Execution pauses at the breakpoint
- Variables panel shows the value of `"Initial Population"` as a string (e.g., `true`)
- **FAIL** if session fails to start, or no breakpoint hit

### TC-030: Debug — Continue

**Precondition:** TC-029 passed — debug session is active and paused at a breakpoint.

**Steps:**

1. Press F5 (Continue)

**Expected:**

- Execution continues and either hits the next breakpoint or completes
- Debug session ends cleanly
- **FAIL** if session hangs or crashes

### TC-031: Debug — Step Next / Step In / Step Out

**Steps:**

1. Start a debug session and pause at a breakpoint
2. Press F10 (Next), F11 (Step In), Shift+F11 (Step Out) in sequence

**Expected:**

- Each of these acts as "Continue" (CQL has no sub-expression stepping)
- Execution advances to the next breakpoint or completes
- **FAIL** if VS Code throws an error or the debug adapter becomes unresponsive

### TC-032: Variables Panel Shows Expression Results

**Steps:**

1. Set breakpoints on multiple define lines
2. Start debug session and pause at each

**Expected:**

- Variables panel shows name and string representation of each evaluated expression:
  - Boolean: `true` / `false`
  - Integer: e.g., `42`
  - List: e.g., `[Encounter(id=abc), Encounter(id=def)]`
  - Resource: e.g., `Encounter(id=abc123)`
- **FAIL** if Variables panel is empty or shows raw Java object toString

---

## 11. Error Recovery

### TC-033: Server Restart After Error

**Steps:**

1. With `TestLib.cql` open and the server ready (`$(check) CQL`), find and kill
   the language server process:

   **macOS / Linux** — run in a terminal:

   ```sh
   # Find the PID (look for the cql-ls-service fat jar)
   pgrep -a java | grep cql-ls-service

   # Kill it
   kill <pid>
   ```

   **Windows** — run in PowerShell:

   ```powershell
   # Find the PID
   Get-Process java | Where-Object { $_.MainWindowTitle -eq "" } |
     Select-Object Id, CPU, @{n='cmd';e={(Get-WmiObject Win32_Process -Filter "ProcessId=$($_.Id)").CommandLine}} |
     Where-Object { $_.cmd -like "*cql-ls-service*" }

   # Kill it
   Stop-Process -Id <pid>
   ```

   > If multiple Java processes are running, check the CommandLine column to confirm
   > you have the right one before killing.

2. Observe VS Code behavior immediately after the process exits.

**Expected:**

- Status bar briefly shows `$(error) CQL`
- Server automatically restarts (up to 3 times)
- Status bar returns to `$(check) CQL` after restart
- A notification may appear offering "Show Logs"
- **FAIL** if VS Code itself becomes unstable, or server never recovers

### TC-034: Max Restart Exceeded Shows Permanent Error

**Steps:**

Repeat the kill sequence from TC-033 five times in quick succession (within 3 minutes
total). After each kill, wait for the status bar to return to `$(check) CQL` before
killing again — this confirms each restart cycle completes before the next crash.

1. Kill the server process using the platform-appropriate command from TC-033.
2. Wait for status bar to show `$(check) CQL` (server restarted).
3. Kill again. Repeat until you have killed it 5 times.

> The extension tracks crash count within a rolling 3-minute window. If restarts
> are too slow and the window expires between kills, the counter resets. Keep the
> kills reasonably close together (30–60 seconds apart is fine).

**Expected:**

- After the 5th crash, a persistent error dialog appears
- Dialog offers a "Show Logs" action
- Status bar shows permanent `$(error) CQL`
- CQL commands return errors gracefully (no silent failures)
- **FAIL** if extension becomes unresponsive or VS Code requires restart

---

## 12. Context Menu Availability

### TC-035: CQL Commands in Context Menu

**Steps:**

1. Open `TestLib.cql`
2. Wait for server to be ready (`$(check) CQL`)
3. Right-click in the editor

**Expected context menu entries:**

- Execute CQL
- Execute CQL - Select Test Cases
- View ELM - XML
- View ELM - JSON
- (View Call Graph — only on feature branch)
- **FAIL** if any of the above are missing when server is ready

### TC-036: CQL Commands NOT in Context Menu While Server Starting

**Steps:**

1. Close and reopen VS Code
2. Immediately open `TestLib.cql`
3. Right-click before status bar shows "Server Ready"

**Expected:**

- CQL commands are absent OR grayed out while server is starting
- Commands appear only after server is ready
- **FAIL** if commands appear before server is ready and result in errors when clicked

---

## 13. Non-CQL Files

### TC-037: Extension Does Not Interfere with Non-CQL Files

**Steps:**

1. Open a `.json`, `.xml`, or `.txt` file in the same workspace

**Expected:**

- No CQL-specific commands in context menu for those files
- No CQL diagnostics appear for those files
- Formatting uses the default formatter for those file types
- **FAIL** if CQL commands appear on non-CQL files or diagnostics fire incorrectly

---

## Pass/Fail Summary Template

| TC | Feature | Branch | Result | Notes |
|----|---------|--------|--------|-------|
| TC-001 | Server startup | master | | |
| TC-002 | Server log | master | | |
| TC-003 | Client log | master | | |
| TC-004 | Both logs | master | | |
| TC-005 | Syntax highlighting | master | | |
| TC-006 | Snippets | master | | |
| TC-007 | No errors on clean file | master | | |
| TC-008 | Syntax error squiggle | master | | |
| TC-009 | Undefined ref error | master | | |
| TC-010 | Fix clears squiggle | master | | |
| TC-011 | Close clears diagnostics | master | | |
| TC-012 | Hover over definition | master | | |
| TC-013 | Hover over reference | master | | |
| TC-014 | Hover over function call | master | | |
| TC-015 | Hover on whitespace: nothing | master | | |
| TC-016 | Format document | master | | |
| TC-017 | Format with errors: error msg | master | | |
| TC-018 | View ELM XML | master | | |
| TC-019 | View ELM JSON | master | | |
| TC-020 | View ELM on broken file | master | | |
| TC-021 | Execute CQL | master | | |
| TC-022 | Execute — select test cases | master | | |
| TC-023 | Execute — remembers selection | master | | |
| TC-024 | Execute — select libraries | master | | |
| TC-025 | Execute — missing test data | master | | |
| TC-026 | Execute — exclusions | master | | |
| TC-027 | Call graph | feature/cql-call-graph | | |
| TC-028 | Call graph cross-library | feature/cql-call-graph | | |
| TC-029 | Debug launch + breakpoint | feature/cql-debugger | | |
| TC-030 | Debug continue | feature/cql-debugger | | |
| TC-031 | Debug step controls | feature/cql-debugger | | |
| TC-032 | Debug variables panel | feature/cql-debugger | | |
| TC-033 | Server restart on error | master | | |
| TC-034 | Max restarts error dialog | master | | |
| TC-035 | Commands in context menu | master | | |
| TC-036 | Commands absent before ready | master | | |
| TC-037 | No interference on non-CQL | master | | |
