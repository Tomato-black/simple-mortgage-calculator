# Simple Mortgage Calculator

A free, single-page mortgage calculator for U.S. home buyers. It estimates the monthly principal and interest payment using the standard fixed-rate amortization formula (the same math lenders use), with no sign-up, no tracking, and no build step.

**Live inputs:** home price, down payment, interest rate, loan term (10 / 15 / 20 / 30 years) → monthly P&I payment, total loan amount, total interest, total payments. Results update instantly on every keystroke.

## Project structure

Everything lives in one file:

- `index.html` — the whole site: calculator, math explanation, SEO content, FAQ (with JSON-LD FAQPage structured data), and two reserved AdSense slots.

## Run locally

Open `index.html` directly in a browser, or serve it:

```bash
python3 -m http.server 8091
# visit http://localhost:8091
```

## Deploy

No build step — any static host works.

**Vercel**

```bash
npx vercel
```

**Cloudflare Pages**

Dashboard → Pages → Create project → Direct Upload, drag this folder. Or connect this GitHub repo for automatic deploys on every push.

After deploying, add your real URL as a canonical link in `<head>`:

```html
<link rel="canonical" href="https://your-domain/">
```

## AdSense slots

Two ad slots are reserved (below the calculator results and below the FAQ). They are hidden while empty via `.ad-slot:empty { display: none; }`. Once AdSense is approved, paste the ad unit code inside the marked `<div class="ad-slot">` elements — search for `AdSense slot` in `index.html`.
