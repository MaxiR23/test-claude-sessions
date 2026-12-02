---
title: Working locally
lastUpdated: 2026-12-02
sidebar:
  order: 1
description: How I plan and run the loop on my machine, which is my main way of working.
---

Local is my main way of working: I use it in almost all my professional projects. The loop is the same one described in the chapter [The loop](/en/loop/introduction/). What changes is that it runs on my machine and I supervise it as it goes.

## Before the loop: planning

Nothing is implemented until what is going to be done is closed.

- **Brainstorming**, alone or with the AI: questions, alternatives and doubts on the table.
- **Verification** against official, current sources before taking anything as certain.
- **Scope, acceptance criteria and decisions** closed in writing.
- **Visuals** are approved first with mockups, comparing several alternatives.

## The loop

1. The agent creates the issue from what has already been closed.
2. The loop runs: plan, implementation, review and publishing.
3. I review the pull request and merge it.

I use the full loop in one go only when the plan is very well put together. Otherwise, I go stage by stage.

I do not edit code by hand: if something needs fixing, I ask the agent.

## What changes compared to cloud

| | Local | Cloud |
| :- | :- | :- |
| **When I use it** | Almost all professional projects | A few things, or work that is already very well planned |
| **Supervision** | I approve the stages as they progress | The loop runs without stopping up to the pull request, which I review before merging |
| **GitHub** | Directly from my machine, with my git identity | Through the session proxy |
| **Attribution footer** | Does not appear | The proxy adds it and a workflow removes it |

## When the loop stops

If a decision that was not closed comes up, the loop stops. I resolve it outside the loop and give it back to the agent verbatim, as an owner decision.

## Review and merge

Every change that is not documentation goes through review before it is published. A person always does the merge.
