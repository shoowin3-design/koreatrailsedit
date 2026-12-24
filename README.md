# Korea Trails Edit — National Parks, Seoul Hikes, Dulle-gil & Outdoor Gear

An independent English-language editorial magazine about Korea on foot: Seoul hikes reachable by subway, the rules and reservations of Korea’s 24 national parks, city walls, seasonal trails and gear. Static HTML, CSS and vanilla JS — no build step, no framework, no backend. Ready for GitHub Pages, Cloudflare Pages or any static host.

**Status: local preview only (pre-launch).** The site is deliberately **not indexed**: every HTML page carries `<meta name="robots" content="noindex, nofollow">` and `robots.txt` is `Disallow: /`. Nothing has been pushed to GitHub, no domain is attached, and there is no `CNAME` file.

---

## Structure

```
korea-trails-edit/
├── index.html                     Homepage — forest-green editorial hero, rule strip, filter tabs (5 categories), article cards, Editor's pick, four-rule band, ad band, Topic Explorer
├── about.html                     About + editorial policy summary + safety disclaimer
├── contact.html                   Contact form (composes an email via mailto) + work-with-us + official numbers
├── privacy.html                   Privacy policy incl. Google AdSense / cookies disclosure (#cookies)
├── terms.html                     Terms of use (informational only — not hiking or safety advice)
├── 404.html                       Not-found page
├── articles/
│   ├── best-seoul-hikes-by-subway.html          (Seoul Hikes, ~4,530 narrative prose words, 9 tables, 6 photos)
│   └── korea-national-parks-guide.html          (National Parks, ~3,550 narrative prose words, 7 tables, 8 photos)
├── assets/
│   ├── style.css                  Design system (forest green #1F4E3D / sand-stone #F7F4EC / earth ochre #B07A3C / slate #465963; Spectral + Manrope)
│   ├── main.js                    SITE_ARTICLES data → search, topic counts, latest list, auto related articles; 6-way filter, menu, TOC, share, contact form, Seoul clock
│   └── favicon.svg                Custom mountain + ochre trail-blaze mark
├── images/                        42 real, licensed photos (WebP, 1,600 px long edge) + SOURCES.md (18 for article 1, 24 for article 2 incl. spares)
├── ASSET_CREDITS.md               Full photo credit record (photographer, licence, source page, size, placement)
├── robots.txt                     Disallow: / (pre-launch)
├── ads.txt                        Commented placeholder — see "Launch checklist"
├── sitemap.xml                    Dormant until launch
└── README.md
```

## Run locally

```bash
cd sites/korea-trails-edit
python3 -m http.server 8000
# open http://localhost:8000
```

No build step. Editing HTML/CSS/JS is enough.

---

## Category rotation (first five guides)

The homepage filter tabs, header menu and mobile menu are wired for five categories in this order:

| Order | `data-category` | Label | Planned guide |
| --- | --- | --- | --- |
| 1 | `seoul-hikes` | Seoul Hikes | **Published in build:** Best Seoul Hikes by Subway (Bukhansan, Inwangsan, Namsan & Achasan) |
| 2 | `national-parks` | National Parks | **Published in build:** Korea National Parks Guide (rules, reservations, shelters, transit) |
| 3 | `dulle-gil` | Dulle-gil & City Walls | Seoul City Wall full loop (Baegak–Inwang–Naksan–Namsan) and the Seoul Dulle-gil |
| 4 | `seasonal` | Seasonal Trails | Winter snow hikes, spring azalea week, autumn foliage timing |
| 5 | `gear-safety` | Gear & Safety | Crampons, layering, 119 rescue, trail-post reading |

Each new guide goes into `SITE_ARTICLES` in `assets/main.js` (category `dulle-gil` → `seasonal` → `gear-safety` → cycle back to `seoul-hikes`). Existing category counts show `00` until a guide is added; the filter tab displays the empty state.

---

## Pre-launch noindex setup (KEEP UNTIL DOMAIN IS ATTACHED)

1. **Every HTML page** (`index.html`, `about.html`, `contact.html`, `privacy.html`, `terms.html`, `404.html` and both files in `articles/` — 8 pages) has this tag right after the viewport meta:
   ```html
   <meta name="robots" content="noindex, nofollow">
   ```
2. **robots.txt** contains `User-agent: *` / `Disallow: /`.
3. **ads.txt** is a commented placeholder (no live ad serving).
4. **sitemap.xml** exists but is dormant; do not submit it to Search Console yet.
5. **Canonical / Open Graph / JSON-LD URLs** all point at the placeholder host `https://koreatrailsedit.com` (marked with SITE_URL comments in each file's head). They are harmless while noindexed and make the launch switch a find-and-replace.
6. There is **no `CNAME`** file in this folder.
7. **No newsletter form, no comment section.** Search, filters and related articles are local JS only.

### Launch checklist — when the `.com` domain is connected

- [ ] Point the domain at the static host and configure HTTPS.
- [ ] **Remove `noindex`**: delete `<meta name="robots" content="noindex, nofollow">` from all 8 HTML files (root × 6 + articles × 2). Quick check: `grep -rl 'noindex' --include='*.html' .` must return nothing.
- [ ] **Open robots.txt**: replace the `User-agent: * / Disallow: /` block with `User-agent: *` / `Allow: /`.
- [ ] **Set SITE_URL**: replace every `https://koreatrailsedit.com` with the live domain in `canonical`, `og:url`, `og:image`, `twitter:image`, `<meta property="article:...">` and all JSON-LD blocks (`index.html`, both articles, `about.html`, `contact.html`, `privacy.html`, `terms.html`, `404.html`, `sitemap.xml`). `grep -rl 'koreatrailsedit.com' .` lists every file.
- [ ] **AdSense**: paste the AdSense loader into `<head>` of each page; add `<meta name="google-adsense-account" content="ca-pub-…">`. Replace each `.ad-slot` placeholder span (home band + article rail) with the real `<ins class="adsbygoogle">` unit — or delete the placeholder. Add the publisher line to `ads.txt` in the form `google.com, pub-XXXXXXXXXXXXXXXX, DIRECT, f08c47fec0942fa0`.
- [ ] **Consent banner** (EEA/UK readers): add a CMP before enabling personalised ads — `privacy.html#cookies` already promises this.
- [ ] **Search Console**: verify the domain, submit `sitemap.xml`, request indexing for the homepage and both guides.
- [ ] **Analytics (optional)**: add GA4 `gtag.js` to `<head>` if wanted; update the "Analytics" section of `privacy.html`.
- [ ] **Contact email**: `hello@koreatrailsedit.com` appears in `contact.html`, `about.html`, `privacy.html`, `terms.html`, `main.js` (mailto compose) and JSON-LD. Create the mailbox or change the address everywhere.
- [ ] **OG image**: OG tags use the hero/cover WebP; for best link previews add a 1200×630 JPG and point `og:image` at it.
- [ ] **Verify before publishing**: re-check entry times, reservation rules and fares — both guides are marked "checked 25 December 2026".
- [ ] **Suggested GitHub repo name**: `koreatrailsedit` (not created yet — this build is local only).

---

## Publishing a new guide (how the automatic linking works)

1. Add `articles/<slug>.html` (copy the head/header/footer from an existing article; keep `data-root="../"`, the noindex tag and the SITE_URL comment).
2. Add one entry to **`SITE_ARTICLES`** at the top of `assets/main.js`:
   ```js
   {
     slug: 'new-guide.html',
     category: 'dulle-gil',          // seoul-hikes | national-parks | dulle-gil | seasonal | gear-safety
     categoryLabel: 'Dulle-gil & City Walls',
     kicker: 'Short kicker',
     title: 'Full article title',
     shortTitle: 'Short title for lists',
     excerpt: 'One or two sentences for search and cards.',
     image: 'images/your-image.webp',
     imageAlt: 'Describe the photo',
     date: '2027-01-05T09:00:00+09:00',
     displayDate: '5 January 2027',
     readTime: '12 min read'
   }
   ```
3. Add a card to the homepage `#notesGrid` in `index.html` with `data-category="dulle-gil"` (and a matching `.note-card__index`), and update hero/feature blocks if you want it there.
4. Add a row to `ASSET_CREDITS.md` and `images/SOURCES.md` for any new photo.
5. Add the URL to `sitemap.xml`.

What updates **automatically** without touching older articles:
- The **"Keep reading" related grid** at the foot of every article (`data-related-auto`) — same-category first, then newest, excluding the current page, up to 3.
- **Search** results, topic counts (`data-topic-count`), Latest guides lists (`data-latest-list`) and guide count (`data-guide-count`).
- The homepage filter tabs work off `data-category` on `#notesGrid` cards; header/mobile menu links use `index.html?cat=<category>#notes`.

---

## Design notes

- **Palette:** forest green `#1F4E3D` (primary), forest dark `#153A2C`, sand-stone `#F7F4EC` and `#EDE7D7`, paper `#FFFFFF`, ink `#1A251E`, earth ochre `#B07A3C` (plus trail-blaze `#D9932F`), slate `#465963` — a bright, editorial forest-and-stone tone distinct from sites 1–6 (no slate-blue coast, no terracotta, no espresso brown).
- **Type:** Spectral (display serif + italics) with Manrope (UI/body), Google Fonts with `display=swap` and system fallbacks.
- **Distinct touches:** a three-colour trail-blaze bar across the top of the hero, ochre-topped issue tag, `No. 01 / No. 02` index chips on cards, a `trail-facts` strip in article 1, a 4-rule "starter rules" band, and a custom mountain-mark favicon.
- **Layout:** two-column hero with a 4:3.4 landscape frame and ticket-style "In this issue" strip, three-link route strip, filterable 2-up article grid, reversed Editor's pick, four-card rule band, ad band, Topic Explorer; sticky article rail with TOC highlight, reserved ad slot and reading cards; dark forest footer; mobile 390 px with slide-in menu and in-page TOC.
- **Performance:** WebP images 58–442 KB (42 files, ~14 MB incl. spares), lazy loading below the fold, no JS libraries, inline SVG icons, CSS-only animations.
- **Accessibility:** skip link, focus-visible outlines, aria labels, semantic landmarks, alt text on every image.
- **SEO / AdSense readiness:** unique titles/descriptions, canonical, Open Graph/Twitter cards, Article + BreadcrumbList + FAQPage + WebSite/Organization JSON-LD, clean ad-slot whitespace, privacy/cookies, terms, about, contact, 404, ads.txt, sitemap, robots.
- **Content guardrails:** every guide states that entry times, fares and closures were checked in December 2026 and must be reconfirmed; estimates are labelled; no sponsored claims; safety/disclaimer language on about, terms and both articles.

## Photos

All 42 images are real photographs from Wikimedia Commons under CC0, CC BY, CC BY-SA, KOGL Type 1 (Seoul Tourism Archive) or KOGL Type 0 (Jeju Province). Each was downloaded at full resolution, resized to a 1,600 px long edge and converted to WebP. No AI-generated imagery (the `images` credit was exhausted — real photos were used throughout), no watermarks, no unrelated stock photos, no close-up faces, no duplicates. Photographer, licence, source page, size and placement are recorded in [`ASSET_CREDITS.md`](ASSET_CREDITS.md) and [`images/SOURCES.md`](images/SOURCES.md); captions on every page carry the short credit.

## Tested

Automated verification (`scripts/site7_test.py`, Playwright/Chromium at 1440×900, 1280, 1024, 768, 390×844 and 320; browser needs `LD_LIBRARY_PATH=/workspace/.libs/root/usr/lib/x86_64-linux-gnu`): **129/129 checks passed**.

- **Static:** 8 HTML pages (index, about, contact, privacy, terms, 404, 2 articles) — every page carries `noindex, nofollow`, unique titles, description + og:title + og:image + `lang="en"`; `robots.txt` has `Disallow: /`; no `CNAME`; every `<img>` has alt + width + height and resolves to `images/*.webp`; all internal links and anchors resolve.
- **Content:** Article 1 — 4,531 prose words (excluding tables/captions), 9 tables, 7 figures, 5-question FAQ, checklist, sources block, Article + BreadcrumbList + FAQPage JSON-LD. Article 2 — 4,112 prose words, 7 tables, 8 figures, 5-question FAQ, checklist, sources block, 3-part JSON-LD. No newsletter or comment forms anywhere.
- **Browser (Chromium):** all images load (home + both articles + related cards), zero console/page errors across the crawl, zero broken images, zero horizontal overflow at 1440/1280/1024/768/390/320 px on all 8 pages.
- **Behaviour:** 5-category filter tabs (`seoul-hikes` → 1 card, `national-parks` → 1, `dulle-gil` → 0 + empty state), `?cat=` deep links, header nav filter-in-place, Topic Explorer counts (01/01/00/00/00), latest-guides list auto-render, search ("Hallasan" → results, Esc closes), related-articles auto-fill on both articles (each showing the other), TOC link scroll, contact-form validation, mobile menu (7 links) filtering and closing at 390 px.
- **Captures:** `downloads/site7-home-preview.png` (1440 px full page), `downloads/site7-article-preview.png` (1440×900 article 1 top); working shots in `tmp/site7/shots/`.
