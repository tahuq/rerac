# rerac

rerac validates media types for multipart split and reports problems in a stable, sortable format.

Multipart split checks for media types (typescript, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about multipart split
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/rerac/releases) and [wiki](https://github.com/tahuq/rerac/wiki)

## The problem

File extensions map to types differently across operating systems. That alone justifies a check. Add the fact that type and subtype are case-insensitive, parameter values may not be.

## Quick start

```sh
npx rerac sample.mime
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.mime"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Application/octet-stream is the safe default for unknown binary data.
- Browsers sniff content and may ignore a declared type unless nosniff is set.
- Parameters like charset are part of the media type and change its meaning.
- Multipart boundaries must not appear inside any part body.

## Setup

```sh
npm install github:tahuq/rerac
```

Zero dependencies; requires Node 20 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--stop` | halt after the first failing check |
| `--json` | emit a JSON array of findings |

## Not supported

No automatic repair of broken types; they are listed instead.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

File extensions map to types differently across operating systems. Type and subtype are case-insensitive, parameter values may not be. Application/octet-stream is the safe default for unknown binary data. Browsers sniff content and may ignore a declared type unless nosniff is set. Parameters like charset are part of the media type and change its meaning. Multipart boundaries must not appear inside any part body.

## Example run

```
[OK] rerac type=1 file extensions map to types differently across operating sy
[OK] rerac type=2 type and subtype are case-insensitive, parameter values may 
[FIXABLE] rerac type=3 application/octet-stream is the safe default for unknown bin
[OK] rerac type=4 browsers sniff content and may ignore a declared type unless
[FIXABLE] rerac type=5 parameters like charset are part of the media type and chang
[FIXABLE] rerac type=6 multipart boundaries must not appear inside any part body
[FIXABLE] rerac type=7 file extensions map to types differently across operating sy
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Unclear input is flagged rather than interpreted. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.
