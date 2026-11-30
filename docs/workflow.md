# Development workflow

Flow for every feature, fix or non-trivial change in this repo. The loop
runs in a cloud session from end to end without owner approvals and
ends at a pull request ready to review. A person reviews and merges it.

## 1. Open an issue

- Title: `type: short description`, lowercase, one line, no trailing
  period. `scripts/issue.sh` builds it from the type and the description.
- Allowed types: `feat`, `fix`, `docs`, `chore`, `refactor`, `test`,
  `style`, `perf`, `ci`, `build`.
- Exactly one label, equal to the type. `scripts/ship.sh` takes the branch
  type from the label and the commit message from the title.
- Body: `## Scope`, `## Out of scope`, `## Acceptance criteria` (as
  checkboxes), and `## Open questions` only if there are any, each tagged
  BLOCKING or DEFERRABLE.
- The `create-issue` skill drafts and creates it with `scripts/issue.sh`.
  The `refine-issue` skill fills the missing sections of an existing issue.
  An issue that has the three sections is not refined.
- Scope freeze: the scope is the issue body when the loop starts. What
  comes up mid-loop is a new issue, not an addition to the running one.
- A BLOCKING open question stops the loop on that issue until the answer
  is written in the issue. Nothing plans over an assumption.

## 2. Branch

- Do not create it by hand. `scripts/ship.sh prepare` creates it from an
  up-to-date `main`.
- Naming: `type/short-description`, lowercase, hyphens, built from the
  first words of the issue title.
- Never commit to `main` directly.

## 3. Implement

- The orchestrator (the session) dispatches each stage by name with a
  one-line prompt. It does not read the agent definitions and does not
  implement.
- `plan-issue` runs for issues that add or change behavior, a page, a
  component or the site structure. A typo, a docs-only tweak or a config
  change goes straight to `implement-issue`, whose scope and acceptance
  criteria stand in for the plan.
- The plan is in force as written: there is no approval step.
- `implement-issue` reads the plan, not the sources the plan cites, and
  hands back with the diff stat.

## 4. Verify locally

- `implement-issue` runs the gate declared in `CLAUDE.md` once, when the
  plan is implemented. If it fails, it fixes and reruns, at most three
  attempts, then stops and reports.
- If no gate is declared, it says so and continues.

## 5. Pick the path and review

- `scripts/loop-path.sh` prints `short` or `full` from the changed files
  (see "Short path").
- Short: goes straight to `ship`.
- Full: `review-changes` once, over the diff against `origin/main` plus
  what is uncommitted. Then `verify-findings`, only if the review reports
  BLOCKING or IMPORTANT findings.
- `implement-issue` in fix mode fixes what `verify-findings` confirmed, in
  one cycle. There is no second review: open minors are listed in the PR
  body as a record. The loop does not review them again; the person
  reviewing the PR sees them.

## 6. Commit and publish

- Through the `ship` skill. It names the files of the change and runs
  `scripts/ship.sh prepare <N> <paths>`, which creates the branch, refuses
  forbidden paths and identities, and commits.
- The skill writes `.claude/loop/pr-<N>.body.md` and runs
  `scripts/ship.sh publish <N>` right away, which pushes and opens or
  updates the PR, with its label and the owner as assignee.
- Commits follow Conventional Commits, in English, imperative mood. No
  body: the reasoning goes in the PR.
- These branch commits never reach `main`; only the squash does.

## 7. Wait for the attribution footer to go

The cloud session appends an attribution footer to any body written with
`gh api`. The `strip-footer` workflow (`.github/workflows/strip-footer.yml`,
`scripts/strip-footer.sh`) removes it on GitHub when an issue or pull
request is opened or edited. The agent never edits a body to remove it.
After every issue `create`, every body write by `refine-issue` and every
`publish`:

1. Reread the body with `gh api` (REST), every 20 seconds, for up to 2
   minutes. The wait goes inside a loop: a standalone `sleep` is blocked in
   cloud sessions.
2. A body has no footer when `bash scripts/strip-footer.sh` returns it
   unchanged (the file is not executable, so run it through `bash`). Stop
   rereading at the first body that passes.
3. If the footer is still there after 2 minutes, the loop does not stop: it
   continues and the final report says so, with the issue or PR number.
4. For a PR, report the URL and the last 3 lines of the reread body.

## 8. Merge (the person's step)

- The loop ends after `publish` and the footer reread of section 7, with the
  PR URL and the last 3 lines of its body reported. The session never merges a pull
  request in any way.
- A person reviews the PR and merges it. `scripts/merge.sh <pr>` is a tool
  that person may run.
- The script requires the PR open, based on `main`, mergeable and with no
  failing checks, and waits until the required status `Vercel`
  (`REQUIRED_STATUS` in the script) is reported and succeeded. It
  squash-merges through the REST API with `<PR title> (#<N>)` as the title
  (squash is the only method enabled in the repository settings), and prints
  `verified` and `reason` of the merge commit.
- The squash commit is signed by GitHub and lands on `main` as one commit
  with the PR title and the number.
- The session never offers to watch the PR.

## Recovery

- Three gate failures inside `implement-issue` in plan mode: `plan-issue`
  writes an addendum from the failing output and `implement-issue`
  implements it. If that run also fails three times, or the failure was in
  issue mode or fix mode, stop and report to the owner with the output.
- A `scripts/ship.sh prepare` failure: fix what it reports through
  `implement-issue` in fix mode if it is about the change, or follow the
  script's own message, then `prepare` again.
- A `scripts/ship.sh publish` failure before the push: follow the
  script's message and `prepare` again. A failure after the push and
  before the PR exists ("branch is pushed but has no open PR") is retried
  with `publish`, never `prepare`.
- An open decision raised by `implement-issue`: if it is a product or
  design decision, write it in the issue as a BLOCKING question and stop
  the loop on that issue.

## Short path

`scripts/loop-path.sh` prints `short` only when every changed file is a
`.md` and none is `CLAUDE.md` or under `.claude/` or `.github/`. Anything
else is `full`. There is no partial path: the script decides, not
judgment.

    implement-issue -> scripts/loop-path.sh -> ship

## Cloud session notes

- GraphQL is blocked by the session's GitHub proxy: use `gh api` (REST).
  `scripts/ship.sh`, `scripts/issue.sh` and
  `scripts/merge.sh` already do.
- Git identity comes from the cloud environment variables
  (`GIT_AUTHOR_*`, `GIT_COMMITTER_*`), and commit signing is disabled there
  (`GIT_CONFIG_*`). `scripts/ship.sh` refuses to commit as the AI identity.
- Never print, log or echo the value of any environment variable.