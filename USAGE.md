# tariv guide

Small Python command for alg none across JSON Web Tokens, written so the output can be committed and diffed.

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
