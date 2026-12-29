# plist

Reads and writes Apple XML property lists, such as `Info.plist`. Uses Blood's `xml` scanner without file or network access.

Maintainer: @Slavov88

```blood
let src = "<plist version='1.0'><dict><key>CFBundleName</key><string>Maps &amp; Trails</string></dict></plist>"
let info = plist.parse(src)?
if info.get("CFBundleName") is .Some(.String(name)) { assert name == "Maps & Trails" }
let output = plist.write(info)?
```

- `parse(bytes) -> Value` accepts a string or UTF-8 bytes containing one `<plist>` with a single value. `write(value) -> str` emits compact UTF-8 XML with the Apple plist 1.0 header. Both can fail with `plist.Error` (`reason` and a zero-based byte `offset`, 0 when writing).
- `Value` is `String(str)`, `Integer(i64)`, `Real(f64)`, `Bool(bool)`, `Date(str)`, `Data(Vec<u8>)`, `Array(Vec<Value>)` or `Dict(Vec<Entry>)`. Each `Entry` has a `key` and a `value`. `value.get(key)` returns a copy, or `None` if the key is missing or the value isn't a dictionary.
- Keys are case-sensitive and stay in file order. Duplicate keys are errors. Data uses standard base64 with padding; XML whitespace is ignored inside `<data>`. Dates are UTC, `YYYY-MM-DDTHH:MM:SSZ`.

## Limits

XML only, up to 16 MiB per document and 32 nested containers. No binary or OpenStep plists, unsigned integers beyond `i64`, non-finite reals, fractional seconds or timezone offsets. Version may be omitted or `1.0`. No external entities are loaded. The reader skips comments and processing instructions and rejects internal DTD subsets. It is not a general XML or DTD validator. Formatting, comments and CDATA boundaries are not preserved.

## How it was tested

- Python 3.12 `plistlib` wrote 1,000 generated XML documents (seed 20261229) containing 3,726 values across all eight types. Blood read and rewrote them, then Python read them again. All matched, comparing types, dictionary order, data bytes and the exact bits of finite reals. A second read/write in Blood also produced identical XML.
- Both readers rejected eight malformed documents. Blood also rejected three cases accepted by `plistlib`: a duplicate key, invalid base64 (`%%%`) and multiple root values.
- A separate truncation, bit flip or byte insertion per file returned 844 errors and 156 successful round trips without traps. Python could read all 156 outputs.

The README example and the nesting limit were tested. macOS `plutil`, very large files and performance were not tested.
