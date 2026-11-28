# ARO Documentation

Welcome to the ARO programming language documentation.

ARO (Action-Result-Object) is a declarative domain-specific language for expressing business features in a human-readable format. ARO programs describe *what* should happen using natural language constructs, and the runtime handles *how* it executes.

## About ARO

ARO is designed for building event-driven applications with clear, readable business logic. Key characteristics include:

- **Declarative Syntax**: Express intent, not implementation details
- **Event-Driven Architecture**: Feature sets respond to events automatically
- **Multi-File Applications**: Organize code across files without imports
- **Built-in Services**: HTTP server/client, file system, sockets out of the box

## Documentation

### Getting Started

| Document | Description |
|----------|-------------|
| [Installation](Installation) | Getting the `aro` binary onto your machine |
| [Getting Started](Getting-Started) | Install ARO and write your first application |
| [A Tour of ARO](Language-Tour) | A comprehensive introduction to ARO's features |
| [Start With ARO](Start-With-ARO) | A worked first project |
| [Comparing ARO to Other Languages](Comparing-ARO-to-Other-Languages) | Where ARO sits next to Swift, Haskell, SQL and the rest |

### Language Guide

Detailed documentation of ARO language features:

**Fundamentals**

| Chapter | Description |
|---------|-------------|
| [The Basics](Guide-The-Basics) | Fundamental concepts, syntax, and structure |
| [Feature Sets](Guide-Feature-Sets) | Defining and organizing feature sets |
| [Actions](Guide-Actions) | Built-in actions and the ARO statement pattern |
| [Variables and Data Flow](Guide-Variables) | Variable binding, scoping, and publishing |
| [Type System](Guide-Type-System) | Primitives, collections, and OpenAPI types |
| [Control Flow](Guide-Control-Flow) | Conditionals, guards, and branching |
| [Error Handling](Guide-Error-Handling) | The "Code Is The Error Message" philosophy |
| [Computations](Guide-Computations) | Calculation and expression evaluation |
| [Dates](Guide-Dates) | Working with date and time values |
| [Concurrency](Guide-Concurrency) | Async feature sets, sync statements |

**Runtime & Events**

| Chapter | Description |
|---------|-------------|
| [Events](Guide-Events) | Event-driven programming and handlers |
| [Application Lifecycle](Guide-Application-Lifecycle) | Start, run, and shutdown |
| [Services](Guide-Services) | Built-in service architecture |

**I/O & Communication**

| Chapter | Description |
|---------|-------------|
| [HTTP Services](Guide-HTTP-Services) | HTTP server operations |
| [HTTP Client](Guide-HTTP-Client) | Making HTTP requests |
| [WebSockets](Guide-WebSockets) | Real-time bidirectional communication |
| [File System](Guide-File-System) | File I/O and directory watching |
| [Sockets](Guide-Sockets) | TCP communication |
| [Repositories](Guide-Repositories) | Data storage and management |
| [Store Files](Guide-Store-Files) | File-backed repositories seeded from `.store` files |

**Advanced**

| Chapter | Description |
|---------|-------------|
| [Data Pipelines](Guide-Data-Pipelines) | Filter, Map, Reduce for collection processing |
| [Streaming Execution](Guide-Streaming-Execution) | Process large datasets with constant memory |
| [Streams and Materialization](Guide-Streams-and-Materialization) | Request bodies that stream vs. bodies that become values |
| [Context-Aware Responses](Guide-Context-Aware-Responses) | Dynamic response generation |
| [System Commands](Guide-System-Commands) | External command execution |
| [Git](Guide-Git) | Native Git via libgit2: status, log, stage, commit, push/pull, clone, checkout, tag |

### Language Reference

Formal language specification:

| Document | Description |
|----------|-------------|
| [Grammar](Reference-Grammar) | Complete EBNF grammar specification |
| [Statements](Reference-Statements) | Statement types and syntax |
| [Actions Reference](Reference-Actions) | Complete action verb reference |
| [System Objects](Reference-System-Objects) | `console`, `request`, `file`, `git`, `env`, and the rest |

### Extending ARO

| Document | Description |
|----------|-------------|
| [Action Developer Guide](Action-Developer-Guide) | Creating custom actions in Swift |
| [User-Defined Actions](Guide-User-Defined-Actions) | `Application.<Name>` actions written in ARO itself |
| [Package Manager](Guide-Package-Manager) | Installing and publishing plugins |
| [Editor & AI Tooling Discovery](Guide-IDE-Tooling) | `aro lsp`, `aro mcp`, editor extensions |
| [Notebooks & the REPL](Guide-Notebooks) | `aro repl`, `aro kernel`, Jupyter, `.repl` notebooks |
| [REPL One-Liners](Guide-REPL-One-Liners) | Getting bare statements out of `aro ask` |
| [`aro ask` Query Cookbook](Guide-aro-ask-Query-Cookbook) | Prompts that work |

### Deployment

| Document | Description |
|----------|-------------|
| [Static Binaries](Guide-Static-Binaries) | What `aro build` output depends on, per platform; fully static Linux via `--target linux-musl`, cross builds from macOS |
| [Linux Deployment](Guide-Linux-Deployment) | `--static`, `--dynamic` and musl on Linux; Docker runtime images |

## Quick Example

```aro
(* Application entry point *)
(Application-Start: Hello World) {
    Log "Hello, ARO!" to the <console>.
    Return an <OK: status> for the <startup>.
}

(* Graceful shutdown *)
(Application-End: Success) {
    Log "Goodbye!" to the <console>.
    Return an <OK: status> for the <shutdown>.
}
```

Run with:
```bash
aro run ./HelloWorld
```

## Resources

- [Evolution Proposals](https://github.com/arolang/aro/tree/main/Proposals) - Language design proposals
- [Examples](https://github.com/arolang/aro/tree/main/Examples) - Example applications
- [GitHub Repository](https://github.com/arolang/aro) - Source code
- [Mastodon](https://social.uitsmijter.io/@aro) - Daily language tips and updates

## Version

This documentation tracks the current release series, 0.12.x. ARO is
pre-1.0: the language is still moving, and a page can describe behaviour that a
later release changes. `aro --version` prints the build you have.
