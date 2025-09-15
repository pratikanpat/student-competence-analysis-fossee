# Submission: Research Plan & Reasoning
**Task:** Evaluating Open-Source AI Models for High-Level Python Competence Analysis

## Research Plan 
Open source models and tools that can potentially demonstrate code understanding will be identified through a focused landscape scan. Co-localized code LLMs such as code-specific LLMs, static analyzers, and educational analytics frameworks will be given the highest priority. Permissive license, domain-specific training (Python/code tokens), context-window capacity, community maintenance and benchmark evidence would be the filtering criteria for candidates. I will create a small pipeline for each shortlisted model: run static analysis (lint/type checks) so that clear syntactic/semantic issues can be surfaced and then prompt the model to:
(a) summarize the student's approach, 
(b) generate 2-3 conceptual probing prompts and 
(c) hypothesize likely misconceptions. 
This quick prototyping + prompt engineering step reveals which models naturally produce pedagogical outputs and which require instruction-tuning or a scaffolding layer. 

The mixed-method evaluation will serve as the validation of applicability: automated checks (format, absence of direct solutions), benchmark baselines (HumanEval/MBPP for coding knowledge), an LLM-as-judge pass where a rubric scores prompt quality, and human-in-the-loop review by Python educators on a curated golden set of student submissions. The success criteria are as follows: prompts relevant to the student code, the ability of known misconceptions in the golden set to be surfaced by the prompts and prompts that encourage explanation without providing full solutions. The promising models that fail pedagogical checks will be progressively worked on through targeted prompt engineering or fine-tuning and then re-evaluated. 

## Reasoning 
**What makes a model suitable for high-level competence analysis?**  
A matching model should be code-aware (deep learning over extensive, high-quality code corpora), context-capable (able to understand large context windows for multi-file analysis), controllable or fine-tunable (to be able to stably produce teaching prompts), interpretable (to be able to trust the outputs by educators), ethically usable (with a permissive license and deployable under privacy constraints), and seamless with static analysis and human workflows.

**How would you test whether a model generates meaningful prompts?**  
Apply layered assessment:

(A) automated unit tests aiming at prompt format and non-disclosure heuristics;

(B) benchmark tests (HumanEval/MBPP) for verifying baseline coding knowledge;

(C) LLM-as-judge rating of generated prompts against a rubric (clarity, relevance, conceptual depth, non-giving-of-solution);

(D) human expert opinion on a selected set of golden samples assessing usefulness and ability to reveal misconceptions;

(E) small classroom/pilot A/B tests for determining whether student responses to AI prompts show deeper explanation or reduced repeated misconceptions.

**What trade-offs might exist between accuracy, interpretability, and cost?**  
To achieve better accuracy, the use of bigger models with greater computing power is required, which, in turn, raises the cost and the time taken. Black-box high-accuracy models can lower the extent of explainability and the trust of educators, while smaller or distilled models, which are more cost-effective and interpretable, may be unable to find the faintest conceptual errors. The operational cost is also transformed to the infrastructure and the staff for verification when open-source models are employed.

A working system can combine these elements with the use of a hybrid stack: more extensive offline models for deep analysis and generation of rubrics; distilled or smaller models for on-the-fly prompts; and human-in-the-loop supervision for the most critical decisions.

**Why did you choose the model you evaluated, and what are its strengths or limitations?**  
I chose to assess **StarCoder** primarily due to the fact the model is trained extensively on code, tests/benchmarks well for coding-related tasks, has a user/open-community-friendly license, and is capable of handling large contexts. All these features made it very attractive to me.

Positive aspects of StarCoder consist of: exposure of domain-specific tokens to Python idioms, the high capability of code completion, and the ease of deployment locally with transparency.

On the downside, StarCoder is mostly a completion model (i.e. it requires instruction-tuning or carefully designed prompts if one wants to use it for teaching by generating pedagogical questions), it is able to fabricate corrections or be over-confident in its abilities, it demands a lot of hardware resources for big-scale deployment, and it cannot be used for identifying a student's internal mental model alone - thus, human pedagogical design and validation are still needed.

