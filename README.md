# Yashwanth Prabhu — portfolio

A static site: one HTML file plus images and data files. No build step, no package manager, no server code.

## Files
- `index.html` — the whole page (HTML, CSS and JS in one file)
- `resume.pdf` — downloadable resume; `resume.png` — image shown in the Resume viewer (re-render it if the PDF changes)
- `portrait.jpg` (960×1200) and `portrait-480.jpg` (480×600) — the hero photo, cropped to 4:5. To change it, replace both files with the same names and sizes and redeploy. Only someone who can push to the repo can change it; there is no upload on the page.
- `avatar.jpg` (192×192) — round profile picture on the "Follow on X" card; replace the file to change it.
- `world.json` — country shapes for the globe (from the world-atlas npm package, 110m, reduced to a `n` name property per country)

## Preview locally
The globe fetches `world.json`, which browsers block on `file://`, so serve the folder:

```
python -m http.server 8000
```

then open http://localhost:8000/ (VS Code "Live Server" works too).

## Settings (in index.html)
- **Colours** — the `:root` line at the top of the `<style>` block. `--acc` is the main ember accent, `--ember` the deep second glow; changing those two recolours the site. The site is dark-only. Use hex, `rgb()` or `hsl()` for `--acc`: the globe reads it back from the browser as `rgb()`.
- **`FORM_KEY`** (script) — Web3Forms access key for the contact form and the Ask me anything box (free at web3forms.com). Set; messages go to the inbox registered with that key. Web3Forms keys are meant to be public in page code. If it is ever emptied, the form validates input but then shows a "couldn't send" note pointing to email.
- **Ask me anything** — the anonymous box in "Recently" sends through the same `FORM_KEY`; messages arrive with the subject "Anonymous message from your portfolio". It collects no name or email. Both forms carry a hidden `botcheck` box to drop simple spam bots.

## Motion
The second `<script>` adds the background glows, scroll progress bar, section reveals and a cursor glow (mouse only). All of it switches off for visitors whose system asks for reduced motion, and content stays visible if the script fails.

## Third-party resources
Google Fonts, Devicon (jsDelivr) and d3 (cdnjs) load from CDNs; Devicon and d3 are pinned with Subresource Integrity hashes, so bumping a version means updating its `integrity` attribute. Both forms post to api.web3forms.com.

## Before going live
- In the Web3Forms dashboard, change the form's website from `localhost` to the live address once it is known.

## Hosting
Push to a GitHub repo and turn on GitHub Pages (Settings > Pages > deploy from branch), or import the repo into Vercel.
