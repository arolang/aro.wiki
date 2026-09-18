# System Commands

ARO provides the `Exec` action for executing shell commands on the host system. This chapter covers command execution, result handling, and security considerations.

## Basic Execution

### Preferred Syntax

The preferred syntax places the command name in the object specifier:

```aro
(* Simple command *)
Exec the <result> for the <command: "uptime">.

(* Command with arguments *)
Exec the <result> for the <command: "ls"> with "-la".

(* Command with multiple arguments *)
Exec the <result> for the <command: "ls"> with ["-l", "-a", "-h"].
```

This syntax clearly separates the command from its arguments — and it is also the
safe one. With a `with` clause the qualifier names an executable and the
arguments are handed to it as an argv **with no shell in between**, so a `;` or a
`|` inside an argument is an inert character rather than a second command.

### Legacy Syntax

The legacy syntax with full command in the `with` clause is still supported. This
form *is* run through `/bin/sh -c`, so pipes and redirection work — and so does
anything an attacker manages to splice into the string:

```aro
Exec the <result> for the <command> with "ls -la".
Exec the <listing> for the <files> with "find . -name '*.txt'".
Exec the <status> for the <check> with "git status".
```

### Using Variables

Build commands dynamically with variables:

```aro
Create the <directory> with "/var/log".
Exec the <result> for the <command: "ls"> with "-la ${directory}".

Create the <pattern> with "*.aro".
Exec the <files> for the <command: "find"> with [". ", "-name", "${pattern}"].
```

## Result Object

Every `Exec` action returns a structured result object:

| Field | Type | Description |
|-------|------|-------------|
| `error` | Boolean | `true` if command failed (non-zero exit code) |
| `message` | String | Human-readable status message |
| `output` | String | Command stdout (or stderr if error) |
| `exitCode` | Int | Process exit code (0 = success, -1 = failed to start) |
| `command` | String | The executed command string |

### Accessing Result Fields

Fields on a result object are read with **qualifier syntax** (`<result: field>`),
not dotted access. Use `Extract` when you need the field as its own binding:

```aro
Exec the <result> for the <command: "whoami">.

(* Access individual fields with the qualifier form *)
Log <result: output> to the <console>.
Log <result: exitCode> to the <console>.

(* Pull a field into its own variable *)
Extract the <output> from the <result: output>.

(* Check for errors *)
Log <result: message> to the <console> when <result: error> = true.
```

## Error Handling

### Checking for Errors

```aro
(Check Disk Space: System Monitor) {
    Exec the <result> for the <disk-check> with "df -h".

    Log <result: message> to the <console> when <result: error> = true.
    Return an <Error: status> with <result> when <result: error> = true.

    Return an <OK: status> with <result>.
}
```

### Handling Non-Zero Exit Codes

```aro
(Git Status: Version Control) {
    Exec the <result> for the <git> with "git status --porcelain".

    Log "Not a git repository" to the <console> when <result: exitCode> != 0.
    Return a <BadRequest: status> with { error: "Not a git repository" } when <result: exitCode> != 0.

    Return an <OK: status> with { message: "Working tree clean" } when <result: output> == "".

    Return an <OK: status> with { changes: <result: output> }.
}
```

### Commands That Fail To Start

`exitCode: -1` means the command produced no exit code of its own — it could
not be launched at all (bad shell, bad working directory), or it was stopped by
its timeout. `message` carries the reason.

```aro
Exec the <result> for the <command: "definitely-not-a-binary">.
Log <result: message> to the <console> when <result: exitCode> = -1.
```

### Timeouts

Every command is bounded. One still running when its `timeout` expires is
terminated, and the result comes back with `exitCode: -1` and `error: true`:

```aro
Exec the <result> for the <long-task> with {
    command: "sleep 60",
    timeout: 5000
}.

Log "Command timed out" to the <console> when <result: exitCode> = -1.
```

A timeout is a *result*, not an exception — the feature set continues, and the
guard decides what a timed-out command means. Output the command produced
before it was stopped is still in `<result: output>`. Because a failure to
launch also reports `-1`, read `<result: message>` when the two need telling
apart: it is either `Command timed out after 5000ms` or `Failed to start
process: …`.

The default is 30000 ms, so a command that names no timeout is still bounded at
thirty seconds. `timeout: 0` — or any non-positive value — disables the bound
and waits indefinitely; that is the setting for work whose duration cannot be
guessed, such as a full build.

Termination escalates: `SIGTERM` first, so a command with a cleanup handler can
run it, then `SIGKILL` two seconds later if it is still there. The signals go to
the child's process group whenever the child leads one, so work the command
backgrounded (`"worker & sleep 100"`) does not survive the timeout.

## Configuration Options

For advanced control, use object syntax:

```aro
Exec the <result> on the <system> with {
    command: "npm install",
    workingDirectory: "/app",
    timeout: 60000,
    shell: "/bin/bash",
    environment: { NODE_ENV: "production" }
}.
```

### Available Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `command` | String | (required) | The shell command to execute |
| `workingDirectory` | String | current | Working directory for the command |
| `timeout` | Int | 30000 | Milliseconds; `0` waits indefinitely |
| `shell` | String | /bin/sh | Shell to use for execution |
| `environment` | Object | (inherited) | Additional environment variables |
| `captureStderr` | Boolean | true | Include stderr in output |

These options only apply to the object form above. `<command: "...">` with a
`with` clause bypasses the shell entirely, so it has no `shell` to configure.

## Context-Aware Output

ARO's context-aware response formatting means `Exec` results display differently based on execution context.

### Console Output (Human Context)

`Log <result> to the <console>.` prints the fields in alphabetical order:

```
command: ls -la
error: false
exitCode: 0
message: Command executed successfully
output: total 48
drwxr-xr-x  12 user  staff   384 Dec 23 10:00 .
-rw-r--r--   1 user  staff  1234 Dec 23 10:00 main.aro
```

### HTTP Response (Machine Context)

Over HTTP the response is serialized as JSON. Whether the fields carry a prefix
depends on how you returned them — `for the <result>` keeps the name and
flattens under it, `with <result>` splices the fields in at the top level:

```aro
Return an <OK: status> for the <result>.
```

```json
{
    "result.command": "ls -la",
    "result.error": false,
    "result.exitCode": 0,
    "result.message": "Command executed successfully",
    "result.output": "total 48\ndrwxr-xr-x  12 user  staff..."
}
```

```aro
Return an <OK: status> with <result>.
```

```json
{
    "command": "ls -la",
    "error": false,
    "exitCode": 0,
    "message": "Command executed successfully",
    "output": "total 48\ndrwxr-xr-x  12 user  staff..."
}
```

## Common Patterns

### Directory Listing

```aro
(Application-Start: Directory Lister) {
    Log "Directory Lister" to the <console>.
    Exec the <listing> for the <command> with "ls -la".
    Return an <OK: status> for the <listing>.
}
```

### System Information

```aro
(System Info: Status API) {
    Exec the <hostname> for the <command: "hostname">.
    Exec the <uptime> for the <command: "uptime">.
    Exec the <memory> for the <command: "free"> with "-h".

    Create the <info> with {
        hostname: <hostname: output>,
        uptime: <uptime: output>,
        memory: <memory: output>
    }.

    Return an <OK: status> with <info>.
}
```

### Build Pipeline

```aro
(Run Build: CI Pipeline) {
    Log "Installing dependencies..." to the <console>.
    Exec the <install> for the <npm> with {
        command: "npm install",
        workingDirectory: "./app",
        timeout: 120000
    }.

    Return an <Error: status> with <install> when <install: error> = true.

    Log "Running tests..." to the <console>.
    Exec the <test> for the <npm> with {
        command: "npm test",
        workingDirectory: "./app"
    }.

    Return an <Error: status> with <test> when <test: error> = true.

    Log "Building..." to the <console>.
    Exec the <build> for the <npm> with {
        command: "npm run build",
        workingDirectory: "./app"
    }.

    Return an <OK: status> with <build>.
}
```

### Health Checks

```aro
(Health Check: Monitoring) {
    Exec the <curl> for the <health> with {
        command: "curl -s http://localhost:8080/health",
        timeout: 5000
    }.

    (* Only the documented status names carry a code; an invented one
       (ServiceUnavailable, TooManyRequests, ...) answers 200 *)
    Return a <ServerError: status> with {
        service: "api",
        error: <curl: message>
    } when <curl: error> = true.

    Return an <OK: status> with { healthy: true }.
}
```

### Process Management

```aro
(List Processes: Admin API) {
    Exec the <processes> for the <list> with "ps aux | head -20".
    Return an <OK: status> with <processes>.
}

(Check Process: Admin API) {
    Extract the <name> from the <queryParameters: name>.
    Exec the <result> for the <check> with "pgrep -l ${name}".

    Return an <OK: status> with { running: false, process: <name> } when <result: error> = true.

    Return an <OK: status> with { running: true, process: <name>, pids: <result: output> }.
}
```

## Security Considerations

### Command Injection Prevention

Be cautious when constructing commands from user input:

```aro
(* DANGEROUS - the legacy form is shell-interpreted, so user input can
   close the argument and start a second command *)
Exec the <danger> for the <command> with "ls ${user-input}".

(* SAFE - the preferred form passes arguments as argv, no shell involved,
   so metacharacters in <user-input> are just characters *)
Exec the <listing> for the <command: "ls"> with ["-la", <user-input>].
```

Reach for the argv form first. An allowlist is a second line of defence, not the
primary one — and it is spelled as a `matches` guard, not with `Validate`:

```aro
Return a <BadRequest: status> with "Invalid path characters"
    when <user-input> matches "^[a-zA-Z0-9_/.-]+$" is false.
```

### Best Practices

1. **Never trust user input** - Always validate and sanitize before using in commands
2. **Use allowlists** - Define allowed commands or patterns rather than blocking bad ones
3. **Limit permissions** - Run the ARO application with minimal required privileges
4. **Set timeouts** - The 30-second default is a backstop, not a plan: give a command the timeout its own work deserves
5. **Log commands** - Keep audit logs of executed commands for security review

### Sandboxing (Future)

Future versions may support sandboxing options:

```aro
Exec the <result> for the <command> with {
    command: "npm install",
    sandbox: {
        network: false,
        filesystem: ["/app"],
        maxMemory: "512MB",
        maxTime: 60000
    }
}.
```

## Next Steps

- [File System](Guide-File-System) - File I/O operations
- [Services](Guide-Services) - Managing long-running services
- [Error Handling](Guide-Error-Handling) - Handling errors gracefully
