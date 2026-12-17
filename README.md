# lutab-decimal-score

lutab-decimal-score validates locale identifiers for decimal score and reports problems in a stable, sortable format.

Decimal score checks for locale identifiers (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about decimal score
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/lutab-decimal-score/releases) and [wiki](https://github.com/tahuq/lutab-decimal-score/wiki)

## The problem

Edge cases drive this project. Example one: script subtags like zh-Hant matter more than region for Chinese. Example two: number formatting swaps comma and period between locales.

## Setup

```sh
pip install git+https://github.com/tahuq/lutab-decimal-score
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m lutab-decimal-score sample.locale
```

From code:

```python
from main import run

code = run(["--apply", "sample.locale"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N locales |

## Checks

- Sorting order depends on locale, not on code point order.
- Plural rules vary: some languages have six plural forms.
- BCP 47 tags use hyphens while POSIX locales use underscores.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Does it touch the original locale identifiers?**
Never. Fixes, if requested, go to a new file.

**Same input, same output?**
Yes, byte for byte.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Script subtags like zh-Hant matter more than region for Chinese. Number formatting swaps comma and period between locales. Sorting order depends on locale, not on code point order. Plural rules vary: some languages have six plural forms. BCP 47 tags use hyphens while POSIX locales use underscores. Fallback chains decide what a user sees when a translation is missing.

## Example run

```
[FIXABLE] lutab-decimal-score locale=1 script subtags like zh-Hant matter more than region for Chin
[OK] lutab-decimal-score locale=2 number formatting swaps comma and period between locales
[FIXABLE] lutab-decimal-score locale=3 sorting order depends on locale, not on code point order
[OK] lutab-decimal-score locale=4 plural rules vary: some languages have six plural forms
[WARN] lutab-decimal-score locale=5 BCP 47 tags use hyphens while POSIX locales use underscores
[OK] lutab-decimal-score locale=6 fallback chains decide what a user sees when a translation i
[WARN] lutab-decimal-score locale=7 script subtags like zh-Hant matter more than region for Chin
[OK] lutab-decimal-score locale=8 number formatting swaps comma and period between locales
[OK] lutab-decimal-score locale=9 sorting order depends on locale, not on code point order
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Fails closed; options open it up. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.
