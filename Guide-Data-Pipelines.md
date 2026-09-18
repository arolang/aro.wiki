# Data Pipelines

ARO provides a map/reduce style data pipeline for filtering, transforming, and aggregating collections. Results can be typed via OpenAPI schemas.

## Pipeline Operations

ARO supports these core data operations:

| Operation | Purpose | Example |
|-----------|---------|---------|
| **Fetch** | Retrieve and filter into a typed collection | `Fetch the <active> from the <users> where <status> is "active".` |
| **Filter** | Filter an existing collection | `Filter the <active> from the <users> where <status> is "active".` |
| **Map** | Transform to a different type | `Map the <summaries> from the <users>.` |
| **Group** | Partition by a field value | `Group the <status-groups> from the <orders> by "status".` |
| **Reduce** | Aggregate to a single value | `Reduce the <total> from the <orders> with sum(<amount>).` |
| **Sort** | Order a collection | `Sort the <ordered> from the <users> by "name".` |

### Type Annotations (Optional)

Type annotations are **optional** since ARO infers result types. When needed, use the colon syntax inside the result specifier:

```aro
(* Without type annotation - inferred *)
Filter the <active-users> from the <users> where <active> is true.

(* With explicit type annotation *)
Filter the <active-users: List<User>> from the <users> where <active> is true.
```

See the [Type System Specification](https://github.com/arolang/aro/blob/main/Proposals/ARO-0003-type-system.md) for details.

---

## Fetch

Retrieves and filters data into a typed collection.

```aro
(* Basic *)
Fetch the <users: List<User>> from the <all-users>.

(* With filter *)
Fetch the <active-users: List<User>> from the <all-users>
    where <status> is "active".
```

> **Repositories** are addressed globally by name. When retrieving from a
> repository, use the `Retrieve` action with a **bracketed** `where` clause:
>
> ```aro
> Retrieve the <user> from the <user-repository> where <id> is <userId>.
> ```
>
> A repository `Retrieve` with a *single* non-equality predicate currently
> matches on equality regardless of the operator
> ([#565](https://git.ausdertechnik.de/arolang/aro/-/issues/565)). Until that
> lands, retrieve and then `Filter`:
>
> ```aro
> Retrieve the <all-orders> from the <order-repository>.
> Filter the <high-value> from the <all-orders> where <amount> > 1000.
> ```

---

## Filter

Filters an existing collection with a predicate.

```aro
(* Filter by equality *)
Filter the <admins: List<User>> from the <users>
    where <role> is "admin".

(* Filter by comparison *)
Filter the <high-value: List<Order>> from the <orders>
    where <amount> > 1000.
```

### Comparison Operators

| Operator | Description | Example |
|----------|-------------|---------|
| `is`, `=` | Equality | `<status> is "active"` |
| `is not`, `!=` | Inequality | `<role> is not "guest"` |
| `>`, `>=`, `<`, `<=` | Comparison | `<age> >= 18` |
| `in` | Set membership | `<status> in "a,b"` |
| `not in` | Set exclusion | `<status> not in <excluded>` |
| `contains` | Substring | `<name> contains "test"` |
| `matches` | Regex pattern | `<email> matches /^admin@/i` |

### Chaining Conditions

Predicates chain with `and` and `or` inside one `where` clause; `and` binds
tighter, and parentheses group explicitly (ARO-0018 §2.2):

```aro
Filter the <active-premium: List<User>> from the <users>
    where <status> is "active" and <tier> is "premium".

Filter the <reachable: List<User>> from the <users>
    where (<status> is "active" or <status> is "trial") and <verified> is true.
```

`between lo and hi` is inclusive; the `and` after `lo` belongs to `between`, so
the predicate still chains:

```aro
Filter the <mid-range: List<Order>> from the <orders>
    where <amount> between 100 and 500 and <status> is "paid".
```

Chaining separate `Filter` statements still works, and is worth reaching for
when you want to name and inspect an intermediate stage:

```aro
Filter the <active: List<User>> from the <users>
    where <status> is "active".
Filter the <active-premium: List<User>> from the <active>
    where <tier> is "premium".
```

### Set Membership with `in` and `not in`

The `in` and `not in` operators accept either a CSV string or an array variable:

```aro
(* Using CSV string *)
Filter the <pending> from the <orders>
    where <status> in "pending,processing".

(* Using array variable *)
Create the <exclude-statuses> with ["cancelled", "refunded"].
Filter the <active> from the <orders>
    where <status> not in <exclude-statuses>.
```

The `matches` operator supports regex literals with flags:

```aro
(* Filter users with admin emails *)
Filter the <admins: List<User>> from the <users>
    where <email> matches /^admin@|@admin\./i.
```

---

## Map

Transforms a collection to a different OpenAPI-defined type. The runtime automatically maps fields with matching names.

```aro
(* Map User to UserSummary *)
Map the <summaries: List<UserSummary>> from the <users>.
```

**Requirements:**
- Target type must be defined in `openapi.yaml` components/schemas
- Fields with matching names are automatically copied
- Missing optional fields are omitted; missing required fields cause an error

Used without a target schema, `Map` passes the collection through unchanged.

### Example Types

```yaml
# openapi.yaml
components:
  schemas:
    User:
      type: object
      properties:
        id: { type: string }
        name: { type: string }
        email: { type: string }
        password-hash: { type: string }

    UserSummary:
      type: object
      properties:
        id: { type: string }
        name: { type: string }
        email: { type: string }
```

When mapping `List<User>` to `List<UserSummary>`, only `id`, `name`, and `email` are copied. Sensitive fields like `password-hash` are excluded.

---

## Group

Partitions a collection into a dictionary mapping each unique field value to an array of items with that value.

```aro
Group the <status-groups> from the <orders> by "status".
(* Result: { "active": [...], "pending": [...], "cancelled": [...] } *)
```

---

## Reduce

Aggregates a collection to a single value using aggregation functions.

```aro
(* Count items *)
Reduce the <user-count: Integer> from the <users>
    with count().

(* Sum numeric field *)
Reduce the <total-revenue: Float> from the <orders>
    with sum(<amount>).

(* Average *)
Reduce the <avg-price: Float> from the <products>
    with avg(<price>).

(* Min/Max *)
Reduce the <highest-score: Float> from the <scores>
    with max(<value>).
```

A `Reduce` statement takes **either** a `where` clause **or** a `with`
aggregate — not both. To aggregate a subset, filter first:

```aro
Filter the <pending: List<Order>> from the <orders>
    where <status> is "pending".
Reduce the <pending-count: Integer> from the <pending>
    with count().
```

### Aggregation Functions

| Function | Description | Example |
|----------|-------------|---------|
| `count()` | Number of items | `with count()` |
| `sum(field)` | Sum of numeric field | `with sum(<amount>)` |
| `avg(field)` | Average of numeric field | `with avg(<price>)` |
| `min(field)` | Minimum value | `with min(<date>)` |
| `max(field)` | Maximum value | `with max(<score>)` |
| `first(field)` | First value in order | `with first(<amount>)` |
| `last(field)` | Last value in order | `with last(<amount>)` |

For arrays of plain numbers, the aggregate functions can be called without a
field argument (e.g. `with sum()`, `with avg()`).

---

## Sort

The `Sort` action orders a collection. Verbs `Sort`, `Order`, and `Arrange` are
equivalent. Sort ascending by default; descending is selected with the
`descending` qualifier on the result.

```aro
(* Sort a list of objects by a field, ascending *)
Sort the <alphabetical: List<User>> from the <users> by "name".

(* Descending, spelled after the by target *)
Sort the <ranked: List<User>> from the <users> by "score" descending.

(* A bound string variable names the field dynamically *)
Sort the <ordered: List<User>> from the <users> by <sort-key>.

(* Scalar list — no key needed *)
Sort the <sorted-numbers> for the <numbers>.
Sort the <top-scores: descending> for the <scores>.
```

**A list of records must carry a `by` clause.** Sorting one without a key is an
error naming the contract, not a silent pass-through — the statement used to
bind the input untouched, so an `aro check`-green program returned unsorted
results (GitLab #491). A missing field, mixed key types, and unsortable values
all fail the same way. Field values must be uniformly numeric or uniformly
strings; the sort is stable.

> **Note:** SQL-style `order by ... asc/desc`, `limit`, and `offset` clauses are
> not part of the current parser. Use the `Sort` action for ordering.

---

## Pipeline Composition

Chain operations to build complex data transformations. Because ARO variables are
immutable, each statement produces a new binding that later statements reference:

```aro
(Generate Report: Analytics) {
    (* Step 1: Filter recent, high-value orders *)
    Filter the <high-value: List<Order>> from the <orders>
        where <amount> > 1000.

    (* Step 2: Sort by amount, largest first *)
    Sort the <ranked: List<Order>> from the <high-value> by "amount".

    (* Step 3: Map to summaries *)
    Map the <summaries: List<OrderSummary>> from the <ranked>.

    (* Step 4: Aggregate *)
    Reduce the <total: Float> from the <high-value>
        with sum(<amount>).
    Reduce the <count: Integer> from the <high-value>
        with count().

    Return an <OK: status> with {
        orders: <summaries>,
        total: <total>,
        count: <count>
    }.
}
```

---

## Automatic Pipeline Detection

**ARO automatically detects pipelines without requiring explicit operators like `|>`.**

The runtime recognizes data flow chains through immutable variable dependencies, providing the benefits of pipeline operators without new syntax.

### How It Works

Because ARO variables are immutable, each statement creates a new binding that later statements reference. This creates an explicit data flow graph:

```aro
(* ARO automatically detects this as a 4-stage pipeline *)
Filter the <current-year> from <transactions> where <year> = "2024".
Filter the <high-value> from <current-year> where <amount> > 500.
Filter the <completed> from <high-value> where <status> = "completed".
Filter the <electronics> from <completed> where <category> = "electronics".
```

Runtime automatically recognizes the dependency chain:
```
transactions → current-year → high-value → completed → electronics
```

### Benefits of Named Pipelines

With named intermediate values, you can:

**1. Inspect each stage during debugging:**
```aro
Filter the <current-year> from <transactions> where <year> = "2024".
Log <current-year> to the <console>.  (* Debug: see year-filtered data *)

Filter the <high-value> from <current-year> where <amount> > 500.
Log <high-value> to the <console>.  (* Debug: see high-value data *)
```

**2. Reuse intermediate results for multiple operations:**
```aro
Filter the <active-orders> from <orders> where <status> = "active".

(* Reuse active-orders for multiple aggregations *)
Reduce the <total> from <active-orders> with sum(<amount>).
Reduce the <count> from <active-orders> with count().
Reduce the <average> from <active-orders> with avg(<amount>).
```

### Optimization Strategies

The runtime applies several optimizations based on detected patterns:

| Pattern | Optimization | Memory |
|---------|--------------|--------|
| **Linear chain** | Streaming pipeline | O(1) |
| **Multiple aggregations** | Aggregation fusion (single pass) | O(k accumulators) |
| **Fan-out** | Stream tee with bounded buffer | O(buffer size) |

See the [Streaming Execution Guide](Guide-Streaming-Execution) for details on how ARO optimizes pipelines.

### Resources

- **Proposal**: [ARO-0086 - Automatic Pipeline Detection](https://github.com/arolang/aro/blob/main/Proposals/ARO-0086-automatic-pipeline-detection.md)
- **Related**: [ARO-0018 - Data Pipelines](https://github.com/arolang/aro/blob/main/Proposals/ARO-0018-query-language.md), [ARO-0051 - Streaming Execution](https://github.com/arolang/aro/blob/main/Proposals/ARO-0051-streaming-execution.md)
- **Examples**: `Examples/DataPipeline/`, `Examples/GroupDemo/`, `Examples/SortExample/`, `Examples/StreamingPipeline/`

---

## Complete Example

### openapi.yaml

```yaml
openapi: 3.0.3
info:
  title: Order Analytics
  version: 1.0.0

components:
  schemas:
    Order:
      type: object
      properties:
        id: { type: string }
        customer-id: { type: string }
        customer-name: { type: string }
        amount: { type: number }
        status: { type: string }
        region: { type: string }
      required: [id, customer-id, amount, status]

    OrderSummary:
      type: object
      properties:
        id: { type: string }
        customer-name: { type: string }
        amount: { type: number }
      required: [id, customer-name, amount]
```

### analytics.aro

```aro
(* Application entry point *)
(Application-Start: Order Analytics) {
    Log "Order Analytics ready" to the <console>.
    Return an <OK: status> for the <startup>.
}

(* Analytics report generation *)
(Generate Report: Order Analytics) {
    (* Aggregate over all orders *)
    Reduce the <total-revenue: Float> from the <orders>
        with sum(<amount>).

    Reduce the <order-count: Integer> from the <orders>
        with count().

    Reduce the <avg-order: Float> from the <orders>
        with avg(<amount>).

    (* Filter pending orders, then count them *)
    Filter the <pending: List<Order>> from the <orders>
        where <status> is "pending".

    Reduce the <pending-count: Integer> from the <pending>
        with count().

    (* Map to summaries for response *)
    Map the <summaries: List<OrderSummary>> from the <orders>.

    Return an <OK: status> with {
        orders: <summaries>,
        metrics: {
            total-revenue: <total-revenue>,
            order-count: <order-count>,
            avg-order-value: <avg-order>,
            pending-count: <pending-count>
        }
    }.
}
```

---

## Design Philosophy

ARO's data pipelines follow these principles:

1. **Type-First**: Results can be typed via OpenAPI schemas
2. **No SQL Complexity**: No JOINs, subqueries, or CTEs
3. **Pipeline Style**: Chain simple operations for complex transformations
4. **Predictable Performance**: Simple operations with clear cost
5. **Automatic Optimization**: Pipeline detection and streaming without syntax changes

For complex data needs, use multiple feature sets and compose results in your business logic.
