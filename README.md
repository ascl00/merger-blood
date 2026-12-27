# Merger

A Blood port of the small Zig `merger` tool. It merges one or more text files in a proportional weighted way, distributing lines evenly throughout the output while retaining the original order within each file.

For example, merging a 90-line file with a 10-line file retains all 100 lines from both files. Only the ordering is weighted: lines are interleaved throughout the output at approximately a 9:1 ratio, while each file’s original order is preserved. No input lines are discarded.

## How it works

Each input is opened once and read in two passes:

1. A positional, fixed-size-chunk counting pass determines its total number of lines without allocating per line.
2. The merge pass uses the same descriptor to select the eligible file with the lowest `current_line / total_lines` ratio and writes its next line through a pluggable output sink.

Ratio comparisons use exact 64×64→128-bit products (`std.u64.mul_wide`), not floating-point arithmetic. Ties go to the first eligible input, matching the Zig implementation.

Line reading preserves empty lines and arbitrary bytes, strips one trailing carriage return for CRLF input, and emits a newline after a final unterminated line. Command-line paths use lossless OS-byte `OsPath` values.

## Requirements

- Blood, with `~/bin/blood` available

## Building

```bash
cd ~/src/merger.blood
~/bin/blood build merger.main -o ./merger
```

## Usage

```bash
./merger file1.txt file2.txt [file3.txt ...] > output.txt
```

For example:

```bash
./merger small.txt large.txt > merged.txt
./merger file1.txt file2.txt file3.txt file4.txt > combined.txt
```

With no input paths, the program prints `Usage: <program> <file1> [file2] ...` to stderr and exits with a failure status.

## Testing and checking

```bash
~/bin/blood check
~/bin/blood test
~/bin/blood lint
```

The tests use Blood’s in-memory filesystem and captured stdio, plus a real temporary-directory integration test. They cover direct line reading, line endings, empty lines, long and non-UTF-8 lines and paths, proportional distribution, exact ratio comparisons, invalid inputs, output sinks and failures, allocation budgets, CLI diagnostics, and preservation of file identity when a path is replaced between passes.

## Project structure

- `main.blood` — streaming input, merge algorithm, and CLI entry point
- `main_tests.blood` — behavioral test suite
- `package.blood` — Blood package manifest and default entry point

## License

MIT licensed — see [LICENSE](LICENSE).
