---
title: The GitHub proxy
sidebar:
  order: 4
description: How GitHub operations go through the cloud session proxy and what limits it has.
lastUpdated: 2026-12-01
---

In Anthropic-hosted environments, all GitHub operations go through a dedicated proxy that keeps the real credentials outside the VM. It applies regardless of the environment's network access level.

## `gh` and the `proxy-injected` placeholder

The `gh` CLI comes preinstalled in sessions and reads `GH_TOKEN` on its own, so `gh auth login` is never needed. When there is no `GH_TOKEN` or `GITHUB_TOKEN` in the environment, both variables hold the text `proxy-injected` inside the session and the proxy substitutes the real credentials in outgoing requests to GitHub.

:::caution
`gh` works in that case, but a script that reads the variable directly gets the placeholder, not a usable token.
:::

:::caution
The official documentation suggests asking the session to run `echo $GH_TOKEN` to find out which credential it uses. This repo does not do that: the rule is to never print the value of an environment variable.
:::

## REST instead of GraphQL

The proxy rejects every request to GitHub's GraphQL endpoint with a 403 that names the REST alternative: `gh api repos/{owner}/{repo}/...`. The `gh` subcommands that use GraphQL, such as `gh pr` and `gh issue`, get the same 403. The restriction applies to every request that goes through the proxy, with any credential, so a `GH_TOKEN` in the environment gets the same 403.

That is why `scripts/open-pr.sh`, `scripts/issue.sh` and `scripts/merge.sh` read over REST. To create or update the PR, `scripts/open-pr.sh` first tries `gh pr create` or `gh pr edit` and, when they fail, falls back to the REST API. Because the proxy rejects them with that 403, in a cloud session it always ends up on REST.

:::tip
To read an issue without GraphQL, use the REST form:

```text frame="terminal" title="read an issue over REST"
gh api repos/[USUARIO]/[REPO]/issues/[N]
```
:::

:::note[Observation]
On 30 November 2026, the session's built-in GitHub tools were retired and only `gh api` against REST routes remains. The official documentation still describes them as available.
:::

## Other proxy rules

- **Push protection.** The proxy rejects branch deletions and pushes of anything other than a branch, such as a tag. It does not limit which branches a push can update: that is done with branch protection rules or rulesets on GitHub.
- **Per-repo scope.** Requests to the GitHub API reach only the repos attached to the session. Any other repo gets a 403.

:::note[Observation]
The session is told to push to a `claude/...` branch, but `scripts/open-pr.sh` pushes the `type/short-description` branch it created. The push worked anyway.
:::

:::note[Observation]
Renaming a repo breaks `gh api` through the proxy. A session cloned under the old name resolves the placeholders with that name, GitHub answers with a redirect to a path with a numeric ID, and the proxy rejects that path with a 403. With the new name there is also a 403 if the session does not have the repo attached under that name. `git fetch` and `git push` with the old name kept working. The `gh api` calls stayed broken until the repo was attached to the session under the new name.
:::

## Sources

- [Configure cloud environments](https://code.claude.com/docs/en/cloud-environments)
- [REST API: issues](https://docs.github.com/en/rest/issues/issues)
- [REST API: pull requests](https://docs.github.com/en/rest/pulls/pulls)
