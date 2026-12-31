# zamuw

I wrote zamuw after the third time lux sanity in measured quantities broke a release; it is one TypeScript file.

zamuw - lux sanity for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/fehoz/gifuzora/releases) and [wiki](https://github.com/fehoz/gifuzora/wiki)

## Running it

```sh
npx zamuw sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. On top of that, dimensionless ratios still need a stated base to compare.

## Getting it

```sh
npm install github:fehoz/gifuzora
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- Floating-point rounding makes repeated unit conversion drift.
- KB means 1000 bytes and KiB means 1024, and tools mix them freely.
- US customary and imperial gallons differ by about 20 percent.
- The abbreviation m can mean metre or minute depending on context.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N quantitys |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Questions

**How big can inputs be?**
Inputs are processed quantity by quantity, so size is bounded by disk, not memory.

**Will it modify my measured quantities?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Patches with a fixture are easy to merge.

## Notes on measured quantities

Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. Dimensionless ratios still need a stated base to compare. Floating-point rounding makes repeated unit conversion drift. KB means 1000 bytes and KiB means 1024, and tools mix them freely. US customary and imperial gallons differ by about 20 percent. The abbreviation m can mean metre or minute depending on context.

## Sample output

```
zamuw [note] quantity #1: Fahrenheit-Celsius conversion has an offset, so ratios do no
zamuw [note] quantity #2: dimensionless ratios still need a stated base to compare
zamuw [pass] quantity #3: floating-point rounding makes repeated unit conversion drift
zamuw [note] quantity #4: kB means 1000 bytes and KiB means 1024, and tools mix them f
zamuw [repair] quantity #5: US customary and imperial gallons differ by about 20 percent
zamuw [pass] quantity #6: the abbreviation m can mean metre or minute depending on con
zamuw [pass] quantity #7: Fahrenheit-Celsius conversion has an offset, so ratios do no
zamuw [note] quantity #8: dimensionless ratios still need a stated base to compare
zamuw [pass] quantity #9: floating-point rounding makes repeated unit conversion drift
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
