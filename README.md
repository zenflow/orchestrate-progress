# Orchestrate Progress

One [agent skill](https://agentskills.io/), two independent uses.

- **[Coordination](skills/orchestrate-progress/SKILL.md)** — Spot delays early and keep independent work moving with one agent or a team.
- **[GitHub workflow](skills/orchestrate-progress/references/github.md)** — Even for a single PR, follow repo rules, verify changes and resume work in a fresh chat.

> Use orchestrate-progress to prepare Friday's pilot. We have two builds to check and one test device. Ask me before inviting testers.

Coordination needs no tracker. Scheduled wake-ups, exclusive access and crash recovery require host support.

## Install

If your agent skips the GitHub workflow, add `For GitHub work, use orchestrate-progress.` to your ChatGPT instructions or the project's `AGENTS.md`.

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
