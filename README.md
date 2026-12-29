# Local Service Website Template (Single-File HTML)

A fast, zero-dependency website template built for local service businesses (personal trainers, detailers, barbershops, electricians, cleaners, and tutors).

## Features
- **Single-file build** (`index.html`) — no React, npm, or build step required.
- **Interactive Instant Quote Estimator** with live totals and one-click form pre-fill.
- **3-Tier Pricing Table** with a working One-Off / Monthly toggle.
- **Results Grid & FAQ Accordion** with smooth CSS transitions.
- **Smart Booking Form** with client-side validation and confirmation state.

## How to Customize in 2 Minutes
Open `index.html` and scroll to `const SITE_CONFIG = { ... };` near the bottom `<script>` tag. Edit:
- `businessName`, `cityLabel`, `phone`, `email`, `hours`
- `accentColor`, `accentHover`, `accentSoft` (rebrands the entire site instantly)
- `services`, `addons`, and `frequencies` for the quote estimator
- `pricingTiers`, `results`, and `faqs`

## Free Deployment

### Option A: GitHub Pages
1. Upload `index.html` to a GitHub repository.
2. Go to **Settings → Pages**.
3. Under **Branch**, select `main` and `/ (root)`, then click **Save**.
4. Your site will be live at `https://yourusername.github.io/repo-name/`.

### Option B: Cloudflare Pages
1. Sign in to Cloudflare Dashboard → **Workers & Pages → Create → Pages**.
2. Connect your GitHub repo (or drag and drop the folder containing `index.html`).
3. Leave the build command blank and click **Deploy**.
