# CQL Release Guide

This guide covers the release cycle, version management, and publishing steps for the
VS Code extension and CQL Language Server. For build setup and day-to-day development
see the [Developer Guide](Developer-Guide).

## Versioning Rules

### VSCode Extension

The VS Code Marketplace requires `semver` with an even/odd minor convention:

| Version pattern | Type | Example |
| --- | --- | --- |
| `major.EVEN.patch` | Release | `0.10.0` |
| `major.ODD.patch` | Pre-release | `0.11.0` |

- Prerelease suffixes (e.g. `-alpha`) are **not** supported by the Marketplace.
- VS Code auto-updates users to the highest available version. To prevent pre-release
  users from being silently promoted to a release, always publish the next pre-release
  **before** publishing the release. See [Release Cycle](#release-cycle) below.

> "VS Code will automatically update extensions to the highest version available, so even if a user opted-into a pre-release version and there is an extension release with a higher version, the user will be updated to the released version. So, we recommend that extensions use major.EVEN_NUMBER.patch for release versions and major.ODD_NUMBER.patch for pre-release versions."
>
> — [VS Code: Publishing Extensions — Pre-release](https://code.visualstudio.com/api/working-with-extensions/publishing-extension#prerelease-extensions)

> Note (2026-03-29): There are plans to support publishing to the
> [Open VSX Registry](https://open-vsx.org/).

### CQL Language Server

The language server is published to
[Maven Central](https://central.sonatype.com/artifact/org.opencds.cqf.cql.ls/cql-ls)
and uses a snapshot-based flow:

- `master` always carries a `-SNAPSHOT` version (e.g. `4.10.0-SNAPSHOT`).
- Releases are point-in-time cuts from `master` — there are no release branches.
- Immediately after a release cut, `master` is bumped to the next minor SNAPSHOT
  (e.g. `4.11.0-SNAPSHOT`).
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
3. In `cql-language-server`, set the version to `X.Z.0-SNAPSHOT`.
4. Update `CHANGELOG.md` with a new pre-release section.
5. Push, open a PR, merge into `master`, and create a GitHub release tag.

### Step 3 — Publish the language server release to Maven Central

> See [Publishing the CQL Language Server](#publishing-the-cql-language-server) for
> prerequisites (GPG key, Maven credentials) before running these commands.

1. Check out the release tag from Step 1.
2. Set the version to the release value (removes `-SNAPSHOT`):

   ```sh
   cd cql-language-server
   ./scripts/setversion.sh X.Y.0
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

> **Note:** Once a semver has been published to the Marketplace it cannot be reused.
> Publishing the pre-release in Step 4 first is required to prevent VS Code from
> overwriting a user's pre-release install with the release version.

<!--
Todo (2026-03-29): This process should be automated via CI/CD.
-->

## Working with Pre-release Versions

During normal development `master` carries the current pre-release version. When new
changes are ready to share (without doing a full release), increment only the **patch**
component:

1. Create a `task/prerelease-vX.Y.Z` branch.
2. In `package.json`, bump to `X.Y.Z` (keep major and minor, increment patch only).
3. Push, open a PR — no `CHANGELOG.md` changes required for patch bumps.
4. Merge into `master`.
5. Publish: `vsce publish --pre-release`

*No version change is needed in the language server for a patch pre-release of the extension.*

## Local (Internal) Distribution

To share the extension internally before a Marketplace release:

```sh
cd vscode-cql
npm run package:local
```

This runs three steps:

1. **Production build** — `node esbuild.js --production`
2. **Download the JAR** — `scripts/download-jar.js` fetches the JAR from Maven Central
   into `dist/java-support/jars/`. Skipped if the correct version is already present.
3. **Package the VSIX** — `vsce package --ignoreFile .vscodeignore.local` bundles the JAR
   into the VSIX.

The resulting VSIX is approximately 200 MB. Recipients install it directly:

```sh
code --install-extension cql-<version>.vsix
```

> **Internal use only.** Do not publish a `package:local` VSIX to the Marketplace. The
> Marketplace flow uses `vsce publish`, which produces a lean (~1–2 MB) bundle with
> on-demand JAR download.

### `.vscodeignore` vs `.vscodeignore.local`

| File | Used by | `dist/java-support/jars` |
| --- | --- | --- |
| `.vscodeignore` | `vsce package` / `vsce publish` | **excluded** — JAR downloaded at runtime |
| `.vscodeignore.local` | `npm run package:local` | **included** — JAR bundled in VSIX |

In both cases `node_modules/`, `src/`, `.github/`, `.claude/`, and build tooling are
excluded from the VSIX.

## Hotfixes

Because there are no long-lived release branches, a hotfix starts from the tagged release
commit.

### 1 — Identify the tag

Find the tag for the buggy release (e.g. `v1.0.0`).

### 2 — Branch from the tag

```sh
git checkout -b hotfix/<description> v1.0.0
```

### 3 — Fix, test, and commit

```sh
git add <files>
git commit -m "fix: <description>"
```

### 4 — Tag the new release

```sh
git tag -a v1.0.1 -m "Hotfix: <description>"
git push origin v1.0.1
```

### 5 — Back-merge to master

The fix must also land on `master` so it is not lost in the next regular release.

- **Small fix:** cherry-pick the commit onto `master`.
- **Complex fix:** merge the hotfix branch into `master`.

## Publishing the CQL Language Server

### SNAPSHOT publishing (automated)

SNAPSHOT builds are published automatically by CI on every push to `master` via
`.github/workflows/build.yml`. No manual action is needed.

The workflow verifies the version ends in `-SNAPSHOT` before deploying, then runs:

```sh
./mvnw --batch-mode --no-transfer-progress --update-snapshots deploy -Ppackage
```

The `package` profile attaches sources, Dokka Javadoc jars, and JaCoCo coverage. CI
credentials (`OSSRH_USERNAME` / `OSSRH_TOKEN`) are configured as repository secrets.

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
