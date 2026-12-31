# vijib

vijib checks TOML files for mixedarr findings problems and prints a short, stable report you can diff in CI.

vijib - mixedarr findings for TOML files, in Python


## Links

- [Releases](https://github.com/fehoz/gifuzora/releases) and [wiki](https://github.com/fehoz/gifuzora/wiki)

## Motivation

Background. A table cannot be defined twice, even with the same keys. On top of that, dotted keys and table headers can define the same table in conflicting ways.

## Running it

```sh
python -m vijib sample.toml
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Arrays of tables ([[x]]) and plain arrays look similar but behave differently.
- Integers are 64-bit, so larger values must be strings.
- Inline tables cannot span multiple lines in TOML 1.0.
- Local date-times carry no offset and are easy to misread as UTC.

## Getting it

```sh
pip install git+https://github.com/fehoz/gifuzora
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing table get fixed first.

## Notes on TOML files

A table cannot be defined twice, even with the same keys. Dotted keys and table headers can define the same table in conflicting ways. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Integers are 64-bit, so larger values must be strings. Inline tables cannot span multiple lines in TOML 1.0. Local date-times carry no offset and are easy to misread as UTC.

## Sample output

```
vijib [repair] table #1: a table cannot be defined twice, even with the same keys
vijib [note] table #2: dotted keys and table headers can define the same table in c
vijib [pass] table #3: arrays of tables ([[x]]) and plain arrays look similar but b
vijib [pass] table #4: integers are 64-bit, so larger values must be strings
vijib [pass] table #5: inline tables cannot span multiple lines in TOML 1.0
vijib [note] table #6: local date-times carry no offset and are easy to misread as 
vijib [pass] table #7: a table cannot be defined twice, even with the same keys
vijib [pass] table #8: dotted keys and table headers can define the same table in c
vijib [note] table #9: arrays of tables ([[x]]) and plain arrays look similar but b
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

vijib only handles mixedarr findings for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
