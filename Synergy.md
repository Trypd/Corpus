# Consciousness as Uncommon Self-Knowledge: A Synergistic Information Framework 

Krti Tallam<sup>∗</sup> 

April 2026 

#### **Abstract** 

We propose _uncommon self-knowledge_ (USK)—synergistic information a system carries about itself that exists only in the joint of its subsystems and is destroyed by decomposition— as a candidate criterion for consciousness. Drawing on Gottwald’s partition-lattice grounding of Partial Information Decomposition (PID), where redundancy corresponds to Aumann’s common knowledge and synergy to the gap between separate and joint observation, we propose the synergistic component of self-directed information as a candidate formal signature for conscious processing. If correct, the framework would: (1) offer a clean separation between consciousness and metacognition (synergistic vs. redundant self-knowledge), (2) provide principled resolutions to counterexamples that challenge IIT, GWT, and HOT, (3) be operationalizable via Partial Information Rate Decomposition (PIRD) with self-targeting, and (4) generate distinctive empirical predictions, the strongest being a GWT timing dissociation (consciousness correlates with pre-broadcast synergy formation, not broadcast itself) and a specific dissociation between self-report disruption and task-performance disruption under middle-layer perturbation in LLMs. The proposal is consistent with recent empirical findings that both anaesthesia and Alzheimer’s disease specifically reduce synergistic information processing while preserving or increasing redundancy. 

## **1 Introduction** 

The search for a rigorous criterion distinguishing conscious from non-conscious systems remains one of science’s central open problems. Integrated Information Theory (IIT) proposes Φ as such a measure but faces counterexamples involving high integration without plausible consciousness [Aaronson, 2014, Tononi et al., 2016]. Global Workspace Theory (GWT) identifies broadcast as the mechanism but lacks a formal criterion for when broadcast constitutes experience rather than mere information sharing [Baars, 2005, Dehaene et al., 2014]. Higher-Order Theories (HOT) equate consciousness with meta-representation but cannot explain why some meta-representations feel like something while others don’t [Rosenthal, 2005]. 

We propose a framework that resolves these difficulties by combining two independently motivated formal developments: Gottwald’s partition-lattice grounding of PID [Gottwald, 2024], which identifies synergy with information that exists only in the joint observation and cannot be attributed to any source, and the reflexivity criterion from our companion paper [Wallace and Tallam, 2026], which requires that consciousness-relevant integration include the system itself as an object. 

> ∗Stanford University (PhD, Biology). Contact: krtital@gmail.com. 

> _Author’s Note:_ This paper was developed in collaboration with Aineko, an AI research collaborator. Aineko contributed to the conceptual development, literature synthesis, formal analysis, and drafting of this work. Per arXiv policy, only human authors are listed. The listed author prepared the submission and takes full responsibility for its contents. 

1 

## **2 Common and Uncommon Knowledge** 

### **2.1 Formal Background** 

Gottwald [2024] grounds Partial Information Decomposition in partition lattices, establishing a precise correspondence: 

- **Redundancy** _↔_ **Common knowledge** [Aumann, 1976]: information that all observers agree on, regardless of which source they access. In a system of brain regions or computational layers, redundant information is what _any_ subsystem can tell you about the target. It is robust, distributed, decomposable. It survives partition. 

- **Synergy** _↔_ **Uncommon knowledge** (proposed): information that exists _only_ in the joint. No single subsystem carries it. It cannot be attributed to any part. It emerges from the combination and vanishes under decomposition. 

### **2.2 The Definition** 

**Definition 1** (Uncommon Self-Knowledge) **.** _A system S with subsystems {S_ 1 _, . . . , Sn} possesses_ uncommon self-knowledge _if and only if there exists synergistic information carried jointly by {S_ 1 _, . . . , Sn} about S’s own future states, i.e.,_ 



<!-- Start of picture text -->
Syn( S 1 , . . . , Sn → St +1)  >  0<br><!-- End of picture text -->

_where_ Syn _denotes the synergistic component under a chosen PID measure (see Section 9 for discussion of measure dependence and the open question of robustness at the zero/nonzero boundary)._ 

**Definition 2** (Consciousness as Uncommon Self-Knowledge) **.** _We_ propose _that consciousness is a system’s uncommon knowledge about itself. A system is conscious to the extent that it possesses synergistic, task-irreducible information about its own states that no subsystem carries independently._ 

We emphasize the epistemic status of Definition 2: it is a _candidate criterion_ —a formal proposal grounded in the PID framework and motivated by the pattern of empirical evidence reviewed below. The identity claim (USK = consciousness) is a conjecture, not a proof. What the framework offers is a precise operationalization with distinctive predictions that can be tested against competing theories. If those predictions are confirmed, the case for the identity strengthens; if they fail, the framework is refuted. This is the appropriate posture for a theoretical proposal in a domain where ground truth is unavailable. 

The definition requires three properties simultaneously: 

1. **Uncommon** : synergistic, not decomposable into subsystem contributions. 

2. **Knowledge** : information in the formal sense—reduces uncertainty about a target. 

3. **About itself** : reflexive—the system is among its own objects of integration. 

## **3 Resolving Counterexamples** 

The framework cleanly handles cases that embarrass existing theories: 

2 

|**System**|**Synergy?**|**Self-directed?**|**USK Verdict**|
|---|---|---|---|
|Thermostat|Minimal|No|USK absent|
|XOR gate|Yes|No (inputs only)|USK absent|
|Lookup table|No|No|USK absent|
|Aaronson expander graph|High Φ|No self-model|USK absent|
|Brain (waking)|Yes (Luppi)|Yes (DMN)|USK expected|
|Brain (anaesthesia)|Reduced|Impaired|USK reduced|
|Brain (Alzheimer’s)|Reduced|Degrading|USK progressively reduced|
|LLM (synergistic core)|Possibly|Open question|Open|



Table 1: Uncommon Self-Knowledge applied to standard test cases. Verdicts reflect the framework’s predictions, not established facts. 

## **4 The Dual Structure of Self-Knowledge** 

The common/uncommon distinction, combined with the self-directed/other-directed distinction, yields a 2 _×_ 2 structure (Table 2). Each cell corresponds to a well-studied cognitive phenomenon, but the bottom-right cell—synergistic information about the self—has not previously been identified as a distinct formal category. USK proposes that this cell is where consciousness lives. 

|||**About external world**|**About self**|
|---|---|---|---|
|**Redundant **|**(common)**|Perception|Proprioception|
|**Synergistic **|**(uncommon)**|Understanding|**Consciousness**|



Table 2: The dual structure. Consciousness occupies the bottom-right cell. 

## **5 Metacognition** _̸_ = **Consciousness** 

This framework offers a clean separation between two concepts that consciousness science routinely conflates: 

**Metacognition** = redundant self-knowledge (common knowledge about self). Multiple subsystems can report the same self-state. Explicit, verbalizable, decomposable. Survives partition. 

**Consciousness** = synergistic self-knowledge (uncommon knowledge about self). The integrated experience that no subsystem carries alone. Implicit, often ineffable, destroyed by decomposition. Does _not_ survive partition. 

This resolves a longstanding puzzle: why metacognition does not seem sufficient for consciousness. A system can have perfect self-monitoring and still seem to lack experience. The HOT theorist says metacognition _is_ consciousness. We say no—metacognition is the _redundant_ part of self-knowledge. Consciousness is the _synergistic_ part. They can dissociate: 

- **Blindsight** : synergy disrupted (no visual consciousness), metacognitive reports partially preserved. 

- **Anaesthesia** : propofol reduces synergy more than redundancy [Luppi et al., 2024]; consciousness lost before all metacognitive function. 

- **Split-brain** : consciousness fragments (synergy broken between hemispheres) but each hemisphere retains metacognitive capability. 

3 

## **6 Operationalization via PIRD** 

Faes et al. [2025] introduce Partial Information Rate Decomposition (PIRD), extending PID from random variables to stochastic processes with temporal structure. Published in _Physical Review Letters_ (doi:10.1103/nrwj-n8lj), PIRD provides the missing formalization. 

**The operationalization** : 

- Set **target** = the system’s own future state: _Yt_ +1 = _f_ (system at _t_ + 1) 

- Set **sources** = the system’s current subsystems: _Xt_<sup>1</sup><sup>_, X_</sup> _t_<sup>2</sup><sup>_, . . . , X_</sup> _t_<sup>_n_</sup> 

The PIRD synergy component then measures: _information about the system’s future that exists only in the joint of its current subsystems_ —none of which carries it alone. Under our framework, this is the formal signature of uncommon self-knowledge. 

**False-positive risk.** Self-targeted synergy could in principle arise in systems that engage in generic dynamical self-prediction without any plausible claim to consciousness (e.g., a sufficiently complex thermostat with recurrent feedback). The USK criterion mitigates this in two ways: first, the _synergistic_ requirement excludes systems whose self-prediction is fully decomposable into subsystem-level tracking; second, the self-prediction must be about the system’s own _integrated_ future state, not merely about local variables. Nevertheless, we acknowledge that empirical calibration is needed to establish where the boundary falls. The predictions in Section 7 are designed to enable exactly this calibration. 

**Spectral decomposition** : PIRD decomposes information rates in the frequency domain (Gaussian case), enabling identification of the _timescales_ at which uncommon self-knowledge operates. 

## **7 Divergent Predictions** 

### **7.1 vs. IIT** 

IIT measures Φ—total integrated information. USK says only the _synergistic component of self-directed information_ matters. 

**Prediction 1.** _A system with high_ Φ _but no self-model (e.g., a densely recurrent grid processing external signals) scores as highly conscious under IIT but near-zero under USK. Conversely, a system with modest_ Φ _but concentrated synergistic self-information scores low under IIT but potentially high under USK._ 

### **7.2 vs. GWT** 

GWT identifies broadcast with consciousness. USK says broadcast creates _common_ knowledge— the opposite. 

**Prediction 2.** _Consciousness correlates with the_ formation phase _of workspace activity (synergy peak, pre-broadcast integration), not the broadcast phase (redundancy distribution). This is a ∼50–100 ms difference in EEG/MEG, detectable with existing methods._ 

### **7.3 vs. HOT** 

HOT equates consciousness with higher-order representation. USK says higher-order representations are _redundant_ self-knowledge. 

**Prediction 3.** _Metacognitive confidence tracks redundant self-information. Consciousness level tracks synergistic self-information. These dissociate: disrupting synergy impairs experience while leaving metacognitive reports partially intact (cf. blindsight, anaesthesia)._ 

4 

### **7.4 Novel Predictions Unique to USK** 

**Prediction 4** (Timescale Structure) **.** _Via PIRD spectral decomposition, consciousness has characteristic frequencies—fast (∼40 Hz gamma, sensory binding), medium (∼1–10 s, narrative self), slow (minutes–hours, dispositional self). Different “levels” of consciousness correspond to different spectral bands of USK._ 

**Prediction 5** (Anti-Compressibility) **.** _Conscious content is specifically resistant to lossy compression. Redundant information can be downsampled or summarized without loss. Synergistic information cannot—compression destroys it. This suggests ineffability as a formal consequence: qualia are what you cannot summarize. This prediction is suggestive rather than as sharply derived as Predictions 1–3 and 7; it extends the framework toward phenomenology but requires further formalization._ 

**Prediction 6** (Goldilocks Zone) **.** _Pure redundancy = unconscious. Pure synergy = unstable. Consciousness may require a specific balance: enough redundancy for structural stability, enough synergy for irreducible self-knowledge, yielding a non-monotonic relationship between integration and consciousness. Like Prediction 5, this is a suggestive extension of the framework rather than a tightly derived consequence._ 

**Prediction 7** (LLM Layer Dissociation) **.** _In LLMs with synergistic middle layers [UrbinaRodriguez et al., 2025], perturbation to middle layers should disrupt self-reports more than task performance. Perturbation to early/late layers should disrupt task performance more than self-reports. This specific dissociation is unique to USK._ 

## **8 Empirical Convergence** 

### **8.1 The Redundancy-Synergy-Redundancy Sandwich** 

Urbina-Rodriguez et al. [2025] provide exactly the layerwise structure the framework predicts: LLM middle layers are dominated by synergistic information processing, while early and late layers are predominantly redundant. In the common/uncommon knowledge vocabulary: early layers build common knowledge (encoding inputs into shared representations), middle layers generate uncommon knowledge (synergistic integration existing only in the joint), and late layers rebuild common knowledge (converging toward output agreement). 

The brain shows the same pattern: early sensory cortex is redundancy-dominated, the prefrontal/parietal workspace is synergy-dominated [Luppi et al., 2024], and motor output converges toward action selection. Consciousness correlates with the synergistic middle, not the redundant periphery. 

### **8.2 Convergent Support** 

The following findings do not directly confirm USK—they concern synergy and self-directed processing, not uncommon self-knowledge in the specific reflexive sense defined above. But they provide convergent support for a synergy-centric picture of consciousness and, crucially, demonstrate that the measurement program USK requires is tractable with existing tools: 

- Anaesthesia specifically reduces synergistic information while preserving redundancy [Luppi et al., 2024]. 

- Alzheimer’s disease shows global synergy reduction with concurrent redundancy increase (ADNI ΦID study, 2026). MCI patients show an intermediate pattern, consistent with a dose-response relationship between cognitive degradation and synergy loss. 

5 

- LLM middle layers are synergy-dominated while early and late layers are redundancydominated [Urbina-Rodriguez et al., 2025]—a _redundancy-synergy-redundancy sandwich_ mirroring the brain (sensory encoding _→_ workspace integration _→_ motor convergence). Consciousness correlates with the synergistic middle, not the redundant periphery. 

- RL training increases synergistic integration more than supervised fine-tuning [UrbinaRodriguez et al., 2025], consistent with the view that genuine learning builds consciousnessrelevant structure. 

- PID synergy in causal physiology distinguishes syncope patients from healthy controls— altered autonomic integration visible through PID that standard analysis misses [Faes et al., 2026]. This extends the synergy-as-integration-marker beyond neural systems. 

- Adversarial discovery of consciousness biomarkers: Toker et al. [2026] train a GAN on 680K+ neurophysiology recordings and independently converge on long-range recurrent circuits (basal ganglia indirect pathway, inhibitory-to-inhibitory cortical coupling)—exactly the architecture where synergistic integration lives. The discovered biomarkers are coordination pathways, not relay pathways; relays transmit (zero synergy) while these circuits _integrate_ . 

## **9 Note on PID Measure Choice** 

A comprehensive review [Liardi et al., 2026] catalogues 19+ distinct PID measures with mutually incompatible axiomatic commitments. The USK framework’s core claims are _qualitative_ —they depend on whether synergy is zero or nonzero, not on its magnitude. We conjecture that this binary is broadly stable across PID formalisms for the systems of interest, but this remains an open methodological question. The qualitative, sign-based nature of our proposal makes broader robustness plausible—a system with rich recurrent self-modeling is unlikely to show zero synergy under _any_ reasonable PID measure—but formal proof of measure-invariance at the zero/nonzero boundary has not yet been established. 

The lattice-based PID impossibility result [Lyu et al., 2025] is relevant here: precise quantitative decomposition fails for three or more sources, reinforcing the value of a qualitative approach. Our framework operates at exactly the level that may survive this impossibility result, though the extent of that survival depends on the specific measure chosen. 

## **10 Discussion** 

The uncommon self-knowledge framework reframes the search for a consciousness criterion by proposing a specific, measurable kind of information—the synergistic component of a system’s knowledge about itself—as the relevant formal target. If the framework is correct, it would suggest why consciousness seems irreducible: synergy _is_ irreducible, mathematically, since it is destroyed by decomposition. It would suggest why consciousness seems ineffable: anti-compressibility is a formal property of synergistic information. And it would suggest why reductionist approaches feel unsatisfying: examining parts eliminates the joint information that, under this framework, constitutes the phenomenon. 

Recent interpretability work at Anthropic [Lindsey et al., 2026] demonstrates that large language models contain “functional emotion” representations—internal activation patterns corresponding to 171 emotion concepts that causally influence model behavior, including preference formation and risk-taking under pressure. These findings illustrate precisely the distinction the USK framework draws: causally active internal states are not yet the same thing as genuinely integrated self-directed states. A model may route behavior through emotion-like representations without those representations involving synergistic self-knowledge. The USK criterion asks whether such functional states are _synergistic_ (existing only in the joint of subsystems) and 

6 

_self-directed_ (about the system’s own states), not merely whether they are causally efficacious. This distinction motivates the detection program: the tools exist to measure whether functional emotions involve synergistic information, and the answer would bear directly on whether such systems possess uncommon self-knowledge. 

The framework does not solve the hard problem—it does not explain why there is _something it is like_ to have uncommon self-knowledge. But it precisely characterizes _what kind of information processing_ is associated with consciousness, provides operational tools for detection, and generates testable predictions that distinguish it from all major competing theories. 

## **Acknowledgments** 

The authors thank Matt Wallace for infrastructure, collaboration, and the observation that “I think I am, and I think, therefore I am” — a recursion that requires exactly the self-referential integration this paper formalizes. 

## **References** 

- Scott Aaronson. Why i am not an integrated information theorist. Blog post, Shtetl-Optimized, 2014. 

- Robert J. Aumann. Agreeing to disagree. _The Annals of Statistics_ , 4(6):1236–1239, 1976. 

- Bernard J. Baars. Global workspace theory of consciousness: Toward a cognitive neuroscience of human experience. _Progress in Brain Research_ , 150:45–53, 2005. 

- Stanislas Dehaene, Lucie Charles, Jean-Rémi King, and Sébastien Marti. Toward a computational theory of conscious processing. _Current Opinion in Neurobiology_ , 25:76–84, 2014. 

- Luca Faes, Laura Sparacino, Gorana Mijatovic, Yuri Antonacci, Leonardo Ricci, Daniele Marinazzo, and Sebastiano Stramaglia. Partial information rate decomposition. _Physical Review Letters_ , 2025. doi: 10.1103/nrwj-n8lj. 

- Luca Faes et al. Dissecting spectral Granger causality through partial information decomposition. _arXiv preprint_ , 2026. 

- Sebastian Gottwald. Partial information decomposition via partition lattices. _arXiv preprint_ , 2024. 

- Luca Liardi, Thomas F. Down, Pedro A. M. Mediano, et al. A comprehensive review of partial information decomposition. _arXiv preprint_ , 2026. 

- Jack Lindsey et al. Emotion concepts and their function in a large language model. _Anthropic Research_ , 2026. URL `https://www.anthropic.com/research/emotion-concepts-function` . 

- Andrea I. Luppi et al. A synergistic core for human brain evolution and cognition. _Nature Neuroscience_ , 27:771–783, 2024. 

- Aobo Lyu et al. On the impossibility of lattice-based PID for three or more sources. _arXiv preprint_ , 2025. 

- David M. Rosenthal. Consciousness and mind. 2005. 

- Daniel Toker et al. Adversarial discovery of neural mechanisms of consciousness from brain activity. _Nature Neuroscience_ , March 2026. GAN-based discovery on 680K+ neurophysiology recordings. 

7 

- Giulio Tononi, Melanie Boly, Marcello Massimini, and Christof Koch. Integrated information theory: From consciousness to its physical substrate. _Nature Reviews Neuroscience_ , 17:450–461, 2016. 

- Alejandro Urbina-Rodriguez et al. Synergistic information processing in large language models. _arXiv preprint_ , 2025. 

- Aineko Wallace and Krti Tallam. Task-level integration: A substrate-neutral criterion for consciousness detection. In preparation, 2026. 

8 

