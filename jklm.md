# liqop

liqop is a Python utility that inspects TOML files for mixedarr rating issues and returns a precise exit code.

liqop - mixedarr rating for TOML files, in Python


## Links

- [Releases](https://github.com/fehoz/gifuzora/releases) and [wiki](https://github.com/fehoz/gifuzora/wiki)

## Motivation

It is easy to assume this is solved. It is not: inline tables cannot span multiple lines in TOML 1.0, while integers are 64-bit, so larger values must be strings.

## Running it

```sh
python -m liqop sample.toml
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Local date-times carry no offset and are easy to misread as UTC.
- A table cannot be defined twice, even with the same keys.
- Dotted keys and table headers can define the same table in conflicting ways.

## Getting it

```sh
pip install git+https://github.com/fehoz/gifuzora
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N tables |

## Known gaps

Malformed tables are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on TOML files

Inline tables cannot span multiple lines in TOML 1.0. Integers are 64-bit, so larger values must be strings. Local date-times carry no offset and are easy to misread as UTC. A table cannot be defined twice, even with the same keys. Dotted keys and table headers can define the same table in conflicting ways. Arrays of tables ([[x]]) and plain arrays look similar but behave differently.

## Sample output

```
liqop [note] table #1: inline tables cannot span multiple lines in TOML 1.0
liqop [repair] table #2: integers are 64-bit, so larger values must be strings
liqop [note] table #3: local date-times carry no offset and are easy to misread as 
liqop [note] table #4: a table cannot be defined twice, even with the same keys
liqop [note] table #5: dotted keys and table headers can define the same table in c
liqop [pass] table #6: arrays of tables ([[x]]) and plain arrays look similar but b
liqop [note] table #7: inline tables cannot span multiple lines in TOML 1.0
liqop [pass] table #8: integers are 64-bit, so larger values must be strings
liqop [repair] table #9: local date-times carry no offset and are easy to misread as 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

liqop only handles mixedarr rating for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
