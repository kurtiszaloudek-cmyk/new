
# Design Trim LLC — Vercel-ready (fixed entry + lowercase image fallback)

- **Fix:** `index.html` uses a *relative* module import: `src/main.tsx` (prevents Vite Rollup resolve error on Vercel).
- **SafeImg:** Tries lowercase paths & common extensions automatically.
- Vite + React + Tailwind. Output `dist`.

## Deploy on Vercel
- Build: `npm run build`
- Output Directory: `dist`
- (Optional) Install: `npm ci`

If any image is missing at runtime, open the browser console—SafeImg logs all paths it tried.
