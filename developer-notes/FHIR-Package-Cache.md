# FHIR Package Cache

How the CQL language server interacts with the FHIR npm package cache at `~/.fhir/packages`,
and how `version="dev"` (sibling project) dependencies are resolved without touching it.

## What `~/.fhir/packages` is

The FHIR package cache is a shared, machine-wide cache of FHIR npm packages laid out as
`~/.fhir/packages/{packageId}#{version}/package/...`. It is read and written by the IG
Publisher, SUSHI, the FHIR validator, HAPI tooling, and this language server. Because every
tool trusts its contents, it must contain **only genuine packages** — a partial or stub package
under a real cache key corrupts every downstream consumer.

Since HAPI FHIR core 6.9.x the cache is coordinated across processes with OS-level lock files
(`{pkg}#{version}.lock`). Do not delete or edit `*.lock` files.

## What the language server reads and writes

- **Reads**: published dependencies declared in a project's `ig.ini`/ImplementationGuide
  `dependsOn`, resolved through `NpmPackageManager` → `FilesystemPackageCacheManager`.
- **Writes**: only what `FilesystemPackageCacheManager` itself downloads — genuine published
  packages fetched from the FHIR package registry under their real version key (exactly what
  the IG Publisher would fetch). The language server **never writes stub or partial packages**,
  and never deletes anything from the cache.

## Dev dependencies: in-memory packages

A dependency declared with `version="dev"` means "the sibling project in this workspace".
The language server resolves it entirely in memory:

1. `IgContextManager` scans the sibling directories of the project root for an `ig.ini` whose
   `packageId` matches the dependency.
2. It builds a complete npm package **in memory** (a tar+gzip loaded via
   `NpmPackage.fromPackage`):
   - `package.json` — generated from the sibling's IG metadata (name, version, canonical,
     fhirVersions).
   - `Library-<name>.json` — generated from each `input/cql/*.cql` file: the `library X
     version 'Y'` header is parsed and the CQL source is base64-embedded as a
     `text/cql` attachment with `url = <canonical>/Library/<name>`.
   - Authored `input/resources/library/*.json` resources (a generated library wins when the
     same `url`+`version` exists in both).
   - `input/vocabulary/**/*.json` resources, flattened into the package root (subfolders are
     invisible to the npm canonical-URL index).
3. The in-memory package is seeded into `NpmPackageManager`'s package list, and the dev
   `dependsOn` entries are removed from the copy of the IG the loader sees — so the loader
   resolves published dependencies normally (cache, then download) and never looks for the
   dev package on disk.

Two constraints worth knowing when debugging:

- **Version matching is exact.** `include X version '1.2.3'` only resolves if the sibling's
  CQL header declares `version '1.2.3'`. A version-less include resolves the newest match.
- **Field order in generated JSON matters.** HAPI's `NpmPackageIndexBuilder` fails to index a
  resource when an object/array field precedes `url`/`version`, so the builder emits scalar
  fields first and re-serializes copied resources with `resourceType, id, url, version`
  hoisted to the top.

### Freshness

The in-memory package is cached per project and rebuilt automatically when the max mtime of
the sibling's `input/cql`, `input/resources/library`, `input/vocabulary`, `ig.ini`, or
`input/ig.json` changes. No file watchers or on-disk staleness stamps are involved.

## Legacy stub packages: manual cleanup required

Language-server versions **before 4.11** pre-warmed the cache by writing a minimal stub
package to `~/.fhir/packages/{packageId}#current` for every dev dependency. These stubs
corrupt the cache: the IG Publisher finds them instead of the genuine package (the `#current`
currency check fails open for private packages), and they mask the in-memory mechanism above.

**They are not removed automatically** — if you used dev dependencies with an older extension
version, clean them up once by hand.

### How to recognize a stub

A stub directory `~/.fhir/packages/<pkg>#current/package/` contains **no resource files** —
only a `package.json` (possibly alongside tool-generated `.index.json` / `.index.db` files)
with exactly this shape:

```json
{
  "name": "<packageId>",
  "version": "current",
  "canonical": "<canonical>",
  "fhirVersions": ["<fhirVersion>"]
}
```

A genuine `#current` package always contains resource JSON files.

### How to remove it

With no IG Publisher, validator, or VS Code CQL session running:

```sh
rm -rf ~/.fhir/packages/<packageId>#current
```

Leave any `*.lock` files in `~/.fhir/packages` alone.

## Troubleshooting

| Symptom | Likely cause |
| --- | --- |
| Dev include doesn't resolve | Version mismatch between the `include` statement and the sibling's CQL `library` header |
| Dev dependency skipped entirely | Sibling project not found: it must be a sibling directory of the consuming project, with an `ig.ini` whose `packageId` matches the `dependsOn` entry |
| Dev package built but empty | Sibling's `ig.json` missing `url` (no canonical base) — the package cannot be built without it |
| Publisher still uses stale content | Leftover pre-4.11 stub in `~/.fhir/packages/<pkg>#current` — remove it (see above) |
| Published dependency skipped | Not in the cache and not downloadable (offline, or bad version); check the language server log |
