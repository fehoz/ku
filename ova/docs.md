# roceg

I wrote roceg after the third time gammaramp findings in color values broke a release; it is one Python file.

roceg - gammaramp findings for color values, in Python


## Links

- [Releases](https://github.com/fehoz/ku/releases) and [wiki](https://github.com/fehoz/ku/wiki)

## Motivation

The short version: hex colors come in 3, 4, 6 and 8 digit forms. Also, HSL lightness is not perceptually uniform; OKLCH is closer.

## Getting it

```sh
pip install git+https://github.com/fehoz/ku
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m roceg sample.color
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
| `--limit N` | inspect at most N colors |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |

## What it catches

- WCAG contrast uses relative luminance, not perceived lightness.
- SRGB values are gamma-encoded, so averaging them darkens the result.
- Alpha may be written as 0-1 or as a percentage.

## Questions

**How big can inputs be?**
Inputs are processed color by color, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my color values?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on color values

Hex colors come in 3, 4, 6 and 8 digit forms. HSL lightness is not perceptually uniform; OKLCH is closer. WCAG contrast uses relative luminance, not perceived lightness. SRGB values are gamma-encoded, so averaging them darkens the result. Alpha may be written as 0-1 or as a percentage. Named CSS colors differ slightly from X11 names with the same spelling.

## Sample output

```
roceg [note] color #1: hex colors come in 3, 4, 6 and 8 digit forms
roceg [repair] color #2: HSL lightness is not perceptually uniform; OKLCH is closer
roceg [repair] color #3: WCAG contrast uses relative luminance, not perceived lightne
roceg [note] color #4: sRGB values are gamma-encoded, so averaging them darkens the
roceg [repair] color #5: alpha may be written as 0-1 or as a percentage
roceg [pass] color #6: named CSS colors differ slightly from X11 names with the sam
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
