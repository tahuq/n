# zohen

Use zohen when you want font report on media types to fail loudly in CI instead of quietly in production.

Font report checks for media types (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/n/releases) and [wiki](https://github.com/tahuq/n/wiki)

## The problem

Edge cases drive this project. Example one: multipart boundaries must not appear inside any part body. Example two: application/octet-stream is the safe default for unknown binary data.

## Quick start

```sh
npx zohen sample.mime
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.mime"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Parameters like charset are part of the media type and change its meaning.
- File extensions map to types differently across operating systems.
- Browsers sniff content and may ignore a declared type unless nosniff is set.
- Type and subtype are case-insensitive, parameter values may not be.

## Setup

```sh
npm install github:tahuq/n
```

Zero dependencies; requires Node 20 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N types |
| `--no-output` | only the exit status matters |
| `--stop` | halt after the first failing check |

## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Open an issue with the smallest type that shows the problem.

## Reference

Multipart boundaries must not appear inside any part body. Application/octet-stream is the safe default for unknown binary data. Parameters like charset are part of the media type and change its meaning. File extensions map to types differently across operating systems. Browsers sniff content and may ignore a declared type unless nosniff is set. Type and subtype are case-insensitive, parameter values may not be.

## Example run

```
[WARN] zohen type=1 multipart boundaries must not appear inside any part body
[OK] zohen type=2 application/octet-stream is the safe default for unknown bin
[OK] zohen type=3 parameters like charset are part of the media type and chang
[OK] zohen type=4 file extensions map to types differently across operating sy
[WARN] zohen type=5 browsers sniff content and may ignore a declared type unless
[FIXABLE] zohen type=6 type and subtype are case-insensitive, parameter values may 
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Stable ordering of results. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

zohen only handles font report for media types. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
