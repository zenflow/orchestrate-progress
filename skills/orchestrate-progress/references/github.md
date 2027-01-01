# GitHub workflow

Follow the user's scope and the repository's instructions. Use only the steps the task needs. For a review-only request, leave the files and tracker unchanged.

## Make references searchable

- Write every issue and pull request reference as `owner/repo#number`. Link to the item when possible, keeping that exact text visible.
- In your reply, include every issue and PR the user mentions, even in passing. Resolve URLs and shorthand from context. Never guess an ambiguous reference.
- When you create an issue or PR, verify it and say `Created owner/repo#number` once per item. Link the whole phrase so it stays searchable in Markdown.

## Start or resume

- Confirm the repository, visibility and intended base. Read the applicable `AGENTS.md` files, requirements and other local instructions. Check the latest base, relevant branches, issues, comments, pull requests and checks. Reconcile old handoffs with that evidence.
- Respect the project's sources of truth. Keep agreed behaviour in its specification, technical decisions in the design and working conventions in project instructions. Keep proposals distinct from accepted decisions. Use the existing tracker. Avoid parallel status files or a second backlog.

## Track the outcome

Search first. Where GitHub Issues is the backlog, reuse one issue per outcome across chats. Describe the problem, relevant constraints and how to verify success. Link dependencies, decisions and pull requests. A small self-contained change can go straight to a pull request when appropriate.

## Coordinate changes

- Before parallel edits, claim the work on the issue or draft pull request when authorized. State the scope and branch, then recheck for competing claims. A quiet branch does not prove that its owner stopped.
- Start each independent change from the latest intended base with its own branch, working copy and pull request. Keep one writer per branch. If isolation is unavailable, serialize writes.
- Check shared behaviour, data, interfaces and deployment targets even when files differ. Link overlapping changes, agree on ownership and landing order, and pause only the overlap. Preserve others' work. Recheck the remote head before pushing.

## Review and verify

Review the full diff against the intended base. Give the reviewer the outcome, evidence, unresolved risks and anything they need to check. Reference the issue. Use a closing keyword only if merging resolves the entire issue.

Mark a draft ready for review when asked to deliver the PR or when standing user or project permission applies. Otherwise leave it in draft without asking. If permission depends on who opened it, look for evidence beyond a shared GitHub login.

Respect explicit holds. Before acting, confirm the PR is an open draft, the work is complete and all applicable checks passed on the current head. Verify the result on GitHub before reporting or retrying, even after a timeout or rejection.

If blocked, report the PR, its state and the specific reason. Ask once for any missing approval to mark that PR ready. If the host overlooked explicit permission, report the mismatch without asking for it again. Retry a rejected transition only when new authorization or evidence addresses the rejection.

When asked to address PR feedback, check each outstanding comment against the current revision. Make and verify justified changes. Reply to each comment in its thread with what changed, why you disagree or what remains blocked. Leave resolution to the reviewer unless asked otherwise.

Respect merge and publication permissions separately. Before merging, check the latest base, approved revision and required checks. Test how the combined changes interact. Revisit approval when material changes invalidate the review. After merging, verify the resulting state and any expected deployment or release. Keep remaining work open when a device test, review or external outcome is still pending.

## Hand off across chats

Suggest a fresh chat when the objective changes or context gets unwieldy. Push unfinished changes to an authorized review branch and link it from the issue or pull request. Note any paused work. Record only what a fresh session would miss about decisions, owners, verification, open questions and the next step. Keep private material in its approved location.

Give the user a short restart prompt pointing to the issue or pull request. If you cannot write, include the missing handoff and identify work still local.
