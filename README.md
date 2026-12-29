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
"lin-community/csv" = "0.2.3"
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

Measured with official `Lin 0.22.0-rc.1` (`--opt speed`) on Apple M6 (`aarch64-macos`):

```bash
lin bench --opt speed . --samples 5 --time 200ms
```

| Benchmark | `0.2.2` Baseline | `0.2.3` SIMD + `@NoGC` | Speedup | allocs/op |
|---|---:|---:|---:|---:|
| `BenchCsvStreamNextInto1k` | 269.9 µs (115.6 MB/s) | **183.7 µs (169.8 MB/s)** | **1.47×** | **0** |
| `BenchCsvFormat1kPlain` | 246.6 µs (126.5 MB/s) | **111.7 µs (279.2 MB/s)** | **2.21×** | 4 |
| `BenchCsvStreamWrite1k` | 307.2 µs (101.5 MB/s) | **157.7 µs (197.8 MB/s)** | **1.95×** | 4 |
| `format_512_rows` | 185.8 µs (144.1 MB/s) | **85.1 µs (314.7 MB/s)** | **2.18×** | 4 |

1 MiB mixed quoted/unquoted CSV throughput on Apple M6 (`Lin 0.22.0-rc.1 --opt speed` vs `Go 1.27.5` `encoding/csv` & `Python 3.15.2` `csv`):

| Workload (1 MiB mixed CSV) | Lin `0.2.2` | Lin `0.2.3` | Python `3.15` (`csv`) | Go `1.27.5` (`encoding/csv`) |
|---|---:|---:|---:|---:|
| Streaming parse (`Reader.NextInto`) | 8.51 ms (117.4 MB/s) | **4.95 ms (201.6 MB/s, 1.72×)** | 4.07 ms (245.6 MB/s) | 0.83 ms (1,199.3 MB/s) |
| Zero-alloc `Slice[U8]` (`ByteReader.ReadRowInto`) | — | **4.83 ms (206.7 MB/s)** | — | — |
| Format / Serialize (`FormatInto` / `Format`) | 4.51 ms (221.6 MB/s) | **2.09 ms (477.5 MB/s, 2.16×)** | 5.51 ms (181.5 MB/s) | 1.01 ms (991.4 MB/s) |

## License

Apache-2.0
