# MUSORICHO Wines & Spirits POS

A point-of-sale app for a liquor store: dashboard, sales screen, and product/inventory
management. Built with React, Vite, Tailwind CSS, lucide-react icons, and Recharts.
Data (products and sales) is saved to the browser's `localStorage`, so it persists
between visits on the same device/browser — there's no backend or database.

## Run it locally

```bash
npm install
npm run dev
```

Then open the URL Vite prints (usually `http://localhost:5173`).

## Put it on GitHub

```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/<your-username>/<your-repo>.git
git push -u origin main
```

## Publish it with GitHub Pages (recommended: automatic)

1. Push this project to a GitHub repo (steps above).
2. Open **`vite.config.js`** and set `base` to match your repo name exactly:
   ```js
   base: "/<your-repo>/"
   ```
   (If your repo is `musoricho-pos`, `base: "/musoricho-pos/"` is already set — no change needed.)
3. In your GitHub repo, go to **Settings → Pages** and set **Source** to **GitHub Actions**.
4. Push to the `main` branch. The included workflow at `.github/workflows/deploy.yml`
   will build the app and deploy it automatically. Check the **Actions** tab for progress.
5. Your site will be live at `https://<your-username>.github.io/<your-repo>/`.

## Publish it with GitHub Pages (alternative: manual, via `gh-pages`)

```bash
npm run deploy
```

This builds the app and pushes the `dist` folder to a `gh-pages` branch. Then in
**Settings → Pages**, set **Source** to **Deploy from a branch** and pick `gh-pages`.

## Notes

- This is a frontend-only demo: no login, no server, no real payment integrations
  (M-Pesa, card processing, etc.) — those need a backend to be secure and functional.
- Data lives in `localStorage`, so it's per-browser/device and not shared between
  cashiers or devices. Clearing browser data or using a different browser resets it.
- Use the "Reset demo data" option in the menu to restore the sample product catalog.
