# jbmc-musl-builds

Static **musl/Alpine Linux x64** builds of [`jbmc`](https://github.com/diffblue/cbmc)
(CBMC's Java Bounded Model Checker), published as GitHub release assets for
[bmc4j](https://github.com/bmc4j/bmc4j) to consume.

## Why this repo exists

Upstream CBMC publishes **only glibc artifacts** (the Windows `.msi`, the Ubuntu
`.deb`s, the Homebrew bottles). There is **no musl/Alpine or static-Linux
release**, and CBMC is not packaged in Alpine's repos. A glibc-linked `jbmc`
cannot exec under musl — the dynamic linker emits a confusing "not found" — so
Alpine consumers of bmc4j's bundled engine had nothing to run.

bmc4j's engine philosophy is that every per-platform engine jar is assembled by
**fetching a prebuilt, SHA-256-verified artifact** — never by compiling a binary
inside bmc4j's own CI. To keep the musl leg consistent with that, the C++ build
lives **here**, not in bmc4j. bmc4j just fetches the release asset this repo
produces and verifies its SHA-256, exactly like the glibc platforms.

## What a build produces

The `build` workflow runs in an `alpine:3.20` container and:

1. Clones CBMC at the **exact pinned commit** and asserts `HEAD` matches it (the
   commit SHA is the integrity anchor — git objects are content-addressed).
2. Builds `jbmc` statically (`make -C jbmc/src LINKFLAGS=-static jbmc.dir`) with
   the host musl toolchain, so the binary has **no apk runtime dependencies**.
3. Reuses the architecture-independent `core-models.jar` from the
   integrity-pinned glibc `.deb` (pure JVM bytecode, identical across platforms).
4. **Smoke-tests the binary in-job**: runs it on a freshly compiled trivial class
   and asserts `VERIFICATION SUCCESSFUL` on the real musl C library.
5. Packages `bin/jbmc` + `lib/core-models.jar` (in bmc4j's extractor layout,
   `jbmc/linux-x64-musl/{bin,lib}`) as `jbmc-<version>-linux-x64-musl.tar.gz`,
   computes its SHA-256, and uploads both as assets of a GitHub **release**.

## Cutting a new build

1. Open **Actions → build → Run workflow**.
2. Inputs:
   - `cbmc_ref` — the immutable CBMC commit SHA to build (default: the
     `cbmc-6.9.0` commit).
   - `cbmc_version` — the version string the built `jbmc` must report (asserted
     by the smoke test).
   - `release_tag` — the release tag to create/update (e.g. `cbmc-6.9.0-musl-r1`;
     bump the `-rN` suffix for a rebuild of the same CBMC version).
3. When it finishes, the release carries the `.tar.gz` and its `.sha256`. Copy
   the SHA-256 into bmc4j's `engine-jars.yml` musl leg, alongside the release
   asset URL.

## Notes

- The build is `workflow_dispatch` only — it's a multi-minute C++ compile run
  deliberately once per CBMC bump, not on every push.
- The `library` target in CBMC's `java_bytecode` Makefile builds
  `core-models.jar` from a submodule with Maven + JDK 8 *iff that submodule
  directory exists*. We don't build the model jar here, so the workflow removes
  `lib/java-models-library` to keep that target a clean no-op (its presence +
  the missing `mvn` was the original `Error 127`).
