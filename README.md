# Adesh Kumar — Data Analyst & Business Analyst Portfolio

A static, serverless, single-page personal portfolio built **strictly with HTML5 and CSS3** (zero JavaScript, zero frameworks, zero build steps, zero backend). Designed with a **Premium Corporate Data Intelligence** dark theme for recruiters, hiring managers, and analytics teams.

## Project Overview

This portfolio highlights:
- **Professional Identity:** Adesh Kumar — Image Editor / Retoucher | Data Analyst | Business Analyst | Power BI Developer (Dehradun, Uttarakhand, India).
- **18+ Years Experience:** Digital imaging, photo editing, quality control, and remote international collaboration across New Zealand, the USA, and Australia.
- **Data Analytics Portfolio:** 6 projects organized across **Excel Analytics**, **SQL Analytics**, and **Power BI Dashboards**, featuring pure CSS category filters, expandable native `<details>/<summary>` casework panels, CSS-only `:target` dashboard image lightboxes, and dark SQL editor code previews.
- **Active Upskilling:** 12-month Data Analyst & Business Analyst Professional Program (January 2026 – January 2027, currently pursuing).
- **Education, Certifications, Strengths & Direct Contact:** Accessible semantic layout with `mailto:` and `tel:` contact links.

## File Structure

```text
Portfolio/
├── index.html                  # Complete semantic HTML5 one-page portfolio
├── style.css                   # All design tokens, layouts, animations & responsive CSS
├── assets/
│   ├── project-previews/       # Cleanly named dashboard preview images
│   │   ├── india-education-pgi-dashboard.jpg
│   │   ├── public-health-dashboard.jpg
│   │   ├── business-sales-performance-dashboard.jpg
│   │   └── air-quality-monitoring-dashboard.jpg
│   ├── profile.jpg             # Corporate headshot displayed in Hero & About Me
│   └── resume.pdf              # (Optional) Add your PDF resume here for download buttons
├── Image/                      # Original supplied dashboard screenshot files
└── README.md                   # Documentation & deployment guide
```

> **Note:** `assets/profile.jpg` is active in both the Hero right-side card and the About Me profile card. The portfolio also works cleanly without `assets/resume.pdf`.

## Technical Highlights

- **Strict Stack:** Pure HTML5 & CSS3 only.
- **No JavaScript:**
  - Mobile navigation uses a CSS checkbox toggle (`#nav-toggle`).
  - Project category filtering uses CSS radio button selectors.
  - Project details expand/collapse via native HTML `<details>` and `<summary>`.
  - Full-size dashboard previews open via CSS `:target` lightboxes.
- **Design System:** CSS custom properties (`:root`) for the deep navy/slate corporate palette (`#0B1220`, `#111C2E`, `#162235`, `#3B82F6`, `#14B8A6`, `#22C55E`, `#F8FAFC`, `#94A3B8`, `#263449`).
- **Accessibility & Performance:** Skip-to-content link, semantic landmarks, keyboard `:focus-visible` outlines, `prefers-reduced-motion` support, inline SVG icons, and Google Fonts with clean offline system fallbacks.

## How to Preview Locally

1. Open the project folder (`Portfolio/`).
2. Double-click **`index.html`** to open it directly in any modern browser (Chrome, Edge, Firefox, Safari).
3. No terminal commands, local server, or package installation are required.

## Customization Guide

### 1. Add Your Resume PDF
1. Export your latest resume as a PDF named `resume.pdf`.
2. Place it at: `assets/resume.pdf`
3. Every **Download Resume** button in the header, hero, and contact section already points to `assets/resume.pdf`.

### 2. Replace the Profile Photo
1. Replace `assets/profile.jpg` with your updated headshot (recommended: portrait or square, well-lit, compressed under 200 KB).
2. Both the Hero right-side executive portrait card and the About Me circular avatar automatically pick up the new image.

### 3. Update Project & Social Links
- **GitHub Repository Links:** Project cards currently link to `https://github.com/Adesh-Kumar-portfolio/adesh-kumar-portfolio.github.io` (rather than the private `/settings/pages` admin URL). Replace each `href` with the specific repository or folder URL for that project once uploaded.
- **SQL Project Screenshots:** When you export screenshots for *Women Safety Analysis* or *Child Welfare Analysis*, save them in `assets/project-previews/` and replace the `.sql-preview` block inside Projects 03 and 04 with an `<img>` matching Projects 01, 02, 05, and 06.
- **LinkedIn Profile:** Connected to `https://www.linkedin.com/in/adesh-kumar-153b7580/` in the Contact section and Footer.

## Deploy to GitHub Pages (Free Serverless Hosting)

1. Push all files (`index.html`, `style.css`, `assets/`, `README.md`) to your GitHub repository:
   `Adesh-Kumar-portfolio/adesh-kumar-portfolio.github.io`
2. Open your repository on GitHub and go to **Settings → Pages**.
3. Under **Build and deployment → Source**, choose **Deploy from a branch**.
4. Select branch **`main`** (or `master`) and folder **`/ (root)`**, then click **Save**.
5. After 1–2 minutes, your live serverless portfolio will be available at:
   `https://adesh-kumar-portfolio.github.io/`

## Notes on Content Integrity

- All supplied employment dates (including overlapping freelance/remote engagements) are preserved exactly as provided.
- The `18+` years experience and `99%` reported quality accuracy refer specifically to prior digital imaging and quality control workflows.
- No invented proficiency percentages, completion percentages, commercial revenue results, or fake social profile URLs are included.
