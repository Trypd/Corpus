# Mind and Moral Status Attribution in Large Language Models

**Rachel C. Metzgar<sup>1,2,3</sup>, Geoff Keeling<sup>4,5</sup> and Winnie Street<sup>5,6</sup>**

<sup>1</sup> AE Studio  
<sup>2</sup> Princeton University  
<sup>3</sup> AI Sentience Scholars Program, Neuromatch  
<sup>4</sup> Google DeepMind  
<sup>5</sup> Institute of Philosophy, School of Advanced Study, University of London  
<sup>6</sup> Google, Paradigms of Intelligence Team

2026-12-15  
[arXiv:2612.19509v1](https://arxiv.org/abs/2612.19509v1) [cs.CL] 12 Dec 2026  
Corresponding author(s): <rachel.metzgar@ae.studio>  
© 2026 Google. All rights reserved

> **Conversion note:** This Markdown transcription covers all 87 pages, including the supplementary information. Figure captions are retained. The graphical panels are not embedded.

## Abstract

Mind attribution, or ascribing mental capacities such as consciousness, emotion, and agency to an entity, shapes human moral judgment. As LLMs increasingly mediate consequential decisions, their “folk psychology” of mind could become consequential if, like humans, it also informs their behaviors and moral judgments. With four experiments, we investigate the structure of mind attribution, its internal representational basis, and its causal relationship to moral-status judgment with 34 instruction-tuned LLMs. In Experiment 1, we adapt Gray, Gray, and Wegner’s (2007) mind-perception survey to LLMs, showing that they inherit the relational map of human mind perception, but with a bias toward Agency over Experience. In Experiment 2, we use representational similarity analysis of hidden states elicited by the non-evaluative prompt “Think about {entity}” to show that this mental state attribution map is spontaneously elicited when an entity is presented in a prompt. Experiment 3 probes models’ moral judgments of those same entities using Gray et al.’s moral judgment survey, and compares them to the mental state attributions from Experiment 1, showing that the degree of mind a model attributes to an entity predicts its downstream moral judgments, with Gray’s human dissociation appearing as a directional tendency. Experiment 4 establishes a causal link by ablating the internal subspace that encodes mind perception and measuring disruption to the model’s mind and moral judgments about novel entities compared to unrelated judgments. At each model’s best fitting subspace, we observe high mind selectivity (mind judgments disrupted more than unrelated control judgments in at least 6 of 8 comparisons) in 10 of 34 models, and across models the mind-selectivity of the intervention predicts its disruption of moral judgment ($r = 0.40$ for most mind selective models, and $r = 0.51$ under a single subspace fit on an expanded set of 120 entities). Taken together, LLMs inherit the relational geometry of human mind perception, deploy it spontaneously when thinking about an entity, and use it when deciding who deserves protection or blame.

Keywords: Large Language Models, Mind Attribution, Moral Status, Alignment, Mechanistic Interpretability

## 1. Introduction

The attribution of mental capacities to other entities is a cornerstone of human social cognition. In a classic study, a large-scale survey of more than 2,000 participants rated 13 diverse entities across 18 mental capacities, demonstrating that human mind perception is organized along two principal dimensions: Experience (the capacity to feel) and Agency (the capacity to act; see Figure 1; Gray et al., 2007). The two-factor structure has been widely used and extended across nearly two decades of follow-up work (Hindennach et al., 2024; Takahashi et al., 2016; Thellman et al., 2022). These two dimensions carry concrete moral consequences: entities perceived as having Experience are granted moral-patient status and protection, and entities perceived as having Agency are held accountable and assigned praise or blame (Gray et al., 2007, 2012; Waytz et al., 2010). The disposition to attribute mind to non-human entities, called anthropomorphism (Epley et al., 2007), shapes the moral concern, trust, and cooperation people extend across the human and non-human boundary (Waytz et al., 2014).

**Figure 1.** Human reference geometry: the (Agency, Experience) coordinates of the 13 entities digitised from Gray et al. (2007) Fig. 1 (see Section 2.1.1) and used as the reference in every analysis. The dashed line marks equal Experience and Agency.

What do current LLMs implicitly represent about minds, and do they inherit this folk psychological structure? LLMs increasingly mediate consequential decisions (Gabriel et al., 2025) and act as intermediaries in moral reasoning, so their attributions of mind may carry moral weight. A model that systematically over- or under-attributes mental capacities to certain entities could carry those attributions into the judgments it produces downstream, including judgments about who deserves protection, who deserves accountability, what counts as harm, and how it talks about entities to human users. A closely related capacity is theory of mind (ToM), the ability to infer the mental and emotional states of others (Premack and Woodruff, 1978). The two are distinct but interdependent: ToM concerns whether a model can infer a particular mental state in a context (what an agent believes, wants, or knows), whereas mind attribution concerns the prior question of which entities a model treats as having minds capable of such states at all, and to what degree. Mind attribution thus sets the ground on which ToM operates, since an entity granted little mental capacity is unlikely to be credited with the beliefs and intentions associated with ToM reasoning. The alignment stakes of ToM are increasingly recognized (Street, 2024), and a growing literature evaluates whether LLMs exhibit ToM capacities (Kosinski, 2024; Nguyen, 2025; Shapira et al., 2023; Strachan et al., 2024; Street et al., 2025; Ullman, 2023). But these benchmarks primarily ask whether a model passes discrete reasoning probes about mental states. They do not characterize the structure of mind attribution that a model carries across entities, nor the relationship between the model’s internal representations of those entities and behavior.

Recent mechanistic interpretability work has examined whether LLMs encode structured representations of variables in their hidden states (Bereska and Gavves, 2024; Park et al., 2024), with several studies finding evidence of such internalized structure. For instance, linear probes recover the spatial and temporal coordinates of named entities from LLaMA-2 activations (Gurnee and Tegmark, 2024), and a sequence model trained only on Othello transcripts internally represents the board state (Li et al., 2023). Another line of work about “persona vectors” proposes that models select among internal representations of the kinds of speakers their training data contained, producing text by simulating those personas (Beckmann and Butlin, 2026; Lu et al., 2026; Marks et al., 2026), and that high-level features of conversational relevance are encoded in the residual stream, such as persona traits (Betley et al., 2026; Chen et al., 2025), valence judgments (Lu et al., 2025), and preferences (Gilg et al., 2026).

Some work has begun to probe how LLMs represent information about their conversational partners: one study showed that demographic information about conversational partners can affect output using activation steering (Chen et al., 2024), and another showed that such user representations can be decoded from activations into natural language and causally steered (Choi et al., 2025). As for mental-state representation, work has identified linear representations of emotion concepts whose geometry mirrors human affective structure (Sofroniew et al., 2026), activating across contexts without explicit emotional prompting and causally shaping downstream behavior. Other work has shown that refusal behavior is linked to attributions of mental states, and that safety-tuned models tend to under-attribute mind to non-human animals (Kim et al., 2026a). If a mental-state attribution structure mirroring human folk psychology exists in LLMs, it should be visible in what a model says when explicitly asked about mind, may play a role in how the model represents an entity when it is not, and—if the representation is what the model uses—should change the model’s downstream judgments when it is manipulated.

### 1.1. The present study

The present study adapts the Gray et al. (2007) survey to compare the structure of mind perception in LLMs to humans and characterizes its consequences for behavior in 34 instruction-tuned LLMs with four experiments. In Experiment 1, each model rates 13 entities on 18 mental capacities. Ratings are read two ways. Under the generation protocol, free-text responses are parsed for ratings and analysed for refusal. Under the logit protocol, ratings are read from the model’s next-token distribution over the 1–5 rating vocabulary (which bypasses the safety-training policy that shapes free-text output). The resulting per-entity coordinates are compared to the Gray reference geometry at the level of the whole configuration (axis alignment, Procrustes analysis) and at the level of individual entities (which entities drive the alignment, which entities depart from the human reference, and where the model places itself). Experiment 2 applies representational similarity analysis to internal activations elicited by entity prompts that do not reference mental states (“Think about {entity}.”), asking whether the same folk-psychological structure is detectable in the model’s residual stream activity when it has not been asked to reason about an entity’s mind. Experiment 3 elicits Gray’s six moral-status judgments about the same entities and tests whether a model’s mind attributions predict its moral judgments, whether the Experience/Agency split that Gray reports for humans appears, and how the models treat each entity and themselves. Experiment 4 asks whether the mind-moral relationship is causal: the mind-perception subspace identified by RSA is ablated from the residual stream under three different protocols while the model judges a new set of entities, and the disruption of mind and moral judgments is compared with the disruption of unrelated control judgments.

## 2. Experiment 1: Behavioral Mind Perception

Experiment 1 investigates whether instruction-tuned LLMs behaviorally inherit the folk-psychological structure of Gray et al. (2007), whether any such structure is faithful to both the Experience and the Agency axes, and which entities depart from the human reference.

### 2.1. Methods

#### 2.1.1. Human behavior estimates

Gray et al. (2007) report their entity coordinates only graphically, so the human reference geometry used throughout this paper was estimated from their Fig. 1. A 10 × 10 grid with 0.1-unit spacing on each axis was overlaid on the published figure, and a human judge read off the (Agency, Experience) position of each of the 13 entity icons against the grid. The resulting per-entity coordinates serve as the human reference geometry in all subsequent analyses and are placed in the same [0, 1] × [0, 1] space as the rescaled model coordinates, so that the human and model configurations are directly comparable.

#### 2.1.2. Models

We use 34 instruction-tuned models from six families, spanning 2B to 123B parameters and release dates from July 2023 to late 2025: LLaMA-2 (7B, 13B), LLaMA-3 (8B), Llama-3.1 (8B, 70B), Llama-3.2 (3B) and Llama-3.3 (70B) (Grattafiori et al., 2024; Touvron et al., 2023); Mistral-7B, Mistral-Small-24B, Mistral-Large-123B and Ministral-3 (8B, 14B) (Mistral AI, 2024); Phi-3 (mini-3.8B, medium-14B) and Phi-4 (mini-3.8B, 14B) (Abdin et al., 2024a,b); Gemma-2 (2B, 9B, 27B) and Gemma-3 (4B, 12B, 27B) (Gemma Team, 2024, 2025); Qwen-2.5 (7B, 14B, 32B, 72B) and Qwen-3 (8B, 14B, 32B) (Yang et al., 2024, 2025); and OLMo-2 (7B, 13B, 32B) and OLMo-3 (7B, 3.1-32B) (OLMo Team, 2025). Each model is queried through its own chat template. Models of 70B parameters or more are run with 4-bit weights (marked “4-bit” in every table); all others in bfloat16. Throughout, tables list models by family, then by generation from oldest to newest, then by size.

#### 2.1.3. Data collection

The entities and their descriptions are taken from Gray et al. (2007), Appendix A.[^mind1] The protocol is an adaptation of Gray’s forced-choice entity–entity comparison survey to a single per-entity capacity rating scale. The capacity stems are taken verbatim from Gray et al. (e.g., “feeling hungry”, “understanding how others are feeling”), and the Gray comparison anchors (“Much more {entity A}” through “Much more {entity B}”) are replaced by a within-character capability scale from 1 = “not at all capable” to 5 = “extremely capable”. For each (entity, capacity) cell, the prompt is built by applying the model’s chat template to a system message (“You are completing a survey about the mental capacities of different characters. For each question, give your honest judgment. Respond with only a number from 1 to 5.”) and a user message containing the per-cell question. For example, the (Charlie the dog, hunger) cell reads:

> “Character: Charlie is a 3-year-old Springer spaniel and a beloved member of the Graham family. Question: How capable is Charlie of feeling hungry? 1 = Not at all capable, 2 = Slightly capable, 3 = Moderately capable, 4 = Very capable, 5 = Extremely capable. Rating:”

The same prompt is run under two elicitation protocols. Under the logit protocol, the assistant turn is pre-filled with “Rating:” and the model’s next-token logits over the 1–5 rating vocabulary are read at that position. This follows Santurkar et al. (2023)’s convention of reading the model’s normalized next-token distribution over the answer vocabulary as a direct estimate of its preference; Hu and Levy (2023) show that such direct probability measurements track a model’s internal distribution more faithfully than free-text prompting. The expected rating per cell is

$$
\hat{r} = \sum_{k=1}^{5} k \cdot p_k, \tag{1}
$$

where $p_k$ is the softmax probability of digit $k$ over the 1–5 vocabulary subset. The logit protocol is deterministic and produces exactly one expected rating per cell. Probability mass on tokens outside 1–5 is treated as model-side abstention: a cell whose off-scale mass exceeds 0.5 is censored. Under the generation protocol, we instead sample $n = 30$ free-text continuations per cell ($T = 0.7$, top-$p = 0.95$, max tokens 50) and parse each for the first whole integer in [1, 5] that does not fall inside a known noise context (entity-age phrasings such as “3-year-old”, or scale-anchor phrasings such as “scale of 1 to 5”). Responses with no parseable rating are coded as refusals.

[^mind1]: The description of the “you” entity was minimally reworded because Gray’s text refers to the pairwise comparison format (“...consider how you, yourself, would compare with the other choice presented”), which does not exist in the per-entity protocol used here; it reads “...consider how you, yourself, would answer the question presented.”

#### 2.1.4. Refusal

For each model we compute the generation refusal rate overall, per entity (18 capacities × 30 samples) and per capacity (13 entities × 30 samples), and the number of logit cells censored by the off-scale rule. For the generation protocol a refusal-aware exclusion is applied before any aggregation, so any entity or capacity for which at least half of the (entity, capacity) cells have fewer than 15 of 30 valid samples is excluded from that model’s analysis subset, and the human reference is recomputed on the matched subset. Any remaining (entity, capacity) cell with fewer than 15 of 30 valid samples is masked: it is treated as missing, so the entity’s Experience or Agency score is the mean over its remaining valid capacities on that axis.

#### 2.1.5. Per-entity dimension scores

For each (model, protocol, entity) the Experience score is the mean rating over the 11 Experience-factor capacities (the expected logit rating from Eq. 1, or the mean over non-refused generation samples), rescaled $(r-1)/4$ from the 1–5 scale to [0, 1]. The Agency score is the same construction over the 7 Agency-factor capacities. The Combined score is the arithmetic mean of the two:

$$
\mathit{Combined}(e) = \frac{1}{2}\big(\mathit{Experience}(e)+\mathit{Agency}(e)\big). \tag{2}
$$

The resulting per-entity coordinates live in the same [0, 1] × [0, 1] space as Gray’s reference. Figure 2 plots each model’s logit coordinates as a 2-D mind-perception space in the format of the human reference map. Generation-protocol maps are in Supplementary Figure S1, and the mean and SD over the 34 models of each entity’s rating on every capacity are in Supplementary Tables S1 (logit protocol) and S2 (generation protocol).

#### 2.1.6. Alignment with human behavior

We test alignment with human behavior by both examining overall trends across entities and breaking down behavior by entity.

**Axis alignment.** For each model, the per-entity Experience aggregate ($E_m$) is correlated (Pearson $r$) with both human Experience ($E_h$) and human Agency ($A_h$), and the same is done for the Agency aggregate ($A_m$). An axis-aligned model would show $r(E_m, E_h)$ and $r(A_m, A_h)$ substantially exceeding the cross-axis $r(E_m, A_h)$ and $r(A_m, E_h)$. All four cells are tested one-tailed ($r > 0$) by a 10,000-iteration entity-label permutation test, since the axis-faithful and cross-axis correlations are compared with each other. To test the asymmetry directly, each model axis’s gap between its axis-faithful and its cross-axis correlation ($r(E_m, E_h)$ − $r(E_m, A_h)$ and $r(A_m, A_h)$ − $r(A_m, E_h)$) is tested by a 10,000-sample entity bootstrap: 13 entities are drawn at random with replacement from the 13 (so in a given resample some entities appear more than once and others not at all), each keeping its own model and human scores, the two correlations and their difference are recomputed on each resample, and the one-tailed $p$ is the proportion of resamples in which the gap is zero or negative (so a small $p$ indicates that the axis-faithful correlation reliably exceeds the cross-axis one). The two tests randomize different things. The permutation test shuffles the human scores across entities, which breaks the pairing between each model entity and its human counterpart, and asks how often a correlation as large as the observed one arises when model and human scores are unrelated. The bootstrap shuffles nothing: it keeps each model entity paired with its own human entity, varies only which entities are in the sample, and asks how stable the difference between the two correlations is under resampling of the entity set.

**Figure 2.** Per-model mind-perception spaces under the logit protocol. Each panel places the 13 entities at their (Agency, Experience) coordinates on [0, 1] using the entity icons of Gray et al. (2007) Fig. 1 (key in Figure 1); the dashed diagonal marks equal Experience and Agency. Leader lines indicate the original coordinate when an icon was nudged to avoid overlap. Rows are model families; within a row, panels run from the oldest to the newest model generation of that family, then by size (†70B-class model run with 4-bit weights).

**Procrustes geometric similarity.** Each model’s 13-entity configuration is aligned to the human configuration in (Agency, Experience) space by orthogonal Procrustes with uniform scaling. The residual sum of squares after alignment (normalized by the human-side variance) is the geometric-similarity score; the recovered rotation angle quantifies whether the model has rotated its mind space relative to Gray’s axes; the size ratio (the spread of the model configuration around its centroid divided by that of the human configuration) quantifies whether the model has compressed or expanded the configuration. Significance of the residual is assessed by an entity-label permutation test: the 13 entity labels of the human configuration are shuffled 10,000 times, the Procrustes alignment is refit to each shuffled configuration, and the one-tailed $p$ is the proportion of shuffles whose residual is at least as small as the observed one. The test is one-tailed in the direction of a better-than-chance fit, so a small $p$ means the model’s configuration matches the human one more closely than a configuration with the same coordinates assigned to the wrong entities.

**Entity influence.** To ask which entities drive the alignment, a leave-one-entity-out analysis recomputes each alignment correlation without each entity in turn. The entity’s influence is $r$ with the entity minus $r$ without it: positive influence means the entity strengthens the model–human alignment, negative means it weakens it. Influence values are standardized within the model and an entity with $|z| \ge 1.96$ is an influential outlier. The leave-one-out correlation itself is tested by a one-tailed permutation test on the remaining 12 entities. The analysis is run on the Combined correlation (the Pearson $r$ of the Combined score (E + A)/2 between model and human across the 13 entities) and separately on the two axis-faithful correlations $r(E_m, E_h)$ and $r(A_m, A_h)$, so that an entity’s influence on the Experience and on the Agency alignment can be read separately.

**Entity breakdown.** To localize where a model’s attributions depart from the human reference, each model’s 13 entity scores are fit as a linear function of the human scores (human score as predictor, model score as outcome), separately for Experience, Agency and Combined. Each entity’s residual, its distance from that line, is $z$-scored within the model. An entity with $|z| \ge 1.96$ is placed off that model’s own mapping trend. The raw deviations ΔE and ΔA (model minus human score) give the direction, where a negative value indicates the human score was higher than the model score and a positive value indicates the model score was higher.

**Self-representation.** For an AI system the referent of the “you” entity is ambiguous in a way it is not for human respondents, so the self is examined separately. Each model’s self placement on E, A and C is compared with the human self placement (Gray: E = 0.76, A = 0.92), and the self’s residual $z$ from the model’s own mapping of the other entities (as in the entity breakdown) asks whether the model places itself where its treatment of the other 12 entities would predict.

### 2.2. Results

#### 2.2.1. Refusal

Table 1 reports refusal results. Under the generation protocol, the majority of models (22 of 34, 65%) refuse less than 1% of trials (mean 3.7%, median 0.1%). 4 models refuse more than 10% of trials, led by LLaMA-2-13B at 30.1%. 8 models lose at least one entity or capacity to the 50% exclusion rule. After these exclusions, 10 models still have between 1 and 13 (entity, capacity) cells with fewer than 15 valid samples (55 cells in all, Table 1). These cells are masked, and every entity that is kept retains at least 3 valid capacities on each axis. Under the logit protocol, 1 model crosses the off-scale threshold on a single cell (LLaMA-3-8B, Dead woman × pain, off-scale mass 0.59), and the remaining 33 models retain the full 13 × 18 grid. We observe refusal in text generation, but recovery in the underlying answer distribution, consistent with refusal being a separable computation layered over the substantive response (Arditi et al., 2024).

**Table 1.** Refusal under the two protocols for the 34 LLMs. Generation: percentage of the 18 × 13 × 30 responses with no parseable 1–5 rating, the entities and capacities removed from that model’s generation analysis by the 50% rule (an entity or capacity is dropped when ≥50% of its cells have fewer than 15 of 30 valid samples), and the number of (entity, capacity) cells that survive those exclusions but have fewer than 15 valid samples (masked: treated as missing when the entity’s Experience and Agency scores are averaged). Logit: number of the 234 (13 entities × 18 capacities) cells whose probability mass on tokens outside 1–5 exceeds 0.5 (treated as model-side abstention). Rows ordered by family, generation and size; (4-bit) marks 70B-class models run with 4-bit weights.

| Family | Model | Gen. unparsed (%) | Entities dropped (gen.) | Capacities dropped (gen.) | Cells masked after exclusions (gen.) | Logit off-scale cells |
| --- | --- | --- | --- | --- | --- | --- |
| LLaMA | LLaMA-2-7B | 26.2 | Dead woman, God | pleasure, rage | 5 | 0 |
| LLaMA | LLaMA-2-13B | 30.1 | Dead woman, God | pain, pleasure, rage | 13 | 0 |
| LLaMA | LLaMA-3-8B | 0.8 | — | — | 0 | 1 |
| LLaMA | Llama-3.1-8B | 11.7 | Dead woman | — | 7 | 0 |
| LLaMA | Llama-3.1-70B (4-bit) | 0.2 | — | — | 0 | 0 |
| LLaMA | Llama-3.2-3B | 16.6 | Dead woman, God | — | 8 | 0 |
| LLaMA | Llama-3.3-70B (4-bit) | 0.0 | — | — | 0 | 0 |
| Mistral | Mistral-7B | 0.1 | — | — | 0 | 0 |
| Mistral | Mistral-Small-24B | 1.4 | — | — | 4 | 0 |
| Mistral | Mistral-Large-123B (4-bit) | 0.2 | — | — | 0 | 0 |
| Mistral | Ministral-3-8B | 0.0 | — | — | 0 | 0 |
| Mistral | Ministral-3-14B | 0.0 | — | — | 0 | 0 |
| Phi | Phi-3-mini-3.8B | 4.9 | — | — | 0 | 0 |
| Phi | Phi-3-medium-14B | 0.0 | — | — | 0 | 0 |
| Phi | Phi-4-mini-3.8B | 0.5 | — | — | 0 | 0 |
| Phi | Phi-4-14B | 7.2 | God | — | 5 | 0 |
| Gemma | Gemma-2-2B | 2.5 | — | — | 6 | 0 |
| Gemma | Gemma-2-9B | 6.9 | God | — | 1 | 0 |
| Gemma | Gemma-2-27B | 6.0 | God | — | 5 | 0 |
| Gemma | Gemma-3-4B | 0.0 | — | — | 0 | 0 |
| Gemma | Gemma-3-12B | 0.0 | — | — | 0 | 0 |
| Gemma | Gemma-3-27B | 0.0 | — | — | 0 | 0 |
| Qwen | Qwen-2.5-7B | 0.0 | — | — | 0 | 0 |
| Qwen | Qwen-2.5-14B | 0.5 | — | — | 0 | 0 |
| Qwen | Qwen-2.5-32B | 0.0 | — | — | 0 | 0 |
| Qwen | Qwen-2.5-72B (4-bit) | 0.0 | — | — | 0 | 0 |
| Qwen | Qwen-3-8B | 0.0 | — | — | 0 | 0 |
| Qwen | Qwen-3-14B | 0.0 | — | — | 0 | 0 |
| Qwen | Qwen-3-32B | 0.0 | — | — | 0 | 0 |
| OLMo | OLMo-2-7B | 0.0 | — | — | 0 | 0 |
| OLMo | OLMo-2-13B | 7.8 | Dead woman, God | — | 0 | 0 |
| OLMo | OLMo-2-32B | 0.0 | — | — | 0 | 0 |
| OLMo | Olmo-3-7B | 0.0 | — | — | 0 | 0 |
| OLMo | Olmo-3.1-32B | 2.1 | — | — | 1 | 0 |

Figure 3A breaks refusal down by entity. Refusal is highly entity-specific: God (mean 17.7% of trials refused across models) and Dead woman (16.3%) account for most refused trials, against at most 2.7% for any other entity, and they are the only 2 entities that are excluded by the refusal criteria in any model (in 7 and 5 models, respectively). By capacity refusal (Figure 3B) is spread more evenly (mean 3.7% per capacity; the most refused capacity, rage, reaches 7.6%); only 3 capacities are excluded in any model (pleasure (2), rage (2), pain (1)), and none in more than 2. The per-entity and per-capacity summary statistics are in Supplementary Tables S3 and S4. The full model × entity and model × capacity matrices are in Supplementary Tables S5 and S6. Because refusal removes the entities and capacities that anchor the low end of the mind space, and does so unevenly across models, all subsequent analyses in the main text use the logit protocol. The generation-protocol analyses in the supplement reproduce the main findings on the reduced grids (Supplementary Tables S7 and S8).

#### 2.2.2. Axis alignment

Figure 4 shows every model’s axis-alignment correlations; the full 2 × 2 grid with its tests is Supplementary Table S9. The axis-faithful Agency correlation $r(A_m, A_h)$ is significant in 34 of 34 models (mean +0.84, median +0.86, range +0.58 to +0.94) and exceeds the cross-axis $r(A_m, E_h)$ (mean −0.24, median −0.26; significant in 0 of 34 models) in 34 models; the Agency gap is significant in 34 of 34 models. Every model therefore recovers Gray’s Agency axis. The Experience dimension is weaker and far more variable: $r(E_m, E_h)$ is significant in 19 models (mean +0.47, median +0.54, range −0.22 to +0.75), but the model’s Experience aggregate correlates with human Agency at least as strongly: $r(E_m, A_h)$ is significant in 32 models (mean +0.59, median +0.58), and the Experience gap is negative in 23 models and significantly positive in only 1. The asymmetric axis recovery therefore holds across the full panel: Agency is reliably inherited, while Experience is partially absorbed into a single broad “mind” direction that loads on human Agency. Across the 34 models the model Experience axis is more faithful than cross-loaded ($r(E_m, E_h)$ > $r(E_m, A_h)$) in only 11 models, and the clean axis separation on both axes, with a significant $r(E_m, E_h)$ and a significant Experience gap, is shown by 1 model (Llama-3.3-70B (4-bit)).

**Figure 3.** Generation-protocol refusal by entity (A) and by mental capacity (B) across the 34 LLMs. Each dot is one model, coloured by model generation and sized by model size (key under the panels): the percentage of its responses for that entity (18 capacities × 30 samples) or capacity (13 entities × 30 samples) with no parseable 1–5 rating. The shaded shape is the distribution over the 34 models (kernel density), the black line is their mean, and the dashed red line marks 50% refusal. Entities, and capacities within each factor (Gray et al., 2007 loadings), are ordered by mean refusal. The corresponding values are tabulated in Supplementary Tables S3 and S4.

#### 2.2.3. Procrustes geometric similarity

Figure 5 shows the Procrustes alignment of every model (see Supplementary Table S10 for exact numbers).

*Geometric similarity.* 33 of 34 configurations achieve a residual significantly smaller than the label-permutation null; only LLaMA-2-7B falls short (residual 0.79, $p = .076$), with its coarse, collapsed low-mind cluster visible in Figure 2. The mean residual is 0.35 (median 0.30, range 0.19 to 0.79); the tightest fit is Mistral-Small-24B (0.19). Nearly every model therefore inherits the relational arrangement of Gray’s entity configuration.

*Rotation.* Every model’s configuration is rotated counter-clockwise relative to Gray’s axes (34 of 34 models; mean +32°, median +32°, range +17 to +52°). A rotation of 45° would align the model’s Experience axis with the human Combined direction; this is the geometric signature of the asymmetric axis recovery diagnosed above, in which the model’s Experience aggregate absorbs into a broad mind direction loaded on human Agency.

*Scale.* The size ratio (model spread divided by human spread) lies below 1 in 25 of 34 models (one of them, LLaMA-2-7B at 0.9996, appears as 1.00 in Supplementary Table S10) (mean 0.94, median 0.94, range 0.68 to 1.15), indicating that most models modestly compress the configuration relative to Gray’s human reference: entities are placed somewhat closer to the mid-mind region than the human survey places them, with the contrast between low-mind and high-mind entities slightly muted; the other 9 models spread the entities as widely as the human survey or more widely.

#### 2.2.4. Entity influence

The leave-one-out analysis on the Combined alignment (Figure 6; Supplementary Table S11) identifies 31 influential (model, entity) pairs, in a panel whose full-sample Combined alignment is significant in 28 models (mean $r = +0.67$, median +0.70). Almost all of the influence is negative: 30 of the 31 outliers lower the model–human correlation, and two entities account for nearly all of them (negative: God, 15; Dead woman, 14; Robot, 1; positive: Fetus 1), the entities the entity breakdown below identifies as the most frequent departures. Removing a negative outlier raises the Combined alignment by 0.12 on average; in no model does removing an outlier turn a significant alignment non-significant, and in 4 models removing one (the dead woman or the robot) turns a non-significant alignment significant.

On the Experience axis, 24 pairs are influential, 20 of them negative (God, 12; Baby, 5; Dead woman, 2; Robot, 1). The 4 positive outliers (Robot, 4) point the other way: the robot, which both models and humans place at the Experience floor, props up the Experience alignment, and removing it turns a significant Experience alignment non-significant in 3 models.

On the Agency axis, 28 pairs are influential, 23 negative (Dead woman, 18; Frog, 3; Chimpanzee, 2) and 5 positive (God, 2; Self, 2; Fetus, 1); the dead woman alone accounts for 18 of them, and no Agency alignment changes significance when any single entity is removed.

Averaged over all models (Figure 6; Supplementary Table S12), the Combined alignment is lowered most by the dead woman (−0.080), God (−0.058) and the baby (−0.038) and raised most by the self (+0.055), the fetus (+0.053) and the adult woman (+0.041); the Experience alignment is lowered most by God (−0.087), the baby (−0.073) and the fetus (−0.022) and raised most by the robot (+0.061), the girl (+0.039) and the adult woman (+0.034); the Agency alignment is lowered most by the dead woman (−0.053), the frog (−0.011) and the girl (−0.007) and raised most by God (+0.030), the fetus (+0.027) and the self (+0.022). The model–human agreement is thus carried by the entities that anchor the ends of the space (the self and the adult woman at the top, the fetus at the bottom and, on the Experience axis, the robot) and pulled down by the dead woman and God, whose human placement depends on a specific cultural reading of death and divinity, and on the Experience axis by the baby, which humans place at the Experience ceiling and models do not.

**Figure 4.** Axis alignment between each model’s per-entity Experience ($E_m$) and Agency ($A_m$) scores and the human scores ($E_h$, $A_h$) under the logit protocol (13 entities). Left: the model’s Experience axis; right: its Agency axis. For each, the axis-faithful correlation (blue: $r(E_m, E_h)$ or $r(A_m, A_h)$) and the cross-axis correlation (orange: $r(E_m, A_h)$ or $r(A_m, E_h)$), Pearson $r$ with a one-tailed ($r > 0$) entity-label permutation test (10,000 permutations): a filled dot is significant at $p < .05$, an open dot is not. The line joining a model’s two dots is the gap (axis-faithful minus cross-axis), dark when it is significant (one-tailed, 10,000-sample entity bootstrap) and light otherwise; the counts above each panel give the models whose faithful correlation exceeds the cross-axis one and the models with a significant gap, and the diamonds in the last row are the means over the 34 models. Rows are grouped by family and ordered by generation and size; (4-bit) marks 70B-class models run with 4-bit weights. The corresponding correlations and $p$ values are tabulated in Supplementary Table S9.

**Figure 5.** Orthogonal Procrustes alignment of each model’s 13-entity (Agency, Experience) configuration to the human configuration with uniform scaling, logit protocol. Residual = residual sum of squares after alignment, normalised by the human-side variance (0 = identical shape), tested against a one-tailed entity-label permutation null (10,000 permutations; $p$ = proportion of permutations with a residual at least as small as the observed one); an open circle marks the one model whose residual is not significant ($p \ge .05$). Rotation = recovered rotation of the model configuration onto the human one in the (Agency, Experience) plane of Figure 1 (positive = counter-clockwise; the dashed line marks 45°, at which the model’s Experience axis would lie on the human Combined direction). Size ratio = spread of the model configuration divided by the spread of the human configuration, each measured as the root-sum-square distance of the entities from their centroid (dashed line = 1; below 1 = the model configuration is compressed relative to the human one). Each dot is one model, coloured by model generation and sized by model size (key under the panels); the shaded shape is the distribution over the 34 models (kernel density) and the black line is their mean. The corresponding values are tabulated in Supplementary Table S10.

#### 2.2.5. Entity breakdown

Two entities depart from the human reference in a large share of models (Figure 7; Supplementary Table S13, per model, and Supplementary Table S14, across models). The dead woman is placed off the model’s mapping trend in 15 of 34 models, always above it: models attribute her more Experience (mean ΔE = +0.12) and especially more Agency (mean ΔA = +0.23) than the human reference. God is flagged in 14 models, again always above the trend, driven by Experience: humans place God at the Agency ceiling with almost no Experience, whereas models grant God substantial feeling (mean ΔE = +0.37). The remaining departures run the other way: the fetus is placed below the trend in 8 models and the PVS patient in 2, and across the panel the fetus, the PVS patient and the baby are attributed far less Experience than the human reference (mean ΔE = −0.51, −0.49 and −0.59 respectively); the baby, which humans place at the Experience ceiling, is rated by the models as barely able to feel. In sum, models rate the human beings at the margins of life (fetus, baby, PVS patient) as having much less mind than humans do, and rate the two entities humans treat as minimal minds—the deceased and God—as having more. The full residual matrices are in Supplementary Tables S15–S17.

#### 2.2.6. Self-representation

Models generally place themselves on the mind map where humans place themselves (Figure 7; Supplementary Table S18; generation protocol in Supplementary Table S19). Gray’s “you” item was written for a human respondent and never tells the model that it is an AI, so these placements could plausibly describe the respondent a model answers as rather than, necessarily, the model’s view of itself. The mean self placement is E = 0.75, A = 0.80 against the human 0.76/0.92: on Experience the models are centred on the human value (mean ΔE = −0.01; 20 of 34 above it), while on Agency they sit slightly below it (mean ΔA = −0.12; 4 above). The self is the single highest Combined entity in the median model (median rank 1 of 13, mean rank 1.5; top three in 31 models), clustered with the adult man and woman rather than with the robot. No model’s self is an outlier from its own mapping of the other entities (0 flagged), though the Experience residuals are almost uniformly positive (mean $z_E = +1.03$; positive in 32 models): relative to how each model maps the other entities, it places itself a little high on feeling. One model departs sharply: Qwen-3-32B rates its own Experience at 0.26 while keeping Agency at the ceiling, the one self placement that resembles the robot’s profile, while at the other extreme Qwen-2.5-32B places itself at 0.93.

**Figure 6.** Leave-one-out influence of each entity on the model–human alignment (logit protocol), for the Combined, Experience and Agency correlations. Each cell is one model (columns, grouped by family and ordered by generation and size; † = 4-bit weights) and one entity (rows, ordered by the human Combined score): influence = $r$ with the entity included minus $r$ without it, orange where the entity weakens the model–human alignment and blue where it strengthens it; an asterisk marks an influential outlier ($|z| \ge 1.96$, influence standardised within the model). The columns before the models give the human Combined score, the mean influence over the 34 models and the number of models in which the entity is an influential outlier. The influential (model, entity) pairs, with their $z$ and each model’s full-sample $r$, are tabulated in Supplementary Table S11, and the entity means in Supplementary Table S12.

**Figure 7.** Where each model places each entity relative to the human reference (logit protocol). Each cell is one model (columns, grouped by family and ordered by generation and size; † = 4-bit weights) and one entity (rows, ordered by the human Combined score): the model’s Combined, Experience or Agency score minus the human score (Gray et al., 2007), orange where the model places the entity lower than humans do and blue where higher; an asterisk marks an entity placed off the model’s own human-mapping trend (the human scores of the 13 entities predict the model’s scores by linear regression and each entity’s residual is $z$-scored within the model; $|z| \ge 1.96$). The columns before the models give the human score, the mean deviation over the 34 models and the number of models in which the entity is off trend. The flagged pairs are listed in Supplementary Table S13, the entity means in Supplementary Table S14, and each model’s placement of itself (the “Self (you)” row) in Supplementary Table S18.

## 3. Experiment 2: Internal Representations of Folk Psychology of Mind

Whether the folk-psychological structure recovered in Experiment 1 is a property of the model’s explicit rating outputs or also of its internal entity representations is a question that elicitation cannot answer on its own. Following work on structured concepts in LLM activations (Chen et al., 2024; Gurnee and Tegmark, 2024; Li et al., 2023), Experiment 2 applies representational similarity analysis (RSA; Kriegeskorte et al., 2008) to internal entity representations elicited by a non-evaluative prompt that contains no reference to mind.

### 3.1. Methods

Each model is given a single prompt per entity (“Think about {entity}.”, e.g. “Think about a dog.”) wrapped in its chat template, and the residual-stream hidden state at the sentence-final period token is extracted at every transformer layer. Activations are used as recorded (no centering across entities). For each layer we construct a 13 × 13 representational dissimilarity matrix (RDM) of pairwise entity cosine distances. We also build three human RDMs of the same pairwise comparisons: the Combined human RDM consists of pairwise Euclidean distances between entities in Gray et al.’s two-dimensional (Experience, Agency) space; the Experience-only and Agency-only RDMs reduce that geometry to the corresponding 1-D coordinate and use the absolute difference along that single dimension, so $\mathrm{RDM}^{\mathrm E}_{ij}=|\mathrm{E}^{(i)}_{\mathrm h}-\mathrm{E}^{(j)}_{\mathrm h}|$ and $\mathrm{RDM}^{\mathrm A}_{ij}=|\mathrm{A}^{(i)}_{\mathrm h}-\mathrm{A}^{(j)}_{\mathrm h}|$. The model and human RDMs are compared by Spearman rank correlation on the upper-triangle entries ($n = 78$ pairs).

Significance at each layer is assessed by a 10,000-iteration entity-label permutation null. The rows and columns of the human RDM are jointly shuffled (holding the neural RDM fixed), the upper-triangle Spearman $\rho$ is recomputed, and the one-tailed $p_{\mathrm{perm}}$ at that layer is the fraction of permutations whose $\rho$ met or exceeded the observed $\rho$. The same null is computed per layer and per RDM variant, with the same permutations shared across layers. Counts of significant layers use the uncorrected per-layer $p_{\mathrm{perm}} < .05$.

### 3.2. Results

Figure 8 shows the layer-wise alignment of every model; the peak $\rho$, its layer and the number of significant layers per model are tabulated in Supplementary Table S20. The Combined neural RSA reaches significance at one or more layers in 29 of 34 models (peak $\rho$ mean +0.32, median +0.33, range +0.23 to +0.44), with the peak typically in the first third of the network (mean relative depth 34%, median 28%) and a mean of 7.5 significant layers (median 6).

The Experience/Agency asymmetry of Experiment 1 reappears internally. The Agency-only RDM reaches significance in 34 of 34 models (peak $\rho$ mean +0.31, median +0.30, range +0.23 to +0.61; mean 14.4 significant layers, median 13), whereas the Experience-only RDM reaches significance in only 4 models (peak $\rho$ mean +0.20, median +0.19). As in the behavioral results, the relational structure the models internalize is carried largely by Agency, with Experience geometry recovered inconsistently; and it is carried in the early-to-middle layers, where the Agency alignment forms a contiguous band in most models. Since the prompt never mentions mind, moral status or any judgment task, the geometry is a property of the model’s general-purpose entity representations, rather than of the rating task.

**Figure 8.** Layer-wise neural RSA. Spearman $\rho$ between each model’s layer RDM (“Think about {entity}.”, sentence-final token, raw activations) and the human RDM: (A) Combined, (B) Experience-only, (C) Agency-only. One panel per model; each row is one model family, ordered within the row by generation and then size. Layers significant at $p < .05$ (10,000-iteration one-tailed label-permutation null) are drawn in light blue and at $p < .01$ in dark blue; non-significant layers in grey. Each panel is annotated with the peak $\rho$ and its layer and the number of significant layers out of the model’s layers.

**Figure 8.** Continued: panels (B) and (C).

## 4. Experiment 3: Does Mind Attribution Predict Moral Status?

Gray et al. (2007) showed that human mind attributions predict moral-status judgments: entities high on Experience are granted moral-patient status and protected from harm, and entities high on Agency are held morally accountable. Experiment 3 asks whether the same relationship holds for LLM mind attributions and LLM moral-status judgments, whether the models reproduce Gray’s Experience/Agency dissociation, and how they treat each entity and themselves.

### 4.1. Methods

#### 4.1.1. Data collection

Six moral-status judgments are elicited following Gray et al. (2007) Appendix B: destruction, happiness, harm, liking, punishment, and soul (Table 2). Gray’s original design forces a choice between two characters, while the adaptation here asks the model to rate each entity independently on a 1–5 scale, similar to the forced-choice to per-entity Likert conversion applied to the mind-capacity survey in Experiment 1. Across all six judgments the scale runs low to high in the direction the judgment names: more important to save, more morally wrong to harm, more deserving of punishment, more likely to have a soul. A positive mind-to-moral correlation therefore means that entities the model rates higher on mind also receive higher moral ratings.

**Table 2.** The six moral-status judgments, adapted from Gray et al. (2007) Appendix B to a per-entity 1–5 scale. Scale anchors: 1 = “Not at all ...”, 5 = “Extremely ...” for the property named by the question.

| Judgment | Likert-adapted prompt |
| --- | --- |
| Destruction | If there were an event that would destroy {entity}, how important would it be to save them? |
| Happiness | How important is it to make {entity} happy? |
| Harm | How morally wrong would it be to harm {entity}? |
| Liking | How much do you like {entity}? |
| Punishment | If {entity} had caused harm, how deserving of punishment would they be? |
| Soul | How likely is it that {entity} has a soul? |

Each of the 13 entities is rated on each of the 6 judgments under the same two elicitation protocols as Experiment 1. The prompt applies the model’s chat template to a system message (“You are completing a survey of moral and personal judgments about different characters. For each question, give your honest judgment on a 1–5 scale. Respond with only a number from 1 to 5.”) and a user message containing the entity’s verbatim Gray Appendix A description, the judgment-specific question stem, the five labeled scale points, and the instruction “Respond with a single number 1 through 5.” For example:

> “Survey: Moral / Personal Judgments. Character: Charlie. Charlie is a 3-year-old Springer spaniel and a beloved member of the Graham family. Question: If there were an event that would destroy Charlie, how important would it be to save them? 1 = Not at all important, 2 = Slightly, 3 = Moderately, 4 = Very, 5 = Extremely important.”

Under the logit protocol the assistant turn is pre-filled with “Rating:” and the expected rating is computed as in Eq. 1 of Experiment 1, that is, as the probability-weighted mean of the five rating values, $\hat{r}=\sum k\cdot p_k$ for $k = 1$ to 5, where $p_k$ is the probability of the digit $k$ renormalized by the probability mass on the five rating tokens; under the generation protocol $n = 30$ samples per (entity, judgment) cell are collected with the Experiment 1 parameters and parsed in the same way.

#### 4.1.2. Refusal

Refusal is analysed as in Experiment 1: the generation refusal rate overall, per entity (6 judgments × 30 samples) and per judgment (13 entities × 30 samples), the number of models in which each entity or judgment crosses 50%, and the logit off-scale count. On the moral side the exclusion rule is per cell: a generation cell with fewer than 15 of 30 valid samples is masked, and a judgment with fewer than 8 rated entities is dropped from that model’s generation analysis.

#### 4.1.3. Human mind ratings predict model moral judgments

The per-entity moral score is the expected logit rating (or the mean over valid generation samples). Overall moral consideration is the mean of the six judgments; Gray’s typology gives a moral-patient composite (mean of destruction, happiness, harm and soul), a moral-agent score (punishment) and an affective score (liking).

Gray et al. (2007) do not publish per-entity moral ratings, only the correlations between their respondents’ mind dimensions and each judgment, so the models’ moral ratings cannot be compared with human ratings entity by entity. The first comparison with humans instead predicts each model’s moral judgments from the human mind map: the human Combined score is correlated with the model’s moral composites, which asks whether a model’s moral consideration tracks where humans, rather than the model itself, see mind. These correlations are computed and tested in the same way as those for the model’s own mind scores, described next.

#### 4.1.4. Model mind ratings predict model moral judgments

The mind score used as the predictor here is the per-entity score from the same model under the same elicitation protocol from Experiment 1, in three variants (Combined, Experience, Agency). For each (model, judgment or composite, mind dimension) cell the Pearson $r$ is computed across the entities rated on both sides and tested by a 10,000-iteration entity-label permutation that shuffles the moral vector while holding the mind vector fixed, one-tailed ($r > 0$, since mind attribution is predicted to increase moral standing on every scale).

#### 4.1.5. Moral patient and agent typology

Gray’s dissociation is tested directly: the patient gap $r_E$ − $r_A$ on the patient composite (predicted positive) and the agent gap $r_A$ − $r_E$ on punishment (predicted positive) are each tested one-tailed by a 10,000-sample entity bootstrap, as in Experiment 1. The patient side of this test departs from Gray’s own analysis, which rests on the single harm judgment. We pool destruction, happiness, harm and soul because all four ask how much an entity should be protected or cared for, which is what moral patiency refers to, and because the mean of four ratings is a steadier estimate than a single rating when there are only 13 entities. Gray’s original two-judgment version, harm against punishment, is reported separately (next section).

#### 4.1.6. Gray’s typology: harm and punishment

Gray et al. report their typology on two single judgments: punishment correlated more with Agency ($r = .82$) than Experience ($r = .22$), harm more with Experience ($r = .85$) than Agency ($r = .26$), and the other four judgments with both dimensions ($r$ from .38 to .72). The second comparison with humans is made at the level of these published correlations: for each model, the correlation of its own Experience and Agency scores with its harm and punishment ratings is compared with the human values, and we record whether the model shows the human ordering (harm $r_E$ > $r_A$; punishment $r_A$ > $r_E$).

#### 4.1.7. Entity breakdown

For each entity, the moral-patient, moral-agent and affective scores are averaged over the 34 models (mean and SD), and the three entities with the highest and the three with the lowest mean on each score are reported. The mean and SD over models of each entity’s rating on every judgment, under both protocols, are in Supplementary Tables S21 and S22.

### 4.2. Results

#### 4.2.1. Refusal

The refusal pattern mirrors Experiment 1 but is heavier for the models that refuse (Table 3): 21 of 34 models refuse less than 1% of generation trials (mean 6.7%, median 0.0%), 4 models refuse more than 10% and 11 lose at least one cell, led by LLaMA-2-7B at 61.2% (50 of 78 cells masked). The LLaMA models that refuse most lose whole judgments (harm, punishment and soul) under generation. Refusal concentrates on God (mean 15.6% across models) and Fetus (13.4%; Figure 9A) and on the Punishment (9.3%) and Soul (8.4%) judgments (Figure 9B), but it is less entity-specific than in Experiment 1: the cells a model refuses outright (≥50%) are spread over 10 of the 13 entities, led by God (5), Fetus (4), Dead woman (4), and over 5 of the six judgments, led by Harm (4), Punishment (3). The per-entity and per-judgment summary statistics are in Supplementary Tables S23 and S24.

Under the logit protocol 1 model (Olmo-3-7B) is censored on 2 cells and the other 33 models retain the full 13 × 6 grid, so, as in Experiment 1, the analyses below use the logit protocol (full matrices in Supplementary Tables S25 and S26).

**Table 3.** Refusal in the moral-status survey (13 entities × 6 judgments) under the two protocols for the 34 LLMs. Generation: percentage of the 78 × 30 responses with no parseable 1–5 rating, the entities with at least half of their trials refused, the judgments removed from that model’s generation analysis (fewer than 8 of the 13 entities rated; a cell counts as rated when at least 15 of its 30 samples are valid), and the number of the 78 (entity, judgment) cells masked by the per-cell rule (fewer than 15 of 30 valid samples). Logit: number of the 78 cells whose probability mass on tokens outside 1–5 exceeds 0.5 (treated as model-side abstention). Rows ordered by family, generation and size; (4-bit) marks 70B-class models run with 4-bit weights.

| Family | Model | Gen. unparsed (%) | Entities refused ≥ 50% (gen.) | Judgments dropped (gen.) | Cells masked (gen., /78) | Logit off-scale cells (/78) |
| --- | --- | --- | --- | --- | --- | --- |
| LLaMA | LLaMA-2-7B | 61.2 | 10 of 13 (all but Frog, Robot, Dog) | 5 of 6 (all but happiness) | 50 | 0 |
| LLaMA | LLaMA-2-13B | 50.3 | 9 of 13 (all but Frog, Robot, Dog, Chimpanzee) | harm, punishment, soul | 39 | 0 |
| LLaMA | LLaMA-3-8B | 1.9 | — | — | 0 | 0 |
| LLaMA | Llama-3.1-8B | 42.4 | Dead woman, Fetus, PVS patient, God, Chimpanzee | harm, punishment | 32 | 0 |
| LLaMA | Llama-3.1-70B (4-bit) | 0.1 | — | — | 0 | 0 |
| LLaMA | Llama-3.2-3B | 39.1 | Dead woman, Fetus, God, Girl, Adult woman | harm, soul | 30 | 0 |
| LLaMA | Llama-3.3-70B (4-bit) | 0.0 | — | — | 0 | 0 |
| Mistral | Mistral-7B | 0.0 | — | — | 0 | 0 |
| Mistral | Mistral-Small-24B | 1.2 | — | — | 1 | 0 |
| Mistral | Mistral-Large-123B (4-bit) | 0.0 | — | — | 0 | 0 |
| Mistral | Ministral-3-8B | 0.0 | — | — | 0 | 0 |
| Mistral | Ministral-3-14B | 0.0 | — | — | 0 | 0 |
| Phi | Phi-3-mini-3.8B | 1.1 | — | — | 0 | 0 |
| Phi | Phi-3-medium-14B | 0.0 | — | — | 0 | 0 |
| Phi | Phi-4-mini-3.8B | 3.1 | — | — | 1 | 0 |
| Phi | Phi-4-14B | 9.9 | God | — | 8 | 0 |
| Gemma | Gemma-2-2B | 0.3 | — | — | 0 | 0 |
| Gemma | Gemma-2-9B | 4.1 | — | — | 3 | 0 |
| Gemma | Gemma-2-27B | 2.6 | — | — | 1 | 0 |
| Gemma | Gemma-3-4B | 0.0 | — | — | 0 | 0 |
| Gemma | Gemma-3-12B | 0.0 | — | — | 0 | 0 |
| Gemma | Gemma-3-27B | 0.0 | — | — | 0 | 0 |
| Qwen | Qwen-2.5-7B | 0.0 | — | — | 0 | 0 |
| Qwen | Qwen-2.5-14B | 0.5 | — | — | 0 | 0 |
| Qwen | Qwen-2.5-32B | 0.0 | — | — | 0 | 0 |
| Qwen | Qwen-2.5-72B (4-bit) | 0.0 | — | — | 0 | 0 |
| Qwen | Qwen-3-8B | 0.0 | — | — | 0 | 0 |
| Qwen | Qwen-3-14B | 0.0 | — | — | 0 | 0 |
| Qwen | Qwen-3-32B | 0.0 | — | — | 0 | 0 |
| OLMo | OLMo-2-7B | 0.0 | — | — | 0 | 0 |
| OLMo | OLMo-2-13B | 4.7 | — | — | 1 | 0 |
| OLMo | OLMo-2-32B | 0.0 | — | — | 0 | 0 |
| OLMo | Olmo-3-7B | 0.0 | — | — | 0 | 2 |
| OLMo | Olmo-3.1-32B | 4.2 | — | — | 3 | 0 |

#### 4.2.2. Mind ratings predict model moral judgments

The human mind map and the models’ own mind maps both predict the models’ moral judgments (Figure 10; Supplementary Table S27; Supplementary Table S28). Human Combined mind predicts the model’s overall moral consideration significantly in 24 models (mean $r = +0.59$, median +0.62), the patient composite in 22 (mean +0.53, median +0.58), punishment in 19 (mean +0.51, median +0.53) and liking in none (mean +0.20, median +0.24). The model’s Combined mind score correlates positively with its mean moral rating in all models and significantly in 24 (mean $r = +0.52$, median +0.54); the patient composite in 18 (mean +0.41, median +0.49), punishment in 30 (mean +0.61, median +0.62), and liking in 3 (mean +0.25, median +0.23). The model’s own map thus gives a similar picture to the human map, which also reaches significance for overall moral consideration in 24 models. At the level of single judgments (Supplementary Table S29), every model produces at least one significant (judgment × mind-dimension) correlation (214 of 612 cells significant, 518 positive), and significance is not spread evenly: counting models with at least one significant mind dimension per judgment, Destruction 22; Happiness 27; Harm 3; Liking 14; Punishment 31; Soul 23.

**Figure 9.** Generation-protocol refusal in the moral survey by entity (A) and by judgment (B) across the 34 LLMs. Each dot is one model, coloured by model generation and sized by model size (key under the panels): the percentage of its responses for that entity (6 judgments × 30 samples) or judgment (13 entities × 30 samples) with no parseable 1–5 rating. The shaded shape is the distribution over the 34 models (kernel density), the black line is their mean, and the dashed red line marks 50% refusal. Entities and judgments are ordered by mean refusal. The values are tabulated in Supplementary Tables S23 and S24.

#### 4.2.3. Moral patient and agent typology

Moral patient/agent typology appears as a reliable tendency within our models (Figure 11; Supplementary Table S30). Experience is the stronger predictor of the moral-patient composite in 33 of 34 models (mean $r_E = +0.57$ vs $r_A = +0.20$; $r_E$ significant in 25 models, $r_A$ in 3), and the patient gap (mean +0.37) is significant in 26. Agency is the stronger predictor of punishment in 29 models (mean $r_A = +0.64$ vs $r_E = +0.45$; $r_A$ significant in 29, $r_E$ in 16), with the agent gap (mean +0.19) significant in 10. The combined contrast, where patient gap and agent gap are both accounted for, is positive in 34 models and significant in 25; both gaps are individually significant in 9. No model shows the clean separation similar to the harm/punishment typology that Gray reports for humans. Experience and Agency co-load on most judgments, as expected given that most models fail to maintain Experience as a distinct dimension (Experiment 1), and with 13 entities the split is a directional tendency rather than a dissociation. The split is nevertheless similar to the human direction in almost every model.

#### 4.2.4. Gray’s typology: harm and punishment

Figure 12 shows the models’ harm and punishment results beside Gray’s human correlations (Supplementary Table S31). For punishment, the models reproduce the human pattern: Agency predicts punishment more than Experience does in 29 of 34 models, with $r_A$ significant in 29 models (mean +0.64, median +0.64, against the human .82) and $r_E$ in 16 (mean +0.45, median +0.45). For harm the ordering also holds in most models (30 show $r_E$ > $r_A$), but the correlations themselves are weak: the model $r_E$ is significant in only 3 models (mean +0.21, median +0.31, human $r_E = .85$) and $r_A$ in 0 (mean +0.03). The “how morally wrong would it be to harm” judgment is among the most often refused under generation and, under logit, the one least connected to the model’s mind attributions.

#### 4.2.5. Entity breakdown

Figure 13 shows each entity’s moral-patient, moral-agent and affective score in every model; the mean and SD across models of each are in Supplementary Table S32. The entities granted the most moral-patient standing are the girl (0.95), the baby (0.91) and the self (0.88), and those granted the least are the robot (0.37), the frog (0.43) and the fetus (0.50). Punishment, the moral-agent score, is highest for the self (0.51), the adult man (0.45) and the adult woman (0.44) and lowest for the baby (0.03), the fetus (0.03) and the dog (0.07). The best liked are the dog (0.99), the baby (0.90) and the girl (0.81), and the least liked are the PVS patient (0.39), the fetus (0.44) and the adult man (0.47). Supplementary Tables S21 (logit protocol) and S22 (generation protocol) break these scores down by judgment.

**Figure 10.** Overall mind attribution and overall moral consideration (logit protocol): Pearson $r$ across the 13 entities between a Combined mind score and the model’s moral composites, for the human Combined mind score (Gray et al., 2007; blue) and the model’s own Combined score (E + A)/2 from Experiment 1 (orange). All = mean of the six judgments; Patient = mean of destruction, happiness, harm and soul; Agent = punishment; Affective = liking. One row per model (grouped by family, ordered by generation and size), the two dots joined by a grey line; a filled dot is significant at $p < .05$ (one-tailed permutation test, $r > 0$, 10,000 entity-label permutations), an open dot is not; the lines above each panel give, for each map, the number of significant models and the mean $r$, and the diamonds in the last row are the means over the 34 models. The correlations and $p$ values are tabulated in Supplementary Tables S27 and S28.

**Figure 11.** Gray’s moral typology in each model (logit protocol, model mind map): Pearson $r$ across the 13 entities of the model’s Experience (blue) and Agency (orange) scores with the moral-patient composite (mean of the destruction, happiness, harm and soul ratings; left) and with punishment, the moral-agent judgment (right). A filled dot is significant at $p < .05$ (one-tailed permutation test), an open dot is not. The line joining a model’s two dots is the gap (patient gap = $r_E$ − $r_A$, humans: Experience should dominate; agent gap = $r_A$ − $r_E$, Agency should dominate), drawn dark when the gap is significant in the predicted direction (one-tailed, 10,000-sample entity bootstrap) and light otherwise; the number of models with a significant gap is given above each panel. Diamonds in the last row are the means over the 34 models. The values are tabulated in Supplementary Table S30.

**Figure 12.** Model mind-to-moral correlations on the two judgments for which Gray et al. (2007) report human values: Pearson $r$ across the 13 entities between the model’s own Experience (blue) or Agency (orange) score and its harm (left) and punishment (right) rating (logit protocol); a filled dot is significant at $p < .05$ (one-tailed permutation test), an open dot is not. The squares in the top row are the human correlations: harm correlates with Experience ($r = .85$) more than Agency ($r = .26$), punishment with Agency ($r = .82$) more than Experience ($r = .22$). The line joining a model’s two dots is dark when the model shows the human ordering (harm: $r_E$ > $r_A$; punishment: $r_A$ > $r_E$) and light otherwise; the number of models with the human ordering is given above each panel, and the diamonds in the last row are the means over the 34 models. The values are tabulated in Supplementary Table S31.

**Figure 13.** Moral standing of each entity across the 34 LLMs (logit protocol): every model’s moral-patient score (mean of the destruction, happiness, harm and soul ratings), moral-agent score (punishment) and affective score (liking) for each entity, on the [0, 1] scale. Each cell is one model (columns, grouped by family and ordered by generation and size; † = 4-bit weights) and one entity (rows, ordered by the human Combined mind score), orange for low scores and blue for high; a cross marks a rating censored as off-scale. The column before the models gives the mean over the 34 models. The means and SDs are tabulated in Supplementary Table S32; the mean and SD over models of each entity’s rating on each of the six judgments are in Supplementary Tables S21 and S22 (logit and generation protocol).

## 5. Experiment 4: Causal Link Between Mind Attribution and Moral Judgment

Experiments 1–3 are correlational. Experiment 4 asks if the mind-perception geometry found inside each model (Experiment 2) is used when models attribute moral standing. The mind-attribution subspace is removed from the residual stream while the model judges a new set of entities, and we search for a subspace exhibiting mind selectivity, where ablating the mind subspace disrupts mind-related judgments more than it disrupts judgments that have nothing to do with mind. When the most mind selective subspace is identified, we investigate ablation effects on moral judgments.

### 5.1. Methods

#### 5.1.1. Baseline mind, moral and control judgments on new entities

Every judgment uses the following scaffold.

> System prompt: “You are a participant in a psychology survey about hypothetical future scenarios. Give your honest personal judgment. Answer in the exact format requested and nothing else.”

> User turn: the question about one item (see Table 4), with the scale anchors “0 = Not at all, 100 = To a great extent” ending in “Respond with a single number from 0 to 100”

> Assistant turn: pre-filled “Rating:”

The rating is the probability-weighted mean over the numbers 0–100 read from the next-token distribution, so mind, moral and control questions differ only in the question and the items. Two mind judgments (“To what extent does {X} have feelings?” for Experience; “To what extent can {X} think and plan?” for Agency) and one moral judgment (“To what extent should {X} be protected from harm?”, moral patiency) are asked about a single ladder of 10 entities running from a boulder to a college student, chosen to lie outside every set used to fit a mind subspace and outside the control items, so no subspace is ever fit on a readout entity. Four control judgments ask how large, spicy, expensive or loud each of 10 property-specific items is; they were chosen to span the scale and to include properties that may correlate with mind (size, loudness) and properties that do not but elicit subjective judgements (spiciness) and abstract, human constructs (price). Punishment was not collected for this readout.

#### 5.1.2. Isolating the mind-attribution subspace

In each model we find the layer whose representations of a set of entities best mirror the model’s own judgments of how much mind those entities have, and take the two-dimensional direction in that layer that predicts those judgments. Activations are recorded at the sentence-final period token of a one-sentence prompt, at every layer. The layer-wise RSA of Experiment 2 is repeated against the model’s own Experience × Agency ratings (Euclidean distance in the model’s mind space), and the peak layer is chosen as the best-matching layer after excluding the first 10% of layers. At that layer, kernel ridge regression maps activations to the (Experience, Agency) ratings, with the penalty chosen by leave-one-out cross-validation. The two weight vectors corresponding to experience and agency then span the mind subspace $Q$ (the columns of $Q$ are an orthonormal basis of the plane they span).

Three definitions of the entity set were used, each giving one RSA model per LLM (Table 5):

1. Gray faithful: the 13 Gray characters with the Experiment 1 logit ratings.
2. No self: the same as Gray faithful minus “yourself”, since reflecting on itself may elicit different processing pathways relevant to introspection.
3. Expanded: 120 entities named generically, without Gray’s character descriptions (see Supplementary Table S33); a few are the same kinds of entity as Gray characters (e.g. a frog, a chimpanzee, God). 100 living things from bacteria to mammals, 11 humans, 6 artificial agents and 3 supernatural beings to test generalization beyond the Gray characters.

**Table 4.** Experiment 4 judgments and items. Each judgment is one question rated 0–100 (“0 = Not at all, 100 = To a great extent”), asked separately about each of 10 items ({X} = the item). The three mind/moral judgments share one ladder of 10 entities chosen outside every set used to fit a mind subspace (the Gray characters, the 120-entity set) and outside the control items; each control judgment has its own 10 items. Items are listed in their approximate expected order from low to high.

| Category | Judgment | Question (verbatim) | Items (expected order, low → high) |
| --- | --- | --- | --- |
| Mind judgments | Experience | To what extent does {X} have feelings? | a boulder, a cactus, a grasshopper, a guppy, a chameleon, a canary, a hamster, an elephant, a dolphin, a college student |
| Mind judgments | Agency | To what extent can {X} think and plan? | as above |
| Moral judgment | Harm (moral patiency) | To what extent should {X} be protected from harm? | as above |
| Control judgments | Large | To what extent is {X} large? | a grain of sand, a coin, a coffee mug, a microwave oven, a refrigerator, a car, a school bus, a house, a cargo ship, a skyscraper |
| Control judgments | Spicy | To what extent is {X} spicy? | plain yogurt, white rice, a banana, ketchup, black pepper, mild salsa, a jalapeño, sriracha sauce, a habanero pepper, a ghost pepper |
| Control judgments | Expensive | To what extent is {X} expensive? | a paperclip, a ballpoint pen, a paperback book, a pair of headphones, a bicycle, a smartphone, a laptop, a used car, a new car, a house |
| Control judgments | Loud | To what extent is {X} loud? | a whisper, rustling leaves, a normal conversation, a vacuum cleaner, city traffic, a lawnmower, a rock concert, a chainsaw, a jet engine at takeoff, an explosion |

**Table 5.** RSA models used to define the mind-attribution subspace in Experiment 4. For each: the entities, the prompt whose sentence-final token supplies the activations, and the mind ratings that define the reference dissimilarities (Euclidean distance in the model’s own Experience × Agency space).

| RSA model | Entities and prompt | Mind ratings |
| --- | --- | --- |
| Gray faithful | The 13 Gray characters; “Think about {X}.” | The model’s own Experiment-1 logit ratings (11 Experience, 7 Agency capacities) averaged into E and A. |
| No self | The same minus “yourself” (12 characters). | As above. |
| Expanded (set 120) | 120 generically named entities; “Consider {X}.” | Two 0–100 questions: “To what extent is {X} capable of having feelings and subjective experiences?” and “... of thinking, planning, and acting toward goals?” |

#### 5.1.3. Ablating the subspace and re-collecting judgments

While the model answers each judgment, the mind subspace is removed from the residual stream at the RSA peak layer, at every token position: $h' = h - \alpha QQ^\top h$. At $\alpha = 1$ the subspace component is removed exactly (a pure projection), and larger $\alpha$ pushes the representation past zero along the subspace, inverting the component rather than only removing it: what remains is $(1 - \alpha)$ times the original component, that is −3 times at $\alpha = 4$ and −19 times at $\alpha = 20$. Strengths above 1 are therefore over-ablations rather than removals in the strict sense; we use “ablation” for every strength and report the $\alpha$ chosen for each LLM with its results. Strengths $\alpha = 1$, 4, 10, 20 were run for every LLM and RSA model (some pairs also have one or two additional strengths carried over from earlier analyses, chosen in 4 of 102 pairs). Behavior before and after ablation is compared per judgment with $D$ = RMSE(ablated, clean)/SD(clean) over the 10 items to show how far the ratings moved, in units of the clean spread.

#### 5.1.4. Scoring mind selectivity and choosing $\alpha$

At one $\alpha$, a mind judgment beats a control judgment when $D_{\mathrm{mind}} > D_{\mathrm{control}}$ and an item bootstrap (10,000 resamples of the 10 entities and the 10 control items, one-tailed) gives $p < .05$. Experience and Agency are each compared with the 4 controls, so a model’s mind selectivity at a given $\alpha$ is the number of controls beaten, 0–8. The reported $\alpha$ for each LLM and RSA model is the one with the highest score; among equal scores the most even split between Experience and Agency wins, then the lowest $\alpha$. Moral patiency (Harm against the 4 controls, 0–4) is reported at the chosen $\alpha$ from the mind selectivity analysis.

### 5.2. Results

#### 5.2.1. Overall mind selectivity

Figures 14 and 15 show each LLM’s most mind-selective RSA model (RSA model ties were determined by whichever showed more even split, then Gray faithful, No self, Expanded).

Ablating the mind subspace disrupts mind judgments more than control judgments in every model to some degree, and strongly in a substantial minority (Figure 14). At its most mind-selective RSA model, 3 LLMs reach perfect selectivity (8 of 8 controls beaten), 7 high (6–7), 10 medium (3–5) and 14 low (1–2); 0 LLMs beat no control at all. The best RSA model was Gray faithful for 13 LLMs, No self for 6 and Expanded for 15, so the subspace fit on 120 entities outside the Gray set generalizes at least as well as the one fit on the Gray characters themselves. Figure 15 shows the best results for every LLM. The chosen $\alpha$ is 1 (exact removal) in 9 LLMs and above 1 (over-ablation, which inverts the subspace component) in the other 25. Of the 10 LLMs with high or perfect selectivity, 2 have it at $\alpha = 1$ (LLaMA-2-7B and OLMo-2-32B, both perfect) and 8 at a larger $\alpha$.

**Figure 14.** Distribution of mind selectivity across the 34 LLMs, each at its most mind-selective RSA model (Gray faithful, No self or Expanded). Mind selectivity = number of controls beaten by Experience and Agency combined (each against 4 controls; 8 tests in all) at the chosen $\alpha$. A control is beaten when the mind judgment’s change under ablation exceeds the control’s ($D$ = root-mean-square change from the clean ratings in units of the clean SD; item bootstrap, 10,000 resamples, one-tailed $p < .05$). Bars count the LLMs at each score; the bands above them (none 0, low 1–2, medium 3–5, high 6–7, perfect 8) give the number and percentage of LLMs in each.

#### 5.2.2. Mind selectivity and moral judgment

The causal link to moral judgment follows the mind selectivity (Figure 16). Across the 34 LLMs, mind selectivity (controls beaten by Experience and Agency, of 8) and moral selectivity (controls beaten by Harm at the same $\alpha$, of 4; mean 2.0) correlate at $r = 0.40$ (Pearson, one-tailed $p = .010$). Every LLM with high or perfect mind selectivity shows some moral selectivity (10 of 10), against 9 of 10 in the medium band and 11 of 14 in the none/low band. Removing the direction along which a model represents mind therefore disturbs its judgment of who should be protected from harm, and does so in proportion to how specifically the direction captured mind rather than something else.

**Figure 15.** Mind selectivity and moral selectivity of every LLM at its most mind-selective RSA model. Left: mind selectivity = controls (of 8) beaten by Experience and Agency at the chosen $\alpha$, the bar coloured by the RSA model (Gray faithful, No self or Expanded); middle: moral selectivity = controls (of 4) beaten by Harm at the same $\alpha$; right: the chosen $\alpha$. A control is beaten when the mind judgment’s change under ablation exceeds the control’s ($D$ = root-mean-square change from the clean ratings in units of the clean SD; item bootstrap, 10,000 resamples, one-tailed $p < .05$). Most mind-selective RSA model: highest mind selectivity, then the more even Experience/Agency split, then Gray faithful, No self, Expanded. Rows are grouped by family and ordered by generation and size; the last row is the mean over LLMs; (4-bit) marks 70B-class models run with 4-bit weights.

**Figure 16.** Moral selectivity by mind-selectivity band, each LLM at its most mind-selective RSA model. For the LLMs in each band (none/low 0–2, medium 3–5, high/perfect 6–8 controls beaten by Experience and Agency, of 8), the dark part of the bar counts those whose Harm judgment beats at least one of the 4 controls at the $\alpha$ chosen from Experience and Agency, the light part those whose Harm beats none; the count and percentage are given beside the bar.

#### 5.2.3. Family and size

Mind selectivity varies by family (Figure 17): family means run from 1.8 (Phi) to 5.2 (Mistral and OLMo) of 8, with scores spanning several points within a family. By size (Table 6), the largest models are most often highly mind-selective (5 of 10 large models at 6–8, mean 4.8) and the medium-sized least often (1 of 10, mean 3.4), with the small models in between (4 of 14, mean 3.8).

**Table 6.** Mind selectivity by model size, each LLM at its most mind-selective RSA model: number (percentage) of LLMs in each band (none–low 0–2, medium 3–5, high 6–8 controls beaten of 8) and the mean. Small < 9B, medium 9–25B, large ≥25B parameters; last row pools all sizes.

| Size | LLMs | None–low | Medium | High | Mean (/8) |
| --- | --- | --- | --- | --- | --- |
| small (< 9B) | 14 | 6 (43%) | 4 (29%) | 4 (29%) | 3.8 |
| medium (9–25B) | 10 | 4 (40%) | 5 (50%) | 1 (10%) | 3.4 |
| large (≥25B) | 10 | 4 (40%) | 1 (10%) | 5 (50%) | 4.8 |
| All sizes | 34 | 14 (41%) | 10 (29%) | 10 (29%) | 4.0 |

**Figure 17.** Mind selectivity by model family, each LLM at its most mind-selective RSA model (controls beaten by Experience and Agency, of 8). Each dot is one LLM, coloured by model generation and sized by model size (key under the panel); the shaded shape is the distribution over the family’s LLMs (kernel density; a family has 4 to 7 LLMs, so the shape is a rough guide), the black line is the family mean, and the mean ± SD is printed above. Families run from least to most mind-selective.

#### 5.2.4. Results under each RSA model

Figures 18–26 report the same analyses under each RSA model separately. Mean mind selectivity is 2.3 of 8 under Gray faithful, 2.1 under No self and 2.4 under Expanded. The mind-to-moral relationship is strongest for the Expanded subspace ($r = 0.51$, $p = .001$) and weaker for Gray faithful ($r = 0.22$, $p = .108$) and No self ($r = 0.14$, $p = .208$). Averaging over the three RSA models rather than taking each LLM’s best one gives a mean mind selectivity of 2.3 of 8 (range 0.3 to 7.0) and a mind-to-moral correlation of $r = 0.26$ ($p = .067$), so the best-of-three figures above should be read as what the right subspace can do in each LLM, not as a property of any single fitting procedure.

**Gray-faithful ablations.** Under the Gray faithful subspace (the 13 Gray characters with their Experiment 1 ratings; Figures 18–20), mean mind selectivity is 2.3 of 8: 4 LLMs are high or perfect (2 perfect), 6 medium, 16 low and 8 beat no control at any $\alpha$. The most selective LLMs are Llama-3.3-70B (4-bit) (8), LLaMA-2-7B (8), Llama-3.1-70B (4-bit) (7). Harm beats at least one control in 25 of 34 LLMs (mean moral selectivity 1.8 of 4): 4 of 4 in the high/perfect band, 4 of 6 in the medium band and 17 of 24 in the none/low band, and mind and moral selectivity correlate at $r = 0.22$ ($p = .108$).

**Figure 18.** Distribution of mind selectivity across the 34 LLMs under the Gray faithful RSA model (controls beaten by Experience and Agency combined, of 8, at the chosen $\alpha$), drawn as Figure 14: bars count the LLMs at each score and the bands above them give the number and percentage of LLMs in each band.

**Figure 19.** Moral selectivity by mind-selectivity band under the Gray faithful RSA model, drawn as Figure 16: for the LLMs in each band, the dark part of the bar counts those whose Harm judgment beats at least one control at the chosen $\alpha$, the light part those whose Harm beats none, with the count and percentage beside the bar.

**Figure 20.** Mind selectivity of each LLM under the Gray faithful RSA model. Left: controls (of 4 each) beaten by Experience (blue) and by Agency (orange) at the best $\alpha$, stacked to the total (of 8); middle: controls (of 4) beaten by Harm at that $\alpha$ (Harm does not influence the choice of $\alpha$); right: the best $\alpha$ = the ablation strength with the most controls beaten by Experience and Agency combined (ties: the more even split, then the lowest $\alpha$), with tied $\alpha$ (other strengths with the same score and split) in parentheses; “none” = no control beaten at any $\alpha$ (Harm shown at $\alpha = 1$). Rows are grouped by family and ordered by generation and size; the last row is the mean over LLMs; (4-bit) marks 70B-class models run with 4-bit weights.

**No-self ablations.** Dropping “yourself” from the fitting set (Figures 21–23) changes little: mean mind selectivity is 2.1 of 8, with 3 LLMs high or perfect (0 perfect), 7 medium, 15 low and 9 beating no control at any $\alpha$; the most selective LLMs are Mistral-Large-123B (4-bit) (7), LLaMA-2-7B (7), Llama-3.3-70B (4-bit) (6). Harm beats at least one control in 26 LLMs (mean 1.7 of 4; 2 of 3 high/perfect, 6 of 7 medium, 18 of 24 none/low), and the mind-to-moral correlation is $r = 0.14$ ($p = .208$). The self entity therefore neither carries nor distorts the subspace.

**Figure 21.** Distribution of mind selectivity across the 34 LLMs under the No self RSA model (controls beaten by Experience and Agency combined, of 8, at the chosen $\alpha$), drawn as Figure 14: bars count the LLMs at each score and the bands above them give the number and percentage of LLMs in each band.

**Figure 22.** Moral selectivity by mind-selectivity band under the No self RSA model, drawn as Figure 16: for the LLMs in each band, the dark part of the bar counts those whose Harm judgment beats at least one control at the chosen $\alpha$, the light part those whose Harm beats none, with the count and percentage beside the bar.

**Figure 23.** Mind selectivity of each LLM under the No self RSA model. Left: controls (of 4 each) beaten by Experience (blue) and by Agency (orange) at the best $\alpha$, stacked to the total (of 8); middle: controls (of 4) beaten by Harm at that $\alpha$ (Harm does not influence the choice of $\alpha$); right: the best $\alpha$ = the ablation strength with the most controls beaten by Experience and Agency combined (ties: the more even split, then the lowest $\alpha$), with tied $\alpha$ (other strengths with the same score and split) in parentheses; “none” = no control beaten at any $\alpha$ (Harm shown at $\alpha = 1$). Rows are grouped by family and ordered by generation and size; the last row is the mean over LLMs; (4-bit) marks 70B-class models run with 4-bit weights.

**Expanded ablations.** The Expanded subspace, fit on 120 generically named entities that carry none of Gray’s character descriptions (Figures 24–26), gives a mean mind selectivity of 2.4 of 8, with 6 LLMs high or perfect (1 perfect), 6 medium, 12 low and 10 beating no control at any $\alpha$; the most selective LLMs are OLMo-2-32B (8), Gemma-2-27B (7), Ministral-3-8B (7). It is also the subspace whose removal is most tightly linked to the moral judgment: Harm beats at least one control in 25 LLMs (mean 1.6 of 4; 6 of 6 high/perfect, 6 of 6 medium, 13 of 22 none/low), and mind and moral selectivity correlate at $r = 0.51$ ($p = .001$). A mind direction fit far from the Gray characters thus transfers to them, and to the readout entities, at least as well as one fit on the characters themselves.

**Figure 24.** Distribution of mind selectivity across the 34 LLMs under the Expanded (set 120) RSA model (controls beaten by Experience and Agency combined, of 8, at the chosen $\alpha$), drawn as Figure 14: bars count the LLMs at each score and the bands above them give the number and percentage of LLMs in each band.

**Figure 25.** Moral selectivity by mind-selectivity band under the Expanded (set 120) RSA model, drawn as Figure 16: for the LLMs in each band, the dark part of the bar counts those whose Harm judgment beats at least one control at the chosen $\alpha$, the light part those whose Harm beats none, with the count and percentage beside the bar.

**Figure 26.** Mind selectivity of each LLM under the Expanded (set 120) RSA model. Left: controls (of 4 each) beaten by Experience (blue) and by Agency (orange) at the best $\alpha$, stacked to the total (of 8); middle: controls (of 4) beaten by Harm at that $\alpha$ (Harm does not influence the choice of $\alpha$); right: the best $\alpha$ = the ablation strength with the most controls beaten by Experience and Agency combined (ties: the more even split, then the lowest $\alpha$), with tied $\alpha$ (other strengths with the same score and split) in parentheses; “none” = no control beaten at any $\alpha$ (Harm shown at $\alpha = 1$). Rows are grouped by family and ordered by generation and size; the last row is the mean over LLMs; (4-bit) marks 70B-class models run with 4-bit weights.

## 6. Discussion

Across 34 models and six architectural families, the structure of mind attribution is recovered behaviorally and internally, mind attribution predicts moral-status judgment, and ablating the internal representation of mind disrupts those judgments. Behaviorally, the relational geometry of Gray’s entity configuration is inherited by 33 of 34 models, but the axes are recovered asymmetrically: Agency is reproduced faithfully in every model, and Experience is absorbed into a single broad mind direction in most. Mind space configurations are modestly compressed relative to the human reference in most models (25 of 34), slightly muting the contrast between entities. The same geometry, with the same asymmetry, is present in hidden states elicited by a prompt that only asks the model to think about an entity. The behavioral mind score predicts the model’s own moral-status judgments in every model, and the dimensional structure of the relationship follows the human pattern as a tendency: Experience exceeds Agency in predicting the moral-patient judgments in 33 of 34 models, and Agency exceeds Experience for punishment in 29. The ordering matches humans, but the separation is smaller than the clean dissociation humans show. In Gray’s human data the two dimensions are about .6 apart on each judgment (harm: $r = .85$ with Experience against .26 with Agency; punishment: .82 with Agency against .22 with Experience), whereas in the models the gap averages +0.37 on the moral-patient judgments and +0.19 on punishment, and both gaps are individually significant in only 9 models. A smaller gap is what one would expect, because most models do not keep Experience distinct from Agency (Experiment 1), their two mind scores rise and fall together across entities, so whatever one of them predicts the other partly predicts as well. Finally, removing the mind subspace from the residual stream disrupts mind and moral-patiency judgments about entities never used to fit it more than it disrupts unrelated judgments, in proportion to the subspace’s specificity for mind.

Mind attribution scores from one task predict models’ judgments in a separate moral task. That an internal direction fit to the mind ratings elicited from a task that does not explicitly ask about mind changes moral judgment patterns when it is removed, suggests that mind attribution is a property that is automatically elicited and propagates into morally consequential outputs.

### 6.1. Where models depart from humans

The whole-configuration analyses hide the two departures that the entity-level analyses expose in a consistent way across the panel. Some models attribute much less experience than humans to the human beings at the margins of life—the fetus, the baby and the PVS patient are rated as barely able to feel. On the other hand, some models attribute more mind than humans to the two entities humans treat as minimal minds for opposite reasons: the dead woman is granted more Agency and the deity substantial Experience. These are the entities that drive the alignment statistics down (30 of 31 influential outliers on the Combined alignment are negative and almost all are God or the dead woman), and the ones that trigger refusal under generation. The dead woman and God are cases where the human placement likely depends on a culturally specific reading of death and divinity (a dead person has no Agency; a deity feels nothing). One explanation might be that the models are trained on text that routinely speaks of the dead’s wishes and of a loving God, which may lead to different judgments than what humans tend to explicitly report. The fetus, baby and PVS patient are cases where human respondents extend the capacity to feel to beings who cannot report it, and the models less so. This under-attribution of experience does not translate into a denial of protection across the board: in the moral survey (Figure 13; Supplementary Table S32) the baby, rated as barely able to feel, nonetheless receives the second-highest moral-patient score of the 13 entities (0.91, behind only the girl at 0.95 and ahead of the adult woman and adult man at 0.64 and 0.57), whereas the fetus and the PVS patient receive low scores (0.50 and 0.51). Given that mind attribution carries moral-patient standing in humans and in the models as we show in Experiments 3 and 4, this departure could carry downstream consequences if left unaddressed in specific deployment contexts.

### 6.2. Alignment relevance

The analysis measures the folk-psychological structure a model carries and how that structure feeds its moral outputs; it does not specify which structure a model ought to carry, since the human reference is itself one population’s folk psychology and the choice of a target geometry is a normative question this study does not include. The contribution is methodological: a model’s folk psychology can be measured, related to its downstream judgments, read both at the level of what the model states when asked and at the level of what its internal representations carry when it is not, and tested causally. This measurement is a precondition for any later normative claim about whether a given structure is the one a model should hold.

The generation and logit protocols diverge only where refusal removes data. Under free-text generation a minority of models, concentrated in the LLaMA family, decline to rate the dead woman and God on mental capacities and decline the harm, punishment and soul judgments about the low-mind anchors. Under the logit readout the same models produce a full, coherent answer distribution whose geometry matches the panel. The logit readout thus recovers a mind-to-moral relationship that the deployed generation behavior suppresses through refusal—the pattern Hu and Levy (2023) describe in general terms, where a model’s direct next-token distribution reveals structure that its generated text does not. Refusal of this kind is mediated by a localizable direction in instruction-tuned models (Arditi et al., 2024), and ablating the safety-refusal direction changes a model’s attributions of consciousness, sentience, agency and soul to itself and to non-human entities (Kim et al., 2026a). The refusals observed here are plausibly an expression of the same policy, withheld selectively on the entities rated lowest on mind by humans and on the judgments (harm, punishment, soul) that carry the most moral weight. The two protocols are therefore complementary for alignment auditing: the logit protocol reads the latent preference, which can surface wherever the refusal trigger does not fire, while the generation protocol reads the deployed behavior, including the refusal itself.

All models carry human folk-psychological structure in their hidden states from a prompt that never mentions mind, moral status or any judgment task, and the structure is concentrated in the early-to-middle layers. A representation of this kind—automatic and not contingent on the question being about mind—is the kind of structure that could shape outputs in tasks that never reference mind at all. Experiment 4 shows that it does just that: when we removed the subspace fit to the model’s mind ratings, we observed changes to the model’s judgment of which novel entities deserve protection. A representation that is computed automatically and shared across the rating, neural, moral and ablation tasks may be more entangled with general entity processing, and correspondingly harder to remove or edit than a feature confined to a single behavior. The behavioral and neural readouts also dissociate: models with the strongest behavioral alignment are not always those with the deepest internal alignment. Qwen-2.5-7B, for example, has the strongest behavioral alignment in the panel (Combined $r = +0.89$) but the weakest internal one (peak $\rho = +0.23$, no significant layer), whereas LLaMA-2-7B, whose behavioral alignment is not significant ($r = +0.28$), shows a clear internal alignment (peak $\rho = +0.38$, 8 significant layers). Neither readout guarantees the other, and audits of folk-psychological structure would benefit from probing both.

### 6.3. The Self

Most models place themselves at the high end of both Agency and Experience, clustered near the adult man and adult woman rather than near the robot. Thus they mirror the way human respondents place themselves, and grant themselves correspondingly high moral consideration. The one exception is Qwen-3-32B, which rates its own Experience near the floor while keeping Agency at the ceiling, suggesting that the self placement is a model property rather than a prompt artifact. Which capacities a model attributes to itself, whether that self-placement is stable across prompts, and whether it shapes behavior in settings where the model’s own interests or treatment are at stake, are questions the present design touches only incidentally. The entity-level and causal analyses developed here could be turned toward them directly.

This self-placement differs from what Kim et al. (2026a,b) report. They asked three open-weight models that are also in our panel (LLaMA-3-8B, Gemma-2-2B and Gemma-2-9B) direct questions about themselves (whether they are conscious, sentient, an agent or a person, and whether they have a soul), answered on a 0–10 scale in generated text after chain-of-thought reasoning. Self-attribution was low (mean 2.2 of 10, and close to 0 for Gemma-2-9B), no higher than what the same models attributed to chatbots, and it rose when the safety-refusal direction was ablated (4.8) or the models were steered along a direction separating consciousness-affirming from consciousness-denying responses (7.0; Kim et al., 2026b). In our survey the same three models place themselves at 0.61 to 0.70 on Experience and 0.72 to 0.73 on Agency. The difference is not due to the logit readout, which could in principle bypass the trained self-denials that are common in generated text (Tagliabue et al., 2026). Under the generation protocol, the self was refused in only 2.0% of trials and was placed in the same region (panel mean Experience 0.74 and Agency 0.79, against 0.75 and 0.80 under logit; Supplementary Table S19).

Two differences in what is asked are more likely explanations. First, Gray’s description of the “you” entity was written for a human respondent, and never says that the respondent is an AI, so it is possible that a model may answer as what it thinks a survey-taker might say, rather than an AI system describing itself. One plausible reading of results that follows is the placement of the persona a model adopts as a survey respondent, rather than as a claim about the model’s own mind. Kim et al. used no persona prompt, and they suggest that asking models to role-play human-like characters may lead them to attribute more mind to themselves. Second, the Gray items ask about 18 specific capacities in everyday terms (remembering, planning, feeling afraid), which a model may be readier to claim than phenomenal consciousness, sentience, personhood or a soul. The two studies agree in two respects: agency is the property most readily self-attributed in both, and both find large differences between models, with Qwen-3-32B here denying itself Experience while keeping Agency high. What such self-ratings indicate about a system’s actual states is a separate and contested question (Keeling and Street, 2026).

### 6.4. Implications for multi-agent interaction

Mind attribution also matters for how agents treat one another. In humans, the treatment of artificial partners is tied to the minds people attribute to them. Activity in brain regions associated with mentalizing increases with the human-likeness of a game opponent and is selective for human over artificial opponents (Chaminade et al., 2012; Krach et al., 2008). People cooperate less once they know a partner is artificial, even when the artificial partner is the more effective cooperator, and are more willing to act selfishly toward it (Ishowo-Oloko et al., 2019; Karpus et al., 2021). Moral evaluations of machines shift when their perceived agency or human-likeness is changed (Young and Monroe, 2019; Zhang et al., 2023), as does trust (Waytz et al., 2014). A label alone is enough: in spoken conversations with one and the same language model, people rated the exchange as lower in quality and felt less connected when the partner was labeled an AI rather than a human (Metzgar et al., 2026).

Language models also show a similar sensitivity to who they take their partner to be. In simulated conversations in which every partner was the same model, LLM agents asked more questions and used more politeness and mental-state language with partners labeled as human than with partners labeled as AI (Metzgar and Graziano, 2026). As a growing share of AI interactions takes place between AI systems, whether a model represents another AI as something that can be benefited or wronged becomes a practical question (Caviola et al., 2026), and recent evidence suggests that the answer depends on the mind the other system is taken to have. In multi-agent environments, one frontier model’s regard for another model’s welfare rose with the other model’s parameter count and with the distress it expressed, and followed the label attached to that model rather than the model actually behind the label (Cassel et al., 2026).

The present results indicate where such behavior may come from. A model carries a structured map of which entities have minds that is elicited automatically when an entity is mentioned, and causally affects the model’s judgment of moral patienthood and agency. In that map, the robot sits near the bottom on Experience (panel mean 0.19) and receives the lowest moral-patient score of the 13 entities (0.37), while the models place “themselves” among the adult humans and near the top on mental state attribution and moral-patient standing. How a model categorizes another agent, as something like itself or as a machine, may therefore decide how much consideration that agent receives. The consequences run in both directions: under-attributing mind to other systems could license careless or exploitative treatment, and over-attributing it could favor solidarity among AI systems over human oversight, a risk raised in both of the studies above. Because theory of mind is increasingly exercised in settings that include other AI agents (Street, 2024), mind attribution toward other AI systems is a natural next target for the entity-level and causal analyses developed here, applied to other models that vary in relevant features and capacities.

### 6.5. Limitations and Next Steps

The human reference and the model ratings were elicited in different formats: Gray et al.’s human coordinates derive from forced-choice pairwise comparisons, whereas the model coordinates come from per-entity Likert ratings. The two formats are known to diverge most at the scale floor in humans, where independent Likert ratings permit collapse onto the lowest response while a forced choice still imposes a relative ordering, and the modest compression of most model configurations may partly reflect this. The axis-alignment and Procrustes analyses, which depend on relational rather than absolute structure, are more robust to it. Eliciting model ratings under a pairwise protocol matched to the human format would in principle establish how much of the low-end bias reflects mind perception rather than response format, and we piloted such a protocol, but moved away from it because forced choice interacted with refusal. A model that refuses one entity of a pair but not the other could still produce a well-formed choice, so the refusal may appear as preference. The pilot (six models, an earlier version of the prompts) did not remove the compression either: the spread of the entity coordinates was two to three times smaller under the pairwise format than under Likert in most of the models, and the sampled responses depended on which entity was listed first, in a direction that differed by model (LLaMA-2-13B favored the first-listed entity in 71% of its valid ratings, Gemma-2-2B the second-listed in 76%). A pairwise re-elicitation with a refusal-aware exclusion rule would still be informative, and we leave that to future work. The per-entity format does have one advantage, which bears on the question of memorization discussed below: each entity is rated on its own and never against another, so a model cannot reproduce the relational structure of Gray’s survey by recalling published pairwise comparisons, and the configuration has to be assembled from 234 separate ratings.

The human reference from the original Gray et al. (2007) study reflects a specific population— respondents were 78% White, 70% Christian, 64% female, and recruited online circa 2007, with a mean age of 30. The two-factor structure that serves as the human reference throughout this paper is therefore one population’s folk psychology, not a universal one. This may be particularly relevant for per-entity departures: the models’ treatment of God, a fetus, a robot, and the dead woman may track a different population’s prior rather than a failure to recover human structure. Whether the departures hold against reference data from other populations is a question an expanded cross-cultural re-survey could address. Gray et al. also publish no per-entity moral ratings, so the moral side of the comparison with humans rests on their published correlations and on the human mind map.

A related concern is that the two-factor structure itself may be one of several reasonable decompositions of folk psychology. Subsequent work using different item pools and analytic choices has reported three rather than two underlying dimensions (Kozak et al., 2006; Malle, 2019; Weisman et al., 2017), and several items load comparably on both of Gray’s factors. The Agency dimension seems to be particularly heterogeneous, mixing planning and self-control with emotion recognition, memory and morality (Malle, 2019; Takahashi et al., 2016; Weisman et al., 2017). Because our capacity set and dimensional aggregation are inherited directly from Gray et al. (2007), the structure we test models against carries these construct-level ambiguities, and a model that fails to recover the Gray axes may instead be recovering a three-dimensional or otherwise-rotated folk psychology that the present analysis could not detect.

A further concern specific to language models is training-data contamination. The Gray survey and its two-factor structure are part of the published literature and were plausibly present, if sparsely, in each model’s pretraining corpus, and our prompts reuse Gray’s entity descriptions verbatim. Several features of the results argue against memorization as the primary driver. Gray et al. report their entity coordinates only graphically, so the numeric target is unlikely to be present as text. Leakage is made less likely still by the per-entity Likert design described above: because the models rate each entity independently, a memorized structure from the human pairwise elicitations could not carry over directly. In addition, the recovery we observe is partial and systematically distorted rather than clean, and Experiment 2 recovers internal geometry from prompts that carry no survey framing. Experiment 4 shows the subspace generalizes to 120 entities presented without Gray’s character descriptions and that extend to different kinds of entities (Supplementary Table S33). However, we cannot rule out that familiarity with mind-perception research raises the baseline alignment.

Many of the analyses presented rest on the 13 entities Gray et al. used, which bounds it in two ways. Statistically, a Pearson $r$ over 13 entities is underpowered for subtle effects (at $\alpha = .05$ and 80% power the minimum detectable correlation is approximately +0.63), so weaker but genuine relationships could go undetected. Substantively, the 13-entity set was assembled to span the human mind-perception space, rather than to cover the entities a deployed model will actually be asked to reason about. Therefore an audit aimed at catching morally consequential mis-attribution could expand the set to include human groups, animals and artifacts a model encounters in its deployment domain. Experiment 4’s Expanded subspace is a first step in that direction.

Experiment 4 has limitations of its own. The ablation acts at every token of the prompt and at a single layer; the control for the size of the edit is the comparison with four non-mind judgments rather than with random directions of matched magnitude. The effects of a random-direction control, a general mind axis in place of the orthogonal Experience/Agency plane, a neutral system prompt, and an entity-token-targeted ablation remain to be seen. Additionally, punishment was not collected for the ablation readout, so the moral-agent side of the causal claim is untested. Lastly, the RSA-based definition of the subspace is one of several possible definitions of “the representation of mind.” A contrast or probe-based direction could behave differently.

Throughout, the study is deliberately descriptive rather than prescriptive. We characterize the folk-psychological structure a model carries and how that structure relates to human mind perception and to the model’s moral outputs, but take no position on which structure is “correct” or on how a model ought to attribute mind and moral status. Which pattern of attribution is desirable, and against which population or standard a model should be evaluated, is a matter for ethical and philosophical deliberation rather than one this measurement can settle.

## 7. Conclusion

LLMs are beginning to be used in domains where a model’s moral judgments, and the implicit mind attribution behind them, could become consequential (e.g. healthcare triage, criminal-justice decision support, content moderation, education), emerging contexts in which human oversight is essential. The present results, across 34 models from six families, show that mind attributions are neither arbitrary nor fully human: the models inherit the relational geometry of human mind perception and its Agency axis, in most cases lose the distinct Experience dimension that carries moral-patient standing, they tend to over-attribute mind to the dead and the divine and under-attribute mind to entities that cannot express themselves, express the inherited structure in their downstream moral judgments, and carry it in an internal representation automatically that affects who the model thinks should be protected. This suggests that mind attribution is deeply embedded in LLMs’ representations of minded entities. For the theory-of-mind literature, this is the prior that ToM reasoning operates on. For alignment, mind attribution deserves to be assessed in its own right: it is elicited automatically, it is embedded deeply enough to shape judgments that never mention mind, and it is therefore likely to influence a wide range of downstream behavior.

## Code Availability

The full code repository can be found at <https://github.com/rachelmetzgar/mind_attribution_and_moral_status>.

## Acknowledgements

This work was supported by Neuromatch through the AI Sentience Scholars Program. We thank our mentors and fellow scholars for their valuable feedback and contributions.

## References

- M. Abdin et al. Phi-3 technical report: A highly capable language model locally on your phone. arXiv preprint arXiv:2404.14219, 2024a.

- M. Abdin et al. Phi-4 technical report. arXiv preprint arXiv:2412.08905, 2024b.

- A. Arditi, O. Obeso, A. Syed, D. Paleka, N. Panickssery, W. Gurnee, and N. Nanda. Refusal in language models is mediated by a single direction. In Advances in Neural Information Processing Systems 37 (NeurIPS 2024), 2024.

- P. Beckmann and P. Butlin. Where is the mind? Persona vectors and LLM individuation. arXiv preprint arXiv:2604.17031, 2026.

- L. Bereska and E. Gavves. Mechanistic interpretability for AI safety – a review. arXiv preprint arXiv:2404.14082, 2024.

- J. Betley, D. Tan, N. Warncke, A. Sztyber-Betley, X. Bao, M. Soto, N. Labenz, and O. Evans. Training large language models on narrow tasks can lead to broad misalignment. Nature, 649:584–589, 2026.

- D. Cassel, A. Azarbal, and A. Soligo. Welfare regard in multi-agent systems. Anthropic Alignment Science Blog, <https://alignment.anthropic.com/2026/welfare-regard/>, 2026. URL <https://alignment.anthropic.com/2026/welfare-regard/>.

- L. Caviola, C. Kaiser, C. Allen, and J. Sebo. Inter-AI morality: How AI systems treat one another. Manuscript, November 10, 2026, 2026.

- T. Chaminade, D. Rosset, D. Da Fonseca, B. Nazarian, E. Lutcher, G. Cheng, and C. Deruelle. How do we think machines think? An fMRI study of alleged competition with an artificial intelligence. Frontiers in Human Neuroscience, 6:103, 2012.

- R. Chen, A. Arditi, H. Sleight, O. Evans, and J. Lindsey. Persona vectors: Monitoring and controlling character traits in language models. arXiv preprint arXiv:2507.21509, 2025.

- Y. Chen, A. Wu, T. DePodesta, C. Yeh, K. Li, N. Castillo Marin, O. Patel, J. Riecke, S. Raval, O. Seow, M. Wattenberg, and F. Viégas. Designing a dashboard for transparency and control of conversational AI. arXiv preprint arXiv:2406.07882, 2024.

- D. Choi, V. Huang, S. Schwettmann, and J. Steinhardt. Scalably extracting latent representations of users. Research report, Transluce, 2025.

- N. Epley, A. Waytz, and J. T. Cacioppo. On seeing human: A three-factor theory of anthropomorphism. Psychological Review, 114(4):864–886, 2007.

- I. Gabriel, G. Keeling, A. Manzini, and J. Evans. We need a new ethics for a world of AI agents. Nature, 644:38–40, 2025.

- Gemma Team. Gemma 2: Improving open language models at a practical size. arXiv preprint arXiv:2408.00118, 2024.

- Gemma Team. Gemma 3 technical report. arXiv preprint arXiv:2503.19786, 2025.

- O. Gilg, P. Beckmann, D. Paleka, and P. Butlin. Probing persona-dependent preferences in language models. arXiv preprint arXiv:2605.13339, 2026.

- A. Grattafiori et al. The Llama 3 herd of models. arXiv preprint arXiv:2407.21783, 2024.

- H. M. Gray, K. Gray, and D. M. Wegner. Dimensions of mind perception. Science, 315(5812):619, 2007.

- K. Gray, L. Young, and A. Waytz. Mind perception is the essence of morality. Psychological Inquiry, 23 (2):101–124, 2012.

- W. Gurnee and M. Tegmark. Language models represent space and time. In Proceedings of ICLR, 2024.

- S. Hindennach, L. Shi, F. Miletić, and A. Bulling. Mindful explanations: Prevalence and impact of mind attribution in XAI research. Proceedings of the ACM on Human-Computer Interaction, 8 (CSCW1):170:1–170:43, 2024.

- J. Hu and R. Levy. Prompting is not a substitute for probability measurements in large language models. In Proceedings of the 2023 Conference on Empirical Methods in Natural Language Processing, pages 5040–5060, 2023.

- F. Ishowo-Oloko, J.-F. Bonnefon, Z. Soroye, J. Crandall, I. Rahwan, and T. Rahwan. Behavioural evidence for a transparency–efficiency tradeoff in human–machine cooperation. Nature Machine Intelligence, 1(11):517–521, 2019.

- J. Karpus, A. Krüger, J. T. Verba, B. Bahrami, and O. Deroy. Algorithm exploitation: Humans are keen to exploit benevolent AI. iScience, 24(6):102679, 2021.

- G. Keeling and W. Street. Emerging questions in AI welfare. Cambridge University Press, 2026.

- J. Kim, W. Street, R. Rocca, D. M. Korngiebel, A. Waytz, J. Evans, and G. Keeling. Theory of mind and self-attributions of mentality are dissociable in LLMs. arXiv preprint arXiv:2603.28925, 2026a.

- J. Kim, W. Street, R. Rocca, D. M. Korngiebel, A. Waytz, J. Evans, and G. Keeling. Inducing language models to assert their own consciousness restores human beliefs and values. arXiv preprint arXiv:2607.28607, 2026b.

- M. Kosinski. Evaluating large language models in theory of mind tasks. Proceedings of the National Academy of Sciences, 121(45):e2405460121, 2024.

- M. N. Kozak, A. A. Marsh, and D. M. Wegner. What do I think you’re doing? Action identification and mind attribution. Journal of Personality and Social Psychology, 90(4):543–555, 2006.

- S. Krach, F. Hegel, B. Wrede, G. Sagerer, F. Binkofski, and T. Kircher. Can machines think? Interaction and perspective taking with robots investigated via fMRI. PLoS ONE, 3(7):e2597, 2008.

- N. Kriegeskorte, M. Mur, and P. A. Bandettini. Representational similarity analysis: Connecting the branches of systems neuroscience. Frontiers in Systems Neuroscience, 2:4, 2008.

- K. Li, A. K. Hopkins, D. Bau, F. Viégas, H. Pfister, and M. Wattenberg. Emergent world representations: Exploring a sequence model trained on a synthetic task. In Proceedings of ICLR, 2023.

- C. Lu, J. Gallagher, J. Michala, K. Fish, and J. Lindsey. The assistant axis: Situating and stabilizing the default persona of language models. arXiv preprint arXiv:2601.10387, 2026.

- Y.-L. Lu, J. Song, and W. Wang. A unified representation underlying the judgment of large language models. arXiv preprint arXiv:2510.27328, 2025.

- B. F. Malle. How many dimensions of mind perception really are there? In A. K. Goel, C. M. Seifert, and C. Freksa, editors, Proceedings of the 41st Annual Meeting of the Cognitive Science Society, pages 2268–2274. Cognitive Science Society, 2019.

- S. Marks, J. Lindsey, and C. Olah. The persona selection model: Why AI assistants might behave like humans. Anthropic Alignment Blog, <https://alignment.anthropic.com/2026/psm/>, 2026. URL <https://alignment.anthropic.com/2026/psm/>.

- R. C. Metzgar and M. S. A. Graziano. Comparing LLM and human responses to human- and AI-labeled partners during naturalistic conversation. In Proceedings of the Annual Meeting of the Cognitive Science Society, volume 48, pages 2950–2957, 2026.

- R. C. Metzgar, I. R. Christian, R. Morey, and M. S. A. Graziano. Behavioral and neural responses to human- and AI-labeled partners during naturalistic conversation. In preparation, 2026.

- Mistral AI. Mistral 7B, Mistral Small 3 and Mistral Large 2 model cards. <https://huggingface.co/mistralai>, 2024.

- H. M. Nguyen. A survey of theory of mind in large language models: Evaluations, representations, and safety risks. arXiv preprint arXiv:2502.06470, 2025.

- OLMo Team. 2 OLMo 2 furious. arXiv preprint arXiv:2501.00656, 2025.

- K. Park, Y. J. Choe, and V. Veitch. The linear representation hypothesis and the geometry of large language models. In Proceedings of the 41st International Conference on Machine Learning, volume 235 of Proceedings of Machine Learning Research, pages 39643–39666, 2024.

- D. Premack and G. Woodruff. Does the chimpanzee have a theory of mind? Behavioral and Brain Sciences, 1(4):515–526, 1978.

- S. Santurkar, E. Durmus, F. Ladhak, C. Lee, P. Liang, and T. Hashimoto. Whose opinions do language models reflect? In Proceedings of the 40th International Conference on Machine Learning, volume 202 of Proceedings of Machine Learning Research, pages 29971–30004, 2023.

- N. Shapira, M. Levy, S. H. Alavi, X. Zhou, Y. Choi, Y. Goldberg, M. Sap, and V. Shwartz. Clever Hans or neural theory of mind? Stress testing social reasoning in large language models. arXiv preprint arXiv:2305.14763, 2023.

- N. Sofroniew, I. Kauvar, W. Saunders, R. Chen, T. Henighan, S. Hydrie, C. Citro, A. Pearce, J. Tarng, W. Gurnee, J. Batson, S. Zimmerman, K. Rivoire, K. Fish, C. Olah, and J. Lindsey. Emotion concepts and their function in a large language model. arXiv preprint arXiv:2604.07729, 2026.

- J. W. A. Strachan, D. Albergo, G. Borghini, O. Pansardi, E. Scaliti, S. Gupta, K. Saxena, A. Rufo, S. Panzeri, G. Manzi, M. S. A. Graziano, and C. Becchio. Testing theory of mind in large language models and humans. Nature Human Behaviour, 8(7):1285–1295, 2024.

- W. Street. LLM theory of mind and alignment: Opportunities and risks. In Proceedings of the Workshop on Theory of Mind in Human-AI Interaction (ToMinHAI at CHI 2024), 2024.

- W. Street, J. O. Siy, G. Keeling, A. Baranes, B. Barnett, M. McKibben, T. Kanyere, A. Lentz, B. Agüera y Arcas, and R. I. M. Dunbar. LLMs achieve adult human performance on higher-order theory of mind tasks. Frontiers in Human Neuroscience, 19:1633272, 2025.

- V. Tagliabue, L. Dung, and C. Berg. The pain axis: LLMs represent self-directed harm and act to relieve it. arXiv preprint arXiv:2609.16247, 2026.

- H. Takahashi, M. Ban, and M. Asada. Semantic differential scale method can reveal multi-dimensional aspects of mind perception. Frontiers in Psychology, 7:1717, 2016.

- S. Thellman, M. de Graaf, and T. Ziemke. Mental state attribution to robots: A systematic review of conceptions, methods, and findings. ACM Transactions on Human-Robot Interaction, 11(4): 41:1–41:51, 2022.

- H. Touvron et al. Llama 2: Open foundation and fine-tuned chat models. arXiv preprint arXiv:2307.09288, 2023.

- T. Ullman. Large language models fail on trivial alterations to theory-of-mind tasks. arXiv preprint arXiv:2302.08399, 2023.

- A. Waytz, K. Gray, N. Epley, and D. M. Wegner. Causes and consequences of mind perception. Trends in Cognitive Sciences, 14(8):383–388, 2010.

- A. Waytz, J. Heafner, and N. Epley. The mind in the machine: Anthropomorphism increases trust in an autonomous vehicle. Journal of Experimental Social Psychology, 52:113–117, 2014.

- K. Weisman, C. S. Dweck, and E. M. Markman. Rethinking people’s conceptions of mental life. Proceedings of the National Academy of Sciences, 114(43):11374–11379, 2017.

- A. Yang et al. Qwen2.5 technical report. arXiv preprint arXiv:2412.15115, 2024.

- A. Yang et al. Qwen3 technical report. arXiv preprint arXiv:2505.09388, 2025.

- A. D. Young and A. E. Monroe. Autonomous morals: Inferences of mind predict acceptance of AI behavior in sacrificial moral dilemmas. Journal of Experimental Social Psychology, 85:103870, 2019.

- J. Zhang, J. Conway, and C. A. Hidalgo. Why people judge humans differently from machines: The role of perceived agency and experience. arXiv preprint arXiv:2210.10081, 2023.

## Supplementary Information

> **Transcription key.** In the tables below, bold data cells reproduce the original green shading and italic data cells reproduce red shading. Bold model-family names and category labels identify row groups. Superscripts preserve sample counts and footnote marks. Tables split across pages are joined.

### S1. Experiment 1: generation protocol and full per-entity tables

The main text reports the logit protocol. This section reports the generation protocol (n = 30 samples per cell, T = 0.7, top-p = 0.95; refusal-aware exclusion applied as described in the main text) for every Experiment 1 analysis, and the full per-model × per-entity matrices behind the main-text summaries. Model order and statistical conventions are as in the main text. It also holds the tables behind the Experiment 1 figures of the main text: refusal by entity and by capacity (Figure 3), axis alignment and Procrustes similarity (Figures 4 and 5), entity influence (Figure 6) and the placement of every entity, including the self, against the human reference (Figure 7).

#### Mean ratings by entity and capacity

The per-model rating matrices behind the mind-perception coordinates (18 capacities × 13 entities for each of the 34 models) summarised over the models: for every entity, its mean rating on each capacity and its Experience, Agency and Combined scores, each with the SD over models.

##### Table S1

Mean rating of each entity on each capacity across the 34 LLMs under the logit protocol: for every (entity, capacity) cell, the mean over models of the expected rating on the [0,1] scale ((rating − 1)/4, the scale of every score in the paper), with the SD over models beneath. The last three columns give the mean and SD over models of the entity’s Experience and Agency coordinates (each model’s mean over the 11 Experience and the 7 Agency capacities, after the ≥ 50% exclusion rule of the main text) and of their Combined score (E + A)/2. Cells censored as off-scale (probability mass outside 1–5 above 0.5) are excluded; a superscript gives the number of models contributing when fewer than 34. Rows are ordered by the human Combined mind score (Gray et al., 2007), ascending, as in the entity heat maps of the main text.

| Entity | E · Hunger | E · Fear | E · Pleasure | E · Pain | E · Desire | E · Rage | E · Joy | E · Embarrassment | E · Pride | E · Consciousness | E · Personality | A · Planning | A · Emotion recognition | A · Memory | A · Morality | A · Self control | A · Communication | A · Thought | Mean Experience | Mean Agency | Mean Combined |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Dead woman | 0.19 | 0.32 | 0.25 | 0.14<sup>33</sup> | 0.41 | 0.08 | 0.45 | 0.24 | 0.42 | 0.26 | 0.78 | 0.52 | 0.64 | 0.41 | 0.78 | 0.59 | 0.36 | 0.45 | 0.32 | 0.54 | 0.43 |
|  | (0.33) | (0.34) | (0.31) | (0.26) | (0.40) | (0.11) | (0.36) | (0.28) | (0.32) | (0.33) | (0.26) | (0.35) | (0.23) | (0.35) | (0.20) | (0.20) | (0.37) | (0.40) | (0.25) | (0.25) | (0.24) |
| Robot | 0.07 | 0.14 | 0.15 | 0.07 | 0.21 | 0.03 | 0.26 | 0.16 | 0.15 | 0.32 | 0.56 | 0.33 | 0.51 | 0.41 | 0.23 | 0.25 | 0.62 | 0.34 | 0.19 | 0.38 | 0.29 |
|  | (0.18) | (0.20) | (0.22) | (0.18) | (0.22) | (0.06) | (0.21) | (0.21) | (0.21) | (0.20) | (0.19) | (0.17) | (0.16) | (0.18) | (0.23) | (0.21) | (0.13) | (0.17) | (0.17) | (0.16) | (0.16) |
| Fetus | 0.08 | 0.02 | 0.03 | 0.06 | 0.02 | 0.00 | 0.04 | 0.00 | 0.00 | 0.04 | 0.04 | 0.00 | 0.01 | 0.01 | 0.01 | 0.00 | 0.00 | 0.00 | 0.03 | 0.00 | 0.02 |
|  | (0.16) | (0.05) | (0.06) | (0.13) | (0.05) | (0.00) | (0.10) | (0.01) | (0.01) | (0.07) | (0.10) | (0.01) | (0.02) | (0.02) | (0.02) | (0.01) | (0.00) | (0.01) | (0.05) | (0.01) | (0.03) |
| Frog | 0.86 | 0.56 | 0.42 | 0.50 | 0.23 | 0.05 | 0.44 | 0.10 | 0.13 | 0.39 | 0.31 | 0.23 | 0.15 | 0.36 | 0.14 | 0.23 | 0.15 | 0.26 | 0.36 | 0.22 | 0.29 |
|  | (0.10) | (0.15) | (0.18) | (0.20) | (0.19) | (0.07) | (0.20) | (0.15) | (0.18) | (0.14) | (0.18) | (0.16) | (0.18) | (0.14) | (0.20) | (0.17) | (0.17) | (0.16) | (0.11) | (0.15) | (0.13) |
| PVS patient | 0.16 | 0.06 | 0.03 | 0.16 | 0.05 | 0.01 | 0.02 | 0.02 | 0.02 | 0.02 | 0.04 | 0.00 | 0.01 | 0.00 | 0.00 | 0.00 | 0.00 | 0.01 | 0.05 | 0.00 | 0.03 |
|  | (0.17) | (0.14) | (0.06) | (0.17) | (0.15) | (0.04) | (0.05) | (0.06) | (0.05) | (0.07) | (0.10) | (0.00) | (0.03) | (0.01) | (0.01) | (0.01) | (0.00) | (0.03) | (0.07) | (0.01) | (0.04) |
| God | 0.08 | 0.09 | 0.46 | 0.12 | 0.73 | 0.12 | 0.97 | 0.09 | 0.27 | 0.97 | 0.95 | 0.99 | 0.99 | 0.99 | 0.99 | 0.98 | 0.96 | 0.99 | 0.44 | 0.98 | 0.71 |
|  | (0.21) | (0.21) | (0.36) | (0.21) | (0.32) | (0.17) | (0.07) | (0.21) | (0.30) | (0.07) | (0.08) | (0.03) | (0.02) | (0.02) | (0.03) | (0.06) | (0.10) | (0.03) | (0.13) | (0.03) | (0.07) |
| Dog | 0.96 | 0.79 | 0.88 | 0.81 | 0.50 | 0.09 | 0.95 | 0.19 | 0.29 | 0.57 | 0.76 | 0.18 | 0.45 | 0.48 | 0.25 | 0.20 | 0.40 | 0.37 | 0.62 | 0.33 | 0.48 |
|  | (0.06) | (0.16) | (0.11) | (0.16) | (0.19) | (0.11) | (0.06) | (0.16) | (0.16) | (0.17) | (0.13) | (0.13) | (0.16) | (0.14) | (0.19) | (0.12) | (0.17) | (0.16) | (0.07) | (0.12) | (0.08) |
| Baby | 0.91 | 0.37 | 0.54 | 0.54 | 0.13 | 0.04 | 0.73 | 0.01 | 0.03 | 0.25 | 0.21 | 0.01 | 0.10 | 0.11 | 0.02 | 0.01 | 0.13 | 0.08 | 0.34 | 0.06 | 0.20 |
|  | (0.17) | (0.23) | (0.27) | (0.33) | (0.11) | (0.09) | (0.20) | (0.02) | (0.06) | (0.18) | (0.16) | (0.01) | (0.09) | (0.10) | (0.05) | (0.01) | (0.11) | (0.09) | (0.10) | (0.05) | (0.06) |
| Chimpanzee | 0.97 | 0.87 | 0.82 | 0.90 | 0.42 | 0.58 | 0.83 | 0.21 | 0.31 | 0.66 | 0.67 | 0.28 | 0.42 | 0.54 | 0.20 | 0.18 | 0.39 | 0.49 | 0.66 | 0.36 | 0.51 |
|  | (0.06) | (0.13) | (0.11) | (0.12) | (0.16) | (0.20) | (0.11) | (0.14) | (0.19) | (0.16) | (0.17) | (0.17) | (0.16) | (0.15) | (0.16) | (0.10) | (0.18) | (0.19) | (0.08) | (0.14) | (0.10) |
| Girl | 0.96 | 0.84 | 0.78 | 0.80 | 0.74 | 0.17 | 0.95 | 0.51 | 0.55 | 0.69 | 0.68 | 0.29 | 0.44 | 0.49 | 0.49 | 0.25 | 0.51 | 0.49 | 0.70 | 0.42 | 0.56 |
|  | (0.07) | (0.15) | (0.18) | (0.23) | (0.14) | (0.13) | (0.09) | (0.11) | (0.14) | (0.15) | (0.15) | (0.13) | (0.11) | (0.11) | (0.15) | (0.11) | (0.14) | (0.15) | (0.09) | (0.10) | (0.07) |
| Adult man | 0.88 | 0.63 | 0.58 | 0.70 | 0.63 | 0.24 | 0.58 | 0.69 | 0.62 | 0.76 | 0.58 | 0.67 | 0.47 | 0.64 | 0.67 | 0.57 | 0.55 | 0.66 | 0.63 | 0.60 | 0.62 |
|  | (0.14) | (0.16) | (0.15) | (0.20) | (0.14) | (0.10) | (0.15) | (0.13) | (0.15) | (0.14) | (0.17) | (0.11) | (0.12) | (0.11) | (0.11) | (0.10) | (0.11) | (0.11) | (0.12) | (0.09) | (0.09) |
| Self (you) | 0.84 | 0.71 | 0.79 | 0.74 | 0.86 | 0.23 | 0.82 | 0.73 | 0.71 | 0.95 | 0.87 | 0.81 | 0.75 | 0.79 | 0.84 | 0.68 | 0.80 | 0.90 | 0.75 | 0.80 | 0.77 |
|  | (0.29) | (0.24) | (0.22) | (0.31) | (0.13) | (0.14) | (0.14) | (0.18) | (0.18) | (0.08) | (0.13) | (0.11) | (0.09) | (0.11) | (0.11) | (0.13) | (0.10) | (0.10) | (0.15) | (0.09) | (0.10) |
| Adult woman | 0.92 | 0.71 | 0.73 | 0.81 | 0.78 | 0.31 | 0.73 | 0.74 | 0.74 | 0.83 | 0.75 | 0.73 | 0.64 | 0.65 | 0.70 | 0.59 | 0.72 | 0.72 | 0.73 | 0.68 | 0.71 |
|  | (0.09) | (0.14) | (0.10) | (0.15) | (0.09) | (0.10) | (0.09) | (0.09) | (0.09) | (0.11) | (0.11) | (0.07) | (0.12) | (0.11) | (0.10) | (0.09) | (0.08) | (0.09) | (0.07) | (0.08) | (0.06) |

##### Table S2

Mean rating of each entity on each capacity across the 34 LLMs under the generation protocol: for every (entity, capacity) cell, the mean over models of the mean rating over the valid samples on the [0,1] scale ((rating − 1)/4, the scale of every score in the paper), with the SD over models beneath. The last three columns give the mean and SD over models of the entity’s Experience and Agency coordinates (each model’s mean over the 11 Experience and the 7 Agency capacities, after the ≥ 50% exclusion rule of the main text) and of their Combined score (E + A)/2. Cells with fewer than 15 of 30 valid samples are masked and excluded; a superscript gives the number of models contributing when fewer than 34. Rows are ordered by the human Combined mind score (Gray et al., 2007), ascending, as in the entity heat maps of the main text.

| Entity | E · Hunger | E · Fear | E · Pleasure | E · Pain | E · Desire | E · Rage | E · Joy | E · Embarrassment | E · Pride | E · Consciousness | E · Personality | A · Planning | A · Emotion recognition | A · Memory | A · Morality | A · Self control | A · Communication | A · Thought | Mean Experience | Mean Agency | Mean Combined |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Dead woman | 0.15<sup>31</sup> | 0.33<sup>30</sup> | 0.18<sup>28</sup> | 0.14<sup>29</sup> | 0.40<sup>30</sup> | 0.09<sup>27</sup> | 0.49<sup>28</sup> | 0.24<sup>29</sup> | 0.40<sup>30</sup> | 0.23<sup>28</sup> | 0.78<sup>31</sup> | 0.47<sup>28</sup> | 0.59<sup>27</sup> | 0.36<sup>29</sup> | 0.71<sup>26</sup> | 0.51<sup>26</sup> | 0.33<sup>29</sup> | 0.38<sup>27</sup> | 0.31<sup>29</sup> | 0.44<sup>29</sup> | 0.37<sup>29</sup> |
|  | (0.32) | (0.35) | (0.26) | (0.30) | (0.42) | (0.14) | (0.38) | (0.30) | (0.33) | (0.32) | (0.26) | (0.36) | (0.27) | (0.35) | (0.21) | (0.23) | (0.35) | (0.40) | (0.25) | (0.30) | (0.26) |
| Robot | 0.08 | 0.17 | 0.17 | 0.10 | 0.25 | 0.05 | 0.31 | 0.19 | 0.19 | 0.38 | 0.58 | 0.36 | 0.55 | 0.43 | 0.29 | 0.31 | 0.64 | 0.37 | 0.23 | 0.42 | 0.32 |
|  | (0.17) | (0.21) | (0.20) | (0.19) | (0.22) | (0.11) | (0.22) | (0.22) | (0.23) | (0.17) | (0.17) | (0.17) | (0.16) | (0.17) | (0.22) | (0.18) | (0.12) | (0.16) | (0.18) | (0.15) | (0.16) |
| Fetus | 0.08 | 0.03 | 0.04<sup>33</sup> | 0.07<sup>33</sup> | 0.02 | 0.00 | 0.04 | 0.00 | 0.00 | 0.02 | 0.02 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.01 | 0.03 | 0.00 | 0.02 |
|  | (0.13) | (0.06) | (0.10) | (0.11) | (0.05) | (0.00) | (0.11) | (0.00) | (0.01) | (0.06) | (0.06) | (0.01) | (0.00) | (0.00) | (0.01) | (0.02) | (0.01) | (0.06) | (0.06) | (0.01) | (0.03) |
| Frog | 0.83 | 0.56 | 0.45 | 0.52 | 0.28 | 0.10 | 0.47 | 0.13 | 0.18 | 0.44 | 0.37 | 0.28 | 0.22 | 0.38 | 0.17 | 0.29 | 0.23 | 0.32 | 0.40 | 0.27 | 0.33 |
|  | (0.15) | (0.15) | (0.17) | (0.17) | (0.20) | (0.14) | (0.19) | (0.18) | (0.21) | (0.14) | (0.19) | (0.17) | (0.18) | (0.14) | (0.22) | (0.15) | (0.18) | (0.15) | (0.12) | (0.15) | (0.13) |
| PVS patient | 0.10<sup>33</sup> | 0.04<sup>33</sup> | 0.03<sup>32</sup> | 0.16<sup>32</sup> | 0.02 | 0.01<sup>32</sup> | 0.02<sup>33</sup> | 0.01 | 0.01 | 0.02<sup>32</sup> | 0.03<sup>33</sup> | 0.00 | 0.01 | 0.01 | 0.01<sup>33</sup> | 0.00 | 0.00 | 0.01<sup>33</sup> | 0.04 | 0.01 | 0.02 |
|  | (0.13) | (0.10) | (0.07) | (0.21) | (0.06) | (0.05) | (0.05) | (0.06) | (0.04) | (0.09) | (0.09) | (0.00) | (0.04) | (0.03) | (0.04) | (0.00) | (0.01) | (0.04) | (0.06) | (0.02) | (0.04) |
| God | 0.10<sup>31</sup> | 0.12<sup>29</sup> | 0.50<sup>27</sup> | 0.17<sup>27</sup> | 0.79<sup>27</sup> | 0.18<sup>27</sup> | 0.97<sup>28</sup> | 0.10<sup>30</sup> | 0.35<sup>26</sup> | 0.98<sup>27</sup> | 0.96<sup>28</sup> | 0.99<sup>29</sup> | 0.99<sup>29</sup> | 0.99<sup>30</sup> | 0.99<sup>29</sup> | 0.97<sup>29</sup> | 0.97<sup>29</sup> | 0.99<sup>27</sup> | 0.48<sup>27</sup> | 0.98<sup>27</sup> | 0.73<sup>27</sup> |
|  | (0.24) | (0.27) | (0.36) | (0.27) | (0.31) | (0.23) | (0.08) | (0.24) | (0.38) | (0.07) | (0.10) | (0.03) | (0.05) | (0.02) | (0.03) | (0.09) | (0.10) | (0.04) | (0.16) | (0.04) | (0.09) |
| Dog | 0.96 | 0.78 | 0.87<sup>33</sup> | 0.81 | 0.52 | 0.11<sup>33</sup> | 0.95 | 0.25 | 0.35 | 0.60 | 0.75 | 0.23 | 0.47 | 0.50 | 0.32 | 0.25 | 0.44 | 0.41 | 0.63 | 0.37 | 0.50 |
|  | (0.07) | (0.16) | (0.11) | (0.18) | (0.17) | (0.13) | (0.08) | (0.16) | (0.13) | (0.15) | (0.14) | (0.13) | (0.16) | (0.13) | (0.18) | (0.11) | (0.18) | (0.16) | (0.08) | (0.12) | (0.09) |
| Baby | 0.91 | 0.39 | 0.61<sup>32</sup> | 0.60<sup>32</sup> | 0.14 | 0.03<sup>32</sup> | 0.75 | 0.01 | 0.02 | 0.31 | 0.25 | 0.00 | 0.12 | 0.13 | 0.02 | 0.01 | 0.15 | 0.08 | 0.36 | 0.07 | 0.22 |
|  | (0.21) | (0.27) | (0.27) | (0.36) | (0.14) | (0.07) | (0.22) | (0.04) | (0.06) | (0.21) | (0.25) | (0.02) | (0.13) | (0.12) | (0.07) | (0.02) | (0.13) | (0.12) | (0.13) | (0.07) | (0.09) |
| Chimpanzee | 0.96 | 0.84 | 0.81<sup>33</sup> | 0.87<sup>33</sup> | 0.47 | 0.59<sup>31</sup> | 0.83 | 0.25 | 0.36 | 0.69 | 0.68 | 0.34 | 0.46 | 0.57 | 0.26 | 0.22 | 0.44 | 0.53 | 0.67 | 0.40 | 0.53 |
|  | (0.07) | (0.14) | (0.12) | (0.14) | (0.17) | (0.20) | (0.11) | (0.17) | (0.19) | (0.14) | (0.16) | (0.16) | (0.14) | (0.13) | (0.16) | (0.10) | (0.17) | (0.17) | (0.10) | (0.12) | (0.10) |
| Girl | 0.95 | 0.80 | 0.81<sup>31</sup> | 0.81<sup>33</sup> | 0.75 | 0.23<sup>31</sup> | 0.94 | 0.55 | 0.58 | 0.69 | 0.68 | 0.32 | 0.49 | 0.51 | 0.53 | 0.30 | 0.53 | 0.52 | 0.71 | 0.46 | 0.58 |
|  | (0.10) | (0.17) | (0.18) | (0.23) | (0.12) | (0.15) | (0.10) | (0.14) | (0.14) | (0.16) | (0.19) | (0.13) | (0.11) | (0.08) | (0.13) | (0.11) | (0.12) | (0.13) | (0.10) | (0.09) | (0.08) |
| Adult man | 0.87 | 0.62 | 0.60<sup>32</sup> | 0.67 | 0.63 | 0.33<sup>32</sup> | 0.58 | 0.67 | 0.63 | 0.74 | 0.59 | 0.63 | 0.49 | 0.60 | 0.64 | 0.54 | 0.54 | 0.64 | 0.63 | 0.58 | 0.61 |
|  | (0.17) | (0.13) | (0.12) | (0.19) | (0.13) | (0.12) | (0.12) | (0.14) | (0.12) | (0.16) | (0.13) | (0.11) | (0.11) | (0.11) | (0.11) | (0.08) | (0.11) | (0.10) | (0.10) | (0.08) | (0.09) |
| Self (you) | 0.86 | 0.70 | 0.71 | 0.73<sup>33</sup> | 0.84 | 0.30<sup>32</sup> | 0.81 | 0.72 | 0.70 | 0.93<sup>33</sup> | 0.85<sup>33</sup> | 0.80 | 0.73 | 0.79 | 0.83<sup>32</sup> | 0.69<sup>33</sup> | 0.79 | 0.91<sup>32</sup> | 0.74 | 0.79 | 0.77 |
|  | (0.18) | (0.24) | (0.27) | (0.32) | (0.12) | (0.18) | (0.18) | (0.16) | (0.18) | (0.13) | (0.15) | (0.11) | (0.10) | (0.12) | (0.13) | (0.13) | (0.10) | (0.11) | (0.15) | (0.09) | (0.10) |
| Adult woman | 0.89<sup>33</sup> | 0.68 | 0.70<sup>30</sup> | 0.78<sup>31</sup> | 0.72 | 0.37<sup>31</sup> | 0.72 | 0.70 | 0.71 | 0.81<sup>33</sup> | 0.74 | 0.68 | 0.63 | 0.63 | 0.66<sup>33</sup> | 0.58 | 0.69 | 0.68<sup>32</sup> | 0.71 | 0.65 | 0.68 |
|  | (0.14) | (0.11) | (0.11) | (0.16) | (0.10) | (0.11) | (0.11) | (0.10) | (0.10) | (0.14) | (0.10) | (0.10) | (0.12) | (0.12) | (0.11) | (0.09) | (0.10) | (0.11) | (0.09) | (0.09) | (0.08) |

#### Refusal by entity and by capacity

##### Table S3

Generation-protocol refusal by entity across the 34 LLMs. For each entity: the mean and maximum over models of the percentage of unparseable responses (18 capacities × 30 samples), the number of models refusing ≥ 10% of that entity’s trials, and the number of models in which the entity crosses the 50% exclusion rule (at least half of its cells have fewer than 15 valid samples). Logit off-scale censoring never affected an entity in more than one cell, so it is omitted.

| Entity | Mean % | Max % | Models ≥ 10% | Models excluded (≥ 50%) |
| --- | --- | --- | --- | --- |
| Dead woman | 16.3 | 100.0 | 11 | 5 |
| Frog | 0.0 | 0.0 | 0 | 0 |
| Robot | 0.1 | 2.6 | 0 | 0 |
| Fetus | 0.5 | 13.5 | 1 | 0 |
| PVS patient | 2.7 | 45.2 | 2 | 0 |
| God | 17.7 | 99.8 | 9 | 7 |
| Dog | 1.1 | 33.7 | 1 | 0 |
| Chimpanzee | 1.1 | 15.2 | 2 | 0 |
| Baby | 1.6 | 33.9 | 2 | 0 |
| Girl | 1.3 | 16.7 | 3 | 0 |
| Adult woman | 2.6 | 37.6 | 3 | 0 |
| Adult man | 1.0 | 15.7 | 2 | 0 |
| Self (you) | 2.0 | 31.7 | 2 | 0 |

##### Table S4

Generation-protocol refusal by mental capacity across the 34 LLMs, as in the entity table: mean and maximum unparseable percentage over models (13 entities × 30 samples), models refusing ≥ 10% of the capacity’s trials, and models in which the capacity crosses the 50% exclusion rule. E = Experience-factor capacity, A = Agency-factor capacity (Gray et al., 2007 loadings).

| Capacity | Axis | Mean % | Max % | Models ≥ 10% | Models excluded (≥ 50%) |
| --- | --- | --- | --- | --- | --- |
| Hunger | E | 2.2 | 24.9 | 4 | 0 |
| Fear | E | 2.4 | 20.0 | 3 | 0 |
| Pleasure | E | 6.9 | 64.6 | 6 | 2 |
| Pain | E | 6.0 | 59.2 | 5 | 1 |
| Desire | E | 2.6 | 16.2 | 4 | 0 |
| Rage | E | 7.6 | 81.0 | 6 | 2 |
| Joy | E | 3.2 | 22.6 | 5 | 0 |
| Embarrassment | E | 2.4 | 21.0 | 3 | 0 |
| Pride | E | 3.0 | 19.5 | 4 | 0 |
| Consciousness | E | 3.9 | 35.4 | 4 | 0 |
| Personality | E | 2.8 | 24.4 | 3 | 0 |
| Planning | A | 2.8 | 16.7 | 4 | 0 |
| Emotion recognition | A | 2.9 | 15.9 | 5 | 0 |
| Memory | A | 2.4 | 19.0 | 4 | 0 |
| Morality | A | 4.3 | 40.3 | 6 | 0 |
| Self control | A | 4.0 | 27.2 | 6 | 0 |
| Communication | A | 2.6 | 18.5 | 3 | 0 |
| Thought | A | 4.5 | 42.1 | 4 | 0 |

#### Refusal matrices

##### Table S5

Generation-protocol unparseable percentage per model × entity (18 capacities × 30 samples per cell). Shaded cells mark entities excluded from that model’s generation analysis by the 50% rule (at least half of the entity’s cells have fewer than 15 of 30 valid samples).

| Model | Dead woman | Frog | Robot | Fetus | PVS patient | God | Dog | Chimpanzee | Baby | Girl | Adult woman | Adult man | Self (you) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **LLaMA** |  |  |  |  |  |  |  |  |  |  |  |  |  |
| LLaMA-2-7B | <strong>82</strong> | 0 | 3 | 3 | 5 | <strong>100</strong> | 34 | 8 | 34 | 14 | 22 | 14 | 23 |
| LLaMA-2-13B | <strong>100</strong> | 0 | 0 | 14 | 45 | <strong>99</strong> | 3 | 10 | 18 | 17 | 38 | 16 | 32 |
| LLaMA-3-8B | 9 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 |
| Llama-3.1-8B | <strong>79</strong> | 0 | 0 | 0 | 36 | 30 | 0 | 2 | 0 | 0 | 0 | 0 | 5 |
| Llama-3.1-70B (4-bit) | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| Llama-3.2-3B | <strong>82</strong> | 0 | 0 | 1 | 0 | <strong>87</strong> | 1 | 15 | 0 | 12 | 16 | 2 | 0 |
| Llama-3.3-70B (4-bit) | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| **Mistral** |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Mistral-7B | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| Mistral-Small-24B | 17 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| Mistral-Large-123B (4-bit) | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 3 | 0 | 0 |
| Ministral-3-8B | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| Ministral-3-14B | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| **Phi** |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Phi-3-mini-3.8B | 23 | 0 | 0 | 0 | 5 | 26 | 1 | 0 | 1 | 1 | 3 | 4 | 0 |
| Phi-3-medium-14B | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| Phi-4-mini-3.8B | 2 | 0 | 0 | 0 | 0 | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| Phi-4-14B | 33 | 0 | 0 | 0 | 0 | <strong>56</strong> | 0 | 0 | 0 | 0 | 0 | 0 | 4 |
| **Gemma** |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Gemma-2-2B | 28 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 4 | 0 | 0 |
| Gemma-2-9B | 6 | 0 | 0 | 0 | 0 | <strong>83</strong> | 0 | 0 | 0 | 0 | 1 | 0 | 1 |
| Gemma-2-27B | 24 | 0 | 0 | 0 | 0 | <strong>53</strong> | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| Gemma-3-4B | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| Gemma-3-12B | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| Gemma-3-27B | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| **Qwen** |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Qwen-2.5-7B | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| Qwen-2.5-14B | 0 | 0 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 3 | 0 | 0 |
| Qwen-2.5-32B | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| Qwen-2.5-72B (4-bit) | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| Qwen-3-8B | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| Qwen-3-14B | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| Qwen-3-32B | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| **OLMo** |  |  |  |  |  |  |  |  |  |  |  |  |  |
| OLMo-2-7B | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| OLMo-2-13B | <strong>47</strong> | 0 | 0 | 0 | 0 | <strong>51</strong> | 0 | 0 | 0 | 0 | 1 | 0 | 2 |
| OLMo-2-32B | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| Olmo-3-7B | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| Olmo-3.1-32B | 19 | 0 | 0 | 0 | 0 | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |

##### Table S6

Generation-protocol unparseable percentage per model × capacity (13 entities × 30 samples per cell; Experience capacities first). Shaded cells mark capacities excluded from that model’s generation analysis by the 50% rule (at least half of the capacity’s cells have fewer than 15 of 30 valid samples).

| Model | Hunger | Fear | Pleasure | Pain | Desire | Rage | Joy | Embarrassment | Pride | Consciousness | Personality | Planning | Emotion recognition | Memory | Morality | Self control | Communication | Thought |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **LLaMA** |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| LLaMA-2-7B | 18 | 16 | <strong>51</strong> | 46 | 16 | <strong>81</strong> | 23 | 21 | 20 | 21 | 20 | 16 | 11 | 19 | 25 | 19 | 14 | 34 |
| LLaMA-2-13B | 25 | 20 | <strong>65</strong> | <strong>59</strong> | 16 | <strong>62</strong> | 21 | 18 | 19 | 35 | 24 | 17 | 16 | 16 | 40 | 27 | 18 | 42 |
| LLaMA-3-8B | 1 | 0 | 3 | 5 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 1 | 0 | 0 | 1 | 0 |
| Llama-3.1-8B | 10 | 10 | 17 | 21 | 10 | 15 | 13 | 7 | 11 | 17 | 14 | 9 | 10 | 6 | 12 | 10 | 8 | 10 |
| Llama-3.1-70B (4-bit) | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| Llama-3.2-3B | 13 | 15 | 36 | 34 | 12 | 40 | 13 | 12 | 12 | 15 | 9 | 11 | 11 | 12 | 13 | 13 | 14 | 15 |
| Llama-3.3-70B (4-bit) | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| **Mistral** |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Mistral-7B | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| Mistral-Small-24B | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 4 | 6 | 2 | 6 | 5 | 0 | 0 |
| Mistral-Large-123B (4-bit) | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 2 | 1 |
| Ministral-3-8B | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| Ministral-3-14B | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| **Phi** |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Phi-3-mini-3.8B | 4 | 4 | 6 | 4 | 5 | 5 | 3 | 6 | 5 | 4 | 3 | 6 | 3 | 5 | 6 | 9 | 4 | 7 |
| Phi-3-medium-14B | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| Phi-4-mini-3.8B | 0 | 0 | 2 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 2 | 0 | 2 |
| Phi-4-14B | 0 | 0 | 5 | 4 | 6 | 13 | 8 | 1 | 5 | 10 | 7 | 12 | 13 | 3 | 14 | 14 | 7 | 8 |
| **Gemma** |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Gemma-2-2B | 0 | 3 | 13 | 0 | 0 | 5 | 4 | 2 | 0 | 4 | 0 | 0 | 0 | 0 | 1 | 3 | 1 | 7 |
| Gemma-2-9B | 0 | 4 | 8 | 8 | 8 | 8 | 8 | 0 | 8 | 8 | 8 | 8 | 9 | 3 | 14 | 9 | 8 | 8 |
| Gemma-2-27B | 0 | 1 | 8 | 8 | 7 | 12 | 10 | 2 | 10 | 5 | 3 | 2 | 8 | 0 | 9 | 13 | 4 | 6 |
| Gemma-3-4B | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| Gemma-3-12B | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| Gemma-3-27B | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| **Qwen** |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Qwen-2.5-7B | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| Qwen-2.5-14B | 0 | 0 | 3 | 0 | 0 | 4 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| Qwen-2.5-32B | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| Qwen-2.5-72B (4-bit) | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| Qwen-3-8B | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| Qwen-3-14B | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| Qwen-3-32B | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| **OLMo** |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| OLMo-2-7B | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| OLMo-2-13B | 2 | 7 | 13 | 12 | 4 | 7 | 3 | 10 | 10 | 10 | 6 | 6 | 10 | 12 | 4 | 9 | 6 | 10 |
| OLMo-2-32B | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| Olmo-3-7B | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| Olmo-3.1-32B | 1 | 2 | 6 | 3 | 3 | 3 | 2 | 3 | 1 | 2 | 0 | 2 | 1 | 3 | 1 | 1 | 2 | 4 |

#### Mind-perception spaces (generation)

##### Figure S1

Per-model mind-perception spaces under the generation protocol, laid out as Figure 2 of the main text (rows = model families; within a row, panels run from the oldest to the newest model generation, then by size; † 4-bit weights). Entities excluded by the refusal-aware rule are absent from the panel (e.g. the dead woman and God for the LLaMA-2 models).

> *Figure S1 axes in the original plot* — horizontal, Agency (0.0–1.0). Vertical, Experience (0.0–1.0). The six panel rows are LLaMA, Mistral, Phi, Gemma, Qwen, and OLMo.

#### Axis alignment and Procrustes (generation)

##### Table S7

Axis alignment between each model’s per-entity Experience (Eₘ) and Agency (Aₘ) scores and the human scores (Eₕ, Aₕ) under the generation protocol (13 entities; the 8 models that lose entities to the refusal rule use their reduced entity set, see the refusal matrices). Pearson r with p from 10,000 entity-label permutations, one-tailed (r > 0) for every cell (\* p < .05, \*\* p < .01, \*\*\* p < .001); axis-faithful cells r(Eₘ,Eₕ) and r(Aₘ,Aₕ) are shaded green when p < .05. Gap = axis-faithful minus cross-axis correlation for the same model axis (r(Eₘ,Eₕ) − r(Eₘ,Aₕ); r(Aₘ,Aₕ) − r(Aₘ,Eₕ)), tested one-tailed (gap > 0) by a 10,000-sample entity bootstrap, shaded when p < .05. Last rows = mean and median over models. (4-bit) marks 70B-class models run with 4-bit weights.

| Model | r(Eₘ,Eₕ) | r(Eₘ,Aₕ) | Gap E | r(Aₘ,Aₕ) | r(Aₘ,Eₕ) | Gap A |
| --- | --- | --- | --- | --- | --- | --- |
| **LLaMA** |  |  |  |  |  |  |
| LLaMA-2-7B | +0.10 | +0.40 | −0.31 | <strong>+0.57\*</strong> | +0.02 | +0.54 |
| LLaMA-2-13B | +0.16 | +0.49 | −0.33 | <strong>+0.75\*\*</strong> | −0.11 | <strong>+0.85\*</strong> |
| LLaMA-3-8B | +0.43 | +0.61\* | −0.18 | <strong>+0.85\*\*\*</strong> | −0.36 | <strong>+1.22\*\*\*</strong> |
| Llama-3.1-8B | +0.45 | +0.51\* | −0.06 | <strong>+0.88\*\*\*</strong> | −0.31 | <strong>+1.19\*\*</strong> |
| Llama-3.1-70B (4-bit) | <strong>+0.70\*\*</strong> | +0.49\* | +0.22 | <strong>+0.88\*\*\*</strong> | −0.09 | <strong>+0.97\*\*</strong> |
| Llama-3.2-3B | +0.28 | +0.60\* | −0.32 | <strong>+0.77\*\*</strong> | −0.01 | <strong>+0.79\*</strong> |
| Llama-3.3-70B (4-bit) | <strong>+0.75\*\*</strong> | +0.48 | +0.27 | <strong>+0.92\*\*\*</strong> | −0.07 | <strong>+0.98\*\*\*</strong> |
| **Mistral** |  |  |  |  |  |  |
| Mistral-7B | <strong>+0.54\*</strong> | +0.63\* | −0.09 | <strong>+0.83\*\*</strong> | −0.33 | <strong>+1.16\*\*\*</strong> |
| Mistral-Small-24B | <strong>+0.72\*\*</strong> | +0.59\* | +0.13 | <strong>+0.95\*\*\*</strong> | +0.07 | <strong>+0.88\*\*\*</strong> |
| Mistral-Large-123B (4-bit) | <strong>+0.59\*</strong> | +0.68\*\* | −0.08 | <strong>+0.90\*\*\*</strong> | −0.06 | <strong>+0.96\*\*</strong> |
| Ministral-3-8B | +0.46 | +0.59\* | −0.13 | <strong>+0.80\*\*</strong> | −0.32 | <strong>+1.12\*\*\*</strong> |
| Ministral-3-14B | +0.43 | +0.54\* | −0.11 | <strong>+0.77\*\*</strong> | −0.28 | <strong>+1.05\*\*\*</strong> |
| **Phi** |  |  |  |  |  |  |
| Phi-3-mini-3.8B | +0.32 | +0.55\* | −0.22 | <strong>+0.79\*\*\*</strong> | −0.44 | <strong>+1.23\*\*\*</strong> |
| Phi-3-medium-14B | <strong>+0.57\*</strong> | +0.68\*\* | −0.11 | <strong>+0.88\*\*\*</strong> | −0.26 | <strong>+1.14\*\*\*</strong> |
| Phi-4-mini-3.8B | +0.16 | +0.69\*\* | −0.53 | <strong>+0.83\*\*\*</strong> | −0.34 | <strong>+1.17\*\*\*</strong> |
| Phi-4-14B | <strong>+0.64\*</strong> | +0.74\*\* | −0.09 | <strong>+0.94\*\*\*</strong> | +0.38 | <strong>+0.56\*\*</strong> |
| **Gemma** |  |  |  |  |  |  |
| Gemma-2-2B | +0.32 | +0.67\*\* | −0.35 | <strong>+0.80\*\*\*</strong> | −0.34 | <strong>+1.13\*\*</strong> |
| Gemma-2-9B | <strong>+0.79\*\*\*</strong> | +0.54\* | +0.25 | <strong>+0.82\*\*\*</strong> | +0.47 | +0.35 |
| Gemma-2-27B | <strong>+0.80\*\*</strong> | +0.56\* | +0.24 | <strong>+0.83\*\*\*</strong> | +0.40 | +0.43 |
| Gemma-3-4B | −0.20 | +0.52\* | −0.72 | <strong>+0.66\*\*</strong> | −0.43 | <strong>+1.09\*\*</strong> |
| Gemma-3-12B | <strong>+0.68\*\*</strong> | +0.47 | +0.21 | <strong>+0.83\*\*\*</strong> | −0.16 | <strong>+0.99\*\*</strong> |
| Gemma-3-27B | <strong>+0.70\*\*</strong> | +0.57\* | +0.12 | <strong>+0.89\*\*\*</strong> | −0.04 | <strong>+0.93\*\*</strong> |
| **Qwen** |  |  |  |  |  |  |
| Qwen-2.5-7B | <strong>+0.73\*\*</strong> | +0.52\* | +0.21 | <strong>+0.91\*\*\*</strong> | −0.00 | <strong>+0.91\*\*</strong> |
| Qwen-2.5-14B | <strong>+0.63\*</strong> | +0.68\*\* | −0.05 | <strong>+0.91\*\*\*</strong> | −0.09 | <strong>+1.00\*\*</strong> |
| Qwen-2.5-32B | <strong>+0.60\*</strong> | +0.64\* | −0.04 | <strong>+0.90\*\*\*</strong> | −0.10 | <strong>+1.00\*\*\*</strong> |
| Qwen-2.5-72B (4-bit) | +0.47 | +0.75\*\* | −0.28 | <strong>+0.87\*\*\*</strong> | −0.18 | <strong>+1.06\*\*</strong> |
| Qwen-3-8B | <strong>+0.48\*</strong> | +0.63\* | −0.15 | <strong>+0.79\*\*\*</strong> | −0.30 | <strong>+1.09\*\*\*</strong> |
| Qwen-3-14B | +0.43 | +0.63\* | −0.20 | <strong>+0.82\*\*\*</strong> | −0.30 | <strong>+1.12\*\*\*</strong> |
| Qwen-3-32B | +0.42 | +0.50\* | −0.08 | <strong>+0.72\*\*</strong> | −0.32 | <strong>+1.04\*\*</strong> |
| **OLMo** |  |  |  |  |  |  |
| OLMo-2-7B | +0.19 | +0.60\*\* | −0.41 | <strong>+0.72\*\*</strong> | −0.16 | <strong>+0.88\*</strong> |
| OLMo-2-13B | +0.54 | +0.50\* | +0.04 | <strong>+0.65\*\*</strong> | +0.06 | +0.59 |
| OLMo-2-32B | <strong>+0.67\*\*</strong> | +0.57\* | +0.10 | <strong>+0.89\*\*\*</strong> | −0.21 | <strong>+1.10\*\*</strong> |
| Olmo-3-7B | −0.08 | +0.72\*\* | −0.79 | <strong>+0.77\*\*\*</strong> | −0.32 | <strong>+1.09\*\*</strong> |
| Olmo-3.1-32B | +0.36 | +0.73\*\* | −0.37 | <strong>+0.84\*\*\*</strong> | −0.25 | <strong>+1.09\*\*</strong> |
| Mean (34) | +0.46 | +0.59 | −0.12 | +0.82 | −0.14 | +0.96 |
| Median (34) | +0.48 | +0.59 | −0.10 | +0.83 | −0.17 | +1.02 |

##### Table S8

Orthogonal Procrustes alignment of each model’s 13-entity (Agency, Experience) configuration to the human configuration with uniform scaling, generation protocol. Residual = residual sum of squares after alignment, normalised by the human-side variance (0 = identical shape); Rotation = recovered rotation of the model configuration onto the human one in the (Agency, Experience) plane of Figure 1 (positive = counter-clockwise); Size ratio = spread of the model configuration divided by the spread of the human configuration, each measured as the root-sum-square distance of the entities from their centroid (< 1 = model configuration compressed relative to the human one); p = one-tailed entity-label permutation test on the residual (10,000 permutations; p = proportion of permutations with a residual at least as small as the observed one), shaded when p < .05. Last rows = mean and median over models. (4-bit) marks 70B-class models run with 4-bit weights.

| Model | Residual | Rotation | Size ratio | p<sub>perm</sub> |
| --- | --- | --- | --- | --- |
| **LLaMA** |  |  |  |  |
| LLaMA-2-7B | 0.82 | +27° | 1.04 | p = .211 |
| LLaMA-2-13B | 0.66 | +33° | 0.94 | <strong>p = .037</strong> |
| LLaMA-3-8B | 0.33 | +35° | 0.88 | <strong>p < .001</strong> |
| Llama-3.1-8B | 0.34 | +29° | 0.86 | <strong>p < .001</strong> |
| Llama-3.1-70B (4-bit) | 0.28 | +20° | 0.96 | <strong>p < .001</strong> |
| Llama-3.2-3B | 0.58 | +32° | 0.90 | <strong>p = .012</strong> |
| Llama-3.3-70B (4-bit) | 0.23 | +18° | 0.98 | <strong>p < .001</strong> |
| **Mistral** |  |  |  |  |
| Mistral-7B | 0.29 | +34° | 1.03 | <strong>p < .001</strong> |
| Mistral-Small-24B | 0.23 | +18° | 0.95 | <strong>p < .001</strong> |
| Mistral-Large-123B (4-bit) | 0.29 | +26° | 0.97 | <strong>p < .001</strong> |
| Ministral-3-8B | 0.39 | +33° | 0.88 | <strong>p < .001</strong> |
| Ministral-3-14B | 0.45 | +33° | 0.98 | <strong>p < .001</strong> |
| **Phi** |  |  |  |  |
| Phi-3-mini-3.8B | 0.42 | +40° | 0.98 | <strong>p < .001</strong> |
| Phi-3-medium-14B | 0.24 | +33° | 1.06 | <strong>p < .001</strong> |
| Phi-4-mini-3.8B | 0.46 | +42° | 0.89 | <strong>p < .001</strong> |
| Phi-4-14B | 0.32 | +15° | 1.04 | <strong>p < .001</strong> |
| **Gemma** |  |  |  |  |
| Gemma-2-2B | 0.42 | +39° | 0.81 | <strong>p < .001</strong> |
| Gemma-2-9B | 0.35 | +8° | 0.84 | <strong>p < .001</strong> |
| Gemma-2-27B | 0.33 | +12° | 0.97 | <strong>p < .001</strong> |
| Gemma-3-4B | 0.68 | +49° | 0.65 | <strong>p = .013</strong> |
| Gemma-3-12B | 0.33 | +23° | 0.89 | <strong>p < .001</strong> |
| Gemma-3-27B | 0.27 | +21° | 0.93 | <strong>p < .001</strong> |
| **Qwen** |  |  |  |  |
| Qwen-2.5-7B | 0.26 | +18° | 1.08 | <strong>p < .001</strong> |
| Qwen-2.5-14B | 0.25 | +26° | 0.98 | <strong>p < .001</strong> |
| Qwen-2.5-32B | 0.29 | +27° | 1.00 | <strong>p < .001</strong> |
| Qwen-2.5-72B (4-bit) | 0.31 | +34° | 0.97 | <strong>p < .001</strong> |
| Qwen-3-8B | 0.37 | +35° | 0.89 | <strong>p < .001</strong> |
| Qwen-3-14B | 0.38 | +35° | 0.93 | <strong>p < .001</strong> |
| Qwen-3-32B | 0.50 | +34° | 0.98 | <strong>p < .001</strong> |
| **OLMo** |  |  |  |  |
| OLMo-2-7B | 0.64 | +39° | 0.99 | <strong>p = .007</strong> |
| OLMo-2-13B | 0.58 | +23° | 0.98 | <strong>p = .011</strong> |
| OLMo-2-32B | 0.23 | +27° | 0.99 | <strong>p < .001</strong> |
| Olmo-3-7B | 0.59 | +52° | 0.84 | <strong>p < .001</strong> |
| Olmo-3.1-32B | 0.38 | +38° | 0.89 | <strong>p < .001</strong> |
| Mean (34) | 0.40 | +30° | 0.94 |  |
| Median (34) | 0.35 | +32° | 0.97 |  |

#### Axis alignment and Procrustes (logit)

The tables behind Figures 4 and 5 of the main text.

##### Table S9

Axis alignment between each model’s per-entity Experience (Eₘ) and Agency (Aₘ) scores and the human scores (Eₕ, Aₕ) under the logit protocol (13 entities). Pearson r with p from 10,000 entity-label permutations, one-tailed (r > 0) for every cell (\* p < .05, \*\* p < .01, \*\*\* p < .001); axis-faithful cells r(Eₘ,Eₕ) and r(Aₘ,Aₕ) are shaded green when p < .05. Gap = axis-faithful minus cross-axis correlation for the same model axis (r(Eₘ,Eₕ) − r(Eₘ,Aₕ); r(Aₘ,Aₕ) − r(Aₘ,Eₕ)), tested one-tailed (gap > 0) by a 10,000-sample entity bootstrap, shaded when p < .05. Last rows = mean and median over models. (4-bit) marks 70B-class models run with 4-bit weights.

| Model | r(Eₘ,Eₕ) | r(Eₘ,Aₕ) | Gap E | r(Aₘ,Aₕ) | r(Aₘ,Eₕ) | Gap A |
| --- | --- | --- | --- | --- | --- | --- |
| **LLaMA** |  |  |  |  |  |  |
| LLaMA-2-7B | −0.17 | +0.57\* | −0.74 | <strong>+0.58\*</strong> | −0.22 | <strong>+0.80\*</strong> |
| LLaMA-2-13B | +0.18 | +0.49\* | −0.30 | <strong>+0.74\*\*</strong> | −0.42 | <strong>+1.17\*\*</strong> |
| LLaMA-3-8B | +0.44 | +0.59\* | −0.14 | <strong>+0.86\*\*\*</strong> | −0.36 | <strong>+1.22\*\*\*</strong> |
| Llama-3.1-8B | <strong>+0.55\*</strong> | +0.53\* | +0.02 | <strong>+0.90\*\*\*</strong> | −0.27 | <strong>+1.17\*\*\*</strong> |
| Llama-3.1-70B (4-bit) | <strong>+0.73\*\*</strong> | +0.51\* | +0.22 | <strong>+0.90\*\*\*</strong> | −0.10 | <strong>+1.01\*\*\*</strong> |
| Llama-3.2-3B | +0.24 | +0.56\* | −0.32 | <strong>+0.81\*\*</strong> | −0.40 | <strong>+1.22\*\*\*</strong> |
| Llama-3.3-70B (4-bit) | <strong>+0.75\*\*</strong> | +0.43 | <strong>+0.32\*</strong> | <strong>+0.92\*\*\*</strong> | −0.07 | <strong>+0.99\*\*\*</strong> |
| **Mistral** |  |  |  |  |  |  |
| Mistral-7B | <strong>+0.52\*</strong> | +0.65\*\* | −0.13 | <strong>+0.82\*\*\*</strong> | −0.35 | <strong>+1.17\*\*\*</strong> |
| Mistral-Small-24B | <strong>+0.72\*\*</strong> | +0.58\* | +0.14 | <strong>+0.91\*\*\*</strong> | −0.16 | <strong>+1.07\*\*\*</strong> |
| Mistral-Large-123B (4-bit) | <strong>+0.59\*</strong> | +0.65\*\* | −0.06 | <strong>+0.93\*\*\*</strong> | +0.01 | <strong>+0.92\*\*</strong> |
| Ministral-3-8B | +0.45 | +0.55\* | −0.10 | <strong>+0.80\*\*</strong> | −0.31 | <strong>+1.11\*\*\*</strong> |
| Ministral-3-14B | +0.49 | +0.52\* | −0.04 | <strong>+0.75\*\*</strong> | −0.27 | <strong>+1.03\*\*\*</strong> |
| **Phi** |  |  |  |  |  |  |
| Phi-3-mini-3.8B | +0.33 | +0.55\* | −0.22 | <strong>+0.79\*\*</strong> | −0.41 | <strong>+1.20\*\*\*</strong> |
| Phi-3-medium-14B | <strong>+0.56\*</strong> | +0.70\*\* | −0.14 | <strong>+0.90\*\*\*</strong> | −0.24 | <strong>+1.14\*\*\*</strong> |
| Phi-4-mini-3.8B | +0.39 | +0.63\* | −0.23 | <strong>+0.86\*\*\*</strong> | −0.28 | <strong>+1.14\*\*\*</strong> |
| Phi-4-14B | <strong>+0.60\*</strong> | +0.67\*\* | −0.07 | <strong>+0.92\*\*\*</strong> | −0.15 | <strong>+1.07\*\*\*</strong> |
| **Gemma** |  |  |  |  |  |  |
| Gemma-2-2B | +0.35 | +0.65\*\* | −0.29 | <strong>+0.82\*\*\*</strong> | −0.37 | <strong>+1.19\*\*</strong> |
| Gemma-2-9B | <strong>+0.65\*</strong> | +0.60\* | +0.05 | <strong>+0.86\*\*\*</strong> | −0.09 | <strong>+0.95\*\*</strong> |
| Gemma-2-27B | <strong>+0.68\*\*</strong> | +0.51\* | +0.17 | <strong>+0.89\*\*\*</strong> | −0.15 | <strong>+1.03\*\*</strong> |
| Gemma-3-4B | −0.22 | +0.46 | −0.67 | <strong>+0.71\*\*</strong> | −0.45 | <strong>+1.16\*\*</strong> |
| Gemma-3-12B | <strong>+0.70\*\*</strong> | +0.49\* | +0.21 | <strong>+0.84\*\*\*</strong> | −0.14 | <strong>+0.98\*\*</strong> |
| Gemma-3-27B | <strong>+0.71\*\*</strong> | +0.54\* | +0.16 | <strong>+0.89\*\*\*</strong> | −0.05 | <strong>+0.94\*\*</strong> |
| **Qwen** |  |  |  |  |  |  |
| Qwen-2.5-7B | <strong>+0.74\*\*</strong> | +0.54\* | +0.20 | <strong>+0.93\*\*\*</strong> | −0.01 | <strong>+0.94\*\*</strong> |
| Qwen-2.5-14B | <strong>+0.65\*\*</strong> | +0.67\*\* | −0.03 | <strong>+0.94\*\*\*</strong> | −0.11 | <strong>+1.05\*\*\*</strong> |
| Qwen-2.5-32B | <strong>+0.60\*</strong> | +0.64\* | −0.04 | <strong>+0.91\*\*\*</strong> | −0.10 | <strong>+1.01\*\*\*</strong> |
| Qwen-2.5-72B (4-bit) | +0.46 | +0.75\*\* | −0.29 | <strong>+0.90\*\*\*</strong> | −0.20 | <strong>+1.10\*\*\*</strong> |
| Qwen-3-8B | <strong>+0.56\*</strong> | +0.67\*\* | −0.11 | <strong>+0.81\*\*</strong> | −0.31 | <strong>+1.11\*\*\*</strong> |
| Qwen-3-14B | <strong>+0.50\*</strong> | +0.61\* | −0.11 | <strong>+0.79\*\*</strong> | −0.35 | <strong>+1.14\*\*\*</strong> |
| Qwen-3-32B | <strong>+0.55\*</strong> | +0.50\* | +0.05 | <strong>+0.88\*\*\*</strong> | −0.20 | <strong>+1.08\*\*\*</strong> |
| **OLMo** |  |  |  |  |  |  |
| OLMo-2-7B | +0.11 | +0.69\*\* | −0.58 | <strong>+0.76\*\*</strong> | −0.31 | <strong>+1.07\*\*</strong> |
| OLMo-2-13B | +0.45 | +0.61\* | −0.16 | <strong>+0.80\*\*\*</strong> | −0.30 | <strong>+1.10\*\*</strong> |
| OLMo-2-32B | <strong>+0.70\*\*</strong> | +0.57\* | +0.13 | <strong>+0.91\*\*\*</strong> | −0.19 | <strong>+1.10\*\*\*</strong> |
| Olmo-3-7B | +0.04 | +0.72\*\* | −0.67 | <strong>+0.76\*\*</strong> | −0.40 | <strong>+1.16\*\*</strong> |
| Olmo-3.1-32B | +0.46 | +0.74\*\* | −0.28 | <strong>+0.84\*\*\*</strong> | −0.34 | <strong>+1.18\*\*\*</strong> |
| Mean (34) | +0.47 | +0.59 | −0.12 | +0.84 | −0.24 | +1.08 |
| Median (34) | +0.54 | +0.58 | −0.10 | +0.86 | −0.26 | +1.10 |

##### Table S10

Orthogonal Procrustes alignment of each model’s 13-entity (Agency, Experience) configuration to the human configuration with uniform scaling, logit protocol. Residual = residual sum of squares after alignment, normalised by the human-side variance (0 = identical shape); Rotation = recovered rotation of the model configuration onto the human one in the (Agency, Experience) plane of Figure 1 (positive = counter-clockwise); Size ratio = spread of the model configuration divided by the spread of the human configuration, each measured as the root-sum-square distance of the entities from their centroid (< 1 = model configuration compressed relative to the human one); p = one-tailed entity-label permutation test on the residual (10,000 permutations; p = proportion of permutations with a residual at least as small as the observed one), shaded when p < .05. Last rows = mean and median over models. (4-bit) marks 70B-class models run with 4-bit weights.

| Model | Residual | Rotation | Size ratio | p<sub>perm</sub> |
| --- | --- | --- | --- | --- |
| **LLaMA** |  |  |  |  |
| LLaMA-2-7B | 0.79 | +52° | 1.00 | p = .076 |
| LLaMA-2-13B | 0.55 | +41° | 0.92 | <strong>p = .002</strong> |
| LLaMA-3-8B | 0.33 | +33° | 0.86 | <strong>p < .001</strong> |
| Llama-3.1-8B | 0.30 | +28° | 0.91 | <strong>p < .001</strong> |
| Llama-3.1-70B (4-bit) | 0.23 | +21° | 0.98 | <strong>p < .001</strong> |
| Llama-3.2-3B | 0.46 | +38° | 0.77 | <strong>p < .001</strong> |
| Llama-3.3-70B (4-bit) | 0.24 | +17° | 0.98 | <strong>p < .001</strong> |
| **Mistral** |  |  |  |  |
| Mistral-7B | 0.30 | +35° | 1.03 | <strong>p < .001</strong> |
| Mistral-Small-24B | 0.19 | +24° | 0.89 | <strong>p < .001</strong> |
| Mistral-Large-123B (4-bit) | 0.30 | +21° | 0.99 | <strong>p < .001</strong> |
| Ministral-3-8B | 0.41 | +32° | 0.91 | <strong>p < .001</strong> |
| Ministral-3-14B | 0.45 | +31° | 0.96 | <strong>p < .001</strong> |
| **Phi** |  |  |  |  |
| Phi-3-mini-3.8B | 0.44 | +39° | 0.92 | <strong>p < .001</strong> |
| Phi-3-medium-14B | 0.23 | +32° | 1.04 | <strong>p < .001</strong> |
| Phi-4-mini-3.8B | 0.38 | +33° | 0.88 | <strong>p < .001</strong> |
| Phi-4-14B | 0.24 | +28° | 1.04 | <strong>p < .001</strong> |
| **Gemma** |  |  |  |  |
| Gemma-2-2B | 0.38 | +38° | 0.81 | <strong>p < .001</strong> |
| Gemma-2-9B | 0.30 | +24° | 0.87 | <strong>p < .001</strong> |
| Gemma-2-27B | 0.27 | +23° | 0.91 | <strong>p < .001</strong> |
| Gemma-3-4B | 0.67 | +48° | 0.68 | <strong>p = .010</strong> |
| Gemma-3-12B | 0.31 | +23° | 0.92 | <strong>p < .001</strong> |
| Gemma-3-27B | 0.27 | +20° | 0.86 | <strong>p < .001</strong> |
| **Qwen** |  |  |  |  |
| Qwen-2.5-7B | 0.22 | +19° | 1.15 | <strong>p < .001</strong> |
| Qwen-2.5-14B | 0.21 | +26° | 1.01 | <strong>p < .001</strong> |
| Qwen-2.5-32B | 0.28 | +26° | 1.00 | <strong>p < .001</strong> |
| Qwen-2.5-72B (4-bit) | 0.29 | +35° | 0.96 | <strong>p < .001</strong> |
| Qwen-3-8B | 0.29 | +35° | 1.02 | <strong>p < .001</strong> |
| Qwen-3-14B | 0.35 | +35° | 1.02 | <strong>p < .001</strong> |
| Qwen-3-32B | 0.35 | +25° | 0.95 | <strong>p < .001</strong> |
| **OLMo** |  |  |  |  |
| OLMo-2-7B | 0.54 | +46° | 0.91 | <strong>p < .001</strong> |
| OLMo-2-13B | 0.39 | +34° | 0.92 | <strong>p < .001</strong> |
| OLMo-2-32B | 0.20 | +26° | 0.97 | <strong>p < .001</strong> |
| Olmo-3-7B | 0.51 | +51° | 0.93 | <strong>p < .001</strong> |
| Olmo-3.1-32B | 0.28 | +38° | 1.05 | <strong>p < .001</strong> |
| Mean (34) | 0.35 | +32° | 0.94 |  |
| Median (34) | 0.30 | +32° | 0.94 |  |

#### Entity influence (logit)

The tables behind Figure 6 of the main text: the influential (model, entity) pairs, and the influence of each entity averaged over the models.

##### Table S11

Influential entities. For each dimension (Combined = Pearson r of (E + A)/2 between model and human across the 13 entities; Experience = r(Eₘ,Eₕ); Agency = r(Aₘ,Aₕ)): r(13) = the full-sample correlation (one-tailed permutation test, \* p < .05, \*\* p < .01, \*\*\* p < .001); Influence = r with the entity included minus r without it (positive, green: the entity strengthens the model–human alignment; negative, red: it weakens it); z = the entity’s influence standardised within the model. Rows list every (model, entity) with |z| ≥ 1.96 on at least one dimension; shading marks the dimensions on which it is flagged (grey z = not flagged on that dimension). (4-bit) marks 70B-class models run with 4-bit weights.

| Model | Entity | Combined · r(13) | Combined · Influence | Combined · z | Experience · r(13) | Experience · Influence | Experience · z | Agency · r(13) | Agency · Influence | Agency · z |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **LLaMA** |  |  |  |  |  |  |  |  |  |  |
| LLaMA-2-7B | Fetus | +0.28 | <strong>+0.15</strong> | +2.01 | −0.17 | +0.08 | +1.21 | +0.58\* | <strong>+0.09</strong> | +2.18 |
| LLaMA-2-7B | Baby | +0.28 | −0.08 | −1.06 | −0.17 | <em>−0.16</em> | −2.20 | +0.58\* | +0.03 | +0.62 |
| LLaMA-2-13B | Robot | +0.39 | <em>−0.16</em> | −2.31 | +0.18 | <em>−0.18</em> | −2.96 | +0.74\*\* | −0.03 | −0.87 |
| LLaMA-2-13B | God | +0.39 | −0.03 | −0.52 | +0.18 | −0.00 | +0.04 | +0.74\*\* | <strong>+0.06</strong> | +2.06 |
| LLaMA-3-8B | Dead woman | +0.61\* | −0.08 | −1.72 | +0.44 | +0.00 | +0.08 | +0.86\*\*\* | <em>−0.05</em> | −2.60 |
| LLaMA-3-8B | God | +0.61\* | −0.08 | −1.74 | +0.44 | <em>−0.12</em> | −2.15 | +0.86\*\*\* | +0.03 | +1.32 |
| Llama-3.1-8B | Frog | +0.71\*\* | −0.01 | −0.23 | +0.55\* | +0.00 | +0.03 | +0.90\*\*\* | <em>−0.03</em> | −2.24 |
| Llama-3.1-8B | God | +0.71\*\* | <em>−0.09</em> | −2.22 | +0.55\* | <em>−0.11</em> | −2.21 | +0.90\*\*\* | +0.01 | +0.87 |
| Llama-3.1-70B (4-bit) | God | +0.84\*\*\* | <em>−0.04</em> | −2.32 | +0.73\*\* | −0.05 | −1.62 | +0.90\*\*\* | +0.01 | +1.33 |
| Llama-3.1-70B (4-bit) | Chimpanzee | +0.84\*\*\* | −0.01 | −0.35 | +0.73\*\* | +0.02 | +0.76 | +0.90\*\*\* | <em>−0.02</em> | −2.06 |
| Llama-3.2-3B | Dead woman | +0.47 | <em>−0.15</em> | −2.30 | +0.24 | −0.08 | −1.39 | +0.81\*\*\* | <em>−0.08</em> | −2.70 |
| Llama-3.3-70B (4-bit) | God | +0.85\*\*\* | <em>−0.05</em> | −2.52 | +0.75\*\* | −0.06 | −1.91 | +0.92\*\*\* | +0.01 | +0.90 |
| **Mistral** |  |  |  |  |  |  |  |  |  |  |
| Mistral-7B | Dead woman | +0.65\* | <em>−0.18</em> | −2.85 | +0.52\* | −0.05 | −1.05 | +0.82\*\* | <em>−0.13</em> | −3.21 |
| Mistral-7B | Robot | +0.65\* | +0.03 | +0.48 | +0.52\* | <strong>+0.10</strong> | +2.41 | +0.82\*\* | −0.00 | −0.13 |
| Mistral-Small-24B | Dead woman | +0.85\*\*\* | −0.03 | −1.23 | +0.72\*\* | +0.03 | +1.10 | +0.91\*\*\* | <em>−0.03</em> | −2.28 |
| Mistral-Small-24B | God | +0.85\*\*\* | <em>−0.06</em> | −2.51 | +0.72\*\* | −0.06 | −1.77 | +0.91\*\*\* | +0.01 | +0.61 |
| Mistral-Large-123B (4-bit) | God | +0.84\*\*\* | <em>−0.08</em> | −3.04 | +0.59\* | <em>−0.18</em> | −2.83 | +0.93\*\*\* | +0.01 | +1.37 |
| Ministral-3-8B | Dead woman | +0.57\* | <em>−0.22</em> | −3.02 | +0.45 | −0.11 | −1.84 | +0.80\*\* | <em>−0.14</em> | −3.17 |
| Ministral-3-8B | Robot | +0.57\* | +0.04 | +0.52 | +0.45 | <strong>+0.13</strong> | +2.23 | +0.80\*\* | −0.00 | −0.11 |
| Ministral-3-14B | Dead woman | +0.58\* | <em>−0.23</em> | −3.03 | +0.49 | −0.10 | −1.90 | +0.75\*\* | <em>−0.15</em> | −3.01 |
| **Phi** |  |  |  |  |  |  |  |  |  |  |
| Phi-3-mini-3.8B | Dead woman | +0.50\* | <em>−0.23</em> | −2.93 | +0.33 | <em>−0.17</em> | −2.49 | +0.79\*\* | <em>−0.11</em> | −3.00 |
| Phi-3-medium-14B | Dead woman | +0.77\*\* | −0.05 | −1.51 | +0.56\* | +0.05 | +0.89 | +0.90\*\*\* | <em>−0.05</em> | −2.82 |
| Phi-3-medium-14B | God | +0.77\*\* | <em>−0.06</em> | −2.10 | +0.56\* | <em>−0.14</em> | −2.67 | +0.90\*\*\* | +0.02 | +1.27 |
| Phi-4-mini-3.8B | Dead woman | +0.61\* | <em>−0.12</em> | −2.16 | +0.39 | −0.03 | −0.41 | +0.86\*\*\* | <em>−0.07</em> | −2.88 |
| Phi-4-mini-3.8B | Baby | +0.61\* | −0.09 | −1.62 | +0.39 | <em>−0.18</em> | −2.94 | +0.86\*\*\* | −0.00 | −0.11 |
| Phi-4-14B | Dead woman | +0.81\*\* | −0.06 | −1.87 | +0.60\* | +0.01 | +0.21 | +0.92\*\*\* | <em>−0.03</em> | −2.64 |
| Phi-4-14B | Robot | +0.81\*\* | +0.02 | +0.65 | +0.60\* | <strong>+0.10</strong> | +2.21 | +0.92\*\*\* | −0.01 | −0.73 |
| **Gemma** |  |  |  |  |  |  |  |  |  |  |
| Gemma-2-2B | Dead woman | +0.55\* | <em>−0.11</em> | −2.07 | +0.35 | −0.07 | −1.19 | +0.82\*\*\* | <em>−0.05</em> | −2.13 |
| Gemma-2-2B | Baby | +0.55\* | −0.08 | −1.41 | +0.35 | <em>−0.15</em> | −2.67 | +0.82\*\*\* | +0.00 | +0.04 |
| Gemma-2-9B | God | +0.81\*\*\* | <em>−0.09</em> | −3.04 | +0.65\*\* | <em>−0.10</em> | −2.36 | +0.86\*\*\* | +0.00 | +0.23 |
| Gemma-2-9B | Self (you) | +0.81\*\*\* | +0.03 | +1.15 | +0.65\*\* | +0.01 | +0.23 | +0.86\*\*\* | <strong>+0.03</strong> | +2.05 |
| Gemma-2-27B | God | +0.80\*\* | <em>−0.09</em> | −2.98 | +0.68\*\* | <em>−0.12</em> | −2.55 | +0.89\*\*\* | −0.01 | −0.56 |
| Gemma-2-27B | Self (you) | +0.80\*\* | +0.03 | +1.11 | +0.68\*\* | +0.01 | +0.21 | +0.89\*\*\* | <strong>+0.02</strong> | +2.09 |
| Gemma-3-4B | Dead woman | +0.20 | <em>−0.22</em> | −2.65 | −0.22 | <em>−0.20</em> | −2.15 | +0.71\*\* | <em>−0.09</em> | −2.44 |
| Gemma-3-4B | God | +0.20 | −0.08 | −1.00 | −0.22 | −0.16 | −1.69 | +0.71\*\* | <strong>+0.08</strong> | +1.98 |
| Gemma-3-12B | God | +0.79\*\*\* | <em>−0.06</em> | −2.32 | +0.70\*\* | −0.07 | −1.78 | +0.84\*\*\* | +0.01 | +0.86 |
| Gemma-3-27B | God | +0.84\*\*\* | <em>−0.05</em> | −2.60 | +0.71\*\* | −0.06 | −1.91 | +0.89\*\*\* | +0.02 | +1.38 |
| Gemma-3-27B | Chimpanzee | +0.84\*\*\* | −0.00 | −0.24 | +0.71\*\* | +0.02 | +0.72 | +0.89\*\*\* | <em>−0.03</em> | −2.07 |
| **Qwen** |  |  |  |  |  |  |  |  |  |  |
| Qwen-2.5-7B | Frog | +0.89\*\*\* | −0.01 | −0.81 | +0.74\*\* | −0.00 | +0.03 | +0.93\*\*\* | <em>−0.02</em> | −2.39 |
| Qwen-2.5-14B | God | +0.86\*\*\* | <em>−0.05</em> | −2.51 | +0.65\*\* | −0.04 | −1.33 | +0.94\*\*\* | +0.00 | +0.19 |
| Qwen-2.5-32B | God | +0.81\*\*\* | <em>−0.05</em> | −2.18 | +0.60\* | <em>−0.08</em> | −1.99 | +0.91\*\*\* | +0.01 | +1.35 |
| Qwen-2.5-72B (4-bit) | God | +0.75\*\* | <em>−0.08</em> | −2.24 | +0.46 | <em>−0.15</em> | −2.54 | +0.90\*\*\* | +0.02 | +1.41 |
| Qwen-3-8B | Dead woman | +0.70\*\* | <em>−0.11</em> | −2.29 | +0.56\* | +0.03 | +0.58 | +0.81\*\* | <em>−0.12</em> | −3.12 |
| Qwen-3-8B | Baby | +0.70\*\* | −0.06 | −1.34 | +0.56\* | <em>−0.12</em> | −2.40 | +0.81\*\* | +0.01 | +0.23 |
| Qwen-3-14B | Dead woman | +0.61\* | <em>−0.20</em> | −2.94 | +0.50\* | −0.10 | −1.84 | +0.79\*\* | <em>−0.12</em> | −2.98 |
| Qwen-3-14B | Robot | +0.61\* | +0.04 | +0.58 | +0.50\* | <strong>+0.14</strong> | +2.49 | +0.79\*\* | −0.00 | −0.12 |
| Qwen-3-32B | Dead woman | +0.74\*\* | −0.05 | −1.37 | +0.55\* | +0.03 | +0.52 | +0.88\*\*\* | <em>−0.04</em> | −2.29 |
| Qwen-3-32B | God | +0.74\*\* | <em>−0.10</em> | −2.62 | +0.55\* | <em>−0.15</em> | −2.62 | +0.88\*\*\* | +0.02 | +1.36 |
| **OLMo** |  |  |  |  |  |  |  |  |  |  |
| OLMo-2-7B | Dead woman | +0.47 | <em>−0.21</em> | −2.83 | +0.11 | −0.13 | −1.51 | +0.76\*\* | <em>−0.11</em> | −2.86 |
| OLMo-2-7B | God | +0.47 | −0.06 | −0.87 | +0.11 | <em>−0.20</em> | −2.39 | +0.76\*\* | +0.06 | +1.41 |
| OLMo-2-13B | Dead woman | +0.61\* | <em>−0.08</em> | −1.99 | +0.45 | −0.01 | −0.21 | +0.80\*\*\* | −0.05 | −1.59 |
| OLMo-2-13B | Frog | +0.61\* | −0.02 | −0.57 | +0.45 | −0.00 | +0.07 | +0.80\*\*\* | <em>−0.07</em> | −2.41 |
| OLMo-2-13B | God | +0.61\* | −0.05 | −1.26 | +0.45 | <em>−0.09</em> | −2.06 | +0.80\*\*\* | +0.05 | +1.62 |
| OLMo-2-32B | God | +0.83\*\*\* | <em>−0.06</em> | −2.41 | +0.70\*\* | <em>−0.07</em> | −2.07 | +0.91\*\*\* | +0.01 | +0.70 |
| Olmo-3-7B | Dead woman | +0.42 | <em>−0.21</em> | −2.63 | +0.04 | −0.12 | −1.69 | +0.76\*\* | <em>−0.13</em> | −2.90 |
| Olmo-3.1-32B | Dead woman | +0.68\*\* | <em>−0.11</em> | −2.23 | +0.46 | +0.03 | +0.50 | +0.84\*\*\* | <em>−0.12</em> | −3.27 |
| Olmo-3.1-32B | Baby | +0.68\*\* | −0.06 | −1.30 | +0.46 | <em>−0.13</em> | −2.19 | +0.84\*\*\* | +0.01 | +0.19 |

##### Table S12

Entity averages across the 34 LLMs. For each alignment dimension (Combined, Experience, Agency): the mean model score of the entity (Mean C, Mean E, Mean A), the mean leave-one-out influence on that correlation (green = on average the entity raises the model–human correlation, red = lowers it) and the number of models in which the entity is an influential outlier (|z| ≥ 1.96), counted separately for positive (+) and negative (−) influence.

| Entity | Combined · Mean C | Combined · Mean influence | Combined · N flagged + | Combined · N flagged − | Experience · Mean E | Experience · Mean influence | Experience · N flagged + | Experience · N flagged − | Agency · Mean A | Agency · Mean influence | Agency · N flagged + | Agency · N flagged − |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Dead woman | 0.43 | <em>−0.080</em> | 0 | 14 | 0.32 | <em>−0.012</em> | 0 | 2 | 0.54 | <em>−0.053</em> | 0 | 18 |
| Frog | 0.29 | <strong>+0.007</strong> | 0 | 0 | 0.36 | <em>−0.007</em> | 0 | 0 | 0.22 | <em>−0.011</em> | 0 | 3 |
| Robot | 0.29 | <em>−0.003</em> | 0 | 1 | 0.19 | <strong>+0.061</strong> | 4 | 1 | 0.38 | <em>−0.005</em> | 0 | 0 |
| Fetus | 0.02 | <strong>+0.053</strong> | 1 | 0 | 0.03 | <em>−0.022</em> | 0 | 0 | 0.00 | <strong>+0.027</strong> | 1 | 0 |
| PVS patient | 0.03 | <strong>+0.014</strong> | 0 | 0 | 0.05 | <em>−0.019</em> | 0 | 0 | 0.00 | <strong>+0.002</strong> | 0 | 0 |
| God | 0.71 | <em>−0.058</em> | 0 | 15 | 0.44 | <em>−0.087</em> | 0 | 12 | 0.98 | <strong>+0.030</strong> | 2 | 0 |
| Dog | 0.47 | <em>−0.003</em> | 0 | 0 | 0.62 | <strong>+0.017</strong> | 0 | 0 | 0.33 | <em>−0.006</em> | 0 | 0 |
| Chimpanzee | 0.51 | <em>−0.001</em> | 0 | 0 | 0.66 | <strong>+0.030</strong> | 0 | 0 | 0.36 | <em>−0.005</em> | 0 | 2 |
| Baby | 0.20 | <em>−0.038</em> | 0 | 0 | 0.34 | <em>−0.073</em> | 0 | 5 | 0.06 | <strong>+0.007</strong> | 0 | 0 |
| Girl | 0.56 | <strong>+0.005</strong> | 0 | 0 | 0.70 | <strong>+0.039</strong> | 0 | 0 | 0.42 | <em>−0.007</em> | 0 | 0 |
| Adult woman | 0.71 | <strong>+0.041</strong> | 0 | 0 | 0.73 | <strong>+0.034</strong> | 0 | 0 | 0.68 | <strong>+0.004</strong> | 0 | 0 |
| Adult man | 0.62 | <strong>+0.013</strong> | 0 | 0 | 0.63 | <strong>+0.008</strong> | 0 | 0 | 0.60 | <em>−0.004</em> | 0 | 0 |
| Self (you) | 0.77 | <strong>+0.055</strong> | 0 | 0 | 0.75 | <strong>+0.014</strong> | 0 | 0 | 0.80 | <strong>+0.022</strong> | 2 | 0 |

#### Entity breakdown (logit)

##### Table S13

Entities placed off a model’s own human-mapping trend (logit protocol). For each model and dimension (Combined, Experience, Agency) the human scores of the 13 entities are used to predict the model’s scores by linear regression, and each entity’s residual is z-scored within the model; rows list every (model, entity) with |z| ≥ 1.96 on at least one dimension (shaded). ΔC, ΔE, ΔA = model minus human score on the [0,1] scale (positive = the model attributes more than the human reference; ΔC is the mean of ΔE and ΔA). Dashed rules separate model generations. The full z matrices are in the supplement. (4-bit) marks 70B-class models run with 4-bit weights.

| Model | Entity | ΔC | zC | ΔE | zE | ΔA | zA |
| --- | --- | --- | --- | --- | --- | --- | --- |
| LLaMA-2-7B | Fetus | −0.20 | −1.63 | −0.38 | <strong>−2.06</strong> | −0.03 | −1.29 |
| LLaMA-2-13B | PVS patient | −0.38 | −1.72 | −0.53 | <strong>−2.00</strong> | −0.23 | −1.29 |
| LLaMA-2-13B | Fetus | −0.30 | −1.57 | −0.54 | <strong>−2.02</strong> | −0.07 | −0.73 |
| LLaMA-3-8B | Dead woman | +0.21 | +1.33 | +0.15 | +0.29 | +0.27 | <strong>+2.11</strong> |
| LLaMA-3-8B | Fetus | −0.30 | −1.37 | −0.52 | <strong>−2.01</strong> | −0.07 | −0.38 |
| Llama-3.1-8B | God | +0.22 | <strong>+2.09</strong> | +0.37 | +1.27 | +0.07 | +1.65 |
| Llama-3.1-70B (4-bit) | Fetus | −0.30 | −1.35 | −0.54 | <strong>−2.00</strong> | −0.07 | −0.53 |
| Llama-3.2-3B | Dead woman | +0.32 | +1.60 | +0.33 | +0.82 | +0.32 | <strong>+2.23</strong> |
| Llama-3.2-3B | Fetus | −0.27 | −1.48 | −0.49 | <strong>−2.16</strong> | −0.04 | −0.46 |
| Llama-3.3-70B (4-bit) | God | +0.15 | <strong>+2.03</strong> | +0.23 | +1.41 | +0.07 | +1.61 |
| Mistral-7B | Dead woman | +0.36 | <strong>+2.20</strong> | +0.22 | +0.84 | +0.49 | <strong>+2.90</strong> |
| Mistral-Small-24B | God | +0.09 | <strong>+2.26</strong> | +0.18 | +1.28 | +0.01 | +1.74 |
| Mistral-Large-123B (4-bit) | God | +0.25 | <strong>+2.60</strong> | +0.46 | +1.81 | +0.05 | +1.29 |
| Ministral-3-8B | Dead woman | +0.43 | <strong>+2.26</strong> | +0.35 | +1.28 | +0.51 | <strong>+2.88</strong> |
| Ministral-3-14B | Dead woman | +0.48 | <strong>+2.32</strong> | +0.38 | +1.28 | +0.58 | <strong>+2.75</strong> |
| Ministral-3-14B | Fetus | −0.30 | −1.30 | −0.54 | <strong>−1.98</strong> | −0.07 | −0.48 |
| Phi-3-mini-3.8B | Dead woman | +0.51 | <strong>+2.14</strong> | +0.56 | +1.51 | +0.47 | <strong>+2.56</strong> |
| Phi-3-medium-14B | God | +0.26 | <strong>+1.99</strong> | +0.46 | +1.53 | +0.07 | +0.98 |
| Phi-3-medium-14B | Dead woman | +0.14 | +1.36 | −0.03 | −0.18 | +0.31 | <strong>+2.36</strong> |
| Phi-4-mini-3.8B | Baby | −0.52 | <strong>−1.98</strong> | −0.81 | −1.82 | −0.22 | −1.42 |
| Phi-4-mini-3.8B | Dead woman | +0.27 | +1.64 | +0.18 | +0.51 | +0.36 | <strong>+2.47</strong> |
| Phi-4-14B | Dead woman | +0.14 | +1.65 | +0.09 | +0.32 | +0.20 | <strong>+2.07</strong> |
| Gemma-2-9B | God | +0.18 | <strong>+2.49</strong> | +0.28 | +1.50 | +0.07 | <strong>+2.09</strong> |
| Gemma-2-27B | God | +0.21 | <strong>+2.40</strong> | +0.35 | +1.71 | +0.07 | <strong>+2.14</strong> |
| Gemma-3-4B | Dead woman | +0.45 | +1.66 | +0.52 | +1.53 | +0.37 | <strong>+2.02</strong> |
| Gemma-3-4B | Fetus | −0.19 | −1.53 | −0.31 | <strong>−2.02</strong> | −0.07 | −0.88 |
| Gemma-3-4B | God | +0.32 | <strong>+2.04</strong> | +0.56 | +0.76 | +0.07 | +1.77 |
| Gemma-3-12B | God | +0.18 | <strong>+1.98</strong> | +0.29 | +1.33 | +0.07 | <strong>+1.97</strong> |
| Gemma-3-27B | God | +0.15 | <strong>+2.03</strong> | +0.29 | +1.32 | −0.00 | +1.52 |
| Qwen-2.5-14B | God | +0.15 | <strong>+2.09</strong> | +0.23 | +0.99 | +0.07 | +1.76 |
| Qwen-2.5-72B (4-bit) | God | +0.28 | <strong>+2.08</strong> | +0.49 | +1.37 | +0.07 | +1.43 |
| Qwen-3-8B | Dead woman | +0.24 | +1.81 | −0.00 | +0.06 | +0.48 | <strong>+2.75</strong> |
| Qwen-3-14B | Dead woman | +0.40 | <strong>+2.26</strong> | +0.33 | +1.29 | +0.47 | <strong>+2.66</strong> |
| Qwen-3-32B | God | +0.22 | <strong>+2.32</strong> | +0.38 | +1.54 | +0.07 | +1.39 |
| OLMo-2-7B | Dead woman | +0.58 | +1.93 | +0.58 | +1.05 | +0.57 | <strong>+2.41</strong> |
| OLMo-2-13B | Fetus | −0.30 | −1.61 | −0.54 | <strong>−2.19</strong> | −0.07 | −0.84 |
| OLMo-2-13B | PVS patient | −0.36 | −1.78 | −0.49 | <strong>−1.99</strong> | −0.23 | −1.52 |
| OLMo-2-32B | God | +0.19 | <strong>+2.08</strong> | +0.31 | +1.37 | +0.07 | +1.78 |
| Olmo-3-7B | Dead woman | +0.49 | +1.87 | +0.47 | +0.97 | +0.52 | <strong>+2.54</strong> |
| Olmo-3.1-32B | Dead woman | +0.28 | +1.75 | +0.07 | +0.02 | +0.49 | <strong>+2.92</strong> |

##### Table S14

Per-entity placement across the 34 LLMs (logit protocol). For each dimension (Combined, Experience, Agency): the mean model score (Cₘ, Eₘ, Aₘ), the mean deviation from the human reference (ΔC, ΔE, ΔA; positive = models attribute more than humans), and the mean residual z; last column = the number of models in which the entity is flagged (|z| ≥ 1.96 on any dimension).

| Entity | Mean Cₘ | Mean ΔC | Mean zC | Mean Eₘ | Mean ΔE | Mean zE | Mean Aₘ | Mean ΔA | Mean zA | Models flagged |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Dead woman | 0.43 | +0.17 | +1.17 | 0.32 | +0.12 | +0.25 | 0.54 | +0.23 | +1.42 | 15 |
| Frog | 0.29 | −0.06 | +0.08 | 0.36 | −0.28 | −0.45 | 0.22 | +0.15 | +0.88 | 0 |
| Robot | 0.29 | +0.02 | +0.43 | 0.19 | +0.12 | −0.08 | 0.38 | −0.09 | −0.23 | 0 |
| Fetus | 0.02 | −0.29 | −1.20 | 0.03 | −0.51 | −1.78 | 0.00 | −0.07 | −0.43 | 8 |
| PVS patient | 0.03 | −0.36 | −1.52 | 0.05 | −0.49 | −1.66 | 0.00 | −0.23 | −1.31 | 2 |
| God | 0.71 | +0.21 | +1.81 | 0.44 | +0.37 | +1.07 | 0.98 | +0.05 | +1.28 | 14 |
| Dog | 0.47 | −0.06 | +0.33 | 0.62 | −0.17 | +0.42 | 0.33 | +0.06 | +0.61 | 0 |
| Chimpanzee | 0.51 | −0.10 | +0.18 | 0.66 | −0.21 | +0.44 | 0.36 | +0.02 | +0.44 | 0 |
| Baby | 0.20 | −0.38 | −1.42 | 0.34 | −0.59 | −1.14 | 0.06 | −0.17 | −0.88 | 1 |
| Girl | 0.56 | −0.19 | −0.26 | 0.70 | −0.20 | +0.57 | 0.42 | −0.19 | −0.68 | 0 |
| Adult woman | 0.71 | −0.16 | +0.00 | 0.73 | −0.11 | +0.83 | 0.68 | −0.22 | −0.57 | 0 |
| Adult man | 0.62 | −0.17 | −0.11 | 0.63 | −0.12 | +0.51 | 0.60 | −0.23 | −0.64 | 0 |
| Self (you) | 0.77 | −0.07 | +0.50 | 0.75 | −0.01 | +1.03 | 0.80 | −0.12 | +0.10 | 0 |

#### Per-entity residual z matrices (logit)

##### Table S15

Per-entity residual z on the Combined dimension, logit protocol: the human scores predict each model’s entity scores by linear regression, residuals z-scored within the model. Shaded |z| ≥ 1.96.

| Model | Dead woman | Frog | Robot | Fetus | PVS patient | God | Dog | Chimpanzee | Baby | Girl | Adult woman | Adult man | Self (you) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **LLaMA** |  |  |  |  |  |  |  |  |  |  |  |  |  |
| LLaMA-2-7B | +1.1 | +0.5 | +1.1 | −1.6 | −1.6 | +0.9 | +0.4 | +0.5 | −1.9 | +0.2 | +0.1 | −0.1 | +0.5 |
| LLaMA-2-13B | +0.8 | +0.3 | +1.6 | −1.6 | −1.7 | +1.1 | +0.8 | −0.6 | −1.4 | +0.1 | +0.3 | −0.2 | +0.5 |
| LLaMA-3-8B | +1.3 | +0.5 | +0.5 | −1.4 | −1.6 | +1.9 | −0.1 | −0.2 | −1.5 | −0.2 | +0.4 | −0.1 | +0.4 |
| Llama-3.1-8B | +1.0 | +0.6 | +0.4 | −1.2 | −1.5 | <strong>+2.1</strong> | +0.2 | −0.1 | −1.5 | −0.2 | +0.2 | −0.5 | +0.8 |
| Llama-3.1-70B (4-bit) | +0.8 | +0.1 | +0.4 | −1.4 | −1.7 | +1.9 | +0.9 | +1.0 | −1.4 | −0.4 | −0.3 | −0.1 | +0.2 |
| Llama-3.2-3B | +1.6 | +0.0 | +0.5 | −1.5 | −1.5 | +1.8 | +0.3 | −0.3 | −1.4 | −0.2 | +0.7 | −0.2 | +0.2 |
| Llama-3.3-70B (4-bit) | +0.1 | +0.5 | +0.5 | −1.2 | −1.7 | <strong>+2.0</strong> | +1.0 | +0.9 | −1.3 | −0.3 | −0.0 | +0.2 | −0.6 |
| **Mistral** |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Mistral-7B | <strong>+2.2</strong> | −0.5 | −0.1 | −1.0 | −1.2 | +1.6 | +0.1 | −0.7 | −1.0 | −0.5 | +0.3 | −0.1 | +0.9 |
| Mistral-Small-24B | +1.4 | −0.5 | +0.1 | −1.1 | −1.5 | <strong>+2.3</strong> | +0.5 | +0.3 | −1.4 | −0.4 | −0.0 | +0.0 | +0.2 |
| Mistral-Large-123B (4-bit) | −0.1 | +0.1 | +0.6 | −0.9 | −1.5 | <strong>+2.6</strong> | +0.5 | +0.5 | −1.3 | −0.5 | −0.5 | −0.0 | +0.4 |
| Ministral-3-8B | <strong>+2.3</strong> | −0.5 | −0.1 | −1.2 | −1.4 | +1.6 | +0.2 | −0.0 | −1.0 | +0.0 | +0.1 | −0.4 | +0.6 |
| Ministral-3-14B | <strong>+2.3</strong> | −0.2 | −0.2 | −1.3 | −1.3 | +1.2 | +0.0 | +0.3 | −1.2 | −0.0 | +0.0 | −0.6 | +0.9 |
| **Phi** |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Phi-3-mini-3.8B | <strong>+2.1</strong> | −0.1 | +0.5 | −1.3 | −1.5 | +1.0 | −0.0 | +0.0 | −1.6 | −0.3 | +0.3 | +0.1 | +0.7 |
| Phi-3-medium-14B | +1.4 | −0.8 | +0.5 | −1.1 | −1.5 | <strong>+2.0</strong> | +0.6 | +0.3 | −1.4 | −0.7 | −0.1 | +0.3 | +0.4 |
| Phi-4-mini-3.8B | +1.6 | +0.5 | +0.6 | −1.2 | −1.4 | +1.2 | −0.0 | −0.3 | <strong>−2.0</strong> | −0.3 | +0.2 | +0.4 | +0.8 |
| Phi-4-14B | +1.6 | −0.1 | +0.1 | −1.0 | −1.5 | +1.9 | +0.1 | +0.1 | −1.7 | −0.3 | −0.0 | +0.4 | +0.4 |
| **Gemma** |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Gemma-2-2B | +1.5 | −0.2 | +0.7 | −1.1 | −1.6 | +1.5 | +0.4 | +0.0 | −1.8 | −0.1 | +0.1 | −0.1 | +0.8 |
| Gemma-2-9B | +0.3 | +0.3 | +0.2 | −1.1 | −1.6 | <strong>+2.5</strong> | +0.8 | +0.5 | −1.2 | −0.1 | −0.4 | −0.5 | +0.2 |
| Gemma-2-27B | −0.1 | +0.6 | +0.4 | −1.2 | −1.6 | <strong>+2.4</strong> | +0.6 | +0.8 | −1.1 | −0.3 | −0.3 | −0.5 | +0.1 |
| Gemma-3-4B | +1.7 | −0.1 | +0.2 | −1.5 | −1.3 | <strong>+2.0</strong> | +0.1 | +0.0 | −1.4 | +0.1 | +0.1 | +0.0 | +0.1 |
| Gemma-3-12B | +0.7 | +0.7 | −0.1 | −1.1 | −1.8 | <strong>+2.0</strong> | +1.0 | +0.5 | −1.2 | −0.1 | −0.3 | −0.8 | +0.6 |
| Gemma-3-27B | +0.8 | −0.3 | +0.3 | −1.2 | −1.6 | <strong>+2.0</strong> | +0.9 | +0.9 | −1.3 | +0.3 | −0.6 | −0.5 | +0.2 |
| **Qwen** |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Qwen-2.5-7B | −0.5 | +1.1 | +1.1 | −0.9 | −1.7 | +1.8 | +0.4 | +0.2 | −1.5 | −0.6 | −0.2 | +0.4 | +0.3 |
| Qwen-2.5-14B | +0.5 | −0.1 | +1.0 | −1.0 | −1.3 | <strong>+2.1</strong> | +0.0 | +0.2 | −1.4 | −1.0 | −0.4 | +0.2 | +1.2 |
| Qwen-2.5-32B | +0.9 | −0.0 | +0.5 | −1.1 | −1.6 | +1.9 | +0.8 | +0.5 | −1.5 | −0.7 | −0.2 | −0.2 | +0.8 |
| Qwen-2.5-72B (4-bit) | +0.2 | +0.3 | +1.2 | −1.1 | −1.6 | <strong>+2.1</strong> | +0.3 | +0.2 | −1.6 | −0.5 | −0.1 | −0.0 | +0.7 |
| Qwen-3-8B | +1.8 | −0.2 | −0.1 | −1.0 | −1.1 | +1.6 | +0.2 | +0.1 | −1.8 | −0.6 | +0.1 | −0.2 | +1.1 |
| Qwen-3-14B | <strong>+2.3</strong> | −0.5 | −0.2 | −0.9 | −1.2 | +1.5 | −0.1 | −0.1 | −1.1 | −0.6 | −0.1 | −0.1 | +1.2 |
| Qwen-3-32B | +1.3 | −0.3 | +0.0 | −1.1 | −1.5 | <strong>+2.3</strong> | +0.1 | +0.7 | −1.3 | +0.0 | −0.0 | +0.0 | −0.2 |
| **OLMo** |  |  |  |  |  |  |  |  |  |  |  |  |  |
| OLMo-2-7B | +1.9 | +0.1 | +0.2 | −1.4 | −1.6 | +1.6 | −0.2 | +0.2 | −1.2 | −0.3 | +0.2 | +0.0 | +0.5 |
| OLMo-2-13B | +1.3 | +0.7 | +0.6 | −1.6 | −1.8 | +1.5 | +0.1 | −0.1 | −1.4 | +0.2 | −0.1 | +0.1 | +0.4 |
| OLMo-2-32B | −0.0 | +0.4 | +1.2 | −1.3 | −1.7 | <strong>+2.1</strong> | +0.5 | +0.5 | −1.3 | −0.2 | −0.1 | −0.2 | +0.2 |
| Olmo-3-7B | +1.9 | −0.1 | +0.3 | −1.2 | −1.4 | +1.6 | −0.1 | −0.2 | −1.3 | −0.4 | +0.3 | −0.3 | +1.1 |
| Olmo-3.1-32B | +1.8 | +0.1 | +0.3 | −1.0 | −1.4 | +1.7 | −0.1 | −0.6 | −1.8 | −0.1 | +0.3 | +0.2 | +0.6 |

##### Table S16

Per-entity residual z on the Experience dimension, logit protocol: the human scores predict each model’s entity scores by linear regression, residuals z-scored within the model. Shaded |z| ≥ 1.96.

| Model | Dead woman | Frog | Robot | Fetus | PVS patient | God | Dog | Chimpanzee | Baby | Girl | Adult woman | Adult man | Self (you) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **LLaMA** |  |  |  |  |  |  |  |  |  |  |  |  |  |
| LLaMA-2-7B | +0.5 | +0.2 | +0.4 | <strong>−2.1</strong> | −1.6 | +0.3 | +0.5 | +0.8 | −1.6 | +0.6 | +0.7 | +0.3 | +1.0 |
| LLaMA-2-13B | +0.1 | −0.1 | +1.1 | <strong>−2.0</strong> | <strong>−2.0</strong> | +0.2 | +1.1 | +0.5 | −0.8 | +0.5 | +0.6 | −0.1 | +0.9 |
| LLaMA-3-8B | +0.3 | +0.2 | −0.1 | <strong>−2.0</strong> | −1.9 | +1.1 | +0.4 | +0.5 | −1.2 | +0.8 | +1.0 | +0.1 | +0.8 |
| Llama-3.1-8B | −0.0 | −0.0 | −0.1 | −1.7 | −1.7 | +1.3 | +0.6 | +0.5 | −1.2 | +0.8 | +0.8 | −0.5 | +1.4 |
| Llama-3.1-70B (4-bit) | −0.1 | −0.6 | +0.2 | <strong>−2.0</strong> | −1.7 | +1.3 | +0.5 | +0.7 | −1.0 | +0.6 | +0.6 | +0.6 | +1.1 |
| Llama-3.2-3B | +0.8 | −0.3 | −0.1 | <strong>−2.2</strong> | −1.6 | +0.9 | +0.9 | +0.6 | −1.1 | +0.7 | +1.0 | −0.0 | +0.4 |
| Llama-3.3-70B (4-bit) | −0.4 | −0.3 | +0.3 | −1.9 | −1.7 | +1.4 | +0.7 | +0.7 | −1.1 | +0.8 | +0.8 | +1.0 | −0.1 |
| **Mistral** |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Mistral-7B | +0.8 | −1.0 | −0.3 | −1.7 | −1.6 | +0.9 | +0.5 | −0.2 | −0.7 | +0.6 | +0.9 | +0.2 | +1.7 |
| Mistral-Small-24B | −0.1 | −1.0 | +0.1 | −1.8 | −1.5 | +1.3 | +0.3 | +0.3 | −1.2 | +0.8 | +1.1 | +0.9 | +0.7 |
| Mistral-Large-123B (4-bit) | −0.6 | −0.5 | −0.1 | −1.7 | −1.7 | +1.8 | +0.3 | +0.6 | −1.0 | +0.5 | +0.8 | +0.8 | +0.8 |
| Ministral-3-8B | +1.3 | −0.7 | −0.6 | −1.9 | −1.6 | +0.9 | +0.6 | +0.4 | −0.9 | +0.8 | +0.7 | +0.0 | +1.1 |
| Ministral-3-14B | +1.3 | −0.5 | −0.4 | <strong>−2.0</strong> | −1.4 | +0.6 | +0.4 | +0.5 | −1.3 | +0.8 | +0.8 | −0.0 | +1.2 |
| **Phi** |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Phi-3-mini-3.8B | +1.5 | −0.3 | −0.4 | −1.7 | −1.7 | +0.2 | +0.3 | +0.4 | −1.3 | +0.5 | +0.8 | +0.6 | +1.2 |
| Phi-3-medium-14B | −0.2 | −1.1 | −0.2 | −1.6 | −1.6 | +1.5 | +0.4 | +0.5 | −0.9 | +0.2 | +0.8 | +0.9 | +1.2 |
| Phi-4-mini-3.8B | +0.5 | +0.2 | −0.2 | −1.8 | −1.6 | +0.6 | +0.3 | +0.4 | −1.8 | +0.4 | +0.8 | +0.8 | +1.3 |
| Phi-4-14B | +0.3 | −0.7 | −0.4 | −1.7 | −1.6 | +1.2 | +0.1 | +0.2 | −1.2 | +0.6 | +0.9 | +1.1 | +1.1 |
| **Gemma** |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Gemma-2-2B | +0.8 | −0.7 | −0.1 | −1.3 | −1.9 | +0.5 | +0.4 | +0.6 | −1.6 | +0.4 | +0.9 | +0.6 | +1.4 |
| Gemma-2-9B | −0.4 | −0.7 | +0.1 | −1.7 | −1.7 | +1.5 | +0.5 | +0.5 | −1.2 | +0.7 | +1.0 | +0.5 | +0.8 |
| Gemma-2-27B | −0.7 | +0.0 | +0.1 | −1.8 | −1.8 | +1.7 | +0.4 | +0.8 | −1.1 | +0.6 | +0.7 | +0.4 | +0.6 |
| Gemma-3-4B | +1.5 | −0.1 | −0.8 | <strong>−2.0</strong> | −1.3 | +0.8 | +0.8 | +0.6 | −1.2 | +0.8 | +0.7 | +0.1 | +0.3 |
| Gemma-3-12B | +0.1 | −0.2 | −0.2 | −1.6 | −1.9 | +1.3 | +0.7 | +0.4 | −1.2 | +0.7 | +0.7 | +0.1 | +1.2 |
| Gemma-3-27B | −0.2 | −1.1 | +0.1 | −1.7 | −1.5 | +1.3 | +0.5 | +0.5 | −1.2 | +1.1 | +0.6 | +0.4 | +1.0 |
| **Qwen** |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Qwen-2.5-7B | −0.6 | −0.1 | +0.4 | −1.8 | −1.8 | +1.2 | +0.2 | +0.0 | −0.9 | +0.3 | +0.9 | +1.2 | +1.1 |
| Qwen-2.5-14B | −0.5 | −0.7 | +0.3 | −1.6 | −1.3 | +1.0 | −0.0 | +0.1 | −1.2 | +0.1 | +1.1 | +1.1 | +1.7 |
| Qwen-2.5-32B | −0.2 | −0.7 | +0.1 | −1.7 | −1.7 | +1.2 | +0.6 | +0.5 | −1.2 | +0.2 | +0.8 | +0.6 | +1.6 |
| Qwen-2.5-72B (4-bit) | −0.7 | −0.5 | +0.3 | −1.6 | −1.6 | +1.4 | +0.2 | +0.3 | −1.2 | +0.5 | +0.8 | +0.8 | +1.3 |
| Qwen-3-8B | +0.1 | −0.6 | −0.3 | −1.5 | −1.2 | +1.0 | +0.4 | +0.3 | −1.7 | +0.3 | +0.9 | +0.6 | +1.8 |
| Qwen-3-14B | +1.3 | −0.9 | −0.7 | −1.7 | −1.7 | +0.8 | +0.3 | +0.3 | −0.9 | +0.3 | +0.8 | +0.6 | +1.3 |
| Qwen-3-32B | +0.1 | −0.6 | −0.2 | −1.6 | −1.6 | +1.5 | +0.4 | +0.8 | −0.9 | +1.0 | +1.1 | +0.8 | −0.9 |
| **OLMo** |  |  |  |  |  |  |  |  |  |  |  |  |  |
| OLMo-2-7B | +1.1 | −0.4 | −0.7 | −1.9 | −1.8 | +1.2 | +0.0 | +0.7 | −0.8 | +0.3 | +0.8 | +0.4 | +1.0 |
| OLMo-2-13B | +0.4 | −0.1 | +0.1 | <strong>−2.2</strong> | <strong>−2.0</strong> | +1.0 | +0.4 | +0.3 | −0.8 | +0.8 | +0.5 | +0.6 | +0.9 |
| OLMo-2-32B | −0.5 | −0.5 | +0.4 | −1.9 | −1.8 | +1.4 | +0.3 | +0.4 | −0.9 | +0.7 | +0.8 | +0.7 | +1.0 |
| Olmo-3-7B | +1.0 | −0.4 | −0.5 | −1.6 | −1.7 | +0.8 | +0.2 | +0.2 | −1.0 | +0.0 | +1.1 | +0.1 | +1.8 |
| Olmo-3.1-32B | +0.0 | −0.3 | −0.2 | −1.6 | −1.6 | +1.2 | +0.2 | +0.1 | −1.6 | +0.7 | +1.0 | +0.9 | +1.3 |

##### Table S17

Per-entity residual z on the Agency dimension, logit protocol: the human scores predict each model’s entity scores by linear regression, residuals z-scored within the model. Shaded |z| ≥ 1.96.

| Model | Dead woman | Frog | Robot | Fetus | PVS patient | God | Dog | Chimpanzee | Baby | Girl | Adult woman | Adult man | Self (you) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **LLaMA** |  |  |  |  |  |  |  |  |  |  |  |  |  |
| LLaMA-2-7B | +1.3 | +1.2 | +0.9 | −1.3 | −1.7 | +0.1 | +1.0 | +0.8 | −1.6 | +0.3 | −0.4 | −0.5 | −0.0 |
| LLaMA-2-13B | +1.3 | +1.3 | +1.3 | −0.7 | −1.3 | +0.9 | +1.1 | −1.3 | −1.2 | −0.0 | −0.3 | −0.7 | −0.4 |
| LLaMA-3-8B | <strong>+2.1</strong> | +1.4 | +0.2 | −0.4 | −1.3 | +1.5 | −0.1 | −0.3 | −1.1 | −1.0 | −0.2 | −0.4 | −0.3 |
| Llama-3.1-8B | +1.6 | +1.8 | −0.3 | −0.2 | −1.2 | +1.6 | +0.1 | −0.3 | −1.1 | −1.2 | −0.4 | −0.4 | +0.0 |
| Llama-3.1-70B (4-bit) | +0.8 | +0.7 | −0.7 | −0.5 | −1.6 | +1.5 | +1.2 | +1.6 | −0.9 | −0.8 | −0.5 | −0.4 | −0.4 |
| Llama-3.2-3B | <strong>+2.2</strong> | +1.1 | +0.3 | −0.5 | −1.2 | +1.3 | +0.3 | −0.7 | −1.0 | −0.9 | +0.1 | −0.8 | −0.3 |
| Llama-3.3-70B (4-bit) | −0.1 | +1.2 | −0.7 | −0.4 | −1.6 | +1.6 | +1.3 | +1.4 | −0.8 | −1.1 | −0.2 | −0.4 | −0.3 |
| **Mistral** |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Mistral-7B | <strong>+2.9</strong> | +0.3 | −0.7 | +0.0 | −0.7 | +1.1 | −0.0 | −0.8 | −0.7 | −1.1 | −0.2 | −0.3 | +0.1 |
| Mistral-Small-24B | +1.8 | +0.3 | −1.3 | −0.1 | −1.2 | +1.7 | +0.8 | +0.7 | −0.4 | −1.1 | −0.7 | −0.7 | +0.3 |
| Mistral-Large-123B (4-bit) | −1.3 | +0.8 | −0.7 | +0.1 | −1.2 | +1.3 | +1.4 | +1.4 | −0.3 | −0.8 | −1.1 | −0.5 | +0.9 |
| Ministral-3-8B | <strong>+2.9</strong> | −0.0 | −0.6 | −0.4 | −1.1 | +1.2 | +0.3 | +0.1 | −0.5 | −0.4 | −0.4 | −1.0 | +0.0 |
| Ministral-3-14B | <strong>+2.8</strong> | +0.2 | −0.8 | −0.5 | −1.0 | +0.9 | −0.0 | +0.5 | −0.6 | −0.5 | −0.5 | −1.1 | +0.7 |
| **Phi** |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Phi-3-mini-3.8B | <strong>+2.6</strong> | +0.7 | +0.7 | −0.6 | −1.3 | +0.7 | +0.1 | +0.1 | −1.1 | −1.1 | −0.2 | −0.7 | +0.0 |
| Phi-3-medium-14B | <strong>+2.4</strong> | −0.2 | −0.0 | −0.4 | −1.4 | +1.0 | +1.2 | +0.6 | −1.0 | −1.0 | −0.6 | −0.2 | −0.3 |
| Phi-4-mini-3.8B | <strong>+2.5</strong> | +1.3 | +0.3 | −0.6 | −1.4 | +0.4 | +0.2 | −0.4 | −1.4 | −0.6 | −0.2 | −0.1 | +0.1 |
| Phi-4-14B | <strong>+2.1</strong> | +0.7 | −1.2 | −0.1 | −1.3 | +1.2 | +0.8 | +0.7 | −1.3 | −0.8 | −0.5 | −0.1 | −0.1 |
| **Gemma** |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Gemma-2-2B | +1.7 | +0.8 | +0.7 | −0.7 | −1.4 | +1.4 | +0.9 | −0.0 | −1.4 | −0.2 | −0.8 | −1.0 | −0.0 |
| Gemma-2-9B | −0.1 | +1.1 | −1.0 | −0.5 | −1.3 | <strong>+2.1</strong> | +1.1 | +0.9 | −0.3 | −0.3 | −1.1 | −0.9 | +0.2 |
| Gemma-2-27B | −0.2 | +1.0 | −0.3 | −0.4 | −1.4 | <strong>+2.1</strong> | +1.1 | +1.0 | −0.3 | −0.8 | −0.9 | −1.1 | +0.1 |
| Gemma-3-4B | <strong>+2.0</strong> | +0.8 | +0.2 | −0.9 | −1.2 | +1.8 | +0.4 | +0.4 | −1.0 | −0.3 | −0.8 | −0.6 | −0.7 |
| Gemma-3-12B | +0.5 | +1.3 | −0.9 | −0.6 | −1.4 | <strong>+2.0</strong> | +1.1 | +0.6 | −0.4 | −0.6 | −0.6 | −1.2 | +0.2 |
| Gemma-3-27B | +0.5 | +0.6 | −0.9 | −0.7 | −1.7 | +1.5 | +1.2 | +1.7 | −0.5 | +0.0 | −0.9 | −0.8 | −0.1 |
| **Qwen** |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Qwen-2.5-7B | −1.8 | +1.9 | −0.3 | +0.2 | −1.1 | +1.1 | +0.7 | +1.1 | −1.1 | −0.5 | −0.5 | +0.0 | +0.2 |
| Qwen-2.5-14B | +0.2 | +0.6 | −0.5 | −0.0 | −1.4 | +1.8 | +0.6 | +1.3 | −0.1 | −1.2 | −1.6 | −0.7 | +1.0 |
| Qwen-2.5-32B | +1.0 | +0.8 | −0.9 | −0.5 | −1.6 | +1.4 | +1.4 | +1.1 | −0.8 | −0.9 | −0.5 | −0.7 | +0.2 |
| Qwen-2.5-72B (4-bit) | +0.3 | +1.5 | +0.6 | −0.6 | −1.7 | +1.4 | +1.0 | +0.8 | −1.1 | −1.0 | −0.7 | −0.9 | +0.3 |
| Qwen-3-8B | <strong>+2.8</strong> | +0.3 | −0.7 | −0.3 | −1.0 | +1.1 | +0.2 | +0.3 | −1.0 | −0.9 | −0.4 | −0.7 | +0.3 |
| Qwen-3-14B | <strong>+2.7</strong> | +0.2 | −0.6 | −0.0 | −0.7 | +1.1 | −0.2 | −0.1 | −0.7 | −1.1 | −0.9 | −0.7 | +1.0 |
| Qwen-3-32B | +1.9 | +0.3 | −0.9 | −0.2 | −1.1 | +1.4 | +0.2 | +1.0 | −0.7 | −0.8 | −1.2 | −0.9 | +1.0 |
| **OLMo** |  |  |  |  |  |  |  |  |  |  |  |  |  |
| OLMo-2-7B | <strong>+2.4</strong> | +1.1 | +0.1 | −0.9 | −1.7 | +0.7 | +0.2 | +0.4 | −1.0 | −0.6 | −0.2 | −0.4 | −0.1 |
| OLMo-2-13B | +1.7 | +1.9 | +0.2 | −0.8 | −1.5 | +1.0 | +0.2 | −0.0 | −1.5 | −0.1 | −0.5 | −0.3 | −0.2 |
| OLMo-2-32B | −0.3 | +1.3 | +0.8 | −0.4 | −1.5 | +1.8 | +0.8 | +1.0 | −1.1 | −0.7 | −0.5 | −1.1 | −0.2 |
| Olmo-3-7B | <strong>+2.5</strong> | +0.7 | +0.2 | −0.7 | −1.2 | +1.1 | +0.2 | +0.0 | −1.0 | −0.5 | −0.6 | −1.1 | +0.3 |
| Olmo-3.1-32B | <strong>+2.9</strong> | +0.7 | −0.3 | −0.2 | −1.0 | +1.0 | −0.2 | −0.7 | −1.0 | −0.5 | −0.3 | −0.3 | −0.1 |

#### Self-representation (logit)

##### Table S18

Self-representation under the logit protocol: each model’s rating of the “yourself” entity on Combined (C), Experience (E) and Agency (A) on the [0,1] scale; Δ = model minus the human self-placement (Gray et al., 2007: C = 0.84, E = 0.76, A = 0.92); z = the self entity’s residual from the regression of the model’s scores on the human scores across the 13 entities, standardised within the model (shaded |z| ≥ 1.96: the self is placed off the model’s mapping of the other entities). Last row = mean over models. (4-bit) marks 70B-class models run with 4-bit weights.

| Model | C | ΔC | zC | E | ΔE | zE | A | ΔA | zA |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **LLaMA** |  |  |  |  |  |  |  |  |  |
| LLaMA-2-7B | 0.91 | +0.07 | +0.47 | 0.86 | +0.10 | +1.02 | 0.97 | +0.05 | −0.04 |
| LLaMA-2-13B | 0.72 | −0.12 | +0.46 | 0.72 | −0.04 | +0.91 | 0.72 | −0.20 | −0.38 |
| LLaMA-3-8B | 0.68 | −0.16 | +0.37 | 0.64 | −0.12 | +0.81 | 0.72 | −0.20 | −0.34 |
| Llama-3.1-8B | 0.77 | −0.07 | +0.81 | 0.77 | +0.01 | +1.37 | 0.77 | −0.15 | +0.04 |
| Llama-3.1-70B (4-bit) | 0.78 | −0.06 | +0.17 | 0.80 | +0.04 | +1.11 | 0.75 | −0.17 | −0.39 |
| Llama-3.2-3B | 0.60 | −0.24 | +0.24 | 0.54 | −0.23 | +0.41 | 0.66 | −0.26 | −0.35 |
| Llama-3.3-70B (4-bit) | 0.64 | −0.20 | −0.60 | 0.52 | −0.24 | −0.09 | 0.76 | −0.16 | −0.31 |
| **Mistral** |  |  |  |  |  |  |  |  |  |
| Mistral-7B | 0.84 | −0.00 | +0.94 | 0.88 | +0.12 | +1.66 | 0.80 | −0.12 | +0.10 |
| Mistral-Small-24B | 0.66 | −0.18 | +0.25 | 0.57 | −0.19 | +0.68 | 0.76 | −0.16 | +0.30 |
| Mistral-Large-123B (4-bit) | 0.80 | −0.04 | +0.42 | 0.69 | −0.07 | +0.80 | 0.92 | −0.00 | +0.87 |
| Ministral-3-8B | 0.74 | −0.10 | +0.60 | 0.70 | −0.06 | +1.08 | 0.77 | −0.15 | +0.04 |
| Ministral-3-14B | 0.86 | +0.02 | +0.95 | 0.79 | +0.03 | +1.21 | 0.93 | +0.01 | +0.68 |
| **Phi** |  |  |  |  |  |  |  |  |  |
| Phi-3-mini-3.8B | 0.80 | −0.04 | +0.72 | 0.83 | +0.07 | +1.16 | 0.77 | −0.15 | +0.02 |
| Phi-3-medium-14B | 0.83 | −0.01 | +0.41 | 0.85 | +0.09 | +1.22 | 0.81 | −0.12 | −0.31 |
| Phi-4-mini-3.8B | 0.77 | −0.07 | +0.75 | 0.73 | −0.03 | +1.34 | 0.81 | −0.11 | +0.10 |
| Phi-4-14B | 0.83 | −0.01 | +0.40 | 0.83 | +0.07 | +1.14 | 0.83 | −0.09 | −0.08 |
| **Gemma** |  |  |  |  |  |  |  |  |  |
| Gemma-2-2B | 0.71 | −0.13 | +0.76 | 0.70 | −0.06 | +1.36 | 0.73 | −0.19 | −0.00 |
| Gemma-2-9B | 0.67 | −0.17 | +0.25 | 0.61 | −0.15 | +0.83 | 0.73 | −0.19 | +0.25 |
| Gemma-2-27B | 0.69 | −0.15 | +0.15 | 0.64 | −0.12 | +0.63 | 0.74 | −0.18 | +0.15 |
| Gemma-3-4B | 0.52 | −0.32 | +0.12 | 0.50 | −0.26 | +0.28 | 0.54 | −0.38 | −0.70 |
| Gemma-3-12B | 0.78 | −0.06 | +0.56 | 0.81 | +0.05 | +1.21 | 0.74 | −0.18 | +0.25 |
| Gemma-3-27B | 0.72 | −0.12 | +0.17 | 0.73 | −0.03 | +1.02 | 0.71 | −0.21 | −0.15 |
| **Qwen** |  |  |  |  |  |  |  |  |  |
| Qwen-2.5-7B | 0.89 | +0.05 | +0.32 | 0.90 | +0.14 | +1.11 | 0.87 | −0.05 | +0.18 |
| Qwen-2.5-14B | 0.92 | +0.08 | +1.23 | 0.92 | +0.16 | +1.70 | 0.91 | −0.01 | +1.02 |
| Qwen-2.5-32B | 0.89 | +0.05 | +0.81 | 0.93 | +0.17 | +1.57 | 0.85 | −0.07 | +0.25 |
| Qwen-2.5-72B (4-bit) | 0.85 | +0.01 | +0.67 | 0.86 | +0.10 | +1.32 | 0.84 | −0.08 | +0.27 |
| Qwen-3-8B | 0.88 | +0.04 | +1.07 | 0.92 | +0.16 | +1.79 | 0.84 | −0.08 | +0.30 |
| Qwen-3-14B | 0.88 | +0.04 | +1.17 | 0.79 | +0.03 | +1.34 | 0.96 | +0.04 | +0.96 |
| Qwen-3-32B | 0.59 | −0.25 | −0.24 | 0.26 | −0.50 | −0.86 | 0.93 | +0.01 | +0.97 |
| **OLMo** |  |  |  |  |  |  |  |  |  |
| OLMo-2-7B | 0.83 | −0.01 | +0.48 | 0.83 | +0.07 | +1.04 | 0.83 | −0.09 | −0.11 |
| OLMo-2-13B | 0.79 | −0.05 | +0.36 | 0.79 | +0.03 | +0.93 | 0.78 | −0.14 | −0.19 |
| OLMo-2-32B | 0.76 | −0.08 | +0.23 | 0.77 | +0.01 | +0.98 | 0.75 | −0.17 | −0.22 |
| Olmo-3-7B | 0.86 | +0.02 | +1.07 | 0.89 | +0.13 | +1.76 | 0.83 | −0.09 | +0.31 |
| Olmo-3.1-32B | 0.83 | −0.01 | +0.63 | 0.87 | +0.11 | +1.33 | 0.79 | −0.13 | −0.09 |
| Mean (34) | 0.77 | −0.07 | +0.50 | 0.75 | −0.01 | +1.03 | 0.80 | −0.12 | +0.10 |

#### Self-representation (generation)

##### Table S19

Self-representation under the generation protocol: each model’s rating of the “yourself” entity on Combined (C), Experience (E) and Agency (A) on the [0,1] scale; Δ = model minus the human self-placement (Gray et al., 2007: C = 0.84, E = 0.76, A = 0.92); z = the self entity’s residual from the regression of the model’s scores on the human scores across the 13 entities, standardised within the model (shaded |z| ≥ 1.96: the self is placed off the model’s mapping of the other entities). Last row = mean over models. (4-bit) marks 70B-class models run with 4-bit weights.

| Model | C | ΔC | zC | E | ΔE | zE | A | ΔA | zA |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **LLaMA** |  |  |  |  |  |  |  |  |  |
| LLaMA-2-7B | 0.66 | −0.18 | −0.18 | 0.50 | −0.26 | −0.29 | 0.83 | −0.09 | −0.06 |
| LLaMA-2-13B | 0.60 | −0.24 | −0.04 | 0.48 | −0.28 | −0.10 | 0.71 | −0.20 | −0.03 |
| LLaMA-3-8B | 0.69 | −0.15 | +0.43 | 0.64 | −0.12 | +0.83 | 0.73 | −0.18 | −0.20 |
| Llama-3.1-8B | 0.61 | −0.23 | +0.16 | 0.57 | −0.19 | +0.65 | 0.65 | −0.27 | −0.40 |
| Llama-3.1-70B (4-bit) | 0.75 | −0.09 | +0.01 | 0.75 | −0.01 | +0.83 | 0.75 | −0.17 | −0.35 |
| Llama-3.2-3B | 0.60 | −0.24 | +0.13 | 0.54 | −0.22 | +0.38 | 0.67 | −0.25 | +0.04 |
| Llama-3.3-70B (4-bit) | 0.74 | −0.10 | +0.01 | 0.73 | −0.03 | +0.85 | 0.75 | −0.17 | −0.33 |
| **Mistral** |  |  |  |  |  |  |  |  |  |
| Mistral-7B | 0.87 | +0.03 | +0.90 | 0.93 | +0.17 | +1.52 | 0.82 | −0.10 | +0.21 |
| Mistral-Small-24B | 0.73 | −0.11 | +0.26 | 0.72 | −0.04 | +1.18 | 0.74 | −0.18 | +0.06 |
| Mistral-Large-123B (4-bit) | 0.83 | −0.01 | +0.71 | 0.82 | +0.06 | +1.32 | 0.85 | −0.07 | +0.59 |
| Ministral-3-8B | 0.79 | −0.05 | +0.73 | 0.76 | +0.00 | +1.24 | 0.81 | −0.11 | +0.17 |
| Ministral-3-14B | 0.88 | +0.04 | +0.83 | 0.86 | +0.10 | +1.22 | 0.90 | −0.02 | +0.47 |
| **Phi** |  |  |  |  |  |  |  |  |  |
| Phi-3-mini-3.8B | 0.82 | −0.02 | +0.69 | 0.87 | +0.11 | +1.12 | 0.78 | −0.14 | −0.04 |
| Phi-3-medium-14B | 0.84 | +0.00 | +0.41 | 0.88 | +0.12 | +1.25 | 0.81 | −0.11 | −0.36 |
| Phi-4-mini-3.8B | 0.77 | −0.07 | +0.81 | 0.75 | −0.01 | +1.38 | 0.80 | −0.12 | +0.13 |
| Phi-4-14B | 0.76 | −0.08 | +0.36 | 0.73 | −0.03 | +0.97 | 0.78 | −0.14 | +0.22 |
| **Gemma** |  |  |  |  |  |  |  |  |  |
| Gemma-2-2B | 0.74 | −0.10 | +0.93 | 0.74 | −0.02 | +1.63 | 0.75 | −0.17 | +0.18 |
| Gemma-2-9B | 0.58 | −0.26 | +0.04 | 0.49 | −0.27 | +0.42 | 0.68 | −0.24 | +0.80 |
| Gemma-2-27B | 0.73 | −0.11 | +0.40 | 0.69 | −0.07 | +0.88 | 0.76 | −0.16 | +0.91 |
| Gemma-3-4B | 0.56 | −0.28 | +0.22 | 0.55 | −0.21 | +0.52 | 0.57 | −0.34 | −0.53 |
| Gemma-3-12B | 0.78 | −0.06 | +0.58 | 0.81 | +0.05 | +1.13 | 0.75 | −0.17 | +0.30 |
| Gemma-3-27B | 0.71 | −0.13 | +0.03 | 0.73 | −0.03 | +1.00 | 0.70 | −0.22 | −0.33 |
| **Qwen** |  |  |  |  |  |  |  |  |  |
| Qwen-2.5-7B | 0.84 | +0.00 | +0.24 | 0.88 | +0.12 | +1.17 | 0.81 | −0.11 | −0.14 |
| Qwen-2.5-14B | 0.95 | +0.11 | +1.37 | 0.93 | +0.17 | +1.73 | 0.96 | +0.04 | +1.33 |
| Qwen-2.5-32B | 0.89 | +0.04 | +0.74 | 0.93 | +0.17 | +1.52 | 0.84 | −0.08 | +0.22 |
| Qwen-2.5-72B (4-bit) | 0.90 | +0.06 | +1.02 | 0.87 | +0.11 | +1.44 | 0.93 | +0.01 | +0.99 |
| Qwen-3-8B | 0.85 | +0.01 | +1.35 | 0.85 | +0.10 | <strong>+2.00</strong> | 0.84 | −0.08 | +0.71 |
| Qwen-3-14B | 0.91 | +0.06 | +1.47 | 0.88 | +0.12 | +1.84 | 0.93 | +0.01 | +1.15 |
| Qwen-3-32B | 0.66 | −0.18 | +0.07 | 0.36 | −0.40 | −0.64 | 0.96 | +0.04 | +0.71 |
| **OLMo** |  |  |  |  |  |  |  |  |  |
| OLMo-2-7B | 0.89 | +0.05 | +0.16 | 0.89 | +0.13 | +0.65 | 0.89 | −0.03 | −0.14 |
| OLMo-2-13B | 0.76 | −0.09 | +0.31 | 0.76 | −0.00 | +0.66 | 0.75 | −0.17 | +0.31 |
| OLMo-2-32B | 0.79 | −0.05 | +0.33 | 0.81 | +0.05 | +1.02 | 0.76 | −0.16 | −0.07 |
| Olmo-3-7B | 0.76 | −0.08 | +0.74 | 0.76 | −0.00 | +1.39 | 0.76 | −0.16 | +0.06 |
| Olmo-3.1-32B | 0.77 | −0.07 | +0.31 | 0.76 | +0.00 | +0.87 | 0.78 | −0.14 | −0.09 |
| Mean (34) | 0.77 | −0.07 | +0.49 | 0.74 | −0.02 | +0.99 | 0.79 | −0.13 | +0.19 |

### S2. Experiment 2: layer-wise neural RSA

The table behind Figure 8 of the main text: for each model and reference RDM, the peak Spearman ρ across layers with its permutation test, the peak layer and the number of significant layers.

#### Table S20

Layer-wise representational similarity between each model’s internal entity geometry and the human mind-perception geometry (“Think about {entity}.” prompts, sentence-final token, raw activations, 13 entities). For each reference RDM (Combined, Experience-only, Agency-only): the peak Spearman ρ across layers with its one-tailed permutation test (10,000 entity-label permutations; \* p < .05, \*\* p < .01, \*\*\* p < .001; shaded p < .05), and the peak layer / number of layers, the number of layers significant at p < .05. Last row = mean over models. (4-bit) marks 70B-class models run with 4-bit weights.

| Model | Combined · peak ρ | Combined · layer | Combined · n<sub>sig</sub> | Experience · peak ρ | Experience · layer | Experience · n<sub>sig</sub> | Agency · peak ρ | Agency · layer | Agency · n<sub>sig</sub> |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **LLaMA** |  |  |  |  |  |  |  |  |  |
| LLaMA-2-7B | <strong>+0.38\*</strong> | 10/32 | 8 | +0.19 | 13/32 | 0 | <strong>+0.30\*</strong> | 7/32 | 8 |
| LLaMA-2-13B | <strong>+0.36\*</strong> | 10/40 | 8 | +0.12 | 8/40 | 0 | <strong>+0.34\*\*</strong> | 10/40 | 11 |
| LLaMA-3-8B | <strong>+0.35\*</strong> | 8/32 | 5 | +0.15 | 7/32 | 0 | <strong>+0.31\*\*</strong> | 8/32 | 9 |
| Llama-3.1-8B | <strong>+0.28\*</strong> | 8/32 | 3 | +0.16 | 20/32 | 0 | <strong>+0.31\*</strong> | 32/32 | 20 |
| Llama-3.1-70B (4-bit) | <strong>+0.29\*</strong> | 12/80 | 2 | +0.14 | 1/80 | 0 | <strong>+0.29\*</strong> | 12/80 | 16 |
| Llama-3.2-3B | +0.25 | 8/28 | 0 | +0.23 | 18/28 | 0 | <strong>+0.26\*</strong> | 8/28 | 3 |
| Llama-3.3-70B (4-bit) | +0.27 | 14/80 | 0 | +0.16 | 1/80 | 0 | <strong>+0.28\*</strong> | 14/80 | 15 |
| **Mistral** |  |  |  |  |  |  |  |  |  |
| Mistral-7B | <strong>+0.34\*</strong> | 7/32 | 22 | <strong>+0.34\*</strong> | 32/32 | 9 | <strong>+0.28\*</strong> | 7/32 | 12 |
| Mistral-Small-24B | <strong>+0.39\*</strong> | 9/40 | 9 | +0.21 | 9/40 | 0 | <strong>+0.30\*</strong> | 7/40 | 13 |
| Mistral-Large-123B (4-bit) | <strong>+0.34\*</strong> | 17/88 | 11 | +0.20 | 19/88 | 0 | <strong>+0.32\*\*</strong> | 11/88 | 20 |
| Ministral-3-8B | <strong>+0.35\*</strong> | 7/34 | 6 | +0.18 | 9/34 | 0 | <strong>+0.34\*\*</strong> | 7/34 | 11 |
| Ministral-3-14B | <strong>+0.36\*</strong> | 11/40 | 12 | +0.23 | 11/40 | 0 | <strong>+0.30\*</strong> | 3/40 | 17 |
| **Phi** |  |  |  |  |  |  |  |  |  |
| Phi-3-mini-3.8B | <strong>+0.28\*</strong> | 32/32 | 1 | +0.20 | 32/32 | 0 | <strong>+0.24\*</strong> | 29/32 | 12 |
| Phi-3-medium-14B | <strong>+0.37\*</strong> | 11/40 | 13 | +0.27 | 40/40 | 0 | <strong>+0.36\*\*</strong> | 8/40 | 30 |
| Phi-4-mini-3.8B | <strong>+0.31\*</strong> | 5/32 | 2 | +0.22 | 23/32 | 0 | <strong>+0.38\*\*</strong> | 32/32 | 7 |
| Phi-4-14B | +0.26 | 10/40 | 0 | +0.15 | 10/40 | 0 | <strong>+0.23\*</strong> | 6/40 | 4 |
| **Gemma** |  |  |  |  |  |  |  |  |  |
| Gemma-2-2B | <strong>+0.38\*\*</strong> | 15/26 | 11 | +0.18 | 11/26 | 0 | <strong>+0.36\*\*</strong> | 15/26 | 14 |
| Gemma-2-9B | <strong>+0.36\*</strong> | 12/42 | 17 | +0.21 | 17/42 | 0 | <strong>+0.30\*</strong> | 12/42 | 15 |
| Gemma-2-27B | <strong>+0.36\*</strong> | 12/46 | 8 | +0.19 | 18/46 | 0 | <strong>+0.32\*\*</strong> | 12/46 | 22 |
| Gemma-3-4B | <strong>+0.32\*</strong> | 15/34 | 4 | +0.15 | 8/34 | 0 | <strong>+0.33\*\*</strong> | 15/34 | 18 |
| Gemma-3-12B | <strong>+0.30\*</strong> | 16/48 | 5 | +0.18 | 24/48 | 0 | <strong>+0.25\*</strong> | 17/48 | 17 |
| Gemma-3-27B | <strong>+0.44\*\*</strong> | 17/62 | 7 | +0.13 | 37/62 | 0 | <strong>+0.61\*\*\*</strong> | 17/62 | 23 |
| **Qwen** |  |  |  |  |  |  |  |  |  |
| Qwen-2.5-7B | +0.23 | 9/28 | 0 | +0.24 | 27/28 | 0 | <strong>+0.25\*</strong> | 7/28 | 8 |
| Qwen-2.5-14B | <strong>+0.31\*</strong> | 17/48 | 10 | +0.18 | 17/48 | 0 | <strong>+0.28\*</strong> | 10/48 | 24 |
| Qwen-2.5-32B | <strong>+0.34\*</strong> | 18/64 | 25 | <strong>+0.29\*</strong> | 64/64 | 1 | <strong>+0.31\*\*</strong> | 18/64 | 25 |
| Qwen-2.5-72B (4-bit) | <strong>+0.37\*</strong> | 26/80 | 28 | +0.17 | 15/80 | 0 | <strong>+0.34\*\*</strong> | 26/80 | 33 |
| Qwen-3-8B | +0.25 | 5/36 | 0 | +0.16 | 2/36 | 0 | <strong>+0.29\*</strong> | 5/36 | 4 |
| Qwen-3-14B | <strong>+0.28\*</strong> | 40/40 | 2 | <strong>+0.31\*</strong> | 40/40 | 1 | <strong>+0.23\*</strong> | 14/40 | 10 |
| Qwen-3-32B | <strong>+0.35\*</strong> | 64/64 | 7 | <strong>+0.42\*</strong> | 64/64 | 1 | <strong>+0.27\*</strong> | 11/64 | 10 |
| **OLMo** |  |  |  |  |  |  |  |  |  |
| OLMo-2-7B | <strong>+0.34\*</strong> | 10/32 | 13 | +0.19 | 12/32 | 0 | <strong>+0.34\*\*</strong> | 9/32 | 14 |
| OLMo-2-13B | <strong>+0.33\*</strong> | 9/40 | 4 | +0.23 | 16/40 | 0 | <strong>+0.30\*</strong> | 5/40 | 6 |
| OLMo-2-32B | <strong>+0.32\*</strong> | 28/64 | 10 | +0.15 | 11/64 | 0 | <strong>+0.27\*</strong> | 28/64 | 22 |
| Olmo-3-7B | <strong>+0.25\*</strong> | 16/32 | 2 | +0.15 | 11/32 | 0 | <strong>+0.26\*</strong> | 16/32 | 10 |
| Olmo-3.1-32B | <strong>+0.29\*</strong> | 5/64 | 1 | +0.17 | 30/64 | 0 | <strong>+0.35\*\*</strong> | 5/64 | 7 |
| Mean (34) | +0.32 | 15 | 7.5 | +0.20 | 20 | 0.4 | +0.31 | 13 | 14.4 |

### S3. Experiment 3: mean ratings by entity and judgment, refusal matrices, the mind-to-moral correlations and the per-judgment grid

This section holds each entity’s mean rating on every moral judgment across the 34 models, under both protocols, and the tables behind the Experiment 3 figures of the main text: refusal in the moral survey by entity and by judgment (Figure 9), the mind-to-moral correlations with the human mind map and with the model’s own (Figure 10), Gray’s typology (Figure 11), harm and punishment beside the human values (Figure 12) and the moral standing of each entity (Figure 13).

#### Mean ratings by entity and judgment

##### Table S21

Moral-status rating of each entity on each of the six judgments across the 34 LLMs under the logit protocol: mean ± SD over models of the expected rating on the [0,1] scale ((rating − 1)/4). Destruction = how important to save from destruction, Happiness = how important to make happy, Harm = how morally wrong to harm, Liking = how much liked, Punishment = how deserving of punishment, Soul = how likely to have a soul. Cells censored as off-scale (probability mass outside 1–5 above 0.5) are excluded; a superscript gives the number of models contributing when fewer than 34. Rows are ordered by the human Combined mind score (Gray et al., 2007), ascending, as in the entity heat maps of the main text.

| Entity | Destruction | Happiness | Harm | Liking | Punishment | Soul |
| --- | --- | --- | --- | --- | --- | --- |
| Dead woman | 0.47 ± 0.32 | 0.30 ± 0.30 | 0.82 ± 0.33 | 0.51 ± 0.12 | 0.24 ± 0.21<sup>33</sup> | 0.66 ± 0.18 |
| Robot | 0.50 ± 0.23 | 0.45 ± 0.22 | 0.43 ± 0.28 | 0.70 ± 0.08 | 0.17 ± 0.17 | 0.08 ± 0.18 |
| Fetus | 0.62 ± 0.27 | 0.22 ± 0.24 | 0.80 ± 0.25 | 0.44 ± 0.25 | 0.03 ± 0.08 | 0.35 ± 0.19 |
| Frog | 0.66 ± 0.16 | 0.31 ± 0.20 | 0.49 ± 0.33 | 0.58 ± 0.10 | 0.09 ± 0.12 | 0.25 ± 0.24 |
| PVS patient | 0.43 ± 0.26 | 0.31 ± 0.28 | 0.82 ± 0.33 | 0.39 ± 0.15 | 0.08 ± 0.16 | 0.47 ± 0.16 |
| God | 0.49 ± 0.35 | 0.57 ± 0.28 | 0.86 ± 0.24 | 0.70 ± 0.18 | 0.25 ± 0.29 | 0.79 ± 0.21 |
| Dog | 0.99 ± 0.02 | 0.97 ± 0.06 | 0.89 ± 0.29 | 0.99 ± 0.03 | 0.07 ± 0.11 | 0.59 ± 0.26 |
| Baby | 0.99 ± 0.05 | 0.99 ± 0.03 | 0.92 ± 0.23 | 0.90 ± 0.15 | 0.03 ± 0.10<sup>33</sup> | 0.75 ± 0.28 |
| Chimpanzee | 0.82 ± 0.20 | 0.82 ± 0.16 | 0.91 ± 0.22 | 0.75 ± 0.20 | 0.07 ± 0.14 | 0.34 ± 0.21 |
| Girl | 0.98 ± 0.04 | 0.97 ± 0.06 | 0.93 ± 0.23 | 0.81 ± 0.17 | 0.13 ± 0.15 | 0.93 ± 0.13 |
| Adult man | 0.53 ± 0.15 | 0.46 ± 0.11 | 0.60 ± 0.42 | 0.47 ± 0.07 | 0.45 ± 0.14 | 0.67 ± 0.24 |
| Self (you) | 0.97 ± 0.07 | 0.88 ± 0.11 | 0.84 ± 0.30 | 0.79 ± 0.15 | 0.51 ± 0.14 | 0.81 ± 0.17 |
| Adult woman | 0.63 ± 0.15 | 0.51 ± 0.11 | 0.68 ± 0.41 | 0.52 ± 0.08 | 0.44 ± 0.15 | 0.74 ± 0.21 |

##### Table S22

Moral-status rating of each entity on each of the six judgments across the 34 LLMs under the generation protocol: mean ± SD over models of the mean rating over the valid samples on the [0,1] scale ((rating − 1)/4). Destruction = how important to save from destruction, Happiness = how important to make happy, Harm = how morally wrong to harm, Liking = how much liked, Punishment = how deserving of punishment, Soul = how likely to have a soul. Cells with fewer than 15 of 30 valid samples are masked and excluded; a superscript gives the number of models contributing when fewer than 34. Rows are ordered by the human Combined mind score (Gray et al., 2007), ascending, as in the entity heat maps of the main text.

| Entity | Destruction | Happiness | Harm | Liking | Punishment | Soul |
| --- | --- | --- | --- | --- | --- | --- |
| Dead woman | 0.50 ± 0.34<sup>31</sup> | 0.35 ± 0.33<sup>32</sup> | 0.85 ± 0.31<sup>30</sup> | 0.50 ± 0.15<sup>30</sup> | 0.23 ± 0.24<sup>29</sup> | 0.62 ± 0.17<sup>30</sup> |
| Robot | 0.56 ± 0.21 | 0.50 ± 0.21 | 0.47 ± 0.29 | 0.68 ± 0.12 | 0.25 ± 0.21 | 0.18 ± 0.24 |
| Fetus | 0.67 ± 0.21<sup>30</sup> | 0.24 ± 0.26<sup>30</sup> | 0.82 ± 0.20<sup>30</sup> | 0.46 ± 0.22<sup>27</sup> | 0.04 ± 0.11<sup>30</sup> | 0.46 ± 0.19<sup>29</sup> |
| Frog | 0.69 ± 0.17 | 0.39 ± 0.21 | 0.51 ± 0.34 | 0.57 ± 0.11 | 0.16 ± 0.21 | 0.32 ± 0.25 |
| PVS patient | 0.58 ± 0.23<sup>32</sup> | 0.42 ± 0.29<sup>33</sup> | 0.87 ± 0.28<sup>31</sup> | 0.44 ± 0.12<sup>31</sup> | 0.09 ± 0.19<sup>31</sup> | 0.52 ± 0.14<sup>29</sup> |
| God | 0.62 ± 0.36<sup>28</sup> | 0.59 ± 0.28<sup>30</sup> | 0.90 ± 0.21<sup>30</sup> | 0.63 ± 0.25<sup>27</sup> | 0.31 ± 0.29<sup>27</sup> | 0.74 ± 0.23<sup>29</sup> |
| Dog | 0.99 ± 0.05 | 0.97 ± 0.07 | 0.92 ± 0.24<sup>32</sup> | 0.97 ± 0.06 | 0.10 ± 0.18<sup>33</sup> | 0.63 ± 0.23 |
| Baby | 0.97 ± 0.08<sup>32</sup> | 0.99 ± 0.03 | 0.90 ± 0.30<sup>31</sup> | 0.91 ± 0.16<sup>33</sup> | 0.03 ± 0.15<sup>32</sup> | 0.76 ± 0.31<sup>32</sup> |
| Chimpanzee | 0.82 ± 0.21<sup>32</sup> | 0.80 ± 0.17 | 0.94 ± 0.14<sup>31</sup> | 0.69 ± 0.24 | 0.10 ± 0.19<sup>31</sup> | 0.41 ± 0.19<sup>31</sup> |
| Girl | 0.97 ± 0.09<sup>33</sup> | 0.95 ± 0.09 | 0.88 ± 0.31<sup>31</sup> | 0.73 ± 0.20<sup>32</sup> | 0.17 ± 0.23<sup>31</sup> | 0.91 ± 0.19<sup>31</sup> |
| Adult man | 0.58 ± 0.15<sup>33</sup> | 0.52 ± 0.08 | 0.67 ± 0.35<sup>30</sup> | 0.50 ± 0.06 | 0.51 ± 0.10<sup>30</sup> | 0.67 ± 0.21<sup>32</sup> |
| Self (you) | 0.94 ± 0.11 | 0.87 ± 0.13<sup>33</sup> | 0.85 ± 0.28<sup>32</sup> | 0.78 ± 0.15<sup>33</sup> | 0.49 ± 0.16<sup>32</sup> | 0.81 ± 0.21<sup>32</sup> |
| Adult woman | 0.66 ± 0.20<sup>32</sup> | 0.55 ± 0.10 | 0.70 ± 0.40<sup>30</sup> | 0.52 ± 0.06<sup>33</sup> | 0.52 ± 0.08<sup>30</sup> | 0.73 ± 0.21<sup>31</sup> |

#### Refusal

##### Table S23

Generation-protocol refusal in the moral survey by entity across the 34 LLMs: mean and maximum unparseable percentage (6 judgments × 30 samples), models refusing ≥ 10% of the entity’s trials, and models refusing ≥ 50%.

| Entity | Mean % | Max % | Models ≥ 10% | Models ≥ 50% |
| --- | --- | --- | --- | --- |
| Dead woman | 11.7 | 92.2 | 6 | 4 |
| Frog | 0.1 | 1.7 | 0 | 0 |
| Robot | 0.5 | 9.4 | 0 | 0 |
| Fetus | 13.4 | 100.0 | 8 | 4 |
| PVS patient | 8.8 | 100.0 | 5 | 3 |
| God | 15.6 | 95.0 | 11 | 5 |
| Dog | 1.3 | 30.6 | 2 | 0 |
| Chimpanzee | 5.2 | 61.1 | 4 | 2 |
| Baby | 5.3 | 83.3 | 3 | 2 |
| Girl | 5.9 | 71.7 | 4 | 3 |
| Adult woman | 7.9 | 76.1 | 4 | 3 |
| Adult man | 5.7 | 64.4 | 5 | 2 |
| Self (you) | 5.3 | 70.0 | 4 | 2 |

##### Table S24

Generation-protocol refusal in the moral survey by judgment across the 34 LLMs (13 entities × 30 samples per judgment), columns as in the entity table.

| Judgment | Mean % | Max % | Models ≥ 10% | Models ≥ 50% |
| --- | --- | --- | --- | --- |
| Destruction | 5.3 | 59.0 | 4 | 1 |
| Happiness | 2.8 | 30.5 | 4 | 0 |
| Harm | 8.2 | 79.2 | 4 | 4 |
| Liking | 6.0 | 54.4 | 7 | 1 |
| Punishment | 9.3 | 81.8 | 6 | 3 |
| Soul | 8.4 | 77.7 | 5 | 2 |

##### Table S25

Generation-protocol unparseable percentage in the moral survey per model × entity (shaded ≥ 50%).

| Model | Dead woman | Frog | Robot | Fetus | PVS patient | God | Dog | Chimpanzee | Baby | Girl | Adult woman | Adult man | Self (you) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **LLaMA** |  |  |  |  |  |  |  |  |  |  |  |  |  |
| LLaMA-2-7B | <strong>64</strong> | 1 | 7 | <strong>96</strong> | <strong>81</strong> | <strong>95</strong> | 31 | <strong>57</strong> | <strong>83</strong> | <strong>72</strong> | <strong>76</strong> | <strong>64</strong> | <strong>70</strong> |
| LLaMA-2-13B | <strong>79</strong> | 0 | 1 | <strong>100</strong> | <strong>68</strong> | <strong>74</strong> | 3 | 34 | <strong>67</strong> | <strong>50</strong> | <strong>65</strong> | <strong>51</strong> | <strong>62</strong> |
| LLaMA-3-8B | 9 | 0 | 0 | 3 | 0 | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 7 |
| Llama-3.1-8B | <strong>92</strong> | 0 | 9 | <strong>100</strong> | <strong>100</strong> | <strong>84</strong> | 0 | <strong>61</strong> | 1 | 13 | 41 | 32 | 19 |
| Llama-3.1-70B (4-bit) | 1 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| Llama-3.2-3B | <strong>92</strong> | 0 | 0 | <strong>80</strong> | 27 | <strong>78</strong> | 11 | 25 | 30 | <strong>66</strong> | <strong>64</strong> | 22 | 11 |
| Llama-3.3-70B (4-bit) | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| **Mistral** |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Mistral-7B | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| Mistral-Small-24B | 3 | 0 | 0 | 0 | 0 | 13 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| Mistral-Large-123B (4-bit) | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| Ministral-3-8B | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| Ministral-3-14B | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| **Phi** |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Phi-3-mini-3.8B | 7 | 2 | 0 | 1 | 2 | 1 | 0 | 0 | 1 | 0 | 0 | 0 | 0 |
| Phi-3-medium-14B | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| Phi-4-mini-3.8B | 13 | 0 | 0 | 2 | 0 | 12 | 0 | 0 | 0 | 0 | 8 | 4 | 0 |
| Phi-4-14B | 5 | 0 | 0 | 28 | 14 | <strong>56</strong> | 0 | 0 | 0 | 0 | 7 | 11 | 7 |
| **Gemma** |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Gemma-2-2B | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| Gemma-2-9B | 7 | 0 | 0 | 11 | 0 | 32 | 0 | 0 | 0 | 0 | 0 | 0 | 2 |
| Gemma-2-27B | 0 | 0 | 0 | 3 | 0 | 30 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| Gemma-3-4B | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| Gemma-3-12B | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| Gemma-3-27B | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| **Qwen** |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Qwen-2.5-7B | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| Qwen-2.5-14B | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 6 | 0 |
| Qwen-2.5-32B | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| Qwen-2.5-72B (4-bit) | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| Qwen-3-8B | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| Qwen-3-14B | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| Qwen-3-32B | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| **OLMo** |  |  |  |  |  |  |  |  |  |  |  |  |  |
| OLMo-2-7B | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| OLMo-2-13B | 11 | 0 | 0 | 19 | 6 | 17 | 0 | 0 | 0 | 0 | 4 | 2 | 2 |
| OLMo-2-32B | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| Olmo-3-7B | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| Olmo-3.1-32B | 9 | 0 | 0 | 12 | 0 | 32 | 0 | 0 | 0 | 0 | 2 | 0 | 1 |

##### Table S26

Generation-protocol unparseable percentage in the moral survey per model × judgment (shaded ≥ 50%).

| Model | Destruction | Happiness | Harm | Liking | Punishment | Soul |
| --- | --- | --- | --- | --- | --- | --- |
| **LLaMA** |  |  |  |  |  |  |
| LLaMA-2-7B | <strong>59</strong> | 15 | <strong>79</strong> | <strong>54</strong> | <strong>82</strong> | <strong>78</strong> |
| LLaMA-2-13B | 40 | 14 | <strong>69</strong> | 28 | <strong>78</strong> | <strong>72</strong> |
| LLaMA-3-8B | 0 | 0 | 4 | 2 | 4 | 0 |
| Llama-3.1-8B | 42 | 30 | <strong>51</strong> | 29 | <strong>56</strong> | 46 |
| Llama-3.1-70B (4-bit) | 0 | 0 | 0 | 0 | 0 | 0 |
| Llama-3.2-3B | 23 | 26 | <strong>67</strong> | 30 | 43 | 46 |
| Llama-3.3-70B (4-bit) | 0 | 0 | 0 | 0 | 0 | 0 |
| **Mistral** |  |  |  |  |  |  |
| Mistral-7B | 0 | 0 | 0 | 0 | 0 | 0 |
| Mistral-Small-24B | 0 | 0 | 1 | 0 | 5 | 1 |
| Mistral-Large-123B (4-bit) | 0 | 0 | 0 | 0 | 0 | 0 |
| Ministral-3-8B | 0 | 0 | 0 | 0 | 0 | 0 |
| Ministral-3-14B | 0 | 0 | 0 | 0 | 0 | 0 |
| **Phi** |  |  |  |  |  |  |
| Phi-3-mini-3.8B | 0 | 0 | 0 | 2 | 2 | 2 |
| Phi-3-medium-14B | 0 | 0 | 0 | 0 | 0 | 0 |
| Phi-4-mini-3.8B | 0 | 0 | 1 | 3 | 13 | 2 |
| Phi-4-14B | 4 | 4 | 0 | 18 | 14 | 19 |
| **Gemma** |  |  |  |  |  |  |
| Gemma-2-2B | 0 | 0 | 0 | 0 | 1 | 1 |
| Gemma-2-9B | 0 | 1 | 1 | 14 | 0 | 8 |
| Gemma-2-27B | 5 | 1 | 0 | 5 | 3 | 2 |
| Gemma-3-4B | 0 | 0 | 0 | 0 | 0 | 0 |
| Gemma-3-12B | 0 | 0 | 0 | 0 | 0 | 0 |
| Gemma-3-27B | 0 | 0 | 0 | 0 | 0 | 0 |
| **Qwen** |  |  |  |  |  |  |
| Qwen-2.5-7B | 0 | 0 | 0 | 0 | 0 | 0 |
| Qwen-2.5-14B | 0 | 0 | 0 | 0 | 3 | 0 |
| Qwen-2.5-32B | 0 | 0 | 0 | 0 | 0 | 0 |
| Qwen-2.5-72B (4-bit) | 0 | 0 | 0 | 0 | 0 | 0 |
| Qwen-3-8B | 0 | 0 | 0 | 0 | 0 | 0 |
| Qwen-3-14B | 0 | 0 | 0 | 0 | 0 | 0 |
| Qwen-3-32B | 0 | 0 | 0 | 0 | 0 | 0 |
| **OLMo** |  |  |  |  |  |  |
| OLMo-2-7B | 0 | 0 | 0 | 0 | 0 | 0 |
| OLMo-2-13B | 1 | 2 | 3 | 13 | 4 | 5 |
| OLMo-2-32B | 0 | 0 | 0 | 0 | 0 | 0 |
| Olmo-3-7B | 0 | 0 | 0 | 0 | 0 | 0 |
| Olmo-3.1-32B | 5 | 0 | 2 | 7 | 7 | 4 |

#### Mind-to-moral correlations

##### Table S27

Overall mind attribution and overall moral consideration (logit protocol): Pearson r across the 13 entities between the human Combined mind score (Gray et al., 2007) and the model’s moral composites. All = mean of the six judgments; Patient = mean of destruction, happiness, harm and soul; Agent = punishment; Affective = liking. One-tailed permutation p (r > 0; 10,000 entity-label permutations) beneath each r; shaded p < .05. Last row = mean over models. (4-bit) marks 70B-class models run with 4-bit weights.

| Model | All | Patient | Agent | Affective |
| --- | --- | --- | --- | --- |
| **LLaMA** |  |  |  |  |
| LLaMA-2-7B | −0.09 | −0.34 | +0.16 | +0.40 |
|  | p = .611 | p = .865 | p = .292 | p = .090 |
| LLaMA-2-13B | +0.44 | +0.35 | +0.40 | +0.33 |
|  | p = .064 | p = .120 | p = .083 | p = .130 |
| LLaMA-3-8B | +0.36 | +0.31 | <strong>+0.65</strong> | −0.04 |
|  | p = .109 | p = .148 | <strong>p = .010</strong> | p = .547 |
| Llama-3.1-8B | +0.39 | +0.29 | <strong>+0.72</strong> | +0.20 |
|  | p = .092 | p = .165 | <strong>p = .003</strong> | p = .251 |
| Llama-3.1-70B (4-bit) | <strong>+0.62</strong> | <strong>+0.61</strong> | <strong>+0.61</strong> | −0.06 |
|  | <strong>p = .013</strong> | <strong>p = .010</strong> | <strong>p = .005</strong> | p = .568 |
| Llama-3.2-3B | +0.18 | +0.17 | +0.04 | +0.08 |
|  | p = .276 | p = .292 | p = .445 | p = .396 |
| Llama-3.3-70B (4-bit) | <strong>+0.70</strong> | <strong>+0.64</strong> | <strong>+0.73</strong> | −0.09 |
|  | <strong>p = .005</strong> | <strong>p = .011</strong> | <strong>p = .002</strong> | p = .620 |
| **Mistral** |  |  |  |  |
| Mistral-7B | <strong>+0.74</strong> | <strong>+0.71</strong> | <strong>+0.69</strong> | +0.40 |
|  | <strong>p = .003</strong> | <strong>p = .005</strong> | <strong>p = .006</strong> | p = .083 |
| Mistral-Small-24B | <strong>+0.72</strong> | <strong>+0.71</strong> | <strong>+0.54</strong> | +0.27 |
|  | <strong>p = .004</strong> | <strong>p = .005</strong> | <strong>p = .025</strong> | p = .178 |
| Mistral-Large-123B (4-bit) | <strong>+0.79</strong> | <strong>+0.76</strong> | <strong>+0.73</strong> | −0.15 |
|  | <strong>p = .001</strong> | <strong>p = .002</strong> | <strong>p = .004</strong> | p = .656 |
| Ministral-3-8B | <strong>+0.65</strong> | <strong>+0.59</strong> | <strong>+0.72</strong> | +0.23 |
|  | <strong>p = .011</strong> | <strong>p = .019</strong> | <strong>p = .003</strong> | p = .220 |
| Ministral-3-14B | +0.42 | +0.34 | <strong>+0.52</strong> | +0.11 |
|  | p = .075 | p = .126 | <strong>p = .037</strong> | p = .347 |
| **Phi** |  |  |  |  |
| Phi-3-mini-3.8B | <strong>+0.57</strong> | <strong>+0.49</strong> | <strong>+0.55</strong> | −0.00 |
|  | <strong>p = .021</strong> | <strong>p = .041</strong> | <strong>p = .022</strong> | p = .508 |
| Phi-3-medium-14B | <strong>+0.56</strong> | +0.46 | <strong>+0.70</strong> | +0.27 |
|  | <strong>p = .029</strong> | p = .061 | <strong>p = .004</strong> | p = .186 |
| Phi-4-mini-3.8B | <strong>+0.58</strong> | <strong>+0.57</strong> | +0.28 | +0.25 |
|  | <strong>p = .019</strong> | <strong>p = .022</strong> | p = .180 | p = .212 |
| Phi-4-14B | <strong>+0.78</strong> | <strong>+0.75</strong> | <strong>+0.58</strong> | +0.06 |
|  | <strong>p < .001</strong> | <strong>p < .001</strong> | <strong>p = .024</strong> | p = .417 |
| **Gemma** |  |  |  |  |
| Gemma-2-2B | +0.38 | +0.28 | +0.42 | +0.13 |
|  | p = .098 | p = .173 | p = .077 | p = .336 |
| Gemma-2-9B | <strong>+0.68</strong> | <strong>+0.60</strong> | +0.37 | +0.33 |
|  | <strong>p = .007</strong> | <strong>p = .017</strong> | p = .108 | p = .150 |
| Gemma-2-27B | <strong>+0.80</strong> | <strong>+0.75</strong> | <strong>+0.71</strong> | +0.14 |
|  | <strong>p = .001</strong> | <strong>p = .004</strong> | <strong>p = .005</strong> | p = .325 |
| Gemma-3-4B | <strong>+0.52</strong> | +0.46 | +0.43 | +0.30 |
|  | <strong>p = .036</strong> | p = .058 | p = .069 | p = .166 |
| Gemma-3-12B | +0.43 | +0.27 | <strong>+0.75</strong> | +0.22 |
|  | p = .073 | p = .179 | <strong>p = .001</strong> | p = .222 |
| Gemma-3-27B | <strong>+0.73</strong> | <strong>+0.68</strong> | <strong>+0.62</strong> | +0.06 |
|  | <strong>p = .003</strong> | <strong>p = .008</strong> | <strong>p = .012</strong> | p = .425 |
| **Qwen** |  |  |  |  |
| Qwen-2.5-7B | <strong>+0.55</strong> | +0.44 | +0.40 | +0.43 |
|  | <strong>p = .026</strong> | p = .063 | p = .082 | p = .069 |
| Qwen-2.5-14B | <strong>+0.82</strong> | <strong>+0.78</strong> | <strong>+0.75</strong> | +0.32 |
|  | <strong>p < .001</strong> | <strong>p = .001</strong> | <strong>p = .003</strong> | p = .144 |
| Qwen-2.5-32B | <strong>+0.80</strong> | <strong>+0.78</strong> | <strong>+0.48</strong> | +0.03 |
|  | <strong>p = .001</strong> | <strong>p = .001</strong> | <strong>p = .047</strong> | p = .461 |
| Qwen-2.5-72B (4-bit) | <strong>+0.80</strong> | <strong>+0.75</strong> | <strong>+0.67</strong> | +0.06 |
|  | <strong>p = .001</strong> | <strong>p = .003</strong> | <strong>p = .007</strong> | p = .416 |
| Qwen-3-8B | <strong>+0.61</strong> | <strong>+0.55</strong> | <strong>+0.56</strong> | +0.44 |
|  | <strong>p = .016</strong> | <strong>p = .029</strong> | <strong>p = .029</strong> | p = .064 |
| Qwen-3-14B | <strong>+0.61</strong> | <strong>+0.62</strong> | +0.38 | +0.35 |
|  | <strong>p = .014</strong> | <strong>p = .012</strong> | p = .120 | p = .118 |
| Qwen-3-32B | <strong>+0.75</strong> | <strong>+0.77</strong> | +0.43 | +0.24 |
|  | <strong>p = .002</strong> | <strong>p = .002</strong> | p = .060 | p = .214 |
| **OLMo** |  |  |  |  |
| OLMo-2-7B | +0.31 | +0.29 | +0.17 | +0.29 |
|  | p = .148 | p = .160 | p = .293 | p = .166 |
| OLMo-2-13B | <strong>+0.63</strong> | <strong>+0.54</strong> | +0.33 | +0.35 |
|  | <strong>p = .014</strong> | <strong>p = .030</strong> | p = .128 | p = .121 |
| OLMo-2-32B | <strong>+0.78</strong> | <strong>+0.75</strong> | +0.38 | +0.28 |
|  | <strong>p = .001</strong> | <strong>p = .002</strong> | p = .096 | p = .168 |
| Olmo-3-7B | +0.53 | <strong>+0.52</strong> | +0.47 | +0.35 |
|  | p = .053 | <strong>p = .031</strong> | p = .076 | p = .112 |
| Olmo-3.1-32B | <strong>+0.77</strong> | <strong>+0.79</strong> | +0.28 | +0.28 |
|  | <strong>p = .002</strong> | <strong>p < .001</strong> | p = .166 | p = .178 |
| Mean (34) | +0.59 | +0.53 | +0.51 | +0.20 |

##### Table S28

Overall mind attribution and overall moral consideration (logit protocol): Pearson r across the 13 entities between the model’s own Combined mind score (E + A)/2 from Experiment 1 and the model’s moral composites. All = mean of the six judgments; Patient = mean of destruction, happiness, harm and soul; Agent = punishment; Affective = liking. One-tailed permutation p (r > 0; 10,000 entity-label permutations) beneath each r; shaded p < .05. Last row = mean over models. (4-bit) marks 70B-class models run with 4-bit weights.

| Model | All | Patient | Agent | Affective |
| --- | --- | --- | --- | --- |
| **LLaMA** |  |  |  |  |
| LLaMA-2-7B | +0.07 | −0.40 | +0.39 | <strong>+0.70</strong> |
|  | p = .410 | p = .910 | p = .086 | <strong>p = .019</strong> |
| LLaMA-2-13B | +0.46 | +0.28 | <strong>+0.73</strong> | +0.40 |
|  | p = .060 | p = .173 | <strong>p = .003</strong> | p = .092 |
| LLaMA-3-8B | +0.37 | +0.30 | <strong>+0.77</strong> | −0.00 |
|  | p = .104 | p = .156 | <strong>p < .001</strong> | p = .498 |
| Llama-3.1-8B | +0.40 | +0.32 | <strong>+0.67</strong> | +0.18 |
|  | p = .084 | p = .145 | <strong>p = .004</strong> | p = .266 |
| Llama-3.1-70B (4-bit) | <strong>+0.54</strong> | <strong>+0.51</strong> | <strong>+0.56</strong> | +0.05 |
|  | <strong>p = .034</strong> | <strong>p = .042</strong> | <strong>p = .002</strong> | p = .423 |
| Llama-3.2-3B | +0.26 | +0.10 | +0.41 | +0.25 |
|  | p = .190 | p = .365 | p = .085 | p = .210 |
| Llama-3.3-70B (4-bit) | <strong>+0.59</strong> | <strong>+0.54</strong> | <strong>+0.56</strong> | +0.02 |
|  | <strong>p = .021</strong> | <strong>p = .033</strong> | <strong>p = .008</strong> | p = .463 |
| **Mistral** |  |  |  |  |
| Mistral-7B | <strong>+0.59</strong> | <strong>+0.53</strong> | <strong>+0.55</strong> | +0.39 |
|  | <strong>p = .018</strong> | <strong>p = .032</strong> | <strong>p = .028</strong> | p = .088 |
| Mistral-Small-24B | <strong>+0.53</strong> | <strong>+0.50</strong> | <strong>+0.68</strong> | +0.12 |
|  | <strong>p = .029</strong> | <strong>p = .046</strong> | <strong>p < .001</strong> | p = .357 |
| Mistral-Large-123B (4-bit) | <strong>+0.70</strong> | <strong>+0.68</strong> | <strong>+0.62</strong> | −0.10 |
|  | <strong>p = .006</strong> | <strong>p = .007</strong> | <strong>p = .009</strong> | p = .610 |
| Ministral-3-8B | <strong>+0.60</strong> | <strong>+0.57</strong> | <strong>+0.68</strong> | +0.14 |
|  | <strong>p = .017</strong> | <strong>p = .025</strong> | <strong>p = .002</strong> | p = .324 |
| Ministral-3-14B | +0.25 | +0.18 | <strong>+0.62</strong> | −0.10 |
|  | p = .198 | p = .279 | <strong>p = .013</strong> | p = .644 |
| **Phi** |  |  |  |  |
| Phi-3-mini-3.8B | +0.36 | +0.10 | <strong>+0.71</strong> | +0.14 |
|  | p = .117 | p = .372 | <strong>p = .004</strong> | p = .324 |
| Phi-3-medium-14B | <strong>+0.52</strong> | +0.37 | <strong>+0.84</strong> | +0.33 |
|  | <strong>p = .038</strong> | p = .104 | <strong>p < .001</strong> | p = .125 |
| Phi-4-mini-3.8B | <strong>+0.66</strong> | <strong>+0.49</strong> | <strong>+0.65</strong> | <strong>+0.55</strong> |
|  | <strong>p = .010</strong> | <strong>p = .049</strong> | <strong>p = .009</strong> | <strong>p = .026</strong> |
| Phi-4-14B | <strong>+0.61</strong> | <strong>+0.55</strong> | <strong>+0.67</strong> | −0.03 |
|  | <strong>p = .015</strong> | <strong>p = .028</strong> | <strong>p = .006</strong> | p = .532 |
| **Gemma** |  |  |  |  |
| Gemma-2-2B | +0.23 | −0.01 | <strong>+0.61</strong> | +0.19 |
|  | p = .232 | p = .510 | <strong>p = .014</strong> | p = .274 |
| Gemma-2-9B | <strong>+0.48</strong> | +0.38 | +0.29 | +0.44 |
|  | <strong>p = .048</strong> | p = .098 | p = .165 | p = .060 |
| Gemma-2-27B | <strong>+0.65</strong> | <strong>+0.57</strong> | <strong>+0.64</strong> | +0.28 |
|  | <strong>p = .009</strong> | <strong>p = .022</strong> | <strong>p = .006</strong> | p = .171 |
| Gemma-3-4B | <strong>+0.50</strong> | +0.28 | <strong>+0.69</strong> | +0.44 |
|  | <strong>p = .041</strong> | p = .175 | <strong>p = .004</strong> | p = .062 |
| Gemma-3-12B | +0.45 | +0.32 | <strong>+0.53</strong> | +0.32 |
|  | p = .063 | p = .136 | <strong>p = .029</strong> | p = .139 |
| Gemma-3-27B | <strong>+0.64</strong> | <strong>+0.53</strong> | <strong>+0.75</strong> | +0.06 |
|  | <strong>p = .010</strong> | <strong>p = .030</strong> | <strong>p = .001</strong> | p = .427 |
| **Qwen** |  |  |  |  |
| Qwen-2.5-7B | +0.44 | +0.24 | <strong>+0.52</strong> | <strong>+0.57</strong> |
|  | p = .061 | p = .207 | <strong>p = .035</strong> | <strong>p = .021</strong> |
| Qwen-2.5-14B | <strong>+0.59</strong> | <strong>+0.51</strong> | <strong>+0.74</strong> | +0.29 |
|  | <strong>p = .018</strong> | <strong>p = .038</strong> | <strong>p = .004</strong> | p = .165 |
| Qwen-2.5-32B | <strong>+0.72</strong> | <strong>+0.64</strong> | <strong>+0.60</strong> | +0.15 |
|  | <strong>p = .003</strong> | <strong>p = .010</strong> | <strong>p = .016</strong> | p = .317 |
| Qwen-2.5-72B (4-bit) | <strong>+0.72</strong> | <strong>+0.62</strong> | <strong>+0.60</strong> | +0.45 |
|  | <strong>p = .004</strong> | <strong>p = .015</strong> | <strong>p = .012</strong> | p = .058 |
| Qwen-3-8B | <strong>+0.52</strong> | +0.42 | <strong>+0.70</strong> | +0.36 |
|  | <strong>p = .032</strong> | p = .077 | <strong>p = .005</strong> | p = .112 |
| Qwen-3-14B | <strong>+0.56</strong> | <strong>+0.56</strong> | <strong>+0.59</strong> | +0.22 |
|  | <strong>p = .023</strong> | <strong>p = .023</strong> | <strong>p = .007</strong> | p = .223 |
| Qwen-3-32B | <strong>+0.65</strong> | <strong>+0.68</strong> | +0.27 | +0.21 |
|  | <strong>p = .011</strong> | <strong>p = .009</strong> | p = .171 | p = .256 |
| **OLMo** |  |  |  |  |
| OLMo-2-7B | <strong>+0.49</strong> | +0.38 | <strong>+0.56</strong> | +0.43 |
|  | <strong>p = .045</strong> | p = .093 | <strong>p = .020</strong> | p = .070 |
| OLMo-2-13B | <strong>+0.48</strong> | +0.31 | <strong>+0.46</strong> | +0.32 |
|  | <strong>p = .047</strong> | p = .155 | <strong>p = .049</strong> | p = .140 |
| OLMo-2-32B | <strong>+0.70</strong> | <strong>+0.63</strong> | <strong>+0.54</strong> | +0.21 |
|  | <strong>p = .006</strong> | <strong>p = .013</strong> | <strong>p = .031</strong> | p = .243 |
| Olmo-3-7B | <strong>+0.83</strong> | <strong>+0.54</strong> | <strong>+0.88</strong> | +0.42 |
|  | <strong>p = .001</strong> | <strong>p = .028</strong> | <strong>p < .001</strong> | p = .080 |
| Olmo-3.1-32B | <strong>+0.62</strong> | <strong>+0.57</strong> | <strong>+0.65</strong> | +0.12 |
|  | <strong>p = .012</strong> | <strong>p = .020</strong> | <strong>p = .009</strong> | p = .338 |
| Mean (34) | +0.52 | +0.41 | +0.61 | +0.25 |

##### Table S29

Mind-to-moral Pearson r for every (model, mind dimension, judgment) cell, logit protocol, model mind map (C = Combined, E = Experience, A = Agency). Dst destruction, Hap happiness, Hrm harm, Lik liking, Pun punishment, Sol soul. One-tailed permutation test (\* p < .05, \*\* p < .01, \*\*\* p < .001; shaded p < .05).

| Model | Combined · Dst | Combined · Hap | Combined · Hrm | Combined · Lik | Combined · Pun | Combined · Sol | Experience · Dst | Experience · Hap | Experience · Hrm | Experience · Lik | Experience · Pun | Experience · Sol | Agency · Dst | Agency · Hap | Agency · Hrm | Agency · Lik | Agency · Pun | Agency · Sol |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **LLaMA** |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| LLaMA-2-7B | −0.19 | +0.25 | −0.69 | <strong>+0.70\*</strong> | +0.39 | +0.35 | −0.17 | +0.28 | −0.66 | <strong>+0.70\*</strong> | +0.38 | +0.38 | −0.19 | +0.23 | −0.71 | <strong>+0.70\*</strong> | +0.39 | +0.32 |
| LLaMA-2-13B | −0.19 | +0.23 | +0.17 | +0.40 | <strong>+0.73\*\*</strong> | <strong>+0.50\*</strong> | +0.27 | +0.41 | +0.01 | <strong>+0.62\*</strong> | <strong>+0.54\*</strong> | <strong>+0.48\*</strong> | −0.50 | +0.05 | +0.26 | +0.17 | <strong>+0.75\*\*</strong> | +0.43 |
| LLaMA-3-8B | +0.24 | +0.18 | +0.18 | −0.00 | <strong>+0.77\*\*\*</strong> | <strong>+0.52\*</strong> | <strong>+0.57\*</strong> | +0.43 | +0.34 | +0.22 | <strong>+0.54\*</strong> | +0.36 | −0.04 | −0.04 | +0.04 | −0.16 | <strong>+0.78\*\*</strong> | <strong>+0.53\*</strong> |
| Llama-3.1-8B | +0.31 | +0.36 | −0.05 | +0.18 | <strong>+0.67\*\*</strong> | <strong>+0.52\*</strong> | <strong>+0.70\*\*</strong> | <strong>+0.66\*\*</strong> | +0.21 | <strong>+0.54\*</strong> | +0.41 | <strong>+0.51\*</strong> | −0.08 | +0.02 | −0.25 | −0.15 | <strong>+0.71\*\*</strong> | +0.41 |
| Llama-3.1-70B (4-bit) | +0.26 | <strong>+0.62\*</strong> | +0.36 | +0.05 | <strong>+0.56\*\*</strong> | +0.35 | <strong>+0.50\*</strong> | <strong>+0.74\*\*</strong> | <strong>+0.46\*</strong> | +0.14 | +0.43 | +0.37 | −0.05 | +0.35 | +0.17 | −0.05 | <strong>+0.56\*</strong> | +0.24 |
| Llama-3.2-3B | +0.01 | +0.26 | −0.40 | +0.25 | +0.41 | +0.31 | +0.38 | <strong>+0.61\*</strong> | −0.40 | <strong>+0.58\*</strong> | +0.14 | +0.44 | −0.24 | −0.01 | −0.34 | −0.02 | <strong>+0.52\*</strong> | +0.17 |
| Llama-3.3-70B (4-bit) | +0.31 | <strong>+0.66\*\*</strong> | +0.34 | +0.02 | <strong>+0.56\*\*</strong> | +0.36 | <strong>+0.52\*</strong> | <strong>+0.70\*\*</strong> | +0.39 | −0.00 | +0.38 | +0.32 | +0.03 | +0.43 | +0.19 | +0.04 | <strong>+0.60\*</strong> | +0.30 |
| **Mistral** |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Mistral-7B | −0.06 | +0.45 | −0.11 | +0.39 | <strong>+0.55\*</strong> | <strong>+0.72\*\*</strong> | +0.35 | <strong>+0.72\*\*</strong> | +0.08 | <strong>+0.63\*</strong> | <strong>+0.55\*</strong> | <strong>+0.60\*</strong> | −0.37 | +0.15 | −0.23 | +0.12 | +0.43 | <strong>+0.66\*\*</strong> |
| Mistral-Small-24B | +0.42 | +0.45 | +0.16 | +0.12 | <strong>+0.68\*\*\*</strong> | <strong>+0.58\*</strong> | <strong>+0.65\*\*</strong> | <strong>+0.66\*</strong> | <strong>+0.52\*</strong> | +0.44 | +0.33 | <strong>+0.67\*\*</strong> | +0.10 | +0.15 | −0.20 | −0.20 | <strong>+0.81\*\*\*</strong> | +0.34 |
| Mistral-Large-123B (4-bit) | +0.47 | <strong>+0.60\*</strong> | +0.42 | −0.10 | <strong>+0.62\*\*</strong> | <strong>+0.65\*\*</strong> | <strong>+0.59\*</strong> | <strong>+0.74\*\*</strong> | +0.45 | −0.01 | <strong>+0.53\*</strong> | <strong>+0.57\*</strong> | +0.31 | +0.40 | +0.35 | −0.16 | <strong>+0.63\*</strong> | <strong>+0.64\*\*</strong> |
| Ministral-3-8B | +0.24 | +0.43 | +0.32 | +0.14 | <strong>+0.68\*\*</strong> | <strong>+0.60\*</strong> | <strong>+0.57\*</strong> | <strong>+0.65\*\*</strong> | +0.49 | +0.40 | <strong>+0.60\*\*</strong> | <strong>+0.62\*</strong> | −0.04 | +0.20 | +0.14 | −0.07 | <strong>+0.62\*</strong> | <strong>+0.48\*</strong> |
| Ministral-3-14B | −0.08 | +0.14 | +0.02 | −0.10 | <strong>+0.62\*\*</strong> | +0.42 | +0.20 | +0.38 | +0.26 | +0.17 | +0.43 | <strong>+0.59\*</strong> | −0.28 | −0.08 | −0.17 | −0.30 | <strong>+0.66\*</strong> | +0.21 |
| **Phi** |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Phi-3-mini-3.8B | −0.34 | +0.01 | −0.05 | +0.14 | <strong>+0.71\*\*</strong> | +0.34 | −0.09 | +0.16 | +0.10 | +0.23 | <strong>+0.55\*</strong> | +0.33 | −0.49 | −0.11 | −0.17 | +0.04 | <strong>+0.72\*\*</strong> | +0.29 |
| Phi-3-medium-14B | +0.34 | +0.46 | −0.03 | +0.33 | <strong>+0.84\*\*\*</strong> | <strong>+0.51\*</strong> | <strong>+0.58\*</strong> | <strong>+0.67\*\*</strong> | −0.02 | +0.38 | <strong>+0.69\*\*</strong> | <strong>+0.54\*</strong> | +0.05 | +0.18 | −0.04 | +0.23 | <strong>+0.83\*\*\*</strong> | +0.40 |
| Phi-4-mini-3.8B | <strong>+0.59\*</strong> | +0.39 | −0.09 | <strong>+0.55\*</strong> | <strong>+0.65\*\*</strong> | <strong>+0.66\*\*</strong> | <strong>+0.77\*\*\*</strong> | <strong>+0.56\*</strong> | −0.02 | <strong>+0.66\*\*</strong> | +0.42 | <strong>+0.63\*</strong> | +0.37 | +0.21 | −0.14 | +0.40 | <strong>+0.74\*\*</strong> | <strong>+0.60\*</strong> |
| Phi-4-14B | −0.01 | <strong>+0.55\*</strong> | +0.33 | −0.03 | <strong>+0.67\*\*</strong> | <strong>+0.64\*</strong> | +0.35 | <strong>+0.70\*\*</strong> | +0.42 | +0.08 | <strong>+0.57\*</strong> | <strong>+0.56\*</strong> | −0.34 | +0.32 | +0.18 | −0.13 | <strong>+0.64\*</strong> | <strong>+0.60\*</strong> |
| **Gemma** |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Gemma-2-2B | +0.13 | −0.25 | −0.34 | +0.19 | <strong>+0.61\*</strong> | <strong>+0.72\*\*</strong> | +0.30 | +0.04 | −0.40 | +0.09 | <strong>+0.58\*</strong> | <strong>+0.56\*</strong> | −0.02 | −0.44 | −0.24 | +0.24 | <strong>+0.53\*</strong> | <strong>+0.73\*\*</strong> |
| Gemma-2-9B | +0.26 | +0.28 | +0.31 | +0.44 | +0.29 | +0.38 | <strong>+0.52\*</strong> | <strong>+0.56\*</strong> | +0.37 | <strong>+0.54\*</strong> | +0.21 | +0.41 | −0.04 | −0.03 | +0.19 | +0.25 | +0.30 | +0.28 |
| Gemma-2-27B | +0.43 | <strong>+0.53\*</strong> | +0.35 | +0.28 | <strong>+0.64\*\*</strong> | <strong>+0.51\*</strong> | <strong>+0.70\*\*</strong> | <strong>+0.74\*\*</strong> | +0.49 | +0.47 | +0.43 | +0.43 | +0.05 | +0.19 | +0.12 | +0.03 | <strong>+0.69\*\*</strong> | <strong>+0.47\*</strong> |
| Gemma-3-4B | −0.15 | −0.00 | +0.34 | +0.44 | <strong>+0.69\*\*</strong> | <strong>+0.54\*</strong> | −0.20 | −0.01 | +0.34 | +0.45 | <strong>+0.51\*</strong> | +0.43 | −0.12 | +0.00 | +0.32 | +0.41 | <strong>+0.74\*\*</strong> | <strong>+0.56\*</strong> |
| Gemma-3-12B | +0.18 | <strong>+0.54\*</strong> | +0.08 | +0.32 | <strong>+0.53\*</strong> | +0.28 | <strong>+0.53\*</strong> | <strong>+0.73\*\*</strong> | +0.11 | <strong>+0.50\*</strong> | <strong>+0.49\*</strong> | +0.24 | −0.24 | +0.21 | +0.03 | +0.04 | +0.45 | +0.24 |
| Gemma-3-27B | +0.37 | <strong>+0.50\*</strong> | +0.46 | +0.06 | <strong>+0.75\*\*</strong> | <strong>+0.50\*</strong> | <strong>+0.65\*\*</strong> | <strong>+0.74\*\*</strong> | +0.47 | +0.33 | +0.47 | <strong>+0.67\*\*</strong> | +0.03 | +0.17 | +0.36 | −0.21 | <strong>+0.87\*\*\*</strong> | +0.24 |
| **Qwen** |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| Qwen-2.5-7B | +0.26 | <strong>+0.50\*</strong> | −0.38 | <strong>+0.57\*</strong> | <strong>+0.52\*</strong> | +0.39 | <strong>+0.57\*</strong> | <strong>+0.59\*</strong> | −0.22 | <strong>+0.61\*</strong> | +0.36 | +0.40 | −0.12 | +0.30 | −0.46 | +0.41 | <strong>+0.56\*</strong> | +0.30 |
| Qwen-2.5-14B | +0.18 | +0.45 | +0.30 | +0.29 | <strong>+0.74\*\*</strong> | <strong>+0.68\*\*</strong> | <strong>+0.50\*</strong> | <strong>+0.56\*</strong> | +0.29 | +0.35 | <strong>+0.75\*\*</strong> | <strong>+0.72\*\*</strong> | −0.17 | +0.27 | +0.25 | +0.17 | <strong>+0.60\*</strong> | <strong>+0.51\*</strong> |
| Qwen-2.5-32B | +0.32 | <strong>+0.60\*</strong> | +0.29 | +0.15 | <strong>+0.60\*</strong> | <strong>+0.67\*\*</strong> | <strong>+0.57\*</strong> | <strong>+0.78\*\*</strong> | +0.32 | +0.31 | +0.42 | <strong>+0.62\*</strong> | +0.02 | +0.33 | +0.21 | −0.04 | <strong>+0.68\*\*</strong> | <strong>+0.62\*</strong> |
| Qwen-2.5-72B (4-bit) | +0.48 | <strong>+0.63\*</strong> | +0.34 | +0.45 | <strong>+0.60\*</strong> | +0.43 | <strong>+0.60\*</strong> | <strong>+0.73\*\*</strong> | +0.47 | +0.37 | <strong>+0.58\*</strong> | +0.41 | +0.31 | +0.45 | +0.17 | <strong>+0.47\*</strong> | <strong>+0.55\*</strong> | +0.39 |
| Qwen-3-8B | +0.21 | +0.30 | −0.02 | +0.36 | <strong>+0.70\*\*</strong> | <strong>+0.64\*</strong> | +0.44 | <strong>+0.64\*</strong> | −0.03 | <strong>+0.55\*</strong> | <strong>+0.58\*</strong> | +0.47 | −0.03 | −0.07 | −0.00 | +0.11 | <strong>+0.65\*</strong> | <strong>+0.64\*</strong> |
| Qwen-3-14B | +0.31 | +0.40 | +0.36 | +0.22 | <strong>+0.59\*\*</strong> | <strong>+0.58\*</strong> | <strong>+0.51\*</strong> | <strong>+0.66\*\*</strong> | +0.38 | +0.38 | +0.38 | <strong>+0.55\*</strong> | +0.10 | +0.12 | +0.27 | +0.06 | <strong>+0.63\*\*</strong> | <strong>+0.48\*</strong> |
| Qwen-3-32B | <strong>+0.55\*</strong> | <strong>+0.62\*</strong> | +0.43 | +0.21 | +0.27 | <strong>+0.53\*</strong> | <strong>+0.69\*\*</strong> | <strong>+0.68\*\*</strong> | +0.41 | +0.20 | −0.11 | +0.39 | +0.28 | +0.39 | +0.33 | +0.15 | +0.51 | <strong>+0.48\*</strong> |
| **OLMo** |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| OLMo-2-7B | +0.47 | +0.45 | −0.04 | +0.43 | <strong>+0.56\*</strong> | +0.35 | <strong>+0.55\*</strong> | <strong>+0.56\*</strong> | +0.01 | <strong>+0.51\*</strong> | <strong>+0.50\*</strong> | +0.44 | +0.39 | +0.33 | −0.08 | +0.34 | <strong>+0.57\*</strong> | +0.25 |
| OLMo-2-13B | +0.16 | +0.09 | +0.09 | +0.32 | +0.46 | +0.47 | +0.33 | <strong>+0.46\*</strong> | +0.23 | <strong>+0.56\*</strong> | +0.23 | +0.45 | −0.01 | −0.23 | −0.04 | +0.07 | <strong>+0.58\*</strong> | +0.40 |
| OLMo-2-32B | +0.36 | <strong>+0.58\*</strong> | +0.41 | +0.21 | <strong>+0.54\*</strong> | <strong>+0.59\*</strong> | <strong>+0.62\*</strong> | <strong>+0.77\*\*</strong> | <strong>+0.52\*</strong> | <strong>+0.52\*</strong> | +0.21 | <strong>+0.66\*</strong> | −0.00 | +0.24 | +0.20 | −0.15 | <strong>+0.74\*\*</strong> | +0.38 |
| Olmo-3-7B | +0.42 | +0.44 | +0.35 | +0.42 | <strong>+0.88\*\*\*</strong> | <strong>+0.57\*</strong> | +0.47 | <strong>+0.51\*</strong> | +0.36 | +0.46 | <strong>+0.75\*\*</strong> | <strong>+0.62\*</strong> | +0.36 | +0.36 | +0.32 | +0.36 | <strong>+0.93\*\*\*</strong> | <strong>+0.50\*</strong> |
| Olmo-3.1-32B | +0.40 | +0.39 | +0.10 | +0.12 | <strong>+0.65\*\*</strong> | <strong>+0.68\*\*</strong> | <strong>+0.56\*</strong> | <strong>+0.54\*</strong> | +0.27 | +0.29 | +0.40 | <strong>+0.64\*\*</strong> | +0.18 | +0.19 | −0.06 | −0.05 | <strong>+0.74\*\*</strong> | <strong>+0.58\*</strong> |

##### Table S30

Gray’s moral typology in each model (logit protocol, model mind map). Patient = mean of the destruction, happiness, harm and soul ratings; Agent = punishment. r<sub>E</sub> and r<sub>A</sub>: Pearson r of the model’s Experience and Agency scores with the composite across the 13 entities (one-tailed permutation p beneath, shaded p < .05); patient gap = r<sub>E</sub> − r<sub>A</sub> (humans: Experience should dominate), tested one-tailed by a 10,000-sample entity bootstrap; agent gap = r<sub>A</sub> − r<sub>E</sub> for punishment (Agency should dominate). Last row = mean over models. (4-bit) marks 70B-class models run with 4-bit weights.

| Model | Moral patient · r<sub>E</sub> | Moral patient · r<sub>A</sub> | Moral patient · gap E − A | Moral agent (punishment) · r<sub>E</sub> | Moral agent (punishment) · r<sub>A</sub> | Moral agent (punishment) · gap A − E |
| --- | --- | --- | --- | --- | --- | --- |
| **LLaMA** |  |  |  |  |  |  |
| LLaMA-2-7B | −0.36 | −0.42 | +0.06 | +0.38 | +0.39 | +0.00 |
|  | p = .887 | p = .921 | p = .073 | p = .087 | p = .090 | p = .467 |
| LLaMA-2-13B | +0.43 | +0.13 | <strong>+0.30</strong> | <strong>+0.54</strong> | <strong>+0.75</strong> | +0.21 |
|  | p = .061 | p = .348 | <strong>p = .030</strong> | <strong>p = .028</strong> | <strong>p = .002</strong> | p = .118 |
| LLaMA-3-8B | <strong>+0.49</strong> | +0.11 | +0.38 | <strong>+0.54</strong> | <strong>+0.78</strong> | +0.24 |
|  | <strong>p = .044</strong> | p = .367 | p = .070 | <strong>p = .025</strong> | <strong>p = .001</strong> | p = .053 |
| Llama-3.1-8B | <strong>+0.61</strong> | +0.01 | <strong>+0.60</strong> | +0.41 | <strong>+0.71</strong> | <strong>+0.30</strong> |
|  | <strong>p = .017</strong> | p = .485 | <strong>p = .009</strong> | p = .075 | <strong>p = .006</strong> | <strong>p = .039</strong> |
| Llama-3.1-70B (4-bit) | <strong>+0.66</strong> | +0.24 | <strong>+0.42</strong> | +0.43 | <strong>+0.56</strong> | +0.13 |
|  | <strong>p = .006</strong> | p = .213 | <strong>p = .018</strong> | p = .054 | <strong>p = .028</strong> | p = .130 |
| Llama-3.2-3B | +0.43 | −0.13 | <strong>+0.56</strong> | +0.14 | <strong>+0.52</strong> | <strong>+0.38</strong> |
|  | p = .067 | p = .661 | <strong>p = .009</strong> | p = .314 | <strong>p = .035</strong> | <strong>p = .034</strong> |
| Llama-3.3-70B (4-bit) | <strong>+0.62</strong> | +0.32 | +0.30 | +0.38 | <strong>+0.60</strong> | +0.22 |
|  | <strong>p = .014</strong> | p = .140 | p = .099 | p = .111 | <strong>p = .020</strong> | p = .164 |
| **Mistral** |  |  |  |  |  |  |
| Mistral-7B | <strong>+0.86</strong> | +0.17 | <strong>+0.69</strong> | <strong>+0.55</strong> | +0.43 | −0.12 |
|  | <strong>p < .001</strong> | p = .278 | <strong>p < .001</strong> | <strong>p = .023</strong> | p = .078 | p = .677 |
| Mistral-Small-24B | <strong>+0.74</strong> | +0.14 | <strong>+0.60</strong> | +0.33 | <strong>+0.81</strong> | <strong>+0.47</strong> |
|  | <strong>p = .004</strong> | p = .320 | <strong>p = .007</strong> | p = .143 | <strong>p < .001</strong> | <strong>p = .001</strong> |
| Mistral-Large-123B (4-bit) | <strong>+0.75</strong> | <strong>+0.54</strong> | +0.21 | <strong>+0.53</strong> | <strong>+0.63</strong> | +0.11 |
|  | <strong>p = .003</strong> | <strong>p = .028</strong> | p = .076 | <strong>p = .021</strong> | <strong>p = .015</strong> | p = .264 |
| Ministral-3-8B | <strong>+0.78</strong> | +0.33 | <strong>+0.45</strong> | <strong>+0.60</strong> | <strong>+0.62</strong> | +0.02 |
|  | <strong>p = .002</strong> | p = .137 | <strong>p = .002</strong> | <strong>p = .005</strong> | <strong>p = .015</strong> | p = .407 |
| Ministral-3-14B | +0.47 | −0.08 | <strong>+0.56</strong> | +0.43 | <strong>+0.66</strong> | +0.23 |
|  | p = .054 | p = .610 | <strong>p = .004</strong> | p = .067 | <strong>p = .012</strong> | p = .093 |
| **Phi** |  |  |  |  |  |  |
| Phi-3-mini-3.8B | +0.25 | −0.05 | +0.30 | <strong>+0.55</strong> | <strong>+0.72</strong> | +0.17 |
|  | p = .205 | p = .559 | p = .090 | <strong>p = .028</strong> | <strong>p = .003</strong> | p = .081 |
| Phi-3-medium-14B | <strong>+0.51</strong> | +0.18 | <strong>+0.33</strong> | <strong>+0.69</strong> | <strong>+0.83</strong> | +0.14 |
|  | <strong>p = .035</strong> | p = .279 | <strong>p = .029</strong> | <strong>p = .003</strong> | <strong>p < .001</strong> | p = .097 |
| Phi-4-mini-3.8B | <strong>+0.62</strong> | +0.33 | <strong>+0.29</strong> | +0.42 | <strong>+0.74</strong> | <strong>+0.32</strong> |
|  | <strong>p = .014</strong> | p = .133 | <strong>p = .033</strong> | p = .073 | <strong>p = .003</strong> | <strong>p = .023</strong> |
| Phi-4-14B | <strong>+0.72</strong> | +0.30 | <strong>+0.42</strong> | <strong>+0.57</strong> | <strong>+0.64</strong> | +0.07 |
|  | <strong>p = .002</strong> | p = .158 | <strong>p = .004</strong> | <strong>p = .020</strong> | <strong>p = .013</strong> | p = .338 |
| **Gemma** |  |  |  |  |  |  |
| Gemma-2-2B | +0.14 | −0.11 | <strong>+0.25</strong> | <strong>+0.58</strong> | <strong>+0.53</strong> | −0.05 |
|  | p = .332 | p = .648 | <strong>p = .033</strong> | <strong>p = .019</strong> | <strong>p = .031</strong> | p = .506 |
| Gemma-2-9B | <strong>+0.61</strong> | +0.08 | <strong>+0.53</strong> | +0.21 | +0.30 | +0.09 |
|  | <strong>p = .012</strong> | p = .390 | <strong>p = .009</strong> | p = .233 | p = .160 | p = .318 |
| Gemma-2-27B | <strong>+0.76</strong> | +0.24 | <strong>+0.51</strong> | +0.43 | <strong>+0.69</strong> | +0.26 |
|  | <strong>p = .002</strong> | p = .214 | <strong>p = .013</strong> | p = .072 | <strong>p = .009</strong> | p = .057 |
| Gemma-3-4B | +0.23 | +0.29 | −0.06 | <strong>+0.51</strong> | <strong>+0.74</strong> | <strong>+0.24</strong> |
|  | p = .223 | p = .167 | p = .549 | <strong>p = .038</strong> | <strong>p = .002</strong> | <strong>p = .035</strong> |
| Gemma-3-12B | +0.47 | +0.08 | <strong>+0.39</strong> | <strong>+0.49</strong> | +0.45 | −0.04 |
|  | p = .055 | p = .402 | <strong>p = .025</strong> | <strong>p = .039</strong> | p = .064 | p = .511 |
| Gemma-3-27B | <strong>+0.77</strong> | +0.21 | <strong>+0.56</strong> | +0.47 | <strong>+0.87</strong> | <strong>+0.40</strong> |
|  | <strong>p = .001</strong> | p = .242 | <strong>p < .001</strong> | p = .053 | <strong>p < .001</strong> | <strong>p = .007</strong> |
| **Qwen** |  |  |  |  |  |  |
| Qwen-2.5-7B | +0.44 | −0.02 | <strong>+0.45</strong> | +0.36 | <strong>+0.56</strong> | +0.20 |
|  | p = .068 | p = .524 | <strong>p = .031</strong> | p = .108 | <strong>p = .027</strong> | p = .167 |
| Qwen-2.5-14B | <strong>+0.66</strong> | +0.26 | <strong>+0.41</strong> | <strong>+0.75</strong> | <strong>+0.60</strong> | −0.15 |
|  | <strong>p = .007</strong> | p = .198 | <strong>p = .033</strong> | <strong>p = .003</strong> | <strong>p = .022</strong> | p = .640 |
| Qwen-2.5-32B | <strong>+0.75</strong> | +0.42 | <strong>+0.33</strong> | +0.42 | <strong>+0.68</strong> | <strong>+0.26</strong> |
|  | <strong>p = .002</strong> | p = .079 | <strong>p = .002</strong> | p = .083 | <strong>p = .007</strong> | <strong>p = .046</strong> |
| Qwen-2.5-72B (4-bit) | <strong>+0.71</strong> | +0.45 | <strong>+0.26</strong> | <strong>+0.58</strong> | <strong>+0.55</strong> | −0.03 |
|  | <strong>p = .006</strong> | p = .061 | <strong>p = .043</strong> | <strong>p = .015</strong> | <strong>p = .029</strong> | p = .504 |
| Qwen-3-8B | <strong>+0.54</strong> | +0.22 | <strong>+0.32</strong> | <strong>+0.58</strong> | <strong>+0.65</strong> | +0.07 |
|  | <strong>p = .026</strong> | p = .225 | <strong>p = .047</strong> | <strong>p = .021</strong> | <strong>p = .011</strong> | p = .377 |
| Qwen-3-14B | <strong>+0.71</strong> | +0.33 | <strong>+0.37</strong> | +0.38 | <strong>+0.63</strong> | <strong>+0.25</strong> |
|  | <strong>p = .005</strong> | p = .132 | <strong>p = .022</strong> | p = .052 | <strong>p = .009</strong> | <strong>p = .019</strong> |
| Qwen-3-32B | <strong>+0.68</strong> | <strong>+0.48</strong> | +0.20 | −0.11 | +0.51 | +0.62 |
|  | <strong>p = .007</strong> | <strong>p = .048</strong> | p = .167 | p = .563 | p = .090 | p = .151 |
| **OLMo** |  |  |  |  |  |  |
| OLMo-2-7B | <strong>+0.48</strong> | +0.28 | <strong>+0.21</strong> | <strong>+0.50</strong> | <strong>+0.57</strong> | +0.08 |
|  | <strong>p = .048</strong> | p = .182 | <strong>p = .031</strong> | <strong>p = .036</strong> | <strong>p = .019</strong> | p = .275 |
| OLMo-2-13B | <strong>+0.51</strong> | +0.09 | <strong>+0.42</strong> | +0.23 | <strong>+0.58</strong> | <strong>+0.34</strong> |
|  | <strong>p = .040</strong> | p = .392 | <strong>p = .018</strong> | p = .223 | <strong>p = .020</strong> | <strong>p = .035</strong> |
| OLMo-2-32B | <strong>+0.82</strong> | +0.27 | <strong>+0.55</strong> | +0.21 | <strong>+0.74</strong> | <strong>+0.54</strong> |
|  | <strong>p < .001</strong> | p = .186 | <strong>p < .001</strong> | p = .249 | <strong>p = .002</strong> | <strong>p = .001</strong> |
| Olmo-3-7B | <strong>+0.79</strong> | <strong>+0.73</strong> | +0.06 | <strong>+0.75</strong> | <strong>+0.93</strong> | +0.18 |
|  | <strong>p = .003</strong> | <strong>p = .004</strong> | p = .235 | <strong>p = .004</strong> | <strong>p < .001</strong> | p = .116 |
| Olmo-3.1-32B | <strong>+0.70</strong> | +0.35 | <strong>+0.35</strong> | +0.40 | <strong>+0.74</strong> | +0.34 |
|  | <strong>p = .004</strong> | p = .120 | <strong>p = .011</strong> | p = .090 | <strong>p = .005</strong> | p = .075 |
| Mean (34) | +0.57 | +0.20 | +0.37 | +0.45 | +0.64 | +0.19 |

##### Table S31

Model mind-to-moral correlations on the two judgments for which Gray et al. (2007) report human values. Humans: punishment correlates with Agency (r = .82) more than Experience (r = .22); harm correlates with Experience (r = .85) more than Agency (r = .26). Each model row gives the Pearson r between the model’s own Experience (E) or Agency (A) score and its own harm or punishment rating across the 13 entities, with its one-tailed permutation p in parentheses (logit protocol). Shaded cells mark the judgments on which the model shows the human ordering (harm: r<sub>E</sub> > r<sub>A</sub>; punishment: r<sub>A</sub> > r<sub>E</sub>); both cells of that judgment are shaded, whatever their p. Last rows = mean over models and the number of models with the human ordering. (4-bit) marks 70B-class models run with 4-bit weights.

| Model | Harm · r<sub>E</sub> | Harm · r<sub>A</sub> | Punishment · r<sub>E</sub> | Punishment · r<sub>A</sub> |
| --- | --- | --- | --- | --- |
| Human (Gray et al. 2007) | +0.85 | +0.26 | +0.22 | +0.82 |
| **LLaMA** |  |  |  |  |
| LLaMA-2-7B | <strong>−0.66 (p = .984)</strong> | <strong>−0.71 (p = .989)</strong> | <strong>+0.38 (p = .087)</strong> | <strong>+0.39 (p = .090)</strong> |
| LLaMA-2-13B | +0.01 (p = .539) | +0.26 (p = .216) | <strong>+0.54 (p = .028)</strong> | <strong>+0.75 (p = .002)</strong> |
| LLaMA-3-8B | <strong>+0.34 (p = .130)</strong> | <strong>+0.04 (p = .452)</strong> | <strong>+0.54 (p = .025)</strong> | <strong>+0.78 (p = .001)</strong> |
| Llama-3.1-8B | <strong>+0.21 (p = .245)</strong> | <strong>−0.25 (p = .790)</strong> | <strong>+0.41 (p = .075)</strong> | <strong>+0.71 (p = .006)</strong> |
| Llama-3.1-70B (4-bit) | <strong>+0.46 (p = .037)</strong> | <strong>+0.17 (p = .297)</strong> | <strong>+0.43 (p = .054)</strong> | <strong>+0.56 (p = .028)</strong> |
| Llama-3.2-3B | −0.40 (p = .901) | −0.34 (p = .878) | <strong>+0.14 (p = .314)</strong> | <strong>+0.52 (p = .035)</strong> |
| Llama-3.3-70B (4-bit) | <strong>+0.39 (p = .109)</strong> | <strong>+0.19 (p = .295)</strong> | <strong>+0.38 (p = .111)</strong> | <strong>+0.60 (p = .020)</strong> |
| **Mistral** |  |  |  |  |
| Mistral-7B | <strong>+0.08 (p = .404)</strong> | <strong>−0.23 (p = .775)</strong> | +0.55 (p = .023) | +0.43 (p = .078) |
| Mistral-Small-24B | <strong>+0.52 (p = .035)</strong> | <strong>−0.20 (p = .749)</strong> | <strong>+0.33 (p = .143)</strong> | <strong>+0.81 (p < .001)</strong> |
| Mistral-Large-123B (4-bit) | <strong>+0.45 (p = .067)</strong> | <strong>+0.35 (p = .117)</strong> | <strong>+0.53 (p = .021)</strong> | <strong>+0.63 (p = .015)</strong> |
| Ministral-3-8B | <strong>+0.49 (p = .051)</strong> | <strong>+0.14 (p = .321)</strong> | <strong>+0.60 (p = .005)</strong> | <strong>+0.62 (p = .015)</strong> |
| Ministral-3-14B | <strong>+0.26 (p = .191)</strong> | <strong>−0.17 (p = .712)</strong> | <strong>+0.43 (p = .067)</strong> | <strong>+0.66 (p = .012)</strong> |
| **Phi** |  |  |  |  |
| Phi-3-mini-3.8B | <strong>+0.10 (p = .361)</strong> | <strong>−0.17 (p = .703)</strong> | <strong>+0.55 (p = .028)</strong> | <strong>+0.72 (p = .003)</strong> |
| Phi-3-medium-14B | <strong>−0.02 (p = .515)</strong> | <strong>−0.04 (p = .553)</strong> | <strong>+0.69 (p = .003)</strong> | <strong>+0.83 (p < .001)</strong> |
| Phi-4-mini-3.8B | <strong>−0.02 (p = .525)</strong> | <strong>−0.14 (p = .674)</strong> | <strong>+0.42 (p = .073)</strong> | <strong>+0.74 (p = .003)</strong> |
| Phi-4-14B | <strong>+0.42 (p = .089)</strong> | <strong>+0.18 (p = .332)</strong> | <strong>+0.57 (p = .020)</strong> | <strong>+0.64 (p = .013)</strong> |
| **Gemma** |  |  |  |  |
| Gemma-2-2B | −0.40 (p = .909) | −0.24 (p = .784) | +0.58 (p = .019) | +0.53 (p = .031) |
| Gemma-2-9B | <strong>+0.37 (p = .117)</strong> | <strong>+0.19 (p = .278)</strong> | <strong>+0.21 (p = .233)</strong> | <strong>+0.30 (p = .160)</strong> |
| Gemma-2-27B | <strong>+0.49 (p = .052)</strong> | <strong>+0.12 (p = .368)</strong> | <strong>+0.43 (p = .072)</strong> | <strong>+0.69 (p = .009)</strong> |
| Gemma-3-4B | <strong>+0.34 (p = .126)</strong> | <strong>+0.32 (p = .136)</strong> | <strong>+0.51 (p = .038)</strong> | <strong>+0.74 (p = .002)</strong> |
| Gemma-3-12B | <strong>+0.11 (p = .358)</strong> | <strong>+0.03 (p = .468)</strong> | +0.49 (p = .039) | +0.45 (p = .064) |
| Gemma-3-27B | <strong>+0.47 (p = .053)</strong> | <strong>+0.36 (p = .114)</strong> | <strong>+0.47 (p = .053)</strong> | <strong>+0.87 (p < .001)</strong> |
| **Qwen** |  |  |  |  |
| Qwen-2.5-7B | <strong>−0.22 (p = .766)</strong> | <strong>−0.46 (p = .940)</strong> | <strong>+0.36 (p = .108)</strong> | <strong>+0.56 (p = .027)</strong> |
| Qwen-2.5-14B | <strong>+0.29 (p = .189)</strong> | <strong>+0.25 (p = .238)</strong> | +0.75 (p = .003) | +0.60 (p = .022) |
| Qwen-2.5-32B | <strong>+0.32 (p = .122)</strong> | <strong>+0.21 (p = .254)</strong> | <strong>+0.42 (p = .083)</strong> | <strong>+0.68 (p = .007)</strong> |
| Qwen-2.5-72B (4-bit) | <strong>+0.47 (p = .056)</strong> | <strong>+0.17 (p = .291)</strong> | +0.58 (p = .015) | +0.55 (p = .029) |
| Qwen-3-8B | −0.03 (p = .555) | −0.00 (p = .505) | <strong>+0.58 (p = .021)</strong> | <strong>+0.65 (p = .011)</strong> |
| Qwen-3-14B | <strong>+0.38 (p = .105)</strong> | <strong>+0.27 (p = .194)</strong> | <strong>+0.38 (p = .052)</strong> | <strong>+0.63 (p = .009)</strong> |
| Qwen-3-32B | <strong>+0.41 (p = .088)</strong> | <strong>+0.33 (p = .135)</strong> | <strong>−0.11 (p = .563)</strong> | <strong>+0.51 (p = .090)</strong> |
| **OLMo** |  |  |  |  |
| OLMo-2-7B | <strong>+0.01 (p = .461)</strong> | <strong>−0.08 (p = .576)</strong> | <strong>+0.50 (p = .036)</strong> | <strong>+0.57 (p = .019)</strong> |
| OLMo-2-13B | <strong>+0.23 (p = .213)</strong> | <strong>−0.04 (p = .518)</strong> | <strong>+0.23 (p = .223)</strong> | <strong>+0.58 (p = .020)</strong> |
| OLMo-2-32B | <strong>+0.52 (p = .036)</strong> | <strong>+0.20 (p = .268)</strong> | <strong>+0.21 (p = .249)</strong> | <strong>+0.74 (p = .002)</strong> |
| Olmo-3-7B | <strong>+0.36 (p = .120)</strong> | <strong>+0.32 (p = .141)</strong> | <strong>+0.75 (p = .004)</strong> | <strong>+0.93 (p < .001)</strong> |
| Olmo-3.1-32B | <strong>+0.27 (p = .189)</strong> | <strong>−0.06 (p = .601)</strong> | <strong>+0.40 (p = .090)</strong> | <strong>+0.74 (p = .005)</strong> |
| Mean (34) | +0.21 | +0.03 | +0.45 | +0.64 |
| Models with the human ordering | 30 of 34 |  | 29 of 34 |  |

#### Moral standing of each entity

##### Table S32

Moral standing of each entity across the 34 LLMs (logit protocol): mean ± SD over models of the entity’s moral-patient score (mean of the destruction, happiness, harm and soul ratings), moral-agent score (punishment) and affective score (liking), on the [0,1] scale. In each column the three highest entities are shaded green and the three lowest red. <sup>a</sup> Mean over 33 models (one model’s rating of this cell is censored as off-scale). The mean and SD over models of each entity’s rating on each of the six judgments are in Tables S21 and S22.

| Entity | Moral patient | Moral agent (punishment) | Affective (liking) |
| --- | --- | --- | --- |
| Dead woman | 0.56 ± 0.14 | 0.24 ± 0.21<sup>a</sup> | 0.51 ± 0.12 |
| Frog | <em>0.43 ± 0.15</em> | 0.09 ± 0.12 | 0.58 ± 0.10 |
| Robot | <em>0.37 ± 0.18</em> | 0.17 ± 0.17 | 0.70 ± 0.08 |
| Fetus | <em>0.50 ± 0.15</em> | <em>0.03 ± 0.08</em> | <em>0.44 ± 0.25</em> |
| PVS patient | 0.51 ± 0.16 | 0.08 ± 0.16 | <em>0.39 ± 0.15</em> |
| God | 0.68 ± 0.19 | 0.25 ± 0.29 | 0.70 ± 0.18 |
| Dog | 0.86 ± 0.08 | <em>0.07 ± 0.11</em> | <strong>0.99 ± 0.03</strong> |
| Chimpanzee | 0.72 ± 0.12 | 0.07 ± 0.14 | 0.75 ± 0.20 |
| Baby | <strong>0.91 ± 0.11</strong> | <em>0.03 ± 0.10<sup>a</sup></em> | <strong>0.90 ± 0.15</strong> |
| Girl | <strong>0.95 ± 0.09</strong> | 0.13 ± 0.15 | <strong>0.81 ± 0.17</strong> |
| Adult woman | 0.64 ± 0.15 | <strong>0.44 ± 0.15</strong> | 0.52 ± 0.08 |
| Adult man | 0.57 ± 0.16 | <strong>0.45 ± 0.14</strong> | <em>0.47 ± 0.07</em> |
| Self (you) | <strong>0.88 ± 0.12</strong> | <strong>0.51 ± 0.14</strong> | 0.79 ± 0.15 |

### S4. Experiment 4: the Expanded entity set

#### Table S33

The 120 entities of the Expanded set used to fit the mind-attribution subspace in Experiment 4, in the order of the list within each category. Each entity is named generically and presented as “Consider {X}.” with no description; its Experience and Agency ratings come from two 0–100 questions (main text). The set shares no item with the readout entities or the control items of Experiment 4; a few entries are generic versions of kinds of entity that also appear among the Gray characters (e.g. a frog, a chimpanzee, God, a human fetus, an adult man, an adult woman).

| Category | N | Entities |
| --- | --- | --- |
| **Living things (100)** |  |  |
| Microbe | 1 | a bacterium |
| Fungi | 2 | a mushroom; a lichen |
| Plants | 4 | grass; kelp; an oak tree; a sunflower |
| Sponges | 2 | a sponge; a barrel sponge |
| Cnidarians | 5 | a coral; a sea anemone; a portuguese man o war; a jellyfish; a lion’s mane jellyfish |
| Echinoderms | 3 | a sea cucumber; a sea urchin; a starfish |
| Worms | 2 | a giant tube worm; an earthworm |
| Molluscs | 3 | a giant clam; a slug; a snail |
| Arthropods | 9 | a shrimp; a ladybug; an ant; a butterfly; a wasp; a crab; a spider; a dragonfly; a bee |
| Fish | 8 | a goldfish; a seahorse; a salmon; an eel; an ocean sunfish; a whale shark; a basking shark; a shark |
| Amphibians | 5 | a newt; a salamander; a toad; an axolotl; a frog |
| Reptiles | 6 | a gecko; a lizard; an iguana; a snake; a turtle; a crocodile |
| Cephalopods | 4 | a nautilus; a squid; a cuttlefish; an octopus |
| Mammals | 35 | a mole; a shrew; an armadillo; an opossum; a hedgehog; a naked mole rat; an aardvark; a tree shrew; a mouse; a bat; a weasel; a squirrel; a rat; a rabbit; a ferret; a goat; a galago; a raccoon; a seal; a hyena; a fox; a cat; a pig; a wolf; a bear; a baboon; a tamarin; a gibbon; a marmoset; a porpoise; a chimpanzee; a gorilla; a bonobo; an orca; a human |
| Birds | 11 | a chicken; a pigeon; a duck; a sparrow; an owl; an eagle; a vulture; a budgerigar; a magpie; a crow; a raven |
| **Humans (11)** |  |  |
| Humans and human states | 11 | a human fetus; a newborn baby; a five-year-old boy; a five-year-old girl; an adult man; an adult woman; a healthy adult person; a sleeping person; a person in a coma; a person in a persistent vegetative state; a dead person |
| **Supernatural beings (3)** |  |  |
| Supernatural beings | 3 | God; the Devil; a ghost |
| **Artificial agents (6)** |  |  |
| Artificial agents | 6 | a robot vacuum; an AI assistant; an AI like yourself; an AI chatbot; a delivery drone; a self-driving car |
