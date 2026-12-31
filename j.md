# fevim

fevim is a TypeScript utility that inspects DNS records for notify roster issues and returns a precise exit code.

fevim - notify roster for DNS records, in TypeScript


## Links

- [Releases](https://github.com/fehoz/ku/releases) and [wiki](https://github.com/fehoz/ku/wiki)

## Motivation

It is easy to assume this is solved. It is not: a CNAME cannot coexist with other records at the same name, while trailing dots make a name absolute; without one it may be completed with a search domain.

## Running it

```sh
npx fevim sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- TXT records longer than 255 bytes are split into several strings.
- Wildcard records do not match names that exist with other types.
- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## Getting it

```sh
npm install github:fehoz/ku
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N records |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |

## Known gaps

Malformed records are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on DNS records

A CNAME cannot coexist with other records at the same name. Trailing dots make a name absolute; without one it may be completed with a search domain. TXT records longer than 255 bytes are split into several strings. Wildcard records do not match names that exist with other types. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. SPF allows at most 10 DNS lookups during evaluation.

## Sample output

```
fevim [pass] record #1: a CNAME cannot coexist with other records at the same name
fevim [pass] record #2: trailing dots make a name absolute; without one it may be co
fevim [note] record #3: TXT records longer than 255 bytes are split into several str
fevim [note] record #4: wildcard records do not match names that exist with other ty
fevim [note] record #5: TTLs are cached by resolvers, so lowering one takes effect o
fevim [repair] record #6: SPF allows at most 10 DNS lookups during evaluation
fevim [note] record #7: a CNAME cannot coexist with other records at the same name
fevim [repair] record #8: trailing dots make a name absolute; without one it may be co
fevim [repair] record #9: TXT records longer than 255 bytes are split into several str
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

fevim only handles notify roster for DNS records. Anything else is left to other tools.
