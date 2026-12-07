---
layout: page
permalink: /publications/
title: publications
description:
nav: true
nav_order: 1
coming_soon: true # set to false once _bibliography/papers.bib has entries
---

{% if page.coming_soon %}

<p><em>Coming soon.</em></p>

{% else %}

<!-- _pages/publications.md -->

<!-- Bibsearch Feature -->

{% include bib_search.liquid %}

<div class="publications">

{% bibliography %}

</div>

{% endif %}
