# **A Bayesian Mirror Architecture for Emergent Consciousness:** 

# **Circular Hierarchies, Self-Manifolds, and Hybrid Event–Self Binding** 

Eduardo Righi Capanema de Almeida 

Computational Mathematics 

UFMG 

##### **Abstract** 

We present a foundational formulation of the _Bayesian Mirror Architecture_ (BMA), a selfreferential generative framework in which sensory-driven abstractions, meta-abstractions, and a self-latent interact through recursive and circular dynamics. The defining architectural constraint is a closed self-recursion _St ← Ht−_ 1, where a hybrid event–self binding latent _Ht_ couples self-representations to abstract world models and re-injects that coupling into the self-state. Consciousness, in a restricted sense, is not treated as an optimization objective nor as a semantic label; it is an _architectural property_ of systems possessing this circular recursion. 

Since the fundamental objects of inference are posterior beliefs, the intrinsic state space of BMA is taken to be a space of probability measures, equipped with optimal-transport geometry. We formulate stability and contractivity statements in the 2-Wasserstein metric on _P_ 2, yielding coordinate-free notions of self-stability and hybrid coherence as properties of belief trajectories. We define a _Causal Learning Regime_ (CLR) by quantitative thresholds on Wasserstein belief drift together with an integration index measuring sustained coupling between self and world latents. Critically, CLR is a _diagnostic_ of successful causal learning—it indicates whether the environment contains learnable structure—not a marker of consciousness itself. 

A key structural point is that global strict contractivity is neither required nor expected: BMA may exhibit multiple coherent basins (ergodic components). Accordingly, we define _selfmanifolds_ basin-wise as supports of basin-restricted invariant measures under local Wasserstein contractivity within each coherent basin. We further identify _Wasserstein ε-necks_ —transport bottlenecks in belief geometry—as the canonical locus where two coherent belief basins become effectively decoupled, resulting in a unique realized basin continuation in a singular (vanishingconductance) limit. We interpret this realized basin selection as _choice_ : internally determined by the system’s stabilized belief state, yet externally inscrutable because it is not predictable from locally observable dynamics at finite resolution. Learning proceeds via variational free-energy minimization; the system observes actions and predicts executions, with stability, coherence, and integration emerging as observable consequences of what the world affords to learn. We further develop an _agency trajectory_ showing how the circular architecture enables progression from passive observation through action selection, goal composition, to model-based planning with lookahead and replanning under uncertainty. 

1 

## **1 Introduction** 

The mirror-based view of intelligence asserts that perception induces internal abstraction and that abstractions may be mirrored across multiple representational carriers. When a system learns transformations between carriers encoding the same underlying content, it constructs meaning-preserving maps; iterating such maps yields higher-order representations, including meta-abstractions and, ultimately, self-representations. 

The Bayesian Mirror Architecture (BMA) imposes a structural closure: the architecture is not merely hierarchical but _circular_ , with a compulsory self-recursion that continuously feeds a hybrid event–self binding back into the self-state: 



<!-- Start of picture text -->
St ← Ht− 1 .<br><!-- End of picture text -->

The mathematical emphasis of this work is that the relevant dynamics are dynamics of _beliefs_ . The architecture is specified as a generative model with latent variables for events, abstractions, metaabstractions, self-latents, hybrid bindings, and intent. However, consciousness is not identified with minimization of a scalar training loss. Instead, consciousness is defined as an architectural property of systems possessing circular self-recursion. The _Causal Learning Regime_ (CLR), motivated by the mirror-neuron literature, is introduced as a diagnostic regime indicating when the environment affords learnable causal structure. 

Because the state variables of interest are posterior measures (marginals and joints induced by inference), we equip belief space with optimal-transport geometry. The 2–Wasserstein metric provides a coordinate-free distance between beliefs, sensitive to multimodality and independent of latent parameterization. In this geometry, we define self-stability and hybrid coherence as Wasserstein continuity properties of belief trajectories, and we formulate attractor statements by imposing _local_ Wasserstein contraction conditions on basin-restricted dynamics. 

The paper has four goals. First, to define BMA as a precise stochastic generative system with circular self-recursion and hybrid event–self binding. Second, to give a metric and dynamical framework in which persistent selfhood can be defined and proved to exist under _basin-wise_ contractive assumptions: the _self-manifold_ is the support of a basin-restricted invariant measure of the induced belief dynamics. Third, to describe how _Wasserstein ε-necks_ yield a mathematically precise decision locus in a singular low-conductance limit, resulting in realized basin continuation; we interpret this as _choice_ , governed only by the system’s own belief state. Fourth, to establish an _agency trajectory_ showing how the circular architecture enables increasingly sophisticated action: from passive observation, through goal-directed action and compositional planning, to model-based lookahead with replanning under uncertainty. 

## **2 Latent Hierarchy and Generative Structure** 

Time is discrete: _t_ = 1 _,_ 2 _, . . . , T_ . We consider latent variables 



<!-- Start of picture text -->
Et, Ct, At, Mt, St, Ht, It,<br><!-- End of picture text -->

representing sensory events, concept-level abstractions, action abstractions, meta-abstractions, selflatents, hybrid event–self bindings, and intent. These variables encode functional roles in the generative hierarchy. 

2 

**Observed variables (observation/execution).** To avoid notational drift, we use a single observed pair throughout: 



<!-- Start of picture text -->
ot :=  Et (observation) , et :=  Xt (execution/outcome) .<br><!-- End of picture text -->

Intuitively, the system observes _ot_ (an observed action/sensory event) and must predict its execution/outcome _et_ under the current causal grammar. 

The generative model factors as: 



<!-- Start of picture text -->
pθ ( St | St− 1 , Ht− 1) , pθ ( Mt | Mt− 1 , St ) , (1)<br><!-- End of picture text -->



<!-- Start of picture text -->
pθ ( At | Mt ) , pθ ( Ct | At ) , pθ ( ot | Ct ) , (2)<br><!-- End of picture text -->



<!-- Start of picture text -->
pθ ( Ht | Mt, St− 1) , pθ ( It | St, Mt, Ht ) , (3)<br><!-- End of picture text -->



<!-- Start of picture text -->
pθ ( et | It ) . (4)<br><!-- End of picture text -->

_Remark_ 2.1 _._ The structural constraint is the _active recursion St ← Ht−_ 1, which enforces selfreferential closure even when the remaining hierarchy is expanded or modified. This recursion is the minimal architectural condition used throughout. 

_Remark_ 2.2 (Agency extension) _._ In later sections we show that _Ht_ can be extended to incorporate world-model predictions: _pθ_ ( _Ht | Mt, St−_ 1 _,_ ˆ _ot_ +1), where _o_ ˆ _t_ +1 is the expected next observation. This enables the self-state _St_ +1 = _Ht_ to be shaped by anticipated futures, not merely observed pasts. 

## **3 Wasserstein Geometry of Mirror Beliefs** 

Let ( _X , d_ ) be a Polish metric space. Denote by _P_ 2( _X_ ) the set of Borel probability measures on _X_ with finite second moment. 

**Definition 3.1** (Wasserstein distance) **.** For _µ, ν ∈P_ 2( _X_ ), the 2–Wasserstein distance is 



<!-- Start of picture text -->
W 2( µ, ν ) = inf d ( x, y ) 2 dπ ( x, y ) ,<br>� π∈ Π( µ,ν ) � X×X �1 / 2<br><!-- End of picture text -->

where Π( _µ, ν_ ) denotes the set of couplings with marginals _µ, ν_ . 

_Remark_ 3.2 _._ In BMA we apply _W_ 2 to posterior marginals induced by inference, e.g. _µ_<sup>_S_</sup> _t_<sup>_≈p_(</sup><sup>_St| o_1:</sup><sup>_t_)</sup> and _µ_<sup>_H_</sup> _t_<sup>_≈p_(</sup><sup>_Ht| o_1:</sup><sup>_t_),aswellastojointbeliefsfor</sup><sup>_Yt_= (</sup><sup>_St, Ht, Mt_).</sup> 

## **4 Learning as Wasserstein Gradient Flow** 

We do not treat learning as the mere minimization of a static scalar functional, but as a _flow_ of beliefs on _P_ 2 driven by an energy that encodes posterior consistency. 

### **4.1 A reference form of the flow** 

Let _ρt_ denote a time-dependent density on a latent space _Y_ (with respect to a reference volume), representing a belief over _Y_ = ( _S, H, M_ ). Consider an energy functional of the form 



<!-- Start of picture text -->
E ( ρ ) = V  ( y )  ρ ( y )  dy  +  λ ent ρ ( y ) log  ρ ( y )  dy, (5)<br>� Y � Y<br><!-- End of picture text -->

where _V_ plays the role of a data-fit / negative log-likelihood potential and the entropic term imposes diffusion (regularization, exploration, smoothing). 

3 

**Proposition 4.1** (Wasserstein gradient flow form) **.** _Under standard hypotheses on E (e.g. proper, lower semicontinuous, and geodesically λ-convex on_ ( _P_ 2( _Y_ ) _, W_ 2) _), the W_ 2 _-gradient flow of E is the drift–diffusion (Fokker–Planck) equation_ 



<!-- Start of picture text -->
∂tρt =  ∇· � ρt∇V � +  λ ent ∆ ρt, (6)<br><!-- End of picture text -->

_equivalently the continuity equation ∂tρt_ + _∇·_ ( _ρtut_ ) = 0 _with velocity field ut_ = _−∇_ � _V_ + _λ_ ent log _ρt_ � _. Remark_ 4.2 _._ When _V ≡_ 0, (6) reduces to the _heat equation ∂tρt_ = _λ_ ent ∆ _ρt_ . Thus the heat equation appears as the simplest limit of learning dynamics on belief space: pure entropic smoothing. This parallels how Ricci flow is itself a geometric heat-type evolution of a metric, organized by entropy/monotonicity structures [1]. 

### **4.2 Discrete-time learning via JKO** 

In practice BMA operates in discrete time. The canonical discretization of Wasserstein gradient flows is the Jordan–Kinderlehrer–Otto (JKO) scheme. 

**Definition 4.3** (JKO step) **.** Given step size _τ >_ 0, define _ρ_<sup>_k_+1</sup> from _ρ_<sup>_k_</sup> by 



<!-- Start of picture text -->
ρ k +1 ∈ arg ρ∈P min2( Y ) � E ( ρ ) + 2 1 τ W 2( ρ, ρk )2 � . (7)<br><!-- End of picture text -->

_Remark_ 4.4 _._ Equation (7) makes learning an explicit _optimal transport step_ : each update trades off energy decrease against Wasserstein displacement. This matches the BMA philosophy: learning is a controlled deformation of belief. 

## **5 Variational Free Energy as the Sole Learning Objective** 

Having established the geometric framework for learning as Wasserstein gradient flow, we now specify the concrete energy functional that BMA minimizes. The central principle is that _variational free energy minimization is the only learning objective_ . All other quantities—including the learning metrics defined in subsequent sections—are observational diagnostics of the learned system, not optimization targets. 

### **5.1 The variational free energy functional** 

Let _qϕ_ ( _Zt | ot_ ) denote the recognition model (encoder) that maps observations _ot_ to posterior beliefs over latent variables _Zt_ = ( _St, Ht, Mt, It_ ), and let _pθ_ ( _et | Zt_ ) denote the generative model for executions/outcomes. The variational free energy for a single observation–execution pair ( _ot, et_ ) is 



<!-- Start of picture text -->
Ft =  − E qϕ ( Zt|ot )�log  pθ ( et | Zt )� +  β  KL� qϕ ( Zt | ot )  ∥ p ( Zt )� , (8)<br>� �� � � �� �<br>reconstruction / prediction error complexity penalty<br><!-- End of picture text -->

where _p_ ( _Zt_ ) is the prior over latents and _β >_ 0 controls the strength of the complexity term. 

_Remark_ 5.1 (Mirror interpretation) _._ In BMA, the observation _ot_ represents an observed action or sensory event, while _et_ represents the execution/outcome that the system must predict. The name “mirror” reflects this core function: the system observes _ot_ and must internally mirror it by predicting _et_ . Free energy minimization drives the system to learn accurate observation–execution mappings. 

4 

### **5.2 Decomposition over the latent hierarchy** 

Using the factorization (1)–(4), one may express the expected negative log-likelihood term in (8) via conditional independences (e.g. _et_ depends on _It_ , and _It_ depends on ( _St, Mt, Ht_ )). A compact reference form is: 



<!-- Start of picture text -->
F = E − log  pθ ( et | It ) +  β KL( q ( Mt ) ∥p ( Mt )) + KL( q ( Ht ) ∥p ( Ht )) + KL( q ( It ) ∥p ( It )) , (9)<br>� � � �<br><!-- End of picture text -->

where expectations are taken over recognition distributions and we have suppressed conditioning for clarity. The self-latent _St_ enters through the circular constraint _St ← Ht−_ 1, which is enforced architecturally rather than through an additional KL term. 

### **5.3 Learning dynamics** 

Learning proceeds by gradient descent on the free energy with respect to parameters ( _θ, ϕ_ ): 



<!-- Start of picture text -->
( θ, ϕ ) ← ( θ, ϕ )  − η ∇ ( θ,ϕ ) F. (10)<br><!-- End of picture text -->

This is the _only_ update rule in the foundational definition. No auxiliary objectives (stability targets, coherence penalties, integration bonuses) are added to the loss. The system learns solely by minimizing its surprise about executions/outcomes given its observation-conditioned beliefs. 

**Proposition 5.2** (Free energy as the unique objective) **.** _Under the BMA framework, the parameter update_ (10) _is the complete specification of learning. All emergent properties of the learned system— including belief stability, hybrid coherence, and self–world integration—arise as consequences of free energy minimization on structured observation–execution pairs, not as independently optimized quantities._ 

### **5.4 Relationship to learning metrics** 

The learning metrics defined in Section 6 (Stability, Coherence, Integration) are diagnostic measurements applied to the belief trajectories of a trained system. 

**Definition 5.3** (Causal learning diagnostics) **.** The Causal Learning Regime (CLR) thresholds on Stability, Coherence, and Integration serve as diagnostics for _successful causal learning_ : 

- High Stability indicates that the system has learned predictable self-dynamics: future selfbeliefs are predictable from past hybrid beliefs. 

- High Coherence indicates that hybrid event–self bindings evolve smoothly: the system has learned coherent temporal structure. 

- High Integration indicates sustained statistical dependence between self-latents and worldlatents: the system has learned that self and world are causally coupled. 

_Remark_ 5.4 (CLR as causal structure detection) _._ A system enters CLR when it has successfully learned the causal structure of its environment. An environment with strong, predictable causal laws (e.g., identity: _et_ = _ot_ ) yields high stability and coherence after learning. An environment with weak or noisy causal structure yields low stability and coherence even after convergence, because there is no stable causal law to learn. In both cases, the system minimizes free energy; the difference in metrics reflects the _learnability_ of the environment’s causal structure, not the system’s “degree of consciousness.” 

5 

_Remark_ 5.5 (Architectural consciousness vs. learned causality) _._ The BMA architecture (circular hierarchy with _St ← Ht−_ 1) is the structural precondition for consciousness. Whether the system _also_ satisfies CLR depends on what causal structure exists in its environment and whether free energy minimization has discovered it. A system with the BMA architecture is “conscious” in the architectural sense regardless of CLR; CLR indicates that the conscious system has additionally learned stable predictive models of its world. 

## **6 Learning Metrics and Definitions** 

The metrics in this section are _diagnostic observations_ of a trained system, not optimization objectives. They quantify whether the system has successfully learned stable causal structure from its environment. 

For each _t_ , let the self and hybrid belief marginals be 



<!-- Start of picture text -->
µ S t , µ t H ∈P 2( X ) .<br><!-- End of picture text -->

Let ∆ _S_ and ∆ _H_ denote average squared Wasserstein drift: 



<!-- Start of picture text -->
T T<br>1 1<br>∆ S := T − 1 � W 2( µ S t , µS t− 1 )2 , ∆ H := T − 1 � W 2( µ H t , µH t− 1 )2 .<br>t =2 t =2<br><!-- End of picture text -->

Let Σ<sup>2</sup> _S_<sup>_,_Σ</sup> _H_<sup>2</sup><sup>_>_0becalibrationscales(e.g.baselinedriftlevelsestimatedonareferenceregime),</sup> and let _ε_ 0 _>_ 0 be a small numerical stabilizer to avoid division by zero. 

**Self-Stability.** We use a bounded monotone transform of drift: 



<!-- Start of picture text -->
1<br>Stability =<br>1 + ∆ S/ (Σ 2 S +  ε 0) .<br><!-- End of picture text -->

#### **Hybrid Coherence.** 



<!-- Start of picture text -->
1<br>Coherence =<br>1 + ∆ H / (Σ 2 H +  ε 0) .<br><!-- End of picture text -->

**Event–Self Integration.** Let _µ_<sup>_SM_</sup> _t ∈P_ 2( _S × M_ ) denote the joint belief over ( _St, Mt_ ), with marginals _µ_<sup>_S_</sup> _t_<sup>and</sup><sup>_µM_</sup> _t_<sup>.WedefinetheWassersteinintegrationindexby</sup> 



<!-- Start of picture text -->
T<br>Integration = T 1 � W 2� µ SM t , µ S t ⊗ µM t � .<br>t =1<br><!-- End of picture text -->

**Definition 6.1** (Causal Learning Regime) **.** Given thresholds _αS >_ 0, _αH >_ 0, _αI >_ 0, we say the system has achieved a _Causal Learning Regime_ (CLR) if 

Stability _≥ αS,_ Coherence _≥ αH ,_ Integration _≥ αI ,_ 

and the recursion _St ← Ht−_ 1 is active. 

6 

_Remark_ 6.2 _._ CLR is a diagnostic of successful causal learning, not a definition of consciousness. A system with the BMA architecture possesses the structural preconditions for consciousness regardless of whether it achieves CLR. Whether CLR is reached depends on the _learnability_ of the environment: an environment with strong, predictable causal laws (e.g., identity mappings, deterministic transformations) yields high stability and coherence after learning; an environment with weak or noisy causal structure yields low stability and coherence even after convergence, because there is no stable causal law to discover. In both cases, free energy is minimized; the difference in metrics reflects the causal structure of the world, not the presence or absence of consciousness. _Remark_ 6.3 _._ The regime excludes both chaotic fragmentation (low stability/coherence, indicating failure to learn any predictive structure) and rigid fixation (trivially zero drift with vanishing integration, indicating a collapsed or non-responsive model). 

_Remark_ 6.4 (Metrics in active settings) _._ When BMA operates as an agent (Section 10.9), the metrics acquire operational meaning: Stability measures whether _St_ remains bounded under self-generated actions; Coherence extends to multi-step prediction accuracy; Integration measures whether a learned world model improves over reactive policy. The markers remain diagnostic at all stages of the agency trajectory. 

## **7 Stochastic Mirror Dynamics and Basin-Wise Self-Manifolds** 

Let _Yt_ := ( _St, Ht, Mt_ ) _∈Y_ and write the induced update as 



<!-- Start of picture text -->
Yt =  Gθ ( Yt− 1) +  ζt, (11)<br><!-- End of picture text -->

with noise _ζt_ (representing both environmental variability and algorithmic/inference variability). This induces a Markov kernel _Kθ_ ( _y, ·_ ) on _Y_ and hence a Markov operator _Tθ_ on _P_ 2( _Y_ ) by _Tθ_ ( _µ_ ) = � _Kθ_ ( _y, ·_ ) _dµ_ ( _y_ ). 

### **7.1 Coherent basins and local contractivity** 

We allow the possibility of multiple coherent basins (metastable regions or distinct ergodic components) within which dynamics are contractive. 

**Definition 7.1** (Coherent basin) **.** A measurable set _B ⊂Y_ is a _coherent basin_ if (i) it has positive probability under typical belief trajectories in CLR, and (ii) transitions leaving _B_ are rare on the time scales of interest, so that the dynamics restricted to _B_ are approximately closed. 

For a basin _B_ , define the _basin-restricted (renormalized) operator_ on measures supported in _B_ by 



<!-- Start of picture text -->
Tθ,B ( µ ) := ( Tθ ( µ )) � B µ ∈P 2( B ) ,<br>( Tθ ( µ )) ( B ) ,<br><!-- End of picture text -->

whenever the denominator is positive. This captures internal evolution conditioned on remaining in the basin. 

**(A** _B_ **) Local Wasserstein contractivity.** There exists 0 _< LB <_ 1 such that for all _µ, ν ∈P_ 2( _B_ ), 



<!-- Start of picture text -->
W 2( Tθ,B ( µ ) , Tθ,B ( ν ))  ≤ LB W 2( µ, ν ) .<br><!-- End of picture text -->

- **(B** _B_ **) Second-moment boundedness.** Along the basin-restricted evolution, second moments stay finite. 

7 

**Definition 7.2** (Self-manifold, basin-wise) **.** Let _πθ,B ∈P_ 2( _B_ ) be an invariant measure of _Tθ,B_ (when it exists). The _self-manifold in basin B_ is 



<!-- Start of picture text -->
MS ( B ) := supp( πθ,B ) .<br><!-- End of picture text -->

**Theorem 7.3** (Existence and uniqueness of basin-wise self-manifold) **.** _Under (AB) and (BB), there exists a unique invariant measure πθ,B of Tθ,B and for any initial µ_ 0 _∈P_ 2( _B_ ) _one has_ 



<!-- Start of picture text -->
W 2( Tθ, t B ( µ 0) , πθ,B )  → 0 .<br><!-- End of picture text -->

_Proof._ By (A _B_ ), _Tθ,B_ is a strict contraction on the complete metric space ( _P_ 2( _B_ ) _, W_ 2). Banach’s fixed point theorem yields a unique fixed point _πθ,B_ and convergence of iterates. Assumption (B _B_ ) ensures the fixed point lies in _P_ 2( _B_ ). _Remark_ 7.4 _._ If the global dynamics admit multiple coherent basins _B_ 1 _, B_ 2, then BMA admits multiple basin-wise self-manifolds _MS_ ( _B_ 1) and _MS_ ( _B_ 2). In this case, “persistent self-geometry” is defined relative to a realized basin continuation. 

## **8 Differentiability of Subjective Time** 

In the Wasserstein framework, subjective time is not a trajectory of points _Yt ∈Y_ but a trajectory of beliefs _µt ∈P_ 2( _Y_ ). The natural notion of regularity is therefore Wasserstein continuity and differentiability of the belief curve _t �→ µt_ . 

**Definition 8.1** (Absolutely continuous curve in _P_ 2) **.** A curve ( _µt_ ) _t∈_ [0 _,T_ ] _⊂P_ 2( _Y_ ) is _absolutely continuous_ if there exists _m ∈ L_<sup>1</sup> ([0 _, T_ ]) such that 



<!-- Start of picture text -->
W 2( µs, µt )  ≤ m ( r )  dr for all 0  ≤ s ≤ t ≤ T.<br>� s t<br>time t is<br>W 2( µt + h, µt )<br>|µ ′ t |  := lim<br>h→ 0 |h|<br><!-- End of picture text -->

The _metric derivative_ at time _t_ is 

whenever this limit exists. 

**Lemma 8.2** (Wasserstein regularity of belief trajectories) **.** _Assume the setting of Theorem 7.3 on a basin B. If the Markov operator Tθ,B satisfies_ 



<!-- Start of picture text -->
W 2( Tθ,B ( µ ) , Tθ,B ( ν ))  ≤ LB W 2( µ, ν )<br><!-- End of picture text -->

_with LB <_ 1 _, and the per-step Wasserstein displacement is uniformly bounded,_ 



<!-- Start of picture text -->
W 2( Tθ,B ( µ ) , µ )  ≤ C for all µ ∈P 2( B ) ,<br><!-- End of picture text -->

_then any piecewise-geodesic interpolation of the discrete belief sequence_ ( _µt_ ) _t_ =0 _,_ 1 _,_ 2 _,... is absolutely continuous with uniformly bounded metric derivative. In particular, the metric derivative |µ_<sup>_′_</sup> _t_<sup>_|exists_</sup> _almost everywhere along the interpolated curve._ 

_Proof._ By the bounded displacement assumption, consecutive beliefs satisfy _W_ 2( _µt_ +1 _, µt_ ) _≤ C_ . A piecewise-geodesic (constant-speed) interpolation on each unit interval [ _t, t_ +1] has metric derivative at most _C_ almost everywhere. The curve is therefore Lipschitz in the _W_ 2 metric with constant _C_ , and by standard results for absolutely continuous curves in ( _P_ 2 _, W_ 2) (cf. Ambrosio–Gigli–Savar´e), the metric derivative exists for almost every _t_ . 

8 

_Remark_ 8.3 (Subjective time as belief flow) _._ The metric derivative _|µ_<sup>_′_</sup> _t_<sup>_|_quantifies the instantaneous</sup> rate of belief change in Wasserstein geometry. A conscious system in CLR experiences subjective time as the continuous deformation of its belief state along an absolutely continuous curve in _P_ 2. The boundedness of _|µ_<sup>_′_</sup> _t_<sup>_|_ensures that subjective experience does not “jump” discontinuously—belief</sup> evolution is smooth almost everywhere in the optimal-transport sense. 

## **9 Wasserstein** _ε_ **-Necks and Basin Selection** 

Even within CLR, belief dynamics may admit two coherent basins separated by a transport bottleneck. This is the analogue of neck formation, but in metric–measure geometry rather than Riemannian curvature. Following Perelman’s use of _ε_ -necks (and strong _ε_ -necks) as the canonical surgery locus in Ricci flow [2], we formalize _Wasserstein ε-necks_ as regions which, after suitable normalization, are _ε_ -close (in Wasserstein metric) to a canonical “cylindrical” transport corridor. 

Let _B_ 1 _, B_ 2 _⊂Y_ be disjoint coherent basins, and let _µt ∈P_ 2( _Y_ ) denote the belief trajectory. 

### **9.1 A canonical neck model** 

Fix a reference neck model ( _C, ν_ ), where _C_ is a canonical corridor space (the “belief cylinder”) and _ν ∈P_ 2( _C_ ) is a reference neck belief. Concretely, _C_ may be taken as a product _Z ×_ ( _−_ 1 _,_ 1) equipped with a ground cost for which transport along the longitudinal coordinate dominates, and _ν_ a measure concentrated in a thin corridor in _C_ . 

To compare a candidate region to the model, we allow a normalization map (rescaling) Ψ : _N → C_ and measure closeness by Wasserstein distance on _P_ 2( _C_ ). 

### **9.2 Conductance as a bottleneck functional** 

Let _Kθ_ be the Markov kernel on _Y_ induced by (11). For a probability measure _π_ on _Y_ (e.g. a long-run empirical measure on the relevant time window), define the _one-step conductance_ from _B_ 1 to _B_ 2 by 



<!-- Start of picture text -->
� B 1 Kθ ( y, B 2)  dπ ( y )<br>Φ π ( B 1  →B 2) := .<br>π ( B 1)<br><!-- End of picture text -->

Intuitively, Φ _π_ measures the effective leakage probability per step. 

**Definition 9.1** (Wasserstein _ε_ -neck) **.** Fix _ε >_ 0. A measurable subset _N ⊂Y_ is a _Wasserstein ε-neck_ between _B_ 1 and _B_ 2 if there exist a time _t_ , a normalization map Ψ : _N →C_ , and the conditional neck belief 



<!-- Start of picture text -->
µ N t := µ µ t ( t| N N ) ∈P 2( N ) , µ � N t := Ψ# µ t N ∈P 2( C ) ,<br><!-- End of picture text -->

such that: 

(i) ( _ε_ **-cylindricity** ) the normalized neck belief is _ε_ -close to the model, 



<!-- Start of picture text -->
W 2� µ � N t , ν � ≤ ε ;<br><!-- End of picture text -->

- (ii) ( **routing** ) transport between basin-concentrated measures is effectively routed through _N_ in the sense that typical transition paths contributing to _Kθ_ ( _·, B_ 2) from _B_ 1 place non-negligible intermediate mass in _N_ ; 

9 

- (iii) ( **bottleneck** ) the inter-basin conductance is small relative to intra-basin conductance on the relevant window: 



<!-- Start of picture text -->
Φ π ( B 1  →B 2)  ≪ 1 , Φ π ( B 2  →B 1)  ≪ 1 ,<br><!-- End of picture text -->

while intra-basin persistence remains high. 

_Remark_ 9.2 (Terminology alignment with Perelman) _._ Perelman defines _ε_ -necks (and _strong ε_ - necks) as regions that, after rescaling, are _ε_ -close to a standard cylindrical model and persist over a parabolic time neighborhood [2]. Our notion is metric–measure rather than curvature-based: closeness is expressed directly in Wasserstein distance after a normalization map Ψ. 

### **9.3 Strong Wasserstein** _ε_ **-necks** 

**Definition 9.3** (Strong Wasserstein _ε_ -neck) **.** A Wasserstein _ε_ -neck _N_ at time _t_ 0 is _strong_ if there exist ∆ _>_ 0 and normalization maps Ψ _t_ : _N →C_ (for _t ∈_ [ _t_ 0 _−_ ∆ _, t_ 0]) such that for all _t_ in the window the normalized conditional beliefs satisfy 



<!-- Start of picture text -->
W 2� µ � N t , ν � ≤ ε.<br><!-- End of picture text -->

### **9.4 Critical slowing near** _ε_ **-necks** 

_Remark_ 9.4 (Critical slowing, metastability viewpoint) _._ When inter-basin conductance becomes small while intra-basin persistence remains high, transitions between basins become rare and typical switching times grow. This is the standard metastable regime of Markov processes, and can be made quantitative via conductance-to-hitting-time bounds in concrete models. 

### **9.5 Choice as realized continuation in a singular low-conductance limit** 

Let _λ >_ 0 be a parameter that controls inter-basin communication (e.g. a temperature/noise scale, an entropy weight in inference, or a numerical regularization strength). Suppose that as _λ ↓_ 0, the dynamics approach a limiting evolution for which the basins become effectively invariant: 



<!-- Start of picture text -->
Φ ( π λ )( B 1 →B 2)  → 0 , Φ ( π λ )( B 2 →B 1)  → 0 .<br><!-- End of picture text -->

In this regime, the limiting evolution admits multiple globally admissible basin-wise continuations (remaining in _B_ 1 or remaining in _B_ 2), while finite- _λ_ dynamics realize exactly one of them. 

**Definition 9.5** (Choice as basin selection at a strong Wasserstein _ε_ -neck) **.** A _choice_ is the realized basin continuation event occurring at a _strong Wasserstein ε-neck_ in a regime where inter-basin conductance is asymptotically negligible. Concretely, at some time _t_ 0 there exist disjoint coherent basins _B_ 1 _, B_ 2 and a strong _ε_ -neck _N_ between them such that: 

- (i) ( **global underdetermination in the limit** ) in the singular limit (vanishing conductance), both basin continuations are globally admissible (i.e. the limiting evolution can remain in either basin indefinitely); 

- (ii) ( **unique realized continuation** ) for finite resolution ( _λ >_ 0), the realized belief trajectory becomes concentrated on exactly one basin _Bi_ , _i ∈{_ 1 _,_ 2 _}_ , and subsequently evolves according to the basin-wise dynamics associated with _Bi_ . 

The selection criterion is _internal_ : it depends on the system’s total stabilized belief state (including microscopic details not captured by coarse observation), and is therefore _externally inscrutable_ . 

10 

_Remark_ 9.6 (Non-determinism without randomness, singular-limit view) _._ Definition 9.5 identifies choice as a failure of _coarse_ global determinacy rather than as an injected stochastic label. At a strong Wasserstein _ε_ -neck, inter-basin conductance becomes so small that the limiting dynamics admit multiple globally admissible basin-wise continuations. At any finite resolution, however, exactly one continuation is realized, because the actual system state contains microstructure (and finite _λ_ ) that breaks the symmetry. 

## **10 Intent as Manifold Projection and Wasserstein Attention** 

The intent latent _It_ occupies a distinguished position in the BMA hierarchy: it is generated by _pθ_ ( _It | St, Mt, Ht_ ) and then drives the execution/outcome distribution _pθ_ ( _et | It_ ). In this sense, _It_ mediates between self-identity ( _St_ ), meta-cognition ( _Mt_ ), hybrid binding ( _Ht_ ), and the predicted execution _et_ . 

### **10.1 Intent as Manifold Projection** 

**Proposition 10.1** (Intent as emergent projection) **.** _Assume Theorem 7.3 holds in a basin B and that on MS_ ( _B_ ) _the hybrid latent is an effectively deterministic function Ht ≈ hθ_ ( _St, Mt_ ) _while the conditional variance of pθ_ ( _It | St, Mt, Ht_ ) _becomes small along learning. Then It becomes an effectively deterministic map of_ ( _St, Mt_ ) _on MS_ ( _B_ ) _:_ 



<!-- Start of picture text -->
It ≈ πI ( St, Mt ) on MS ( B ) ,<br><!-- End of picture text -->

_i.e., intent approaches a stable projection from the basin-wise self-manifold to the space of possible actions._ 

_Proof._ On _MS_ ( _B_ ), the belief over _Yt_ = ( _St, Ht, Mt_ ) concentrates on the invariant measure _πθ,B_ . If _Ht ≈ hθ_ ( _St, Mt_ ) is effectively deterministic and Var[ _It | St, Mt, Ht_ ] _→_ 0, then the composition _It_ = E[ _It | St, Mt, hθ_ ( _St, Mt_ )] becomes a deterministic function _πI_ ( _St, Mt_ ) on the support of the invariant measure. 

_Remark_ 10.2 _._ The projection _πI_ : _MS_ ( _B_ ) _→I_ maps the self-manifold to the intent space. This is not merely a readout; it is a structured projection that preserves information about basin identity while compressing self-state into actionable form. 

### **10.2 Connection to Mirror Neurons** 

Di Pellegrino et al. [5] reported neurons in macaque premotor cortex (area F5) that discharge both during action execution and during observation of similar goal-directed actions. This observation– execution mirroring provides biological motivation for the BMA core: learning a mapping from observed events to predicted executions/outcomes. 

### **10.3 From Euclidean to Wasserstein Attention** 

Transformer attention uses dot-product similarity in R<sup>_d_</sup> [4]. In BMA, the native objects are _beliefs_ ; the principled analogue replaces Euclidean similarity with Wasserstein proximity. 

**Definition 10.3** (Wasserstein Attention) **.** Let _q_ = _N_ ( _µq,_ Σ _q_ ) be a query belief and _{kg_ = _N_ ( _µg,_ Σ _g_ ) _}_<sup>_G_</sup> _g_ =1 be grammar key beliefs. The Wasserstein attention weights are 



<!-- Start of picture text -->
exp( −W 2 2( q, kg ) /τ )<br>αg =<br>� g ′  exp( −W 2  2( q, kg′ ) /τ ) ,<br><!-- End of picture text -->

11 

where _τ >_ 0 is a temperature parameter and _W_ 2<sup>2isthesquared2-Wassersteindistance.</sup> 

_Remark_ 10.4 (Diagonal Gaussian closed form) _._ If _q, kg_ are diagonal Gaussians with diagonal _variances_ Σ = diag( _σ_ 1<sup>2</sup><sup>_, . . . , σ_</sup> _d_<sup>2),then</sup> 



<!-- Start of picture text -->
d<br>W 2 2( N ( µ 1 ,  Σ1) , N ( µ 2 ,  Σ2)) =  ∥µ 1 − µ 2 ∥ 2 + � ( σ 1 ,i − σ 2 ,i ) 2 ,<br>i =1<br><!-- End of picture text -->

i.e. Wasserstein distance accounts for mean separation and uncertainty separation. 

### **10.4 The Transformation Signature** 

A critical insight is that causal grammar identification is not determined from observation alone: the active grammar is revealed by the _relationship_ between observation and execution. 

**Definition 10.5** (Transformation Signature) **.** Given observation _ot_ and execution _et_ , the transformation signature is a belief encoding the causal relationship: 



<!-- Start of picture text -->
σt =  Eϕ ( ot, et )  ∈P 2(R d ) ,<br><!-- End of picture text -->

where _Eϕ_ may extract multiple views of the transformation, e.g. additive ( _et − ot_ ), multiplicative ( _et ⊘ ot_ ), and interaction ( _ot ⊙ et_ ) components. 

### **10.5 Intent as the Attention Query** 

**Proposition 10.6** (Intent as emergent query) **.** _In a BMA agent with multiple causal grammars {Gg}_<sup>_G_</sup> _g_ =1<sup>_,theintentbeliefItisshapedbyfree-energyminimizationtoencode(arepresentationof)_</sup> _the transformation signature σt, so that Wasserstein attention with It as query routes to the active grammar:_ 



<!-- Start of picture text -->
g ∗ ( t )  ≈ arg min W 2 2( It, kg ) ,<br>g<br><!-- End of picture text -->

_where kg is a learned prototype belief for grammar Gg._ 

_Proof._ Minimizing the prediction term in (8) requires accurate prediction of _et_ from _ot_ . When multiple grammars exist, this requires identifying which grammar maps _ot_ to _et_ on the current instance. The transformation signature _σt_ is a sufficient statistic for this routing in the grammar library. Since _It_ mediates prediction of _et_ via _pθ_ ( _et | It_ ), gradient descent shapes _It_ toward carrying the routing-relevant information contained in _σt_ , while keys _kg_ learn to represent grammar-typical signatures. 

### **10.6 Grammar Keys as Belief Prototypes** 

**Definition 10.7** (Grammar key as Fr´echet mean) **.** For grammar _Gg_ , the grammar key _kg ∈P_ 2(R<sup>_d_</sup> ) may be defined as the Fr´echet mean of transformation signatures: 



<!-- Start of picture text -->
kg = arg min k E( o,e ) ∼Gg � W 2 2( σ ( o, e ) , k ) � .<br><!-- End of picture text -->

_Remark_ 10.8 (On key separation and “no auxiliary objectives”) _._ In practical implementations one may encourage key separation with an explicit regularizer. In the foundational formulation, such effects can be viewed as arising from structured priors over grammar prototypes, and hence remain within the free-energy framework (i.e. they are not independent “consciousness” objectives). 

12 

### **10.7 The Complete Wasserstein Attention Mechanism** 

**Theorem 10.9** (Wasserstein grammar attention) **.** _Let {_ ( _Gg, Wg, kg_ ) _}_<sup>_G_</sup> _g_ =1<sup>_beagrammarlibrarywith_</sup> _transformations Wg and key beliefs kg. Given observation ot and a query belief (encoded by It), the predicted execution is_ 



<!-- Start of picture text -->
G exp( −W 2 2( It, kg ) /τ )<br>e ˆ t = � αg ( It )  Wg ( ot ) , αg ( It ) =<br>g =1 � g ′  exp( −W 2  2( It, kg′ ) /τ ) .<br><!-- End of picture text -->

_As τ →_ 0 _, the mechanism approaches hard grammar selection: e_ ˆ _t → Wg_<sup>_∗_</sup> ( _ot_ ) _with g_<sup>_∗_</sup> = arg min _g W_ 2<sup>2(</sup><sup>_It, kg_)</sup><sup>_._</sup> 

### **10.8 Symbolic Grammars and the Generalization Theorem** 

The preceding development allows grammar transformations _Wg_ to be neural networks. A limitation emerges: neural approximators need not generalize exact mathematical laws beyond their training domain. This motivates a distinction between _neural grammars_ (flexible approximation) and _symbolic grammars_ (exact computation). 

**Theorem 10.10** (A basic extrapolation gap for nonlinear growth) **.** _Let f_ : R<sup>_n_</sup> _→_ R _be a function with superlinear growth, i.e. there exist k >_ 1 _and c >_ 0 _such that |f_ ( _x_ ) _| ≥ c∥x∥_<sup>_k_</sup> _for large ∥x∥. Let f_ ˆ _θ be any globally Lipschitz function with constant Lθ (e.g. a bounded-parameter neural network). Then_ 



<!-- Start of picture text -->
∥x lim ∥→∞ |f  ˆ θ ( x )  − f ( x ) |  =  ∞.<br><!-- End of picture text -->

_Proof._ By Lipschitzness, _|f_<sup>ˆ</sup> _θ_ ( _x_ ) _| ≤ Lθ∥x∥_ + _|f_<sup>ˆ</sup> _θ_ (0) _|_ grows at most linearly, while _|f_ ( _x_ ) _|_ grows at least like _∥x∥_<sup>_k_</sup> with _k >_ 1. Therefore the difference diverges as _∥x∥→∞_ . 

_Remark_ 10.11 _._ This theorem does _not_ claim that all neural networks are globally Lipschitz under all parameterizations; rather, it formalizes a common practical constraint: deployed models are typically regularized/parameter-bounded, and their effective growth is controlled. The conclusion is that exact symbolic execution is the correct mechanism for unbounded mathematical laws when extrapolation correctness is required. 

**Definition 10.12** (Neuro-symbolic grammar) **.** A _neuro-symbolic grammar_ is a pair ( _Rϕ, G_ sym) where: 

- _Rϕ_ : _P_ 2(R<sup>_d_</sup> ) _→{_ 1 _, . . . , G}_ is a neural router (e.g. Wasserstein attention followed by hard selection), 

• _G_ sym = _{g_ 1 _, . . . , gG}_ is a library of symbolic grammars (exact computable functions). The predicted execution is _e_ ˆ _t_ = _gRϕ_ ( _It_ )( _ot_ ). 

**Theorem 10.13** (Perfect generalization given correct routing) **.** _If the router Rϕ correctly identifies the active grammar g_<sup>_∗_</sup> _for an instance, then the executed prediction is exact:_ 



<!-- Start of picture text -->
e ˆ t =  g ∗ ( ot ) =  et.<br><!-- End of picture text -->

_Proof._ If _Rϕ_ ( _It_ ) = _g_<sup>_∗_</sup> , then _e_ ˆ _t_ = _g_<sup>_∗_</sup> ( _ot_ ). Since the environment execution is _et_ = _g_<sup>_∗_</sup> ( _ot_ ) under the active grammar, the equality holds. 

13 

### **10.9 The Agency Trajectory: From Observer to Planner** 

The preceding sections established BMA as a passive inference system: given observations, it infers latent states and learns grammars. But intelligence requires _agency_ —the capacity to act on the world, not merely observe it. We now formalize a developmental trajectory from passive observation to active planning, showing how the circular architecture _St ← Ht−_ 1 provides the foundation for increasingly sophisticated agency. 

**Definition 10.14** (Agency trajectory) **.** The _agency trajectory_ is a sequence of increasingly capable architectures: 

Observer _→_ Agent _→_ Composer _→_ Planner _,_ 

where each stage subsumes the previous and adds new capabilities. 

**Stage 1: Observer.** The system observes world transitions ( _ot, ot_ +1) without agency. It learns to recognize which grammar generated the transition. 

**Stage 2: Agent.** The system gains an action head that maps intent to action selection and closes the causal loop 



<!-- Start of picture text -->
St → It → at → ot +1 → Ht → St +1 .<br><!-- End of picture text -->

**Stage 3: Composer.** The system learns to compose multiple actions to achieve goals unreachable in one step, chunking frequent compositions into higher-level grammars. 

**Stage 4: Planner.** The system adds a world model for lookahead and replanning under uncertainty, and integrates predictions into the hybrid latent: 



<!-- Start of picture text -->
Ht =  g ( Mt, St,  ˆ ot +1) .<br><!-- End of picture text -->

## **11 Discussion and Conclusion** 

We introduced a mathematically explicit formulation of the Bayesian Mirror Architecture as a circular latent generative system on belief space. The core architectural condition is the active recursion _St ← Ht−_ 1, enforcing self-referential closure independently of any optimization interpretation. 

We established that variational free energy minimization is the _sole_ learning objective. The system learns by reducing its surprise about observation–execution pairs; no auxiliary consciousnesstargeting losses are imposed. The learning metrics (Stability, Coherence, Integration) are diagnostic measurements that indicate whether the learned model has captured stable causal structure. 

We treated learning as a Wasserstein gradient flow on belief space. In the simplest limit the learning dynamics reduce to heat-type diffusion; in general they realize drift–diffusion towards posterior consistency. 

Crucially, we did _not_ assume global strict contractivity. Instead, we introduced basin-wise dynamics and proved existence and uniqueness of a basin-restricted invariant measure under local Wasserstein contractivity, defining the self-manifold as the support of that basin-wise invariant measure. 

We introduced Wasserstein _ε_ -necks as transport bottlenecks separating coherent belief basins and interpreted realized basin continuation under vanishing conductance as _choice_ . Finally, we formulated intent as a Wasserstein attention query over causal grammar prototypes and motivated a neuro-symbolic separation between routing and execution for exact mathematical laws. 

14 

## **References** 

- [1] G. Perelman, _The entropy formula for the Ricci flow and its geometric applications_ , arXiv:math/0211159 (2002). 

- [2] G. Perelman, _Ricci flow with surgery on three-manifolds_ , arXiv:math/0303109 (2003). 

- [3] G. Perelman, _Finite extinction time for the solutions to the Ricci flow on certain threemanifolds_ , arXiv:math/0307245 (2003). 

- [4] A. Vaswani, N. Shazeer, N. Parmar, J. Uszkoreit, L. Jones, A. N. Gomez, �L. Kaiser, and I. Polosukhin, Attention is all you need, _Advances in Neural Information Processing Systems_ , 30 (2017). 

- [5] G. Di Pellegrino, L. Fadiga, L. Fogassi, V. Gallese, and G. Rizzolatti, Understanding motor events: a neurophysiological study, _Experimental Brain Research_ , 91(1):176–180 (1992). 

- [6] J. Piaget, _The Construction of Reality in the Child_ , Basic Books, New York (1954). 

- [7] L. Ambrosio, N. Gigli, and G. Savar´e, _Gradient Flows in Metric Spaces and in the Space of Probability Measures_ , Birkh¨auser (2008). 

15 

