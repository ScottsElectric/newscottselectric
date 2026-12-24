# Scott's Electric LLC — 757 Master Electrician Coastal Motion & 2026–2027 SEO/AEO Web App (`scottselectric.pro`)

Coastal Virginia Beach motion-engineered web application and 2026–2027 Local SEO / AEO / GEO authority architecture for **Scott's Electric LLC** — Licensed & Insured Virginia Master Electrician (VA Class A Contractor), 24/7 mobile service-area contractor serving Virginia Beach and all 7 cities of Hampton Roads (`757`). Direct Dispatch: `(757) 536-0478`.

## Core Architecture & Capabilities
- **Phone-First 24/7 Dispatch (`(757) 536-0478`)**: Direct `tel:7575360478` conversion hierarchy paired with Netlify-backed `quote-request` and `popup` callback forms (zero `mailto:` friction).
- **Coastal Virginia Beach Motion Engine (`CoastalScrollEngine.jsx`)**:
  - Synchronized **GSAP `ScrollTrigger` + `Lenis`** smooth scroll loop with sunlit Coastal Sand (`#FBF8F3`), Dune (`#F2ECE1`), and Deep Chesapeake Navy (`#0A1929`) surfaces (`Plus Jakarta Sans` + `Instrument Serif` Italic + `JetBrains Mono`).
  - **Coastal Virginia Beach Hero (`HiggsfieldHeroStage.jsx`)**, **Pinned 6-Card Stacked Scope Deck + Pinned 10-Frame Horizontal Film-Track (`ParallaxMotionReel.jsx`)**, and **Disjoint Field Archive (`MotionVaultGallery.jsx`)** utilizing **61 vision-verified jobsite WebP photos** + `crawlspace_raceway.mp4` (`38/38` unique rendered `<img>` elements on `/`).
- **Client-Side NEC Article 220.82 Load Calculator (`InteractiveQuoteCalculator.jsx`)**: Computes dwelling demand in Amps @ 240V and kVA alongside real 2026–2027 turnkey 757 cost ranges.
- **2026–2027 Local SEO, AEO (Answer Engine) & GEO (Generative Engine) Coverage**:
  - **31 Canonical Indexed Pages** (+ custom `noindex` `404.html`):
    - **14 Technical NEC Service Pages** (`/services/*`) built on `ServiceAuthorityView.astro` with per-page `ogImage`, NEC engineering cards, 4-step `HowTo` JSON-LD, verified field galleries, and 5–6 Q&As each.
    - **2 High-Citation Benchmark Guides** (`/guides/757-electrical-cost-guide/` & `/guides/757-electrical-permits-dominion-energy/`) with semantic HTML pricing & 7-city municipal permit matrices (`TechArticle` JSON-LD).
    - **50-Question Master Electrician FAQ Hub** (`/faqs/`) with live search & 9-category filtering (`FaqSearchExplorer.jsx`) + full 50-item `FAQPage` JSON-LD (**185 total indexed `FAQPage` Q&As site-wide**).
    - **7 Municipal City Hubs** (`Virginia Beach`, `Norfolk`, `Chesapeake`, `Newport News`, `Hampton`, `Portsmouth`, `Suffolk`) with 6 hyper-local Q&As and permit office metadata each.
  - **Complete 2026–2027 Crawl & AI Discovery Suite**:
    - `public/sitemap-index.xml`, `public/sitemap.xml` (31 canonical URLs), and `public/image-sitemap.xml` (all 61 vision-verified WebP photos + H.264 crawlspace video).
    - `public/robots.txt` explicitly welcoming Google, Bing, `OAI-SearchBot`, `GPTBot`, `ChatGPT-User`, `ClaudeBot`, `Claude-SearchBot`, `PerplexityBot`, `Google-Extended`, `Applebot-Extended`, and `DuckAssistBot`.
    - `public/llms.txt`, `public/llms-full.txt`, `/ax/` (`Dataset` schema), `public/.well-known/security.txt`, custom Scott's Electric PWA `manifest.json` + lighthouse favicons, and `scripts/submit-indexnow.mjs`.

## Commands
- **Regenerate SEO & LLM Manifests**: `node scripts/generate-seo-manifests.mjs`
- **Development Server**: `npm run dev`
- **Production Static Build**: `npm run build`
- **IndexNow Submission**: `node scripts/submit-indexnow.mjs`

---
&copy; Scott's Electric LLC — Licensed & Insured Virginia Master Electrician (`https://scottselectric.pro`).
