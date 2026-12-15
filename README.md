# camshepherd.co.uk → camshepherd.com

GitHub Pages site whose only job is to redirect `camshepherd.co.uk` (and any path on it) to the same path on https://camshepherd.com.

- `index.html` handles the home page; `404.html` is an identical copy, so every other path also redirects (GitHub Pages serves `404.html` for unknown paths).
- Pages source: **Deploy from a branch → `main` / root**. Custom domain: `camshepherd.co.uk`, with **Enforce HTTPS** on.
- DNS (Squarespace): the four GitHub Pages A records and four AAAA records on `@`, and `www` as a CNAME to `camshepherd.github.io`.
