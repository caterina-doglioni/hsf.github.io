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
  /* Themes (e.g. "Quality and trust"): a dark grey banner above their topical areas */
  .ai-guidelines .theme-title {
    font-size: 22px;
    font-weight: bold;
    color: #ffffff;
    background-color: #555555;
    padding: 8px 16px;
    margin: 50px 0 10px;
    border-radius: 3px;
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
  /* Number the guidelines 1, 2, 3... in page order (CSS counter, no JavaScript) */
  .ai-guidelines { counter-reset: guideline; }
  .ai-guidelines .guideline h2::before {
    counter-increment: guideline;
    content: counter(guideline) ". ";
    font-style: normal;
    font-weight: bold;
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
  /* Option A, "titles only" switch (CSS only, no JavaScript): the link to
     #titles-only makes this div the :target, which hides everything in the
     preamble and in each guideline except their headings. */
  #titles-only:target .preamble > :not(h1),
  #titles-only:target .guideline > :not(h2) { display: none; }
</style>

<div class="ai-guidelines" id="titles-only" markdown="1">

<div class="preamble" markdown="1">

# Preamble

These guidelines are meant as a shared starting point for responsible use of AI-assisted coding tools within our communities, kicked off by the [HEP Software Foundation](https://hepsoftwarefoundation.org/) and the [EuCAIF FAIR and Sustainable Working Group](https://eucaif.org/working-groups/) (see the acknowledgements for further contributions) and built together with members of our community.
These guidelines are community-driven, and are both inspired and complemented by various published resources provided below.

These guidelines are not to be taken as a set of rules. 
It is up to software project or experiment to decide if/how they want to approach each of the presented topical areas based on their own shared norms and priorities.
Similarly, it is up to software projects and experiments to decide if/how to implement any of these guidelines directly to fit their use, whilst ideally also providing feedback and examples of use to the curators (listed at the end of this preamble) to expand our perspective.

This is a living document, meaning that it will be updated regularly. Issues/feedback can be posted on [the HSF Github](https://github.com/HSF/hsf.github.io).

These guidelines do not cover **security**, **privacy** and **legal matters** - software projects should defer to guidelines of their institution, laboratory and collaboration for these aspects. For CERN, you can consult the [CERN Security Principles when using AI Tools](https://security.web.cern.ch/rules/en/ai-tools.shtml) and the resources from the [OWASP GenAI Security Project](https://genai.owasp.org/resources/), the [CERN rules on Privacy and AI](https://privacy.web.cern.ch/data-privacy-practice/artificial-intelligence-ai/), and [General considerations on AI Coding tools](https://ai-coding-tools.docs.cern.ch/considerations/).

<details markdown="1">
<summary><h3>Guiding principles</h3></summary>

Learning from the experience from the Pythia community software project, we have mapped these guidelines to a set of core values inspired by [CERN](https://careers.cern/cerns-values/), the [EU’s seven principles for trustworthy AI](https://op.europa.eu/en/publication-detail/-/publication/d3988569-0434-11ea-8c1f-01aa75ed71a1/language-en), our home institutes, and the references we cited in the guidelines themselves.

These are:

* Human accountability
* Proportionality
* Verifiability and independent acceptance
* Transparency, disclosure and provenance
* Bounded autonomy and control
* Capability preservation
* Security and privacy
* Sustainability
* Equity and access

</details>

<details markdown="1">
<summary><h3>Acknowledgements</h3></summary>

These guidelines draw on the input and discussions of:

* the [HEP Software Foundation](https://hepsoftwarefoundation.org);
* the speakers and participants of the ["Responsible AI-assisted coding and common training aspects" HSF meetings](https://indico.cern.ch/category/7976/);
* representatives of the [EuCAIF Fair & Sustainable WG](https://eucaif.org/activities/);
* the [Interexperiment ML working group at CERN](https://iml.web.cern.ch/);
* the [EVERSE project](https://everse.software/) and the [RSQKit](https://everse.software/RSQKit/) in particular;
* the recent ["Towards a National-Scale AI Collaboration in HEP" US blueprint workshop](https://indico.flatironinstitute.org/event/4120/);
* the in-person and remote participants of the [2026 WLCG/HSF Workshop](https://indico.cern.ch/event/1655190/timetable/?view=standard#b-693173-parallel-session-inte);
* the participants of the joint meeting "Responsible Research Computing and AI-Assisted Software Development" at the University of Manchester, organised by the [C++ Users Group](https://research-it.manchester.ac.uk/news/2025/06/24/launch-of-the-c-user-group/) and [Green Compute for Research @UoM](https://research-it.manchester.ac.uk/news/2026/02/03/green-compute-for-research-uom/) within the [CaDiR community](https://research-it.manchester.ac.uk/building-communities/).

These acknowledgements recognise contributions to the discussion. The guidelines themselves are the curators' synthesis, and the groups named have not necessarily endorsed every point.

#### Curators

Caterina Doglioni and Claire Antel, with input from Tobias Fitschen, Nicole Skidmore, Michael Sparks and Michel Hernandez Villanueva.

#### AI declaration

Generative AI was used to prepare this page: see our [AI declaration](aidecl-ai-assisted-coding-guidelines.yml). The declaration follows the format of [ai-declaration.org](https://ai-declaration.org/).

</details>

**How to read these guidelines:** each guideline is a short statement followed by its aims, and the "Reasoning" and "Suggestions" drop-downs (click the ▸ arrow) open the explanation behind it and practical steps you can take.

</div>

{% comment %}
  The guidelines, grouped by topical area, from _ai-guidelines/.
  Those files are generated from the authors' drafts: see _ai-guidelines/_README.md.
{% endcomment %}
Show: [titles only](#titles-only) · [full text](#preamble)

{% comment %} Order of the guidelines on this page: one file from _ai-guidelines/ per line
   (name without .md). To reorder, move a line. {% endcomment %}
{% capture guideline_order %}
quality-work-architect-context-and-intent
quality-work-thorough-project-planning
quality-work-augment-llm-knowledge
quality-work-design-tests-before-coding
check-and-trust-keep-non-ai-skills-sharp
check-and-trust-audit-trail-for-coding-agents
review-burden-explain-what-you-submit
review-burden-remove-technical-debt-not-add
review-burden-small-incremental-changes
grow-skills-keep-software-fundamentals
grow-skills-specification-design-verification-skills
grow-skills-understand-what-the-tool-produces
critical-eye-learn-the-tools-from-evidence
critical-eye-build-an-ai-workflow-for-quality
recognition-domain-knowledge-and-coding-skills
recognition-soft-and-collaborative-skills
recognition-communicate-quality-and-trust
recognition-highlight-domain-expertise
proportionate-use-match-tool-and-model-to-task
proportionate-use-automate-instead-of-regenerating-code
known-cost-know-and-acknowledge-the-cost
known-cost-estimate-and-disclose-the-footprint
community-avoid-lock-in-common-infrastructure
credit-ownership-preserve-credit-and-ownership
culture-work-with-colleagues-towards-a-shared-culture
{% endcapture %}
{% include ai-guidelines.html %}

<div class="references" markdown="1">

# References

Sources cited in the guidelines, in APA style. Pages without a publication date are marked (n.d.), with the date we last retrieved them.

* Bridgeford, E. W., Campbell, I., Chen, Z., Lin, Z., Ritz, H., Vandekerckhove, J., & Poldrack, R. A. (2025). *Ten simple rules for AI-assisted coding in science* (arXiv:2510.22254v2). arXiv. [https://arxiv.org/abs/2510.22254v2](https://arxiv.org/abs/2510.22254v2). The individual rules are in the paper's repository: [https://github.com/poldracklab/10sr_ai_assisted_coding](https://github.com/poldracklab/10sr_ai_assisted_coding)
* CERN. (n.d.). *CERN's values*. Retrieved December 17, 2026, from [https://careers.cern/cerns-values/](https://careers.cern/cerns-values/)
* Choudhuri, R., Moussaoui, F. A., Badea, C., Bird, C., Butler, J. L., Houck, B., Burnett, M., & Sarma, A. (2026). *"What should I do?" Guidelines for responsibly integrating AI in software engineering* (arXiv:2611.28996v1). arXiv. [https://arxiv.org/abs/2611.28996v1](https://arxiv.org/abs/2611.28996v1)
* CodeCarbon. (n.d.). *EcoLogits calculator* [Web application]. Retrieved December 17, 2026, from [https://calculator.ecologits.ai/](https://calculator.ecologits.ai/)
* Edmunds, S. C. (n.d.). *Responsible use of AI in research software*. Institute for Research Software. Retrieved December 17, 2026, from [https://www.software.ac.uk/guide/responsible-use-ai-research-software](https://www.software.ac.uk/guide/responsible-use-ai-research-software)
* EVERSE. (n.d.). *AI guidance and practice*. RSQKit: Research Software Quality Kit. Retrieved December 17, 2026, from [https://everse.software/RSQKit/ai](https://everse.software/RSQKit/ai). Pages cited:
  * [Use cases across the spectrum](https://everse.software/RSQKit/ai_usecases_across_the_spectrum)
  * [Spectrum of intensity of AI usage](https://everse.software/RSQKit/spectrum_of_intensity_of_ai_usage)
  * [Cross-cutting practices](https://everse.software/RSQKit/cross_cutting_practices)
  * [Conversational interaction (intensity 1)](https://everse.software/RSQKit/conversational_interaction)
  * [Conversational artefact creation (intensity 2)](https://everse.software/RSQKit/conversational_artefact_creation)
  * [Conversational creation with zip files (intensity 3)](https://everse.software/RSQKit/conversational_creation_with_zip_files_etc)
  * [Editor-integrated local assistant (intensity 5)](https://everse.software/RSQKit/editor_integrated_local_assistant)
  * [Repository-aware assistance (intensity 6)](https://everse.software/RSQKit/repository_aware_assistance)
  * [Constrained local tool-using agents (intensity 7)](https://everse.software/RSQKit/constrained_local_tool_using_agents)
  * [Managed or cloud coding agents (intensity 8)](https://everse.software/RSQKit/managed_or_cloud_coding_agents)
  * [CI/PR/repository agents (intensity 9)](https://everse.software/RSQKit/ci_pr_repository_agents)
  * [Open-ended autonomous agents (intensity 10)](https://everse.software/RSQKit/open_ended_autonomous_agents)
* High-Level Expert Group on Artificial Intelligence. (2019). *Ethics guidelines for trustworthy AI*. Publications Office of the European Union. [https://op.europa.eu/en/publication-detail/-/publication/d3988569-0434-11ea-8c1f-01aa75ed71a1/language-en](https://op.europa.eu/en/publication-detail/-/publication/d3988569-0434-11ea-8c1f-01aa75ed71a1/language-en)
* Katz, D. S., Ahern, S., Barker, M., Cosden, I., Druskat, S., et al. (2026). *Research software in an age of AI-assisted development: Reflections from Edinburgh* [Report]. Zenodo. [https://doi.org/10.5281/zenodo.20321134](https://doi.org/10.5281/zenodo.20321134)
* Nenadic, A., Sparks, M., & Sufi, S. (Eds.). (2026, November 12). *Developing research software with AI*. RSQKit: Research Software Quality Kit, EVERSE. [https://everse.software/RSQKit/how_do_you_use_AI_to_develop_quality_research_software](https://everse.software/RSQKit/how_do_you_use_AI_to_develop_quality_research_software)
* OpenAI. (2026, December 9). *How much water and electricity does AI use?* [https://openai.com/index/how-much-water-and-electricity-does-ai-use/](https://openai.com/index/how-much-water-and-electricity-does-ai-use/)
* Oviedo, F., Kazhamiaka, F., Choukse, E., Kim, A., Luers, A., Nakagawa, M., Bianchini, R., & Lavista Ferres, J. M. (2025). *Energy use of AI inference, efficiency pathways, and test-time scaling* (arXiv:2509.20241). arXiv. [https://arxiv.org/abs/2509.20241](https://arxiv.org/abs/2509.20241)
* Smith, A. (2026, September 9). *Where does the rigor go? Research software and the future of trustworthy science* [Keynote presentation]. RSECon26, Sheffield, UK. Zenodo. [https://doi.org/10.5281/zenodo.22672891](https://doi.org/10.5281/zenodo.22672891)
* Sustainable AI Group. (2026, September 29). *CLEER dashboard: AI inference energy + CO2e* [Data dashboard]. [https://cleerdash.sustainableaigroup.com/](https://cleerdash.sustainableaigroup.com/)
* Umeokoli, M. (n.d.). *The responsible stack: EDI, green computing, and AI*. Institute for Research Software. Retrieved December 17, 2026, from [https://www.software.ac.uk/guide/responsible-stack-edi-green-computing-and-ai](https://www.software.ac.uk/guide/responsible-stack-edi-green-computing-and-ai)
* US Research Software Engineer Association & Alliance for Data Science and AI. (n.d.). *Position statement on generative AI in the RSE workplace*. GitHub. Retrieved December 17, 2026, from [https://github.com/Academic-Data-Science-Alliance/rse-ai-position-statement/blob/main/RSE-AI-Final_Statement.md](https://github.com/Academic-Data-Science-Alliance/rse-ai-position-statement/blob/main/RSE-AI-Final_Statement.md)
* Wilson, S. N. (2026, September 30). *Assessing sustainability costs of large-scale data in frontier AI* [Seminar]. HSF Seminars, CERN. [https://indico.cern.ch/event/1689368/](https://indico.cern.ch/event/1689368/)

</div>

</div>
