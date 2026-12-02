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
  .ai-guidelines h3 { font-size: 16.5px; color: #555555; font-weight: bold; }

  /* Drop-downs: Bootstrap 3 sets summary to display:block, which hides the
     browser's own arrow, so draw one that rotates when the section opens. */
  .ai-guidelines summary { cursor: pointer; list-style: none; }
  .ai-guidelines summary::-webkit-details-marker { display: none; }
  .ai-guidelines summary::before {
    content: "\25B8"; /* ▸ */
    display: inline-block;
    width: 1em;
    font-size: 15px;
    color: #f39c12;
    transition: transform 0.15s ease-in-out;
  }
  .ai-guidelines details[open] > summary::before { transform: rotate(90deg); }
  .ai-guidelines summary h3 { display: inline; }
</style>

<div class="ai-guidelines" markdown="1">

# Get more quality work done

## Think of yourself as the architect: the context and intent in your prompts and documentation should be yours, and made clear to both humans and coding agents.

*Principles*: Human accountability; Verifiability and independent acceptance; Transparency, disclosure and provenance; Capability preservation 

### Examples of goals you may want to reach using this guideline

- Develop or refactor code with LLMs so that it carries less technical debt, not more.
- Speed up work you could confidently do yourself but that would take a lot of time.
- Improve documentation based on the codebase.

<details markdown="1">
<summary><h3 id="section-three-heading">Explanations and reasoning</h3></summary>

- Prompts and documentation should state what the code is for and what its purpose is, including context in a larger project. 
- LLMs often can't recover that from the code itself, so it has to be provided by humans. Agents also need this context as much as humans do. 
- Ideally, code written to be read by humans is already the detailed documentation.
- Without context containing a sketch of your intent, the LLM fills the gaps with assumptions that may be wrong for your project. (Ten Rules, rule 4)
- Cleaner-looking code can hide why it was written that way, and generated documentation tends to describe what the assistant thinks the code should do, not what it does. (RSQKit R3 and R5)
- Reviewing plausible output without context can feel like understanding. (RSQKit, G3)
- Knowledge from instructing an agent or an LLM in a chat or in a series of instructions will be lost, so it’s worth having content and intent written down in files and documentation. (RSQKit, Q6; Ten Rules, rule 5)

</details>

<details markdown="1">
<summary><h3 id="section-four-heading">Operational suggestions</h3></summary>

- Sketch the solution before you prompt: inputs, outputs, constraints, edge cases, success criteria, and the existing code the new code has to fit. [Human accountability · Verifiability and independent acceptance] (Ten Rules, rule 4)

- Keep the framing and design decisions for yourself, as you have domain expertise and experience that you can’t guarantee an LLM or a coding agent will have, then hand over the translation into code. [Capability preservation · Human accountability] (Ten Rules, rule 2)

- At the design stage, ask for assumptions, missing requirements and trade-offs, not code. Ask for several options, then choose yourself. [Human accountability] (RSQKit, U1; Microsoft, DP2 and DP6)

- Write acceptance tests from your own requirements or domain examples. The AI can add supporting tests, but tell it not to change the tests to fit the code. [Verifiability and independent acceptance] (RSQKit CC2 and Q2; Ten Rules, rule 6)

- Write detailed prompts, design and context (for your documentation and coding agents)  yourself, and keep them if possible. [Human accountability]

- Document purpose, scope and context rather than just the mechanics of the code line by line. [Transparency, disclosure and provenance]

- Write code, documentation and merge requests messages that can be read by humans [Capability preservation · Verifiability and independent acceptance]

- Prior to merge requests, you should make sure that what you wrote in READMEs and documentation satisfies the code’s design and intent, and that documentation describes actual behaviour rather than intended behaviour. [Verifiability and independent acceptance] (Microsoft, MW5; RSQKit, Q5)

- Keep project context in files the coding agent reads, examples:
   - an instruction file (AGENTS.md or equivalent) saying what is acceptable, what isn't and why;
   - a memory file with architecture decisions, constraints and known issues;
   - a separate file for non-negotiables such as security or methodological constraints.
- Move what you learn in a chat into these files, docs or issues. Instruction files guide the agent but don't control it. [Transparency, disclosure and provenance · Bounded autonomy and control] (RSQKit, G3 and Q6; Ten Rules, rule 5 and Appendix A; Microsoft, DV2)
- Tell the agent to ask when context is missing, and to state its scope, assumptions and uncertainty. [Bounded autonomy and control · Transparency, disclosure and provenance] (Microsoft, CC1 and CC4)


</details>

</div>
