# InAmigos Foundation — Landing Page

A modern, responsive NGO landing page built with plain HTML, CSS and JavaScript.

## Files
- `index.html` — page structure and content
- `style.css` — all styling (green/white/blue NGO theme, responsive layout, animations)
- `script.js` — navbar scroll effect, mobile menu, fade-in on scroll, animated counters
- `images/1.svg` – `images/4.svg` — original illustrations for hero, animal welfare, education and volunteers.
  Swap these for real photos any time: just replace the file (keeping the same name) or update the `src`
  attributes in `index.html` to point at your own `.png`/`.jpg` files.

## Run it locally

You don't need to install anything special — any static file server works.

**Option A — Python (already installed on most systems):**
```bash
cd inamigos
python3 -m http.server 8080
```
Then open `http://localhost:8080` in your browser.

**Option B — Node.js:**
```bash
cd inamigos
npx serve .
```

**Option C — VS Code:**
Install the "Live Server" extension, right-click `index.html`, choose "Open with Live Server".

**Option D — just double-click `index.html`:**
Works for viewing the design, but the browser will block some things (like `fetch`-based
features) under the `file://` protocol. A local server (A, B or C above) is recommended.

## Deploy it for free

**GitHub Pages**
1. Create a new GitHub repository and push these files to it.
2. Go to Settings → Pages → set Source to the `main` branch, root folder.
3. Your site will be live at `https://<your-username>.github.io/<repo-name>/`.

**Netlify**
1. Go to https://app.netlify.com/drop
2. Drag and drop the `inamigos` folder onto the page.
3. Netlify gives you a live URL instantly (you can add a custom domain later).

**Vercel**
1. Install the CLI: `npm i -g vercel`
2. Run `vercel` inside the `inamigos` folder and follow the prompts.

Any of the three works well for a static site like this one — no build step required.
