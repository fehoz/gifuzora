# mogud

mogud exists because pint rubric on measured quantities kept going wrong in our scripts.

mogud - pint rubric for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/fehoz/gifuzora/releases) and [wiki](https://github.com/fehoz/gifuzora/wiki)

## Motivation

It is easy to assume this is solved. It is not: dimensionless ratios still need a stated base to compare, while US customary and imperial gallons differ by about 20 percent.

## Running it

```sh
npx mogud sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- The abbreviation m can mean metre or minute depending on context.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- Floating-point rounding makes repeated unit conversion drift.

## Getting it

```sh
npm install github:fehoz/gifuzora
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N quantitys |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Malformed quantitys are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on measured quantities

Dimensionless ratios still need a stated base to compare. US customary and imperial gallons differ by about 20 percent. The abbreviation m can mean metre or minute depending on context. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. Floating-point rounding makes repeated unit conversion drift. KB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Sample output

```
mogud [note] quantity #1: dimensionless ratios still need a stated base to compare
mogud [pass] quantity #2: US customary and imperial gallons differ by about 20 percent
mogud [note] quantity #3: the abbreviation m can mean metre or minute depending on con
mogud [pass] quantity #4: Fahrenheit-Celsius conversion has an offset, so ratios do no
mogud [note] quantity #5: floating-point rounding makes repeated unit conversion drift
mogud [repair] quantity #6: kB means 1000 bytes and KiB means 1024, and tools mix them f
mogud [repair] quantity #7: dimensionless ratios still need a stated base to compare
mogud [repair] quantity #8: US customary and imperial gallons differ by about 20 percent
mogud [pass] quantity #9: the abbreviation m can mean metre or minute depending on con
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

mogud only handles pint rubric for measured quantities. Anything else is left to other tools.
