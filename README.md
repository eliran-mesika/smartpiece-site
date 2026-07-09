# SmartPiece Site

Static public site for `smartpiece.mesikalabs.com`.

This repo is intentionally separate from the SmartPiece game repo:

```sh
/Users/eliranmesika/Repos/smartpiece-site
```

The game source of truth remains:

```sh
/Users/eliranmesika/Repos/SmartPiece
```

## Files

- `index.html`
- `support/index.html`
- `privacy/index.html`
- `terms/index.html`
- `assets/`
- `robots.txt`
- `sitemap.xml`
- `llms.txt`
- `CNAME`

## Local Smoke Test

```sh
cd /Users/eliranmesika/Repos/smartpiece-site
python3 -m http.server 8095 --bind 127.0.0.1
```

Then check `http://127.0.0.1:8095/`.
