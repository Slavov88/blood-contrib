# icalendar

Reads and writes UTF-8 iCalendar files ([RFC 5545](https://www.rfc-editor.org/rfc/rfc5545)). No file access or timezone database needed.

Maintainer: @Slavov88

```blood
let src = "BEGIN:VCALENDAR\nVERSION:2.0\nPRODID:-//Example//EN\nBEGIN:VEVENT\nUID:1@example.org\nDTSTAMP:20240501T090000Z\nDTSTART;VALUE=DATE:20240502\nSUMMARY:Market\\, east gate\nEND:VEVENT\nEND:VCALENDAR\n"
let cal = icalendar.parse(src)?
for event in icalendar.events(cal) {
    if event.get("SUMMARY") is .Some(p) { assert p.text()? == "Market, east gate" }
}
let output = icalendar.write(cal)?
```

`parse(bytes)` accepts a string or byte slice. It removes one space or tab after a folded newline **before** checking UTF-8. LF and CRLF, a leading UTF-8 BOM and a missing final newline are accepted. `write(cal)` uses CRLF, folding at or before 75 bytes without splitting a character. Names become uppercase; parameter quoting and line breaks may change.

- `Calendar.properties` and `Calendar.components` keep file order. Each `Component` has a `name`, `properties` and `children` (e.g. alarms). `events(cal)` returns **copies** of top-level VEVENTs. To edit, change `cal.components` directly.
- `component.get(name)` and `property.parameter(name)` return the first match, ignoring ASCII case. For repeated properties or parameter lists, use `properties` and `property.params` (each parameter has `name` and `values`).
- `property.value` is the unfolded, still encoded value. Use `property.text()` and `icalendar.escape(text)` for a single TEXT field such as SUMMARY, not a URI or a list. Escaping normalizes newlines to `\n`.
- `property.date_time()` reads an event start or end as `Date(date)` for `VALUE=DATE`, `Floating(date, clock)`, `Utc(date, clock)` or `Zoned(date, clock, tzid)`. Dates are `std.time.Date`; clocks are `HHMMSS` strings.

## Limits

This is a content-line reader and writer, not a full calendar validator. It expects one VCALENDAR, properties before child components and at most 16 levels below the calendar. It does not enforce required fields, cardinalities or all component-specific rules. Values are interpreted only when you call `text` or `date_time`. Unknown properties, recurrence rules and timezone definitions are kept, not evaluated. No recurrence expansion, timezone conversion, RFC 6868 caret decoding or attachment decoding.

`parse`, `write`, `text` and `date_time` fail with `icalendar.Error` (`line` and `reason`). The line number is the start of the logical line, counted from 1, or 0 outside the parser. `write` refuses raw newlines, other forbidden controls, quotes in parameter values and names that would change the structure.

## How it was tested

- Python 3.12 with `icalendar` 7.3.3 generated 1,000 calendars (seed 5545) with 1,999 events, including Unicode, escaped punctuation, quoted names and all four start-time forms. UID, summary, start, attendee CN and an extension value matched in Blood and Python, including after Python read Blood's output. Each output was stable on a second read/write, with UTF-8 lines of at most 75 bytes.
- Both readers rejected seven malformed examples; only Blood rejected an eighth with invalid UTF-8. Separately, truncating, inserting bytes or flipping a bit in each generated file gave 780 errors and 220 successful round trips in Blood, with no traps.

Large files, performance and calendar applications were not tested.
