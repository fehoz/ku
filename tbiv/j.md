# xadit

I wrote xadit after the third time exponent rubric in TOML files broke a release; it is one Python file.

xadit - exponent rubric for TOML files, in Python


## Links

- [Releases](https://github.com/fehoz/ku/releases) and [wiki](https://github.com/fehoz/ku/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/ku
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m xadit sample.toml
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |

## Motivation

It is easy to assume this is solved. It is not: a table cannot be defined twice, even with the same keys, while arrays of tables ([[x]]) and plain arrays look similar but behave differently.

## What it catches

- Inline tables cannot span multiple lines in TOML 1.0.
- Integers are 64-bit, so larger values must be strings.
- Dotted keys and table headers can define the same table in conflicting ways.

## Questions

**How big can inputs be?**
Inputs are processed table by table, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TOML files

A table cannot be defined twice, even with the same keys. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Inline tables cannot span multiple lines in TOML 1.0. Integers are 64-bit, so larger values must be strings. Dotted keys and table headers can define the same table in conflicting ways. Local date-times carry no offset and are easy to misread as UTC.

## Sample output

```
xadit [repair] table #1: a table cannot be defined twice, even with the same keys
xadit [note] table #2: arrays of tables ([[x]]) and plain arrays look similar but b
xadit [pass] table #3: inline tables cannot span multiple lines in TOML 1.0
xadit [pass] table #4: integers are 64-bit, so larger values must be strings
xadit [pass] table #5: dotted keys and table headers can define the same table in c
xadit [pass] table #6: local date-times carry no offset and are easy to misread as 
xadit [repair] table #7: a table cannot be defined twice, even with the same keys
xadit [pass] table #8: arrays of tables ([[x]]) and plain arrays look similar but b
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

xadit only handles exponent rubric for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
