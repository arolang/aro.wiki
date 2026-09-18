# Start with ARO

This guide will walk you through creating your first ARO application: a simple "Hello World" API server.

---

## What is ARO?

ARO (Action-Result-Object) is a domain-specific language for building business applications. It uses natural language-like syntax to express business logic as a series of actions.

**Key concepts:**
- **Contract-First**: Your API is defined in an `openapi.yaml` file before any code
- **Feature Sets**: Business logic is organized into named feature sets
- **Event-Driven**: Feature sets are triggered by events (HTTP requests, custom events, etc.)
- **Natural Syntax**: Code reads like English: `Action the <result> for the <object>`

---

## Project Structure

An ARO application is a directory containing `.aro` files and an `openapi.yaml` contract:

```
HelloWorldAPI/
├── openapi.yaml      ← API contract (required for HTTP)
├── main.aro          ← Application entry point
└── hello.aro         ← Request handler
```

---

## Step 1: The OpenAPI Contract

Every ARO HTTP application starts with an `openapi.yaml` file. This is your **contract** - it defines what endpoints your API has.

**openapi.yaml:**
```yaml
openapi: 3.0.3
info:
  title: Hello World API
  description: A simple API that returns "Hello World"
  version: 1.0.0

servers:
  - url: http://localhost:8000
    description: Local development server

paths:
  /hello:
    get:
      operationId: sayHello       # ← This name maps to an ARO feature set
      summary: Say Hello
      description: Returns a friendly "Hello World" greeting
      responses:
        '200':
          description: Successful response with greeting
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/HelloResponse'

components:
  schemas:
    HelloResponse:
      type: object
      properties:
        message:
          type: string
          example: Hello World
      required:
        - message
```

**Key Point:** The `operationId: sayHello` is crucial. ARO uses this to route requests to the correct feature set.

---

## Step 2: Application Entry Point

Every ARO application needs exactly ONE `Application-Start` feature set. This is where your application begins.

**main.aro:**
```aro
(* Application Entry Point *)

(Application-Start: Hello World API) {
    (* Log a startup message *)
    Log "Hello World API starting..." to the <console>.

    (* Start the HTTP server - the port is read from openapi.yaml (the contract is the source of truth) *)
    Start the <http-server> with <contract>.

    (* Log ready message *)
    Log "Server running at http://localhost:8000" to the <console>.

    (* Keep the application running to process HTTP requests *)
    Keepalive the <application> for the <events>.

    (* Return OK to indicate successful startup *)
    Return an <OK: status> for the <startup>.
}

(* Optional: Handle graceful shutdown *)
(Application-End: Success) {
    Log "Shutting down..." to the <console>.
    Stop the <http-server> with <application>.
    Return an <OK: status> for the <shutdown>.
}
```

### Understanding the Syntax

| Element | Meaning |
|---------|---------|
| `(* ... *)` | Comment |
| `(Name: Activity) { }` | Feature set definition |
| `Verb` | The action verb (what to do) |
| `<result: qualifier>` | The result with optional qualifier |
| `for the <object>` | The target of the action |
| `with "value"` | Additional data |

---

## Step 3: Request Handler

The request handler is a feature set whose name **matches** the `operationId` from your OpenAPI contract.

**hello.aro:**
```aro
(* Request Handler for GET /hello *)

(sayHello: Hello API) {
    (* Create the greeting message *)
    Create the <greeting> with "Hello World".

    (* Return an OK response shaped like the HelloResponse schema *)
    Return an <OK: status> with { message: <greeting> }.
}
```

**Important:** The feature set name `sayHello` must exactly match the `operationId` in your OpenAPI contract. This is how ARO knows which code handles which endpoint.

**Also important:** build the record the contract promised. `Return … with` a
record sends that record as the JSON body; `Return … with` a bare scalar wraps
it, so `Return an <OK: status> with <greeting>.` would send
`{"value":"Hello World"}` — and the runtime prints a `[CONTRACT VIOLATION]`
line because `HelloResponse` requires a `message` field.

---

## Running Your Application

### Development Mode (Interpreted)

Run your application directly without compilation:

```bash
# From the project root
aro run ./Examples/HelloWorldAPI
```

You should see:
```
Hello World API starting...
[ARO] HTTP server using OpenAPI server: http://localhost:8000 (Local development server)
HTTP Server started on port 8000
Server running at http://localhost:8000
```

The port comes from the first `servers:` URL in `openapi.yaml`. Drop the
`servers:` block and the server falls back to port **8080**.

### Testing Your API

Open a new terminal and test with curl:

```bash
curl http://localhost:8000/hello
```

Expected response:
```json
{"message": "Hello World"}
```

---

## Compiling Your Application

ARO can compile your application to a native binary for production deployment.

### Check Syntax First

```bash
aro check ./Examples/HelloWorldAPI
```

This validates all `.aro` files without running them.

### Compile to Binary

```bash
aro compile ./Examples/HelloWorldAPI
```

This produces a compiled report showing the structure of your application.

### Build Native Binary

```bash
aro build ./Examples/HelloWorldAPI
```

This creates a native executable in your application directory.

---

## How It All Works Together

```
┌─────────────────┐
│  openapi.yaml   │  ← Defines: GET /hello → operationId: sayHello
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│    ARO Runtime  │  ← Loads contract, starts HTTP server
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  HTTP Request   │  ← GET /hello
│  arrives        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Route Registry  │  ← Matches /hello → sayHello
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│   sayHello      │  ← Feature set executes
│   Feature Set   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  HTTP Response  │  ← {"message": "Hello World"}
└─────────────────┘
```

---

## Key Concepts Summary

| Concept | Description |
|---------|-------------|
| **Contract-First** | Define your API in `openapi.yaml` before writing code |
| **operationId** | Links HTTP endpoints to ARO feature sets |
| **Application-Start** | Required entry point; exactly one per application |
| **Feature Set** | Named block of business logic |
| **Action Statements** | `Verb the <result> for the <object>` |

---

## Common ARO Actions

| Action | Role | Example |
|--------|------|---------|
| `Extract` | Request | Get data from request/context |
| `Create` | Own | Create new data |
| `Compute` | Own | Calculate/transform data |
| `Validate` | Own | Check data validity |
| `Store` | Response | Save to repository |
| `Return` | Response | Send response |
| `Log` | Response | Write to console/log |
| `Publish` | Export | Share a value with the business activity |
| `Start` | Server | Start a service |
| `Stop` | Server | Stop a service |

`aro actions` prints this table for all 71 built-in actions, with their roles
and legal prepositions; `aro actions <name>` explains one.

---

## Next Steps

1. **Add more endpoints**: Define new paths in `openapi.yaml` with unique `operationId` values, then create matching feature sets

2. **Accept parameters**: Use path parameters (`/users/{id}`) and access them via `Extract the <id> from the <pathParameters: id>`

3. **Handle request bodies**: For POST/PUT endpoints, use `Extract the <data> from the <request: body>`

4. **Add validation**: Use `Validate` actions to check input data

5. **Connect to storage**: Use `Store` and `Retrieve` with repositories

---

## Troubleshooting

### `Error: Undefined variable: contract`
There is no `openapi.yaml` in the application directory, so `<contract>` never
gets bound. Add the contract, or drop the `Start the <http-server>` statement if
this application is not a server.

### `Error: Missing ARO feature set handlers for the following operations:`
Your `operationId` values don't match any feature set names. Ensure each `operationId` in your contract has a matching feature set. This is checked when the server starts, not by `aro check`.

### The application starts but nothing is listening
`openapi.yaml` alone does not open a port. `Application-Start` must contain
`Start the <http-server> with <contract>.`, and a `Keepalive` to stay up.

### `[CONTRACT VIOLATION]` in the log
The handler returned a body that does not match the response schema — usually a
bare scalar (`{"value": …}`) where the schema wants a named field. Return a
record: `Return an <OK: status> with { message: <greeting> }.`

### Server not responding
Check that the port (8000) is not already in use by another application.

---

## Complete Example Files

The complete Hello World API example is available at:
```
Examples/HelloWorldAPI/
├── openapi.yaml
├── main.aro
└── hello.aro
```

Run it with:
```bash
aro run ./Examples/HelloWorldAPI
```
