# csv

English | [简体中文](README.zh-CN.md)

Pure-Lin RFC 4180 CSV and TSV parser, serializer, and header-mapped record codec for the [Lin](https://github.com/linlang-dev/lin) programming language (`>=0.22.0`).

## Features

- **Full RFC 4180 state-machine parser (`Parse` / `ParseWith`)**: supports double-quoted fields, escaped `""`, embedded delimiters, multiline `\n` and `\r\n` values inside quotes, UTF-8 BOM stripping, blank-line skipping, and strict field-count consistency checks.
- **Configurable dialects (`CsvDialect` & `Options`)**: custom single-byte ASCII `delimiter` (`,`, `\t` TSV, `;`, `|`), custom `quote` and `escape` (doubled-quote or backslash), `comment` lines, `useCrLf` line endings, `trimLeadingSpace`, `trimFields`, `lazyQuotes`, `allowVariableFields`, and hard bounds (`maxFieldsPerRow`, `maxFieldBytes`), with presets `CsvDialect.Default()`, `CsvDialect.Rfc4180()`, `CsvDialect.Tsv()`, and `CsvDialect.Semicolon()`.
- **Streaming `Reader` & `Writer`**: pull-based `Reader` with low-allocation `NextInto(buf)` row reuse (`0 B/op`, `0 allocs/op` on reused buffers), `Next`, `ReadHeader`, `NextRow`, `ReadAll`, and buffered `Writer` with `WriteHeader`, `WriteRow`, `WriteRows`, `WriteTypedRow`, and chunked `Flush()`.
- **Typed header-aware `Row` helpers**: shared `HeaderIndex` + `Row` with strict overflow-safe `GetString`, `GetStringOr`, `GetI64`, `GetF64`, and `GetBool` (plus 0-based `*At` index variants).
- **Structured errors (`CsvError` / `CsvErrorKind`)**: typed error results (`InvalidConfig`, `InvalidInput`, `Parse`) implementing `Eq` and `ToString` across all fallible APIs.
- **Header-mapped record codec (`RecordTable`)**: `ParseRecords`, `ParseRecordsWith`, `FormatRecords`, and `FormatRecordsWith` for ergonomic `Map[String, String]` row dictionaries with duplicate-header validation.

## Installation

```toml
[dependencies]
"lin-community/csv" = "0.2.1"
```

```bash
lin fetch
```

## Usage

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

## License

Apache-2.0
