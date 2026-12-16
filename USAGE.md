# Using xerod

This usage guide shows how to run xerod on environment files, from a one-off path list check to a step in a CI job.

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
