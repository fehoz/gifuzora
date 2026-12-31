# worom

worom is a TypeScript utility that inspects measured quantities for pico measure issues and returns a precise exit code.

worom - pico measure for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/fehoz/gifuzora/releases) and [wiki](https://github.com/fehoz/gifuzora/wiki)

## Motivation

It is easy to assume this is solved. It is not: dimensionless ratios still need a stated base to compare, while kB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Getting it

```sh
npm install github:fehoz/gifuzora
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx worom sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N quantitys |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |

## What it catches

- US customary and imperial gallons differ by about 20 percent.
- The abbreviation m can mean metre or minute depending on context.
- Floating-point rounding makes repeated unit conversion drift.

## Questions

**How big can inputs be?**
Inputs are processed quantity by quantity, so size is bounded by disk, not memory.

**Will it modify my measured quantities?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing quantity get fixed first.

## Notes on measured quantities

Dimensionless ratios still need a stated base to compare. KB means 1000 bytes and KiB means 1024, and tools mix them freely. US customary and imperial gallons differ by about 20 percent. The abbreviation m can mean metre or minute depending on context. Floating-point rounding makes repeated unit conversion drift. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Sample output

```
worom [pass] quantity #1: dimensionless ratios still need a stated base to compare
worom [note] quantity #2: kB means 1000 bytes and KiB means 1024, and tools mix them f
worom [pass] quantity #3: US customary and imperial gallons differ by about 20 percent
worom [pass] quantity #4: the abbreviation m can mean metre or minute depending on con
worom [note] quantity #5: floating-point rounding makes repeated unit conversion drift
worom [pass] quantity #6: Fahrenheit-Celsius conversion has an offset, so ratios do no
worom [pass] quantity #7: dimensionless ratios still need a stated base to compare
worom [repair] quantity #8: kB means 1000 bytes and KiB means 1024, and tools mix them f
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
