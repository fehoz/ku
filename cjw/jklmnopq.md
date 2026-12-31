# ficib

ficib is a TypeScript utility that inspects DNS records for csync baseline issues and returns a precise exit code.

ficib - csync baseline for DNS records, in TypeScript


## Links

- [Releases](https://github.com/fehoz/ku/releases) and [wiki](https://github.com/fehoz/ku/wiki)

## Motivation

The short version: wildcard records do not match names that exist with other types. Also, SPF allows at most 10 DNS lookups during evaluation.

## Getting it

```sh
npm install github:fehoz/ku
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx ficib sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N records |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |

## What it catches

- A CNAME cannot coexist with other records at the same name.
- Trailing dots make a name absolute; without one it may be completed with a search domain.
- TXT records longer than 255 bytes are split into several strings.
- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## Questions

**Will it modify my DNS records?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing record get fixed first.

## Notes on DNS records

Wildcard records do not match names that exist with other types. SPF allows at most 10 DNS lookups during evaluation. A CNAME cannot coexist with other records at the same name. Trailing dots make a name absolute; without one it may be completed with a search domain. TXT records longer than 255 bytes are split into several strings. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## Sample output

```
ficib [note] record #1: wildcard records do not match names that exist with other ty
ficib [pass] record #2: SPF allows at most 10 DNS lookups during evaluation
ficib [note] record #3: a CNAME cannot coexist with other records at the same name
ficib [repair] record #4: trailing dots make a name absolute; without one it may be co
ficib [repair] record #5: TXT records longer than 255 bytes are split into several str
ficib [repair] record #6: TTLs are cached by resolvers, so lowering one takes effect o
ficib [repair] record #7: wildcard records do not match names that exist with other ty
ficib [repair] record #8: SPF allows at most 10 DNS lookups during evaluation
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
