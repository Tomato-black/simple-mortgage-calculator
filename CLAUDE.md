# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A single-page, zero-build static site for a U.S. mortgage calculator. Everything lives in `index.html` — markup, inline CSS, inline JS, SEO. There is no package.json, no framework, no test suite, no linting. The site is deployed on GitHub Pages from the `main` branch of `Tomato-black/simple-mortgage-calculator`.

## Commands

Run locally (no build step):

```bash
python3 -m http.server 8091   # then open http://localhost:8091
```

Deploy: push to `main`. GitHub Actions (`pages-build-deployment`) builds and publishes automatically (~1 min). Note the Pages CDN sends `cache-control: max-age=600` — to verify a change on the live site, reload with cache bypass or append a query string to the URL.

## Architecture of index.html

The file is layered, top to bottom:

1. **`<head>`**: GA4 gtag.js → SEO meta + canonical → FAQPage JSON-LD → one `<style>` block (all CSS, incl. `:root` design tokens, responsive breakpoints at 880px/480px, `prefers-reduced-motion`).
2. **`<body>` sections**: header nav → `#calculator` (`.calc-form` inputs + `.result-panel`) → `#how-it-works` → long-form SEO prose → `#faq` (`details/summary`) → `#about` → footer. Two `.ad-slot` divs are reserved for AdSense (hidden while empty via `.ad-slot:empty`).
3. **`<script>` at the bottom**: the block between the `/*CALC-START*/` and `/*CALC-END*/` markers is the pure math — `calculateLoan(principal, annualRatePct, years)` implements the fixed-rate amortization formula (0% rate falls back to `principal / n`). Everything after is an IIFE that wires up input formatting/validation and rendering. Keep the math function pure and self-contained; it is deliberately exposed on `window` and is handy for cross-checking displayed numbers.

UI behaviors worth knowing:

- **Invalid input** (down payment > price, negative rate): the field gets `.invalid`, its `.error` message shows, and `.result-panel` gets `.stale` (numbers dim to 0.35 opacity) showing the last valid result — never NaN or negatives.
- **Term selector**: a `fieldset` + `legend` with four visually hidden radios (`.segmented input`, `opacity:0`) and pill `<label>`s; selected styling comes from `.segmented input:checked + label`. Users click the labels, not the radios.
- Inputs reformat with thousands separators on the fly; results update on every keystroke.

## Cross-cutting constraints (easy to break accidentally)

- **Do not remove the GA4 snippet (`G-4QWP5TL91F`)** — Google Search Console ownership of this property is verified via Google Analytics. Removing the tag loses verification.
- The FAQ JSON-LD in `<head>` must stay in sync with the visible FAQ text in `#faq` (structured data must match page content).
- Hard-coded example figures in the SEO prose (e.g. $1,769.79/mo for a $280,000 loan at 6.5% over 30 years) are consistent with the default inputs (350,000 / 70,000 / 6.5 / 30yr). Changing defaults means auditing those numbers and the JSON-LD.
- `sitemap.xml` lists exactly the canonical URL (with trailing slash). Any URL change must update it, the `<link rel="canonical">`, and the GSC property together.

## Verification

No automated tests. Verify changes by driving the page in a real browser (e.g. Chrome DevTools MCP): check default values ($1,769.79 / $280,000.00 / $357,124.57 / $637,124.57), rate=0 (loan ÷ 360), invalid inputs (error + dimmed panel), all four term pills, 375px mobile layout (no horizontal overflow), and an empty console. For math regressions, compare rendered numbers against `window.calculateLoan(...)` output.

## Workflow used in this repo

Changes go: branch → push → merge to `main` (fast-forward) → push. Deployment follows automatically.
