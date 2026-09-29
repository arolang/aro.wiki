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
```

### Windows

Download the latest release from [GitHub Releases](https://github.com/arolang/aro/releases):
1. Extract `aro-windows-amd64.zip`
2. Add the extracted directory to your PATH

## Detailed Installation

### What's Included

Each ARO release includes:
- `aro` (or `aro.exe` on Windows) - The ARO CLI
- `libARORuntime.a` - Static runtime library (required for native compilation)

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

Native compilation produces standalone executables that don't require ARO or Swift to be installed on the target system. This requires additional toolchain components.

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
- **Swift runtime libraries** (linked into the binary)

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
- `/usr/lib/swift/linux/`
- `/usr/share/swift/usr/lib/swift/linux/`

#### Verification

```bash
# Test native compilation
aro build ./HelloWorld
./HelloWorld/HelloWorld
```

### Windows

#### Requirements
- **LLVM** (provides `clang.exe` for LLVM IR compilation)
- **Visual Studio** or **Build Tools for Visual Studio** (provides MSVC linker)
- **Windows SDK** (provides UCRT and Windows API libraries)
- **Swift for Windows** (provides Swift runtime DLLs)

#### Installation

1. **Install Visual Studio Build Tools**

   Download from [Visual Studio Downloads](https://visualstudio.microsoft.com/downloads/) and select:
   - "Desktop development with C++" workload
   - Windows SDK (usually selected by default)

   Or install via winget:
   ```powershell
   winget install Microsoft.VisualStudio.2022.BuildTools --override "--add Microsoft.VisualStudio.Workload.VCTools --includeRecommended"
   ```

2. **Install LLVM**

   Download from [LLVM Releases](https://github.com/llvm/llvm-project/releases) or:
   ```powershell
   winget install LLVM.LLVM
   ```

   Ensure `C:\Program Files\LLVM\bin` is in your PATH.

3. **Install Swift for Windows**

   Download from [Swift.org Downloads](https://www.swift.org/download/).

   The installer adds Swift to PATH and sets up environment variables.

4. **Verify Installation**

   ```powershell
   # Check LLVM
   clang --version

   # Check Swift
   swift --version

   # Check Visual Studio (from Developer Command Prompt)
   cl
   ```

#### Environment Variables

The following environment variables are used by ARO's linker (usually set automatically by installers):

| Variable | Purpose | Example |
|----------|---------|---------|
| `SDKROOT` | Swift SDK location | `C:\Users\...\Swift\Platforms\...\Windows.sdk\` |
| `PATH` | Must include Swift runtime DLLs | `...\Swift\Runtimes\...\usr\bin` |

#### Verification

```powershell
# Test native compilation
aro build .\HelloWorld
.\HelloWorld\HelloWorld.exe
```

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

### Linux: "swiftrt.o not found"

Ensure Swift is properly installed and the runtime libraries are at `/usr/lib/swift/linux/` or `/usr/share/swift/usr/lib/swift/linux/`.

If they live somewhere else, point the linker at them with `SWIFT_LIB_PATH`:

```bash
export SWIFT_LIB_PATH=/path/to/usr/lib/swift/linux
```

### Linux: Linker hangs or times out

This can happen with older versions of `swiftc`. ARO uses `clang` as the linker on Linux to avoid this issue. Ensure `clang-20` is installed.

### Windows: "ACCESS_VIOLATION" when running compiled binary

This usually means Swift runtime DLLs aren't in PATH. Ensure Swift for Windows is installed and the runtime bin directory is in PATH:
```
C:\Users\<user>\AppData\Local\Programs\Swift\Runtimes\<version>\usr\bin
```

### Windows: "cannot open input file 'ucrt.lib'"

Install Windows SDK via Visual Studio Installer:
1. Open Visual Studio Installer
2. Modify your installation
3. Ensure "Windows SDK" is selected under Individual Components

### Windows: "unresolved external symbol"

Ensure Visual Studio Build Tools are installed with the C++ workload. The MSVC libraries (vcruntime, msvcrt) are required for linking.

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
