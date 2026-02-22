# Data Pipelines

ARO provides a map/reduce style data pipeline for filtering, transforming, and aggregating collections. All operations are type-safe, with results typed via OpenAPI schemas.

## Pipeline Operations

ARO supports four core data operations:

| Operation | Purpose | Example |
|-----------|---------|---------|
| **Retrieve** | Retrieve and filter data | `<Retrieve> the <users> from the <repository>...` |
| **Filter** | Filter existing collection | `<Filter> the <active> from the <users>...` |
| **Map** | Transform to different type | `<Map> the <summaries> from the <users>.` |
| **Reduce** | Aggregate to single value | `<Reduce> the <total> from the <orders> with sum(<amount>).` |

### Type Annotations (Optional)

Type annotations are **optional** since ARO infers result types. When needed, use `as Type` after the result:

```aro
(* Without type annotation - inferred *)
<Filter> the <active-users> from the <users> where <active> is true.

(* With explicit type annotation *)
<Filter> the <active-users> as List<User> from the <users> where <active> is true.

(* Alternative colon syntax also works *)
<Filter> the <active-users: List<User>> from the <users> where <active> is true.
```

See the [Type System Specification](https://github.com/KrisSimon/aro/blob/main/Proposals/ARO-0003-type-system.md) for details.

---

## Retrieve

Retrieves data from repositories with optional filtering, sorting, and pagination.

```aro
(* Basic retrieve *)
<Retrieve> the <users: List<User>> from the <user-repository>.

(* With filter *)
<Retrieve> the <active-users: List<User>> from the <users>
    where <status> is "active".

(* With sorting *)
<Retrieve> the <recent-users: List<User>> from the <users>
    order by <created-at> desc.

(* With pagination *)
<Retrieve> the <page: List<User>> from the <users>
    order by <name> asc
    limit 20
    offset 40.

(* Combined *)
<Retrieve> the <top-customers: List<User>> from the <users>
    where <tier> is "premium"
    order by <total-purchases> desc
    limit 10.
```

---

## Filter

Filters an existing collection with a predicate.

```aro
(* Filter by equality *)
<Filter> the <admins: List<User>> from the <users>
    where <role> is "admin".

(* Filter by comparison *)
<Filter> the <high-value: List<Order>> from the <orders>
    where <amount> > 1000.

(* Filter with multiple conditions *)
<Filter> the <active-premium: List<User>> from the <users>
    where <status> is "active" and <tier> is "premium".
```

### Comparison Operators

| Operator | Description | Example |
|----------|-------------|---------|
| `is`, `=` | Equality | `<status> is "active"` |
| `is not`, `!=` | Inequality | `<role> is not "guest"` |
| `>`, `>=`, `<`, `<=` | Comparison | `<age> >= 18` |
| `in` | Set membership | `<status> in ["a", "b"]` |
| `not in` | Set exclusion | `<status> not in <excluded>` |
| `between` | Range | `<price> between 10 and 100` |
| `contains` | Substring | `<name> contains "test"` |
| `starts with` | Prefix match | `<email> starts with "admin"` |
| `ends with` | Suffix match | `<file> ends with ".pdf"` |
| `matches` | Regex pattern | `<email> matches /^admin@/i` |

### Set Membership with `in` and `not in`

The `in` and `not in` operators accept either a CSV string or an array variable:

```aro
(* Using CSV string *)
<Filter> the <pending> from the <orders>
    where <status> in "pending,processing".

(* Using array variable *)
<Create> the <exclude-statuses> with ["cancelled", "refunded"].
<Filter> the <active> from the <orders>
    where <status> not in <exclude-statuses>.
```

The `matches` operator supports regex literals with flags:

```aro
(* Filter users with admin emails *)
<Filter> the <admins: List<User>> from the <users>
    where <email> matches /^admin@|@admin\./i.

(* Filter valid email addresses *)
<Filter> the <valid-emails: List<User>> from the <users>
    where <email> matches /^[\w.+-]+@[\w.-]+\.[a-zA-Z]{2,}$/i.
```

---

## Map

Transforms a collection to a different OpenAPI-defined type. The runtime automatically maps fields with matching names.

```aro
(* Map User to UserSummary *)
<Map> the <summaries: List<UserSummary>> from the <users>.
```

**Requirements:**
- Target type must be defined in `openapi.yaml` components/schemas
- Fields with matching names are automatically copied
- Missing optional fields are omitted
- Missing required fields cause an error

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
        created-at: { type: string }

    UserSummary:
      type: object
      properties:
        id: { type: string }
        name: { type: string }
        email: { type: string }
```

When mapping `List<User>` to `List<UserSummary>`, only `id`, `name`, and `email` are copied. Sensitive fields like `password-hash` are excluded.

---

## Reduce

Aggregates a collection to a single value using aggregation functions.

```aro
(* Count items *)
<Reduce> the <user-count: Integer> from the <users>
    with count().

(* Sum numeric field *)
<Reduce> the <total-revenue: Float> from the <orders>
    with sum(<amount>).

(* Average *)
<Reduce> the <avg-price: Float> from the <products>
    with avg(<price>).

(* Min/Max *)
<Reduce> the <highest-score: Float> from the <scores>
    with max(<value>).

(* With filter *)
<Reduce> the <pending-count: Integer> from the <orders>
    where <status> is "pending"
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
| `first()` | First element | `with first()` |
| `last()` | Last element | `with last()` |

---

## Pipeline Composition

Chain operations to build complex data transformations:

```aro
(Generate Report: Analytics) {
    (* Step 1: Retrieve recent orders *)
    <Retrieve> the <recent-orders: List<Order>> from the <orders>
        where <created-at> > now().minus(30.days)
        order by <created-at> desc.

    (* Step 2: Filter high-value orders *)
    <Filter> the <high-value: List<Order>> from the <recent-orders>
        where <amount> > 1000.

    (* Step 3: Map to summaries *)
    <Map> the <summaries: List<OrderSummary>> from the <high-value>.

    (* Step 4: Calculate total *)
    <Reduce> the <total: Float> from the <high-value>
        with sum(<amount>).

    <Return> an <OK: status> with {
        orders: <summaries>,
        total: <total>,
        count: <high-value>.count()
    }.
}
```

---

## Automatic Pipeline Detection

**ARO automatically detects pipelines without requiring explicit operators like `|>`.**

The runtime recognizes data flow chains through immutable variable dependencies, providing all the benefits of pipeline operators without new syntax.

### How It Works

Because ARO variables are immutable, each statement creates a new binding that later statements reference. This creates an explicit data flow graph:

```aro
(* ARO automatically detects this as a 4-stage pipeline *)
<Filter> the <current-year> from <transactions> where <year> = "2024".
<Filter> the <high-value> from <current-year> where <amount> > 500.
<Filter> the <completed> from <high-value> where <status> = "completed".
<Filter> the <electronics> from <completed> where <category> = "electronics".
```

Runtime automatically recognizes the dependency chain:
```
transactions → current-year → high-value → completed → electronics
```

### Why Not Use `|>` Operator?

| Aspect | Explicit `|>` Operator | ARO Automatic Detection |
|--------|----------------------|-------------------------|
| **Syntax** | New operator to learn | Natural language (no change) |
| **Debugging** | Hard (no variable names) | Easy (named variables) |
| **Error messages** | "Pipeline failed at step 3" | "Cannot filter <completed> from <high-value>" |
| **Backward compat** | Breaking change | Transparent |
| **Inspection** | Requires special syntax | `<Log> <current-year> to <console>.` |

### Benefits of Named Pipelines

With named intermediate values, you can:

**1. Inspect each stage during debugging:**
```aro
<Filter> the <current-year> from <transactions> where <year> = "2024".
<Log> <current-year> to the <console>.  (* Debug: see year-filtered data *)

<Filter> the <high-value> from <current-year> where <amount> > 500.
<Log> <high-value> to the <console>.  (* Debug: see high-value data *)
```

**2. Get clear error messages that reference specific variables:**
```
Error: Cannot filter the completed from the high-value where status = "completed"
  Variable: <high-value>
  Location: analytics.aro:15
```

**3. Reuse intermediate results for multiple operations:**
```aro
<Filter> the <active-orders> from <orders> where <status> = "active".

(* Reuse active-orders for multiple aggregations *)
<Reduce> the <total> from <active-orders> with sum(<amount>).
<Reduce> the <count> from <active-orders> with count().
<Reduce> the <average> from <active-orders> with avg(<amount>).
```

### Optimization Strategies

The runtime applies several optimizations based on detected patterns:

| Pattern | Optimization | Memory |
|---------|--------------|--------|
| **Linear chain** | Streaming pipeline | O(1) |
| **Multiple aggregations** | Aggregation fusion (single pass) | O(k accumulators) |
| **Fan-out** | Stream tee with bounded buffer | O(buffer size) |

See the [Streaming Execution Guide](Guide-Streaming-Execution) for complete details on how ARO optimizes pipelines.

### Resources

- **Proposal**: [ARO-0067 - Automatic Pipeline Detection](https://github.com/KrisSimon/aro/blob/main/Proposals/ARO-0067-automatic-pipeline-detection.md)
- **Related**: [ARO-0051 - Streaming Execution](https://github.com/KrisSimon/aro/blob/main/Proposals/ARO-0051-streaming-execution.md)
- **Examples**: `Examples/DataPipeline/`, `Examples/StreamingPipeline/`

---

## Sorting

Sort results by one or more fields:

```aro
(* Single field, ascending *)
<Retrieve> the <users: List<User>> from the <repository>
    order by <name> asc.

(* Single field, descending *)
<Retrieve> the <recent: List<Order>> from the <orders>
    order by <created-at> desc.

(* Multiple fields *)
<Retrieve> the <products: List<Product>> from the <catalog>
    order by <category> asc, <price> desc.
```

---

## Pagination

Limit results with offset for pagination:

```aro
(* First page: items 1-20 *)
<Retrieve> the <page1: List<User>> from the <users>
    order by <name> asc
    limit 20.

(* Second page: items 21-40 *)
<Retrieve> the <page2: List<User>> from the <users>
    order by <name> asc
    limit 20
    offset 20.

(* Third page: items 41-60 *)
<Retrieve> the <page3: List<User>> from the <users>
    order by <name> asc
    limit 20
    offset 40.
```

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
        created-at: { type: string, format: date-time }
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
    <Log> "Order Analytics ready" to the <console>.
    <Return> an <OK: status> for the <startup>.
}

(* Analytics report generation *)
(Generate Report: Order Analytics) {
    (* Retrieve recent orders *)
    <Retrieve> the <recent: List<Order>> from the <orders>
        where <created-at> > now().minus(30.days)
        order by <created-at> desc.

    (* Calculate metrics *)
    <Reduce> the <total-revenue: Float> from the <recent>
        with sum(<amount>).

    <Reduce> the <order-count: Integer> from the <recent>
        with count().

    <Reduce> the <avg-order: Float> from the <recent>
        with avg(<amount>).

    (* Filter pending orders *)
    <Filter> the <pending: List<Order>> from the <recent>
        where <status> is "pending".

    <Reduce> the <pending-count: Integer> from the <pending>
        with count().

    (* Map to summaries for response *)
    <Map> the <summaries: List<OrderSummary>> from the <recent>.

    <Return> an <OK: status> with {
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

1. **Type-First**: All results are typed via OpenAPI schemas
2. **No SQL Complexity**: No JOINs, subqueries, or CTEs
3. **Pipeline Style**: Chain simple operations for complex transformations
4. **Predictable Performance**: Simple operations with clear cost
5. **Automatic Optimization**: Pipeline detection and streaming without syntax changes

For complex data needs, use multiple feature sets and compose results in your business logic.
