# lasiw

lasiw checks TLS certificates for eku coverage problems and prints a short, stable report you can diff in CI.

lasiw - eku coverage for TLS certificates, in Python


## Links

- [Releases](https://github.com/fehoz/gifuzora/releases) and [wiki](https://github.com/fehoz/gifuzora/wiki)

## Motivation

Background. Intermediate certificates must be sent by the server; clients rarely fetch them. On top of that, wildcards cover exactly one label, not sub-subdomains.

## Running it

```sh
python -m lasiw sample.tls
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- The subject CN is ignored by modern clients when a SAN extension is present.
- Public certificate lifetimes are capped and keep getting shorter.
- Clock skew on a client makes a fresh certificate look not-yet-valid.
- PEM bundles can hold certificates in any order, but servers expect leaf first.

## Getting it

```sh
pip install git+https://github.com/fehoz/gifuzora
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N certificates |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing certificate get fixed first.

## Notes on TLS certificates

Intermediate certificates must be sent by the server; clients rarely fetch them. Wildcards cover exactly one label, not sub-subdomains. The subject CN is ignored by modern clients when a SAN extension is present. Public certificate lifetimes are capped and keep getting shorter. Clock skew on a client makes a fresh certificate look not-yet-valid. PEM bundles can hold certificates in any order, but servers expect leaf first.

## Sample output

```
lasiw [note] certificate #1: intermediate certificates must be sent by the server; client
lasiw [note] certificate #2: wildcards cover exactly one label, not sub-subdomains
lasiw [repair] certificate #3: the subject CN is ignored by modern clients when a SAN exten
lasiw [note] certificate #4: public certificate lifetimes are capped and keep getting sho
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

lasiw only handles eku coverage for TLS certificates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
