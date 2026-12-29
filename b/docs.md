# gaboj

gaboj validates JSON Web Tokens for exp stats and reports problems in a stable, sortable format.

Exp stats checks for JSON Web Tokens (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/n/releases) and [wiki](https://github.com/tahuq/n/wiki)

## Setup

```sh
pip install git+https://github.com/tahuq/n
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m gaboj sample.jwt
```

From code:

```python
from main import run

code = run(["--stop", "sample.jwt"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N tokens |
| `--no-output` | only the exit status matters |
| `--from-stdin` | take input on standard input |
| `--apply` | write fixes to a new file |

## The problem

Edge cases drive this project. Example one: exp, nbf and iat are seconds since the epoch, not milliseconds. Example two: alg none must be rejected, or anyone can forge a token.

## Checks

- The payload is only encoded, not encrypted, unless it is a JWE.
- Base64url drops padding, so standard base64 decoders may fail.
- Clock skew between issuer and verifier needs a small leeway.
- HS256 and RS256 confusion lets a public key be used as an HMAC secret.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**CI friendly?**
Yes; exit status plus optional JSON.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Exp, nbf and iat are seconds since the epoch, not milliseconds. Alg none must be rejected, or anyone can forge a token. The payload is only encoded, not encrypted, unless it is a JWE. Base64url drops padding, so standard base64 decoders may fail. Clock skew between issuer and verifier needs a small leeway. HS256 and RS256 confusion lets a public key be used as an HMAC secret.

## Example run

```
[OK] gaboj token=1 exp, nbf and iat are seconds since the epoch, not millisecon
[FIXABLE] gaboj token=2 alg none must be rejected, or anyone can forge a token
[WARN] gaboj token=3 the payload is only encoded, not encrypted, unless it is a J
[OK] gaboj token=4 base64url drops padding, so standard base64 decoders may fai
[WARN] gaboj token=5 clock skew between issuer and verifier needs a small leeway
[FIXABLE] gaboj token=6 HS256 and RS256 confusion lets a public key be used as an HM
[FIXABLE] gaboj token=7 exp, nbf and iat are seconds since the epoch, not millisecon
[WARN] gaboj token=8 alg none must be rejected, or anyone can forge a token
[OK] gaboj token=9 the payload is only encoded, not encrypted, unless it is a J
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Results on stdout, errors on stderr. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.
