# Editor and AI Tooling Discovery

ARO ships two discovery layers that introspect the language at runtime:

- **`aro lsp`** — a Language Server (LSP) for editors (VS Code, Vim, Emacs, JetBrains).
- **`aro mcp`** — a Model Context Protocol (MCP) server for AI assistants (Claude Code, Claude Desktop, Cursor, etc.).

Both consult the same **`AROCatalog`** service, which wraps the live `ActionRegistry` and `QualifierRegistry`. This means **plugin actions and qualifiers show up in editors and AI tools without any extra configuration** — declare them in `plugin.yaml` (or return them from `aro_plugin_info()`) and the catalog handles the rest.

Three more tools sit alongside them, covered at the end of this page: the
[Jupyter kernel](#notebooks), [Solaro](#solaro-the-desktop-ui), and
[`aro diff`](#reviewing-a-change-with-aro-diff).

## What `aro lsp` Provides

`aro lsp` is a stdio Language Server (`serverInfo.name` = `aro-lsp`). It advertises these capabilities in its `initialize` response:

- **Diagnostics** — published on open/save (debounced on change), from the same compiler pipeline as `aro check`.
- **Completion** — trigger characters `<`, `:`, and `.`. `<` lists action verbs and known symbols; `:` lists qualifiers; `.` completes namespaced plugin verbs/qualifiers (e.g. `Collections.reverse`).
- **Hover** — action roles, symbol info, and plugin provenance.
- **Navigation** — go-to-definition, find-references, document highlight, document symbols, and workspace symbols.
- **Signature help** — trigger characters `<` and space.
- **Editing** — document formatting, rename (with `prepareRename`), folding ranges, code actions (`quickfix`, `refactor`), and inlay hints.

Semantic-tokens highlighting is intentionally **disabled** in the server — syntax colouring is delegated to the TextMate grammar shipped with the editor extensions (see [Editor Integration](#editor-integration)) to avoid the two fighting over token colours.

## How the LSP Discovers Plugins

When an editor connects to `aro lsp`, the server captures the workspace root from the `initialize` request (via `rootUri` and `workspaceFolders`). On `initialized`, it walks `<workspace>/Plugins/` and registers every plugin it finds — the same code path used by `aro run`.

After this:

- **Completion** (`<` trigger) lists every built-in verb _and_ every plugin verb. Plugin verbs are tagged with their source plugin in the completion `documentation`.
- **Completion** (`:` trigger) lists every qualifier — built-in and plugin — including the namespaced form (`collections.reverse`).
- **Hover** on a plugin verb shows the role description and a `_Provided by plugin **<name>**_` line.
- **`isRegistered`** (used by diagnostics) accepts plugin verbs as well as built-ins, so plugin verbs no longer get false-positive "unknown action" warnings.

If your editor doesn't pick up a plugin, save a file to retrigger diagnostics — the registries are loaded once per session at `initialized`.

## Editor Integration

ARO ships editor extensions under `Editor/` that pair a TextMate grammar and snippets with the language server (ARO-0030):

- **VS Code** (`Editor/vscode-aro/`) — TextMate grammar (`syntaxes/aro.tmLanguage.json`) for syntax highlighting plus a snippet set (`snippets/aro.code-snippets`). Point the extension at the `aro lsp` binary for live diagnostics, completion, and navigation.
- **IntelliJ / JetBrains** (`Editor/intellij-aro/`) — a plugin that bundles the same TextMate grammar and launches `aro lsp` via the platform's LSP support (`AROLspServerDescriptor`), including a run configuration for ARO applications.

### Snippets

The snippet set provides prefix-triggered scaffolds for the common shapes, including:

- Feature sets & lifecycle: `featureset`, `appstart`, `appendsuccess`, `appenderror`, `httphandler`, `eventhandler`
- Actions: `extract`, `retrieve`, `fetch`, `create`, `compute`, `validate`, `transform`, `set`, `log`, `send`, `emit`, `store`, `publish`
- Returns & errors: `returnok`, `returncreated`, `returnerror`, `throw`
- Control flow: `match`, `foreach`
- Servers & real-time: `startserver`, `startws`, `keepalive`, `watch`, `wsconnect`, `wsmessage`, `wsdisconnect`, `broadcast`
- Testing: `test`, `given`, `when`, `then`, `assert`
- Misc: `comment`

Because highlighting comes from the TextMate grammar, it works even in editors that don't run the language server.

## How the MCP Server Discovers Plugins

`aro mcp` speaks the Model Context Protocol over stdio. Register it with an MCP client (e.g. Claude Desktop) by pointing at the `aro` binary with the `mcp` argument:

```jsonc
// ~/.config/claude/claude_desktop_config.json
{
  "mcpServers": {
    "aro": { "command": "aro", "args": ["mcp"] }
  }
}
```

The server exposes eight **tools** — `aro_check`, `aro_run`, `aro_compile`, `aro_examples`, `aro_actions`, `aro_qualifiers`, `aro_parse`, `aro_syntax` — plus MCP **resources** (proposals, examples, books, syntax reference) and **prompts** (guided workflows). The two discovery tools relevant here are `aro_actions` and `aro_qualifiers`.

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

`aro mcp` has no standalone "call a tool" subcommand — it only speaks JSON-RPC over stdio to a connected MCP client. To confirm from the terminal what the registries hold, use the `aro actions` command (which loads plugins from the target directory the same way):

```bash
# Built-in and plugin actions (plugins loaded from the current directory)
aro actions list

# Also list registered qualifiers (built-in + plugin, namespaced)
aro actions list --qualifiers

# Load plugins from a specific workspace
aro actions list --directory ./MyApp --qualifiers

# List installed plugins
aro plugins
```

`aro actions list` loads plugins from `<directory>/Plugins/` (default: the current directory), so its output mirrors what `aro_actions` / `aro_qualifiers` return over MCP and what the LSP surfaces in an editor.

In an editor, type `<` to trigger completion and look for your plugin's verbs. Hovering on a plugin verb shows the source plugin directly under the role description.

## Safety and Trust

Loading plugins via the LSP or MCP runs the same machinery as `aro run`: native plugins are `dlopen`ed, Python plugins are launched as subprocesses. Both layers only walk `Plugins/` **under the workspace directory you supplied** — they will not load from arbitrary paths.

This mirrors the runtime trust model. If you trust `aro run ./MyApp`, you trust `aro lsp` opening `./MyApp` and `aro_actions --directory ./MyApp`. If you don't, run the editor on a project with no `Plugins/` folder, or strip the folder before connecting.

## Notebooks

`aro kernel` is a native Jupyter kernel — it speaks Jupyter's wire protocol over
ZeroMQ directly, with no Python and no `ipykernel`. Register it once:

```bash
aro kernel install
```

JupyterLab, VS Code and DataSpell then list **ARO** among the kernels and launch
`aro kernel --connection-file …` themselves. Completion and hover in a cell are
served by the same `CompletionHandler` / `HoverHandler` as `aro lsp`, framed the
way execution frames a cell — so a notebook sees your plugin verbs too.

`aro repl --json` exposes the same session over line-delimited JSON on stdio,
which is the interface for a tool driving a session programmatically (and the
one the Python shim kernel in `Editor/jupyter-aro/` wraps on Windows).

Full coverage: [Notebooks & the REPL](Guide-Notebooks).

## Solaro, the Desktop UI

`aro ui` opens **Solaro**, the ARO desktop application, at a project path.
Double-clicking a project manifest (`aro.yaml` or `<name>.aroproject`) opens the
project too. Solaro edits `.repl` notebooks — JSON documents of ordered markdown
and code cells — over the same session protocol the kernel uses.

## Reviewing a Change with `aro diff`

`aro diff` compares two revisions at the level ARO actually works in: feature
sets and statements, rather than lines.

```bash
aro diff main..my-branch                  # feature sets touched
aro diff --graph main..my-branch          # feature-set nodes and the wires between them
aro diff --graph main..my-branch --html report.html   # self-contained side-by-side report
aro diff main --all                       # working tree vs main, untouched sets listed too
```

`--directory` points it at a project other than the current one. The HTML report
is a single file with no external assets, so it can be attached to a review.

## Related

- [Notebooks & the REPL](Guide-Notebooks) — `aro repl`, `aro kernel`, cell semantics
- [Package Manager](Guide-Package-Manager) — installing plugins
- [Action Developer Guide](Action-Developer-Guide) — writing custom actions
- [Reference: Actions](Reference-Actions) — built-in action surface
