# MallueFoot

Fan-made eFootball database. Static site (HTML, CSS and JavaScript in `index.html`), no build step.

- Firebase Authentication and Cloud Firestore via the Firebase JS SDK 13.5.0 CDN
- Admin edits and publishes players, news, daily updates and packs
- Public visitors see only published records
- Not affiliated with KONAMI

## Deploy on GitHub Pages
1. Upload `index.html`, `.nojekyll` and `README.md` to the root of a repository.
2. Settings > Pages > Deploy from a branch > main > / (root) > Save.
3. Your site: https://YOUR-USERNAME.github.io/REPO-NAME/
4. Firebase console > Authentication > Settings > Authorized domains > add YOUR-USERNAME.github.io

## Security
The Firebase config in `index.html` is public by design. Access is controlled by your Firestore rules (admin UID only writes) and by Firebase Authentication. Never put passwords in the code.
