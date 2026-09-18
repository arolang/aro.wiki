# Getting a One-Liner from `aro ask` (for the REPL)

By default, `aro ask` answers with a complete **feature set** — `(Name: Business Activity) { ... }`. That shape is correct for a file you will `aro run`, but wrong for the REPL: a feature set is triggered by an event, so pasting one into `aro repl` (or piping it with `echo '...' | aro`) does nothing. For a quick calculation you want **bare statements** that run immediately and print a result.

## The convention

Phrase the request as a REPL / one-liner request and the model returns bare statements instead of a wrapped feature set. Any of these work:

- Begin the prompt with `REPL:`
- Include the words **one line**, **one-liner**, or **without a feature set wrapper**

```
REPL: sum the list [10, 20, 30]
```

returns:

```aro
Create the <numbers> with [10, 20, 30].
Reduce the <total: Integer> from the <numbers> with sum().
Log <total> to the <console>.
```

## Running a one-liner

Pipe bare statements straight into `aro` (no subcommand = REPL/script mode):

```bash
echo 'Compute the <r> from 7 * 6.
Log <r> to the <console>.' | aro
# => 42
```

or type them into the interactive REPL:

```
$ aro repl
aro> Create the <x> with [3, 1, 2].
aro> Sort the <s> for the <x>.
aro> Log <s> to the <console>.
[1, 2, 3]
```

End every one-liner with a `Log ... to the <console>.` — bare statements in a piped script do not auto-echo the way a full interactive session does.

## Validated one-liners

| Ask | Statements | Prints |
|-----|-----------|--------|
| `REPL: uppercase "hello"` | `Compute the <u: uppercase> from "hello". Log <u> to the <console>.` | `HELLO` |
| `one line: length of [4, 8, 6]` | `Create the <x> with [4,8,6]. Compute the <n: length> from the <x>. Log <n> to the <console>.` | `3` |
| `REPL: average of [4, 8, 6]` | `Create the <x> with [4,8,6]. Reduce the <a: Float> from the <x> with avg(). Log <a> to the <console>.` | `6.00` |
| `REPL: sort [3, 1, 2] ascending` | `Create the <x> with [3,1,2]. Sort the <s> for the <x>. Log <s> to the <console>.` | `[1, 2, 3]` |
| `REPL: first element of [10, 20, 30]` | `Create the <x> with [10,20,30]. Extract the <f: first> from the <x>. Log <f> to the <console>.` | `10` |
| `REPL: filter [{n:1},{n:5},{n:9}] where n > 3 and count` | `Create the <x> with [ {n:1},{n:5},{n:9} ]. Filter the <b> from the <x> where <n> > 3. Compute the <c: length> from the <b>. Log <c> to the <console>.` | `2` |
| `REPL: read config.yaml and log the port` | `Read the <config> from "config.yaml". Extract the <p> from the <config: port>. Log <p> to the <console>.` | value of `port` |

## Forms the model still reaches for — now caught by `aro check`

These used to pass `aro check` and quietly return the wrong value. The Compute
qualifier namespace is closed (GitLab #486) and `Map` validates its `with`
(GitLab #465), so each of them is a **check-time error** that names the right
spelling:

| Wrong | `aro check` says | Right |
|-------|------------------|-------|
| `Compute the <s: sort> from <x>.` | `Unknown Compute qualifier 'sort'` — *Sorting is an action* | `Sort the <s> for the <x>.` |
| `Compute the <r: reverse> from <x>.` | `Unknown Compute qualifier 'reverse'` — *Reversing is an action* | `Reverse the <r> for the <x>.` |
| `Compute the <t: first> from <x>.` | `Unknown Compute qualifier 'first'` — *Element access is an Extract qualifier* | `Extract the <f: first> from the <x>.` |
| `Map the <x> from <items> with <item> * 0.9.` | `Map ignores its 'with' value — there is no per-element binding` | `for each <item> in <items> { … }` |

So a hallucinated qualifier no longer reaches the REPL prompt silently. If the
model hands you one, paste the error back at it — the hints name the fix.

## See also

- Book: *ARO by Hallucination*, Chapter 8 §8.7 "Getting a One-Liner for the REPL"
- `aro repl`, `aro ask` — see `aro --help`
