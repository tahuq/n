# wufuk

wufuk exists because meta fix on image metadata kept going wrong in our scripts.

Meta fix checks for image metadata (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/n/releases) and [wiki](https://github.com/tahuq/n/wiki)

## Quick start

```sh
python -m wufuk sample.exif
```

From code:

```python
from main import run

code = run(["--json", "sample.exif"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

Resizing tools often drop metadata silently. That alone justifies a check. Add the fact that metadata can leak location and device details when images are shared.

## Setup

```sh
pip install git+https://github.com/tahuq/n
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- EXIF orientation means stored pixels may be rotated relative to display.
- GPS coordinates in EXIF are rationals in degrees, minutes and seconds.
- XMP and IPTC can hold conflicting values for the same field.
- EXIF date-times have no time zone unless the offset tags are present.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--no-output` | only the exit status matters |
| `--apply` | write fixes to a new file |
| `--stop` | halt after the first failing check |

## Not supported

Pathological inputs may be slow; correctness wins.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**Large inputs?**
It reads tags incrementally, so memory use stays low.

**Does it touch the original image metadata?**
Never. Fixes, if requested, go to a new file.

**CI friendly?**
Yes; exit status plus optional JSON.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Resizing tools often drop metadata silently. Metadata can leak location and device details when images are shared. EXIF orientation means stored pixels may be rotated relative to display. GPS coordinates in EXIF are rationals in degrees, minutes and seconds. XMP and IPTC can hold conflicting values for the same field. EXIF date-times have no time zone unless the offset tags are present.

## Example run

```
[FIXABLE] wufuk tag=1 resizing tools often drop metadata silently
[OK] wufuk tag=2 metadata can leak location and device details when images ar
[WARN] wufuk tag=3 EXIF orientation means stored pixels may be rotated relative
[OK] wufuk tag=4 GPS coordinates in EXIF are rationals in degrees, minutes an
[WARN] wufuk tag=5 XMP and IPTC can hold conflicting values for the same field
[WARN] wufuk tag=6 EXIF date-times have no time zone unless the offset tags are
[WARN] wufuk tag=7 resizing tools often drop metadata silently
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Everything is a command-line option. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.
