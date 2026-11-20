# Debugging Clinical Reasoning

This page covers stepping into the `clinical-reasoning` project (`cqf-fhir-*`) from the CQL
language server. Read [Debugging the Language Server](Debugging-the-Language-Server) first for the
JAR swap and the JVM attach.

## What the language server actually uses

The language server uses much less of clinical-reasoning than you might expect. Knowing this saves
a lot of time.

| What you might assume | Reality |
| --- | --- |
| The server reads your IG with clinical-reasoning's `IgRepository` | **No.** The server has its own Kotlin `IgStandardRepository` (in `cql-language-server`, under `ls/server/repository/ig/standard/`). Stepping into "the repository" lands in language server code, not clinical-reasoning. |
| The server uses `$apply`, measure, or questionnaire processors | **No.** Nothing in the server calls `org.opencds.cqf.fhir.cr.*`. The `cqf-fhir-cr` dependency is an aggregator. The modules that matter are `cqf-fhir-cql` and `cqf-fhir-utility`. |
| Value sets can be expanded by a terminology server | **No.** The server never builds a remote repository or calls `$expand`. Only the local `input/vocabulary` content is used. |
| NPM package handling lives in clinical-reasoning | **No.** `NpmProcessor` and `NpmPackageManager` are in `clinical_quality_language` (artifact `org.cqframework:cqf-fhir-npm`). Clinical-reasoning only wires them in. |

What the server does use from clinical-reasoning:

- **`Engines.forRepository(...)`** in `cqf-fhir-cql` builds the CQL engine, including its
  retrieve provider, terminology provider, and library source providers.
- **`ProxyRepository`** in `cqf-fhir-utility` routes each request to the data, content, or
  terminology repository by resource type.
- **Helpers** such as `ResourceMatcher`, `Ids`, `Searches`, `AttachmentUtil`, and
  `FhirModelResolverCache`.
- **Settings classes** (`CqlOptions`, `EvaluationSettings`, `RetrieveSettings`,
  `TerminologySettings`).

## Use a local build

The server's `pom.xml` pins the versions it consumes:

| Property | Controls |
| --- | --- |
| `cqf-fhir-cr.version` | clinical-reasoning (`org.opencds.cqf.fhir:*`) |
| `cql.version` | the compiler and engine (`org.cqframework:*`) |

To step into your own checkout:

1. In `clinical-reasoning/`, publish to your local Maven repository:

   ```sh
   ./gradlew publishToMavenLocal
   ```

   Versions come from git. On `main` you get the next minor as `X.Y.0-SNAPSHOT`. On any other
   branch or detached HEAD you get `X.Y.0-<branch>-<short-sha>-SNAPSHOT`, for example
   `4.9.0-feature-add-debugger-support-284dc25ac-SNAPSHOT`. **Use the exact version the build
   prints** ("Resolved project version"), because the value depends on your tags and branch.

2. Set `cqf-fhir-cr.version` in `cql-language-server/pom.xml` to that version. The helper script
   `scripts/update_cqf_fhir_cr_version.py <version>` edits it for you. `~/.m2` is always
   searched, so no extra repository entry is needed.

3. Build and copy the JAR as described in
   [Debugging the Language Server](Debugging-the-Language-Server), then restart under F5.

4. Attach the JVM debugger. Source for the classes you step into comes from your checkout (attach
   the sources in your IDE if it shows decompiled code).

> **Keep the engine version consistent.** The server's `cql.version` decides which engine runs,
> and it overrides the version clinical-reasoning was built against. A clinical-reasoning build
> that expects a newer engine than `cql.version` can fail at runtime with missing-class or
> missing-method errors. If you also changed `clinical_quality_language`, publish it too and
> set `cql.version` to match. See [Debugging Clinical Quality Language](Debugging-Clinical-Quality-Language).

### Linked builds (when a bug spans both projects)

Clinical-reasoning can build directly against your local `clinical_quality_language` checkout, so
you can edit and test both together:

```sh
cd clinical-reasoning
cp local.properties.example local.properties
# edit local.properties and uncomment:
# cql.engine.path=../clinical_quality_language
./gradlew build
```

This composite build affects **Gradle builds inside clinical-reasoning only**. It does not change
what the language server runs, because the server is a Maven project. To run the combination in the
server, still publish both projects to your local Maven repository and set both versions in the
server's `pom.xml`. Publishing from `clinical-reasoning` does not publish the engine modules;
publish those from `clinical_quality_language`.

## How an Execute CQL request reaches clinical-reasoning

1. `ExecuteCqlCommandContribution` receives the request and calls `CqlEvaluator.evaluate`.
2. `CqlEvaluator.evaluateInternal` loads the IG context (an `NpmProcessor` from
   `IgContextManager`) and builds the terminology repository.
3. `CqlEvaluator.evaluateBatch`, for each library:
   - creates `ProxyRepository(data, data, terminology)` from `IgStandardRepository` instances,
   - calls **`Engines.forRepository(repository, settings)`** (clinical-reasoning),
   - registers library and model-info providers, then
   - calls `engine.evaluate { ... }` (the CQL engine; see
     [Debugging Clinical Quality Language](Debugging-Clinical-Quality-Language)).
4. During evaluation the engine calls back into the providers `Engines` registered:
   `RepositoryRetrieveProvider` for retrieves, `RepositoryTerminologyProvider` for value sets,
   and `RepositoryFhirLibrarySourceProvider` for libraries.

The debugger takes a parallel path: `CqlDebugServer` calls `CqlEvaluator.evaluateDetailed` or
`evaluateStreaming`.

## Where to put breakpoints

Paths are relative to each repository. `cqf-fhir-cql` source is Kotlin files under
`cqf-fhir-cql/src/main/java/org/opencds/cqf/fhir/cql/`.

| Symptom | Break in |
| --- | --- |
| Execute CQL reports an error for a library | `CqlEvaluator.evaluateBatch` (the catch block) and an exception breakpoint on `describeCauseChain` |
| Library not found | `RepositoryFhirLibrarySourceProvider.getLibrary`, `FederatedLibrarySourceProvider`, `IgContextManager.setupLibraryManager`. Provider order is set in `Engines.registerLibrarySourceProviders`. |
| Package or dependency not found | `IgContextManager.readContext`, `setupWithAvailablePackages`, `Engines.registerNpmSupport`, and `NpmPackageManager` (in `clinical_quality_language`). Check `~/.fhir/packages`. |
| A retrieve returns nothing or too much | `RepositoryRetrieveProvider.retrieve`, then `IgStandardRepository.search` and `readDirectoryForResourceType`. Filtering is in `BaseRetrieveProvider` (`filterByTerminology`, `filterByContext`, `filterByTemplateId`). |
| A resource file is ignored | `IgStandardRepository.readDirectoryForResourceType` (resources with no `id` are skipped with a warning) and `readResource` (invalid JSON becomes a "not found" error) |
| Data is stale after editing a file | `IgStandardRepository.clearCache` and its `typeResourceCache` |
| `Unable to locate ValueSet <url>` | `RepositoryTerminologyProvider.performExpansion`, `FederatedTerminologyRepo.search`, and the directories from `LibraryResolutionManager.getInputDirectories` |
| `Multiple ValueSets resolved` | `RepositoryTerminologyProvider.performExpansion` (the same value set URL exists in more than one input directory) |
| `requires $expand to support correctly` | `RepositoryTerminologyProvider.tryNaiveExpansion`. The server has no `$expand`, so value sets with include/exclude filters can't be expanded. |
| Value set membership is wrong or empty | `RepositoryTerminologyProvider.in`, `expand`, `tryPreExpansion` |
| `No operation provider found` | `IgStandardRepository.invokeOperation`. The server never configures one. |
| A parameter value is wrong | `CqlEvaluator.parseParameterValues`, `coerceDateLiterals`, `coerceParameters` |
| A result is formatted wrongly | `CqlEvaluator.formatValue`, `formatFhirClassInstance` |
| Model info missing or conflicting | `RepositoryFhirModelInfoProvider.load`, `ContentServiceModelInfoProvider` |

### Terminology settings the server uses

The server builds its evaluation settings in `CqlEvaluator.buildEvaluationSettings`:

| Setting | Value |
| --- | --- |
| Value set expansion mode | `PERFORM_NAIVE_EXPANSION` |
| Value set pre-expansion mode | `USE_IF_PRESENT` |
| Value set membership mode | `USE_EXPANSION` |
| Code lookup mode | `USE_CODESYSTEM_URL` |
| Retrieve terminology filter | `FILTER_IN_MEMORY` |
| Retrieve search filter | `FILTER_IN_MEMORY` |
| Profile mode | `DECLARED` |

If terminology behaves differently than it does in a measure engine or server, compare these
settings first.

## Repository details worth knowing

`IgStandardRepository` (in the language server):

- Maps resource categories to folders: content in `resources`, data in `tests`, terminology in
  `vocabulary`.
- Walks directories **recursively** and skips resources with no `id`. Clinical-reasoning's own
  `IgRepository` lists a single directory, so the two behave differently.
- Selects a test case's patient data with the `X-FHIR-Compartment: Patient/<id>` header, which
  resolves to `tests/<type>/<id>/`.
- Caches parsed files and per-type directory scans. `clearCache` clears both.

`ProxyRepository` sends ValueSet, CodeSystem, and ConceptMap requests to the terminology
repository, Library, Measure, PlanDefinition, StructureDefinition, ActivityDefinition, and
Questionnaire requests to the content repository, and everything else to the data repository.

## For contributors working on other operations

The language server does not call these, but if you debug `$apply`, `$evaluate`, measure
evaluation, or questionnaire processing, you reach them through the clinical-reasoning CLI
(`cqf-fhir-cr-cli`) or dev server (`cqf-fhir-cr-dev-server`), not through VS Code. The processors
are under `cqf-fhir-cr/src/main/java/org/opencds/cqf/fhir/cr/`:

| Operation | Class |
| --- | --- |
| `$cql` | `cql/CqlProcessor` |
| Library `$evaluate` | `library/LibraryProcessor` |
| PlanDefinition `$apply` | `plandefinition/PlanDefinitionProcessor` and `plandefinition/apply/ApplyProcessor` |
| ActivityDefinition `$apply` | `activitydefinition/ActivityDefinitionProcessor` |
| Measure `$evaluate-measure` | `measure/r4/R4MeasureProcessor` |
| Questionnaire `$populate` | `questionnaire/QuestionnaireProcessor` |
| QuestionnaireResponse `$extract` | `questionnaireresponse/QuestionnaireResponseProcessor` |

Expressions inside these processors go through `common/ExpressionProcessor` and `LibraryEngine`
(`cqf-fhir-cql`), which also call `Engines.forRepository`.
