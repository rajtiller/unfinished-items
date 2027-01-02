# Line Drawing Lukas Game

**Status on 2026-12-27: works online; one fix isn't confirmed live.** Reported by the project's own chat, not re-checked.

An online party drawing game.

- Code: https://github.com/rajtiller/Line-Drawing-Lukas-Game
- Live site: https://line-drawing-pictionary.netlify.app
- Original chat: "Line Drawing Lukas Game repo"

## What's left

- [ ] **Raj:** open the live site and check it shows the drawing game. Monikers was once deployed over it by mistake, and the Monikers chat never heard that it was restored.
- [ ] **Raj:** deploy the latest commit (`0afb8bf`, which fixes lines lost after a quick reload): `git pull`, then `netlify deploy --prod`.
- [ ] **Claude:** recheck the live site after that deploy.
- [ ] **Raj:** play a real game on real phones. Testing so far was in automated browsers.
- [ ] **Raj:** say whether to fix this: on a bad connection, a player whose join reply gets lost is told their name is taken and can't get in. Confirmed by two independent reviews (2027-01-02).
