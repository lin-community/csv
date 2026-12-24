# csv

面向 [Lin](https://github.com/linlang-dev/lin) 编程语言的纯 Lin RFC 4180 CSV 与 TSV 解析器、序列化器及表头映射记录编解码器。

## 功能特性

- **完整 RFC 4180 状态机解析器（`Parse` / `ParseWith`）**：支持双引号字段、转义 `""`、内嵌分隔符、引号内多行 `\n` 与 `\r\n` 内容、UTF-8 BOM 剥离、空行跳过以及严格的字段数一致性校验。
- **可配置方言（`Options`）**：自定义单字节 ASCII 分隔符（`\t` TSV、`;`、`|`）、`useCrLf` 换行符、`trimLeadingSpace`、`allowVariableFields` 以及可选的 `#` 注释行跳过。
- **结构化错误（`CsvError` / `CsvErrorKind`）**：所有可能失败的 API 均返回实现 `Eq` 与 `ToString` 的类型化错误（`InvalidConfig`、`InvalidInput`、`Parse`）。
- **精确诊断信息**：提供从 1 开始的行号与列号报错，涵盖未闭合引号字段、孤立引号、闭合引号后多余字符及字段数不匹配。
- **表头映射记录编解码器（`RecordTable`）**：`ParseRecords`、`ParseRecordsWith`、`FormatRecords` 与 `FormatRecordsWith` 提供便捷的 `Map[String, String]` 行字典接口并校验重复表头。
- **安全序列化器（`Format` / `FormatWith`）**：自动对包含分隔符、`"`、`\r`、`\n`、首尾空白或前导注释标记的字段加引号并转义，并拒绝非法分隔符。

## 安装

使用 Lin 包管理器添加依赖并拉取：

```bash
lin add lin-community/csv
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
