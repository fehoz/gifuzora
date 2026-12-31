# tuhar

tuhar exists because dnskey catalog on DNS records kept going wrong in our scripts.

tuhar - dnskey catalog for DNS records, in TypeScript


## Links

- [Releases](https://github.com/fehoz/gifuzora/releases) and [wiki](https://github.com/fehoz/gifuzora/wiki)

## Getting it

```sh
npm install github:fehoz/gifuzora
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx tuhar sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N records |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |

## Motivation

Background. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. On top of that, wildcard records do not match names that exist with other types.

## What it catches

- TXT records longer than 255 bytes are split into several strings.
- SPF allows at most 10 DNS lookups during evaluation.
- Trailing dots make a name absolute; without one it may be completed with a search domain.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed record by record, so size is bounded by disk, not memory.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on DNS records

TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. Wildcard records do not match names that exist with other types. TXT records longer than 255 bytes are split into several strings. SPF allows at most 10 DNS lookups during evaluation. Trailing dots make a name absolute; without one it may be completed with a search domain. A CNAME cannot coexist with other records at the same name.

## Sample output

```
tuhar [pass] record #1: TTLs are cached by resolvers, so lowering one takes effect o
tuhar [note] record #2: wildcard records do not match names that exist with other ty
tuhar [repair] record #3: TXT records longer than 255 bytes are split into several str
tuhar [pass] record #4: SPF allows at most 10 DNS lookups during evaluation
tuhar [repair] record #5: trailing dots make a name absolute; without one it may be co
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

tuhar only handles dnskey catalog for DNS records. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Scope

tuhar only handles dnskey catalog for DNS records. Anything else is left to other tools.
