# CQL Release Guide

This guide covers the release cycle, version management, and publishing steps for the
VS Code extension and CQL Language Server. For build setup and day-to-day development
see the [Developer Guide](Developer-Guide).

## Versioning Rules

### VSCode Extension

The project uses `semver` with VS Code's recommended even/odd minor convention. The Marketplace
doesn't enforce it (`vsce` only rejects pre-release suffixes), but the CI `verify-changelog` job
does, by checking the `CHANGELOG.md` header against the minor version:

| Version pattern | Type | Example |
| --- | --- | --- |
| `major.EVEN.patch` | Release | `1.0.0` |
| `major.ODD.patch` | Pre-release | `1.1.0` |

- Prerelease suffixes (e.g. `-alpha`) are **not** supported by the Marketplace.
- VS Code auto-updates users to the highest available version. To prevent pre-release
  users from being silently promoted to a release, always publish the next pre-release
  **before** publishing the release. See [Release Cycle](#release-cycle) below.

> "VS Code will automatically update extensions to the highest version available, so even if a user opted-into a pre-release version and there is an extension release with a higher version, the user will be updated to the released version. So, we recommend that extensions use major.EVEN_NUMBER.patch for release versions and major.ODD_NUMBER.patch for pre-release versions."
>
> — [VS Code: Publishing Extensions — Pre-release](https://code.visualstudio.com/api/working-with-extensions/publishing-extension#prerelease-extensions)

#### Channel rules

| | Marketplace release | Marketplace pre-release | Internal (`package:local`) |
| --- | --- | --- | --- |
| Built from | Release tag on `master` | `master` only | Any branch |
| Extension version | `X.EVEN.Z`, set by semver (fixes → patch, features → next even minor) | `X.ODD.0`, then `X.ODD.1`, `X.ODD.2`, … | `X.ODD.Z-beta.N` |
| Language server (`javaDependencies`) | Release | Release or release candidate (`-rc.N`) | Any, including `-SNAPSHOT` or a local build |
| `CHANGELOG.md` entry | Required: `## vX.Y.Z` | Required for every version: `## vX.Y.Z (prerelease)` | Not required |
| Tag / GitHub release | `vX.Y.Z` | `vX.Y.Z`, marked as a pre-release | None |

- **No SNAPSHOT language server in Marketplace builds.** A Marketplace VSIX downloads the language server jar from
  Maven Central (`repo1.maven.org`) at runtime, where SNAPSHOTs aren't published, and a SNAPSHOT can change under
  an already-published version. When a pre-release needs unreleased language server work, publish a language
  server release candidate (`X.Y.0-rc.N`) first.
- **No Marketplace builds from other branches.** VS Code installs the highest version available, so a pre-release
  built from a feature branch can be superseded by a later `master` pre-release that doesn't contain it. Published
  code must also be reviewed and on `master`.
- **Tags name the published commit.** Create `vX.Y.Z` on the exact commit that was published, with no suffixes such
  as `-prerelease`.

> Note (2026-03-29): There are plans to support publishing to the
> [Open VSX Registry](https://open-vsx.org/).

### CQL Language Server

The language server is published to
[Maven Central](https://central.sonatype.com/artifact/org.opencds.cqf.cql.ls/cql-ls-server)
and uses a snapshot-based flow:

- `master` always carries a `-SNAPSHOT` version (e.g. `5.1.0-SNAPSHOT`).
- Releases are point-in-time cuts from `master` — there are no release branches.
- Immediately after a release cut, `master` is bumped to the next minor SNAPSHOT
  (e.g. `5.2.0-SNAPSHOT`).
- Releases are unscheduled and at the discretion of the primary development team.

## Release Cycle

The steps below cover the common case. Circumstances vary — use judgment.

### Step 1 — Prepare the release version

1. Create a `task/release-vX.Y.0` branch off `master`.
2. In `vscode-cql/package.json`, set the version to the next **even** minor: `X.Y.0`.
3. In `cql-language-server`, set the version to the release version (remove `-SNAPSHOT`).
4. Update `CHANGELOG.md` in both projects — add a new section at the top summarising
   the changes (follow the existing format).
5. Push and open a PR.
6. Once CI passes the branch is ready to publish — but **do not publish yet**.
7. Merge into `master` and create a GitHub release tag.

### Step 2 — Prepare the next pre-release version

> Do this **before** publishing the release so the pre-release version is always higher.

1. Create a `task/prerelease-vX.Z.0` branch (`Z` = next odd minor).
2. In `vscode-cql/package.json`, set the version to `X.Z.0`.
3. In `cql-language-server`, set the version to `X.Z.0-SNAPSHOT`. In `vscode-cql/package.json`,
   `javaDependencies` keeps pointing at a language server release or release candidate, never the SNAPSHOT.
4. Update `CHANGELOG.md` with a new pre-release section.
5. Push, open a PR, merge into `master`, and create a GitHub release tag.

### Step 3 — Publish the language server release to Maven Central

> See [Publishing the CQL Language Server](#publishing-the-cql-language-server) for
> prerequisites (GPG key, Maven credentials) before running these commands.

1. Check out the release tag from Step 1.
2. Set the version to the release value (removes `-SNAPSHOT`):

   ```sh
   cd cql-language-server
   python ./scripts/update_project_version X.Y.0
   ```

3. Deploy with the `release` profile:

   ```sh
   ./mvnw deploy -DskipTests -Prelease
   ```

   `-Prelease` activates the `release` Maven profile, which enforces no SNAPSHOT
   dependencies, GPG-signs all artifacts, attaches sources and Dokka Javadoc jars, and
   publishes via `central-publishing-maven-plugin`. The command blocks until Maven Central
   finishes validation (`autoPublish: true`, `waitUntil: validated`).

4. Monitor progress at the
   [Maven Central Portal](https://central.sonatype.com/publishing/deployments).

### Step 4 — Publish the pre-release to the Marketplace

1. Pull `master` and confirm the version matches Step 2.
2. Authenticate: `vsce login cqframework`
3. Publish: `vsce publish --pre-release`
4. Monitor the [Manage Publishers & Extensions](https://marketplace.visualstudio.com/manage)
   page until publishing completes.

### Step 5 — Publish the release to the Marketplace

1. Check out the release tag from Step 1:

   ```sh
   git checkout <tag_name>
   ```

2. Authenticate: `vsce login cqframework`
3. Publish: `vsce publish`

> **Note:** A version number can only be published once, and the Marketplace keeps pre-release and
> release versions distinct. Publish the pre-release in Step 4 first so it's numbered higher than
> the release; otherwise VS Code moves pre-release users onto the release.

<!--
Todo (2026-03-29): This process should be automated via CI/CD.
-->

## Working with Pre-release Versions

During normal development `master` carries the current pre-release version. When new
changes are ready to share (without doing a full release), increment only the **patch**
component:

1. Create a `task/prerelease-vX.Y.Z` branch.
2. In `package.json`, bump to `X.Y.Z` (keep major and minor, increment patch only).
3. Add a `## vX.Y.Z (prerelease)` section to `CHANGELOG.md`, followed by a blank line and `Date: YYYY-MM-DD`.
   The CI `verify-changelog` job fails without it.
4. Push, open a PR, and merge into `master`.
5. Pull `master`, then publish: `vsce publish --pre-release`
6. Tag the published commit `vX.Y.Z` and create a GitHub release marked as a pre-release.

*No version change is needed in the language server for a patch pre-release of the extension. If the
pre-release needs unreleased language server changes, publish a language server release candidate
(`X.Y.0-rc.N`) and point `javaDependencies` at it.*

## Local (Internal) Distribution

To share the extension internally before a Marketplace release:

```sh
cd vscode-cql
npm run package:local
```

This runs three steps:

1. **Compile** — `npm run compile` (`tsc -p ./`)
2. **Download the JAR** — `scripts/download-jar.js` fetches the JAR from Maven Central
   into `dist/java-support/jars/`. Skipped if the correct version is already present.
3. **Package the VSIX** — `vsce package --ignoreFile .vscodeignore.local` bundles the JAR
   into the VSIX.

The resulting VSIX is approximately 200 MB. Recipients install it directly:

```sh
code --install-extension cql-<version>.vsix
```

> **Internal use only.** Do not publish a `package:local` VSIX to the Marketplace. The
> Marketplace flow uses `vsce publish`, which produces a VSIX without the JAR, which is downloaded
> on demand.

### Internal builds: branches, versions, and SNAPSHOT jars

Internal builds are the only place for unmerged branches and SNAPSHOT language servers.

- **Any branch.** Build from the branch you want testers to try.
- **Version.** On the branch only, set the extension version to the next unpublished pre-release with a
  `-beta.N` suffix, e.g. `1.3.2-beta.1` while `master` is at `1.3.1`. Don't merge that version to `master`.
  - `vsce package` accepts the suffix, but `vsce publish` rejects it, so a beta can't reach the Marketplace by
    accident.
  - It sorts below `1.3.2`, so the real pre-release supersedes it.
  - It's never confused with a Marketplace build of the same number.
- **SNAPSHOT language server.** `scripts/download-jar.js` only fetches releases. For a SNAPSHOT, set
  `javaDependencies` to the SNAPSHOT version and copy the jar into `dist/java-support/jars/`, as described in
  [Wiring a Locally-Built JAR](Developer-Guide#wiring-a-locally-built-jar). Then run `npm run package:local`.
- **Record what you shipped.** When you share the VSIX, note the branch, commit and language server version
  (for SNAPSHOTs, the timestamped jar, e.g. `5.1.0-20261105.155158-1`).

### `.vscodeignore` vs `.vscodeignore.local`

| File | Used by | `dist/java-support/jars` |
| --- | --- | --- |
| `.vscodeignore` | `vsce package` / `vsce publish` | **excluded** — JAR downloaded at runtime |
| `.vscodeignore.local` | `npm run package:local` | **included** — JAR bundled in VSIX |

In both cases `src/`, `.github/`, `.claude/`, and build tooling are
excluded from the VSIX.

## Publishing the CQL Language Server

### SNAPSHOT publishing (automated)

SNAPSHOT builds are published automatically by CI on every push to `master` via
`.github/workflows/build.yml`. No manual action is needed.

The workflow verifies the version ends in `-SNAPSHOT` before deploying, then runs:

```sh
./mvnw --batch-mode --no-transfer-progress --update-snapshots deploy -Ppackage
```

The `package` profile attaches sources and Dokka Javadoc jars and generates a JaCoCo report, which the
workflow uploads to Codecov. Publishing goes through `central-publishing-maven-plugin` using the
`central` server credentials: `OSSRH_USERNAME` (repository variable) and `OSSRH_TOKEN` (repository secret).

> When a release PR merges with a non-SNAPSHOT version, the Build workflow fails at the version check
> by design. `master` shows a failed run until the next `-SNAPSHOT` bump is merged.

SNAPSHOTs are published to
`https://central.sonatype.com/repository/maven-snapshots/`.

### Release publishing (manual)

There is no automated CI workflow for release publishing — it must be done manually.

#### Prerequisites

**GPG key**

Maven Central requires all release artifacts to be GPG-signed. You need a GPG key pair
with the public key uploaded to a keyserver.

```sh
# Generate a key (if you don't have one)
gpg --gen-key

# List your keys to find the key ID
gpg --list-secret-keys --keyid-format LONG

# Upload to a keyserver
gpg --keyserver keyserver.ubuntu.com --send-keys <KEY_ID>
```

**Maven credentials**

Add a `central` server entry to `~/.m2/settings.xml` using a token generated from the
[Maven Central Portal](https://central.sonatype.com) under **Account → Generate User Token**:

```xml
<settings>
  <servers>
    <server>
      <id>central</id>
      <username>YOUR_TOKEN_USERNAME</username>
      <password>YOUR_TOKEN_PASSWORD</password>
    </server>
  </servers>
</settings>
```

#### Steps

1. Set the version to the release value (strips `-SNAPSHOT`):

   ```sh
   cd cql-language-server
   ./scripts/setversion.sh X.Y.0
   ```

2. Deploy with the `release` profile:

   ```sh
   ./mvnw deploy -DskipTests -Prelease
   ```

   `-Prelease` activates the `release` Maven profile (defined in `pom.xml`), which adds:
   - `maven-enforcer-plugin` — fails the build if any SNAPSHOT versions or dependencies remain
   - `maven-gpg-plugin` — GPG-signs all artifacts
   - `maven-source-plugin` / `dokka-maven-plugin` — attaches sources and Javadoc jars
   - `central-publishing-maven-plugin` — publishes to Maven Central with `autoPublish: true`
     and blocks until validation completes (`waitUntil: validated`)

3. Monitor the deployment at the
   [Maven Central Portal](https://central.sonatype.com/publishing/deployments).

4. After the release is confirmed, open a PR on `master` bumping to the next SNAPSHOT:

   ```sh
   ./scripts/setversion.sh X.Z.0-SNAPSHOT
   ```
