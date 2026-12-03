# There's Always Money in the Banana Stand LLC

Static company website (HTML/CSS/JS, no build step) hosted on GitHub Pages.

## Files
- `index.html`: home page (hero, projects, services, approach, about, contact)
- `privacy.html`, `terms.html`: legal pages
- `styles.css`, `script.js`, `favicon.svg`: assets
- `.nojekyll`: tells GitHub Pages to serve the files as-is

## Local preview
```sh
python3 -m http.server 8000
# open http://localhost:8000
```

## Custom domain (when ready)
1. Add a `CNAME` file containing only the domain (e.g. `theresalwaysmoneyinthebananastand.com`).
2. At your DNS provider, add A records for the apex pointing to
   `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`,
   and a `www` CNAME pointing to `<github-username>.github.io`.
3. In GitHub repo Settings → Pages, set the custom domain and enable "Enforce HTTPS".

## Email
The contact address `hello@theresalwaysmoneyinthebananastand.com` is a placeholder.
Search and replace it across `index.html`, `privacy.html` and `terms.html` once the real address exists.
