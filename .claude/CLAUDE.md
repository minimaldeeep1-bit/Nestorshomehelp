# nestorshomehelp.ca: site repo rules for Claude

This repo is the live website of **Nestor's Home Help**, a solo, part-time, licensed and insured handyman business in Calgary, Alberta. The owner is Vitalii Nestorenko (always this spelling). **Netlify publishes `main` automatically within ~30 seconds of a push.**

## What may be published without the owner's approval
- **Blog posts only**, via the `blog-post` skill (`.claude/skills/blog-post/SKILL.md`). The owner explicitly approved fully automatic blog publishing on 2026-11-03.
- **Everything else** (index.html content, city pages, prices, design, redirects beyond what build.py generates) goes to a separate branch and waits for the owner's "так" (yes). Don't push anything else to `main`.

## Business facts (use exactly these, never invent others)
- Phone/text/WhatsApp: (403) 461-4332. Email: nestorshomehelp@gmail.com.
- Service area: **Calgary, Airdrie, Chestermere, Okotoks, Cochrane** (Chestermere confirmed by the owner 2026-11-03).
- Hours: Mon-Fri 2-10 PM, Sat-Sun 8 AM-8 PM. Same-day service when available.
- Pricing: **C$60/hour, minimum call-out C$85 including the first hour, materials extra**, free estimates. The final price is agreed after inspection. Don't quote other hourly rates. Fixed ranges are on index.html (Pricing) and can be cited as "from $X".
- Electrical and plumbing: replacements on **existing** connections only, no new wiring or permit work. Say clearly when a licensed electrician or plumber is needed.
- Owner background (true, usable): Master's degree in mechanical engineering; professional brewer with 8+ years (Certified Cicerone, IBD General Certificate in Brewing, award-winning lagers in Alberta), which is why the **home bar and kegerator** service is special. Don't name his brewery employer.
- Taxes and rules: Canadian and Alberta only. The business is not GST-registered.

## Privacy
Never commit client names, addresses, phone numbers (other than the business number), CSV or XLSX files, or estimates. Never mention a client's street or house number in content.

## Structure
- `index.html`, `airdrie-handyman.html`, `okotoks-handyman.html`, `home-bar-installation.html`: hand-edited pages. `index.html` uses CRLF line endings.
- Blog: source in `.claude/blog/posts/*.html`, built by `python .claude/blog/build.py` into `blog/`, `sitemap.xml`, `robots.txt`, `_redirects` and the homepage "BLOG" block. Don't edit generated files by hand.
- `.claude/` is never served (blocked in `_redirects`).
- **CSS (since 2026-11-05):** no Tailwind CDN. Pages link `/assets/site.css`, compiled by Tailwind CLI v3.4.17 in `.claude/tailwind/` (`npm run build`; `node_modules` is gitignored, run `npm install` there after a fresh clone). `build.py` rebuilds it automatically. After hand-editing any page with new Tailwind classes, run `cd .claude/tailwind && npm run build` and commit `assets/site.css`.
- New pages: `cochrane-handyman.html`, `chestermere-handyman.html` (2026-11-05). Service pages (2026-12-28): `tv-mounting-calgary.html`, `drywall-repair-calgary.html`, `furniture-assembly-calgary.html`, `faucet-toilet-installation-calgary.html`, `light-fixture-outlet-replacement-calgary.html`; prices on them come from index.html. The Soro embed (`#soro-blog` + trysoro script) is back on index.html in the seo-content section at the owner's request (2026-12-28, he pays for Soro). Soro serves its posts as `/?post=slug`, so build.py no longer writes a catch-all `/?post=` redirect; only merged duplicate slugs redirect. Don't remove the embed without the owner's yes. The homepage "from the Blog" cards block (BLOG:START/END markers) was removed at the owner's request (2026-12-28: only Soro on the homepage); build.py skips it when the markers are missing. Don't add it back. Add any new static page to `STATIC_PAGES` in `build.py` so it lands in `sitemap.xml`.
- Project pages (2026-12-28): `projects.html` hub plus one page per job (`bathroom-laundry-renovation-calgary.html`, `home-gym-assembly-calgary.html`, `storm-door-installation-calgary.html`, `indoor-monkey-bars-climbing-ladder-calgary.html`, `custom-closet-plywood-shelving-calgary.html`), images in `assets/projects/` (WebP for pages, JPG for og:image and Google). The homepage links them in the PROJECTS:START/END block under the work gallery and in the footer. No client names or addresses on these pages.
- Images: optimized WebP copies live in `assets/opt/`; pages reference those. Originals are kept until the owner approves cleanup.
