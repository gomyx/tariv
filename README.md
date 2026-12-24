# tariv

Small Python command for alg none across JSON Web Tokens, written so the output can be committed and diffed.

tariv - alg none for JSON Web Tokens, in Python

## More docs

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)

## Getting it

```sh
pip install git+https://github.com/gomyx/tariv
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m tariv sample.jwt
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.jwt"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N tokens |

## Motivation

The short version: base64url drops padding, so standard base64 decoders may fail. Also, alg none must be rejected, or anyone can forge a token.

## What it catches

- Clock skew between issuer and verifier needs a small leeway.
- Exp, nbf and iat are seconds since the epoch, not milliseconds.
- The payload is only encoded, not encrypted, unless it is a JWE.
- HS256 and RS256 confusion lets a public key be used as an HMAC secret.

## Questions

**Will it modify my JSON Web Tokens?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Patches with a fixture are easy to merge.

## Notes on JSON Web Tokens

Base64url drops padding, so standard base64 decoders may fail. Alg none must be rejected, or anyone can forge a token. Clock skew between issuer and verifier needs a small leeway. Exp, nbf and iat are seconds since the epoch, not milliseconds. The payload is only encoded, not encrypted, unless it is a JWE. HS256 and RS256 confusion lets a public key be used as an HMAC secret.

## Sample output

```
tariv [note] token #1: base64url drops padding, so standard base64 decoders may fai
tariv [repair] token #2: alg none must be rejected, or anyone can forge a token
tariv [repair] token #3: clock skew between issuer and verifier needs a small leeway
tariv [pass] token #4: exp, nbf and iat are seconds since the epoch, not millisecon
tariv [repair] token #5: the payload is only encoded, not encrypted, unless it is a J
tariv [note] token #6: HS256 and RS256 confusion lets a public key be used as an HM
tariv [note] token #7: base64url drops padding, so standard base64 decoders may fai
tariv [pass] token #8: alg none must be rejected, or anyone can forge a token
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- main: work in progress.
