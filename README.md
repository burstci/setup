# burstci/setup

English | [日本語](README.ja.md)

An action that keeps [burstci](https://github.com/burstci/burstci) records in the GitHub Actions cache.
Add one line before the step that runs your tests.

```yaml
permissions:
  actions: write
  contents: read

steps:
  - uses: actions/checkout@v7
  - id: burstci
    uses: burstci/setup@v1
  - ...
  - run: npx vitest run
    env:
      XXX: ${{ steps.burstci.outputs.mode }}
```

Put the action before the step that runs your tests, and set up the test tool with a burstci plugin such as `@burstci/vitest`.
The action sets no environment variable: pass its `mode` output to your tests under a name your config reads, as in `burstci({ mode: process.env.XXX === "all" ? "all" : "select" })`. The variable name is up to you; burstci does not read it.

## Behavior

| Event | Mode | Tests |
| --- | --- | --- |
| Pull requests and merge queues | `select` | Runs only the tests related to the changes |
| Anything else (for example a push to main) | `all` | Runs every test and records |

Both modes use the cache the same way.

- At the start of the job, the action restores the latest record of the current branch, or the one from main when the branch has none.
- After restoring, it deletes the older records of the same branch and saves the new one at the end of the job, so each branch keeps only its latest record per job. Deleting needs `actions: write`; without it the action warns and keeps them.
- The cache key is split by job id and matrix index, so each job keeps its own record.

## Inputs

| Name | Default | Meaning |
| --- | --- | --- |
| `mode` | Empty (decided by the event as above) | `select` or `all` |
| `key` | Job id and matrix index | Distinguishes cache keys |
| `token` | `github.token` | Token with `actions: write` that deletes older records |

## Outputs

| Name | Meaning |
| --- | --- |
| `mode` | The resolved mode (`select` or `all`) |

## Why an action

The GitHub Actions cache needs values that only actions receive (such as `ACTIONS_RUNTIME_TOKEN`), and `run:` steps cannot use it.
A test tool plugin alone cannot store the records, so this one line is needed.
