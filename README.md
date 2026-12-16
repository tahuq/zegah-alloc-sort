# zegah-alloc-sort

Use zegah-alloc-sort when you want alloc sort on monetary amounts to fail loudly in CI instead of quietly in production.

Alloc sort checks for monetary amounts (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about alloc sort
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/zegah-alloc-sort/releases) and [wiki](https://github.com/tahuq/zegah-alloc-sort/wiki)

## The problem

What goes wrong in practice: rounding rules (half-even vs half-up) change totals; and separately, splitting an amount three ways must place the leftover cent somewhere.

## Quick start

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

## Checks

- A symbol like $ is shared by many currencies.
- Floating-point arithmetic cannot represent most decimal cents exactly.
- Currencies have different minor units: JPY has none, KWD has three.
- ISO 4217 codes change when currencies are redenominated.

## Setup

```sh
pip install git+https://github.com/tahuq/zegah-alloc-sort
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--json` | emit a JSON array of findings |
| `--from-stdin` | take input on standard input |
| `--no-output` | only the exit status matters |

## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Rounding rules (half-even vs half-up) change totals. Splitting an amount three ways must place the leftover cent somewhere. A symbol like $ is shared by many currencies. Floating-point arithmetic cannot represent most decimal cents exactly. Currencies have different minor units: JPY has none, KWD has three. ISO 4217 codes change when currencies are redenominated.

## Example run

```
[WARN] zegah-alloc-sort amount=1 rounding rules (half-even vs half-up) change totals
[WARN] zegah-alloc-sort amount=2 splitting an amount three ways must place the leftover cent 
[WARN] zegah-alloc-sort amount=3 a symbol like $ is shared by many currencies
[OK] zegah-alloc-sort amount=4 floating-point arithmetic cannot represent most decimal cent
[WARN] zegah-alloc-sort amount=5 currencies have different minor units: JPY has none, KWD has
[WARN] zegah-alloc-sort amount=6 ISO 4217 codes change when currencies are redenominated
[OK] zegah-alloc-sort amount=7 rounding rules (half-even vs half-up) change totals
[OK] zegah-alloc-sort amount=8 splitting an amount three ways must place the leftover cent 
[FIXABLE] zegah-alloc-sort amount=9 a symbol like $ is shared by many currencies
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Stable ordering of results. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.
