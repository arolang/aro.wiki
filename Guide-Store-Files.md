# Store Files

Store files provide **file-backed repositories** — YAML files that automatically seed and optionally persist repository data. Place a `.store` file alongside your `.aro` source files, and its contents become available as a repository before your application starts.

## Quick Start

Create a YAML file with the `.store` extension:

```yaml
# products.store
- id: p1
  name: Widget
  price: 9.99
- id: p2
  name: Gadget
  price: 24.99
- id: p3
  name: Gizmo
  price: 14.99
```

The repository is ready to use — no loading or importing needed:

```aro
(Application-Start: My Shop) {
    Retrieve the <products> from the <products-repository>.
    Compute the <count: length> from <products>.
    Log <count> to the <console>.  (* Output: 3 *)

    Retrieve the <widget> from the <products-repository> where <id> is "p1".
    Extract the <name> from the <widget: name>.
    Log <name> to the <console>.  (* Output: Widget *)

    Return an <OK: status> for the <startup>.
}
```

## Naming Convention

The filename determines the repository name by appending `-repository`:

| File | Repository |
|------|-----------|
| `users.store` | `users-repository` |
| `config.store` | `config-repository` |
| `products.store` | `products-repository` |
| `order-items.store` | `order-items-repository` |

## File Format

Store files use YAML — consistent with `aro.yaml` and `plugin.yaml`. Each top-level list entry becomes a repository item:

```yaml
# Each entry should have an "id" field for identity-based operations
- id: admin
  name: Admin User
  role: admin
  email: admin@example.com
- id: guest
  name: Guest User
  role: viewer
```

If an entry doesn't have an `id` field, ARO generates a UUID automatically.

## Read-Only vs Writable

### Read-Only (Default)

By default, `.store` files are **read-only seed data**. Runtime `Store` and `Delete` operations modify the in-memory repository but never touch the file on disk.

This is the right choice for:
- Reference data (countries, categories, product catalogs)
- Default configuration
- Secrets and API keys (add to `.gitignore`)

### Writable Stores

To make a store **writable** — meaning runtime changes persist back to the file — set the POSIX **other-write** permission bit:

```bash
chmod o+w sessions.store
```

When the `o+w` bit is set, ARO:

1. Seeds the repository from the file at startup
2. Monitors `Store`, `Update`, and `Delete` operations on that repository
3. Debounces changes (1-second window) to batch rapid mutations
4. Writes changes atomically via a temporary file and rename
5. Flushes all dirty stores on graceful shutdown (SIGINT/SIGTERM)

> **Write-back** is active under `aro run`, the REPL, **and compiled binaries** (`aro build`). In a binary, changes persist to the `.store` file next to the executable — see [Compiled Binaries](#compiled-binaries) below.

```bash
# Create a writable store for session data
touch sessions.store
chmod o+w sessions.store
```

```aro
(createSession: Session API) {
    Extract the <data> from the <request: body>.
    Create the <session> with <data>.
    Store the <session> into the <sessions-repository>.
    (* This Store will be persisted back to sessions.store *)
    Return a <Created: status> with <session>.
}
```

### Checking Permissions

```bash
ls -la *.store
# -rw-r--r--  products.store    (read-only: o-w)
# -rw-r--rw-  sessions.store    (writable: o+w)
```

## Behavior Summary

| Aspect | Read-Only | Writable |
|--------|-----------|----------|
| **Load timing** | Before `Application-Start` | Before `Application-Start` |
| **Read access** | Normal `Retrieve` | Normal `Retrieve` |
| **Store/Delete** | In-memory only | In-memory + persisted to file |
| **File on disk** | Never modified | Updated on flush |
| **Observers** | Fire normally | Fire normally |
| **Missing file** | Repository starts empty | Repository starts empty; file created on first flush |
| **`aro build`** | Embedded as read-only seed data | Persisted back to the `.store` next to the binary (debounced + flushed on shutdown) |

## Crash Behavior

| Mode | What happens on crash |
|------|----------------------|
| Read-only | No risk — file is never modified |
| Writable | At most ~1 second of changes lost (debounce window) |

All writable stores flush during graceful shutdown. If the process is killed with SIGKILL or crashes, only changes within the last debounce window are lost.

## Compiled Binaries

Writable `.store` files persist in compiled binaries, just like under `aro run`. `aro build` succeeds whether or not a store is writable, and it keeps the `o+w` bit meaningful: the persistence target is the `.store` file sitting **next to the binary** (in the executable's directory), which must be writable by the user running it.

```bash
chmod o+w sessions.store
aro build ./MyApp
# Note: sessions.store is writable — runtime changes persist to
#       ./sessions.store next to the binary.
```

At runtime the binary:

1. Seeds its repositories from the `.store` files discovered next to the executable.
2. For **writable** stores, persists `Store` / `Update` / `Delete` changes back to the `.store` file — debounced during the run and flushed on graceful shutdown (both normal exit and Ctrl-C), exactly like the interpreter.

**Read-only** (`o-w`) stores stay read-only in the binary: they seed repositories, but runtime changes are not written back.

```bash
chmod o-w products.store   # read-only: seed data only, no write-back
aro build ./MyApp
```

> Writable-store persistence in compiled binaries landed via [issue #442](https://git.ausdertechnik.de/arolang/aro/-/issues/442). If the directory next to the binary is not writable, the store falls back to read-only (seed-only) behavior.

## Application Structure

```
MyApp/
├── openapi.yaml         # OpenAPI contract
├── main.aro             # Application-Start
├── handlers.aro         # HTTP handlers
├── products.store       # Read-only: product catalog
├── config.store         # Read-only: application config
└── sessions.store       # Writable: persisted session data (chmod o+w)
```

## Use Cases

### Reference Data

```yaml
# countries.store
- id: US
  name: United States
  currency: USD
- id: DE
  name: Germany
  currency: EUR
- id: JP
  name: Japan
  currency: JPY
```

### Application Configuration

```yaml
# config.store
- id: max-retries
  value: 3
- id: timeout-seconds
  value: 30
- id: feature-dark-mode
  value: true
```

```aro
(Application-Start: My App) {
    Retrieve the <timeout-config> from the <config-repository> where <id> is "timeout-seconds".
    Extract the <timeout> from the <timeout-config: value>.
    Configure the <http-client: timeout> with <timeout>.
    (* ... *)
}
```

### Secrets (gitignored)

```yaml
# secrets.store (add to .gitignore!)
- id: api-key
  value: sk-abc123...
- id: db-url
  value: postgres://user:pass@host:5432/db
```

### Simple Persistence

```bash
# Make writable for runtime persistence
touch cart.store
chmod o+w cart.store
```

```aro
(addToCart: Cart API) {
    Extract the <item> from the <request: body>.
    Store the <item> into the <cart-repository>.
    Return a <Created: status> with <item>.
}
```

## Interaction with Repository Features

Store files work seamlessly with all existing repository features:

- **Repository Observers** do **not** fire for seeded entries. Seeding writes
  straight into repository storage before `Application-Start`, without emitting
  `RepositoryChangedEvent`, so an observer sees only the changes your program
  makes at runtime. If you need to react to seed data, `Retrieve` it in
  `Application-Start`.
- **TTL and maxSize** can be configured normally via `Configure` action
- **Filtered retrieval** works with `where <field> is <value>` on seeded data
- **Index-based access** (`:first`, `:last`, `:0`) works on seeded data

## Next Steps

- [Repositories](Guide-Repositories) - Full repository documentation
- [File System](Guide-File-System) - File I/O operations
- [Events](Guide-Events) - Event-driven patterns
