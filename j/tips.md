# detos

I wrote detos after the third time stable outline in version strings broke a release; it is one TypeScript file.

detos - stable outline for version strings, in TypeScript


## Links

- [Releases](https://github.com/fehoz/gifuzora/releases) and [wiki](https://github.com/fehoz/gifuzora/wiki)

## Running it

```sh
npx detos sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. Caret ranges treat 0.x versions differently from 1.x and above. On top of that, build metadata after + is ignored for precedence.

## Getting it

```sh
npm install github:fehoz/gifuzora
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- A leading v is common in tags but not part of the semver grammar.
- Numeric pre-release identifiers compare numerically, others lexically.
- Leading zeros in numeric fields are invalid.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N versions |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |

## Known gaps

Speed is secondary to correct, repeatable results.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed version by version, so size is bounded by disk, not memory.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my version strings?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Bug reports with a tiny reproducing version get fixed first.

## Notes on version strings

Caret ranges treat 0.x versions differently from 1.x and above. Build metadata after + is ignored for precedence. A leading v is common in tags but not part of the semver grammar. Numeric pre-release identifiers compare numerically, others lexically. Leading zeros in numeric fields are invalid. Pre-release versions sort before the release with the same core version.

## Sample output

```
detos [pass] version #1: caret ranges treat 0.x versions differently from 1.x and abo
detos [note] version #2: build metadata after + is ignored for precedence
detos [repair] version #3: a leading v is common in tags but not part of the semver gra
detos [note] version #4: numeric pre-release identifiers compare numerically, others 
detos [repair] version #5: leading zeros in numeric fields are invalid
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

detos only handles stable outline for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
