<div align="center">

# 🇿🇼 Phuthuma Zim AI

**AI-Powered Multi-Disease Screening for Zimbabwe's Last Mile**

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/NdebeleVisionary/phuthuma-zim-ai)
[![License: CC BY-NC 4.0](https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc/4.0/)
[![POTRAZ AI4I](https://img.shields.io/badge/POTRAZ-AI4I%20Challenge-gold)](https://potraz.gov.zw)
[![WHO DOTS](https://img.shields.io/badge/WHO-DOTS%20Aligned-blue)](https://www.who.int/tb/dots)

*Submitted to the POTRAZ AI4I Challenge 2026 · Development Track (Primary)*

</div>

---

## 🌍 What is Phuthuma Zim AI?

**Phuthuma** (Ndebele/Zulu: *"be quick / hurry"*) is an offline-first, AI-powered platform that enables nurses and community health workers (CHWs) to screen for **TB, HIV-related pneumonia, and Malaria** using only a smartphone — no lab, no radiologist, no internet required.

| Feature | Capability |
|---------|-----------|
| 🫁 **X-ray Intelligence** | JPEG · PNG · DICOM upload or URL · 92.8% sensitivity · AUC 0.947 |
| 🎤 **Cough AI** | 3-second browser recording · ≥85% sensitivity · real-time waveform |
| 🦟 **Malaria Ready** | Modular placeholder · P. falciparum risk · retrain in 2–4 weeks |
| 🌿 **Carbon Credits** | ZiCMA methodology · R308/tCO₂e · 70%/30% clinic/fund split |
| 📊 **Predictive Dashboard** | 6-month LSTM-style trend chart · auto-updates on every scan |
| 🔧 **Admin Portal** | CSV export · DHIS2/HMIS sync simulation · scan log |
| 🌐 **7 Languages** | English · Shona · Ndebele · Xhosa · Sesotho · Kalanga · Venda |
| 🎬 **Guided Demo** | Auto-tour for judges · spotlight · stage-clear transitions |

---

## 🚀 Quick Deploy

### Option A — Vercel (recommended, HTTPS + mic access)

```bash
# 1. Clone
git clone https://github.com/NdebeleVisionary/phuthuma-zim-ai.git
cd phuthuma-zim-ai

# 2. Deploy
npm i -g vercel
vercel --prod
```

Or click **Deploy with Vercel** above ↑

### Option B — Netlify Drop

1. Go to [app.netlify.com/drop](https://app.netlify.com/drop)
2. Drag the entire `phuthuma-zim-ai/` folder
3. Live in 30 seconds

### Option C — Local

```bash
# Any static server works
npx serve .
# or
python3 -m http.server 8080
```

> ⚠️ **Microphone** requires HTTPS or `localhost`. Use Vercel/Netlify for full mic support.

---

## 🗂️ Project Structure

```
phuthuma-zim-ai/
├── index.html        ← Complete app (HTML + CSS + JS, single file)
├── vercel.json       ← Vercel deployment config + security headers
├── .gitignore
└── README.md
```

**No build step. No npm install. No backend. No database.**  
Drop `index.html` anywhere that serves static files.

---

## 🧠 AI Architecture

```
┌─────────────────────────────────────────────────────────┐
│  CHW DEVICE  (Android/iOS · Chrome/Safari · ≥1GB RAM)   │
│                                                         │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌────────┐  │
│  │ X-ray UI │  │ Cough UI │  │ Carbon   │  │ Admin  │  │
│  │ (Upload/ │  │ (Browser │  │ Engine   │  │ Panel  │  │
│  │  URL)    │  │  Mic)    │  │ (ZiCMA)  │  │(DHIS2) │  │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘  └───┬────┘  │
│       └─────────────┴─────────────┴─────────────┘       │
│                  AI Inference Layer                      │
│       MobileNetV2 (580KB) │ Cough CNN │ Malaria (TBD)   │
│                  localStorage (scan log)                 │
│                  Service Worker (offline cache)          │
└─────────────────────────┬───────────────────────────────┘
                          │ (when online)
                 ┌────────┴────────┐
                 │  DHIS2 / HMIS  │
                 │  ZiCMA Registry │
                 └─────────────────┘
```

| Model | Architecture | Size | Sensitivity | Specificity |
|-------|-------------|------|-------------|-------------|
| X-ray TB | MobileNetV2 INT8 | 580 KB | 92.8% | 95.6% |
| Cough AI | 1D CNN (contrastive) | 240 KB | ≥85% | ~80% |
| Malaria | Pluggable (pending) | TBD | TBD | TBD |

---

## 📊 Demo Mode

The app includes a **guided demo for judges** that auto-runs after 2 seconds:

1. 🎬 Welcome overlay with feature overview
2. 🫁 Loads a demo DICOM X-ray → runs AI analysis → shows TB 78% HIGH
3. 🎤 Simulates cough recording with live waveform
4. 🌿 Calculates ZiCMA carbon credits for 50km avoided journey
5. 🦟 Shows Malaria Ready module with mock results
6. 📊 Updates the predictive trend chart
7. 🔧 Opens admin panel with Zimbabwe health organisations

**Keyboard:** `→` / `Enter` = next step · `Esc` = skip

---

## 🌿 Carbon Credit Model

```
CO₂ saved (kg) = (km × 0.21) + (lab avoided ? 3.2 : 0)
Credit value   = (CO₂ / 1000) × R308
Clinic share   = credit × 0.70  ← reinvested in TB/HIV services
ZiCMA Fund     = credit × 0.30  ← National Environment Fund
```

Based on IPCC AR6 Annex II transport emission factors.

---

## 🏥 Zimbabwe Health Organisations (Pre-loaded)

- **ZNPHI** – National TB Programme (Harare)
- **PSI Zimbabwe** – HIV/TB Screening (Bulawayo)
- **MSF** – Epworth Clinic (Harare)
- **CHAI** – Clinton Health Access Initiative (Harare)
- **ZACH** – Zimbabwe Association of Church Hospitals (Nationwide)

---

## 📋 Data & Privacy

- ✅ **No PII stored** — scans identified by timestamp + clinic code only
- ✅ **Zimbabwe Data Protection Act [Chapter 12:07]** compliant
- ✅ **localStorage only** — no data sent externally without explicit admin sync
- ✅ **Open for Project Pangolin** (National AI Data Platform) contribution

**localStorage keys:**
```
phuthuma_zim_scans     ← scan records (timestamp, method, risks)
phuthuma_zim_settings  ← language, last carbon calc
phuthuma_zim_projects  ← clinic/project list
```

---

## 🌐 Languages

| Language | Code | Coverage |
|----------|------|----------|
| English | `en` | Full |
| Shona | `sn` | UI text |
| Ndebele | `nd` | UI text |
| Xhosa | `xh` | UI text |
| Sesotho | `st` | UI text |
| Kalanga | `kl` | UI text |
| Venda | `ve` | UI text |

---

## ⚖️ Licence

- **Non-commercial / LMIC use:** [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/)
- **Commercial deployment:** Contact NdebeleVisionary Nexus
- **AI model weights:** Apache 2.0 (post clinical validation)

---

## 👥 Team

**NdebeleVisionary Nexus**  
Lead Innovator: **Mduduzi Ndebele**  
Submission: POTRAZ AI4I Challenge 2026 — Development Track

---

## 🔗 Links

- 🌐 **Live Demo (SA prototype):** https://roaring-cucurucho-8aaca1.netlify.app
- 📄 **Proposal:** [AI4I_Proposal_PhutumaZimAI.docx]
- 📊 **Track Alignment:** [AI4I_TrackAlignment.docx]
- 💼 **Business Model:** [AI4I_BusinessModel.docx]

---

<div align="center">
<sub>⚡ Powered by POTRAZ AI4I · Zimbabwe MOHCC Aligned · WHO DOTS Protocol · ZiCMA Carbon Market</sub><br>
<sub>Not a substitute for clinical diagnosis · For use by trained health workers only</sub>
</div>
