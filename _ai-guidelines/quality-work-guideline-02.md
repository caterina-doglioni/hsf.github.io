---
# GENERATED from the authors' drafts (02-thorough-project-planning.md).
# Please don't edit by hand: send changes to the authors of this page.
area: "quality-work"
area_title: "More quality work, not more code"
order: 2
---

## A thorough plan pays off: coding agents and people alike work better under clear instructions.

*Principles: Human accountability · Verifiability and independent acceptance · Bounded autonomy and control*

### Examples of aims for this guideline

* Develop or refactor code with LLMs so that it carries less technical debt, not more.
* Speed up work you could confidently do yourself but that would take a lot of time.
* Improve documentation.

<details markdown="1">
<summary><h3>Explanation and reasoning</h3></summary>

* Planning the project carefully before coding helps both kinds of worker. Coding agents and humans do better work when they know clearly what is being asked.
* With a plan in hand, you can judge the output, and the AI doesn't fill the gaps with assumptions that are probably wrong for your project. ([Ten Rules, rule 4](https://github.com/poldracklab/10sr_ai_assisted_coding/blob/f1832c85d9b67e7943799c4a95315472f5e006e1/paper/rules/context/rule4.md))
* Automation doesn't resolve unclear requirements or design choices. It only implements the uncertainty faster. ([RSQKit, U1](https://everse.software/RSQKit/ai_usecases_across_the_spectrum))
* Specifications and tests give people and AI tools the same stable target, and keep the intended behaviour separate from the implementation. ([RSQKit, CC2](https://everse.software/RSQKit/cross_cutting_practices))
* Strategic direction and the decision on what to build belong with people. The AI can draft and critique, then take over once those decisions are made. ([Microsoft, DP6 and DP7, Table II(a)](https://arxiv.org/abs/2611.28996v1))

</details>

<details markdown="1">
<summary><h3>Operational suggestions</h3></summary>

* Set out the plan before coding starts: what the software must do, constraints, edge cases, success criteria, and how it fits with what already exists. *[Human accountability · Verifiability and independent acceptance]* ([Ten Rules, rule 4](https://github.com/poldracklab/10sr_ai_assisted_coding/blob/f1832c85d9b67e7943799c4a95315472f5e006e1/paper/rules/context/rule4.md); [RSQKit, U1](https://everse.software/RSQKit/ai_usecases_across_the_spectrum))
* Start from the work, not the tool. Decide what you want to achieve first, then pick the lowest AI intensity that still fits. *[Proportionality]* ([RSQKit, G3](https://everse.software/RSQKit/how_do_you_use_AI_to_develop_quality_research_software))
* For each task, write down what the tool may see, what it may control, which quality checks apply, and how correctness will be reviewed. *[Bounded autonomy and control · Verifiability and independent acceptance]* ([RSQKit, G3](https://everse.software/RSQKit/how_do_you_use_AI_to_develop_quality_research_software))
* Learn how the field handles the problem before planning: standard tools, data formats, and whether an existing implementation already does the job. *[Capability preservation · Verifiability and independent acceptance]* ([Ten Rules, rule 1](https://github.com/poldracklab/10sr_ai_assisted_coding/blob/f1832c85d9b67e7943799c4a95315472f5e006e1/paper/rules/prep/rule1.md); [Microsoft, DP1, Table II(a)](https://arxiv.org/abs/2611.28996v1))
* While planning, ask the AI for assumptions, missing requirements and trade-offs, not code. If something stays unclear, go back to the people who know the constraints instead of automating around it. *[Human accountability]* ([RSQKit, U1](https://everse.software/RSQKit/ai_usecases_across_the_spectrum))
* Ask for several design options with trade-offs, then choose yourself. Have the AI critique your draft design for gaps, unstated assumptions and corner cases. *[Human accountability · Verifiability and independent acceptance]* ([Microsoft, DP2, Table II(a)](https://arxiv.org/abs/2611.28996v1))
* Have the AI turn an approved design into work items and an implementation plan, and refine that plan before it starts implementing. Keep the generated plan linked to the design it came from. *[Human accountability · Transparency, disclosure and provenance]* ([Microsoft, DP3 and DV1, Table II(a)](https://arxiv.org/abs/2611.28996v1))
* Keep the plan in files the agent reads: specifications, architecture decisions and constraints. Consider spec-driven tooling with gated phases (specify, plan, tasks). *[Transparency, disclosure and provenance · Bounded autonomy and control]* ([Ten Rules, rule 4](https://github.com/poldracklab/10sr_ai_assisted_coding/blob/f1832c85d9b67e7943799c4a95315472f5e006e1/paper/rules/context/rule4.md); [Ten Rules, rule 5](https://github.com/poldracklab/10sr_ai_assisted_coding/blob/f1832c85d9b67e7943799c4a95315472f5e006e1/paper/rules/context/rule5.md))
* Break the plan into small steps, each with a clear goal and success check. Start with a function signature and one small test, then grow it step by step. *[Bounded autonomy and control · Verifiability and independent acceptance]* ([Ten Rules, rule 4](https://github.com/poldracklab/10sr_ai_assisted_coding/blob/f1832c85d9b67e7943799c4a95315472f5e006e1/paper/rules/context/rule4.md); [Microsoft, CC5, Table II(b)](https://arxiv.org/abs/2611.28996v1))
* Keep the stages apart: ask for analysis first, then proposed changes, then the changes themselves, and review each patch. *[Bounded autonomy and control]* ([RSQKit, Q3](https://everse.software/RSQKit/conversational_creation_with_zip_files_etc); [RSQKit, Q6](https://everse.software/RSQKit/repository_aware_assistance))
* Turn the key behaviour in the plan into acceptance tests before implementation starts. *[Verifiability and independent acceptance]* ([RSQKit, CC2](https://everse.software/RSQKit/cross_cutting_practices); [Ten Rules, rule 6](https://github.com/poldracklab/10sr_ai_assisted_coding/blob/f1832c85d9b67e7943799c4a95315472f5e006e1/paper/rules/testing/rule6.md))

</details>
