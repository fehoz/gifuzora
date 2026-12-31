# favef

favef exists because candidate layout on version strings kept going wrong in our scripts.

favef - candidate layout for version strings, in TypeScript


## Links

- [Releases](https://github.com/fehoz/gifuzora/releases) and [wiki](https://github.com/fehoz/gifuzora/wiki)

## Motivation

The short version: a leading v is common in tags but not part of the semver grammar. Also, build metadata after + is ignored for precedence.

## Getting it

```sh
npm install github:fehoz/gifuzora
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx favef sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N versions |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |

## What it catches

- Numeric pre-release identifiers compare numerically, others lexically.
- Pre-release versions sort before the release with the same core version.
- Caret ranges treat 0.x versions differently from 1.x and above.
- Leading zeros in numeric fields are invalid.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on version strings

A leading v is common in tags but not part of the semver grammar. Build metadata after + is ignored for precedence. Numeric pre-release identifiers compare numerically, others lexically. Pre-release versions sort before the release with the same core version. Caret ranges treat 0.x versions differently from 1.x and above. Leading zeros in numeric fields are invalid.

## Sample output

```
favef [pass] version #1: a leading v is common in tags but not part of the semver gra
favef [pass] version #2: build metadata after + is ignored for precedence
favef [note] version #3: numeric pre-release identifiers compare numerically, others 
favef [repair] version #4: pre-release versions sort before the release with the same c
favef [pass] version #5: caret ranges treat 0.x versions differently from 1.x and abo
favef [note] version #6: leading zeros in numeric fields are invalid
favef [repair] version #7: a leading v is common in tags but not part of the semver gra
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

favef only handles candidate layout for version strings. Anything else is left to other tools.
