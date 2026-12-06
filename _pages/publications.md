---
layout: page
permalink: /publications/
title: publications
nav: true
nav_order: 1
---

<!-- _pages/publications.md -->

<!-- Subtitle lives here, not in `description`, because `description` also fills the page's meta tags and a link there would show up as raw HTML in search results and link previews. -->
<p class="post-description" style="margin-top: -1.5rem">For the most up-to-date list, please see my <a href="https://scholar.google.com/citations?user=4VGI15AAAAAJ" style="color: var(--global-theme-color)">Google Scholar profile</a>.</p>

<!-- The theme draws the year headings in the divider color, which is nearly invisible. -->
<style>
  .publications h2.bibliography { color: var(--global-text-color-light); }
</style>

<!-- Bibsearch Feature -->

{% include bib_search.liquid %}

<div class="publications">

{% bibliography %}

</div>
