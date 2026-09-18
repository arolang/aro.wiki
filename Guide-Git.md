# Git

ARO has a native Git integration built on `libgit2`. Operations against `<git>` are typed actions, not shell-outs to the `git` binary, except for `Push` and `Pull`, which shell out to the system `git` CLI because libgit2 push/pull requires complex credential-callback setup. All other operations — including `Clone` — use libgit2 directly.

Git actions and the `<git>` system object are introduced in [ARO-0080](https://github.com/arolang/aro/blob/main/Proposals/ARO-0080-git-actions.md). They are available on macOS and Linux today; Windows builds skip the module.

## The `<git>` System Object

`<git>` represents a Git repository.

| Form                       | Repository                          |
|----------------------------|-------------------------------------|
| `<git>`                    | Discovered upward from the working directory, the way `git` itself does |
| `<git: "/srv/repo">`       | Repository at the given path        |

The same object is used for both reads (`Retrieve`, `Pull`, `Clone`) and writes (`Stage`, `Commit`, `Push`, `Tag`, `Checkout`).

## Reading State

`Retrieve` is the REQUEST action for Git. The result name picks what to read:

```aro
Retrieve the <status> from the <git>.
Retrieve the <log>    from the <git>.
Retrieve the <branch> from the <git>.
```

### Status

```aro
Retrieve the <status> from the <git>.
Extract the <branch> from the <status: branch>.
Extract the <clean>  from the <status: clean>.
Extract the <files>  from the <status: files>.

Log "On branch ${branch}" to the <console>.
```

`status` exposes `branch`, `clean` (boolean), and `files` (per-file change list).

### Log

```aro
Retrieve the <log> from the <git>.
For each <entry> in <log> {
    Extract the <hash>    from the <entry: short>.
    Extract the <message> from the <entry: message>.
    Extract the <author>  from the <entry: author>.
    Log "${hash} ${message} (${author})" to the <console>.
}
```

Each log entry has `short`, `hash`, `message`, `author`, `email`, `timestamp`.

### Branch

```aro
Retrieve the <branch> from the <git>.
Log "Current branch: ${branch}" to the <console>.
```

## Staging and Committing

```aro
Stage  the <files>  to the <git> with ".".
Commit the <result> to the <git> with "feat: add login flow".
```

`Stage`'s `with` clause accepts:
- `"."` (everything)
- A single path string
- A list of paths

`Commit` returns a commit object (`hash`, `short`, `message`, `author`) and emits `git.commit`.

## Push, Pull, Clone

```aro
Pull the <updates> from the <git>.
Push the <result>  to   the <git>.

Clone the <repo> from the <git> with {
    url: "https://github.com/user/repo.git",
    path: "./cloned"
}.
```

`Push` and `Pull` shell out to the `git` CLI. Make sure `git` is on `$PATH` and that the user running ARO has any credentials it needs (SSH key, credential helper, or token). `Push` accepts an optional `with { remote: "origin", branch: "main" }`; both default sensibly (`origin` / current branch).

`Clone` uses libgit2 directly. It requires `url` and `path`, and accepts optional `branch`, `username`, and `token` fields (the last two authenticate HTTPS clones):

```aro
Clone the <repo> from the <git> with {
    url: "https://github.com/user/repo.git",
    path: "./cloned",
    branch: "main"
}.
```

## Branches and Tags

```aro
Checkout the <branch> from the <git> with "feature/x".

Tag the <release> for the <git> with "v1.0.0".

Tag the <release> for the <git> with {
    name: "v1.0.0",
    message: "First stable release"
}.
```

## Action Summary

| Verb       | Role    | Prepositions          | Notes                          |
|------------|---------|-----------------------|--------------------------------|
| `Retrieve` | REQUEST | `from`                | `<status>`, `<log>`, `<branch>` |
| `Stage`    | OWN     | `to`, `for`           | `with` accepts `"."`, path, list |
| `Commit`   | EXPORT  | `to`, `with`          | Publishes `git.commit`         |
| `Pull`     | REQUEST | `from`                | Shell-out, publishes `git.pull` |
| `Push`     | EXPORT  | `to`, `with`          | Shell-out, publishes `git.push` |
| `Clone`    | REQUEST | `from`, `with`, `to`  | libgit2, publishes `git.clone` |
| `Checkout` | OWN     | `from`, `to`, `with`  | Publishes `git.checkout`       |
| `Tag`      | EXPORT  | `for`, `with`         | Publishes `git.tag`            |

## Git Events

Every mutating Git action publishes a runtime event (ARO-0080 §Events):

| Event           | Trigger    | Payload                       |
|-----------------|------------|-------------------------------|
| `git.commit`    | `Commit`   | `hash`, `message`, `author`   |
| `git.push`      | `Push`     | `branch`                      |
| `git.pull`      | `Pull`     | `branch`                      |
| `git.checkout`  | `Checkout` | `ref`                         |
| `git.tag`       | `Tag`      | `name`                        |
| `git.clone`     | `Clone`    | `url`, `path`                 |

> **Not observable from ARO yet.** Handler feature sets subscribe to the domain
> events `Emit` produces, and these are a different event type — so no spelling
> of `(… : GitCommit Handler)` fires
> ([#588](https://git.ausdertechnik.de/arolang/aro/-/issues/588)). Until that is
> wired up, react to a Git operation by emitting your own event after it:
>
> ```aro
> (Tag Release: Releases) {
>     Extract the <version> from the <event: version>.
>     Tag  the <release> for the <git> with { name: <version> }.
>     Emit a <ReleaseTagged: event> with <release>.
>     Return an <OK: status> with <release>.
> }
>
> (Notify Release: ReleaseTagged Handler) {
>     Extract the <tag> from the <event: release>.
>     Extract the <tag-name> from the <tag: name>.
>     Log "Released ${tag-name}" to the <console>.
>     Return an <OK: status> for the <notification>.
> }
> ```

## Common Patterns

### CI Auto-Commit

```aro
(Auto Commit: CI) {
    Retrieve the <status> from the <git>.
    Extract  the <clean>  from the <status: clean>.

    Return an <OK: status> for "nothing to commit" when <clean> = true.

    Stage  the <files>  to the <git> with ".".
    Commit the <commit> to the <git> with "chore: auto-commit ${run-id}".
    Push   the <result> to the <git>.

    Return an <OK: status> with <commit>.
}
```

### Audit Walk

```aro
(Audit Recent Commits: Audit) {
    Retrieve the <log> from the <git>.
    For each <entry> in <log> {
        Extract the <author> from the <entry: author>.
        Emit a <CommitSeen: event> with <entry> when <author> != "ci-bot".
    }
    Return an <OK: status> for the <walk>.
}
```

### Release Tagger

```aro
(Tag Release: Releases) {
    Extract the <version> from the <event: version>.
    Tag      the <release> for the <git> with {
        name: <version>,
        message: "Release ${version}"
    }.
    Push the <result> to the <git> with "tags".
    Emit a <ReleaseTagged: event> with <release>.
    Return an <OK: status> with <release>.
}
```

## When to Use `Exec` Instead

The native action set covers the most common operations. For things it doesn't expose — `git bisect`, `git rebase`, custom plumbing — drop down to `Exec`:

```aro
Exec the <result> for the <command: "git"> with ["bisect", "start"].
```

Prefer the native actions where they fit: they're typed, emit events, and don't depend on the `git` binary for read-only work.

## Next Steps

- [Reference: Actions](Reference-Actions) — full action reference
- [Reference: System Objects](Reference-System-Objects) — `<git>` and other system objects
- [Guide: Events](Guide-Events) — handling Git events
