# HTTP Services

ARO provides built-in HTTP server capabilities using a **contract-first** approach. Routes are defined in an OpenAPI specification, and ARO feature sets handle the requests.

## Contract-First HTTP

ARO uses OpenAPI contracts to define HTTP routes. The HTTP server is enabled only when a contract file is present in your application directory (the runtime looks for `openapi.yaml`, `openapi.yml`, or `openapi.json`). You still start the server explicitly from `Application-Start` with `Start the <http-server>`.

**Key Principles:**
1. Routes are defined in your OpenAPI contract, not in ARO code
2. Feature set names must match `operationId` values from the contract
3. No HTTP server without a contract (no OpenAPI file = no server)
4. Start the server explicitly in `Application-Start`

## Application Structure

```
MyAPI/
├── openapi.yaml      # Required: Defines all HTTP routes
├── main.aro          # Application-Start with Keepalive
└── handlers.aro      # Feature sets matching operationIds
```

## Defining Routes (openapi.yaml)

```yaml
openapi: 3.0.3
info:
  title: User API
  version: 1.0.0

paths:
  /users:
    get:
      operationId: listUsers      # Feature set name in ARO
      responses:
        '200':
          description: Success
    post:
      operationId: createUser     # Feature set name in ARO
      responses:
        '201':
          description: Created

  /users/{id}:
    get:
      operationId: getUser        # Feature set name in ARO
      parameters:
        - name: id
          in: path
          required: true
          schema:
            type: string
      responses:
        '200':
          description: Success
```

## Route Handlers

Feature sets must be named after the `operationId` from your OpenAPI contract:

```aro
(* Feature set name = operationId from openapi.yaml *)

(listUsers: User API) {
    Retrieve the <users> from the <user-repository>.
    Return an <OK: status> with <users>.
}

(createUser: User API) {
    Extract the <data> from the <request: body>.
    Create the <user> with <data>.
    Store the <user> into the <user-repository>.
    Return a <Created: status> with <user>.
}

(getUser: User API) {
    Extract the <id> from the <pathParameters: id>.
    Retrieve the <user> from the <user-repository> where <id> is <id>.
    Return an <OK: status> with <user>.
}
```

## Application Entry Point

Start the HTTP server explicitly (it reads routes from the OpenAPI contract), then keep the application running with `Keepalive`:

```aro
(Application-Start: User API) {
    Log "User API starting..." to the <console>.

    (* Start the HTTP server from the OpenAPI contract *)
    Start the <http-server> with {}.

    (* Keep the application running to process requests *)
    Keepalive the <application> for the <events>.

    Return an <OK: status> for the <startup>.
}
```

`with {}` takes the port from the contract's `servers:` URL, so this is the one
place the port is written down:

```yaml
servers:
  - url: http://localhost:8080
```

Without a `servers:` entry the server binds 8080. `with { port: 9000 }` overrides
the contract, and `ARO_HTTP_PORT` overrides both.

## Request Data Access

### Path Parameters

```aro
Extract the <user-id> from the <pathParameters: id>.
```

### Query Parameters

```aro
Extract the <page> from the <queryParameters: page>.
```

### Request Body

```aro
Extract the <data> from the <request: body>.
```

What happens to the body depends on what the feature set does with it, and on
nothing you have to declare:

```aro
(* Moves it: streams from the socket to the file. Any size. *)
(uploadDocument: Files API) {
    Extract the <upload> from the <request: body>.
    Write the <upload> to the <file: target>.
    Return a <Created: status> with <name>.
}

(* Reads it: the body becomes a value, so the route's limit applies. *)
(createNote: Notes API) {
    Extract the <note> from the <request: body>.
    Extract the <text> from the <note: text>.
    Return a <Created: status> with <text>.
}
```

The limit is declared with the route and defaults to 1 MB:

```yaml
paths:
  /notes:
    post:
      operationId: createNote
      x-aro-max-body: 256KB
```

A body over it is answered `413` before it is read. A route that only moves its
body has no limit, because nothing accumulates. `aro check` reports which routes
are which. See [Streams and Materialization](Guide-Streams-and-Materialization).

### Request Headers

Headers hang off `request`; there is no top-level `headers` object.

```aro
Extract the <auth-token> from the <request: headers.Authorization>.
```

A header name with a hyphen in it cannot go in the dotted specifier — bind the
header map first and quote the name:

```aro
Extract the <headers> from the <request: headers>.
Extract the <mime> from the <headers: "Content-Type">.
```

## Response Status Codes

```aro
(* 2xx Success *)
Return an <OK: status> with <data>.           (* 200 *)
Return a <Created: status> with <resource>.   (* 201 *)
Return a <NoContent: status> for <deletion>.  (* 204 *)

(* 4xx Client Errors *)
Return a <BadRequest: status> with <errors>.       (* 400 *)
Return an <Unauthorized: status> for <auth>.       (* 401 *)
Return a <Forbidden: status> for <access>.         (* 403 *)
Return a <NotFound: status> for <missing>.         (* 404 *)

(* 5xx Server Errors *)
Return a <ServerError: status> for <error>.        (* 500 *)
```

The names that carry a code are `OK`/`Success` (200), `Created` (201),
`Accepted` (202), `NoContent` (204), `BadRequest`/`Invalid` (400),
`Unauthorized` (401), `Forbidden` (403), `NotFound` (404), `Conflict` (409),
and `Error`/`ServerError` (500). **Any other name answers 200** — a
`<ServiceUnavailable: status>` is a 200 with a body that says otherwise — so
pick from the list rather than inventing a name.

## HTTP Client

For making outgoing HTTP requests, use the `Request` action:

```aro
Request the <data> from "https://api.example.com/resource".
```

For more details on HTTP client functionality including configuration objects, headers, and POST/PUT requests, see [HTTP Client](Guide-HTTP-Client).

## Next Steps

- [Streams and Materialization](Guide-Streams-and-Materialization) — uploads, body limits, and what `x-aro-max-body` bounds

- [File System](Guide-File-System) - File operations and monitoring
- [Sockets](Guide-Sockets) - TCP communication
- [Events](Guide-Events) - Event-driven patterns
