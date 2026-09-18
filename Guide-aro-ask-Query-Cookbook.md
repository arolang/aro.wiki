# `aro ask` Query Cookbook

A catalogue of the kinds of things you can ask the local `aro ask` assistant, grouped by intent. Copy a pattern, swap in your own nouns. For single REPL lines see [Guide REPL One-Liners](Guide-REPL-One-Liners).

---

## 1. Knowledge — learning the language

Ask about how ARO works. The model was trained on the proposals, the books, and the action list.

- `What is a feature set and how is it triggered?`
- `How do events work in ARO? Show an emit and a handler.`
- `Which actions are in the REQUEST role versus the RESPONSE role?`
- `What is the difference between Compute and Reduce?`
- `How does ARO's error philosophy work — where do I handle a missing record?`
- `What prepositions does the Retrieve action take?`
- `Explain lazy execution and when a future is forced.`
- `Is there a reverse action for lists?` *(answer: yes — `Reverse the <r> for the <x>.`)*
- `What statuses can I return? List the HTTP status names.`

## 2. One-liners — quick REPL calculations

Prefix with `REPL:` or say "one line" to get bare statements you can paste into `aro repl` or pipe with `echo '...' | aro`.

- `REPL: sum the list [10, 20, 30]`
- `REPL: uppercase "hello"`
- `REPL: sort [3, 1, 2] ascending`
- `REPL: first element of [10, 20, 30]`
- `REPL: filter [{n:1},{n:5},{n:9}] where n > 3 and count`
- `one line: read config.yaml and log the port`

## 3. Applications — building something runnable

Ask for a complete feature set or a whole small app. Build one feature set at a time and run `aro check` after each.

- `Write an Application-Start that starts an HTTP server and keeps it alive.`
- `Write a feature set listUsers that returns all users from the user-repository.`
- `Write a createUser endpoint: extract the body, create the user, store it, emit UserCreated, return Created.`
- `Write a getUser endpoint that returns NotFound when the user does not exist.`
- `Write an event handler that sends a welcome email when UserRegistered fires.`
- `Write a repository observer that logs every change to the order-repository.`
- `Build a small inventory service: an Application-Start, a stock endpoint, and a LowStock event handler.`
- `Write an Application-Start that watches the current directory and handles file events.`

## 4. Debug sessions — fixing what is broken

`aro ask` can read your files, run `aro check`, and apply fixes. Point it at the problem.

- `/fix` — run the checker and apply the fixes it reports
- `aro check fails on users.aro — read it and tell me why.`
- `This feature set parses but never triggers. Here is the name and my openapi.yaml — what is wrong?` *(usually the name must equal the operationId)*
- `The model gave me "Process the order" but aro check says Process is not a verb. What should it be?`
- `Why does 'Compute the <s: sort> from the <x>' fail aro check?` *(sorting is an action, not a qualifier: `Sort the <s> for the <x>.`)*
- `My Reduce prints 15.00 but I expected 15 — why the decimals?`
- `Remove the error handling from this feature set — ARO handles that at runtime.`
- `Rename the variables in this feature set to avoid the immutable-rebind error.`

## 5. Data & collections — Spark-style work

- `Filter a list of orders to those over 100 and count them.`
- `Group a list of users by country.`
- `Sum the totals of all active orders.`
- `Intersect two lists of tags.`
- `Read a CSV file, split it into rows, and count them.`
- `Transform a list of prices by applying a 10 percent discount.` *(use a for-each loop; Map projects a field name, it has no per-element binding)*

## 6. Git & DevOps

- `Get the current git status and log it.`
- `Stage all changes and commit with a message.`
- `Clone a repository from a URL into a local path.`
- `Check out a branch called feature/login.`
- `Tag the current commit as v1.0.0.`

## 7. Meta — working with the assistant itself

`/help` lists them all. The ones worth knowing:

| Command | Does |
|---------|------|
| `/clean` | Reset the conversation context (do this often) |
| `/index` | Build the retrieval index so the model can find files |
| `/search` | Query that index |
| `/fix` | Run `aro check` and apply the repairs it reports |
| `/explain` | Explain a file or a diagnostic |
| `/docs` | Pull up the proposal or guide text for a topic |
| `/openapi` | Generate or update the OpenAPI contract |
| `/plugin` | Scaffold, install or inspect a plugin |
| `/model` | Show or switch the local model |
| `/tools` | List the tools the assistant can call |
| `/show` | Show the current context |
| `/mcp` | MCP server configuration |
| `/quit`, `/exit` | Leave |

- `What actions exist for the file system?`
- `Show me the plan before you write the code.`

---

**Tips:** keep prompts precise, run `aro check` after every generation, and `/clean` between tasks. See Book *ARO by Hallucination*, Chapter 8 (Tips and Tricks) for the full guide.
