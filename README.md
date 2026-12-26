# Orchestrate Progress

An [agent skill](https://agentskills.io/) for deciding what to do next when several tasks compete for time, attention or the same resources.

> Use orchestrate-progress to prepare Friday's pilot. We have two builds to check and one test device. Ask me before inviting testers.

The [core](skills/orchestrate-progress/SKILL.md) identifies what could delay the goal and keeps independent work moving. It works with one agent or a team and needs no tracker. Waking up later, enforcing exclusive access and recovering from crashes require host support.

## Install

Both options include the [GitHub workflow](skills/orchestrate-progress/references/github.md). It applies to GitHub repository work, including small edits and reviews that need no coordination. If your agent misses it, add `For GitHub work, use orchestrate-progress.` to your ChatGPT instructions or the project's `AGENTS.md`.

### In ChatGPT

Paste into a chat with [Skills](https://help.openai.com/en/articles/20001066-skills-in-chatgpt) and GitHub access.

```text
Install or update my personal ChatGPT skill orchestrate-progress from
https://github.com/zenflow/orchestrate-progress/tree/main/skills/orchestrate-progress
Use the entire folder from one commit. Update in place only if needed.
Verify the installed files and report the source commit.
```

### In a project

Run the [Skills CLI](https://github.com/vercel-labs/skills/blob/main/docs/commands.md#skills-add) from the project root with Node.js and Git installed.

```sh
npx skills add zenflow/orchestrate-progress
```

Choose your agent and project scope if prompted. For manual installation, copy the [skill folder](skills/orchestrate-progress) into your agent's skills directory. Check it in to share the same revision with collaborators.

To let agents mark drafts ready for review without asking each time, add this to your project's `AGENTS.md`.

> For PRs you manage in this repository, you may mark a draft ready for review once implementation is complete and all applicable checks pass. Merging and publishing require separate approval.

## Does it help?

Compare similar work with and without the skill. Track time to a verified outcome, external waits, resource usage where available, rework and how often you had to step in. Can a fresh chat resume without a recap?
