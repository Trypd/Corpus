# **From S3Q Theory to Implementation: Towards an Architecture for Machine Qualia** 

Tetiana Grinberg<sup>1</sup> , Katrina Schleisman<sup>2</sup> , Patryk Laurent<sup>3</sup> , Bogdan Udrea<sup>4</sup> , Minda Myers<sup>5</sup> , Brian Aufderheide<sup>6</sup> , Luis El Srouji<sup>7</sup> , Doyle Groves<sup>8</sup> , and Kevin Schmidt<sup>9</sup> 

**_Abstract_ — A key challenge in machine consciousness research is translating theoretical models into computationallevel implementations. In this paper, we address this challenge by proposing a five-layer implementation architecture for the S3Q (Simulated, Situated, Structurally Coherent) theory of consciousness [1]. Rather than introducing novel formalisms, the architecture composes published computational primitives into a single pipeline. S3Q identifies three jointly necessary conditions for qualia: (1) grounded sensorimotor** **_situatedness_ , (2) internal** **_simulation_ via a world model, and (3)** **_structural coherence_ between predictions and observations. No existing computational system implements all three simultaneously. We map each S3Q tenet to specific, compatible computational machinery and specify how these components interface within a single representation pipeline operating on continuous, differentiable, per-object slot vectors, together with a developmental bootstrap sequence and falsifiable predictions for the composed system that no subset of the architecture produces in isolation. The model suggests that a basic sense of “self” develops by linking actions to their outcomes, and that behavior falls into three patterns (hesitation, curiosity, or avoidance) depending on how unexpected an outcome is and whether it is experienced as positive or negative. Each prediction is individually falsifiable, providing the field with a testable framework to advance our understanding of machine consciousness.** 

## I. INTRODUCTION 

## _A. The Problem_ 

The S3Q (Simulated, Situated, Structurally Coherent) framework [1] identifies three conditions that must be jointly satisfied for machine consciousness: situatedness, simulation, and structural coherence. The theory specifies what these conditions mean at the functional level but does not specify how to implement them. The field has published components that address individual conditions in isolation: Slot Attention for object-centric parsing [2], [3], predictive coding for simulation [4], and precision-weighted prediction error for coherence monitoring. But no published system composes these into a single architecture satisfying all three S3Q tenets simultaneously, with defined interfaces between layers, a 

> 1Symbiokinetics Inc., tanya@symbiokinetics.com 

> 2Galois, Inc., katrina.schleisman@galois.com 

> 3Lighthill Technologies, Inc., patryk@lighthill.ai 

> 4VisSidus Technologies, Inc., bogdan.udrea@vissidus.com 

> 5Stanford University, minda@stanford.edu 

> 6Hampton University, brian.aufderheide@hamptonu.edu 

> 7UC Davis, lzelsrouji@ucdavis.edu 

> 8Indiana University, doygrove@iu.edu 

> 9Northwestern University, kevinschmidt2022@u.northwestern.edu 

> Code for toy implementations, along with additional material, will be made available at www.mind-guild.com. 

developmental bootstrap sequence, and falsifiable predictions that depend on the conjunction. 

## _B. The Claim_ 

We propose a five-layer architecture that implements the three S3Q tenets using published mathematical components. Each layer has a defined input/output interface, a specified training signal, and a developmental ordering. The contribution is not any individual component (all are published) but the composition: how they connect, what data flows between them, and what the conjunction predicts that no subset produces. The architecture specifies functional requirements, not a physical substrate; what matters is that the interfaces between layers are preserved. Multiple theoretical models frame consciousness as emergent: a global pattern arising from local interactions [5]. The architecture makes two predictions that distinguish it from standard world-model agents and from disentangled [6] representation learners: (a) the agent’s own body emerges as the slot with the highest mutual information with motor commands, and (b) the agent exhibits qualitatively distinct behavioral responses to model violations depending on valence (hesitance, curiosity, avoidance). Both are individually falsifiable. Consistent with the S3Q model, we define “qualia” in a strictly operational sense, a goal-situated, decomposable, structurally coherent representation, and provide initial testable claims about phenomenal consciousness. Whether an agent with these representational properties has subjective experience is a question for future work. 

## _C. The S3Q Framework_ 

The S3Q framework [1] identifies three tenets that must be satisfied for a system to exhibit machine consciousness: **Situated** : All aspects of the representation are defined by relationships and interactions that take place in a grounded and dynamic world. **Simulated** : The representation is an internally generated sensorimotor world model. **Structurally Coherent** : The representation captures enough information about the agent’s reality to facilitate grounding through environmental interaction. It represents a balance between overlearned rigid habits and flexible cognition. 

## _D. Definition of Qualia_ 

We define a quale as a processed feature that the agent’s goals have made relevant and that its internal world model can use directly. For example, a typical person admiring a landscape would not notice reflections on the surfaces of 

objects, but a photographer would, because their training makes such features relevant to their goals. Section II gives the architectural counterparts: slots (Layers 1 and 2) provide separability, precision modulation (Layer 5) provides goalsensitivity, and the forward model _T_ provides the reference relation. 

## II. ARCHITECTURAL OVERVIEW: FIVE FUNCTIONAL LAYERS 

We decompose the three S3Q tenets into five functional layers, each with specific mathematical requirements. The layers are ordered developmentally: earlier layers bootstrap later ones. 

- **Situated** _→_ L1: Object-centric perception & covariance detection; L2: Self/world factorization, forward model _T_ . _Core question:_ How does the agent parse the sensory stream into objects, characterize dynamics w.r.t. its own actions, and identify its own body? 

- **Simulated** _→_ L3: Pattern completion; L4: Action loop with suppression. _Core question:_ How does the agent “imagine” unobserved states and decide whether to execute or suppress motor output? 

- **Structurally Coherent** _→_ L5: Coherence regulation. _Core question:_ How does the agent detect when its internal model has gone wrong, and what does it do about it? 

A **slot** is a fixed-length vector **s**<sup>_i_</sup> _t_<sup>_∈_R</sup><sup>_d_representingasingle</sup> object’s features (position, shape, color, motion) as a single unit, maintained separately from all other objects throughout the pipeline. The superscript _i ∈{_ 1 _, . . . , K}_ indexes the slot and the subscript indexes time; every slot shares the common dimension _d_ . All five layers converge on a shared representation: continuous per-object slot vectors. Layer 1 produces the slots and characterizes each slot’s dynamics. Layer 2 uses those characterizations to label each slot as self or world and trains the single forward model _T_ that the entire system uses. Layers 3 through 5 operate on slots using _T_ . Representation learning in Layers 1 through 3 is unsupervised or self-supervised (the agent’s own motor stream provides conditioning signals, but no external reward or labels are required). Behavioral policy selection in Layer 5 additionally depends on a valence signal (Section V). Fig. 1 illustrates the full architecture. **Developmental bootstrap.** Layer 1 converges first in two stages. Stage 1: an objectcentric encoder (e.g., Slot Attention [2] or SAVi [3]) is trained to convergence on raw sensory input, producing stable per-slot trajectories. Stage 2: per-slot slow-feature analysis (SFA) and mutual information (MI) estimation run on the stabilized trajectories to identify action-contingent slots. Layer 2 (self/world labeling and forward model _T_ ) is trained once Layer 1’s MI estimates stabilize. Layer 4 begins action evaluation using _T_ as soon as it is available. Hopfield patterns accumulate during normal operation. Once the suppression gate of Layer 4 produces reliable motor modulation, the system switches to imagination mode. Layer 5 is passive until _T_ and the suppression gate produce stable predictions. 

III. TENET 1: SITUATED (LAYERS 1 AND 2) _A. Layer 1: Object-Centric Perception and Covariance Detection_ 

S3Q emphasizes _situatedness_ : cognition occurs on-the-fly by a dynamic agent in a dynamic world. The architecture addresses this by requiring two capabilities: (1) parsing the continuous sensory stream into discrete objects, and (2) characterizing each object’s dynamics relative to the agent’s own actions. **Object-centric encoding.** Layer 1 requires an encoder that decomposes sensory input into _K_ discrete slot vectors of common dimension _d_ via competitive attention: features assigned to one slot are unavailable to others, preventing any single slot from absorbing the entire scene. Each slot captures one object’s shape, color, position, and motion. For temporally extended input (e.g., a framebased video stream), the agent must maintain slot-to-object identity across frames without an external matching rule. Slot Attention [2] and SAVi [3] satisfy these requirements; more recent methods (e.g., VideoSAUR [7]) could serve as dropin replacements. The architecture requires the recurrent-slotbinding pattern, not any specific method. For multimodal input, each modality is encoded by its own head, and the resulting feature tokens are concatenated into a single input set for slot decomposition. **Periodicity bias and Slow Feature Analysis.** Stereotypic reflexive actions (saccades, headbobbing, limb cycling, rhythmic probing) are the cheapest way to generate sensory contrast. The architecture requires a mechanism to extract stable, slowly varying features from each slot’s trajectory, distinguishing real structure from noise. Slow Feature Analysis (SFA) [8] satisfies this; its incremental version (IncSFA [9]) handles non-stationary environments with biologically plausible update rules. Luciw et al. [10] combine IncSFA with curiosity-driven exploration, demonstrating autonomous development of multiple invariant representations. **Contrastive mutual information estimation** complements per-slot SFA by estimating _I_ ( _A_ ; **s**<sup>_i_</sup> ) between the agent’s actions and each slot’s feature vector, where _A_ denotes the action random variable and **u** _t_ (Section III-C) denotes its realization at time _t_ . MINE [11] and InfoNCE [12] both suffice for the ranking task (identifying which slots have highest MI with actions). Together, per-slot SFA and MI estimation identify slots whose trajectories are both stable (slow) and controllable (high MI with actions). These are the candidates for “self” in Layer 2. 

## _B. Layer 2: Self/World Factorization_ 

**Self/world labeling.** Slots with _I_ ( _A_ ; **s**<sup>_i_</sup> ) above a threshold _θI_ are attributed to self (typically a single slot: the agent’s own body); the remainder are attributed to world. The threshold is set relative to the MI distribution across slots rather than as an absolute value, since absolute MI scales with sensor resolution and action dimensionality. When more than one slot exceeds it, all are retained as self, which is the correct behavior for agents with articulated bodies parsed into multiple slots. We predict that the agent’s own body will emerge as the slot with highest MI with its motor commands. 



Fig. 1. Five-layer S3Q architecture. Layers are colored by tenet (blue: Situated, green: Simulated, pink: Structurally Coherent). Solid arrows show the action/data loop; dashed arrows show reuse of the forward model _T_ ; dotted arrows show coherence regulation (functionally attributed to Layer 5). 

This is a key empirical claim, not a guaranteed consequence of the architecture. Two caveats bound this claim. First, in environments where the body is the only action-contingent object, the prediction holds by construction rather than as a finding about the architecture. The discriminating test requires an environment containing a second action-contingent object, such as a continuously controlled tool or a mirror image of the agent. If the architecture labels the tool as self, that result is informative either way, and it separates a genuine self/world factorization from the trivial case where only one thing moves with the motors. Second, for agents whose body lies largely outside their own sensory field, such as a purely visual saccading agent, self-motion produces correlated flow across all slots rather than a single highMI slot. The architecture as specified assumes the body is parsed as an object in the sensory field. **Encapsulation.** Self/world factorization is only meaningful if slot contents stay separated, which two mechanisms downstream and upstream of Layer 2 jointly guarantee. Slot Attention (Layer 1) enforces encapsulation of features within object boundaries in the encoder. The per-slot dynamics model _T_ (Section IIIC) prevents feature smearing during forward simulation: each slot’s transitions depend only on that slot’s own state. These are complementary mechanisms. **Static composition (nouns).** An agent must learn to deconvolve stable features (e.g., shape, color) from features specific to a given exposure context (e.g., a cast shadow, a specular reflection). Which of these count as incidental is itself goal-dependent: the same specular reflection is discardable for an agent navigating a room and diagnostic for one estimating surface material (Section I-D). Features become qualia only once situated within the agent’s goal hierarchy. 

## _C. The Forward Model (T )_ 

**Factored dynamics model.** We propose a per-slot transition function 



<!-- Start of picture text -->
T : � s i t , u t, c i � �→ �∆ˆ s i t , ( σ t i +1 )2� , ˆ s i t +1 =  s t i +∆ˆ s t i, (1)<br><!-- End of picture text -->

where **s**<sup>_i_</sup> _t_<sup>isthecurrentstateofslot</sup><sup>_i_,</sup><sup>**u**</sup><sup>_t∈_R</sup><sup>_du_isthe</sup> “action” (motor command if _ℓ_<sup>_i_</sup> = self, inferred external cause if _ℓ_<sup>_i_</sup> = world), and _ℓ_<sup>_i_</sup> _∈{_ self _,_ world _}_ is the per-slot source label from Layer 2 with learned embedding **c**<sup>_i_</sup> _∈_ R<sup>_dc_</sup> . Predicted quantities carry the index of the timestep they describe, so ˆ **s**<sup>_i_</sup> _t_ +1<sup>and (</sup><sup>_σ_</sup> _t_<sup>_i_</sup> +1<sup>)2both refer to the prediction for</sup> time _t_ +1 formed at time _t_ . Source attribution is refined iteratively as the dynamics model improves, in an ExpectationMaximization (EM)-like alternation between source inference and dynamics learning. Consistent with the efferencecopy tradition [13], [14], the source can also be read off the residual of an unconditional forward model. Convergence of this procedure is a target for empirical validation. _T_ is selfsupervised: trained on ( **s**<sup>_i_</sup> _t_<sup>_,_</sup><sup>**u**</sup><sup>_t,_</sup><sup>**s**</sup><sup>_i_</sup> _t_ +1<sup>)triplesfromtheagent’s</sup> own motor stream. The functional form of _T_ is identical for self-caused and externally-caused transitions: a pushed object follows the same trajectory regardless of who initiated the push. The source label enters only through the small learned embedding **c**<sup>_i_</sup> , which modulates _T_ ’s output, allowing sufficient expressivity without duplicating the model. _T_ is introduced here because Layer 2 trains it, but _T_ is a single shared component rather than a layer: Layers 3 through 5 reuse it without retraining. **One forward model, varying input completeness.** _T_ is used across multiple layers with inputs of varying completeness. In perception, the input is the actual sensory observation. In imagination, the input is _T_ ’s own previous output plus whatever proprioceptive signal leaks through the suppression gate (Section IV-B). This 

forward-model-plus-controller pattern traces to Schmidhuber’s early work on differentiable world models [15] and Ha & Schmidhuber 2018 [16]. The specific contribution here is to make _T_ slot-structured, train it to output both the predicted next state and a per-state variance estimate, and connect it to a precision-weighted coherence monitor. The variance estimate matters because prediction uncertainty is not uniform: some states are inherently harder to predict (a ball near a table edge vs. resting on the floor), and the model must learn where its own predictions are reliable. The architecture requires _T_ to be a per-slot transition function that preserves slot identity and produces state deltas. C-SWM [17] (graph neural network with contrastive objective) is well-matched to short-horizon predictions. For long-horizon imagination rollouts, a SlotFormer-style [18] autoregressive Transformer over slot tokens is more appropriate. Either way _T_ is trained once and reused. **Precision estimation via heteroscedastic regression.** _T_ outputs two quantities per slot per timestep: a predicted next state (the mean) and a predicted variance ( _σt_<sup>_i_</sup> +1<sup>)2(theconfidence),trainedjointlyvianegative</sup> log-likelihood (NLL) [19]. Prediction error is defined per slot and aggregated across slots: 



<!-- Start of picture text -->
e i t = ��ˆ s ti − s t i ��2 , ϵ i t =  e t i/σ t i, ϵt = max i ϵ i t , (2)<br><!-- End of picture text -->

where _∥·∥_ 2 is the Euclidean norm, _ϵ_<sup>_i_</sup> _t_<sup>is the per-slot precision-</sup> weighted prediction error, and the aggregate _ϵt_ is the error of the worst-offending slot. Section V uses _ϵt_ to select a behavioral response. This mirrors Friston’s framework where precision is encoded by synaptic gain of prediction-error neurons [20], [21], and the brain optimizes predictions and their precision simultaneously [20], [22]. A known risk is variance overestimation; mitigations include the _β_ -NLL loss [23], whose weighting exponent is the only role of the glyph _β_ in this paper, and minimum-precision constraints. **Pattern completion via Modern Hopfield Networks.** Modern Hopfield Networks provide associative memory via energy minimization, with polynomial storage capacity in the dense formulation [24] and exponential capacity in the continuous formulation [25]. Ramsauer et al. [25] prove the modern Hopfield update rule is equivalent to transformer attention, making it architecturally compatible with Slot Attention. A single Hopfield network stores concatenated slot vectors as patterns, enabling cross-slot pattern completion. Its contribution scales with input incompleteness: full observations barely change under Hopfield dynamics, whereas sparse imagined representations change substantially, so imagination serves as a _seed_ to fill out missing information in the world model. For example, hearing barking and glimpsing a wagging tail behind a fence would be enough to complete the pattern and infer a dog. 

## IV. TENET 2: SIMULATED (LAYERS 3 AND 4) 

_A. Layer 3: Pattern Completion (Imagination from Sparse Seeds)_ 

S3Q posits that all experience is a form of simulation: what we experience is our world model, not the actual world. 

Layers 3 and 4 address top-down cognition, leveraging past experience to fill in gaps when novel but similar information is encountered. Given a partial or noisy representation (a sparse seed), the agent must complete it to a full representation consistent with learned structure. This serves three functions: (a) fast recognition in real time, (b) dreaming (body signals during sleep act as sparse seeds), (c) filling in the forward model’s output during imagination. **Dynamic composition (verbs).** Agents must learn “operators” (e.g., bouncing, falling, walking) that can be applied to any suitable object noun. A verb is a learned transition kernel Φ : R<sup>_d_</sup> _→_ R<sup>_d_</sup> ; a noun is a slot feature vector **z** _≡_ **s**<sup>_i_</sup> _t_<sup>;composition</sup> is Φ( **z** ), yielding the predicted next-state slot vector. **The Noun-Verb Composition Test.** The architecture predicts that an agent can simulate a novel configuration (e.g., a Blue Ball Bouncing) never seen before by applying a learned transition kernel to a slot in a novel combination. C-SWM [17] demonstrates combinatorial generalization to novel object configurations. The formal backbone is the Markov Decision Process (MDP) homomorphism framework [26]: when the contrastive loss reaches zero, the learned dynamics are an exact homomorphism of the original MDP, guaranteeing that transitions in latent space commute with transitions in observation space. 

## _B. Layer 4: Action Loop with Continuous Suppression_ 

Layer 4 implements motor suppression so that internal representations can be activated for simulation without automatically invoking motor responses, a capability needed for imagination and dreaming [27], [28]. In many brain systems, top-down feedback connections outnumber bottomup ones [29] and serve as cognitive control. The agent continuously (a) proposes candidate actions, (b) projects each through _T_ , (c) evaluates the projected outcome against current objectives, and (d) modulates motor output via a continuous suppression gate _gt ∈_ [0 _,_ 1]. **Motor output is always being generated.** Imagination requires suppression, not activation. The default state is action. This is consistent with basal ganglia function: tonic inhibition from the internal segment of the globus pallidus (GPi) and the substantia nigra pars reticulata (SNr) must be released for action to occur [30]. **The suppression gate.** Functionally, the gate integrates two signals: (1) an error-driven signal that increases suppression when the world model is surprised (high _ϵt_ , Eq. 2), causing the agent to pause before acting on uncertain predictions; and (2) a context-driven signal _g_ ctx set by behavioral state (high during imagination/sleep, low during exploration). One possible realization maps these through a widely used sigmoid: 



<!-- Start of picture text -->
g err = sigmoid� κ  ( ϵt − θg )� , gt = max( g err , g ctx) ,<br>(3)<br>m t = (1  − gt )  u t,<br><!-- End of picture text -->

where _κ >_ 0 sets the steepness of the error gate, _θg_ is its midpoint (the surprise level at which the gate is half open), and **m** _t_ is the motor output delivered to the actuators. Reflex pathways override both gates by forcing _gt_ = 0. **Leaky suppression** ( _gt ≈_ 0 _._ 9) produces subthreshold motor 

output during sleep, generating proprioceptive seeds for pattern completion. We hypothesize that dreams are what the pattern completion system produces when seeded by leaked motor output. **Action evaluation via** _T_ **.** For each candidate action **a** _j_ , _j ∈{_ 1 _, . . . , J}_ , the agent computes _T_ ( **s**<sup>_i_</sup> _t_<sup>_,_</sup><sup>**a**</sup><sup>_j,_</sup><sup>**c**</sup><sup>_i_) with</sup><sup>_ℓi_= self, scores the projected state against</sup> current objectives as _qj_ , and selects _j_<sup>_∗_</sup> by softmax with temperature _τ_ ; the executed action is **u** _t_ = **a** _j_<sup>_∗_</sup> . Successor Features [31], [32] provide an optional alternative when transfer across multiple goals is required. 

## V. TENET 3: STRUCTURALLY COHERENT (LAYER 5) 

Structural coherence in S3Q is a “just right” constraint: the world model must be close enough to reality to support adaptive action, yet abstract enough to support generalization under uncertainty. The coherence computation compares predictions to observations, weighted by confidence. We describe this as a distinct functional layer for expository clarity, but the architecture does not require a dedicated monitoring subsystem. The computation could be realized by a separate module, locally within each slot’s own processing (as in O’Reilly’s eXtended Contrastive Attractor Learning (XCAL) rule, where temporal difference computes prediction error within a single unit without separate error-encoding neurons), or as a multi-scale combination of both. The architecture requires only that the quantities below are computed; it does not prescribe where. **The key quantities** , with the error chain as defined in Eq. 2: 

- _e_<sup>_i_</sup> _t_<sup>=</sup><sup>_∥_ˆ</sup><sup>**s**</sup><sup>_i_</sup> _t_<sup>_−_</sup><sup>**s**</sup><sup>_i_</sup> _t_<sup>_∥_2</sup> (per-slot prediction error, Euclidean norm) 

- ( _σt_<sup>_i_)2=predictedvarianceforslot</sup><sup>_i_from</sup><sup>_T_’shet-</sup> eroscedastic head 

- _ϵ_<sup>_i_</sup> _t_<sup>=</sup><sup>_ei_</sup> _t_<sup>_/σ_</sup> _t_<sup>_i_</sup> (per-slot precision-weighted prediction error) 

- _ϵt_ = max _i_ ( _ϵ_<sup>_i_</sup> _t_<sup>)</sup> (worst-offending slot drives behavioral response) 

- _vt_ = _r_ ˆ _t_ = predicted valence, the output of a learned head trained to predict the reward signal _rt_ ; negative values are aversive, positive appetitive 

**Three-zone response based on** _ϵt_ **and** _vt_ **:** The three-zone structure is a distinguishing prediction of this framework. Precision-weighted prediction error measures surprise, not badness. Partitioning “large surprise” into distinct behavioral modes requires valence. Mode selection is a stateless function of ( _ϵt, vt_ ). Two learnable thresholds govern the rule: _θϵ_ (on surprise) and _θv_ (on aversive valence): 

- 1) **Hesitance** (moderate _ϵt_ ): Increase _gt_ . The agent pauses motor output while continuing to process internally. This is the fast response and does not require valence. 

- 2) **Curiosity** (large _ϵt_ , neutral/appetitive _vt_ ): Switch to exploration. Generate contrast-producing actions near the surprising stimulus. Decrease _gt_ . This corresponds to the compression-progress / intrinsic-motivation tradition [33], [34]. 

- 3) **Avoidance** (large _ϵt_ , aversive _vt_ ): Switch to withdrawal. Increase distance from the surprising stimulus. 

This piecewise structure is a simplification of Expected Free Energy in active inference [22], where epistemic and pragmatic value jointly determine policy selection. **Goalsensitive precision modulation.** Goals shape which features become qualia via precision-weighted modulation of Layer 1 representations. Goal-relevant slots receive higher precision weights _αi_ , amplifying their prediction errors and driving faster representation learning. This is the Fristonian account of attention as precision optimization [20], [22], [35]. The result: two agents with identical sensory exposure but different goal structures develop different decompositions. The same precision weights modulate _T_ ’s per-slot learning rate _ηi_ , for example proportionally as _ηi_ = _η_ 0 _αi_ with _η_ 0 the base learning rate of _T_ : high-precision slots generate larger gradient signals, so _T_ improves faster on goal-relevant objects. Precision also governs the balance between pattern completion and sensory input in Layer 3: when coherence is low, the Hopfield contribution is attenuated by a mixing coefficient _λt ∈_ [0 _,_ 1] in favor of direct observation. **Coherence index.** The general coherence index _Ct_ is the inverse of the mean precision-weighted error across all slots, aggregated over a recent window of _W_ timesteps: 



<!-- Start of picture text -->
1 1<br>Ct = � W � tt ′ = t−W  +1 K � Ki =1 ϵ t i′ � − 1 . (4)<br><!-- End of picture text -->

Linear probing [36] provides an experimental diagnostic: object identity (“nouns”) must remain decodable throughout dynamic simulation (“verbs”). 

## VI. DISTINGUISHING CLAIMS AND FALSIFIABILITY 

## _A. What This Framework Claims That Alternatives Do Not_ 

Each component is published. The contribution is the composition. A Slot Attention system alone produces disentangled representations but does not ground them in actions or regulate them via prediction error. A Dreamer-style world model [37] simulates but does not differentiate behavioral responses by valence. Three claims depend on the conjunction: **Claim 1: Situatedness determines which features become qualia.** The agent’s goal hierarchy selectively determines which features are decomposed at high fidelity. Two agents with identical sensory exposure but different goals should develop different decompositions. **Claim 2: Active exploration produces qualitatively different representations than passive observation.** The self slot, or slots for an articulated body, should emerge as those with the highest MI with the motor command channel, a signal that exists only under active exploration. A passive observer cannot identify the self slots through this mechanism. **Claim 3: Coherence regulation produces adaptive behavioral modes.** When precision-weighted prediction error is high, the agent exhibits one of three qualitatively distinct responses depending on valence. A standard world-model agent does not exhibit hesitance or mode-switching between curiosity and avoidance. 

## _B. Falsification Criteria_ 

The framework is falsified if any of the following are obtained: 

- 1) **No situatedness effect.** Attenuating or ablating Layers 2 and 5 produces equivalent representation quality. 

- 2) **No active exploration advantage.** Passive observation produces equivalent identification of the self slots. 

- 3) **No behavioral mode differentiation.** The response to all model violations is uniform regardless of valence. 

- 4) **Feature smearing under composition.** Object identity collapses during imagination (noun-verb composition test fails). 

- 5) **No imagination advantage.** Compositional imagination does not outperform a system requiring every specific combination during training. 

## _C. Environment Requirements_ 

Any test environment must provide: (1) multiple discrete objects with independently varying features and dynamics, at least two of them action-contingent, so that self-slot identification is discriminating rather than true by construction (Section III-B), (2) action-dependent observability, (3) sufficient continuous physics for prediction error signals, and (4) goal flexibility so the same objects can be relevant under one goal and irrelevant under another. Environments meeting these criteria include ThreeDWorld [38] and MineDojo [39]. 

## VII. DISCUSSION 

## _A. Relation to Existing Work_ 

The framework builds on but is not reducible to disentangled representation learning [6]. The additional requirements (goal-sensitive feature selection, active sensorimotor grounding, coherence regulation with valence-dependent behavioral modes) distinguish it from a capable autoencoder. The architecture draws substantially on Active Inference [20], [40]: precision-weighted prediction error, precision-as-attention, and the piecewise behavioral response as a simplification of Expected Free Energy [22]. However, it treats the suppression gate and mode-selection rule as engineered components rather than deriving them from a single variational objective, and does not adopt the full Free Energy Principle apparatus. 

## _B. Scope Limitations and Open Questions_ 

Theory of mind, multi-agent interaction, action repertoire learning, convergence of the source-attribution bootstrap, behavior of cross-slot Hopfield pattern completion under high occlusion, and neuromodulatory contextual calibration remain open questions for future work. 

## VIII. CONCLUSION 

The contribution of this work is the composition: how published components connect via a shared slot-vector representation, what the conjunction predicts that no subset produces, and the falsification criteria (Section VI) that ensure either outcome advances the field. The architecture’s modularity also suggests applications beyond consciousness research. It complements existing parametric tools in computational 

psychiatry [41], [42] by enabling _structural_ perturbations: disabling the suppression gate, distorting Layer 5 precision weights, or disrupting Layer 2 self/world factorization [20], [21]. For embodied AI, the same modularity provides explicit attachment points for safety constraints and failure diagnostics. Whether the architecture succeeds or falls short, the falsification criteria ensure that either outcome is informative. 

## ACKNOWLEDGMENT 

The authors thank Ted Selker for his valuable feedback on the manuscript, and the Mind Guild, of which the authors are members, for providing our platform to engineer the mind. We also thank the ACT3 group at the Air Force Research Laboratory, both for valuable discussion and for much of the inspiration behind this work. This work was not sponsored or funded by any organization; the acknowledgments above reflect intellectual contributions only. 

## REFERENCES 

- [1] K. Schmidt et al., “What Is It Like to Be a Bot: Simulated, Situated, Structurally Coherent Qualia (S3Q) Theory of Consciousness,” arXiv:2103.12638, 2021. 

- [2] F. Locatello et al., “Object-Centric Learning with Slot Attention,” in _Proc. NeurIPS_ , 2020. 

- [3] T. Kipf et al., “Conditional Object-Centric Learning from Video,” in _Proc. ICLR_ , 2022. 

- [4] R. P. N. Rao and D. H. Ballard, “Predictive Coding in the Visual Cortex,” _Nat. Neurosci._ , vol. 2, pp. 79–87, 1999. 

- [5] D. C. Krakauer, _The Complex World_ . Santa Fe, NM: SFI Press, 2024. 

- [6] X. Wang et al., “Disentangled Representation Learning,” _IEEE Trans. Pattern Anal. Mach. Intell._ , vol. 46, no. 12, pp. 9677–9696, 2024. 

- [7] A. Zadaianchuk et al., “Object-Centric Learning for RealWorld Videos by Predicting Temporal Feature Similarities,” arXiv:2306.04829, 2023. 

- [8] L. Wiskott and T. J. Sejnowski, “Slow Feature Analysis: Unsupervised Learning of Invariances,” _Neural Comput._ , vol. 14, no. 4, pp. 715–770, 2002. 

- [9] V. R. Kompella et al., “Incremental Slow Feature Analysis: Adaptive Low-Complexity Slow Feature Updating from High-Dimensional Input Streams,” _Neural Comput._ , vol. 24, no. 11, pp. 2994–3024, 2012. 

- [10] M. Luciw et al., “An Intrinsic Value System for Developing Multiple Invariant Representations with Incremental Slowness Learning,” _Front. Neurorob._ , 7:9, 2013. 

- [11] M. I. Belghazi et al., “MINE: Mutual Information Neural Estimation,” in _Proc. ICML_ , PMLR 80, pp. 531–540, 2018. 

- [12] A. van den Oord, Y. Li, and O. Vinyals, “Representation Learning with Contrastive Predictive Coding,” arXiv:1807.03748, 2018. 

- [13] D. M. Wolpert, Z. Ghahramani, and M. I. Jordan, “An Internal Model for Sensorimotor Integration,” _Science_ , vol. 269, no. 5232, pp. 1880– 1882, 1995. 

- [14] T. B. Crapse and M. A. Sommer, “Corollary Discharge Across the Animal Kingdom,” _Nat. Rev. Neurosci._ , vol. 9, no. 8, pp. 587–600, 2008. 

- [15] J. Schmidhuber, “Making the World Differentiable,” Technical Report FKI-126-90, TU M¨unchen, 1990. 

- [16] D. Ha and J. Schmidhuber, “World Models,” arXiv:1803.10122, 2018. 

- [17] T. Kipf, E. van der Pol, and M. Welling, “Contrastive Learning of Structured World Models,” in _Proc. ICLR_ , 2020. 

- [18] Z. Wu et al., “SlotFormer: Unsupervised Visual Dynamics Simulation with Object-Centric Models,” in _Proc. ICLR_ , 2023. 

- [19] A. Kendall and Y. Gal, “What Uncertainties Do We Need in Bayesian Deep Learning for Computer Vision?” in _Proc. NeurIPS_ , 2017. 

- [20] K. Friston, “A Theory of Cortical Responses,” _Phil. Trans. R. Soc. B_ , vol. 360, no. 1456, pp. 815–836, 2005. 

- [21] A. M. Bastos et al., “Canonical Microcircuits for Predictive Coding,” _Neuron_ , vol. 76, no. 4, pp. 695–711, 2012. 

- [22] K. Friston et al., “Active Inference: A Process Theory,” _Neural Comput._ , vol. 29, no. 1, pp. 1–49, 2017. 

- [23] M. Seitzer et al., “On the Pitfalls of Heteroscedastic Uncertainty Estimation with Probabilistic Neural Networks,” in _Proc. ICLR_ , 2022. 

- [24] D. Krotov and J. J. Hopfield, “Dense Associative Memory for Pattern Recognition,” in _Proc. NeurIPS_ , 2016. 

- [25] H. Ramsauer et al., “Hopfield Networks is All You Need,” arXiv:2008.02217, 2020. 

- [26] E. van der Pol et al., “Plannable Approximations to MDP Homomorphisms: Equivariance under Actions,” in _Proc. AAMAS_ , 2020. 

- [27] M. Dresler et al., “Dreamed movement elicits activation in the sensorimotor cortex,” _Curr. Biol._ , vol. 21, no. 21, pp. 1833–1837, 2011. 

- [28] A. Guillot et al., “Imagining is not doing but involves specific motor commands,” _Front. Hum. Neurosci._ , vol. 6, p. 247, 2012. 

- [29] F. Briggs, “Role of feedback connections in central visual processing,” _Annu. Rev. Vision Sci._ , vol. 6, no. 1, pp. 313–334, 2020. 

- [30] J. W. Mink, “The Basal Ganglia: Focused Selection and Inhibition of Competing Motor Programs,” _Prog. Neurobiol._ , vol. 50, no. 4, pp. 381– 425, 1996. 

- [31] A. Barreto et al., “Successor Features for Transfer in Reinforcement Learning,” in _Proc. NeurIPS_ , 2017. 

- [32] P. Dayan, “Improving Generalization for Temporal Difference Learning: The Successor Representation,” _Neural Comput._ , vol. 5, no. 4, pp. 613–624, 1993. 

- [33] J. Schmidhuber, “A Possibility for Implementing Curiosity and Boredom in Model-Building Neural Controllers,” in _Proc. SAB_ , pp. 222– 227, 1991. 

- [34] J. Schmidhuber, “Formal Theory of Creativity, Fun, and Intrinsic Motivation (1990–2010),” _IEEE Trans. Auton. Ment. Dev._ , vol. 2, no. 3, pp. 230–247, 2010. 

- [35] H. Feldman and K. J. Friston, “Attention, Uncertainty, and FreeEnergy,” _Front. Hum. Neurosci._ , vol. 4, 215, 2010. 

- [36] G. Alain and Y. Bengio, “Understanding Intermediate Layers Using Linear Classifier Probes,” arXiv:1610.01644, 2016. 

- [37] D. Hafner et al., “Dream to Control: Learning Behaviors by Latent Imagination,” in _Proc. ICLR_ , 2020. 

- [38] C. Gan et al., “ThreeDWorld: A Platform for Interactive Multi-Modal Physical Simulation,” arXiv:2007.04954, 2020. 

- [39] L. Fan et al., “MineDojo: Building Open-Ended Embodied Agents with Internet-Scale Knowledge,” in _Proc. NeurIPS_ , 2022. 

- [40] K. Friston, “The Free-Energy Principle: A Rough Guide to the Brain?” _Trends Cognit. Sci._ , vol. 13, no. 7, pp. 293–301, 2009. 

- [41] R. A. Adams, K. E. Stephan, H. R. Brown, C. D. Frith, and K. J. Friston, “The Computational Anatomy of Psychosis,” _Front. Psychiatry_ , vol. 4, art. 47, 2013. 

- [42] C. Mathys et al., “A Bayesian Foundation for Individual Learning Under Uncertainty,” _Front. Hum. Neurosci._ , vol. 5, art. 39, 2011. 

