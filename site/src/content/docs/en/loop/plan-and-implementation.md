---
title: Plan and implementation
sidebar:
  order: 3
description: When there is a plan, how it is implemented and what the gate is.
lastUpdated: 2026-12-02
---

## When there is a plan

`plan-issue` runs for issues that add or change behavior, a page, a component or the structure of the site. A typo, a documentation-only tweak or a configuration change goes straight to `implement-issue`, and the issue's scope and acceptance criteria act as the plan.

The loop does not stop to wait for the plan to be approved. The thinking and verifying is done earlier, when the issue is defined; the plan only turns it into steps, and what gets reviewed is the result, in the pull request. [Before the loop: planning](/en/local/working-locally/#before-the-loop-planning).

## Implement

`implement-issue` works from the plan and does not reread the sources the plan cites, because `plan-issue` already verified them and quoted what is needed. If the plan is wrong or cannot be followed, it stops and asks instead of deviating. When it finishes it returns the diff stat.

## Verify locally: the gate

The gate is the command that `CLAUDE.md` declares. In this repo it is the site build.

```text frame="terminal" title="gate"
pnpm --dir site build
```

`implement-issue` runs it only once, when the plan is implemented. If it fails, it fixes and runs it again, up to three attempts. After that it stops and reports. If `CLAUDE.md` declares no gate, it says so and moves on.

## Sources

- [Subagents](https://code.claude.com/docs/en/sub-agents)
- [Astro CLI reference](https://docs.astro.build/en/reference/cli-reference/)
