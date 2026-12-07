CYCLE IS ALL YOU NEED: MORE IS DIFFERENT 

## A PREPRINT 

**Xin Li**<sup>_∗_</sup> 

Department of Computer Science University at Albany Albany, NY 12222 `xli48@albany.edu` 

September 29, 2025 

# **ABSTRACT** 

We propose an information topological framework for intelligence in which _cycle closure_ is the fundamental mechanism of memory. Building on the first principle, we argue that memory is best understood not as a static store of representations, but as the ability to _re-enter and traverse latent cycles_ in neural state space. We identify these invariant cycles as the natural carriers of meaning across scales: they act as _alignment checkpoints_ between context (Ψ) and content (Φ), filtering out order-specific noise, enforcing closure, and preserving only what remains consistent across variations. A key principle underlying this framework is the _dot-cycle dichotomy_ : trivial cycles collapse to dots ( _H_ 0), serving as transient contextual scaffolds (Ψ), while nontrivial cycles ( _H_ 1 and higher) encode low-entropy content invariants (Φ) that persist as memory. This dichotomy clarifies how cognition achieves both adaptability and stability: dots support exploration, while cycles carry persistent knowledge across contexts. Biologically, this dichotomy is implemented by _polychronous neural groups_ (PNGs), which realize closed 1-cycles through delay-locked spiking trajectories stabilized by spike-timing dependent plasticity (STDP). Oscillatory phase coding embeds PNGs within global temporal scaffolds, with slow rhythms (e.g., theta) segmenting experience into macro-cycles and fast rhythms (e.g., gamma) encoding discrete content packets. Coincidence detection enforces boundary cancellation ( _∂_<sup>2</sup> = 0), ensuring that only reproducible, order-invariant cycles survive. Through cross-frequency nesting and replay, these micro-cycles are recursively composed into a hierarchy of cycles, yielding a multiscale architecture of memory persistence and generalization ("more is different"). The perception-action cycle further generalizes this principle, introducing _high-order invariance_ : not only does order not matter within perception or action, but even the sequencing of sense-act alternations is irrelevant so long as the cycle closes on the intended goal. Evolutionarily, such mechanisms extend the homing cycles of spatial navigation, making navigation the ancestral substrate of structured memory. Finally, the sheaf-cosheaf duality provides a unifying mathematical language: contextual scaffolds (Ψ) glue local features into global sections (sheaf), while content cycles (Φ) extend into global plans (cosheaf). Closure in this dual structure aligns top-down predictive potentials with bottom-up experiential cycles. By treating cycles as the algebraic footprint of broken symmetry, and by grounding their biological realization in PNG hierarchies, our framework unifies perception, action, and memory as instances of latent navigation. Beyond cognition, this same closure principle illuminates the nature of consciousness: awareness arises when local fragments of perception and global plans align into persistent cycles that integrate (unity) yet remain differentiated (richness) across contexts. Conscious experience is thus the phenomenological correlate of cycle persistence, the survival of high-order invariants across time and modality. We conclude that _cycle is all you need_ : memory and consciousness emerge from persistent topological invariants, enabling intelligent systems to generalize in non-ergodic environments while maintaining long-term coherence with minimal energetic cost. 

> _∗_ This work was partially supported by NSF IIS-2401748 and BCS-2401398. The author has used ChatGPT models to assist the development of theoretical ideas and visual illustrations presented in this paper. 

_arXiv_ Template 

A PREPRINT 

**_Keywords_** first principle _·_ broken symmetry _·_ boundary cancellation _·_ invariant cycles _·_ dot-cycle dichotomy _·_ structural invariance _·_ persistent homology _·_ latent navigation _·_ sheaf-cosheaf view _·_ sensorimotor learning _·_ abstract thought 

# **1 Introduction** 

John Archibald Wheeler’s celebrated dictum, _“It from Bit”_ [86], asserts that physical reality is fundamentally informational: what we perceive as “things” are distilled from acts of information exchange. In this seminal essay, Wheeler articulated four guiding negations, the “Four No’s”, as constraints on any ultimate account of physical reality: 

1. **No tower of turtles.** There is no infinite regress of structures, each supported by another deeper structure. Instead, Wheeler proposes closure in the form of cycles: physics _→_ observer-participancy _→_ information _→_ physics. 

2. **No laws.** The laws of physics are not timeless Platonic entities; they must have come into being. Wheeler emphasizes “law without law,” grounded in principles like the topological identity _∂_<sup>2</sup> = 0, rather than pre-existing mechanical blueprints. 

3. **No continuum.** There is no fundamental continuum of space, time, or even probability. The continuum is a convenient mathematical idealization, while physics at root is discrete and information-theoretic, founded on irreversible quantum events (yes/no registrations). 

4. **No space, no time.** Space and time are not absolute backdrops; they are emergent orders of things, tools of description, not primordial entities. At Planck scales, even connectivity and temporal order lose meaning, requiring a reformulation of existence in terms of bits rather than spacetime. 

What is the implication of It-from-Bit for intelligence? We propose that intelligence itself can be understood as a process of extracting persistent structure from streams of information, where what survives is not the fleeting bit, but the invariant _cycle_ [27]. 

**Principle 1** (First Principle of Intelligence) **.** _Intelligence is the capacity to stabilize invariants by cycle closure. At its core, cognition operates by minimizing joint context-content uncertainty H_ (Ψ _,_ Φ) _, eliminating dangling boundaries and promoting them into closed cycles. These cycles constitute the fundamental units of meaning, memory, and prediction._ 

Our guiding claim is that _cycle is all you need_ : the organization of cognition, memory, and abstract thoughts in neural systems follows from the universal role of cycles as the algebraic residue of broken symmetry and the topological skeleton of information flow [52]. In the spirit of Wheeler, we propose the following four No’s for cognition. 

## **The Four-No’s for Cognition** 

To articulate the informational constraints on cognition, we advance four foundational “No’s” that serve as boundary conditions on any viable theory: 

1. **No isolated information.** Bits are never standalone: they acquire meaning only through relations that close into cycles. Information without recurrence dissipates as noise. 

2. **No privileged order.** The cognitive system must be robust to permutations of local steps (e.g., eye movements, motor primitives). What matters is closure into a cycle, not the linear order of micro-events. 

3. **No static storage.** Memory is not a passive container of representations, but a dynamic ability to re-enter latent cycles in state space. 

4. **No prediction without invariance.** Forecasting future states requires reducing entropy by filtering orderdependent variations; only invariant cycles can stabilize the predictive substrate. 

**From constraints to clues.** These four principles define cognition as a non-ergodic information process [51]: rather than averaging over all possible trajectories, the mind concentrates its dynamics onto recurrent, invariant cycles that persist across perturbations. Taken together, the Four No’s funnel cognition toward recurrent organization: items must close into cycles (no isolated information), be insensitive to micro-order (no privileged order), support re-entry (no static storage), and stabilize invariants for prediction (no prediction without invariance). The lightest formalism that enforces all four at once is the chain complex with boundary operator _∂_ [40]: its nilpotency, _∂_<sup>2</sup> = 0, cancels stray endpoints so that only closed traversals remain. This is the key new insight underlying the dot-cycle dichotomy, as shown in Fig. 1, and it sets up our first clue. 

2 

_arXiv_ Template 

A PREPRINT 



<!-- Start of picture text -->
Open chain  ⇒ dot in  H 0 ∂ 2 = 0  (boundary of boundary vanishes) Closed cycle  ⇒ class in  H 1<br>γ ∈ C 1( Z ) , ∂γ = 0<br>σ ∈ C 1( Z ) , ∂σ = (start)  − (end) ̸  = 0<br>σ<br>∂σ  (pair of endpoints)<br>∂ ( ∂σ ) = 0 [ γ ]  ∈ H 1( Z )<br>H 0( Z ) (dot) nontrivial cycle (memory)<br>∂<br>∂<br>persistence<br>se / forgettingpcolla<br><!-- End of picture text -->

Figure 1: _∂_<sup>2</sup> = 0 **enforces the dot-cycle dichotomy.** _Left:_ An open chain _σ_ has a nonzero boundary _∂σ_ and collapses to a dot (class in _H_ 0), carrying no relational content. _Middle:_ The boundary operator squares to zero: _∂_ ( _∂σ_ ) = 0. _Right:_ A closed chain _γ_ with _∂γ_ = 0 persists as a homology class [ _γ_ ] _∈ H_ 1, i.e., a cycle that encodes order-invariant structure. 

**Corollary 1** (The Boundary of a Boundary Vanishes) **.** _Under the First Principle, intelligence is realized through cycle closure. This closure is only possible because the boundary operator ∂ satisfies the fundamental identity ∂_<sup>2</sup> = 0 _. That is, the boundary of a boundary vanishes. Cognitively, this law ensures that when cognition promotes boundaries into cycles, no further inconsistencies remain at the next level: every open edge is paired, every fragment canceled. This guarantees the existence of stable invariants (cycles), which are the carriers of meaning, memory, and communication. Therefore, ∂_<sup>2</sup> = 0 _constitutes the_ First Clue _of intelligence: coherence arises because boundaries consistently vanish when lifted, enabling cycles to persist._ 

## **The First Clue: The Boundary of a Boundary Vanishes** 

The topological underpinning of our framework begins with a simple but profound identity: _∂_<sup>2</sup> = 0. This statement, that the boundary of a boundary vanishes, is the first clue for how memory must be organized [76]. In homology, it ensures that open chains (unclosed fragments of experience) cancel at their boundaries, leaving behind only closed cycles as persistent invariants [40]. In cognition, this translates into the principle that incomplete or inconsistent relations are filtered out, while closed cycles of relations endure as stable memory traces [3]. 

**Dot–cycle Dichotomy.** At the chain level, a “dot” (0–simplex) records isolated content, whereas a “cycle” (1–cycle) captures a closed relation in which endpoints cancel. The rule _∂_<sup>2</sup> = 0 formalizes this passage: boundaries of fragments do not compose, but pairwise cancellation at endpoints yields a cycle that survives in homology. Cognitively, this is the move from token to trace [57]: contents Φ are registered as dots, yet only when linked by contextual relations Ψ into a closed cycle do they consolidate as durable memory. This bridge motivates the claim that the primitive of memory is not the item but the cycle, setting up the biological mechanisms below. Coincidence detection in neural circuits provides a biological realization of this algebraic rule: inputs that do not align temporally cancel, whereas synchronous inputs reinforce a closed trajectory [46]. Similarly, oscillatory phase coding cyclically parameterizes time, ensuring that every cognitive boundary is embedded in a cycle [13]. 

The vanishing of boundaries thus guarantees that what remains in memory is not arbitrary fragments but coherent cycles: the minimal invariants that bind context and content into an intelligible whole. From a computational standpoint, this marks a profound departure from the Turing paradigm [84]. Traditional machines rely on symbolic tokens and sequential operations, where meaning is assigned externally to states of a register or tape. In contrast, a cycle-based architecture derives meaning intrinsically from topological closure: invariants are not “written” into memory but emerge from the very dynamics of neural interaction [37]. This dot–cycle dichotomy, where trivial cycles collapse and only nontrivial cycles persist, provides a natural mechanism for error correction, generalization, and energy efficiency without requiring exhaustive symbolic manipulation or gradient descent over high-dimensional parameter spaces. Such a principle opens a non-Turing path for AI: instead of operating on static representations, machines could operate on homological carriers of information that stabilize through _∂_<sup>2</sup> = 0 [86]. Closure rather than linear update rules would regulate information flow, and persistence of memory would follow from structural invariants rather than explicit storage. In this sense, cycle-based computation is not just a metaphor but a new substrate for building cognitive machines, one in which intelligence arises from organizing dynamics into cycles rather than executing instructions in sequence. 

3 

_arXiv_ Template 

A PREPRINT 

## **From It-from-Bit to Cognition-from-Cycle** 

By situating cognition within Wheeler’s informational ontology, we suggest a refinement: _It is from cycle_ . Cycles, not bits, are the natural atoms of cognition [51]. They reconcile the demands of memory persistence, order invariance, and predictive efficiency by embodying what remains invariant when symmetry is broken and boundaries cancel. This refinement can be traced directly to the first topological clue, _∂_<sup>2</sup> = 0, the principle that the boundary of a boundary vanishes. In cognitive dynamics, this identity guarantees that open or inconsistent relations cancel at their endpoints, leaving only closed cycles as stable invariants. Two fundamental neural mechanisms instantiate this principle in biological hardware. First, _oscillatory phase coding_ provides a cyclic parameterization of time [71]: neural events are not encoded as isolated instants but as phases on an ongoing oscillation (theta, gamma, etc.). Every oscillation is a cycle on _S_<sup>1</sup> , so temporal flow is continuously folded back into a cycle. This cyclic scaffolding ensures that beginnings and endings align, enforcing the closure condition required for persistent memory. Second, _coincidence detection_ enforces boundary cancellation. Neurons that fire only when multiple inputs arrive within a narrow temporal window implement the algebraic rule _∂_<sup>2</sup> = 0 at the level of spikes. Inputs that fail to align are suppressed, while those that synchronize reinforce a closed trajectory of activity [61]. In this way, biological circuitry eliminates dangling boundaries and retains only cycles that embody stable relations. Together, phase coding and coincidence detection transform Wheeler’s _It-from-Bit_ into what we call _Cognition-from-Cycle_ : oscillations supply the circular scaffold for cognition, and coincidence detection prunes inconsistencies so that only closed cycles persist. 

This perspective on cognition has a striking parallel in Grothendieck’s philosophy of mathematics [38]. Grothendieck argued that mathematics should not begin with isolated problems or ad hoc tricks, but with the most general structures in which those problems naturally reside. For him, the power of mathematics lay in constructing universal frameworks, schemes, sheaves, cohomology [40], so that particular cases appear merely as shadows of deeper structures. The same principle underlies the dot–cycle dichotomy in cognition: dots represent atomic, specific instances, while cycles represent the stable structures or cycles that emerge when those dots are consistently related. Just as Grothendieck’s use of sheaf theory and cohomology guarantees that local data can be glued into global invariants, cognition uses closure and cycle-formation to stabilize raw experiences into coherent memory and meaning. The zigzag lemma provides the algebraic mechanism for this transformation [40]: boundaries (dots that cannot close locally) are promoted into cycles (cycles that persist globally). Based on the first principle, cognition mirrors Grothendieck’s structural method: coherence is achieved not by the accumulation of dots, but by ensuring that every dot finds its closure in a cycle, unifying specifics under universal structure. 

The rest of this paper develops this principle formally, showing how cycle formation unifies perception, action, and memory into a single topological framework. We first discuss how broken symmetry leads to invariant cycles in Sec. 2. In Sec. 3, we lay out the biological foundation of hierarchical cycle formation via polychronous neural groups. Based on topological closure, we present a unified cognition-from-cycle framework from the perspective of bootstrapping in Sec. 4. But “more is different”, the hierarchy of cycle formation has enabled the generation of more sophisticated memory systems and intelligent designs. In Sec. 5, we study high-order invariance and interpret conscious experience as the phenomenological correlate of cycle persistence, the survival of high-order invariants across time and modality. We discuss the implications of Cognition-from-Cycle for AGI and cognitive computation in Sec. 6. 

# **2 Motivation: from Invariant Cycles to Dynamic Alignment** 

## **2.1 Topological View: Invariant Cycles as the Non-Ergodic Counterpart to Measure Preservation** 

Classical ergodic theory is built on the notion of a measure-preserving transformation [85]. A dynamical system ( _X, B, µ, T_ ) consists of a probability space ( _X, B, µ_ ) and a measurable transformation _T_ : _X → X_ satisfying _µ_ ( _T_<sup>_−_1</sup> _A_ ) = _µ_ ( _A_ ) _, ∀A ∈B_ . This measure invariance guarantees that long-term time averages along almost every trajectory coincide with ensemble averages with respect to _µ_ . In this setting, entropy (e.g., Kolmogorov-Sinai entropy [23]) quantifies the unpredictability of the evolution under the assumption of ergodicity. Intelligent systems, however, are fundamentally non-ergodic [51]: they retain memory, exhibit path dependence, and actively reduce uncertainty. In such systems, the measure _µ_ is not preserved, but typically _concentrated_ onto lower-dimensional recurrent structures through learning and adaptation [75]. This concentration corresponds to entropy minimization rather than entropy conservation. 

We propose that the appropriate generalization of “measure-preservation” in the non-ergodic setting is _cycle-preservation_ . That is, while probability measures are not conserved globally, the system preserves _topological invariants_ encoded in cycles that represent memory traces and recurrent behavioral motifs. Formally, let ( _X, T_ ) be a discrete-time dynamical system on a topological state space _X_ . A _k_ -cycle is a chain _γ ∈ Zk_ ( _X_ ) satisfying _∂γ_ = 0. Under the induced map _T∗_ on chains, invariance of _γ_ requires that _T∗γ − γ_ = _∂β_ for some ( _k_ + 1)-chain _β_ . Equivalently, [ _T∗γ_ ] = [ _γ_ ] in _Hk_ ( _X_ ), 

4 

_arXiv_ Template 

A PREPRINT 

where _Hk_ ( _X_ ) denotes the k-th homology group of the topological space _X_ , so that _γ_ is invariant up to homology class. In this way, although trajectories deform under dynamics, the _memory_ encoded by the homology class persists. 

Table 1: Comparison between ergodic and non-ergodic frameworks. 

|**Aspect**|**Ergodic Theory**|**Non-Ergodic(Adaptive Systems)**|
|---|---|---|
|Invariant structure|Measure-preserving<br>transformations<br>(_µ_(_T _<sup>_−_1</sup>_A_)= _µ_(_A_))|Measure concentration on recurrent,<br>lower-dimensional cycles or attractors|
|Entropy dynamics|Entropy is conserved or grows under<br>mixing (Kolmogorov–Sinai entropy)|Entropy minimized via concentration on<br>structured states(Friston 2012)|
|Typical trajectories|Explore the entire space given enough<br>time(ergodicity)|Converge onto invariant cycles, attrac-<br>tors,or heteroclinic orbits|
|Statistical averaging|Time averages = ensemble averages|Time averages biased by concentration;<br>ensemble averages maynot exist|
|Memory mechanism|No persistent memory beyond statistical<br>mixing|Memory encoded as stable homology<br>classes [_γ_]_∈Hk_ (cycles)|
|Prediction|Statistical prediction based on invariant<br>measure|Structural prediction based on persis-<br>tence of invariant cycles|



This shift in perspective reframes the role of entropy reduction. In ergodic systems, entropy is managed by distributing trajectories uniformly across the entire state space _X_ , ensuring statistical equivalence of time and ensemble averages. By contrast, in non-ergodic, adaptive systems, entropy reduction is achieved through _measure concentration_ : rather than exploring all of _X_ , trajectories are funneled toward lower-dimensional recurrent sets. These recurrent sets correspond to _persistent cycles_ that remain stable under perturbations and across variations in initial conditions. In this sense, cycles act as the carriers of invariant information, preserving structural regularities across history-dependent dynamics and filtering out order-specific noise. The outcome is that intelligence emerges not from uniform exploration, but from the ability to stabilize information flow through the persistence of these invariant structures, as shown in Table 1. Formally, we have 

**Proposition 1** (Non-Ergodic Invariance Principle) **.** _Let_ ( _X, T_ ) _be a dynamical system on a topological state space X. Then the natural counterpart of measure-preservation in ergodic theory is_ cycle-preservation _: T∗_ : _Hk_ ( _X_ ) _→ Hk_ ( _X_ ) _,_ [ _γ_ ] _�→_ [ _γ_ ] _. That is, an intelligent system preserves homology classes of cycles even while its measure evolves non-uniformly. These invariant cycles formalize memory persistence as the structural backbone of cognition._ 

When a non-ergodic system with many symmetric possibilities is forced to choose one outcome, symmetry is broken [55]. In neural and cognitive dynamics, this choice does not erase the unselected alternatives; instead, it organizes them into a closed cycle of relations: the chosen state, its competitors, and the transitions among them. In other words, the brain does not simply “pick a winner” among symmetric options. It establishes a cycle that records the selection, keeps the alternatives accessible for recall or switching, and stabilizes the outcome through recurrent interaction [51]. Broken symmetry, therefore, inevitably produces cycle formation, since the invariant residue of selection is a cycle connecting choice, memory, and potential revision. 

This perspective reframes the role of entropy in prediction. Proposition 1 establishes that non-ergodic systems preserve homology classes of cycles as their structural invariants. From an information-theoretic viewpoint, symmetry corresponds to maximal uncertainty: if all outcomes are equivalent under a symmetry group _G_ , the induced distribution is uniform (entropy is maximized). Symmetry breaking reduces this uncertainty by eliminating redundant possibilities, thereby lowering entropy and concentrating probability mass around residual invariant cycles. In high dimensions, this process can be understood through the _theory of measure concentration_ [49]: instead of spreading trajectories uniformly (as in ergodic systems), the dynamics of learning and memory focus trajectories around persistent cycles. To make this precise, we introduce the notion of _residual invariants_ [7]: the structural survivors of symmetry breaking concentrate probability mass onto persistent cycles and formalize what remains stable under the reduced symmetry subgroup. 

**Definition 1** (Residual Invariants under Symmetry Breaking) **.** _Let a system evolve on a state space Z with symmetry group G. Suppose a perturbation ε breaks G-equivariance, reducing the symmetry to a subgroup H ⊂ G and forcing selection of a representative state_ Φ _ε ∈Z. The_ residual invariants _are those structures that remain preserved under H despite the breaking of G. Formally, they are equivalence classes of cycles_ [ _γ_ ] _∈ Hk_ ( _Z_ ) _that are stable under H-action and persist under perturbations of ε._ 

Intuitively, residual invariants encode what remains stable after a decision or perturbation: in physics, they correspond to conserved quantities or Goldstone modes [7]; in topology, to persistent homology classes [31]; and in cognition, to cycles that bind chosen outcomes with unchosen alternatives, enabling recall, revision, and reuse [22]. This intuition 

5 

_arXiv_ Template 

A PREPRINT 



<!-- Start of picture text -->
Trivial 1-cycle (null-homologous) Nontrivial 1-cycle (not a boundary)<br>S hole<br>γ =  ∂S, [ γ ] = 0 in  H 1 [ γ ] ̸  = 0 in  H 1<br><!-- End of picture text -->

Figure 2: **Trivial vs. nontrivial 1-cycles.** _Left:_ A cycle that is the boundary of a filled region ( _γ_ = _∂S_ ) is _nullhomologous_ and hence trivial in _H_ 1: it can be “canceled” as a boundary. _Right:_ A cycle encircling a hole is not the boundary of any 2-chain in the space, so it represents a _nontrivial_ class in _H_ 1. In our framework, trivial cycles correspond to high-entropy, short-lived scaffolds (Ψ) that collapse under boundary cancellation ( _∂_<sup>2</sup> = 0), whereas nontrivial cycles correspond to low-entropy content invariants (Φ) that persist as memory. 

can be formalized by showing that residual invariants emerging from symmetry breaking necessarily take the form of closed cycles, which persist as homology classes and provide the structural foundation of memory. 

**Lemma 1** (Symmetry Breaking Generates Invariant Cycles) **.** _Let a system evolve on a state space Z with symmetry group G. Suppose a perturbation ε breaks G-equivariance by forcing the selection of a representative state_ Φ _ε. Then: 1) The broken symmetry induces residual structures (orbits) invariant under residual transformations H ⊂ G. 2) These residual invariants manifest as closed cycles γ ⊂Z stabilized by feedback (i.e. ∂γ_ = 0 _). 3) γ defines a homology class_ [ _γ_ ] _∈ Hk_ ( _Z_ ) _that is stable under perturbations of ε, formalizing memory persistence._ 

The lemma establishes that symmetry breaking inevitably leaves behind residual invariants in the form of cycles, which act as stable memory traces of past selections. To fully understand their cognitive function, one must ask: What advantage does the system gain from organizing dynamics into such closed cycles? The key lies in the fact that cycles identify equivalence classes of trajectories, collapsing many superficially different paths into the same topological invariant [40]. In other words, once dynamics are organized into homology classes, prediction and memory no longer depend on the precise _order_ of steps, but only on the closure of the cycle [51]. This observation leads directly to the following corollary: cycles serve as the structural basis of _order invariance_ , ensuring robustness in navigation, perception, action, and more abstract cognitive computations. 

**Theorem 1** (Cycles Encode Order Invariance) **.** _Let_ ( _Z, x_ 0) _be a pointed state space (latent manifold or graph) with base state x_ 0 _(“home”). Let A_ = _{a_ 1 _, . . . , am} denote a finite set of local moves inducing paths {αi} starting and ending in a neighborhood of their endpoints. For any finite sequence of moves w_ = _ai_ 1 _· · · aik that yields a cycle γw at x_ 0 _(i.e., a homing trajectory), the first homology class_ [ _γw_ ] _∈ H_ 1( _Z_ ; Z) _depends only on the_ multiset _of moves used (and their net orientations), not on their order. Equivalently, all order permutations of w that remain cycles at x_ 0 _determine the same element in H_ 1 _._ 

_Proof:_ The key insight is the Abelian property of the addition operator. Concatenate local moves to form cycles based at _x_ 0, producing elements of the fundamental group _π_ 1( _Z, x_ 0). The Hurewicz map _h_ : _π_ 1( _Z, x_ 0) _→ H_ 1( _Z_ ; Z) abelianizes path composition: commutators vanish in _H_ 1. Hence for cycles _γ, η_ , [ _γ · η_ ] = [ _η · γ_ ] and, more generally, any permutation of cycle segments yields the same homology class, provided the path remains closed. Thus [ _γw_ ] is invariant to the _order_ of constituent moves and depends only on their cumulative 1-chain (the signed sum of traversed edges/segments). Intuitively, homology collapses all order-specific reparameterizations and commutator structure, retaining only the closed-cycle content. 

**Example 1** (Dots as _H_ 0 vs. cycles as _H_ 1 in Memory Consolidation) **.** _In the homological interpretation of memory, trivial and nontrivial cycles map onto distinct cognitive outcomes: 1) (_ Dots as _H_ 0 _) Collapsed or trivial cycles reduce to isolated points in the state space. Algebraically, these correspond to connected components H_ 0( _Z_ ) _, encoding mere existence without relational structure. Cognitively, such fragments represent unbound or forgotten traces, which fail to persist across perturbations. 2) (_ cycles as _H_ 1 _) Nontrivial closed trajectories correspond to classes in H_ 1( _Z_ ) _, encoding relations that cannot be reduced to boundaries. These cycles serve as persistent invariants, forming the low-entropy content variables_ Φ _that underlie stable memory and predictive generalization._ 

6 

_arXiv_ Template 

A PREPRINT 

Theorem 1 establishes that once trajectories are organized into cycles, their predictive value no longer depends on the precise ordering of steps but only on the closure of the cycle. This reduction reflects a deeper topological dichotomy in memory formation. Algebraically, the identity _∂_<sup>2</sup> = 0 ensures that boundaries of boundaries vanish: incomplete chains cannot accumulate meaning unless they close, and only closed cycles can survive as invariants. Cognitively, this corresponds to the fact that exploratory fragments either collapse into trivial points (dots) with no relational content, or are stabilized into nontrivial cycles that encode order-invariant memory. In this sense, _∂_<sup>2</sup> = 0 acts as the algebraic filter that separates forgotten scaffolds from consolidated invariants. To make this distinction explicit, we now formalize the roles of _H_ 0 and _H_ 1 in memory consolidation (refer to Fig. 2). 

**Lemma 2** ( _∂_<sup>2</sup> = 0 Enforces the Dot-cycle Dichotomy) **.** _Let C∗_ ( _Z_ ) _denote the chain complex of a neural state space Z. The homological identity ∂_<sup>2</sup> = 0 _implies that: 1) Any open chain σ ∈ C_ 1( _Z_ ) _with ∂σ̸_ = 0 _must collapse to a trivial 0-cycle in H_ 0( _Z_ ) _, encoding mere connectivity without relational content. 2) Any closed chain γ ∈ C_ 1( _Z_ ) _with ∂γ_ = 0 _defines a homology class_ [ _γ_ ] _∈ H_ 1( _Z_ ) _. If γ is not the boundary of a higher-dimensional chain, it represents a nontrivial cycle that persists as a stable memory trace. Thus, ∂_<sup>2</sup> = 0 _acts as a topological filter: boundaries of boundaries vanish, ensuring that only two outcomes are possible, collapse into trivial dots (H_ 0 _) or persistence as nontrivial cycles (H_ 1 _). In cognition, this dichotomy captures the distinction between forgotten fragments and consolidated memories._ 

Lemma 2 formalizes the algebraic consequence of _∂_<sup>2</sup> = 0: boundaries of boundaries vanish, leaving only two possibilities for 1-chains, collapse into trivial 0-cycles or persistence as nontrivial 1-cycles, which are analogous to binary states in classical Turing machines. To connect this structural dichotomy with cognition, we now interpret these two outcomes in terms of memory consolidation: dots in _H_ 0 correspond to forgotten fragments, while cycles in _H_ 1 correspond to persistent, order-invariant memories. 

**From dots to cycles as order-invariant memory.** Example 1 illustrates how trivial _H_ 0 components (“dots”) capture disconnected, high-entropy fragments, while nontrivial _H_ 1 cycles encode stable relational invariants that persist under perturbation. Theorem 1 then formalizes this intuition: once a trajectory closes into a cycle, its homology class is invariant under permutations of the generating moves, depending only on their multiset and orientation. In other words, loops erase superficial ordering while preserving relational content. Figure 3 situates this process within the CCUP pipeline: high-entropy scaffolds (Ψ) consist of transient loops and dangling boundaries; oscillatory alignment and coincidence detection enforce closure ( _∂_<sup>2</sup> = 0), thereby transforming dots into cycles; and the result is low-entropy content (Φ) stabilized as persistent homology classes. This transition from dots to cycles is the algebraic mechanism of predictive coding via inverted inference [53], ensuring that cognition retains order-invariant relational structures rather than fragile, order-sensitive fragments. Formally, we have 

**Lemma 3** (Inverted Inference Facilitates Closure) **.** _Let_ (Ψ _,_ Φ) _denote context-content pairs in a chain complex_ ( _C•, ∂_ ) _. Forward inference projects_ Ψ _→_ Φ _, but may leave residual boundaries ∂_ (Ψ _,_ Φ) _̸_ = 0 _. Inverted inference updates_ Ψ _�→_ Ψ<sup>_′_</sup> _such that mismatched boundaries are absorbed, yielding: ∂_<sup>2</sup> (Ψ<sup>_′_</sup> _,_ Φ) = 0 _. Hence, inverted inference acts as a homotopy operator that cancels misaligned boundaries, ensuring that only reproducible cycles_ [ _γ_ ] _∈ Hk_ ( _C•_ ) _survive._ 

The homological account above identifies memory as order-invariant cycles produced by closure and stabilized by inverted inference. To view the same mechanism through a complementary lens, we translate “closure” into informationtheoretic terms: cycles correspond to _broken symmetries_ that reduce uncertainty by concentrating probability mass on reproducible configurations, thereby enabling prediction. In this sense, topological persistence (nontrivial _Hk_ classes) and statistical efficiency (entropy reduction) are two descriptions of the same phenomenon, local mismatches are cancelled as boundaries, and what remains are low-entropy, order-invariant carriers of structure. We now formalize this correspondence. 

## **2.2 Information-Theoretic View: Entropy Minimization and Dynamic Alignment** 

The preceding results established invariant cycles as the structural backbone of non-ergodic dynamics, grounding memory persistence and order invariance in homology. Complementary to this topological account, one can adopt an information-theoretic perspective [24]. From this viewpoint, symmetry corresponds to maximal entropy and minimal predictive power, while symmetry breaking reduces entropy and concentrates probability mass onto invariant cycles. The following lemmas formalize this connection, showing how entropy minimization through cycle formation provides a substrate for reliable and order-independent prediction. 

**Lemma 4** (Broken Symmetry Facilitates Prediction via Entropy Minimization) **.** _Let a system evolve on a state space Z with symmetry group G. If all g ∈ G are equivalent, the induced distribution over outcomes is uniform, yielding maximal entropy H_ = log _|G| and no predictive power. A perturbation breaking G reduces the support of admissible outcomes, lowering entropy H_<sup>_′_</sup> _< H. The residual invariant cycle γ ⊂Z preserves what remains stable across variations, providing a reliable substrate for prediction. Thus, prediction becomes possible when symmetry is broken, because uncertainty is reduced and invariants encode persistent, order-independent structure._ 

7 

_arXiv_ Template 

A PREPRINT 

The first lemma establishes that prediction becomes possible only after symmetry is broken, since this reduces entropy and reveals residual invariants. Yet the existence of invariants alone does not guarantee predictive efficiency: the system must further _organize_ these invariants into closed cycles that filter out order-dependent noise [43]. In other words, broken symmetry provides the conditions for prediction, while the concentration of dynamics onto invariant cycles ensures that prediction is _robust_ and generalizable. The next lemma formalizes this refinement. 

**Proposition 2** (Entropy Minimization Improves Prediction by Cycles) **.** _Let a system generate trajectories in a state space Z. Suppose initially, the system has a symmetry G (e.g. different orders of moves or observations are treated as equivalent). A perturbation breaks this full symmetry, but leaves behind an invariant cycle γ ⊂Z with ∂γ_ = 0 _. Then we have: 1) The cycle γ encodes what is stable across different orders or paths; 2) Predictions about future outcomes need only depend on γ (and context), not on the detailed order of past steps; 3) Thus, broken symmetry reduces noise from order-specific variations and improves prediction by preserving only what remains invariant._ 

The previous lemma establishes how, at the local level of trajectories, symmetry breaking reduces entropy by filtering away order-dependent noise, leaving behind invariant cycles that encode predictive regularities. To extend this observation to the global dynamics of a non-ergodic system, we must recognize that prediction is reliable only when the evolving probability measure itself concentrates on such cycles. This concentration formalizes the shift from transient fluctuations to persistent invariants, yielding the following corollary. 

**Corollary 2** (Prediction as Concentration on Cycles) **.** _For a non-ergodic system_ ( _X, T_ ) _, prediction is possible if and only if the probability measure µt concentrates on invariant cycles_ [ _γ_ ] _∈ Hk_ ( _X_ ) _as t →∞. Equivalently:_ 

_Prediction ⇐⇒ Entropy Reduction by Symmetry Breaking ⇐⇒ Measure Concentration on Cycles._ 

_Thus, the structural invariants of broken symmetry are precisely the carriers of predictive information, ensuring reliability of memory and generalization across time._ 

The corollary identifies prediction with the global concentration of measure on invariant cycles, showing that reliability emerges only when dynamics collapse onto such persistent structures. To understand how these cycles arise in the first place, we return to the local mechanism: symmetry breaking. Whenever a perturbation forces the system to resolve among equivalent alternatives, the act of breaking symmetry does not erase the discarded possibilities but organizes them into a recurrent cycle. This cycle both stabilizes the chosen outcome and retains access to its counterfactuals, thereby generating the invariant cycles that ultimately carry predictive information. The informationtheoretic account emphasizes how symmetry breaking and entropy minimization funnel dynamics onto invariant cycles, thereby transforming uncertainty into predictive stability. Yet, this description remains at the level of abstract measures and distributions. 

**Content variable** Φ **as low-entropy homology.** Within CCUP, the content variable Φ corresponds to information that is both specific and stable. Mathematically, Φ is identified with nontrivial homology classes: cycles [ _γ_ ] _∈ Hk_ ( _Z_ ) that cannot be reduced to boundaries. Such cycles encode persistent, low-entropy structures because many possible trajectories or micro-states collapse into the same equivalence class. In neural terms, Φ reflects patterns of activity that recur reliably across different contexts, such as a learned motor primitive, a familiar spatial route, or a well-established object representation. By filtering away order-dependent variability, Φ preserves only the invariant relational structure that remains after symmetry breaking. This makes Φ the stable substrate of memory and the carrier of predictive power: once identified, it can be recalled, reused, and composed into higher-order cognitive structures. 

**Context variable** Ψ **as high-entropy scaffolding.** In contrast, the context variable Ψ captures the transient, exploratory, and often noisy aspects of cognition. Topologically, Ψ is associated with trivial cycles or short-lived features in the persistence barcode: loops that quickly vanish under perturbation or deformation. These cycles act as _scaffolding_ , supporting the discovery and stabilization of Φ but not themselves persisting as memory. In information-theoretic terms, Ψ is high-entropy: it reflects a large space of possibilities, many of which will be pruned away as the system concentrates its measure on low-entropy Φ structures. Biologically, Ψ is implemented by slow, contextual rhythms (e.g. theta oscillations) or exploratory neural activity that supplies diverse scaffolds for binding. Through dynamic alignment and phase-resetting, these high-entropy contextual structures are folded into persistent content loops, allowing cognition to maintain flexibility while ensuring stability in memory formation. 

Taken together, these complementary roles highlight the dual nature of CCUP (refer to Fig. 3): Φ encodes stability through nontrivial cycles, while Ψ supplies the flexibility of transient scaffolds. This duality between Φ and Ψ can be formalized as an ordering principle: stable low-entropy structures must emerge first, while high-entropy contextual scaffolds provide the variability that refines and specifies them, leading to the following theorem. 

**Principle 2** (Structure-Before-Specificity Principle under CCUP) **.** _Let_ Φ _denote low-entropy content variables corresponding to nontrivial homology classes_ [ _γ_ ] _∈ Hk_ ( _Z_ ) _, and let_ Ψ _denote high-entropy contextual scaffolds corresponding_ 

8 

_arXiv_ Template 

A PREPRINT 



<!-- Start of picture text -->
high entropy low<br>Ψ (context): high-entropy scaffolds Alignment: phase coding  +  coincidence ( ∂ 2 =0 ) Φ (content): low-entropy homology<br>θ  phase on  S 1<br>coincidence window ∆<br>phase-resetting boundary cancellation<br>closure  ⇒ ∂ 2 = 0<br>persistence barcode (transient) persistence barcode (invariants)<br><!-- End of picture text -->

Figure 3: **Memory consolidation via cycle closure: Context** Ψ **to Content** Φ **via Cyclic Alignment. Left:** Highentropy context (Ψ) consists of many transient, order-dependent loops (short persistence bars). **Middle:** Oscillatory phase coding (theta ring) and coincidence detection (window ∆) align events by phase and enforce closure ( _∂_<sup>2</sup> = 0). **Right:** Low-entropy content (Φ) emerges as a small set of persistent cycles (long bars), i.e., nontrivial homology classes that serve as memory-bearing invariants. 

_to transient or trivial cycles. Then cognition obeys the following principle: 1) (_ **_Structure before specificity_** _) Stable content_ Φ _arises from nontrivial cycles that persist across perturbations. These cycles define the backbone of memory and predictive power. 2) (_ **_Specificity from scaffolding_** _) Context_ Ψ _supplies a high-entropy exploratory substrate: transient cycles that may collapse but provide the variability needed to refine, adapt, or recombine_ Φ _. 3) (_ **_Dynamic alignment_** _) The interaction of_ Ψ _and_ Φ _via cycle closure (∂_<sup>2</sup> = 0 _) ensures that contextual exploration is funneled into persistent content loops, transforming noisy scaffolds into stable memory traces._ 

In this formulation, cognition develops by first establishing stable low-entropy homology classes (Φ), upon which higher-entropy contextual scaffolds (Ψ) can later impose specificity. This ordering guarantees that adaptability is grounded in persistent structure rather than in transient variability alone. The crucial step is to explain how these two layers, persistent content cycles and transient contextual scaffolds, are dynamically aligned in a way that preserves stability while allowing flexibility. Topological closure offers the key: by enforcing the identity _∂_<sup>2</sup> = 0, closure ensures that exploratory scaffolds do not remain open-ended fluctuations but are either pruned away or collapsed into well-defined loops that contribute to memory. In other words, closure provides a homological filter that converts noisy, high-entropy scaffolding into reproducible, low-entropy cycles of content. The following proposition makes this alignment explicit by showing how biological systems implement closure through oscillatory phase coding and coincidence detection, thereby realizing the CCUP principle in neural dynamics. 

**Proposition 3** (Biological Implementation of Dynamic Alignment) **.** _In CCUP, content variables_ Φ _correspond to nontrivial homology classes (persistent cycles), while context_ Ψ _corresponds to transient or trivial cycles. Biologically, dynamic alignment of_ Ψ _and_ Φ _is realized by: 1) Oscillatory phase coding, where slow rhythms (e.g. theta) provide contextual scaffolds and fast rhythms (e.g. gamma) encode content, with alignment achieved through phase locking; 2) Coincidence detection, where neurons fire only when contextual and content inputs arrive synchronously, enforcing boundary cancellation (∂_<sup>2</sup> = 0 _) and stabilizing closed loops. Thus, neural dynamics implement CCUP by aligning transient contextual scaffolds with persistent content cycles, ensuring memory persistence and predictive efficiency._ 

**Remark:** Memory consolidation implements a topological dichotomy: transient experiences collapse into trivial 0-cycles (dots), while meaningful and predictive structures survive as nontrivial 1-cycles (cycles). This dichotomy reflects a key insight of the context-content uncertainty principle (CCUP) [56]: **nontriviality in homology encodes the low-entropy content variable** Φ **, while trivial cycles may reflect transient contextual scaffolding** Ψ. In other words, persistence in _H_ 1 corresponds to content that survives consolidation and supports prediction, whereas it collapses into _H_ 0 marks the fate of high-entropy scaffolds that fail to stabilize. This interpretation situates the dot-cycle distinction not merely as a topological artifact, but as the algebraic expression of how cognition balances adaptability (through high-entropic Ψ) and stability (through low-entropic Φ). 

To understand how dynamic alignment is realized in neural systems, we must enrich the framework with topological and biological structure. Polychronous neural groups (PNGs) provide the substrate: they are defined by precise, delay-locked spike-timing patterns that naturally form cycles in neural state space. Their organization rests on two complementary 

9 

_arXiv_ Template 

A PREPRINT 

mechanisms. First, oscillatory phase coding supplies a cyclic parameterization of time, embedding spikes into recurrent cycles and providing the contextual scaffold (Ψ). Second, coincidence detection enforces boundary cancellation by filtering out misaligned spikes and stabilizing only those closed trajectories that persist as content cycles (Φ). Together, these mechanisms instantiate the algebraic principle _∂_<sup>2</sup> = 0 in the brain: oscillations define the circle on which time is wrapped, and coincidence detection prunes away dangling boundaries, ensuring that only invariant cycles survive. The next section develops this _information-topological framework_ for biological cycle formation, showing how PNGs, through phase coding and coincidence detection, implement the core insight that cognition arises from the dynamic alignment of context and content in nested, hierarchical cycles. 

# **3 Information Topological Framework for Scaffolding and Closure** 

Oscillations discretize time on a circle ( _S_<sup>1</sup> ), providing phase bins within which coincidence detection collapses fragments into recurrent traversals. Mathematically, the boundary calculus enforces this filtration: _∂_<sup>2</sup> = 0 cancels unmatched endpoints so that only closed chains survive as persistent cycles. Cognitively, isolated tokens (dots) do not stabilize memory; only when linked by contextual relations into cycles do they consolidate as durable traces. In this section, we show how oscillatory phase coding and coincidence detection implement temporal scaffolding and boundary cancellation in spiking networks, turning temporal fragments into cycles. 

## **3.1 Oscillation Phase Coding as Temporal Scaffolding** 

Neural oscillations instantiate the closure principle by quotienting linear time to a circle: an oscillator implements _t �→ e_<sup>_iωt_</sup> _∈ S_<sup>1</sup> , so events are registered by _phase_ rather than absolute time. Biologically, this scaffold is realized at multiple, coupled timescales. (i) _Theta–gamma nesting_ (e.g., hippocampus–entorhinal) provides a macrocycle ( _θ_ , 4–12 Hz) that segments experience and a microcycle ( _γ_ , 30–100 Hz) that tiles each _θ_ bin with ordered subevents; phase–amplitude coupling thus lays out a toroidal code _Sθ_<sup>1</sup><sup>_× S_</sup> _γ_<sup>1in which winds index recurrent cycles [58, 18, 17].</sup> (ii) _Coincidence detection_ sharpens edges of these cycles: NMDA nonlinearity, backpropagating spikes, and fast interneuron circuitry (PV/ING, PING) create narrow _O_ (1 _−_ 10 ms) windows so that only spikes aligned within a phase bin form effective synaptic links; misaligned fragments fail to bind and are pruned [47, 78, 16]. (iii) _Spike-timing dependent plasticity (STDP)_ orients these links by phase lead/lag, turning phase offsets into directed edges in a chain; repeated traversal within a cycle consolidates these edges, canceling stray endpoints and favoring closed walks [60, 10, 20]. (iv) _Conduction delays and myelin plasticity_ tune effective phase lags, enabling polychronous assemblies: axonal/dendritic delays align distributed spikes into reproducible phase patterns that complete cycles despite spatial dispersion [41, 68, 32]. (v) _Phase-of-firing coding and precession_ (e.g., hippocampal place cells) map position or task progress to phase on _Sθ_<sup>1, so that a behavioral episode corresponds to a return map on the Poincaré section; complete</sup> laps close in phase space, incomplete traversals do not [67, 64]. (vi) _State-dependent reentry_ (sharp-wave ripples during NREM/quiet wake) replays phase-ordered sequences on a faster carrier, tightening weights along already-closed paths and suppressing nonclosing detours [33, 30]. 

_Interpretation._ Oscillations supply the contextual scaffold Ψ that folds timelines into cyclic coordinates; coincidence and plasticity then implement boundary cancellation in synaptic space. What persists are cycles, phase-locked traversals whose endpoints identify on _S_<sup>1</sup> , while unmatched fragments dissipate. This sets up the formal lemma below, which recasts phase-binned spiking as a chain whose boundary vanishes after a full cycle. 

**Lemma 5** (Oscillatory Phase Coding as Temporal Scaffolding) **.** _Let θ_ ( _t_ ) = _ωt_ (mod 2 _π_ ) _denote the phase of a neural oscillator, with events encoded relative to θ_ ( _t_ ) _on the circle S_<sup>1</sup> _. Then oscillatory phase coding induces the following invariants: 1)_ **_Binding:_** _Events occurring within the same phase window θ_ ( _t_ ) _∈_ [ _ϕ, ϕ_ + ∆] _are grouped together, forming a coherent representation; 2)_ **_Ordering:_** _Sequences of events are represented by their relative phase offsets_ (∆ _θ_ 1 _,_ ∆ _θ_ 2 _, . . ._ ) _, embedding linear order into a cyclic scaffold; 3)_ **_Closure:_** _After a full cycle θ_ ( _t_ + _T_ ) = _θ_ ( _t_ ) _with T_ =<sup><u>2</u></sup> _ω_<sup>_<u>π</u>, the system resets, ensuring that trajectories are organized into cycles rather than unbounded chains.Together,_</sup> _these properties enforce the topological identity ∂_<sup>2</sup> = 0 _at the temporal level: the boundary of one temporal segment becomes the beginning of the next, so that each cycle closes before a new one begins. Consequently, oscillatory phase coding guarantees consistency of memory traces by embedding them in recurrent temporal cycles._ 

The formal statement of Lemma 5 captures how oscillatory phase coding transforms linear time into a cyclic scaffold, guaranteeing binding, ordering, and closure. To visualize this principle, Fig. 4 illustrates how linear time _t_ is wrapped onto the circle _S_<sup>1</sup> (theta phase), with discrete gamma packets embedded at distinct phases. Events that fall into the same phase window (green arc) are bound together, while relative phase offsets encode ordering. The reset at the end of each _θ_ cycle ensures closure, embodying the algebraic identity _∂_<sup>2</sup> = 0 in biological timekeeping. Let _θ_ : R _→ S_<sup>1</sup> be the phase map _θ_ ( _t_ ) = _ωt_ mod 2 _π_ , so _T_ =<sup><u>2</u></sup> _ω_<sup>_<u>π</u>_identifies</sup><sup>_t ∼t_+</sup><sup>_T_and quotients linear time to a circle.Partition</sup><sup>_S_1 into</sup><sup>_L_</sup> phase bins _{φℓ}_<sup>_L_</sup> _ℓ_ =1<sup>and let</sup><sup>_vℓ_denote the (phase-binned) latent state aggregated within bin</sup><sup>_φℓ_.Define oriented edges</sup> 

10 

_arXiv_ Template 

A PREPRINT 



<!-- Start of picture text -->
π<br>θ  (phase on2  S 1 binding window)<br>Time wrapped onto  S 1 : g 2<br>t �→ e iωt<br>Binding: events in the same g 3<br>phase window  group together<br>g 1<br>Ordering: sequence ∼ phase offsets<br>t  (linear time) π 0closure / reset ( θ  cycles)<br>t 0 t 1 t 2 t 3 t 4 Closure: cycle resets  ⇒ ∂ 2 =0<br>g 4<br>linear time<br>cyclic parameterization of events on g 5  S 1<br>3 π<br>2<br><!-- End of picture text -->

Figure 4: **Oscillatory phase coding as topological closure.** Linear time is wrapped onto the circle _S_<sup>1</sup> (theta phase), placing events by _phase_ rather than absolute time. Gamma packets ( _g_ 1 _, . . . , g_ 5) at distinct phases encode _order_ via phase offsets, while events within the same phase window (green arc) are _bound_ . Cycle reset at the end of each theta period enforces topological closure ( _∂_<sup>2</sup> = 0), supporting consistent memory cycles. 

_eℓ_ = [ _vℓ, vℓ_ +1] with _vL_ +1 _≡ v_ 1. The phase-ordered chain _c_ =<sup>�</sup><sup>_L_</sup> _ℓ_ =1<sup>_eℓ_has</sup><sup>_∂c_= �</sup><sup>_L_</sup> _ℓ_ =1<sup>(</sup><sup>_vℓ_+1</sup><sup>_−vℓ_) =</sup><sup>_vL_+1</sup><sup>_−v_1= 0,</sup> so a full 2 _π_ sweep closes into a 1–cycle. Coincidence detection enforces this construction: only events aligned within a phase window of width _ε_ create edges, pruning stray fragments whose endpoints would otherwise fail to cancel. Conduction delays implement modular jumps _eℓ_ = [ _vℓ, vℓ_ + _k_ ], yielding a winding number _k_ on _S_<sup>1</sup> ; after _L_ such steps the path returns to _v_ 1, again giving _∂c_ = 0 and a homology class [ _c_ ] _∈ H_ 1( _S_<sup>1</sup> )<sup>_∼_</sup> = Z. Two useful views follow. (i) _Poincaré/return map:_ sampling at phase _ϕ_ 0 defines _Fϕ_ 0 : _x_ ( _t_ ) _�→ x_ ( _t_ + _T_ ); fixed points and periodic points of _Fϕ_ 0 are closed orbits on _S_<sup>1</sup> , i.e., cycles [45]. (ii) _Cross-frequency nesting:_ with _θ_ and _γ_ phases, time quotients to a torus _Sθ_<sup>1</sup><sup>_×S_</sup> _γ_<sup>1and</sup><sup>_H_1</sup><sup>_∼_=Z2; winds (</sup><sup>_kγ, kθ_) encode hierarchical cycles [8].</sup><sup>_Summary._Phase coding</sup> turns linear sequences into cyclic invariants: the absolute start/end times are identified on _S_<sup>1</sup> , so boundaries telescope away and only closed traversals persist. Coincidence gates which edges exist; _∂_<sup>2</sup> =0 guarantees unmatched endpoints cannot accumulate into memory, while completed cycles survive as stable traces. 

## **3.2 Coincidence Detection as Topological Closure** 

Lemma 5 establishes that oscillatory phase coding furnishes a natural scaffold for aligning events on the circle _S_<sup>1</sup> , ensuring that candidate trajectories can be organized into cyclic frames. However, phase alignment alone does not guarantee stability: without a mechanism to prune misaligned or inconsistent events, spurious boundaries would accumulate and prevent reliable cycle formation. Lemma 6 addresses this gap by showing how coincidence detection enforces closure at the level of spike trains, cancelling mismatches as boundary terms and preserving only those cycles that survive across trials. Together, these results formalize the complementary roles of phase scaffolding and coincidence pruning in transforming transient alignments into reproducible cognitive invariants. 

**Lemma 6** (Coincidence-Induced Closure and Survival of Reproducible Cycles) **.** _Let N_ = _{_ 1 _, . . . , n} be a set of units (neurons) producing a spike train S_ = _{_ ( _i, tk_ ) _} with phases ϕ_ ( _tk_ ) _∈ S_<sup>1</sup> _. Fix a coincidence window_ ∆ _∈_ (0 _, π_ ) ∆ _and define the_ coincidence relation _i ↔ j iff there exist spikes_ ( _i, t_ ) _,_ ( _j, t_<sup>_′_</sup> ) _∈ S with |ϕ_ ( _t_ ) _− ϕ_ ( _t_<sup>_′_</sup> ) _|S_ 1 _≤_ ∆ _and t < t_<sup>_′_</sup> _(to orient time). Construct the directed 1–skeleton G_ ∆( _S_ ) _whose vertex set is N and whose (possibly multiple)_ ∆ _oriented edges are e_ = ( _i → j_ ) _for every coincident pair i ↔ j. Let C_ 1( _G_ ∆) _be the free abelian group on edges and C_ 0( _G_ ∆) _the free abelian group on vertices, with boundary ∂_ : _C_ 1 _→ C_ 0 _given by ∂_ ( _i → j_ ) = _j − i. Define the_ coincidence aggregation _c_ ∆( _S_ ) _∈ C_ 1( _G_ ∆) _by summing all oriented edges (with multiplicities) generated by coincident pairs, and the_ coincidence projection Π∆ : _C_ 1( _G_ ∆) _−→ Z_ 1( _G_ ∆) := ker _∂ as the (linear) projection onto the cycle space (e.g., orthogonal projection with respect to any inner product on C• or the canonical decomposition C_ 1 = _Z_ 1 _⊕ B_ 1<sup>_⊥).Then we have:1)_</sup><sup>**_Closure by coincidence._**</sup><sup>_The_coincidence detector</sup><sup>_K_∆:=Π∆</sup><sup>_◦_(</sup><sup>_·_)</sup><sup>_enforces_</sup> _closure: z_ ∆( _S_ ) := _K_ ∆� _c_ ∆( _S_ )� _∈ Z_ 1( _G_ ∆) _and ∂z_ ∆( _S_ ) = 0 _. Moreover, the edges removed by K_ ∆ _are precisely those whose net contribution appears in ∂c_ ∆( _S_ ) _; i.e. misaligned spikes are canceled as boundary terms and do not survive in z_ ∆( _S_ ) _. 2)_ **_Survival of reproducible cycles (stability)._** _Suppose S_<sup>(1)</sup> _, . . . , S_<sup>(</sup><sup>_T_)</sup> _are trials with phase jitter at most_ 

11 

_arXiv_ Template 

A PREPRINT 

_ε <_ ∆ _(i.e. every coincidence in one trial has a matched coincidence within phase distance ε in all others, with the same orientation). Then for all t,_ [ _z_ ∆( _S_<sup>(</sup><sup>_t_)</sup> )] = [ _z_ ∆( _S_<sup>(1)</sup> )] _∈ H_ 1( _G_ ∆; Z) _, so the homology class is trial-invariant. In particular, in the persistence module obtained by varying the window δ ∈_ ( _ε,_ ∆] _, this class has positive lifetime and therefore_ survives _while nonreproducible coincidences die as boundaries._ 

_Proof sketch._ (1) By construction, _∂c_ ∆( _S_ ) counts net imbalance of incident coincidences at each vertex (incoming minus outgoing). Projecting onto ker _∂_ removes exactly those components whose boundary is nonzero; hence _z_ ∆( _S_ ) _∈ Z_ 1 and _∂z_ ∆( _S_ ) = 0. Informally, coincidences that do not close are eliminated as boundary terms; only closed flow persists. (2) Phase jitter _ε <_ ∆ induces edge correspondences between the _G_ ∆( _S_<sup>(</sup><sup>_t_)</sup> ) that preserve orientation and incidence, yielding chain homotopic _c_ ∆( _S_<sup>(</sup><sup>_t_)</sup> ). Projection to _Z_ 1 commutes with these homotopies, so the resulting _z_ ∆( _S_<sup>(</sup><sup>_t_)</sup> ) are homologous. Viewing _δ_ as a filtration parameter, unmatched (nonreproducible) edges vanish at _δ ↘ ε_ , whereas reproducible cycles define a bar of positive length in _H_ 1, hence survive. 

Lemma 6 established that coincidence detection enforces closure by cancelling misaligned spikes, ensuring that only reproducible cycles survive. Fig. 5 illustrates this principle: when presynaptic spikes align within a coincidence window ∆ (top), their inputs sum coherently and trigger a postsynaptic spike, corresponding to _∂γ_ = 0 (closure). When spikes fall outside the window (bottom), they remain as unmatched boundaries that cancel one another, yielding no output. The inset shows the topological analogy: different paths that bound the same face _σ_ cancel in homology, just as misaligned temporal fragments fail to stabilize into persistent cycles. Formally, we have 

**Definition 2** (Topological Closure) **.** _Let_ ( _X, τ_ ) _be a topological space and A ⊆ X. The_ closure _of A, denoted A, is defined as A_ =<sup>�</sup> _{C ⊆ X | C is closed and A ⊆ C}. Equivalently, A consists of all points x ∈ X such that every open neighborhood U ∈ τ with x ∈ U satisfies U ∩ A̸_ = ∅ _._ 

With the formal notion of closure in hand, we now _operationalize_ it in neural dynamics: replace open neighborhoods by temporal coincidence windows and subsets _A_ by sets of candidate spikes. Under this identification, the “points in the closure” are precisely spikes that recurrently co-occur within a window, and the homological reading of closure ( _∂_<sup>2</sup> = 0) corresponds to cancelling unmatched, out-of-window events as boundary terms. This yields a direct bridge from topological closure to coincidence-driven cycle formation in neural circuits. For a PNG to persist, spikes from multiple presynaptic neurons must converge within a narrow temporal window at their postsynaptic targets. Coincidence detection acts as a filter: inputs that arrive in synchrony are integrated, while those that fall outside the coincidence window are effectively cancelled. This selective integration implements the algebraic identity _∂_<sup>2</sup> = 0: misaligned spikes behave like open boundaries that fail to connect, whereas synchronous arrivals cancel boundary terms and enforce cycle closure. In this way, only temporally coherent activity contributes to a closed 1-cycle in the neural state space. Once closure is achieved, spike-timing dependent plasticity (STDP) reinforces the recurrent pathways that produced coincident input [21]. Potentiation strengthens the synapses along routes that consistently deliver spikes within the window ∆, while depression weakens those that fail to align. Over repeated activations, this differential plasticity stabilizes the trajectory as a reentrant cycle: the cycle not only replays reliably, but also becomes resistant to perturbations of individual spike times. In summary, coincidence detection, together with STDP, extracts the low-entropy content variable Φ: a reproducible invariant that persists as a memory trace and can later be recalled or recombined into higher-order structures [54]. 

The principle “coincidence detection = boundary cancellation” can now be made explicit. When presynaptic spikes converge within the coincidence window, their temporal boundaries align and cancel, producing a closed cycle that can drive a stable postsynaptic response [46]. In contrast, when spikes arrive outside the window, they leave residual unmatched boundaries that fail to close, and no postsynaptic output is generated. Figure 5 illustrates this correspondence: in the neural case, misaligned spikes cancel each other’s contributions and disappear from the effective cycle; in the topological case, paths that differ by the boundary of a 2-simplex _σ_ cancel in homology. In both settings, coincidence detection enforces the identity _∂_<sup>2</sup> = 0, ensuring that only closed cycles survive as memory-bearing invariants. **Principle 3** (Coincidence Detection as Boundary Cancellation) **.** _Let {vi} denote neural events (e.g., spikes) indexed in time, and let eij_ = [ _vi, vj_ ] _denote a directed edge formed when two events fall within a coincidence window_ ∆ _t. Define a chain c_ =<sup>�</sup> ( _i,j_ )<sup>_eijoverallcoincidentpairs.1)Ifeventsaremisaligned(|ti−tj|>_∆</sup><sup>_t),noedgeis_</sup> _formed; the fragment remains an open chain with nonvanishing boundary ∂eij_ = _vj − vi. 2) If events are coincident (|ti − tj| ≤_ ∆ _t), opposite boundaries cancel: ∂c_ =<sup>�</sup> ( _vj − vi_ ) = 0 _. In summary, coincidence detection implements the algebraic rule ∂_<sup>2</sup> = 0 _: unmatched endpoints dissipate, while synchronous inputs enforce closure. Biologically, this ensures that only temporally aligned inputs reinforce into stable cycles, whereas misaligned fragments are pruned._ **Example 2** (Grid/Place Cells via Oscillatory Phase Coding and Coincidence Detection) **.** _Let an animal move along a path x_ ( _t_ ) _∈_ R<sup>2</sup> _during exploration. A hippocampo-entorhinal_ theta _oscillation provides a cyclic temporal scaffold θ_ ( _t_ ) = _ω_ Θ _t_ mod 2 _π on S_ Θ<sup>1</sup><sup>_(_</sup><sup>**_oscillatoryphasecoding_**</sup><sup>_).Entorhinalgridcellsgjaremodeledbyspatialphases_</sup> 

12 

_arXiv_ Template 

A PREPRINT 



<!-- Start of picture text -->
coincidence  ⇒ closure:<br>∂γ = 0 preserved<br>window ∆<br>A<br>∂σ<br>B t<br>C<br>A output (closure)<br>B t PSTH<br>C<br>misaligned no output: boundaries cancel<br>∂ -terms do not sum to zero<br>difference of paths = ∂σ<br>non-coincidence  ⇒ cancellation:<br><!-- End of picture text -->

Figure 5: **Coincidence detection = boundary cancellation.** _Left:_ Three presynaptic spike trains ( _A, B, C_ ). **Top:** Spikes align within a coincidence window ∆ (green band), summate, and produce a postsynaptic spike (closure). **Bottom:** Spikes are misaligned; inputs fail to coincide in ∆, so no output occurs (boundaries do not cancel). _Right inset:_ Topological analogy - when two paths differ by the boundary of a face ( _∂σ_ ), their difference cancels in homology; likewise, misaligned temporal fragments behave as open boundaries, while coincidence implements _∂_<sup>2</sup> = 0, leaving only closed cycles. 

_φj_ ( _x_ ) = _⟨kj, x⟩_ + _ϕj_ mod 2 _π, with wavevectors kj arranged on (approximately) hexagonal lattices; jointly these induce a torus code on T_<sup>_m_</sup> = ( _S_<sup>1</sup> )<sup>_m_</sup> _and, when combined with theta, a phase space S_ Θ<sup>1</sup><sup>_× T m._</sup><sup>**_Coincidence detection._**</sup> _Let a downstream (hippocampal)_ place cell _p pool inputs from a set G of grid cells with synaptic weights wj >_ 0 _. Define a coincidence kernel κ_ ∆ _(e.g., von Mises or boxcar) of width_ ∆ _≪_ 2 _π on the circle. The phase-locked input to p at time t is Ip_ ( _t_ ) =<sup>�</sup> _j∈G_<sup>_wjκ_∆</sup> � _θ_ ( _t_ ) _− φj_ � _x_ ( _t_ )�<sup>�</sup> _. The postsynaptic cell fires when the_ theta-gated coincidence functional _Cp_ [ _x_ ] = _T_ <u>1Θ</u> � _tt_ 00+ _T_ Θ _Ip_ ( _t_ ) _dt exceeds a threshold τ ; here T_ Θ = 2 _π/ω_ Θ _. Because κ_ ∆ _is sharply peaked, misaligned phases average out over a cycle, while aligned phases_ sum coherently _._ **_Claims._** _1) (_ Scaffold Ψ _) Theta imposes a cyclic temporal parameterization S_ Θ<sup>1</sup><sup>_, and grid phases φjtile space periodically; together they provide a_</sup> _high-entropy scaffold_ Ψ _over S_ Θ<sup>1</sup><sup>_× T m.2) (_Content Φ via coincidence</sup><sup>_) A_place field</sup><sup>_for p emerges at locations x∗_</sup> _where_ multi-lattice phase alignment _holds: θ_ ( _t_<sup>_∗_</sup> ) _≈ φj_ ( _x_<sup>_∗_</sup> ) _(mod_ 2 _π) for many j. At such x_<sup>_∗_</sup> _, Cp_ [ _x_ ] _> τ and p fires reproducibly, defining a low-entropy content invariant_ Φ _. 3) (_ Boundary cancellation _⇒_ closure _) Along an exploratory trajectory segment σ that does_ not _return near x_<sup>_∗_</sup> _, phase misalignment causes_ � _σ_<sup>_Ip_(</sup><sup>_t_)</sup><sup>_dt to cancel (_boundary terms</sup><sup>_do_</sup> _not accumulate). When the animal revisits x_<sup>_∗_</sup> _in a closed tour γ (home cycle), aligned contributions add over θ-cycles while misaligned ones cancel, yielding a_ closed _neural trajectory with ∂γ_ = 0 _. Thus coincidence detection implements_ boundary cancellation _(algebraically ∂_<sup>2</sup> = 0 _), so only closed cycles persist. 4) (_ Order invariance _) If two paths γ, η traverse the same set of grid phases and both return to home, the cycle-integrated coincidence depends on the_ multiset _of aligned phase hits, not their order. Hence the induced class in H_ 1 _is identical:_ [ _γ_ ] = [ _η_ ] _. 5) (_ Homological substrate _) With two incommensurate grid axes plus theta, phases live on S_ Θ<sup>1</sup><sup>_× S_1</sup><sup>_× S_1</sup><sup>_, whose first homology is H_1</sup><sup>_∼_= Z3</sup><sup>_.Integer_</sup> _windings encode_ hierarchical cycles _: gamma-in-theta microcycles accumulate into spatial reentrant cycles that stabilize place fields._ **_Conclusion._** _Oscillatory phase coding supplies the_ scaffold _(_ Ψ _), and coincidence detection prunes it to_ content _(_ Φ _) by canceling misaligned inputs and reinforcing aligned ones. The surviving, reproducible grid-place patterns are_ closed cycles _that are insensitive to traversal order and persist as homology classes. Thus, grid and place cells instantiate_ topological closure _: memory arises as invariant cycles formed by theta-gated phase alignment and coincidence-based boundary cancellation._ 

**Summary.** Oscillatory phase coding supplies the cyclic scaffold (Ψ), ensuring that experience is embedded within recurrent temporal frames, while PNGs implement content cycles (Φ) stabilized by coincidence detection. Together they instantiate the algebraic identity _∂_<sup>2</sup> = 0 in neural dynamics [37]: oscillations guarantee that trajectories are organized into cycles, and PNGs ensure that only nontrivial, reproducible cycles survive as memory traces. In this way, Ψ and Φ are dynamically aligned: the scaffold partitions time into contextual windows, while coincidence detection filters and stabilizes only those spike patterns that achieve closure within these windows. The outcome is a neural substrate in which memory is not stored as isolated events, but as persistent cycles embedded in oscillatory structure [13]. 

This perspective naturally motivates a closer examination of polychronous neural groups (PNGs) [42]. If oscillations provide the scaffold for cycle formation, then PNGs are the concrete realizations of those cycles in spiking networks. By combining axonal delays, coincidence detection, and STDP, PNGs produce reproducible spatiotemporal trajectories that can be iterated, nested, and recombined. While oscillatory phase coding establishes the global conditions for closure, PNGs reveal how the brain implements cycle formation locally. In the next subsection, we formalize this principle by 

13 

_arXiv_ Template 

A PREPRINT 

showing how PNGs organize cognition as a _hierarchy of cycles_ , ranging from micro-level 1-cycles to higher-order perceptual, motor, and abstract cycles. 

## **3.3 PNGs as Hierarchical Cycle Machine** 

**Biological picture.** Polychronous neural groups (PNGs) provide a natural substrate for understanding the emergence of invariant cycles in biological neural networks [42]. Their defining property is that precise spike-timing patterns, stabilized by axonal delays and spike-timing dependent plasticity (STDP) [21], generate reproducible closed cycles in neural state space. In this subsection, we formalize the principle that PNGs organize cognition as a _hierarchy of cycles_ , ranging from micro-level 1-cycles to higher-order perceptual, motor, and abstract cycles (see Fig. 6 for a schematic illustration). At the mechanistic level, axons with heterogeneous delays _dij_ and STDP create polychronous matches: spikes arriving within a coincidence window ∆ ignite a reproducible spatiotemporal pattern, forming a PNG. When the sum of delays around a route resonates with a carrier rhythm (e.g., _θ_ ), recurrent activation _closes a cycle_ . Importantly, different micro-routes that arrive within ∆ collapse to the same postsynaptic event, yielding _order-invariant_ readout. This shows that PNGs naturally implement the principle of closure: only spike configurations that align in time survive as stable cycles, while misaligned ones vanish as boundaries. Moreover, cross-frequency nesting ( _gamma-in-theta_ ) and replay (ripples) compose these micro-cycles into a hierarchy that amortizes past solutions, illustrating how memory consolidation builds upon the same cycle-forming machinery. 

**PNGs as 1-cycles (** Φ **).** The biological description can be formalized topologically. Within the oscillatory scaffold (Ψ), PNGs are embedded as the concrete realizations of closed 1-cycles. Each PNG corresponds to a delay-locked trajectory of spikes _γ_ that is reproducible across trials and stable under perturbations of individual spike times. Coincidence detection enforces _∂γ_ = 0: open spike chains cancel at their boundaries, leaving only closed cycles. Therefore, PNGs correspond to nontrivial homology classes [ _γ_ ] _∈ H_ 1( _Z_ ), which serve as the low-entropy content units (Φ) of memory. This establishes PNGs as the bridge between biological mechanisms of spike timing and the algebraic invariants of homology. Having shown how PNGs realize 1-cycles, we now extend the construction beyond the micro-scale. The key insight is that the same closure and order-invariance principles can be iterated and composed: _cycles can be coupled across modalities (perception and action), and further composed into higher-order cycles that capture abstract plans and concepts_ . To connect this insight more directly to spike-level mechanisms, we next characterize how polychronous closure produces neural 1-cycles with order-invariant readout. 

**Theorem 2** (Polychronous Closure _⇒_ Neural 1-Cycles with Order-Invariant Readout) **.** _Let G_ = ( _V, E_ ) _be a directed synaptic graph with delays dij >_ 0 _and weights wij updated by STDP. Fix a coincidence window_ ∆ _>_ 0 _and a carrier period T_ Θ _(e.g., θ). Suppose there exists a directed cycle γ_ = ( _i_ 1 _→ i_ 2 _→· · · → im → i_ 1) _such that_ � _mk_ =1<sup>_di_</sup> _k_<sup>_i_</sup> _k_ +1<sup>_−nT_Θ</sup> _for some n ∈_ Z _, and_ � _mk_ =1<sup>_wi_</sup> _k_<sup>_i_</sup> _k_ +1<sup>_≥τ, for a cycle-gain threshold τ>_0</sup><sup>_.Then_</sup> ��� ��� _≤_ ∆ _we have: 1) (_ reentrant closure _) The induced Poincaré map on the phase torus admits a stable fixed point: the PNG reactivates after nT_ Θ _(within_ ∆ _) and forms a recurrent_ neural 1-cycle _. 2) (_ order-invariant readout _) Any micro-variation of spike routes that preserves coincidence within_ ∆ _produces the same postsynaptic event and the same closed cycle class in the timing-aware chain complex (i.e., the readout is invariant to the order of converging micro-paths)._ 

_Proof sketch._ STDP aligns effective delays along potentiated paths; resonance with _T_ Θ yields a return map near the identity on phase. cycle gain above threshold stabilizes recurrence (1). Coincidence detection integrates arrivals within ∆, so permutations of converging micro-routes are indistinguishable at readout; algebraically they sum to the same 1-chain with _∂z_ = 0 (2). 

The following corollary generalizes the Hebbian learning principle from the cycle persistence perspective. 

**Corollary 3** (Hebbian-STDP Reinforcement _⇒_ Polychronous Cycle Persistence) **.** _Consider the setting of Lemma 6. Suppose a set of synapses along a directed cycle γ_ = ( _i_ 1 _→· · ·→ im → i_ 1) _undergo repeated co-activation such that: 1) (_ Temporal Hebbian condition _) Pre-before-post spike timing on each edge_ ( _ik → ik_ +1) _falls within the potentiating STDP window on average, while post-before-pre occurrences fall predominantly in the depressing window off the cycle; 2) (_ Coincidence condition _) The cycle’s effective delay sums satisfy_ ��� _k_<sup>_di_</sup> _k_<sup>_i_</sup> _k_ +1<sup>_−nT_Θ</sup> �� _≤_ ∆ _for some n ∈_ Z _, with coincident arrivals at postsynaptic targets within the window_ ∆ _; 3) (_ Gain condition _) The induced weight dynamics drive_ � _k_<sup>_wi_</sup> _k_<sup>_i_</sup> _k_ +1<sup>_≥τ(cycle-gain threshold).Then the cycle γbecomes a persistent_neural 1-cycle</sup><sup>_that reliably reenters_</sup> _after nT_ Θ _and yields order-invariant readout. In particular, the closed-cycle memory trace corresponds to a nontrivial class_ [ _γ_ ] _∈ H_ 1( _Z_ ) _._ 

_Proof sketch._ Condition (1) implements a temporally refined Hebbian rule (STDP) that selectively potentiates synapses consistent with the cycle’s pre _→_ post timing, while suppressing competing routes. Condition (2) ensures coincidence 

14 

_arXiv_ Template 

A PREPRINT 

detection: misaligned spikes cancel as boundaries, whereas aligned arrivals enforce _∂γ_ = 0. Condition (3) guarantees that the reentrant trajectory is self-sustaining; together with the _θ_ resonance in (2), the induced Poincaré map admits a stable fixed point. Theorem 2 then applies, establishing both persistence and order-invariant readout; nontriviality in homology follows from closure under perturbations and the failure to contract to a boundary. 

**Theta-gamma nesting as scaffold-closure hierarchy.** From this perspective, slow rhythms such as theta (4-8 Hz) furnish the contextual scaffold (Ψ) by segmenting experience into macro-cycles, while faster gamma oscillations (30-100 Hz) embed discrete content packets within these cycles. Oscillatory phase coding provides the temporal scaffold: linear time is folded onto the circle _S_<sup>1</sup> , so that events are organized by phase rather than absolute chronology [58, 18, 17, 14]. This cyclic parameterization ensures that each theta cycle acts as a contextual frame, within which gamma bursts encode ordered but bounded packets of content. 

Coincidence detection then enforces closure inside this scaffold: spikes from multiple presynaptic sources must converge within narrow gamma windows to generate a postsynaptic response [47, 78, 16]. Misaligned spikes cancel as open boundaries, while coincident spikes close into invariant cycles, implementing the homological identity _∂_<sup>2</sup> = 0. STDP further reinforces those gamma packets that reliably fall into the same theta-defined temporal slots, pruning transient alignments, and stabilizing reproducible cycles [60, 10, 20]. The result is a nested scaffold-closure hierarchy: theta oscillations create high-entropy contextual windows (Ψ), gamma packets embed low-entropy content (Φ) within them, and coincidence detection ensures that only closed and reproducible gamma cycles persist. In this way, theta-gamma nesting realizes the dynamic alignment of Ψ and Φ biologically, yielding coherent cycles that can be recalled, revised, or recombined across scales of perception, action, and memory [34], as illustrated in Fig. 6. 

**Proposition 4** (Cross-Frequency Nesting and Replay Induce a Hierarchy of Cycles) **.** _Let_ Γ _γ denote the family of gamma PNG cycles detected within θ phase bins {φℓ}_<sup>_L_</sup> _ℓ_ =1<sup>_, and let R denote ripple-triggered replay during NREM/quiet_</sup> _wake. Assume: (i) θ phase gates PNG ignition; (ii) replay compresses and replays subsets of_ Γ _γ and induces weight updates along the same cycles. Then: 1) (_ Nested cycles _) Phase-indexed gamma cycles assemble into a θ-indexed ring, yielding a closed trajectory in Zγ × Sθ_<sup>1</sup><sup>_(a higher-order cycle).2) (_Consolidation</sup><sup>_) Replay R increases cycle_</sup> _gains selectively on previously closed PNG cycles, pruning trivial cycles and stabilizing nontrivial homology classes (persistent memories). 3) (_ Perception-action lift _) Cross-areal reentry (cortico-BG-thalamo-hippocampal) composes perceptual PNG cycles with motor PNG cycles, producing joint cycles in ZP × ZA that are invariant to micro-order and cross-modal interleavings._ 

Proposition 4 describes how cross-frequency nesting and replay compose local PNG cycles into a multiscale hierarchy of cycles [8]. However, this hierarchy does not simply accumulate structure; it must also undergo daily selection, pruning, and stabilization. The sleep-wake rhythm provides this mechanism [35]: waking generates open exploratory chains, while sleep implements closure through replay and reactivation. In this way, the global sleep-wake cycle can be understood as the biological realization of the topological identity _∂_<sup>2</sup> = 0 [12]: boundaries left unresolved during wake are either canceled or closed during sleep, ensuring that only nontrivial cycles persist as consolidated memories. This intuition is formalized in the following lemma. 

**Example 3** (Hierarchy of Perception-Action, Meso-Scale, and Sleep-Wake Cycles) **.** _The perception-action cycle (seconds to minutes) and the sleep-wake cycle (hours to days) are not isolated phenomena but instances of a nested cycle hierarchy induced by symmetry breaking. In between these extremes lie_ meso-scale cycles _(minutes to hours), which mediate between short-term sensorimotor alignment and long-term memory consolidation. Examples include working-memory refresh cycles, decision-making cycles, theta-gamma nesting during episodic encoding, and ultradian rhythms such as the 90-minute Non-Rapid Eye Movement(NREM)-Rapid Eye Movement(REM) alternation. Across these scales: 1)_ Micro-scale (perception-action, seconds to minutes). _Local orderings of events (saccades, motor primitives) are irrelevant once the cycle closes, yielding order-invariant cycles that stabilize sensorimotor alignment and immediate goal achievement [36]. 2)_ Meso-scale (minutes to hours). _Working memory refresh cycles and theta-gamma nested cycles serve as intermediate scaffolds, amortizing micro-scale sensorimotor traces into episodic representations. Ultradian rhythms (e.g., NREM-REM alternations [59]) reorganize memory traces within a waking day, bridging online activity with nightly consolidation. These cycles propagate information upward, ensuring that micro traces do not dissipate but are integrated into broader episodic contexts. 3)_ Macro-scale (sleep-wake, hours to days). _Daily alternations between waking experience and offline replay integrate meso-scale traces into long-term memory [35]. Wake generates exploratory, open trajectories (σ ∈ C_ 1 _), while sleep provides closure via coincidence detection (hippocampal replay, ripple nesting), pruning trivial paths and reinforcing nontrivial homology classes_ [ _γ_ ] _∈ H_ 1 _. 4)_ Persistence across scales. _By ∂_<sup>2</sup> = 0 _, boundaries of boundaries cannot accumulate, ensuring that only closed cycles persist. Micro-cycles feed into meso-cycles, which in turn are consolidated at the macro scale, forming a recursive bootstrapping mechanism [52]. This hierarchical organization guarantees that memory traces remain invariant under reordering and perturbations, while scaling up from immediate perception–action interactions to circadian-long integration._ Summary. _Micro, meso, and macro cycles are not separate mechanisms but nested levels of a homological_ 

15 

_arXiv_ Template 

A PREPRINT 



<!-- Start of picture text -->
θ (phase ring)<br>γ<br>Cortex<br>γ<br>replay<br>amortized cycle<br>P–A composition<br>γ<br>perception & action cycles γ<br>gamma micro-cycles nested in  θ<br><!-- End of picture text -->

Figure 6: **PNG hierarchy.** Polychronous gamma cycles (micro-cycles) nest within _θ_ phase (hippocampal scaffold, marked by gray), replayed by ripples to consolidate a cortical template (amortized macro-cycle, marked by blue). Perception and action cycles (P-A composition, as marked by green) compose via reentry, yielding order-invariant joint cycles. 

_hierarchy. Each level amortizes and stabilizes the invariants of the scale below it, while contributing structured inputs to the scale above. Together they illustrate the bootstrapping principle of cognition: cycles at one timescale seed, reinforce, and reorganize cycles at another, ensuring coherence of memory and prediction across time._ 

The above example establishes that perception-action cycles [36] and sleep-wake cycles [35] are not separate mechanisms but nested layers of the same homological hierarchy, distinguished only by their temporal scale. The next step is to see how this principle is realized concretely in the daily alternation between waking experience and sleep-dependent replay. In particular, sleep provides the mechanism by which open chains of waking experience are aligned, pruned, and closed into stable cycles, ensuring that only nontrivial invariants persist as memory. The following corollary formalizes this role of the sleep-wake cycle as an operator of topological closure. 

**Corollary 4** (Sleep-Wake Cycle as Topological Closure) **.** _Let Z denote the neural state space, with trajectories generated during wake and replayed during sleep. Then the sleep–wake cycle enforces the homological identity ∂_<sup>2</sup> = 0 _at the daily scale: 1) (_ Wake as open chains _) Waking experience generates exploratory trajectories σ ∈ C_ 1( _Z_ ) _that need not close, corresponding to high-entropy contextual scaffolds (_ Ψ _). These trajectories often end in “loose boundaries” reflecting unbound alternatives or partial information. 2) (_ Sleep as closure _) During sleep, hippocampal replay (ripples nested in slow oscillations) and REM phase coordination act as coincidence detectors that align these fragments. Misaligned trajectories cancel, while aligned trajectories are reinforced, yielding closed cycles γ with ∂γ_ = 0 _. 3) (_ Persistence _) By ∂_<sup>2</sup> = 0 _, boundaries of boundaries cannot survive. Thus, each daily cycle of wake and sleep eliminates trivial chains (forgetting) while stabilizing nontrivial homology classes_ [ _γ_ ] _∈ H_ 1( _Z_ ) _(consolidated memories)._ 

**Remark:** The sleep-wake alternation implements topological closure: every waking trajectory is either collapsed or consolidated, ensuring that only invariant cycles persist as memory. In this way, sleep acts as a homological filter, removing trivial boundaries while stabilizing nontrivial cycles. Together, Theorem 3, Theorem 2, and Proposition 4 provide a unified account (cf. Fig. 6): PNGs yield recurrent neural 1-cycles, coincidence detection enforces order invariance, and cross-frequency nesting plus replay extend these micro-cycles into a hierarchy of persistent homology classes. Importantly, this hierarchy is not static but _bootstrapped_ across scales [77]: micro-level cycles provide local invariants that seed higher-order constructions, while macro-level cycles (e.g., the sleep-wake rhythm) integrate and reorganize them into more global invariants. Each cycle thus serves as both the _substrate_ for consolidating past structure and the _scaffold_ for generating new structure, enabling recursive alignment of context (Ψ) and content (Φ). This recursive bootstrapping trick ensures that information flows coherently in both space and time [52]: local perceptual or motor fragments are bound into cycles, cycles are composed into plans, and daily consolidation folds these plans into long-term memory. The result is a multiscale information-topological framework in which cognition emerges from the iterative closure and recombination of cycles across nested timescales. 

16 

_arXiv_ Template 

A PREPRINT 

# **4 Cycle is All You Need: Cognition-from-Cycle** 

At every scale of cognition, cycles serve as the primitive units of structure and meaning, but their deeper role is revealed from the perspective of _bootstrapping_ [9]. In spatial navigation, closed cycles of movement provide the first scaffold: homing trajectories and grid-cell lattice paths encode location not by absolute coordinates, but by recurrent traversals that bootstrap positional knowledge from repeated experience [63]. In perception, cycles extend this trick: oscillatory reentrant cycles synchronize distributed assemblies, binding features into coherent objects by reusing the same closure principle across sensory modalities [83]. In action, motor trajectories are stabilized by the same mechanism, closing the cycle between intention and execution so that control is bootstrapped from trial-and-error into robust routines resilient to uncertainty [81]. These navigational, perceptual, and motor cycles are not separate but interwoven, forming a multi-level hierarchy where each domain reuses the closure principle to stabilize the next (refer to Fig. 7). This recursive reliance on cycles embodies the _bootstrapping trick_ : higher-level cognition emerges not from new primitives, but from reapplication of the same topological invariant, closure under _∂_<sup>2</sup> = 0, across scales. 

## **4.1 Spatial Cycles: Navigation and Homing Behavior** 

Navigation is not merely a sequence of displacements, but the closure of movement into cycles anchored at a home location. From an evolutionary perspective, this cyclic principle reflects the _phylogenetic continuity between navigation and memory_ [15]. Long before the emergence of abstract representation, organisms evolved neural mechanisms for homing: returning to a safe base after exploration [63]. What mattered was not the precise order of local excursions, but the invariant property of cycle closure, encircling landmarks and returning reliably to _x_ 0. Hippocampal and entorhinal circuits exemplify this continuity [66]. Place cells encode discrete positions (dots, _H_ 0), while grid cells impose a lattice that supports cycles (cycles, _H_ 1). Together, they transform noisy, order-sensitive trajectories into invariant homological classes that persist as spatial memory. This organization generalizes beyond navigation: cognition itself inherits the cycle-based principle, with perception, action, and planning all grounded in cycle closure. At the foundation, homing provides a primordial case study of the dot-cycle dichotomy: local positional samples ( _H_ 0) acquire meaning only when integrated into closed cycles ( _H_ 1). The following lemma formalizes this principle, showing that homing trajectories are characterized not by the sequence of moves but by their homology class, capturing the order-invariant topological essence of navigation. 

**Lemma 7** (Order-Invariant Homing in Spatial Navigation) **.** _Let X be a planar configuration space (workspace) and let O_ = _{O_ 1 _, . . . , Om} be disjoint compact obstacles with F_ := _X \_<sup>�</sup><sup>_m_</sup> _j_ =1<sup>_Ojpath-connected.Fixabasepoint_</sup> _x_ 0 _∈F (“home”). Consider a finite library of local moves M_ = _{µ_ 1 _, . . . , µK}, each a rectifiable path inside F with well-defined winding numbers around each obstacle. For any finite sequence w_ = _µi_ 1 _· · · µiT that yields a homing trajectory γw (i.e., a cycle with γw_ (0) = _γw_ (1) = _x_ 0 _), the following holds: 1) (_ Order invariance in homology _) The first homology class_ [ _γw_ ] _∈ H_ 1( _F_ ; Z) _depends only on the multiset of traversed moves (equivalently, on the net winding vector around {Oj}_<sup>_m_</sup> _j_ =1<sup>_), not on their execution order.In particular, any permutation of the same local moves that_</sup> _remains a cycle at x_ 0 _represents the same class in H_ 1 _. 2) (_ Goal invariance _) If two homing paths γ, η have identical net winding vectors about each obstacle, then_ [ _γ_ ] = [ _η_ ] _in H_ 1( _F_ ) _; thus the_ navigational goal _“return to x_ 0 _with given obstacle-circumnavigations” is a cycle invariant that abstracts away the ordering of local steps._ 

_Proof sketch._ cycles based at _x_ 0 form _π_ 1( _F, x_ 0). The Hurewicz homomorphism _h_ : _π_ 1( _F, x_ 0) _→ H_ 1( _F_ ; Z) abelianizes concatenation, so commutators vanish in _H_ 1. Consequently, concatenating cycle segments in different orders yields the same 1-cycle class provided the path remains closed. For planar _F_ with punctures (obstacles), _H_ 1( _F_ ; Z)<sup>_∼_</sup> = Z<sup>_m_</sup> , with coordinates given by integer windings around each _Oj_ . The image _h_ ([ _γw_ ]) is precisely the net winding vector obtained by summing the contributions of the local moves; summation is commutative, hence independent of order. If two homing cycles share the same winding vector, they represent the same class in _H_ 1( _F_ ), establishing both claims. 

**Example 4** (Spatial Cycles in Navigation and Homing) **.** _The lemma manifests in animal navigation. Consider an animal returning to a “home” location x_ 0 _after exploratory movement in its environment E ⊂_ R<sup>2</sup> _[65]. The trajectory γ_ : [0 _, T_ ] _→E with γ_ (0) = _γ_ ( _T_ ) = _x_ 0 _is a closed cycle representing a_ 1 _-cycle in H_ 1( _E_ ) _. 1)_ Path integration. _In the hippocampal-entorhinal circuit [67], grid cells in MEC implement a quasi-periodic basis for location, while hippocampal place cells anchor landmarks. Neural activity encodes the double integral of velocity input (distance × direction), forming a dead-reckoning estimate. Such integrals accumulate error unless trajectories are closed. 2)_ Cycle closure as error correction. _When the animal revisits x_ 0 _, boundary conditions enforce γ_ (0) = _γ_ ( _T_ ) _, canceling accumulated drift. Algebraically, ∂γ_ = 0 _, so γ ∈ Z_ 1( _E_ ) _. Homing cycles thus act as calibration cycles stabilizing spatial memory [62]. 3)_ Biological invariants. _Empirical evidence shows that hippocampal place fields and entorhinal grid fields form attractor-like cycles that persist across trials [66, 39]. These cycles are order-invariant: what matters is cycle closure, not the micro-sequence of turns._ Summary. _Navigation illustrates how memory emerges from recurrent traversal: dead-reckoning provides a provisional scaffold, while homing cycles enforce closure and stabilize spatial_ 

17 

_arXiv_ Template 

A PREPRINT 

_invariants [63]. This mechanism grounds the phylogenetic continuity hypothesis: structured memory in higher cognition inherits its organizational principle from ancient navigation cycles._ 

**Corollary 5** (Grid-Place Homology Encodes Homing Invariance) **.** _Let E denote the external environment with landmarks, and Z the neural state space spanned by place and grid cell activity. Suppose: 1) Place cells encode local positions x ∈E as “dots,” corresponding to_ 0 _-cycles in H_ 0( _Z_ ) _. 2) Grid cells impose a periodic lattice structure that embeds trajectories into closed cycles on the torus S_<sup>1</sup> _× S_<sup>1</sup> _, corresponding to_ 1 _-cycles in H_ 1( _Z_ ) _. 3) Homing requires a return to a reference point x_ 0 _∈E, producing a cycle γ in E whose neural counterpart γ_<sup>_∗_</sup> _is represented in Z. Then: 1) (_ Order invariance _) Any path in E that returns to x_ 0 _induces the same homology class_ [ _γ_<sup>_∗_</sup> ] _∈ H_ 1( _Z_ ) _, independent of the order of intermediate moves. 2) (_ Dot-cycle unification _) Place-cell activations (dots, H_ 0 _) are bound by grid-cell cycles (cycles, H_ 1 _), ensuring that discrete positional samples are integrated into a coherent spatial invariant. 3) (_ Homing memory _) The grid–place system instantiates homing as topological closure: once ∂γ_<sup>_∗_</sup> = 0 _, the trajectory persists as a reusable neural cycle, invariant to perturbations or path-specific details. Thus, the grid-place cell code provides a neural realization of homing invariance, collapsing order-sensitive trajectories into persistent cycle classes that unify local exploration into global memory._ 

## **4.2 Perceptual Cycles: Feature Binding** 

Perception operates not in a single glance but as an iterative cycle of saccades, where successive glimpses contribute partial evidence about object identity and location. The challenge of feature binding lies in integrating these fragments into a coherent whole despite changes in fixation order and gaze trajectory. Much as homing paths in navigation collapse to cycle invariants, perceptual binding can be understood as cycle accumulation of feature votes: the generalized Hough transform (GHT) [4] pools across glimpses in a way that renders both the order of saccades and their specific sequence irrelevant once the cycle is closed. This mechanism parallels navigation, where coordinate transformations from egocentric movements to allocentric maps yield stable spatial invariants; similarly, perception transforms egocentric saccadic fragments into allocentric object representations through cycle closure. Beyond geometric voting, the _deltahomology analogy_ [54] suggests a broader interpretation of GHT: memory retrieval is indexed not by parametric templates, but by persistent homology classes that encode the invariant relational structure of features. In this way, saccade-invariant object recognition emerges as a structure-aware retrieval process, where cycles both accumulate local evidence and anchor it to topological invariants in feature space. 

**Proposition 5** (GHT-Induced Saccade and Order Invariance via Cycle Accumulation) **.** _Let G ≤ SE_ (2) _denote the (planar) saccade group acting on retinal coordinates, and let P be an object parameter space (e.g., translation–rotation– scale). Let F be a local feature extractor (e.g., edges with orientation) that is G-equivariant: F_ ( _g·I_ ) = _g·F_ ( _I_ ) _. Let H be a generalized Hough transform that maps a multiset of features S ⊂ F_ ( _I_ ) _to an accumulator A_ : _P →_ R _≥_ 0 _by voting with a model table ψ and a kernel κ: A_ ( _p_ ) =<sup>�</sup> _f ∈S_<sup>_κ_</sup> � _p − ψ_ ( _f_ )� _. Assume per-fixation gaze state gt ∈ G is known (efference copy), and define re-registered votes by applying the inverse gaze transform (or, equivalently, accumulate in the quotient P/G). Consider a sequence of saccadic glimpses It, t_ = 1 _, . . . , T , with feature sets St_ = _F_ ( _gt · I_ ) _. Define the cycle-accumulated Hough map A_<sup>¯</sup> ( _p_ ) = � _Tt_ =1 � _f ∈St_<sup>_κ_</sup> � _p − ψ_ ( _gt_<sup>_−_1</sup> _· f_ )� _. Then the following hold: 1)_ **_Order invariance._** _For any permutation π of {_ 1 _, . . . , T }, the accumulator is unchanged: A_<sup>¯</sup> _computed on_ ( _Sπ_ (1) _, . . . , Sπ_ ( _T_ )) _equals the original A_<sup>¯</sup> _. Hence_ arg max _p A_<sup>¯</sup> ( _p_ ) _is invariant to the order of glimpses. 2)_ **_Saccade invariance._** _If the saccade path closes (i.e.,_<sup>�</sup><sup>_T_</sup> _t_ =1<sup>_gt_=</sup><sup>_e)_or</sup><sup>_we re-register by g_</sup> _t_<sup>_−_1</sup> _at each step (accumulating in P/G), then A_<sup>¯</sup> _, and thus_ arg max _p A_<sup>¯</sup> ( _p_ ) _in object coordinates, is invariant to the particular saccade path. Invariance holds under any rearrangement of the same multiset of observed features. 3)_ **_Homological persistence._** _View {A_<sup>¯</sup> _τ }τ as a filtration by threshold (superlevel sets of A_<sup>¯</sup> _) on P. The dominant Hough peak induces a persistent_ 0 _-cycle; when indexed over saccade time t, the trajectory of that peak traces a_ 1 _-cycle in P × S_<sup>1</sup> _(time on a circle), which remains stable under small perturbations of features and gaze._ 

_Proof sketch._ (1) Order invariance follows from the commutativity of summation in _A_<sup>¯</sup> ; the GHT accumulator depends on the multiset of votes, not their order (abelianization mirrors _H_ 1 collapsing commutators). (2) By _G_ -equivariance of _F_ and re-registration by _gt_<sup>_−_1, votes are expressed in object-centric coordinates; a closed saccade path (or explicit</sup> quotienting by _G_ ) removes gaze as a nuisance, yielding saccade-invariant peaks. (3) As _τ_ varies, superlevel sets of _A_<sup>¯</sup> produce a persistence module; the principal component (object hypothesis) corresponds to a persistent 0-cycle. Across cyclic saccade time, its track is a closed cycle in _P × S_<sup>1</sup> , stable by standard persistence stability theorems. 

The so-called “binding problem” in perception [83] is ill-posed because local features, edges, orientations, or colors, are ambiguous when considered in isolation. Without a global organizing principle, there is no unique way to decide which features belong together as a coherent object, particularly when fixations reorder the sequence of inputs or when multiple objects share similar features. Topological closure via cycle accumulation provides an alternative solution: 

18 

_arXiv_ Template 

A PREPRINT 

by pooling votes across saccades and re-registering them into a common object-centered frame, the system enforces a coincidence detection principle [46]. Misaligned features cancel as open chains, while consistent co-occurrences reinforce one another, closing into stable cycles. In this way, feature binding is not decided by arbitrary local pairings, but by the global constraint _∂_<sup>2</sup> = 0: only those feature constellations that survive as closed cycles across space and time persist as object hypotheses. In this way, cycle accumulation transforms the underdetermined binding problem [29] into a well-posed one, where invariance and persistence emerge from the algebraic structure of closure. 

Classical approaches to feature binding often rely on Bayesian inference, where priors and likelihoods are combined to estimate the most probable configuration of features. While powerful, this framework does not by itself guarantee stability: competing hypotheses can oscillate, and order-dependent evidence integration may bias the outcome. In contrast, the cycle-closure approach enforces an algebraic constraint: features that do not fit into a closed cycle are systematically canceled, while those that align coherently are stabilized into homology classes. This difference is crucial: Bayesian models may assign probability mass to multiple, incompatible bindings, but the topological condition _∂_<sup>2</sup> = 0 ensures that only closed, order-invariant cycles survive. From this perspective, coincidence detection acts not as a probabilistic weight but as a boundary operator, pruning spurious bindings and leaving behind only those feature constellations that constitute persistent object representations. 

## **4.3 Action Cycles: Trajectory Stabilization** 

Perception and action form dual components of the cognitive cycle, operating in opposite informational directions [69]: perception maps environmental input into latent representations, while action projects latent plans back onto the environment. Closure in this perception-action cycle [36] requires not only that perceptual fragments be bound into coherent objects, but also that motor commands converge onto stable trajectories that achieve intended goals. Without action, the cycle remains open, leaving perception unanchored to outcomes; without perception, action lacks contextual guidance. Importantly, trajectory stabilization in motor control depends on the same principle of order invariance that governs perceptual binding [81]: just as object recognition remains robust to the order of saccades, successful actions must remain robust to the sequencing of micro-movements [73]. By collapsing order-dependent variations into invariant cycles, the system ensures that motor execution returns reliably to its intended target, even under perturbations [72]. Therefore, action cycles provide the complementary half of closure, transforming latent plans into embodied invariants that complete the perception-action cycle. Formally, we have 

**Proposition 6** (Order Invariance in Motor Control via Cycle Formation) **.** _Let Z be a latent action manifold with base state x_ 0 _(rest or home posture). Let M_ = _{m_ 1 _, . . . , mk} be a finite set of motor primitives, each represented as a path µi_ : [0 _,_ 1] _→Z with µi_ (0) _, µi_ (1) _lying in neighborhoods of feasible states. Suppose a composite action w_ = _mi_ 1 _· · · miT produces a closed trajectory γw with γw_ (0) = _γw_ (1) = _x_ 0 _. Then we have: 1) The homology class_ [ _γw_ ] _∈ H_ 1( _Z_ ) _depends only on the net composition of primitives, not on their execution order, provided the trajectory remains closed. 2) Goal-directed actions (e.g., homing or grasping) are represented as cycle classes_ [ _γw_ ] _, which abstract away the precise ordering of intermediate motor commands. 3) Such classes are persistent under perturbations in execution, reflecting the robustness of motor memory._ 

_Proof sketch._ Motor primitives concatenate as cycles in _π_ 1( _Z, x_ 0). Passing to _H_ 1, commutators vanish, so the resulting class depends only on the cumulative 1-chain (the “net cycle”), not the order of moves. Thus, all permutations of a fixed set of primitives realizing the same closed trajectory define the same homology class. Persistence follows from homology stability under perturbations. 

Proposition 6 establishes that motor execution inherits the same order-invariance property observed in perception: once a closed cycle is formed, the specific sequencing of micro-primitives becomes irrelevant, and goal-directed actions are encoded as persistent cycle classes. However, cognition does not rely on isolated perceptual or motor cycles alone. The true power of cycle formation emerges when these domains are coupled and recursively composed: perceptual cycles bind sensory fragments into coherent objects, motor cycles stabilize trajectories toward goals, and their integration in the perception-action cycle produces cross-modal invariants [50]. Iterating this process yields a hierarchy of cycles, from micro-level trajectories to higher-order concepts, each stabilized by the closure principle _∂_<sup>2</sup> = 0. The following theorem formalizes this hierarchical organization of cycles, showing how bootstrapping implements it biologically across scales. 

**Theorem 3** (Bootstrapping Yields a Hierarchy of Invariant Cycles) **.** _Let Z be a latent state space with symmetry group G acting on it. Suppose inference dynamics are initially G-symmetric but are perturbed by contextual selection_ Ψ _, breaking the symmetry. Then we have: 1) (_ Local cycles _) At the micro level, each broken symmetry produces a closed trajectory γ_ 1 _⊂Z such that ∂γ_ 1 = 0 _. These cycles stabilize perceptual or motor invariants that are robust to the order of local operations (e.g. saccade order in vision, primitive order in motor control). 2) (_ Perception-action cycles _) Coupling perceptual cycles_ [ _γ_<sup>_P_</sup> ] _∈ H_ 1( _ZP_ ) _with motor cycles_ [ _γ_<sup>_A_</sup> ] _∈ H_ 1( _ZA_ ) _yields joint cycles_ [Γ] _∈ H_ 1( _ZP × ZA_ ) _._ 

19 

_arXiv_ Template 

A PREPRINT 

_These cycles are invariant to the ordering of both perceptual and motor steps, including cross-modal interleavings, provided the cycle closes with respect to_ Ψ _. Thus, goal invariance emerges across modalities. 3) (_ Hierarchical composition _) Iterated cycle formation produces higher-order invariants: compositions of cycles generate nontrivial homology classes in Hk_ ( _Z_ ) _for k >_ 1 _, representing abstract plans and concepts that persist across contexts. These larger cycles embody_ order invariance at multiple scales _, unifying local actions into global structures. 4) (_ Persistence _) By ∂_<sup>2</sup> = 0 _, all such cycles are closed. Trivial cycles collapse (short-lived scaffolds), while nontrivial cycles define persistent homology classes robust to perturbations of_ Ψ _and f . Hence, memory emerges as the stable residue of broken symmetry, organized into a nested hierarchy of invariant cycles._ 

_Proof sketch._ (1) Follows from Lemma 1: broken symmetry and feedback induce local cycles. (2) Uses Theorem 4: joint cycles in _ZP × ZA_ are order-invariant across perception and action. (3) Higher-order cycles follow from the Künneth theorem for homology, which describes how tensor products of cycle classes yield higher-dimensional invariants. (4) Stability is guaranteed by the homological identity _∂_<sup>2</sup> = 0, ensuring persistence of nontrivial cycles. 

Theorem 3 establishes that cognition is organized through a hierarchy of cycles, beginning with local invariants and extending to higher-order structures that persist across contexts. Note that perception and action do not operate as independent hierarchies: their true significance emerges when they are coupled into a single recurrent cycle. Perception supplies invariant features that stabilize sensory interpretation, while action closes trajectories that stabilize motor execution. The feedback between these domains ensures that neither side remains open-ended [36]: perceptual cycles must be anchored to outcomes, and motor cycles must be guided by contextual scaffolds. This mutual dependency is captured by CCUP [56], which aligns context (Ψ) with content (Φ) across modalities. The following theorem formalizes this principle by showing how the perception–action cycle itself constitutes a higher-order invariant: a closed cycle in the joint space _ZP × ZA_ , robust to the ordering and interleaving of perceptual and motor steps. 

**Theorem 4** (Perception-Action Cycles as Higher-Order Order Invariants) **.** _Let ZP be a perceptual latent space with local features_ Φ _and ZA be an action latent space with motor primitives µ. Suppose: 1) Perceptual glimpses γ_<sup>_P_</sup> _close to cycles_ [ _γ_<sup>_P_</sup> ] _∈ H_ 1( _ZP_ ) _that are invariant to the order of glimpses (Proposition 5). 2) Motor trajectories γ_<sup>_A_</sup> _close to cycles_ [ _γ_<sup>_A_</sup> ] _∈ H_ 1( _ZA_ ) _that are invariant to the order of primitives (Proposition 6). 3) Perception and action are coupled by a feedback operator F_ : _ZP × ZA →ZP × ZA that enforces reciprocal updating (CCUP). Then the joint trajectory_ Γ = ( _γ_<sup>_P_</sup> _, γ_<sup>_A_</sup> ) _defines a cycle_ [Γ] _∈ H_ 1( _ZP × ZA_ ) _that is invariant not only to the order of perceptual glimpses and the order of motor primitives separately, but also to any interleaving of perception and action steps, provided the joint cycle closes. This yields a_ perception–action cycle _as a higher-order cycle representing goal invariance across modalities._ 

_Proof sketch._ Closure in _ZP_ and _ZA_ separately ensures [ _γ_<sup>_P_</sup> ] _∈ H_ 1( _ZP_ ) and [ _γ_<sup>_A_</sup> ] _∈ H_ 1( _ZA_ ) are well defined and order-invariant. The product space _ZP × ZA_ has homology given by _H_ 1( _ZP_ ) _⊕ H_ 1( _ZA_ ). Interleavings of perception and action correspond to different concatenations in _π_ 1, but under the Hurewicz map to _H_ 1 these permutations commute. Thus [Γ] is invariant to any reordering of perceptual or motor steps, including cross-modal orderings, as long as the cycle closes jointly. 

Theorem 4 establishes that perception and action, when coupled through reciprocal feedback, form joint cycles that remain invariant under arbitrary interleavings of glimpses and motor primitives. This result highlights that the essence of cognition is not merely in the separate closure of perceptual or motor loops, but in their synchronized integration into higher-order invariants spanning modalities [79]. To formalize how such integration is achieved, one requires a framework that treats local perceptual fragments and global motor goals within the same algebraic apparatus [2]. Sheaf and co-sheaf theory provide exactly this: sheaves describe how local features glue into coherent global percepts, while co-sheaves describe how global intentions decompose into locally executable primitives. These dual constructions allow us to generalize the topological closure principle ( _∂_<sup>2</sup> = 0) from joint cycles to the binding of perception and planning, motivating the following subsection. 

# **5 More is Different: from High-order Invariance to Global Consciousness** 

Earlier, we showed that homing trajectories yield _order-invariant_ 1-cycles: once a path closes, its homology class depends only on the multiset of moves, not their literal order. In realistic cognition, however, many such loops co-occur and interact across modalities (perception, action, planning), and what matters is not merely the invariance of each loop in isolation but the _invariance of their joint behavior_ under interleaving and recombination. This is the sense in which, echoing Anderson’s dictum that “more is different,” [1] closure must operate at higher orders: invariants of invariants become the relevant objects. To make this precise, we introduce a definition that lifts order invariance from single loops to _systems of loops_ whose closures persist jointly across contexts and modalities. 

20 

_arXiv_ Template 

A PREPRINT 



<!-- Start of picture text -->
Spatial cycles Perceptual cycles<br>(navigation / mapping) (feature binding)<br>Sheaf (binding): glue local features  → global coherence Action cycles<br>(trajectory stabilization)<br>pose features goal<br>state estimate / map  ↔ object hypotheses task constraints  ↔ affordances<br>cycle closure landmarks object grouping feedback control<br>Cosheaf (planning): unfold global plan  → local controls<br><!-- End of picture text -->

Figure 7: Cycles as the organizing principle: spatial (navigation), perceptual (binding), and action (control) cycles are coupled. A _sheaf_ perspective formalizes binding (local-to-global), while a _cosheaf_ perspective formalizes planning (global-to-local). 

**Definition 3** (High-order Invariance) **.** _Let {γi}_<sup>_m_</sup> _i_ =1<sup>_be cycles arising from perceptual, motor, or cognitive subsystems,_</sup> _each with homology class_ [ _γi_ ] _∈ Hki_ ( _Z_ ) _. A_ high-order invariant _is a class_ [Γ] _∈ HK_ ( _Z_ ) _, with K ≥_ max _i ki, such that: 1) Each_ [ _γi_ ] _is preserved under local order permutations (order invariance), and 2) Their joint closure_ Γ = _∪iγi survives under interleaving or recombination, i.e. ∂_<sup>2</sup> Γ = 0 _._ 

Definition 3 characterizes high-order invariance as the persistence of joint cycles across modalities and interleavings. While this algebraic formulation captures the essence of closure in abstract terms, it leaves open the question of how such invariants are realized in concrete cognitive systems. In practice, perception and action operate at different granularities: local perceptual glimpses must be assembled into coherent wholes, while global motor intentions must be decomposed into fine-grained actions [5]. To connect the abstract definition with these dual processes, we turn to the language of sheaf and co-sheaf theory [25], which formalizes precisely the local-to-global and global-to-local mappings required for binding and planning. 

## **5.1 High-order Invariant: Sheaf/Co-sheaf Views of Binding and Planning** 

The motivation for adopting sheaf and co-sheaf perspectives arises from the need to formalize how local fragments of perception and global structures of action are integrated into coherent cycles. In the sheaf view, local feature assignments (edges, colors, glimpses) must be consistently “glued” together to yield a global percept, capturing the essence of the binding problem [83]. In the co-sheaf view, global intentions or plans (e.g. motor goals, task-level strategies) must be decomposed into locally executable primitives, capturing the essence of planning [81]. These dual perspectives resonate directly with the dot–cycle dichotomy: trivial fragments that collapse to points ( _H_ 0) represent local data without global consistency, while nontrivial cycles ( _H_ 1 and higher) encode the persistence of closed, order-invariant structures that survive integration. Therefore, the sheaf formalism provides a mathematical account of binding from local-to-global, while co-sheaves capture the reverse process of global-to-local decomposition, as shown in Fig. 7. Together, they extend the topological view of memory and action, grounding both perception and planning in the algebraic principle of topological closure ( _∂_<sup>2</sup> = 0) [40]. We start with the following lemma on binding as sheaf gluing. 

**Lemma 8** (Binding as Sheaf Gluing) **.** _Let X be a latent context space with an open cover {Ui}i∈I . A_ sheaf _F on X assigns to each Ui a set of local contents F_ ( _Ui_ ) _and to each inclusion Ui ⊆ Uj a restriction map ρij_ : _F_ ( _Uj_ ) _→F_ ( _Ui_ ) _. Suppose local sections si ∈F_ ( _Ui_ ) _agree on all overlaps: ρij_ ( _sj_ ) = _ρji_ ( _si_ ) _, ∀i, j ∈ I. By the sheaf gluing axiom, there exists a unique global section s ∈F_ (<sup>�</sup> _i_<sup>_Ui_)</sup><sup>_restricting to each si.1) This formalizes_binding</sup><sup>_:distributed local_</sup> _features (contents) can be unified into a coherent global percept if and only if they agree on overlaps (contexts). 2) Obstructions to global sections correspond to homology classes in H_<sup>_k_</sup> ( _X_ ; _F_ ) _, capturing unstable bindings._ 

Lemma 8 shows how perception can be formalized as a sheaf-gluing problem: local fragments of information become meaningful only when they agree on overlaps, yielding a unique global section that unifies distributed features into a coherent percept. Note that cognition does not end with perception; the system must also project global intentions back into concrete actions. This requires the dual construction: whereas sheaves move from local-to-global by enforcing consistency, cosheaves move from global-to-local by extending higher-level structures into executable primitives [25]. 

21 

_arXiv_ Template 

A PREPRINT 

In this sense, perception and planning are categorical duals: binding corresponds to the existence of global sections, while planning corresponds to the existence of global colimits. The following proposition makes this duality explicit, showing how cosheaf theory provides a natural formalism for planning as the decomposition of global goals into consistent local actions. 

**Proposition 7** (Planning as Cosheaf Colimit) **.** _Let X be a latent action manifold with an open cover {Ui}i∈I . A_ cosheaf _G on X assigns to each Ui a set of local motor policies G_ ( _Ui_ ) _and to each inclusion Ui ⊆ Uj an extension map ιij_ : _G_ ( _Ui_ ) _→G_ ( _Uj_ ) _. The global planning space is then the colimit_ lim _−→i∈I_<sup>_G_(</sup><sup>_Ui_)</sup><sup>_, which coherently extends local_</sup> _primitives into larger-scale action plans. 1) This formalizes_ planning _: local moves or policies can be extended into a consistent global trajectory if their overlaps are compatible under ιij. 2) Obstructions to global extension correspond to cosheaf homology classes Hk_ ( _X_ ; _G_ ) _, capturing deadlocks or infeasible plans._ 

Proposition 7 highlights the dual role of cosheaves in decomposing global action plans into locally executable primitives, complementing the sheaf-based account of perceptual binding. But perception and action do not operate in isolation: their integration is what closes the cycle of cognition. Sheaves capture how local perceptual fragments (Φ) glue into coherent global representations, while cosheaves describe how global motor intentions (Ψ) unfold into coordinated local policies. The crucial step is their alignment: local perceptual sections and local motor co-sections must not only be internally consistent, but also mutually compatible. When this condition is satisfied, the pairing of sheaf and cosheaf data produces closed cycles in the nerve of the context cover, ensuring invariant information flow across modalities [70]. The following corollary formalizes this synthesis, showing how a paired sheaf–cosheaf system naturally instantiates the perception–action cycle as a topological invariant. 

**Corollary 6** (Perception-Action as a Paired Sheaf-Cosheaf System) **.** _Let X be a latent context space with an open cover U_ = _{Ui}i∈I . Let F be a sheaf of_ contents _on X and G a cosheaf of_ policies _(motor primitives/plans) on X . Assume a natural pairing on each open set ⟨·, ·⟩U_ : _F_ ( _U_ ) _× G_ ( _U_ ) _→_ R _that is_ natural with respect to restriction/extension _: for U ⊆ V , ⟨ρUV_ ( _sV_ ) _, gU ⟩U_ = _⟨sV , ιUV_ ( _gU_ ) _⟩V , sV ∈F_ ( _V_ ) _, gU ∈G_ ( _U_ ) _. Suppose (i) local sections {si ∈F_ ( _Ui_ ) _} satisfy Cech compatibility on all overlaps (Lemma 8), and (ii) local co-sections_<sup>_ˇ_</sup> _{gi ∈G_ ( _Ui_ ) _} are mutually extendable along overlaps (Proposition 7). If the pairing is nondegenerate on all pairwise overlaps Uij_ = _Ui ∩ Uj, then: 1) (_ Global Perception-Action alignment _) There exists a unique global section s ∈F_ (<sup>�</sup> _i_<sup>_Ui_)</sup><sup>_and a canonical colimit_</sup> _element_ [ _g_ ] _∈ −→_ lim _i_<sup>_G_(</sup><sup>_Ui_)</sup><sup>_such that all pairing squares commute:⟨s|Ui,gi⟩Uiis consistent across overlaps.2) (_cycle</sup> formation in the nerve _) Define the Cech_<sup>_ˇ_</sup> 1 _-cochain on the nerve N_ ( _U_ ) _by ωij_ := _⟨si, gj⟩Uij −⟨sj, gi⟩Uij . Naturality implies δω_ = 0 _, hence ω determines a closed_ 1 _-cycle_ [ _γ_ ] _∈ H_ 1� _N_ ( _U_ ); R� _that is independent of the order of refinement or interleaving of local perception/action updates. 3) (_ Invariant information flow _) The class_ [ _γ_ ] _is persistent under small perturbations of restrictions ρ and extensions ι (by δ_<sup>2</sup> = 0 _/ ∂_<sup>2</sup> = 0 _in the Cech chain complex)._<sup>_ˇ_</sup> 

_Proof sketch._ (1) Existence/uniqueness of _s_ follows from sheaf gluing; existence of [ _g_ ] from the cosheaf colimit. Naturality of the pairing yields commuting squares on overlaps. (2) The definition of _ω_ and the commuting squares imply its Cech coboundary vanishes,<sup>ˇ</sup> so it represents a closed 1-cycle on the nerve; order-invariance follows from abelianization at the cohomological level. (3) Stability follows from the functoriality of Cech (co)homology under<sup>ˇ</sup> small perturbations of the cover and maps, hence persistence of [ _γ_ ] as the Perception-Action invariant. 

**Example 5** (Eye-Hand Coordination as a Sheaf-Cosheaf System) **.** _Consider a grasping task in which visual perception (sheaf F) and hand movements (cosheaf G) must align on a common latent workspace X (the scene of objects). Let the cover U_ = _{Ui} correspond to overlapping gaze regions, each Ui containing a partial view of the object. 1)_ Sheaf of contents ( _F_ ). _Each Ui encodes a local percept si ∈F_ ( _Ui_ ) _(e.g. an edge, surface, or partial contour). Restriction maps ρij enforce that on overlaps Ui ∩ Uj, these local percepts agree on shared features (e.g. the same edge corner is seen from two saccades). 2)_ Cosheaf of policies ( _G_ ). _Each Ui also admits local motor policies gi ∈G_ ( _Ui_ ) _(e.g. a partial hand posture consistent with grasping the visible portion). Extension maps ιij enforce that local postures can be extended when more of the object is revealed. 3)_ Pairing. _On overlaps Uij, the natural pairing ⟨si, gj⟩Uij evaluates whether the percept of a feature supports the corresponding local motor posture (e.g. the contour seen in si matches the finger orientation in gj). By Corollary 6: 1) (_ Global Perception-Action alignment _) If all local percepts {si} agree on overlaps and all local postures {gi} extend consistently, then there exists a unique global percept s (a complete object representation) and a global motor plan_ [ _g_ ] _(a consistent grasp). 2) (_ cycle formation _) The consistency of pairings across overlaps defines a closed_ 1 _-cycle in the Cech nerve_<sup>_ˇ_</sup> _N_ ( _U_ ) _: as gaze and hand sequentially cover overlapping regions, the cycle guarantees order invariance of the perception-action alignment. 3) (_ Invariant information flow _) Small variations in saccade order or finger sequencing do not alter the global alignment, since the homology class_ [ _γ_ ] _∈ H_ 1( _N_ ( _U_ )) _persists under such perturbations._ Summary. _Eye-hand coordination illustrates how the sheaf (perceptual contents) and cosheaf (motor policies) glue together only upon cycle closure, ensuring that grasp succeeds invariantly of the order in which local views and micro-actions are integrated._ 

22 

_arXiv_ Template 

A PREPRINT 

**Remark:** The paired sheaf-cosheaf structure instantiates a perception-action cycle as an _invariant carrier_ of information: context (sheaf restrictions) and content (cosheaf extensions) align dynamically only upon cycle closure, after which the invariant can be amortized as a reusable template. In this sense, the perception-action cycle is not merely a mechanism for online coordination but a _structural principle_ of cognition: closure transforms transient interactions into stable carriers of meaning, while amortization ensures that these invariants can be recalled, recombined, and redeployed across contexts. 

## **5.2 Consciousness as High-order Invariance of Cognition** 

The preceding development established cycles as the structural carriers of order-invariant memory. We now extend this perspective to consciousness, understood as the highest-order invariance that cognition can sustain. Just as memory arises when transient fragments are promoted into persistent loops, consciousness emerges when perception and action themselves close into global invariants that survive across contexts [54]. Sheaf-cosheaf duality provides the natural language for this extension. 

**Principle 4** (Sheaf-Cosheaf Closure and Consciousness) **.** _Let F be a sheaf encoding perceptual restrictions (integration of local data) and G a cosheaf encoding content extensions (differentiation into global actions). Conscious awareness corresponds to invariants_ [ _γ_ ] _that lie in the intersection of their global sections:_ [ _γ_ ] _∈ H_<sup>0</sup> ( _F_ ) _∩ H_ 0( _G_ ) _, so that perception and action align consistently under cycle closure (∂_<sup>2</sup> = 0 _). Thus, consciousness emerges as the global fixed-point where sheaf-mediated integration and cosheaf-mediated differentiation converge into a stable loop, yielding a unified yet diverse field of experience._ 

While the sheaf-cosheaf framework captures the dual roles of perceptual integration and action-driven differentiation, it remains to show how these closures yield a principled notion of invariance. This is provided by topological homology and probabilistic exchangeability [28], two complementary formalizations of the same structural principle: consciousness arises when order-sensitive fragments are absorbed into order-invariant carriers of meaning. 

**Theorem 5** (Consciousness as Invariant Closure) **.** _Conscious experience arises when cognition promotes transient, orderdependent fragments into high-order invariants. This admits two dual formalizations: 1)_ **_Topological closure:_** _Given a chain complex_ ( _C•, ∂_ ) _of neural or cognitive events, closure ∂_<sup>2</sup> = 0 _ensures that boundaries vanish, and only nontrivial cycles_ [ _γ_ ] _∈ Hk_ ( _C•_ ) _persist. Conscious awareness corresponds to the survival of such global cycles across contexts. 2)_ **_Exchangeable inference:_** _Given a temporal sequence X_ 1: _T conditionally exchangeable under a generative model, De Finetti’s theorem implies the existence of a latent variable_ Φ<sup>_∗_</sup> _such that P_ ( _X_ 1: _T_ ) = �� _Tt_ =1<sup>_P_(</sup><sup>_Xt|_Φ</sup><sup>_∗_)</sup><sup>_dP_(Φ</sup><sup>_∗_)</sup><sup>_._</sup> _Conscious awareness corresponds to inference over_ Φ<sup>_∗_</sup> _, rendering observations invariant to ordering once conditioned. Both perspectives identify consciousness as the_ emergence of high-order invariance _: topological closure guarantees cycle persistence, while probabilistic exchangeability guarantees order-invariant inference. Emotion supplies the prior P_ (Φ<sup>_∗_</sup> ) _, and cognition implements recursive closure via posterior updating P_ (Φ<sup>_∗_</sup> _|X_ 1: _t_ ) _._ 

The invariant-closure theorem clarifies the structural form of conscious experience, but consciousness also has a distinctive phenomenology: it is simultaneously unified and differentiated [6]. Closure reconciles this apparent opposition. When boundaries vanish, all events participating in a cycle become globally bound, yielding integration. Yet the space of homology classes allows multiple distinct cycles to coexist, yielding differentiation. Thus, the same algebraic principle accounts for both unity and richness. 

**Proposition 8** (Closure Supports Integrated and Differentiated Consciousness) **.** _Let_ ( _C•, ∂_ ) _be a chain complex of cognitive events with ∂_<sup>2</sup> = 0 _. Conscious awareness corresponds to nontrivial cycles_ [ _γ_ ] _∈ Hk_ ( _C•_ ) _that persist across time and context. Then: 1)_ **_Integration:_** _All events that participate in a cycle are globally bound through closure, since ∂_<sup>2</sup> = 0 _guarantees that local inconsistencies cancel. This yields a unified invariant that integrates fragments into one coherent structure. 2)_ **_Differentiation:_** _Distinct cycles_ [ _γ_ 1] _,_ [ _γ_ 2] _, · · · ∈ Hk_ ( _C•_ ) _provide a multiplicity of invariants, allowing diverse and context-specific contents to coexist. Consciousness is thus differentiated by the repertoire of independent cycles. In this way, topological closure reconciles integration and differentiation: both emerge naturally when boundaries vanish and cycles persist as homological invariants._ 

Finally, these structural insights connect directly to contemporary theories of consciousness. Integrated Information Theory (IIT) [82] posits that consciousness requires both integration and differentiation, quantified by Φ. Topological closure provides a natural reformulation of these axioms: Φ can be viewed as a persistence index of homological invariants, measuring the robustness and richness of the cycles that survive across scales. In this way, the homological account situates IIT’s principles within the broader framework of topological invariance. 

**Proposition 9** (Topological Closure and Integrated Information) **.** _In Integrated Information Theory (IIT), consciousness requires both integration and differentiation, quantified by_ Φ _. From the topological closure perspective: 1)_ **_Integration:_** _Closure ∂_<sup>2</sup> = 0 _ensures that all local inconsistencies vanish, binding events into a global invariant cycle. This captures_ 

23 

_arXiv_ Template 

A PREPRINT 



<!-- Start of picture text -->
Low  Φ : fragmented & short-lived High  Φ : integrated & differentiated<br>Few/weak closures Strong global closure<br>Low integration; many fleeting fragments Few long bars = integration; multiple long bars = differentiation<br>transient fragment (unconsolidated) persistent cycle (integrated)<br><!-- End of picture text -->

Figure 8: **Persistent homology view of integrated information** Φ **.** Topological closure ( _∂_<sup>2</sup> = 0) yields bars in a persistence barcode. _Integration_ corresponds to the presence of long, system-spanning bars (global cycles); _differentiation_ corresponds to multiple independent long bars (distinct invariants). Low Φ: many short, fragile bars (weak closure). High Φ: few long, robust bars with diversity (strong closure + rich repertoire). 

_the indivisibility of conscious experience. 2)_ **_Differentiation:_** _Distinct nontrivial homology classes in Hk_ ( _C•_ ) _provide a repertoire of independent invariants, corresponding to the diversity of conscious contents. 3)_ **_Quantification:_** _The integrated information measure_ Φ _can be reinterpreted as a persistence index of homological invariants across scales, so that high_ Φ _corresponds to systems with globally integrated yet richly differentiated cycles. Hence IIT’s axioms of integration and differentiation align naturally with the homological invariance guaranteed by topological closure._ 

# **6 Implications for Cognitive Computation and AGI** 

The framework developed above carries several implications for the design of artificial general intelligence (AGI) [11] and the broader theory of cognitive computation [48]. At its core is the _dot-cycle dichotomy_ : trivial cycles (collapsing to dots, _H_ 0) represent transient scaffolds, while nontrivial cycles ( _H_ 1 and higher) embody persistent invariants. This distinction offers a blueprint for constructing _non-Turing memory machines_ whose organizing principle is topological closure rather than sequential symbol manipulation. 

**From Turing memory to topological memory.** Classical Turing computation treats memory as an unstructured tape of bits, with read/write operations that scale poorly with dimensionality and context [74]. In contrast, the dot–cycle dichotomy suggests that memory should be organized as a hierarchy of homology classes: transient dots scaffold exploration, while closed cycles stabilize and generalize invariants. Such topological memory machines naturally support _order invariance_ , _context–content alignment_ , and _amortized reuse_ , properties absent in classical tape-based models. _Order invariance_ follows because once a trajectory closes, its class [ _γ_ ] _∈ H_ 1 depends only on the multiset of contributing moves (and net orientations), not on their sequence; thus recognition and control rely on relational structure rather than literal order. _Context–content alignment_ arises from sheaf–cosheaf closure: perceptual restrictions (sheaf) and action extensions (cosheaf) must agree on overlaps; boundary terms cancel ( _∂_<sup>2</sup> = 0), so only globally consistent loops persist as memory-bearing states. _Amortized reuse_ comes from representing skills and concepts as stable cycles that can be replayed, composed, and parameterized without re-solving the underlying search; the invariant template (homology class) is retrieved and only its bounding cobordisms are adapted to the new task. Together, these properties turn memory from a brittle, order-sensitive tape into a compositional library of closed, reusable invariants that support robust generalization and efficient planning. 

**Generalization by structural invariants.** Deep learning generalizes statistically by interpolation across training data, but it often fails under distributional shift. In contrast, homological memory generalizes structurally: cycles collapse irrelevant order-dependent noise and preserve only topologically invariant relations. This means that the same homology class can support recognition or action across novel contexts, providing a principled route toward robust generalization in AGI. A key limitation of Turing-style and deep learning systems is the high energy cost of repeated inference [80]. Memory-amortized inference (MAI) leverages cycle closure: once a cycle is formed, its invariant class can be reused without recomputing from scratch [51]. This structural reuse drastically reduces information-theoretic 

24 

_arXiv_ Template 

A PREPRINT 

redundancy, yielding a path toward _energy-efficient cognition_ . From a physics perspective, closure enforces _∂_<sup>2</sup> = 0, guaranteeing that energy is not wasted on propagating boundaries of boundaries. These insights motivate a shift from _symbolic computation_ (Turing machines) and _statistical computation_ (deep neural nets) toward _structural computation_ [42]: memory and inference are realized through cycles stabilized by algebraic invariants. In this view, cognition is not tape manipulation but _cycle navigation_ [15], with persistence of nontrivial cycles serving as the substrate for reasoning, planning, and abstraction. This cycle-based architecture opens a path toward non-Turing models of AGI that are both more biologically plausible and more computationally efficient. 

**Outlook.** The dot-cycle dichotomy thus suggests a research program: build cognitive machines whose memory is structured not as a flat sequence of bits, but as a hierarchy of persistent cycles. Such machines promise three intertwined advantages: (i) energy efficiency through amortization, (ii) robust generalization through topological invariance, and (iii) scalability through hierarchical cycle composition. In this way, the algebraic principle _∂_<sup>2</sup> = 0 may serve as the foundation for the next paradigm of cognitive computation. While cycle-based computation offers a principled path toward robust and efficient cognitive machines, one must also acknowledge its intrinsic limits. If cognition itself generates mathematics as an abstraction of closure operations, then any formal attempt to capture cognition risks falling prey to the same self-referential barriers identified by Cantor [19] and Turing [44]. This motivates the following principle. 

**Corollary 7** (Diagonal Non-Closure of Cognitive Formalization) **.** _Let cognition generate mathematics as the abstraction of its own closure operations. Any attempt to capture cognition exhaustively within mathematics encounters a diagonalization barrier analogous to Cantor’s and Turing’s arguments: the generative system cannot be fully enclosed by the formal system it spawned. Therefore, cognition admits mathematical description but not final reduction, since each closure produces higher-order invariants beyond the scope of the current formalism._ 

Taken together, these insights suggest a reframing of the AGI project. Rather than seeking to exhaustively formalize cognition within a fixed computational paradigm, we should aim to engineer systems whose very mode of operation is _structural closure_ : pruning inconsistencies, stabilizing cycles, and continually generating higher-order invariants. Such machines would not be bound by static rules or brittle statistical interpolation, but would instead embody cognition’s own grammar of self-organizing invariance. In this sense, the pursuit of AGI is less the construction of a universal Turing machine, and more the cultivation of a universal cycle navigator, an architecture that grows by closure, adapts by amortization, and transcends its own formalisms by diagonal extension [26]. 

# **References** 

- [1] Philip W Anderson. More is different: Broken symmetry and the nature of the hierarchical structure of science. _Science_ , 177(4047):393–396, 1972. 

- [2] Anton Ayzenberg, Thomas Gebhart, German Magai, and Grigory Solomadin. Sheaf theory: from deep geometry to deep learning. _arXiv preprint arXiv:2502.15476_ , 2025. 

- [3] Alan D Baddeley. _Human memory: Theory and practice_ . psychology press, 1997. 

- [4] Dana H Ballard. Generalizing the hough transform to detect arbitrary shapes. _Pattern recognition_ , 13(2):111–122, 1981. 

- [5] Manuel Baltieri and Christopher L Buckley. Nonmodular architectures of cognitive systems based on active inference. In _2019 International Joint Conference on Neural Networks (IJCNN)_ , pages 1–8. IEEE, 2019. 

- [6] Tim Bayne. On the axiomatic foundations of the integrated information theory of consciousness. _Neuroscience of consciousness_ , 2018(1):niy007, 2018. 

- [7] Aron Beekman, Louk Rademaker, and Jasper Van Wezel. An introduction to spontaneous symmetry breaking. _SciPost Physics Lecture Notes_ , page 011, 2019. 

- [8] M.Ã. Belluscio, K. Mizuseki, R. Schmidt, R. Kempter, and G. Buzsáki. Cross-frequency phase–phase coupling between theta and gamma oscillations in the hippocampus. _Journal of Neuroscience_ , 32(2):423–435, 2012. 

- [9] Max Bennett. _A brief history of intelligence: evolution, AI, and the five breakthroughs that made our brains_ . HarperCollins, 2023. 

- [10] Guo-qiang Bi and Mu-ming Poo. Synaptic modifications in cultured hippocampal neurons: dependence on spike timing, synaptic strength, and postsynaptic cell type. _Journal of Neuroscience_ , 18(24):10464–10472, 1998. 

- [11] Sébastien Bubeck, Varun Chandrasekaran, Ronen Eldan, Johannes Gehrke, Eric Horvitz, Ece Kamar, Peter Lee, Yin Tat Lee, Yuanzhi Li, Scott Lundberg, et al. Sparks of artificial general intelligence: Early experiments with gpt-4. _arXiv preprint arXiv:2303.12712_ , 2023. 

25 

_arXiv_ Template 

A PREPRINT 

- [12] György Buzsáki. The hippocampo-neocortical dialogue. _Cerebral cortex_ , 6(2):81–92, 1996. 

- [13] György Buzsáki. _Rhythms of the Brain_ . Oxford university press, 2006. 

- [14] György Buzsáki and Andreas Draguhn. Neuronal oscillations in cortical networks. _Science_ , 304(5679):1926–1929, 2004. 

- [15] György Buzsáki and Edvard I Moser. Memory, navigation and theta rhythm in the hippocampal-entorhinal system. _Nature neuroscience_ , 16(2):130–138, 2013. 

- [16] György Buzsáki and Xiao-Jing Wang. Mechanisms of gamma oscillations. _Annual Review of Neuroscience_ , 35:203–225, 2012. 

- [17] Ryan T. Canolty, Edward Edwards, Sarang S. Dalal, Alireza Soltani, Srikantan S. Nagarajan, Heidi E. Kirsch, Mitchel S. Berger, Nicholas M. Barbaro, and Robert T. Knight. High gamma power is phase-locked to theta oscillations in human neocortex. _Proceedings of the National Academy of Sciences_ , 103(19):9674–9679, 2006. 

- [18] Ryan T. Canolty and Robert T. Knight. The functional role of cross-frequency coupling. _Trends in Cognitive Sciences_ , 14(11):506–515, 2010. 

- [19] Georg Cantor. Über eine elementare frage der mannigfaltigkeitslehre. _Jahresbericht der Deutschen MathematikerVereinigung_ , 1:75–78, 1891. Original paper where Cantor introduces the diagonal argument, showing the uncountability of the real numbers. 

- [20] Natalia Caporale and Yang Dan. Spike timing–dependent plasticity: a hebbian learning rule. _Annual Review of Neuroscience_ , 31:25–46, 2008. 

- [21] Natalia Caporale and Yang Dan. Spike timing–dependent plasticity: a hebbian learning rule. _Annu. Rev. Neurosci._ , 31(1):25–46, 2008. 

- [22] Zhe Sage Chen and Matthew A Wilson. How our understanding of memory replay evolves. _Journal of Neurophysiology_ , 129(3):552–580, 2023. 

- [23] Isaac P Cornfeld, Sergei Vasilevich Fomin, and Yakov Grigor’evˇıc Sinai. _Ergodic theory_ , volume 245. Springer Science & Business Media, 2012. 

- [24] Thomas M Cover. _Elements of information theory_ . John Wiley & Sons, 1999. 

- [25] Justin Michael Curry. _Sheaves, cosheaves and applications_ . University of Pennsylvania, 2014. 

- [26] Joseph W. Dauben. _Georg Cantor: His Mathematics and Philosophy of the Infinite_ . Princeton University Press, 1979. Classic biography and analysis of Cantor’s work, including detailed discussion of the diagonal argument. 

- [27] S Davatolhagh, A Sheykhi, and MH Zarei. ‘it from bit’: How does information shape the structures in the universe? In _Proceedings A_ , volume 480, page 20240024. The Royal Society, 2024. 

- [28] Bruno de Finetti. La prévision: ses lois logiques, ses sources subjectives. _Annales de l’Institut Henri Poincaré_ , 7(1):1–68, 1937. 

- [29] Vincent Di Lollo. The feature-binding problem is an ill-posed problem. _Trends in cognitive sciences_ , 16(6):317– 321, 2012. 

- [30] Kamran Diba and György Buzsáki. Forward and reverse hippocampal place-cell sequences during ripples. _Nature Neuroscience_ , 10(10):1241–1242, 2007. 

- [31] Herbert Edelsbrunner, John Harer, et al. Persistent homology-a survey. _Contemporary mathematics_ , 453(26):257– 282, 2008. 

- [32] R. Douglas Fields. A new mechanism of nervous system plasticity: activity-dependent myelination. _Nature Reviews Neuroscience_ , 16(12):756–767, 2015. 

- [33] David J. Foster and Matthew A. Wilson. Reverse replay of behavioural sequences in hippocampal place cells during the awake state. _Nature_ , 440:680–683, 2006. 

- [34] Pascal Fries. Rhythms for cognition: communication through coherence. _Neuron_ , 88(1):220–235, 2015. 

- [35] Patrick M Fuller, Joshua J Gooley, and Clifford B Saper. Neurobiology of the sleep-wake cycle: sleep architecture, circadian regulation, and regulatory feedback. _Journal of biological rhythms_ , 21(6):482–493, 2006. 

- [36] Joaquin M. Fuster. Upper processing stages of the perception–action cycle. _Trends in Cognitive Sciences_ , 8(4):143–145, 2004. 

- [37] Wulfram Gerstner, Werner M Kistler, Richard Naud, and Liam Paninski. _Neuronal dynamics: From single neurons to networks and models of cognition_ . Cambridge University Press, 2014. 

26 

_arXiv_ Template 

A PREPRINT 

- [38] Alexandre Grothendieck. Sur quelques points d’algèbre homologique. _Tohoku Mathematical Journal, Second Series_ , 9(2):119–183, 1957. 

- [39] Torkel Hafting, Marianne Fyhn, Sturla Molden, May-Britt Moser, and Edvard I Moser. Microstructure of a spatial map in the entorhinal cortex. _Nature_ , 436(7052):801–806, 2005. 

- [40] Allen Hatcher. _Algebraic topology_ . Cambridge University Press, 2002. 

- [41] Eugene M. Izhikevich. Polychronization: computation with spikes. _Neural Computation_ , 18(2):245–282, 2006. 

- [42] Eugene M Izhikevich. Polychronization: computation with spikes. _Neural computation_ , 18(2):245–282, 2006. 

- [43] Mikail Khona and Ila R Fiete. Attractor and integrator networks in the brain. _Nature Reviews Neuroscience_ , 23(12):744–766, 2022. 

- [44] Stephen C. Kleene. _Introduction to Metamathematics_ . Van Nostrand, 1952. Standard reference in mathematical logic that presents Cantor’s diagonal argument in the context of set theory and recursion theory. 

- [45] M.L. Kolomiets and A.<sup>˜</sup> L. Shilnikov.<sup>˜</sup> Poincaré return maps in neural dynamics: Three examples. In _Computational Methods for Understanding Spike Patterns_ , pages 45–57. Springer, 2020. 

- [46] Peter König, Andreas K Engel, and Wolf Singer. Integrator or coincidence detector? the role of the cortical neuron revisited. _Trends in neurosciences_ , 19(4):130–137, 1996. 

- [47] Peter König, Andreas K. Engel, and Wolf Singer. Integrator or coincidence detector? the role of the cortical neuron revisited. _Trends in Neurosciences_ , 19(4):130–137, 1996. 

- [48] Nikolaus Kriegeskorte and Pamela K Douglas. Cognitive computational neuroscience. _Nature neuroscience_ , 21(9):1148–1160, 2018. 

- [49] Michel Ledoux. _The concentration of measure phenomenon_ . Number 89. American Mathematical Soc., 2001. 

- [50] Jing Shuang Li, Anish A Sarma, Terrence J Sejnowski, and John C Doyle. Internal feedback in the cortical perception–action loop enables fast and accurate behavior. _Proceedings of the National Academy of Sciences_ , 120(39):e2300445120, 2023. 

- [51] Xin Li. Beyond turing: Memory-amortized inference as a foundation for cognitive computation. _ArXiv_ , 2025. 2508.14143. 

- [52] Xin Li. Information must flow: Recursive bootstrapping for information bottleneck in optimal transport. _arXiv preprint arXiv:2507.10443_ , 2025. 

- [53] Xin Li. Inverted inference and recursive bootstrapping: A primal-dual theory of structured cognition. _ArXiv_ , 2025. 2404.01183. 

- [54] Xin Li. Memory as structured trajectories: Persistent homology and contextual sheaves. _arXiv preprint arXiv:2508.11646_ , 2025. 

- [55] Xin Li. On broken symmetry in cognition. _ArXiv_ , 2025. 2303.06047. 

- [56] Xin Li. On content-context uncertainty principle. _Neural Information Processing Symposium_ , 2025. under review. 

- [57] Xin Li. On delta-homology analogy: Memory as structured trajectories. _ArXiv_ , 2025. 2303.04203. 

- [58] John Lisman and Ole Jensen. The theta–gamma neural code. _Neuron_ , 77(6):1002–1016, 2013. 

- [59] Pierre Maquet, Jean-Marie Péters, Joël Aerts, Guy Delfiore, Christian Degueldre, André Luxen, and Georges Franck. Functional neuroanatomy of human rapid-eye-movement sleep and dreaming. _Nature_ , 383(6596):163–166, 1996. 

- [60] Henry Markram, Joachim Lübke, Michael Frotscher, and Bert Sakmann. Regulation of synaptic efficacy by coincidence of postsynaptic aps and epsps. _Science_ , 275(5297):213–215, 1997. 

- [61] Matthew S Matell and Warren H Meck. Cortico-striatal circuits and interval timing: coincidence detection of oscillatory processes. _Cognitive brain research_ , 21(2):139–170, 2004. 

- [62] BL McNaughton, LL Chen, and EJ Markus. “dead reckoning,” landmark learning, and the sense of direction: a neurophysiological and computational hypothesis. _Journal of cognitive neuroscience_ , 3(2):190–202, 1991. 

- [63] Bruce L McNaughton, Francesco P Battaglia, Ole Jensen, Edvard I Moser, and May-Britt Moser. Path integration and the neural basis of the’cognitive map’. _Nature Reviews Neuroscience_ , 7(8):663–678, 2006. 

- [64] Marcelo A. Montemurro, Malte J. Rasch, Yusuke Murayama, Nikos K. Logothetis, and Stefano Panzeri. Phase-offiring coding of natural visual stimuli in primary visual cortex. _Current Biology_ , 18(5):375–380, 2008. 

- [65] Robert U Muller, Matt Stead, and Janos Pach. The hippocampus as a cognitive graph. _The Journal of general physiology_ , 107(6):663–694, 1996. 

27 

_arXiv_ Template 

A PREPRINT 

- [66] John O’keefe and Lynn Nadel. _The hippocampus as a cognitive map_ . Oxford university press, 1978. 

- [67] John O’Keefe and Michael L. Recce. Phase relationship between hippocampal place units and the EEG theta rhythm. _Hippocampus_ , 3(3):317–330, 1993. 

- [68] Sinisa Pajevic, Peter J. Basser, and R. Douglas Fields. Role of myelin plasticity in oscillations and synchrony of neuronal activity. _Neuroscience_ , 276:135–147, 2014. 

- [69] Tomaso Poggio and Emilio Bizzi. Generalization in vision and motor control. _Nature_ , 431(7010):768–774, 2004. 

- [70] Michael Robinson. Sheaves are the canonical data structure for sensor integration. _Information Fusion_ , 36:208– 224, 2017. 

- [71] Eleonora Russo, Nadine Becker, Aleks PF Domanski, Timothy Howe, Kipp Freud, Daniel Durstewitz, and Matthew W Jones. Integration of rate and phase codes by hippocampal cell-assemblies supports flexible encoding of spatiotemporal context. _Nature Communications_ , 15(1):8880, 2024. 

- [72] Alessandro Santuz, Antonis Ekizos, Yoko Kunimasa, Kota Kijima, Masaki Ishikawa, and Adamantios Arampatzis. Lower complexity of motor primitives ensures robust control of high-speed human locomotion. _Heliyon_ , 6(10), 2020. 

- [73] Lior Shmuelof, John W Krakauer, and Pietro Mazzoni. How is a motor skill learned? change and invariance at the levels of task success and trajectory control. _Journal of neurophysiology_ , 108(2):578–594, 2012. 

- [74] Michael Sipser. Introduction to the theory of computation. _ACM Sigact News_ , 27(1):27–29, 1996. 

- [75] Tamas Spisak and Karl Friston. Self-orthogonalizing attractor neural networks emerging from the free energy principle. _arXiv preprint arXiv:2505.22749_ , 2025. 

- [76] Larry R Squire, Barbara Knowlton, and Gail Musen. The structure and organization of memory. _Annual review of psychology_ , 44(1):453–495, 1993. 

- [77] Bernhard P Staresina. Coupled sleep rhythms for memory consolidation. _Trends in Cognitive Sciences_ , 28(4):339– 351, 2024. 

- [78] Greg J. Stuart and Bert Sakmann. Active propagation of somatic action potentials into neocortical pyramidal cell dendrites. _Nature_ , 367:69–72, 1994. 

- [79] Rod Swenson and Michael T Turvey. Thermodynamic reasons for perception–action cycles. _Ecological psychology_ , 3(4):317–348, 1991. 

- [80] Alexei V Tkachenko. Thermodynamic bound on energy and negentropy costs of inference in deep neural networks. _arXiv preprint arXiv:2503.09980_ , 2025. 

- [81] Emanuel Todorov and Michael I. Jordan. Optimal feedback control as a theory of motor coordination. _Nature Neuroscience_ , 5(11):1226–1235, 2002. 

- [82] Giulio Tononi, Melanie Boly, Marcello Massimini, and Christof Koch. Integrated information theory: from consciousness to its physical substrate. _Nature reviews neuroscience_ , 17(7):450–461, 2016. 

- [83] Anne Treisman and Garry Gelade. A feature-integration theory of attention. _Cognitive Psychology_ , 12(1):97–136, 1980. 

- [84] Alan Turing. On computable numbers, with an application to the entscheidungsproblem. _J. of Math_ , 58(345-363):5, 1936. 

- [85] Peter Walters. _An introduction to ergodic theory_ , volume 79. Springer Science & Business Media, 2000. 

- [86] John Archibald Wheeler. Information, physics, quantum: The search for links. _Feynman and computation_ , pages 309–336, 2018. 

28 

_arXiv_ Template 

A PREPRINT 

# **A Background on Homology** 

To formalize cycle invariance, we recall basic notions from algebraic topology. Let _X_ be a topological space. For each integer _k ≥_ 0, the _k-th homology group Hk_ ( _X_ ) is defined as 



<!-- Start of picture text -->
Hk ( X ) = Zk ( X ) /Bk ( X ) ,<br><!-- End of picture text -->

where 

- _Ck_ ( _X_ ) denotes the group of _k_ -chains, i.e. formal sums of oriented _k_ -simplices in _X_ , 

- _∂k_ : _Ck_ ( _X_ ) _→ Ck−_ 1( _X_ ) is the boundary operator, 

- _Zk_ ( _X_ ) = ker( _∂k_ ) is the group of _k_ -cycles (chains with zero boundary), 

- _Bk_ ( _X_ ) = im( _∂k_ +1) is the group of _k_ -boundaries (boundaries of ( _k_ + 1)-chains). 

Thus, elements of _Hk_ ( _X_ ) are equivalence classes of _k_ -cycles modulo boundaries: 



<!-- Start of picture text -->
[ γ ]  ∈ Hk ( X ) ⇐⇒ ∂γ = 0 and γ ∼ γ  +  ∂σ.<br><!-- End of picture text -->

Intuitively, _Hk_ ( _X_ ) captures the _k_ -dimensional “holes” of the space _X_ . For _k_ = 1, _H_ 1( _X_ ) classifies cycles up to continuous deformation, distinguishing nontrivial cycles from those that can be contracted to a point. In our context, [ _γ_ ] _∈ H_ 1( _X_ ) encodes the persistence of a recurrent cycle in state space, which remains invariant to local re-orderings of trajectories. 

# **B Background on Filtration, Sheaves, and Cosheaves** 

To formalize the dual roles of context and content in cycle formation, we recall basic notions from algebraic topology and category theory. These provide the mathematical language for scaffolding (sheaves) and planning (cosheaves). 

## **B.1 Filtrations** 

A _filtration_ of a topological space _X_ is a nested sequence of subspaces 



<!-- Start of picture text -->
∅ =  X 0 ⊆ X 1 ⊆ X 2 ⊆· · · ⊆ X,<br><!-- End of picture text -->

often indexed by a parameter (e.g. time, scale, or threshold). Filtrations induce a corresponding sequence of homology groups 



<!-- Start of picture text -->
Hk ( X 0)  → Hk ( X 1)  → Hk ( X 2)  →· · · ,<br><!-- End of picture text -->

whose persistence identifies which cycles survive across scales. In cognition, filtrations represent the progressive accumulation of evidence: trivial cycles appear and disappear quickly, while nontrivial cycles that persist encode stable memory traces. 

## **B.2 Sheaves** 

Let _U_ = _{Ui}i∈I_ be an open cover of a topological space _X_ . A _sheaf F_ on _X_ assigns to each open set _U ⊆ X_ a set (or vector space) of local data _F_ ( _U_ ), together with restriction maps 



<!-- Start of picture text -->
ρUV :  F ( V  )  →F ( U ) , U ⊆ V,<br><!-- End of picture text -->

that satisfy two axioms: 

1. ( _Identity_ ) _ρUU_ = id for all _U_ , 

2. ( _Gluing_ ) If _{si ∈F_ ( _Ui_ ) _}_ agree on overlaps _Ui ∩ Uj_ , then there exists a unique global section _s ∈F_ (<sup>�</sup> _i_<sup>_Ui_)</sup> restricting to each _si_ . 

Intuitively, sheaves formalize the integration of local information into a coherent global whole. In perception, local features (edges, glimpses, or sensory fragments) correspond to sections _si_ , and binding succeeds iff they glue into a global percept. 

29 

_arXiv_ Template 

A PREPRINT 

## **B.3 Cosheaves** 

Dually, a _cosheaf G_ on _X_ assigns to each open set _U ⊆ X_ a set (or vector space) of local data _G_ ( _U_ ), together with extension maps 

_ιUV_ : _G_ ( _U_ ) _→G_ ( _V_ ) _, U ⊆ V,_ 

that satisfy: 

1. ( _Identity_ ) _ιUU_ = id for all _U_ , 

2. ( _Co-gluing_ ) Local elements _{gi ∈G_ ( _Ui_ ) _}_ can be consistently extended into a global element _g ∈_ lim _−→i_<sup>_G_(</sup><sup>_Ui_)</sup> if their extensions agree on overlaps. 

Cosheaves thus formalize the decomposition of global structure into locally executable primitives. In planning, a global goal corresponds to a colimit element [ _g_ ], assembled consistently from local motor policies _gi_ . 

**Intuition.** Sheaves (local-to-global) capture _binding in perception_ , while cosheaves (global-to-local) capture _extension in planning_ . Filtrations provide the temporal and hierarchical scaffolding in which both processes occur. Together, these concepts unify perceptual integration, motor planning, and multi-scale cycle formation within the same topological framework. 

# **C Hopf Bifurcation and the Emergence of Cycles** 

One of the most fundamental mechanisms by which cycles arise in dynamical systems is the _Hopf bifurcation_ . It provides a generic route through which a system with a symmetric equilibrium can spontaneously generate oscillations once symmetry is broken. This mechanism is particularly relevant for CCUP and MAI: the transition from neutral symmetry to recurrent cycles mirrors the context-content alignment process, where a stable cycle _γ_ emerges and is subsequently amortized as memory. 

## **C.1 Definition** 

Consider a smooth dynamical system _x_ ˙ = _f_ ( _x_ ; _µ_ ) _, x ∈_ R<sup>_n_</sup> _, µ ∈_ R, where _µ_ is a bifurcation parameter. Suppose the system has an equilibrium _x_<sup>_⋆_</sup> ( _µ_ ) for all _µ_ near 0. A Hopf bifurcation occurs at _µ_ = 0 if: 

1. The Jacobian _Df_ ( _x_<sup>_⋆_</sup> (0); 0) has a simple pair of purely imaginary eigenvalues _λ±_ (0) = _±iω_ 0, with _ω_ 0 _>_ 0, and no other eigenvalues on the imaginary axis. 

2. The real part of the eigenvalues crosses zero transversally as _µ_ varies: _dµd_<sup>Re</sup><sup>_λ±_(0)</sup><sup>_̸_= 0.</sup> 

Then, by the _Hopf bifurcation theorem_ , for sufficiently small _µ_ , the system admits a family of periodic orbits _γµ_ bifurcating from _x_<sup>_⋆_</sup> (0). In the _supercritical case_ , these orbits are stable limit cycles. 

## **C.2 Biological Interpretation** 

In neural systems, the equilibrium corresponds to a balanced but symmetry-constrained state—for instance, when excitatory and inhibitory inputs cancel at baseline. The critical eigenvalue pair represents a mode of oscillation (e.g., theta frequency) that is neutrally stable under symmetry. Perturbing the context variable Ψ breaks this symmetry, shifting the eigenvalues and giving rise to a self-sustained oscillation. The resulting limit cycle provides a natural scaffold for embedding content variables Φ, transforming transient dynamics into a recurrent, closed trajectory. 

## **C.3 Connection to CCUP and MAI** 

From the perspective of CCUP, the Hopf bifurcation implements the transition from high-entropy symmetry (all directions equivalent, maximal uncertainty) to low-entropy cycles (residual invariants that persist). The closed orbit _γµ_ realizes the homological identity _∂_<sup>2</sup> = 0, since trajectories that fail to close cancel out, while the recurrent cycle persists as an invariant. MAI then _amortizes_ this cycle: once formed, _γµ_ can be stored, recalled, and recombined, reducing the cost of future alignment between context (Ψ) and content (Φ). Thus, Hopf bifurcation provides the dynamical substrate for cycle formation, while homology ensures its persistence. 

30 

