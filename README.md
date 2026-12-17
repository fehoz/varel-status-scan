# varel-status-scan

This repository holds varel-status-scan, a dependency-free Python helper that makes status scan on log files predictable.

varel-status-scan: compact log utility for status scan (python)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about status scan
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/varel-status-scan/releases) and [wiki](https://github.com/fehoz/varel-status-scan/wiki)

## Why

The tool exists because multi-line stack traces break line-oriented tools. A related trap is that timestamps come in several formats in the same file once services are mixed.

## Install

```sh
pip install git+https://github.com/fehoz/varel-status-scan
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m varel-status-scan input.log
```

Or from code:

```python
from main import run

status = run(["--report", "data.log"])
print(status)
```

Exit status is 0 when every line passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N lines |

## Edge cases it handles

- Time zones are often implied rather than written.
- Log rotation can split one event across two files.
- Trace IDs may be hex, UUIDs or base64 depending on the tracer.
- ANSI colour codes end up in files when a TTY is detected wrongly.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**What about very large inputs?**
It streams lines where the format allows, so memory stays roughly flat.

**Does it change my log files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Multi-line stack traces break line-oriented tools. Timestamps come in several formats in the same file once services are mixed. Time zones are often implied rather than written. Log rotation can split one event across two files. Trace IDs may be hex, UUIDs or base64 depending on the tracer. ANSI colour codes end up in files when a TTY is detected wrongly.

## Example report

```
varel-status-scan: line 1: fix - multi-line stack traces break line-oriented tools
varel-status-scan: line 2: fix - timestamps come in several formats in the same file once ser
varel-status-scan: line 3: ok - time zones are often implied rather than written
varel-status-scan: line 4: ok - log rotation can split one event across two files
varel-status-scan: line 5: warn - trace IDs may be hex, UUIDs or base64 depending on the trace
varel-status-scan: line 6: ok - ANSI colour codes end up in files when a TTY is detected wro
varel-status-scan: line 7: fix - multi-line stack traces break line-oriented tools
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
