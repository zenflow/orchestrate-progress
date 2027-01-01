# Orchestrate Progress

An [agent skill](https://agentskills.io/) that helps you see where work stands and decide what to do next.

- **[GitHub workflow](skills/orchestrate-progress/references/github.md)** — Plan and review changes together in issues and pull requests so anyone can pick up where you left off.
- **[Coordination](skills/orchestrate-progress/SKILL.md)** — Decide what to start next by tracing the [critical path](https://www.apm.org.uk/resources/what-is-project-management/what-is-scheduling-in-project-management/#:~:text=The%20critical%20path%20approach), the chain of tasks that determines how soon you can finish.

**Example** — Two builds share a runner and a test device. Why build B first when A takes longer? B’s ten-minute test runs while A builds. **Same work. A third less time.**

![Starting with A takes 24 minutes. Starting with B takes 16. Both schedules overlap builds and tests on the same hardware.](assets/build-order.svg)

Coordination works with one agent or a team. No tracker required. Scheduled wake-ups, exclusive access and crash recovery depend on the host.

## Install

> Use [Manage Skills](https://github.com/zenflow/manage-skills#install) to install `zenflow/orchestrate-progress`.

This is a standard [Agent Skills](https://agentskills.io/specification) package. You can also use the [Skills CLI](https://github.com/vercel-labs/skills) directly or upload the [skill ZIP](https://github.com/zenflow/orchestrate-progress/releases/latest) to [ChatGPT](https://help.openai.com/en/articles/20001066-skills-in-chatgpt).

## Using the GitHub workflow

Search your chats for `owner/repo#123` to find discussions of an issue or pull request. Search for `Created owner/repo#123` to find the chat where your agent opened it.

If your agent skips the built-in GitHub workflow on routine edits or reviews, add `For GitHub work, use orchestrate-progress.` to your ChatGPT instructions or the project's `AGENTS.md`.

You can also give standing permission there. Your host may still require approval for individual PRs.

> You may mark any PR you opened as ready for review once the work is complete and all applicable checks pass on the latest commit.

## Does it help?

Compare similar work with and without the skill. Track time to a verified outcome, external waits, resource usage where available, rework and how often you had to step in. Can a fresh chat resume without a recap?
