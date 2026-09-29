# Action Developer Guide

This guide explains how to extend ARO with custom actions. Actions are the fundamental building blocks that implement ARO verbs like `Extract`, `Create`, `Return`, etc.

**Three ways to add behaviour, in order of how much you have to own:**

| You want | Reach for |
|----------|-----------|
| Reusable logic written in ARO itself | A feature set whose activity is `Action`, called as `Application.<Name>` — see [User-Defined Actions](Guide-User-Defined-Actions) |
| A verb backed by Swift, Rust, C or Python, shipped as a package | A **plugin** (ARO-0087) — `aro new plugin`, then the `@AROExport` / `AROPlugin` builder; see [Package Manager](Guide-Package-Manager) |
| A verb built into the runtime itself | `ActionImplementation`, the subject of this guide |

Most extensions are one of the first two. Read on for the third.

## Table of Contents

1. [Understanding Actions](#understanding-actions)
2. [The ActionImplementation Protocol](#the-actionimplementation-protocol)
3. [Action Roles](#action-roles)
4. [Descriptors](#descriptors)
5. [Execution Context](#execution-context)
6. [Step-by-Step: Creating a Custom Action](#step-by-step-creating-a-custom-action)
7. [Best Practices](#best-practices)
8. [Examples](#examples)
9. [Testing Actions](#testing-actions)
10. [Troubleshooting](#troubleshooting)

---

## Understanding Actions

In ARO, every statement follows the Action-Result-Object pattern:

```aro
Verb the <result> from/to/with/for the <object>.
```

For example:
```aro
Extract the <user-id> from the <request: parameters>.
Create the <user> with <user-data>.
Return an <OK: status> with <response>.
```

Each verb maps to an action implementation that:
1. Receives structured information about the statement
2. Executes business logic
3. Returns a result to be bound to a variable

---

## The ActionImplementation Protocol

```swift
public protocol ActionImplementation: Sendable {
    /// The semantic role of this action
    static var role: ActionRole { get }

    /// The verbs that trigger this action
    static var verbs: Set<String> { get }

    /// Valid prepositions for object clauses
    static var validPrepositions: Set<Preposition> { get }

    /// Required initializer
    init()

    /// Execute the action
    func execute(
        result: ResultDescriptor,
        object: ObjectDescriptor,
        context: ExecutionContext
    ) async throws -> any Sendable
}
```

### Key Points

- **Sendable**: Actions must be thread-safe
- **Static properties**: Define metadata at compile time
- **Async/throws**: Actions can be async and may throw errors
- **Returns `any Sendable`**: Results must be sendable across concurrency domains

---

## Action Roles

Actions are categorized by semantic role:

| Role | Description | Example Verbs |
|------|-------------|---------------|
| `request` | External → internal (data enters the feature set) | Extract, Parse, Retrieve, Fetch, Probe, Pull, Clone |
| `own` | Internal → internal (transform owned data) | Compute, Validate, Compare, Create, Transform, Stage, Checkout |
| `response` | Internal → external (produce a response) | Return, Throw, Store, Log, Send, Write, Notify, Render |
| `export` | Make data globally accessible / export it | Publish, Emit, Commit, Push, Tag, Schedule |
| `server` | Service lifecycle operations | Start, Stop, Connect, Close |

```swift
public enum ActionRole: String, Sendable, CaseIterable {
    case request    // External -> Internal (Extract, Retrieve, Receive)
    case own        // Internal -> Internal (Compute, Validate, Compare)
    case response   // Internal -> External (Return, Throw, Send)
    case export     // Publish mechanism
    case server     // Server/service operations (Start, Stop, Connect, Close)
}
```

`Store`, `Log`, `Send` and `Write` read as exports and declare `.response`.
That is deliberate, not a typo: roles drive data-flow analysis, so changing one
changes behaviour. The dispute is recorded in
[ARO-0004 §2.4](https://github.com/arolang/aro/blob/main/Proposals/ARO-0004-actions.md).
Run `aro actions` for the live table before assuming a role.

Choose the role that best describes your action's primary purpose.

---

## Descriptors

### ResultDescriptor

Describes the result of an ARO statement. For `<user: identifier>`, `base` is
`"user"` and `specifiers` is `["identifier"]`.

```swift
public struct ResultDescriptor: Sendable, Equatable, CustomStringConvertible {
    /// The base name — the variable to bind (e.g., "user-id")
    public let base: String

    /// Type specifiers from the qualified noun (e.g., ["identifier"])
    public let specifiers: [String]

    /// Source location for error reporting
    public let span: SourceSpan

    /// Convenience: "base: spec1.spec2" for display
    public var fullName: String { get }
}
```

### ObjectDescriptor

Describes the object clause. For `from the <request: body>`, `preposition` is
`.from`, `base` is `"request"`, and `specifiers` is `["body"]`.

```swift
public struct ObjectDescriptor: Sendable, Equatable, CustomStringConvertible {
    /// The preposition connecting the action to its object
    public let preposition: Preposition

    /// The base name — the source variable/resource (e.g., "request")
    public let base: String

    /// Type specifiers from the qualified noun (e.g., ["body"])
    public let specifiers: [String]

    /// Source location for error reporting
    public let span: SourceSpan

    /// Convenience: dotted key path "base.spec1.spec2" for nested access
    public var keyPath: String { get }

    /// True when the preposition references an external source (`from`, `via`)
    public var isExternalReference: Bool { get }
}
```

> There is no `sourceType`, `qualifier`, or `condition` field. Resolve a value
> from an object with `context.resolveWithSpecifiers(object.base, specifiers:
> object.specifiers)`, or use the `resolveString(base:specifiers:excluding:
> field:action:)` helper when the value may be either a variable reference or a
> literal.

### Prepositions

```swift
public enum Preposition: String, Sendable, CaseIterable {
    case from = "from"          // External source
    case `for` = "for"          // Purpose / target
    case against = "against"    // Comparison
    case to = "to"              // Destination
    case into = "into"          // Transformation target
    case via = "via"            // Through / channel
    case with = "with"          // Accompaniment / parameters
    case on = "on"              // Location / attachment (e.g. "on port 8080")
    case at = "at"              // Location / path
    case by = "by"              // Delimiter / grouping (e.g. "by /,/")
}
```

---

## Execution Context

The `ExecutionContext` provides access to runtime services. It is composed from
a set of focused protocols (`VariableBinding`, `ServiceRegistryAccess`,
`RepositoryAccess`, `ResponseManagement`, `EventEmission`, `ContextMetadata`,
`WaitStateSignaling`, `OutputFormatting`, `TemplateBuffering`) — a test double
may conform to just the one(s) it needs. The commonly used members:

```swift
public protocol ExecutionContext:
    VariableBinding, ServiceRegistryAccess, RepositoryAccess,
    ResponseManagement, EventEmission, ContextMetadata,
    WaitStateSignaling, OutputFormatting, TemplateBuffering,
    AnyObject, Sendable {}

// VariableBinding
func resolve<T: Sendable>(_ name: String) -> T?
func resolveAny(_ name: String) -> (any Sendable)?
func require<T: Sendable>(_ name: String) throws -> T   // throws .undefinedVariable
func bind(_ name: String, value: any Sendable)
func exists(_ name: String) -> Bool

// ServiceRegistryAccess
func service<S>(_ type: S.Type) -> S?

// RepositoryAccess
func repository<T: Sendable>(named: String) -> (any Repository<T>)?

// ResponseManagement
func setResponse(_ response: Response)
func getResponse() -> Response?

// EventEmission
var eventBus: EventBus? { get }
func emit(_ event: any RuntimeEvent)

// ContextMetadata
var featureSetName: String { get }
var businessActivity: String { get }
var executionId: String { get }
```

### Variable Operations

```swift
// Get optional value
let name: String? = context.resolve("user-name")

// Get required value (throws if not found)
let userId: String = try context.require("user-id")

// Bind a new variable
context.bind("result", value: computedValue)

// Check existence
if context.exists("optional-param") {
    // ...
}
```

### Service Access

```swift
// Get a registered service
guard let httpClient = context.service(HTTPClientService.self) else {
    throw ActionError.missingService("HTTPClientService")
}
```

### Event Emission

```swift
// Emit domain events
context.emit(UserCreatedEvent(userId: newUser.id))
```

---

## Step-by-Step: Creating a Custom Action

### Step 1: Define Your Action

```swift
import ARORuntime

public struct EmailAction: ActionImplementation {
    // 1. Define the semantic role
    public static let role: ActionRole = .export

    // 2. Define verbs that trigger this action
    public static let verbs: Set<String> = ["Email", "Mail"]

    // 3. Define valid prepositions
    public static let validPrepositions: Set<Preposition> = [.to, .with]

    // 4. Required initializer
    public init() {}

    // 5. Implement execute
    public func execute(
        result: ResultDescriptor,
        object: ObjectDescriptor,
        context: ExecutionContext
    ) async throws -> any Sendable {
        // Implementation here
    }
}
```

### Step 2: Implement the Execute Method

```swift
public func execute(
    result: ResultDescriptor,
    object: ObjectDescriptor,
    context: ExecutionContext
) async throws -> any Sendable {
    // Get required service
    guard let emailService = context.service(EmailService.self) else {
        throw ActionError.missingService("EmailService")
    }

    // Get the email content (bound under the result's base name)
    let content: EmailContent = try context.require(result.base)

    // Resolve the recipient from the object — this helper handles both a
    // bound variable reference and a literal string.
    let recipient = try context.resolveString(
        base: object.base,
        specifiers: object.specifiers,
        excluding: [],
        field: "recipient",
        action: "Email"
    )

    // Perform the action
    let sendResult = try await emailService.send(
        content: content,
        to: recipient
    )

    // Emit event for observability
    context.emit(EmailSentEvent(
        recipient: recipient,
        messageId: sendResult.messageId
    ))

    // Return the result
    return sendResult
}
```

### Step 3: Register Your Action

```swift
// In your application setup
ActionRegistry.shared.register(EmailAction.self)
```

### Step 4: Use in ARO

```aro
(Send Welcome Email: User Onboarding) {
    Create the <email-content> with {
        subject: "Welcome to our platform!",
        body: "Thanks for signing up..."
    }.
    Extract the <user-email> from the <user: email>.
    Email the <email-content> to the <user-email>.
    Return an <OK: status> for the <email>.
}
```

---

## Request Bodies: Moving vs. Reading

An action that can receive a request body has one decision to make, and it is
declared rather than implemented: does the action **read** its input, or only
**move** it?

> Streams don't have a size. Values do — see
> [Streams and Materialization](Guide-Streams-and-Materialization).

A body on a streaming route arrives as an `UnreadBody`, not as `Data`:

```swift
public protocol UnreadBody: Sendable {
    var contentType: String? { get }
    var route: String { get }
    func chunkStream(consumer: String) throws -> AROStream<Data>
    func materializedValue(statement: String) async throws -> any Sendable
}
```

**Moving it** — take the chunks and write them somewhere. The body's size never
becomes the process's:

```swift
public func execute(
    result: ResultDescriptor,
    object: ObjectDescriptor,
    context: ExecutionContext
) async throws -> any Sendable {
    if let body = context.resolveAny(result.base) as? any UnreadBody {
        let statement = "Archive the <\(result.base)> to the <\(object.fullName)>"
        let chunks = try body.chunkStream(consumer: statement)
        let written = try await StreamingFileWriter.write(chunks, to: path)
        return ["path": path, "bytes": written] as [String: any Sendable]
    }
    // …
}
```

**Reading it** — call `materializedValue`. It is bounded by the route's
`x-aro-max-body` and raises an error naming the statement and both fixes when
the body is larger.

### Declaring which one your action is

The compile-time analysis has to know before the server starts, so add the verb
to `StreamConsumptionPolicy` in `Sources/AROParser/BodyMaterialization.swift`:

```swift
public static let elementWiseVerbs: Set<String> = [
    "write", "append", "send", "return", "broadcast", "respond",
    "emit", "publish",
    "archive",   // your action, if it only moves the bytes
]
```

Anything not listed counts as **reading**, which is the safe default: a route
whose action might need the whole body keeps its limit. Add a verb only when the
action genuinely never holds the whole value — being wrong here means a route
the analysis promised would stream quietly buffers instead.

If your action is a `Compute` qualifier rather than a verb, and it can answer
its question while the bytes go past (a digest, a count), add it to
`StreamConsumptionPolicy.foldingQualifiers` and implement it as a `BodyFold`.

### Consumption is once

A body arrives from the network once. `chunkStream` takes it exclusively and a
second caller gets an error naming the first — so an action should not both
stream a body and return it.

---

## Best Practices

### 1. Single Responsibility

Each action should do one thing well:

```swift
// Good: Focused action
public struct HashPasswordAction: ActionImplementation { ... }

// Bad: Action doing too much
public struct UserManagementAction: ActionImplementation { ... }
```

### 2. Fail Fast with Descriptive Errors

Validate inputs early:

```swift
public func execute(...) async throws -> any Sendable {
    // Validate required services
    guard let service = context.service(MyService.self) else {
        throw ActionError.missingService("MyService")
    }

    // Validate required variables
    let input: InputType = try context.require(result.base)

    // Validate preposition
    guard Self.validPrepositions.contains(object.preposition) else {
        throw ActionError.runtimeError(
            "Invalid preposition '\(object.preposition)' for \(Self.verbs.first ?? "action")"
        )
    }

    // ... proceed with execution
}
```

### 3. Use Strong Types

Leverage Swift's type system:

```swift
// Define domain types
public struct EmailContent: Sendable {
    let subject: String
    let body: String
    let attachments: [Attachment]
}

// Use in action
let content: EmailContent = try context.require(result.base)
```

### 4. Emit Events for Observability

```swift
// Emit events for significant operations
context.emit(PaymentProcessedEvent(
    amount: amount,
    currency: currency,
    transactionId: result.id
))
```

### 5. Handle Cleanup

For actions that allocate resources:

```swift
public func execute(...) async throws -> any Sendable {
    let connection = try await openConnection()
    defer { connection.close() }

    return try await connection.execute(query)
}
```

### 6. Document Your Action

```swift
/// Sends an email using the configured email service.
///
/// Usage in ARO:
/// ```aro
/// Email the <content> to the <recipient>.
/// ```
///
/// Requirements:
/// - EmailService must be registered
/// - Result must be EmailContent type
/// - Object must be a string (email address)
public struct EmailAction: ActionImplementation { ... }
```

---

## Examples

### Example 1: Data Transformation Action

```swift
public struct ParseJSONAction: ActionImplementation {
    public static let role: ActionRole = .own
    public static let verbs: Set<String> = ["Parse", "Decode"]
    public static let validPrepositions: Set<Preposition> = [.from]

    public init() {}

    public func execute(
        result: ResultDescriptor,
        object: ObjectDescriptor,
        context: ExecutionContext
    ) async throws -> any Sendable {
        // Get source string
        let jsonString: String = try context.require(object.base)

        // Parse JSON
        guard let data = jsonString.data(using: .utf8) else {
            throw ActionError.runtimeError("Invalid UTF-8 string")
        }

        let parsed = try JSONSerialization.jsonObject(with: data)

        // Bind result
        context.bind(result.base, value: parsed)

        return parsed
    }
}
```

Usage:
```aro
Parse the <config> from the <json-string>.
```

### Example 2: External API Action

```swift
public struct WeatherAction: ActionImplementation {
    public static let role: ActionRole = .request
    public static let verbs: Set<String> = ["Weather", "Forecast"]
    public static let validPrepositions: Set<Preposition> = [.for]

    public init() {}

    public func execute(
        result: ResultDescriptor,
        object: ObjectDescriptor,
        context: ExecutionContext
    ) async throws -> any Sendable {
        guard let httpClient = context.service(HTTPClientService.self) else {
            throw ActionError.missingService("HTTPClientService")
        }

        // Resolve the city — variable reference or literal string
        let city = try context.resolveString(
            base: object.base,
            specifiers: object.specifiers,
            excluding: [],
            field: "city",
            action: "Weather"
        )

        // Make API call
        let url = "https://api.weather.com/v1/forecast?city=\(city)"
        let response = try await httpClient.get(url: url)

        // Bind and return
        context.bind(result.base, value: response)
        return response
    }
}
```

Usage:
```aro
Weather the <forecast> for the <city>.
```

### Example 3: Repository Action

```swift
public struct FindAction: ActionImplementation {
    public static let role: ActionRole = .request
    public static let verbs: Set<String> = ["Find", "Lookup"]
    public static let validPrepositions: Set<Preposition> = [.from]

    public init() {}

    public func execute(
        result: ResultDescriptor,
        object: ObjectDescriptor,
        context: ExecutionContext
    ) async throws -> any Sendable {
        // Repositories are global, addressed by name.
        guard let repo: any Repository<AnySendable> = context.repository(
            named: object.base
        ) else {
            throw ActionError.undefinedRepository(object.base)
        }

        // Repository queries take a Query value. Any `where` clause on the
        // statement is applied by the runtime's query layer before the action
        // runs, so the action itself typically fetches and returns.
        let items = try await repo.findAll(Query(type: object.base))

        context.bind(result.base, value: items)
        return items
    }
}
```

Usage:
```aro
Find the <users> from the <user-repository> where status = "active".
```

> `Repository<Entity>` exposes `find(_:)`, `findAll(_:)`, `save(_:)`, and
> `delete(_:)`, each taking (or returning) an `Entity` and a `Query`. There is
> no `find(where:)` / no-argument `findAll()`.

---

## Testing Actions

### Unit Testing

Construct the descriptors with their real initializers —
`ResultDescriptor(base:specifiers:span:)` and
`ObjectDescriptor(preposition:base:specifiers:span:)` — using
`SourceSpan.unknown` for synthetic tests. `MockExecutionContext` /
`MockEmailService` below are illustrative test doubles you supply (e.g. a class
conforming to the focused `ExecutionContext` protocols).

```swift
import XCTest
@testable import ARORuntime

final class EmailActionTests: XCTestCase {
    var mockContext: MockExecutionContext!
    var mockEmailService: MockEmailService!

    override func setUp() {
        mockEmailService = MockEmailService()
        mockContext = MockExecutionContext()
        mockContext.register(mockEmailService)
    }

    func testSendsEmail() async throws {
        // Arrange
        let content = EmailContent(subject: "Test", body: "Hello")
        mockContext.bind("email-content", value: content)

        let result = ResultDescriptor(base: "email-content", specifiers: [], span: .unknown)
        let object = ObjectDescriptor(
            preposition: .to,
            base: "test@example.com",
            specifiers: [],
            span: .unknown
        )

        // Act
        let action = EmailAction()
        _ = try await action.execute(
            result: result,
            object: object,
            context: mockContext
        )

        // Assert
        XCTAssertEqual(mockEmailService.sentEmails.count, 1)
        XCTAssertEqual(mockEmailService.sentEmails[0].recipient, "test@example.com")
    }

    func testThrowsWhenServiceMissing() async {
        // Arrange
        mockContext = MockExecutionContext() // No service registered

        let result = ResultDescriptor(base: "content", specifiers: [], span: .unknown)
        let object = ObjectDescriptor(
            preposition: .to,
            base: "test@example.com",
            specifiers: [],
            span: .unknown
        )

        // Act & Assert
        let action = EmailAction()
        await XCTAssertThrowsError(
            try await action.execute(result: result, object: object, context: mockContext)
        ) { error in
            XCTAssertEqual(error as? ActionError, .missingService("EmailService"))
        }
    }
}
```

### Integration Testing

```swift
// `Application`, `compile`, and `app.execute(featureSet:from:)` below stand in
// for whatever harness your test target uses to build and drive a program;
// `ActionRegistry.shared.register(_:)` is the real registration API.
func testEmailActionIntegration() async throws {
    // Setup real application
    let app = Application(programs: [])
    app.register(service: RealEmailService(config: testConfig))
    ActionRegistry.shared.register(EmailAction.self)

    // Execute feature set that uses email action
    let program = try compile("""
        (Send Test Email: Test) {
            Create the <content> with { subject: "Test", body: "Hello" }.
            Email the <content> to "test@example.com".
            Return an <OK: status> for the <email>.
        }
    """)

    let result = try await app.execute(featureSet: "Send Test Email", from: program)
    XCTAssertEqual(result.status, .ok)
}
```

---

## Troubleshooting

### Common Issues

**Action not found**
```
Error: No action registered for verb 'MyVerb'
```
Solution: Ensure you've called `ActionRegistry.shared.register(MyAction.self)`

**Service not found**
```
Error: Service 'MyService' not found in context
```
Solution: Register the service with the application before running

**Variable not found**
```
Error: Variable 'my-var' not found in context
```
Solution: Ensure the variable is bound before accessing it

**Type mismatch**
```
Error: Expected 'String' but found 'Int'
```
Solution: Check that bound values match expected types

### Debugging Tips

1. **Enable logging**: Add logging to your action's execute method
2. **Check registration order**: Services must be registered before actions that use them
3. **Inspect context state**: Print bound variables during development
4. **Use breakpoints**: Set breakpoints in execute() to inspect runtime state

---

## Summary

Creating custom actions involves:

1. Implementing `ActionImplementation` protocol
2. Defining role, verbs, and valid prepositions
3. Implementing async `execute` method
4. Registering with `ActionRegistry`
5. Using in ARO code with the defined verbs

Follow best practices for maintainable, testable actions that integrate well with the ARO runtime.

## See Also

- [User-Defined Actions](Guide-User-Defined-Actions) — `Application.<Name>` actions written in ARO
- [Package Manager](Guide-Package-Manager) — plugins in Swift, Rust, C and Python
- [Editor & AI Tooling Discovery](Guide-IDE-Tooling) — the metadata that makes an action discoverable
- [Reference: Actions](Reference-Actions) — the built-in surface your verb joins
