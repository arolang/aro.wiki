# Linux Deployment: `--static` vs `--dynamic`

Native binaries produced by `aro build` link against the Swift runtime (`libswiftCore.so`, `libswift_Concurrency.so`, `libFoundation.so`, …). On Linux this matters because a fresh user-machine without a Swift install will refuse to start the binary:

```
./MyApp: error while loading shared libraries: libswiftCore.so: cannot open shared object file: No such file or directory
```

`aro build` offers two link modes to solve this — choose based on how much you control the target machine.

## The Two Modes

| Flag | What it does | Output |
|------|--------------|--------|
| `--static` *(default)* | Links the Swift libraries as static archives from `swift_static/linux/` (`-Wl,-Bstatic … -Wl,-Bdynamic`). | A single binary. Foundation stays dynamic and a handful of system C libraries remain dynamic (see "What Stays Dynamic" below), so both must be present on the target. |
| `--dynamic` | Links the Swift libraries as `.so`s, embeds `rpath=$ORIGIN`, and copies every required Swift/Foundation `.so` next to the binary. | A directory: `myapp/{myapp, libswiftCore.so, libFoundation.so, libswift_Concurrency.so, …}`. |

`--static` is the default — it applies whenever you pass neither flag. The two flags are mutually exclusive; passing both is a hard error (`Error: --static and --dynamic are mutually exclusive.`).

```bash
aro build ./MyApp                     # static (default)
aro build ./MyApp --static            # explicit static
aro build ./MyApp --dynamic           # bundled .so directory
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
| `-v, --verbose` | Verbose logging (prints the Swift library path, link mode, and each bundled `.so`). |
| `--keep-intermediate` | Keep the `.ll` / `.o` intermediates under `<app>/.build/`. |
| `--emit-llvm` | Emit LLVM IR text instead of a binary. |

(`--sign` / `--hardened-runtime` exist too, but are macOS-only.)

## When To Pick Which

### Pick `--static` when

- You control the target image (e.g. you ship a Docker image built `FROM ghcr.io/arolang/aro-runtime`).
- You're deploying to a Linux environment where the Swift runtime and Foundation are already available (a base image that ships them, or a machine with the Swift toolchain installed).
- You want the smallest possible deployment artifact.

### Pick `--dynamic` when

- You don't know the target machine — handing the binary to a colleague, dropping it onto an arbitrary VM, attaching to a serverless function with a glibc-class runtime.
- You want a `tar.gz` you can extract and run without installing the Swift runtime first.
- You're cross-compiling for a Linux machine you don't fully control.

Use the directory form like this:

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

The bundler copies the Swift core libraries, the Foundation trio (`libFoundation`, `libFoundationEssentials`, `libFoundationNetworking`), `libdispatch`, and the ICU libraries (`libicudataswift`, `libicui18nswift`, `libicuucswift`), resolving symlinks so real files land next to the binary. The exact filenames may carry SONAME version suffixes (e.g. `libFoundation.so.6`) depending on the toolchain.

The binary carries `rpath=$ORIGIN` (in addition to an rpath pointing at the build machine's Swift lib directory), so the loader picks the bundled runtime up from the same directory as the binary.

## What Stays Dynamic (Both Modes)

Neither mode produces a fully static binary. In **both** `--static` and `--dynamic`, the linker always links these against the target's *system* copies, and they are **never** bundled:

```
-lpthread -ldl -lm -lstdc++ -lz -lxml2 -lgit2
```

So even a `--dynamic` bundle still needs `libstdc++`, `libz`, `libxml2` (Kanna HTML/XML parsing), and `libgit2` (Git actions) present on the target, plus `libcurl` and the ICU/`libcurl` dependencies that Foundation itself pulls in at runtime. On Debian/Ubuntu these come from `libstdc++6`, `zlib1g`, `libxml2`, and `libgit2-1.x` — all standard, but worth listing in a minimal container. `debian:bookworm-slim` may need `apt-get install -y libxml2 libgit2-1.5 libcurl4` before a `--dynamic` bundle runs.

### Inspecting dependencies with `ldd`

Run `ldd` against the produced binary to see exactly what the loader will look for and whether anything is unresolved:

```bash
$ ldd MyApp/MyApp
    libswiftCore.so => ./MyApp/libswiftCore.so (0x...)      # bundled ($ORIGIN)
    libFoundation.so => ./MyApp/libFoundation.so (0x...)    # bundled ($ORIGIN)
    libgit2.so.1.5 => /usr/lib/x86_64-linux-gnu/libgit2.so.1.5
    libxml2.so.2 => /usr/lib/x86_64-linux-gnu/libxml2.so.2
    libstdc++.so.6 => /usr/lib/x86_64-linux-gnu/libstdc++.so.6
    …
    libSomething.so => not found                            # <- missing on target
```

Any `not found` line is a library you must install (or, for a Swift/Foundation `.so`, re-run `--dynamic` so it gets bundled).

## How `--static` Works

Swift ships static archives next to its dynamic libraries. `findSwiftLibPath` resolves the dynamic dir — typically `/usr/share/swift/usr/lib/swift/linux` (or `/usr/lib/swift/linux`); `SWIFT_LIB_PATH` overrides it. The static sibling is derived by rewriting `/swift/linux` → `/swift_static/linux` and contains `libswiftCore.a`, `libswift_Concurrency.a`, `libswiftGlibc.a`, `libswiftDispatch.a`, `libBlocksRuntime.a`, `libswift_StringProcessing.a`, `libswift_RegexParser.a`, and `libswiftSwiftOnoneSupport.a`.

The linker (clang on Linux) switches between modes using `-Wl,-Bstatic` / `-Wl,-Bdynamic`:

```
clang <swiftrt.o> <object files> \
      -L/usr/share/swift/usr/lib/swift/linux \
      -L/usr/share/swift/usr/lib/swift_static/linux \
      -Wl,-rpath,/usr/share/swift/usr/lib/swift/linux \
      -Wl,-Bstatic -lswiftCore -lswift_Concurrency -lswiftGlibc \
                   -lswiftDispatch -ldispatch -lBlocksRuntime \
                   -lswift_StringProcessing -lswift_RegexParser \
                   -lswiftSwiftOnoneSupport \
      -Wl,-Bdynamic -lFoundation -lFoundationEssentials -lFoundationNetworking \
                    -lpthread -ldl -lm -lstdc++ -lz -lxml2 -lgit2 -rdynamic
```

Note that even in `--static` mode the binary embeds an rpath pointing at the **build machine's** Swift lib directory (`/usr/share/swift/usr/lib/swift/linux`). That is how the dynamic `libFoundation.so` (and friends) get found at runtime — but it means a `--static` binary run on a *different* target needs Foundation available at that same path or otherwise on the loader's search path.

If `swift_static/linux/` (or its `libswiftCore.a`) is missing from the toolchain (some minimal Swift installs strip it), `aro build` prints a warning and falls back to dynamic Swift linking with the `$ORIGIN` rpath added — but without the `.so` copy step, so you'd need `--dynamic` to actually ship the runtime alongside.

## Why Foundation Stays Dynamic

Foundation on Linux pulls in `libcurl`, `libxml2`, ICU, and other C libraries. Upstream Swift for Linux does not publish a fully-static Foundation, so `libFoundation.a` doesn't exist in `swift_static/linux`. The linker therefore keeps `-lFoundation -lFoundationEssentials -lFoundationNetworking` dynamic in **both** modes. Three ways to deal with it:

1. **Stay on `--dynamic`** — `libFoundation.so` and friends are copied next to the binary, no further action needed.
2. **Use a runtime image** — a base image that already ships the Swift runtime + Foundation (e.g. `ghcr.io/arolang/aro-runtime`); `--static` then produces a small binary that runs as-is inside it.
3. **Use Apple's Static-Linux SDK (musl)** — fully static, including Foundation. Not yet wired up in `aro build` (tracked as a future `--static --target linux-musl`).

## Build-Host Requirements

`aro build` (native compilation) needs **LLVM 20** and **Clang 20** on the build host — the interpreter (`aro run`) does not. On Ubuntu/Debian:

```bash
wget https://apt.llvm.org/llvm.sh && chmod +x llvm.sh
sudo ./llvm.sh 20
sudo apt-get install -y llvm-20-dev clang-20
```

The build reads `llc` and `clang` from standard locations (`/usr/bin/clang`, `/usr/bin/llc`, PATH). `SWIFT_LIB_PATH` overrides the Swift library directory used for both linking and `--dynamic` bundling. (The `LLVM_PATH` environment variable is only consulted when building the ARO toolchain itself from source via `swift build` — default `/usr/lib/llvm-20` on Linux — not by `aro build`.)

## Docker

Two-stage build with `--dynamic` (the binary plus `.so`s end up alongside each other in the runtime stage). Remember the system C libs Foundation/Git/XML still need:

```dockerfile
FROM ghcr.io/arolang/aro-buildsystem:latest AS builder
WORKDIR /app
COPY . .
RUN aro build . --dynamic --optimize

FROM debian:bookworm-slim
RUN apt-get update && apt-get install -y --no-install-recommends \
        libxml2 libgit2-1.5 libcurl4 libstdc++6 zlib1g && \
    rm -rf /var/lib/apt/lists/*
WORKDIR /app
COPY --from=builder /app/MyApp /app/
COPY --from=builder /app/lib*.so* /app/
CMD ["/app/MyApp"]
```

Or with `--static` and the ARO runtime image (smaller image, requires the runtime base that already ships Swift + Foundation):

```dockerfile
FROM ghcr.io/arolang/aro-buildsystem:latest AS builder
WORKDIR /app
COPY . .
RUN aro build . --optimize        # --static is the default

FROM ghcr.io/arolang/aro-runtime:latest
WORKDIR /app
COPY --from=builder /app/MyApp ./MyApp
CMD ["./MyApp"]
```

## See Also

- [ARO-0009 — Native Compilation](https://github.com/arolang/aro/blob/main/Proposals/ARO-0009-native-compilation.md): the specification behind `aro build`.
- [Issue #226](https://git.ausdertechnik.de/arolang/aro/-/issues/226): the bug report that motivated this work.
