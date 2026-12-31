# licuc

licuc is a Python utility that inspects color values for hsla tally issues and returns a precise exit code.

licuc - hsla tally for color values, in Python


## Links

- [Releases](https://github.com/fehoz/gifuzora/releases) and [wiki](https://github.com/fehoz/gifuzora/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/gifuzora
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m licuc sample.color
```

From code:

```python
from main import run

code = run(["--write", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |

## Motivation

Background. WCAG contrast uses relative luminance, not perceived lightness. On top of that, HSL lightness is not perceptually uniform; OKLCH is closer.

## What it catches

- Alpha may be written as 0-1 or as a percentage.
- Named CSS colors differ slightly from X11 names with the same spelling.
- SRGB values are gamma-encoded, so averaging them darkens the result.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed color by color, so size is bounded by disk, not memory.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on color values

WCAG contrast uses relative luminance, not perceived lightness. HSL lightness is not perceptually uniform; OKLCH is closer. Alpha may be written as 0-1 or as a percentage. Named CSS colors differ slightly from X11 names with the same spelling. SRGB values are gamma-encoded, so averaging them darkens the result. Hex colors come in 3, 4, 6 and 8 digit forms.

## Sample output

```
licuc [note] color #1: WCAG contrast uses relative luminance, not perceived lightne
licuc [repair] color #2: HSL lightness is not perceptually uniform; OKLCH is closer
licuc [pass] color #3: alpha may be written as 0-1 or as a percentage
licuc [pass] color #4: named CSS colors differ slightly from X11 names with the sam
licuc [repair] color #5: sRGB values are gamma-encoded, so averaging them darkens the
licuc [note] color #6: hex colors come in 3, 4, 6 and 8 digit forms
licuc [repair] color #7: WCAG contrast uses relative luminance, not perceived lightne
licuc [note] color #8: HSL lightness is not perceptually uniform; OKLCH is closer
licuc [note] color #9: alpha may be written as 0-1 or as a percentage
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
