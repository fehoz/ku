# dacem

I wrote dacem after the third time mile coverage in measured quantities broke a release; it is one TypeScript file.

dacem - mile coverage for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/fehoz/ku/releases) and [wiki](https://github.com/fehoz/ku/wiki)

## Getting it

```sh
npm install github:fehoz/ku
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx dacem sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N quantitys |

## Motivation

The short version: the abbreviation m can mean metre or minute depending on context. Also, kB means 1000 bytes and KiB means 1024, and tools mix them freely.

## What it catches

- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- US customary and imperial gallons differ by about 20 percent.
- Floating-point rounding makes repeated unit conversion drift.
- Dimensionless ratios still need a stated base to compare.

## Questions

**Will it modify my measured quantities?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on measured quantities

The abbreviation m can mean metre or minute depending on context. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. US customary and imperial gallons differ by about 20 percent. Floating-point rounding makes repeated unit conversion drift. Dimensionless ratios still need a stated base to compare.

## Sample output

```
dacem [note] quantity #1: the abbreviation m can mean metre or minute depending on con
dacem [note] quantity #2: kB means 1000 bytes and KiB means 1024, and tools mix them f
dacem [note] quantity #3: Fahrenheit-Celsius conversion has an offset, so ratios do no
dacem [repair] quantity #4: US customary and imperial gallons differ by about 20 percent
dacem [note] quantity #5: floating-point rounding makes repeated unit conversion drift
dacem [pass] quantity #6: dimensionless ratios still need a stated base to compare
dacem [note] quantity #7: the abbreviation m can mean metre or minute depending on con
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
