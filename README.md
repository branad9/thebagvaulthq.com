# The Bag Vault

Independent, editorial guides to designer handbags — choosing, buying pre-owned and caring for them. Published at <https://thebagvaulthq.com>.

## Stack

- Jekyll 4 for local builds; GitHub Pages builds the site with Jekyll 3.10
- **Clean Blog Jekyll** (Start Bootstrap), forked and vendored into this repository under `_layouts`, `_includes`, `_sass` and `assets/vendor`
- Plugins: `jekyll-seo-tag`, `jekyll-sitemap`, `jekyll-feed`

The theme is vendored rather than loaded as a remote theme, so the design can be edited without waiting on an upstream release. The original theme is MIT licensed; see `LICENSE-theme-clean-blog.txt`.

## Local development

Ruby 3.x and Bundler are required.

```bash
bundle install
bundle exec jekyll serve
```

The site runs at <http://localhost:4000>. GitHub Pages ignores the `Gemfile` at build time and uses its own supported plugin set; every plugin used here is on the GitHub Pages allowlist.

## Site structure

| Path | Purpose |
| --- | --- |
| `/` | Home: intro, topic cards and latest posts |
| `/blog/` | All posts |
| `/guides/` | Handbag Guides |
| `/pre-owned/` | Pre-Owned & Resale |
| `/care/` | Care & Maintenance |
| `/about/` | About the site and author |
| `/contact/` | Contact form |
| `/disclosure/` | Affiliate disclosure |
| `/privacy/` | Privacy policy |
| `/terms/` | Terms of use |
| `/404.html` | Not found page |

## Writing a post

Create a file in `_posts` named `YYYY-MM-DD-slug.md`:

```yaml
---
layout: post
title: "Your title"
subtitle: "Optional one-line summary"
date: 2026-12-03 09:00:00 +0530
author: Arvind Sharma
description: "Used for search results and social previews."
---

Your content in Markdown.
```

`layout: post` and `author: Arvind Sharma` are already set as defaults in `_config.yml`, so only `title`, `date` and the body are strictly required. Posts are published at `/blog/<slug>/`.

## Contact form

The contact page uses [Formspree](https://formspree.io) and needs no server code. To turn it on:

1. Create a free Formspree account and a new form.
2. Copy the endpoint, which looks like `https://formspree.io/f/abcdwxyz`.
3. Paste it into `contact_form_endpoint` in `_config.yml`.
4. Submit a test message and confirm it arrives.

Until the endpoint is set, the contact page shows a short “form is being set up” notice instead of a broken form. No email address is published on the site.

## Images

- `assets/img/og-default.png` — 1200×630 social preview used by `jekyll-seo-tag`.
- `assets/img/favicon.svg` — monogram favicon.

The site deliberately uses CSS gradients and typography instead of stock photography of specific products, so it never implies the author has handled a bag he has not.

## Deployment

Push to the `main` (or `master`) branch. In the repository settings, set **Pages → Source** to the branch and root folder. `CNAME` already points to `thebagvaulthq.com`.

## Editorial rules

- No fake credentials, author names or “expert” titles.
- No authentication claims: the site does not authenticate bags.
- Affiliate links are disclosed on every post and on `/disclosure/`.
- Prices and policies change; guides say so and point readers to the seller for current details.
