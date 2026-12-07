Preprint 

DOES LATENT CHAIN-OF-THOUGHT ACTUALLY REASON? A SINGLE, UNIFYING TAXONOMY FOR LATENT REASONING 

**Jingjie Qiu**<sup>1</sup> **, Sheldon Yu**<sup>1</sup> **, Xunyi Jiang**<sup>2</sup> **, Jiajin Liu**<sup>2</sup> **, Zihan Huang**<sup>1</sup> **, Zhendong Chu**<sup>3</sup> **, Tong Yu**<sup>4</sup> **, Julian McAuley**<sup>1</sup> **, Junda Wu**<sup>4</sup> 1University of California, San Diego 2New York University 3University of Virginia 4Adobe Research {jiq013,ziy040,zih043,jmcauley}@ucsd.edu {tyu,jundaw}@adobe.com {xj2511,jiajinliu}@nyu.edu zc9uy@virginia.edu 

# ABSTRACT 

Latent chain-of-thought replaces written reasoning steps with continuous hidden states, giving models additional steps to compute before answering. It remains unclear what computation these steps actually perform. High task accuracy and decodable intermediate answers do not establish that a model uses its latent chain to reach an answer. We study this question across twenty-one model-task configurations covering three training recipes, three reasoning tasks, and two backbones. We combine chain deletion and content replacement with probes and trajectory analysis to test whether the chain affects the answer, what it encodes, and how its states change. On logical tasks, COCONUT often carries an answer that is already readable before the chain begins. Its states settle early, and deleting the chain leaves predictions almost unchanged. Per-step supervision produces an ordered layout of reasoning steps and can make the model depend on the chain. Yet even an ordered chain can act as a placeholder, with deletion hurting performance while content replacement leaves answers unchanged. On arithmetic tasks, all tested recipes show dependence on chain content. These results show why readable latent states alone are insufficient evidence of reasoning. We introduce a taxonomy that separates what a chain represents from how the model uses it. Seen this way, earlier reports no longer compete: placeholder tokens, collapsed superposition and step-dependent causal roles are each consistent with a different kind of chain, each obtained on a different task, training recipe or measurement. Once a study says which property it tested, whether the model uses the chain, what the chain holds, or how its state moves, claims about latent reasoning can be compared. 

# 1 INTRODUCTION 

Chain-of-thought gives a language model intermediate steps to work through before answering (Yu et al., 2025; Wei et al., 2026a). Latent reasoning methods aim to do this without writing out every step. In the methods we study, the model feeds continuous hidden states back as inputs, forming a latent chain between the question and the answer (Hao et al., 2025; Shen et al., 2025; Wei et al., 2026b). Each position in this chain, which we call a slot, provides an additional computation step. But what do these steps actually do? A model may use them to build an answer, or it may already have enough information to answer after reading the question. Distinguishing these cases matters for understanding the benefit of latent steps and how to train models to use them. Task accuracy alone cannot tell us where the answer was formed, and decoding an intermediate result from a state does not show that the model uses it (Elazar et al., 2021). Prior studies report several behaviors, including slots that act as placeholders (Zhang et al., 2025), candidate superposition that collapses or goes unused after fine-tuning (Rizvi-Martel et al., 2026), and different causal roles across steps (Li et al., 2026). These studies use different tasks, training recipes and measurements, leaving open how their observations fit together. 

1 

Preprint 



<!-- Start of picture text -->
RQ1 Causal Use RQ2 Encoded Content RQ3 State Dynamics<br>Does the model rely on the latent chain, on  What is written in the latent chain, and does  What is transmitted across the latent slots,<br>its position or on its content? the model use it? and can a settled state be revised?<br>Delete Probe Track towards 𝑌?<br>𝑆𝑙𝑜𝑡𝑡<br>𝐼𝑛𝑝𝑢𝑡𝑋 ℎ! ℎ" ℎ# ℎ$ 𝑂𝑢𝑡𝑝𝑢𝑡𝑌 𝐼𝑛𝑝𝑢𝑡𝑋 ℎ! ℎ" ℎ# ℎ$ 𝑂𝑢𝑡𝑝𝑢𝑡𝑌<br>𝐼𝑛𝑝𝑢𝑡𝑋 ℎ! ℎ" ℎ# ℎ$ ℎ% ℎ& 𝑂𝑢𝑡𝑝𝑢𝑡𝑌<br>𝐷𝑒𝑙𝑒𝑡𝑒 𝑦𝑐ℎ𝑎𝑛𝑔𝑒𝑑 step size, last change 𝐿 moving<br>𝑆𝑒𝑡𝑡𝑙𝑒𝑠<br>𝑦𝑢𝑛𝑐ℎ𝑎𝑛𝑔𝑒𝑑<br>… any layer ℓ<br>Replace Replace original prefix twin’s<br>𝐼𝑛𝑝𝑢𝑡𝑋 ℎ! ℎ" ℎ# ℎ$ 𝑂𝑢𝑡𝑝𝑢𝑡𝑌 𝐿𝑖𝑛𝑒𝑎𝑟𝑃𝑟𝑜𝑏𝑒 target 𝓏: answer,  𝐼𝑛𝑝𝑢𝑡𝑋 ℎ! ℎ" ℎ# ℎ$ 𝑂𝑢𝑡𝑝𝑢𝑡𝑌<br>or step 𝑘<br>𝑅𝑒𝑝𝑙𝑎𝑐𝑒 𝑦𝑐ℎ𝑎𝑛𝑔𝑒𝑑 𝑦𝑓𝑜𝑙𝑙𝑜𝑤𝑠𝑥 '<br>𝑦𝑢𝑛𝑐ℎ𝑎𝑛𝑔𝑒𝑑 𝓏𝑟𝑒𝑎𝑑𝑎𝑏𝑙𝑒 𝓏𝑛𝑜𝑡𝑟𝑒𝑎𝑑𝑎𝑏𝑙𝑒 𝑡𝑤𝑖𝑛𝑥 ' Edits 𝑦ℎ𝑜𝑙𝑑𝑠<br>𝑛𝑜𝑖𝑐𝑒, 𝑚𝑒𝑎𝑛, 𝑜𝑟𝑑𝑜𝑛𝑜𝑟𝑠𝑙𝑜𝑡𝑠<br><!-- End of picture text -->

Figure 1: **The three questions and the five tests, drawn on one latent chain.** RQ1 deletes the slots or replaces their contents and reads the answer. RQ2 probes one slot at one layer against a permuted-label null. RQ3 tracks the state across slots and edits the chain mid-way. Answering all three lets us separate what a chain represents from how the model uses it, and place the resulting behaviors in a single taxonomy. 

We study how latent chains contribute to answering across tasks and training recipes within a common experimental framework. Our grid covers twenty-one model-task configurations across ProsQA, PrOntoQA and GSM8k, using GPT-2 and Llama-3.2-1B-Instruct. We compare COCONUT, which recycles hidden states without direct supervision of slot content, CODI, which aligns latent and written reasoning at the answer position, and SIM-COT-COCONUT, which adds per-step supervision to COCONUT. The last comparison holds the inference mechanism and slot budget fixed. Continuedtraining controls help separate the effect of per-step supervision from that of extra training. On this grid, we ask three questions about causal use, encoded content and state dynamics (Figure 1). 

**RQ1: Does the model rely on the latent chain, on its positions or on its contents?** We first test whether the model depends on the chain by deleting its slots. Where prior causal tests apply a single corruption (deletion (Dilgren & Wiegreffe, 2026) or noise (Cui et al., 2026)) each, we pair deletion with three replacements (noise, the dataset mean, and another problem’s vectors) plus a same-base training-time control that switches off the per-step loss (Section 4). This isolates a placeholder pattern a single corruption cannot: on one backbone’s logical-task cell, deletion costs accuracy yet no replacement moves an answer, while on most content-used cells another problem’s slots hurt more than deleting the chain outright. Deleting the unsupervised recipe’s chains changes at most 3 answers on the logical tasks but hurts accuracy on arithmetic. Per-step supervision can establish reliance on a chain where the same base model had little. 

**RQ2: What is written in the latent chain, and does the model use it?** A chain that does not affect the answer may still contain information about it. Prior probing has asked one question at a time, whether the answer is decodable early (Rizvi-Martel et al., 2026; Li et al., 2026) or whether a slot superposes candidates (Rizvi-Martel et al., 2026; Aswal et al., 2026); we probe for the final answer, the candidates and each reasoning step, at every slot and layer, and read each profile against its RQ1 verdict (Section 5). On the logical tasks, unsupervised chains carry an answer that is already readable at the question’s final hidden state, before the chain begins, and hold the path spread across slots rather than in order; no slot holds both candidates. Per-step supervision lays the steps out one per slot, and that ordered layout appears even in a chain whose contents can be replaced without changing an answer. Placed beside RQ1, this gives the paper’s central observation: on the logical tasks the chains with the richest readable content are ones the model does not rely on, and an ordered layout can sit in a chain whose contents are never consulted. 

**RQ3: What is transmitted across the latent slots, and can a settled state be revised?** Knowing what individual slots contain leaves open how the state evolves between them. State movement has been described by trajectory geometry and answer commitment (Duraipandian et al., 2026; Aswal et al., 2026; Li et al., 2026) but not decided against a null for whether a chain settles; we turn it into a decision across all recipes and both backbones, and add a mid-chain edit that splices a twin problem’s content into the chain (Section 6). On the logical tasks, chains without per-step supervision settle 

2 

Preprint 

within the first slots, while per-step chains keep changing to the last slot, though the movement is directed toward the answer on only one task. The edit, a test the prior studies do not include, shows that revising an answer is set by the backbone, not the mechanism or the supervision: one backbone increasingly ignores later edits while the other follows them. State movement and the ability to revise an answer thus describe different aspects of the chain. 

These results show why a single measurement gives an incomplete account of latent reasoning. A chain can carry a readable answer without affecting the output, or encode ordered steps while serving only as a set of extra positions under the tested interventions. We combine the three measurements in a taxonomy that distinguishes six types of latent chain, while leaving unresolved cases unclassified (Section 7.1). Its value is that the scattered reports above no longer appear to make conflicting claims about latent chains in general. Placeholder behaviour, collapsed superposition, and step-dependent causal roles are each consistent with a different kind of chain, arising under different tasks, training recipes, or measurements. By stating what each test establishes about a chain, the taxonomy explains why earlier findings seem to disagree and clarifies which property—use, content, or dynamics—a claim about latent reasoning addresses. 

# 2 RELATED WORK 

**Latent reasoning methods.** Written chains are costly both to train, as post-training samples and scores many rollouts per problem (Surana et al., 2026b; Mundada et al., 2026; Xiong et al., 2026; Surana et al., 2026a), and to decode token by token (Lu et al., 2024). Several approaches give language models more computation before an answer without requiring a full written chain. Pause and filler tokens provide extra positions without explicit reasoning content (Goyal et al., 2024; Pfau et al., 2024), and learned soft prompts likewise feed continuous vectors rather than tokens (Wu et al., 2023). Recurrent-depth models apply additional computation within the network (Geiping et al., 2025). Other methods train models to internalize written reasoning or compress it into continuous representations (Deng et al., 2024; Cheng & Van Durme, 2024). We focus on methods that feed hidden states back as inputs to form a chain of latent slots. COCONUT gradually replaces written steps with recycled hidden states during training (Hao et al., 2025). CODI uses self-distillation to align the latent pathway with written reasoning at the answer position (Shen et al., 2025). SIM-COT adds direct supervision of individual slots through an auxiliary decoder (Wei et al., 2026b). These training signals offer different ways to shape a latent chain. Comparing COCONUT with its per-step supervised variant lets us test how slot supervision changes the chain while keeping its inference mechanism fixed. 

**Interpreting latent states.** Prior work has looked for recognizable reasoning structure inside continuous states. Hao et al. (2025) interpret vocabulary projections of COCONUT states as evidence of breadth-first search, and Zhu et al. (2025) study how continuous thoughts can represent multiple search paths. Work on CODI and SIM-COT examines whether intermediate reasoning content can be recovered from latent states (Shen et al., 2025; Wei et al., 2026b). These interpretations depend on how the model is trained. For example, Rizvi-Martel et al. (2026) find that candidate superposition can collapse after fine-tuning. Analyses of state transitions also provide ways to study how reasoning evolves across steps (Yu et al., 2025; Wu et al., 2026). Such measurements, like information-theoretic analyses of what representations carry (Huang et al., 2025b), describe the information and structure present in a trajectory, but their relevance to the answer needs separate evidence. This distinction follows a broader lesson from probing: a target can be predictable from a representation without being used for the model’s task (Ravichander et al., 2021; Elazar et al., 2021). We pair content and trajectory measurements with interventions on the same model and task configurations. 

**Causal use of latent chains.** Studies of written chain-of-thought evaluate reasoning traces offline (Wu et al., 2025) and use interventions to test, or correct, how traces affect model answers (Lanham et al., 2023; Wu et al., 2024). Interventions on hidden states can also steer reasoning, for example to break repetitive self-loops (Yu et al., 2026d), elicit latent skills (Jiang et al., 2026) or adjust modality preference (Huang et al., 2026); we use them only as diagnostics. For latent chains, Dilgren & Wiegreffe (2026) study both trace readability and necessity, finding that removing latent steps can preserve performance on logical tasks. Zhang et al. (2025) report insensitivity to content interventions and describe a placeholder role, while Li et al. (2026) find different causal roles across steps and information flow between nonadjacent positions. Closely related to our study, Aswal et al. (2026) 

3 

Preprint 

combine matched controls, causal interventions and trajectory analysis. They show that observable reasoning patterns can also appear in controls, and that behavioral influence can be concentrated in a small subspace even when the full states appear nearly static. 

# 3 EXPERIMENTAL SETUP 

## 3.1 LATENT-CHAIN FORMULATION 

Given a question _x_ , a latent-reasoning model with parameters _θ_ produces _T_ continuous states before decoding an answer. We index these slots from zero to match the recorded trajectories. Let **h**<sup>(</sup> _t_<sup>_ℓ_)</sup> _∈_ R<sup>_d_</sup> be the hidden state at layer _ℓ_ of slot _t_ , and let **h** _t_ denote its final-layer state. The latent chain and answer distribution can be written as 



<!-- Start of picture text -->
h t =  Fθ ( x,  h 0: t− 1)  , pθ ( y | x,  h 0: T − 1)  . (1)<br><!-- End of picture text -->

Here _Fθ_ includes the model-specific mapping from a hidden state to the next input. This is the identity map for COCONUT and includes a projection network for CODI. The model can attend to the question as well as earlier slots, so the notation does not assume that each state depends only on the preceding one. We write _y_<sup>_⋆_</sup> for the gold answer and _zk_ for step _k_ of an annotated reasoning path, where available. Probe targets _z_ are defined for each task in RQ2. 

## 3.2 MODELS, TASKS, AND CONTROLS 

We compare three training recipes on GPT-2 and Llama-3.2-1B-Instruct. COCONUT recycles hidden states without a direct loss on slot content (Hao et al., 2025). CODI aligns the hidden state at the answer position with that of its written reasoning pathway (Shen et al., 2025). SIM-COT-COCONUT adds the per-step supervision of SIM-COT to COCONUT: an auxiliary decoder reconstructs written step _k_ from slot _k_ during training and is discarded at inference (Wei et al., 2026b). All main-grid models use _T_ = 6 slots. Table 2 summarizes the input mapping, supervision and checkpoint coverage of each recipe. 

The tasks cover proof search, syllogisms and arithmetic. ProsQA asks which of two candidate concepts follows from a set of facts and rules (Hao et al., 2025). PrOntoQA asks yes/no questions about logical implications (Saparov & He, 2023). GSM8k contains arithmetic word problems with numerical answers (Cobbe et al., 2021). 

For COCONUT and CODI, we use the public checkpoints of Dilgren & Wiegreffe (2026) on both backbones. We also include a second independently trained public COCONUT/ProsQA checkpoint on GPT-2. We train SIM-COT-COCONUT on all three tasks and both backbones at the matched slot budget. On ProsQA, a control on each backbone continues the same COCONUT base for the same training schedule with the auxiliary loss weighted to zero. These controls separate the effect of per-step supervision from extra training. The grid contains twenty-one cells, where a cell is one checkpoint evaluated on one task. Checkpoint sources and training details are in App. A. The Llama3.2-1B-Instruct/PrOntoQA per-step checkpoint was selected by a saved sweep before interventions, as described in App. E.1. 

The COCONUT and SIM-COT-COCONUT comparison holds the inference mechanism and slot budget fixed. Comparisons involving CODI change both mechanism and supervision, so they do not isolate either factor. The two backbones differ in scale and instruction tuning as well as model family. We report them separately and interpret their differences as backbone effects. 

## 3.3 EVALUATION PROTOCOL 

Every cell is evaluated on the same frozen set of _N_ = 300 held-out problems for its task. Public checkpoints are checked against their reported accuracy before analysis. Our trained checkpoints are anchored to the base models they continue. Split differences and parity checks are reported in App. A. 

We keep the model parameters fixed during evaluation. Following the interventional view of causal analysis in LLMs (Liu et al., 2025), an intervention _I_ changes the latent computation during the 

4 

Preprint 

Table 1: **Deleting the chain and replacing its contents** on the 3 _×_ 3 grid of both backbones, with the <u>outcome of each test.</u> 

||||**D**|**elete the chai**|**n**|**Repla**|**ce the co**|**ntents (**∆|**accuracy)**|
|---|---|---|---|---|---|---|---|---|---|
|**Task**|**Recipe**|_C_0|_C_1|helped/hurt|verdict|noise|mean|donor|verdict|
|**GPT-2**||||||||||
|GSM8k|COCONUT|0.333|0.103|74/5|consulted|_−_0_._243|_−_0_._220|_−_0_._307|content used|
||CODI|0.430|0.263|69/19|consulted|_−_0_._370|_−_0_._283|_−_0_._380|content used|
||SIM-COT-COCONUT|0.360|0.080|85/1|consulted|_−_0_._290|_−_0_._263|_−_0_._333|content used|
|ProsQA|COCONUT|0.973|0.973|0/0|inert|0_._000|0_._000|0_._000|_not reached_|
||CODI|0.853|0.850|10/9|unresolved|_−_0_._787<sup>a</sup>|0_._000|0_._000|_not reached_|
||SIM-COT-COCONUT|0.993|0.800|58/0|consulted|_−_0_._047|_−_0_._073|_−_0_._077|content used|
|PrOntoQA|COCONUT|0.990|0.993|0/1|inert|+0_._003|+0_._003|+0_._003|_not reached_|
||CODI|0.933|0.940|0/2|inert|_−_0_._020|+0_._003|+0_._003|_not reached_|
||SIM-COT-COCONUT|1.000|0.827|52/0|consulted|_−_0_._157|_−_0_._440|_−_0_._507|content used|
|**Llama-3.2-**|**1B-Instruct**|||||||||
|GSM8k|COCONUT|0.370|0.253|59/24|consulted|_−_0_._060|_−_0_._047|_−_0_._080|content used|
||CODI|0.553|0.360|67/9|consulted|_−_0_._423|_−_0_._247|_−_0_._373|content used|
||SIM-COT-COCONUT|0.390|0.307|56/31|consulted|_−_0_._093|_−_0_._070|_−_0_._087|content used|
|ProsQA|COCONUT|0.983|0.987|0/1|inert|0_._000|0_._000|0_._000|_not reached_|
||CODI|0.983|0.940|13/0|consulted|0_._000|0_._000|0_._000|placeholder|
||SIM-COT-COCONUT|0.997|0.077|276/0|consulted|0_._000|0_._000|0_._000|placeholder|
|PrOntoQA|COCONUT|0.990|0.987|1/0|inert|+0_._003|0_._000|0_._000|_not reached_|
||CODI|0.940|0.937|1/0|inert|0_._000|0_._000|+0_._003|_not reached_|
||SIM-COT-COCONUT|0.993|0.990|2/1|inert|0_._000|0_._000|0_._000|_not reached_|



> a An off-manifold effect: random noise breaks the readout, while the dataset mean and donor vectors move no answer (∆=0, App. B.3). 

forward pass, giving the clean and intervened predictions 



<!-- Start of picture text -->
y ˆ = Decode θ ( x ) , y ˆ I = Decode θ ( x ;  I ) . (2)<br><!-- End of picture text -->

Deletion skips latent slots. Content replacement substitutes the vectors fed into the latent loop while keeping the slot positions, and subsequent states are computed under that intervention. Mid-chain edits use the separate protocol described in RQ3. We compare predictions on the same problems and report both accuracy and changes in individual answers, since unchanged average accuracy can hide changes in opposite directions. 

Probes are trained and evaluated with folds split by problem, so states from one problem do not appear in both training and test folds. Probe readouts are compared with permuted-label nulls, and trajectory statistics with the nulls specified in RQ3. Each test reports its minimum detectable effect (MDE). Effects too small to resolve are kept separate from bounded null results. Confirming and falsifying criteria were recorded before the first forward pass of each experiment, with later amendments retained alongside the originals. The following sections define the measurements for each RQ, and the appendices give their settings and per-cell results. 

- 4 RQ1: DOES THE MODEL RELY ON THE LATENT CHAIN, ON ITS POSITIONS OR ON ITS CONTENTS? 

A latent chain gives the model extra computation before answering, but its presence does not establish that the model needs it. Even when deleting the chain hurts performance, the loss could reflect missing computation steps rather than missing problem-specific content. We therefore test two forms of dependence: whether the model needs the latent slots, and whether its answers are sensitive to the vectors supplied at those slots. 

**Interventions and readouts.** For each cell, we evaluate the same 300 problems with the model parameters and question held fixed. Deletion skips every latent slot and decodes the answer. This tests whether the chain is necessary under that intervention, but removes both its contents and its computation steps. Substitution keeps the slot positions and replaces the vectors fed into the loop with norm-matched Gaussian noise, the dataset-mean vector, or recorded vectors from another problem at the same positions. Subsequent states are recomputed under the intervention. These tests measure how replacement inputs affect the remaining computation and the answer. Noise can move 

5 

Preprint 

states away from their natural distribution, so noise sensitivity alone is not evidence that the model uses problem-specific content. Mean and donor replacements provide complementary tests, with direction-by-scale controls on selected cells (App. B.4). Pairing deletion with substitution separates two patterns a single corruption cannot: cells where a donor’s contents are more disruptive than removing the chain outright, and cells that resist deletion but are also immune to any replacement (the placeholder signature reported below). 

We report intact and deleted accuracy ( _C_ 0, _C_ 1), prediction changes, and paired counts of problems _helped_ by the chain (correct only when intact) and _hurt_ (correct only when deleted). These counts distinguish unchanged predictions from changes in opposite directions that cancel in the average. In Table 1, _consulted_ means deletion reduces accuracy beyond the cell’s MDE, and _inert_ means at most 3 answers change. Other deletion outcomes are unresolved. Among consulted cells, _content used_ denotes sensitivity to replacement beyond the MDE, while _placeholder_ denotes no prediction changes under any tested replacement. Smaller unresolved effects are not assigned to either outcome. Full thresholds and per-cell tests are in App. B. An inert outcome does not prove that the chain has no role in the intact forward pass, just as replacement sensitivity does not by itself establish step-by-step reasoning. 

**Finding 1: Dependence on the chain varies across tasks.** On GPT-2, deleting COCONUT’s chain leaves ProsQA accuracy unchanged at 0.973, but reduces GSM8k accuracy from 0.333 to 0.103 (Table 1). The same logical-versus-arithmetic split appears on Llama-3.2-1B-Instruct. CODI also depends on the chain on GSM8k and has little deletion effect on PrOntoQA. Its ProsQA behavior differs by backbone. On GPT-2, deletion loses 10 correct answers and gains 9, leaving the direction unresolved despite the small average gap. On Llama-3.2-1B-Instruct, deletion causes a clear loss. These results show that the training recipe alone does not specify whether the chain is needed. 

**Finding 2: Per-step supervision can establish dependence on the chain.** On GPT-2, SIM-COTCOCONUT depends on its chain on both logical tasks, where the COCONUT base has little deletion effect. On ProsQA, accuracy falls from 0.993 to 0.800, with 58 correct answers lost. The continuedtraining control remains inert, supporting an effect of the per-step loss beyond extra training time (App. B.1). Truncation provides a further check: in every consulted GPT-2 cell, accuracy rises monotonically as more slots are retained (App. B.2). The Llama-3.2-1B-Instruct/ProsQA per-step model also depends on its chain, while its continued-training control has an unresolved deletion effect below its MDE. This pattern is not universal. The selected Llama-3.2-1B-Instruct/PrOntoQA perstep checkpoint remains inert, and the Llama-3.2-1B-Instruct/GSM8k per-step cell has no matched training-time control. 

**Finding 3: Dependence on slots does not always imply sensitivity to their contents.** All tested GSM8k recipes on both backbones are sensitive to content replacement. Donor vectors can be more harmful than removing the chain altogether. For GPT-2 COCONUT/GSM8k, the accuracy change is _−_ 0 _._ 307 under donor replacement, compared with _−_ 0 _._ 230 under deletion. This supports dependence on the supplied vectors beyond the presence of extra slots. The ordering is not required for content sensitivity. On GPT-2 SIM-COT-COCONUT/ProsQA, donor replacement hurts less than deletion, even though the replacement effect is detectable. Other donor-versus-deletion contrasts remain bounded by their MDE (App. B.3). Across the eight content-used cells (Table 5), donor replacement is more harmful than deletion in five, less harmful in one, and undetermined in two. 

The Llama-3.2-1B-Instruct/ProsQA CODI and per-step cells show a different pattern. Deletion hurts performance, but no tested replacement changes an answer, including a different-answer donor at twice the natural norm. This is placeholder-like behavior, consistent with the benefit of extra positions studied by Goyal et al. (2024); Pfau et al. (2024). It is bounded by the tested interventions and their sensitivity, since no replacement moves an answer in any Llama-3.2-1B-Instruct/ProsQA cell. The model also retains access to the question during replacement, so this result does not imply that its later computation uses no problem information. 

The model’s dependence on its latent chain varies with task, supervision and backbone. Deletion and replacement distinguish chains that can be skipped, chains whose supplied vectors affect the answer, and chains that show dependence only when the slots are removed. These tests establish behavioral effects under intervention. RQ2 next examines what information the states contain, including in chains that are not necessary to answer. 

6 

Preprint 



<!-- Start of picture text -->
(a) COCONUT, GPT-2 (b) COCONUT, Llama-1B-Inst.<br>1.0<br>step 0 step 0<br>step 1 step 1<br>step 2 step 2<br>step 3 step 3<br>answer answer<br>0 1 2 3 4 5 0 1 2 3 4 5<br>slot  t slot  t 0.5<br>(c) SIM-COT, GPT-2 (d) SIM-COT, Llama-1B-Inst.<br>step 0 step 0<br>step 1 step 1<br>step 2 step 2<br>step 3 step 3<br>answer answer 0.0<br>0 1 2 3 4 5 0 1 2 3 4 5<br>slot  t slot  t<br>probe target<br>probe accuracy<br>probe target<br><!-- End of picture text -->

Figure 2: **Linear probe accuracy across slots** on ProsQA. Upper rows: path steps _k ∈{_ 0 _, . . . ,_ 3 _}_ ; bottom row: final answer; shared colour scale. Probes read each slot’s final-layer state, the vector fed back as the next input (layer 12 on GPT-2, 16 on Llama-1B-Inst.). Hatched: projection artefact of the record probe on the Llama-1B-Inst. COCONUT answer row (App. C.1). 

- 5 RQ2: WHAT IS WRITTEN IN THE LATENT CHAIN, AND DOES THE MODEL USE IT? 

RQ1 showed which chains the model reads, but not what they contain. An unused chain may still encode information, and the main accounts make different predictions: superposition puts multiple candidate answers in the same slot (Hao et al., 2025; Zhu et al., 2025); stepwise reasoning lays the path out in order, one step per slot (Wei et al., 2026b; Deng et al., 2024); and computed-at-the-question reasoning predicts that the answer is already present before the chain begins (Pal et al., 2023; Yang et al., 2024). 

**Setup.** We fit a linear probe _pt,ℓ_ to predict a target _z_ from **h** _t_<sup>(</sup><sup>_ℓ_).Targets include the final answer</sup> concept and gold path step _zk_ on ProsQA, and a magnitude bin of the numerical answer on GSM8k. We report final-layer readouts by slot here and the full layer sweep in App. C.2. Probe accuracy is measured on held-out problems using the cross-validation protocol of Section 3.3. A target is called readable only when its accuracy exceeds the permuted-label null by more than the cell’s MDE. We do not compare amounts of readable content across backbones. The probe of record uses 30 principal components followed by logistic regression. On ProsQA, we also fit a full-dimension ridge probe and state an unqualified finding only where both agree. A nonlinear probe at the same points provides a further check (largest gain 0.0067). These readouts test access to information in a state. They do not establish that the model uses that information to answer. 

**Finding 4: The unsupervised chain carries an answer that is already readable before the chain begins; per-step supervision distributes computation across the slots.** The answer rows of Figure 2 show two regimes on both backbones. Inert COCONUT chains read the answer from the first slot as well as from the last, while per-step chains start near chance and build the answer monotonically toward the last slot. The hatched Llama-3.2-1B-Instruct COCONUT row is a projection artefact of the probe of record; the ridge probe reads 0.760 from slot 0. The answer is already readable at the question’s final hidden state, before any latent slot is written, on both independent trainings (App. C.1): the unsupervised chain is a carrier rather than a workspace, consistent with RQ1’s inert verdict and with prior work showing that answers form during the question pass (Pal et al., 2023; Yang et al., 2024). On GSM8k the answer’s magnitude becomes more readable along the chain in the GPT-2 COCONUT-mechanism cells and on the Llama-3.2-1B-Instruct per-step twin (App. C.3). 

7 

Preprint 

**Finding 5: Per-step supervision installs an ordered layout, with step** _k_ **written into slot** _k_ **.** In the supervised panels, the step rows are diagonal on both backbones: step _k_ becomes readable at slot _k_ ; early steps fade along the chain, while later steps and the answer persist to the last slot. In both probe arms, no node off the gold path is readable, even when off-path nodes are matched to on-path nodes in graph degree (App. C.4). The training-time control, trained equally long without the per-step loss, shows no ordered path (App. C.4). This ordered layout is not restricted to chains the model consults: the Llama-3.2-1B-Instruct SIM-COT-COCONUT/ProsQA cell shows the same diagonal structure while RQ1 found its contents replaceable without changing the answer (Section 4). 

**Finding 6: The unsupervised chain stores the path uniformly, not step by step: the chains with the richest readable content are inert.** The unsupervised step rows are flat. Early steps are not linearly readable from any slot, and the readable steps read about equally from every slot, on both backbones and on an independent training, the opposite of the frontier expansion a search account predicts. Nor does any ProsQA cell hold both candidates at once: the highest both-readable rate in either arm is 0.113, against a bar of 30% (App. C.5). Answer-aligned chains hold little of the path at all (App. C.4). 

Together, these results show that content follows the training objective: unsupervised chains carry a finished answer across the slots, and per-step supervision lays the path out one step per slot. 

- 6 RQ3: WHAT IS TRANSMITTED ACROSS THE LATENT SLOTS, AND CAN A SETTLED STATE BE REVISED? 

RQ2 showed what each slot contains. RQ3 asks whether that content is merely carried forward or transformed across slots; only the second uses the recurrence that gives a latent chain its capacity for serial computation. 

**Setup.** We measure step size as the cosine distance between consecutive states. To locate the last change in a discrete state sequence, we follow the state-transition approach of Yu et al. (2025): 



<!-- Start of picture text -->
st =  c � P h ¯ t � , L  = max {t  :  st̸ =  st− 1 }. (3)<br><!-- End of picture text -->

Here **h**<sup>¯</sup> _t_ is the mean hidden state across layers, _P_ is a shared random projection, and _c_ is a _K_ -means clustering fitted jointly to the model’s latent and written-step states. This gives all positions a common set of state labels without fitting them to the answer. Chains with no transition are counted separately. A cross-problem null replaces slots with those of other problems at the same positions. A chain settles early when its last change _L_ precedes its null _L_<sup>0</sup> by at least 0.5 slots under all 5 clustering seeds. The reading is unresolved when the null reaches the last slot (App. D.1). The along-answer ratio _r_ measures the share of a step along a fitted answer direction. We call movement answer-directed only when it exceeds a label-permuted refit null (App. D.4). Step size alone is descriptive. 

For mid-chain edits, we retain the first _i_ slots of the original problem and use an edited twin with a different gold answer for the remaining computation. The recycling-model driver splices in the twin’s recorded suffix, while the CODI driver recomputes later slots. We therefore use this battery to measure the answer response, not to infer re-planning from post-edit trajectories. The adaptive rate _A_ ( _i_ ) is the fraction of answers that follow the twin, restricted to problems solved on the twin from scratch. Backbone comparisons use matched problems and are reported separately (App. D.5). 



<!-- Start of picture text -->
(a) GPT-2 (b) Llama-1B-Inst.<br>GSM8k: COCONUT GSM8k: COCONUT .6<br>GSM8k: CODI GSM8k: CODI<br>GSM8k: SIM-COT GSM8k: SIM-COT<br>ProsQA: COCONUT ProsQA: COCONUT<br>ProsQA: CODI ProsQA: CODI .3<br>ProsQA: SIM-COT ProsQA: SIM-COT<br>PrOntoQA: COCONUT PrOntoQA: COCONUT<br>PrOntoQA: CODI PrOntoQA: CODI<br>PrOntoQA: SIM-COT PrOntoQA: SIM-COT 0<br>1 2 3 4 5 1 2 3 4 5<br>step  t step  t<br>cos() h h step size 11 tt −,−<br><!-- End of picture text -->

Figure 3: **Step size along the chain,** measured as 1 _−_ cos( **h** _t,_ **h** _t−_ 1), for every grid cell on **(a)** GPT-2 and **(b)** Llama-3.2-1B-Instruct, on the layer-mean state **h**<sup>¯</sup> _t_ of Eq. 3. Shared colour scale; darker is a larger step size. 

8 

Preprint 



<!-- Start of picture text -->
1<br>0 . 5<br>0<br>0 2 4<br>edit after  i  slots<br>COCONUT GPT-2 CODI GPT-2<br>COCONUT Llama-1B-Inst. CODI Llama-1B-Inst.<br>()  A adaptive rate i<br><!-- End of picture text -->

Figure 4: **Answers after a mid-chain edit.** Adaptive rate _A_ ( _i_ ), the fraction of answers that follow an edit made after _i_ slots, for GPT-2 (solid) and Llama-3.2-1B-Instruct (dashed) on 480-twin sets; every backbone gap exceeds chance after Holm correction (Table 14). After the edit only the prefix belongs to the original problem (App. D.5). 

**Finding 7: On logical tasks, unsupervised and answer-aligned chains settle early; per-step supervision sustains state movement to the last slot and, on ProsQA, toward the answer.** Both the discrete reading and the step size show early settling (App. D.2; Figure 3): settled chains halt state changes up to three slots before their null and remain nearly stationary from the first step. Conversely, per-step chains continue moving to the end. Directional analysis reveals that this movement rarely turns toward the answer: in 11 of 15 cells with a usable answer direction, each step’s along-answer component stays at or below its null. Per-step ProsQA is the one exception confirmed under both probe arms; the other three are not confirmed under both arms (App. D.4). Even there, the state’s identity alone never predicts the answer (Figure 2). As RQ2 implies, a chain whose answer is already readable at its first input has no reason to evolve, whereas per-step supervision forces a new readable step at each slot. On GSM8k the Llama-3.2-1B-Instruct per-step twin settles early like the unsupervised chains, so the split is a finding about the logical tasks (App. D.3). 

**Finding 8: Whether a mid-chain edit revises the answer is set by the backbone, not by the mechanism or the supervision.** Disrupting settled states mid-chain reveals a split by backbone. On GPT-2, answers remain locked to the original prefix: the adaptive rate falls at each later edit point in every consulted cell, directly measuring premature commitment (Wu et al., 2026). On Llama-3.2-1B-Instruct, the answer follows the edit: _A_ ( _i_ ) stays high under the same edits on matched problems (Figure 4). A held answer on GPT-2 reflects a readout anchored in the prefix slots; on Llama-3.2-1B-Instruct, the same readout follows the twin. 

Together, these results show that the recurrence is largely unused for serial computation. Answer aligned chains transmit a state fixed at the question; per-step supervision keeps the state moving, though only on ProsQA is that movement confirmed as answer-directed. 

# 7 DISCUSSION 

## 7.1 A TAXONOMY OF LATENT CHAINS 

The three RQs describe different aspects of the same chains. We now combine them to summarize the behaviors observed in our grid (Figure 5). Deletion and substitution determine the use category. Content probes and state dynamics describe the profile within that category. Readability does not override an intervention result, and cells with unresolved measurements are left unclassified. 

Inert chains are called _carriers_ when they carry a readable answer and settle early, or _empty_ when little is readable under our probes. Among chains with the placeholder signature, _bare placeholders_ settle early with little content, while _laid-out placeholders_ contain ordered steps and continue changing. Content-used chains are _assembling_ when they show an ordered step layout and sustained state changes, or _unstructured_ when no such layout is recovered. These names summarize the measured profiles. In particular, “assembling” does not establish that slots causally correspond decoded step. The full decision rules, thresholds and per-cell assignments are in App. F. 

**Where the cells land.** The taxonomy (Figure 5) places cells in all six leaves. Every inert chain we profiled is either a carrier or empty. Both placeholders occur on Llama-3.2-1B-Instruct/ProsQA, while content-consulted chains are assembling on the logical tasks and unstructured on GSM8k. The full census and node thresholds appear in App. F (Table 16). 

**Each leaf predicts an intervention not used to define it.** This makes the taxonomy predictive rather than descriptive: carriers are unaffected by corruption, placeholders remain immune even to 

9 

Preprint 

a different-answer donor at twice the natural norm, and the only chain helped by donor thoughts is classified as assembling (App. E.2). 

**Reading a latent trace certifies representation, not computation.** Our results reconcile prior findings once we distinguish what a chain represents from what the model uses. The placeholder signature reported by Zhang et al. (2025) appears in two cells, whereas COCONUT is a carrier on our logical tasks. The collapsed superposition reported by Rizvi-Martel et al. (2026) is consistent with what carriers hold, while the staged causal structure and non-local routing of Li et al. (2026) match our consulted GSM8k leaf. 

**Implications for agents.** LLM agents chain many reasoning steps to act, recommend, optimize content and manage memory (Yu et al., 2026c; Huang et al., 2025a; Yu et al., 2026b; Zhou et al., 2026). If such agents adopt latent chains, a readable trace would not certify the computation behind an action, which matters for auditing and securing them (Yu et al., 2026a; Wang et al., 2025). 

# 8 CONCLUSION 

We identify three separate properties of latent chains. First, the model relies on a chain only when the task requires it or per-step supervision installs that reliance. Second, the chains that encode the most are the ones the model does not use: their answers are already readable before the chain begins, and the slots only carry them. Third, most chains transmit a fixed state from the third slot onward; on the logical tasks, only per-step supervision keeps the state changing, and on ProsQA that movement is directed toward the answer. The three properties are thus separate, and a claim about latent reasoning should say which of them it concerns. 

## USE OF LARGE LANGUAGE MODELS 

In this work, we used generative AI tools to implement analysis code, to provide feedback on the experimental design and on the interpretation of results, and to help draft the paper, its figures and its LaTeX. 

# REFERENCES 

- Darpan Aswal, Thomas Palmeira Ferraz, Yongxin Zhou, and Maxime Peyrard. Observable patterns are not explanations: A causal-geometric analysis of latent reasoning models. _arXiv preprint arXiv:2606.12689_ , 2026. 

- Jeffrey Cheng and Benjamin Van Durme. Compressed chain of thought: Efficient reasoning through dense representations. _arXiv preprint arXiv:2412.13171_ , 2024. 

- Karl Cobbe et al. Training verifiers to solve math word problems. _arXiv preprint arXiv:2110.14168_ , 2021. 

- Yingqian Cui, Zhenwei Dai, Bing He, Zhan Shi, Hui Liu, Rui Sun, Zhiji Liu, Yue Xing, Jiliang Tang, and Benoit Dumoulin. How do latent reasoning methods perform under weak and strong supervision? _arXiv preprint arXiv:2602.22441_ , 2026. 

- Yuntian Deng, Yejin Choi, and Stuart Shieber. From explicit CoT to implicit CoT: Learning to internalize CoT step by step. _arXiv preprint arXiv:2405.14838_ , 2024. 

- Connor Dilgren and Sarah Wiegreffe. Are latent reasoning models easily interpretable? _arXiv preprint arXiv:2604.04902_ , 2026. 

- Sabari Iyyappan Duraipandian, Shreya Sanjay Boyane, Manju Nagesh, Jerome Francis, Archana Vaidheeswaran, and Kevin Zhu. Interpreting latent CoT reasoning as dynamical systems. In _ICML 2026 Workshop on Foundations of Deep Generative Models (FoGen)_ , 2026. arXiv:2607.09698. 

- Yanai Elazar, Shauli Ravfogel, Alon Jacovi, and Yoav Goldberg. Amnesic probing: Behavioral explanation with amnesic counterfactuals. _Transactions of the Association for Computational Linguistics_ , 9:160–175, 2021. 

10 

Preprint 

- Jonas Geiping, Sean McLeish, Neel Jain, John Kirchenbauer, Siddharth Singh, Brian R. Bartoldson, Bhavya Kailkhura, Abhinav Bhatele, and Tom Goldstein. Scaling up test-time compute with latent reasoning: A recurrent depth approach. In _Advances in Neural Information Processing Systems (NeurIPS)_ , 2025. 

- Sachin Goyal, Ziwei Ji, Ankit Singh Rawat, Aditya Krishna Menon, Sanjiv Kumar, and Vaishnavh Nagarajan. Think before you speak: Training language models with pause tokens. In _International Conference on Learning Representations (ICLR)_ , 2024. 

- Shibo Hao, Sainbayar Sukhbaatar, DiJia Su, Xian Li, Zhiting Hu, Jason Weston, and Yuandong Tian. Training large language models to reason in a continuous latent space. In _Conference on Language Modeling (COLM)_ , 2025. 

- Chengkai Huang, Junda Wu, Yu Xia, Zixu Yu, Ruhan Wang, Tong Yu, Ruiyi Zhang, Ryan A. Rossi, Branislav Kveton, Dongruo Zhou, Julian McAuley, and Lina Yao. Towards agentic recommender systems in the era of multimodal large language models. _arXiv preprint arXiv:2503.16734_ , 2025a. 

- Zihan Huang, Junda Wu, Rohan Surana, Raghav Jain, Tong Yu, Raghavendra Addanki, David Arbour, Sungchul Kim, and Julian McAuley. Traceable and explainable multimodal large language models: An information-theoretic view. In _Second Conference on Language Modeling (COLM)_ , 2025b. 

- Zihan Huang, Xintong Li, Rohan Surana, Tong Yu, Rui Wang, Julian McAuley, Jingbo Shang, and Junda Wu. AMPS: Adaptive modality preference steering via functional entropy. _arXiv preprint arXiv:2602.12533_ , 2026. 

- Xunyi Jiang, Junda Wu, Yuxin Xiong, Sheldon Yu, Tong Yu, David Arbour, Ritwik Sinha, Julian McAuley, and Hongyi Wen. Toward latent language model skills steering and optimization: An empirical study. _arXiv preprint arXiv:2608.29459_ , 2026. 

- Tamera Lanham, Anna Chen, Ansh Radhakrishnan, Benoit Steiner, Carson Denison, Danny Hernandez, Dustin Li, Esin Durmus, Evan Hubinger, Jackson Kernion, et al. Measuring faithfulness in chain-of-thought reasoning. _arXiv preprint arXiv:2307.13702_ , 2023. 

- Zirui Li, Xuefeng Bai, Kehai Chen, Yizhi Li, Jian Yang, Chenghua Lin, and Min Zhang. Dynamics within latent chain-of-thought: An empirical study of causal structure. In _Proceedings of the 43rd International Conference on Machine Learning (ICML)_ , 2026. 

- Xiaoyu Liu, Paiheng Xu, Junda Wu, Jiaxin Yuan, Yifan Yang, Yuhang Zhou, Fuxiao Liu, Tianrui Guan, Haoliang Wang, Tong Yu, Julian McAuley, Wei Ai, and Furong Huang. Large language models and causal inference in collaboration: A comprehensive survey. In _Findings of the Association for Computational Linguistics: NAACL 2025_ , pp. 7668–7684, 2025. 

- Xiaofan Lu, Yixiao Zeng, Feiyang Ma, Zixu Yu, and Marco Levorato. Improving multi-candidate speculative decoding. In _NeurIPS 2024 Workshop on Efficient Natural Language and Speech Processing (ENLSP)_ , 2024. arXiv:2409.10644. 

- Gagan Mundada, Zihan Huang, Rohan Surana, Sheldon Yu, Jennifer Yuntong Zhang, Xintong Li, Tong Yu, Lina Yao, Jingbo Shang, Julian McAuley, and Junda Wu. WS-GRPO: Weakly-supervised group-relative policy optimization for rollout-efficient reasoning. _arXiv preprint arXiv:2602.17025_ , 2026. 

- Koyena Pal, Jiuding Sun, Andrew Yuan, Byron C. Wallace, and David Bau. Future lens: Anticipating subsequent tokens from a single hidden state. In _Proceedings of the 27th Conference on Computational Natural Language Learning (CoNLL)_ , 2023. 

- Jacob Pfau, William Merrill, and Samuel R. Bowman. Let’s think dot by dot: Hidden computation in transformer language models. In _First Conference on Language Modeling (COLM)_ , 2024. 

- Abhilasha Ravichander, Yonatan Belinkov, and Eduard Hovy. Probing the probing paradigm: Does probing accuracy entail task relevance? In _Proceedings of the 16th Conference of the European Chapter of the Association for Computational Linguistics (EACL)_ , pp. 3363–3377, 2021. 

- Michael Rizvi-Martel, Guillaume Rabusseau, and Marius Mosbach. The illusion of superposition? a principled analysis of latent thinking in language models. _arXiv preprint arXiv:2604.06374_ , 2026. 

11 

Preprint 

- Abulhair Saparov and He He. Language models are greedy reasoners: A systematic formal analysis of chain-of-thought. In _International Conference on Learning Representations (ICLR)_ , 2023. 

- Zhenyi Shen, Hanqi Yan, Linhai Zhang, Zhanghao Hu, Yali Du, and Yulan He. CODI: Compressing chain-of-thought into continuous space via self-distillation. In _Proceedings of the 2025 Conference on Empirical Methods in Natural Language Processing (EMNLP)_ , pp. 677–693, 2025. 

- Rohan Surana, Xintong Li, Sheldon Yu, Yiran Jenny Shen, Chuhan Wang, Tong Yu, Prithviraj Ammanabrolu, Jingbo Shang, Julian McAuley, and Junda Wu. MASS-DPO: Multi-negative active sample selection for direct policy optimization. _arXiv preprint arXiv:2605.10784_ , 2026a. 

- Rohan Surana, Gagan Mundada, Xunyi Jiang, Chuhan Wang, Zhenwei Tang, Difan Jiao, Zihan Huang, Yuxin Xiong, Junda Wu, Sheldon Yu, Xintong Li, Raghav Jain, Nikki Kuang, Sizhe Zhou, Bowen Jin, Zhendong Chu, Tong Yu, Ryan Rossi, Kuan-Hao Huang, Jingbo Shang, Jiawei Han, and Julian McAuley. Generate, filter, control, replay: A comprehensive survey of rollout strategies for LLM reinforcement learning. _Transactions on Machine Learning Research (TMLR)_ , 2026b. arXiv:2605.02913. 

- Rui Wang, Junda Wu, Yu Xia, Tong Yu, Ruiyi Zhang, Ryan Rossi, Subrata Mitra, Lina Yao, and Julian McAuley. CachePrune: Teaching LLMs what not to follow via KV-cache editing. _arXiv preprint arXiv:2504.21228_ , 2025. 

- Hui Wei, Junda Wu, Sheldon Yu, Sizhe Zhou, Yizhu Jiao, Ming Zhong, Bowen Jin, Tong Yu, Shijia Pan, Jiawei Han, and Julian McAuley. How hard does it think? analyzing step-aware reasoning energy in LLM chain-of-thought trajectories. _arXiv preprint arXiv:2607.28674_ , 2026a. 

- Xilin Wei, Xiaoran Liu, Yuhang Zang, Xiaoyi Dong, Yuhang Cao, Jiaqi Wang, Xipeng Qiu, and Dahua Lin. SIM-CoT: Supervised implicit chain-of-thought. In _International Conference on Learning Representations (ICLR)_ , 2026b. 

- Junda Wu, Tong Yu, Rui Wang, Zhao Song, Ruiyi Zhang, Handong Zhao, Chaochao Lu, Shuai Li, and Ricardo Henao. InfoPrompt: Information-theoretic soft prompt tuning for natural language understanding. In _Advances in Neural Information Processing Systems (NeurIPS)_ , volume 36, pp. 61060–61084, 2023. 

- Junda Wu, Tong Yu, Xiang Chen, Haoliang Wang, Ryan Rossi, Sungchul Kim, Anup Rao, and Julian McAuley. DeCoT: Debiasing chain-of-thought for knowledge-intensive tasks in large language models via causal intervention. In _Proceedings of the 62nd Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers)_ , pp. 14073–14087, 2024. 

- Junda Wu, Xintong Li, Ruoyu Wang, Yu Xia, Yuxin Xiong, Jianing Wang, Tong Yu, Xiang Chen, Branislav Kveton, Lina Yao, Jingbo Shang, and Julian McAuley. OCEAN: Offline chain-of-thought evaluation and alignment in large language models. In _International Conference on Learning Representations (ICLR)_ , 2025. 

- Junda Wu, Yuxin Xiong, Xintong Li, Sheldon Yu, Zhengmian Hu, Tong Yu, Rui Wang, Xiang Chen, Jingbo Shang, and Julian McAuley. CTRLS: Chain-of-thought reasoning via latent state transition. In _Proceedings of the 29th International Conference on Artificial Intelligence and Statistics (AISTATS)_ , 2026. 

- Yuxin Xiong, Xunyi Jiang, Rohan Surana, Xintong Li, Sheldon Yu, Nikki Lijing Kuang, Ryan A. Rossi, Jingbo Shang, Tong Yu, Julian McAuley, and Junda Wu. RRPO: Reference-relative policy optimization with stratified conditional rollouts. _arXiv preprint arXiv:2607.18470_ , 2026. 

- Sohee Yang, Elena Gribovskaya, Nora Kassner, Mor Geva, and Sebastian Riedel. Do large language models latently perform multi-hop reasoning? In _Proceedings of the 62nd Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers)_ , 2024. 

- Sheldon Yu, Yuxin Xiong, Junda Wu, Xintong Li, Tong Yu, Xiang Chen, Ritwik Sinha, Jingbo Shang, and Julian McAuley. Explainable chain-of-thought reasoning: An empirical analysis on state-aware reasoning dynamics. In _Findings of the Association for Computational Linguistics: EMNLP_ , 2025. 

12 

Preprint 

- Sheldon Yu, Yingcheng Sun, Hanqing Guo, and Qianqian Tong. A fraud-detection-inspired framework for LLM agents security. In _KDD 2026 Workshop on Evaluation and Trustworthiness of Agentic AI_ , 2026a. 

- Sheldon Yu, Rui Wang, Tong Yu, Sungchul Kim, Doga Dogan, Junda Wu, and Julian McAuley. Agent2UCB: Agentic system for generative engine optimization. _arXiv preprint arXiv:2608.29063_ , 2026b. 

- Sheldon Yu, Junda Wu, Xintong Li, Nikki Lijing Kuang, Sizhe Zhou, Tong Yu, Jiawei Han, Jingbo Shang, and Julian McAuley. OLIVIA: Online learning via inference-time action adaptation for decision making in LLM ReAct agents. In _Proceedings of the 2026 Conference on Empirical Methods in Natural Language Processing (EMNLP)_ , 2026c. arXiv:2605.11169. 

- Sheldon Yu, Tong Yu, Xunyi Jiang, Rohan Surana, Gagan Mundada, Sungchul Kim, Lina Yao, Julian McAuley, and Junda Wu. Can we break LLMs out of self-loops? fine-grained reasoning control with activation steering. _arXiv preprint arXiv:2607.18100_ , 2026d. 

- Yuyi Zhang, Boyu Tang, Tianjie Ju, Sufeng Duan, and Gongshen Liu. Do latent tokens think? a causal and adversarial analysis of chain-of-continuous-thought. _arXiv preprint arXiv:2512.21711_ , 2025. 

- Sizhe Zhou, Sheldon Yu, Hui Wei, Junda Wu, Siru Ouyang, Yizhu Jiao, Shijia Pan, Julian McAuley, Yu Zhang, Tong Yu, and Jiawei Han. Filesystem-based memory for LLM agents: Organization, evolution, and sustainability. _arXiv preprint arXiv:2607.26637_ , 2026. 

- Hanlin Zhu, Shibo Hao, Zhiting Hu, Jiantao Jiao, Stuart Russell, and Yuandong Tian. Reasoning by superposition: A theoretical perspective on chain of continuous thought. In _Advances in Neural Information Processing Systems (NeurIPS)_ , 2025. 

# A EXPERIMENTAL DETAILS 

## A.1 MODELS AND THE GRID 

Table 2: **The model axis.** Input to each slot, what supervises the slots, the slot budget and the grid cells per model. “ours”: trained by us; _†_ : trained at COCONUT’s slot budget (the released SIM-COT-COCONUT checkpoint with 10 slots is the parity anchor, App. E.2). 

|**Model**|**Input to slot**_k_+1|**What supervises the slots**|**Slots **|**Cells (GPT-2;**<br>**Llama-1B-**<br>**Inst. twins)**|
|---|---|---|---|---|
|COCONUT|last hidden state at slot _k_,<br>recycled as the next input<br>embedding|nothing beyond the answer loss|6|GSM8k, ProsQA (_×_2), PrOn-<br>toQA; all three twinned|
|continued (control)|identical to COCONUT|nothing; base continued for SIM-<br>COT-COCONUT’s schedule, aux-<br>iliary loss= 0|6<br>|ProsQA (ours; Llama-1B-Inst.<br>twin ours)|
|SIM-COT-COCONUT|identical to COCONUT|per-step content: an auxiliary de-<br>coder reconstructs written step_k_<br>from slot _k_; discarded at infer-<br>ence|6<sup>_†_</sup>|GSM8k,<br>ProsQA,<br>PrOn-<br>toQA (all ours);<br>ProsQA<br>and GSM8k twins (ours);<br>PrOntoQA twin at a swept<br>checkpoint (ours)|
|CODI|recycled state through a<br>projection network|answer-position alignment: self-<br>distillation from the model’s own<br>written pathway|6|GSM8k, ProsQA, PrOntoQA;<br>all three twinned|



**Parity.** No analysis runs on a checkpoint before it reproduces its published accuracy. On ProsQA our frozen 300-problem prefixes score above the published numbers; our scorer on the original full split reproduces the published table to within 0 _._ 002 (0.818 against 0.816), so the gap comes from the split, not the scoring, and no within-paper contrast is affected. 

13 

Preprint 



<!-- Start of picture text -->
RQ1: deletion RQ1: substitution Use Profile (RQ2 + RQ3)<br>do correct answers change? does a substitute move an answer? test outcome readability & state dynamics<br>readable<br>Carrier<br>unchanged Inert<br>unreadable Empty<br>Delete<br>the chain<br>state f i xed Bare placeholder<br>unmoved Placeholder<br>changed<br>state changing<br>Laid-out placeholder<br>Replace<br>the contents<br>structured Assembling<br>moved<br>Content used<br>unstructured<br>Unstructured<br><!-- End of picture text -->

Figure 5: **A taxonomy based on the three RQs.** Deletion and content replacement distinguish causal-use outcomes. Readability and state movement describe the profile within each outcome. Unresolved cases are not assigned to a leaf. 

## A.2 INTERVENTIONS, PROBES AND EDITS 

**Interventions.** Each condition replaces the vector fed at a slot, and downstream slots recompute from it. _Noise_ is an isotropic Gaussian draw rescaled to the mean natural slot norm at that position; it matches magnitude only and is near-orthogonal to the vector it replaces. _Dataset mean_ is the mean slot vector over the evaluation set, and _donor_ is another problem’s recorded vector at the same slot. The mean and donor substitutes stay nearly parallel to natural slot vectors (cosine 0 _._ 98–1 _._ 00), so noise probes the removal of content and mean and donor its replacement by wrong content. 

**Probes.** Probes are PCA to 30 dimensions followed by logistic regression, five-fold cross-validated over problems, against a label null permuted 200 times; on ProsQA a full-dimension ridge arm is added and a verdict is stated alone only where both arms agree. Each cell reports its minimum detectable effect, and cells that could not resolve an effect are excluded from verdicts rather than counted as nulls. 

**Mid-chain edits.** An edit is valid only if the pre-edit answer is unreachable in the edited problem (0.810 of GSM8k twins survive, 0.640 on ProsQA). Analysis is restricted to problems the model solves from scratch, and an answer-preserving twin controls for editing itself: flip-minus-control displacement is +0 _._ 25 to +0 _._ 40 against null 95th percentiles of 0.04–0.07. The backbone comparison was enlarged once, to 480 twins set by a power calculation under a protocol frozen before scoring; gaps that had reached 83%–86% of their minimum detectable effect before the enlargement cleared it after. 

- A.3 THE TAXONOMY 

- B RQ1 SUPPLEMENT: DELETION AND SUBSTITUTION 

GPT-2 and Llama-3.2-1B-Instruct are reported apart and never pooled. 

- B.1 REPLICATION AND TRAINING-TIME CONTROLS 

Table 3: **The three control cells under deletion** , in the format of Table 1. The second training is an independent COCONUT/ProsQA run on GPT-2; the loss-off controls continue the checkpoint of each backbone for the per-step twin’s schedule with the auxiliary loss weighted to zero (Section 3.2). 

|**Control**|**Backbone**|_C_0|_C_1|helped/hurt|verdict|
|---|---|---|---|---|---|
|2nd training|GPT-2|0.973|0.977|0/1|inert|
|loss off|GPT-2|0.970|0.973|0/1|inert|
|loss off|Llama-1B-Inst.|0.877|0.850|16/8|unresolved|



14 

Preprint 

The second training agrees with the primary cell on every condition within 0.010 (Section 4). The GPT-2 loss-off control is as inert as the cell it continues; the Llama-3.2-1B-Instruct control moves answers both ways below its MDE (0.031) and is unresolved. 

## B.2 TRUNCATION 

Table 4: **Accuracy by slots kept.** _k_ =0 is full deletion ( _C_ 1), _all_ is the intact chain ( _C_ 0); the interior conditions keep two and four slots. 

|**Cell**|_k_=0|_k_=2|_k_=4|**all**|**shape**|
|---|---|---|---|---|---|
|_GPT-2 — the supervision grid_||||||
|COCONUT/GSM8k|0.103|0.197|0.260|0.333|monotone|
|COCONUT/ProsQA|0.973|0.970|0.973|0.973|flat|
|COCONUT/PrOntoQA|0.993|0.993|0.993|0.990|flat|
|SIM-COT-COCONUT/GSM8k|0.080|0.203|0.270|0.360|monotone|
|SIM-COT-COCONUT/ProsQA|0.800|0.960|0.993|0.993|monotone|
|SIM-COT-COCONUT/PrOntoQA|0.827|0.857|0.913|1.000|monotone|
|CODI/GSM8k|0.263|0.287|0.387|0.430|monotone|
|CODI/ProsQA|0.850|0.867|0.853|0.853|flat|
|CODI/PrOntoQA|0.940|0.937|0.940|0.933|flat|
|_Llama-3.2-1B-Instruct — the backb_|_one twi_|_ns_||||
|COCONUT/GSM8k|0.253|0.367|0.373|0.370|saturates early|
|CODI/GSM8k|0.360|0.487|0.453|0.553|dips at_k_=4|
|SIM-COT-COCONUT/GSM8k|0.307|0.383|0.387|0.390|saturates early|



Truncation keeps the first _k_ slots and inserts the end-of-thought marker, so _k_ =0 is deletion and _k_ = _T_ the intact chain. On GPT-2 every inert cell is flat at all depths and every consulted cell rises monotonically, so the shape tracks reliance rather than architecture; the last two slots of every consulted GSM8k cell still carry 24%–32% of the deletion gap. On Llama-3.2-1B-Instruct the GSM8k curves saturate early: the model has finished, not that thinking hurts. 

## B.3 SUBSTITUTION: PER-CELL CONTRASTS 

Table 5: **Substitution, per cell.** Change in accuracy against the intact chain when every slot is replaced by noise, by the dataset-mean vector or by another problem’s recorded thoughts (donor), and the donor-versus-deletion contrast. Discordant pairs read donor-worse / deletion-worse; _p_ is McNemar. GPT-2 and Llama-3.2-1B-Instruct are never pooled. 

|**Cell**|**noise**|**mean**|**donor**|**donor vs. deletion**|
|---|---|---|---|---|
|_GPT-2 — the supervision grid_|||||
|COCONUT/GSM8k|-0.243|-0.220|-0.307|donor worse 27/4,_p_=0_._000|
|SIM-COT-COCONUT/GSM8k|-0.290|-0.263|-0.333|donor worse 20/4,0_._053_>_0_._048|
|SIM-COT-COCONUT/PrOntoQA|-0.157|-0.440|-0.507|donor worse 124/24,0_._333_>_0_._116|
|CODI/GSM8k|-0.370|-0.283|-0.380|donor worse 73/9,_p_=0_._000|
|SIM-COT-COCONUT/ProsQA|-0.047|-0.073|-0.077|**donor above deletion**: 14/49,0_._117_>_0_._074|
|CODI/ProsQA|-0.787|0.000|0.000|bounded (9/10; needs_N>_30000)|
|COCONUT/ProsQA|0.000|0.000|0.000|not applicable (inert under deletion)|
|COCONUT/PrOntoQA|+0.003|+0.003|+0.003|not applicable (inert under deletion)|
|CODI/PrOntoQA|-0.020|+0.003|+0.003|not applicable (inert under deletion)|
|_Llama-3.2-1B-Instruct — the backb_|_one twins_||||
|CODI/GSM8k|-0.423|-0.247|-0.373|donor worse 66/12,_p_=0_._000|
|COCONUT/GSM8k|-0.060|-0.047|-0.080|bounded (needs_N≈_1800; pool 1319)|
|SIM-COT-COCONUT/GSM8k|-0.093|-0.070|-0.087|bounded (44/43,_p_=1_._000; needs_N≈_271000; pool 1319)|
|CODI/ProsQA|0.000|0.000|0.000|donor above deletion: 0/13,_p_=0_._000|
|COCONUT/ProsQA|0.000|0.000|0.000|not applicable (inert under deletion)|
|COCONUT/PrOntoQA|+0.003|0.000|0.000|not applicable (inert under deletion)|
|CODI/PrOntoQA|0.000|0.000|+0.003|not applicable (inert under deletion)|
|SIM-COT-COCONUT/ProsQA|0.000|0.000|0.000|donor above deletion: no substitute moves an answer (placeholder)|
|SIM-COT-COCONUT/PrOntoQA|0.000|0.000|0.000|not applicable (inert under deletion)|



Across the eighteen cells the tally is 5 donor worse than deletion, 7 not applicable, 3 bounded and 3 with the donor above deletion. In every content-used GSM8k cell and on PrOntoQA, another problem’s thoughts cost more than none, an ordering a format account of ablation damage cannot produce; on per-step ProsQA, by contrast, a donor’s thoughts beat having none. 

15 

Preprint 

B.4 THE DIRECTION-BY-SCALE CONTROL 

Table 6: **Direction-by-scale** 2 _×_ 2 on the pre-registered cell list, noise seed reused. Columns: random direction at the noise norm _ε_ and at the norm of the dataset-mean vector; mean direction at its own <u>norm and at</u> _<u>ε</u>_ <u>.</u> 

|**Cell**|rand@_ε_|rand@_∥µ∥_|mean@_∥µ∥_|mean@_ε_|**reading**|
|---|---|---|---|---|---|
|_GPT-2 — the supervision grid_||||||
|CODI/ProsQA|-0.787|-0.790|0.000|0.007|direction|
|CODI/GSM8k|-0.370|-0.320|-0.283|-0.297|direction|
|COCONUT/GSM8k|-0.243|-0.257|-0.220|-0.223|mixed (all four within 0.037)|
|SIM-COT-COCONUT/PrOntoQA|-0.157|-0.150|-0.440|-0.440|direction|
|_Llama-3.2-1B-Instruct — the back_|_bone twins_|||||
|CODI/GSM8k|-0.423|-0.420|-0.247|-0.247|direction|
|SIM-COT-COCONUT/GSM8k|-0.093|-0.080|-0.070|-0.070|mixed (all four within 0.023)|



CODI/ProsQA does not read its chain for content (a donor changes zero answers), yet needs whatever occupies the slots to lie on its training manifold; its Llama-3.2-1B-Instruct twin drops even that, a clean placeholder signature. On SIM-COT-COCONUT/PrOntoQA the dataset-mean thought is far more damaging than a random one at both norms. On the per-step Llama-3.2-1B-Instruct/GSM8k twin the four deltas lie within 0.023 of each other, so direction and scale cannot be separated there. 

- C RQ2 SUPPLEMENT: PROBING 

- C.1 THE ANSWER THROUGH DEPTH AND BY SLOT 



<!-- Start of picture text -->
1<br>.5<br>probe of record<br>ridge<br>ridge (2nd training)<br>0<br>input mid output<br>layer<br>answer probe accuracy<br><!-- End of picture text -->

Figure 6: **The unsupervised chain’s answer through the stack** at the first slot (COCONUT/ProsQA, GPT-2), under both probe arms and on the second training. 

The answer is present at the slot’s input layer, the question’s final hidden state, weaker mid-stack and re-linearised at the output, under both probe arms and on the second training (Figure 6). Under the probe of record it reads 0.760 at the embedding layer, 0.063 at the mid-stack trough and 0.753 at the output (0.933, 0.497 and 0.907 under ridge). By slot, the unsupervised chain runs from 0.597 to 0.607, while the supervised chain is unreadable at its first two slots and reaches 0.963 at the last. 

- C.2 POSITION-BY-LAYER SWEEP 

- C.3 ACCUMULATION ON GSM8K 

Accumulation appears in every GPT-2 recycling cell (first-to-last gains +0.23 to +0.29, _p <_ 0 _._ 0001) and, at the readout’s own resolution, on the Llama-3.2-1B-Instruct per-step twin, and in no other cell. Cross-backbone amounts are not compared. 

- C.4 LAYOUT AND HELD-OUT CELLS 

The replication checkpoint agrees with the primary in both arms. The two answer-aligned cells fail localisation under both arms (on-path accuracy 0.026–0.107 against the supervised cell’s 0.034– 0.872), and their degree-matched specificity control flips with the probe arm, so specificity there is unresolved. Both arms are linear, so “holds little” is a statement about linear accessibility. 

16 

Preprint 

Table 7: **Position** _×_ **layer sweep** under both probe arms. _cleared_ : cells above their own permutation null; _≥_ 5 _×_ : cells at five times chance; _peak_ : the strongest cell and its location. Numeric rows use chance 0.200 and MDE 0.238; concept rows 0.026 and 0.042. The ridge arm exists on ProsQA only. The last layer column (12 on GPT-2, 16 on Llama-1B-Inst.) is the representation Figure 2 reports. 

|**Cell**|**Task / arm**|**cleared**|_≥_5_×_ **peak **|**at**|
|---|---|---|---|---|
|_GPT-2_|||||
|COCONUT|ProsQA, record|78/78|71<br>**0.820**|p2 L0|
||ProsQA, ridge|78/78|78<br>**0.927**|p0 L0|
|COCONUT<sup>_′_</sup>|ProsQA, record|78/78|66<br>**0.823**|p5 L1|
||ProsQA, ridge|78/78|78<br>**0.933**|p0 L0|
|SIM-COT-COCONUT|ProsQA, record|56/78|54<br>**0.967**|p5 L7|
||ProsQA, ridge|55/78|54<br>**0.987**|p5 L10|
|CODI|ProsQA, record|27/78|0<br>0.100|p0 L1|
||ProsQA, ridge|20/78|7<br>0.177|p2 L1|
|CODI|GSM8k|78/78|—<br>0.417|p4 L12|
|SIM-COT-COCONUT(10 sl.)|GSM8k|130/130|—<br>0.650|p9 L5|
|_Llama-3.2-1B-Instruct_|||||
|COCONUT|ProsQA, record|102/102|86<br>0.217|p4 L7|
||ProsQA, ridge|102/102|102<br>**0.797**|p2 L2|
|CODI|ProsQA, record|63/102|6<br>0.220|p1 L7|
||ProsQA, ridge|70/102|32<br>0.410|p1 L6|



Table 8: **Content accumulation across slots on GSM8k,** target magnitude of the final answer <u>(chance 0.200, MDE 0.238):</u> first-slot and last-slot accuracy and their difference. 

|**Cell**|**Mechanism**|**first**|**last**|∆|**Profile**|
|---|---|---|---|---|---|
|_GPT-2_||||||
|COCONUT|recycling|0.310|0.587|**+0.277**|builds|
|SIM-COT-COCONUT(6 sl.)|recycling+per-step|0.320|0.553|**+0.233**|builds|
|SIM-COT-COCONUT(10 sl.)|recycling+per-step|0.320|0.607|**+0.287**|builds|
|CODI|distillation|0.407|0.377|-0.030|flat (_p_=0_._452)|
|_Llama-3.2-1B-Instruct_||||||
|COCONUT|recycling|0.370|0.383|+0.013|flat (_p_=0_._736)|
|CODI|distillation|0.393|0.380|-0.013|flat (_p_=0_._737)|
|SIM-COT-COCONUT(6 sl.)|recycling+per-step|0.363|0.487|0.123|builds at the MDD (0.112; App. E.1)|



C.5 ONE CANDIDATE AT A TIME 

Each ProsQA candidate is scored with its own binary probe, since a multinomial softmax couples the two scores and manufactures anti-correlation (-0.94 on synthetic data). Problems on which both read from the same slot are counted against a bar fixed before measurement at 30% (co-occurrence null 0.0025, MDE 0.0072); no cell reaches it in either arm. Where the question cannot be asked (CODI on GPT-2 has no readable answer, PrOntoQA is yes/no, GSM8k has no candidate list) the cell is not applicable rather than negative. 

Table 9: **Layout on ProsQA: cells held out of the body and the chain funnel** under both probe arms (record / ridge). _elig._ / _both_ : eligible slots and the pooled both-readable rate at the adjudicating slot; _present_ : path cells present of 24; _local._ : localisation; _off-path_ : live off-path cells. COCONUT<sup>_′_</sup> is the independently trained replication checkpoint. 

|**Cell**|**Superv.**|**elig.**|**both**|**present**|**local.**|**off-path**|**Chain verdict**|
|---|---|---|---|---|---|---|---|
|_GPT-2_||||||||
|COCONUT(primary)|none|6/6|0.080 / 0.090|15/24 / 23/24|—|0/24 / 0/24|present, not localised (both arms)|
|COCONUT<sup>_′_ </sup>(replication)|none|6/6|0.100 / 0.067|18/24 / 24/24|—|0/24 / 0/24|present, not localised (both arms)|
|SIM-COT-COCONUT<br>CODI|per-step<br>aligned|5/6<br>0/6 / 0/6|0.067 / 0.083<br>n/a|18/24 / 20/24<br>15/24 / 18/24|✓<br>—|0/24 / 0/24<br>4/24 / 0/24|localised and ordered (both arms)<br>not localised; specificity probe-dependent|
|_Llama-3.2-1B-Instruct_||||||||
|COCONUT<br>CODI|none<br>aligned|6/6<br>0/6 / 6/6|0.017 / 0.060<br>n/a / 0.023|11/24 / 12/24<br>13/24 / 17/24|—<br>—|0/24 / 0/24<br>0/24 / 2/24|present, not localised (both arms)<br>not localised; specificity probe-dependent|



17 

Preprint 

Table 10: **One candidate at a time.** Rate at which both offered ProsQA answers are readable from the same slot, at each cell’s most generous eligible slot, under both probe arms, against a bar of 90 problems of 300; ceilings are the readout’s measured sensitivity <u>per arm.</u> 

|**Cell**|**Superv.**|**elig.**|**slot**|**bot**<br>**record**|**h**<br>**ridge**|**Verdict**|
|---|---|---|---|---|---|---|
|_GPT-2_(ceiling 0.817 re<br>COCONUT|cord, 1.00<br>none|0 ridge)<br>6/6|p0|**0.080**|**0.090**|sub-bar, both arms|
|SIM-COT-COCONUT|per-step|5/6|p4|**0.067**|**0.083**|sub-bar, both arms|
|_Llama-3.2-1B-Instruct_|(ceiling 0.|627 record|, 0.96|0 ridge)|||
|COCONUT|none|6/6|p4|**0.017**|**0.060**|sub-bar, both arms|
|CODI|aligned|0/6, 6/6|p0|n/a|**0.023**|sub-bar, ridge only|



# D RQ3 SUPPLEMENT: DYNAMICS 

## D.1 STATE-MACHINE SETTINGS 

Settling needs an event rather than a threshold, so we read the last slot at which a discrete state label changes, following the state-transition view of written reasoning (Yu et al., 2025). The projection _P_ of Eq. 3 is a shared random Gaussian map to 128 dimensions rather than a fitted one, so state labels cannot be tuned toward the answer, and it is shared across slots and across latent and written states, so a label means the same thing at every position. The clustering _c_ is one _K_ -means fitted jointly over the model’s latent and written-step states. Every _K ∈{_ 5 _,_ 8 _,_ 12 _}_ is reported and none is privileged, and a verdict is stated only where all 5 clustering seeds agree (146 of 153 verdicts are unanimous). Nulls replace slot _t_ of one problem with slot _t_ of another (200 draws); the settling floor is 0.5 slots, and the reading is unresolved when the null itself sits at the last slot. A mid-chain edit keeps **h** 0: _i−_ 1 and continues on a twin whose gold answer differs by one changed quantity; an output that keeps the original answer is _rigid_ . 

## D.2 SETTLING 

Table 11: **When the chain stops changing.** Slot of the last state transition at _K_ =5 (mean over chains with at least one transition), the cross-problem null and their difference in slots; single-state chains counted apart. _ceiling_ : the null itself sits at the last slot. Verdicts obey the 0.5-slot floor. 

|**Cell**|**1-state**|**Last**|**Null**|∆|**Verdict**|
|---|---|---|---|---|---|
|_ProsQA_||||||
|COCONUT|14|2.07|4.21|2.14|early|
|COCONUT(2nd)|113|1.51|4.46|2.94|early|
|COCONUT(Llama)|0|1.65|4.26|2.61|early|
|CODI|53|1.93|4.17|2.24|early|
|CODI (Llama)|0|2.03|3.47|1.44|early|
|SIM-COT|0|3.78|3.85|0.07|**keeps changing**|
|_PrOntoQA_||||||
|COCONUT|6|2.77|3.29|0.52|early|
|COCONUT(Llama)|35|1.50|4.61|3.11|early|
|CODI<br>|0<br>|2.56<br>|4.09<br>|1.53<br>|early|
|CODI (Llama)|0|1.00|1.00|0.00|unres.|
|SIM-COT|0|4.00|4.49|0.49|**keeps changing**|
|_GSM8k_||||||
|COCONUT|0|4.96|4.96|0.00|unres., ceiling|
|SIM-COT|0|4.98|4.99|0.01|unres., ceiling|
|CODI|0|4.98|4.99|0.01|unres., ceiling|
|COCONUT(Llama)|254|1.65|4.74|3.09|early|
|CODI (Llama)|0|4.80|4.89|0.09|at null, ceiling|
|SIM-COT (Llama)|–|2.470|4.650|2.18|early|



## D.3 CONSECUTIVE-SLOT SIMILARITY 

cos( **h** _t,_ **h** _t−_ 1) is computed per problem against a null that pairs slot _t_ of one problem with slot _t−_ 1 of another. On ProsQA it is 0.981 for COCONUT and 1.000 for CODI at the first step and stays there, whereas the per-step chain climbs from 0.687 to 0.971 on GPT-2 and from 0.771 to 0.939 on Llama-3.2-1B-Instruct; PrOntoQA shows the same split. On GSM8k every GPT-2 recipe keeps moving, whereas on Llama-3.2-1B-Instruct the unsupervised and per-step chains settle from the first 

18 

Preprint 

step (0.972, 0.930) and only CODI keeps moving (Figure 3). The pre-registered reading for this instrument (settled when the curve stays inside the null band) misfires, because a trajectory that stops moving has cosine near one and leaves the band upward; no settling verdict in the body rests on it. 

D.4 ANSWER ALIGNMENT: FITTING POINT AND NULLS 

The answer direction of Section 6 was pre-registered at the first latent slot, where it falls below its MDE on every cell that assembles its answer across slots (SIM-COT-COCONUT/ProsQA reads 0.030 there and 0.963 at the last slot). It is therefore fitted at the last latent slot, fixed for all 17 cells before any verdict was read; 18 of 69 cell _×K_ verdicts moved (9 gained a reading, 6 lost one). The pre-registered cross-problem null is answer-aligned almost by construction, since the answer direction separates problems, so the body reads a null that permutes the answer labels and refits the direction with the same estimator; 32 of 69 verdicts differ between the two nulls, and Table 12 gives every cell under both. On SIM-COT-COCONUT/ProsQA the along-component is 1.94 times its null under the probe of record and 1.23 under ridge, with a state lift of -0.014 against an MDE of 0.0085. 

Table 12: **Reconciliation at the last-slot fit under both nulls,** all _K_ . _probe_ : accuracy of the answer direction at the last slot; _along_ : the along-component of consecutive-slot displacement; _ratio_ : along over the refit-null mean; (i) refit / cross: whether the alignment condition fires under the label-permuted refit null and under the pre-registered cross-problem null; (ii): whether state identity lifts answer prediction above the majority prior by its MDE at _K_ =5 _/_ 8 _/_ 12. _dist._ distinct, _mix._ mixed, _re-m._ re-measurement, _unr._ unresolved; n/a: direction below its MDE at the last slot. 

|**Cell**|**arm**|**probe**|**along**|**ratio**|**(i) refit**|**(i) cross**|**(ii) 5/8/12**|**verdict, refit**|**verdict, cross**|
|---|---|---|---|---|---|---|---|---|---|
|COCONUT/ProsQA|record|0.607|0.064|1.00|no|no|no/yes/yes|unr./mix./mix.|dist./mix./mix.|
||ridge|0.813|0.033|0.49|no|no|no/yes/yes|dist./mix./mix.|dist./mix./mix.|
|COCONUT<sup>_′_</sup>/ProsQA|record|0.513|0.069|1.16|yes|no|yes/yes/yes|re-m._×_3|mix._×_3|
||ridge|0.850|0.036|0.62|no|no|yes/yes/yes|mix._×_3|mix._×_3|
|COCONUT/ProsQA, Llama-3.2-1B-Instruct|record|0.210|0.052|1.21|yes|no|yes/no/yes|re-m./mix./re-m.|mix./dist./mix.|
||ridge|0.720|0.041|0.82|no|no|yes/no/yes|mix./dist./mix.|mix./dist./mix.|
|SIM-COT-COCONUT/ProsQA|record|0.963|0.170|1.94|yes|no|no/no/no|mix._×_3|dist._×_3|
||ridge|0.973|0.111|1.23|yes|no|no/no/no|mix._×_3|dist._×_3|
|CODI/ProsQA|record|0.043|0.041|1.08|no|no|no/yes/no|unr./mix./unr.|dist./mix./dist.|
||ridge|0.030|—|—|—|—|no/yes/no|n/a|n/a|
|CODI/ProsQA, Llama-3.2-1B-Instruct|record|0.037|—|—|—|—|no/no/no|n/a|n/a|
||ridge|0.027|—|—|—|—|no/no/no|n/a|n/a|
|COCONUT/GSM8k|record|0.603|0.051|0.81|no|no|no/no/no|dist._×_3|dist._×_3|
|SIM-COT-COCONUT/GSM8k (6 sl.)|record|0.613|0.039|0.72|no|no|no/no/no|dist._×_3|dist._×_3|
|SIM-COT-COCONUT/GSM8k (10 sl.)|record|0.660|0.095|1.09|no|no|no/no/no|unr._×_3|dist._×_3|
|CODI/GSM8k|record|0.547|0.043|0.80|no|no|no/no/yes|unr./unr./mix.|dist./dist./mix.|
|COCONUT/GSM8k, Llama-3.2-1B-Instruct|record|0.557|0.036|0.78|no|no|no/no/yes|dist./dist./mix.|dist./dist./mix.|
|CODI/GSM8k, Llama-3.2-1B-Instruct|record|0.567|0.075|0.90|no|no|no/no/yes|unr./unr./mix.|dist./dist./mix.|
|COCONUT/PrOntoQA|record|0.587|0.032|0.67|no|no|no/yes/yes|unr./mix./mix.|dist./mix./mix.|
|CODI/PrOntoQA|record|0.530|—|—|—|—|no/yes/yes|n/a|n/a|
|COCONUT/PrOntoQA, Llama-3.2-1B-Instruct|record|0.983|0.123|2.25|yes|no|yes/yes/yes|re-m._×_3|mix._×_3|
|CODI/PrOntoQA, Llama-3.2-1B-Instruct|record|0.913|0.020|0.33|no|no|no/no/no|unr._×_3|dist._×_3|
|SIM-COT-COCONUT/PrOntoQA|record|1.000|0.046|0.69|no|yes|no/no/no|dist._×_3|mix._×_3|



D.5 MID-CHAIN EDITS: COMMITMENT AND BACKBONE COMPARISON 

Table 13: **Commitment on the GPT-2 grid:** adaptive and rigid rates by injection position _i_ on ceiling-solvable problems. COCONUT and CODI rows use the enlarged 480-twin set, SIM-COTCOCONUT rows the original 300-twin set; _i_ =0 rates are 1 _._ 000/0 _._ 000 by construction. Terminal labels are descriptive only. 

|**Cell**|**usable**_n_|**adaptive**_i_=0_/_2_/_4|**rigid**_i_=0_/_2_/_4|**Terminal**|
|---|---|---|---|---|
|COCONUT/GSM8k|111|1_._000/ 0.405 / 0.225|0_._000/ 0.459 / 0.532|rigid-dominant|
|SIM-COT-COCONUT/GSM8k|57|1_._000/ 0.421 / 0.211|0_._000/ 0.386 / 0.526|rigid-dominant|
|SIM-COT-COCONUT/ProsQA|64|1_._000/ 0.750 / 0.250|0_._000/ 0.250 / 0.750|rigid-dominant|
|CODI/GSM8k|153|1_._000/ 0.582 / 0.327|0_._000/ 0.072 / 0.268|corruption-dominant|



Adaptation falls monotonically with injection position in every cell (Table 13). Under identical edits on identical problems the larger instruction-tuned backbone re-computes where GPT-2 holds or corrupts, with the latent mechanism held fixed; every gap in Table 14 clears its own minimum detectable effect. A pre-registered drift readout is degenerate by construction on the recycling family, whose edit driver takes every post-edit slot from the twin’s clean run, so the body reads only the answer-side rate _A_ ( _i_ ). 

19 

Preprint 

Table 14: **The paired backbone comparison** on the intersection of the two models’ ceiling subsets after the enlargement to 480 twins. _discordant_ : problems adaptive on exactly one backbone (GPT-2only / Llama-3.2-1B-Instruct-only); _<u>p</u>_ is Holm-corrected McNemar. 

|**Paired contrast**|_n_|**GPT-2**|**Llama-3.2-1B-Instruct**|**discordant**|**Holm**_p_|**gap vs MDE**|
|---|---|---|---|---|---|---|
|COCONUT,_i_=2|88|0.386|0.955|1/51|0.0000|0_._568_>_0_._234|
|COCONUT,_i_=4|88|0.239|0.818|4/55|0.0000|0_._580_>_0_._251|
|CODI,_i_=2|140|0.600|0.807|5/34|0.0000|0_._207_>_0_._133|
|CODI,_i_=4|140|0.336|0.479|9/29|0.0017|0_._143_>_0_._125|



# E ADDITIONAL CHECKPOINTS 

## E.1 PER-STEP SUPERVISION ON LLAMA-3.2-1B-INSTRUCT 

We trained the per-step recipe on Llama-3.2-1B-Instruct for ProsQA, with a training-time control that continues the same base for the same schedule with the auxiliary loss weighted to zero ( _N_ =300, seed 0). The PrOntoQA training saved 13 checkpoints; a sweep on 60 held-out problems, run before any intervention, found 8 emitting a single answer string and selected checkpoint 9, the earliest with both answer classes present (sweep accuracy 1.000). The GSM8k twin was trained last and has no training-time control; its battery is in Tables 4, 5 and 6, and its answer magnitude rises from 0.363 at slot 0 to 0.487 at slot 5, at the readout’s resolution (MDD 0.112). Table 15 collects the ProsQA and PrOntoQA cells. 

Two caveats bind these readings. No substitute moves an answer in any Llama-3.2-1BInstruct/ProsQA cell, even a donor with a different gold answer at twice the natural norm (0 of 300), while the same code moves 16, 24 and 23 answers on the GPT-2 twin; the placeholder verdicts therefore bound the range the harness can express on this backbone. The paired backbone comparison for the per-step family is descriptive only: its twin sets (53, 64 and 76 usable problems) are too small to form the test of Table 14. On them the Llama-3.2-1B-Instruct twin and its control follow every edit (1.000 at _i_ =4), while the GPT-2 twin falls to 0.250. 

Table 15: **The Llama-3.2-1B-Instruct per-step cells** (ProsQA and PrOntoQA, _N_ =300). Deletion: _C_ 0, _C_ 1, helped/hurt. Truncation: accuracy with one, two and four slots kept. Substitution: answers moved under each substitute. Content on ProsQA: gold readability at slots 0 and 5, probe of record / ridge (chance 0.026; ceilings 0.627 / 0.960), path cells live of 24. Dynamics: distinct states at _K_ =5, slots settled before the null (floor 0.5), along-answer component at the last slot against the refit and cross-problem nulls. 

||**per-step,**<br>**ProsQA**|**control,**<br>**ProsQA**|**per-step,**<br>**PrOntoQA**|
|---|---|---|---|
|_C_0 /_C_1|0.997 / 0.077|0.877 / 0.850|0.993 / 0.990|
|helped / hurt|276 / 0|16 / 8|2 / 1|
|test|Holm_p_=0_._0006|∆= _−_0_._027,<br>MDE 0.031|∆=_−_0_._003,<br>MDE 0.008|
|node 1|consulted|unresolved|inert<br>(3<br>of<br>300 changed,<br>within<br>the<br>rule-of-three<br>bound)|
|kept 1 / 2 / 4 slots|0.987 / 0.997 /<br>0.997|0.860 / 0.863 /<br>0.867|— / 0.990 /<br>0.993|
|moved under substitu-|0 of 300|0 of 300|—|
|tion||||
|node 2|placeholder<br>(caveat)|—|—|
|answer at slot 0_→_5|0.070 _→_0.923 /<br>0.457_→_0.777|0.250_→_0.217 /<br>0.587_→_0.497|n/a|
|both candidates (bar<br>30%)|0.083 / 0.103|0.043 / 0.077|n/a|
|path cells live / 24|23 / 24|12 / 17|n/a|
|layout|localised and or-<br>dered|neighbourhood,<br>not chain|n/a|
|distinct states (_K_=5)|3.88|2.00|1.000|
|settled before null|0.106 (at null)|1.48 (early)|undefined|
|along-answer / refit /<br>cross|0.165 / 0.099 /<br>0.191|0.097 / 0.078 /<br>0.181|at chance|



20 

Preprint 

## E.2 THE RELEASED TEN-SLOT SIM-COT-COCONUT CHECKPOINT 

The publicly released SIM-COT-COCONUT checkpoint (GSM8k, 10 slots) differs in slot budget from every other cell and is kept out of the body. It is the parity anchor for our six-slot training and an independent replication of the step-supervised regime on GSM8k: deleting its chain flips 122 of 300 answers ( _C_ 0 0.450, _C_ 1 0.047), truncation rises monotonically, and a donor’s thoughts are worse than deletion at a pre-registered _N_ =900 ( _p_ =0 _._ 00006). Its commitment window spans the whole chain, with adaptation falling to 0.123 at _i_ =8. 

# F CLASSIFICATION RULES AND CENSUS 

## F.1 CLASSIFICATION RULES 

**Node 1: delete the chain.** If at most 3 answers change (the rule-of-three bound on an absent effect at _N_ =300), the cell is **inert** ; if it loses correct answers beyond its MDE, it is **consulted** ; answers that move both ways without a net direction leave it unresolved. 

**Node 2: replace the contents.** A consulted cell keeps every slot but has its contents replaced by noise, the dataset mean or another problem’s slots. If no substitute moves an answer, it is a **placeholder** , the filler-token regime of Pfau et al. (2024) and Goyal et al. (2024) realised by a trained chain; if substitutes move answers beyond the MDE, it is **content used** ; otherwise it is unresolved. 

**Profile.** Within each outcome, _readability_ (whether a linear probe decodes the answer or the stepby-step path) and _state dynamics_ (whether the state keeps changing across slots) describe the chain; the profile never overrides the nodes. The two readings agree in every cell where both resolve, so Figure 5 labels each branch with one of them; a cell where they disagreed would name no leaf. 

- **Carrier** (inert, readable): the answer is readable from the first slot and the state settles early. 

- **Empty** (inert, unreadable): little is readable and the state settles early. 

- **Bare placeholder** (placeholder, state fixed): the positions are needed, little is readable, and the state settles early. 

- **Laid-out placeholder** (placeholder, state changing): step _k_ is readable at slot _k_ and the state changes through the last slot, yet no substitute moves the answer. 

- **Assembling** (content used, structured): step _k_ is readable at slot _k_ , the state changes through the last slot, and the contents affect the answer. 

- **Unstructured** (content used, unstructured): the contents are consulted, but no step-by-slot layout is read. 

- F.2 CELL ASSIGNMENTS 

21 

Preprint 

Table 16: **The twenty-one cells on the tree.** Node 1: the deletion verdict; node 2: the substitution verdict (consulted cells only); profile: the RQ2/RQ3 reading; the leaf follows from the tree. “—”: not reached; “n/a”: not applicable. The second COCONUT/ProsQA training and the two training-time <u>controls are listed as cells of their own.</u> 

|**Backbone**|**Cell**|**Node 1**|**Node 2**|**Profile**|**Leaf**|
|---|---|---|---|---|---|
|GPT-2<br>|COCONUT/ProsQA<br>|inert<br>|—|readable, state fixed<br>i|carrier<br>|
|GPT-2|COCONUT/ProsQA (2nd)|inert|—|readable, state fixed|carrier|
|GPT-2|COCONUT/PrOntoQA|inert|—|readable, state fixed|carrier|
|GPT-2|control/ProsQA|inert|—|state fixed, readability n/a|inert, unprofiled|
|GPT-2|CODI/PrOntoQA|inert|—|unreadable, state fixed|empty|
|GPT-2|CODI/ProsQA|unresolved|—|—|—|
|GPT-2|COCONUT/GSM8k|consulted|content|unstructured|unstructured|
|GPT-2|CODI/GSM8k|consulted|content|unstructured|unstructured|
|GPT-2|SIM-COT-COCONUT/GSM8k|consulted|content|unstructured|unstructured|
|GPT-2|SIM-COT-COCONUT/ProsQA|consulted|content|structured, state changing|assembling|
|GPT-2|SIM-COT-COCONUT/PrOntoQA|consulted|content|structured, state changing|assembling|
|Llama-1B-Inst.|COCONUT/ProsQA|inert|—|readable, state fixed|carrier|
|Llama-1B-Inst.|COCONUT/PrOntoQA|inert|—|readable, state fixed|carrier|
|Llama-1B-Inst.|CODI/PrOntoQA|inert|—|unreadable, state fixed|empty|
|Llama-1B-Inst.|CODI/ProsQA|consulted|placeholder|unreadable, state fixed|bare placeholder|
|Llama-1B-Inst.|SIM-COT-COCONUT/ProsQA|consulted|placeholder|structured, state changing|laid-out placeholder|
|Llama-1B-Inst.|CODI/GSM8k|consulted|content|unstructured|unstructured|
|Llama-1B-Inst.|COCONUT/GSM8k|consulted|content|unstructured|unstructured|
|Llama-1B-Inst.|SIM-COT-COCONUT/GSM8k|consulted|content|unstructured|unstructured|
|Llama-1B-Inst.|control/ProsQA|unresolved|—|—|—|
|Llama-1B-Inst.|SIM-COT-COCONUT/PrOntoQA|inert|—|state fixed, readability n/a|inert, unprofiled|



22 

