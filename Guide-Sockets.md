# Sockets

ARO provides built-in TCP socket support for bidirectional real-time communication. This chapter covers socket servers and clients.

## Socket Server

### Starting a Server

Start a TCP socket server in `Application-Start` and give it a port in the config object:

```aro
(Application-Start: Socket Server) {
    Start the <socket-server> with { port: 9000 }.
    Log "Socket server listening on port 9000" to the <console>.

    (* Keep the application running to process socket events *)
    Keepalive the <application> for the <events>.

    Return an <OK: status> for the <startup>.
}
```

### Connection Events

The socket server emits three events over its connection lifecycle:

| Event | When Triggered |
|-------|----------------|
| `ClientConnected` | A client connects |
| `DataReceived` | Data arrives from a client |
| `ClientDisconnected` | A client disconnects |

### Handling Connections

Socket handlers all use the `Socket Event Handler` business activity. The
feature-set **name** decides which event it handles: a name containing
"Connect" handles connections, "Data"/"Message"/"Received" handles incoming
data, and "Disconnect" handles disconnections.

On a connection, the framework binds a `connection` object with `id` and
`remoteAddress`:

```aro
(Handle Client Connected: Socket Event Handler) {
    Extract the <client-id> from the <connection: id>.
    Extract the <remote-address> from the <connection: remoteAddress>.

    Log "Client connected" to the <console>.

    (* Send a welcome message to the new client by its id *)
    Create the <welcome> with "Welcome to the server!".
    Send the <welcome> to the <client-id>.

    Return an <OK: status> for the <connection>.
}
```

### Receiving Data

On incoming data, the framework binds a `packet` object. Read the payload with
`<packet: buffer>` (or `<packet: message>` for text), and the reply handle with
`<packet: connection>`:

```aro
(Handle Data Received: Socket Event Handler) {
    Extract the <data> from the <packet: buffer>.
    Extract the <connection> from the <packet: connection>.

    Log "Received data" to the <console>.

    (* Process the data *)
    Transform the <response> from the <data>.

    (* Send the response back to the sender *)
    Send the <response> to the <connection>.

    Return an <OK: status> for the <packet>.
}
```

### Handling Disconnections

On a disconnect, the framework binds an `event` object with `connectionId` and
`reason`:

```aro
(Handle Client Disconnected: Socket Event Handler) {
    Extract the <connection-id> from the <event: connectionId>.
    Extract the <reason> from the <event: reason>.

    Log "Client disconnected" to the <console>.

    (* Clean up client state *)
    Delete the <removed> from the <client-registry> where <id> is <connection-id>.

    Return an <OK: status> for the <disconnect>.
}
```

## Socket Client

### Connecting to a Server

Use the `Connect` action for an outbound TCP connection. The host is a value,
and the port is passed in the config object:

```aro
(Application-Start: Socket Client Demo) {
    Create the <host> with "192.168.1.100".
    Connect the <conn> to the <host> with { port: 8080 }.

    (* Send an initial handshake *)
    Create the <handshake> with { "type": "hello", client: "my-app" }.
    Transform the <handshake-json: JSON> from the <handshake>.
    Send the <handshake-json> to the <conn>.

    (* Keep running to receive responses *)
    Keepalive the <application> for the <events>.

    Return an <OK: status> for the <connection>.
}
```

### Sending Data

`Send` writes strings and byte buffers as they are. A record has to be rendered
first — `Transform … : JSON` does it. (A `<message: JSON>` specifier on `Send`
itself is ignored, and the record goes out as Swift's `["k": v]` debug spelling.)

```aro
Create the <message> with {
    "type": "chat",
    content: <content>
}.

Transform the <message-json: JSON> from the <message>.
Send the <message-json> to the <conn>.
```

Keep dates out of the record you hand to `Transform … : JSON` — a `<now>` in
there aborts the process on the JSON write. `Broadcast` renders dates as ISO-8601
without complaint, so a timestamped record is fine to broadcast.

### Receiving Responses

The client receives server data through the same `Socket Event Handler`
pattern. On the client side, read the text payload with `<packet: message>`:

```aro
(Handle Data Received: Socket Event Handler) {
    Extract the <data> from the <packet: message>.
    Parse the <message: JSON> from the <data>.

    (* "type" is a reserved word, so quote it in the specifier and bind a
       differently-named result variable *)
    Extract the <kind> from the <message: "type">.

    match <kind> {
        case "ack" {
            Log "Message acknowledged" to the <console>.
        }
        case "error" {
            Extract the <error> from the <message: error>.
            Log <error> to the <console>.
        }
        case "data" {
            Transform the <result> from the <message: payload>.
        }
    }

    Return an <OK: status> for the <response>.
}
```

## Common Patterns

### Echo Server

```aro
(Application-Start: Echo Server) {
    Start the <socket-server> with { port: 9000 }.
    Log "Echo server listening on port 9000" to the <console>.
    Keepalive the <application> for the <events>.
    Return an <OK: status> for the <startup>.
}

(Handle Data Received: Socket Event Handler) {
    Extract the <data> from the <packet: buffer>.
    Extract the <connection> from the <packet: connection>.

    (* Echo back the received data *)
    Send the <data> to the <connection>.

    Return an <OK: status> for the <packet>.
}
```

### Broadcast Chat Server

```aro
(Application-Start: Chat Server) {
    Start the <socket-server> with { port: 9000 }.
    Keepalive the <application> for the <events>.
    Return an <OK: status> for the <startup>.
}

(Handle Client Connected: Socket Event Handler) {
    Extract the <client-id> from the <connection: id>.
    Log "Client joined" to the <console>.

    (* Notify everyone. Broadcast reads the result variable, so bind it first —
       a trailing `with "..."` is not the payload. *)
    Create the <announcement> with "User joined".
    Broadcast the <announcement> to the <socket-server>.

    Return an <OK: status> for the <registration>.
}

(Handle Data Received: Socket Event Handler) {
    Extract the <message> from the <packet: message>.
    Extract the <sender-id> from the <packet: connection>.

    Create the <envelope> with {
        "from": <sender-id>,
        message: <message>,
        timestamp: <now>
    }.

    (* Send to all connected clients. Unlike Send, Broadcast serializes a
       record to JSON by itself. *)
    Broadcast the <envelope> to the <socket-server>.

    Return an <OK: status> for the <fanout>.
}

(Handle Client Disconnected: Socket Event Handler) {
    Extract the <connection-id> from the <event: connectionId>.

    (* Notify remaining clients *)
    Create the <farewell> with "User left".
    Broadcast the <farewell> to the <socket-server>.

    Return an <OK: status> for the <removal>.
}
```

### Protocol Router

Use a `match` expression to dispatch on a message type:

```aro
(Handle Data Received: Socket Event Handler) {
    Extract the <raw-data> from the <packet: buffer>.
    Extract the <connection> from the <packet: connection>.

    (* Parse protocol message *)
    Parse the <message: JSON> from the <raw-data>.
    Extract the <kind> from the <message: "type">.

    match <kind> {
        case "ping" {
            Create the <pong> with { "type": "pong" }.
            Transform the <pong-json: JSON> from the <pong>.
            Send the <pong-json> to the <connection>.
        }
        case "auth" {
            Extract the <payload> from the <message: payload>.
            Validate the <auth-valid> for the <payload>.
            Create the <auth-ok> with { "type": "auth_ok" }.
            Transform the <auth-json: JSON> from the <auth-ok>.
            Send the <auth-json> to the <connection> when <auth-valid> is true.
        }
    }

    Return an <OK: status> for the <router-outcome>.
}
```

## Data Formats

### Text Data

```aro
Create the <text> with "Hello, World!".
Send the <text> to the <connection>.
```

### JSON Data

```aro
Create the <message> with {
    "type": "update",
    data: { value: 42 }
}.
Transform the <message-json: JSON> from the <message>.
Send the <message-json> to the <connection>.
```

### Binary Data

```aro
Read the <binary: bytes> from the <file: "./data.bin">.
Send the <binary> to the <connection>.
```

## Broadcasting

Send a message to every connected client at once. `Broadcast` reads the value out
of the result variable, so bind it first:

```aro
Create the <message> with "Server notice".
Broadcast the <message> to the <socket-server>.
```

To reach a single client, send to its connection handle or id:

```aro
(* Reply to the sender within a data handler *)
Extract the <connection> from the <packet: connection>.
Send the <message> to the <connection>.
```

## Clean Up on Shutdown

Stop the socket server in the `Application-End` handler:

```aro
(Application-End: Success) {
    Log "Closing all connections..." to the <console>.

    (* Notify all clients, then stop the server *)
    Create the <shutdown-notice> with "Server shutting down".
    Broadcast the <shutdown-notice> to the <socket-server>.
    Stop the <socket-server> with {}.

    Return an <OK: status> for the <shutdown>.
}
```

## Best Practices

### Validate Incoming Data

```aro
(Handle Data Received: Socket Event Handler) {
    Extract the <raw-data> from the <packet: buffer>.
    Extract the <connection> from the <packet: connection>.

    (* Parse and validate *)
    Parse the <message: JSON> from the <raw-data>.

    Log "Invalid message format" to the <console> when <message> is null.
    Return an <OK: status> for the <validation> when <message> is null.

    Validate the <valid> for the <message>.

    (* Process valid message *)
    Transform the <result> from the <message> when <valid> is true.
    Return an <OK: status> for the <processing>.
}
```

## Next Steps

- [Events](Guide-Events) - Event-driven patterns
- [HTTP Services](Guide-HTTP-Services) - HTTP communication
- [WebSockets](Guide-WebSockets) - Browser-facing real-time messaging
- [Application Lifecycle](Guide-Application-Lifecycle) - Startup and shutdown
