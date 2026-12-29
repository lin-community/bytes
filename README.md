# bytes

English | [简体中文](README.zh-CN.md)

Pure-Lin (`[pure]`), zero-dependency binary encoding, hexadecimal, byte-slice, and ASCII utilities shared across Lin community packages.

## Features

- **100% Pure Lin**: Zero external dependencies, zero `std.ffi` / `@Extern` / `@Link`.
- **Bounds-Checked Endianness I/O**:
  - `ReadU16Be` / `ReadU16Le`, `ReadU32Be` / `ReadU32Le`, `ReadU64Be` / `ReadU64Le`
  - `WriteU16Be` / `WriteU16Le`, `WriteU32Be` / `WriteU32Le`, `WriteU64Be` / `WriteU64Le`
  - `AppendU16Be` / `AppendU16Le`, `AppendU32Be` / `AppendU32Le`, `AppendU64Be` / `AppendU64Le`
- **Hex Encoding & Decoding (RFC 4648)**:
  - `HexEncode`, `HexEncodeUpper`, `HexEncodeSlice`, `HexEncodeUpperSlice`, `HexDecode`, `HexDecodeInto`
  - `BytesToHex` / `HexToBytes` (convenience aliases), `HexNibble(b: U8) -> ?I64`
- **Byte Slice & Buffer Utilities**:
  - `AppendSlice`, `AppendList`, `AppendRange` (bounds-checked), `AppendString`, `CopyInto`, `CopyIntoSlice`
  - `CloneBytes`, `SliceBytes` / `ToStringBytesRange` (clamped ranges, raw-byte preserving)
  - `EqualBytes`, `HasPrefixBytes`, `HasSuffixBytes`, `FindByte`, `FindBytes`, `FindBytesFrom`, `FindBytesSlice`
  - `ToStringBytes`, `FromStringBytes`
- **Strict RFC 3629 UTF-8 Validation & BOM Helpers**:
  - `IsValidUtf8(data)`, `IsValidUtf8Range(data, start, endExclusive)` (checked range), `IsValidUtf8String(s)`
  - Rejects overlongs, UTF-16 surrogates, values above `U+10FFFF`, broken continuations, and truncation; accepts NUL
  - `UTF8_BOM_LEN`, `HasUtf8Bom(s)`, `TrimUtf8BomPrefix(s)`
- **ZigZag Signed/Unsigned Mapping (32/64-bit)**:
  - `ZigZagEncode32` / `ZigZagDecode32`, `ZigZagEncode64` / `ZigZagDecode64` (overflow-safe at `I32.MIN` / `I64.MIN`)
- **LEB128 / ZigZag / SLEB128 Varints**: ULEB128 32/64, protobuf-compatible ZigZag varints 32/64, and signed LEB128 (`I64`) with `List[U8]` and `Slice[U8]` decoders.
- **Zero-Allocation ASCII Folding**:
  - `AsciiLower`, `AsciiUpper`, `AsciiEqualFold`, `AsciiLowerBytes`, `AsciiEqualFoldBytes`

## Semantics Notes

- `SliceBytes(data, start, endExclusive)` and `ToStringBytesRange(data, start, endExclusive)` use **clamped** bounds (`start` clamped to `0..=len`, `endExclusive` clamped to `start..=len`) and never trap; use `AppendRange` when strict bounds errors are required.
- `IsValidUtf8Range` uses **checked** bounds: `start < 0`, `endExclusive < start`, or `endExclusive > data.Len()` returns `false`.
- `EqualBytes` is **not** constant-time; do not use it for MAC/tag verification.

## Varint

| API | Description |
| :--- | :--- |
| `MAX_VARINT_LEN32`, `MAX_VARINT_LEN64` | Maximum encoded lengths (5 / 10 bytes) |
| `UvarintLen64(v)`, `UvarintLen32(v)` | Byte length of the shortest ULEB128 encoding |
| `AppendUvarint64(dst, v)`, `AppendUvarint32(dst, v)` | Append shortest-form ULEB128 encoding |
| `AppendVarint64(dst, v)`, `AppendVarint32(dst, v)` | Append ZigZag + ULEB128 (protobuf `sint64`/`sint32` compatible) |
| `AppendSleb128(dst, v)` | Append signed LEB128 `I64` (DWARF/wasm compatible) |
| `ReadUvarint64(buf, offset)`, `ReadUvarint32(...)` | Decode from `List[U8]` into `DecodedU64` / `DecodedU32` (`value`, `next`) |
| `ReadVarint64`, `ReadVarint32` | Decode ZigZag varint into `DecodedI64` / `DecodedI32` |
| `ReadSleb128` | Decode SLEB128 into `DecodedI64` |
| `ReadUvarint64Slice`, `ReadUvarint32Slice`, `ReadVarint64Slice`, `ReadVarint32Slice`, `ReadSleb128Slice` | Same decoders over a read-only `Slice[U8]` |

Encoders always emit the shortest form. Decoders accept **non-minimal** encodings (e.g. `80 00` decodes to `0` with `next = offset + 2`), matching Protocol Buffers and the DWARF/wasm LEB128 decoders. Errors reuse `BytesError`: `OutOfBounds` for an invalid offset or truncated input, and `InvalidLength` for overflow or an invalid 10th SLEB128 byte.

```lin
import bytes

pub fun Main() {
	let buf: List[U8] = []
	bytes.AppendUvarint64(buf, 300 as U64)
	bytes.AppendVarint64(buf, -2 as I64)
	Println(bytes.HexEncode(buf)) // ac0203
	if let .Ok(v) = bytes.ReadUvarint64(buf, 0) {
		Println(I64ToString(v.next)) // 2
	}
}
```

## Installation

```toml
[dependencies]
"lin-community/bytes" = "None0.3.6"
```

```bash
lin fetch
```

Requires Lin `>=0.22.0`.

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

- **Native 0.20 primitives**: endian reads delegate to `@NoGC` `core.bits.ReadU{16,32,64}{LE,BE}`; writes use bounded `core.bits.WriteU*` on raw pointers. `AppendU*` encodes into a stack `Array[U8, N]` and appends the whole width with one `List.AppendSlice`.
- **Zero-copy equality & search**: `EqualBytes`, `HasPrefixBytes`, and `HasSuffixBytes` use native `Slice[U8]` value equality (`a == b` / `lin_str_eq`); `FindBytes`, `FindBytesFrom`, and `FindBytesSlice` delegate to the `std.bytes` `Slice[U8].IndexOf` fixed-pointer `mem.Equal` scan.
- **Varint decoding**: `List[U8]` decoders delegate to the shared `Slice[U8]` decoders via `buf.AsSlice()` with no copy; encoders batch their stack scratch buffer into the destination with `AppendSlice`.
- `AppendSlice` / `AppendList` / `AppendRange` / `AppendString` use `Reserve` / `AppendSlice` / `AppendAll` bulk operations.

## Testing & Benchmarks

```bash
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache .
lin bench . --samples 5 --time 200ms
```

## License

Apache-2.0. See [LICENSE](LICENSE).
