# haweb

haweb exists because keypath leak on TOML files kept going wrong in our scripts.

haweb - keypath leak for TOML files, in Python


## Links

- [Releases](https://github.com/fehoz/ku/releases) and [wiki](https://github.com/fehoz/ku/wiki)

## Motivation

Background. Integers are 64-bit, so larger values must be strings. On top of that, a table cannot be defined twice, even with the same keys.

## Running it

```sh
python -m haweb sample.toml
```

From code:

```python
from main import run

code = run(["--write", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Dotted keys and table headers can define the same table in conflicting ways.
- Local date-times carry no offset and are easy to misread as UTC.
- Arrays of tables ([[x]]) and plain arrays look similar but behave differently.

## Getting it

```sh
pip install git+https://github.com/fehoz/ku
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N tables |

## Known gaps

Malformed tables are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TOML files

Integers are 64-bit, so larger values must be strings. A table cannot be defined twice, even with the same keys. Dotted keys and table headers can define the same table in conflicting ways. Local date-times carry no offset and are easy to misread as UTC. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Inline tables cannot span multiple lines in TOML 1.0.

## Sample output

```
haweb [pass] table #1: integers are 64-bit, so larger values must be strings
haweb [note] table #2: a table cannot be defined twice, even with the same keys
haweb [note] table #3: dotted keys and table headers can define the same table in c
haweb [pass] table #4: local date-times carry no offset and are easy to misread as 
haweb [repair] table #5: arrays of tables ([[x]]) and plain arrays look similar but b
haweb [repair] table #6: inline tables cannot span multiple lines in TOML 1.0
haweb [repair] table #7: integers are 64-bit, so larger values must be strings
haweb [note] table #8: a table cannot be defined twice, even with the same keys
haweb [repair] table #9: dotted keys and table headers can define the same table in c
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

haweb only handles keypath leak for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
