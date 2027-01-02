# Monikers v2

**Status on 2026-12-27: code done and pushed; the live site may be running an old version.** Reported by the project's own chat, not re-checked.

A Monikers / Fishbowl party game where players can join from their phones to pick cards.

- Code: https://github.com/rajtiller/Monikers-v2 (latest commit reported: `f9c4658`)
- Original chat: "Monikers-v2 repo"

## What's left

- [ ] **Raj:** deploy from the Monikers-v2 folder on the Mac: `npm install`, then `netlify deploy --prod`. The Mac copy now has the latest version, but nobody has confirmed it was deployed.
- [ ] **Raj:** on the live site, open a room and join from a second phone. Joining has never been tested against Netlify's real storage.
- [ ] **Raj:** add Lukas as a collaborator on the GitHub repo.
- [ ] **Raj:** say whether to fix this: on a bad connection, a player whose join reply gets lost is told their name is taken and can't get in. Confirmed by two independent reviews (2027-01-02).
