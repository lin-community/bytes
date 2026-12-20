# bytes

Pure-Lin (`[pure]`), zero-dependency binary encoding, hexadecimal, byte-slice, and ASCII utilities shared across Lin community packages.

## Features

- **100% Pure Lin**: Zero external dependencies, zero `std.ffi` / `@Extern` / `@Link`.
- **Bounds-Checked Endianness I/O**:
  - `ReadU16Be` / `ReadU16Le`, `ReadU32Be` / `ReadU32Le`, `ReadU64Be` / `ReadU64Le`
  - `WriteU16Be` / `WriteU16Le`, `WriteU32Be` / `WriteU32Le`, `WriteU64Be` / `WriteU64Le`
  - `AppendU16Be` / `AppendU16Le`, `AppendU32Be` / `AppendU32Le`, `AppendU64Be` / `AppendU64Le`
- **Hex Encoding & Decoding (RFC 4648)**:
  - `HexEncode`, `HexEncodeUpper`, `HexDecode`, `HexDecodeInto`
- **Byte Slice & Buffer Utilities**:
  - `AppendSlice`, `AppendList`, `AppendRange`, `AppendString`, `CopyInto`, `CopyIntoSlice`
  - `EqualBytes`, `HasPrefixBytes`, `HasSuffixBytes`, `FindByte`, `FindBytes`, `FindBytesFrom`, `FindBytesSlice`
  - `ToStringBytes`, `FromStringBytes`
- **Zero-Allocation ASCII Folding**:
  - `AsciiLower`, `AsciiUpper`, `AsciiEqualFold`, `AsciiLowerBytes`, `AsciiEqualFoldBytes`

## Quick Start

```lin
import bytes

pub fun Main() {
	let buf: List[U8] = []
	bytes.AppendU32Be(buf, 0x12345678 as U32)
	bytes.AppendString(buf, "hello")

	if let .Ok(v) = bytes.ReadU32Be(buf, 0) {
		Println(bytes.HexEncode(buf) + " (" + v.ToString() + ")")
	}
}
```

## Performance Notes

- `AppendSlice` / `AppendList` / `AppendRange` / `AppendString` and the fixed-width `AppendU*` helpers currently append one byte at a time (`List.Push`). This is required by the current `std.prelude.List[T]` API, which has no reserve/preallocation or bulk-append method; it is tracked in the workspace `LIN_ISSUES.md` (`ISSUE-019`).
- Public APIs and byte contents are exact; once std exposes preallocation/bulk copy, these helpers can switch internally without breaking callers.

## Testing & Benchmarks

```bash
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache .
lin bench .
```

## License

Apache-2.0. See [LICENSE](LICENSE).
