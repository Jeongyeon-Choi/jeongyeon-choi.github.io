---
layout: page
permalink: /publications/
title: publications
description:
nav: true
nav_order: 2
_styles: |
  .publication-quote {
    max-width: 50rem;
    margin: 0 0 2.5rem;
    padding-left: clamp(1rem, 2vw, 1.5rem);
    border-left: 2px solid var(--global-theme-color);
  }
  .publication-quote blockquote {
    margin: 0;
    padding: 0;
    border: 0;
    font: italic clamp(1rem, 0.95rem + 0.2vw, 1.1rem)/1.6 Georgia, "Times New Roman", serif;
    text-wrap: pretty;
  }
  .publication-quote figcaption {
    margin-top: 0.65rem;
    color: var(--global-theme-color);
    font-size: 0.85rem;
    font-weight: 500;
  }
---

<!-- _pages/publications.md -->

<figure class="publication-quote">
  <blockquote>
    <p>“Scientific progress—the accumulated effort of your contributions—depends upon a free flow of information, of thousands of minute facts, of millions of seemingly unrelated observations made and reported by scientists in diverse specialties.”</p>
  </blockquote>
  <figcaption>— Eugene Garfield</figcaption>
</figure>

<!-- Bibsearch Feature -->

{% include bib_search.liquid %}

<div class="publications">

{% bibliography %}

</div>
