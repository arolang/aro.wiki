# The Basics

This chapter introduces the fundamental building blocks of ARO: the syntax, structure, and core concepts you'll use in every program.

## Source Files

ARO source files use the `.aro` extension. An application is a directory containing one or more `.aro` files:

```
MyApp/
├── openapi.yaml   # API contract (required for HTTP)
├── main.aro
├── users.aro
└── events.aro
```

All files in the directory are automatically compiled together. No import statements are needed within an application.

## Importing Other Applications

To use feature sets and types from another ARO application, use `import`:

```aro
import ../user-service
import ../payment-gateway
```

After importing, all feature sets, types, and published variables from the imported application become accessible.

```
workspace/
├── user-service/           # Can import ../payment-service
│   ├── main.aro
│   └── users.aro
├── payment-service/        # Can import ../user-service
│   └── main.aro
└── api-gateway/            # Can import both
    └── main.aro
```

**api-gateway/main.aro:**
```aro
import ../user-service
import ../payment-service

(Application-Start: API Gateway) {
    Keepalive the <application> for the <events>.
    Return an <OK: status> for the <startup>.
}
```

### No Visibility Modifiers

ARO has no `public`, `private`, or `internal` keywords. Everything is accessible after import. This reflects trust-based composition: if you import an application, you trust it.

## Comments

ARO uses Pascal-style block comments:

```aro
(* This is a comment *)

(*
   Multi-line comments
   are also supported
*)
```

A `//` comment runs to the end of the line:

```aro
// Also a comment
```

Comments are ignored by the compiler and are used for documentation. Block
comments do not nest — the first `*)` closes the comment.

## Feature Sets

A **feature set** is the primary organizational unit in ARO. It groups related statements that accomplish a business goal:

```aro
(Feature Name: Business Activity) {
    (* statements go here *)
}
```

### Components

1. **Name**: Identifies the feature set (e.g., `User Authentication`)
2. **Business Activity**: Describes the domain context (e.g., `Security`)
3. **Body**: Contains statements enclosed in curly braces

### Example

```aro
(Validate User Credentials: Authentication) {
    Extract the <username> from the <request: body.username>.
    Extract the <password> from the <request: body.password>.
    Retrieve the <user> from the <user-repository> where <username> is <username>.
    Compare the <password-match> from the <password> against the <user: passwordHash>.
    Return an <OK: status> with <user> when <password-match: matches> is true.
}
```

## Statements

Every statement in ARO follows the **Action-Result-Object** pattern:

```
Action [article] <result> preposition [article] <object> [modifiers].
```

### Components

| Component | Description | Example |
|-----------|-------------|---------|
| Action | The verb/operation | `Extract`, `Create`, `Return` |
| Article | Optional: a, an, the | `the`, `a`, `an` |
| Result | The output variable | `<user>`, `<data: processed>` |
| Preposition | Relationship word | `from`, `to`, `for`, `with` |
| Object | The input/target | `<request: body>`, `<repository>` |
| Modifiers | Additional clauses | `where <id> is <user-id>` |

### Statement Termination

Every statement ends with a period (`.`):

```aro
Extract the <user-id> from the <pathParameters: id>.
Retrieve the <user> from the <user-repository>.
Return an <OK: status> with <user>.
```

## Variables

Variables are denoted with angle brackets and hold values during execution.

### Simple Variables

```aro
<user>
<order>
<total>
```

### Qualified Variables

Add context with a colon and qualifier:

```aro
<user: id>           (* The id property of user *)
<request: body>      (* The body of the request *)
<order: lineItems>   (* The lineItems of an order *)
```

### Compound Names

Use hyphens for multi-word names:

```aro
<user-id>
<order-total>
<customer-email>
<http-response>
```

### Variable Binding

Variables are bound when they appear as the result of an action:

```aro
Extract the <user-name> from the <request: body>.
(* user-name is now bound and can be used *)

Create the <greeting> with "Hello, ${user-name}!".
(* greeting is now bound *)
```

## Articles

ARO uses English articles (`a`, `an`, `the`) for readability:

```aro
Return an <OK: status> for the <request>.
Create a <user> with <user-data>.
Extract the <id> from the <pathParameters: id>.
```

Articles are syntactically required but don't affect semantics.

### Usage Rules

Use English phonetic rules for articles:

| Sound | Article | Examples |
|-------|---------|----------|
| Vowel sound | `an` | an OK, an HTTP, an hour, an error |
| Consonant sound | `a` | a Created, a URL, a user, a response |

Use `the` for specific references to previously mentioned or unique items.

### Acronym Edge Cases

When using acronyms, choose the article based on how the acronym **sounds** when spoken, not the first letter:

| Word | Article | Reason |
|------|---------|--------|
| OK | an | "oh-kay" starts with vowel sound |
| HTTP | an | "aitch-tee-tee-pee" starts with vowel sound |
| URL | a | "you-are-ell" starts with consonant sound |
| JSON | a | "jay-son" starts with consonant sound |
| XML | an | "ex-em-ell" starts with vowel sound |
| API | an | "ay-pee-eye" starts with vowel sound |

> **Note**: Use the **sound**, not the letter. "URL" starts with "U" but sounds like "you", so use "a URL".

## Prepositions

Prepositions define the relationship between result and object:

| Preposition | Meaning | Example |
|-------------|---------|---------|
| `from` | Data source | `Extract the <id> from the <request>` |
| `to` | Destination | `Send the <email> to the <user>` |
| `for` | Purpose/benefit | `Compute the <hash> for the <password>` |
| `with` | Accompaniment | `Create the <user> with <data>` |
| `into` | Storage target | `Store the <user> into the <repository>` |
| `against` | Comparison | `Compare the <same> from the <a> against the <b>` |
| `on` | State/subject | `Accept the <transition> on the <status>` |
| `as` | Alias/role | `Publish as <alias> <variable>` |
| `at` | Location/path | `Make the <directory> at the <path>` |
| `by` | Delimiter/criterion | `Split the <parts> from <text> by /,/` |
| `via` | Route/channel | `Call the <result> via <UserAPI: POST /users>` |

## Literals

### String Literals

Strings are enclosed in double quotes, and a plain string **spans lines** — a
newline inside the quotes is content:

```aro
Log "Hello, World!" to the <console>.

Create the <banner> with "Welcome to ARO.
Two lines, one literal.".
```

There is no separate multi-line delimiter: `"""` was removed and now produces
a dedicated error pointing at the plain form.

### String Interpolation

Use `${}` for variable interpolation:

```aro
Create the <greeting> with "Hello, ${user-name}!".
Log "User ${user-id} logged in" to the <console>.
```

### String Concatenation

Join strings with the `++` operator:

```aro
Compute the <greeting> from "Hello, " ++ <user-name> ++ "!".
Compute the <path> from <base-dir> ++ "/" ++ <file-name>.
```

### Object Literals

Create structured data with curly braces:

```aro
Create the <user> with {
    name: "John Doe",
    email: "john@example.com",
    role: "admin"
}.

Create the <config> with {
    port: 8080,
    host: "localhost",
    debug: true
}.
```

### Numeric Literals

Numbers are written directly:

```aro
Set the <timeout> to 30.
Configure the <retry-count> with 3.
Compute the <total> from <price> * 3.
```

## Type Hints

Add type hints with a colon in the result:

```aro
Read the <config: JSON> from the <file: "./config.json">.
Read the <data: bytes> from the <file: "./image.png">.
Transform the <users: List> from the <response: body>.
```

## Conditions

### Where Clauses

Filter data with `where`. The field is written as a **bracketed variable** and matched with `is` (equality):

```aro
Retrieve the <user> from the <user-repository> where <id> is <user-id>.
Retrieve the <orders> from the <order-repository> where <status> is "pending".
Delete the <sessions> from the <session-repository> where <userId> is <user-id>.
```

Comparison operators (`==`, `!=`, `<`, `<=`, `>`, `>=`) are also supported:

```aro
Retrieve the <orders> from the <order-repository> where <amount> > 1000.
```

### Multiple Conditions

Combine conditions with `and` / `or`:

```aro
Retrieve the <orders> from the <order-repository>
    where <status> == "pending" and <customerId> == <customer-id>.
```

## Special Feature Sets

### Application-Start

The required entry point:

```aro
(Application-Start: My Application) {
    (* Initialization code *)
    Keepalive the <application> for the <events>.
    Return an <OK: status> for the <startup>.
}
```

### Application-End

Optional exit handlers:

```aro
(Application-End: Success) {
    (* Cleanup on graceful shutdown *)
    Return an <OK: status> for the <shutdown>.
}

(Application-End: Error) {
    (* Cleanup on error *)
    Return an <OK: status> for the <error-handling>.
}
```

### HTTP Route Handlers (Contract-First)

Feature sets are named after `operationId` values from `openapi.yaml`:

```aro
(* openapi.yaml defines: GET /users -> operationId: listUsers *)
(listUsers: User API) { ... }

(* openapi.yaml defines: POST /users -> operationId: createUser *)
(createUser: User API) { ... }

(* openapi.yaml defines: GET /users/{id} -> operationId: getUser *)
(getUser: User API) { ... }
```

### Event Handlers

Feature sets with "Handler" in the business activity. A *domain* event
handler names the event; file and socket handlers use a fixed activity
and are selected by their **feature-set name**:

```aro
(Send Welcome: UserCreated Handler) { ... }        (* domain event, named by the Emit *)
(Handle File Created: File Event Handler) { ... }  (* name must contain created/modified/deleted *)
(Handle Data Received: Socket Event Handler) { ... }
```

The naming rule is easy to miss and fails quietly: a `File Event
Handler` subscribes only if its *name* contains `created`, `modified`
or `deleted` (sockets: `connect`, `disconnect`, `data`, `message`,
`received`). A handler named anything else compiles, passes
`aro check`, and never runs.

## Whitespace and Formatting

ARO is whitespace-insensitive. These are equivalent:

```aro
(* Compact *)
(listUsers: API) { Retrieve the <users> from the <repository>. Return an <OK: status> with <users>. }

(* Expanded *)
(listUsers: API) {
    Retrieve the <users> from the <repository>.
    Return an <OK: status> with <users>.
}
```

### Style Recommendations

- One statement per line
- Indent statements within feature sets
- Use blank lines to separate logical groups
- Keep feature sets focused on a single responsibility

## Reserved Words

The following words have special meaning in ARO:

**Articles**: `a`, `an`, `the`

**Prepositions**: `from`, `to`, `for`, `with`, `into`, `against`, `on`, `via`, `at`, `by`

**Binding keyword**: `as` (used by `Publish as <alias> <variable>`)

**Control Flow**: `when`, `match`, `case`, `otherwise`, `where`, `and`, `or`, `not`, `is`

**Iteration**: `each`, `in`, `parallel`, `concurrency`, `while`, `break`

**Module**: `import`, `require`

**Status**: `OK`, `Created`, `Accepted`, `NoContent`, `BadRequest`, `Unauthorized`, `Forbidden`, `NotFound`, `Conflict`, `Error`

> A reserved word cannot appear as a hyphen-separated segment of an identifier
> either — `<from-date>`, `<price-with-tax>` and `<by-status>` are parse errors
> today ([#566](https://git.ausdertechnik.de/arolang/aro/-/issues/566)). Reach
> for `<start-date>`, `<gross-total>`, `<status-groups>`.

## Next Steps

- [Feature Sets](Guide-Feature-Sets) - Organizing code into feature sets
- [Actions](Guide-Actions) - Complete action reference
- [Variables and Data Flow](Guide-Variables) - Data binding and scoping

