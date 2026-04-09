# CQL Test Case Parameters

| | |
| --- | --- |
| **Created** | 2026-04-08 |
| `cql-language-server` | 4.5.0-SNAPSHOT |
| `vscode-cql` | 0.9.4 |
| `clinical_quality_language` (cql-bom) | 4.1.0 (resolved via `cqf-fhir-cr` 4.0.0 BOM) |
| `clinical-reasoning` | 4.0.0 |

This document explains the end-to-end architecture for CQL runtime parameter support —
from user configuration in `input/tests/config.json` through the LSP wire protocol to
the CQL engine call on the server side.

## Overview

CQL libraries can declare parameters that callers must supply at evaluation time:

```cql
parameter "Measurement Period" Interval<DateTime>
```

The extension supports a three-tier configuration system. Parameters are defined in
`input/tests/config.json` alongside test case exclusions. The merge order is:

```text
global → library → testCase   (highest priority wins, last-write-wins by name)
```

## File Locations

| Concern | Path |
| --- | --- |
| TypeScript types | `vscode-cql/src/model/parameters.ts` |
| Merge / resolve logic | `vscode-cql/src/helpers/parametersHelper.ts` |
| LSP request builder | `vscode-cql/src/cql-service/cqlService.executeCql.ts` |
| Command entry point | `vscode-cql/src/commands/execute-cql.ts` |
| JSON Schema | `vscode-cql/schemas/cql-config.schema.json` |
| Wire protocol types | `cql-language-server/ls/server/src/main/kotlin/.../command/ExecuteCqlRequest.kt` |
| Server-side coercion + eval | `cql-language-server/ls/server/src/main/kotlin/.../command/CqlEvaluator.kt` |

## Extension Side (TypeScript)

### Data Model (`model/parameters.ts`)

```typescript
export type ParameterSource = 'config-global' | 'config-library' | 'config-test-case';

export interface ParameterEntry {
  name: string;           // CQL parameter name — case-sensitive, must match the `parameter` declaration
  type: string;           // One of the 10 supported CQL types (enforced by JSON Schema enum)
  value: string;          // Always a string on the wire; server coerces to native runtime type
  source?: ParameterSource; // Populated on output only — absent in raw config.json entries
}

export interface CqlParametersConfig {
  global?: ParameterEntry[];
  libraries?: Record<string, ParameterEntry[]>;         // keyed by library name
  testCases?: Record<string, Record<string, ParameterEntry[]>>; // [libraryName][patientUUID]
}
```

`CqlParametersConfig` is the `parameters` sub-key of `TestConfig`, which also holds
`testCasesToExclude`. Both fields are parsed from the same `input/tests/config.json` in
`loadTestConfig()` (`commands/execute-cql.ts`).

### Merge Logic (`helpers/parametersHelper.ts`)

```typescript
export function mergeParameters(
  global: ParameterEntry[],
  libraryParams: ParameterEntry[],
  testCaseParams: ParameterEntry[],
): ParameterEntry[] {
  const merged = new Map<string, ParameterEntry>();
  for (const p of [...global, ...libraryParams, ...testCaseParams]) {
    merged.set(p.name, p);   // last write wins — testCase beats library beats global
  }
  return Array.from(merged.values());
}

export function resolveParameters(
  config: CqlParametersConfig,
  libraryName: string,
  patientId: string | undefined,
): ParameterEntry[] {
  const tag = (entries: ParameterEntry[], source: ParameterSource): ParameterEntry[] =>
    entries.map(p => ({ ...p, source }));
  const global   = tag(config.global ?? [], 'config-global');
  const library  = tag(config.libraries?.[libraryName] ?? [], 'config-library');
  const testCase = patientId
    ? tag(config.testCases?.[libraryName]?.[patientId] ?? [], 'config-test-case')
    : [];
  return mergeParameters(global, library, testCase);
}
```

`resolveParameters` is called once **per test case** inside `buildRequest()`. The
`patientId` passed in is the test case's folder name (the patient UUID directory
name under `input/tests/{MeasureName}/`), which is `testCase.name` on the `TestCase`
object. If `contextValue` was explicitly provided (single-library execution without
test case selection), that value is used instead.

### LSP Request Builder (`cql-service/cqlService.executeCql.ts`)

The `ParameterRequest` interface mirrors the Kotlin `data class` on the server:

```typescript
interface ParameterRequest {
  parameterName: string;
  parameterType: string;   // the CQL type string — sent to server for coercion
  parameterValue: string;  // always a string
}
```

Inside `buildRequest()`, each `LibraryRequest` gets its own resolved parameter list:

```typescript
const cv = contextValue ?? testCase.name;
const resolved = parametersConfig
  ? resolveParameters(parametersConfig, libraryName, cv)
  : [];
const parameters: ParameterRequest[] = resolved.map(p => ({
  parameterName: p.name,
  parameterType: p.type,
  parameterValue: p.value,
}));
```

Parameters travel per-`LibraryRequest`, not at the top-level `ExecuteCqlRequest` — this
is intentional: different test cases for the same library can have different parameter
values (e.g. different `Product Line` per patient).

### JSON Schema and IntelliSense (`schemas/cql-config.schema.json`)

`package.json` registers a `jsonValidation` contribution:

```json
"jsonValidation": [
  {
    "fileMatch": "**/input/tests/config.json",
    "url": "./schemas/cql-config.schema.json"
  }
]
```

VS Code activates the schema for any file matching `**/input/tests/config.json`,
providing auto-complete and inline validation for free — no extension activation code
needed. The schema uses `"additionalProperties": false` at every level and an `enum` on
`type` to constrain valid CQL type strings.

## Server Side (Kotlin)

### Wire Types (`command/ExecuteCqlRequest.kt`)

```kotlin
data class ParameterRequest(
    val parameterName: String,
    val parameterType: String?,   // nullable — older clients may omit it
    val parameterValue: String,
)

data class LibraryRequest(
    // ...
    val parameters: List<ParameterRequest>,
)

data class DefaultParameterResult(
    val name: String,                       // CQL parameter name
    val value: String,                      // string representation of the resolved runtime value
    val source: String = "default",         // always "default" — mirrors config-sourced parameter shape
)

data class LibraryResult(
    val libraryName: String,
    val expressions: List<ExpressionResult>,
    val usedDefaultParameters: List<DefaultParameterResult> = emptyList(),
)
```

`parameterType` is nullable so the server degrades gracefully if an older extension version
sends a request without type information (treated as `String`).

`usedDefaultParameters` carries the names of CQL-declared parameters that were not supplied
via config and fell back to their CQL `default` expression (see below).

### Type Coercion (`CqlEvaluator.coerceParameters`)

The server converts every parameter value from its wire string to the appropriate JVM runtime
type. All 10 supported CQL types have native coercion. Helper functions live alongside
`coerceParameters` in `CqlEvaluator`:

| Helper | Purpose |
| --- | --- |
| `parseCqlDateTimeValue(literal)` | Strips `@`, calls `CqlDateTime(s, ZoneOffset.UTC)` |
| `parseCqlDateValue(literal)` | Strips `@`, calls `CqlDate(s)` |
| `parseCqlTimeValue(literal)` | Strips `@`, calls `CqlTime(s)` — constructor handles `T` prefix |
| `parseCqlQuantityValue(literal)` | Parses `5 'mg'` → `CqlQuantity().withValue(...).withUnit(...)` |
| `parseCqlIntervalValue(name, value, pointType)` | Regex-parses `Interval[/( low, high ]/)`, constructs `CqlInterval(low, closed, high, closed)` |

The `intervalLiteralRegex` (`^Interval([\[(])\s*(.*?)\s*,\s*(.*?)\s*([\])])$`) extracts
bracket type and endpoint strings. Each endpoint is parsed by the appropriate temporal helper
or treated as `null` for unbounded endpoints.

**Why `MutableMap<String?, Any?>`?** The engine's `evaluate` overload signature requires
`MutableMap<String?, Any?>?` (nullable String key). Kotlin generics are invariant, so
`Map<String, Any?>` is not assignable to `Map<String?, Any?>`. The `mutableMapOf<String?,
Any?>()` builder sets the key type explicitly.

If any parse fails, a warning is logged and the raw string is passed through — the engine
then surfaces the error as an `ExpressionResult("Error", ...)` entry.

### Detecting Default Parameters

After `engine.evaluate()`, the compiled library is in the `sharedLibraryCache`. The cache is
looked up **by name only** (not by versioned identifier) because the engine stores the compiled
library under the library's own versioned `VersionedIdentifier` (e.g. `id="MyLib", version="1.0.0"`).
Calling `resolveLibrary(unversionedIdentifier)` would miss the cache for any library that declares
a `version` string, potentially triggering an unnecessary recompile and silently returning
`emptyList()` via the `try/catch`.

```kotlin
val compiledLib = libraryCache.entries
    .firstOrNull { it.key.id == identifier.id }
    ?.value

val usedDefaultParameters: List<DefaultParameterResult> = try {
    compiledLib
        ?.library
        ?.parameters
        ?.def
        ?.filter { paramDef ->
            paramDef.name != null &&
                paramDef.default != null &&          // CQL declares a default expression
                !coercedParams.containsKey(paramDef.name)  // not supplied via config
        }
        ?.map { paramDef ->
            // After engine.evaluate(), ParameterRefEvaluator caches resolved default values
            // in engine.state.parameters under the key "${libraryId}.${paramName}".
            val resolvedValue =
                engine.state.parameters["${identifier.id}.${paramDef.name}"]
                    ?: engine.state.parameters[paramDef.name]
            DefaultParameterResult(paramDef.name!!, tempConvert(resolvedValue))
        }
        ?: emptyList()
} catch (e: Exception) {
    log.debug("Could not inspect default parameters: ${e.message}")
    emptyList()
}
```

`ParameterDef.default` is non-null when the CQL library declares a `default` clause. Parameters
with no default that were also omitted from config evaluate to `null` — they do not appear in
`usedDefaultParameters` because there is no default expression to fall back to.

The resolved value is read from `engine.state.parameters` — `ParameterRefEvaluator` caches
evaluated default values there under the key `"${libraryId}.${paramName}"` on first access.
`tempConvert()` serialises the runtime JVM object (e.g. `CqlInterval`, `CqlDateTime`) to a
human-readable string using the same logic as expression results.

### Engine Invocation

```kotlin
val coercedParams = coerceParameters(library.parameters)
val result = engine.evaluate(
    identifier,
    expressions     = null,           // evaluate all top-level expressions
    contextParameter = contextParameter,
    parameters       = coercedParams,
)
```

Named parameters are required here. The engine version (4.1.0, resolved via the
`cqf-fhir-cr` 4.0.0 BOM) exposes multiple `evaluate` overloads; without named args the
Kotlin compiler cannot resolve which one to call.

`coercedParams` is empty (`{}`) when no parameters were configured — the engine treats a
missing parameter as its declared default value, or `null` if no default is declared.

## Coercion Table

| `type` value | JVM runtime type | Notes |
| --- | --- | --- |
| `String` | `String` | Passed as-is |
| `Integer` | `Int` | `toIntOrNull()`; logs warning and falls back to String on failure |
| `Decimal` | `BigDecimal` | `toBigDecimalOrNull()`; same fallback behavior |
| `Boolean` | `Boolean` | `toBooleanStrictOrNull()` — only `"true"` / `"false"` accepted |
| `DateTime` | `CqlDateTime` | `CqlDateTime(s, ZoneOffset.UTC)` where s = value with `@` stripped |
| `Date` | `CqlDate` | `CqlDate(s)` where s = value with `@` stripped |
| `Time` | `CqlTime` | `CqlTime(s)` where s = value with `@` stripped (`T` prefix kept) |
| `Interval<DateTime>` | `CqlInterval` | Parsed from `Interval[/( @low, @high ]/)` literal; endpoints are `CqlDateTime` |
| `Interval<Date>` | `CqlInterval` | Same; endpoints are `CqlDate` |
| `Quantity` | `CqlQuantity` | Parsed from `<number> '<unit>'` literal |
| `null` / unknown | `String` | Warning logged; value passed through unchanged |

Runtime types are from `org.opencds.cqf.cql.engine.runtime` (`org.cqframework:engine` 4.1.0).
All are aliased in `CqlEvaluator.kt` (`CqlDateTime`, `CqlDate`, etc.) to avoid collisions with
`java.util.Date` and other standard types.

## Call Flow Summary

```text
executeCQLFile()                              [commands/execute-cql.ts]
  loadTestConfig(configUri)
    → TestConfig { testCasesToExclude, parameters? }
  executeCql(cqlFileUri, testCases, ..., testConfig.parameters)
    → buildRequest()
        for each testCase:
          resolveParameters(config, libraryName, testCase.name)
            → mergeParameters(global, library, testCase)
          → ParameterRequest[]
        → ExecuteCqlRequest { libraries: [{ parameters: [...] }] }
  sendRequest("cql/executeCql", [request])      [LSP workspace/executeCommand]

CqlWorkspaceService.executeCommand()            [Kotlin — ls/server]
  CqlEvaluator.evaluate(request)
    for each LibraryRequest:
      coerceParameters(library.parameters)      → MutableMap<String?, Any?>
      engine.evaluate(identifier, ..., parameters = coercedParams)
      resolveLibrary(identifier).library?.parameters?.def
        → usedDefaultParameters: List<String>   [params with CQL default, not in coercedParams]
      → LibraryResult(expressions, usedDefaultParameters)

writeIndividualResultFiles()                    [commands/execute-cql.ts]
  for each testCase:
    resolveParameters(config, libraryName, testCase.name)   → ParameterEntry[] (source tagged)
    libraryResult.usedDefaultParameters                     → DefaultParameterResult[] (source="default")
    combined → parameters: ResultParameterEntry[]           [config entries first, defaults appended]
  → TestCaseResult-<patientId>.json
```

## Result File Shape

```typescript
// Written to result files — combines config-supplied and CQL-default parameters in one list.
// `type` is absent for source="default" entries (not returned by the engine).
interface ResultParameterEntry {
  name: string;
  type?: string;
  value: string;
  source: 'config-global' | 'config-library' | 'config-test-case' | 'default';
}

interface TestCaseResult {
  executedAt: string;
  libraryName: string;
  testCaseName: string | null;
  testCaseDescription: string | null;
  /** All parameters — config-supplied and CQL-declared defaults — in a single list. Differentiate by source. */
  parameters: ResultParameterEntry[];
  results: ExpressionResult[];
  errors: string[];
}
```

`parameters` gives a complete picture of parameter state: config-supplied entries appear first
(source: `config-global`, `config-library`, or `config-test-case`), followed by any CQL-declared
parameters that fell back to their `default` expression (source: `default`, no `type` field).

## Testing

| Test file | What it covers |
| --- | --- |
| `vscode-cql/src/__test__/suite/helpers/parametersHelper.test.ts` | `mergeParameters` (priority order, deduplication), `resolveParameters` (all tier combinations, empty config) |
| `vscode-cql/src/__test__/suite/cql-service/cqlService.executeCql.test.ts` | `buildRequest` wires resolved parameters into each `LibraryRequest` |
| `vscode-cql/src/__test__/suite/commands/execute-cql.test.ts` | `loadTestConfig` parses `parameters` field; `writeIndividualResultFiles` combines config and default params into a single `parameters` list with correct `source` values |
| `cql-language-server/.../command/ExecuteCqlCommandContributionTest.kt` | `Interval<DateTime>` coerced to native type; supplied param absent from `usedDefaultParameters`; unsupplied param present in `usedDefaultParameters`; malformed literal falls back gracefully; unrelated config param does not suppress default detection (version-mismatch regression) |
