# Privacy Site — Norwegian 4x4 Timer

This folder contains the privacy policy website, hosted on GitHub Pages.

## Deployment

1. Create a **new public repo** named `norwegian-4x4-timer-privacy` in the `digirasplus` GitHub organization
2. Copy the contents of this folder to the repo root
3. Push to `main`
4. Enable GitHub Pages:
   - Go to Settings → Pages
   - Source: Deploy from a branch
   - Branch: main
   - Folder: / (root)
   - Save
5. Wait ~60 seconds for Pages to build
6. Verify live at: `https://digirasplus.github.io/norwegian-4x4-timer-privacy/`

## Files

- `index.html` — Self-contained privacy policy page (no external dependencies, OLED-dark theme matching the app)

## Updates

To update the policy:
1. Edit `index.html` in this repo
2. Update the `Effective Date` and `Last Updated` fields in the header
3. Push to `main`
4. GitHub Pages auto-rebuilds (~60s)

## Linking

Use this URL in:
- Play Store listing (`full-description.md` / app data)
- Play Console Data Safety form (privacy URL field)
- Privacy policy `.md` document (footer link)
- In-app link (if adding one later)

**URL:** `https://digirasplus.github.io/norwegian-4x4-timer-privacy/`
