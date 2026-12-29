# csv

[English](README.md) | 简体中文

面向 [Lin](https://github.com/linlang-dev/lin) 编程语言（`>=0.22.0`）的纯 Lin RFC 4180 CSV 与 TSV 解析器、序列化器及表头映射记录编解码器。

## 功能特性

- **完整 RFC 4180 状态机解析器（`Parse` / `ParseWith`）**：支持双引号字段、转义 `""`、内嵌分隔符、引号内多行 `\n` 与 `\r\n` 内容、UTF-8 BOM 剥离、空行跳过以及严格的字段数一致性校验。
- **可配置方言（`CsvDialect` / `Options`）**：支持自定义单字节 ASCII `delimiter`（`,`、`\t`、`;`、`|`）、`quote`、`escape`（双引号或反斜杠转义）、`comment` 注释行、`useCrLf` 换行、`trimLeadingSpace`、`trimFields`、`lazyQuotes`、`allowVariableFields` 及安全上限（`maxFieldsPerRow`、`maxFieldBytes`），内置 `Default`/`Rfc4180`/`Tsv`/`Semicolon` 预设。
- **低分配流式 `Reader` / `Writer`**：拉取式 `Reader` 支持复用缓冲的 `NextInto(buf)`（热循环 `0 B/op`）、`Next`、`ReadHeader`、`NextRow`、`ReadAll`；`Writer` 支持 `WriteHeader`、`WriteRow`、`WriteTypedRow` 与分段 `Flush()`。
- **表头强类型 `Row` 辅助**：基于共享 `HeaderIndex` 的 `Row` 提供严格溢出检查的 `GetString`、`GetStringOr`、`GetI64`、`GetF64`、`GetBool`（及按索引的 `*At` 变体）。
- **结构化错误（`CsvError` / `CsvErrorKind`）**：所有可能失败的 API 均返回实现 `Eq` 与 `ToString` 的类型化错误（`InvalidConfig`、`InvalidInput`、`Parse`）。
- **表头映射记录编解码器（`RecordTable`）**：`ParseRecords`、`ParseRecordsWith`、`FormatRecords` 与 `FormatRecordsWith` 提供便捷的 `Map[String, String]` 行字典接口并校验重复表头。

## 安装

在 `lin.toml` 中添加依赖：

```toml
[dependencies]
"lin-community/csv" = "0.2.1"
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

## 许可证

Apache-2.0
