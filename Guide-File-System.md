# File System

ARO provides built-in file system operations for reading, writing, and watching files. This chapter covers file I/O and directory monitoring.

## Reading Files

### Text Files

```aro
Read the <content> from the <file: "./data.txt">.
Read the <readme> from the <file: "./README.md">.
```

### JSON Files

```aro
Read the <config: JSON> from the <file: "./config.json">.
Read the <data: JSON> from the <file: "./data.json">.
```

### Binary Files

```aro
Read the <image: bytes> from the <file: "./logo.png">.
Read the <document: bytes> from the <file: "./report.pdf">.
```

### Dynamic Paths

```aro
(* operationId: getFile, path /files/{name} defined in openapi.yaml *)
(getFile: File API) {
    Extract the <filename> from the <pathParameters: name>.
    (* String interpolation works in plain strings; build the path first,
       then pass the variable to <file:> *)
    Create the <file-path> with "./uploads/${filename}".
    Read the <content> from the <file: file-path>.
    Return an <OK: status> with <content>.
}
```

### Error Handling

Reading a file that isn't there is a **runtime error**, not a null binding —
`Cannot read the config: JSON from the file: ./config.json. File not found`. So
you cannot test the result with `when <config> is null`; ask first with `Exists`
and guard the read:

```aro
(Load Config: Configuration) {
    Exists the <found> for the <file: "./config.json">.

    Create the <defaults> with {
        port: 8080,
        debug: false
    }.

    (* Seed the file on first run, then read it unconditionally — Publish takes
       no trailing guard, so there is only one thing to publish *)
    Log "Config not found, seeding defaults" to the <console> when <found> is false.
    Write the <defaults: JSON> to the <file: "./config.json"> when <found> is false.

    Read the <config: JSON> from the <file: "./config.json">.
    Publish as <app-config> <config>.
    Return an <OK: status> for the <loading>.
}
```

## Writing Files

### Text Files

```aro
Write the <content> to the <file: "./output.txt">.
Write the <report> to the <file: "./reports/daily.txt">.
```

### JSON Files

```aro
Write the <config: JSON> to the <file: "./config.json">.
Write the <data: JSON> to the <file: "./export.json">.
```

### Appending

`Append` adds to the end of a file, creating it if it isn't there. The content
goes in the `with` clause:

```aro
Create the <log-entry> with "user signed in\n".
Append the <appended> to the <file: "./logs/app.log"> with <log-entry>.
```

Two shapes that look like they should work, and don't:

- `Append the <log-entry> to the <file: "...">.` — reusing an already-bound name
  as the result is rejected by `aro check` as an immutable rebind, even though
  `Append` would have read that variable as the content. Pass the value through
  `with` and give the result a fresh name.
- `Store the <log-entry> into the <file: "...">.` — `Store` only writes to
  repositories. Aimed at a file it does nothing at all, silently.

### Creating Directories

Directories are created automatically when writing:

```aro
(* ./reports/2024/01/ is created if it doesn't exist *)
Write the <report> to the <file: "./reports/2024/01/daily.txt">.
```

## Format-Aware File I/O

ARO automatically detects the file format based on the extension and serializes/deserializes data accordingly. Write to `.json` and get JSON. Write to `.csv` and get CSV. No manual serialization needed.

### Supported Formats

| Extension | Format | Description |
|-----------|--------|-------------|
| `.json` | JSON | Pretty-printed JSON |
| `.jsonl`, `.ndjson` | JSON Lines | One JSON object per line |
| `.yaml`, `.yml` | YAML | Human-readable YAML |
| `.toml` | TOML | Configuration format |
| `.xml` | XML | Variable name as root element |
| `.csv` | CSV | Comma-separated with headers |
| `.tsv` | TSV | Tab-separated with headers |
| `.md` | Markdown | Markdown table |
| `.html` | HTML | HTML table |
| `.txt` | Plain Text | key=value pairs |
| `.sql` | SQL | INSERT statements |
| `.log` | Log | Date-prefixed entries |
| `.env` | Environment | KEY=VALUE format |
| `.obj` | Binary | Raw binary data |

### Writing to Different Formats

Same data, different formats - just change the extension:

```aro
Create the <users> with [
    { "id": 1, "name": "Alice", "email": "alice@example.com" },
    { "id": 2, "name": "Bob", "email": "bob@example.com" }
].

(* JSON - pretty printed *)
Write the <users> to "./output/users.json".

(* JSON Lines - one object per line, compact *)
Write the <users> to "./output/users.jsonl".

(* YAML - human readable *)
Write the <users> to "./output/users.yaml".

(* CSV - spreadsheet friendly *)
Write the <users> to "./output/users.csv".

(* XML - variable name becomes root element *)
Write the <users> to "./output/users.xml".

(* Markdown table *)
Write the <users> to "./docs/users.md".

(* SQL INSERT statements *)
Write the <users> to "./backup/users.sql".

(* Log file - date-prefixed entries *)
Create the <message> with "Server started".
Write the <message> to "./app.log".
Append the <entry> to the <file: "./app.log"> with "User logged in".

(* Environment file - uppercase keys with underscore nesting *)
Write the <config> to "./.env".
```

The bare-path form writes whatever the result variable holds. Only the
`<file: "...">` object form also accepts a `with` clause, which is why the
`Append` above is spelled that way — `Append the <entry> to "./app.log" with
"..."` writes nothing.

### Reading with Format Detection

When reading, the extension determines how content is parsed:

```aro
(* JSON - parsed to object/array *)
Read the <config> from "./settings.json".

(* JSON Lines - parsed to array of objects *)
Read the <events> from "./logs/events.jsonl".

(* CSV - parsed to array with headers as keys *)
Read the <records> from "./data.csv".

(* YAML - parsed to object/array *)
Read the <settings> from "./config.yaml".
```

### Bypassing Format Detection

Use a `raw` (or `String`) qualifier on the *result* to read content without parsing:

```aro
(* Preferred: <name: raw> *)
Read the <raw-json: raw>    from "./data.json".

(* Equivalent: <name: String> (legacy <name: as string> also works) *)
Read the <raw-json: String> from "./data.json".
```

You can also pin a specific format with a format qualifier (`json`, `yaml`, `csv`, `xml`, `toml`, `tsv`, `markdown`, `html`, `text`, `sql`, `log`, `env`, `binary`):

```aro
(* Force YAML parsing even though the extension is .txt *)
Read the <config: yaml> from "./settings.txt".
```

### CSV/TSV Options

CSV and TSV support custom options:

```aro
(* Custom delimiter *)
Write the <data> to "./export.csv" with { delimiter: ";" }.

(* Without header row *)
Write the <data> to "./export.csv" with { header: false }.

(* Read with custom options *)
Read the <data> from "./import.csv" with { delimiter: ";", header: false }.
```

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `delimiter` | String | `,` / `\t` | Field separator |
| `header` | Boolean | `true` | Include/expect header row |
| `quote` | String | `"` | Quote character |

### Multi-Format Export Pattern

A common pattern is exporting data to multiple formats:

```aro
(exportData: Export API) {
    Retrieve the <users> from the <user-repository>.

    (* Export to multiple formats *)
    Write the <users> to "./export/users.json".
    Write the <users> to "./export/users.csv".
    Write the <users> to "./export/users.yaml".
    Write the <users> to "./docs/users.md".

    Return an <OK: status> with "Exported to 4 formats".
}
```

### Round-Trip Example

Read from one format, write to another:

```aro
(convertData: Data Conversion) {
    (* Read CSV input *)
    Read the <records> from "./input/data.csv".

    (* Write to JSON and YAML *)
    Write the <records> to "./output/data.json".
    Write the <records> to "./output/data.yaml".

    Return an <OK: status> for the <conversion>.
}
```

## Deleting Files

Delete binds a result and takes the target with `from`:

```aro
Delete the <deleted> from the <file: "./temp/cache.json">.
Delete the <deleted> from the <file: path>.
```

## Directory Operations

### Listing Directory Contents

List all files in a directory:

```aro
Create the <uploads-path> with "./uploads".
List the <entries> from the <directory: uploads-path>.
```

Filter with a glob pattern by giving it as a result specifier:

```aro
Create the <src-path> with "./src".
List the <aro-files: "*.aro"> from the <directory: src-path>.
```

List recursively with the `recursively` specifier:

```aro
Create the <project-path> with "./project".
List the <all-files: recursively> from the <directory: project-path>.
```

Each entry contains:
- `name` - file or directory name
- `path` - **absolute** path
- `size` - file size in bytes
- `isFile` - true if file
- `isDirectory` - true if directory
- `modified` - last modification date
- `created` - creation date

### Checking Existence

Check if a file exists:

```aro
Exists the <found> for the <file: "./config.json">.

Log "Config not found!" to the <console> when <found> == false.
```

Conditions are trailing guards on a statement (`... when <condition>.`). For
multi-statement branching, use a `match` expression.

Check if a directory exists:

```aro
Exists the <dir-exists> for the <directory: "./output">.
```

### Creating Directories

Create a directory (including parent directories):

```aro
(* Natural syntax with "make" verb *)
Make the <directory> at the <path: "./output/reports/2024">.

(* Alternative syntax *)
CreateDirectory the <output-dir> to the <path: "./output/reports/2024">.
```

### Getting File Stats

Get detailed metadata for a file:

```aro
Stat the <info> for the <file: "./document.pdf">.
Log <info: size> to the <console>.
Log <info: modified> to the <console>.
```

Get directory metadata:

```aro
Stat the <dir-info> for the <directory: "./src">.
```

`Stat` returns `name`, `path`, `size`, `isFile`, `isDirectory`, `created`,
`modified`, plus `owner`, `group` and `permissions` (as `rwxr-xr-x`).

### Copying Files and Directories

Copy a file:

```aro
Copy the <file: "./template.txt"> to the <destination: "./copy.txt">.
```

Copy a directory (recursive by default):

```aro
Copy the <directory: "./src"> to the <destination: "./backup/src">.
```

### Moving and Renaming

Rename a file:

```aro
Move the <file: "./draft.txt"> to the <destination: "./final.txt">.
```

Move to a different directory:

```aro
Move the <file: "./inbox/report.pdf"> to the <destination: "./archive/report.pdf">.
```

Move a directory:

```aro
Move the <directory: "./temp"> to the <destination: "./processed">.
```

`Copy` and `Move` bind their result name, and here that name is `file` (or
`directory`). Two of them in one feature set is an immutable-rebind error, so
split a copy-then-move into separate feature sets.

### Appending to Files

Append data to a file:

```aro
Create the <log-line> with "another line\n".
Append the <appended> to the <file: "./logs/app.log"> with <log-line>.
```

Creates the file if it doesn't exist. See [Appending](#appending) for the two
spellings that look right and aren't.

## File Watching

### Starting a Watcher

Watch a directory for changes by starting the `file-monitor` service:

```aro
(Application-Start: File Processor) {
    Log "Starting file processor" to the <console>.

    (* Watch the inbox directory for new files *)
    Start the <file-monitor> with "./inbox".

    (* Keep running until shutdown *)
    Keepalive the <application> for the <events>.

    Return an <OK: status> for the <startup>.
}
```

**Watcher Syntax:**
```aro
Start the <file-monitor> with "path".
```

The `file-monitor` service:
- Monitors the specified directory recursively
- Emits events when files are created, modified, or deleted
- Runs asynchronously (does not block execution)
- Continues until application shutdown

### File Events

Watchers emit events when files change:

| Event | When Triggered | Data |
|-------|----------------|------|
| `FileCreatedEvent` | New file created | `path` - file path |
| `FileModifiedEvent` | Existing file modified | `path` - file path |
| `FileDeletedEvent` | File deleted | `path` - file path |

`<event: path>` is an **absolute** path, however the watched directory was
spelled. Match on a suffix or a fragment (`contains "/uploads/"`), never against
the relative form you passed to `Start`.

### Event Handler Naming Convention

Feature sets with business activity `File Event Handler` receive file events. The feature set name determines which event type it handles:

| Feature Set Name | Handles Event |
|------------------|---------------|
| `Handle File Created` | `FileCreatedEvent` |
| `Handle File Modified` | `FileModifiedEvent` |
| `Handle File Deleted` | `FileDeletedEvent` |

### Event Handler Examples

```aro
(* Handle new files *)
(Handle File Created: File Event Handler) {
    Extract the <path> from the <event: path>.
    Log "file created" to the <console>.
    Return an <OK: status> for the <event>.
}

(* Handle modified files *)
(Handle File Modified: File Event Handler) {
    Extract the <path> from the <event: path>.
    Log "file modified" to the <console>.
    Return an <OK: status> for the <event>.
}

(* Handle deleted files *)
(Handle File Deleted: File Event Handler) {
    Extract the <path> from the <event: path>.
    Log "file deleted" to the <console>.
    Return an <OK: status> for the <event>.
}
```

## Common Patterns

### Config Hot-Reload

```aro
(Application-Start: Hot Reload App) {
    (* Load initial config *)
    Read the <config: JSON> from the <file: "./config.json">.
    Publish as <app-config> <config>.

    (* Watch for config changes *)
    Start the <file-monitor> with ".".

    Start the <http-server> with {}.
    Keepalive the <application> for the <events>.
    Return an <OK: status> for the <startup>.
}

(Handle File Modified: File Event Handler) {
    Extract the <path> from the <event: path>.

    (* Publish does not take a trailing guard, so guard the read/logs and
       publish unconditionally. The event path is absolute — match a suffix. *)
    Log "Reloading configuration..." to the <console> when <path> contains "config.json".
    Read the <new-config: JSON> from the <file: "./config.json"> when <path> contains "config.json".
    Publish as <app-config> <new-config>.
    Log "Configuration reloaded" to the <console> when <path> contains "config.json".

    Return an <OK: status> for the <reload>.
}
```

### File Upload Processing

```aro
(Application-Start: Upload Processor) {
    Start the <file-monitor> with "./uploads".
    Start the <http-server> with {}.
    Keepalive the <application> for the <events>.
    Return an <OK: status> for the <startup>.
}

(* operationId: uploadFile (defined in openapi.yaml) *)
(uploadFile: Upload API) {
    Extract the <file-data> from the <request: body>.
    Extract the <filename> from the <request: headers.filename>.

    Create the <upload-path> with "./uploads/${filename}".
    Write the <file-data> to the <file: upload-path>.

    Return a <Created: status> with { filename: <filename> }.
}

(Handle File Created: File Event Handler) {
    Extract the <path> from the <event: path>.

    (* Only process files in uploads directory. <path> is absolute, so match
       the fragment rather than the "./uploads/" you passed to Start. *)
    Read the <content> from the <file: path> when <path> contains "/uploads/".
    Transform the <processed> from the <content> when <path> contains "/uploads/".
    Write the <processed> to the <file: "./processed/output.txt"> when <path> contains "/uploads/".
    Delete the <removed> from the <file: path> when <path> contains "/uploads/".
    Log "Processed: ${path}" to the <console> when <path> contains "/uploads/".

    Return an <OK: status> for the <processing>.
}
```

### Log File Management

```aro
(Application-Start: Logging App) {
    (* Create log directory if needed *)
    Create the <header> with "log opened".
    Write the <header> to the <file: "./logs/app.log">.
    Return an <OK: status> for the <startup>.
}

(Log Event: ApplicationEvent Handler) {
    (* "type" is reserved: quote it in the specifier and avoid a "-type"
       identifier segment *)
    Extract the <event-kind> from the <event: "type">.
    Extract the <event-data> from the <event: data>.

    Create the <log-entry> with {
        "type": <event-kind>,
        data: <event-data>
    }.

    (* Append, not Store — Store only writes to repositories *)
    Transform the <line: JSON> from the <log-entry>.
    Append the <written> to the <file: "./logs/app.log"> with <line>.
    Return an <OK: status> for the <logging>.
}
```

### Batch File Processing

```aro
(Process Batch: Scheduled Task) {
    List the <files> from the <directory: "./inbox">.

    for each <file> in <files> {
        Extract the <fpath> from the <file: path>.
        Extract the <fname> from the <file: name>.
        Read the <content> from the <file: fpath>.
        Transform the <result> from the <content>.
        Create the <out-path> with "./outbox/${fname}".
        Write the <result> to the <file: out-path>.
        Delete the <removed> from the <file: fpath>.
    }

    Return an <OK: status> for the <batch>.
}
```

## File Paths

### Relative Paths

```aro
Read the <content> from the <file: "./config.json">.       (* Relative to app *)
Read the <content> from the <file: "../shared/data.json">. (* Parent directory *)
```

### Absolute Paths

```aro
Read the <content> from the <file: "/etc/myapp/config.json">.
```

### Path Construction

```aro
Create the <path> with "./uploads/${user-id}/${filename}".
Write the <data> to the <file: path>.
```

## Best Practices

### Always Handle Missing Files

A `Read` of a file that does not exist raises; it does not bind null. Ask first.

```aro
(Load Data: Initialization) {
    Exists the <found> for the <file: "./data.json">.

    (* Seed the file with defaults on first run, then read it either way *)
    Create the <defaults> with { items: [] }.
    Write the <defaults: JSON> to the <file: "./data.json"> when <found> is false.

    Read the <data: JSON> from the <file: "./data.json">.
    Publish as <app-data> <data>.
    Return an <OK: status> for the <loading>.
}
```

### Validate File Types

```aro
(* operationId: uploadFile (defined in openapi.yaml) *)
(uploadFile: Upload API) {
    Extract the <filename> from the <request: headers.filename>.

    (* A hyphenated header name cannot go in the dotted specifier — bind the
       header map, then quote the name *)
    Extract the <headers> from the <request: headers>.
    Extract the <content-mime> from the <headers: "Content-Type">.
    Extract the <data> from the <request: body>.

    (* Validate file type with a trailing guard.
       Note: an identifier segment cannot be the reserved word "type",
       so name it <content-mime> rather than <content-type>. *)
    Return a <BadRequest: status> for the <invalid: file-kind> when <content-mime> != "image/png" and <content-mime> != "image/jpeg".

    Create the <upload-path> with "./uploads/${filename}".
    Write the <data> to the <file: upload-path>.
    Return a <Created: status> with { filename: <filename> }.
}
```

### Use Appropriate Encodings

```aro
(* Text files *)
Read the <text> from the <file: "./data.txt">.

(* Binary files *)
Read the <binary: bytes> from the <file: "./image.png">.

(* JSON files *)
Read the <json: JSON> from the <file: "./config.json">.
```

### Clean Up Temporary Files

```aro
(Process File: Temporary Processing) {
    Read the <input> from the <file: "./input.txt">.
    Write the <input> to the <file: "./temp/processing.tmp">.

    Transform the <result> from the <input>.

    Write the <result> to the <file: "./output.txt">.
    Delete the <removed> from the <file: "./temp/processing.tmp">.

    Return an <OK: status> for the <processing>.
}
```

## Next Steps

- [Sockets](Guide-Sockets) - TCP communication
- [Events](Guide-Events) - Event-driven architecture
- [Application Lifecycle](Guide-Application-Lifecycle) - Startup and shutdown
