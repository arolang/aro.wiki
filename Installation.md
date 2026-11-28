# Installation

This guide covers installing ARO on macOS, Linux, and Windows, including the requirements for native compilation.

Not every feature is available on every platform. The Platform Support table in
the [README](https://github.com/arolang/aro/blob/main/README.md) is the
contract — check it before relying on a service on Windows in particular.

## Quick Install

### macOS (Homebrew)

```bash
brew tap arolang/aro
brew install aro
```

### Linux

```bash
curl -L https://github.com/arolang/aro/releases/latest/download/aro-linux-amd64.tar.gz | tar xz
sudo mv aro /usr/local/bin/
sudo mv libARORuntime.a /usr/local/lib/
sudo mkdir -p /usr/local/lib/aro && sudo mv lib/aro/libgit2.a /usr/local/lib/aro/
```

`lib/aro/libgit2.a` is the self-contained libgit2 that `aro build` links into
`--static` binaries; it is looked up in `../lib/aro/` relative to the `aro`
executable. For fully static Linux binaries (`--target linux-musl`), also unpack
`aro-musl-sdk-linux.tar.gz` — see [below](#fully-static-linux-binaries---target-linux-musl).

### Windows

Download the latest release from [GitHub Releases](https://github.com/arolang/aro/releases):
1. Extract `aro-windows-amd64.zip`
2. Add the extracted directory to your PATH

## Detailed Installation

### What's Included

Each ARO release includes:
- `aro` (or `aro.exe` on Windows) - The ARO CLI
- `libARORuntime.a` - Static runtime library (required for native compilation)
- `lib/aro/libgit2.a` (Linux tarball) - Static libgit2 for native compilation

A separate release asset, `aro-musl-sdk-linux.tar.gz`, carries what fully static
Linux builds need: musl builds of `libARORuntime.a` and `libgit2.a` for x86_64
and aarch64, and the link-only Swift Static Linux SDK.

### Installation Modes

ARO has two execution modes with different requirements:

| Mode | Command | Requirements |
|------|---------|--------------|
| **Interpreter** | `aro run ./MyApp` | Just the `aro` binary |
| **Native Compilation** | `aro build ./MyApp` | Additional toolchain (see below) |

### Verifying the Install

```bash
aro --version
aro --help          # lists every subcommand
aro help build      # detailed help for one subcommand
```

The subcommands are `run` (the default), `debug`, `build`, `compile`, `check`,
`diff`, `test`, `repl`, `new`, `add`, `remove`, `plugins`, `actions`, `ui`,
`lsp`, `mcp`, `ask`, and `kernel`. Only `build` needs the extra toolchain below;
everything else works with the binary alone.

---

## Interpreter Mode (aro run)

The interpreter mode requires only the `aro` binary. It executes ARO programs directly without compilation.

### macOS
No additional dependencies. The `aro` binary is self-contained.

### Linux
No additional dependencies. The `aro` binary is self-contained.

### Windows
Requires Swift runtime DLLs in PATH. These are installed automatically with Swift for Windows.

If you see DLL errors, install [Swift for Windows](https://www.swift.org/download/) to get the runtime DLLs.

---

## Native Compilation (aro build)

Native compilation produces executables that don't require ARO to be installed on the target system. What else they need depends on the platform and link mode:

- **macOS** (`--static`, the default) — system libraries only; the Swift runtime is part of macOS.
- **Linux glibc** (`--static`) — libc and libcurl; Swift, Foundation and libgit2 are inside.
- **Linux musl** (`--target linux-musl`) — nothing at all; runs on `FROM scratch`. Can be built from macOS.
- **Windows** — `aro build` is not available yet.

See [Static Binaries](Guide-Static-Binaries) for the full contract. This requires additional toolchain components.

### macOS

#### Requirements
- **LLVM 20** (provides `llc` for LLVM IR to object file compilation)
- **Xcode Command Line Tools** (provides the system linker)

#### Installation

```bash
# Install LLVM 20 via Homebrew
brew install llvm@20

# Verify installation
/opt/homebrew/opt/llvm@20/bin/llc --version
```

The ARO linker looks for `llc` in this order, and falls back to `which llc`:

```
/opt/homebrew/opt/llvm/bin/llc
/usr/local/opt/llvm/bin/llc
/usr/bin/llc
/usr/local/bin/llc
/usr/bin/llc-14
```

Note that none of these is the versioned keg path — `brew install llvm@20`
lands in `/opt/homebrew/opt/llvm@20/bin`, which the list does not include. Put
it on `PATH` so the `which llc` fallback finds it:

```bash
export PATH="/opt/homebrew/opt/llvm@20/bin:$PATH"   # Apple Silicon
export PATH="/usr/local/opt/llvm@20/bin:$PATH"      # Intel Mac
```

`LLVM_PATH` does **not** affect `aro build` — it is only read by `Package.swift`
when you compile ARO itself from source (see [Build from Source](#build-from-source)).

To cross-build fully static Linux binaries from a Mac, also install `ld.lld`
(Apple's toolchain has no ELF linker) — see
[Fully static Linux binaries](#fully-static-linux-binaries---target-linux-musl):

```bash
brew install lld
```

#### Verification

```bash
# Test native compilation
mkdir -p HelloWorld
echo '(Application-Start: Hello) {
    Log "Hello from native binary!" to the <console>.
    Return an <OK: status> for the <startup>.
}' > HelloWorld/main.aro

aro build ./HelloWorld
./HelloWorld/HelloWorld
```

### Linux

#### Requirements
- **LLVM 20** (provides `llc` for LLVM IR compilation)
- **Clang 20** (used as the linker)
- **Swift runtime libraries**, including the static ones in `swift_static/linux` (linked into the binary by `--static`, the default)

#### Installation (Ubuntu/Debian)

```bash
# Install LLVM 20 and Clang 20 (via the official LLVM apt script)
wget https://apt.llvm.org/llvm.sh
chmod +x llvm.sh
sudo ./llvm.sh 20
sudo apt-get install -y llvm-20-dev clang-20

# Install Swift 6.3 (if not already installed)
# Download from https://swift.org/download/
# Or use swiftly: https://github.com/swift-server/swiftly

# Verify installation
llc-20 --version
clang-20 --version
```

#### Installation (Fedora/RHEL)

```bash
sudo dnf install llvm clang
```

#### Swift Runtime Libraries

The Swift runtime libraries must be available for linking. If you installed Swift from swift.org, they're typically at:
- `/usr/lib/swift/linux/` (static archives in `/usr/lib/swift_static/linux/`)
- `/usr/share/swift/usr/lib/swift/linux/`

`--static` refuses if the toolchain has no `swift_static/linux/libswiftCore.a`;
use `--dynamic` or install the static stdlib. A musl build
(`--target linux-musl`) does not use these at all — see below.

#### Verification

```bash
# Test native compilation
aro build ./HelloWorld
./HelloWorld/HelloWorld
```

### Fully static Linux binaries (`--target linux-musl`)

`aro build --target linux-musl` (or `x86_64-linux-musl` / `aarch64-linux-musl`)
produces a Linux binary with no dynamic dependencies at all. It works on a Linux
host **and as a cross build from macOS**, and needs, besides LLVM 20 and clang:

- **`ld.lld`** — `sudo apt-get install -y lld` on Debian/Ubuntu, `brew install lld` on macOS
- **The Swift Static Linux SDK**, a **musl `libARORuntime.a`** and a **musl `libgit2.a`** for the target CPU

The release asset `aro-musl-sdk-linux.tar.gz` carries the last three (the SDK in
link-only form) for x86_64 and aarch64. Unpack it over the aro install prefix —
the directory holding `bin/aro`:

```bash
# aro installed as /usr/local/bin/aro
sudo tar xzf aro-musl-sdk-linux.tar.gz -C /usr/local

# Homebrew: the aro keg (repeat after `brew upgrade aro`)
tar xzf aro-musl-sdk-linux.tar.gz -C "$(brew --prefix aro)"
```

The prefix is taken from the real location of the `aro` executable, with
symlinks resolved — for Homebrew that is the keg, not `/opt/homebrew`. If you
unpack it elsewhere, point `ARO_SWIFT_SDK`, `ARO_MUSL_LIB_PATH` and
`ARO_LIBGIT2_STATIC_MUSL` at the pieces
([Environment Variables](Reference-Environment-Variables#fully-static-linux---target--linux-musl)).

No Swift toolchain is needed on the build machine after that. Alternatively,
install the full SDK from swift.org with
`swift sdk install <url> --checksum <sha256>` (bundle
`swift-<ver>-RELEASE_static-linux-0.1.0.artifactbundle.tar.gz`) and build the two
archives from a checkout.

Check what is found and what is missing:

```bash
aro build --check-toolchain --target linux-musl ./HelloWorld
aro build ./HelloWorld --target linux-musl
```

Details, lookup order and environment overrides: [Static Binaries](Guide-Static-Binaries#linux-fully-static---target-linux-musl).

### Windows

**`aro build` is not available on Windows yet** — it needs LLVM, which the
Windows build of ARO does not link (GitLab #613). The command refuses and names
the gap. `aro run` and the other interpreter commands work. Even once it is
wired up, a fully static Windows binary is not possible with the current Swift
toolchain, which ships the Swift runtime only as DLLs (GitLab #461).

---

## Build from Source

### Prerequisites (All Platforms)
- **Swift 6.3** or later
- **Git**
- **macOS 15.0** or later, if you are on macOS — `Package.swift` declares
  `.macOS(.v15)`, so an older system will not build

### macOS

```bash
# Xcode 26.4.1+ includes Swift 6.3
xcode-select --install

git clone https://github.com/arolang/aro.git
cd aro
swift build -c release

# Binary at .build/release/aro
# Runtime library at .build/release/libARORuntime.a
```

### Linux

```bash
# Install Swift from https://swift.org/download/
# Or use swiftly: curl -L https://swift-server.github.io/swiftly/swiftly-install.sh | bash

git clone https://github.com/arolang/aro.git
cd aro
swift build -c release

# Binary at .build/release/aro
# Runtime library at .build/release/libARORuntime.a
```

### Windows

```powershell
# Install Swift from https://swift.org/download/

git clone https://github.com/arolang/aro.git
cd aro
swift build -c release

# Binary at .build\release\aro.exe
# Runtime library at .build\release\libARORuntime.a
```

---

## Troubleshooting

### macOS: "llc not found"

Install LLVM 20:
```bash
brew install llvm@20
```

Homebrew keeps it keg-only at `/opt/homebrew/opt/llvm@20/bin/llc`, which is not
one of the paths ARO probes. Add it to `PATH`:

```bash
export PATH="/opt/homebrew/opt/llvm@20/bin:$PATH"
```

### macOS: Gatekeeper Warning

Official releases are code-signed and notarized. If building from source:
```bash
xattr -d com.apple.quarantine /usr/local/bin/aro
```

Binaries **you** build with `aro build` are ad-hoc signed — fine locally, refused
by Gatekeeper once downloaded. To distribute one, sign it with a Developer ID
and notarize it: `aro build ./MyApp --sign "Developer ID Application: …" --notarize <profile>`.
See [Static Binaries § Signing and notarisation](Guide-Static-Binaries#signing-and-notarisation).

### Linux: "swiftrt.o not found"

Ensure Swift is properly installed and the runtime libraries are at `/usr/lib/swift/linux/` or `/usr/share/swift/usr/lib/swift/linux/`.

If they live somewhere else, point the linker at them with `SWIFT_LIB_PATH`:

```bash
export SWIFT_LIB_PATH=/path/to/usr/lib/swift/linux
```

### Linux: Linker hangs or times out

This can happen with older versions of `swiftc`. ARO uses `clang` as the linker on Linux to avoid this issue. Ensure `clang-20` is installed.

### Linux / macOS: `--target linux-musl` refuses

Run `aro build --check-toolchain --target <t> ./MyApp`. It lists the SDK, the
musl runtime archive, the musl libgit2, `llc`, clang and `ld.lld`, where each
was found, and how to get the missing ones. A glibc archive is never used in a
musl link.

---

## IDE Integration

For the best development experience, install the ARO language extensions:

- **Visual Studio Code**: Search for "ARO Language" in Extensions
- **IntelliJ/WebStorm**: Search for "ARO Language" in Plugins

Both talk to the language server that ships with the binary — `aro lsp` — so any
editor with LSP support can be wired up by hand. `aro mcp` exposes the same
toolchain to AI agents over the Model Context Protocol.

See [Editor and IDE Tooling](Guide-IDE-Tooling) for more details, and
[Notebooks](Guide-Notebooks) for `aro repl` and the Jupyter kernel.

---

## Next Steps

- [Getting Started](Getting-Started) - Write your first ARO program
- [Language Guide](https://github.com/arolang/aro/releases/latest/download/ARO-Language-Guide.pdf) - Complete language reference
- [Examples](https://github.com/arolang/aro/tree/main/Examples) - Working example applications
