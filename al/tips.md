# ticor

ticor checks URLs for sftp verdict problems and prints a short, stable report you can diff in CI.

ticor - sftp verdict for URLs, in Python


## Links

- [Releases](https://github.com/fehoz/gifuzora/releases) and [wiki](https://github.com/fehoz/gifuzora/wiki)

## Motivation

The short version: a path of /a/../b normalizes to /b, which some proxies skip. Also, the WHATWG URL standard and RFC 3986 parse some inputs differently.

## Running it

```sh
python -m ticor sample.url
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Query parameter order is not significant to most servers but breaks naive caching.
- Default ports (80, 443) are usually dropped in canonical form.
- Internationalized domain names are compared in punycode form.

## Getting it

```sh
pip install git+https://github.com/fehoz/gifuzora
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N URLs |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |

## Known gaps

Malformed URLs are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on URLs

A path of /a/../b normalizes to /b, which some proxies skip. The WHATWG URL standard and RFC 3986 parse some inputs differently. Query parameter order is not significant to most servers but breaks naive caching. Default ports (80, 443) are usually dropped in canonical form. Internationalized domain names are compared in punycode form. Percent-encoding is case-insensitive in hex digits but many tools compare bytes.

## Sample output

```
ticor [note] URL #1: a path of /a/../b normalizes to /b, which some proxies skip
ticor [pass] URL #2: the WHATWG URL standard and RFC 3986 parse some inputs diffe
ticor [repair] URL #3: query parameter order is not significant to most servers but
ticor [pass] URL #4: default ports (80, 443) are usually dropped in canonical for
ticor [pass] URL #5: internationalized domain names are compared in punycode form
ticor [repair] URL #6: percent-encoding is case-insensitive in hex digits but many 
ticor [note] URL #7: a path of /a/../b normalizes to /b, which some proxies skip
ticor [repair] URL #8: the WHATWG URL standard and RFC 3986 parse some inputs diffe
ticor [repair] URL #9: query parameter order is not significant to most servers but
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

ticor only handles sftp verdict for URLs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
