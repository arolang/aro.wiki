# Linux Deployment: `--static`, `--dynamic` and `--target linux-musl`

Native binaries produced by `aro build` need the Swift runtime and Foundation
from somewhere. On a fresh Linux machine without a Swift install, a binary that
expects to find them on the host refuses to start:

```
./MyApp: error while loading shared libraries: libswiftCore.so: cannot open shared object file: No such file or directory
```

`aro build` offers three ways to deploy — choose based on how much you control
the target machine. The per-platform contract behind them is on
[Static Binaries](Guide-Static-Binaries).

## The Three Modes

| Flag | What it does | Output | Needs on the target |
|------|--------------|--------|---------------------|
| `--static` *(default)* | Links Swift, Foundation and libgit2 from static archives (libstdc++ and libz too, when the host has their archives). | One file. | glibc, `libcurl4`, `ca-certificates` — no Swift. |
| `--dynamic` | Links the Swift runtime as `.so`s, embeds `rpath=$ORIGIN`, and copies every required Swift/Foundation `.so` next to the binary. | A directory: `myapp/{myapp, libswiftCore.so, libFoundation.so, …}`. | glibc, the system C libraries listed below, libgit2. |
| `--target linux-musl` | Links against the Swift Static Linux SDK: musl libc, Swift and full Foundation, all as archives. | One file, `ldd`: *not a dynamic executable*. | **Nothing.** Runs on `FROM scratch`. |

`--static` applies whenever you pass none of these. `--static` and `--dynamic`
are mutually exclusive (`Error: --static and --dynamic are mutually exclusive.`),
and `--dynamic` cannot be combined with `--target linux-musl`.

```bash
aro build ./MyApp                             # static (default)
aro build ./MyApp --dynamic                   # bundled .so directory
aro build ./MyApp --target linux-musl         # fully static, this CPU
aro build ./MyApp --target x86_64-linux-musl  # fully static, x86_64 (also from a Mac)
aro build ./MyApp --target aarch64-linux-musl # fully static, arm64
```

### Other build flags

`aro build` also accepts:

| Flag | Effect |
|------|--------|
| `-o, --output <name>` | Output binary name (bare name resolves in-place; a path builds out-of-place). |
| `--optimize` | Enable optimizations (`-O2 -flto=thin`). |
| `--size` | Optimize for size (`-Os`) instead of speed. |
| `--strip` | Strip symbols from the binary. |
| `--release` | Shorthand for `--optimize --size --strip`. |
| `--check-toolchain` | List the tools and archives the build (for `--target`) needs and where each was found, then exit; `1` if something is missing. |
| `-v, --verbose` | Verbose logging (prints the Swift library path, link mode, and each bundled `.so`). |
| `--keep-intermediate` | Keep the `.ll` / `.o` intermediates under `<app>/.build/`. |
| `--emit-llvm` | Emit LLVM IR text instead of a binary. |

(`--sign`, `--notarize` and `--hardened-runtime` exist too, but are macOS-only —
see [Static Binaries § Signing](Guide-Static-Binaries#signing-and-notarisation).)

## When To Pick Which

### Pick `--target linux-musl` when

- You want one file that runs anywhere Linux runs: `scratch`, alpine, distroless,
  debian-slim, an arbitrary VM — with nothing installed.
- You build on a Mac and deploy to Linux. The musl target is a true cross build.
- You want the smallest possible container image (`scratch` + CA roots).

### Pick `--static` when

- The target is a glibc system where you can rely on `libcurl4` and
  `ca-certificates` (or you ship the `aro-runtime` image).
- You want a single file without setting up the Static Linux SDK.

### Pick `--dynamic` when

- The host already carries the Swift runtime, and you deploy far more often than
  you install it — the binary is substantially smaller.
- You need to load plugins installed **after** the build. A fully static binary
  cannot `dlopen`; see [Plugins](#plugins).

---

## `--target linux-musl`

Fully static: musl libc, the Swift runtime, Foundation (Networking and XML
included), libcurl, libxml2, OpenSSL, zlib and libc++ all end up inside the
binary. Verified on `FROM scratch`, `alpine:3.20` and `debian:bookworm-slim`
with nothing installed.

```bash
$ aro build ./MyApp --target linux-musl --strip
$ ldd MyApp/MyApp
        not a dynamic executable
```

It needs, for each target CPU, the Swift Static Linux SDK, a musl
`libARORuntime.a`, a musl `libgit2.a`, plus `llc` (LLVM 20), clang and
`ld.lld`. The quickest route is the release asset `aro-musl-sdk-linux.tar.gz`,
which carries all three archives for x86_64 and aarch64 (the SDK in its
link-only form) — unpack it over the aro install prefix, and the build machine
needs no Swift toolchain at all:

```bash
sudo tar xzf aro-musl-sdk-linux.tar.gz -C /usr/local   # aro at /usr/local/bin/aro
sudo apt-get install -y lld                             # /usr/bin/ld.lld (or set ARO_LLD)
aro build --check-toolchain --target linux-musl ./MyApp
aro build ./MyApp --target linux-musl
```

### Cross-compiling from macOS

Objects are emitted for the target triple, so the same command works on a Mac:

```bash
brew install llvm@20 lld          # llc, clang, ld.lld (Apple ships no ELF linker)
aro build --check-toolchain --target aarch64-linux-musl ./MyApp
aro build ./MyApp --target aarch64-linux-musl --strip
```

It also works from one Linux CPU to the other. Installing the full SDK from
swift.org (`swift sdk install <url> --checksum <sha256>`, bundle
`swift-<ver>-RELEASE_static-linux-0.1.0.artifactbundle.tar.gz`), the lookup
order for every piece, and the environment overrides (`ARO_SWIFT_SDK`,
`ARO_MUSL_LIB_PATH`, `ARO_LIBGIT2_STATIC_MUSL`, `ARO_MUSL_CC`, `ARO_LLD`) are on
[Static Binaries](Guide-Static-Binaries#linux-fully-static---target-linux-musl).

---

## `--static`

Swift, Foundation and libgit2 are linked in. libstdc++ and libz are linked from
archives when the host has them. What stays dynamic:

```
libc  libm  libpthread  libdl  libcurl
```

So the binary runs on `debian:bookworm-slim` with:

```bash
apt-get install -y --no-install-recommends libcurl4 ca-certificates
```

No Swift is installed, and no rpath points back at the build machine.

### How it links

Swift ships static archives next to its dynamic libraries. `findSwiftLibPath`
resolves the dynamic dir — typically `/usr/share/swift/usr/lib/swift/linux` (or
`/usr/lib/swift/linux`); `SWIFT_LIB_PATH` overrides it. The static sibling is
derived by rewriting `/swift/linux` → `/swift_static/linux`. It holds the Swift
runtime archives **and** Foundation's: `libFoundation.a`,
`libFoundationEssentials.a`, `libFoundationNetworking.a`, `libFoundationXML.a`,
`lib_FoundationICU.a`, `libCoreFoundation.a`, `libdispatch.a` and the rest.
The linker (clang on Linux) puts all of them inside the
`-Wl,-Bstatic … -Wl,-Bdynamic` bracket, leaving only the C runtime and libcurl
outside it.

If `swift_static/linux/libswiftCore.a` is missing (some minimal Swift installs
strip it), `--static` **refuses** with a message saying so. Install the static
stdlib for your toolchain, point `SWIFT_LIB_PATH` at one that has it, or use
`--dynamic` if a binary that resolves Swift from the host is what you want.

---

## `--dynamic`

```bash
$ aro build ./MyApp --dynamic
$ ls MyApp/
MyApp                          libFoundationNetworking.so   libswift_Concurrency.so
libBlocksRuntime.so            libdispatch.so               libswift_RegexParser.so
libFoundation.so               libicudataswift.so           libswift_StringProcessing.so
libFoundationEssentials.so     libicui18nswift.so           libswiftCore.so
libicuucswift.so               libswiftDispatch.so          libswiftGlibc.so
libswiftSwiftOnoneSupport.so   …
$ tar czf MyApp.tar.gz MyApp/
$ scp MyApp.tar.gz target:
$ ssh target 'tar xzf MyApp.tar.gz && ./MyApp/MyApp'
```

The bundler copies the Swift core libraries, the Foundation trio
(`libFoundation`, `libFoundationEssentials`, `libFoundationNetworking`),
`libdispatch`, and the ICU libraries (`libicudataswift`, `libicui18nswift`,
`libicuucswift`), resolving symlinks so real files land next to the binary. The
exact filenames may carry SONAME version suffixes (e.g. `libFoundation.so.6`)
depending on the toolchain. The binary carries `rpath=$ORIGIN`, so the loader
picks the bundled runtime up from the binary's own directory.

What is **not** bundled comes from the target system: libc and friends,
`libstdc++`, `libz`, `libcurl` (Foundation's networking), and `libgit2` (from
the distribution's `libgit2.so`). On `debian:bookworm-slim`:

```bash
apt-get install -y --no-install-recommends libcurl4 libgit2-1.5 libstdc++6 zlib1g ca-certificates
```

### Inspecting dependencies with `ldd`

```bash
$ ldd MyApp/MyApp
    libswiftCore.so => ./MyApp/libswiftCore.so (0x...)      # bundled ($ORIGIN)
    libFoundation.so => ./MyApp/libFoundation.so (0x...)    # bundled ($ORIGIN)
    libgit2.so.1.5 => /usr/lib/x86_64-linux-gnu/libgit2.so.1.5
    libstdc++.so.6 => /usr/lib/x86_64-linux-gnu/libstdc++.so.6
    …
    libSomething.so => not found                            # <- missing on target
```

Any `not found` line is a library you must install (or, for a Swift/Foundation
`.so`, re-run `--dynamic` so it gets bundled).

---

## Plugins

Native plugins (Swift, Rust, C/C++) present when `aro build` runs are compiled
to objects and **baked into** the binary in `--static` and `--target
linux-musl`; under musl they are rebuilt for the target. Python plugins are
refused under musl, and need `ARO_STATIC_PYTHON` for a glibc `--static` build.

A plugin installed **after** the build can only be loaded by a binary that can
`dlopen` — build with `--dynamic`. A musl binary has no dynamic loader, and says
so when asked to load one. Details: [Static Binaries § Plugins under musl](Guide-Static-Binaries#plugins-under-musl).

## Build-Host Requirements

`aro build` (native compilation) needs **LLVM 20** and **Clang 20** on the build
host — the interpreter (`aro run`) does not. The musl target additionally needs
`ld.lld`, found beside clang, on `PATH`, or via `ARO_LLD`. On Ubuntu/Debian:

```bash
wget https://apt.llvm.org/llvm.sh && chmod +x llvm.sh
sudo ./llvm.sh 20
sudo apt-get install -y llvm-20-dev clang-20
sudo apt-get install -y lld        # only for --target linux-musl: provides ld.lld
```

The build reads `llc` and `clang` from standard locations (`/usr/bin/clang`,
`/usr/bin/llc`, PATH). `SWIFT_LIB_PATH` overrides the Swift library directory
used for glibc linking and `--dynamic` bundling. (The `LLVM_PATH` environment
variable is only consulted when building the ARO toolchain itself from source
via `swift build`, not by `aro build`.)

Run `aro build --check-toolchain [--target <t>] ./MyApp` to see what was found
and what is missing.

## Docker

There are two runtime images, one per Linux contract:

| Image | Base | Carries | For |
|---|---|---|---|
| `aro-runtime` (`docker/runtime`) | `debian:bookworm-slim` | `libcurl4`, `ca-certificates`, `libstdc++6`, `libatomic1` — no Swift | glibc `--static` output |
| `aro-runtime-static` (`docker/runtime-static`) | `scratch` | `/etc/ssl/certs/ca-certificates.crt` | `--target linux-musl` output |

### Fully static on `scratch`

A musl binary brings everything itself and needs exactly one file from outside —
the CA roots its statically linked libcurl verifies HTTPS peers against. That
is all `aro-runtime-static` contains:

```dockerfile
FROM ghcr.io/arolang/aro-buildsystem:latest AS builder
WORKDIR /app
COPY . .
RUN aro build . --target linux-musl --strip

FROM ghcr.io/arolang/aro-runtime-static:latest     # scratch + TLS roots
COPY --from=builder /app/app /app
ENTRYPOINT ["/app"]
```

The builder needs the musl pieces (see [above](#--target-linux-musl)); run
`aro build --check-toolchain --target linux-musl .` in it if the build refuses.
The runtime stage is equivalent to:

```dockerfile
FROM alpine:3.20 AS certs
RUN apk add --no-cache ca-certificates

FROM scratch
COPY --from=certs /etc/ssl/certs/ca-certificates.crt /etc/ssl/certs/ca-certificates.crt
COPY --from=builder /app/app /app
ENTRYPOINT ["/app"]
```

Because the musl build is a cross build, you can also build the binary on your
Mac and only `COPY` it into the image.

### glibc `--static` on `aro-runtime`

```dockerfile
FROM ghcr.io/arolang/aro-buildsystem:latest AS builder
WORKDIR /app
COPY . .
RUN aro build . --optimize        # --static is the default

FROM ghcr.io/arolang/aro-runtime:latest
WORKDIR /app
COPY --from=builder /app/app ./app
CMD ["./app"]
```

### `--dynamic` on debian-slim

```dockerfile
FROM ghcr.io/arolang/aro-buildsystem:latest AS builder
WORKDIR /app
COPY . .
RUN aro build . --dynamic --optimize

FROM debian:bookworm-slim
RUN apt-get update && apt-get install -y --no-install-recommends \
        libcurl4 libgit2-1.5 libstdc++6 zlib1g ca-certificates && \
    rm -rf /var/lib/apt/lists/*
WORKDIR /app
COPY --from=builder /app/app /app/
COPY --from=builder /app/lib*.so* /app/
CMD ["/app/app"]
```

## See Also

- [Static Binaries](Guide-Static-Binaries): the per-platform contract, the musl SDK, cross builds, plugins, macOS signing.
- [ARO-0093 — Standalone Binary Contract](https://github.com/arolang/aro/blob/main/Proposals/ARO-0093-standalone-binaries.md): the specification.
- [ARO-0009 — Native Compilation](https://github.com/arolang/aro/blob/main/Proposals/ARO-0009-native-compilation.md): the specification behind `aro build`.
- [GitLab #226](https://git.ausdertechnik.de/arolang/aro/-/issues/226): the bug report that motivated the link modes.
