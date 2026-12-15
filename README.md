<p align="center">
  <img src="assets/header.svg" alt="Othmane Tamejjou — Software Engineering Student · Websites · Desktop Tools" width="100%">
</p>

<p align="center">
  <a href="#user-content-featured-projects">Projects</a> ·
  <a href="#user-content-website-portfolio">Websites</a> ·
  <a href="#user-content-skills--technologies">Skills</a> ·
  <a href="#user-content-what-im-working-on">Now</a> ·
  <a href="#user-content-contact">Contact</a>
</p>

---

## About me

I'm Othmane, a software engineering student from Morocco who builds things that businesses actually use: websites, online stores, and Windows tools that automate repetitive work.

- **Websites** — I build sites with WordPress and by hand with HTML, CSS and JavaScript, from the first page to the live domain.
- **E-commerce** — I work with Shopify (product management, product listings, store management) and WooCommerce.
- **Software** — I build desktop applications and scripts for SEO audits, product catalogues and price monitoring.

<br>

## Featured projects

<table>
<tr>
<td width="50%" valign="top">

### [SEO Top Audit](https://github.com/tamejjou-oty/seo-audit)
A local Windows desktop application that crawls a website and audits its technical SEO. Everything runs on the user's PC, with no cloud service.

- Crawler with sitemap discovery and an HTTP/HTML parsing pipeline
- **71 audit rules** in 10 groups: indexability, content, images, links, HTTP, security, social tags, structured data, international, CMS and e-commerce
- Exports to CSV, TSV, XLSX, JSON and HTML, plus client and developer **PDF reports**
- Tested with a pytest suite across crawler, storage, rules and reports

**Built with:** Python · TypeScript · React · Tauri · SQLite<br>
**Status:** 🔵 In development (v0.1.0) · [source on GitHub](https://github.com/tamejjou-oty/seo-audit)

</td>
<td width="50%" valign="top">

### AI Clip Studio
A Windows app that turns long videos, ideas and voice recordings into captioned short clips for YouTube Shorts, TikTok and Reels. The AI runs locally on the user's PC.

- Finds the best moments, writes captions word by word, translates them
- Turns a single idea or a voice recording into a finished video
- Sold with a 7-day free trial, licence activation and in-app updates

**Built with:** Python · TypeScript · React · Tauri · Laravel (website)<br>
**Status:** 🟢 Released · [Website and download](https://ai-clip-studio.pixatech.ma) · source private

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [PixelTech Scanner](https://github.com/tamejjou-oty/PixelTechScanner)
<img src="assets/pixeltech-scanner.jpg" alt="PixelTech Scanner dashboard" width="100%">

A Windows desktop app that manages supplier product imports and keeps prices and stock up to date for the Pixatech WooCommerce store.

- Scans supplier catalogues and categories
- Detects duplicates by URL, SKU, reference and title
- Category-based pricing rules (fixed or percentage margin)
- Creates and updates products through the WooCommerce REST API, only after approval
- 10 workspaces: dashboard, import, update, tracked products, pricing, review queue, reports, suppliers, notifications, settings

**Built with:** Python · PySide6 · SQLite · Playwright<br>
**Status:** 🟢 In daily use (v2.0) for the Pixatech store · [source on GitHub](https://github.com/tamejjou-oty/PixelTechScanner)

</td>
<td width="50%" valign="top">

### [Automated XLSX Script](https://github.com/tamejjou-oty/automated-xlsx-script)
A Node.js script that compares products, prices and stock between two online stores and produces an Excel report.

- Scrapes both stores category by category (static and JavaScript-rendered pages)
- Matches products by reference/SKU
- Builds a formatted workbook: one sheet per category plus a summary sheet

**Built with:** JavaScript · Node.js · Puppeteer · Cheerio · ExcelJS<br>
**Status:** 🟢 Working script · [source on GitHub](https://github.com/tamejjou-oty/automated-xlsx-script)

</td>
</tr>
</table>

<details>
<summary><b>Learning projects</b></summary>
<br>

**[1337](https://github.com/tamejjou-oty/1337)** — C exercises (C00–C02) and shell exercises from the 1337 coding school piscine, 2024. 🟤 Archived

**CS50 coursework** — C programs from Harvard's CS50 course (weeks 1–3: conditions, loops, arrays, command-line arguments, search), written in the CS50 codespace, 2024. 🟤 Archived · private workspace

</details>

<br>

## Website portfolio

<a href="https://pixatech.ma/"><img src="assets/pixatech.jpg" alt="Pixatech online store" width="100%"></a>
<b>Pixatech</b> — online store for gaming and electronics in Morocco · WordPress, WooCommerce, Elementor · 505 products in 35 categories

<table>
<tr>
<td width="50%" valign="top">
<a href="https://ai-clip-studio.pixatech.ma/"><img src="assets/ai-clip-studio.jpg" alt="AI Clip Studio website" width="100%"></a>
<b>AI Clip Studio</b> — product website · Laravel
</td>
<td width="50%" valign="top">
<a href="https://knightly-seashell-ant-44.hostingersite.com/"><img src="assets/nails.jpg" alt="Amal's Glam Nails website" width="100%"></a>
<b>Amal's Glam Nails</b> — salon website · HTML, CSS, JavaScript
</td>
</tr>
</table>

| Website | What it is | Built with | Status |
|---|---|---|---|
| **[Private Chef Marrakech](https://www.privatechef-marrakech.com/)** | Website for a private chef offering dining experiences in villas and riads in Marrakech. English, French and Spanish. | HTML · CSS · JavaScript | 🟢 Live |
| **[AI Clip Studio](https://ai-clip-studio.pixatech.ma/)** | Sales and download site for my Windows app, in English and Arabic, with PayPal checkout and an owner dashboard. | Laravel (PHP) · HTML · CSS · JavaScript | 🟢 Live |
| **[Amal's Glam Nails](https://knightly-seashell-ant-44.hostingersite.com/)** | Nail salon website with services, gallery and online booking, in French, Arabic and English. | HTML · CSS · JavaScript | 🟡 Design ready, waiting for its domain |
| **[Pixatech](https://pixatech.ma/)** | Moroccan online store for consoles, laptops, PC components, smartphones and accessories, with delivery across Morocco. Its catalogue is kept in sync by PixelTech Scanner. | WordPress · WooCommerce · Elementor | 🟢 Live |
| **Marrakech Desert Spirit** | Tourism website for desert experiences around Marrakech. | — | ⚪ Temporarily unavailable |

<br>

## Skills & technologies

| Area | Skills |
|---|---|
| **Web development** | HTML · CSS · JavaScript |
| **CMS & e-commerce** | WordPress · Shopify |
| **Programming** | C |
| **Version control** | Git · GitHub |

<p>
  <img src="https://skillicons.dev/icons?i=html,css,js,c,wordpress,git,github&theme=dark" alt="HTML, CSS, JavaScript, C, WordPress, Git, GitHub">
</p>

## Development tools

**Editor:** Visual Studio Code · **Version control:** Git, GitHub · **Websites:** WordPress, Elementor, WooCommerce, Shopify · **Hosting:** Hostinger

<br>

## GitHub statistics

<p>
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=tamejjou-oty&show_icons=true&hide_border=true&bg_color=0b1633&title_color=93c5fd&icon_color=3b82f6&text_color=cbd5e1&ring_color=3b82f6" alt="GitHub statistics">
  <img height="165" src="https://streak-stats.demolab.com?user=tamejjou-oty&hide_border=true&background=0B1633&ring=3B82F6&fire=22D3EE&currStreakNum=F8FAFC&sideNums=F8FAFC&currStreakLabel=93C5FD&sideLabels=93C5FD&dates=94A3B8&stroke=1E3A8A" alt="GitHub contribution streak">
</p>

## Most used programming languages

Most of my code lives in private repositories, which public statistics cards don't count. This table is measured from the source files of my own projects:

| Project | Languages |
|---|---|
| SEO Top Audit | Python 60% · TypeScript 32% · Rust 5% · CSS 4% |
| PixelTech Scanner | Python 100% |
| Automated XLSX Script | JavaScript 100% |
| 1337 | C 100% |

<br>

## What I'm working on

- **AI Clip Studio** — new versions and updates for customers
- **SEO Top Audit** — finishing the desktop app toward a first release
- **PixelTech Scanner** — keeping the Pixatech catalogue in sync with suppliers

## Contact

<p>
  <a href="https://www.instagram.com/othmane_tamejjou/">Instagram — @othmane_tamejjou</a> ·
  <a href="https://github.com/tamejjou-oty">GitHub — tamejjou-oty</a>
</p>

<sub>🟢 live / working · 🔵 in development · 🟡 waiting to go live · ⚪ unavailable · 🟤 archived</sub>
