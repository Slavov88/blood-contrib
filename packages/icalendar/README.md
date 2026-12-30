# icalendar

Reads and writes UTF-8 iCalendar files and expands common recurring events ([RFC 5545](https://www.rfc-editor.org/rfc/rfc5545)). No file access or timezone database needed.

Maintainer: @Slavov88

```blood
let src = "BEGIN:VCALENDAR\nVERSION:2.0\nPRODID:-//Example//EN\nBEGIN:VEVENT\nUID:1@example.org\nDTSTAMP:20240501T090000Z\nDTSTART;VALUE=DATE:20240502\nRRULE:FREQ=MONTHLY;BYDAY=1TH;COUNT=3\nEXDATE;VALUE=DATE:20240606\nSUMMARY:Market\\, east gate\nEND:VEVENT\nEND:VCALENDAR\n"
let cal = icalendar.parse(src)?
let first = std.time.parse_date("2024-05-01")?
let last = std.time.parse_date("2024-07-31")?
for event in icalendar.events(cal) {
    if event.get("SUMMARY") is .Some(p) { assert p.text()? == "Market, east gate" }
    let times = icalendar.occurrences(event, first, last)?
    assert times.len() == 2  // May 2 and July 4; June 6 is excluded.
}
let output = icalendar.write(cal)?
```

`parse(bytes)` accepts a string or byte slice. It removes one space or tab after a folded newline **before** checking UTF-8. LF and CRLF, a leading UTF-8 BOM and a missing final newline are accepted. `write(cal)` uses CRLF, folding at or before 75 bytes without splitting a character. Names become uppercase; parameter quoting and line breaks may change.

- `Calendar.properties` and `Calendar.components` keep file order. Each `Component` has a `name`, `properties` and `children` (e.g. alarms). `events(cal)` returns **copies** of top-level VEVENTs. To edit, change `cal.components` directly.
- `component.get(name)` and `property.parameter(name)` return the first match, ignoring ASCII case. For repeated properties or parameter lists, use `properties` and `property.params` (each parameter has `name` and `values`).
- `property.value` is the unfolded, still encoded value. Use `property.text()` and `icalendar.escape(text)` for a single TEXT field such as SUMMARY, not a URI or a list. Escaping normalizes newlines to `\n`.
- `property.date_time()` reads an event start or end as `Date(date)` for `VALUE=DATE`, `Floating(date, clock)`, `Utc(date, clock)` or `Zoned(date, clock, tzid)`. Dates are `std.time.Date`; clocks are `HHMMSS` strings.

## Recurring events

`occurrences(event, first, last)` returns a `Vec<DateTime>` of unique starts in order, not durations or overlapping events. Both `std.time.Date` endpoints are inclusive. Supply one master VEVENT with `DTSTART`. Use the same form throughout: `VALUE=DATE`, floating time or UTC. A one-off event works too.

- One optional `RRULE`: `DAILY`, `WEEKLY`, `MONTHLY` or `YEARLY`; `INTERVAL`, `COUNT` or inclusive `UNTIL`, `WKST` (default Monday), `BYMONTH`, `BYMONTHDAY` and `BYDAY`. For example, `1TH` is the first Thursday and `-1MO` the last Monday. Only monthly and yearly rules allow ordinal weekdays. Weekly rules cannot use `BYMONTHDAY`.
- `DTSTART` must match the rule and counts as the first start. Nonexistent dates are skipped, not clamped. `COUNT` applies before windowing and exclusions. Repeated or comma-separated `RDATE` adds starts independently of the rule; `EXDATE` wins even over `DTSTART`.
- Unsupported rules, `TZID`, leap seconds, period-valued `RDATE`, `EXRULE` and detached `RECURRENCE-ID` events return errors. No timezone conversion or merging of overrides from other events.
- Years 0001–9999. At most 4,096 bytes per rule, 64 entries per selector list, 4,096 `RDATE` and `EXDATE` values combined (before deduplication), and 36,600 calendar days scanned per call. `COUNT` may require scanning from `DTSTART`; otherwise scanning can jump to `first`. `COUNT` and `INTERVAL` must be positive signed 32-bit integers. Exceeding a limit returns an error, never a partial list.

## Limits

This is a content-line reader and writer, not a full calendar validator. It expects one VCALENDAR, properties before child components and at most 16 levels below the calendar. It does not enforce required fields, cardinalities or all component-specific rules. Reading and writing preserve unknown properties, recurrence rules and timezone definitions without evaluating them. No RFC 6868 caret decoding or attachment decoding.

`parse`, `write`, `text`, `date_time` and `occurrences` fail with `icalendar.Error` (`line` and `reason`). The line number is the start of the logical line, counted from 1, or 0 outside the parser. `write` refuses raw newlines, other forbidden controls, quotes in parameter values and names that would change the structure.

## How it was tested

- Python 3.12 with `icalendar` 7.3.3 generated 1,000 calendars (seed 5545) with 1,999 events, including Unicode, escaped punctuation, quoted names and all four start-time forms. UID, summary, start, attendee CN and an extension value matched in Blood and Python, including after Python read Blood's output. Each output was stable on a second read/write, with UTF-8 lines of at most 75 bytes.
- Both readers rejected seven malformed examples; only Blood rejected an eighth with invalid UTF-8. Separately, truncating, inserting bytes or flipping a bit in each generated file gave 780 errors and 220 successful round trips in Blood, with no traps.
- Recurrence: 1,000 generated schedules (250 per frequency, seed 554521) matched Python `dateutil.rrule`/`rruleset` 4.0.0, including 21,438 starts in order and 151 empty results. Another 1,000 rule mutations produced 927 errors and 73 successful results with no traps; these mutations checked robustness, not equivalence.
- Separately, `BYDAY=1MO,WE` mixes ordinal and plain weekdays, which the Python comparison set did not mix. For January 2024, Blood and `ical.js` 2.2.1 returned the first Monday and all five Wednesdays; `dateutil` returned none. Tests also cover RFC 5545 week starts and invalid month days using floating or all-day dates.

Large files, performance and calendar applications were not tested.
