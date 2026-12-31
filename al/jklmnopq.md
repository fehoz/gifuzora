# huvep

huvep checks measured quantities for calorie lineage problems and prints a short, stable report you can diff in CI.

huvep - calorie lineage for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/fehoz/gifuzora/releases) and [wiki](https://github.com/fehoz/gifuzora/wiki)

## Getting it

```sh
npm install github:fehoz/gifuzora
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx huvep sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N quantitys |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |

## Motivation

Background. US customary and imperial gallons differ by about 20 percent. On top of that, Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## What it catches

- The abbreviation m can mean metre or minute depending on context.
- KB means 1000 bytes and KiB means 1024, and tools mix them freely.
- Floating-point rounding makes repeated unit conversion drift.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my measured quantities?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on measured quantities

US customary and imperial gallons differ by about 20 percent. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. The abbreviation m can mean metre or minute depending on context. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Floating-point rounding makes repeated unit conversion drift. Dimensionless ratios still need a stated base to compare.

## Sample output

```
huvep [repair] quantity #1: US customary and imperial gallons differ by about 20 percent
huvep [note] quantity #2: Fahrenheit-Celsius conversion has an offset, so ratios do no
huvep [repair] quantity #3: the abbreviation m can mean metre or minute depending on con
huvep [repair] quantity #4: kB means 1000 bytes and KiB means 1024, and tools mix them f
huvep [repair] quantity #5: floating-point rounding makes repeated unit conversion drift
huvep [note] quantity #6: dimensionless ratios still need a stated base to compare
huvep [pass] quantity #7: US customary and imperial gallons differ by about 20 percent
huvep [repair] quantity #8: Fahrenheit-Celsius conversion has an offset, so ratios do no
huvep [note] quantity #9: the abbreviation m can mean metre or minute depending on con
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
