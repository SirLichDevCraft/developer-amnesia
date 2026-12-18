# Developer Amnesia

**Pick up an interrupted branch without losing staged work.**

You come back after a month. The last commit was a rename, the editor looks clean, and the real clue is already staged.

## Try it in Codex

> $developer-amnesia Where did I leave off on this branch? Give me one safe next step and leave the worktree untouched.

### Example result

**Last checkpoint** · The CSV writer moved to `csv_export.py`. The BOM compatibility test landed before the rename.

**In progress** · `git diff` is empty. `git diff --cached` shows a semicolon delimiter change with no matching test.

**Next step** · Check the expected separator for the target importer before updating the fixture.

## How it works

Run inside the checkout you left behind. The handoff distinguishes commits, staged changes, unstaged edits and relevant untracked files. It leaves branches and stashes alone.

## Install

Clone this agent skill, then start a new Codex session in the project you want to inspect.

```sh
git clone https://github.com/SirLichDevCraft/developer-amnesia.git ~/.agents/skills/developer-amnesia
```

[Read the skill](SKILL.md) · [Pair with Decision Archaeologist](https://github.com/SirLichDevCraft/decision-archaeologist) · [Intent Translator](https://github.com/SirLichDevCraft/intent-translator)
