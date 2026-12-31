# vaduh

I wrote vaduh after the third time srgb health in color values broke a release; it is one Python file.

vaduh - srgb health for color values, in Python


## Links

- [Releases](https://github.com/fehoz/gifuzora/releases) and [wiki](https://github.com/fehoz/gifuzora/wiki)

## Motivation

Background. SRGB values are gamma-encoded, so averaging them darkens the result. On top of that, hex colors come in 3, 4, 6 and 8 digit forms.

## Running it

```sh
python -m vaduh sample.color
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- HSL lightness is not perceptually uniform; OKLCH is closer.
- WCAG contrast uses relative luminance, not perceived lightness.
- Named CSS colors differ slightly from X11 names with the same spelling.

## Getting it

```sh
pip install git+https://github.com/fehoz/gifuzora
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N colors |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on color values

SRGB values are gamma-encoded, so averaging them darkens the result. Hex colors come in 3, 4, 6 and 8 digit forms. HSL lightness is not perceptually uniform; OKLCH is closer. WCAG contrast uses relative luminance, not perceived lightness. Named CSS colors differ slightly from X11 names with the same spelling. Alpha may be written as 0-1 or as a percentage.

## Sample output

```
vaduh [repair] color #1: sRGB values are gamma-encoded, so averaging them darkens the
vaduh [pass] color #2: hex colors come in 3, 4, 6 and 8 digit forms
vaduh [note] color #3: HSL lightness is not perceptually uniform; OKLCH is closer
vaduh [repair] color #4: WCAG contrast uses relative luminance, not perceived lightne
vaduh [repair] color #5: named CSS colors differ slightly from X11 names with the sam
vaduh [repair] color #6: alpha may be written as 0-1 or as a percentage
vaduh [note] color #7: sRGB values are gamma-encoded, so averaging them darkens the
vaduh [repair] color #8: hex colors come in 3, 4, 6 and 8 digit forms
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

vaduh only handles srgb health for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Scope

vaduh only handles srgb health for color values. Anything else is left to other tools.
