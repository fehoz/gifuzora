# zutus

zutus checks TLS certificates for ed25519 catalog problems and prints a short, stable report you can diff in CI.

zutus - ed25519 catalog for TLS certificates, in Python


## Links

- [Releases](https://github.com/fehoz/gifuzora/releases) and [wiki](https://github.com/fehoz/gifuzora/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/gifuzora
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m zutus sample.tls
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |

## Motivation

It is easy to assume this is solved. It is not: wildcards cover exactly one label, not sub-subdomains, while clock skew on a client makes a fresh certificate look not-yet-valid.

## What it catches

- The subject CN is ignored by modern clients when a SAN extension is present.
- Public certificate lifetimes are capped and keep getting shorter.
- Intermediate certificates must be sent by the server; clients rarely fetch them.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed certificate by certificate, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my TLS certificates?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TLS certificates

Wildcards cover exactly one label, not sub-subdomains. Clock skew on a client makes a fresh certificate look not-yet-valid. The subject CN is ignored by modern clients when a SAN extension is present. Public certificate lifetimes are capped and keep getting shorter. Intermediate certificates must be sent by the server; clients rarely fetch them. PEM bundles can hold certificates in any order, but servers expect leaf first.

## Sample output

```
zutus [pass] certificate #1: wildcards cover exactly one label, not sub-subdomains
zutus [repair] certificate #2: clock skew on a client makes a fresh certificate look not-ye
zutus [note] certificate #3: the subject CN is ignored by modern clients when a SAN exten
zutus [repair] certificate #4: public certificate lifetimes are capped and keep getting sho
zutus [pass] certificate #5: intermediate certificates must be sent by the server; client
zutus [note] certificate #6: PEM bundles can hold certificates in any order, but servers 
zutus [note] certificate #7: wildcards cover exactly one label, not sub-subdomains
zutus [repair] certificate #8: clock skew on a client makes a fresh certificate look not-ye
zutus [pass] certificate #9: the subject CN is ignored by modern clients when a SAN exten
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
