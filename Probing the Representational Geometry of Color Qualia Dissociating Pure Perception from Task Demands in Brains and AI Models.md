Symmetry and Geometry in Neural Representations 

Under Review - Proceedings Track 1–7, 2025 

Proceedings Track 

**Probing the Representational Geometry of Color Qualia: Dissociating Pure Perception from Task Demands in Brains and AI Models** 

### **Jing Xu** 

jxu101@ur.rochester.edu 

_University of Rochester_ 

**Editors:** List of editors’ names 

## **Abstract** 

Probing the computational underpinnings of subjective experience, or qualia, remains a central challenge in cognitive neuroscience. This project tackles this question by performing a rigorous comparison of the representational geometry of color qualia between state-of-the-art AI models and the human brain. Using a unique fMRI dataset with a ”noreport” paradigm, we use Representational Similarity Analysis (RSA) to compare diverse vision models against neural activity under two conditions: pure perception (“no-report”) and task-modulated perception (“report”). Our analysis yields three principal findings. First, nearly all models align better with neural representations of pure perception, suggesting that the cognitive processes involved in task execution are not captured by current feedforward architectures. Second, our analysis reveals a critical interaction between training paradigm and architecture, challenging the simple assumption that Contrastive Language-Image Pre-training(CLIP) training universally improves neural plausibility. In our direct comparison, this multi-modal training method enhanced brain-alignment for a vision transformer(ViT), yet had the opposite effect on a ConvNet. Our work contributes a new benchmark task for color qualia to the field, packaged in a Brain-Score compatible format. This benchmark reveals a fundamental divergence in the inductive biases of artificial and biological vision systems, offering clear guidance for developing more neurally plausible models. 

**Keywords:** Representational Geometry, Symmetry, Computational Neuroscience, Color Qualia, Mechanistic Interpretability 

## **1. Introduction** 

Deep neural networks serve as the leading computational models of the primate visual system, yet significant gaps between artificial and biological vision persist. A major research effort aims to close this gap by creating more neurally plausible models(Celeghin et al., 2023).Some approaches modify the training diet to be more biologically realistic; for instance, training models on blurry images—a common feature of natural vision—improves neural alignment, shape sensitivity, and robustness(Jang and Tong, 2024).Other approaches directly optimize models on neural data, demonstrating that “teaching” a model to predict fMRI signals can enhance its brain-likeness (Lu and Wang, 2025). Within this context, a foundational challenge is that the very act of reporting a percept can alter its neural representation. Seminal work by Brouwer and Heeger (2009, 2013) showed that the task of naming a color reshapes its neural code, a confound that complicates direct comparisons between task-optimized models and the brain’s perceptual states. 

© 2025 J. Xu. 

Xu 

# Proceedings Track 

To disentangle perception from the act of reporting, we use a unique fMRI dataset from Hirao et al. (2025) that provides neural data for color qualia under both “no-report” (pure perception) and “report” (task-modulated) conditions. Using Representational Similarity Analysis (RSA), we conduct a large-scale comparison between the representational geometry of over 30 AI models and these two distinct neural states. This approach allows us to contribute a new benchmark for color representation while highlighting a fundamental divergence in the inductive biases that govern artificial and biological vision. 

## **2. Method** 

### **2.1. Human Neuroimaging Data and Experimental Design** 

We analyzed fMRI data from 20 participants in a public dataset by Hirao et al. (2025). Functional images were acquired on a 3T Siemens Verio scanner with a 32-channel head coil (TR=1000ms, 3.2mm isotropic voxels). This dataset contains neural responses to nine distinct colors presented under two conditions:(1) a “no-report” condition, where participants passively viewed the colors, designed to isolate neural signals of pure perception; and (2) a “report” condition, where participants performed a one-back color similarity judgment task. For each participant, we extracted the voxel patterns corresponding from the whole brain corresponding to each of the nine colors for both conditions. 

### **2.2. AI Vision Models** 

We selected a diverse suite of over 30 state-of-the-art vision models for comparison. This suite was chosen to span a range of architectures (e.g., CNNs and Vision Transformers) and training paradigms (e.g., supervised and multi-modal CLIP). For each model, we used the Brain-Score platform(The Brain-Score Team, 2025) to automatically identify the layer with the highest neural predictivity to primate area V4. For each model,we extracted feature activations from this functionally-defined layer with the highest neural predictivity in response to the same nine color stimuli. 

### **2.3. Representational Similarity Analysis** 

To quantitatively compare the representational geometry between the AI models and the human brain, we employed RSA. The analysis, adapted from The Brain-Score Team (2025) , proceeded in two main stages: (1) construction of Representational Similarity Matrices (RSMs) for both brain and model data, and (2) quantitative comparison of these RSMs to score model-brain alignment and contextualize the results with a noise ceiling. 

1. **Feature Selection:** To improve the signal-to-noise ratio, we first discarded features (voxels or units) with near-zero variance. Then we selected only the most responsive features—those whose mean activation across all stimuli was greater than 3.1 standard deviations from the population mean of feature means (Nili et al., 2014). 

2. **Normalization:** The selected feature patterns were z-scored to normalize their activations before computing the RSM. 

2 

Representational Geometry of Color Qualia 

# Proceedings Track 

3. **Similarity Calculation:** The final RSM was computed as the Pearson correlation matrix of these normalized patterns. Each entry _RSMij_ in the resulting 9 _×_ 9 matrix represents the Pearson correlation coefficient _r_ between the brain’s/model’s response patterns to color _i_ and color _j_ . 

To score the alignment between model and brain geometries, we vectorized the offdiagonal elements of each RSM. The model’s vector was then compared against each of the 20 human subject vectors using Spearman’s rank correlation. The final score is the average of these 20 correlation coefficients, a process performed separately for both the ”no-report” and ”report” conditions. To contextualize these scores, we estimated a noise ceiling using a leave-one-subject-out procedure(Nili et al., 2014). This ceiling represents the theoretical upper performance bound given the data’s inter-subject variability and is calculated by correlating each subject’s RSM with the average of the remaining subjects’ RSMs. 

## **3. Result** 

By comparing the representational geometry of color qualia between AI models and human fMRI data under pure perception and task-modulated conditions, we uncovered three findings that reveal a fundamental divergence between artificial and biological vision. 

### **3.1. AI Models Align Better with Pure Perception** 

Across the models evaluated, the average neural alignment was substantially higher for the “no-report” condition (mean =0 _._ 020) than for the “report” condition (mean = _−_ 0 _._ 010).This general trend was highly consistent: an overwhelming majority of models—28 out of 31 (90%)—scored higher in the “no-report” condition. This demonstrates that current feedforward architectures struggle to capture the geometric shifts induced by task demands. 

### **3.2. Training Paradigms Interact with Model Architecture** 

We uncover a critical interaction between training paradigm and architecture (Figure 1b). Multi-modal CLIP training enhanced neural alignment(+0.058) for a ViT but impaired it(0.0474) for a ConvNet, relative to supervised counterparts. This challenges the assumption that CLIP training universally improves neural plausibility for basic perceptual features. 

### **3.3. AI Models Learn Abstract Symmetries Absent in Human Brain Representations** 

We uncovered a fundamental divergence in the representational geometries learned by AI and the brain (Figure 2). High-performing AI models learn the abstract mathematical symmetry of HSV color space, evidenced by a strong anti-diagonal structure in their RDMs. This geometric pattern is absent in human neural RDMs, which are instead constrained by biological principles like color opponency. This tendency to learn abstract symmetries was general across most models we tested (see Appendix, Figure A1), revealing a profound difference in the inductive biases of artificial and biological vision. 

3 

Xu 

# Proceedings Track 







<!-- Start of picture text -->
( a ) Overall Performance ( b ) CLIP vs. Supervised Training<br><!-- End of picture text -->

Figure 1: **Quantitative comparison of AI models and human brain representations. (a)** Model similarity scores to neural data under no-report (x-axis) vs. report (y-axis) conditions. The dashed line represents identity ( _y_ = _x_ ). Nearly all models fall below this line. **(b)** Direct comparison of neural alignment for models with and without CLIP training. 



- Figure 2: **Qualitative divergence in representational geometry.** RDMs for human brain activity and AI models. The small color suqares means what color is compared. The two leftmost panels show the average RDM from human fMRI data in the no-report and report conditions, respectively. The green array, with no dark purple going through, reveals they lack any clear off-diagonal structure. In contrast, the RDM of the best-performing AI model (third panel) exhibits an antidiagonal structure(blue array), reflecting the abstract mathematical symmetry of the HSV color space. 

4 

Representational Geometry of Color Qualia 

# Proceedings Track 

## **4. Discussion** 

Future work will extend this analysis hierarchically across the visual pathway (e.g., V1, V4, IT) to map where geometric differences emerge. Additionally, a theoretical ‘HSV angle model,’ with an RSM defined purely by color angle, should be tested against our benchmark. High performance from such a simple model would confirm that current networks may rely on abstract mathematical shortcuts absent in biological vision. 

## **References** 

- Gijs Joost Brouwer and David J Heeger. Decoding and reconstructing color from responses in human visual cortex. _Journal of Neuroscience_ , 29(44):13992–14003, 2009. 

- Gijs Joost Brouwer and David J Heeger. Categorical clustering of the neural representation of color. _Journal of Neuroscience_ , 33(39):15454–15465, 2013. 

- Alessia Celeghin, Alessio Borriero, Davide Orsenigo, Matteo Diano, Carlos Andr´es M´endez Guerrero, Alan Perotti, Giovanni Petri, and Marco Tamietto. Convolutional neural networks for vision neuroscience: significance, developments, and outstanding issues. _Frontiers in Computational Neuroscience_ , Volume 17 - 2023, 2023. ISSN 1662-5188. doi: 10.3389/fncom.2023.1153572. URL `https://www.frontiersin.org/journals/ computational-neuroscience/articles/10.3389/fncom.2023.1153572` . 

- Takahiro Hirao, Mitsuhiro Miyamae, Daisuke Matsuyoshi, Ryuto Inoue, Yuhei Takado, Takayuki Obata, Makoto Higuchi, Naotsugu Tsuchiya, and Makiko Yamada. A neuroimaging dataset during sequential color qualia similarity judgments with and without reports. _Scientific Data_ , 12(1):389, 2025. doi: 10.1038/s41597-025-04511-0. URL `https://doi.org/10.1038/s41597-025-04511-0` . 

- Hojin Jang and Frank Tong. Improved modeling of human vision by incorporating robustness to blur in convolutional neural networks. _Nature Communications_ , 15 (1):1989, 2024. doi: 10.1038/s41467-024-45679-0. URL `https://doi.org/10.1038/ s41467-024-45679-0` . 

- Zitong Lu and Yile Wang. Teaching cornet human fmri representations for enhanced model-brain alignment. _Cognitive Neurodynamics_ , 19(1):61, 2025. doi: 10.1007/ s11571-025-10252-y. URL `https://doi.org/10.1007/s11571-025-10252-y` . 

- Hamed Nili, Cai Wingfield, Alexander Walther, Li Su, William Marslen-Wilson, and Nikolaus Kriegeskorte. A toolbox for representational similarity analysis. _PLOS Computational Biology_ , 10(4):1–11, 04 2014. doi: 10.1371/journal.pcbi.1003553. URL `https://doi.org/10.1371/journal.pcbi.1003553` . 

- The Brain-Score Team. Brain-Score. `https://www.brain-score.org/vision/` , 2025. Accessed: 2025-08-25. 

## **Appendix A. First Appendix** 

5 

Xu 

# Proceedings Track 



Figure 3: **RDMs for all tested models.** This figure shows the 9 _×_ 9 RDM for each of the AI models evaluated in this study. A prominent anti-diagonal structure, highlighted by the cyan curves on select plots, is visible in many of the high-performing models, particularly those based on ViT and CLIP training paradigms. This provides visual evidence that the tendency to learn the abstract mathematical symmetry of the stimulus set is a general phenomenon across a wide range of modern vision models. 

6 

Representational Geometry of Color Qualia 

Proceedings Track 

7 

