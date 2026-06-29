# Tim Talks Real Estate — Website

Source for **Tim Talks Real Estate (TTRE)** — a real-estate / mortgage education brand helping people get "unstuck" in the housing market.

Designed and built by **Tim George** ([github.com/tjsplace23](https://github.com/tjsplace23)).

## Highlights

- **Interactive financial calculators** — mortgage, rent-vs-buy, credit, and two down-payment planners, each a standalone tool
- **20-post SEO blog** on mortgages, credit, and home-buying — each post with its own cover image
- **Custom design system** (see the [brand guide](TTRE-Brand-Guide.html))
- Lead-magnet landing page (the "Stuck Homeowners Playbook")
- SEO-ready: `sitemap.xml`, `robots.txt`, structured pages

## Structure

```
.
├── index.html                       # Homepage
├── TTRE-Brand-Guide.html            # Design system / brand guide
├── tools/                           # Tools hub
├── mortgage-calculator/             # Calculators (each a standalone page)
├── rent-vs-buy/
├── credit/
├── down-payment-comparison/
├── down-payment-savings-planner/
├── blog/                            # 20 SEO articles, each with a cover image
│   ├── index.html
│   └── <slug>/index.html
├── stuck-homeowners-playbook.html   # Lead-magnet landing page
├── privacy-policy/  ·  terms-of-service/
├── sitemap.xml  ·  robots.txt
```

## Tech

Hand-written **HTML5 + CSS3** and vanilla **JavaScript** (the calculators run client-side). No framework. Deployed on WordPress / Hostinger.

> This repository is the clean front-end source — WordPress core, server backups, and all credentials are intentionally excluded.

---

*Part of a portfolio of custom-built sites — see [my other repositories](https://github.com/tjsplace23?tab=repositories).*
