# BookNook — Landing site

A quiet, single-file landing page for the **BookNook** Android app —
a cozy reading tracker with shelves, highlights, margin notes, and reading stats.

## Local preview

```bash
npm start
```

Then open <http://localhost:3000>.

## Structure

- `index.html` — the entire site (inline CSS, no external assets other than `logo.png`)
- `logo.png` — app icon
- `package.json` — `serve` static host
- `railway.json` — Railway deploy config

No CDNs, no external CSS/JS. Responsive down to 320px.
