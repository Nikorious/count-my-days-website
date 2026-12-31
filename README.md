# Count My Days website

A static website for Count My Days. No build step or external dependencies are required.

## Local preview

Run `python3 -m http.server 8000` in this folder, then visit http://localhost:8000/. The privacy and support pages are available at `/privacy/` and `/support/`.

## Deployment

Push the site to the repository’s `main` branch. In GitHub Settings → Pages, select **Deploy from a branch**, choose **main** and **/(root)**, and save. GitHub Pages serves the directory index files directly. Relative links also work under the repository subpath.
