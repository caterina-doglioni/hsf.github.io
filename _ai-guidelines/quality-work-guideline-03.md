---
# GENERATED from the authors' drafts (03-augment-llm-knowledge.md).
# Please don't edit by hand: send changes to the authors of this page.
area: "quality-work"
area_title: "More quality work, not more code"
order: 3
---

## Consider adding to what the LLM knows: your own files, trusted skills, retrieval or fine-tuning.

*Principles: Verifiability and independent acceptance · Proportionality · Sustainability*

### Examples of aims for this guideline

* Give an LLM the project or domain information it lacks.
* Improve the performance of smaller models.

<details markdown="1">
<summary><h3>Explanation and reasoning</h3></summary>

* Adding information to what an LLM holds can improve its output. It may also improve the performance of smaller models.
* Most systems are stateless and long conversations lose details, so information worth keeping belongs in files, not in the chat. ([Ten Rules, rule 5](https://github.com/poldracklab/10sr_ai_assisted_coding/blob/f1832c85d9b67e7943799c4a95315472f5e006e1/paper/rules/context/rule5.md); [RSQKit, Q6](https://everse.software/RSQKit/repository_aware_assistance))
* More context doesn't always give a better answer. It can make the answer more confident, more diffuse and harder to check, and it adds costs in time, money, review effort and environmental impact. ([RSQKit, R3](https://everse.software/RSQKit/conversational_creation_with_zip_files_etc))
* A smaller model that meets the need uses less energy, and leaner systems stay open to institutions with fewer resources. ([SSI stack, section 1](https://www.software.ac.uk/guide/responsible-stack-edi-green-computing-and-ai); [SSI stack, section 2](https://www.software.ac.uk/guide/responsible-stack-edi-green-computing-and-ai))
* Tools with access to your files and repository may see more than you expect, so what you add is also a decision about what they may see. ([RSQKit, R6](https://everse.software/RSQKit/repository_aware_assistance); [RSQKit, R3](https://everse.software/RSQKit/conversational_creation_with_zip_files_etc))

</details>

<details markdown="1">
<summary><h3>Operational suggestions</h3></summary>

* Add markdown files with project or domain information to the context, for example architecture decisions, development standards and lessons learned. *[Transparency, disclosure and provenance]* ([Ten Rules, rule 5](https://github.com/poldracklab/10sr_ai_assisted_coding/blob/f1832c85d9b67e7943799c4a95315472f5e006e1/paper/rules/context/rule5.md); [Ten Rules, Appendix A](https://arxiv.org/html/2510.22254v2#A1))
* Use trusted skills. Keep repeated work as checked-in skills, instructions or custom agents, and use only skills you trust. *[Security and privacy · Verifiability and independent acceptance]* ([Microsoft, DV1, Table II(a)](https://arxiv.org/abs/2611.28996v1))
* Use retrieval (RAG) over your own documents: keep an indexed copy of the project context that the agent can draw on. *[Transparency, disclosure and provenance]* ([Microsoft, DV2, Table II(a)](https://arxiv.org/abs/2611.28996v1))
* Consider fine-tuning. Measure the energy it uses next to the gain in performance. *[Proportionality · Sustainability]* ([SSI stack, section 1](https://www.software.ac.uk/guide/responsible-stack-edi-green-computing-and-ai))
* Ask the agent to cite the files or sources it used, then check that they exist and say what it claims. If it can't point to real files, don't act on the answer. *[Verifiability and independent acceptance]* ([RSQKit, Q6](https://everse.software/RSQKit/repository_aware_assistance); [Microsoft, CC4, Table II(b)](https://arxiv.org/abs/2611.28996v1))
* Ask whether you need the larger model. Try the smallest model that meets the need, with the added information, and write down the answer. *[Proportionality · Sustainability · Equity and access]* ([SSI stack, section 3](https://www.software.ac.uk/guide/responsible-stack-edi-green-computing-and-ai))
* Add what the task needs, not everything. Choose the lowest AI intensity that still fits, since extra context can make answers more confident and harder to check. *[Proportionality · Verifiability and independent acceptance]* ([RSQKit, R3](https://everse.software/RSQKit/conversational_creation_with_zip_files_etc); [RSQKit, CC8](https://everse.software/RSQKit/cross_cutting_practices))
* Before sharing files or indexing documents, check them for sensitive data: passwords, tokens, API keys, private URLs, personal data and unpublished results. Keep confidential information outside the repository so the AI can't reach it. *[Security and privacy]* ([RSQKit, Q3](https://everse.software/RSQKit/conversational_creation_with_zip_files_etc); [Microsoft, CC3, Table II(b)](https://arxiv.org/abs/2611.28996v1))
* Keep the added material current: ask the agent to scan the documentation against the code and flag drift and stale or conflicting statements. *[Verifiability and independent acceptance]* ([Microsoft, MW5, Table II(b)](https://arxiv.org/abs/2611.28996v1))

</details>
