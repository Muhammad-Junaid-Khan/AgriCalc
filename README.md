# AgriCalc

Static, fast, mobile-friendly farm calculator + guides website for U.S. farmers.
No backend, no database, no build tools required to host it.

## Folders
- Repository root → upload-ready website; `index.html`, `assets/`, `blog/`, and `tools/` are at the top level for GitHub Pages.
- `site/`   → duplicate deployable website folder for hosts that expect a separate publish directory.
- `source/` → generator (`build.py`, `content.py`, `assets/`) if you want to edit and rebuild

## 1) Set your domain, email and AdSense (do this first)
Open `source/build.py` and edit the CONFIG block at the top:

    SITE_URL = "https://www.yourdomain.com"
    ADSENSE  = "ca-pub-4579856063334364"      # existing publisher ID
    AD_SLOTS = dict(top="...", mid="...", end="...")   # real ad unit IDs from AdSense
    EMAIL    = "contact@yourdomain.com"

Then run `python build.py` from `source/` to generate `source/dist/`. Copy the generated files into the repository root before publishing so the root `index.html` stays current.

Before publishing, set `SITE_URL` and `EMAIL` to contact details you own. The existing AdSense publisher ID is already configured. Ad slots are intentionally disabled until you replace their placeholder values with real IDs from your AdSense account.

### How ads behave
Every page has `<ins class="adsbygoogle">` slots (top / middle / end of content) and the AdSense script in `<head>`.
Slots stay hidden until real IDs are set, so you never show empty boxes. To preview slot positions, open any page with `?adpreview=1`.

## 2) Deploy
For GitHub Pages, open **Settings → Pages**, choose **Deploy from a branch**, select your branch and `/(root)`, then publish the repository root. The root `index.html` is the site's entry point. For other hosts that use a publish directory, upload the contents of `site/` instead. Make sure `ads.txt` is at `https://yourdomain.com/ads.txt`.

## 3) After launch
1. Add the site to Google Search Console and submit `https://yourdomain.com/sitemap.xml`.
2. Apply for AdSense once the site is live on your own domain.
3. Optional: paste Google Analytics 4 code in the marked spot in `<head>` (in `build.py`, `layout()`), then rebuild.
4. If you expect visitors from the UK or EEA, enable a Google-certified consent message (AdSense > Privacy & messaging).

## Adding content
Open `source/content.py`, copy an article block, change slug/title/body, rebuild. Sitemap, related links, schema and table of contents are generated automatically.

## What's included
- 9 working calculators (land area, seed rate, fertilizer, crop profit/break-even, irrigation, grain converter, grain bin capacity, sprayer calibration, growing degree days)
- 11 guides with sources, worked examples, table of contents
- About, Editorial Policy, Contact, Privacy Policy (AdSense/CCPA language), Terms, Disclaimer, Sitemap, 404
- SEO: unique titles/descriptions, canonical URLs, Open Graph/Twitter, JSON-LD (Organization, WebSite, Article, WebApplication, FAQPage, BreadcrumbList), sitemap.xml, robots.txt
