# SUP BUS

One-day SUP at Sun Moon Lake from Taipei or Taichung — for foreign travelers staying near train stations.

## Structure

```
sup-bus/
├── CLAUDE.md            # Project rules for Claude Code
├── README.md            # This file
├── vercel.json          # Vercel config (cleanUrls, cache, rewrites)
├── .gitignore
├── brand_assets/        # Brand guidelines, logos, reference designs
│   ├── brand_guidelines.md
│   └── reference_screenshots/
└── site/                # Deployed website (this is what Vercel serves)
    ├── index.html       # Customer-facing main site (bilingual EN/ZH)
    ├── partners.html    # B2B partnership pitch deck for hotels (bilingual, print-friendly)
    ├── about.html       # About page (bilingual)
    └── assets/
        └── hero-poster.svg
```

## Local preview

```bash
cd site
npx serve .
# open http://localhost:3000
```

## Deploy

Hosted on Vercel. `vercel.json` at the project root tells Vercel to serve `site/` as the output.

- `/` → `site/index.html` (main consumer site)
- `/partners` → `site/partners.html` (B2B pitch deck)
- `/about` → `site/about.html`

## Contact

- LINE: [@onelifesup](https://line.me/R/ti/p/@onelifesup)
- WhatsApp: +886 987 678 494
- Email: onelifetaiwan@gmail.com
