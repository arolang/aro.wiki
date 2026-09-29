# Feature Sets

Feature sets are the primary organizational unit in ARO. They group related statements that work together to accomplish a business goal.

## Defining Feature Sets

A feature set consists of a name, business activity, and body:

```aro
(Feature Name: Business Activity) {
    (* statements *)
}
```

### Naming Guidelines

**Feature Set Name** - Describes what the feature does:
- Use action-oriented names: `Create User`, `Calculate Total`, `Send Notification`
- Be specific: `Validate Email Format` not just `Validate`
- Use business terminology: `Process Refund`, `Approve Order`

**Business Activity** - Describes the domain context:
- Use noun phrases: `User Management`, `Order Processing`
- Group related features: All user features might use `User API`
- Be consistent across your application

### Examples

```aro
(Create User Account: User Management) { ... }
(Validate User Credentials: Authentication) { ... }
(Process Payment: Order Processing) { ... }
(Send Order Confirmation: Notifications) { ... }
(Calculate Shipping Cost: Shipping) { ... }
```

## Feature Set Categories

### Application Lifecycle

These special feature sets manage the application lifecycle:

```aro
(* Entry point - exactly one per application *)
(Application-Start: My Application) {
    Log "Starting..." to the <console>.
    Keepalive the <application> for the <events>.
    Return an <OK: status> for the <startup>.
}

(* Called on graceful shutdown - optional, at most one *)
(Application-End: Success) {
    Log "Shutting down..." to the <console>.
    Return an <OK: status> for the <shutdown>.
}

(* Called on error - optional, at most one *)
(Application-End: Error) {
    Extract the <error> from the <shutdown: error>.
    Log <error> to the <console>.
    Return an <OK: status> for the <error-handling>.
}
```

### HTTP Route Handlers (Contract-First)

ARO uses **contract-first** HTTP development. Routes are defined in `openapi.yaml`, and feature sets are named after `operationId` values:

**openapi.yaml:**
```yaml
openapi: 3.0.3
info:
  title: User API
  version: 1.0.0

paths:
  /users:
    get:
      operationId: listUsers
    post:
      operationId: createUser
  /users/{id}:
    get:
      operationId: getUser
    put:
      operationId: updateUser
    delete:
      operationId: deleteUser
```

**handlers.aro:**
```aro
(* GET /users *)
(listUsers: User API) {
    Retrieve the <users> from the <user-repository>.
    Return an <OK: status> with <users>.
}

(* POST /users *)
(createUser: User API) {
    Extract the <user-data> from the <request: body>.
    Create the <user> with <user-data>.
    Store the <user> into the <user-repository>.
    Return a <Created: status> with <user>.
}

(* GET /users/{id} *)
(getUser: User API) {
    Extract the <user-id> from the <pathParameters: id>.
    Retrieve the <user> from the <user-repository> where <id> is <user-id>.
    Return an <OK: status> with <user>.
}

(* PUT /users/{id} *)
(updateUser: User API) {
    Extract the <user-id> from the <pathParameters: id>.
    Extract the <updates> from the <request: body>.
    Update the <updates> into the <user-repository> where <id> is <user-id>.
    Retrieve the <user> from the <user-repository> where <id> is <user-id>.
    Return an <OK: status> with <user>.
}

(* DELETE /users/{id} *)
(deleteUser: User API) {
    Extract the <user-id> from the <pathParameters: id>.
    Delete the <user> from the <user-repository> where <id> is <user-id>.
    Return a <NoContent: status> for the <deletion>.
}
```

`Update … into … where` patches a stored record in place. Merging a patch onto a
value you are already holding is `Merge the <updated-user: user> with <updates>.`
— `Transform` has no patch clause at all; its result qualifier picks a type
conversion (`<n: int>`, `<s: string>`, `<j: JSON>`), and anything else is
identity.

#### Path Parameters

Access path parameters via `<pathParameters: name>`:

```aro
(* For /users/{userId}/orders/{orderId} *)
(getUserOrder: Order API) {
    Extract the <user-id> from the <pathParameters: userId>.
    Extract the <order-id> from the <pathParameters: orderId>.
    Retrieve the <order> from the <order-repository>
        where <userId> == <user-id> and <id> == <order-id>.
    Return an <OK: status> with <order>.
}
```

### Event Handlers

Feature sets with `Handler` in the business activity respond to events.

**Domain events** use `{EventName} Handler` and are raised by an `Emit`
somewhere else in the application:

```aro
(* Raised by: Emit a <UserCreated: event> with <user>. *)
(Send Welcome Email: UserCreated Handler) {
    Extract the <user> from the <event: user>.
    Send the <welcome-email> to the <user: email>.
    Return an <OK: status> for the <notification>.
}
```

The payload fields are named after what the `Emit` passed: `Emit … with <user>.`
gives `<event: user>`, and `Emit … with { user: <buyer> }.` gives `<event: user>`
too. Nothing emits an event on your behalf — storing a record does **not** raise
a `UserCreated`.

**File and socket events** are different: they use the fixed activities
`File Event Handler` and `Socket Event Handler`, and the runtime picks which
event a handler subscribes to from words in the **feature set name**.

```aro
(* File events. Name must contain "created", "modified" or "deleted". *)
(Process Created Upload: File Event Handler) {
    Extract the <path> from the <event: path>.
    Read the <content> from the <file: path>.
    Store the <content> into the <processed-repository>.
    Return an <OK: status> for the <processing>.
}

(* Socket events. Name must contain "connect", "disconnect",
   or one of "data" / "message" / "received". *)
(Handle Data Received: Socket Event Handler) {
    Extract the <received-data> from the <packet: buffer>.
    Extract the <client> from the <packet: connection>.
    Send the <received-data> to the <client>.
    Return an <OK: status> for the <packet>.
}
```

A `File Event Handler` named `Process Upload` — with none of those words in it —
compiles, passes `aro check`, and silently subscribes to nothing.

| Activity | Name must contain | Payload |
|----------|-------------------|---------|
| `File Event Handler` | `created` / `modified` / `deleted` | `<event: path>` |
| `Socket Event Handler` | `connect` | `<connection: id>`, `<connection: remoteAddress>` |
| `Socket Event Handler` | `disconnect` | `<event: connectionId>`, `<event: reason>` |
| `Socket Event Handler` | `data` / `message` / `received` | `<packet: buffer>`, `<packet: connection>` |
| `{EventName} Handler` | — | whatever the `Emit` passed |

## Feature Set Execution

### Triggering

Feature sets are normally **not called directly**. They're triggered by:

1. **Application start**: `Application-Start` runs once at startup
2. **HTTP requests**: Route handlers match incoming requests via operationId
3. **Events**: Event handlers respond to file/socket/domain events
4. **Application shutdown**: `Application-End` runs during shutdown

The one exception is a feature set whose business activity is `Action` — that
one is callable as `Application.<Name>` from anywhere. See
[User-Defined Actions](Guide-User-Defined-Actions).

A feature set whose activity matches none of these is **dead code**: nothing
ever triggers `(Load Defaults: Initialization)`, so its statements never run and
anything it publishes is never published.

### Execution Flow

Statements *start* in source order, and you read a feature set top to bottom:

```aro
(createOrder: Order Management) {
    (* 1. Extract data *)
    Extract the <order-data> from the <request: body>.

    (* 2. Validate *)
    Validate the <order-valid> for <order-data>.

    (* 3. Create order *)
    Create the <order> with <order-data>.

    (* 4. Store *)
    Store the <order> into the <order-repository>.

    (* 5. Return response *)
    Return a <Created: status> with <order>.
}
```

They do not all *finish* in that order. A value-producing action returns a
future and the program waits for it at the first read of its result, so
independent statements overlap. Effects — `Log`, `Store`, `Emit`, `Send`,
`Return` — never defer, so anything observable still happens where you wrote it.
`ARO_NO_DEFER=1` turns the overlap off, which is the quickest way to find out
whether a bug is ordering-related. See
[Concurrency](Guide-Concurrency).

### Early Returns

Use control flow to return early:

```aro
(getUser: User API) {
    Extract the <user-id> from the <pathParameters: id>.

    (* Guard the input and bail out early *)
    Return a <BadRequest: status> for the <invalid: request> when <user-id> == "".

    Retrieve the <user> from the <user-repository> where <id> is <user-id>.
    Return an <OK: status> with <user>.
}
```

> A repository `Retrieve` that matches nothing is **not** an error — it binds an
> empty list, and the handler above answers `200 {"user":[]}`. If a miss should
> be a 404, say so:
>
> ```aro
> Return a <NotFound: status> for the <user> when <user> is empty.
> ```
>
> Guard with `is empty`, not `is null`. See [Error Handling](Guide-Error-Handling)
> for what the runtime does raise on its own.

## Organizing Feature Sets

### By File

Organize related feature sets in files:

```
MyApp/
├── openapi.yaml       # API contract (required for HTTP)
├── main.aro           # Application lifecycle
├── users.aro          # User CRUD operations
├── orders.aro         # Order management
├── payments.aro       # Payment processing
└── events.aro         # Event handlers
```

### By Domain

Group by business domain:

**users.aro:**
```aro
(listUsers: User API) { ... }
(createUser: User API) { ... }
(getUser: User API) { ... }
(updateUser: User API) { ... }
(deleteUser: User API) { ... }
```

**orders.aro:**
```aro
(listOrders: Order API) { ... }
(createOrder: Order API) { ... }
(getOrder: Order API) { ... }
(updateOrderStatus: Order API) { ... }
```

### By Concern

Group by technical concern:

**events.aro:**
```aro
(Handle File Created: File Event Handler) { ... }
(Handle File Deleted: File Event Handler) { ... }
(Handle Data Received: Socket Event Handler) { ... }
(Send Welcome Email: UserCreated Handler) { ... }
```

## Cross-File Communication

### Publishing Variables

`Publish as` makes a variable available to other feature sets — but only to
those that share the **same business activity**. It is not an application-wide
global.

```aro
(* In main.aro *)
(Application-Start: Settings API) {
    Read the <config: JSON> from the <file: "./config.json">.
    Publish as <app-config> <config>.
    Start the <http-server> with <contract>.
    Keepalive the <application> for the <events>.
    Return an <OK: status> for the <startup>.
}

(* In any other file — same business activity, so <app-config> resolves *)
(getSettings: Settings API) {
    Extract the <timeout> from the <app-config: timeout>.
    Return an <OK: status> with <timeout>.
}
```

Give the handler a different activity and the request fails with

```
Variable 'app-config' is not accessible from 'Admin API': it was published in 'Settings API'
```

Note also that the publisher must actually *run*. A feature set with an activity
nothing triggers — `(Load Configuration: Initialization)` — never executes, so
its `Publish as` never happens. Application-wide configuration belongs in
`Application-Start`.

### Symbol Lifetime

Published symbols are automatically evicted when the publishing feature set completes — except for symbols published from `Application-Start` or `Application-End`, which persist for the process lifetime.

| Published from | Lifetime |
|----------------|----------|
| `Application-Start` | Entire process |
| `Application-End` | Entire process |
| HTTP handler / event handler / any other | Until that execution ends |

This means you can safely `Publish as` inside request handlers without worrying about memory accumulation. Values from the current request are cleaned up when it completes, and a fresh execution of the same handler publishes fresh values.

**Recommendation:** Publish long-lived configuration from `Application-Start`. For values that only matter during one request or handler invocation, local variables are sufficient and simpler.

## Best Practices

### Single Responsibility

Each feature set should do one thing well:

```aro
(* Good - focused on one task *)
(Validate Email Format: Validation) {
    Extract the <email> from the <input: email>.
    Validate the <email-valid> for <email>.
    Return an <OK: status> for the <validation>.
}

(* Avoid - too many responsibilities *)
(Handle User: User Management) {
    (* Don't mix validation, creation, notification, and logging *)
}
```

### Clear Naming

Names should describe the action and context:

```aro
(* Good - clear and specific *)
(Send Password Reset Email: Authentication) { ... }
(Calculate Order Subtotal: Pricing) { ... }
(Validate Credit Card Number: Payment Validation) { ... }

(* Avoid - vague or unclear *)
(Do Stuff: Things) { ... }
(Process: Handler) { ... }
```

### Consistent Structure

Follow a consistent pattern:

```aro
(featureName: Domain) {
    (* 1. Extract/validate inputs *)
    Extract the <input> from the <source>.
    Validate the <input-valid> for <input>.

    (* 2. Business logic *)
    Create the <result> with <input>.
    Transform the <output> from the <result>.

    (* 3. Side effects *)
    Store the <output> into the <repository>.

    (* 4. Return *)
    Return an <OK: status> with <output>.
}
```

## Next Steps

- [Actions](Guide-Actions) - Understanding and using actions
- [Variables and Data Flow](Guide-Variables) - Variable binding and scoping
- [Events](Guide-Events) - Event-driven programming
