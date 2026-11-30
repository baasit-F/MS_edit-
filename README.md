# Meridian Studio website

Static site with no build step. Files: `index.html`, `thank-you.html`, `404.html`, `netlify.toml`.

**Logo:** save your logo as `logo.png` in the repo root (it is used in the header, hero card, About section, footer and favicon). Until then a placeholder "M" badge is shown.

## Deploy to Netlify
1. Netlify → **Add new site → Import an existing project** → pick this GitHub repo and branch.
2. Leave **Build command** empty, set **Publish directory** to `.`, then click **Deploy**.
   (`netlify.toml` already sets both.)
3. **Domain management → Add a domain** → `meridianstudio.org`, then follow Netlify's DNS steps.
4. **Forms:** the contact form uses Netlify Forms and is detected automatically on deploy.
   Submissions show under **Site → Forms**. To get emails, go to **Forms → Form notifications → Add notification**.

Quick alternative: drag the folder onto https://app.netlify.com/drop.
