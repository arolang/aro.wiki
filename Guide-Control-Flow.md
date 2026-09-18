# Control Flow

ARO provides control flow constructs for conditional execution and bounded
iteration. This chapter covers how to make decisions in your feature sets using
guarded statements and match expressions, and how to walk a collection with
`for each`.

## When Guards

The `when` clause conditionally executes a single statement. If the condition is false, the statement is skipped and execution continues to the next statement.

### Syntax

```aro
Action the <result> preposition the <object> when <condition>.
```

### Basic Guards

```aro
(getUser: User API) {
    Extract the <user-id> from the <pathParameters: id>.
    Retrieve the <user> from the <user-repository> where <id> = <user-id>.

    (* Return NotFound only when the lookup found nothing *)
    Return a <NotFound: status> for the <missing: user> when <user> is empty.

    Return an <OK: status> with <user>.
}
```

### Guard Examples

```aro
(* Only return OK when count is not zero *)
Return an <OK: status> with <items> when <count> != 0.

(* Send notification only when user has email *)
Send the <notification> to the <user: email> when <user: email> exists.

(* Log admin access only for admins *)
Log "admin access" to the <audit> when <user: role> == "admin".

(* Return error when validation fails *)
Return a <BadRequest: status> for the <invalid: input> when <validation> is failed.
```

### Comparison Operators

Guard conditions (`when`) use these operators:

| Operator | Meaning |
|----------|---------|
| `==` / `=` / `is` | Equality |
| `!=` / `is not` | Inequality |
| `>` | Greater than |
| `<` | Less than |
| `>=` | Greater than or equal |
| `<=` | Less than or equal |
| `exists` | Value exists (postfix, e.g. `<user: email> exists`) |
| `is empty` / `is not empty` | Emptiness check |
| `is true` / `is false` | Boolean check |
| `is null` | Null check |
| `is a Type` | Type check (e.g. `<value> is a Number`) |
| `contains` | Membership |
| `matches` | Regex match (e.g. `<email> matches /.*@.*/`) |

> **Reach for `is empty`, not `is null`, after a repository lookup.** A
> `Retrieve` that matches nothing binds an **empty list**, not nil — so
> `when <user> is null` never fires on a miss, while
> `when <user> is empty` does. `is null` is for a field that is present and
> genuinely nil.

### Boolean Operators

Combine conditions with `and`, `or`, `not`:

```aro
(* Multiple conditions with and *)
Return an <OK: status> with <user> when <user: active> is true and <user: verified> is true.

(* Either condition with or *)
Return a <BadRequest: status> for the <unavailable: product> when <stock> is null or <stock> < <required>.

(* Negation *)
Allow the <access> for the <user> when not <user: banned>.

(* Complex condition *)
Grant the <admin-features> for the <user> when (<user: role> == "admin" or <user: owner> is true) and <resource: public> is false.
```

## Match Expressions

Pattern matching for multiple cases:

```aro
match <value> {
    case <pattern> {
        (* handle this case *)
    }
    case <pattern> where <condition> {
        (* handle case with guard *)
    }
    otherwise {
        (* handle all other cases *)
    }
}
```

### Simple Value Matching

```aro
(updateOrderStatus: Order API) {
    Extract the <order-id> from the <pathParameters: id>.
    Extract the <new-status> from the <request: body.status>.
    Retrieve the <order> from the <order-repository> where <id> = <order-id>.

    match <new-status> {
        case "confirmed" {
            Validate the <confirmation> for the <order>.
            Emit an <OrderConfirmed: event> with <order>.
        }
        case "shipped" {
            Validate the <shipment> for the <order>.
            Emit an <OrderShipped: event> with <order>.
        }
        case "delivered" {
            Emit an <OrderDelivered: event> with <order>.
        }
        case "cancelled" {
            Emit an <OrderCancelled: event> with <order>.
        }
        otherwise {
            Return a <BadRequest: status> for the <invalid: status>.
        }
    }

    Transform the <updated-order> from the <order> with { status: <new-status> }.
    Store the <updated-order> into the <order-repository>.
    Return an <OK: status> with <updated-order>.
}
```

### HTTP Method Routing

```aro
match <http: method> {
    case "GET" {
        Retrieve the <resource> from the <database>.
    }
    case "POST" {
        Create the <resource> with <data>.
    }
    case "PUT" {
        Update the <resource> with <data>.
    }
    case "DELETE" {
        Remove the <resource> from the <database>.
    }
    otherwise {
        Return a <MethodNotAllowed: error> for the <request>.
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
        Return a <Redirect: status> for the <subscription-page>.
    }
}
```

### Status Code Handling

```aro
match <status-code> {
    case 200 {
        Parse the <response: body> from the <http-response>.
        Return the <data> for the <request>.
    }
    case 404 {
        Return a <NotFound: error> for the <request>.
    }
    case 500 {
        Log "server error" to the <monitoring>.
        Return a <ServerError> for the <request>.
    }
    otherwise {
        Return an <UnknownError> for the <request>.
    }
}
```

### Regular Expression Patterns

Match statements support regex patterns for flexible string matching. Use forward slashes to delimit a regex pattern:

```aro
match <message: text> {
    case /^ERROR:/i {
        Log <message: text> to the <console>.
        Emit an <AlertTriggered: event> with <message>.
    }
    case /^WARN:/i {
        Log <message: text> to the <console>.
    }
    case /^[A-Z]{3}-\d{4}$/ {
        (* Matches ticket IDs like "ABC-1234" *)
        Process the <ticket-reference> from the <message>.
    }
    otherwise {
        Log <message: text> to the <console>.
    }
}
```

> Field access inside a match subject (and anywhere else) uses the colon
> form `<message: text>`, not `<message.text>`. A dotted path is allowed
> *after* the colon, e.g. `<request: body.status>`.

#### Regex Flags

| Flag | Description |
|------|-------------|
| `i` | Case insensitive |
| `s` | Dot matches newlines |
| `m` | Multiline (^ and $ match line boundaries) |

#### Common Use Cases

```aro
(* Email validation *)
match <email> {
    case /^[\w.+-]+@[\w.-]+\.[a-zA-Z]{2,}$/i {
        Return an <OK: status> with { valid: true }.
    }
    otherwise {
        Return a <BadRequest: status> with { error: "Invalid email format" }.
    }
}

(* Command routing *)
match <input> {
    case /^\/help/i {
        Emit a <HelpRequested: event> with <message>.
    }
    case /^\/status\s+\w+$/i {
        Emit a <StatusQuery: event> with <message>.
    }
    otherwise {
        Emit a <MessageReceived: event> with <message>.
    }
}
```

Use `^` and `$` anchors when you need full-string matching rather than substring matching.

## Iteration

Guards and `match` decide *whether* a statement runs. `for each` decides *how
many times* — it walks a collection, binding one element at a time.

### For-Each

```aro
(Process Order: E-Commerce) {
    Retrieve the <items> from the <order-repository>.

    for each <item> in <items> {
        Log <item: sku> to the <console>.
    }

    Return an <OK: status> for the <order>.
}
```

The loop variable is scoped to the block and immutable, like every other ARO
binding. Nesting works as you would expect.

### Filtering as You Go

A `where` clause on the loop skips elements without a guard inside the body:

```aro
for each <user> in <users> where <user: subscribed> is true {
    Send the <newsletter> to the <user: email>.
}
```

### The Index

`at` binds a zero-based position:

```aro
for each <contestant> at <rank> in <contestants> {
    Compute the <position> from <rank> + 1.
    Log <position> to the <console>.
}
```

### Parallel For-Each

When the iterations are independent — one HTTP call per record, one thumbnail
per image — `parallel for each` runs them concurrently:

```aro
parallel for each <image> in <images> {
    Request the <thumbnail> from the <resize-service> with <image>.
    Store the <thumbnail> into the <thumbnail-repository>.
}
```

Completion order is non-deterministic, so the body must not depend on the order
in which elements finish. Bound the fan-out with `with <concurrency: N>` when
the body talks to something rate-limited:

```aro
parallel for each <record> in <records> with <concurrency: 4> {
    Request the <ack> to the <partner-api> with <record>.
}
```

This is ARO's one opt-in parallelism construct — see
[Concurrency](Guide-Concurrency) for what the runtime overlaps on its own.

### For-Each vs. the Pipeline Actions

`for each` runs statements per element. When you only want to *reshape* a
collection, the pipeline actions say it in one line and let the runtime stream:

| Want | Reach for |
|------|-----------|
| A side effect per element | `for each` |
| A subset | `Filter … where` |
| A projection of one field | `Map … with <field>` |
| One aggregate number | `Reduce … with sum(<field>)` |
| A per-element *computation* | `for each` (Map has no per-element binding) |

See [Data Pipelines](Guide-Data-Pipelines).

### While

A `while` block repeats as long as its condition holds, and `break.` leaves the
innermost loop. Prefer `for each` when you are walking a collection — `while` is
for the rarer case of a loop driven by a computed condition.

```aro
Compute the <attempt> from 1.
while <attempt> <= 3 {
    Log <attempt> to the <console>.
    Compute the <attempt> from <attempt> + 1.
}
```

## Common Patterns

### Validate-or-Fail

```aro
(createUser: User API) {
    Extract the <user-data> from the <request: body>.
    Validate the <validation> for the <user-data>.

    Return a <BadRequest: status> with <validation: errors> when <validation> is failed.

    Create the <user> with <user-data>.
    Store the <user> into the <user-repository>.
    Return a <Created: status> with <user>.
}
```

### Find-or-404

```aro
(getProduct: Product API) {
    Extract the <product-id> from the <pathParameters: id>.
    Retrieve the <product> from the <product-repository> where <id> = <product-id>.

    Return a <NotFound: status> for the <missing: product> when <product> is empty.

    Return an <OK: status> with <product>.
}
```

### Check-Permission

```aro
(deletePost: Post API) {
    Extract the <post-id> from the <pathParameters: id>.
    Retrieve the <post> from the <post-repository> where <id> = <post-id>.

    Return a <NotFound: status> for the <missing: post> when <post> is empty.

    Return a <Forbidden: status> for the <unauthorized: deletion>
        when <post: authorId> != <current-user: id> and <current-user: role> != "admin".

    Delete the <removed-post> from the <post-repository> where <id> = <post-id>.
    Return a <NoContent: status> for the <deletion>.
}
```

### Fail Fast with Guards

Check error conditions early with guarded returns:

```aro
(transferFunds: Banking) {
    Extract the <amount> from the <request: body.amount>.
    Extract the <source-id> from the <request: body.source>.
    Extract the <target-id> from the <request: body.target>.

    (* Early exits for invalid input *)
    Return a <BadRequest: status> for the <invalid: amount> when <amount> <= 0.
    Return a <BadRequest: status> for the <same: accounts> when <source-id> == <target-id>.

    Retrieve the <source> from the <account-repository> where <id> = <source-id>.

    Return a <NotFound: status> for the <missing: source-account> when <source> is empty.
    Return a <BadRequest: status> for the <insufficient: funds> when <source: balance> < <amount>.

    (* Now proceed with transfer *)
    Retrieve the <destination> from the <account-repository> where <id> = <target-id>.
    Transfer the <receipt> to the <destination> with <amount>.
    Return an <OK: status> for the <transfer>.
}
```

### Conditional Processing

```aro
(createOrder: Order API) {
    Extract the <order-data> from the <request: body>.
    Create the <order> with <order-data>.
    Extract the <total> from the <order: total>.

    (* Conditional discount - only computed when the order qualifies.
       Arithmetic operands must be plain variables, so extract the field first. *)
    Compute the <discount> from <total> * 0.1 when <total> >= 100.

    (* Build the final order, folding in the discount when present.
       Transform binds a NEW name - variables are immutable. *)
    Transform the <priced-order> from the <order> with { discount: <discount> } when <discount> exists.

    Store the <priced-order> into the <order-repository>.
    Return a <Created: status> with <priced-order>.
}
```

## Complete Example

```aro
(User Authentication: Security) {
    Require the <request> from the <framework>.
    Require the <user-repository> from the <framework>.

    (* Extract credentials *)
    Extract the <username> from the <request: body>.
    Extract the <password> from the <request: body>.

    (* Validate input - guarded return *)
    Return a <BadRequest: error> for the <request>
        when <username> is null or <password> is null.

    (* Look up user *)
    Retrieve the <user> from the <user-repository>.

    (* Handle user not found - guarded statements *)
    Log <username> to the <console> when <user> is empty.
    Return an <Unauthorized: error> for the <request> when <user> is empty.

    (* Check account status with match *)
    match <user: status> {
        case "locked" {
            Return an <AccountLocked: error> for the <request>.
        }
        case "pending" {
            Send the <verification-email> to the <user: email>.
            Return a <PendingVerification: status> for the <request>.
        }
        case "active" {
            (* Verify password *)
            Compute the <password-hash> for the <password>.

            match <password-hash> {
                case <user: password-hash> {
                    Create the <session-token> for the <user>.
                    Log <user> to the <console>.
                    Return an <OK: status> with the <session-token>.
                }
                otherwise {
                    Increment the <failed-attempts> for the <user>.
                    Lock the <account-lock> for the <user>
                        when <failed-attempts> >= 5.
                    Return an <Unauthorized: error> for the <request>.
                }
            }
        }
        otherwise {
            Return an <InvalidAccountStatus: error> for the <request>.
        }
    }
}
```

## Best Practices

### Use Guards for Early Exits

Guards with `when` are ideal for:
- Input validation
- Preconditions
- Error returns

```aro
(* Good - guards for early exit *)
Return a <BadRequest: status> for the <missing: id> when <user-id> is null.
Return a <NotFound: status> for the <missing: user> when <user> is empty.
Return a <Forbidden: status> for the <private: profile> when <user: private> is true.

(* Continue with main logic *)
Return an <OK: status> with <user>.
```

### Use Match for Multiple Outcomes

Match expressions are ideal for:
- Status handling
- Role-based logic
- State machines
- Multiple distinct cases

```aro
(* Good - match for multiple cases *)
match <order: status> {
    case "pending" { ... }
    case "processing" { ... }
    case "shipped" { ... }
    case "delivered" { ... }
    otherwise { ... }
}
```

### Be Explicit in Conditions

```aro
(* Good - explicit conditions *)
Grant the <access> for the <user> when <user: active> is true and <user: verified> is true.

(* Avoid - implicit truthiness *)
Grant the <access> for the <user> when <user: active> and <user: verified>.
```

### Prefer `for each` to a Hand-Rolled Counter

```aro
(* Good — the collection drives the loop *)
for each <order> in <orders> {
    Emit an <OrderQueued: event> with <order>.
}

(* Avoid — a counter that has to stay in step with the collection *)
Compute the <i> from 0.
while <i> < <order-count> {
    ...
}
```

## Next Steps

- [Events](Guide-Events) - Event-driven control flow
- [Actions](Guide-Actions) - Actions that affect flow
- [Data Pipelines](Guide-Data-Pipelines) - Filter, Map, Reduce over collections
- [Concurrency](Guide-Concurrency) - What the runtime overlaps for you
- [Feature Sets](Guide-Feature-Sets) - Feature set structure
