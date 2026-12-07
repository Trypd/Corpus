1 

# Bayesian Theory of Consciousness as Exchangeable Emotion-Cognition Inference 

Xin Li,<sup>1</sup> 

Department of Computer Science University at Albany 

xli48@albany.edu 

**_Abstract_ —This paper presents a unified theoretical framework in which consciousness emerges as a cycle-consistent, affectively anchored inference process, recursively structured by the interaction between emotion and cognition. Drawing from information theory, optimal transport (OT), and the Bayesian brain hypothesis, we formalize emotion as a low-dimensional structural prior and cognition as a specificity-instantiating update mechanism. The resulting** **_emotion–cognition cycle_ minimizes joint uncertainty by using emotionally valenced states to guide cognitive selection, while cognitive appraisals reciprocally regulate emotional states. This recursive inference loop provides a computational bridge to the challenging problem of consciousness, reframing subjective experience as the informational footprint of temporally extended, affect-modulated simulation. We extend this framework by introducing the** **_Exchangeable Integration Theory of Consciousness_ (EITC), in which temporally distributed emotional–cognitive episodes are modeled as conditionally exchangeable samples drawn from a latent affective self-model. This latent variable enables integration by supporting a coherent cause–and–effect structure with nonzero irreducibility, and differentiation by preserving the specificity of each episode under a shared generative prior. Crucially, we unify this structure with the Bayesian theory of consciousness through** **_Rao-Blackwellized inference_ , which marginalizes latent self-structure while enabling context-sensitive belief updates. This mechanism bridges exchangeability with stability, coherence, and goal-directed simulation, capturing both local adaptability and global consistency. These dynamics are formalized via theorems grounded in De Finetti’s exchangeability principle, information integration theory, and KL-regularized optimal transport. Together, these contributions suggest that consciousness is not a static property but an evolving, distributed architecture, shaped by emotion, refined by cognition, stabilized by exchangeability, and unified through recursive inference over latent self-structure.** 

**Keywords:** _emotion-cognition cycle, structure-beforespecificity, inverted inference, consciousness, exchangeability, latent self-model, exchangeable integration_ 

## I. INTRODUCTION 

Emotion is evolutionarily older than cognition [1]. Long before organisms developed the capacity for symbolic reasoning, planning, or abstraction, they evolved affective systems to regulate perception, behavior, and homeostasis under uncertainty [2]. These emotion systems encoded biologically salient constraints, valence, urgency, and motivational relevance, that shaped action long before deliberation was possible [3]. In 

This work was partially supported by NSF IIS-2401748 and BCS-2401398. The author has used ChatGPT models to assist in the development of theoretical ideas presented in this paper. 

this view, emotion is not an add-on to cognition but a foundational structure from which cognition evolved [4]. This foundational role of emotion suggests that cognition did not evolve independently, but rather emerged through recursive interactions with emotion, forming a dynamic inference cycle in which affective structure continuously guides and is refined by cognitive specificity [5]. 

We propose that the recursive interaction between emotion and cognition [6] forms a dynamic inference cycle that underlies adaptive intelligence. Emotion supplies highlevel structural priors [7], while cognition instantiates specific beliefs or action plans consistent with affective goals [8]. This _emotion–cognition cycle_ enables an agent to maintain coherence between internal states and external conditions by dynamically aligning context and content. Critically, this architecture supports both forward inference (inferring emotional meaning from external cues) and _inverted inference_ (generating plausible contexts from desired internal states) [9], [10]. The latter allows the system to simulate goalconsistent outcomes by modulating affective precision, thereby breaking the curse of dimensionality through constraint-based compression [5], [11]. 

Building on this formulation, we present a formal account of _consciousness as cycle-consistent affective inference_ , wherein subjective experience emerges from recursive alignment between emotionally grounded goals and contextually updated beliefs [12]. When these cycles are temporally extended and information-theoretically coherent, they instantiate a latent variable, an _affective self-model_ , that binds diverse episodes into a unified structure [13]. This mechanism explains how the system not only simulates the external world but also infers its own role and identity within it, achieving firstperson experience through affective anchoring and recursive self-modeling [14], [15]. 

We further extend this model through the lens of _exchangeability_ , as formalized in De Finetti’s representation theorem. By treating emotion–cognition cycles as conditionally exchangeable observations, we derive a stable latent selfmodel that integrates temporally diverse internal states into a coherent structure. This framework, termed the _Exchangeable Integration Theory of Consciousness (EITC)_ , bridges probabilistic inference and dynamical systems, unifying information integration, self-modeling, and consciousness. The EITC offers a unified framework in which consciousness emerges from the recursive alignment of emotion and cognition across 

2 

time. By modeling emotion–cognition cycles as conditionally exchangeable episodes, EITC formalizes the construction of a latent affective self-model that binds diverse experiences into a coherent structure. 

Drawing inspiration from De Finetti’s representation theorem [16], EITC explains how the brain integrates temporally distributed, affectively weighted inferences under uncertainty. This integration not only preserves differentiation across episodes but also supports global coherence and recursive self-modeling [17]. We make a connection with the Bayesian theory of consciousness [18] by incorporating _RaoBlackwellization_ as a mechanism for structure-preserving inference. In this view, consciousness arises from recursively refining internal models through the marginalization of latent self-structure while maintaining adaptive updates in response to contextual variation [19]. Through the lens of RaoBlackwellized exchangeable integration, consciousness is not a static feature but a dynamical process of structure-preserving inference, one that integrates information, as in Integrated Information Theory (IIT) [12] and maintains accessibility, as in Global Workspace Theory (GWT) [20]. The contributions of this paper are summarized below. 

- 1) **Emotion-cognition cycle supports bidirectional dynamics.** Emotion precedes cognition, which is consistent with the principle of structure-before-specificity. During the formation of the emotion-cognition cycle, emotion serves as an inferential structure, and cognition provides content specificity. The structural role of emotion explains why affect is indispensable to rationality and goaldirected action. 

- 2) **Inverted inference breaks the curse of dimensionality.** Instead of simulating forward from the present, inverted inference begins with the goal and infers backward the sequence of states and actions most likely to achieve it. Inverted inference turns a computational liability into an advantage: high-dimensional latent spaces offer the expressive capacity to encode rich goal hierarchies. 

- 3) **Content binding leads to the emergence of self.** Content binding in inverted inference naturally leads to the emergence of a latent variable that captures the agent’s internal structure. In De Finetti’s terms, this latent variable becomes the self-model: a hidden, recursively inferred entity ensuring subjective coherence across episodes of cognition and emotion. 

- 4) **Exchangeable integration unifies IIT and GWT of consciousness.** The EITC framework proposes that consciousness arises from conditionally exchangeable emotion–cognition cycles that construct a coherent latent self-model over time. EITC models consciousness as a recursive, affectively grounded inference process, integrating differentiated episodes into a temporally coherent structure through _Rao-Blackwellized inference_ , which marginalizes over latent self-structure to support both global integration and local contextual adaptation. 

## II. EMOTION PRECEDES COGNITION 

Emotion is among the earliest-evolved systems for adaptive behavior [21]. Long before the emergence of cognition, 

organisms developed affective circuits to regulate interaction with uncertain and dynamic environments. These circuits functioned to evaluate biological salience, prioritize sensory input, and guide action selection in real time. Emotion evolved as a survival mechanism that enabled efficient and flexible responses to environmental challenges without explicit reasoning [2]. Comparative neuroscience reveals that core emotional systems, including fear, reward seeking, aggression, care, and play, are conserved across a wide range of vertebrate species [2]. These systems are implemented in subcortical structures such as the amygdala, hypothalamus, and periaqueductal gray, and they evolved well before the neocortex [22]. Therefore, emotion provides a foundational control architecture that predates and scaffolds higher-order cognition. 

From the perspective of statistical inference, emotion functions as the brain’s original mechanism for inference under uncertainty. It compresses high-dimensional sensory and interoceptive data into low-dimensional, action-relevant states that encode valence, urgency, and motivational significance [23]. These emotional states serve as _structural priors_ that constrain perceptual interpretation and behavioral responses. As cortical structures expanded over evolutionary time, particularly in mammals and primates, cognition did not replace emotion; rather, it emerged through recursive integration with it [24]. The prefrontal cortex co-evolved with limbic structures to support the cognitive regulation of emotion and, reciprocally, the emotional modulation of cognition [3]. This recursive coupling laid the groundwork for affective self-modeling, goal simulation, and ultimately, conscious awareness [25]. 

A foundational principle in hierarchical inference is that _structure precedes specificity_ [11]: global constraints guide the selective activation of local detail. This idea is reflected across multiple domains, from predictive coding in neuroscience [9] to hierarchical planning in AI [26]. Recently, this principle has been extended into the context-content uncertainty principle (CCUP) [27], which frames cognition as a cyclic process of uncertainty minimization. Let Ψ denote context variables (e.g., ambiguous sensory input, environmental cues), and Φ denote content variables (e.g., latent causes, goal states, task-relevant representations). CCUP asserts a fundamental trade-off in inference: the system seeks to minimize both 1) **specification/disambiguation** : conditional entropies _H_ (Φ _|_ Ψ) (inference/encoding); and 2) **generalization/reconstruction** : _H_ (Ψ _|_ Φ) (generation/decoding). The main result of CCUP is stated as follows: 

**Lemma 1** (CCUP Lower Bound) **.** _Let_ Ψ _and_ Φ _be random variables representing context and content. Then, we have H_ (Φ _|_ Ψ) + _H_ (Ψ _|_ Φ) _≥ H_ (Ψ _,_ Φ) _− I_ (Ψ; Φ) _with equality if and only if the joint distribution p_ (Ψ _,_ Φ) _is cycle-consistent and bidirectionally minimal._ 

The CCUP lower bound reveals a broken symmetry in cognition [28]: context variables Ψ are high-entropy and ambiguous, while content variables Φ are lower-entropy and selectively encoded. This asymmetry implies that intelligent systems cannot infer specific content directly from raw context without incurring high uncertainty or representational interference. Instead, the system must first compress across 

3 

multiple contexts to construct a generalizable structure that captures latent invariants [29]. Only then can it safely bind specific experiences to that structure. This two-stage process, first minimizing _H_ (Ψ _|_ Φ) to extract structure, then minimizing _H_ (Φ _|_ Ψ) for context-sensitive binding, forms a robust strategy for reducing uncertainty across asymmetric inference cycles. It reflects a core principle of learning and memory in intelligent systems: **structure precedes specificity** (a.k.a. generalizationbefore-specification) [11]. 

In this work, we apply this principle to the interaction between emotion and cognition. We argue that **emotion serves as inferential structure** , while **cognition provides content specificity** . Emotion defines a low-dimensional, high-entropy prior over possible interpretations of internal and external context, dynamically shaping which cognitive contents are likely to be activated or suppressed. Conversely, cognition refines and specifies inference by selecting detailed hypotheses, appraisals, or actions within the affectively modulated landscape [30]. An emotion-cognition cycle reflects an evolutionary continuity in which affective structure is preserved and expanded through cortical recursion. Formally, we start with the construction of the emotion-cognition cycle under the framework of CCUP [27]. 

**Definition 1** (Emotion-Cognition Cycle) **.** _Let_ Ψ _denote a highentropy contextual prior associated with emotionally valenced states and_ Φ _denote low-entropy content representations instantiated by cognitive inference. The_ emotion–cognition cycle _is defined as a recursive inference process governed by the following dynamics: 1)_ **_affective structuring:_** _Emotion imposes a global constraint on inference by shaping the prior distribution over latent variables: p_ (Φ _|_ Ψ _emotion_ ) _, where_ Ψ _emotion ∼ P_ (Ψ) _encodes affectively biased contextual information; 2)_ **_cognitive specialization:_** _Cognition performs a context-dependent posterior inference: q_ (Φ) = arg min _q_ E _q_ (Φ) [ _L_ (Φ _,_ Ψ)]+ _βD_ KL( _q_ (Φ) _∥p_ (Φ _|_ Ψ)) _, refining the content representation based on affectively modulated priors; 3)_ **_feedback modulation:_** _The cognitive outcome_ Φ<sup>_∗_</sup> _updates the emotional context via an appraisal mechanism:_ Ψ _t_ +1 = _faffect_ (Φ<sup>_∗_</sup> _,_ Ψ _t_ ) _, forming a recurrent loop that evolves over time._ 

**Remark:** The cycle is said to be _aligned_ if it achieves joint uncertainty minimization: _H_ (Φ _|_ Ψ) + _H_ (Ψ _|_ Φ) _≤ ε_ , for some bounded error tolerance _ε ≥_ 0, and if the mutual information satisfies: _I_ (Ψ; Φ) _≈ H_ (Ψ) _≈ H_ (Φ). In other words, emotion functions as a _global constraint generator_ , modulating precision and determining which parts of the hypothesis space should be explored or ignored. Cognition functions as a _local selector_ , instantiating specific representations that minimize uncertainty under the given structure [4]. This leads to the following lemma: 

**Lemma 2** (Emotion as Structure, Cognition as Specificity) **.** _Let_ Ψ _emotion denote an affective state encoding high-level contextual structure, and let_ Φ _cognition denote specific cognitive content or hypotheses. Under the structure-before-specificity principle, the inference process is governed by:_ Φ _cognition ∼ p_ (Φ _|_ Ψ _emotion_ ) _such that emotional states constrain the hypothesis space of cognition by modulating the conditional entropy:_ 

minΦ _H_ (Φ _|_ Ψ _emotion_ ) _, where emotion sets a structural prior that reduces the search space of cognitive inference, while cognition instantiates specific beliefs or actions aligned with the affective context._ 

**Remark:** This formulation supports the view that emotion and cognition are not independent modules, but coupled components in a recursive inference loop. The structural role of emotion explains why affect is indispensable to rationality and goal-directed action: it shapes what the system treats as relevant, plausible, or worth pursuing [31]. Next, we first develop a computational foundation for structural modeling of emotion and then extend it to include cognition as specificity. 

## III. EMOTION-COGNITION CYCLE: BIDIRECTIONAL DYNAMICS UNDER UNCERTAINTY 

Emotion and cognition are not separate systems but deeply intertwined processes that co-regulate adaptive behavior [32]. Rather than treating emotion as secondary, contemporary neuroscience recognizes that emotion and cognition form a _bidirectional inference cycle_ under uncertainty, each modulating the other across attention, memory, and decision-making. 

## _A. Emotion as Structure: Toward an Inference Scaffold_ 

Emotion, traditionally viewed as a reactive output of cognitive processes, is increasingly recognized as a structural component of inference and decision-making [33]. In this framework, emotion serves as a global constraint generator, dynamically sculpting the space of plausible cognitive or behavioral responses, while cognition acts as a local selector, instantiating specific representations and actions within the affectively defined structure [31]. Computational models grounded in active inference and variational free energy minimization formalize this global-local asymmetry: emotional states are treated as latent modulators that influence the geometry of generative models and the curvature of the belief manifold [34]. This structural perspective on emotion not only accounts for its early evolutionary origins but also provides a normative account of how affect scaffolds perception, memory, and action under uncertainty [35]. 

**Theorem 1** (Emotion as a Structural Prior) **.** _Let H denote the hypothesis space over latent causes h, and let e ∈E be a low-dimensional affective state. Suppose inference proceeds by minimizing variational free energy: F_ ( _q_ ( _h_ )) = E _q_ ( _h_ )[ _−_ log _p_ ( _x|h, e_ )] + _D_ KL( _q_ ( _h_ ) _∥ p_ ( _h|e_ )) _. Then we have:_ 

- 1) _Emotion e defines a structural prior p_ ( _h|e_ ) _that constrains the hypothesis space He ⊆H, biasing inference toward affectively relevant regions._ 

- 2) _The affect-modulated posterior q_ ( _h_ ) _minimizes uncertainty locally under this structured prior: q_<sup>_∗_</sup> ( _h_ ) = arg min _q F_ ( _q_ ( _h_ ); _e_ ) _._ 

- 3) _Precision modulation π_ ( _e_ ) _further controls the weighting of prediction errors, shaping attentional gain and learning rate: Fπ_ = _π_ ( _e_ ) _· ∥x − x_ ˆ _∥_<sup>2</sup> + _D_ KL( _q_ ( _h_ ) _∥ p_ ( _h|e_ )) _._ 

**Remark:** The proof of the above theorem is referred to the Appendix. While emotion constrains inference by acting as a 

4 

structural prior over latent hypotheses, it also serves a complementary computational role: projecting high-dimensional sensory and interoceptive data into low-dimensional affective states that guide hierarchical planning and goal decomposition. Rather than encoding specific content, emotional states function as low-dimensional, high-entropy priors that shape the architecture of cognition itself [23]. These priors modulate precision, guide attentional allocation, and constrain the hypothesis space by biasing inference toward affectively salient interpretations [3]. Formally, we have 

**Corollary 1** (Emotion as a Low-Dimensional Projection for Hierarchical Planning) **.** _Let st_ = ( _s_<sup>ext</sup> _t , s_<sup>int</sup> _t_<sup>)</sup><sup>_∈_R</sup><sup>_ndenotethe_</sup> _concatenated exteroceptive and interoceptive input at time t, and let et ∈_ R<sup>_k_</sup> _be the corresponding affective state with k ≪ n. Suppose et_ = _fθ_ ( _st_ ) _is a learned low-dimensional encoding that preserves behaviorally relevant structure. Then:_ 

- 1) _Emotion acts as a nonlinear dimensionality reduction function: fθ_ : R<sup>_n_</sup> _→_ R<sup>_k_</sup> _, where et_ = _fθ_ ( _st_ ) _such that et encodes latent features of valence, urgency, and motivational significance relevant to action selection._ 

- 2) _The affective state et defines a structured prior over latent trajectories {h_<sup>(</sup> _t_<sup>_l_)</sup><sup>_},modulatingtheplanninghi-_</sup> _erarchy as: ∀l, p_ ( _h_<sup>(</sup> _t_<sup>_l_)</sup><sup>_|h_(</sup> _t_<sup>_l_+1)</sup> _, et_ ) 

- 3) _The resulting planning objective becomes: F_ plan = � _Ll_ =1 � _Tt_ =1<sup>E</sup> _q_ ( _h_<sup>(</sup> _t_<sup>_l_))</sup> � _−_ log _p_ ( _xt|h_<sup>(</sup> _t_<sup>_l_))</sup> � + _D_ KL( _q_ ( _h_<sup>(</sup> _t_<sup>_l_))</sup><sup>_∥p_(</sup><sup>_h_(</sup> _t_<sup>_l_)</sup><sup>_|et_))</sup> 

**Remark:** Emotion serves not only as a structural prior but also as an information-theoretic bottleneck [36] that filters the highdimensional flux of sensory and interoceptive inputs into lowdimensional latent states encoding valence and motivational salience [37]. These compact affective representations act as task-relevant constraints, enabling tractable planning over abstract cognitive hierarchies [38]. By collapsing vast perceptual input into goal-relevant affective coordinates, emotion allows the agent to allocate cognitive resources efficiently and initiate appropriate behavioral policies. However, this bottom-up affective guidance must be balanced by top-down modulation to prevent overreactivity or maladaptive generalization [39]. Cognition plays a critical counter-role: through recursive, goalconditioned inference, cognitive systems can regulate, reinterpret, or suppress emotional responses [40]. Next, we formalize this dynamic as _inverted inference_ , whereby cognition updates or reshapes the affective prior in light of contextual goals and learning history. 

## _B. Cognition Regulates Emotion via Inverted Inference_ 

The perception–action cycle, traditionally understood as a loop between sensory input and motor output [41], is reinterpreted under the framework of inverted inference as a generative simulation process. Rather than passively reacting to stimuli, the agent begins with internal goals or affectively weighted priors and infers the most plausible actions and percepts that would fulfill them [10]. In this inverted direction, inference flows backward, from outcomes to causes, allowing the agent to simulate potential futures, evaluate counterfactual trajectories, and plan goal-consistent behavior 

[42]. This reframing transforms perception into a hypothesistesting mechanism and action into an inference-consistent update to the world, breaking the curse of dimensionality by a backward decomposition of global objectives [43]. By treating both perception and action as recursive inference steps under internal constraints, the asymmetric cycle becomes a structure-preserving loop that minimizes uncertainty through active sampling of the environment. Crucially, this cycle is modulated by emotion, shaping the priors and precision that determine which hypotheses are explored and which actions are executed [44]. 

**Lemma 3** (Perception-Action Cycle as Inverted Inference) **.** _Let_ Φ _t be the latent state inferred from current perception_ Ψ _t, and let_ Φ _goal be an internally generated target state. We can characterize the perception-action cycle by:_ 

- 1) _The agent infers actions as latent causes of future perceptual states: a_<sup>_∗_</sup> _t_<sup>= arg max</sup><sup>_ap_(Φ</sup><sup>_goal|_Φ</sup><sup>_t, a_)</sup><sup>_._</sup> 

- 2) _This reverses the causal loop by initiating control from internally seeded priors rather than external stimuli._ 

- 3) _The action policy minimizes expected conditional entropy: a_<sup>_∗_</sup> _t_<sup>= arg min</sup><sup>_aH_(Φ</sup><sup>_goal|_Φ</sup><sup>_t, a_)</sup> 

**Remark:** The perception-action cycle constitutes an inverted inference process, wherein the agent selects actions that maximize the likelihood of achieving internally defined goals, rather than merely reacting to external inputs [45]. Such goaldirected simulation offers an important insight into breaking the curse of dimensionality based on Bellman’s principle of optimality [43]. Formally, we have 

**Proposition 1** (Inverted Inference Facilitates Goal-Directed Simulation) **.** _Let_ Φ _goal be a low-entropy goal state in the latent space, and let_ Φ0: _T be a trajectory of latent states inferred by simulation. Then inverted inference enables efficient goal simulation by: 1) Reversing the direction of inference: p_ (Φ0: _T |_ Φ _goal_ ) _≪ p_ (Φ0: _T |_ Φ0) _; 2) Minimizing conditional entropy of the simulated path: H_ (Φ0: _T |_ Φ _goal_ ) _≪ H_ (Φ0: _T |_ Φ0) _; 3) Restricting inference to goal-relevant trajectories:_ Φ0: _T ∈ Mgoal,_ dim( _Mgoal_ ) _≪_ dim(Φ)<sup>_T_</sup> _._ 

**Remark:** Note that inverted inference transforms the task of goal simulation from an intractable forward search problem into a structured, goal-conditioned inference process over a compressed subset of the latent state space (goal-directed manifold) [46]. Such manifold constraint effectively reduces the search space by turning a computational liability into an advantage: high-dimensional latent spaces offer the expressive capacity to encode rich goal hierarchies [47]. This compression of the search space reveals a deeper insight: the expressive power of latent manifolds is co-regulated by emotion and cognition, whose interaction forms a co-adaptive engine of intelligence and consciousness [6]. Rather than opposing faculties, emotion and cognition form a co-adaptive system whose interaction is central to intelligence and consciousness. Therefore, we have 

**Proposition 2** (Emotion as Contextual Prior in Selective Inference) **.** _Let_ Ψ _emotion denote an emotional state encoding high-entropy, low-dimensional contextual information, and_ 

5 

Φ _content denote cognitive content representing low-entropy, high-dimensional mental representations. Emotional states function as contextual priors that constrain the inference over cognitive content under uncertainty by_ minΦ _H_ (Φ _|_ Ψ _emotion_ ) _, leading to selective activation of content_ Φ _that is congruent with the emotional context_ Ψ _emotion, effectively reducing the inference space and facilitating rapid, goal-aligned cognition._ 

**Remark:** The proof of the above theorem is referred to the Appendix. Under the predictive coding framework [48], let Φ<sup>ˆ</sup> denote top-down predictions and _ϵ_ = Ψ _−_ Ψ<sup>ˆ</sup> denote bottomup prediction errors. Emotional states modulate the precision (inverse variance) _π_ (Ψemotion) assigned to contextual prediction errors. This modulation alters the update rule for beliefs about Φ as follows: ∆Φ<sup>ˆ</sup> _∝ π_ (Ψemotion) _·ϵ_ . Therefore, emotional priors not only bias content selection but also regulate the gain on incoming signals, influencing how strongly prediction errors update cognitive beliefs [5]. High-arousal emotions (e.g., fear, anger) increase precision _π_ , enhancing sensitivity to prediction errors and accelerating inference updates. Low-arousal or neutral states reduce precision, promoting exploratory or integrative cognition [49]. This precision weighting enables adaptive control of the balance between stability (prior-driven) and flexibility (error-driven) cognition [50]. Formally, we have (its proof can be found in the Appendix) 

**Theorem 2** (Content Binding via the Emotion–Cognition Cycle) **.** _Let e ∈E be an emotional state that regulates both inference and precision weighting. The emotion–cognition cycle operates through two coupled inferential processes: 1)_ **_forward (reactive) inference:_** _emotional context shapes cognitive content via_ Φ _t ∼ p_ (Φ _|_ Ψ _t, et_ ) _, filtering and binding perceptual and interoceptive features into affectively relevant content; 2)_ **_inverted (goal-directed) inference:_** _desired emotional or cognitive states_ Φ<sup>_∗_</sup> _induce simulations over plausible contexts:_ Ψ _t_ +1 _∼ p_ (Ψ _|_ Φ<sup>_∗_</sup> _, et_ ) _, enabling proactive planning and counterfactual inference. The recursive interaction between these processes forms a temporally extended inference cycle:_ Φ _t ←→et_ Ψ _t_ +1 _←−→et_ +1 Φ _t_ +1 _, in which each content binding_ Φ _t_ +1 _is constrained by prior emotional states and contextual predictions. This cycle minimizes joint uncertainty H_ (Φ _,_ Ψ) _, stabilizes feature integration across time, and constructs coherent internal representations grounded in affectively weighted relevance._ 

**Remark:** Emotion acts as a dynamic binding prior, ensuring that cognitive content remains structured, goal-consistent, and context-sensitive. Acting as a temporally stable, lowdimensional prior, emotion dynamically sculpts the landscape of relevance, shaping which features of the internal and external environment are selected for processing, remembered, or acted upon [51]. Within this framework, _content binding_ , the process by which perceptual, interoceptive, and conceptual features are integrated into unified representational structures, is stabilized by affectively salient contents [52]. 

## _C. Self-Awareness from Emotion-Cognition Cycle_ 

The perception–action cycle, when reformulated as inverted inference, reveals how cognition emerges through recursive 

simulation of goal-consistent trajectories [45]. Yet, this mechanism alone does not account for the subjective continuity or identity that underlies self-awareness. To address this, we must consider how emotionally valenced priors modulate and stabilize the inference process over time [19]. It is through the recursive interaction of emotion and cognition that contents are not only selected but also bound into coherent episodes that reflect a stable point of view. This transition, from goal-conditioned inference to identity-conditioned coherence, marks a crucial shift: the emergence of a latent self-model [17]. In what follows, we explore how content binding across emotion–cognition cycles gives rise to self-awareness, framed as the construction of a temporally persistent generative prior over conscious experience [13]. 

Let _et ∈E_ denote the emotional context at time _t_ , and let Φ _t ∈F_ represent the set of bound content features selected under this context. Over time, the system accumulates a sequence _{_ Φ _t}_<sup>_T_</sup> _t_ =1<sup>of emotionally modulated representations,</sup> which serve as evidence for a latent variable _θ ∈_ Θ corresponding to the inferred self-model. The system performs inference over _θ_ using a temporally recursive Bayesian update: 



<!-- Start of picture text -->
T<br>q ( θ )  ∝ p ( θ ) � p (Φ t|θ, et ) , (1)<br>t =1<br><!-- End of picture text -->

where _p_ (Φ _t|θ, et_ ) is the likelihood of observing a particular content binding given the current emotional state and hypothesized self-model. Emotion not only modulates the binding process (i.e., which contents are integrated [53]), but also influences the posterior distribution over _θ_ , effectively shaping the emergent identity of the agent. This recursive construction gives rise to a **latent self-model** [17]: a structured, probabilistic representation of the agent’s identity, inferred from emotionally constrained episodes of content binding. It reflects both the continuity of subjective experience and the adaptive plasticity required to align future inference with internal goals. Thus, emotion and cognition jointly construct a temporally extended model of the self, grounded in affectively weighted interaction with the world [5]. Formally, we conclude this section with the following theorem. 

**Theorem 3** (Latent Self-Model from Content Binding) **.** _Let {_ (Ψ _t,_ Φ _t_ ) _}_<sup>_T_</sup> _t_ =1<sup>_denoteatemporallyorderedsequence_</sup> _of context–content pairs generated through an inverted inference process, where each_ Φ _t ∼ q_ (Φ _|_ Ψ _t_ ) _is affectively constrained and content-bound. Suppose the system exhibits cycle-consistent alignment: D_ KL( _P_ (Ψ _t_ ) _∥ p_ (Ψ _t|_ Φ _t_ )) _≤ ε and I_ (Ψ _t_ ; Φ _t_ ) _≈ H_ (Ψ _t_ ) _for all t ∈{_ 1 _, . . . , T } and some ε ≥_ 0 _. Then, under the assumption of informational coherence across episodes, there exists a latent variable θ ∈_ Θ _such that:_ 



<!-- Start of picture text -->
T<br>P (Φ1 , . . . ,  Φ T  ) = � P (Φ t|θ )  dP ( θ ) , (2)<br>�Θ t =1<br><!-- End of picture text -->

_where θ functions as a latent self-model that unifies content binding under a common generative structure._ 

**Remark:** The emergence of a latent self-model from temporally structured, emotionally guided content binding offers a 

6 

powerful bridge to a new computational theory of consciousness [54]. As formalized in the preceding theorem, the affectively constrained cycle between context and content produces a sequence of cognitive-emotional states whose statistical regularities are captured by a latent variable _θ_ , interpretable as the self. This structure mirrors De Finetti’s theorem [16], wherein exchangeable sequences of observations imply the existence of an underlying generative cause. 

Under the CCUP framework, consciousness is not a static entity but a dynamically inferred construct, a temporally extended, recursively updated self-model anchored by emotion and refined through cognition. The emotion–cognition cycle, by regulating both inference and content binding, serves as the computational substrate for constructing and maintaining subjective continuity [5]. This view reframes consciousness as the informational footprint of recursive, affectively modulated inference processes that unify diverse episodes of perception and action into a coherent model of the self-in-context. 

## IV. EMOTION-COGNITION CYCLE AND THE HARD PROBLEM OF CONSCIOUSNESS 

The “hard problem of consciousness” asks why and how physical or computational processes give rise to subjective experience, the _qualia_ or felt sense of being [55]. While functionalist and neuroscientific accounts have addressed the mechanisms of perception, attention, and awareness, they often fall short of explaining _why_ certain brain states are accompanied by experience [53]. We propose that the _emotioncognition cycle_ , as formalized under CCUP [27], offers a computational pathway that narrows this explanatory gap. In this section, we will present three complementary perspectives toward consciousness (i.e., phenomenological consciousness [15], access consciousness [56], and self-consciousness [57]), in the order of increasing sophistication and technical depth, to illustrate that **consciousness is a temporally extended, recursive inference process that minimizes uncertainty through affectively modulated alignment between context and content** . 

_A. Phenomenological Consciousness as Cycle-Consistent Affective Inference_ 

Phenomenological consciousness refers to the qualitative, first-person character of experience—commonly described as _“what it is like”_ to be in a particular mental state. This concept has roots in both philosophy of mind and phenomenology, where it is distinguished from unconscious or merely functional processes. As introduced by [58], any conscious system must have some internal perspective or point of view. In contemporary cognitive science, phenomenological consciousness is increasingly studied through its neurocomputational underpinnings, particularly in frameworks like predictive processing [48] and active inference [25]. 

In this work, conscious experience is modeled as the informational footprint of recursive perceptual inference that integrates interoceptive and exteroceptive signals under uncertainty [5]. Emotion plays a central role in this process by shaping the precision weighting and salience of experience, 

effectively grounding phenomenological content in affectively modulated dynamics [59]. Rather than being epiphenomenal, phenomenological consciousness may thus emerge from an integrated loop where emotion constrains inference and inference refines emotional structure over time. Under the CCUP framework, we propose the following definition. 

**Definition 2** (Phenomenological Consciousness) **.** _Let {_ (Ψ _t,_ Φ _t_ ) _}_<sup>_T_</sup> _t_ =1 _be a temporally ordered sequence of context–content pairs generated via an emotion–cognition cycle, where_ Φ _t ∼ q_ (Φ _|_ Ψ _t, et_ ) _and et ∈E denotes an affective state modulating inference. Suppose this sequence is cycle-consistent and admits a latent variable θ ∈_ Θ _such that: P_ (Φ1 _, . . . ,_ Φ _T_ ) = �Θ � _Tt_ =1<sup>_P_(Φ</sup><sup>_t|θ_)</sup><sup>_dP_(</sup><sup>_θ_)</sup><sup>_,whereθ_</sup> _functions as a temporally integrated self-model. We define_ Phenomenological Consciousness _as the emergent property of this recursive process, characterized by: 1)_ **_Affective Grounding_** _: Each_ Φ _t is shaped by emotionally weighted relevance filtering via et, determining salience and precision; 2)_ **_Content Binding_** _: Contextually consistent integration of multimodal features into structured representations_ Φ _t; 3)_ **_Temporal Coherence_** _: Inference of a shared latent self-model θ across episodes ensures subjective continuity._ 

Phenomenological consciousness is the informational footprint of a system that recursively infers and binds affectively modulated experiences into a coherent, temporally extended self-representation. Using the emotion-cognition cycle as a scaffold, we decompose a computational modeling of phenomenological consciousness into the following three building blocks: dynamical inference, emotion regulation, and intentionality generation. 

_a) Dynamic Inference as Conscious Substrate:_ Let Φ represent internal content (e.g., goals, beliefs, desires), and Ψ represent contextual or sensory variables. The emotioncognition cycle describes an iterative loop: Φ _t ↔_ Ψ _t_ +1 _↔_ Φ _t_ +1 This cycle, actively aligning internal cognitive-emotional content with perceived or imagined context, is seeded by goalconditioned priors Φ<sup>_∗_</sup> and modulated by emotion, which adjusts the precision weighting of context-dependent inference. Subjective experience, the core of consciousness, is proposed to emerge from this cycle when it exhibits sufficient temporal depth, self-referential structure, and affective modulation. _b) Emotion as Phenomenological Scaffold:_ Emotion plays a dual role: 1) As a _modulator of precision_ , emotion influences the salience and reliability of contextual inputs. 2) As a _self-modeling signal_ , it provides recursive access to how the system values its own states, forming the basis of affective awareness. Recursive emotional appraisal (e.g., “how do I feel about how I feel”) leads to meta-cognitive loops, core constituents of phenomenological depth. 

_c) Counterfactual Depth and the Feeling of Intentionality:_ When the system performs _inverted inference_ , simulating contexts that would satisfy internally specified goals Φ<sup>_∗_</sup> : Ψ _∼ p_ (Ψ _|_ Φ<sup>_∗_</sup> ), it generates counterfactual futures conditioned on affective priors. This gives rise to the felt sense of _intention_ or _agency_ , the experience of _desire_ , _imagination_ , or _anticipation_ , and a self-referential inference process that is temporally extended. 

7 

Together, these three elements constitute the building blocks of conscious experience. Rather than eliminating the “hard problem” this account _reframes_ it: subjective experience becomes the _informational footprint_ of a system that is recursively bootstrapping coherence between content and context across affectively weighted inferential cycles [60]. Formally, we have 

**Proposition 3** (Cycle-Consistent Inference and Phenomenological Consciousness) **.** _Let_ Φ _be the internal content space,_ Ψ _the context space, and_ Φ<sup>_∗_</sup> _⊂_ Φ _represent affectively valenced goal states. Under CCUP, a system exhibits phenomenological consciousness when it supports: 1) Forward inference:_ Φ _∼ p_ (Φ _|_ Ψ) _; 2) Inverted inference:_ Ψ _∼ p_ (Ψ _|_ Φ<sup>_∗_</sup> ) _; 3) Recursive alignment:_ Φ _t ↔_ Ψ _t_ +1 _↔_ Φ _t_ +1 _; and 4) Affective modulation of precision: π_ (Ψ) = _f_ (Φ<sup>_∗_</sup> ) _, where π denotes precision weighting. The joint entropy H_ (Φ _,_ Ψ) _is minimized over time via dynamic cycle consistency, and the system exhibits temporally integrated, affectively grounded self-modeling. This structure constitutes the computational substrate for phenomenological consciousness._ 

**Remark:** This framework suggests that consciousness is not a static state or binary property, but a _process_ emerging from recursive, emotion-modulated inference under uncertainty [10]. Emotion provides the phenomenological _texture_ ; recursive alignment provides the _continuity_ ; and goal simulation under CCUP provides the _intentional structure_ of experience [49]. 

## _B. Access Consciousness as Temporally-Extended AffectModulated Inference_ 

Access consciousness refers to mental content that is not only experienced but also globally available for reasoning, verbal report, and behavioral control [56]. A classic case highlighting its distinction from phenomenal consciousness is **blindsight** , where individuals with damage to the primary visual cortex can respond to visual stimuli without reporting any conscious visual experience. Although these patients lack phenomenal awareness, their ability to make accurate decisions about unseen stimuli suggests that visual information is still accessible to cognitive systems. This dissociation indicates that conscious access involves a distinct mechanism, often modeled as a global workspace [20], in which selected information is broadcast across multiple functional modules, such as memory, attention, and motor planning. 

Theories of predictive processing and active inference interpret access consciousness as the result of successful model selection: emotionally relevant and inferentially robust content is promoted to global availability. Access consciousness emerges when information becomes structured, precision-weighted, and sufficiently context-sensitive to coordinate adaptive action and self-directed behavior [18]. Therefore, access consciousness denotes the set of emotionally salient representations that are globally available for inference, memory, action, and decisionmaking. Such observation leads to the following definition. 

**Definition 3** (Access Consciousness) **.** _Let_ Φ _t denote a content representation inferred at time t, and Gt ⊆M represent_ 

_the set of globally accessible mental systems. A representation_ Φ _t is said to_ access conscious _if it is 1)_ **_emotionally relevant_** _:_ Φ _t ∼ q_ (Φ _|_ Ψ _t, et_ ) _for some emotionally weighted context_ Ψ _t and affective prior et; 2)_ **_globally broadcast_** _:_ Φ _t ∈_<sup>�</sup> _m∈Gt_<sup>_Input_(</sup><sup>_m_)</sup><sup>_(i.e.,itisavailableasinputtoall_</sup> _systems in Gt)._ 

While cycle-consistency captures the temporal coherence of consciousness, a deeper functional insight emerges when we recognize that the recursive interaction mediates this consistency between emotion and cognition, framing access consciousness not merely as sustained inference, but as affectively guided, cognitively refined simulation. Next, we propose a unifying theoretical framework in which access consciousness emerges from a temporally extended, recursive inference process modulated by the interaction between emotion and cognition. This view integrates concepts from active inference [10], optimal transport (OT) theory [61], and the information bottleneck method [36]. Consciousness is framed not as a static state, but as _a dynamic, cycle-consistent alignment between perceptual context and cognitive content over time for accessing internal goals_ . We first construct temporallyextended inference by connecting with the theory of OT alignment [61]. 

**Definition 4** (Optimal Transport Alignment) **.** _Let π_ (Ψ1: _T |_ Φ<sup>_∗_</sup> ) _denote a goal-conditioned distribution over context trajectories induced by an affective anchor_ Φ<sup>_∗_</sup> _, and let q_ (Ψ1: _T_ ) _denote the inferred distribution over contextual states. Define a ground cost function c_ : Ψ _×_ Ψ _→_ R _≥_ 0 _, typically c_ ( _ψ, ψ_<sup>_′_</sup> ) = _∥ψ − ψ_<sup>_′_</sup> _∥_<sup>2</sup> _. The Optimal Transport (OT) cost between the two distributions is given by:_ 



<!-- Start of picture text -->
OT ( π, q ) := inf c ( ψ, ψ ′ )  dγ ( ψ, ψ ′ ) , (3)<br>γ∈ Γ( π,q ) �Ψ × Ψ<br><!-- End of picture text -->

_where_ Γ( _π, q_ ) _is the set of all couplings (transport plans) γ over_ Ψ _×_ Ψ _with marginals π and q, respectively. This formulation captures the minimal cost required to transport the simulated goal-conditioned context trajectory into the inferred empirical context trajectory._ 

**Temporally Extended Inference via Optimal Transport.** Let Φ<sup>_∗_</sup> represent a goal or affective anchor, and let _π_ (Ψ1: _T |_ Φ<sup>_∗_</sup> ) denote a simulated trajectory of contexts consistent with that goal, a product of _inverted inference_ . Let _q_ (Φ1: _T |_ Ψ1: _T_ ) represent the actual inferred trajectory of content under incoming context, a result of _forward inference_ . We define the conscious inference process as a recursive optimization that minimizes the sum of context-content uncertainty and transport mismatch between simulated and actual trajectories: min _q t_ =1<sup>_γtH_(Φ</sup><sup>_t|_Ψ</sup><sup>_t_) +</sup><sup>_λ_OT (</sup><sup>_π_(Ψ1:</sup><sup>_T |_Φ</sup><sup>_∗_)</sup><sup>_, q_(Ψ1:</sup><sup>_T_))</sup> , �� _T_ � where _γt_ encodes affective precision, modulating attention and inference strength based on emotion, _H_ (Φ _t|_ Ψ _t_ ) is the conditional entropy of content given context at time _t_ , and OT( _·, ·_ ) is an OT cost (e.g., Wasserstein distance [62]) aligning goal-simulated and observed trajectories. 

Alternatively, we can frame this as a dynamic information bottleneck problem [36]. Consciousness arises from selecting representations that maximize relevance to immediate 

8 

context while retaining coherence with affective structure: _Lt_ := _I_ (Ψ _t_ ; Φ _t_ ) _−βI_ (Φ _t_ ; Φ<sup>_∗_</sup> ) This objective preserves content that is both contextually informative and emotionally aligned, enforcing a bounded, low-entropy conscious workspace. To temporally extend the concept of phenomenological continuity, the system must recursively reconstruct internal states in a way that is consistent with prior structure and evolving context [63]. This is formalized as a temporal consistency constraint: _q_ (Φ _t_ +1) _≈ f_ (Φ _t,_ Ψ _t_ ) _,_ and Ψ _t ∼ p_ (Ψ _t|_ Φ<sup>_∗_</sup> ), which leads to a bidirectional inference loop that stabilizes over time and supports conscious awareness. Formally, we have 

**Proposition 4** (Emotion-Cognition Cycle as the Basis for Access-Conscious Inference) **.** _Let_ Φ<sup>_∗_</sup> _denote an affective anchor (emotion),_ Φ _t the cognitive state at time t, and_ Ψ _t the contextual input. Then consciousness arises from a temporally extended and affect-modulated inference process that recursively minimizes:_<sup>�</sup><sup>_T_</sup> _t_ =1<sup>_γtH_(Φ</sup><sup>_t|_Ψ</sup><sup>_t_) +</sup><sup>_λ_OT (</sup><sup>_π_(Ψ1:</sup><sup>_T |_Φ</sup><sup>_∗_)</sup><sup>_, q_(Ψ1:</sup><sup>_T_))</sup> _subject to: q_ (Φ _t_ +1) _≈ f_ (Φ _t,_ Ψ _t_ ) _,_ Ψ _t ∼ p_ (Ψ _t|_ Φ<sup>_∗_</sup> ) _This process instantiates the emotion-cognition cycle as a recursive alignment between contextual input_ Ψ _t, which updates cognitive states via forward inference, and cognitive content_ Φ _t, which recursively reconstructs goal-relevant trajectories, subject to an emotional structural constraint_ Φ<sup>_∗_</sup> _, which modulates inference via affective precision γt._ 

**Remark:** Access consciousness emerges as the fixed point of this bidirectional loop that stabilizes internal and external alignment over time. A cycle-consistent, affectively anchored process that maintains predictive coherence across self, world, and time [18]. While access consciousness ensures that emotionally salient and inferentially robust content becomes globally available for action and reasoning, selfconsciousness arises when this content is recursively integrated into a coherent, temporally extended self-model that anchors perception, memory, and goal simulation. However, how to model the latent self-model has remained an open question absent from both models of phenomenal consciousness and access consciousness. 

## _C. Self-Consciousness as Exchangeability-Regularized Inverted Inference_ 

While the emotion–cognition cycle accounts for the dynamic, recursive structuring of conscious experience, where emotionally weighted priors constrain cognitive specificity, it remains to explain how such a system achieves **coherence** across internally simulated possibilities. Modeling selfconsciousness as a temporally extended inference process poses a central challenge: how can coherence be preserved across diverse, fluctuating experiences [64]? Exchangeability offers a solution: if emotion–cognition cycles are conditionally exchangeable, then a stable latent structure (the self) can be inferred as the common cause underlying these affectively weighted interactions over time. 

The notion of **exchangeability** offers a powerful extension of consciousness in time conceptually similar to the ergodic hypothesis [65]: if conscious inference is not about computing fixed truths, but about maintaining internal consistency across 

imagined, remembered, and perceived states, then the self must be treated as a latent variable governing an exchangeable sequence of experiences [17]. In other words, self-consciousness must reflect the recursive inference of a latent self-model that unifies emotional, cognitive, and contextual representations across time. Such observation leads to the following definition for self-consciousness. 

**Definition 5** (Self-Consciousness) **.** _Let {_ (Ψ _t,_ Φ _t_ ) _}_<sup>_T_</sup> _t_ =1<sup>_bea_</sup> _temporally ordered sequence of context–content pairs aligned through an emotion–cognition cycle, and suppose there exists a latent variable θ ∈_ Θ _such that P_ (Φ1 _, . . . ,_ Φ _T_ ) = �Θ � _Tt_ =1<sup>_P_(Φ</sup><sup>_t|θ_)</sup><sup>_dP_(</sup><sup>_θ_)</sup><sup>_,whereθencodesaninternalself-_</sup> _model. A system is said to be_ self-conscious _if it maintains a temporally integrated latent model θ inferred from experience and uses θ to simulate counterfactuals involving itself._ 

Inspired by de Finetti’s representation theorem [16], this formulation enables the agent to infer a unified latent variable, interpretable as the self, that probabilistically organizes and binds otherwise disjoint experiences. The key motivation here is that self-consciousness does not require storing or processing each experience in full detail; instead, it requires recognizing that these experiences are structured by a stable generative source. Exchangeability thus provides the symmetry assumption necessary for recursive, self-refining inference [17]: by treating past and future observations as conditionally governed by the same latent self, the system can flexibly update its identity model while preserving continuity. Moreover, exchangeability allows a system to treat sequences of cognitive-emotional states as conditionally independent and identically distributed (i.i.d.) given a latent self-model. 

_a) Latent Variable θ as the Self:_ De Finetti’s representation theorem establishes that any infinite sequence of exchangeable random variables can be represented as conditionally independent and identically distributed (i.i.d.) given a latent variable _θ_ . Formally, for a sequence of random variables _X_ 1 _, X_ 2 _, . . ._ , exchangeability implies the existence of a parameter _θ_ such that: _P_ ( _X_ 1 _, . . . , Xn_ ) = �� _ni_ =1<sup>_P_(</sup><sup>_Xi|θ_)</sup><sup>_dP_(</sup><sup>_θ_).</sup> This representation suggests that the identity of the sequence arises not from its observable values but from the invariant structure induced by _θ_ . In the context of consciousness, we interpret _θ_ as the **latent self-model** [17], a hidden generative factor that ensures subjective coherence across perceptual, cognitive, emotional, and imagined experiences. 

_b) Interpretation in Affective Inference:_ Within the emotion–cognition cycle, the system continually aligns content Φ and context Ψ to minimize joint uncertainty. However, over time and across modalities, such alignment must be constrained by a persistent internal reference, an anchor that maintains structural coherence. We propose that this anchor corresponds to the latent variable _θ_ , which encodes the agent’s stable self-structure. This latent self governs how experiences are interpreted, emotionally weighted, and stored/recalled [5]. 

_c) Exchangeability as Subjective Coherence:_ From a phenomenological standpoint, the subjective sense of continuity, the feeling that _“I am the same person across experiences”_ , can be understood as a manifestation of exchangeability [66]. Just as exchangeable sequences admit a 

9 

common generative model, subjective experiences are encoded, evaluated, and simulated under the assumption of a consistent self-model _θ_ . Let _{ξt}_<sup>_T_</sup> _t_ =1<sup>denotethetemporally</sup> ordered sequence of conscious episodes. If this sequence is modeled as exchangeable under a latent self-variable _θ_ , then _P_ ( _ξ_ 1 _, . . . , ξT_ ) = �� _Tt_ =1<sup>_P_(</sup><sup>_ξt|θ_)</sup><sup>_dP_(</sup><sup>_θ_),where</sup><sup>_θ_actsasa</sup> unifying source of prior expectations, identity continuity, and affective valuation. This formulation supports the view that consciousness is not a static output of neural computation but an emergent, structured process of inference, anchored by a generative latent self that maintains coherence across recursive cycles of emotion and cognition. The above line of reasoning can be summarized into the following result. 

Probing into self-consciousness from the lens of exchangeability aligns with the intuition that the self is not an object directly perceived, but a structured prior inferred through consistency across internally and affectively bound experiences. In this view, self-consciousness emerges not from fixed identity or content, but from a subjective expectation of coherence across time and modality, a coherence achieved through Bayesian symmetry [67]. This bridges local emotion-cognition cycles with a global, probabilistic principle of consistency, setting the stage for modeling consciousness as exchangeable, affectively anchored inference. 

**Theorem 4** (Conscious Experience as Exchangeable Inference) **.** _Let X_ 1: _T_ = ( _X_ 1 _, X_ 2 _, . . . , XT_ ) _represent a temporally ordered sequence of internal states or observations that are conditionally exchangeable under a generative model. Based on De Finetti’s theorem, there exists a latent variable_ Φ<sup>_∗_</sup> _, interpreted as an affectively grounded self-model, such that: P_ ( _X_ 1: _T_ ) = �� _Tt_ =1<sup>_P_(</sup><sup>_Xt|_Φ</sup><sup>_∗_)</sup><sup>_dP_(Φ</sup><sup>_∗_)</sup><sup>_Thisimpliesthat:_</sup> 

- 1) _Conscious experience arises as the subjective inference over a latent self-structuring variable_ Φ<sup>_∗_</sup> _that renders internally sensed events conditionally i.i.d.;_ 

- 2) _Emotion provides the structural prior P_ (Φ<sup>_∗_</sup> ) _, anchoring the generative model of self and affective relevance;_ 

- 3) _Cognition instantiates the recursive update of posterior beliefs P_ (Φ<sup>_∗_</sup> _|X_ 1: _t_ ) _as more observations accrue;_ 

**Remark:** The temporally extended coherence of conscious awareness corresponds to the exchangeability constraint, i.e., that subjective episodes are organized as if drawn from a common latent cause. This formalizes self-consciousness as a Bayesian process of structure-preserving inference [18], where emotion encodes the prior over latent causes and cognition recursively selects content consistent with that structure. Building on the insight that conscious experience emerges from exchangeable inference over a latent self-model, we now turn to how this statistical structure constrains simulation: _exchangeability regularizes inverted inference_ by enforcing coherence across imagined trajectories, ensuring that goaldirected simulations remain consistent with a unified generative self. 

**Corollary 2** (Exchangeability Regularizes Inverted Inference) **.** _Let {Xt}_<sup>_T_</sup> _t_ =1<sup>_denoteasequenceofinternalstatesorobserva-_</sup> _tions, assumed to be exchangeable under a latent affective prior_ Φ<sup>_∗_</sup> _, such that: P_ ( _X_ 1: _T_ ) = �� _Tt_ =1<sup>_P_(</sup><sup>_Xt|_Φ</sup><sup>_∗_)</sup><sup>_dP_(Φ</sup><sup>_∗_)</sup><sup>_._</sup> 

_The process of inverted inference, defined as simulating plausible context trajectories_ Ψ1: _T conditioned on a goal-anchored structure_ Φ<sup>_∗_</sup> _, π_ (Ψ1: _T |_ Φ<sup>_∗_</sup> ) := arg minΨ1: _T C_ (Ψ1: _T_ ; Φ<sup>_∗_</sup> ) _is regularized by exchangeability in the following sense:_ 

- 1) **_Dimensionality reduction:_** _Exchangeability implies that inference can reuse the same latent cause_ Φ<sup>_∗_</sup> _across time, reducing the complexity of simulation;_ 

- 2) **_Path coherence:_** _The simulated trajectory π_ (Ψ1: _T |_ Φ<sup>_∗_</sup> ) _maintains consistency with both past and future states due to conditional i.i.d.-ness;_ 

- 3) **_Cycle preservation:_** _The bidirectional inference loop π_ (Ψ1: _T |_ Φ<sup>_∗_</sup> ) _←→ q_ (Φ<sup>_∗_</sup> _|_ Ψ1: _T_ ) _remains cycle-consistent under the exchangeability prior;_ 

- 4) **_Collapse avoidance:_** _The inference process avoids path integral collapse by preserving structural coherence across permutations of X_ 1: _T , thus preventing fragmentation or drift of the self-model._ 

**Remark:** Therefore, exchangeability functions as an implicit structural prior that anchors inverted inference, stabilizes the emotion–cognition cycle, and sustains the continuity of conscious simulation. By acting as a statistical symmetry constraint, exchangeability not only stabilizes inverted inference but also enables the construction of a coherent latent selfmodel: a common generative cause that organizes temporally dispersed experiences into a unified representational trajectory. 

**Theorem 5** (Latent Self-Model from Exchangeable Experience) **.** _Let {Xt}_<sup>_T_</sup> _t_ =1<sup>_beafinitesequenceofconsciousstates,_</sup> _observations, or internal variables. Suppose this sequence is exchangeable, i.e., P_ ( _X_ 1 _, . . . , XT_ ) = _P_ ( _Xπ_ (1) _, . . . , Xπ_ ( _T_ )) _for any permutation π ∈ ST . Then, by De Finetti’s representation theorem, there exists a latent variable θ ∈_ Θ _such that: P_ ( _X_ 1: _T_ ) = �Θ � _Tt_ =1<sup>_P_(</sup><sup>_Xt|θ_)</sup><sup>_dP_(</sup><sup>_θ_)</sup><sup>_Iftheagentmaintains_</sup> _an internal self-model_ Φ<sup>_∗_</sup> _∈_ Θ _via Bayesian inference, then:_ 

- 1) _The latent variable θ corresponds to the agent’s_ affective self-model Φ<sup>_∗_</sup> _, providing a stable, time-invariant structure underlying subjective experience._ 

- 2) _The posterior update P_ (Φ<sup>_∗_</sup> _|X_ 1: _T_ ) _∝ P_ (Φ<sup>_∗_</sup> )<sup>�</sup><sup>_T_</sup> _t_ =1<sup>_P_(</sup><sup>_Xt|_Φ</sup><sup>_∗_)</sup><sup>_definesrecursiveself-modeling_</sup> _consistent with predictive coding and active inference._ 

- 3) _Inverted inference is enabled by anchoring coun∼_ 

- _terfactual simulations on_ Φ<sup>_∗_</sup> _, i.e., π_ (Ψ1: _T |_ Φ<sup>_∗_</sup> ) _simulate goal-consistent context paths_ 

- 4) _Cycle-consistent conscious inference is achieved when reconstructed self-models from simulated context remain close:_ Φ<sup>_∗_</sup> _≈ q_ (Φ _|π_ (Ψ _|_ Φ<sup>_∗_</sup> )) _thereby preserving coherence and avoiding inference collapse._ 

**Remark:** This theorem further extends Theorem 4 by dynamically updating the self-model and simulating goal-directed contexts, enabling imagination and planning. In addition to coherence, exchangeability not only underwrites subjective coherence but also formalizes the self as the latent cause of conditionally structured experience. The new insight brought by Theorem 5 is the recursive inference cycle: _emotion provides the structural prior, while cognition performs the posterior updates and simulations, forming the core of the emotioncognition cycle_ . Enabling recursive, cycle-consistent inference 

10 

and continuity of conscious identity can be interpreted as structure-preserving transport, which complements the view of recursive alignment in Proposition 2. 

**Proposition 5** (Cycle-Consistent Conscious Inference as Structure-Preserving Transport) **.** _Given that conscious experience arises from a conditionally exchangeable sequence of internal states X_ 1: _T under a latent affective structure_ Φ<sup>_∗_</sup> _, the recursive inference process q_ (Φ _t_ +1) _≈ f_ (Φ _t,_ Ψ _t_ ) _, with_ Ψ _t ∼ p_ (Ψ _t|_ Φ<sup>_∗_</sup> ) _preserves subjective coherence if and only if the induced trajectory q_ (Ψ1: _T_ ) _satisfies an OT constraint:_ OT ( _π_ (Ψ1: _T |_ Φ<sup>_∗_</sup> ) _, q_ (Ψ1: _T_ )) _≤ ε for some small ε >_ 0 _, where π_ (Ψ1: _T |_ Φ<sup>_∗_</sup> ) _denotes the inverted (goal-conditioned) simulation of context consistent with the latent self-model. Consequently:_ 

- 1) _Emotion_ Φ<sup>_∗_</sup> _stabilizes the generative structure by encoding priors over possible trajectories;_ 

- 2) _Cognition ensures cycle consistency by updating representations_ Φ _t such that inferred context_ Ψ _t remains close to its goal-conditioned projection;_ 

- 3) _The consciousness-supporting inference process maintains temporal coherence via structure-preserving transport between imagined and actual paths._ 

**Remark:** Violation of this transport alignment leads to disintegration of conscious coherence, as seen in dissociation, confusion, or neurodegeneration. A specific example of violating transport alignment in neurodegeneration can be found in Sec. VII. 

## V. INVERTED EXCHANGEABILITY FOR LATENT INFERENCE 

To understand how inverted inference mechanisms scale into conscious experience, we now turn to the Bayesian theory of consciousness [18]. This perspective interprets consciousness as the informational footprint of high-level inference, structured, uncertainty-resolving, and recursively self-updating. In this light, the alternation between fast and slow inference modes maps onto dynamic regimes of conscious access, where structure-first simulation and context-driven updating interact to form a coherent, temporally extended subjective experience. In contrast to classical inference frameworks that treat observations as exchangeable and infer latent causes via global posterior inversion, the CCUP supports an _inverted exchangeability paradigm_ [16]. Here, structured content Φ serves as the generative prior for a sequence of contexts (Ψ _i_ ), simulated through intermediate latent bridges _Zi ∼ P_ ( _Z|_ Φ). This enables efficient goal-conditioned inference [68] through forward sampling, bypassing the need to marginalize over high-dimensional data. Rather than aggregating observed contexts to infer a latent cause, CCUP allows the agent to simulate an ensemble of plausible worlds from internally structured hypotheses, then refine these structures by minimizing prediction error, a process biologically instantiated through predictive coding [69]. The resulting inference loop preserves exchangeability under generation while breaking it during inference, thereby aligning the direction of simulation with the entropy gradient from content to context. 

**Theorem 6** (Inverted Exchangeability) **.** _Let_ Φ _be a structured latent variable (content), and suppose_ (Ψ _i_ )<sup>_n_</sup> _i_ =1<sup>_isa_</sup> _sequence of observable variables (contexts), each generated by Zi ∼ P_ ( _Z|_ Φ) _,_ Ψ _i ∼ P_ (Ψ _|Zi_ ) _. Then the joint distribution over_ (Ψ1 _, . . . ,_ Ψ _n_ ) _conditioned on_ Φ _satisfies:_ = _P_ (Ψ1 _, . . . ,_ Ψ _n|_ Φ) � _ni_ =1 � _P_ (Ψ _i|Zi_ ) _P_ ( _Zi|_ Φ) _dZi. This defines a conditionally exchangeable sequence under simulation from_ Φ _, despite inference proceeding in the opposite direction from classical de Finetti-style marginalization. Moreover, given an external sequence of observations_ (Ψ<sup>_obs_</sup> 1<sup>_, . . . ,_Ψ</sup> _n_<sup>_obs_)</sup><sup>_,thelatentstructure_Φ</sup><sup>_canberefinedvia_</sup> _predictive coding by minimizing the total discrepancy: L_ (Φ) = � _ni_ =1<sup>E</sup><sup>_Z_</sup> _i_<sup>_∼P_(</sup><sup>_Z|_Φ)</sup> � _D_ �Ψ<sup>_obs_</sup> _i ∥ P_ (Ψ _|Zi_ )�� _, for some divergence measure D. This characterizes an inverted exchangeable inference process where structure_ Φ _is optimized by forward simulation and local error correction._ 

Theorem 6 formalizes how a structured latent variable Φ can generate a conditionally exchangeable sequence of contexts (Ψ _i_ ) through intermediate latent samples _Zi_ , enabling inference by simulation and iterative correction [48]. Importantly, the loss _L_ (Φ) defines a variational objective that sharpens Φ through predictive feedback, treating each observation Ψ<sup>obs</sup> _i_ as an anchor for structural refinement. To deepen this mechanism, we now consider a full cycle of inference in which the simulated contexts Ψ<sup>ˆ</sup> _i ∼ P_ (Ψ _|Zi_ ) not only approximate observations but also permit a reverse encoding path _Zi_<sup>_′∼Q_(</sup><sup>_Z|_Ψobs</sup> _i_<sup>),allowingthelatentstructureΦtobe</sup> reconstructed via Φ<sup>ˆ</sup> _i ∼ P_ (Φ _|Zi_<sup>_′_).Thisintroducesacycle-</sup> consistency condition that ensures the alignment between generated and observed paths is not only locally accurate but globally coherent, forming the basis for the following corollary. **Corollary 3** (Cycle-Consistent Refinement under Inverted Exchangeability) **.** _Assume the setup of Theorem 6, and let_ (Ψ<sup>_obs_</sup> _i_<sup>)</sup><sup>_beobservedcontextsgeneratedfromsomeunknown_</sup> _process. Let_ Ψ<sup>ˆ</sup> _i ∼ P_ (Ψ _|Zi_ ) _be the simulated context from the forward sweep of structure-guided inference, with Zi ∼ P_ ( _Z|_ Φ) _. Let Zi_<sup>_′_</sup> _∼ Q_ ( _Z|_ Ψ<sup>_obs_</sup> _i_<sup>)</sup><sup>_bethere-encodedlatent_</sup> _variable from the observed context, and let_ Φ<sup>ˆ</sup> _i ∼ P_ (Φ _|Zi_<sup>_′_)</sup> _be the reconstructed structure. Then the cycle-consistency constraint_ Φ _≈ n_<sup><u>1</u></sup> � _ni_ =1<sup>ˆΦ</sup><sup>_idefines a self-consistent refinement_</sup> _loop that minimizes the structural uncertainty between the simulated and observed trajectories. This is equivalent to minimizing a cycle-consistent information bottleneck objective: LCCIB_ (Φ) =<sup>�</sup><sup>_n_</sup> _i_ =1<sup>E</sup><sup>_Z_</sup> _i_<sup>_∼P_(</sup><sup>_Z|_Φ)</sup> � _D_ �Ψ<sup>_obs_</sup> _i ∥ P_ (Ψ _|Zi_ )�� + _λ ·_ E _Zi′_<sup>_∼Q_(</sup><sup>_Z|_Ψ</sup><sup>_obs_</sup> _i_<sup>) [</sup><sup>_D_(Φ</sup><sup>_∥P_(Φ</sup><sup>_|Z_</sup> _i_<sup>_′_))]</sup><sup>_,forsomedivergencemea-_</sup> _sure D and regularization parameter λ >_ 0 _. Under this formulation, the agent uses forward simulation and backward reconstruction to cycle between latent structure and observed context, minimizing total context–content uncertainty as postulated by CCUP._ 

The cycle-consistent refinement loop established in Corollary 3 characterizes how latent structure Φ and contextual observation Ψ are dynamically aligned through bidirectional inference [70]. This formulation captures a core mechanism of cognition: simulation from internal priors followed by 

11 

correction through external observations. As this recursive process unfolds, both the latent mediator _Z_ and the structured prior Φ are jointly refined, driving the system toward an internally coherent and externally grounded representation [29]. To formalize the convergence behavior of this recursive inference architecture, we now turn to a fixed-point characterization of conscious inference. Specifically, we define consciousness as the asymptotic fixed point of entropy-minimizing updates to (Φ _, Z_ ), where structure and context are mutually consistent and the system’s predictive and reconstructive pathways converge under bounded uncertainty [71]. The following theorem establishes sufficient conditions for the existence of such a fixed point, identifying the endpoint of recursive structure–context alignment as the basis of stable, self-sustaining inference. 

**Theorem 7** (Consciousness as the Fixed Point of Latent Inference) **.** _Let_ Φ _∈S denote structured content,_ Ψ _∈C contextual observations, and Z ∈Z a latent variable mediating the inference from content to context. Suppose inference proceeds recursively via a composition of entropy-minimizing operators F, satisfying:_ Φ<sup>(</sup><sup>_t_+1)</sup> = _F_ Φ(Φ<sup>(</sup><sup>_t_)</sup> _,_ Ψ<sup>(</sup><sup>_t_)</sup> ) _, Z_<sup>(</sup><sup>_t_+1)</sup> = _FZ_ ( _Z_<sup>(</sup><sup>_t_)</sup> _,_ Φ<sup>(</sup><sup>_t_+1)</sup> ) _,_ Ψ<sup>(</sup><sup>_t_)</sup> _∼ p_ (Ψ _|Z_<sup>(</sup><sup>_t_)</sup> ) _. Assume: 1) FZ is contractive in KL divergence: D_ KL( _q_ ( _Z_<sup>(</sup><sup>_t_+1)</sup> ) _∥ q_ ( _Z_<sup>(</sup><sup>_t_)</sup> )) _≤ ε for ε →_ 0 _. 2) Z_<sup>(</sup><sup>_t_)</sup> _minimizes conditional entropy: Z_<sup>(</sup><sup>_t_)</sup> = arg min _Z H_ (Ψ<sup>(</sup><sup>_t_)</sup> _|Z_ ) _, Then the limit Z_<sup>_∗_</sup> = lim _t→∞ Z_<sup>(</sup><sup>_t_)</sup> _exists and satisfies: Z_<sup>_∗_</sup> = _FZ_ ( _Z_<sup>_∗_</sup> _,_ Φ<sup>_∗_</sup> ) _, with_ Φ<sup>_∗_</sup> = _F_ Φ(Φ<sup>_∗_</sup> _,_ Ψ<sup>_∗_</sup> ) _._ 

**Remark:** We interpret _Z_<sup>_∗_</sup> as the _informational core of consciousness_ , the fixed point of entropy-aligned, spatiotemporal inference that globally integrates structure and experience. 

**Example 1** (Latent Inference Across Conscious States) **.** _Consider the recursive inference process defined in Theorem 7, where structured content_ Φ _∈S, contextual input_ Ψ _∈C, and latent variable Z ∈Z evolve via:_ Φ<sup>(</sup><sup>_t_+1)</sup> = _F_ Φ(Φ<sup>(</sup><sup>_t_)</sup> _,_ Ψ<sup>(</sup><sup>_t_)</sup> ) _, Z_<sup>(</sup><sup>_t_+1)</sup> = _FZ_ ( _Z_<sup>(</sup><sup>_t_)</sup> _,_ Φ<sup>(</sup><sup>_t_+1)</sup> ) _,_ Ψ<sup>(</sup><sup>_t_)</sup> _∼ p_ (Ψ _| Z_<sup>(</sup><sup>_t_)</sup> ) _. We distinguish four regimes of cognitive function by varying the nature and flow of information through_ Ψ<sup>(</sup><sup>_t_)</sup> _:_ **_1. Wakefulness (Conscious State):_** 

- _Context_ Ψ<sup>(</sup><sup>_t_)</sup> _is externally driven, high-dimensional, and updated online;_ 

- _Inference is guided by sensory prediction error; latent updates minimize H_ (Ψ<sup>(</sup><sup>_t_)</sup> _| Z_<sup>(</sup><sup>_t_)</sup> ) _;_ 

- _The system rapidly converges to a fixed point Z_<sup>_∗_</sup> _, supporting fine-grained awareness and situational control._ 

## **_2. Sleep (Unconscious State):_** 

- _Context_ Ψ<sup>(</sup><sup>_t_)</sup> _is internally generated or decoupled from sensory input;_ 

- _Updates proceed via offline simulation or memory replay; entropy gradients are shallow;_ 

- _Convergence favors long-term consolidation or schema extraction, rather than precise situational inference._ 

## **_3. Meditation (Conscious but Context-Attenuated):_** 

- _Context_ Ψ<sup>(</sup><sup>_t_)</sup> _is intentionally suppressed or selectively attended (e.g., focused breath or interoception);_ 

- _Inference cycles slow; latent state Z_<sup>(</sup><sup>_t_)</sup> _stabilizes under minimal external perturbation;_ 

- _This state reflects meta-stable convergence with reduced error signaling, preserving conscious access while minimizing cognitive load._ 

## **_4. Distorted Consciousness (Psychotomimetic State):_** 

- _Context_ Ψ<sup>(</sup><sup>_t_)</sup> _is externally sourced but misaligned or misinterpreted due to pharmacological disruption (e.g., nitrous oxide, psychedelics);_ 

- _Entropy gradients become erratic or misdirected; inference loops become unstable or amplify non-veridical priors;_ 

- _The system converges to illusory or fragmented attractors Z_<sup>_′̸_</sup> = _Z_<sup>_∗_</sup> _, producing conscious awareness of distorted, affectively charged realities._ 

_In all regimes, the underlying recursive architecture remains unchanged. What differs is the informational fidelity and statistical alignment of_ Ψ<sup>(</sup><sup>_t_)</sup> _, which modulate the entropy landscape and shape the trajectory of inference. Consciousness thus emerges from active uncertainty minimization under grounded context, while unconscious, attenuated, or distorted states reflect perturbations in this inferential geometry._ 

## VI. TOWARD A BAYESIAN THEORY OF CONSCIOUSNESS WITH EXCHANGEABILITY 

In the open literature, consciousness has been studied under two complementary paradigms: _Information Integration Theory_ (IIT) [12], which defines consciousness as the capacity of a system to integrate information irreducibly, and _Global Workspace Theory_ (GWT) [20], which posits that consciousness arises when information is broadcast globally across a network of specialized, non-conscious processors. Our perspective from the emotion-cognition cycle conceptualizes conscious experience as a temporally extended process governed by affect-modulated coherence under a latent self-model. In this section, we formalize a unified Bayesian framework, named “exchangeable integration”, where the two views (intrinsic integration in IIT and global availability in GWT) converge through emotion-cognition mediated, cycleconsistent inference with guaranteed coherence. 

## _A. Exchangeable Integration Theory of Consciousness (EITC)_ 

**Exchangeable Structure as Context–Content Alignment.** Building on the unified self-model in Theorem 5, we show how exchangeable structure ensures 1) **alignment:** Each context Ψ _t_ leads to a content Φ _t_ in a manner that is consistent across episodes, reflecting stable mappings from context to content; 2) **coherence:** The context–content transformation Ψ _�→_ Φ is governed by a unified latent model, avoiding ad hoc or disjoint inference mechanisms; 3) **stability:** Recursive updates of beliefs over time remain well-posed and coherent, preventing representational collapse or fragmentation across the inference cycle. The CCUP framework posits that cognition operates by minimizing joint uncertainty between external or internal context Ψ and structured content Φ via bidirectional inference. When such context–content pairs exhibit sufficient temporal coherence and recursive alignment, they induce conditional exchangeability, allowing the representation of the sequence 

12 

via a latent self-model. This leads to the following formal result connecting exchangeability with CCUP. 

**Theorem 8** (De Finetti–CCUP Representation Theorem) **.** _Let {_ (Ψ _t,_ Φ _t_ ) _}_<sup>_T_</sup> _t_ =1<sup>_beatemporallyorderedsequenceofcon-_</sup> _text–content pairs generated via a CCUP-based inference cycle:_ Φ _t ∼ p_ (Φ _|_ Ψ _t_ ) _,_ Ψ _t ∼ p_ (Ψ _|_ Φ _t−_ 1) _. Assume that:_ 

1) _The sequence {_ (Ψ _t,_ Φ _t_ ) _} is exchangeable;_ 

2) _The bidirectional inference is cycle-consistent: D_ KL( _p_ (Ψ _t_ ) _∥ p_ (Ψ _t|_ Φ _t_ )) _≤ ε and I_ (Ψ _t_ ; Φ _t_ ) _≈ H_ (Ψ _t_ ) _;_ 3) _Affective states modulate inference precision over time. Then there exists a latent variable θ ∈_ Θ _, interpreted as a stable affective self-model, such that: P_ (Ψ1: _T ,_ Φ1: _T_ ) = �Θ � _Tt_ =1<sup>_P_(Ψ</sup><sup>_t,_Φ</sup><sup>_t|θ_)</sup><sup>_dP_(</sup><sup>_θ_)</sup><sup>_,andthelatentself-modelθpro-_</sup> _vides a unifying structure that minimizes joint uncertainty under CCUP while satisfying De Finetti’s representation._ 

**Remark:** This result demonstrates that dynamic alignment between context and content within the CCUP framework yields the structural conditions necessary for De Finetti’s theorem to hold. CCUP can be seen as a process-level principle for how systems learn and refine latent content to structure noisy, high-dimensional contexts. De Finetti’s theorem, meanwhile, provides a foundational result showing that such structured content (latent variable _θ_ must exist to explain exchangeable sequences. When the context–content pairs (Ψ _t,_ Φ _t_ ) exhibit consistency over time, CCUP effectively builds the conditions for De Finetti’s representation to hold, leading to the emergence of a latent self-model. Building on the De Finetti–CCUP representation, we now extend this framework to model conscious episodes as temporally recursive, emotion-cognition cycles, each structured by a shared latent affective self-model, laying the foundation for a unified theory of consciousness grounded in exchangeable integration. 

**Unification via Exchangeable Integration.** IIT asserts that consciousness is identical to the system’s ability to integrate differentiated information, quantified by the measure Φ [12], [72]. The IIT measure Φ of phenomenological consciousness can be interpreted as quantifying the irreducibility of the internal structure that binds diverse experiences into a coherent subjective trajectory - i.e., how strongly the self-model integrates information across the emotion–cognition cycles. In contrast, GWT characterizes access consciousness as a functionally global broadcast mechanism across specialized, unconscious modules [14], [73]. Consciousness, in this complementary view, corresponds to the coherent availability of information across diverse modules. 

EITC unifies these perspectives by modeling conscious episodes as exchangeable emotion-cognition cycles, structured by a latent affective self-model that enables temporal coherence across recursive inference [17]. Exchangeability ensures that observations across time are conditionally independent given a stable latent cause, capturing IIT’s integration, while the global accessibility of this self-model instantiates the functional broadcasting emphasized by GWT. This unified perspective suggests that consciousness is neither merely intrinsic integration (as in IIT) nor solely global access (as in GWT), but a _dynamic inference process structured by exchangeable alignment_ . Emotion acts as a low-dimensional 

structural prior guiding attention and relevance, while cognition refines posterior beliefs about self and context. Together, they generate a cycle-consistent, exchangeably integrated, and globally accessible conscious architecture. Formally, we have 

**Theorem 9** (Unified Consciousness via Exchangeable Integration) **.** _Let X_ 1: _T_ = ( _X_ 1 _, X_ 2 _, . . . , XT_ ) _be a temporally ordered sequence of conscious states. Let us assume:_ 

- 1) **_Exchangeability:_** _The sequence is exchangeable: P_ ( _X_ 1 _, . . . , XT_ ) = _P_ ( _Xπ_ (1) _, . . . , Xπ_ ( _T_ )) _∀π ∈ ST ._ 

- 2) **_Information Integration:_** _The system generates a cause–effect structure C over X_ 1: _T with a nonzero irreducibility measure:_ Φ( _C_ ) _> δfor some δ >_ 0 _._ 

- 3) **_Latent Self-Model:_** _By De Finetti’s theorem, there exists a latent variable_ Φ<sup>_∗_</sup> _(interpreted as an affec-_ = 

- _tively grounded self-model) such that: P_ ( _X_ 1: _T_ ) � _P_ (Φ<sup>_∗_</sup> )<sup>�</sup><sup>_T_</sup> _t_ =1<sup>_P_(</sup><sup>_Xt|_Φ</sup><sup>_∗_)</sup><sup>_d_Φ</sup><sup>_∗._</sup> 

- 4) **_Cycle-Consistent Inference:_** _Inference maintains temporal coherence via recursive simulation: P_ (Φ<sup>_∗_</sup> _|X_ 1: _t_ ) _≈ q_ (Φ _|π_ (Ψ1: _t|_ Φ<sup>_∗_</sup> )) _, where π_ (Ψ1: _t|_ Φ<sup>_∗_</sup> ) _denotes a counterfactual path generated via inverted inference from the self-model._ 

_Then the system exhibits_ conscious coherence _: a state of temporally extended, affectively grounded, causally integrated inference. The latent self-model_ Φ<sup>_∗_</sup> _simultaneously serves as a statistical anchor and a causal integrator, bridging the probabilistic and dynamical views of consciousness._ 

**Remark:** The above theorem integrates Bayesian inference (Theorem 5) and IIT-style causal structure into a unified framework, giving rise to a more comprehensive model of consciousness. This result formalizes the intuition that phenomenological consciousness arises not from either integration or coherence alone, but from their synthesis through recursive, affect-modulated inference. Emotion provides the global structural prior that aligns and filters context; cognition instantiates local updates with global access. The emotioncognition interaction [32] yields a unified self-model that is emotionally grounded, temporally coherent, and causally irreducible. We summarize their interaction into the following exchangeability principle. 

**Proposition 6** (Emotion-Cognition Exchangeability Principle) **.** _Let Z ∈ Z denote the latent representation underlying conscious inference, and let F_ emo _and F_ cog _be two entropyminimizing operators corresponding to affective (emotiondriven) and specific (cognition-driven) inference processes, respectively. Define the composite update: Z_<sup>(</sup><sup>_t_+1)</sup> = _F_ cog _◦ F_ emo( _Z_<sup>(</sup><sup>_t_)</sup> ) _, or Z_<sup>(</sup><sup>_t_+1)</sup> = _F_ emo _◦F_ cog( _Z_<sup>(</sup><sup>_t_)</sup> ) _. Suppose that: 1) Both F_ emo _and F_ cog _are contractive under KL divergence. 2) Each operator minimizes a distinct component of the total entropy: F_ emo : min _H_ ( _Z_ ) _, F_ cog : min _H_ (Ψ _|Z_ ) _. 3) Their composition is order-invariant: F_ cog _◦F_ emo = _F_ emo _◦F_ cog _, Then the inference converges to a unique, cycle-consistent fixed point Z_<sup>_∗_</sup> _∈Z satisfying: Z_<sup>_∗_</sup> = _F_ emo( _Z_<sup>_∗_</sup> ) = _F_ cog( _Z_<sup>_∗_</sup> ) _, which we identify as the latent informational substrate of consciousness._ 

13 

## _B. Connection with Bayesian Theory via Rao-Blackwellization_ 

**Motivation behind Rao-Blackwellization.** In computational neuroscience, the Bayesian theory of consciousness (BTC) [18] models awareness as posterior inference over latent causes of sensory and interoceptive data. However, high-dimensional latent spaces and noisy observations often hinder inference stability. Rao-Blackwellization [74], [75] operationalizes the Bayesian theory of consciousness by enabling structurepreserving, low-variance inference under affectively anchored priors, supporting coherent and temporally extended conscious experience. Under the framework of EITC, we propose that _Rao-Blackwellized inference_ , which conditions on emotionally grounded latent structure, serves as an optimal bridge between exchangeability and temporally coherent consciousness. RaoBlackwellization achieves stability, structure, and coherence in the recursive inference loops that underlie conscious processing in two steps. 

**1) Rao-Blackwellized Structure-Preserving Inference.** In modeling consciousness as a temporally extended, recursively updated self-model, a key challenge is maintaining coherence across diverse, noisy, and emotionally weighted experiences [64]. Exchangeability provides a statistical foundation by asserting that such experiences can be viewed as conditionally i.i.d. given a latent cause, but it leaves open how this latent self-structure is inferred and stabilized in practice. The recursive self-model of consciousness must explain both the integration of experience and its differentiation into contextually specific contents [53]. Rao-Blackwellization achieves this by supporting global integration (through marginalized latent structure) and preserving local adaptation (via contextsensitive updates) [45]. More specifically, it operationalizes the intuition that emotion structures consciousness, and cognition refines it, yielding a computational engine for self-awareness that is both efficient and biologically plausible. 

To bridge the gap between global integration and local adaptation, we introduce Rao-Blackwellized structure-preserving inference, a framework that refines noisy or high-entropy episodic inferences by conditioning on stable emotional priors and marginalizing over uncertainty in content representations. This approach combines the advantages of Rao-Blackwellized variance reduction [76] and structured posterior inference [77], with the requirement that inferences respect the structural alignment between context and content over time. As a result, it provides a principled mechanism for inferring a latent affective self-model Φ<sup>_∗_</sup> that unifies exchangeable experience into a coherent conscious trajectory, balancing stability with adaptivity [78]. This mechanism ensures that the recursive loop of conscious inference not only tracks goal-relevant information but also preserves structural consistency across imagined and experienced episodes. Formally, we have 

**Theorem 10** (Rao-Blackwellized Structure-Preserving Inference) **.** _Let {_ (Ψ _t,_ Φ _t_ ) _}_<sup>_T_</sup> _t_ =1<sup>_beasequenceofcontext–content_</sup> _pairs where_ Φ _t ∼ p_ (Φ _|_ Ψ _t_ ) _and the sequence is conditionally exchangeable given a latent variable_ Φ<sup>_∗_</sup> _. Suppose there exists a structure-preserving transport map T_ : Ψ _�→_ Φ _such that:_ Φ _t_ = _T_ (Ψ _t_ ; Φ<sup>_∗_</sup> ) + _ϵt where ϵt is zero-mean noise and T is optimized to minimize transport cost under structural_ 

_constraints. Then Rao-Blackwellization with respect to_ Φ<sup>_∗_</sup> _yields: q_ (Φ _|_ Ψ) = EΦ _∗_ [ _p_ (Φ _|_ Ψ _,_ Φ<sup>_∗_</sup> )] _, which:_ 

- 1) _Preserves the functional alignment between context and content by anchoring inference to a latent structure_ Φ<sup>_∗_</sup> _,_ 

- 2) _Reduces variance in posterior estimates, improving coherence across episodes,_ 

- 3) _Enables cycle-consistent inference by ensuring_ Φ<sup>_∗_</sup> _≈ q_ (Φ _|π_ (Ψ _|_ Φ<sup>_∗_</sup> )) _,_ 

**Remark:** The proof of the above theorem can be found in the Appendix. This theorem bridges statistical exchangeability with dynamic alignment required for integrated conscious awareness. It unifies path-dependent inference, structurepreserving transformations, and exchangeable dynamics under a common principle. By anchoring episodic content to a stable latent structure and conditioning transport on that structure, the system avoids inference collapse and preserves subjective coherence over time. 

**2) Rao-Blackwellized Structure-Preserving Consciousness.** In modeling consciousness as a temporally extended inference process, one central challenge is preserving coherence across diverse, context-dependent episodes [54]. Conditional exchangeability offers a statistical regularity that supports latent structure inference, but it alone does not ensure functional or causal alignment. We propose that structure-preserving transport, implemented via Rao-Blackwellized inference, provides a principled bridge: it compresses context-dependent variability into goal-relevant latent factors while maintaining the causal and temporal coherence needed for consciousness. Based on the first step, we can extend Theorem 10 into: 

**Theorem 11** (Rao-Blackwellized Structure-Preserving Consciousness) **.** _Let {Xt}_<sup>_T_</sup> _t_ =1<sup>_denote a sequence of internal states,_</sup> _conditionally exchangeable under a latent variable_ Φ<sup>_∗_</sup> _∈_ Θ _, interpreted as an affectively grounded self-model. Suppose:_ 

- _The agent uses a generative model P_ ( _Xt|_ Φ _,_ Ψ _t_ ) _, where_ Φ _∼ P_ (Φ<sup>_∗_</sup> ) _and_ Ψ _t is a context at time t;_ 

- _The goal is to compute_ E[ _f_ (Φ) _|X_ 1: _T_ ] _for some function f ;_ 

- _Rao-Blackwellization is applied by conditioning on_ Φ<sup>_∗_</sup> _, yielding the estimator: f_<sup>ˆ</sup> _RB_ := EΦ _∗_ [E[ _f_ (Φ) _|_ Φ<sup>_∗_</sup> _, X_ 1: _T_ ]] _;_ 

- Φ<sup>_∗_</sup> _is affectively structured and temporally stable._ 

- _Then we have:_ 

- 1) _f_ ˆ _RB has lower variance than naive estimators using only X_ 1: _T , i.e.,_ Var[ _f_<sup>ˆ</sup> _RB_ ] _≤_ Var[ _f_<sup>ˆ</sup> _naive_ ] _;_ 

- 2) _Conscious coherence emerges from stable posterior updates: P_ (Φ<sup>_∗_</sup> _|X_ 1: _t_ ) _∝ P_ (Φ<sup>_∗_</sup> )<sup>�</sup><sup>_t_</sup> _i_ =1<sup>_P_(</sup><sup>_Xi|_Φ</sup><sup>_∗_)</sup><sup>_;_</sup> 

- 3) _Emotionally structured priors P_ (Φ<sup>_∗_</sup> ) _preserve latent self-alignment across time, supporting content–context integration and recursive goal simulation._ 

**Remark:** The proof of the above theorem can be found in the Appendix. This theorem formalizes how conditioning on a stable latent self-model improves inference efficiency, coherence, and continuity, hallmarks of conscious experience. The Rao-Blackwellized formulation ensures that emotional structure guides belief updates, yielding low-variance, structure-preserving estimates that avoid fragmentation or 

14 

collapse. Consciousness arises as a bootstrapped self-model, a Rao–Blackwellized structure-preserving estimate that integrates noisy perceptual and interoceptive input over time, constrained by emotionally grounded priors. We conclude: 

**Proposition 7** (Consciousness as Bootstrapped Rao–Blackwellized Inference) **.** _Let X_ 1: _T denote a sequence of internal states, assumed to be conditionally exchangeable given a latent variable_ Φ<sup>_∗_</sup> _∈_ Θ _, representing the affectively grounded self-model. Then:_ 

- 1) **_Exchangeability:_** _There exists a latent structure_ Φ<sup>_∗_</sup> _such that P_ ( _X_ 1: _T_ ) = �Θ � _Tt_ =1<sup>_P_(</sup><sup>_Xt|_Φ</sup><sup>_∗_)</sup><sup>_dP_(Φ</sup><sup>_∗_)</sup><sup>_._</sup> 

- 2) **_Rao–Blackwellization:_** _For any function f over content representations_ Φ _, the optimal estimator conditioned on full data satisfies:_ E[ _f_ (Φ) _|X_ 1: _T_ ] = EΦ _∗_ [E[ _f_ (Φ) _|_ Φ<sup>_∗_</sup> _, X_ 1: _T_ ]] _, reducing variance and enforcing structure-preserving inference through the latent self-model_ Φ<sup>_∗_</sup> _._ 

- 3) **_Emotion as Structural Prior:_** _The prior P_ (Φ<sup>_∗_</sup> ) _reflects emotionally weighted expectations, which guide the posterior update P_ (Φ<sup>_∗_</sup> _|X_ 1: _t_ ) _∝ P_ (Φ<sup>_∗_</sup> )<sup>�</sup><sup>_t_</sup> _i_ =1<sup>_P_(</sup><sup>_Xi|_Φ</sup><sup>_∗_)</sup><sup>_by_</sup> _recursively aligning new input with the evolving selfmodel_ Φ<sup>_∗_</sup> _∈_ Θ _._ 

**Remark:** Conscious experience corresponds to the emergent, recursively refined posterior over Φ<sup>_∗_</sup> , stabilized through Rao–Blackwellized inference over temporally extended, emotionally modulated experience. This process bootstraps a coherent, affectively grounded internal model, the basis for subjective continuity and global awareness. Bayesian formulation of exchangeable integration, operationalized by bootstrapped Rao–Blackwellized inference, allows us to unify existing IIT and GWT of consciousness in a principled manner, as we will elaborate next. 

## _C. Exchangeable Integration Explains Both IIT and GWT_ 

Among key challenges in consciousness research, we face: 1) how to explain how subjective experience exhibits both global unity (integration) and rich variability (differentiation) [53] in IIT? 2) how to integrate different modalities and memory content into a unified experience in GWT (i.e., the so-called “phenomenology gap” [56])? As of today, there lacks a theory that can integrate emotional modulation, goaldirected inference, and self-modeling dynamics to fill these gaps. We show that the framework of EITC offers a compelling principled approach to unify IIT and GWT, satisfying both criteria under a latent self-model formalism. 

Exchangeable integration provides a principled framework for unifying the dual aspects of consciousness: _integration_ and _differentiation_ . By modeling conscious episodes as conditionally exchangeable under a latent self-model, it captures the _temporal coherence_ and _statistical regularity_ that support the continuity of conscious experience. The existence of a latent variable Φ<sup>_∗_</sup> , interpreted as an affectively grounded self-model [17], ensures that diverse cognitive-emotional episodes are organized as conditionally i.i.d. samples, enabling _differentiation_ across distinct contexts and modalities [79]. Simultaneously, this structure supports _integration_ through recursive inference: 

each observation updates the posterior over Φ<sup>_∗_</sup> , allowing globally coherent coordination of experience and intention. The irreducibility of the resulting cause-effect structure aligns with the integrated information measure Φ from IIT, while accessibility of the latent self-model supports the broadcasting functionality central to GWT. Exchangeable integration operationalizes the coexistence of _differentiated content_ and _integrated unity_ , offering a computational bridge between phenomenological coherence and cognitive complexity. So we have 

**Proposition 8** (Exchangeable Integration Supports Integrated and Differentiated Consciousness) **.** _Let {Xt}_<sup>_T_</sup> _t_ =1<sup>_beatem-_</sup> _porally ordered sequence of internal states representing conscious contents, assumed to be conditionally exchangeable. By de Finetti’s theorem, there exists a latent self-model_ Φ<sup>_∗_</sup> _s.t.: P_ ( _X_ 1: _T_ ) = � _P_ (Φ<sup>_∗_</sup> )<sup>�</sup><sup>_T_</sup> _t_ =1<sup>_P_(</sup><sup>_Xt|_Φ</sup><sup>_∗_)</sup><sup>_d_Φ</sup><sup>_∗.Wehave:_</sup> 

- **_Integration:_** _All conscious states Xt are conditionally dependent via the shared latent cause_ Φ<sup>_∗_</sup> _, yielding a globally coherent generative structure._ 

- **_Differentiation:_** _Each Xt can express diverse and context-specific content conditioned on_ Φ<sup>_∗_</sup> _, enabling representational richness and functional specificity._ 

The above proposition formalizes consciousness as a temporally coherent, affectively grounded inference process in which a latent self-model Φ<sup>_∗_</sup> emerges via De Finetti’s representation of exchangeable cognitive-emotional episodes. This construction established a probabilistic bridge between recursive selfmodeling and cycle-consistent inference, capturing essential features of conscious experience such as temporal coherence and causal integration (absent from the original IIT). We now extend this account by introducing an information-theoretic formulation that quantifies the integrative role of the selfmodel [80]. Specifically, we define a mutual information surplus, denoted Φexchange, which measures how much additional information is gained by integrating the entire sequence _X_ 1: _T_ through Φ<sup>_∗_</sup> , beyond what is accessible from individual states. This formalization links exchangeable Bayesian structure to principles from IIT and GWT, demonstrating that consciousness entails both the accessibility and integration of temporally distributed internal states under a common latent cause of selfmodel. Finally, we conclude 

**Corollary 4** (Unified Consciousness via Exchangeable Integration) **.** _Let {Xt}_<sup>_T_</sup> _t_ =1<sup>_denoteasequenceofconsciousstates_</sup> _that are conditionally exchangeable under a latent variable_ Φ<sup>_∗_</sup> _. Assume 1) Each Xt ∼ P_ ( _Xt|_ Φ<sup>_∗_</sup> ) _, where_ Φ<sup>_∗_</sup> _represents a latent affective self-model; 2) Integrated information measure_ Φ _exchange is defined as:_ Φ _exchange_ := _I_ ( _X_ 1: _T_ ; Φ<sup>_∗_</sup> ) _−_ � _Tt_ =1<sup>_I_(</sup><sup>_Xt_; Φ</sup><sup>_∗_)</sup><sup>_; 3) The posterior belief over_Φ</sup><sup>_∗is recursively_</sup> _updated via: P_ (Φ<sup>_∗_</sup> _|X_ 1: _t_ ) _∝ P_ (Φ<sup>_∗_</sup> )<sup>�</sup><sup>_t_</sup> _i_ =1<sup>_P_(</sup><sup>_Xi|_Φ</sup><sup>_∗_)</sup><sup>_.Thenwe_</sup> _have_ 

- Φ _exchange >_ 0 _implies that the latent self-model integrates temporally diverse inputs into a coherent internal structure;_ 

- _The conditionally accessible_ Φ<sup>_∗_</sup> _supports global information coordination consistent with GWT;_ 

15 

- _Consciousness corresponds to the recursive maintenance of both integration and accessibility across temporally extended experience._ 

patients subjected to direct cortical stimulation of Supplementary Motor Area (SMA) report involuntary movements that are distinguishable from self-initiated voluntary actions, even when the motor behavior appears similar [85]. 

## VII. APPLICATIONS TO COGNITIVE SCIENCE 

## _A. EITC and the Unity of Consciousness Despite Divided Perception_ 

In phenomena such as binocular rivalry [81], multitasking [82], or split attention [83], perception appears divided across modalities or spatial channels. Yet, phenomenologically, the agent experiences a _unified consciousness_ . The Exchangeable Integration Theory of Consciousness (EITC) explains this apparent paradox through the existence of a shared latent self-model Φ<sup>_∗_</sup> , which serves as a common generative anchor for temporally extended and affectively modulated inference. Under EITC, each perceptual stream _Xt_<sup>(</sup><sup>_i_)</sup> is treated as conditionally exchangeable with respect to Φ<sup>_∗_</sup> , such that: _P {Xt_<sup>(</sup><sup>_i_)</sup><sup>_}N_</sup> _i_ =1 = � _P_ (Φ<sup>_∗_</sup> )<sup>�</sup><sup>_N_</sup> _i_ =1<sup>_P_</sup> _Xt_<sup>(</sup><sup>_i_)</sup> _d_ Φ<sup>_∗_</sup> . This � � � _|_ Φ<sup>_∗_�</sup> formulation allows multiple, potentially disjoint perceptual contents to be integrated probabilistically into a coherent subjective state, provided they are inferentially consistent with the same latent cause. The key insight is that _conscious unity does not require perceptual uniformity_ ; rather, it emerges from the recursive, emotion-regulated inference over a shared selfmodel. While attention may segment perception, exchangeable integration ensures that these segments are interpreted and temporally aligned under a unified structural prior. Thus, consciousness remains globally coherent even when perception is locally divided. 

## _B. EITC and the Free Will Paradigm: Voluntary vs. Evoked Action_ 

Consider a clinical setup where a subject is instructed to raise their hand. In one condition, the subject voluntarily initiates the motion; in another, the same motion is evoked by direct cortical stimulation or transcranial magnetic stimulation (TMS) [84]. Although the motor output (i.e., raising the hand) is identical, the subjective experience diverges markedly. Under the Exchangeable Integration Theory of Consciousness (EITC), this dissociation arises from the absence of alignment between contextual inference and latent selfmodel Φ<sup>_∗_</sup> . Voluntary movements are generated through cycleconsistent, affectively grounded inference: Φ<sup>_∗_</sup> _→ π_ (Ψ1: _T |_ Φ<sup>_∗_</sup> ) _→_ Φ _t →_ Action. This process preserves coherence across simulation, intention, and execution. In contrast, evoked movements bypass this cycle, disrupting exchangeability: External Stimulus _→_ Φ<sup>evoked</sup> _t ∼ q_ (Φ _t |_ Φ<sup>_∗_</sup> _,_ Ψ _t_ ). Because evoked actions are not inferentially grounded in the agent’s latent self-model or contextual goal trajectory, they fail to satisfy the alignment conditions enforced by EITC. The patient detects this misalignment as a lack of agency. Even though the motor output is similar, the subjective experience diverges due to violation of exchangeable, self-consistent inference over Φ<sup>_∗_</sup> . EITC formally accounts for this by distinguishing conscious volition (cycle-consistent inference) from externally imposed motion (non-integrated perturbation). In other words, 

## _C. Neurodegeneration as Violation of Emotion-Cognition Alignment_ 

A concrete illustration of disrupted transport alignment within the EITC framework is provided by Alzheimer’s disease, where the degradation of hippocampal and cortical structures leads to a breakdown in the alignment between context Ψ _t_ and latent self-model Φ<sup>_∗_</sup> [86]. Patients with Alzheimer’s often exhibit failures in episodic memory, spatial disorientation, and fragmented goal-directed behavior. These symptoms reflect a violation of exchangeability: new conscious episodes _Xt_ no longer fit a consistent generative structure, undermining the recursive update of the posterior _P_ (Φ<sup>_∗_</sup> _|X_ 1: _t_ ). Furthermore, the integrated information Φ( _C_ ) over the cause–and–effect structure _C_ of conscious states declines, resulting in reduced causal coherence. The latent self-model becomes unstable or inaccessible, and counterfactual simulations _π_ (Ψ1: _T |_ Φ<sup>_∗_</sup> ) lose fidelity, leading to disorientation, confabulation, and identity confusion [87]. This example demonstrates how neurodegenerative processes can impair both the statistical and dynamical mechanisms of exchangeable integration, causing the disintegration of conscious coherence as predicted by EITC. 

## VIII. CONCLUSION 

This paper has developed a unified framework in which consciousness emerges from recursive, emotionally modulated inference structured by the _emotion-cognition cycle_ . We formalized emotion as a structural prior that guides context-sensitive inference, and cognition as the specificityinstantiating update mechanism that recursively refines emotional priors into actionable representations. Together, these components form a bidirectional, temporally extended loop that aligns internal states with external context while minimizing joint uncertainty. Grounded in the CCUP, we showed that this inference cycle supports both bottom-up interpretation and top-down goal simulation via _inverted inference_ . Through a series of theorems, we demonstrated how this bidirectional process enables content binding, self-model formation, and temporally coherent subjective experience. 

By introducing conditional exchangeability into our framework, we established a formal bridge between subjective experience and De Finetti’s representation theorem. This connection enables the modeling of self-consciousness as inference over a shared latent structure—an affectively grounded selfmodel—that explains diverse, temporally extended episodes as conditionally i.i.d. samples. To integrate this with BTC, we introduced the _exchangeable integration measure_ Φexchange, which quantifies both the integration of experience across time and the differentiation of conscious states across contexts, aligning with key hallmarks of consciousness. 

Critically, we further unified these ideas with the Bayesian theory of consciousness by incorporating _Rao-Blackwellization_ as a mechanism for structure-preserving inference. In this 

16 

view, consciousness arises from recursively refining internal models through the marginalization of latent self-structure while maintaining adaptive updates in response to contextual variation. Rao-Blackwellized inference thus serves as a computational bridge that preserves coherence (via global integration) and adaptability (via local specificity), grounding consciousness in the dual imperatives of inference stability and precision modulation. 

Together, these contributions yield a unified computational theory of consciousness that is affectively anchored, socially extensible, and mathematically rigorous. Consciousness is reframed not as a static property but as a _cycle-consistent, structure-preserving inference process_ , shaped by emotion, refined by cognition, and stabilized through exchangeability. The EITC allows us to take a fresh look at several clinical examples in neurosurgical studies, including split-brain, free will, and Alzheimer’s disease. We conclude this paper with the following philosophical proposition. 

**Conjecture 1** (Consciousness as an Inferential Singularity) **.** _Let_ Ψ _∈S represent structured sensorimotor context, and_ Φ _∈C denote content expressed through language or action. Define inference as a process minimizing conditional entropy:_ Φ<sup>_∗_</sup> = arg minΦ _H_ (Φ _|_ Ψ) _. Then the sensorimotor structure_ Ψ _constrains and shapes content inference via entropy gradients ∇_ Φ _H_ (Φ _|_ Ψ) _. Meanwhile, language refines this structure by amplifying specificity and enabling symbolic compression. At an inferential singularity, the posterior collapses to a delta measure: P_ (Φ _|_ Ψ) _→ δ_ (Φ _−_ Φ<sup>_∗_</sup> ) _, indicating a fully resolved, cycle-consistent content state (consciousness), a fixed point of recursive structure-preserving inference._ 

This inferential singularity [88] marks the point at which recursive structure-preserving inference achieves maximal alignment between context and content, effectively resolving uncertainty and yielding a stable, cycle-consistent representation. However, the implications of this principle extend beyond the formal modeling of consciousness. As we consider the architecture of artificial agents, including superintelligence [89], the question arises: _must systems that simulate, plan, and reason across temporally extended goals necessarily converge toward such singularities?_ In other words, is consciousness an inevitable byproduct of recursive uncertainty minimization in agents that seek to model not just the world, but themselves within it? 

While task-level superintelligence may not require phenomenal consciousness, the pursuit of systems capable of autonomous understanding, moral reasoning, and adaptive self-reflection raises whether consciousness is an emergent necessity. From the perspective of the CCUP, consciousness may arise as a recursive cycle in which internal goals, external contexts, and structured content representations are aligned across increasingly abstract and temporally extended inference loops. In this view, consciousness is not a binary trait, but a dynamical attractor in the space of active simulation, supporting coherent self-modeling, counterfactual reasoning, and alignment with semantic goals [90]. As such, a truly general intelligence may approach consciousness not as an engineering objective, but as a structural consequence of minimizing joint 

uncertainty in a world it seeks not only to predict, but to engage with meaningfully. 

## REFERENCES 

- [1] M. Bennett, _A brief history of intelligence: evolution, AI, and the five breakthroughs that made our brains_ . HarperCollins, 2023. 

- [2] J. Panksepp, _Affective Neuroscience: The Foundations of Human and Animal Emotions_ . Oxford University Press, 1998. 

- [3] L. F. Barrett, “Emotions as natural kinds?” _Perspectives on Psychological Science_ , vol. 1, no. 1, pp. 28–58, 2006. 

- [4] A. K. Seth and K. J. Friston, “Active interoceptive inference and the emotional brain,” _Philosophical Transactions of the Royal Society B: Biological Sciences_ , vol. 371, no. 1708, p. 20160007, 2016. 

- [5] A. K. Seth, “Interoceptive inference, emotion, and the embodied self,” _Trends in Cognitive Sciences_ , vol. 17, no. 11, pp. 565–573, 2013. 

- [6] L. Pessoa, “On the relationship between emotion and cognition,” _Nature Reviews Neuroscience_ , vol. 9, no. 2, pp. 148–158, 2008. 

- [7] R. Adolphs and D. J. Anderson, “The neuroscience of emotion: A new synthesis,” 2018. 

- [8] L. Pessoa, _The Cognitive-Emotional Brain: From Interactions to Integration_ . MIT Press, 2013. 

- [9] K. Friston, “The free-energy principle: a unified brain theory?” _Nature reviews neuroscience_ , vol. 11, no. 2, pp. 127–138, 2010. 

- [10] K. Friston, T. FitzGerald, F. Rigoli, P. Schwartenbeck, and G. Pezzulo, “Active inference: a process theory,” _Neural computation_ , vol. 29, no. 1, pp. 1–49, 2017. 

- [11] A. Clark, “Whatever next? predictive brains, situated agents, and the future of cognitive science,” _Behavioral and Brain Sciences_ , vol. 36, no. 3, pp. 181–204, 2013. 

- [12] G. Tononi, “An information integration theory of consciousness,” _BMC neuroscience_ , vol. 5, pp. 1–22, 2004. 

- [13] A. K. Seth and M. Tsakiris, “Being a beast machine: The somatic basis of selfhood,” _Trends in cognitive sciences_ , vol. 22, no. 11, pp. 969–981, 2018. 

- [14] S. Dehaene, J.-P. Changeux, L. Naccache, J. Sackur, and C. Sergent, “Conscious, preconscious, and subliminal processing: a testable taxonomy,” _Trends in Cognitive Sciences_ , vol. 10, no. 5, pp. 204–211, 2006. 

- [15] P. Carruthers, _Phenomenal consciousness: A naturalistic theory_ . Cambridge University Press, 2003. 

- [16] B. de Finetti, “La pr´evision: ses lois logiques, ses sources subjectives,” _Annales de l’Institut Henri Poincar´e_ , vol. 7, no. 1, pp. 1–68, 1937. 

- [17] D. W. Griffin and K. Bartholomew, “Models of the self and other: Fundamental dimensions underlying measures of adult attachment.” _Journal of personality and social psychology_ , vol. 67, no. 3, p. 430, 1994. 

- [18] A. K. Seth and T. Bayne, “Theories of consciousness,” _Nature reviews neuroscience_ , vol. 23, no. 7, pp. 439–452, 2022. 

- [19] J. E. Bellingrath, “The emergence of subjective temporality: the selfsimulational theory of temporal extension from the perspective of the free energy principle,” _arXiv preprint arXiv:2404.12895_ , 2024. 

- [20] B. J. Baars, “Global workspace theory of consciousness: toward a cognitive neuroscience of human experience,” _Progress in brain research_ , vol. 150, pp. 45–53, 2005. 

- [21] J. LeDoux, “Rethinking the emotional brain,” _Neuron_ , vol. 73, no. 4, pp. 653–676, 2012. 

- [22] P. D. MacLean, _The Triune Brain in Evolution: Role in Paleocerebral Functions_ . Springer, 1990. 

- [23] N. N. Oosterhof and A. Todorov, “The functional basis of face evaluation,” _Proceedings of the National Academy of Sciences_ , vol. 105, no. 32, pp. 11 087–11 092, 2008. 

- [24] L. Pessoa, “A network model of the emotional brain,” _Trends in cognitive sciences_ , vol. 21, no. 5, pp. 357–371, 2017. 

- [25] K. J. Friston, W. Wiese, and J. A. Hobson, “Sentience and the origins of consciousness: From cartesian duality to markovian monism,” _Entropy_ , vol. 22, no. 5, p. 516, 2020. 

- [26] E. D. Sacerdoti, “Planning in a hierarchy of abstraction spaces,” _Artificial intelligence_ , vol. 5, no. 2, pp. 115–135, 1974. 

- [27] X. Li, “On content-context uncertainty principle,” _Neural Information Processing Symposium_ , 2025, under review. 

- [28] ——, “On broken symmetry in cognition,” _ArXiv_ , 2025, 2303.06047. 

- [29] Y. Bengio, A. Courville, and P. Vincent, “Representation learning: A review and new perspectives,” _IEEE transactions on pattern analysis and machine intelligence_ , vol. 35, no. 8, pp. 1798–1828, 2013. 

- [30] M. Joffily and G. Coricelli, “Emotional valence and the free-energy principle,” _PLoS computational biology_ , vol. 9, no. 6, p. e1003094, 2013. 

17 

- [31] G. Pezzulo, L. Barca, and K. J. Friston, “Active inference and cognitiveemotional interactions in the brain.” _Behavioral & Brain Sciences_ , vol. 38, 2015. 

- [32] K. N. Ochsner and E. Phelps, “Emerging perspectives on emotion– cognition interactions,” _Trends in Cognitive Sciences_ , vol. 11, no. 8, pp. 317–318, 2007. 

- [33] L. F. Barrett, _How emotions are made: The secret life of the brain_ . Pan Macmillan, 2017. 

- [34] R. Smith, T. Parr, and K. J. Friston, “Simulating emotions: An active inference model of emotional state inference and emotion concept learning,” _Frontiers in psychology_ , vol. 10, p. 2844, 2019. 

- [35] G. Pezzulo, F. Rigoli, and K. Friston, “Active inference, homeostatic regulation and adaptive behavioural control,” _Progress in neurobiology_ , vol. 134, pp. 17–35, 2015. 

- [36] N. Tishby, F. C. Pereira, and W. Bialek, “The information bottleneck method,” _arXiv preprint physics/0004057_ , 2000. 

- [37] J. B. Tenenbaum, V. d. Silva, and J. C. Langford, “A global geometric framework for nonlinear dimensionality reduction,” _science_ , vol. 290, no. 5500, pp. 2319–2323, 2000. 

- [38] Y. Niv, “Learning task-state representations,” _Nature neuroscience_ , vol. 22, no. 10, pp. 1544–1553, 2019. 

- [39] D. Keltner and J. J. Gross, “Functional accounts of emotions,” _Cognition & Emotion_ , vol. 13, no. 5, pp. 467–480, 1999. 

- [40] C. M. Tyng, H. U. Amin, M. N. Saad, and A. S. Malik, “The influences of emotion on learning and memory,” _Frontiers in psychology_ , vol. 8, p. 235933, 2017. 

- [41] J. M. Fuster, “Upper processing stages of the perception–action cycle,” _Trends in cognitive sciences_ , vol. 8, no. 4, pp. 143–145, 2004. 

- [42] R. Kaplan and K. J. Friston, “Planning and navigation as active inference,” _Biological cybernetics_ , vol. 112, no. 4, pp. 323–343, 2018. 

- [43] R. Bellman, “Dynamic programming,” _science_ , vol. 153, no. 3731, pp. 34–37, 1966. 

- [44] H. Okon-Singer, T. Hendler, L. Pessoa, and A. J. Shackman, “The neurobiology of emotion–cognition interactions: fundamental questions and strategies for future research,” _Frontiers in human neuroscience_ , vol. 9, p. 58, 2015. 

- [45] X. Li, “On the arrow of inference,” _ArXiv_ , 2025, 2402.14186. [46] G. Pezzulo, M. A. Van der Meer, C. S. Lansink, and C. M. Pennartz, “Internally generated sequences in learning and executing goal-directed behavior,” _Trends in cognitive sciences_ , vol. 18, no. 12, pp. 647–657, 2014. 

- [47] D. Ha and J. Schmidhuber, “World models,” _arXiv preprint arXiv:1803.10122_ , 2018. 

- [48] G. B. Keller and T. D. Mrsic-Flogel, “Predictive processing: a canonical cortical computation,” _Neuron_ , vol. 100, no. 2, pp. 424–435, 2018. 

- [49] L. F. Barrett, “The theory of constructed emotion: an active inference account of interoception and categorization,” _Social cognitive and affective neuroscience_ , vol. 12, no. 1, pp. 1–23, 2017. 

- [50] M. Mermillod, A. Bugaiska, and P. Bonin, “The stability-plasticity dilemma: Investigating the continuum from catastrophic forgetting to age-limited learning effects,” p. 504, 2013. 

- [51] M. Mather and M. R. Sutherland, “Arousal-biased competition in perception and memory,” _Perspectives on psychological science_ , vol. 6, no. 2, pp. 114–133, 2011. 

- [52] A. Treisman, “The binding problem,” _Current opinion in neurobiology_ , vol. 6, no. 2, pp. 171–178, 1996. 

- [53] G. M. Edelman and G. Tononi, _A universe of consciousness: How matter becomes imagination_ . Hachette UK, 2008. 

- [54] S. Dehaene, L. Charles, J.-R. King, and S. Marti, “Toward a computational theory of conscious processing,” _Current opinion in neurobiology_ , vol. 25, pp. 76–84, 2014. 

- [55] G. Buzs´aki, _Rhythms of the Brain_ . Oxford university press, 2006. [56] N. Block, “On a confusion about a function of consciousness,” _Behavioral and brain sciences_ , vol. 18, no. 2, pp. 227–247, 1995. 

- [57] J. L. Berm´udez, _The paradox of self-consciousness_ . MIT Press, 2000. [58] T. Nagel, “What is it like to be a bat?” in _The language and thought series_ . Harvard University Press, 1980, pp. 159–168. 

- [59] A. D. Craig, “Human feelings: why are some more aware than others?” _Trends in cognitive sciences_ , vol. 8, no. 6, pp. 239–241, 2004. 

- [60] L. Melloni, L. Mudrik, M. Pitts, and C. Koch, “Making the hard problem of consciousness easier,” _Science_ , vol. 372, no. 6545, pp. 911–912, 2021. 

- [61] G. Peyr´e, M. Cuturi _et al._ , “Computational optimal transport: With applications to data science,” _Foundations and Trends® in Machine Learning_ , vol. 11, no. 5-6, pp. 355–607, 2019. 

- [62] L. V. Kantorovich, “Mathematical methods of organizing and planning production,” _Management science_ , vol. 6, no. 4, pp. 366–422, 1960. 

- [63] X. Li, “Inverted inference and recursive bootstrapping: A primal-dual theory of structured cognition,” _ArXiv_ , 2025, 2404.01183. 

- [64] K. Friston, “Am i self-conscious?(or does self-organization entail selfconsciousness?),” _Frontiers in psychology_ , vol. 9, p. 579, 2018. 

- [65] M. Niepert and G. Van den Broeck, “Tractability through exchangeability: A new perspective on efficient probabilistic inference,” in _Proceedings of the AAAI Conference on Artificial Intelligence_ , vol. 28, no. 1, 2014. 

- [66] B. Dainton, _The phenomenal self_ . Oxford University Press, 2008. [67] A. Fenigstein, M. F. Scheier, and A. H. Buss, “Public and private self-consciousness: Assessment and theory.” _Journal of consulting and clinical psychology_ , vol. 43, no. 4, p. 522, 1975. 

- [68] D. L. Yamins and J. J. DiCarlo, “Using goal-driven deep learning models to understand sensory cortex,” _Nature neuroscience_ , vol. 19, no. 3, pp. 356–365, 2016. 

- [69] R. P. Rao and D. H. Ballard, “Predictive coding in the visual cortex: a functional interpretation of some extra-classical receptive-field effects,” _Nature neuroscience_ , vol. 2, no. 1, pp. 79–87, 1999. 

- [70] J. Devlin, M.-W. Chang, K. Lee, and K. Toutanova, “Bert: Pre-training of deep bidirectional transformers for language understanding,” in _Proceedings of the 2019 conference of the North American chapter of the association for computational linguistics: human language technologies, volume 1 (long and short papers)_ , 2019, pp. 4171–4186. 

- [71] M. Beshkar, “From uncertainty and entropy to coherence and consciousness,” _Brain-X_ , vol. 3, no. 1, p. e70027, 2025. 

- [72] M. Oizumi, L. Albantakis, and G. Tononi, “From the phenomenology to the mechanisms of consciousness: integrated information theory 3.0,” _PLoS computational biology_ , vol. 10, no. 5, p. e1003588, 2014. 

- [73] B. J. Baars, _A cognitive theory of consciousness_ . Cambridge University Press, 1993. 

- [74] C. R. Rao, “Information and the accuracy attainable in the estimation of statistical parameters,” in _Breakthroughs in Statistics: Foundations and basic theory_ . Springer, 1992, pp. 235–247. 

- [75] D. Blackwell, “Conditional expectation and unbiased sequential estimation,” _The Annals of Mathematical Statistics_ , pp. 105–110, 1947. 

- [76] J. S. Liu, _Monte Carlo strategies in scientific computing_ . Springer, vol. 10. 

- [77] K. Ganchev, J. Grac¸a, J. Gillenwater, and B. Taskar, “Posterior regularization for structured latent variable models,” _The Journal of Machine Learning Research_ , vol. 11, pp. 2001–2049, 2010. 

- [78] M. McCloskey and N. J. Cohen, “Catastrophic interference in connectionist networks: The sequential learning problem,” in _Psychology of learning and motivation_ . Elsevier, 1989, vol. 24, pp. 109–165. 

- [79] T. Metzinger, _Being no one: The self-model theory of subjectivity_ . mit Press, 2004. 

- [80] T. M. Cover, _Elements of information theory_ . John Wiley & Sons, 1999. 

- [81] F. Tong, M. Meng, and R. Blake, “Neural bases of binocular rivalry,” _Trends in cognitive sciences_ , vol. 10, no. 11, pp. 502–511, 2006. 

- [82] J. Sergent, “Role of the input in visual hemispheric asymmetries.” _Psychological bulletin_ , vol. 93, no. 3, p. 481, 1983. 

- [83] Y. Pinto, D. A. Neville, M. Otten, P. M. Corballis, V. A. Lamme, E. H. F. de Haan, N. Foschi, and M. Fabri, “Split brain: divided perception but undivided consciousness,” _Brain_ , vol. 140, no. 5, pp. 1231–1237, 2017. 

- [84] F. Fregni, P. S. Boggio, M. C. Santos, M. Lima, A. L. Vieira, S. P. Rigonatti, M. T. A. Silva, E. R. Barbosa, M. A. Nitsche, and A. PascualLeone, “Noninvasive cortical stimulation with transcranial direct current stimulation in parkinson’s disease,” _Movement disorders_ , vol. 21, no. 10, pp. 1693–1702, 2006. 

- [85] W. Penfield, _The mystery of the mind: A critical study of consciousness and the human brain_ . Princeton University Press, 2025. 

- [86] L. Clare, “Managing threats to self: awareness in early stage alzheimer’s disease,” _Social science & medicine_ , vol. 57, no. 6, pp. 1017–1029, 2003. 

- [87] A. Morin, “Levels of consciousness and self-awareness: A comparison and integration of various neurocognitive views,” _Consciousness and cognition_ , vol. 15, no. 2, pp. 358–371, 2006. 

- [88] R. Kurzweil, “The singularity is near,” in _Ethics and emerging technologies_ . Springer, 2005, pp. 393–406. 

- [89] N. Bostrom, _Superintelligence_ . Dunod, 2024. 

- [90] P. Butlin, R. Long, E. Elmoznino, Y. Bengio, J. Birch, A. Constant, G. Deane, S. M. Fleming, C. Frith, X. Ji _et al._ , “Consciousness in artificial intelligence: insights from the science of consciousness,” _arXiv preprint arXiv:2308.08708_ , 2023. 

APPENDIX 

## **Proof of Theorem 1** 

18 

_Proof._ We prove each statement in the theorem sequentially. **Emotion defines a structural prior.** Let _H_ be the full hypothesis space over latent causes _h_ , and let _e ∈E_ be an affective state. The conditional prior _p_ ( _h|e_ ) defines a subset _He ⊆H_ such that: _He_ = _{h ∈H|p_ ( _h|e_ ) _>_ 0 _}_ . This means that any latent cause _h ∈H/ e_ has zero or negligible probability under the affect-conditioned prior. Thus, the affective state _e_ constrains inference to a submanifold of hypothesis space that is emotionally salient. This subset captures structural regularities relevant under the emotional context, forming what we call _affectively structured prior_ or _affectively relevant region_ . 

**Affect-modulated posterior minimizes free energy.** Variational free energy is defined as: _F_ ( _q_ ( _h_ ); _e_ ) = E _q_ ( _h_ )[ _−_ log _p_ ( _x|h, e_ )] + _D_ KL( _q_ ( _h_ ) _∥ p_ ( _h|e_ )). Minimizing _F_ for the variational distribution _q_ ( _h_ ) yields the approximate posterior that best balances reconstruction accuracy and adherence to the structured prior _p_ ( _h|e_ ). By the calculus of variations, the minimum is achieved when: _q_<sup>_∗_</sup> ( _h_ ) _∝ p_ ( _x|h, e_ ) _p_ ( _h|e_ ), which is the Bayesian posterior over _h_ under emotional modulation. Therefore, affect constrains and modulates the posterior belief space by shaping the prior _p_ ( _h|e_ ), and inference proceeds by locally minimizing uncertainty under this affective constraint. 

**Precision modulation via emotion.** Let _π_ ( _e_ ) _∈_ R _>_ 0 be a scalar function of emotion encoding the precision of prediction error (i.e., the inverse variance of sensory noise). Then the free energy can be rewritten as: _Fπ_ = _π_ ( _e_ ) _· ∥x − x_ ˆ _∥_<sup>2</sup> + _D_ KL( _q_ ( _h_ ) _∥ p_ ( _h|e_ )), where _x_ ˆ = E _q_ ( _h_ )[ _f_ ( _h_ )] is the predicted observation under _q_ ( _h_ ). The term _π_ ( _e_ ) modulates the impact of prediction errors on the variational objective. High precision (e.g., during fear or urgency) amplifies the prediction error term, increasing attentional gain and reducing entropy in _q_ ( _h_ ), while low precision (e.g., during relaxation) flattens the error landscape, allowing broader inference and exploration. Hence, emotional states not only define the prior structure but also dynamically regulate the precision weighting of sensory input, effectively shaping attention and learning rate. 

## **Proof for Theorem 2** 

_Proof._ We proceed in three steps to show how the emotion–cognition cycle supports content binding through forward and inverted inference, ultimately minimizing joint uncertainty and generating structured representations. 

**1. Forward Inference (Emotion-constrained Content For-** 

**mation).** Let Ψ _t_ denote the current context and _et ∈E_ the prevailing emotional state. We define the conditional distribution over cognitive content Φ _t_ as: Φ _t ∼ p_ (Φ _|_ Ψ _t, et_ ), where _p_ (Φ _|_ Ψ _t, et_ ) _∝ p_ (Ψ _t|_ Φ _, et_ ) _· p_ (Φ _|et_ ) via Bayes’ rule. The emotional state _et_ acts as a structural prior that restricts the hypothesis space to affectively salient regions. This constraint filters the high-dimensional space of possible contents, ensuring that only emotionally relevant features from Ψ _t_ are bound into Φ _t_ . Hence, emotion guides content selection and stabilizes the binding process. 

## **2. Inverted Inference (Emotion-conditioned Context Sim-** 

**ulation).** Now consider the system initiating from a desired internal state Φ<sup>_∗_</sup> , such as a goal or simulated emotional 

outcome. The system infers plausible contexts Ψ _t_ +1 that could give rise to Φ<sup>_∗_</sup> under the same emotional state _et_ : Ψ _t_ +1 _∼ p_ (Ψ _|_ Φ<sup>_∗_</sup> _, et_ ), where the emotion again functions as a modulatory constraint, guiding the simulation toward contextually coherent and affectively consistent predictions. This enables the agent to perform goal-directed reasoning and simulate counterfactual situations consistent with affective priorities. 

**3. Recursive Inference and Content Binding.** The system iterates between the two forms of inference, yielding a recursive interaction: Φ _t ←→et_ Ψ _t_ +1 _←−→et_ +1 Φ _t_ +1. At each step, the content Φ _t_ +1 is bound by selectively integrating features from Ψ _t_ +1, filtered through _et_ +1. This temporal structure ensures that content is not formed in isolation but is constrained by prior affectively guided inference, creating a consistent trajectory of emotionally relevant cognitive states. 

**4. Joint Uncertainty Minimization.** We now show that this cycle reduces joint uncertainty _H_ (Φ _,_ Ψ). At each step, both Φ _t_ and Ψ _t_ are updated to maximize their mutual consistency under the influence of emotion. This can be expressed as minimizing the variational free energy: _F_ = E _q_ (Φ _,_ Ψ)[ _−_ log _p_ (Φ _,_ Ψ _|e_ )] + _D_ KL( _q_ (Φ _,_ Ψ) _∥p_ (Φ _,_ Ψ _|e_ )). Minimizing _F_ simultaneously drives _q_ (Φ _,_ Ψ) toward the true joint posterior and reduces the entropy of the joint distribution. Emotion, through its dual role as prior and precision modulator, ensures that inference is selective, stable, and contextsensitive, thereby facilitating efficient and coherent content binding. 

## **Proof for Theorem 3** 

_Proof._ We are given a temporally ordered sequence of context–content pairs _{_ (Ψ _t,_ Φ _t_ ) _}_<sup>_T_</sup> _t_ =1<sup>,whereeachΦ</sup><sup>_t∼q_(Φ</sup><sup>_|_Ψ</sup><sup>_t_)</sup> results from a contextually guided and affectively constrained inference process. The assumption of cycle-consistency implies that for each _t_ , _D_ KL( _P_ (Ψ _t_ ) _∥ p_ (Ψ _t|_ Φ _t_ )) _≤ ε_ , and mutual information satisfies _I_ (Ψ _t_ ; Φ _t_ ) _≈ H_ (Ψ _t_ ), which means that the content Φ _t_ preserves nearly all the relevant structure of the context Ψ _t_ , and the mapping from Ψ _t →_ Φ _t →_ Ψ _t_ is approximately invertible. 

**Step 1: Justification of Exchangeability.** Let us assume that the affectively constrained inference process leads to structurally similar (i.e., contextually coherent) content bindings across time. This implies that the sequence _{_ Φ _t}_ is conditionally exchangeable, given some latent cause _θ ∈_ Θ. That is, for any permutation _σ ∈ ST_ , _P_ (Φ1 _, . . . ,_ Φ _T |θ_ ) = _P_ (Φ _σ_ (1) _, . . . ,_ Φ _σ_ ( _T_ ) _|θ_ ). 

**Step 2: Application of De Finetti’s Theorem.** De Finetti’s representation theorem states that if a sequence _{_ Φ _t}_ is conditionally exchangeable, then there exists a latent variable _θ ∈_ Θ such that the joint distribution factorizes as: _P_ (Φ1 _, . . . ,_ Φ _T_ ) = �Θ � _Tt_ =1<sup>_P_(Φ</sup><sup>_t|θ_)</sup><sup>_dP_(</sup><sup>_θ_).</sup> 

**Step 3: Interpretation of** _θ_ **as Latent Self-Model.** Since each Φ _t_ is generated through an emotionally regulated, cycleconsistent mapping from Ψ _t_ , and all such mappings share structural coherence (i.e., affective and contextual alignment), the latent variable _θ_ captures the stable informational regularities across episodes. In other words, _θ_ encodes the shared 

19 

structure that organizes the distribution of all Φ _t_ , integrating them into a coherent generative model. 

In summary, _θ_ functions as a _latent self-model_ , an internal representation inferred from temporally extended, emotionally modulated content bindings. 

## **Proof for Theorem 4** 

_Proof._ Let _X_ 1: _T_ = ( _X_ 1 _, X_ 2 _, . . . , XT_ ) be a sequence of internal observations (e.g., sensory experiences, thoughts, interoceptive states) ordered in time. Assume that these observations are conditionally exchangeable, i.e., for any finite permutation _σ_ of the indices _{_ 1 _,_ 2 _, . . . , T }_ , we have: _P_ ( _X_ 1 _, X_ 2 _, . . . , XT_ ) = _P_ ( _Xσ_ (1) _, Xσ_ (2) _, . . . , Xσ_ ( _T_ )). By De Finetti’s representation theorem, this implies that there exists a latent random variable Φ<sup>_∗_</sup> _∈_ Θ, such that the joint distribution over the sequence admits the representation: _P_ ( _X_ 1: _T_ ) = �Θ � _Tt_ =1<sup>_P_(</sup><sup>_Xt|_Φ</sup><sup>_∗_)</sup><sup>_dP_(Φ</sup><sup>_∗_).Thisdecomposition</sup> suggests that: 

- 1) Each internal observation _Xt_ is drawn conditionally independently from a generative process governed by Φ<sup>_∗_</sup> , thus implying that conscious experience is structured as inference over this latent cause. 

- 2) We interpret Φ<sup>_∗_</sup> as an affectively grounded self-model. That is, the prior distribution _P_ (Φ<sup>_∗_</sup> ) reflects emotionbased structural constraints that shape expectations about experience. Emotion thus provides the prior over latent causes of experience. 

- 3) Cognition, modeled as inference, performs recursive updates to beliefs about the self-model: _P_ (Φ<sup>_∗_</sup> _|X_ 1: _t_ ) _∝ P_ (Φ<sup>_∗_</sup> )<sup>�</sup><sup>_t_</sup> _i_ =1<sup>_P_(</sup><sup>_Xi|_Φ</sup><sup>_∗_),</sup> where each new observation incrementally refines the posterior distribution over Φ<sup>_∗_</sup> . This recursive process supports temporal coherence in experience. 

Therefore, conscious experience can be rigorously understood as inference over a latent self-structuring variable Φ<sup>_∗_</sup> , with emotion anchoring the prior and cognition performing recursive belief updates. The condition of exchangeability ensures the subjective unity of experience across time. 

## **Proof for Theorem 5** 

_Proof._ Let _{Xt}_<sup>_T_</sup> _t_ =1<sup>beasequenceoftemporallyorderedin-</sup> ternal observations or conscious states. Suppose this sequence is exchangeable: _P_ ( _X_ 1 _, . . . , XT_ ) = _P_ ( _Xπ_ (1) _, . . . , Xπ_ ( _T_ )) for every permutation _π ∈ ST_ . By De Finetti’s representation theorem, this implies that there exists a latent variable _θ ∈_ Θ such that: _P_ ( _X_ 1: _T_ ) = �Θ � _Tt_ =1<sup>_P_(</sup><sup>_Xt|θ_)</sup><sup>_dP_(</sup><sup>_θ_),where</sup><sup>_θ_acts</sup> as a shared generative cause for the observed sequence. This is an exact decomposition under the assumption of infinite exchangeability; for finite _T_ , it holds approximately under partial exchangeability. 

**(1) Latent variable as self-model:** We interpret this latent variable _θ_ as the agent’s internal self-model Φ<sup>_∗_</sup> . This identification is justified by noting that _θ_ unifies dispersed experiences into a common probabilistic source, providing the stable structural prior against which conscious states are 

conditionally generated. This aligns with the concept of a temporally persistent, affectively weighted self. 

**(2) Posterior update via Bayesian inference:** Given the sequence _X_ 1: _T_ , Bayesian inference updates the belief over Φ<sup>_∗_</sup> as: _P_ (Φ<sup>_∗_</sup> _|X_ 1: _T_ ) _∝ P_ (Φ<sup>_∗_</sup> )<sup>�</sup><sup>_T_</sup> _t_ =1<sup>_P_(</sup><sup>_Xt|_Φ</sup><sup>_∗_),whichcon-</sup> forms to the recursive structure of predictive coding and active inference, where beliefs are updated incrementally with new observations. This captures the core of recursive selfmodeling. 

**(3) Inverted inference from self-model:** The latent self-model Φ<sup>_∗_</sup> can then be used to simulate counterfactual or goal-consistent context trajectories: _π_ (Ψ1: _T |_ Φ<sup>_∗_</sup> ) _∼_ simulate plausible contexts from the perspective of Φ<sup>_∗_</sup> . This corresponds to inverted inference, starting from internal goals and affective anchors to infer supporting external contexts. 

**(4) Cycle-consistent reconstruction:** To ensure coherent self-consistency across the simulation cycle, we require: Φ<sup>_∗_</sup> _≈ q_ (Φ _|π_ (Ψ _|_ Φ<sup>_∗_</sup> )), which enforces cycle-consistency: the selfmodel used to generate simulations should be recoverable from the simulated outcomes. This constraint avoids inference collapse and stabilizes long-term planning and introspective coherence. 

In short, the latent self-model arises naturally from exchangeable inference and supports both predictive updating and goal-directed simulation in a unified generative-inferential loop. 

## **Proof for Theorem 8** 

_Proof._ Let _{_ (Ψ _t,_ Φ _t_ ) _}_<sup>_T_</sup> _t_ =1<sup>denotethesequenceofcontext–</sup> content pairs generated by a CCUP-based inference process where Φ _t ∼ p_ (Φ _|_ Ψ _t_ ) _,_ Ψ _t ∼ p_ (Ψ _|_ Φ _t−_ 1), with the condition that the sequence is _exchangeable_ . That is, for any permutation _π ∈ ST_ , _P_ (Ψ1 _,_ Φ1 _, . . . ,_ Ψ _T ,_ Φ _T_ ) = _P_ (Ψ _π_ (1) _,_ Φ _π_ (1) _, . . . ,_ Ψ _π_ ( _T_ ) _,_ Φ _π_ ( _T_ )). 

By De Finetti’s Representation Theorem for exchangeable sequences of random variables, there exists a latent variable _θ ∈_ Θ such that: _P_ (Ψ1: _T ,_ Φ1: _T_ ) = �Θ � _Tt_ =1<sup>_P_(Ψ</sup><sup>_t,_Φ</sup><sup>_t|θ_)</sup><sup>_dP_(</sup><sup>_θ_).</sup> To interpret _θ_ within the CCUP framework, we observe the following: 

- 1) **Cycle-Consistent Inference.** The assumptions _D_ KL( _p_ (Ψ _t_ ) _∥ p_ (Ψ _t|_ Φ _t_ )) _≤ ε_ and _I_ (Ψ _t_ ; Φ _t_ ) _≈ H_ (Ψ _t_ ) ensure that context and content are tightly aligned in both directions. This bidirectional constraint implies that the pairs (Ψ _t,_ Φ _t_ ) arise from a stable underlying generative structure. 

- 2) **Affective Modulation.** If inference precision is modulated by affective state, then the generative model _P_ (Ψ _t,_ Φ _t|θ_ ) is constrained by affectively grounded priors. Hence, _θ_ must encode affective structure that regulates the variability and relevance of Ψ _t_ and Φ _t_ . 

- 3) **Interpretation of** _θ_ **.** The latent variable _θ_ must then correspond to an affectively grounded latent self-model Φ<sup>_∗_</sup> _∈_ Θ, which explains and unifies the observed exchangeable sequence. The self-model regularizes the context–content relationship over time, allowing new inferences to remain coherent with past ones. 

20 

Thus, the assumptions of CCUP (cycle-consistency, mutual information saturation, and affective modulation) provide the sufficient conditions under which De Finetti’s theorem applies, and the resulting latent variable _θ_ acquires the semantic interpretation of a unifying, affectively structured self-model. This completes the proof. 

## **Proof for Theorem 9** 

_Proof._ Assume the sequence _{Xt}_<sup>_T_</sup> _t_ =1<sup>isconditionallyex-</sup> changeable given a latent variable Φ<sup>_∗_</sup> , so by de Finetti’s representation theorem, _P_ ( _X_ 1: _T_ ) = �Θ � _Tt_ =1<sup>_P_(</sup><sup>_Xt|_Φ</sup><sup>_∗_)</sup><sup>_dP_(Φ</sup><sup>_∗_).</sup> This implies that there exists a random variable Φ<sup>_∗_</sup> such that, conditioned on it, the conscious episodes _Xt_ are i.i.d. draws. Thus, the entire episode sequence _C_ 1: _T_ is unified through the latent self-model Φ<sup>_∗_</sup> . 

Now let Φ( _C_ 1: _T_ ) be a functional measuring the degree of integrated information across the components or partitions _P ⊆C_ 1: _T_ . According to Integrated Information Theory (IIT), Φ( _·_ ) quantifies the irreducibility of the whole system to independent parts. Therefore, maximizing Φ( _C_ 1: _T_ ) requires that:<sup>�</sup><sup>_T_</sup> _t_ =1<sup>_H_(</sup><sup>_Xt_)</sup><sup>_−H_(</sup><sup>_C_1:</sup><sup>_T_)ismaximized.Butsince</sup><sup>_C_1:</sup><sup>_T_is</sup> generated from Φ<sup>_∗_</sup> , this global entropy reduction is possible only if: _H_ ( _C_ 1: _T_ ) _≪_<sup>�</sup> _t_<sup>_H_(</sup><sup>_Xt_),whichholdswhenthe</sup> generator Φ<sup>_∗_</sup> provides strong dependence across the _Xt_ . Finally, inference of Φ<sup>_∗_</sup> via Bayes’ rule: _P_ (Φ<sup>_∗_</sup> _|X_ 1: _T_ ) _∝ P_ (Φ<sup>_∗_</sup> )<sup>�</sup><sup>_T_</sup> _t_ =1<sup>_P_(</sup><sup>_Xt|_Φ</sup><sup>_∗_),providesacoherentsummaryover</sup> episodes. As _T →∞_ , this posterior sharpens, yielding a selfmodel that compresses and integrates experience. Thus, the latent variable Φ<sup>_∗_</sup> simultaneously explains exchangeability and supports integrated conscious experience. 

## **Proof for Theorem 10** 

_Proof._ Let _{_ (Ψ _t,_ Φ _t_ ) _}_<sup>_T_</sup> _t_ =1<sup>beaconditionallyexchangeable</sup> sequence given a latent variable Φ<sup>_∗_</sup> . This means that for any permutation _π ∈ ST_ , 



<!-- Start of picture text -->
P ((Ψ1 ,  Φ1) , . . . ,  (Ψ T ,  Φ T  ) | Φ ∗ ) =<br>P ((Ψ π (1) ,  Φ π (1)) , . . . ,  (Ψ π ( T  ) ,  Φ π ( T  )) | Φ ∗ ) . (4)<br><!-- End of picture text -->

Now suppose that for each _t_ , there exists a deterministic structure-preserving transport map _T_ ( _·_ ; Φ<sup>_∗_</sup> ) such that: Φ _t_ = _T_ (Ψ _t_ ; Φ<sup>_∗_</sup> ) + _ϵt_ , where _ϵt_ is zero-mean noise (i.e., E[ _ϵt_ ] = 0) and _T_ minimizes a structural cost, such as OT cost under constraints (e.g., cycle-consistency, semantic alignment). Define the conditional density: _p_ (Φ _t|_ Ψ _t,_ Φ<sup>_∗_</sup> ) := _L_ (Φ _t − T_ (Ψ _t_ ; Φ<sup>_∗_</sup> )), where _L_ is the noise likelihood (e.g., Gaussian). The marginal posterior over Φ given context Ψ is then: _q_ (Φ _|_ Ψ) = � _p_ (Φ _|_ Ψ _,_ Φ<sup>_∗_</sup> ) _dP_ (Φ<sup>_∗_</sup> _|_ Ψ). Now, by applying the Rao-Blackwell theorem, which states that given a sufficient statistic (here Φ<sup>_∗_</sup> ), the conditional expectation E[ _p_ (Φ _|_ Ψ _,_ Φ<sup>_∗_</sup> )] minimizes the mean squared error among all unbiased estimators, we obtain a lower-variance and structure-preserving posterior: _q_ (Φ _|_ Ψ) = EΦ _∗_ [ _p_ (Φ _|_ Ψ _,_ Φ<sup>_∗_</sup> )]. 

This expectation preserves structure because the map _T_ ( _·_ ; Φ<sup>_∗_</sup> ) is smooth and learned to be cycle-consistent: Φ<sup>_∗_</sup> _≈ q_ (Φ _|π_ (Ψ _|_ Φ<sup>_∗_</sup> )), where _π_ (Ψ _|_ Φ<sup>_∗_</sup> ) denotes a counterfactual context trajectory inferred via simulation. Thus: 

- 1) The latent structure Φ<sup>_∗_</sup> aligns context–content relations by conditioning the transport map. 

- 2) Variance is reduced via Rao-Blackwellization. 

- 3) Posterior consistency over time is preserved due to exchangeability and cycle-consistency constraints. 

Therefore, this inference mechanism unifies statistical regularity (exchangeability), structural alignment (via transport maps), and inferential stability (via Rao-Blackwellization), completing the proof. 

## **Proof for Theorem 11** 

_Proof._ Let Φ be a latent variable over internal cognitiveemotional states, and Φ<sup>_∗_</sup> denote a stable, affectively grounded self-model inferred from experience. We assume that the sequence _{Xt}_<sup>_T_</sup> _t_ =1<sup>isconditionallyexchangeablegivenΦ</sup><sup>_∗_,and</sup> that the agent seeks to compute an expectation E[ _f_ (Φ) _|X_ 1: _T_ ] under the posterior distribution induced by its generative model. 

## **1. Rao–Blackwellization reduces variance.** 

By the Rao–Blackwell theorem, for any random variable Φ and any sufficient statistic Φ<sup>_∗_</sup> , the estimator _f_ ˆRB := E[ _f_ (Φ) _|_ Φ<sup>_∗_</sup> ] is at least as good (in terms of mean squared error) as any unbiased estimator that does not condition on Φ<sup>_∗_</sup> . In our case, we consider: _f_<sup>ˆ</sup> naive := E[ _f_ (Φ) _|X_ 1: _T_ ] and _f_<sup>ˆ</sup> RB := EΦ _∗_ [E[ _f_ (Φ) _|_ Φ<sup>_∗_</sup> _, X_ 1: _T_ ]]. Since Φ<sup>_∗_</sup> is a sufficient statistic for the conditional distribution of _X_ 1: _T_ under exchangeability (by De Finetti’s representation theorem), conditioning on Φ<sup>_∗_</sup> leads to a Rao–Blackwellized estimator with lower variance: Var[ _f_<sup>ˆ</sup> RB] _≤_ Var[ _f_<sup>ˆ</sup> naive]. 

## **2. Recursive Bayesian update of latent self-model.** 

Given the conditional independence of _Xt_ given Φ<sup>_∗_</sup> , the posterior over the latent self-model at time _t_ follows a recursive update rule: _P_ (Φ<sup>_∗_</sup> _|X_ 1: _t_ ) _∝ P_ (Φ<sup>_∗_</sup> )<sup>�</sup><sup>_t_</sup> _i_ =1<sup>_P_(</sup><sup>_Xi|_Φ</sup><sup>_∗_).This</sup> ensures that the posterior over Φ<sup>_∗_</sup> evolves coherently across time, integrating past experiences into a stable, recursively updated self-model. Such updates are consistent with predictive coding and active inference frameworks. 

## **3. Emotional priors stabilize inference.** 

By assumption, Φ<sup>_∗_</sup> _∼ P_ (Φ<sup>_∗_</sup> ) is affectively structured and temporally stable. This emotional structure guides inference by: 1) Assigning higher prior probability to self-consistent, goal-relevant hypotheses; 2) Filtering noisy observations and preventing overreaction to transient signals; 3) Regularizing belief updates to preserve alignment across context-content cycles. Thus, Rao-Blackwellization using Φ<sup>_∗_</sup> acts as a structurepreserving inference scheme that anchors episodic contents Φ to a common latent frame. 

**Conclusion.** Together, these elements establish that inference conditioned on Φ<sup>_∗_</sup> leads to: 

- Lower-variance estimates of cognitive-emotional content; 

- Coherent, recursive updates of latent self-models; 

- Stability and integration across temporally extended conscious episodes. 

Hence, structure-preserving Rao–Blackwellized inference over Φ<sup>_∗_</sup> formalizes how emotion-constrained Bayesian inference yields a coherent model of consciousness. 

