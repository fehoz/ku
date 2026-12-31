# sofig

sofig exists because rfc3339 inventory on dates and durations kept going wrong in our scripts.

sofig - rfc3339 inventory for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/fehoz/ku/releases) and [wiki](https://github.com/fehoz/ku/wiki)

## Getting it

```sh
npm install github:fehoz/ku
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx sofig sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N timestamps |
| `--write` | save a repaired copy as <input>.fixed |

## Motivation

It is easy to assume this is solved. It is not: adding a month to January 31 has no single right answer, while ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## What it catches

- Epoch timestamps can be seconds, milliseconds or microseconds.
- The IANA time zone database changes several times a year.
- Time zone abbreviations like CST are ambiguous across regions.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed timestamp by timestamp, so size is bounded by disk, not memory.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on dates and durations

Adding a month to January 31 has no single right answer. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Epoch timestamps can be seconds, milliseconds or microseconds. The IANA time zone database changes several times a year. Time zone abbreviations like CST are ambiguous across regions. Leap seconds exist in UTC but most systems ignore them.

## Sample output

```
sofig [repair] timestamp #1: adding a month to January 31 has no single right answer
sofig [repair] timestamp #2: ISO 8601 allows week dates and ordinal dates as well as cale
sofig [pass] timestamp #3: epoch timestamps can be seconds, milliseconds or microsecond
sofig [pass] timestamp #4: the IANA time zone database changes several times a year
sofig [note] timestamp #5: time zone abbreviations like CST are ambiguous across region
sofig [pass] timestamp #6: leap seconds exist in UTC but most systems ignore them
sofig [repair] timestamp #7: adding a month to January 31 has no single right answer
sofig [repair] timestamp #8: ISO 8601 allows week dates and ordinal dates as well as cale
sofig [note] timestamp #9: epoch timestamps can be seconds, milliseconds or microsecond
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
