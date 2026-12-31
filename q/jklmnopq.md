# xudug

xudug exists because inf sweep on TOML files kept going wrong in our scripts.

xudug - inf sweep for TOML files, in Python


## Links

- [Releases](https://github.com/fehoz/ku/releases) and [wiki](https://github.com/fehoz/ku/wiki)

## Motivation

Background. Inline tables cannot span multiple lines in TOML 1.0. On top of that, arrays of tables ([[x]]) and plain arrays look similar but behave differently.

## Running it

```sh
python -m xudug sample.toml
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Local date-times carry no offset and are easy to misread as UTC.
- A table cannot be defined twice, even with the same keys.
- Integers are 64-bit, so larger values must be strings.
- Dotted keys and table headers can define the same table in conflicting ways.

## Getting it

```sh
pip install git+https://github.com/fehoz/ku
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on TOML files

Inline tables cannot span multiple lines in TOML 1.0. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Local date-times carry no offset and are easy to misread as UTC. A table cannot be defined twice, even with the same keys. Integers are 64-bit, so larger values must be strings. Dotted keys and table headers can define the same table in conflicting ways.

## Sample output

```
xudug [note] table #1: inline tables cannot span multiple lines in TOML 1.0
xudug [note] table #2: arrays of tables ([[x]]) and plain arrays look similar but b
xudug [note] table #3: local date-times carry no offset and are easy to misread as 
xudug [pass] table #4: a table cannot be defined twice, even with the same keys
xudug [note] table #5: integers are 64-bit, so larger values must be strings
xudug [repair] table #6: dotted keys and table headers can define the same table in c
xudug [note] table #7: inline tables cannot span multiple lines in TOML 1.0
xudug [pass] table #8: arrays of tables ([[x]]) and plain arrays look similar but b
xudug [repair] table #9: local date-times carry no offset and are easy to misread as 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

xudug only handles inf sweep for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
