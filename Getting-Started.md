# Getting Started with ARO

This guide walks you through installing ARO and creating your first application.

## Installation

### Prerequisites

- macOS 15.0+, Linux, or Windows — `Package.swift` declares `.macOS(.v15)`.
  Windows is supported with caveats: see the Platform Support table in the
  [README](https://github.com/arolang/aro/blob/main/README.md) for what works
  where.
- Swift 6.3 or later

### Building from Source

```bash
git clone https://github.com/arolang/aro.git
cd aro
swift build -c release
sudo cp .build/release/aro /usr/local/bin/
```

Running interpreted programs needs nothing else. Compiling to a native binary
with `aro build` needs LLVM as well — see [Installation](Installation).

## Your First ARO Application

### Step 1: Create a Project Directory

```bash
mkdir HelloWorld
cd HelloWorld
```

### Step 2: Create main.aro

```aro
(Application-Start: Hello World) {
    Log "Hello, World!" to the <console>.
    Return an <OK: status> for the <startup>.
}
```

### Step 3: Run Your Application

```bash
aro run ./HelloWorld
```

## Creating a Web API

ARO uses contract-first HTTP development. Define routes in `openapi.yaml`:

### Directory Structure

```
HelloAPI/
├── openapi.yaml      # Required: Defines HTTP routes
├── main.aro          # Application lifecycle
└── handlers.aro      # Feature sets matching operationIds
```

### openapi.yaml

```yaml
openapi: 3.0.3
info:
  title: Hello API
  version: 1.0.0

paths:
  /hello:
    get:
      operationId: sayHello
      responses:
        '200':
          description: Success
```

### main.aro

```aro
(Application-Start: Hello API) {
    Log "Hello API starting..." to the <console>.

    (* Without this statement no port is opened, even with an openapi.yaml *)
    Start the <http-server> with <contract>.

    Keepalive the <application> for the <events>.
    Return an <OK: status> for the <startup>.
}
```

`Start the <http-server> with <contract>.` is what actually binds the port.
The contract supplies the routes *and* the port: the server listens on the port
in the first `servers:` URL of `openapi.yaml`, or on **8080** when the contract
declares no server.

### handlers.aro

```aro
(sayHello: Hello API) {
    Create the <response> with { message: "Hello, World!" }.
    Return an <OK: status> with <response>.
}
```

Run it and call it:

```bash
aro run ./HelloAPI
curl http://localhost:8080/hello
# {"message":"Hello, World!"}
```

A `Return … with` a **record** becomes the JSON body as written. A `Return …
with` a bare scalar is wrapped: `Return an <OK: status> with <greeting>.` sends
`{"value":"Hello, World!"}`, which will not match a schema that requires a
`message` field. Build the record you promised in the contract.

## CLI Commands

```bash
aro run ./MyApp       # Run the application
aro check ./MyApp     # Syntax validation
aro test ./MyApp      # Run colocated tests
aro build ./MyApp     # Compile to native binary
aro repl              # Interactive REPL
```

`aro --help` lists every subcommand; `aro help <subcommand>` explains one.

## Next Steps

- [A Tour of ARO](Language-Tour)
- [HTTP Services](Guide-HTTP-Services)
- [Events](Guide-Events)
- [Notebooks and the REPL](Guide-Notebooks)
