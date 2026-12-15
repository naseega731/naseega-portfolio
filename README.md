# Naseega S: Portfolio

A static website in HTML, CSS and JavaScript. There is no build step and nothing to install.

## Run it

Double-click `index.html`, or start a local server from this folder:

    python -m http.server 8000

Then open http://localhost:8000.

## Files

    index.html          page content
    css/styles.css      colours, layout, responsive rules
    js/config.js        your editable links
    js/main.js          menu, navigation highlight, link buttons
    assets/             profile placeholder and favicon

## Personalise

1. **Links:** fill in `js/config.js` (LinkedIn, LeetCode, TEXORA repo, Medicine Reminder repo).
2. **Photo:** put your photo at `assets/profile.jpg` (portrait, about 800 x 920 px, under 200 KB), then in `index.html` change `assets/profile.svg` to `assets/profile.jpg`.
3. **Resume:** put the PDF in `assets/` and set `resume` in `js/config.js`. A "Download Resume" button appears. The file will be public, so check what it contains.
4. **Text:** edit `index.html`.

Your email address and phone number are visible to anyone who visits the published site.

## Deploy on GitHub Pages

1. Create a repository, for example `naseega731.github.io`.
2. Upload the contents of this folder, so that `index.html` is at the top level.
3. In the repository, open Settings, then Pages. Choose "Deploy from a branch", `main`, `/ (root)`.

With that repository name the address is https://naseega731.github.io.

## Deploy on Vercel

Import the repository at vercel.com, choose the framework preset "Other", leave the build command empty and deploy.
