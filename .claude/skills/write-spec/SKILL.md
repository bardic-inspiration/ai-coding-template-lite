---
name: write-spec
description: Turn a goal into a buildable track - the design written into SPEC.md, and a parent tracking issue divided into sub-issues, one PR each, ordered so next-subissue builds them in order. Use when asked to write a spec, plan an implementation, break work into sub-issues or PRs, or turn a fuzzy goal into a buildable track.
---

# Write a spec

[`SPEC.md`](../../../SPEC.md) holds the design. A **parent tracking issue**
holds the order: its body lists **sub-issues**, each one PR a single session can
finish, ordered so [`next-subissue`](../next-subissue/SKILL.md) can build them
one at a time with no further planning.

The output is a spec PR and issues. Build nothing.

## Inputs

Take these from the request. If one is missing and the request doesn't imply
it, ask, one plain question per message.

- **Goal**: what should be true when the work is done.
- **Parent issue**: an existing one to extend, or none, in which case create one.
- **Constraints** the developer has stated: what stays as it is, what is out of
  scope.

## Steps

### 1. Inventory

List everything the goal touches: modules, interfaces, formats, config, docs.
Facts only: purpose, consumers, and overlaps with items elsewhere. Measure what
can be measured instead of estimating it. Read the `SPEC.md` sections the goal
touches and recent `DECISIONS.md` entries.

Done when every item in scope appears with its consumers.

### 2. Settle decisions

Collect every choice the spec can't make for itself, and every place the spec is
silent or looks wrong ([`AGENTS.md`](../../../AGENTS.md) "Rules": don't guess at
the design). Ask about each one before writing, one per message. Decide
everything else yourself, and note the call for `DECISIONS.md`.

### 3. Write the design into the spec

In a PR, add the design to `SPEC.md` in the present tense, naming the parent
issue: what it is and why, the exact names, types, and paths wherever new, what
is not changing, and open questions. A task that depends on an open question is
left out until it is answered. Record each decision the PR acts on in
`DECISIONS.md`. Each meaning lives in one place; tasks point at the spec
instead of restating it.

### 4. Divide

1. **Cut tasks.** One task is one PR that leaves `main` working and the spec
   matching the code. Size each for one session; split one that would need a
   handoff.
2. **Order them.** A task depends on another only if it uses what that one
   builds. Foundations first, then consumers, then cleanup; tie-break by risk,
   lowest first. One linear track.

Done when every design section names exactly one task, and no task depends on a
later one.

### 5. Write the tasks

Each sub-issue body has:

- **First line**: `Part of #<parent> (k of n). Depends on: <#issues | none>.`
- **What**: the change in two or three sentences.
- **Spec**: the `SPEC.md` section it builds.
- **Acceptance criteria**: testable, each one a failing test to write first.
- **Out of scope**: stated.
- **Footer**: the footer the session requires on GitHub posts.

### 6. Post

Draft every body as a file in the scratchpad, then post with `gh api`:

1. **Create the sub-issues**:
   `gh api repos/{o}/{r}/issues -f title=... -F body=@<file>`. Record each
   issue's `number` and `id`.
2. **Rewrite the dependency lines** with the real issue numbers, and patch each
   body.
3. **Link the hierarchy**, in order. Linking takes the sub-issue's `id`, not its
   number:
   `gh api -X POST repos/{o}/{r}/issues/{parent}/sub_issues -F sub_issue_id=<id>`.
4. **Write the parent body**: the goal, an order table with each sub-issue's
   number and dependencies, and what is out of scope.
5. **Open the spec PR**, citing the parent; the developer reviews it before the
   tasks are built.

Done when the parent's sub-issue count matches the tasks, and
`gh api repos/{o}/{r}/issues/{parent} --jq .sub_issues_summary` confirms it.

## Report

Link the parent and the spec PR, and list the sub-issues in order with their
dependencies. Name the calls the developer may want to revisit, any open
questions that held tasks back, and which issue `next-subissue` starts with.
