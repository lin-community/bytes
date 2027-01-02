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
"lin-community/bytes" = "0.3.11"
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

## Performance Notes & Benchmarks

- **Zero-`unsafe` `@NoGC @Inline` endian & varint cores**: `src/endian.lin` and `src/varint.lin` contain `0 unsafe` blocks, eliminating per-call GC `fixed` pinning overhead while keeping single-bounds-checked tight loops and `AppendSlice` batching.
- **64-byte (`4 x U8x16`) NEON/SIMD kernels**: `EqualBytes`, `FindByte` / `IndexByte`, `FindBytesSlice`, `AsciiLower` / `AsciiUpper` / `AsciiLowerBytes`, and `AsciiEqualFold` / `AsciiEqualFoldBytes` process 64 bytes per iteration with a single vector mask check per 64-byte block (with `// SAFETY:` annotations on every `unsafe` block).

Measured with `lin bench --opt speed --samples 5 --time 300ms .` on `Lin 0.22.0-rc.1` (`aarch64-macos`, Apple Silicon), comparing `0.3.7` vs `0.3.8`:

| Benchmark | `0.3.7` Median | `0.3.8` Median | Speedup |
| --- | ---: | ---: | ---: |
| `BenchEqualBytes64KB` | `3.1 us` (`19.79 GB/s`) | **`1.2 us`** (`49.57 GB/s`) | **2.58x** |
| `BenchAsciiLowerNoop1KB` | `122.5 ns` (`7.78 GB/s`) | **`57.4 ns`** (`16.60 GB/s`) | **2.13x** |
| `BenchEqualBytes1KB` | `53.8 ns` (`17.73 GB/s`) | **`25.4 ns`** (`37.53 GB/s`) | **2.12x** |
| `BenchAsciiEqualFold1KB` | `101.3 ns` (`9.41 GB/s`) | **`56.0 ns`** (`17.03 GB/s`) | **1.81x** |
| `BenchFindByte64KB` | `2.7 us` (`22.74 GB/s`) | **`1.5 us`** (`41.79 GB/s`) | **1.80x** |
| `BenchEndianReadWrite1KB` | `2.9 us` (`342.3 MB/s`) | **`1.7 us`** (`562.9 MB/s`) | **1.71x** |
| `BenchAsciiEqualFold` | `29.2 ns` (`1.34 GB/s`) | **`21.2 ns`** (`1.85 GB/s`) | **1.38x** |
| `BenchAsciiLower1KB` | `455.0 ns` (`2.10 GB/s`) | **`397.9 ns`** (`2.40 GB/s`) | **1.14x** |
| `BenchFindBytes64KB` | `5.4 us` (`11.22 GB/s`) | **`4.9 us`** (`12.53 GB/s`) | **1.10x** |
| `BenchVarintEncodeDecode256` | `11.9 us` | **`11.2 us`** | **1.06x** |
| `BenchAsciiLowerBytes1KB` | `278.0 ns` (`3.43 GB/s`) | **`265.1 ns`** (`3.60 GB/s`) | **1.05x** |

## Testing & Benchmarks

```bash
lin fmt --check .
lin check --deny-warnings --include-tests .
lin check --bare --deny-warnings .
lin test --no-cache -v .
lin test --no-cache --opt speed -v .
lin test --no-cache --race -v .
lin test --no-cache --ubsan -v .
lin bench --opt speed --samples 5 --time 200ms .
```

## License

Apache-2.0. See [LICENSE](LICENSE).
