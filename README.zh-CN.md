# bytes

[English](README.md) | 简体中文

纯 Lin（`[pure]`）、零依赖的二进制编解码、十六进制、字节切片、ASCII、UTF-8 与 ZigZag 工具库，为 Lin 社区包提供统一底层原语。

## 特性

- **100% 纯 Lin**：零外部依赖，零 `std.ffi` / `@Extern` / `@Link`。
- **边界校验大小端读写**：
  - `ReadU16Be` / `ReadU16Le`、`ReadU32Be` / `ReadU32Le`、`ReadU64Be` / `ReadU64Le`
  - `WriteU16Be` / `WriteU16Le`、`WriteU32Be` / `WriteU32Le`、`WriteU64Be` / `WriteU64Le`
  - `AppendU16Be` / `AppendU16Le`、`AppendU32Be` / `AppendU32Le`、`AppendU64Be` / `AppendU64Le`
- **Hex 编解码（RFC 4648）**：
  - `HexEncode`、`HexEncodeUpper`、`HexEncodeSlice`、`HexEncodeUpperSlice`、`HexDecode`、`HexDecodeInto`
  - `BytesToHex` / `HexToBytes` 便捷别名、`HexNibble(b: U8) -> ?I64`
- **字节切片与缓冲工具**：
  - `AppendSlice`、`AppendList`、`AppendRange`（带边界校验）、`AppendString`、`CopyInto`、`CopyIntoSlice`
  - `CloneBytes`、`SliceBytes` / `ToStringBytesRange`（夹紧范围，保留原始字节）
  - `EqualBytes`、`HasPrefixBytes`、`HasSuffixBytes`、`FindByte`、`FindBytes`、`FindBytesFrom`、`FindBytesSlice`
  - `ToStringBytes`、`FromStringBytes`
- **严格 RFC 3629 UTF-8 校验与 BOM 助手**：
  - `IsValidUtf8`、`IsValidUtf8Range`（严格越界返回 `false`）、`IsValidUtf8String`
  - 拒绝过长编码、UTF-16 代理项、`> U+10FFFF`、断续字节与截断；允许 NUL
  - `UTF8_BOM_LEN`、`HasUtf8Bom`、`TrimUtf8BomPrefix`
- **ZigZag 与变长整数（LEB128 / ZigZag / SLEB128）**：
  - `ZigZagEncode32/64`、`ZigZagDecode32/64`（在 `I32.MIN` / `I64.MIN` 溢出安全）
  - `AppendUvarint32/64`、`AppendVarint32/64`、`AppendSleb128` 及 `List[U8]` / `Slice[U8]` 双版本解码
- **零分配 ASCII 大小写折叠**：
  - `AsciiLower`、`AsciiUpper`、`AsciiEqualFold`、`AsciiLowerBytes`、`AsciiEqualFoldBytes`

## 语义说明

- `SliceBytes` 与 `ToStringBytesRange` 对越界索引执行**夹紧**（不 panic）；需要严格越界错误请使用 `AppendRange`。
- `IsValidUtf8Range` 对 `start < 0`、`endExclusive < start`、`endExclusive > data.Len()` 返回 `false`。
- `EqualBytes` **不是**恒定时间比较，请勿用于 MAC / 签名校验。

## 安装

```bash
lin add lin-community/bytes
```

需要 Lin `>=0.22.0`。

## 快速上手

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

## 性能与安全说明

- **零 `unsafe` 大小端与 Varint 核**：`src/endian.lin` 与 `src/varint.lin` 全面实现 **`0 unsafe`** `@NoGC @Inline` 安全路径，消除逐次 `fixed` 钉扎开销并保留栈 `Array` + `AppendSlice` 批量写入。
- **64 字节（`4 x U8x16`）SIMD 核**：`EqualBytes`、`FindByte` / `IndexByte`、`FindBytesSlice`、`AsciiLower` / `AsciiUpper` / `AsciiLowerBytes`、`AsciiEqualFold` / `AsciiEqualFoldBytes` 每迭代处理 64 字节并仅执行 1 次向量掩码提取（所有 `unsafe` 均附 `// SAFETY:` 契约注释）。

在 `Lin 0.22.0-rc.1`（`aarch64-macos`，Apple Silicon）下执行 `lin bench --opt speed --samples 5 --time 300ms .` 实测（`0.3.7` vs `0.3.8`）：

| 基准测试 | `0.3.7` 中位数 | `0.3.8` 中位数 | 提速 |
| --- | ---: | ---: | ---: |
| `BenchEqualBytes64KB` | `3.1 us`（`19.79 GB/s`） | **`1.2 us`**（`49.57 GB/s`） | **2.58x** |
| `BenchAsciiLowerNoop1KB` | `122.5 ns`（`7.78 GB/s`） | **`57.4 ns`**（`16.60 GB/s`） | **2.13x** |
| `BenchEqualBytes1KB` | `53.8 ns`（`17.73 GB/s`） | **`25.4 ns`**（`37.53 GB/s`） | **2.12x** |
| `BenchAsciiEqualFold1KB` | `101.3 ns`（`9.41 GB/s`） | **`56.0 ns`**（`17.03 GB/s`） | **1.81x** |
| `BenchFindByte64KB` | `2.7 us`（`22.74 GB/s`） | **`1.5 us`**（`41.79 GB/s`） | **1.80x** |
| `BenchEndianReadWrite1KB` | `2.9 us`（`342.3 MB/s`） | **`1.7 us`**（`562.9 MB/s`） | **1.71x** |
| `BenchAsciiEqualFold` | `29.2 ns`（`1.34 GB/s`） | **`21.2 ns`**（`1.85 GB/s`） | **1.38x** |
| `BenchAsciiLower1KB` | `455.0 ns`（`2.10 GB/s`） | **`397.9 ns`**（`2.40 GB/s`） | **1.14x** |
| `BenchFindBytes64KB` | `5.4 us`（`11.22 GB/s`） | **`4.9 us`**（`12.53 GB/s`） | **1.10x** |
| `BenchVarintEncodeDecode256` | `11.9 us` | **`11.2 us`** | **1.06x** |
| `BenchAsciiLowerBytes1KB` | `278.0 ns`（`3.43 GB/s`） | **`265.1 ns`**（`3.60 GB/s`） | **1.05x** |

## 测试与基准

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

## 许可证

Apache-2.0，详见 [LICENSE](LICENSE)。
