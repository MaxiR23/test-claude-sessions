---
name: create-issue
description: >-
  Drafts and creates a new GitHub issue for this repo with scripts/issue.sh,
  with one type label and a Conventional Commits title, so open-pr.sh can take
  the branch type from the label and the commit message from the title.
  Use when asked to "create an issue", "open an issue for", "file an issue",
  or when work comes up mid-loop that is outside the frozen scope.
---

# Create issue

The loop starts from an issue whose body is its frozen scope.
`scripts/open-pr.sh` takes the branch type from the issue's label and the
commit message from its title. This skill produces an issue that satisfies
both from the start.

**Mutation posture.** Writes `.claude/loop/issue-new-<slug>.md`. Runs
`scripts/issue.sh create` once. Never edits the created issue: the
`strip-footer` workflow removes the attribution footer. Nothing else.

## Draft

1. Type: one of the types allowed in `CLAUDE.md`. The label is the type.
2. Description: lowercase, one line, no trailing period, short enough
   that `<type>: <description>` plus the ` (#N)` GitHub appends on squash
   fits in 72 characters.
3. Body, with exactly these sections and no HTML comments:
   - `## Scope`: what changes, in one paragraph.
   - `## Out of scope`: what deliberately stays untouched.
   - `## Acceptance criteria`: checkboxes (`- [ ]`), one per line,
     observable, so a person or a check can say pass or fail. "Works
     fine" is forbidden.
   - `## Open questions`, only if there are any, each tagged BLOCKING (a
     product or design decision that changes the plan) or DEFERRABLE.
     Never answer a question by assuming.
4. When the issue touches existing code, read the files it touches and
   never invent a file, function or path.
5. Write the body to `.claude/loop/issue-new-<slug>.md`, where `<slug>` is
   the description in kebab-case.

## Create

Run:

    scripts/issue.sh create <type> "<description>" .claude/loop/issue-new-<slug>.md

Then wait and reread the issue as described in `docs/workflow.md`, section
7: every 20 seconds, for up to 2 minutes, inside a loop, until
`bash scripts/strip-footer.sh` returns the body unchanged. If the footer is
still there after 2 minutes, continue and report it with the issue number.

Report the number and URL. If the body has a BLOCKING open question, say
so: the loop does not start on that issue until it is answered in the
issue.

## Critical gotchas

1. Never create more than one issue per invocation.
2. Never `gh issue create` or any GraphQL call: GraphQL is blocked in
   cloud sessions. Only `scripts/issue.sh`.
3. Never two type labels, never a label that does not exist.
4. Never a secret, token, email or attribution to an AI tool in the
   title or body.
5. Never print, log or echo the value of any environment variable.
