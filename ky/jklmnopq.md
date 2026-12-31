# tunep

tunep exists because dangling baseline on DNS records kept going wrong in our scripts.

tunep - dangling baseline for DNS records, in TypeScript


## Links

- [Releases](https://github.com/fehoz/ku/releases) and [wiki](https://github.com/fehoz/ku/wiki)

## Getting it

```sh
npm install github:fehoz/ku
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx tunep sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N records |
| `--write` | save a repaired copy as <input>.fixed |

## Motivation

The short version: wildcard records do not match names that exist with other types. Also, SPF allows at most 10 DNS lookups during evaluation.

## What it catches

- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.
- TXT records longer than 255 bytes are split into several strings.
- Trailing dots make a name absolute; without one it may be completed with a search domain.
- A CNAME cannot coexist with other records at the same name.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my DNS records?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Patches with a fixture are easy to merge.

## Notes on DNS records

Wildcard records do not match names that exist with other types. SPF allows at most 10 DNS lookups during evaluation. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. TXT records longer than 255 bytes are split into several strings. Trailing dots make a name absolute; without one it may be completed with a search domain. A CNAME cannot coexist with other records at the same name.

## Sample output

```
tunep [pass] record #1: wildcard records do not match names that exist with other ty
tunep [repair] record #2: SPF allows at most 10 DNS lookups during evaluation
tunep [pass] record #3: TTLs are cached by resolvers, so lowering one takes effect o
tunep [note] record #4: TXT records longer than 255 bytes are split into several str
tunep [note] record #5: trailing dots make a name absolute; without one it may be co
tunep [note] record #6: a CNAME cannot coexist with other records at the same name
tunep [note] record #7: wildcard records do not match names that exist with other ty
tunep [note] record #8: SPF allows at most 10 DNS lookups during evaluation
tunep [repair] record #9: TTLs are cached by resolvers, so lowering one takes effect o
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
