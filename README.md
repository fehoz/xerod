# xerod

xerod checks environment files for path list problems and prints a short, stable report you can diff in CI.

xerod: compact env utility for path list (typescript)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about path list
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/xerod/releases) and [wiki](https://github.com/fehoz/xerod/wiki)

## Why

Two details cause most bugs here. First, duplicate keys silently override earlier ones. Second, variable expansion like ${VAR} is loader-specific.

## Install

```sh
npm install github:fehoz/xerod
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx xerod input.env
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.env"]);
console.log(status);
```

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N variables |
| `--fix` | write a corrected copy next to the input |

## Edge cases it handles

- .env files have no single standard for quoting or escaping.
- Multi-line values need quotes and are often mishandled.
- Secrets end up in .env files that get committed.
- Export prefixes are accepted by some loaders and not others.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Does it change my environment files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**What about very large inputs?**
It streams variables where the format allows, so memory stays roughly flat.


## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Small pull requests with a test case are welcome.

## Background

Duplicate keys silently override earlier ones. Variable expansion like ${VAR} is loader-specific. .env files have no single standard for quoting or escaping. Multi-line values need quotes and are often mishandled. Secrets end up in .env files that get committed. Export prefixes are accepted by some loaders and not others.

## Example report

```
xerod: variable 1: warn - duplicate keys silently override earlier ones
xerod: variable 2: warn - variable expansion like ${VAR} is loader-specific
xerod: variable 3: warn - .env files have no single standard for quoting or escaping
xerod: variable 4: ok - multi-line values need quotes and are often mishandled
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
