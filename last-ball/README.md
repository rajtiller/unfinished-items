# Last Ball

**Status on 2026-12-30: [online](https://last-ball.fly.dev) and on [Raj's Games](https://rajs-website.netlify.app).** Two players in two browser tabs joined a room and played a full round. Not tried on real phones yet.

An online game for 2 to 6 players. You secretly spread 10 balls over 10 baskets, a random basket drops each round, and the last player with balls wins.

- Code: https://git.lschaefer.xyz/vibe/last-ball (private, so you need to be signed in)
- Update it from the repo folder with `fly deploy --ha=false`. Rooms only work with a single server machine. Netlify isn't needed.

## What's left

- [ ] **Claude:** 3-letter room codes and a QR code to join, like the other games (codes have 4 letters now).
- [ ] **Claude, small:** stop the results table scrolling sideways on phones with 6 players.
- [ ] **Raj:** on a real iPhone, check that holding a basket removes a ball.
- [ ] **Raj, optional:** decide whether to move the repo to your own account.
