# zirar

zirar exists because sniff count on media types kept going wrong in our scripts.

Sniff count checks for media types (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/n/releases) and [wiki](https://github.com/tahuq/n/wiki)

## The problem

What goes wrong in practice: application/octet-stream is the safe default for unknown binary data; and separately, parameters like charset are part of the media type and change its meaning.

## Setup

```sh
npm install github:tahuq/n
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx zirar sample.mime
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--stop", "sample.mime"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--no-output` | only the exit status matters |
| `--stop` | halt after the first failing check |

## Checks

- Type and subtype are case-insensitive, parameter values may not be.
- File extensions map to types differently across operating systems.
- Multipart boundaries must not appear inside any part body.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Open an issue with the smallest type that shows the problem.

## Reference

Application/octet-stream is the safe default for unknown binary data. Parameters like charset are part of the media type and change its meaning. Type and subtype are case-insensitive, parameter values may not be. File extensions map to types differently across operating systems. Multipart boundaries must not appear inside any part body. Browsers sniff content and may ignore a declared type unless nosniff is set.

## Example run

```
[FIXABLE] zirar type=1 application/octet-stream is the safe default for unknown bin
[WARN] zirar type=2 parameters like charset are part of the media type and chang
[FIXABLE] zirar type=3 type and subtype are case-insensitive, parameter values may 
[WARN] zirar type=4 file extensions map to types differently across operating sy
[FIXABLE] zirar type=5 multipart boundaries must not appear inside any part body
[OK] zirar type=6 browsers sniff content and may ignore a declared type unless
[WARN] zirar type=7 application/octet-stream is the safe default for unknown bin
[WARN] zirar type=8 parameters like charset are part of the media type and chang
[FIXABLE] zirar type=9 type and subtype are case-insensitive, parameter values may 
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Unclear input is flagged rather than interpreted. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.
