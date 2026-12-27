# Orchestrate Progress

An [agent skill](https://agentskills.io/) for a single pull request or a whole project.

- **[GitHub workflow](skills/orchestrate-progress/references/github.md)** — Keep decisions, test results and open questions on the pull request so you can resume in a fresh chat without a recap.
- **[Coordination](skills/orchestrate-progress/SKILL.md)** — Decide what to start next by tracing the [critical path](https://www.apm.org.uk/resources/what-is-project-management/what-is-scheduling-in-project-management/#:~:text=The%20critical%20path%20approach), the chain of tasks that determines how soon you can finish.

**Example** — Two builds share a runner and a test device. Why build B first when A takes longer? B’s ten-minute test runs while A builds. **Same work. A third less time.**

![Starting with A takes 24 minutes. Starting with B takes 16. Both schedules overlap builds and tests on the same hardware.](assets/build-order.svg)

Coordination works with one agent or a team. No tracker required. Scheduled wake-ups, exclusive access and crash recovery depend on the host.

## Install

Both options include the GitHub workflow. If your agent skips it on routine edits or reviews, add `For GitHub work, use orchestrate-progress.` to your ChatGPT instructions or the project's `AGENTS.md`.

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
