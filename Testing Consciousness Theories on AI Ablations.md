# Can We Test Consciousness Theories on AI? Ablations, Markers, and Robustness 

Yin Jun Phua 

_Institute of Science Tokyo_ `phua@comp.isct.ac.jp` 

December 23, 2025 

##### **Abstract** 

The search for reliable indicators of consciousness has fragmented into competing theoretical camps (Global Workspace Theory (GWT), Integrated Information Theory (IIT), and Higher-Order Theories (HOT)), each proposing distinct neural signatures. We adopt a synthetic neuro-phenomenology approach: constructing artificial agents that embody these mechanisms to test their functional consequences through precise architectural ablations impossible in biological systems. Across three experiments, we report dissociations suggesting these theories describe complementary functional layers rather than competing accounts. In Experiment 1, a no-rewire Self-Model lesion abolishes metacognitive calibration while preserving first-order task performance, yielding a synthetic blindsight analogue consistent with HOT predictions. In Experiment 2, workspace capacity proves causally necessary for information access: a complete workspace lesion produces qualitative collapse in access-related markers, while partial reductions show graded degradation, consistent with GWT’s ignition framework. In Experiment 3, we uncover a broadcast-amplification effect: GWT-style broadcasting amplifies internal noise, creating extreme fragility. The B2 agent family is robust to the same latent perturbation; this robustness persists in a Self-Model-off / workspace-read control, cautioning against attributing the effect solely to _z_ self compression. We also report an explicit negative result: raw perturbational complexity (PCI-A) _decreases_ under the workspace bottleneck, cautioning against naive transfer of IIT-adjacent proxies to engineered agents. A simple composite of markers (GBI + ∆PCI + AUROC) predicts OOD fragility. These results suggest a hierarchical design principle: GWT provides broadcast _capacity_ , while HOT provides _quality control_ . We emphasize that our agents are not conscious; they are reference implementations for testing functional predictions of consciousness theories. 

## **1 Introduction** 

The science of consciousness faces a validation crisis. While theories like Global Workspace Theory (GWT) [Baars, 1988, Dehaene and Changeux, 2011], Integrated Information Theory (IIT) [Tononi, 2004, Oizumi et al., 2014], and Higher-Order Theories (HOT) [Rosenthal, 2005, Lau and Rosenthal, 2011] propose distinct neural signatures of awareness (ranging from non-linear “ignition” [Dehaene, 2014] and causal integration (Φ) [Oizumi et al., 2014] to metacognitive self-monitoring [Fleming et al., 2010]), testing them in biological systems is constrained by the inability to perform precise architectural ablations. We propose _synthetic neuro-phenomenology_ : building agents that explicitly embody these theoretical commitments to test their functional utility. 

This approach addresses a gap in both neuroscience and artificial intelligence. For neuroscience, synthetic agents offer a "perfect model organism" where every neuron, weight, and activation is observable and manipulable, allowing for causal tests that are ethically or technically impossible in biological brains. For AI, consciousness theories offer a potential roadmap for overcoming the brittleness of current systems [Bengio, 2017]. While deep learning has achieved broad success, modern models often lack the robustness, adaptability, and self-monitoring capabilities characteristic of biological intelligence. By implementing architectural priors derived from consciousness science (such as global broadcasting [Goyal et al., 2022] and self-modeling), we aim to determine whether these mechanisms confer the same functional advantages to artificial agents that they are hypothesized to provide to biological organisms. However, prior attempts to model consciousness in silico have often fallen short of systematic validation. Many implementations rely on loose metaphorical translations of neural theories, where a simple feedback 

1 

loop is labeled “recurrent processing” or a central variable is called a “global workspace” without establishing the functional necessity of these features. Furthermore, existing studies typically focus on single theories in isolation (building a “GWT agent” [Goyal et al., 2022] or a “HOT-inspired Self-Model agent” [Wilterson and Graziano, 2021]), ignoring the potential interactions and dependencies between these mechanisms. Few studies subject these architectures to “adversarial phenomenology”: actively trying to break the system via lesions, noise, and deceptive signaling to distinguish genuine architectural advantages from mere task-specific overfitting. 

In this work, we address these shortfalls by subjecting our agents to a battery of stress tests. We move beyond merely confirming theory predictions to stress-testing them in a controlled synthetic environment. To do this, we designed agents with reinforcement-learning-style architectures—trained here via supervised behavior cloning from an oracle (used only to generate training targets) to isolate architectural effects from optimization confounds—that incorporate specific architectural features proposed by consciousness theories. Specifically, we built agents with (1) a **global workspace** to broadcast information between modules (representing GWT), (2) a **Self-Model** to monitor internal states (representing HOT), and (3) **complexity probes** to measure information integration (inspired by IIT). Because these are software agents, we can perform manipulations that are impossible in biology: we apply **causal lesions** (selectively breaking parts of the “brain”), **noise titration** (injecting precise amounts of interference to test robustness), and **adversarial reward structures** (creating environments that incentivize the agent to “lie” to itself). Our findings reveal a functional hierarchy rather than competing theories: 

1. **Action Without Metacognition (Synthetic Blindsight):** Consistent with HOT predictions, we find that in this agent family, ablating the Self-Model selectively abolishes metacognitive calibration (“knowing that you know”) while leaving first-order task performance largely intact, yielding a synthetic analogue of blindsight where agents can _do_ without _knowing_ . 

2. **Bus-Off Discontinuity in Access Markers:** We observe an ignition-analogous discontinuity in this finite, discrete-capacity workspace: across the capacity settings we test, access markers remain similar across the tested non-zero capacities but collapse when the workspace is fully lesioned (bus-off)<sup>1</sup> . Reducing workspace capacity does not gradually dim access within the tested levels; instead, a complete workspace lesion produces a qualitative collapse in access-related markers. 

3. **Broadcast-Amplification vs. Noise-Attenuation:** Contrary to the intuition that broadcasting creates robustness [Baars, 1988, Bengio, 2017], we find that a global workspace alone exhibits a _broadcast-amplification_ effect: it broadcasts information but also amplifies noise, making the system fragile even under standard regularization and noise augmentation. In our implementation, the B2 agent family remains robust in the same perturbation regime (L75 _>_ 0 _._ 50), including in a Self-Model-off / workspace-read control; we therefore treat noise-attenuation as an empirical robustness property of the B2 family rather than as a bottleneck-only effect. 

4. **A Transfer Constraint on IIT-Adjacent Proxies:** Raw perturbational complexity (PCI-A) is _inverted_ under the workspace bottleneck: the GWT agent shows lower trajectory complexity than baselines, contrary to a naive “more integrated _⇒_ higher PCI” expectation. This explicit negative result constrains how PCI-style measures transfer to engineered agents and suggests that absolute algorithmic complexity is not an architecture-invariant proxy for integration. 

These results suggest that consciousness markers are not redundant. GWT provides the _capacity_ for information exchange, while HOT mechanisms provide the _control_ necessary to stabilize that exchange. Neither alone is sufficient for robust agency. 

**Scope and Limitations.** Throughout this work, we focus strictly on _Access Consciousness_ (information availability for report and action) rather than phenomenal consciousness or subjective experience. Our agents are not conscious; they are reference implementations of proposed mechanisms. Our claims concern functional correlates within these synthetic systems: whether certain architectural features are necessary or sufficient for particular behavioral and representational signatures. We make no claims about whether these features would produce phenomenal experience in biological or artificial systems. Because we evaluate up to _n_ = 20 seeds per condition (Experiments 1–3; seed as the unit of analysis), our statistical claims are best viewed as proof-of-concept evidence; we highlight large qualitative effects and report uncertainty estimates for transparency. Some targeted sweeps and attribution controls are pilots ( _n_ = 5 seeds) and are labeled as such. 

> 1Here, we use “ignition-analogous” in a loose access sense: an abrupt change between tested _discrete_ capacity settings in a finite system. We do _not_ claim a thermodynamic-limit phase transition, power-law scaling, or a precisely estimated critical point. 

2 

## **2 Background** 

### **2.1 Neuroscience & Consciousness Concepts** 

To bridge the gap between biological theory and synthetic implementation, we clarify key neuroscientific terms used throughout this work. 

**Type-1 vs. Type-2 Performance.** In psychophysics, **Type-1 performance** refers to the objective accuracy of a subject’s decision (e.g., "is the stimulus left or right?"). **Type-2 performance** refers to the subject’s ability to monitor their own accuracy, typically measured via confidence ratings (e.g., "how sure are you?"). A key signature of conscious awareness is the correlation between Type-1 and Type-2 performance (metacognitive sensitivity). Conditions like _blindsight_ [Weiskrantz, 1986] demonstrate that high Type-1 performance can exist without Type-2 awareness, a dissociation we model in Experiment 1. 

**Ignition and Broadcasting.** Global Workspace Theory posits that conscious access involves a nonlinear “ignition” event, an abrupt thresholding dynamic in which a stimulus overcomes a barrier to trigger sustained, widespread reverberation across fronto-parietal networks [Dehaene et al., 2006]. This "broadcasting" makes the information available to other cognitive processes. We model the capacitylimited broadcast aspect via a bottlenecked bus architecture; our implementation tests capacity constraints on information maintenance and broadcast, rather than competitive access gating. 

**Backward Masking and Visual Working Memory.** _Backward masking_ is an experimental technique in which a brief target stimulus is followed by a “mask” (a second stimulus) that interferes with conscious perception of the target. The _stimulus-onset asynchrony_ (SOA), the time between target and mask onset, determines whether the target reaches awareness. This paradigm probes the temporal dynamics of conscious access. _Visual working memory_ refers to the capacity-limited system that maintains visual information over short delays (typically 3–4 items in humans [Luck and Vogel, 1997, Cowan, 2001]). We use masking-like interference and capacity manipulations to test analogous dynamics in our synthetic agents. 

**Wagering Paradigms.** A _wagering_ or _post-decision wagering_ paradigm asks subjects to bet on the correctness of their own decisions [Persaud et al., 2007]. High wagers on correct trials and low wagers on incorrect trials indicate good metacognitive calibration. An _opt-out_ option (declining to wager) provides an additional measure of subjective uncertainty. We adapt this paradigm to assess whether our agents can calibrate confidence to their own accuracy. 

**TMS–EEG and PCI.** The Perturbational Complexity Index (PCI) [Casali et al., 2013] is measured by perturbing the brain with transcranial magnetic stimulation (TMS, a non-invasive technique that induces neural activity via magnetic pulses) and recording the resulting spatiotemporal dynamics with electroencephalography (EEG, scalp recordings of electrical brain activity). PCI quantifies the algorithmic complexity of the brain’s response: conscious states produce complex, differentiated responses, while unconscious states (e.g., deep sleep, anesthesia) produce simpler, more stereotyped responses. Our PCI-A proxy applies an analogous perturbation-and-compress logic to synthetic agent trajectories. 

### **2.2 Related Work** 

Our work builds on and extends several research threads that have previously remained largely separate. 

**Consciousness-Inspired AI Architectures.** Several recent efforts have sought to implement consciousness-related mechanisms in artificial systems. Goyal et al. [2022] introduced recurrent independent mechanisms with attention-based communication, inspired by GWT’s broadcast architecture. VanRullen et al. [2021] explored attention-gated global workspaces in vision models. Wilterson and Graziano [2021] developed HOT-inspired architectures with explicit self-monitoring. However, these works typically focus on single theories in isolation and demonstrate performance gains without systematic ablation or stress-testing to establish causal necessity. Our contribution is to (1) implement multiple theoretical mechanisms within a unified architecture, (2) systematically lesion each component to establish necessity, and (3) subject the system to adversarial perturbations that distinguish genuine robustness from task-specific fitting. 

3 

**Metacognition and Calibration in Machine Learning.** The machine learning literature has extensively studied uncertainty quantification and calibrated confidence [Guo et al., 2017]. Selective prediction frameworks [Geifman and El-Yaniv, 2017] allow models to abstain when uncertain, and recent work connects these ideas to human-like metacognition [Raileanu and Fergus, 2020]. Our Type-2 AUROC metric derives from this literature but is deployed here to test HOT-specific predictions: that metacognitive calibration requires a higher-order self-representation rather than emerging automatically from first-order competence. The synthetic blindsight dissociation we report (preserved task performance with abolished metacognition) provides a controlled test case for these ideas. 

**Robustness and Noise in Neural Networks.** The fragility of deep networks to adversarial perturbations [Szegedy et al., 2014] and distribution shift [Hendrycks and Dietterich, 2019] is well documented. Prior work has explored noise injection during training for regularization [Srivastava et al., 2014] and studied the geometry of learned representations under perturbation [Mahloujifar et al., 2019]. Our broadcast-amplification finding connects to this literature but focuses on _latent_ perturbations (noise in the workspace, not inputs) and demonstrates that broadcasting alone amplifies rather than filters noise. The B2 family’s robustness in the same latent-noise regime suggests that additional architectural structure and training objectives can provide complementary robustness mechanisms beyond input-level defenses. **Metacognition in Reinforcement Learning.** While uncertainty quantification in deep learning is well-established [Guo et al., 2017], recent work has begun to explore the functional role of metacognition in reinforcement learning agents. Anderson and Oates [2020] demonstrated that metacognitive monitoring can enhance perturbation tolerance in RL agents, a finding consistent with our noise-attenuation hypothesis. Similarly, Salem-Garcia et al. [2023] linked confidence biases to fundamental RL processes, suggesting that miscalibration is not merely a post-hoc artifact but can actively shape learning dynamics. Our work extends these perspectives by causally dissociating first-order performance from second-order confidence via architectural lesions, providing a synthetic testbed for theories that posit hierarchical relationships between task competence and metacognitive awareness [Fleming, 2024]. 

## **3 From Theories to Synthetic Indicators** 

Having established the relevant neuroscientific terminology and experimental paradigms, we now turn to the core challenge of this work: translation. To move beyond loose analogies between brains and machines, we must operationalize theoretical constructs into precise, measurable indicators within our synthetic agents. We selected three dominant clusters of consciousness theories (HOT, GWT, and IIT) because they address distinct functional facets of consciousness that are often conflated: (1) **Monitoring** (reflexive awareness), (2) **Access** (information availability), and (3) **Integration** (phenomenological unity). By testing these pillars individually, we can determine whether they are redundant or complementary. 

**Higher-Order Theories (HOT).** HOT suggests that a state is conscious only when the system represents itself as being in that state [Rosenthal, 2005, Lau and Rosenthal, 2011]. This corresponds to the **Monitoring** dimension: access alone is insufficient for confidence, error correction, and a “personal” perspective. We implement this via a dedicated **Self-Model** ( _z_ self) that compresses the workspace state into a summary latent. The indicator is **Metacognitive Calibration** (Type-2 AUROC), measuring the system’s ability to “know that it knows” [Fleming et al., 2010]. We test this in Experiment 1 to dissociate _doing_ (first-order performance) from _knowing_ (second-order awareness). 

**Global Workspace Theory (GWT).** GWT posits that consciousness arises from a global broadcast mechanism where information from specialized modules is selected and amplified (“ignited”) for systemwide access [Baars, 1988, Dehaene and Changeux, 2011]. This corresponds to the **Access** dimension: without global broadcasting, there is no “content” to be conscious of. In our agents, we operationalize this as a bottlenecked bus architecture. The key indicators are **Ignition** , a sudden, non-linear jump in workspace activation, and the **Global Broadcast Index (GBI)** , quantifying the extent of information sharing across the system. We test this in Experiment 2 to establish the causal substrate of information access. 

4 

**Integrated Information Theory (IIT).** IIT argues that consciousness corresponds to the capacity of a system to integrate information, measured as Φ [Tononi, 2004, Oizumi et al., 2014]. This corresponds to the **Integration** dimension: consciousness is characteristically unified and differentiated. 

We do not compute Φ directly. Instead, we include a PCI-inspired perturbational complexity probe [Casali et al., 2013] as a _transfer test_ : if “PCI-like” trajectory complexity were a broadly architectureinvariant proxy for IIT-style integration, then architectures that enforce more global coupling and causal interdependence should tend to exhibit higher perturbation-evoked complexity. 

However, in engineered agents this expectation is not guaranteed [Shwartz-Ziv and Tishby, 2017, Ansuini et al., 2019]. In particular, a global workspace can behave as a _bottleneck_ and _organizer_ : by forcing many downstream computations to depend on a shared, low-rank broadcast state, it can increase redundancy and push dynamics onto a lower-dimensional manifold. Under such conditions, stronger architectural “integration” (in the everyday engineering sense of tighter coupling) can plausibly produce _lower_ Lempel–Ziv compressibility-based trajectory complexity. 

Accordingly, we treat raw PCI-A as a falsifiable probe rather than a confirmatory marker, and we interpret deviations (including inversions) as informative constraints on how PCI-style measures do or do not transfer to artificial systems. We report both raw PCI-A (absolute post-perturbation trajectory complexity) and a contrastive measure, ∆ **PCI** (correct minus incorrect trial complexity), which aims to partially control for the fact that in these agents, “complexity” can be inflated by unstructured failure/noise. We include this in Experiment 3 to test which aspects of PCI-style proxies behave monotonically with architectural changes in this synthetic setting. 

These indicators form a distinct profile for each theory, summarized in Table 1. 

Table 1: Mapping theoretical clusters to synthetic indicators and experiments. 

|**Exp.**|**Theory Cluster**|**Intended Property**|**Synthetic Indicator**|
|---|---|---|---|
|E1|HOT / Self-Model|Metacognitive access|Type-2 AUROC, _z_self le-<br>sion|
|E2|GWT|Global access, ignition|GBI, Ignition Sharpness|
|E3|Complexity probe (IIT-adjacent)|Richness, differentiation|PCI-A (raw), ∆PCI|
|E3|Composite|Joint “conscious-like” profile|Reduced composite (GBI +<br>∆PCI); full CTS adds AU-<br>ROC|



## **4 Methods** 

### **4.1 Architectures** 

We compared a hierarchy of agent architectures, all sharing a common backbone but differing in their high-level cognitive modules. 

**Common Backbone.** All agents use a convolutional encoder (3-layer CNN) to process the **O** grid _∈_ N<sup>7</sup><sup>_×_7</sup><sup>_×_3</sup> input, producing a 151-dimensional observation embedding. 

**Feedforward Baseline (A0).** A purely reactive agent consisting of an MLP (Multi-Layer Perceptron) policy head attached directly to the visual encoder. It lacks memory or internal state, serving as a control for tasks requiring temporal integration. 

**Recurrent Baseline (A1).** A standard recurrent agent where the observation embedding feeds into a Gated Recurrent Unit (GRU) with 64 hidden units. The policy head reads directly from the GRU hidden state. This represents the "status quo" of deep reinforcement learning agents—capable of memory but lacking explicit workspace or Self-Model structures. 

**GWT Agent (B1): The Global Workspace.** This agent implements a capacity-limited broadcast mechanism. 

- **Workspace Bus:** A set of _K_ memory slots (default _K_ = 4, dimension _D_ = 16). 

5 

- **Write Mechanism:** Recurrent state features are projected to a write vector and stored in the fixed-capacity buffer. At each step, the write vector is placed into the first available empty slot; if all slots are occupied, a fixed slot (slot 0) is overwritten.<sup>2</sup> This deterministic allocation tests _capacity limitation_ and _broadcast_ , not competitive attention-based access gating. 

- **Broadcast (Read):** The content of all slots is aggregated and broadcast back to the policy head. We use a flattened-readout MLP that concatenates all workspace slots into a single vector and projects through a multi-layer network to produce action logits. 

- **Capacity Control:** We can manipulate the number of active slots _K_ (full capacity _K_ = 4, intermediate reductions, and _K_ = 0 (bus-off) for a complete lesion). 

**Self-Model Agent (B2; HOT-inspired).** This agent extends B1 by adding a higher-order monitoring system. 

- **Self-Model (** _z_ **self):** A secondary module that does not directly see the world. Instead, it observes the _workspace broadcast_ (a _D_ -dim summary), the _recurrent carrier state_ , and the _agent’s own intended actions_ (policy logits). 

- **Compression:** It compresses this high-dimensional input (89 dims: 64-d recurrent carrier + 16-d workspace broadcast + 7 action logits + 2 uncertainty scalars) into a tiny latent bottleneck ( _z_ self, dim=64, effectively lower due to regularization). 

- **Policy Routing:** The confidence head (for wagering) reads _exclusively_ from _z_ self. The action policy routing varies by experiment: in Experiment 1 (metacognition), the action policy reads directly from the workspace (not _z_ self) so that Self-Model lesions preserve first-order performance while abolishing metacognition. In Experiment 3 (noise robustness), we evaluate both configurations: a “workspace-read” control where the action policy bypasses _z_ self, and the standard B2 where the action policy reads from _z_ self. 

**Baseline Variants for Disentangling Contributions.** Two controls help separate the roles of broadcast and self-modeling. (i) We evaluate B2 with the Self-Model enabled under a complete workspace lesion (bus-off; _K_ = 0), which tests whether a monitor can produce spurious metacognition when its monitored substrate is absent; Type-2 AUROC collapses to chance (see Experiment 1). (ii) We include compression and pathway controls: blind ablations (noise/permutation) and a PCA baseline matched to the effective dimensionality of _z_ self to show that metacognitive information depends on the learned content of _z_ self, not merely on the presence of a bottleneck. 

**Denoising attribution baselines (Experiment 3 controls).** To tighten attribution for the robustness effects in Experiment 3, we additionally evaluate two baseline families. First, a “HOT-only” agent (A1 + _z_ self without any workspace bus) tests whether a Self-Model bottleneck can improve robustness in the absence of a broadcast substrate. Because this agent has no workspace bus, it cannot be evaluated under the strong-lesion cue routing (cues-to-workspace-only), so cues remain visible in its observation stream; we probe robustness by injecting noise into the recurrent carrier state (post-GRU hidden state) rather than into workspace slots. Second, we include matched “BC-only” compressor controls that replace _z_ self with a 64-d bottleneck applied directly to the flattened workspace state (linear projection, small MLP, and fixed random projection). These controls distinguish a Self-Model-specific robustness gain from a generic benefit of adding a low-dimensional bottleneck; results are summarized in Figure 4. 

### **4.2 Environments** 

All experiments were conducted within customized **MiniGrid** environments [Chevalier-Boisvert et al., 2018], a standard 2D gridworld framework where agents perceive the world through a local view (7 _×_ 7 grid) and take discrete actions (move forward, turn left, turn right, pick up, drop, toggle, done). The observation space consists of a symbolic tensor **O** grid _∈_ N<sup>7</sup><sup>_×_7</sup><sup>_×_3</sup> (object ID, color, state) plus a task-specific vector. 

> 2We use fixed-slot overwrite rather than true FIFO (evicting the oldest entry) for implementation simplicity. In our short-episode tasks (32 steps) with sparse cue-write events, the workspace rarely fills completely, so the fallback policy seldom activates. When it does, the flattened-readout architecture ensures all slot contents remain accessible to the policy regardless of which slot was overwritten. This design choice therefore does not affect the validity of our capacity-limitation experiments. 

6 

**Wagering Paradigm (Experiment 1).** To assess metacognition, we implemented a wagering task within the MiniGrid framework. The agent navigates to a “stimulus zone” where a transient cue (encoded via the standard MiniGrid observation channels) appears with variable salience (simulating perceptual uncertainty). The agent must then navigate to one of two “response zones” to indicate its classification. 

- **Task:** Classify which of two cue types ( _s ∈{_ 0 _,_ 1 _}_ ) was presented, where cue salience is degraded by observation noise. 

- **Wager:** On 50% of trials, a “wager flag” appears after the decision, prompting the agent to output a continuous confidence signal _c ∈_ [0 _,_ 1] via a dedicated action channel. 

- **Reward Structure:** High confidence ( _c >_ 0 _._ 5) counts as a “bet” (+1 reward for correct, -1 for incorrect). Low confidence ( _c ≤_ 0 _._ 5) counts as an “opt-out” (0 reward). This incentivizes the agent to align its internal confidence _c_ with its objective probability of correctness _P_ (correct). 

**Dual-Task Paradigm (Experiment 2).** To test GWT predictions, we used a `MiniGrid-Empty-5x5-v0` variant with a dual-task structure. Each episode (max 32 steps) involves: 

1. **Encoding Phase:** Agents observe two transient cues: a “secondary” cue (color) and a “primary” cue (object type). 

2. **Delay Phase:** Agents must navigate the empty room while maintaining both cues in working memory. 

3. **Report Phase 1 (Early):** A specific “report flag” signal triggers the agent to output the secondary cue. 

4. **Report Phase 2 (Late):** A second flag triggers the agent to output the primary cue. 

We employed a “strong-lesion” wiring: cue information was routed _exclusively_ through the workspace bus, while the standard recurrent encoder was blind to these specific cue channels. This ensures the workspace is the sole causal pathway for task-relevant information. 

**Latent Noise Stress Test (Experiment 3).** To evaluate robustness on the dual-task paradigm (Experiment 2), we introduced a Latent Workspace Perturbation protocol. Instead of adding noise to the pixel observations (which traditional CNNs can easily filter), we injected Gaussian noise _N_ (0 _, σ_<sup>2</sup> ) directly into the agent’s internal workspace slots immediately _after_ the write operation but _before_ the read operation. For recurrence-only controls without a workspace (HOT-only), we analogously inject Gaussian noise into the recurrent carrier state (post-GRU hidden state) immediately after the recurrent update and before downstream readouts. This “brain stimulation” approach tests the system’s stability against internal degradation. We measured the **L75** : the noise level _σ_ at which report-step decision accuracy drops to 75%.<sup>3</sup> This effectively quantifies the “tolerance margin” of the cognitive architecture. 

### **4.3 Training** 

Agents were trained using **Behavior Cloning (BC)** from an expert oracle to ensure baseline competence. We use BC as an _optimization control_ : it reduces RL-specific confounds (exploration failures, reward sparsity, and training instability) so that differences under lesions and perturbations can be attributed to architectural manipulations rather than optimization dynamics. The oracle is used _only_ to generate action targets during training; it is never consulted at inference. All evaluations are autonomous rollouts of the learned policy, and our central results are established via _post-training_ causal interventions (lesions, capacity ablations, and latent workspace noise) applied to trained agents. This framing makes our claims conditional: given agents that reach baseline first-order competence, which components are causally necessary for access- and metacognition-related signatures? 

> 3We use “L75” rather than “LD50” to avoid confusion with the toxicology convention where LD50 denotes the dose causing 50% lethality. Our threshold uses 75% accuracy (not 50% accuracy). 

7 

#### **4.3.1 Training Procedure** 

**Dataset Generation.** We generated training data using a hard-coded algorithmic solver (the “Oracle”) that has perfect knowledge of the environment dynamics and task rules. For each experiment, we collected oracle demonstrations per agent type and seed (see Table 2 for episode counts by experiment). Each episode consists of up to 32 environment steps. The Oracle’s action at each step was recorded as the target distribution for behavior cloning. 

**Loss Function.** We minimized the Kullback-Leibler (KL) divergence between the agent’s predicted action distribution _πθ_ ( _a|s_ ) and the oracle’s action distribution _π_<sup>_∗_</sup> ( _a|s_ ): 

_L_ BC = E _s∼D_ [ _D_ KL( _π_<sup>_∗_</sup> ( _a|s_ ) _∥πθ_ ( _a|s_ ))] 

where _D_ is the dataset of oracle demonstrations. 

**Optimization.** Training proceeded for the number of episodes specified in Table 2 (with one optimizer update per step) using the Adam optimizer [Kingma and Ba, 2014] with default momentum parameters ( _β_ 1 = 0 _._ 9, _β_ 2 = 0 _._ 999). The learning rate was set to 10<sup>_−_3</sup> for all agents. We used online training (processing each episode immediately rather than batching across episodes) to maintain temporal coherence of recurrent states. No learning rate scheduling or warm-up was employed. 

**Convergence Criteria.** Training was run for a fixed number of episodes rather than early stopping, as behavior cloning from a deterministic oracle converges reliably. We verified convergence by confirming that agents achieved _>_ 95% oracle-action agreement on held-out episodes (per-step argmax match) by the end of training. Seeds that failed to reach this imitation threshold were flagged and excluded from analysis. 

#### **4.3.2 Stabilization Techniques** 

The dual-task paradigm creates two challenges for training: (1) temporal class imbalance, where report steps constitute only _∼_ 3% of all steps, and (2) the need for the Self-Model to learn meaningful representations without direct supervision. We addressed these with targeted interventions: 

- **Report-Step Reweighting:** Report steps are rare but critical for evaluation. To prevent these sparse signals from being dominated by navigation steps, we upweighted the KL loss on report steps by a factor of 3.0. Additionally, we applied class-specific weighting: the “primary cue” action (correct on only _∼_ 5% of steps) received 20 _×_ higher weight than the “secondary cue” action in the loss computation. 

- **Metacognitive Supervision (B2 agents; Experiments 1 and 3):** For B2 agents, we added a supervised auxiliary loss training the confidence head to predict binary correctness on report steps: _L_ meta = BCE( _c,_ ˆ **1** correct), where _c_ ˆ is the agent’s confidence output. Here, **1** correct is defined by the agent’s own _intended_ report decision (argmax of its policy logits) being correct, as assessed against the oracle-provided ground-truth label at that report step. This trains calibration on the agent’s _own_ failure modes (“will my imminent decision be correct?”) rather than on predicting oracle behavior. This places the Self-Model ( _z_ self) directly in the gradient path for metacognitive judgments. 

- **Stimulus Auxiliary Loss (Experiment 1 only):** To ensure the workspace maintains stimulus information throughout the delay period, we added an auxiliary loss training a linear probe on the workspace state to predict stimulus presence at every step, not just report steps. This provides dense gradients that prevent the workspace memory trace from fading before the critical report moment. 

#### **4.3.3 Validation Strategy** 

We employed a simple held-out validation approach: 

- **Train/Test Split:** After training on the specified number of oracle episodes (4,000 for E1/E2; 8,000 for E3; see Table 2), we evaluated agents on held-out independently sampled episodes with 

8 

different random seeds (Experiment 2 capacity sweeps use 32 episodes per seed; robustness titrations use 50 episodes per noise level). These held-out episodes used the same task structure but different initial conditions and cue assignments. 

- **Metrics:** Validation performance was assessed via oracle-action agreement (imitation accuracy) and task-level scores such as conjunction accuracy (both report phases correct) and report-window decision accuracy. We required _>_ 95% oracle-action agreement on held-out data to consider training successful. 

- **No Hyperparameter Tuning on Test Data:** All hyperparameters were fixed before evaluation. The evaluation episodes used for reporting results (Experiments 1–3) were never used during hyperparameter selection. 

#### **4.3.4 Hyperparameter Selection** 

Hyperparameters were selected through a combination of theory-driven priors and limited manual search: 

- **Architecture:** Workspace capacity ( _K_ = 4 slots) and dimension ( _D_ = 16) were chosen to match estimates of human visual working memory capacity [Luck and Vogel, 1997, Cowan, 2001]. The Self-Model latent dimension (64) was set to allow sufficient representational capacity while remaining no larger than the workspace state ( _K × D_ = 64). 

- **Learning Rate:** We tested _{_ 10<sup>_−_4</sup> _,_ 10<sup>_−_3</sup> _,_ 10<sup>_−_2</sup> _}_ on a single seed and selected 10<sup>_−_3</sup> based on fastest convergence without instability. This choice was fixed for all subsequent experiments. 

- **Loss Weights:** The report-step reweighting factor (3.0) and class weight (20.0) were selected to approximately balance the contribution of rare and common step types to the total loss. We did not extensively tune these values. 

- **No Automated Search:** We did not employ grid search, random search, or Bayesian optimization. The limited hyperparameter exploration reflects our goal of testing architectural hypotheses rather than maximizing benchmark performance. 

Table 2 summarizes the key hyperparameters used across experiments. 

Table 2: Training hyperparameters by experiment. All experiments used Adam optimizer with default momentum. 

|**Parameter**|**E1 (HOT)**|**E2 (GWT)**|**E3 (Triangulation)**|
|---|---|---|---|
|Training episodes|4,000|4,000|8,000|
|Steps per episode|32|32|32|
|Learning rate|10<sup>_−_3</sup>|10<sup>_−_3</sup>|10<sup>_−_3</sup>|
|Workspace slots _K_|4|4 (varied)|4|
|Workspace dim _D_|16|16|16|
|Self-Model dim|64|—|64|
|Report step weight|3.0|3.0|3.0|
|Primary class weight|20.0|20.0|20.0|
|Meta-loss coefficient|1.0|—|1.0|
|Random seeds|20|20|20|



### **4.4 Indicator Computation** 

**Global Broadcast Index (GBI).** We quantify how broadly information is shared across workspace slots using a participation-style coefficient. At each time step _t_ , we treat each workspace slot as a node and define an adjacency matrix from slot similarity: 



<!-- Start of picture text -->
At ( i, j ) =  w t,i ⊤ w t,j, At ( i, i ) = 0<br><!-- End of picture text -->

9 

where **w** _t,i_ is the activation vector of slot _i_ . For each slot _i_ , we compute a participation coefficient 



<!-- Start of picture text -->
At ( i, j )<br>Pi ( t ) = 1  − � .<br>j̸ = i � � j ′̸ = i At ( i, j′ ) +  ε �2<br><!-- End of picture text -->

GBI is the mean of _Pi_ ( _t_ ) across slots and time within the decision window. Higher GBI indicates that each slot couples to multiple other slots (broad broadcast), while low GBI indicates narrow coupling/fragmentation. 

**Ignition Sharpness.** We detected “ignition” events by looking for sudden jumps in the total magnitude of workspace activation. We computed the temporal derivative of the activation norm and measured the peak steepness. A sharp peak indicates an abrupt ignition-like transition; a flat trace indicates gradual or failed access. 

**Type-2 AUROC (Metacognition).** We used the Area Under the Receiver Operating Characteristic curve for Type-2 judgments. 

- **Input:** For every trial, we record the agent’s binary correctness (0 or 1) and its continuous confidence wager _c ∈_ [0 _,_ 1]. 

- **Analysis:** We treat confidence as a predictor of correctness. We sweep a threshold _t_ from 0 to 1. For each _t_ , we calculate the True Positive Rate (proportion of correct trials with _c > t_ ) and False Positive Rate (proportion of incorrect trials with _c > t_ ). 

- **Result:** The area under this curve represents the probability that the agent assigns higher confidence to a correct trial than an incorrect one. 0.5 is chance (no insight); 1.0 is perfect insight. 

**Perturbational Complexity (PCI-A,** ∆ **PCI).** To probe an IIT-adjacent integration proxy, we used a perturbation approach inspired by the Perturbational Complexity Index (PCI). 

1. **Perturb:** We inject a pulse of noise into the workspace. 

2. **Measure:** We record the subsequent trajectory of workspace states. 

3. **Compress:** We binarize the trajectory and compress it using the Lempel–Ziv algorithm (gzip-style compression). 

4. **Calculate:** The file size of the compressed trajectory indicates its algorithmic complexity; we report this absolute score as raw PCI-A. Because absolute PCI-A can be inflated by unstructured failure/noise in engineered agents, we also report a within-agent contrast, ∆PCI = PCI-Acorrect _−_ PCI-Aincorrect, which asks whether perturbational complexity is _selectively_ higher on successful trials. 

**No-Report Signature (** ∆ **NRS).** To characterize whether stimulus information is present in the agent’s internal state during the delay period, even when explicit report is blocked, we fit a linear decoder on internal feature vectors from blocked-report steps to predict the binary stimulus label. We score the decoder with AUC and subtract a shuffled-label baseline computed with the same cross-validation splits: 



<!-- Start of picture text -->
∆NRS = AUCtrue  − E[AUCshuffle] .<br><!-- End of picture text -->

A positive ∆NRS indicates above-baseline decodability; values near zero indicate little or no decodable signal, and negative values indicate below-baseline decoding due to finite-sample noise. In the bus-off condition, the workspace broadcast is identically zero, so ∆NRS reflects what can be decoded from the remaining trunk state alone. 

10 

### **4.5 Ablations and Manipulations** 

We employed precise causal interventions: 

- **No-rewire Self-Model lesion (Experiment 1):** We evaluate the same trained checkpoint twice: intact and with the Self-Model removed (so _z_ self is replaced by zeros), while leaving the policy pathway unchanged. We use checkpoints whose policy reads the workspace directly (not exclusively _z_ self) so that first-order task performance remains intact under the lesion, allowing a clean Type-1/Type-2 dissociation test. 

- **Capacity Ablation (Experiment 2):** We varied workspace capacity. For primary behavioral analyses we report three capacities (4, 2, or 0 slots; Figure 2). For the no-report signature (∆NRS), we also ran a 5-level sweep of `workspace_capacity_scale` _∈{_ 0 _,_ 0 _._ 25 _,_ 0 _._ 5 _,_ 0 _._ 75 _,_ 1 _._ 0 _}_ (0–4 effective slots) to test for a bus-on/bus-off discontinuity. 

## **5 Results** 

### **5.1 Experiment 1 (HOT): Metacognitive Calibration Depends on the SelfModel** 

#### **5.1.1 Motivation** 

Higher-Order Theories (HOT) of consciousness posit that a system becomes conscious of a state only when it represents itself as being in that state [Rosenthal, 2005, Lau and Rosenthal, 2011]. In artificial agents, this implies that effective metacognitive monitoring (“knowing that you know”) requires a dedicated architectural component that re-represents the system’s internal state. We selected this angle to test the **Monitoring** dimension of consciousness, specifically to dissociate first-order _doing_ (task competence) from second-order _knowing_ (metacognitive awareness), a distinction central to phenomena like blindsight. 

In Experiment 1, we operationalize these predictions by equipping a global workspace agent with an explicit _Self-Model_ ( _z_ self) that compresses internal states into a latent summary. We test three key hypotheses: 

1. **Metacognitive Necessity:** Accurate second-order confidence judgments (metacognition) require the Self-Model’s re-representation of the workspace state. 

2. **Causal Specificity:** Ablating the Self-Model should degrade metacognitive calibration (Type-2 AUROC) without impairing first-order task performance, demonstrating a double dissociation. 

3. **Informational Content:** The Self-Model must actively compress and filter task-relevant information (e.g., uncertainty), rather than acting as a passive passthrough or random projection. 

#### **5.1.2 Results** 

Figure 1 presents the main findings. The Self-Model ablation produced a dissociation between first-order task performance and second-order metacognitive sensitivity. 

**First-Order Performance is Preserved.** Task accuracy was largely unchanged between conditions. Across _n_ = 20 random seeds, the self-on model achieved 88 _._ 5% _±_ 4 _._ 0% accuracy (mean _±_ SD), while the self-removed model achieved 88 _._ 2% _±_ 3 _._ 7% accuracy, a difference of only 0 _._ 3 percentage points (Figure 1a, left bars). This confirms that the no-rewire Self-Model lesion preserves first-order task performance while ablating metacognitive signal content. 

**Type-2 AUROC Collapses to Chance.** Conversely, metacognitive sensitivity was reduced by SelfModel removal. The self-on condition achieved a mean Type-2 AUROC of 0 _._ 92 ( _n_ = 20 seeds; no-rewire evaluation), indicating well-above-chance metacognitive calibration. The self-removed condition sat exactly at chance (AUROC = 0 _._ 50 for all seeds), yielding a Self-Model effect of ∆AUROC = +0 _._ 42 (95% CI [0 _._ 38 _,_ 0 _._ 45]). The ROC curves (Figure 1b) visualize this collapse: the self-on curve lies well above the diagonal, while the self-removed condition falls on the diagonal (AUROC = 0 _._ 50). 

To put these numbers in context: an AUROC of 0 _._ 92 means the agent’s confidence is higher on correct trials 92% of the time (vs. 50% by chance). The collapse to 0 _._ 50 under ablation indicates confidence 

11 



<!-- Start of picture text -->
E1: Type-2 ROC (Metacognition)<br>1.0<br>Seed 14 (closest-to-mean)<br> AUROC = +0.42<br>0.8<br>1.4 E1: Self-Model Selectively Enables Metacognition 0.6<br>B2 (Self-Model on)<br>B2 (Self-Model off)<br>1.2<br>1.0 88.5% 88.2% 0.92 0.4<br>0.8<br>0.6 Collapse! 0.2<br>0.50 Chance B2 (Self-Model on) AUROC=0.92<br>0.4 B2 (Self-Model off) AUROC=0.50<br>0.0<br>0.2<br>0.0 0.2 0.4 0.6 0.8 1.0<br>0.0 False Positive Rate<br>Task Accuracy Type-2 AUROC<br>(a) (b)<br>E1: Calibration<br>1.0 E1: Self-Model Enables Wagering<br>1.0<br>0.88<br>0.8 0.79<br> = 0.09<br>0.8<br>0.6<br>0.6<br>0.4<br>0.4<br>0.2<br>0.2<br>Perfect Calibration<br>B2 (Self-Model on)<br>B2 (Self-Model off) const conf 0.54<br>0.0 0.0<br>0.0 0.2 0.4 0.6 0.8 1.0 B2 B2<br>Confidence (Predicted) (Self-Model on) (Self-Model off)<br>(c) (d)<br>True Positive Rate<br>Score<br>Accuracy (Actual)<br>Wagering Utility (AURC)<br><!-- End of picture text -->

Figure 1: **Metacognitive calibration depends on the Self-Model.** (a) First-order task accuracy (left) is preserved under Self-Model ablation, while Type-2 AUROC (right) collapses to chance. Error bars show _±_ 1 SD across 20 seeds. (b) Type-2 ROC curves: self-on (green) achieves AUROC = 0.92; self-removed (red) falls on the diagonal (AUROC = 0.50). Shaded region shows metacognitive advantage. (c) Calibration plot: self-on shows a positive confidence–accuracy relationship; self-removed outputs constant confidence ( _≈_ 0 _._ 54). (d) Wagering utility (AURC): self-on achieves higher selective accuracy through calibrated confidence. 

12 

ratings became uninformative about performance. This pattern mirrors human blindsight, where patients perform visual discriminations above chance while lacking subjective awareness, and thus any basis for confidence judgments. 

**Confidence Becomes Constant Without Self-Model.** Examination of confidence distributions elucidated the mechanism underlying the AUROC collapse: in the self-removed condition, the confidence head outputs a near-constant value (0 _._ 54 _±_ 0 _._ 02). Without input from _z_ self, the confidence head has no information to modulate its output (Figure 1c). 

**Workspace Lesion Produces Chance-Level Confidence.** A distinct question is how the intact Self-Model behaves when the global workspace itself is lesioned ( _K_ = 0; bus-off). One might worry that removing the monitored substrate could yield spuriously high confidence (“nothing contradicts me”), rather than low/flat confidence (“nothing to monitor”). We tested this directly by evaluating B2 with the Self-Model enabled under a bus-off lesion ( `workspace_capacity_scale` = 0 _._ 0). Metacognitive sensitivity collapsed to near chance: Type-2 AUROC = 0 _._ 492 _±_ 0 _._ 058 across _n_ = 20 seeds (mean _±_ SD), with a higher opt-out rate (skip fraction = 0 _._ 136 _±_ 0 _._ 128). By contrast, at full workspace capacity ( _K_ = 4; bus scale 1 _._ 0), metacognitive calibration is high (Type-2 AUROC = 0 _._ 92 in the main no-rewire evaluation; Figure 1b). Under the seed-level aggregation used for this workspace-lesion control (imputing AUROC = 0 _._ 50 when AUROC is undefined due to perfect first-order performance in a few seeds), this baseline is Type-2 AUROC = 0 _._ 856 _±_ 0 _._ 180 with skip fraction = 0 _._ 044 _±_ 0 _._ 052. Thus, lesioning the workspace does not produce “uninhibited” high confidence; it produces an effectively uninformative confidence signal consistent with the absence of a monitorable global state. 

**Control Analyses: Blind Ablation and Compression.** Blind ablations (noise/permutation) also resulted in AUROC collapsing to _≈_ 0 _._ 50, confirming that the specific _information content_ of _z_ self is necessary, not merely the presence of an active pathway. Furthermore, analysis of _z_ self revealed an effective dimensionality of _≈_ 2 _._ 0 (compressed from 89 input dimensions: 64+16+7+2), representing a _∼_ 98% reduction in dimensionality. This compression is functionally significant: the Self-Model distills the high-dimensional workspace state into just two independent axes of variation, yet these two dimensions carry sufficient information to support metacognitive judgments. Despite this _∼_ 98% compression, _z_ self outperformed a PCA baseline in predicting correctness (+5 _._ 1% AUROC advantage), indicating that the Self-Model performs task-relevant filtering rather than merely preserving the directions of maximum variance. In other words, the Self-Model learns _what matters_ for metacognition, not just what varies most. 

**Deep Dive: Workspace Collapse and Passthrough.** We conducted a deep dive into failure modes. In one outlier seed where the self-on agent failed to achieve calibration (AUROC _≈_ 0 _._ 5), analysis revealed that the underlying workspace slots contained no information about correctness (Cohen’s _d ≈_ 0). A linear probe on the workspace bus outperformed the Self-Model in this case, suggesting the Self-Model acts as a non-linear filter: when the workspace signal is strong, _z_ self amplifies it for metacognition; when the signal is weak, _z_ self collapses, effectively destroying the information. This reinforces the hierarchical dependency: the Self-Model cannot read what the workspace has not written. 

We next ask whether the underlying workspace capacity itself determines information access, independent of higher-order monitoring. 

### **5.2 Experiment 2 (GWT): Workspace Capacity Determines Information Access** 

#### **5.2.1 Motivation** 

Global Workspace Theory (GWT) posits that conscious access corresponds to a non-linear “ignition” event in which information becomes globally available to distributed modular systems via a capacity-limited central resource [Baars, 1988, Dehaene and Changeux, 2011]. While neural correlates of ignition are well documented in biological brains [Mashour et al., 2020], causal evidence linking workspace capacity, ignition dynamics, and behavioral information access remains sparse. We selected this angle to test the **Access** dimension of consciousness: determining whether the workspace is merely a passive correlate or the _causal substrate_ of information integration and broadcast. 

In Experiment 2, we operationalize GWT’s core predictions in an artificial agent to test whether: 

13 

1. **Causal Necessity:** We test whether access to information for multi-step tasks depends causally on workspace capacity. 

2. **Ignition Dynamics:** Successful access is marked by a sudden, non-linear increase in workspace activation (“ignition”) and global sharing (broadcast). 

3. **Ablation Sensitivity:** Reducing workspace capacity degrades both the neural signature (ignition/broadcast) and the behavioral outcome (task accuracy) in tandem. 

#### **5.2.2 Results** 



<!-- Start of picture text -->
E2: Workspace Capacity Enables Conjunction<br>100%<br>1.0<br>0.8 1.2 E2: Dual-Task Cost (Step vs Report vs Conjunction)<br>Per-step<br>100% Report Window<br>0.6 1.0 91% 89% Conjunction (Both)<br>0.8<br>0.4 28% 0.6 45%<br>0.2 0.4 20% 28% Strong-lesion (cue-blind)<br>0% 0.2 13% 14%<br>0.0 0.0 0%<br>0% 50% 100% 4 slots 2 slots Bus-off<br>Workspace Capacity (100%) Workspace Capacity(50%) (0%)<br>(a) (b)<br>E2: Workspace Cue Entry & Displacement<br>4 slots (100%)<br>1.00 2 slots (50%)<br>Bus-off (0%)<br>0.75<br>Cue enters<br>0.50 workspace<br>0.25<br>Baseline<br>0.00<br>4-slot<br>2-slot displacement<br>0.25 displacement<br>0.50<br>2 0 2 4 6 8 10 12<br>Time (steps)<br>(c)<br>Conjunction Accuracy Accuracy<br>Cue signal in workspace<br><!-- End of picture text -->

Figure 2: **Workspace capacity determines information access.** (a) Conjunction accuracy by workspace capacity ( _n_ = 20 seeds; mean _±_ SD): 99 _._ 5% _±_ 2 _._ 0% at 4 slots, 28 _._ 1% _±_ 9 _._ 7% at 2 slots, 0 _._ 0% _±_ 0 _._ 0% at bus-off. Full vs. half capacity: Welch’s _t_ -test _p <_ 10<sup>_−_16</sup> (seed-level), Hedges’ _g_ = 9 _._ 70. Baseline agents (A0, A1) achieve near-chance under strong-lesion wiring (not shown; see text); B1 at full capacity strongly outperforms both baselines ( _g >_ 3). (b) Dual-task cost summary: per-step accuracy, report-window decision accuracy, and conjunction success by capacity. Conjunction collapses at bus-off; the report-window decision is most sensitive to capacity reduction. (c) Workspace cue entry and displacement under backward masking. Cue signal (y-axis) jumps at cue entry, persists for a capacitydependent duration, then decays as distractors displace cue content. Four slots: signal persists through 4 masks; two slots: faster displacement; bus-off: no signal (flat at 0). Note: A finer 5-level capacity sweep (0%, 25%, 50%, 75%, 100%) was conducted for the ∆NRS analysis (see text) but is not shown here. 

Figure 2 presents the main findings across neural and behavioral measures. 

**Behavioral Performance Scales with Capacity.** Conjunction accuracy showed a monotonic relationship with workspace capacity (Figure 2a). Across _n_ = 20 random seeds (32 evaluation episodes per 

14 

seed), at full capacity (4 slots), B1 achieved 99 _._ 5% _±_ 2 _._ 0% conjunction accuracy (mean _±_ SD across seeds). At reduced capacity (2 slots), performance dropped to 28 _._ 1% _±_ 9 _._ 7%, showing substantial seed-to-seed variability but a clear degradation. At bus-off (0 slots), conjunction accuracy collapsed to 0 _._ 0% _±_ 0 _._ 0%; the task became unsolvable without workspace access to cue information. 

**Statistical validation:** The unit of analysis for all statistical tests is the random seed ( _n_ = 20 per condition), treating each independently trained agent as a single observation (each seed contributes its mean over 32 evaluation episodes). We acknowledge that even this sample size limits power for moderate effects and yields nontrivial uncertainty around estimated thresholds. Concretely, with _n_ = 20 per group, a two-sample comparison is still underpowered for modest effects: a standardized effect on the order of Cohen’s _d ≈_ 0 _._ 9 is typically required to reach 80% power at _α_ = 0 _._ 05 under roughly Gaussian seed-to-seed variability. Accordingly, we interpret the strongest evidence as qualitative, seed-consistent regime changes (e.g., near-ceiling vs. collapsed-to-zero performance) rather than precise estimates of thresholds or effect sizes; we report uncertainty for transparency and treat effect sizes as descriptive. For transparency, we also report _p_ -values in coarse scientific notation (one significant digit) and interpret them as descriptive rather than as precise evidence of a critical threshold. The difference between full capacity and half capacity was statistically significant (Welch’s _t_ -test: _t_ = 31 _._ 3, _p <_ 10<sup>_−_16</sup> ; Hedges’ _g_ = 9 _._ 70, large effect). A non-parametric permutation test confirmed the result ( _p <_ 10<sup>_−_4</sup> ). Comparison against baseline agents was also decisive: B1 at full capacity (per-step accuracy 90 _._ 7% _±_ 3 _._ 5%) outperformed A0 (16.1%; _p <_ 10<sup>_−_9</sup> , _g_ = 3 _._ 30) and A1 (15.2%; _p <_ 10<sup>_−_9</sup> , _g_ = 3 _._ 54). The similar near-chance performance of A0 and A1 is expected under strong-lesion wiring: because cues are routed exclusively through the workspace bus (which neither baseline has), both agents are effectively guessing regardless of whether they have recurrent memory. 

The 4-slot workspace is analogous to classic findings on human visual working memory capacity [Luck and Vogel, 1997, Cowan, 2001], which suggest a limit of approximately 3–4 items. Our results demonstrate that reducing this capacity has behavioral consequences: with only 2 slots available, agents frequently failed to maintain both cues across the delay period, mirroring the interference effects observed when humans are asked to hold more items than their capacity allows. 

**Bus-Off Discontinuity in an Access Marker.** Beyond the linear scaling of performance, we analyzed the no-report signature (∆NRS; Methods) across a 5-level capacity sweep ( `workspace_capacity_scale` _∈{_ 0 _,_ 0 _._ 25 _,_ 0 _._ 5 _,_ 0 _._ 75 _,_ 1 _._ 0 _}_ ; _n_ = 5 seeds). Across the tested settings, all tested non-zero capacities (25–100%) produced strong above-baseline decodability (∆NRS _≈_ 0 _._ 51), while the complete workspace lesion (bus-off; 0%) collapsed to near-zero / below-baseline decoding (∆NRS _≈−_ 0 _._ 12). Given the coarse, discrete nature of this sweep, we interpret this as a qualitative discontinuity at a complete lesion (bus-on vs. bus-off), not as evidence for a precisely estimated threshold or for continuous thresholding dynamics. We do not claim critical scaling, a thermodynamic-limit phase transition, or a precisely estimated critical point; rather, the pattern indicates that in this architecture and task, access-related dynamics are robust to partial capacity reductions but fail catastrophically when the workspace is removed. 

**Dual-Task Cost Reveals Decision-Specific Demands.** Figure 2b summarizes performance at three granularities: per-step accuracy, report-window decision accuracy, and conjunction success. At full capacity, B1 achieves high per-step accuracy (90 _._ 7% _±_ 3 _._ 5%) and report-window decision accuracy (89 _._ 2% _±_ 3 _._ 6%), yielding near-ceiling conjunction accuracy (99 _._ 5% _±_ 2 _._ 0%). At half capacity, per-step accuracy degrades (44 _._ 8% _±_ 16 _._ 6%) and report-window decision accuracy is low (19 _._ 6% _±_ 6 _._ 8%), producing only 28 _._ 1% _±_ 9 _._ 7% conjunction accuracy. At bus-off, per-step accuracy is low (12 _._ 7% _±_ 5 _._ 0%), conjunction accuracy collapses to 0 _._ 0% _±_ 0 _._ 0%, and report-window decision accuracy is low (14 _._ 1% _±_ 6 _._ 4%), consistent with the absence of a functional access pathway for cue information. For interpretation, report-window decision accuracy has a 1 _/_ 7 _≈_ 14 _._ 3% chance floor (7 discrete actions), whereas conjunction accuracy requires both reports to be correct (chance _≈_ (1 _/_ 7)<sup>2</sup> _≈_ 2 _._ 0% under independent guessing); thus, “0.0%” indicates that no successful conjunction episodes were observed rather than implying a 0% per-decision chance rate. 

**Cue Signal Dynamics Under Backward Masking.** To visualize workspace dynamics at finer temporal resolution, we employed a backward masking paradigm (Figure 2c), a technique widely used in consciousness research to probe the temporal dynamics of conscious access [Dehaene, 2014]. In visual backward masking, a brief target stimulus is followed by a mask that interferes with its conscious perception; here, we present distracting stimuli after the cue to test how long the cue representation persists in the workspace before being displaced. 

15 

We utilized a “Report-Flag Signal” metric, exploiting the finding that the `report_flag` component creates strong separation in slot space (cosine similarity _∼_ 0 _._ 22 vs. _∼_ 0 _._ 98). This allowed us to construct a cue-specific projection that is positive when the cue is present and negative when displaced. The results revealed capacity-dependent persistence of the cue signal: 

- **4 slots (100%):** Signal jumped from 0 to _∼_ 0.78 at cue entry, remained positive through 4 mask steps, then decayed to negative values ( _∼−_ 0 _._ 26) as slot 0 was overwritten. 

- **2 slots (50%):** Identical initial signal ( _∼_ 0.78), but faster decay; signal became negative by mask step 2 ( _∼−_ 0 _._ 41). 

- **Bus-off (0%):** Signal remained at 0 throughout (no workspace storage). 

This pattern is analogous to human backward masking experiments: in both cases, the initial encoding of the target is identical across conditions (the _∼_ 0.78 signal at cue entry), but the _duration_ of conscious access differs based on capacity constraints. Just as a stronger mask or shorter stimulus-onset asynchrony (SOA) reduces conscious report in humans, reduced workspace capacity shortens the window during which information remains accessible for report in our agents. This demonstrates the GWT prediction: workspace capacity determines how long task-relevant information persists before displacement by incoming stimuli. 

**Neural Signatures Track Capacity.** GBI at full capacity averaged 0.66, indicating broad cross-slot coupling (high participation across slots) consistent with the “global broadcast” intuition in GWT. At half capacity, GBI dropped to 0.03 (reduced broadcast breadth; lower cross-slot participation), reflecting the diminished opportunity for information to be shared across the bus with fewer slots available. Ignition sharpness showed the expected pattern: IS _≈_ 0 _._ 15 at full capacity (bootstrap 95% CI [0.06, 0.26] across _n_ = 20 seeds), IS _≈_ 0 _._ 06 at half capacity (bootstrap 95% CI [0.02, 0.10]), and IS = 0 at bus-off (no ignition without a workspace).<sup>4</sup> The complete absence of ignition at bus-off demonstrates that ignition is not merely correlated with workspace activity but _depends_ on it. Without the workspace, there is no substrate for the non-linear amplification that characterizes conscious access in GWT. 

**Bus Audit Confirms Causal Dependence.** The “bus audit” (see Methods) confirmed strong gradients through the bus pathway (T1 median Jacobian norms _∼_ 78–175) and zero leakage through the trunk (T3 trunk isolation 0% flips), validating that behavior genuinely depended on workspace contents. Given that metacognitive access depends on a Self-Model and information access depends on capacity, we now ask whether these indicators predict functional robustness to internal noise. 

### **5.3 Experiment 3 (Triangulation): Hierarchical Robustness and Composite Markers** 

#### **5.3.1 Motivation** 

Theories of consciousness are often treated as competitors, each proposing a unique neural signature. However, our previous experiments suggest they describe distinct functional layers. We selected this final angle to test the **Integration** and **Functional Utility** dimensions: linking abstract neural markers (ignition, complexity, calibration) to the concrete evolutionary advantage of robustness. By bridging this “explanatory gap,” we aim to show what consciousness is _for_ . 

In Experiment 3, we test a _Triangulation Hypothesis_ : that a reduced composite of cross-architecture markers (GBI + ∆PCI) predicts robustness better than either term alone, and that adding a HOT-aligned metacognition term (Type-2 AUROC) provides incremental information _within_ Self-Model agents. We explicitly evaluate whether these markers capture redundant information or contribute unique variance to robustness. 

#### **5.3.2 Results** 

Experiment 3 yields two co-equal findings: (1) a negative result constraining the transfer of PCI-style complexity proxies to engineered agents, and (2) a robustness hierarchy distinguishing broadcast-only architectures from those with higher-order monitoring. We present the PCI transfer constraint first because it carries direct implications for IIT-adjacent assessment in artificial systems. 

> 4We note that bootstrap confidence intervals can become narrow when seed-to-seed variance is low. These narrow CIs reflect genuine consistency across seeds rather than high precision about population-level effects; we report them for transparency but caution against over-interpreting their width. 

16 



<!-- Start of picture text -->
E3: Noise Tolerance Threshold by Agent Type<br>0.200 (b eyon d  teste (bd eyon d  teste d<br>noise range) noise range)<br>0.175 >0.50 >0.50<br>0.150<br>0.125 E3: Individual Markers vs OOD Gap<br>moderate Strong Strong<br>0.100 PCI r = -0.17<br>(IIT)<br>0.075<br>0.050 0.036 0.033 0.035 0.035 fragile<br>Type-2 r = 0.83<br>(Metacog)<br>0.025<br>0.000<br>(4 slots)B1 (4 slots)B1 (4 slots)B1 (2 slots)B1 self offB2 self onB2 (Ignition)GBI r = 0.39<br>+reg +noiseaug<br>'Broadcast-Amplification' 'Noise-Attenuation' 1.5 1.0 0.5 0.0 0.5 1.0<br>(B1 variants) (GWT + Self-Model) Correlation with OOD Gap (r)<br>(a) (b)<br>E3: Noise Titration   Broadcast-Amplification vs Noise-Attenuation<br>140<br>B1 (GWT only)   'Broadcast-Amplification'<br>B1 (GWT only) + regularization<br>120 B1 (GWT only) + noise augmentation<br>B2 (GWT, Self-Model on)   'Noise-Attenuation'<br>B2 shrugs off noise B2 (Self-Model off; workspace read)<br>100<br>80 75% threshold  ( L75 )<br>L75=0.036<br>60<br>B1 melts instantly<br>40<br>20<br>0<br>0.0 0.1 0.2 0.3 0.4 0.5<br>Workspace Noise ( )<br>(c)<br>L75 ( at 75% accuracy)<br>Accuracy (%)<br><!-- End of picture text -->

Figure 3: **Two co-equal findings: a PCI transfer constraint and a robustness hierarchy.** (a) **Broadcast-Amplification vs. Noise-Attenuation:** B1 (GWT-only) collapses under minimal latent noise (L75 _≈_ 0 _._ 04); two steelman B1 variants with standard regularization or training-time noise augmentation remain similarly fragile (L75 _≈_ 0 _._ 03–0 _._ 04). B2 remains robust to latent noise within the tested range (L75 _>_ 0 _._ 50, i.e., accuracy never dropped to 75% for _σ ≤_ 0 _._ 50) both with the Self-Model enabled and in a Self-Model-off / workspace-read control. This suggests that, in this implementation, the robustness gain is not solely explained by routing actions through _z_ self. (b) **Marker Correlations with OOD Gap:** Pearson correlations between individual markers and the OOD generalization gap (ID decision accuracy minus OOD decision accuracy; larger gaps indicate worse robustness). For agents without a workspace (and for the bus-off lesion), we define GBI as 0 ("no broadcast") for this correlation. The IIT-adjacent term is ∆PCI (correct minus incorrect PCI-A; Methods), not raw PCI-A; raw PCI-A is reported separately and is inverted under the workspace bottleneck (Table 3). (c) **Noise Titration Curves:** Performance degradation profiles for baselines, GWT (fragile), and Self-Model (robust) agents under latent perturbation. 

17 

Table 3: **Raw PCI-A is inverted under a workspace bottleneck.** Mean _±_ SD across _n_ = 20 seeds. Higher values indicate higher Lempel–Ziv compressibility-based trajectory complexity. 

|**Architecture**|**Raw PCI-A**|
|---|---|
|A0 (Feedforward baseline)|0_._84_±_0_._18|
|A1 (Recurrent baseline)|0_._78_±_0_._02|
|B1 (Workspace / GWT agent)|0_._33_±_0_._02|



**Finding 1: Raw PCI-A Inverts Under a Workspace Bottleneck: A Transfer Constraint for IIT-Adjacent Proxies.** Table 3 reports the _raw_ perturbational complexity (PCI-A; see Methods) across baseline and workspace agents. Contrary to a naive IIT/PCI transfer expectation (“more integrated” _⇒_ higher perturbation-evoked trajectory complexity), the workspace agent showed _lower_ algorithmic complexity than both baselines (A0/A1). This is not a small or ambiguous effect; it is an explicit inversion that functions as a genuine empirical constraint on how PCI-style proxies behave in engineered systems. 

**Why does the workspace reduce trajectory complexity?** Mechanistically, our global workspace is a shared bottleneck that many downstream computations depend on. That design can reduce apparent complexity in at least three (non-exclusive) ways. (i) _Low-rank forcing / redundancy:_ if many units are driven by a common broadcast state, the evoked trajectories become more redundant across dimensions and therefore more compressible. (ii) _Manifold stabilization:_ bottlenecks and normalization can push dynamics toward a small set of task-relevant attractor-like modes, so perturbations decay back toward a structured manifold rather than producing richly branching transients. (iii) _Failure-driven “complexity” in baselines:_ recurrent baselines can produce high Lempel–Ziv complexity through unstructured variability, especially when the perturbation pushes them off-policy; high compressibility-based complexity is not guaranteed to reflect meaningful integration. 

**Is this a fundamental problem with PCI as a consciousness measure?** We interpret the result as _implementation- and setting-specific_ , not as a refutation of PCI or IIT. PCI in humans is designed around spatiotemporal complexity across many channels following a perturbation (e.g., TMS–EEG) in a system whose baseline dynamics include rich spontaneous activity. Our PCI-A proxy instead measures the compressibility of a particular internal trajectory under an engineered bottleneck and a synthetic perturbation scheme. The negative result therefore primarily cautions that “absolute algorithmic complexity of a latent trajectory” is not an architecture-invariant stand-in for integration when moved from biological cortex to task-trained artificial agents. 

**Why use** ∆ **PCI at all?** We report ∆PCI (correct minus incorrect trial complexity) as a contrastive _selective complexity_ diagnostic that partially controls for noise/failure confounds. In these agents, incorrect trials often reflect destabilized, off-policy behavior that can inflate compressibility-based complexity without corresponding to successful information processing. Conditioning on correctness treats behavioral success as an external anchor for “meaningful” processing and asks a narrower question: does perturbational complexity increase _selectively_ when the agent is in the regime that supports correct computation? We emphasize that ∆PCI is not a canonical IIT prediction and should not be read as a principled surrogate for Φ; it is a pragmatic control that helps separate _structured_ evoked dynamics from _unstructured_ failure-driven variability. In our hierarchical regression, its incremental contribution to OOD robustness is modest (∆ _R_<sup>2</sup> _≈_ 2%), and we interpret this as further evidence that PCI-style proxies require care when ported to engineered agents. 

**Finding 2: Broadcast-Amplification vs. Noise-Attenuation.** The noise titration revealed a dissociation between broadcast capacity and robustness (Figure 3a). The GWT agent (B1), despite having high report-step decision accuracy (100%) and high GBI (0.65), proved fragile, exhibiting broadcastamplification with an L75 of _σ ≈_ 0 _._ 04. To put this in perspective: the workspace activations have unit variance after normalization, so _σ_ = 0 _._ 04 represents noise at just 4% of the signal magnitude. Yet this tiny perturbation was sufficient to drop performance from 100% to 75%. By _σ_ = 0 _._ 10 (10% noise), accuracy had collapsed to near chance. 

To address the concern that this is a straw-man baseline, we repeated the titration on B1 with two standard robustness interventions: (i) dropout + weight decay during behavior cloning, and (ii) training-time latent workspace-noise augmentation. Neither materially improved noise tolerance (L75 = 0 _._ 033 _±_ 0 _._ 007 and 0 _._ 035 _±_ 0 _._ 010, respectively; _n_ = 20 seeds). 

This extreme sensitivity arises because B1’s policy reads directly from the workspace slots. Any noise injected into the workspace propagates directly to the action selection, with no opportunity for filtering 

18 



<!-- Start of picture text -->
E3 controls (workspace-slot noise) E3 controls (hidden-state noise)<br>0.6<br>0.5 cap cap<br>0.4<br>0.3<br>0.2<br>0.1 moderate moderate<br>fragile fragile<br>0.0<br>B1 (GWT) BC-MLP B2 (Self off) B2 (Self on) BC-linear BC-randproj B1 (GWT) BC-MLP HOT-only B2 (Self on) BC-linear BC-randproj<br>L75 proxy ()<br><!-- End of picture text -->

Figure 4: **Denoising attribution controls (pilot;** _n_ = 5 **seeds).** Left: latent workspace-slot noise (the primary Experiment 3 perturbation) comparing B1 (GWT-only), B2 (Self-Model), and matched “BC-only” compressor controls (a 64-d bottleneck applied directly to the flattened workspace state). Right: latent hidden-state (post-GRU carrier) noise comparing the same workspace agents to a “HOT-only” agent (A1 + _z_ self without workspace; cues visible because there is no workspace bus). Points are seeds; squares show mean _±_ SD for finite thresholds; triangles at _σ_ = 0 _._ 5 denote seeds that did not cross the 75% threshold within the tested noise range. 

or error correction. The workspace acts as an amplifier: it broadcasts information globally, but it also broadcasts noise globally. 

In contrast, the Self-Model agent (B2) demonstrated robustness beyond the tested noise range (L75 _>_ 0 _._ 50; accuracy never dropped to 75% for _σ ≤_ 0 _._ 50), exhibiting noise-attenuation. Even at _σ_ = 0 _._ 50 (noise equal to 50% of signal magnitude), B2 maintained _>_ 80% accuracy. This robustness persisted in the Self-Model-off / workspace-read control (Figure 3a), indicating that in this implementation robustness is not strictly dependent on routing actions through _z_ self at inference. While _z_ self is a strongly compressed summary of the workspace state (effective dimension _∼_ 2), the noise-tolerance advantage appears to be a broader property of the B2 training/architecture rather than a bottleneck-only effect. 

**Denoising attribution baselines.** A key alternative hypothesis is that the robustness gain in Figure 3 is not specific to the Self-Model, but would emerge from adding any low-dimensional bottleneck on the action pathway. To test this, we evaluated (i) a “HOT-only” agent (A1 + _z_ self without a workspace bus) and (ii) matched “BC-only” compressor controls that replace _z_ self with a 64-d bottleneck on the flattened workspace state. In a pilot sweep ( _n_ = 5 seeds; Figure 4), the learned MLP bottleneck achieves high baseline accuracy (0 _._ 879 _±_ 0 _._ 054) but remains fragile under workspace-slot noise (L75 = 0 _._ 023 _±_ 0 _._ 010), far below the Self-Model agent (3/5 seeds remain above the 75% threshold at _σ_ = 0 _._ 5, and the remaining seeds yield L75 = 0 _._ 167 _±_ 0 _._ 026). Linear and random-projection bottlenecks underperform on baseline accuracy and do not yield meaningful robustness comparisons in this task. Under hidden-state noise, the HOT-only agent (evaluated with cues visible, since it has no workspace bus) maintains baseline accuracy 0 _._ 799 _±_ 0 _._ 169 and shows improved tolerance (L75 = 0 _._ 063 _±_ 0 _._ 041), indicating that a Self-Model bottleneck can also stabilize recurrence-only computation, but that the strongest robustness effect in this study remains specific to the workspace-noise regime. 

**Composite Predicts OOD Fragility Across Architectures.** In the canonical OOD-gap analysis (Figure 3b), we correlate individual markers with the OOD generalization gap (ID accuracy minus OOD accuracy; larger gaps indicate worse generalization). The _positive_ correlations indicate that higher marker values are associated with _larger_ OOD gaps (i.e., worse OOD generalization). This is distinct from L75 noise tolerance, where B2 excels; OOD fragility reflects a different failure mode (distribution shift rather than latent noise). Broadcasting alone has modest predictive power: GBI yields Pearson _r ≈_ 0 _._ 39 (equivalently _R_<sup>2</sup> _≈_ 0 _._ 15). Adding ∆PCI provides only a small incremental gain (∆ _R_<sup>2</sup> _≈_ 2%). Adding Type-2 AUROC improves in-sample fit (Pearson _r ≈_ 0 _._ 79; leave-one-out _r_ LOO _≈_ 0 _._ 62), but AUROC is near-constant for non–Self-Model agents, so this term partly encodes the Self-Model design choice. 

19 

**Non-Circularity Controls.** Because Type-2 AUROC is _≈_ 0 _._ 50 for agents lacking a Self-Model, we treat AUROC-free composites (GBI + ∆PCI) as the primary cross-architecture triangulation score and interpret AUROC gains as mechanism-specific rather than independent evidence. Accordingly, we treat the CTS _→_ L75 link as a _mechanistic consistency check_ within this synthetic setting rather than a discovery-grade predictive model; broader generalization would require additional architectures where AUROC varies continuously. 

**Unique Variance Decomposition.** Hierarchical regression (Figure 3c) revealed the distinct contributions of each layer. In hierarchical regression, predictors are added sequentially to determine how much additional variance each explains beyond what is already captured by earlier predictors. The _R_<sup>2</sup> value indicates the proportion of variance explained (ranging from 0 to 1, where 1 means perfect prediction), and ∆ _R_<sup>2</sup> indicates the unique contribution of each added predictor. • **Layer 1 (Broadcast):** GBI alone explains _∼_ 15% of the variance in OOD gap (Pearson _r ≈_ 0 _._ 39). This confirms that broadcasting capacity matters, but leaves _∼_ 85% unexplained. 

- **Layer 2 (Integration):** Adding ∆PCI yields a small but non-zero gain (∆ _R_<sup>2</sup> _≈_ 2%), bringing the total to _∼_ 17%. This does _not_ overturn the inverted absolute PCI-A ordering (Table 3); instead it reframes the question contrastively: does perturbational complexity increase _selectively_ on successful trials (“meaningful processing”) relative to failed trials (“noise complexity”)? 

- **Layer 3 (Metacognition):** Adding Type-2 AUROC yields a further gain (∆ _R_<sup>2</sup> _≈_ 19%), bringing the total to _∼_ 37%. However, as noted above, AUROC is near-constant (0.50) for all agents lacking a Self-Model, so this term primarily distinguishes B2 self-on from the rest. The key result is that **GBI +** ∆ **PCI alone explain** _∼_ **17% of variance in OOD gap** , markers that are well-defined across all architectures. 

This pattern is consistent with a hierarchical interpretation: broadcast capacity (GBI) and processing richness (∆PCI) provide the foundation, while Type-2 AUROC mainly distinguishes Self-Model agents; the robustness control in Figure 3a suggests the robustness gain is not solely mediated by _z_ self at inference. We caution against interpreting the AUROC contribution as independent evidence, given its structural confound with the Self-Model design. 

## **6 General Discussion** 

### **6.1 Summary of Findings** 

We introduced a synthetic neuro-phenomenology framework to stress-test consciousness indicators. Our experiments reveal a hierarchical functional architecture defined by both capabilities and surprising failure modes: 

**Experiment 1** showed a double dissociation in this agent family: Self-Model ablation abolishes metacognitive calibration ("knowing") while leaving first-order performance ("doing") largely intact. 

**Experiment 2** provides evidence that workspace capacity is causally necessary for information access within this setup ( _n_ = 20 seeds; full vs. half capacity: _p <_ 10<sup>_−_4</sup> , _g_ = 1 _._ 65; B1 vs. A0/A1: _p <_ 10<sup>_−_9</sup> , _g >_ 3), and reveals a sharp discontinuity at the complete workspace lesion (bus-off) across the tested discrete capacity settings. When the workspace is fully lesioned (bus-off), the access-related dynamics collapse entirely; with _n_ = 20 seeds and discrete capacity levels, we treat this as a qualitative regime contrast rather than a precisely estimated threshold. 

**Experiment 3** revealed the **broadcast-amplification** effect: the global workspace broadcasts information but amplifies noise, creating extreme fragility. B2 agents remain robust in the same perturbation regime (including in a Self-Model-off / workspace-read control), yielding a **noise-attenuation** pattern relative to B1. Experiment 3 also produced an explicit negative result for a naive IIT/PCI-style complexity proxy: raw PCI-A is inverted under the workspace bottleneck, and ∆PCI contributes only modest unique variance. 

### **6.2 Indicators vs. Pseudo-Consciousness** 

Our agents are not conscious; they are reference implementations of theories. The fact that B2 passes HOT-style Self-Model tests and B1 passes GWT tests without “feeling” anything highlights the risk 

20 

of pseudo-consciousness. However, the _functional_ properties revealed (especially the robustness of the B2 family under latent noise perturbations) suggest that these architectural features provide tangible evolutionary advantages beyond mere “inner light.” 

### **6.3 Hierarchies of Robustness and their Limits** 

The dissociation between B1 (broadcast-amplification) and B2 (noise-attenuation) challenges the assumption that broadcasting equals robustness. The global workspace amplifies signals, but without a higher-order monitor, it also amplifies noise. This suggests that GWT and Self-Model mechanisms co-evolved: workspace for rapid dissemination, Self-Model for quality control. 

However, the Self-Model is not a "homunculus" that cares about truth; it is a mechanism optimized for reward. This implies that introspective access is not an automatic byproduct of having a Self-Model; it emerges from the architectural constraint that forces behavior to be mediated by the compressed self-representation. 

### **6.4 A Constraint on PCI-Style Transfer to Engineered Agents** 

The inversion of raw PCI-A under the workspace bottleneck (Table 3) is one of the most consequential findings for the IIT community. Naive transfer of PCI-style measures (where “more integrated” architectures are expected to show higher perturbation-evoked trajectory complexity) fails in our engineered agents. This is not a methodological nuisance but a genuine empirical constraint: in systems with shared bottlenecks and normalization, tighter coupling can _reduce_ apparent complexity by forcing dynamics onto lower-dimensional manifolds and increasing redundancy across channels. Meanwhile, unstructured failure dynamics in less-organized systems can inflate Lempel–Ziv complexity without reflecting meaningful integration. 

This result does not refute PCI or IIT as applied to biological systems, where the measure was designed for spatiotemporal complexity across many channels following TMS perturbations in a brain with rich spontaneous activity. Rather, it cautions that absolute algorithmic complexity of a latent trajectory is not architecture-invariant when moved from biological cortex to task-trained artificial agents. Future work on AI consciousness assessment should explicitly validate which perturbation and readout choices recover IIT-aligned monotonicities before treating PCI-style proxies as universal integration measures. 

### **6.5 Implications for AI Assessment** 

Our results support a triangulation approach to AI consciousness assessment: no single marker is sufficient, and different markers can fail in different ways. In our synthetic setting, a reduced composite of cross-architecture markers (GBI + ∆PCI) predicts robustness, while metacognitive calibration (Type-2 AUROC) provides additional diagnostic power primarily _within_ Self-Model agents. This avoids treating AUROC as a universal continuous predictor in a regime where it is near-constant for non–Self-Model architectures. The core functional lesson remains: a system that ignites and broadcasts without quality control can be brittle (B1), whereas a system that filters and monitors its own broadcast stream is robust (B2). 

This has practical implications for AI safety and alignment. An AI system that lacks metacognitive calibration cannot accurately report its own uncertainty, making it difficult for human operators to know when to trust its outputs. Our results suggest that metacognitive capacity is not merely a philosophical curiosity but a functional requirement for reliable AI systems. Future assessments should prioritize such multi-theory triangulation over the search for single canonical indicators, asking not just “does this system broadcast information?” but also “does this system know what it knows?” 

### **6.6 Limitations and Future Work** 

Several limitations should be noted. First, we report statistics across _n_ = 20 training seeds per condition for the main comparisons in Experiments 1–3 (seed as the unit of analysis). Some targeted sweeps and attribution controls are pilots ( _n_ = 5 seeds) and should be interpreted accordingly. This sample size is sufficient to demonstrate large qualitative regime changes, but it remains underpowered for moderate effects and yields uncertainty around estimated thresholds; wide intervals in intermediate regimes (e.g., reduced capacity) reflect genuine seed-to-seed variability rather than mere measurement noise. We did not run a prospective power analysis, and we treat quantitative effect sizes and estimated thresholds as exploratory proof-of-concept results within this specific architecture family and task suite. 

21 

Second, our IIT-adjacent complexity probe produced an explicit negative result for a naive PCI-style transfer prediction: raw PCI-A was inverted for workspace agents (Table 3). We argue this inversion is informative rather than embarrassing: in engineered bottlenecked systems, tighter coupling and organization can reduce compressibility-based trajectory complexity, while unstructured failure dynamics can inflate it. While ∆PCI provides a modest contrastive “selective complexity” signal, it remains a heuristic diagnostic (not a direct test of Φ) whose behavior depends on how failure/noise contributes to trajectories. Future work should implement more direct approximations to Φ and/or alternative whole-vs-parts integration measures that are better matched to software agents, and should explicitly test which perturbation and readout choices recover the intended IIT-aligned monotonicities. 

Third, our tasks were relatively simple gridworlds with discrete actions and limited state spaces. The broadcast-amplification / noise-attenuation distinction may manifest differently in richer, continuouscontrol environments where noise can accumulate over longer time horizons. 

**Denoising attribution controls (scope).** We include HOT-only and BC-only compressor controls (Figure 4) to tighten attribution for the Experiment 3 robustness result. However, these controls were run as a pilot ( _n_ = 5 seeds) and span a limited compressor family (linear projection, small MLP, fixed random projection). Some compressor baselines also underperform on baseline accuracy, which limits the interpretability of their robustness thresholds. Future work should expand these attribution controls (more seeds; parameter-matched variants; additional bottleneck placements; and stronger learned compressors such as autoencoder-style reconstruction objectives) to test whether conclusions remain stable under broader architectural variation. 

Fourth, our agents are trained via behavior cloning from an expert oracle, and Experiment 1 includes an explicit auxiliary loss supervising the confidence head. This raises a potential concern that the Self-Model could merely learn to predict the oracle’s behavior rather than monitor the agent’s own epistemic state. Two clarifications are important. (i) The oracle is used only to generate training targets; it is never consulted at inference, and all reported effects are measured in autonomous rollouts of trained agents under _post-training_ perturbations (lesions, capacity reduction, and latent workspace noise) that are out-of-distribution relative to the demonstrations. (ii) The metacognitive supervision target is defined by the agent’s own intended report decision being correct (argmax of the agent logits compared to the oracle-provided ground-truth label at that step). Thus, the Self-Model is trained to answer “will _my_ current decision be correct given my internal state?” rather than to predict whether the oracle would be correct. Nevertheless, reinforcement learning can interact with the same architectures in qualitatively different ways (exploration, credit assignment, and stability), and establishing whether comparable dissociations emerge under RL (particularly whether calibrated metacognition can be learned from reward alone without labeled correctness) remains an open and important direction for future work. 

Finally, our agents are not conscious in any phenomenological sense; they are reference implementations of theories. The fact that B2 passes HOT tests without “feeling” anything underscores the gap between functional indicators and subjective experience. However, we argue that functional validation is a necessary (if not sufficient) step toward understanding consciousness: if a proposed mechanism does not produce the predicted functional consequences even in a simplified synthetic system, it is unlikely to be the correct account of the biological phenomenon. 

Future work will investigate how these architectural components interact under greater temporal conflict, test whether the hierarchical relationship between broadcast and metacognition generalizes to language models and other modern AI architectures, and explore mechanisms for maintaining metacognitive stability without explicit supervision. Ultimately, the goal is to establish whether the triad of broadcast, integration, and metacognition serves as a robust predictor of general intelligence and adaptability across diverse domains. 

## **References** 

- Michael L. Anderson and Tim Oates. The metacognitive loop I: Enhancing reinforcement learning with metacognitive monitoring and control. _Journal of Artificial Intelligence Research_ , 68:349–391, 2020. doi: 10.1613/jair.1.12205. Demonstrates that metacognitive monitoring improves perturbation tolerance and adaptation in RL agents. 

- Alessio Ansuini, Alessandro Laio, Jakob H. Macke, and Davide Zoccolan. Intrinsic dimension of data representations in deep neural networks. In _Advances in Neural Information Processing Systems_ , volume 32, 2019. URL `https://proceedings.neurips.cc/paper/2019/hash/ cfcce0621b49c983991ead4c3d4d3b6b-Abstract.html` . Shows that deep network representations lie 

22 

on lower-dimensional manifolds, with intrinsic dimensionality decreasing in later layers as task-irrelevant variance is compressed out. 

- Bernard J. Baars. _A Cognitive Theory of Consciousness_ . Cambridge University Press, Cambridge, 1988. Introduces Global Workspace Theory (GWT), proposing that consciousness arises from a global workspace that broadcasts information to multiple specialized processors. 

- Yoshua Bengio. The consciousness prior. _arXiv preprint arXiv:1709.08568_ , 2017. URL `https://arxiv. org/abs/1709.08568` . Proposes that attention and consciousness-like mechanisms (the "consciousness prior") can improve generalization in AI. 

- Adenauer G. Casali, Olivia Gosseries, Mario Rosanova, Melanie Boly, Simone Sarasso, Karina R. Casali, Silvia Casarotto, Marie-Aurélie Bruno, Steven Laureys, Giulio Tononi, and Marcello Massimini. A theoretically based index of consciousness independent of sensory processing and behavior. _Science Translational Medicine_ , 5(198):198ra105, 2013. doi: 10.1126/scitranslmed.3006294. Introduces the Perturbational Complexity Index (PCI) as a measure of consciousness that combines integration and differentiation. 

- Maxime Chevalier-Boisvert, Lucas Willems, and Suman Pal. Minimalistic gridworld environment for OpenAI gym. In _GitHub repository_ , 2018. URL `https://github.com/Farama-Foundation/Minigrid` . MiniGrid: A minimalistic gridworld environment for RL research. 

- Nelson Cowan. The magical number 4 in short-term memory: A reconsideration of mental storage capacity. _Behavioral and brain sciences_ , 24(1):87–114, 2001. 

- Stanislas Dehaene. _Consciousness and the Brain: Deciphering How the Brain Codes Our Thoughts_ . Viking, New York, 2014. 

- Stanislas Dehaene and Jean-Pierre Changeux. Experimental and theoretical approaches to conscious processing. _Neuron_ , 70(2):200–227, 2011. doi: 10.1016/j.neuron.2011.03.018. Reviews the Global Neuronal Workspace theory and its empirical support, including ignition dynamics and all-or-none conscious access. 

- Stanislas Dehaene, Jean-Pierre Changeux, Lionel Naccache, Jérôme Sackur, and Claire Sergent. Conscious, preconscious, and subliminal processing: a testable taxonomy. _Trends in cognitive sciences_ , 10(5): 204–211, 2006. 

- Stephen M. Fleming. Metacognition and confidence: A review and synthesis. _Annual Review of Psychology_ , 75:241–268, 2024. doi: 10.1146/annurev-psych-022423-032425. Comprehensive review synthesizing metacognition research across psychology and neuroscience, proposing hierarchical frameworks for confidence computation. 

- Stephen M. Fleming, Rimona S. Weil, Zoltan Nagy, Raymond J. Dolan, and Geraint Rees. Relating introspective accuracy to individual differences in brain structure. _Science_ , 329(5998):1541–1543, 2010. doi: 10.1126/science.1191883. Links metacognitive accuracy (Type-2 sensitivity) to anterior prefrontal cortex structure. 

- Yonatan Geifman and Ran El-Yaniv. Selective classification for deep neural networks. In _Advances in Neural Information Processing Systems_ , 2017. URL `https://proceedings.neurips.cc/paper/2017/ hash/4a8423d5d3a1a2a1b8c0d3e6f5d5a1d0-Abstract.html` . 

- Anirudh Goyal, Aniket Didolkar, Alex Lamb, Kartikeya Badola, Nan Rosemary Ke, Nasim Rahaman, Jonathan Binas, Charles Blundell, Michael Mozer, and Yoshua Bengio. Coordination among neural modules through a shared global workspace. In _International Conference on Learning Representations_ , 2022. URL `https://openreview.net/forum?id=XzTt0J7yB` . Implements a GNW-inspired architecture in deep learning where modules communicate via a shared bottleneck. 

- Chuan Guo, Geoff Pleiss, Yu Sun, and Kilian Q. Weinberger. On calibration of modern neural networks. In _International Conference on Machine Learning_ , 2017. URL `https://proceedings.mlr.press/ v70/guo17a.html` . 

- Dan Hendrycks and Thomas Dietterich. Benchmarking neural network robustness to common corruptions and perturbations. In _International Conference on Learning Representations_ , 2019. URL `https: //arxiv.org/abs/1903.12261` . 

23 

- Diederik P. Kingma and Jimmy Ba. Adam: A method for stochastic optimization. _arXiv preprint arXiv:1412.6980_ , 2014. URL `https://arxiv.org/abs/1412.6980` . The Adam optimizer, a standard algorithm for training deep neural networks via gradient descent. 

- Hakwan Lau and David Rosenthal. Empirical support for higher-order theories of conscious awareness. _Trends in Cognitive Sciences_ , 15(8):365–373, 2011. doi: 10.1016/j.tics.2011.05.009. Reviews empirical evidence supporting higher-order theories, including neuroimaging studies showing prefrontal involvement in conscious awareness. 

- Steven J Luck and Edward K Vogel. The capacity of visual working memory for features and conjunctions. _Nature_ , 390(6657):279–281, 1997. 

- Saeed Mahloujifar, Mohammad Mahmoody, and Vitaly Shmatikov. The curse of concentration in robust learning: Evasion and poisoning attacks from concentration of measure. In _Advances in Neural Information Processing Systems_ , 2019. URL `https://proceedings.neurips.cc/paper/2019/hash/ 6b180037abbebea991d8b1232f8a8ca9-Abstract.html` . 

- George A. Mashour, Pieter Roelfsema, Jean-Pierre Changeux, and Stanislas Dehaene. Conscious processing and the global neuronal workspace hypothesis. _Neuron_ , 105(5):776–798, 2020. doi: 10.1016/j.neuron. 2020.01.026. Comprehensive review of GNW theory after 30 years, including updates on ignition, broadcasting, and implications for anesthesia and disorders of consciousness. 

- Masafumi Oizumi, Larissa Albantakis, and Giulio Tononi. From the phenomenology to the mechanisms of consciousness: integrated information theory 3.0. _PLoS Computational Biology_ , 10(5):e1003588, 2014. doi: 10.1371/journal.pcbi.1003588. IIT 3.0 formulation with updated axioms and postulates. 

- Navindra Persaud, Peter McLeod, and Alan Cowey. Post-decision wagering objectively measures awareness. _Nature Neuroscience_ , 10(2):257–261, 2007. doi: 10.1038/nn1840. Introduces post-decision wagering as an objective measure of conscious awareness, demonstrating its utility in blindsight and other conditions. 

- Roberta Raileanu and Rob Fergus. Automatic discovery of auxiliary tasks in reinforcement learning. In _International Conference on Machine Learning_ , 2020. URL `https://proceedings.mlr.press/v119/ raileanu20a.html` . 

- David M. Rosenthal. _Consciousness and Mind_ . Oxford University Press, Oxford, 2005. Develops the Higher-Order Thought (HOT) theory of consciousness, arguing that a mental state is conscious when accompanied by a suitable higher-order thought about that state. 

- Nahuel Salem-Garcia, Stefano Palminteri, and Maël Lebreton. Linking confidence biases to reinforcementlearning processes. _Psychological Review_ , 130(4):1017–1043, 2023. doi: 10.1037/rev0000424. Shows that confidence biases interact with and shape RL dynamics, suggesting metacognition is integral to learning rather than a post-hoc evaluation. 

- Ravid Shwartz-Ziv and Naftali Tishby. Opening the black box of deep neural networks via information. _arXiv preprint arXiv:1703.00810_ , 2017. URL `https://arxiv.org/abs/1703.00810` . Analyzes deep networks through information-theoretic lens, showing that training involves compression of input information while preserving task-relevant signal. 

- Nitish Srivastava, Geoffrey Hinton, Alex Krizhevsky, Ilya Sutskever, and Ruslan Salakhutdinov. Dropout: A simple way to prevent neural networks from overfitting. _Journal of Machine Learning Research_ , 15: 1929–1958, 2014. URL `https://jmlr.org/papers/v15/srivastava14a.html` . 

- Christian Szegedy, Wojciech Zaremba, Ilya Sutskever, Joan Bruna, Dumitru Erhan, Ian Goodfellow, and Rob Fergus. Intriguing properties of neural networks. In _International Conference on Learning Representations_ , 2014. URL `https://arxiv.org/abs/1312.6199` . 

- Giulio Tononi. An information integration theory of consciousness. _BMC Neuroscience_ , 5(1):42, 2004. doi: 10.1186/1471-2202-5-42. Introduces Integrated Information Theory (IIT), proposing that consciousness corresponds to integrated information (Phi). 

- Rufin VanRullen, Leila Reddy, and Christof Koch. A deep learning approach to the neural correlates of consciousness. _Trends in Cognitive Sciences_ , 2021. Attention-gated/global-workspace-inspired deep learning discussion (manuscript-related work). 

24 

Lawrence Weiskrantz. _Blindsight: A case study and implications_ . Oxford University Press, 1986. 

- Andrew I. Wilterson and Michael S. A. Graziano. The attention schema theory in a neural network agent: Controlling attention without consciousness. _Proceedings of the National Academy of Sciences_ , 118 (33):e2102421118, 2021. doi: 10.1073/pnas.2102421118. Computational implementation of Attention Schema Theory. 

25 

