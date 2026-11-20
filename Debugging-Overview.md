# Debugging Overview

This guide helps you find and fix problems in the CQL tooling: the VS Code extension, the CQL
language server, and the two projects the language server is built on, `clinical_quality_language`
(the CQL compiler and engine) and `clinical-reasoning` (HAPI FHIR integration and repositories).

If you only want to debug your own CQL, you don't need most of this. Use the CQL debugger in
VS Code (breakpoints, the Variables panel, and the Debug Console) and **View ELM**. See the
[User Guide](User-Guide).

## How the pieces connect

```text
┌──────────────────────────────────────────────┐
│ VS Code extension host (Node.js)             │
│   vscode-cql  (TypeScript)                   │
└───────┬──────────────────────────┬───────────┘
        │ LSP over stdio           │ DAP over a local TCP socket
        ▼                          ▼
┌──────────────────────────────────────────────┐
│ CQL language server JVM (Kotlin, one JAR)    │
│   cql-language-server                        │
│   ├── clinical_quality_language  (library)   │
│   │     cql-to-elm compiler, ELM, CQL engine │
│   └── clinical-reasoning         (library)   │
│         HAPI FHIR, repositories, processors  │
└──────────────────────────────────────────────┘
```

The important points:

- There are **two processes**: the extension host (Node.js) and the language server (a JVM).
- `clinical_quality_language` and `clinical-reasoning` are **libraries inside the language
  server JVM**. They are not separate processes. To debug them you debug the language server
  and step into them.
- The language server talks to the extension over **stdio**. Anything written to stdout corrupts
  the protocol, so use logging, never `println`.
- The CQL debugger uses a second channel, a local TCP socket speaking the Debug Adapter
  Protocol (DAP). The extension's own debug UI and an AI agent (through
  [cql-mcp](Debugging-with-an-AI-Agent)) are both clients of that socket.

## Which debugger attaches to what

| You want to debug | Process | Debugger | Page |
| --- | --- | --- | --- |
| Commands, tree views, the LSP client, the DAP client | Extension host | VS Code (Run Extension, F5) | [Debugging the Extension](Debugging-the-Extension) |
| Hover, diagnostics, formatting, Execute CQL, the DAP server | Language server JVM | A JVM debugger attached on port 1044 (IntelliJ or VS Code) | [Debugging the Language Server](Debugging-the-Language-Server) |
| Compiler or engine behavior | Language server JVM | Same JVM attach, with a local build of the engine | [Debugging Clinical Quality Language](Debugging-Clinical-Quality-Language) |
| FHIR repository, terminology, `$evaluate` / `$apply` behavior | Language server JVM | Same JVM attach, with a local build of clinical-reasoning | [Debugging Clinical Reasoning](Debugging-Clinical-Reasoning) |
| Why a CQL expression gives a particular answer | Your CQL | The CQL debugger in VS Code | [User Guide](User-Guide) |
| Any of the above, driven by an AI agent | n/a | An MCP client with cql-mcp | [Debugging with an AI Agent](Debugging-with-an-AI-Agent) |

## Choose your tool

Start with the lightest tool that can answer your question.

| Question | Start with |
| --- | --- |
| Why does my CQL give this result? | The CQL debugger and Debug Console |
| What did the compiler produce for this expression? | **View ELM** (JSON, XML, or AST) |
| What does the extension or server say went wrong? | The logs: **CQL: Show CQL Extension and Language Server Logs** |
| Is the bug in the extension, the server, or the engine? | The process map above, then the matching page |
| I need to step through Kotlin or Java code | Attach a JVM debugger ([Debugging the Language Server](Debugging-the-Language-Server)) |
| I found a bug in the compiler, engine, or clinical-reasoning | Reproduce it as a failing unit test in the owning repository |

## The most useful two-debugger workflow

When something looks wrong in the engine, you often want both views at once:

1. Run a CQL library from VS Code with the CQL debugger and set a breakpoint on the CQL
   expression that misbehaves. This tells you *which expression* is wrong.
2. Attach a JVM debugger to the language server and set a breakpoint in the engine hook that
   pauses evaluation. When VS Code stops on your CQL breakpoint, the JVM stack is sitting
   at that CQL node, and you can step into the engine or clinical-reasoning with the problem
   already localized.

The setup for step 2 is on the [Debugging the Language Server](Debugging-the-Language-Server)
page.

## Repositories

| Project | Repository | Build tool |
| --- | --- | --- |
| VS Code extension | `cqframework/vscode-cql` | npm |
| CQL language server | `cqframework/cql-language-server` | Maven |
| Compiler and engine | `cqframework/clinical_quality_language` | Gradle |
| Clinical reasoning | `cqframework/clinical-reasoning` | Gradle |
| MCP server for agents | `cqframework/cql-mcp` | npm |

Build and branch workflow is covered in the [Developer Guide](Developer-Guide).
