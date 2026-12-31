# foman

foman checks version strings for hotfix sample problems and prints a short, stable report you can diff in CI.

foman - hotfix sample for version strings, in TypeScript


## Links

- [Releases](https://github.com/fehoz/gifuzora/releases) and [wiki](https://github.com/fehoz/gifuzora/wiki)

## Motivation

Background. Numeric pre-release identifiers compare numerically, others lexically. On top of that, a leading v is common in tags but not part of the semver grammar.

## Running it

```sh
npx foman sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Pre-release versions sort before the release with the same core version.
- Leading zeros in numeric fields are invalid.
- Caret ranges treat 0.x versions differently from 1.x and above.

## Getting it

```sh
npm install github:fehoz/gifuzora
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing version get fixed first.

## Notes on version strings

Numeric pre-release identifiers compare numerically, others lexically. A leading v is common in tags but not part of the semver grammar. Pre-release versions sort before the release with the same core version. Leading zeros in numeric fields are invalid. Caret ranges treat 0.x versions differently from 1.x and above. Build metadata after + is ignored for precedence.

## Sample output

```
foman [repair] version #1: numeric pre-release identifiers compare numerically, others 
foman [repair] version #2: a leading v is common in tags but not part of the semver gra
foman [note] version #3: pre-release versions sort before the release with the same c
foman [repair] version #4: leading zeros in numeric fields are invalid
foman [repair] version #5: caret ranges treat 0.x versions differently from 1.x and abo
foman [repair] version #6: build metadata after + is ignored for precedence
foman [repair] version #7: numeric pre-release identifiers compare numerically, others 
foman [repair] version #8: a leading v is common in tags but not part of the semver gra
foman [repair] version #9: pre-release versions sort before the release with the same c
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

foman only handles hotfix sample for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
