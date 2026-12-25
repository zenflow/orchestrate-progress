# Orchestrate Progress

An [agent skill](https://agentskills.io/) for choosing what to do next when several pieces of work compete for time, attention or the same resources.

Suppose a new build is ready, a pilot needs approval and an update still needs a device check. Which one should you start first? The agent checks what would actually delay the result, starts independent work where useful and brings you the decisions only you can make.

Use it with a single agent or a team. No particular tracker, model, companion skill or background service is required.

## Try it

```text
Use orchestrate-progress to get our first pilot ready. Check the
current work and tell me what could delay it. Do the preparation
you can now. Delegate independent tasks when that saves time.
Get my approval before spending money, contacting anyone or
publishing. Verify the combined result and leave a short handoff.
```

For a plan only, say so. For a handoff, point to the current work record. If time, cost or review quality matters most, say which tradeoff to favour.

The agent can plan around a wait and record how to resume. Waking up later, enforcing exclusive access and recovering from crashes require support from the host or another service.

## Install

### In a project

Run the [Skills CLI](https://github.com/vercel-labs/skills/blob/main/docs/commands.md#skills-add) from the project root with Node.js and Git installed.

```sh
npx skills add zenflow/orchestrate-progress
```

Choose your agent and project scope if prompted. For manual installation, copy the [orchestrate-progress directory](skills/orchestrate-progress) into your agent's skills directory. The [core instructions](skills/orchestrate-progress/SKILL.md) work on their own. The [optional GitHub workflow](skills/orchestrate-progress/references/github.md) covers issues, concurrent changes, review and handoffs.

### Reuse the GitHub workflow separately

A small pull request may need the repository workflow even when it needs no orchestration. To make that workflow explicit for collaborators, install the directory in the project and add a pointer to the project's `AGENTS.md`. Adjust the path for your agent.

```text
For GitHub work, follow .agents/skills/orchestrate-progress/references/github.md.
Use orchestrate-progress when coordinating dependent work. This project's
specific instructions take precedence over the shared defaults.
```

Keep project-specific requirements, approval rules, build commands and deployment checks in the project. A personal installation helps its owner. A checked-in copy gives other contributors the same revision.

### In ChatGPT

Paste this into a chat with [Skills](https://help.openai.com/en/articles/20001066-skills-in-chatgpt) and GitHub access. Use the same prompt for updates.

```text
Install or update my personal ChatGPT skill orchestrate-progress from
https://github.com/zenflow/orchestrate-progress/tree/main/skills/orchestrate-progress
Use the current main branch. Include SKILL.md and references/github.md
from the same revision. If already installed, update it in place only
if the contents differ. Verify both files and report the source commit.
```

## Judge it on real work

Choose a milestone you can verify. Track elapsed time, external waits, how often you had to coordinate and what had to be repeated or fixed. Use actual timestamps and available usage data. See if a fresh session can pick up the next action without a recap.

Compare with similar work done without the skill. If a shorter prompt gives the same result with less effort, use it. One successful run alone cannot establish a speedup.
