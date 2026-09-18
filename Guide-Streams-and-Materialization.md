# Streams and Materialization

> **Streams don't have a size. Values do.**
> Moving data doesn't read it. Using data reads it. Only reading has a limit.

A web application receives two kinds of request body, and they want opposite
things. A JSON document of a few hundred bytes wants to be a value: you read a
field out of it and carry on. A file upload of four gigabytes wants never to be
a value at all: you put it somewhere and forget about it.

In ARO there is nothing to choose between. You write what you mean, and the
statement you write decides.

## The two shapes

```aro
(* Moves the body. Four gigabytes is fine: nothing is ever built. *)
(uploadDocument: Files API) {
    Extract the <name> from the <pathParameters: name>.
    Extract the <upload> from the <request: body>.
    Compute the <target> from "/var/uploads/" ++ <name>.
    Write the <upload> to the <file: target>.
    Return a <Created: status> with <name>.
}

(* Reads the body. It becomes a value, so the route's limit applies. *)
(createNote: Notes API) {
    Extract the <note> from the <request: body>.
    Extract the <text> from the <note: text>.
    Return a <Created: status> with <text>.
}
```

`Extract the <upload> from the <request: body>.` in the first one does nothing:
it moves a name onto the body. The bytes have not arrived yet and may never be
in memory at all. The `Write` on the next line pulls them, a chunk at a time,
straight out to the file.

| moves it — no limit | reads it — bounded |
|---|---|
| `Write … to the <file: …>` | a field access: `<note: text>` |
| `Send … to the <upstream>` | `Compute` (unless the qualifier folds, below) |
| `Return … with <upload>` | `Store … to the <repository>` |
| `Emit … with <upload>` | `Log <upload> to the <console>` |
| `for each <chunk> in <upload>` | a guard: `when <upload> is not empty` |

## Declaring the limit

With the route, in the contract:

```yaml
paths:
  /documents/{name}:
    post:
      operationId: uploadDocument      # streams — no limit applies
  /notes:
    post:
      operationId: createNote
      x-aro-max-body: 256KB            # reads the body — this is the ceiling
```

Sizes are written the way people write them: `256KB`, `10MB`, `1.5GB`, `1MiB`,
or a plain byte count. A route that declares nothing gets 1 MB. The default for
a whole application:

```aro
Configure the <http-server: max-body> with "1MB".
```

or `ARO_MAX_BODY=512KB` in the environment. The route's own declaration always
wins — a limit belongs with the thing it protects.

A body over the limit never reaches the feature set:

```
413  Cannot read the request body for POST /notes: it is 2.0MB, above this
     route's 1KB limit. Raise x-aro-max-body for this operation, or stream the
     body instead of reading it.
```

Where the client declared a `Content-Length`, that refusal happens before a
single byte of the body is read.

## Knowing before you run

Which routes hold their body is a property of your source, so `aro check`
reports it:

```
$ aro check ./MyApp

Request bodies:
  streams POST /documents/{name} — no limit applies, nothing is buffered
      note: x-aro-max-body is unused here; this route never builds the body
  holds  POST /notes — up to 256KB in memory (Extract the <text> from the <note: text>, line 15)
```

In an editor with the ARO language server the same fact appears as an inlay
hint — `reads body ≤ 256KB` — at the statement responsible, while you are
writing it.

## Folding without building

Some questions about a body do not need the body:

| qualifier | folds to |
|---|---|
| `sha256`, `hash` | hex digest of the raw bytes |
| `length`, `count` | byte count |
| `lines` | a lazy sequence of lines |

A chain folds only if every step does: `lines|length` folds, `lines|uppercase`
does not.

```aro
(digestBody: Files API) {
    Extract the <payload> from the <request: body>.
    Compute the <digest: sha256> from <payload>.
    Return an <OK: status> with <digest>.
}
```

Hashing a four-gigabyte upload costs a chunk. A fold sees the **raw bytes**,
which on a route that never reads its body is all there is — so hashing an
upload hashes the upload.

`sum`, `avg` and `join` are not folds over a body: they are questions about
records, and a body is bytes until something parses it.

## Reading the body once

A body arrives from the network exactly once and is not kept:

```aro
Write the <upload> to the <file: target>.
Return an <OK: status> with <upload>.     (* the bytes are already gone *)
```

The second statement is refused, with a message naming the first. Return
something else — or, if you genuinely want the body in memory, raise
`x-aro-max-body` and read it.

## Handing the body to an event

An event handler outlives the request that emitted the event, so a body handed
to one cannot stay tied to a connection that is about to close. The runtime
**anchors** it: drains it to a temporary file a chunk at a time, and passes on
something every handler can read independently. The file disappears when the
last handler is done with it.

```aro
(archiveDocument: Files API) {
    Extract the <upload> from the <request: body>.
    Emit a <DocumentReceived: event> with <upload>.
    Return an <Accepted: status> for the <archive>.
}

(Archive Upload: DocumentReceived Handler) {
    Extract the <document> from the <event: upload>.
    Write the <document> to the <file: "/var/archive/latest.bin">.
    Return an <OK: status> for the <archive>.
}
```

Still nothing accumulates in memory, and still no size limit applies — the disk
is the sink now, and the sink is what bounds it.

## Both execution modes

`aro run` and `aro build` answer the same upload the same way. The analysis runs
at build time and is baked into the binary, and the compiled server enforces the
same limits, streams the same bodies and writes the same chunked responses.

## Platform note

Streaming request bodies require the SwiftNIO server (macOS, Linux) or a
compiled binary's native server. On Windows the FlyingFox path receives the
body whole: the declared `Content-Length` and the size after reading are still
enforced, but a body cannot be streamed to a sink there.

## See also

- [HTTP Services](Guide-HTTP-Services)
- [Streaming Execution](Guide-Streaming-Execution) — the same idea for files and pipelines
- [Concurrency](Guide-Concurrency) — deferral is *when* a statement runs; materialization is *whether* a value is built
- [Action Developer Guide](Action-Developer-Guide) — declaring how a new action consumes its input
- ARO-0090 — the specification
