# **Accurate Decoding of Natural Sentences from Non-Invasive Brain Recordings** 

**Mingfang (Lucy) Zhang**<sup>2</sup><sup>_,_3</sup><sup>_∗_</sup> , **Jarod Lévy**<sup>1</sup><sup>_,_7</sup><sup>_∗_</sup> , **Cedric Rommel**<sup>1</sup> , **Jérémy Rapin**<sup>1</sup> , **Corentin Bel**<sup>2</sup><sup>_,_8</sup> , **Julie Bonnaire**<sup>8</sup> , **Daniel Nieto**<sup>5</sup> , **Pierre Bourdillon**<sup>3</sup><sup>_,_6</sup><sup>_†_</sup> , **Svetlana Pinet**<sup>4</sup><sup>_,_5</sup><sup>_†_</sup> , **Stéphane d’Ascoli**<sup>1</sup><sup>_†_</sup> , **Thomas Moreau**<sup>7</sup><sup>_†_</sup> , **Jean-Rémi King**<sup>1</sup><sup>_†_</sup> 

> 1Meta AI, 2École Normale Supérieure, Université PSL, CNRS, 3Hospital Foundation Adolphe de Rothschild, 

> 4Univ. Lille, CNRS, UMR 9193-SCALab-Sciences Cognitives et Sciences Affectives, F-59000 Lille, France, 

> 5Basque Center on Cognition, Brain and Language, San Sebastian, 6Paris Cité University, 7Inria, Université Paris-Saclay, Palaiseau, France,<sup>8</sup> CNRS, INSERM, CEA, Neurospin center, Gif-sur-Yvette 

> _∗_ equal contribution, _†_ These authors jointly supervised this work 

Restoring communication for people who have lost the ability to speak or move after a brain injury is a major challenge. While intracranial implants now enable high-performing brain-computer-interfaces, non-invasive alternatives are still lagging behind. Here, we present Brain2Qwerty v2, a model that can decode the production of natural sentences solely from real-time magnetoencephalography (MEG) recordings. By collecting 22,000 sentences typed by nine subjects, each recorded for 10 hours, our model leverages character, word and sentence-level representations to achieve an average word error rate (WER) of 39%. For our best participant, the model accurately decodes half of the sentences with one word error or less. Critically, decoding accuracy log-linearly improves with data volume, suggesting that the performance gap with intracranial approaches could be partially bridged through data scaling. We show that AI enables this performance in three main ways: the substitution of hand-crafted pipelines for event detection with deep learning, the finetuning of large language models to extract semantic representations, and the deployment of AI agents to iteratively refine our decoding pipeline via automated code development. Together, these results show that non-invasive brain-to-text decoding starts to operate at a level of accuracy previously thought exclusive to surgical implants, opening a path toward safe and efficient brain-computer-interfaces. 

**Date:** June 29, 2026 **Code:** https://github.com/facebookresearch/brain2qwerty **Correspondence:** jarod@meta.com, lucy.zhang@psl.eu, jeanremi@meta.com 



## **1 Introduction** 

Invasive brain-computer interfaces (BCIs) have recently restored communication in individuals, who, after a brain lesion or disorder, have lost the ability to speak or move. Several patients suffering from anarthria, locked-in syndrome, or amyotrophic lateral sclerosis (ALS) and implanted with electrodes over the motor cortex have recently been able to produce language via attempted speech (Moses et al., 2021; Willett et al., 2023; Card et al., 2024; Wairagkar et al., 2024), handwriting (Willett et al., 2021), and typing (Pandarinath et al., 2017; Jude et al., 2026), with decoding speed and accuracy that approach those of natural speech (Jude et al., 2026). Despite these breakthroughs, the invasive nature of intracranial implants is a challenge for large-scale clinical translation. Neurosurgery implies significant medical risks and good neural recording can be challenging to maintain over long time-periods because of neuroinflammatory responses. Providing specialized surgical care to a broad patient population would also pose considerable logistic challenges. 

As an alternative, many non-invasive BCIs have been proposed over the years (Mak and Wolpaw, 2009; Abiri et al., 2019; Chevallier et al., 2024; Bodien et al., 2024). However, each of these proposal faces important challenges. The poor _signal-to-noise ratio_ of electroencephalography (EEG) has limited BCIs to complex and highly-demanding tasks, making them effectively impractical for patients (Mak and Wolpaw, 2009; Lotte 

1 



<!-- Start of picture text -->
A B Approach Compar i son<br>Typed Sentence<br>the robot moved slowly yet it was very efficient<br>Synchronous Decoding
 Asynchronous Decoding<br>Bra i n2Qwerty v2 (Lévy et al. 2025) (Ours)<br>the robot moved slowly but it was very efficient t h e ␣ r o t h e ␣ r o b o t ␣ ...<br>Keystroke onset<br>...<br>>10sec<br>Keystroke Onset  Key  Continuous  Text<br>Windows Classification Response Window Generation<br>Encoder Encoder Same Sentence<br>C D Sync E Async F G Count<br>***<br>10K EnglishBCBL 0.7<br>9 participants 0.6 0.6 0.6 SpanishBCBL(20h) 0 .65<br>0.6<br>1K 0.4 0.4 0.4<br>0.5<br>0.4 5<br>0.2 0.2 0.2<br>SpanishBCBL 0.4<br>100 19 participants<br>.39 .23 .59 .25<br>0.0 0.0 0.0<br>0 5 10 10 20 50 90 with without<br>Hours per participant SpanishBCBLEnglishBCBL SpanishBCBLEnglishBCBL Recording hours repetitions repetitions<br>3sec<br>CER CER CER CER<br>Unique sentences<br><!-- End of picture text -->

**Figure 1 Asynchronous MEG decoding is unlocked by recording scale and variety** . **A.** Experimental protocol. Left. We recorded healthy volunteers for 10 hours each using Magnetoencephalography (MEG) while they typed natural sentences they heard a few seconds prior. Right. Average MEG source reconstruction at the time of key press suggest that MEG primarily picks neural activity in the motor cortex. **B.** Approaches for brain-to-text decoding. Synchronous decoding consists in classifying the character from windows time-locked to each keystroke (e.g. Lévy et al. (2025)). Asynchronous decoding consists in decoding text from a continuous brain signal, and can thus be applied in real-time, although with some potential delays (e.g. Feghhi et al. (2025)). **C.** Quantity (hours per participant) and diversity (number of unique sentences) of our dataset (EnglishBCBL) as compared to Lévy et al. (2025) (SpanishBCBL). **D.** Character-error-rate (CER) for the synchronous encoder of Lévy et al. (2025). Each coloured dot is one subject; the bar plots the across-subject mean. **E.** Same as D for our asynchronous encoder. **F.** Scaling of the asynchronous encoder CER as a function of the amount of training data (log scale), expressed as total recording hours per subject (test set fixed across all points). The blue curve is the across-subject mean on our EnglishBCBL dataset. The orange diamond places SpanishBCBL on the same axis after training our asynchronous encoder on it. **G.** Impact of sentence-list variety on asynchronous encoder CER at matched total sentence count: 128 unique sentences _×_ 2 repetitions (SpanishBCBL protocol, orange) versus 256 unique sentences (EnglishBCBL protocol, blue). Two-sided Mann-Whitney _U_ test across the _n_ =9 subjects per condition: (***) denotes p < 0.001. Across all panels, CER is computed per sentence, then averaged within each subject, and finally averaged across subjects. 

et al., 2018). Similarly, the limited _temporal resolution_ of functional Magnetic Resonance Imaging intrinsically limits its use for communication (Owen et al., 2006; Tang et al., 2023). Magnetoencephalography (MEG) may provide a promising alternative (Baillet, 2017; Lévy et al., 2025; d’Ascoli et al., 2025; Landau et al., 2025), but still lags behind the performance of invasive recordings. In particular, Lévy et al. (2025) recently decoded typed text with a 32% character error rate (CER) by training a classifier time-locked to each key stroke. However, this approach faces three main challenges. First, it requires knowing the timing of individual keystrokes, and hence limits real-time usage. Second, keystroke classification does not guarantee effective sentence reconstruction, as misclassified characters lead to incomprehensible output. Third, this study is based on a relatively small amount of data: while invasive BCIs typically make use of thousands of sentences produced over 10-40 hours (Card et al., 2024; Willett et al., 2023), Lévy et al. (2025) only had participants recorded for 1 hour each. 

To address these three challenges, we introduce Brain2Qwerty v2, a deep learning framework designed to decode a 22,000-sentence corpus from non-invasive magnetoencephalographic (MEG) recordings. We trained 

2 

the model on a delayed-typing task performed by nine healthy volunteers across 90 total recording sessions. In each trial, participants listened to a sentence via headphones, waited through a forced delay, and then typed the corresponding text. Our decoding study focuses on the neural activity during the language production phase. This new dataset presents 10 times more data per subject than Lévy et al. (2025) and spans a much larger diversity of sentences (Figure 1C). Building on this dataset, our approach leverages AI in three main ways: First, we resolve the real-time challenge with a Connectionist Temporal Classification (CTC) objective (Graves et al., 2006). Second, we design the model to generate meaningful sentences by fine-tuning a Large Language Model (LLM). Third, we employ ‘auto-research’ AI agents (Zhao et al., 2025; Starace et al., 2025) to autonomously write the code that optimizes our decoding pipeline. 

## **2 Results** 

### **2.1 Decoding individual keystrokes** 

_Source reconstruction confirms expected networks activation during typing._ To inspect subjects’ brain activity, we first perform a source reconstruction analysis at keystroke onset. The results reveal a bilateral activation of the primary motor cortex (M1) and supplementary motor area (SMA). Notably, the activation is more spatially extended in the right hemisphere (Figure 1A), a pattern consistent with the contralateral organization of M1 in a right-handed cohort and with the established role of SMA in bimanual motor coordination (Swinnen and Wenderoth, 2004). Additional residual activity surrounding keystrokes can be detected in the left dorso-lateral and infero-frontal gyri and temporo-parietal junction (Figure S1), consistent with the language network (Ojemann, 1991; Fedorenko et al., 2024). 

_Increased dataset size unlocks competitive asynchronous decoding._ Decoding keystrokes is a good starting point for decoding typed sentences. To remove the constraint of needing keystroke timings in the synchronous approach in prior work (Lévy et al., 2025), here, we implement _asynchronous_ decoding, which outputs a sequence of predictions from a continuous window of response (Figure 1B). To this end, we adopt the Connectionist Temporal Classification (CTC) objective (Graves et al., 2006), which learns to align variablelength MEG recordings to keystroke sequences without requiring onset timing of each keystroke. Such asynchronous decoding with CTC, however, is a substantially harder problem. Therefore, we first ask whether the scale and diversity of our new typing MEG dataset are sufficient to close the gap with synchronous performance, bringing us closer to decoding full sentences without needing keystroke timings. 

To quantify the benefit of data scale, we compare the CER on the predictions of the synchronous encoder (Encoder Sync) used in Lévy et al. (2025) and the asynchronous encoder (Encoder Async) used in this work on both the low-data SpanishBCBL dataset (Lévy et al., 2025) and our new, larger, EnglishBCBL dataset (Figure 1D, E). Both encoders comprise a BrainModule (Défossez et al., 2023), followed by a Transformer for grouping learned keystroke representations (Encoder Sync) or a Conformer (Gulati et al., 2020) operating over full time-frame representations (Encoder Async). With Encoder Sync, scaling from SpanishBCBL to EnglishBCBL substantially improved synchronous decoding performance (CER: 0 _._ 39 _±_ 0 _._ 02 →0 _._ 23 _±_ 0 _._ 03). Critically, the benefit of scale was even more pronounced for the Encoder Async (CER: 0 _._ 59 _±_ 0 _._ 02→0 _._ 25 _±_ 0 _._ 03), which nearly matched synchronous performance on EnglishBCBL. Although Encoder Sync outperformed Encoder Async on the low-data SpanishBCBL dataset, this gap collapsed to just 2% on EnglishBCBL. Overall, these results confirm that the scale of the dataset is a decisive factor enabling asynchronous decoding to approach the performance ceiling set by synchronous methods. 

_Asynchronous performance scales log-linearly with data quantity._ Next, we examine how the performance of the asynchronous encoder scales with training data. We retrain a series of the Encoder Async models on progressively larger subsets of the EnglishBCBL dataset (Figure 1F). CER decreases consistently with recording hours and shows no sign of saturation at the current data ceiling of approximately 90 hours pooled across participants. The scaling follows a clear log-linear trend (Pearson _r_ = _−_ 0 _._ 99, _p_ = 1 _._ 1 _×_ 10<sup>_−_3</sup> , _R_<sup>2</sup> = 0 _._ 98 between log10(hours) and the across-subject mean CER over the 5 training-fraction conditions; slope = _−_ 0 _._ 39 CER per decade), suggesting that further performance gains are achievable with additional data collection. 

3 

_Sentence diversity independently improves decoding performance._ Interestingly, on the SpanishBCBL dataset Encoder Async’s CER is 0 _._ 59 _±_ 0 _._ 02 (Figure 1F), significantly higher than training on a similar amount of data from our EnglishBCBL dataset (0 _._ 52 _±_ 0 _._ 02 _, p <_ 0 _._ 05). Could this performance gap be due to the difference in language variety across the two datasets? In the SpanishBCBL dataset, each unique sentence was repeated twice by each participant, while in the EnglishBCBL dataset, each unique sentence was only typed once by each participant. In addition, the SpanishBCBL dataset had a small variety of part-of-speech and syntactic structures. To isolate the effect of language variety from quantity, we constructed two controlled datasets matched for total sentence count and number of subjects ( _n_ = 9), but differing in the number of unique sentences: one drawn from SpanishBCBL (128 unique sentences × 2 repetitions per participant) and one from EnglishBCBL (256 unique sentences, each typed once). Encoders trained on non-repeated sentences achieved significantly lower CER than those trained on repeated sentences (CER: 0 _._ 45 _±_ 0 _._ 03 vs. 0 _._ 65 _±_ 0 _._ 01; _p <_ 0 _._ 001; Figure 1G), demonstrating that sentence diversity constitutes an independent axis of data quality, distinct from total sample volume. Together, these findings show that both the quantity and the variety of training sentences are critical determinants of encoder performance in non-invasive brain-to-text decoding, even without any language models. 

### **2.2 Decoding natural sentences from MEG with Brain2Qwerty v2** 

_Brain2Qwerty v2 leverages a multi-level architecture to extract semantic representations._ Approaches using keystroke decoding focus on extracting signal representations that capture information at the character level. While this step is critical for decoding the typed text, it does not leverage the statistical regularity of natural language, such as that encoded in Large Language Models (LLMs). The above asynchronous keystroke decoder is neither designed to (1) extract semantic representations nor to (2) efficiently leverage the statistical regularities of natural language. 

To utilize higher-level semantic information in the neural recordings and the power of LLMs, we developed a three-level architecture (Figure 2) designed to jointly extract character, word, and sentence-level information: 

- The Encoder Async, hereafter referred to as Encoder, is trained with a CTC objective (Graves et al., 2006) to output a sequence of keystroke predictions. 

- The Aligner connects the neural data to words. By using a contrastive learning method (SigLIP loss; Zhai et al. 2023; d’Ascoli et al. 2025), it trains the model to directly align the processed brain signals with their correct word representations. 

- The LLM part finetunes an LLM with Low Rank Adapters (LoRA; Hu et al. 2021) and a cross-entropy loss to autoregressively generate the target sentence when prompted with both the CTC keystroke predictions and the neuro tokens. 

A fundamental challenge in this is how to bridge the gap between continuous MEG embeddings from the Encoder to the word-level tokens expected by LLMs. To address this we design a CTC tokenizer which chunks continuous MEG embeddings based on where the ‘space’ key is in the keystroke predictions. Embeddings between space predictions are designated as MEG word-chunk, which is then averaged and mapped into the LLM’s word-embedding space by a small MLP. We train the MLP with a word-level contrastive loss and dynamic time warping (DTW), which pairs each projected MEG token with the closest target word during training (Sakoe and Chiba, 1978). 

With this three part pipeline and a tokenizer that creates discrete word-like tokens from continuous MEG embeddings, our Brain2Qwerty v2 pipeline can utilize both the keystroke-, word- and contextual-representations to decode the sentence. We train our pipeline on the EnglishBCBL dataset. 

_Brain2Qwerty v2 outperforms baselines in word-level and semantic precision._ We compare Brain2Qwerty v2 against two baseline approaches: (1) the Encoder alone without any language model correction, where the most likely keystroke class at each time step is selected from the CTC output logits, and (2) the Encoder + N-gram approach from Brain2Qwerty v1, in which the Encoder output is corrected by a N-gram language model (Lévy et al., 2025). We evaluate all approaches on three complementary metrics: 1) Character Error Rate (CER), measuring character-level decoding accuracy, 2) Word Error Rate (WER), measuring word-level 

4 



##### **Figure 2 Brain2Qwerty v2 architecture** . 

Our pipeline is solely input with the continuous MEG recording corresponding to an entire typed sentence and outputs the decoded sentence thanks to three jointly-optimized modules. First, the Encoder is trained with a CTC loss (Graves et al., 2006) to extract character-level representations from brain activity, and outputs both MEG Embeddings and a sequence of characters. Second, the Aligner learns, with a SigLIP loss (Zhai et al., 2023), to group and align the MEG embeddings with the true Word Embeddings. Finally, a Large Language Model (LLM) is input with both the MEG tokens and the Encoder’s text to generate the correct sentence autoregressively and with LoRA finetuning (Hu et al., 2021). 

precision, and 3) Semantic Error Rate (SemER), quantifying semantic proximity between decoded and target sentences (Figure 3A-C). 

Brain2Qwerty v2 substantially outperforms both baselines on the WER and SemER metrics that are most relevant to successful communication. On WER, Brain2Qwerty v2 achieves a score of 0 _._ 39 _±_ 0 _._ 04, significantly lower compared to 0 _._ 55 _±_ 0 _._ 04 for the Encoder alone ( _p <_ 0 _._ 005) and 0 _._ 43 _±_ 0 _._ 04 for the Encoder + N-gram baseline ( _p <_ 0 _._ 005) (Figure 3B). On SemER, Brain2Qwerty v2 scores 0 _._ 059 _±_ 0 _._ 005, outperforming both the Encoder alone (0 _._ 096 _±_ 0 _._ 003 _, p <_ 0 _._ 005) and the Encoder + N-gram baseline (0 _._ 085 _±_ 0 _._ 004 _, p <_ 0 _._ 005) (Figure 3C). These results reflect the LLM’s capacity to recover globally coherent sentence structure from noisy neural inputs, as illustrated clearly in the cross-model example comparisons from the median subject (Figure 3F). For sentences where the Encoder and N-gram outputs are fragmented and lexically incoherent, Brain2Qwerty v2 recovers the correct sentence or a semantically close approximation (Figure 3F). Compared to the 0.92-0.94 WER on decoded perceived speech from fMRI by Tang et al. (2023), our Brain2Qwerty v2 performance marks a significant improvement in decoding exact words from non-invasive neural recordings. More examples are displayed in Figure S3. 

Brain2Qwerty v2 does, however, incur higher CER (0 _._ 31 _±_ 0 _._ 03) than both the Encoder alone ( 0 _._ 28 _±_ 0 _._ 03 _, p <_ 0 _._ 005) and the N-gram baseline (0 _._ 26 _±_ 0 _._ 03 _, p <_ 0 _._ 005) (Figure 3A). This is a consequence of autoregressive decoding using LLMs, which are trained to produce fluent sentences even when the encoder output and the MEG token signal quality are not sufficient for successful decoding, resulting in incorrect sentences that diverge substantially from the target at the character level. This failure mode of Brain2Qwerty v2 is qualitatively distinct from the local errors produced by the N-gram model. While Brain2Qwerty v2 produces either perfect or near-perfect decoding for the best subject, the worst subject’s output can be a coherent but entirely different sentence (e.g., _had she not fallen down the stairs_ for the target _cars are not allowed on this road_ ), incurring a large CER penalty with no corresponding gain in word or semantic accuracy. In contrast, the N-gram model consistently corrects local character sequences, leading to a lower CER, but fails to produce lexically correct sentences (Figure 3F). Ultimately, because successful communication relies on meaning rather than strict character matching, Brain2Qwerty v2’s robust improvements on WER and SemER establish its capacity to decode intelligible, meaning-driven sentences from non-invasive recordings. 

_Brain2Qwerty v2 adapts a LLM to read MEG tokens._ To establish that the LLM in Brain2Qwerty v2 is reading the neural signal rather than refining the encoder’s CTC predictions only with its language priors, we train an ablated version of Brain2Qwerty v2 in which the LLM receives only the Encoder CTC output and no MEG tokens, and compare its performance against the full model and both baselines across all three 

5 



<!-- Start of picture text -->
A Character Error Rate B Word Error Rate C Semantic Error Rate D<br>** ** **<br>** ** ** ** ** ** 12<br>10<br>0.55 0.8 0.12<br>8<br>6<br>0.35 0.5 0.08<br>4<br>2<br>0.15 0.2 0.04 0<br>Encoder Encoder + N-gram Brain2Qwerty v2 Sentences (sorted)<br>E WER F WER<br>Target the music is not too loud Target was the fish that you caught in the lake big<br>Best THE MUSIC IS NOT TOO LOUD 0.00 Brain2Qwerty v2 WAS THE FISH THAT YOU CAUGHT IN THE LAKE BIG 0.00<br>Median THE MUSIC IN IT WAS TOO LOUD 0.50 Encoder + N-gram WAS THE DISH THAT YOU NIGHTY IN THE LP BUT 0.40<br>Worst MY HOMEWORK IS DUE TOMORROW [­] 0.83 Encoder WAS THE DISU THAT YOU SNIGTY IN THE LOPD BOUT 0.40<br>Target my friend does not have children Target did the teachers not explain it well or clearly<br>Best MY FRIEND DOES NOT HAVE CHILDREN 0.00 Brain2Qwerty v2 DID THE TEACHERS NOT EXPLAIN IT WELL OR CLEARLY 0.00<br>Median MY FRIENDS DOES NOT HAVE CHILDREN 0.17 Encoder + N-gram DID THE TRACHE NOT RANGING IT WELL OR CLEARLY 0.22<br>Worst MY FRIENDS DO NOT HAVE DOGS 0.50 Encoder DID THE TRACHES NOT RAINDING IT WELL OR CLEARLY EDE 0.33<br>Target cars are not allowed on this road Target this fish will not survive in cold water<br>Best CARS ARE NOT ALLOWED IN THIS ROAD 0.14 Brain2Qwerty v2 THE FISH WILL NOT SURVIVE IN COLD WATER 0.12<br>Median CARS ARE NOT ALLOWED IN THIS ROAD 0.14 Encoder + N-gram THE FOR WILL NOT SURVIVE IN COME WATER 0.38<br>Worst HAD SHE NOT FALLEN DOWN THE STAIRS 0.86 Encoder THE FONY WILL NOT SURVIVE IN COLE WATER OE 0.50<br>Word edits<br><!-- End of picture text -->

##### **Figure 3 Brain2Qwerty v2 enables word- and meaning-level decoding from MEG.** 

**A–C.** Per-subject Character ( **A** ), Word ( **B** ), and Semantic ( **C** ) Error Rate for three decoders: Encoder – MEG encoder greedy CTC predictions; Encoder + N-gram – encoder predictions decoded with a 6-gram character language model; Brain2Qwerty v2 – full pipeline conditioned on both CTC text and MEG-derived word embeddings. Each dot is one subject; the black bar is the cross-subject mean, printed above each column. **D.** Per-sentence word-edit count for the Best, Median, and Worst Subject, sorted ascending; colour-matched dashed lines mark each subject’s perfect-decoded boundary (WER = 0, annotated as “% perfect”). **E.** Decoded sentences from Brain2Qwerty v2 for the Best, Median, and Worst Subjects on three example targets. **F.** Decoded sentences from the three decoders (Brain2Qwerty v2, Encoder + N-gram, Encoder) on three example targets from the median subject (S01). In **A** – **B** , ground-truth sentences are shown next to “Target”; word substitutions and insertions are highlighted in red and deletions are denoted by [-]. Statistical tests in **B** – **D** : two-sided paired Wilcoxon signed-rank across _n_ = 9 subjects. Brackets show three adjacent decoder comparisons (lower level) plus the outer Encoder vs. Brain2Qwerty v2 comparison (upper level). Significance levels: _∗ p <_ 0 _._ 05, _∗∗ p <_ 0 _._ 01, _∗∗∗ p <_ 0 _._ 001. All annotated comparisons reach _p_ = 0 _._ 0039 ( _∗∗_ ), the minimum achievable for _n_ = 9 paired observations. 

metrics (Fig. S4). Removing the MEG tokens degrades every metric (CER 0 _._ 38 _±_ 0 _._ 03, WER 0 _._ 49 _±_ 0 _._ 04, SemER 0 _._ 067 _±_ 0 _._ 004; paired Wilcoxon _p ≈_ 0 _._ 004 on all three), showing that the LLM is actively integrating the MEG-derived word embeddings into its predictions rather than treating them as a redundant copy of the CTC sequence. The two input streams thus play complementary roles—the CTC text anchors the LLM to a plausible linguistic prior, while the MEG tokens carry the residual neural information needed to push the decoding past that prior—and the full Brain2Qwerty v2 performance is reached only when both are provided. These results establish that Brain2Qwerty v2 is effectively a fine-tuned LLM that has learned to rely on brain activity to improve its predictions, and that this adaptation is obtained from as few as _∼_ 2 _,_ 700 unique training sentences ( _∼_ 90 h of MEG), a corpus that is orders of magnitude smaller than what is typically used to fine-tune a language model. 

6 



<!-- Start of picture text -->
A B C<br>**<br>the traffic in this city is not getting better<br>0.8 ** 1000 86%<br>** ±1 word #1 the traffic on this city is not getting better<br>#2 a travel in nay cities isc nicht eating besser<br>0.6<br>#3 in traveling ons questo cidade in nota obtaining mejor<br>0 .49 500<br>0 .46 #4 and traf and cette citta isin khong get melhor<br>0.4 0.39<br>#5 an traff a questa cityname isis notnull bringing best<br>0.2 0 = Ground Truth Sentence = Word Retrieved by the Aligner<br>4 0 4<br>Predicted   True<br>word count<br>D E All subjects (r=2) Model soup (r=128)<br>0.52 * *<br>All subjects * ** **<br>0.50 Per-subject (avg) ** **<br>0.48 Model soup 0.45<br>0.46<br>0.40<br>0.44<br>0.43 0.35<br>0.42<br>0.40 0.43 0.43 0.42 0.41 0.42 0.40 0.41 0.39<br>0.30<br>1 4 16 64 256 Qwen3 Qwen3 Qwen3 Qwen3-4B<br>LoRA rank 0.6B 1.7B 4B All modules<br>TokenizerPatch SentenceAlignmentTokenizerCTC<br>WER<br># sentences<br>WER WER<br><!-- End of picture text -->

**Figure 4 CTC Tokenizer and tuned LLM adaptation cut WER by 20% over baseline alignments. A.** Per-subject word error rate for three contrastive token alignment strategies: Patch Tokenizer (fixed number of patches), Sentence Alignment (one embedding per sentence), CTC Tokenizer (CTC-segmented embeddings based on the predicted space token). **B.** Word-count calibration of the CTC Tokenizer. **C.** Example of word-level token retrieval using the CTC Tokenizer strategy. Each column lists the top-5 tokens corresponding to different words of the Qwen3-0.6B vocabulary ranked by cosine similarity to the brain-derived word embedding. A green cell marks the rank at which the ground-truth word is retrieved. **D.** LoRA rank sweep for Qwen3-0.6B (attention-only targets, _α_ = 2 _r_ ). Three training strategies are compared across LoRA ranks: All Subjects (single adapter for all subjects), Per-subject (independent adapters per subject), and Model Soup (uniform average of the per-subject model weights). Shaded bands show SEM across the 9 subjects, computed by subtracting each subject’s mean across conditions before taking the standard deviation so that they reflect within-subject variability only. **E.** LLM backbone scaling and LoRA target-module ablation. Each group shows two bars: All Subjects at _r_ = 2 (orange) and Model Soup at _r_ = 128 (green). The first three groups use attention-only LoRA with increasing backbone size (Qwen3-0.6B, 1.7B, 4B); the fourth uses Qwen3-4B with LoRA extended to all seven linear projections. Error bars use the same SEM definition than in D. All metrics are sentence-level WER, averaged per subject and then across the 9 subjects. Brackets report paired two-sided Wilcoxon signed-rank tests (<sup>_∗_</sup> _p <_ 0 _._ 05,<sup>_∗∗_</sup> _p <_ 0 _._ 01,<sup>_∗∗∗_</sup> _p <_ 0 _._ 001); non-significant comparisons are unlabelled. 

_Brain2Qwerty v2 produces word-perfect sentences for a meaningful share of trials._ For our best subject, 28% of test sentences are perfectly decoded (zero word edits) and 47% are decoded within at most one word edit (Fig. 3D). The fraction of perfect decodings drops to 15% for the median subject and 4% for the worst subject, but the typical error mode remains a single substituted or missing word rather than a collapse to an unrelated sentence. Representative decodings (Fig. 3E) confirm this: even when individual words are mis-predicted, the meaning of the sentence is largely preserved on the best and median subjects, and the output remains a fluent, well-formed English sentence. 

### **2.3 From MEG to LLM: align by word, adapt by subject** 

_CTC tokenizer enables better alignment to the LLM semantic space._ Our CTC tokenizer utilizes space keys to segment continuous MEG embeddings into word-like tokens. Because spaces are frequent (19% of characters) and robustly predicted, this segmentation is accurate — the predicted word count of 86% of sentences fall within _±_ 1 word of the ground truth (Fig. 4B). We compare this to two alternatives: sentence-level 

7 



<!-- Start of picture text -->
A B<br>Default ***<br>0.48 Optuna ***<br>AutoResearch 1 0.8 *** *** ***<br>AutoResearch 2<br>0.44<br>AutoResearch 3<br>0.6<br>0.40 +label smoothing<br>+beam search 0.4<br>+modality dropout<br>0.36<br>0.2<br>0 100 200 300 400<br>Experiment #<br>DefaultAutoResearch 2OptunaAutoResearch 3AutoResearch 1<br>WER on Subject 01 WER on All Subjects<br><!-- End of picture text -->

**Figure 5 Autonomous AI coding agents discover configurations that outperform classical optimization. A.** Running-best validation WER on Subject S01 over successive experiments. Each dot represents one training run; colored step functions track the cumulative best WER for each method. The dashed grey line indicates the default configuration with only 4 parameters: learning rate, batch size, weight decay and rank with reasonable values. Optuna search is denoted with purple (dash-dotted). It searches within the 4-parameters space. Three independent AutoResearch agents are in blue, orange and green. **B.** Test WER evaluated on all 9 subjects for each method’s final configuration. Each dot represents one subject’s mean WER; colored horizontal lines indicate the cross-subject mean. Methods are ordered by decreasing (worse) WER from left to right. Significance brackets show paired Wilcoxon signed-rank tests between Optuna and each AutoResearch agent (<sup>_∗∗∗_</sup> _p <_ 0 _._ 001). 

alignment (one embedding per sentence, as in (Zhang et al., 2026)) and patch tokenization (a fixed number of equally-spaced chunks per sentence, inspired by vision transformers (Dosovitskiy et al., 2021)). Our CTC tokenizer reaches WER = 0.39 _±_ 0.04, significantly better than sentence alignment (0.46, _±_ 0.04) and patch tokenization (0.49, _±_ 0.05) ( _p <_ 0 _._ 005; Fig. 4A). Single-word retrieval confirms the mapping: 8 of 9 words in a typical sentence are recovered at rank 1 (Fig. 4C). The CTC tokenizer outperforms alternatives, providing a generic technique for any CTC-based pipeline. 

_Treating each subject as a separate task lets LoRA scale without overfitting._ LoRA adapters fine-tune a large pretrained LLM by training only a small low-rank correction at each layer, controlled by one hyper-parameter — the rank _r_ . Larger _r_ adds more trainable parameters and more expressivity, but also more risk of overfitting — a real concern with our small dataset of _∼_ 2.7K unique sentences. We test three training strategies across _r ∈{_ 1 _, . . . ,_ 256 _}_ (Fig. 4D). _Joint LoRA_ pools all nine subjects and trains a single adapter on the combined data. _Per-subject LoRA_ trains nine separate adapters, one per subject. _Model Soup_ (Wortsman et al., 2022) also trains per-subject adapters but then averages their weights uniformly into a single adapter that is applied to every subject. The intuition is that each subject’s MEG signature is a different “task” (Wei et al., 2025): per-subject adapters specialize on matched neural data, and uniform weight averaging yields a single model that generalizes across subjects without ever training one heavy joint model. The three strategies trace a clear pattern. Joint LoRA wins at small ranks ( _r_ = 2, WER = 0.43); above that, the single adapter has enough capacity to memorize the limited sentence pool and WER worsens. Per-subject LoRA and Model Soup see _∼_ 10 _×_ less data each but never reach this overfitting regime: WER decreases smoothly with _r_ , and Model Soup wins at _r_ = 128 (WER = 0.43). Model Soup also trains faster than the joint baseline, even at higher rank, as fitting nine small adapters is more efficient than training a single large pooled adapter. We ran additional comparisons between the two best configurations with larger LLMs and broader adapter targets (Fig. 4E). Model Soup keeps improving at every step — 0.6B _→_ 1.7B ( _p_ = 0 _._ 020), 1.7B _→_ 4B ( _p <_ 0 _._ 01), attention-only _→_ all modules (where LoRA is applied) ( _p <_ 0 _._ 01) — while joint training plateaus near WER = 0.41. Model Soup is therefore the strategy that scales the best with LLM size. It gives a reusable recipe for plugging an LLM into a brain-to-text pipeline: each subject is treated as a distinct task, a separate low-rank adapter is trained per subject, and the resulting adapters are averaged in weight space. 

8 

### **2.4 Auto Research** 

_Approach._ We next investigate whether AI could not only be used for feature extraction (Encoder) and language modeling (LLM) but also for code development. For this, we employ an ‘Auto Research’ inspired from Karpathy<sup>1</sup> . Specifically, we task three independent agents (Cursor<sup>2</sup> from Claude Opus 4.6 (Anthropic, 2026)) to minimize the validation Word Error Rate (WER) on a single subject, starting from a deliberately stripped-down configuration, where only four hyperparameters were explicitly specified: learning rate, weight decay, LoRA rank, and batch size, and let the agent iteratively change the codebase and grid search to explore new ideas. For comparison, we ran Optuna (Akiba et al., 2019) using Tree-structured Parzen Estimation (TPE) over the same four exposed parameters with an identical compute budget. The complete protocol is detailed in the Methods section. 

_Auto Research successfully improves our decoding pipeline._ The default configuration yielded a validation WER of 0.45 on Subject S01. As shown in Fig. 5A, Optuna quickly plateaued at a WER of 0.41 (8.6% relative improvement), with subsequent TPE-guided trials unable to push the 4-parameter optimum further. In contrast, all three Auto Research agents continuously improved throughout their 10-round loops, achieving final validation WERs of 0.38, 0.36, and 0.37 (relative improvements of 16.1%, 19.8%, and 17.7%, respectively). These gains materialized because the agents autonomously coded and tested parameters that Optuna, by construction, cannot access. To assess whether these improvements overfitted to Subject S01, we trained each best configuration on all subjects (Fig. 5B). Optuna’s single-subject gain vanished during cross-subject evaluation (test WER = 0.493, _p_ = 0 _._ 88 vs. default configuration). Conversely, all three Auto Research configurations maintained significant improvements over both the baseline and Optuna (all _p <_ 10<sup>_−_6</sup> ), achieving test WERs of 0.42 (-16.0%), 0.45 (-10.0%), and 0.43 (-12.7%). This demonstrates that the innovations discovered by the agents are genuinely beneficial across the broader population, rather than artifacts of single-subject tuning. All three agents independently converged on overlapping core strategies with Agent 1 producing the best overall configuration. Across the three agents, the most impactful changes implemented are: 

- Label smoothing: Discovered by all three agents in rounds 1–2, providing the largest single-round WER reduction (-0.04 for Agent 1). 

- Modality dropout: Dropping CTC tokens during training forced the LLM to rely more on neural word embeddings rather than noisy CTC predictions, consistently yielding large gains in rounds 5–9. 

- Beam search decoding of LLM output: Enabled multi-hypothesis decoding at test time, discovered in rounds 2–3. 

- Contrastive alignment loss on the sentence level: Activated an auxiliary CLIP-style loss between neural and text sentence-level embeddings during LLM fine-tuning to complement the word-level alignment, discovered in rounds 7–8. 

- Minimal prompts: Reduced the instruction prompt to its strict minimum (CTC:, MEG:, Output:) rather than using verbose task descriptions. 

These techniques were all considered during the development of Brain2Qwerty v2, with the final configuration selected by the research team. 

_Auto Research failed on open-ended optimization._ These results are, however, obtained within a deliberately constrained search space: the model architecture, data pipeline, loss formulation, and allowable runtime are fixed by the researcher, and only a limited set of training-time hyperparameters is exposed to the agents. When the same agents are instead given an open-ended objective: starting from the Brain2Qwerty v1 codebase and tasked with matching the performance of our final v2 pipeline on the EnglishBCBL dataset, they consistently fail: large, entangled code modifications caused the majority of subsequent SLURM jobs to crash before producing valid metrics, and on the rare occasions when a single launch does succeed, the agents tend to idle rather than iterate. 

> 1https://github.com/karpathy/autoresearch 

> 2https://cursor.com/ 

9 

## **3 Discussion** 

_Summary._ Brain2Qwerty v2 can accurately decode sentences solely from continuous non-invasive brain recordings by jointly training three deep learning modules, focusing on decoding character, word, and sentencelevel representations, respectively. This model achieves WER of 39% on average across subjects, and 22% WER for our best subject. This is a twofold improvement over the previous state-of-the art (52% for the best subject in Brain2Qwerty v1 (Lévy et al., 2025)) significantly narrowing the gap with invasive brain-to-text decoders (Willett et al., 2021; Metzger et al., 2023). 

_Semantic decoding._ To our knowledge, Brain2Qwerty v2 is the first architecture that jointly trains the decoding of characters, words, and sentences. Most interestingly, semantic representations seem to be effectively leveraged by our model: the prompt ablation analyses indeed show that removing the ‘MEG tokens’ from the LLM input degrades WER by 16%. This finding is consistent with growing evidence that brain signals can be used to recover semantic information (Mitchell et al., 2008; Huth et al., 2016; Broderick et al., 2022; Tang et al., 2023; Défossez et al., 2023; d’Ascoli et al., 2025; Landau et al., 2025). In particular, Défossez et al. (2023) demonstrated with contrastive alignment that perceived speech representations can be decoded from MEG signals, a result further extended to word embedding during reading and listening (d’Ascoli et al., 2025) and to language production tasks performed with intracranial and scalp EEG (Goldstein et al., 2023; Li et al., 2026). However, two elements should be stressed. First, Brain2Qwerty v2 per sentence decoding performance correlates significantly with the character-level representations (Figure S5A, B), indicating that the model remains grounded in character-level signal even when semantic representations are available. Second, there appears to be a trade-off between semantic and character-level decoding: Brain2Qwerty v2 does outperform an alternative model correcting decoded characters with an N-gram model on word-level and semantic metrics but it worsens CER. Similarly, when the encoder output is heavily corrupted, the LLM generates fluent but incorrect sentences (Figure S3). Depending on the condition (typing a password _vs_ responding to a dialogue), the decoding objective may need to be adjusted to best serve the patient’s needs. 

_Auto Research._ The integration of autonomous AI agents into the Brain2Qwerty v2 development cycle marks a shift in the optimization of neural decoding pipelines. Motivated by the limitations of traditional Bayesian methods (Akiba et al., 2019) – which are restricted to predefined sets of parameters – we here tasked AI agents to iteratively change our code base to invent novel, better architectures. This led to a substantial improvement of WER, and revealed the utility of sophisticated strategies, such as modality dropout and short prompts, which turned out to robustly generalize across all subjects (Figure 5). Nevertheless, ‘Auto Research’ is not (yet) replacing human researchers: Indeed, when tasked to autonomously find a good asynchronous model to decode brain activity, given Brain2Qwerty v1’s baseline, the AI agents completely failed. These results suggest that while AI agents may serve as a powerful force multiplier, human research remains, for now, a critical part of the scientific process. 

_Inter-individual variability._ Several limitations must be addressed before adapting this to the clinics. First, large inter-subject variability persists (N-gram CER: 17.1%–41.0%). Given that the final model performance is highly correlated with upstream encoder quality (Figure S5A, B), improving the encoder through cross-subject transfer or self-supervised pretraining is therefore a priority. Second, our study is conducted with healthy volunteers, effectively typing on a keyboard. It thus remains critical to demonstrate that this approach can be reliably adapted to patients, for whom the actual key presses will be missing, not just during inference, but also during training and/or finetuning. 

_Real-time latency._ Currently, Brain2Qwerty v2 is not based on a causal architecture, and thus works with an entire sentence. This design choice implies that the real-time latency of this model is necessarily slow, and would not allow users to see the word they type before the end of the sentence. However, results in EMG have shown promising results in using a causal Conformer with low-latency to decode handwriting (Sivakumar et al., 2024). A future step could be to investigate how to implement our model in a fully real-time low latency setting. 

10 

_Scaling laws._ While Brain2Qwerty v2 narrows the gap with intracortical systems, a substantial performance difference remains. State-of-the-art invasive BCIs achieve below 2% WER for typing (Jude et al., 2026) and below 6% CER for handwriting (Willett et al., 2021). Still, our scaling curves show no sign of plateauing at 90 hours of aggregated data (Fig 1F), suggesting that data collection may be a simple lever for further improvement. Future validation of this scaling law is critical; if extended training on non-invasive MEG data can eventually obviate the need for neurosurgery, it would represent a transformative shift in patient care. 

_A path towards non-invasive BCI._ This approach, based on a 306-sensor cryogenic MEG sensors, remains currently challenging to adapt to a clinical setup. We remain optimistic, however: first our analyses show a remarkably robust decoding with 25% and 50% of the MEG sensors (Table 2). It will thus be important to later investigate whether an optimized selection of sensors could maintain a high performance, while minimizing hardware constraints. Second, the MEG community continues to improve the development of optically-pumped MEG sensors (Boto et al., 2018; Schofield et al., 2022). These wearable devices work at room temperature and thus provide an important research avenue to transform the present laboratory proof-of-concept into a safe communication device for the clinics. Ultimately, we hope these results will prompt a broader reconsideration of non-invasive BCI to offer a safe and scalable alternative to neural prostheses for restoring communication in individuals with speech or motor impairments. 

## **4 Methods** 

### **4.1 Experimental Protocol** 

_Participants_ A group of 9 healthy adult volunteers participated in the study at the Basque Center on Cognition, Brain and Language (BCBL) in Spain. The cohort consisted of 50% men and 50% women, with a mean age of 34.6 years (range 23-56). All participants were right-handed and proficient typists able to type without looking at their hands. Only individuals whose typing accuracy met or exceeded 80% were included. All participants were native English speakers with no self-reported history of neurological or psychiatric conditions. Brain activity was captured using MEG, with 10 recording sessions, each lasting for approximately 1 hour. All participants provided written informed consent and received 12 euros per hour as compensation (plus extra 200 euros upon completion). The study received approval from the local ethics committee. Prior to analysis, all records were de-identified and anonymized such that no personally identifiable information was accessible. 

_Neuroimaging Devices_ This dataset has been collected with a Megin system with 306 channels (102 magnetometers and 204 planar gradiometers). We record at a sampling rate of 1kHz, with an online high-pass filter set at 0.1Hz and a low-pass filter at 330Hz. As in Lévy et al. (2025), we used a custom MR-compatible QWERTY keyboard from HybridMojo (LLC) with modified non-ferromagnetic springs. 

At the end of one of the sessions, each subject underwent an anatomical MRI scan for 15 minutes, if they were not already available in the database of the Basque Center on Cognition Brain and Language (BCBL). For this, we used a 3-T SIEMENS Prisma-fit scanner (Siemens Medical Solutions), with a 64-channel head coil. High-resolution T1-weighted anatomical images were obtained with the following acquisition parameters: TR = 2530 ms, TE = 2.36 ms, flip angle = 7°, Field of view = 256 mm, voxel resolution = 1 mm3; 176 slices. 

_Task_ Participants were seated facing a projected screen (100 cm from their eyes), with the keyboard positioned on a stable platform. The MEG sensors were kept at a fixed distance of 70 cm from the keyboard, allowing participants to type in a natural and comfortable posture. Each trial followed a three-phase structure: listening, wait for cue, type. First, a sentence audio was played through MEG-compatible headphones worn by the participants. Second, a fixation cross was shown on screen for 1.5 seconds. Finally, the offset of the fixation cross marked the beginning of the typing phase, during which no letters were displayed on screen. Participants were instructed to type the sentences they heard as accurately as possible without using backspace while fixated on the rotating black square in the center of the screen. To avoid eye movements being driven by linguistic content — as is typically the case in standard left-to-right reading — minimal visual feedback was provided in the form of a small square at the center of the screen that rotated clockwise by 10 degrees with 

11 

each keystroke. Each recording session comprised 16 blocks of 16 sentences each. The first 4 sentences of every session served as practice trials and were distinct from the 2560 unique sentences used in the protocol. During the first two practice sentences, participants received full visual feedback while typing, while the remaining two were used to familiarize them with the minimal feedback condition. 

_Sentences_ Each session consisted of 256 sentences, and each participant participated in 10 sessions in total. The stimuli were drawn from an initial pool of 20,000 simple English sentences generated using the Llama 4 model (Meta AI, 2025). Prior to selection, this pool was filtered to remove special characters and exclude any contractions (e.g., _don’t_ for _do not_ ). From this refined pool, 2,560 unique sentences were randomly selected to be shared across participants. Ultimately, the final analysis encompasses 2,724 unique sentences due to the inclusion of pilot sessions conducted with the first participant. 

_MEG Preprocessing_ MEG signals were acquired from whole-head sensor arrays and preprocessed offline. Raw data were bandpass filtered between 0.5 and 45 Hz and a notch filter at 50 Hz was applied to suppress power-line interference. Signals were downsampled to 100 Hz. Per-channel amplitudes were normalized using a RobustScaler (median and interquartile-range statistics estimated per recording), and values exceeding ±5 robust standard deviations were clamped. No signal-space projection was applied. 

_MEG Source reconstruction_ To estimate the cortical sources of the MEG signal, we performed source reconstruction using the dynamic statistical parametric mapping (dSPM) method (Dale et al., 2000), as implemented in MNE-Python (Gramfort et al., 2013). Individual anatomical MRI scans were processed with FreeSurfer’s ‘recon-all‘ pipeline. Coregistration between MEG and MRI data was performed using digitized head shape and fiducial points (nasion and preauricular points), enabling precise alignment of MEG sensor locations with individual cortical anatomy. A single-layer boundary element model (BEM) was constructed from each subject’s inner skull surface using the watershed algorithm, appropriate for MEG-only data. The cortical source space was defined on the white matter surface at ’oct6’ spacing (<sup>˜</sup> 4098 dipoles per hemisphere). Forward models were computed per participant using the individual BEM, source space, and coregistration transform. The noise covariance matrix was estimated from the baseline of sentence-onset epochs (from -500 to -50 ms) across all recording sessions per participant, using the empirical (sample) covariance estimator. Per-session covariance matrices were then combined using a naive-weighted average. Epochs were bandpass-filtered between 0.1 and 40 Hz using a zero-phase IIR (Butterworth) filter prior to covariance estimation. The inverse operator was computed with standard parameters, namely: loose orientation constraint (loose = 0 _._ 2) and depth weighting (depth = 0 _._ 8). The dSPM solution was applied with a signal-to-noise ratio of SNR = 3 ( _λ_<sup>2</sup> = 1 _/_ SNR<sup>2</sup> ). Individual source estimates were morphed to the _fsaverage_ template brain and grand-averaged across participants per condition. For the final plotting, we exclude three participants who had poor digitization. 

_Text processing_ Each sentence was encoded as a character-level integer sequence, which is converted from the target sentence. The output vocabulary comprises 28 classes: a CTC blank token (index 0), the 26 lower-case English letters (indices 1–26) and a space token (index 27). Each sentence is assigned a unique identifier formed by concatenating its trial and session ID, ensuring unambiguous cross-referencing across subjects and sessions. 

_Train/validation/test splits_ Data were partitioned at the level of unique sentence texts using a deterministic hash-based splitter with an 80/10/10 ratio for training, validation, and test sets respectively. Because the assignment is computed from a hash of the sentence text alone, the split is stable regardless of which subjects are included in the query. All events sharing the same sentence text (across subjects and sessions) are assigned to the same partition, guaranteeing zero text leakage between splits. 

### **4.2 Decoding pipeline** 

_Data augmentation_ MEG signals were segmented from 400 ms before sentence onset (first key pressed) through sentence offset (last key released), with the segment duration extended by a uniformly sampled buffer of 400–500 ms to capture post-completion neural activity. During training, temporal jittering was applied by 

12 

randomly cropping up to 400 ms from the pre-onset baseline, varying the effective alignment between neural signals and sentence onset across epochs. 

During training, each MEG segment underwent a stochastic augmentation pipeline. A per-channel constant offset sampled from _N_ (0 _,_ 0 _._ 3) was added to simulate slow-drift artifacts. Time masking was applied along the temporal axis with a maximum mask length of 50 frames and application probability of 0.2, and an independent channel mask of maximum width 400 was applied along the sensor axis in a procedure analogous to SpecAugment (Park et al., 2019). Temporal stretch augmentation rescaled trial duration by a factor drawn uniformly from [0 _._ 8 _,_ 1 _._ 2] via linear interpolation. 

#### **Architecture** 

_Encoder._ MEG data were processed by a hierarchical encoder consisting of two stages: (i) a BrainModule, consisting of a convolutional feature extractor with spatial channel merging inspired by Défossez et al. (2023), and (ii) a Conformer sequence model (Gulati et al., 2020). 

- **Spatial channel merging.** Because MEG sensors are distributed in three-dimensional space and the number of active channels varies across sessions, raw per-channel time-series were first projected into a fixed-dimensional spatial representation. Channel coordinates were encoded as two-dimensional Fourier features with a total embedding dimension of 2,048 and passed through a learnable module that mapped the variable-length sensor array onto 270 virtual channels per time step. A per-subject affine layer, conditioned on a subject index, was applied to capture individual sensor geometry without requiring explicit sensor-level co-registration. 

- **Convolutional encoder.** The spatially fused representation ( _B ×_ 270 _× T_ , where _B_ is the batch size and _T_ is the number of time frames at 100 Hz) was processed by a four-layer dilated convolutional network (hidden dimension 1,500; kernel size 5; dilation period 3). Each layer included GELU activations, batch normalization, residual skip connections (scaled by 0.1), and dropout (input dropout 0.2; convolutional dropout 0.5). An initial linear projection reduced the channel dimension to 512 before the convolutional stack. 

- **Temporal downsampling.** A strided 1D convolution (kernel size 16, stride 4) reduced the temporal resolution by a factor of four, yielding approximately one frame per 40 ms. 

- **Conformer.** The downsampled sequence was processed by a four-layer Conformer (Gulati et al., 2020) with model dimension 1,024, four attention heads, feed-forward dimension 1,024, and a depthwise convolution kernel of width 17. Group normalization was applied within each convolutional sublayer, and dropout of 0.3 was used throughout. We used the _torchaudio_ (Yang et al., 2021) implementation. 

_Character-level CTC decoding._ The Conformer output was projected by a linear head to the 28-class character vocabulary. The model was trained with the Connectionist Temporal Classification (CTC) loss (Graves et al., 2006). An auxiliary CTC head was attached after the convolutional encoder (after temporal downsampling) and trained jointly. The composite loss was: 



<!-- Start of picture text -->
L  = (1  − α )  L final CT C +  α L aux CT C , α  = 0 . 7<br><!-- End of picture text -->

giving the auxiliary branch the dominant gradient signal during early training while the Conformer refines the final representation. The auxiliary loss is implemented as in Nozaki and Komatsu (2021). 

_Neuro-conditioned language model (NeuroLLM)._ The frozen CTC encoder was coupled with a causal language model (Qwen3-4B (Qwen Team, 2025)), fine-tuned via Low-Rank Adaptation (Hu et al., 2021) (LoRA per-subject then model soup; rank 128, _α_ = 256, dropout 0.0) applied to all linear projection matrices. 

- **Word-level segmentation and alignment.** Neural word representations were derived by segmenting the Conformer output at frame positions where the CTC greedy path emitted a space token. Each word segment (including blank frames) was passed through a two-layer MLP applied per frame and then mean-pooled along the time dimension into a single neural word embedding. A linear adapter projected the encoder dimension to the LLM hidden dimension when the two differed. 

13 

Because CTC-based segmentation may produce a different number of neural word tokens than the number of words in the target sentence, a within-sentence alignment step is required before word-level contrastive learning. For each sentence, a cosine-distance cost matrix is computed between the _N_ neural word embeddings and the _M_ target word embeddings (obtained from the LLM’s input embedding layer). Hard DTW (Sakoe and Chiba, 1978) recovers a monotonic alignment path through this matrix, from which one-to-one matched pairs are extracted (one target per neural token). Matched pairs from all sentences in the batch are then concatenated, _ℓ_ 2-normalised, and used to compute a SigLIP loss following Zhai et al. (2023); d’Ascoli et al. (2025): for every pair ( _i, j_ ) of matched embeddings across the batch, a sigmoid binary cross-entropy is applied to the scaled cosine similarity _τ ⟨_ **w** ˆ _i,_ **w** _j⟩_ + _b_ , where _τ_ and _b_ are learnable scalars. The target label is 1 whenever the ground-truth embeddings **w** _i_ and **w** _j_ have cosine similarity _≥_ 0 _._ 999 (i.e. they represent the same word), and 0 otherwise. This duplicate-aware labelling prevents the same sentence appearing for multiple subjects from creating false negatives. 

- **Prompt construction and LLM.** The LLM input was constructed as: [CTC: _∥_ CTC-decoded text tokens _∥_ \nMEG: _∥_ MEG token embeddings _∥_ \nOutput:]. During training, modality dropout independently zeroed random token positions in the MEG token embeddings and CTC text tokens (both at rate 0.1), encouraging robust conditioning on either modality alone. The LLM was trained with cross-entropy loss and label smoothing of 0.02 to decode the target sentence autoregressively, conditioned on both the CTC-decoded text and the neural word embeddings. 

- **Model soup.** Rather than training a single LLM on all subjects jointly, we trained one LoRA adapter per subject independently, then uniformly averaged their best-checkpoint state dictionaries into a single model-soup checkpoint (Wortsman et al., 2022). 

- **Training regimes.** Two training regimes were explored: 

   - _(i) End-to-end staged training._ The full CTC + Contrastive + LLM pipeline was trained jointly over 275 epochs in three phases: CTC only (epochs 0–149), CTC + contrastive alignment (epochs 150–224, weight _α_ = 0 _._ 1), and CTC + contrastive + LLM cross-entropy (epochs 225–274, weight _β_ = 0 _._ 01). The overall loss is 

_L_ = (1 _− α − β_ ) _L_ CTC + _α L_ Contrastive + _β L_ CE _,_ 

where inactive terms are dropped and active weights renormalised to sum to 1. 

_(ii) Standalone LoRA fine-tuning._ Alternatively, the CTC encoder and pre-trained word projector were frozen from the best contrastive checkpoint, and only the LoRA-adapted LLM was optimised for 30 epochs on a single GPU. This lightweight regime enabled rapid iteration over LoRA configurations, LLM sizes, and the model-soup strategy described above, and yielded our best overall results. 

- **Generation.** At inference, beam search was used with beam size 16, a maximum of 60 new tokens, and length penalty 0.2. 

_Training procedure and compute_ We build our data loading and training pipeline using the neuralset (King et al., 2026) and neuraltrain (d’Ascoli et al., 2026) libraries. All models were trained with AdamW (Loshchilov and Hutter, 2017) (learning rate 8 _×_ 10<sup>_−_4</sup> , weight decay 10<sup>_−_3</sup> ) using a linear warm-up of 500 steps (start factor 0.01) followed by a Cosine Annealing schedule. Training was conducted in BF16 mixed precision with gradient clipping at a global norm of 1 and gradient accumulation over 2 micro-batches, yielding an effective batch size of 64 _×_ 2 _×_ 8 = 1024 samples across 8 GPUs. Validation and test batch sizes were 128 and 8, respectively. For encoders used for the LoRA fine-tuning experiments, the best checkpoint was selected by validation CER, with early stopping patience of 50 epochs. For the end-to-end staged pipeline (CTC + Contrastive + LLM), training ran for 275 epochs on 8 _×_ A100 80 GB GPUs with no early stopping. The full training procedure is running in 19.5 hours. 

_Encoder+N-gram_ At inference, the per-frame log-softmax output of the final CTC head was decoded by a lexicon-free character-level beam search integrated with a 6-gram character language model trained on the WikiText-103 corpus (Merity et al., 2017) (KenLM binary format) (Heafield, 2011). Decoding hyperparameters were: beam size 50, language-model weight 2.0, insertion bonus 0.0, and a maximum of 5 non-blank labels per time step. The highest-scoring beam hypothesis was retained as the final prediction. 

14 

#### **Evaluation Metrics** 

We use the following evaluation metrics: 

- Character error rate (CER): Levenshtein edit distance between predicted and ground-truth character sequences, normalised by the ground-truth length. 

- Word error rate (WER): Levenshtein edit distance computed at the word level after whitespace tokenisation, normalised by the number of ground-truth words. 

- Semantic error rate (SemER): the _ℓ_ 2 distance between _ℓ_ 2-normalised, mean-pooled hidden states of a frozen RoBERTa-large model (Liu et al., 2019) applied to the predicted and reference sentences. 

Both CER and WER were implemented via the SequenceMatcher from the edit-distance library. SemER was implemented using the transformers library from HuggingFace. We performed two-sided Mann-Whitney U test for significance testing to compare between experimental conditions. 

### **4.3 Auto Research** 

We developed a protocol for autonomous hyperparameter discovery using AI coding agents. Three independent agents (Cursor<sup>3</sup> powered by Claude Opus 4.6 (Anthropic, 2026)) ran concurrently. Each had full filesystem and terminal access to a dedicated git worktree on an isolated branch. They shared a common codebase and pre-trained checkpoints but maintained separate configuration files and results directories. Agents operated strictly without access to each other’s branches. The parent branch configuration was intentionally minimal, exposing only four hyperparameters (learning rate, weight decay, LoRA rank, batch size), the model identity (Qwen3-0.6B with LoRA), and architectural constants (encoder checkpoint, projector type). 

Each agent received the following prompt: 

_Session variables:_ SUBJECT=0, SEED=42, TAG=AUTO_N _Context (re-read at every round):_ You are optimising a brain-to-text decoding pipeline. The encoder is pre-trained and frozen. Your job is to find the best LLM fine-tuning configuration that minimises WER on validation data. Prioritise NOVEL ideas over refining known parameters. A great round introduces a genuinely new concept that boosts the performance. Each new idea should be implemented as a sweepable parameter that can be toggled in the config. _Rules:_ - Poll SLURM every 5 min; never idle - Each round: EXACTLY 50 jobs testing _≥_ 4-5 independent ideas - 45-min SLURM timeout; cancel hung jobs immediately - Never delete files; never inspect test predictions - Use only subject 0; optimise on validation metrics only _Budget:_ 10 rounds _×_ 50 jobs = 500 total runs _Per-round loop:_ 1. Re-state the goal 2. Design a factorial grid (exactly 50 jobs, _≥_ 4 orthogonal ideas) 3. Launch _→_ poll _→_ scan results 4. Integrate winning values into the running-best configuration 5. Plot evolution; proceed to next round 

_Experiment tracking._ A custom append-only tracker scanned validation predictions from completed runs, computed the mean WER, and updated a cumulative log. Improvements were recorded only when the WER strictly decreased. To enforce the test-set holdout at the code level, the tracker was hardcoded to access only validation data, and agents were explicitly instructed never to inspect test predictions. An evolution plot 

3https://cursor.com/ 

15 

was generated after every round to guide the agent. Cross-subject evaluation occurred only once, after all 10 rounds, using each agent’s final configuration trained on all 9 subjects. 

_Grid launcher._ Because agents tend to underutilize allocated capacity, a custom SLURM launcher enforced exactly 50 jobs per round, raising an error if the combinatorial grid product deviated. The launcher managed infrastructure defaults (single V100 GPU, 45-minute timeout, disabled checkpoints, early stopping with patience=3 and n-epochs=20) and assigned experiment identifiers. Each agent executed 10 rounds (500 jobs total). Total wall-clock time per agent was approximately 6–8 hours, dictated primarily by cluster queue times. 

_Optuna baseline._ For comparison, we executed an Optuna TPE search (v4.8, multivariate=True, group=True, constant-liar=True, n-startup-trials=32) over the baseline’s four hyperparameters using an identical compute budget. To match the agents’ parallelism, 500 trials were distributed across 10 batches of 50, updating the TPE sampler between batches. 

## **5 Acknowledgements** 

The authors would like to thank Maite Kaltzakorta and Manex Lete. This research is supported by the Basque Government through the BERC 2022-2025 program and Funded by the Spanish State Research Agency through BCBL Severo Ochoa excellence accreditation CEX2020-001010/AEI/10.13039/501100011033. Parts of this research were carried within the European Union’s Horizon 2020 research and innovation programme under the Marie Skłodowska-Curie grant agreement No 945304 - Cofund AI4theSciences hosted by PSL University. 

16 

## **References** 

- Jarod Lévy, Mingfang Zhang, Svetlana Pinet, Jérémy Rapin, Hubert Banville, Stéphane d’Ascoli, and Jean-Rémi King. Brain-to-text decoding: A non-invasive approach via typing. _Nature Neuroscience_ , 2025. forthcoming. 

- Ebrahim Feghhi, Shreyas Kaasyap, Nima Hadidi, and Jonathan C. Kao. Time-masked transformers with lightweight test-time adaptation for neural speech decoding. In _Advances in Neural Information Processing Systems_ , volume 38, page 120313, 2025. URL https://neurips.cc/virtual/2025/poster/120313. 

- D. A. Moses, S. L. Metzger, J. R. Liu, G. K. Anumanchipalli, J. G. Makin, P. F. Sun, J. Chartier, M. E. Dougherty, P. M. Liu, G. M. Abrams, A. Tu-Chan, K. Ganguly, and E. F. Chang. Neuroprosthesis for decoding speech in a paralyzed person with anarthria. _New England Journal of Medicine_ , 385(3):217–227, 2021. doi: 10.1056/NEJMoa2027540. URL https://doi.org/10.1056/NEJMoa2027540. 

- F. R. Willett, E. M. Kunz, C. Fan, D. T. Avansino, G. H. Wilson, E. Y. Choi, F. Kamdar, M. F. Glasser, L. R. Hochberg, S. Druckmann, K. V. Shenoy, and J. M. Henderson. A high-performance speech neuroprosthesis. _Nature_ , 620(7976): 1031–1036, 2023. doi: 10.1038/s41586-023-06377-x. URL https://doi.org/10.1038/s41586-023-06377-x. 

- N. S. Card, M. Wairagkar, C. Iacobacci, X. Hou, T. Singer-Clark, F. R. Willett, E. M. Kunz, C. Fan, M. Vahdati Nia, D. R. Deo, A. Srinivasan, E. Y. Choi, M. F. Glasser, L. R. Hochberg, J. M. Henderson, K. Shahlaie, S. D. Stavisky, and D. M. Brandman. An accurate and rapidly calibrating speech neuroprosthesis. _New England Journal of Medicine_ , 391(7):609–618, 2024. doi: 10.1056/NEJMoa2314132. URL https://doi.org/10.1056/NEJMoa2314132. 

- M. Wairagkar, N. S. Card, T. Singer-Clark, X. Hou, C. Iacobacci, L. R. Hochberg, D. M. Brandman, and S. D. Stavisky. An instantaneous voice synthesis neuroprosthesis, 2024. URL https://doi.org/10.1101/2024.08.14.607690. bioRxiv [Preprint]. 

- F. R. Willett, D. T. Avansino, L. R. Hochberg, J. M. Henderson, and K. V. Shenoy. High-performance brain-to-text communication via handwriting. _Nature_ , 593(7858):249–254, May 2021. doi: 10.1038/s41586-021-03506-2. URL https://doi.org/10.1038/s41586-021-03506-2. 

- Chethan Pandarinath, Paul Nuyujukian, Christine H Blabe, Brittany L Sorice, Jad Saab, Francis R Willett, Leigh R Hochberg, Krishna V Shenoy, and Jaimie M Henderson. High performance communication by people with paralysis using an intracortical brain-computer interface. _elife_ , 6:e18554, 2017. 

- Justin J. Jude, Hadar Levi-Aharoni, Alexander J. Acosta, Shane B. Allcroft, Claire Nicolas, Bayardo E. Lacayo, Nicholas S. Card, Maitreyee Wairagkar, Alisa D. Levin, David M. Brandman, Sergey D. Stavisky, Francis R. Willett, Ziv M. Williams, John D. Simeral, Leigh R. Hochberg, and Daniel B. Rubin. Restoring rapid natural bimanual typing with a neuroprosthesis after paralysis. _Nature Neuroscience_ , pages 1–10, Mar 2026. doi: 10.1038/s41593-026-02218-y. URL https://www.nature.com/articles/s41593-026-02218-y. 

- J. Mak and J. Wolpaw. Clinical applications of brain-computer interfaces: current state and future prospects. _IEEE Reviews in Biomedical Engineering_ , 2:187–199, 2009. doi: 10.1109/RBME.2009.2035356. URL https: //doi.org/10.1109/RBME.2009.2035356. 

- R. Abiri, S. Borhani, E. Sellers, Y. Jiang, and X. Zhao. A comprehensive review of EEG-based brain-computer interface paradigms. _Journal of Neural Engineering_ , 16(1):011001, 2019. doi: 10.1088/1741-2552/aaf12e. URL https://doi.org/10.1088/1741-2552/aaf12e. 

- Sylvain Chevallier, Igor Carrara, Bruno Aristimunha, Pierre Guetschel, Sara Sedlar, Bruna Lopes, Sebastien Velut, Salim Khazem, and Thomas Moreau. The largest EEG-based BCI reproducibility study for open science: the MOABB benchmark. _Journal of Neural Engineering_ , 21(3):036038, 2024. 

- Y. G. Bodien, J. Allanson, P. Cardone, et al. Cognitive motor dissociation in disorders of consciousness. _New England Journal of Medicine_ , 391(7):598–608, Aug 2024. doi: 10.1056/NEJMoa2400645. URL https://doi.org/10. 1056/NEJMoa2400645. 

- Fabien Lotte, Laurent Bougrain, Andrzej Cichocki, Maureen Clerc, Marco Congedo, Alain Rakotomamonjy, and Florian Yger. A review of classification algorithms for EEG-based brain–computer interfaces: a 10 year update. _Journal of Neural Engineering_ , 15(3):031005, 2018. doi: 10.1088/1741-2552/aab2f2. URL https://doi.org/10. 1088/1741-2552/aab2f2. 

- A. M. Owen, M. R. Coleman, M. Boly, M. H. Davis, S. Laureys, and J. D. Pickard. Detecting awareness in the vegetative state. _Science_ , 313(5792):1402, Sep 2006. doi: 10.1126/science.1130197. URL https://doi.org/10. 1126/science.1130197. 

17 

- J. Tang, A. LeBel, S. Jain, and A. G. Huth. Semantic reconstruction of continuous language from non-invasive brain recordings. _Nature Neuroscience_ , 26(5):858–866, May 2023. doi: 10.1038/s41593-023-01304-9. URL https: //doi.org/10.1038/s41593-023-01304-9. 

- S. Baillet. Magnetoencephalography for brain electrophysiology and imaging. _Nature Neuroscience_ , 20:327–339, 2017. doi: 10.1038/nn.4504. URL https://doi.org/10.1038/nn.4504. 

- Stéphane d’Ascoli, Corentin Bel, Jérémy Rapin, Hubert Banville, Yohann Benchetrit, Christophe Pallier, and Jean-Rémi King. Towards decoding individual words from non-invasive brain recordings. _Nature Communications_ , 16(1):10521, 2025. 

- Gilad Landau, Miran Özdogan, Gereon Elvers, Francesco Mantegna, Pratik Somaiya, Dulhan Jayalath, Luisa Kurth, Teyun Kwon, Brendan Shillingford, Greg Farquhar, et al. The 2025 pnpl competition: Speech detection and phoneme classification in the libribrain dataset. _arXiv preprint arXiv:2506.10165_ , 2025. 

- Alex Graves, Santiago Fernández, Faustino Gomez, and Jürgen Schmidhuber. Connectionist temporal classification: labelling unsegmented sequence data with recurrent neural networks. In _Proceedings of the 23rd International Conference on Machine Learning_ , pages 369–376. ACM, 2006. doi: 10.1145/1143844.1143891. URL https: //doi.org/10.1145/1143844.1143891. 

- Bingchen Zhao, Despoina Magka, Minqi Jiang, Xian Li, Roberta Raileanu, Tatiana Shavrina, Jean-Christophe GagnonAudet, Kelvin Niu, Shagun Sodhani, Michael Shvartsman, et al. The automated LLM speedrunning benchmark: Reproducing NanoGPT improvements, 2025. URL https://arxiv.org/abs/2506.22419. 

- Giulio Starace, Oliver Jaffe, Dane Sherburn, James Aung, Jun Shern Chan, Leon Maksin, Rachel Dias, Evan Mays, Benjamin Kinsella, Wyatt Thompson, et al. PaperBench: Evaluating AI’s ability to replicate AI research, 2025. URL https://arxiv.org/abs/2504.01848. 

- Stephan P. Swinnen and Nicole Wenderoth. Two hands, one brain: cognitive neuroscience of bimanual skill. _Trends in Cognitive Sciences_ , 8(1):18–25, 2004. doi: 10.1016/j.tics.2003.10.017. URL https://doi.org/10.1016/j.tics. 2003.10.017. 

- George A Ojemann. Cortical organization of language. _Journal of Neuroscience_ , 11(8):2281–2287, 1991. 

- Evelina Fedorenko, Anna A Ivanova, and Tamar I Regev. The language network as a natural kind within the broader landscape of the human brain. _Nature Reviews Neuroscience_ , 25(5):289–312, 2024. 

- A. Défossez, C. Caucheteux, J. Rapin, O. Kabeli, and J.-R. King. Decoding speech perception from non-invasive brain recordings. _Nature Machine Intelligence_ , 5:1097–1107, 2023. doi: 10.1038/s42256-023-00714-5. URL https://doi.org/10.1038/s42256-023-00714-5. 

- Anmol Gulati, James Qin, Chung-Cheng Chiu, Niki Parmar, Yu Yu, Jiahui Zhang, Jiahui Yu, Wei Han, Shibo Wang, Zhengdong Zhang, Yonghui Wu, and Ruoming Pang. Conformer: Convolution-augmented transformer for speech recognition. In _Proceedings of Interspeech 2020_ , pages 5036–5040, 2020. doi: 10.21437/Interspeech.2020-3015. URL https://isca-archive.org/interspeech_2020/gulati20_interspeech.pdf. 

- Xiaohua Zhai, Basil Mustafa, Alexander Kolesnikov, and Lucas Beyer. Sigmoid loss for language image pre-training. In _Proceedings of the IEEE/CVF international conference on computer vision_ , pages 11975–11986, 2023. 

- Edward J. Hu, Yelong Shen, Phillip Wallis, Zeyuan Allen-Zhu, Yuanzhi Li, Shean Wang, Lu Wang, and Weizhu Chen. Lora: Low-rank adaptation of large language models, 2021. URL https://arxiv.org/abs/2106.09685. 

- Hiroaki Sakoe and Seibi Chiba. Dynamic programming algorithm optimization for spoken word recognition. _IEEE Transactions on Acoustics, Speech, and Signal Processing_ , 26(1):43–49, 1978. doi: 10.1109/TASSP.1978.1163055. URL https://doi.org/10.1109/TASSP.1978.1163055. 

- Yizi Zhang, Linyang He, Chaofei Fan, Tingkai Liu, Han Yu, Trung Le, Jingyuan Li, Scott Linderman, Lea Duncker, Francis R. Willett, Nima Mesgarani, and Liam Paninski. A cross-species neural foundation model for end-to-end speech decoding, 2026. URL https://arxiv.org/abs/2511.21740. 

- Alexey Dosovitskiy, Lucas Beyer, Alexander Kolesnikov, Dirk Weissenborn, Xiaohua Zhai, Thomas Unterthiner, Mostafa Dehghani, Matthias Minderer, Georg Heigold, Sylvain Gelly, Jakob Uszkoreit, and Neil Houlsby. An image is worth 16x16 words: Transformers for image recognition at scale. In _International Conference on Learning Representations_ , 2021. URL https://openreview.net/forum?id=YicbFdNTTy. 

- Mitchell Wortsman, Gabriel Ilharco, Samir Y. Gadre, Rebecca Roelofs, Raphael Gontijo-Lopes, Ari S. Morcos, Hongseok Namkoong, Ali Farhadi, Yair Carmon, Simon Kornblith, and Ludwig Schmidt. Model soups: averaging 

18 

weights of multiple fine-tuned models improves accuracy without increasing inference time. In _Proceedings of the 39th International Conference on Machine Learning_ , volume 162, pages 23965–23998. PMLR, 2022. URL https://proceedings.mlr.press/v162/wortsman22a.html. 

- Yongxian Wei, Runxi Cheng, Weike Jin, Enneng Yang, Li Shen, Lu Hou, Sinan Du, Chun Yuan, Xiaochun Cao, and Dacheng Tao. Optmerge: Unifying multimodal llm capabilities and modalities via model merging, 2025. URL https://arxiv.org/abs/2505.19892. 

Anthropic. Claude opus 4.6, 2026. URL https://claude.com/. 

- Takuya Akiba, Shotaro Sano, Toshihiko Yanase, Takeru Ohta, and Masanori Koyama. Optuna: A next-generation hyperparameter optimization framework. In _Proceedings of the 25th ACM SIGKDD International Conference on Knowledge Discovery & Data Mining_ , pages 2623–2631, 2019. doi: 10.1145/3292500.3330701. URL https: //doi.org/10.1145/3292500.3330701. 

- S. L. Metzger, K. T. Littlejohn, A. B. Silva, D. A. Moses, M. P. Seaton, R. Wang, M. E. Dougherty, J. R. Liu, P. Wu, M. A. Berger, I. Zhuravleva, A. Tu-Chan, K. Ganguly, G. K. Anumanchipalli, and E. F. Chang. A high-performance neuroprosthesis for speech decoding and avatar control. _Nature_ , 620(7976):1037–1046, 2023. doi: 10.1038/s41586-023-06443-4. URL https://doi.org/10.1038/s41586-023-06443-4. 

- Tom M Mitchell, Svetlana V Shinkareva, Andrew Carlson, Kai-Min Chang, Vicente L Malave, Robert A Mason, and Marcel Adam Just. Predicting human brain activity associated with the meanings of nouns. _science_ , 320(5880): 1191–1195, 2008. 

- Alexander G Huth, Wendy A De Heer, Thomas L Griffiths, Frédéric E Theunissen, and Jack L Gallant. Natural speech reveals the semantic maps that tile human cerebral cortex. _Nature_ , 532(7600):453–458, 2016. 

- Michael P Broderick, Nathaniel J Zuk, Andrew J Anderson, and Edmund C Lalor. More than words: Neurophysiological correlates of semantic dissimilarity depend on comprehension of the speech narrative. _European Journal of Neuroscience_ , 56(8):5201–5214, 2022. 

- Ariel Goldstein, Haocheng Wang, Leonard Niekerken, Zaid Zada, Bobbi Aubrey, Tom Sheffer, Samuel A Nastase, Harshvardhan Gazula, Mariano Schain, Aditi Singh, et al. Deep speech-to-text models capture the neural basis of spontaneous speech in everyday conversations. _bioRxiv_ , pages 2023–06, 2023. 

- Jiahe Li, Junru Chen, Fanqi Shen, Jialan Yang, Jada Li, Zhizhang Yuan, Baowen Cheng, Meng Li, and Yang Yang. Assembling the mind’s mosaic: Towards EEG semantic intent decoding, 2026. URL https://arxiv.org/abs/ 2601.20447. 

- Viswanath Sivakumar, Jeffrey Seely, Alan Du, Sean R. Bittner, Adam Berenzweig, Anuoluwapo Bolarinwa, Alexandre Gramfort, and Michael I. Mandel. emg2qwerty: A large dataset with baselines for touch typing using surface electromyography. In _Advances in Neural Information Processing Systems_ , volume 37, 2024. 

- Elena Boto, Niall Holmes, James Leggett, Gillian Roberts, Vishal Shah, Sofie S Meyer, Leonardo Duque Muñoz, Karen J Mullinger, Tim M Tierney, Sven Bestmann, et al. Moving magnetoencephalography towards real-world applications with a wearable system. _Nature_ , 555(7698):657–661, 2018. 

- H. Schofield, E. Boto, V. Shah, R. M. Hill, J. Osborne, M. Rea, C. Doyle, N. Holmes, R. Bowtell, D. Woolger, and M. J. Brookes. Quantum enabled functional neuroimaging: the why and how of magnetoencephalography using optically pumped magnetometers. _Contemporary Physics_ , 63(3):161–179, 2022. doi: 10.1080/00107514.2023.2182950. URL https://doi.org/10.1080/00107514.2023.2182950. 

- Meta AI. The Llama 4 herd: The beginning of a new era of natively multimodal ai innovation. Technical report, 2025. URL https://ai.meta.com/blog/llama-4-multimodal-intelligence/. Blog post. 

- Anders M Dale, Amy K Liu, Bruce R Fischl, Randy L Buckner, John W Belliveau, Jeffrey D Lewine, and Eric Halgren. Dynamic statistical parametric mapping: Combining fmri and meg for high-resolution imaging of cortical activity. _Neuron_ , 26(1):55–67, 2000. doi: 10.1016/S0896-6273(00)81138-1. 

- Alexandre Gramfort, Martin Luessi, Eric Larson, Denis A Engemann, David Strohmeier, Christian Brodbeck, Lauri Parkkonen, and Matti S Hämäläinen. Meg and eeg data analysis with mne-python. _Frontiers in Neuroscience_ , 7:267, 2013. doi: 10.3389/fnins.2013.00267. 

- Daniel S. Park, William Chan, Yu Zhang, Chung-Cheng Chiu, Barret Zoph, Ekin D. Cubuk, and Quoc V. Le. Specaugment: A simple data augmentation method for automatic speech recognition. In _Interspeech_ , 2019. 

19 

- Yao-Yuan Yang, Moto Hira, Zhaoheng Ni, Anjali Chourdia, Artyom Astafurov, Caroline Chen, Ching-Feng Yeh, Christian Puhrsch, David Pollack, Dmitriy Genzel, Donny Greenberg, Edward Z. Yang, Jason Lian, Jay Mahadeokar, Jeff Hwang, Ji Chen, Peter Goldsborough, Prabhat Roy, Sean Narenthiran, Shinji Watanabe, Soumith Chintala, Vincent Quenneville-Bélair, and Yangyang Shi. TorchAudio: Building blocks for audio and speech processing, 2021. URL https://arxiv.org/abs/2110.15018. 

- Jumon Nozaki and Tatsuya Komatsu. Relaxing the conditional independence assumption of CTC-based ASR by conditioning on intermediate predictions, 2021. URL https://arxiv.org/abs/2104.02724. 

- Qwen Team. Qwen3 technical report, 2025. URL https://arxiv.org/abs/2505.09388. 

- Jean-Rémi King, Corentin Bel, Linnea Evanson, Julien Gadonneix, Sophia Houhamdi, Jarod Lévy, Josephine Raugel, Andrea Santos Revilla, Mingfang Zhang, Julie Bonnaire, et al. Neuralset: A high-performing python package for neuro-ai. _arXiv preprint arXiv:2605.03169_ , 2026. 

- Stéphane d’Ascoli, Jérémy Rapin, Yohann Benchetrit, Teon Brooks, Katelyn Begany, Joséphine Raugel, Hubert Banville, and Jean-Rémi King. A foundation model of vision, audition, and language for in-silico neuroscience. 2026. 

- Ilya Loshchilov and Frank Hutter. Decoupled weight decay regularization, 2017. URL https://arxiv.org/abs/ 1711.05101. 

- Stephen Merity, Caiming Xiong, James Bradbury, and Richard Socher. Pointer sentinel mixture models. In _International Conference on Learning Representations_ , 2017. URL https://openreview.net/forum?id=Byj72udxe. 

- K. Heafield. KenLM: Faster and smaller language model queries. In _Proceedings of the Sixth Workshop on Statistical Machine Translation_ , pages 187–197, Edinburgh, Scotland, July 2011. Association for Computational Linguistics. URL https://aclanthology.org/W11-2123/. 

- Yinhan Liu, Myle Ott, Naman Goyal, Jingfei Du, Mandar Joshi, Danqi Chen, Omer Levy, Mike Lewis, Luke Zettlemoyer, and Veselin Stoyanov. RoBERTa: A robustly optimized BERT pretraining approach, 2019. URL https://arxiv.org/abs/1907.11692. 

20 

## **Appendix** 

### **.1 MEG source reconstruction over time** 



**Figure S1 MEG sources over time relative to keystroke onset.** 

### **.2 Clustering analysis of embeddings from BrainModule and Conformer** 



**Figure S2 tSNE clustering.** 

**A.** Keyboard color map based on key location. **B.** tSNE clustering of key representations taken from the last layer of the Conformer of an untrained MEG Encoder, colored by subject (left) and key (right). **C.** tSNE clustering of key representations taken from the BrainModule (bottom row) and last layer of the Conformer (top row) of our trained MEG Encoder, colored by subject (left) and key (right). 

We perform a clustering analysis of the keystroke representations to interpret the embedding space learned by the Encoder. Representations are taken after the temporal down-sampling module in the BrainModule and the Conformer respectively in a trained Encoder. We also take the Conformer last layer embedding from an untrained model. We define the representation of a key as the embedding vectors of the time steps where a CTC emission labels a key class (not blanks nor space key). If multiple time steps continuously emit the same keystroke, we average across those time steps to create a single embedding. 

We apply tSNE clustering on the key representations taken from the test set sentences. Results show a clear difference in how the embedding space is organized between the BrainModule embeddings and the 

21 

Conformer embeddings (Figure S2B). The key representations after the BrainModule cluster by participant, showing that participant-specific signatures remain in the key embeddings. However, the representations after the Conformer clearly cluster by key class, reflecting the physical layout of the keyboard. Crucially, this structure is learned from training, as seen in the embedding space of the untrained Conformer, where the key representations clearly cluster by subject (Figure S2C). 

### **.3 Multi-subject training and cross-subject adaptation** 

**Table 1** Effect of including the target subject in pretraining and of training on multiple subjects. **Per-subject** trains the full pipeline from scratch on the target subject only. **Joint training** trains from scratch on all subjects jointly. **LOO + finetune** pretrains on N-1 other subjects, then finetunes on the target with the Conformer frozen. 

||Per-s|ubject|LOO +|finetune|Joint|training|
|---|---|---|---|---|---|---|
|Subject|CER|WER|CER|WER|CER|WER|
|Best|0.312|0.383|0.252|0.328|0.170|0.226|
|Median|0.530|0.665|0.475|0.586|0.368|0.478|
|Worst|0.707|0.906|0.566|0.683|0.482|0.614|



To test how decoder performance depends on the training data composition, we compare three regimes on the best, median, and worst subjects. In the per-subject regime, the full pipeline is trained from scratch on the target subject’s data alone (4 _×_ the joint-training schedule to match the number of optimisation steps). In the joint regime, our chosen pipeline, we trained from scratch and evaluated per subject. In the leave-one-out + finetune regime, the pipeline is pretrained on the eight other subjects and then finetuned on the held-out subject with the Conformer frozen and the same training schedule. Performance follows the same ordering on all three subjects: per-subject worse than LOO + finetune worse than joint training. WER goes from 38.3% (per-subject) to 32.8% (LOO + finetune) to 22.6% (joint) on best; from 66.5% to 58.6% to 47.8% on median; from 90.6% to 68.3% to 61.4% on worst (Table 1). Joint training on multiple subjects contributes meaningfully to final performance. Single-subject training is consistently the weakest, even with matched compute, but joint training is not strictly required: a single finetuning pass on a held-out subject closes most of the gap, supporting deployment to new subjects without retraining the base pipeline from scratch. 

### **.4 Sensors ablation** 

**Table 2 Sensor-count ablation.** Character (CER), Word (WER), and Semantic Error Rate (SemER) when the MEG input is randomly subsampled at training time. Values are mean _±_ SEM across 4 sensor-selection seeds; metrics are sentence-level, then averaged per subject, then averaged across subjects. 

|Fraction|CER|WER|SemER|
|---|---|---|---|
|25%|0_._432_±_0_._007|0_._547_±_0_._009|0_._0735_±_0_._0009|
|50%|0_._385_±_0_._005|0_._490_±_0_._006|0_._0684_±_0_._0004|
|75%|0_._367_±_0_._003|0_._467_±_0_._003|0_._0662_±_0_._0003|



Whole-head MEG arrays such as the 306-channel Megin system used in the main experiments are bulky, cryogenically cooled, and expensive for clinical or consumer deployment. Optically pumped magnetometers (OPMs) which operate at room temperature in flexible helmets are emerging as a practical alternative. They are typically composed of 50–150 sensors (Boto et al., 2018; Schofield et al., 2022). Whether such low-channel arrays can support the kind of end-to-end sentence decoding presented in this paper is a very important question for the next generation of non-invasive brain-computer interfaces. We ran a controlled ablation to estimate the headroom. 

For each keep-fraction in _{_ 0 _._ 25 _,_ 0 _._ 50 _,_ 0 _._ 75 _}_ we randomly subsampled the 306 MEG channels down to _{_ 76 _,_ 153 _,_ 230 _}_ sensors respectively. We retrained the entire Brain2Qwerty v2 pipeline with one LoRA for all subjects, rank=2 for simplicity. With the full sensor array this configuration reaches a WER of 0 _._ 433 

22 

(Figure 4); for each subsampled fraction we trained _n_ = 4 independent sensor-selection seeds, fixing the model seed so that variance within a fraction reflects only the choice of sensors retained. Performance degrades smoothly (Table 2) and monotonically with sensor count. Dropping the first 76 channels (from 306 to 230) costs only +3 _._ 4 pp WER over the full-array baseline, dropping another 77 (from 230 to 153) costs +2 _._ 3 pp, while dropping the final 77 (from 153 to 76) costs +5 _._ 7 pp. SEMs are tight (always _≤_ 1 pp on WER). The trend is not driven by which specific channels happened to survive subsampling. Sufficient information can be recovered even at low sensor counts. Crucially, an OPM-class helmet with on the order of 150 sensors loses only _∼_ 5 _._ 7 pp WER versus the full 306-channel baseline. Once paired with the same end-to-end decoding pipeline, such low-channel systems should recover most of the performance reported in the main paper, opening the door to non-invasive sentence decoding in deployable, room-temperature systems. 

23 

### **.5 Decoder behaviour across difficulty bands** 

Figure S3 shows 18 sentences and the corresponding Brain2Qwerty v2 decodings for the best, median, and worst subjects. Sentences are sorted by mean WER across all 9 subjects and split into three terciles — best, median, and worst decoded sentences — with 6 sentences sampled at random from each. 

On best decoded targets, the best subject is verbatim on 5 of 6 sentences and the median subject differs by at most one or two words. The errors that do appear are almost always meaning-preserving single-word substitutions — “travel alone” for “travel by plane”, “computer” for “car”, or the insertion of “that” to maintain grammaticality. Even the worst subject can succeed verbatim on common templates (e.g., “does she feel happy when she wins a competition” is decoded perfectly by both the best and the worst subjects). On median decoded targets the substitutions become longer-range but the outputs remain grammatical and sometimes topic-adjacent. Examples: “three months” replaces “thirty minutes”, “they had been on vacation for months” replaces “they had been planning their trip”. On worst decoded targets the per-subject decodings diverge further still. For example: “can i take a bike that has a flat tire” yields “a helmet” (median) and “can she ride a bike at school” (best), while the worst subject produces an unrelated grammatical sentence. 

24 

###### Best Decoded Sentences 

|||WER|||WER|
|---|---|---|---|---|---|
|Target|the course i am taking is not very difficult||Target|they do not like to travel by plane anymore||
|Best|THE COURSE I AM TAKING IS NOT VERY DIFFICULT|0.00|Best|THEY DO NOT LIKE TO TRAVEL BY PLANE ANYMORE|0.00|
|Median|THE COURSETHATI AM TAKING IS NOT VERY DIFFICULT|0.11|Median|THEY DO NOT LIKE TO TRAVELALONE[­]ANYMORE|0.22|
|Worst|THEWEATHER OUTSIDE[­] [­]IS NOT VERYCOLD|0.56|Worst|THEY DO NOTPLAY THE PIANO[­] [­]ANYMORE|0.56|
|Target|you were very kind to my sister||Target|the car that i bought was not very fast||
|Best|THEYWERE VERY KIND TO MY SISTER|0.14|Best|THE CAR THAT I BOUGHT WAS NOT VERY FAST|0.00|
|Median|YOU WERE VERY KIND TO MY SISTER|0.00|Median|THECOMPUTERTHAT I BOUGHT WAS NOT VERY FAST|0.11|
|Worst|YOUARE NOT LIKE[­]MY SISTER|0.57|Worst|THE CAR THAT IDROVEWAS NOT VERY FAST|0.11|
|Target|does she feel happy when she wins a competition||Target|the women in the office will have a meeting soon||
|Best|DOES SHE FEEL HAPPY WHEN SHE WINS A COMPETITION|0.00|Best|THE WOMEN IN THE OFFICE WILL HAVE A MEETING SOON|0.00|
|Median|DOES SHE FEEL HAPPY WHEN SHEMEETS HER FRIENDS|0.33|Median|THEWOMAN WITHTHEBAGWILL HAVE A MEETING SOON|0.30|
|Worst|DOES SHE FEEL HAPPY WHEN SHE WINS A COMPETITION|0.00|Worst|THEWOMANIN THE OFFICE WILL HAVE A MEETING SOON|0.10|
||Media|WER<br>n Deco|ded Se|ntences|WER|
|Target|was the boy in the bed feeling tired||Target|they had been planning their trip||
|Best|WAS THEBABYIN THE BED FEELINGTHREATENED|0.25|Best|MY FRIENDSHAD BEEN PLANNING THEIR TRIP|0.33|
|Median|WAS THE BOYONTHEBUSFEELINGUPSET|0.38|Median|THEY HAD BEENON VACATION FOR MONTHS|0.67|
|Worst|WERETHEMUSICIANSIN THEBANDFEELINGTHAT WAY|0.62|Worst|THEY HAD BEENAPART FOR YEARS|0.50|
|Target|did the chef cook the steak for thirty minutes||Target|does he not want a salad or soup||
|Best|DID THE CHEF COOK THE STEAK FORTHREE MONTHS|0.22|Best|DOES HE NOT WANT A SALAD[­] [­]|0.25|
|Median|DID THECUSTOMER CALLTHESTOREFOR THIRTY MINUTES|0.33|Median|DOES HE NOT WANT AREFILLORSIP|0.25|
|Worst|DID THEFISH INTHEAQUARIUM TASTE GOOD[­]|0.67|Worst|DIDHE NOT WANTTO BE ALONE[­]|0.62|
|Target|this fish will not survive in cold water||Target|many people used to drink milk for breakfast||
|Best|THEFISH WILL NOT SURVIVE INPOLLUTEDWATER|0.25|Best|MANY PEOPLE USED TO DRINK MILKWITHBREAKFAST|0.12|
|Median|THEFISH WILL NOT SURVIVE IN COLD WATER|0.12|Median|MANY PEOPLE USED TODISTRUST POLITICIANS[­] [­]|0.50|
|Worst|THE KIDSWILL NOTDRINK[­]COLDTEA|0.62|Worst|MANYMYPEOPLEBENEFITED FROM THE NEW POLICY[­]|0.88|
||Wors|WER<br>t Deco|ded Se|ntences|WER|
|Target|he never forgets to drink water after exercise||Target|am i not supposed to love my family members||
|Best|HE NEVERDRINKS COLD[­]WATER AFTER EXERCISE|0.38|Best|ARE THE SIBLINGS GOINGTOLIVE WITH THEIRFAMILY MEMBERS|0.78|
|Median|HEBELIEVES WORKERSTO DRINK WATER AFTER EXERCISE|0.25|Median|A GIRL ISNOTSMILING AT HER LOVEDFAMILY MEMBERS|0.78|
|Worst|THE ATHLETESNEVERSTOP TRAINING[­] [­] [­] [­]|1.00|Worst|WHERE CANIFIND AFFORDABLE SOLAR PANELS[­] [­] [­]|1.00|
|Target|are you standing next to a tall palm tree||Target|can i take a bike that has a flat tire||
|Best|ARE YOU STANDING NEXT TOYOUR SISTER NEXT WEEK|0.44|Best|CANSHE RIDEA BIKEAT SCHOOL[­] [­] [­]|0.70|
|Median|ARE YOU STANDING NEXT TO A TALL[­]TREE|0.11|Median|CAN I TAKE A BIKE THAT HAS AHELMET[­]|0.20|
|Worst|DOES YOUR SISTER ATTEND UNIVERSITYNEXTYEAR[­] [­] [­] [­|]<br>1.00|Worst|RESIST THE URGE TO EAT WHEN YOU ARE HUNGRY[­]|1.00|
|Target|can i join you because i love this game||Target|the algorithm used now will not be effective later||
|Best|CAN IMOVEYOU BECAUSE ILIVE NEARBY[­]|0.44|Best|THE ALGORITHMTHAT WEUSED[­]WILL NOT BE EFFECTIVE[­]|0.44|
|Median|CAN IPLAY[­] [­] [­] [­]THIS GAME|0.56|Median|THEELECTRICITY USER[­]WILL NOTUSE REACTIVE POWER|0.67|
|Worst|CAN[­] [­]YOUSEE YOUR REFLECTION IN THE MIRROR|0.89|Worst|THEWEATHER FORECAST SAYS ITWILL NOT BECOLD[­]|0.67|



##### **Figure S3 Decoded sentence examples across difficulty bands.** 

18 sentences decoded by Brain2Qwerty v2 for the **Best** , **Median** , and **Worst** subjects. Sentences are stratified by their mean Brain2Qwerty v2 WER, averaged across all repetitions across all 9 subjects, into three terciles. Six sentences randomly drawn from each: **Best Decoded Sentences** (bottom tercile, top row), **Median Decoded Sentences** (middle tercile, middle row), and **Worst Decoded Sentences** (top tercile, bottom row). Each prediction is rendered with per-word colour coding: correct words in black, substitutions / insertions in red, and deletions marked [-] in orange. Per-row WER is shown on the right. 

25 

### **.6 Contribution of the Neuro Tokens** 



<!-- Start of picture text -->
A Character Error Rate B Word Error Rate C Semantic Error Rate<br>** ** **<br>0.55 0.7 0.10<br>0.6<br>0.45<br>0.08<br>0.5<br>0.35<br>0.4<br>0.06<br>0.25<br>0.3<br>0.15 0.2 0.04<br>Brain2Qwerty + LLM Brain2Qwerty v2<br><!-- End of picture text -->

**Figure S4 Brain2Qwerty v2 is a neuroLLM, not a corrector of CTC predictions.** 

**A–C.** Per-subject Character ( **A** ), Word ( **B** ), and Semantic ( **C** ) Error Rate for two configurations of our LLM-based decoder that share the same Qwen3-0.6B backbone. Brain2Qwerty + LLM (grey) conditions the LLM only on the encoder’s predictions; Brain2Qwerty v2 (green) additionally conditions the LLM on the MEG-derived word embeddings (“Neuro Tokens”). Each pair of dots is one subject ( _n_ = 9); thin black lines connect the same subject across the two configurations. Black horizontal bars are cross-subject means, printed beside each bar. Brackets: two-sided paired Wilcoxon signed-rank, _∗∗ p <_ 0 _._ 01. 

A central question for an LLM-based decoder is whether the LLM is reading neural information or behaving as a corrector of the encoder’s text output. To distinguish these two regimes, we ablate the Neuro Tokens, the MEG-derived word embeddings produced by our CTC tokenizer and word projector, and condition the LLM only on the encoder’s predictions. We refer to this ablation as Brain2Qwerty + LLM. Brain2Qwerty v2 improves on every metric: Character Error Rate (0 _._ 34 vs. 0 _._ 38, Fig. S4 **A** ), Word Error Rate ( **B** : 0 _._ 43 vs. 0 _._ 49), and Semantic Error Rate ( **C** : 0 _._ 064 vs. 0 _._ 067). The gap is largest on Word Error Rate ( _−_ 5 _._ 6 pts absolute), indicating that the Neuro Tokens carry word-level information that the CTC text alone is missing. These results establish that Brain2Qwerty v2 is effectively modifying an LLM to decode directly from the neural signal. 

### **.7 Encoder importance for downstream accuracy** 

To check whether the Encoder is the bottleneck of the pipeline, we ran two experiments. First, we correlated Brain2Qwerty v2’s per-sentence WER and SemER with the upstream encoder CER. Both downstream metrics scale linearly with Encoder CER, with Pearson coefficients of 0.78 for WER and 0.68 for SemER (Fig. S5A,B): the better the keystroke predictions out of the encoder, the better the final decoded sentence. 

Because the upstream Encoder CER seems important, we compared three encoder architectures trained and tested on the same data: a Temporal Patch Transformer, inspired by Zhang et al. (2026) and first introduced in Feghhi et al. (2025); a BrainModule + Transformer (very similar to the Brain2Qwerty v1 architecture) and first introduced in Défossez et al. (2023); and the BrainModule + Conformer used in this paper. Both ablations result in significantly worse Encoder CER. Replacing the Conformer with a standard Transformer increases CER from 0.25 ( _±_ 0 _._ 03) to 0.28 ( _±_ 0 _._ 03) ( _p <_ 0 _._ 005), demonstrating that the Conformer’s interleaved convolutional and attention layers provide meaningful inductive bias for the local temporal structure of MEG signals. Further replacing the BrainModule with a Temporal Patch module increases CER to 0.37 ( _±_ 0 _._ 03) ( _p <_ 0 _._ 005), the worst performance of all variants. The BrainModule thus provides architectural priors that are particularly important for the low signal-to-noise MEG inputs. Together, these results establish that both architectural components contribute jointly to the quality of the MEG Encoder output and as a consequence that of the final decoded sentences. 

26 



<!-- Start of picture text -->
A WER B SemER C<br>0.6 **<br>** **<br>0.4<br>0.2<br>.37 .28 .25<br>0.0<br>0.00 0.25 0.50 0.75 1.00 0.00 0.05 0.10 Temp Patch BrainModule MEG<br>Brain2Qwerty v2 WER Brain2Qwerty v2 SemER Transformer Transformer Encoder<br>MEG Encoder CER<br><!-- End of picture text -->

**Figure S5 Encoder CER linearly predicts our model’s performance, and architecture choices set the encoder CER.** Y-axis is shared by the three panels and represents the MEG Encoder character error rate (CER) on the test set. **A.** Per-sentence Brain2Qwerty v2 word error rate (WER) versus MEG Encoder CER, averaged across subjects per unique sentence. The green line is a linear regression. **B.** Same as (A) with semantic error rate (SemER) on the x-axis. **C.** Per-subject MEG Encoder CER for three encoder architectures: Temporal Patch Transformer, BrainModule Transformer, and the MEG Encoder used in this paper. All three pairwise comparisons are significant (paired Wilcoxon, two-sided). 

27 

