# Monikers v2

**Status on 2026-12-27: code done and pushed; the live site may be running an old version.** Reported by the project's own chat, not re-checked.

A Monikers / Fishbowl party game where players can join from their phones to pick cards.

- Code: https://github.com/rajtiller/Monikers-v2 (latest commit reported: `f9c4658`)
- Original chat: "Monikers-v2 repo"

## What's left

- [ ] **Raj:** deploy the latest version from the Mac. Earlier deploys re-sent the old one because stray local files blocked `git pull`. In the Monikers-v2 folder, run `git status` first: the reset below throws away uncommitted changes to tracked files.
  ```
  git fetch origin
  git reset --hard origin/main
  npm install
  netlify deploy --prod
  ```
- [ ] **Raj:** on the live site, open a room and join from a second phone. Joining has never been tested against Netlify's real storage.
- [ ] **Raj:** add Lukas as a collaborator on the GitHub repo.
