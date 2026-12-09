# USBFlow website — deployment notes

This folder is a self-contained static site: plain HTML, CSS, one small JavaScript file, and local SVG icons. There is no build step, no server, no database, and no external service. It can be uploaded as-is to Cloudflare Pages or GitHub Pages.

These notes are for whoever publishes the site. They are not customer-facing and are not linked from the pages. Do not add product internals, credentials, or private operational details here.

## Preview locally

From the repository root:

```powershell
python -m http.server 8080 --directory website
```

Open `http://localhost:8080`. Any static file server works.

## Publish on Cloudflare Pages (recommended)

Cloudflare Pages is free for static sites, provides HTTPS, and supports custom domains. It also reads the included `_headers` file.

### Direct upload

1. Sign in at <https://dash.cloudflare.com/>.
2. Open **Workers & Pages** &rarr; **Create** &rarr; **Pages** &rarr; **Upload assets**.
3. Name the project, for example `usbflow`.
4. Upload the **contents** of this `website/` folder so `index.html` is at the upload root.
5. Deploy. The first URL looks like `https://usbflow.pages.dev`.
6. To update, create a new deployment and upload the folder again.

### Git integration

1. Push the repository to GitHub or GitLab.
2. In Cloudflare Pages, choose **Create** &rarr; **Pages** &rarr; **Connect to Git**.
3. Select the repository.
4. Use **Framework preset: None**, leave the build command empty, and set the output directory to `website`.
5. Deploy. Pushes to the production branch redeploy automatically.

### Custom domain

1. Open the Pages project &rarr; **Custom domains**.
2. Add the domain, for example `www.example.com`.
3. If the domain uses Cloudflare DNS, the CNAME is added automatically. Otherwise point a CNAME at `<project>.pages.dev`.
4. Wait for the certificate, then enable **Always Use HTTPS** if needed.

Preview deployments get a unique URL. Use one stable production domain for public links.

## Publish on GitHub Pages

GitHub Pages is free for public repositories and provides HTTPS. It does not read `_headers`, so those headers do not apply there.

### GitHub Actions

1. Push the repository to GitHub.
2. Open **Settings** &rarr; **Pages** &rarr; **Build and deployment** &rarr; **Source: GitHub Actions**.
3. Add `.github/workflows/pages.yml`:

```yaml
name: Deploy website to Pages

on:
  push:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: pages
  cancel-in-progress: true

jobs:
  deploy:
    runs-on: ubuntu-latest
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    steps:
      - uses: actions/checkout@v4
      - uses: actions/configure-pages@v5
      - uses: actions/upload-pages-artifact@v3
        with:
          path: website
      - id: deployment
        uses: actions/deploy-pages@v4
```

4. Push to `main`. The site publishes from `website/`.
5. The project URL is normally `https://<user>.github.io/<repo>/`. All page links are relative, so they work under that path.

### Branch deployment

1. Create a `gh-pages` branch whose root contains the contents of `website/`.
2. Open **Settings** &rarr; **Pages** &rarr; **Source: Deploy from a branch**.
3. Select `gh-pages` and `/ (root)`.
4. Push to that branch to update.

### Custom domain

1. Open **Settings** &rarr; **Pages** &rarr; **Custom domain**, enter the domain, and save.
2. At your DNS provider:
   - `www.example.com`: CNAME to `<user>.github.io`.
   - Apex domain: use the A records GitHub documents for Pages, or an ALIAS/ANAME record if available.
3. Wait for DNS, then enable **Enforce HTTPS**.

## Before publishing

- [ ] All pages and local assets load over HTTPS.
- [ ] Mobile navigation works; every link resolves.
- [ ] Download links point at the intended beta release.
- [ ] The checksum on the download page matches the published installer.
- [ ] The legal page still carries its placeholder notice until review is complete.
- [ ] No credentials, private keys, customer data, or internal notes are in this folder.
- [ ] Screenshots are real product screenshots, not mockups presented as real.

## Content rule

The public site describes benefits, pricing, downloads, activation steps, and support. It deliberately does not describe architecture, protocols, internal components, source layout, or operational configuration. Keep it that way when editing.
