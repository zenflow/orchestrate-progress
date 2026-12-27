# Orchestrate Progress

An [agent skill](https://agentskills.io/) that optimizes for the **critical path** — the chain of tasks that determines how soon you can finish.

Two builds. One runner. One test device. **Which build goes first?**

![Starting with B takes 24 minutes. Starting with A takes 16. Both schedules use the same runner and test device.](assets/build-order.svg)

Both schedules overlap work. In this example, starting with A moves its ten-minute test off the critical path. It runs while B builds.

**Same work. A third less time.**

The [skill](skills/orchestrate-progress/SKILL.md) works with one agent or a team. No tracker required. Scheduled wake-ups, exclusive access and crash recovery depend on the host.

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

## Does it help?

Compare similar work with and without the skill. Track time to a verified outcome, external waits, resource usage where available, rework and how often you had to step in. Can a fresh chat resume without a recap?
