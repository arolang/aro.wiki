# Error Handling

ARO has a unique approach to error handling: **the code is the error message**. You write only the happy path, and the runtime automatically generates descriptive error messages from your code.

## The Philosophy

ARO is designed for how project managers think about software: describe what should happen, not what could go wrong. Edge cases and error handling are abstracted away.

**The fundamental principle**: Every ARO statement describes the ideal outcome. When that outcome cannot be achieved, the statement itself becomes the error message.

## Security Warning

**ARO is not secure for production use.**

Error messages expose everything: variable names, values, conditions, and internal state. For example:

```aro
Retrieve the <user> from the <user-repository> where <password> = <password>.
```

If this fails, the error message will be:

```
Cannot retrieve the user from the user-repository where password = "hunter2".
```

This is by design. ARO prioritizes clarity and debugging over security.

## How It Works

### The Happy Path

In ARO, you only write the successful case:

```aro
(Get User: User API) {
    Extract the <id> from the <pathParameters: id>.
    Retrieve the <user> from the <user-repository> where <id> = <id>.
    Return an <OK: status> with <user>.
}
```

This code assumes:
- The path parameter exists
- The user can be found
- Everything works

### Automatic Error Generation

When any step fails, the runtime generates an error message from the statement:

| Statement | Generated Error |
|-----------|-----------------|
| `Extract the <id> from the <pathParameters: id>.` | `Cannot extract the id from the pathParameters: id.` |
| `Retrieve the <user> from the <user-repository> where <id> = <id>.` | `Cannot retrieve the user from the user-repository where id = 530.` |
| `Validate the <email> for the <format>.` | `Cannot validate the email for the format.` |

The runtime substitutes resolved variable values into the error message.

### Conditions in Errors

When a statement includes conditions, they appear in the error:

```aro
Retrieve the <order> from the <order-repository> where <userId> = <userId> and <status> = "pending".
```

Error:
```
Cannot retrieve the order from the order-repository where userId = 42 and status = "pending".
```

## The Error Message Is the Code

This design has a profound implication: **your code is your documentation**.

When you read an ARO statement:
```aro
Retrieve the <user> from the <user-repository> where <id> = <id>.
```

You know exactly what the error message will be. There's no separate error handling code to maintain, no error message strings to keep in sync.

The line of code says exactly what you see in your logs.

## HTTP Response Mapping

An uncaught runtime error inside an HTTP handler becomes a **500** carrying the
generated message:

```
HTTP/1.1 500 Internal Server Error
{"error":"Runtime Error: Cannot extract the thing from the nonexistent: field.\n  Feature: badExtract\n  Business Activity: E\n  Statement: <Extract> the <thing> from the <nonexistent: field>."}
```

That is the whole automatic mapping: 500, every time, whichever action failed.
`Throw` is no different — `Throw a <Forbidden: error> …` also answers 500; the
name inside the brackets does not reach the status line.

To choose a status, **return** one. `Return` is the only statement whose status
name is mapped:

```aro
(getUser: User API) {
    Extract the <id> from the <pathParameters: id>.
    Return a <BadRequest: status> with { error: "id required" } when <id> == "".

    Retrieve the <user> from the <user-repository> where <id> is <id>.
    Return a <NotFound: status> for the <user> when <user> is empty.

    Return an <OK: status> with <user>.
}
```

| Status name | HTTP |
|-------------|------|
| `OK`, `Success` | 200 |
| `Created` | 201 |
| `Accepted` | 202 |
| `NoContent` | 204 |
| `BadRequest`, `Invalid` | 400 |
| `Unauthorized` | 401 |
| `Forbidden` | 403 |
| `NotFound` | 404 |
| `Conflict` | 409 |
| `Error`, `ServerError` | 500 |
| anything else | **200** |

The last row is the trap: `Return a <ServiceUnavailable: status> with { ready: false }.`
sends `200 OK` with a body claiming failure. There is no 422 and no 503.

> **Spec note.** [ARO-0006](https://github.com/arolang/aro/blob/main/Proposals/ARO-0006-error-philosophy.md)
> specifies a richer mapping — `Extract` → 400, `Retrieve` → 404, `Validate` →
> 422, and per-status `Throw`. The runtime does not implement it yet. This page
> describes what the runtime does today.

### Retrieve does not fail on a miss

The most common surprise: a repository `Retrieve` that matches nothing binds an
**empty list**, not an error.

```aro
Retrieve the <user> from the <user-repository> where <id> is <id>.
Return an <OK: status> with <user>.
```

`GET /users/999` answers `200 {"data":[]}`. Guard with `is empty` — not
`is null` — when a miss should be a 404.

### Validate does not validate

`Validate the <email-format> for the <data: email>.` binds the value and moves
on; it does not check that the string looks like an email address. Use it as a
placeholder for a rule you enforce elsewhere (a `when` guard, a `matches`
comparison, or a plugin action), not as a working validator.

## Examples

### User Registration

```aro
(Register User: User API) {
    Extract the <data> from the <request: body>.
    Validate the <email-format> for the <data: email>.
    Validate the <password-strength> for the <data: password>.
    Create the <user> with <data>.
    Store the <user> into the <user-repository>.
    Return a <Created: status> with <user>.
}
```

Possible errors:
- `Cannot extract the data from the request: body.`
- `Cannot validate the email-format for the data: email.`
- `Cannot validate the password-strength for the data: password.`
- `Cannot create the user with { email: "bad", password: "123" }.`
- `Cannot store the user in the user-repository.`

### Payment Processing

```aro
(Process Payment: Checkout) {
    Extract the <order-id> from the <pathParameters: id>.
    Retrieve the <order> from the <order-repository> where <id> is <order-id>.
    Extract the <amount> from the <order: total>.

    Request the <charge> from the <payment-gateway> with { amount: <amount> }.
    Extract the <receipt> from the <charge: body>.

    Create the <paid> with { status: "paid" }.
    Update the <paid> into the <order-repository> where <id> is <order-id>.
    Return an <OK: status> with <receipt>.
}
```

Possible errors:
- `Cannot extract the order-id from the pathParameters: id.`
- `Cannot extract the amount from the order: total.`
- `Cannot request the charge from the payment-gateway.`

Note the shape of the update: `Update … into the <repository> where …` patches a
stored record. There is no `Update the <order: status> to "paid".` form — a
result slot is a name being bound, not a field being assigned, because bindings
are immutable.

## Why This Approach?

### Simplicity

Error handling traditionally accounts for 40-60% of code. In ARO, it's 0%. You describe what should happen, not what could go wrong.

### Perfect Error Messages

Error messages are always accurate because they ARE the code. No stale error strings, no mismatched messages.

### Project Manager Friendly

ARO code reads like requirements:
- "Retrieve the user from the repository"
- "Validate the email for the format"
- "Store the order in the database"

### Debugging Paradise

When something fails, the error tells you exactly what line failed and with what values. No stack traces to decode.

## Explicit Error Handling (Optional)

For custom behavior, ARO provides the `Throw` action:

```aro
(deleteUser: User API) {
    Extract the <id> from the <pathParameters: id>.
    Retrieve the <user> from the <user-repository> where <id> is <id>.
    Extract the <role> from the <user: role>.

    Throw a <Forbidden: error> for the <admin-deletion> when <role> == "admin".

    Delete the <removed-user> from the <user-repository> where <id> is <id>.
    Return an <OK: status> for the <deletion>.
}
```

`Throw` aborts the feature set and, over HTTP, produces a **500** — the
`Forbidden` in the brackets names the error, not the status code. When you want
a specific status, return it instead:

```aro
    Return a <Forbidden: status> with { error: "admins cannot be deleted" } when <role> == "admin".
```

That answers `403 {"error":"admins cannot be deleted"}`.

## What ARO Does Not Provide

ARO explicitly does **not** provide:

- Try-catch blocks
- Error types or hierarchies
- Error propagation control
- Circuit breakers
- Fallback values

These are implementation concerns. If you need them, handle them in the runtime/framework layer.

Retries are the exception: they are a service setting rather than a language
construct, and `Configure` sets them
([ARO-0035](https://github.com/arolang/aro/blob/main/Proposals/ARO-0035-configurable-runtime.md)).

```aro
Configure the <http-client: retries> with 3.
```

(One `Configure` per system object per feature set — a second one on the same
object trips the immutability check.)

A "fallback value" is likewise just a guard:

```aro
Get the <configured-url> from the <env: "DATABASE_URL">.
Create the <db-url> with <configured-url>.
Set the <db-url> to "postgres://localhost/app" when <configured-url> == "".
```

## Summary

| Concept | Details |
|---------|---------|
| Happy path only | Write what should happen |
| Automatic errors | Runtime generates the message from the statement |
| Values exposed | Debugging over security |
| HTTP mapping | Any uncaught error is a 500; `Return a <Name: status>` picks the code |
| Empty is not an error | A `Retrieve` miss binds an empty list — guard with `is empty` |
| Optional throw | `Throw` aborts the feature set (still a 500) |

The line of code says exactly what you see in your logs. That is how you wrote it.
