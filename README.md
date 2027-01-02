# csv

English | [简体中文](README.zh-CN.md)

Pure-Lin RFC 4180 CSV and TSV parser, serializer, and header-mapped record codec for the [Lin](https://github.com/linlang-dev/lin) programming language (`>=0.22.0`).

## Features

- **Full RFC 4180 state-machine parser (`Parse` / `ParseWith`)**: supports double-quoted fields, escaped `""`, embedded delimiters, multiline `\n` and `\r\n` values inside quotes, UTF-8 BOM stripping, blank-line skipping, and strict field-count consistency checks.
- **Configurable dialects (`CsvDialect` & `Options`)**: custom single-byte ASCII `delimiter` (`,`, `\t` TSV, `;`, `|`), custom `quote` and `escape` (doubled-quote or backslash), `comment` lines, `useCrLf` line endings, `trimLeadingSpace`, `trimFields`, `lazyQuotes`, `allowVariableFields`, and hard bounds (`maxFieldsPerRow`, `maxFieldBytes`), with presets `CsvDialect.Default()`, `CsvDialect.Rfc4180()`, `CsvDialect.Tsv()`, and `CsvDialect.Semicolon()`.
- **Streaming `Reader`, `ByteReader` & `Writer`**: pull-based `Reader` with SIMD-accelerated low-allocation `NextInto(buf)` / `ReadRowInto(buf)` row reuse (`0 B/op`, `0 allocs/op` on reused buffers), zero-alloc `ByteReader` (`Slice[U8]` views with reusable escape arena), `Next`, `ReadHeader`, `NextRow`, `ReadAll`, and buffered `Writer` with `WriteHeader`, `WriteRow`, `WriteRowBytes`, `WriteRows`, `WriteTypedRow`, `Bytes()`, `Flush()`, and `FlushInto(dst)` (plus batch `FormatInto`).
- **Typed header-aware `Row` helpers**: shared `HeaderIndex` + `Row` with strict overflow-safe `GetString`, `GetStringOr`, `GetI64`, `GetF64`, and `GetBool` (plus 0-based `*At` index variants).
- **Structured errors (`CsvError` / `CsvErrorKind`)**: typed error results (`InvalidConfig`, `InvalidInput`, `Parse`) implementing `Eq` and `ToString` across all fallible APIs.
- **Header-mapped record codec (`RecordTable`)**: `ParseRecords`, `ParseRecordsWith`, `FormatRecords`, and `FormatRecordsWith` for ergonomic `Map[String, String]` row dictionaries with duplicate-header validation.

## Installation

```toml
[dependencies]
"lin-community/csv" = "0.2.5"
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

## Performance Benchmarks

Measured with official `Lin 0.22.0` (`--opt speed`, `aarch64-macos`, `v0.2.5`):

```bash
lin bench --opt speed --time 100ms --samples 3 .
```

| Benchmark | Median | Throughput | B/op | allocs/op |
|---|---:|---:|---:|---:|
| `BenchCsvStreamNextInto1k` | `222.3 us` | `140.3 MB/s` | `0 B` | `0` |
| `BenchCsvFormat1kPlain` | `167.1 us` | `186.6 MB/s` | `160.0 KB` | `4` |
| `BenchCsvStreamWrite1k` | `183.7 us` | `169.8 MB/s` | `127.8 KB` | `4` |
| `BenchCsvParse1kPlain` | `408.7 us` | `76.3 MB/s` | `142.6 KB` | `2027` |
| `BenchCsvParse1kQuoted` | `756.2 us` | `68.0 MB/s` | `136.7 KB` | `3069` |
| `format_512_rows` | `109.9 us` | `243.6 MB/s` | `91.5 KB` | `4` |

## License

Apache-2.0
