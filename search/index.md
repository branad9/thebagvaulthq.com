---
layout: page
title: Search
description: "Search every guide and page on The Bag Vault."
permalink: /search/
sitemap: false
---

<div class="search-page">
  <form class="search-page-form" action="{{ '/search/' | relative_url }}" method="get" role="search">
    <label class="sr-only" for="search-input">Search The Bag Vault</label>
    <input type="search" id="search-input" name="q" placeholder="Search guides, topics and pages…" autocomplete="off">
    <button type="submit">Search</button>
  </form>

  <p id="search-status" class="search-status" role="status" aria-live="polite">Type a word or phrase to search the site.</p>
  <ul id="search-results" class="search-results"></ul>

  <noscript>
    <p>Search needs JavaScript. You can browse the <a href="{{ '/blog/' | relative_url }}">blog</a> or start with <a href="{{ '/guides/' | relative_url }}">Handbag Guides</a>.</p>
  </noscript>
</div>
