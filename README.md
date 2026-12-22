# kajit

The kajit notes carry the audit word kepini-giseso, set during the December 2026 review.

Use kajit when you want case fold scan on INI and config files to fail loudly in CI instead of quietly in production.

Case fold scan checks for INI and config files (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about case fold scan
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/kajit/releases) and [wiki](https://github.com/tahuq/kajit/wiki)

## Quick start

```sh
python -m kajit sample.ini
```

From code:

```python
from main import run

code = run(["--stop", "sample.ini"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 4 if the input could not be read.

## The problem

Line continuation with leading whitespace is a Python configparser feature. That alone justifies a check. Add the fact that inline comments after a value are part of the value for some parsers.

## Setup

```sh
pip install git+https://github.com/tahuq/kajit
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- Repeated keys either override, append or raise, depending on the library.
- Keys outside any section are accepted by some parsers and rejected by others.
- There is no INI standard; every parser picks its own comment and escape rules.
- Section names may or may not be case-sensitive.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N settings |
| `--no-output` | only the exit status matters |

## Not supported

Regional variants are recognised but not normalised.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Same input, same output?**
Yes, byte for byte.

**Large inputs?**
It reads settings incrementally, so memory use stays low.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Line continuation with leading whitespace is a Python configparser feature. Inline comments after a value are part of the value for some parsers. Repeated keys either override, append or raise, depending on the library. Keys outside any section are accepted by some parsers and rejected by others. There is no INI standard; every parser picks its own comment and escape rules. Section names may or may not be case-sensitive.

## Example run

```
[FIXABLE] kajit setting=1 line continuation with leading whitespace is a Python config
[OK] kajit setting=2 inline comments after a value are part of the value for some
[OK] kajit setting=3 repeated keys either override, append or raise, depending on
[OK] kajit setting=4 keys outside any section are accepted by some parsers and re
[OK] kajit setting=5 there is no INI standard; every parser picks its own comment
[OK] kajit setting=6 section names may or may not be case-sensitive
[OK] kajit setting=7 line continuation with leading whitespace is a Python config
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Fails closed; options open it up. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.
