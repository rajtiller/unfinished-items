# Last Ball

**Status on 2026-12-27: code done and tested, not online.** Reported by the project's own chat; the deploy steps are from the repo.

An online game for 2 to 6 players. You secretly spread 10 balls over 10 baskets, a random basket drops each round, and the last player with balls wins.

- Code: https://git.lschaefer.xyz/vibe/last-ball (private, so you need to be signed in)
- Original chat: "Agent development planning"

## What's left

- [ ] **Raj:** do the one-time Netlify and Fly.io setup, about 10 minutes. Follow `DEPLOY.md` in the repo. Fly needs a card on file.
- [ ] **Raj:** go live from the repo folder. Keep `--ha=false`, because rooms only work with a single server machine.
  ```
  fly deploy --ha=false
  netlify deploy --build --prod
  ```
- [ ] **Raj, optional:** decide whether to move the repo to your own account.
- [ ] **Claude, small:** stop the results table scrolling sideways on phones with 6 players.
- [ ] **Raj:** on a real iPhone, check that holding a basket removes a ball.
