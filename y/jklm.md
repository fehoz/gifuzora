# hocav

hocav exists because edns metrics on DNS records kept going wrong in our scripts.

hocav - edns metrics for DNS records, in TypeScript


## Links

- [Releases](https://github.com/fehoz/gifuzora/releases) and [wiki](https://github.com/fehoz/gifuzora/wiki)

## Motivation

Background. TXT records longer than 255 bytes are split into several strings. On top of that, TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## Running it

```sh
npx hocav sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Wildcard records do not match names that exist with other types.
- Trailing dots make a name absolute; without one it may be completed with a search domain.
- SPF allows at most 10 DNS lookups during evaluation.
- A CNAME cannot coexist with other records at the same name.

## Getting it

```sh
npm install github:fehoz/gifuzora
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N records |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on DNS records

TXT records longer than 255 bytes are split into several strings. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. Wildcard records do not match names that exist with other types. Trailing dots make a name absolute; without one it may be completed with a search domain. SPF allows at most 10 DNS lookups during evaluation. A CNAME cannot coexist with other records at the same name.

## Sample output

```
hocav [pass] record #1: TXT records longer than 255 bytes are split into several str
hocav [repair] record #2: TTLs are cached by resolvers, so lowering one takes effect o
hocav [repair] record #3: wildcard records do not match names that exist with other ty
hocav [note] record #4: trailing dots make a name absolute; without one it may be co
hocav [repair] record #5: SPF allows at most 10 DNS lookups during evaluation
hocav [repair] record #6: a CNAME cannot coexist with other records at the same name
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

hocav only handles edns metrics for DNS records. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Scope

hocav only handles edns metrics for DNS records. Anything else is left to other tools.
