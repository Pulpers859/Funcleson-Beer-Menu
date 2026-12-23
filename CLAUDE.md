# Funcleson Video Board

## Project
- Digital beer menu board for Funcleson Funkatorium
- Three self-contained pages with inline CSS/JS and no build step: `index.html` (the TV), `manage.html` (the owner's phone), `posters.html` (label slideshow)
- `beers.json` is the only source for beers, label art and settings. `manage.html` edits it by committing to `main` through the GitHub API, with a key kept on the phone
- So `main` changes without anyone pushing from this PC: always pull first, and never hand-edit `beers.json` from an old copy
- If `beers.json` cannot be loaded the TV keeps its last good list. If nothing is pouring it shows the house beers
- Spotify: the owner signs in on `manage.html`, which encrypts the login into `spotify.json` for the TV. The TV's private key is only in its address after `#tv=`. One TV per login, because Spotify replaces the token on each renewal
- Displayed on TV/monitor via Yodeck

## Repo
- Source of truth: `C:\Dev\Funcleson Video Board`
- GitHub: `https://github.com/Pulpers859/Funcleson-Beer-Menu.git`
- Stable branch: `main`
- Working branch: `main`
- Fetch and sync before normal work

## Rules
- Use `main` as the only normal working and push branch.
- Do not create side branches.
- Do not open or rely on pull requests.
- Only use another branch if the user explicitly asks for one in that session.
- For risky AI-agent experiments, use a detached sandbox worktree via `tools/New-AgentSandbox.ps1`; do not commit or push from the sandbox.
- If you make code or tracked-file changes, you must commit them and push them to `origin/main` before ending the task unless the user explicitly tells you not to.
- Do not leave code changes only in the local working tree when the intended outcome is for the repo to stay current across machines.
- Fix root causes, not surface symptoms
- Large media files (.afdesign, .png posters, PDFs) live in the directory but are NOT tracked in git
- Never use `innerHTML` in any page: beer names and check-ins are untrusted text. New outside services must also be added to the Content-Security-Policy tag
- Each page is one self-contained HTML file — preserve that architecture unless there's a strong reason to split
- Display target is a TV via Yodeck — test for that viewport
- If the user references prior work from another AI agent, another machine, another terminal, or another conversation, do not assume the visible diff or latest local commit tells the whole story.
- Before making new edits, rebases, resets, merges, or sync claims in that situation, perform an external-agent reconciliation pass.
- Reconciliation pass requirements:
  - Inspect any outside artifact the user provides, such as a transcript, chat export, screenshot, commit list, or claimed fix summary.
  - Compare each claimed change against the current local files, the local git history, and the current `main` branch on GitHub.
  - Tell the user plainly whether each claimed change is present, missing, partially landed, or overwritten.
  - Only after that comparison should you decide whether to pull, rebase, merge, patch missing work, or leave newer work intact.
  - Do not say the repo is fully assessed or in sync until this reconciliation step is complete whenever outside-agent work is part of the context.

## Structure
- `beers.json` — every beer: details, art paths, and `onTap`
- `spotify.json` — created by `manage.html`: public key and encrypted login
- `manage.html` — the owner page. It holds a key that can write to this repo, so keep its Content-Security-Policy tight and load no outside scripts
- `assets/posters/` — TV-sized label art (`thumb/` for menu rows, `full/` at 1080x1920 for `posters.html`, `up/` for photos added from the phone)
- `index.html` — the live app (self-contained HTML/CSS/JS)
- `posters.html` — full-screen label slideshow for a second screen, reads `beers.json`
- `assets/qr/Funcleson-Funkatorium-QR-Code.PNG` — QR code used by the app (referenced in index.html)
- `prototypes/` — style experiments (jukebox variants, untappd ticker)
- `support/` — non-runtime project material
- `support/docs/` — reference PDFs and guides (not tracked in git)
- `support/beer-posters/` — poster designs (not tracked in git)
- `support/reference-assets/photo-drop-qr.png` — tracked reference image, not part of the live board
