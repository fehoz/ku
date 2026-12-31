# zugis

zugis is a Python utility that inspects URLs for mailto ranking issues and returns a precise exit code.

zugis - mailto ranking for URLs, in Python


## Links

- [Releases](https://github.com/fehoz/ku/releases) and [wiki](https://github.com/fehoz/ku/wiki)

## Motivation

It is easy to assume this is solved. It is not: the WHATWG URL standard and RFC 3986 parse some inputs differently, while query parameter order is not significant to most servers but breaks naive caching.

## Running it

```sh
python -m zugis sample.url
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.
- Internationalized domain names are compared in punycode form.
- Default ports (80, 443) are usually dropped in canonical form.
- A path of /a/../b normalizes to /b, which some proxies skip.

## Getting it

```sh
pip install git+https://github.com/fehoz/ku
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--limit N` | inspect at most N URLs |

## Known gaps

Malformed URLs are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing URL get fixed first.

## Notes on URLs

The WHATWG URL standard and RFC 3986 parse some inputs differently. Query parameter order is not significant to most servers but breaks naive caching. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. Internationalized domain names are compared in punycode form. Default ports (80, 443) are usually dropped in canonical form. A path of /a/../b normalizes to /b, which some proxies skip.

## Sample output

```
zugis [repair] URL #1: the WHATWG URL standard and RFC 3986 parse some inputs diffe
zugis [note] URL #2: query parameter order is not significant to most servers but
zugis [repair] URL #3: percent-encoding is case-insensitive in hex digits but many 
zugis [pass] URL #4: internationalized domain names are compared in punycode form
zugis [pass] URL #5: default ports (80, 443) are usually dropped in canonical for
zugis [repair] URL #6: a path of /a/../b normalizes to /b, which some proxies skip
zugis [pass] URL #7: the WHATWG URL standard and RFC 3986 parse some inputs diffe
zugis [repair] URL #8: query parameter order is not significant to most servers but
zugis [repair] URL #9: percent-encoding is case-insensitive in hex digits but many 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
