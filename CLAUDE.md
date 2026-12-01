# CLAUDE.md

Strict rules for this repository. Read `docs/workflow.md` before running
the loop: it holds the full workflow, the conventions and the recovery
cases.

## Hard rules

- Never commit, push, create branches or open pull requests by hand. Only
  `scripts/open-pr.sh`, through the `open-pr` skill.
- Never create issues by hand. Only `scripts/issue.sh`, through the
  `create-issue` skill.
- The session never merges a pull request, in any way: no `scripts/merge.sh`,
  no `gh pr merge`, no web UI, no other API call. The loop ends with the PR
  published and its body reread; a person reviews and merges it.
- Never use GraphQL: it is blocked in cloud sessions. That rules out
  `gh issue create`, `gh issue edit`, `gh issue view`, `gh pr create` and
  `gh pr edit` as direct calls. Every GitHub read and write goes through
  `gh api` (REST).
- Never edit a body to remove the attribution footer: the `strip-footer`
  workflow removes it on GitHub. After every issue `create`, every body
  write by `refine-issue` and every `publish`, wait for it and reread the
  body as described in `docs/workflow.md`, section 7.
- Read `docs/design.md` before any change to `site/`, and follow it.
- Never print, log or echo the value of any environment variable.
- Never write a secret, token, email or attribution to an AI tool in code,
  content, commits, issues or pull requests.
- Never offer to watch a pull request after publishing.
- Code, comments, commits, branches, issues and pull requests: English.

## Loop

You are the orchestrator. Dispatch each stage by name with a one-line
prompt (issue number, plan path, mode). Do not read the agent definitions
and do not implement.

    create-issue / refine-issue   (skills, only when needed)
    plan-issue                    (agent, only for non-trivial issues)
    implement-issue               (agent)
    scripts/loop-path.sh          (short -> open-pr, full -> review)
    review-changes                (agent, full path)
    verify-findings               (agent, only on BLOCKING or IMPORTANT)
    implement-issue, fix mode     (agent, only if verify confirmed fixes)
    open-pr                       (skill: prepare, publish, footer wait and reread; ends here)

There is no owner approval at any stage; the person reviews the PR after
the loop. The only stop is a BLOCKING open question in the issue: write it
in the issue and stop the loop on it.

## Gate

The gate is the site build. `implement-issue` runs it once, when the plan
is implemented.

    pnpm --dir site build