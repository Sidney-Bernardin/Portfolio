# AGENTS.md

Static portfolio site: plain HTML/CSS/JS, no build step, no tests, no linter. Do not add tooling.

- Deploy: push to `main` → `.github/workflows/static.yml` publishes **the entire repo** to GitHub Pages verbatim. Never commit anything that shouldn't be publicly served.
- Editable files are only `index.html`, `style.css`, `main.js`, and files under `golive/`, `gitogether/`, `urithiru/`, `nfl-discord-bot/` (screenshots + `readme.md`). `showdown-2.1.0/` and `highlight/` are vendored third-party libs — never edit them.
- Adding/updating a project touches two places: the `<div class="project" id="..." popover>` block in `index.html`, and (for rendered READMEs) the project name list in `main.js` — only `golive` and `gitogether` have their `readme.md` fetched and markdown-rendered.
- Local preview requires an HTTP server because `main.js` `fetch()`es the readmes (`fetch` fails on `file://`): e.g. `python3 -m http.server`.
