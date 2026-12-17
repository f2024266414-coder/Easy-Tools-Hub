# EasyTools — GitHub Pages deployment

This is a static website. It does not require a server, database, build step, or paid hosting.

## Publish for free with GitHub Pages

1. Sign in to https://github.com/ or create a free account.
2. Select **New repository**.
3. Name it `easytools` (or another available name).
4. Set visibility to **Public**, then create the repository.
5. Select **Add file → Upload files**.
6. Upload all files and folders from this package. Make sure `index.html` is in the repository root, not inside another nested folder.
7. Commit the upload to the `main` branch.
8. Open **Settings → Pages** in the repository.
9. Under **Build and deployment**, choose **Deploy from a branch**.
10. Select branch **main** and folder **/(root)**, then click **Save**.
11. Wait for GitHub Pages to publish. Your site address will look like:
    `https://YOUR-GITHUB-USERNAME.github.io/easytools/`

If you name the repository `YOUR-GITHUB-USERNAME.github.io`, the site address will instead be:
`https://YOUR-GITHUB-USERNAME.github.io/`

## Before sharing your website

- Open the published link and test the tools on desktop and mobile.
- Update `contact.html` with a contact address you own, if you want visitors to email you.
- Review `privacy.html` and update it if you add analytics, advertising, forms, or other third-party services.
- The QR Code Generator uses an external QR service and requires internet access.
- The advertisement boxes are placeholders. They do not generate revenue. Apply to an advertising network separately and only add its approved code after acceptance.

## Updating the site

Edit the relevant file, upload the changed file to the same repository path, and commit the change. GitHub Pages will publish the update automatically after its deployment finishes.

## Files

- `index.html` — main EasyTools website (24 tools)
- `about.html` — About page
- `privacy.html` — Privacy Policy
- `contact.html` — Contact page
- `.nojekyll` — disables Jekyll processing
