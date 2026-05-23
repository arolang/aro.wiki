# Editor and AI Tooling Discovery

ARO ships two tooling layers that introspect the language at runtime:

- **`aro lsp`** — a Language Server (LSP) for editors (VS Code, Vim, Emacs, JetBrains).
- **`aro mcp`** — a Model Context Protocol (MCP) server for AI assistants (Claude Code, Claude Desktop, Cursor, etc.).

Both layers consult the same **`AROCatalog`** service, which wraps the live `ActionRegistry` and `QualifierRegistry`. This means **plugin actions and qualifiers show up in editors and AI tools without any extra configuration** — declare them in `plugin.yaml` (or return them from `aro_plugin_info()`) and the catalog handles the rest.

## How the LSP Discovers Plugins

When an editor connects to `aro lsp`, the server captures the workspace root from the `initialize` request (via `rootUri` and `workspaceFolders`). On `initialized`, it walks `<workspace>/Plugins/` and registers every plugin it finds — the same code path used by `aro run`.

After this:

- **Completion** (`<` trigger) lists every built-in verb _and_ every plugin verb. Plugin verbs are tagged with their source plugin in the completion `documentation`.
- **Completion** (`:` trigger) lists every qualifier — built-in and plugin — including the namespaced form (`collections.reverse`).
- **Hover** on a plugin verb shows the role description and a `_Provided by plugin **<name>**_` line.
- **`isRegistered`** (used by diagnostics) accepts plugin verbs as well as built-ins, so plugin verbs no longer get false-positive "unknown action" warnings.

If your editor doesn't pick up a plugin, save a file to retrigger diagnostics — the registries are loaded once per session at `initialized`.

## How the MCP Server Discovers Plugins

Plugin loading in MCP is **opt-in**: tools that don't need plugin awareness keep their default safe behaviour ("just describe the language"), and workspace-aware queries explicitly request plugin discovery.

### `aro_actions`

```jsonc
// Built-ins only (default)
{ "tool": "aro_actions" }

// Built-ins + plugins from this workspace
{
  "tool": "aro_actions",
  "arguments": {
    "directory": "/path/to/my-aro-app"
  }
}

// Filter by role; plugin actions are also filtered
{
  "tool": "aro_actions",
  "arguments": {
    "role": "own",
    "directory": "/path/to/my-aro-app"
  }
}
```

The output groups built-ins by role and lists plugin actions in a separate **Plugin Actions** section, each tagged with `_from plugin <name> · handle: <handle>_`.

### `aro_qualifiers`

```jsonc
// All qualifiers (built-in + plugin)
{ "tool": "aro_qualifiers" }

// Plugin qualifiers from this workspace, namespaced by handle
{
  "tool": "aro_qualifiers",
  "arguments": { "directory": "/path/to/my-aro-app" }
}

// Only one namespace
{
  "tool": "aro_qualifiers",
  "arguments": {
    "namespace": "collections",
    "directory": "/path/to/my-aro-app"
  }
}
```

Pass `namespace: ""` for built-ins only.

## Declaring Tooling-Friendly Metadata

The richer the manifest, the better the editor experience. The fields the catalog consumes are:

```yaml
# plugin.yaml
name: plugin-rust-csv
version: 1.0.0
handle: CSV         # PascalCase — actions appear as `CSV.ParseCsv`

provides:
  - type: rust-plugin
    path: src/
    actions:
      - name: ParseCsv
        verbs: [parse-csv, parsecsv]
        role: own                        # request | own | response | export | server
        prepositions: [from, with]
        description: "Parse CSV input into a list of rows."
        since: "1.0.0"
```

| Field         | Surfaced in                                                           |
|---------------|-----------------------------------------------------------------------|
| `description` | Hover, completion `detail`, `aro_actions` output                      |
| `role`        | Completion grouping, hover, `aro_actions` role filter                 |
| `prepositions`| `aro_actions` output, MCP signature help (where supported)            |
| `since`       | `aro_actions` output (informational)                                  |
| `handle`      | Hover ("handle: CSV"), namespaced verb registration (`CSV.ParseCsv`)  |

Plugins that return action metadata via `aro_plugin_info()` JSON (the structured form, not the legacy flat string array) get the same surfacing — see the [Action Developer Guide](Action-Developer-Guide) for the exact shape.

## Verifying What the Tooling Sees

Quickest way to confirm a plugin is visible:

```bash
# Built-ins only
aro mcp call aro_actions

# Built-ins + plugins from this workspace
aro mcp call aro_actions --directory $(pwd)

# Same for qualifiers
aro mcp call aro_qualifiers --directory $(pwd)
```

In an editor, type `<` to trigger completion and look for your plugin's verbs. Hovering on a plugin verb shows the source plugin directly under the role description.

## Safety and Trust

Loading plugins via the LSP or MCP runs the same machinery as `aro run`: native plugins are `dlopen`ed, Python plugins are launched as subprocesses. Both layers only walk `Plugins/` **under the workspace directory you supplied** — they will not load from arbitrary paths.

This mirrors the runtime trust model. If you trust `aro run ./MyApp`, you trust `aro lsp` opening `./MyApp` and `aro_actions --directory ./MyApp`. If you don't, run the editor on a project with no `Plugins/` folder, or strip the folder before connecting.

## Related

- [Package Manager](Guide-Package-Manager) — installing plugins
- [Action Developer Guide](Action-Developer-Guide) — writing custom actions
- [Reference: Actions](Reference-Actions) — built-in action surface
