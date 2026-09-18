# Statements Reference

This document provides a complete reference for all statement types in ARO.

## ARO Statement

The fundamental statement type following the Action-Result-Object pattern.

### Syntax

```
Action [article] <result> preposition [article] <object> [modifiers].
```

### Components

| Component | Required | Description |
|-----------|----------|-------------|
| Action | Yes | Plain action verb (no angle brackets) |
| Article | No | a, an, or the |
| Result | Yes | Output variable |
| Preposition | Yes | Relationship word |
| Object | Yes | Input/target |
| Modifiers | No | where, with, on, when clauses |

### Examples

```aro
Extract the <user-id> from the <request: parameters>.
Create a <user> with <user-data>.
Return an <OK: status> for the <request>.
Store the <order> into the <order-repository>.
Retrieve the <user> from the <repository> where <id> is <user-id>.
Start the <http-server> with <Contract>.
```

### Namespaced Actions

The action may carry a namespace. `Application.<Name>` calls a user-defined
action — a feature set whose business activity is exactly `Action`
(ARO-0081). A plugin handle works the same way (`Markdown.ToHTML`).

```aro
(DoubleValue: Action takes <number>) {
    Extract the <n> from the <input: number>.
    Compute the <doubled> from <n> * 2.
    Return an <OK: status> with { doubled: <doubled> }.
}

(* Call site — the same shape as any other action *)
(Application-Start: Demo) {
    Application.DoubleValue the <result> from 21.
    Extract the <answer> from the <result: doubled>.
    Log <answer> to the <console>.
    Return an <OK: status> for the <startup>.
}
```

See [User-Defined Actions](Guide-User-Defined-Actions) for the full surface.

## Publish Statement

Makes a variable globally accessible across feature sets.

### Syntax

```
Publish as <alias> <variable>.
```

### Components

| Component | Description |
|-----------|-------------|
| alias | Name to publish under |
| variable | Variable to publish |

### Example

```aro
Read the <config> from the <file: "./config.json">.
Publish as <app-config> <config>.
```

## Guarded Statement (when)

Conditionally executes a statement based on a condition. If the condition is false, the statement is skipped.

### Syntax

```
Action the <result> preposition the <object> when <condition>.
```

### Conditions

| Condition | Description |
|-----------|-------------|
| `<var> is <value>` | Equality |
| `<var> is not <value>` | Inequality |
| `<var> is empty` | Null/empty check |
| `<var> is not empty` | Has value |
| `<var> exists` | Value exists |
| `<var> is null` | Null check |
| `<var> > <value>` | Greater than |
| `<var> < <value>` | Less than |
| `<var> >= <value>` | Greater or equal |
| `<var> <= <value>` | Less or equal |
| `<var> is a <Type>` | Type check (`<value> is a String`) |
| `<var> contains <value>` | Membership / substring |
| `<var> matches /re/` | Regex match |
| `<cond1> and <cond2>` | Both true |
| `<cond1> or <cond2>` | Either true |
| `not <cond>` | Negation |

> A repository `Retrieve` that matches nothing binds an empty list, so
> `is empty` — not `is null` — is the guard that fires on a miss.

### Examples

```aro
(* Return not found only when user is empty *)
Return a <NotFound: status> for the <missing: user> when <user> is empty.

(* Send notification only when user has email *)
Send the <notification> to the <user: email> when <user: email> exists.

(* Log admin access only for admins *)
Log <admin-access> to the <audit> when <user: role> is "admin".

(* Early exit on invalid input *)
Return a <BadRequest: status> for the <invalid: amount> when <amount> <= 0.

(* Combined conditions *)
Grant the <access> for the <user> when <user: active> is true and <user: verified> is true.
```

### Usage Pattern

```aro
(* openapi.yaml maps PUT /users/{id} -> operationId: updateUser *)
(updateUser: User API) {
    Extract the <user-id> from the <pathParameters: id>.
    Extract the <updates> from the <request: body>.

    (* Early exit guards *)
    Return a <BadRequest: status> for the <missing: id> when <user-id> is empty.
    Return a <BadRequest: status> for the <missing: data> when <updates> is empty.

    (* Continue with valid input *)
    Retrieve the <user> from the <user-repository> where <id> is <user-id>.
    Return a <NotFound: status> for the <missing: user> when <user> is empty.

    Transform the <updated-user> from the <user> with <updates>.
    Store the <updated-user> into the <user-repository>.
    Return an <OK: status> with <updated-user>.
}
```

A feature set is never named after a route — ARO is contract-first, so the name
is the `operationId` and `openapi.yaml` holds the method and path.

## Match Statement

Pattern matching for multiple cases.

### Syntax

```
match <variable> {
    case <value1> {
        (* statements *)
    }
    case <value2> {
        (* statements *)
    }
    otherwise {
        (* fallback statements *)
    }
}
```

### Case with Guard

```
match <variable> {
    case <value> where <condition> {
        (* statements *)
    }
}
```

### Example

```aro
match <status> {
    case "pending" {
        Log "Order is pending" to the <console>.
    }
    case "shipped" {
        Log "Order has shipped" to the <console>.
        Emit an <OrderShipped: event> with <order>.
    }
    case "delivered" {
        Log "Order delivered" to the <console>.
        Emit an <OrderDelivered: event> with <order>.
    }
    otherwise {
        Log "Unknown status" to the <console>.
    }
}
```

### Pattern Matching with Guards

```aro
match <user: subscription> {
    case <premium> where <user: credits> > 0 {
        Grant the <premium-features> for the <user>.
        Deduct the <credit> from the <user: account>.
    }
    case <premium> {
        Notify the <user> with <low-credits>.
        Grant the <basic-features> for the <user>.
    }
    case <basic> {
        Grant the <basic-features> for the <user>.
    }
    otherwise {
        Redirect the <user> to the <subscription-page>.
    }
}
```

## Iteration Statements

### For-Each

Visits every element of a collection, binding it for the duration of the block
(ARO-0002 §4.1). The loop variable is scoped to the body and immutable.

```
for each <item> in <collection> { ... }
for each <item> in <collection> where <condition> { ... }
for each <item> at <index> in <collection> { ... }
```

`at` binds a zero-based index. `where` filters elements as they are visited —
the body simply does not run for the ones that fail.

```aro
(Process Order: E-Commerce) {
    Retrieve the <items> from the <order-repository>.

    for each <item> in <items> {
        Log <item: sku> to the <console>.
    }

    for each <item> in <items> where <item: available> is true {
        Emit a <ItemReserved: event> with <item>.
    }

    for each <item> at <position> in <items> {
        Log <position> to the <console>.
    }

    Return an <OK: status> for the <order>.
}
```

### Parallel For-Each

Runs the iterations concurrently. Completion order is non-deterministic, so the
body must not depend on the order in which elements finish (ARO-0002 §4.2).

```
parallel for each <item> in <collection> { ... }
parallel for each <item> in <collection> with <concurrency: 4> { ... }
```

`with <concurrency: N>` bounds how many iterations are in flight at once — the
knob to reach for when the body calls a rate-limited external service.

### While

Repeats a block while its condition holds; `break.` leaves the innermost loop.

```aro
Compute the <n> from 1.
while <n> <= 3 {
    Log <n> to the <console>.
    Compute the <n> from <n> + 1.
}
```

## Return Statement

Exits the feature set with a response.

### Syntax

```
Return [article] <status> [with <data>] [for <context>].
```

### Status Codes

| Status | HTTP Code | Usage |
|--------|-----------|-------|
| `OK` (or `Success`) | 200 | Successful request |
| `Created` | 201 | Resource created |
| `Accepted` | 202 | Async operation started |
| `NoContent` | 204 | Success, no body |
| `BadRequest` (or `Invalid`) | 400 | Invalid input |
| `Unauthorized` | 401 | Auth required |
| `Forbidden` | 403 | Access denied |
| `NotFound` | 404 | Not found |
| `Conflict` | 409 | Resource conflict |
| `Error` (or `ServerError`) | 500 | Server error |

> These are the status names the runtime maps to HTTP codes. Any other name
> (e.g. `UnprocessableEntity`, `TooManyRequests`) is accepted syntactically but
> falls through to `200 OK`.

### Examples

```aro
Return an <OK: status> with <data>.
Return a <Created: status> with <resource>.
Return a <NoContent: status> for the <deletion>.
Return a <BadRequest: status> with <validation: errors>.
Return a <NotFound: status> for the <missing: user>.
Return a <Forbidden: status> for the <unauthorized: access>.
```

## Comment

Adds documentation to code.

### Syntax

```
(* comment text *)
// comment to end of line
```

Block comments do **not** nest — the first `*)` closes the comment.

### Examples

```aro
(* This is a single-line comment *)

(*
   This is a
   multi-line comment
*)

// A line comment runs to the end of the line

(Process Order: Order Processing) {
    (* Extract order data from request *)
    Extract the <order-data> from the <request: body>.

    (* Validate before processing *)
    Validate the <order-data> for the <order-schema>.

    (* Store and return *)
    Store the <order> into the <repository>.
    Return a <Created: status> with <order>.
}
```

## Where Clause

Filters data in repository retrieval and deletion, and in the collection
actions (`Filter`, `Reduce`, `for each`). The field name must be **bracketed**
(`<field>`); an unbracketed field is a syntax error.

### Syntax

```
... where <field> <operator> <value>
... where <predicate> and <predicate>
... where ( <predicate> or <predicate> ) and <predicate>
... where <field> between <low> and <high>
```

### Operators

| Operator | Description | Example |
|----------|-------------|---------|
| `is`, `=`, `==` | Equality | `<status> is "active"` |
| `is not`, `!=` | Inequality | `<role> is not "guest"` |
| `<`, `<=`, `>`, `>=` | Comparison | `<age> >= 18` |
| `in` | Set membership | `<status> in "pending,processing"` |
| `not in` | Set exclusion | `<status> not in <excluded>` |
| `between` | Inclusive range | `<price> between 10 and 100` |
| `contains` | Substring | `<name> contains "test"` |
| `starts with` | Prefix | `<email> starts with "admin"` |
| `ends with` | Suffix | `<file> ends with ".pdf"` |
| `matches` | Regex | `<email> matches /^admin@/i` |

Predicates chain with `and` and `or`; `and` binds tighter, and parentheses
group explicitly (ARO-0018 §2.2). `between lo and hi` is inclusive and desugars
to two comparisons — the `and` after `lo` belongs to `between`, so the
predicate still chains. A malformed clause (unknown operator, dangling `and`,
unclosed parenthesis) is a check-time error naming the clause.

### Examples

```aro
Retrieve the <user> from the <repository> where <id> is <user-id>.
Retrieve the <orders> from the <repository> where <status> is "pending".
Retrieve the <users> from the <repository> where <role> is "admin" and <active> is true.
Filter the <big-paid> from the <orders> where <status> is "paid" and <qty> > 2.
Filter the <either> from the <orders> where (<status> is "open" or <qty> > 4) and <id> > 0.
Filter the <mid> from the <orders> where <qty> between 2 and 4.
Delete the <sessions> from the <repository> where <userId> is <user-id>.
```

Two narrowings:

- `Delete … where` keeps exactly **one** predicate — repository deletes address
  rows by a single field/value pair, and a compound condition is rejected by
  `aro check`. Chain single-predicate deletes, or `Filter` what should remain
  and store it back.
- On a repository `Retrieve`, a **single** predicate is currently matched on
  equality whatever operator you write
  ([#565](https://git.ausdertechnik.de/arolang/aro/-/issues/565)). Chained
  predicates and the `Filter` action honour the operator, so
  `Filter … where <amount> > 1000` is the reliable spelling today.

## With Clause

Provides additional data or parameters.

### Syntax

```
... with <variable>
... with <object-literal>
... with <string-literal>
```

### Examples

```aro
Create the <user> with <user-data>.
Create the <config> with { debug: true, port: 8080 }.
Transform the <updated> from the <user> with <updates>.
Send the <message> to the <connection> with "Hello, World!".
Log "Application started" to the <console>.
```

## On Clause

`on` is a preposition indicating location or attachment. There is **no**
`on port` construct — network ports are passed in a `with { port: N }` object.

### Syntax

```
Action the <result> on the <object> [with <config>].
```

### Examples

```aro
(* Attach a listener to a stream / channel *)
Listen the <keyboard> to the <stdin>.

(* Start a socket server — port comes from the with-object *)
Start the <socket-server> with { port: 9000 }.

(* Connect a socket client — port comes from the with-object *)
Connect the <conn> to the <host> with { port: 5432 }.

(* The HTTP server port comes from openapi.yaml, via <Contract> *)
Start the <http-server> with <Contract>.
```

## When Clause

Conditionally executes a statement.

### Syntax

```
Action the <result> preposition the <object> when <condition>.
```

### Examples

```aro
Return a <NotFound: status> for the <user> when <user> is empty.
Log "Low stock" to the <console> when <stock> < 10.
Send the <alert> to the <admin: email> when <errors> > <threshold>.
```

## Statement Order

Statements *start* in source order, and a `Return` ends the feature set — no
statement after it runs. What they do not necessarily do is *finish* in source
order: a value-producing action may return a future that is forced at the first
read of its result, so two independent statements overlap (ARO-0088). Effects —
`Log`, `Store`, `Emit`, `Send`, `Publish`, `Return`, `Write` — never defer, so
observable output stays in the order you wrote it. Set `ARO_NO_DEFER=1` to
disable deferral entirely when you suspect an ordering bug. See
[Concurrency](Guide-Concurrency) for the full model.

The order below is therefore the order you read and reason in:

```aro
(Process Request: Handler) {
    (* 1. First *)
    Extract the <data> from the <request: body>.

    (* 2. Second *)
    Validate the <data> for the <schema>.

    (* 3. Third *)
    Create the <result> with <data>.

    (* 4. Fourth *)
    Store the <result> into the <repository>.

    (* 5. Fifth - ends execution *)
    Return a <Created: status> with <result>.

    (* Never executed - after return *)
    Log "This won't run" to the <console>.
}
```

## Statement Termination

All statements end with a period (`.`):

```aro
(* Correct *)
Extract the <data> from the <request>.
Return an <OK: status> with <data>.

(* Incorrect - missing period *)
Extract the <data> from the <request>
```

Match blocks use braces without periods on closing brace:

```aro
match <status> {
    case "active" {
        Return an <OK: status>.  (* Period on inner statement *)
    }
}  (* No period on closing brace *)
```
