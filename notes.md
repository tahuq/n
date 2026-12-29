# xiful

xiful validates locale identifiers for first stats and reports problems in a stable, sortable format.

First stats checks for locale identifiers (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/n/releases) and [wiki](https://github.com/tahuq/n/wiki)

## Setup

```sh
pip install git+https://github.com/tahuq/n
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m xiful sample.locale
```

From code:

```python
from main import run

code = run(["--apply", "sample.locale"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--first N` | check only the first N locales |
| `--from-stdin` | take input on standard input |
| `--stop` | halt after the first failing check |
| `--json` | emit a JSON array of findings |

## The problem

Edge cases drive this project. Example one: fallback chains decide what a user sees when a translation is missing. Example two: plural rules vary: some languages have six plural forms.

## Checks

- Script subtags like zh-Hant matter more than region for Chinese.
- BCP 47 tags use hyphens while POSIX locales use underscores.
- Sorting order depends on locale, not on code point order.

## Common questions

**Does it touch the original locale identifiers?**
Never. Fixes, if requested, go to a new file.

**Same input, same output?**
Yes, byte for byte.

**Large inputs?**
It reads locales incrementally, so memory use stays low.


## Reporting issues

Open an issue with the smallest locale that shows the problem.

## Reference

Fallback chains decide what a user sees when a translation is missing. Plural rules vary: some languages have six plural forms. Script subtags like zh-Hant matter more than region for Chinese. BCP 47 tags use hyphens while POSIX locales use underscores. Sorting order depends on locale, not on code point order. Number formatting swaps comma and period between locales.

## Example run

```
[WARN] xiful locale=1 fallback chains decide what a user sees when a translation i
[OK] xiful locale=2 plural rules vary: some languages have six plural forms
[OK] xiful locale=3 script subtags like zh-Hant matter more than region for Chin
[FIXABLE] xiful locale=4 BCP 47 tags use hyphens while POSIX locales use underscores
[WARN] xiful locale=5 sorting order depends on locale, not on code point order
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Unclear input is flagged rather than interpreted. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

xiful only handles first stats for locale identifiers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
