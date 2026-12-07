# **Fractal Neural Synthesis: Constant-Storage Procedural Weight Derivation via Complex Quadratic Boundary Dynamics** 

**Volkan Dağlı**<sup>1,2,*</sup> **Zerrin Dağlı**<sup>3,4</sup> **Dağhan Dağlı**<sup>5</sup> 

> 1 _Anadolu University, Eskişehir, Türkiye_ • 

> 2 _ITouch Systems, Cukurova University Technopark, Adana, Türkiye_ 

> 3 _Mersin University, Mersin, Türkiye_ • 4 _Yusuf Kalkavan Anatolian High School, Ministry of National Education, Mersin, Türkiye_ 

> 5 _Toros Science High School, MEV (Toros University), Mersin, Türkiye_ 

ORCID: V. Dağlı 0009-0000-1587-8703 • Z. Dağlı 0000-0001-9490-6425 • D. Dağlı 0009-0003-2492-8313 

> *Corresponding author: `ask@answerr.me` • Code & Data Archive: `https://doi.org/10.5281/zenodo.22774934` 

November 2026 

# **Abstract** 

Conventional neural networks store synaptic parameters as explicit tensors whose persistent Flash footprint scales linearly ( _O_ ( _W_ )) with parameter count, constraining resourcelimited edge microcontrollers. We formulate and systematically evaluate **Fractal Neural Synthesis (FNS)** , a procedural weight derivation architecture that replaces hiddenlayer matrices with a constant 24-byte coordinate seed Θ = ( _cx, cy, ℓ_ ) _∈_ F64<sup>3anchorednearthecomplexquadratic</sup> bifurcation boundary _∂M_ of _fc_ ( _z_ ) = _z_<sup>2</sup> + _c_ . We introduce a large-bailout ( _R_ = 256) smooth escape kernel, four zero-overhead geometric sampling apertures—Cartesian Grid, coprime 3 _×_ 3 Rule-of-Thirds (Z _/_ 9Z), _ϕ_ -Vogel spiral, and multi-scale Harmonic Tripod—and prove conditional Kolmogorov ( _K_ Kolm _≤_ 192 + _c_ 0 bits) and Shannon entropy bounds. Across magnifications _ζ ∈_ [10<sup>0</sup> _,_ 10<sup>8</sup> ], _C_<sup>1</sup> Fourier and lattice-noise bases collapse to post-standardization rank _≈_ 2 _._ 25 and SHA-256 PRNG exhibits avalanche discontinuity ( _ρ ≈_ 0 _._ 019, 50 _._ 6% micro-step retention), whereas _∂M_ uniquely sustains both rank ( _≈_ 10 _._ 0) and local continuity ( _ρ ∈_ [0 _._ 81 _,_ 0 _._ 97], 89 _._ 2% retention). Under leak-free 10-fold CV across four zero-scaler-byte non-linear benchmarks, FNS with an INT8 readout surpasses 0-hidden Linear-INT8 by +3 _._ 6 to +10 _._ 8 pp while delivering 10 _._ 7 _×_ – 129 _×_ total Flash reduction (725 _×_ –2 _,_ 773 _×_ hidden reduction) relative to converged Float32 MLPs (90 _._ 30% Ionosphere in 285 B; 97 _._ 22% Optical Digits in 2 _,_ 598 B; 97 _._ 90% PenDigits in 2 _,_ 598 B; 87 _._ 00% Satimage in 1 _,_ 570 B). 

**Keywords:** Fractal Neural Synthesis, Procedural Weight Generation, Complex Quadratic Boundary Dynamics, TinyML, Model Compression, Random Features, Evolution Strategies. 

# **1 Introduction** 

Modern neural networks achieve strong empirical generalization by storing every synaptic weight as an explicit 

numerical scalar in dense tensor arrays [1], incurring linear _O_ ( _W_ ) persistent memory growth in the total scalar parameter count _W_ . While manageable on datacenter accelerators, this linear footprint creates a severe non-volatile Flash bottleneck on resource-constrained edge microcontrollers, embedded telemetry nodes, and autonomous sensors where on-chip Flash ROM is tightly bounded (32–256 KB) and static memory reads dominate system energy [2, 3]. Compression techniques—including post-training quantization, 1.58-bit ternary models [4], sparse subnetwork pruning [5], structured kernel transforms [6], and hash-bucket weight sharing [7]—reduce the constant bit prefactor per weight, yet retain _O_ ( _W_ ) or _O_ ( _B_ hash) persistent storage scaling. 

Biological nervous systems adopt a contrasting developmental strategy: compact genomic encodings orchestrate far more synaptic junctions than explicit point-by-point storage could accommodate by relying on recursive, selfsimilar morphogenetic rules. In one-dimensional complex dynamics, the connectedness locus _M ⊂_ C of the monic quadratic family _fc_ ( _z_ ) = _z_<sup>2</sup> + _c_ [8–11] offers an analytic extreme of procedural structure: a lookup-free recurrence generates a non-rectifiable bifurcation boundary _∂M_ whose local Hausdorff dimension is dim _H_ ( _∂M ∩ U_ ) = 2 for every open set _U_ intersecting _∂M_ [12]. 

In this paper, we formulate and systematically evaluate **Fractal Neural Synthesis (FNS)** , a procedural weight derivation framework that replaces explicit hiddenlayer storage with a constant 24-byte IEEE-754 Float64 coordinate seed Θ = ( _cx, cy, ℓ_ ) _∈_ F64<sup>3anchorednear</sup><sup>_∂M_.</sup> Consistent with fundamental Shannon and Kolmogorov information limits [13, 14], we do not claim to compress arbitrary high-entropy frontier language models into 24 B. Rather, we address three concrete representation-learning and TinyML systems questions: _(i) Under leak-free evaluation on genuinely non-linear, zero-scaler-byte real-world benchmarks, how does FNS compare against quantized linear classifiers, seeded-PRNG random features, hashed reservoirs, and converged quantized MLPs? (ii) What measurable structural properties separate ∂M from cryp-_ 

1 

_tographic PRNGs, smooth Fourier sums, and fixed-lattice value noise? (iii) How do geometric sampling apertures and gradient-free optimizers govern spectral conditioning and zero-readout synthesis?_ 

Building substantially upon our preliminary archive [15] (which evaluated only 2D synthetic tasks on a uniform grid), this work makes five contributions: 

1. **Smooth Boundary Kernel & Multi-Scale Generator Ablation:** We formulate a large-bailout ( _R_ = 256) smooth escape-time kernel and evaluate _∂M_ against SHA-256 PRNG, smooth 2D Fourier bases, and fixed-lattice value noise across eight magnification decades ( _ζ_ = 10<sup>_ℓ_</sup> , _ℓ ∈{_ 0 _, . . . ,_ 8 _}_ ). We demonstrate empirically that smooth _C_<sup>1</sup> generators collapse after standardization to an effective matrix rank of _≈_ 2 _._ 25 (verifying a planar Taylor-ramp rank bound), whereas SHA-256 PRNG exhibits complete cryptographic avalanche ( _ρ ≈_ 0 _._ 019, collapsing to 50 _._ 60% accuracy under a 1% micro-step). By contrast, _∂M_ uniquely combines sustained post-standardization rank ( _≈_ 10 _._ 0), local continuity ( _ρ ∈_ [0 _._ 81 _,_ 0 _._ 97]), and 89 _._ 15% micro-step stability with zero lookup tables. 

2. **Four Geometric Sampling Apertures:** We formalize and compare four zero-overhead coordinate stencils—a baseline Cartesian Grid, a 3 _×_ 3 Ruleof-Thirds nodal stencil aligned with Z _/_ 9Z modular residue indexing and dynamically coprime sub-strides, an area-preserving _ϕ_ -Vogel phyllotaxis spiral [16], and a multi-scale Harmonic Tripod ( _{_ 0 _._ 60 _,_ 1 _._ 00 _,_ 1 _._ 60 _}_ zoom cascade)—showing statistically significant accuracy improvements ( _p ≤_ 0 _._ 023 on UCI PenDigits) and up to +25 _._ 5% relative spectral rank utilization gains at zero additional persistent storage. 

3. **Zero-Scaler-Byte Non-Linear Benchmarks & Fair Baselines:** Using four genuinely non-linear realworld benchmarks requiring 0 B of feature-scaler persistence (UCI Ionosphere, Optical Digits, PenDigits, and Statlog Satimage) under unified 10-fold stratified cross-validation, we benchmark FNS transparently against 0-hidden Linear-INT8, 8-byte Seeded-PRNG RFF/ELM, fixed 2D SplitMix64 Hashed-ELM, and converged FP32/INT8/INT4 MLPs with exact layerwise scale accounting. 

4. **Information-Theoretic Capacity Bounds & Equal-Budget ES Scaling:** We prove conditional Kolmogorov complexity ( _K_ Kolm( **W** _,_ **b** _| d, H_ ) _≤_ 192 + _c_ 0 bits) and Shannon entropy bounds ( _H_ ( **W** _,_ **b** ) _≤_ 192 bits) delineating FNS’s System-1 operating regime, and evaluate four equal-budget (32 evals/gen) zeroreadout multi-patch optimizers, including a Hybrid Elitist + Rank-1 ES inspired by EGGROLL [17]. 

5. **Warmed-Up Boot Synthesis & Apples-toApples SRAM Profiling:** We quantify monotonic boot-time synthesis latency (8 _._ 05–23 _._ 29 ms) against 

identical pure-NumPy single-sample (13 _._ 6–21 _._ 0 _µ_ s) and batch (5 _._ 6–8 _._ 4 _µ_ s) SRAM inference, demonstrating parity with dense MLP forward-pass FLOPs once materialized in volatile memory. 

# **2 Related Work and Comparative Positioning** 

Procedural weight derivation intersects five established research lines, summarized in Table 1. 

**Indirect Encodings and Hypernetworks.** Compositional Pattern Producing Networks (CPPNs) and HyperNEAT [18] generate spatial connectivity matrices by querying an evolved coordinate neural network, while HyperNetworks [19] train an auxiliary network to predict target weights via backpropagation. Both approaches persist learned neural generators consuming kilobytes to megabytes. FractalNet [20] employs self-similar macrorouting without residual connections, but trains and stores all tensor weights explicitly. FNS eliminates learned generator parameters entirely via a lookup-free complex quadratic recurrence. 

**Random Features, ELMs, Fastfood, and Hashed Reservoirs.** Extreme Learning Machines (ELMs) [21, 22] and Random Fourier Features (RFF) [23,24] pair fixed nonlinear hidden projections with closed-form _L_ 2-regularized linear readouts. Fastfood [6] compresses explicit Gaussian projections from _O_ ( _dH_ ) to _O_ ( _H_ ) storage via structured Walsh–Hadamard transforms, while HashedNets [7] hash weights into _B_ hash shared buckets with sign hashing during backpropagation. Importantly, fixed ELM/RFF hidden layers can themselves be regenerated at boot from an 8-byte PRNG seed ( _O_ (1) Flash). We therefore explicitly include 8-byte Seeded-PRNG RFF and ELM alongside explicit RFF and untrained 2D Hashed-ELM in Section 5.5, isolating the exact trade-offs between PRNG reservoirs and continuous _∂M_ boundary synthesis. 

**Implicit Representations and TinyML Compression.** Periodic implicit neural representations such as SIREN [25] compress continuous signals _into_ network weights, operating in the dual direction of FNS. In TinyML, MCUNet [2], Lottery Ticket sparse subnetworks [5], and 1.58-bit ternary weights [4] push explicit weight footprints toward sub-byte precision while retaining _O_ ( _W_ ) asymptotic Flash scaling. 

**Intrinsic Dimensionality and Backprop-Free Evolution.** Li et al. [26] showed that many learning objectives possess compact intrinsic dimensions. Black-box Evolution Strategies (OpenES) [27] and recent hyperscale rank- _r_ perturbation schemes such as EGGROLL [17] remove backpropagation entirely by averaging parallel low-rank perturbations, enabling pure-integer and non-differentiable training. FNS complements this paradigm by mapping search directly into low-dimensional coordinate spaces F<sup>_P_</sup> 64<sup>_×_3</sup> . 

2 

Table 1: Comparative positioning of Fractal Neural Synthesis (FNS) against indirect encoding, random-feature, TinyML compression, and <u>gradient-free paradigms.</u> 

|**Paradigm / Reference**|**Persistent Storage**|**Generator / Mechanism**|**Scale-Free**|**Backprop-Free**|**Local Continuity**|
|---|---|---|---|---|---|
|CPPN / HyperNEAT [18]|_O_(_|G_CPPN_|_) (KB)|Evolved coordinate neural net|Bounded|Yes|Yes|
|HyperNetworks [19]|_O_(_|G_hyper_|_) (MB)|Auxiliary neural generator|No|No|Yes|
|FractalNet [20]|_O_(_W_) (MB)|Self-similar macro-topology only|Topology only|No|N/A|
|HashedNets / Fastfood [6,7]|_O_(_B_hash) / _O_(_H_)|Hash buckets / Hadamard blocks|No|No / Mode II|No|
|Seeded-PRNG ELM / RFF [21,23]|_O_(1) (8 B) + _O_(_HC_) head|Counter PRNG Gaussian / cosine map|Constant var|Yes (Mode II)|No (_ρ ≈_0)|
|SIREN / INR [25]|_O_(_W_INR) (KB–MB)|Sine-MLP encoding signals|Band-limited|No|Yes|
|MCUNet / BitNet [2,4]|_O_(_W · b/_8)|Quantized / ternary tensors|N/A|No|N/A|
|OpenES / EGGROLL [17,27]|_O_(_W_) dense weights|Full- or rank-_r_ perturbations|Param space R<sup>_W_</sup>|Yes|Yes|
|**FNS (This Work)**|_O_(1) **hidden (**24 **B)** + optional head|**Quadratic** _∂M_ **+ 4 apertures**|**Yes (**_ζ ≤_10<sup>8</sup>**)**|**Yes**|**Yes (**_ρ ≈_0_._84**)**|



# **3 Mathematical Formulation and Theoretical Bounds** 

Figure 1 illustrates the end-to-end FNS pipeline from persistent 24-byte Flash storage through large-bailout boundary evaluation, four geometric apertures, boot-time volatile SRAM materialization, and target execution environments. 

## **3.1 Large-Bailout Smooth Escape-Time Kernel** 

Consider the monic complex quadratic recurrence initialized at the critical point _z_ 0 = 0: 



<!-- Start of picture text -->
zn +1 =  fc ( zn ) =  zn 2 +  c, c  =  cx  +  icy ∈ C . (1)<br><!-- End of picture text -->

The complex parameter plane partitions disjointly as C = int( _M_ ) _⊔ ∂M ⊔_ (C _\ M_ ), where _M_ = _{c ∈_ C : sup _n≥_ 0 _|zn_ ( _c_ ) _| ≤_ 2 _}_ comprises interior hyperbolic components and the bifurcation boundary _∂M_ [10, 28]. For bounded evaluation up to iteration cutoff _M_ max (default _M_ max = 70) with large bailout radius _R_ = 256 _._ 0, we define the escape-time index without sentinel collision: 



<!-- Start of picture text -->
min� n ≤ M max :  |zn ( c ) | > R � , if escaped ,<br>N esc( c ) =<br>� ∞, otherwise ,<br>(2)<br><!-- End of picture text -->

with _n ∈{_ 1 _, . . . , M_ max _}_ . Two deterministic fields follow directly from Eq. (2): 

- **Binary Bounded Indicator** _I_ ( _c_ ) = I[ _N_ esc( _c_ ) = _∞_ ] _∈{_ 0 _,_ 1 _}_ , used for spatial area integration in Mode I quadrant boolean units; 

- **Normalized Smooth Escape-Time Potential** _ν_ ˜( _c_ ) _∈_ [0 _,_ 1], set to _ν_ ˜( _c_ ) = 1 _._ 0 if _N_ esc( _c_ ) = _∞_ , and otherwise defined via the standard smooth iteration count [10, 28]: 



<!-- Start of picture text -->
ν ( c ) =  N esc( c ) + 1  − log2 log2  |zN esc( c )( c ) |,<br>ν ˜( c ) = clip , 0 , 1  − 10 − 6 . (3)<br>� Mν (max c ) �<br><!-- End of picture text -->

Crucially, adopting a large bailout _R_ = 256 _._ 0 ensures _|zn_<sup>2+</sup><sup>_c|≈|zn|_2uponescapesothatlog</sup> 2<sup>log</sup> 2<sup>_|zn_+1</sup><sup>_|−_</sup> log2 log2 _|zn|_ = 1 + _O_ ( _R_<sup>_−_2</sup> ), eliminating the macroscopic 

_O_ (1) jump discontinuities across escape lemniscates _{c_ : _|zk_ ( _c_ ) _|_ = _R}_ that arise at the minimal bailout _R_ = 2 _._ 0. Note that _ν_ ˜( _c_ ) is a clipped, normalized monotone surrogate for _−_ log2 _G_ ( _c_ ), where _G_ ( _c_ ) = lim _n→∞_ 2<sup>_−n_</sup> ln _|zn_ ( _c_ ) _|_ is the continuous exterior Douady–Hubbard Green potential [10]. 

## **3.2 Bifurcation Frontier** _∂M_ **: Parabolic vs. Misiurewicz Scaling** 

Biological motor adaptation frequently operates via directional error boundaries rather than isotropic gradient steps [29]. In complex parameter space, _∂M_ is nowhere dense with topological dimension 1, yet Shishikura [12] proved that every nonempty open set _U_ intersecting _∂M_ has maximal metric Hausdorff dimension dim _H_ ( _∂M ∩ U_ ) = 2. 

To prevent symbol collision with complex iterates _zn_ , let _ℓ ∈_ R denote log-magnification, _ζ_ = 10<sup>_ℓ_</sup> magnification, and _s_ = 10<sup>_−ℓ_</sup> window half-width. Escape dynamics near _∂M_ depend critically on the anchor type: 

- **Parabolic Pinches and Valley Anchors:** At the period-doubling parabolic neck _c_ = _−_ 3 _/_ 4 (multiplier _λ_ = _−_ 1), vertical escape scales as _N_ esc( _−_ 3 _/_ 4 + _iϵ_ ) _∼ π/ϵ_ [30], so a fixed cutoff _M_ max = 70 saturates ( _I_ ( _c_ ) _≡_ 1) already at _ζ ≈_ 22. Displacing into the Seahorse Valley exterior boundary Θ0 = ( _−_ 0 _._ 743643887 _,_ 0 _._ 131825904 _,_ 2 _._ 15) provides rich nonsaturating boundary contrast at _M_ max = 70 for operational zooms _ℓ ∈_ [0 _._ 5 _,_ 3 _._ 5]. 

- **Misiurewicz Anchors (** _O_ (log _ζ_ ) **Depth):** At the pre-periodic Misiurewicz point _c_ Mis = _−_ 0 _._ 10109636384562 + 0 _._ 95628651080914 _i_ ( _M_ 3 _,_ 1), the critical orbit lands on a repelling fixed point of multiplier _|λ| ≈_ 1 _._ 3283 and _∂M_ is asymptotically self-similar by Tan Lei’s theorem [31]. For typical exterior points at distance _∼ ζ_<sup>_−_1</sup> from _c_ Mis, escape times grow logarithmically as Θ(log _ζ_ ), which a modest adaptive cutoff _M_ max( _ζ_ ) = 70 + 40 _ℓ_ tracks cleanly across eight decades ( _ζ ∈_ [10<sup>0</sup> _,_ 10<sup>8</sup> ]) with zero added persistent bytes. 

## **3.3 Four Geometric Sampling Apertures** 

Given a 24-byte coordinate seed Θ = ( _cx, cy, ℓ_ ) _∈_ F64<sup>3(</sup><sup>_s_=</sup> 10<sup>_−ℓ_</sup> ), synthesizing hidden weights **W** _∈_ R<sup>_d×H_</sup> and biases 

3 



<!-- Start of picture text -->
Fractal Neural Synthesis (FNS): End-to-End Procedural Weight Derivation & Verification Pipeline<br>1.  O (1)  Persistent Seed 2. Boundary Kernel 3. Geometric Apertures 4. SRAM & Readout 5. Verified Targets<br>Coordinate Tuple  Θ Complex Quadratic Map (A) Cartesian Grid Volatile SRAM Buffer Edge TinyML MCUs<br>3 × IEEE-754 Float64( cx ,  cy ,  ℓ ) ∈  3 64 Smooth Bailout  zn  + 1 =  zn 2 +  c , R z 0  = 256  = 0 Uniform spatial lattice(baseline sampling) Synthesized Once at Boot W  ∈ ℝ d  ×  H , b  ∈ ℝ H ARM Cortex-M4 Flash < 1  μ W SRAM retention O (1)<br>= 24 Bytes (192 bits) Cutoff  M max = 70 LeCun Fan-In (0 Extra B)<br>(B) 3×3 Rule-of-Thirds 40-Core NUMA Metal<br>ℤ /9 ℤ  modular residue Bare-metal throughput &<br>Multi-Patch Ensembles Bifurcation Frontier  ∂  nodal grid stencil Mode I: 0-Byte Readout zero-lock scaling<br>Zero Persistent HiddenTensor in Flash ROM Θ  ∈  P 64  × 3  (24 P  B) Scale-Free (10Smooth Escape ̃Zero Lookup Tablesdim H  (∂  ∩ U 0 ) = 2→10 ν ( c ) 8 ) (C)  ϕ -Vogel Spiral Continuous Drift TrackingFully Procedural Gates &(24–144 B Total Flash) On-Chain Reflex Oracles<br>Golden angle 2 π / ϕ 2 Deterministic EVM<br>area-preserving disk intra-block circuit breakers<br>Backprop-Free Search Formal Safety Gate Mode II: Compact Head<br>Elitist Coordinate Walk & Lean 4 Escape Invariance (D) Harmonic Tripod Closed-Form Ridge Readout Hybrid System-1 / 2 AI<br>Low-Rank ES (EGGROLL) (| zn | > 2 ⇒| zn  +  k | →∞) {0.60, 1.00, 1.60} zoom FP32 or INT8 Quantized Deterministic reflex gate +<br>Gradient-Free Updates 0 sorry / 0 custom axioms multi-scale cascade Fast  O ( dH ) SRAM Pass System-2 LLM reasoning<br>  Fitness Feedback  (Θ)  (Offline Coordinate / Low-Rank ES Optimization  —  Zero Backpropagation)<br>Information-Theoretic Capacity Scope: Conditional Kolmogorov complexity  K Kolm( W ,  b  ∣ d ,  H ) ≤192 +  c 0 bits,  H ( W ,  b ) ≤192 bits per seed — optimal for  O (1)-Flash System-1 edge boundaries; complementary to System-2 LLMs.<br><!-- End of picture text -->

Figure 1: End-to-end Fractal Neural Synthesis (FNS) pipeline. A 24-byte coordinate tuple Θ = ( _cx, cy, ℓ_ ) _∈_ F64<sup>3drives</sup> the lookup-free quadratic kernel _fc_ ( _z_ ) = _z_<sup>2</sup> + _c_ ( _R_ = 256) along _∂M_ , sampled through four geometric apertures into a boot-time volatile SRAM buffer supporting either 0-byte procedural Mode I reflexes or compact FP32/INT8 Mode II readouts. 

**b** _∈_ R<sup>_H_</sup> requires _M_ = ( _d_ + 1) _H_ deterministic complex coordinates _{Ck}_<sup>_M_</sup> _k_ =0<sup>_−_1.Wedefineandevaluatefourzero-</sup> overhead geometric apertures: 

1. **Cartesian Grid (Baseline):** Evaluates a uniform _⌈_ _~~√~~ M ⌉×⌈_ _~~√~~ M ⌉_ lattice over [ _cx−s, cx_ + _s_ ] _×_ [ _cy−s, cy_ + _s_ ] truncated to _M_ points. For minimal 2-input boolean gates (Experiment 1), a 128 _×_ 128 grid partitioned into four quadrants ( _Q_ 1 _, Q_ 2 _, Q_ 3 _, Q_ 4) maps interior dark ratios **R** _Q ∈_ [0 _,_ 1]<sup>4</sup> directly to **_θ_** = ( _w_ 1 _, w_ 2 _, w_ 3 _, b_ ) = 6 _._ 0( **R** _Q −_<sup><u>1</u></sup> 2<sup>**1**4)(retaining</sup><sup>_w_1</sup><sup>_, w_2</sup><sup>_, b_).</sup> 

2. 3 _×_ 3 **Rule-of-Thirds Nodal Grid (** Z _/_ 9Z **):** Partitions the window into nine sub-basins indexed by _rk_ = _k_ mod 9 _∈_ Z _/_ 9Z, with macro-offsets _uk_ = _⌊rk/_ 3 _⌋−_ 1, _vk_ = ( _rk_ mod 3) _−_ 1, and layer index _qk_ = _⌊k/_ 9 _⌋_ . Inside each 1 _/_ 3 _×_ 1 _<u>/</u>_ 3 basin of subgrid width _L_ sub = max(2 _, ⌈_ ~~�~~ _⌈M/_ 9 _⌉⌉_ ), we choose the smallest integers _pr ≥_ 5 _, pc ≥_ 7 coprime to _L_ sub (gcd( _pr, L_ sub) = gcd( _pc, L_ sub) = 1) so no sub-row or sub-column collapses: 



<!-- Start of picture text -->
Ck = � cx  + 3 2 s � vk  + ( ⌊qk/L sub ⌋ L pc sub +3 − rk 1 ) mod L sub − 1 2 ��<br>+  i � cy  + 2 3 s � uk  + qkpr L sub mod − 1 L sub − 2 1 �� . (4)<br><!-- End of picture text -->



<!-- Start of picture text -->
( ϕ  = (1 + √ 5) / 2):<br>k  + 0 . 5<br>Ck = cx  +  s cos( kαϕ )<br>� � M �<br>k  + 0 . 5<br>+  i cy  +  s sin( kαϕ ) . (5)<br>� � M �<br><!-- End of picture text -->

By Hurwitz’s theorem [32], _ϕ_ is worst-approximable by rationals, preventing low-period angular clustering of consecutive indices _k, k_ + 1 (though parastichy alignment persists at Fibonacci column lags _Fm ∈{_ 8 _,_ 13 _,_ 21 _,_ 34 _, . . . }_ ). 

4. **Multi-Scale Harmonic Tripod (** _{_ 0 _._ 60 _,_ 1 _._ 00 _,_ 1 _._ 60 _}_ **):** Breaks Fibonacci-lag column alignment by interleaving three concentric Vogel tiers ( _t_ = _k_ mod 3, _jk_ = _⌊k/_ 3 _⌋_ , _M_ tier = _⌈M/_ 3 _⌉_ ) with zoom multipliers _τt ∈{_ 0 _._ 60 _,_ 1 _._ 00 _,_ 1 _._ 60 _}_ (producing radii _s/τt_ ) and 120<sup>_◦_</sup> phase shifts: 



<!-- Start of picture text -->
jk  + 0 . 5<br>Ck = cx  + s cos jkαϕ  + 2 πt<br>� τt � M tier � 3 � �<br>jk  + 0 . 5<br>+  i cy  + s sin jkαϕ  + 2 πt .<br>� τt � M tier � 3 � �<br>(6)<br><!-- End of picture text -->

3. **Area-Preserving** _ϕ_ **-Vogel Phyllotaxis Spiral:** Distributes _M_ points at uniform areal density over the disk _D_ ( _c, s_ ) using Vogel’s Fermat spiral [16] and the golden angle _αϕ_ = 2 _π/ϕ_<sup>2</sup> _≈_ 2 _._ 39996 rad 

Let **u** = [ _ν_ ˜( _C_ 0) _, . . . ,_ ˜ _ν_ ( _CM −_ 1)]<sup>_T_</sup> _∈_ [0 _,_ 1]<sup>_M_</sup> with population mean _µ_ ( **u** ) and standard deviation _σ_ ( **u** ). Adding **0 persistent bytes** , boot-time synthesis applies per-tensor standardization ( _ε_ = 10<sup>_−_8</sup> ), row-major (C-order) reshap- 

4 

ing, and LeCun fan-in variance scaling [33]: 



<!-- Start of picture text -->
u ˜ = u  − µ ( u ) (7)<br>σ ( u ) +  ε ,<br>W  = √ γ d reshape C d×H (˜ u 0: dH ) , b  = 2 1 u ˜ dH : M .<br><!-- End of picture text -->

- **3.4 Storage Complexity, Ephemeral SRAM, and Information-Theoretic Bounds** 

Distinguishing persistent non-volatile Flash ROM from volatile runtime SRAM clarifies FNS’s systems profile: 

- **Persistent Flash ROM (** _O_ (1) **Hidden Storage):** A single seed Θ _∈_ F<sup>3</sup> 64<sup>occupies exactly 24B regardless</sup> of _d_ or _H_ . Mode I multi-patch networks store 24 _P_ B total (0 B readout). Mode II networks store 24+ _B_ head bytes, where _B_ head = 4( _H_ + 1) _C_ out (FP32) or ( _H_ + 1) _C_ out + 4 (symmetric INT8 + one 4-byte Float32 scale), with _C_ out = 1 for binary and _C_ out = _C_ for multi-class tasks. 

- **Ephemeral Volatile SRAM Scratchpad:** Synthesis executes strictly once at device power-on, populating ( **W** _,_ **b** ) in volatile SRAM. Runtime inferences then execute standard dot products with zero escapetime iterations; during MCU duty-cycle sleep, modern ARM Cortex-M4 standby retention holds kilobytes of SRAM below 1 _µ_ W [3]. 

**Proposition 1** (Information-Theoretic Capacity Ceiling) **.** _Let F_ FNS : F<sup>3</sup> 64<sup>_→_F</sup><sup>_d_</sup> 64<sup>_×H_</sup> _×_ F<sup>_H_</sup> 64<sup>_denotethedeterministic_</sup> _FNS synthesis map of Eqs._ (1) _–_ (7) _for fixed dimensions_ ( _d, H_ ) _, cutoff M_ max _, aperture A, and fixed program length c_ 0 _bits. Then:_ 

_1._ **_Conditional Kolmogorov Complexity:_** _Every synthesized hidden tensor satisfies K_ Kolm( **W** _,_ **b** _| d, H, M_ max _, A_ ) _≤_ 192 + _c_ 0 _bits [14], independent of d and H._ 

_2._ **_Image Cardinality & Shannon Entropy:_** _The image contains strictly fewer than_ 2<sup>192</sup> _distinct hidden tensors, |_ Im( _F_ FNS) _| <_ 2<sup>192</sup> _. For any distribution over finite seeds_ Θ _∈_ F<sup>3</sup> 64<sup>_,theShannonentropysatisfies_</sup> _H_ ( **W** _,_ **b** ) _≤ H_ (Θ) _≤_ 192 _bits [13]._ 

_Proof._ (1) Given ( _d, H, M_ max _, A_ ) as side information, a prefix-free program of constant length _c_ 0 parses the 192-bit IEEE-754 representation of Θ and deterministically executes Eqs. (1)–(7) to emit ( **W** _,_ **b** ), establishing _K_ Kolm( **W** _,_ **b** _| d, H, M_ max _, A_ ) _≤_ 192 + _c_ 0. (2) Because F<sup>3</sup> 64<sup>hasatmost2192bitpatterns(strictlyfewerexcluding</sup> `NaN` / `Inf` ) and _F_ FNS is deterministic, _|_ Im( _F_ FNS) _| ≤|_ F<sup>3</sup> 64<sup>_| <_</sup> 2<sup>192</sup> ; by the data processing inequality for discrete entropy, _H_ ( _F_ FNS(Θ)) _≤ H_ (Θ) _≤_ log2 _|_ F<sup>3</sup> 64<sup>_| ≤_192bits.</sup> 

**Remark 1** (Mode II Expressivity and Open Density Question) **.** _In Mode II, adding a trainable linear head_ 

**W** out _∈_ R<sup>(</sup><sup>_H_+1)</sup><sup>_×C_out</sup> _lifts the_ 192 _-bit hidden ceiling to O_ ( _HC_ out) _total storage while keeping hidden Flash O_ (1) _. By classical ridge-function theory [22, 34, 35], universal approximation on compact subsets K ⊂_ R<sup>_d_</sup> _holds if the hidden feature dictionary {_ 1 _,_ tanh( **w** _j_<sup>_T_</sup><sup>**x**+</sup><sup>_bj_)</sup><sup>_}H_</sup> _j_ =1<sup>_spansa_</sup> _dense subspace of C_ ( _K_ ) _as H →∞. Because FNS rows are deterministic evaluations of ν_ ˜ _rather than i.i.d. draws from a full-support measure, FNS does not automatically inherit probabilistic ELM/RFF universality theorems, and full matrix rank_ rankeff ( **W** ) _alone does not imply C_ ( _K_ ) _-density. Proving analytical density of deterministic ∂M-generated dictionaries remains an open theoretical question; here we assess conditioning empirically via effective spectral rank [36] and held-out cross-validation._ 

Proposition 1 and Remark 1 define FNS’s epistemic scope: consistent with intrinsic-dimension theory [26] and No Free Lunch bounds [37], FNS targets compact, deterministic System-1 classifiers and edge controllers rather than high-entropy System-2 language models. 

# **4 Backprop-Free Synthesis and Optimization Algorithms** 

FNS trains without computing backward gradients through hidden weight tensors under two operational regimes unified in Algorithm 1: 

**Mode I (Zero-Readout Coordinate Search).** For boolean gates (24 B/unit), 2-layer XOR (72 B), and compact zero-readout classifiers (48–144 B), all weights are synthesized from coordinate matrices **Θ** _∈_ F<sup>_P_</sup> 64<sup>_×_3</sup> . We compare four gradient-free optimizers under a strict equal evaluation budget ( _N_ pop candidates/generation): 

- _Elitist Coordinate Walk:_ Retains the best anchor verbatim and mutates ( _cx, cy_ ) with scale-coupled variance _σc_<sup>2</sup><sup>_s_2and</sup><sup>_ℓ_with</sup><sup>_σ_</sup> _ℓ_<sup>2.</sup> 

- _Antithetic Full-Rank ES [27]:_ Samples _N_ pop _/_ 2 i.i.d. matrices [ **_ϵ_** _i_ ] _p,j ∼N_ (0 _,_ 1), evaluates antithetic pairs **Θ** _±_ **_σ_** _⊙_ **_ϵ_** _i_ , and updates via rank-shaped fitness differences. 

- _EGGROLL-Inspired Rank-1 ES [17]:_ Replaces fullrank perturbations with rank-1 outer products **E** _i_ = **u** _i_ **v** _i_<sup>_T_(</sup><sup>**u**</sup><sup>_i∼N_(</sup><sup>**0**</sup><sup>_,_</sup><sup>**I**</sup><sup>_P_),</sup><sup>**v**</sup><sup>_i∼N_(</sup><sup>**0**</sup><sup>_,_</sup><sup>**I**3)),matchingen-</sup> trywise unit variance while cutting per-worker noise dimension from 3 _P_ to _P_ + 3. 

- _Hybrid Elitist + Rank-1 ES:_ Anchors the rank-1 ES iterate **Θ** ES toward the best discovered boundary state **Θ**<sup>_∗_</sup> via convex pull **Θ** _←_ 0 _._ 55 **Θ**<sup>_∗_</sup> + 0 _._ 45 **Θ** ES, combining structured low-rank updates with boundary-cliff retention. 

**Mode II (Procedural Reservoir + Compact Ridge Head).** A single 24-byte seed Θ synthesizes ( **W** _,_ **b** ) once via Eq. (7). Letting **H** = tanh( **X** tr **W** + **1** _N_ tr **b**<sup>_T_</sup> ) 

5 

**Algorithm 1** FNS Boot-Time Weight Synthesis and Dual- <u>Mode Inference</u> 

**Input:** Persistent seed Θ = ( _cx, cy, ℓ_ ) _∈_ F<sup>3</sup> 64<sup>(24B)[or</sup><sup>**Θ**</sup><sup>_∈_F</sup><sup>_P_</sup> 64<sup>_×_3</sup> for Mode I], dimensions ( _d, H_ ), aperture _A_ , cutoff _M_ max, bailout _R_ = 256. **Output:** Volatile SRAM buffer ( **W** _,_ **b** ) and prediction _y_ ˆ. **Phase A: One-Time Boot Synthesis (Flash** _→_ **SRAM)** 1: Set _s ←_ 10<sup>_−ℓ_</sup> and _M ←_ ( _d_ + 1) _H_ . 2: Compute _{Ck}_<sup>_M_</sup> _k_ =0<sup>_−_1</sup> via aperture _A_ (Eqs. (4)–(6)). 3: Evaluate smooth escape potential _uk ← ν_ ˜( _Ck_ ) (Eqs. (1)–(3)). 4: Standardize and reshape ( **W** _,_ **b** ) via Eq. (7) into SRAM (0 extra B). **Phase B: Offline Backprop-Free Training** 5: **if** Mode I (0 B readout) **then** optimize **Θ** via Elitist Walk or Hybrid Rank-1 ES. 6: **else** (Mode II) fit ridge head **W** out _←_ ( **H**<sup>˜</sup><sup>_T_</sup> **H**<sup>˜</sup> + _λ_ **I** )<sup>_−_1 ˜</sup> **H**<sup>_T_</sup> **Y** ; optionally quantize **W** out to symmetric INT8. **Phase C: Runtime SRAM Inference (** _O_ ( _dH_ ) **dot-product,** 0 **fractal ops)** 7: Compute **h**<sup>˜</sup> = [tanh( **W**<sup>_T_</sup> **x** + **b** ); 1] _∈_ R<sup>_H_+1</sup> and score **s** = **W** out<sup>_T_</sup><sup>**h**˜.</sup> 8: Return _y_ ˆ = I[ _s_ 1 _≥_ 0] if _C_ out = 1, else _y_ ˆ = arg max _c sc_ . 

and **H**<sup>˜</sup> = [ **H** _,_ **1** _N_ tr] _∈_ R<sup>_N_tr</sup><sup>_×_(</sup><sup>_H_+1)</sup> , we solve the closedform ridge readout **W** out = ( **H**<sup>˜</sup><sup>_T_</sup> **H**<sup>˜</sup> + _λ_ **I** )<sup>_−_1 ˜</sup> **H**<sup>_T_</sup> **Y** (with **Y** _∈{−_ 1 _,_ +1 _}_<sup>_N_tr</sup><sup>_×_1</sup> for binary or one-hot _{_ 0 _,_ 1 _}_<sup>_N_tr</sup><sup>_×C_</sup> for multi-class). Symmetric INT8 quantization stores = = **W** _q_ clip(round( **W** out _/sq_ ) _, −_ 127 _,_ 127) with _sq_ (max _i,j |_ [ **W** out] _i,j|_ + 10<sup>_−_12</sup> ) _/_ 127 (4 B). 

# **5 Empirical Evaluation and Controlled Ablations** 

## **5.1 Experimental Protocol, Hyperparameters, and Statistical Rigor** 

All experiments were executed deterministically in Python (NumPy 2.4.6, SciPy 1.17.1, `scikit-learn` 1.9.1 [38]) on an Intel64 host (Family 6 Model 78, 4 logical CPUs, Windows 10). All continuous and real-world evaluations employ strict, leak-free 10-fold stratified cross-validation (unified across both tables and Pareto curves). Crucially, all four real-world benchmarks in Experiments 3 and 4 use native or fixed-constant input scaling requiring **0 persistent scaler bytes** in Flash. We report Mean _±_ SD test accuracy, Macro-F1, exact Hidden/Readout/Total Flash bytes (including +8 B per quantized MLP layer for separate weight and bias FP32 scales), and uncorrected two-sided paired Wilcoxon signed-rank _p_ -values [39] across the 10 folds (noting significance under Holm– Bonferroni family-wise correction where relevant). Fixed Mode II hyperparameters are disclosed explicitly: anchor Θ0 = ( _−_ 0 _._ 743643887 _,_ 0 _._ 131825904 _,_ 2 _._ 15), _M_ max = 70, _R_ = 256 _._ 0; Experiment 1 uses _H_ = 64, _γ_ = 2 _._ 8, _λ_ = 10<sup>_−_3</sup> , RFF scale 1 _._ 8, converged MLP ( `ReLU` , `L-BFGS` , _α_ = 10<sup>_−_3</sup> , `max_iter` =1000); Experiments 3–4 use _H_ = 256, _γ_ = 1 _._ 8, _λ_ = 0 _._ 5, RFF scale 1 _._ 4 _/_ _~~√~~ d_ , converged MLP ( `ReLU` , Adam [40], _α_ = 10<sup>_−_3</sup> , `max_iter` =400). 

Table 2: Experiment 1: Strict 10-Fold Stratified CV on 2D Manifolds ( _H_ = 64, Converged MLP Baseline, +8 B/Layer <u>Quantized</u> MLP Scales). 

|**Dataset**|**Model**|**Acc. (%)**|**F1 (%)**<br>**H / **|**R / **|**T (B)**<br>_p_ **vs. MLP**|
|---|---|---|---|---|---|
||FNS-Grid (FP32)|99_._80_±_0_._63|99.80<br>24 /|260|/ 284<br>1.0000|
||FNS-Spiral (INT8)|99_._00_±_1_._25|99.00<br>24|/ 69|/ **93**<br>0.0312|
||Linear-INT8 (0-Hid)|87_._40_±_3_._41|87.38<br>0|/ 7 /|7<br>0.0020|
|Two-Moons|Seeded-RFF (INT8)|99_._90_±_0_._32|99.90<br>8 /|69 /|77<br>1.0000|
||MLP (FP32, L-BFGS)|99_._90_±_0_._32|99.90<br>768 /|260|/ 1,028<br>—|
||MLP (INT8)|99_._90_±_0_._32|99.90<br>200|/ 73|/ 273<br>1.0000|
||MLP (INT4)|99_._60_±_0_._97|99.60<br>104|/ 41|/ 145<br>0.5000|
||FNS-Grid (FP32)|96_._00_±_5_._16|95.98<br>24 /|260|/ 284<br>0.0625|
||FNS-Spiral (FP32)|91_._00_±_6_._58|90.95<br>24 /|260|/ 284<br>0.0078|
||FNS-Spiral (INT8)|58_._50_±_14_._54|57.30<br>24|/ 69|/ 93<br>0.0020|
|Two-Spirals|Linear-INT8 (0-Hid)|66_._00_±_7_._38|65.63<br>0|/ 7 /|7<br>0.0020|
||Seeded-RFF (INT8)|99_._50_±_1_._58|99.50<br>8 /|69 /|77<br>1.0000|
||MLP (FP32, L-BFGS)|99_._50_±_1_._58|99.50<br>768 /|260|/ 1,028<br>—|
||MLP (INT4)|95_._50_±_5_._50|95.45<br>104|/ 41|/ 145<br>0.0625|



- **5.2 Experiment 1: Zero-Readout Boolean Logic and Converged-Baseline 2D Manifolds** 

**Fully Procedural Boolean Logic (0-Byte Readout).** Across _N_ runs = 10 independent evolutionary seeds ( _N_ pop = 36, verified at 128 _×_ 128 resolution on _every_ solved run), 24-byte 4-Quadrant synthesis solved OR (10 _/_ 10 runs, median 3 _._ 0 gens, IQR 1 _._ 0), AND (8 _/_ 10, median 13 _._ 0, IQR 11 _._ 8), NAND (10 _/_ 10, median 10 _._ 5, IQR 24 _._ 0), and NOR (10 _/_ 10, median 2 _._ 0, IQR 1 _._ 8). Composing three synthesized 24-byte seeds (OR and NAND feeding a synthesized AND output neuron) with pure continuous sigmoid activations (fixed gain 3 _._ 0, no hard binarization) resolves the non-linear XOR barrier [41] at 100 _._ 0% **accuracy in** 72 **B total storage and** 0 **B readout** , yielding output probabilities [0 _._ 020 _,_ 0 _._ 926 _,_ 0 _._ 932 _,_ 0 _._ 145] (minimum decision margin 0 _._ 355). 

**2D Manifolds Against Converged Baselines.** Table 2 and Figure 5(a)–(b) report 10-fold CV results on Two-Moons ( _N_ = 1000 _, σ_ = 0 _._ 10) and Two-Spirals [42] ( _N_ = 200 _, σ_ = 0 _._ 04) with _H_ = 64. On Two-Moons, FNS-Grid (FP32) achieves 99 _._ 80% _±_ 0 _._ 63% (284 B, _p_ = 1 _._ 000 vs. converged MLP) and FNS-Spiral (INT8) reaches 99 _._ 00% _±_ 1 _._ 25% **in** 93 **B** (+11 _._ 60 pp over 0-hidden LinearINT8 at 87 _._ 40%, while matching converged FP32 MLP’s 99 _._ 90% at 11 _._ 1 _×_ smaller Flash). On Two-Spirals, FNSGrid (FP32) achieves 96 _._ 00% _±_ 5 _._ 16% (+30 _._ 00 pp over Linear-INT8’s 66 _._ 00%, _p_ = 0 _._ 0625 vs. converged MLP’s 99 _._ 50%). Equally important, two honest limitations appear in Table 2: (i) aggressive INT8 readout quantization on Two-Spirals degrades FNS-Spiral sharply (91 _._ 00% _→_ 58 _._ 50%), showing high-curvature winding boundaries require FP32 readouts, and (ii) with fixed unoptimized hidden layers, 8-byte Seeded-PRNG RFF matches converged MLP (99 _._ 90% / 99 _._ 50%) in 77 B. 

6 

## **5.3 Experiment 2: Generator Ablation (** _∂M_ **vs. PRNG, Fourier, and Lattice Noise)** 

A central baseline question is what distinguishes _∂M_ from other 24-byte deterministic generators: a SHA-256 PRNG keyed by Θ, a fixed smooth 2D Fourier basis (6 harmonics, 0 LUT), and a fixed 64 _×_ 64 _C_<sup>1</sup> smoothstep value-noise lattice (16 KB FP32 LUT). We evaluated all four across _ℓ ∈{_ 0 _, . . . ,_ 8 _}_ around _c_ Mis ( _M_ max( _ζ_ ) = 70 + 40 _ℓ_ , 12 trials/scale), measuring: (a) the standardized 16 _×_ 16 effective matrix rank after applying Eq. (7), (b) local coordinate correlation _ρ_ (Θ _,_ Θ + **_δ_** ) = corr( **u** (Θ) _,_ **u** (Θ + **_δ_** )) for micro-step **_δ_** = (0 _._ 02 _s,_ 0 _,_ 0), and (c) a 48-byte zero-readout continuous domain-drift tracking task applying **identical zero-byte z-score standardization across all four generators** on Two-Moons rotated through _θ ∈{_ 0<sup>_◦_</sup> _,_ 15<sup>_◦_</sup> _,_ 30<sup>_◦_</sup> _,_ 45<sup>_◦_</sup> _,_ 60<sup>_◦_</sup> _}_ ( _N_ runs = 10, 10 online steps/drift, plus 1% micro-step perturbation retention from each discovered _θ_ = 0<sup>_◦_</sup> anchor). Figure 2 and Table 3 establish three sharp structural separations: 

1. **Post-Standardization** _C_<sup>1</sup> **Taylor-Ramp Collapse:** For any _C_<sup>1</sup> generator _g_ , zooming to _s →_ 0 yields _g_ ( _c_ 0 + _s_ **p** _k_ ) = _g_ ( _c_ 0) + _s∇g_ ( _c_ 0)<sup>_T_</sup> **p** _k_ + _O_ ( _s_<sup>2</sup> ). Even _after_ dividing by _σ_ ( **u** ) via Eq. (7), standardized patches degenerate into a planar ramp **g** ˆ<sup>_T_</sup> **p** _k_ of matrix rank _≤_ 2. Empirically, both Smooth Fourier (rankeff = 2 _._ 26) and Fixed-Lattice Value Noise (2 _._ 25, bounded by finite spatial bandwidth and _C_<sup>1</sup> smoothstep interpolation) collapse onto this bound for _ℓ ≥_ 3, degrading 48B drift tracking to 53 _._ 54% and 66 _._ 51%, respectively. 

Table 3: Experiment 2: Multi-Scale Generator Properties ( _ℓ_ = 6, _ζ_ = 10<sup>6</sup> ) and 48B Standardized Zero-Readout Tracking <u>(</u> _N_ runs = 10). 

|**Generator (24B)**|**Rank**16 **(**_ℓ_=6**)**|_ρ_(**_δ_**) **(**_ℓ_=6**)**|**1%-Step Ret.**|**Drift Acc.**|**LUT**|
|---|---|---|---|---|---|
|**Quadratic** _∂M_|**9**_._**99**_±_**0**_._**30**|**0**_._**842**_±_**0**_._**043**|**89**_._**15**_±_**3**_._**06**%|87_._07_±_2_._46%|**0 B**|
|SHA-256 PRNG|12_._58_±_0_._31|0_._019_±_0_._069|50_._60_±_20_._18%|89_._88_±_3_._00%|0 B|
|Smooth Fourier|2_._26_±_0_._00|1_._000_±_0_._000|29_._25_±_0_._35%|53_._54_±_0_._20%|0 B|
|Lattice Noise|2_._25_±_0_._00|1_._000_±_0_._000|47_._35_±_17_._01%|66_._51_±_5_._41%|16 KB|



Table 4: Experiment 3: Spectral Conditioning and 10-Fold Stratified CV Accuracy Across Four Apertures ( _H_ = 256, Identical 24B Seed). 

|**Dataset (**_d_**)**|**Aperture**|**Acc. (%)**|**Eff. Rank**|**Rank Util.**|_|_Corr_|_|_p_ **vs. Grid**|
|---|---|---|---|---|---|---|
||Cartesian Grid|91_._17_±_5_._10|22.82|67.1%|0.324|—|
|Inhr(34)|3_×_3 Rule-of-Thirds|90_._87_±_4_._64|25.29|74.4%|0.422|1.0000|
|oospee|_ϕ_-Vogel Spiral|**91**_._**71**_±_**5**_._**94**|23.19|68.2%|0.353|0.9590|
||Harmonic Tripod|90_._02_±_5_._61|**27.55**|**81.0%**|**0.226**|0.3438|
||Cartesian Grid|**97**_._**38**_±_**1**_._**42**|36.15|56.5%|0.340|—|
|ODii64|3_×_3 Rule-of-Thirds|97_._16_±_0_._89|43.48|67.9%|0.421|0.6445|
|pt. gts ()|_ϕ_-Vogel Spiral|96_._33_±_1_._34|37.23|58.2%|0.351|0.0625|
||Harmonic Tripod|97_._22_±_1_._11|**45.37**|**70.9%**|**0.221**|0.6406|
||Cartesian Grid|96_._65_±_1_._56|12.98|81.1%|0.328|—|
|PDiit16|3_×_3 Rule-of-Thirds|**98**_._**20**_±_**0**_._**89**|13.46|84.1%|0.415|**0.0117**|
|engs ()|_ϕ_-Vogel Spiral|97_._15_±_0_._82|12.97|81.1%|0.354|0.5273|
||Harmonic Tripod|97_._90_±_0_._84|**14.42**|**90.1%**|**0.260**|**0.0234**|
||Cartesian Grid|86_._35_±_1_._90|24.28|67.5%|0.316|—|
|Sti36|3_×_3 Rule-of-Thirds|86_._65_±_1_._75|27.46|76.3%|0.416|0.6992|
|amage ()|_ϕ_-Vogel Spiral|85_._45_±_2_._33|24.34|67.6%|0.353|0.4766|
||Harmonic Tripod|**87**_._**25**_±_**1**_._**89**|**28.79**|**80.0%**|**0.226**|0.1797|



## **5.4 Experiment 3: Four Geometric Apertures and Spectral Conditioning** 

We evaluated all four sampling apertures at _H_ = 256 using the identical fixed 24-byte seed across four zero-scalerbyte real-world datasets (Figure 3 and Table 4), computing effective rank rankeff ( **W** ) = exp( _−_<sup>�</sup><sup>_r_</sup> _j_ =1<sup>_pj_ln</sup><sup>_pj_)[36],</sup> mean absolute off-diagonal column correlation, and paired Wilcoxon _p_ -values versus the Cartesian Grid baseline. 

Two consistent empirical patterns emerge: 

2. **Scale-Invariant Unnormalized Variance of** _∂M_ **:** While normalized variance Var( _ν_ ˜) decreases gently as Θ((log _ζ_ )<sup>_−_2</sup> ) due to dividing by _M_ max( _ζ_ ) (1 _._ 82 _×_ 10<sup>_−_3</sup> at _ℓ_ = 6, _>_ 2 _._ 5 _×_ 10<sup>8</sup> _×_ above lattice noise and _>_ 1 _._ 3 _×_ 10<sup>9</sup> _×_ above Fourier), the unnormalized escape-time variance _M_ max( _ζ_ )<sup>2</sup> Var( _ν_ ˜) remains constant within [173 _._ 6 _,_ 194 _._ 1] across six full decades ( _ℓ ∈{_ 2 _, . . . ,_ 8 _}_ ), sustaining post-standardization effective rank 9 _._ 99–10 _._ 01. 

3. **PRNG Avalanche vs. Smooth Perturbation Retention:** SHA-256 PRNG maintains high rank (12 _._ 58) but exhibits zero local continuity ( _ρ_ = 0 _._ 019 _±_ 0 _._ 069). Perturbing a discovered 48B anchor by a 1% coordinate step causes PRNG accuracy to collapse instantaneously to 50 _._ 60% _±_ 20 _._ 18% **(chance)** , whereas FNS retains 89 _._ 15% _±_ 3 _._ 06% **(** +38 _._ 55 **pp stability advantage)** . Conversely, we report transparently that on this tiny 33-parameter 2D problem, 120 blind random draws per drift step still allow PRNG random shooting to reach 89 _._ 88% _±_ 3 _._ 00% versus FNS’s 87 _._ 07% _±_ 2 _._ 46%. Thus _∂M_ ’s unique advantage is joint multi-scale rank _and_ local manifold continuity with zero lookup tables. 

- **Harmonic Tripod Maximizes Spectral Conditioning Across All Four Datasets:** Interleaving three concentric zoom tiers achieves the highest effective rank utilization (81 _._ 0% Ionosphere, 70 _._ 9% Optical Digits, 90 _._ 1% PenDigits, 80 _._ 0% Satimage—up to +25 _._ 5% relative rank gain over Cartesian Grid on Optical Digits) and the lowest mean absolute column correlation (0 _._ 221–0 _._ 260 vs. 0 _._ 316–0 _._ 340 for Cartesian Grid and 0 _._ 351–0 _._ 354 for single-scale _ϕ_ -Vogel Spiral, whose slightly higher correlation reflects Fibonacci-lag parastichy alignment). 

- **Statistically Significant Accuracy Gains on Multi-Class Trajectories:** On UCI PenDigits ( _d_ = 16 _, C_ = 10), both coprime 3 _×_ 3 Rule-of-Thirds (98 _._ 20% _±_ 0 _._ 89% **,** _p_ = 0 _._ 0117) and Harmonic Tripod (97 _._ 90% _±_ 0 _._ 84% **,** _p_ = 0 _._ 0234) significantly outperform Cartesian Grid (96 _._ 65% _±_ 1 _._ 56%). On Statlog Satimage ( _C_ = 6), Harmonic Tripod achieves the top accuracy (87 _._ 25% _±_ 1 _._ 89%, _p_ = 0 _._ 1797), while all four apertures are statistically comparable on Ionosphere and Optical Digits ( _p ≥_ 0 _._ 0625). 

7 



<!-- Start of picture text -->
(a) Post-Standardization Rank vs. Zoom (b) Coordinate-Space Search Continuity (c) 48B Online Drift Tracking (Standardized)<br>100<br>16<br>1.0<br>14 90<br>0.8<br>12<br>80<br>10 0.6<br>8 0.4 70<br>PRNG Avalanche<br>( ρ  ≈0 , Discontinuous)<br>6<br>C 1  Taylor-Ramp Bound 0.2 60<br>( rankeff ≤2 )<br>4<br>0.0 50<br>2<br>0 1 2 3 4 5 6 7 8 0 1 2 3 4 5 6 7 8 0 15 30 45 60<br>Log-Magnification  ℓ = log10 ( ζ ) Log-Magnification  ℓ = log10 ( ζ ) Manifold Rotation Drift Angle  θ  (deg)<br>Complex Quadratic ∂   (FNS) SHA-256 PRNG (24B Key) Smooth 2D Fourier Basis Fixed-Lattice Value Noise<br>Held-Out Test Accuracy (%)<br> δ Local Step Correlation (Θ, Θ +) ρ<br>Standardized 16 × 16 Effective Rank<br><!-- End of picture text -->

Figure 2: Experiment 2 Generator Ablation (24-byte seed budget, identical z-score standardization). (a) Poststandardization 16 _×_ 16 effective rank across _ℓ ∈_ [0 _,_ 8]: smooth Fourier and fixed-lattice noise collapse onto the _C_<sup>1</sup> Taylor-ramp bound (rankeff _≈_ 2 _._ 25), while _∂M_ holds steady at _≈_ 10 _._ 0. (b) Local step correlation _ρ_ (Θ _,_ Θ + **_δ_** ): SHA-256 PRNG exhibits avalanche discontinuity ( _ρ ≈_ 0), whereas _∂M_ preserves smooth navigability ( _ρ ∈_ [0 _._ 81 _,_ 0 _._ 97]). (c) 48B zero-readout online drift tracking across rotated Two-Moons manifolds ( _N_ runs = 10, Mean _±_ SD). 

## **5.5 Experiment 4: Zero-Scaler RealWorld Benchmarks and Fair Baselines** 

Locking the uniform Harmonic Tripod aperture ( _H_ = 256, 24 B hidden seed) without per-dataset selection, we evaluated four genuinely non-linear, zero-scaler-byte real-world benchmarks: UCI Ionosphere Radar ( _N_ = 351 _, d_ = 34 _, C_ = 2, native [ _−_ 1 _,_ 1]), UCI Optical Digits ( _N_ = 1797 _, d_ = 64 _, C_ = 10, fixed _X/_ 8 _−_ 1), UCI PenDigits ( _N_ = 2000 stratified from 10 _,_ 992, _d_ = 16 _, C_ = 10, fixed _X/_ 50 _−_ 1), and Statlog Landsat Satimage ( _N_ = 2000 stratified from 6 _,_ 430, _d_ = 36 _, C_ = 6, pre-normalized multispectral bands). We compare against 0-hidden Linear-INT8, 8-byte Seeded-PRNG RFF (INT8), 8-byte Seeded-PRNG ELM (INT8), Explicit RFF (FP32), fixed 2D SplitMix64 + sign-hash Untrained Hashed-ELM (256 B hidden), and converged FP32/INT8/INT4 MLPs (Table 5 and unified 10-fold Pareto curves in Figure 4). 

Three clear empirical findings emerge from Table 5 and Figure 4: 

1. **Substantial Non-Linear Gains Over LinearINT8:** Across every benchmark, FNS-Tripod (INT8) statistically significantly outperforms 0-hidden LinearINT8: +3 _._ 98 pp on Ionosphere (90 _._ 30% vs. 86 _._ 32%, _p_ = 0 _._ 0254), +3 _._ 62 pp on Optical Digits (97 _._ 22% vs. 93 _._ 60%, _p_ = 0 _._ 0020), +10 _._ 10 pp on PenDigits (97 _._ 90% vs. 87 _._ 80%, _p_ = 0 _._ 0020), and +10 _._ 75 pp on Satimage (87 _._ 00% vs. 76 _._ 25%, _p_ = 0 _._ 0020—surviving Holm–Bonferroni correction on all three multi-class tasks). 

2. **Near-MLP Accuracy at** 10 _._ 7 _×_ **–** 129 _×_ **Total Compression:** FNS-Tripod (INT8) stays within 0 _._ 70–2 _._ 00 pp of converged Dense FP32 MLP while reducing hidden Flash by 725 _×_ –2 _,_ 773 _×_ (24 B vs. 17 _._ 4–66 _._ 6 KB) and total Flash by 10 _._ 7 _×_ (PenDigits, _p_ = 0 _._ 1094, sta- 

tistically indistinguishable), 28 _._ 1 _×_ (Satimage), 29 _._ 6 _×_ (Optical Digits), and 129 _×_ (Ionosphere, _p_ = 0 _._ 2031, indistinguishable). Compared against INT4 MLPs, FNSTripod (INT8) remains 1 _._ 34 _×_ –16 _._ 2 _×_ smaller while incurring virtually zero INT8 readout degradation (0 _._ 00 pp on Optical Digits and PenDigits; +0 _._ 28 pp on Ionosphere). 

3. **Candid Comparison Against Seeded-PRNG RFF/ELM and 2D Hashed-ELM:** Including fair procedural baselines reveals an important systems nuance. On Ionosphere (90 _._ 30% vs. 88 _._ 87%, _p_ = 0 _._ 5312) and Satimage (87 _._ 00% vs. 86 _._ 95%, _p_ = 0 _._ 9844), FNS-Tripod (INT8) edges or matches Seeded-PRNG RFF, whereas on Optical Digits ( _−_ 1 _._ 05 pp, _p_ = 0 _._ 0078) and PenDigits ( _−_ 0 _._ 90 pp, _p_ = 0 _._ 0078), 8-byte Seeded-PRNG RFF slightly outperforms fixed-seed FNS in 16 B less Flash, and properly implemented 2D SplitMix64 Hashed-ELM performs competitively (88 _._ 89%–98 _._ 55%) at 10 _._ 7 _×_ larger hidden storage (256 B). Consequently, in fixed-seed Mode II, counterbased PRNG reservoirs remain a strong lightweight alternative; FNS’s differentiating strength lies in PRNGfree analytic determinism (immune to cross-compiler PRNG state drift) and continuous coordinate-space navigability in Mode I (Experiment 2). 

## **5.6 Experiment 5: Equal-Budget MultiPatch Optimization Scaling** 

Evaluating a 6-patch (18D, 144 B total, 0 B readout) network (2 _→_ 40 _→_ 1) on stratified Two-Moons under a strict equal budget of 32 candidate evaluations per generation (60 gens, _N_ runs = 10; Figure 5(c)): 

- **Elitist Coordinate Walk** achieves 86 _._ 00% _±_ 2 _._ 22% test accuracy (BCE 0 _._ 2691, 1 _,_ 751 ms), significantly 

8 



<!-- Start of picture text -->
(A) Cartesian Grid (B) 3×3 Rule-of-Thirds ( ℤ /9 ℤ ) (C)  ϕ -Vogel Spiral (D) Multi-Scale Harmonic Tripod<br>(E) Weight Matrix Spectral Rank Utilization ( H  = 256 ) (F) Out-of-Sample Accuracy by Geometric Aperture<br>100 100<br>80 95<br>60 90<br>40 85<br>20 80<br>0 75<br>Ionosphere Optical Digits PenDigits Satimage Ionosphere Optical Digits PenDigits Satimage<br>Cartesian Grid 3×3 Rule-of-Thirds ϕ -Vogel Spiral Harmonic Tripod<br>10-Fold Stratified CV Accuracy (%)<br>Effective Spectral Rank Utilization (%)<br><!-- End of picture text -->

Figure 3: Experiment 3 Geometric Apertures Ablation ( _H_ = 256, identical 24 B seed). Top (A–D): Query stencils overlaid on the Seahorse Valley escape-time field ( _R_ = 256). Bottom: (E) Effective spectral rank utilization and (F) 10-fold stratified CV test accuracy across four zero-scaler-byte real-world benchmarks. 

outperforming Antithetic Full-Rank ES (75 _._ 00% _±_ 10 _._ 26%, BCE 0 _._ 4455, _p_ = 0 _._ 0039). 

- **EGGROLL-Style Rank-1 ES** (75 _._ 10% _±_ 11 _._ 01%, BCE 0 _._ 4622, 1 _,_ 488 ms) is statistically tied with Antithetic Full-Rank ES ( _p_ = 0 _._ 5156), confirming that symmetrical _±_ **_ϵ_** averaging suffers variance near steep _∂M_ boundary transitions even with large-bailout smoothing. 

- **Hybrid Elitist + Rank-1 ES** bridges this gap cleanly, lifting test accuracy to 80 _._ 90% _±_ 11 _._ 13% and reducing BCE loss by 29% (0 _._ 4622 _→_ 0 _._ 3278) at identical wall-clock speed (1 _,_ 502 ms, _p_ = 0 _._ 0801 vs. FullRank ES, _p_ = 0 _._ 1094 vs. Elitist Walk). 

FP32 MLP (10 _._ 78–23 _._ 29 _µ_ s), confirming equal _O_ ( _dH_ ) runtime FLOPs once materialized in volatile memory (amortizing to 5 _._ 58–8 _._ 41 _µ_ s/sample in batch mode). As shown in Figure 6(b), the one-time boot synthesis amortizes below a 50 _µ_ s host-CPU envelope within _N_ cycles _≈_ 280–750 inferences; direct bare-metal ARM Cortex-M cycle and energy benchmarking remains important future work. 

# **6 Related Verification and Deployment Context** 

## **5.7 Warmed-Up Boot Synthesis and Apples-to-Apples SRAM Profiling** 

Figure 6 reports warmed-up (10 warm-up + 50 timed runs) host-CPU profiling at _H_ = 256. Boot synthesis scales cleanly and monotonically with parameter count _M_ = ( _d_ + 1) _H_ : 8 _._ 05 _±_ 1 _._ 88 ms on PenDigits ( _d_ = 16), 12 _._ 11 _±_ 0 _._ 56 ms on Ionosphere ( _d_ = 34), 15 _._ 64 _±_ 4 _._ 00 ms on Satimage ( _d_ = 36), and 23 _._ 29 _±_ 3 _._ 74 ms on Optical Digits ( _d_ = 64). Using the _exact same_ pure-NumPy single-sample ( _b_ = 1) forward-pass timer, SRAM inference latency is virtually identical between FNS (13 _._ 61–20 _._ 96 _µ_ s) and Dense 

While this paper focuses strictly on the mathematical foundations, ablations, and ML benchmarks of FNS, specialized companion studies have investigated downstream deployment constraints of the core quadratic kernel: machinechecked Lean 4 proofs of finite-iteration escape-radius invariance ( _|zn| >_ 2 _⇒|zn_ + _k| →∞_ , verified with `0 sorry` and standard axioms only) alongside 40-core bare-metal NUMA scaling [43]; sub-millisecond System-1 natural language triage gating ahead of System-2 language models [44]; and bit-exact fixed-point EVM intra-block circuit breakers [45]. Together, these studies motivate FNS’s emphasis on lookup-free, PRNG-free deterministic weight synthesis. 

9 

Table 5: Experiment 4: Strict 10-Fold Stratified CV Across Four Zero-Scaler-Byte Non-Linear Benchmarks ( _H_ = 256). Exact Hidden / Readout / Total persistent Flash bytes are shown (0 B scaler overhead). _p_ MLP, _p_ Lin, and _p_ RFF denote uncorrected two-sided paired Wilcoxon signed-rank _p_ -values against Dense FP32 MLP, Linear-INT8, and Seeded-PRNG RFF <u>(INT8).</u> 

|**Dataset**|**Model**|**Acc. (Mean** _±_ **SD)**|**Macro-F1**|**Hidden (B)**|**Readout (B)**|**Total (B)**|_p_MLP|_p_Lin|_p_RFF|
|---|---|---|---|---|---|---|---|---|---|
||**FNS-Tripod (INT8)**<br>|90_._30_±_5_._09%<br>|88.65%<br>|**24**|261|**285** (129_×_)|0.2031|**0.0254**|0.5312|
||FNS-Tripod (FP32)|90_._02_±_5_._61%|88.22%|**24**|1,028|1,052|0.2031|0.0430|0.7422|
||Linear-INT8 (0-Hid)|86_._32_±_4_._84%|83.62%|0|39|39|0.0039|—|0.1875|
|**UCI Ionosphere**|Seeded-RFF (INT8)|88_._87_±_4_._38%|86.83%|8|261|269|0.0391|0.1875|—|
|(_N_ = 351_, d_= 34_, C_ = 2)<br>|Seeded-ELM (INT8)<br>|90_._32_±_3_._34%<br>|88.79%<br>|8|261|269|0.0938|0.0703|0.3438|
|Native [_−_1_,_1] (0 B)|Hashed-ELM (256B, 2D)|88_._89_±_3_._91%|86.89%|256|1,028|1,284|0.0625|0.1797|0.9922|
||Dense MLP (FP32)<br>|92_._30_±_3_._83%<br>|91.24%<br>|35,840|1,028|36,868|—|0.0039|0.0391|
||Quantized MLP (INT8)|92_._30_±_3_._83%|91.24%|8,968|265|9,233|1.0000|0.0039|0.0391|
||Quantized MLP (INT4)|92_._58_±_4_._10%|91.56%|4,488|137|4,625|1.0000|0.0039|0.0234|
||**FNS-Tripod (INT8)**|97_._22_±_1_._11%|97.20%|**24**|2,574|**2,598** (29_._6_×_)|0.0039|**0.0020**|0.0078|
||FNS-Tripod (FP32)|97_._22_±_1_._11%|97.20%|**24**|10,280|10,304|0.0039|0.0020|0.0078|
||Linear-INT8 (0-Hid)|93_._60_±_1_._33%|93.53%|0|654|654|0.0020|—|0.0020|
|**UCI Optical Digits**|Seeded-RFF (INT8)|98_._27_±_1_._00%|98.26%|8|2,574|2,582|1.0000|0.0020|—|
|(_N_ = 1797_, d_= 64_, C_ = 10)|Seeded-ELM (INT8)|98_._22_±_0_._97%|98.21%|8|2,574|2,582|0.7773|0.0020|0.5938|
|Fixed _X/_8_−_1 (0 B)|Hashed-ELM (256B, 2D)|97_._44_±_0_._95%|97.44%|256|10,280|10,536|0.0078|0.0020|0.0117|
||Dense MLP (FP32)|98_._39_±_0_._81%|98.38%|66,560|10,280|76,840|—|0.0020|1.0000|
||Quantized MLP (INT8)|98_._33_±_0_._87%|98.32%|16,648|2,578|19,226|1.0000|0.0020|0.8750|
||Quantized MLP (INT4)|97_._94_±_0_._53%|97.93%|8,328|1,293|9,621|0.0391|0.0020|0.2969|
||**FNS-Tripod (INT8)**|97_._90_±_0_._97%|97.89%|**24**|2,574|**2,598** (10_._7_×_)|0.1094|**0.0020**|0.0078|
||FNS-Tripod (FP32)|97_._90_±_0_._84%|97.90%|**24**|10,280|10,304|0.0469|0.0020|0.0039|
||Linear-INT8 (0-Hid)|87_._80_±_2_._46%|87.53%|0|174|174|0.0020|—|0.0020|
|**UCI PenDigits**|Seeded-RFF (INT8)|98_._80_±_0_._95%|98.80%|8|2,574|2,582|0.5938|0.0020|—|
|(_N_ = 2000_, d_= 16_, C_ = 10)|Seeded-ELM (INT8)|98_._50_±_0_._75%|98.50%|8|2,574|2,582|0.6406|0.0020|0.1562|
|Fixed _X/_50_−_1 (0 B)|Hashed-ELM (256B, 2D)|98_._55_±_0_._93%|98.54%|256|10,280|10,536|1.0000|0.0020|0.4062|
||Dense MLP (FP32)|98_._60_±_0_._74%|98.58%|17,408|10,280|27,688|—|0.0020|0.5938|
||Quantized MLP (INT8)<br>|98_._60_±_0_._74%<br>|98.58%<br>|4,360|2,578|6,938|1.0000|0.0020|0.5938|
||Quantized MLP (INT4)|98_._40_±_0_._57%|98.38%|2,184|1,293|3,477|0.2188|0.0020|0.1875|
||**FNS-Tripod (INT8)**|87_._00_±_1_._94%|83.21%|**24**|1,546|**1,570** (28_._1_×_)|0.0215|**0.0020**|0.9844|
||FNS-Tripod (FP32)|87_._25_±_1_._89%|83.46%|**24**|6,168|6,192|0.0586|0.0020|0.8691|
||Linear-INT8 (0-Hid)|76_._25_±_2_._04%|60.54%|0|226|226|0.0020|—|0.0020|
|**Statlog Satimage**|Seeded-RFF (INT8)|86_._95_±_1_._91%|83.11%|8|1,546|1,554|0.0391|0.0020|—|
|(_N_ = 2000_, d_= 36_, C_ = 6)|Seeded-ELM (INT8)|88_._05_±_1_._76%|84.99%|8|1,546|1,554|0.3184|0.0020|0.0762|
|Pre-norm. bands (0 B)|Hashed-ELM (256B, 2D)|87_._90_±_2_._33%|84.59%|256|6,168|6,424|0.1699|0.0020|0.5547|
||Dense MLP (FP32)|88_._80_±_2_._21%|86.56%|37,888|6,168|44,056|—|0.0020|0.0391|
||Quantized MLP (INT8)|88_._75_±_2_._36%|86.51%|9,480|1,550|11,030|1.0000|0.0020|0.0430|
||Quantized MLP (INT4)|87_._35_±_3_._22%|84.89%|4,744|779|5,523|0.1406|0.0020|0.7656|



# **7 Limitations, Epistemic Scope, and Future Directions** 

Explicitly bounding where FNS is _not_ optimal guides disciplined adoption: 

1. **Information-Theoretic Ceiling:** By Proposition 1, each 24-byte seed conveys at most 192 bits of conditional information. FNS is suited to compact System-1 classifiers, edge controllers, and deterministic guardrails rather than replacing high-entropy frontier transformers. 

2. **Readout and Feature-Scaler Storage:** Mode II shifts Flash scaling from _O_ ( _dH_ + _HC_ ) to _O_ (1 + _HC_ ), which dominates total Flash when _C_ is large (2 _,_ 574 B readout vs. 24 B hidden on 10-class digits at _H_ = 256). Furthermore, datasets lacking fixed input bounds require storing per-feature scaling statistics (8 _d_ B FP32) that dense MLPs can fold into **W** 1, whereas FNS must persist them unless raw or constant-scaled inputs are used. 

3. **Mode II Parity with Seeded-PRNG Reservoirs:** When hidden seeds are unoptimized, 8-byte counter- 

based PRNG RFF/ELM reservoirs achieve slightly higher accuracy on Optical Digits and PenDigits in 16 B less Flash. Future Mode II work should investigate inner-fold coordinate optimization of Θ<sup>_∗_</sup> along _∂M_ to test whether boundary continuity unlocks dataadaptive reservoir gains unattainable by discontinuous PRNG seeds. 

4. **Curvature-Sensitive Readout Quantization & On-Target MCU Profiling:** Two-Spirals INT8 degradation (91 _._ 0% _→_ 58 _._ 5%) shows that tightly wound boundaries require FP32 or mixed-precision readouts, and host-CPU Python timings must be complemented by native C/Q16.16 fixed-point benchmarking on physical ARM Cortex-M and RISC-V microcontrollers. 

**Broader Research Outlook.** Looking beyond the compact classification benchmarks evaluated in this paper, the lookup-free boundary paradigm naturally invites four longer-horizon research directions deferred to dedicated future studies: (i) scaling pure-integer, backpropagationfree low-rank evolution strategies [17] to larger multilayer procedural architectures; (ii) low-bandwidth policy synchronization in decentralized multi-agent collec- 

10 



<!-- Start of picture text -->
UCI Ionosphere ( N  = 351, d  = 34, C  = 2 ) UCI Optical Digits ( N  = 1797, d  = 64, C  = 10 )<br>100.0 100<br>97.5<br>95<br>95.0<br>92.5<br>90<br>90.0<br>87.5 FNS ( H =256): 285 B 85 FNS ( H =256): 2598 B<br>(129× vs MLP, +4.0 pp vs Lin) (30× vs MLP, +3.6 pp vs Lin)<br>85.0<br>80<br>82.5<br>10 2 10 3 10 4 10 3 10 4 10 5<br>Total Persistent Flash Storage (Bytes, Log Scale, 0 Scaler B) Total Persistent Flash Storage (Bytes, Log Scale, 0 Scaler B)<br>UCI PenDigits ( N  = 2000, d  = 16, C  = 10 ) Statlog Satimage ( N  = 2000, d  = 36, C  = 6 )<br>100<br>100<br>98<br>95<br>96<br>94 90<br>92<br>85<br>90<br>88 FNS ( H =256): 2598 B 80 FNS ( H =256): 1570 B<br>(11× vs MLP, +10.1 pp vs Lin) (28× vs MLP, +10.7 pp vs Lin)<br>86<br>75<br>84<br>10 3 10 4 10 3 10 4<br>Total Persistent Flash Storage (Bytes, Log Scale, 0 Scaler B) Total Persistent Flash Storage (Bytes, Log Scale, 0 Scaler B)<br>FNS-Tripod + INT8 (24B Hidden) Quantized INT4 MLP Linear-INT8 (0 Hidden)<br>Seeded-PRNG RFF + INT8 (8B Hidden) Dense FP32 MLP (ReLU) Hashed-ELM (256B,  H  = 256)<br>10-Fold Stratified CV Accuracy (%) 10-Fold Stratified CV Accuracy (%)<br>10-Fold Stratified CV Accuracy (%) 10-Fold Stratified CV Accuracy (%)<br><!-- End of picture text -->

Figure 4: Experiment 4 Unified 10-Fold Stratified CV Memory–Accuracy Pareto Frontiers ( _H ∈{_ 32 _,_ 64 _,_ 128 _,_ 256 _}_ , 0 B scaler overhead) across four non-linear real-world benchmarks. FNS-Tripod + INT8 substantially outperforms Linear-INT8 (+3 _._ 6 to +10 _._ 8 pp) and achieves 10 _._ 7 _×_ –129 _×_ total Flash reduction (725 _×_ –2 _,_ 773 _×_ hidden reduction) relative to converged Dense FP32 MLPs. 

tives and embedded scientific instrumentation where compact 24-byte state descriptors can be transmitted over severely constrained channels; (iii) passive analog optical or photonic wave-interference evaluators capable of computing boundary-integral weights without iterative digital loops; and (iv) mitigating synthetic model collapse via non-degrading analytical parameter priors in two-tier edgereflex-to-executive architectures. 

# **8 Conclusion** 

We formulated and systematically evaluated **Fractal Neural Synthesis (FNS)** , a constant-storage procedural hidden-layer derivation architecture based on largebailout ( _R_ = 256) complex quadratic boundary dynamics and four geometric sampling apertures. Through controlled multi-scale ablations and unified 10-fold stratified cross-validation across boolean logic, 2D manifolds, and four zero-scaler-byte non-linear real-world benchmarks ( _d_ = 16–64, _C_ = 2–10), we established three conclusions: (1) among 24-byte lookup-free generators, _∂M_ uniquely combines scale-free post-standardization matrix rank ( _≈_ 10 _._ 0 across _ζ ∈_ [10<sup>0</sup> _,_ 10<sup>8</sup> ], vs. _≈_ 2 _._ 25 for _C_<sup>1</sup> 

Taylor-flattened Fourier/lattice bases) with smooth local continuity ( _ρ ∈_ [0 _._ 81 _,_ 0 _._ 97], retaining 89 _._ 15% accuracy under 1% micro-steps vs. 50 _._ 60% for SHA-256 PRNG); (2) coprime 3 _×_ 3 Rule-of-Thirds and multi-scale Harmonic Tripod apertures significantly improve spectral conditioning and multi-class generalization at zero storage cost; and (3) pairing a 24-byte procedural hidden layer with an INT8 linear head outperforms 0-hidden Linear-INT8 by +3 _._ 6 to +10 _._ 8 percentage points while delivering 10 _._ 7 _×_ –129 _×_ total Flash reduction (725 _×_ –2 _,_ 773 _×_ hidden reduction) relative to converged Float32 MLPs at matching runtime SRAM latency. 

# **Acknowledgments** 

Computational infrastructure and server resources supporting the broader verification suite were provided by ITouch Systems (Cukurova University Technopark, Adana, Türkiye). The authors gratefully acknowledge Bekirhan Dağlı, partner at ITouch Systems, for infrastructure support and resource allocation. 

11 



<!-- Start of picture text -->
(a) Two-Moons Held-Out (99.00% ± 1.25%) (b) Two-Spirals Held-Out (91.00% ± 6.58%) (c) Equal-Budget 0-Readout Scaling<br>24B Hidden + 69B INT8 Head 24B Hidden + 260B FP32 Head (6 Patches = 144B, 32 Evals/Gen,  N runs = 10 )<br>2 2 90<br>1 1 80<br>70<br>0 0<br>60<br>−1 −1<br>Hybrid Elitist + Rank-1 ES<br>50 Elitist Coordinate Walk<br>−2 Class 0 (Test) −2 Arm 0 (Test) EGGROLL-Style Rank-1 ES<br>Class 1 (Test) Arm 1 (Test) Antithetic Full-Rank ES<br>−2 −1 0 1 2 −2 −1 0 1 2 10 20 30 40 50 60<br>x 1 (Standardized) x 1 (Standardized) Optimization Generation<br> (Standardized) x 2  (Standardized) x 2<br>Held-Out Test Accuracy (%)<br><!-- End of picture text -->

Figure 5: Experiments 1 & 5. (a) Held-out Two-Moons contour (24 B hidden + 69 B INT8 head, 99 _._ 00% _±_ 1 _._ 25% 10-fold CV). (b) Held-out Two-Spirals contour (24 B hidden + 260 B FP32 head, 91 _._ 00% _±_ 6 _._ 58%). (c) Strict equal-budget (32 evals/gen) multi-patch zero-readout scaling (6 patches = 144 B, _N_ runs = 10): Hybrid Elitist + Rank-1 ES recovers +5 _._ 80 pp over pure Rank-1 ES while Elitist Walk yields the tightest variance. 



<!-- Start of picture text -->
(a)  O (1)  vs.  O ( dH )  Persistent Hidden Storage ( H  = 256 ) (b) Warmed-Up Boot Amortization (Host CPU,  b  = 1 )<br>10 6 Dense FP32 MLP Hidden ( O ( dH )) Ionosphere (boot 12.1 ms,  b  = 1: 13.6  μ s)<br>INT4 Quantized MLP Hidden Optical Digits (boot 23.3 ms,  b  = 1: 19.0  μ s)<br>FNS Coordinate Seed ( O (1) = 24 B) 10 4 PenDigits (boot 8.0 ms,  b = 1: 21.0  μ s)<br>Satimage (boot 15.6 ms,  b  = 1: 16.9  μ s)<br>10 5 65.0 KB<br>35.0 KB 37.0 KB<br>17.0 KB<br>10 4 10 3<br>10 3<br>10 2<br>50 μs Host-CPU Envelope<br>10 2<br>24 B 24 B 24 B 24 B<br>(1493×) (2773×) (725×) (1579×)<br>10 1 10 1<br>Ionosphere Optical Digits PenDigits Satimage 10 0 10 1 10 2 10 3 10 4 10 5<br>( d  = 34) ( d  = 64) ( d  = 16) ( d  = 36) Consecutive SRAM Inferences per Boot ( N cycles)<br>Hidden-Layer Persistent Flash (Bytes, Log) Amortized Latency per Inference (s, Log) μ<br><!-- End of picture text -->

Figure 6: Systems profiling from Experiment 4 ( _H_ = 256, Intel64 host). (a) Persistent hidden-layer Flash (24 B constant FNS seed vs. _O_ ( _dH_ ) FP32/INT4 MLPs, 725 _×_ –2 _,_ 773 _×_ reduction). (b) Warmed-up boot-time amortization ( _τ_ boot _/N_ cycles + _τ_ SRAM _,b_ =1) using apples-to-apples single-sample SRAM inference. 

# **Funding** 

This research did not receive any specific grant from funding agencies in the public, commercial, or not-for-profit sectors; computational infrastructure was made available free of charge by ITouch Systems solely for non-commercial open scientific research. 

additional competing financial interests. All benchmark scripts, deterministic seeds, and datasets reported herein are openly released for independent academic verification. 

# **Data and Code Availability** 

# **Declaration of Competing Interests and IP Disclosure** 

Volkan Dağlı is a co-founder and researcher affiliated with ITouch Systems and an inventor on pending patent applications filed with the Turkish Patent and Trademark Office (TÜRKPATENT applications TR 2026/016285, TR 2026/016633, and TR 2026/020266) covering procedural boundary weight synthesis and deterministic edge execution architectures. The remaining authors declare no 

All benchmark scripts, deterministic random seeds, raw JSON/CSV telemetry, and vector figure generators are openly archived via CERN Zenodo ( `https://doi.org/ 10.5281/zenodo.22774934` ) and SSRN Abstract 7659198 ( `https://papers.ssrn.com/abstract=7659198` ). All real-world datasets (UCI Ionosphere, Optical Digits, PenDigits, and Statlog Satimage) are standard public benchmarks retrieved reproducibly via `scikit-learn` and OpenML. 

12 

# **References** 

- [1] A. Vaswani, N. Shazeer, N. Parmar, J. Uszkoreit, L. Jones, A. N. Gomez, Ł. Kaiser, and I. Polosukhin, “Attention is all you need,” in _Advances in Neural Information Processing Systems_ , vol. 30, 2017, pp. 5998–6008. 

- [2] J. Lin, W.-M. Chen, Y. Lin, J. Cohn, C. Gan, and S. Han, “MCUNet: Tiny deep learning on IoT devices,” in _Advances in Neural Information Processing Systems_ , vol. 33, 2020, pp. 11 711–11 722. 

- [3] _STM32L476xx Ultra-Low-Power ARM Cortex-M4 Microcontroller Datasheet_ , STMicroelectronics, 2021, DocID025976 Rev 8. 

- [4] S. Ma, H. Wang, L. Ma, L. Wang, W. Wang, S. Huang, L. Dong, R. Wang, J. Xue, and F. Wei, “The era of 1-bit LLMs: All large language models are in 1.58 bits,” arXiv:2402.17764, 2024. 

- [5] J. Frankle and M. Carbin, “The lottery ticket hypothesis: Finding sparse, trainable neural networks,” in _International Conference on Learning Representations (ICLR)_ , 2019. 

- [6] Q. V. Le, T. Sarlós, and A. J. Smola, “Fastfood: Approximating kernel expansions in loglinear time,” in _Proceedings of the 30th International Conference on Machine Learning (ICML)_ , vol. 28, 2013, pp. 244–252. 

- [7] W. Chen, J. T. Wilson, S. Tyree, K. Q. Weinberger, and Y. Chen, “Compressing neural networks with the hashing trick,” in _Proceedings of the 32nd International Conference on Machine Learning (ICML)_ , vol. 37, 2015, pp. 2285–2294. 

- [8] B. B. Mandelbrot, “Fractal aspects of the iteration of _z �→ λz_ (1 _− z_ ) for complex _λ_ and _z_ ,” _Annals of the New York Academy of Sciences_ , vol. 357, no. 1, pp. 249–259, 1980. 

- [9] ——, _The Fractal Geometry of Nature_ . New York: W. H. Freeman and Company, 1982. 

- [10] A. Douady and J. H. Hubbard, _Étude dynamique des polynômes complexes, Parties I et II_ , ser. Publications Mathématiques d’Orsay. Orsay: Université de ParisSud, 1984, vol. 84-02 / 85-04. 

- [11] H.-O. Peitgen and P. H. Richter, _The Beauty of Fractals: Images of Complex Dynamical Systems_ . Berlin, Heidelberg: Springer-Verlag, 1986. 

- [12] M. Shishikura, “The Hausdorff dimension of the boundary of the Mandelbrot set and Julia sets,” _Annals of Mathematics_ , vol. 147, no. 2, pp. 225–267, 1998. 

- [13] C. E. Shannon, “A mathematical theory of communication,” _Bell System Technical Journal_ , vol. 27, no. 3, pp. 379–423, 1948. 

- [14] M. Li and P. M. B. Vitányi, _An Introduction to Kolmogorov Complexity and Its Applications_ , 4th ed. Cham: Springer, 2019. 

- [15] V. Dağlı, Z. Dağlı, and D. Dağlı, “Fractal neural synthesis: Source code, empirical benchmarks, and verification suite,” Zenodo, 2026, also archived at SSRN Abstract 7659198. [Online]. Available: https://doi.org/10.5281/zenodo.22774934 

- [16] H. Vogel, “A better way to construct the sunflower head,” _Mathematical Biosciences_ , vol. 44, no. 3–4, pp. 179–189, 1979. 

- [17] B. Sarkar, M. Fellows, J. A. Duque, A. Letcher, A. L. Villares, A. Sims, C. Wibault, D. Samsonov, D. Cope, J. Liesen, K. Li, L. Seier, T. Wolf, U. Berdica, V. Mohl, A. D. Goldie, A. Courville, K. Sevegnani, S. Whiteson, and J. N. Foerster, “Evolution strategies at the hyperscale,” arXiv:2511.16652, 2025. 

- [18] K. O. Stanley, D. B. D’Ambrosio, and J. Gauci, “A hypercube-based encoding for evolving large-scale neural networks,” _Artificial Life_ , vol. 15, no. 2, pp. 185– 212, 2009. 

- [19] D. Ha, A. Dai, and Q. V. Le, “HyperNetworks,” in _International Conference on Learning Representations (ICLR)_ , 2017. 

- [20] G. Larsson, M. Maire, and G. Shakhnarovich, “FractalNet: Ultra-deep neural networks without residuals,” in _International Conference on Learning Representations (ICLR)_ , 2017. 

- [21] G.-B. Huang, Q.-Y. Zhu, and C.-K. Siew, “Extreme learning machine: Theory and applications,” _Neurocomputing_ , vol. 70, no. 1–3, pp. 489–501, 2006. 

- [22] G.-B. Huang, L. Chen, and C.-K. Siew, “Universal approximation using incremental constructive feedforward networks with random hidden nodes,” _IEEE Transactions on Neural Networks_ , vol. 17, no. 4, pp. 879–892, 2006. 

- [23] A. Rahimi and B. Recht, “Random features for largescale kernel machines,” in _Advances in Neural Information Processing Systems_ , vol. 20, 2007, pp. 1177–1184. 

- [24] D. J. Sutherland and J. Schneider, “On the error of random Fourier features,” in _Proceedings of the 31st Conference on Uncertainty in Artificial Intelligence (UAI)_ , 2015, pp. 862–871. 

- [25] V. Sitzmann, J. N. P. Martel, A. W. Bergman, D. B. Lindell, and G. Wetzstein, “Implicit neural representations with periodic activation functions,” in _Advances in Neural Information Processing Systems_ , vol. 33, 2020, pp. 7462–7473. 

13 

- [26] C. Li, H. Farkhoor, R. Liu, and J. Yosinski, “Measuring the intrinsic dimension of objective landscapes,” in _International Conference on Learning Representations (ICLR)_ , 2018. 

- [27] T. Salimans, J. Ho, X. Chen, S. Sidor, and I. Sutskever, “Evolution strategies as a scalable alternative to reinforcement learning,” arXiv:1703.03864, 2017. 

- [28] J. Milnor, _Dynamics in One Complex Variable_ , 3rd ed., ser. Annals of Mathematics Studies. Princeton, NJ: Princeton University Press, 2006, vol. 160. 

- [29] R. Shadmehr, M. A. Smith, and J. W. Krakauer, “Error correction, sensory prediction, and adaptation in motor control,” _Annual Review of Neuroscience_ , vol. 33, pp. 89–108, 2010. 

- [30] H.-O. Peitgen, H. Jürgens, and D. Saupe, _Chaos and Fractals: New Frontiers of Science_ . New York: Springer-Verlag, 1992. 

- [31] L. Tan, “Similarity between the Mandelbrot set and Julia sets,” _Communications in Mathematical Physics_ , vol. 134, no. 3, pp. 587–617, 1990. 

- [32] A. Hurwitz, “Ueber die angenäherte Darstellung der Irrationalzahlen durch rationale Brüche,” _Mathematische Annalen_ , vol. 39, no. 2, pp. 279–284, 1891. 

   - [39] J. Demšar, “Statistical comparisons of classifiers over multiple data sets,” _Journal of Machine Learning Research_ , vol. 7, no. 1, pp. 1–30, 2006. 

   - [40] D. P. Kingma and J. Ba, “Adam: A method for stochastic optimization,” in _International Conference on Learning Representations (ICLR)_ , 2015. 

   - [41] M. Minsky and S. A. Papert, _Perceptrons: An Introduction to Computational Geometry_ . Cambridge, MA: MIT Press, 1969. 

   - [42] K. J. Lang and M. J. Witbrock, “Learning to tell two spirals apart,” in _Proceedings of the 1988 Connectionist Models Summer School_ , 1988, pp. 52–59. 

   - [43] V. Dağlı, Z. Dağlı, and D. Dağlı, “Zero-storage procedural neural synthesis via boundary dynamics: Formal verification in Lean 4 and bare-metal gauntlet validation,” arXiv:2609.33066, 2026. 

   - [44] ——, “Universal fractal natural language decision map: Real-time edge triage across heterogeneous domains,” arXiv:2609.25498, 2026. 

   - [45] ——, “Werracle: Sub-cent intra-block AI reflex oracles and flash-loan circuit breakers for EVM smart contracts,” arXiv:2609.30719, 2026. 

- [33] Y. LeCun, L. Bottou, G. B. Orr, and K.-R. Müller, “Efficient BackProp,” in _Neural Networks: Tricks of the Trade_ , ser. Lecture Notes in Computer Science. Springer, 1998, vol. 1524, pp. 9–50. 

- [34] G. Cybenko, “Approximation by superpositions of a sigmoidal function,” _Mathematics of Control, Signals, and Systems_ , vol. 2, no. 4, pp. 303–314, 1989. 

- [35] M. Leshno, V. Y. Lin, A. Pinkus, and S. Schocken, “Multilayer feedforward networks with a nonpolynomial activation function can approximate any function,” _Neural Networks_ , vol. 6, no. 6, pp. 861–867, 1993. 

- [36] O. Roy and M. Vetterli, “The effective rank: A measure of effective dimensionality,” in _Proceedings of the 15th European Signal Processing Conference (EUSIPCO)_ , 2007, pp. 606–610. 

- [37] D. H. Wolpert and W. G. Macready, “No free lunch theorems for optimization,” _IEEE Transactions on Evolutionary Computation_ , vol. 1, no. 1, pp. 67–82, 1997. 

- [38] F. Pedregosa, G. Varoquaux, A. Gramfort, V. Michel, B. Thirion, O. Grisel, M. Blondel, P. Prettenhofer, R. Weiss, V. Dubourg, J. Vanderplas, A. Passos, D. Cournapeau, M. Brucher, M. Perrot, and É. Duchesnay, “Scikit-learn: Machine learning in Python,” _Journal of Machine Learning Research_ , vol. 12, pp. 2825–2830, 2011. 

14 

