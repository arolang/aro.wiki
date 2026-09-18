# User-Defined Actions

User-defined actions (introduced in [ARO-0081](https://git.ausdertechnik.de/arolang/aro/-/blob/main/Proposals/ARO-0081-user-defined-actions.md)) let you define **callable transformations directly in `.aro` source**. A feature set whose business activity is exactly `Action` becomes invocable from any other feature set under the `Application.` handle, with the same call-site syntax as built-in and plugin actions.

This gives ARO a third callable surface, alongside built-ins and plugins:

| Surface              | Declared by                | Invoked as                                      |
|----------------------|----------------------------|-------------------------------------------------|
| Built-in action      | Swift `ActionImplementation` | `Verb the <result> from the <input>.`         |
| Plugin action        | `plugin.yaml` + handler code | `Handle.Verb the <result> with { ... }.`      |
| User-defined action  | Feature set with `Action` activity | `Application.Name the <result> with { ... }.` |

## Quick Example

```aro
(* DoubleValue: a one-argument action with the `takes` sugar slot *)
(DoubleValue: Action takes <number>) {
    Extract the <n> from the <input: number>.
    Compute the <doubled> from <n> * 2.
    Return an <OK: status> with { doubled: <doubled> }.
}

(Application-Start: Demo) {
    (* Sugar form — works because DoubleValue declared `takes <number>` *)
    Application.DoubleValue the <r> from 5.
    Extract the <ten> from the <r: doubled>.
    Log <ten> to the <console>.

    (* Object form — always works *)
    Application.DoubleValue the <s> with { number: 7 }.
    Extract the <fourteen> from the <s: doubled>.

    Return an <OK: status> for the <startup>.
}
```

A runnable version lives in `Examples/UserDefinedActions/`.

## When To Reach For Them

ARO's existing factoring tools each have a cost:

- **Emit an event and write a handler** — works, but couples logic to the event bus and forces an asynchronous detour for what is conceptually a synchronous transformation.
- **Write a plugin** — forces you out of `.aro` source into Swift / Rust / C / Python for what may be a three-line transformation.
- **Inline the logic** — copy-paste, no reuse.

User-defined actions sit in the middle: synchronous, composable, all in `.aro`.

Use them when the transformation is:

- **Pure or near-pure** (data in, data out; no event semantics needed).
- **Repeated** in more than one place.
- **Worth a name** that reads naturally at the call site.

## The `takes` Sugar Slot

The optional `takes <field[: Type]>` clause in the header declares a single positional parameter:

```aro
(DoubleValue: Action takes <number: Integer>) { ... }
```

When set, callers may invoke the action with `from <value>`. The runtime synthesises the input object `{ number: value }`. These two calls are equivalent:

```aro
Application.DoubleValue the <r> from 5.
Application.DoubleValue the <r> with { number: 5 }.
```

If an action does not declare `takes`, calling it with `from <value>` is a compile error — the diagnostic suggests the `with { ... }` form.

## What The Action Sees

Inside an `Action` body, the input is exposed as the synthetic `<input>` conduit, mirroring `<event: x>` in event handlers and `<request: body>` in HTTP routes:

```aro
(CreateGreeting: Action) {
    Extract the <name> from the <input: name>.
    Extract the <salutation> from the <input: salutation>.
    Compute the <greeting> from <salutation> ++ ", " ++ <name>.
    Return an <OK: status> with { greeting: <greeting> }.
}
```

User-defined actions are synchronous transformations with **no event/request context**. The compiler rejects references to framework variables — `<request>`, `<response>`, `<event>`, `<pathParameters>`, `<queryParameters>` — inside an Action body. Pass everything you need through `<input>`.

## What The Caller Sees

The result variable holds the **whole returned record** — `status`, optional `reason`, and every field from the `Return ... with { … }` payload, flattened into one dict:

```aro
Application.DoubleValue the <r> with { number: 5 }.
(* <r> is now { status: "OK", doubled: 10 } *)
Extract the <ten> from the <r: doubled>.
```

When the body uses `Return an <OK: status> with <variable>` and `<variable>` resolves to a primitive (Int / Double / Bool / String), the value lands under the `value` key — call sites then `Extract … from <r: value>`. Use the object-literal form `with { name: <variable> }` whenever you want a specific field name.

## Composition

Actions can call other actions — built-in, plugin, or user-defined — including themselves (see [Recursion](#recursion) below).

```aro
(SumAndDouble: Action) {
    Extract the <a> from the <input: a>.
    Extract the <b> from the <input: b>.
    Compute the <sum> from <a> + <b>.

    (* Compose with another user-defined action *)
    Application.DoubleValue the <inner> from <sum>.
    Extract the <answer> from the <inner: doubled>.

    Return an <OK: status> with { value: <answer> }.
}
```

## Recursion

Recursion has **no depth limit** (ARO-0081 §9). What it costs depends on the
shape you write.

### Tail position: constant space

A call whose result the final statement hands straight back reuses its frame
instead of nesting a new one:

```aro
(SumTo: Action) {
    Extract the <n> from the <input: n>.
    Extract the <acc> from the <input: acc>.
    Return an <OK: status> with { total: <acc> } when <n> <= 0.

    Compute the <next> from <n> - 1.
    Compute the <running> from <acc> + <n>.
    Application.SumTo the <r> with { n: <next>, acc: <running> }.   (* tail call *)
    Return an <OK: status> with <r>.                               (* forwards <r> untouched *)
}
```

`Application.SumTo the <s> with { n: 10000, acc: 0 }.` runs 10 000 levels deep
in the space of one frame. Mutual recursion parks the same way.

The shape is recognised exactly, not approximately. The forwarding `Return` must
be the final statement, be unguarded, and hand back the call's result variable
with nothing done to it. An `Extract the <d> from the <r: depth>.` in between is
work after the call, so the frame is still needed and the call nests.

### Everything else: bounded by memory

A recursion that inspects, sums, or multiplies the callee's result keeps its
frames on the heap, so depth is limited by RAM rather than by a stack. Lookup
cost inside a frame does not grow with depth — a callee sees its own bindings
and application-level ones, never the caller's locals.

### The call-depth budget

A runaway recursion stops at `ARO_MAX_CALL_DEPTH` live frames (default 50 000,
`0` disables) with an error naming the call chain, rather than being killed by
the OS:

```
Runtime Error: Cannot call Application.Recurse — 50001 frames are live, above the call-depth budget of 50000
  Call chain: … → Recurse → Recurse → Recurse → Recurse (50001 frames)
  hint: a recursion with no base case never returns — add a `when` guard that returns without calling again
  hint: an action that ends with `Return … with <r>.` immediately after the call reuses its frame, and has no depth budget at all
  hint: raise or remove the budget with ARO_MAX_CALL_DEPTH=<frames> (0 = unlimited)
```

Tail calls never count against it.

### Static detection

`aro check` warns when every path through an action reaches a call before it can
reach a `Return` — direct (`A → A`) or mutual (`A → B → A`):

```
main.aro:
  4:5: warning: Action 'Recurse' always calls itself — this recursion has no base case
    hint: Every path through 'Recurse' reaches `Application.Recurse` before it can reach a `Return`
    hint: Add a guarded return that runs first, e.g. `Return an <OK: status> with <value> when <n> <= 0.`
```

The check is conservative: a guarded return, a match, or a loop anywhere before
the call means a base case may exist, and nothing is reported.

`Examples/RecursiveActions/` runs all three shapes.

## Body Restrictions

| Capability                                             | Allowed? | Notes                                                                                  |
|--------------------------------------------------------|:--------:|----------------------------------------------------------------------------------------|
| Emit events                                             | Yes      | `Emit a <X: event> with <data>.` works as in any feature set.                          |
| Call other actions (built-in, plugin, user-defined)     | Yes      | Including recursion — see [Recursion](#recursion).                                     |
| Read repositories, call HTTP, do file I/O               | Yes      | All non-framework actions are available.                                               |
| Use `Publish as` to expose globals                      | Yes      | Same business-activity scoping rules as any feature set.                              |
| Access `<request>` / `<event>` / `<pathParameters>` / `<queryParameters>` / `<response>` | **No** | Compile error. Actions have no event/request context. |

## Discovery

Discovery is automatic. Every `.aro` file in the application directory and its subdirectories is scanned at load time, and any feature set whose activity is `Action` is registered with the `ActionRegistry` under the `Application` handle before `Application-Start` executes.

There are no imports, no manifests, no `aro.yaml` entries. This matches how event handlers and HTTP routes are wired up.

## Compile-Time Validation

The compiler rejects, before the program ever runs:

- duplicate user-defined action names (errors cite both definitions);
- `Application.<Name>` calls referencing a non-existent action (the error includes the list of known actions);
- `from <value>` against an action without a `takes` clause (the error suggests the `with { ... }` form);
- references to framework variables inside an Action body.

It also **warns** about a recursion with no reachable base case — see
[Static detection](#static-detection).

## Out Of Scope (For Now)

ARO-0081 deliberately ships a small slice. Future extensions, deferred until usage patterns settle:

- **Multiple sugar slots** (`takes <a>, <b>`) — the object form covers it for now.
- **Visibility modifiers** (`private` actions confined to a file) — not needed at current application sizes.
- **Typed signatures** beyond the single `takes` slot — would integrate with OpenAPI components.
- **Cross-application sharing** — plugins already cover this via `Handle.Verb`; revisit only if user-defined actions prove popular enough to warrant a sharing story.

## Related

- [Feature Sets](Guide-Feature-Sets) — the underlying mechanism
- [Actions](Guide-Actions) — built-in action surface
- [Action Developer Guide](Action-Developer-Guide) — writing custom actions in Swift
- [ARO-0081 Proposal](https://git.ausdertechnik.de/arolang/aro/-/blob/main/Proposals/ARO-0081-user-defined-actions.md) — full specification
