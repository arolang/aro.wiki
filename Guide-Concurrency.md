# Concurrency

ARO's concurrency model is radically simple: **feature sets run concurrently, statements read as sequential**. This chapter explains how ARO handles concurrent operations without requiring you to think about threads, locks, or async/await. The specification is ARO-0088.

## The Philosophy

ARO's concurrency model matches how project managers think:

- **"When X happens, do Y"** — Feature sets are triggered by events
- **"Do this, then this, then this"** — Steps happen in order

You don't think about threads, locks, race conditions, or async/await. You think about things happening and responding to them in sequence.

## Feature Sets Run Concurrently

Every trigger starts an independent execution:

```
┌─────────────────────────────────────────────────────┐
│                    Event Bus                         │
│                                                      │
│  HTTP Request ──┬──► (listUsers: User API)          │
│                 │                                    │
│  Socket Data ───┼──► (Handle Data: Socket Handler)  │
│                 │                                    │
│  File Changed ──┼──► (Process File: File Handler)   │
│                 │                                    │
│  UserCreated ───┴──► (Send Email: Notification)     │
│                                                      │
│  (Multiple events trigger multiple feature sets     │
│   running concurrently)                              │
└─────────────────────────────────────────────────────┘
```

When multiple events arrive, multiple feature sets execute simultaneously. 100 HTTP requests = 100 concurrent feature set executions.

## Statements Read As Sequential

Inside a feature set, you read statements top to bottom and they mean what they
look like:

```aro
(processOrder: Order API) {
    Extract the <data> from the <request: body>.      (* 1. First *)
    Validate the <valid-order> for the <data>.        (* 2. Second *)
    Create the <order> with <valid-order>.            (* 3. Third *)
    Store the <order> into the <order-repository>.    (* 4. Fourth *)
    Emit an <OrderCreated: event> with <order>.       (* 5. Fifth *)
    Return a <Created: status> with <order>.          (* 6. Last *)
}
```

No callbacks. No promises. No async/await syntax.

The one rule to internalise is that "sequential" means *ordered*, not
*serialised* (ARO-0088 §2):

> A statement's action **starts** at its position in source order.
> The program **waits** for it at the first read of the binding it produces.

Here every statement reads the one before it, so nothing overlaps. Where
statements are independent, they do — which is the next section.

## Why This Model?

### Simplicity

Traditional async code in JavaScript:

```javascript
async function processOrder(req) {
    const data = await extractData(req);
    const validated = await validate(data);
    const order = await createOrder(validated);
    await storeOrder(order);
    await emitEvent('OrderCreated', order);
    return { status: 201, body: order };
}
```

ARO code:

```aro
(processOrder: Order API) {
    Extract the <data> from the <request: body>.
    Validate the <valid-order> for the <data>.
    Create the <order> with <valid-order>.
    Store the <order> into the <order-repository>.
    Emit an <OrderCreated: event> with <order>.
    Return a <Created: status> with <order>.
}
```

No `async`. No `await`. Just statements in order.

### No Race Conditions

Within a feature set, there's no shared mutable state problem:

- Variables are scoped to the feature set and are immutable once bound
- Each execution gets its own binding scope — two concurrent runs of the same
  feature set cannot see each other's variables
- Effects (`Log`, `Store`, `Emit`, `Send`, `Return`, …) run at their own
  statement, in source order

### Natural Event Flow

Events naturally express concurrency:

- User A requests an order while User B requests their profile
- Both feature sets run concurrently
- Each processes their own data independently

## Runtime Optimization

While you write synchronous-looking code, the ARO runtime executes operations **asynchronously** based on data dependencies. This is transparent to you. Deferred execution is the default; `ARO_NO_DEFER=1` turns it off, which exists for diagnosis rather than for production use.

### How It Works

The runtime performs **data-flow driven execution**:

1. **Eager start, lazy join**: a deferrable action starts at its statement and returns a future-like handle (`AROFuture`). The work is already running; only the *wait* moves.
2. **Forced synchronization at use sites**: reading a value forces it. Effects force their inputs first, which is what keeps observable output in source order.
3. **Memoized forcing**: many readers of one binding wait for one execution; a second read is free.
4. **Forced at feature-set exit**: anything still outstanding is forced before the feature set returns, so a failure nobody read is still reported.

### Example

```aro
(Report: Analytics) {
    Read the <content> from the <file: "big.csv">.  (* 1. starts             *)
    Compute the <token> from 6151 * 7919.           (* 2. does not wait for 1 *)
    Compute the <lines: count> from <content>.      (* 3. waits for 1         *)
    Log <token> to the <console>.                   (* 4. waits for 2         *)
    Log <lines> to the <console>.                   (* 5. waits for 3         *)
    Return an <OK: status> with <lines>.
}
```

Statement 2 needs nothing from statement 1, so it does not wait for it. The
feature set costs `max(read, token)` rather than `read + token`. Measured on two
independent 2-second HTTP requests in one feature set: 4.18s → 2.14s
interpreted, 4.2s → 2.85s compiled.

**Write synchronous code. Get async performance.**

### Which Actions Defer

Deferral is an **allowlist**, not "everything that is not an effect"
(`LazyActionPolicy.deferrableVerbs`):

- **Reads** — `Retrieve`, `Fetch`, `Read`, `Request`, `Load`, `Find`, `Probe`, `Receive`, `Extract`, `Parse`, `Get`
- **Pure transformations** — `Compute`, `Calculate`, `Derive`, `Transform`, `Create`, `Build`, `Construct`, `Filter`, `Map`, `Reduce`, `Aggregate`, `Split`, `Group`, `Sort`, `Merge`, `Combine`, `Join`, `Concat`, `Format`

Everything else runs at its own statement. Notably `Sleep` — the delay *is* the
effect, so deferring it would delete the pause — along with `Store`, `Update`,
`Delete`, `Send`, `Write`, `Commit`, `Push`, `Tag`, `Notify` (state changes),
`Log`, `Return`, `Throw`, `Publish`, `Emit` (output and control flow),
`Compare`, `Validate`, `Accept` (they feed branches), `Start`, `Stop`,
`Connect`, `Close`, `Keepalive` (lifecycle), and `Render` / `Repaint` (they
paint a terminal).

### What Forces a Value

- Reading the binding — directly, by field access (`<obj: field>`, dotted paths), in a `when` guard, in a `with` expression, or as the collection of a `for each`
- An effect that reads it — the effect forces its inputs before it runs
- `Emit` — payloads are forced at the emitting statement, never handed to a handler unforced
- The end of a feature set — anything still pending is forced before it returns

### Errors Surface Late

A deferred failure is reported against the statement that **caused** it, not the
one that noticed it. But a read of a failed result yields an empty value rather
than throwing on the spot, and the recorded failure is raised at feature-set
exit — so **a failure can be reported after side effects that followed its
statement have already run**. A `Log` between a failing `Retrieve` and the read
of its result will have printed.

## Event Emission

Feature sets can trigger other feature sets:

```aro
(createUser: User API) {
    Extract the <data> from the <request: body>.
    Create the <user> with <data>.
    Store the <user> into the <user-repository>.

    (* Triggers other feature sets asynchronously *)
    Emit a <UserCreated: event> with <user>.

    (* Continues immediately, doesn't wait for handler *)
    Return a <Created: status> with <user>.
}

(* A handler is matched to the event by its business activity:
   "<EventName> Handler" *)
(Send Welcome Email: UserCreated Handler) {
    Extract the <user> from the <event: user>.
    Send the <welcome-email> to the <user: email>.
    Return an <OK: status> for the <notification>.
}
```

When `Emit` executes:

1. The payload is forced, then handed to the bus
2. The event is dispatched to matching handler feature sets
3. Execution continues in the current feature set
4. The target handler starts executing independently

Repository observers are the exception: they are dispatched *and awaited*, so a
`Store` does not return until its observers have run. `ARO_ASYNC_OBSERVERS`
opts out of that and changes the ordering, which is why it is opt-in.

On SIGINT/SIGTERM the runtime stops accepting new work, drains the whole
in-flight cascade — including events emitted *by* handlers, with a 10-second
timeout — and then runs `Application-End`.

## No Concurrency Primitives In The Language

The **language surface** has no syntax for:

- `async` / `await` keywords
- explicit promises or futures
- thread or task creation
- locks / mutexes / semaphores / condition variables
- channels
- race / all / any combinators

The **runtime** uses all of these internally — the event bus and the repository
store are Swift actors, deferred work rides on futures, streams run over
bounded channels. The distinction matters: it is not that they don't exist, it
is that you don't write them.

### The one construct you do write: `parallel for each`

```aro
(* Sequential: one iteration at a time, deterministic order *)
for each <url> in <urls> {
    Request the <page> from <url>.
    Store the <page> into the <page-repository>.
}

(* Concurrent: up to N iterations at a time, non-deterministic order *)
parallel for each <url> in <urls> {
    Request the <page> from <url>.
    Store the <page> into the <page-repository>.
}

(* Explicit bound *)
parallel for each <url> in <urls> with <concurrency: 8> {
    Request the <page> from <url>.
}
```

| Property | Behaviour |
|---|---|
| Completion order | Non-deterministic — never depend on it |
| Statements inside one iteration | Ordered exactly as anywhere else |
| Iteration scope | A fresh child scope per iteration |
| Writes to outer bindings | Not possible — bindings are immutable; accumulate through a repository |
| Default concurrency | `min(item count, max(4, cores × 4))` |
| `with <concurrency: N>` | Overrides it; `N ≤ 0` is rejected and clamped to 1 |

Compiled binaries bound this more conservatively — a global gate of `4 × CPU
count` concurrent executions and 2 in-flight iterations per loop — because
compiled handlers block real threads rather than suspending. Same results,
different throughput.

## Shared State

Local bindings are immutable and per-execution, so two concurrent executions can
only meet on:

| Surface | Isolation |
|---|---|
| Repositories | Actor-isolated: each `Store` / `Retrieve` / `Update` / `Delete` is atomic against the others |
| Published symbols (`Publish as`) | Actor-isolated global registry |
| Event bus | Actor |
| Files, sockets, outbound HTTP | Not isolated by ARO — the OS's semantics apply |

"Atomic per operation" is the whole guarantee. **There are no multi-statement
transactions**: a `Retrieve` then `Store` across two statements can interleave
with another execution doing the same, and ARO offers no lock to stop it. Where
that matters, model the transition as a single action — `Accept` for state
machines — rather than as read-modify-write.

## Tuning and Diagnosis

| Variable | Default | Effect |
|---|---|---|
| `ARO_NO_DEFER` | off | Run every action at its own statement. If behaviour changes with it set, overlap is involved — the fastest way to test whether a bug is ordering-related. |
| `ARO_FORCE_WARN_SECONDS` | 5 | Warn when a read blocks this long on a pending value. `0` disables. |
| `ARO_ASYNC_OBSERVERS` | off | Route repository observers through a bounded pool. **Changes ordering** — `Store` returns before its observers finish. |
| `ARO_OBSERVER_WORKERS` | `max(4, cores × 2)` | Worker count for that pool |
| `ARO_HTTP_CONCURRENCY` | 8 | Concurrent outbound HTTP requests |
| `ARO_STREAM_PREFETCH` | 2 | How far a stream's producer may run ahead of its consumer |
| `ARO_MAX_CALL_DEPTH` | 50 000 | Live-frame budget for recursive user-defined actions; `0` disables |

## Examples

### HTTP Server

```aro
(Application-Start: My API) {
    Start the <http-server> with <contract>.
    Keepalive the <application> for the <events>.
    Return an <OK: status> for the <startup>.
}

(* Each request triggers this independently *)
(getUser: User API) {
    Extract the <id> from the <pathParameters: id>.
    Retrieve the <user> from the <user-repository> where <id> = <id>.
    Return an <OK: status> with <user>.
}
```

### Socket Echo Server

```aro
(Application-Start: Echo Server) {
    Start the <socket-server> with { port: 9000 }.
    Keepalive the <application> for the <events>.
    Return an <OK: status> for the <startup>.
}

(* Each client message triggers this independently *)
(Handle Data Received: Socket Event Handler) {
    Extract the <data> from the <packet: buffer>.
    Extract the <client> from the <packet: connection>.
    Send the <data> to the <client>.
    Return an <OK: status> for the <echo>.
}
```

### File Watcher

```aro
(Application-Start: File Watcher) {
    Start the <file-monitor> with "./watched".
    Keepalive the <application> for the <events>.
    Return an <OK: status> for the <startup>.
}

(* Each file change triggers this independently *)
(Handle File Change: File Event Handler) {
    Extract the <path> from the <event: path>.
    Compute the <message> from "Changed: " ++ <path>.
    Log <message> to the <console>.
    Return an <OK: status> for the <event>.
}
```

## Summary

| Concept | Behavior |
|---------|----------|
| Feature sets | Run concurrently (triggered by events) |
| Statements | Start in source order; wait at the first read of their result |
| Effects | Ordered — they run at their own statement |
| Iteration | Serial, or concurrent with `parallel for each` |
| Streams | Pipelined, bounded by `ARO_STREAM_PREFETCH` |
| Events | Non-blocking dispatch (repository observers are awaited) |
| Concurrency primitives | None in the language; all of them in the runtime |

Write synchronous code. Get async performance. No callbacks, no promises, no await.

## See Also

- [Streaming Execution](Guide-Streaming-Execution) — the same laziness applied to large inputs
- [Streams and Materialization](Guide-Streams-and-Materialization) — deferral is *when* a statement runs; materialization is *whether* a value is built
- [User-Defined Actions](Guide-User-Defined-Actions) — recursion depth and `ARO_MAX_CALL_DEPTH`
- ARO-0088 — the specification
