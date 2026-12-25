# Maintaining orchestrate-progress

Read [README.md](README.md) and [the skill](skills/orchestrate-progress/SKILL.md) on the current branch before editing. For GitHub work, follow the [shared workflow](skills/orchestrate-progress/references/github.md). Treat example tasks as evaluation cases unless the user has asked for real execution.

## Keep the scope clear

- Keep purpose, installation and examples in the README. Keep instructions for the agent in the skill directory. Keep maintenance guidance here.
- Keep the core usable by one agent with no tracker, persistent storage, companion skill or background process. It should exploit available capabilities when worthwhile. Keep the GitHub workflow optional, usable on its own and subordinate to the consuming project's instructions.
- Keep project-specific policies, active work records, private evidence and user data in their own projects. Avoid maintaining a second backlog here.
- Before adding a rule, distinguish missing guidance from a missing capability, missing evidence or failure to follow existing guidance. Prefer the smallest change that fixes a repeatable problem.

## Verify a change

Define success before each trial. Use a fresh context, realistic inputs and a nearby case that calls for a different choice. Use read-only or disposable data. Check the resulting actions and evidence.

- An approval was requested but the receipt is uncertain. Can the agent verify the state before retrying and advance independent work?
- A scarce resource is free now. Does the agent compare completion times before assigning it? If the constraint disappears, does it change course?
- Two changes pass separately but disagree on a shared contract. Can the agent resolve ownership and check the combined result?
- A pull request landed while a device check remains. Can a fresh session find the outstanding evidence without repeating work or closing the issue?
- A straightforward request needs one edit. Can the agent finish it without imposing a coordination process?

Separate simulated time, actual elapsed time and estimates. Report what was measured, including missing data. Avoid drawing performance conclusions from one run.

After packaging changes, run `npx skills add . --list` from the repository root. Expect one skill named `orchestrate-progress`. Exercise installation in a disposable project, check that the relative reference resolves and confirm the core still works alone. Review the full diff and report any verification gaps.
