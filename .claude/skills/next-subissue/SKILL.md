---
name: next-subissue
description: Implement the next open sub-issue of a parent tracking issue, in the order its sub-issues are listed, on a branch off the integration branch, open a PR that closes it against that branch, then watch CI and fix failed checks until green. Use when asked to "do the next sub-issue" of a plan (for example #43) or when /next-subissue is invoked with a parent issue and an integration branch.
---

# Next sub-issue

One linear pass through a tracking issue: the parent gives the order, the
sub-issue gives the task, and the PR closes the sub-issue. Do exactly one
sub-issue per run. Follow [`AGENTS.md`](../../../AGENTS.md) "Working loop" for
how the work itself is done.

## Inputs

- **Parent issue**: the tracking issue whose sub-issues are its tasks.
- **Integration branch**: the branch the PRs target (for example
  `dev/<parent>-build`), never `main` unless the owner says so. If the owner
  names neither, ask one plain question.

## Steps

1. **Find the next sub-issue.** List the parent's sub-issues in order
   (`gh api repos/{owner}/{repo}/issues/{n}/sub_issues`) and read the parent's
   body for any phase order. The next is the first open one in that order, not
   the lowest number. If the owner names which are already merged, trust that,
   and confirm against issue state. If none is open, stop and say so.
2. **Read the task.** Read the sub-issue in full, the `SPEC.md` section it
   cites, and recent `DECISIONS.md` entries. Note its `Depends on #N`
   lines; if one is still open, stop and say which.
3. **Branch.** Fetch the integration branch and branch from it as
   `type/short-description` ([`AGENTS.md`](../../../AGENTS.md) "Working
   loop"). If the integration branch isn't on the remote, branch from
   `main` and say so.
4. **Build to the task.** Test first, then the minimal code. Update `SPEC.md`
   when behavior changes, and record decisions in `DECISIONS.md`. Do only what the task
   asks; adjacent work becomes its own issue. If the task is ambiguous or the
   spec is silent, stop and say so on the issue instead of guessing.
5. **Verify.** Run `check` ([`AGENTS.md`](../../../AGENTS.md) "Commands"), filtering
   output to failures.
6. **Commit and push** the branch, with the attribution lines the session gives.
7. **Open the PR** with base the integration branch, titled
   `type(scope): imperative subject`, filling in
   `.github/pull_request_template.md` (summary, decisions, `Closes
   #<sub-issue>`, testing) and deleting its guidance comments. Use
   `gh api repos/{owner}/{repo}/pulls` (porcelain `gh pr` is refused). GitHub
   closes `Closes #<sub-issue>` only when a PR merges into the default branch,
   so a PR into an integration branch leaves the sub-issue open: whoever merges
   it closes the sub-issue (`state=closed`, `state_reason=completed`), and the
   integration branch's final PR to `main` lists `Closes` for every sub-issue.
8. **Watch it.** `subscribe_pr_activity` and end the turn. On each event, handle
   it as [`CLAUDE.md`](../../../CLAUDE.md) "Watching PRs" says: read the failing check's log tail, find the root cause, fix it on the same
   branch, show the same check passing, push. Merge the base in for a conflict;
   never rewrite history, skip, or weaken a check. A green event needs no
   message.
9. **Finish.** If the prompt says an orchestrator merges
   ([`sentinel`](../sentinel/SKILL.md)), end the turn with the PR open and
   green. Otherwise leave it for the owner to merge. When it is merged or
   closed, unsubscribe.

## Reporting

Say the sub-issue, the PR link, and CI's result. Name anything that needs the
owner, such as a behavior the task didn't call for, or a spec question you
raised.
