# Application Lifecycle

ARO applications have a well-defined lifecycle from startup to shutdown. This chapter explains how to manage your application's lifecycle.

## Lifecycle Overview

```
┌─────────────────────────────────────────────────────┐
│                 Application Lifecycle               │
├─────────────────────────────────────────────────────┤
│                                                     │
│  1. Load all .aro files                             │
│  2. Compile and validate                            │
│  3. Register feature sets with event bus            │
│  4. Execute Application-Start                       │
│  5. Enter event loop                                │
│           │                                         │
│           ▼                                         │
│  ┌─────────────────┐                                │
│  │  Handle Events  │◄──── HTTP, Files, Sockets,    │
│  │  (event loop)   │       Domain Events            │
│  └────────┬────────┘                                │
│           │                                         │
│           ▼ (shutdown signal)                       │
│                                                     │
│  6. Stop accepting new events                       │
│  7. Wait for pending events                         │
│  8. Execute Application-End                         │
│  9. Stop services                                   │
│  10. Exit                                           │
│                                                     │
└─────────────────────────────────────────────────────┘
```

## Application-Start

The entry point for every ARO application.

### Requirements

- **Exactly one** per application
- Must be named `Application-Start`
- Must return a status

### Basic Example

```aro
(Application-Start: My Application) {
    Log "Starting application..." to the <console>.
    Return an <OK: status> for the <startup>.
}
```

### Full Example

```aro
(Application-Start: E-Commerce Platform) {
    Log "Starting E-Commerce Platform..." to the <console>.

    (* Load configuration *)
    Read the <config: JSON> from the <file: "./config.json">.
    Publish as <app-config> <config>.

    (* Start HTTP server from the openapi.yaml contract *)
    Start the <http-server> with { }.

    (* Start file watcher for uploads *)
    Start the <file-monitor> with "./uploads".

    Log "Platform ready" to the <console>.

    (* Keep the application running to process events *)
    Keepalive the <application> for the <events>.

    Return an <OK: status> for the <startup>.
}
```

### Initialization Order

Order matters, and it holds where it counts. Statements *start* in source order,
and effects — `Log`, `Publish`, `Store`, `Emit`, `Start`, `Keepalive` — never
defer, so services come up in the order you wrote them. Value-producing actions
may run ahead and are waited for at the first read of their result, which is why
the `Read` below is finished by the time `Publish` needs it:

```aro
(Application-Start: Ordered Initialization) {
    (* 1. Load config first - other steps depend on it *)
    Read the <config> from the <file: "./config.json">.
    Publish as <app-config> <config>.

    (* 2. Start services - they use the published config *)
    Start the <http-server> with { }.

    Keepalive the <application> for the <events>.
    Return an <OK: status> for the <startup>.
}
```

## Application-End

Exit handlers for cleanup when the application stops.

### Success Handler

Called on graceful shutdown (SIGTERM, SIGINT, or programmatic stop):

```aro
(Application-End: Success) {
    Log "Shutting down gracefully..." to the <console>.

    (* Stop accepting new requests *)
    Stop the <http-server> with <application>.

    Log "Shutdown complete. Goodbye!" to the <console>.
    Return an <OK: status> for the <shutdown>.
}
```

### Error Handler

Called when the application crashes or encounters a fatal error:

```aro
(Application-End: Error) {
    Extract the <failure> from the <shutdown: error>.
    Extract the <code> from the <shutdown: code>.

    Log "FATAL ERROR: ${failure}" to the <console>.

    (* Send alert to operations *)
    Create the <crash-alert> with {
        service: "E-Commerce Platform",
        error: <failure>,
        code: <code>
    }.
    Write the <crash-alert> to the <url: "https://ops.example.com/alerts">.

    Return an <OK: status> for the <error-handling>.
}
```

`Write … to the <url: …>` POSTs the record as JSON. (`Send the <alert> to the
<ops-webhook>` does not work — `ops-webhook` is not a system object, and the
statement fails with `Cannot send the alert to the ops-webhook`.)

`${failure}` interpolates the variable into the string literal. Note the name:
`${error}` will not parse, because `error` is a reserved word in expression
position. `<error>` is fine as a plain variable — it is only interpolation that
trips.

### Shutdown Context

Available variables in Application-End handlers:

| Variable | Description | Available In |
|----------|-------------|--------------|
| `<shutdown: code>` | Exit code (0 on success, 1 on error) | Both |
| `<shutdown: reason>` | `"graceful shutdown"` on success; on the error path it is the full error text | Both |
| `<shutdown: signal>` | Signal name, e.g. `SIGTERM` | **Success only** |
| `<shutdown: error>` | The runtime error, with feature set, activity and statement | **Error only** |

Reading a field that this path does not provide is a hard error, and it takes
the handler down with it: `Extract the <signal> from the <shutdown: signal>.` in
an `Application-End: Error` handler fails with
`Cannot extract the signal from the shutdown: signal.` Keep each handler to the
fields its own column offers.

### Rules

- Both handlers are **optional**
- At most **one of each** per application
- Error handler only runs on errors
- Success handler only runs on graceful shutdown

## Running Applications

### Basic Run

```bash
aro run ./MyApp
```

The application runs and exits when Application-Start completes.

### Keeping Applications Alive

For servers that should run indefinitely, use the `Keepalive` action:

```aro
(Application-Start: My Server) {
    Start the <http-server> with { }.
    Keepalive the <application> for the <events>.
    Return an <OK: status> for the <startup>.
}
```

The HTTP server binds to the port declared in `openapi.yaml` (default 8080).
The `Keepalive` action blocks until interrupted (Ctrl+C or kill signal).

### Graceful Shutdown

When you send SIGTERM or SIGINT:

1. The event loop stops accepting new events
2. Pending events complete (with timeout)
3. `Application-End: Success` executes
4. Services stop
5. Application exits with code 0

### Error Shutdown

When an unhandled error occurs:

1. The error is caught
2. `Application-End: Error` executes
3. Services stop (best effort)
4. Application exits with non-zero code

## Service Initialization

### HTTP Server

```aro
(Application-Start: Web Server) {
    Start the <http-server> with { }.
    Keepalive the <application> for the <events>.
    Return an <OK: status> for the <startup>.
}

(Application-End: Success) {
    Stop the <http-server> with <application>.
    Return an <OK: status> for the <shutdown>.
}
```

### File Watcher

```aro
(Application-Start: File Processor) {
    Start the <file-monitor> with "./inbox".
    Keepalive the <application> for the <events>.
    Return an <OK: status> for the <startup>.
}

(Application-End: Success) {
    Stop the <file-monitor> with <application>.
    Return an <OK: status> for the <shutdown>.
}
```

### Socket Server

```aro
(Application-Start: Socket Server) {
    Start the <socket-server> with { port: 9000 }.
    Keepalive the <application> for the <events>.
    Return an <OK: status> for the <startup>.
}

(Application-End: Success) {
    Stop the <socket-server> with <application>.
    Return an <OK: status> for the <shutdown>.
}
```

### Multiple Services

```aro
(Application-Start: Full Stack) {
    (* HTTP API (routes from openapi.yaml) *)
    Start the <http-server> with { }.

    (* Socket server *)
    Start the <socket-server> with { port: 9000 }.

    (* File watcher *)
    Start the <file-monitor> with "./uploads".

    (* Keep the application running *)
    Keepalive the <application> for the <events>.

    Return an <OK: status> for the <startup>.
}

(Application-End: Success) {
    (* Stop services *)
    Stop the <socket-server> with <application>.
    Stop the <file-monitor> with <application>.
    Stop the <http-server> with <application>.

    Return an <OK: status> for the <shutdown>.
}
```

## Configuration Loading

### From File

```aro
(Application-Start: Configured App) {
    Read the <config: JSON> from the <file: "./config.json">.
    Publish as <app-config> <config>.

    Start the <http-server> with { }.
    Keepalive the <application> for the <events>.
    Return an <OK: status> for the <startup>.
}
```

### From Environment

Read environment variables from the `env` system object with the `Get` action:

```aro
(Application-Start: Environment Config) {
    Get the <db-url> from the <env: "DATABASE_URL">.
    Publish as <database-url> <db-url>.

    Start the <http-server> with { }.
    Keepalive the <application> for the <events>.
    Return an <OK: status> for the <startup>.
}
```

### With Defaults

Use a `when` guard with an equality comparison to substitute a default:

```aro
(Application-Start: Defaulted Config) {
    Get the <configured-url> from the <env: "DATABASE_URL">.

    Create the <db-url> with <configured-url>.
    Set the <db-url> to "postgres://localhost/app" when <configured-url> == "".
    Publish as <database-url> <db-url>.

    Start the <http-server> with { }.
    Keepalive the <application> for the <events>.
    Return an <OK: status> for the <startup>.
}
```

## Health Checks

Set up health check endpoints using contract-first HTTP. Define routes in `openapi.yaml`:

**openapi.yaml:**
```yaml
paths:
  /health:
    get:
      operationId: healthCheck
  /ready:
    get:
      operationId: readinessCheck
```

**main.aro:**
```aro
(Application-Start: Healthy App) {
    Start the <http-server> with { }.
    Keepalive the <application> for the <events>.
    Return an <OK: status> for the <startup>.
}

(healthCheck: Health API) {
    Create the <health> with {
        status: "healthy",
        version: "1.0.0"
    }.
    Return an <OK: status> with <health>.
}

(readinessCheck: Health API) {
    (* Probe a dependency's reachability without halting on failure *)
    Probe the <db> from "http://localhost:5432/health".
    Extract the <reachable> from the <db: reachable>.

    Return an <Error: status> with { ready: false } when <reachable> == false.
    Return an <OK: status> with { ready: true }.
}
```

**Use a status name the runtime knows.** The recognised set is `OK`/`Success`,
`Created`, `Accepted`, `NoContent`, `BadRequest`/`Invalid`, `Unauthorized`,
`Forbidden`, `NotFound`, `Conflict`, `Error`/`ServerError`. Anything else maps
to **200** — a readiness probe returning `<ServiceUnavailable: status>` answers
`200 OK` with `{"ready":false}`, and every load balancer in front of it will
keep sending traffic. There is no 503 name; `Error` (500) is the closest
not-ready signal.

## Best Practices

### Initialize Early, Fail Fast

```aro
(Application-Start: Fail Fast) {
    (* Check critical config first *)
    Read the <config> from the <file: "./config.json">.
    Extract the <db-url> from the <config: database>.

    (* Halt startup if the required setting is missing *)
    Throw a <ConfigurationError> for the <missing-database> when <db-url> == "".
    Publish as <database-url> <db-url>.

    (* Then initialize services *)
    Start the <http-server> with { }.

    Keepalive the <application> for the <events>.
    Return an <OK: status> for the <startup>.
}
```

### Clean Shutdown

```aro
(Application-End: Success) {
    Log "Initiating graceful shutdown..." to the <console>.

    (* Stop accepting new work; the runtime drains pending events first *)
    Stop the <http-server> with <application>.

    Log "Shutdown complete" to the <console>.
    Return an <OK: status> for the <shutdown>.
}
```

The runtime already stops accepting new events and waits for in-flight events
(with a timeout) before `Application-End: Success` runs — see the graceful
shutdown flow above. Your handler only needs to release resources it owns.

### Log Lifecycle Events

```aro
(Application-Start: Observable App) {
    Log "APPLICATION_STARTING" to the <console>.

    Start the <http-server> with { }.

    Log "APPLICATION_READY" to the <console>.
    Keepalive the <application> for the <events>.
    Return an <OK: status> for the <startup>.
}

(Application-End: Success) {
    Log "APPLICATION_STOPPING" to the <console>.

    Stop the <http-server> with <application>.

    Log "APPLICATION_STOPPED" to the <console>.
    Return an <OK: status> for the <shutdown>.
}
```

## Next Steps

- [HTTP Services](Guide-HTTP-Services) - HTTP server and client
- [File System](Guide-File-System) - File operations and watching
- [Events](Guide-Events) - Event-driven architecture
