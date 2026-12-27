# AI playtester

**Status on 2026-12-27: works, not turned on yet.** Taken from the project's own chat, not re-checked.

Plays a web game in a browser on each pull request and reports what's broken. In tests it cost 5 to 8 cents a run and found all five planted bugs on the last run.

- Code: https://github.com/rajtiller/ai-playtester
- Original chat: "AI playtester for web games"

## What's left

- [ ] **Raj:** turn it on by merging [Line Drawing PR #3](https://github.com/rajtiller/Line-Drawing-Lukas-Game/pull/3).
- [ ] **Raj:** delete the `claude/playtester-trial` branch on the [branches page](https://github.com/rajtiller/Line-Drawing-Lukas-Game/branches). It holds the planted bugs, so **don't merge it**.
- [ ] **Raj:** open the screenshot report linked from a PR comment once, to check the link works.
- [ ] **Raj, optional:** send its findings to the auto-fixer. The setup is in the repo but hasn't been tried live.
