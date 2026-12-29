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

- 大小端读取委托 `@NoGC` `core.bits.ReadU{16,32,64}{LE,BE}`；写入在 `CheckWriteBounds` 校验后使用 `fixed(buf)` + `core.bits.WriteU*` 零边界开销原语（逐处附 `// SAFETY:` 契约注释）。
- 相等与查找直接使用 `Slice[U8]` 值比较与 `std.bytes` `mem.Equal` 扫描。
- 变长解码在 `List[U8]` 上零拷贝委托 `buf.AsSlice()`；编码器通过栈 `Array[U8, N]` 一次性 `AppendSlice` 批量写入。

## 测试与基准

```bash
lin fmt --check .
lin check --deny-warnings .
lin check --bare .
lin test --no-cache -v .
lin bench . --samples 5 --time 200ms
```

## 许可证

Apache-2.0，详见 [LICENSE](LICENSE)。
