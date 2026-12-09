---
# Edited by hand (manual pass), starting from the authors' draft (01-architect-context-and-intent.md).
area: "quality-work"
area_title: "Get more quality work done"
order: 1
---

## Think of yourself as the architect: the context and intent in your prompts and documentation should be yours, and made clear to both humans and coding agents.

*Principles: Human accountability · Verifiability and independent acceptance · Transparency, disclosure and provenance · Capability preservation*

### Examples of goals you may want to reach using this guideline

* Develop or refactor code with LLMs so that it carries less technical debt, not more.
* Speed up work you could confidently do yourself but that would take a lot of time.
* Improve documentation based on the codebase.

<details markdown="1">
<summary><h3>Explanations and reasoning</h3></summary>

* Prompts and documentation should state what the code is for and what its purpose is, including context in a larger project.
* LLMs often can't recover that from the code itself, so it has to be provided by humans. Agents also need this context as much as humans do.
* Ideally, code written to be read by humans is already the detailed documentation.
* Without context containing a sketch of your intent, the LLM fills the gaps with assumptions that may be wrong for your project. ([Ten Rules, rule 4](https://github.com/poldracklab/10sr_ai_assisted_coding/blob/f1832c85d9b67e7943799c4a95315472f5e006e1/paper/rules/context/rule4.md))
* Cleaner-looking code can hide why it was written that way, and generated documentation tends to describe what the assistant thinks the code should do, not what it does. ([RSQKit R3](https://everse.software/RSQKit/conversational_creation_with_zip_files_etc) and [R5](https://everse.software/RSQKit/editor_integrated_local_assistant))
* Reviewing plausible output without context can feel like understanding. ([RSQKit, G3](https://everse.software/RSQKit/how_do_you_use_AI_to_develop_quality_research_software))
* Knowledge from instructing an agent or an LLM in a chat or in a series of instructions will be lost, so it’s worth having content and intent written down in files and documentation. ([RSQKit, Q6](https://everse.software/RSQKit/repository_aware_assistance); [Ten Rules, rule 5](https://github.com/poldracklab/10sr_ai_assisted_coding/blob/f1832c85d9b67e7943799c4a95315472f5e006e1/paper/rules/context/rule5.md))

</details>

<details markdown="1">
<summary><h3>Operational suggestions</h3></summary>

* Sketch the solution before you prompt: inputs, outputs, constraints, edge cases, success criteria, and the existing code the new code has to fit. *[Human accountability · Verifiability and independent acceptance]* ([Ten Rules, rule 4](https://github.com/poldracklab/10sr_ai_assisted_coding/blob/f1832c85d9b67e7943799c4a95315472f5e006e1/paper/rules/context/rule4.md))
* Keep the framing and design decisions for yourself, as you have domain expertise and experience that you can’t guarantee an LLM or a coding agent will have, then hand over the translation into code. *[Capability preservation · Human accountability]* ([Ten Rules, rule 2](https://github.com/poldracklab/10sr_ai_assisted_coding/blob/f1832c85d9b67e7943799c4a95315472f5e006e1/paper/rules/prep/rule2.md))
* At the design stage, ask for assumptions, missing requirements and trade-offs, not code. Ask for several options, then choose yourself. *[Human accountability]* ([RSQKit, U1](https://everse.software/RSQKit/ai_usecases_across_the_spectrum); [Microsoft, DP2 and DP6](https://arxiv.org/abs/2611.28996v1))
* Write acceptance tests from your own requirements or domain examples. The AI can add supporting tests, but tell it not to change the tests to fit the code. *[Verifiability and independent acceptance]* ([RSQKit CC2](https://everse.software/RSQKit/cross_cutting_practices) and [Q2](https://everse.software/RSQKit/conversational_artefact_creation); [Ten Rules, rule 6](https://github.com/poldracklab/10sr_ai_assisted_coding/blob/f1832c85d9b67e7943799c4a95315472f5e006e1/paper/rules/testing/rule6.md))
* Write detailed prompts, design and context (for your documentation and coding agents)  yourself, and keep them if possible. *[Human accountability]*
* Document purpose, scope and context rather than just the mechanics of the code line by line. *[Transparency, disclosure and provenance]*
* Write code, documentation and merge requests messages that can be read by humans *[Capability preservation · Verifiability and independent acceptance]*
* Prior to merge requests, you should make sure that what you wrote in READMEs and documentation satisfies the code’s design and intent, and that documentation describes actual behaviour rather than intended behaviour. *[Verifiability and independent acceptance]* ([Microsoft, MW5](https://arxiv.org/abs/2611.28996v1); [RSQKit, Q5](https://everse.software/RSQKit/editor_integrated_local_assistant))
* Keep project context in files the coding agent reads, examples:
  * an instruction file (AGENTS.md or equivalent) saying what is acceptable, what isn't and why;
  * a memory file with architecture decisions, constraints and known issues;
  * a separate file for non-negotiables such as security or methodological constraints.
* Move what you learn in a chat into these files, docs or issues. Instruction files guide the agent but don't control it. *[Transparency, disclosure and provenance · Bounded autonomy and control]* ([RSQKit, G3](https://everse.software/RSQKit/how_do_you_use_AI_to_develop_quality_research_software) and [Q6](https://everse.software/RSQKit/repository_aware_assistance); [Ten Rules, rule 5](https://github.com/poldracklab/10sr_ai_assisted_coding/blob/f1832c85d9b67e7943799c4a95315472f5e006e1/paper/rules/context/rule5.md) and [Appendix A](https://arxiv.org/html/2510.22254v2#A1); [Microsoft, DV2](https://arxiv.org/abs/2611.28996v1))
* Tell the agent to ask when context is missing, and to state its scope, assumptions and uncertainty. *[Bounded autonomy and control · Transparency, disclosure and provenance]* ([Microsoft, CC1 and CC4](https://arxiv.org/abs/2611.28996v1))

</details>
