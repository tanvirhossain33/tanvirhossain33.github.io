# Tanvir Hossain — Personal Portfolio

A responsive, single-page static portfolio built with HTML, CSS and vanilla JavaScript. No dependencies, build step, backend, API keys, or external font services.

## Preview locally

Open `index.html` in a browser, or run `python -m http.server 8000` in this folder and visit `http://localhost:8000`.

## Publish with GitHub Pages

1. Confirm your GitHub username. For the username `tanvirhossain33`, create a public repository called `tanvirhossain33.github.io` (or use an existing personal Pages repository after checking its contents).
2. Upload `index.html`, `tanvir-hossain.jpg`, `.nojekyll` and optionally `README.md` to the root of the `main` branch. Do not upload the ZIP itself.
3. Go to repository **Settings → Pages**. Select **Deploy from a branch**, then **main** and **/(root)**, and save.
4. Check the deployment status under **Actions**, then open the URL displayed under Settings → Pages. For the personal site above, the expected URL is `https://tanvirhossain33.github.io/`.

Official guide: https://docs.github.com/en/pages/quickstart

## Git command alternative (new, empty repository only)

```bash
git init -b main
git add index.html tanvir-hossain.jpg .nojekyll README.md
git commit -m "Create personal engineering portfolio"
git remote add origin https://github.com/tanvirhossain33/tanvirhossain33.github.io.git
git push -u origin main
```

Enable Pages in Settings as described above. If the repository already exists, clone it and inspect its contents instead of initializing or overwriting it.

## Review before publishing

- Confirm career dates, titles, project descriptions and contact/profile links.
- The résumé section links to a PDF hosted on Google Drive. Anyone can download the file, including any personal contact details it contains. Review the PDF before replacing it.
- To update the résumé, upload a new version of the same Drive file or update both links in `#resume` if the file ID changes. Keep public viewing and downloading enabled.
- The portfolio uses a local copy of the GitHub profile photo. Replace `tanvir-hossain.jpg` to update it.
- Add AI project-specific repository URLs once confirmed. The site currently links to the GitHub profile only.
- Case studies are sanitized summaries of professional contributions, not official BRAC documentation. No internal endpoints, customer records, ticket numbers or sensitive architecture are included.
- AI benchmark metrics are from the author's learning project, not production savings. AI projects are separated from professional employment.
- Update the experience totals as time passes. No ongoing courses are listed.
