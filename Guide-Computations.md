# Computations

Computations transform data within a feature set. The `Compute` action is the primary tool for deriving new values from existing data through built-in operations, arithmetic expressions, and custom plugins.

## Overview

The Compute action belongs to the **OWN** semantic role - it transforms data internally without external side effects.

### When to Use Compute vs Create

| Use Case | Action | Example |
|----------|--------|---------|
| Derive a value from another | Compute | `Compute the <length> from the <message>.` |
| Create a new object literal | Create | `Create the <user> with { name: "John" }.` |
| Apply a named operation | Compute | `Compute the <hash> from the <password>.` |
| Perform arithmetic | Compute | `Compute the <total> from <price> * <quantity>.` |

## Built-in Operations

The qualifier namespace is **closed** (ARO-0019 §3.3). A Compute qualifier must
resolve to one of the built-ins below, a plugin qualifier (`handle.qualifier`),
a chain (`a|b`), or a date offset (`-7d`). Anything else is an error at check
time, naming the closest match:

```
error: Unknown Compute qualifier 'notaqualifier'
  hint: Plugin qualifiers are namespaced: <bogus: handle.notaqualifier>
  hint: Run `aro actions --qualifiers` for the full set
```

That used to be a silent pass-through — an invented qualifier compiled, passed
`aro check`, exited `[OK]`, and returned the input unchanged, so the program
printed the wrong value (GitLab #486). `aro actions --qualifiers` prints the
live set, plugins included.

### Text

| Operation | Description | Input Types |
|-----------|-------------|-------------|
| `uppercase` | Convert to UPPERCASE | String |
| `lowercase` | Convert to lowercase | String |
| `trim` | Strip leading and trailing whitespace | String |
| `replace` | Substring replacement; `with { find: …, replace: … }` | String |
| `clip` | Truncate to a width; `with 40` | String |
| `lines` | Split into a list of lines (no phantom trailing element) | String |
| `markdown` | Render markdown to HTML | String |

### Collections and Numbers

| Operation | Description | Input Types |
|-----------|-------------|-------------|
| `length` | Character/element count | String, Array, Dictionary |
| `count` | Alias for `length` | String, Array, Dictionary |
| `take` | First N elements; `with 3` | String, Array |
| `unique` | Remove duplicates, preserving first-seen order | String, Array |
| `join` | Join into a string; `with { separator: ", " }` | Array |
| `sum` | Total of a numeric collection | Array |
| `avg` / `average` | Arithmetic mean | Array |
| `random` | A random element, or a random Int below a bound | String, Array, Int, Float |
| `fixed` | Round to N decimal places (2 by default); `with 3` | Int, Float, String |
| `identity` | Return input unchanged | Any |

### Hashing, Encoding and Escaping

| Operation | Description | Input Types |
|-----------|-------------|-------------|
| `hash` / `sha256` | SHA-256 digest, hex-encoded | Any |
| `html-escape` | Escape `& < > " '` for HTML | String |
| `json-escape` | Escape for a JSON string literal | String |
| `url-encode` / `url-decode` | Percent-encode a query value | String |
| `base64-encode` / `base64-decode` | Standard Base64 | String |
| `base64url-encode` / `base64url-decode` | URL-safe Base64 (JWTs) | String |

Whether the template engine escapes for you depends on the template's
extension. A template whose path ends `.html` or `.htm` escapes what it prints;
`.tpl`, `.txt` and `.md` do not — so a `.tpl` that emits HTML still needs
`html-escape` (GitLab #476).

Both output forms follow the same rule — `Print <x> to the <template>.` and the
`{{ <x> }}` shorthand — and each opts out its own way: `<template: raw>` for
`Print`, the `| raw` filter for the shorthand. Escaping runs *after* the
filters, so `{{ <body> | markdown | raw }}` is how a markup-emitting filter
stays markup.

Do not hand-escape into an escaping template, or the reader sees `&amp;lt;`.

### Dates

| Operation | Description | Input Types |
|-----------|-------------|-------------|
| `date` | Parse an ISO 8601 string into a date | String |
| `format` | Render a date | Date |
| `distance` | Distance between two dates; `to <other>` | Date |

### Sets

| Operation | Description | Input Types |
|-----------|-------------|-------------|
| `intersect` | Elements in both; `with <other>` | Array, Dictionary |
| `difference` | Elements in A not in B; `with <other>` | Array, Dictionary |
| `union` | All unique elements; `with <other>` | Array, Dictionary |

### Chaining

Qualifiers chain with `|`, each stage resolving like a lone qualifier:

```aro
Compute the <slug: lowercase|trim> from the <title>.
```

### Not Qualifiers

Two shapes are commonly mistaken for qualifiers, and the check-time diagnostic
names both:

- **Sorting, reversing and element access are actions**, not qualifiers:
  `Sort the <ranked> for the <users> by "score".`,
  `Reverse the <backwards> for the <items>.`,
  `Extract the <first-item: first> from the <items>.`
- **A result *type* uses `as`**, because the qualifier slot selects an
  operation: `Compute the <n> as Float from <s>.`

### String Length

```aro
Compute the <length> from the <message>.
Compute the <count> from the <text>.
```

Returns the number of characters in a string:

```aro
(* message = "Hello, World!" *)
Compute the <length> from the <message>.
(* length = 13 *)
```

### Collection Size

The same operations work on arrays and dictionaries:

```aro
(* items = ["apple", "banana", "cherry"] *)
Compute the <count> from the <items>.
(* count = 3 *)

(* config = { host: "localhost", port: 8080 } *)
Compute the <length> from the <config>.
(* length = 2 *)
```

### Case Transformations

```aro
Compute the <upper: uppercase> from the <text>.
Compute the <lower: lowercase> from the <text>.
```

Example:

```aro
(* text = "Hello, World!" *)
Compute the <upper: uppercase> from the <text>.
(* upper = "HELLO, WORLD!" *)

Compute the <lower: lowercase> from the <text>.
(* lower = "hello, world!" *)
```

### Hashing

```aro
Compute the <hash> from the <password>.
Compute the <digest: sha256> from the <payload>.
```

Returns the SHA-256 digest as a hex string. `sha256` is an alias of `hash`.

## Naming Results

By default, the operation name becomes the variable name:

```aro
Compute the <length> from the <message>.  (* binds to 'length' *)
```

### The Qualifier-as-Name Syntax

When you need multiple results of the same operation, use a qualifier to specify the operation while the base becomes the variable name:

```aro
Compute the <variable: operation> from the <input>.
```

This syntax separates:
- **Base** (`variable`): The variable name to bind the result
- **Qualifier** (`operation`): The operation to perform

### Example: Comparing Two Lengths

```aro
(Compare Messages: String Analysis) {
    Extract the <greeting> from the <input: greeting> with "Hello, World!".
    Extract the <farewell> from the <input: farewell> with "Goodbye!".

    (* Compute lengths with distinct variable names *)
    Compute the <greeting-length: length> from the <greeting>.
    Compute the <farewell-length: length> from the <farewell>.

    (* Both values are available - e.g. compare them in a guard *)
    Log "Greeting is longer" to the <console> when <greeting-length> > <farewell-length>.

    Return an <OK: status> with {
        greeting: <greeting-length>,
        farewell: <farewell-length>
    }.
}
```

### Example: Multiple Transformations

```aro
(Text Formatting: String Operations) {
    Extract the <text> from the <input> with "Mixed Case Text".

    (* All three variables are distinct *)
    Compute the <original-length: length> from the <text>.
    Compute the <upper-case: uppercase> from the <text>.
    Compute the <lower-case: lowercase> from the <text>.

    Return an <OK: status> with {
        original: <text>,
        length: <original-length>,
        upper: <upper-case>,
        lower: <lower-case>
    }.
}
```

## Arithmetic Operations

Compute supports arithmetic expressions with these operators:

| Operator | Description | Example |
|----------|-------------|---------|
| `+` | Addition | `<price> + <tax>` |
| `-` | Subtraction | `<balance> - <withdrawal>` |
| `*` | Multiplication | `<quantity> * <price>` |
| `/` | Division | `<total> / <count>` |
| `%` | Modulo | `<value> % 2` |
| `++` | String concatenation | `<first> ++ <last>` |

### Arithmetic Examples

```aro
(Calculate Order: Shopping Cart) {
    Extract the <price> from the <item: price> with 100.
    Extract the <quantity> from the <item: quantity> with 3.

    (* Compute subtotal *)
    Compute the <subtotal> from <price> * <quantity>.

    (* Compute tax (8%) *)
    Compute the <tax> from <subtotal> * 0.08.

    (* Compute total *)
    Compute the <total> from <subtotal> + <tax>.

    Return an <OK: status> with {
        subtotal: <subtotal>,
        tax: <tax>,
        total: <total>
    }.
}
```

### String Concatenation

```aro
Compute the <full-name> from <first-name> ++ " " ++ <last-name>.
Compute the <greeting> from "Hello, " ++ <name> ++ "!".
```

## Set Operations

ARO provides three polymorphic set operations that work across Lists, Strings, and Objects.

### Operations

| Operation | Description | Syntax |
|-----------|-------------|--------|
| `intersect` | Elements in both | `Compute the <result: intersect> from <a> with <b>.` |
| `difference` | Elements in A not in B | `Compute the <result: difference> from <a> with <b>.` |
| `union` | All unique elements | `Compute the <result: union> from <a> with <b>.` |

### List Operations

```aro
Create the <list-a> with [2, 3, 5].
Create the <list-b> with [1, 2, 3, 4].

Compute the <common: intersect> from <list-a> with <list-b>.
(* Result: [2, 3] *)

Compute the <a-only: difference> from <list-a> with <list-b>.
(* Result: [5] *)

Compute the <all: union> from <list-a> with <list-b>.
(* Result: [2, 3, 5, 1, 4] *)
```

### Multiset Semantics

When lists contain duplicates, intersect preserves duplicates up to the minimum count:

```aro
Create the <a> with [1, 2, 2, 3].
Create the <b> with [2, 2, 2, 4].

Compute the <common: intersect> from <a> with <b>.
(* Result: [2, 2] — two 2s appear in both *)
```

### String Operations

```aro
Compute the <shared: intersect> from "hello" with "bello".
(* Result: "ello" *)

Compute the <unique: difference> from "hello" with "bello".
(* Result: "h" *)
```

### Object Operations (Deep)

For objects, set operations perform deep recursive comparison:

```aro
Create the <obj-a> with { name: "Alice", age: 30 }.
Create the <obj-b> with { name: "Alice", age: 31 }.

Compute the <common: intersect> from <obj-a> with <obj-b>.
(* Result: { name: "Alice" } — only matching key-value pairs *)
```

### Type Behavior Summary

| Operation | Lists | Strings | Objects |
|-----------|-------|---------|---------|
| **intersect** | Elements in both (multiset) | Chars in both | Keys with matching values |
| **difference** | In A, not in B | Chars in A, not in B | Keys in A, not matching B |
| **union** | A preserved + unique from B | A preserved + unique from B | Merge (A wins conflicts) |

## Extending via Plugins

The qualifier namespace is closed to invented names, but not to your project: a
plugin can register **qualifiers** of its own, and the runtime adds them to
`QualifierRegistry` alongside the built-ins. That is the whole mechanism — there
is no separate computation API to implement.

A plugin's qualifiers are **namespaced** by the handle it declares, so they can
never collide with a built-in or with another plugin. Declare the handle at the
root of `plugin.yaml`, in PascalCase:

```yaml
name: plugin-hash
version: 1.0.0
handle: Hash
provides:
  - type: swift-plugin
    path: Sources/
```

The qualifier names themselves are declared plainly — no prefix — in the
plugin's metadata; the runtime registers each one as `handle.qualifier`.

### Creating a Custom Computation Plugin

Scaffold the plugin with `aro new plugin hash --lang swift`, then give it
qualifier handlers:

```swift
// Plugins/plugin-swift-hash/Sources/HashPlugin.swift
import Foundation
import CryptoKit
import AROPluginKit

@AROExport
private let plugin = AROPlugin(name: "hash-plugin", version: "1.0.0", handle: "Hash")
    .qualifier("sha256", inputTypes: ["String"],
               description: "Compute SHA-256 hash") { params in
        guard let str = params.stringValue else {
            return .failure("sha256 requires a string")
        }
        let digest = SHA256.hash(data: Data(str.utf8))
        return .success(digest.map { String(format: "%02x", $0) }.joined())
    }
    .qualifier("md5", inputTypes: ["String"],
               description: "Compute MD5 hash") { params in
        guard let str = params.stringValue else {
            return .failure("md5 requires a string")
        }
        let digest = Insecure.MD5.hash(data: Data(str.utf8))
        return .success(digest.map { String(format: "%02x", $0) }.joined())
    }
```

Use in ARO with the qualifier syntax:

```aro
Compute the <hash: Hash.sha256> from the <password>.
Compute the <checksum: Hash.md5> from the <content>.
```

In a feature set:

```aro
(Hash Password: Security) {
    Extract the <password> from the <input: password>.

    (* Use custom sha256 computation from plugin (namespaced by the plugin handle) *)
    Compute the <password-hash: Hash.sha256> from the <password>.

    Return an <OK: status> with <password-hash>.
}
```

### Plugin Discovery

Plugins are discovered automatically from the `Plugins/` directory beside your
application, one subdirectory per plugin, each with a `plugin.yaml` — the layout
`aro new plugin` scaffolds and `aro add` installs. A lowercase `plugins/` is
still read, with a deprecation warning, and will stop being read (GitLab #848).

`aro actions --qualifiers` lists the live set, plugin qualifiers included. See
the [Package Manager](Guide-Package-Manager) chapter for full details on plugin
development.

## Common Patterns

### Aggregation

```aro
Retrieve the <orders> from the <order-repository>.
Compute the <order-count: count> from the <orders>.
```

### Derived Values

```aro
Extract the <price> from the <product: price>.
Extract the <discount> from the <promotion: percent>.
Compute the <discount-amount> from <price> * (<discount> / 100).
Compute the <final-price> from <price> - <discount-amount>.
```

### Normalization

```aro
Extract the <email> from the <user: email>.
Compute the <normalized-email: lowercase> from the <email>.
```

### Chaining Computations

```aro
Compute the <base-price> from <quantity> * <unit-price>.
Compute the <discounted> from <base-price> * (1 - <discount>).
Compute the <taxed> from <discounted> * (1 + <tax-rate>).
Compute the <final: identity> from <taxed>.
```

## Related Actions

| Action | Purpose |
|--------|---------|
| Create | Create new objects from literals |
| Transform | Type conversions (string → int, etc.) |
| Validate | Check values against rules |
| Compare | Compare two values |

## See Also

- [Actions](Guide-Actions) - Overview of all actions
- [Variables](Guide-Variables) - Variable binding and scoping
- [Reference: Actions](Reference-Actions) - The Compute qualifier table, and every other action
- [Language Fundamentals Specification](https://github.com/arolang/aro/blob/main/Proposals/ARO-0001-language-fundamentals.md) - Core syntax including qualifier-as-name
