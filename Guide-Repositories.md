# Repositories

Repositories provide persistent in-memory storage that survives across HTTP requests and event handlers. Unlike regular variables which are scoped to a single feature set execution, repositories maintain state for the lifetime of the application.

## Overview

In ARO, each HTTP request creates a fresh execution context. Variables defined in one request aren't available in another:

```aro
(* This won't work - the count resets on every request *)
(recordHit: Counter API) {
    Create the <count> with 0.
    Compute the <new-count> from <count> + 1.
    Return an <OK: status> with <new-count>.
}
```

Repositories solve this by providing shared storage:

```aro
(recordHit: Counter API) {
    Create the <hit> with { seen: <now> }.
    Store the <hit> into the <hit-repository>.
    Retrieve the <hits> from the <hit-repository>.
    Compute the <total: length> from <hits>.
    Return an <OK: status> with { count: <total> }.
}

(getCount: Counter API) {
    Retrieve the <hits> from the <hit-repository>.
    Compute the <total: length> from <hits>.
    Return an <OK: status> with { count: <total> }.
}
```

## Repository Naming Convention

Repository names **must** end with `-repository`. This is how ARO distinguishes repositories from regular variables — any `<...>` object whose name ends in `-repository` is routed to the repository storage service:

```aro
(* These are repositories *)
<user-repository>
<message-repository>
<order-repository>
<session-repository>

(* These are NOT repositories - just regular variables *)
<users>
<messages>
<user-data>
```

The naming convention:
- Makes repositories visually distinct in code
- Enables automatic persistence by the runtime
- Follows ARO's self-documenting code philosophy

## Storing Data

Use the `Store` action to save data to a repository:

```aro
Store the <data> into the <name-repository>.
```

`Store` is a **RESPONSE**-role action. Its verbs are `Store`, `Save`, and `Persist`, and it accepts the prepositions `into` and `to`.

### Preposition Variants

Both of these are equivalent:

```aro
Store the <user> into the <user-repository>.
Store the <user> to the <user-repository>.
```

`in` is **not** a preposition ARO accepts — `Store the <user> in the
<user-repository>.` is a parse error.

### Storage Semantics

Repositories store items as an ordered collection, but how a `Store` behaves depends on the value:

**Objects (dictionaries) are upserted by `id`:**

- If the object has no `id` field, the runtime **auto-generates a UUID** and adds it as `id`.
- If the object already has an `id` that matches an existing entry, the entry is **updated** in place.
- If an object has no `id` but has a `name` or `key` field, it is upserted by that identity field (the existing entry's generated `id` is reused).

```aro
(* No id → runtime generates one and appends a new entry *)
Create the <user> with { name: "Ada", email: "ada@example.com" }.
Store the <user> into the <user-repository>.

(* Same id → updates the existing entry in place *)
Create the <user> with { id: "42", name: "Ada Lovelace" }.
Store the <user> into the <user-repository>.
```

**Plain (non-object) values are appended** in insertion order.

**Duplicate stores are a no-op.** Storing an object whose `id` already maps to an *identical* value — or a plain value that already exists — is ignored, and no observer event fires (see [Repository Observers](#repository-observers)).

**Arrays are flattened.** Storing an array stores each element individually rather than storing the array as a single item:

```aro
(* Stores three separate entries, not one array entry *)
Create the <urls> with ["a", "b", "c"].
Store the <urls> into the <crawled-repository>.
```

### Capturing the Stored Value (with generated id)

Because objects receive an auto-generated `id`, you often want the stored value back. Use the qualifier-as-name form to bind the stored result — including its generated `id` — to a new variable:

```aro
(createUser: User API) {
    Extract the <user-data> from the <request: body>.
    Create the <user> with <user-data>.

    (* <stored-user> holds the user data WITH the generated id *)
    Store the <stored-user: user> into the <user-repository>.

    Return a <Created: status> with <stored-user>.
}
```

### Detecting New vs Duplicate

After a `Store`, the runtime binds `<new-entry>` to `1` when a new item was created, or `0` when the store was a duplicate or an update. This enables atomic store-and-check patterns without a separate lookup:

```aro
Store the <url> into the <crawled-repository>.
Emit a <ProcessUrl: event> with { url: <url> } when <new-entry> == 1.
```

### Example: Storing Messages

```aro
(postMessage: Chat API) {
    Extract the <data> from the <request: body>.
    Extract the <text> from the <data: message>.
    Extract the <author> from the <data: author>.

    Create the <message> with {
        text: <text>,
        author: <author>,
        timestamp: now
    }.

    Store the <message> into the <message-repository>.

    Return a <Created: status> with <message>.
}
```

## Retrieving Data

Use the `Retrieve` action to fetch data from a repository:

```aro
Retrieve the <items> from the <name-repository>.
```

`Retrieve` is a **REQUEST**-role action. Its verbs are `Retrieve`, `Fetch`, `Load`, and `Find`, and it reads with the `from` preposition.

### Return Value

- Returns a **list** of all stored items, in insertion order
- Returns an **empty list** `[]` if the repository is empty or doesn't exist
- Never throws an error for missing repositories

A miss is an empty list, not a null — so guard it with `is empty`, not
`is null`:

```aro
Retrieve the <user> from the <user-repository> where <id> is "999".
Return a <NotFound: status> for the <lookup> when <user> is empty.
```

### Example: Retrieving All Messages

```aro
(getMessages: Chat API) {
    Retrieve the <messages> from the <message-repository>.
    Return an <OK: status> with { messages: <messages> }.
}
```

### Filtered Retrieval

Use `where` to filter results. **The field name must be wrapped in angle brackets**, and the comparison uses `is` (or `=`):

```aro
(getUser: User API) {
    Extract the <user-id> from the <pathParameters: id>.
    Retrieve the <user> from the <user-repository> where <id> is <user-id>.
    Return an <OK: status> with <user>.
}
```

Both spellings of equality are accepted:

```aro
Retrieve the <user> from the <user-repository> where <id> is <user-id>.
Retrieve the <user> from the <user-repository> where <id> = <user-id>.
```

### Operators, and a bug to know about

A `where` clause understands the full operator set — `is`, `is not`, `=`, `==`,
`!=`, `<`, `<=`, `>`, `>=`, `in`, `not in`, `between`, `contains`,
`starts with`, `ends with`, `matches` — chained with `and` / `or` and grouped
with parentheses. On a repository `Retrieve` that only holds for **compound**
clauses:

```aro
(* Works: two predicates, so the runtime retrieves and filters properly *)
Retrieve the <adults> from the <user-repository> where <age> > 18 and <age> < 65.
Retrieve the <locals> from the <user-repository> where <city> is "Rome" and <age> > 18.
```

> **A single non-equality predicate is silently matched on equality**
> ([#565](https://git.ausdertechnik.de/arolang/aro/-/issues/565)). Repository
> storage resolves a lone predicate through its equality index, ignoring the
> operator, so `where <age> > 18` asks for `age == 18` and usually returns `[]`.
> Equality (`is` / `=`) is unaffected. When you need one non-equality
> predicate, retrieve the list and `Filter` it — that path always honours the
> operator:
>
> ```aro
> Retrieve the <all-users> from the <user-repository>.
> Filter the <adults> from the <all-users> where <age> > 18.
> ```

**Single-match shortcut:** when a `where` clause matches exactly one entry, `Retrieve` returns that entry directly (an object), not a one-element list. This is why `where <id> is <user-id>` above binds a single `<user>`.

### Single Item Retrieval

Use specifiers to retrieve a single item from a repository:

```aro
(* Get the most recently stored item *)
Retrieve the <message> from the <message-repository: last>.

(* Get the first stored item *)
Retrieve the <message> from the <message-repository: first>.

(* Get by numeric index - 0 = most recent *)
Retrieve the <latest> from the <message-repository: 0>.
Retrieve the <second-latest> from the <message-repository: 1>.
```

Numeric indices count from most recently added (0 = newest, 1 = second newest, etc.).

This is useful when you only need one item, like the latest message in a chat:

```aro
(getLatestMessage: Chat API) {
    Retrieve the <message> from the <message-repository: last>.
    Return an <OK: status> with { message: <message> }.
}
```

If the repository is empty, a specifier retrieval returns an empty string.

## Repository Scope

Repositories are keyed by **name alone** and are shared across the entire application. Any feature set that references a repository by the same name reads and writes the *same* storage — regardless of its business activity, event type, or file:

```aro
(* Business activity: "Chat API" *)
(postMessage: Chat API) {
    Store the <message> into the <message-repository>.
    Return a <Created: status> with <message>.
}

(* Different business activity, but the SAME <message-repository> *)
(Archive Message: MessageArchived Handler) {
    Retrieve the <messages> from the <message-repository>.
    (* sees everything postMessage stored *)
    Return an <OK: status> with <messages>.
}
```

**Implication:** because repository names are global, choose names that are unique across the whole application. Two unrelated domains that both use `<message-repository>` will share one storage container. Prefix domain-specific repositories to keep them distinct (`<chat-message-repository>`, `<audit-message-repository>`).

### Shared across callers, too

"Shared across the entire application" includes callers. A repository does not
belong to whoever triggered the feature set, so on a multi-user server every
visitor reads and writes the same rows:

```aro
(addToCart: Shop API) {
    Extract the <item> from the <request: body>.
    Store the <item> into the <cart-repository>.   (* everyone's cart *)
    Return a <Created: status> with <item>.
}
```

That is correct for a catalogue, a cache or a rate-limit table, and wrong for
anything belonging to a person.

### Declaring who a repository belongs to

A repository's scope is a `Configure` setting, next to its `ttl` and `maxSize`
(ARO-0094, and #886 for why it is `Configure` rather than a verb of its own):

```aro
(Application-Start: Shop) {
    Configure the <catalogue-repository: scope> with "application".
    Configure the <cart-repository: scope>      with "session".
    Configure the <sessions-repository: scope>  with "application".

    Start the <http-server> with <contract>.
    Keepalive the <application> for the <events>.
    Return an <OK: status> for the <startup>.
}
```

Setting a scope *and* a TTL takes one statement, because two `Configure`
statements naming one repository are an immutable rebind:

```aro
Configure the <cart-repository> with { scope: "session", ttl: 3600 }.
```

The handler above is now correct as written — `Store the <item> into the
<cart-repository>.` writes to the cart of whoever is calling, and two visitors
have two carts. No statement restates the scope, which is the point: a filter
you have to remember on every line is a safety property you will eventually
forget.

| Scope | Belongs to | Lives until |
|-------|-----------|-------------|
| `"application"` | the whole program — the default, and what every repository was before | the process ends |
| `"session"` | one authenticated caller, across requests and reconnects | the session expires or is revoked |
| `"connection"` | one transport connection, identifying nobody | the socket closes |

`session` and `connection` are separate because the difference is a security
property. A session is an identity: something authenticated it, it survives a
reconnect, and it can be revoked. A connection is a transport lifetime: anyone
who can open a socket has one. A TCP peer therefore gets `connection` and not
`session`, until `Attach` promotes it.

A caller-scoped repository that cannot find its caller **fails**:

```
Cannot store the item into the cart-repository. cart-repository is
session-scoped and this feature set has no session.
```

Never the application-wide repository, and never an empty one — both are silent,
and the first is one user reading another's data. `aro check` reports the cases
it can see statically, such as a session-scoped repository touched from
`Application-Start`.

### Where the caller comes from

| Transport | Identity | Resolved |
|-----------|----------|----------|
| HTTP | the session cookie | on every request, before any feature set runs |
| WebSocket | the cookie on the upgrade | once, at the upgrade, then held for the connection |
| TCP socket | the connection | at connect; `Attach` promotes it to a session |

The cookie is declared in `openapi.yaml`, because ARO is contract-first and the
session is part of the contract:

```yaml
components:
  securitySchemes:
    sessionAuth:
      type: apiKey
      in: cookie
      name: aro_session
```

It carries an opaque id and nothing else; the state lives in an ordinary
application-scoped `sessions-repository` that your program declares. That is
what makes logout a `Delete` statement rather than a framework feature — a
framework that puts the session *in* the cookie cannot revoke it.

`Examples/SessionScopedCart` is a complete shop, and ARO-0094 has the cookie's
full requirements, the eviction rules and what `Attach` does.

## Complete Example: Simple Chat Application

### main.aro

```aro
(Application-Start: Simple Chat) {
    Log "Starting Simple Chat..." to the <console>.
    Start the <http-server> with <contract>.
    Keepalive the <application> for the <events>.
    Return an <OK: status> for the <startup>.
}
```

### api.aro

```aro
(* GET /status - Return the last message *)
(getStatus: Simple Chat API) {
    Retrieve the <message> from the <message-repository: last>.
    Return an <OK: status> with { message: <message> }.
}

(* POST /status - Store a new message *)
(postStatus: Simple Chat API) {
    Extract the <message> from the <request: body>.

    Store the <message> into the <message-repository>.

    Return a <Created: status> with { message: <message> }.
}
```

### Testing

```bash
# Post a message
curl -X POST http://localhost:8080/status \
  -H 'Content-Type: application/json' \
  -d '{"message":"Hello!"}'

# Post another message
curl -X POST http://localhost:8080/status \
  -H 'Content-Type: application/json' \
  -d '{"message":"World!"}'

# Get the last message
curl http://localhost:8080/status
```

## Deleting from Repositories

Use the `Delete` action with a `where` clause to remove items from a repository. As with `Retrieve`, the field name is wrapped in angle brackets:

```aro
Delete the <user> from the <user-repository> where <id> is <userId>.
```

`Delete` is an **OWN**-role action. Its verbs are `Delete`, `Remove`, `Destroy`, and `Clear`, and it accepts the prepositions `from` and `for`.

### Example: Deleting a User

```aro
(deleteUser: User API) {
    Extract the <userId> from the <pathParameters: id>.
    Delete the <user> from the <user-repository> where <id> is <userId>.
    Return an <OK: status> with { deleted: <userId> }.
}
```

`Delete`'s `where` clause takes exactly **one** predicate. `and` / `or` is
rejected by `aro check`, which suggests the two ways round it: one `Delete`
statement per predicate (AND semantics), or `Filter` what should remain and
store it back.

The result variable (`user` in this example) holds a `DeleteResult`, not the
deleted rows — it prints as `DeleteResult(target: "user", success: true)` and
has no readable fields (`<user: success>` is a type error). If you need the row
you are about to delete, `Retrieve` it first.

### Clearing a Repository

A `Delete` (or `Clear`) with **no** `where` clause empties the entire repository and emits a single `deleted` change event:

```aro
Clear the <all> from the <session-repository>.
```

## Updating an Entry

There are two ways to change an entry.

**Patch in place with `Update … into`.** The patch object is shallow-merged
into the matching entry, so fields you leave out survive:

```aro
(updateUser: User API) {
    Extract the <user-id> from the <pathParameters: id>.
    Extract the <patch> from the <request: body>.

    Update the <patch> into the <user-repository> where <id> is <user-id>.

    Retrieve the <user> from the <user-repository> where <id> is <user-id>.
    Return an <OK: status> with <user>.
}
```

**Or retrieve, modify, re-store.** Because objects are upserted by `id` (see
[Storage Semantics](#storage-semantics)), storing a modified object with the
same `id` replaces the existing entry:

```aro
Retrieve the <existing-user> from the <user-repository> where <id> is <user-id>.
Merge the <updated-user: existing-user> with <update-data>.
Store the <updated-user> into the <user-repository>.
```

`Merge` (verbs `Merge`/`Combine`) shallow-merges the update object into the existing one. `Update` (verbs `Update`/`Modify`/`Change`/`Set`/`Configure`) can also set individual fields, e.g. `Update the <user: email> with <new-email>.`

## Repository Observers

Repository observers are feature sets that automatically react to repository changes. They receive access to both old and new values, enabling audit logging, synchronization, and reactive patterns.

### Observer Syntax

Create an observer by naming your feature set's business activity as `{repository-name} Observer`:

```aro
(Audit Changes: user-repository Observer) {
    Extract the <changeType> from the <event: changeType>.
    Extract the <entityId> from the <event: entityId>.
    Extract the <repositoryName> from the <event: repositoryName>.

    Compute the <message> from "[AUDIT] " ++ <repositoryName> ++ ": " ++ <changeType> ++ " (id: " ++ <entityId> ++ ")".
    Log <message> to the <console>.

    Return an <OK: status> for the <audit>.
}
```

> String values are concatenated with `++`. The `+` operator is arithmetic only
> and raises a type error on strings.

### Event Payload

Observers subscribe to the `RepositoryChangedEvent`, whose fields are read via `<event: field>`:

| Field | Type | Description |
|-------|------|-------------|
| `repositoryName` | String | The repository name (e.g., "user-repository") |
| `changeType` | String | "created", "updated", or "deleted" |
| `entityId` | String? | ID of the changed entity (nil for non-object values) |
| `newValue` | Any? | The new value (nil for deletes) |
| `oldValue` | Any? | The previous value (nil for creates) |
| `timestamp` | Date | When the change occurred |

Each `<event: ...>` reference accesses **one** level of specifier. To read a
nested field of `oldValue`/`newValue`, extract the object first, then extract
the field from it:

```aro
Extract the <old> from the <event: oldValue>.
Extract the <old-name> from the <old: name>.
```

### Change Types

Observers are triggered for three types of changes:

- **created**: New item stored (no previous entry with a matching `id`)
- **updated**: Existing item modified (matched by `id`, and the value actually changed)
- **deleted**: Item removed using the `Delete` action

### When Observers Fire

Observers fire only for **actual changes** to the repository:

| Change Type | Trigger Condition | Observer Fires? |
|-------------|-------------------|-----------------|
| `created` | New entry stored (value didn't exist) | Yes |
| `updated` | Existing entry modified (matched by `id`) | Yes |
| `deleted` | Entry removed via `Delete`/`Clear` | Yes |
| duplicate | Identical value stored again | **No** |

**Important:** Storing a duplicate value is a no-op — the repository ignores it and no observer event fires. This provides automatic deduplication without manual checks.

```aro
(* First store: observer fires with changeType = "created" *)
Store the <url> into the <crawled-repository>.

(* Second store of same URL: no observer fires *)
Store the <url> into the <crawled-repository>.
```

### Store OR Emit, Not Both

A common anti-pattern is combining `Store` with `Emit` in the same handler:

```aro
(* Anti-pattern: Store + Emit *)
Store the <url> into the <crawled-repository>.
Emit a <ProcessUrl: event> with { url: <url> }.  (* Redundant! *)
```

**Prefer observers instead.** Handlers that store data shouldn't also emit events for the same logical action — that's what repository observers are for:

```aro
(Queue URL: QueueUrl Handler) {
    (* Just store — observer handles the rest *)
    Store the <url> into the <crawled-repository>.
    Return an <OK: status> for the <queue>.
}

(Process New URLs: crawled-repository Observer) {
    (* Only fires for genuinely new URLs *)
    Extract the <url> from the <event: newValue>.
    Emit a <ProcessUrl: event> with { url: <url> }.
    Return an <OK: status> for the <processing>.
}
```

This pattern provides:
- **Separation of concerns**: Handlers store, observers react
- **Automatic deduplication**: Observers only fire for new entries
- **Extensibility**: Add more observers without changing the handler

### Conditional Observers

To act only on specific change types, use a `when` guard on the relevant statements (there is no `Compare ... equals` guard). The condition is an expression using `==`, `!=`, etc.:

```aro
(Track User Renames: user-repository Observer) {
    Extract the <changeType> from the <event: changeType>.
    Extract the <entityId> from the <event: entityId>.

    Extract the <old> from the <event: oldValue> when <changeType> == "updated".
    Extract the <new> from the <event: newValue> when <changeType> == "updated".
    Extract the <old-name> from the <old: name> when <changeType> == "updated".
    Extract the <new-name> from the <new: name> when <changeType> == "updated".

    Compute the <message> from "User " ++ <entityId> ++ " renamed from " ++ <old-name> ++ " to " ++ <new-name>.
    Log <message> to the <console> when <changeType> == "updated".

    Return an <OK: status> for the <tracking>.
}
```

### Multiple Observers

You can have multiple observers for the same repository. All matching observers run concurrently:

```aro
(* Audit logging observer *)
(Log All Changes: user-repository Observer) {
    Extract the <changeType> from the <event: changeType>.
    Log <changeType> to the <console>.
    Return an <OK: status> for the <logging>.
}

(* Delete-only notification observer *)
(Notify Admin: user-repository Observer) {
    Extract the <changeType> from the <event: changeType>.
    Extract the <entityId> from the <event: entityId>.
    Send the <notification> to the <admin-email> when <changeType> == "deleted".
    Return an <OK: status> for the <notification>.
}
```

### List Storage with Per-Item Events

Because `Store` flattens arrays, storing a list emits **one `RepositoryChangedEvent` per new item** rather than a single event for the whole list. Observers therefore process each item individually and concurrently:

```aro
(Application-Start: Batch Processor) {
    Create the <directories> with ["foo", "foo/bar", "baz"].

    (* Stores three entries → fires the observer three times *)
    Store the <directories> into the <directory-repository>.

    Keepalive the <application> for the <events>.
    Return an <OK: status> for the <batch>.
}

(Process Directory: directory-repository Observer) {
    (* Extract ONE item - not the entire list *)
    Extract the <dir-path> from the <event: newValue>.
    Make the <created> to the <path: dir-path>.
    Log "Created:" to the <console>.
    Log <dir-path> to the <console>.
    Return an <OK: status> for the <processing>.
}
```

## TTL and Max Size (Eviction)

Repositories can be bounded by a maximum item count and/or a time-to-live. Configure a repository with the `Configure` verb (an alias of `Update`) using the `maxSize` or `ttl` specifier — typically once, in `Application-Start`:

```aro
(* Keep at most 100 items; oldest evicted first (FIFO) *)
Configure the <cache-repository: maxSize> with 100.
```

```aro
(* Items older than 60 seconds are invisible to Retrieve *)
Configure the <session-repository: ttl> with 60.
```

Because a repository's config object is an immutable binding, apply **one** `Configure` per repository per feature set (a second `Configure` of the same repository in the same feature set is rejected as a rebind).

When a `maxSize` cap evicts the oldest item, the runtime emits a `RepositoryEvictedEvent`. Handle it with the `{repository-name} Evicted Handler` business activity:

```aro
(Log Eviction: cache-repository Evicted Handler) {
    Extract the <item> from the <event: evictedItem>.
    Extract the <reason> from the <event: reason>.
    Log "Evicted:" to the <console>.
    Log <item> to the <console>.
    Return an <OK: status> for the <log>.
}
```

The eviction event exposes `repositoryName`, `evictedItem`, and `reason` (currently `"maxSize"`).

## Lifetime and Persistence

### Application Lifetime

Repositories persist for the **lifetime of the application**:

- Created when first accessed
- Survive across all HTTP requests and event handlers
- Cleared when the application restarts

### In-Memory Only

Built-in repositories are **in-memory only**:

- Data is lost when the application stops
- No external database required
- Fast and simple for prototyping and stateful services

You have two ways to add durability:

1. **Seed from `.store` files** — YAML files placed alongside your `.aro` sources populate the matching repository at startup (seed-only; see below).
2. **Use a database plugin** — for read/write persistence, back your data with a database via the `Call` action (e.g. the SQLite plugin, below).

## Persistent Storage with a Database (SQLite)

For durable, queryable storage, use a database plugin instead of a built-in repository. The `Call` action runs SQL through the plugin's `query` (reads) and `execute` (writes) handlers. See `Examples/SQLiteExample`:

```aro
(* Write *)
Call the <insert> from the <sqlite: execute> with {
    sql: "INSERT INTO users (name, email) VALUES ('Alice', 'alice@example.com')"
}.
Extract the <new-id> from the <insert: lastInsertRowid>.

(* Read *)
Call the <result> from the <sqlite: query> with {
    sql: "SELECT * FROM users ORDER BY id"
}.
Extract the <users> from the <result: rows>.
```

`execute` returns fields such as `changes` (rows affected) and `lastInsertRowid`; `query` returns `rows`. Unlike the in-memory `where`-clause, SQL gives you full filtering, ordering, and joins.

## Best Practices

### Use Descriptive, Globally Unique Repository Names

Repository names are global (see [Repository Scope](#repository-scope)), so make them unambiguous:

```aro
(* Good - clear and unlikely to collide *)
<user-repository>
<pending-order-repository>
<session-token-repository>

(* Avoid - generic names that may collide across domains *)
<data-repository>
<message-repository>   (* which domain's messages? *)
```

### One Repository Per Domain Concept

```aro
(* Good - separate repositories for different concepts *)
<user-repository>
<order-repository>
<product-repository>

(* Avoid - mixing concepts *)
<everything-repository>
```

### Keep Repository Data Simple

Store simple, serializable objects. Give them an `id` if you need stable identity, or let the runtime generate one:

```aro
(* Good - simple object *)
Create the <user> with {
    id: <id>,
    name: <name>,
    email: <email>
}.
Store the <user> into the <user-repository>.

(* Avoid - complex nested structures *)
Store the <entire-request-context> into the <debug-repository>.
```

## Store Files

Repositories can be seeded from **`.store` files** — YAML files placed alongside your `.aro` source files. A `.store` file automatically populates the matching repository before `Application-Start` executes.

See the full [Store Files](Guide-Store-Files) guide.

## Next Steps

- [Store Files](Guide-Store-Files) - File-backed repository seeding
- [Variables](Guide-Variables) - Variable scoping and data flow
- [Events](Guide-Events) - Event-driven communication
- [Services](Guide-Services) - External service integration
