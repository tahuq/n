# mexus

A tiny Python checker: interest watch for monetary amounts, readable in one sitting.

Interest watch checks for monetary amounts (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/n/releases) and [wiki](https://github.com/tahuq/n/wiki)

## The problem

What goes wrong in practice: currencies have different minor units: JPY has none, KWD has three; and separately, a symbol like $ is shared by many currencies.

## Setup

```sh
pip install git+https://github.com/tahuq/n
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m mexus sample.money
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
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N amounts |
| `--json` | emit a JSON array of findings |

## Checks

- Splitting an amount three ways must place the leftover cent somewhere.
- Rounding rules (half-even vs half-up) change totals.
- Floating-point arithmetic cannot represent most decimal cents exactly.

## Common questions

**Large inputs?**
It reads amounts incrementally, so memory use stays low.

**CI friendly?**
Yes; exit status plus optional JSON.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Does it touch the original monetary amounts?**
Never. Fixes, if requested, go to a new file.


## Not supported

No automatic repair of broken amounts; they are listed instead.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Currencies have different minor units: JPY has none, KWD has three. A symbol like $ is shared by many currencies. Splitting an amount three ways must place the leftover cent somewhere. Rounding rules (half-even vs half-up) change totals. Floating-point arithmetic cannot represent most decimal cents exactly. ISO 4217 codes change when currencies are redenominated.

## Example run

```
[FIXABLE] mexus amount=1 currencies have different minor units: JPY has none, KWD has
[FIXABLE] mexus amount=2 a symbol like $ is shared by many currencies
[OK] mexus amount=3 splitting an amount three ways must place the leftover cent 
[OK] mexus amount=4 rounding rules (half-even vs half-up) change totals
[OK] mexus amount=5 floating-point arithmetic cannot represent most decimal cent
[OK] mexus amount=6 ISO 4217 codes change when currencies are redenominated
[OK] mexus amount=7 currencies have different minor units: JPY has none, KWD has
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Results on stdout, errors on stderr. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.
