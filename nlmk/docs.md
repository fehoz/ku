# subuz

subuz is a TypeScript utility that inspects dates and durations for elapsed overview issues and returns a precise exit code.

subuz - elapsed overview for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/fehoz/ku/releases) and [wiki](https://github.com/fehoz/ku/wiki)

## Running it

```sh
npx subuz sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. The IANA time zone database changes several times a year. On top of that, epoch timestamps can be seconds, milliseconds or microseconds.

## Getting it

```sh
npm install github:fehoz/ku
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- Leap seconds exist in UTC but most systems ignore them.
- Time zone abbreviations like CST are ambiguous across regions.
- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- Adding a month to January 31 has no single right answer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Malformed timestamps are flagged, not repaired.

## Questions

**Will it modify my dates and durations?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on dates and durations

The IANA time zone database changes several times a year. Epoch timestamps can be seconds, milliseconds or microseconds. Leap seconds exist in UTC but most systems ignore them. Time zone abbreviations like CST are ambiguous across regions. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Adding a month to January 31 has no single right answer.

## Sample output

```
subuz [repair] timestamp #1: the IANA time zone database changes several times a year
subuz [note] timestamp #2: epoch timestamps can be seconds, milliseconds or microsecond
subuz [repair] timestamp #3: leap seconds exist in UTC but most systems ignore them
subuz [note] timestamp #4: time zone abbreviations like CST are ambiguous across region
subuz [pass] timestamp #5: ISO 8601 allows week dates and ordinal dates as well as cale
subuz [pass] timestamp #6: adding a month to January 31 has no single right answer
subuz [pass] timestamp #7: the IANA time zone database changes several times a year
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
