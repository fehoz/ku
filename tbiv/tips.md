# mojup

mojup exists because workday verdict on dates and durations kept going wrong in our scripts.

mojup - workday verdict for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/fehoz/ku/releases) and [wiki](https://github.com/fehoz/ku/wiki)

## Motivation

It is easy to assume this is solved. It is not: epoch timestamps can be seconds, milliseconds or microseconds, while time zone abbreviations like CST are ambiguous across regions.

## Getting it

```sh
npm install github:fehoz/ku
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx mojup sample.time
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
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |

## What it catches

- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- The IANA time zone database changes several times a year.
- Leap seconds exist in UTC but most systems ignore them.
- Adding a month to January 31 has no single right answer.

## Questions

**Will it modify my dates and durations?**
No. `--write` creates a separate file and leaves the original alone.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on dates and durations

Epoch timestamps can be seconds, milliseconds or microseconds. Time zone abbreviations like CST are ambiguous across regions. ISO 8601 allows week dates and ordinal dates as well as calendar dates. The IANA time zone database changes several times a year. Leap seconds exist in UTC but most systems ignore them. Adding a month to January 31 has no single right answer.

## Sample output

```
mojup [repair] timestamp #1: epoch timestamps can be seconds, milliseconds or microsecond
mojup [pass] timestamp #2: time zone abbreviations like CST are ambiguous across region
mojup [pass] timestamp #3: ISO 8601 allows week dates and ordinal dates as well as cale
mojup [pass] timestamp #4: the IANA time zone database changes several times a year
mojup [pass] timestamp #5: leap seconds exist in UTC but most systems ignore them
mojup [pass] timestamp #6: adding a month to January 31 has no single right answer
mojup [repair] timestamp #7: epoch timestamps can be seconds, milliseconds or microsecond
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

mojup only handles workday verdict for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
