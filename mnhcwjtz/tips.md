# vequv

vequv is a Python utility that inspects TLS certificates for secp256r1 hotspot issues and returns a precise exit code.

vequv - secp256r1 hotspot for TLS certificates, in Python


## Links

- [Releases](https://github.com/fehoz/ku/releases) and [wiki](https://github.com/fehoz/ku/wiki)

## Motivation

It is easy to assume this is solved. It is not: public certificate lifetimes are capped and keep getting shorter, while the subject CN is ignored by modern clients when a SAN extension is present.

## Running it

```sh
python -m vequv sample.tls
```

From code:

```python
from main import run

code = run(["--write", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Intermediate certificates must be sent by the server; clients rarely fetch them.
- Wildcards cover exactly one label, not sub-subdomains.
- Clock skew on a client makes a fresh certificate look not-yet-valid.

## Getting it

```sh
pip install git+https://github.com/fehoz/ku
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Malformed certificates are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TLS certificates

Public certificate lifetimes are capped and keep getting shorter. The subject CN is ignored by modern clients when a SAN extension is present. Intermediate certificates must be sent by the server; clients rarely fetch them. Wildcards cover exactly one label, not sub-subdomains. Clock skew on a client makes a fresh certificate look not-yet-valid. PEM bundles can hold certificates in any order, but servers expect leaf first.

## Sample output

```
vequv [repair] certificate #1: public certificate lifetimes are capped and keep getting sho
vequv [note] certificate #2: the subject CN is ignored by modern clients when a SAN exten
vequv [pass] certificate #3: intermediate certificates must be sent by the server; client
vequv [note] certificate #4: wildcards cover exactly one label, not sub-subdomains
vequv [pass] certificate #5: clock skew on a client makes a fresh certificate look not-ye
vequv [pass] certificate #6: PEM bundles can hold certificates in any order, but servers 
vequv [note] certificate #7: public certificate lifetimes are capped and keep getting sho
vequv [note] certificate #8: the subject CN is ignored by modern clients when a SAN exten
vequv [repair] certificate #9: intermediate certificates must be sent by the server; client
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
