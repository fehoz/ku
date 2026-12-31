# hihis

I wrote hihis after the third time directive coverage in YAML documents broke a release; it is one TypeScript file.

hihis - directive coverage for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/fehoz/ku/releases) and [wiki](https://github.com/fehoz/ku/wiki)

## Getting it

```sh
npm install github:fehoz/ku
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx hihis sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N documents |
| `--fail-fast` | stop at the first finding |

## Motivation

Background. Anchors and aliases can expand exponentially (the billion laughs pattern). On top of that, merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.

## What it catches

- Tabs are not allowed for indentation, only spaces.
- A document can hold several streams separated by ---.
- YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.
- The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my YAML documents?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on YAML documents

Anchors and aliases can expand exponentially (the billion laughs pattern). Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. Tabs are not allowed for indentation, only spaces. A document can hold several streams separated by ---. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.

## Sample output

```
hihis [note] document #1: anchors and aliases can expand exponentially (the billion la
hihis [repair] document #2: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
hihis [pass] document #3: tabs are not allowed for indentation, only spaces
hihis [note] document #4: a document can hold several streams separated by ---
hihis [repair] document #5: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
hihis [note] document #6: the Norway problem: unquoted NO, off and y become booleans u
hihis [pass] document #7: anchors and aliases can expand exponentially (the billion la
hihis [pass] document #8: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
hihis [pass] document #9: tabs are not allowed for indentation, only spaces
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
