# IFFA Summit 2023 website

A static landing page for the IFFA Summit 2023 ("Innovation for Future Africa"), built with HTML, CSS and a little JavaScript. It needs no build step, so it can be hosted free on GitHub Pages.

## Folder layout

```
index.html      the page (must stay at the top level)
css/main.css    the styles
js/script.js    the image sliders
images/         photos, logo and video
scss/           the source files that main.css was made from (not needed to run the site)
```

## Put it online with GitHub Pages

1. Open your repository on GitHub (`IFFA-Summit-L`).
2. If an old folder called `iffa-summit-main` is in there, open it, click the three dots at the top right, choose **Delete directory** and commit. The site must not live inside a subfolder, because GitHub Pages looks for `index.html` at the top level.
3. Click **Add file**, then **Upload files**. Drag in everything from this folder: `index.html`, `README.md`, and the `css`, `js`, `images` and `scss` folders. Click **Commit changes**.
4. Go to **Settings**, then **Pages**. Under "Build and deployment", set the source to **Deploy from a branch**, pick the `main` branch and the `/ (root)` folder, then click **Save**.
5. Wait a few minutes. The site will be at `https://YOUR-USERNAME.github.io/IFFA-Summit-L/`.

## Preview on your computer

Double-click `index.html`. You need an internet connection, because Bootstrap, Font Awesome and the Manrope font load from the web.

## Updating later

Edit a file on GitHub (open it and click the pencil icon), or upload a new copy with the same name. The site refreshes in a minute or two.

## What was changed in this version

- Files moved to the top level so GitHub Pages can find `index.html`.
- Images compressed, so the page is about half its old size. `community4.png` is now `community4.jpg`.
- Added a page description and a browser tab icon.
