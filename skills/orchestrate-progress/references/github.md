# GitHub workflow

Use this guide on its own or with a coordinator. Follow the repository's instructions and the user's scope. Skip steps that add no value to the task. For a review-only request, leave the files and tracker unchanged.

## Start or resume

- Confirm the repository, visibility and intended base. Read the current `AGENTS.md`, relevant requirements and any instructions for the files in scope. Check the latest base and relevant branches, issues, comments, pull requests and checks. Reconcile old handoffs with that evidence.
- Respect the project's sources of truth. Keep agreed behaviour in its specification, technical decisions in the design and working conventions in project instructions. Keep proposals distinct from accepted decisions. Use the existing tracker. Avoid parallel status files or a second backlog.

## Track the outcome

Search first. Where GitHub Issues is the backlog, reuse one issue per outcome across chats. Describe the problem, relevant constraints and how to verify success. Link dependencies, decisions and pull requests. A small self-contained change can go straight to a pull request when appropriate.

## Coordinate changes

- Before parallel edits, claim the work on the issue or draft pull request when authorized. State the scope and branch, then recheck for competing claims. A quiet branch does not prove that its owner stopped.
- Start each independent change from the latest intended base with its own branch, working copy and pull request. Keep one writer per branch. If isolation is unavailable, serialize writes.
- Check shared behaviour, data, interfaces and deployment targets even when files differ. Link overlapping changes, agree on ownership and landing order, and pause only the overlap. Preserve others' work. Recheck the remote head before pushing.

## Review and verify

Review the full diff against the intended base. Give the reviewer the outcome, evidence, unresolved risks and anything they need to check. Reference the issue. Use `Closes #123` only if merging resolves the entire issue.

Respect merge and publication permissions separately. Before merging, check the latest base, approved revision and required checks. Test how the combined changes interact. Revisit approval when material changes invalidate the review. After merging, verify the resulting state and any expected deployment or release. Keep remaining work open when a device test, review or external outcome is still pending.

## Hand off across chats

Keep one coherent objective per chat. Suggest a fresh chat when the objective changes or context gets unwieldy. Push unfinished changes to an authorized review branch and link it from the issue or pull request. Note any paused work. Record only what a fresh session would miss about decisions, owners, verification, open questions and the next step. Keep private material in its approved location.

Give the user a short restart prompt pointing to the issue or pull request. If you cannot write, include the missing handoff and identify work still local.
