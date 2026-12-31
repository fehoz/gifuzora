# fodul

fodul is a Python utility that inspects Dockerfiles for readonly review issues and returns a precise exit code.

fodul - readonly review for Dockerfiles, in Python


## Links

- [Releases](https://github.com/fehoz/gifuzora/releases) and [wiki](https://github.com/fehoz/gifuzora/wiki)

## Running it

```sh
python -m fodul sample.docker
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. The latest tag is mutable and breaks reproducible builds. On top of that, shell-form CMD runs under /bin/sh -c and does not receive signals directly.

## Getting it

```sh
pip install git+https://github.com/fehoz/gifuzora
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.
- A .dockerignore file controls what reaches the build context.
- Build arguments declared before FROM are only visible to FROM lines.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N instructions |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Questions

**Will it modify my Dockerfiles?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Bug reports with a tiny reproducing instruction get fixed first.

## Notes on Dockerfiles

The latest tag is mutable and breaks reproducible builds. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. A .dockerignore file controls what reaches the build context. Build arguments declared before FROM are only visible to FROM lines. ADD auto-extracts local tar archives while COPY does not.

## Sample output

```
fodul [repair] instruction #1: the latest tag is mutable and breaks reproducible builds
fodul [repair] instruction #2: shell-form CMD runs under /bin/sh -c and does not receive si
fodul [note] instruction #3: each RUN line creates a layer, so cleanup in a later line do
fodul [note] instruction #4: a .dockerignore file controls what reaches the build context
fodul [pass] instruction #5: build arguments declared before FROM are only visible to FRO
fodul [note] instruction #6: ADD auto-extracts local tar archives while COPY does not
fodul [repair] instruction #7: the latest tag is mutable and breaks reproducible builds
fodul [repair] instruction #8: shell-form CMD runs under /bin/sh -c and does not receive si
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
