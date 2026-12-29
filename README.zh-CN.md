# csv

[English](README.md) | 简体中文

面向 [Lin](https://github.com/linlang-dev/lin) 编程语言（`>=0.22.0`）的纯 Lin RFC 4180 CSV 与 TSV 解析器、序列化器及表头映射记录编解码器。

## 功能特性

- **完整 RFC 4180 状态机解析器（`Parse` / `ParseWith`）**：支持双引号字段、转义 `""`、内嵌分隔符、引号内多行 `\n` 与 `\r\n` 内容、UTF-8 BOM 剥离、空行跳过以及严格的字段数一致性校验。
- **可配置方言（`CsvDialect` / `Options`）**：支持自定义单字节 ASCII `delimiter`（`,`、`\t`、`;`、`|`）、`quote`、`escape`（双引号或反斜杠转义）、`comment` 注释行、`useCrLf` 换行、`trimLeadingSpace`、`trimFields`、`lazyQuotes`、`allowVariableFields` 及安全上限（`maxFieldsPerRow`、`maxFieldBytes`），内置 `Default`/`Rfc4180`/`Tsv`/`Semicolon` 预设。
- **低分配 SIMD 流式 `Reader` / `ByteReader` / `Writer`**：拉取式 `Reader` 支持 `core.simd.U8x16` 加速与复用缓冲的 `NextInto(buf)` / `ReadRowInto(buf)`（热循环 `0 B/op`）、零分配 `Slice[U8]` 流式 `ByteReader`、`Next`、`ReadHeader`、`NextRow`、`ReadAll`；`Writer` 支持 `WriteHeader`、`WriteRow`、`WriteRowBytes`、`WriteTypedRow`、`Bytes()`、`Flush()` 与 `FlushInto(dst)`（以及批量 `FormatInto`）。
- **表头强类型 `Row` 辅助**：基于共享 `HeaderIndex` 的 `Row` 提供严格溢出检查的 `GetString`、`GetStringOr`、`GetI64`、`GetF64`、`GetBool`（及按索引的 `*At` 变体）。
- **结构化错误（`CsvError` / `CsvErrorKind`）**：所有可能失败的 API 均返回实现 `Eq` 与 `ToString` 的类型化错误（`InvalidConfig`、`InvalidInput`、`Parse`）。
- **表头映射记录编解码器（`RecordTable`）**：`ParseRecords`、`ParseRecordsWith`、`FormatRecords` 与 `FormatRecordsWith` 提供便捷的 `Map[String, String]` 行字典接口并校验重复表头。

## 安装

在 `lin.toml` 中添加依赖：

```toml
[dependencies]
"lin-community/csv" = "0.2.3"
```

```bash
lin fetch
```

## 使用示例

```lin
import csv

pub fun Main() -> I64 {
	let raw = "id,name,bio\n1,Alice,\"Builds \"\"Lin\"\" tools,\nand libraries\"\n2,Bob,Minimalist\n"
	let table = match csv.ParseRecords(raw) {
		.Ok(t) => t
		.Err(_) => return 1
	}

	Println(table.Get(0, "name"))
	// Alice

	let tsv = match csv.FormatRecordsWith(table.headers, table.rows, csv.Options.Tsv()) {
		.Ok(s) => s
		.Err(_) => return 1
	}
	Println(tsv)
	0
}
```

## 性能基准（Performance Benchmarks）

使用官方 `Lin 0.22.0-rc.1`（`--opt speed`）在 Apple M6（`aarch64-macos`）实测：

```bash
lin bench --opt speed . --samples 5 --time 200ms
```

| 基准 | `0.2.2` 基线 | `0.2.3` SIMD + `@NoGC` | 加速比 | allocs/op |
|---|---:|---:|---:|---:|
| `BenchCsvStreamNextInto1k` | 269.9 µs (115.6 MB/s) | **183.7 µs (169.8 MB/s)** | **1.47×** | **0** |
| `BenchCsvFormat1kPlain` | 246.6 µs (126.5 MB/s) | **111.7 µs (279.2 MB/s)** | **2.21×** | 4 |
| `BenchCsvStreamWrite1k` | 307.2 µs (101.5 MB/s) | **157.7 µs (197.8 MB/s)** | **1.95×** | 4 |
| `format_512_rows` | 185.8 µs (144.1 MB/s) | **85.1 µs (314.7 MB/s)** | **2.18×** | 4 |

1 MiB 混合引号/非引号 CSV 吞吐对比（Apple M6，`Lin 0.22.0-rc.1 --opt speed` vs `Go 1.27.5` / `Python 3.15.2`）：

| 1 MiB 混合 CSV 负载 | Lin `0.2.2` | Lin `0.2.3` | Python `3.15` (`csv`) | Go `1.27.5` (`encoding/csv`) |
|---|---:|---:|---:|---:|
| 流式读取（`Reader.NextInto`） | 8.51 ms (117.4 MB/s) | **4.95 ms (201.6 MB/s, 1.72×)** | 4.07 ms (245.6 MB/s) | 0.83 ms (1,199.3 MB/s) |
| 零分配切片流（`ByteReader.ReadRowInto`） | — | **4.83 ms (206.7 MB/s)** | — | — |
| 序列化（`FormatInto`） | 4.51 ms (221.6 MB/s) | **2.09 ms (477.5 MB/s, 2.16×)** | 5.51 ms (181.5 MB/s) | 1.01 ms (991.4 MB/s) |

## 许可证

Apache-2.0
