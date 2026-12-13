# Learn to code for free: landing page

A standalone static site for the book's download page. One HTML file, one stylesheet, the fonts it uses, and one image. No framework, no build step, no dependencies, no analytics, no trackers, no third-party requests.

## Files

```
index.html        the page
style.css         all the styling
hero.webp         the illustration (WebP, 1000x563, 8 KB)
fonts/            Aime 400 and KMR Melange Grotesk 350/500/600, as woff2
.nojekyll         tells GitHub Pages to publish the files as they are
```

Total weight is about 250 KB, most of it fonts, all of it from the same host.

## Publishing on GitHub Pages

1. Create a repository and put the contents of this directory in its root, so `index.html` sits at the top level of the repo.
2. In the repository: Settings, Pages, Source: Deploy from a branch, Branch: `main`, Folder: `/ (root)`. Save.
3. The page appears at `https://<username>.github.io/<repo>/` within a minute or two.

All paths in the page are relative, so it works at a repo subpath, at a custom domain, or opened straight from a folder. Nothing needs to be installed or built.

## The download button

`index.html` has one link on the page, the "Get the book" button, pointing at the content locker's direct link:

```
https://trkoffer.org/cl/i/1xjnnx
```

Two things live on the locker's side, not in this directory:

- The locker's **Redirect URL** must be the book PDF, so a visitor who finishes the offer lands on the download.
- The button opens the locker in a new tab, so the page stays open behind it.

If the locker link ever changes, edit that one `href` in `index.html`. There is no other place it appears.

## Changing the page

Edit `index.html` directly. The colours are at the top of `style.css` as custom properties: `--page` (ground), `--ink` and `--ink-2` (type), `--accent` (coral). Changing those four values restyles the whole page.
