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
"lin-community/csv" = "0.2.5"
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

使用官方 `Lin 0.22.0`（`--opt speed`，`aarch64-macos`，`v0.2.5`）实测：

```bash
lin bench --opt speed --time 100ms --samples 3 .
```

| 基准 | Median | Throughput | B/op | allocs/op |
|---|---:|---:|---:|---:|
| `BenchCsvStreamNextInto1k` | `222.3 us` | `140.3 MB/s` | `0 B` | `0` |
| `BenchCsvFormat1kPlain` | `167.1 us` | `186.6 MB/s` | `160.0 KB` | `4` |
| `BenchCsvStreamWrite1k` | `183.7 us` | `169.8 MB/s` | `127.8 KB` | `4` |
| `BenchCsvParse1kPlain` | `408.7 us` | `76.3 MB/s` | `142.6 KB` | `2027` |
| `BenchCsvParse1kQuoted` | `756.2 us` | `68.0 MB/s` | `136.7 KB` | `3069` |
| `format_512_rows` | `109.9 us` | `243.6 MB/s` | `91.5 KB` | `4` |

## 许可证

Apache-2.0
