# Using zegah-alloc-sort

This usage guide shows how to run zegah-alloc-sort on monetary amounts, from a one-off alloc sort check to a step in a CI job.

```sh
python -m zegah-alloc-sort sample.money
```

From code:

```python
from main import run

code = run(["--json", "sample.money"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--json` | emit a JSON array of findings |
| `--from-stdin` | take input on standard input |
| `--no-output` | only the exit status matters |
