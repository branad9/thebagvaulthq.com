# Jekyll -> Hugo Migration Status

## Session
- Date: 2026-12-15
- Repo: C:UsersadminDocumentsGitHub	hebagvaulthq.com
- Branch: main (remote: https://github.com/arvindsharma1/thebagvaulthq.git)
- Request: Migrate from Jekyll to Hugo in place; preserve existing URLs, content, assets, and site behavior. Keep all tracking in this file.

## Result
Migration completed and Hugo builds cleanly. Jekyll source/templates were removed. Changes are uncommitted.

- Hugo config: hugo.toml (baseURL=https://thebagvaulthq.com/, defaultContentLanguage=en, buildFuture=false, uglyURLs=false, disableKinds taxonomy/term).
- Content: content/ (33 posts under content/posts/ + root/section pages).
- Templates: layouts/ (baseof, home, single, post, blog list, archive, sitemap-page, search, 404, partials, shortcodes).
- Static assets: static/ (assets/main.css copied from Jekyll-built CSS for visual parity, assets/js/site.js, assets/img/*, CNAME, googledd587db79e5602d9.html).
- SCSS sources kept: assets/scss/main.scss, assets/scss/_custom.scss, assets/vendor/ (source only; Hugo build does not compile SCSS).

## URL/behavior parity
- Posts: /blog/:slug/ (all 33 posts migrated; permalinks preserved via front matter/content path).
- Blog index: /blog/ with pagination /blog/page/N/ (pagerSize=5, path=page) ? matches Jekyll paginate:5 and /blog/page/:num/.
- Root pages preserved: /, /about/, /contact/, /disclosure/, /privacy/, /start-here/, /terms/, /404.html.
- Section/topic pages preserved: /guides/, /pre-owned/, /care/, /search/, /sitemap/, /archive/, /thanks/.
- CNAME preserved (thebagvaulthq.com).
- Google verification file preserved: googledd587db79e5602d9.html.
- disableKinds = ["taxonomy","term"] (Jekyll did not publish category/tag pages).

## Content/template conversions
- Removed Liquid from content: relative_url/post_url converted to absolute site paths; start-here topic lists moved to layouts/shortcodes/start-here-topics.html; contact form moved to layouts/partials/contact-form.html + shortcode.
- Archive/sitemap/search pages are rendered by Hugo layouts (no Liquid loops in content).
- Post front matter: dropped layout; added/kept url as /blog/<slug>/.
- Page front matter: dropped layout; permalink normalized to url; sitemap: false mapped to sitemap.disable: true where applicable (search, thanks).

## Generated files
- feed.xml (RSS, Hugo home output).
- sitemap.xml (custom template; excludes 404/thanks/blog pagination pages).
- search.json (custom JSON output; 44 entries = 33 posts + 11 pages; excludes 404/thanks/search and pagination pages).
- robots.txt (allows all, points to sitemap).
- llms.txt (custom text output listing pages/posts).

## Verification (Hugo 0.172.0)
- Build: 55 pages, 6 paginator pages, 213 static files, 0 errors (taxonomy/term layout warning only; kinds disabled).
- Confirmed outputs: public/index.html, post pages under public/blog/<slug>/, public/blog/page/2/, public/feed.xml, public/sitemap.xml, public/search.json, public/robots.txt, public/llms.txt, public/404.html, public/CNAME, public/googledd587db79e5602d9.html, public/assets/main.css.
- Spot checks: canonical/OG URLs present; contact form posts to configured Google Form endpoint; blog pagination links render; sitemap contains representative page/post URLs.

## Notes / follow-ups
- CSS is served from prebuilt static/assets/main.css (copied from Jekyll _site/assets/main.css) for visual parity and to avoid requiring Dart Sass in the Hugo build. SCSS sources remain in assets/scss/ + assets/vendor/ if you want to re-enable Hugo Pipes later.
- JS uses CDN jQuery/Bootstrap (matches prior built pages) plus local assets/js/site.js.
- Search index currently excludes home, thanks, and search; adjust layouts/index.json if different coverage is wanted.
- .gitignore updated for Hugo (/public/, /resources/, .hugo_build.lock) while keeping common Jekyll ignores.
- No commit/push performed.

## Files removed (Jekyll)
- _config.yml, Gemfile, Gemfile.lock
- _layouts/, _includes/, _posts/, _sass/
- Root Jekyll pages/templates: index.html, about.md, contact.md, disclosure.md, privacy.md, start-here.md, terms.md, 404.html, llms.txt, robots.txt, search.json
- Section Jekyll folders: blog/, care/, guides/, pre-owned/, search/, sitemap/, thanks/, archive/
- Generated/cache: _site/, .jekyll-cache/, .sass-cache/

## Workflow fix (2026-12-15)
- GitHub Actions build failed with: `toml: invalid character at start of key: ?` when parsing `hugo.toml`.
- Cause: UTF-8 BOM on `hugo.toml` (and also found/fixed BOM on `layouts/partials/head.html`, `layouts/shortcodes/contact-form.html`, `layouts/_default/single.html`).
- Fix: removed BOM from those files; ensured `.github/workflows/hugo.yml` has no BOM.
- Also bumped workflow `HUGO_VERSION` from `0.128.0` to `0.172.0` to match the Hugo version used for this migration.

## Styling/layout fix (2026-12-15)
- Reported symptom after deploy: site CSS/style looked awful.
- Cause: the Hugo templates committed in the migration used a simplified home/layout structure and class names that did not match the original site design/CSS (e.g. simplified `index.html`, menu icon using Font Awesome without loading FA, and a non-matching page structure). The live deployed page also showed unexpected third-party scripts not present in source templates, indicating a stale/mismatched deployed HTML state.
- Fix: restored original Jekyll-era layout structure in Hugo templates (home masthead/plates/index, topic cards, anatomy/check sections, journal list, about teaser, navbar/footer/post/page/blog/archive/sitemap structure) and added the missing Font Awesome stylesheet for the navbar icon. Removed UTF-8 BOM from `layouts/_default/baseof.html`.
- Verification: local `hugo` build passes after fixes; generated `public/index.html` contains the expected design classes/sections and no tailwind/aos scripts. `public/assets/main.css` matches `static/assets/main.css`.
- Next action: commit and push these template fixes so GitHub Pages deploys the corrected HTML (the CSS file itself was already present on the live site).
