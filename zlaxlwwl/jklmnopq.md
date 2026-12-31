# gaqiw

gaqiw exists because zoom measure on geographic coordinates kept going wrong in our scripts.

gaqiw - zoom measure for geographic coordinates, in Python


## Links

- [Releases](https://github.com/fehoz/gifuzora/releases) and [wiki](https://github.com/fehoz/gifuzora/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/gifuzora
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m gaqiw sample.geo
```

From code:

```python
from main import run

code = run(["--write", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N points |
| `-` | read from stdin |

## Motivation

Background. Distance on a sphere is not Euclidean; haversine is the usual approximation. On top of that, polygons that cross the antimeridian need special handling.

## What it catches

- WGS84 and web mercator coordinates look alike but are not interchangeable.
- Ring winding order matters in GeoJSON RFC 7946.
- Degrees-minutes-seconds strings use several symbol conventions.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed point by point, so size is bounded by disk, not memory.


## Helping out

Bug reports with a tiny reproducing point get fixed first.

## Notes on geographic coordinates

Distance on a sphere is not Euclidean; haversine is the usual approximation. Polygons that cross the antimeridian need special handling. WGS84 and web mercator coordinates look alike but are not interchangeable. Ring winding order matters in GeoJSON RFC 7946. Degrees-minutes-seconds strings use several symbol conventions. GeoJSON puts longitude before latitude, the reverse of most maps.

## Sample output

```
gaqiw [note] point #1: distance on a sphere is not Euclidean; haversine is the usua
gaqiw [note] point #2: polygons that cross the antimeridian need special handling
gaqiw [repair] point #3: WGS84 and web mercator coordinates look alike but are not in
gaqiw [note] point #4: ring winding order matters in GeoJSON RFC 7946
gaqiw [repair] point #5: degrees-minutes-seconds strings use several symbol conventio
gaqiw [repair] point #6: GeoJSON puts longitude before latitude, the reverse of most 
gaqiw [note] point #7: distance on a sphere is not Euclidean; haversine is the usua
gaqiw [repair] point #8: polygons that cross the antimeridian need special handling
gaqiw [repair] point #9: WGS84 and web mercator coordinates look alike but are not in
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
