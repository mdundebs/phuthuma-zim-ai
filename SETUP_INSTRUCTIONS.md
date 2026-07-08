# Step-by-Step Setup — GitHub + Vercel

## PART 1: GitHub Repository

### Step 1 — Create GitHub Account (if needed)
→ https://github.com/signup
Use: username `NdebeleVisionary` (or your preferred handle)

### Step 2 — Create New Repository
1. Go to https://github.com/new
2. Repository name: `phuthuma-zim-ai`
3. Description: `🇿🇼 AI-powered TB/HIV screening for Zimbabwe's last mile · POTRAZ AI4I 2026`
4. Set to **Public**
5. ✅ Add README: **NO** (we have our own)
6. Click **Create repository**

### Step 3 — Upload Files
**Option A — GitHub web upload (no git needed):**
1. In your new repo, click **Add file → Upload files**
2. Drag all 5 files: `index.html`, `vercel.json`, `.gitignore`, `README.md`, `DEPLOYMENT.md`
3. Commit message: `feat: Phuthuma Zim AI — POTRAZ AI4I submission`
4. Click **Commit changes**

**Option B — Git CLI:**
```bash
git init
git add .
git commit -m "feat: Phuthuma Zim AI — POTRAZ AI4I submission"
git remote add origin https://github.com/NdebeleVisionary/phuthuma-zim-ai.git
git branch -M main
git push -u origin main
```

---

## PART 2: Vercel Deployment

### Step 1 — Create Vercel Account
→ https://vercel.com/signup
**Sign up with GitHub** (easiest — auto-connects repos)

### Step 2 — Deploy
1. Go to https://vercel.com/new
2. Click **Import Git Repository**
3. Select `phuthuma-zim-ai`
4. Settings:
   - Framework Preset: **Other**
   - Root Directory: `.` (leave blank)
   - Build Command: *(leave empty)*
   - Output Directory: `.` (leave blank)
5. Click **Deploy**

### Step 3 — Get Your URL
After ~30 seconds you'll see:
```
✅ phuthuma-zim-ai.vercel.app
```
This is your live HTTPS URL — microphone works immediately.

### Step 4 — Auto-Deploy on Push
Every `git push` to `main` automatically redeploys. 
No manual steps needed after initial setup.

---

## PART 3: Test the Live App

1. Open your Vercel URL
2. Wait 2 seconds → Demo welcome overlay appears
3. Click **▶ Start Demo**
4. Walk through all 9 steps (≈2.5 min)
5. Test real features:
   - Upload a chest X-ray → Analyse X-ray
   - Click Start Recording → allow microphone
   - Set km slider → Calculate & Offset
   - Open Admin Portal → Export Scans CSV

---

## Your Links to Share

After deployment, share these:

| Resource | Link |
|----------|------|
| 🌐 Live App | `https://phuthuma-zim-ai.vercel.app` |
| 💻 GitHub | `https://github.com/NdebeleVisionary/phuthuma-zim-ai` |
| 🎬 Demo | Click 🎬 button bottom-right of app |
| 📄 Proposal | Attach `phuthuma_zim_ai_proposal.docx` |

---

## Troubleshooting

| Issue | Fix |
|-------|-----|
| Mic not working | Must use HTTPS URL (Vercel/Netlify) not `file://` |
| Chart not loading | Check internet — Chart.js loads from CDN on first visit |
| Demo doesn't start | Refresh page — sessionStorage may have `pzimDemoSeenV2` set |
| SW registration error | Normal in Claude preview — works on Vercel |
| DICOM file not previewing | Expected — app shows stylised placeholder, analysis still works |
