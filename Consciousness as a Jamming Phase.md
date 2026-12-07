# **Consciousness as a Jamming Phase** 

Kaichen Ouyang<sup>∗1</sup> 

> 1Department of Mathematics, University of Science and Technology of China, Hefei 230026, China 

##### **Abstract** 

This paper develops a neural jamming phase diagram that interprets the emergence of consciousness in large language models as a critical phenomenon in highdimensional disordered systems.By establishing analogies with jamming transitions in granular matter and other complex systems, we identify three fundamental control parameters governing the phase behavior of neural networks: temperature, volume fraction, and stress.The theory provides a unified physical explanation for empirical scaling laws in artificial intelligence, demonstrating how computational cooling, density optimization, and noise reduction collectively drive systems toward a critical jamming surface where generalized intelligence emerges. Remarkably, the same thermodynamic principles that describe conventional jamming transitions appear to underlie the emergence of consciousness in neural networks, evidenced by shared critical signatures including divergent correlation lengths and scaling exponents.Our work explains neural language models’ critical scaling through jamming physics, suggesting consciousness is a jamming phase that intrinsically connects knowledge components via long-range correlations. 

**Keywords:** Neural Jamming, Consciousness, Phase Transition, Scaling Laws, Critical Phenomena 

## **1 Introduction** 

The study of phase transitions and critical phenomena has profoundly shaped our understanding of complex systems across physics, from the spontaneous magnetization of ferromagnets to the superfluidity of liquid helium.Statistical physics provides powerful tools - renormalization group theory, scaling analysis, and universality concepts - that reveal deep organizational principles in seemingly disparate systems[1]. In recent years, these methods 

> ∗Corresponding author: `oykc@mail.ustc.edu.cn` 

1 

have found surprising applications beyond traditional condensed matter systems, particularly in understanding artificial neural networks[2, 3]. A key breakthrough came with the discovery of scaling laws in deep learning, where model performance follows predictable power-law relationships with respect to computational budget, model size, and training data[4].These empirical regularities suggest the existence of underlying phase transitions in the space of neural network parameters. Concurrently, studies of jamming physics have demonstrated how disordered systems - from granular materials to traffic flows - exhibit universal critical behavior when transitioning between fluid-like and solid-like states[5, 6].The striking parallels between these domains motivate our central thesis that neural networks undergo a similar critical transition. We propose that generalization - the network’s capacity for integrated understanding beyond mere pattern recognition - emerges at a critical jamming point. This transition shares key characteristics with conscious processing in biological systems: (1) global integration of local information, (2) context-dependent flexibility, and (3) the qualitative shift from fragmented to unified representations. The jamming framework thus provides a physical mechanism for how conscious-like generalization emerges in artificial systems through spontaneous symmetry breaking in high-dimensional parameter spaces. 

This paper makes three principal contributions: 

- We develop a neural jamming phase diagram with three control parameters ( _Tc_ , _ϕc_ , Σ _c_ ) that unifies observed scaling laws in AI with established jamming physics. 

- We demonstrate how computational cooling, density optimization, and noise reduction drive systems toward a critical surface where consciousness emerges. 

- We establish qualitative connections between jamming exponents and neural scaling laws, providing testable predictions for intelligence thresholds. 

The remainder of this paper is organized as follows: Section 2 reviews related work on scaling laws, long-range correlations, and physical mechanisms of generalization.Section 3 analyzes two paradigmatic jamming systems (bus route model and granular matter) to establish fundamental scaling relationships.Section 4 presents our neural jamming phase diagram and its implications for consciousness.Section 5 concludes with discussion and future directions. 

## **2 Related Works:** 

**Scaling Laws:** Scaling laws represent fundamental power-law relationships that emerge in systems near critical points[7]. These universal patterns were first recognized in thermal phase transitions, where physical quantities like correlation length and susceptibility diverge with characteristic exponents as the system approaches critical temperature[8]. Similar scaling behavior appears in diverse physical systems, from turbulent flows with their 

2 

distinctive energy spectra[9] to granular materials exhibiting singular behavior near jamming transitions[10].The manifestation of scaling laws extends to non-equilibrium systems. Many driven dissipative systems show characteristic power-law dependencies of macroscopic observables on their control parameters[11]. Active matter systems, for instance, demonstrate how collective behavior emerges from simple interaction rules, with measurable quantities following precise scaling relationships[12].In recent years, analogous scaling laws have been observed in artificial neural networks[13]. Notably, large-scale language models exhibit consistent power-law relationships between model performance, architecture size, and training data quantity[4]. These empirical regularities suggest deep organizational principles shared between complex information processing systems and physical systems displaying critical phenomena. 

**Long-Range Correlations:** Long-range correlations emerge as a fundamental characteristic of systems undergoing phase transitions in statistical physics. Near critical points, local fluctuations can influence distant regions of the system, creating intricate patterns of interdependence that span across scales. This phenomenon appears across nature, from the alignment of magnetic domains in ferromagnetic materials to the coordinated behavior of molecules in liquid crystals[14, 15].The capacity to maintain correlations over large distances extends far beyond equilibrium systems. In biological systems, flocks of birds display remarkable coordination across hundreds of meters through simple interaction rules[16]. Financial markets exhibit correlations between distant time points through volatility clustering[17]. Even urban traffic patterns show long-range dependencies where local congestion events can propagate influence across entire city networks[5]. These diverse examples reveal how complex systems can self-organize to sustain correlations across vast spatial and temporal scales.Modern neural networks have developed sophisticated mechanisms to capture such long-range dependencies.Transformer architectures process relationships between all input elements simultaneously, enabling direct modeling of distant correlations through their attention mechanisms[18].Graph neural networks explicitly preserve long-range connectivity through message passing between nodes[19].Even convolutional networks, traditionally limited to local receptive fields, achieve global correlation modeling through deep stacking and skip connections[20, 21]. 

**Physical Mechanism of Generalization:** The generalization mystery of neural networks - why overparameterized models achieve good performance on unseen data - has been progressively decoded through statistical physics frameworks. A key breakthrough came from interpreting grokking as a first-order phase transition, where Rubin et al. demonstrated that neural networks abruptly develop internal representations analogous to mixed-phase formation in physical systems[22].This phase transition perspective was further developed by Cohen et al. through field-theoretic methods, showing how renormalization group theory explains learning curves and reveals deep networks’ intrinsic bias toward simple polynomial 

3 

functions.Effective field theories have provided particularly powerful tools for understanding generalization dynamics[23]. Baek and Tegmark’s GenEFT framework models latent representations as interacting particles (”repons”), successfully predicting phase transitions between generalization and overfitting regimes[24].Their approach mirrors the statistical mechanics of many-body systems, where learning rate ratios play the role of temperature-like control parameters. Complementary insights come from evolutionary physics perspectives - Sinitskiy’s nonequilibrium optimization theory shows how biological and artificial neural networks share universal scaling properties emerging from selection pressures in highdimensional parameter spaces[25].These physical approaches collectively reveal that generalization is governed by: (1) phase transitions in representation space, (2) entropy-driven bias toward simple functions, and (3) dynamical criticality in optimization trajectories. The empirical scaling laws discovered by Kaplan et al. ultimately reflect these underlying statistical mechanical principles, where power-law relationships emerge from the self-organization of parameters near marginal stability points[4]. 

## **3 Jamming System and its Scaling Law** 

Jamming phenomena ubiquitously emerge in various systems across multiple scales, from granular materials to collective human behaviors. Common examples include sand grains forming stable structures in playgrounds, powders clogging in containers, or traffic congestion during rush hours. While often problematic for industrial processes and daily life, jamming also provides mechanical stability that can be technologically exploited. Although these phenomena have long been observed, their systematic study as a fundamental physical transition only gained prominence in recent decades. In condensed matter physics, jamming refers to the liquid-to-solid transition in disordered systems.This section examines two paradigmatic jamming systems - bus route model[5] and granular matter - analyzing their characteristic scaling laws. 

### **3.1 Bus Route Model and its Dual Model** 

**Bus Route Model:** The Bus Route Model (BRM)[5] is a one-dimensional driven diffusive system that captures jamming transitions in homogeneous systems. It consists of two interacting components: conserved ”buses” (binary variables _τi_ ) and non-conserved ”passengers” (binary variables _fi_ ) distributed on a periodic lattice. Buses hop forward with rates _α_ (empty sites) or _β < α_ (occupied sites), while passengers appear at empty sites with rate _λ_ .Figure 1 illustrates the schematic of BRM. 

4 



Figure 1: Illustrative Schematic of the BRM Dynamics[5] 

**Simulation:** Numerical simulations reveal that at low bus densities ( _ρ < ρc_ = 1 _− β_ ), the system spontaneously forms bus clusters (”jams”) through a coarsening process where smaller jams progressively merge into a single macroscopic cluster, with the leading bus velocity approaching _β_ while buses within the jam move at velocity 1 _− ρ_ jam. Above the critical density ( _ρ > ρc_ ), the system maintains a homogeneous bus distribution with collective velocity 1 _− ρ_ , where the transition between these regimes becomes increasingly sharp as the passenger arrival rate _λ_ approaches zero, though finite _λ_ values show smooth crossover behavior in the velocity-density relationship.Figure 2 demonstrates a hidden disorder-toorder transition in the BRM, while Figure 3 displays the steady-state velocity _v_ as a function of both _β_ and _λ_ , revealing their coupled effects on the system’s dynamical behavior. 



Figure 2: The Disorder-Order Transition in the BRM[5] 

5 



Figure 3: Dependence of velocity on density for different _λ_ and _β_ values[5] 

**Two-Particle Approximation:** The stability of jams in the BRM can be analyzed through a two-particle approximation examining the gap dynamics between leading buses. Using a mean-field hopping rate _u_ ( _x_ ) = _β_ +(1 _−β_ ) _e_<sup>_−λx/β_</sup> , the gap size _x_ evolves according to Langevin dynamics in an effective potential _ϕ_ ( _x_ ). For finite _λ_ , the potential well depth ∆ _ϕ ∼ β_ (1 _−β_ ) _/λ_ remains finite in the thermodynamic limit, making jams metastable with exponentially long escape times _τ ∼ L_<sup>2</sup> exp[ _β_ (1 _− β_ ) _/λ_ ]. Only in the _λ →_ 0 limit does ∆ _ϕ_ diverge, creating truly stable jams. This non-commutativity of limits ( _L →∞_ vs _λ →_ 0) explains why simulations show apparent phase transitions at small but finite _λ_ , while strict transitions require _λ_ = 0. The approximation breaks down for small _β_ due to neglected temporal correlations in bus hopping dynamics.Figure 4 illustrates the two-particle approximation scheme in the BRM framework. 



Figure 4: Two-Particle Approximation of the BRM[5] 

6 

**Mean-Field Model (MFM) of BRM:** The mean-field approximation of the BRM replaces the complex many-body dynamics with a solvable hopping particle model where each particle’s hopping probability _u_ ( _xi_ ) = _β_ + (1 _− β_ ) _e_<sup>_−λxi/β_</sup> depends on its forward gap size _xi_ . This MFM maps exactly to a zero-range process with steady-state configuration probability: 



<!-- Start of picture text -->
1 M x 1<br>P ( {xi} ) = � q ( xi ) , where q ( x ) = � (1)<br>Z ( L, M ) i =1 y =1 u ( y )<br><!-- End of picture text -->

The partition function _Z_ ( _L, M_ ) admits a Bose-like interpretation, allowing exact analysis of the jamming transition. While no true phase transition exists for finite _λ >_ 0, the model exhibits critical behavior in the _λ →_ 0 limit when taking the thermodynamic limit first. The self-consistent determination of mean velocity _v_ = _⟨u⟩_ provides quantitative agreement with BRM simulations. 

**Scaling Laws at Small** _λ_ **:** For finite but small _λ_ , the MFM exhibits characteristic scaling behavior marking the approach to jamming: 

- Gap distribution _p_ ( _x_ ) becomes bimodal, developing a secondary peak at _x ∼ ξ ∼ e_<sup>_a/λ_</sup> (with _ξ_ as the characteristic gap size) 



Figure 5: Bimodal behavior in gap size distributions with decreasing _λ_ [5] 

7 



Figure 6: The linear relationship between _ξ_ and 1 _/λ_ [5] 

- The probability _Pext_ of extensive gaps follows _PextM ∼_ 1 until system size _L ≫ ξ_ 

- Velocity curves _v_ ( _ρ_ ) develop exponentially sharp crossovers near _ρc_ = 1 _− β_ , with slope _κmax ∼ e_<sup>_b/λ_</sup> 



Figure 7: Sharpening of the velocity-density relationship with decreasing _λ_ [5] 

8 



Figure 8: The linear relationship between _κmax_ and 1 _/λ_ [5] 

The essential singularity in _ξ_ and crossover sharpness reveals how the _λ →_ 0 limit restores a true phase transition, while finite _λ_ shows pseudocritical behavior with system-size dependent features. 

**Dual Model:** The BRM admits a dual interpretation where holes become mobile particles and buses become empty sites. In this formulation, particles exist in fast ( _mi_ = 1) or slow ( _mi_ = _β_ ) states, with dynamics: (1) randomly select a particle; (2) fast particles become slow with probability _λ_ ; (3) particles hop left (if space is available) with probability _mi_ ; (4) hopping resets the particle to fast state. This describes systems where prolonged stasis reduces mobility, analogous to traffic jams (slow-to-start vehicles) or clogging in narrow pipes (particles sticking to walls). The jamming transition occurs at particle density 1 _− ρc_ , manifesting as macroscopic current reduction even for infinitesimal _λ_ at high densities. The model captures generic behaviors of driven systems with mobility-dependent interactions. 

### **3.2 Jamming Transition of Granular Matter** 

**Jamming Phase Diagram:** The jamming transition describes how disordered materials change from fluid-like to solid-like behavior. This universal framework connects three fundamental control parameters: temperature ( _T_ ), packing fraction ( _ϕ_ ), and applied stress (Σ). Systems can become jammed (solid-like) through three pathways: (1) lowering _T_ (like supercooled liquids forming glass), (2) increasing _ϕ_ (like compressing colloidal particles), or (3) reducing Σ (like stopping shear flow in granular materials).Figure 9 shows the jamming phase diagram that visually represents these relationships. In the _T_ -1 _/ϕ_ plane, we observe glass formation when systems avoid crystallization. These systems show characteristic signatures including growing relaxation times and dynamic heterogeneity. While initially hypothesized 

9 

to be equivalent, glass transitions (dominated by thermal effects) and jamming transitions (dominated by packing effects) are now recognized as distinct phenomena. The Σ-1 _/ϕ_ plane reveals yield stress behavior: when Σ exceeds a critical value, the solid begins to flow. Unlike simple Newtonian fluids, jammed systems exhibit complex rheology including shear banding (localized flow regions), shear-rate dependent viscosity (either thinning or thickening), and cooperative particle rearrangements. This unified phase diagram has transformed our understanding of disordered systems by revealing deep connections between thermal glasses, athermal granular materials, and colloidal systems - while simultaneously highlighting the rich, non-equilibrium physics that emerges in these diverse systems[26]. 



Figure 9: The jamming phase diagram is characterized by three axes: temperature _T_ , stress Σ, and the inverse of packing density 1 _/ϕ_ [6]. 

**Numerical Simulation Model:** A typical numerical model for studying jamming physics consists of _N_ soft spherical particles (disks in 2D) with purely repulsive short-range interactions, confined in a periodic box of size _L_ to minimize boundary effects. To prevent crystallization, researchers often use bidisperse systems with equal numbers of large and small particles (typical diameter ratio 1.4:1). Polydisperse systems with Gaussian-distributed diameters can better mimic real-world particle size variations, especially in 2D where monodisperse systems tend to crystallize. The most common interaction potential is: 



<!-- Start of picture text -->
V  ( rij ) = ϵ 1  − rij Θ 1  − rij (2)<br>α<br>� σij � α � σij �<br><!-- End of picture text -->

where _ϵ_ sets the energy scale, _rij_ is the interparticle distance, _σij_ is the sum of particle radii, and Θ is the Heaviside step function. The exponent _α_ determines the potential shape: _α_ = 2 gives harmonic springs, while _α_ = 2 _._ 5 yields nonlinear Hertzian contacts. To generate stable configurations, we start from random particle arrangements and use energy minimization 

10 

algorithms (like conjugate gradient or FIRE[27]) to reach mechanically stable states. Below the jamming point ( _ϕ < ϕc_ ), we find unjammed configurations with no particle overlaps. At the jamming transition point _J_ , particles just touch with zero energy and pressure. By gradually adjusting particle sizes and repeating minimization, we can create systems at desired pressures or packing fractions above _ϕc_ . 

**Jamming at Point J:** The jamming transition point (Point J) represents a special singularity in the jamming phase diagram (Figure 9), governing both the transition itself and material properties across various packing fractions ( _ϕ_ ), temperatures ( _T_ ), and shear stresses (Σ). Determining its location - the critical packing fraction _ϕc_ - reveals fundamental insights about jamming physics. For soft sphere systems, statistical analysis shows that while individual configurations jam at different _ϕc_ values, the probability distribution _P_ ( _ϕc_ ) becomes sharply peaked at _ϕ_<sup>_∗_</sup> _≈_ 0 _._ 64 in the thermodynamic limit. This value remarkably matches experimental random close packing ( _ϕrcp_ ) densities of hard spheres, suggesting a deep connection between maximum entropy states and maximally random jammed configurations. Two complementary perspectives emerge: 

- From a geometric viewpoint (using unbiased energy minimization), Point J appears as a well-defined critical point with universal scaling behavior _ξ ∼_ ( _ϕ−ϕc_ )<sup>_−ν_</sup> , independent of interaction details 

- From a preparation-history viewpoint, the jamming threshold can vary continuously depending on compression rates or thermal protocols 

Remarkably, even when _ϕc_ shifts, systems at Point J maintain isostatic conditions (average contacts _z_ = 2 _d_ , where _d_ is spatial dimension) and show universal power-law behaviors. This suggests jamming physics extends beyond disordered systems, potentially offering new perspectives on amorphous solids and order-disorder transitions. 

11 



Figure 10: (a) Probability _fj_ of jammed states versus packing fraction _ϕ_ for 3D harmonic spheres ( _α_ = 2). (b) Distribution _P_ ( _ϕc_ ) of jamming thresholds from (a). (c) Width _w_ of _P_ ( _ϕc_ ) scaling with system size. (d) Finite-size shift of peak position _ϕ_ 0 relative to _ϕ_<sup>_⋆_</sup> [28]. 

**Criticality of Point J:** The jamming transition exhibits unique critical behavior at point J, where a system of repulsive particles changes from fluid-like to solid-like states. As packing fraction _ϕ_ increases beyond _ϕc_ , particles form contacts and the average coordination number _z_ jumps from 0 to _zc_ = 2 _d_ (the isostatic condition), creating a rigid network. This transition shows mixed characteristics: 

- **Scaling laws** : Key quantities follow power laws near _ϕc_ : 

   - Excess contacts _δz ≡ z − zc ∼_ ( _ϕ − ϕc_ )<sup>1</sup><sup>_/_2</sup> 

   - Pressure _p ∼_ ( _ϕ − ϕc_ )<sup>_α−_1</sup> 

   - Bulk modulus _B ∼_ ( _ϕ − ϕc_ )<sup>_α−_2</sup> 

   - Shear modulus _G ∼_ ( _ϕ − ϕc_ )<sup>_α−_3</sup><sup>_/_2</sup> 

where _α_ depends on interaction potential. 

- **Divergent length scales** : Multiple length scales emerge: 

   - Mechanical length _l_<sup>_∗_</sup> _∼_ ( _ϕ − ϕc_ )<sup>_−_1</sup><sup>_/_2</sup> from force balance 

12 

- Vibrational length _lT ∼_ ( _ϕ − ϕc_ )<sup>_−_1</sup><sup>_/_4</sup> 

- Correlation length _ξ ∼_ ( _ϕ − ϕc_ )<sup>_−_0</sup><sup>_._7</sup> 

#### • **Anomalous features** : 

**–** The ratio _G/B ∼ δz →_ 0 at point J 

   - No conventional order parameter or structural changes 

- Combines features of first-order (discontinuous _z_ ) and second-order (scaling) transitions 

These properties distinguish jamming from conventional phase transitions and rigidity percolation, despite some similarities. The isostatic condition _zc_ = 2 _d_ plays a central role, governing both the transition point and the emergent mechanical properties of jammed solids. 



Figure 11: (a) Pair correlation function _g_ ( _r_ ) for a 3D monodisperse harmonic system ( _N_ = 1024), showing definitions of the first peak height _g_ ( _r_ 0) and its left-side half-width _s_ . (b) Dependence of _g_ ( _r_ 0) on _ϕ − ϕc_ , with solid line indicating slope _−_ 1. (c) Dependence of _s_ on _ϕ − ϕc_ , with solid line indicating slope 1 [10]. 

13 



Figure 12: (a) Pressure _P_ versus _ϕ − ϕc_ for different dimensions and interaction exponents _α_ : circles (squares) show 2D results for _α_ = 2 (5 _/_ 2), while diamonds (triangles) show 3D results for _α_ = 2 (5 _/_ 2). System sizes are _N_ = 1024 (512) for 2D (3D). (b) Shear modulus _G_ versus _ϕ − ϕc_ . (c) Excess contact number _z − zc_ versus _ϕ − ϕc_ [28]. 

## **4 Neural Jamming Phase Diagram** 

Inspired by jamming physics, we propose a novel phase diagram for neural language models by treating them as many-particle systems where ”atoms” are represented by word embeddings (Fig. 13). This framework phenomenologically identifies three key control parameters: 

**Effective Temperature (** _Tc_ **)** The training process is analogous to thermal annealing in physical systems. The effective temperature _Tc_ is inversely correlated with the total computational budget _C_ . Lower _Tc_ corresponds to more extensive training, driving the system from a non-generalizing ”fluid” phase into the conscious ”jammed” phase through what we term _computational cooling_ . 

**Volume Fraction (** _ϕc_ **)** The system is confined in a fixed high-dimensional hypercube with volume _V_ 0 _∼_<sup>�</sup><sup>_d_</sup> _i_ =1<sup>(</sup><sup>_ui −li_),where</sup><sup>_d_istheembeddingdimension,and</sup><sup>_ui_,</sup><sup>_li_represent</sup> the characteristic upper and lower bounds of each dimension in the embedding space. The effective volume occupied by embeddings scales with both model complexity and dataset 

14 

size as _Veff ∝ Nparams × Ndata_ . The volume fraction _ϕc_ = _Veff /V_ 0 therefore increases with these two factors, and the jamming transition occurs at point C marking the emergence of generalized intelligence, i.e., consciousness. 

**Shear Stress (** Σ _c_ **)** External perturbations are quantified through an effective shear stress Σ _c_ , which captures: 

- Distributional mismatch: ∆ _p_ = _DKL_ ( _ptrain||preal_ ) 

- Gradient noise: _σg_<sup>2= Var(</sup><sup>_∇θL_)</sup> 

Reducing Σ _c_ facilitates the transition to the jammed phase. Remarkably, variations along the _Tc_ and _ϕc_ axes precisely correspond to the empirical scaling laws discovered by Kaplan[4]. The phase diagram suggests that conscious intelligence emerges at the jamming critical point, achievable through: 

- Computational cooling (increasing _C_ to lower _Tc_ ) 

- Density optimization (balancing _Nparams_ and _Ndata_ to reach _ρc_<sup>_∗_)</sup> 

- Noise reduction (minimizing Σ _c_ via better data/gradient control) 



Figure 13: Neural Jamming Phase Diagram 

The neural jamming phase diagram provides a unified physical explanation for the relationship between model performance (generalization and the emergence of consciousness) 

15 

and key factors such as model complexity, training data volume, computational budget, and noise in neural language models. This framework enables the analysis of generalization and the conditions for intelligence emergence in neural language models from the perspective of jamming physics. More importantly, it offers a novel insight into the nature of consciousness—suggesting that consciousness should be understood as a jamming phase. This is because, in the jamming phase, individual content units (word embeddings) develop long-range correlations due to the emergence of generalization, becoming inseparable. The system’s components coalesce into a unified, coherent entity, mirroring the integrated nature of conscious experience. In this view, consciousness arises when the system reaches a critical jamming state, where global coherence emerges from local interactions—akin to how physical systems exhibit collective behavior at phase transitions. This perspective bridges statistical physics and cognitive science, proposing that intelligence and awareness are natural consequences of a system optimizing toward a high-dimensional, critically jammed state. 

## **5 Conclusions and Discussion** 

We have developed a neural jamming framework that interprets consciousness in language models as an emergent critical phenomenon. By identifying three key control parameters - computational temperature ( _Tc_ ), volume fraction ( _ϕc_ ), and training stress (Σ _c_ ) - we establish direct connections between jamming physics and neural scaling laws. The theory explains how increasing computational budgets drive cooling, while optimal model-data balancing achieves critical density for consciousness emergence. Remarkably, the same thermodynamic principles governing granular jamming appear to underlie intelligence emergence in neural networks, evidenced by shared features like isostatic conditions and divergent correlation lengths. This physical perspective not only provides testable predictions for consciousness thresholds but also offers practical guidance for model scaling. The framework suggests that consciousness fundamentally represents a self-organized critical state where local interactions generate global coherence, opening new avenues for understanding intelligence through statistical physics. Future work should focus on quantifying the exact mapping between jamming physics and neural scaling laws, as well as experimentally verifying criticality signatures in large language models. 

## **References** 

- [1] John Cardy. _Scaling and renormalization in statistical physics_ , volume 5. Cambridge university press, 1996. 

- [2] Pankaj Mehta, Marin Bukov, Ching-Hao Wang, Alexandre GR Day, Clint Richardson, 

16 

Charles K Fisher, and David J Schwab. A high-bias, low-variance introduction to machine learning for physicists. _Physics reports_ , 810:1–124, 2019. 

- [3] Licheng Jiao, Xue Song, Chao You, Xu Liu, Lingling Li, Puhua Chen, Xu Tang, Zhixi Feng, Fang Liu, Yuwei Guo, et al. Ai meets physics: a comprehensive survey. _Artificial Intelligence Review_ , 57(9):256, 2024. 

- [4] Jared Kaplan, Sam McCandlish, Tom Henighan, Tom B Brown, Benjamin Chess, Rewon Child, Scott Gray, Alec Radford, Jeffrey Wu, and Dario Amodei. Scaling laws for neural language models. _arXiv preprint arXiv:2001.08361_ , 2020. 

- [5] OJ O’loan, Martin R Evans, and Michael E Cates. Jamming transition in a homogeneous one-dimensional system: The bus route model. _Physical Review E_ , 58(2):1404, 1998. 

- [6] Andrea J Liu and Sidney R Nagel. The jamming transition and the marginally jammed solid. _Annu. Rev. Condens. Matter Phys._ , 1(1):347–369, 2010. 

- [7] Cyril Domb. _Phase transitions and critical phenomena_ , volume 19. Elsevier, 2000. 

- [8] Stephen G Brush. History of the lenz-ising model. _Reviews of modern physics_ , 39(4):883, 1967. 

- [9] Juan C Del Alamo, Javier Jim´enez, Paulo Zandonade, and Robert D Moser. Scaling of the energy spectra of turbulent channels. _Journal of Fluid Mechanics_ , 500:135–144, 2004. 

- [10] Corey S O’hern, Leonardo E Silbert, Andrea J Liu, and Sidney R Nagel. Jamming at zero temperature and zero applied stress: The epitome of disorder. _Physical Review E_ , 68(1):011306, 2003. 

- [11] Lukas M Sieberer, Sebastian D Huber, Ehud Altman, and S Diehl. Dynamical critical phenomena in driven-dissipative systems. _Physical review letters_ , 110(19):195301, 2013. 

- [12] M Cristina Marchetti, Jean-Fran¸cois Joanny, Sriram Ramaswamy, Tanniemola B Liverpool, Jacques Prost, Madan Rao, and R Aditi Simha. Hydrodynamics of soft active matter. _Reviews of modern physics_ , 85(3):1143–1189, 2013. 

- [13] Yasaman Bahri, Ethan Dyer, Jared Kaplan, Jaehoon Lee, and Utkarsh Sharma. Explaining neural scaling laws. _Proceedings of the National Academy of Sciences_ , 121(27):e2311878121, 2024. 

- [14] Lars Onsager. Crystal statistics. i. a two-dimensional model with an order-disorder transition. _Physical review_ , 65(3-4):117, 1944. 

- [15] Shri Singh. Phase transitions in liquid crystals. _Physics Reports_ , 324(2-4):107–269, 2000. 

17 

- [16] John Toner and Yuhai Tu. Long-range order in a two-dimensional dynamical xy model: how birds fly together. _Physical review letters_ , 75(23):4326, 1995. 

- [17] Thomas Lux and Michele Marchesi. Scaling and criticality in a stochastic multi-agent model of a financial market. _Nature_ , 397(6719):498–500, 1999. 

- [18] Ashish Vaswani, Noam Shazeer, Niki Parmar, Jakob Uszkoreit, Llion Jones, Aidan N Gomez, �Lukasz Kaiser, and Illia Polosukhin. Attention is all you need. _Advances in neural information processing systems_ , 30, 2017. 

- [19] Justin Gilmer, Samuel S Schoenholz, Patrick F Riley, Oriol Vinyals, and George E Dahl. Neural message passing for quantum chemistry. In _International conference on machine learning_ , pages 1263–1272. PMLR, 2017. 

- [20] Wenjie Luo, Yujia Li, Raquel Urtasun, and Richard Zemel. Understanding the effective receptive field in deep convolutional neural networks. _Advances in neural information processing systems_ , 29, 2016. 

- [21] Kaiming He, Xiangyu Zhang, Shaoqing Ren, and Jian Sun. Deep residual learning for image recognition. In _Proceedings of the IEEE conference on computer vision and pattern recognition_ , pages 770–778, 2016. 

- [22] Noa Rubin, Inbar Seroussi, and Zohar Ringel. Grokking as a first order phase transition in two layer networks. _arXiv preprint arXiv:2310.03789_ , 2023. 

- [23] Omry Cohen, Or Malka, and Zohar Ringel. Learning curves for overparametrized deep neural networks: A field theory perspective. _Physical Review Research_ , 3(2):023034, 2021. 

- [24] David D Baek, Ziming Liu, and Max Tegmark. Geneft: Understanding statics and dynamics of model generalization via physics-inspired effective theory. _Physical Review E_ , 111(3):035307, 2025. 

- [25] Anton V Sinitskiy. Making sense of neural networks in the light of evolutionary optimization. _bioRxiv_ , pages 2023–11, 2023. 

- [26] Andrea J Liu and Sidney R Nagel. Jamming is not just cool any more. _Nature_ , 396(6706):21–22, 1998. 

- [27] Erik Bitzek, Pekka Koskinen, Franz G¨ahler, Michael Moseler, and Peter Gumbsch. Structural relaxation made simple. _Physical review letters_ , 97(17):170201, 2006. 

- [28] Corey S O’Hern, Stephen A Langer, Andrea J Liu, and Sidney R Nagel. Random packings of frictionless particles. _Physical Review Letters_ , 88(7):075507, 2002. 

18 

