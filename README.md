# flushedischopped legal pages

This folder contains static pages for GitHub Pages:
- `terms.html` — Terms of Service
- `privacy.html` — Privacy Policy
- `index.html` — landing page

## Before publishing
1. Replace `[ADD A CONTACT EMAIL OR DISCORD CONTACT]` in both documents with a contact method you control.
2. Verify the descriptions against the deployed code and actual data flows.
3. The supplied source includes exposed Discord/FunPay credentials and an API bearer token. Revoke/rotate them before publishing or sharing any source.
4. The supplied source did not show a message-deletion command. Update the documents if that feature exists elsewhere or is added later.
5. These are general-purpose drafts, not legal advice.

## Publish with GitHub Pages
1. Create a **public** GitHub repository, e.g. `flushedischopped-legal`.
2. Upload all three HTML files to the repository root.
3. Open **Settings → Pages**.
4. Under Build and deployment, choose **Deploy from a branch**, branch `main`, folder `/ (root)`, then Save.
5. Wait for GitHub Pages to publish. Your URLs will be:
   - `https://YOUR_GITHUB_USERNAME.github.io/flushedischopped-legal/terms.html`
   - `https://YOUR_GITHUB_USERNAME.github.io/flushedischopped-legal/privacy.html`
6. Paste the Terms URL and Privacy URL into the corresponding fields in Discord Developer Portal → your application → General Information.

Do not put bot tokens, cookies, API keys, or other secrets in this repository.
