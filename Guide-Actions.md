# Actions

Actions are the verbs of ARO. They describe what operation to perform on data. This chapter covers all built-in actions and how to use them effectively.

## Action Categories

ARO actions are organized by their **semantic role** - the direction of data flow:

| Role | Direction | Purpose |
|------|-----------|---------|
| REQUEST | External → Internal | Bring data into the feature set |
| OWN | Internal → Internal | Transform data within the feature set |
| RESPONSE | Internal → External | Send results back |
| EXPORT | Internal → External | Publish or persist data |

## REQUEST Actions

These actions bring data from external sources into your feature set.

### Extract

Pull data from a structured source:

```aro
Extract the <user-id> from the <pathParameters: id>.
Extract the <body> from the <request: body>.
Extract the <email> from the <user: email>.
Extract the <items> from the <order: lineItems>.
```

**Common Sources:**
- `<pathParameters: name>` - URL path parameters
- `<queryParameters: name>` - Query string parameters
- `<request: body>` - Request body
- `<request: headers.Name>` - HTTP headers (there is no top-level `headers` object)
- `<event: ...>` - Event data
- Any variable with properties

#### List Element Access

Extract specific elements from lists using result specifiers:

```aro
(* Split a string and access parts *)
Split the <parts> from the <csv-line> by /,/.
Extract the <first-part: first> from the <parts>.
Extract the <last-part: last> from the <parts>.

(* Numeric index (0 = last, 1 = second-to-last) *)
Extract the <item: 0> from the <list>.    (* last element *)
Extract the <item: 1> from the <list>.    (* second-to-last *)

(* Range - extract consecutive elements *)
Extract the <subset: 2-5> from the <list>.

(* Pick - extract specific elements *)
Extract the <selection: 0,3,7> from the <list>.
```

| Specifier | Returns |
|-----------|---------|
| `first` | First element |
| `last` | Last element |
| `0` | Last element (reverse indexing) |
| `n` | Element at position (count - 1 - n) |
| `2-5` | Array of elements 2, 3, 4, 5 |
| `0,2,4` | Array of elements at indices 0, 2, 4 |

### Retrieve

Fetch data from a repository or data store:

```aro
Retrieve the <user> from the <user-repository>.
Retrieve the <user> from the <user-repository> where <id> is <user-id>.
Retrieve the <orders> from the <order-repository> where <status> is "pending".
Retrieve the <products> from the <product-repository> where <category> is <category>.
```

The `where` field is a **bracketed variable**. `is` (or `=`) matches for
equality; `==`, `!=`, `<`, `<=`, `>`, `>=`, `in`, `between`, `contains`,
`starts with`, `ends with` and `matches` are the other operators, and predicates
chain with `and` / `or`.

> On a repository `Retrieve`, a *single* non-equality predicate is currently
> matched on equality
> ([#565](https://git.ausdertechnik.de/arolang/aro/-/issues/565)). Retrieve
> everything and `Filter` when you need `>` or `<` on stored records.

**With Conditions:**
```aro
Retrieve the <user> from the <user-repository>
    where <email> == <email> and <active> == true.
```

### Request

Make HTTP requests with full control over method, headers, body, and timeout:

```aro
(* Simple GET request *)
Request the <response> from the <api-url>.

(* POST request *)
Request the <result> to the <api-url> with <data>.

(* With config object for custom headers, method, timeout *)
Request the <response> from the <api-url> with {
    method: "POST",
    headers: { "Content-Type": "application/json", "Authorization": "Bearer token" },
    body: <data>,
    timeout: 60
}.
```

**Config options:** `method` (GET/POST/PUT/DELETE/PATCH), `headers` (map), `body` (string/map), `timeout` (seconds).

### Read

Read from files:

```aro
Read the <content> from the <file: "./data.txt">.
Read the <config: JSON> from the <file: "./config.json">.
Read the <data: bytes> from the <file: "./image.png">.
```

### Parse

Parse structured data:

```aro
Parse the <config: JSON> from the <json-string>.
Parse the <data: XML> from the <xml-string>.
Parse the <date> from the <date-string>.
```

## OWN Actions

These actions create or transform data within your feature set.

### Create

Create new data structures:

```aro
Create the <user> with <user-data>.
Create the <response> with { message: "Success", code: 200 }.
Create the <order> with {
    items: <items>,
    total: <total>,
    customer: <customer-id>
}.
```

### Compute

Perform calculations. The **qualifier** names the operation; the base name is
the variable it binds to:

```aro
Compute the <total: sum> from the <amounts>.
Compute the <password-hash: hash> from the <password>.
Compute the <mean: avg> from the <values>.
Compute the <tax> from <subtotal> * 0.19.
```

With neither a qualifier nor an expression, `Compute` falls through to
`identity` and binds its input unchanged — `Compute the <total> for the
<items>.` quietly binds the whole list rather than summing it. An
*unrecognised* qualifier is a different matter: the qualifier namespace is
closed, so `<total: grand-sum>` is a check-time error, naming the closest
built-in when there is one. See [Computations](Guide-Computations) for the full
set.

### Transform

Convert a value to another type, or render a template. The conversion comes
from the **result qualifier** — `string`, `int` / `integer`, `double` /
`float`, `bool` / `boolean`, `json`; anything else is `identity`, which hands
the value back unchanged:

```aro
Transform the <count-text: string> from the <count>.
Transform the <quantity: int> from the <raw-quantity>.
Transform the <payload: JSON> from the <record>.
```

When the object is `<template: path>`, `Transform` renders that template
instead (see [ARO-0050](https://github.com/arolang/aro/blob/main/Proposals/ARO-0050-template-engine.md)):

```aro
Transform the <page> from the <template: user.html>.
```

`Transform` takes `from`, `into` and `to`. It has no patch clause — to merge
fields onto a record you are holding, use `Merge`:

```aro
Merge the <updated-user> from the <user> with { status: "active" }.
```

### Validate

Validate evaluates a condition (or checks a value) and binds a **new** result
variable you can branch on — it never rebinds the value being checked:

```aro
Validate the <data-valid> for <user-data>.
Validate the <qty-check> for <quantity> > 0.
Validate the <name-check> for <first-name> == "John".
```

Branch on the result with a `when` guard:

```aro
Validate the <input-valid> for <input>.
Return a <BadRequest: status> for the <invalid: input> when <input-valid> == false.
```

### Compare

Compare two values into a **new** result — `Compare` never rebinds either
operand, which immutability would not allow:

```aro
Compare the <hash-check> from the <password-hash> against the <stored-hash>.
Compare the <signature-check> from the <signature> against the <expected-signature>.
Compare the <ordering> from the <version> against the <minimum-version>.
```

The result carries two qualifiers — `<result: matches>` is the boolean,
`<result: result>` is `equal` / `less` / `greater`:

```aro
Return an <Unauthorized: status> for the <login> when <hash-check: matches> is false.
```

> The older two-operand spelling `Compare the <a> against the <b>.` parses but
> fails at runtime; it tried to rebind its own first operand (GitLab #469).

### Collection Actions

Filter, project, order, group and aggregate a collection without writing a loop.
Each binds a new collection, so stages chain by name:

```aro
Filter the <active> from the <users> where <status> is "active" and <tier> is "premium".
Map    the <names> from the <users> with name.
Sort   the <ranked> from the <users> by "score" descending.
Group  the <country-groups> from the <users> by "country".
Reduce the <total> from the <orders> with sum(<amount>).
Reverse the <newest-first> for the <ordered>.
```

`Sort` on a list of records **requires** the `by` clause — sorting one without a
key is an error, not a pass-through. `Map` takes a field *name*, not a
per-element expression; for a per-element computation use `for each`
(see [Control Flow](Guide-Control-Flow)).

Full surface: [Data Pipelines](Guide-Data-Pipelines).

### Set

Assign a value:

```aro
Set the <status> to "active".
Set the <count> to 0.
Set the <timestamp> to <current-time>.
```

### Configure

Set configuration values:

```aro
Configure the <timeout> with 30.
Configure the <retry-limit> with 3.
Configure the <debug-mode> with true.
```

## RESPONSE Actions

These actions send results back from your feature set.

### Return

Return a result with status:

```aro
(* Success responses *)
Return an <OK: status> with <data>.
Return a <Created: status> with <resource>.
Return a <NoContent: status> for the <deletion>.
Return an <Accepted: status> for the <async-operation>.

(* Error responses *)
Return a <BadRequest: status> with <errors>.
Return a <NotFound: status> for the <missing: resource>.
Return a <Forbidden: status> for the <unauthorized: access>.
Return an <Unauthorized: status> for the <invalid: credentials>.
```

**Status Codes:**

Only the names below map to an HTTP code. Any other name (`UnprocessableEntity`,
`TooManyRequests`, `InternalError`) is accepted syntactically and falls through
to **200 OK** — check the spelling when a response comes back `200` unexpectedly.

| Status | HTTP Code | Use Case |
|--------|-----------|----------|
| OK | 200 | Successful GET, PUT, PATCH |
| Created | 201 | Successful POST creating resource |
| Accepted | 202 | Async operation started |
| NoContent | 204 | Successful DELETE |
| BadRequest | 400 | Invalid input |
| Unauthorized | 401 | Missing/invalid auth |
| Forbidden | 403 | Insufficient permissions |
| NotFound | 404 | Resource not found |
| Conflict | 409 | Resource conflict |
| Error (or ServerError) | 500 | Server error |

### Throw

Throw an error:

```aro
Throw a <ValidationError> for the <invalid: input>.
Throw a <NotFoundError> for the <missing: user>.
Throw an <AuthenticationError> for the <invalid: token>.
```

## EXPORT and RESPONSE Actions

These actions publish data or send it to external systems. Their declared roles
do not divide the way the names read: only `Publish` and `Emit` are EXPORT.
`Store`, `Log`, `Send`, `Write` and `Notify` declare **RESPONSE**, and `Delete`
declares OWN.

That mismatch is deliberate rather than a typo — roles drive data-flow analysis,
so changing one changes behaviour. It is recorded in
[ARO-0004 §2.4](https://github.com/arolang/aro/blob/main/Proposals/ARO-0004-actions.md).
`aro actions` prints the live table.

### Store

Save to a repository:

```aro
Store the <user> into the <user-repository>.
Store the <order> into the <order-repository>.
Store the <log-entry> into the <audit-log>.
```

To patch a record that is already stored, `Update … into` rewrites it in place
instead of a `Retrieve` → `Merge` → `Store` round trip:

```aro
Create the <patch> with { id: <user-id>, name: <new-name> }.
Update the <patch> into the <user-repository> where <id> is <user-id>.
```

### Publish

Make a variable visible to other feature sets:

```aro
Publish as <current-user> <user>.
Publish as <app-config> <config>.
Publish as <connection-pool> <pool>.
```

Two conditions gate the read, and both are enforced by the runtime:

1. **Same business activity.** The reader's activity must equal the publisher's
   (an empty activity on either side passes — that is how framework lookups
   work). A reader in a different activity gets a named error:

   ```
   Variable 'user-config' is not accessible from 'Ready Handler': it was published in 'Order Service'
   ```

2. **The publishing execution's lifetime.** The symbol is dropped when the
   publishing feature set returns, on the success, default and error paths
   alike. `Application-Start` and `Application-End` are the exception: what they
   publish lives for the whole process, which is where application-wide
   configuration belongs.

A feature set also only publishes when it actually *runs* — an activity nothing
triggers never executes its `Publish as`. See
[Feature Sets](Guide-Feature-Sets) and `Examples/Scoping` for worked cases.

### Log

Write to logs:

```aro
Log "User logged in" to the <console>.
Log <error> to the <console>.
Log <details> to the <audit-log>.
```

### Send

Send data to external destinations:

```aro
Send the <email> to the <user: email>.
Send the <notification> to the <push-service>.
Send the <message> to the <queue>.
Send the <data> to the <connection>.
```

### Emit

Emit domain events:

```aro
Emit a <UserCreated: event> with <user>.
Emit an <OrderPlaced: event> with <order>.
Emit a <PaymentProcessed: event> with <payment>.
```

### Write

Write to files:

```aro
Write the <content> to the <file: "./output.txt">.
Write the <data: JSON> to the <file: "./data.json">.
```

### Delete

Remove data:

```aro
Delete the <user> from the <user-repository> where <id> is <user-id>.
Delete the <temp-file> from the <filesystem> where <path> is "./temp.txt".
Delete the <sessions> from the <session-repository> where <expired> is true.
```

### Notify

Send a notification to a recipient. Works with single objects or collections — when given a collection, dispatches one notification per item:

```aro
(* Single recipient *)
Notify the <user> with "Your order has been shipped.".

(* Collection dispatch - one notification per subscriber *)
Notify the <subscribers> with "System maintenance tonight.".
```

Notification handlers use the `NotificationSent Handler` pattern:

```aro
(Send Welcome Email: NotificationSent Handler) {
    Extract the <user> from the <event: user>.
    Send the <email> to the <user: email>.
    Return an <OK: status> for the <notification>.
}
```

**Handler Guards:**

Add a `when` clause to filter which recipients trigger the handler. The recipient's fields are available directly in the condition:

```aro
(* Only handle adults *)
(Send Adult Content: NotificationSent Handler) when <age> >= 18 {
    Extract the <user> from the <event: user>.
    Log "Notified adult user" to the <console>.
    Return an <OK: status> for the <notification>.
}

(* Only handle premium users *)
(Send Premium Alert: NotificationSent Handler) when <tier> = "premium" {
    Extract the <user> from the <event: user>.
    Send the <priority-email> to the <user: email>.
    Return an <OK: status> for the <notification>.
}
```

If the guard condition is false, the handler is silently skipped.

## Choosing Between Store, Emit, and Publish

Three actions make data available outside your feature set. Use this guide to pick the right one:

### Decision Matrix

```
┌─────────────────────────────────────────────────────────┐
│  Do you need to...                                      │
├─────────────────────────────────────────────────────────┤
│  Persist data for later retrieval?      → Use Store   │
│  Trigger handlers in other feature sets? → Use Emit   │
│  Share a value without triggering logic? → Use Publish│
└─────────────────────────────────────────────────────────┘
```

### Comparison

| Aspect | Store | Emit | Publish |
|--------|-------|------|---------|
| **Target** | Repository | Event bus | Published-symbol registry |
| **Triggers** | Repository observers | Event handlers | Nothing |
| **Data lifespan** | Persistent (app lifetime) | Transient (handler execution) | The publishing execution (app lifetime only from `Application-Start`) |
| **Visible to** | Any feature set | Matching handlers | Feature sets in the same business activity |
| **Access pattern** | `Retrieve` later | `Extract` in handler | Direct variable access |
| **Use case** | CRUD data, audit logs | Reactive workflows, sagas | Shared config, singletons |

### When to Use Each

**Store** - Data you need to query later:
- User records, orders, messages
- Audit logs
- Any data that needs filtering or retrieval

**Emit** - Reactive communication between feature sets:
- Domain events (UserCreated, OrderPlaced)
- Triggering side effects (send email, update inventory)
- Building event chains/sagas

**Publish** - Rarely needed; shared computed values:
- Application configuration loaded once
- Connection pools or service instances
- Values needed by multiple feature sets without triggering logic

### Anti-patterns

**Using Emit for persistence:**

```aro
(* BAD - events are transient *)
Emit a <UserData: event> with <user>.
(* Later: can't retrieve user data *)

(* GOOD - store for persistence *)
Store the <user> into the <user-repository>.
```

**Using Publish for reactive communication:**

```aro
(* BAD - no handler triggered *)
Publish as <new-user> <user>.

(* GOOD - triggers handlers *)
Emit a <UserCreated: event> with <user>.
```

> For the statement-level reference on each of these, see
> [Reference: Actions](Reference-Actions).

## Terminal Actions

These actions enable interactive terminal UIs.

### Prompt

Ask the user for text input:

```aro
Prompt the <name> for "Enter your name: ".
Prompt the <password> for "Password: ".
Prompt the <answer> for <question>.
```

### Select

Present a selection menu and capture the choice:

```aro
Create the <colors> with ["Red", "Green", "Blue"].
Select the <color> from the <colors> with "Choose a color".

Create the <actions> with ["View", "Edit", "Delete"].
Select the <action> from the <actions> with "What would you like to do?".
```

### Clear

Clear the terminal screen:

```aro
Clear the <screen> for the <terminal>.
```

Use `Clear` to refresh the display between menu screens or after displaying output.

**Full terminal menu example:**

```aro
(Application-Start: Task Manager) {
    Create the <tasks> with [].
    Keepalive the <application> for the <events>.
    Return an <OK: status> for the <startup>.
}

(Show Menu: Application Handler) {
    Clear the <screen> for the <terminal>.
    Create the <menu-items> with ["Add Task", "List Tasks", "Exit"].
    Select the <choice> from the <menu-items> with "Task Manager".
    Return an <OK: status> with <choice>.
}
```

## Service Actions

These actions interact with runtime services.

### Start

Start a service. The service is configured with the `with` clause:

```aro
Start the <http-server> with <contract>.
Start the <file-monitor> with "./uploads".
Start the <socket-server> with { port: 9000 }.
```

### Stop

Stop a service:

```aro
Stop the <http-server> with <application>.
Stop the <file-monitor> with <application>.
```

### Watch (File Monitoring)

Directory monitoring is driven by a file-monitor service. Start it with the path to
watch, then handle the resulting file-system events in a `File Event Handler`
feature set whose *name* contains `created`, `modified` or `deleted` — that name
is what selects which events reach it, and a handler named anything else never
runs (see [Events](Guide-Events)):

```aro
Start the <file-monitor> with "./uploads".
```

### Listen

Register a listener for incoming events or connections:

```aro
Listen the <event-listener> for the <events: eventname>.
Listen the <port-listener> for the <port: port-number>.
```

### Connect

Connect to a service:

```aro
Connect the <database> to the <host> with { port: 5432 }.
Connect the <cache> to the <redis-address>.
```

### Close

Close connections:

```aro
Close the <database-connections> from the <pool>.
Close the <connection> with <session>.
```

### Call

Make API calls:

```aro
Call the <result> via <UserAPI: POST /users> with <user-data>.
Call the <response> via <PaymentAPI: POST /charge> with <payment>.
```

### Broadcast

Send to all connections:

```aro
Broadcast the <message> to the <socket-server>.
```

## Action Patterns

### Extract-Process-Return

Common pattern for request handlers:

```aro
(* openapi.yaml maps POST /users -> operationId: createUser *)
(createUser: User API) {
    (* Extract *)
    Extract the <user-data> from the <request: body>.

    (* Process *)
    Validate the <data-valid> for <user-data>.
    Create the <user> with <user-data>.
    Store the <user> into the <user-repository>.

    (* Return *)
    Return a <Created: status> with <user>.
}
```

### Retrieve-Transform-Return

Pattern for GET requests:

```aro
(* openapi.yaml maps GET /users/{id} -> operationId: getUser *)
(getUser: User API) {
    (* Retrieve *)
    Extract the <user-id> from the <pathParameters: id>.
    Retrieve the <user> from the <user-repository> where <id> is <user-id>.

    (* Transform (optional) *)
    Transform the <user-dto> from the <user>.

    (* Return *)
    Return an <OK: status> with <user-dto>.
}
```

### Extract-Emit Pattern

Pattern for event-driven updates:

```aro
(* openapi.yaml maps POST /orders -> operationId: createOrder *)
(createOrder: Order API) {
    Extract the <order-data> from the <request: body>.
    Create the <order> with <order-data>.
    Store the <order> into the <order-repository>.

    (* Emit for other handlers *)
    Emit an <OrderCreated: event> with <order>.

    Return a <Created: status> with <order>.
}
```

## Next Steps

- [Variables and Data Flow](Guide-Variables) - How data flows through actions
- [Control Flow](Guide-Control-Flow) - Conditional execution
- [Events](Guide-Events) - Event-driven patterns

