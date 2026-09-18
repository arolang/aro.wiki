# Working with Dates and Times

ARO provides comprehensive date and time handling capabilities. This guide covers all date/time operations available in ARO.

## The Magic `<now>` Variable

The `<now>` variable is always available without declaration. It returns the current date/time in UTC:

```aro
(* Log current time *)
Log <now> to the <console>.
```

Output: `2025-12-29T15:20:49Z`

### Timezones: UTC only

`<now>` is always UTC, and there is currently no way to shift a date into
another zone. The qualifier slot on `<now>` selects a **property** (below), not
a timezone, so `<now: utc>`, `<now: local>` and `<now: Europe/Berlin>` all fail
at runtime with `Undefined member`. `Extract the <t: timezone> from <now> with
"America/New_York".` reads the date's own zone and ignores the `with` clause,
so it answers `GMT`.

ARO-0041 §"Timezone Support" specifies conversion; the runtime does not
implement it. Convert at the edge — in the client, or in whatever renders the
value — and keep ARO's dates in UTC.

## Date Properties

Extract individual components from dates using qualifiers:

```aro
(* Get year from current date *)
Extract the <year> from the <now: year>.

(* Get month (1-12) *)
Extract the <month> from the <now: month>.

(* Get day of month (1-31) *)
Extract the <day> from the <now: day>.

(* Get hour (0-23) *)
Extract the <hour> from the <now: hour>.

(* Get minute (0-59) *)
Extract the <minute> from the <now: minute>.

(* Get second (0-59) *)
Extract the <second> from the <now: second>.

(* Get day of week as a NAME - "Monday", "Tuesday", ... *)
Extract the <day-of-week> from the <now: dayOfWeek>.

(* Get day of year (1-366) *)
Extract the <day-of-year> from the <now: dayOfYear>.

(* Get ISO week of year (1-53) *)
Extract the <week> from the <now: weekOfYear>.

(* Get the date's timezone identifier - always "GMT" today *)
Extract the <zone> from the <now: timezone>.

(* Get Unix timestamp *)
Extract the <timestamp> from the <now: timestamp>.

(* Get ISO 8601 string *)
Extract the <iso-string> from the <now: iso>.
```

Property names are matched case-insensitively, so `<now: dayofweek>` works too.
Anything outside this set is an `Undefined member` error at runtime.

## Parsing Dates

Parse ISO 8601 date strings into ARODate objects:

```aro
(* Parse a date string *)
Compute the <meeting: date> from "2025-06-15T14:00:00Z".

(* Extract properties from parsed date *)
Extract the <meeting-year> from the <meeting: year>.
Extract the <meeting-month> from the <meeting: month>.
```

Supported formats:
- Full ISO 8601: `2025-06-15T14:00:00Z`
- With timezone offset: `2025-06-15T14:00:00+02:00`
- Date only: `2025-06-15`
- Date with time: `2025-06-15T14:00:00`

## Date Formatting

The `format` qualifier renders a date as text:

```aro
Compute the <formatted: format> from <now>.
(* Result: "December 29, 2025" *)
```

> **The `with "pattern"` clause is currently ignored**
> ([#577](https://git.ausdertechnik.de/arolang/aro/-/issues/577)). All four of
> these produce the same string — `"December 29, 2025"` — because the runtime
> reads the pattern from a framework variable the `with` clause does not bind,
> and falls back to its default long-date pattern:
>
> ```aro
> Compute the <formatted: format> from <now> with "MMMM dd, yyyy".
> Compute the <short-date: format> from <now> with "MMM dd, yyyy".
> Compute the <time-only: format> from <now> with "HH:mm:ss".
> Compute the <european: format> from <now> with "dd.MM.yyyy".
> ```
>
> Until it is fixed, build other shapes from the date properties above —
> `Extract the <y> from the <now: year>.` and friends, joined with `++` — or
> use `<now: iso>` for a machine-readable rendering.

### Format Pattern Reference

The patterns below are what `format` is *specified* to accept, and what it will
accept once #577 is fixed. They are Foundation `DateFormatter` patterns.

| Pattern | Description | Example |
|---------|-------------|---------|
| `yyyy` | 4-digit year | 2025 |
| `yy` | 2-digit year | 25 |
| `MMMM` | Full month name | December |
| `MMM` | Abbreviated month | Dec |
| `MM` | 2-digit month | 12 |
| `dd` | 2-digit day | 29 |
| `d` | Day without leading zero | 29 |
| `EEEE` | Full weekday name | Sunday |
| `EEE` | Abbreviated weekday | Sun |
| `HH` | Hour (24-hour, 00-23) | 15 |
| `hh` | Hour (12-hour, 01-12) | 03 |
| `mm` | Minute (00-59) | 20 |
| `ss` | Second (00-59) | 49 |
| `a` | AM/PM marker | PM |
| `Z` | Timezone offset | +0000 |

## Relative Date Offsets

Create dates relative to another date using offset qualifiers:

```aro
(* Add time *)
Compute the <tomorrow: +1d> from <now>.
Compute the <next-week: +7d> from <now>.
Compute the <one-hour-later: +1h> from <now>.
Compute the <thirty-min-later: +30m> from <now>.

(* Subtract time *)
Compute the <yesterday: -1d> from <now>.
Compute the <last-week: -7d> from <now>.
Compute the <one-hour-ago: -1h> from <now>.
```

### Offset Units

| Unit | Description | Example |
|------|-------------|---------|
| `s`, `second`, `seconds` | Seconds | `+30s`, `-10s` |
| `m`, `min`, `minute`, `minutes` | Minutes | `+15m`, `-5m` |
| `h`, `hour`, `hours` | Hours | `+2h`, `-1h` |
| `d`, `day`, `days` | Days | `+1d`, `-7d` |
| `w`, `week`, `weeks` | Weeks | `+2w`, `-1w` |
| `month`, `months` | Months | `+1month`, `-3months` |
| `y`, `year`, `years` | Years | `+1y`, `-2y` |

> **Write months out.** The unit is lowercased before it is matched, so the
> `M`-for-months shorthand collides with `m`-for-minutes and loses:
> `<x: +1M>` adds **one minute**, silently. `mo` is not recognised at all.
> `+1month` / `+3months` is the spelling that works.

## Date Ranges

Create and work with date ranges:

```aro
(* Create a date range *)
Create the <vacation: date-range> from <start-date> to <end-date>.

(* Get range properties *)
Extract the <days> from the <vacation: days>.
Extract the <hours> from the <vacation: hours>.
Extract the <minutes> from the <vacation: minutes>.
Extract the <seconds> from the <vacation: seconds>.

(* Get range endpoints *)
Extract the <start> from the <vacation: start>.
Extract the <end> from the <vacation: end>.
```

### Range Membership

ARO has no `in` operator for ranges. Check whether a date falls inside a
range by comparing it against the range endpoints in a guarded (`when`)
statement. Extract the endpoints first, then compare with `<` / `>`:

```aro
Extract the <range-start> from the <vacation: start>.
Extract the <range-end> from the <vacation: end>.

(* Inside the range *)
Log "Booking is during vacation" to the <console>
    when <booking-date> > <range-start> and <booking-date> < <range-end>.

(* Outside the range *)
Log "Date is outside vacation period" to the <console>
    when <check-date> < <range-start> or <check-date> > <range-end>.
```

## Date Distance

Calculate the distance between two dates:

```aro
(* Calculate distance to deadline *)
Compute the <remaining: distance> from <now> to <deadline>.

(* Get distance in various units *)
Extract the <days-left> from the <remaining: days>.
Extract the <hours-left> from the <remaining: hours>.
Extract the <minutes-left> from the <remaining: minutes>.
Extract the <seconds-left> from the <remaining: seconds>.
```

## Recurrence Patterns

Create recurring schedules:

```aro
(* Simple intervals *)
Create the <daily: recurrence> with "every day".
Create the <weekly: recurrence> with "every week".
Create the <biweekly: recurrence> with "every 2 weeks".
Create the <monthly: recurrence> with "every month".

(* Weekday-based *)
Create the <mondays: recurrence> with "every monday".
Create the <fridays: recurrence> with "every friday".
Create the <second-tuesday: recurrence> with "every second tuesday".
Create the <last-friday: recurrence> with "every last friday".
```

### Getting Occurrences

```aro
(* Get next occurrence *)
Extract the <next-meeting> from the <weekly: next>.

(* Get previous occurrence *)
Extract the <last-meeting> from the <weekly: previous>.

(* Get pattern string *)
Extract the <pattern> from the <weekly: pattern>.
```

## Date Comparisons

Dates are compared with the ordinary relational operators (`<`, `>`, `<=`,
`>=`) in a guarded (`when`) statement. There is no `before` / `after`
keyword:

```aro
(* "before" is < , "after" is > *)
Log "Booking is before deadline" to the <console> when <booking-date> < <deadline>.

Log "Event is in the future" to the <console> when <event-date> > <now>.

(* Combined with other conditions *)
Log "Order is within the period" to the <console>
    when <order-date> > <start> and <order-date> < <end>.
```

## Complete Example

```aro
(Application-Start: Booking System) {
    Log "=== Booking System ===" to the <console>.

    (* Get current time *)
    Log <now> to the <console>.

    (* Parse booking deadline *)
    Compute the <deadline: date> from "2025-12-31T23:59:59Z".

    (* Calculate days remaining *)
    Compute the <remaining: distance> from <now> to <deadline>.
    Extract the <days-left> from the <remaining: days>.
    Log <days-left> to the <console>.

    (* Check if booking is still open *)
    Log "Bookings are still open!" to the <console> when <now> < <deadline>.

    (* Format deadline for display - long date, see #577 above *)
    Compute the <formatted-deadline: format> from <deadline>.
    Log <formatted-deadline> to the <console>.

    (* Create weekly reminder schedule *)
    Create the <reminders: recurrence> with "every monday".
    Extract the <next-reminder> from the <reminders: next>.
    Log <next-reminder> to the <console>.

    Return an <OK: status> for the <booking-system>.
}
```

## Best Practices

1. **Everything is UTC** - ARO has no timezone conversion, so treat every date it produces or parses as UTC and convert at the display edge.

2. **Use ISO 8601 for exchange** - When sending dates between systems, use `<date: iso>`.

3. **Validate date ranges** - Ensure start dates come before end dates when creating ranges.

4. **Spell out `month`** - `+1M` is one minute, not one month (see [Offset Units](#offset-units)).

5. **Use recurrence for scheduling** - Prefer recurrence patterns over manual date calculations for repeating events.

## See Also

- [Advanced Features Specification](https://github.com/arolang/aro/blob/main/Proposals/ARO-0010-advanced-features.md) - Date/time handling specification
- [Guide: Computations](Guide-Computations)
- [Guide: Control Flow](Guide-Control-Flow)
