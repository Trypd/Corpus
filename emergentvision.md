# **Spec**<sup>**2**</sup> **R: Recovering Emergent Properties in Supervised Vision Transformers** 

Adam Wróbel<sup>_∗_1</sup> Jacek Tabor<sup>1</sup> Bartosz Zieli´nski<sup>1</sup> Marcin Przewi˛e´zlikowski<sup>1</sup><sup>_,_2</sup> 

1Jagiellonian University, Kraków, Poland 2NASK National Research Institute, Warsaw, Poland 

{adam.wrobel,jacek.tabor,bartosz.zielinski,marcin.przewiezlikowski}@uj.edu.pl 



<!-- Start of picture text -->
INPUT  IMAGE ATTENTION PCA PERFORMANCE  GAIN<br>ACCURACY<br>TEMPORAL  + ADVERSARIAL<br>VIT TRACKING ++ ROBUSTNESS<br>+<br>+<br>SPEC 2 R SEMANTIC  ATTENTION<br>[ VIT ] CORRESPONDENCE ALIGNMENT<br>OBJECT<br>DISCOVERY<br><!-- End of picture text -->

Figure 1. **Effect of Spec**<sup>**2**</sup> **R regularization on DeiT-III-B/16 [25].** By fine-tuning **only the MLP layers and classification head of a pretrained model** , Spec<sup>2</sup> R improves object alignment in both patch representations and attention maps. These improvements translate into better downstream performance and adversarial robustness while preserving competitive classification accuracy. 

## **Abstract** 

## **1. Introduction** 

_Vision Transformers (ViTs) have achieved strong performance across computer vision tasks, but the quality of their learned representations differs drastically depending on the training paradigm. While self-supervised ViTs often demonstrate emergent properties, such as object-aligned patch representations and attention maps, supervised ViTs typically lack these properties, even when trained with strong data augmentations. Understanding the origin of this difference is important for explaining and controlling the object-level structure. To investigate it, we perform a spectral analysis of supervised and self-supervised models, and identify a key distinction: MLP layers in supervised ViTs introduce high-frequency variations into patch representations, disrupting their spatial organization. Motivated by this finding, we propose_ **Spec**<sup>2</sup> **R** _, a lightweight spectral regularization method that fine-tunes the MLP layers of pretrained supervised ViTs._ **Spec**<sup>2</sup> **R** _recovers object-aligned patch representations and attention maps, while improving adversarial robustness and preserving competitive classification accuracy._ 

Vision Transformers (ViTs) [7] have become a widely adopted architecture for visual representation learning [11]. ViTs represent images as sequences of patch tokens, which interact through self-attention layers [26]. As these representations evolve across transformer blocks, patch tokens can develop semantic structure, forming object-aligned clusters in the final representation [1, 3, 18]. Such ViT properties are particularly interesting because they often emerge without any explicit supervision at the level of individual image patches. 

Self-supervised ViTs such as DINO [3, 16, 23] provide a clear example, with object-aligned patch representations and attention maps that directly support correspondence [9, 15], tracking [6, 17], and object discovery [29]. Supervised ViTs [2, 7, 24, 25], despite their strong classification performance, show much weaker object-level structure. This raises a question: _What limits the emergence of object-aligned representations in supervised ViTs, and can these properties be recovered?_ 

To investigate it, we use Fourier analysis to follow how the spatial frequency content of patch representations evolves across the blocks of DINO and supervised DeiT- 

1 

III [25], when projected onto dominant directions of final patch representations (Figure 2). The two models follow opposite trajectories: DINO progressively refines its representations into object-aligned structure, whereas DeiT-III accumulates high-frequency variations that disrupt it. We trace this difference to the MLP layers of supervised ViTs. 

Motivated by this finding, we introduce Spec<sup>2</sup> R, a lightweight spectral regularization that discourages the growth of high spatial frequencies across blocks by finetuning only the MLP layers and classification head of a pretrained supervised ViT. Although all attention parameters remain frozen, Spec<sup>2</sup> R improves the object alignment of attention maps, with DeiT-III and DeiT-Distilled [24] surpassing DINO at the final block (Figure 1). Together with consistent gains on downstream tasks and in adversarial robustness, these results suggest that object-aligned structure is neither exclusive to self-supervised training nor at odds with image-level classification. Instead, it depends on how spatial frequencies evolve across transformer blocks, and can be recovered in pretrained supervised ViTs within a small fraction of a single ImageNet epoch. 

**Contributions.** Our main contributions are: 

- A spectral analysis of ViT blocks, identifying MLP layers as a major source of excessive high frequencies in supervised ViTs. 

- Spec<sup>2</sup> R, a lightweight spectral regularization that finetunes only MLP layers and the classification head. 

- Consistent improvements in attention alignment, patch representations, and adversarial robustness across supervised ViTs, with competitive classification accuracy. 

## **2. Related Works** 

**ViT Representations.** The original ViT [7] demonstrated strong image classification performance through largescale supervised pretraining. DeiT [24] introduced dataefficient training and CNN-based knowledge distillation, while DeiT-III [25] introduced a simplified augmentationbased training recipe. FlexiViT [2] extended training to variable patch sizes, enabling flexible spatial tokenization. Despite these advances, supervised ViTs often show weaker object alignment and lower performance on patch-level downstream tasks than self-supervised models. DINO [3] introduced self-distillation for learning visual representations without labels, achieving emergent object-level structure in patch representations and attention maps despite the absence of explicit patch-level supervision. DINOv2 [16] combined image-level and patch-level self-distillation with large-scale training to produce general-purpose visual features. DINOv3 [23] introduced Gram anchoring to preserve dense feature quality during extended training. In this work, we use the original DINO as our self-supervised reference, as its object-level properties emerge without the additional training mechanisms used in later versions. 

**Understanding ViT Representations.** Previous works have studied the mechanisms shaping ViT representations. Wang et al. [28] showed that self-attention tends to suppress high-frequency components of patch representations, potentially leading to oversmoothing in deep transformers. Darcet et al. [5] identified high-norm tokens that emerge in low-information image regions. Denoising Vision Transformers [30] attributed grid-like patterns in patch representations to positional embeddings structure. More recently, Shi et al. [22] investigated how global information aggregation can encourage background patches to encode objectlevel semantics. Together, these works highlight several mechanisms affecting the spatial organization of ViT features. Our analysis instead examines how individual transformer components affect the spatial frequency content of intermediate representations along the dominant directions of final patch features. 

**Improving ViT Representations.** Several approaches have managed to improve the spatial structure and semantic quality of ViT features. SelfPatch [32] encourages local semantic consistency through patch-level self-supervised learning. Register tokens [5] provide additional capacity for internal information processing, reducing artifacts in dense feature maps. SimPool [19] improves object alignment of attention maps through learnable attention-based pooling. Denoising Vision Transformers [30] learns an additional network to remove positional artifacts from pretrained features, while ClearCLIP [13] improves dense CLIP [20] representations by modifying the contribution of residual features. Unlike these approaches, Spec<sup>2</sup> R directly refines pretrained supervised ViTs through lightweight MLP finetuning, without modifying attention parameters or introducing additional inference-time modules. Our method constrains radial frequency expansion along dominant feature directions while preserving the model’s classification behavior. 

## **3. Spectral Analysis** 

Our goal is to identify which transformer components may limit the emergence of object-aligned patch representations in supervised ViTs compared to self-supervised models such as DINO [3]. Supervised ViTs are known to produce lower-quality attention maps than their self-supervised counterparts [3, 19], and both their attention maps and patch representations appear spatially noisy, with fine-grained variations that do not follow object boundaries (Figure 1). Since such noise corresponds to high spatial frequencies, we use Fourier analysis to study the _spectral dynamics_ of patch representations, _i.e_ ., how their spatial frequency content evolves across transformer blocks. 

2 



<!-- Start of picture text -->
DINO<br>T - IIIDEI<br>2SRPEC<br>[DT - III]EI<br><!-- End of picture text -->

Figure 2. **Evolution of spatial structure across ViT blocks.** Patch representations from all 12 blocks are visualized as RGB projections onto the top three principal components of the final layer activation. DINO [3] (top) refines object-aligned structure with each layer, while DeiT-III [25] (middle) progressively introduces high-frequency spatial variations. Spec<sup>2</sup> R[DeiT-III] (bottom) restores object-aligned structure through MLP and classification head fine-tuning. 

### **3.1. Preliminaries** 

To provide the foundation for our analysis and the Spec<sup>2</sup> R regularization (Section 4), we first introduce the notation and measures used to characterize the dynamics of patch representations across transformer blocks. Additional mathematical details are provided in Appendix A. 

**Residual stream.** Our analysis focuses on intermediate patch representations produced by ViT blocks. Let _V_<sup>_∼_</sup> = R<sup>_t×d_</sup> denote the space of patch representations, where _t_ is the number of patch tokens and _d_ is the embedding dimension. Each ViT block _Fi_ consists of a residual attention branch _Fi_<sup>attn</sup> followed by a residual MLP branch _Fi_<sup>mlp</sup> , such that _Fi_ = _Fi_<sup>mlp</sup> _◦ Fi_<sup>attn</sup> . Given an initial representation **_X_** 0 _∈ V_ , a sequence of _k_ blocks produces **_X_** _i_ +1 = _Fi_ ( **_X_** _i_ ). We refer to the sequence ( **_X_** _i_ )<sup>_k_</sup> _i_ =0<sup>as</sup> the _residual stream_ . 

**Spectral measures.** To characterize changes in spatial frequencies across the residual stream, we consider the radial and angular spectra of the two-dimensional Fourier amplitude spectrum. Let _F_ 2 _D_ ( **_Z_** ) denote the 2D Fourier transform of a spatial representation **_Z_** , defined over the frequency domain Ω _⊂_ R<sup>2</sup> . For any measurable subset _S ⊆_ Ω, we define its accumulated amplitude spectrum as: 



<!-- Start of picture text -->
Φ( Z , S ) := |F 2 D ( Z )( ω ) | d ω (1)<br>� S<br><!-- End of picture text -->

The radial and angular spectra are then defined by choosing appropriate interval sets: 



<!-- Start of picture text -->
Φ r ( Z , B ) := Φ( Z , { ω ∈ Ω:  ∥ ω ∥ 2 ∈ B} )<br>(2)<br>Φ θ ( Z , B ) := Φ( Z , { ω ∈ Ω: arg( ω ) ∈ B} )<br><!-- End of picture text -->

where _B_ denotes radial or angular frequency intervals, respectively. The radial spectrum Φ _r_ quantifies how spectral 

amplitude is distributed between low and high spatial frequencies, while the angular spectrum Φ _θ_ quantifies its distribution across orientations, providing complementary information. 

### **3.2. Spectral Dynamics** 

Building on the spectral measures, we analyze how the residual stream ( **_X_** _i_ )<sup>_k_</sup> _i_ =0<sup>evolves along the dominant direc-</sup> tions of the final layer patch representations **_X_** _k_ . We compare self-supervised DINO with supervised DeiT-III, **with consistent observations across additional architectures reported in the Appendix** B. 

**Residual stream projection.** For each image, we identify the dominant feature directions of the final-layer patch representations **_X_** _k_ through PCA, selecting the three principal components associated with the largest singular values. These components form a reference basis _Bk_ . We then project each intermediate representation **_X_** _i_ onto this basis, obtaining the projected residual stream ([ **_X_** _i_ ] _Bk_ )<sup>_k_</sup> _i_ =0<sup>.As vi-</sup> sualized in Figure 2, while DINO projection progressively refines object-aligned structure, DeiT-III introduces highfrequency variations at block 5, progressively disrupting its spatial representation along _Bk_ . 

**Radial Moment Trajectory.** To quantify these observations, we reshape each projected representation [ **_X_** _i_ ] _Bk_ into a spatial grid of size _g × g × |Bk|_ and compute the sumnormalized radial spectrum Φ<sup>˜</sup> _r_ independently for each PCA component. We then summarize the frequency distribution at each block by the first radial moment, averaged across the reference directions: 



<!-- Start of picture text -->
1<br>µ ( r i ) := � E r∼ ˜Φ r ([ X i ] b )[ r ] (3)<br>|Bk|<br>b∈Bk<br><!-- End of picture text -->

3 



<!-- Start of picture text -->
Radial Moment Trajectory<br>0.50<br>0.45<br>DINO<br>DeiT-III<br>0.40<br>1 2 3 4 5 6 7 8 9 10 11 12<br>Radial Moment Change: Attention Branch<br>0.00<br>-0.01<br>-0.02<br>-0.03<br>1 2 3 4 5 6 7 8 9 10 11 12<br>Radial Moment Change: MLP Branch<br>0.00<br>-0.02<br>-0.04<br>1 2 3 4 5 6 7 8 9 10 11 12<br>Block Index<br><!-- End of picture text -->

Figure 3. **Radial moment dynamics across ViT blocks.** Top: Radial moment trajectories averaged over the ImageNet-1K [21] validation set. Middle and bottom: Changes in radial moment induced by MLP and attention residual branches ( _Fi_<sup>mlp</sup> and _Fi_<sup>attn</sup> ). DeiT-III [25] MLPs increase the radial moment (red region), producing the accumulating spatial variations. 

We refer to the resulting sequence ( _µ_<sup>(</sup> _r_<sup>_i_))</sup><sup>_k_</sup> _i_ =0<sup>asthe</sup><sup>_radial_</sup> _moment trajectory_ , which describes the evolution of the expected radial frequency across transformer blocks. 

As shown in Figure 3 (top), DINO shows a decreasing radial moment across early blocks (1-7), followed by an approximately non-increasing trend, whereas DeiT-III progressively shifts toward higher spatial frequencies. These contrasting trajectories show that the two models differ not only in their final patch representations, but also in how their representations evolve across transformer blocks. This observation is consistent with the qualitative differences in Figure 2, where DINO progressively refines spatial structure while DeiT-III develops high-frequency variations. 

To identify which components of each ViT block _Fi_ contribute to changes in the radial moment trajectory, we measure the difference in radial moment before and after each residual branch ( _Fi_<sup>attn</sup> and _Fi_<sup>mlp</sup> ). As shown in Figure 3 (middle and bottom), attention branch contributions remain approximately non-positive in both DINO and DeiT-III. In contrast, DeiT-III shows consistently positive MLP branch contributions in blocks 5-8, shifting the representations toward higher spatial frequencies. We observe that similar MLP behavior repeats across other supervised ViTs (see Appendix B). 



Figure 4. **Angular spectrum similarity across ViT blocks.** Box plots of cosine similarity between normalized angular spectra before and after each transformer block, for DINO [3] and DeiTIII [25]. Despite contrasting radial dynamics (see Figure 3), both models maintain high angular similarity, motivating its preservation during spectral regularization. 

**Angular similarity.** While the radial moment captures changes in spatial frequency magnitude, it does not describe how spectral amplitude is distributed across spatial orientations (see Equation 2). To complement the radial analysis, we measure the cosine similarity between sum-normalized angular spectra Φ<sup>˜</sup> _θ_ before and after each ViT block: 



<!-- Start of picture text -->
1<br>s ( θ i ) := |Bk| � cos �˜Φ θ ([ X i− 1] b ) ,  ˜Φ θ ([ X i ] b )� (4)<br>b∈Bk<br><!-- End of picture text -->

This similarity quantifies the stability of the angular spectrum Φ<sup>˜</sup> _θ_ along the projected residual stream ([ **_X_** _i_ ] _Bk_ )<sup>_k_</sup> _i_ =0<sup>.</sup> 

As shown in Figure 4, both DINO and DeiT-III maintain high angular similarity between their blocks, starting above 0 _._ 93 for _s_<sup>(1)</sup> _θ_ and progressively increasing over 0 _._ 99. This shows that despite their contrasting radial dynamics, both models preserve their angular distribution of spectral amplitude between successive blocks, suggesting that this stability is a useful constraint when correcting radial frequency expansion. 

**Conclusions.** Our analysis shows contrasting radial dynamics despite stable angular spectra in both DINO and DeiT-III. While DINO progressively reduces the radial moment, DeiT-III increases it through high-frequency variations introduced by its MLP branches. These findings are consistent across all considered ViTs (see Appendix B), and motivate our spectral regularization, which limits radial frequency expansion while preserving the angular similarity across successive transformer blocks. 

4 

## **4. Spec**<sup>**2**</sup> **R** 

We introduce Spec<sup>2</sup> R, a lightweight spectral regularization method that promotes DINO-like spatial organization in the patch representations of pretrained supervised ViTs. Following our analysis from the previous section, **our finetuning is restricted to the MLP branches and classification head, while all remaining parameters remain frozen.** 

**Radial non-expansion.** Motivated by the positive MLP contributions shown in our analysis, the first regularization term of Spec<sup>2</sup> R penalizes increases in the radial moment across successive transformer blocks, independently for each PCA component: 



<!-- Start of picture text -->
k<br>1<br>Lr := |Bk| � i =1 b � ∈Bk � µ ( r,b i ) − sg[ µ ( r,b i− 1) ]�+ (5)<br><!-- End of picture text -->

Here, _µ_<sup>(</sup> _r,b_<sup>_i_)denotesthefirstradialmomentofthe</sup><sup>_b_-thpro-</sup> jected component, and sg[ _·_ ] denotes the stop-gradient operator, which we also apply to per-image reference PCA basis _Bk_ (see Equation 3). 

**Angular preservation.** The second component of Spec<sup>2</sup> R encourages the preservation of angular spectrum similarity across the projected residual stream. Following the high angular similarity observed in both DINO and DeiT-III, we minimize the cosine distance between normalized angular spectra before and after each ViT block: 



<!-- Start of picture text -->
k<br>Lθ := � �1  − s ( θ i ) � (6)<br>i =1<br><!-- End of picture text -->

Similarly to the previous objective, we apply the stop gradient operator sg[ _._ ] on the reference basis _Bk_ and on the angular spectrum of input activation Φ<sup>˜</sup> _θ_ ([ **_X_** _i−_ 1] _b_ ) (see Equation 4). This constraint discourages changes in the angular distribution of the spectral amplitude while allowing the radial moment trajectory to adjust. It also helps prevent the performance degradation observed with radial regularization alone, as demonstrated in Appendix C. 

**Fine-tuning objective.** To preserve the predictive behavior of the pretrained model, we use the Kullback-Leibler divergence [10] between the output probability distributions of the fine-tuned and original models, denoted by _L_ KL. The final fine-tuning objective combines the distillation term with the radial non-expansion and angular preservation losses: 



<!-- Start of picture text -->
L Spec2R :=  λKLL KL +  λrLr  +  λθLθ (7)<br><!-- End of picture text -->

where _λKL_ , _λr_ and _λθ_ control the contributions of the loss terms. 



<!-- Start of picture text -->
INPUT IMAGE SPEC 2 R[DEIT-III] DEIT-III DINO<br><!-- End of picture text -->

Figure 5. **Qualitative comparison of final-layer patch representations.** RGB visualizations of the top three principal components of patch tokens on ImageNet-1K [21] images for DINO [3], DeiTIII [25], and Spec<sup>2</sup> R [DeiT-III]. Spec<sup>2</sup> R removes high-frequency artifacts from DeiT-III representations and improves object alignment, producing representations similar to DINO. 

## **5. Experiments** 

### **5.1. Experimental Setup** 

**Models.** To cover diverse supervised training strategies, we select three ViT-B/16 models: DeiT-III [25], DeiTDistilled [24], and FlexiViT [2]. DeiT-III uses training recipe based on a simplified data augmentation pipeline. DeiT-Distilled uses knowledge distillation from a CNN teacher through an additional token. FlexiViT uses varying patch sizes to support flexible spatial tokenization. Additionally, we use self-supervised DINO [3] as a reference due to its analogous role in our analysis from Section 3. 

**Fine-tuning.** We fine-tune only the MLP layers and classification head, keeping all remaining parameters frozen. We use Adam optimizer [12] with a batch size of 64 and a two-stage optimization procedure. The first stage runs for approximately 300 steps with a lower KL loss weight. Once the losses plateau, we reset the optimizer and continue for 

5 



<!-- Start of picture text -->
I INPUTMAGE<br>R[DIII]TS2PECEI-<br>TDIIIEI-<br>DINO<br><!-- End of picture text -->

Figure 6. **Qualitative comparison of final-layer CLS-token attention.** CLS-token attention maps averaged across heads on ImageNet1K [21] images for DINO [3], DeiT-III [25], and Spec<sup>2</sup> R [DeiT-III]. Despite keeping attention parameters frozen, Spec<sup>2</sup> R[DeiT-III] improves object-alignment of attention maps, allowing DeiT-III to produce more object-aligned attention maps than DINO. 

approximately 1,000 steps with a reduced learning rate and increased KL loss weight to better preserve classification performance. The full optimization schedule and modelspecific hyperparameters are provided in the Appendix D. 

**Evaluation.** We evaluate patch representation quality across three complementary downstream tasks. (i) Semantic correspondence measures the semantic consistency of patch representations across images. (ii) Temporal tracking evaluates instance consistency of patch representations across video frames. (iii) Object discovery assesses the ability to identify structured object regions from patch representations. We also assess the object alignment of CLS-token attention maps, measure classification performance and adversarial robustness of fine-tuned models. 

### **5.2. Attention Alignment** 

Despite keeping attention branches frozen, Spec<sup>2</sup> R visibly improves the object alignment of CLS-token attention maps, as shown in Figure 6. In this section, we evaluate these improvements quantitatively. 

**Benchmarks.** The Energy Pointing Game (EPG) [27] on ImageNet-1K [21] measures the fraction of attention concentrated within ground-truth object bounding boxes, as- 

Table 1. **Object alignment of CLS-token attention.** We evaluate the best attention head using Energy Pointing Game (EPG) [27] on ImageNet-1K [21] and foreground intersection-over-union (IoU) on PASCAL VOC [8]. We report performance at the final transformer block (Last), the highest performance across blocks (Best), and the corresponding block index (Best Block). 

||**Ima**|**geNet-1K**|**(EPG)**|**PAS**|**CAL VO**|**C (IoU)**|
|---|---|---|---|---|---|---|
|Model|Last_↑_|Best_↑_|Best Block|Last_↑_|Best_↑_|Best Block|
|DINO-B/16|78.89|82.94|10|30.95|39.20|6|
|DeiT-III-B/16<br>|66.09|78.19|9|17.04|43.84|8|
|+ Spec<sup>2</sup>R|**85.84**|**85.84**|12|**40.16**|**46.11**|8|
|∆|**+19.75**|**+7.65**||**+23.12**|**+2.27**||
|DeiT-Distilled-B/16|64.15|76.89|9|14.65|35.71|6|
|+ Spec<sup>2</sup>R|**79.43**|**81.48**|10|**33.26**|**36.63**|6|
|∆|**+15.28**|**+4.59**||**+18.61**|**+0.92**||
|FlexiViT-B/16|65.43|73.79|10|21.72|41.10|8|
|+ Spec<sup>2</sup>R|**74.78**|**77.45**|11|**37.60**|**42.93**|8|
|∆|**+9.35**|**+3.66**||**+15.88**|**+1.83**||



sessing whether the model attends to relevant object regions. For a more precise evaluation of spatial alignment, we follow the DINO protocol on PASCAL VOC [8], measuring intersection-over-union (IoU) between attentionbased foreground masks and ground-truth segmentation masks. For both metrics, we evaluate attention maps at every transformer block, selecting the attention head with 

6 

Table 2. **Evaluation of patch representations across downstream tasks.** Semantic correspondence is evaluated using PCK [31] at three thresholds on SPair-71k [15] and PF-PASCAL [9]. Temporal tracking is evaluated on DAVIS [17] and MOSE [6] using _J_ , _F_ , and their mean. Object discovery is evaluated using TokenCut [29] CorLoc on PASCAL VOC07, VOC12 [8], and COCO20K [14]. ∆ denotes the absolute improvement over the corresponding pretrained model in percentage points. 

|||**Sem**|**antic Cor**|**respond**|**ence**||||**Temporal**|**Trackin**|**g**||**O**|**bject Disco**|**very**|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||**S**|**Pair-71k**||**P**|**F-PASCA**|**L**||**DAVIS**|||**MOSE**|||**TokenCu**|**t**|
|Model|0.05_↑_|0.10_↑_|0.20_↑_|0.05_↑_|0.10_↑_|0.20_↑_|_J ↑_|_F ↑_|_J_&_F ↑_|_J ↑_|_F ↑_|_J_&_F ↑_|VOC07_↑_|VOC12_↑_|COCO20K_↑_|
|DINO-B/16|11.81|26.99|46.21|28.58|51.41|69.51|60.69|63.86|62.28|31.63|38.43|35.03|57.37|62.54|48.20|
|DeiT-Distilled-B/16|11.31|27.37|48.16|27.17|49.63|68.68|59.79|62.19|60.99|30.23|37.05|33.64|52.62|56.22|45.72|
|+ Spec<sup>2</sup>R|**11.72**|**28.39**|**50.06**|**29.08**|**53.77**|**72.29**|**60.60**|**62.85**|**61.73**|**31.67**|**38.36**|**35.01**|**54.44**|**59.35**|**46.12**|
|∆|**+0.41**|**+1.02**|**+1.90**|**+1.91**|**+4.14**|**+3.61**|**+0.81**|**+0.66**|**+0.74**|**+1.44**|**+1.31**|**+1.37**|**+1.82**|**+3.13**|**+0.40**|
|DeiT-III-B/16|7.77|19.60|37.46|19.76|38.36|57.83|54.30|55.51|54.91|27.84|34.25|31.05|21.21|22.54|14.98|
|+ Spec<sup>2</sup>R|**9.22**|**22.95**|**43.39**|**22.45**|**45.98**|**65.24**|**57.04**|**58.67**|**57.86**|**30.82**|**36.63**|**33.72**|**35.66**|**40.35**|**28.63**|
|∆|**+1.45**|**+3.35**|**+5.93**|**+2.69**|**+7.62**|**+7.41**|**+2.74**|**+3.16**|**+2.95**|**+2.98**|**+2.38**|**+2.67**|**+14.45**|**+17.81**|**+13.65**|
|FlexiViT-B/16|9.20|22.23|41.26|22.37|43.87|63.50|58.01|60.19|59.10|31.21|37.35|34.28|11.14|14.79|9.28|
|+ Spec<sup>2</sup>R|**9.65**|**24.14**|**45.12**|**26.14**|**50.50**|**71.13**|**58.04**|**60.20**|**59.12**|**31.87**|**37.59**|**34.73**|**40.99**|**46.74**|**32.36**|
|∆|**+0.45**|**+1.91**|**+3.86**|**+3.77**|**+6.63**|**+7.63**|**+0.03**|**+0.01**|**+0.02**|**+0.66**|**+0.24**|**+0.45**|**+29.85**|**+31.95**|**+23.08**|



the highest alignment score. We report results for the final block and the best-performing block across the network, including its index (see Table 1). Results for all blocks are provided in the Appendix E. 

**Results.** As shown in Table 1, Spec<sup>2</sup> R improves attention alignment across all three supervised models on both benchmarks. The largest improvements are observed for DeiT-III, with final-block EPG increasing by **19.75** points and IoU by **23.12** points. Its best-block scores also improve by **7.65** and **2.27** points, allowing DeiT-III to surpass DINO on both benchmarks for both final and best blocks. For DeiT-Distilled, Spec<sup>2</sup> R improves final-block EPG and IoU by **15.28** and **18.61** points, surpassing DINO at the final block on both benchmarks. Its best-block scores also improve, narrowing the gap to DINO. FlexiViT shows similar improvements, with final-block EPG and IoU increasing by **9.35** and **15.88** points. This allows FlexiViT to surpass DINO on PASCAL VOC at both final and best blocks, while reducing the gap on ImageNet-1K. 

### **5.3. Patch Representation Quality** 

Following Spec<sup>2</sup> R fine-tuning, we observe a clear qualitative improvement in the object alignment of PCA projections of patch representations (see Figure 5). We next assess these improvements quantitatively across downstream tasks. 

#### **5.3.1. Semantic Correspondence.** 

**Benchmarks.** To assess whether patch representations contain consistent semantic correspondences between different instances of the same object category, we measure the Percentage of Correct Keypoints (PCK) [31] on SPair71k [15] and PF-PASCAL [9], at thresholds of 0.05, 0.10, and 0.20. 

**Results.** As shown in Table 2, Spec<sup>2</sup> R consistently improves semantic correspondence across both datasets and all PCK thresholds. For DeiT-Distilled, the largest gains are observed on PF-PASCAL, with improvements of **1.91** , **4.14** , and **3.61** points at thresholds of 0.05, 0.10, and 0.20. These improvements allow DeiT-Distilled to surpass DINO at all three thresholds on PF-PASCAL, as well as at two of three thresholds on SPair-71k. DeiT-III also shows significant gains, especially at higher PCK thresholds, improving by up to **5.93** points on SPair-71k and **7.62** points on PF-PASCAL. FlexiViT improves across all thresholds, with gains of up to **3.86** and **7.63** points on SPair-71k and PFPASCAL. Although DeiT-III and FlexiViT remain below DINO, both narrow the performance gap. 

#### **5.3.2. Temporal Tracking.** 

**Benchmarks.** We evaluate temporal tracking on DAVIS [17] and MOSE [6], measuring region similarity ( _J_ ), contour accuracy ( _F_ ), and their mean ( _J_ & _F_ ). We follow the DINO evaluation protocol for DAVIS, resizing frames of all videos to a shorter side of 480 pixels. Additionally, for MOSE we follow the DINOv3 setup, using a randomly selected 20% subset (301 videos) of the fully annotated training split. The IDs of the selected videos are provided in the Appendix G for reproducibility. 

**Results.** As shown in Table 2, Spec<sup>2</sup> R improves temporal tracking performance across both datasets for all three supervised models. DeiT-Distilled achieves performance close to DINO, with _J_ & _F_ improving by **0.74** points on DAVIS and **1.37** points on MOSE. On MOSE, DeiTDistilled surpasses DINO in region similarity and achieves nearly identical _J_ & _F_ ( **35.01** vs. **35.03** ). DeiT-III shows larger gains, improving _J_ & _F_ by **2.95** points on DAVIS and **2.67** points on MOSE, reducing the gap to DINO. FlexiViT starts with relatively strong DAVIS performance and shows 

7 



<!-- Start of picture text -->
IN-1K ROBUST ACC.  IN-1K ROBUST ACC.  IN-1K ROBUST ACC.<br>IN-1K ACCURACY<br>DEIT-III DEIT-DISTILLED FLEXIVIT<br>-0.4% -0.1% - 0.3%<br>+23.7% +11.0% + 9.5%<br><!-- End of picture text -->

Figure 7. **Classification accuracy preservation and adversarial robustness improvements with Spec**<sup>**2**</sup> **R.** ImageNet-1K [21] validation top-1 accuracy (left) and robust accuracy under APGD-CE adversarial attacks [4] (right), before and after Spec<sup>2</sup> R fine-tuning. Spec<sup>2</sup> R preserves classification accuracy within approximately 0 _._ 4 percentage points while improving robust accuracy by 9 _._ 5 to 23 _._ 7 percentage points, with the largest gain observed for DeiT-III [25]. 

only marginal improvements ( **+0.02** points), while achieving a larger gain of **0.45** points on MOSE. 

#### **5.3.3. Object Discovery.** 

**Benchmarks.** To assess the ability of patch representations to separate objects from the background, we evaluate unsupervised object discovery using TokenCut [29] on PASCAL VOC07, VOC12 [8], and COCO20K [14]. We report Correct Localization (CorLoc), measuring the percentage of images in which the predicted object bounding box overlaps the ground-truth box with an IoU of at least 0.5. 

**Results.** As shown in Table 2, Spec<sup>2</sup> R improves object discovery performance across all three datasets and supervised models. The largest gains are observed for FlexiViT, with CorLoc increasing by **29.85** , **31.95** , and **23.08** points on VOC07, VOC12, and COCO20K. DeiT-III also shows substantial improvements of **14.45** , **17.81** , and **13.65** points across the same datasets. DeiT-Distilled achieves smaller but consistent gains of **1.82** , **3.13** , and **0.40** points, reaching the closest performance to DINO. Although none of the supervised models surpass DINO, these results demonstrate significant improvements in object discovery, particularly for models with initially weak patch representations. 

### **5.4. Classification and Adversarial Robustness** 

**Classification Performance.** To assess whether improvements in patch representations come at the cost of classification performance, we evaluate ImageNet-1K [21] accuracy. As shown in Figure 7, Spec<sup>2</sup> R largely preserves classification performance across all three supervised models. Top1 accuracy decreases by only **0.4** , **0.1** , and **0.3** percentage points for DeiT-III, DeiT-Distilled, and FlexiViT. These results show that improvements in patch representation quality can be achieved with minimal impact on the original 

classification task. For detailed top-1 and top-5 accuracy results see Appendix E. 

**Adversarial Robustness.** We evaluate adversarial robustness using APGD-CE [4] under an _ℓ∞_ perturbation budget _ϵ_ ranging from 0 _._ 1 _/_ 255 to 1 _._ 0 _/_ 255. As shown in Figure 7, Spec<sup>2</sup> R consistently improves adversarial robustness across all three supervised models, with maximum gains of **23.7** , **11.0** , and **9.5** percentage points for DeiT-III, DeiT-Distilled, and FlexiViT. These gains are also reflected in higher AUC scores for all three models, reported in the Appendix E. Together, these results show that Spec<sup>2</sup> R improves adversarial robustness while maintaining competitive classification accuracy on clean images. 

## **6. Conclusions** 

We investigated why supervised ViTs lack the objectaligned structure of self-supervised models. Our spectral analysis shows that, while DINO progressively shifts its representations toward lower spatial frequencies, supervised ViTs accumulate high-frequency variations introduced by their MLP branches. Building on this finding, we introduce Spec<sup>2</sup> R, a regularization which limits this frequency growth. Without modifying a single attention parameter, Spec<sup>2</sup> R recovers object-aligned attention, suggesting that emergent properties and improved robustness are not a privilege of self-supervision, but lie hidden in supervised ViTs. 

**Limitations and Future Work.** Spec<sup>2</sup> R targets specific spectral properties of pretrained representations and does not address other limitations of supervised ViTs. Future work could apply our spectral analysis beyond supervised ViTs and integrate the regularization directly into training. 

8 

## **LLM Usage Statement** 

During the preparation of this work, we used OpenAI ChatGPT (GPT-6) as an auxiliary tool to extend related works research, provide editorial assistance, and assist in implementation of experimental setup. 

**Knowledge Support.** ChatGPT was used to broaden the search for related work and complement the authors’ existing knowledge of the field. 

**Editorial Assistance.** ChatGPT was used to improve grammar and organization of the manuscript. The scientific content, analysis, interpretations, solutions, and conclusions were developed by the authors. 

**Experimental Implementation.** ChatGPT was used to accelerate the implementation of experimental setup: data preparation, dataset loaders, and basic evaluation utilities. All generated code was refactored, reviewed and tested by the authors. The core method was humandeveloped and implemented independently by the authors. 

## **References** 

- [1] Randall Balestriero and Yann LeCun. Lejepa: Provable and scalable self-supervised learning without the heuristics. _arXiv preprint arXiv:2511.08544_ , 2025. 1 

- [2] Lucas Beyer, Pavel Izmailov, Alexander Kolesnikov, Mathilde Caron, Simon Kornblith, Xiaohua Zhai, Matthias Minderer, Michael Tschannen, Ibrahim Alabdulmohsin, and Filip Pavetic. Flexivit: One model for all patch sizes. In _2023 IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR)_ , pages 14496–14506. IEEE, 2023. 1, 2, 5, 3, 4, 6 

- [3] Mathilde Caron, Hugo Touvron, Ishan Misra, Hervé Jégou, Julien Mairal, Piotr Bojanowski, and Armand Joulin. Emerging properties in self-supervised vision transformers. In _2021 IEEE/CVF international conference on computer vision (ICCV)_ , pages 9630–9640. IEEE, 2021. 1, 2, 3, 4, 5, 

   - 6 

- [4] Francesco Croce and Matthias Hein. Reliable evaluation of adversarial robustness with an ensemble of diverse parameter-free attacks. In _International conference on machine learning_ , pages 2206–2216. PMLR, 2020. 8, 3 

- [5] Timothée Darcet, Maxime Oquab, Julien Mairal, and Piotr Bojanowski. Vision transformers need registers. In _International conference on learning representations_ , pages 2632– 2652, 2024. 2 

- [6] Henghui Ding, Chang Liu, Shuting He, Xudong Jiang, Philip HS Torr, and Song Bai. Mose: A new dataset for video object segmentation in complex scenes. In _2023 IEEE/CVF International Conference on Computer Vision (ICCV)_ , pages 20167–20177. IEEE, 2023. 1, 7, 4, 8 

- [7] Alexey Dosovitskiy, Lucas Beyer, Alexander Kolesnikov, Dirk Weissenborn, Xiaohua Zhai, Thomas Unterthiner, Mostafa Dehghani, Matthias Minderer, Georg Heigold, Sylvain Gelly, Jakob Uszkoreit, and Neil Houlsby. An Image is Worth 16x16 Words: Transformers for Image Recognition at Scale. In _ICLR_ , 2021. 1, 2 

- [8] Mark Everingham, Luc Van Gool, Christopher KI Williams, John Winn, and Andrew Zisserman. The pascal visual object classes (voc) challenge. _International journal of computer vision_ , 88(2):303–338, 2010. 6, 7, 8, 2, 4 

- [9] Bumsub Ham, Minsu Cho, Cordelia Schmid, and Jean Ponce. Proposal flow: Semantic correspondences from object proposals. _IEEE transactions on pattern analysis and machine intelligence_ , 40(7):1711–1725, 2017. 1, 7 

- [10] Geoffrey Hinton. Distilling the knowledge in a neural network. _arXiv preprint arXiv:1503.02531_ , 2, 2015. 5 

- [11] Salman Khan, Muzammal Naseer, Munawar Hayat, Syed Waqas Zamir, Fahad Shahbaz Khan, and Mubarak Shah. Transformers in vision: A survey. _ACM Computing Surveys (CSUR)_ , 2022. 1 

- [12] Diederik P Kingma and Jimmy Ba. Adam: A method for stochastic optimization. _arXiv preprint arXiv:1412.6980_ , 2014. 5, 2 

- [13] Mengcheng Lan, Chaofeng Chen, Yiping Ke, Xinjiang Wang, Litong Feng, and Wayne Zhang. Clearclip: Decomposing clip representations for dense vision-language inference. In _European Conference on Computer Vision_ , pages 143–160. Springer, 2024. 2 

- [14] Tsung-Yi Lin, Michael Maire, Serge Belongie, James Hays, Pietro Perona, Deva Ramanan, Piotr Dollár, and C Lawrence Zitnick. Microsoft coco: Common objects in context. In _European conference on computer vision_ , pages 740–755. Springer, 2014. 7, 8 

- [15] Juhong Min, Jongmin Lee, Jean Ponce, and Minsu Cho. Spair-71k: A large-scale benchmark for semantic correspondence. _arXiv preprint arXiv:1908.10543_ , 2019. 1, 7 

- [16] Maxime Oquab, Timothée Darcet, Théo Moutakanni, Huy Vo, Marc Szafraniec, Vasil Khalidov, Pierre Fernandez, Daniel Haziza, Francisco Massa, Alaaeldin El-Nouby, et al. Dinov2: Learning robust visual features without supervision. _arXiv preprint arXiv:2304.07193_ , 2023. 1, 2 

- [17] Jordi Pont-Tuset, Federico Perazzi, Sergi Caelles, Pablo Arbeláez, Alex Sorkine-Hornung, and Luc Van Gool. The 2017 davis challenge on video object segmentation. _arXiv preprint arXiv:1704.00675_ , 2017. 1, 7 

- [18] Marcin Przewie´zlikowski, Randall Balestriero, Wojciech Jasi´nski, Marek Smieja,<sup>´</sup> and Bartosz Zieli´nski. Beyond [cls]: Exploring the true potential of masked image modeling representations. In _Proceedings of the IEEE/CVF International Conference on Computer Vision (ICCV)_ , pages 23442–23452, 2025. 1 

- [19] Bill Psomas, Ioannis Kakogeorgiou, Konstantinos Karantzalos, and Yannis Avrithis. Keep it simpool: Who said supervised transformers suffer from attention deficit? In _2023 IEEE/CVF International Conference on Computer Vision (ICCV)_ , pages 5327–5337. IEEE, 2023. 2 

- [20] Alec Radford, Jong Wook Kim, Chris Hallacy, Aditya Ramesh, Gabriel Goh, Sandhini Agarwal, Girish Sastry, 

9 

Amanda Askell, Pamela Mishkin, Jack Clark, et al. Learning transferable visual models from natural language supervision. In _International conference on machine learning_ , pages 8748–8763. PmLR, 2021. 2 

_puter Vision and Pattern Recognition (CVPR)_ , pages 8344– 8353. IEEE, 2022. 2 

- [21] Olga Russakovsky, Jia Deng, Hao Su, Jonathan Krause, Sanjeev Satheesh, Sean Ma, Zhiheng Huang, Andrej Karpathy, Aditya Khosla, Michael Bernstein, Alexander C. Berg, and Li Fei-Fei. ImageNet Large Scale Visual Recognition Challenge. _IJCV_ , 2015. 4, 5, 6, 8, 2, 3, 7 

- [22] Cheng Shi, Yizhou Yu, and Sibei Yang. Vision transformers need more than registers. _arXiv preprint arXiv:2602.22394_ , 2026. 2 

- [23] Oriane Siméoni, Huy V Vo, Maximilian Seitzer, Federico Baldassarre, Maxime Oquab, Cijo Jose, Vasil Khalidov, Marc Szafraniec, Seungeun Yi, Michaël Ramamonjisoa, et al. Dinov3. _arXiv preprint arXiv:2508.10104_ , 2025. 1, 2, 4 

- [24] Hugo Touvron, Matthieu Cord, Matthijs Douze, Francisco Massa, Alexandre Sablayrolles, and Hervé Jégou. Training data-efficient image transformers & distillation through attention. In _International conference on machine learning_ , pages 10347–10357. PMLR, 2021. 1, 2, 5, 3, 4, 6 

- [25] Hugo Touvron, Matthieu Cord, and Hervé Jégou. Deit iii: Revenge of the vit. In _European conference on computer vision_ , pages 516–533. Springer, 2022. 1, 2, 3, 4, 5, 6, 8 

- [26] Ashish Vaswani, Noam Shazeer, Niki Parmar, Jakob Uszkoreit, Llion Jones, Aidan N Gomez, Łukasz Kaiser, and Illia Polosukhin. Attention is all you need. _Advances in neural information processing systems_ , 30, 2017. 1 

- [27] Haofan Wang, Zifan Wang, Mengnan Du, Fan Yang, Zijian Zhang, Sirui Ding, Piotr Mardziel, and Xia Hu. Score-cam: Score-weighted visual explanations for convolutional neural networks. In _2020 IEEE/CVF conference on computer vision and pattern recognition workshops (CVPRW)_ , pages 111– 119. IEEE, 2020. 6, 2, 4, 7 

- [28] Peihao Wang, Wenqing Zheng, Tianlong Chen, and Zhangyang Wang. Anti-oversmoothing in deep vision transformers via the fourier domain analysis: From theory to practice. _arXiv preprint arXiv:2203.05962_ , 2022. 2 

- [29] Yangtao Wang, Xi Shen, Shell Xu Hu, Yuan Yuan, James L Crowley, and Dominique Vaufreydaz. Self-supervised transformers for unsupervised object discovery using normalized cut. In _2022 IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR)_ , pages 14523–14533. IEEE, 2022. 1, 7, 8, 2 

- [30] Jiawei Yang, Katie Z Luo, Jiefeng Li, Congyue Deng, Leonidas Guibas, Dilip Krishnan, Kilian Q Weinberger, Yonglong Tian, and Yue Wang. Denoising vision transformers. In _European Conference on Computer Vision_ , pages 453– 469. Springer, 2024. 2 

- [31] Yi Yang and Deva Ramanan. Articulated human detection with flexible mixtures of parts. _IEEE transactions on pattern analysis and machine intelligence_ , 35(12):2878–2890, 2012. 7 

- [32] Sukmin Yun, Hankook Lee, Jaehyung Kim, and Jinwoo Shin. Patch-level representation learning for self-supervised vision transformers. In _2022 IEEE/CVF Conference on Com-_ 

10 

# **Spec**<sup>**2**</sup> **R: Recovering Emergent Properties in Supervised Vision Transformers** 

# Supplementary Material 

## **A. Detailed Formulation of Spec**<sup>**2**</sup> **R** 

In this section, we complement the spectral analysis description (see Section 3) by providing detailed mathematical formulations of its components. 

**PCA Projection.** Following Section 3, we construct perimage reference PCA basis _Bk_ from the final-block patch representations **_X_** _k ∈_ R<sup>_t×d_</sup> . For each image, we center **_X_** _k_ across patch tokens and estimate its three dominant principal components. For computational efficiency, we use five iterations of orthogonal iteration, followed by a RayleighRitz rotation to order the components by explained variance. The resulting per-image basis _Bk_ is shared across all blocks of the residual stream and treated as constant during backpropagation. For each block _i_ , we center the patch representations and project them onto the reference basis: 



<!-- Start of picture text -->
[ X i ] Bk = � X i − 1 X ¯ i � B k (8)<br><!-- End of picture text -->

where **_X_**<sup>¯</sup> _i ∈_ R<sup>1</sup><sup>_×d_</sup> is the mean patch representation and **_B_** _k ∈_ R<sup>_d×_3</sup> contains the basis vectors of _Bk_ as columns. 

**Discrete Fourier Spectrum.** Before Fourier analysis, each projected component [ **_X_** _i_ ] _b_ is reshaped into a spatial grid of size _g × g_ and extended by reflection padding of width _p_ = 6 to reduce boundary discontinuities. The reflected boundary values are detached from the computational graph, allowing gradients to propagate only through the original spatial grid. For each component _b ∈Bk_ , we compute the two-dimensional discrete Fourier amplitude spectrum: 



<!-- Start of picture text -->
A ( b i ) =  |F 2 D  (Pad([ X i ] b )) | (9)<br><!-- End of picture text -->

The zero-frequency (DC) coefficient is excluded from the following spectral aggregation. 

**Radial and Angular Binning.** To obtain discrete approximations of the spectral measures in Equation 2, we partition the Fourier frequency domain into _R_ = 12 radial bins and Θ = 18 angular bins. For frequency coordinates **_ω_** = ( _ωx, ωy_ ), we define the normalized radial frequency and orientation as 



<!-- Start of picture text -->
r ( ω ) = ∥ ω ∥ 2 θ ( ω ) = atan2( ωy, ωx ) mod  π (10)<br>√ 0 . 5 ,<br><!-- End of picture text -->

The radial coordinate lies in [0 _,_ 1], while the angular coordinate in [0 _, π_ ). 

We approximate the accumulated amplitude spectra using the mean Fourier magnitude within each bin: 



<!-- Start of picture text -->
Φ r ([ X i ] b, r ) := 1 � A ( b i )( ω )<br>| Ω r|<br>ω ∈ Ω r<br>(11)<br>Φ θ ([ X i ] b, θ ) := 1 � A ( b i )( ω )<br>| Ω θ|<br>ω ∈ Ω θ<br><!-- End of picture text -->

where Ω _r_ and Ω _θ_ denote the sets of non-DC Fourier frequencies assigned to radial bin _r_ and angular bin _θ_ . Averaging within each bin compensates for differences in the number of Fourier coefficients assigned to individual frequency intervals. 

**Spectral Normalization.** Finally, we normalize the radial and angular spectra independently by the sum of their binaveraged amplitudes: 



<!-- Start of picture text -->
Φ r ([ X i ] b, r )<br>˜Φ r ([ X i ] b, r ) :=<br>� Rj =1 Φ r ([ X i ] b, j )<br>(12)<br>Φ θ ([ X i ] b, θ )<br>˜Φ θ ([ X i ] b, θ ) :=<br>�Θ j =1 Φ θ ([ X i ] b, j )<br><!-- End of picture text -->

Both spectra are therefore sum-normalized independently for each image, block, and PCA component. These discrete distributions correspond to the normalized spectra Φ<sup>˜</sup> _r_ and ˜Φ _θ_ used in Equations 3 and 4. 

## **B. Additional Spectral Analysis** 

To complement the spectral analysis results in Section 3, Figure 8 presents radial moment trajectories and residual branch contributions for DeiT-III [25], DeiT-Distilled [24], and FlexiViT [2], using DINO [3] as a self-supervised reference. Across all three supervised models, we observe a progressive shift toward higher spatial frequencies, contrasting with the decreasing radial moment observed in DINO. The residual branch-level analysis shows a consistent pattern: attention contributions remain approximately non-positive, whereas MLP branches introduce positive radial moment changes in intermediate transformer blocks. These results extend the observations from DeiT-III in the main paper, showing that MLP-driven radial frequency expansion is a recurring characteristic of supervised ViT representations. 

## **C. Effect of Angular Preservation** 

The radial non-expansion loss _Lr_ is the primary component of Spec<sup>2</sup> R, responsible for suppressing the introduction of 

1 



<!-- Start of picture text -->
DeiT-III DeiT-Distilled FlexiViT<br><!-- End of picture text -->

Figure 8. **Radial moment dynamics across ViT blocks.** Top: Radial moment trajectories averaged over 10 _,_ 000 randomly sampled images from the ImageNet-1K [21] validation set. Middle and bottom: Changes in radial moment induced by MLP and attention residual branches ( _Fi_<sup>mlp</sup> and _Fi_<sup>attn</sup> ). For all considered models, MLP layers increase the radial moment (red region), producing the accumulating spatial variations. 



<!-- Start of picture text -->
Classification Attention alignment Object discovery<br>IN-1K Top-1 ACC IN-1K EPG VOC07<br>0.8 4 VOC IoU 4 VOC12<br>0.6 3 3<br>0.4 2 2<br>0.2 1 1<br>0.0 0 0<br>1 10 100 1 10 100 1 10 100<br>λr / λ KL λr / λ KL λr / λ KL<br>Δ (percentage points)<br><!-- End of picture text -->

Figure 9. **Effect of angular regularization** _Lθ_ **on DeiT-III [25] across loss-weight ratios** . Performance differences between Spec<sup>2</sup> R with and without the angular loss, evaluated across three ratios of radial to KL regularization ( _λr/λKL_ ). Positive values show improvements from angular regularization. We report ImageNet-1K [21] classification accuracy, attention alignment (EPG [27] and VOC foreground IoU [8]), and unsupervised object discovery (TokenCut [29] CorLoc on VOC07 and VOC12 [8]). 

high-frequency spatial components (see Section 4). This raises the question of whether the angular preservation loss _Lθ_ provides additional benefits to Spec<sup>2</sup> R regularization. To address this, we investigate its contribution to classification performance, attention alignment, and unsupervised object discovery across different ratios of radial and Kullback–Leibler (KL) contribution weights. 

We evaluate three radial loss weights, logarithmically spaced such that _λr ∈{_ 0 _._ 1 _,_ 1 _._ 0 _,_ 10 _._ 0 _}_ , while keeping the KL loss weight _λKL_ fixed at 0 _._ 1. For each configuration, we evaluate DeiT-III with and without the angular preservation loss. We measure ImageNet-1K [21] Top-1 accuracy to assess classification performance, Energy Pointing Game (EPG) [27] on ImageNet-1K and foreground IoU on PAS- 

CAL VOC [8] to evaluate attention alignment, and TokenCut [29] CorLoc on VOC07 and VOC12 to assess unsupervised object discovery. 

Table 3 reports the detailed results, while Figure 9 illustrates the changes introduced by angular preservation across different radial regularization strengths. The improvement in classification accuracy increases with the radial loss weight, from **+0.18** to **+0.81** percentage points, showing that angular preservation becomes increasingly beneficial for preserving classification performance under stronger radial regularization. In contrast, the gains in TokenCut object discovery are higher at lower radial loss weights, reaching **+3.37** and **+3.97** percentage points on VOC07 and VOC12, but diminishing to nearly zero at the highest radial contribution weight. Attention alignment also generally benefits from angular preservation, although without a similarly consistent trend. These results suggest that angular preservation complements radial non-expansion by mitigating its impact on classification performance, while additionally improving object discovery. 

## **D. Fine-tuning** 

We fine-tune all models using the Adam [12] optimizer with a batch size of 64 and a two-stage training procedure. In the first stage, we train for 300 steps with a learning rate of 10<sup>_−_5</sup> , setting the loss weights to _λ_ KL = 10<sup>_−_4</sup> and _λ_ rad = _λ_ ang = 1 _._ 0. In the second stage, we reset the optimizer, reduce the learning rate to 5 _×_ 10<sup>_−_6</sup> , and increase _λ_ KL to 0 _._ 1, while keeping the radial and angular loss weights unchanged. We continue fine-tuning for approximately 1 _,_ 000 optimization steps, with the training duration 

2 

Table 3. **Effect of angular regularization** _Lθ_ **on DeiT-III [25] accuracy, attention alignment and object discovery.** We evaluate radial non-expansion _Lr_ at different regularization strengths relative to Kullback–Leibler distillation, comparing classification accuracy, attention alignment, and object discovery with and without angular regularization. 

|||**Accuracy**|**Attention**|**Alignment**|**Object**|**Discovery**|
|---|---|---|---|---|---|---|
|_λr/λKL_|_Lθ_|**IN-1K ACC**_↑_|**IN-1K EPG**_↑_|**VOC IoU**_↑_|**TokenCut VOC07**_↑_|**TokenCut VOC12**_↑_|
|1|_×_|83.51|67.84|17.07|31.61|34.58|
||✓|**83.69**|**71.73**|**21.07**|**34.86**|**38.55**|
|10|_×_|82.99|85.69|39.24|32.29|37.82|
||✓|**83.36**|**85.84**|**40.16**|**35.66**|**40.35**|
|100|_×_|70.93|80.39|40.81|17.54|21.00|
||✓|**71.74**|**81.52**|**42.12**|**17.58**|**21.01**|



determined empirically by monitoring loss convergence and stopping once the losses plateau. Overall, this fine-tuning procedure requires only a small fraction of the ImageNet1K [21] training set, making Spec<sup>2</sup> R computationally inexpensive compared with full model training. 

## **E. Quantitative Results** 

In this section we provide additional quantitative evaluations of object alignment in attention maps, classification performance preservation, and adversarial robustness, complementing the results presented in Section 5.1. 

### **E.1. Attention Alignment** 

**Setup.** We provide a block-wise analysis of attention alignment for DeiT-III, DeiT-Distilled, and FlexiViT, comparing the reference models with their Spec<sup>2</sup> R-regularized versions. We evaluate attention alignment using Energy Pointing Game (EPG) on ImageNet-1K and foreground Intersection over Union (IoU) on PASCAL VOC 2012. For each transformer block, we evaluate individual attention heads and report the highest score and its corresponding head index. Detailed results are presented in Tables 6 and 7, while Figures 10 and 11 illustrate the block-wise trends. 

**Results.** Across all three architectures, Spec<sup>2</sup> R improves attention alignment in deeper transformer blocks. In the reference models, both EPG and foreground IoU peak at intermediate or late blocks before declining toward the final block. Spec<sup>2</sup> R mitigates this decline, producing highest improvements in final-block attention alignment. For DeiT-III, DeiT-Distilled, and FlexiViT, final-block EPG increases by **+19.75** , **+15.28** , and **+9.35** percentage points. Spec<sup>2</sup> R also shifts the block achieving the highest EPG toward deeper layers, from block 9 to 12 for DeiT-III, from block 9 to 10 for DeiT-Distilled, and from block 10 to 11 for FlexiViT. This suggests that regularization not only improves attention alignment but also allows object-aligned attention to persist further into the network. For foreground IoU, finalblock results improve by **+23.12** , **+18.61** , and **+15.88** per- 

Table 4. **Classification performance preservation on ImageNet1K [21].** Top-1 and Top-5 classification accuracy of DeiT-III [25], DeiT-Distilled [24], and FlexiViT [2] before and after Spec<sup>2</sup> R regularization. The highest score for each architecture is highlighted in bold, while the best overall results are additionally underlined. 

||**IN-1K A**|**ccuracy**|
|---|---|---|
|Model|Top-1_↑_|Top-5_↑_|
|DeiT-III-B/16|**83.79**|**96.59**|
|+ Spec<sup>2</sup>R|83.36|96.48|
|DeiT-B/16 Distilled|**83.39**|**96.49**|
|+ Spec<sup>2</sup>R|83.27|96.47|
|FlexiViT-B/16|**84.38**|**96.86**|
|+ Spec<sup>2</sup>R|84.13|96.75|



Table 5. **Adversarial robustness under APGD-CE [4] on ImageNet-1K [21].** Classification accuracy across increasing attack perturbation budget for DeiT-III [25], DeiT-Distilled [24], and FlexiViT [2], before (Original) and after Spec<sup>2</sup> R regularization. ∆ denotes the difference in percentage points. AUC is computed using trapezoidal integration over the evaluated attack perturbation budget _ϵ_ . 

||||**P**|**erturb**|**ation bu**|**dget**_ϵ_|**(**_×_1_/_2|55**)**|||||
|---|---|---|---|---|---|---|---|---|---|---|---|---|
|**Model**|0.0|0.1|0.2|0.3|0.4|0.5|0.6|0.7|0.8|0.9|1.0|**AUC**_↑_|
||||||**DeiT**|**-III**|||||||
|Original<br>|**83.79**|67.1|37.9|17.8|8.4|4.1|1.7|1.1|0.7|0.2|0.1|18.09|
|+ Spec<sup>2</sup>R|83.36|**75.2**|**59.9**|**41.5**|**25.9**|**16.1**|**10.8**|**6.5**|**4.1**|**2.4**|**1.8**|**28.5**|
|∆|**-0.43**|**+8.1**|**+22.0**|**+23.7**|**+17.5**|**+12.0**|**+9.1**|**+5.4**|**+3.4**|**+2.2**|**+1.7**|**+10.4**|
||||||**DeiT-D**|**istilled**|||||||
|Original<br>|**83.39**|73.1|56.2|41.0|26.9|18.9|12.0|7.9|5.2|3.7|1.9|28.75|
|+ Spec<sup>2</sup>R|83.27|**75.8**|**64.5**|**50.8**|**37.9**|**27.3**|**19.3**|**12.6**|**9.4**|**6.2**|**3.7**|**34.73**|
|∆|**-0.12**|**+2.7**|**+8.3**|**+9.8**|**+11.0**|**+8.4**|**+7.3**|**+4.7**|**+4.2**|**+2.5**|**+1.8**|**+5.97**|
||||||**Flexi**|**ViT**|||||||
|Original<br>|**84.38**|71.7|50.8|29.2|16.1|7.8|4.7|2.0|0.7|0.3|0.1|22.55|
|+ Spec<sup>2</sup>R|84.13|**74.8**|**57.8**|**38.7**|**23.9**|**14.3**|**8.6**|**5.3**|**3.0**|**1.2**|**1.1**|**27.02**|
|∆|**-0.25**|**+3.1**|**+7.0**|**+9.5**|**+7.8**|**+6.5**|**+3.9**|**+3.3**|**+2.3**|**+0.9**|**+1.0**|**+4.47**|



centage points for DeiT-III, DeiT-Distilled, and FlexiViT, also mitigating the decline observed in the reference models. However, unlike EPG, the best-performing block remains unchanged across all three architectures (block 8 for DeiT-III and FlexiViT, and block 6 for DeiT-Distilled). 

### **E.2. Performance Preservation** 

Table 4 presents Top-1 and Top-5 classification accuracies on ImageNet-1K for DeiT-III, Deit-Distilled and FlexiViT, before and after Spec<sup>2</sup> R. Spec<sup>2</sup> R preserves classification performance across all three architectures, with Top-1 accuracy decreasing by at most **-0.43** percentage points and Top-5 accuracy by at most **-0.11** percentage points. These results show that our finetuning largely preserves the classification performance of the original models. 

### **E.3. Adversarial Robustness** 

Table 5 provides detailed APGD-CE adversarial robustness [4] results on ImageNet-1K across perturbation bud- 

3 



<!-- Start of picture text -->
DeiT-III DeiT-Distilled FlexiViT<br>0.85 Original Original Original<br>Spec²R Spec²R Spec²R<br>0.80<br>0.75<br>0.70<br>0.65<br>1 3 5 7 9 11 1 3 5 7 9 11 1 3 5 7 9 11<br>Transformer block Transformer block Transformer block<br>Energy Pointing Game<br><!-- End of picture text -->

Figure 10. **Best-head EPG [27] across transformer blocks on ImageNet-1K.** Block-wise Energy Pointing Game (EPG) scores for DeiTIII [25], DeiT-Distilled [24], and FlexiViT [2], comparing reference models (Original) with their Spec<sup>2</sup> R-regularized versions. For each block, we plot the highest EPG score across all attention heads. Spec<sup>2</sup> R improves attention alignment mostly in deeper blocks, mitigating the decline observed in reference models and shifting the highest EPG scores toward later blocks. 



<!-- Start of picture text -->
DeiT-III DeiT-Distilled FlexiViT<br>0.45 Original Original Original<br>0.40 Spec²R Spec²R Spec²R<br>0.35<br>0.30<br>0.25<br>0.20<br>0.15<br>1 3 5 7 9 11 1 3 5 7 9 11 1 3 5 7 9 11<br>Transformer block Transformer block Transformer block<br>Foreground IoU<br><!-- End of picture text -->

Figure 11. **Best-head foreground IoU across transformer blocks on PASCAL VOC 2012 [8].** Block-wise foreground Intersection over Union (IoU) scores for DeiT-III [25], DeiT-Distilled [24], and FlexiViT [2], comparing reference models (Original) with their Spec<sup>2</sup> R- regularized versions. For each block, we plot the highest foreground IoU score across all attention heads. Spec<sup>2</sup> R improves foreground alignment in deeper blocks, mitigating the decline observed in reference models. Unlike EPG (see Figure 10), the best-performing block index remains unchanged across all three architectures. 

gets _ϵ_ ranging from 0 _._ 1 _/_ 255 to 1 _._ 0 _/_ 255, complementing the trends shown in Figure 7. Spec<sup>2</sup> R improves adversarial accuracy across all evaluated nonzero perturbation budgets, with the largest gains of **+23.7** , **+11.0** , and **+9.5** percentage points for DeiT-III, DeiT-Distilled, and FlexiViT. To summarize robustness across the full perturbation range, we compute the area under the robust accuracy curve (AUC) using trapezoidal integration. Spec<sup>2</sup> R increases AUC by **+10.40** , **+5.97** , and **+4.47** percentage points, showing that the improvements extend beyond individual perturbation budgets. These results show that Spec<sup>2</sup> R consistently improves adversarial robustness under APGD-CE attack. 

object alignment of CLS-token attention maps, extending the DeiT-III results presented in Figure 6. This observation is consistent with numerical improvements from Tables 6 and 7, as well as trends plotted in Figures 10 and 11. 

**Patch representations.** For patch representations, we perform per-image PCA on the final-block patch tokens and map the projections onto the three dominant principal components to RGB channels. Similarly to attention results, for all models, regularized patch representations show removed high-frequency artifacts and more object-aligned structures, consistent with the DeiT-III observations in Figure 5. 

## **F. Qualitative Results** 

We present additional qualitative comparisons of object alignment in CLS-token attention maps (Figure 12) and the spatial structure of patch representations (Figure 13). We compare: DeiT-III, DeiT-Distilled, and FlexiViT before and after Spec<sup>2</sup> R regularization. 

**Attention alignment.** For attention visualization, we average the final-block CLS-token attention maps across all heads. For all considered models, Spec<sup>2</sup> R improves the 

## **G. Additionals** 

**MOSE evaluation subset.** For temporal tracking evaluation on MOSE [6], we randomly select 301 videos (20%) from the fully annotated MOSE training split, matching the subset size used in DINOv3 [23]. To ensure reproducibility, we sort all video identifiers, shuffle them using Python’s random.Random with seed 42, and select the first 301 videos. The same subset is used for all evaluated models. We provide the selected video identifiers in Table 8 for reproducibility. 

4 

|INPUTIMAGE<br>SPEC<sup>2</sup>R[DeiT-III]|SPEC<sup>2</sup>R[DeiT-D.]|DeiT-III<br><br>SPEC<sup>2</sup>R[FLEXIVIT]|DeiT-D.<br>FLEXIVIT|
|---|---|---|---|

































































































































Figure 12. **Qualitative comparison of final-layer CLS-token attention.** CLS-token attention maps averaged across heads on ImageNet1K [21] images for six ViT-B16 variants: Spec<sup>2</sup> R[DeiT-III], Spec<sup>2</sup> R[DeiT-Distilled], Spec<sup>2</sup> R[FlexiViT], DeiT-III [25], DeiT-Distilled [24], FlexiViT [2]. Despite keeping attention parameters frozen, Spec<sup>2</sup> R largely improves object-alignment of attention maps for all baseline models. 

5 



<!-- Start of picture text -->
INPUT  IMAGE SPEC 2 R[DeiT-III] SPEC 2 R[DeiT-D.] SPEC 2 R[FLEXIVIT] DeiT-III DeiT-D. FLEXIVIT<br><!-- End of picture text -->

Figure 13. **Qualitative comparison of final-layer patch representations.** RGB visualizations of the top three principal components of patch tokens on ImageNet-1K [21] images for six ViT-B16 variants: Spec<sup>2</sup> R[DeiT-III], Spec<sup>2</sup> R[DeiT-Distilled], Spec<sup>2</sup> R[FlexiViT], DeiTIII [25], DeiT-Distilled [24], FlexiViT [2]. Spec<sup>2</sup> R removes high-frequency artifacts and improves object alignment of patch representations for all baseline models. 

6 

Table 6. **Best-head EPG [27] on ImageNet-1K [21].** We evaluate Energy Pointing Game (EPG) independently for each attention head and report the highest score and corresponding head index for every transformer block. Results are shown for the reference baseline models and Spec<sup>2</sup> R-regularized models, with ∆ as the difference in EPG percentage points. The highest score for each configuration is highlighted in bold. 

Table 7. **Best-head foreground IoU on VOC2012 [8].** We evaluate foreground Intersection over Union (IoU) independently for each attention head and report the highest score and corresponding head index for every transformer block. Results are shown for the reference baseline models and Spec<sup>2</sup> R-regularized models, with ∆ as the difference in IoU percentage points. The highest score for each configuration is highlighted in bold. 

|Block Index|Refere|nce|Spec<sup>2</sup>|R|∆EPG|Block Index|Refere|nce|Spec<sup>2</sup>|R|∆IoU|
|---|---|---|---|---|---|---|---|---|---|---|---|
||Head Index|EPG_↑_|Head Index|EPG_↑_|||Head Index|IoU_↑_|Head Index|IoU_↑_||
|||**DeiT-II**|**I**|||||**DeiT-III**||||
|1|8|61.29|8|61.29|+0.00|1|7|22.50|7|22.50|+0.00|
|2|9|65.43|9|65.43|+0.00|2|11|30.78|11|30.78|+0.00|
|3|5|69.68|5|69.68|+0.00|3|12|32.59|12|32.59|+0.00|
|4|12|69.26|12|67.69|**-1.57**|4|11|33.32|11|31.03|**-2.29**|
|5|4|65.67|4|65.30|**-0.37**|5|4|34.75|4|34.41|**-0.34**|
|6|9|66.33|9|67.48|**+1.15**|6|3|33.80|11|34.69|**+0.89**|
|7|6|68.66|6|70.74|**+2.08**|7|3|36.61|3|39.27|**+2.66**|
|8|3|73.96|3|76.13|**+2.17**|8|9|**43.84**|9|**46.11**|**+2.2**7|
|9|10|**78.19**|10|81.22|**+3.03**|9|5|36.98|5|39.66|**+2.68**|
|10|4|72.16|3|80.42|**+8.26**|10|4|28.83|8|34.47|**+5.64**|
|11|8|71.91|4|80.93|**+9.02**|11|8|23.93|3|37.07|**+13.14**|
|12|3|66.09|3|**85.84**|**+19.75**|12|11|17.04|11|40.16|**+23.12**|
|||**DeiT-Disti**|**lled**|||||**DeiT-Distil**|**led**|||
|1|11|66.42|11|66.42|+0.00|1|1|27.72|1|27.72|+0.00|
|2|7|67.40|7|67.40|+0.00|2|12|25.65|12|25.65|+0.00|
|3|8|67.06|8|67.06|+0.00|3|2|33.48|2|33.48|+0.00|
|4|6|66.81|6|66.65|**-0.16**|4|11|34.55|11|34.06|**-0.49**|
|5|1|66.93|1|66.97|**+0.04**|5|3|35.08|3|35.00|**-0.08**|
|6|2|69.02|2|69.95|**+0.93**|6|3|**35.71**|3|**36.63**|**+0.92**|
|7|5|72.87|5|73.61|**+0.74**|7|4|31.02|4|32.48|**+1.46**|
|8|5|73.68|5|75.21|**+1.53**|8|5|32.30|5|32.48|**+0.18**|
|9|11|**76.89**|11|79.27|**+2.38**|9|11|28.05|4|27.88|**-0.17**|
|10|11|75.93|11|**81.48**|**+5.55**|10|8|27.03|12|27.33|**+0.30**|
|11|8|68.14|1|78.98|**+10.84**|11|8|18.57|7|26.61|**+8.04**|
|12|9|64.15|8|79.43|**+15.28**|12|7|14.65|12|33.26|**+18.61**|
|||**FlexiVi**|**T**|||||**FlexiViT**||||
|1|11|64.99|11|64.99|+0.00|1|2|23.34|2|23.34|+0.00|
|2|4|65.96|4|65.96|+0.00|2|12|28.97|12|28.97|+0.00|
|3|5|67.34|5|67.34|+0.00|3|8|34.42|8|34.42|+0.00|
|4|8|65.35|8|64.82|**-0.53**|4|2|30.04|2|29.71|**-0.33**|
|5|3|63.65|3|63.02|**-0.63**|5|6|29.34|6|28.18|**-1.16**|
|6|2|64.35|2|65.13|**+0.78**|6|7|30.95|6|32.98|**+2.03**|
|7|8|67.46|8|69.03|**+1.57**|7|12|34.28|2|37.74|**+3.46**|
|8|4|70.77|4|72.91|**+2.14**|8|11|**41.10**|11|**42.93**|**+1.83**|
|9|12|73.04|12|75.10|**+2.06**|9|12|37.76|12|39.27|**+1.51**|
|10|5|**73.79**|5|76.57|**+2.78**|10|5|36.79|6|38.85|**+2.06**|
|11|6|70.85|5|**77.45**|**+6.60**|11|8|27.01|3|36.49|**+9.48**|
|12|7|65.43|7|74.78|**+9.35**|12|5|21.72|5|37.60|**+15.88**|



7 

Table 8. **MOSE [6] evaluation video identifiers.** Identifiers of the 301 videos selected from the fully annotated MOSE training split for temporal tracking evaluation. The subset was generated by sorting all video identifiers, shuffling them using Python’s random.Random with seed 42, and selecting the first 301 videos. The same subset is used for all evaluated models. 

||||**MOSE**|**Evaluation**|**Split (301**|**randomly**|**selected vid**|**eo IDs)**||||
|---|---|---|---|---|---|---|---|---|---|---|---|
|0165667b|01e3cec8|028f6f64|02deca50|03e0f9b8|056e4786|05ed1023|0644075b|06772c9a|0770ad03|08a5c662|0ab68ba2|
|0be33bc1|0d1fe009|0e05fabe|0f3b1fcb|100edaef|103b3ca8|1106f3a7|110da3cf|111bb373|115da184|12099d59|1251a1c9|
|1291276c|14655f54|15654ee1|15a7f602|15c41c4b|15e7e4d1|16130bd3|1b6472c1|1b7eada8|1dbca5cc|1eac1aff|1f220f98|
|1f805416|1fc0e6a8|1feae28e|203733e7|22e8b380|23454d80|23b9a3ea|277ad883|2861dd53|29ff29f6|2f9e704c|305731ed|
|30e41f1e|31caacec|327cd258|330ac20d|342c0b2a|34a5f964|37af9ac1|38030c69|38568758|3a407bd9|3a6e6ace|3a739934|
|3afd02d7|3ba93641|3d9a7023|3e5ad020|3f003746|3f313a2f|405e3ee7|4190c83a|423a50e6|43030c4c|43199a98|43c04ad2|
|43dc67f7|440d5072|442ffb54|46705bb3|46a502de|4795259b|484d48a3|48e2afc5|4c56bbea|4ca87c14|4e2b4dc7|4ed71139|
|4fa342f5|4fa6d325|526195de|529c6889|53dc7db4|54b9dbba|54eda06d|55ae6921|578f71da|57ad022e|57d47640|5825f0e0|
|58264713|592b4dee|5c20c48a|5d24e4ea|5dcc5238|5f14e5d2|5f3e8022|5f54d077|616ad8ec|61a2e246|62132822|62529cd4|
|631b82bd|6487110a|6555cdcf|65856fa0|660e3b70|6728528d|6786602e|68954daf|6ba9e61f|6c736334|6ec5da3a|6f5144b6|
|723fd024|725d4bfb|74f0687c|75b26f88|77ccb57d|780a25de|781af187|78bf9b51|790285e8|7a056996|7a6aa1ef|7ade3068|
|7bdd197d|7be91184|7c78e351|7d512591|7e704f2e|800b5eac|800e3c14|80d978e9|857ddc6e|85addee5|85d694d7|86571569|
|86a949e2|86d5b29b|872b76de|87e32230|87fc565c|88cd32f3|89fe6899|8d23ddcc|8f2e04bc|8fa0e537|8fdb48e5|90cb46cb|
|9113c9d4|9293b755|932ad0a6|93723f88|93e22d48|94767cb4|95215aa1|95ab2d0f|95dce33c|962ae0e2|9698f06e|99350a74|
|999e07cb|9c88ae45|9d000306|9d394f1a|9d9ae988|9e85179b|a217538c|a218e951|a23048fe|a2df1bee|a338c8aa|a386eaa2|
|a4287634 <br>aa185af5|a4457543<br>aa911a8e|a4fc4f17<br>aa92e070|a658e949<br>aafea009|a6f0d882<br>acec8407|a6fcde01<br>adb82dc9|a84c60e6 <br>adf443e1|a8828854 <br>ae043406|a938c6b2 <br> ae470d2b|a946317a<br> b0d09e6a|a95f0aea<br>b0ffaf3b|a96b3010<br>b1b32ddd|
|b20e6781|b30744df|b33ade7c|b3745d91|b454fdbc|b604f2dd|b6148745|b898c99e|b926e1ad|b942ce0a|ba61a719|ba9ea03d|
|bb8639e1|bbe97d18|bc844942|bdc5ccf7|bfd28682|c047a092|c07ab37e|c1a40349|c205a718|c3b350b9|c409ca4d|c463c7e5|
|c4c7bc5d|c818d30a|c9012bf6|c9080ed1|c9fdf703|cac39070|cbdbc6c3|cbe75cae|cc41ba05|ce733e8a|cf01df5b|cf376cf1|
|d0d8b874|d156b96f|d25ff89d|d2878895|d2aa8c66|d2e75e95|d2efeb4b|d321dde4|d3af3c85|d48c552d|d7066e20|d8623d26|
|da5e4bc5|da7080cd|da7dee28|dba172b1|dc2c570d|dc8679e0|dd3f4a07|de2f2a6a|e14d1f96|e15e4de8|e18f1dea|e1c48bdd|
|e2160f17|e325a6d4|e362c16b|e4a72496|e4b6d2a0|e4cec154|e53611da|e5665030|e6e48ac8|e6f3bf07|e89b1501|ea65e6b7|
|eabdf66a|eaed776d|eb4d26e1|ed81c485|ee91f783|eeaaa67e|eec4c008|f07dd347|f0ba8748|f22c39ce|f3ada126|f407a414|
|f494e9fa<br>fe6a535a|f6786ab5|f6bfc699|f6de8226|f6edee5c|f9cda066|fa95a6a2|faf7d852|fbfb6e30|fc6086dd|fd137178|fdb2e432|



8 

