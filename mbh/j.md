# lezis

lezis checks DNS records for afsdb grade problems and prints a short, stable report you can diff in CI.

lezis - afsdb grade for DNS records, in TypeScript


## Links

- [Releases](https://github.com/fehoz/gifuzora/releases) and [wiki](https://github.com/fehoz/gifuzora/wiki)

## Motivation

The short version: TXT records longer than 255 bytes are split into several strings. Also, trailing dots make a name absolute; without one it may be completed with a search domain.

## Running it

```sh
npx lezis sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.
- A CNAME cannot coexist with other records at the same name.
- Wildcard records do not match names that exist with other types.
- SPF allows at most 10 DNS lookups during evaluation.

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
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on DNS records

TXT records longer than 255 bytes are split into several strings. Trailing dots make a name absolute; without one it may be completed with a search domain. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. A CNAME cannot coexist with other records at the same name. Wildcard records do not match names that exist with other types. SPF allows at most 10 DNS lookups during evaluation.

## Sample output

```
lezis [note] record #1: TXT records longer than 255 bytes are split into several str
lezis [note] record #2: trailing dots make a name absolute; without one it may be co
lezis [repair] record #3: TTLs are cached by resolvers, so lowering one takes effect o
lezis [repair] record #4: a CNAME cannot coexist with other records at the same name
lezis [repair] record #5: wildcard records do not match names that exist with other ty
lezis [pass] record #6: SPF allows at most 10 DNS lookups during evaluation
lezis [note] record #7: TXT records longer than 255 bytes are split into several str
lezis [repair] record #8: trailing dots make a name absolute; without one it may be co
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

lezis only handles afsdb grade for DNS records. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
