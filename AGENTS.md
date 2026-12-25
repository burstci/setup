# burstci/setup

## Goal

- This composite GitHub Action (`action.yml`) keeps burstci records in the GitHub Actions cache, so that `run:` steps can use them without access to the cache service.
- A cache miss or a failed cache step must not fail the customer's job, because burstci then runs every test.
- There are two modes, `select` and `all`; an empty `mode` input picks `select` on pull requests and merge groups and `all` otherwise.
- Both modes save the record, so pull requests also select from their own latest record and fall back to the default branch's record.
- Only the latest record per branch (ref) and job is kept; older ones are deleted through the API, which needs `actions: write`, and the action only warns without it.
- A change is done when `.github/workflows/test.yml` passes on both a pull request and a push.

## Layout

- `action.yml` is the action, and `.github/workflows/test.yml` runs it for every mode and lints workflows.
- The action sets no environment variable for later steps; the mode leaves only as the `mode` output, because burstci reads its mode from the customer's config.
- Pass inputs and expressions to `run:` steps through `env`, never inline in the script, to keep them out of shell injection.
- If the directory you work in has an `AGENTS.md`, it adds rules for that directory.
- Files are kebab-case.

## Language

- Everything in the repository is English, including messages and README examples, because the repository is public.
- READMEs come in English (`README.md`) and Japanese (`README.ja.md`).
- Use made-up names in test examples and data, and never name real repositories, companies, or people.

## Tools and dependencies

- `action.yml` and the workflows pin actions by commit SHA with the version in a trailing comment, because tags can be moved and `action.yml` runs in customers' jobs.
- Stay within the actions already adopted, and fix problems inside them instead of proposing a switch.
- Settle an action's behavior by reading its source, not only its README.
- Lint workflows and `action.yml` with actionlint.
- When the record format in `@burstci/core` changes, bump the `burstci-v2` cache key prefix, so old records are not restored.

## Git and pull requests

- Compare with `origin/main`, not `main`.
- Commit messages are Conventional Commits in English, imperative, within 50 characters.
- Every change goes through a pull request.
- Do not force push, `rebase`, or `--amend` pushed commits, because reviews go commit by commit.
- Keep a pull request's title and description in step with `git diff origin/main`.
- The verification section lists only checks that actually ran, with the commit they ran on.
- Link pull requests by URL whenever you mention them.
- Reply to review comments in one or two lines, naming the commit that addressed them.
- Follow-up fixes go into the feature's open pull request, or a new one once it has merged.
- CI is `.github/workflows/test.yml`; add new checks as steps of its existing jobs.
- Never bypass pre-commit with `--no-verify` or `core.hooksPath`.

## Design and implementation

- Follow the conventions of similar existing steps and past pull requests.
- Use subagents when work splits into parts that need separate context or can run in parallel, and give each the goal and when it is done.
- Before opening a pull request, review the diff against `origin/main` and fix only what should block a merge.
- Confirm how GitHub Actions and the cache service behave on their official documentation, because they change often.

## Documentation and this file

- Update the READMEs in the same pull request as the behavior they describe.
- Rules live in `AGENTS.md`; do not add `CLAUDE.md` or `CLAUDE.local.md`.
- One claim per line, at most 200 lines, no history or measurements.
- Each rule says when it applies, and why when that is not obvious.
- Fix the underlying mechanism before adding a workaround rule.
- Do not write thinking instructions or emphasis words (IMPORTANT, MUST, CRITICAL) here or in requests to subagents.

## Code style

- Do not copy the same logic into a second place.
- No comments in code or configuration files; intent goes into names and structure.
- The only exceptions are tool directives whose removal changes behavior (shebangs, linter directives, and the like) and the version after a pinned action.
- No abbreviated identifiers (`opts` → `options`, `err` → `error`, `idx` → `index`), including inputs, outputs, environment variables, and cache keys.
- Names describe what things are, and the same meaning keeps the same name as in `@burstci/core`.

## Tests

- Test the action by running it in a workflow instead of with mocks.
