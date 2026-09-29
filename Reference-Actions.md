# Actions Reference

Complete reference for all built-in actions in ARO.

## Quick Reference Table

The **Role** column is the action's actual `ActionRole` from the runtime
(`request`, `own`, `response`, `export`, or `server`). Sections further below
group actions by domain (Terminal, File, Git, Test) for discoverability.

| Action | Role | Description | Example |
|--------|------|-------------|---------|
| **Extract** | REQUEST | Pull data from structured source | `Extract the <id> from the <request: params>.` |
| **Retrieve** | REQUEST | Fetch from repository | `Retrieve the <user> from the <users> where <id> is <id>.` |
| **Request** | REQUEST | Make HTTP request | `Request the <data> from the <api-url>.` |
| **Read** | REQUEST | Read from file | `Read the <config> from the <file: "./config.json">.` |
| **Probe** | REQUEST | Check reachability of a target | `Probe the <reachability> from <target>.` |
| **Receive** | REQUEST | Receive data from a socket/event | `Receive the <packet> from the <socket: message>.` |
| **Stream** | REQUEST | Subscribe to a streaming source | `Stream the <events> from the <event-source>.` |
| **List** | REQUEST | List directory contents | `List the <files> from the <directory: src-path>.` |
| **Stat** | REQUEST | Get file metadata | `Stat the <info> for the <file: "./doc.pdf">.` |
| **Exists** | REQUEST | Check file existence | `Exists the <found> for the <file: "./config.json">.` |
| **Pull** | REQUEST | Pull from Git remote | `Pull the <updates> from the <git>.` |
| **Clone** | REQUEST | Clone a Git repository | `Clone the <repo> from the <git> with { url: "...", path: "./out" }.` |
| **Prompt** | REQUEST | Prompt user for terminal input | `Prompt the <input> for "Enter your name: ".` |
| **Select** | REQUEST | Present terminal selection menu | `Select the <choice> from the <options> with "Pick one".` |
| **Create** | OWN | Create new data | `Create the <user> with { name: "Alice" }.` |
| **Compute** | OWN | Perform calculations | `Compute the <total> for the <items>.` |
| **Transform** | OWN | Convert/map data | `Transform the <dto> from the <entity>.` |
| **Validate** | OWN | Check against rules | `Validate the <data> for the <schema>.` |
| **Compare** | OWN | Compare two values into a new result | `Compare the <check> from the <hash> against the <stored>.` |
| **Parse** | REQUEST | Parse structured text | `Parse the <document> from the <html-content>.` |
| **Exec** | OWN | Execute shell command | `Exec the <result> for the <command: "ls"> with "-la".` |
| **Clear** | OWN | Clear the terminal screen | `Clear the <terminal>.` |
| **Update** | OWN | Modify existing data, or patch a stored record | `Update the <user> with <changes>.` |
| **Stage** | OWN | Stage files for Git commit | `Stage the <files> to the <git> with ".".` |
| **Checkout** | OWN | Switch Git branches | `Checkout the <branch> from the <git> with "feature/x".` |
| **Map** | OWN | Transform collection elements | `Map the <names> from the <users: name>.` |
| **Filter** | OWN | Select matching elements | `Filter the <active> from the <users> where <status> is "active".` |
| **Reduce** | OWN | Aggregate collection | `Reduce the <total> as Float from the <items> with sum(<amount>).` |
| **Reverse** | OWN | Reverse a collection | `Reverse the <backwards> for the <items>.` |
| **Group** | OWN | Partition collection by field | `Group the <status-groups> from the <orders> by "status".` |
| **Sort** | OWN | Order collection | `Sort the <ranked: descending> for the <users> by "score".` |
| **Split** | OWN | Split string by regex | `Split the <parts> from the <string> by /,/.` |
| **Join** | OWN | Join a collection into a string | `Join the <sentence> from the <words>.` |
| **Merge** | OWN | Combine data | `Merge the <existing-user> with <update-data>.` |
| **Sleep** | OWN | Pause execution (bare numbers are seconds) | `Sleep the <pause> for 500ms.` |
| **Accept** | OWN | Accept state transition | `Accept the <order: placed>.` |
| **Call** | OWN | Call external API / plugin | `Call the <result> via <API: POST /users>.` |
| **Return** | RESPONSE | Return result | `Return an <OK: status> with <data>.` |
| **Throw** | RESPONSE | Throw error | `Throw a <NotFound: error> for the <user>.` |
| **Log** | RESPONSE | Write to logs | `Log "Done" to the <console>.` |
| **Send** | RESPONSE | Send to destination | `Send the <email> to the <recipient>.` |
| **Write** | RESPONSE | Write to file | `Write the <data> to the <file: "./out.txt">.` |
| **Append** | RESPONSE | Append to file | `Append the <line> to the <file: "./log.txt">.` |
| **Notify** | RESPONSE | Send notification | `Notify the <admin> with "alert".` |
| **Broadcast** | RESPONSE | Send to all connections | `Broadcast the <msg> to the <socket-server>.` |
| **Render** | RESPONSE | Render a template to a sink | `Render the <screen> to the <console>.` |
| **Store** | RESPONSE | Save to repository | `Store the <user> into the <users>.` |
| **Publish** | EXPORT | Make globally available | `Publish as <config> <settings>.` |
| **Emit** | EXPORT | Emit domain event | `Emit a <UserCreated: event> with <user>.` |
| **Schedule** | EXPORT | Schedule a recurring event | `Schedule the <heartbeat> with 30.` |
| **Commit** | EXPORT | Create a Git commit | `Commit the <commit> to the <git> with "feat: add login flow".` |
| **Push** | EXPORT | Push to a Git remote | `Push the <result> to the <git>.` |
| **Tag** | EXPORT | Create a Git tag | `Tag the <release> for the <git> with "v1.0.0".` |
| **Delete** | OWN | Remove data | `Delete the <user> from the <users> where <id> is <id>.` |
| **CreateDirectory** | SERVER | Create directory | `Make the <directory> at the <path: "./out">.` |
| **Copy** | SERVER | Copy file/directory | `Copy the <file: "./a.txt"> to the <destination: "./b.txt">.` |
| **Move** | SERVER | Move/rename file | `Move the <file: "./old.txt"> to the <destination: "./new.txt">.` |
| **Start** | SERVER | Start a service | `Start the <http-server> with <Contract>.` |
| **Stop** | SERVER | Stop a service | `Stop the <http-server> with <application>.` |
| **Listen** | SERVER | Attach a listener to a stream | `Listen the <keyboard> to the <stdin>.` |
| **Connect** | SERVER | Connect a socket client | `Connect the <conn> to the <host> with { port: 5432 }.` |
| **Close** | SERVER | Close connection | `Close the <connection>.` |
| **Keepalive** | SERVER | Keep app running | `Keepalive the <app> for the <events>.` |
| **Given** | OWN | Test precondition | `Given the <user> with { name: "Test" }.` |
| **When** | OWN | Test action | `When the <action> from the <input>.` |
| **Then** | OWN | Test expectation | `Then the <result> with <expected>.` |
| **Assert** | OWN | Assert condition | `Assert the <value> for the <expected>.` |

## Action Categories

The runtime classifies every action into one of **five** roles (`ActionRole`):

| Role | Meaning | Data Flow |
|------|---------|-----------|
| REQUEST | Bring data in | External → Internal |
| OWN | Transform data internally | Internal → Internal |
| RESPONSE | Send results out | Internal → External |
| EXPORT | Publish/persist beyond scope | Internal → External |
| SERVER | Service & lifecycle management | System operations |

Actions are additionally grouped by domain in the sections below (Terminal, File,
Git, Test) — those are organizational groupings, not separate roles.

---

## REQUEST Actions

### Extract

Pulls data from a structured source.

**Syntax:**
```aro
Extract the <result> from the <source: property>.
Extract the <result: specifier> from the <list>.
```

**Examples:**
```aro
Extract the <user-id> from the <request: parameters>.
Extract the <body> from the <request: body>.
Extract the <token> from the <request: headers.Authorization>.
Extract the <email> from the <user: email>.
Extract the <order> from the <event: order>.
```

**List Element Access:**

Extract specific elements from arrays using result specifiers:

```aro
(* Keywords *)
Extract the <item: first> from the <list>.
Extract the <item: last> from the <list>.

(* Numeric index: 0 = last, 1 = second-to-last *)
Extract the <item: 0> from the <list>.
Extract the <item: 1> from the <list>.

(* Range: elements 2, 3, 4, 5 *)
Extract the <subset: 2-5> from the <list>.

(* Pick: elements at indices 0, 3, 7 *)
Extract the <selection: 0,3,7> from the <list>.
```

| Specifier | Returns |
|-----------|---------|
| `first` | First element |
| `last` | Last element |
| `0` | Last element (reverse indexing) |
| `n` | Element at (count - 1 - n) |
| `2-5` | Array of elements |
| `0,3,7` | Array of elements |

**Valid Prepositions:** `from`

---

### Retrieve

Fetches data from a repository or from the `<git>` system object.

**Syntax:**
```aro
Retrieve the <result> from the <repository> [where <condition>].
Retrieve the <status|log|branch> from the <git>.
```

**Examples:**
```aro
Retrieve the <user> from the <user-repository>.
Retrieve the <user> from the <user-repository> where <id> is <user-id>.
Retrieve the <orders> from the <order-repository> where <status> is "pending".
Retrieve the <products> from the <repository> where <category> is <cat> and <active> is true.

(* Git: status / log / branch *)
Retrieve the <status> from the <git>.
Retrieve the <log>    from the <git>.
Retrieve the <branch> from the <git>.
```

See [Guide-Git](Guide-Git) for the full Git surface.

**Valid Prepositions:** `from`

---

### Request

Makes HTTP requests to external URLs or APIs.

**Syntax:**
```aro
Request the <result> from <url>.              (* GET request *)
Request the <result> to <url> with <data>.    (* POST request *)
Request the <result> via METHOD <url>.        (* Explicit method *)
```

**Examples:**
```aro
(* GET request *)
Create the <api-url> with "https://api.open-meteo.com/v1/forecast".
Request the <weather> from the <api-url>.

(* POST request *)
Create the <user-data> with { name: "Alice", email: "alice@example.com" }.
Request the <result> to the <api-url> with <user-data>.

(* PUT/DELETE/PATCH via explicit method *)
Request the <result> via PUT the <url> with <update-data>.
Request the <result> via DELETE the <url>.
```

**Response Envelope:**
`Request` binds a response envelope with three fields. Read them with
`Extract`:

| Field | Description |
|-------|-------------|
| `body` | Parsed response body (JSON map/list, or string) |
| `status` | HTTP status code (e.g., 200, 404) |
| `headers` | Response headers as a map |

```aro
Request the <response> from the <api-url>.
Extract the <users> from the <response: body>.
Extract the <status> from the <response: status>.
```

Unknown keys fall through to the body, so `Extract the <name> from the
<response: name>` reads a field off a JSON-object body directly. Read the
envelope with `Extract`, not with a qualifier in expression position:
`Log <response: status> to the <console>.` fails with *Cannot access property
'status' on AROHTTPResult*.

**Valid Prepositions:** `from`, `to`, `via`

---

### Read

Reads from files with automatic format detection based on file extension.

**Syntax:**
```aro
Read the <result> from the <file: path>.
Read the <result: type> from the <file: path>.
Read the <result> from <path>.
Read the <result> from <path> with { options }.
```

**Format Detection:**

The file extension determines how content is parsed:

| Extension | Parses To |
|-----------|-----------|
| `.json` | Object or Array |
| `.jsonl`, `.ndjson` | Array of Objects |
| `.yaml`, `.yml` | Object or Array |
| `.toml` | Object |
| `.csv` | Array of Objects (headers as keys) |
| `.tsv` | Array of Objects (headers as keys) |
| `.xml` | Object (nested) |
| `.txt` | Object (key=value pairs) |
| `.log` | String (write-only) |
| `.env` | Object (KEY=VALUE) |
| `.obj`, unknown | Binary Data |

**Examples:**
```aro
(* Text file *)
Read the <content> from the <file: "./data.txt">.

(* JSON - automatically parsed *)
Read the <config> from "./settings.json".

(* JSON Lines - parsed to array *)
Read the <events> from "./logs/events.jsonl".

(* CSV - parsed with headers as keys *)
Read the <records> from "./data.csv".

(* YAML configuration *)
Read the <settings> from "./config.yaml".

(* Binary file *)
Read the <image: bytes> from the <file: "./logo.png">.

(* Bypass parsing - read as raw string *)
Read the <raw-json: String> from "./data.json".

(* CSV with custom options *)
Read the <data> from "./import.csv" with { delimiter: ";", header: false }.
```

**CSV/TSV Options:**

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `delimiter` | String | `,` / `\t` | Field separator |
| `header` | Boolean | `true` | Expect header row |
| `quote` | String | `"` | Quote character |

**Valid Prepositions:** `from`

---

### Exec

Executes shell commands on the host system and returns structured results.

**Syntax:**
```aro
(* Preferred: command in object specifier *)
Exec the <result> for the <command: "uptime">.
Exec the <result> for the <command: "ls"> with "-la".
Exec the <result> for the <command: "ls"> with ["-l", "-a", "-h"].

(* Legacy: full command in with clause *)
Exec the <result> for the <command> with "command-string".
Exec the <result> for the <command> with <variable>.

(* Configuration object *)
Exec the <result> on the <system> with {
    command: "command-string",
    workingDirectory: "/path",
    timeout: 30000
}.
```

**Result Object:**
The Exec action returns a structured result with the following fields:
- `result.error` - Boolean: true if command failed (non-zero exit code)
- `result.message` - Human-readable status message
- `result.output` - Command stdout (or stderr if error)
- `result.exitCode` - Process exit code (0 = success, -1 = timeout)
- `result.command` - The executed command string

**Examples:**
```aro
(* Preferred syntax *)
Exec the <listing> for the <command: "ls"> with "-la".
Return an <OK: status> for the <listing>.

(* With error handling *)
Exec the <result> for the <command: "df"> with "-h".
Log <result.message> to the <console> when <result.error> = true.
Return an <Error: status> for the <result> when <result.error> = true.
Return an <OK: status> for the <result>.

(* Using array for multiple arguments *)
Exec the <processes> for the <command: "ps"> with ["aux"].

(* With configuration options *)
Exec the <result> on the <system> with {
    command: "npm install",
    workingDirectory: "/app",
    timeout: 60000
}.
```

**Configuration Options:**
When using object syntax, these options are available:
- `command` (required) - The shell command to execute
- `workingDirectory` - Working directory (default: current)
- `timeout` - Timeout in milliseconds (default: 30000)
- `shell` - Shell to use (default: /bin/sh)
- `environment` - Additional environment variables as object

**Security Note:**
Be cautious when constructing commands from user input. Always validate and sanitize input to prevent command injection.

**Valid Prepositions:** `for`, `on`, `with`

---

## OWN Actions

### Create

Creates new data structures.

**Syntax:**
```aro
Create the <result> with <data>.
```

**Examples:**
```aro
Create the <user> with <user-data>.
Create the <response> with { message: "Success" }.
Create the <order> with {
    items: <items>,
    total: <total>,
    customer: <customer-id>
}.
```

**Valid Prepositions:** `with`

---

### Compute

Performs calculations and data transformations.

**Syntax:**
```aro
Compute the <result> for the <input>.
Compute the <result> from <expression>.
Compute the <result: operation> from the <input>.
Compute the <result: operation> from <a> with <b>.
```

**Built-in Operations:**

The qualifier namespace is **closed** (ARO-0019 §3.3). A Compute qualifier must
resolve to one of the built-ins below, a plugin qualifier (`handle.qualifier`),
a chain (`a|b`), or a date offset (`-7d`). Anything else is an error at check
time naming the closest match — an invented qualifier used to pass through
silently and return the input unchanged, so a program computed the wrong value
and still exited `[OK]` (GitLab #486). Run `aro actions --qualifiers` for the
live set, plugins included.

| Operation | Description | Example |
|-----------|-------------|---------|
| `hash` / `sha256` | SHA-256 digest, hex-encoded | `Compute the <h: sha256> from <payload>.` |
| `length` / `count` | Count elements or characters | `Compute the <len: length> from <text>.` |
| `uppercase` | Convert to UPPERCASE | `Compute the <upper: uppercase> from <text>.` |
| `lowercase` | Convert to lowercase | `Compute the <lower: lowercase> from <text>.` |
| `trim` | Strip surrounding whitespace | `Compute the <clean: trim> from <field>.` |
| `identity` | Pass-through (no-op) | `Compute the <same: identity> from <value>.` |
| `clip` | Truncate a string to a width | `Compute the <short: clip> from <t> with 40.` |
| `take` | First N elements | `Compute the <top: take> from <list> with 3.` |
| `replace` | Substring replacement | `Compute the <out: replace> from <t> with { find: "-", replace: "_" }.` |
| `lines` | Split text into a list of lines | `Compute the <ls: lines> from <content>.` |
| `join` | Join a collection into a string | `Compute the <csv: join> from <items> with { separator: ", " }.` |
| `unique` | Remove duplicates, first wins | `Compute the <tags: unique> from <all>.` |
| `sum` | Total of a numeric collection | `Compute the <total: sum> from <amounts>.` |
| `avg` / `average` | Arithmetic mean | `Compute the <mean: avg> from <scores>.` |
| `random` | Random element, or Int below a bound | `Compute the <pick: random> from <options>.` |
| `fixed` | Round to N decimal places (2 default) | `Compute the <money: fixed> from <amount> with 2.` |
| `html-escape` | Escape `& < > " '` for HTML | `Compute the <safe: html-escape> from <input>.` |
| `json-escape` | Escape for a JSON string literal | `Compute the <esc: json-escape> from <text>.` |
| `url-encode` / `url-decode` | Percent-encode a query value | `Compute the <enc: url-encode> from <query>.` |
| `base64-encode` / `base64-decode` | Standard Base64 | `Compute the <b64: base64-encode> from <creds>.` |
| `base64url-encode` / `base64url-decode` | URL-safe Base64 (JWTs) | `Compute the <tok: base64url-encode> from <payload>.` |
| `markdown` | Render markdown to HTML | `Compute the <html: markdown> from <doc>.` |
| `date` | Parse an ISO 8601 string to a date | `Compute the <d: date> from <stamp>.` |
| `format` | Render a date (pattern argument is currently ignored — [#577](https://git.ausdertechnik.de/arolang/aro/-/issues/577)) | `Compute the <s: format> from <d> with "yyyy-MM-dd".` |
| `distance` | Distance between two dates | `Compute the <gap: distance> from <a> to <b>.` |
| `intersect` | Elements in both | `Compute the <common: intersect> from <a> with <b>.` |
| `difference` | Elements in A not in B | `Compute the <diff: difference> from <a> with <b>.` |
| `union` | All unique elements | `Compute the <all: union> from <a> with <b>.` |

Qualifiers **chain** with `|`, each stage resolving like a lone qualifier:

```aro
Compute the <slug: lowercase|trim> from the <title>.
```

Two shapes are commonly mistaken for qualifiers, and the check-time diagnostic
names both: sorting, reversing and element access are *actions*
(`Sort the <s> for the <x> by "name".`, `Reverse the <r> for the <x>.`,
`Extract the <f: first> from the <x>.`), and a result *type* uses `as`
(`Compute the <n> as Float from <s>.`) because the qualifier slot selects an
operation, not a type.

**Examples:**
```aro
(* Basic operations *)
Compute the <total> for the <items>.
Compute the <hash> for the <password>.
Compute the <sum> from <a> + <b>.

(* Qualifier-as-name syntax *)
Compute the <greeting-length: length> from the <greeting>.
Compute the <farewell-length: length> from the <farewell>.

(* Set operations on lists *)
Create the <list-a> with [2, 3, 5].
Create the <list-b> with [1, 2, 3, 4].
Compute the <common: intersect> from <list-a> with <list-b>.
(* Result: [2, 3] *)

Compute the <only-in-a: difference> from <list-a> with <list-b>.
(* Result: [5] *)

(* Set operations on strings *)
Compute the <shared: intersect> from "hello" with "bello".
(* Result: "ello" *)

(* Set operations on objects (deep comparison) *)
Create the <obj-a> with { name: "Alice", age: 30 }.
Create the <obj-b> with { name: "Alice", age: 31 }.
Compute the <common: intersect> from <obj-a> with <obj-b>.
(* Result: { name: "Alice" } *)
```

**Set Operation Type Behavior:**

| Operation | Lists | Strings | Objects |
|-----------|-------|---------|---------|
| `intersect` | Elements in both (multiset) | Chars in both | Keys with matching values |
| `difference` | In A, not in B | Chars in A, not in B | Keys in A, not matching B |
| `union` | A preserved + unique from B | A preserved + unique from B | Merge (A wins conflicts) |

**Valid Prepositions:** `for`, `from`, `with`

---

### Transform

Converts a value to another type, or renders a template.

**Syntax:**
```aro
Transform the <result: type> from the <source>.
Transform the <result> from the <template: path>.
```

The **result qualifier** selects the conversion: `string`, `int` / `integer`,
`double` / `float`, `bool` / `boolean`, `json`. Any other qualifier — and a bare
result with no qualifier — is `identity`, which hands the value back unchanged.
When the object is `<template: path>` the action renders that template instead
([ARO-0050](https://github.com/arolang/aro/blob/main/Proposals/ARO-0050-template-engine.md)).

**Examples:**
```aro
Transform the <count-text: string> from the <count>.
Transform the <quantity: int> from the <raw-quantity>.
Transform the <payload: JSON> from the <record>.
Transform the <page> from the <template: user.html>.
```

`Transform` has no patch clause. To merge fields onto a record you are holding,
use [`Merge`](#merge); to patch a stored record, use `Update … into … where`.

**Valid Prepositions:** `from`, `into`, `to`

---

### Validate

Checks data against rules.

**Syntax:**
```aro
Validate the <data> for the <schema>.
```

**Examples:**
```aro
Validate the <user-data> for the <user-schema>.
Validate the <email> for the <email-pattern>.
Validate the <order> for the <order-rules>.
```

**Valid Prepositions:** `against`, `for`, `with`

---

### Compare

Compares two values and binds a **new** result — it never rebinds either
operand, which immutability would not allow.

**Syntax:**
```aro
Compare the <result> from the <left> against the <right>.
```

The result carries two qualifiers:

| Qualifier | Value |
|-----------|-------|
| `<result: matches>` | `true` / `false` |
| `<result: result>` | `equal` / `less` / `greater` |

**Examples:**
```aro
Compare the <hash-check> from the <password-hash> against the <stored-hash>.
Return an <Unauthorized: status> for the <login> when <hash-check: matches> is false.

Compare the <ordering> from the <version> against the <minimum-version>.
Log <ordering: result> to the <console>.
```

> The older two-operand spelling `Compare the <a> against the <b>.` tried to
> rebind its own first operand; it parses but fails at runtime with
> `Cannot compare the a against the b` (GitLab #469). Bind a fresh result.

**Valid Prepositions:** `against`, `from`, `to`, `with`

---

### Sort

Orders a collection. Verbs `Sort`, `Order`, and `Arrange` are equivalent, and
ascending is the default.

**Syntax:**
```aro
(* Scalar list — no key needed *)
Sort the <result> for the <numbers>.
Sort the <result: descending> for the <numbers>.

(* Record list — the key field is required *)
Sort the <result> for the <records> by "field".
Sort the <result> for the <records> by <fieldname>.
Sort the <result: descending> for the <records> by "field".
```

**Examples:**
```aro
Create the <numbers> with [5, 2, 8].
Sort the <ascending-numbers> for the <numbers>.        (* [2, 5, 8] *)
Sort the <descending-numbers: descending> for the <numbers>.  (* [8, 5, 2] *)

Sort the <alphabetical> for the <users> by "name".
Sort the <ranked: descending> for the <users> by "score".
```

In the `by <name>` form, a *bound* string variable names the field dynamically;
an unbound name **is** the field. A trailing `ascending`/`descending` after the
`by` target wins over the result-qualifier form.

**Sorting a list of records without `by` is an error**, not a pass-through: the
statement used to bind the input untouched, so an `aro check`-green program
computed unsorted results (GitLab #491). A missing field, mixed key types, or an
unsortable value all fail loudly and name the contract. Field values must be
uniformly numeric or uniformly strings; the sort is stable.

**Valid Prepositions:** `for`, `from`, `with` (with the `by` clause)

---

### Split

Splits a string into an array of parts using a regex delimiter.

**Syntax:**
```aro
Split the <parts> from the <string> by /delimiter/.
```

**Examples:**
```aro
(* Split CSV line by comma *)
Create the <csv-line> with "apple,banana,cherry".
Split the <fruits> from the <csv-line> by /,/.
(* fruits = ["apple", "banana", "cherry"] *)

(* Split by whitespace *)
Split the <words> from the <sentence> by /\s+/.

(* Split by multiple delimiters *)
Split the <tokens> from the <code> by /[;,\s]+/.

(* Case-insensitive split *)
Split the <sections> from the <text> by /SECTION/i.
```

**Behavior:**
- Returns an array of strings between delimiter matches
- If no match is found, returns original string as single-element array
- Empty strings included when delimiters are adjacent
- Supports regex flags: `i` (case-insensitive), `s` (dotall), `m` (multiline)

**Valid Prepositions:** `from` (with `by` clause)

---

### Update

Modifies fields on an existing object. Supports both single-field syntax (via the qualifier on the target) and multi-field syntax (via the `with` clause).

**Syntax:**
```aro
(* Single-field: qualifier on the target picks the field *)
Update the <object: field> with <value>.

(* Multi-field: object literal with one or more field assignments *)
Update the <object> with { field1: <expr1>, field2: <expr2>, ... }.
```

**Examples:**
```aro
(* Single-field *)
Update the <user: name>  with "Alice".
Update the <user: email> with <new-email>.

(* Multi-field — set several fields at once (ARO-0004) *)
Update the <user> with {
    name:  "Alice",
    email: <new-email>,
    role:  "admin"
}.

(* Multi-field with computed values *)
Update the <order> with {
    status:    "shipped",
    shippedAt: <now>,
    tracking:  <tracking-id>
}.
```

The multi-field form is preferred when more than one field changes; it produces a single binding update and reads more naturally than a sequence of single-field `Update` statements.

**Patching a stored record:**

`Update … into <repository> where …` rewrites a record in place, without the
`Retrieve` → `Merge` → `Store` round trip:

```aro
Create the <patch> with { id: "1", name: "Alice" }.
Update the <patch> into the <user-repository> where <id> is "1".
```

**Valid Prepositions:** `for`, `from`, `into`, `to`, `with`

---

### Merge

Combines two data structures together. The source values are merged into the target, with source values overwriting target values for matching keys.

**Syntax:**
```aro
Merge the <target> with <source>.
Merge the <target> from <source>.
```

**Examples:**
```aro
(* Merge update data into existing entity *)
Retrieve the <existing-user> from the <user-repository> where <id> is <id>.
Extract the <update-data> from the <request: body>.
Merge the <existing-user> with <update-data>.
Store the <existing-user> into the <user-repository>.

(* Combine configuration objects *)
Merge the <defaults> with <overrides>.

(* Concatenate arrays *)
Merge the <all-items> with <new-items>.

(* Concatenate strings *)
Merge the <greeting> with <name>.
```

**Supported Types:**
- **Dictionaries**: Source keys overwrite target keys; other target keys preserved
- **Arrays**: Source elements appended to target array
- **Strings**: Source string concatenated to target string

**Valid Prepositions:** `with`, `from`

---

### Filter

Selects elements from a collection that match a predicate.

**Syntax:**
```aro
Filter the <result> from the <collection> where <condition>.
```

**Comparison Operators:**

| Operator | Description | Example |
|----------|-------------|---------|
| `is`, `=` | Equality | `<status> is "active"` |
| `is not`, `!=` | Inequality | `<role> is not "guest"` |
| `>`, `>=`, `<`, `<=` | Comparison | `<age> >= 18` |
| `in` | Set membership | `<status> in ["a", "b"]` |
| `not in` | Set exclusion | `<status> not in <excluded>` |
| `between` | Range | `<price> between 10 and 100` |
| `contains` | Substring | `<name> contains "test"` |
| `starts with` | Prefix match | `<email> starts with "admin"` |
| `ends with` | Suffix match | `<file> ends with ".pdf"` |
| `matches` | Regex pattern | `<email> matches /^admin@/i` |

**Examples:**
```aro
(* Basic filtering *)
Filter the <admins> from the <users>
    where <role> is "admin".

Filter the <high-value> from the <orders>
    where <amount> > 1000.

(* Multiple conditions *)
Filter the <active-premium> from the <users>
    where <status> is "active" and <tier> is "premium".

(* Set membership with CSV string *)
Filter the <pending> from the <orders>
    where <status> in "pending,processing".

(* Set membership with array variable *)
Create the <exclude-statuses> with ["cancelled", "refunded"].
Filter the <active> from the <orders>
    where <status> not in <exclude-statuses>.

(* Combined with other conditions *)
Filter the <valid-orders> from the <orders>
    where <amount> > 0 and <status> not in <exclude-statuses>.

(* Regex matching *)
Filter the <admins> from the <users>
    where <email> matches /^admin@|@admin\./i.
```

Predicates chain with `and` and `or`; `and` binds tighter, and parentheses
group explicitly (ARO-0018 §2.2):

```aro
Filter the <either> from the <orders>
    where (<status> is "open" or <qty> > 4) and <id> > 0.
```

**Set Membership Notes:**
- The `in` and `not in` operators accept either a CSV string or an array variable
- CSV string syntax: `<field> in "value1,value2,value3"`
- Array syntax: `<field> not in <array-variable>`

**Valid Prepositions:** `from` (with `where` clause)

---

## RESPONSE Actions

### Return

Returns a result with status.

**Syntax:**
```aro
Return [article] <status> [with <data>] [for <context>].
```

**Examples:**
```aro
Return an <OK: status> with <data>.
Return a <Created: status> with <resource>.
Return a <NoContent: status> for the <deletion>.
Return a <BadRequest: status> with <errors>.
Return a <NotFound: status> for the <missing: user>.
```

**Valid Prepositions:** `with`, `for`, `to`

---

### Throw

Throws an error.

**Syntax:**
```aro
Throw [article] <error-type> for the <context>.
```

**Examples:**
```aro
Throw a <ValidationError> for the <invalid: input>.
Throw a <NotFoundError> for the <missing: user>.
Throw an <AuthenticationError> for the <invalid: token>.
```

**Valid Prepositions:** `for`

---

## RESPONSE, EXPORT & FILE Actions

Output-oriented actions. Runtime roles vary: `Store`, `Publish`, and `Emit` are
`export`; `Log`, `Send`, `Write`, `Append`, and `Notify` are `response`; the
file actions `List`, `Stat`, and `Exists` are `request`; `CreateDirectory`,
`Copy`, and `Move` are `server`; `Delete` is `own`. See the summary table for
each action's role.

### Store

Saves data to a repository. Triggers repository observers for new entries and updates.

**Syntax:**
```aro
Store the <data> into the <repository>.
```

**Examples:**
```aro
Store the <user> into the <user-repository>.
Store the <order> into the <order-repository>.
```

**Observer Event Behavior:**

| Scenario | Observer Event | `new-entry` Value |
|----------|----------------|-------------------|
| New entry | `created` fires | `1` |
| Update (same ID, different value) | `updated` fires | `0` |
| Duplicate (same value) | No event | `0` |

- **Deduplication**: Storing the same value twice is a no-op — no event fires
- **Variable binding**: Binds `new-entry` to `1` (new) or `0` (duplicate/update)

**List Storage:**

When storing a List, Store triggers one observer event per item:

```aro
(* Store a list of users - triggers observer for EACH user *)
Store the <users: List> into the <user-repository>.
```

```aro
(Process User: user-repository Observer) {
    (* Receives ONE user, not the entire list *)
    Extract the <user> from the <event: newValue>.
    Return an <OK: status> for the <processing>.
}
```

**Best Practice:** Use repository observers to react to stored data rather than combining `Store` with `Emit`. See [Guide-Repositories](Guide-Repositories) for patterns.

**Valid Prepositions:** `into`, `to`

---

### Publish

Makes variables globally available.

**Syntax:**
```aro
Publish as <alias> <variable>.
```

**Examples:**
```aro
Publish as <app-config> <config>.
Publish as <current-user> <user>.
```

**Valid Prepositions:** `as`

---

### Log

Writes to logs.

**Syntax:**
```aro
Log <value> to the <destination>.
```

**Examples:**
```aro
Log "User logged in" to the <console>.
Log <error> to the <console>.
Log <details> to the <audit-log>.
```

**Valid Prepositions:** `to`

---

### Send

Sends data to external destinations.

**Syntax:**
```aro
Send the <data> to the <destination>.
Send the <data> to the <destination> with <content>.
```

**Examples:**
```aro
Send the <email> to the <user: email>.
Send the <notification> to the <push-service>.
Send the <data> to the <connection>.
Send the <message> to the <connection> with "Hello".
```

**Valid Prepositions:** `to`, `via`, `with`

---

### Emit

Emits domain events.

**Syntax:**
```aro
Emit [article] <event-type: event> with <data>.
```

**Examples:**
```aro
Emit a <UserCreated: event> with <user>.
Emit an <OrderPlaced: event> with <order>.
Emit a <PaymentProcessed: event> with <payment>.
```

**Valid Prepositions:** `with`, `to`

---

### Write

Writes to files with automatic format detection based on file extension.

**Syntax:**
```aro
Write the <data> to the <file: path>.
Write the <data> to <path>.
Write the <data> to <path> with { options }.
```

**Format Detection:**

The file extension determines the output format:

| Extension | Format | Output |
|-----------|--------|--------|
| `.json` | JSON | Pretty-printed JSON |
| `.jsonl`, `.ndjson` | JSON Lines | One JSON object per line |
| `.yaml`, `.yml` | YAML | Human-readable YAML |
| `.toml` | TOML | TOML tables |
| `.csv` | CSV | Comma-separated with headers |
| `.tsv` | TSV | Tab-separated with headers |
| `.xml` | XML | XML with variable name as root |
| `.md` | Markdown | Markdown table |
| `.html` | HTML | HTML table element |
| `.txt` | Plain Text | key=value pairs |
| `.sql` | SQL | INSERT statements |
| `.log` | Log | Date-prefixed entries |
| `.env` | Environment | KEY=VALUE format |
| `.obj`, unknown | Binary | Raw bytes |

**Examples:**
```aro
(* Text file *)
Write the <content> to the <file: "./output.txt">.

(* JSON - automatically serialized *)
Write the <users> to "./output/users.json".

(* JSON Lines - compact, one per line *)
Write the <events> to "./logs/events.jsonl".

(* CSV - spreadsheet friendly *)
Write the <report> to "./export/report.csv".

(* YAML - human readable *)
Write the <config> to "./settings.yaml".

(* XML - variable name becomes root element *)
Write the <products> to "./catalog/products.xml".

(* Markdown table *)
Write the <summary> to "./docs/summary.md".

(* SQL INSERT statements *)
Write the <users> to "./backup/users.sql".

(* CSV with custom options *)
Write the <data> to "./export.csv" with { delimiter: ";", header: false }.
```

**CSV/TSV Options:**

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `delimiter` | String | `,` / `\t` | Field separator |
| `header` | Boolean | `true` | Include header row |
| `quote` | String | `"` | Quote character |

**Valid Prepositions:** `to`, `into`

---

### Append

Appends content to a file.

**Syntax:**
```aro
Append the <data> to the <file: path>.
```

**Examples:**
```aro
Append the <log-line> to the <file: "./logs/app.log">.
Append the <entry> to the <file: "./data.txt">.
```

**Valid Prepositions:** `to`, `into`

---

### List

Lists directory contents.

**Syntax:**
```aro
Create the <dir-path> with "./path".
List the <result> from the <directory: dir-path>.
List the <result> from the <directory: dir-path> matching "pattern".
List the <result> from the <directory: dir-path> recursively.
```

**Examples:**
```aro
Create the <uploads-path> with "./uploads".
List the <entries> from the <directory: uploads-path>.
List the <aro-files> from the <directory: src-path> matching "*.aro".
List the <all-files> from the <directory: project-path> recursively.
```

**Valid Prepositions:** `from`

---

### Stat

Gets file or directory metadata.

**Syntax:**
```aro
Stat the <result> for the <file: path>.
Stat the <result> for the <directory: path>.
```

**Examples:**
```aro
Stat the <info> for the <file: "./document.pdf">.
Stat the <dir-info> for the <directory: "./src">.
```

**Result Properties:**
- `name` - file or directory name
- `path` - full path
- `size` - size in bytes
- `isFile` - true if file
- `isDirectory` - true if directory
- `created` - creation date (ISO 8601)
- `modified` - modification date (ISO 8601)
- `permissions` - Unix-style permissions

**Valid Prepositions:** `for`

---

### Exists

Checks if a file or directory exists.

**Syntax:**
```aro
Exists the <result> for the <file: path>.
Exists the <result> for the <directory: path>.
```

**Examples:**
```aro
Exists the <found> for the <file: "./config.json">.
Exists the <dir-exists> for the <directory: "./output">.
```

**Valid Prepositions:** `for`

---

### CreateDirectory

Creates a directory with all intermediate directories.

**Verbs:** `createdirectory`, `mkdir`, `make`

**Syntax:**
```aro
Make the <directory> at the <path: path>.
CreateDirectory the <result> to the <path: path>.
```

**Examples:**
```aro
(* Natural syntax with "make" verb *)
Make the <directory> at the <path: "./output/reports/2024">.

(* Traditional syntax *)
CreateDirectory the <output-dir> to the <path: "./output/reports/2024">.
```

**Valid Prepositions:** `at`, `to`, `for`

---

### Copy

Copies files or directories.

**Syntax:**
```aro
Copy the <file: source> to the <destination: dest>.
Copy the <directory: source> to the <destination: dest>.
```

**Examples:**
```aro
Copy the <file: "./template.txt"> to the <destination: "./copy.txt">.
Copy the <directory: "./src"> to the <destination: "./backup/src">.
```

**Valid Prepositions:** `to`

---

### Move

Moves or renames files and directories.

**Syntax:**
```aro
Move the <file: source> to the <destination: dest>.
Move the <directory: source> to the <destination: dest>.
```

**Examples:**
```aro
Move the <file: "./draft.txt"> to the <destination: "./final.txt">.
Move the <directory: "./temp"> to the <destination: "./processed">.
```

**Valid Prepositions:** `to`

---

### Delete

Removes data.

**Syntax:**
```aro
Delete the <target> from the <source> [where <condition>].
Delete the <file: path>.
```

**Examples:**
```aro
Delete the <user> from the <user-repository> where <id> is <user-id>.
Delete the <file: "./temp.txt">.
Delete the <sessions> from the <repository> where <expired> is true.
```

**Valid Prepositions:** `from`, `for`

---

### Notify

Sends a notification to a recipient. Supports single recipients and collections.

**Syntax:**
```aro
Notify the <recipient> with "message".
Notify the <recipient> with <message-variable>.
```

**Examples:**
```aro
(* Notify a single user *)
Notify the <user> with "Your order has been shipped.".

(* Notify a collection - dispatches one notification per item *)
Notify the <subscribers> with "System maintenance at midnight.".
```

**Handler Guards:**

Use a `when` clause on the handler declaration to filter which notifications it processes:

```aro
(Send Alert: NotificationSent Handler) when <age> >= 18 {
    Extract the <user> from the <event: user>.
    Send the <email> to the <user: email>.
    Return an <OK: status> for the <notification>.
}
```

The guard is evaluated before the handler body executes. If the condition is false, the handler is silently skipped. The target object's fields are available directly in the condition expression.

**Event Payload:**
When `Notify` fires, the `NotificationSent` event carries:
- `event["user"]` - the target recipient object
- `event["message"]` - the notification message

**Valid Prepositions:** `to`, `for`, `with`

---

## TERMINAL Actions

### Prompt

Prompts the user for text input in the terminal.

**Syntax:**
```aro
Prompt the <result> for "prompt text".
Prompt the <result> for <prompt-variable>.
```

**Examples:**
```aro
Prompt the <name> for "Enter your name: ".
Prompt the <password> for "Password: ".
Prompt the <choice> for "Continue? (y/n): ".
```

**Valid Prepositions:** `for`

---

### Select

Presents a selection menu in the terminal and returns the chosen item.

**Syntax:**
```aro
Select the <result> from the <options> with "title".
Select the <result> from the <options> with <title-variable>.
```

**Examples:**
```aro
Create the <colors> with ["Red", "Green", "Blue"].
Select the <color> from the <colors> with "Choose a color".

Create the <sizes> with ["Small", "Medium", "Large"].
Select the <size> from the <sizes> with "Select size".
```

**Valid Prepositions:** `from`, `with`

---

### Clear

Clears the terminal screen.

**Syntax:**
```aro
Clear the <terminal>.
```

**Examples:**
```aro
Clear the <terminal>.
```

**Valid Prepositions:** None

---

## SERVER Actions

Actions in this section manage services, connections, and application lifecycle.
Their runtime roles vary: `Start`, `Stop`, `Listen`, `Connect`, `Close`, and
`Keepalive` are `server`; `Broadcast` is `response`; `Call` is `own`. They are
grouped here by topic.

### Start

Starts a service. All services use the standardized `with` preposition for configuration.

**Syntax:**
```aro
Start the <service> with <configuration>.
```

**Examples:**
```aro
(* HTTP server from OpenAPI contract *)
Start the <http-server> with <contract>.

(* Socket server with port configuration *)
Start the <socket-server> with { port: 9000 }.

(* File monitor with directory path *)
Start the <file-monitor> with ".".
Start the <file-monitor> with { directory: "./data" }.
```

**Valid Prepositions:** `with`

---

### Stop

Stops a service gracefully.

**Syntax:**
```aro
Stop the <service> with <context>.
```

**Examples:**
```aro
Stop the <http-server> with <application>.
Stop the <socket-server> with <application>.
Stop the <file-monitor> with <application>.
```

**Valid Prepositions:** `with`

---

### Listen

Attaches a listener to a stream or event channel (e.g. keyboard input,
event channels). There is no `on port` form — TCP servers are started with
`Start the <socket-server> with { port: N }`.

**Syntax:**
```aro
Listen the <result> to the <stream>.
Listen the <result> on the <channel>.
```

**Examples:**
```aro
(* Listen to keyboard input on stdin *)
Listen the <keyboard> to the <stdin>.

(* Listen on an event channel *)
Listen the <incoming> on the <event-channel>.
```

**Valid Prepositions:** `on`, `for`, `to`

---

### Connect

Connects a socket client to a host. The port is supplied in the `with` object.

**Syntax:**
```aro
Connect the <result> to the <host> with { port: <number> }.
```

**Examples:**
```aro
Create the <host> with "localhost".
Connect the <conn> to the <host> with { port: 9001 }.
```

**Valid Prepositions:** `to`, `with`

---

### Close

Closes connections.

**Syntax:**
```aro
Close the <connection>.
```

**Examples:**
```aro
Close the <database-connections>.
Close the <socket-server>.
Close the <connection>.
```

**Valid Prepositions:** None

---

### Call

Makes API calls.

**Syntax:**
```aro
Call the <result> via <api-reference> [with <data>].
```

**Examples:**
```aro
Call the <result> via <UserAPI: POST /users> with <user-data>.
Call the <response> via <PaymentAPI: POST /charge> with <payment>.
```

**Valid Prepositions:** `from`, `to`, `with`, `via`

---

### Broadcast

Sends to all connections.

**Syntax:**
```aro
Broadcast the <message> to the <server>.
```

**Examples:**
```aro
Broadcast the <message> to the <socket-server>.
Broadcast the <notification> to the <chat-server>.
```

**Valid Prepositions:** `to`, `via`

---

### Keepalive

Keeps a long-running application alive to process events.

**Syntax:**
```aro
Keepalive the <application> for the <events>.
```

**Description:**
The `Keepalive` action blocks execution until a shutdown signal is received (SIGINT/SIGTERM). This is essential for applications that need to stay alive and process events, such as HTTP servers, file watchers, and socket servers.

**Examples:**
```aro
(Application-Start: My Server) {
    Start the <http-server> with <contract>.
    Keepalive the <application> for the <events>.
    Return an <OK: status> for the <startup>.
}

(Application-Start: File Watcher) {
    Start the <file-monitor> with "./watched".
    Keepalive the <application> for the <events>.
    Return an <OK: status> for the <startup>.
}
```

**Valid Prepositions:** `for`

---

## GIT Actions

Git actions operate on the `<git>` system object. With no qualifier, `<git>` refers to the current working directory; with a string qualifier (`<git: "/path">`) it points at an explicit repository. Mutating actions emit Git events (`git.commit`, `git.push`, `git.pull`, `git.checkout`, `git.tag`, `git.clone`). See [Guide-Git](Guide-Git) and [ARO-0080](https://github.com/arolang/aro/blob/main/Proposals/ARO-0080-git-actions.md).

### Stage

Stages files for the next Git commit.

**Syntax:**
```aro
Stage the <files> to the <git> with <pathspec>.
```

**Examples:**
```aro
Stage the <files> to the <git> with ".".
Stage the <files> to the <git> with "src/main.aro".
Stage the <files> to the <git> with ["a.txt", "b.txt"].
```

**Valid Prepositions:** `to`, `for`

---

### Commit

Creates a Git commit. Returns a commit object (`hash`, `short`, `message`, `author`) and emits `git.commit`.

**Syntax:**
```aro
Commit the <result> to the <git> with <message>.
```

**Examples:**
```aro
Commit the <commit> to the <git> with "feat: add login flow".
```

**Valid Prepositions:** `to`, `with`

---

### Push

Pushes local commits to the remote (shells out to the `git` CLI). Emits `git.push`.

**Syntax:**
```aro
Push the <result> to the <git> [with <ref>].
```

**Examples:**
```aro
Push the <result> to the <git>.
```

**Valid Prepositions:** `to`, `with`

---

### Pull

Fetches and merges from the remote (shells out to the `git` CLI). Emits `git.pull`.

**Syntax:**
```aro
Pull the <result> from the <git>.
```

**Examples:**
```aro
Pull the <updates> from the <git>.
```

**Valid Prepositions:** `from`

---

### Clone

Clones a remote repository (shells out to the `git` CLI). Emits `git.clone`.

**Syntax:**
```aro
Clone the <result> from the <git> with { url: <url>, path: <path> [, branch: <ref>] }.
```

**Examples:**
```aro
Clone the <repo> from the <git> with {
    url: "https://github.com/user/repo.git",
    path: "./cloned"
}.

Clone the <repo> from the <git> with {
    url: "https://github.com/user/repo.git",
    path: "./cloned",
    branch: "main"
}.
```

**Valid Prepositions:** `from`, `with`

---

### Checkout

Switches branches. Emits `git.checkout`.

**Syntax:**
```aro
Checkout the <result> from the <git> with <ref>.
```

**Examples:**
```aro
Checkout the <branch> from the <git> with "feature/new".
Checkout the <branch> from the <git> with "main".
```

**Valid Prepositions:** `from`, `to`, `with`

---

### Tag

Creates a Git tag at the current commit. Emits `git.tag`.

**Syntax:**
```aro
Tag the <result> for the <git> with <name-or-object>.
```

**Examples:**
```aro
Tag the <release> for the <git> with "v1.0.0".

Tag the <release> for the <git> with {
    name: "v1.0.0",
    message: "First stable release"
}.
```

**Valid Prepositions:** `for`, `with`

---

## Additional Built-in Actions

### Parse

Parses structured text (HTML, XML, JSON, or header values) into a navigable
value. One owner dispatches on the result qualifier, so the qualifier picks the
format rather than the verb.

```aro
Parse the <document> from the <html-content>.
Parse the <user-data> from the <content>.
```

**Role:** REQUEST &nbsp;·&nbsp; **Valid Prepositions:** `from`

---

### Probe

Checks reachability of a target (e.g. an HTTP endpoint), returning a status.

```aro
Probe the <reachability> from <target>.
Probe the <reachability> from "https://api.example.com/health" with { timeout: 5 }.
```

**Role:** REQUEST &nbsp;·&nbsp; **Valid Prepositions:** `from`, `with`

---

### Receive

Receives a data packet from a socket or event source.

```aro
Receive the <packet> from the <socket: message>.
Receive the <payload> from the <event>.
```

**Role:** REQUEST &nbsp;·&nbsp; **Valid Prepositions:** `from`, `via`

---

### Stream / Subscribe

Subscribes to a streaming source (SSE, file, or WebSocket) and yields items lazily (ARO-0051).

```aro
Stream the <events> from the <event-source>.
Stream the <lines> from "./sample.txt".
Subscribe the <updates> from <url>.
```

**Role:** REQUEST &nbsp;·&nbsp; **Verbs:** `stream`, `subscribe` &nbsp;·&nbsp; **Valid Prepositions:** `from`, `with`

---

### Group

Partitions a collection into groups keyed by a field (ARO-0018).

```aro
Group the <status-groups> from the <orders> by "status".
Group the <country-groups> from the <users> by "country".
```

**Role:** OWN &nbsp;·&nbsp; **Valid Prepositions:** `from` (with `by` clause)

---

### Join

Joins the elements of a collection into a single string.

```aro
Join the <sentence> from the <words>.
```

**Role:** OWN &nbsp;·&nbsp; **Valid Prepositions:** `from`

---

### Sleep

Suspends the current feature set for a duration (ARO-0004). Verbs: `sleep`,
`delay`, `pause`.

**A bare number is seconds.** A unit may be spelled out or attached as a
suffix: `ms`, `s`, `m` (minutes), `h`.

```aro
Sleep the <pause> for 500ms.
Sleep the <pause> for 1.5s.
Sleep the <pause> for 2m.
Sleep the <startup-wait> for 500 milliseconds.
Sleep the <pause> for <reset-at> seconds.
Sleep the <pause> for 5.            (* five seconds *)
```

A bare, unitless literal above 60 draws an `aro check` warning —
`Sleep sleeps in seconds — 300 is 5 minutes` — rather than silently sleeping
minutes. It stays a warning: bare seconds remain valid ARO.

**Role:** OWN &nbsp;·&nbsp; **Valid Prepositions:** `for`, `with`

---

### Schedule

Schedules a recurring event/tick.

```aro
Schedule the <heartbeat> with 30.
Schedule the <metrics-tick> with 2 seconds.
```

**Role:** EXPORT &nbsp;·&nbsp; **Valid Prepositions:** `with`

---

### Render

Renders a template to a sink such as the console or terminal (ARO-0050).

```aro
Render the <screen> to the <terminal>.
Render the <display> to the <console>.
```

**Role:** RESPONSE &nbsp;·&nbsp; **Valid Prepositions:** `to`

---

## Action Summary Table

`Role` is the runtime `ActionRole`; `Domain` is the functional grouping used by
the sections above. Prepositions are the action's `validPrepositions`.

| Action | Role | Domain | Prepositions |
|--------|------|--------|--------------|
| Extract | REQUEST | Core | from, via |
| Retrieve | REQUEST | Repository | from |
| Request | REQUEST | HTTP | from, to, via, with |
| Read | REQUEST | File | from |
| Probe | REQUEST | Network | from, with |
| Receive | REQUEST | Socket | from, via |
| Stream / Subscribe | REQUEST | Streaming | from, with |
| List | REQUEST | File | from |
| Stat | REQUEST | File | for |
| Exists | REQUEST | File | for |
| Prompt | REQUEST | Terminal | for, with |
| Select | REQUEST | Terminal | from, with |
| Pull | REQUEST | Git | from |
| Clone | REQUEST | Git | from, with, to |
| Create | OWN | Core | with, from, for, to |
| Compute | OWN | Core | from, for, with |
| Transform | OWN | Core | from, into, to |
| Validate | OWN | Core | for, against, with |
| Compare | OWN | Core | against, from, to, with |
| Parse | REQUEST | Core | from |
| Exec | OWN | System | on, with, for |
| Update | OWN | Core | for, from, into, to, with |
| Map | OWN | Pipeline | from, to |
| Filter | OWN | Pipeline | from (with where clause) |
| Reduce | OWN | Pipeline | from, with |
| Group | OWN | Pipeline | from (with by clause) |
| Sort | OWN | Pipeline | for, from, with (with `by` clause) |
| Reverse | OWN | Pipeline | for, from, with |
| Split | OWN | String | from (with by clause) |
| Join | OWN | String | from |
| Merge | OWN | Core | with, from |
| Include | OWN | Templates | from, with |
| Show | OWN | Terminal | for |
| Repaint | RESPONSE | Terminal | at, to |
| Sleep | OWN | System | for, with |
| Accept | OWN | State | on |
| Call | OWN | Interop | from, to, with, via |
| Clear | OWN | Terminal | for |
| Delete | OWN | Repository | from, for |
| Stage | OWN | Git | to, for |
| Checkout | OWN | Git | from, to, with |
| Return | RESPONSE | Core | for, to, with |
| Throw | RESPONSE | Core | for |
| Log | RESPONSE | Output | for, to, with |
| Send | RESPONSE | Output | to, via, with |
| Write | RESPONSE | File | to, into |
| Append | RESPONSE | File | to, into |
| Notify | RESPONSE | Output | to, for, with |
| Broadcast | RESPONSE | Socket | to, via |
| Render | RESPONSE | Terminal | to |
| Store | RESPONSE | Repository | into, to |
| Publish | EXPORT | Core | as (binding keyword) |
| Emit | EXPORT | Events | with, to |
| Schedule | EXPORT | Events | with |
| Commit | EXPORT | Git | to, with |
| Push | EXPORT | Git | to, with |
| Tag | EXPORT | Git | for, with |
| CreateDirectory | SERVER | File | at, to, for |
| Copy | SERVER | File | to |
| Move | SERVER | File | to |
| Start | SERVER | Service | with |
| Stop | SERVER | Service | with |
| Listen | SERVER | Service | on, for, to |
| Connect | SERVER | Service | to, with |
| Close | SERVER | Service | with, from |
| Keepalive | SERVER | Service | for |
| Given | OWN | Test | with |
| When | OWN | Test | from |
| Then | OWN | Test | with |
| Assert | OWN | Test | for, with |
