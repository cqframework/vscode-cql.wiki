# Debugging with an AI Agent

An AI coding agent can run your CQL, inspect the compiled ELM, set breakpoints, step through
evaluation, and evaluate expressions, using the same debug endpoint as the VS Code CQL debugger.
This page covers how to set that up and how to get good results. It uses
[cql-mcp](https://github.com/cqframework/cql-mcp), a local MCP (Model Context Protocol) server
that drives the CQL language server.

This page is about debugging **CQL**. It does not cover using an agent to debug the Kotlin or
Java code of the language server, compiler, or engine.

## What the agent can do

| You want to know | The agent uses |
| --- | --- |
| What a library defines, and the compiled type of each expression | `cql_get_signatures` |
| What an included library exports | `cql_resolve_includes` |
| Whether an edit compiles | `cql_validate` (accepts in-memory content) |
| The result of every `define` for a patient | `cql_execute` |
| What the compiler produced, such as implicit conversions or the overload it chose | `cql_view_elm` (`json`, `xml`, or `ast`) |
| Why a particular value is null, or which branch ran | `cql_debug_start`, `cql_debug_set_breakpoints`, `cql_debug_continue`, `cql_debug_next` / `cql_debug_step_in` / `cql_debug_step_out`, `cql_debug_get_variables`, `cql_debug_evaluate`, then `cql_debug_stop` |
| Whether a measure's test cases pass, and what changed between runs | `cql_test_run_suite`, `cql_test_run_file`, `cql_test_list_runs`, `cql_test_diff` |
| Whether the server is ready and which JAR it is using | `cql_get_status` |

The full tool reference is in the
[cql-mcp README](https://github.com/cqframework/cql-mcp#tools-19-total).

## Set up

Requirements: Node.js 22 or later and a JDK 17 or later (found through `JAVA_HOME`, then
`PATH`).

Installation differs by client (Claude Code, Claude Desktop, VS Code with GitHub Copilot,
OpenCode, ChatGPT desktop), and the launch command changes once the package is published to
npm, so this page doesn't repeat it. Follow
[Install and configure](https://github.com/cqframework/cql-mcp#install-and-configure) in the
cql-mcp README.

For Claude Code, the pattern is to run the command from your CQL project directory:

```sh
cd /path/to/your-cql-project
claude mcp add cql-mcp -- <launch command from the README>
```

### Setup checklist

- **Point it at your CQL project.** The workspace is the server's working directory, or the
  value of `CQL_MCP_WORKSPACE`. Start the agent from the CQL project root (the folder that
  contains `ig.ini` and `input/cql/`). Starting from some other folder is the most common
  cause of a debug session that reports active and then drops with "DAP client not connected".
- **Use a current language server.** cql-mcp reuses the language server JAR from the
  vscode-cql extension if the versions match, and otherwise downloads one. Use 5.0.0 or later.
  Older servers have a bug where a request made after a debug session ends hangs forever.
  `cql_debug_start` warns when it detects a server older than 4.11, but the fix first
  shipped in 5.0.0, so don't rely on the warning alone. Check what is in use with `cql_get_status`.
- **Expect a slow first start.** The first run downloads the package and possibly the
  language server JAR. If your client reports a startup timeout, start it again or raise the
  timeout. `cql_get_status` shows download progress.
- **Use the standard project layout.** CQL files in `input/cql/` with an `ig.ini` at or above
  the project root. This is the only layout the tools understand without extra arguments.
- **Restricted networks.** Proxies, private Maven mirrors, and corporate TLS are supported. See
  [Restricted networks](https://github.com/cqframework/cql-mcp#restricted-networks) in the
  README.

### Give the agent the playbook

cql-mcp sends tool-selection guidance to the client automatically. For longer playbooks (the
scenario walk-throughs and debugging rules), install the `cql-mcp` skill:

- **Claude Code:** copy `skills/cql-mcp/` from the cql-mcp repository to `~/.claude/skills/`
  (all projects) or to your project's `.claude/skills/`.
- **Claude Desktop:** upload `cql-mcp-skill.zip` from the latest
  [GitHub release](https://github.com/cqframework/cql-mcp/releases).

If you have the vscode-cql, CQL, and FHIR skills available, they help with language and data
questions that the debugging tools don't answer by themselves.

## Get good results

Give the agent a concrete question and the evidence you have. These prompts work well:

| Situation | Prompt |
| --- | --- |
| A patient is in the wrong population | "Run `MyMeasure` for the test case `patient-123` and tell me which `define` first differs from what I expect: it should be in the Denominator but isn't." |
| An expression is unexpectedly null | "Debug `Qualifying Encounters` for `patient-123`. Set a breakpoint on it, step through, and tell me which value turns null and why." |
| A retrieve returns nothing | "For `patient-123`, evaluate the retrieve expression in `Qualifying Encounters` in the debugger and compare it to the resources in the test case." |
| You suspect an implicit conversion | "Show me the ELM AST for `Initial Population` and point out any implicit conversions or casts." |
| You changed the CQL | "Run the test suite, then diff against the previous run and explain which cases changed." |

Tips:

- **Name the library, the define, and the test case.** The less the agent has to search, the
  fewer wrong turns it takes.
- **Ask it to explain from evidence.** A good session shows the breakpoint hit, the variable
  values, and the expression it evaluated. If the answer has no evidence, ask for it.
- **A `passed` status is not a pass.** `cql_test_run_suite` reports a case as passed when it
  evaluated without errors, which is not a comparison with expected results. Ask the agent to
  compare the per-define values against your expected results explicitly.
- **Prefer static tools first.** `cql_validate`, `cql_get_signatures`, and `cql_view_elm` are
  cheaper and faster than a debug session, and often answer "why does this compile that way".
- **Large results are truncated.** `cql_execute`, `cql_view_elm`, and `cql_debug_get_variables`
  cap output at 50,000 characters by default. If a result says `truncated: true`, narrow the
  request or raise `maxChars`.

## Troubleshooting

| Symptom | Fix |
| --- | --- |
| Tools list is empty, or the server fails to start | Run the launch command by hand to see the error. Confirm Node.js 22+ and JDK 17+. |
| `cql_debug_start` returns, then the session drops | The agent was started outside the CQL project. Restart it from the project root, or set `CQL_MCP_WORKSPACE`. |
| `Could not load model information for model ...` | The file wasn't treated as part of an IG. Check that `ig.ini` is at or above the project root and the file is under `input/cql/`, or pass `rootDir` explicitly. |
| Debug requests hang | The language server is older than 5.0.0. Check with `cql_get_status` and set `CQL_LS_JAR_PATH` to a current JAR. |
| Startup timeout in the client | The first run is downloading. Retry, or raise the client's startup timeout. |
| The wrong language server runs | `cql_get_status` reports `jarSource`. Set `CQL_LS_JAR_PATH` to force a specific JAR. |
