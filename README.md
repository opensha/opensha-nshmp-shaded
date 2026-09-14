# OpenSHA NSHMP-lib Shaded Artifacts

This project builds shaded/ASM-transformed versions of [nshmp-lib](https://code.usgs.gov/ghsc/nshmp/nshmp-lib) (and the smaller `nshmp-gmm` subset) for use in OpenSHA projects. This removes confusion between similarly-named classes between the two projects (many `nshmp-lib` classes were originally copied and modified from OpenSHA).

## Requirements

The published shaded artifacts require **Java 21 or later** at runtime. The shaded bytecode level is inherited from the upstream `nshmp` jars (currently Java 21) and is preserved unchanged by the ASM relocation — the transformer renames and relocates classes but does not recompile them, so there is no `--release` lever to lower the published bytecode. Building also requires Java 21 (the Gradle toolchain is set to 21, and Gradle 9 itself requires Java 17+ to run).

The shading affects every class under the `gov.usgs.earthquake.nshmp` package:

```text
gov.usgs.earthquake.nshmp
```

is relocated beneath:

```text
org.opensha.nshmp.shaded
```

Each top-level class name is prefixed with `Nshmp`. Nested and anonymous class suffixes are retained under the renamed outer class.

Examples:

```text
gov.usgs.earthquake.nshmp.gmm.Gmm
    -> org.opensha.nshmp.shaded.gmm.NshmpGmm

gov.usgs.earthquake.nshmp.gmm.GmmInput
    -> org.opensha.nshmp.shaded.gmm.NshmpGmmInput

gov.usgs.earthquake.nshmp.gmm.GmmInput$Builder
    -> org.opensha.nshmp.shaded.gmm.NshmpGmmInput$Builder

gov.usgs.earthquake.nshmp.calc.Site
    -> org.opensha.nshmp.shaded.calc.NshmpSite

gov.usgs.earthquake.nshmp.geo.Location
    -> org.opensha.nshmp.shaded.geo.NshmpLocation
```

Classes outside `gov/usgs/earthquake/nshmp/` are copied unchanged. The transformer rewrites bytecode references with ASM remapping rather than raw class-file string replacement.

## Shaded Artifacts

We shade both the full `nshmp-lib` and `nshmp-gmm` artifacts. The shaded artifact naming convention is:

```text
upstream ghsc:nshmp-gmm:<nshmpVersion>
    -> org.opensha:opensha-nshmp-gmm:<nshmpVersion>-opensha.<transformRevision>

upstream ghsc:nshmp-lib:<nshmpVersion>
    -> org.opensha:opensha-nshmp-lib:<nshmpVersion>-opensha.<transformRevision>
```

Both shaded artifacts are published to the [Maven Central Repository](https://central.sonatype.com/) under the `org.opensha` namespace:

```text
org.opensha:opensha-nshmp-gmm:<version>
org.opensha:opensha-nshmp-lib:<version>
```

Gradle (Groovy DSL):

```groovy
implementation 'org.opensha:opensha-nshmp-gmm:1.8.4-opensha.1'
implementation 'org.opensha:opensha-nshmp-lib:1.8.4-opensha.1'
```

Gradle (Kotlin DSL):

```kotlin
implementation("org.opensha:opensha-nshmp-gmm:1.8.4-opensha.1")
implementation("org.opensha:opensha-nshmp-lib:1.8.4-opensha.1")
```

Maven:

```xml
<dependency>
    <groupId>org.opensha</groupId>
    <artifactId>opensha-nshmp-gmm</artifactId>
    <version>1.8.4-opensha.1</version>
</dependency>
<dependency>
    <groupId>org.opensha</groupId>
    <artifactId>opensha-nshmp-lib</artifactId>
    <version>1.8.4-opensha.1</version>
</dependency>
```

The publication block attaches the transformed binary jars, transformed source jars, and generated Javadoc jars. It defines the shared POM metadata used by both the local file-based Maven test repository and Maven Central publishing. The metadata uses `org.opensha` coordinates, points to the `opensha-nshmp-shaded` project URL, identifies OpenSHA contributors as the placeholder developer entry, and declares the upstream NSHMP public-domain/CC0 license.

Dependency metadata is deliberately limited to the external runtime libraries that the shaded artifacts still reference. `opensha-nshmp-gmm` declares Guava; `opensha-nshmp-lib` declares Guava and Gson. The shaded artifacts must not declare dependencies on the original unshaded `ghsc:nshmp-gmm` or `ghsc:nshmp-lib` artifacts.

The transformed binary and source jars include copies of the upstream `nshmp-lib` license and disclaimer under `META-INF/nshmp-lib/`.

`check` validates that the Guava and Gson versions configured for the shaded `opensha-nshmp-lib` POM still match the upstream `nshmp-lib` POM. This is intended to catch dependency metadata changes when upgrading `nshmpVersion`. The `opensha-nshmp-gmm` POM intentionally declares Guava even though the upstream `nshmp-gmm` POM is empty, because the GMM artifact bytecode directly references Guava classes.

See [Publishing workflow](#publishing-workflow) for how the shaded artifacts are published to Maven Central.

## Transformer Behavior

The transformer scans the full input jar before writing output, builds a complete source-to-target class map, and fails if two source classes map to the same target name.

For each jar:

- All `gov/usgs/earthquake/nshmp/` class entries are written to their relocated paths.
- Field names and method names are preserved.
- Class attributes, annotations, generic signatures, nests, permitted subclasses, enclosing-method metadata, and inner-class metadata are remapped by ASM.
- Ordinary non-class resources are copied.
- Text resources likely to contain class names, including `META-INF/services`, `.properties`, `.xml`, `.json`, and `.txt`, are rewritten.
- Signed-jar metadata entries ending in `.SF`, `.RSA`, or `.DSA` are removed.
- Output entries are sorted and timestamped deterministically.
- Duplicate output entries fail the build.

`package-info.class` is relocated without an added `Nshmp` class prefix.
`module-info.class` under the NSHMP package is treated as unsupported and fails explicitly.

Source jars are transformed separately with the same naming policy. Java source paths are relocated and top-level `.java` filenames are prefixed with `Nshmp`; package declarations, imports, fully-qualified references, static imports, and same-package NSHMP type references are rewritten to match the shaded bytecode. The transformed source jars are intended for IDE source navigation once these artifacts are published through Maven metadata.

Javadocs are generated from the transformed sources and packaged as Maven `javadoc` classifier jars. Doclint is disabled for this generation so upstream documentation warnings do not block artifact creation.

## Versioning

Versions are configured in `gradle.properties`:

```text
nshmpVersion = 1.8.4
transformRevision = 1
```

The transformed artifact version is:

```text
<nshmpVersion>-opensha.<transformRevision>
```

For example:

```text
1.8.4-opensha.1
```

Increment `transformRevision` when the transformation process, metadata, or packaging changes without changing the upstream `nshmp-lib` version.

## Building Jars

Build both transformed jars:

```bash
./gradlew transformNshmpGmmJar transformNshmpLibJar
```

This writes:

```text
build/transformed/opensha-nshmp-gmm-1.8.4-opensha.1.jar
build/transformed/opensha-nshmp-lib-1.8.4-opensha.1.jar
```

These tasks resolve the upstream `nshmp-lib` artifacts and transform only the selected input jars. Upstream dependencies are not embedded into the transformed jars.

Build transformed source jars:

```bash
./gradlew transformNshmpGmmSourcesJar transformNshmpLibSourcesJar
```

This writes:

```text
build/transformed/opensha-nshmp-gmm-1.8.4-opensha.1-sources.jar
build/transformed/opensha-nshmp-lib-1.8.4-opensha.1-sources.jar
```

Build generated Javadoc jars:

```bash
./gradlew nshmpGmmJavadocJar nshmpLibJavadocJar
```

This writes:

```text
build/transformed/opensha-nshmp-gmm-1.8.4-opensha.1-javadoc.jar
build/transformed/opensha-nshmp-lib-1.8.4-opensha.1-javadoc.jar
```

## Local Maven Testing

Publish the transformed binary, source, and Javadoc jars to a local file-based Maven repository:

```bash
./gradlew publishToLocalTestMaven
```

This writes Maven metadata and artifacts under:

```text
build/local-maven/
```

Sibling OpenSHA checkouts can then resolve the shaded artifacts by Maven coordinates from this local repository:

```text
org.opensha:opensha-nshmp-gmm:1.8.4-opensha.1
org.opensha:opensha-nshmp-lib:1.8.4-opensha.1
```

This is the preferred local test workflow when you want Gradle and IDE tooling to discover the transformed `-sources.jar` files. It publishes unsigned artifacts to the local file repository only; GPG signing and Maven Central publishing are gated on `releaseVersion` and do not run here. See [Publishing workflow](#publishing-workflow) for the remote release path.

## Publishing workflow

Releases are published to the Maven Central Repository **staging** area by the `publish-release` GitHub Actions workflow, then released to Maven Central via the [Central Portal](https://central.sonatype.com). Releases go out under the `org.opensha` namespace. The setup mirrors the `MPJTaskCalculator` publish workflow.

### Prerequisites (one-time)
* **Maven Central account** with the `org.opensha` namespace verified, and a **user token** (central.sonatype.com → Profile → User Token).
* **A GPG signing key**, with its public key published to a keyserver (Maven Central validates artifact signatures against keyservers):
  ```
  gpg --list-secret-keys --keyid-format long        # note the key ID
  gpg --keyserver keys.openpgp.org --send-keys <keyId>
  gpg --keyserver keyserver.ubuntu.com --send-keys <keyId>
  ```
* Export the armored private key (paste this into the `GPG_KEY_CONTENTS` secret):
  ```
  gpg --export-secret-keys --armor <keyId>
  ```
* Add the following **repository secrets** (repo → Settings → Secrets and variables → Actions):
  | Secret | Value |
  | --- | --- |
  | `MAVEN_CENTRAL_USERNAME` | Maven Central user token username |
  | `MAVEN_CENTRAL_PASSWORD` | Maven Central user token password |
  | `GPG_KEY_CONTENTS` | Armored GPG private key from the export above |
  | `SIGNING_KEY_ID` | Last 8 hex chars of the GPG key ID |
  | `SIGNING_PASSWORD` | GPG key passphrase |

### Publishing a release
1. Tag the release on GitHub (e.g. `v1.8.4-opensha.1`).
2. Invoke the `publish-release` workflow, passing the version tag. Go to [the workflow page here](https://github.com/opensha/opensha-nshmp-shaded/actions/workflows/publish-release.yml) (or click on its name in the left sidebar of the Actions tab, do not click on a prior run). This builds and GPG-signs the transformed binary, source, and Javadoc jars and uploads them to the Maven Central staging area. The artifacts are not released automatically.
3. Review the staged deployment at https://central.sonatype.com/publishing/deployments, then **Publish** it (this runs Central's validation checks). Both `org.opensha:opensha-nshmp-gmm` and `org.opensha:opensha-nshmp-lib` propagate to Maven Central within ~30 minutes to a few hours.

> The `releaseVersion` project property injected by the workflow both sets the published version and gates the `publishToMavenCentral` + `signAllPublications` configuration in `build.gradle`, so ordinary local builds and `publishToLocalTestMaven` remain unsigned and keyless.

## Validation

Run the standard verification suite:

```bash
./gradlew check
```

This runs:

- `test`: unit tests for representative mappings, jar structure, resource rewriting, signature metadata removal, and class loading.
- Jar structure tests also verify that the upstream `nshmp-lib` license and disclaimer are included in transformed binary and source jars.
- `compileNshmpGmmTransformedSources` and `compileNshmpLibTransformedSources`: compile the transformed source trees to catch source-rewrite regressions before source or Javadoc jars are published.
- `validateUpstreamLibDependencyMetadata`: verifies that the generated full-library POM dependency versions match the upstream `nshmp-lib` POM.
- `validateGmmLibConsistency`: verifies that transformed classes common to the GMM-only and full-library jars are byte-for-byte identical.
- `validateGmmEquivalence`: compares representative original and transformed GMM calculations for identical branch weights, means, and sigmas.

The validation tasks build and inspect jars under `build/transformed`. They do not copy jars into any consumer project.
