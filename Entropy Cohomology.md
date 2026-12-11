# Cohomological Aspects of Entanglement Entropy: From Information Theory to Noncommutative Geometry

[Source PDF](https://arxiv.org/pdf/2609.17195v5)

<!-- PDF page 1 -->
<a id="pdf-page-1"></a>

[Original page 1 · typeset view](assets/entropy-cohomology/page-001.png)

R. C. Rashkov<sup>∗</sup>

*Department of Physics, Sofia University,* 5 J. Bourchier Blvd., 1164 Sofia, Bulgaria

and

*ITP, Vienna University of Technology,* Wiedner Hauptstr. 8–10, 1040 Vienna, Austria

## Abstract

We develop an <em>entanglement cohomology</em> for quantum systems described by von Neumann algebras, built on the Connes–Radon–Nikodym (CRN) cocycle and Tomita–Takesaki theory. The CRN cocycle (Dφ : Dψ)<sub>t</sub> is a 1-cocycle of the modular flow σ<sup>ψ</sup> with values in the unitary group, and Connes’ theorem identifies its cohomology classes with unitary orbits of states. For a faithful normal state ω of ℳ<sub>A</sub> ⊗ℳ¯ <sub>B</sub> the <em>entanglement cocycle</em> <img src="assets/entropy-cohomology/inline-001-0954-0561.png" width="178" alt="Typeset mathematical expression" /> is a cocycle of the local modular flow, and its class modulo local unitaries vanishes if and only if ω is a product state; when ℳ<sub>A</sub> is a factor, if and only if the modular flow of ω preserves the subsystem. The cocycle dresses the local modular data into the global ones. Its analytic continuation to a strip generates the Petz–Rényi mutual informations, and its generator is the connected modular Hamiltonian, with expectation −I(A:B). Linearising at a product state gives a vector-space cohomology whose Bogoliubov– Kubo–Mori norm is the second-order mutual information. For n parties, the CRN cocycles of the partition lattice form a multiplicative, local cocycle whose Petz derivative is the chain rule of multi-information, a noncommutative counterpart of the information cohomology of Baudot and Bennequin. The constructions apply to the type III algebras of quantum field theory, where the vacuum of split regions has a nontrivial class. At t = i the cocycle transports twisted traces, and the relative cyclic cohomology of the inclusion gives a complementary, state-independent sector invariant. Physically, the entanglement cocycle is the interaction picture of modular evolution, the strip encodes the optimal error exponents for detecting correlations, and in holography the connected generator is an area difference plus its bulk counterpart. We also show that a candidate holographic coefficient κ<sub>d</sub>(∆) vanishes at ∆= d/2, against the positivity of relative entropy, and propose a form normalised by the two-point function.

<sup>∗</sup>email: rash@phys.uni-sofia.bg; rash@hep.itp.tuwien.ac.at

arXiv:2609.17195v5  [hep-th]  6 Dec 2026

<!-- PDF page 2 -->
<a id="pdf-page-2"></a>

[Original page 2 · typeset view](assets/entropy-cohomology/page-002.png)

## Contents

- [1 Introduction](#pdf-page-3)
- [1.1 Overview and motivation](#pdf-page-3)
- [1.2 Holographic entanglement entropy](#pdf-page-4)
- [1.3 Entanglement in quantum field theory](#pdf-page-5)
- [1.4 Information theory: classical characterisations](#pdf-page-5)
- [1.5 Main results](#pdf-page-5)
- [1.6 Relation to other entanglement cohomologies](#pdf-page-6)
- [1.7 Organisation](#pdf-page-6)
- [2 Preliminaries](#pdf-page-7)
- [2.1 Multipartite Hilbert spaces and the Segre embedding](#pdf-page-7)
- [2.2 Density matrices, reduced states and the Schmidt decomposition](#pdf-page-8)
- [2.3 Operator-algebraic formulation](#pdf-page-8)
- [2.4 Standard form, relative modular operators and the CRN cocycle](#pdf-page-9)
- [2.5 Relative entropies](#pdf-page-10)
- [2.6 Standing hypotheses for general subsystems](#pdf-page-11)
- [3 The CRN cocycle as a modular 1-cocycle](#pdf-page-11)
- [3.1 Nonabelian cohomology of a flow](#pdf-page-11)
- [3.2 Connes’ theorem in cohomological form](#pdf-page-12)
- [3.3 Analytic continuation and Rényi divergences](#pdf-page-12)
- [4 Entanglement cohomology](#pdf-page-13)
- [4.1 Bipartite systems and the entanglement cocycle](#pdf-page-13)
- [4.2 Detection](#pdf-page-14)
- [4.3 Tomita–Takesaki structure](#pdf-page-15)
- [4.4 Spectral invariants: the Rényi strip](#pdf-page-16)
- [5 General subsystems, the quantitative obstruction and linearisation](#pdf-page-16)
- [5.1 The relative modular cocycle](#pdf-page-16)
- [5.2 Takesaki’s theorem as an obstruction to correlations](#pdf-page-17)
- [5.3 Quantitative obstruction](#pdf-page-18)
- [5.4 Linearised entanglement cohomology](#pdf-page-19)
- [6 Multipartite entanglement cohomology](#pdf-page-21)
- [6.1 The partition lattice](#pdf-page-21)
- [6.2 Correlation profile](#pdf-page-22)
- [6.3 Relation to information cohomology](#pdf-page-22)
- [7 Type III algebras and quantum field theory](#pdf-page-23)
- [8 The cocycle at t = i: twisted traces](#pdf-page-24)
- [8.1 Twisted cyclic cohomology](#pdf-page-24)
- [8.2 KMS states are twisted traces](#pdf-page-24)
- [8.3 Inner twists and the relative modular cocycle](#pdf-page-25)

<!-- PDF page 3 -->
<a id="pdf-page-3"></a>

[Original page 3 · typeset view](assets/entropy-cohomology/page-003.png)

- [9 The sector component: relative cyclic cohomology](#pdf-page-26)
- [9.1 Hochschild and cyclic cochains](#pdf-page-26)
- [9.2 The relative complex](#pdf-page-28)
- [9.3 The long exact sequence and the connecting map](#pdf-page-28)
- [10 Computations: traces, Bratteli diagrams and sectors](#pdf-page-30)
- [10.1 Algebras with trivial higher Hochschild cohomology](#pdf-page-30)
- [10.2 Finite-dimensional inclusions](#pdf-page-30)
- [10.3 Examples](#pdf-page-31)
- [10.4 Type II1 and type III factors](#pdf-page-32)
- [10.5 The sector class of a state](#pdf-page-32)
- [11 Holographic applications](#pdf-page-33)
- [11.1 Modular perturbations and their bulk duals](#pdf-page-33)
- [11.2 The holographic entanglement cocycle](#pdf-page-33)
- [11.3 The coefficient κd(∆)](#pdf-page-35)
- [11.4 Verification programme](#pdf-page-37)
- [12 Meaning and significance of the results](#pdf-page-38)
- [12.1 The entanglement cocycle as an interaction picture](#pdf-page-38)
- [12.2 Whether and how much: operational meaning](#pdf-page-40)
- [12.3 Geometry of correlations](#pdf-page-42)
- [12.4 Modular time and locality](#pdf-page-43)
- [12.5 Multipartite structure: what degree one sees](#pdf-page-43)
- [12.6 Twisted traces and noncommutative geometry](#pdf-page-44)
- [12.7 Sectors and the classical part of entanglement](#pdf-page-44)
- [12.8 Holographic significance](#pdf-page-45)
- [12.9 What the results do not say](#pdf-page-46)
- [13 Conclusions](#pdf-page-46)
- [A Schmidt decomposition](#pdf-page-48)
- [B Homological algebra](#pdf-page-48)
- [C Modular theory in finite dimensions](#pdf-page-49)
- [D Finite-dimensional proofs](#pdf-page-49)

## 1 Introduction

### 1.1 Overview and motivation

Entanglement has become one of the most pervasive concepts in modern physics. It characterises quantum phases and topological order, it underpins the holographic dictionary in quantum gravity, and it organises the structure of quantum field theory and the black hole information problem. Its mathematics deserves a structural treatment.

<!-- PDF page 4 -->
<a id="pdf-page-4"></a>

[Original page 4 · typeset view](assets/entropy-cohomology/page-004.png)

The motivating observation of this work is the formal similarity between the chain rule of Shannon entropy and a cocycle condition. In the <em>information cohomology</em> of Baudot and Bennequin [1] (see also Vigneaux [2]), cochains are functions on a category of random variables with values in a module of functions of probability laws, and the conditioning action of a variable defines the coboundary. The chain rule

![Equation 1.1, page 4](assets/entropy-cohomology/page-004-detail-01.png)

is the 1-cocycle condition, and under mild regularity assumptions the first cohomology is spanned by the Shannon entropy. Entropy is thus not imposed by axioms as in Faddeev’s approach [3]; it emerges as a cohomology class.

The quantum counterpart of a chain rule is already present, in exact operator form, in Tomita–Takesaki theory. For faithful normal states φ, ψ, χ of a von Neumann algebra ℳ, the Connes–Radon–Nikodym cocycles satisfy [24]

![Equation 1.2, page 4](assets/entropy-cohomology/page-004-detail-02.png)

and the relative entropy is the derivative of the cocycle at t = 0 (Petz’s formula). The second identity says that the CRN cocycle is a 1-cocycle, in the sense of group cohomology, of the modular flow with values in the unitary group; the first is a groupoid cocycle identity on the space of states. CRN cocycles exist for every von Neumann algebra, including the type III algebras of quantum field theory, where neither density matrices nor entanglement entropies are available. This paper develops entanglement cohomology on this basis.

The central object is the <em>entanglement cocycle</em> of a state ω of a bipartite system

![Equation 1.3, page 4](assets/entropy-cohomology/page-004-detail-03.png)

which compares ω with the product of its marginals. It is a cocycle of the <em>local</em> modular flow σ<sup>ωA</sup> ⊗ σ<sup>ωB</sup> and it dresses the local modular data into the global ones. Its cohomology class, modulo local unitaries, is the <em>entanglement class</em> of ω. The paper studies this class, its spectral invariants, its linearisation, its multipartite extension, and its relation to cyclic cohomology and to holography.

### 1.2 Holographic entanglement entropy

For a static state of a CFT<sub>d</sub> dual to classical gravity in AdS<sub>d+1</sub>, the Ryu–Takayanagi formula [6] gives the entanglement entropy of a boundary region A as

![Equation 1.4, page 4](assets/entropy-cohomology/page-004-detail-04.png)

with γ<sub>A</sub> the minimal bulk surface homologous to A. Its refinements include the covariant HRT prescription [7], quantum corrections [8], quantum extremal surfaces [9], islands [10], and the equality of boundary and bulk relative entropies (JLMS) [11]. The Connes cocycle flow has a geometric bulk dual [42] and underlies proofs of energy conditions [50]. For reviews see [12, 13], and for von Neumann algebras and emergent spacetime see [14, 15, 16, 17]. We do not attempt to derive (1.4) from cohomology; in Section 11 we show how the entanglement cocycle interacts with JLMS.

<!-- PDF page 5 -->
<a id="pdf-page-5"></a>

[Original page 5 · typeset view](assets/entropy-cohomology/page-005.png)

### 1.3 Entanglement in quantum field theory

Local algebras 𝒜(𝒪) in quantum field theory are, under general assumptions, factors of type III<sub>1</sub> [18, 19, 20]. There is no trace and hence no local density matrix, the entanglement entropy of a region requires a UV regulator, and the algebras of a region and of its causal complement do not generate a tensor product. For regions at finite distance the split property [22] restores a tensor product, and Araki’s relative entropy [21] gives a finite mutual information [23]. Every quantity in this paper is built from modular operators and CRN cocycles, and therefore applies verbatim in this setting (Section 7).

### 1.4 Information theory: classical characterisations

Let p = (p<sub>1</sub>, . . . , p<sub>n</sub>) be a probability vector, and consider (H1) symmetry, (H2) continuity, (H3) the grouping rule

![Equation 1.5, page 5](assets/entropy-cohomology/page-005-detail-01.png)

and (H4) monotonicity of n ↦ H(1/n, . . . , 1/n).

<strong>Theorem 1.1</strong> (Shannon–Khinchin [4])<strong>.</strong> <em>(H1)–(H4) hold if and only if</em> H(p) = −K <sub>i</sub> p<sub>i</sub> log p<sub>i</sub>

![Original notation or diagram, page 5](assets/entropy-cohomology/page-005-detail-02.png)

<em>for some</em> K &gt; 0<em>.</em>

<strong>Theorem 1.2</strong> (Fundamental equation of information [5])<strong>.</strong> <em>Let</em> α &gt; 0 <em>and let</em> u : [0, 1] → ℝ <em>be measurable with</em>

![Equation 1.6, page 5](assets/entropy-cohomology/page-005-detail-03.png)

<em>for</em> x, y ∈ [0, 1)<em>,</em> x + y ≤ 1<em>. Then</em> u = λS<sub>1</sub> <em>with</em> S<sub>1</sub>(x) = −x log x − (1 − x) log(1 − x) <em>if</em> α = 1<em>, and</em> u = λS<sub>α</sub> <em>with</em> S<sub>α</sub>(x) = <sup>x +(1 −1</sup> <em>if</em> α̸ = 1<em>.</em>

![Original notation or diagram, page 5](assets/entropy-cohomology/page-005-detail-04.png)

Equation (1.6) is the 1-cocycle condition of information cohomology for two binary variables [1]. Its quantum counterpart in this paper is the chain rule of multi-information on the lattice of partitions (Proposition 6.3), which we obtain as the Petz derivative of the CRN cocycle identity.

### 1.5 Main results

Throughout, ℳ = ℳ<sub>A</sub> ⊗ℳ¯ <sub>B</sub>, ω is a faithful normal state with marginals ω<sub>A</sub>, ω<sub>B</sub>, ω<sup>×</sup> := ω<sub>A</sub> ⊗ ω<sub>B</sub>, and u<sup>ω</sup> is the entanglement cocycle (1.3). The local unitary group G<sub>loc</sub> consists of the unitaries v ⊗ v<sup>′</sup>.

<strong>Theorem A</strong> (Detection; Theorem 4.2)<strong>.</strong> <em>The entanglement class</em> <img src="assets/entropy-cohomology/inline-005-1338-0784.png" width="208" alt="Typeset mathematical expression" /> <em>is trivial if and only if</em> u<sup>ω</sup> ≡ <strong>1</strong><em>, if and only if</em> ω = ω<sub>A</sub> ⊗ ω<sub>B</sub><em>. If</em> ℳ<sub>A</sub> <em>is a factor, this holds if and only if</em> <img src="assets/entropy-cohomology/inline-005-1395-0283.png" width="19" alt="Typeset mathematical expression" /> <em>leaves</em> ℳ<sub>A</sub> ⊗ <strong>1</strong> <em>invariant, if and only if there is an</em> ω<em>-preserving normal conditional expectation onto</em> ℳ<sub>A</sub> ⊗ <strong>1</strong><em>. For</em> ℳ<sub>A</sub> <em>with atomic centre the last two conditions hold exactly for states correlated only through the centre (Theorem 5.6).</em>

<!-- PDF page 6 -->
<a id="pdf-page-6"></a>

[Original page 6 · typeset view](assets/entropy-cohomology/page-006.png)

<strong>Theorem B</strong> (Tomita–Takesaki structure; Theorems 4.5 and 4.7)<strong>.</strong> <em>The global modular flow and modular operator are the local ones dressed by the entanglement cocycle:</em> <img src="assets/entropy-cohomology/inline-006-0252-0142.png" width="204" alt="Typeset mathematical expression" /> <em>and</em> <img src="assets/entropy-cohomology/inline-006-0252-0483.png" width="212" alt="Typeset mathematical expression" /> <em>The function</em> <img src="assets/entropy-cohomology/inline-006-0252-0936.png" width="54" alt="Typeset mathematical expression" /> <em>extends analytically to the strip</em> −1 ≤ Im z ≤ 0<em>, with boundary value</em> <img src="assets/entropy-cohomology/inline-006-0281-0842.png" width="44" alt="Typeset mathematical expression" /> <em>at</em> Im z = −1 <em>and values</em> e<sup>(α−1) A:B)</sup> <em>at</em> z = −iα<em>, where</em> I<sub>α</sub> <em>are the Petz–Rényi mutual informations;</em>

![Original notation or diagram, page 6](assets/entropy-cohomology/page-006-detail-01.png)

<img src="assets/entropy-cohomology/inline-006-0338-0142.png" width="181" alt="Typeset mathematical expression" /> <em>These invariants are unchanged under local unitaries.</em>

<strong>Theorem C</strong> (Linearised entanglement cohomology; Theorem 5.11)<strong>.</strong> <em>At a product state</em> χ<em>, the derivative of the entanglement cocycle along a perturbation</em> X <em>is an additive cocycle of</em> σ<sup>χ</sup> <em>generated by the connected modular Hamiltonian</em> −δK<sub>c</sub><em>. Its class in the local linearised cohomology</em><sub>2</sub><em>vanishes if and only if the connected part</em> X<sub>c</sub> <em>of the perturbation vanishes, and</em> <img src="assets/entropy-cohomology/inline-006-0501-0142.png" width="209" alt="Typeset mathematical expression" /> <em>with</em> F<sub>χ</sub> <em>the Bogoliubov–Kubo–Mori metric.</em>

<strong>Theorem D</strong> (Multipartite<sub>′</sub> structure; Propositions 6.2, 6.3 and 6.4)<strong>.</strong> <em>For</em> n <em>parties, the cocycles</em> c(π<sup>′</sup>, π) = (Dω<sup>π</sup> : Dω<sup>π</sup>) <em>indexed by pairs of partitions</em> π ≤ π<sup>′</sup> <em>satisfy</em> c(π<sup>′′</sup>, π) = c(π<sup>′′</sup>, π<sup>′</sup>)c(π<sup>′</sup>, π)<em>, factorise over the blocks of</em> π<sup>′</sup><em>, and have Petz derivatives obeying the chain rule of multi-information. The partitions with trivial entanglement class form the principal filter generated by a unique finest product decomposition of</em> ω<em>.</em>

The remaining sections connect these results to type III algebras (Corollary 7.1), to twisted cyclic cohomology (Proposition 8.4), to the relative cyclic cohomology of the inclusion (Theorems 9.6 and 10.2), and to holography (Proposition 11.1 and Conjecture 11.6). Section 12 explains what the results mean: the entanglement cocycle is the interaction picture of modular evolution, its strip encodes the optimal error exponents for detecting correlations, and its linearisation is the Fisher information of correlations, which in holography is canonical energy. Figure 1 summarises the structure.

### 1.6 Relation to other entanglement cohomologies

The name “entanglement cohomology” has been used by Mainiero [30] and by Ferko et al. [31, 32] for cochain complexes built from a state on a finite-dimensional multipartite tensor product, whose cohomology detects the failure of the state to factorise; a Hodge theory for these complexes was developed in [31], and GHZ and W states were analysed in [32]. The present construction shares the goal of detecting factorisation, but it is built from modular theory: its cocycles are CRN cocycles, its coefficients are twisted by modular flows, and it is defined for arbitrary von Neumann algebras. To distinguish the two we speak of <em>modular</em> entanglement cohomology when necessary. Comparing the two constructions in finite dimensions is an open problem (Section 13).

### 1.7 Organisation

Section 2 collects background on multipartite systems, modular theory, the CRN cocycle and relative entropies. Section 3 formulates Connes’ Radon–Nikodym theorem as a statement in nonabelian cohomology and establishes the analytic structure of CRN cocycles. Section 4 defines entanglement cohomology and proves Theorems A and B. Section 5 treats general subsystems, the quantitative obstruction and the linearisation (Theorem C). Section 6 treats multipartite systems (Theorem D). Section 7 discusses type III algebras and quantum field theory. Section 8 relates the cocycle at t = i to twisted traces. Sections 9

<!-- PDF page 7 -->
<a id="pdf-page-7"></a>

[Original page 7 · typeset view](assets/entropy-cohomology/page-007.png)

![Structure of the paper, with the CRN cocycle and its applications](assets/entropy-cohomology/figure-1.png)

Figure 1: Structure of the paper. The CRN cocycle is the primary object; entanglement cohomology is its specialisation to the product of marginals, and all other sections are applications or complements.

and 10 develop the complementary relative cyclic cohomology. Section 11 discusses holography. Section 12 discusses the physical and operational meaning of the results and their limitations, and Section 13 concludes.

## 2 Preliminaries

### 2.1 Multipartite Hilbert spaces and the Segre embedding

The Hilbert space of a system composed of n subsystems is

![Equation 2.1, page 7](assets/entropy-cohomology/page-007-detail-02.png)

A pure state is <em>separable</em> if it is a product |Ψ⟩ = |ψ<sub>1</sub>⟩⊗· · ·⊗|ψ<sub>n</sub>⟩, and <em>entangled</em> otherwise;

![Original notation or diagram, page 7](assets/entropy-cohomology/page-007-detail-03.png)

the Bell state |Φ<sup>+</sup>⟩ = (|00⟩ + |11⟩)/ 2 is the standard example. Up to phase, separable pure states form the image of the Segre embedding

![Equation 2.2, page 7](assets/entropy-cohomology/page-007-detail-04.png)

a smooth projective subvariety of complex dimension <sub>i</sub>(d<sub>i</sub> − 1). For two parties with

![Original notation or diagram, page 7](assets/entropy-cohomology/page-007-detail-05.png)

d<sub>1</sub> = m, d<sub>2</sub> = n this is ℙ<sup>m−1</sup> × ℙ<sup>n−1</sup> ⊂ ℙ<sup>mn−1</sup>, of dimension m + n − 2, cut out by the 2 × 2 minors of the coefficient matrix. Entangled pure states are the points of ℙ(ℋ) off the Segre variety.

<!-- PDF page 8 -->
<a id="pdf-page-8"></a>

[Original page 8 · typeset view](assets/entropy-cohomology/page-008.png)

### 2.2 Density matrices, reduced states and the Schmidt decomposition

A mixed state is a density matrix ρ ≥ 0, Tr ρ = 1; it is pure if and only if it has rank one. Its von Neumann entropy is

![Equation 2.3, page 8](assets/entropy-cohomology/page-008-detail-01.png)

the Shannon entropy of its spectrum. For ℋ = ℋ<sub>A</sub> ⊗ℋ<sub>B</sub> and a state ρ<sub>AB</sub>, the reduced state is ρ<sub>A</sub> = Tr<sub>B</sub> ρ<sub>AB</sub>. Every pure state admits a Schmidt decomposition (Appendix A)

![Equation 2.4, page 8](assets/entropy-cohomology/page-008-detail-02.png)

and its entanglement entropy is <img src="assets/entropy-cohomology/inline-008-0593-0484.png" width="222" alt="Typeset mathematical expression" /> The state is a product

![Original notation or diagram, page 8](assets/entropy-cohomology/page-008-detail-03.png)

if and only if r = 1 if and only if S<sub>A</sub> = 0. It is <em>maximally entangled</em> if and only if r = min(d<sub>A</sub>, d<sub>B</sub>) <em>and</em> all λ<sub>i</sub> are equal, equivalently S<sub>A</sub> = log min(d<sub>A</sub>, d<sub>B</sub>); maximal Schmidt rank alone does not imply maximal entanglement. For mixed states, nonzero entropy does not imply entanglement: separable mixed states <img src="assets/entropy-cohomology/inline-008-0709-0654.png" width="82" alt="Typeset mathematical expression" /> can have arbitrary entropy.

![Original notation or diagram, page 8](assets/entropy-cohomology/page-008-detail-04.png)

### 2.3 Operator-algebraic formulation

<strong>Subsystems as subalgebras</strong>

A von Neumann algebra ℳ ⊂ B(ℋ) is a unital ∗-algebra equal to its bicommutant. A subsystem is a unital von Neumann subalgebra 𝒩 ⊂ℳ. For a bipartite system,

![Equation 2.5, page 8](assets/entropy-cohomology/page-008-detail-05.png)

The pair (𝒩 , 𝒩 <sup>′</sup>) encodes the bipartition and remains meaningful in quantum field theory, where no tensor factorisation is available. More generally we consider ℳ = ℳ<sub>A</sub> ⊗ℳ¯ <sub>B</sub> for von Neumann algebras ℳ<sub>A</sub>, ℳ<sub>B</sub> and 𝒩 = ℳ<sub>A</sub> ⊗ <strong>1</strong>.

<strong>States and modular theory</strong>

A state is a positive linear functional ω with ω(<strong>1</strong>) = 1; it is <em>faithful</em> if ω(x<sup>∗</sup>x) = 0 implies x = 0 and <em>normal</em> if it is σ-weakly continuous. In finite dimensions, with a faithful trace τ, every state has the form ω(x) = τ(ρ<sub>ω</sub>x), and ω is faithful if and only if ρ<sub>ω</sub> is invertible. A pure state of B(ℋ) with dim ℋ &gt; 1 is not faithful; for bipartite type I systems the modular-theoretic statements below therefore concern full-rank (mixed) states, while in quantum field theory the vacuum is faithful on local algebras by the Reeh–Schlieder theorem.

Let ω be faithful and normal, represented by a cyclic and separating vector Ω<sub>ω</sub> (for instance in the GNS or standard representation). The Tomita operator S<sub>ω</sub> : xΩ<sub>ω</sub> ↦ x<sup>∗</sup>Ω<sub>ω</sub> is closable with polar decomposition <img src="assets/entropy-cohomology/inline-008-1431-0517.png" width="98" alt="Typeset mathematical expression" /> and the modular automorphism group

![Equation 2.6, page 8](assets/entropy-cohomology/page-008-detail-06.png)

<!-- PDF page 9 -->
<a id="pdf-page-9"></a>

[Original page 9 · typeset view](assets/entropy-cohomology/page-009.png)

It is characterised by the KMS condition at inverse temperature β = −1 [25, 26]: for all x, y ∈ℳ there is a bounded continuous function F<sub>x,y</sub> on the strip {−1 ≤ Im z ≤ 0}, analytic in its interior, with

![Equation 2.7, page 9](assets/entropy-cohomology/page-009-detail-01.png)

In finite dimensions, <img src="assets/entropy-cohomology/inline-009-0352-0370.png" width="133" alt="Typeset mathematical expression" /> and (2.7) can be checked directly. We write K<sub>ω</sub> = − log ∆<sub>ω</sub> for the full modular Hamiltonian; in finite dimensions the one-sided modular Hamiltonian is − log ρ<sub>ω</sub>.

<strong>Conditional expectations</strong>

A <em>conditional expectation</em> E : ℳ →𝒩 is a positive unital linear map with E(n) = n for n ∈𝒩 and

![Equation 2.8, page 9](assets/entropy-cohomology/page-009-detail-02.png)

By Tomiyama’s theorem these are exactly the norm-one projections onto 𝒩 , and they are completely positive and satisfy the Kadison–Schwarz inequality E(x)<sup>∗</sup>E(x) ≤ E(x<sup>∗</sup>x). For 𝒩 = ℳ<sub>A</sub> ⊗ <strong>1</strong> with ℳ<sub>A</sub> a factor, every normal conditional expectation is a slice map

![Equation 2.9, page 9](assets/entropy-cohomology/page-009-detail-03.png)

for a normal state ψ of ℳ<sub>B</sub> (Lemma 5.5). In the type I case, the normalised partial trace <img src="assets/entropy-cohomology/inline-009-0796-0142.png" width="153" alt="Typeset mathematical expression" /> is E<sub>ψ</sub> with <img src="assets/entropy-cohomology/inline-009-0796-0477.png" width="85" alt="Typeset mathematical expression" /> the unnormalised partial trace is not unital, and its range B(ℋ<sub>A</sub>) must be identified with 𝒩 = B(ℋ<sub>A</sub>) ⊗ <strong>1</strong>.

<strong>Theorem 2.1</strong> (Takesaki [27])<strong>.</strong> <em>Let</em> 𝒩 ⊂ℳ <em>be a unital von Neumann subalgebra and</em> ω <em>a faithful normal state of</em> ℳ<em>. There is a normal conditional expectation</em> E : ℳ →𝒩 <em>with</em> ω ◦ E = ω <em>if and only if</em> <img src="assets/entropy-cohomology/inline-009-0928-0395.png" width="86" alt="Typeset mathematical expression" /> <em>for all</em> t ∈ ℝ<em>. Such an</em> E <em>is unique and faithful.</em>

<strong>Lemma 2.2.</strong> <em>Let</em> E : ℳ →𝒩 <em>be a faithful normal conditional expectation and</em> ψ <em>a faithful normal state of</em> 𝒩 <em>. Then</em> ψ ◦ E <em>is a faithful normal state of</em> <img src="assets/entropy-cohomology/inline-009-1002-0851.png" width="142" alt="Typeset mathematical expression" /> <em>and</em> <img src="assets/entropy-cohomology/inline-009-1031-0187.png" width="93" alt="Typeset mathematical expression" /> <em>for all</em> t<em>.</em>

<em>Proof.</em> Faithfulness and normality of ψ ◦ E are clear. Since (ψ ◦ E) ◦ E = ψ ◦ E, Theorem 2.1 gives <img src="assets/entropy-cohomology/inline-009-1104-0283.png" width="109" alt="Typeset mathematical expression" /> The restriction of σ<sup>ψ◦E</sup> to 𝒩 is then a σ-weakly continuous one-parameter automorphism group of 𝒩 for which ψ = (ψ ◦ E)|<sub>𝒩</sub> satisfies the KMS condition (2.7). By the uniqueness of the modular group (Takesaki [25]), it equals σ<sup>ψ</sup>.

### 2.4 Standard form, relative modular operators and the CRN cocycle

Every von Neumann algebra ℳ has a standard form (ℳ, ℋ, J, 𝒫<sup>♮</sup>), and every normal state φ is represented by a unique vector ξ<sub>φ</sub> in the natural cone 𝒫<sup>♮</sup> [25]. For faithful normal states φ, ψ the relative Tomita operator S<sub>φ,ψ</sub> : xξ<sub>ψ</sub> ↦ x<sup>∗</sup>ξ<sub>φ</sub> is closable, with polar decomposition <img src="assets/entropy-cohomology/inline-009-1401-0295.png" width="141" alt="Typeset mathematical expression" /> is the <em>relative modular operator</em> and ∆<sub>ψ</sub> = ∆<sub>ψ,ψ</sub>. Note

that <img src="assets/entropy-cohomology/inline-009-1437-0192.png" width="100" alt="Typeset mathematical expression" /> with <img src="assets/entropy-cohomology/inline-009-1437-0392.png" width="105" alt="Typeset mathematical expression" /> and <img src="assets/entropy-cohomology/inline-009-1437-0591.png" width="118" alt="Typeset mathematical expression" />

The <em>Connes–Radon–Nikodym cocycle</em> is [24, 25]

![Equation 2.10, page 9](assets/entropy-cohomology/page-009-detail-04.png)

<!-- PDF page 10 -->
<a id="pdf-page-10"></a>

[Original page 10 · typeset view](assets/entropy-cohomology/page-010.png)

It is a σ-strongly continuous family of unitaries of ℳ with the following properties, valid for faithful normal states (and, more generally, faithful normal semifinite weights):

![Equations 2.11, 2.12, 2.13, 2.14, 2.15, 2.16, 2.17, page 10](assets/entropy-cohomology/page-010-detail-01.png)

The cocycle identity (2.11) involves the modular group of the <em>second</em> state. Note that ψ<sup>w</sup> = ψ ◦ Ad(w<sup>∗</sup>). In the spatial picture,

![Equation 2.18, page 10](assets/entropy-cohomology/page-010-detail-02.png)

so ∆<img src="assets/entropy-cohomology/inline-010-0699-0189.png" width="43" alt="Typeset mathematical expression" /> is the product of an element of ℳ and an element of ℳ<sup>′</sup>. In finite dimensions, with a faithful trace and densities ρ<sub>φ</sub>, ρ<sub>ψ</sub>,

![Equation 2.19, page 10](assets/entropy-cohomology/page-010-detail-03.png)

and all of (2.11)–(2.18) can be checked directly on the Hilbert–Schmidt space (Appendix C).

### 2.5 Relative entropies

Araki’s relative entropy [21] is S(φ∥ψ) = −⟨ξ<sub>φ</sub>, log ∆<sub>ψ,φ</sub> ξ<sub>φ</sub>⟩∈ [0, ∞]; in finite dimensions S(φ∥ψ) = Tr ρ<sub>φ</sub>(log ρ<sub>φ</sub> − log ρ<sub>ψ</sub>). It vanishes only for φ = ψ, is jointly lower semicontinuous, is additive under tensor products, and is monotone under restriction to subalgebras. When it is finite, Petz’s formula [28] expresses it through the CRN cocycle:

![Equation 2.20, page 10](assets/entropy-cohomology/page-010-detail-04.png)

For α ∈ (0, 1) the Petz–Rényi divergence is [47, 28]

![Equation 2.21, page 10](assets/entropy-cohomology/page-010-detail-05.png)

which in finite dimensions equals <img src="assets/entropy-cohomology/inline-010-1304-0495.png" width="128" alt="Typeset mathematical expression" /> It is nonnegative, vanishes only for φ = ψ, and D<sub>α</sub>(φ∥ψ) → S(φ∥ψ) as α ↑ 1.

<strong>Proposition 2.3</strong> (Chain rule [29, 28])<strong>.</strong> <em>Let</em> E : ℳ →𝒩 <em>be a faithful normal conditional expectation and</em> ω <em>a faithful normal state with</em> ω ◦ E = ω<em>. For every normal state</em> φ <em>of</em>

![Equation 2.22, page 10](assets/entropy-cohomology/page-010-detail-06.png)

A proof in finite dimensions is given in Appendix D.

<!-- PDF page 11 -->
<a id="pdf-page-11"></a>

[Original page 11 · typeset view](assets/entropy-cohomology/page-011.png)

<strong>Lemma 2.4</strong> (Product references)<strong>.</strong> <em>Let</em> φ <em>be a faithful normal state of</em> ℳ<sub>1</sub> ⊗· · ·¯ ⊗ℳ¯ <sub>k</sub> <em>with marginals</em> φ<sub>j</sub><em>, and let</em> ψ<sub>j</sub> <em>be faithful normal states of</em> ℳ<sub>j</sub><em>. Then</em>

![Equation 2.23, page 11](assets/entropy-cohomology/page-011-detail-01.png)

<em>Proof.</em> For k = 2, apply Proposition 2.3 to the subalgebra ℳ<sub>1</sub> ⊗ <strong>1</strong> with E = id ⊗ ψ<sub>2</sub> and reference ψ<sub>1</sub> ⊗ ψ<sub>2</sub>, which gives S(φ∥ψ<sub>1</sub> ⊗ ψ<sub>2</sub>) = S(φ<sub>1</sub>∥ψ<sub>1</sub>) + S(φ∥φ<sub>1</sub> ⊗ ψ<sub>2</sub>); then apply it to <strong>1</strong> ⊗ℳ<sub>2</sub> with E<sup>′</sup> = φ<sub>1</sub> ⊗ id and reference φ<sub>1</sub> ⊗ ψ<sub>2</sub>, which gives S(φ∥φ<sub>1</sub> ⊗ ψ<sub>2</sub>) = S(φ<sub>2</sub>∥ψ<sub>2</sub>) + S(φ∥φ<sub>1</sub> ⊗ φ<sub>2</sub>). The general case follows by induction on k, grouping ℳ<sub>2</sub> ⊗· · ·¯ ⊗ℳ¯ <sub>k</sub> into one factor. In finite dimensions (2.23) also follows directly from

![Original notation or diagram, page 11](assets/entropy-cohomology/page-011-detail-02.png)

log <sub>j</sub> ρ<sub>j</sub> = <sub>j</sub> <strong>1</strong> ⊗· · · ⊗ log ρ<sub>j</sub> ⊗· · · ⊗ <strong>1</strong>.

### 2.6 Standing hypotheses for general subsystems

For subsystems that are not tensor factors, and for the cyclic-cohomology sections, we use the following hypotheses.

<strong>Hypothesis H1</strong> (Inclusion)<strong>.</strong> 𝒩 ⊂ℳ <em>is a unital von Neumann subalgebra and</em> E : ℳ → 𝒩 <em>is a faithful normal conditional expectation.</em>

<strong>Hypothesis H2</strong> (Smooth pair)<strong>.</strong> 𝒜 ⊂ℳ <em>is a</em> σ<em>-weakly dense unital</em> ∗<em>-subalgebra with</em> E(𝒜) ⊂𝒜<em>; we set</em> ℬ := E(𝒜) = 𝒜 ∩𝒩 <em>. When</em> 𝒜 <em>carries a Fréchet topology,</em> E|<sub>𝒜</sub> <em>is continuous and all cochains are continuous.</em>

<strong>Hypothesis H3</strong> (Analyticity)<strong>.</strong> <em>For a faithful normal state</em> ψ <em>of</em> ℳ<em>, every element of</em> 𝒜 <em>is entire analytic for</em> σ<sup>ψ</sup><em>, and</em> <img src="assets/entropy-cohomology/inline-011-0906-0447.png" width="83" alt="Typeset mathematical expression" /> <em>for all</em> z ∈ ℂ<em>.</em>

We never assume that E preserves the state under study. For a faithful state of B(ℋ<sub>A</sub>⊗ ℋ<sub>B</sub>) this would force the state to be a product (Theorem 4.2), and the corresponding relative modular cocycle would be trivial.

## 3 The CRN cocycle as a modular 1-cocycle

### 3.1 Nonabelian cohomology of a flow

<strong>Definition 3.1</strong> (Cocycles and gauge equivalence)<strong>.</strong> Let α be a σ-weakly continuous action of ℝ on a von Neumann algebra ℳ. An α<em>-cocycle</em> is a σ-strongly continuous map u : ℝ → U(ℳ) with

![Equation 3.1, page 11](assets/entropy-cohomology/page-011-detail-03.png)

Let <img src="assets/entropy-cohomology/inline-011-1325-0185.png" width="55" alt="Typeset mathematical expression" /> be the set of α-cocycles. For a subgroup G ⊂ U(ℳ), two cocycles u, u<sup>′</sup> are G<em>-cohomologous</em>, written u ∼<sub>G</sub> u<sup>′</sup>, if <img src="assets/entropy-cohomology/inline-011-1354-0533.png" width="124" alt="Typeset mathematical expression" /> for some w ∈ G and all t. The quotient

![Equation 3.2, page 11](assets/entropy-cohomology/page-011-detail-04.png)

is a pointed set, with base point the class of the trivial cocycle u ≡ <strong>1</strong>. We write <img src="assets/entropy-cohomology/inline-011-1453-0971.png" width="57" alt="Typeset mathematical expression" /> when G = U(ℳ).

<!-- PDF page 12 -->
<a id="pdf-page-12"></a>

[Original page 12 · typeset view](assets/entropy-cohomology/page-012.png)

This is the nonabelian group cohomology of ℝ with coefficients in U(ℳ) [24]. One checks directly that ∼<sub>G</sub> is an equivalence relation and that wuα(w<sup>∗</sup>) is again a cocycle. The class of <strong>1</strong> consists of the coboundaries wα<sub>t</sub>(w<sup>∗</sup>), w ∈ G. Every cocycle defines a perturbed flow

![Equation 3.3, page 12](assets/entropy-cohomology/page-012-detail-01.png)

which is again<sub>∗</sub> an action of ℝ by (3.1), and G-cohomologous cocycles give G-conjugate flows: <img src="assets/entropy-cohomology/inline-012-0383-0209.png" width="238" alt="Typeset mathematical expression" />

![Original notation or diagram, page 12](assets/entropy-cohomology/page-012-detail-02.png)

### 3.2 Connes’ theorem in cohomological form

<strong>Theorem 3.2</strong> (Connes)<strong>.</strong> <em>Let</em> ψ <em>be a faithful normal state of</em> ℳ<em>, and for a faithful normal state</em> φ <em>write</em> u<sup>φ</sup> := (Dφ : Dψ)<em>.</em>

<img src="assets/entropy-cohomology/inline-012-0573-0157.png" width="137" alt="Typeset mathematical expression" /> <em>and the perturbed flow is the modular flow of</em> φ<em>:</em> (σ<sup>ψ</sup>)<sup>uφ</sup> = σ<sup>φ</sup><em>.</em>

<em>(b) The map</em> φ ↦ u<sup>φ</sup> <em>is injective.</em>

<em>(c) For</em> <img src="assets/entropy-cohomology/inline-012-0670-0244.png" width="233" alt="Typeset mathematical expression" /> <em>where</em> φ<sup>w</sup> = φ(w<sup>∗</sup> · w)<em>.</em>

![Original notation or diagram, page 12](assets/entropy-cohomology/page-012-detail-03.png)

<em>(d) For a subgroup</em> G ⊂ U(ℳ)<em>,</em> [u<sup>φ</sup>] = [u<sup>φ′</sup>] <em>in</em> <img src="assets/entropy-cohomology/inline-012-0718-0654.png" width="86" alt="Typeset mathematical expression" /> <em>if and only if</em> φ<sup>′</sup> = φ<sup>w</sup> <em>for some</em> w ∈ G<em>. In particular,</em> [u<sup>φ</sup>] <em>is trivial if and only if</em> φ = ψ<sup>w</sup> <em>for some</em> w ∈ G<em>.</em>

<em>Proof.</em> (a) is (2.11) and (2.12). (b) If u<sup>φ</sup> = u<sup>φ′</sup>, then by (2.13) (Dφ : Dφ<sup>′</sup>) = u<sup>φ</sup>(u<sup>φ′</sup>)<sup>∗</sup> = <strong>1</strong>, so φ = φ<sup>′</sup> by (2.14). (c) By the chain rule, covariance (2.15) with α = Ad(w), and (2.16),

![Original notation or diagram, page 12](assets/entropy-cohomology/page-012-detail-04.png)

(d) If φ<sup>′</sup> = φ<sup>w</sup> with<sub>′</sub> w<sub>w</sub>∈ G, the classes agree by (c). Conversely, if <img src="assets/entropy-cohomology/inline-012-0930-0819.png" width="127" alt="Typeset mathematical expression" /> with w ∈ G, then u<sup>φ</sup> = u<sup>φ</sup> by (c), and φ<sup>′</sup> = φ<sup>w</sup> by (b). The last statement is the case φ<sup>′</sup> = ψ,

![Original notation or diagram, page 12](assets/entropy-cohomology/page-012-detail-05.png)

Thus <img src="assets/entropy-cohomology/inline-012-1034-0238.png" width="65" alt="Typeset mathematical expression" /> contains the set of unitary orbits of faithful normal states, with the orbit of ψ as base point. Connes’ converse [24, 25] characterises the cocycles that arise in this way, the CRN cocycles, by a relative KMS condition. We now make this analytic structure explicit, since it carries the quantitative information.

### 3.3 Analytic continuation and Rényi divergences

<strong>Proposition 3.3</strong> (Analytic structure of a CRN cocycle)<strong>.</strong> <em>Let</em> φ, ψ <em>be faithful normal states,</em> u = (Dφ : Dψ)<em>, and</em>

![Equation 3.4, page 12](assets/entropy-cohomology/page-012-detail-06.png)

<em>Then</em> F<sub>φ,ψ</sub> <em>is continuous and bounded on the closed strip and analytic in its interior, and:</em>

<em>(i)</em> F<sub>φ,ψ</sub>(t) = ψ(u<sub>t</sub>) <em>for</em> t ∈ ℝ<em>;</em>

<em>(ii)</em> F<sub>φ,ψ</sub>(t − i) = φ(u<sub>t</sub>) <em>for</em> t ∈ ℝ<em>;</em>

<em>(iii)</em> F<sub>φ,ψ</sub>(−iα) = e<sup>(α−1) φ∥ψ)</sup> ∈ (0, 1] <em>for</em> α ∈ (0, 1)<em>, and</em> F<sub>φ,ψ</sub>(0) = F<sub>φ,ψ</sub>(−i) = 1<em>;</em>

![Original notation or diagram, page 12](assets/entropy-cohomology/page-012-detail-07.png)

<!-- PDF page 13 -->
<a id="pdf-page-13"></a>

[Original page 13 · typeset view](assets/entropy-cohomology/page-013.png)

![Analytic structure of the CRN cocycle in the complex strip](assets/entropy-cohomology/figure-2.png)

Figure 2: Analytic structure of a CRN cocycle u = (Dφ : Dψ) (Proposition 3.3). The expectations of u<sub>t</sub> in ψ and in φ are the two boundary values of one function on the strip; its values on the imaginary segment are the Petz–Rényi divergences, and its derivative on the lower edge is the relative entropy.

<em>(iv) if</em> S(φ∥ψ) &lt; ∞<em>, then</em> <img src="assets/entropy-cohomology/inline-013-0639-0423.png" width="353" alt="Typeset mathematical expression" />

<em>Proof.</em> Let µ be the spectral measure of ∆<sub>φ,ψ</sub> in the vector ξ<sub>ψ</sub>. Then µ is a probability measure on (0, ∞), and <img src="assets/entropy-cohomology/inline-013-0723-0413.png" width="237" alt="Typeset mathematical expression" /> For −1 ≤ Im z ≤ 0, |λ<sup>iz</sup>| = λ<sup>− Im z</sup> ≤ 1+ λ, which is µ-integrable, so F (z) = λ<sup>iz</sup>dµ(λ) is bounded, continuous on the

![Original notation or diagram, page 13](assets/entropy-cohomology/page-013-detail-02.png)

closed strip and analytic inside, by dominated convergence. (i) By (2.10) and ∆<img src="assets/entropy-cohomology/inline-013-0780-0939.png" width="79" alt="Typeset mathematical expression" />

<img src="assets/entropy-cohomology/inline-013-0816-0142.png" width="241" alt="Typeset mathematical expression" /> (ii) Using <img src="assets/entropy-cohomology/inline-013-0816-0595.png" width="100" alt="Typeset mathematical expression" /> and <img src="assets/entropy-cohomology/inline-013-0816-0788.png" width="119" alt="Typeset mathematical expression" />

![Original notation or diagram, page 13](assets/entropy-cohomology/page-013-detail-03.png)

where the third equality is (i) with the roles of φ, ψ exchanged, and the last uses (Dψ :

![Original notation or diagram, page 13](assets/entropy-cohomology/page-013-detail-04.png)

<img src="assets/entropy-cohomology/inline-013-0961-0142.png" width="81" alt="Typeset mathematical expression" /> (iii) is the definition (2.21); positivity is clear, and F (−iα) ≤ ( λ dµ)<sup>α</sup> = 1 by Jensen’s inequality. (iv) The first equality is the convergence of Petz–Rényi divergences; the second is Petz’s formula (2.20) combined with (ii).

<em>Remark</em> 3.4<em>.</em> In finite dimensions <img src="assets/entropy-cohomology/inline-013-1077-0491.png" width="183" alt="Typeset mathematical expression" /> so <img src="assets/entropy-cohomology/inline-013-1077-0785.png" width="156" alt="Typeset mathematical expression" /> and

![Original notation or diagram, page 13](assets/entropy-cohomology/page-013-detail-05.png)

(i)–(iv) can be verified directly. The two boundary conditions (i) and (ii) are the relative KMS condition that characterises CRN cocycles among all σ<sup>ψ</sup>-cocycles.

## 4 Entanglement cohomology

### 4.1 Bipartite systems and the entanglement cocycle

Let ℳ<sub>A</sub>, ℳ ℋ<sub>A</sub>, ℋ<sub>B</sub>, and ℳ = ℳ<sub>A</sub>⊗ℳ¯ <sub>B</sub> B be von Neumann algebras in standard form on on ℋ<sub>A</sub> ⊗ℋ<sub>B</sub>, which is in standard form with J = J<sub>A</sub> ⊗ J<sub>B</sub> and natural cone containing <img src="assets/entropy-cohomology/inline-013-1380-0142.png" width="102" alt="Typeset mathematical expression" /> For a faithful normal state ω of ℳ let ω<sub>A</sub>, ω<sub>B</sub> be its marginals and

![Equation 4.1, page 13](assets/entropy-cohomology/page-013-detail-06.png)

The flow σ<sup>×</sup> is <em>local</em>: it leaves ℳ<sub>A</sub> ⊗ <strong>1</strong> and <strong>1</strong> ⊗ℳ<sub>B</sub> invariant. Let G<sub>loc</sub> ⊂ U(ℳ) be the group of local unitaries v ⊗ v<sup>′</sup>, v ∈ U(ℳ<sub>A</sub>), v<sup>′</sup> ∈ U(ℳ<sub>B</sub>).

<!-- PDF page 14 -->
<a id="pdf-page-14"></a>

[Original page 14 · typeset view](assets/entropy-cohomology/page-014.png)

<strong>Definition 4.1</strong> (Entanglement cocycle, cohomology and class)<strong>.</strong> The <em>entanglement cocycle</em>

![Equation 4.2, page 14](assets/entropy-cohomology/page-014-detail-01.png)

The <em>(modular) entanglement cohomology</em> of ω is the pointed set <img src="assets/entropy-cohomology/inline-014-0294-0812.png" width="170" alt="Typeset mathematical expression" /> and the <em>entanglement class</em> of ω is ε(ω) := [u<sup>ω</sup>] ∈ℰ(ω). The <em>global class</em> ε<sub>glob</sub>(ω) is the class of u<sup>ω</sup> in <img src="assets/entropy-cohomology/inline-014-0351-0284.png" width="70" alt="Typeset mathematical expression" />

By Theorem 3.2(a), u<sup>ω</sup> is a σ<sup>×</sup>-cocycle, so ε(ω) is well defined. The entanglement cohomology depends on ω only through its marginals, which fix the coefficient flow σ<sup>×</sup>; the class depends on ω itself.

### 4.2 Detection

<strong>Theorem 4.2</strong> (Detection)<strong>.</strong> <em>For a faithful normal state</em> ω <em>of</em> ℳ<sub>A</sub> ⊗ℳ¯ <sub>B</sub> <em>the following are equivalent:</em>

<em>(i)</em> ε(ω) <em>is trivial;</em>

<em>(ii)</em> <img src="assets/entropy-cohomology/inline-014-0698-0200.png" width="52" alt="Typeset mathematical expression" /> <em>for all</em> t<em>;</em>

<em>(iii)</em> ω = ω<sub>A</sub> ⊗ ω<sub>B</sub><em>;</em>

![Original notation or diagram, page 14](assets/entropy-cohomology/page-014-detail-02.png)

<em>(v)</em> I<sub>α</sub>(A:B) := D<sub>α</sub>(ω∥ω<sub>A</sub> ⊗ ω<sub>B</sub>) = 0 <em>for some (equivalently, all)</em> α ∈ (0, 1)<em>.</em>

<em>If</em> ℳ<sub>A</sub> <em>is a factor, they are also equivalent to:</em>

<em>(vi)</em> <img src="assets/entropy-cohomology/inline-014-0942-0200.png" width="177" alt="Typeset mathematical expression" /> <em>for all</em> t<em>;</em>

<em>(vii) there is a normal conditional expectation</em> E : ℳ →ℳ<sub>A</sub> ⊗ <strong>1</strong> <em>with</em> ω ◦ E = ω<em>.</em>

<em>Proof.</em> (ii)⇒(i) is clear, and (ii)⇔(iii) is (2.14). (i)⇒(iii): by Theorem 3.2(d) with <img src="assets/entropy-cohomology/inline-014-1040-0966.png" width="60" alt="Typeset mathematical expression" /> and G = G<sub>loc</sub>, triviality means ω = (ω<sup>×</sup>)<sup>g</sup> for some <img src="assets/entropy-cohomology/inline-014-1069-0675.png" width="267" alt="Typeset mathematical expression" /> Then ω is a product state, so it equals the product of its marginals. (iii)⇔(iv)⇔(v) holds because S and D<sub>α</sub> vanish only on equal states. (iii)⇔(vi) ⇔(vii) for factors is the case of a single central summand in Theorem 5.6 below.

<strong>Proposition 4.3</strong> (Global class in finite dimensions)<strong>.</strong> <em>If</em> ℳ<sub>A</sub>, ℳ<sub>B</sub> <em>are finite-dimensional, then</em> ε<sub>glob</sub>(ω) <em>is trivial if and only if</em> ω = ω<sub>A</sub> ⊗ ω<sub>B</sub><em>.</em>

<em>Proof.</em> By Theorem 3.2(d) with G = U(ℳ), triviality means that ρ<sub>ω</sub> is unitarily equivalent to ρ<sub>ωA</sub> ⊗ ρ<sub>ωB</sub> . Then the von Neumann entropies agree, S(ρ<sub>ω</sub>) = S(ρ<sub>ωA</sub>) + S(ρ<sub>ωB</sub> ), so I(A:B) = S(ρ<sub>ωA</sub>) + S(ρ<sub>ωB</sub> ) − S(ρ<sub>ω</sub>) = 0 and ω is a product.

<em>Remark</em> 4.4<em>.</em> The proof uses finiteness of von Neumann entropies. Whether a correlated faithful state of a type III tensor product can be unitarily equivalent to the product of its marginals is open; this is why the local gauge group is the natural one in general.

<!-- PDF page 15 -->
<a id="pdf-page-15"></a>

[Original page 15 · typeset view](assets/entropy-cohomology/page-015.png)

![Modular dressing of the flow and its factorization](assets/entropy-cohomology/figure-3.png)

Figure 3: Modular dressing (Theorem 4.5). Left: the global modular flow factors as the local, product flow followed by conjugation with the entanglement cocycle. Right: the local modular data of the two subsystems are uncorrelated; all correlation is carried by

![Original notation or diagram, page 15](assets/entropy-cohomology/page-015-detail-02.png)

### 4.3 Tomita–Takesaki structure

<strong>Theorem 4.5</strong> (Modular dressing)<strong>.</strong> <em>Let</em> u = u<sup>ω</sup><em>.</em>

<em>(a) The global modular flow is the local one dressed by</em> u<em>:</em>

![Equation 4.3, page 15](assets/entropy-cohomology/page-015-detail-03.png)

<em>(b) The global modular operator is the product of the local ones dressed by</em> u <em>and its mirror image in the commutant:</em>

![Equation 4.4, page 15](assets/entropy-cohomology/page-015-detail-04.png)

<em>(c) For any faithful normal states</em> ψ<sub>A</sub>, ψ<sub>B</sub><em>,</em>

![Equation 4.5, page 15](assets/entropy-cohomology/page-015-detail-05.png)

<em>Thus</em> u <em>is the connected part of the CRN cocycle of</em> ω <em>relative to any product reference.</em>

<em>(d) (Local covariance.) For</em> g ∈ G<sub>loc</sub><em>,</em> (ω<sup>g</sup>)<sup>×</sup> = (ω<sup>×</sup>)<sup>g</sup><em>,</em> σ<sub>t</sub><sup>(ω )</sup> = Ad(g) ◦ σ<sub>t</sub><sup>×</sup> ◦ Ad(g<sup>∗</sup>) <em>and</em>

![Original notation or diagram, page 15](assets/entropy-cohomology/page-015-detail-06.png)

<img src="assets/entropy-cohomology/inline-015-1163-0200.png" width="102" alt="Typeset mathematical expression" /> <em>Hence</em> w ↦ gwg<sup>∗</sup> <em>induces a bijection</em> ℰ(ω) →ℰ(ω<sup>g</sup>) <em>that maps</em> ε(ω)

![Original notation or diagram, page 15](assets/entropy-cohomology/page-015-detail-07.png)

<em>Proof.</em> (a) is (2.12) with ψ = ω<sup>×</sup> and (4.1). (b) is (2.18) with ∆<sub>ω</sub>× = ∆<sub>ωA</sub> ⊗ ∆<sub>ωB</sub> .

(c) By (2.13) and (2.17), (Dω : Dψ<sub>A</sub> ⊗ ψ<sub>B</sub>) = (Dω : Dω<sup>×</sup>)(Dω<sub>A</sub> ⊗ ω<sub>B</sub> : Dψ<sub>A</sub> ⊗ ψ<sub>B</sub>).

(d) For g = v ⊗ v<sup>′</sup>, the marginals of ω<sup>g</sup> are <img src="assets/entropy-cohomology/inline-015-1298-0590.png" width="21" alt="Typeset mathematical expression" /> and <img src="assets/entropy-cohomology/inline-015-1298-0672.png" width="28" alt="Typeset mathematical expression" /> the statement about flows is the uniqueness of modular groups, and the statement about cocycles is (2.15) with α = Ad(g). If u<sup>′</sup> = wuσ<sup>×</sup>(w<sup>∗</sup>), then gu<sup>′</sup>g<sup>∗</sup> = (gwg<sup>∗</sup>)(gug<sup>∗</sup>)(Ad(g)σ<sup>×</sup> Ad(g<sup>∗</sup>))(gw<sup>∗</sup>g<sup>∗</sup>), so conjugation by g respects G<sub>loc</sub>-cohomology.

In finite dimensions, with the one-sided modular Hamiltonians K<sub>ω</sub> = − log ρ<sub>ω</sub>, K<sub>A</sub> = − log ρ<sub>A</sub>, K<sub>B</sub> = − log ρ<sub>B</sub>, define the <em>connected modular Hamiltonian</em>

![Equation 4.6, page 15](assets/entropy-cohomology/page-015-detail-08.png)

<!-- PDF page 16 -->
<a id="pdf-page-16"></a>

[Original page 16 · typeset view](assets/entropy-cohomology/page-016.png)

<strong>Proposition 4.6</strong> (Generator of the entanglement cocycle)<strong>.</strong> <em>In finite dimensions</em> <img src="assets/entropy-cohomology/inline-016-0194-0995.png" width="40" alt="Typeset mathematical expression" /> <img src="assets/entropy-cohomology/inline-016-0226-0142.png" width="243" alt="Typeset mathematical expression" /> <em>and</em>

![Equation 4.7, page 16](assets/entropy-cohomology/page-016-detail-01.png)

<em>where</em> L <em>is the lautum information [48].</em>

<em>Proof.</em> Differentiate (2.19) and evaluate the expectations of log(ρ<sub>A</sub> ⊗ ρ<sub>B</sub>) − log ρ<sub>ω</sub> in ρ<sub>ω</sub> and in ρ<sub>A</sub> ⊗ ρ<sub>B</sub>.

In general, K<sub>ω</sub>, K<sub>A</sub> and K<sub>B</sub> are not separately defined for type III algebras, but the cocycle u<sup>ω</sup> is; the connected modular Hamiltonian is its (unbounded) generator.

### 4.4 Spectral invariants: the Rényi strip

<strong>Theorem 4.7</strong> (Rényi mutual informations)<strong>.</strong> <em>Let</em> F<sub>ω</sub> := F<sub>ω,ω</sub>× <em>as in</em> (3.4)<em>.</em>

<img src="assets/entropy-cohomology/inline-016-0607-0162.png" width="141" alt="Typeset mathematical expression" /> <em>and</em> <img src="assets/entropy-cohomology/inline-016-0607-0413.png" width="136" alt="Typeset mathematical expression" />

<em>(ii)</em> F<sub>ω</sub>(−iα) = e<sup>(α−1)Iα A:B)</sup> <em>for</em> α ∈ (0, 1)<em>;</em>

![Original notation or diagram, page 16](assets/entropy-cohomology/page-016-detail-02.png)

<em>(iii)</em> <img src="assets/entropy-cohomology/inline-016-0701-0200.png" width="303" alt="Typeset mathematical expression" /> <em>when</em> I(A:B) &lt; ∞<em>;</em>

<em>(iv)</em> F<sub>ω</sub>g = F<sub>ω</sub> <em>for</em> g ∈ G<sub>loc</sub><em>, so all</em> I<sub>α</sub>(A:B) <em>are local-unitary invariants;</em>

<em>(v) in finite dimensions,</em> <img src="assets/entropy-cohomology/inline-016-0799-0421.png" width="181" alt="Typeset mathematical expression" />

<em>Proof.</em> (i)–(iii) are Proposition 3.3. (iv) By Theorem 4.5(d), F<sub>ω</sub>g (t) = (ω<sup>×</sup>)<sup>g</sup>(gu<sub>t</sub>g<sup>∗</sup>) = ω<sup>×</sup>(u<sub>t</sub>) = F<sub>ω</sub>(t) for real t, and both functions are analytic in the strip. (v) follows from

Proposition 4.6.

<em>Remark</em> 4.8 (Interpretation)<em>.</em> The entanglement class records <em>whether</em> ω is correlated; the strip function F<sub>ω</sub> records <em>how much</em>. On the upper edge it is the expectation of the cocycle in the uncorrelated state, on the lower edge in the correlated state, and on the imaginary segment it is the generating function of the Rényi mutual informations. The relative KMS condition, which characterises u<sup>ω</sup> among all σ<sup>×</sup>-cocycles, is the statement that these are boundary values of one analytic function.

## 5 General subsystems, the quantitative obstruction and linearisation

### 5.1 The relative modular cocycle

The entanglement cocycle compares a state with the product of its marginals. For a subsystem that is not a tensor factor, the product of marginals is replaced by the state re-constructed from the subsystem along a conditional expectation. Assume Hypothesis H1. For a faithful normal state φ of ℳ write φ<sub>𝒩</sub> := φ|<sub>𝒩</sub> and

![Equation 5.1, page 16](assets/entropy-cohomology/page-016-detail-03.png)

a faithful normal E-invariant state; the second equality holds because E takes values in

![Original notation or diagram, page 16](assets/entropy-cohomology/page-016-detail-04.png)

<!-- PDF page 17 -->
<a id="pdf-page-17"></a>

[Original page 17 · typeset view](assets/entropy-cohomology/page-017.png)

<strong>Definition 5.1</strong> (Relative modular cocycle)<img src="assets/entropy-cohomology/inline-017-0194-0586.png" width="259" alt="Typeset mathematical expression" />

<strong>Proposition 5.2</strong> (Properties of the relative modular cocycle)<strong>.</strong> <em>Let</em> <img src="assets/entropy-cohomology/inline-017-0243-0836.png" width="74" alt="Typeset mathematical expression" />

<em>(a)</em> u<sub>t</sub> <em>is unitary and</em> <img src="assets/entropy-cohomology/inline-017-0296-0382.png" width="132" alt="Typeset mathematical expression" />

![Original notation or diagram, page 17](assets/entropy-cohomology/page-017-detail-01.png)

<img src="assets/entropy-cohomology/inline-017-0349-0159.png" width="155" alt="Typeset mathematical expression" /> <em>on</em> ℳ<em>; moreover</em> <img src="assets/entropy-cohomology/inline-017-0349-0575.png" width="95" alt="Typeset mathematical expression" /> <em>and</em> <img src="assets/entropy-cohomology/inline-017-0349-0763.png" width="103" alt="Typeset mathematical expression" />

![Original notation or diagram, page 17](assets/entropy-cohomology/page-017-detail-02.png)

<em>(c) The following are equivalent:</em> u<sub>t</sub> = <strong>1</strong> <em>for all</em> t<em>;</em> φ ◦ E = φ<em>;</em> E <em>is the (unique)</em> φ<em>-preserving conditional expectation onto</em> 𝒩 <em>. In this case</em> <img src="assets/entropy-cohomology/inline-017-0427-0773.png" width="94" alt="Typeset mathematical expression" />

<img src="assets/entropy-cohomology/inline-017-0478-0157.png" width="272" alt="Typeset mathematical expression" /> <em>whenever the left side is finite, and</em> S(φ∥φ<sup>E</sup>) = 0 <em>if and only if</em> u ≡ <strong>1</strong><em>.</em>

![Original notation or diagram, page 17](assets/entropy-cohomology/page-017-detail-03.png)

<em>(e) If</em> ω <em>is a faithful normal state with</em> ω◦E = ω<em>, then</em> S(φ∥ω) = S(φ<sub>𝒩</sub> ∥ω<sub>𝒩</sub> )+S(φ∥φ<sup>E</sup>)<em>.</em>

<em>Proof.</em> (a) and the first part of (b) are (2.11) and (2.12) with ψ = φ<sup>E</sup>; the second part of (b) is Lemma 2.2 with ψ = φ<sub>𝒩</sub> . (c) u ≡ <strong>1</strong> if and only if φ = φ<sup>E</sup> = φ ◦ E. If so, E is<sub>E</sub> φ-preserving, hence equal to the unique such expectation of Theorem 2.1, and σ<sup>φ</sup> = σ<sup>φ</sup> leaves 𝒩 invariant by (b). (d) is (2.20) with ψ = φ<sup>E</sup>, together with S(φ∥ψ) = 0 ⇔ φ = ψ.

(e) is Proposition 2.3.

<em>Remark</em> 5.3<em>.</em> By (b), the cocycle measures exactly how far the modular flow of φ is from the flow σ<sup>φE</sup> , which preserves the subsystem and acts on it as the modular flow of the reduced state. By (e), S(φ∥φ<sup>E</sup>) is the loss of distinguishability from any E-invariant reference under restriction to the subsystem.

<strong>Proposition 5.4</strong> (Relative entanglement class)<strong>.</strong> <em>Let</em> [u<sup>φ,E</sup>] <em>denote the class of</em> u<sup>φ,E</sup> <em>in the cohomology</em> <img src="assets/entropy-cohomology/inline-017-0932-0267.png" width="128" alt="Typeset mathematical expression" /> <em>Then this class is trivial if and only if</em> u<sup>φ,E</sup> ≡ <strong>1</strong><em>, if and only if</em> φ ◦ E = φ<em>. In the bipartite case with</em> ℳ<sub>A</sub> <em>a factor and</em> E<sub>ω</sub> := id ⊗ ω<sub>B</sub><em>,</em> u<sup>ω,Eω</sup> = u<sup>ω</sup> <em>is the entanglement cocycle.</em>

<em>Proof.</em> If [u<sup>φ,E</sup>] is trivial, Theorem 3.2(d) gives φ = (φ<sup>E</sup>)<sup>n</sup> for some n ∈ U(𝒩 ). Since E is 𝒩 -bimodular, (φ<sup>E</sup>)<sup>n</sup>(E(x)) = φ<sup>E</sup>(E(n<sup>∗</sup>xn)) = (φ<sup>E</sup>)<sup>n</sup>(x), so φ is E-invariant, i.e. φ = φ<sup>E</sup>. The converse is clear. For E<sub>ω</sub>, ω<sub>𝒩</sub> ◦ E<sub>ω</sub> = ω<sub>A</sub> ⊗ ω<sub>B</sub>.

### 5.2 Takesaki’s theorem as an obstruction to correlations

<strong>Lemma 5.5.</strong> <em>Let</em> ℳ = ℳ<sub>A</sub> ⊗ℳ¯ <sub>B</sub><em>,</em> 𝒩 = ℳ<sub>A</sub> ⊗ <strong>1</strong><em>, and let</em> E : ℳ →𝒩 <em>be a normal conditional expectation. Then</em> E(<strong>1</strong> ⊗ y) ∈𝒵(ℳ<sub>A</sub>) ⊗ <strong>1</strong> <em>for</em> y ∈ℳ<sub>B</sub><em>, and</em> E(x ⊗ y) = (x ⊗ <strong>1</strong>)E(<strong>1</strong> ⊗ y)<em>. If</em> ℳ<sub>A</sub> <em>is a factor, then</em> E = id ⊗ ψ <em>for a normal state</em> ψ <em>of</em> ℳ<sub>B</sub><em>.</em>

<em>Proof.</em> For n ∈𝒩 , <strong>1</strong> ⊗ y commutes with n, so nE(<strong>1</strong> ⊗ y) = E(n(<strong>1</strong> ⊗ y)) = E((<strong>1</strong> ⊗ y)n) = E(<strong>1</strong> ⊗ y)n. Hence E(<strong>1</strong> ⊗ y) ∈𝒩 ∩𝒩 <sup>′</sup> = 𝒵(ℳ<sub>A</sub>) ⊗ <strong>1</strong>. The second identity is the bimodule property. If 𝒵(ℳ<sub>A</sub>) = ℂ, then E(<strong>1</strong>⊗y) = ψ(y)<strong>1</strong> with ψ a normal state, and by normality

![Original notation or diagram, page 17](assets/entropy-cohomology/page-017-detail-04.png)

<strong>Theorem 5.6</strong> (Modular obstruction)<strong>.</strong> <em>Let</em> ℳ = ℳ<sub>A</sub> ⊗ℳ¯ <sub>B</sub> <em>and</em> 𝒩 = ℳ <strong>1</strong><em>, where</em>

![Original notation or diagram, page 17](assets/entropy-cohomology/page-017-detail-05.png)

ℳ<sub>A</sub> <em>has atomic centre:</em> ℳ<sub>A</sub> = <sub>j∈J</sub> z<sub>j</sub>ℳ<sub>A</sub> <em>with minimal central projections</em> z<sub>j</sub> <em>and factors</em> z<sub>j</sub>ℳ<sub>A</sub><em>. Let</em> ω <em>be a faithful normal state of</em> ℳ<em>. The following are equivalent.</em>

<!-- PDF page 18 -->
<a id="pdf-page-18"></a>

[Original page 18 · typeset view](assets/entropy-cohomology/page-018.png)

<img src="assets/entropy-cohomology/inline-018-0194-0162.png" width="114" alt="Typeset mathematical expression" /> <em>for all</em> t ∈ ℝ<em>.</em>

<em>(ii) There is a normal conditional expectation</em> E : ℳ →𝒩 <em>with</em> ω ◦ E = ω<em>.</em>

<em>(iii) There are faithful normal states</em> <img src="assets/entropy-cohomology/inline-018-0288-0534.png" width="22" alt="Typeset mathematical expression" /> <em>of</em> ℳ<sub>B</sub> <em>such that</em>

![Equation 5.2, page 18](assets/entropy-cohomology/page-018-detail-01.png)

<em>(iv)</em> <img src="assets/entropy-cohomology/inline-018-0418-0200.png" width="144" alt="Typeset mathematical expression" /> <em>with</em> <img src="assets/entropy-cohomology/inline-018-0418-0465.png" width="187" alt="Typeset mathematical expression" /> <em>faithful normal state of</em> z<sub>j</sub>ℳ<sub>A</sub> <em>(extended by zero) and</em> <img src="assets/entropy-cohomology/inline-018-0447-0440.png" width="22" alt="Typeset mathematical expression" /> <em>faithful normal states of</em> ℳ<sub>B</sub><em>.</em>

![Original notation or diagram, page 18](assets/entropy-cohomology/page-018-detail-02.png)

<em>In this case the conditional expectation of (ii) is</em>

![Equation 5.3, page 18](assets/entropy-cohomology/page-018-detail-03.png)

<em>If</em> ℳ<sub>A</sub> <em>is a factor, (i)–(iv) hold if and only if</em> ω = ω<sub>A</sub> ⊗ ω<sub>B</sub><em>, and then</em> E = id ⊗ ω<sub>B</sub><em>.</em>

<em>Proof.</em> (i)⇔(ii) is Theorem 2.1.

(ii)⇒(iii). By Lemma 5.5, E(<strong>1</strong> ⊗ y) = κ(y) ⊗ <strong>1</strong> with κ : ℳ<sub>B</sub> →𝒵(ℳ<sub>A</sub>) unital,

![Original notation or diagram, page 18](assets/entropy-cohomology/page-018-detail-04.png)

positive and normal. Writing <img src="assets/entropy-cohomology/inline-018-0711-0469.png" width="149" alt="Typeset mathematical expression" /> each <img src="assets/entropy-cohomology/inline-018-0711-0745.png" width="22" alt="Typeset mathematical expression" /> is a normal state. Then ω(x ⊗ y) = ω(E(x ⊗ y)) = ω(xκ(y) ⊗ <strong>1</strong>) = <sub>j</sub> ω<sub>j</sub><sup>B</sup>(y) ω(xz<sub>j</sub> ⊗ <strong>1</strong>). For y ≥ 0, y̸ = 0, faithfulness of ω gives 0 <img src="assets/entropy-cohomology/inline-018-0768-0380.png" width="163" alt="Typeset mathematical expression" />) with p<sub>j</sub> := ω(z<sub>j</sub> ⊗<strong>1</strong>) &gt; 0, so <img src="assets/entropy-cohomology/inline-018-0768-0903.png" width="26" alt="Typeset mathematical expression" /> is faithful.

![Original notation or diagram, page 18](assets/entropy-cohomology/page-018-detail-05.png)

(iii)⇔(iv). Put p<sub>j</sub> = ω(z<sub>j</sub> ⊗ <strong>1</strong>) and <img src="assets/entropy-cohomology/inline-018-0800-0559.png" width="179" alt="Typeset mathematical expression" /> faithfulness of ω gives p<sub>j</sub> &gt; 0 and faithfulness of <img src="assets/entropy-cohomology/inline-018-0828-0395.png" width="26" alt="Typeset mathematical expression" /> on z<sub>j</sub>ℳ<sub>A</sub>. Then (5.2) reads <img src="assets/entropy-cohomology/inline-018-0828-0710.png" width="136" alt="Typeset mathematical expression" /> on elementary

![Original notation or diagram, page 18](assets/entropy-cohomology/page-018-detail-06.png)

tensors, and both sides are normal. The converse is immediate.

(iii)⇒(ii). Define E by (5.3). Each slice <img src="assets/entropy-cohomology/inline-018-0886-0608.png" width="96" alt="Typeset mathematical expression" /> is normal, unital, completely

![Original notation or diagram, page 18](assets/entropy-cohomology/page-018-detail-07.png)

positive and ℳ<sub>A</sub>-bimodular, and the z<sub>j</sub> are central projections with <sub>j</sub> z<sub>j</sub> = <strong>1</strong>. Hence

![Original notation or diagram, page 18](assets/entropy-cohomology/page-018-detail-08.png)

E is a normal unital positive map onto 𝒩 , with E(x ⊗ <strong>1</strong>) = <sub>j</sub> z<sub>j</sub>x ⊗ <strong>1</strong> = x ⊗ <strong>1</strong> and E((x<sup>′</sup> ⊗ <strong>1</strong>)X(x<sup>′′</sup> ⊗ <strong>1</strong>)) = (x<sup>′</sup> ⊗ <strong>1</strong>)E(X)(x<sup>′′</sup> ⊗ <strong>1</strong>). By (5.2), ω ◦ E = ω on elementary tensors, hence on ℳ by normality.

If ℳ<sub>A</sub> is a factor, J is a singleton and (iv) reads ω = ω<sub>A</sub> ⊗ ω<sub>B</sub>.

<strong>Corollary 5.7</strong> (Type I systems)<strong>.</strong> <em>Let</em> ρ <em>be an invertible density matrix on</em> ℋ<sub>A</sub> ⊗ℋ<sub>B</sub><em>. Then</em> Ad(ρ<sup>it</sup>) <em>leaves</em> B(ℋ<sub>A</sub>)⊗<strong>1</strong> <em>invariant for all</em> t <em>if and only if</em> ρ = ρ<sub>A</sub> ⊗ρ<sub>B</sub><em>. In particular, every faithful state with nonzero mutual information, entangled or merely classically correlated, violates modular invariance of the subsystem.</em>

Thus the modular obstruction of Takesaki’s theorem detects <em>correlations</em>, quantified below by the mutual information, rather than entanglement in the narrow sense. When ℳ<sub>A</sub> has a centre, correlations mediated by the centre are invisible to it, in accordance with Section 10.5, where such correlations appear as relative cyclic cohomology classes.

### 5.3 Quantitative obstruction

<strong>Proposition 5.8</strong> (Mutual information as minimal conditional relative entropy)<strong>.</strong> <em>In the situation of Theorem 5.6 with</em> ℳ<sub>A</sub> <em>a factor, let</em> ω<sub>A</sub>, ω<sub>B</sub> <em>be the marginals of</em> ω <em>and</em> I<sub>ω</sub>(A:B) := S(ω∥ω<sub>A</sub> ⊗ ω<sub>B</sub>)<em>. For every faithful normal state</em> ψ <em>of</em> ℳ<sub>B</sub> <em>and</em> E<sub>ψ</sub> = id ⊗ ψ<em>,</em>

![Equation 5.4, page 18](assets/entropy-cohomology/page-018-detail-09.png)

<!-- PDF page 19 -->
<a id="pdf-page-19"></a>

[Original page 19 · typeset view](assets/entropy-cohomology/page-019.png)

<em>Hence</em> min<sub>E</sub> S(ω∥ω<sub>𝒩</sub> ◦ E) = I<sub>ω</sub>(A:B)<em>, the minimum over normal conditional expectations onto</em> 𝒩 <em>, attained exactly at</em> E = id ⊗ ω<sub>B</sub> <em>when</em> I<sub>ω</sub>(A:B) &lt; ∞<em>. The corresponding relative modular cocycle is the entanglement cocycle</em> u<sup>ω</sup><em>, and</em> (5.4) <em>is the Petz derivative of the factorisation</em> (4.5)<em>.</em>

<em>Proof.</em> ω<sub>𝒩</sub> ◦E<sub>ψ</sub>(x⊗y) = ω<sub>A</sub>(x)ψ(y), which gives the first equality; the second is Lemma 2.4 with ψ<sub>A</sub> = ω<sub>A</sub>, ψ<sub>B</sub> = ψ. By Lemma 5.5 every normal conditional expectation onto 𝒩 is some E<sub>ψ</sub>, and S(ω<sub>B</sub>∥ψ) ≥ 0 with equality if and only if ψ = ω<sub>B</sub>.

<strong>Proposition 5.9</strong> (Perturbative expansion)<strong>.</strong> <em>Let</em> ℳ <em>be finite-dimensional with faithful trace</em> τ<em>,</em> E <em>the</em> τ<em>-preserving conditional expectation onto</em> 𝒩 <em>, and</em> σ ∈𝒩 <em>an invertible density matrix, so that</em> ω = τ(σ · ) <em>satisfies</em> ω◦E = ω<em>. Let</em> ρ<sub>ε</sub> <em>be a smooth curve of invertible density matrices with</em> ρ<sub>0</sub> = σ <em>and</em> ρ˙<sub>0</sub> = X<em>, and</em> φ<sub>ε</sub> = τ(ρ<sub>ε</sub> · )<em>. Write</em> K<sub>ε</sub> = − log ρ<sub>ε</sub> <em>and</em> <img src="assets/entropy-cohomology/inline-019-0543-0142.png" width="214" alt="Typeset mathematical expression" /> <em>where</em> D log<sub>σ</sub> <em>is the Fréchet derivative of</em> log <em>at</em> σ<em>. Then:</em>

<em>(a) the density of</em> <img src="assets/entropy-cohomology/inline-019-0592-0347.png" width="22" alt="Typeset mathematical expression" /> <em>is</em> E(ρ<sub>ε</sub>)<em>, and</em> <img src="assets/entropy-cohomology/inline-019-0592-0529.png" width="142" alt="Typeset mathematical expression" />

<em>(b) the generator of the relative modular cocycle is</em>

![Equation 5.5, page 19](assets/entropy-cohomology/page-019-detail-01.png)

<em>(c) with the Bogoliubov–Kubo–Mori metric</em> F<sub>σ</sub>(Y ) := τ Y D log<sub>σ</sub>(Y ) <em>,</em>

![Equation 5.6, page 19](assets/entropy-cohomology/page-019-detail-02.png)

<em>and</em> F<sub>σ</sub>(X) = F<sub>σ</sub>(E(X)) + F<sub>σ</sub>(X − E(X))<em>.</em>

<em>In particular, the second-order conditional relative entropy is strictly positive unless</em> X ∈

![Original notation or diagram, page 19](assets/entropy-cohomology/page-019-detail-03.png)

The proof is given in Appendix D. By the chain rule, (5.6) is <img src="assets/entropy-cohomology/inline-019-1023-0821.png" width="12" alt="Typeset mathematical expression" /> times the difference F<sub>σ</sub>(X) − F<sub>σ</sub>(E(X)) between the Fisher informations of the global and of the reduced perturbation; the Pythagorean identity in (c) holds because D log<sub>σ</sub> commutes with E when σ ∈𝒩 .

### 5.4 Linearised entanglement cohomology

We now linearise the entanglement cocycle at a product state. Let ℳ<sub>A</sub>, ℳ<sub>B</sub> be finite-dimensional with traces Tr, and let χ = σ<sub>A</sub> ⊗ σ<sub>B</sub> be a faithful product density. Write <img src="assets/entropy-cohomology/inline-019-1281-0142.png" width="235" alt="Typeset mathematical expression" /> for the modular derivation.

<strong>Definition 5.10</strong> (Linearised entanglement cohomology)<strong>.</strong> A <em>linear</em> σ<sup>χ</sup><em>-cocycle</em> is a differentiable map c : ℝ →ℳ<sub>sa</sub> with <img src="assets/entropy-cohomology/inline-019-1354-0538.png" width="146" alt="Typeset mathematical expression" /> Every such cocycle is c<sub>t</sub> =

![Original notation or diagram, page 19](assets/entropy-cohomology/page-019-detail-04.png)

<img src="assets/entropy-cohomology/inline-019-1383-0151.png" width="72" alt="Typeset mathematical expression" /> with h = c˙<sub>0</sub>, so Z<sub>lin</sub> = ℳ<sub>sa</sub>. The local coboundaries are <img src="assets/entropy-cohomology/inline-019-1383-0844.png" width="109" alt="Typeset mathematical expression" /> with

![Original notation or diagram, page 19](assets/entropy-cohomology/page-019-detail-05.png)

x ∈ (ℳ<sub>A</sub> ⊗ <strong>1</strong> + <strong>1</strong> ⊗ℳ<sub>B</sub>)<sub>sa</sub>, with generators h = −δ<sub>χ</sub>(x). The <em>linearised entanglement cohomology</em> is <img src="assets/entropy-cohomology/inline-019-1441-0521.png" width="212" alt="Typeset mathematical expression" />

![Equation 5.7, page 19](assets/entropy-cohomology/page-019-detail-06.png)

and the global version <img src="assets/entropy-cohomology/inline-019-1514-0376.png" width="206" alt="Typeset mathematical expression" /> uses all self-adjoint x.

<!-- PDF page 20 -->
<a id="pdf-page-20"></a>

[Original page 20 · typeset view](assets/entropy-cohomology/page-020.png)

The linear coboundaries are the derivatives at ε = 0 of the nonabelian coboundaries <img src="assets/entropy-cohomology/inline-020-0223-0142.png" width="70" alt="Typeset mathematical expression" /> with w<sub>ε</sub> = e<sup>−iεx</sup>, so (5.7) is the tangent space of ℰ at the trivial class.

For a traceless self-adjoint perturbation X with marginals X<sub>A</sub> = Tr<sub>B</sub> X, X<sub>B</sub> = Tr<sub>A</sub> X, define its <em>connected part</em>

![Equation 5.8, page 20](assets/entropy-cohomology/page-020-detail-01.png)

and the first-order connected modular Hamiltonian <img src="assets/entropy-cohomology/inline-020-0386-0674.png" width="151" alt="Typeset mathematical expression" />

<strong>Theorem 5.11</strong> (Linearised entanglement class)<strong>.</strong> <em>Let</em> ρ<sub>ε</sub> <em>be a smooth curve of faithful densities with</em> ρ<sub>0</sub> = χ <em>and</em> ρ˙<sub>0</sub> = X<em>, and let</em> u<sup>(ε)</sup> <em>be the entanglement cocycle of</em> ρ<sub>ε</sub><em>.</em>

<img src="assets/entropy-cohomology/inline-020-0513-0157.png" width="163" alt="Typeset mathematical expression" /> <em>is a linear</em> σ<sup>χ</sup><em>-cocycle with generator</em> h = −δK<sub>c</sub> = D log<sub>χ</sub>(X<sub>c</sub>)<em>, where</em> D log<sub>χ</sub> <em>is the Fréchet derivative of</em> log <em>at</em> χ<em>.</em>

<em>(b) The class</em> <img src="assets/entropy-cohomology/inline-020-0591-0306.png" width="94" alt="Typeset mathematical expression" /> <em>vanishes if and only if</em> X<sub>c</sub> = 0<em>. The class</em> <img src="assets/entropy-cohomology/inline-020-0591-0883.png" width="120" alt="Typeset mathematical expression" /> <em>vanishes if and only if</em> X<sub>c</sub> = i[y, χ] <em>for some self-adjoint</em> y<em>, i.e. if the connected part is a first-order unitary rotation of</em> χ<em>.</em>

<em>(c) The Bogoliubov–Kubo–Mori metric</em> F<sub>χ</sub>(Y ) = Tr(Y D log<sub>χ</sub> Y ) <em>splits as</em> F<sub>χ</sub>(X) = F<sub>σA</sub>(X<sub>A</sub>) + F<sub>σB</sub> (X<sub>B</sub>) + F<sub>χ</sub>(X<sub>c</sub>)<em>, and</em>

![Equation 5.9, page 20](assets/entropy-cohomology/page-020-detail-02.png)

<em>Proof.</em> (a) Differentiating <img src="assets/entropy-cohomology/inline-020-0870-0416.png" width="151" alt="Typeset mathematical expression" /> at ε = 0, where u<sup>(0)</sup> = <strong>1</strong> and σ<sup>(ε)</sup> = σ<sup>ρε,A⊗ρε,B</sup> fixes <strong>1</strong>, gives the cocycle identity. From <img src="assets/entropy-cohomology/inline-020-0903-0698.png" width="215" alt="Typeset mathematical expression" /> and

![Original notation or diagram, page 20](assets/entropy-cohomology/page-020-detail-03.png)

Duhamel’s formula, <img src="assets/entropy-cohomology/inline-020-0932-0359.png" width="123" alt="Typeset mathematical expression" /> with h = D log<sub>χ</sub>(X) − D log<sub>σA</sub>(X<sub>A</sub>) ⊗ <strong>1</strong> − <strong>1</strong> ⊗

![Original notation or diagram, page 20](assets/entropy-cohomology/page-020-detail-04.png)

D log<sub>σB</sub> (X<sub>B</sub>) = −δK<sub>c</sub>. Since log(σ<sub>A</sub> ⊗ σ<sub>B</sub>) = log σ<sub>A</sub> ⊗ <strong>1</strong> + <strong>1</strong> ⊗ log σ<sub>B</sub>, we have D log<sub>χ</sub>(X<sub>A</sub> ⊗ σ<sub>B</sub>) = D log<sub>σA</sub>(X<sub>A</sub>) ⊗ <strong>1</strong> and similarly for B, so h = D log<sub>χ</sub>(X<sub>c</sub>).

(b) For self-adjoint y, δ<sub>χ</sub>(y) = i[log χ, y] = −iD log<sub>χ</sub>([y, χ]), as one sees by differentiating log(e<sup>sy</sup>χe<sup>−sy</sup>) = e<sup>sy</sup> log χ e<sup>−sy</sup>. Since D log<sub>χ</sub> is invertible, h = −δ<sub>χ</sub>(y) if and only if X<sub>c</sub> = i[y, χ], which proves the global statement. For the local statement let y = a⊗<strong>1</strong>+<strong>1</strong>⊗b. Then i[y, χ] = i[a, σ<sub>A</sub>] ⊗ σ<sub>B</sub> + σ<sub>A</sub> ⊗ i[b, σ<sub>B</sub>], whose partial traces are i[a, σ<sub>A</sub>] and i[b, σ<sub>B</sub>]. Since X<sub>c</sub> has vanishing partial traces, X<sub>c</sub> = i[y, χ] forces [a, σ<sub>A</sub>] = [b, σ<sub>B</sub>] = 0 and hence

![Original notation or diagram, page 20](assets/entropy-cohomology/page-020-detail-05.png)

(c) The cross terms vanish because D log<sub>χ</sub>(X<sub>A</sub> ⊗ σ<sub>B</sub>) = D log<sub>σA</sub>(X<sub>A</sub>) ⊗ <strong>1</strong>, Tr X<sub>A</sub> = Tr X<sub>B</sub> = 0 and the partial traces of X<sub>c</sub> vanish. By Lemma 2.4, I(A:B)<sub>ρε</sub> = S(ρ<sub>ε</sub>∥χ) − S(ρ<sub>ε,A</sub>∥σ<sub>A</sub>) − S(ρ<sub>ε,B</sub>∥σ<sub>B</sub>), and each term has the expansion <img src="assets/entropy-cohomology/inline-020-1252-0748.png" width="97" alt="Typeset mathematical expression" />) (Appendix D).

![Original notation or diagram, page 20](assets/entropy-cohomology/page-020-detail-06.png)

<em>Remark</em> 5.12<em>.</em> The global linearised class misses entangling unitary rotations, which change the marginals only at second order; this is why the local gauge group is the natural one, in line with Proposition 4.3 at the nonlinear level. The map X<sub>c</sub> ↦ [h] is injective on connected perturbations, and the second-order mutual information is the Bogoliubov– Kubo–Mori norm of the class representative. Thus the linearised entanglement cohomology is a vector space carrying a canonical positive-definite metric, the Fisher information of correlations.

<!-- PDF page 21 -->
<a id="pdf-page-21"></a>

[Original page 21 · typeset view](assets/entropy-cohomology/page-021.png)

## 6 Multipartite entanglement cohomology

### 6.1 The partition lattice

Let ℳ = ℳ<sub>1</sub> ⊗· · ·¯ ⊗ℳ¯ <sub>n</sub> and let Π<sub>n</sub> be the lattice of set partitions of {1, . . . , n}, ordered by refinement: π ≤ π<sup>′</sup> if every block of π is contained in a block of π<sup>′</sup>. The finest partition is ˆ0 = {{1}, . . . , {n}} and the coarsest is ˆ1 = {{1, . . . , n}}. For a faithful normal state ω and a block b let ω<sub>b</sub> be the marginal on ℳ<sub>b</sub> = ⊗¯ <sub>i∈b</sub>ℳ<sub>i</sub>, and set

![Equation 6.1, page 21](assets/entropy-cohomology/page-021-detail-01.png)

<strong>Definition 6.1</strong> (Multipartite cocycles and classes)<strong>.</strong> For π ≤ π<sup>′</sup> let c(π<sup>′</sup>, π)<sub>t</sub> := (Dω<sup>π′</sup> : Dω<sup>π</sup>)<sub>t</sub>. The π<em>-entanglement class</em> of ω is <img src="assets/entropy-cohomology/inline-021-0538-0576.png" width="253" alt="Typeset mathematical expression" /> For n = 2 and π = ˆ0 this is the entanglement class of Definition 4.1.

<strong>Proposition 6.2</strong> (Multiplicative cocycle on Π<sub>n</sub>)<strong>.</strong> <em>For</em> π ≤ π<sup>′</sup> ≤ π<sup>′′</sup><em>:</em>

<em>(i)</em> c(π, π) = <strong>1</strong> <em>and</em> c(π<sup>′′</sup>, π)<sub>t</sub> = c(π<sup>′′</sup>, π<sup>′</sup>)<sub>t</sub> c(π<sup>′</sup>, π)<sub>t</sub><em>;</em>

<em>(ii) (locality)</em> c(π<sup>′</sup>, π)<sub>t</sub> = <sub>b∈π</sub>′ Dω<sub>b</sub> : D <sub>c∈π, c⊆b</sub> ω<sub>c t</sub><em>, so</em> c(π<sup>′</sup>, π) <em>is a tensor product,</em>

![Original notation or diagram, page 21](assets/entropy-cohomology/page-021-detail-02.png)

<em>over the blocks of</em> π<sup>′</sup><em>, of the entanglement cocycles of the induced partitions of those blocks;</em>

<em>(iii)</em> c(π<sup>′</sup>, π) <em>is a</em> σ<sup>ωπ</sup> <em>-cocycle and</em> <img src="assets/entropy-cohomology/inline-021-0820-0495.png" width="191" alt="Typeset mathematical expression" />

![Original notation or diagram, page 21](assets/entropy-cohomology/page-021-detail-03.png)

<em>(iv)</em> c(π<sup>′</sup>, π) ≡ <strong>1</strong> <em>if and only if</em> ω<sup>π′</sup> = ω<sup>π</sup><em>.</em>

<em>Proof.</em> (i) is (2.13). (ii) follows from (2.17), since ω<sup>π</sup> = <sub>b∈π</sub>′ ω<sub>b</sub> and ω<sup>π</sup> = <sub>b∈π</sub>′ <sub>c⊆b</sub> ω<sub>c</sub>.

![Original notation or diagram, page 21](assets/entropy-cohomology/page-021-detail-04.png)

(iii) is Theorem 3.2(a), and (iv) is (2.14).

<strong>Proposition 6.3</strong> (Chain rule of multi-information)<strong>.</strong> <em>Let</em> m(π<sup>′</sup>, π) := S(ω<sup>π′</sup>∥ω<sup>π</sup>) <em>for</em> π ≤ π<sup>′</sup><em>. Then</em>

<em>(i)</em> m(π<sup>′′</sup>, π) = m(π<sup>′′</sup>, π<sup>′</sup>) + m(π<sup>′</sup>, π) <em>for</em> π ≤ π<sup>′</sup> ≤ π<sup>′′</sup><em>;</em>

<em>(ii)</em> m(π<sup>′</sup>, π) = <sub>b∈π</sub>′ T<sub>ω</sub>(π|<sub>b</sub>)<em>, where</em> T<sub>ω</sub>(π|<sub>b</sub>) = S ω<sub>b</sub>∥ <sub>c⊆b</sub> ω<sub>c</sub> <em>is the total correlation of the block</em> b <em>with respect to</em> π<em>;</em>

![Original notation or diagram, page 21](assets/entropy-cohomology/page-021-detail-05.png)

<em>(iii) when finite,</em> <img src="assets/entropy-cohomology/inline-021-1185-0328.png" width="242" alt="Typeset mathematical expression" />

![Original notation or diagram, page 21](assets/entropy-cohomology/page-021-detail-06.png)

<em>In particular, for three parties,</em> T (A:B:C) = I(AB:C) + I(A:B) = I(AC:B) + I(A:C) =

![Original notation or diagram, page 21](assets/entropy-cohomology/page-021-detail-07.png)

<em>Proof.</em> (ii) follows from additivity of relative entropy over tensor products, since ω<sup>π′</sup> and ω<sup>π</sup> both factorise over the blocks of π<sup>′</sup>. For (i), apply Lemma 2.4 to each block b of π<sup>′′</sup>,

![Original notation or diagram, page 21](assets/entropy-cohomology/page-021-detail-08.png)

with the factors given by the blocks of π<sup>′</sup> inside b and references ψ<sub>b</sub>′ = <sub>c∈π, c⊆b</sub>′ ω<sub>c</sub>:

![Original notation or diagram, page 21](assets/entropy-cohomology/page-021-detail-09.png)

Summing over b ∈ π<sup>′′</sup> and using (ii) gives (i). (iii) is Petz’s formula (2.20).

<!-- PDF page 22 -->
<a id="pdf-page-22"></a>

[Original page 22 · typeset view](assets/entropy-cohomology/page-022.png)

![The three-party partition lattice and its local cocycles](assets/entropy-cohomology/figure-4.png)

Figure 4:<sub>′</sub> The partition lattice Π<sub>3</sub>. Each arrow π → π<sup>′</sup> carries the CRN cocycle c(π<sup>′</sup>, π) = (Dω<sup>π</sup> : Dω<sup>π</sup>), which is local over the blocks of π<sup>′</sup>; its Petz derivative is the indicated mutual information. Composition along any path from ˆ0 to ˆ1 gives the same cocycle and, additively, the same total correlation.

### 6.2 Correlation profile

<strong>Proposition 6.4</strong> (Finest product decomposition)<strong>.</strong> <em>Let</em> 𝒫(ω) := {π ∈ Π<sub>n</sub> : ε<sub>π</sub>(ω) <em>is trivial</em>}<em>. Then</em> π ∈𝒫(ω) <em>if and only if</em> ω = ω<sup>π</sup><em>, and</em> 𝒫(ω) <em>is the principal filter</em> {π : π ≥ π<sub>ω</sub>} <em>generated by a unique partition</em> π<sub>ω</sub><em>, the finest partition over which</em> ω <em>factorises.</em>

<em>Proof.</em> The first statement is proved as Theorem 4.2: triviality means ω = (ω<sup>π</sup>)<sup>g</sup> with g ∈ G<sub>π</sub>, a product over π, hence equal to ω<sup>π</sup>. If ω = ω<sup>π</sup> and π<sup>′</sup> ≥ π, then each marginal ω<sub>b</sub>′ with b<sup>′</sup> ∈ π<sup>′</sup> factorises<sub>′</sub> over the blocks of π inside b<sup>′</sup>, so ω<sup>π′</sup> = ω<sup>π</sup> = ω: 𝒫(ω) is an up-set. If ω = ω<sup>π</sup> = ω<sup>π</sup> , then for b ∈ π the marginal<sub>′</sub> ω<sub>b</sub> is the restriction of <sub>b</sub>′<sub>∈π</sub>′ ω<sub>b</sub>′, which factorises over the sets b ∩ b<sup>′</sup>; hence ω = ω<sup>π∧π</sup> , and 𝒫(ω) is closed under meets. A

![Original notation or diagram, page 22](assets/entropy-cohomology/page-022-detail-02.png)

nonempty finite up-set closed under meets is a principal filter.

A state is <em>genuinely multipartite correlated</em> if π<sub>ω</sub> = ˆ1, i.e. if every ε<sub>π</sub>(ω) with π̸ = ˆ1 is nontrivial. The Rényi strips F<sub>ω,ω</sub>π of Proposition 3.3 then give a family of local-unitary invariants indexed by Π<sub>n</sub>.

<strong>Example 6.5</strong> (Noisy GHZ and W states)<strong>.</strong> For three qubits and ω<sub>p</sub> = (1−p) |Ψ⟩⟨Ψ|+p <strong>1</strong>/8 with p = 0.1, both Ψ = GHZ and Ψ = W give faithful, genuinely tripartite correlated states. Numerically (natural logarithms):

| State | T(A:B:C) | I(AB:C) | I(A:B) | I<sub>1/2</sub>(A:B) | T<sub>1/2</sub> |
|---|---:|---:|---:|---:|---:|
| GHZ | 1.6125 | 1.1178 | 0.4946 | 0.3314 | 0.9741 |
| W | 1.4754 | 1.0239 | 0.4514 | 0.2593 | 0.9250 |

[Typeset table](assets/entropy-cohomology/example-6-5-table.png)

The chain rule T = I(AB:C) + I(A:B) holds to machine precision, and the Rényi values separate the two states beyond the von Neumann quantities. Here T<sub>1/2</sub> = D<sub>1/2</sub>(ω∥ω<sub>A</sub> ⊗

![Original notation or diagram, page 22](assets/entropy-cohomology/page-022-detail-04.png)

### 6.3 Relation to information cohomology

In the information cohomology of Baudot and Bennequin [1], Shannon entropy is a 1-cocycle for the conditioning action of a monoid of partitions, and mutual information is a coboundary for the trivial action. In the present setting:

<!-- PDF page 23 -->
<a id="pdf-page-23"></a>

[Original page 23 · typeset view](assets/entropy-cohomology/page-023.png)

• The scalar function m is a 1-cocycle on Π<sub>n</sub> with trivial coefficients (Proposition 6.3(i)). Since Π<sub>n</sub> has a top element, it is a coboundary: m(π<sup>′</sup>, π) = M(π) − M(π<sup>′</sup>) with M(π) := m(ˆ1, π), the multi-information of ω with respect to π. This mirrors the statement that mutual information is a coboundary.

• The operator-valued cocycle c is likewise a groupoid coboundary, c(π<sup>′</sup>, π) = c(ˆ1, π<sup>′</sup>)<sup>∗</sup>c(ˆ1, π Its content lies in two structures with no classical counterpart: the locality (Proposition 6.2(ii)), and the fact that c(π<sup>′</sup>, π) is a cocycle for the <em>modular action</em> σ<sup>ωπ</sup> , whose classes modulo G<sub>π</sub> detect factorisation (Proposition 6.4).

• The modular action plays the role of Baudot–Bennequin’s conditioning action. Classically, if all algebras are commutative, the modular flows are trivial, c(π<sup>′</sup>, π)<sub>t</sub> = (ρ<sub>π</sub>′/ρ<sub>π</sub>)<sup>it</sup> is the it-th power of the likelihood ratio, and its Petz derivative is the Kullback–Leibler divergence, whose chain rule is the classical chain rule of multi-information.

Constructing a cochain complex on Πn with modular coefficients whose higher cohomology carries genuinely multipartite information is an open problem (Section 13).

## 7 Type III algebras and quantum field theory

Nothing in Sections 3–6, apart from statements explicitly labelled finite-dimensional, uses traces or density matrices. This is the reason for placing the CRN cocycle at the centre: it is the only object comparing two states that exists for every von Neumann algebra.

<strong>Corollary 7.1</strong> (Vacuum entanglement class for split regions)<strong>.</strong> <em>Let</em> 𝒪 ↦𝒜(𝒪) <em>be a local net with the split property for double cones</em> 𝒪<sub>1</sub> ⋐ 𝒪<sub>2</sub><em>, so that</em> ℳ := 𝒜(𝒪<sub>1</sub>) ∨𝒜(𝒪<sub>2</sub>) =

![Original notation or diagram, page 23](assets/entropy-cohomology/page-023-detail-01.png)

𝒜(𝒪<sub>1</sub>) ⊗𝒜¯ (𝒪<sub>2</sub>)<sup>′</sup> <em>spatially [22]. Let</em> ω <em>be the vacuum, and assume it is correlated across the split:</em> ω(ab)̸ = ω(a)ω(b) <em>for some</em> a ∈𝒜(𝒪<sub>1</sub>)<em>,</em> b ∈𝒜(𝒪<sub>2</sub>)<sup>′</sup><em>. Then:</em>

<em>(i)</em> ω|<sub>ℳ</sub> <em>is faithful, and its entanglement class</em> ε(ω) <em>is nontrivial;</em>

<em>(ii) the modular flow of</em> ω|<sub>ℳ</sub> <em>is the product of the local modular flows of</em> 𝒜(𝒪<sub>1</sub>) <em>and</em> 𝒜(𝒪<sub>2</sub>)<sup>′</sup> <em>dressed by</em> u<sup>ω</sup><em>, as in</em> (4.3)<em>, and</em> u<sup>ω</sup> <em>is not trivial;</em>

<em>(iii) if</em> 𝒜(𝒪<sub>1</sub>) <em>is a factor, there is no vacuum-preserving normal conditional expectation</em>

![Original notation or diagram, page 23](assets/entropy-cohomology/page-023-detail-02.png)

<em>(iv) the vacuum Petz–Rényi mutual informations</em> I<sub>α</sub><em>,</em> α ∈ (0, 1)<em>, are encoded in the strip function</em> F<sub>ω</sub> <em>of Theorem 4.7, and they are finite and positive, whereas</em> I(A:B) <em>itself may be infinite.</em>

<em>Proof.</em> Let <img src="assets/entropy-cohomology/inline-023-1344-0249.png" width="100" alt="Typeset mathematical expression" /> be a nonempty open double cone. By locality, 𝒜(𝒪) ⊂𝒜(𝒪<sub>1</sub>)

![Original notation or diagram, page 23](assets/entropy-cohomology/page-023-detail-03.png)

𝒜(𝒪<sub>2</sub>) = ℳ<sup>′</sup>. The vacuum vector is cyclic for 𝒜(𝒪) by the Reeh–Schlieder theorem, hence cyclic for ℳ<sup>′</sup> and separating for ℳ, so ω|<sub>ℳ</sub> is faithful. Under the split isomorphism, ω|<sub>ℳ</sub> is not a product state, and Theorems 4.2, 4.5 and 4.7 apply. Finiteness in (iv) holds

![Original notation or diagram, page 23](assets/entropy-cohomology/page-023-detail-04.png)

because F<sub>ω</sub>(−iα) = λ<sup>α</sup>dµ &gt; 0 for the spectral probability measure µ in the proof of

Proposition 3.3.

<!-- PDF page 24 -->
<a id="pdf-page-24"></a>

[Original page 24 · typeset view](assets/entropy-cohomology/page-024.png)

<em>Remark</em> 7.2 (Geometric and non-geometric modular flow)<em>.</em> In a conformal field theory the vacuum modular flow of a single double cone is geometric [51]. By (4.3), the modular flow of two separated regions is the product of the two geometric flows dressed by u<sup>ω</sup>. The entanglement cocycle therefore isolates precisely the non-geometric, non-local part of the modular flow of multicomponent regions, which is known explicitly for free fermions in two dimensions [52].

<em>Remark</em> 7.3 (What cyclic cohomology cannot see)<em>.</em> Type III algebras carry no nonzero bounded traces (Lemma 10.7), so the ordinary cyclic cohomology of the von Neumann algebras is blind in degree zero (Remark 10.8). Every faithful normal state, however, is a twisted trace for its analytically continued modular flow, and the entanglement cocycle at t = i intertwines the relevant twists (Section 8).

## 8 The cocycle at t = i: twisted traces

Ordinary cyclic cohomology starts from traces, and type III algebras have none (Lemma 10.7). Every faithful normal state, however, is a trace twisted by its analytically continued modular flow. This places modular data in the cyclic structure itself, as in twisted cyclic cohomology [37, 38].

### 8.1 Twisted cyclic cohomology

Let θ be an algebra automorphism of a unital algebra 𝒜. Following [37], let <img src="assets/entropy-cohomology/inline-024-0820-0949.png" width="49" alt="Typeset mathematical expression" /> be the (n + 1)-linear functionals with φ ◦ θ<sup>⊗(n+1)</sup> = φ, and define

![Original notation or diagram, page 24](assets/entropy-cohomology/page-024-detail-01.png)

(b<sub>θ</sub>φ)(a<sub>0</sub>, . . . , a<sub>n+1</sub>) = (−1)<sup>i</sup>φ(. . . , a<sub>i</sub>a<sub>i+1</sub>, . . .) + (−1)<sup>n+1</sup>φ θ(a<sub>n+1</sub>)a<sub>0</sub>, a<sub>1</sub>, . . . , a<sub>n</sub> ,

![Equations 8.1, 8.2, page 24](assets/entropy-cohomology/page-024-detail-02.png)

Then <img src="assets/entropy-cohomology/inline-024-1048-0204.png" width="133" alt="Typeset mathematical expression" /> on <img src="assets/entropy-cohomology/inline-024-1048-0432.png" width="27" alt="Typeset mathematical expression" /> and b<sub>θ</sub> preserves <img src="assets/entropy-cohomology/inline-024-1048-0655.png" width="147" alt="Typeset mathematical expression" /> its cohomology is the twisted cyclic cohomology <img src="assets/entropy-cohomology/inline-024-1077-0446.png" width="73" alt="Typeset mathematical expression" /> For θ = id one recovers HC<sup>•</sup>(𝒜). In degree zero, <img src="assets/entropy-cohomology/inline-024-1106-0142.png" width="57" alt="Typeset mathematical expression" />) consists of the θ-twisted traces: functionals τ with τ ◦θ = τ and τ(ab) = τ(θ(b)a).

### 8.2 KMS states are twisted traces

<strong>Lemma 8.1.</strong> <em>Let</em> ψ <em>be a faithful normal state of</em> ℳ <em>and let</em> 𝒜 <em>satisfy Hypothesis H3 for</em> ψ<em>. Then</em> <img src="assets/entropy-cohomology/inline-024-1247-0237.png" width="78" alt="Typeset mathematical expression" /> <em>is an algebra automorphism of</em> 𝒜 <em>with inverse</em> <img src="assets/entropy-cohomology/inline-024-1247-0832.png" width="119" alt="Typeset mathematical expression" /> <em>and</em>

![Equation 8.3, page 24](assets/entropy-cohomology/page-024-detail-03.png)

<em>Hence</em> ψ|<sub>𝒜</sub> <em>defines a nonzero class in</em> <img src="assets/entropy-cohomology/inline-024-1347-0528.png" width="74" alt="Typeset mathematical expression" />

<em>Proof.</em> For entire analytic elements, <img src="assets/entropy-cohomology/inline-024-1396-0525.png" width="83" alt="Typeset mathematical expression" /> is entire and <img src="assets/entropy-cohomology/inline-024-1396-0793.png" width="183" alt="Typeset mathematical expression" /> <img src="assets/entropy-cohomology/inline-024-1425-0142.png" width="75" alt="Typeset mathematical expression" />), so θ<sub>ψ</sub> is an automorphism of 𝒜. Since <img src="assets/entropy-cohomology/inline-024-1425-0648.png" width="83" alt="Typeset mathematical expression" />, analytic continuation gives <img src="assets/entropy-cohomology/inline-024-1454-0142.png" width="90" alt="Typeset mathematical expression" /> For b<sup>′</sup> ∈𝒜, the KMS function <img src="assets/entropy-cohomology/inline-024-1454-0602.png" width="154" alt="Typeset mathematical expression" /> is entire, and (2.7) at t = 0 gives <img src="assets/entropy-cohomology/inline-024-1485-0260.png" width="154" alt="Typeset mathematical expression" /> Setting b<sup>′</sup> = θ<sub>ψ</sub>(b) yields (8.3). In degree zero there are no coboundaries, so [ψ]̸ = 0.

<!-- PDF page 25 -->
<a id="pdf-page-25"></a>

[Original page 25 · typeset view](assets/entropy-cohomology/page-025.png)

In finite dimensions <img src="assets/entropy-cohomology/inline-025-0194-0400.png" width="281" alt="Typeset mathematical expression" /> Equivalently ψ(ab) =

![Original notation or diagram, page 25](assets/entropy-cohomology/page-025-detail-01.png)

<img src="assets/entropy-cohomology/inline-025-0229-0142.png" width="90" alt="Typeset mathematical expression" /> with the convention <img src="assets/entropy-cohomology/inline-025-0229-0498.png" width="66" alt="Typeset mathematical expression" /> and <img src="assets/entropy-cohomology/inline-025-0229-0651.png" width="24" alt="Typeset mathematical expression" /> must not be interchanged. For a type III factor, Lemma 10.7 shows that HC<sup>0</sup>(ℳ) = 0, whereas <img src="assets/entropy-cohomology/inline-025-0262-0781.png" width="68" alt="Typeset mathematical expression" />) always contains [ψ]: twisted cyclic cohomology detects what ordinary cyclic cohomology misses.

### 8.3 Inner twists and the relative modular cocycle

<strong>Lemma 8.2</strong> (Transfer along inner twists)<strong>.</strong> <em>Let</em> θ <em>be an automorphism of</em> 𝒜<em>,</em> v ∈𝒜 <em>invertible, and</em> θ<sup>′</sup> = Ad(v) ◦ θ<em>. Then</em> T<sub>v</sub>(τ) := τ(v<sup>−1</sup> · ) <em>is a bijection from</em> θ<em>-twisted traces onto</em> θ<sup>′</sup><em>-twisted traces, with inverse</em> T<sub>v</sub>−1<em>.</em>

<em>Proof.</em> Let τ be a θ-twisted trace and τ <sup>′</sup> = T<sub>v</sub>τ. Using τ(xy) = τ(θ(y)x) with x = v<sup>−1</sup>a,

![Original notation or diagram, page 25](assets/entropy-cohomology/page-025-detail-02.png)

and similarly τ <sup>′</sup>(θ<sup>′</sup>(a)) = τ(θ(a)v<sup>−1</sup>) = τ(v<sup>−1</sup>a) = τ <sup>′</sup>(a). Since θ = Ad(v<sup>−1</sup>) ◦ θ<sup>′</sup>, the map T<sub>v</sub>−1 is the inverse.

<strong>Proposition 8.3</strong> (Finite dimensions)<strong>.</strong> <em>In the setting of Proposition 5.9, let</em> φ <em>be a faithful state with density</em> ρ<em>,</em> ψ := φ<sup>E</sup> <em>with density</em> E(ρ)<em>, and let</em> u<sub>z</sub> = ρ<sup>iz</sup>E(ρ)<sup>−iz</sup> <em>be the entire extension of the relative modular cocycle. Then:</em>

<em>(i)</em> θ<sub>φ</sub> = Ad(u<sub>i</sub>) ◦ θ<sub>ψ</sub><em>, where</em> u<sub>i</sub> = ρ<sup>−1</sup>E(ρ)<em>;</em>

<em>(ii)</em> φ = T<sub>ui</sub>(ψ)<em>, that is,</em> <img src="assets/entropy-cohomology/inline-025-0831-0414.png" width="122" alt="Typeset mathematical expression" /> <em>where</em> <img src="assets/entropy-cohomology/inline-025-0831-0660.png" width="111" alt="Typeset mathematical expression" /> <em>is a (non-self-adjoint) noncommutative Radon–Nikodym derivative of</em> φ <em>with respect to</em> ψ<em>;</em>

<em>(iii)</em> θ<sub>ψ</sub>(𝒩 ) = 𝒩 <em>and</em> θ<sub>ψ</sub>|<sub>𝒩</sub> = θ<sub>φ𝒩</sub> <em>, so</em> φ<sub>𝒩</sub> <em>is a</em> θ<sub>φ𝒩</sub> <em>-twisted trace on</em> 𝒩 <em>whose image under</em>

![Original notation or diagram, page 25](assets/entropy-cohomology/page-025-detail-03.png)

<em>Proof.</em> (i) Analytic continuation of <img src="assets/entropy-cohomology/inline-025-0981-0508.png" width="129" alt="Typeset mathematical expression" /> to t = i. Directly: Ad(ρ<sup>−1</sup>E(ρ)) ◦ Ad(E(ρ)<sup>−1</sup>) = Ad(ρ<sup>−1</sup>). (ii) <img src="assets/entropy-cohomology/inline-025-1010-0443.png" width="274" alt="Typeset mathematical expression" /> (iii) E(ρ) ∈𝒩 , and the density of φ<sub>𝒩</sub> with respect to τ|<sub>𝒩</sub> is E(ρ).

Proposition 8.3 makes precise the heuristic that the Connes cocycle replaces the ratio of density matrices: the global state is the transfer, along the analytically continued relative modular cocycle, of the twisted trace ψ = φ<sup>E</sup> canonically attached to the reduced state. The twist θ<sub>ψ</sub> preserves the subsystem, so the relative twisted complex <img src="assets/entropy-cohomology/inline-025-1170-0933.png" width="83" alt="Typeset mathematical expression" /> and its long exact sequence are defined (the proof of Theorem 9.6 carries over with b<sub>θψ</sub> in place of b, using that E commutes with σ<sup>ψ</sup> because ψ ◦ E = ψ [25]), whereas θ<sub>φ</sub> preserves the subsystem only when φ = ψ (Proposition 5.2(c)).

<strong>Proposition 8.4</strong> (Bipartite twisted traces)<strong>.</strong> <em>Let</em> ℳ<sub>A</sub>, ℳ<sub>B</sub> <em>be finite-dimensional,</em> ω <em>faithful with density</em> ρ<em>, and</em> u<sub>z</sub> = ρ<sup>iz</sup>(ρ<sub>A</sub> ⊗ ρ<sub>B</sub>)<sup>−iz</sup> <em>the entire extension of the entanglement cocycle. Then</em>

![Equation 8.4, page 25](assets/entropy-cohomology/page-025-detail-04.png)

<em>The twist</em> θ<sub>ωA</sub> ⊗ θ<sub>ωB</sub> <em>of the product of marginals is local, i.e. it preserves</em> ℳ<sub>A</sub> ⊗ <strong>1</strong> <em>and</em>

<strong>1</strong> ⊗ℳ<sub>B</sub><em>. The twist</em> θ<sub>ω</sub> <em>preserves</em> ℳ<sub>A</sub> ⊗ <strong>1</strong> <em>if and only if</em> <img src="assets/entropy-cohomology/inline-025-1485-0719.png" width="19" alt="Typeset mathematical expression" /> <em>does for all real</em> t<em>; when</em> ℳ<sub>A</sub> <em>is a factor this happens if and only if</em> ω = ω<sub>A</sub> ⊗ ω<sub>B</sub><em>.</em>

<!-- PDF page 26 -->
<a id="pdf-page-26"></a>

[Original page 26 · typeset view](assets/entropy-cohomology/page-026.png)

<em>Proof.</em> The first two identities follow as in Proposition 8.3: Ad(ρ<sup>−1</sup>(ρ<sub>A</sub> ⊗ ρ<sub>B</sub>)) ◦ Ad((ρ<sub>A</sub> ⊗ ρ<sub>B</sub>)<sup>−1</sup>) = Ad(ρ<sup>−1</sup>) and (<img src="assets/entropy-cohomology/inline-026-0223-0383.png" width="187" alt="Typeset mathematical expression" /> For x ∈ℳ<sub>A</sub> ⊗<strong>1</strong> and a linear functional

![Original notation or diagram, page 26](assets/entropy-cohomology/page-026-detail-01.png)

f vanishing on <img src="assets/entropy-cohomology/inline-026-0252-0298.png" width="170" alt="Typeset mathematical expression" /> is a finite exponential sum <sub>j</sub> c<sub>j</sub>e<sup>izνj</sup> with distinct real frequencies ν<sub>j</sub> (differences of logarithms of eigenvalues of ρ). If <img src="assets/entropy-cohomology/inline-026-0281-0860.png" width="62" alt="Typeset mathematical expression" /> preserves ℳ<sub>A</sub> ⊗ <strong>1</strong>, so do its powers <img src="assets/entropy-cohomology/inline-026-0310-0407.png" width="78" alt="Typeset mathematical expression" /> the sum then vanishes at all z = ik, which forces all c<sub>j</sub> = 0 by a Vandermonde argument, so <img src="assets/entropy-cohomology/inline-026-0338-0555.png" width="19" alt="Typeset mathematical expression" /> preserves ℳ<sub>A</sub> ⊗ <strong>1</strong> for real t. The converse is the same argument read backwards. The last statement is Theorem 4.2.

Thus, at t = i, entanglement appears as the <em>non-locality of the twist</em>: the twisted trace of the correlated state is the transfer of a local twisted trace along the analytically continued entanglement cocycle.

<em>Remark</em> 8.5<em>.</em> For general von Neumann algebras, t ↦ (Dφ : Dψ)<sub>t</sub> extends analytically to the strip <img src="assets/entropy-cohomology/inline-026-0532-0268.png" width="114" alt="Typeset mathematical expression" /> when φ ≤ c ψ [24, 25]. Reaching z = ±i requires two-sided domination and further analyticity, which we do not pursue here.

<strong>Question 8.6.</strong> (1) Does T<sub>v</sub> extend to an isomorphism <img src="assets/entropy-cohomology/inline-026-0601-0729.png" width="183" alt="Typeset mathematical expression" /> in all degrees? (2) Compute <img src="assets/entropy-cohomology/inline-026-0630-0375.png" width="89" alt="Typeset mathematical expression" /> for a smooth subalgebra of an inclusion of hyperfinite

![Original notation or diagram, page 26](assets/entropy-cohomology/page-026-detail-02.png)

type III<sub>1</sub> factors. (3) Is there a relative twisted complex for the pair (𝒜, θ<sub>φ</sub>) ⊃ (ℬ, θ<sub>φ𝒩</sub> ), built as a mapping cone of restriction composed with T<sub>u</sub>, whose degree-one obstruction class is nonzero exactly when S(φ∥φ<sup>E</sup>) &gt; 0?

## 9 The sector component: relative cyclic cohomology

Entanglement cohomology is attached to a state. This section and the next study the complementary invariant attached to the inclusion of algebras alone: the relative cyclic cohomology of ℬ ⊂𝒜. It vanishes for tensor-factor inclusions, so it does not see entanglement inside a factor, but it detects the sector structure of inclusions with a centre. Together with the sector class of a state (Section 10.5) it accounts for the classical part of the entanglement of such systems.

This section is purely algebraic. Throughout, 𝒜 is a unital algebra over ℂ and ℬ ⊂𝒜 a unital subalgebra. When we need a conditional expectation we assume a linear projection E : 𝒜 →ℬ that is a ℬ-bimodule map, as provided by Hypothesis H2. In the topological setting all cochains are continuous and E is continuous; the proofs are unchanged.

### 9.1 Hochschild and cyclic cochains

For n ≥ 0 let C<sup>n</sup>(𝒜) = Hom(𝒜<sup>⊗(n+1)</sup>, ℂ), with C<sup>−1</sup>(𝒜) = 0. The Hochschild coboundary

![Original notation or diagram, page 26](assets/entropy-cohomology/page-026-detail-03.png)

(bφ)(a<sub>0</sub>, . . . , a<sub>n+1</sub>) = (−1)<sup>i</sup>φ(a<sub>0</sub>, . . . , a<sub>i</sub>a<sub>i+1</sub>, . . . , a<sub>n+1</sub>) + (−1)<sup>n+1</sup>φ(a<sub>n+1</sub>a<sub>0</sub>, a<sub>1</sub>, . . . , a<sub>n</sub>),

![Equation 9.1, page 26](assets/entropy-cohomology/page-026-detail-04.png)

and b<sup>2</sup> = 0. Its cohomology HH<sup>n</sup>(𝒜) is the Hochschild cohomology of 𝒜 with coefficients in the dual bimodule 𝒜<sup>∗</sup>. The cyclic operator is (λφ)(a<sub>0</sub>, . . . , a<sub>n</sub>) = (−1)<sup>n</sup>φ(a<sub>n</sub>, a<sub>0</sub>, . . . , a<sub>n−1</sub>), and the space of cyclic cochains is <img src="assets/entropy-cohomology/inline-026-1439-0502.png" width="152" alt="Typeset mathematical expression" /> Connes showed that b maps <img src="assets/entropy-cohomology/inline-026-1439-1019.png" width="22" alt="Typeset mathematical expression" /> to <img src="assets/entropy-cohomology/inline-026-1468-0170.png" width="43" alt="Typeset mathematical expression" /> the <em>cyclic cohomology</em> of 𝒜 is [33, 34]

![Equation 9.2, page 26](assets/entropy-cohomology/page-026-detail-05.png)

<!-- PDF page 27 -->
<a id="pdf-page-27"></a>

[Original page 27 · typeset view](assets/entropy-cohomology/page-027.png)

![The cohomological (b, B) bicomplex](assets/entropy-cohomology/figure-5.png)

Figure 5: The cohomological (b, B) bicomplex (9.4): the entry at (p, q) is C¯ <sup>q−p</sup>(𝒜); vertical arrows are b, horizontal arrows are B. The total complex in degree n is the anti-diagonal

![Original notation or diagram, page 27](assets/entropy-cohomology/page-027-detail-02.png)

In degree zero, HC<sup>0</sup>(𝒜) = T (𝒜) is the space of traces, i.e. linear functionals with τ(ab) =

![Original notation or diagram, page 27](assets/entropy-cohomology/page-027-detail-03.png)

<strong>The</strong> (b, B) <strong>bicomplex</strong>

A cochain is <em>normalised</em> if it vanishes whenever one of a<sub>1</sub>, . . . , a<sub>n</sub> equals <strong>1</strong>; write C¯<sup>n</sup>(𝒜) for the normalised cochains. Connes’ operator B : C¯<sup>n+1</sup>(𝒜) → C¯<sup>n</sup>(𝒜) is

![Equation 9.3, page 27](assets/entropy-cohomology/page-027-detail-04.png)

and b<sup>2</sup> = B<sup>2</sup> = bB + Bb = 0. In the indexing of Loday [34] the (b, B) bicomplex is

![Equation 9.4, page 27](assets/entropy-cohomology/page-027-detail-05.png)

with total complex Tot<sup>n</sup> = <sub>p≥0</sub> C¯<sup>n−2p</sup>(𝒜) and differential b + B (Figure 5). Over a field

![Original notation or diagram, page 27](assets/entropy-cohomology/page-027-detail-06.png)

of characteristic zero its cohomology is canonically isomorphic to (9.2) [34, Ch. 2]. The inclusion Tot<sup>n</sup> ,→ Tot<sup>n+2</sup> obtained by shifting p ↦ p + 1 induces the periodicity operator S : HC<sup>n</sup>(𝒜) → HC<sup>n+2</sup>(𝒜).

The Connes long exact sequence reads

· · · −→ HC<sup>n−1</sup>(𝒜) −→<sup>S</sup> HC<sup>n+1</sup>(𝒜) −→<sup>I</sup> HH<sup>n+1</sup>(𝒜) −→<sup>B</sup> HC<sup>n</sup>(𝒜) −→<sup>S</sup> HC<sup>n+2</sup>(𝒜) −→· · ·

![Equation 9.5, page 27](assets/entropy-cohomology/page-027-detail-07.png)

where I is induced by the inclusion <img src="assets/entropy-cohomology/inline-027-1419-0494.png" width="73" alt="Typeset mathematical expression" /> Exactness means ker I = im S, ker B = im I and ker S = im B.

<em>Remark</em> 9.1 (B vanishes on normalised cyclic cochains)<em>.</em> If <img src="assets/entropy-cohomology/inline-027-1485-0759.png" width="100" alt="Typeset mathematical expression" /> is normalised, then φ(<strong>1</strong>, a<sub>0</sub>, . . . , a<sub>n</sub>) = ±φ(a<sub>0</sub>, . . . , a<sub>n</sub>, <strong>1</strong>) = 0, so Bφ = 0. Consequently any map of the

<!-- PDF page 28 -->
<a id="pdf-page-28"></a>

[Original page 28 · typeset view](assets/entropy-cohomology/page-028.png)

form B ◦ M, with M preserving normalised cyclic cochains, vanishes identically. Modular data therefore cannot produce new cyclic classes by being inserted into the arguments of B; in Section 8 it enters through a twist of the cyclic structure instead.

### 9.2 The relative complex

The inclusion ι : ℬ ,→𝒜 induces the restriction <img src="assets/entropy-cohomology/inline-028-0364-0649.png" width="158" alt="Typeset mathematical expression" /> which commutes with b because ι is a unital homomorphism.

<strong>Definition 9.2</strong> (Relative cyclic complex)<img src="assets/entropy-cohomology/inline-028-0435-0581.png" width="307" alt="Typeset mathematical expression" /> is

![Original notation or diagram, page 28](assets/entropy-cohomology/page-028-detail-01.png)

the space of cyclic cochains on 𝒜 that vanish on ℬ<sup>⊗(n+1)</sup>. It is a subcomplex, and its cohomology is the relative cyclic cohomology HC<sup>n</sup>(𝒜, ℬ).

<strong>Lemma 9.3</strong> (Cochain-level splitting)<strong>.</strong> <em>Let</em> E : 𝒜 →ℬ <em>be a linear projection onto</em> ℬ<em>. Then</em> E<sup>∗</sup>φ := φ ◦ E<sup>⊗(n+1)</sup> <em>maps</em> <img src="assets/entropy-cohomology/inline-028-0569-0469.png" width="47" alt="Typeset mathematical expression" /> <em>to</em> <img src="assets/entropy-cohomology/inline-028-0569-0570.png" width="49" alt="Typeset mathematical expression" /> <em>and satisfies</em> ι<sup>∗</sup>E<sup>∗</sup> = id<em>. Hence</em>

![Equation 9.6, page 28](assets/entropy-cohomology/page-028-detail-02.png)

<em>is a short exact sequence of complexes. If</em> E(<strong>1</strong>) = <strong>1</strong><em>, then</em> E<sup>∗</sup> <em>preserves normalised cochains and</em> BE<sup>∗</sup> = E<sup>∗</sup>B<em>.</em>

<em>Proof.</em> E<sup>⊗(n+1)</sup> commutes with cyclic permutations, so E<sup>∗</sup> preserves cyclicity, and ι<sup>∗</sup>E<sup>∗</sup>φ = φ because E|<sub>ℬ</sub> = id. Thus ι<sup>∗</sup> is surjective and (9.6) is exact. The last statement follows from (9.3) and E(<strong>1</strong>) = <strong>1</strong>.

<em>Remark</em> 9.4<em>.</em> Algebraically, ι<sup>∗</sup> is always surjective, since cyclic functionals on ℬ<sup>⊗(n+1)</sup> extend to 𝒜<sup>⊗(n+1)</sup> and can be re-symmetrised. In the topological setting this requires a complemented image of ℬ<sup>⊗ˆ (n+1)</sup> in 𝒜<sup>⊗ˆ (n+1)</sup>, and a continuous conditional expectation provides it.

### 9.3 The long exact sequence and the connecting map

<strong>Definition 9.5</strong> (Multiplicativity defect)<strong>.</strong> For a ℬ-bimodule projection E : 𝒜 →ℬ set

![Equation 9.7, page 28](assets/entropy-cohomology/page-028-detail-03.png)

By the bimodule property, θ<sub>E</sub>(x, y) = 0 whenever x ∈ℬ or y ∈ℬ.

<strong>Theorem 9.6</strong> (Long exact sequence of the pair)<strong>.</strong> <em>Let</em> E : 𝒜 →ℬ <em>be a</em> ℬ<em>-bimodule projection. Then:</em>

<em>(i) There is a long exact sequence</em>

· · · → HC<sup>n−1</sup>(ℬ) −→<sup>δ</sup> HC<sup>n</sup>(𝒜, ℬ) −−→<sup>j</sup> HC<sup>n</sup>(𝒜) −−→<sup>ι</sup> HC<sup>n</sup>(ℬ) −→<sup>δ</sup> HC<sup>n+1</sup>(𝒜, ℬ) →· · ·

![Equation 9.8, page 28](assets/entropy-cohomology/page-028-detail-04.png)

<em>(ii) For a cyclic cocycle</em> <img src="assets/entropy-cohomology/inline-028-1362-0408.png" width="100" alt="Typeset mathematical expression" /> <em>the class</em> δ[φ] <em>is represented by</em>

![Original notation or diagram, page 28](assets/entropy-cohomology/page-028-detail-05.png)

(Θ<sub>E</sub>φ)(a<sub>0</sub>, . . . , a<sub>n</sub>) := (−1)<sup>i</sup> φ Ea<sub>0</sub>, . . . , Ea<sub>i−1</sub>, θ<sub>E</sub>(a<sub>i</sub>, a<sub>i+1</sub>), Ea<sub>i+2</sub>, . . . , Ea<sub>n</sub>

![Equation 9.9, page 28](assets/entropy-cohomology/page-028-detail-06.png)

<!-- PDF page 29 -->
<a id="pdf-page-29"></a>

[Original page 29 · typeset view](assets/entropy-cohomology/page-029.png)

![Short and long exact sequences of relative cohomology](assets/entropy-cohomology/figure-6.png)

Figure 6: Top: the short exact sequence (9.6) and its cochain-level section E<sup>∗</sup>, which is not a chain map. Bottom: the resulting long exact sequence; the connecting map is computed by the multiplicativity defect, δ[φ] = [b(E<sup>∗</sup>φ)] = [Θ<sub>E</sub>φ].

<em>(iii)</em> Θ<sub>E</sub>φ = b(E<sup>∗</sup>φ)<em>; in particular</em> Θ<sub>E</sub>φ <em>is a cyclic cocycle on</em> 𝒜 <em>vanishing on</em> ℬ<sup>⊗(n+1)</sup><em>.</em>

<em>Proof.</em> (i) is the long exact sequence of (9.6). For (ii) and (iii) we follow the snake construction: lift φ to <img src="assets/entropy-cohomology/inline-029-0682-0375.png" width="121" alt="Typeset mathematical expression" /> apply b, and pull back along j. Comparing (9.1) for b(E<sup>∗</sup>φ) at (a<sub>0</sub>, . . . , a<sub>n</sub>) with (bφ)(Ea<sub>0</sub>, . . . , Ea<sub>n</sub>) term by term, the only differences are E(a<sub>i</sub>a<sub>i+1</sub>) versus E(a<sub>i</sub>)E(a<sub>i+1</sub>) and E(a<sub>n</sub>a<sub>0</sub>) versus E(a<sub>n</sub>)E(a<sub>0</sub>). Hence

b(E<sup>∗</sup>φ)(a<sub>0</sub>, . . . , a<sub>n</sub>) = (bφ)(Ea<sub>0</sub>, . . . , Ea<sub>n</sub>) + (Θ<sub>E</sub>φ)(a<sub>0</sub>, . . . , a<sub>n</sub>).

The first term vanishes because φ is a cocycle, so b(E<sup>∗</sup>φ) = Θ<sub>E</sub>φ. It is cyclic because b preserves <img src="assets/entropy-cohomology/inline-029-0874-0243.png" width="26" alt="Typeset mathematical expression" /> closed because b<sup>2</sup> = 0, and relative because ι<sup>∗</sup>b(E<sup>∗</sup>φ) = b ι<sup>∗</sup>E<sup>∗</sup>φ = bφ = 0. By the snake lemma, δ[φ] = [Θ<sub>E</sub>φ].

<strong>Corollary 9.7</strong> (Degree one: extension of traces)<strong>.</strong> <em>For a trace</em> τ ∈ T (ℬ) = HC<sup>0</sup>(ℬ)<em>,</em>

![Equation 9.10, page 29](assets/entropy-cohomology/page-029-detail-02.png)

<em>and</em> δ[τ] = 0 <em>in</em> HC<sup>1</sup>(𝒜, ℬ) <em>if and only if</em> τ <em>extends to a trace of</em> 𝒜<em>.</em>

<em>Proof.</em> Formula (9.10) is (9.9) for n = 1, using that τ is a trace on ℬ. If τ˜ is a trace of 𝒜 extending τ, then g := E<sup>∗</sup>τ − τ˜ vanishes on ℬ and bg = b(E<sup>∗</sup>τ), so δ[τ] = 0. Conversely, if b(E<sup>∗</sup>τ) = bg with <img src="assets/entropy-cohomology/inline-029-1189-0347.png" width="101" alt="Typeset mathematical expression" /> then τ˜ := E<sup>∗</sup>τ − g is a trace of 𝒜 extending τ.

<strong>Corollary 9.8</strong> (When δ vanishes)<strong>.</strong> <em>The map</em> δ : HC<sup>n−1</sup>(ℬ) → HC<sup>n</sup>(𝒜, ℬ) <em>vanishes if</em>

![Original notation or diagram, page 29](assets/entropy-cohomology/page-029-detail-03.png)

<em>and only if</em> ι<sup>∗</sup> : HC<sup>n−1</sup>(𝒜) → HC<sup>n−1</sup>(ℬ) <em>is surjective, and then</em> HC<sup>n</sup>(𝒜, ℬ) = ker ι<sup>∗</sup> :

![Original notation or diagram, page 29](assets/entropy-cohomology/page-029-detail-04.png)

HC<sup>n</sup>(𝒜) → HC<sup>n</sup>(ℬ) <em>. In general there is a short exact sequence</em>

![Equation 9.11, page 29](assets/entropy-cohomology/page-029-detail-05.png)

<em>A sufficient condition for</em> δ = 0 <em>in degree</em> n <em>is</em> HC<sup>n−1</sup>(ℬ) = 0<em>.</em>

<em>Proof.</em> Exactness of (9.8) at HC<sup>n−1</sup>(ℬ), HC<sup>n</sup>(𝒜, ℬ) and HC<sup>n</sup>(𝒜).

<!-- PDF page 30 -->
<a id="pdf-page-30"></a>

[Original page 30 · typeset view](assets/entropy-cohomology/page-030.png)

<em>Remark</em> 9.9 (The defect as a conditional variance)<em>.</em> Let E : ℳ →𝒩 be a faithful conditional expectation of C<sup>∗</sup>- or von Neumann algebras. Then

![Equation 9.12, page 30](assets/entropy-cohomology/page-030-detail-01.png)

which vanishes if and only if x ∈𝒩 . Thus θ<sub>E</sub> is a noncommutative conditional covariance, and δ is linear in it. If θ<sub>E</sub> ≡ 0 on a σ-weakly dense ∗-subalgebra 𝒜 with E(𝒜) ⊂𝒜, then 𝒜 ⊂𝒩 and hence 𝒩 = ℳ. Consequently E<sup>∗</sup> is a chain map, which would split the long exact sequence, only for the trivial inclusion. The existence of a cochain-level section therefore does not by itself imply δ = 0.

## 10 Computations: traces, Bratteli diagrams and sectors

### 10.1 Algebras with trivial higher Hochschild cohomology

<strong>Proposition 10.1.</strong> <em>Assume</em> HH<sup>n</sup>(𝒜) = HH<sup>n</sup>(ℬ) = 0 <em>for all</em> n ≥ 1<em>, and let a</em> ℬ<em>-bimodule projection</em> E : 𝒜 →ℬ <em>with</em> E(<strong>1</strong>) = <strong>1</strong> <em>be given. Then for every</em> k ≥ 0<em>,</em>

HC<sup>2k</sup>(𝒜, ℬ) = ker ι<sup>∗</sup> : T (𝒜) → T (ℬ) , HC<sup>2k+1</sup>(𝒜, ℬ) = coker ι<sup>∗</sup> : T (𝒜) → T (ℬ) .

![Equation 10.1, page 30](assets/entropy-cohomology/page-030-detail-02.png)

<em>The isomorphisms are induced by</em> S<sup>k</sup> ◦ j<sup>∗</sup> <em>in even degrees and by</em> S<sup>k</sup> ◦ δ <em>in odd degrees.</em>

<em>Proof.</em> From (9.5) with HH<sup>n</sup> = 0 for n ≥ 1: for n ≥ 1, S : HC<sup>n−1</sup> → HC<sup>n+1</sup> is injective because ker S = im B and B is defined on HH<sup>n</sup> = 0, and surjective because im S = ker I and I lands in HH<sup>n+1</sup> = 0. Since HC<sup>−1</sup> = 0 and HH<sup>1</sup> = 0, we get HC<sup>1</sup> = 0. Hence HC<sup>odd</sup> = 0 and S<sup>k</sup> : T = HC<sup>0</sup> → HC<sup>2k</sup> is an isomorphism, for both 𝒜 and ℬ. The periodicity operator is induced by a map of short exact sequences of total complexes (Lemma 9.3), so it commutes with ι<sup>∗</sup>, j<sup>∗</sup> and δ. The long exact sequence (9.8) then reduces to the exact sequences

![Original notation or diagram, page 30](assets/entropy-cohomology/page-030-detail-03.png)

which give (10.1).

### 10.2 Finite-dimensional inclusions

Let 𝒜 = <sub>i=1</sub> M<sub>mi</sub>(ℂ) and let ℬ ⊂𝒜 be a unital ∗-subalgebra, ℬ = <sub>j=1</sub> M<sub>nj</sub> (ℂ). The

![Original notation or diagram, page 30](assets/entropy-cohomology/page-030-detail-04.png)

<em>inclusion matrix</em> Λ = (λ<sub>ij</sub>) records the multiplicity of the j-th summand of ℬ in the i-th

![Original notation or diagram, page 30](assets/entropy-cohomology/page-030-detail-05.png)

summand of 𝒜, so that m<sub>i</sub> = <sub>j</sub> λ<sub>ij</sub>n<sub>j</sub>; it is the adjacency matrix of the Bratteli diagram (Figure 7). Write Tr<sub>i</sub> and <img src="assets/entropy-cohomology/inline-030-1302-0412.png" width="27" alt="Typeset mathematical expression" /> for the matrix traces of the summands.

<strong>Theorem 10.2</strong> (Relative cyclic cohomology of finite-dimensional inclusions)<strong>.</strong> <em>For every</em>

![Equation 10.2, page 30](assets/entropy-cohomology/page-030-detail-06.png)

<em>Explicitly,</em> t ∈ ker Λ<sup>⊤</sup> <em>corresponds to the class of the trace</em> <sub>i</sub> t<sub>i</sub> Tr<sub>i</sub> <em>(which vanishes on</em> ℬ<em>),</em>

![Original notation or diagram, page 30](assets/entropy-cohomology/page-030-detail-07.png)

<em>and the odd group is spanned by the classes of the cyclic</em> 1<em>-cocycles</em>

![Equation 10.3, page 30](assets/entropy-cohomology/page-030-detail-08.png)

<!-- PDF page 31 -->
<a id="pdf-page-31"></a>

[Original page 31 · typeset view](assets/entropy-cohomology/page-031.png)

![Four Bratteli diagrams with labelled multiplicities](assets/entropy-cohomology/figure-7.png)

Figure 7: Bratteli diagrams (top row: 𝒜; bottom row: ℬ; edge labels: multiplicities λ<sub>ij</sub>) and the relative cyclic cohomology from Theorem 10.2. Only the combinatorics of the inclusion enters; no state is involved.

<em>subject to the relations</em> <sub>j</sub> λ<sub>ij</sub>[c<sub>j</sub>] = 0 <em>for</em> i = 1, . . . , s<em>, for any conditional expectation</em> E : 𝒜 →ℬ <em>(in degree</em> 2k + 1 <em>apply</em> S<sup>k</sup><em>). The groups do not depend on the choice of</em> E<em>.</em>

![Original notation or diagram, page 31](assets/entropy-cohomology/page-031-detail-02.png)

<em>Proof.</em> Finite-dimensional semisimple algebras over ℂ are separable, so HH<sup>n</sup>(𝒜) = HH<sup>n</sup>(ℬ) = 0 for n ≥ 1 [34]. Their traces are T (𝒜) = span{Tr<sub>i</sub>} = ℂ<sup>s</sup> and T (ℬ) = ℂ<sup>r</sup>. Under the

![Original notation or diagram, page 31](assets/entropy-cohomology/page-031-detail-03.png)

inclusion, the image of b = <sub>j</sub> b<sub>j</sub> in the i-th summand of 𝒜 is unitarily equivalent to <sub>j</sub> b<sub>j</sub> ⊗ <strong>1</strong><sub>λij</sub> , so Tr<img src="assets/entropy-cohomology/inline-031-0725-0323.png" width="117" alt="Typeset mathematical expression" /> and <img src="assets/entropy-cohomology/inline-031-0725-0532.png" width="212" alt="Typeset mathematical expression" /> Proposition 10.1 and

![Original notation or diagram, page 31](assets/entropy-cohomology/page-031-detail-04.png)

Corollary 9.7 complete the proof; conditional expectations exist in finite dimensions (for instance the one preserving a faithful trace).

### 10.3 Examples

<strong>Example 10.3</strong> (Bipartite factor inclusion)<strong>.</strong> For ℬ = B(ℋ<sub>A</sub>) ⊗ <strong>1</strong> ⊂𝒜 = B(ℋ<sub>A</sub> ⊗ℋ<sub>B</sub>) we have s = r = 1 and Λ = (d<sub>B</sub>), an isomorphism. Hence HC<sup>•</sup>(𝒜, ℬ) = 0 in all degrees. No invariant computed from HC<sup>•</sup>(𝒜, ℬ) alone can therefore distinguish entangled from product states of a type I bipartite system; this is the role of the entanglement cocycle (Section 4).

<strong>Example 10.4</strong> (Block-diagonal subalgebra)<strong>.</strong> For ℬ = M<sub>k</sub> ⊕M<sub>n−k</sub> ⊂𝒜 = M<sub>n</sub> (0 &lt; k &lt; n) we have Λ = (1 1), ker Λ<sup>⊤</sup> = 0 and ℂ<sup>2</sup>/ im Λ = ℂ. Thus HC<sup>even</sup>(𝒜, ℬ) = 0 and

![Original notation or diagram, page 31](assets/entropy-cohomology/page-031-detail-05.png)

HC<sup>odd</sup>(𝒜, ℬ) = ℂ, generated in degree one by

![Equation 10.4, page 31](assets/entropy-cohomology/page-031-detail-06.png)

where P is the projection onto the first block; here c = δ[τ] for τ = Tr(P · )|<sub>ℬ</sub>, a trace of ℬ that does not extend to M<sub>n</sub>. This nonzero relative class is independent of the state ω = tr and of the modular data, which are trivial here. A direct linear-algebra computation of HC<sup>n</sup>(𝒜, ℬ) for n ≤ 2 in M<sub>2</sub> and M<sub>3</sub> confirms the result.

<strong>Example 10.5</strong> (Superselection sectors)<strong>.</strong> Let <img src="assets/entropy-cohomology/inline-031-1372-0613.png" width="161" alt="Typeset mathematical expression" /> with <img src="assets/entropy-cohomology/inline-031-1372-0901.png" width="107" alt="Typeset mathematical expression" />

![Original notation or diagram, page 31](assets/entropy-cohomology/page-031-detail-07.png)

<img src="assets/entropy-cohomology/inline-031-1407-0142.png" width="235" alt="Typeset mathematical expression" /> and <img src="assets/entropy-cohomology/inline-031-1407-0530.png" width="275" alt="Typeset mathematical expression" /> This is the

![Original notation or diagram, page 31](assets/entropy-cohomology/page-031-detail-08.png)

structure of the subsystem algebra in lattice gauge theory with an electric centre [36], the index j labelling the flux through the entangling surface. Here Λ = (m<sub>1</sub>, . . . , m<sub>r</sub>), so

![Equation 10.5, page 31](assets/entropy-cohomology/page-031-detail-09.png)

<!-- PDF page 32 -->
<a id="pdf-page-32"></a>

[Original page 32 · typeset view](assets/entropy-cohomology/page-032.png)

The relative cohomology counts the sectors, minus the single relation imposed by the ambient trace.

<strong>Example 10.6</strong> (Commutative case)<strong>.</strong> For ℬ = ℂ<strong>1</strong> ⊂𝒜 = ℂ<sup>2</sup> we have Λ = (1, 1)<sup>⊤</sup>, ker Λ<sup>⊤</sup> = ℂ(1, −1) and coker Λ<sup>⊤</sup> = 0. The even classes are spanned by the trace τ(x) = x<sub>1</sub> − x<sub>2</sub>, which vanishes on ℬ.

### 10.4 Type II1 and type III factors

For von Neumann algebras we consider norm-continuous cochains.

<strong>Lemma 10.7.</strong> <em>A properly infinite von Neumann algebra, in particular a type III algebra, admits no nonzero bounded linear functional</em> τ <em>with</em> τ(xy) = τ(yx)<em>.</em>

![Original notation or diagram, page 32](assets/entropy-cohomology/page-032-detail-01.png)

<em>Proof.</em> If τ is such a functional, so are τ <sup>∗</sup>(x) := τ(x<sup>∗</sup>) and hence the real and imaginary parts (τ ±τ <sup>∗</sup>)/2, (τ −τ <sup>∗</sup>)/2i. A hermitian bounded tracial functional has a unique Jordan decomposition τ = τ<sub>+</sub> − τ<sub>−</sub> with ∥τ∥ = ∥τ<sub>+</sub>∥ + ∥τ<sub>−</sub>∥; since τ ◦ Ad u = τ for every unitary u, uniqueness gives τ<sub>±</sub> ◦Ad u = τ<sub>±</sub>, so τ<sub>±</sub> are positive traces. In a properly infinite algebra there is a projection p with p ∼ <strong>1</strong> and <strong>1</strong> − p ∼ <strong>1</strong>, so τ<sub>±</sub>(<strong>1</strong>) = τ<sub>±</sub>(p) + τ<sub>±</sub>(<strong>1</strong> − p) = 2τ<sub>±</sub>(<strong>1</strong>), i.e. τ<sub>±</sub>(<strong>1</strong>) = 0, and a positive functional with τ<sub>±</sub>(<strong>1</strong>) = 0 vanishes.

<em>Remark</em> 10.8 (Factors)<em>.</em> (1) If 𝒩 ⊂ℳ are type III von Neumann algebras, then T (ℳ) = T (𝒩 ) = 0 by Lemma 10.7, so δ : HC<sup>0</sup>(𝒩 ) → HC<sup>1</sup>(ℳ, 𝒩 ) is zero and HC<sup>0</sup>(ℳ, 𝒩 ) = 0. If, in addition, the continuous Hochschild cohomology of ℳ and 𝒩 vanishes in positive degrees, then HC<sup>•</sup>(ℳ, 𝒩 ) = 0 by Proposition 10.1. (2) For an inclusion of II<sub>1</sub> factors, bounded traces are multiples of the unique normalised trace, and ι<sup>∗</sup> maps τ<sub>ℳ</sub> to τ<sub>𝒩</sub> , so ι<sup>∗</sup> : T (ℳ) → T (𝒩 ) is an isomorphism; under the same vanishing assumption HC<sup>•</sup>(ℳ, 𝒩 ) = 0. In both cases the relative cyclic cohomology of the von Neumann algebras themselves is blind to the inclusion. On smooth dense subalgebras the cyclic cohomology can be much richer, but we know of no computation in the setting of Hypothesis H2. Type III entanglement is instead detected by the entanglement cocycle (Section 4) and by twisted cyclic cohomology (Section 8).

### 10.5 The sector class of a state

Let 𝒜, ℬ be finite-dimensional as in Section 10.2, and let z<sub>1</sub>, . . . , z<sub>r</sub> be the minimal central projections of ℬ. Restriction to the centre 𝒵(ℬ) = span{z<sub>j</sub>} is an isomorphism T (ℬ) → 𝒵(ℬ)<sup>∗</sup>, since <img src="assets/entropy-cohomology/inline-032-1212-0277.png" width="119" alt="Typeset mathematical expression" />

<strong>Definition 10.9</strong> (Sector class)<strong>.</strong> For a state φ of 𝒜, let τ<sub>φ</sub> ∈ T (ℬ) be the unique trace with τ<sub>φ</sub>(z) = φ(z) for z ∈𝒵(ℬ), that is, <img src="assets/entropy-cohomology/inline-032-1287-0556.png" width="140" alt="Typeset mathematical expression" /> with p<sub>j</sub> := φ(z<sub>j</sub>). The <em>sector class</em> of φ is s(φ) := δ[τ<sub>φ</sub>] ∈ HC<sup>1</sup>(𝒜, ℬ).

![Original notation or diagram, page 32](assets/entropy-cohomology/page-032-detail-02.png)

<strong>Proposition 10.10.</strong> <em>The sector class depends only on the sector distribution</em> p = (p<sub>1</sub>, . . . , p<sub>r</sub>)<em>, is affine in</em> φ<em>, and</em> s(φ) = 0 <em>if and only if</em> (p<sub>j</sub>/n<sub>j</sub>)<sub>j</sub> ∈ im Λ<sup>⊤</sup><em>. If</em> 𝒜 = M<sub>N</sub> <em>is a factor, the following are equivalent:</em>

![Original notation or diagram, page 32](assets/entropy-cohomology/page-032-detail-03.png)

<em>(ii)</em> p<sub>j</sub> = n<sub>j</sub>m<sub>j</sub>/N <em>for all</em> j<em>, i.e.</em> φ|<sub>𝒵(ℬ)</sub> = tr |<sub>𝒵(ℬ)</sub><em>, where</em> tr = N <sup>−1</sup> Tr<em>;</em>

<!-- PDF page 33 -->
<a id="pdf-page-33"></a>

[Original page 33 · typeset view](assets/entropy-cohomology/page-033.png)

<em>(iii)</em> S φ|<sub>𝒵(ℬ)</sub> tr |<sub>𝒵(ℬ)</sub> = 0<em>, where</em>

![Original notation or diagram, page 33](assets/entropy-cohomology/page-033-detail-01.png)

S φ|<sub>𝒵(ℬ)</sub> tr |<sub>𝒵(ℬ)</sub> = log N − H(p) − p<sub>j</sub> log(n<sub>j</sub>m<sub>j</sub>), H(p) = − p<sub>j</sub> log p<sub>j</sub>.

![Equation 10.6, page 33](assets/entropy-cohomology/page-033-detail-02.png)

<em>Proof.</em> The first statements follow from the definition and Corollary 9.7: s(φ) = 0 if and only if τ<sub>φ</sub> extends to a trace of 𝒜, i.e. lies in ι<sup>∗</sup>T (𝒜) = im Λ<sup>⊤</sup>. For 𝒜 = M<sub>N</sub> , T (𝒜) = ℂ Tr and Tr <img src="assets/entropy-cohomology/inline-033-0407-0348.png" width="113" alt="Typeset mathematical expression" />, so s(φ) = 0 if and only if p<sub>j</sub>/n<sub>j</sub> = cm<sub>j</sub> for a constant

![Original notation or diagram, page 33](assets/entropy-cohomology/page-033-detail-03.png)

c; normalisation gives c = 1/N. The equivalence with (iii) is positivity and faithfulness of the classical relative entropy, with tr(z<sub>j</sub>) = n<sub>j</sub>m<sub>j</sub>/N.

<em>Remark</em> 10.11 (Relation to the entropy of algebras with centre)<em>.</em> For a state φ restricted to

![Original notation or diagram, page 33](assets/entropy-cohomology/page-033-detail-04.png)

ℬ = <sub>j</sub> M<sub>nj</sub> ⊗<strong>1</strong><sub>mj</sub> , the algebraic entanglement entropy decomposes as H(p)+ <sub>j</sub> p<sub>j</sub>S(ρ<sub>j</sub>), a classical Shannon term for the sector distribution and a quantum term for the states ρ<sub>j</sub> inside the sectors [36]. By Proposition 10.10, relative cyclic cohomology sees exactly the data of the classical term, measured against the tracial reference distribution, and nothing of the quantum term. This sharpens Example 10.3: what cyclic cohomology of the inclusion detects is sector structure, not entanglement within a factor.

## 11 Holographic applications

### 11.1 Modular perturbations and their bulk duals

Let ω be the vacuum of a CFT<sub>d</sub> and B<sub>R</sub> a ball of radius R on a time slice. The modular Hamiltonian of ω restricted to the algebra of the causal diamond of B<sub>R</sub> is local [39],

![Equation 11.1, page 33](assets/entropy-cohomology/page-033-detail-05.png)

For a family of states φ<sub>ε</sub> with φ<sub>0</sub> = ω, the first law δS = δ⟨K<sub>BR</sub>⟩ holds at<sub>2</sub> first order, and the relative entropy starts at second order, <img src="assets/entropy-cohomology/inline-033-1054-0569.png" width="294" alt="Typeset mathematical expression" />), with F<sub>ω</sub> the Fisher information. Three boundary–bulk statements are established: boundary relative entropy equals bulk relative entropy in the entanglement wedge (JLMS) [11]; the Fisher information equals the canonical energy of the linearised bulk perturbation [40, 41]; and the Connes cocycle flow has a geometric bulk dual [42].

### 11.2 The holographic entanglement cocycle

Let A and B be boundary regions at finite separation, so that the split property applies and the entanglement cocycle u<sup>ω</sup> = (Dω : Dω<sub>A</sub> ⊗ω<sub>B</sub>) of the vacuum is defined (Corollary 7.1). Its generator is the connected modular Hamiltonian K<sub>c</sub> = K<sub>AB</sub> − K<sub>A</sub> − K<sub>B</sub>, defined as a quadratic form, or after a regularisation that makes the one-sided modular Hamiltonians exist, with ω(K<sub>c</sub>) = −I(A:B) (Proposition 4.6).

Within a code subspace in which entanglement wedge reconstruction holds for A, B and AB, JLMS [11] identifies boundary and bulk modular Hamiltonians up to area operators, <img src="assets/entropy-cohomology/inline-033-1485-0256.png" width="226" alt="Typeset mathematical expression" /> for R ∈{A, B, AB}, where Aˆ<sub>R</sub> is the area operator of the quantum extremal surface of R and the dots denote terms suppressed

<!-- PDF page 34 -->
<a id="pdf-page-34"></a>

[Original page 34 · typeset view](assets/entropy-cohomology/page-034.png)

in G<sub>N</sub> . In models with exact complementary recovery, Aˆ<sub>R</sub> lies in the centre of the bulk algebra of the entanglement wedge of R [49].

<strong>Proposition 11.1</strong> (Connected modular Hamiltonian in holography)<strong>.</strong> <em>Assume the JLMS relations above for</em> R ∈{A, B, AB} <em>on the code subspace. Then, on the code subspace,</em>

![Equation 11.2, page 34](assets/entropy-cohomology/page-034-detail-01.png)

<em>and taking expectations with</em> ω(K<sub>c</sub>) = −I<em>,</em>

![Equation 11.3, page 34](assets/entropy-cohomology/page-034-detail-02.png)

<em>where</em> a, b <em>are the entanglement wedges of</em> A, B<em>.</em>

<em>Proof.</em> Subtract the JLMS relations for A and B from that for AB, and apply Proposition 4.6 on both sides.

Equation (11.3) is the mutual-information form of the quantum-corrected Ryu–Takayanagi formula [8]. Its cocycle form is new to our knowledge and suggests the following.

<strong>Conjecture 11.2</strong> (Holographic entanglement cocycle)<strong>.</strong> <em>In a holographic code with complementary recovery for</em> A<em>,</em> B <em>and</em> AB<em>, with area operators</em> L<sub>R</sub> = Aˆ<sub>R</sub>/4G<sub>N</sub> <em>central in the bulk wedge algebras, the boundary entanglement cocycle compressed to the code subspace</em>

![Equation 11.4, page 34](assets/entropy-cohomology/page-034-detail-03.png)

<em>where</em> σ<sup>ab</sup> <em>is the bulk modular flow of the wedge</em> ab <em>and</em> u<sup>bulk</sup> <em>is the bulk entanglement cocycle of the wedges</em> a<em>,</em> b<em>.</em>

Formally, (11.4) follows from u<sub>t</sub> = e<sup>−itKAB</sup> e<sup>it(KA+KB)</sup>, the JLMS relations and centrality: L<sub>AB</sub> commutes with <img src="assets/entropy-cohomology/inline-034-1040-0411.png" width="45" alt="Typeset mathematical expression" /> and L<sub>A</sub>, L<sub>B</sub> commute with <img src="assets/entropy-cohomology/inline-034-1040-0770.png" width="87" alt="Typeset mathematical expression" /> and with each other. What is not established is that the boundary modular flows preserve the code subspace to the required accuracy. Two consequences are worth noting. In the disconnected phase of the Ryu–Takayanagi surface of AB, L<sub>AB</sub> = L<sub>A</sub> + L<sub>B</sub> at leading order, so the area contributions cancel up to the bulk dressing, and the entanglement class is carried by bulk fields at order <img src="assets/entropy-cohomology/inline-034-1184-0282.png" width="36" alt="Typeset mathematical expression" /> In the connected phase the area difference contributes at order 1/G<sub>N</sub> : the transition of holographic mutual information is a jump in the size of the entanglement cocycle. The Connes cocycle flow of a single region has a geometric dual [42, 50]; (11.4) would extend this to the connected part of a pair of regions.

<em>Remark</em> 11.3 (Classification of δK)<em>.</em> Linearised modular Hamiltonian perturbations are classified, with their natural metric, by the linearised entanglement cohomology of Section 5.4: the connected part δKc of a perturbation represents its class, and its Bogoliubov– Kubo–Mori norm is the second-order mutual information (Theorem 5.11). In holography this norm is a canonical energy, by the Fisher information/canonical energy correspondence [40]. By contrast, the state-independent relative cyclic cohomology HC<sup>1</sup>(𝒜, ℬ) (Theorem 10.2) cannot classify δK.

<!-- PDF page 35 -->
<a id="pdf-page-35"></a>

[Original page 35 · typeset view](assets/entropy-cohomology/page-035.png)

### 11.3 The coefficient κd(∆)

Consider the state prepared by a Euclidean path integral with a primary scalar source of dimension ∆and profile f inserted at Euclidean time τ = −τ<sub>0</sub>, together with its reflection at τ = +τ<sub>0</sub> for the bra. The companion Letter [53] treats a different regime: excitations that are uniform on the scale of a small ball, in the two universal channels of the small-ball expansion. In the scalar channel the bulk canonical energy is computed there in closed form; for a unit-normalised 𝒪 with ⟨𝒪⟩≃ v on the ball it gives S = K(∆) v<sup>2</sup>R<sup>2∆</sup> with

![Original notation or diagram, page 35](assets/entropy-cohomology/page-035-detail-01.png)

<img src="assets/entropy-cohomology/inline-035-0412-0142.png" width="265" alt="Typeset mathematical expression" /> independent of d and finite at ∆= d/2. Point-like and smeared sources are not treated there.

For a smeared source, the second-order relative entropy is

![Equation 11.5, page 35](assets/entropy-cohomology/page-035-detail-02.png)

where <img src="assets/entropy-cohomology/inline-035-0581-0212.png" width="53" alt="Typeset mathematical expression" /> is the second-order expectation value in the normalised state, given by the connected correlator ⟨𝒪(τ<sub>0</sub>, <strong>y</strong>) T<sub>00</sub>(0, <strong>x</strong>) 𝒪(−τ<sub>0</sub>, <strong>z</strong>)⟩ integrated against f(<strong>y</strong>)f(<strong>z</strong>). Two features matter. First, the operators sit at τ = ±τ<sub>0</sub>, off the slice of T<sub>00</sub>; placing them on the slice makes the integrals divergent at coincident points. Second, the entropy term ∆S<sup>(2)</sup> does not vanish, so ∆⟨K⟩<sup>(2)</sup> alone is not the relative entropy.

A candidate for the coefficient of S<sup>(2)</sup>, in which the dimension enters through two bulk-to-boundary normalisations (Proposition 11.4(i)), is

![Equation 11.6, page 35](assets/entropy-cohomology/page-035-detail-03.png)

<strong>Proposition 11.4</strong> (Properties of κ<sub>d</sub>)<strong>.</strong> <em>Let</em>

![Equation 11.7, page 35](assets/entropy-cohomology/page-035-detail-04.png)

<em>the latter being the standard bulk-to-boundary normalisation. For every</em> d &gt; 0<em>:</em>

![Original notation or diagram, page 35](assets/entropy-cohomology/page-035-detail-05.png)

<em>(ii)</em> κ<sub>d</sub>(∆) ≥ 0 <em>for</em> ∆ &gt; 0<em>, with zeros exactly at</em> <img src="assets/entropy-cohomology/inline-035-1095-0645.png" width="152" alt="Typeset mathematical expression" /> <em>within the unitary range</em> <img src="assets/entropy-cohomology/inline-035-1124-0264.png" width="61" alt="Typeset mathematical expression" /> <em>the zeros are</em> <img src="assets/entropy-cohomology/inline-035-1124-0496.png" width="46" alt="Typeset mathematical expression" /> <em>and</em> <img src="assets/entropy-cohomology/inline-035-1124-0615.png" width="82" alt="Typeset mathematical expression" />

<em>(iii)</em> log κ<sub>d</sub>(∆) = −2∆log ∆+ O(∆) <em>as</em> ∆ →∞<em>.</em>

<em>Proof.</em> (i) is immediate from the definitions. (ii) 1/Γ is entire with simple zeros at the non-positive integers, and the other factors are positive for ∆ &gt; 0, d &gt; 0. (iii) follows from Stirling’s formula: Γ(∆)<sup>2</sup>/Γ(2∆) = e<sup>−2∆log 2+ (log ∆)</sup> and <img src="assets/entropy-cohomology/inline-035-1268-0894.png" width="111" alt="Typeset mathematical expression" /> e<sup>−2∆log ∆+2∆+ (log ∆)</sup>.

![Original notation or diagram, page 35](assets/entropy-cohomology/page-035-detail-06.png)

The second-order relative entropy of a faithful state is <img src="assets/entropy-cohomology/inline-035-1340-0775.png" width="7" alt="Typeset mathematical expression" /> times a positive-definite quadratic form in the perturbation (for finite systems this is Proposition 5.9(c)), so it cannot vanish for a nonzero smeared source. Proposition 11.4(ii) therefore contradicts positivity at ∆= d/2 in every dimension: in d = 2 at ∆= 1 (for instance the energy operator of the Ising model), and in d = 4 at ∆= 2 (for instance the chiral primaries in the

<strong>20</strong><sup>′</sup> of 𝒩 = 4 super-Yang–Mills, dual to scalars saturating the Breitenlohner–Freedman bound).

<!-- PDF page 36 -->
<a id="pdf-page-36"></a>

[Original page 36 · typeset view](assets/entropy-cohomology/page-036.png)

![The holographic coefficient as a function of the scaling dimension](assets/entropy-cohomology/figure-8.png)

Figure 8: The coefficient κ<sub>d</sub>(∆) of (11.6), which carries <img src="assets/entropy-cohomology/inline-036-0616-0718.png" width="23" alt="Typeset mathematical expression" /> (dashed), and the coefficient κˆ<sub>d</sub>(∆) of (11.8), normalised by the two-point coefficient C<sub>𝒪</sub> (solid), for d = 2, 3, 4, plotted against ∆ − d/2 and each rescaled to its maximum on (d/2 − 1, d/2 + 3]. κ<sub>d</sub> vanishes at ∆= d/2 (dotted line) and at the unitarity bound ∆= d/2 − 1 in every dimension; κˆ<sub>d</sub> is positive on the whole unitary range and analytic across ∆= d/2.

<strong>Diagnosis.</strong> By (i), κ<sub>d</sub> carries the square of the bulk-to-boundary normalisation C<sub>∆</sub>, as produced by two bulk-to-boundary propagators with the source normalised by ϕ ∼ z<sup>d−∆</sup>J. With this normalisation the two-point function of the dual operator is C<sub>𝒪</sub> = (2∆ − d) C<sub>∆</sub> [43], which also vanishes at ∆= d/2. If the boundary computation uses a unit-normalised operator, the bulk result must be divided by C<sub>𝒪</sub>. This replaces <img src="assets/entropy-cohomology/inline-036-0916-0766.png" width="27" alt="Typeset mathematical expression" /> by <img src="assets/entropy-cohomology/inline-036-0916-0834.png" width="154" alt="Typeset mathematical expression" /> d) and gives

![Equation 11.8, page 36](assets/entropy-cohomology/page-036-detail-02.png)

using <img src="assets/entropy-cohomology/inline-036-1058-0203.png" width="271" alt="Typeset mathematical expression" />

<strong>Proposition 11.5.</strong> <em>For</em> d ≥ 2<em>,</em> κˆ<sub>d</sub> <em>is real-analytic and strictly positive on</em> <img src="assets/entropy-cohomology/inline-036-1107-0927.png" width="89" alt="Typeset mathematical expression" /> <em>finite and nonzero at</em> <img src="assets/entropy-cohomology/inline-036-1136-0363.png" width="52" alt="Typeset mathematical expression" /> <em>and tends to</em> 0 <em>as</em> <img src="assets/entropy-cohomology/inline-036-1136-0628.png" width="77" alt="Typeset mathematical expression" />

<em>Proof.</em> For <img src="assets/entropy-cohomology/inline-036-1185-0257.png" width="109" alt="Typeset mathematical expression" /> all three Gamma functions in (11.8) have positive arguments, so they are finite and positive, and <img src="assets/entropy-cohomology/inline-036-1214-0506.png" width="141" alt="Typeset mathematical expression" /> as <img src="assets/entropy-cohomology/inline-036-1214-0739.png" width="77" alt="Typeset mathematical expression" />

The vanishing at the unitarity bound reflects the decoupling of the bulk field (a singleton) when the boundary operator becomes free, and lies outside the range in which the bulk computation applies.

<strong>Conjecture 11.6</strong> (Coefficient for unit-normalised operators)<strong>.</strong> <em>Let</em> d ≥ 2 <em>and let</em> 𝒪 <em>be a unit-normalised scalar primary with</em> <img src="assets/entropy-cohomology/inline-036-1396-0522.png" width="86" alt="Typeset mathematical expression" /> <em>For the smeared-source state described above, the second-order relative entropy of the ball factorises as</em>

![Equation 11.9, page 36](assets/entropy-cohomology/page-036-detail-03.png)

normalised coefficient

<!-- PDF page 37 -->
<a id="pdf-page-37"></a>

[Original page 37 · typeset view](assets/entropy-cohomology/page-037.png)

<em>where</em> ˆκd <em>is given by</em> (11.8) <em>and</em> 𝒢d <em>is a positive functional of the profile, invariant under the conformal symmetries preserving the causal diamond of</em> B<sub>R</sub><em>, which carries all dependence on</em> R<em>,</em> τ<sub>0</sub> <em>and</em> f<em>. The same expression equals the canonical energy of the dual bulk scalar in the entanglement wedge.</em>

<em>Remark</em> 11.7 (Status and scope)<em>.</em> (1) Conjecture 11.6 is supported only by the structural diagnosis above, which attributes the zero of (11.6) at ∆= d/2 to the factor <img src="assets/entropy-cohomology/inline-037-0358-1011.png" width="28" alt="Typeset mathematical expression" /> If (11.6) were already written for unit-normalised operators, the zero would have to come from elsewhere, and (11.6) would have to be rederived. (2) A factor 1/C<sub>T</sub> multiplying S<sup>(2)</sup> is not expected: with T<sub>µν</sub> normalised by the Ward identity, ⟨T 𝒪𝒪⟩ is proportional to ∆ C<sub>𝒪</sub> with no C<sub>T</sub> , and for a unit-normalised single-trace operator S<sup>(2)</sup> = O(N <sup>0</sup>), whereas C<sub>T</sub> grows like N <sup>2</sup>. Any further ∆-dependence is therefore absorbed in 𝒢<sub>d</sub>. (3) Equation (11.9) must be dimensionless; since the source has dimension d − ∆, 𝒢<sub>d</sub> carries the corresponding powers of R and τ<sub>0</sub>. (4) For ∆ ≫ 1, both (11.6) and (11.8) decay faster than exponentially, whereas the geodesic approximation predicts exponential dependence on ∆at fixed geometry; this must be reconciled through 𝒢<sub>d</sub>, and provides a useful check.

<em>Remark</em> 11.8 (Is d &gt; 2 needed?)<em>.</em> No. The formula (11.6) is defined for every d &gt; 0, since Γ(d/2) and Γ((d + 1)/2) are finite and nonzero. Its defect, the zero at ∆= d/2, occurs in every dimension, so restricting to d &gt; 2 would not remove it, and is not required for κˆ<sub>d</sub>, which is positive for all d ≥ 2. Two features are specific to d = 2: the window <img src="assets/entropy-cohomology/inline-037-0773-0144.png" width="98" alt="Typeset mathematical expression" /> of alternate quantisation is 0 &lt; ∆ &lt; 1 and contains many relevant operators (the Ising spin field has <img src="assets/entropy-cohomology/inline-037-0802-0400.png" width="64" alt="Typeset mathematical expression" /> and the modular flow of an interval and the relative entropy of excited states are known exactly [44, 45], which provides an independent test. Since κˆ<sub>d</sub> is analytic across ∆= d/2, it covers both quantisations; whether the bulk computation in the alternate quantisation reproduces the same function must be checked separately. The natural hypotheses are therefore d ≥ 2 and <img src="assets/entropy-cohomology/inline-037-0917-0780.png" width="87" alt="Typeset mathematical expression" /> with the case d = 2 serving as the first test.

### 11.4 Verification programme

Conjecture 11.6 can be tested by a finite sequence of computations for fixed ∆and f:

(a) evaluate ∆⟨K<sub>BR</sub>⟩<sup>(2)</sup> from (11.5) with the insertions at τ = ±τ<sub>0</sub>;

(b) evaluate ∆S<sup>(2)</sup>, or equivalently compute the Fisher information directly from the modular-flowed two-point function of 𝒪;

(c) evaluate the bulk canonical energy with the same normalisation of the source;

(d) verify that both sides are finite for τ<sub>0</sub> &gt; 0 and agree, and extract 𝒢<sub>d</sub>;

(e) check the limit of profiles that are uniform on the scale of the ball against the scalarchannel result S = K(∆)v<sup>2</sup>R<sup>2∆</sup> of [53], keeping track of the normalisation of the state;

(f) compare with the exact two-dimensional results.

<!-- PDF page 38 -->
<a id="pdf-page-38"></a>

[Original page 38 · typeset view](assets/entropy-cohomology/page-038.png)

| Mathematical result | Physical or operational meaning | Where |
|---|---|---|
| Entanglement cocycle u<sup>ω</sup> (Def. 4.1) | interaction picture of modular evolution; the connected modular Hamiltonian is the interaction | §12.1 |
| Generator K<sub>c</sub> (Prop. 4.6) for a Gibbs state | β times the interaction with its mean-field parts removed | Prop. 12.2 |
| Detection (Thm. 4.2) | ε(ω) ≠ 0 iff some connected correlator is nonzero; iff decorrelation costs randomness | §12.2 |
| Rényi strip (Thm. 4.7) | Stein, Chernoff and Hoeffding exponents for detecting correlations | §12.2 |
| Connected part (Thm. 4.5(c)) and Lemma 2.4 | Pythagorean theorem of information geometry, at the level of cocycles | §12.3 |
| Linearised class (Thm. 5.11) | normal space to the product states, with the Kubo–Mori (susceptibility) metric; canonical energy in holography | §§12.3, 12.8 |
| Modular dressing (Thm. 4.5) | thermal time of the composite system; non-geometric part of the modular flow of disjoint regions | §12.4 |
| Partition lattice (Props. 6.2–6.4) | cluster decomposition; degree one is additive along chains, tripartite information is not | §12.5 |
| Cocycle at t = i (Prop. 8.4) | correlations as non-locality of the twist of a KMS state, in the twisted cyclic theory of type III algebras | §12.6 |
| Relative cyclic cohomology, sector class (Thm. 10.2, Prop. 10.10) | the classical, non-distillable sector part of entanglement; the area term in holography | §12.7 |
| Connected JLMS (Prop. 11.1) | order-1/G<sub>N</sub> class ⇔ connected entanglement wedge | §12.8 |

[Typeset table](assets/entropy-cohomology/table-1.png)

Table 1: Dictionary between the results of the paper and their meaning.

## 12 Meaning and significance of the results

The previous sections establish what the entanglement cocycle is and what can be proved about it. This section says what the results mean. We take the results in turn and ask three questions about each: what physical mechanism it describes, which operational task it controls, and what it does <em>not</em> say. Two propositions make the physical interpretation precise in finite dimensions (Propositions 12.1 and 12.2); the remaining statements combine results proved above with known theorems, which we cite. All numerical values quoted below were checked independently. Table 1 summarises the section.

### 12.1 The entanglement cocycle as an interaction picture

In finite dimensions write K<sub>ω</sub> = − log ρ<sub>ω</sub>, K<sub>0</sub> := K<sub>A</sub> ⊗ <strong>1</strong> + <strong>1</strong> ⊗ K<sub>B</sub> = − log(ρ<sub>A</sub> ⊗ ρ<sub>B</sub>) and K<sub>c</sub> = K<sub>ω</sub> − K<sub>0</sub> as in (4.6). The modular flow <img src="assets/entropy-cohomology/inline-038-1501-0610.png" width="121" alt="Typeset mathematical expression" /> is the evolution generated

<!-- PDF page 39 -->
<a id="pdf-page-39"></a>

[Original page 39 · typeset view](assets/entropy-cohomology/page-039.png)

by the “Hamiltonian” K<sub>ω</sub> in the modular time t, with the sign convention of (2.6), and <img src="assets/entropy-cohomology/inline-039-0223-0142.png" width="120" alt="Typeset mathematical expression" /> is the evolution generated by the “free” Hamiltonian K<sub>0</sub>.

<strong>Proposition 12.1</strong> (Interaction picture)<strong>.</strong> <em>In finite dimensions,</em>

![Equation 12.1, page 39](assets/entropy-cohomology/page-039-detail-01.png)

<em>and</em> u<sup>ω</sup> <em>is the ordered exponential</em>

![Equation 12.2, page 39](assets/entropy-cohomology/page-039-detail-02.png)

<em>in which later modular times stand to the right. The cocycle identity</em> <img src="assets/entropy-cohomology/inline-039-0533-0856.png" width="120" alt="Typeset mathematical expression" /> <em>is the composition law of this interaction picture.</em>

<em>Proof.</em> The first identity is Proposition 4.6. Differentiating, <img src="assets/entropy-cohomology/inline-039-0611-0743.png" width="234" alt="Typeset mathematical expression" /> −iu<sub>t</sub> e<sup>−itK0</sup>K<sub>c</sub>e<sup>itK0</sup>, which is (12.1). The series (12.2) converges in norm because K<sub>c</sub> is bounded and σ<sup>×</sup> is isometric; it equals <strong>1</strong> at t = 0 and solves (12.1) term by term, so it coincides with u<sub>t</sub> by uniqueness for linear differential equations. The composition law is

![Original notation or diagram, page 39](assets/entropy-cohomology/page-039-detail-03.png)

Proposition 12.1 explains the role of the entanglement cocycle. The modular flow of a state is its intrinsic dynamics. For the product of the marginals this dynamics is free: the two subsystems evolve independently, each with its own modular Hamiltonian. The modular flow of ω is the same free dynamics with an interaction switched on, and u<sup>ω</sup> is the corresponding interaction-picture propagator, with the connected modular Hamiltonian as interaction. A coboundary <img src="assets/entropy-cohomology/inline-039-0918-0439.png" width="144" alt="Typeset mathematical expression" />, is the propagator of an interaction that can be removed by a local change of frame. Detection (Theorem 4.2) then says that the interaction can be removed in this way only if it vanishes.

Two points concern the passage to type III algebras. First, K<sub>ω</sub>, K<sub>A</sub>, K<sub>B</sub> and K<sub>c</sub> do not exist as operators, but u<sup>ω</sup> does, and the cocycle identity takes over the role of (12.2). This is the same step as in Araki’s perturbation theory of KMS states, in which a perturbed state is described by its Connes cocycle relative to the unperturbed one, the relative Hamiltonian [54]: in finite dimensions ρ<sub>ω</sub> = exp(log(ρ<sub>A</sub>⊗ρ<sub>B</sub>)−K<sub>c</sub>), so ω is the perturbation of ω<sub>A</sub> ⊗ ω<sub>B</sub> by K<sub>c</sub>. Second, in the thermal-time interpretation of modular flow [55], σ<sup>ω</sup> is the time flow singled out by the state, and Theorem 4.5(a) says that the thermal time of a correlated composite system is the product of the thermal times of its parts, dressed by the entanglement cocycle.

For thermal states of interacting systems the connected modular Hamiltonian has a direct meaning. Let ρ<sub>λ</sub> = e<sup>−βHλ</sup>/Z<sub>λ</sub> with H<sub>λ</sub> = H<sub>A</sub> ⊗ <strong>1</strong> + <strong>1</strong> ⊗ H<sub>B</sub> + λV . The <em>Hamiltonian of mean force</em> <img src="assets/entropy-cohomology/inline-039-1322-0298.png" width="24" alt="Typeset mathematical expression" /> of subsystem A is defined by <img src="assets/entropy-cohomology/inline-039-1322-0664.png" width="138" alt="Typeset mathematical expression" /> it is the effective Hamiltonian of a subsystem in contact with its environment at strong coupling [56, 57]. For λ = 0 we write <img src="assets/entropy-cohomology/inline-039-1380-0345.png" width="92" alt="Typeset mathematical expression" /> for the product of the Gibbs states of H<sub>A</sub> and H<sub>B</sub>, and ⟨·⟩<sub>0</sub> for expectations in it.

<strong>Proposition 12.2</strong> (Weakly coupled thermal states)<strong>.</strong> <em>In finite dimensions:</em>

<img src="assets/entropy-cohomology/inline-039-1510-0162.png" width="315" alt="Typeset mathematical expression" /> <em>for a constant</em> c<sub>λ</sub><em>;</em>

![Original notation or diagram, page 39](assets/entropy-cohomology/page-039-detail-04.png)

<!-- PDF page 40 -->
<a id="pdf-page-40"></a>

[Original page 40 · typeset view](assets/entropy-cohomology/page-040.png)

<em>(ii) to first order in</em> λ<em>,</em>

![Equation 12.3, page 40](assets/entropy-cohomology/page-040-detail-01.png)

<em>where</em> <img src="assets/entropy-cohomology/inline-040-0294-0267.png" width="154" alt="Typeset mathematical expression" /> <em>and</em> <img src="assets/entropy-cohomology/inline-040-0294-0556.png" width="154" alt="Typeset mathematical expression" /> <em>are the mean fields of</em> V

![Original notation or diagram, page 40](assets/entropy-cohomology/page-040-detail-02.png)

<em>on</em> A <em>and</em> B<em>; for</em> V = a ⊗ b<em>,</em> :V : = (a −⟨a⟩<sub>0</sub>) ⊗ (b −⟨b⟩<sub>0</sub>) <em>up to a constant;</em>

<em>(iii) the mutual information is the canonical (Kubo–Mori) variance of the connected interaction,</em>

![Equation 12.4, page 40](assets/entropy-cohomology/page-040-detail-03.png)

<em>which for commuting</em> H<sub>A</sub>, H<sub>B</sub>, a, b <em>and</em> V = a ⊗ b <em>reduces to</em> <img src="assets/entropy-cohomology/inline-040-0526-0819.png" width="27" alt="Typeset mathematical expression" /> Var<sub>0</sub>(a) Var<sub>0</sub>(b)<em>.</em>

![Original notation or diagram, page 40](assets/entropy-cohomology/page-040-detail-04.png)

<em>Proof.</em> (i) − log ρ<sub>λ</sub> = βH<sub>λ</sub> + log Z<sub>λ</sub> and <img src="assets/entropy-cohomology/inline-040-0571-0571.png" width="208" alt="Typeset mathematical expression" /> and similarly for B. (ii) By Duhamel’s formula, ∂<sub>λ</sub>ρ<sub>λ</sub>|<sub>0</sub> = −β <sub>0</sub> χ<sup>s</sup>V χ<sup>1−s</sup>ds + β⟨V ⟩<sub>0</sub>χ. Taking the partial

![Original notation or diagram, page 40](assets/entropy-cohomology/page-040-detail-05.png)

trace over B and using that χ<sup>s</sup> = (ρ<sub>A</sub>) (ρ<sub>B</sub>)<sup>s</sup> and cyclicity of Tr<sub>B</sub> in the B factor gives

![Original notation or diagram, page 40](assets/entropy-cohomology/page-040-detail-06.png)

<img src="assets/entropy-cohomology/inline-040-0658-0142.png" width="327" alt="Typeset mathematical expression" />, which is the first-order change of the Gibbs

![Original notation or diagram, page 40](assets/entropy-cohomology/page-040-detail-07.png)

state of H<sub>A</sub> + λV<sub>A</sub>. Hence <img src="assets/entropy-cohomology/inline-040-0687-0420.png" width="122" alt="Typeset mathematical expression" /> + const + O(λ<sup>2</sup>), and similarly for B; insert into (i). For V = a ⊗ b, V<sub>A</sub> = ⟨b⟩<sub>0</sub>a and V<sub>B</sub> = ⟨a⟩<sub>0</sub>b. (iii) Apply Theorem 5.11 to the curve ρ<sub>λ</sub>, which starts at the product state χ. By (ii) the class representative is h = −∂<sub>λ</sub>K<sub>c</sub>|<sub>0</sub> = −βV˚ , centred because Tr(χh) = Tr X<sub>c</sub> = 0. Since D log<sub>χ</sub> is inverse to the derivative of the exponential, X<sub>c</sub> = <sub>0</sub> χ<sup>s</sup>hχ<sup>1−s</sup>ds, so F<sub>χ</sub>(X<sub>c</sub>) = Tr(X<sub>c</sub>h) = <sub>0</sub> Tr(χ<sup>s</sup>hχ<sup>1−s</sup>h) ds,

![Original notation or diagram, page 40](assets/entropy-cohomology/page-040-detail-08.png)

and (5.9) gives (12.4). In the commuting case the integrand is independent of s and equals ⟨(a −⟨a⟩<sub>0</sub>)<sup>2</sup>⟩<sub>0</sub>⟨(b −⟨b⟩<sub>0</sub>)<sup>2</sup>⟩<sub>0</sub>.

Proposition 12.2 justifies the name “connected” literally: to leading order, the connected modular Hamiltonian is β times the interaction with its mean-field parts removed, and for a product interaction it is the product of the two <em>fluctuations</em> a −⟨a⟩ and b −⟨b⟩. The Kubo–Mori product in (12.4) is Kubo’s canonical correlation, the quantity that determines static isothermal susceptibilities [58]. The mutual information of a weakly coupled thermal state is therefore a susceptibility of the connected interaction, and it is the class representative of Theorem 5.11 whose norm is being measured. At strong coupling, (i) states that β<sup>−1</sup>K<sub>c</sub> is the part of the total Hamiltonian not accounted for by the two Hamiltonians of mean force.

### 12.2 Whether and how much: operational meaning

The entanglement class records <em>whether</em> ω is correlated, and the strip function records <em>how much</em> (Theorem 4.7). Both statements have operational content.

<strong>Correlation functions.</strong> Since ∥ω − ω<sup>×</sup>∥≤ 2S(ω∥ω<sup>×</sup>) for normal states of a von

![Original notation or diagram, page 40](assets/entropy-cohomology/page-040-detail-09.png)

Neumann algebra (Pinsker’s inequality [28]), and ω<sup>×</sup>(a ⊗ b) = ω<sub>A</sub>(a)ω<sub>B</sub>(b),

![Equation 12.5, page 40](assets/entropy-cohomology/page-040-detail-10.png)

In finite dimensions this is the bound of Wolf, Verstraete, Hastings and Cirac [59]. Conversely, a nontrivial class gives a nonzero connected correlator: if all of them vanished, ω

<!-- PDF page 41 -->
<a id="pdf-page-41"></a>

[Original page 41 · typeset view](assets/entropy-cohomology/page-041.png)

and ω<sup>×</sup> would agree on elementary tensors, hence everywhere. So ε(ω)̸ = 0 exactly when some connected two-point function is nonzero, and I(A:B) bounds all of them at once. In finite dimensions the imaginary segment of the strip bounds the trace distance from the other side: by the inequality of Audenaert et al. <img src="assets/entropy-cohomology/inline-041-0281-0682.png" width="236" alt="Typeset mathematical expression" /> for every α ∈ [0, 1], so that

![Equation 12.6, page 41](assets/entropy-cohomology/page-041-detail-01.png)

<strong>Detecting correlations.</strong> Consider n copies of the system and the task of deciding whether they are in ω<sup>⊗n</sup> or in (ω<sub>A</sub> ⊗ ω<sub>B</sub>)<sup>⊗n</sup>, that is, whether the correlations are present. The optimal error exponents of this task are read off from the strip F<sub>ω</sub> (finite dimensions, independent copies):

• <em>Stein exponents.</em> If the probability of wrongly declaring ω uncorrelated is only required to stay below a fixed bound, the other error decays at the optimal rate I(A:B), the derivative on the lower edge of the strip [61, 62]. With the roles exchanged the rate is the lautum information L(A:B), the derivative on the upper edge (Theorem 4.7(v)).

• <em>Chernoffexponent.</em> With equal priors, the minimal average error decays at the rate

![Equation 12.7, page 41](assets/entropy-cohomology/page-041-detail-02.png)

[60, 63]: the Chernoff exponent is the depth of the minimum of F<sub>ω</sub> on the imaginary segment.

• <em>Hoeffding exponents.</em> If the probability of wrongly declaring ω uncorrelated is required to decay at rate r, the optimal rate of the other error is [64, 65, 66]

![Equation 12.8, page 41](assets/entropy-cohomology/page-041-detail-03.png)

Since I<sub>α</sub> increases to I(A:B) as α ↑ 1 and I<sub>α</sub> = αL(A:B) + O(α<sup>2</sup>) as α ↓ 0, the trade-off curve runs from B(0) = I(A:B) to B(r) = 0 for r ≥ L(A:B).

Thus every point of the imaginary segment of the strip has an operational meaning, and its two endpoints are fixed by the derivatives on the two edges. The same exponents were obtained in the general W <sup>∗</sup>-algebraic setting, with Araki’s relative modular operator in place of density matrices, by Jakšić, Ogata, Pillet and Seiringer [67]; the strip function of

Proposition 3.3 is the object that enters there. If the alternative is the composite family ω<sub>A</sub> ⊗σ<sub>B</sub> with arbitrary σ<sub>B</sub>, the exponents are governed instead by Petz–Rényi divergences minimised over σ<sub>B</sub> [68]; for α = 1 the minimum is attained at σ<sub>B</sub> = ω<sub>B</sub> by Lemma 2.4, but not in general for α̸ = 1.

Table 2 evaluates these quantities for the states of Example 6.5. The noisy GHZ state has the larger total correlation T , but the noisy W state has the larger lautum information L: the two Stein exponents order the states differently, so no single number captures the strip. In both cases the minimum of F<sub>ω</sub> lies close to <img src="assets/entropy-cohomology/inline-041-1485-0681.png" width="49" alt="Typeset mathematical expression" /> and − log F<sub>ω</sub>(−i/2) is within 2 · 10<sup>−3</sup> of the Chernoff exponent.

<!-- PDF page 42 -->
<a id="pdf-page-42"></a>

[Original page 42 · typeset view](assets/entropy-cohomology/page-042.png)

| State | T | L | ξ | α<sub>∗</sub> | ξ(AB:C) | I<sub>3</sub> |
|---|---:|---:|---:|---:|---:|---:|
| GHZ | 1.6125 | 1.7663 | 0.4874 | 0.488 | 0.3939 | −0.1286 |
| W | 1.4754 | 1.8052 | 0.4640 | 0.473 | 0.3399 | −0.1211 |

[Typeset table](assets/entropy-cohomology/table-2.png)

Table 2: Operational quantities for the noisy GHZ and W states of Example 6.5 (p = 0.1). T and L are the two Stein exponents for testing ω against ω<sub>A</sub> ⊗ ω<sub>B</sub> ⊗ ω<sub>C</sub> , ξ is the Chernoff exponent (12.7) for the same test, attained at α<sup>∗</sup>, ξ(AB:C) the Chernoff exponent for the bipartition AB|C, and I<sub>3</sub> the tripartite information (12.10). GHZ has the larger total correlation, W the larger lautum information.

<strong>The cost of decorrelation.</strong> Groisman, Popescu and Winter showed that I(A:B) is the minimal rate of randomness that local random unitaries must inject to turn many copies of ω into an approximately product state [69]. In this sense a trivial entanglement class is the statement that the correlations cost nothing to erase, and the Petz derivative of the cocycle is the price.

<strong>What is detected.</strong> The class detects <em>correlations</em>, not entanglement in the narrow sense of non-separability: a separable mixed state with I(A:B) &gt; 0 has a nontrivial class (Corollary 5.7). For pure states the two notions coincide, since I(A:B) = 2S<sub>A</sub>, but pure states of type I systems are not faithful and lie outside the present framework. In quantum field theory, where local algebras have no pure normal states, the vacuum is entangled in the strict sense across spacelike separated regions, violating Bell inequalities and admitting distillation [70, 71], and its nontrivial class (Corollary 7.1) is the modular expression of this fact. Separability is not a property of local unitary orbits, so a cohomological characterisation of it would need more than the local gauge group used here.

### 12.3 Geometry of correlations

<strong>A Pythagorean theorem at the level of cocycles.</strong> In information geometry the product of the marginals is the projection of a joint distribution onto the manifold of product distributions, and the relative entropy satisfies a Pythagorean identity [72].

Lemma 2.4 is the noncommutative version: ω<sup>×</sup> is the unique product state that minimises S(ω∥ψ<sub>A</sub> ⊗ ψ<sub>B</sub>), the minimum is I(A:B), and the excess is the sum of the local relative entropies. Theorem 4.5(c) lifts this identity from numbers to unitaries,

to any product

![Equation 12.9, page 42](assets/entropy-cohomology/page-042-detail-02.png)

and its Petz derivative is Lemma 2.4. The entanglement cocycle is the component of the CRN cocycle normal to the product states; the local cocycles move along them.

<strong>Fisher information of correlations.</strong> At the infinitesimal level the same structure becomes Riemannian. The local coboundaries are the directions tangent to the product states generated by local rotations, the connected perturbations X<sub>c</sub> inject into <img src="assets/entropy-cohomology/inline-042-1479-0977.png" width="53" alt="Typeset mathematical expression" />

<!-- PDF page 43 -->
<a id="pdf-page-43"></a>

[Original page 43 · typeset view](assets/entropy-cohomology/page-043.png)

(Theorem 5.11(b)), and the splitting F<sub>χ</sub>(X) = F<sub>σA</sub>(X<sub>A</sub>) + F<sub>σB</sub> (X<sub>B</sub>) + F<sub>χ</sub>(X<sub>c</sub>) of Theorem 5.11(c) is the infinitesimal Pythagorean theorem. The second-order mutual information is half the squared Bogoliubov–Kubo–Mori length of the normal component. Among the monotone Riemannian metrics on states classified by Petz [73], this is the one whose potential is the relative entropy, and by the proof of Proposition 12.2(iii) it is Kubo’s canonical correlation of the class representative. The linearised entanglement cohomology is therefore the space of infinitesimal correlations equipped with their natural metric, the Fisher information of correlations, and in holography this metric is the canonical energy of the bulk perturbation (Section 12.8).

### 12.4 Modular time and locality

The modular flow of a single double cone in a conformal field theory is geometric [51]; that of a union of disjoint regions is not. For the free massless fermion in two dimensions the modular Hamiltonian of two intervals contains, besides a local term with a modified weight, a bilocal term that couples each point of one interval to a conjugate point of the other [52]; for the chiral current the modular Hamiltonian of two intervals is fully nonlocal [74]. The dressing theorem, Theorem 4.5, organises this structure: the modular flow of the union is the product of the two geometric flows dressed by u<sup>ω</sup>. All the nonlocal and non-geometric features, including the modified local weight and the bilocal couplings, are contained in the entanglement cocycle, which is the interaction picture of Section 12.1 for this pair of flows.

Theorem 4.2(vi) has a dynamical reading. If ℳ<sub>A</sub> is a factor and ω is correlated, the modular flow of ω does not map ℳ<sub>A</sub> ⊗ <strong>1</strong> into itself: under its own intrinsic dynamics a correlated composite system necessarily mixes its parts, and the interaction of

Proposition 12.1 cannot be confined to either subsystem. In the language of conditional expectations (Theorem 4.2(vii)), there is no way to discard B that leaves a correlated state unchanged. When ℳ<sub>A</sub> has a centre, correlations carried by the centre are exempt (Theorem 5.6); this is the exception that the sector invariants of Section 12.7 measure.

In quantum field theory these statements need no regulator. Entanglement entropies of regions are ultraviolet divergent and the one-sided modular Hamiltonians K<sub>A</sub>, K<sub>B</sub> do not exist, but the entanglement cocycle of split regions, its class and the strip function are defined from the modular data alone. The Petz–Rényi mutual informations I<sub>α</sub>, α ∈ (0, 1), are finite even when I(A:B) is not (Corollary 7.1(iv)), and by Section 12.2 they control the same testing exponents. They are therefore natural regulator-free measures of vacuum correlations between separated regions.

### 12.5 Multipartite structure: what degree one sees

The partition lattice Π<sub>n</sub> is the natural home of correlations between many parties: classical cumulants are defined from moments by Möbius inversion on it [75, 76], and the cluster decomposition of a state is a statement about it. The finest product decomposition π<sub>ω</sub> of Proposition 6.4 plays the role of the cluster decomposition, the cocycles c(π<sup>′</sup>, π) are operator-valued counterparts of the connected correlation functions between the blocks, and the chain rule of Proposition 6.3 plays the role of Möbius inversion. The total correlation T is Watanabe’s multivariate correlation [77].

<!-- PDF page 44 -->
<a id="pdf-page-44"></a>

[Original page 44 · typeset view](assets/entropy-cohomology/page-044.png)

The degree-one theory has a precise limit. The function m is additive along every chain of Π<sub>n</sub>, and it is a coboundary, m(π<sup>′</sup>, π) = M(π) − M(π<sup>′</sup>) (Section 6). Quantities that compare <em>incomparable</em> partitions are not of this form. For three parties, the tripartite information

![Equation 12.10, page 44](assets/entropy-cohomology/page-044-detail-01.png)

where the sum runs over the three atoms AB|C, AC|B, BC|A of Π<sub>3</sub>, measures the failure of the three mutual informations I(A:B), I(A:C), I(B:C) to add up to the total correlation, an inclusion–exclusion defect rather than a chain. It is the co-information of McGill [78]; for suitable regions of a topologically ordered ground state it equals −γ, where γ is the topological entanglement entropy [79, 80]; and for holographic states it is nonpositive, the monogamy of holographic mutual information [81]. For the noisy GHZ and W states I<sub>3</sub> &lt; 0 (Table 2), whereas I<sub>3</sub> = 0 for every pure tripartite state. Such inclusion–exclusion quantities are what a degree-two entanglement cohomology on Π<sub>n</sub> with modular coefficients should capture, which makes the open problem of Section 13 concrete.

### 12.6 Twisted traces and noncommutative geometry

Ordinary cyclic cohomology, and with it the index pairings of noncommutative geometry, starts from traces, which type III algebras do not have (Lemma 10.7). The way around this is to replace traces by KMS states, which are twisted traces (Lemma 8.1), and cyclic cohomology by twisted cyclic cohomology [37, 38]. For circle actions this leads to a genuine index theory for type III situations: KMS states give twisted cyclic cocycles that pair with the equivariant KK-theory of a mapping cone [82]. Proposition 8.4 shows where correlations enter such a theory. The twisted trace of a correlated state is obtained from the <em>local</em> twisted trace of the product of its marginals by transfer along <img src="assets/entropy-cohomology/inline-044-0978-0862.png" width="39" alt="Typeset mathematical expression" /> and its twist θ<sub>ω</sub> is local only for product states. Entanglement therefore appears in the twisted cyclic theory as non-locality of the twist, and the analytically continued entanglement cocycle is the noncommutative Radon–Nikodym derivative that implements it. Whether index pairings can detect this, which is part (1) of Question 8.6, is the question of whether the transfer T<sub>ui</sub> extends from degree zero to an isomorphism of twisted cyclic complexes.

### 12.7 Sectors and the classical part of entanglement

For an algebra with centre <sub>j</sub> M<sub>nj</sub> ⊗ <strong>1</strong><sub>mj</sub> , the entanglement entropy splits into a Shan-

![Original notation or diagram, page 44](assets/entropy-cohomology/page-044-detail-02.png)

non term H(p) for the sector distribution and a weighted sum of entropies inside the sectors [36, 83]. In lattice gauge theory the Shannon term, together with the edge-mode contribution, cannot be distilled into Bell pairs by local gauge-invariant operations; only the part inside the sectors can [84, 85]. The two invariants of this paper see exactly these two parts. The relative cyclic cohomology of the inclusion and the sector class (Proposition 10.10) depend on a state only through its sector distribution, measured against the tracial one (eq. (10.6)); correlations carried by the centre are invisible to the modular obstruction (Theorem 5.6). The modular side sees what happens inside the sectors. The decomposition of the paper into a state-independent cyclic part and a state-dependent

<!-- PDF page 45 -->
<a id="pdf-page-45"></a>

[Original page 45 · typeset view](assets/entropy-cohomology/page-045.png)

modular part is therefore a decomposition into the classical and the quantum part of the correlations of algebras with centre.

The same structure appears in holography. In codes with complementary recovery the area operator lies in the centre of the bulk algebra of the entanglement wedge [49], so the area term of (11.2) is of sector type: from the point of view of the bulk algebra, geometric entropy is a classical contribution carried by the centre. In states of fixed area the entanglement spectrum is flat at order 1/G<sub>N</sub> [86, 87]. For flat spectra the Petz–Rényi mutual informations do not depend on α: if ρ<sub>A</sub>, ρ<sub>B</sub> and ρ<sub>AB</sub> are normalised projections of ranks d<sub>A</sub>, d<sub>B</sub>, d<sub>AB</sub>, with the support of ρ<sub>AB</sub> in that of ρ<sub>A</sub> ⊗ ρ<sub>B</sub>, then F<sub>ω</sub>(−iα) = (d<sub>AB</sub>/d<sub>A</sub>d<sub>B</sub>)<sup>1−α</sup> and I<sub>α</sub> = log(d<sub>A</sub>d<sub>B</sub>/d<sub>AB</sub>) for all α. In the error-correction models of fixed-area states the boundary density matrices factorise into a maximally mixed factor of dimension e<sup>A/4GN</sup> and a bulk factor [86, 87]. Heuristically, the area factors then contribute (A<sub>A</sub> + A<sub>B</sub> − A<sub>AB</sub>)/4G<sub>N</sub> to every I<sub>α</sub>, independently of α, and the α-dependence of the strip on the imaginary segment comes from the bulk factor alone. The strip would then separate the geometric part of holographic correlations from their quantum part.

### 12.8 Holographic significance

<strong>Connectivity of the entanglement wedge.</strong> By Proposition 11.1, the part of the connected modular Hamiltonian of order 1/G<sub>N</sub> is ( Aˆ Aˆ Aˆ<sub>B</sub>)/4G<sub>N</sub> . In the discon-

![Original notation or diagram, page 45](assets/entropy-cohomology/page-045-detail-01.png)

nected phase of the Ryu–Takayanagi surface of AB it vanishes at leading order, and in the connected phase it does not. The order-1/G<sub>N</sub> part of the entanglement class is therefore nonzero exactly when the entanglement wedge of AB is connected. This is the modular form of the observation that entanglement between boundary regions builds connected bulk geometry [88]: the connection between the two wedges is the leading-order part of the interaction of Proposition 12.1. In the disconnected phase the class is carried by bulk fields at order <img src="assets/entropy-cohomology/inline-045-0943-0291.png" width="31" alt="Typeset mathematical expression" /> and at the transition its size jumps.

<strong>Canonical energy as the metric on linearised classes.</strong> The Fisher information of a holographic perturbation of the vacuum of a ball equals the canonical energy of the linearised bulk perturbation [40]. The cocycle involved is now the CRN cocycle (Dψ<sub>A</sub> : Dω<sub>A</sub>) of the excited state relative to the vacuum (Section 3). Linearised at the vacuum, its class is represented by δK<sub>A</sub> modulo modular coboundaries, by the argument of Theorem 5.11 with the product state replaced by the vacuum, and its Bogoliubov– Kubo–Mori norm is the Fisher information. In the language of Section 12.3, canonical energy is therefore the metric on linearised classes, and its positivity, which Hollands and Wald related to linear stability [89], is the positivity of that metric. The identity S(ψ<sub>A</sub>∥ω<sub>A</sub>) = ∆K<sub>A</sub> − ∆S<sub>A</sub> ≥ 0 is Casini’s form of the Bekenstein bound [90]; the first law saturates it at first order, and the second-order deficit is the norm of the linearised class. The companion Letter [53] tests this identification in higher dimensions. Under linearised JLMS the class maps to the class of <img src="assets/entropy-cohomology/inline-045-1352-0605.png" width="132" alt="Typeset mathematical expression" />, and its norm is tested in

![Original notation or diagram, page 45](assets/entropy-cohomology/page-045-detail-02.png)

the two universal channels of the small-ball expansion: the stress-tensor channel, checked against numerical Ryu–Takayanagi surfaces, and the channel of a scalar primary, whose canonical energy K(∆)⟨𝒪⟩<sup>2</sup>R<sup>2∆</sup> is computed in closed form in every d. The cohomological framework does not derive the equality of Fisher information and canonical energy; it identifies the object whose two sides are compared, and it organises the answer into the

<!-- PDF page 46 -->
<a id="pdf-page-46"></a>

[Original page 46 · typeset view](assets/entropy-cohomology/page-046.png)

two terms of the image, the area term and the bulk term.

<strong>Positivity as a constraint on holographic formulas.</strong> The diagnosis of Section 11.3 illustrates a general use of the framework: the second-order relative entropy is a positive-definite quadratic form in the perturbation (Proposition 5.9(c) and Theorem 5.11(c)), so any proposed coefficient that vanishes or changes sign inside the unitary range signals a normalisation error. In the present case the zero of κ<sub>d</sub> at ∆= d/2 comes from dividing by the bulk-to-boundary normalisation instead of the two-point function, and the scalarchannel coefficient K(∆) of the Letter is indeed finite and positive there.

### 12.9 What the results do not say

We collect the limitations that bound the interpretation above.

(1) The entanglement cohomology is a pointed set, not a group, and the class carries one bit: correlated or not. All quantitative information is in the analytic data of the cocycle, the strip function, not in the class.

(2) The class detects correlations, including classical ones, which classical communication can create; it is therefore not an entanglement measure in the sense of LOCC.

(3) In type III the global class ε<sub>glob</sub> may be weaker than ε (Proposition 4.3 and the remark after it), and the continuation of the cocycle to t = i requires domination conditions that we have not verified for field theories.

(4) The operational exponents of Section 12.2 refer to independent copies; for a single copy only the inequalities (12.5) and (12.6) hold.

(5) The holographic statements are conditional on JLMS on a code subspace, and the cocycle form of JLMS is Conjecture 11.2. The statements about fixed-area states in Section 12.7 are heuristic.

(6) Genuinely multipartite information beyond chains of the partition lattice, such as I<sub>3</sub>, is not captured by the degree-one theory.

Within these limits, the results identify a single object, the CRN cocycle between a state and its product of marginals, that is at the same time the interaction picture of modular dynamics, the normal part of the information geometry of correlations, the generating function of the optimal exponents for detecting them, and, in holography, the boundary expression of the connectivity of the entanglement wedge.

## 13 Conclusions

We have developed entanglement cohomology with the Connes–Radon–Nikodym cocycle as its basic object. Connes’ theorem identifies CRN cocycles with 1-cocycles of modular flows whose classes are unitary orbits of states (Theorem 3.2). For a bipartite state, the entanglement cocycle u<sup>ω</sup> = (Dω : Dω<sub>A</sub> ⊗ω<sub>B</sub>) defines a class, modulo local unitaries, which vanishes exactly for product states (Theorem 4.2). The cocycle dresses the local modular

<!-- PDF page 47 -->
<a id="pdf-page-47"></a>

[Original page 47 · typeset view](assets/entropy-cohomology/page-047.png)

flows and modular operators into the global ones (Theorem 4.5), so it encodes precisely the correlations between the subsystems in Tomita–Takesaki terms. Its analytic continuation to a strip generates the Petz–Rényi mutual informations and, through Petz’s formula, the mutual information (Theorem 4.7); its generator is the connected modular Hamiltonian. Linearisation at a product state gives a vector-space cohomology in which connected perturbations inject, with the Bogoliubov–Kubo–Mori norm equal to the second-order mutual information (Theorem 5.11).

For several parties, the CRN cocycles of the partition lattice form a multiplicative, local cocycle whose Petz derivative is the chain rule of multi-information (Propositions 6.2 and 6.3). This is the noncommutative counterpart of Baudot and Bennequin’s observation that entropy is a cocycle, with the modular action in place of conditioning. The entanglement classes single out a unique finest product decomposition (Proposition 6.4).

All of this is intrinsic to von Neumann algebras and applies to type III algebras, where the vacuum of split regions has a nontrivial entanglement class and finite Rényi mutual informations (Corollary 7.1). Takesaki’s theorem turns into the statement that modular invariance of a subsystem is equivalent to vanishing of the entanglement class, and, for algebras with centre, to correlations carried only by the centre (Theorem 5.6). At t = i the cocycle intertwines the twisted traces of ω and of the product of its marginals (Proposition 8.4). The relative cyclic cohomology of the inclusion is a complementary, state-independent invariant that detects sector structure (Theorems 9.6 and 10.2). Section 12 interprets these results physically and operationally and states their limits.

### Open problems

1. <em>Global class in type III.</em> Can a correlated faithful state of a type III tensor product be unitarily equivalent to the product of its marginals? Equivalently, is ε<sub>glob</sub> as sharp as ε beyond finite entropies?

2. <em>Higher entanglement cohomology.</em> Continuous cohomology of ℝ stops in degree one. Higher classes should arise from a cochain complex on the partition lattice with coefficients twisted by the modular flows σ<sup>ωπ</sup> , extending Section 6. Constructing it and identifying its classes with genuinely multipartite correlations, such as the tripartite information (12.10) (Section 12.5), is the main open problem of this programme.

3. <em>Comparison with state-based entanglement cohomology.</em> Relate the classes and Rényi profiles of this paper to the cohomology of Mainiero and Ferko et al. [30, 31, 32], for instance for GHZ and W states (Example 6.5), and relate the Bogoliubov–Kubo– Mori metric of Theorem 5.11 to their Hodge theory.

4. <em>Twisted relative cohomology.</em> Answer Question 8.6, in particular whether the transfer along u<sub>t=i</sub> extends to an isomorphism of twisted cyclic complexes.

5. <em>Holography.</em> Establish Conjecture 11.2, and carry out the programme of Section 11.4 for κ<sub>d</sub>(∆), starting with d = 2.

6. <em>Quantum field theory.</em> Compute the strip function F<sub>ω</sub> for free fields and separated double cones, where the modular flow of the union is known in special cases.

<!-- PDF page 48 -->
<a id="pdf-page-48"></a>

[Original page 48 · typeset view](assets/entropy-cohomology/page-048.png)

<strong>Acknowledgments.</strong> I am thankful to Kostya Zarembo for discussions on various issues and for reading the manuscript. I am grateful to V. Rubtsov for discussions and for bringing to my attention references [1] and [2]. I am also grateful to H. Dimov, T. Vetsov and A. Isaev for their interest and discussions, and to D. Grumiller for reading the draft and for comments. This work was supported in part by Bulgarian NSF grant KP-06-H88/3 and Sofia University Grant 80-10-54/2026.

<strong>Declaration.</strong> AI tools were used for editing, structuring and checking the consistency of the manuscript. The author is responsible for all results in the paper.

## A Schmidt decomposition

P<sub>dA</sub> P<sub>dB</sub> Let |ψ⟩ = <sub>m=1 n=1</sub> c<sub>mn</sub> |m⟩⊗|n⟩ and let C = (c<sub>mn</sub>), a d<sub>A</sub> × d<sub>B</sub> matrix. Its singular value decomposition C = UΛV <sup>†</sup>, with U ∈ U(d<sub>A</sub>), V ∈ U(d<sub>B</sub>) and Λ rectangular diagonal

![Original notation or diagram, page 48](assets/entropy-cohomology/page-048-detail-01.png)

with entries λ<sub>1</sub> ≥ λ<sub>2</sub> ≥· · · ≥ 0, gives the Schmidt bases |a<sub>i</sub>⟩ = <sub>m</sub> U<sub>mi</sub> |m⟩ and |b<sub>i</sub>⟩ =

![Original notation or diagram, page 48](assets/entropy-cohomology/page-048-detail-02.png)

<sub>n</sub> V<sub>ni</sub> |n⟩, and |ψ⟩ = <sub>i</sub> λ<sub>i</sub> |a<sub>i</sub>⟩⊗|b<sub>i</sub>⟩. The columns of U and V are eigenvectors of CC<sup>†</sup> and C<sup>†</sup>C, the Schmidt coefficients are the singular values of C, unique up to order, and the Schmidt rank r is the rank of C [46]. The reduced states <img src="assets/entropy-cohomology/inline-048-0713-0804.png" width="142" alt="Typeset mathematical expression" /> and

![Original notation or diagram, page 48](assets/entropy-cohomology/page-048-detail-03.png)

<img src="assets/entropy-cohomology/inline-048-0742-0142.png" width="137" alt="Typeset mathematical expression" /> have the same nonzero spectrum, so S(ρ<sub>A</sub>) = S(ρ<sub>B</sub>). The state is a product if and only if r = 1, and maximally entangled if and only if <img src="assets/entropy-cohomology/inline-048-0771-0846.png" width="145" alt="Typeset mathematical expression" /> for all i ≤ min(d<sub>A</sub>, d<sub>B</sub>).

## B Homological algebra

For an algebra 𝒜 over ℂ and an 𝒜-bimodule M, the Hochschild cochains with coefficients in M are the linear maps 𝒜<sup>⊗n</sup> → M. Cyclic theory uses M = 𝒜<sup>∗</sup>, for which

![Original notation or diagram, page 48](assets/entropy-cohomology/page-048-detail-04.png)

the convention of Section 9. We write HH<sup>n</sup>(𝒜) for HH<sup>n</sup>(𝒜, 𝒜<sup>∗</sup>). By duality, HH<sup>n</sup>(𝒜, 𝒜 ) =

![Original notation or diagram, page 48](assets/entropy-cohomology/page-048-detail-05.png)

HH<sub>n</sub>(𝒜)<sup>∗</sup>. The groups HH<sup>1</sup>(𝒜, 𝒜) (outer derivations) and HH<sup>2</sup>(𝒜, 𝒜) (infinitesimal deformations) use the coefficients M = 𝒜 and are different objects. A finite-dimensional semisimple algebra over ℂ is separable, so HH<sup>n</sup>(𝒜, M) = 0 for all n ≥ 1 and all M.

![Connes’ exact sequences in homology and cohomology](assets/entropy-cohomology/table-3.png)

Table 3: Connes’ exact sequences in homology and cohomology.

For details see [34, 33, 35].

<!-- PDF page 49 -->
<a id="pdf-page-49"></a>

[Original page 49 · typeset view](assets/entropy-cohomology/page-049.png)

## C Modular theory in finite dimensions

The general definitions are recalled in Section 2.4. In finite dimensions, with ℳ = M<sub>n</sub>(ℂ) acting on the Hilbert–Schmidt space, <img src="assets/entropy-cohomology/inline-049-0275-0536.png" width="274" alt="Typeset mathematical expression" /> and <img src="assets/entropy-cohomology/inline-049-0275-0976.png" width="53" alt="Typeset mathematical expression" /> <img src="assets/entropy-cohomology/inline-049-0304-0142.png" width="60" alt="Typeset mathematical expression" /> then (Dψ : Dφ)<sub>t</sub> acts by left multiplication with <img src="assets/entropy-cohomology/inline-049-0304-0741.png" width="161" alt="Typeset mathematical expression" /> acts by

right multiplication with <img src="assets/entropy-cohomology/inline-049-0340-0401.png" width="51" alt="Typeset mathematical expression" /> and (2.10), (2.18) and the identity <img src="assets/entropy-cohomology/inline-049-0340-0835.png" width="100" alt="Typeset mathematical expression" /> can be verified directly. For a tensor product ℳ<sub>A</sub> ⊗ℳ<sub>B</sub> the Hilbert–Schmidt space factorises, J = J<sub>A</sub> ⊗ J<sub>B</sub> and ∆<sub>ωA⊗ωB</sub> = ∆<sub>ωA</sub> ⊗ ∆<sub>ωB</sub> , which gives (4.4).

## D Finite-dimensional proofs

Throughout, ℳ is finite-dimensional with a faithful trace τ, and E : ℳ →𝒩 is the τ-preserving conditional expectation. Densities are taken with respect to τ and, on 𝒩 , with respect to τ|<sub>𝒩</sub> .

<strong>Lemma D.1.</strong> <em>If</em> φ = τ(ρ · )<em>, then</em> φ|<sub>𝒩</sub> <em>and</em> φ ◦ E <em>both have density</em> E(ρ)<em>. In particular</em> φ ◦ E = φ <em>if and only if</em> ρ ∈𝒩 <em>.</em>

<em>Proof.</em> For x ∈ℳ, τ(ρE(x)) = τ(E(ρE(x))) = τ(E(ρ)E(x)) = τ(E(E(ρ)x)) = τ(E(ρ)x), using τ ◦ E = τ and the bimodule property.

<em>Proof of Proposition 2.3 when</em> E <em>preserves</em> τ<em>.</em> Let ω = τ(σ · ) with σ ∈𝒩 and φ = τ(ρ · ). Since log σ and log E(ρ) lie in 𝒩 , τ(ρ log σ) = τ(E(ρ) log σ) and τ(ρ log E(ρ)) = τ(E(ρ) log E(ρ)). Hence

S(φ<sub>𝒩</sub> ∥ω<sub>𝒩</sub> ) + S(φ∥φ ◦ E) = τ E(ρ) log E(ρ) − E(ρ) log σ + τ ρ log ρ − ρ log E(ρ)

![Original notation or diagram, page 49](assets/entropy-cohomology/page-049-detail-01.png)

In finite dimensions, (5.4) also follows directly from log(ρ<sub>A</sub> ⊗ψ) = log ρ<sub>A</sub> ⊗<strong>1</strong>+<strong>1</strong>⊗log ψ.

<strong>Lemma D.2.</strong> <em>If</em> σ ∈𝒩 <em>is invertible, then</em> E ◦ D log<sub>σ</sub> = D log<sub>σ</sub> ◦E<em>.</em>

<em>Proof.</em> D log<sub>σ</sub>(Y ) = <sub>0</sub> (σ + s)<sup>−1</sup>Y (σ + s)<sup>−1</sup>ds, and (σ + s)<sup>−1</sup> ∈𝒩 , so the bimodule

![Original notation or diagram, page 49](assets/entropy-cohomology/page-049-detail-02.png)

property gives the claim.

<em>Proof of Proposition 5.9.</em> (a) is Lemma D.1 and (2.19). (b) Differentiating ρ<sup>it</sup>E(ρ)<sup>−it</sup> at t = 0 gives i(log ρ − log E(ρ)). Since E(ρ<sub>ε</sub>) = σ + εE(X) + O(ε<sup>2</sup>), we have log ρ<sub>ε</sub> = log σ − ε δK + O(ε<sup>2</sup>) and, by Lemma D.2, log E(ρ<sub>ε</sub>) = log σ − εE(δK) + O(ε<sup>2</sup>). (c) For f(ε) = S(ρ<sub>ε</sub>∥σ) = τ(ρ<sub>ε</sub> log ρ<sub>ε</sub>) − τ(ρ<sub>ε</sub> log σ) we find f(0) = 0, f <sup>′</sup>(0) = τ(X) = 0 and f <sup>′′</sup>(0) = F<sub>σ</sub>(X) + τ(¨ρ<sub>20</sub>) = F<sub>σ</sub>(X), because τ(ρ<sub>ε</sub>) = 1. The same computation on 𝒩 gives <img src="assets/entropy-cohomology/inline-049-1314-0268.png" width="267" alt="Typeset mathematical expression" /> and the chain rule yields <img src="assets/entropy-cohomology/inline-049-1314-0921.png" width="92" alt="Typeset mathematical expression" />

![Original notation or diagram, page 49](assets/entropy-cohomology/page-049-detail-03.png)

<img src="assets/entropy-cohomology/inline-049-1348-0144.png" width="244" alt="Typeset mathematical expression" /> Expanding F<sub>σ</sub>(X) with X = E(X) + (X − E(X)),

![Original notation or diagram, page 49](assets/entropy-cohomology/page-049-detail-04.png)

the cross terms are τ E(X) D log<sub>σ</sub>(X − E(X)) = τ E(X) D log<sub>σ</sub>(E(X − E(X))) = 0 and its symmetric counterpart, by Lemma D.2, which proves the Pythagorean identity. Finally D log<sub>σ</sub>(X −E(X)) = −(δK −E(δK)). Strict positivity follows because D log<sub>σ</sub> is a positive-definite operator on the Hilbert–Schmidt space (in an eigenbasis of σ it multiplies matrix entries by the positive divided differences of log).

<!-- PDF page 50 -->
<a id="pdf-page-50"></a>

[Original page 50 · typeset view](assets/entropy-cohomology/page-050.png)



## References

[1] P. Baudot and D. Bennequin, “The homological nature of entropy,” Entropy <strong>17</strong>, 3253–3318 (2015), doi:10.3390/e17053253.

[2] J. P. Vigneaux, “Information structures and their cohomology,” Theory Appl. Categ. <strong>35</strong>, 1476–1529 (2020) [arXiv:1709.07807 [cs.IT]].

[3] D. K. Faddeev, “On the concept of entropy of a finite probabilistic scheme,” Uspekhi Mat. Nauk <strong>11</strong>:1(67), 227–231 (1956).

[4] C. E. Shannon, “A mathematical theory of communication,” Bell Syst. Tech. J. <strong>27</strong>, 379–423 (1948).

[5] J. Aczél and Z. Daróczy, <em>On Measures of Information and Their Characterizations</em>, Academic Press, New York (1975).

[6] S. Ryu and T. Takayanagi, “Holographic derivation of entanglement entropy from AdS/CFT,” Phys. Rev. Lett. <strong>96</strong>, 181602 (2006) [arXiv:hep-th/0603001].

[7] V. E. Hubeny, M. Rangamani and T. Takayanagi, “A covariant holographic entanglement entropy proposal,” JHEP <strong>07</strong>, 062 (2007) [arXiv:0705.0016 [hep-th]].

[8] T. Faulkner, A. Lewkowycz and J. Maldacena, “Quantum corrections to holographic entanglement entropy,” JHEP <strong>11</strong>, 074 (2013) [arXiv:1307.2892 [hep-th]].

[9] N. Engelhardt and A. C. Wall, “Quantum extremal surfaces: holographic entanglement entropy beyond the classical regime,” JHEP <strong>01</strong>, 073 (2015) [arXiv:1408.3203 [hep-th]].

[10] A. Almheiri, N. Engelhardt, D. Marolf and H. Maxfield, “The entropy of bulk quantum fields and the entanglement wedge of an evaporating black hole,” JHEP <strong>12</strong>, 063 (2019) [arXiv:1905.08762 [hep-th]].

[11] D. L. Jafferis, A. Lewkowycz, J. Maldacena and S. J. Suh, “Relative entropy equals bulk relative entropy,” JHEP <strong>06</strong>, 004 (2016) [arXiv:1512.06431 [hep-th]].

[12] T. Nishioka, “Entanglement entropy: holography and renormalization group,” Rev. Mod. Phys. <strong>90</strong>, 035007 (2018) [arXiv:1801.10352 [hep-th]].

[13] E. Witten, “APS Medal for Exceptional Achievement in Research: Invited article on entanglement properties of quantum field theory,” Rev. Mod. Phys. <strong>90</strong>, 045003 (2018) [arXiv:1803.04993 [hep-th]].

[14] H. Liu, “Lectures on entanglement, von Neumann algebras, and emergence of spacetime,” arXiv:2510.07017 [hep-th].

[15] S. Leutheusser and H. Liu, “Emergent times in holographic duality,” Phys. Rev. D <strong>108</strong>, 086020 (2023) [arXiv:2112.12156 [hep-th]].

[16] E. Witten, “Gravity and the crossed product,” JHEP <strong>10</strong>, 008 (2022) [arXiv:2112.12828 [hep-th]].

<!-- PDF page 51 -->
<a id="pdf-page-51"></a>

[Original page 51 · typeset view](assets/entropy-cohomology/page-051.png)

[17] V. Chandrasekaran, G. Penington and E. Witten, “Large N algebras and generalized entropy,” JHEP <strong>04</strong>, 009 (2023) [arXiv:2209.10454 [hep-th]].

[18] H. Araki, “Type of von Neumann algebra associated with free field,” Prog. Theor. Phys. <strong>32</strong>, 956–965 (1964).

[19] K. Fredenhagen, “On the modular structure of local algebras of observables,” Commun. Math. Phys. <strong>97</strong>, 79–89 (1985).

[20] D. Buchholz, C. D’Antoni and K. Fredenhagen, “The universal structure of local algebras,” Commun. Math. Phys. <strong>111</strong>, 123–135 (1987).

[21] H. Araki, “Relative entropy of states of von Neumann algebras,” Publ. Res. Inst. Math. Sci. <strong>11</strong>, 809–833 (1976).

[22] S. Doplicher and R. Longo, “Standard and split inclusions of von Neumann algebras,” Invent. Math. <strong>75</strong>, 493–536 (1984).

[23] S. Hollands and K. Sanders, “Entanglement measures and their properties in quantum field theory,” SpringerBriefs in Mathematical Physics <strong>34</strong>, Springer (2018) [arXiv:1702.04924 [quant-ph]].

[24] A. Connes, “Une classification des facteurs de type III,” Ann. Sci. Éc. Norm. Sup. <strong>6</strong>, 133–252 (1973).

[25] M. Takesaki, <em>Theory of Operator Algebras II</em>, Encyclopaedia of Mathematical Sciences <strong>125</strong>, Springer (2003).

[26] O. Bratteli and D. W. Robinson, <em>Operator Algebras and Quantum Statistical Mechanics 2</em>, 2nd ed., Springer (1997).

[27] M. Takesaki, “Conditional expectations in von Neumann algebras,” J. Funct. Anal. <strong>9</strong>, 306–321 (1972).

[28] M. Ohya and D. Petz, <em>Quantum Entropy and Its Use</em>, Springer (1993).

[29] D. Petz, “Sufficient subalgebras and the relative entropy of states of a von Neumann algebra,” Commun. Math. Phys. <strong>105</strong>, 123–131 (1986).

[30] T. Mainiero, “Homological tools for the quantum mechanic,” arXiv:1901.02011 [hep-th].

[31] C. Ferko, E. Iyer, K. Mossayebi and G. Sanfey, “Hodge theory for entanglement cohomology,” Phys. Rev. A <strong>111</strong>, 032422 (2025) [arXiv:2410.12529 [hep-th]].

[32] C. Ferko and K. Furuya, “Entanglement cohomology for GHZ and W states,” Phys. Rev. A <strong>114</strong>, 012437 (2026) [arXiv:2512.19889 [hep-th]].

[33] A. Connes, “Noncommutative differential geometry,” Publ. Math. IHÉS <strong>62</strong>, 257–360 (1985).

[34] J.-L. Loday, <em>Cyclic Homology</em>, 2nd ed., Springer (1998).

<!-- PDF page 52 -->
<a id="pdf-page-52"></a>

[Original page 52 · typeset view](assets/entropy-cohomology/page-052.png)

[35] M. Khalkhali, “A short survey of cyclic cohomology,” arXiv:1008.1212 [math.OA].

[36] H. Casini, M. Huerta and J. A. Rosabal, “Remarks on entanglement entropy for gauge fields,” Phys. Rev. D <strong>89</strong>, 085012 (2014) [arXiv:1312.1183 [hep-th]].

[37] J. Kustermans, G. J. Murphy and L. Tuset, “Differential calculi over quantum groups and twisted cyclic cocycles,” J. Geom. Phys. <strong>44</strong>, 570–594 (2003) [arXiv:math/0110199].

[38] A. Connes and H. Moscovici, “Type III and spectral triples,” in <em>Traces in Number Theory, Geometry and Quantum Fields</em>, Aspects Math. <strong>E38</strong>, Vieweg, 57–71 (2008) [arXiv:math/0609703].

[39] H. Casini, M. Huerta and R. C. Myers, “Towards a derivation of holographic entanglement entropy,” JHEP <strong>05</strong>, 036 (2011) [arXiv:1102.0440 [hep-th]].

[40] N. Lashkari and M. Van Raamsdonk, “Canonical energy is quantum Fisher information,” JHEP <strong>04</strong>, 153 (2016) [arXiv:1508.00897 [hep-th]].

[41] T. Faulkner, F. M. Haehl, E. Hijano, O. Parrikar, C. Rabideau and M. Van Raamsdonk, “Nonlinear gravity from entanglement in conformal field theories,” JHEP <strong>08</strong>, 057 (2017) [arXiv:1705.03026 [hep-th]].

[42] R. Bousso, V. Chandrasekaran, P. Rath and A. Shahbazi-Moghaddam, “Gravity dual of Connes cocycle flow,” Phys. Rev. D <strong>102</strong>, 066008 (2020) [arXiv:2007.00230 [hep-th]].

[43] D. Z. Freedman, S. D. Mathur, A. Matusis and L. Rastelli, “Correlation functions in the CFT<sub>d</sub>/AdS<sub>d+1</sub> correspondence,” Nucl. Phys. B <strong>546</strong>, 96–118 (1999) [arXiv:hep-th/9804058].

[44] N. Lashkari, “Relative entropies in conformal field theory,” Phys. Rev. Lett. <strong>113</strong>, 051602 (2014) [arXiv:1404.3216 [hep-th]].

[45] G. Sárosi and T. Ugajin, “Relative entropy of excited states in two dimensional conformal field theories,” JHEP <strong>07</strong>, 114 (2016) [arXiv:1603.03057 [hep-th]].

[46] M. A. Nielsen and I. L. Chuang, <em>Quantum Computation and Quantum Information</em>, Cambridge University Press (2000).

[47] F. Hiai, “Quantum f-divergences in von Neumann algebras I. Standard f-divergences,” J. Math. Phys. <strong>59</strong>, 102202 (2018) [arXiv:1805.02050 [math-ph]].

[48] D. P. Palomar and S. Verdú, “Lautum information,” IEEE Trans. Inf. Theory <strong>54</strong>, 964–975 (2008).

[49] D. Harlow, “The Ryu–Takayanagi formula from quantum error correction,” Commun. Math. Phys. <strong>354</strong>, 865–912 (2017) [arXiv:1607.03901 [hep-th]].

[50] F. Ceyhan and T. Faulkner, “Recovering the QNEC from the ANEC,” Commun. Math. Phys. <strong>377</strong>, 999–1045 (2020) [arXiv:1812.04683 [hep-th]].

<!-- PDF page 53 -->
<a id="pdf-page-53"></a>

[Original page 53 · typeset view](assets/entropy-cohomology/page-053.png)

[51] P. D. Hislop and R. Longo, “Modular structure of the local algebras associated with the free massless scalar field theory,” Commun. Math. Phys. <strong>84</strong>, 71–85 (1982).

[52] H. Casini and M. Huerta, “Reduced density matrix and internal dynamics for multicomponent regions,” Class. Quant. Grav. <strong>26</strong>, 185005 (2009) [arXiv:0903.5284 [hep-th]].

[53] R. C. Rashkov, “Higher-dimensional test of the holographic dual of entanglement cohomology,” arXiv:2610.25969 [hep-th].

[54] H. Araki, “Relative Hamiltonian for faithful normal states of a von Neumann algebra,” Publ. Res. Inst. Math. Sci. <strong>9</strong>, 165–209 (1973).

[55] A. Connes and C. Rovelli, “Von Neumann algebra automorphisms and time-thermodynamics relation in generally covariant quantum theories,” Class. Quant. Grav. <strong>11</strong>, 2899–2918 (1994) [arXiv:gr-qc/9406019].

[56] J. G. Kirkwood, “Statistical mechanics of fluid mixtures,” J. Chem. Phys. <strong>3</strong>, 300–313 (1935).

[57] P. Talkner and P. Hänggi, “Colloquium: Statistical mechanics and thermodynamics at strong coupling: Quantum and classical systems,” Rev. Mod. Phys. <strong>92</strong>, 041002 (2020) [arXiv:1911.11660 [cond-mat.stat-mech]].

[58] R. Kubo, “Statistical-mechanical theory of irreversible processes I,” J. Phys. Soc. Jpn. <strong>12</strong>, 570–586 (1957).

[59] M. M. Wolf, F. Verstraete, M. B. Hastings and J. I. Cirac, “Area laws in quantum systems: mutual information and correlations,” Phys. Rev. Lett. <strong>100</strong>, 070502 (2008) [arXiv:0704.3906 [quant-ph]].

[60] K. M. R. Audenaert, J. Calsamiglia, R. Muñoz-Tapia, E. Bagan, Ll. Masanes, A. Acín and F. Verstraete, “Discriminating states: the quantum Chernoff bound,” Phys. Rev. Lett. <strong>98</strong>, 160501 (2007) [arXiv:quant-ph/0610027].

[61] F. Hiai and D. Petz, “The proper formula for relative entropy and its asymptotics in quantum probability,” Commun. Math. Phys. <strong>143</strong>, 99–114 (1991).

[62] T. Ogawa and H. Nagaoka, “Strong converse and Stein’s lemma in quantum hypothesis testing,” IEEE Trans. Inf. Theory <strong>46</strong>, 2428–2433 (2000) [arXiv:quant-ph/9906090].

[63] M. Nussbaum and A. Szkoła, “The Chernoff lower bound for symmetric quantum hypothesis testing,” Ann. Statist. <strong>37</strong>, 1040–1057 (2009) [arXiv:quant-ph/0607216].

[64] M. Hayashi, “Error exponent in asymmetric quantum hypothesis testing and its application to classical-quantum channel coding,” Phys. Rev. A <strong>76</strong>, 062301 (2007) [arXiv:quant-ph/0611013].

[65] H. Nagaoka, “The converse part of the theorem for quantum Hoeffding bound,” arXiv:quant-ph/0611289.

<!-- PDF page 54 -->
<a id="pdf-page-54"></a>

[Original page 54 · typeset view](assets/entropy-cohomology/page-054.png)

[66] K. M. R. Audenaert, M. Nussbaum, A. Szkoła and F. Verstraete, “Asymptotic error rates in quantum hypothesis testing,” Commun. Math. Phys. <strong>279</strong>, 251–283 (2008) [arXiv:0708.4282 [quant-ph]].

[67] V. Jakšić, Y. Ogata, C.-A. Pillet and R. Seiringer, “Quantum hypothesis testing and non-equilibrium statistical mechanics,” Rev. Math. Phys. <strong>24</strong>, 1230002 (2012) [arXiv:1109.3804 [math-ph]].

[68] M. Hayashi and M. Tomamichel, “Correlation detection and an operational interpretation of the Rényi mutual information,” J. Math. Phys. <strong>57</strong>, 102201 (2016) [arXiv:1408.6894 [quant-ph]].

[69] B. Groisman, S. Popescu and A. Winter, “Quantum, classical, and total amount of correlations in a quantum state,” Phys. Rev. A <strong>72</strong>, 032317 (2005) [arXiv:quant-ph/0410091].

[70] S. J. Summers and R. Werner, “Maximal violation of Bell’s inequalities is generic in quantum field theory,” Commun. Math. Phys. <strong>110</strong>, 247–259 (1987).

[71] R. Verch and R. F. Werner, “Distillability and positivity of partial transposes in general quantum field systems,” Rev. Math. Phys. <strong>17</strong>, 545–576 (2005) [arXiv:quant-ph/0403089].

[72] S. Amari and H. Nagaoka, <em>Methods of Information Geometry</em>, Translations of Mathematical Monographs <strong>191</strong>, American Mathematical Society and Oxford University Press (2000).

[73] D. Petz, “Monotone metrics on matrix spaces,” Linear Algebra Appl. <strong>244</strong>, 81–96 (1996).

[74] R. E. Arias, H. Casini, M. Huerta and D. Pontello, “Entropy and modular Hamiltonian for a free chiral scalar in two intervals,” Phys. Rev. D <strong>98</strong>, 125008 (2018) [arXiv:1809.00026 [hep-th]].

[75] G.-C. Rota, “On the foundations of combinatorial theory I. Theory of Möbius functions,” Z. Wahrscheinlichkeitstheorie verw. Gebiete <strong>2</strong>, 340–368 (1964).

[76] T. P. Speed, “Cumulants and partition lattices,” Austral. J. Statist. <strong>25</strong>, 378–388 (1983).

[77] S. Watanabe, “Information theoretical analysis of multivariate correlation,” IBM J. Res. Dev. <strong>4</strong>, 66–82 (1960).

[78] W. J. McGill, “Multivariate information transmission,” Psychometrika <strong>19</strong>, 97–116 (1954).

[79] A. Kitaev and J. Preskill, “Topological entanglement entropy,” Phys. Rev. Lett. <strong>96</strong>, 110404 (2006) [arXiv:hep-th/0510092].

[80] M. Levin and X.-G. Wen, “Detecting topological order in a ground state wave function,” Phys. Rev. Lett. <strong>96</strong>, 110405 (2006) [arXiv:cond-mat/0510613].

<!-- PDF page 55 -->
<a id="pdf-page-55"></a>

[Original page 55 · typeset view](assets/entropy-cohomology/page-055.png)

[81] P. Hayden, M. Headrick and A. Maloney, “Holographic mutual information is monogamous,” Phys. Rev. D <strong>87</strong>, 046003 (2013) [arXiv:1107.2940 [hep-th]].

[82] A. L. Carey, S. Neshveyev, R. Nest and A. Rennie, “Twisted cyclic theory, equivariant KK-theory and KMS states,” J. Reine Angew. Math. <strong>650</strong>, 161–191 (2011) [arXiv:0808.3029 [math.OA]].

[83] W. Donnelly, “Decomposition of entanglement entropy in lattice gauge theory,” Phys. Rev. D <strong>85</strong>, 085004 (2012) [arXiv:1109.0036 [hep-th]].

[84] R. M. Soni and S. P. Trivedi, “Aspects of entanglement entropy for gauge theories,” JHEP <strong>01</strong>, 136 (2016) [arXiv:1510.07455 [hep-th]].

[85] K. Van Acoleyen, N. Bultinck, J. Haegeman, M. Marien, V. B. Scholz and F. Verstraete, “The entanglement of distillation for gauge theories,” Phys. Rev. Lett. <strong>117</strong>, 131602 (2016) [arXiv:1511.04369 [quant-ph]].

[86] C. Akers and P. Rath, “Holographic Rényi entropy from quantum error correction,” JHEP <strong>05</strong>, 052 (2019) [arXiv:1811.05171 [hep-th]].

[87] X. Dong, D. Harlow and D. Marolf, “Flat entanglement spectra in fixed-area states of quantum gravity,” JHEP <strong>10</strong>, 240 (2019) [arXiv:1811.05382 [hep-th]].

[88] M. Van Raamsdonk, “Building up spacetime with quantum entanglement,” Gen. Rel. Grav. <strong>42</strong>, 2323–2329 (2010) [arXiv:1005.3035 [hep-th]].

[89] S. Hollands and R. M. Wald, “Stability of black holes and black branes,” Commun. Math. Phys. <strong>321</strong>, 629–680 (2013) [arXiv:1201.0463 [gr-qc]].

[90] H. Casini, “Relative entropy and the Bekenstein bound,” Class. Quant. Grav. <strong>25</strong>, 205021 (2008) [arXiv:0804.2182 [hep-th]].

---

> Corpus edition. R. C. Rashkov. [Source](https://arxiv.org/abs/2609.17195v5) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Converted from PDF to Markdown.
