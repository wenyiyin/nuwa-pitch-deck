# Publishing

This folder is ready to deploy as a static website.

Files:
- `nuwa_pitch_deck_v1.html`: the published deck file
- `nuwa_pitch_deck.html`: redirect from the legacy direct URL to the published deck
- `nuwa_pitch_deck_old.html`: archived previous deck
- `index.html`: the website entry point for static hosts

The images already use relative paths, so you can upload this whole folder directly.

## Easiest option: Netlify Drop

1. Open <https://app.netlify.com/drop>
2. Drag this whole folder into the page
3. Netlify will generate a public URL

## GitHub Pages

1. Put this folder in a GitHub repository
2. Keep `index.html` in the published folder root
3. In GitHub repo settings, enable Pages from the branch root
4. Visit the GitHub Pages URL

## Local test

Run:

```bash
python3 -m http.server 8000
```

Then open:

<http://localhost:8000>
