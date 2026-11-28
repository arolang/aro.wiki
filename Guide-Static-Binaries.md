# Static Binaries

What `aro build` promises about the binary it produces, per platform. "Static"
cannot mean the same thing everywhere — Apple does not support a static
`libSystem`, and Windows ships the Swift runtime only as DLLs — so the contract
is stated for each platform rather than inferred from one word.

The specification is [ARO-0093 — Standalone Binary Contract](https://github.com/arolang/aro/blob/main/Proposals/ARO-0093-standalone-binaries.md).
For the Linux deployment trade-offs and Docker recipes, see
[Linux Deployment](Guide-Linux-Deployment).

## At a Glance

| Build | Platform | What the binary depends on at run time |
|---|---|---|
| `aro build` / `--static` *(default)* | macOS | System libraries only (`/usr/lib`, `/System/Library`), on a stated minimum macOS |
| `aro build` / `--static` *(default)* | Linux (glibc) | libc, libm, libpthread, libdl and libcurl — Swift, Foundation and libgit2 are inside |
| `aro build --dynamic` | macOS | System libraries + libgit2 copied beside the binary |
| `aro build --dynamic` | Linux (glibc) | The Swift runtime `.so`s copied beside the binary (`rpath=$ORIGIN`), plus the system's libgit2 |
| `aro build --target linux-musl` | Linux, built from Linux **or macOS** | **Nothing.** `ldd` prints `not a dynamic executable` |
| any | Windows | `aro build` does not run on Windows yet |

```bash
aro build ./MyApp                                  # --static, the default
aro build ./MyApp --dynamic                        # smaller; a directory, not a file
aro build ./MyApp --target linux-musl              # fully static Linux, this CPU
aro build ./MyApp --target aarch64-linux-musl      # …for another CPU, also from a Mac
aro build --check-toolchain --target linux-musl ./MyApp   # what that build needs
```

`--static` and `--dynamic` are mutually exclusive, and `--dynamic` is refused
together with `--target linux-musl` (the Static Linux SDK ships only archives,
so the flag could not be honoured). Both refusals name what you typed.

---

## Linux, fully static: `--target linux-musl`

The one configuration in which "static" means what the word says. The binary is
linked against the Swift Static Linux SDK — musl libc, the Swift runtime and
**full Foundation** (Networking and XML included), each as an archive, together
with the C libraries Foundation reaches (libcurl, libxml2, OpenSSL, zlib,
libc++). It has no dynamic dependencies at all, and runs on `FROM scratch`,
`alpine:3.20` and `debian:bookworm-slim` with nothing installed — HTTPS
included, given CA roots to verify against.

```
$ aro build ./MyApp --target linux-musl --strip
$ ldd MyApp/MyApp
        not a dynamic executable
```

### Targets

| `--target` | Builds for |
|---|---|
| `linux-musl` | the host CPU |
| `x86_64-linux-musl` (alias `amd64-linux-musl`) | `x86_64-swift-linux-musl` |
| `aarch64-linux-musl` (alias `arm64-linux-musl`) | `aarch64-swift-linux-musl` |

A misspelled target is an error — `--target linux_musl` does not quietly mean
"native".

### Cross builds

Objects are emitted for the target, not the host:
`llc -mtriple=<arch>-unknown-linux-musl` produces ELF on any machine, and clang
drives `ld.lld` against the SDK's sysroot for the link. Nothing of the host
enters the binary, so the same command works **from macOS** and from the other
Linux CPU. A binary built on an Apple-silicon Mac runs in a `scratch` or alpine
container.

```
  *.aro --> LLVM IR --> llc -mtriple=<arch>-unknown-linux-musl --> app.o (ELF)
                                                                      |
  Static Linux SDK  <arch>-swift-linux-musl                           |
    musl libc, Swift runtime, Foundation (+Networking, XML),          v
    libcurl, libxml2, OpenSSL, zlib, libc++  (all .a)  ---------> clang + ld.lld
  libARORuntime.a   built for <arch>-swift-linux-musl  --------->     |
  libgit2.a         built for musl / <arch>            --------->     v
                                                         app (not a dynamic
                                                              executable)
```

On macOS, `ld.lld` comes from Homebrew — Apple's toolchain has no ELF linker:

```bash
brew install lld
```

### What the build needs

For each target CPU:

| Piece | Where it comes from |
|---|---|
| The Swift Static Linux SDK | swift.org, or the link-only copy in `aro-musl-sdk-linux.tar.gz` |
| A musl `libARORuntime.a` | `aro-musl-sdk-linux.tar.gz`, or built from a checkout |
| A musl `libgit2.a` | `aro-musl-sdk-linux.tar.gz`, or built from a checkout |
| `llc` (LLVM 20), clang, `ld.lld` | your package manager (`brew install llvm@20 lld` on macOS) |

A glibc build of any of the three archives is **never** substituted. A missing
piece is a hard error that names the command producing it, rather than a build
that silently hands back a glibc-linked binary.

#### Easiest: the release asset

Every release ships `aro-musl-sdk-linux.tar.gz`: the musl `libARORuntime.a` and
`libgit2.a` for x86_64 and aarch64, plus the link-only part of the Static Linux
SDK. Download it from the [releases page](https://github.com/arolang/aro/releases)
and unpack it over the aro install prefix — the directory that holds `bin/aro`,
or the directory `aro` itself sits in:

```bash
# aro installed as /usr/local/bin/aro
curl -L <release-url>/aro-musl-sdk-linux.tar.gz | sudo tar xz -C /usr/local
```

It lands in `<prefix>/lib/aro/<triple>/` and `<prefix>/lib/aro/swift-sdk/<triple>/`,
which is where `aro build` looks. The prefix is derived from the real location
of the `aro` executable with symlinks resolved — for a Homebrew install that is
the keg, `$(brew --prefix aro)`, not `/opt/homebrew`. Unpacked anywhere else,
the environment overrides below point at the pieces. An application CI box then needs only `aro`,
clang, `ld.lld` and `llc` — **no Swift toolchain**.

#### Or: the full SDK from swift.org

swift.org publishes the SDK as
`swift-<ver>-RELEASE_static-linux-0.1.0.artifactbundle.tar.gz`. The bundle
version has been `0.1.0` since Swift 6.2.4 (it was `0.0.1` before that), so a
URL guessed with the old suffix finds nothing. Take the URL and checksum from
[swift.org's release index](https://www.swift.org/api/v1/install/releases.json):

```bash
swift sdk install <url> --checksum <sha256>

# or download first — installing from a file needs no checksum
swift sdk install ./swift-<ver>-RELEASE_static-linux-0.1.0.artifactbundle.tar.gz
```

The full SDK is about 2 GB; most of that is what `swift build` needs and
`aro build` does not. With it installed, the musl runtime archive and libgit2 can
be built from a checkout of ARO:

```bash
Scripts/build-static-libgit2.sh --musl --arch <arch>

PKG_CONFIG_PATH=$PWD/Vendor/libgit2-musl/<arch>/lib/pkgconfig \
  swift build -c release --swift-sdk <arch>-swift-linux-musl --product ARORuntime
```

### Where each piece is looked up

First match wins. `<triple>` is `<arch>-swift-linux-musl`.

```
  piece              looked up in
  -----------------  ---------------------------------------------------
  Static Linux SDK   ARO_SWIFT_SDK
                     ~/.swiftpm/swift-sdks
                     ~/Library/org.swift.swiftpm/swift-sdks     (macOS)
                     ~/.config/swiftpm/swift-sdks
                     <prefix>/lib/aro/swift-sdk/<triple>/       (link-only)
  libARORuntime.a    ARO_MUSL_LIB_PATH
                     <prefix>/lib/aro/<triple>/libARORuntime.a
                     .build/<triple>/{release,debug}/
  libgit2.a          ARO_LIBGIT2_STATIC_MUSL
                     <prefix>/lib/aro/<triple>/libgit2.a
                     Vendor/libgit2-musl/<arch>/lib/libgit2.a
```

`ARO_MUSL_CC` names a different clang driver and `ARO_LLD` a different
`ld.lld`. All of them are listed in
[Environment Variables](Reference-Environment-Variables#building-and-linking).

### `--check-toolchain`

```bash
aro build --check-toolchain --target aarch64-linux-musl ./MyApp
```

Lists every tool and archive a build for that target needs, where each was
found, and how to get the ones that are missing, then exits — with status `1`
if a required piece is missing. Without `--target` it checks the native build.
It is the first thing to run when a musl build refuses.

### Plugins under musl

A self-contained binary cannot load a shared object, so the plugin contract has
two halves:

- **Plugins present when `aro build` runs are baked in.** Native plugins are
  compiled to object files, their ABI symbols renamed to avoid collisions, and
  linked into the executable. Under musl they are **rebuilt for the target** —
  host-built objects are never reused:

  | Plugin | Built for musl with |
  |---|---|
  | Swift | `swift build --swift-sdk <arch>-swift-linux-musl` |
  | Rust | `cargo rustc --target <arch>-unknown-linux-musl --crate-type=staticlib` (needs `rustup target add <arch>-unknown-linux-musl`) |
  | C / C++ | clang `--target=<arch>-unknown-linux-musl --sysroot=<sdk>` |
  | Python | **refused** by name before anything links: CPython and its C extensions are glibc builds, and there is no `dlopen` to load them with |

- **Plugins installed after the build need a build that can `dlopen`** —
  `--dynamic`, on the native target. Under musl there is no libdl and no dynamic
  linker in the process. The error says so and names the build mode, because
  that, not the plugin, is what has to change.

---

## Linux, glibc: `--static` (the default)

Swift, Foundation and libgit2 are linked in, and so are libstdc++ and libz when
the host has their archives. What remains dynamic is:

```
libc  libm  libpthread  libdl  libcurl
```

It runs on `debian:bookworm-slim` with `libcurl4` and `ca-certificates`
installed — no Swift. The `aro-runtime` image is exactly that base.

Foundation **does** link statically here: the Swift toolchain ships
`libFoundation.a`, `libFoundationNetworking.a`, `libFoundationXML.a` and their
dependencies in `swift_static/linux`. A `--static` link carries no rpath into
the build machine's toolchain.

If the toolchain has no `swift_static/linux/libswiftCore.a`, `--static` refuses
and says so, rather than quietly producing a dynamically linked binary. Install
the static stdlib, point `SWIFT_LIB_PATH` at a toolchain that has one, or ask
for `--dynamic`.

## Linux, glibc: `--dynamic`

Links `libswiftCore.so` and its siblings instead of the archives, embeds
`rpath=$ORIGIN`, and copies the runtime `.so`s next to the executable. The
output is a directory rather than a single file, and libgit2 comes from the
distribution's `libgit2.so`. Details and an `ldd` walkthrough are in
[Linux Deployment](Guide-Linux-Deployment#--dynamic).

---

## macOS: standalone, not static

The default build depends on **system libraries and frameworks only** —
`/usr/lib/*` and `/System/Library/*` — and nothing else: no Homebrew dylibs, no
bundled `@rpath` libraries. libgit2 is linked from a static archive.

The Swift runtime is among those system libraries. Apple ships no static Swift
runtime for macOS, so a binary names the dylibs in `/usr/lib/swift` — which are
part of the OS on every supported version. That makes the second half of the
contract load-bearing:

> **system-only dependencies, minimum macOS N.**

The minimum is stamped into the binary's `LC_BUILD_VERSION`, from the same
constant the runtime archive is built for. The only search path a binary carries
is `/usr/lib/swift`, which the Swift back-deployment shims need; no path into
the build machine (a checkout, Xcode, `/opt/homebrew/lib`) is embedded.

`--dynamic` on macOS changes one thing: libgit2. Its dylib — and every non-system
dylib it depends on — is copied beside the executable, the references are
rewritten to `@executable_path/…`, and the result is re-signed ad hoc. The
output is a directory, and no host rpath is embedded. Measured on arm64 for a
one-feature-set application: 38.9 MB default, 29.8 MB `--dynamic`.

### Signing and notarisation

`aro build` output is ad-hoc signed by the linker — enough to run locally, not
enough to distribute. A binary downloaded from the network needs a Developer ID
signature *and* notarisation:

```bash
# once per machine
xcrun notarytool store-credentials aro-notary \
    --apple-id you@example.com --team-id TEAMID --password <app-specific>

aro build ./MyApp --sign "Developer ID Application: You (TEAMID)" \
                  --notarize aro-notary
```

`--sign` implies the hardened runtime. `--notarize <profile>` zips the signed
binary and submits it with `xcrun notarytool submit --wait`; credentials stay in
your keychain. A bare Mach-O cannot be stapled, so distribute the `.zip` the
submission produced (or a `.dmg`/`.pkg` around it). Signing is the last step
that may touch the binary — a later `strip` or `install_name_tool` invalidates
it. See [ARO-0093 §Distributing a macOS binary](https://github.com/arolang/aro/blob/main/Proposals/ARO-0093-standalone-binaries.md#distributing-a-macos-binary).

---

## Windows

**`aro build` does not run on Windows yet** (GitLab #613): it needs LLVM, which
the Windows build of ARO does not link, so the command refuses and names the gap.
`aro run`, `aro check` and the interpreter work as usual.

A **fully static** Windows binary is not possible with the current Swift
toolchain at all — it distributes the Swift runtime only as DLLs, with no
`swift_static` equivalent — so once `aro build` reaches Windows, every `.exe`
will still need `swiftCore.dll` and its siblings (GitLab #461).

---

## Binary size

The release `libARORuntime.a` produces much smaller binaries than a debug
runtime built from a checkout. For deployment add `--strip` (or `--release`,
which is `--optimize --size --strip`).

## Checking a binary yourself

```bash
ldd ./MyApp            # Linux; musl output: "not a dynamic executable"
otool -L ./MyApp       # macOS; everything should be under /usr/lib or /System
```

In a checkout, `Scripts/check-dynamic-deps.sh <binary> --profile static` (musl)
or `--profile standalone` (glibc `--static`, macOS) holds a binary to the
contract above, including its embedded search paths.

## See Also

- [Linux Deployment](Guide-Linux-Deployment) — choosing a mode, Docker images, `ldd`
- [CLI Reference: `aro build`](Reference-CLI#aro-build--compile-to-a-native-binary)
- [ARO-0093 — Standalone Binary Contract](https://github.com/arolang/aro/blob/main/Proposals/ARO-0093-standalone-binaries.md)
- [ARO-0009 — Native Compilation](https://github.com/arolang/aro/blob/main/Proposals/ARO-0009-native-compilation.md)
