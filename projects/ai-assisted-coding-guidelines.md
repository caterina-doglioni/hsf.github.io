---
title: "AI-assisted coding guidelines"
author: Caterina Doglioni
layout: plain
---

<style>
  /* Page-specific styles: apply only inside .ai-guidelines on this page. */
  .ai-guidelines h2 { font-size: 24px; }
  .ai-guidelines h3 { font-size: 19px; }

  /* Drop-downs: Bootstrap 3 sets summary to display:block, which hides the
     browser's own arrow, so draw one that rotates when the section opens. */
  .ai-guidelines summary { cursor: pointer; list-style: none; }
  .ai-guidelines summary::-webkit-details-marker { display: none; }
  .ai-guidelines summary::before {
    content: "\25B8"; /* ▸ */
    display: inline-block;
    width: 1em;
    font-size: 19px;
    transition: transform 0.15s ease-in-out;
  }
  .ai-guidelines details[open] > summary::before { transform: rotate(90deg); }
  .ai-guidelines summary h3 { display: inline; }
</style>

<div class="ai-guidelines" markdown="1">

# Main heading placeholder

## Subheading placeholder

### Section one heading

**First line of bold text placeholder.**

**Second line of bold text placeholder.**

### Section two heading

- First bullet point placeholder
- Second bullet point placeholder
- Third bullet point placeholder

<details markdown="1">
<summary><h3 id="section-three-heading">Section three heading</h3></summary>

First line of text placeholder.

Second line of text placeholder.

Third line of text placeholder.

</details>

<details markdown="1">
<summary><h3 id="section-four-heading">Section four heading</h3></summary>

- First bullet point placeholder
- Second bullet point placeholder
- Third bullet point placeholder
- Fourth bullet point placeholder
- Fifth bullet point placeholder

</details>

</div>
