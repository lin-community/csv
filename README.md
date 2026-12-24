# csv

Pure-Lin RFC 4180 CSV and TSV parser, serializer, and header-mapped record codec for the [Lin](https://github.com/linlang-dev/lin) programming language.

## Features

- **Full RFC 4180 state-machine parser (`Parse` / `ParseWith`)**: supports double-quoted fields, escaped `""`, embedded delimiters, multiline `\n` and `\r\n` values inside quotes, UTF-8 BOM stripping, blank-line skipping, and strict field-count consistency checks.
- **Configurable dialects (`Options`)**: custom single-byte ASCII delimiters (`\t` TSV, `;`, `|`), `useCrLf` line endings, `trimLeadingSpace`, `allowVariableFields`, and optional `#` comment-line skipping.
- **Structured errors (`CsvError` / `CsvErrorKind`)**: typed error results (`InvalidConfig`, `InvalidInput`, `Parse`) implementing `Eq` and `ToString` across all fallible APIs.
- **Precise diagnostics**: 1-based line and column error reporting for unclosed quoted fields, stray quotes, trailing characters after closing quotes, and mismatched field counts.
- **Header-mapped record codec (`RecordTable`)**: `ParseRecords`, `ParseRecordsWith`, `FormatRecords`, and `FormatRecordsWith` for ergonomic `Map[String, String]` row dictionaries with duplicate-header validation.
- **Safe serializer (`Format` / `FormatWith`)**: automatically quotes and escapes fields containing delimiters, `"`, `\r`, `\n`, leading/trailing whitespace, or leading comment markers while rejecting invalid delimiters.

## Installation

```toml
[dependencies]
"lin-community/csv" = "0.2.0"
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
