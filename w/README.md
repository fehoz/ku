# quzol

quzol is a TypeScript utility that inspects YAML documents for recursion sweep issues and returns a precise exit code.

quzol - recursion sweep for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/fehoz/ku/releases) and [wiki](https://github.com/fehoz/ku/wiki)

## Motivation

It is easy to assume this is solved. It is not: a document can hold several streams separated by ---, while merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.

## Running it

```sh
npx quzol sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Anchors and aliases can expand exponentially (the billion laughs pattern).
- The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.
- YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.

## Getting it

```sh
npm install github:fehoz/ku
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing document get fixed first.

## Notes on YAML documents

A document can hold several streams separated by ---. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. Anchors and aliases can expand exponentially (the billion laughs pattern). The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. Tabs are not allowed for indentation, only spaces.

## Sample output

```
quzol [repair] document #1: a document can hold several streams separated by ---
quzol [pass] document #2: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
quzol [repair] document #3: anchors and aliases can expand exponentially (the billion la
quzol [note] document #4: the Norway problem: unquoted NO, off and y become booleans u
quzol [note] document #5: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
quzol [repair] document #6: tabs are not allowed for indentation, only spaces
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

quzol only handles recursion sweep for YAML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
