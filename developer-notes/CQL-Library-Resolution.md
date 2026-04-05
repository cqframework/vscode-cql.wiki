# CQL Library Resolution

| | |
| --- | --- |
| **Created** | 2026-04-03 |
| `cql-language-server` | 4.5.0-SNAPSHOT |
| `vscode-cql` | 0.9.2 |
| `clinical_quality_language` (cql-bom) | 4.2.0 |
| `cql-to-elm` / `quick` | 3.29.0 |
| `clinical-reasoning` | 4.0.0 |

This document explains how the language server resolves `include` statements in CQL files —
which file or package is loaded, in what order, and what takes precedence.

## Overview

When the CQL compiler encounters `include "FHIRHelpers" version '4.0.1'`, it delegates
resolution to the `PriorityLibrarySourceLoader`. The loader iterates its registered providers
in order and returns the first non-null result. There are three provider layers:

```text
1. ContentServiceSourceProvider   ← local workspace .cql files   (highest priority)
2. FhirLibrarySourceProvider      ← bundled FHIRHelpers (classpath)
3. NpmLibrarySourceProvider       ← FHIR IG packages from ~/.fhir/packages
```

This ordering is established in `CqlCompilationManager.createLibraryManager()`.

## Layer 1 — Local Workspace Files

`ContentServiceSourceProvider` delegates to `FederatedContentService`, which in turn calls
`FileContentService.locate(root, identifier)`. The `root` parameter is the **directory of
the file being compiled**, not the workspace root.

Resolution within that directory:

1. **Exact match**: looks for `{root}/{LibraryName}-{version}.cql`, then `{root}/{LibraryName}.cql`
2. **`nearestMatch` fallback**: recursively walks subdirectories under `root` for any file
   whose name starts with `{LibraryName}` and ends with `.cql`, then picks the closest
   compatible version

If `locate()` returns **more than one URI** for the same library identifier, the language
server throws `IllegalStateException`. Having two `.cql` files with the same library name
in different subdirectories causes a compile error, not a silent pick.

## Layer 2 — Bundled FHIRHelpers

`FhirLibrarySourceProvider` loads via `Class.getResourceAsStream("/org/hl7/fhir/{id}-{version}.cql")`.
The `.cql` files live in the `quick` artifact (`info.cqframework:quick`), which is a
transitive dependency of `cql-to-elm`. The bundled versions are:

| Library | Versions available |
| --- | --- |
| `FHIRHelpers` | 1.0.2, 1.6, 1.8, 3.0.0, 3.0.1, 3.2.0, 4.0.0, **4.0.1** |

Only `FHIRHelpers` is bundled — no QICore, no other helpers. R4B (4.3.x) and R5 are **not**
included; those must come from an npm package or a local file.

## Layer 3 — FHIR IG Packages (`~/.fhir/packages`)

`NpmLibrarySourceProvider` provides CQL libraries that are distributed as part of a FHIR
Implementation Guide npm package. The loading chain:

```text
ig.ini (in project root, up to 2 levels above the .cql file)
  └─ IgContextManager.findIgContext()
       └─ IGContext.initializeFromIni()
            └─ NpmProcessor
                 └─ NpmPackageManager → resolves packages from ~/.fhir/packages/
                      ├─ NpmLibrarySourceProvider  → resolves `include` statements
                      └─ NpmModelInfoProvider       → resolves model info (QICore, FHIR types)
```

`IgContextManager` caches the parsed `NpmProcessor` per workspace root (keyed by the root
URI of the file being compiled). The cache is cleared when an `ig.ini` file changes on disk.

If no `ig.ini` is found within 2 parent directories of the file, the npm layer is skipped.

## Precedence Summary

| Source | Wins when… |
| --- | --- |
| Local `.cql` file | File found anywhere under the compiled file's directory tree |
| Bundled FHIRHelpers | No local file found; library is `FHIRHelpers` at a supported version |
| npm package | Neither of the above matched |

## Execute CQL — Separate Path

`CqlCommand` (the Execute CQL command) does **not** use `CqlCompilationManager`. It builds
its own `Engines` instance via `clinical-reasoning`. However, it **does** share the
`IgContextManager` cache — it calls `IgContextManager.getContext()` and passes the resulting
`NpmProcessor` to `EvaluationSettings`, so IG packages are still picked up the same way.

## Caching

Two independent caches affect library resolution:

- **`IgContextManager.cachedContext`** — `NpmProcessor` per workspace root. Cleared on
  `ig.ini` change. Shared between the compilation path and Execute CQL.
- **`CqlCompilationManager.compilationCache`** — compiled `CqlCompiler` per source URI.
  Cleared on file change (keystroke or disk event). Does **not** flush when `ig.ini` changes,
  so a package addition/removal requires touching a `.cql` file to trigger recompilation.
