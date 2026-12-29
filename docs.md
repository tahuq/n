# nozol

nozol exists because mtime audit on archives kept going wrong in our scripts.

Mtime audit checks for archives (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/n/releases) and [wiki](https://github.com/tahuq/n/wiki)

## Setup

```sh
pip install git+https://github.com/tahuq/n
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m nozol sample.zip
```

From code:

```python
from main import run

code = run(["--stop", "sample.zip"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--no-output` | only the exit status matters |
| `--json` | emit a JSON array of findings |

## The problem

What goes wrong in practice: entries with ../ in the name can write outside the target directory (zip slip); and separately, timestamps in zip have two-second resolution and no time zone.

## Checks

- Tar stores Unix permissions and owners that zip usually does not.
- The central directory at the end of a zip is the authoritative index.
- ZIP file names have no fixed encoding unless the UTF-8 flag is set.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Does it touch the original archives?**
Never. Fixes, if requested, go to a new file.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Entries with ../ in the name can write outside the target directory (zip slip). Timestamps in zip have two-second resolution and no time zone. Tar stores Unix permissions and owners that zip usually does not. The central directory at the end of a zip is the authoritative index. ZIP file names have no fixed encoding unless the UTF-8 flag is set. A small archive can expand to a huge size (decompression bombs).

## Example run

```
[FIXABLE] nozol entry=1 entries with ../ in the name can write outside the target di
[FIXABLE] nozol entry=2 timestamps in zip have two-second resolution and no time zon
[OK] nozol entry=3 tar stores Unix permissions and owners that zip usually does
[OK] nozol entry=4 the central directory at the end of a zip is the authoritati
[WARN] nozol entry=5 ZIP file names have no fixed encoding unless the UTF-8 flag 
[WARN] nozol entry=6 a small archive can expand to a huge size (decompression bom
[WARN] nozol entry=7 entries with ../ in the name can write outside the target di
[FIXABLE] nozol entry=8 timestamps in zip have two-second resolution and no time zon
[OK] nozol entry=9 tar stores Unix permissions and owners that zip usually does
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Unclear input is flagged rather than interpreted. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.
