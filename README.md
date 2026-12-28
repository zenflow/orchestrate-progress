# Orchestrate Progress

An [agent skill](https://agentskills.io/) that helps you see where work stands and decide what to do next.

- **[GitHub workflow](skills/orchestrate-progress/references/github.md)** — Plan and review changes together in issues and pull requests so anyone can pick up where you left off.
- **[Coordination](skills/orchestrate-progress/SKILL.md)** — Decide what to start next by tracing the [critical path](https://www.apm.org.uk/resources/what-is-project-management/what-is-scheduling-in-project-management/#:~:text=The%20critical%20path%20approach), the chain of tasks that determines how soon you can finish.

**Example** — Two builds share a runner and a test device. Why build B first when A takes longer? B’s ten-minute test runs while A builds. **Same work. A third less time.**

![Starting with A takes 24 minutes. Starting with B takes 16. Both schedules overlap builds and tests on the same hardware.](assets/build-order.svg)

Coordination works with one agent or a team. No tracker required. Scheduled wake-ups, exclusive access and crash recovery depend on the host.

## Install

Both methods follow the latest [release](https://github.com/zenflow/orchestrate-progress/releases). To pin a version, use its tag, for example `zenflow/orchestrate-progress#v0.1.0`. Before the first release or to try unreleased changes, use `zenflow/orchestrate-progress#main`.

If your agent skips the built-in GitHub workflow on routine edits or reviews, add `For GitHub work, use orchestrate-progress.` to your ChatGPT instructions or the project's `AGENTS.md`.

You can also give standing permission there. Your host may still require approval for individual PRs.

> You may mark any PR you opened as ready for review once the work is complete and all applicable checks pass on the latest commit.

### In ChatGPT

If your account supports [Skills](https://help.openai.com/en/articles/20001066-skills-in-chatgpt), use the [install and update prompt](https://github.com/zenflow/skills/blob/main/docs/chatgpt.md) with `zenflow/orchestrate-progress` as the only repository.

### In a project

With Node.js and Git installed, run the [Skills CLI](https://github.com/vercel-labs/skills/blob/main/docs/commands.md#skills-add) from the project root for Codex and GitHub Copilot in VS Code.

```sh
npx skills add "zenflow/orchestrate-progress#stable" --project --agent codex github-copilot --copy --yes
```

Commit `.agents/skills/orchestrate-progress/` and `skills-lock.json` together. See the [project guide](https://github.com/zenflow/skills/blob/main/docs/project.md#update-skills) for updates.

## Does it help?

Compare similar work with and without the skill. Track time to a verified outcome, external waits, resource usage where available, rework and how often you had to step in. Can a fresh chat resume without a recap?
