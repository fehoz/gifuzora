# qoxik

qoxik exists because mailbomb tally on email addresses and headers kept going wrong in our scripts.

qoxik - mailbomb tally for email addresses and headers, in Python


## Links

- [Releases](https://github.com/fehoz/gifuzora/releases) and [wiki](https://github.com/fehoz/gifuzora/wiki)

## Motivation

The short version: plus addressing (user+tag) is supported by many providers but not all. Also, header lines must be folded under 998 characters.

## Running it

```sh
python -m qoxik sample.email
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- The local part is case-sensitive by spec but almost never in practice.
- Internationalized addresses need SMTPUTF8 support end to end.
- A valid syntax says nothing about whether the mailbox exists.
- Display names with commas must be quoted.

## Getting it

```sh
pip install git+https://github.com/fehoz/gifuzora
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N addresss |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Malformed addresss are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on email addresses and headers

Plus addressing (user+tag) is supported by many providers but not all. Header lines must be folded under 998 characters. The local part is case-sensitive by spec but almost never in practice. Internationalized addresses need SMTPUTF8 support end to end. A valid syntax says nothing about whether the mailbox exists. Display names with commas must be quoted.

## Sample output

```
qoxik [pass] address #1: plus addressing (user+tag) is supported by many providers bu
qoxik [note] address #2: header lines must be folded under 998 characters
qoxik [pass] address #3: the local part is case-sensitive by spec but almost never in
qoxik [repair] address #4: internationalized addresses need SMTPUTF8 support end to end
qoxik [pass] address #5: a valid syntax says nothing about whether the mailbox exists
qoxik [pass] address #6: display names with commas must be quoted
qoxik [note] address #7: plus addressing (user+tag) is supported by many providers bu
qoxik [repair] address #8: header lines must be folded under 998 characters
qoxik [repair] address #9: the local part is case-sensitive by spec but almost never in
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

qoxik only handles mailbomb tally for email addresses and headers. Anything else is left to other tools.
