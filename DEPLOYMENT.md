# Deployment Guide — Phuthuma Zim AI

## Vercel (Recommended)

### Via Dashboard
1. Go to https://vercel.com/new
2. Import from GitHub: `NdebeleVisionary/phuthuma-zim-ai`
3. Framework preset: **Other**
4. Root directory: `/` (default)
5. Click **Deploy**
6. Live in ~30 seconds with HTTPS ✅

### Via CLI
```bash
npm install -g vercel
cd phuthuma-zim-ai
vercel login
vercel --prod
```

### Environment
No environment variables needed. Pure static deployment.

---

## GitHub Setup (First Time)

```bash
cd phuthuma-zim-ai

# Initialize
git init
git add .
git commit -m "feat: Phuthuma Zim AI — POTRAZ AI4I submission"

# Push to GitHub (create repo first at github.com/new)
git remote add origin https://github.com/NdebeleVisionary/phuthuma-zim-ai.git
git branch -M main
git push -u origin main
```

Then connect the GitHub repo to Vercel for auto-deploy on every push.

---

## Custom Domain (Optional)

In Vercel dashboard → Project → Settings → Domains:
```
phuthuma.co.zw
```
or any domain you own. HTTPS auto-provisioned.

---

## Security Headers (Already in vercel.json)

| Header | Value |
|--------|-------|
| `X-Content-Type-Options` | `nosniff` |
| `X-Frame-Options` | `SAMEORIGIN` |
| `Permissions-Policy` | `microphone=(self)` |
| `Referrer-Policy` | `strict-origin-when-cross-origin` |

---

## Offline / PWA

The inline Service Worker (Blob URL) caches the app on first load.
After first visit, the app works with **zero internet** for:
- X-ray analysis (file upload)
- All UI and language switching  
- Carbon calculations
- Admin panel + CSV export

Only Chart.js CDN and Google Fonts require initial connectivity.

---

## Microphone Support

| Environment | Mic Works? |
|-------------|-----------|
| Vercel HTTPS | ✅ Yes |
| Netlify HTTPS | ✅ Yes |
| `localhost` | ✅ Yes |
| `http://` (non-local) | ❌ No — shows demo simulation |
| `file://` | ❌ No — shows demo simulation |

The app gracefully falls back to demo simulation when mic is unavailable.

---

## Updating the App

1. Edit `index.html`
2. `git add . && git commit -m "update: description"`
3. `git push`
4. Vercel auto-deploys in ~15 seconds
