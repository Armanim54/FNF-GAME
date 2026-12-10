# Friday Night Funkin web app

## Publish with GitHub Pages
1. Create a GitHub repository.
2. Upload the contents of this folder so `index.html` is at the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/(root)`, then Save.
5. Wait for the Pages site to publish, open its URL in Chrome, and use the install option in the address bar or Chrome menu if available.

## Important upload note
The game HTML is about 60 MB. GitHub's browser uploader rejects files over 25 MB. The normal Git push limit is generally 100 MB per file, so use Git from the Chromebook's Linux environment to upload `index.html` (rather than trying to upload it in the GitHub webpage).

The game HTML is intentionally not precached by the service worker because it is large. An internet connection is required to load the game; offline play is not provided by this package.
