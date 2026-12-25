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
  - uses: burstci/setup@v1
  - ...
  - run: npx vitest run
```

Put the action before the step that runs your tests, and set up the test tool with a burstci plugin such as `@burstci/vitest`.
The action only saves and restores the records. Which tests run is decided by the `mode` in your burstci config, and any condition works. For example, to run every test on the main branch and only the related ones everywhere else:

```ts
const mode = process.env.GITHUB_REF_NAME === "main" ? "all" : "select";

burstci({ mode });
```

`GITHUB_REF_NAME` is set by GitHub Actions; replace `main` if your default branch has another name.

## Behavior

The cache works the same way whichever mode your config picks.

- At the start of the job, the action restores the latest record of the current branch, or the one from main when the branch has none.
- After restoring, it deletes the older records of the same branch and saves the new one at the end of the job, so each branch keeps only its latest record per job. Deleting needs `actions: write`; without it the action warns and keeps them.
- The cache key is split by job id and matrix index, so each job keeps its own record.

## Inputs

| Name | Default | Meaning |
| --- | --- | --- |
| `mode` | Empty (decided by the event) | Sets the `mode` output to `select` or `all`; it does not change how records are kept |
| `key` | Job id and matrix index | Distinguishes cache keys |
| `token` | `github.token` | Token with `actions: write` that deletes older records |

## Outputs

| Name | Meaning |
| --- | --- |
| `mode` | Optional to use. The `mode` input, or when it is empty, `select` on pull requests and merge queues and `all` otherwise |

## Why an action

The GitHub Actions cache needs values that only actions receive (such as `ACTIONS_RUNTIME_TOKEN`), and `run:` steps cannot use it.
A test tool plugin alone cannot store the records, so this one line is needed.
