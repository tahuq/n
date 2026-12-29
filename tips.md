# gugid

gugid exists because extra trace on archives kept going wrong in our scripts.

Extra trace checks for archives (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/n/releases) and [wiki](https://github.com/tahuq/n/wiki)

## Setup

```sh
pip install git+https://github.com/tahuq/n
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m gugid sample.zip
```

From code:

```python
from main import run

code = run(["--json", "sample.zip"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N entrys |
| `--json` | emit a JSON array of findings |
| `--apply` | write fixes to a new file |
| `--stop` | halt after the first failing check |

## The problem

What goes wrong in practice: a small archive can expand to a huge size (decompression bombs); and separately, the central directory at the end of a zip is the authoritative index.

## Checks

- Timestamps in zip have two-second resolution and no time zone.
- Entries with ../ in the name can write outside the target directory (zip slip).
- Tar stores Unix permissions and owners that zip usually does not.

## Common questions

**Does it touch the original archives?**
Never. Fixes, if requested, go to a new file.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Large inputs?**
It reads entrys incrementally, so memory use stays low.

**Same input, same output?**
Yes, byte for byte.


## Reporting issues

Open an issue with the smallest entry that shows the problem.

## Reference

A small archive can expand to a huge size (decompression bombs). The central directory at the end of a zip is the authoritative index. Timestamps in zip have two-second resolution and no time zone. Entries with ../ in the name can write outside the target directory (zip slip). Tar stores Unix permissions and owners that zip usually does not. ZIP file names have no fixed encoding unless the UTF-8 flag is set.

## Example run

```
[FIXABLE] gugid entry=1 a small archive can expand to a huge size (decompression bom
[FIXABLE] gugid entry=2 the central directory at the end of a zip is the authoritati
[FIXABLE] gugid entry=3 timestamps in zip have two-second resolution and no time zon
[FIXABLE] gugid entry=4 entries with ../ in the name can write outside the target di
[FIXABLE] gugid entry=5 tar stores Unix permissions and owners that zip usually does
[WARN] gugid entry=6 ZIP file names have no fixed encoding unless the UTF-8 flag 
[FIXABLE] gugid entry=7 a small archive can expand to a huge size (decompression bom
[OK] gugid entry=8 the central directory at the end of a zip is the authoritati
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Fails closed; options open it up. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.
