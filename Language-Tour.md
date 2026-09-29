# A Tour of ARO

This tour gives you a comprehensive overview of ARO by exploring its features through examples. By the end, you'll understand how ARO programs are structured and how to build event-driven applications.

## Hello, World!

Tradition suggests that the first program in a new language should print "Hello, World!" Here's how you do it in ARO:

```aro
(Application-Start: Hello World) {
    Log "Hello, World!" to the <console>.
    Return an <OK: status> for the <startup>.
}
```

If you've programmed before, this syntax might look unusual. ARO is designed to read like natural language while remaining precise and unambiguous.

## Feature Sets

The fundamental unit of organization in ARO is the **feature set**. A feature set groups related statements that accomplish a business goal:

```aro
(Calculate Order Total: Order Processing) {
    Extract the <amounts> from the <order: lineItems>.
    Compute the <subtotal: sum> from the <amounts>.
    Compute the <tax> from <subtotal> * 0.19.
    Compute the <total> from <subtotal> + <tax>.
    Return an <OK: status> with { subtotal: <subtotal>, tax: <tax>, total: <total> }.
}
```

The `: sum` on `<subtotal: sum>` is a **qualifier** — it names the operation,
while the base name is the variable it binds to. `Compute` with no qualifier and
no expression falls through to `identity`, so `Compute the <subtotal> for the
<amounts>.` would quietly bind the whole list. A qualifier that is not a real
operation is the other case, and it is loud: the namespace is closed, so
`<subtotal: grand-total>` is a check-time error, naming the closest built-in when
there is one. See [Computations](Guide-Computations) for the full qualifier set.

Every feature set has:
- A **name** (`Calculate Order Total`)
- A **business activity** (`Order Processing`)
- A **body** containing statements

## The ARO Statement

ARO statements follow the **Action-Result-Object** pattern:

```
Action the <result> preposition the <object>.
```

For example:

```aro
Extract the <user-id> from the <pathParameters: id>.
Retrieve the <user> from the <user-repository>.
Create the <response> with <user>.
Return an <OK: status> with <response>.
```

Each statement:
1. Performs an **action** (verb like Extract, Retrieve, Create)
2. Produces a **result** (variable to store the outcome)
3. Uses an **object** (source of data or target of action)

## Variables and Qualifiers

Variables in ARO use angle brackets and can have **qualifiers**:

| Form | Meaning |
|------|---------|
| `<user>` | Simple variable |
| `<user: id>` | Field access — the `id` field of `user` |
| `<request: body>` | Field access on a system object |
| `<subtotal: sum>` | Qualifier — names an operation, binds `subtotal` |
| `<user-repository>` | Hyphenated names allowed |

Variables are automatically typed based on context. What the part after the
colon means depends on the action: `Extract` reads it as a field name, `Compute`
reads it as the operation to perform.

Variables are also **immutable**. A second statement binding the same name is a
compile error (`Cannot rebind variable 'x'`) — give the new value a new name, or
use the qualifier-as-name form above.

## Actions by Role

ARO actions are categorized by their semantic role:

### REQUEST Actions
Bring data from external sources into your feature set:

```aro
Extract the <data> from the <request: body>.
Retrieve the <user> from the <user-repository>.
Request the <weather> from the <weather-api>.
Parse the <config> from the <json-string>.
```

### OWN Actions
Create or transform data within your feature set:

```aro
Create the <user> with <user-data>.
Compute the <total: sum> from the <items>.
Transform the <dto> from the <entity>.
Validate the <valid> for the <input>.
```

### RESPONSE Actions
Send results back from your feature set:

```aro
Return an <OK: status> with <data>.
Return a <NotFound: status> for the <missing: user>.
Throw a <ValidationError> for the <invalid: input>.
```

`Return` is how you choose the HTTP status; `Throw` aborts the feature set and
always surfaces as a 500. See [Error Handling](Guide-Error-Handling).

### EXPORT Actions
Publish data or send to external systems:

```aro
Create the <user> with { email: "ada@example.com" }.
Store the <user> into the <user-repository>.
Publish as <current-user> <user>.
Log "stored" to the <console>.
Send the <user> to the <user: email>.
```

A published variable is visible to other feature sets **in the same business
activity** — not application-wide. See [Multi-File Applications](#multi-file-applications).

Only `Publish` and `Emit` actually declare the EXPORT role. `Store`, `Log` and
`Send` read as exports and declare **RESPONSE**
([ARO-0004 §2.4](https://github.com/arolang/aro/blob/main/Proposals/ARO-0004-actions.md));
`aro actions` prints the live table.

## Prepositions

Different prepositions convey different relationships:

| Preposition | Meaning | Example |
|-------------|---------|---------|
| `from` | Source of data | `Extract the <id> from the <request>` |
| `for` | Purpose/target | `Compute the <hash> for the <password>` |
| `with` | Additional data | `Create the <user> with <data>` |
| `into` | Storage destination | `Store the <user> into the <repository>` |
| `to` | Recipient | `Send the <message> to the <user>` |
| `against` | Comparison target | `Compare the <check> from the <hash> against the <stored-hash>` |

## Application Lifecycle

Every ARO application has a defined lifecycle:

### Application-Start

The entry point - exactly one per application:

```aro
(Application-Start: My Application) {
    Log "Starting..." to the <console>.

    (* Keep the application running to process events *)
    Keepalive the <application> for the <events>.

    Return an <OK: status> for the <startup>.
}
```

### Application-End

Optional exit handlers for cleanup:

```aro
(* Called on graceful shutdown *)
(Application-End: Success) {
    Log "Shutting down..." to the <console>.
    Return an <OK: status> for the <shutdown>.
}

(* Called on error/crash *)
(Application-End: Error) {
    Extract the <error> from the <shutdown: error>.
    Log <error> to the <console>.
    Return an <OK: status> for the <error-handling>.
}
```

## Event-Driven Programming

Feature sets are normally not called directly. Instead, they respond to
**events**:

(The one exception is a feature set whose business activity is `Action` — that
one is callable as `Application.<Name>` from anywhere. See
[User-Defined Actions](Guide-User-Defined-Actions).)

### HTTP Events (Contract-First)

ARO uses **contract-first** HTTP development. Routes are defined in an `openapi.yaml` file, and feature sets are named after the `operationId` values.

**openapi.yaml:**
```yaml
openapi: 3.0.3
info:
  title: User API
  version: 1.0.0

paths:
  /users:
    get:
      operationId: listUsers       # Feature set name
    post:
      operationId: createUser
  /users/{id}:
    get:
      operationId: getUser
```

**handlers.aro:**
```aro
(* Feature sets are named after operationId values *)

(listUsers: User API) {
    Retrieve the <users> from the <user-repository>.
    Return an <OK: status> with <users>.
}

(getUser: User API) {
    Extract the <user-id> from the <pathParameters: id>.
    Retrieve the <user> from the <user-repository> where <id> is <user-id>.
    Return an <OK: status> with <user>.
}

(createUser: User API) {
    Extract the <user-data> from the <request: body>.
    Create the <user> with <user-data>.
    Store the <user> into the <user-repository>.
    Return a <Created: status> with <user>.
}
```

### File System Events

React to file system changes:

```aro
(Process Created Upload: File Event Handler) {
    Extract the <path> from the <event: path>.
    Read the <content> from the <file: path>.
    Store the <content> into the <processed-repository>.
    Return an <OK: status> for the <processing>.
}
```

The activity is the fixed string `File Event Handler`, and the runtime decides
*which* file event you get from a word in the feature set **name**: `created`,
`modified` or `deleted`. A `File Event Handler` with none of those words in its
name subscribes to nothing — quietly.

### Socket Events

Handle TCP connections:

```aro
(Handle Client Connected: Socket Event Handler) {
    Extract the <client-id> from the <connection: id>.
    Log <client-id> to the <console>.
    Return an <OK: status> for the <connection>.
}

(Handle Data Received: Socket Event Handler) {
    Extract the <received-data> from the <packet: buffer>.
    Extract the <client> from the <packet: connection>.
    Send the <received-data> to the <client>.
    Return an <OK: status> for the <packet>.
}
```

Socket handlers follow the same rule as file handlers: the activity is the fixed
string `Socket Event Handler`, and the name selects the event — `connect`,
`disconnect`, or one of `data` / `message` / `received`. Each event binds a
different object: `<connection: …>` on connect, `<packet: …>` on data,
`<event: connectionId>` on disconnect.

## Conditional Execution

ARO uses **when clauses** for conditional execution and **match/case** for multi-way branching.

### When Clauses

A statement executes only if its `when` condition is true:

```aro
(* Only send notification when user has email *)
Send the <notification> to the <user: email> when <user: email> exists.

(* Log admin access *)
Log <admin-access> to the <audit> when <user: role> == "admin".

(* Return error when validation fails *)
Return a <BadRequest: status> for the <request> when <user-id> == "".
```

### Match Expressions

For multi-way branching, use `match/case/otherwise`:

```aro
match <user: status> {
    case "active" {
        Return an <OK: status> with <user>.
    }
    case "pending" {
        Send the <verification-email> to the <user: email>.
        Return a <PendingVerification: status> for the <request>.
    }
    case "locked" {
        Return an <AccountLocked: error> for the <request>.
    }
    otherwise {
        Return an <InvalidStatus: error> for the <request>.
    }
}
```

**Note:** ARO follows the "happy path" philosophy—you write only the success case, and the runtime handles errors automatically.

## Multi-File Applications

ARO applications can span multiple files without imports:

```
MyApp/
├── openapi.yaml       # API contract (required for HTTP)
├── main.aro           # Application-Start, Application-End
├── users.aro          # User feature sets
├── orders.aro         # Order feature sets
└── notifications.aro  # Notification handlers
```

All feature sets are automatically visible to each other — there are no imports.
Published variables are shared, with one rule that trips people up: a published
variable is visible only to feature sets that share the **same business
activity**. It is not global.

**main.aro:**
```aro
(Application-Start: Alerting) {
    Retrieve the <admin> from the <user-repository> where <role> is "admin".
    Publish as <system-admin> <admin>.
    Keepalive the <application> for the <events>.
    Return an <OK: status> for the <startup>.
}
```

**notifications.aro:**
```aro
(* Same business activity "Alerting", so <system-admin> resolves *)
(Send Admin Alert: Alerting) {
    Extract the <admin-email> from the <system-admin: email>.
    Send the <alert> to the <admin-email>.
    Return an <OK: status> for the <alert>.
}
```

Read it from a different activity and the runtime says so:
`Variable 'system-admin' is not accessible from 'Notifications': it was published in 'Alerting'`.

Two more things to know about publishing:

- Symbols published from `Application-Start` or `Application-End` live for the
  whole process. Everything else is evicted when the publishing execution ends.
- A feature set only publishes when it *runs*. An activity that nothing triggers
  — `(Load Defaults: Initialization)`, say — never executes, so its
  `Publish as` never happens. Put startup state in `Application-Start`.

## Contract-First HTTP Server

ARO uses **contract-first** API development where your API is defined in `openapi.yaml` before any code:

### Application Structure

```
MyAPI/
├── openapi.yaml      # Required: Defines all HTTP routes
├── main.aro          # Application entry point
└── handlers.aro      # Feature sets matching operationIds
```

### openapi.yaml

```yaml
openapi: 3.0.3
info:
  title: Product API
  version: 1.0.0

paths:
  /products:
    get:
      operationId: listProducts
    post:
      operationId: createProduct
  /products/{id}:
    get:
      operationId: getProduct
    put:
      operationId: updateProduct
    delete:
      operationId: deleteProduct
```

### main.aro

```aro
(Application-Start: Product API) {
    Log "Product API starting..." to the <console>.
    Start the <http-server> with <contract>.
    Keepalive the <application> for the <events>.
    Return an <OK: status> for the <startup>.
}

(Application-End: Success) {
    Log "Shutting down..." to the <console>.
    Stop the <http-server> with <application>.
    Return an <OK: status> for the <shutdown>.
}
```

### handlers.aro

```aro
(listProducts: Product API) {
    Retrieve the <products> from the <product-repository>.
    Return an <OK: status> with <products>.
}

(createProduct: Product API) {
    Extract the <product-data> from the <request: body>.
    Validate the <product-valid> for the <product-data>.
    Create the <product> with <product-data>.
    Store the <product> into the <product-repository>.
    Return a <Created: status> with <product>.
}

(getProduct: Product API) {
    Extract the <product-id> from the <pathParameters: id>.
    Retrieve the <product> from the <product-repository> where <id> is <product-id>.
    Return an <OK: status> with <product>.
}

(updateProduct: Product API) {
    Extract the <product-id> from the <pathParameters: id>.
    Extract the <updates> from the <request: body>.
    Update the <updates> into the <product-repository> where <id> is <product-id>.
    Retrieve the <product> from the <product-repository> where <id> is <product-id>.
    Return an <OK: status> with <product>.
}

(deleteProduct: Product API) {
    Extract the <product-id> from the <pathParameters: id>.
    Delete the <product> from the <product-repository> where <id> is <product-id>.
    Return a <NoContent: status> for the <deletion>.
}
```

Two details worth internalising early:

- **In-place edits use `Update … into … where`.** Merging a patch onto a value
  you hold is `Merge the <updated: product> with <updates>.` — `Transform` has no
  patch clause at all; its result qualifier picks a type conversion
  (`<n: int>`, `<s: string>`, `<j: JSON>`), and anything else is identity.
- **A `Retrieve` that matches nothing binds an empty list, not an error.**
  `GET /products/999` answers `200 {"data":[]}`. If a miss should be a 404,
  say so: `Return a <NotFound: status> for the <product> when <product> is empty.`

## HTTP Client

Make outgoing HTTP requests:

```aro
(Fetch Weather: External API) {
    Extract the <city> from the <queryParameters: city>.
    Request the <response> from "https://api.weather.com/v1/weather?city=${city}".
    Extract the <weather> from the <response: body>.
    Return an <OK: status> with <weather>.
}
```

`${city}` interpolates the variable into the string literal. `Request` binds the
whole HTTP result — `body`, `status`, `headers` — so pull the field you want off
it rather than returning the result object itself.

## File Operations

Read and write files:

```aro
(* Reading files *)
Read the <content> from the <file: "./config.json">.
Read the <config: JSON> from the <file: "./settings.json">.

(* Writing files *)
Write the <data> to the <file: "./output.txt">.

(* Watching directories *)
Start the <file-monitor> with "./uploads".
```

`Write` is the action that puts bytes on disk. `Store … into the <file: …>` is
not the file-writing spelling — `Store` targets repositories.

## Comments

ARO uses block comments:

```aro
(* This is a single-line comment *)

(*
   This is a
   multi-line comment
*)

(Calculate Total: Order Processing) {
    (* Extract line items from the order *)
    Extract the <amounts> from the <order: lineItems>.

    (* Calculate the sum *)
    Compute the <total: sum> from the <amounts>.

    Return an <OK: status> with <total>.
}
```

Block comments do **not** nest — the first `*)` closes the comment. `//` line
comments also work.

## Response Status Codes

ARO maps return statuses to HTTP status codes:

```aro
Return an <OK: status> with <data>.           (* 200 OK *)
Return a <Created: status> with <resource>.   (* 201 Created *)
Return a <NoContent: status> for <deletion>.  (* 204 No Content *)
Return a <BadRequest: status> for <error>.    (* 400 Bad Request *)
Return a <NotFound: status> for <missing>.    (* 404 Not Found *)
Return a <Forbidden: status> for <denied>.    (* 403 Forbidden *)
```

The recognised names are `OK`/`Success`, `Created`, `Accepted`, `NoContent`,
`BadRequest`/`Invalid`, `Unauthorized`, `Forbidden`, `NotFound`, `Conflict`, and
`Error`/`ServerError`. **Any other name maps to 200** — invent
`<ServiceUnavailable: status>` and the client gets a `200 OK` carrying your
error body. Pick a name from the list.

## Complete Example

Here's a complete multi-file application with contract-first HTTP:

### openapi.yaml
```yaml
openapi: 3.0.3
info:
  title: Task Manager API
  version: 1.0.0

paths:
  /tasks:
    get:
      operationId: listTasks
    post:
      operationId: createTask
  /tasks/{id}/complete:
    put:
      operationId: completeTask
```

### main.aro
```aro
(Application-Start: Task Manager) {
    Log "Starting Task Manager..." to the <console>.
    Start the <http-server> with <contract>.
    Log "Task Manager running on port 8080" to the <console>.
    Keepalive the <application> for the <events>.
    Return an <OK: status> for the <startup>.
}

(Application-End: Success) {
    Log "Shutting down..." to the <console>.
    Stop the <http-server> with <application>.
    Return an <OK: status> for the <shutdown>.
}
```

### tasks.aro
```aro
(listTasks: Task API) {
    Retrieve the <tasks> from the <task-repository>.
    Return an <OK: status> with <tasks>.
}

(createTask: Task API) {
    Extract the <task-data> from the <request: body>.
    Create the <task> with <task-data>.
    Store the <task> into the <task-repository>.
    Emit a <TaskCreated: event> with <task>.
    Return a <Created: status> with <task>.
}

(completeTask: Task API) {
    Extract the <task-id> from the <pathParameters: id>.
    Retrieve the <task> from the <task-repository> where <id> is <task-id>.
    Merge the <completed-task: task> with { completed: true }.
    Update the <completed-task> into the <task-repository> where <id> is <task-id>.
    Emit a <TaskCompleted: event> with { task: <completed-task> }.
    Return an <OK: status> with <completed-task>.
}
```

Handlers fire because something **emits**. Storing a record does not raise a
`TaskCreated` event on its own — the `Emit` statements above do. The payload
field names are what the handler reads: `Emit … with <task>.` gives
`<event: task>`, and `Emit … with { task: <completed-task> }.` renames the
field so the second handler can read `<event: task>` too.

### notifications.aro
```aro
(Log New Task: TaskCreated Handler) {
    Extract the <task> from the <event: task>.
    Extract the <title> from the <task: title>.
    Log "New task: ${title}" to the <console>.
    Return an <OK: status> for the <notification>.
}

(Log Completed Task: TaskCompleted Handler) {
    Extract the <task> from the <event: task>.
    Extract the <title> from the <task: title>.
    Log "Completed: ${title}" to the <console>.
    Return an <OK: status> for the <notification>.
}
```

## Next Steps

This tour has introduced you to ARO's key features. To learn more:

- **[The Basics](Guide-The-Basics)** - Detailed syntax reference
- **[Feature Sets](Guide-Feature-Sets)** - Feature set patterns
- **[Events](Guide-Events)** - Event-driven architecture
- **[HTTP Services](Guide-HTTP-Services)** - Building APIs
- **[Action Developer Guide](Action-Developer-Guide)** - Custom actions
