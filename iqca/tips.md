# rujev

rujev exists because isoweek assay on dates and durations kept going wrong in our scripts.

rujev - isoweek assay for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/fehoz/ku/releases) and [wiki](https://github.com/fehoz/ku/wiki)

## Motivation

The short version: time zone abbreviations like CST are ambiguous across regions. Also, adding a month to January 31 has no single right answer.

## Running it

```sh
npx rujev sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Epoch timestamps can be seconds, milliseconds or microseconds.
- Leap seconds exist in UTC but most systems ignore them.
- The IANA time zone database changes several times a year.

## Getting it

```sh
npm install github:fehoz/ku
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on dates and durations

Time zone abbreviations like CST are ambiguous across regions. Adding a month to January 31 has no single right answer. Epoch timestamps can be seconds, milliseconds or microseconds. Leap seconds exist in UTC but most systems ignore them. The IANA time zone database changes several times a year. ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Sample output

```
rujev [pass] timestamp #1: time zone abbreviations like CST are ambiguous across region
rujev [note] timestamp #2: adding a month to January 31 has no single right answer
rujev [note] timestamp #3: epoch timestamps can be seconds, milliseconds or microsecond
rujev [pass] timestamp #4: leap seconds exist in UTC but most systems ignore them
rujev [pass] timestamp #5: the IANA time zone database changes several times a year
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

rujev only handles isoweek assay for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Support

Open an issue with the smallest timestamp that shows the problem, the exact command you ran and the output you expected. Reports with a failing input are fixed first.
