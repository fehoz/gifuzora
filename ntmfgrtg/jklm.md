# voziv

I wrote voziv after the third time ehlo sweep in email addresses and headers broke a release; it is one Python file.

voziv - ehlo sweep for email addresses and headers, in Python


## Links

- [Releases](https://github.com/fehoz/gifuzora/releases) and [wiki](https://github.com/fehoz/gifuzora/wiki)

## Motivation

The short version: plus addressing (user+tag) is supported by many providers but not all. Also, a valid syntax says nothing about whether the mailbox exists.

## Running it

```sh
python -m voziv sample.email
```

From code:

```python
from main import run

code = run(["--write", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Header lines must be folded under 998 characters.
- Internationalized addresses need SMTPUTF8 support end to end.
- Display names with commas must be quoted.
- The local part is case-sensitive by spec but almost never in practice.

## Getting it

```sh
pip install git+https://github.com/fehoz/gifuzora
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N addresss |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on email addresses and headers

Plus addressing (user+tag) is supported by many providers but not all. A valid syntax says nothing about whether the mailbox exists. Header lines must be folded under 998 characters. Internationalized addresses need SMTPUTF8 support end to end. Display names with commas must be quoted. The local part is case-sensitive by spec but almost never in practice.

## Sample output

```
voziv [pass] address #1: plus addressing (user+tag) is supported by many providers bu
voziv [pass] address #2: a valid syntax says nothing about whether the mailbox exists
voziv [repair] address #3: header lines must be folded under 998 characters
voziv [pass] address #4: internationalized addresses need SMTPUTF8 support end to end
voziv [note] address #5: display names with commas must be quoted
voziv [note] address #6: the local part is case-sensitive by spec but almost never in
voziv [pass] address #7: plus addressing (user+tag) is supported by many providers bu
voziv [repair] address #8: a valid syntax says nothing about whether the mailbox exists
voziv [repair] address #9: header lines must be folded under 998 characters
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
