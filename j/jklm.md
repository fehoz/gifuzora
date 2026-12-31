# wefev

wefev exists because footer baseline on email addresses and headers kept going wrong in our scripts.

wefev - footer baseline for email addresses and headers, in Python


## Links

- [Releases](https://github.com/fehoz/gifuzora/releases) and [wiki](https://github.com/fehoz/gifuzora/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/gifuzora
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m wefev sample.email
```

From code:

```python
from main import run

code = run(["--write", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N addresss |
| `--write` | save a repaired copy as <input>.fixed |

## Motivation

It is easy to assume this is solved. It is not: a valid syntax says nothing about whether the mailbox exists, while internationalized addresses need SMTPUTF8 support end to end.

## What it catches

- The local part is case-sensitive by spec but almost never in practice.
- Plus addressing (user+tag) is supported by many providers but not all.
- Header lines must be folded under 998 characters.
- Display names with commas must be quoted.

## Questions

**How big can inputs be?**
Inputs are processed address by address, so size is bounded by disk, not memory.

**Will it modify my email addresses and headers?**
No. `--write` creates a separate file and leaves the original alone.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Bug reports with a tiny reproducing address get fixed first.

## Notes on email addresses and headers

A valid syntax says nothing about whether the mailbox exists. Internationalized addresses need SMTPUTF8 support end to end. The local part is case-sensitive by spec but almost never in practice. Plus addressing (user+tag) is supported by many providers but not all. Header lines must be folded under 998 characters. Display names with commas must be quoted.

## Sample output

```
wefev [repair] address #1: a valid syntax says nothing about whether the mailbox exists
wefev [pass] address #2: internationalized addresses need SMTPUTF8 support end to end
wefev [pass] address #3: the local part is case-sensitive by spec but almost never in
wefev [pass] address #4: plus addressing (user+tag) is supported by many providers bu
wefev [note] address #5: header lines must be folded under 998 characters
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
