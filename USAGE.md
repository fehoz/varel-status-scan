# Using varel-status-scan

This usage guide shows how to run varel-status-scan on log files, from a one-off status scan check to a step in a CI job.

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
