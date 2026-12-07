# Setup

icon studio is a static site: two files and no build step.

| File | What it is |
| --- | --- |
| `index.html` | The whole app: layout, styles and the icon drawing code |
| `premades.js` | The premade folder looks, as embedded images |

## Run it locally

The page loads `premades.js` as a separate file, so serve the folder instead of double-clicking `index.html`:

```bash
git clone https://github.com/pelamarela/icon-studio.git
cd icon-studio
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Host your own copy

1. Fork this repository on GitHub.
2. In the fork, go to **Settings › Pages**.
3. Under **Build and deployment**, pick **Deploy from a branch**, branch `main`, folder `/ (root)`, and save.
4. After a minute the site is live at `https://<your-username>.github.io/icon-studio/`.

Any static host works the same way (Netlify, Cloudflare Pages, your own server): upload the two files.

## Requirements

- A current browser (Safari, Chrome, Firefox or Edge).
- macOS to apply the icons. The `.icns` holds every size from 16 to 1024 px, including retina.
- An internet connection only for the Poppins font; without it the page falls back to a system font.

---

© 2026 [pelamarela](https://vibe.pelamarela.com), powered by AI - made with 🤍
