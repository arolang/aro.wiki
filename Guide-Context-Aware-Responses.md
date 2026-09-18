# Context-Aware Response Formatting

ARO automatically formats responses and log output based on the execution context. The same code produces different output formats depending on how it's invoked.

## Execution Contexts

ARO recognizes three execution contexts:

| Context | Trigger | Output Format |
|---------|---------|---------------|
| **Human** | `aro run` (no flags), CLI execution | Readable text |
| **Machine** | HTTP request, event dispatch | JSON / structured data |
| **Developer** | `aro run --debug` | Diagnostic output |

## How It Works

### Human Context (Default)

When you run ARO from the command line, output is formatted for readability.
`Log` prints the value, prefixed with the feature set it came from:

```aro
(Application-Start: Example) {
    Log "Hello, World!" to the <console>.
    Return an <OK: status> for the <startup>.
}
```

Running with `aro run`:

```
[Application-Start] Hello, World!
[OK] startup
```

(The prefix is a `aro run` affordance for telling handlers apart. A compiled
binary and the `echo ... | aro` one-liner print the value alone.)

A `Return` renders as a status header — the status name and the object the
response was for — followed by the payload, with nested fields flattened into
indented `key: value` lines:

```
[OK] user
  user.id: 42
  user.name: Alice Smith
```

### Machine Context

When code runs via an HTTP request, the response is serialized as JSON with the
same flattening:

```json
{"user.id":42,"user.name":"Alice Smith"}
```

`Log` does **not** join the response. In machine context it still goes to the
server's stdout, tagged with the handler's name:

```
[getUser] User retrieved
```

### Developer Context

Running with `aro run --debug` selects the developer context: the same payload,
rendered as a type-annotated table.

```
┌────────────────┬─────────────────────────────┐
│ Response<OK>                                 │
├────────────────┬─────────────────────────────┤
│ reason         │ String("user")              │
│ user.id        │ Int(42)                     │
│ user.name      │ String("Alice Smith")       │
│ user.active    │ Bool(true)                  │
│ user.score     │ Double(98.5)                │
└────────────────┴─────────────────────────────┘
```

Only `Return` changes shape here. `Log` output is byte-for-byte what `aro run`
prints; `--debug` adds internal diagnostics around it, not type annotations.

## Automatic Detection

The runtime automatically detects context:

| Entry Point | Context |
|-------------|---------|
| `aro run` command | Human |
| `aro run --debug` | Developer |
| HTTP route handler | Machine (the response body) |

Event, socket and file handlers write to the console the same way
`Application-Start` does; their `Return` value is the handler's own result and is
not rendered anywhere.

## Example: Same Code, Different Contexts

```aro
(getUser: User API) {
    Retrieve the <user> from the <user-repository> where <id> is <id>.
    Log "User retrieved" to the <console>.
    Return an <OK: status> for the <user>.
}
```

### CLI Output (Human)

```
[getUser] User retrieved
[OK] user
  user.id: 123
  user.name: Alice
```

### HTTP Response (Machine)

```json
{"user.id":123,"user.name":"Alice"}
```

### Developer Output (`--debug`)

```
┌────────────────┬─────────────────────────┐
│ Response<OK>                             │
├────────────────┬─────────────────────────┤
│ reason         │ String("user")           │
│ user.id        │ Int(123)                 │
│ user.name      │ String("Alice")          │
└────────────────┴─────────────────────────┘
```

### `for` or `with`

The preposition on `Return` decides whether the payload keeps a name. `for the
<user>` makes `user` the reason and flattens the record under `user.`; `with
<user>` splices the record's own fields in at the top level and leaves the reason
as `_expression_`:

```json
{"id":123,"name":"Alice"}
```

## Benefits

1. **Write Once**: No need for separate formatting code
2. **Automatic Adaptation**: Output suits the consumer automatically
3. **Consistent Behavior**: Same logic, appropriate presentation
4. **Debug Friendly**: Rich diagnostics during development

> ARO-0031 describes an older shape for two of these — a `[200] user` status line
> keyed on the numeric code, and a machine envelope of
> `{"status":…,"reason":…,"data":…}`. What the runtime produces is the status
> *name* (`[OK] user`) and the flat dotted object shown above.

## Integration with Actions

### Log Action

`Log` always writes to the console — it never becomes part of a response:

```aro
Log <value> to the <console>.
```

- **Human**: `[FeatureSetName] value`, records flattened to `key: value` lines
- **Machine**: same text, on the server's stdout — not in the JSON body
- **Developer**: identical to human

### Return Action

The `Return` action sets the response, which is formatted based on context:

```aro
Return an <OK: status> with <result>.
```

- **Human**: `[OK]` status header with flattened `key: value` lines
- **Machine**: JSON with dotted keys
- **Developer**: type-annotated diagnostic view

## See Also

- [Actions](Guide-Actions) - Built-in action reference
- [HTTP Services](Guide-HTTP-Services) - API development
- **Proposal**: [ARO-0031 - Context-Aware Response Formatting](https://github.com/arolang/aro/blob/main/Proposals/ARO-0031-context-aware-formatting.md)
- **Example**: `Examples/ContextAware/`
