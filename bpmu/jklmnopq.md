# fores

fores is a Python utility that inspects TLS certificates for ciphers triage issues and returns a precise exit code.

fores - ciphers triage for TLS certificates, in Python


## Links

- [Releases](https://github.com/fehoz/gifuzora/releases) and [wiki](https://github.com/fehoz/gifuzora/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/gifuzora
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m fores sample.tls
```

From code:

```python
from main import run

code = run(["--write", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |

## Motivation

Background. Clock skew on a client makes a fresh certificate look not-yet-valid. On top of that, intermediate certificates must be sent by the server; clients rarely fetch them.

## What it catches

- Wildcards cover exactly one label, not sub-subdomains.
- Public certificate lifetimes are capped and keep getting shorter.
- The subject CN is ignored by modern clients when a SAN extension is present.
- PEM bundles can hold certificates in any order, but servers expect leaf first.

## Questions

**Will it modify my TLS certificates?**
No. `--write` creates a separate file and leaves the original alone.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TLS certificates

Clock skew on a client makes a fresh certificate look not-yet-valid. Intermediate certificates must be sent by the server; clients rarely fetch them. Wildcards cover exactly one label, not sub-subdomains. Public certificate lifetimes are capped and keep getting shorter. The subject CN is ignored by modern clients when a SAN extension is present. PEM bundles can hold certificates in any order, but servers expect leaf first.

## Sample output

```
fores [pass] certificate #1: clock skew on a client makes a fresh certificate look not-ye
fores [note] certificate #2: intermediate certificates must be sent by the server; client
fores [pass] certificate #3: wildcards cover exactly one label, not sub-subdomains
fores [note] certificate #4: public certificate lifetimes are capped and keep getting sho
fores [note] certificate #5: the subject CN is ignored by modern clients when a SAN exten
fores [note] certificate #6: PEM bundles can hold certificates in any order, but servers 
fores [note] certificate #7: clock skew on a client makes a fresh certificate look not-ye
fores [note] certificate #8: intermediate certificates must be sent by the server; client
fores [note] certificate #9: wildcards cover exactly one label, not sub-subdomains
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
