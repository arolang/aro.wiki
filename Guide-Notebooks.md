# Notebooks and the REPL

ARO runs interactively as well as in a directory. There are three ways in, all
sitting on the same session engine, so a snippet behaves the same in each:

| Front-end | Command | For |
|-----------|---------|-----|
| Terminal REPL | `aro repl` | Trying a statement out, poking at a repository |
| Jupyter notebook | `aro kernel install`, then pick **ARO** | Teaching, exploring data, writing something up |
| Machine protocol | `aro repl --json` | Editors and tools driving a session programmatically |

The protocol and cell semantics are specified in
[ARO-0091](https://github.com/arolang/aro/blob/main/Proposals/ARO-0091-jupyter-kernel.md).

## The Terminal REPL

```
$ aro repl
aro> Create the <x> with [3, 1, 2].
aro> Sort the <s> for the <x>.
aro> Log <s> to the <console>.
[1, 2, 3]
```

`aro repl --load defs.aro` pre-loads definitions. For a one-shot script, pipe
straight into `aro` with no subcommand:

```bash
echo 'Compute the <r> from 7 * 6.
Log <r> to the <console>.' | aro
# => 42
```

See [REPL One-Liners](Guide-REPL-One-Liners) for the phrasing that gets bare
statements out of `aro ask` instead of a whole feature set.

## Jupyter

`aro kernel` speaks Jupyter's wire protocol over ZeroMQ **directly** — no
Python, no `ipykernel`. Register it once:

```bash
aro kernel install
```

That writes the kernelspec into your Jupyter data directory. From then on
JupyterLab, VS Code, and DataSpell list **ARO** among the kernels and launch
`aro kernel --connection-file …` themselves.

libzmq is a system dependency, the same way libgit2 is:

```bash
brew install zeromq          # macOS
apt install libzmq3-dev      # Debian/Ubuntu
```

On **Windows**, use the Python shim kernel in `Editor/jupyter-aro/` instead —
it owns an `aro repl --json` subprocess and lets `jupyter_client` handle ZMQ.
The native kernel shares the REPL's POSIX output-capture machinery, so it is
excluded there.

## What a Cell Does

A cell arrives whole and may mix kinds. It is split into units in source order:

| Unit | Recognised by | Effect |
|------|---------------|--------|
| Meta-command | line starts with `:` | Dispatched to the meta-command registry |
| Feature set | `(Name: Activity) { … }` | Compiled and registered in the session |
| Statements | anything else | Executed as one feature-set body |

Consecutive statements stay **one** unit on purpose. Splitting them would
serialise work the language is allowed to overlap — statements defer and force
independently (see [Concurrency](Guide-Concurrency)), so two two-second
requests in one cell take about two seconds, not four.

### Definitions accumulate

Every statement unit is compiled together with the source of every feature set
defined earlier in the session. That is what makes cell-to-cell composition
work — a user-defined action written in cell 1 is callable in cell 5:

```aro
(* Cell 1 *)
(Twice: Action takes <n>) {
    Extract the <v> from the <input: n>.
    Compute the <d> from <v> * 2.
    Return an <OK: status> with { doubled: <d> }.
}
```

```aro
(* Cell 2 *)
Application.Twice the <r> from 21.
Extract the <answer> from the <r: doubled>.
```

The second cell displays `42`.

### The last value displays itself

A cell whose last statement *produces* a value shows it, with no explicit
`Return` — that is why cell 2 above prints `42`. "Produces a value" means the
action's role is `own` or `request`. Nothing is displayed after `Log`, `Store`
or `Publish`: it would either duplicate the output or invent a result the
statement never had.

### Immutability still holds across cells

Re-running a cell that binds a name already bound in the session is an error,
not a silent overwrite:

```
Cannot rebind immutable variable 'a' — it was bound by an earlier input in this session.
Variables in ARO are immutable (ARO-0001). Bind a new name instead:
    Compute the <a-updated> …
or reset the session to start over.
```

Bind a new name, or reset the session with `:clear`.

### Events fire

A `{EventName} Handler` feature set defined in the session is live: an `Emit`
in a later cell dispatches to it with the same routing an application gets —
event type from the business activity, state guards, payload bound as `event`.
After each input the session waits for the handlers it triggered, cascades
included, so handler output lands with the cell that caused it.

Redefining a handler replaces its subscription; clearing the session drops it.

### What does not work in a cell

- **`Keepalive`** (and `Wait`, `Block`) is rejected with an explanation. It
  blocks until the process is signalled, which in a cell is a spinner that
  never stops. Services started by an earlier statement keep running without
  it. `ARO_REPL_ALLOW_BLOCKING=1` overrides.
- **Service-bound handlers** — `Socket Event Handler`, `WebSocket Event
  Handler`, `File Event Handler`, `KeyPress Handler` — are not subscribed.
  Their events come from a server the session never runs. Use `aro run`.
- **Interrupt restarts the kernel.** A cell blocked inside the runtime cannot
  be unwound, so both kernels kill and replace the process — and say so. The
  session's variables and definitions are gone; an honest restart beats a hang.
- **One request at a time.** The protocol is request/response; concurrent
  requests are not supported.

## Completion and Inspection

Completion and hover in a notebook are LSP-backed. The cell is framed exactly
the way execution frames it, compiled, and handed to the same handlers
`aro lsp` serves — so a cell completes the way a document does, plugin verbs
and namespaced qualifiers included. See
[Editor & AI Tooling Discovery](Guide-IDE-Tooling).

## Widgets

Under `aro kernel`, meta-commands bind an `ipywidgets` control to a session
variable:

```
:widget slider <volume> 0 11      IntSlider bound to <volume>
:widget text <name>               Text field bound to <name>
:widget list                      what is bound in this session
```

Dragging the slider writes the session variable, so the next cell computes with
the new value. The binding is the only writer a session variable has —
immutability still holds for code, which is what makes a slider-fed variable
coherent. `:widget` needs the comm layer, so it exists only under `aro kernel`;
`aro repl` reports it as unavailable.

## The Machine Protocol

`aro repl --json` speaks line-delimited JSON on stdio. One request per line,
one or more messages back:

```bash
printf '%s\n' \
  '{"id":1,"type":"execute","code":"Compute the <r> from 6 * 7."}' \
  '{"id":2,"type":"execute","code":"Log <r> to the <console>."}' \
  '{"id":3,"type":"shutdown"}' | aro repl --json
```

```json
{"protocol":1,"type":"ready","version":"dev"}
{"display":{"application/json":42,"text/plain":"42"},"id":1,"status":"ok","type":"result"}
{"id":2,"name":"stdout","text":"42\n","type":"stream"}
{"id":2,"status":"ok","type":"result"}
{"id":3,"status":"ok","type":"result"}
```

Every `stream` message for a cell arrives before that cell's `result` — the
server writes a sentinel into the capture pipe and waits for the reader to
reach it, so the ordering is a guarantee rather than a likelihood.

## `.repl` Notebooks

Solaro, the ARO desktop UI (`aro ui`), edits notebooks as `.repl` files —
JSON documents holding an ordered list of markdown and code cells, run over the
same session protocol. The `Learning/` directory in the repository is a
notebook course written in that format, working through the language one
runnable cell at a time.

## See Also

- [REPL One-Liners](Guide-REPL-One-Liners) — getting bare statements from `aro ask`
- [Editor & AI Tooling Discovery](Guide-IDE-Tooling) — `aro lsp`, `aro mcp`
- [Concurrency](Guide-Concurrency) — why consecutive statements stay one unit
- [User-Defined Actions](Guide-User-Defined-Actions) — what accumulates between cells
