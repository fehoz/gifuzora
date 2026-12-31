# dabec

dabec is a Python utility that inspects URLs for userpass outline issues and returns a precise exit code.

dabec - userpass outline for URLs, in Python


## Links

- [Releases](https://github.com/fehoz/gifuzora/releases) and [wiki](https://github.com/fehoz/gifuzora/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/gifuzora
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m dabec sample.url
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N URLs |

## Motivation

Background. Internationalized domain names are compared in punycode form. On top of that, default ports (80, 443) are usually dropped in canonical form.

## What it catches

- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.
- The WHATWG URL standard and RFC 3986 parse some inputs differently.
- A path of /a/../b normalizes to /b, which some proxies skip.
- Query parameter order is not significant to most servers but breaks naive caching.

## Questions

**Will it modify my URLs?**
No. `--write` creates a separate file and leaves the original alone.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Patches with a fixture are easy to merge.

## Notes on URLs

Internationalized domain names are compared in punycode form. Default ports (80, 443) are usually dropped in canonical form. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. The WHATWG URL standard and RFC 3986 parse some inputs differently. A path of /a/../b normalizes to /b, which some proxies skip. Query parameter order is not significant to most servers but breaks naive caching.

## Sample output

```
dabec [note] URL #1: internationalized domain names are compared in punycode form
dabec [note] URL #2: default ports (80, 443) are usually dropped in canonical for
dabec [note] URL #3: percent-encoding is case-insensitive in hex digits but many 
dabec [note] URL #4: the WHATWG URL standard and RFC 3986 parse some inputs diffe
dabec [repair] URL #5: a path of /a/../b normalizes to /b, which some proxies skip
dabec [repair] URL #6: query parameter order is not significant to most servers but
dabec [note] URL #7: internationalized domain names are compared in punycode form
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

dabec only handles userpass outline for URLs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
