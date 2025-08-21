# Portfolio (GitHub Pages)

A single-file, responsive portfolio for showcasing interactive embeds (Claude Artifacts, YouTube, CodePen, Figma, etc.).

## Files
- `index.html` — main portfolio page (edit titles, links and embeds)
- `README.md` — this file

## Quick start
1. Create a new repository, e.g. `jussinurminen.github.io` *(for a user site)* or any name *(for a project site)*.
2. Add `index.html` to the repo. You can copy it from your editor or the provided canvas.
3. Commit and push to the `main` branch.

## Enable GitHub Pages
- Go to **Settings → Pages**.
- **Source**: *Deploy from a branch*.
- **Branch**: `main` (root), then **Save**.
- Your site will be available at `https://<username>.github.io/` (user site) or `https://<username>.github.io/<repo>` (project site).

## Customizing embeds
- **Claude Artifact**: replace the `src` URL inside the `<iframe>` with your own public artifact embed link.
- **YouTube / CodePen / Figma / Glitch**: replace the example `src` with your own embed URLs.
- If an external service blocks framing (X-Frame-Options), link to it instead of embedding.

## Local preview
You can simply open `index.html` in a browser. If you want a local server:

```bash
# Python 3
python3 -m http.server 8080
# then open http://localhost:8080 in your browser
```

## Add this site to LinkedIn
LinkedIn does **not** allow iframes in posts or profile sections. Add this portfolio as a **Featured** link in your profile, and optionally upload a cover image or screenshot.

## Security notes
- Do **not** commit secrets (tokens, API keys, .env files) into the repo.
- Prefer public demo artifacts that do not expose private data.
- Consider adding a `.gitignore` for local tooling (node_modules, .DS_Store, etc.), although this project does not require Node.

## License
MIT (or your preferred license).
