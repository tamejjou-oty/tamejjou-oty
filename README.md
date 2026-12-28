<p align="center">
  <img src="assets/header.svg" alt="Othmane Tamejjou — Software Engineering Student and Developer" width="100%" />
</p>

<p align="center">
  <a href="#about-me">About</a> ·
  <a href="#featured-projects">Projects</a> ·
  <a href="#additional-projects">More</a> ·
  <a href="#websites--portfolio">Websites</a> ·
  <a href="#technical-skills--technologies">Skills</a> ·
  <a href="#github-statistics">Stats</a> ·
  <a href="#current-focus--what-i-build">Focus</a> ·
  <a href="#contact--social-links">Contact</a>
</p>

---

## About Me

I am **Othmane Tamejjou**, a software engineering student based in **Morocco**. I build practical, local-first desktop applications, automation utilities, and business websites focused on reliability, clarity, and real operational use.

- **Desktop Software** — Windows applications built with **Tauri 2 (Rust)**, **React + TypeScript**, **Python**, and **SQLite** for technical SEO auditing, lead generation, and supplier catalog management.
- **Automation & Data Tooling** — Web scrapers, price and stock monitors, WooCommerce REST API sync pipelines, and structured Excel and PDF reporting tools.
- **Web & E-Commerce** — Custom HTML, CSS, and JavaScript websites, **Laravel** product sites, and **WordPress / WooCommerce / Shopify** online stores.

---

## Featured Projects

<table>
<tr>
<td width="50%" valign="top">

### <a href="https://github.com/tamejjou-oty/seo-audit">SEO TOP AUDIT</a>
<p align="center">
  <a href="https://github.com/tamejjou-oty/seo-audit">
    <img src="assets/seo-top-audit-logo.png" alt="SEO TOP AUDIT Logo" width="210" />
  </a>
</p>

A free, open-source, local-first Windows desktop application for technical SEO auditing. Runs locally with no mandatory account, cloud backend, or subscription.

- **94 automated diagnostic rules** across **13 diagnostic modules** covering indexability, content, images, links, HTTP, security, social tags, structured data, `hreflang`, accessibility, performance, CMS/e-commerce, and optional AI search checks
- Optional local headless Chromium **JavaScript rendering** with automatic static HTTP fallback
- Historical **crawl comparison**, CLI entrypoint, and MCP server integration
- Multilingual **Client and Developer PDF reports** (English, French, and Arabic with RTL shaping) plus CSV, TSV, JSON, HTML, and XLSX exports
- Test suites documented in the repository: `708` Python tests, `215` frontend tests, and `51` Rust tests

**Stack:** `Python` · `Tauri 2` · `Rust` · `React` · `TypeScript` · `SQLite`  
**License:** MIT (source code)  
**Release Status:** Source code **`v2.0.3`** is available on GitHub; the latest published GitHub Release tag is **`2.0.1`**. Prebuilt **`v2.0.3`** binary installer distribution is temporarily held pending LGPL compliance review. *Clean UI screenshots are planned in the repository roadmap.*  
**Links:** [Repository](https://github.com/tamejjou-oty/seo-audit) · [Releases](https://github.com/tamejjou-oty/seo-audit/releases) · [Issues](https://github.com/tamejjou-oty/seo-audit/issues)

</td>
<td width="50%" valign="top">

### <a href="https://github.com/tamejjou-oty/leadpulse-desktop">LeadPulse Desktop</a>
<a href="https://github.com/tamejjou-oty/leadpulse-desktop">
  <img src="assets/leadpulse-desktop.png" alt="LeadPulse Desktop — Global Lead Discovery Engine" width="100%" />
</a>

A free, open-source Windows desktop application for discovering business leads, organizing contacts locally in SQLite, and running personalized WhatsApp and Email outreach campaigns.

- Global lead discovery via **OpenStreetMap** (Nominatim + Overpass, free, no API key required) and optional **Google Places API (New)**
- Country-aware phone validation and E.164 normalization powered by `libphonenumber`
- Official **Meta WhatsApp Business Cloud API** and **Email (SMTP / OAuth 2.0 PKCE)** with credentials stored in **Windows Credential Manager**
- Automatic deduplication, opt-out tracking, reusable message templates, and **CSV / XLSX / vCard / PDF 1.4** exports
- Bilingual **English and Arabic** interface with local SQLite backups (`VACUUM INTO`)

**Stack:** `Rust` · `Tauri 2` · `React` · `TypeScript` · `SQLite`  
**License:** MIT  
**Release Status:** **`v1.0.0`** published with Windows x64 NSIS and MSI installers  
**Links:** [Repository](https://github.com/tamejjou-oty/leadpulse-desktop) · [Latest Release](https://github.com/tamejjou-oty/leadpulse-desktop/releases/latest) · [Issues](https://github.com/tamejjou-oty/leadpulse-desktop/issues)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### <a href="https://github.com/tamejjou-oty/PixelTechScanner">PixelTech Scanner</a>
<a href="https://github.com/tamejjou-oty/PixelTechScanner">
  <img src="assets/pixeltech-scanner.jpg" alt="PixelTech Scanner Dashboard" width="100%" />
</a>

A Windows desktop application that manages supplier product imports and continuous price and stock synchronization for a WooCommerce online store.

- Automated catalog scanning with an **early-stop stock ordering rule** (stops only on positively confirmed out-of-stock items, never on network errors or ambiguous states)
- Multi-vector duplicate detection (supplier URL, SKU, reference, and normalized title) and safe competitor-name replacement while preserving brands and HTML structure
- Category-based pricing engine supporting **fixed MAD margins** and **percentage margins**
- **8 primary workspaces** with user-approved **WooCommerce REST API** product creation and price updates (no destructive delete operations)

**Stack:** `Python` · `PySide6` · `SQLite` · `Playwright` · `BeautifulSoup4` · `OpenPyXL`  
**License:** No license declared  
**Status:** Active Windows desktop tool in daily use (no tagged GitHub Release)  
**Links:** [Repository](https://github.com/tamejjou-oty/PixelTechScanner)

</td>
<td width="50%" valign="top">

### <a href="https://github.com/tamejjou-oty/automated-xlsx-script">Automated XLSX Script</a>

A Node.js comparison utility that scrapes two online shops category by category, matches products, and generates a formatted Excel comparison report.

- Automated pagination scraping built with **Puppeteer** (supporting WooCommerce and PrestaShop storefront selectors)
- Product matching by **reference / SKU**
- Exports `reports/price_comparison_*.xlsx` with one worksheet per category, single-store items, and an overall summary sheet highlighting price and stock differences

**Stack:** `JavaScript` · `Node.js` · `Puppeteer` · `ExcelJS`  
**License:** No license declared  
**Status:** Working utility script  
**Links:** [Repository](https://github.com/tamejjou-oty/automated-xlsx-script)

</td>
</tr>
</table>

---

## Additional Projects

### Commercial / Private Source
- **[AI Clip Studio](https://ai-clip-studio.pixatech.ma/)** — A Windows desktop application that turns long videos, ideas, and voice recordings into captioned vertical short clips locally on the user's PC. Built with Python, Tauri, React, and TypeScript, paired with a Laravel product website. Source code is private.

### Coursework & Foundations
- **[1337](https://github.com/tamejjou-oty/1337)** (`default branch: oty`, no license declared) — C exercises (`c00`–`c02`: printing characters and numbers, pointers, arrays, and strings using only `write` from `unistd.h`) and `shell00` basics from the 1337 School Piscine (42 Network), 2024.

### Profile Repository
- **[tamejjou-oty](https://github.com/tamejjou-oty/tamejjou-oty)** — This GitHub profile repository hosting `README.md` and portfolio visual assets.

---

## Websites & Portfolio

<a href="https://pixatech.ma/">
  <img src="assets/pixatech.jpg" alt="Pixatech Online Store" width="100%" />
</a>

<table>
<tr>
<td width="50%" valign="top">
  <a href="https://ai-clip-studio.pixatech.ma/">
    <img src="assets/ai-clip-studio.jpg" alt="AI Clip Studio Website" width="100%" />
  </a>
  <br /><sub><b>AI Clip Studio</b> — Product &amp; download website (Laravel · English &amp; Arabic)</sub>
</td>
<td width="50%" valign="top">
  <a href="https://knightly-seashell-ant-44.hostingersite.com/">
    <img src="assets/nails.jpg" alt="Amal's Glam Nails Website" width="100%" />
  </a>
  <br /><sub><b>Amal's Glam Nails</b> — Staging site awaiting custom domain (HTML/CSS/JS)</sub>
</td>
</tr>
</table>

| Website | Description | Stack | Status (Checked 2026-12-28) |
| --- | --- | --- | --- |
| **[Pixatech](https://pixatech.ma/)** | Online store for gaming hardware and electronics in Morocco, synchronized via PixelTech Scanner | WordPress · WooCommerce · Elementor | Live |
| **[AI Clip Studio](https://ai-clip-studio.pixatech.ma/)** | Sales and download website for AI Clip Studio (English and Arabic) with PayPal checkout and owner dashboard | Laravel (PHP) · HTML · CSS · JavaScript | Live |
| **[Private Chef Marrakech](https://www.privatechef-marrakech.com/)** | Website for a private chef offering dining experiences in Marrakech (English, French, and Spanish) | HTML · CSS · JavaScript | Live |
| **[Amal's Glam Nails](https://knightly-seashell-ant-44.hostingersite.com/)** | Nail salon website with services, gallery, and online booking (French, Arabic, and English) | HTML · CSS · JavaScript | Staging (awaiting custom domain) |

> *Note: Marrakech Desert Spirit is currently offline / unavailable and is excluded from active websites.*

---

## Technical Skills & Technologies

Technologies below are included strictly based on verified public repositories and documented website projects:

| Category | Technologies |
| --- | --- |
| **Desktop & Systems** | Rust · Tauri v2 · Python · PySide6 · C |
| **Frontend & Web** | TypeScript · JavaScript · React · Vite · HTML · CSS |
| **Backend, Data & Automation** | Node.js · PHP / Laravel · SQLite · Playwright · Puppeteer · BeautifulSoup4 · OpenPyXL · ExcelJS |
| **CMS & E-Commerce** | WordPress · WooCommerce (REST API) · Elementor · Shopify |
| **Developer Tools & QA** | Git · GitHub · Visual Studio Code · Cargo · PyInstaller · Pytest · Ruff · ESLint |

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,ts,react,rust,tauri,js,nodejs,html,css,c,sqlite,php,laravel,wordpress,git,github&theme=dark" alt="Technical Skills Icons" />
</p>

---

## GitHub Statistics

<p align="center">
  <img src="assets/github-stats.svg" alt="Verified GitHub Public Snapshot — Updated 2026-12-28" width="49%" />
  <img src="https://streak-stats.demolab.com?user=tamejjou-oty&hide_border=true&background=0B1633&ring=3B82F6&fire=22D3EE&currStreakNum=F8FAFC&sideNums=F8FAFC&currStreakLabel=93C5FD&sideLabels=93C5FD&dates=94A3B8&stroke=1E3A8A" alt="GitHub Contribution Streak" width="49%" />
</p>

> *Note: The snapshot card above reflects verified GitHub REST API data captured on `2026-12-28` (replacing `github-readme-stats.vercel.app`, which returned HTTP `503 Service Unavailable` during verification). Public metrics change over time.*

### Public Repositories Overview

All six public repositories and their current GitHub API status:

| Repository | Category | Primary Languages | License | Stars |
| --- | --- | --- | --- | --- |
| **[seo-audit](https://github.com/tamejjou-oty/seo-audit)** | Open-source desktop app | Python · TypeScript · Rust · CSS | MIT | 3 |
| **[leadpulse-desktop](https://github.com/tamejjou-oty/leadpulse-desktop)** | Open-source desktop app | Rust · TypeScript · CSS | MIT | 1 |
| **[PixelTechScanner](https://github.com/tamejjou-oty/PixelTechScanner)** | Desktop automation tool | Python | None declared | 1 |
| **[automated-xlsx-script](https://github.com/tamejjou-oty/automated-xlsx-script)** | Automation utility | JavaScript | None declared | 1 |
| **[1337](https://github.com/tamejjou-oty/1337)** | Coursework (`branch: oty`) | C | None declared | 1 |
| **[tamejjou-oty](https://github.com/tamejjou-oty/tamejjou-oty)** | GitHub profile repository | Markdown · SVG | None declared | 0 |

---

## Current Focus / What I Build

- **SEO TOP AUDIT** — Preparing clean anonymized UI screenshots, aligning version metadata across manifests and releases, and reviewing LGPL-free Arabic bidi packaging for Windows installer distribution.
- **LeadPulse Desktop** — Maintaining the open-source `v1.0.0` release, refining documentation and translations, and planning automated GitHub Actions release builds.
- **PixelTech Scanner** — Ongoing daily catalog synchronization and maintenance for Pixatech.
- **AI Clip Studio** — Continued product maintenance and updates.

---

## Contact & Social Links

<p align="center">
  <a href="https://github.com/tamejjou-oty">GitHub — @tamejjou-oty</a> ·
  <a href="https://www.instagram.com/othmane_tamejjou/">Instagram — @othmane_tamejjou</a> ·
  <a href="https://ai-clip-studio.pixatech.ma/">Website — ai-clip-studio.pixatech.ma</a>
</p>

<p align="center">
  <sub>Open to freelance desktop and web automation projects, internships, and software engineering collaborations.</sub>
</p>
