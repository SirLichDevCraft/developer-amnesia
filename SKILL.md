---
name: developer-amnesia
description: Resume abandoned or interrupted development work by reconstructing intent and current state from local Git history, uncommitted changes, branches, tests, and project notes.
---

# Developer Amnesia

Reconstruct the most likely next step from local repository evidence, then give the developer a compact, actionable handoff. Do not assume an old TODO still reflects current priorities. Do not edit files unless asked.

## Workflow

1. Establish the repository and worktree state with `git status --short --branch` and `git log -5 --oneline --decorate`. Compare `git diff --cached` with `git diff` so staged work and later edits stay distinct. Review relevant untracked files separately. Preserve all uncommitted work.
2. Find recent activity and unfinished clues. Inspect changed files, TODO/FIXME markers, draft notes, open branches, and relevant commits with `rg -n "TODO|FIXME|WIP|unfinished" .`, `git branch -avv`, `git diff`, and `git log --all --oneline -- path`.
3. Check the actual code and tests around each clue. Run no commands that mutate files or external services. Do not infer that a branch is abandoned solely from its age.
4. Rank candidate work by concrete evidence: partial implementation, failing or missing tests, recent commits, linked issue identifiers, and explicit notes. Identify conflicting or stale signals.
5. Return a brief handoff: likely task, evidence with paths and commit IDs, current stopping point, exact next steps, and confidence. Ask one focused question only if evidence cannot resolve a decision that blocks safe progress.

## Safe Git inspection

Keep inspection read-only. Avoid checkout, reset, clean, stash, cherry-pick, revert, amend, and fetch. Do not expose secrets found in notes or diffs; mention their location without reproducing contents.

```sh
git status --short --branch
git log -5 --oneline --decorate
git branch -avv
git diff --stat
git diff -- path/to/file
git log --all --oneline -- path/to/file
rg -n "TODO|FIXME|WIP|unfinished" .
```
