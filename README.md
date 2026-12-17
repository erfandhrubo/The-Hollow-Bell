# The Hollow Bell

A first-person 3D survival horror demo that runs in the browser (Three.js, no build step).

## Host it free on GitHub Pages
1. Create a new GitHub repository, for example `hollow-bell`.
2. Upload `index.html` (and this README) to the repository root.
3. Open **Settings → Pages**. Under "Build and deployment" choose **Deploy from a branch**, pick `main` and `/ (root)`, then Save.
4. After a minute the game is live at `https://YOUR-USERNAME.github.io/hollow-bell/`.

## Controls
- Phone: left side moves, right side looks, buttons for Run, Duck, Use, Light.
- PC: click to look, WASD move, Shift run, C crouch, E use, F flashlight.

Three.js loads from cdnjs, so the page needs an internet connection the first time.

## Cinematic mode
On desktop the game adds bloom, a teal/orange film grade, lens aberration and a vignette (loaded from cdn.jsdelivr.net). Phones use a lighter CSS grade to keep the frame rate smooth.
