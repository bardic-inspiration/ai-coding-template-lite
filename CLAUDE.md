# CLAUDE.md

Claude Code–specific notes. [`AGENTS.md`](AGENTS.md) is the guide; Claude
Code loads only this file on its own, so it imports the guide here:

@AGENTS.md

## Watching PRs

After opening a PR, subscribe to its activity (`subscribe_pr_activity`) and
end the turn; CI results and review comments wake the session. Fix red CI on
the same branch. Unsubscribe once the PR is merged or closed. Don't watch a
spike's draft PR. Without that tool (a local session), run
`gh pr checks <number> --watch` before handing back.

## Configuration

| File | What it does |
|---|---|
| [`.claude/settings.json`](.claude/settings.json) | Pre-approves `check`, the test command, and read-only git. Blocks force-pushes and reading `.env` files. |
| [`.claude/hooks/session-start.sh`](.claude/hooks/session-start.sh) | In cloud sessions, installs dependencies at startup so `check` can run. |

## Skills

| Skill | When |
|---|---|
| [`ask-me`](.claude/skills/ask-me/SKILL.md) | The goal or scope is still fuzzy — interview to form intent. |
| [`grill-me`](.claude/skills/grill-me/SKILL.md) | A plan exists — stress-test it before building. |
| [`write-spec`](.claude/skills/write-spec/SKILL.md) | A goal is clear — write its design into the spec and file a parent issue with ordered, one-PR sub-issues, ready for `next-subissue`. |
| [`next-subissue`](.claude/skills/next-subissue/SKILL.md) | Build the next open sub-issue of a parent issue as a PR into an integration branch, and watch it to green. |
| [`sentinel`](.claude/skills/sentinel/SKILL.md) | Run a parent issue unattended (`/sentinel #<issue> /next-subissue`): one worker per sub-issue, merged into an integration branch after `check`, a review, then the final PR to `main` for the developer. |
| [`evaluate`](.claude/skills/evaluate/SKILL.md) | Score a spike, module, or feature against criteria with fixtures and measurements, recording each round as a baseline. |
