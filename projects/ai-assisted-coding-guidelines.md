---
title: "AI-assisted coding guidelines"
author: Caterina Doglioni
layout: plain
---

<style>
  /* Page-specific styles: this block only loads on this page.
     Colours come from css/hsf.css: #555555 (navbar grey), #cc5555 (link red),
     #f39c12 (hover/announcement orange, used for accents only: low contrast as text). */
  .blog-title { font-size: 32px; }
  .ai-guidelines { font-size: 14.5px; }
  .ai-guidelines h1 {
    font-size: 26px;
    color: #555555;
    padding-bottom: 6px;
    border-bottom: 3px solid #f39c12;
  }
  /* Guidelines: italic, red, with an orange side bar */
  .ai-guidelines h2 {
    font-size: 19px;
    font-style: italic;
    line-height: 1.4;
    color: #cc5555;
    padding-left: 12px;
    border-left: 4px solid #f39c12;
  }
  /* Preamble: grey box with a dark side bar; its heading is red with no underline,
     to set it apart from the guideline-area headings above. */
  .ai-guidelines .preamble {
    background-color: #f5f5f5;
    border-left: 4px solid #555555;
    padding: 12px 18px 4px;
    margin: 20px 0 30px;
  }
  .ai-guidelines .preamble h1 {
    font-size: 22px;
    color: #cc5555;
    border-bottom: none;
    padding-bottom: 0;
    margin-top: 0;
  }
  /* One block per guideline file in _ai-guidelines/ */
  .ai-guidelines .guideline + .guideline { margin-top: 40px; }
  .ai-guidelines h3 { font-size: 15px; color: #555555; font-weight: bold; }

  /* Drop-downs: Bootstrap 3 sets summary to display:block, which hides the
     browser's own arrow, so draw one that rotates when the section opens. */
  .ai-guidelines summary { cursor: pointer; list-style: none; }
  .ai-guidelines summary::-webkit-details-marker { display: none; }
  .ai-guidelines summary::before {
    content: "\25B8"; /* ▸ */
    display: inline-block;
    width: 1em;
    font-size: 13px;
    color: #f39c12;
    transition: transform 0.15s ease-in-out;
  }
  .ai-guidelines details[open] > summary::before { transform: rotate(90deg); }
  /* Closed drop-downs sit close together; an open one gets the usual
     heading-to-text space (as under the other h3 headings) before its content. */
  .ai-guidelines summary h3 { display: inline; }
  .ai-guidelines summary { margin: 6px 0; }
  .ai-guidelines details[open] > summary { margin-bottom: 12px; }
</style>

<div class="ai-guidelines" markdown="1">

<div class="preamble" markdown="1">

# Preamble

This is a living document, meaning that it will be updated regularly (on the HSF Github).

The guidelines are meant as a shared starting point, rather than a set of rules.

Each software project or experiment can reflect on the topical areas covered below, and decide how they want to approach guidelines within these areas based on shared norms and priorities.

The guidelines in each topical area can be used directly as well, but it is up to software projects and experiments to decide how and what to implement, ideally providing feedback to expand the HSF’s perspective.

</div>

{% comment %}
  The guidelines, grouped by topical area, from _ai-guidelines/.
  Those files are generated from the authors' drafts: see _ai-guidelines/_README.md.
{% endcomment %}
{% include ai-guidelines.html %}

</div>
