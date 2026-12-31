# faruj

faruj is a Python utility that inspects email addresses and headers for spamtrap survey issues and returns a precise exit code.

faruj - spamtrap survey for email addresses and headers, in Python


## Links

- [Releases](https://github.com/fehoz/gifuzora/releases) and [wiki](https://github.com/fehoz/gifuzora/wiki)

## Running it

```sh
python -m faruj sample.email
```

From code:

```python
from main import run

code = run(["--write", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. Header lines must be folded under 998 characters. On top of that, plus addressing (user+tag) is supported by many providers but not all.

## Getting it

```sh
pip install git+https://github.com/fehoz/gifuzora
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- A valid syntax says nothing about whether the mailbox exists.
- Display names with commas must be quoted.
- Internationalized addresses need SMTPUTF8 support end to end.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed address by address, so size is bounded by disk, not memory.

**Will it modify my email addresses and headers?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Patches with a fixture are easy to merge.

## Notes on email addresses and headers

Header lines must be folded under 998 characters. Plus addressing (user+tag) is supported by many providers but not all. A valid syntax says nothing about whether the mailbox exists. Display names with commas must be quoted. Internationalized addresses need SMTPUTF8 support end to end. The local part is case-sensitive by spec but almost never in practice.

## Sample output

```
faruj [pass] address #1: header lines must be folded under 998 characters
faruj [pass] address #2: plus addressing (user+tag) is supported by many providers bu
faruj [note] address #3: a valid syntax says nothing about whether the mailbox exists
faruj [pass] address #4: display names with commas must be quoted
faruj [repair] address #5: internationalized addresses need SMTPUTF8 support end to end
faruj [repair] address #6: the local part is case-sensitive by spec but almost never in
faruj [pass] address #7: header lines must be folded under 998 characters
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
