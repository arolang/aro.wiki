# Grammar Reference

This document provides the complete formal grammar specification for ARO using Extended Backus-Naur Form (EBNF).

## Notation

| Symbol | Meaning |
|--------|---------|
| `=` | Definition |
| `,` | Concatenation |
| `\|` | Alternative |
| `[ ]` | Optional (0 or 1) |
| `{ }` | Repetition (0 or more) |
| `( )` | Grouping |
| `" "` | Terminal string |
| `' '` | Terminal character |
| `(* *)` | Comment |

## Program Structure

```ebnf
(* Top-level program. Imports, if any, come first. *)
program = { import_declaration } , { feature_set } ;

(* Import another ARO application directory by path *)
import_declaration = "import" , path ;

(* Feature set definition *)
feature_set = "(" , feature_name , ":" , business_activity , ")" , block ;

feature_name = identifier ;
business_activity = identifier , { identifier } ;

(* Block of statements *)
block = "{" , { statement } , "}" ;
```

A feature name is a plain identifier. **HTTP routes are not written in the
feature name** — ARO is contract-first: the route lives in `openapi.yaml`, and
the feature set is named after its `operationId`. `(PUT /users/{id}: User API)`
is a syntax error; write `(updateUser: User API)` and let the contract map
`PUT /users/{id}` to it.

Route paths *do* appear inside an API reference, which is the object of a
`Call`:

```ebnf
http_method = "GET" | "POST" | "PUT" | "DELETE" | "PATCH" ;
route_path = "/" , { path_segment , "/" } , [ path_segment ] ;
path_segment = identifier | path_parameter ;
path_parameter = "{" , identifier , "}" ;
```

## Statements

```ebnf
(* Statement types *)
statement = aro_statement
          | guarded_statement
          | publish_statement
          | match_statement
          | foreach_statement
          | while_statement
          | "break" , "." ;

(* Core ARO statement: Action-Result-Object *)
aro_statement = action , [ article ] , result , preposition , [ article ] , object , [ modifiers ] , "." ;

(* Publish statement *)
publish_statement = "Publish" , "as" , alias , variable , "." ;

(* Guarded statement - ARO statement with conditional suffix *)
guarded_statement = aro_statement_base , "when" , condition , "." ;
aro_statement_base = action , [ article ] , result , preposition , [ article ] , object , [ modifiers ] ;

(* Match statements *)
match_statement = "match" , variable , "{" , { match_case } , [ default_case ] , "}" ;
match_case = "case" , pattern , block ;
pattern = literal | regex_literal | variable ;
default_case = "default" , block | "otherwise" , block ;

(* Iteration (ARO-0002 §4) *)
foreach_statement = [ "parallel" ] , "for" , "each" , variable ,
                    [ "at" , variable ] ,
                    "in" , variable ,
                    [ "with" , "<" , "concurrency" , ":" , number , ">" ] ,
                    [ "where" , condition ] ,
                    block ;

while_statement = "while" , condition , block ;
```

`for each` binds the element (and optionally a zero-based index with `at`) for
the duration of the block; `where` filters elements as they are visited.
`parallel for each` runs the iterations concurrently, in non-deterministic
completion order, optionally bounded by `with <concurrency: N>`. A `while`
block repeats while its condition holds; `break.` leaves the innermost loop.

## Actions and Objects

```ebnf
(* Action - the verb, a plain identifier with no angle brackets.
   A namespaced verb reaches a plugin handle (Markdown.ToHTML) or a
   user-defined action (Application.DoubleValue, ARO-0081). *)
action = action_verb | namespace , "." , action_verb ;
action_verb = identifier ;
namespace = "Application" | identifier ;

(* Result - what is produced *)
result = variable | typed_variable ;

(* Object - the source or target *)
object = variable
       | typed_variable
       | literal
       | file_reference
       | api_reference
       | repository_reference ;

(* Modifiers *)
modifiers = where_clause | with_clause | by_clause ;

(* Where clause (ARO-0018 §2). Predicates chain with and/or;
   `and` binds tighter, and parentheses group explicitly.       *)
where_clause  = "where" , where_expr ;
where_expr    = where_term , { "or" , where_term } ;
where_term    = where_factor , { "and" , where_factor } ;
where_factor  = "(" , where_expr , ")" | predicate ;
predicate     = variable , where_op , ( variable | literal | regex_literal )
              | variable , "between" , operand , "and" , operand ;
where_op      = "is" | "is not" | "=" | "==" | "!=" | ">" | "<" | ">=" | "<="
              | "in" | "not in" | "contains" | "starts with" | "ends with"
              | "matches" ;

with_clause = "with" , ( variable | object_literal | literal | aggregate ) ;

(* Reduce's aggregate (ARO-0018 §1.5). A Reduce takes either a
   where clause or an aggregate — never both.                    *)
aggregate = aggregate_fn , "(" , [ variable ] , ")" ;
aggregate_fn = "count" | "sum" | "avg" | "min" | "max" | "first" | "last" ;

(* By clause — the delimiter for Split, the key field for Group and Sort *)
by_clause = "by" , ( string_literal | variable | regex_literal ) ,
            [ "ascending" | "descending" ] ;
```

The field name in a predicate must be **bracketed**: `where <id> is <user-id>`
(or `where <id> = <user-id>`). An unbracketed field (`where id = <user-id>`) is
a syntax error.

`between lo and hi` is inclusive and desugars to `>= lo and <= hi`; the `and`
after `lo` belongs to `between`, so the predicate still chains
(`where <qty> between 2 and 4 and <status> is "paid"`). A predicate value that
is itself a logical expression must be parenthesised: `where <flag> is (<a> or <b>)`.

A malformed `where` clause — unknown operator, dangling `and`, unclosed
parenthesis — is a check-time error naming the clause.

Two narrowings apply to the general form:

- `Delete … where` keeps exactly one predicate; a compound condition is
  rejected by `aro check`.
- On a repository `Retrieve`, a *single* predicate is currently matched on
  equality regardless of the operator written
  ([#565](https://git.ausdertechnik.de/arolang/aro/-/issues/565)). Chained
  predicates and the `Filter` action honour the operator.

## Expressions

The `object` of a Compute statement may be an arithmetic or string expression:

```ebnf
expression = operand , { arith_op , operand } ;
operand    = variable | number | string_literal ;
arith_op   = "+" | "-" | "*" | "/" | "%" | "++" ;
```

`++` is the string-concatenation operator (e.g., `Compute the <full> from <first> ++ <last>.`).

## Variables and Types

```ebnf
(* Variable forms *)
variable = "<" , identifier , ">" ;
typed_variable = "<" , identifier , ":" , type_hint , ">" ;
qualified_variable = "<" , identifier , ":" , qualifier , ">" ;

(* Type hints *)
type_hint = "JSON" | "bytes" | "List" | "String" | "Number" | "Boolean" | "Date" | identifier ;

(* Qualifier for accessing properties *)
qualifier = identifier , { identifier } ;

(* Alias for publishing *)
alias = "<" , identifier , ">" ;
```

## References

```ebnf
(* File reference *)
file_reference = "<" , "file:" , ( string_literal | variable ) , ">" ;

(* Directory reference *)
directory_reference = "<" , "directory:" , string_literal , ">" ;

(* API reference *)
api_reference = "<" , api_name , ":" , [ http_method ] , route_path , ">" ;
api_name = identifier ;

(* Repository reference *)
repository_reference = "<" , identifier , "-repository" , ">" ;

(* Host reference *)
host_reference = "<" , "host:" , string_literal , ">" ;
```

## Conditions

```ebnf
(* Condition expressions *)
condition = comparison | existence_check | boolean_condition ;

(* Comparisons *)
comparison = variable , comparison_op , ( variable | literal | regex_literal ) ;
comparison_op = "is" | "is not" | "=" | "!=" | ">" | "<" | ">=" | "<="
              | "in" | "not in" | "contains" | "starts with" | "ends with"
              | "matches" | "between" ;

(* Existence checks *)
existence_check = variable , ( "is empty" | "is not empty" ) ;

(* Boolean combinations *)
boolean_condition = condition , boolean_op , condition ;
boolean_op = "and" | "or" ;

(* Negation *)
negation = "not" , condition ;
```

## Literals

```ebnf
(* Literal values *)
literal = string_literal | number | boolean | object_literal ;

(* String literal. A plain "…" string spans lines — a newline inside it
   is content, with no dedent. The `"""` delimiter was removed (GitLab
   #524) and now produces a dedicated error.                          *)
string_literal = '"' , { string_char | interpolation } , '"' ;
string_char = (* any character except " and $, newlines included *) | escape_sequence ;
escape_sequence = "\\" , ( '"' | "\\" | "n" | "t" | "r" ) ;
interpolation = "${" , ( identifier | qualified_variable ) , "}" ;

(* Number literal — decimal, hex (0x...), binary (0b...).
   Underscores are allowed between digits as a readability separator
   (ARO-0082, which supersedes ARO-0056) and are stripped during parsing. *)
number = decimal_number | hex_number | binary_number ;
decimal_number = [ "-" ] , digit_run , [ "." , digit_run ] , [ exponent ] ;
hex_number     = "0x" , hex_run ;
binary_number  = "0b" , bin_run ;
digit_run      = digit , { digit | "_" , digit } ;
hex_run        = hex_digit , { hex_digit | "_" , hex_digit } ;
bin_run        = ( "0" | "1" ) , { ( "0" | "1" ) | "_" , ( "0" | "1" ) } ;
exponent       = ( "e" | "E" ) , [ "+" | "-" ] , digit_run ;

(* Boolean literal *)
boolean = "true" | "false" ;

(* Object literal *)
object_literal = "{" , [ property , { "," , property } ] , "}" ;
property = property_name , ":" , ( literal | variable ) ;
property_name = identifier | string_literal ;

(* Regex literal *)
regex_literal = "/" , regex_body , "/" , [ regex_flags ] ;
regex_body = { regex_char | regex_escape } ;
regex_char = (* any character except "/" and newline *) ;
regex_escape = "\\" , (* any character *) ;
regex_flags = { "i" | "s" | "m" | "g" } ;
```

### Regex Flags

| Flag | Description |
|------|-------------|
| `i` | Case insensitive matching |
| `s` | Dot matches newlines (dotall) |
| `m` | Multiline mode (^ and $ match line boundaries) |
| `g` | Global (reserved for future replace operations) |

## Lexical Elements

```ebnf
(* Identifier *)
identifier = letter , { letter | digit | "-" } ;
(* Caveat: a hyphen-separated segment that is itself a preposition is
   currently rejected — <from-date>, <price-with-tax>, <sorted-by-name>
   do not parse. See GitLab #566.                                      *)

(* Article *)
article = "a" | "an" | "the" ;

(* Preposition — the ten prepositions recognised by the lexer.
   Note: "as" is a binding keyword (Publish as ...), not a preposition. *)
preposition = "from" | "to" | "for" | "with" | "into" | "against"
            | "via" | "on" | "at" | "by" ;

(* Basic character classes *)
letter = "a" | "b" | ... | "z" | "A" | "B" | ... | "Z" ;
digit = "0" | "1" | ... | "9" ;

(* Whitespace (ignored) *)
whitespace = " " | "\t" | "\n" | "\r" ;

(* Comment. Block comments do not nest — the first "*)" closes.
   "//" comments run to the end of the line.                    *)
comment = block_comment | line_comment ;
block_comment = "(*" , { any_char } , "*)" ;
line_comment  = "//" , { any_char_except_newline } ;
```

## Special Feature Sets

```ebnf
(* Application lifecycle *)
application_start = "(" , "Application-Start" , ":" , business_activity , ")" , block ;
application_end_success = "(" , "Application-End" , ":" , "Success" , ")" , block ;
application_end_error = "(" , "Application-End" , ":" , "Error" , ")" , block ;

(* Event handlers *)
event_handler = "(" , handler_name , ":" , event_type , "Handler" , ")" , block ;
handler_name = identifier , { identifier } ;
event_type = identifier ;
```

## API Definitions

```ebnf
(* API definition block *)
api_definition = "api" , identifier , "{" , { api_property } , "}" ;
api_property = property_name , ":" , ( string_literal | object_literal ) , ";" ;
```

## Complete Examples

### Minimal Program

```
program = feature_set
        = "(" , "Application-Start" , ":" , "Test" , ")" , block
        = "(" , "Application-Start" , ":" , "Test" , ")" , "{" , statement , "}"
        = "(" , "Application-Start" , ":" , "Test" , ")" , "{" , aro_statement , "}"
        = "(" , "Application-Start" , ":" , "Test" , ")" , "{" ,
            "Return" , "an" , "<OK: status>" , "for" , "the" , "<startup>" , "." ,
          "}"
```

### ARO Statement Parse

```
"Extract the <user-id> from the <request: parameters>."

= aro_statement
= action , article , result , preposition , article , object , "."
= "Extract" , "the" , "<user-id>" , "from" , "the" , "<request: parameters>" , "."
```

### Guarded Statement Parse

```
"Return a <NotFound: status> for the <user> when <user> is empty."

= guarded_statement
= aro_statement_base , "when" , condition , "."
= action , result , preposition , object , "when" , existence_check , "."
= "Return" , "a" , "<NotFound: status>" , "for" , "the" , "<user>" , "when" , "<user>" , "is empty" , "."
```

## Precedence

Operator precedence (highest to lowest):

1. Parentheses `( )`
2. `not`
3. Comparisons (`is`, `is not`, `>`, `<`, `>=`, `<=`)
4. `and`
5. `or`

## Reserved Words

The following identifiers are reserved:

**Articles:** `a`, `an`, `the`

**Prepositions:** `from`, `to`, `for`, `with`, `into`, `against`, `via`, `on`, `at`, `by`

**Binding keyword:** `as` (used by `Publish as <alias> <variable>`)

**Control Flow:** `when`, `match`, `case`, `default`, `otherwise`, `where`, `and`, `or`, `not`, `is`

**Iteration:** `each`, `in`, `parallel`, `concurrency`, `while`, `break` (`for` and `at` do double duty as prepositions)

**Module:** `import`, `require`

**Literals:** `true`, `false`, `empty`

**Recognised status names:** `OK` (200), `Created` (201), `Accepted` (202), `NoContent` (204), `BadRequest` (400), `Unauthorized` (401), `Forbidden` (403), `NotFound` (404), `Conflict` (409), `Error` (500). Any other status name is accepted syntactically but maps to `200 OK` at runtime.

**Special:** `Application-Start`, `Application-End`, `Success`, `Error`, `Handler`

## File Encoding

ARO source files must be encoded in UTF-8. The `.aro` file extension is required.
