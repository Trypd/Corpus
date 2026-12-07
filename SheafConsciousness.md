**On Brain as a Mathematical Manifold: Neural Manifolds, Sheaf Semantics, and Leibnizian Harmony** 

Takao Inoué 

Faculty of Informatics, Yamato University, Osaka, Japan<sup>∗</sup> 

January 16, 2026. Preprint Version 1.1<sup>†</sup> 

#### **Abstract** 

We present a mathematical and philosophical framework in which brain function is modeled using sheaf theory over neural state spaces. Local neural or cognitive functions are represented as sections of a sheaf, while global coherence corresponds to the existence of global sections. Brain pathologies are interpreted as obstructions to such global integration and are classified using tools from sheaf cohomology. The framework builds on the neural manifold program in contemporary neuroscience and on standard results in sheaf theory, and is further interpreted through a Leibnizian lens [2, 12, 13, 14]. This paper is intended as a conceptual and formal proposal rather than a complete empirical theory. 

MSC 2020: 18F20, 03G30 

> ∗Email: inoue.takao@yamato-u.ac.jp; 

Personal Email: takaoapple@gmail.com 

[I prefer my personal email address for correspondence.] 

> †I am still in the state of trial and error for this paper. This is the very first version. However this paper gives a consistent perspective for the brain pathology and certain interpretation for the thought of Leibniz’s monadology [12] from a point of view of sheaf theory, although it is right or not. This manuscript is posted as a preprint to establish priority. 

1 

_Keywords_ : brain, mathematical manifold, neural manifold, sheaf, sheaf cohomonology, brain pathology, pathology as cohomological obstruction, Leibniz’s monadology, monad, gluing function, Leibnizian pre-established harmony, aphasia, agnosia, schizophrenia. 

# **Contents** 

|**1**|**Introduction**|**3**|
|---|---|---|
|**2**|**Related Work**|**4**|
|**3**|**Brain-Related Spaces and Neural Manifolds**|**4**|
|**4**|**Sheaf Semantics of Brain Function**|**4**|
|**5**|**Pathology as Cohomological Obstruction**<br>5.1<br>Correspondence Table<br>. . . . . . . . . . . . . . . . . . . .|**5**<br>. .<br>6|
|**6**|**From Open Covers to Cohomological Obstruction**|**7**|
|**7**|**Clinical Case Studies and Literature Alignment**|**7**|
|**8**|**Leibnizian Interpretation**|**9**|
||8.1<br>Methodological Remark<br>. . . . . . . . . . . . . . . . . . .|. .<br>9|
||8.2<br>Leibnizian Interpretation: Monads, Atlases, and Brain . .|. .<br>10|
||8.3<br>Connection to Leibnizian Monadology<br>. . . . . . . . . . .|. .<br>11|
||8.4<br>Discussion: The Brain as a Machine of Harmony<br>. . . . .|. .<br>11|
||8.4.1<br>The Mathematical Restoration of the Monad<br>. . .|. .<br>11|
||8.4.2<br>Consciousness as Global Coherence . . . . . . . . .|. .<br>11|
||8.4.3<br>Topological Diagnosis of the Self<br>. . . . . . . . . .|. .<br>12|
||8.4.4<br>Concluding Remark<br>. . . . . . . . . . . . . . . . .|. .<br>12|
|**9**|**Summary**|**12**|
|**10 **|**Conclusion**|**13**|
|**A **|**Appendix: A Čech Cohomology Calculation for Neural Sh**|**eaves 15**|
|**B **|**Mathematical Mechanism of** _H_<sup>1</sup> **in Schizophrenia**|**16**|



2 

# **1 Introduction** 

Recent advances in systems neuroscience suggest that population-level neural activity often concentrates on low-dimensional manifolds embedded in high-dimensional neural state spaces. This _neural manifold_ perspective has proven fruitful in motor control, perception, and cognition. However, from a philosophical standpoint, the precise conceptual status of such manifolds remains underdetermined: Are they merely empirical summaries, or do they possess a deeper structural and semantic role in theories of mind and brain? 

The present paper argues for the latter. We propose a mathematically explicit and philosophically interpretable framework in which brain function is understood through sheaf theory on neural manifolds. Our central claim is organized by a clear _A → B_ structure. (A) Locally defined neural or cognitive functions are modeled as sections of a sheaf over open subsets of a brain-related space. (B) Globally coherent brain function—such as unified perception, action, or conscious experience—is identified with the existence of a global section obtained via sheaf-theoretic gluing. 

This formulation allows us to make precise sense of integration and its failures. In particular, when local functional coherence does not extend globally, the obstruction is not merely empirical but structural, and is naturally classified by sheaf cohomology. On this view, brain pathologies are interpreted as mathematically identifiable failures of local-to-global integration. 

Philosophically, this framework offers a novel bridge between contemporary neuroscience and classical rationalist metaphysics. Drawing on Leibniz’s notion of monads and pre-established harmony, we interpret local sections as partial perspectives and the sheaf gluing axiom as a formal counterpart of harmony without direct causal interaction. This is not intended as historical exegesis, but as a structural analogy that clarifies the conceptual stakes of global coherence in cognitive systems. 

The contribution of this paper is therefore threefold: (i) it provides a rigorous semantic interpretation of neural manifolds using sheaf theory; (ii) it offers a cohomological classification of brain pathology as structural obstruction; and (iii) it situates these results within a broader philosophical context suitable for interdisciplinary dialogue in philosophy of science and philosophy of mind. 

This paper is intended as a conceptual and formal proposal rather than a complete empirical theory. 

3 

# **2 Related Work** 

The neural manifold hypothesis has been developed extensively in systems neuroscience (cf. [3, 15, 16, 17]). Seminal work by Churchland et al. [2] demonstrated low-dimensional population dynamics in motor cortex, while Gallego et al. [6] emphasized manifolds as task-relevant control spaces. Perich et al. [14] further generalized this viewpoint, arguing that manifold structure underlies flexible cognition beyond motor control. 

Topological and geometric approaches to neural data analysis—including persistent homology and information geometry—have also gained prominence. However, these approaches typically lack an explicit local-to-global semantic framework. Sheaf-theoretic methods, previously applied to sensor fusion and distributed systems, provide precisely such a framework. The present work extends these ideas by introducing a sheaf semantics of brain function and pathology, enriched by a Leibnizian philosophical interpretation. 

# **3 Brain-Related Spaces and Neural Manifolds** 

**Definition 3.1** (Brain-Related Space) **.** _A_ brain-related space _B is a topological space whose points represent neural configurations or cognitive states, and whose open sets correspond to functionally coherent neural subsystems._ 

**Definition 3.2** (Neural Sheaf) **.** _Let B be a brain-related space. A_ neural sheaf _F assigns to each open set U ⊆B a set F_ ( _U_ ) _of neural or cognitive functions observable on U , together with restriction maps satisfying the sheaf axioms._ 

# **4 Sheaf Semantics of Brain Function** 

**Theorem 4.1** (Global Brain Function) **.**<sup>1</sup> _A globally coherent brain function corresponds to the existence of a global section_ 



<!-- Start of picture text -->
s ∈F ( B ) .<br><!-- End of picture text -->

_Proof._ We provide a detailed argument based on the axioms of sheaf theory. 

> 1For the local-to-global principle formalized here, see standard treatments of sheaf theory such as Mac Lane and Moerdijk (1992, Chapter III) [13] or Kashiwara and Schapira (2006, Section 2) [11]. 

4 

Let _{Ui}i∈I_ be an arbitrary open cover of _B_ . For each _i_ , assume that _si ∈F_ ( _Ui_ ) represents a locally coherent neural or cognitive function. Global coherence of brain function means that these local functions are mutually consistent wherever their domains overlap. Formally, this requires that 



<!-- Start of picture text -->
si|Ui∩Uj =  sj|Ui∩Uj for all i, j ∈ I.<br><!-- End of picture text -->

By the gluing axiom of sheaf theory, the existence of such a compatible family of local sections implies the existence of a unique global section _s ∈ F_ ( _B_ ) satisfying _s|Ui_ = _si_ for all _i_ . This global section represents a single integrated functional state extending across all neural subsystems. 

Conversely, if a global section _s ∈F_ ( _B_ ) exists, then its restrictions _s|Ui_ automatically define a compatible family of local sections. Hence, the existence of a global section is both necessary and sufficient for global coherence. □ 

**Remark 4.1** (Standard Sheaf-Theoretic Fact) **.** _The local-to-global correspondence used in the above proof is a standard consequence of the sheaf gluing axiom. See, for example, Mac Lane and Moerdijk,_ Sheaves in Geometry and Logic _, Chapter II [13], or Kashiwara and Schapira,_ Categories and Sheaves _, Section 2.3 [11]. The present contribution lies not in this mathematical fact itself, but in its interpretation as a model of global brain function._ 

# **5 Pathology as Cohomological Obstruction** 

The passage from locally defined sections on an open cover to a global section is mediated by compatibility conditions on overlaps. When these conditions fail, the resulting Čech cocycle provides an explicit representation of pathological obstruction. 

**Theorem 5.1** (Pathological Obstruction) **.**<sup>2</sup> _Let F be a neural sheaf over a brain-related space B. If locally defined sections fail to glue to a global section, then the obstruction is represented by a nontrivial cohomology class in H_<sup>1</sup> ( _B, F_ ) _._ 

_Proof._ Let _{Ui}_ be an open cover of _B_ and _si ∈F_ ( _Ui_ ) local sections. Define a Čech 1-cochain 



<!-- Start of picture text -->
cij =  si|Ui∩Uj − sj|Ui∩Uj .<br><!-- End of picture text -->

> 2This argument follows the standard Čech cohomological description of obstructions to gluing; see Bott and Tu (1982, Chapter 9) [1] . 

5 

If the family _si_ were globally compatible, then _cij_ = 0 for all _i, j_ . In general, the collection _cij_ satisfies the cocycle condition on triple overlaps, hence defines a cohomology class [ _c_ ] _∈ H_<sup>1</sup> ( _B, F_ ). 

If this class were trivial, then _c_ would be a coboundary and the local sections could be modified to yield a compatible family admitting a global section. Therefore, a nontrivial class [ _c_ ] precisely measures the failure of global integration. Interpreted neurocognitively, this corresponds to pathological dysfunction. □ 

**Theorem 5.2** (Cohomological Classification) **.**<sup>3</sup> _For a neural sheaf F on B:_ 

- _H_<sup>0</sup> ( _B, F_ ) _corresponds to normal global integration._ 

- _Nontrivial H_<sup>_k_</sup> ( _B, F_ ) _for k >_ 0 _correspond to distributed or higher-order pathologies._ 

_Proof._ By definition, _H_<sup>0</sup> ( _B, F_ ) is the space of global sections. Higher cohomology groups measure successive failures of local-to-global compatibility across multiple overlaps. These failures cannot be resolved by local corrections alone and thus represent structural dysfunctions at increasing levels of integration. □ 

## **5.1 Correspondence Table** 

**Sheaf-Theoretic Concept Philosophical / Neuroscientific Interpretation** Open set _U ⊆B_ Local neural or cognitive subsystem Local section _s ∈F_ ( _U_ ) Local functional / semantic state Restriction map Inter-module consistency constraint (Morphism) Global section Integrated brain function / Unified consciousness Sheaf gluing axiom Leibnizian pre-established harmony _H_<sup>0</sup> ( _B, F_ ) Normal global integration _H_<sup>_k>_0</sup> ( _B, F_ ) Distributed or higher-order pathology (Obstruction) 

This correspondence makes explicit how classical metaphysical notions and contemporary neuroscience are unified through sheaf-theoretic structure. 

> 3The interpretation of _H_ 0 as global sections and higher cohomology as obstructions is classical; see Mac Lane and Moerdijk (1992) [13] and Weibel (1994, Chapter 5) [18]. 

6 

# **6 From Open Covers to Cohomological Obstruction** 



<!-- Start of picture text -->
U 1  ∩ U 2<br>s 1 s 2<br>U 1 U 2<br>s 1 s 2<br>U 3  ∩ U 1 B (brain-related space) U 2  ∩ U 3<br>s 3 s 3<br>U 3<br>cij =  si|Ui∩Uj − sj|Ui∩Uj<br><!-- End of picture text -->

Figure 1: From an open cover _{Ui}_ of a brain-related space _B_ to a Čech 1-cocycle. Local sections _si_ agree on overlaps in the healthy case. Pathology corresponds to a nontrivial cocycle obstructing global gluing. 

From _{Ui}_ of a brain-related space _B_ to a Čech 1-cocycle. Local sections _si_ agree on overlaps in the healthy case. Pathology corresponds to a nontrivial cocycle obstructing global gluing. 

# **7 Clinical Case Studies and Literature Alignment** 

We briefly align the abstract sheaf-theoretic classification with representative clinical and neuroscientific literature, emphasizing that no new empirical claims are made. 

7 



<!-- Start of picture text -->
(a) Normal integration<br><!-- End of picture text -->



<!-- Start of picture text -->
open set Ui<br>overlap<br>transition<br>degeneration<br><!-- End of picture text -->

Open sets _Ui_ : local domains Overlaps _Ui ∩ Uj_ : integration Arrows: transitions / cocycles 



<!-- Start of picture text -->
(b) Local degeneration<br><!-- End of picture text -->

Open sets _Ui_ : local domains Overlaps _Ui ∩ Uj_ : integration Arrows: transitions / cocycles 



<!-- Start of picture text -->
(c) Global inconsistency<br><!-- End of picture text -->

Open sets _Ui_ : local domains Overlaps _Ui ∩ Uj_ : integration 8 Arrows: transitions / cocycles 

Figure 2: Brain modeled as a manifold with an open cover. (a) Consistent cocycle conditions yield coherent global integration. (b) Local degeneration of transitions, corresponding to aphasia or agnosia. (c) Global inconsistency of cocycles, corresponding to schizophrenia-like disorders. 

**Aphasia.** Classical disconnection accounts of aphasia (including Brocatype and conduction aphasia) describe a loss or severe restriction of locally expressible linguistic functions. In the present framework, this corresponds to a degenerate case in which certain open sets admit no nontrivial local sections. This interpretation is consistent with the classical neuropsychological synthesis of Geschwind [7]. 

**Agnosia.** Visual and associative agnosias are typically analyzed as failures of perceptual recognition despite preserved early sensory processing. Such cases correspond to locally defined sections that are trivial or semantically impoverished, rather than globally incompatible. This aligns with standard cognitive-neuropsychological accounts such as Farah [4]. 

**Schizophrenia.** In contrast, schizophrenia is widely modeled as a disorder of integration rather than local loss, most prominently in the dysconnection hypothesis. Here, local cognitive contents persist but fail to cohere globally. This is naturally modeled by a nontrivial cohomology class obstructing global sections, in line with integrative accounts such as Friston [5]. 

# **8 Leibnizian Interpretation** 

## **8.1 Methodological Remark** 

Before introducing the correspondence table below in 8.2, it is important to clarify the methodological status of the present framework. The sheaftheoretic modeling proposed in this paper is neither a reduction of neurobiological phenomena to abstract mathematics, nor a merely metaphorical analogy between brain function and mathematical structure. Rather, it should be understood as a form of semantic modeling in the sense of philosophy of science. 

In this approach, mathematical objects—such as topological spaces, sheaves, and cohomology groups—do not purport to describe the material substrate of the brain directly. Instead, they provide a precise language for articulating relations of dependence, compatibility, and integration among locally defined functional states. The distinction between local and global sections is thus not ontological but structural: it captures how partial cognitive or neural perspectives may or may not integrate into a unified functional whole. 

Accordingly, the Leibnizian vocabulary introduced here should not be read as a historical or doctrinal claim about Leibniz’s metaphysics. The notions of monads and pre-established harmony function instead as conceptual 

9 

lenses that illuminate the structural role played by local sections and gluing conditions. The philosophical value of this analogy lies in its ability to clarify what kind of unity is at stake in global brain function—namely, unity without direct causal fusion, but achieved through systematic compatibility constraints. 

Seen in this light, the correspondence table below is not a claim of identity between neuroscience and metaphysics, but a controlled translation between mathematical structure and interpretative vocabulary. This translation is intended to facilitate interdisciplinary dialogue while preserving formal rigor. 

Local sections are interpreted as monadic perspectives, while the sheaf gluing axiom formalizes pre-established harmony. Pathology corresponds to the mathematical failure of harmony, captured cohomologically. 

## **8.2 Leibnizian Interpretation: Monads, Atlases, and Brain** 

In Leibniz’s Monadology [12], reality consists of monads—self-contained entities providing partial perspectives on the whole. We interpret neural subsystems as monad-like units, each encoding a local representation of the brain’s state. 

From a geometric perspective, these monads correspond to local charts on the neural manifold. The brain itself forms an atlas integrating these charts via transition functions, while sheaf restriction maps ensure consistency across overlaps. 

Brain pathology arises when these transition functions fail or when local sections cannot be coherently glued, resulting in cohomological obstructions. Thus, Leibnizian monads, manifold atlases, and sheaf semantics converge into a unified framework for brain interpretation. 

**Theorem 8.1.** _(Monadological Interpretation). Let each local chart of the neural manifold be interpreted as a monad in the Leibnizian sense. Then the sheaf-theoretic gluing condition formalizes the principle of pre-established harmony as global coherence of sections._ 

Proof [Proof Sketch] 

In Leibnizian monadology, each monad provides a local, self-contained perspective on the world, while global order arises not through direct interaction but through harmony among these perspectives. Analogously, in the sheaf-theoretic framework, each local chart or open set supports local sections representing functional states. 

10 

The sheaf gluing condition ensures that when these local sections are mutually compatible, they give rise to a unique global section. This mirrors the notion of pre-established harmony, where global coherence emerges from local consistency without direct causal exchange. Failures of gluing correspond to breakdowns of harmony, which, in the present framework, are identified with pathological conditions. □ 

## **8.3 Connection to Leibnizian Monadology** 

This theorem naturally incorporates the following correspondence with the principles of Monadology: 

|**Sheaf Theory**|**Leibnizian Monadology**|
|---|---|
|Local Section|Local representation within a Monad|
|Compatibility|Pre-established Harmony (_Harmonie préétablie_)|
|Global Section|Coherent representation of the World|



In this framework, the mathematical requirement for local data to be compatible mirrors the Leibnizian concept of a "Pre-established Harmony," where individual monads reflect the same universe from their own perspectives. 

## **8.4 Discussion: The Brain as a Machine of Harmony** 

The proposed framework invites a fundamental shift in our understanding of neural architecture, transitioning from a view of the brain as a mere signal processor to a **Leibnizian Machine of Harmony** . 

### **8.4.1 The Mathematical Restoration of the Monad** 

In classical Leibnizian metaphysics, the Monad is "windowless," reflecting the universe from an internal logic. In our sheaf-theoretic model, this is mirrored by the **Local Section** over an open set _Ui_ . While neural modules (visual, auditory, or motor) may appear functionally isolated, they are bound by the **Sheaf Condition** . This condition acts as the modern successor to _Pre-established Harmony_ : it is the mathematical necessity that local "realities" must coincide on their intersections to permit a global existence. 

### **8.4.2 Consciousness as Global Coherence** 

We posit that **Consciousness** is not a localized "hub" but the realization of a **Global Section** . When the brain satisfies the gluing axioms across 

11 

its entire manifold _B_ , a unified phenomenal field emerges. This provides a rigorous answer to the binding problem: the "unity of experience" is the topological success of _H_<sup>0</sup> ( _B, F_ ). 

### **8.4.3 Topological Diagnosis of the Self** 

By defining pathology as a **Cohomological Obstruction** , we move beyond descriptive psychiatry into topological ontology. 

- A "healthy" mind is one where _H_<sup>_k>_0</sup> = 0, meaning every local thought is part of a possible global whole. 

- A "pathological" mind, such as in schizophrenia, possesses a non-trivial _H_<sup>1</sup> . This implies a "loop" of local consistency that is globally paradoxical—a structural discord where the harmony of the monads is broken. 

### **8.4.4 Concluding Remark** 

Ultimately, the brain’s primary function is the **computation of a Global Section** . It is a biological apparatus designed to solve the problem of harmony. When we think, perceive, or exist, we are essentially "gluing" the fragmented, monadic perspectives of our neural subsystems into a single, consistent world. 

# **9 Summary** 

This paper proposes a formal and conceptual framework for describing global integration and its breakdown based on sheaf-theoretic structures. The brain is idealized as a manifold equipped with an open cover, where local functional domains are represented as sections, and their coordination is governed by gluing and cocycle conditions. From this perspective, coherent cognitive integration corresponds to the existence of compatible global sections, while local degeneration or global inconsistency of the sheaf structure provides a structural model for brain pathologies such as aphasia, agnosia, and schizophrenia. The framework is developed independently of historical doctrines; however, it can be applied to reinterpret Leibniz’s notion of pre-established harmony as a condition of global coherence arising from locally consistent structure. Rather than offering an empirical theory of neural processes, the paper aims to articulate a sheaf-theoretic mode of structural explanation for cognitive unity and its pathological disruption. 

12 

# **10 Conclusion** 

This paper began with a conceptual question motivated by recent developments in systems neuroscience: what is the theoretical status of neural manifolds, and how should the relation between local neural function and global cognitive integration be understood? While empirical studies have successfully identified low-dimensional structure in neural population activity, the conceptual and semantic implications of such structure have remained insufficiently articulated. 

By introducing a sheaf-theoretic framework over brain-related spaces, we have proposed a precise answer to this question. Locally defined neural or cognitive functions are modeled as sections over open subsets, while globally coherent brain function corresponds to the existence of a global section obtained via gluing. This formulation makes explicit the structural conditions under which integration is possible, and—crucially—the ways in which it can fail. 

From this perspective, brain pathology is not treated merely as localized dysfunction or noise, but as a mathematically identifiable obstruction to global integration. Sheaf cohomology provides a principled means of classifying such obstructions, thereby distinguishing normal integration from distributed or higher-order pathologies. The resulting picture reframes classical clinical phenomena in terms of local-to-global incompatibility rather than isolated deficits. 

Philosophically, returning to the initial question, neural manifolds emerge not simply as geometric artifacts of data analysis but as carriers of semantic structure. The Leibnizian interpretation offered here—understood methodologically rather than historically—clarifies how unity can arise from multiplicity without reduction, through compatibility constraints rather than causal fusion. In this sense, the sheaf-theoretic notion of gluing functions as a formal analogue of pre-established harmony. 

We conclude by emphasizing that the present framework is not a final theory of brain function, but a conceptual scaffold. Its value lies in providing a common language in which empirical neuroscience, mathematics, and philosophy can meaningfully interact. Future work may refine the choice of brain-related spaces, enrich the categorical structure of neural sheaves, or connect cohomological invariants more directly with empirical measures of dysfunction. What remains constant is the guiding question to which we now return: how local neural perspectives are able—or fail—to constitute a globally coherent mind. 

The philosophical orientation of this paper is continuous with the au- 

13 

thor’s related work [8, 9, 10], in which similar structural concerns are explored from complementary perspectives. Together, through the notion of name and meaning, these works are related to articulating a unified conceptual framework for understanding coherence, integration, and their failure across logical, mathematical, and cognitive domains. 

# **References** 

- [1] R. Bott and L. W. Tu. _Differential Forms in Algebraic Topology_ . Springer, 1982. 

- [2] M. M. Churchland et al. _Neural population dynamics during reaching_ . 

- [3] S. Chung and L. F. Abbott. _Neural manifolds and their theoretical importance in neuroscience_ . Current Opinion in Neurobiology, 70: 24–31, 2021. Nature 487 (2012), 51–56. 

- [4] M. J. Farah, _Visual Agnosia_ , MIT Press, 2nd ed., 2004. 

- [5] K. J. Friston, _The disconnection hypothesis_ , Schizophrenia Research, 30 (1998), 115–125. 

- [6] J. A. Gallego et al., _Neural manifolds for the control of movement_ , Neuron 94 (2017), 978–984. 

- [7] N. Geschwind, _Disconnexion syndromes in animals and man_ , Brain, 88 (1965), 237–294. 

- [8] T. Inoué, _On Definitions of Existence_ , preprint, 2026. 

```
URL:
```

```
www.researchgate.net/publication/
399467287_On_Definitions_of_Existence?_tp=
eyJjb250ZXh0Ijp7InBhZ2UiOiJwcm9maWxlIiwicH
JldmlvdXNQYWdlIjpudWxsLCJwb3NpdGlvbiI6InBhZ2VDb250ZW50In19
```

- [9] T. Inoué, _On Name as Modal Object with Applications to Sheaf Semantics_ , forthcoming. 

- [10] T. Inoué, _Proof as Sheaf_ , forthcoming. 

- [11] M. Kashiwara and P. Schapira. _Categories and Sheaves_ . Springer, 2006. 

14 

- [12] G. W. Leibniz. _La Monadologie_ . 1714. 

- [13] S. Mac Lane and I. Moerdijk. _Sheaves in Geometry and Logic: A First Introduction to Sheaf Theory_ . Springer, 1992. 

- [14] M. G. Perich, D. Narain, J. A. Gallego. _A neural manifold view of the brain_ . Nature Neuroscience 28 (2025), 1010–1023. 

- [15] M. Perich, Neural manifolds: Latest buzzword or pathway to understand the brain?, The Transmitter. 

```
https://doi.org/10.53053/CTCU7246
```

- [16] M. Perich, Neural population-based approaches have opened new windows into neural computations and behavior, The Transmitter, 

```
https://doi.org/10.53053/ERJF9553
```

- [17] M. Safaie, J. C. Chang, J. Park, J. et al., Preserved neural dynamics across animals performing similar behaviour. Nature 623, 765–771 (2023). 

```
https://doi.org/10.1038/s41586-023-06714-0
```

- [18] C. A. Weibel. _An Introduction to Homological Algebra_ . Cambridge University Press, 1994. 

# **A Appendix: A Čech Cohomology Calculation for Neural Sheaves** 

_No originality is claimed in this calculation._ 

This appendix provides a minimal and self-contained illustration of how a Čech cohomology class arises as an obstruction to global integration, complementing the proofs in the main text. 

- Let _B_ be a brain-related space covered by two open sets _U_ and _V_ such 

- that _B_ = _U ∪ V_ and _U ∩ V̸_ = _∅_ . Let _F_ be a neural sheaf on _B_ . Assume that we are given local sections 



<!-- Start of picture text -->
sU ∈F ( U ) , sV ∈F ( V  ) .<br><!-- End of picture text -->

15 

On the overlap _U ∩ V_ , define the Čech 1-cochain 



<!-- Start of picture text -->
cUV =  sU |U ∩V − sV |U ∩V ∈F ( U ∩ V  ) .<br><!-- End of picture text -->

If _cUV_ = 0, then the two local sections agree on the overlap and, by the sheaf gluing axiom, define a global section _s ∈F_ ( _B_ ). In this case, the corresponding cohomology class vanishes. 

If _cUV̸_ = 0, then no global section exists that restricts to both _sU_ and _sV_ . The element _cUV_ defines a nontrivial Čech 1-cocycle and hence a nonzero class in 



<!-- Start of picture text -->
H 1 ( B, F ) .<br><!-- End of picture text -->

This nontrivial cohomology class represents a genuine obstruction to global integration. In the interpretation of the present paper, it corresponds to a structural brain pathology: the failure is not localized in either _U_ or _V_ alone, but arises from their incompatibility. 

This elementary calculation generalizes to higher-degree cohomology for more refined open covers and provides the mathematical basis for the classification of pathologies proposed in Section 7. 

# **B Mathematical Mechanism of** _H_<sup>1</sup> **in Schizophrenia** 

Schizophrenia is characterized by a "fragmented reality" where local perceptions fail to coalesce into a global truth. In Sheaf Theory, this is precisely the presence of a non-trivial **1-cocycle** . 

Consider a collection of neural modules _{Ui}_ . A patient may possess local sections _si ∈F_ ( _Ui_ ) that are internally consistent. However, the transition functions _gij_ = _si−sj_ on the overlaps _Ui∩Uj_ may fail to satisfy the **vanishing condition of the first cohomology group** : 



<!-- Start of picture text -->
� gij̸ = 0 = ⇒ H 1 ( B, F ) ̸  = 0 (1)<br>cycles<br><!-- End of picture text -->

This non-zero value represents a **topological hole** in the cognitive space. The "looping inconsistency" explains why paradoxical beliefs can be locally maintained but globally irreconcilable, creating the characteristic "split" in the unified self ( _H_<sup>0</sup> ). 

16 

Takao Inoué Faculty of Informatics Yamato University Katayama-cho 2-5-1, Suita, Osaka, 564-0082, Japan inoue.takao@yamato-u.ac.jp 

(Personal) takaoapple@gmail.com (I prefer my personal mail) 

17 

