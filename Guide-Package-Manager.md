# Package Manager Guide

ARO includes a Git-based package manager for installing and managing plugins.

## Installation Commands

### Install a Plugin

```bash
aro add <git-url> [--ref <tag-or-commit>] [--branch <branch>]
```

Examples:
```bash
# Install from an SSH or HTTPS Git URL
aro add git@github.com:arolang/plugin-swift-hello.git
aro add https://github.com/arolang/plugin-swift-hello.git

# Forge shorthand — `github:org/repo` expands to a full clone URL
aro add github:arolang/plugin-swift-hello

# Install a specific tag or commit
aro add git@github.com:arolang/plugin-rust-csv.git --ref v1.0.0

# Install from a branch
aro add git@github.com:arolang/plugin-python-markdown.git --branch main
```

> The version/branch is selected with the `--ref` and `--branch` options, not a
> `@ref` suffix on the URL.

### Remove a Plugin

```bash
aro remove <plugin-name>
```

Example:
```bash
aro remove plugin-swift-hello
```

## Plugin Management Commands

### List Installed Plugins

```bash
aro plugins list
```

### Update All Plugins

```bash
aro plugins update
```

### Validate Plugins

Check that all installed plugins are valid and dependencies are satisfied:

```bash
aro plugins validate
```

### Export Plugin Sources

Export plugin source URLs to `.aro-sources` file (useful for version control):

```bash
aro plugins export
```

### Restore Plugins

Restore plugins from `.aro-sources` file:

```bash
aro plugins restore
```

### Check Compatibility

Check installed plugins against the current ARO version and verify the lock file:

```bash
aro plugins check
```

### Rebuild Native Plugins

Recompile native (Swift/Rust/C/C++) plugins from source:

```bash
aro plugins rebuild            # all native plugins
aro plugins rebuild my-plugin  # a single plugin
```

### Generate Plugin Docs

Generate Markdown (or HTML) documentation from a plugin's metadata:

```bash
aro plugins docs my-plugin
aro plugins docs my-plugin --html --output my-plugin.html
```

`aro plugins` with no subcommand defaults to `list`.

## Plugin Directory Structure

Plugins are installed in the `Plugins/` directory:

```
MyApp/
├── main.aro
├── openapi.yaml
└── Plugins/
    ├── plugin-swift-hello/
    │   ├── plugin.yaml
    │   ├── Sources/
    │   └── features/
    └── plugin-rust-csv/
        ├── plugin.yaml
        ├── Cargo.toml
        └── src/
```

## The plugin.yaml Manifest

Every plugin requires a `plugin.yaml` manifest:

```yaml
name: my-plugin
version: 1.0.0
handle: MyPlugin           # PascalCase namespace (canonical, GitLab #95)
description: "Plugin description"
author: "Author Name"
license: MIT
aro-version: ">=0.1.0"

source:
  git: "git@github.com:user/my-plugin.git"
  ref: "main"

provides:
  - type: aro-files
    path: features/
  - type: swift-plugin
    path: Sources/

dependencies:
  other-plugin:
    git: "git@github.com:arolang/other-plugin.git"
    ref: "v1.0.0"
```

### Required Fields

| Field | Description |
|-------|-------------|
| `name` | Plugin name (lowercase, hyphens allowed) |
| `version` | Semantic version (e.g., "1.0.0") |
| `handle` | PascalCase namespace exposed to ARO code (e.g., `Collections`, `Markdown`). Actions and qualifiers are accessed as `Handle.Verb` and `value: handle.qualifier` respectively. |
| `provides` | List of components this plugin provides |

### The `handle:` Field

The root-level `handle:` field is the canonical way to declare the namespace under which a plugin's actions and qualifiers are exposed to ARO code (GitLab #95).

```yaml
name: plugin-collection
version: 1.0.0
handle: Collections        # PascalCase root-level handle
provides:
  - type: swift-plugin
    path: Sources/
```

With the manifest above, ARO code accesses the plugin like this:

```aro
(* Qualifiers — handle.qualifier (lowercase qualifier name) *)
Compute the <random: Collections.pick-random> from the <items>.
Compute the <sorted: Collections.sort>        from the <numbers>.

(* Actions — Handle.Verb *)
Markdown.ToHTML the <html> from the <markdown>.
```

**Legacy fallback (`handler:` inside `provides:`):**

```yaml
provides:
  - type: swift-plugin
    path: Sources/
    handler: collections   # deprecated — emits a warning
```

The legacy `handler:` field still works but is deprecated. Migrate to root-level `handle:`. The two are equivalent except that:
- Root-level `handle:` is **PascalCase** (`Collections`)
- Legacy nested `handler:` is **lowercase** (`collections`)

Qualifier *names* themselves are still declared in the plugin's `aro_plugin_info()` JSON without any namespace prefix. The runtime registers them as `<handle>.<qualifier>` automatically.

### Provide Types

| Type | Description |
|------|-------------|
| `aro-files` | ARO feature set files |
| `swift-plugin` | Swift package |
| `rust-plugin` | Rust library (FFI) |
| `c-plugin` | C/C++ library (FFI) |
| `cpp-plugin` | C++ library (FFI) |
| `python-plugin` | Python module |

## Plugin Languages

ARO supports plugins in multiple languages:

### ARO Files

Pure ARO feature sets that can be reused:

```yaml
provides:
  - type: aro-files
    path: features/
```

### Swift Plugins

Native Swift integration with the ARO runtime:

```yaml
provides:
  - type: swift-plugin
    path: Sources/

build:
  swift:
    minimum-version: "6.2"
```

### Rust Plugins

High-performance plugins via FFI:

```yaml
provides:
  - type: rust-plugin
    path: src/
    build:
      cargo-target: release
      output: target/release/libplugin.dylib
```

### C/C++ Plugins

System-level plugins via FFI:

```yaml
provides:
  - type: c-plugin
    path: src/
    build:
      compiler: clang
      flags: ["-O2", "-fPIC", "-shared"]
      output: libplugin.dylib
```

### Python Plugins

Access to Python's ecosystem:

```yaml
provides:
  - type: python-plugin
    path: src/
    python:
      min-version: "3.9"
      requirements: requirements.txt
```

## Plugin Dependencies

Plugins can depend on other plugins:

```yaml
dependencies:
  string-helpers:
    git: "git@github.com:arolang/plugin-string-helpers.git"
    ref: "v1.0.0"
```

Dependencies are automatically resolved and installed in the correct order.

## Plugin Lifecycle: Unload and Reload

Plugins can be unloaded and reloaded at runtime without restarting the application. This is useful for hot-reloading during development or swapping plugin implementations dynamically.

### Unloading a Plugin

When a plugin is unloaded, all actions and qualifiers it registered are automatically deregistered:

- Dynamic action verbs are removed from `ActionRegistry`
- Qualifiers are removed from `QualifierRegistry`
- For C/Rust plugins, the native library handle is closed (`dlclose`)
- If the plugin was not loaded, `unload` is a no-op and returns `false`

### Reloading a Plugin

Reloading performs an unload followed by a fresh load from the same directory, picking up any changes to the plugin binary or source files. If the plugin was never loaded, `reload` throws `UnifiedPluginError.notFound`.

### Action Ownership Tracking

Dynamic plugin actions are tracked by plugin name. When `unregisterPlugin` is called, only the actions belonging to that plugin are removed — other plugins are not affected:

```aro
(* Actions from csv-processor are registered *)
Compute the <result: csv-processor.parse-csv> from the <input>.

(* After unloading csv-processor, the action is removed *)
(* Other plugins remain unaffected *)
```

---

## REPL Plugin Management

Plugins can be installed and loaded directly from the REPL using the `/plugin` (or `:plugin`) command. This lets you experiment with plugins interactively without modifying your project.

### Installing a Plugin in the REPL

```
aro> /plugin add git@github.com:arolang/plugin-swift-hello.git
Plugin 'plugin-swift-hello' v1.0.0 installed and loaded (commit: a3f9c21)
  [+] Swift sources ready
Actions: Greet

aro> /plugin add git@github.com:arolang/plugin-rust-csv.git --ref v2.0.0
Plugin 'plugin-rust-csv' v2.0.0 installed and loaded (commit: 7b2e4f1)
  [+] Rust plugin built
Actions: ParseCSV, FormatCSV
```

Once loaded, the plugin's actions and qualifiers are immediately available:

```
aro> Greet the <message> with "World".
=> "Hello, World!"
```

### Listing Loaded Plugins

```
aro> /plugin list
Name              | Version | Handle      | Status
------------------|---------|-------------|-------
plugin-swift-hello | 1.0.0  | Hello       | loaded
plugin-rust-csv    | 2.0.0  | CSV         | loaded
```

### Removing a Plugin

Unload a plugin from the current REPL session:

```
aro> /plugin remove plugin-swift-hello
Plugin 'plugin-swift-hello' unloaded
```

### Where Are REPL Plugins Stored?

REPL-installed plugins are stored in `~/.aro/repl-plugins/Plugins/`. They persist across REPL sessions, so you don't need to reinstall them each time.

### Command Prefix

All REPL commands work with both `:` and `/` prefixes:

```
aro> :plugin list    # Works
aro> /plugin list    # Also works
```

---

## Example Plugins

The ARO team maintains example plugins:

| Plugin | Language | Purpose |
|--------|----------|---------|
| [plugin-swift-hello](https://github.com/arolang/plugin-swift-hello) | Swift | Greeting actions |
| [plugin-rust-csv](https://github.com/arolang/plugin-rust-csv) | Rust | CSV parsing |
| [plugin-c-hash](https://github.com/arolang/plugin-c-hash) | C | Hash functions |
| [plugin-python-markdown](https://github.com/arolang/plugin-python-markdown) | Python | Markdown processing |

## Creating Your Own Plugin

See [Guide: Services](Guide-Services) for detailed instructions on creating plugin services.

## Related Topics

- [Guide: Actions](Guide-Actions)
- [Guide: Services](Guide-Services)
- [Action Developer Guide](Action-Developer-Guide)
