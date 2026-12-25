# burstci/setup

English | [日本語](README.ja.md)

An action that keeps [burstci](https://github.com/burstci/burstci) records in the GitHub Actions cache.
Add one line before the step that runs your tests.

```yaml
steps:
  - uses: actions/checkout@v7
  - uses: burstci/setup@v1
  - ...
  - run: npx vitest run
    env:
      TEST_MODE: ${{ github.ref_name == 'main' && 'all' || 'select' }}
```

Put the action before the step that runs your tests, and set up the test tool with a burstci plugin such as `@burstci/vitest`.
The action only saves and restores the records. Which tests run is decided by the `mode` in your burstci config, and the config here takes it from `TEST_MODE`:

```ts
const mode = process.env.TEST_MODE === "all" ? "all" : "select";

burstci({ mode });
```

The workflow decides the value: here `main` runs every test, and everything else (pull requests, merge queues) runs only the related ones.
The variable name and the condition are up to you; replace `main` if your default branch has another name.
On `pull_request_target`, `github.ref_name` is the base branch, so pull requests into `main` run every test there.

## Behavior

The cache works the same way whichever mode your config picks.

- At the start of the job, the action restores the latest record of the current branch, or the one from main when the branch has none.
- After restoring, it deletes the older records of the same branch when it is [allowed to](#deleting-older-records-optional), and saves the new one at the end of the job, so each branch then keeps only its latest record per job.
- The cache key is split by job id and matrix index, so each job keeps its own record.

## Deleting older records (optional)

No `permissions` are needed to save and restore records.
Deleting the older ones needs a token with `actions: write`; without it the action keeps them and prints a warning, and the job still passes.
To have them deleted, add this to the workflow or the job:

```yaml
permissions:
  actions: write
  contents: read
```

Once `permissions` is written, every permission left out is removed, so `contents: read` is listed too for `actions/checkout`. Keep any others your job uses.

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
