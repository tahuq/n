# mirup

A tiny Python checker: fallback fix for locale identifiers, readable in one sitting.

Fallback fix checks for locale identifiers (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/n/releases) and [wiki](https://github.com/tahuq/n/wiki)

## Quick start

```sh
python -m mirup sample.locale
```

From code:

```python
from main import run

code = run(["--apply", "sample.locale"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

What goes wrong in practice: fallback chains decide what a user sees when a translation is missing; and separately, number formatting swaps comma and period between locales.

## Setup

```sh
pip install git+https://github.com/tahuq/n
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- Sorting order depends on locale, not on code point order.
- Script subtags like zh-Hant matter more than region for Chinese.
- BCP 47 tags use hyphens while POSIX locales use underscores.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N locales |
| `--from-stdin` | take input on standard input |
| `--stop` | halt after the first failing check |

## Not supported

No automatic repair of broken locales; they are listed instead.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**Does it touch the original locale identifiers?**
Never. Fixes, if requested, go to a new file.

**CI friendly?**
Yes; exit status plus optional JSON.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Fallback chains decide what a user sees when a translation is missing. Number formatting swaps comma and period between locales. Sorting order depends on locale, not on code point order. Script subtags like zh-Hant matter more than region for Chinese. BCP 47 tags use hyphens while POSIX locales use underscores. Plural rules vary: some languages have six plural forms.

## Example run

```
[WARN] mirup locale=1 fallback chains decide what a user sees when a translation i
[OK] mirup locale=2 number formatting swaps comma and period between locales
[OK] mirup locale=3 sorting order depends on locale, not on code point order
[WARN] mirup locale=4 script subtags like zh-Hant matter more than region for Chin
[FIXABLE] mirup locale=5 BCP 47 tags use hyphens while POSIX locales use underscores
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Unclear input is flagged rather than interpreted. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

mirup only handles fallback fix for locale identifiers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
