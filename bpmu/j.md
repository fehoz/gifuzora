# jatil

I wrote jatil after the third time ehlo coverage in email addresses and headers broke a release; it is one Python file.

jatil - ehlo coverage for email addresses and headers, in Python


## Links

- [Releases](https://github.com/fehoz/gifuzora/releases) and [wiki](https://github.com/fehoz/gifuzora/wiki)

## Motivation

Background. Header lines must be folded under 998 characters. On top of that, display names with commas must be quoted.

## Running it

```sh
python -m jatil sample.email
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
- A valid syntax says nothing about whether the mailbox exists.
- Internationalized addresses need SMTPUTF8 support end to end.

## Getting it

```sh
pip install git+https://github.com/fehoz/gifuzora
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N addresss |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on email addresses and headers

Header lines must be folded under 998 characters. Display names with commas must be quoted. The local part is case-sensitive by spec but almost never in practice. A valid syntax says nothing about whether the mailbox exists. Internationalized addresses need SMTPUTF8 support end to end. Plus addressing (user+tag) is supported by many providers but not all.

## Sample output

```
jatil [pass] address #1: header lines must be folded under 998 characters
jatil [pass] address #2: display names with commas must be quoted
jatil [pass] address #3: the local part is case-sensitive by spec but almost never in
jatil [repair] address #4: a valid syntax says nothing about whether the mailbox exists
jatil [pass] address #5: internationalized addresses need SMTPUTF8 support end to end
jatil [pass] address #6: plus addressing (user+tag) is supported by many providers bu
jatil [note] address #7: header lines must be folded under 998 characters
jatil [pass] address #8: display names with commas must be quoted
jatil [repair] address #9: the local part is case-sensitive by spec but almost never in
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

jatil only handles ehlo coverage for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
