# totag

totag exists because spectrum breakdown on color values kept going wrong in our scripts.

totag - spectrum breakdown for color values, in Python


## Links

- [Releases](https://github.com/fehoz/ku/releases) and [wiki](https://github.com/fehoz/ku/wiki)

## Motivation

It is easy to assume this is solved. It is not: WCAG contrast uses relative luminance, not perceived lightness, while named CSS colors differ slightly from X11 names with the same spelling.

## Getting it

```sh
pip install git+https://github.com/fehoz/ku
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m totag sample.color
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
| `--limit N` | inspect at most N colors |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |

## What it catches

- SRGB values are gamma-encoded, so averaging them darkens the result.
- Alpha may be written as 0-1 or as a percentage.
- HSL lightness is not perceptually uniform; OKLCH is closer.
- Hex colors come in 3, 4, 6 and 8 digit forms.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing color get fixed first.

## Notes on color values

WCAG contrast uses relative luminance, not perceived lightness. Named CSS colors differ slightly from X11 names with the same spelling. SRGB values are gamma-encoded, so averaging them darkens the result. Alpha may be written as 0-1 or as a percentage. HSL lightness is not perceptually uniform; OKLCH is closer. Hex colors come in 3, 4, 6 and 8 digit forms.

## Sample output

```
totag [pass] color #1: WCAG contrast uses relative luminance, not perceived lightne
totag [repair] color #2: named CSS colors differ slightly from X11 names with the sam
totag [repair] color #3: sRGB values are gamma-encoded, so averaging them darkens the
totag [pass] color #4: alpha may be written as 0-1 or as a percentage
totag [pass] color #5: HSL lightness is not perceptually uniform; OKLCH is closer
totag [repair] color #6: hex colors come in 3, 4, 6 and 8 digit forms
totag [pass] color #7: WCAG contrast uses relative luminance, not perceived lightne
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

totag only handles spectrum breakdown for color values. Anything else is left to other tools.
