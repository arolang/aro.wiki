# Streaming Execution

ARO's streaming execution engine enables processing of arbitrarily large datasets with constant memory usage. The runtime automatically optimizes data pipelines to process data incrementally rather than loading entire files into memory.

> **Deferred execution is the default.** Value-producing actions — reads
> (`Read`, `Retrieve`, `Request`, `Extract`, `Parse`, …) and pure
> transformations (`Compute`, `Filter`, `Map`, `Reduce`, `Sort`, `Group`, …) —
> return an `AROFuture` handle. The work *starts* at its statement and runs on a
> dedicated executor; the program *waits* for it the first time something reads
> the value (an effect's argument, a field access, a `when` guard, an export).
> Effects never defer, so observable output stays in source order. Streaming and
> pipeline fusion are optimizations layered on top, applied automatically.
> `ARO_NO_DEFER=1` turns deferral off for diagnosis. See
> [Concurrency](Guide-Concurrency) for the full model, and the `Streaming/`
> components in `Sources/ARORuntime/`.

## The Problem with Eager Loading

Consider this simple pipeline processing a 10GB CSV file:

```aro
Read the <data> from the <file: "transactions.csv">.
Filter the <high-value> from the <data> where <amount> > 1000.
Reduce the <total> from the <high-value> with sum(<amount>).
Log <total> to the <console>.
```

**Without streaming:** The runtime loads the entire 10GB file into memory, parses it into ~15-20GB of dictionaries, then filters and reduces. This causes out-of-memory crashes on most systems.

**With streaming:** The runtime processes the file in 64KB chunks, parsing and filtering each row as it arrives. Only matching rows accumulate, and the total is computed incrementally. Memory usage stays under 1MB regardless of file size.

---

## How Streaming Works

ARO's streaming engine classifies operations into three categories:

### Transformations (Streamable)

Operations that process one element at a time without needing the full collection:

| Operation | Streaming Behavior |
|-----------|-------------------|
| `Filter` | Pass/reject each element immediately |
| `Map` | Transform each element immediately |
| `Transform` | Process each element immediately |
| `Parse` | Parse each chunk as it arrives |

### Drains (Trigger Execution)

Operations that consume the stream and produce a final result:

| Operation | Behavior |
|-----------|----------|
| `Log` | Prints each element as it arrives |
| `Return` | Collects results for response |
| `Store` | Writes each element to repository |
| `Send` | Transmits each element over network |
| `Reduce` | Aggregates incrementally (O(1) memory) |

### Barriers (Require Full Data)

Operations that inherently need the full dataset:

| Operation | ARO spelling | Reason |
|-----------|--------------|--------|
| Sort | `Sort the <s> from the <xs> by "field".` | Must see all elements to order them |
| GroupBy | `Group the <g> from the <xs> by "field".` | Must collect all elements per group |
| Distinct | `Compute the <u: unique> from the <xs>.` | Must track all seen elements |

Barrier operations use **spill-to-disk** strategies for datasets larger than
memory (`Streaming/ExternalSort`, `Streaming/SpillableHashMap`).

---

## Streaming by Default

ARO streams data **by default**. No syntax changes are required:

```aro
(* This automatically streams - same syntax as always *)
Read the <data> from the <file: "huge.csv">.
Filter the <filtered> from <data> where <status> = "active".
Log <filtered> to the <console>.
```

The runtime automatically:
1. Reads the file in 64KB chunks
2. Parses CSV rows incrementally
3. Filters each row as it's parsed
4. Logs matching rows immediately
5. Discards non-matching rows without storing them

---

## Automatic Mode Selection

There is no user-facing qualifier to force streaming or eager loading — the
runtime decides automatically based on the input. Small inputs are loaded
whole; large inputs (see [Streaming Heuristics](#streaming-heuristics)) are read
incrementally. You write the same code either way:

```aro
Read the <data> from the <file: "huge.csv">.
Filter the <filtered> from <data> where <status> = "active".
Log <filtered> to the <console>.
```

---

## Multi-Stage Pipelines

Streaming shines with chained operations. Each stage processes data as it flows through:

```aro
(Process Transactions: Analytics) {
    (* Stage 1: Read CSV file incrementally *)
    Read the <transactions> from the <file: "transactions.csv">.

    (* Stage 2: Filter by date range *)
    Filter the <recent> from <transactions>
        where <date> >= "2024-01-01".

    (* Stage 3: Filter by amount *)
    Filter the <significant> from <recent>
        where <amount> > 100.

    (* Stage 4: Aggregate - triggers pipeline execution *)
    Reduce the <total> from <significant>
        with sum(<amount>).

    Log "Total: " to the <console>.
    Log <total> to the <console>.

    Return an <OK: status> with { total: <total> }.
}
```

**Execution flow:**
```
File -> [64KB chunk] -> Parse Row -> Filter(date) -> Filter(amount) -> Accumulate
     -> [64KB chunk] -> Parse Row -> Filter(date) -> REJECT
     -> [64KB chunk] -> Parse Row -> Filter(date) -> Filter(amount) -> REJECT
     -> ...continues until EOF...
                                                                    -> Return total
```

Each row flows through all filter stages immediately. Rejected rows are discarded without accumulation.

---

## Multi-Consumer Scenarios

When a variable is used by multiple operations, ARO uses **stream teeing**:

```aro
(Order Analytics: Report) {
    Read the <orders> from the <file: "orders.csv">.
    Filter the <active> from <orders> where <status> = "active".

    (* Consumer 1: Calculate total *)
    Reduce the <total> from <active> with sum(<amount>).

    (* Consumer 2: Count orders *)
    Reduce the <count> from <active> with count().

    (* Consumer 3: Find average *)
    Reduce the <average> from <active> with avg(<amount>).

    Return an <OK: status> with {
        total: <total>,
        count: <count>,
        average: <average>
    }.
}
```

### Aggregation Fusion

For multiple `Reduce` operations on the same source, ARO **fuses** them into a single pass:

```aro
(* User writes: *)
Reduce the <total> from <orders> with sum(<amount>).
Reduce the <count> from <orders> with count().
Reduce the <avg> from <orders> with avg(<amount>).

(* ARO executes as single pass: *)
(* sum=0, count=0 *)
(* for each row: sum += amount, count += 1 *)
(* avg = sum / count *)
```

This keeps memory at O(1) regardless of collection size.

---

## Choosing the Right Format

Different file formats have different streaming characteristics:

| Feature | CSV | JSON Array | JSONL | XML |
|---------|-----|------------|-------|-----|
| **True streaming** | Header needed | Must parse full array | Line = record | SAX required |
| **Self-describing** | Types ambiguous | Yes | Yes | Yes |
| **Memory efficient** | Yes | No | Yes | Depends |
| **Error recovery** | Skip line | Corrupts parse | Skip bad line | No |

### JSONL: The Ideal Streaming Format

**JSON Lines (JSONL)** is the recommended format for streaming workloads. Each line is a complete, independent JSON object:

```jsonl
{"id": 1, "name": "Alice", "amount": 100, "status": "active"}
{"id": 2, "name": "Bob", "amount": 200, "status": "pending"}
{"id": 3, "name": "Charlie", "amount": 150, "status": "active"}
```

**Why JSONL excels for streaming:**
1. **Line = Record**: Each line is independently parseable
2. **No global state**: No header row, no array boundaries
3. **Error isolation**: A corrupted line doesn't break the entire file
4. **Append-friendly**: Add new records by appending lines

---

## Memory Characteristics

| Operation | Memory Usage |
|-----------|--------------|
| Read (streaming) | O(chunk size) ~64KB |
| Filter | O(1) per element |
| Map | O(1) per element |
| Reduce (sum/count/avg) | O(1) accumulators |
| Stream Tee | O(buffer size) bounded |
| Sort | O(n) or spill to disk |

---

## Streaming Heuristics

ARO automatically decides whether to stream based on the input size:

| Input | Threshold | Constant |
|-------|-----------|----------|
| Files | ≥ 10 MB streams; smaller loads whole | `StreamingValue.fileSizeThreshold` = 10 000 000 |
| In-memory collections | ≥ 10 000 elements streams | `StreamingValue.elementCountThreshold` = 10 000 |

This selection is fully automatic; there is no qualifier or flag to override it.

---

## Performance Comparison

| Metric | Eager Loading | Streaming |
|--------|---------------|-----------|
| 10GB CSV Peak Memory | 20 GB | ~1 MB |
| Time to First Result | 45 seconds | 10 milliseconds |
| Total Processing Time | 60 seconds | 40 seconds |
| Works on 8GB Laptop | No | Yes |

---

## Design Philosophy

ARO's streaming execution follows these principles:

1. **Transparent**: Same syntax, automatic optimization
2. **Memory-Bounded**: O(1) memory for transformations
3. **Deferred evaluation**: value-producing actions return futures, forced on read (effects never defer)
4. **Bounded pipelining**: a stream's producer runs at most `ARO_STREAM_PREFETCH` elements ahead of its consumer (default 2), so a fast source cannot outrun a slow body into memory
5. **Spill-to-Disk**: Handle datasets larger than memory (see `Streaming/ExternalSort`, `Streaming/SpillableHashMap`)
6. **Aggregation Fusion**: Single-pass multi-aggregation (see `Streaming/PipelineOptimizer`)

Mode selection is automatic — there is no eager qualifier to reach for.

---

## Related Topics

- [Data Pipelines](Guide-Data-Pipelines) - Filter, Map, Reduce operations
- [Concurrency](Guide-Concurrency) - deferral, force points, `parallel for each`
- [Streams and Materialization](Guide-Streams-and-Materialization) - the same idea for HTTP request bodies
- [File System](Guide-File-System) - File I/O operations
- [Services](Guide-Services) - Service architecture
