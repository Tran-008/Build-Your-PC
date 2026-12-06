<div align="center">

<img src="./assets/banner.svg" alt="BUILD//YOUR//PC — India PC Builder" width="100%" />

<br/><br/>

[![HTML5](https://img.shields.io/badge/HTML5-Zero_Build-0f172a?style=for-the-badge&logo=html5&logoColor=00E5FF)](./index.html)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES_Modules-0f172a?style=for-the-badge&logo=javascript&logoColor=C6FF3D)](./data/cpus.js)
[![Redis](https://img.shields.io/badge/Redis-Price_Cache-0f172a?style=for-the-badge&logo=redis&logoColor=FF3D9A)](./lib/store.js)
[![Vercel](https://img.shields.io/badge/Vercel-Serverless_API-0f172a?style=for-the-badge&logo=vercel&logoColor=FFFFFF)](./vercel.json)

**A zero-dependency India PC builder web app where users pick, compare side-by-side, and compatibility-check PC parts — with shared Redis-cached Amazon India pricing and 1-click multi-item Amazon cart import.**

</div>

---

## ✨ Features

- **Choose & Side-by-Side Compare:** Every component category offers both **"Choose part"** (browse full catalog) and **"Compare"** (side-by-side spec comparison).
- **Curated India Parts Catalog (`data/`):**
  - `data/cpus.js` — **20 CPUs** (Intel 13th/14th Gen & AMD Ryzen 8000/9000)
  - `data/gpus.js` — **9 RTX 50-series GPUs**
  - `data/ram.js` — **21 RAM kits** (DDR4 & DDR5)
  - `data/ssds.js` — **21 SSDs** (Samsung, WD, Crucial, Kingston)
- **Live Compatibility Engine:**
  - Flags **AM5 CPU + DDR4 RAM** mismatches
  - Validates CPU `memorySupport` against chosen RAM type
  - Warns on high estimated power draw (`> 850 W`)
- **On-Demand Price Fetching + Shared Redis Cache:**
  - `api/prices.js` loads saved prices instantly on every visit without burning scraping credits.
  - `api/price.js` fetches fresh prices via **ZenRows** on demand (with a 10-minute per-product cooldown) and caches them in **Redis** (`lib/store.js`).
- **1-Click Amazon India Cart Import:** Builds an `amazon.in/gp/aws/cart/add.html` multi-item cart URL for all selected parts that have valid ASINs.

---

## 📂 Project Structure

```text
Build-Your-PC/
├── index.html        # Complete zero-build UI, compatibility engine & cart builder
├── vercel.json       # Static + /api routing rules
├── package.json      # Lists redis dependency for Vercel serverless functions
├── data/
│   ├── cpus.js       # 20 Intel & AMD CPUs
│   ├── gpus.js       # 9 RTX 50-series GPUs
│   ├── ram.js        # 21 DDR4/DDR5 RAM kits
│   └── ssds.js       # 21 NVMe SSDs
├── api/
│   ├── price.js      # On-demand ZenRows price fetch + cooldown guard
│   └── prices.js     # Returns all Redis-cached prices
└── lib/
    └── store.js      # Shared Redis client (REDIS_URL)
```

---

## 🚀 Run Locally & Deploy

### Local Preview
Open `index.html` directly in a browser, or run a static server:

```bash
npx serve .
# Open http://localhost:3000
```

### Deploy to Vercel (with Live Pricing)
1. Import this repo in **Vercel** (Framework Preset: **Other**).
2. Under **Vercel → Storage**, attach a **Redis** database (`REDIS_URL`).
3. Under **Settings → Environment Variables**, add `ZENROWS_API_KEY` (and optionally replace `buildurpc-21` in `index.html` with your Amazon Associates tag).
4. Redeploy — click **↻ PRICE** on any part or **↻ REFRESH ALL PRICES** in the cart.

> **Catalog Note:** Fill in verified Amazon India ASINs in `data/ssds.js` (and verify `data/gpus.js` ASINs) before production launch.

---

<div align="center">

Built by **[Tran-008](https://github.com/Tran-008)**

</div>
