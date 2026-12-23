# Funcleson Video Board

## Project
- Digital beer menu board for Funcleson Funkatorium
- Single-page HTML app (`index.html`) with inline CSS/JS
- Fetches the beer list from a published Google Sheet CSV (`CONFIG.sheetUrl` in `index.html`). As of 2026-12-23 that sheet is deleted (HTTP 410) and needs replacing
- If the sheet fails: saved copy (up to 24 h), then `menu.csv`, then the house beer posters. A deleted sheet puts `menu.csv` first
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
- Never use `innerHTML` in index.html: beer names and check-ins are untrusted text. New outside services must also be added to the Content-Security-Policy tag
- The app is one self-contained HTML file — preserve that architecture unless there's a strong reason to split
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
- `menu.csv` — backup tap list, same columns as the sheet; header only until filled in
- `assets/posters/` — TV-sized label art (`thumb/` for menu rows, `full/` at 1080x1920 for `posters.html`); the matching facts live in `POSTERS` in index.html
- `index.html` — the live app (self-contained HTML/CSS/JS)
- `posters.html` — full-screen label slideshow for a second screen (self-contained). Add a label by saving `assets/posters/full/<name>.webp` and listing it in `LABELS`
- `assets/qr/Funcleson-Funkatorium-QR-Code.PNG` — QR code used by the app (referenced in index.html)
- `prototypes/` — style experiments (jukebox variants, untappd ticker)
- `support/` — non-runtime project material
- `support/docs/` — reference PDFs and guides (not tracked in git)
- `support/beer-posters/` — poster designs (not tracked in git)
- `support/reference-assets/photo-drop-qr.png` — tracked reference image, not part of the live board
