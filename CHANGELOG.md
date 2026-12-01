# Changelog

## 0.1.1 - 2026-11-14

Hardening against untrusted copybooks and data files.

- Records longer than `ReadOptions.MaxRecordLength` (16 MB by default) are refused, and the tool takes `--max-record-length`.
- A copybook that expands to more than 1,000,000 items, counting FILLER and groups, is refused.
- Length and repeat-count checks no longer overflow on huge `PIC` repeat counts or `OCCURS` values.
- Control characters in copybook source are removed before parsing.
- `--csv-safe` (and `WriteCsv(..., protectFormulas: true)`) stops values from being read as spreadsheet formulas.
- An item from a different copybook is rejected by `CopybookReader`, and `GetDecimal` checks that the value is finite.
- Random tests: round trips through an independent encoder, damaged data and damaged copybooks.

## 0.1.0 - 2026-11-12

First release: the `CopybookKit` library and the `copybook` command-line tool.
