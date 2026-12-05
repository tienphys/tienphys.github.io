# tienphys.github.io

Personal site of Tien Nguyen Dinh, built with Jekyll and the
[minima](https://github.com/jekyll/minima) theme (v3, via `remote_theme`),
hosted on GitHub Pages.

- `index.md`: the About page, which is also the home page (`/`)
- `blog.md`: the blog index (`/blog/`), grouped into *Non-relativistic* and *Relativistic*
- `_posts/`: posts. The 31 imported from ngdnhtien.github.io are `.html` files
  (kept as HTML so the LaTeX and code survive exactly); write new ones as `.md`.
- `_includes/custom-head.html`: favicon, KaTeX, and the structured data (JSON-LD) that tells Google who you are

## Publish (first time)

1. On GitHub, signed in as **tienphys**, create a new **public** repository named
   exactly `tienphys.github.io`. Leave it empty (no README).
2. In a terminal, from this folder:

   ```sh
   git init -b main
   git add .
   git commit -m "Personal site"
   git remote add origin https://github.com/tienphys/tienphys.github.io.git
   git push -u origin main
   ```

   No terminal? On the new repo's page click **uploading an existing file** and drag
   in everything in this folder (including the `_posts`, `_includes`, `_layouts`,
   `_sass` and `assets` folders), then **Commit changes**.
3. Repo **Settings → Pages**: Source = *Deploy from a branch*, branch `main`, folder `/ (root)`.
   After about a minute the site is live at https://tienphys.github.io.

## Profile photo

Save your photo as `assets/images/profile.jpg` (square, about 400×400 px) and push.
It appears on the home page and is used when the site is shared or shown in search.
Until then the page just shows no photo.

## Get found on Google

The site already has: a title and description containing your name, a `Person`
record with every spelling of your name (Tien Nguyen Dinh, Nguyễn Đình Tiến,
Tien Nguyen, Tien D. Nguyen, Terrence Nguyen, tienphys…) linked to your Scholar,
LinkedIn and GitHub profiles, a sitemap (`/sitemap.xml`), `robots.txt`, canonical
URLs, Open Graph tags and an RSS feed. What's left needs you, because it's tied to
your Google account:

1. **Google Search Console**: go to https://search.google.com/search-console, *Add property*
   → *URL prefix* → `https://tienphys.github.io/`. Choose the **HTML tag** method,
   copy the `content="…"` value, paste it in `_config.yml` under
   `webmaster_verifications: google:` (uncomment those two lines), push, then click *Verify*.
2. In Search Console: **Sitemaps** → submit `sitemap.xml`. Then **URL inspection** →
   `https://tienphys.github.io/` → *Request indexing*.
3. **Link to the new site from everything that ranks for your name already**. This is
   the biggest lever. Add `https://tienphys.github.io` to:
   Google Scholar profile (homepage field), LinkedIn (contact info → website),
   GitHub profile (website field), arXiv/ORCID if you have them, the QCMX/LPMC
   group member page, and the old Google Site.
4. **Old blog (ngdnhtien.github.io)**: either redirect it here or add a clear link at
   the top of its pages, so its existing ranking flows to this site instead of competing with it.
5. Expect a few days to a couple of weeks before searches for your name show the new site.

## Preview locally (optional)

```sh
bundle install
bundle exec jekyll serve
```

Then open http://localhost:4000.
