# AI code reviewer

**Status on 2026-12-27: working, with optional parts left.** Taken from the project's own chat, not re-checked.

Reviews every pull request with Claude, fixes the more serious findings, then reviews again. In use on Line Drawing Lukas Game.

- Code: https://github.com/rajtiller/ai-code-reviewer
- Original chat: "Independent AI code reviewer project"

## What's left

- [ ] **Raj:** decide whether to keep Codex reviewing alongside it.
- [ ] **Raj, then Claude:** decide whether the reviewer should review its own repo, then build that.
- [ ] **Claude, later:** tune it against a set of test reviews.
- [ ] **Optional, blocked:** a copy on the self-hosted git server, which has hit its repo limit.
