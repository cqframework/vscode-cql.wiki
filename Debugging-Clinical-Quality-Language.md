# Debugging Clinical Quality Language

This page covers stepping into the CQL compiler (`cql-to-elm`) and engine from the language server,
using the `clinical_quality_language` project. Read
[Debugging the Language Server](Debugging-the-Language-Server) first for the JAR swap and the JVM
attach.

The project is Gradle Kotlin Multiplatform. Almost everything you will step into is in
`commonMain` source sets. Only the FHIR and HAPI layer (`engine-fhir/src/jvmMain`) and the
`ServiceLoader` hook for library source providers are JVM-specific. There are parallel `jsMain` and
`wasmJsMain` copies of some classes (for example `CqlTranslator`, `LibraryManager`), so an IDE
class search can show two hits. Use the `commonMain` or `jvmMain` one.

## Two phases, two sets of breakpoints

| Phase | Question it answers | Main classes |
| --- | --- | --- |
| **Compile** (CQL → ELM) | Why does this fail to compile? Which overload or conversion did the compiler choose? | `CqlCompiler`, `Cql2ElmVisitor`, `LibraryBuilder` |
| **Execute** (ELM → values) | Why does this expression produce this value? | `CqlEngine`, `EvaluationVisitor`, the `*Evaluator` classes |

Compile-time bugs never reach the engine's runtime hooks, so decide first which phase you are in.
If **View ELM** already shows the wrong thing, it is a compile problem. If View ELM looks right but
the result is wrong, it is an execution problem.

## Use a local build

The server's `pom.xml` pins the engine and compiler version in the `cql.version` property, which
imports the `org.cqframework:cql-bom`. To step into your own checkout:

1. In `clinical_quality_language/`, publish to your local Maven repository:

   ```sh
   ./gradlew publishToMavenLocal
   ```

   The build uses a JDK 17 toolchain. Versions come from git. On `main` you get the next minor as
   `X.Y.0-SNAPSHOT`. On any other branch or detached HEAD you get
   `X.Y.0-<branch>-<short-sha>-SNAPSHOT`, for example `5.4.0-fix-ambiguous-overload-605361d8a-SNAPSHOT`.
   **Use the exact version the build prints** ("Resolved project version"). Uncommitted changes
   don't change the version, but switching commits does, and the older artifact stays in `~/.m2`.

2. Set `cql.version` in `cql-language-server/pom.xml` to that version (the helper script
   `scripts/update_cql_version.py <version>` does this and also updates test goldens pinned to the
   CQL version). `~/.m2` is always searched, so no extra repository entry is needed.

3. Check that your build actually won:

   ```sh
   cd cql-language-server
   mvn dependency:tree | grep -i cqframework
   ```

   `cqf-fhir-cr` also depends on `org.cqframework` artifacts, and the server's BOM import should
   override them. Confirm every engine and compiler jar shows your version.

4. Build and copy the JAR as described in
   [Debugging the Language Server](Debugging-the-Language-Server), restart under F5, and attach.

> Kotlin Multiplatform publishes the JVM artifacts with a `-jvm` suffix, such as `engine-jvm` and
> `cql-to-elm-jvm`. The unsuffixed artifact (such as `engine`) is the common module that redirects
> to it. If you step into a class and the IDE shows decompiled code, attach the sources from your
> checkout.

If the bug also involves clinical-reasoning, see
[Debugging Clinical Reasoning](Debugging-Clinical-Reasoning) for how the two versions must line up.

## Debugging execution

### The central breakpoint

Every ELM expression is evaluated through one method, `EvaluationVisitor.visitExpression`
(`engine/.../execution/EvaluationVisitor.kt`). In order, it:

1. returns early for a hoisted expression,
2. marks the node visited for coverage,
3. calls `breakpointHandler.onBeforeExpression(elm, state)` (the language server's
   `StreamingBreakpointHandler` implements this),
4. dispatches to the per-node method through `BaseElmVisitor.visitExpression`, which lands in
   `visitAdd`, `visitAnd`, `visitRetrieve`, and so on,
5. calls `onAfterExpression`, and
6. wraps any exception in a `CqlException` with the source location and backtrace.

A breakpoint on the line after `super.visitExpression` returns gives you the node **and its
computed value** together. A breakpoint on the `onBeforeExpression` line gives you the node before
it is evaluated. Make either one **conditional**, or it fires for every node:

| To stop on | Condition (Java expression) |
| --- | --- |
| One ELM node | `elm.getLocalId().equals("123")` |
| One kind of node | `elm instanceof org.hl7.elm.r1.Retrieve` |
| One library | `state.getCurrentLibrary().getIdentifier().getId().equals("MyLibrary")` |
| One CQL line | `"12:3-12:20".equals(elm.getLocator())` (locator is `startLine:startChar-endLine:endChar`) |

Most per-node methods are short: they evaluate the operands with `visitExpression`, then call a
static evaluator function (for example `visitAdd` calls `AddEvaluator.add`). Complex nodes delegate
to `XEvaluator.internalEvaluate`.

### Getting `localId` and `locator`

`elm.localId` and `elm.locator` exist at runtime only if the library was compiled with the
`EnableAnnotations` and `EnableLocators` options. Both are compiler defaults, but a project's
`cql-options.json` can change them. Use **View ELM** to see the `localId` for the node you want. The
`r` attribute in the narrative annotations is the same `localId`. `localId` values count up from 0
per library.

### Things that behave differently under the debugger

- **Memoization and query optimization are turned off** whenever a breakpoint handler is attached
  (the CQL debugger attaches one). A bug that only appears with optimized queries or memoized
  functions may not reproduce under the CQL debugger.
- **`onBeforeExpression` does not fire for an `ExpressionDef` itself**, only for its body.
  `CqlEngine.evaluateExpression` calls `visitExpressionDef` directly. Use
  `onExpressionDefEntered` and `onExpressionDefEvaluated` for whole-define events.
- **Expression results are cached.** On a cache hit, `ExpressionDefEvaluator.internalEvaluate`
  returns without evaluating the body, so no per-node callbacks occur. A define that "wasn't
  evaluated again" usually hit this cache.

### Symptom → where to break (execution)

Classes are under `engine/src/commonMain/kotlin/org/opencds/cqf/cql/engine/` unless noted. The
evaluators are in `elm/executing/`.

| Symptom | Break in |
| --- | --- |
| Wrong value from a `define` | `EvaluationVisitor.visitExpressionDef`, `ExpressionDefEvaluator.internalEvaluate` (check the cache branch) |
| Wrong result of one operator | The operator's `visitX` in `EvaluationVisitor` or its evaluator, for example `AddEvaluator.add` |
| Unexpected null, or `and` / `or` / `=` surprises | `AndEvaluator`, `OrEvaluator`, `EqualEvaluator` (these implement three-valued logic) |
| A function call gives the wrong result or overload | `FunctionRefEvaluator.internalEvaluate`, `resolveOrCacheFunctionDef`, `pickFunctionDef`, `evaluateFunctionDef` |
| A define seems stale or not re-evaluated | The cache branch in `ExpressionDefEvaluator`, and `FunctionRefEvaluator.evaluateMemoized` |
| A retrieve returns nothing or the wrong data | `RetrieveEvaluator.internalEvaluate` (the `dataProvider.retrieve(...)` call), then `SearchParamFhirRetrieveProvider.retrieve` in `engine-fhir`. In the language server, retrieves are served by `RepositoryRetrieveProvider` in clinical-reasoning ([Debugging Clinical Reasoning](Debugging-Clinical-Reasoning)). |
| `Could not resolve path 'x' on ...` | `PropertyEvaluator.resolveProperty` |
| Wrong FHIR property or type mapping | `FhirModelResolver.toCqlValue`, `resolveType`, `getContextPath` (`engine-fhir`, JVM) |
| Value set membership is false or null | `InValueSetEvaluator.inValueSet`, `ValueSetRefEvaluator.toValueSet` / `internalEvaluate`, then the `TerminologyProvider` implementation |
| A code reference is wrong | `CodeRefEvaluator.toCode` |
| A parameter has the wrong value | `ParameterRefEvaluator.internalEvaluate`, `State.setParameters` |
| An error has the wrong location or backtrace | The exception wrapping at the end of `EvaluationVisitor.visitExpression`, `SourceLocator.fromNode`, `Backtrace.fromActivationFrames` |
| `library X loaded, but had errors` when evaluation starts | `CqlEngine.loadAndValidate`, then `LibraryManager.resolveLibrary` and `compileLibrary` |

`InValueSetEvaluator` returns `false`, not `null`, for a null code, although its doc comment says
the result is null. Check this first if a null code against a value set surprises you.

### Where things live at runtime

| Concern | Class |
| --- | --- |
| Engine entry | `CqlEngine.evaluate` (a DSL block form and an `EvaluationParams` form), then `evaluateExpressions` and `evaluateExpression` |
| Engine state, library stack, parameters, activation frames | `State` |
| Looking up defines, functions, value sets, codes, and parameters by name | `Libraries` |
| Expression and function caches | `Cache` |
| Data and terminology providers | `Environment.resolveDataProvider`, `registerDataProvider`; interfaces `DataProvider`, `RetrieveProvider`, `ModelResolver`, `TerminologyProvider` |
| The hook interface | `debug/BreakpointHandler`, `BreakpointAction` |

## Debugging compilation

### The compile pipeline

`CqlTranslator` is the public facade, and `CqlCompiler.run` does the work in phases:

1. Lex and parse (ANTLR). Syntax errors arrive through `CqlErrorListener.syntaxError`.
2. Preprocess (`CqlPreprocessor`) to collect library headers, definitions, and function headers.
3. Generate ELM with `Cql2ElmVisitor`, using `LibraryBuilder`.
4. Strip annotations, locators, and result types that weren't requested.

Sources are under `cql-to-elm/src/commonMain/kotlin/org/cqframework/cql/cql2elm/`.

> **The compiler may not run at all.** `LibraryManager` can use a pre-built ELM file sitting next to
> the CQL source instead of recompiling (unless the `enableCqlOnly` option is set). If your
> breakpoints in the compiler never fire for a library, check for a stale `.json` or `.xml` ELM
> file.

### Symptom → where to break (compile)

| Symptom | Break in |
| --- | --- |
| Any semantic or internal compile error | `CqlPreprocessorElmCommonVisitor.visit`, in its `catch` blocks. **This is the one place every visitor exception becomes a compile error**: the exception is converted to a `CqlSemanticException` or `CqlInternalException`, the node becomes `Null`, and the error is recorded. Then see `LibraryBuilder.recordParsingException`. Use a condition on the exception message. |
| Syntax error | `CqlErrorListener.syntaxError` (in `CqlCompiler`) |
| `Could not resolve call to operator X with signature Y` | `LibraryBuilder.resolveInvocation`, `resolveCall(callContext)`, `checkOperator`; `OperatorMap.resolveOperator`; `OperatorEntry` (`SignatureNode.resolve`); `CompiledLibrary.resolveCall` |
| The wrong overload was chosen | The same path, plus the scoring in `ConversionMap.getConversionScore` and `getTypePrecedenceScore` |
| An implicit conversion (`ToDecimal`, `ToList`, `As`, ...) appears in the ELM | `LibraryBuilder.convertExpression`, `findConversion`; `ConversionMap.findConversion`, `internalFindConversion` |
| Choice-type or profile compatibility (`Expected X, found Y`) | `ChoiceType.isCompatibleWith`, `ClassType.isCompatibleWith`, `LibraryBuilder.verifyType`, `ensureCompatible`, `enforceCompatible` |
| An identifier resolves to the wrong thing | `LibraryBuilder.resolveIdentifier`; `Cql2ElmVisitor.resolveMemberIdentifier` (via `visitMemberInvocation`) |
| A function call resolves wrongly | `Cql2ElmVisitor.visitFunction`, `resolveFunctionOrQualifiedFunction`; `LibraryBuilder.resolveFunction`; system functions are rewritten in `SystemFunctionResolver` |
| A retrieve compiles wrongly (codes, date property) | `Cql2ElmVisitor.visitRetrieve` |
| Query semantics | `Cql2ElmVisitor.visitQuery` |
| Include or library not found | `LibraryBuilder.addInclude`, `LibraryManager.compileLibrary` (`Could not load source for library ...`), then the library source providers |
| FHIR model info not found | `ModelManager.resolveModel`, `LibraryBuilder.getModel` |
| A warning you didn't expect | `LibraryBuilder.reportWarning` |

The main visitor `Cql2ElmVisitor` has one `visitX` method per CQL grammar rule (for example
`visitAdditionExpressionTerm`, `visitMembershipExpression`, `visitIfThenElseExpressionTerm`). To find
the right one, set a conditional breakpoint in `CqlPreprocessorElmCommonVisitor.visit` on the parse
tree node's text, then step into the matching `visitX`.

Operator and conversion tables are seeded by `SystemLibraryHelper.load` (the long list of system
operators). Subtype and compatibility rules are in `DataType`, `BaseDataType`, `ChoiceType`,
`ClassType`, `ListType`, `IntervalType`, `TupleType`, and `SimpleType` (in the `cql` module,
`org.hl7.cql.model`).

## Finding the node for a CQL line

- **At compile time** each ELM element carries `trackbacks` (`TrackBack`: library, start line and
  character, end line and character). Created in `CqlPreprocessorElmCommonVisitor.getTrackBack`
  and attached by `track`. Both line and character are **1-based**, and the end character is
  **inclusive**. LSP positions are 0-based, which is why the language server converts them (see
  [Debugging the Language Server](Debugging-the-Language-Server)).
- **At runtime** `trackbacks` aren't serialized. Use `elm.locator` (the string form
  `startLine:startChar-endLine:endChar`) and `elm.localId`.
- **Compiler options decide what is available:**

  | Option | Effect |
  | --- | --- |
  | `EnableAnnotations` | Keeps `localId` and the narrative (default on) |
  | `EnableLocators` | Keeps `locator` (default on) |
  | `EnableResultTypes` | Keeps result type names (default off) |
  | `EnableDetailedErrors` | Reports more errors, not only the root cause |

  The defaults are `EnableAnnotations`, `EnableLocators`, `DisableListDemotion`, and
  `DisableListPromotion`. The language server can override them through the project's
  `cql-options.json`, so check there if `localId` or `locator` is missing.

## Reproduce it as a test

Once you find the cause, reproduce it as a failing test in `clinical_quality_language` before
fixing it. Engine tests are under `engine/src/jvmTest/`; for example, `BreakpointHandlerTest` shows
how to attach a handler to the engine in a test. Compiler tests live under `cql-to-elm`. A failing
test in the owning repository is the handoff the maintainers need, and it is also the quickest way
to re-run your investigation without the whole VS Code setup.
