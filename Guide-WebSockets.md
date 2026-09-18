# WebSockets

ARO provides built-in WebSocket support for real-time bidirectional communication. WebSocket connections are established via HTTP Upgrade on the same port as the HTTP server.

## Overview

WebSocket enables persistent, full-duplex communication channels. Unlike HTTP request-response cycles, WebSocket allows servers to push data to clients without polling.

Use cases:
- Real-time updates (dashboards, notifications)
- Chat applications
- Live feeds (logs, sensor data, market data)
- Collaborative features (multi-user editing)

## Architecture

WebSocket shares the HTTP port via HTTP Upgrade:

```
HTTP Client                           ARO Application
    |                                        |
    |  GET /ws HTTP/1.1                     |
    |  Upgrade: websocket                   |
    |----------------------------------->   |
    |                                        |
    |  HTTP/1.1 101 Switching Protocols     |
    |<-----------------------------------   |
    |                                        |
    |  <-- WebSocket frames (bidirectional) |
    |                                        |
```

## Enabling WebSocket

WebSocket is **off** unless the HTTP server is started with a `websocket:` path.
There is no default path — the path you name in the config is the only path that
upgrades:

```aro
Start the <http-server> with { websocket: "/ws" }.
```

Startup confirms it:

```
HTTP Server started on port 8080 (WebSocket enabled on /ws)
```

With a plain `Start the <http-server> with {}.` the handshake is answered `404`
and no handler ever fires.

## WebSocket Events

Three events manage the WebSocket lifecycle:

| Event | Triggered When |
|-------|----------------|
| Connect | Client completes WebSocket handshake |
| Message | Client sends a text message |
| Disconnect | Connection closes |

## Event Handlers

Use the `WebSocket Event Handler` business activity pattern:

```aro
(Handler Name: WebSocket Event Handler)
```

The handler name determines which event triggers it:
- Contains "Connect" → connection events
- Contains "Message" → message events
- Contains "Disconnect" → disconnection events

### Connection Handler

```aro
(Handle WebSocket Connect: WebSocket Event Handler) {
    Extract the <connection-id> from the <event: connectionId>.
    Extract the <path> from the <event: path>.
    Extract the <remote-address> from the <event: remoteAddress>.
    Log "WebSocket client connected" to the <console>.
    Return an <OK: status> for the <connection>.
}
```

**Event properties:**

| Property | Type | Description |
|----------|------|-------------|
| `connectionId` | String | Unique connection identifier |
| `path` | String | WebSocket path (e.g., "/ws") |
| `remoteAddress` | String | Client IP address |

### Message Handler

```aro
(Handle WebSocket Message: WebSocket Event Handler) {
    Extract the <message> from the <event: message>.
    Extract the <connection-id> from the <event: connectionId>.
    Log "Received message" to the <console>.
    Return an <OK: status> for the <message>.
}
```

**Event properties:**

| Property | Type | Description |
|----------|------|-------------|
| `message` | String | Text message content |
| `connectionId` | String | Sender's connection ID |

> **Known limitation:** the handler fires with the right `connectionId`, but
> `<event: message>` currently arrives as the still-masked frame payload —
> unreadable bytes rather than the text the client sent. Until that is fixed,
> drive server state over HTTP and keep the WebSocket for server-to-client
> updates.

### Disconnection Handler

```aro
(Handle WebSocket Disconnect: WebSocket Event Handler) {
    Extract the <connection-id> from the <event: connectionId>.
    Extract the <reason> from the <event: reason>.
    Log "WebSocket client disconnected" to the <console>.
    Return an <OK: status> for the <disconnection>.
}
```

**Event properties:**

| Property | Type | Description |
|----------|------|-------------|
| `connectionId` | String | Connection that closed |
| `reason` | String | Close reason (if provided) |

## Sending Messages

### Broadcast to All Clients

`Broadcast` is the way to push to WebSocket clients:

```aro
Broadcast the <message> to the <websocket>.
```

Objects are serialized to JSON on the way out. The value has to be bound before
you broadcast it — `Broadcast the <greeting> to the <websocket> with "hi".` sends
nothing, because `Broadcast` reads the *result* variable, not the `with` clause.

Broadcast from an HTTP route handler (or any feature set the server invokes).
A `Broadcast` issued from inside a `WebSocket Event Handler` does not currently
reach the connected clients, which is one more reason for the
[HTTP-in, WebSocket-out](#use-http-for-commands-websocket-for-updates) shape
below.

There is no per-connection send: `Send the <msg> to the <connection-id>.` has no
WebSocket path in the runtime and quietly goes nowhere. Reaching one client
specifically means broadcasting an addressed message and letting the client
filter it.

### Example: Broadcasting a New Message

```aro
(postMessage: Chat API) {
    Extract the <body> from the <request: body>.
    Extract the <text: message> from the <body>.
    Create the <message> with {
        text: <text>,
        createdAt: <now>
    }.
    Store the <message> into the <message-repository>.

    (* Push to all connected clients *)
    Broadcast the <message> to the <websocket>.

    Return a <Created: status> with <message>.
}
```

## Complete Example: Real-Time Chat

### Project Structure

```
WebChat/
├── openapi.yaml      # API contract
├── main.aro          # Application lifecycle
├── api.aro           # HTTP route handlers
├── websocket.aro     # WebSocket event handlers
└── templates/
    └── index.html    # Chat UI
```

### main.aro

```aro
(Application-Start: Web Chat) {
    Log "Starting Web Chat..." to the <console>.
    Start the <http-server> with { websocket: "/ws" }.
    Log "Server ready on http://localhost:8080" to the <console>.
    Log "WebSocket available on ws://localhost:8080/ws" to the <console>.
    Keepalive the <application> for the <events>.
    Return an <OK: status> for the <startup>.
}

(Application-End: Success) {
    Log "Shutting down..." to the <console>.
    Stop the <http-server> with {}.
    Return an <OK: status> for the <shutdown>.
}
```

### api.aro

```aro
(homePage: Web Chat API) {
    Transform the <html> from the <template: index.html>.
    Return an <OK: status> with <html>.
}

(getMessages: Web Chat API) {
    Retrieve the <messages> from the <message-repository>.
    Return an <OK: status> with <messages>.
}

(postMessage: Web Chat API) {
    Extract the <body> from the <request: body>.
    Extract the <text: message> from the <body>.
    Create the <message: Message> with {
        message: <text>,
        createdAt: <now>
    }.
    Store the <message> into the <message-repository>.
    Broadcast the <message> to the <websocket>.
    Return a <Created: status> with <message>.
}
```

### websocket.aro

```aro
(Handle WebSocket Connect: WebSocket Event Handler) {
    Log "WebSocket client connected" to the <console>.
    Return an <OK: status> for the <connection>.
}

(Handle WebSocket Disconnect: WebSocket Event Handler) {
    Log "WebSocket client disconnected" to the <console>.
    Return an <OK: status> for the <disconnection>.
}
```

### openapi.yaml

```yaml
openapi: 3.0.3
info:
  title: Web Chat API
  version: 1.0.0

paths:
  /home:
    get:
      operationId: homePage
  /messages:
    get:
      operationId: getMessages
    post:
      operationId: postMessage
```

### Client JavaScript

```javascript
// Connect to WebSocket
const protocol = location.protocol === 'https:' ? 'wss:' : 'ws:';
const ws = new WebSocket(`${protocol}//${location.host}/ws`);

ws.onopen = () => {
    console.log('Connected');
};

ws.onmessage = (event) => {
    const message = JSON.parse(event.data);
    displayMessage(message);
};

ws.onclose = () => {
    console.log('Disconnected, reconnecting...');
    setTimeout(connect, 3000);
};

// Post via HTTP, receive updates via WebSocket
function postMessage(text) {
    fetch('/messages', {
        method: 'POST',
        headers: { 'Content-Type': 'application/x-www-form-urlencoded' },
        body: 'message=' + encodeURIComponent(text)
    });
}
```

## WebSocket Path

The path is whatever `Start` was given, and only that path upgrades:

```aro
Start the <http-server> with { websocket: "/ws" }.
```

```javascript
const ws = new WebSocket('ws://localhost:8080/ws');
```

## Comparison: WebSocket vs TCP Socket

| Feature | WebSocket | TCP Socket |
|---------|-----------|------------|
| Protocol | WebSocket (RFC 6455) | Raw TCP |
| Port | HTTP port via Upgrade | Dedicated port |
| Framing | Message-based | Stream-based |
| Browser support | Native WebSocket API | Not supported |
| Use case | Web real-time apps | Backend services |
| Handler pattern | `WebSocket Event Handler` | `Socket Event Handler` |

Choose WebSocket for browser-based real-time features. Use TCP sockets for backend-to-backend communication or when you need a dedicated port.

## Best Practices

### Log Connection Events

```aro
(Handle WebSocket Connect: WebSocket Event Handler) {
    Extract the <id> from the <event: connectionId>.
    Extract the <remote> from the <event: remoteAddress>.
    Log "Client connected: " to the <console>.
    Log <remote> to the <console>.
    Return an <OK: status> for the <connection>.
}
```

### Handle Reconnection on Client

```javascript
function connect() {
    const ws = new WebSocket('ws://localhost:8080/ws');

    ws.onclose = () => {
        console.log('Disconnected, reconnecting in 3s...');
        setTimeout(connect, 3000);
    };

    ws.onmessage = (event) => {
        handleMessage(JSON.parse(event.data));
    };
}

connect();
```

### Use HTTP for Commands, WebSocket for Updates

The recommended pattern is:
1. Client sends commands via HTTP POST
2. Server broadcasts updates to all clients via WebSocket

This separates concerns and ensures reliable command delivery.

## Notes

- WebSocket uses SwiftNIO's WebSocket implementation
- Available on macOS and Linux (not Windows)
- JSON serialization is automatic for broadcast messages
- The upgrade path comes from `Start the <http-server> with { websocket: "..." }`; without it, WebSocket is off

## Next Steps

- [Sockets](Guide-Sockets) - TCP socket communication
- [Events](Guide-Events) - Event-driven patterns
- [HTTP Services](Guide-HTTP-Services) - HTTP server setup
