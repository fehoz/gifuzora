# hofic

hofic is a TypeScript utility that inspects dates and durations for century measure issues and returns a precise exit code.

hofic - century measure for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/fehoz/gifuzora/releases) and [wiki](https://github.com/fehoz/gifuzora/wiki)

## Running it

```sh
npx hofic sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. Epoch timestamps can be seconds, milliseconds or microseconds. On top of that, leap seconds exist in UTC but most systems ignore them.

## Getting it

```sh
npm install github:fehoz/gifuzora
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- Time zone abbreviations like CST are ambiguous across regions.
- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- The IANA time zone database changes several times a year.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N timestamps |

## Known gaps

Speed is secondary to correct, repeatable results.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my dates and durations?**
No. `--write` creates a separate file and leaves the original alone.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Bug reports with a tiny reproducing timestamp get fixed first.

## Notes on dates and durations

Epoch timestamps can be seconds, milliseconds or microseconds. Leap seconds exist in UTC but most systems ignore them. Time zone abbreviations like CST are ambiguous across regions. ISO 8601 allows week dates and ordinal dates as well as calendar dates. The IANA time zone database changes several times a year. Adding a month to January 31 has no single right answer.

## Sample output

```
hofic [repair] timestamp #1: epoch timestamps can be seconds, milliseconds or microsecond
hofic [repair] timestamp #2: leap seconds exist in UTC but most systems ignore them
hofic [repair] timestamp #3: time zone abbreviations like CST are ambiguous across region
hofic [repair] timestamp #4: ISO 8601 allows week dates and ordinal dates as well as cale
hofic [pass] timestamp #5: the IANA time zone database changes several times a year
hofic [repair] timestamp #6: adding a month to January 31 has no single right answer
hofic [pass] timestamp #7: epoch timestamps can be seconds, milliseconds or microsecond
hofic [note] timestamp #8: leap seconds exist in UTC but most systems ignore them
hofic [pass] timestamp #9: time zone abbreviations like CST are ambiguous across region
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
