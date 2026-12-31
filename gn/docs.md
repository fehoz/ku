# hofub

hofub is a Python utility that inspects URLs for ftp triage issues and returns a precise exit code.

hofub - ftp triage for URLs, in Python


## Links

- [Releases](https://github.com/fehoz/ku/releases) and [wiki](https://github.com/fehoz/ku/wiki)

## Motivation

The short version: default ports (80, 443) are usually dropped in canonical form. Also, query parameter order is not significant to most servers but breaks naive caching.

## Running it

```sh
python -m hofub sample.url
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A path of /a/../b normalizes to /b, which some proxies skip.
- Internationalized domain names are compared in punycode form.
- The WHATWG URL standard and RFC 3986 parse some inputs differently.
- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.

## Getting it

```sh
pip install git+https://github.com/fehoz/ku
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N URLs |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |

## Known gaps

Malformed URLs are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing URL get fixed first.

## Notes on URLs

Default ports (80, 443) are usually dropped in canonical form. Query parameter order is not significant to most servers but breaks naive caching. A path of /a/../b normalizes to /b, which some proxies skip. Internationalized domain names are compared in punycode form. The WHATWG URL standard and RFC 3986 parse some inputs differently. Percent-encoding is case-insensitive in hex digits but many tools compare bytes.

## Sample output

```
hofub [pass] URL #1: default ports (80, 443) are usually dropped in canonical for
hofub [repair] URL #2: query parameter order is not significant to most servers but
hofub [pass] URL #3: a path of /a/../b normalizes to /b, which some proxies skip
hofub [pass] URL #4: internationalized domain names are compared in punycode form
hofub [note] URL #5: the WHATWG URL standard and RFC 3986 parse some inputs diffe
hofub [pass] URL #6: percent-encoding is case-insensitive in hex digits but many 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

hofub only handles ftp triage for URLs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
