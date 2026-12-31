# hibel

hibel checks version strings for majorbump sweep problems and prints a short, stable report you can diff in CI.

hibel - majorbump sweep for version strings, in TypeScript


## Links

- [Releases](https://github.com/fehoz/gifuzora/releases) and [wiki](https://github.com/fehoz/gifuzora/wiki)

## Getting it

```sh
npm install github:fehoz/gifuzora
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx hibel sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N versions |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |

## Motivation

The short version: leading zeros in numeric fields are invalid. Also, caret ranges treat 0.x versions differently from 1.x and above.

## What it catches

- Pre-release versions sort before the release with the same core version.
- A leading v is common in tags but not part of the semver grammar.
- Numeric pre-release identifiers compare numerically, others lexically.
- Build metadata after + is ignored for precedence.

## Questions

**How big can inputs be?**
Inputs are processed version by version, so size is bounded by disk, not memory.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my version strings?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Bug reports with a tiny reproducing version get fixed first.

## Notes on version strings

Leading zeros in numeric fields are invalid. Caret ranges treat 0.x versions differently from 1.x and above. Pre-release versions sort before the release with the same core version. A leading v is common in tags but not part of the semver grammar. Numeric pre-release identifiers compare numerically, others lexically. Build metadata after + is ignored for precedence.

## Sample output

```
hibel [pass] version #1: leading zeros in numeric fields are invalid
hibel [note] version #2: caret ranges treat 0.x versions differently from 1.x and abo
hibel [repair] version #3: pre-release versions sort before the release with the same c
hibel [note] version #4: a leading v is common in tags but not part of the semver gra
hibel [note] version #5: numeric pre-release identifiers compare numerically, others 
hibel [pass] version #6: build metadata after + is ignored for precedence
hibel [pass] version #7: leading zeros in numeric fields are invalid
hibel [pass] version #8: caret ranges treat 0.x versions differently from 1.x and abo
hibel [repair] version #9: pre-release versions sort before the release with the same c
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
