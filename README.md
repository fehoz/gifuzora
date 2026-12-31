# lebit

I wrote lebit after the third time gmt coverage in dates and durations broke a release; it is one TypeScript file.

lebit - gmt coverage for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/fehoz/gifuzora/releases) and [wiki](https://github.com/fehoz/gifuzora/wiki)

## Motivation

Background. ISO 8601 allows week dates and ordinal dates as well as calendar dates. On top of that, the IANA time zone database changes several times a year.

## Running it

```sh
npx lebit sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Leap seconds exist in UTC but most systems ignore them.
- Epoch timestamps can be seconds, milliseconds or microseconds.
- Time zone abbreviations like CST are ambiguous across regions.
- Adding a month to January 31 has no single right answer.

## Getting it

```sh
npm install github:fehoz/gifuzora
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N timestamps |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on dates and durations

ISO 8601 allows week dates and ordinal dates as well as calendar dates. The IANA time zone database changes several times a year. Leap seconds exist in UTC but most systems ignore them. Epoch timestamps can be seconds, milliseconds or microseconds. Time zone abbreviations like CST are ambiguous across regions. Adding a month to January 31 has no single right answer.

## Sample output

```
lebit [repair] timestamp #1: ISO 8601 allows week dates and ordinal dates as well as cale
lebit [pass] timestamp #2: the IANA time zone database changes several times a year
lebit [repair] timestamp #3: leap seconds exist in UTC but most systems ignore them
lebit [repair] timestamp #4: epoch timestamps can be seconds, milliseconds or microsecond
lebit [repair] timestamp #5: time zone abbreviations like CST are ambiguous across region
lebit [pass] timestamp #6: adding a month to January 31 has no single right answer
lebit [repair] timestamp #7: ISO 8601 allows week dates and ordinal dates as well as cale
lebit [repair] timestamp #8: the IANA time zone database changes several times a year
lebit [pass] timestamp #9: leap seconds exist in UTC but most systems ignore them
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
