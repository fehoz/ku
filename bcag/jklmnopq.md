# qevar

qevar is a TypeScript utility that inspects version strings for patchlevel listing issues and returns a precise exit code.

qevar - patchlevel listing for version strings, in TypeScript


## Links

- [Releases](https://github.com/fehoz/ku/releases) and [wiki](https://github.com/fehoz/ku/wiki)

## Motivation

Background. A leading v is common in tags but not part of the semver grammar. On top of that, numeric pre-release identifiers compare numerically, others lexically.

## Running it

```sh
npx qevar sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Leading zeros in numeric fields are invalid.
- Build metadata after + is ignored for precedence.
- Pre-release versions sort before the release with the same core version.

## Getting it

```sh
npm install github:fehoz/ku
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N versions |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on version strings

A leading v is common in tags but not part of the semver grammar. Numeric pre-release identifiers compare numerically, others lexically. Leading zeros in numeric fields are invalid. Build metadata after + is ignored for precedence. Pre-release versions sort before the release with the same core version. Caret ranges treat 0.x versions differently from 1.x and above.

## Sample output

```
qevar [pass] version #1: a leading v is common in tags but not part of the semver gra
qevar [repair] version #2: numeric pre-release identifiers compare numerically, others 
qevar [note] version #3: leading zeros in numeric fields are invalid
qevar [repair] version #4: build metadata after + is ignored for precedence
qevar [pass] version #5: pre-release versions sort before the release with the same c
qevar [note] version #6: caret ranges treat 0.x versions differently from 1.x and abo
qevar [note] version #7: a leading v is common in tags but not part of the semver gra
qevar [repair] version #8: numeric pre-release identifiers compare numerically, others 
qevar [pass] version #9: leading zeros in numeric fields are invalid
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

qevar only handles patchlevel listing for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
