# **A Navigable Manifold of Hypothesized Consciousness-Spectrum States in Language Model Representations** 

### **Sophie Zhao** 

School of Computer Science Georgia Institute of Technology 

```
sophie.m.zhao@gmail.com sophie.zhao@gatech.edu
```

## **Abstract** 

Across contemplative, philosophical, and psychological accounts, human consciousness is often described along a similar spectrum, ranging from reactive and self-focused patterns to more integrative and coherent ones. Understanding whether language models encode such a structured, human-interpretable consciousness spectrum in representation space is important for model guidance, evaluation and alignment. In this work, we study the geometric structure and dynamics of patterns along this spectrum in transformer embedding spaces. We show that embeddings exhibit a globally organized geometry aligned with this spectrum: sentences associated with similar states cluster into locally coherent regions, forming a structured manifold. In particular, higher-level and lower-level regions exhibit convexity-like stability, while intermediate regions form a transition corridor. Dynamically, both utility-guided and geometry-only greedy trajectories consistently traverse from lower- to higher-level regions, passing through intermediate tiers, indicating that navigability is an intrinsic property of the representation space, guided but not dictated by a global directional signal. These results suggest that embedding spaces encode structured and navigable geometry aligned with a hypothesized consciousness-spectrum taxonomy, broadly inspired by recurring structural descriptions of human consciousness across contemplative traditions, philosophy, and modern psychology, providing a representation-level perspective for analyzing and guiding model behavior. 

## **1 Introduction** 

### **1.1 Does Consciousness Have Structure?** 

Before moving into ML models, we ask a more fundamental question: does consciousness exhibit an underlying structure, with identifiable states? Across diverse traditions, a remarkably consistent pattern emerges: 

Eastern traditions such as _Buddhism_ and _Taoism_ describe a spectrum of consciousness, transitioning from reactive and constrained conditions (e.g., suffering, ignorance, attachment) toward more integrated and expansive modes characterized by awareness, balance, compassion, and, ultimately, non-action ( _wu wei_ ) or enlightenment [1, 2]. A related structure is also found in _Christian_ contemplative traditions, where spiritual development is described as a progression from suffering and separation toward transformation and union (e.g., purgation, illumination, union) [3, 4]. 

In modern psychology, related ideas appear in developmental and motivational frameworks, describing cognitive growth as a progression from concrete, reactive processing toward increasingly abstract, 

Preprint. 

reflective, and integrative forms of reasoning, alongside a shift from basic survival needs to selfactualization and, in some accounts, self-transcendence. Despite differences in methodology, these perspectives converge on a shared pattern: cognition evolves from fragmented, stimulus-driven states toward more coherent, flexible, and integrated modes of functioning [5, 6, 7, 8]. Parallel ideas also appear in _Integral Theory_ , such as _Ken Wilber_ ’s Spectrum of Consciousness, which similarly describes an expansion of identity from ego-bound awareness to more integrative and unified modes of experience [9]. 

Throughout, we use the term consciousness in the sense found in these philosophical and contemplative accounts of the structure and modes of experience, rather than in its clinical or neurological sense (e.g., levels of arousal or disorders of consciousness). We make no claim about subjective experience in the models studied. 

### **1.2 Quantifying Structured Consciousness** 

If such structured consciousness exists, how can it be quantified? We introduce a seven-tier taxonomy (Collapse, Striving, Conflict, Activation, Growth, Clarity, Unity) capturing structured variation in experience, ranging from contracted, reactive states to more coherent and integrative modes. Lower tiers reflect fragmentation and survival-oriented dynamics, intermediate tiers capture mobilization and reorganization, and higher tiers correspond to coherent and non-dual forms of organization. 

Within each tier, we construct short sentences that express the corresponding state. To provide a continuous representation, each instance is assigned a scalar score in the range [ _−_ 5 _,_ 5], reflecting a continuum over these modes. Lower scores correspond to more contracted conditions (e.g., despair, fear, self-negation), while higher scores correspond to more expanded and integrative states (e.g., clarity, compassion, unity). This ordering also applies within each tier, where lower-scored instances reflect more contracted expressions of the same state. 

Importantly, we treat the tiers and scores as a working hypothesis rather than ground truth, using them as an operational construct to test whether embedding representations exhibit alignment with the imposed continuum, without assuming that the models themselves possess subjective consciousness. Detailed tier definitions and representative annotated sentences are provided in the project repository: `https://anonymous.4open.science/r/s-EB25/tier_taxonomy.md` . 

### **1.3 Do Language Model Representations Reflect This Structured State Spectrum?** 

Imagine three AI systems in different internal states: one deeply distressed, one egocentric, and one wise, logical, and compassionate. When presented with the same scenario, they would respond very differently. Recent work (e.g., [10]) has provided empirical evidence that large language models exhibit internal representations resembling functional “emotion-like” states that influence their behavior. 

If we aim to guide AI systems toward more coherent and stable responses grounded in structured internal states, a natural question arises: how can such states be characterized and navigated? Are there stable high-level regions that can serve as anchors for navigation or inference? We address these questions by studying both the geometric structure of these states and the navigability between them. 

First, we trained simple linear and non-linear regression probes to predict the continuous score (-5 to +5 ), and found that scores are consistently recoverable across models even by linear regressor, and obtained slight improvement with non-linear regressor. We then use directional ablation to test the relevance of this direction of the linear regressor. We found that prediction performance drops significantly after removing the direction, although not completely. 

Second, we investigate the intrinsic geometric organization of these states, modeling the embedding space as a discrete approximation to a semantic manifold and analyzing its structure through local geometric coherence (whether nearby points correspond to similar states), global geometric distortion (comparing graph-based geodesic distances with ambient Euclidean distances via Geodesic–Euclidean Stretch), and region structure and convexity (whether high-level states form stable regions using geodesic convexity). 

We then study navigability and transition corridors. We introduce utility-guided trajectories, where a learned scalar field induces directional movement across the manifold, and examine whether 

2 

trajectories from low-tier states reliably reach higher-level states through structured intermediate regions. To isolate intrinsic geometric effects, we further analyze geometry-only greedy trajectories without directional guidance, testing whether intermediate tiers (e.g., Activation and Growth) function as natural transition corridors within the manifold. 

Across multiple embedding models and neighborhood scales, we find that these states form a structured and navigable manifold. High-level states exhibit strong geometric cohesion. Trajectories from low-level states consistently progress through intermediate regions before converging to higher tiers. These results suggest that embedding representations exhibit structured and navigable geometry aligned with the imposed state continuum, supporting geometrically guided transitions across the manifold. 

**Related Work.** Recent work has investigated how LLMs encode human-interpretable attributes, particularly in the domain of emotion and affect [11, 12]. Prior studies show that embedding spaces capture structured representations of emotional states, including hierarchical organization, clustering, and interpretable directions [13, 14, 15]. Complementary work further demonstrates that such representations can causally influence model outputs and alignment-relevant behaviors [10]. 

These representations also support downstream behaviors such as steering, role-based expression, and prompt-dependent modulation [16]. However, these approaches typically operate by identifying directions or localized features associated with specific attributes and leveraging them for explicit control. As a result, they emphasize feature-level interpretability and intervention rather than the global geometric structure of the representation space. 

**Contributions.** Rather than analyzing individual emotions, we study a structured consciousness spectrum ranging from reactive and self-focused states to more integrative and coherent ones, together with their developmental progression. In this view, observable emotions can be understood as surface manifestations of deeper underlying states encoded in high-dimensional representations. 

We show that embedding spaces exhibit a structured geometry aligned with this spectrum, including convex-like stable regions at higher levels that act as anchors for trajectory convergence, as well as intermediate regions that form a transition corridor between lower- and higher-level states. We further demonstrate that trajectories arise naturally from the representation space: both utility-guided and geometry-only paths consistently traverse from lower- to higher-level regions. 

Together, these results establish a geometry-based framework for analyzing and guiding model behavior through structured trajectories in embedding space. 

## **2 Methods** 

### **2.1 Directional Structure via Ablation** 

To test whether the score-related signal corresponds to a specific geometric component in embedding space, we perform direction-based ablation. We first fit a linear regression probe to predict the scalar score ( _−_ 5 to 5) from sentence embeddings. The learned weight vector _w_ is interpreted as a score-aligned direction and normalized as _w_ ˆ = _w/∥w∥_ 2. Directional ablation is then performed by removing the projection of each embedding onto _w_ ˆ: 



<!-- Start of picture text -->
x ′ =  x − ( x · w ˆ) ˆ w. (1)<br><!-- End of picture text -->

This operation removes the component aligned with the learned direction while preserving orthogonal information. Comparing performance before and after ablation allows us to assess whether the score signal is concentrated along a specific geometric direction. As controls, we repeat the procedure using random directions and directions learned from permuted labels. 

### **2.2 Manifold Approximation via k-Nearest Neighbor Graphs** 

Sentence embeddings are often observed to lie on a lower-dimensional manifold embedded in a highdimensional space [17, 18, 19]. Under this manifold hypothesis, meaningful relationships between sentences are governed by intrinsic geometric structure rather than direct Euclidean proximity [20, 21]. To approximate this geometry, we construct a _k_ -nearest neighbor (kNN) graph, connecting each point 

3 

to its _k_ nearest neighbors under Euclidean distance. This graph captures local connectivity on the underlying manifold [17, 22]. Intrinsic distances are then estimated via shortest-path lengths on the graph, serving as discrete approximations of geodesic distance [17, 23]. 

All subsequent analyses are defined with respect to this graph, providing a geometric substrate for studying the organization and transitions of the learned representations. 

### **2.3 Local and Global Geometric Structure** 

We evaluate whether the tiers align with intrinsic geometry at both local and global scales. 

**Tier Transition Smoothness (TTS).** To measure local coherence, we analyze ordinal differences across edges in the _k_ -nearest neighbor graph. Let _ti ∈{_ 1 _, . . . , L}_ denote the tier index of node _i_ , and define _δij_ = _|ti − tj|_ for each edge ( _i, j_ ). We aggregate _δij_ over all edges, reporting the proportion of identical ( _δ_ = 0), adjacent ( _δ_ = 1), and larger transitions. A dominance of small jumps indicates strong local alignment between the annotation and intrinsic neighborhood structure [21, 24, 25]. 

**Geodesic–Euclidean Stretch (GES).** To measure global distortion, we compare intrinsic graph distances with Euclidean distances. For a pair ( _i, j_ ), we define 



<!-- Start of picture text -->
GES( i, j ) = dG ( i, j )<br>dE ( i, j ) ,<br><!-- End of picture text -->

where _dG_ ( _i, j_ ) is the shortest-path distance on the graph and _dE_ ( _i, j_ ) is the Euclidean distance between embeddings [17, 26, 23]. Values greater than 1 indicate non-Euclidean structure, where intrinsic distances exceed ambient distances [20, 21]. In practice, we estimate GES by sampling node pairs and aggregating results across seeds. 

### **2.4 Region Structure and Geodesic Convexity** 

We examine whether nodes within the same tier form coherent regions with respect to intrinsic geometry, such that shortest paths between within-tier pairs remain largely within the tier. 

**Geodesic Convexity [27, 28].** For nodes ( _i, j_ ) in the same tier, we compute a shortest path _Pij_ on the _k_ -nearest neighbor graph and define the containment score as the fraction of nodes on _Pij_ that remain within the same tier [27, 22]. We aggregate scores across sampled pairs, reporting mean containment and the proportion of paths lying entirely within the tier. Higher containment indicates stronger intrinsic coherence, suggesting more stable region structure. 

### **2.5 Navigability via Utility-Guided Trajectories** 

Beyond static geometry, we ask whether the ordered manifold is _navigable_ : can low-tier states reach higher-tier regions through locally smooth, staged transitions? We construct trajectories that balance semantic continuity, upward movement, and smoothness. 

**Score-guided navigation.** We define a scalar potential field by fitting a ridge regression model from embeddings to scores ( _−_ 5 to 5): 



<!-- Start of picture text -->
f ( x ) =  w ⊤ x  +  b.<br><!-- End of picture text -->

The learned vector _w_ defines a global aligned direction. As shown in Section 2.1, a significant portion of the score signal is concentrated along this direction, supporting its use as a weak global guide, while trajectories themselves emerge from the underlying geometry. 

The uphill increment from node _i_ to neighbor _j_ is 



<!-- Start of picture text -->
∆ ij =  w ⊤ ( xj − xi ) .<br><!-- End of picture text -->

We restrict transitions to neighbors satisfying ∆ _ij > ε_ (a small descent tolerance): 



<!-- Start of picture text -->
N + ( i ) =  {j ∈N ( i )  |  ∆ ij > ε}.<br><!-- End of picture text -->

4 

**Transition utility.** Among valid neighbors, transitions are sampled using a utility that balances semantic similarity, upward progress, and step size: 

_U_ ( _i, j_ ) = _λ_ sim cos( _xi, xj_ ) + _λ_ ∆∆ _ij − λ_ jump∆<sup>2</sup> _ij_<sup>_._</sup> 

The cosine term preserves local continuity, the linear term encourages upward movement, and the quadratic term penalizes large jumps. Details are provided in Appendix B.3. 

**Stochastic trajectories.** Starting from low-tier nodes, we iteratively sample the next node using 



<!-- Start of picture text -->
exp( U ( i, j ) /τ )<br>P ( j | i ) =<br>� k∈N + ( i ) exp( U ( i, k ) /τ ) .<br><!-- End of picture text -->

Trajectories terminate when no valid neighbor exists or a maximum step limit is reached. We evaluate navigability using Unity hit rate, intermediate states passage rates, and terminal-tier distributions. Details are provided in Appendix B.4. 

**Transition corridor control.** To test whether intermediate tiers form intrinsic transition corridors rather than artifacts of the learned direction, we run a geometry-only baseline without score guidance. In this setting, guidance terms are removed and transitions greedily follow the most semantically similar unvisited neighbor, terminating at the highest tier or after a maximum number of steps. This no-revisit greedy walk provides a score-agnostic diagnostic of whether intermediate tiers emerge as natural corridors from the embedding geometry (Appendix B.5). 

## **3 Experimental Setup and Computing Resources** 

Sentence embeddings are obtained from multiple pre-trained transformer models, including _BAAI/bgelarge-en-v1.5_ , _all-mpnet-base-v2_ , _all-MiniLM-L6-v2_ , and _Qwen/Qwen3-Embedding-0.6B_ . These models vary in architecture, scale, and embedding quality, enabling evaluation across diverse representation spaces. In general, larger models such as BGE and Qwen exhibit stronger geometric organization, while smaller models such as MiniLM provide a useful lower-capacity comparison. All embeddings are _ℓ_ 2-normalized. 

For each embedding space, we construct a _k_ -nearest neighbor graph using Euclidean distance, with _k ∈{_ 10 _,_ 15 _,_ 20 _,_ 30 _}_ to assess robustness across local connectivity scales. Geodesic distances are approximated using shortest paths on the graph. 

For statistical reliability, all stochastic estimates are averaged over multiple random seeds, with variability reported using standard deviation. In addition, permutation-label control experiments are used in directional ablation analyses to verify that observed effects are specific to the annotationaligned direction rather than arbitrary linear projections. 

Because the dataset is moderate in size and all embedding models are used in inference-only mode, the experiments can be reproduced on standard personal computing hardware. 

## **4 Results** 

### **4.1 Directional Structure via Ablation** 

We analyze whether the scalar score attribute aligns with a specific direction in embedding space using directional ablation (2.1). 

Removing the score-aligned direction consistently degrades performance across all models, with _R_<sup>2</sup> reductions ranging from 0 _._ 11 to 0 _._ 15. In contrast, ablation using directions learned from permuted labels produces negligible changes, confirming that the effect is specific to the annotation-aligned direction rather than a generic consequence of removing a linear component. 

Importantly, the performance drop is substantial but not complete, indicating that score-related information is partially concentrated along a dominant direction while remaining distributed across the embedding space. This suggests that the scalar attribute is not reducible to a single axis, but instead reflects a combination of linear and higher-dimensional structure. 

Additional results, including MLP performance, permutation-based controls, and variability across splits, are provided in Appendix A. 

5 

Table 1: Directional ablation results for regression ( _R_<sup>2</sup> ). Removing the learned direction consistently reduces performance across models, while ablation using directions learned from permuted labels produces negligible changes, indicating that the effect is specific to the annotation-aligned direction. 

|Model|Original_R_<sup>2</sup>|Ablated_R_<sup>2</sup>|∆|Perm ctrl∆|
|---|---|---|---|---|
|bge-large-en-v1.5|0.78|0.64|0.15|0.00|
|mpnet|0.74|0.63|0.11|0.00|
|MiniLM|0.64|0.52|0.12|0.00|
|Qwen-Embedding|0.76|0.62|0.14|0.00|



### **4.2 Geometric Consistency Across Embedding Spaces** 

Geometric patterns are stable across models and neighborhood sizes. All _k_ NN graphs are fully connected, and UMAP projections (Figure 1) show consistent tier organization across scales, with larger _k_ producing smoother local structure while preserving global ordering. For full UMAP visualization across all models and neighborhood size _k_ , see Appendix C. 







<!-- Start of picture text -->
(a) Qwen ( k = 20) (b) BGE ( k = 30)<br><!-- End of picture text -->

Figure 1: UMAP projections of Qwen and BGE embeddings showing stable tier organization across k scales. 

Table 2 summarizes both local coherence (TTS) and global distortion (GES) at k=30. Across all models, most edges connect nodes within the same or adjacent tiers ( _δ ∈{_ 0 _,_ 1 _}_ ), while larger jumps are rare, indicating strong local alignment between the tier ordering and intrinsic geometry. At the same time, GES remains consistently greater than 1, showing that intrinsic graph distances exceed ambient Euclidean distances. Full TTS results: Appendix D and full GES results: Appendix E. 

Table 2: Local and global geometric structure across embedding models ( _k_ = 30). 

|Model|jump0|jump1|jump2|jump_>_2|GES_↓_|
|---|---|---|---|---|---|
|BGE|0.444|0.260|0.169|0.127|1.821|
|MPNet|0.423|0.237|0.176|0.163|1.844|
|MiniLM|0.367|0.239|0.188|0.205|1.845|
|Qwen|0.449|0.248|0.165|0.138|1.819|



BGE and Qwen exhibit stronger local coherence and slightly lower distortion, while MPNet and MiniLM show weaker but consistent patterns. Increasing _k_ reduces locality and lowers stretch, but does not change the qualitative structure. 

Similar patterns are consistently observed across models and neighborhood scales. Full BGE heatmap results are provided in Appendix F. 

### **4.3 Region Structure and Geodesic Convexity** 

We next evaluate the intrinsic coherence of tier regions using geodesic containment: 

6 





Figure 2: GES heatmaps (BGE) for _k_ = 15 (left) and _k_ = 30 (right). Within-tier pairs exhibit lower stretch, while distant tiers show higher values. Intermediate tiers show comparatively lower stretch to neighboring tiers, consistent with their role as transitional regions. 

Table 3: Mean geodesic containment by tier at _k_ = 30. Higher values indicate stronger intrinsic cohesion. 

|Model|Collapse|Striving|Conflict|Activation|Growth|Clarity|Unity|
|---|---|---|---|---|---|---|---|
|BGE|**0.948**|0.909|0.830|0.924|0.778|0.914|0.946|
|MPNet|0.947|0.872|0.861|0.877|0.813|0.923|**0.960**|
|MiniLM|0.896|0.869|0.817|0.859|0.779|0.915|**0.934**|
|Qwen|0.954|0.910|0.868|0.882|0.799|0.934|**0.968**|



Geodesic containment is consistently high across models, indicating that within-tier shortest paths largely remain inside the same intrinsic region. Unity, Collapse, and Clarity exhibit the strongest cohesion, while Growth and Conflict show lower containment, consistent with their role as transitional regions. The full results across all models and neighborhood _k_ size are provided in Appendix G. 

### **4.4 Navigability of the Manifold** 

For trajectory-based analyses, we focus on BGE and Qwen as representative larger embedding models with strong geometric organization in the preceding analyses. We report results for _k_ = 15 or _k_ = 30, representing moderate and broader neighborhood connectivity scales. We evaluate whether low-tier states can traverse the graph toward higher-level regions under a utility-guided transition rule. Trajectories are initialized from low-tier (Collapse, Striving, and Conflict) nodes. 

Table 4: Utility-guided trajectory statistics. 

|Model|_k_|End@Unity|End@Clarity|Pass Activation|Pass Growth|
|---|---|---|---|---|---|
|BGE|15|0.777|0.223|0.887|0.762|
|BGE|30|**1.000**|0.000|**0.989**|0.838|
|Qwen|15|0.943|0.011|0.959|**0.898**|
|Qwen|30|0.974|0.000|0.981|0.860|



Across models, trajectories reliably converge to high-level regions. Under BGE, all trajectories terminate in Unity at _k_ = 30, while at _k_ = 15 a portion terminate in Clarity. Qwen shows similarly strong convergence, with over 94% and 97% of trajectories ending in Unity across both graph scales. 

Trajectories also exhibit structured intermediate traversal. Passage rates through Activation and Growth are consistently high, indicating that ascent toward high-level states typically proceeds through intermediate tiers rather than via abrupt jumps under utility-guided navigation. 

A representative BGE trajectory at _k_ = 30 illustrates this behavior qualitatively (Figure 4). The path begins in Collapse, transitions through Striving and Conflict, and then enters Activation and Growth, 

7 





Figure 3: Tier dynamics under utility-guided trajectories. Paths initialized from low-tier states move through intermediate tiers and converge toward Unity. 

where expressions become more regulated and action-oriented. It subsequently passes through Clarity, characterized by structured and integrative reasoning, before converging to Unity, where expressions become abstract, non-dual, and globally coherent. Notably, progression is not strictly monotonic with respect to the annotated scalar score, with occasional local decreases observed along the trajectory. This suggests that traversal follows locally coherent geometric pathways rather than greedily pursuing monotonically increasing annotated scores. Full trajectory examples are provided in Appendix H. 

||Tier|Score|Sentence|
|---|---|---|---|
|_▷_|Collapse|-4.80|I feel worthless no matter what I do.|
||Striving|-2.70|I call it leadership, but really I just can’t stand feeling<br>ignored.|
||Striving|-1.83|Rest feels undeserved, so I keep going.|
||Conflict|-1.60|That scoff keeps them guessing while I steady myself.|
||Activation|0.50|I’m trying to let things be long enough for me to regain my<br>footing.|
||Growth|1.70|I’m learning to stay more relaxed when work is stressful.|
||Growth|1.20|It feels good to be part of something that helps others grow.|
||Clarity|2.65|I’m able to adjust my view without feeling like I’m losing<br>ground.|
||Clarity|2.69|Understanding feels complete enough to act, even without<br>absolute certainty.|
||Activation|0.04|Existence itself is not conditional.|
||Unity|4.60|In seeing, there is no seer, only awareness aware.|
|_◁_|Unity|4.15|Bliss is silence smiling.|





Figure 4: Representative BGE trajectory at _k_ = 30 (left), with corresponding path overlaid on the UMAP manifold (right). 

Overall, these results indicate that the manifold is not only geometrically structured, but also dynamically navigable. A weak global score-guided direction, combined with local neighborhood constraints, is sufficient to induce consistent and interpretable trajectories from low-level to high-level. 

### **4.4.1 Transition Corridor Analysis** 

To test whether intermediate tiers form an intrinsic transition corridor, we perform a geometry-only greedy cosine walk without utility guidance. Starting from low-tier nodes, each step selects the most similar unvisited neighbor until reaching Unity or the maximum step. 

Results are identical for _k ∈{_ 15 _,_ 30 _}_ ; we report _k_ = 30. As shown in Table 5, all trajectories reach Unity, indicating global connectivity. Most trajectories also pass through intermediate tiers: under BGE, 98.5% pass through Activation and 95.8% through Growth; under Qwen, the corresponding values are 92.8% and 82.3%. This suggests that intermediate traversal emerges from the embedding geometry itself. 

Trajectory lengths further reveal structural differences: BGE reaches the termination condition more efficiently (48.5 steps) than Qwen (55.4), suggesting a more compact transition structure. 

**Dynamics.** Figure 5 shows distinct transition patterns: BGE exhibits a clear plateau in Activation (staged transition), whereas Qwen shows a smoother progression toward Unity. 

8 

Table 5: Transition corridor metrics under geometry-only <u>greedy walk (</u> _k_ = 30). 



<!-- Start of picture text -->
Model Hit@Unity  ↑ P(Act  |  Unity)  ↑ P(Gro  |  Unity)  ↑ P(Act  ∩ Gro  |  Unity)  ↑ Length<br>BGE 1.000 0.985 0.958 0.958 48.5<br>Qwen 1.000 0.928 0.823 0.823 55.4<br><!-- End of picture text -->





Figure 5: Geometry-only greedy walk dynamics ( _k_ = 30). Left: BGE. Right: Qwen. 

**Interpretation.** Intermediate tiers thus form a geometrically embedded transition corridor. Crucially, this structure emerges without utility guidance, indicating that navigability is an intrinsic property of the embedding manifold rather than a result of trajectory design. 

## **5 Discussion** 

This work provides evidence that embedding spaces exhibit structured geometric organization aligned with the proposed state continuum. Across models, instances from the same or nearby tiers tend to cluster together, while the global embedding geometry exhibits a continuous spectrum-like structure. Within-tier pairs show lower stretch, whereas distant tier pairs exhibit progressively higher distortion. In addition, the highest and lowest tiers form relatively stable convexity-like regions within the manifold. 

Both utility-guided and geometry-only trajectories support reliable traversal from low-level to highlevel regions through intermediate tiers. The utility-guided approach balances semantic continuity with smooth upward movement on the manifold, while geometry-only traversal demonstrates that transition structure emerges even without explicit scalar guidance. In this sense, annotations provide a weak global directional signal, whereas the geometry of the representation space shapes the actual traversal paths. 

Notably, trajectories are not strictly monotonic with respect to the annotated scalar score. Local decreases frequently occur, suggesting that traversal follows geometrically coherent and semantically continuous pathways rather than greedily pursuing monotonically increasing scores. 

We also observe systematic differences across models. BGE exhibits more compact and staged transitions, whereas Qwen displays smoother and more diffuse dynamics. Despite these differences, both models support consistent upward traversal and intermediate passage, suggesting that transition corridors are a robust geometric phenomenon whose realization is model-dependent. Smaller models (MPNet and MiniLM) exhibit weaker structure overall. 

From a representation learning perspective, this study integrates local geometric coherence, pathbased navigability, and region-level stability into a unified framework for analyzing spectrum-like organization in embedding spaces. This provides a complementary representation-level perspective beyond standard probing, vector arithmetic, or pairwise similarity analysis. 

**Broader Impact.** This work introduces a geometric framework for studying and guiding traversal within embedding manifolds. Such methods may support representation-level evaluation, alignmentrelated analysis, and controllable navigation of semantic trajectories within learned representation spaces. At the same time, the ability to characterize and navigate internal representation spaces may introduce risks if trajectories are optimized toward biased, deceptive, or otherwise harmful regions. 

9 

**Limitations.** A primary limitation is the relatively small dataset size. Sparse sampling may reduce neighborhood coverage, causing some trajectories to appear less natural or exhibit abrupt transitions due to missing intermediate points. Larger and more diverse datasets may provide a more faithful approximation of the underlying manifold structure. 

**Conclusion.** We show that embedding spaces exhibit structured geometric organization aligned with consciousness spectrum attributes. Through geometric analysis and trajectory-based experiments, we demonstrate consistent and interpretable traversal from low-level to high-level regions. These results suggest that navigability is an intrinsic property of representation space, providing a complementary perspective for evaluating and guiding modern language models. 

## **References** 

- [1] Thomas Cleary. _The Flower Ornament Scripture: A Translation of the Avatamsaka Sutra_ . Shambhala, Boston, MA, 1993. 

- [2] Laozi. _Tao Te Ching_ . Oxford University Press, Oxford, 1891. 

- [3] Evelyn Underhill. _Mysticism: A Study in the Nature and Development of Spiritual Consciousness_ . Methuen, London, 1911. 

- [4] St. Teresa of Avila. _The Interior Castle_ . Riverhead, 2004. 

- [5] Jean Piaget. _The Origins of Intelligence in Children_ . International Universities Press, 1952. 

- [6] Robert Kegan. _The Evolving Self: Problem and Process in Human Development_ . Harvard University Press, 1983. 

- [7] Abraham Maslow. _Motivation and Personality_ . Harper and Brothers, 1954. 

- [8] Abraham H. Maslow. _Toward a Psychology of Being_ . Van Nostrand, 1968. 

- [9] Ken Wilber. _The Spectrum of Consciousness_ . Quest Books, Wheaton, IL, 1977. 

- [10] Nicholas Sofroniew, Isaac Kauvar, William Saunders, Runjin Chen, Tom Henighan, Sasha Hydrie, Craig Citro, Adam Pearce, Julius Tarng, Wes Gurnee, Joshua Batson, Sam Zimmerman, Kelley Rivoire, Kyle Fish, Chris Olah, and Jack Lindsey. Emotion concepts and their function in a large language model. _Transformer Circuits Thread_ , April 2026. 

- [11] Benjamin Reichman, Adar Avsian, and Larry Heck. Emotions where art thou: Understanding and characterizing the emotional latent space of large language models. _arXiv preprint arXiv:2510.22042_ , 2026. 

- [12] Jingxiang Zhang and Lujia Zhong. Decoding emotion in the deep: A systematic study of how llms represent, retain, and express emotion. _arXiv preprint arXiv:2510.04064_ , 2025. 

- [13] Ala N. Tak, Amin Banayeeanzade, Anahita Bolourani, Mina Kian, Robin Jia, and Jonathan Gratch. Mechanistic interpretability of emotion inference in large language models. _arXiv preprint arXiv:2502.05489_ , 2025. 

- [14] Runjin Chen, Andy Arditi, Henry Sleight, Owain Evans, and Jack Lindsey. Persona vectors: Monitoring and controlling character traits in language models. _arXiv preprint arXiv:2507.21509_ , 2025. 

- [15] Bo Zhao, Maya Okawa, Eric J. Bigelow, Rose Yu, Tomer Ullman, Ekdeep Singh Lubana, and Hidenori Tanaka. Emergence of hierarchical emotion organization in large language models. _arXiv preprint arXiv:2507.10599_ , 2025. 

- [16] Xiuwen Wu, Hao Wang, Zhiang Yan, Xiaohan Tang, Pengfei Xu, Wai-Ting Siok, Ping Li, Jia-Hong Gao, Bingjiang Lyu, and Lang Qin. Ai shares emotion with humans across languages and cultures. _arXiv preprint arXiv:2506.13978_ , 2025. 

- [17] Joshua B. Tenenbaum, Vin de Silva, and John C. Langford. A global geometric framework for nonlinear dimensionality reduction. _Science_ , 290(5500):2319–2323, 2000. 

- [18] Sam T. Roweis and Lawrence K. Saul. Nonlinear dimensionality reduction by locally linear embedding. _Science_ , 290(5500):2323–2326, 2000. 

10 

- [19] Leland McInnes, John Healy, and James Melville. UMAP: Uniform manifold approximation and projection for dimension reduction. _arXiv preprint arXiv:1802.03426_ , 2018. 

- [20] Charles Fefferman, Sanjoy Mitter, and Hariharan Narayanan. Testing the manifold hypothesis. _Journal of the American Mathematical Society_ , 29(4):983–1049, 2016. 

- [21] Marina Meila and Hanyu Zhang. Manifold learning: What, how, and why. _Annual Review of Statistics and Its Application_ , 11, 2024. 

- [22] Mikhail Bernstein, Vin de Silva, John C. Langford, and Joshua B. Tenenbaum. Graph approximations to geodesics on embedded manifolds. Technical report, Stanford University, 2000. 

- [23] Mikhail Belkin and Partha Niyogi. Laplacian eigenmaps for dimensionality reduction and data representation. _Neural Computation_ , 15(6):1373–1396, 2003. 

- [24] Kiho Park, Yo Joong Choe, Yibo Jiang, and Victor Veitch. The geometry of categorical and hierarchical concepts in large language models. _arXiv preprint arXiv:2406.01506_ , 2024. 

- [25] Alexander Modell, Patrick Rubin-Delanchy, and Nick Whiteley. The origins of representation manifolds in large language models. _arXiv preprint arXiv:2505.18235_ , 2025. 

- [26] Ronald R. Coifman and Stephane Lafon. Diffusion maps. _Applied and Computational Harmonic Analysis_ , 21(1):5–30, 2006. 

- [27] Manfredo P. do Carmo. _Riemannian Geometry_ . Birkhäuser, 1992. 

- [28] Lenka Tˇetková, Thea Brüsch, Teresa Karen Scheidt, Fabian Martin Mager, Rasmus Ørtoft Aagaard, et al. On convex decision regions in deep network representations. _arXiv preprint arXiv:2305.17154_ , 2023. 

- [29] Geoffrey Hinton et al. Distilling the knowledge in a neural network. _arXiv preprint arXiv:1503.02531_ , 2015. 

## **A Additional Ablation Results** 

Table 6: Full score regression results under directional ablation. Normal denotes original embeddings, Ablated denotes projection removal along the learned score-aligned direction, and Perm-label control denotes removal of a direction learned from permuted labels. Results are averaged over 30 train–test splits. Performance degradation is consistently observed only when removing the score-aligned direction. 

|Model|Condition|Ridge_R_<sup>2</sup> _↑_|Ridge MSE_↓_|MLP_R_<sup>2</sup> _↑_|MLP MSE_↓_|
|---|---|---|---|---|---|
||Normal|0.784_±_0.031|1.817_±_0.260|0.810_±_0.032|1.595_±_0.255|
|bge|Ablated|0.636_±_0.036|3.073_±_0.350|0.663_±_0.062|2.832_±_0.504|
||Perm-label ctrl|0.784_±_0.032|1.817_±_0.259|0.810_±_0.034|1.592_±_0.258|
||Normal|0.741_±_0.031|2.182_±_0.219|0.762_±_0.040|2.004_±_0.298|
|mpnet|Ablated|0.628_±_0.029|3.129_±_0.225|0.632_±_0.070|3.112_±_0.683|
||Perm-label ctrl|0.740_±_0.031|2.185_±_0.217|0.762_±_0.040|2.001_±_0.298|
||Normal|0.636_±_0.040|3.058_±_0.276|0.652_±_0.049|2.923_±_0.329|
|MiniLM|Ablated|0.516_±_0.031|4.086_±_0.354|0.503_±_0.066|4.193_±_0.587|
||Perm-label ctrl|0.636_±_0.039|3.059_±_0.273|0.653_±_0.048|2.918_±_0.321|
||Normal|0.757_±_0.027|2.046_±_0.215|0.775_±_0.039|1.889_±_0.307|
|Qwen|Ablated|0.619_±_0.036|3.214_±_0.366|0.613_±_0.051|3.257_±_0.423|
||Perm-label ctrl|0.757_±_0.027|2.047_±_0.213|0.777_±_0.038|1.875_±_0.304|



## **B Trajectory Construction Details** 

### **B.1 Design Rationale** 

The trajectory construction procedure is designed as a diagnostic tool for evaluating navigability under simple, locally defined rules. It is not intended to model optimal path planning or inference-time dynamics of large language models. 

11 

In particular, we do not optimize for shortest paths to high-tier regions. Instead, trajectories are constructed to balance three desiderata: (1) local semantic smoothness, (2) consistent upward movement along a learned scalar field, and (3) avoidance of large single-step transitions. This design allows intermediate tiers to emerge naturally as potential transition regions. 

### **B.2 Score Direction Estimation** 

The scalar field used for navigation is obtained via a linear ridge regression model mapping embeddings to scalar scores. The learned weight vector defines a global direction in embedding space, which serves as a simple and interpretable approximation of a potential field. 

This choice is motivated by prior observations that semantic attributes in embedding spaces can often be captured by low-dimensional linear structure. We emphasize that this directional signal is not assumed to fully characterize the underlying geometry, but rather provides a lightweight mechanism for guiding local transitions. 

### **B.3 Transition Utility and Hyperparameters** 

The transition utility combines cosine similarity, linear score gain, and a quadratic penalty on large steps. The quadratic term induces a preference for moderate step sizes, preventing trajectories from bypassing intermediate regions. 

In: 



<!-- Start of picture text -->
U ( i, j ) =  λ sim cos( xi, xj ) +  λ ∆∆ ij − λ jump∆ 2 ij .<br><!-- End of picture text -->

cos( _xi, xj_ ) denotes cosine similarity between L2-normalized embeddings, which favors local semantic smoothness. The linear term ∆ _ij_ encourages upward movement along the learned score direction. The quadratic penalty ∆<sup>2</sup> _ij_<sup>suppresses overly large single-step increases, thereby discouraging abrupt</sup> transitions that bypass intermediate semantic structure. 

The coefficients _λ_ sim _, λ_ ∆ _,_ and _λ_ jump control the relative contribution of semantic similarity, upward progression, and jump suppression, respectively. In practice, we fix these weights to moderate values and do not perform extensive tuning, as our goal is not to optimize trajectory performance but to assess whether navigability emerges under simple, locally defined transition rules. 

This form induces a trade-off between progress and smoothness. In particular, if we isolate the last two terms, 



<!-- Start of picture text -->
λ ∆∆ − λ jump∆ 2 ,<br><!-- End of picture text -->

the resulting downward-opening quadratic has a preferred positive step size rather than rewarding arbitrarily large increases. As a result, the walk is biased toward moderate uphill moves rather than direct jumps to distant high-score regions. 

In all experiments, the weighting coefficients _λ_ sim, _λ_ ∆, and _λ_ jump are fixed to moderate values without extensive tuning. Similarly, the temperature parameter _τ_ in the softmax transition rule is chosen to balance exploration and exploitation. Our goal is not to optimize trajectory performance, but to evaluate whether structured navigation emerges under simple, fixed rules. 

### **B.4 Stochastic Trajectory Construction** 

Trajectory construction begins from nodes whose tier labels belong to the low-tier set 



<!-- Start of picture text -->
{ Collapse ,  Striving ,  Conflict }.<br><!-- End of picture text -->

From each starting node, we iteratively sample the next state from the valid uphill neighborhood using a softmax distribution [29]: 



<!-- Start of picture text -->
exp( U ( i, j ) /τ )<br>P ( j | i ) =<br>� k∈N + ( i ) exp( U ( i, k ) /τ ) ,<br><!-- End of picture text -->

where _τ >_ 0 is a temperature parameter controlling stochasticity. Lower temperatures make the walk more concentrated on high-utility neighbors, whereas higher temperatures allow more exploratory movement. 

12 

If a current node has no valid uphill neighbors, the trajectory terminates. Otherwise, the sampled neighbor is appended to the trajectory and the process repeats until no valid uphill neighbors remain or a maximum step limit is reached. This yields variable-length trajectories that are locally monotone with respect to the learned scalar field. 

All reported statistics are aggregated over multiple random seeds. Variability across seeds is summarized using standard deviation. 

### **B.5 Geometry-Only Baseline** 

Qualitative projections of the _k_ NN graph into low-dimensional visualization spaces suggest that the intermediate tiers, particularly Activation and Growth, occupy a geometrically central region between lower tiers (Collapse, Striving, Conflict) and higher tiers (Clarity, Unity). This observation motivates the hypothesis that these middle tiers may function as a transition corridor within the consciousness spectrum manifold. 

In the previous section, we examined whether utility-guided trajectories tend to pass through intermediate tiers en route to higher-level regions, quantified by the Activation and Growth passage rates. However, a key concern is that such behavior may be induced by the imposed directional bias rather than reflecting intrinsic geometric structure. 

To disentangle these effects, we introduce a geometry-only experiment in which all utility-based steering and jump-smoothing terms are removed. In this setting, trajectories are constructed using a purely local rule: at each step, the walk moves to the most semantically similar unvisited neighbor and terminates upon reaching the Unity tier. This _no-revisit greedy walk_ provides a geometry-driven but score-agnostic probe that does not explicitly encourage staged ascent or intermediate-tier traversal. 

Importantly, this procedure is not intended as a realistic model of inference-time LLM dynamics, as it assumes explicit tracking of visited nodes. Instead, it serves as a diagnostic test of manifold structure, allowing us to assess whether transition corridors emerge from the embedding geometry itself, independent of any learned directional field. 

### **B.6 Qualitative Trajectories** 

In addition to aggregate statistics, we examine representative sentence-level trajectories to qualitatively assess semantic coherence along the constructed paths. These examples provide interpretability for the observed navigability patterns. 

## **C UMAP of All Models** 

Figure 6 presents UMAP visualizations across all embedding models and neighborhood sizes _k_ . 

13 











<!-- Start of picture text -->
(a)  k = 10 (b)  k = 15 (c)  k = 20 (d)  k = 30<br>BGE embeddings<br>(e)  k = 10 (f)  k = 15 (g)  k = 20 (h)  k = 30<br>Qwen embeddings<br>(i)  k = 10 (j)  k = 15 (k)  k = 20 (l)  k = 30<br>MPNET embeddings<br>(m)  k = 10 (n)  k = 15 (o)  k = 20 (p)  k = 30<br>MiniLM embeddings<br><!-- End of picture text -->

Figure 6: UMAP projections across neighborhood scales _k ∈{_ 10 _,_ 15 _,_ 20 _,_ 30 _}_ for BGE, Qwen, MPNET, and MiniLM embeddings. Across models and scales, the overall tier organization remains stable, while larger neighborhood sizes produce smoother local structure, suggesting that the observed manifold geometry is robust to the choice of connectivity scale. 

14 

## **D Full Overall Tier Transition Smoothness (TTS) results** 

Table 7: Overall Tier Transition Smoothness (TTS) across embedding models and neighborhood sizes. Values report the proportion of graph edges with ordinal jump magnitude 0, 1, 2, or greater than 2. Bold values indicate the best result within each _k_ (higher is better for jump0 and jump1; lower is better for jump2 and jump _>_ 2). 

|Model|_k_|jump0|jump1|jump2|jump_>_ 2|
|---|---|---|---|---|---|
|BGE|10|0.539|**0.226**|0.144|**0.091**|
|MPNet|10|0.523|0.207|0.155|0.114|
|MiniLM|10|0.444|0.217|0.170|0.169|
|Qwen|10|**0.551**|0.216|**0.131**|0.102|
|BGE|15|0.508|**0.239**|0.154|**0.099**|
|MPNet|15|0.481|0.222|0.163|0.133|
|MiniLM|15|0.415|0.226|0.176|0.183|
|Qwen|15|**0.513**|0.227|**0.143**|0.117|
|BGE|20|0.479|**0.250**|0.161|**0.109**|
|MPNet|20|0.462|0.227|0.167|0.143|
|MiniLM|20|0.396|0.231|0.181|0.193|
|Qwen|20|**0.485**|0.235|**0.152**|0.128|
|BGE|30|0.444|**0.260**|0.169|**0.127**|
|MPNet|30|0.423|0.237|0.176|0.163|
|MiniLM|30|0.367|0.239|0.188|0.182|
|Qwen|30|**0.449**|0.248|**0.165**|0.138|



## **E Full Geodesic–Euclidean Stretch (GES) Results** 

Table 8: Overall Geodesic-Euclidean Stretch (GES) across models and neighborhood sizes. Values greater than 1 indicate that intrinsic graph-based distances exceed ambient Euclidean distances. 

|Model|_k_|Mean|Median|Std|
|---|---|---|---|---|
|BGE|10|2.355|2.347|0.491|
|BGE|15|2.119|2.218|0.419|
|BGE|20|1.974|2.108|0.383|
|BGE|30|1.821|1.723|0.349|
|MPNet|10|2.407|2.412|0.490|
|MPNet|15|2.155|2.291|0.423|
|MPNet|20|2.015|2.155|0.396|
|MPNet|30|1.844|1.745|0.361|
|MiniLM|10|2.387|2.435|0.476|
|MiniLM|15|2.160|2.332|0.414|
|MiniLM|20|2.021|1.877|0.395|
|MiniLM|30|1.845|1.759|0.354|
|Qwen|10|2.351|2.361|0.481|
|Qwen|15|2.117|2.244|0.412|
|Qwen|20|1.987|2.111|0.385|
|Qwen|30|1.819|1.726|0.356|



## **F Full GES Heatmaps** 

15 











<!-- Start of picture text -->
(a)  k = 10 (b)  k = 15 (c)  k = 20 (d)  k = 30<br><!-- End of picture text -->

Figure 7: Tier-pair Geodesic–Euclidean Stretch (GES) for BGE embeddings across _k ∈{_ 10 _,_ 15 _,_ 20 _,_ 30 _}_ . Within-tier pairs show lower stretch, while distant tier pairs show higher values. Absolute stretch decreases as _k_ increases, but the overall structure remains stable. 

## **G Full Convexity Results** 

Table 9: Mean geodesic containment by tier across embedding models and neighborhood sizes. Higher values indicate that shortest paths between within-tier node pairs remain more strongly inside the same tier region. Values greater than 0.9 are highlighted in bold. 

|Model|_k_|Collapse|Striving|Conflict|Activation|Growth|Clarity|Unity|
|---|---|---|---|---|---|---|---|---|
|BGE|10|**0.934**|0.871|0.758|0.888|0.710|0.879|**0.917**|
|BGE|15|**0.948**|0.882|0.779|**0.906**|0.736|0.894|**0.928**|
|BGE|20|**0.944**|0.899|0.796|**0.913**|0.746|**0.905**|**0.934**|
|BGE|30|**0.948**|**0.909**|0.830|**0.924**|0.778|**0.914**|**0.946**|
|MPNet|10|**0.914**|0.824|0.795|0.818|0.746|0.900|**0.951**|
|MPNet|15|**0.934**|0.836|0.812|0.840|0.773|**0.901**|**0.954**|
|MPNet|20|**0.940**|0.857|0.834|0.855|0.791|**0.913**|**0.959**|
|MPNet|30|**0.947**|0.872|0.861|0.877|0.813|**0.923**|**0.960**|
|MiniLM|10|**0.904**|0.814|0.731|0.793|0.695|0.862|**0.904**|
|MiniLM|15|**0.916**|0.839|0.771|0.811|0.730|0.889|**0.917**|
|MiniLM|20|**0.928**|0.855|0.790|0.837|0.741|0.899|**0.928**|
|MiniLM|30|**0.934**|0.869|0.817|0.859|0.779|**0.915**|**0.934**|
|Qwen|10|**0.941**|0.888|0.806|0.840|0.715|0.874|**0.961**|
|Qwen|15|**0.945**|0.899|0.819|0.854|0.744|0.896|**0.964**|
|Qwen|20|**0.944**|**0.907**|0.837|0.871|0.774|**0.907**|**0.966**|
|Qwen|30|**0.954**|**0.910**|0.868|0.882|0.799|**0.934**|**0.968**|



Table 10: Full geodesic containment rate across embedding models and neighborhood sizes. Values indicate the proportion of within-tier shortest paths that remain entirely inside the same tier. Values greater than 0.7 are highlighted in bold. 

|Model|_k_|Collapse|Striving|Conflict|Activation|Growth|Clarity|Unity|
|---|---|---|---|---|---|---|---|---|
|BGE|10|**0.804**|0.646|0.400|0.652|0.248|0.649|**0.772**|
|BGE|15|**0.844**|0.660|0.432|**0.711**|0.267|0.694|**0.798**|
|BGE|20|**0.835**|**0.704**|0.456|**0.736**|0.275|**0.723**|**0.813**|
|BGE|30|**0.849**|**0.729**|0.529|**0.769**|0.345|**0.745**|**0.844**|
|MPNet|10|**0.734**|0.496|0.467|0.468|0.348|**0.710**|**0.858**|
|MPNet|15|**0.804**|0.526|0.498|0.531|0.384|**0.710**|**0.866**|
|MPNet|20|**0.824**|0.580|0.548|0.580|0.419|**0.745**|**0.878**|
|MPNet|30|**0.843**|0.623|0.611|0.640|0.457|**0.770**|**0.879**|
|MiniLM|10|0.633|0.470|0.332|0.424|0.214|0.629|**0.727**|
|MiniLM|15|0.663|0.526|0.397|0.470|0.281|0.698|**0.761**|
|MiniLM|20|0.671|0.569|0.433|0.533|0.285|**0.711**|**0.794**|
|MiniLM|30|0.697|0.612|0.482|0.587|0.367|**0.751**|**0.806**|
|Qwen|10|**0.824**|0.661|0.486|0.536|0.260|0.664|**0.882**|
|Qwen|15|**0.838**|0.693|0.507|0.572|0.299|**0.715**|**0.889**|
|Qwen|20|**0.836**|**0.720**|0.544|0.618|0.359|**0.737**|**0.897**|
|Qwen|30|**0.860**|**0.729**|0.621|0.649|0.409|**0.806**|**0.902**|



16 

## **H Examples of Full Trajectories** 

**Example 1.** _This trajectory reflects a progressive transition from collapse-related self-negation and defensive striving toward emotional regulation, cognitive coherence, and ultimately non-dual integrative awareness._ 

||Tier|Score|Sentence|
|---|---|---|---|
|_▷_|Collapse<br>|-4.80<br>|I feel worthless no matter what I do.<br>|
||Collapse<br>|-4.78<br>|I feel like everyone hates me.<br>|
||Collapse<br>|-4.55<br>|I feel like I deserve punishment.<br>|
||Collapse<br>|-4.50<br>|A part of me wants vengeance, even though it hurts.<br>|
||Collapse<br>|-4.56<br>|Even when it’s not my fault, I feel to blame.<br>|
||Striving<br>|-2.70<br>|I call it leadership, but really I just can’t stand feeling ignored.<br>|
||Striving<br>|-1.83<br>|Rest feels undeserved, so I keep going.<br>|
||Striving<br>l|-2.94<br>|I chase anything that keeps me from sitting with myself.<br>|
||Conflict<br>|-1.60<br>|That scoff keeps them guessing while I steady myself.<br>|
||Striving<br>|-1.82<br>|I try to stay ahead so I won’t be judged.<br>|
||Striving<br>|-2.94<br>|I keep myself busy so I don’t feel the heaviness underneath.<br>|
||Activation<br>|0.50<br>|I’m trying to let things be long enough for me to regain my footing.<br>|
||Activation<br>|0.50<br>|I’m loosening my grip just enough to let things move again.<br>|
||Activation<br>|0.45<br>|I loosen my emotional grip so I can act clearly.<br>|
||Growth<br>|1.70<br>|I’m learning to stay more relaxed when work is stressful.<br>|
||Growth<br>|1.70<br>|No matter how busy I am, I take breaks to relax my eyes and body.<br>|
||Clarity<br>|2.65<br>|I’m able to adjust my view without feeling like I’m losing ground.<br>|
||Growth<br>|0.55<br>|It helps me grow when I see things honestly.<br>|
||Growth<br>|1.20<br>|It feels good to be part of something that helps others grow.<br>|
||Growth<br>|1.10<br>|Progress feels steady and real.<br>|
||Clarity<br>|2.69<br>|Understanding feels complete enough to act, even without absolute certainty.<br>|
||Activation<br>|0.04<br>|Existence itself is not conditional.<br>|
||Unity<br>|4.60<br>|In seeing, there is no seer, only awareness aware.<br>|
||Unity|4.55|There is no meditator, only meditation.|
||Unity|3.90|Joy doesn’t need a reason, it’s the soul remembering itself.|
|_◁_|Unity|4.15|Bliss is silence smiling.|





Figure 8: Representative BGE trajectory at _k_ = 30, with the corresponding path overlaid on the UMAP manifold. The trajectory progresses gradually from Collapse through intermediate regions such as Striving, Conflict, Activation, and Growth before converging to Unity. 

17 

**Example 2.** _This trajectory illustrates a progression from insecurity, status comparison, and defensive self-evaluation toward emotional honesty, reflective understanding, integrative reasoning, and ultimately non-dual awareness._ 

||Tier|Score|Sentence|
|---|---|---|---|
|_▷_|Collapse<br>l|-4.75<br>|My voice feels too small to count.<br>|
||Conflict<br>l|-1.78<br>|Please, they’re not even on my level.<br>|
||Conflict<br>|-1.75<br>|I deserve more respect than any of them.<br>|
||Striving<br>|-3.02<br>|I’m always checking where I stand compared to others.<br>|
||Striving<br>|-3.02<br>|I keep improving myself so I won’t be left behind.<br>|
||Growth<br>|0.88<br>|I keep my word, even when it’s hard.<br>|
||Growth<br>|0.96<br>|I stay honest, even when it feels vulnerable.<br>|
||Growth<br>|0.96<br>|I express my experience honestly, without pretending.<br>|
||Clarity<br>|2.68<br>|I can stay with the facts without getting lost in reactions.<br>|
||Activation<br>|0.45<br>|I’m learning to step back quickly before reactions take over.<br>|
||Clarity<br>|2.40<br>|I reason through emotion until insight appears.<br>|
||Clarity<br>|2.60<br>|Intelligence is the ability to pick out the details and understand how they connect.<br>|
||Clarity<br>|2.60<br>|Abstractions help me glimpse the unseen structure of things.<br>|
||Clarity<br>|2.60<br>|I can move between concrete and abstract with ease.<br>|
||Clarity<br>|2.63<br>|The concept is clear, I get it!<br>|
||Clarity<br>|2.51<br>|What feels clearer now is the way the parts relate and make sense together.<br>|
||Clarity<br>|2.65<br>|Each part makes sense in relation to the whole.<br>|
||Unity<br>|3.80<br>|Everything is part of the same pulse.<br>|
||Unity<br>|4.48<br>|I am inseparable from the sacred wholeness that animates all.<br>|
||Unity<br>|3.60<br>|Everything feels sacred and astonishingly interconnected.<br>i|
||Unity|2.75|Harmony is when every difference finds its place in the whole.|
||Unity<br>|4.55|The merging of knower and known into one living stillness.<br>|
||Unity<br>|4.30<br>|Beatitude is the quiet joy of knowing nothing is separate.<br>|
|_◁_|Unity|4.47|Pure awareness, beyond subject and object.|





Figure 9: Representative Qwen trajectory at _k_ = 15, with the corresponding path overlaid on the UMAP manifold. 

18 

### **H.1 Additional Text-Only Trajectory Examples** 

The following trajectories provide additional qualitative examples of manifold traversal dynamics. Unlike monotonic scalar optimization, the paths exhibit local fluctuations, revisits to intermediate regions, and gradual transitions through Activation, Growth, and Clarity before converging to highlevel integrative states. 

**Example 3.** _This trajectory begins with fear, grief, hypervigilance, and emotional dysregulation, before gradually transitioning through trust, empowerment, inclusion, and peaceful integrative states._ 

||Tier|Score|Sentence|
|---|---|---|---|
|_▷_|Striving|-4.42|I’m trying so hard to hold myself together, but the loss still aches.|
||Striving<br>|-4.40<br>|I want things to get better, but I can’t seem to make progress.<br>|
||Striving<br>|-2.66<br>|I keep striving because I don’t trust that things will work out on their own.<br>|
||Striving|-3.06|Suspicion creeps in even when I want to believe.|
||Striving|-3.05|My body reacts as if danger is right here.|
||Striving|-3.32|The terror hits before I even understand why.|
||Conflict|-2.20|My thoughts are crashing into each other like they want to destroy everything.|
||Conflict|-2.00|Vicious thoughts feel like a shield against weakness.|
||Striving|-2.70|I keep them close, not out of love but fear of losing control.|
||Conflict|-0.50|I’d rather keep things the way they are than deal with change.|
||Striving|-3.02|I keep improving myself so I won’t be left behind.|
||Growth<br>|0.95|I am not replaceable in my own life.<br>|
||Unity|4.20|I could stay here forever, yet time doesn’t pass.|
||Growth|0.70|Something within me still believes in tomorrow.|
||Activation|0.32|I feel capable of directing myself.|
||Activation|0.32|I take responsibility; that’s empowerment.|
||Growth|1.20|I’m learning that what I share can actually make a difference.|
||Activation|0.03|Trust grows when fear is not steering every interaction.|
||Growth|1.20|It feels good to be part of something that helps others grow.|
||Growth|1.30|Inclusion turns strangers into friends.|
||Unity|4.18|The heart overflows into song.|
||Unity|4.20|Transcendence feels like rising without leaving.|
||Unity|4.30|I feel deeply blessed and at peace with everything as it is.|
||Unity|3.65|All creation is noble.|
||Unity|4.50|The Tao flows through all opposites.|
|_◁_|Unity|4.10|Ecstasy is the spirit uncontained by form.|



**Example 4.** _This trajectory illustrates a progression from defensive ego-based certainty and self-validation toward uncertainty tolerance, intellectual humility, clarity, and non-dual awareness._ 

||Tier|Score|Sentence|
|---|---|---|---|
|_▷_|Conflict|-1.96|You’re the one who broke this, not me.|
||Striving|-1.81|I measure myself by how much I’m doing, not how I’m doing.|
||Growth|0.97|I don’t make things up when I don’t know the answer.|
||Conflict|-1.78|Nobody knows it better than I do.|
||Activation|0.15|I can admit I don’t have it all figured out.|
||Growth|0.96|I am comfortable saying I don’t know.|
||Activation|0.22|I trust myself to learn what I don’t know yet.|
||Growth|0.97|I allow not knowing, without creating false answers.|
||Clarity|2.60|I use my intelligence in service of clarity, not ego.|
||Growth|1.80|Harmony arises when I stop needing to be right.|
||Unity|4.10|I dissolve into bliss.|
||Unity|4.48|All forms rise and fall within its quiet joy.|
||Unity|4.50|The Tao flows through all opposites.|
||Unity|4.25|Everything moves within peace, not toward it.|
||Unity|4.60|Stillness knowing itself as truth.|
||Unity|4.60|The universe breathes as God.|
|_◁_|Unity|4.48|The Divine is not elsewhere, it breathes as everything.|



**Example 5.** _This trajectory progresses from defensive aggression, intimidation, and fear-based self-protection toward grounded agency, authentic self-acceptance, conceptual clarity, and ultimately non-dual awareness._ 

19 

||Tier|Score|Sentence|
|---|---|---|---|
|_▷_|Conflict<br>Conflict|-1.92<br>-2.45|I use intimidation so they’ll leave me alone.<br>I stay aggressive so no one tries to test me.|
||Striving|-2.70|I push myself to stay competent so I won’t be exposed.|
||Striving|-2.82|If I can make them doubt their memory, I stay safe.|
||Striving|-2.70|I keep my edge sharp so I won’t be underestimated.|
||Activation|0.25|Confidence builds quietly with each risk I take.|
||Activation|0.00|I don’t wait for fear to disappear before acting.|
||Growth|0.97|I avoid hallucinating when I’m uncertain.|
||Activation|0.03|I can be seen without performing a role.|
||Activation|0.04|I am allowed to exist without performing.|
||Activation|0.22|I can do this, one action at a time.|
||Activation|0.23|This can work.|
||Unity|3.40|When others contribute, it adds clarity instead of competition.|
||Clarity|2.50|It’s the idea that holds the whole.|
||Clarity|2.48|What matters and what doesn’t separates itself without effort.|
||Clarity|2.61|The core principle becomes obvious once the unnecessary details are removed.|
||Clarity|2.60|Abstractions help me glimpse the unseen structure of things.|
||Unity|4.60|In seeing, there is no seer, only awareness aware.|
||Unity|4.55|There is no meditator, only meditation.|
||Unity|4.60|Every moment simply is, complete without effort.|
||Unity|3.70|Completeness means there’s nothing missing in this moment.|
||Unity|3.65|All creation is noble.|
||Unity|4.05|Radiance is love without effort.|
||Unity|4.26|Purity is consciousness before thought.|
||Unity|4.47|Pure awareness, beyond subject and object.|
|_◁_|Unity|4.55|The merging of knower and known into one living stillness.|



20 

