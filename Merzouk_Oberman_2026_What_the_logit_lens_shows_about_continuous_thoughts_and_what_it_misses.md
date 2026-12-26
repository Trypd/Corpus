# What the logit lens shows about continuous thoughts, and what it misses

**Mohamed Amine Merzouk¹ ² and Adam Oberman¹ ²**

¹ Mila - Quebec AI Institute  
² McGill University

**Correspondence:** Mohamed Amine Merzouk, <mohamed-amine.merzouk@mila.quebec>

**Preprint:** December 10, 2026.

> **Conversion note:** This is a text-only Markdown transcription of the supplied 21-page PDF. The narrative, inline mathematical notation, five figure captions, all 18 tables, references, and appendices are retained. Graphical plot panels are not reproduced. Figure captions are collected after the references, and tables after the appendices. Numerical tables use monospaced text to preserve their multiple header levels and confidence intervals. Repeated page headers, page numbers, and line-wrap hyphenation have been removed.

## Abstract

Latent reasoning models such as Coconut, CODI and SIM-CoT reason in continuous hidden states instead of text, so overseeing their reasoning depends on tools that decode those states. A logit lens often decodes these thoughts as the numbers of a worked solution, but a readout shows what is available at a position, not what the model uses. We ask whether the number the lens reads is the one the answer is computed from, and whether the model carries it along the directions the lens reads. We transplant thoughts between two-step arithmetic problems in ten public checkpoints, from GPT-2 to Llama 3.1 8B, and in six retrained ones, and score whether the recipient applies its own next step to the transplanted number. The thoughts at the indices the lens reads carry a number to the answer, and where the lens and the annotated solution name different numbers, the answers a transplant moves mostly go to the lens’s. With the other thoughts kept, the public GPT-2 checkpoints need these thoughts; the Llama checkpoints use the number but can often answer without it. The lens’s directions are not needed to carry the number: removing them from a transplanted thought costs little in CODI GPT-2, Coconut GPT-2 and their retrained seeds. They are enough only at a larger scale: exchanged at the size at which two problems differ, they change what the lens reads far more often than they bring the answer to the new number. In Coconut GPT-2, thoughts whose top lens token is a separator carry the next operation. A lens readout can thus identify the value a thought holds, but the model does not need the lens’s directions to carry it, and an empty top-1 readout does not mean an empty thought.

## 1. Introduction

Latent reasoning models answer after a sequence of continuous thoughts: hidden states fed back as inputs in place of written reasoning steps (Hao et al., 2024; Shen et al., 2025; Wei et al., 2025). Without written steps a monitor has nothing to read, so oversight of such models depends on tools that decode the thoughts (Ferreira et al., 2026). A logit lens (nostalgebraist, 2020; Belrose et al., 2023) often decodes these thoughts as the numbers of a worked solution, and such readouts are the main evidence for what the models compute. A readout shows what is available at a position, not what the model uses. We ask whether the number the lens reads is the number the answer is computed from, and whether the model carries it along the directions the lens reads.

Readable often does not mean used: fine-tuned models answer logic tasks without their thoughts (Dilgren & Wiegreffe, 2026; Rizvi-Martel et al., 2026), and the lens signatures appear in control models that do not reason in latents (Aswal et al., 2026). On arithmetic the thoughts are used (Qiu et al., 2026), yet targeted edits of a decoded value rarely steer the answer (Cywiński et al., 2025; Bauer, 2026), and the one localised carrier reported in a CODI checkpoint did not recur in new training seeds (Ding et al., 2026). In standard transformers, a swap along an intermediate’s unembedding rows redirects answers far less often than one along Jacobian-lens directions (Zahedi et al., 2026; Gurnee et al., 2026). Three questions are open: whether the decoded number is the one used where it departs from the annotated solution, whether the lens’s own directions carry it, and whether the answers hold across checkpoints and training runs.

We transplant thoughts between two-step arithmetic problems in ten public checkpoints of Coconut, CODI and SIM-CoT, from GPT-2 to Llama 3.1 8B, and in six GPT-2 checkpoints we retrained from new seeds (Section 2). We score whether the recipient applies its own second step to the donor’s number. Up to five controls accompany each transplant. The problems come from MultiArith, SVAMP and GSM8k-Aug. We find:

- The lens reads the model’s number, not the annotation (Section 5). Where the two part and a transplant moves the answer, the answer mostly goes to the lens-read number. In five Llama checkpoints, of two donors that share the recipient’s annotated first result, the one whose lens reads something else changes the answer 3.5 to 23.3 points more often, and 56 to 76% of the answers changed by a donor whose lens reads another number are the recipient’s step applied to that number. In three retrained Coconut GPT-2 seeds, donors whose lens reads another number pass on that number in 52.9% to 67.9% of pairs and their annotated one in at most 5.1%. In one checkpoint on MultiArith, donors whose lens ranks the annotated number second to fifth pass on the annotated one.

- The lens’s directions are not needed to carry the number, and are enough only at a larger scale (Section 6). In CODI-GPT2 and three retrained seeds, removing from the donor’s thoughts the plane along which the lens tells the two numbers apart costs 4.8 to 6.0 points of adoption; in Coconut-GPT2 and its seeds, removing the component along the lens-read token’s embedding costs at most 1.7. Exchanging only the plane’s component makes the lens read the donor’s number in 86.2% to 93.2% of pairs and brings the answer to the target in 11.0% to 13.8%. Larger edits along the same directions do carry the number: in Coconut-GPT2 the lens-read token’s embedding, at the norm of a thought, gives the target in 68.0% of pairs. The mean thought of the problems whose lens reads the donor’s number carries it too.

- The thought at a lens-read index carries the value (Section 3). A donor’s thoughts there set the number the answer computes with in every GPT-2 checkpoint, public or retrained, and in the five CODI-style Llama checkpoints, in 70.6% to 87.1% of MultiArith pairs against at most 5.2% for any control (72.2% to 82.4% without selecting recipients by the lens); Coconut-1B adopts less often. With the other thoughts kept, the public GPT-2 checkpoints need these thoughts: replacing them loses 14.6 to 70.5 points more answers than replacing others (Section 4). The Llama checkpoints can often answer without the value: with every thought hidden they still solve 33.0% to 86.8% of the problems they otherwise solve.

- Thoughts with an empty top-1 reading carry the next operation (Section 7). In Coconut-GPT2 the lens’s top token is a separator at index 3 of every problem it solves, and the operation’s operand is among its top five in 94.4%. Transplanting that thought makes the lens at the next index read the donor’s second step applied to the recipient’s own first result in 35.8% of pairs, and the answer takes that value in 17.7%. In retrained seeds the same role falls on whichever thought precedes the index that reads the second result, and that index moves with retraining.

Monitors of latent reasoning read the thoughts with probes or through a logit lens (Ramjee, 2026; Ferreira et al., 2026). Our results support the lens as a reader of which value a thought holds, even where the model departs from the annotated solution. Its directions are not the whole of how the model holds that value: they can be removed at little cost, and an exchange along them at the size at which two problems differ rarely brings the answer to the new value. The top-1 reading also misses content at thoughts it reads as empty, and at Llama scale the answer often does not need the thoughts. Section 8 states the scope of these results.

## 2. Setup

**Models.** A latent reasoning model answers a question after a fixed number of continuous thoughts: positions whose input is not a token embedding but a vector computed at the position before. Coconut (Hao et al., 2024) feeds the final-layer hidden state forward unchanged. CODI (Shen et al., 2025) passes it through a learned projection and trains the thoughts by self-distillation from a chain-of-thought teacher. SIM-CoT (Wei et al., 2025) adds to either recipe a training-time decoder that must regenerate step $k$ from thought $k$. We study ten public checkpoints of these recipes, from GPT-2 to Llama 3.1 8B, all trained by their authors on GSM8k-Aug (Deng et al., 2023): GSM8K-style problems generated by GPT-4 from GSM8K’s training problems, with solutions written as chains of equations. We name a checkpoint by its recipe and size, as in CODI-GPT2 or SIM-CoT-3B; two public CODI checkpoints of Llama 3.2 1B are told apart by the first letter of their repository, CODI-1B<sup>z</sup> and CODI-1B<sup>c</sup>. Table 1 in Appendix A gives each name’s repository. To separate a recipe from one training run, we retrained CODI-GPT2 and Coconut-GPT2 from three new seeds each with the authors’ code; Appendix A says where our runs depart from theirs and gives their accuracy, which is close to the public checkpoints’.

**Thoughts and the lens.** We index the thought positions from $0$, the start-of-thought token. $h_{k}$ is the final-layer state at index $k$, after the final layer norm, and $x_{k}$ is the vector that index $k$ feeds forward as the input of index $k +1$: $x_{k} = h_{k}$ in Coconut and $x_{k} = \operatorname{proj}(h_{k})$ in CODI. The logit lens (nostalgebraist, 2020; Belrose et al., 2023) applies the unembedding to $h_{k}$; we say that the lens reads a token at index $k$ when that token is its top-1 output there. In every checkpoint the lens reads numbers at some indices and format tokens at others. For each checkpoint we fix a set $S$ of lens-read indices, those where the lens reads the problem’s first intermediate result (Table 1; Appendix B says how $S$ is chosen in the Llama checkpoints). The other indices serve as control indices. All inference is unpadded, since left padding changes many of CODI-GPT2’s answers (Appendix C).

**Problems and pairs.** We use two-step arithmetic problems whose annotated chain is $a \circ b = r_{1}$ followed by $r_{1} \circ ^{\prime} c = r_{2}$, with $r_{1}$ a single token that step two uses once. A checkpoint’s pool is the set of such problems it answers correctly. Each pool member serves as a recipient and is paired with up to four different donors from the pool, whose number differs from its first result, and with up to three same-number donors, whose number equals it while their question and answer differ. What a donor’s number is depends on the checkpoint (Table 1). In CODI-GPT2, Coconut-GPT2 and their retrained seeds it is the number the donor’s own lens reads at $S$, and only pool members whose lens reads a number there serve as donors. For most of them that number is their annotated first result; Sections 3 and 5 take up the others. In every other checkpoint a donor’s number is its annotated first result.

**The transplant and the own-step score.** A transplant at an index set $I$ reruns the recipient with $x_{k}$ replaced by the donor’s for $k \in I$; everything computed after a replaced vector, later thoughts included, is recomputed. The own-step target is the recipient’s own second step applied to the donor’s number, $n^{\mathrm{donor}} \circ ^{\prime} c$, and a pair counts as adopted when the answer equals it. Pairs are drawn so that the target differs from both problems’ answers and first results. Adoption therefore requires that the transplanted vectors supply a number and that the recipient compute with it. In the Llama checkpoints we also use a narrower intervention, which changes what the answer reads at one thought position and recomputes nothing: at an entry position, a thought position that the answer needs to attend to, we swap in the donor’s keys and values (Appendix B). To hide a position is to block the answer’s attention to it.

**Controls.** Up to five controls accompany a transplant at $S$. (i) Control indices: the donor’s vectors at as many indices outside $S$. (ii) Noise, in the Llama checkpoints: Gaussian vectors with the norm of the donor’s vectors at $S$, which tests whether damage at $S$ suffices. (iii) Same-number donors: a transplant at $S$ from a donor whose number is the recipient’s own first result, scored as moved when the answer changes at all; if anything in the donor’s vectors other than that number moved answers, these donors would move them too. (iv) Chance: each transplanted run scored against the targets of the recipient’s other donors. (v) Edited question: the recipient’s question rewritten so that its own first result becomes the donor’s number, as a reference rate.

**Selection.** A recipient is lens-selected when its own lens reads its first result at every index of $S$ (in SIM-CoT-CODI-GPT2, whose $S$ has five indices, at three or more of them, in recipient and donor). Our main rates are for lens-selected recipients, the problems for which the lens says where the value is. Choosing recipients by the lens could by itself favour the lens, so we also give the rate over all correctly answered recipients; where the donor’s number is lens-read, the donors of those pairs are still chosen by the lens.

**Data.** GSM8k-Aug’s test and validation problems were split once, by index, into a development half, on which we chose $S$ and designed the tests, and a held-out half. MultiArith (Roy & Roth, 2015), with each problem’s equation taken from MAWPS (Koncel-Kedziorski et al., 2016), and SVAMP (Patel et al., 2021) supply two-step problems that no checkpoint was trained on. Some tests use GSM8k-Aug training problems, and we say so where they do.

**Intervals.** All intervals are 95% percentile intervals from 2,000 bootstrap resamples of problems. A problem drawn $m$ times counts $m$-fold in every role it plays, so a pair is weighted by the product of its recipient’s and its donor’s counts. Differences between arms are taken within a resample.

## 3. The lens-read thought carries the value

In every GPT-2 checkpoint and every CODI-style Llama checkpoint, a donor’s vectors at the lens-read indices make the recipient compute its own second step on the donor’s number more often than any control does, in most cases by a wide margin (Figure 1). The rate is higher for lens-selected recipients and depends on the data set.

**CODI GPT-2.** In CODI-GPT2 the lens reads the first result at the even thought indices and at no odd one, and $S = \{0, 2, 4\}$. Of the 461 two-step MultiArith problems it answers correctly, 329 are lens-selected. With a different donor’s $x_{0}$, $x_{2}$ and $x_{4}$ these recipients give the own-step target in 94.3% [91.3, 96.6] of 1,316 pairs. The target here is built on the number the donor’s lens reads (Section 2), which is the annotated first result for all but 15 of the 344 donors; scored on the annotated first result, the same runs adopt in 89.4%. The donor’s vectors at the odd indices give the target in 0.15%, same-number donors leave the answer unchanged in 99.5%, and the edited question reaches the target in 95.4%, about as often as the transplant. Unselected recipients adopt in 44.7% [35.4, 53.9], and all correctly answered recipients in 80.1% [75.7, 83.8]. The result is not one run’s: three checkpoints retrained from new seeds adopt in 91.7% to 95.2% of lens-selected pairs (88.6% to 93.1% on the annotated target; Table 3), against at most 0.43% for the odd indices. On the GSM8k-Aug held-out half CODI-GPT2 adopts in 79.0% [69.0, 88.3] of 295 lens-selected pairs (74.2% on the annotated target), and same-number donors leave the answer unchanged in 94.9%.

**Coconut GPT-2.** In Coconut-GPT2 the lens reads the first result at one index, $S = \{1\}$. On the GSM8k-Aug held-out half, a different donor’s $x_{1}$ alone gives the own-step target in 69.6% [59.1, 79.2] of 369 pairs for lens-selected recipients, against 0.27% for $x_{3}$; same-number donors leave the answer unchanged in 93.0%. Here too the target is built on the donor’s lens-read number, and more donors’ lens parts from the annotation (19 of 113): scored on the annotated first result the rate is 59.3%. Unselected recipients adopt in 5.0% (4 of 80 pairs). Retraining reproduces the result: three checkpoints retrained from new seeds adopt in 62.7% to 68.3% of pairs on the same half, each inside the public checkpoint’s interval (50.7% to 58.0% on the annotated target), against at most 0.58% for $x_{3}$. Section 5 returns to the gap between the two scores.

**A second checkpoint of each recipe.** Which indices carry the value is a property of the checkpoint. In SIM-CoT-CODI-GPT2, $S = \{0, 2, 3, 4, 5\}$: over all correctly answered MultiArith recipients, a different donor’s vectors at $S$ give the own-step target in 86.0% [82.2, 89.7] of 1,832 pairs (92.4% lens-selected, 69.5% the others), against 0.16% for index 1 and 18.0% [14.6, 21.6] for the even triple that suffices in CODI-GPT2. In SIM-CoT-Coconut-GPT2, which has ten thoughts, $S = \{1\}$ again: a different donor’s $x_{1}$ gives lens-selected recipients the target in 85.0% [80.9, 88.8] of 1,692 MultiArith pairs and 63.9% [52.3, 74.3] of 402 held-out pairs, against 0.06% and 0.00% for $x_{4}$.

**Llama.** We ran the same transplant at $S$, with the question visible and nothing hidden, in the six Llama checkpoints. On one third of the two-step MultiArith problems the five CODI-style checkpoints give the own-step target in 70.6% to 87.1% of pairs with lens-selected recipients and in 72.2% to 82.4% with all recipients, and no control exceeds 5.2% in any checkpoint (Figure 1). Coconut-1B adopts in 27.5% [20.8, 34.8] of lens-selected pairs, 43.0 to 59.6 points less than the CODI-style checkpoints.

On two other sets of two-step problems the same transplant is adopted less often. On the development half of GSM8k-Aug the five CODI-style checkpoints adopt in 26.6% to 55.0% of pairs with all recipients (29.5% to 65.3% lens-selected) and Coconut-1B in 4.1%. On SVAMP the five adopt in 38.5% to 60.1% of lens-selected pairs and Coconut-1B in 7.9%. There the same-number donors are not inert: they change the answer in 7.1% to 24.4% of pairs. Adoption exceeds that rate in each of the five checkpoints, and every other control by at least 27.6 points at the lower end of its interval. Section 5 traces those answers to donors whose lens does not read the annotated first result.

**Llama: what the answer reads at one position.** A narrower test leaves the recipient’s thoughts as they are and replaces only what its answer reads at one entry position (Section 2), with the keys and values of a donor whose lens reads its own first result there. On a second, disjoint third of MultiArith, with the question visible and the other entry positions hidden, this single swap raises own-step-target answers over no swap by 87.8 points [81.9, 92.6] at entry position $1$ of SIM-CoT-1B, by 70.0 [61.9, 77.5] at position $4$ of SIM-CoT-3B, and by 75.7 [68.0, 82.7] at position $2$ of CODI-1B<sup>c</sup>. The same swap at a control position gains at most 0.2 points. With nothing hidden the first gain is 86.5 [80.5, 91.6]. One position is therefore enough for the answer to take the donor’s value. The second entry position of SIM-CoT-1B, position $3$, gains 11.9 [5.9, 19.4], but its test starts from a disturbed answer: with position $1$ hidden, only 29.0% of recipients still give their own answer before any swap (Table 5 has each position’s pairs and donors).

## 4. Does the answer need the lens-read vectors?

A transplant shows that the vectors at $S$ can set the value the answer uses, not that the answer needs them. To test that, we replaced a recipient’s own vectors with ones that hold none of its content: zeros, the mean of the pool’s vectors at the same index, or Gaussian noise of the same norm, at $S$ and at as many control indices (Figure 2).

**GPT-2.** On the two-step SVAMP problems that each of the four public GPT-2 checkpoints answers correctly, with the question visible and every other vector kept, replacing the vectors at $S$ loses the correct answer more often than replacing as many others, in all four checkpoints and with all three replacements. The difference is 14.6 to 70.5 points over the twelve cells (Table 7); the smallest is zeros in SIM-CoT-CODI-GPT2, 14.6 [4.8, 24.6]. In that checkpoint $S$ has five of the six indices, so each comparison set shares four indices with $S$ and the contrast is one lens-read vector against $x_{1}$. Replacing the other vectors is not free either: a control set costs up to 61.2 points in SIM-CoT-CODI-GPT2, and only in SIM-CoT-Coconut-GPT2 do all cost at most 2.2. The difference also depends on keeping the other vectors. When the thoughts after a replaced vector are recomputed, zeros cost no more at $S$ than elsewhere in the two CODI checkpoints (-1.9 [-5.7, 1.9] and 3.6 [-5.8, 12.3] points), nor does noise in SIM-CoT-CODI-GPT2; the other replacements, and every one in the two Coconut checkpoints, keep their difference. With the other vectors kept, then, the GPT-2 checkpoints need the content of the lens-read vectors more than that of the other thoughts; which number the answer takes from them is shown by Section 3, not by this test.

**Llama.** In the Llama checkpoints we hid the question from the answer, so that the answer can only report what the thoughts supply, and scored answers that give the recipient’s first result. Replacing the vectors at $S$ with the pool mean lowers such answers by 16.9 to 39.1 points more than the same mean at control indices, in all five CODI-style checkpoints. The mean is not an empty vector, though: it brings a number of its own, and with it SIM-CoT-8B answers 13 for 78 of 162 recipients. In CODI-1B<sup>z</sup> and SIM-CoT-1B its cost rests on index $0$: the mean lowers first-result answers by 13.1 and 18.9 points at $S$, and by $-4.6$ and 2.8 at $S$ without index $0$. Noise and zeros bring no number. Noise at $S$ costs more than at the control indices in 4 of the five checkpoints, by 9.1 to 26.1 points (SIM-CoT-3B: $-1.5$). Zeros do so in 2, SIM-CoT-3B and SIM-CoT-8B, by 8.9 and 18.5 points; in the other three the difference is $-3.7$ to 1.5. A likely reason for the small effect of zeros is that the thoughts after a replaced vector are recomputed with the question in view, and can compute the value again.

**Two redundant carriers.** To close that route we hid the question from the thoughts as well and kept every vector that was not replaced. In CODI-1B<sup>c</sup>, where $S = \{1, 4\}$, zeroing $x_{1}$ and $x_{4}$ together then lowers first-result answers by 38.4 points [32.4, 44.1] more than zeroing a pair of control vectors, on 383 GSM8k-Aug training problems. Zeroing either vector alone costs nothing ($-2.1$ and $-3.7$ points). The two lens-read vectors each carry the first result, and the answer needs one of them. We ran this pair test in three checkpoints and found such a pair only here: in SIM-CoT-3B no pair within $S$ behaves so, by a narrow margin, and in SIM-CoT-8B the test leaves the question open.

**Answers without thoughts.** The Llama checkpoints depend on their thoughts less than this suggests. With every thought hidden from the answer, the question visible and the answer’s format forced, so that it cannot write the chain out first, the six checkpoints still solve 33.0% to 86.8% of the two-step problems they solve on the development half of GSM8k-Aug, and 5 of them more than half. Coconut-1B solves the most, 86.8% [80.9, 92.1], and adopts a transplanted value least often (Section 3). The value at $S$ is thus used when it is there, but the answer can often be reached from the question alone.

## 5. It is the model’s number, not the annotation

The annotated chain says what a problem’s first result should be, and a model need not compute it. Where a donor’s lens reads another number than its annotated first result, a transplant passes on the lens-read number far more often than the annotated one (Figure 3): in half or more of such pairs in GPT-2 checkpoints of both recipes and their retrained seeds, and in most of the minority of answers that such a donor changes in five Llama checkpoints. One data set and one group of donors behave differently, and we give both.

**Same annotation, different lens reading.** In each of the five CODI-style Llama checkpoints we paired 250 lens-selected recipients with same-number donors of two kinds, sorted by the donors’ own unpatched runs: agreeing donors, whose lens reads the shared first result at every index of $S$, and disagreeing donors, whose lens reads something else at some index (two-step GSM8k-Aug training problems, question visible; every recipient has donors of both kinds, so common first results are over-represented). A transplant at $S$ from an agreeing donor changes the answer in 0.2% to 1.0% of pairs, and one from a disagreeing donor in $+$3.5 to $+$23.3 points more (Figure 3a, Table 14); the two smallest differences are $+$3.5 [0.4, 7.3] in CODI-1B<sup>z</sup> and $+$4.0 [0.9, 8.0] in SIM-CoT-3B. Where a disagreeing donor’s lens reads another number at $S$, the answer is the recipient’s second step applied to that number in 6.0% to 22.0% of pairs, which is 56 to 76% of the changed answers; the donor’s own answer and the target of another donor’s lens-read number appear in at most 1.0% and 0.1%. Most pairs of either kind keep the recipient’s answer, so the result is about where the moved answers go. The same-number control of Section 2, then, moves answers through donors whose lens disagrees with their annotation.

GPT-2: the transplants of Section 3. In CODI-GPT2, Coconut-GPT2 and their seeds the target of Section 3 is built on the donor’s lens-read number, so those transplants already hold the comparison (Table 15). In CODI-GPT2 on MultiArith, the 66 pairs of the 15 donors whose lens reads another number than their annotated first result apply the recipient’s second step to the lens-read number in 98.5% and, where the annotated number yields a different usable target, to it in 0 of 36. In Coconut-GPT2 on the GSM8k-Aug held-out half the 68 pairs of 18 such donors give 57.4% [31.6, 82.5] and 1.8%; the seeds of each recipe behave alike. These pairs are the gap between the two scores of Section 3.

**GPT-2: donors sorted by their own lens.** SIM-CoT-Coconut-GPT2 carries the first result in $x_{1}$ (Section 3), with the annotated first result as the donor’s number. Split by the donor’s own lens at $h_{1}$, adoption on the GSM8k-Aug held-out half is 74.3% [62.8, 84.6] from donors whose lens reads their annotated first result and 11.9% [0.0, 32.8] from the 20 whose lens does not; on MultiArith, 88.5% and 30.1% [9.9, 54.2] (25 donors). Where such a donor’s lens reads another number, the held-out answer applies the recipient’s second step to that number in 57.1% [29.4, 86.4] of 49 pairs and to the annotated first result in 6.1%. On MultiArith the two are close, 53.7% of 67 pairs against 40.3%, a difference of $+$13.4 points [-38.2, 66.1].

The lens rank of the annotated first result separates the two outcomes (Table 16). Donors whose first result is outside the lens’s top five, and whose top-1 is another combination of the question’s numbers, pass on the lens-read number in 72.4% [51.9, 90.9] of held-out pairs, 91.9% of MultiArith pairs and 65.3% of pairs with donors from GSM8k-Aug training problems, and the annotated one in 0.0%, 0.0% and 0.3%. For donors whose first result sits at rank two to five the sets differ. The lens-read number is taken in 48.6% of held-out pairs and 43.0% with training donors, against 6.9% and 10.0% for the annotated one; on MultiArith it is the annotated one that is taken, in 77.5% of pairs against 6.7% (9 donors). The top-1 readout thus names the number the answer takes when the annotated one is far down the lens’s ranking, and not always when it is just below the top.

The same split appears in Coconut-GPT2 on the GSM8k-Aug development half: donors whose lens reads their first result are adopted in 76.2% of pairs, and the others pass on their lens-read number in 55.8% [39.0, 72.6] and their annotated first result in 5.3%. Its three retrained seeds give 52.9% to 67.9% for the lens-read number, against 1.2% to 5.1% for the annotated one and at most 1.9% after a control transplant of $x_{3}$.

**Single entry positions in Llama.** The same holds for what the answer reads at one position. In the four CODI-style Llama checkpoints of 1B and 3B we swapped a donor’s keys and values into one entry position, for donors whose lens reads at that position’s input a number outside their own annotated chain (GSM8k-Aug held-out half). With the question and the other entry positions hidden, so that the answer can only report a number, it gives that number in more pairs than without the swap at each of the 9 entry positions, by 44.0 to 61.7 points (Figure 3c). The donors are few, 8 to 22 per position, and the transfer is bimodal: some pass their number on in nearly all their pairs and others in almost none. With the question visible, at three positions with MultiArith recipients, answers that apply the recipient’s second step to the outside number gain $+$18.5 to $+$59.8 points over no swap, and the same donors’ annotated first result at most 3.8. The top-1 does not always name what is passed on: at entry position $1$ of SIM-CoT-3B, where it mostly reads another number of the donor’s chain, the swap raises answers that give the donor’s first result by 30.6 points. Appendix G gives each position, the controls and what the outside numbers are.

## 6. The lens’s directions are not needed, and suffice only at a larger scale

A natural account of Section 3 is that the model writes the number along the unembedding directions the lens projects onto. The directions are not needed: removing them from a donor’s vector costs little, in CODI and Coconut checkpoints of GPT-2 and in their retrained seeds. Whether they are enough depends on scale: exchanged at the size at which two problems differ along them, they change what the lens reads far more often than they bring the answer to the target (Figure 4), and larger edits along them do carry the number.

**The lens plane.** Take a pair with first results $n_{d}$ (donor) and $n_{r}$ (recipient). At each index of $S = \{0, 2, 4\}$, the pair’s lens plane is spanned by the two differences of unembedding rows between $n_{d}$ and $n_{r}$, written with and without a leading space. Removed: the donor’s $h_{k}$ without its component in that plane, so that the lens scores the two numbers equally, projected and transplanted as in Section 3. Alone: the recipient’s own $h_{k}$ with only that component replaced by the donor’s. Both tests use the lens-selected MultiArith pairs of Section 3.

**The lens plane is not needed.** In CODI-GPT2, the donor’s vectors with the lens plane removed give the own-step target in 89.5% [85.6, 92.8] of 1,316 pairs, against 94.3% [91.6, 96.7] for the whole vectors: a paired drop of 4.8 points [2.6, 7.6], and of 4.8 to 6.0 points in the three retrained seeds (Table 10). Removing an unrelated pair’s lens plane at the same size leaves 91.8%, so the pair’s own plane costs $-2.3$ points [-4.9, 0.1] more. Not needed is not unused: reflecting the component leaves 43.1%. A random direction and an unrelated pair’s lens plane, each moved as far as the reflection moves the vectors, leave 88.8% and 64.5%, so a good part of that cost comes with any shift of this size among number-token directions.

**Coconut: the lens-read token’s embedding.** GPT-2 ties its input embedding to its unembedding, so in Coconut-GPT2 the embedding of the token the donor’s lens reads at index $1$ is the lens’s direction for that token. The donor’s $x_{1}$ without its component along it gives the own-step target as often as the whole vector: over the public checkpoint and the three seeds the drop is $-0.6$ to 1.7 points on the held-out pairs of Section 3 (Table 11). At another scale the same direction is enough: the embedding alone, scaled to the norm of $x_{1}$ and fed in its place, gives the target in 68.0% [57.7, 77.4] of pairs, against 69.6% for the donor’s vector, and in 59.8% to 66.3% in the seeds.

**The lens plane alone, at its own size.** In CODI-GPT2, exchanging only the lens-plane component makes the lens read the donor’s number at all three indices in 86.2% [82.6, 89.4] of pairs. The answer changes in 44.8%: it gives the own-step target in 13.8% [10.5, 17.6] and another number in 30.9%, and in 49.1% of pairs the lens reads the donor’s number while the recipient’s answer stands. A random direction exchanged at the same size leaves 96.0% of answers unchanged. The seeds agree (Table 10): over the four checkpoints the target is given in 11.0% to 13.8% of pairs, more often where the recipient’s second step is a division (26.0% against 6.4% in CODI-GPT2).

**Larger shifts and a wider subspace.** Beyond that size the lens’s directions do drive the answer (CODI-GPT2, development half of GSM8k-Aug; Table 12). Shifting the recipient’s states along the two numbers’ unembedding rows by the smallest amount that exchanges their logits gives the target in 3.7% of 431 pairs. Shifts two to six times as large give it in 69.1% to 80.3%, against at most 0.2% for a random direction, and a shift of three times that length along two other numbers’ rows brings the answer to its own target in 14.8%. The donor’s component in the top $64$ principal directions of the number tokens’ unembedding rows, put into the recipient’s states, gives the target in 25.4% of 303 pairs, against 0.0% for a random subspace of that dimension and 80.2% for the donor’s whole vectors. Setting that component of the donor’s states to the pool mean leaves 50.2%, about as much as a random subspace whose removal moves the fed-forward vectors as far (51.5%). These edits exceed the range in which two problems differ or move many directions at once; they show that the answer can be driven along the lens’s directions, not that the number is held there in an ordinary run.

**A direction that does carry the number.** The lens also supplies a description that carries the number at its own size: not its unembedding rows, but the mean vector of the problems in which it reads a given number. The class mean $c_{n}$ of a number $n$ at an index is the mean of $x_{k}$ over the other correctly answered problems whose lens reads $n$ there. In CODI-GPT2, on the GSM8k-Aug held-out half with lens-selected recipients, the class means of the donor’s number at $S$ give the own-step target in 83.6% [69.0, 95.2] of the 116 pairs with a class of at least two problems at every index, against 81.0% for the donor’s own vectors. The difference between two problems’ vectors points along the difference of their numbers’ class means (mean cosine 0.88 [0.86, 0.90]; partly by construction, since the lens defines the classes), and moving along that direction moves the answer. In retrained seed 1, moving the recipient’s vectors by 0.55 to 0.65 of the class-mean difference gives the target in 36.9% of 759 runs, against 14.8% for a random direction at the same position along the line between the two problems’ vectors and the same distance from it (difference 22.1 points [15.1, 30.4]). A mismatched class-mean direction and the point on the line do about as well as the random direction, and CODI-GPT2 gives 47.2% against 20.9% (Table 13). The classes are built from both halves of GSM8k-Aug, and the test does not separate a move towards the donor’s class mean from a move away from the recipient’s.

## 7. Thoughts with an empty top-1 reading carry the next operation

**One thought carries the second step.** In Coconut-GPT2 the lens reads the first result at index 1 and the second at index 4. At the other four indices its top token is the separator `###` or end-of-text in at least 93.7% of the 414 two-step MultiArith problems the checkpoint answers correctly, and at index 3 it is `###` in all of them. We paired these problems so that donor and recipient differ in their second step and have first results within a factor of two, and transplanted $x_{3}$ alone. The lens at $h_{4}$ then reads the donor’s second step applied to the recipient’s own first result in 35.8% [30.0, 41.7] of 1,453 pairs (a third problem’s step: 0.6%). When $h_{4}$ is fed forward and the last thought is kept, the answer is that value in 17.7% [13.6, 22.0] of pairs, and in 7.8% when the last thought is recomputed too. A thought whose top-1 reading is a separator thus holds the operation that the next position applies. Below the top token the lens is not blind to it: at index 3 the second step’s operand is among its top five tokens in 94.4% of these problems (at rank two in 78.5%), and at index 2 the step’s operator in 55.8%.

**The carrier moves with the layout.** Which index holds the second result depends on the training run. Of three retrained seeds, seed 1 reads it at index 4 like the public checkpoint; seeds 2 and 3 read it at index 3 (seed 2 in only 31.1% to 42.5% of problems) and never at index 4. Seeds 2 and 3 also share a training set-up that differs from seed 1’s (Appendix A), so the seed and the set-up are not separated. In each checkpoint the step travels in the thought before that index, $x_{3}$ or $x_{2}$, which the lens reads as a format token in at least 88.2% of problems. Transplanting it makes the lens at the next index read the donor’s step in 25.1% to 35.8% of pairs in the public checkpoint and seed 1, 13.7% to 17.9% in seed 3 and 4.9% to 7.6% in seed 2, on MultiArith and the development half of GSM8k-Aug (Figure 5). No other transplanted thought gives more than 0.6%, in part by construction: the lens reads a second result only at the index after the carrier. SIM-CoT-Coconut-GPT2 reads the second result at index 3, and $x_{2}$ carries the step (44.1% [34.2, 54.5] of 546 development-half pairs). There the lens does not read the carrier as empty: its top token at index 2 is the second step’s operand in 36.2% of problems and its operator in 30.0%, and one of the problem’s results in 2.5%. These rates locate the carrier in each checkpoint; for how often the step transfers, the public checkpoint’s MultiArith rates above are the ones to rely on.

**The answer follows less often than the lens.** With the next state fed forward and the later thoughts kept, the answer takes the donor’s step in 15.8% to 17.7% of pairs in the public checkpoint and seed 1, and in 3.4% to 5.0% in seeds 2 and 3. The lens at the next index thus does not say how often the answer follows, and that rate differs between training runs of one recipe (Appendix H).

## 8. Scope and limits

**What is tested.** All tests use correctly answered two-step problems with a single-token first result. Three-step chains appear only in Appendix D, on four Llama checkpoints, where the answer continues from the donor’s value in 0.0% to 45.7% of pairs over 8 cells. The lens fixes $S$, selects the recipients of our main rates, sorts same-number donors into agreeing and disagreeing ones, and defines the class means. In CODI-GPT2, Coconut-GPT2 and their retrained seeds it also chooses the donors and supplies the number the target is built on (Section 2). Lens-selected rates may therefore favour the lens; Section 3 also gives the rates for all recipients and for the annotated target. We did not sort donors by a criterion that ignores the lens, such as their unpatched answers, so Section 5 shows that the lens predicts which donors move the answer, not that it beats such a criterion.

**Data sets.** The Llama transplant is adopted far more often on MultiArith than on GSM8k-Aug’s development half or on SVAMP (Section 3). No measured property of the problems or pairs accounts for the gap, and crossing the first two data sets shows that donors and recipients both carry it; we report rates per data set. MultiArith’s problems follow a few templates, so intervals that resample them as independent are too narrow for problems outside those templates, and every interval takes the drawn pairing of donors as given. Ranges over checkpoints are minima and maxima, with no correction for the number of tests; the small contrasts (the lens plane alone, the smallest differences between agreeing and disagreeing donors, the pair test in SIM-CoT-3B) are the ones this could change. We report no test on a fresh set of unseen problems, so which rate is typical is open, and some tests use GSM8k-Aug training problems, whose rates need not hold on unseen ones: the agreeing and disagreeing Llama donors, the donors of the question-visible entry-position swap, and the Llama removal tests that hide the question from the thoughts.

**Need at Llama scale.** The Llama checkpoints use the value at $S$ but often do not need it (Section 4): they solve many problems with every thought hidden, zeros at $S$ cost more than at control indices in 2 of the five CODI-style checkpoints (noise in 4), and with the question hidden from the thoughts too a clear need appears only for one redundant pair in CODI-1B<sup>c</sup>. At this scale we show which value the answer takes from the thoughts, not that it needs them.

**Directions and empty thoughts.** That the lens’s directions are not needed is shown for one pair’s plane in CODI-GPT2 and its retrained seeds, for one token’s embedding in Coconut-GPT2 and its seeds, and at Llama scale in a single test (CODI-1B<sup>c</sup>, training problems), where projecting the lens’s number rows out of the lens-read vectors leaves the answer unchanged (Appendix E). The one wider removal in a GPT-2 checkpoint costs as much as a random removal of its size. Whether the directions are enough depends on the size of the edit, and the larger sizes were tested in CODI-GPT2 on one data set. On MultiArith the exchange was not run along an unrelated pair’s plane, so the answers it moves to another number may follow any edit of that size among number-token directions. An empty top-1 reading hides the next operation at full strength only in Coconut-GPT2, where the lens’s top five mostly name its operand; in the retrained seeds the carrier moves and the answer follows less often than the lens.

## 9. Related work

**Readouts of continuous thoughts.** The intermediate results of arithmetic problems decode at particular thoughts of CODI and Coconut models (Shen et al., 2025; Dilgren & Wiegreffe, 2026; Cywiński et al., 2025), and SIM-CoT trains a decoder that verbalises each thought (Wei et al., 2025). Readability is weak evidence of use (Section 1); answers are even readable from chains whose deletion changes nothing (Qiu et al., 2026).

**Interventions on thoughts.** On arithmetic, replacing every thought with another problem’s costs accuracy (Qiu et al., 2026), but targeted edits rarely move the answer: patching a decoded value steers a CODI Llama model to the implied answer in about a tenth of cases (Cywiński et al., 2025), and in an 8B CODI model transplanted thought vectors seldom transfer the donor’s answer (Bauer, 2026). In a three-layer CODI model trained on a synthetic modular task, the activations of a prompt with another intermediate state flip the answer to the donor’s in most cases at the first two thoughts and in almost none at the last two (Liang & Pan, 2026). Closest to ours, Ding et al. (2026) transplant cached values in a CODI GPT-2 checkpoint, score an answer that combines the source’s intermediate with the recipient’s own step, and find that their localised carrier does not recur in three new seeds; Brauer et al. (2026) find that, with prompted filler tokens in frontier models, the positions where a lens decodes a value carry a cache transplant’s effect. None of these asks whether the number that transfers is the lens-read or the annotated one (Section 5), and our transplants carry the value in each retrained seed of CODI and of Coconut.

**Directions.** In standard transformers, swapping an intermediate along Jacobian-lens directions redirects two-hop answers in more than half of trials in Claude models (Gurnee et al., 2026) and in nearly all in Gemma-3-4B, where a swap along the entity’s unembedding rows, the logit lens’s directions, redirects far fewer (Zahedi et al., 2026). Gurnee et al. (2026) also project their lens’s top directions out, which drives two-hop accuracy to near zero, with a random-direction control. Our removal is of the logit lens’s directions for the one value in question, in continuous thoughts, with a control of the same size and in retrained seeds, and it costs little (Section 6); Zahedi et al. (2026) report no removal. Our exchange at the size of a pair’s difference is the logit-lens side of their contrast. What carries a value can instead be a class-mean subspace (Merin, 2026) or one defined by the loss gradient, whose ablation costs about as much as removing the thoughts in Coconut GPT-2 but not in Coconut on Llama 3.2 1B (Aswal et al., 2026).

## AI Use Statement

An AI coding agent (Claude) was used to help with the literature review, implementing experiments, and writing first drafts of the paper. The authors read every cited source and heavily revised the text. The authors verified all claims, results and citations and take full responsibility for the paper.

## Impact Statement

This paper studies how to interpret models that reason in continuous hidden states. Such models are harder to oversee than models that reason in text. A chain of thought written in text can be read, while a continuous thought has to be decoded with a tool such as the logit lens. If latent reasoning is adopted in larger and more capable models, their hidden thoughts could carry reasoning that is harmful, such as a plan towards a goal their developers did not intend, and oversight would then depend on what such tools can show. Our results mark limits of one common tool, in small models and on two-step arithmetic already. The lens’s top reading does name the value a thought holds, and where a transplant moves the answer, that value is mostly the one the model goes on to use. But the model does not need the directions the lens reads from in order to carry the value: removing them costs little, and an edit along them at the size at which two problems differ changes the lens’s reading far more often than it brings the answer to the new value. A monitor or an intervention built on those directions may therefore act on a part of the state the model can do without. And in one checkpoint, thoughts whose top lens token is a separator carry the next operation, which the lens shows only below its top token. A monitor that reads only the lens’s top token could miss part of what a latent reasoning model computes. We hope this work encourages testing readouts against interventions before relying on them for safety, and building monitors that do not rest on a single readout. We see no direct negative use of this work.

## References

Aswal, D., Ferraz, T. P., Zhou, Y., and Peyrard, M. Observable patterns are not explanations: A causal-geometric analysis of latent reasoning models, 2026. URL https://arxiv.org/abs/2606.12689.

Bauer, J. What’s in codi’s latent recurrent thoughts? LessWrong, October 2026. URL https://www.lesswrong.com/posts/yetmqjCXEav9iaJGw/what-s-in-codi-s-latent-recurrent-thoughts. Retrieved 2026-11-16.

Belrose, N., Ostrovsky, I., McKinney, L., Furman, Z., Smith, L., Halawi, D., Biderman, S., and Steinhardt, J. Eliciting latent predictions from transformers with the tuned lens, 2023. URL https://arxiv.org/abs/2303.08112.

Brauer, K., Verdun, C. M., and Marks, S. Reading between the dots: Decoding hidden computation across filler tokens, 2026. URL https://arxiv.org/abs/2607.03502.

Cywiński, B., Bussmann, B., Conmy, A., Engels, J., Nanda, N., and Rajamanoharan, S. Can we interpret latent reasoning using current mechanistic interpretability tools? AI Alignment Forum, December 2025. URL https://www.alignmentforum.org/posts/YGAimivLxycZcqRFR/can-we-interpret-latent-reasoning-using-current-mechanistic. Retrieved 2026-11-16.

Deng, Y., Prasad, K., Fernandez, R., Smolensky, P., Chaudhary, V., and Shieber, S. Implicit chain of thought reasoning via knowledge distillation, 2023. URL https://arxiv.org/abs/2311.01460.

Dilgren, C. and Wiegreffe, S. Are latent reasoning models easily interpretable?, 2026. URL https://arxiv.org/abs/2604.04902.

Ding, Y., Huang, L., and Yang, M. Scit: Testing causal cache carriers in latent chain-of-thought models, 2026. URL https://arxiv.org/abs/2608.27265.

Ferreira, P., Aziz, W., and Titov, I. Does out-of-sight equal out-of-mind in cot monitorability?, 2026. URL https://arxiv.org/abs/2608.04928.

Gurnee, W., Sofroniew, N., Pearce, A., Piotrowski, M., Kauvar, I., Chen, R., Soligo, A., Bogdan, P., Ong, E., Wang, R., Thompson, B., Abrahams, D., Kantamneni, S., Ameisen, E., Batson, J., and Lindsey, J. Verbalizable representations form a global workspace in language models, 2026. URL https://arxiv.org/abs/2607.15495.

Hao, S., Sukhbaatar, S., Su, D., Li, X., Hu, Z., Weston, J., and Tian, Y. Training large language models to reason in a continuous latent space, 2024. URL https://arxiv.org/abs/2412.06769.

Koncel-Kedziorski, R., Roy, S., Amini, A., Kushman, N., and Hajishirzi, H. MAWPS: A math word problem repository. In Proceedings of the 2016 Conference of the North American Chapter of the Association for Computational Linguistics: Human Language Technologies, pp. 1152–1157, San Diego, California, 2016. Association for Computational Linguistics. doi: 10.18653/v1/N16-1136. URL https://aclanthology.org/N16-1136/.

Liang, J. and Pan, L. Do latent-cot models think step-by-step? a mechanistic study on sequential reasoning tasks, 2026. URL https://arxiv.org/abs/2602.00449.

Merin, A. S. Copied, mixed or computed? testing latent intermediate values with minimal pairs, 2026. URL https://arxiv.org/abs/2610.28498.

nostalgebraist. interpreting GPT: the logit lens. LessWrong, August 2020. URL https://www.lesswrong.com/posts/AcKRB8wDpdaN6v6ru/interpreting-gpt-the-logit-lens. Retrieved 2026-12-05.

Patel, A., Bhattamishra, S., and Goyal, N. Are NLP models really able to solve simple math word problems? In Proceedings of the 2021 Conference of the North American Chapter of the Association for Computational Linguistics: Human Language Technologies, pp. 2080–2094. Association for Computational Linguistics, 2021. doi: 10.18653/v1/2021.naacl-main.168. URL https://aclanthology.org/2021.naacl-main.168/.

Qiu, J., Yu, S., Jiang, X., Liu, J., Huang, Z., Chu, Z., Yu, T., McAuley, J., and Wu, J. Does latent chain-of-thought actually reason? a single, unifying taxonomy for latent reasoning, 2026. URL https://arxiv.org/abs/2610.21182.

Ramjee, S. Ulterior motives: Detecting misaligned reasoning in continuous thought models, 2026. URL https://arxiv.org/abs/2604.23460.

Rizvi-Martel, M., Rabusseau, G., and Mosbach, M. The illusion of superposition? a principled analysis of latent thinking in language models, 2026. URL https://arxiv.org/abs/2604.06374.

Roy, S. and Roth, D. Solving general arithmetic word problems. In Proceedings of the 2015 Conference on Empirical Methods in Natural Language Processing, pp. 1743–1752, Lisbon, Portugal, 2015. Association for Computational Linguistics. doi: 10.18653/v1/D15-1202. URL https://aclanthology.org/D15-1202/.

Shen, Z., Yan, H., Zhang, L., Hu, Z., Du, Y., and He, Y. Codi: Compressing chain-of-thought into continuous space via self-distillation, 2025. URL https://arxiv.org/abs/2502.21074.

Wei, X., Liu, X., Zang, Y., Dong, X., Cao, Y., Wang, J., Qiu, X., and Lin, D. Sim-cot: Supervised implicit chain-of-thought, 2025. URL https://arxiv.org/abs/2509.20317.

Zahedi, N., Zhu, F., and Wu, A. MicroLens: Read, trace, and rewire the residual stream with two lenses, 2026. URL https://arxiv.org/abs/2611.13322.

## Figure captions

### Figure 1

Pairs whose answer is the own-step target after a donor’s vectors are transplanted at the lens-read indices $S$, for lens-selected, all and (GPT-2) unselected recipients, with 95% intervals, and the rates of controls (i) to (iv) of Section 2 in gray. Each row is one checkpoint on one set of two-step problems (MA: MultiArith; GH, GD: held-out and development half of GSM8k-Aug; “seed”: a retrained checkpoint). The GPT-2 panels drop the recipe from the row names: SIM-CoT is SIM-CoT-CODI-GPT2 (left) and SIM-CoT-Coconut-GPT2 (right). The controls are over lens-selected recipients, except in SIM-CoT-CODI-GPT2 (all recipients); Coconut-1B has no control indices (Appendix B). SIM-CoT-Coconut-GPT2 was run on lens-selected recipients only.

### Figure 2

Answers lost on SVAMP when vectors are replaced by zeros, the pool mean or norm-matched noise: at the lens-read indices $S$ (circles) and at as many control indices (squares), with 95% intervals. Top: the four public GPT-2 checkpoints, question visible. Bottom: the five CODI-style Llama checkpoints, question hidden from the answer.

### Figure 3

Where the lens and the annotation part, the answer follows the number the lens reads. (a) Llama, transplants at $S$ from same-number donors: pairs whose answer changes, for disagreeing donors (lens reads something else at some index of $S$) and, as the comparison, agreeing donors (lens reads the shared first result at every index). (b) GPT-2 checkpoints of the Coconut recipe (SIM-CoT: SIM-CoT-Coconut-GPT2; Coconut: Coconut-GPT2), transplants of $x_{1}$ from donors whose lens reads another number than their annotated first result: pairs whose answer applies the recipient’s second step to the lens-read number, to the annotated first result, and, as the control, to the lens-read number after the donor’s vector is transplanted at another index ($x_{4}$ in SIM-CoT-Coconut-GPT2, $x_{3}$ in the others). (c) Llama, a donor’s keys and values swapped in at one entry position (pos.), with the other entry positions hidden: gain over no swap, in points, for the same two targets and for three controls: the same swap at a control position; the swapped answer scored on the target of another donor of the same recipient; and planted-number donors, whose annotated first result is the number another donor’s lens reads while their own lens does not read it. Gray marks are controls, shown without intervals; the other marks carry 95% intervals. GH, GD: held-out and development half of GSM8k-Aug; MA: MultiArith; “seed”: a retrained checkpoint.

### Figure 4

Pairs whose answer is the own-step target when the recipient receives the donor’s whole vectors at $S$, the donor’s vectors with the lens plane removed, or its own vectors with only the lens-plane component exchanged for the donor’s. CODI-GPT2 and three retrained seeds on MultiArith, lens-selected recipients, 1,316 to 1,476 pairs per checkpoint, with 95% intervals. Chance is at most 0.9%.

### Figure 5

Pairs in which, after one thought is transplanted, the lens at the next index reads the donor’s second step applied to the recipient’s first result (circles), and pairs whose answer is that value when the next state is fed forward (diamonds), with 95% intervals. The transplanted thought, named at the right, precedes the index where the checkpoint’s lens reads the second result. Gray marks, on the line of the rate they control: squares, the same rate after any other thought is transplanted (one per thought, and for the answer one per schedule run); plus signs, a third problem’s step (chance). MA: MultiArith; GD: development half of GSM8k-Aug; Coconut: Coconut-GPT2; “seed”: a retrained Coconut-GPT2 checkpoint; SIM-CoT: SIM-CoT-Coconut-GPT2.

## A. Checkpoints

Table 1 lists the checkpoints with the short names used in the text, the public repository of each, its lens-read indices $S$, and the number a donor contributes to the own-step target (Section 2). All were trained by their authors on GSM8k-Aug: the CODI and Coconut checkpoints’ model cards name this set, and for the SIM-CoT checkpoints it is stated in their paper.

**The retrained checkpoints.** The three CODI seeds use the authors’ code and their GPT-2 arguments for GSM8k-Aug, with a new seed set before training, so that initialisation changes too, and half the micro-batch size at twice the accumulation, which leaves the examples per optimizer step unchanged. The three Coconut seeds use the configuration of the public Coconut-GPT2 checkpoint with three changes. The first, chain-of-thought stage is shortened from twenty-five epochs to six. The checkpoint is the one with the best validation accuracy among those of the last stage, not the one of a fixed epoch. And seeds 2 and 3 were trained on another GPU type than seed 1, in four jobs that each resume from the last checkpoint; a resumed job sets the seed again, so the data order and dropout of the epochs after each restart repeat those of the stage’s first epochs. Seeds 2 and 3 thus share a set-up that seed 1 does not. The retrained checkpoints solve 41.4% to 41.8% (CODI) and 33.4% to 35.0% (Coconut) of the 1,319 GSM8K test problems, against 42.5% and 33.1% for the public checkpoints in the same evaluation.

## B. Llama: lens-read indices, entry positions and hidden positions

**Lens-read indices.** In the Llama checkpoints the index at which the lens reads the first result varies from problem to problem, and we take as $S$ the up to 3 indices whose lens reads the first result most often, among those that read it in at least 25% of the correctly answered problems of the development half. Control indices are taken from the others. In Coconut-1B all 6 indices qualify, so it has no control index.

**Entry positions.** Thought index $a \ge 1$, seen as a position that later positions attend to, has the fed-forward vector $x_{a-1}$ as its input. Position $0$ is that of the token that opens the thoughts, which has no thought as its input. An entry position is one of these positions that the answer needs to read. We find a checkpoint’s entry positions without the lens: with the question hidden, we hide sets of thought positions from the answer and take the smallest set whose hiding lowers first-result answers, and lowers them more than hiding other sets of the same size. In CODI-1B<sup>c</sup> the entry positions are $2$ and $5$, the positions whose inputs are the two lens-read vectors $x_{1}$ and $x_{4}$. A swap at an entry position replaces the keys and values that the answer’s positions read there with the donor’s, and recomputes nothing.

The rule is applied to the development half. Every set of $1$ to 4 of these positions, position $0$ included, is hidden in turn (98 sets), and a set lowers first-result answers if the whole 95% interval of the change lies more than 10 points below zero, both for the last number of the answer and for the first result anywhere in it. The entry set is the smallest set that does so; among several of that size, the one with the lowest rate. It must also lower answers more than the other sets of its size: the interval of its rate minus their mean must lie more than 10 points below zero. For this rule alone the intervals resample recipients.

Table 2 lists the entry set of each checkpoint and the positions at which the text swaps keys and values.

**Hidden positions and the answer prefix.** To hide a position, we block the attention of the answer’s positions to it. In the runs that hide thoughts or entry positions while the question is visible, the answer is generated after the fixed prefix “The answer is:” (`###` in Coconut), so that the model cannot first write out a chain of steps as text.

## C. Reproduction and padding

On the 1,319 GSM8K test problems, our inference code for CODI-GPT2 gives the same final answer as the authors’ code in 94.7% [93.5, 95.9] of problems without padding and 94.8% [93.7, 95.9] with batches padded on the left. This is the size of numerical noise: our own code run twice, at two precisions, agrees with itself in 94.2% (unpadded) and 95.9% (padded) of problems. Padding itself changes much more. The authors’ code gives the same answer padded and unpadded in only 66.2% [63.7, 68.8] of problems for CODI-GPT2, and our code in 66.3% [63.8, 68.9]; for CODI-1B<sup>z</sup>, in the authors’ code, the figure is 96.4% [95.4, 97.3]. Every GPT-2 run in this paper is therefore unpadded.

## D. The transplant at $S$: further results

Tables 3 and 4 give every arm of the transplant at $S$ (Section 3). A row is a checkpoint and data set; Pairs counts the lens-selected pairs. The first columns are the share of answers that are the own-step target with the donor’s vectors at $S$: for lens-selected recipients, for the other correctly answered recipients, and for all. In GPT-2, Annot. scores the lens-selected pairs on the target built on the donor’s annotated first result; it differs from Lens-sel. only where the donor’s number is lens-read (Table 1). Kept is the share of the same runs that keep the recipient’s own answer. The controls are the same swap at the control indices, norm-matched noise at $S$, the targets of the recipient’s other donors (chance), and donors with the same first result, scored as the share of answers that move. In GPT-2, No swap is the own-step target without any swap, and Edited q. the target when the question itself is edited to carry the donor’s number. In Coconut-1B every index is lens-read, so it has no control index.

Table 5 gives the swap at one entry position on MultiArith, question visible: the share of own-step-target answers without and with the swap, the gain, and the gain from the same swap at a control position. Table 6 gives the transplant on the three-step chains of the held-out half, question visible and nothing hidden, at the indices whose lens reads the first or the second result. The target is the recipient’s own later steps applied to the donor’s value; the controls are the donor’s vectors at the control indices, and noise of the donor vectors’ norms at the swapped indices.

## E. Necessity: further results

Tables 7 and 8 give every arm of the replacement at $S$ (Section 4). For each replacement, $S$ is what replacing the vectors at $S$ costs, Ctrl what replacing as many control vectors costs, and Diff. their difference. In SIM-CoT-CODI-GPT2 $S$ holds five of the six indices, so the three comparison sets, $\{0, 1, 2, 4, 5\}$, $\{0, 1, 2, 3, 5\}$ and $\{0, 1, 2, 3, 4\}$, each share four indices with $S$ and put $x_{1}$ in place of one lens-read vector. In Coconut-GPT2 the control indices include $x_{3}$, the carrier of Section 7. $S$ was fixed on GSM8k-Aug: on SVAMP the lens reads the first result at an index of $S$ in 57.1% to 74.7% of the problems a checkpoint answers correctly, except at indices $0$ and $2$ of SIM-CoT-CODI-GPT2 (16.5% and 27.2%). In GPT-2 the cost is in correct answers, on the problems of Problems, with the question visible, either keeping every other vector or recomputing the later thoughts; the last two columns hide the entry positions from the answer instead. In Llama the cost is in first-result answers with the question hidden from the answer; No thoughts is the share of development-half problems a checkpoint still answers with all its thoughts hidden from the answer.

Table 9 asks what in CODI-1B<sup>c</sup>’s pair $x_{1}, x_{4}$ the answer needs, on the 383 training problems of Section 4, with the question hidden from the thoughts and the answer and every other vector kept. Without any change 70.0% [65.5, 74.4] of answers give the first result. Another problem’s vectors with the same first result keep it, and vectors with another first result replace it: the answer gives the donor’s first result in 74.8% of those runs. Projecting the first result’s token row, or the lens’s number rows, out of the fed-forward vectors $x$ or out of the states $h$ costs about as little as projecting out random rows of the same size.

## F. The lens’s directions: further results

Table 10 gives every arm of the lens-plane design of Section 6 in CODI-GPT2 and its three retrained seeds, on the lens-selected pairs of MultiArith. The upper block changes the donor’s vectors before the transplant: whole, with the lens plane removed, with a random direction of the same size removed, with the plane’s component reflected, or with an unrelated pair’s plane removed. Under the reflection are its two controls, a random direction and an unrelated pair’s lens plane, each shifted as far as the reflection moves the vectors. The lower block keeps the recipient’s vectors and exchanges only their lens-plane component for the donor’s, or shifts them by a random direction of the same size; it also gives where the answers go, and the share of pairs in which the lens reads the donor’s number at all three indices while the recipient’s answer stands. Table 11 gives the two tests on the lens-read token’s embedding in Coconut-GPT2 and its seeds, and Table 12 the larger shifts and the wider subspace in CODI-GPT2. In the latter the change of the fed-forward vectors is the median of $∥x^{\prime} -x∥/∥x∥$ over pairs and indices, $x^{\prime}$ being the vector after the removal. Table 13 gives the four directions of the move along the class-mean difference.

## G. The model’s number: further results

Table 14 gives, per checkpoint, the same-number donors of Section 5 sorted by their own lens. Table 15 gives the GPT-2 donors whose lens reads another number than their annotated first result. Its upper block takes them from the transplants of Section 3, whose target is built on the lens-read number, with the three seeds of a recipe pooled; its lower block from the transplants whose donors were sorted by their own lens. Table 16 splits the latter donors of SIM-CoT-Coconut-GPT2 by the lens rank of their annotated first result, and Table 17 gives the swap at each Llama entry position.

**Single entry positions in Llama.** In the question-hidden swap of Section 5, the answer gives the donor’s lens-read outside number in more pairs than without the swap at each of the 9 entry positions, by 44.0 to 61.7 points, from 8 to 22 donors per position (Table 17). At the 6 positions with at least 12 donors, one or more in each checkpoint, the lowest lower end is 23.7 points, and a control position, run for 5 of them, gains at most 1.7. The transfer is bimodal by donor: at each of these positions 3 to 7 donors transfer in at least four fifths of their pairs and 3 to 6 in at most one fifth. The donors are few and recur: 23 of their 42 problems serve in more than one checkpoint.

The lens’s top-1 does not always name what such a swap passes on. At entry position $1$ of SIM-CoT-3B, the lens of 69 of the 75 donors whose top-1 is not their first result reads another number of their own chain. The swap still raises answers that give the donor’s first result by 30.6 points [18.9, 43.9] over no swap: by 38.7 where the lens ranks the first result in its top five and by 17.9 where it does not.

With the question visible the answer computes with the number. For MultiArith recipients and donors from GSM8k-Aug training problems, with the other entry positions hidden (Appendix B), answers that apply the recipient’s second step to the lens-read outside number gain $+$59.8 points [51.3, 68.2] over no swap at entry position $1$ of SIM-CoT-1B ($+$57.0 with nothing hidden), $+$28.6 [21.7, 36.2] at position $2$ of CODI-1B<sup>c</sup>, and $+$18.5 [12.8, 24.9] at position $4$ of SIM-CoT-3B (Figure 3c). The same donors’ annotated first result gains 1.7 to 3.8 points, and the three controls of the figure at most 0.0, 1.0 and 7.6. Here too only some donors transfer: at the SIM-CoT-3B position 131 of 204 never do.

A number outside the annotated chain is not a number the donor did not compute. At the 6 positions of the question-hidden test, 72 of 98 outside readings (73.5% [57.6, 85.7]; a donor counted once per position) are one arithmetic operation on two different numbers of the donor’s own annotated chain, against 21.3% when tested against another such donor’s chain. Most of these readings, then, are values the donor could have computed in one step by another route; the tests show which number the answer follows, not how the donor arrived at it.

## H. Thoughts read as empty: further results

Table 18 gives the rates behind Figure 5. A row is a checkpoint and data set; the carrier is the index whose fed-forward vector, swapped, makes the lens at the next position read the donor’s second step on the recipient’s first result. `###` at carrier is the share of problems whose lens reads a format token at the carrier. The lens columns give that reading, the same reading for another donor’s step (chance), and their difference. The answer columns give the share of answers that take the step with the next vector recomputed and the later ones kept, with every later vector recomputed, and the share that keep the recipient’s own answer. Neighbour lens is the lens reading after a swap at the other of indices $2$ and $3$, and Others max the highest rate, in lens or answer, from any other swapped index. The last columns give where the lens reads the answer in unpatched runs.

## Tables

### Table 1

The checkpoints. Name: the short name used in the text; a superscript, the first letter of the repository, tells apart two public CODI checkpoints of Llama 3.2 1B. Repository: the public repository; the seeds are our own runs of two recipes (see the text). Thoughts: the number of continuous thoughts. Lens-read $S$: the thought indices at which the logit lens reads a problem’s first intermediate result. Donor’s number: the number the own-step target of the transplant at $S$ is built on, the one the donor’s lens reads at $S$ or the donor’s annotated first result. Data sets: MA, MultiArith; GH and GD, the held-out and the development half of GSM8k-Aug’s test and validation problems; SV, SVAMP; TR, GSM8k-Aug training problems. All problems are two-step.

```text
Name                   Repository                               Recipe               Thoughts   Lens-read S       Donor’s number   Data sets
GPT-2 (124M)
CODI-GPT2              zen-E/CODI-gpt2                          CODI                    6         {0, 2, 4}       lens-read        MA, GH, SV
  seeds 1–3            retrained by us (see the text)           CODI                   6          {0, 2, 4}       lens-read        MA; GH (seed 1)
SIM-CoT-CODI-GPT2      internlm/SIM_COT-GPT2-CODI               SIM-CoT on CODI         6       {0, 2, 3, 4, 5}   annotated        MA, SV
Coconut-GPT2           connordilgren/gpt2-gsm8k-coconut         Coconut                 6            {1}          lens-read        GH, GD, MA, SV
  seeds 1–3            retrained by us (see the text)           Coconut                6             {1}          lens-read        GH, GD, MA
SIM-CoT-Coconut-GPT2   internlm/SIM_COT-GPT2-Coconut            SIM-CoT on Coconut     10            {1}          annotated        MA, GH, SV
Llama 3.2 1B
CODI-1Bz               zen-E/CODI-llama3.2-1b-Instruct          CODI                    6         {0, 1, 4}       annotated        MA, GD, SV, GH, TR
CODI-1Bc               connordilgren/llama32-1b-gsm8k-codi      CODI                    6          {1, 4}         annotated        MA, GD, SV, GH, TR
SIM-CoT-1B             internlm/SIM_COT-LLaMA3-CODI-1B          SIM-CoT on CODI         6          {0, 2}         annotated        MA, GD, SV, GH, TR
Coconut-1B             connordilgren/llama32-1b-gsm8k-coconut   Coconut                 6         {0, 1, 2}       annotated        MA, GD, SV
Llama 3.2 3B and Llama 3.1 8B
SIM-CoT-3B                internlm/SIM_COT-LLaMA3-CODI-3B       SIM-CoT on CODI         6         {1, 3, 5}       annotated        MA, GD, SV, GH, TR
SIM-CoT-8B                internlm/SIM_COT-LLaMA3-CODI-8B       SIM-CoT on CODI         6         {3, 4, 5}       annotated        MA, GD, SV, TR
```

### Table 2

Entry positions of the Llama checkpoints. Entry positions: the set the rule finds on the development half; SIM-CoT-8B has none. Swapped: the entry positions at which a donor’s keys and values are swapped in the text, on the held-out half (GH) and on MultiArith (MA).

```text
Checkpoint   Entry positions   Swapped, GH (Section 5)   Swapped, MA (Sections 3 and 5)
CODI-1Bz     1, 2, 5, 6        2, 5, 6                   –
CODI-1Bc     2, 5              2, 5                      2
SIM-CoT-1B   1, 3              1, 3                      1, 3
SIM-CoT-3B   1, 4, 5, 6        4, 6                      4
SIM-CoT-8B   none found        –                         –
Coconut-1B   0, 1, 2           –                         –
```

### Table 3

The transplant at $S$ in the GPT-2 checkpoints, in percent, with the 95% interval beneath. For SIM-CoT-CODI-GPT2 the controls are over all pairs.

```text
                           Pairs    Lens-sel.        Annot.          Unsel.             All    Control idx     Chance       Same no. moved      No swap       Edited q.
CODI recipe
CODI-GPT2, MA              1,316         94.3           89.4           44.7           80.1              0.2          0.1                 0.5          0.0          95.4
                                   [91.3, 96.6]   [84.8, 93.3]   [35.4, 53.9]   [75.7, 83.8]      [0.0, 0.6]   [0.0, 0.3]          [0.0, 1.8]   [0.0, 0.0]   [92.7, 97.5]
 seed 1, MA                1,476         91.7           88.6           42.9           81.1              0.3          0.2                 1.2          0.0          93.6
                                   [88.6, 94.4]   [84.5, 91.8]   [32.1, 53.8]   [77.0, 85.0]      [0.0, 0.9]   [0.0, 0.5]          [0.2, 2.9]   [0.0, 0.0]   [90.9, 96.0]
 seed 2, MA                1,468         94.8           91.3           39.7           83.7              0.1          0.1                 0.5          0.0          94.6
                                   [92.4, 96.7]   [87.6, 94.4]   [29.0, 51.1]   [79.7, 87.3]      [0.0, 0.6]   [0.0, 0.3]          [0.0, 1.4]   [0.0, 0.0]   [92.1, 96.7]
 seed 3, MA                1,396         95.2           93.1           58.8           85.8              0.4          0.2                 0.8          0.0          95.6
                                   [93.0, 97.2]   [90.1, 95.8]   [49.7, 68.0]   [82.2, 89.1]      [0.0, 1.2]   [0.0, 0.5]          [0.1, 2.0]   [0.0, 0.0]   [93.0, 97.6]
CODI-GPT2, GH               295          79.0           74.2           48.1           65.1              0.3          0.0                 5.1          0.0          84.9
                                   [69.0, 88.3]   [63.4, 83.7]   [34.4, 62.5]   [56.2, 74.0]      [0.0, 2.0]   [0.0, 0.0]         [0.0, 20.3]   [0.0, 0.0]   [74.5, 93.9]
SIM-CoT-CODI-GPT2, MA      1,832         92.4               –          69.5           86.0              0.2          0.5                 6.8          0.0          92.5
                                   [89.3, 95.1]                  [59.4, 79.3]   [82.2, 89.7]      [0.0, 0.6]   [0.2, 1.0]         [3.7, 10.7]   [0.0, 0.0]   [89.5, 95.0]

Coconut recipe
Coconut-GPT2, GH            369          69.6           59.3             5.0          58.1              0.3          0.7                 7.0          0.0          84.7
                                   [59.1, 79.2]   [48.0, 69.7]    [0.0, 20.3]   [47.0, 69.3]      [0.0, 1.6]   [0.0, 2.0]         [1.0, 18.3]   [0.0, 0.0]   [75.1, 92.7]
 seed 1, GH                 383          64.8           55.9           10.0           55.3              0.5          0.4                 6.6          0.0          77.8
                                   [53.7, 74.9]   [44.0, 66.9]    [0.0, 25.8]   [44.8, 66.1]      [0.0, 2.2]   [0.0, 1.2]         [0.5, 16.9]   [0.0, 0.0]   [67.4, 87.2]
 seed 2, GH                 343          62.7           50.7             9.6          50.3              0.6          0.2                 7.7          0.0          71.0
                                   [50.3, 74.1]   [39.0, 63.2]    [0.0, 22.7]   [39.4, 61.6]      [0.0, 2.6]   [0.0, 0.8]         [0.0, 20.8]   [0.0, 0.0]   [57.3, 83.0]
 seed 3, GH                 350          68.3           58.0             9.1          56.4              0.6          0.3                 4.9          0.0          71.7
                                   [57.9, 78.1]   [45.5, 69.4]    [0.0, 24.3]   [46.0, 67.3]      [0.0, 2.3]   [0.0, 1.0]         [0.0, 13.6]   [0.0, 0.0]   [58.7, 83.2]
SIM-CoT-Coconut-GPT2, MA   1,692         85.0               –              –              –             0.1          0.5                 5.5          0.0          91.1
                                   [80.9, 88.8]                                                   [0.0, 0.3]   [0.2, 0.9]          [3.0, 9.0]   [0.0, 0.0]   [87.8, 93.8]
SIM-CoT-Coconut-GPT2, GH    402          63.9               –              –              –             0.0          0.7               15.6           0.0          76.7
                                   [52.3, 74.3]                                                   [0.0, 0.0]   [0.1, 1.6]         [5.7, 28.2]   [0.0, 0.0]   [65.9, 87.0]
```

### Table 4

The transplant at $S$ in the Llama checkpoints (two-step problems, question visible, nothing hidden), in percent, with the 95% interval beneath. The controls are over lens-selected pairs.

```text
               Pairs    Lens-sel.             All          Kept     Control idx     Noise at S     Chance       Same no. moved
MultiArith
CODI-1Bz        512          75.4           72.2             9.0             0.0            1.2          0.6                 2.8
                       [67.7, 83.1]   [64.3, 80.0]    [4.9, 14.2]      [0.0, 0.0]     [0.0, 3.4]   [0.0, 1.6]          [0.0, 7.4]
CODI-1Bc        692          87.1           82.4             2.3             0.1            0.6          0.5                 4.2
                       [81.6, 91.8]   [75.1, 88.7]     [0.6, 4.8]      [0.0, 0.8]     [0.0, 1.8]   [0.1, 1.2]         [0.7, 10.3]
SIM-CoT-1B      452          82.3           80.5             7.3             0.0            0.2          0.4                 3.9
                       [74.2, 89.2]   [73.0, 87.4]    [3.2, 12.4]      [0.0, 0.0]     [0.0, 1.3]   [0.0, 1.3]         [0.0, 10.0]
SIM-CoT-3B      360          70.6           72.9           23.1              0.0            1.1          0.2                 0.5
                       [61.2, 80.0]   [65.3, 80.2]   [14.9, 31.8]      [0.0, 0.0]     [0.0, 3.9]   [0.0, 0.9]          [0.0, 3.3]
SIM-CoT-8B      576          82.1           79.0             8.7             0.0            0.3          0.6                 3.2
                       [75.5, 87.9]   [72.5, 85.0]    [4.5, 13.6]      [0.0, 0.0]     [0.0, 1.7]   [0.1, 1.4]          [0.3, 8.6]
Coconut-1B      632          27.5           27.1           27.5                –            1.3          1.4                 5.2
                       [20.8, 34.8]   [20.5, 34.5]   [21.1, 34.7]                     [0.0, 2.9]   [0.6, 2.5]         [1.4, 10.8]

GSM8k-Aug, development half
CODI-1Bz         336        29.5            26.6           52.7              0.0            0.0          0.3                 4.3
                       [20.2, 39.9]   [20.0, 34.4]   [41.7, 63.4]      [0.0, 0.0]     [0.0, 0.0]   [0.0, 1.1]         [0.0, 11.3]
CODI-1Bc        600          47.2           43.0           30.2              0.0            0.0          0.6                 6.8
                       [38.6, 56.0]   [35.0, 51.2]   [22.4, 38.3]      [0.0, 0.0]     [0.0, 0.0]   [0.1, 1.5]         [2.2, 13.4]
SIM-CoT-1B      424          65.3           55.0           19.1              0.0            0.2          0.3                 5.8
                       [54.6, 74.8]   [45.7, 64.2]   [11.6, 27.4]      [0.0, 0.0]     [0.0, 1.5]   [0.0, 1.3]         [1.2, 12.9]
SIM-CoT-3B      276          35.5           32.9           51.4              0.4            0.4          0.0                 4.8
                       [24.5, 46.7]   [25.7, 40.4]   [39.9, 63.5]      [0.0, 2.1]     [0.0, 2.2]   [0.0, 0.0]         [0.0, 13.4]
SIM-CoT-8B      548          59.1           52.2           22.8              0.0            0.4          0.6                 5.9
                       [49.7, 68.4]   [44.0, 60.6]   [15.6, 31.0]      [0.0, 0.0]     [0.0, 1.6]   [0.1, 1.5]         [1.3, 13.0]
Coconut-1B      456            5.3            4.1          73.0                –            0.0          0.5                 3.4
                         [1.9, 9.7]     [1.5, 7.8]   [64.1, 81.1]                     [0.0, 0.0]   [0.0, 1.4]         [0.0, 10.7]

SVAMP
CODI-1Bz        660          43.8           32.4           21.4              0.0            0.2          0.6               19.6
                       [34.2, 53.3]   [25.1, 40.6]   [14.2, 29.8]      [0.0, 0.0]     [0.0, 0.9]   [0.2, 1.2]         [7.3, 37.1]
CODI-1Bc      1,128          54.7           39.1             8.2             0.1            0.3          0.9               24.4
                       [45.5, 63.2]   [29.9, 48.5]    [4.4, 13.4]      [0.0, 0.6]     [0.0, 1.0]   [0.4, 1.8]        [12.7, 38.3]
SIM-CoT-1B      840          60.1           47.6           10.5              0.0            0.8          0.7               18.9
                       [50.5, 68.8]   [38.0, 57.0]    [6.2, 15.7]      [0.0, 0.0]     [0.0, 2.2]   [0.1, 1.6]         [8.1, 33.6]
SIM-CoT-3B      444          38.5           32.0           40.8              0.2            0.5          0.5                 7.1
                       [28.2, 49.8]   [25.0, 39.6]   [29.8, 51.7]      [0.0, 1.3]     [0.0, 1.9]   [0.0, 1.5]         [0.0, 18.8]
SIM-CoT-8B      936          51.0           39.2           22.1              0.0            0.1          0.4               19.3
                       [42.5, 59.6]   [31.5, 47.6]   [15.0, 29.7]      [0.0, 0.0]     [0.0, 0.6]   [0.0, 1.2]         [7.3, 35.9]
Coconut-1B      756            7.9            5.7          45.6                –            1.2          1.0               17.6
                        [4.2, 12.8]     [2.9, 9.5]   [35.1, 56.9]                     [0.1, 3.0]   [0.3, 2.0]         [5.7, 35.1]
```

### Table 5

The swap at one entry position (MultiArith, question visible), in percent and points, with the 95% interval beneath.

```text
Checkpoint   Pos.   Other entry pos.   Pairs   Donors   No swap           Swap            Gain     Control gain
SIM-CoT-1B     1    others hidden       631      154          0.0          87.8           87.8               0.0
                                                        [0.0, 0.0]   [81.9, 92.6]   [81.9, 92.6]       [0.0, 0.0]
SIM-CoT-1B     1    nothing hidden      631      154          0.0          86.5           86.5               0.0
                                                        [0.0, 0.0]   [80.5, 91.6]   [80.5, 91.6]       [0.0, 0.0]
SIM-CoT-1B     3    others hidden       403       96          2.7          14.6           11.9               0.2
                                                        [0.6, 6.0]    [8.4, 22.4]    [5.9, 19.4]     [−1.0, 1.8]
SIM-CoT-3B     4    others hidden       609      151          0.2          70.1           70.0               0.0
                                                        [0.0, 1.0]   [62.0, 77.5]   [61.9, 77.5]       [0.0, 0.0]
CODI-1Bc       2    others hidden       626      156          0.0          75.7           75.7               0.0
                                                        [0.0, 0.0]   [68.0, 82.7]   [68.0, 82.7]       [0.0, 0.0]
```

### Table 6

Three-step chains (GSM8k-Aug held-out half, question visible, nothing hidden), in percent and points, with the 95% interval beneath. Own answer: the recipient’s own answer kept under the swap.

```text
Checkpoint   Result   Pairs       Target     Control idx       Noise      Target − ctrl     Target − noise     Own answer
SIM-CoT-1B   first     291          32.0              0.3          2.1             31.6               29.9             14.8
                              [20.1, 46.0]      [0.0, 2.1]   [0.0, 5.4]      [19.9, 45.7]       [18.5, 43.3]      [7.7, 23.1]
SIM-CoT-1B   second    291          45.7              5.5          2.4             40.2               43.3             24.1
                              [32.0, 60.2]     [1.2, 10.9]   [0.3, 5.9]      [23.6, 56.6]       [30.0, 56.9]     [12.6, 37.0]
SIM-CoT-3B   first     353          28.9              0.3          0.6             28.6               28.3             36.0
                              [19.2, 39.9]      [0.0, 1.7]   [0.0, 2.4]      [19.0, 39.7]       [18.7, 39.4]     [24.6, 47.4]
SIM-CoT-3B   second    353          15.0              0.3          1.4             14.7               13.6             70.3
                               [7.9, 23.5]      [0.0, 1.7]   [0.0, 3.9]       [7.1, 23.3]        [6.4, 22.4]     [59.9, 80.2]
CODI-1Bz     first     305            6.6             0.0          0.3               6.6                6.2            75.7
                               [2.0, 13.4]      [0.0, 0.0]   [0.0, 1.9]       [2.0, 13.4]        [1.6, 13.1]     [65.8, 84.7]
CODI-1Bz     second    305          39.7              0.3          0.0             39.3               39.7             14.1
                              [28.8, 52.6]      [0.0, 2.0]   [0.0, 0.0]      [28.1, 52.4]       [28.8, 52.6]      [7.3, 21.9]
CODI-1Bc     first     288            0.0             1.0          0.0            −1.0                  0.0            96.5
                                [0.0, 0.0]      [0.0, 3.5]   [0.0, 0.0]      [−3.5, 0.0]          [0.0, 0.0]    [91.3, 100.0]
CODI-1Bc     second    288          17.0              0.3          0.7             16.7               16.3             61.1
                               [8.4, 27.9]      [0.0, 2.1]   [0.0, 2.9]       [7.6, 27.7]        [7.7, 26.9]     [47.3, 73.7]
```

### Table 7

Replacing the vectors at $S$ in the GPT-2 checkpoints (SVAMP, question visible): correct answers lost, in points, with the 95% interval beneath.

```text
                            Problems                     Zeros                                      Pool mean                                      Noise                          Entry pos. hidden
                                                S            Ctrl           Diff.             S            Ctrl          Diff.             S            Ctrl          Diff.             S             Diff.
Other vectors kept
CODI-GPT2                       105          72.4           27.6            44.8           87.6           17.1           70.5           84.8           30.2           54.6           80.0             59.0
                                       [63.8, 80.0]   [19.0, 36.2]    [34.3, 54.3]   [81.0, 93.3]   [10.5, 24.8]   [61.0, 80.0]   [78.4, 90.8]   [21.9, 38.4]   [44.4, 64.1]   [72.4, 86.7]    [48.6, 68.6]
SIM-CoT-CODI-GPT2               103          70.9           56.3            14.6           85.4           27.5           57.9           76.1           51.1           24.9           46.6              2.6
                                       [62.1, 79.6]   [47.9, 64.7]     [4.8, 24.6]   [78.6, 92.2]   [20.4, 35.3]   [49.2, 66.3]   [69.3, 82.5]   [43.7, 58.6]   [15.5, 34.3]   [36.9, 56.3]   [−7.8, 13.6]
Coconut-GPT2                     90          64.4           14.4            50.0           57.8           12.2           45.6           63.0           15.6           47.4           21.1             13.0
                                       [54.4, 73.3]    [9.3, 20.0]    [39.6, 60.4]   [47.8, 67.8]    [8.5, 16.3]   [35.2, 55.2]   [54.1, 71.5]   [10.7, 20.7]   [38.1, 56.7]   [13.3, 30.0]     [5.9, 21.1]
SIM-CoT-Coconut-GPT2             91          41.8             2.2           39.6           36.3             1.1          35.2           41.4             0.7          40.7             8.8             7.7
                                       [31.9, 52.7]     [0.0, 5.5]    [29.7, 49.5]   [26.4, 46.2]     [0.0, 2.9]   [25.6, 45.1]   [32.2, 50.6]     [0.0, 2.2]   [31.5, 49.8]    [3.3, 15.4]     [2.2, 14.3]

Later thoughts recomputed
CODI-GPT2                       105          43.8           45.7           −1.9            84.8           21.0           63.8           84.4           42.9           41.6               –               –
                                       [34.3, 53.3]   [36.2, 55.2]    [−5.7, 1.9]    [77.1, 91.4]   [13.3, 29.5]   [53.3, 74.3]   [77.8, 90.5]   [33.7, 51.7]   [31.7, 52.1]
SIM-CoT-CODI-GPT2               103          63.1           59.5              3.6          64.1           18.8           45.3           84.5           86.4          −1.9                –               –
                                       [53.4, 71.8]   [51.8, 67.3]   [−5.8, 12.3]    [55.3, 72.8]   [12.0, 26.2]   [35.0, 55.3]   [78.0, 90.3]   [80.3, 91.6]   [−5.8, 1.9]
Coconut-GPT2                     90          75.6           23.0            52.6           85.6           12.2           73.3           84.8           17.8           67.0               –               –
                                       [66.7, 83.3]   [16.3, 29.6]    [41.9, 62.6]   [77.8, 92.2]    [8.1, 16.3]   [64.4, 81.5]   [78.1, 90.7]   [11.9, 24.4]   [57.8, 75.9]
SIM-CoT-Coconut-GPT2             91          40.7             2.9           37.7           82.4             0.7          81.7           83.2             2.9          80.2               –               –
                                       [30.8, 50.5]     [0.0, 6.6]    [27.5, 48.4]   [73.6, 90.1]     [0.0, 2.2]   [72.9, 89.0]   [75.8, 89.4]     [0.4, 6.2]   [72.9, 87.2]
```

### Table 8

Replacing the vectors at $S$ in the Llama checkpoints (SVAMP, question hidden from the answer): first-result answers lost, in points, with the 95% interval beneath. No thoughts and Unpatched are shares in percent. Coconut-1B has no control index.

```text
             No thoughts      Unpatched                          Zeros                                         Pool mean                                     Noise
                    (GD)      (SVAMP)                    S               Ctrl          Diff.             S           Ctrl          Diff.             S               Ctrl          Diff.
CODI-1Bz             71.6           62.3             −5.4              −6.9              1.5          13.1          −3.8           16.9           14.4             −1.5            15.9
               [65.0, 78.1]   [53.8, 70.0]   [−10.8, −0.8]     [−12.3, −1.5]     [−2.3, 5.4]     [5.4, 20.8]   [−7.7, 0.0]   [10.0, 23.8]    [8.2, 20.3]      [−6.7, 3.3]    [10.3, 21.3]
CODI-1Bc             72.1           45.1              13.5               12.0            1.5          37.6          −1.5           39.1           24.8                8.0          16.8
               [65.3, 78.4]   [36.8, 53.4]       [4.5, 21.8]       [6.5, 18.3]   [−6.0, 8.8]    [29.3, 45.9]   [−5.0, 2.0]   [31.6, 46.9]   [17.8, 32.1]       [2.0, 14.0]   [11.5, 22.3]
SIM-CoT-1B           33.0           55.9                4.9               8.6         −3.7            18.9            0.5          18.4           14.7                5.6            9.1
               [26.5, 39.5]   [47.6, 64.3]     [−2.1, 11.9]        [1.9, 15.4]   [−8.2, 1.6]     [9.1, 28.7]   [−3.0, 3.5]    [8.9, 28.0]    [8.2, 21.5]       [0.2, 10.5]    [3.3, 15.2]
SIM-CoT-3B           60.7           63.1              47.1               38.2            8.9          38.9            3.2          35.7           59.9               61.4         −1.5
               [54.1, 67.3]   [55.4, 70.7]      [38.2, 55.4]      [29.9, 46.5]    [1.9, 15.9]   [30.6, 47.1]   [−1.3, 8.3]   [27.4, 43.9]   [52.4, 67.3]      [53.9, 69.0]   [−3.6, 0.2]
SIM-CoT-8B           69.8           32.1                9.9            −8.6            18.5           31.5          −0.6           32.1           13.2            −13.0            26.1
               [63.9, 75.6]   [24.7, 39.5]       [0.0, 19.8]   [−16.7, −0.6]      [9.9, 27.2]   [24.1, 38.9]   [−5.6, 4.3]   [24.7, 39.5]    [5.6, 20.6]   [−20.0, −6.4]     [19.3, 32.7]
Coconut-1B           86.8               –                 –                 –              –              –             –              –              –                 –              –
               [80.9, 92.1]
```

### Table 9

What CODI-1B<sup>c</sup> needs in $x_{1}$ and $x_{4}$ (GSM8k-Aug training problems): first-result answers lost against no change, in points, with the 95% interval beneath.

```text
x1 and x4 replaced by                        Lost (points)
Zeros                                     48.8 [43.6, 54.0]
Another problem, same first result      −6.1 [−8.7, −3.5]
Another problem, another first result     69.1 [64.7, 73.6]
Another problem, no number read           52.4 [47.2, 58.0]
Number’s token row projected out of x    −0.5 [−1.3, 0.0]
  random row of the same size            −0.2 [−0.5, 0.0]
Lens’s number rows projected out of x    −0.5 [−1.3, 0.0]
  random rows of the same size           −0.2 [−0.5, 0.0]
Number’s token row projected out of h    −0.8 [−2.3, 0.8]
  random row of the same size            −0.5 [−1.6, 0.5]
Lens’s number rows projected out of h   −1.8 [−3.4, −0.5]
  random rows of the same size           −0.3 [−1.6, 0.9]
```

### Table 10

The lens plane (CODI GPT-2, MultiArith), in percent, with the 95% interval beneath. Target: the own-step target on the donor’s first result.

```text
                                                     CODI-GPT2                  Seed 1              Seed 2              Seed 3
Pairs                                                        1,316               1,476               1,468               1,396
Donor’s vectors
whole: target                                      94.3 [91.6, 96.7]   91.7 [88.4, 94.2]   94.8 [92.3, 96.7]   95.2 [92.8, 97.3]
lens plane removed: target                         89.5 [85.6, 92.8]   86.9 [83.1, 90.1]   89.2 [85.7, 92.4]   89.2 [85.7, 92.4]
   drop from whole                                    4.8 [2.6, 7.6]      4.8 [2.9, 7.1]      5.6 [3.4, 8.1]      6.0 [3.9, 8.5]
   same answer as whole                            93.5 [90.6, 96.0]   93.4 [90.8, 95.5]   93.3 [90.6, 95.8]   93.5 [90.9, 95.7]
   lens reads the donor’s number                      0.2 [0.0, 0.8]      2.6 [1.2, 4.2]      4.2 [2.5, 6.3]      2.1 [0.9, 3.6]
random direction removed: target                   94.0 [91.2, 96.4]   90.8 [87.5, 93.5]   94.5 [92.0, 96.5]   94.3 [91.7, 96.6]
lens-plane component reflected: target             43.1 [38.1, 48.5]   44.4 [39.4, 49.6]   41.9 [37.0, 46.7]   48.2 [42.9, 53.6]
   random shift of the reflection’s size: target   88.8 [85.5, 92.0]   85.0 [81.5, 88.4]   88.3 [85.1, 91.2]   85.7 [82.5, 89.1]
   unrelated pair’s plane, same size: target       64.5 [59.6, 69.8]   58.7 [54.2, 63.2]   60.4 [55.8, 64.8]   62.3 [57.9, 67.1]
unrelated pair’s plane removed: target             91.8 [88.8, 94.4]                  –                    –                  –
Recipient’s vectors
lens-plane component exchanged: target             13.8 [10.5, 17.6]    12.1 [9.0, 15.3]    12.8 [9.7, 16.5]    11.0 [7.9, 14.5]
   chance target                                      0.9 [0.4, 1.6]      0.9 [0.5, 1.5]      0.7 [0.3, 1.2]      0.8 [0.3, 1.4]
   own answer kept                                 55.2 [50.1, 60.2]   58.5 [53.7, 63.5]   56.5 [51.3, 61.3]   62.0 [57.0, 67.1]
   another number                                  30.9 [26.3, 35.9]   29.4 [25.0, 33.9]   30.7 [25.9, 35.6]   27.0 [22.6, 31.6]
   lens reads the donor’s number                   86.2 [82.6, 89.4]   89.7 [86.2, 92.7]   93.2 [90.3, 95.5]   87.2 [83.6, 90.4]
      and own answer kept                          49.1 [44.0, 53.9]   53.0 [47.8, 58.0]   53.8 [48.6, 58.8]   54.4 [49.1, 59.6]
   second step a division                          26.0 [18.7, 33.8]   19.7 [13.8, 25.8]   22.5 [16.2, 29.3]   20.6 [14.4, 27.3]
   second step not a division                         6.4 [3.7, 9.7]     7.6 [4.8, 10.9]     6.8 [4.1, 10.2]      4.4 [2.1, 7.4]
random shift of that size: target                     0.0 [0.0, 0.0]      0.0 [0.0, 0.0]      0.1 [0.0, 0.4]      0.4 [0.0, 1.2]
   own answer kept                                 96.0 [93.9, 97.7]   93.6 [90.9, 95.8]   95.2 [92.9, 97.0]   92.3 [89.7, 94.7]
```

### Table 11

The lens-read token’s embedding in place of $x_{1}$, and $x_{1}$ without its component along that embedding (Coconut GPT-2, GSM8k-Aug held-out half, lens-selected pairs), in percent and points, with the 95% interval beside.

```text
                                                                Coconut-GPT2                 Seed 1              Seed 2              Seed 3
Pairs                                                                       369                 383                 343                  350
donor’s x1 : target                                             69.6 [59.1, 79.2]   64.8 [53.7, 74.9]   62.7 [50.3, 74.1]   68.3 [57.9, 78.1]
embedding of the donor’s lens-read token: target                68.0 [57.7, 77.4]   66.3 [56.0, 76.4]   59.8 [47.7, 71.5]   60.3 [50.0, 70.1]
donor’s x1 without its component along that embedding: target   69.6 [59.4, 79.2]   63.2 [51.6, 73.8]   60.9 [48.6, 72.8]   68.9 [58.5, 78.5]
  drop from the whole vector                                     0.0 [−3.4, 3.3]     1.6 [−1.8, 5.0]     1.7 [−1.1, 5.6]    −0.6 [−4.1, 2.2]
```

### Table 12

Larger shifts along the lens’s directions and a wider subspace of number-token directions (CODI GPT-2, development half of GSM8k-Aug, pairs whose lens reads a number in both problems), in percent, with the 95% interval beside. Target: the own-step target on the donor’s number.

```text
                                                                                         Lens direction    Random direction
Recipient’s states shifted along the two numbers’ unembedding rows (431 pairs): target
smallest shift that exchanges the two logits                                              3.7 [1.0, 7.4]        0.0 [0.0, 0.0]
  2 times that shift                                                                   69.1 [59.0, 78.3]        0.0 [0.0, 0.0]
  3 times that shift                                                                   78.2 [69.3, 85.9]        0.0 [0.0, 0.0]
  4 times that shift                                                                   80.3 [72.2, 87.7]        0.0 [0.0, 0.0]
  6 times that shift                                                                   77.5 [69.3, 85.2]        0.2 [0.0, 1.5]
  length of 3 times, along two other numbers’ rows: that shift’s target                 14.8 [9.5, 21.0]                    –
Top-k principal directions of the number tokens’ unembedding rows (303 pairs; donor’s whole vectors 80.2)
                                                                             Number-token subspace      Random subspace
donor’s component put into the recipient’s states: target
  k = 32                                                                                8.3 [3.2, 14.7]      0.0 [0.0, 0.0]
  k = 64                                                                              25.4 [16.8, 36.1]      0.0 [0.0, 0.0]
  k = 128                                                                             41.9 [32.1, 52.5]      0.0 [0.0, 0.0]
  k = 256                                                                             65.3 [55.5, 74.9]      1.3 [0.0, 4.5]
  k = 384                                                                             75.2 [65.3, 84.5]   21.1 [13.7, 29.4]
  k = 512                                                                             78.9 [69.6, 87.2]   61.7 [51.4, 72.0]
donor’s component set to the pool mean: target
  k = 32                                                                              62.4 [50.6, 73.5]   79.5 [70.2, 87.9]
  k = 64                                                                              50.2 [39.5, 61.6]   80.2 [70.9, 88.6]
  k = 128                                                                             35.3 [25.5, 46.8]   80.2 [70.4, 88.6]
  k = 256                                                                              15.8 [9.0, 24.3]   74.9 [65.4, 84.1]
  k = 384                                                                               6.6 [2.3, 12.6]   51.5 [40.3, 62.7]
  k = 512                                                                                4.3 [1.0, 9.2]   19.8 [12.4, 28.6]
donor’s component set to the pool mean: change of the fed-forward vectors
  k = 32                                                                                          0.45                0.05
  k = 64                                                                                          0.59                0.08
  k = 128                                                                                         0.71                0.15
  k = 256                                                                                         0.87                0.35
  k = 384                                                                                         0.96                0.60
  k = 512                                                                                         1.01                0.85
```

### Table 13

Moving the recipient’s vectors at $S$ by 0.55 to 0.65 of the difference between the two numbers’ class means (CODI GPT-2, GSM8k-Aug held-out half, lens-selected recipients): own-step target, in percent and points, with the 95% interval beside. The other directions end at the same position along the line between the two problems’ vectors and, for the random and the mismatched one, at the same distance from it.

```text
                                                         CODI-GPT2                  Seed 1
Runs                                                               690                  759
along the class-mean difference: target                47.2 [35.7, 58.9]   36.9 [27.9, 46.0]
random direction, same position and distance: target   20.9 [12.7, 30.2]    14.8 [8.4, 22.0]
mismatched class-mean direction: target                19.3 [10.6, 29.1]    14.8 [9.0, 21.6]
point on the line between the two problems: target     20.6 [12.5, 30.2]    15.7 [9.5, 22.7]
class-mean difference minus random direction           26.4 [18.5, 34.6]   22.1 [15.1, 30.4]
```

### Table 14

Same-number donors by their own lens (CODI-style Llama checkpoints, GSM8k-Aug training problems, question visible), in percent and points, with the 95% interval beneath. Agreeing, Disagreeing: the share of pairs whose answer changes. The last four columns are the pairs whose disagreeing donor’s lens reads another number at $S$: the share of answers that are the recipient’s second step applied to that number, the donor’s own answer, and the target of another donor’s lens-read number.

```text
             Pairs (agr.)   Pairs (dis.)   Agreeing      Disagreeing     Difference     Pairs   Lens-read no.     Donor’s answer      Another donor’s
CODI-1Bz            496            490            1.0             4.5            3.5     130               7.7                 0.0                 0.0
                                            [0.0, 3.1]      [1.7, 8.3]     [0.4, 7.3]               [1.1, 16.5]          [0.0, 0.0]          [0.0, 0.0]
CODI-1Bc            500            489            0.2           22.9           22.7      478             16.5                  0.2                 0.1
                                            [0.0, 1.2]    [16.2, 30.4]   [16.0, 30.2]              [10.4, 23.1]          [0.0, 1.3]          [0.0, 0.4]
SIM-CoT-1B          497            493            0.2             9.7            9.5     311               8.4                 1.0                 0.0
                                            [0.0, 1.2]     [5.2, 15.2]    [5.0, 15.2]               [3.4, 14.3]          [0.0, 3.5]          [0.0, 0.0]
SIM-CoT-3B          491            499            0.6             4.6            4.0     268               6.0                 0.0                 0.1
                                            [0.0, 2.4]      [1.7, 8.7]     [0.9, 8.0]               [1.7, 11.8]          [0.0, 0.0]          [0.0, 0.5]
SIM-CoT-8B          497            485            0.4           23.7           23.3      372             22.0                  0.3                 0.1
                                            [0.0, 1.6]    [16.2, 32.4]   [15.7, 32.0]              [13.9, 31.7]          [0.0, 1.6]          [0.0, 0.4]
```

### Table 15

Donors whose lens reads another number than their annotated first result (GPT-2), in percent, with the 95% interval beside. Lens-read no., Annotated no.: answers that are the recipient’s second step applied to the donor’s lens-read number, and to its annotated first result; the latter is scored on the pairs where that target is a usable number different from the former. Control index: the lens-read number’s target after a transplant at a control index. Data sets as in Table 1.

```text
                                    Donors      Pairs    Lens-read no.       Pairs   Annotated no.       Control index
Target built on the lens-read number (transplant at S or of x1 )
CODI-GPT2, MA                           15       66     98.5 [90.5, 100.0]     36    0.0 [0.0, 0.0]      –
  seeds 1–3, MA                          –      142     91.5 [76.5, 100.0]     75    6.7 [0.0, 23.4]     –
CODI-GPT2, GH                            9       18     77.8 [36.4, 100.0]     15    0.0 [0.0, 0.0]      –
Coconut-GPT2, GH                        18       68     57.4 [31.6, 82.5]      55    1.8 [0.0, 10.3]     –
  seeds 1–3, GH                          –      220     53.2 [38.0, 68.0]     180    3.3 [0.0, 9.1]      –
Donors sorted by their own lens (transplant of x1 )
SIM-CoT-Coconut-GPT2, GH               18        49      57.1 [29.4, 86.4]     49    6.1 [0.0, 23.3]     0.0 [0.0, 0.0]
SIM-CoT-Coconut-GPT2, MA               25        67      53.7 [29.0, 80.8]     67    40.3 [13.8, 66.7]   1.5 [0.0, 8.2]
Coconut-GPT2, GD                       28       113      55.8 [39.0, 72.6]     95    5.3 [0.0, 16.7]     0.0 [0.0, 0.0]
  seed 1, GD                           26       106      67.9 [48.3, 84.6]     84    1.2 [0.0, 6.2]      1.9 [0.0, 8.3]
  seed 2, GD                           30        85      52.9 [33.0, 72.4]     76    3.9 [0.0, 15.2]     0.0 [0.0, 0.0]
  seed 3, GD                           27       109      55.0 [36.9, 72.9]     98    5.1 [0.0, 16.9]     0.9 [0.0, 4.9]
```

### Table 16

SIM-CoT-Coconut-GPT2: donors whose lens top-1 at index $1$ is another combination of the question’s numbers, by the lens rank of their annotated first result, in percent, with the 95% interval beside. Columns as in Table 15.

```text
Annotated first result   Donors   Pairs   Lens-read no.        Pairs   Annotated no.
GSM8k-Aug, held-out half
outside the top five        11     105    72.4 [51.9, 90.9]     105    0.0 [0.0, 0.0]
at rank two to five          7      72    48.6 [20.0, 76.9]      72    6.9 [0.0, 24.1]
MultiArith
outside the top five        16      37    91.9 [72.4, 100.0]     63    0.0 [0.0, 0.0]
at rank two to five          9      30    6.7 [0.0, 31.8]        40    77.5 [44.4, 100.0]
GSM8k-Aug, training problems
outside the top five       33      323    65.3 [52.4, 77.5]     323    0.3 [0.0, 1.8]
at rank two to five        29      309    43.0 [27.0, 59.7]     309    10.0 [3.5, 18.6]
```

### Table 17

The swap of keys and values at one Llama entry position (GSM8k-Aug held-out half; question and other entry positions hidden from the answer), in percent and points, with the 95% interval beside. No swap, Swap: answers that give the target; Gain: their difference; Control gain: the gain from the same swap at a control position, where one was run. The last two columns count the donors that transfer in at least four fifths and in at most one fifth of their pairs.

```text
Checkpoint        Pos.     Donors      Pairs     No swap          Swap                Gain                Control gain      Donors ≥ 4/5   Donors ≤ 1/5
Target: the lens-read number outside the donor’s chain
SIM-CoT-1B           1        16      447     0.0 [0.0, 0.0]      57.7 [36.2, 75.2]   57.7 [36.2, 75.2]   0.0 [0.0, 0.0]               6              6
SIM-CoT-1B           3        11      343     0.9 [0.0, 3.3]      54.8 [32.5, 79.2]   53.9 [31.8, 77.8]   –                            4              2
CODI-1Bz             2        12      343     0.3 [0.0, 1.8]      60.6 [35.5, 83.3]   60.3 [35.5, 83.2]   0.6 [−1.3, 4.1]              7              3
CODI-1Bz             5        14      327     0.0 [0.0, 0.0]      49.5 [24.2, 75.7]   49.5 [24.2, 75.7]   0.0 [0.0, 0.0]               6              6
CODI-1Bz             6         8      201     0.0 [0.0, 0.0]      61.7 [29.4, 91.6]   61.7 [29.4, 91.6]   0.0 [0.0, 0.0]               4              2
SIM-CoT-3B           4        11      347     0.6 [0.0, 2.2]      48.1 [25.6, 71.0]   47.6 [25.6, 70.0]   –                            2              4
SIM-CoT-3B           6        16      473     0.8 [0.0, 2.8]      44.8 [24.3, 65.2]   44.0 [23.7, 64.3]   –                            3              6
CODI-1Bc             2        18      388     0.8 [0.0, 3.0]      55.4 [37.5, 72.7]   54.6 [36.7, 72.0]   0.5 [−1.0, 2.4]              6              3
CODI-1Bc             5        22      520     1.0 [0.0, 3.5]      49.8 [33.6, 66.1]   48.8 [33.1, 65.2]   1.7 [0.2, 4.2]               5              6
Target: the donor’s first result; donors whose lens top-1 is not it
SIM-CoT-3B           1           75      314    1.9 [0.0, 5.5]   32.5 [20.7, 46.2]    30.6 [18.9, 43.9]   –                            –              –
```

### Table 18

Thoughts read as empty (Coconut recipe), in percent and points, with the 95% interval beneath.

```text
                         Carrier   Pairs   ### at carrier              Lens after the carrier                            Answer                        Neighbour      Others   Lens reads the answer
                                                                    Step      Chance             Lift          Step     All recomp.           Kept           lens       max            h3             h4
MultiArith
Coconut-GPT2             x3        1,453            100.0           35.8           0.6          35.2           17.7              7.8          33.0             0.0       0.4           0.0          82.4
                                            [100.0, 100.0]    [30.0, 41.7]   [0.1, 1.5]   [29.2, 41.0]   [13.6, 22.0]     [5.2, 11.0]   [28.3, 38.0]     [0.0, 0.0]              [0.0, 0.0]   [78.5, 86.0]
  seed 1                 x3        1,395             99.7           25.3           0.6          24.7           16.4            11.8           34.8             0.0       0.4           0.0          76.3
                                             [99.2, 100.0]    [20.2, 30.6]   [0.1, 1.5]   [19.5, 30.0]   [12.1, 20.6]     [8.5, 15.4]   [29.9, 40.2]     [0.0, 0.0]              [0.0, 0.0]   [71.8, 80.4]
  seed 2                 x2        1,410             94.8             4.9          0.4            4.5            5.0             4.2          58.8             0.0       0.4         31.1             0.0
                                               [92.3, 96.8]     [2.9, 7.4]   [0.0, 1.0]     [2.5, 7.1]     [2.8, 7.6]      [2.2, 6.6]   [53.5, 64.3]     [0.0, 0.0]            [26.9, 35.6]     [0.0, 0.0]
  seed 3                 x2        1,452             98.5           17.9           0.5          17.4             4.2             4.2          71.6             0.0       0.3         70.7             0.0
                                               [97.3, 99.5]   [13.8, 22.5]   [0.0, 1.2]   [13.2, 22.1]     [2.5, 6.3]      [2.4, 6.6]   [66.7, 76.5]     [0.0, 0.0]            [66.3, 75.1]     [0.0, 0.0]

GSM8k-Aug, development half
Coconut-GPT2              x3        499             100.0           29.3           0.8          28.5           16.8              8.0          41.1             0.0       0.2           0.0          83.9
                                            [100.0, 100.0]    [20.0, 40.3]   [0.0, 2.7]   [19.1, 39.8]    [9.8, 25.4]     [3.8, 13.4]   [32.0, 50.6]     [0.0, 0.0]              [0.0, 0.0]   [77.6, 89.5]
  seed 1                 x3         530              99.4           25.1           0.6          24.5           15.8            10.8           37.4             0.0       0.2           0.0          81.2
                                             [98.1, 100.0]    [17.0, 33.7]   [0.0, 2.0]   [15.9, 33.5]    [9.7, 23.1]     [5.6, 17.2]   [29.0, 46.1]     [0.0, 0.0]              [0.0, 0.0]   [74.7, 87.0]
  seed 2                 x2         553              88.2             7.6          0.2            7.4            4.3             2.0          65.3             0.0       0.4         42.5             0.0
                                               [83.0, 93.5]    [3.8, 12.5]   [0.0, 1.1]    [3.5, 12.3]     [1.6, 8.1]      [0.4, 4.4]   [57.0, 73.2]     [0.0, 0.0]            [34.6, 50.3]     [0.0, 0.0]
  seed 3                 x2         533              95.4           13.7           0.0          13.7             3.4             2.6          69.6             0.0       0.6         73.7             0.0
                                               [92.1, 98.7]    [7.9, 20.7]   [0.0, 0.0]    [7.9, 20.7]     [1.0, 6.6]      [0.6, 5.7]   [61.6, 77.6]     [0.0, 0.0]            [67.1, 80.3]     [0.0, 0.0]
SIM-CoT-Coconut-GPT2     x2         546              21.9           44.1           1.1          43.0           12.3            10.8           65.0               –       1.8             –              –
                                               [15.6, 28.7]   [34.2, 54.5]   [0.0, 2.9]   [32.9, 53.7]    [7.0, 19.0]     [6.2, 16.0]   [56.1, 73.1]
```
