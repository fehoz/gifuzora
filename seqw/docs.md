# viwom

viwom exists because rdata breakdown on DNS records kept going wrong in our scripts.

viwom - rdata breakdown for DNS records, in TypeScript


## Links

- [Releases](https://github.com/fehoz/gifuzora/releases) and [wiki](https://github.com/fehoz/gifuzora/wiki)

## Motivation

The short version: SPF allows at most 10 DNS lookups during evaluation. Also, TXT records longer than 255 bytes are split into several strings.

## Running it

```sh
npx viwom sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A CNAME cannot coexist with other records at the same name.
- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.
- Wildcard records do not match names that exist with other types.

## Getting it

```sh
npm install github:fehoz/gifuzora
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N records |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on DNS records

SPF allows at most 10 DNS lookups during evaluation. TXT records longer than 255 bytes are split into several strings. A CNAME cannot coexist with other records at the same name. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. Wildcard records do not match names that exist with other types. Trailing dots make a name absolute; without one it may be completed with a search domain.

## Sample output

```
viwom [note] record #1: SPF allows at most 10 DNS lookups during evaluation
viwom [pass] record #2: TXT records longer than 255 bytes are split into several str
viwom [repair] record #3: a CNAME cannot coexist with other records at the same name
viwom [repair] record #4: TTLs are cached by resolvers, so lowering one takes effect o
viwom [pass] record #5: wildcard records do not match names that exist with other ty
viwom [pass] record #6: trailing dots make a name absolute; without one it may be co
viwom [note] record #7: SPF allows at most 10 DNS lookups during evaluation
viwom [note] record #8: TXT records longer than 255 bytes are split into several str
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

viwom only handles rdata breakdown for DNS records. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Scope

viwom only handles rdata breakdown for DNS records. Anything else is left to other tools.
