# tiqul-line-stats

tiqul-line-stats exists because line stats on calendar files kept going wrong in our scripts.

Line stats checks for calendar files (typescript, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about line stats
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/tiqul-line-stats/releases) and [wiki](https://github.com/tahuq/tiqul-line-stats/wiki)

## Quick start

```sh
npx tiqul-line-stats sample.ical
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--stop", "sample.ical"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

What goes wrong in practice: VTIMEZONE blocks can disagree with the current IANA rules; and separately, exceptions to a recurrence are stored as separate RECURRENCE-ID events.

## Setup

```sh
npm install github:tahuq/tiqul-line-stats
```

Zero dependencies; requires Node 20 or newer.

## Checks

- UID collisions make clients merge unrelated events.
- Recurrence rules with time zones expand differently across DST changes.
- All-day events use DATE values, not midnight date-times.
- Lines longer than 75 octets must be folded.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--no-output` | only the exit status matters |
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N events |

## Not supported

No automatic repair of broken events; they are listed instead.

## Common questions

**Large inputs?**
It reads events incrementally, so memory use stays low.

**Same input, same output?**
Yes, byte for byte.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

VTIMEZONE blocks can disagree with the current IANA rules. Exceptions to a recurrence are stored as separate RECURRENCE-ID events. UID collisions make clients merge unrelated events. Recurrence rules with time zones expand differently across DST changes. All-day events use DATE values, not midnight date-times. Lines longer than 75 octets must be folded.

## Example run

```
[OK] tiqul-line-stats event=1 VTIMEZONE blocks can disagree with the current IANA rules
[WARN] tiqul-line-stats event=2 exceptions to a recurrence are stored as separate RECURRENCE
[FIXABLE] tiqul-line-stats event=3 UID collisions make clients merge unrelated events
[OK] tiqul-line-stats event=4 recurrence rules with time zones expand differently across D
[WARN] tiqul-line-stats event=5 all-day events use DATE values, not midnight date-times
[OK] tiqul-line-stats event=6 lines longer than 75 octets must be folded
[OK] tiqul-line-stats event=7 VTIMEZONE blocks can disagree with the current IANA rules
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Results on stdout, errors on stderr. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.
