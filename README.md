# Bluepeak Digital — Netlify-ready build

This version has **Netlify Forms** wired in (no external service).

## Deploy (Git or Drag & Drop)

### Option 1 — Connect GitHub
1. Push these files to a GitHub repo.
2. In Netlify: **Add new site → Import from Git** → select your repo.
3. Build command: `npm run build` — Publish directory: `dist`.
4. Deploy. Your URL will be `https://<yoursite>.netlify.app`.

### Option 2 — Drag & Drop (no Git)
1. On your computer:
   ```bash
   npm install
   npm run build
   ```
   This creates a `dist/` folder.
2. In Netlify: **Site → Deploys → Deploys** → **Drag & drop** the `dist/` folder.

## Netlify Forms (already configured)
- The contact form posts to Netlify automatically (`data-netlify="true"` + hidden fields).
- After a successful submit, users go to `/thank-you` (included as a static page).
- Submissions appear in **Netlify → Forms**.

## Edit content
- Main content file: `src/BluepeakLanding.jsx`
- Title/meta: `index.html`
- Colors, spacing: Tailwind classes in the JSX.

## Local preview
```bash
npm install
npm run dev
```
Open the printed localhost URL.