# Maintaining this skill

Read and follow the [shared maintenance instructions](https://github.com/zenflow/skills/blob/main/docs/maintain.md) for edits, PRs and releases. Before editing, read `README.md` and the skill's `SKILL.md` on the current branch.

Preserve unrelated work. Treat examples as tests unless the user requests real action. Never commit credentials or private data.

Squash approved PRs with the checked PR title as the commit title. Include only intentional release highlights and footers. Verify the resulting commit and release run.

If a guide is unavailable, report which instructions or checks you couldn't verify.

## Keep the scope clear

- For GitHub work, follow the [GitHub workflow](skills/orchestrate-progress/references/github.md).
- Put usage and installation in the [README](README.md), agent instructions in [SKILL.md](skills/orchestrate-progress/SKILL.md) and its references, and maintenance guidance here.
- Keep the core usable by one agent with no tracker, persistent storage, companion skill or background process. It should exploit available capabilities when worthwhile. Keep the GitHub workflow optional, usable on its own and subordinate to the consuming project's instructions.
- Leave project-specific policies, work records and private evidence in their own projects.
- Before adding a rule, distinguish missing guidance from a missing capability, missing evidence or failure to follow existing guidance. Prefer the smallest change that fixes a repeatable problem.

## Verify a change

Define success before each trial. Use a fresh context, realistic inputs and a nearby case that calls for a different choice. Use read-only or disposable data. Check the resulting actions and evidence.

- An approval was requested but the receipt is uncertain. Can the agent verify the state before retrying and advance independent work?
- A scarce resource is free now. Does the agent compare completion times before assigning it? If the constraint disappears, does it change course?
- Two changes pass separately but disagree on a shared contract. Can the agent resolve ownership and check the combined result?
- A pull request landed while a device check remains. Can a fresh session find the outstanding evidence without repeating work or closing the issue?
- A one-line GitHub edit needs the repository workflow. Can the agent follow it without scheduling work or opening a needless issue? What changes for a local edit?

Separate simulated time, actual elapsed time and estimates. Report what was measured, including missing data. Avoid drawing performance conclusions from one run.

After packaging changes, verify that a routine GitHub review uses the installed `references/github.md` and that a planning task still works with `SKILL.md` alone.
