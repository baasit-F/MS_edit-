# Meridian Studio website

Static site with no build step. Files: `index.html`, `thank-you.html`, `404.html`, `netlify.toml`.

**Logo:** `logo.png` (512px master), `logo-256.webp` (used on the pages), `favicon.png`, `apple-touch-icon.png`.

**Link previews:** `og-image.jpg` (1200×630). `index.html` points to it at `https://meridianstudio1.netlify.app/og-image.jpg`; once meridianstudio.org is connected you can change that URL to `https://meridianstudio.org/og-image.jpg` (both keep working).

## Deploy to Netlify
1. Netlify → **Add new site → Import an existing project** → pick this GitHub repo and branch.
2. Leave **Build command** empty, set **Publish directory** to `.`, then click **Deploy**.
   (`netlify.toml` already sets both.)
3. **Domain management → Add a domain** → `meridianstudio.org`, then follow Netlify's DNS steps.
4. **Forms:** the contact form uses Netlify Forms and is detected automatically on deploy.
   Submissions show under **Site → Forms**. To get emails, go to **Forms → Form notifications → Add notification**.

Quick alternative: drag the folder onto https://app.netlify.com/drop.
