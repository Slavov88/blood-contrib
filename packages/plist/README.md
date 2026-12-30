# plist

Reads and writes Apple property lists, such as `Info.plist`, in XML and binary (`bplist00`) formats. Both codecs work in memory without file or network access.

Maintainer: @Slavov88

```blood
let src = "<plist version='1.0'><dict><key>CFBundleName</key><string>Maps &amp; Trails</string></dict></plist>"
let info = plist.parse(src)?
let bytes = plist.write_binary(info)?
let back = plist.parse_binary(bytes)?
assert back.get("CFBundleName") is .Some(.String("Maps & Trails"))
let output = plist.write(back)?
assert output.contains("<string>Maps &amp; Trails</string>")
```

- XML: `parse(bytes) -> Value` accepts a string or UTF-8 bytes containing one `<plist>` with a single value. `write(value) -> str` emits compact UTF-8 XML with the Apple plist 1.0 header.
- Binary: `parse_binary(bytes) -> Value` reads `bplist00`. `write_binary(value) -> Vec<u8>` emits `bplist00`. Choose the format explicitly; `parse` still only accepts XML.
- All four functions can fail with `plist.Error` (`reason` and a zero-based byte `offset`, 0 when writing).
- `Value` is `String(str)`, `Integer(i64)`, `Real(f64)`, `Bool(bool)`, `Date(str)`, `Data(Vec<u8>)`, `Array(Vec<Value>)` or `Dict(Vec<Entry>)`. Each `Entry` has a `key` and a `value`. `value.get(key)` returns a copy, or `None` if the key is missing or the value isn't a dictionary.
- Keys are case-sensitive and stay in file order. Duplicate keys are errors. Data is raw bytes in binary, padded base64 in XML (whitespace inside `<data>` is ignored). Dates are whole UTC seconds, `YYYY-MM-DDTHH:MM:SSZ`.

## Limits

Both formats: 16 MiB per input or output, 32 nested containers, signed `i64` integers, finite reals and years 0001 through 9999. No OpenStep, fractional seconds or timezone offsets.

Binary: ASCII and UTF-16BE strings, 1/2/4/8-byte integers, offsets and references, and 32/64-bit reals (written as 64-bit). No nulls, UIDs, sets or keyed-archive decoding. The reader rejects overlapping, unreachable or cyclic objects. Gaps between objects must be `0x0f` fill bytes.

Shared objects become independent values; the writer does not deduplicate. The binary object table and expanded tree are each limited to 262,144 objects including keys. Expanded scalar payloads are limited to 16 MiB in their binary encoding. A document with shared objects can grow when rewritten and exceed the output limit.

XML: version may be omitted or `1.0`. The reader uses Blood's `xml` scanner and skips comments and processing instructions. No external entities are loaded. Internal DTD subsets are rejected. This is not a general XML or DTD validator. Formatting, comments and CDATA boundaries are not preserved. `write` rejects strings containing characters forbidden in XML, even if they came from a valid binary plist.

## How it was tested

XML:

- Python 3.12 `plistlib` wrote 1,000 generated XML documents (seed 20261229) containing 3,726 values across all eight types. Blood read and rewrote them, then Python read them again. All matched, comparing types, dictionary order, data bytes and the exact bits of finite reals. A second read/write in Blood also produced identical XML.
- Both readers rejected eight malformed documents. Blood also rejected three cases accepted by `plistlib`: a duplicate key, invalid base64 (`%%%`) and multiple root values.
- A separate truncation, bit flip or byte insertion per file returned 844 errors and 156 successful round trips without traps. Python could read all 156 outputs.

Binary:

- Python 3.12 `plistlib` and Blood round-tripped 1,000 generated binary documents (seed 20261230, 3,819 values). Binary-to-XML and XML-to-binary conversions also matched by type, key order, data and finite real bits. Of 1,000 separate mutations, 766 returned errors and 234 matched Python's reading of the changed input. No traps observed.
- `plistutil` from libplist 2.3.0 and Blood exchanged 100 generated documents in both directions. Separate tests exercised shared references, cycles, malformed lengths and offsets, the depth and expansion limits, a 16 MiB document and one byte over.

The README example was tested. No macOS `plutil`, performance or application interoperability testing.
