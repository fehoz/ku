# ropoh

ropoh checks URLs for sftp recap problems and prints a short, stable report you can diff in CI.

ropoh - sftp recap for URLs, in Python


## Links

- [Releases](https://github.com/fehoz/ku/releases) and [wiki](https://github.com/fehoz/ku/wiki)

## Motivation

The short version: a path of /a/../b normalizes to /b, which some proxies skip. Also, the WHATWG URL standard and RFC 3986 parse some inputs differently.

## Running it

```sh
python -m ropoh sample.url
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Internationalized domain names are compared in punycode form.
- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.
- Query parameter order is not significant to most servers but breaks naive caching.

## Getting it

```sh
pip install git+https://github.com/fehoz/ku
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on URLs

A path of /a/../b normalizes to /b, which some proxies skip. The WHATWG URL standard and RFC 3986 parse some inputs differently. Internationalized domain names are compared in punycode form. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. Query parameter order is not significant to most servers but breaks naive caching. Default ports (80, 443) are usually dropped in canonical form.

## Sample output

```
ropoh [repair] URL #1: a path of /a/../b normalizes to /b, which some proxies skip
ropoh [pass] URL #2: the WHATWG URL standard and RFC 3986 parse some inputs diffe
ropoh [pass] URL #3: internationalized domain names are compared in punycode form
ropoh [note] URL #4: percent-encoding is case-insensitive in hex digits but many 
ropoh [pass] URL #5: query parameter order is not significant to most servers but
ropoh [pass] URL #6: default ports (80, 443) are usually dropped in canonical for
ropoh [pass] URL #7: a path of /a/../b normalizes to /b, which some proxies skip
ropoh [pass] URL #8: the WHATWG URL standard and RFC 3986 parse some inputs diffe
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

ropoh only handles sftp recap for URLs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
