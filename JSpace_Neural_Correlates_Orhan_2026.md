# Assessing consciousness during text processing: Neural correlates of the J-space in large language models

**Pierre Orhan<sup>1</sup>, Laurent Bonnasse-Gahot<sup>2</sup>, Lina Jeantin<sup>1,3</sup>, Alexis Thual<sup>4</sup>, Bertrand Thirion<sup>4</sup>, Laurent Cohen<sup>1,5</sup>, Lionel Naccache<sup>1,5</sup>, Stanislas Dehaene<sup>6</sup>**

1. Paris Brain Institute, ICM, Hôpital de la Pitié-Salpêtrière, Paris, France
2. Centre d’Analyse et de Mathématique Sociales, CNRS, EHESS, Paris, France
3. AP- HP, Hôpital de La Pitié Salpêtrière, Service de Neurophysiologie clinique, Paris, France
4. Karavela AI
5. AP- HP, Hôpital de La Pitié Salpêtrière, Institut de Neurologie, Paris, France
6. Cognitive Neuroimaging Unit, Université Paris-Saclay, CEA, INSERM, CNRS ELR9003, NeuroSpin Center, Gif/Yvette, France; Collège de France, Université Paris-Sciences-Lettres (PSL), 11 Place Marcelin Berthelot, Paris, France

> **Conversion note.** This Markdown transcription covers all 35 pages of the supplied PDF (2612.38943v1). The graphical panels are omitted. All captions and selected printed figure labels are retained. The text cites Supplementary Figure 9, but the supplied PDF ends with Supplementary Figure 8.

## Abstract

When we attend to a story, which brain operations unfold unconsciously, and which encode the current content of our consciousness? To address this issue, we evaluated the neural correlates of the J-space, a subframe of large language models (LLMs) which contains reportable contents. We tested the hypothesis that the J-space is analogous to the conscious Global Neuronal Workspace (GNW) thought to underlie conscious processing in humans. During fMRI, while participants heard or read naturalistic stories, J-space activity predicted activation in a broad associative cortical network including angular gyrus and intraparietal cortex, prefrontal cortex and precuneus, regions expected to be at the core of the GNW. J space activity captured unique variance, beyond other predictors for auditory, visual, phonological, lexical, syntactic and semantic operations. Across 24 recent models, greater expertise led to a larger J-space-to-brain correlation. Thus, recent LLMs incorporate a subframe analogous to the human GNW network.

## Introduction

Whether artificial intelligence systems such as large language models (LLMs) can achieve some degree of consciousness is highly controversial. On one side, a computational view holds that consciousness arises from specific forms of information processing, which could in principle be implemented in machines (Dehaene, Lau and Kouider, 2017; Butlin et al., 2026). According to the Global Neuronal Workspace (GNW) hypothesis, for instance, an information-processing machine would be conscious if it possessed a global workspace endowing it with two properties: global availability (C1), i.e. the capacity to select a piece of information and broadcast it flexibly to any other processor; and self-monitoring (C2), i.e. the capacity to represent information about itself and include it in its reasoning (Dehaene, Lau et Kouider, 2017). On the other side, biological naturalism holds that consciousness depends on our nature as living organisms, and therefore that computation alone, however sophisticated, cannot suffice (Damasio and Carvalho, 2013; Seth, 2025). Arbitrating between these views requires going beyond behavioral observations and dissecting the internal architecture of artificial systems.

Recently, such a dissection led to the discovery of the J-space inside large-language models (Gurnee et al., 2026). Inspired by the GNW hypothesis, Gurnee et al. set out to find, inside LLMs, the representations that are verbalizable, i.e. that the model is poised to report should it be asked — the same verbal reportability criterion that is usually used to probe human consciousness. Their mathematical tool, the Jacobian lens, measures the causal influence of an internal activation on the model’s output tokens, averaged across a broad range of contexts. The set of reportable representations that this tool isolates, called the J-space, is a sparse subframe located in a band of intermediate layers. Although the J-space is defined solely by reportability, it presents many parallels with the human conscious workspace (Dehaene and Naccache, 2026):

(1) It is selective and of limited capacity: it accounts for less than 10% of the variance in any given layer, and contains only a small number of coherent tokens at any given time;

(2) Its representations are read from and written to by a broad diversity of units and layers, a signature of global broadcasting (C1);

(3) During complex multi-step reasoning, similar to human working memory, it carries intermediate results that are not necessarily verbalized openly; it also represents concepts that the model is instructed to hold “in mind” without reporting them, or even information that misaligned models try to hide;

(4) Swapping or ablating J-space contents selectively affects flexible non-routine reasoning, while automatic abilities such as next-word prediction remain intact;

(5) Information that is used for automatic computations, such as the number of characters in a line, remains outside the J-space, but enters it when the task requires the model to access and manipulate it.

(6) When given ambiguous inputs, the J-space quickly transitions to an all-or-none representation of one of the interpretations, a property reminiscent of the non-linear ignition observed in brain activity and behavior during conscious access (Del Cul, Baillet and Dehaene, 2007; Quiroga et al., 2008; Fisch et al., 2009; Quian Quiroga et al., 2014; van Vugt et al., 2018).

(7) After post-training, the J-space contains the model’s evolving assessments of its own behavior, a preliminary signature of self-monitoring (C2).

One important parallel between the J space and human consciousness, however, is missing: does J-space activity correspond to the kind of brain activity that, in the human brain, is associated with conscious processing? More than two decades of research contrasting aware and unaware processing of the same stimuli have revealed a network of regions that systematically light up when information is consciously accessed. Beyond an amplification of the specialized regions that initially process the stimulus, conscious access is accompanied by a late, sudden and sustained activation of a distributed network involving dorsolateral prefrontal, inferior parietal and cingulate cortices, the precuneus, and the corresponding thalamo-cortical loops (Dehaene, 2001; Dehaene and Changeux, 2011; Mashour et al., 2020). While the respective contributions of these regions, and particularly of prefrontal cortex, remain debated (Cogitate Consortium et al., 2025), their joint activation was found to reflect conscious processing in a variety of conscious/non-conscious contrasts (Sergent, Baillet and Dehaene, 2005; Del Cul, Baillet and Dehaene, 2007; Fisch et al., 2009; Gaillard et al., 2009; van Vugt et al., 2018; Levinson et al., 2021; Kronemer et al., 2022), pharmacological and physiological states such as sleep or anesthesia (Boveroux et al., 2010; Uhrig et al., 2016; Redinbaugh et al., 2020; Tasserie et al., 2022), and disorders of consciousness (Laureys, Owen and Schiff, 2004; Vanhaudenhuyse et al., 2010). Would this network activate specifically in relation to J-space activity?

Here we set out to identify the neural correlates of J-space activity during text processing, the main task for which LLMs were designed. We capitalized on two datasets where fMRI was used to monitor human brain activity during story reading or listening. We extracted the J-space of a recent open-weight LLM (Qwen3.6-27B) (Yang et al., 2025) as it read the transcripts of the same naturalistic stories that were used as stimuli for fMRI. We then asked whether it predicted human brain activity patterns, over and above a large set of control features (auditory, visual, phonological, lexical, syntactic and semantic) already known to be activated during story listening and reading (Wehbe et al., 2014; Huth et al., 2016; Heer et al., 2017; Deniz et al., 2019; Millet et al., 2022; Caucheteux, Gramfort and King, 2023; Kumar et al., 2024; Gwilliams et al., 2025). To compare low-dimensional control features and high-dimensional LLM features on an equal footing, we used a searchlight representational similarity analysis (RSA) (Kriegeskorte, Goebel et Bandettini, 2006; Kriegeskorte, Mur et Bandettini, 2008): each feature set entered the model with a single free parameter, the brain-activation similarity matrix that it predicted. We applied this analysis to two datasets: Cephalonauts One, in which three participants each listened to about 30 hours of a French podcast during fMRI (Collas et al., 2026), and a dataset in which nine participants heard and read the same eleven English stories during fMRI (Deniz et al., 2019). Finally, we compared the J-spaces of 24 LLMs from eight families released between 2021 and 2026.

Identifying the neural correlates of the J-space can be crucial in two ways. First, it provides a new test of the similarity between the J-space and the human conscious global workspace. If the J-space is an analog of the GNW, its contents should predict brain activity above and beyond that predicted by other sensory and linguistic features, and it should do so primarily in the associative regions that, according to GNW theory, lie at the core of the workspace, i.e. those dense in layer 2-3 neurons with long-range axons capable of broadcasting information globally. The original proposal (Dehaene, Kerszberg and Changeux, 1998) stated that “this population of neurons does not belong to a distinct set of ‘cardinal’ brain areas but, rather, is distributed among brain areas in variable proportions (...) We therefore propose that the extent to which a given brain area contributes to the global workspace would be simply related to the fraction of its pyramidal neurons contributing to layers 2 and 3, which is particularly elevated in (...) dorsolateral prefrontal and (...) inferior parietal cortical structures. In addition, these cortical neurons establish strong vertical and reciprocal connections, via layer 5 neurons, with corresponding thalamic nuclei”. Thus, if a J-space-to-brain correspondence exists, GNW theory predicts that it should be graded, partially overlapping with other activations, but particularly high in high-level and amodal associative areas of prefrontal and parietal cortex, as well as central thalamus.

Second, assuming that this correspondence is real, it offers a way to answer this question: when we read a story or listen to a podcast, which brain circuits implement automatic, non-conscious language processing, and which encode the conscious content? Answering this question is difficult because of the impossibility of assessing continuously which aspects of the message are consciously apprehended. Classical paradigms address this problem by contrasting seen and unseen stimuli, for instance with masking (Dehaene et al., 2001) or the attentional blink (Sergent, Baillet et Dehaene, 2005), but these methods cannot be applied to the continuous flow of a natural narrative, where participants cannot be interrupted at every word to report on their thoughts. The present research, however, offers a means of estimating, word by word, which contents are likely to enter the workspace. To the extent that the J-space approximates the human conscious workspace, it can provide a proxy for the continuous flow of consciousness during text and where this conscious content is encoded in the human brain.

## Results

We start with a brief description of our method, which is based on searchlight RSA analysis (Kriegeskorte, Goebel and Bandettini, 2006; Kriegeskorte, Mur and Bandettini, 2008). Each fMRI run consists in a time series of n whole-brain measurements, one every fMRI measurement period (TR). For each TR, we extracted the activity pattern within a disk centered at any point on the cortical surface (surface-based analysis; a similar volumic analysis was run on spheres centered at any point in 3D fMRI images). We then computed the cross-run n x n similarity between the mean-centered activation patterns, as estimated by the cross-product. We used multiple regression to model this matrix as a weighted sum of the similarity matrices predicted by different feature sets. To adjust for the slow dynamics of fMRI compared to LLMs, we pooled the features into temporal bins of 1 TR and convolved them with the haemodynamic response function before computing the n x n similarity that they each predicted. Unlike voxel-wise encoding models, a RSA-searchlight has one degree of freedom for each feature set, regardless of their dimensionality.

Control feature sets included acoustic (envelope, mel spectrogram, peak rate, acoustic onsets and speech presence), voice (voice space and distance to average voice), rate, timing (pauses, duration and word tracking), word form properties (lexical variables and phonological features), semantic embeddings, syntactic category (part of speech label) and syntactic features (dependency and constituent features). LLM activations were split into J-space activations and the residual.

The models were fitted and evaluated only on pairs of time bins drawn from different runs, thus from different stories, so as to minimize the contribution of slow signal drifts or other haemodynamic events shared by neighbouring bins. Models were cross-validated over four folds of contiguous recordings. Because fMRI is noisy, each prediction was expressed as a percentage of the noise ceiling (Nili et al., 2014), estimated as the agreement between the similarity matrices of different participants exposed to the same stories.

Feature predictions may co-vary and therefore predict a shared amount of variance in the signal. To measure the unique contribution of each group of features, we used a ladder approach. The RSA model was run a total of 11 times, each time adding a set of features to the set of regressors, starting from the acoustic features. Thus if the score of the model increased across two fits, that was due to the unique contribution of the added group rather than to a shared variation between this group and the previous ones (Heer et al., 2017).

### J-space activations map a gradient of cortical abstraction

As expected, sensory, lexical, syntactic and semantic features predicted neural similarity in a hierarchy of cortical regions consistent with previous results (Fig. 1, and Supplementary Figure 1). At the first level, Heschl’s gyrus and surroundings sites in superior temporal gyrus were progressively captured by acoustic, voice, rate, timing and wordform features. At a second level, left-lateralized language areas in superior temporal sulcus, anterior temporal lobe and inferior frontal gyrus were predicted by wordform, semantic, lexical-syntactic and syntactic features (Figure S1). Relative to those control features, LLM-generated representations predicted an additional 14% of the noise ceiling (unique increase in correlation on held-outs sessions, average across voxels and the 4 cross-validation folds). J-space and residual processes cross-run similarities co-varied (0.6 Pearson correlation, Supplementary Fig. 2), and consequently predicted a shared 9.3% of noise ceiling. On top of that shared part, J-space activations further increased the correlation by 2.9% on average (max 6.0% in the precuneus). This exceeded a mismatch control that fitted the same model with the LLM-generated features of another run (23 cyclic shifts, p = 0.042).

Notably, four areas of associative cortices were singled out as being uniquely predicted by the J-space features over the control features: inferior parietal cortex (angular gyrus), superior frontal gyrus, precuneus, and para-hippocampal cortex (Fig. 1, B, Supplementary Fig. 3). A volumic RSA searchlight over subcortical structures indicates that the thalamus, hippocampus and cerebellum were also uniquely predicted by J-space specific features (r = 0.6 to 2.0 % of noise ceiling, Supplementary Fig. 4) although less than for J-space specific cortical areas (where r = 4.1 to 6.0 % of noise ceiling).

Thus, while control features captured known speech and language related processes, J-space features best modeled the activity of a distributed network of regions in the associative cortex.

#### Figure 1

**During story listening, the J-space predicts unique variance in human cortical activity.**

A) Progressive ladder of unique variance from each feature band over the previous ones.

B) Unique predicted variance of the J-space and the residual for each searchlight center. Arrows mark areas with a large J-space unique part: the superior frontal sulcus and the angular gyrus (lateral views), the precuneus and the ventral temporal lobe along the collateral sulcus (medial views).

C) Cortical maps of the steps of A (constituents and dependencies shown together as syntax): the increase in correlation added by each step, z-scored over the reliable cortex and coloured where significant (orange: controls and residual; violet: part shared by the residual and the J-space; blue: J-space), over the correlation already explained by the previous steps (grey).

*Panel A. Printed gains as a percentage of the noise ceiling (reliable centres).*

| Feature added | Gain |
| --- | ---: |
| Acoustic | +5.1 |
| Voice | +0.5 |
| Rate | +1.5 |
| Timing | +1.9 |
| Word form | +0.7 |
| Semantic | +4.2 |
| Category | +1.3 |
| Constituents | +0.02 |
| Dependencies | +0.04 |
| Residual | +11.1 (unique +1.8, shared +9.3) |
| J-space | +3.3 |

*Panel C. Map correlations.* Residual (unique) and shared, $r=0.32$. J-space (unique) and shared, $r=0.89$. Residual (unique) and J-space (unique), $r=-0.04$.

These results were robust to several methodological choices. First, we observed that J-space searchlight centers were consistent across individual participants (Supplementary Figure 5). Second, to test whether the J-space features predicted brain activity merely because they vary slowly, and could thus fit slow fluctuations of the signal, we repeated the analysis after band-pass filtering both the fMRI signal and every feature to the haemodynamic range (0.03–0.1 Hz, i.e. periods of 10 to 32 s). The unique contribution of the J-space persisted in this band (2.1% of the noise ceiling, against 3.3% without filtering) and kept the same cortical distribution: across the 3,641 reliable searchlights, its map correlated with that of the unfiltered analysis at r = 0.94 (Supplementary Fig. 5B; within each participant r = 0.90, whereas the maps of different participants correlated at r = 0.63–0.76). Third, we added to the control features regressors describing the structure of the story, from clauses and sentences to paragraphs, which are known to capture the gradient of cortical activity from perceptual to associative regions (Margulies et al., 2016; Chang, Nastase and Hasson, 2022). These regressors increased the held-out correlation by only 0.2% of the noise ceiling and left the J-space unique contribution unchanged (3.3% of the noise ceiling; map correlation r > 0.999; Supplementary Fig. 5C). Fourth, we turned to a voxel-wise encoding analysis which modeled the time-course of every voxel through a banded ridge regression (Dupré la Tour, Visconti di Oleggio Castello and Gallant, 2025), where all dimensions of the feature sets were linearly combined to predict the voxel’s time course, using four fold of contiguous cross-validation. We then compared the J-space and residual shared gain plus the unique J-space gain across each technique. To do so we convolved the gain in correlation of each voxel with the RSA searchlight’s gaussian kernel, and found a great alignment between the RSA and the encoding model (Pearson correlation, r = 0.90). The voxel-wise encoding model reached an encoding score averaging at 57.7% of noise ceiling over reliable vertices (mean pearson correlation: r = 0.14, median r = 0.12, max r = 0.43, mean over J-space specific cluster, r = 0.19).

Within an LLM, the J-space is primarily confined to middle layers. Although a J-space can be estimated through the same procedure at every layer, the estimated subframe does not resemble the GNW in shallow and very late layers (Gurnee et al., 2026). Indeed, we found that when we replicated our analysis at every layer of the model, the J-space features had no predictive power in shallow or late layers (Supplementary Figure 6). The total correlation of the features with the brain recordings peaked in middle to late layers, both through a shared contribution of the residual and the J-space and a unique contribution of the J-space.

Finally, we also varied from 25 to 1 the numbers of J-lens vectors selected by gradient pursuit to generate the J-space. Following (Gurnee et al., 2026), the above results used 25 vectors, but the choice of the number of vectors to use for the J-space is partially arbitrary and determines a tradeoff between selectivity and expressiveness. J-space maps were robust to this variation: the correlation of cortical maps increased monotonously from r =0.91 with a single vector to r =0.99 from six vectors onwards, against the map obtained with 25 vectors, (Supplementary Fig. 7).

### J-space selective areas are robust across cross-modal recordings

During story listening, participants were primarily attending to the gist of the stories, which should be nearly identical whether they are heard or read. To test this idea, and evaluate the reproducibility of our findings, we extended our analysis to another dataset of fMRI Narratives (Deniz et al., 2019), where nine participants heard and read the same eleven autobiographical stories (137 minutes in each modality), the written stories being presented word by word at the same pace as the spoken ones. The two modalities therefore shared the same lexical, syntactic and narrative features, while their sensory inputs differed. We fitted similar models in each modality, the only difference being that the acoustic features in the listening scans were replaced by the visual features of words in the reading scans.

In both modalities, the J-space again predicted a unique part of the cross-run similarity matrices beyond the controls and the residual (2.5% of the noise ceiling when the stories were heard and 1.5% when they were read; significant at 75% and 60% of the reliable centres). The unique J-space contribution was again largest in the angular gyrus and intraparietal sulcus, the precuneus and the superior frontal gyrus in both (Fig. 2A). The maps of unique gain in correlation by the J-space were similar across modalities (r = 0.94 between the group maps; median r = 0.82 between the two maps of the same participant, Supplementary Fig. 8), as were those of the residual (r = 0.86), whereas as expected the maps of the sensory features moved from auditory to visual cortex (r = 0.12). A map matched another subject's map in the other modality (0.62) as well as in the same modality (0.62 for listening, 0.66 for reading). J-space features therefore predict a neural code that is independent of the sensory modality.

Converging results from both experiments indicated that the J-space was not correlated to a narrowly defined set of regions with strict boundaries. Rather, we observed a gradient: the J-space contribution was strongest in superior frontal gyrus, precuneus, angular gyrus and intraparietal sulcus (explaining 61% of the similarity during listening and 52% during reading), but also made a significant contribution to earlier areas, particularly high-level linguistic areas (MTG, IFG), and also sensory regions to a lesser extent. This gradient was best illustrated by K-means clustering of cortical surface patches according to their functional profiles of beta weights in the RSA regression (Fig. 2B). The weight of the J-space decreased progressively as one moved from higher-level prefrontal and parietal areas (Figure 2B, right) towards sensory areas. Interestingly, there was a significant J-space contribution to early visual cortex, but only during listening ; and conversely, a contribution to auditory cortex, but only during reading (Fig. 2B, left panels). These findings are compatible with the prediction that the GNW sends top-down signals that broadcast the current conscious content broadly to a large set of distributed cortical processors, and that the neural population that carries conscious signals is not confined to a narrowly defined set of areas with sharp boundaries, but “is distributed among brain areas in variable proportions” (Dehaene, Kerszberg and Changeux, 1998).

Could this sensory-to-core organization be an artifact of using a certain set of features? The RSA explanatory power is necessarily limited by the set of features that composes it. To address this limitation, we performed a purely data-driven decomposition of the data by computing a low-dimensional embedding of the fMRI activity. We embedded the searchlight centres in a 3-dimensional space according to the correlation of the cross-run similarity matrices across participants, so that neighbouring centres had similar activity patterns (Fig. 2C). In this embedding functional clusters were still ordered from periphery to core, with the auditory and visual cortices at two ends of the embedding and the J-space-specific centres at the centre. Thus, a data-driven decomposition itself suggested the existence of a functional core, which was best predicted by J-space features.

#### Figure 2

**J-space center intersects across reading and listening.**

A) Unique variance predicted by the J-space and residual activations for the same subjects listening or reading the same story.

B) Functional clustering of searchlight centers into acoustic, visual, automatic linguistic or J-space specific processes.

C) 3-D embedding of searchlight center through their cross-participant and cross-runs similarities. The centers belonging to each cluster, from acoustic to J-space specific, are colored in black.

*Panel labels.* Listening and reading. Acoustic, visual, peripheral linguistic modules, global neuronal workspace (J-space specific). Share of the explained variance (%) by acoustic, visual, word form, semantic, syntactic, J-space and residual features.

### Across model generations, the content of the J-space shifted from next-word predictions to story-related concepts.

The performance of large language models in complex problem solving has increased over successive generations, due to a combination of changes including the amount and nature of pretraining data as well as the nature of the tasks and objectives they are trained on. Thus, their internal representations, including their J-spaces, are likely to have changed. We hypothesized that (1) the J-space of early models (e.g. GPT-2) would primarily reflect the task they were trained for (next-word prediction), while that of newer models would reflect the internal reasoning that emerged with the scaling of these models (e.g. GPT-3, GPT-4, Qwen3; (Brown et al., 2020; OpenAI et al., 2024; Yang et al., 2025); and (2) with this progressive transition, the J-space-to-brain correspondence would improve.

To test this, we estimated the J-space of 24 open-weight language models from eight families released between 2021 and 2026, ranging in size from 124 million to 27 billion parameters (GPT-fr, XGLM, mGPT, BLOOM, Mistral, Qwen2.5, Qwen3 and Qwen3.6), and compared their contents and their capacity to predict the Cephalonauts One recordings (Fig. 3).

First, we assessed how their J-spaces differed in content. In GPT-fr (2021), the J-lens reported candidate words of the sentence itself, such as synonyms and inflections of the next word, stressing a focus on next-word prediction. In Qwen3.6-27B (2026), however, the J-lens reported the higher-order topics at each position within the current sentence and discourse (see examples in Fig. 3A). To quantify this, we looked at which words the J-lens named. We compared their multilingual embeddings with that of the current word, the next word, 2 to 10 word after (local context), the paragraph (100 words), and themes of each episode. We estimated chance level by computing matches at the same position in a different episode. In the earlier and smaller GPT-fr (2021), the J-lens mostly named the next word (excess of 9.5% over chance), and rarely the rest of the context (0.06% over chance), while in the newer and larger Qwen3.6 (2026), it named the surrounding words and paragraph (14% over chance) more often than the next word (4.9% over chance). The J-lens vectors picked by Qwen3.6 also tended to persist over several time steps (see example in Fig. 3B). Mirroring this difference in J-space content, we found that the J-lens scores on the six lens-evaluation sets of Gurnee et al. (Gurnee et al., 2026) and corrected for chance, rose with size within every family and across generations, from 0.02 for GPT-fr 124M to 0.55 for Qwen3.6-27B (normalised area under the pass@k curve for recovering the intermediate concepts, corrected for chance with mismatched prompts: 0 = chance, 1 = perfect) (Fig. 3C). This transition from shallow language processing to deeper understanding is visible in the model behavior: whereas linguistic abilities already reached ceiling in 2021, with 93–100% of the MultiBLiMP (Jumelet et al., 2026) minimal pairs correct (Fig. 3D), expert knowledge rose across these generations of models, from near chance in the 2021–2022 models (26–36% on MMLU (Hendrycks et al., 2021)) to 86.5% for Qwen3.6-27B (Fig. 3E). Thus, although a J-space could be identified in early models, its contents became increasingly detached from the mechanics of the next-word prediction tasks and focused on high-level understanding.

On the brain side, the unique contribution of each model's J-space within its own model stayed between 1.8% and 5.4% of the noise ceiling and followed neither benchmark (Spearman ρ = −0.24 with MMLU and −0.28 with the J-lens score, 23 models with a valid lens). In contrast, the part of each model's J-space that the residual of Qwen3.6-27B could not account for grew from 0.6–2.4% of the noise ceiling in the 2021–2022 models to 2.1–3.5% in the Qwen models of 2024–2026, reaching the unique contribution of Qwen3.6-27B's own J-space (3.3%; Fig. 3F). It tracked expert knowledge (ρ = 0.93) and the J-lens score (ρ = 0.83) and, less closely, model size (ρ = 0.69). The J-space content most relevant to predict brain activity therefore did not emerge with linguistic competence, which the earliest models already had, but with the higher-level knowledge of recent models.

#### Figure 3

**Transition from next-word prediction to internal reasoning parallels improvement in brain prediction.**

A) J-lens predictions for several words from a sentence in the podcast, for a 2021 LLM (GPT-fr) and a 2026 model (Qwen 3.6, 27B). Note the transition from reports focused on future word prediction to general concepts, in a different language.

B) Example of J-space content in response to a podcast. 174 top-1 tokens across the 4 layers top-1 tokens were identified by gradient pursuit the excerpt, merged into 167 concepts. The 16 example displayed tokens captured 48% of the pursuit’s coefficient and were picked 39% of the times, therefore describing a large part of the J-space content. Note the transition of concepts and their persistence across several TRs.

C) J-space, D) Linguistic and E) expert knowledge benchmark, as well as F) unique J-space for a set of open weight models covering the years 2021 to 2026. The unique J-space prediction of each model is computed as the unique predicted correlation above the controls and the residual features of the strongest model (Qwen 3.6 27B).

*Panel A. Top-3 J-lens predictions (%).*

Ils n'ont donc **pas** de compréhension **consciente** du langage mais ils **calculent** des probabilités.

*They therefore have no conscious understanding of language, but they compute probabilities.*

| Model | Readout | pas | consciente | calculent |
| --- | --- | --- | --- | --- |
| GPT-fr 124M (2021) | Last layer | need (besoin) 18, of (de) 15, the (le) 7 | of (de) 37, of (des) 19, of (du) 14 | the (les) 16, the (des) 13, the (le) 6 |
| GPT-fr 124M (2021) | J-space layer | necessarily (forcément) 63, mandatorily (obligatoirement) 20, necessarily (nécessairement) 12 | consciente 77, conscients 3, conscient 3 | differently (différemment) 36, their (leurs) 25, automatically (automatiquement) 19 |
| Qwen3.6 27B (2026) | Last layer | the (de) 44, d 10, need (besoin) 6 | of (du) 32, of (de) 15, `,` 15 | the (des) 39, the (la) 10, the (les) 9 |
| Qwen3.6 27B (2026) | J-space layer | knowledge 30, understanding 21, intellectual 6 | consciousness 58, conscious 13, consciously 8 | probabilities 46, probabil 17, probability 12 |

*Panel B. Podcast excerpt (translation).*

> “We won a raise on our gross salary, and a bonus of 750. We celebrated: the mayor lent us the village hall and we threw a big party. […] Solidarity is a victory. […] — My name is Laurence, I am a nursery assistant. I started at the maternity ward of the Bertrand clinic in 1999, a small clinic bought out by the polyclinic in 2000.”

*Example of concepts in the J-space.* Salary, bonuses, celebrations, congrat, celebration, festivities, victories, solidarity, perseverance, things, номер (number), yeah, hospital, ในปี (in the year), merger, corporation.

*Panels C–F.* J-lens score (chance-corrected AUC), MultiBLiMP accuracy (%), MMLU accuracy (%, OLMES), and unique J-space correlation above control + strongest residual (Qwen3.6 27B’s), as a percentage of the noise ceiling. Parameters (billions). English and French. GPT-fr (2021), XGLM (2021), mGPT (2022), BLOOM (2022), Mistral (2023), Qwen2.5 (2024), Qwen3 (2025), Qwen3.6 (2026). The cross in F marks a degenerate lens.

## Discussion

In 2 independent data sets, the J-space of a large language model accounted for human cortical activity that was left unexplained by a variety of acoustic, visual, lexical and syntactic control features, as well as by the rest of the LLM activations. This unique contribution was small, about 3% of the noise ceiling, but it was significant over a large part of the bilateral association cortex and was largest in the inferior parietal cortex (angular gyrus), superior frontal gyrus and precuneus. When also considering non-unique contributions, the correlates of the J-space expanded into a broader network including dorsolateral prefrontal cortex, intraparietal sulcus and inferior temporal regions, thus resembling the multiple demand network repeatedly observed in a variety of conscious effortful tasks (Duncan, 2010; Fedorenko, Duncan and Kanwisher, 2012). Clustering the searchlight centres by their functional profiles revealed a gradient ranging from the auditory cortex, dominated by acoustic and word-form features, through the language network, where linguistic processes and the J-space mixed, to a set of associative regions whose activity was mostly explained by semantic features and the J-space. The same regions were singled out whether a story was heard or read (r = 0.93 between the two maps), whereas the regions predicted by sensory features moved from auditory to visual cortex. Finally, across 24 language models released between 2021 and 2026, the prediction of brain activity grew with model size and generation, mostly through the part shared by the J-space and the residual, but also through the contribution of the J-space beyond residual processes.

As noted in the introduction, these results are important in two different ways. First, they strengthen the parallels previously reported between the J-space and the human Global Neuronal Workspace (Dehaene and Naccache, 2026; Gurnee et al., 2026). Previous parallels were strictly functional: the J-space behaves as a temporary store holding high-level reportable contents, intermediate results and hidden thoughts, in a flexible manner shared by many tasks that require conscious effort in humans. Interfering with it impairs flexible tasks while leaving intact routine information processing (corresponding to non-conscious computations in humans). The present evidence belongs to a different realm, the anatomical distribution of brain activity that, in humans, encodes the contents that, in LLMs, lands in the J-space. The broad network observed here, including key notes in prefrontal cortex and precuneus, but also including the thalamus, bears much similarity to the one found in other brain-imaging studies contrasting conscious and non-conscious states (Laureys, Owen and Schiff, 2004, 2004; Boveroux et al., 2010; Uhrig et al., 2016; Redinbaugh et al., 2020; Tasserie et al., 2022) or contents (Sergent, Baillet and Dehaene, 2005; Del Cul, Baillet and Dehaene, 2007; Fisch et al., 2009; Gaillard et al., 2009; van Vugt et al., 2018; Levinson et al., 2021; Kronemer et al., 2022) (for reviews, see Dehaene and Changeux, 2011; Mashour et al., 2020; Storm et al., 2024). While those results fit with GNW theory, they might also be accommodated by other views such as Higher-Order Thought theory (HOT) (Lau and Rosenthal, 2011) or Integrated-Information theory (IIT) (Tononi, 2004). These theories, however, emphasize more specific sites for conscious experience, including frontopolar cortex for higher-order thought and metacognitive abilities (Fleming et al., 2010), and posterior and mesial cortices for IIT. The present results, together with others (Huth et al., 2016; Deniz et al., 2019; Chang, Nastase and Hasson, 2022) suggest that the high-level content triggered by story listening or reading relates to a more distributed set of regions.

A second, related consequence is that, if one accepts the analogy between J-space and conscious GNW, then the present method offers a new way to separate, within the areas activated during stories or movies, those specifically encoding conscious contents. Previous methods have distinguished regions based on their compositional operations (Pallier, Devauchelle and Dehaene, 2011), semantic content (Huth et al., 2016; Deniz et al., 2019) or temporal dynamics (Chang, Nastase and Hasson, 2022). Previous LLM-based regression approaches have successfully modeled a large part of the variance in human fMRI brain activity (Pasquiou et al., 2023; Tuckute et al., 2024), but the present results show that, in different brain areas, the same goodness-of-fit can arise due to very different features of the input, from early sensory to high-level gist (figures 1 and 2). Subjective reports cannot be used to track detailed semantic comprehension in real-time. The present method, by contrast, provides a tentative guess of conscious content at any time point. We acknowledge that it likely only approximates the average thought pattern, and that actual participants may differ in their interests and focus, or even be temporarily distracted and thinking of something else, in which case our method would fail. However, previous work using movies has shown that the fronto-parietal system is specifically mobilized in a consistent intersubject manner whenever stimulus contents is suspenseful and attention-grabbing, e.g. a Hitchcock movie (Naci et al., 2014), and its activation allows to detect residual consciousness in patients (Naci, Sinai and Owen, 2017). The stimuli used here were indeed attention-grabbing podcasts and were the only interesting stimulus available during MRI scanning.

Two other limitations are worth mentioning. First, our analyses are purely correlational; at present, causally stimulating a sufficiently large and content-coding assembly of GNW neurons remains beyond reach. Second, the J-space is a token-based estimate, defined through a simple linear estimate of Jacobian averaged multiple task contexts; as such, it likely fails to reflect the complex and syntactically organized nature of human thought, which would be better captured for instance by tensor product representations (McCoy et al., 2026). As better estimates of LLMs’ hidden thoughts become available, the present work offers a systematic way to compare them with human brain representations.

Do our results imply that advanced LLMs are, in some sense, already conscious? While our work is predicated on the hypothesis that conscious processing and experience is a computational feature of the brain that may ultimately be reproduced in silico (Dehaene, Lau and Kouider, 2017), we note that the transformer architecture is still missing crucial ingredients (Dehaene and Naccache, 2026). One key missing property is the long-range recurrent loops that link associative and sensory regions and, during conscious access, ignite them into a self-sustained and autonomous state that is broadcast back to the processors that generated it (Dehaene, Kerszberg and Changeux, 1998; Dehaene and Changeux, 2011). Transformer language models are purely feedforward, with information flowing only from early to late layers. Thus, J-space representations in the upper third of the network shape the perception and production of subsequent words through attention, but cannot modulate the current or future representation of words in earlier layers. Furthermore, J-space activity is driven bottom-up and ceases when input stops, unlike the ongoing stream of biological consciousness (James, 1890). Newer recurrent models (e.g. Darlow et al., 2025), adaptations of LLM (Dehghani et al., 2018; Geiping et al., 2025; Saunshi et al., 2025; Han et al., 2026), or of state-space models (Lahoti et al., 2026), may provide the missing dynamics and autonomy that LLMs still lack.

## Methods

### Data preparation

**Cephalonauts One.** We analysed the three participants of the Cephalonauts One dataset (Collas et al., 2026), French speakers who listened to episodes of the podcast Les Pieds sur Terre (France Culture) over 24 sessions of five runs of about 15 minutes (120, 121 and 117 runs; about 30 hours per participant). The participants heard the same episodes in the same order. Functional images were acquired at 3 T (multiband factor 6, repetition time 0.52 s, 3-mm isotropic voxels), preprocessed with DeepPrep and projected onto the fsaverage5 cortical surface (20,484 vertices). The onset and duration of each word were provided with the dataset. Each run was linearly detrended and z-scored vertex by vertex, without temporal filtering, and consecutive groups of four volumes were averaged into bins of 2.08 s.

The first and last five bins of each run were excluded from all analyses. Unless stated otherwise, the analyses were restricted to speech-filled bins, whose haemodynamic window (the bin and its five predecessors, about 12.5 s) contained a word onset in every bin (79% of the stimulus bins), so that the alternation of speech and silence did not drive the similarities between features and brain activity.

**Narratives.** To compare listening and reading, we used the dataset of Deniz et al. (Deniz et al., 2019), in which nine participants heard and read the same eleven stories from The Moth; the written stories were presented word by word with the timing of the spoken ones (3 T, repetition time 2.0045 s, 2.24 × 2.24 × 4.1 mm voxels). The two presentations of the validation story were averaged. The raw responses were cleaned as for Cephalonauts One (linear detrending and z-scoring per scan), mapped to fsaverage with the authors' surface mapper and averaged onto fsaverage5. Bins were single volumes, and the first and last ten volumes of each scan were excluded, as in the original study. Vertices without a voxel were left out of all local means, and searchlight centres on the medial wall were discarded (4,687 centres remaining).

### Similarity matrix estimation

We compared brain activity and features space through a searchlight representational similarity analysis. We compared bins by the inner product of their activity patterns (the cross-runs similarity matrix) rather than by their Euclidean distance, because the squared distance $\lVert y_i-y_j\rVert^2=\lVert y_i\rVert^2+\lVert y_j\rVert^2-2\langle y_i,y_j\rangle$ is dominated by the amplitude of each bin (in the ‘Le Petit Prince’ English fMRI dataset (Li et al., 2022), it correlated at about 0.7 with the sum of the two squared norms; also, note that the use of this dataset was dropped because we observed that the larger model had perfectly memorised a large part of ‘Le Petit Prince’). Thus a distance-based model would mostly study how strongly each bin activates a region, whereas the inner product retains only the pattern shared across bins.

Because a cross-product, unlike a correlation, keeps the mean of each pattern, both the data and the features were centred before the cross-run similarity matrices were computed. Each voxel's time series was centred within each run: in a repeated-run control, run means varied by 2–3 standard deviations and followed session time rather than the stimulus, thus reflecting scanner drift. Left in, these offsets would dominate the similarity matrix with run-to-run differences unrelated to the story.

The neural similarity of two bins i and j was the weighted inner product of their patterns,

$$
s_{ij}=\sum_{v\in S}w_v y_{iv}y_{jv}.
$$

The similarity of a feature band across two bins was the inner product of its two bins after the following preprocessing steps. Each band was first pooled into TR bins and convolved with the haemodynamic response, then centred within each run after convolution, with no per-dimension scaling. Without this centering, a band's similarity matrix mainly encodes whether words are present in a bin and the overall amplitude of the bin, not the content of its representation. Centring per run after the convolution also gave the best fits (+12% over the other centring schemes we tested).

Each searchlight ($S$) was a Gaussian weighting ($\sigma=6$ mm, truncated at 15 mm, within a hemisphere, on the midthickness surface, $w\in R^{5124}$) of the vertices around one of the 5,124 vertices of the fsaverage4 mesh. Within each searchlight, the Gaussian-weighted mean of its neighbours was removed from every vertex's time series (local centring), so that the regional mean of the signal did not dominate the similarities, and each vertex was z-scored over the training bins of each cross-validation fold.

### J-lens estimation

The J-lens of a layer $l$ is the Jacobian $J_l$ of the model's final residual stream, before the final normalisation, with respect to the residual stream of layer $l$ (here residual points to the residual property of the transformer model). It was estimated by backpropagating from the final stream, averaging the Jacobian over the token positions of 64 passages of 128 tokens from the training set of wikitext-103 (Merity et al., 2016), then over passages. The first 16 positions and the last position of each passage were left out. The readout direction of a vocabulary token is its row of $(W_U-\bar{w})NJ_l$ normalised to unit norm, where $W_U$ is the unembedding matrix, $\bar{w}$ its mean row over the tokenizer's vocabulary, and $N$ measures the Jacobian of the final normalisation only, then averaged over the positions of the first 32 passages. Centring $W_U$ removes a direction shared by all tokens, and $N$ accounts for the normalisation that precedes the unembedding. We observed that this normalisation was required to obtain J-space with good predicting power, but only for a subset of the models. Adding it did not change in any way the predictive power of the largest models.

### Language model features

Language-model features were extracted by inputting blocks of text in the models which were all causal transformers. For the Cephanolaut dataset, the transcripts of each participant's runs were joined into a single text and read by Qwen3.6-27B (Yang et al., 2025) in windows of 8,192 tokens overlapping by 4,096, so that every word was read with at least 4,096 tokens of context, except for the first run where there was no context prior to the run’s text. For the narratives dataset, the context input in the models was further restricted to each story. Each word was represented by the layer’s activation (residual stream) at the last token of its span, without surrounding punctuation, at layers 44 to 48 of 64 for Qwen3.6-27B and at the same relative depth for all other models. We then average the activations across these five layers, normalising each by its root mean squared. Omitting this normalisation left the results unchanged (J-space unique contribution of 3.2% against 3.3% of the noise ceiling; the two gains in correlation maps were perfectly correlated). Such averaging across layers was done to make the J-space activations less layer dependent.

### J-space decomposition

Following (Gurnee et al., 2026), the J-space component of a word at a layer is the nonnegative combination of K = 25 readout directions closest to the layer activations, found by gradient pursuit: directions were added one at a time by maximal correlation with the remainder, and the coefficients refitted under a nonnegativity constraint. The residual is the layer activations minus this component. Both were averaged over the five layers and kept at full width (5,120 dimensions).

We then refined the content of the J-space by removing the generic, as opposed to content, part of the J-space that was carried by generic tokens whose coefficients vary little with the content of the story. Indeed it quickly appeared to us that some token selected by the gradient pursuit appeared very repeatedly with little dependence on the context. To isolate these generic tokens from the content part, the readout directions of the 12,000 tokens with the largest coefficients were grouped into concepts by average-linkage clustering of their cosine similarities (cut at 0.8). Among the concepts carrying 90% of the coefficients, those whose share varied least across 50-bin epochs were labelled generic, in order of increasing coefficient of variation, until they carried 30% of the coefficients. This cut-off was arbitrarily chosen and had no qualitative influence on the results. The generic part G of the J-space component was moved to the residual: $J'=J-G$ and $R'=R+G$. The cut was chosen on participant 1 and applied by token identity to all participants; for Narratives it was recomputed on its stories. All analyses use J′ and R′, referred to as the J-space and the residual. This isolation of the content part made no qualitative difference in the results presented in the paper: including generic tokens into the J-space halved the residual's unique part (from 1.6 to 0.8, Δr × 1000), the generic part becoming shared between the two, still leaving the J-space unique cortical maps nearly intact (r = 0.99 with the map obtained without generic tokens).

### Control features

Control features were computed from the audio of each episode (resampled to 16 kHz, mono) and from its word-aligned transcript. Continuous features were sampled at 20 Hz; word-level features were defined by each word's onset and offset.

#### Acoustic

(i) Envelope (9 dimensions): the amplitude of the analytic signal (Hilbert transform) of the broadband waveform and of eight band-passed copies (fourth-order Butterworth, zero-phase, band edges logarithmically spaced from 80 to 7,900 Hz), downsampled to 20 Hz by polyphase resampling.

(ii) Mel spectrogram (32): we computed the natural log of the mel spectrogram’s power (25-ms Hann windows, 10-ms hop, 32 mel bands from 50 to 8,000 Hz) plus $10^{-8}$ for stability, averaged over groups of five frames.

(iii) Peak rate (1) following (Oganian and Chang, 2019) the waveform was split into 21 Bark bands (edges 20, 100, 200, …, 7,700 Hz; second-order Butterworth, zero-phase). The squared band signals were downsampled to 100 Hz, averaged into a loudness signal and band-passed between 1 and 10 Hz. Peak-rate events are the moments when this loudness rises fastest: the positive local maxima of its time derivative. The regressor, sampled at 20 Hz, equals the value of the derivative at each event (summed if several events fall in the same 50-ms sample) and 0 elsewhere.

(iv) Acoustic onsets (1): the broadband envelope at 100 Hz, low-passed at 10 Hz, was thresholded at 0.01 (waveform in [−1, 1]), and a unit event marked the end of every sub-threshold stretch lasting at least 0.2 s.

(v) Speech presence (1): 1 during each stretch of speech and 0 elsewhere, stretches being separated by gaps of at least 0.2 s between the offset of a word and the onset of the next.

(vi) Pitch and intensity (5): the fundamental frequency was estimated every 10 ms with pYIN (60–400 Hz, 64-ms frames) and expressed in semitones relative to the median over the run's voiced frames. Intensity was $10\log_{10}$ of the mean squared amplitude in 25-ms frames, every 10 ms. Each word was described by five values computed between its onset and offset: the mean and slope of the pitch over the frames with detectable pitch, its fraction of frames with detectable pitch, and the mean and slope of the intensity. Slopes were those of a least-squares line (0 if fewer than three frames), clipped to their 1st–99th percentiles over words.

#### Voice

The voice group comprised two bands, four values per bin in total: the voice space (three dimensions: log f0, log formant dispersion and harmonics-to-noise ratio, averaged over the bin's voiced frames) and the voice distance (one dimension: how far the bin's voice lies from the average voice of the speaker's gender). Each band entered the encoding model with its own weight.

**Voice space (3):** The voice space (Latinus et al., 2013) has three dimensions: log f0, log formant dispersion ((F4 − F1)/3) and the harmonics-to-noise ratio in dB. To compute it, we measured, every 10 ms, the fundamental frequency by autocorrelation (75–500 Hz), the formants F1–F4 by the Burg method (five formants up to 5,500 Hz, 25-ms windows, pre-emphasis from 50 Hz) and the harmonics-to-noise ratio by cross-correlation (minimum pitch 75 Hz, one period per window, silence threshold of 0.1) using the Praat software (through parselmouth). Praat labels a frame as voiced when the waveform closely repeats itself at a lag between 1/500 and 1/75 s (normalised autocorrelation peak above about 0.45) and is loud enough not to count as silence. Frames were kept when voiced, inside a word, and with finite formants and F4 > F1. A bin with at least five such frames took their mean, and each dimension was z-scored over these voiced bins; the other bins were set to 0.

**Voice distance (1):** An average voice was defined for male and female speakers. First, we observed that a two-component Gaussian mixture of the voiced bins' log f0 separated the speakers' genders (modes near 113 and 187 Hz). Then, for each gender, the posterior-weighted mean and standard deviation of the bins defined the average voice, and a bin's distance to it was the Euclidean norm of its deviation, each dimension divided by the gender's standard deviation. The band was the posterior-weighted sum of the two distances, z-scored over the voiced bins (0 elsewhere).

#### Rate

The rate feature is one-dimensional and measured as $\log(1+n)$, with n the number of words whose onset fell in the bin and that had a language-model feature. We chose this feature by comparing several rate features on one participant, then checked the result on the two others. To a model that already contained the word count, a slowly decaying word count and the time since the last word, we added one at a time the presence of a word, $\log(1+n)$, $n^2$, $\sqrt{n}$, and word counts over windows of 0–2 s after each onset. $\log(1+n)$ gave almost all of the improvement (held-out correlation +3.4 × $10^{-3}$, against +2.3 × $10^{-3}$ for the presence of a word and none for $n^2$), and the other features together added less than 0.5 × $10^{-3}$. In the final model, keeping $\log(1+n)$ alone instead of all ten rate features barely lowered the prediction (from 38.6% to 37.6% of the noise ceiling) and did not change the unique part of the J-space.

#### Timing

Timing features aimed to measure both prosodic and automatic wordform tracking, such as, for example, the effect of a stretching at the end of a phrase, an hesitation or a rushed voicing.

(i) Duration and pauses (1-dimensional each, word-level). To model durations and pauses, we used 4 different bands, each entering as a unique similarity matrix model: first, the log duration, log max(d, 0.01 s) with d capped at 3 s; second, its residual after an ordinary least-squares fit on the numbers of phonemes and syllables (with intercept). This residual captures how much longer or shorter a word was than its length predicts, therefore accounting for a form of local tempo. Third and fourth, the pauses before and after the word, $\log(1+g)$, with g the gap to the previous or next word clipped to [0, 3] s (log 4 for the first and the last word of a run).

(ii) Word tracking (6-dimensional, at 20 Hz): We added, as a single band, a regressor that we constructed from the results of Zhang et al. (Zhang et al., 2026), which identified the intracranial neural code for word form tracking. This code includes the cosine and sine of the position within the word, alone and multiplied by the word's centred duration, to which we added word onsets and offsets. Each column of this 6-dimensional vector was divided by its standard deviation over samples.

#### Word form

(i) Five lexical variables from Lexique 3.83 (New et al., 2004), looked up on the lower-cased word (for homographs, the most frequent entry): log10(1 + film-subtitle frequency per million), and the numbers of syllables, phonemes, morphemes and phonological neighbours. Words absent from Lexique took the counts of the closest entry by Levenshtein distance and the lowest frequency of the corpus.

(ii) Phonological features (24): phones were aligned with the Montreal Forced Aligner (`french_mfa` acoustic model, dictionary and grapheme-to-phoneme model), a phone belonging to the word that contains its midpoint, silences excluded. Each phone was coded by its 24 articulatory features in panphon (−1, 0 or +1), and each word by the sum of its phones' vectors, weighted by its number of phones in the pooling below; each dimension was divided by its standard deviation over bins of the mean phone vector.

#### Semantics

We compared several static word embeddings within the same searchlight model (fastText, word2vec and the input embeddings of Qwen3.6-27B, each at its native dimension and reduced to 10 principal components): word2vec at its native dimension added the most to a lexical baseline of rate and word-form features (0.9% of the noise ceiling, against 0.6% for fastText and for the Qwen3.6-27B embeddings). More precisely, we used for the final model the 500-dimensional skip-gram word2vec vectors trained on the frWaC corpus by Fauconnier in 2015. Punctuation was stripped and French elisions (l', d', qu', jusqu', …) split; each part was looked up as written, then in lower case, then with ligatures spelled out, then split at the remaining apostrophes or hyphens, and the word's vector was the mean of its parts (words with a part missing were left out).

#### Syntactic category

For syntactic category, we used the one-hot universal part of speech of the word's head token (ADJ, ADP, ADV, AUX, CCONJ, DET, INTJ, NOUN, NUM, PART, PRON, PROPN, SCONJ, VERB; punctuation and other tags coded as zeros).

#### Syntax

Sentences, cut at [“.”,”?”,”!”,”…”] or after 40 words, were parsed with spaCy (`fr_core_news_md`) for dependencies and benepar (`benepar_fr2`) for constituents. Tokens were mapped to words by character offset; tokens without a letter or digit were removed and their dependents attached to the nearest kept ancestor; each word was represented by its head token.

The dependency features were computed from the arcs of the parse, each linking two different words of the sentence; we call the earlier word of an arc its start and the later word its end. For each word w, we counted the arcs that start at w (links to a later word), the arcs that end at w (links to an earlier word) and the open arcs, which start at or before w and end after it (dependencies still unresolved after w). We also computed an integration cost following the dependency locality theory (Gibson, 2000). Calling referent a word whose head token is a noun, a proper noun or a verb, the cost of w was 1 if w is a referent (0 otherwise), plus, for each arc ending at w, the number of referents between the arc's start (excluded) and w (included). This cost is high when w completes long dependencies that span many nouns and verbs.

The constituent features were the numbers of phrases starting and ending at w (preterminals excluded), the depth of w's leaf in the tree, and the same integration cost over the phrases closed at w.

Integration costs were transformed by $\log(1+x)$.

#### Adaptation to English for the Narratives dataset

The same definitions were applied to the English stories with English resources: the GoogleNews word2vec vectors (300 dimensions), the English Lexicon Project for word form, the authors' phone alignments (CMU phone set, mapped to panphon features, a phone belonging to the word in which it starts), and spaCy `en_core_web_md` with `benepar_en3`.

#### Visual features

For reading, the acoustic features were replaced by features of the displayed frames, rendered as in the experiment (each word in black bold sans-serif on mid-grey, scaled to a mean word width of 6° within a 14° field, above a white fixation cross) and sampled at 20 Hz: the log standard deviation of lightness and the log contrast energy in eight octave-spaced spatial-frequency bands from 2 to 256 cycles per image (9); Gabor energy at five scales and eight orientations, averaged over a 2 × 2 grid and log-transformed (160); the mean and standard deviation of CIE L* lightness (2); the share of the squared lightness gradient in each cell of a 3 × 3 grid (9); the mean absolute change in lightness when the displayed word changes (1); text presence (1); the count of each letter a–z in the word (26); and the motion-energy features released with the dataset (6,555).

#### Binning

Word-level features reached the bins through a 1-s window: each word was active from its onset to 1 s later, and a bin held $F_t/\sqrt{O_t}$ with $F_t=\sum_{w\in\{\mathrm{Active\ Words}\}}o_{wt}(x_w-\mu)$, the sum of the active words' features minus their mean over all words $\mu$, each weighted by the fraction $o_{wt}$ of the word's window that falls in the bin, and $O_t=\sum_w o_{wt}$ (0 for an empty bin; for the phonological features, words were weighted by their number of phones).

Linguistic word-level dimensions (pitch and intensity, duration and pauses, word form, category and syntactic counts) were first divided by their standard deviation over words; the semantic vectors and language-model features were left unscaled. Continuous features took the mean of their samples in each bin minus their mean over all bins.

Every band was then convolved within its run, with no history before the run start, with the canonical SPM haemodynamic response integrated over one bin and sampled at the centres of the six following bins (unit norm), and centred per run. Within the encoding model, each band was centred over all bins and scaled so that its largest squared distance between two bins was one.

A more refined analysis which allowed each predictor to modulate its haemodynamic filter did not qualitatively change the results of the study.

### Encoding model and variance partitioning

The predicted similarity of two bins was a nonnegative weighted sum of the bands' similarities, $p_{ij}=\sum_a w_a\langle z_a(i),z_a(j)\rangle$, with weights fitted by nonnegative least squares on the training pairs and normalised to sum to one. Here $z_a(i)$ is the binned activations of feature band $a$, at bin $i$. Pairs were drawn from two different sessions (and two different stories for the Narratives recording which included only one session), so that the model minimized bins sharing the drift or the haemodynamic response of a run (although we can’t exclude a shared drift across two sessions). Models were fitted for each participant separately, cross-validated over four folds of contiguous sessions (Narratives: contiguous stories), and scored by the Pearson correlation between predicted and measured similarities over the held-out pairs. The unique part of a group of features was the score of the full model minus that of the model refitted without the group's bands. The cumulative contribution of the groups was measured with a ladder of nested models, each step adding one group to the previous ones, in the order acoustic, voice, rate, timing, word form, semantic, category, constituents, dependencies, residual and J-space.

### Noise ceiling and statistics

The noise ceiling of a searchlight was estimated from the agreement between participants: the Pearson correlation $r_{AB}$ between the similarity matrices of two participants over cross-session pairs of bins, averaged over the three pairs of participants and the four cross-validation folds. Because we assumed that the noise of the two participants' matrices is independent, the correlation that any model can reach with one participant's matrix is bounded by $\sqrt{r_{AB}}$, the ceiling used throughout. Its null paired each run of the first participant with the run at the same position in the next session of the second participant (mismatched episodes). Centres whose agreement exceeded this null (one-sided t-test over the 12 pair × fold values, Benjamini–Hochberg false discovery rate $q < 0.05$, $r_{AB}>0$) were called reliable, and contributions are reported as percentages of the ceiling, $\Delta r/\sqrt{r_{AB}}$, averaged over the reliable centres. The ceiling of the speech-filled analyses was computed on the same bins. A contribution was significant at a centre when its 12 fold × participant values (36 for Narratives) were positive in a one-sided t-test, corrected across centres (q < 0.05).

### Functional clustering

Each searchlight centre was described by the share of the explained similarity that each group of features carried in the full model (the product partitioning of the full model's held-out correlation and each band's split correlation, summed within groups and normalised: negative values were set to zero and each group's value was divided by the sum over the groups, so that the shares of a centre sum to one), averaged over folds and participants. The groups were acoustic, voice, word form (rate, timing and word form), semantic, syntax, residual and J-space. Reliable centres whose full-model fit exceeded the first quartile (2,707 centres) were clustered by k-means on the square root of their profiles (50 initialisations). The square root keeps the groups with the largest shares from dominating the distances between centres: a given difference between two shares weighs more when the shares are small, so that groups carrying little of the explained similarity still shape the clusters. The number of clusters was the largest k between 2 and 8 whose clustering was stable across halves of the data (folds 1–2 against 3–4, adjusted Rand index (ARI) ≥ 0.75), which gave k = 6. The ARI measures the agreement between two partitions of the same centres from the pairs of centres that both partitions group together or both separate, corrected for chance: it is 1 for identical partitions and 0 on average for unrelated ones (Hubert and Arabie, 1985).

For Narratives, the listening and reading profiles of each centre were concatenated and k was set to 5. More precisely, in Cephalonauts One, the ARI was 0.96, 0.90, 0.53, 0.87, 0.86, 0.59 and 0.66 for k = 2 to 8, which gave k = 6, and any threshold between 0.67 and 0.85 would have given the same number. In Narratives, only the partitions into two and three clusters reached the threshold (ARI of 0.83 and 0.79, against 0.71 to 0.53 for four to eight clusters). These three clusters grouped the auditory, the visual and the associative centres, the last one mixing the temporal language network, where the J-space and the residual each carried about a third of the explained variance, with the regions where the J-space carried most of it. We used five clusters, two more than the criterion gave, so that these two sets of regions had separate clusters, as in Cephalonauts One. The five-cluster partition was less reproducible (ARI of 0.68), but its J-space cluster did not depend on this choice: with four clusters, the associative cluster already split into a language cluster and a J-space cluster that contained 1,090 of the 1,095 centres of the five-cluster J-space cluster, and going from four to five clusters divided the visual cluster into occipital and parieto-occipital clusters.

### Data-driven functional embeddings

In parallel to these feature-driven analyses, we turned to a purely data-driven analysis, which questioned if temporal patterns of regional activations were similar across different brain modules, and similarly across subjects. Indeed, previous results have shown that the occipital cortex of subjects watching movies in the scanner fluctuates according to the same visual events (Hasson et al., 2004). Our first analysis revealed that such synchronization extended, to a weaker extent, beyond sensory areas to associative cortices.

We computed second order functional correlations across subjects and across runs to remove as much as possible the influence of physiological effects. More precisely, subjects' activity were first projected on a common fsaverage cortical surface, and paved with 5,124 searchlight vertices. We then computed the TR x TR similarity matrix of functional activity, which identifies patterns of activity within the searchlight center that correlated across one run TR and that of another run. Correlating these flattened matrices across subjects then revealed if the correlations of spatio-temporal patterns of activations across stories were robust across subjects. Such noise-ceiling correlation was high in the primary auditory cortex (r = 0.12), superior temporal gyrus (r = 0.17) and sulcus (r = 0.08), demonstrating synchronous cross-run auditory and linguistic processing similarities across subjects (Hasson et al., 2004; Lerner et al., 2011). It was also strongly significant within associative cortices such as dorso-prefrontal cortex (r = 0.02), anterior cingulate gyrus (r = 0.008), posterior cingulate (r = 0.007). The significance is here due to the large number of temporal bin pairs (about 60 million pairs per cross-validation fold).

These shared spatio-temporal patterns of activity are nevertheless perhaps distinct between sensory and associative cortices. To compare them, we correlated the spatio-temporal patterns of activity of distinct searchlight centers, across subjects pairs. For each pair of participants (A, B), entry (c, c′) is the correlation between A's similarity matrix at centre c and B's at centre c′, over cross-session pairs of bins. This is averaged over the three pairs of participants, made symmetric and disattenuated.

Remarkably, searchlight center co-organized along a low-dimensional, non-linear, manifold, as revealed by embedding these cross-center correlation vectors into a low-dimensional space (diffusion embeddings (Margulies et al., 2016),). Importantly, spatially distant associative regions clustered together, showing the existence of a broad network of regions that were functionally similarly responsive. Crucially, the estimation of these gradients became increasingly more robust as the amount of data that was recorded per subject increased, scaling from 0.54 for 4, 15-minutes, runs per subject to 0.86 for a split-half reliability using 24, 15-minutes, runs per subject. This highlights the importance of extending datasets along the time per subject rather than number of subject axes.

The embedding was a diffusion map (Coifman and Lafon, 2006), the method used to describe the principal gradients of cortical organisation (Margulies et al., 2016). Its input was the cross-participant similarity matrix described above, disattenuated: the correlation between centres $c$ and $c'$ divided by $\sqrt{r_{cc}r_{c'c'}}$, where $r_{cc}$ is the agreement of centre $c$ with itself across participants, over the 4,402 centres whose own agreement was significant. Each row kept only its 10% largest values (the others set to 0), and this sparse matrix, made symmetric, was used directly as the affinity between centres. The diffusion map treats this affinity as a graph on which a random walk steps from each centre to the others with probabilities proportional to their affinity (α = 0, i.e. without correcting for the local density of centres); the gradients are the leading eigenvectors of this random walk, the trivial constant one excluded, each scaled by its eigenvalue (diffusion time 1). Two centres are therefore close in the embedding when one step of the walk from either leads to similar centres. These settings gave the most reproducible gradients between two halves of the data (12 sessions each) among the row thresholds, affinity kernels, values of α and diffusion times we tested.

### Scale series

To follow the J-space across model generations, we applied the same pipeline to 24 open language models released between 2021 and 2026: GPT-fr (124M and 1B parameters), XGLM (564M, 1.7B, 2.9B and 7.5B), mGPT (1.3B and 13B), BLOOM (560M, 1.7B, 3B and 7.1B), Mistral 7B, the base Qwen 2.5 (0.5B to 14B) and Qwen3 models (0.6B to 14B), and Qwen3.6-27B. Each model's J-lens was fitted with the recipe above, and its features were taken at the five layers around 72% of its depth, in windows of 2,048 tokens with 1,024 tokens of context (GPT-fr: 1,024 and 512; mGPT: 512 and 256). For the models without rotary position embeddings (GPT-fr, XGLM, mGPT and BLOOM), the mean of the J-space and residual at each position of the window (32 position bins) was removed. A lens was considered degenerate when the effective rank of its readout directions fell below 4 at one of the five layers, or when the concept J-space carried more energy than the full J-space (only XGLM 1.7B with the final recipe). Each model's J-space and residual replaced those of Qwen3.6-27B in the encoding model of the main analysis, and each model's J-space was also entered jointly with Qwen3.6-27B's residual.

### Benchmarks

The J-lens of each model was scored on the six lens-evaluation sets of (Gurnee et al., 2026), ranking each target among about 8,000 whole words shared by the tokenizers, and corrected for a mismatched-prompt control as (score − control)/(1 − control). Linguistic abilities were measured with MultiBLiMP 1.0 (Jumelet et al., 2026) in English (770 pairs) and French (2,548 pairs), as the share of minimal pairs whose grammatical sentence the model found more probable. Expert knowledge was measured with MMLU (Hendrycks et al., 2021) under the OLMES protocol (Gu et al., 2025), five-shot, in English and in French (the French questions in the English frame), keeping the better of the letter and completion formulations.

### Vertex-wise encoding model

To compare the searchlight RSA with a model that fits each vertex freely, we fitted a vertex-wise banded ridge regression to the same data (Supplementary Fig. 9). The design held the 35 feature bands of the main analysis, convolved with the canonical haemodynamic response, with the J-space and the residual at full width (5,120 columns each). The rows were the speech-filled bins, and features and vertex signals were centred per run over these bins. Each band was divided by the square root of its total variance over the training bins, and each vertex was z-scored with the training statistics. Each band had its own regularisation at each vertex, chosen on the inner folds of a nested cross-validation across sessions (4 outer folds of contiguous sessions, 3 inner folds of the training sessions): each model started from the regularisations of the model it extends, the newly added group was set by a grid search, and all regularisations were then refined by 30 gradient steps on the inner-fold error. Each ridge was solved exactly by preconditioned conjugate gradient. The models were the nested models of the main analysis's ladder together with a model of the controls and the J-space alone, so that the J-space could be entered before the residual, and each was scored by the held-out Pearson correlation of each vertex's time course.

The noise ceiling of each vertex was estimated across participants. In each searchlight (the vertices within 15 mm on the cortical mid-thickness), the signal of one participant predicted each vertex of another participant by ridge regression, under the same cross-validation. With two source participants s and u for a target vertex, and assuming that each prediction is the shared signal plus independent noise, the ceiling $c$ satisfies $c^2=r_s r_u/\operatorname{corr}(p_s,p_u)$, where $r_s$ and $r_u$ are the held-out correlations of the two predictions with the target and $\operatorname{corr}(p_s,p_u)$ the correlation between the two predictions; numerator and denominator were summed over the folds and the three target participants. Reliable vertices were those whose cross-participant prediction exceeded zero (one-sided t-test over the 24 target × source × fold values, Benjamini–Hochberg q < 0.05) and whose $c^2$ was positive (18,054 of 20,484 vertices). Scores are reported in % of c, averaged over the reliable vertices.

The J-space's gain is the controls + J-space model minus the controls model, the residual's gain is the full model minus the controls + J-space model, and the part of the J-space's gain also predicted by the residual is the J-space's gain minus its unique part (the full model minus the controls + residual model). The residual alone predicted 98% of the J-space's gain.

To test whether this overlap carries the J-space's representational geometry, we ran the searchlight RSA of the main analysis, with identical settings, on the encoding model's cross-validated predictions instead of the measured signal: in each outer fold, the ridge was refitted on the training sessions at the selected regularisations, and its predictions of the held-out sessions were the RSA's target. In the predictions of the controls + residual model, which has no J-space input, the J-space still explained a unique part of the similarity structure: 4.8% of the full-model correlation, against 2.2% for the predictions of the controls alone and 10.8% for the measured fMRI, with a unique map that correlated at r = 0.93 with the fMRI's (Supplementary Fig. 9D). Because a ridge fit could in principle create such a part by itself, we repeated the analysis on a simulated brain without J-space structure. For each participant, each vertex's signal was a weighted sum of the control and residual bands only, with weights drawn at random from the ridge's prior at the fitted regularisations (a Gaussian of variance proportional to $1/\lambda$ for each band), scaled so that the controls + residual model reached the same held-out correlation as on the real data, and added to noise taken from the participant's own signal reversed in time within each run, which keeps its temporal and spatial structure but removes its alignment with the stimulus. Passed through the same refits and RSA, the predictions of this simulated brain gave a J-space unique part of 0.002% (0.004% with white noise instead of the reversed signal).

## Use of artificial intelligence.

The code base initially developed for this study was created by P. Orhan, and refined from July 2026 onwards with the help of coding agents, notably Opus 5.5 and Fable 5.1. All scripts run for this publication, as well as data preprocessing and features generation were double-checked by P. Orhan before submission.

## Acknowledgments

This work was granted access to the HPC resources of IDRIS under the allocations 2026-AD011018731 (L.Jeantin and P.Orhan) and 2026-AD011016257R1 and 2026-AD011014524R3 made by GENCI (P.Orhan). The author would like to thank IDRIS for their support on the Jean-Zay and Dalia cluster as well as Teven Le Scao, Pablo Diego-Simón and Yves Boubenec for their comments on that work.

## References

- Boveroux, P. et al. (2010) ‘Breakdown of within- and between-network Resting State Functional Magnetic Resonance Imaging Connectivity during Propofol-induced Loss of Consciousness’, Anesthesiology, 113(5), pp. 1038–1053. Available at: <https://doi.org/10.1097/ALN.0b013e3181f697f5>.

- Brown, T. et al. (2020) ‘Language Models are Few-Shot Learners’, Advances in Neural Information Processing Systems. Curran Associates, Inc., pp. 1877–1901. Available at: <https://papers.nips.cc/paper/2020/hash/1457c0d6bfcb4967418bfb8ac142f64a-Abstract.html> (Accessed: 28 September 2023).

- Butlin, P. et al. (2026) ‘Identifying indicators of consciousness in AI systems’, Trends in Cognitive Sciences, 30(6), pp. 488–501. Available at: <https://doi.org/10.1016/j.tics.2025.10.011>.

- Caucheteux, C., Gramfort, A. and King, J.-R. (2023) ‘Evidence of a predictive coding hierarchy in the human brain listening to speech’, Nature Human Behaviour, 7(3), pp. 430–441. Available at: <https://doi.org/10.1038/s41562-022-01516-2>.

- Chang, C.H.C., Nastase, S.A. and Hasson, U. (2022) ‘Information flow across the cortical timescale hierarchy during narrative construction’, Proceedings of the National Academy of Sciences, 119(51), p. e2209307119. Available at: <https://doi.org/10.1073/pnas.2209307119>.

- Cogitate Consortium et al. (2025) ‘Adversarial testing of global neuronal workspace and integrated information theories of consciousness’, Nature, 642(8066), pp. 133–142. Available at: <https://doi.org/10.1038/s41586-025-08888-1>.

- Coifman, R.R. and Lafon, S. (2006) ‘Diffusion maps’, Applied and Computational Harmonic Analysis, 21(1), pp. 5–30. Available at: <https://doi.org/10.1016/j.acha.2006.04.006>.

- Collas, A. et al. (2026) ‘Cephalonauts One: A deep fMRI dataset for decoding naturalistic speech in the human brain’ [Preprint]. arXiv. Available at: <https://doi.org/10.48550/arXiv.2610.03558>.

- Damasio, A. and Carvalho, G.B. (2013) ‘The nature of feelings: evolutionary and neurobiological origins’, Nature Reviews Neuroscience, 14(2), pp. 143–152. Available at: <https://doi.org/10.1038/nrn3403>.

- Darlow, L. et al. (2025) ‘Continuous Thought Machines’ [Preprint]. arXiv. Available at: <https://doi.org/10.48550/arXiv.2505.05522>.

- Dehaene, S. (2001) ‘Towards a cognitive neuroscience of consciousness: basic evidence and a workspace framework’, Cognition, 79(1–2), pp. 1–37. Available at: <https://doi.org/10.1016/s0010-0277(00)00123-2>.

- Dehaene, S. and Changeux, J.-P. (2011) ‘Experimental and Theoretical Approaches to Conscious Processing’, Neuron, 70(2), pp. 200–227. Available at: <https://doi.org/10.1016/j.neuron.2011.03.018>.

- Dehaene, S., Kerszberg, M. and Changeux, J.P. (1998) ‘A neuronal model of a global workspace in effortful cognitive tasks’, Proceedings of the National Academy of Sciences of the United States of America, 95(24), pp. 14529–14534. Available at: <https://doi.org/10.1073/pnas.95.24.14529>.

- Dehaene, S., Lau, H. and Kouider, S. (2017) ‘What is consciousness, and could machines have it?’, Science, 358(6362), pp. 486–492. Available at: <https://doi.org/10.1126/science.aan8871>.

- Dehaene, S. and Naccache, L. (2026) ‘Does Claude possess a conscious global workspace? A commentary on “Verbalizable Representations Form a Global Workspace in Language Models” (Gurnee et al., Anthropic)’ [Preprint]. arXiv. Available at: <https://doi.org/10.48550/arXiv.2612.30393>.

- Dehghani, M. et al. (2018) ‘Universal Transformers’ [Preprint]. arXiv. Available at: <https://doi.org/10.48550/arxiv.1807.03819>.

- Del Cul, A., Baillet, S. and Dehaene, S. (2007) ‘Brain dynamics underlying the nonlinear threshold for access to consciousness’, PLoS biology, 5(10), p. e260. Available at: <https://doi.org/10.1371/journal.pbio.0050260>.

- Deniz, F. et al. (2019) ‘The Representation of Semantic Information Across Human Cerebral Cortex During Listening Versus Reading Is Invariant to Stimulus Modality’, The Journal of Neuroscience: The Official Journal of the Society for Neuroscience, 39(39), pp. 7722–7736. Available at: <https://doi.org/10.1523/JNEUROSCI.0675-19.2019>.

- Duncan, J. (2010) ‘The multiple-demand (MD) system of the primate brain: mental programs for intelligent behaviour’, Trends Cogn Sci, 14(4), pp. 172–9. Available at: <https://doi.org/10.1016/j.tics.2010.01.004>.

- Dupré la Tour, T., Visconti di Oleggio Castello, M. and Gallant, J.L. (2025) ‘The Voxelwise Encoding Model framework: A tutorial introduction to fitting encoding models to fMRI data’, Imaging Neuroscience, 3. Available at: <https://doi.org/10.1162/imag_a_00575>.

- Fedorenko, E., Duncan, J. and Kanwisher, N. (2012) ‘Language-Selective and Domain-General Regions Lie Side by Side within Broca’s Area’, Curr Biol, 22(21), pp. 2059–62. Available at: <https://doi.org/10.1016/j.cub.2012.09.011>.

- Fisch, L. et al. (2009) ‘Neural “‘Ignition’”: Enhanced Activation Linked to Perceptual Awareness in Human Ventral Stream Visual Cortex’, Neuron, 64, pp. 562–574.

- Fleming, S.M. et al. (2010) ‘Relating Introspective Accuracy to Individual Differences in Brain Structure’, Science, 329(5998), pp. 1541–1543. Available at: <https://doi.org/10.1126/science.1191883>.

- Gaillard, R. et al. (2009) ‘Converging intracranial markers of conscious access’, PLoS biology, 7(3), p. e61. Available at: <https://doi.org/10.1371/journal.pbio.1000061>.

- Geiping, J. et al. (2025) ‘Scaling up Test-Time Compute with Latent Reasoning: A Recurrent Depth Approach’, neural information processing systems. Neural Information Processing Systems Foundation, pp. 46242–46293. Available at: <https://doi.org/10.52202/085713-1380>.

- Gibson, E. (2000) ‘The dependency locality theory: A distance-based theory of linguistic complexity’, Image, language, brain: Papers from the first mind articulation project symposium. Cambridge, MA, US: The MIT Press, pp. 94–126.

- Gu, J. et al. (2025) ‘A Survey on LLM-as-a-Judge’ [Preprint]. arXiv. Available at: <https://doi.org/10.48550/arXiv.2411.15594>.

- Gurnee, W. et al. (2026) ‘Verbalizable Representations Form a Global Workspace in Language Models’ [Preprint]. arXiv. Available at: <https://doi.org/10.48550/arXiv.2607.15495>.

- Gwilliams, L. et al. (2025) ‘Hierarchical dynamic coding coordinates speech comprehension in the human brain’, bioRxiv, p. 2024.04.19.590280. Available at: <https://doi.org/10.1101/2024.04.19.590280>.

- Han, X.N. et al. (2026) ‘AdaLoop: Thinking with the Vision Encoder’ [Preprint]. arXiv. Available at: <https://doi.org/10.48550/arXiv.2610.21323>.

- Hasson, U. et al. (2004) ‘Intersubject Synchronization of Cortical Activity During Natural Vision’, Science, 303(5664), pp. 1634–1640. Available at: <https://doi.org/10.1126/science.1089506>.

- Heer, W.A. de et al. (2017) ‘The Hierarchical Cortical Organization of Human Speech Processing’, Journal of Neuroscience, 37(27), pp. 6539–6557. Available at: <https://doi.org/10.1523/JNEUROSCI.3267-16.2017>.

- Hendrycks, D. et al. (2021) ‘Measuring Massive Multitask Language Understanding’ [Preprint]. arXiv. Available at: <https://doi.org/10.48550/arXiv.2009.03300>.

- Hubert, L.J. and Arabie, P. (1985) ‘Comparing partitions’, Journal of Classification, 2(2–3), pp. 193–218. Available at: <https://doi.org/10.1007/BF01908075>.

- Huth, A.G. et al. (2016) ‘Natural speech reveals the semantic maps that tile human cerebral cortex’, Nature, 532(7600), pp. 453–458. Available at: <https://doi.org/10.1038/nature17637>.

- James, W. (1890) The principles of psychology. New York: Holt.

- Jumelet, J. et al. (2026) ‘MultiBLiMP 1.0: A Massively Multilingual Benchmark of Linguistic Minimal Pairs’ [Preprint]. arXiv. Available at: <https://doi.org/10.48550/arXiv.2504.02768>.

- Kriegeskorte, N., Goebel, R. and Bandettini, P. (2006) ‘Information-based functional brain mapping’, Proceedings of the National Academy of Sciences, 103(10), pp. 3863–3868. Available at: <https://doi.org/10.1073/pnas.0600244103>.

- Kriegeskorte, N., Mur, M. and Bandettini, P. (2008) ‘Representational similarity analysis - connecting the branches of systems neuroscience’, Frontiers in Systems Neuroscience, 2, p. 4. Available at: <https://doi.org/10.3389/neuro.06.004.2008>.

- Kronemer, S.I. et al. (2022) ‘Human visual consciousness involves large scale cortical and subcortical networks independent of task report and eye movement activity’, Nature Communications, 13(1), p. 7342. Available at: <https://doi.org/10.1038/s41467-022-35117-4>.

- Kumar, S. et al. (2024) ‘Shared functional specialization in transformer-based language models and the human brain’, Nature Communications, 15(1), pp. 5523–5523. Available at: <https://doi.org/10.1038/s41467-024-49173-5>.

- Lahoti, A. et al. (2026) ‘Mamba-3: Improved Sequence Modeling using State Space Principles’ [Preprint]. arXiv. Available at: <https://doi.org/10.48550/arXiv.2603.15569>.

- Lau, H. and Rosenthal, D. (2011) ‘Empirical support for higher-order theories of conscious awareness’, Trends in Cognitive Sciences, 15(8), pp. 365–373. Available at: <https://doi.org/10.1016/j.tics.2011.05.009>.

- Laureys, S., Owen, A.M. and Schiff, N.D. (2004) ‘Brain function in coma, vegetative state, and related disorders’, Lancet Neurol, 3(9), pp. 537–46.

- Levinson, M. et al. (2021) ‘Cortical and subcortical signatures of conscious object recognition’, Nature Communications, 12(1), p. 2930. Available at: <https://doi.org/10.1038/s41467-021-23266-x>.

- Li, J. et al. (2022) ‘Le Petit Prince multilingual naturalistic fMRI corpus’, Scientific Data, 9(1), p. 530. Available at: <https://doi.org/10.1038/s41597-022-01625-7>.

- Margulies, D.S. et al. (2016) ‘Situating the default-mode network along a principal gradient of macroscale cortical organization’, Proceedings of the National Academy of Sciences, 113(44), pp. 12574–12579. Available at: <https://doi.org/10.1073/pnas.1608282113>.

- Mashour, G.A. et al. (2020) ‘Conscious Processing and the Global Neuronal Workspace Hypothesis’, Neuron, 105(5), pp. 776–798. Available at: <https://doi.org/10.1016/j.neuron.2020.01.026>.

- McCoy, R.T. et al. (2026) ‘The Emergent Symbolic Structure of Artificial Neural Networks’ [Preprint]. arXiv. Available at: <https://doi.org/10.48550/arXiv.2608.29530>.

- Merity, S. et al. (2016) ‘Pointer Sentinel Mixture Models’ [Preprint]. arXiv. Available at: <https://doi.org/10.48550/arXiv.1609.07843>.

- Millet, J. et al. (2022) ‘Toward a realistic model of speech processing in the brain with self-supervised learning’, Advances in Neural Information Processing Systems, 35, pp. 33428–33443.

- Naci, L. et al. (2014) ‘A common neural code for similar conscious experiences in different individuals’, Proceedings of the National Academy of Sciences of the United States of America, 111(39), pp. 14277–14282. Available at: <https://doi.org/10.1073/pnas.1407007111>.

- Naci, L., Sinai, L. and Owen, A.M. (2017) ‘Detecting and interpreting conscious experiences in behaviorally non-responsive patients’, NeuroImage, 145(Pt B), pp. 304–313. Available at: <https://doi.org/10.1016/j.neuroimage.2015.11.059>.

- New, B. et al. (2004) ‘Lexique 2: a new French lexical database’, Behavior Research Methods, Instruments, & Computers: A Journal of the Psychonomic Society, Inc, 36(3), pp. 516–524. Available at: <https://doi.org/10.3758/bf03195598>.

- Nili, H. et al. (2014) ‘A Toolbox for Representational Similarity Analysis’, PLOS Computational Biology, 10(4), p. e1003553. Available at: <https://doi.org/10.1371/journal.pcbi.1003553>.

- Oganian, Y. and Chang, E.F. (2019) ‘A speech envelope landmark for syllable encoding in human superior temporal gyrus’, Science Advances, 5(11), p. eaay6279. Available at: <https://doi.org/10.1126/sciadv.aay6279>.

- OpenAI et al. (2024) ‘GPT-4 Technical Report’ [Preprint]. arXiv. Available at: <https://doi.org/10.48550/arXiv.2303.08774>.

- Pallier, C., Devauchelle, A.D. and Dehaene, S. (2011) ‘Cortical representation of the constituent structure of sentences’, Proc Natl Acad Sci U S A, 108(6), pp. 2522–7. Available at: <https://doi.org/10.1073/pnas.1018711108>.

- Pasquiou, A. et al. (2023) ‘Information-Restricted Neural Language Models Reveal Different Brain Regions’ Sensitivity to Semantics, Syntax, and Context’, Neurobiology of Language, 4(4), pp. 611–636. Available at: <https://doi.org/10.1162/nol_a_00125>.

- Quian Quiroga, R. et al. (2014) ‘Single-cell responses to face adaptation in the human medial temporal lobe’, Neuron, 84(2), pp. 363–369. Available at: <https://doi.org/10.1016/j.neuron.2014.09.006>.

- Quiroga, R.Q. et al. (2008) ‘Human single-neuron responses at the threshold of conscious recognition’, Proc Natl Acad Sci U S A, 105(9), pp. 3599–604.

- Redinbaugh, M.J. et al. (2020) ‘Thalamus Modulates Consciousness via Layer-Specific Control of Cortex’, Neuron, 106(1), pp. 66-75.e12. Available at: <https://doi.org/10.1016/j.neuron.2020.01.005>.

- Saunshi, N. et al. (2025) ‘Reasoning with Latent Thoughts: On the Power of Looped Transformers’, International Conference on Learning Representations, pp. 14855–14881. Available at: <https://doi.org/10.48550/arxiv.2502.17416>.

- Sergent, C., Baillet, S. and Dehaene, S. (2005) ‘Timing of the brain events underlying access to consciousness during the attentional blink’, Nature Neuroscience, 8(10), pp. 1391–1400. Available at: <https://doi.org/10.1038/nn1549>.

- Seth, A.K. (2025) ‘Conscious artificial intelligence and biological naturalism’, The Behavioral and Brain Sciences, 49, p. e315. Available at: <https://doi.org/10.1017/S0140525X25000032>.

- Storm, J.F. et al. (2024) ‘An integrative, multiscale view on neural theories of consciousness’, Neuron, 112(10), pp. 1531–1552. Available at: <https://doi.org/10.1016/j.neuron.2024.02.004>.

- Tasserie, J. et al. (2022) ‘Deep brain stimulation of the thalamus restores signatures of consciousness in a nonhuman primate model’, Science advances, 8(11), p. eabl5547.

- Tononi, G. (2004) ‘An information integration theory of consciousness’, BMC Neuroscience, 5(1), pp. 42–42. Available at: <https://doi.org/10.1186/1471-2202-5-42>.

- Tuckute, G. et al. (2024) ‘Driving and suppressing the human language network using large language models’, Nature Human Behaviour, 8(3), pp. 544–561. Available at: <https://doi.org/10.1038/s41562-023-01783-7>.

- Uhrig, L. et al. (2016) ‘Cerebral responses to local and global auditory novelty under general anesthesia.’, Neuroimage, 141, pp. 326–340. Available at: <https://doi.org/10.1016/j.neuroimage.2016.08.004>.

- Vanhaudenhuyse, A. et al. (2010) ‘Default network connectivity reflects the level of consciousness in non-communicative brain-damaged patients’, Brain, 133(1), pp. 161–171. Available at: <https://doi.org/10.1093/brain/awp313>.

- van Vugt, B. et al. (2018) ‘The threshold for conscious report: Signal loss and response bias in visual and frontal cortex’, Science, 360(6388), pp. 537–542. Available at: <https://doi.org/10.1126/science.aar7186>.

- Wehbe, L. et al. (2014) ‘Simultaneously Uncovering the Patterns of Brain Regions Involved in Different Story Reading Subprocesses’, PLOS ONE, 9(11), p. e112575. Available at: <https://doi.org/10.1371/journal.pone.0112575>.

- Yang, A. et al. (2025) ‘Qwen3 Technical Report’ [Preprint]. arXiv. Available at: <https://doi.org/10.48550/arXiv.2505.09388>.

- Zhang, Y. et al. (2026) ‘Human cortical dynamics of auditory word form encoding’, Neuron, 114(1), pp. 167-180.e6. Available at: <https://doi.org/10.1016/j.neuron.2025.10.011>.

## Supplementary figures

### Supplementary Figure 1

Lateral, dorsal, medial and ventral views of the z-scored increase in correlation for each step of the ladder. This supplements Fig1, panel C.

*Panel labels.* Acoustic +5.1%, voice +0.5%, rate +1.5%, timing +1.9%, word form +0.7%, semantic +4.2%, category +1.3%, syntax +0.06%, residual (unique) +1.8%, shared +9.3%, J-space (unique) +3.3%.

### Supplementary Figure 2

A) Correlations of the flattened cross-run similarity matrices across feature bands for the Cephalonauts dataset. B) Example of within-run and cross-run similarity matrices of the Cephalonauts dataset for 5 groups of features (separated by the vertical and horizontal line). The analysis uses bins that are not part of the same episodes.

*Panel A feature groups.* Acoustic, voice, voice distance, rate, timing, wordform, semantic, category, constituents, dependencies, J-space, residual.

*Panel B matrices.* Acoustic, Word2vec, syntax, residual, J-space. Cosine between bins.

### Supplementary Figure 3

Functional decomposition for the Cephalonauts dataset. A) Medial, dorsal and ventral views of the unique increase in correlation predicted by the residual and J-space. B) Functional cluster with lateral, medial, dorsal and ventral views.

*Panel B. Printed counts of centres by cluster.*

| Cluster | Centres |
| ---: | ---: |
| 1 | 214 |
| 2 | 216 |
| 3 | 364 |
| 4 | 530 |
| 5 | 841 |
| 6 | 542 |

### Supplementary Figure 4

Subcortical and cerebellar structures. The RSA forward model was repeated on the thalamus, the hippocampus and the cerebellar cortex, delineated on each participant's own anatomy, each structure and hemisphere (L, R) forming one region in place of a searchlight. The structures were segmented on the participant's mean functional image with SynthSeg (Billot et al., 2023), and a region held the 3-mm voxels with at least half of their volume inside the structure (316–371 voxels for the thalamus, 120–156 for the hippocampus and 1,660–2,034 for the cerebellar cortex, whose most inferior part lay outside the field of view in two participants). Unlike in the searchlights, the mean signal of the region was not removed (no local centering) as it was found to be best predicted. For each region, three bars show, in % of its noise ceiling, what the controls explain (orange), what the residual adds to them (violet: the part it shares with the J-space; orange: its unique part) and what the J-space then adds (blue: its unique part); grey marks what the previous steps already explain. Above each bar: the gain of its step (error bar: SEM over the 12 fold × participant values) and its significance (two-sided t-test, Benjamini–Hochberg correction over the 18 bars; `*` q < 0.05, `**` q < 0.01, `***` q < 0.001). The left hippocampus is faded because its noise ceiling was not significant (p = 0.07). Top, middle: the three structures on a template brain, for visualization only. Top right: the cerebellum was reanalyzed through a searchlight approach and the J-space unique gain in correlations plotted at the center of each searchlight.

*Printed bar labels. Gains as percentages of the noise ceiling. The left hippocampus is marked “ceiling n.s.” in the figure.*

| Region or network | Hemisphere | Control | Residual | Shared | Residual (unique) | J-space (unique) |
| --- | :---: | ---: | ---: | ---: | ---: | ---: |
| Thalamus | L | +3.8 | +6.1 | +4.9 | +1.2 | +1.0 |
| Thalamus | R | +4.4 | +5.5 | +3.9 | +1.6 | +0.6 |
| Hippocampus | L | +5.5 | +8.8 | +6.6 | +2.2 | +0.5 |
| Hippocampus | R | +3.3 | +6.9 | +6.0 | +0.8 | +1.7 |
| Somatomotor | L | +5.2 | +5.1 | +1.9 | +3.2 | +0.0 |
| Somatomotor | R | +4.1 | +4.3 | +2.6 | +1.6 | +0.4 |
| Limbic | L | +7.4 | +9.1 | +7.1 | +2.0 | +1.4 |
| Limbic | R | +6.3 | +8.4 | +7.3 | +1.0 | +1.8 |
| Ventral Attention | L | +11.9 | +6.5 | +2.8 | +3.6 | +0.2 |
| Ventral Attention | R | +8.1 | +8.2 | +4.8 | +3.4 | +0.3 |
| Dorsal Attention | L | +10.2 | +7.6 | +5.1 | +2.4 | +0.7 |
| Dorsal Attention | R | +11.0 | +9.5 | +8.0 | +1.5 | +2.2 |
| Frontoparietal | L | +9.1 | +8.9 | +7.0 | +1.9 | +1.4 |
| Frontoparietal | R | +7.3 | +10.0 | +7.9 | +2.1 | +1.4 |
| Default | L | +11.2 | +6.8 | +5.3 | +1.5 | +1.3 |
| Default | R | +9.5 | +8.0 | +6.7 | +1.2 | +2.0 |

### Supplementary Figure 5

A) Unique increase in correlation predicted by the residual and J-space, for the three different subjects of the Cephalonauts dataset. B) Example of cross-run fMRI and J-space (after binning and haemodynamic-kernel filtering) similarity matrices, original (top) and band-passed (bottom). The panel on the right plots the unique increase in correlation due to J-space features using original or band-passed features. C) Unique increase in correlation due to J-space features with or without regressors indicating each episode’s structure.

*Scatterplot labels.* Band-pass filtered signal (0.03–0.1 Hz), $r=0.94$ across 3,641 centres. With story-structure regressors, $r>0.999$ across 3,641 centres.

### Supplementary Figure 6

Effect of using different LLM layers. a) Unique parts of the J-space and of the residual, and their shared part, when the J-space is taken from a single layer l. The mean ± SEM is displayed as shaded curves over the 12 fold × participant values; while thin lines plot each of the three participants. The grey band indicates layers 44–48 used throughout the study and the diamonds marker computes the scores of features that average them. This analysis does not use the filtering of generic tokens. b) Pearson correlation, across the reliable centers, between the J-space unique map of each layer and the one obtained with the layers 44–48 averaged.

*Panel labels.* LLM layer (0 = embeddings). J-space unique, residual unique and shared contributions (% of the noise ceiling). Correlation of the J-space unique map (Pearson $r$ across reliable centres).

### Supplementary Figure 7

Effect of the number of J-lens vectors per word. The J-space component was rebuilt from the first K = 1 to 25 J-lens vectors selected by the gradient pursuit, with the coefficients refitted on these K vectors and the generic cut of K = 25 kept fixed; K = 0 is the model without a J-space band, in which the residual is the whole LLM activation. a) Contribution of the LLM beyond the controls and its three parts (J-space unique, residual unique, shared), in % of the noise ceiling, as a function of K. b) The LLM's contribution and the J-space unique part in J-space specific clusters and in the other clusters (see Supplementary Figure 3). c) Pearson correlation, across reliable centres, between each map at K and the J-space unique map at K = 25. d) J-space unique maps for K = 1, 3, 8 and 25.

*Panel d. Printed map labels.*

| K (J-lens vectors per word) | J-space unique (% of the ceiling) | Map r |
| ---: | ---: | ---: |
| 1 | 0.86 | 0.91 |
| 3 | 1.66 | 0.97 |
| 8 | 2.52 | 0.99 |
| 25 | 3.27 | 1.00 |

### Supplementary Figure 8

Unique increase in correlation for the J-space prediction, for all subjects in the Narratives dataset.

*Printed participant labels.*

| Subject | Listening vs reading, r |
| --- | ---: |
| sub-01 | 0.82 |
| sub-02 | 0.76 |
| sub-03 | 0.68 |
| sub-04 | 0.81 |
| sub-05 | 0.83 |
| sub-06 | 0.88 |
| sub-07 | 0.85 |
| sub-08 | 0.87 |
| sub-09 | 0.82 |
