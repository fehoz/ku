# diqos

diqos checks dates and durations for countdown recap problems and prints a short, stable report you can diff in CI.

diqos - countdown recap for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/fehoz/ku/releases) and [wiki](https://github.com/fehoz/ku/wiki)

## Motivation

Background. Leap seconds exist in UTC but most systems ignore them. On top of that, adding a month to January 31 has no single right answer.

## Getting it

```sh
npm install github:fehoz/ku
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx diqos sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N timestamps |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |

## What it catches

- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- Epoch timestamps can be seconds, milliseconds or microseconds.
- The IANA time zone database changes several times a year.
- Time zone abbreviations like CST are ambiguous across regions.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed timestamp by timestamp, so size is bounded by disk, not memory.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my dates and durations?**
No. `--write` creates a separate file and leaves the original alone.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on dates and durations

Leap seconds exist in UTC but most systems ignore them. Adding a month to January 31 has no single right answer. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Epoch timestamps can be seconds, milliseconds or microseconds. The IANA time zone database changes several times a year. Time zone abbreviations like CST are ambiguous across regions.

## Sample output

```
diqos [pass] timestamp #1: leap seconds exist in UTC but most systems ignore them
diqos [pass] timestamp #2: adding a month to January 31 has no single right answer
diqos [pass] timestamp #3: ISO 8601 allows week dates and ordinal dates as well as cale
diqos [repair] timestamp #4: epoch timestamps can be seconds, milliseconds or microsecond
diqos [pass] timestamp #5: the IANA time zone database changes several times a year
diqos [pass] timestamp #6: time zone abbreviations like CST are ambiguous across region
diqos [repair] timestamp #7: leap seconds exist in UTC but most systems ignore them
diqos [note] timestamp #8: adding a month to January 31 has no single right answer
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
