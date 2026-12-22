# Ekansh Thakur, portfolio

Backend and applied-AI engineer in Bengaluru. This is a static site: one HTML page and its images, with no build step.

**Live:** https://ekanshthakur15.github.io

## What's here

| File | What it is |
|---|---|
| `index.html` | The whole site: layout, styles and the three mini games |
| `photo.jpg` | Headshot on the ID badge |
| `off-clock.jpg` | Polaroid photo in the contact section |
| `og.png` | 1200×630 link-preview image for LinkedIn, WhatsApp and similar apps |
| `favicon.svg` | Browser tab icon |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |

The résumé buttons download the PDF from Google Drive, so the file there must stay shared as "Anyone with the link".

## Publish on GitHub Pages

1. On GitHub, create a **public** repository named exactly `ekanshthakur15.github.io`. Don't add a README, `.gitignore` or licence.
2. In this folder, run:

   ```bash
   git init
   git add .
   git commit -m "Portfolio site"
   git branch -M main
   git remote add origin https://github.com/ekanshthakur15/ekanshthakur15.github.io.git
   git push -u origin main
   ```

3. In the repository, open **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, then branch `main` and folder `/ (root)`, and save.
4. After about a minute, the site is live at https://ekanshthakur15.github.io.

## Add a custom domain later

1. Buy the domain, for example `ekanshthakur.dev`.
2. At your registrar, add these DNS records:
   - `A` records for `@`: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - a `CNAME` record for `www`, pointing to `ekanshthakur15.github.io`
3. In **Settings → Pages → Custom domain**, enter the domain and save. Once it's verified, tick **Enforce HTTPS**.
4. In `index.html`, replace `https://ekanshthakur15.github.io/` in the `og:url` and `og:image` tags with the new domain, then commit and push.

## Updating the site

Edit `index.html`, then run:

```bash
git add .
git commit -m "Update site"
git push
```

GitHub Pages redeploys within about a minute.
