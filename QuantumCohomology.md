LMU-ASC 04/26 MITP/26-041 

# **Quantum Elliptic Cohomology From Four-Dimensional Minimal Supersymmetric Gauge Theories** 

Ilka Brunner<sup>1</sup><sup>_,a_</sup> , Peng Cheng<sup>2</sup><sup>_,b_</sup> , Hans Jockers<sup>2</sup><sup>_,c_</sup> 

1 _Arnold Sommerfeld Center, Ludwig–Maximilians–Universit¨at M¨unchen Theresienstraße 37, 80333 M¨unchen, Germany_ 

2 _Mainz Institute for Theoretical Physics, Johannes Gutenberg-Universit¨at Staudinger Weg 7, 55128 Mainz, Germany_ 

_a_ `ilka.brunner@lmu.de,` _b_ `pcheng@uni-mainz.de,` _c_ `jockers@uni-mainz.de` 

## **Abstract** 

In this paper, we study non-perturbative vortex partition functions of four-dimensional _N_ = 1 supersymmetric gauge theories on the space-time geometry _T_<sup>2</sup> _×D_<sup>2</sup> , and we propose that these partition functions offer a notion of quantum elliptic cohomology. For particular U(1)-gauge theories we calculate these partition functions explicitly by applying equivariant localization methods to Handsaw quiver varieties that realize for this particular class of U(1)-gauge theories the moduli spaces of the non-perturbative vortex sectors. The determined vortex partition functions are annihilated by difference operators, which are interpreted as Ward identities among _N_ = (0 _,_ 2) BPS surface defects. Compared to lower dimensional gauge theories with four supercharges, anomalies play an essential role for a consistent formulation of the four-dimensional partition functions. In our proposal towards a mathematical formulation of the vortex partition functions in terms of equivariant elliptic cohomology, the gauge theory anomalies relate to geometric properties of the Thom sheaves corresponding to the relevant quasimap moduli spaces. Motivated by the explicit computations we reflect on the existence of a ‘virtual structure sheaf’ on the moduli space of quasimaps for a general mathematical theory of quantum elliptic cohomology. 

September 2026 

# **Contents** 

|**1**|**Intr**|**oduction**|**2**|
|---|---|---|---|
|**2**|**Vor**|**tex Partition Function**|**5**|
||2.1|Four-Dimensional Riemannian Manifolds Preserving two Supercharges . . . .|.<br>6|
||2.2|_N_ = (0_,_2) BPS Surface Defects . . . . . . . . . . . . . . . . . . . . . . . . .|.<br>10|
||2.3|Vortex Strings in Four-Dimensional _N_ = 1 Gauge Theory . . . . . . . . . . .|.<br>14|
||2.4|The _N_ = (0_,_2) BPS Vortex Moduli Space<br>. . . . . . . . . . . . . . . . . . .|.<br>15|
||2.5|Vortex Partition Function of Four-Dimensional U(1) Gauge Theory<br>. . . . .|.<br>20|
||2.6|Integral Representation of the Vortex Partition Function . . . . . . . . . . .|.<br>24|
||2.7|Anomalies and the Vortex Partition Function<br>. . . . . . . . . . . . . . . . .|.<br>27|
||2.8|The Twisted Chiral Ring . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|.<br>29|
||2.9|Ward Identities From Surface Operators<br>. . . . . . . . . . . . . . . . . . . .|.<br>33|
|**3**|**Equ**|**ivariant Elliptic Cohomology and the Thom Sheaf**|**36**|
||3.1|The Simplest Case: The Point . . . . . . . . . . . . . . . . . . . . . . . . . .|.<br>36|
||3.2|General Case<br>. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .|.<br>38|
||3.3|Thom Isomorphism and Euler Classes . . . . . . . . . . . . . . . . . . . . . .|.<br>39|
||3.4|The Point of View of Localization . . . . . . . . . . . . . . . . . . . . . . . .|.<br>41|
||3.5|Comparison With Physics<br>. . . . . . . . . . . . . . . . . . . . . . . . . . . .|.<br>43|
|**4**|**Tow**|**ards a Mathematical Formulation of the Vortex Partition Function**|**44**|
||4.1|The Moduli Space of Quasimaps . . . . . . . . . . . . . . . . . . . . . . . . .|.<br>45|
||4.2|Vortex Partition Function and Quasimaps<br>. . . . . . . . . . . . . . . . . . .|.<br>48|
||4.3|Explicit Computation for the Quasimap Moduli Space<br>. . . . . . . . . . . .|.<br>49|
||4.4|K-Theoretic Vortex Partition Function and Quasimaps . . . . . . . . . . . .|.<br>53|
||4.5|Elliptic Vortex Partition Function and Anomalies . . . . . . . . . . . . . . .|.<br>54|
||4.6|Generalizations to Other Cases<br>. . . . . . . . . . . . . . . . . . . . . . . . .|.<br>58|
|**5**|**Con**|**clusions**|**61**|



1 

# **1 Introduction** 

Supersymmetry is a powerful symmetry of gauge theories that often allows us to determine suitable correlation functions or the geometry of their moduli spaces exactly by including both perturbative and non-perturbative quantum corrections [1–4]. Such quantum exact correlation functions or quantum-corrected branches of moduli spaces define a notion of quantum geometry. 

We explore the quantum geometries for gauge theories with four supercharges, which — due to the standard anti-commutation relations of the supercharges transforming in spinorial representations of the Lorentz group — implies together with Poincar´e invariance that the space-time dimension must be smaller than or equal to four. Starting from four-dimensional _N_ = 1 supersymmetric gauge theories dimensionally reduced on _S_<sup>1</sup> in two steps, we successively obtain _N_ = 2 supersymmetric gauge theories in three space-time dimensions and _N_ = (2 _,_ 2) supersymmetric gauge theories in two space-time dimensions. 

It is established that in two-dimensional _N_ = (2 _,_ 2) gauge theories — known as twodimensional _N_ = (2 _,_ 2) gauged linear sigma models — correlation functions of point-like chiral ring elements can be computed exactly [5–8]. In the context of three-dimensional _N_ = 2 gauge theories correlators among BPS line operators admit a quantum-exact description [9–20]. In four-dimensional _N_ = 1 gauge theories the natural objects to study are _N_ = (0 _,_ 2) BPS surface defects. The quantum geometry attributed to such surface defects is less explored and is the topic of this work. 

The point-like, the line-like, and the surface-like BPS objects in two-dimensional, threedimensional and four-dimensional gauge theories enjoy a mathematical formulation in terms of cohomology classes, K theory classes and elliptic cohomology classes, respectively [21, 22]. In particular, the quantum exact fusion products of point-like BPS observables in twodimensional gauge theories realize the notion of quantum cohomology [5], which is a deformation of the classical cup product of the cohomology ring to a quantum product that captures non-perturbative instanton corrections [23–26]. Similarly, the quantum exact fusion product of BPS line operators in three-dimensional gauge theories is governed by quantum K theory, which is a quantum deformation of the tensor product of K theory classes that includes nonperturbative vortex corrections [12–20]. Hence, a notion of quantum elliptic cohomology is expected to govern fusions of BPS surface defects in the context of four-dimensional _N_ = 1 gauge theories. 

Modern gauge theoretic localization techniques offer a powerful tool to investigate the quantum nature of such generalized cohomology theories. We study quantum corrections to the classical Higgs branch _XH_ by analyzing the Euclidean gauge theory partition function on the hemispheres _D_<sup>2</sup> , which for _N_ = 2 three-dimensional and _N_ = 1 four-dimensional gauge theories is fibered over the circle _S_<sup>1</sup> and the torus _T_<sup>2</sup> . These gauge theory hemisphere partition functions can be calculated with gauge theory localization techniques on curved backgrounds [27–29], as pioneered in refs. [30]. Furthermore, for three- and four-dimensional gauge theories with four supercharges these partition functions correspond to indices of suitable bulk-boundary operators [10, 31, 32], because they can be viewed as Euclidean path integrals with a thermal circle appearing in the base of the above described hemisphere fi- 

2 

brations. The appearance of an index indicates the relevance of enumerative geometry in the context of quantum-deformed generalized cohomology theories. 

The correspondence between gauge theoretic hemisphere partition functions, which include the afore-mentioned non-perturbative quantum corrections, and the quantum geometry of the Higgs branch target spaces _XH_ is well-established for two- and three-dimensional gauge theories with four supercharges [13, 33–35]. 

The correspondences between two-dimensional _N_ = (2 _,_ 2) gauge theories and quantum cohomology and between three-dimensional _N_ = 2 gauge theories and quantum K theory suggest a similar correspondence between four-dimensional _N_ = 1 gauge theories and a suitable definition of quantum elliptic cohomology. However, the precise formulation of such a correspondence is more intricate and subtle for both mathematical and physical reasons. 

From a physics perspective, four-dimensional _N_ = 1 gauge theories are chiral and as a consequence their spectra are constrained by anomalies, which for instance imposes strong conditions on the possible Higgs branch geometries. In this paper we focus on perturbative chiral anomalies. 

From a mathematical perspective, elliptic cohomology does not exhibit a Thom isomorphism. Furthermore, roughly speaking, K theory (and ordinary cohomology) exhibit a ring structure, and one may associate to such rings an affine space. In elliptic cohomology, these affine spaces are replaced by projective schemes. The Thom sheaf is a specific line bundle living over this projective scheme – while in K theory or cohomology it is a trivial line bundle over affine space. This has many important consequences. First of all, elliptic cohomology does not exhibit a explicit ring structure in the ordinary sense, and hence, quantum elliptic cohomology is not a quantum deformation of a ring, in contrast to cohomology and K theory. Furthermore, the non-trivial Thom sheaf has to be taken into account when formulating a push-forward in elliptic cohomology. 

In this paper, we propose the elliptic vortex partition function as basic ingredient for a formulation of a quantum version of elliptic cohomology. From a physics perspective, vortex strings are specific types of surface operators that preserve _N_ = (0 _,_ 2) supersymmetry and couple to a four-dimensional gauge theory containing a U(1) factor. The canonical quantity protected by supersymmetry is the index [36, 37] 



<!-- Start of picture text -->
Z 4d( y, q ) = Tr H ( − 1) F y P q J 3+ R/ 2 , (1.1)<br><!-- End of picture text -->

where _y_ and _q_ are the fugacities, referring to global flavor and U(1) _R_ -symmetries. The nonperturbative contributions to this index are captured by the weighted sum over different topological sectors 



<!-- Start of picture text -->
Z 4d np( Q, q, y ) = � Q d Z vor ,d ( q, y ) . (1.2)<br>d≥ 0<br><!-- End of picture text -->

The weight _Q_ is determined in terms of the _θ_ -angle and Fayet–Iliopoulos parameter with respect to the U(1)-gauge group factor of the four-dimensional _N_ = 1 supersymmetric gauge theory, and _d_ is vortex degree of the topological sector. At the heart of our arguments are the degree- _d_ vortex partition functions _Z_ vor _,d_ that we analyze from various perspectives. 

In Section 2 we calculate the index (1.1) for a certain class of four-dimensional _N_ = 1 supersymmetric U(1)-gauge theories. To this end, using the Hirzebruch–Riemann–Roch index 

3 

theorem we first formulate the non-perturbative contributions _Z_ vor _,d_ as integrals over the degree _d_ vortex sector moduli spaces. By realizing these moduli spaces in terms of suitable Handsaw quiver varieties, we explicitly evaluate the vortex sector contributions _Z_ vor _,d_ with the help of equivariant localization techniques. Analyzing the behavior of _Z_ vor _,d_ under large gauge transformations, we observe that _Z_ vor _,d_ is a meromorphic section of a certain line bundle _Ld_ over an abelian variety that is associated to the symmetries of the considered gauge theory. For anomaly-free — and hence quantum-consistent — gauge theories with a non-anomalous U(1) _R_ -symmetry, we find that the line bundles _Ld_ are trivial and the vortex sectors _Z_ vor _,d_ become meromorphic sections thereof. As the weight _Q_ is determined from a constant nondynamical background, which is in particular invariant under large gauge transformations, the entire non-perturbative partition function (1.2) becomes a meromorphic function on the aforementioned abelian variety. Furthermore, based on indicative examples, we show recursion relations among vortex sectors _Z_ vor _,d_ at different degrees _d_ . As a consequence, the partition functions (1.2) satisfies a difference equation, which in turn has a physical interpretation in terms of a Ward identity for surface operators. 

By introducing and reviewing aspects of equivariant elliptic cohomology in Section 3, we set the stage for the proposed mathematical formulation of the vortex partition function in next the section. In particular, we illustrate with simple geometric examples the differences between equivariant K theory and equivariant elliptic cohomology, which become relevant in the context of the vortex partition function. 

In Section 4 we suggest a mathematical interpretation for the vortex partition function. To the physical setting, we associate the moduli space of quasimaps from P<sup>1</sup> to the Higgs branch target space _XH_ with a single marked point _p_ . Quasimaps appear naturally in a gauged linear sigma model context [6, 38]. As opposed to proper maps, quasimaps are allowed to take values outside the Higgs branch _XH_ for a finite number of points, which correspond to special ‘small vortex’ configurations. As the image of the marked point _p_ is required to be a proper point on the Higgs branch _XH_ , we can relate the moduli space of quasimaps to the Higgs branch via the evaluation map 



<!-- Start of picture text -->
ev : �Maps( ϕ  : P 1 ��� XH ; p ∈ P 1 )� → XH , ( ϕ ;  p )  �→ ϕ ( p )  ∈ XH . (1.3)<br><!-- End of picture text -->

We propose that the non-perturbative vortex contributions _Z_ vor _,d_ are computed using the push-forward of the evaluation map _ev_ in elliptic cohomology. The strategy and arguments are much like in K theory and ordinary cohomology, namely one uses the equivariant Atiyah– Bott localization formula with respect to the symmetries of the quasimap moduli space. The elliptic version of these arguments are collected in Section 4.5, where we in particular explain how the Thom sheaf enters the stage. Motivated by the discussed examples and by concrete constructions for quantum cohomology and quantum K theory, we contemplate on the existence of a ‘virtual elliptic structure sheaf’ for a general theory of quantum elliptic cohomology. Under this assumption, the calculation in terms of quasimaps yields the same result as the physical vortex partition function. Our physical observations obtain new mathematical interpretations: The anomaly relates to the Thom sheaf. The difference equation is a consequence of the structure of the quasimap moduli space together with the factorization property of the Euler class that are involved in the localization arguments. 

4 

Finally, let us remark that for the presented formulation of the vortex partition function and for the resulting proposal of quantum elliptic cohomology, an essential ingredient is the elliptic curve _Tτ_<sup>2withcomplexstructure</sup><sup>_τ_,whicharisesasthecompactcomponentofthe</sup> space-time geometry of the four-dimensional _N_ = 1 supersymmetric gauge theory. As a result, we study equivariant elliptic cohomology rather than its universal version based on topological modular forms. Instead of considering a fixed elliptic curve _Tτ_<sup>2,thecohomology</sup> theory of topological modular forms are formulated over the universal family of elliptic curves, see ref. [39] and references there in and ref. [40] for the equivariant version. A field theoretic realization of topological modular forms is the topic of ref. [41]. It is certainly interesting to generalize the discussion in this paper to such a universal version of quantum elliptic cohomology. 

# **2 Vortex Partition Function** 

The key ingredient in this work is the partition function of four-dimensional _N_ = 1 supersymmetric gauge theories on the space-time manifold _T_<sup>2</sup> _×D_<sup>2</sup> with a Riemannian metric. Following refs. [27–29], we first review the geometry of curved Riemannian space-time manifolds, which preserve two of the four supercharges of the four-dimensional _N_ = 1 supersymmetric quantum field theory. The partition function on the space-time geometry _T_<sup>2</sup> _× D_<sup>2</sup> can explicitly be computed with supersymmetric localization techniques [30]. As it receives non-trivial contributions from _N_ = (0 _,_ 2) BPS vortices along the space-time torus _T_<sup>2</sup> , we also refer to the partition function on _T_<sup>2</sup> _× D_<sup>2</sup> as the vortex partition function of the four-dimensional _N_ = 1 gauge theory. 

There is yet another perspective on the vortex partition function. Namely, viewing a circle _S_<sup>1</sup> of the space-time torus _T_<sup>2</sup> as a thermal circle, we can alternatively interpret the vortex partition function as a supersymmetric index. This index is graded by the degree of the vortex sectors, such that the individual graded pieces realize a collection of four-dimensional indices coupled to two-dimensional _N_ = (0 _,_ 2) BPS vortex strings. In this section we develop this perspective systematically, by studying a particular class of four-dimensional _N_ = 1 supersymmetric U(1)-gauge theories. After defining the two-dimensional _N_ = (0 _,_ 2) BPS index of vortex strings, we compute for this gauge theory the contributions of the individual vortex sectors to the vortex partition function. In this process we find that an anomaly-free supersymmetric gauge theory is essential to define consistently the vortex partition function at all vortex degrees. Finally, we connect the obtained vortex partition functions to the twisted chiral ring relations of _N_ = (0 _,_ 2) BPS surface defects. We further show that these chiral ring relations are closely tied to the difference equation that annihilates the vortex partition function. We see that this difference equation in turn enjoys the physical interpretation as a Ward identity among _N_ = (0 _,_ 2) BPS surface defects. 

5 

## **2.1 Four-Dimensional Riemannian Manifolds Preserving two Supercharges** 

The conditions for two preserved supercharges of four-dimensional _N_ = 1 supersymmetric gauge theories with a U(1) _R_ symmetry on a curved Riemannian manifold ( _M_ 4 _, g_ ) with a spin structure are systematically analyzed and determined in ref. [28]. The authors couple the gauge theory to the off-shell formulation of _N_ = 1 supergravity theory of refs. [42, 43] that is suitable for _N_ = 1 gauge theories with U(1) _R_ symmetries. Then — in addition to the bosonic graviton field and its superpartner the gravitino field Ψ — the off-shell gravity multiplet consists of the auxiliary two-form gauge field _Bµν_ and the abelian gauge field _Aµ_ . The former auxiliary field possesses the dual one-form field strength _Vµ_ with _V_ = _⋆_ d _B_ in terms of the Hodge star _⋆_ of the Riemannian manifold ( _M_ 4 _, g_ ). The latter auxiliary field couples to the U(1) _R_ symmetry current of the supersymmetric gauge theory. In this setup the BPS equations read [28] 



<!-- Start of picture text -->
0 = ( ∇µ − iAµ )  ζ  +  iVµζ  +  iV ν σµνζ , 0 = ( ∇µ  +  iAµ ) ζ �  +  iVµζ �  +  iV ν σ � µνζ � . (2.1)<br><!-- End of picture text -->

Here _∇µ_ is the covariant derivative of the Riemannian manifold ( _M_ 4 _, g_ ). _ζ_ and _ζ_<sup>�</sup> are the two-component fermionic parameters of the supersymmetry transformation _δ_ ( _ζ,ζ_ �) in the Weyl representations **2** + and **2** _−_ of the group Spin(4) _≃_ SU(2)+ _×_ SU(2) _−_ ,<sup>1</sup> and _σµν_ and _σ_ � _µν_ are constructed from the generators of Lie algebra spin(4) _≃_ so(4) in these two Weyl representations in the orthonormal frame bundle. As the parameters _ζ_ and _ζ_<sup>˜</sup> are not complex conjugates in Euclidean signature, the auxiliary connection _Aµ_ and field strength _Vµ_ can be complex. 

The simultaneous existence of globally non-vanishing solutions _ζ_ and _ζ_<sup>˜</sup> to both equations (2.1) yields strong constraints on the Riemannian manifolds ( _M_ 4 _, g_ ) and implies additional geometric structures. First of all, the spinors _ζ_ and _ζ_<sup>˜</sup> give rise to non-degenerate self-dual and anti-self-dual two-forms 



<!-- Start of picture text -->
ωµν =  − 2 i ⋆ω = + ω , ω � µν =  − 2 i ⋆ω � =  −ω � . (2.2)<br>|ζ| 2 ζ †σµνζ , |ζ ˜ | 2 ζ ˜ †σ ˜ µν  ˜ ζ ,<br><!-- End of picture text -->

The duality properties of these forms imply — with the chosen normalization in eq. (2.2) — that the relations _g_ ( _J_ ( _X_ ) _, Y_ ) = _ω_ ( _X, Y_ ) and _g_ ( _J_<sup>�</sup> ( _X_ ) _, Y_ ) = _ω_ �( _X, Y_ ) for arbitrary vector fields _X_ and _Y_ define two distinct commuting almost complex structure _J_ : _TM_ 4 _→ TM_ 4 and _J_<sup>�</sup> : _TM_ 4 _→ TM_ 4 [28, 44] 



<!-- Start of picture text -->
J µ ν =  gµκωκν , J � µ ν =  gµκω � κν , J 2 = J �2 =  − 1 , [ J, J � ] = 0 . (2.3)<br><!-- End of picture text -->

Moreover, the two-forms _ω_ and _ω_ � are closed and — due to their duality property — also co-closed, and hence harmonic, i.e., ∆ _ω_ = ∆ _ω_ � = 0 with the Laplace operator ∆of ( _M_ 4 _, g_ ). As a consequence the associated almost complex structures are integrable [44], and hence furnish two commuting complex structures [28]. Note that by construction the Riemannian 

1Unlike in four-dimensional Lorentzian signature, the two Weyl representations in Euclidean signature are not related by complex conjugation. 

6 

metric _g_ is compatible and hence Hermitian with respect to both complex structures _J_ and _J_ �. 

In addition, contracting the spinors _ζ_ and _ζ_<sup>˜</sup> with the matrices _σ_<sup>_µ_</sup> — constructed from the Pauli matrices ( _⃗σ, −i_ **1** ) in the orthonormal frame bundle — yields a (complex) nowhere vanishing Killing vector field _K_ = _K_<sup>_µ_</sup> _∂µ_ that is anti-holomorphic with respect to both complex structures _J_ and _J_<sup>�</sup> [28] 



<!-- Start of picture text -->
K µ =  ζσ µ ζ � , LKg = 0 , J ( K ) = J � ( K ) =  −iK . (2.4)<br><!-- End of picture text -->

The real and imaginary part of the anti-holomorphic Killing vector field _K_ generate two isometries of the Riemannian manifold ( _M_ 4 _, g_ ). 

Let us further assume that [ _K, K_ ] = 0.<sup>2</sup> Then the Hermitian metric _g_ of the manifold _M_ 4 is locally described in terms of the holomorphic coordinates ( _z, w_ ) 



<!-- Start of picture text -->
d s 2 4 = Ω( z,  ¯ z )2 � (d w  +  h ( z,  ¯ z )d z )(d ¯ w  +  h ¯ ( z,  ¯ z )d¯ z ) +  c ( z,  ¯ z ) 2 d zdz ¯� . (2.5)<br><!-- End of picture text -->

Here, Ω( _z,_ ¯ _z_ ) and _c_ ( _z,_ ¯ _z_ ) are non-vanishing real analytic functions, and _h_ ( _z,_ ¯ _z_ ) is a complex analytic function. In these local coordinates the Killing vector field _K_ is proportional to _∂w_ ¯. Note that the holomorphic transition functions between the holomorphic coordinates ( _z_<sup>_′_</sup> _, w_<sup>_′_</sup> ) and ( _z, w_ ) of two open stets are given by ( _z_<sup>_′_</sup> _, w_<sup>_′_</sup> ) = ( _G_ ( _z_ ) _, w_ + _F_ ( _z_ )) with _G_ ( _z_ ) a biholomorphic function and _F_ ( _z_ ) a holomorphic function on the overlap of these open sets. 

For a _N_ = 1 supersymmetric gauge theory on the Riemannian manifold ( _M_ 4 _, g_ ) with two non-vanishing solutions _ζ_ and _ζ_<sup>�</sup> to eqs. (2.1) the supersymmetry variations _δζ_ = _ζQ_ and _δζ_ � = _ζ_<sup>�</sup> _Q_<sup>�</sup> encode the preserved supercharges obeying the supersymmetry algebra 



<!-- Start of picture text -->
� δζ, δζ �� = 2i δK , � δK, δζ � = � δK, δζ �� = 0 , δζ 2 =  δ ζ 2 � = 0 , (2.6)<br><!-- End of picture text -->

where _δK_ = _K_<sup>_µ_</sup> _Pµ_ denotes the variation with respect to the momentum operator _Pµ_ that generates translations along the _w_ -direction. 

In this work, we consider the four-dimensional manifold _Tτ_<sup>2</sup><sup>_×_(</sup><sup>_ε_</sup> 1<sup>_,ε_</sup> 2<sup>)</sup><sup>_D_2 with the Riemannian</sup> metric 



<!-- Start of picture text -->
d s 2 4 =  f ( θ )2 d θ 2 +  ℓ 2 sin2  θ  (d ϕ  +  ε 1 d x  +  ε 2 d y )2 +  β 2(d x  +  τ 1 d y )2 +  β 2 τ  2 2 d y 2 . (2.7)<br><!-- End of picture text -->

Here 0 _≤ θ ≤_<sup>_<u>π</u>_</sup> 2<sup>and0</sup><sup>_≤ϕ≤_2</sup><sup>_π_arepolarcoordinatesofthedisk</sup><sup>_D_2,whichisfiberedover</sup> the torus _Tτ_<sup>2parametrizedbythetwocircularcoordinates0</sup><sup>_≤x ≤_2</sup><sup>_π_,0</sup><sup>_≤y≤_2</sup><sup>_π_,</sup><sup>_f_(</sup><sup>_θ_)isa</sup> positive monotone increasing function with _f_ (0) = _ℓ_ , and the constants _τ_ 1, _β_ , _ℓ_ are real and positive, whereas the constants _ε_ 1 _, ε_ 2, _τ_ 1 are real. The complex variable _τ_ = _τ_ 1 + _τ_ 2 resides in the upper-half plane _H_ = _{τ ∈_ C _|_ Im( _τ_ ) _>_ 0 _}_ and becomes the complex structure modulus of the torus _Tτ_<sup>2.</sup> 

This geometry possesses the abelian isometry group U(1)<sup>3</sup> , which is generated by the mutually commuting Killing vectors _∂ϕ_ , _∂x_ , and _∂y_ . The isometry group U(1)<sup>3</sup> acts transitively on _Tτ_<sup>2</sup><sup>_×_(</sup><sup>_ε_</sup> 1<sup>_,ε_</sup> 2<sup>)</sup><sup>_D∗_2intermsofthepunctureddisk</sup><sup>_D∗_2</sup><sup>_≡D_2</sup><sup>_\ {θ_= 0</sup><sup>_}_fiberedoverthe</sup> 

> 2A non-vanishing commutator [ _K, K_ ] implies a non-trivial Lie algebra of Killing vector field, which then further constrains the geometry ( _M_ 4 _, g_ ). See ref. [28] for the discussion of these exceptional cases. 

7 

torus _Tτ_<sup>2.Thetwo-torus</sup><sup>_T_</sup> _τ,_<sup>2</sup> 0<sup>_⊂T_</sup> _τ_<sup>2</sup><sup>_×_(</sup><sup>_ε_</sup> 1<sup>_,ε_</sup> 2<sup>)</sup><sup>_D_2atthezerosection</sup><sup>_θ_= 0ofthefibrationisthe</sup> locus stabilized by the U(1) isometry subgroup generated by the Killing vector _∂ϕ_ . In the equivariant setting discussed in the following, the fixed locus _Tτ,_<sup>2</sup> 0<sup>becomesrelevantforthe</sup> insertion of _N_ = (0 _,_ 2) BPS surface defects. 

As in refs. [45, 46], we introduce local holomorphic coordinates ( _w, z_ ) upon setting 



<!-- Start of picture text -->
w = 2 1 π ( x  +  τy ) with τ =  τ 1 + i  τ 2 ,<br>(2.8)<br>z = e F ( θ )+i( ϕ + ε 1 x + ε 2 y ) with F ′ ( θ ) =  − f ( θ )<br>ℓ sin  θ ,<br><!-- End of picture text -->

where the function _F_ ( _θ_ ) is analytic for _θ ∈_ (0 _,_<sup>_<u>π</u>_</sup> 2<sup>)withalogarithmicsingularityat</sup><sup>_θ_=0.</sup> The disk _|z| ≤_ e<sup>_F_(</sup><sup>_π/_2)</sup> parametrized in terms of the holomorphic coordinate _z_ is fibered over the torus _Tτ_<sup>2of the holomorphic coordinate</sup><sup>_w_.The holomorphic coordinates (</sup><sup>_w, z_) enjoy the</sup> identification 



<!-- Start of picture text -->
( w, z )  ∼ � w  + 1 ,  e 2 π i ε 1 z � , ( w, z )  ∼ � w  +  τ,  e 2 π i ε 2 z � , (2.9)<br><!-- End of picture text -->

The parameters _ε_ 1 and _ε_ 2 determine the fibration and the Riemannian metric becomes 



<!-- Start of picture text -->
d s 2 4 = (2 πβ )2 � d w d ¯ w  +  c ( z,  ¯ z ) 2 d z d¯ z � with c ( z,  ¯ z ) = ℓ sin  θ (2.10)<br>2 πβ|z| .<br><!-- End of picture text -->

With respect to the orthonormal frame of one-forms given by the vier-bein _e_<sup>_a_</sup> , _a_ = 1 _,_ 2 _,_ 3 _,_ 4, defined by 



<!-- Start of picture text -->
e 1 + i e 2 = 2 πβ  d w , e 3 + i e 4 = 2 πβ c ( z,  ¯ z ) d z , (2.11)<br><!-- End of picture text -->

the non-vanishing spinorial solutions _ζ_ and _ζ_<sup>˜</sup> that solve the BPS equations (2.1) read [28] 



<!-- Start of picture text -->
ζ = 1 , ζ ˜ = 2 πβ . (2.12)<br>2 1 1<br>�0� �0�<br><!-- End of picture text -->

The stated spinors give rise to the self-dual and anti-self-dual two forms (2.2) 



<!-- Start of picture text -->
ω = i (2 πβ ) 2 � d w ∧ d ¯ w  +  c ( z,  ¯ z ) 2 d z ∧ d¯ z � ,<br>(2.13)<br>ω � = i (2 πβ ) 2 � d w ∧ d ¯ w − c ( z,  ¯ z ) 2 d z ∧ d¯ z � ,<br><!-- End of picture text -->

and the resulting commuting complex structures given by _J_ ( _∂w_ ) = i _∂w_ , _J_ ( _∂z_ ) = i _∂z_ and _J_ �( _∂w_ ) = i _∂w_ , _J_ �( _∂z_ ) = _−_ i _∂z_ . For more details on this space-time geometry and the discussion of the required background values of the auxiliary fields in the off-shell gravity multiplet we refer to refs. [28, 45, 46]. 

For the four-dimensional space-time geometry _Tτ_<sup>2</sup><sup>_×_(</sup><sup>_ε_</sup> 1<sup>_,ε_</sup> 2<sup>)</sup><sup>_D_2thesupersymmetryalge-</sup> bra (2.6) becomes explicitly in terms of the anti-holomorphic Killing vector _K_ = _∂w_ ¯ 



<!-- Start of picture text -->
� δζ, δζ �� = 2i δ∂w ¯ . (2.14)<br><!-- End of picture text -->

At the central torus _Tτ,_<sup>2</sup> 0<sup>at</sup><sup>_θ_=0thisalgebrarestrictstoatwo-dimensional</sup><sup>_N_=(0</sup><sup>_,_2)</sup> supersymmetry algebra. As a consequence supersymmetric observables in the space-time 

8 

background _Tτ_<sup>2</sup><sup>_×_(</sup><sup>_ε_</sup> 1<sup>_,ε_</sup> 2<sup>)</sup><sup>_D_2 are realized by coupling two-dimensional</sup><sup>_N_= (0</sup><sup>_,_2) supersymmetric</sup> quantum field theories to the four-dimensional bulk theory at the central torus _Tτ,_<sup>2</sup> 0<sup>,atleast</sup> at computational level. Contrary to Wilson line observables in three-dimensional _N_ = 2 supersymmetric gauge theories, such two-dimensional _N_ = (0 _,_ 2) supersymmetric quantum field theories cannot be described in terms of the dynamics of the four-dimensional bulk fields. At the space-time boundary _T_<sup>3</sup> = _∂_ � _Tτ_<sup>2</sup><sup>_×_(</sup><sup>_ε_</sup> 1<sup>_,ε_</sup> 2<sup>)</sup><sup>_D_2�</sup> at _θ_ = _<u>π</u>_ 2<sup>,thealgebra(2.14)is</sup> complex and hence cannot realize the real three-dimensional _N_ = 1 supersymmetry algebra. As a consequence the theory restricted to the space-time boundary _T_<sup>3</sup> cannot be viewed as a three-dimensional _N_ = 1 supersymmetric quantum field theory. This again differs form the three-dimensional _N_ = 2 quantum field theories on the space-time geometry _S_<sup>1</sup> _× D_<sup>2</sup> with boundary _T_<sup>2</sup> = _∂_ ( _S_<sup>1</sup> _× D_<sup>2</sup> ) discussed in ref. [11,47], where the three-dimensional bulk theory restricted to the boundary _T_<sup>2</sup> enjoys a description in terms of two-dimensional _N_ = (0 _,_ 2) quantum field theories. 

Let us present another point of view on the preserved supersymmetry and boundary conditions, starting from flat space and appealing to the holomorphic twist. The _N_ = 1 supersymmetry algebra in four dimensions reads 



<!-- Start of picture text -->
{Qα, Q ¯ α  ˙ }  = 2 σα µ  ˙ α Pµ ,<br><!-- End of picture text -->

with all other brackets vanishing. Imposing boundary conditions implies to choose a subalgebra of the supersymmetry algebra that does not involve translations perpendicular to the boundary. If one wants all 3 momenta to be part of the chosen supersymmetry algebra, or, in other words, full three-dimensional Lorentz symmetry, then one is automatically led to preserving three-dimensional _N_ = 1 supersymmetry at the boundary. 

This is not the kind of boundary condition we want to consider in this paper, as seen above in terms of the preserved supersymmetries of the background and surface defects. 

From the flat space point of view, one may want to discuss this by twisting holomorphically. This is the only possible twist in four dimensional minimal supersymmetry, see ref. [48] for a systematic discussion of twists. Twisting implies to pick a supercharge _Qh_ that squares to 0, and to take cohomology with respect to that supercharge. Choosing an adapted complex structure with coordinates _w, z_ , the anti-holomorphic translations become _Qh_ exact, i.e., 



<!-- Start of picture text -->
Q 2 h = 0 , {Qh, Gw  ¯ }  = 2i Pw  ¯ , {Qh, Gz ¯ }  = 2i Pz ¯ .<br><!-- End of picture text -->

Passing to cohomology makes anti-holomorphic derivatives exact. The choice of a threedimensional _N_ = 1 subalgebra, and with it a boundary condition preserving that symmetry is not compatible with the holomorphic twist, as three-dimensional _N_ = 1 does not allow for a holomorphic twist. 

To formulate a subalgebra that does not contain the momentum transverse to the boundary and in addition is compatible with a holomorphic twist, we are thus led to consider 



<!-- Start of picture text -->
Q 2 h = 0 , {Qh, Gw  ¯ }  = 2i Pw  ¯ .<br><!-- End of picture text -->

Note that this boundary condition no longer exhibits the full three-dimensional Poincare symmetry. However, matching _Qh_ with _δζ_ and _Gw_ ¯ with _δζ_ ˜, this is exactly the form of the 

9 

supersymmetry algebra (2.14). From this point of view, it is an algebra singled out by compatibility of the supersymmetric space-time with boundary with a holomorphic twist. The algebra (2.14) arising from the curved background thus expresses the compatibility of the holomorphic twist with the chosen background geometry. 

## **2.2** _N_ = (0 _,_ 2) **BPS Surface Defects** 

In this section we probe the four-dimensional supersymmetric _N_ = 1 gauge theory on the compact four-dimensional geometry _Tτ_<sup>2</sup><sup>_×ε_</sup> 1<sup>_,ε_</sup> 2<sup>_D_2 with two-dimensional</sup><sup>_N_= (0</sup><sup>_,_2) BPS surface</sup> defects extending over the two-dimensional torus _Tτ_<sup>2alongthecenterofthedisk</sup><sup>_D_2.Hence,</sup> such defects are invariant with respect to the U(1) isometry subgroup generated by the Killing vector _∂ϕ_ of the four-dimensional metric (2.7). This allows us to define equivariant indices of the degrees of freedom of such two-dimensional _N_ = (0 _,_ 2) BPS surface that are localized at the center of the disk _D_<sup>2</sup> with respect to this unbroken isometry group. 

The _N_ = (0 _,_ 2) BPS surface defects are extended BPS observables of the four-dimensional _N_ = 1 gauge theory that preserve _N_ = (0 _,_ 2) supersymmetry, and their worldvolume degrees of freedom couple to the four-dimensional gauge theory [49, 50]. For surface defects that respect the flavor symmetry group _GF_ of the four-dimensional gauge theory, the flavor symmetry group _GF_ is inherited by the defect as well. Furthermore, the gauge group _G_ occurs as an additional flavor symmetry of defect degrees of freedom along the defect. 

We engineer a large class of _N_ = (0 _,_ 2) BPS surface defects by assigning degrees of freedom to the worldvolume theory, which come in two-dimensional _N_ = (0 _,_ 2) multiplets transforming in representations with respect to the preserved symmetry group _T × TF_ , the maximal torus of _G × GF_ . The corresponding flavor symmetry backgrounds along surface defects are: 



<!-- Start of picture text -->
µi = ai − τ ai , i  = 1 , . . . , r , νj = Aj − τ Aj , j = 1 , . . . , rF . (2.15)<br>� β � α � β � α<br><!-- End of picture text -->

Here the holonomies are computed over the one cycles ( _α, β_ ) generating _H_ 1( _Tτ_<sup>2</sup><sup>_,_Z).Moreover,</sup> _r_ = rank( _T_ ) and _rF_ = rank( _TF_ ), and _a_ = ( _a_ 1 _, . . . , ar_ ) and _A_ = ( _A_ 1 _, . . . , ArF_ ) are the flat background connection one-forms of the respective torus bundles _T_ and _TF_ . By construction the holonomies take values in the Jacobian _J_ ( _Tτ_<sup>2) =</sup><sup>_H_</sup> _∂_<sup>0</sup> ¯<sup>_,_1(</sup><sup>_T_</sup> _τ_<sup>2)</sup><sup>_/H_1(</sup><sup>_T_</sup> _τ_<sup>2</sup><sup>_,_Z)</sup> of the torus _Tτ_<sup>2.TheJacobian</sup><sup>_J_(</sup><sup>_T_</sup> _τ_<sup>2)isisomorphictotheellipticcurve</sup><sup>_Eq_</sup> _τ_<sup>[51]</sup> 



<!-- Start of picture text -->
J  ( Tτ 2)  ≃ Eq τ = C ∗/q τ Z , qτ = e 2 π i τ . (2.16)<br><!-- End of picture text -->

Altogether, the moduli space of the flat _T × TF_ -bundles over the torus _Tτ_<sup>2isthe(</sup><sup>_r_+</sup><sup>_rF_)-</sup> dimensional abelian variety _M_ flat _,T_ 2 _τ_<sup>givenbythe(</sup><sup>_r_+</sup><sup>_rF_)-foldCartesianproductofelliptic</sup> curves 



<!-- Start of picture text -->
M flat ,T  2 τ = r× + rF Eqτ , (2.17)<br>k =1<br><!-- End of picture text -->

which is parametrized by the ( _r_ + _rF_ )-tuple of holonomies 



<!-- Start of picture text -->
( µ 1 , . . . , µr, ν 1 , . . . , νrF  )  ∈M flat ,T  2 τ . (2.18)<br><!-- End of picture text -->

10 

The elliptic genus of _N_ = (0 _,_ 2) BPS surface defects is given by the index [50, 52–54] 



<!-- Start of picture text -->
I 2d (0 , 2) ( y ;  qτ ) = Tr H ( − 1) F qτ HL q ¯ τ HR y P , (2.19)<br><!-- End of picture text -->

with the fermion number operator _F_ , the left- and right-moving Hamiltonians _HL_ and _HR_ , and with the trace over the Hilbert space _H_ of the surface defect states. The index is refined by the fugacities _y_ of the global symmetries that are generated by the operators _P_ commuting with the _N_ = (0 _,_ 2) supercharges. Note that the elliptic genus depends only holomorphically on the complex structure modulus _qτ_ of the worldvolume torus _Tτ_<sup>2becausetheright-moving</sup> modes cancel due to the two right-moving supercharges and the insertion of ( _−_ )<sup>_F_</sup> . 

For the discussed surface defects preserving the flavor symmetries _T × TF_ , the elliptic genus depends on the fugacities 



<!-- Start of picture text -->
si = e 2 π i µi , i  = 1 , . . . , r , fj = e 2 π i νj , j = 1 , . . . , rF . (2.20)<br><!-- End of picture text -->

Geometrically, the index _I_ 2d<sup>(0</sup><sup>_,_2)</sup> ( _s, f_ ; _qτ_ ) is a global meromorphic section of a line bundle _L_ over the moduli space _M_ flat _,T_ 2 _τ_<sup>.</sup> As the moduli space _M_ flat _,T_ 2 _τ_<sup>isanabelianvariety,the</sup> meromorphic section becomes a rational function of theta functions of the abelian variety, which — due to expression (2.17) — factorizes further into a rational term of theta functions of the elliptic curve _Eqτ_ 3 



<!-- Start of picture text -->
+ ∞<br>θ ( y ;  qτ ) = � y ;  qτ � ∞ � y − 1 qτ ;  qτ � ∞ = � (1  − yqτ n ) �1  − y − 1 qτ n +1 � , (2.21)<br>n =0<br><!-- End of picture text -->

with the transformation behavior 



<!-- Start of picture text -->
− 2 1 k ( k− 1)<br>θ ( qτ ky ;  qτ ) = ( −y ) −kq τ θ ( y ;  qτ ) , (2.22)<br><!-- End of picture text -->

_βj_ where the argument _y_ =<sup>�</sup> _i,j_<sup>_s_</sup> _i_<sup>_αif_</sup> _j_ is given in terms of the fugacities _si_ and _fj_ and the flavor charges _αi, βj ∈_ Z, which are determined by the _G × GF_ representations of the _N_ = (0 _,_ 2) worldvolume multiplets. While the index _I_<sup>(0</sup><sup>_,_2)</sup> 2d ( _s, f_ ; _qτ_ ) depends holomorphically on the moduli _µi_ and _νj_ of the flat _T × TF_ -bundle, the topological data of the line bundle _L_ is characterized by its first Chern class _c_ 1( _L_ ), which in turn determines the ’t Hooft anomaly of the flavor symmetries of the two-dimensional worldvolume theory of the BPS surface defect. 

Let us illustrate the Witten index of BPS _N_ = (0 _,_ 2) surface defects explicitly with a few representative examples: 

> 3Another definition of Theta function widely used in the literature is _θ_ ( _y_ ; _qτ_ ) = ( _y_ 1 _/_ 2 _− y−_ 1 _/_ 2)<sup>�</sup><sup>_∞_</sup> _i_ =1<sup>(1</sup><sup>_−_</sup> _yqτ_<sup>_i_)(1</sup><sup>_−y−_1</sup><sup>_q_</sup> _τ_<sup>_i_).Inthispaperwewillstickto(2.21).Bothcanberegardedastheuniquesectionof</sup><sup>_O_(0</sup><sup>_E_)</sup> on _Eqτ_ and the discussions in this paper apply to both conventions. 

11 

**Free** _N_ = (0 _,_ 2) **Chiral Multiplet:** A two-dimensional _N_ = (0 _,_ 2) chiral multiplet consists of a free complex scalar field _ϕ_ and a right-moving free chiral fermion _ψR_ . Let us assume that the chiral multiplet carries a charge _u_ with respect to a global U(1) flavor symmetry. For a flavor background connection _a_ with holonomy _µ_ , the elliptic genus of such a chiral multiplet reads [54]<sup>4</sup> 



<!-- Start of picture text -->
s u/ 2<br>I 2d chiral ,u ( s ;  qτ ) = , (2.23)<br>qτ 1 / 12 θ ( s u ;  qτ )<br><!-- End of picture text -->

in terms of the fugacity _s_ = e<sup>2</sup><sup>_π_i</sup><sup>_µ_</sup> . Under large gauge transformations of the flavor background fields 



<!-- Start of picture text -->
s �→ qτ k s with k ∈ Z , (2.24)<br><!-- End of picture text -->

the Witten index transforms as 



<!-- Start of picture text -->
( uk ) 2<br>I 2d chiral ,u ( s ;  qτ )  �→ ( −s ) u 2 kq τ 2 I 2d chiral ,u ( s ;  qτ ) . (2.25)<br><!-- End of picture text -->

This transformation behavior reflects that the elliptic genus of this free _N_ = (0 _,_ 2) chiral field is a meromorphic section of a line bundle _L_ chiral over _M_ flat _,T_ 2 _τ_<sup>=</sup><sup>_Eqτ_withfirstChernclass</sup> 



<!-- Start of picture text -->
c 1( L chiral) =  −u 2 [ F ] , (2.26)<br><!-- End of picture text -->

where [ _F_ ] is the (positive) two-form cohomology class generating _H_<sup>2</sup> ( _Eqτ ,_ Z). The coefficient of the first Chern class of the bundle _L_ chiral is determined ’t Hooft anomaly of the U(1) global symmetry, which is encoded in the four-form anomaly polynomial of the two-dimensional chiral field theory in terms of the second Chern class of the background field strength _F_ U(1) of the global U(1) symmetry, i.e., 



<!-- Start of picture text -->
I (4)<br>chiral =  −u 2 ch2( F U(1)) . (2.27)<br><!-- End of picture text -->

**Free** _N_ = (0 _,_ 2) **Fermi Multiplet:** The on-shell degrees of freedom of a two-dimensional free _N_ = (0 _,_ 2) fermi multiplet arise from a left-moving free chiral fermion _ψL_ . Let us assume that the fermion _ψL_ has charge _v_ with respect to a global U(1) flavor symmetry. With the flavor background connection _a_ and the associated fugacity _s_ , the elliptic genus of this fermi multiplet with periodic left moving spin structure is given by [54] 



<!-- Start of picture text -->
τ θ ( s v ; qτ )<br>I 2d fermi ,v ( s ;  qτ ) = q 1 / 12 . (2.28)<br>s v/ 2<br><!-- End of picture text -->

For large gauge transformations (2.24) of the flavor background the elliptic genus transforms as 



<!-- Start of picture text -->
− ( vk )2<br>I 2d fermi ,v ( s ;  qτ )  �→ ( −s ) −v 2 kq τ 2 I 2d fermi ,v ( s ;  qτ ) , (2.29)<br><!-- End of picture text -->

such that _I_ 2d<sup>fermi</sup> _,v_<sup>(</sup><sup>_s_;</sup><sup>_qτ_)isameromorphicsectionofalinebundle</sup><sup>_L_fermiover</sup><sup>_M_flat</sup><sup>_,T_2</sup> _τ_<sup>=</sup><sup>_Eqτ_</sup> with first Chern class 



<!-- Start of picture text -->
c 1( L fermi) =  v 2 [ F ] , (2.30)<br><!-- End of picture text -->

> 4Ref. [54] uses another quantization scheme, in which the two left-moving vacua have flavor charges _±_ _<u>u</u>_ 2<sup>.</sup> 

12 

with the (positive) generator [ _F_ ] of _H_<sup>2</sup> ( _Eqτ ,_ Z). The first Chern class is again determined by the ’t Hooft anomaly of the global U(1) symmetry in terms of the four-form anomaly polynomial 



<!-- Start of picture text -->
I (4)<br>fermi =  v 2 ch2( F U(1)) , (2.31)<br><!-- End of picture text -->

with the background field strength _F_ U(1). 

**Free** _N_ = (0 _,_ 2) **Chiral and Fermi multiplets:** Generalizing the first two examples, we finally consider a _N_ = (0 _,_ 2) surface defect with an unbroken U(1)<sup>_K_</sup> flavor symmetry that is described by _nc_ free _N_ = (0 _,_ 2) chiral multiplets and _nf_ free _N_ = (0 _,_ 2) fermi multiplets (with periodic left moving spin structure). The chiral and fermi multiplets carry the U(1)<sup>_K_</sup> flavor charges _uα,i_ with the index _α_ = 1 _, . . . , nc_ , and _vβ,i_ with the index _β_ = 1 _, . . . , nf_ and with the common flavor charge index _i_ = 1 _, . . . , K_ . The elliptic genus of this surface defect reads 



<!-- Start of picture text -->
I 2d nc,nf ( s ;  qτ ) =  qτnf 12  −nc · � i =1 K ��� αnnβc = f =11 ss uivi β,iα,i// 22 � · �� nαnβc =1 f =1 θθ (( ss u 1 v 1 α,β, 11 ·· . . . . . . · · s svKKuβ,Kα,K ;;  q qττ )) , (2.32)<br><!-- End of picture text -->

where _si_ = e<sup>2</sup><sup>_π_i</sup><sup>_µi_</sup> , _i_ = 1 _, . . . K_ , are the flavor fugacities. For a large gauge transformation of the U(1)<sup>_K_</sup> flavor background of the form 



<!-- Start of picture text -->
si �→ qτ kisi for ki ∈ Z , i  = 1 , . . . , K , (2.33)<br><!-- End of picture text -->

the elliptic genus transforms as 



<!-- Start of picture text -->
1 2 − 1 2<br>I 2d nc,nf ( s ;  qτ )  �→ ( − 1)� i,α uα,i +� i,β vβ,i qτ 2 � α ( � i uα,iki ) 2 � β ( � i vβ,iki )<br>K<br>· � sj− � α,i uα,iuα,j ki +� β,i vβ,ivβ,j ki I 2d nc,nf ( s ;  qτ ) . (2.34)<br>j =1<br><!-- End of picture text -->

Thus, the elliptic genus _I_ 2d _nc,nf_ is a meromorphic section of a line bundle _Lnc,nf_ over _M_ flat _,T_ 2 _τ_<sup>=</sup> _Eqτ × . . . × Eqτ_ with the first Chern class 



<!-- Start of picture text -->
K nf<br>c 1( Lnc,nf ) =  − � � uα,iuα,j − � vβ,ivβ,j [ Fij ] , (2.35)<br>i,j =1 � αn =1 c β =1 �<br><!-- End of picture text -->

with the cohomology classes [ _Fij_ ] _∈ H_<sup>2</sup> ( _M_ flat _,T_ 2 _τ_<sup>_,_Z)representedbythetwo-forms</sup><sup>_Fij_=</sup> <u>1</u> 2 Im _τ_<sup>(</sup><sup>_µi ∧µ_¯</sup><sup>_j_+</sup><sup>_µj∧µ_¯</sup><sup>_i_)intermsoftheholomorphiccoordinates(</sup><sup>_µ_1</sup><sup>_, . . . , µK_)</sup><sup>_∈M_flat</sup><sup>_,T_2</sup> _τ_<sup>.</sup> Note that the first Chern class of line bundle _Lnc,nf_ of the elliptic genus again directly relates to the ’t Hooft anomaly, which for the U(1)<sup>_K_</sup> global symmetries is encoded in the four-form anomaly polynomial 



<!-- Start of picture text -->
K nf<br>In (4) c,nf =  − 1 2 � � uα,iuα,j − � vβ,ivβ,j c1( F U(1) i ) c1( F U(1) j ) , (2.36)<br>i,j =1 � αn =1 c β =1 �<br><!-- End of picture text -->

13 

in terms of the first Chern classes of the background field strengths _F_ U(1) _i_ , _i_ = 1 _, . . . , K_ , of the global U(1) symmetry factors. The coefficients of<sup><u>1</u></sup> 2<sup>c1(</sup><sup>_F_U(1)</sup><sup>_i_) c1(</sup><sup>_F_U(1)</sup><sup>_i_)</sup><sup>_≡_ch2(</sup><sup>_F_U(1)</sup><sup>_i_)</sup> determine the U(1) _i_ –U(1) _i_ ’t Hooft anomaly, while the coefficients c1( _F_ U(1) _i_ ) c1( _F_ U(1) _j_ ) for _i̸_ = _j_ realize the mixed U(1) _i_ –U(1) _j_ ’t Hooft anomalies. 

These examples illustrate that the ’t Hooft anomaly of the global symmetries of the _N_ = (0 _,_ 2) surface defects determines the topological data of a line bundle _L_ that is associated to the refined elliptic genus. However, the line bundle _L_ and hence the elliptic genus itself contains more information than just its topological data, as the line bundle _L_ depends continuously on the moduli of flat background connections (2.17) without altering the Chern class of the line bundle _L_ . As detailed in ref. [55], the relationship between the first Chern class _c_ 1( _L_ ) of the line bundle _L_ and the degree two anomaly polynomial of the corresponding triangular one-loop Feynman diagrams is established with the Atiyah–Singer family index theorem. 

## **2.3 Vortex Strings in Four-Dimensional** _N_ = 1 **Gauge Theory** 

_N_ = (0 _,_ 2) vortex strings furnish a specific type of _N_ = (0 _,_ 2) BPS surface defects. Unlike general _N_ = (0 _,_ 2) BPS surface defects, the field content of the vortex string relates to the dynamics of the bulk gauge theory, which in our case is a _N_ = 1 gauge theory with gauge group _G_ . Vortex strings are topological non-trivial solutions in the Higgs branch that are characterized by the non-trivial holonomy of the four-dimensional gauge group _G_ upon encircling the vortex string [56,57]. As a consequence the existence of vortex strings requires that the compact gauge group _G_ is not semi-simple but contains abelian U(1) factors. 

For the four-dimensional _N_ = 1 gauge theory on the geometry _Tτ_<sup>2</sup><sup>_×ε_</sup> 1<sup>_,ε_</sup> 2<sup>_D_2,a</sup><sup>_N_= (0</sup><sup>_,_2)</sup> BPS vortex string extends along the two-dimensional torus _Tτ_<sup>2atthecenterofthedisk</sup><sup>_D_2.</sup> The partition function _Z_ 4d of the vortex string coupled to the bulk gauge theory is given in terms of the index [36, 37] 



<!-- Start of picture text -->
Z 4d( y, q ) = Tr H ( − 1) F y P q J 3+ R/ 2 , (2.37)<br><!-- End of picture text -->

where _F_ is the fermion number operator, _P_ are the symmetry generators commuting with the preserved supercharges together with their associated fugacities _y_ . For the background geometry _Tτ_<sup>2</sup><sup>_×ε_</sup> 1<sup>_,ε_</sup> 2<sup>_D_2theoperator</sup><sup>_J_3+</sup><sup>_<u>R</u>_</sup> 2<sup>withthefugacity</sup><sup>_q_=e2</sup><sup>_π_i(</sup><sup>_ε_2</sup><sup>_−τε_1)commuteswith</sup> the unbroken supercharges as well [36, 37, 58], where _R_ is the U(1) _R_ symmetry generator and _J_ 3 the generator for rotations of the disk _D_ . From the perspective of the vortex string, the operator _J_ 3 +<sup>_<u>R</u>_</sup> 2<sup>withthefugacity</sup><sup>_q_isaflavorsymmetry,astheworldvolumeofthevortex</sup> string preserves the U(1) _R_ symmetry and is the fixed-point locus with respect to rotations of the disk _D_ . 

The trace is taken over the Hilbert space _H_ , which describes the states of the fourdimensional _N_ = 1 gauge theory in the presence of vortex strings. The holonomies characterizing the vortex strings are measured by the dual topological symmetries with the fugacities 



<!-- Start of picture text -->
Qa = e −ζa +2 π i ϑa , (2.38)<br><!-- End of picture text -->

14 

|Multiplet|Multiplicity|U(1)-Charge|U_R_(1)-Charge|U(1)<sup>_n_+1+</sup><sup>_a_</sup>-Flavor Charges|
|---|---|---|---|---|
|U(1)-vector|1|0|0|0|
|chiral _ϕ_<sup>_I_</sup>|_I_ = 1_, . . . , n_+ 1|+1|q_ϕ_|_fI_|
|chiral _φ_<sup>_i_</sup>|_i_= 1_, . . . , a_|_−li <_0|q_i_|_fn_+_i_|



Table 2.1: The spectrum of the four-dimensional _N_ = 1 abelian gauge theories of type _T_ . The chiral fields have flavor charges _fα_ = ( _fI, fi_ + _n_ +1) with respect to the classical U(1)<sup>_n_+1+</sup><sup>_a_</sup> -flavor symmetry, which take values in the lattice _fα ∈_ Z<sup>_n_+1+</sup><sup>_a_</sup> , _α_ = 1 _, . . . , n_ + _a_ + 1. 

in terms of the _ϑa_ (= � _T_<sup>2</sup><sup>_B_)-anglesandtheFayet–Iliopoulosparameters</sup><sup>_ζa_foreachU(1)-</sup> factor of the gauge group _G_ . As a consequence the partition function _Z_ 4d decomposes as 



<!-- Start of picture text -->
Z 4d( Q, q, y ) =  Z 4d per( q, y ) Z 4d np( Q, q, y ) , (2.39)<br><!-- End of picture text -->

where _Z_ 4d<sup>per(</sup><sup>_q, y_) denotes the perturbative contributions to the index, which is independent of</sup> the multi-index fugacities _Q_ of the dual topological symmetries. Instead, it depends only on the fugacities _y_ of the remaining symmetries, which also includes the fugacity _qτ_ attributed to the translations along isometries of the torus _Tτ_<sup>2.Thecontribution</sup><sup>_Z_</sup> 4d<sup>np(</sup><sup>_Q, q, y_)capturesthe</sup> non-perturbative field configurations of the _N_ = (0 _,_ 2) BPS vortex strings and decomposes into topological sectors according to 



<!-- Start of picture text -->
Z 4d np( Q, q, y ) = � Q d Z vor ,d ( q, y ) , (2.40)<br>d≥ 0<br><!-- End of picture text -->

where the individual topological sectors are graded by the fugacities _Q_ and where the sum runs over the multi-index _d_ with non-negative entries. In the remainder of this work, we focus on the computation and the analysis of the non-perturbative contributions _Z_ vor _,d_ ( _q, y_ ) for certain classes of four-dimensional _N_ = 1 abelian gauge theories. 

## **2.4 The** _N_ = (0 _,_ 2) **BPS Vortex Moduli Space** 

We consider the four-dimensional _N_ = 1 U(1) gauge theories _T_ given by the spectrum listed in Table 2.1. These gauge theories are consistent for 



<!-- Start of picture text -->
a<br>κ G = 0 with κ G =  n  + 1  − � li 3 , (2.41)<br>i =1<br><!-- End of picture text -->

as then there is no four-dimensional triangular U(1)-gauge anomaly. In addition, we require that the global U(1) _R_ -symmetry of the gauge theory _T_ is free of anomalies as well. The triangular diagram of the U(1) _R_ -current is determined by the gauge-charged Weyl fermions in the chiral multiplets, and hence the vanishing of the mixed U(1) _R_ –U(1)-gauge anomaly yields the condition 



<!-- Start of picture text -->
a<br>κ R = 0 with κ R = ( n  + 1)(q ϕ − 1) + � li 2(q i − 1) , (2.42)<br>i =0<br><!-- End of picture text -->

15 

where the shift of the R-charges reflects the difference between the R-charge of the chiral multiplet and the R-charge of the Weyl fermion within this multiplet. 

Part of the classical U(1)<sup>_n_+1+</sup><sup>_a_</sup> -flavor symmetry is not entirely preserved at the quantum level, but instead suffers an Adler–Bell–Jackiw anomaly determined by the triangular diagram with the U(1)-flavor currents coupling to two U(1)-gauge bosons. Hence, the anomaly free subgroups of the U(1)<sup>_n_+1+</sup><sup>_a_</sup> -flavor symmetry are determined by the kernel of the 1 _×_ ( _n_ + _a_ +1)matrix ( _f_ 1 _,s_ + _. . . fn_ +1 _,s_ + _l_ 1<sup>2</sup><sup>_fn_+2</sup><sup>_,s_+</sup><sup>_. . ._+</sup><sup>_l_</sup> _a_<sup>2</sup><sup>_fn_+</sup><sup>_a_+1</sup><sup>_,s_)</sup> _s_ =1 _,...,n_ + _a_ +1<sup>ofrankone,whichyieldsa</sup> non-anomalous subgroup U(1)<sup>_n_+</sup><sup>_a_</sup> of the classical U(1)<sup>_n_+1+</sup><sup>_a_</sup> -flavor symmetry group. 

For unbroken flavor symmetries and hence in the absence of a superpotential, the scalar potential is minimized semi-classically by the D-term equation 



<!-- Start of picture text -->
n +1 a<br>� |ϕ I | 2 − � li|φ i | 2 =  ζ . (2.43)<br>I =1 i =1<br><!-- End of picture text -->

For the Fayet–Iliopoulos parameter _ζ >_ 0 the theory possesses the semi-classical Higgs branch _XH_ given by the total space Tot( _E →_ P<sup>_n_</sup> ) of the vector bundle _E_ = _O_ ( _−l_ 1) _⊕ . . . ⊕O_ ( _−la_ ) over the complex projective space P<sup>_n_</sup> , which arises form the symplectic quotient 



<!-- Start of picture text -->
a<br>XH = Tot( E → P n ) ≃ � |ϕ I | 2 − � li|φ i | 2 − ζ = 0 U(1) for ζ >  0 , (2.44)<br>� nI =1+1 i =1 ��<br><!-- End of picture text -->

where the projective and fiber coordinates are the complex scalar fields _ϕ_<sup>_I_</sup> and _φ_<sup>_i_</sup> of the chiral multiplets, respectively. 

Note that the symplectic quotient (2.44) of the Higgs branch _XH_ is independent of the R-charge assignments of the chiral multiplets of the gauge theory _T_ as given in Table 2.1. Nevertheless, the index (2.37) of the gauge theory _T_ does explicitly depend on these R-charges, which is consistent with an appropriate enumerative interpretation. Namely, including the effect of the R-charges, there are at least two kinds of (sub-)bundles of _E_ that occur in the total space of the Higgs branch _XH_ = Tot( _E →_ P<sup>_n_</sup> ). Assuming vanishing R-charges q _ϕ_ = 0 of the chiral multiplets _ϕ_<sup>_I_</sup> , the chiral multiplets _φ_<sup>_i_</sup> with vanishing R-charge q _i_ parametrize ordinary line bundles _O_ ( _−li_ ) over the base P<sup>_n_</sup> , while chiral multiplets _φ_<sup>_j_</sup> with R-charge q _j_ = 2 realize super-line bundles Π _O_ ( _−lj_ ) over the base P<sup>_n_</sup> [59]. The super-line bundles Π _O_ ( _−lj_ ) indicate that the gauge theory _T_ comes with a non-vanishing _N_ = 1 superpotential [38] 



<!-- Start of picture text -->
( lj )<br>W = � φ j Gj . (2.45)<br>{j| q j =2 }<br><!-- End of picture text -->

( _lj_ ) Here _Gj_ are generic holomorphic functions with U(1)-gauge charge _lj_ of the chiral fields _ϕ_<sup>_I_</sup> and _φ_<sup>_i_</sup> that have vanishing R-charges. As a consequence, the low energy effective Higgs branch _XH_<sup>effisingeneralnotgivenbythesymplecticquotient</sup><sup>_XH_alone,butratherbythe</sup> intersection of the symplectic quotient _XH_ with the critical locus of the superpotential _W_ ,<sup>5</sup> 

> 5Depending on the spectrum of the gauge theory _T_ , even for generic choices of the functions _G_<sup>(</sup> _j_<sup>_lj_)</sup> the effective Higgs branch _XH_<sup>effmaynotbeasmoothmanifoldororbifold.Thenthedescribedsemi-classical</sup> analysis for the effective Higgs branch _XH_<sup>effbecomesinsufficient.</sup> 

16 

## i.e., 



<!-- Start of picture text -->
XH eff =  XH ∩{dW = 0 } . (2.46)<br><!-- End of picture text -->

It is really the geometry of the low-energy effective Higgs branch _XH_<sup>eff—arisingforgeneric</sup> ( _lj_ ) functions _GJ_ —- for which the index (2.37) — sensitive to the R-charges of the theory _T_ — encodes enumerative information. Note that for a non-vanishing superpotential _W_ it is necessary to choose the boundary conditions of the four-dimensional _N_ = 1 chiral multiplets along the three-dimensional space-time boundary _T_<sup>3</sup> = _∂_ ( _Tτ_<sup>2</sup><sup>_×ϵ_</sup> 1<sup>_,ϵ_</sup> 2<sup>_D_2)suchthat</sup> the superpotential terms at the boundary respect the supersymmetries (2.14). For the gauge theory _T_ this can for instance be achieved by imposing Dirichlet boundary conditions on those chiral fields _φ_<sup>_j_</sup> with R-charge q _j_ = 2. 

For the four-dimensional _N_ = 1 gauge theories _T_ we want to determine the vortex partition function _Z_ 4d<sup>np(</sup><sup>_Q, q, qτ, y_),where</sup><sup>_Q_,</sup><sup>_q_,</sup><sup>_qτ_,and</sup><sup>_y_arethefugacitiesofthedualtopological</sup> symmetry of the U(1)-gauge symmetry, of the generator _J_ 3 +<sup>_<u>R</u>_</sup> 2<sup>,oftheisometriesofthe</sup> torus _Tτ_<sup>2,andoftheflavorsymmetryU(1)</sup><sup>_n_+1+</sup><sup>_a_,respectively.Weexplicitlyillustratethe</sup> computation of _Z_ 4d<sup>np(</sup><sup>_Q, q, qτ, y_)forthecanonicalgaugetheory</sup><sup>_T_canthatisdefinedbythe</sup> representations of the classical theory 



<!-- Start of picture text -->
q ϕ = 0 , q i = 2 , li = 1 for i  = 1 , . . . , n  + 1 with a  =  n  + 1 ,<br>(2.47)<br>fα,s =  δα,s with α, s ∈{ 1 , . . .  2 n  + 2 } ,<br><!-- End of picture text -->

and — for the Fayet–Iliopoulos parameter _ζ >_ 0 — gives rise to the Higgs branch 



<!-- Start of picture text -->
XH = Tot( O ( − 1) ⊕ ( n +1) → P n ) . (2.48)<br><!-- End of picture text -->

Note that the charge assignments (2.47) fulfill the anomaly cancellation conditions (2.41) and (2.42). 

Vortex solutions arise in the Higgs branch _XH_ only if the expectation values of the negatively charged scalar field _φ_<sup>_i_</sup> vanish [60]. Hence, we can consider the reduced Higgs branch _XH,_ red _≃_ P<sup>_n_</sup> defined as the zero section of the bundle _O_ ( _−_ 1)<sup>_⊕_(</sup><sup>_n_+1)</sup> over P<sup>_n_</sup> . For a particular point on the reduced Higgs branch _XH,_ red, the moduli space _M_ vor _,d_ of _N_ = (0 _,_ 2) BPS vortex configurations of degree _d_ is realized by a complex _d_ ( _n_ +1)-dimensional K¨ahler manifold [61]. 

Let us parametrize the two-dimensional transverse directions of the _N_ = (0 _,_ 2) BPS vortex configurations in terms of the holomorphic coordinate _z_ . A degree _d_ vortex is then described by a field configuration of the scalar fields _ϕ_<sup>_I_</sup> in the transverse direction that is given by the degree _d_ holomorphic map _ϕ_ : C _→_ C<sup>_n_+1</sup> of the form [38] 



<!-- Start of picture text -->
ϕ ( z ) =  ϕ 0 +  ϕ 1 z  +  . . .  +  ϕdz d with ϕd̸ = 0 . (2.49)<br><!-- End of picture text -->

For large values of _z_ the vortex configuration approaches the vacuum of the Higgs branch. Hence, _ϕd_ describes a projective point in the Higgs branch, i.e., 



<!-- Start of picture text -->
ϕd ∈ XH, red ≃ P n . (2.50)<br><!-- End of picture text -->

Upon compactifiying the complex plane C parametrized by _z_ to the one-dimensional complex projective space P<sup>1</sup> , the moduli space _M_ vor _,d_ of BPS vortex solutions enjoys the algebraic 

17 

description in terms of the moduli space of flags of holomorphic bundles over P<sup>1</sup> of the type 



<!-- Start of picture text -->
0  ⊂O ( −d )  ⊂O ⊕ ( n +1)<br>.<br>� (2.51)<br>P 1<br><!-- End of picture text -->

In this setup _ϕ_ becomes an injective sheaf homomorphism _ϕ ∈_ Hom( _O_ ( _−d_ ) _, O_<sup>_⊕_(</sup><sup>_n_+1)</sup> ), which gives rise to an inclusion of holomorphic vector bundles _ϕ_ : _O_ ( _−d_ ) _�→O_<sup>_⊕_(</sup><sup>_n_+1)</sup> and hence a flag of the from (2.51), if the quotient sheaf _O_<sup>_⊕_(</sup><sup>_n_+1)</sup> _/O_ ( _−d_ ) is a locally free, which means that the quotient sheaf is a holomorphic vector bundle as well. This condition is fulfilled if the injective sheaf homomorphism is an injective vector space homomorphism _ϕ_ ( _z_ ) _∈_ Hom(C _,_ C<sup>_n_+1</sup> ) for any point _z ∈_ P<sup>1</sup> . If, however, there are solutions to the equation _ϕ_ ( _z_ ) = 0 — which we refer to small vortex solutions in analogy to small instantons in the context of two-dimensional gauged linear sigma models [6, 38, 62, 63] — then there are finitely many points in P<sup>1</sup> , where the vector space homomorphism _ϕ_ ( _z_ ) _∈_ Hom(C _,_ C<sup>_n_+1</sup> ) fails to be injective. Even in this case, a flag of holomorphic vector bundles can be assigned to _ϕ_ by restricting to the locally free part of the quotient _O_<sup>_⊕_(</sup><sup>_n_+1)</sup> _/O_ ( _−d_ ). This construction is discussed in detail in ref. [61]. We denote the (possibly empty) subspace of vortex configurations of degree _d_ without small vortex solutions as the regular moduli space _M_<sup>reg</sup> vor _,d_<sup>of</sup><sup>_N_= (0</sup><sup>_,_2)BPSvortexsolutions.</sup> 

In this algebraic formulation the Higgs vacuum (2.50) is determined by the flag over the point _z_ = _∞∈_ P<sup>1</sup> , where the injective map _ϕ_ ( _∞_ ) _≡ ϕd_ : C _�→_ C<sup>_n_+1</sup> determines a Higgs vacuum in _XH,_ red. As we describe the BPS vortex moduli space of degree _d_ for a fixed Higgs vacuum, the points in moduli space _M_ vor _,d_ are given by the space of framed flags of holomorphic vector bundles. These flags determine the Higgs vacuum in terms of the fixed fiber at _z_ = _∞_ . Thus the complex dimension of the moduli space _M_ vor _,d_ of framed flags is readily seen to be _d_ ( _n_ + 1), which is parametrized by the coefficient vectors _ϕ_ 0 _, . . . , ϕd−_ 1 of complex dimension _n_ + 1, while the coefficient vector _ϕd_ determines the framing. This description of the moduli space _M_ vor _,d_ directly relates to the quasimap moduli space to be discussed in Section 4.1. 

There is yet another formulation of the moduli space _M_ vor _,d_ of _N_ = (0 _,_ 2) BPS vortices in terms of a Handsaw quiver variety [61], which is based on the ADHM construction [64]. For the specific four-dimensional _N_ = 1 gauge theory _T_ can the Handsaw quiver simplifies to 



<!-- Start of picture text -->
B<br>d<br>b<br>a<br>1 n<br>.<br>(2.52)<br><!-- End of picture text -->

Here, the round node represents the _d_ -dimensional complex vector space _V ≃_ C<sup>_d_</sup> transforming in the defining representation of the Lie group GL( _V_ ). The square nodes represent the onedimensional and the _n_ -dimensional complex vector spaces _W_ 0 _≃_ C and _W_ 1 _≃_ C<sup>_n_</sup> , which do not transform under GL( _V_ ). The arrows of the quiver represent vector space endomorphisms 

18 

_B ∈_ End( _V_ ), and vector space homomorphisms _a ∈_ Hom( _W_ 0 _, V_ ) and _b ∈_ Hom( _V, W_ 1), respectively. The induced action of the Lie group GL( _V_ ) on the triple ( _B, a, b_ ) reads 



<!-- Start of picture text -->
g ∈ GL( V  ) : ( B, a, b )  �→ ( g − 1 Bg, g − 1 a, bg ) . (2.53)<br><!-- End of picture text -->

The Handsaw quiver variety _Dd_ associated to the quiver (2.52) is given by orbits of stable triples ( _B, a, b_ ), namely 



<!-- Start of picture text -->
Dd =  { ( B, a, b ) stable } //  GL( V  ) , (2.54)<br><!-- End of picture text -->

with a stable triple ( _B, a, b_ ) defined as [61] 



<!-- Start of picture text -->
( B, a, b ) stable : ⇐⇒ C[ B ]  ◦ a ( W 0) =  V , (2.55)<br><!-- End of picture text -->

where C[ _B_ ] denotes the subring of the endomorphism ring End( _V_ ) generated by the endomorphism _B_ . This means that there is no non-trivial subvector space of _V_ that is invariant with respect to the action of _B_ containing the image of _a_ . Moreover, we define the regular subvariety _Dd_<sup>reg</sup> of _Dd_ as 



<!-- Start of picture text -->
Dd reg =  { ( B, a, b ) stable and co-stable } //  GL( V  ) , (2.56)<br><!-- End of picture text -->

where a co-stable triple ( _B, a, b_ ) is given by 



<!-- Start of picture text -->
( B, a, b ) co-stable : ⇐⇒ {v ∈ V | b ◦ C[ B ]( v ) = 0 }  = 0 . (2.57)<br><!-- End of picture text -->

This says that there is no non-zero subvector space invariant under the action of _B_ in the kernel of _b_ . Note that the definitions of stable and co-stable triples ( _B, a, b_ ) respect the group action (2.53). 

The moduli space _M_ vor _,d_ of degree _d_ BPS vortices is isomorphic to the Handsaw quiver variety _Dd_ [61], i.e., 



<!-- Start of picture text -->
M vor ,d ≃Dd . (2.58)<br><!-- End of picture text -->

Moreover, the regular subvariety _D_<sup>reg</sup> maps to the regular submoduli space _M_<sup>reg</sup> vor _,d_<sup>ofdegree</sup> _d_ BPS vortex solutions. This isomorphism can be seen as follows. For a stable triple ( _B, a, b_ ) the sheaf homomorphism 



<!-- Start of picture text -->
α  : ( W 0  ⊕ V  )  ⊗O → V ⊗O, α  := ( a, z − B ) , (2.59)<br><!-- End of picture text -->

is surjective for all points _z ∈_ P<sup>1</sup> [61]. Furthermore, given the sheaf homomorphism 



<!-- Start of picture text -->
β : ( W 0  ⊕ V  )  ⊗O → ( W 0  ⊕ W 1)  ⊗O, β := id  ⊕b , (2.60)<br><!-- End of picture text -->

for a co-stable triple ( _B, a, b_ ) the intersection ker _α|z∩_ ker _β|z_ is empty for all points _z ∈_ P<sup>1</sup> [61]. As a consequence, for stable triples ( _B, a, b_ ) the kernel ker _α_ becomes the line bundle _O_ ( _−d_ ) and for both stable and costable triples ( _B, a, b_ ) the map _β|_ ker _α_ : _O_ ( _−d_ ) _�→O_<sup>_⊕_(</sup><sup>_n_+1)</sup> describes an inclusion of the line bundle _O_ ( _−d_ ) into the rank ( _n_ +1) vector bundle _O_<sup>_⊕_(</sup><sup>_n_+1)</sup> . Identifying the map _β|_ ker _α_ with the sheaf homomorphism _ϕ_ ( _z_ ) in eq. (2.49), the GL( _V_ )-orbit of a stable and co-stable triple ( _B, a, b_ ) is map to a flag of holomorphic bundles of the type (2.51) that 

19 

furnishes a point in the regular submoduli space _M_<sup>reg</sup> vor _,d_<sup>.Uponpickingarepresentativein</sup> the GL( _V_ )-orbit a framing of the flag of holomorphic bundles is chosen in terms of the Higgs vacuum 



<!-- Start of picture text -->
β| ker  α,z = ∞ ( W 0  ⊕ V  )  ≡ b ( V  )  ∈ P n ≃ XH, red . (2.61)<br><!-- End of picture text -->

Note that for any orbit of a co-stable triple ( _B, a, b_ ) any point in the Higgs branch _XH,_ red can be reached because the group GL( _V_ ) acts transitively on the set of non-vanishing endomorphisms _b_ . Conversely, given a framed flag of holomorphic bundles of the form (2.51) an orbit of a co-stable triple ( _B, a, b_ ) can unambiguously be identified, which shows _M_<sup>reg</sup> vor _,d_<sup>_≃D_reg.</sup> This identification extends to the isomorphism _M_ vor _,d ≃Dd_ . For further details and proofs of these statements, we refer the reader to the thorough exposition in ref. [61]. 

As opposed to the framed flags realizing points in _M_ vor _,d_ , the Handsaw quiver variety _Dd_ does not depend on a particular choice of Higgs vacuum, e.g. a fixed point of some symmetry actions. Instead, as the points of _Dd_ are given by orbits of stable triples ( _B, a, b_ ) — the framing runs over the entire base of Higgs branch — the Handsaw quiver variety _Dd_ describes the Higgs branch in a manifestly gauge-invariant manner. 

## **2.5 Vortex Partition Function of Four-Dimensional** U(1) **Gauge Theory** 

The non-perturbative index (2.37) in the vortex sector of degree _d_ arises from the fluctuations along the space-time torus _Tτ_<sup>2about the semi-classical field configurations of the degree</sup><sup>_d N_=</sup> (0 _,_ 2) BPS vortex solutions. For the positively and negatively charged chiral multiplets these fluctuations come from two-dimensional _N_ = (0 _,_ 2) chiral multiplets and two-dimensional _N_ = (0 _,_ 2) fermi multiplets, respectively. 

The on-shell degrees of freedom of the two-dimensional _N_ = (0 _,_ 2) chiral multiplets are given by complex bosonic scalar fields. As the right-moving modes of these fields do not contribute to the supersymmetric _N_ = (0 _,_ 2) index, we only need to consider the left-moving fluctuations about the _N_ = (0 _,_ 2) BPS vortex solution, which take values in the holomorphic tangent bundle _T M_ vor _,d_ and the anti-holomorphic tangent bundle _T M_ vor _,d_ . As the moduli space _M_ vor _,d_ is K¨ahler, the anti-holomorphic tangent bundle _T M_ vor _,d_ is identified with the holomorphic co-tangent bundle _T_<sup>_∗_</sup> _M_ vor _,d_ . Altogether the modes of the _N_ = (0 _,_ 2) chiral multiplets contributing to the index are described by the bundle 



<!-- Start of picture text -->
+ ∞<br>.<br>V bos ,d = � � Sqkτ T M vor ,d ⊗ Sqkτ T ∗ M vor ,d � (2.62)<br>k =0<br><!-- End of picture text -->

Here the bundle _StV_ comprises the _t_ -graded infinite direct sum of symmetric tensor products _S_<sup>_k_</sup> _V_ of the holomorphic vector bundle _V_ , i.e., 



<!-- Start of picture text -->
+ ∞<br>StV = � � t k S k V � =  O ⊕ t V ⊕ t 2 S 2 V ⊕ . . . . (2.63)<br>k =0<br><!-- End of picture text -->

In our case the modes of the complex scalar fields are the symmetric products of the tangent and cotangent bundles of _M_ vor _,d_ , graded by powers of the fugacity _qτ_ associated to isometries of the torus _Tτ_<sup>2.</sup> 

20 

The relevant on-shell degrees of freedom of the two-dimensional _N_ = (0 _,_ 2) fermi multiplets are the left-moving modes of a complex fermion, which takes values in both the holomorphic and anti-holomorphic bundles _Ed_ and _Ed_ . The bundle _Ed_ over the moduli space _M_ vor _,d_ is induced from the bundle _E_ in the total space of the Higgs branch _XH_ . Similarly as the anti-holomorphic tangent bundle _T M_ vor _,d_ , the anti-holomorphic bundle _Ed_ gets identifed with _Ed_<sup>_∗_as a consequence of the K¨ahler property of the total space (2.44) with the identifica-</sup> tion of _E_ and _E_<sup>_∗_</sup> on _XH_ . As a result the left-moving fermionic modes relevant for the index are captured by the bundle 



<!-- Start of picture text -->
+ ∞<br>V ferm ε ,d = � �Λ qτn +1 −εEd ⊗ Λ qτn + εEd ∗ � for ε ∈{ 0 , 1 2 } , (2.64)<br>n =0<br><!-- End of picture text -->

in terms of the infinite direct sum of the anti-symmetric tensor products Λ<sup>_k_</sup> _V_ 



<!-- Start of picture text -->
+ ∞<br>Λ tV = � � t k Λ k V � =  O ⊕ t V ⊕ t 2 Λ 2 V ⊕ . . . . (2.65)<br>k =0<br><!-- End of picture text -->

The assignment of the fugacity _qτ_ in eq. (2.64) depends on the spin structure _ε ∈{_ 0 _,_<sup><u>1</u></sup> 2<sup>_}_of</sup> the left-movers, where these two choices relate to the boundary conditions of the left-moving fermionic modes as 



<!-- Start of picture text -->
Ramond sector: ε  = 0 , Neveu–Schwarz sector: ε  = 1 (2.66)<br>2 .<br><!-- End of picture text -->

In the Ramond sector _ε_ = 0 the contribution Λ _qτ_ 0 _Ed_<sup>_∗_describes the Ramond ground states that</sup> realize an irreducible representation of the Clifford algebra of the left-moving fermionic zero modes. 

The non-perturbative contribution _Z_ vor _,d_ of the degree _d_ vortices to the index (2.39) can be determined with the Hirzebruch–Riemann–Roch index theorem according to 



<!-- Start of picture text -->
= .<br>Z vor ,d ( qτ ) = Tr H ( − 1) F qτ HL Td ( M vor ,d ) ch � V bos ,d ⊗ V ferm ε ,d � (2.67)<br>�<br>M vor ,d<br><!-- End of picture text -->

Here Td ( _M_ vor _,d_ ) is the Todd class of the tangent bundle _T M_ vor _,d_ . Since the Chern character map is a ring homomorphism, the Chern character of the tensor product of the bundles (2.62) and (2.64) reads 



<!-- Start of picture text -->
θ ( qτ εE d ∗ ; qτ )<br>ch � V bos ,d ⊗ V ferm ε ,d � = θ ( T M ∗ vor ,d ;  qτ ) , (2.68)<br><!-- End of picture text -->

with the bundle-valued theta functions _θ_ ( _V_ ; _qτ_ ) of a holomorphic vector bundle _V_ are defined in terms of the Chern character ch( _V_ ) as 



<!-- Start of picture text -->
+ ∞<br>.<br>θ ( V ;  qτ ) = � �1  − ch( V ) qτ n ��1  − ch( V ∗ ) qτ n +1 � (2.69)<br>n =0<br><!-- End of picture text -->

21 

Using the splitting principle these bundle-valued theta functions become products of ordinary theta functions (2.21) in terms of the Chern roots of the holomorphic bundle _V_ . Finally, inserting for the Todd class the formula 



<!-- Start of picture text -->
e ( M vor ,d )<br>Td ( M vor ,d ) = (2.70)<br>1  − ch( T M ∗ vor ,d ) ,<br><!-- End of picture text -->

where _e_ ( _M_ vor _,d_ ) is the Euler class of the tangent bundle _T M_ vor _,d_ , we arrive for _Z_ vor _,d_ at 



<!-- Start of picture text -->
θ ( qτ εE d ∗ ; qτ )<br>Z vor ,d ( qτ ) = (2.71)<br>� M vor ,d θ ( T M ∗ vor ,d ;  qτ ) e  ( M vor ,d ) .<br><!-- End of picture text -->

In order to evaluate the integral (2.71) in the context of the four-dimensional _N_ = 1 gauge theory _T_ can, we apply equivariant localization techniques using the Handsaw quiver formulation _Dd_ for the degree _d_ vortex sector moduli space _M_ vor _,d_ . The quiver variety possesses the abelian _Tq × TF_ symmetry with with _Tq_ = C<sup>_∗_</sup> _q_<sup>and</sup><sup>_TF_=(C</sup><sup>_∗_)</sup><sup>_n_+1.6</sup> The generator of _Tq_ is the operator _J_ 3 +<sup>_<u>R</u>_</sup> 2<sup>, which — tracing the details of the identification (2.58)</sup> — acts on the triple ( _B, a, b_ ) as 



<!-- Start of picture text -->
q ∈ Tq : ( B, a, b )  �→ ( qB, a, qb ) . (2.72)<br><!-- End of picture text -->

The symmetry _TF_ realizes the abelian flavor symmetry transforming the chiral fields _ϕ_<sup>_I_</sup> in Table 2.1. It acts via a representation _ρF_ : _TF →_ GL( _W_ 0 _⊕W_ 1) on the ( _n_ +1)-dimensional vector space _W_ 0 _⊕ W_ 1 and induces an action on the triple ( _B, a, b_ ) according to the quiver (2.52). We denote the weights of the abelian symmetry _Tq × TF_ by _q_ and _yI_ , _I_ = 1 _, . . . , n_ + 1, which in the physical context of the gauge theory _T_ can become the fugacities of the vortex partition functions _Z_ vor _,d_ . 

The fixed point loci of the quiver variety _Dd_ with respect to _Tq × TF ≃_ (C<sup>_∗_</sup> )<sup>_n_+2</sup> are the GL( _V_ )-orbits of the triple ( _B, a, b_ ) that are invariant with respect to the ( _n_ + 2) individual C<sup>_∗_</sup> -symmetries. This implies that the vector spaces _W_ 0, _W_ 1, and _V_ decompose into direct sums of irreducible C<sup>_∗_</sup> representations such that these decompositions are invariant with respect to the action of the triple ( _B, a, b_ ) [61]. The vector space _W_ 0 determines a Higgs vacuum in _XH,_ red upon which the flavor symmetry _TF_ acts according to Table 2.1. Hence, the ( _n_ +1)-fixed points of _Dd_ arise from a choice of a Higgs vacuum given by a one-dimensional equivariant vector space 



<!-- Start of picture text -->
W 0 = C yI , I = 1 , . . . , n  + 1 , (2.73)<br><!-- End of picture text -->

together with a decomposition of _W_ 1 with respect to the remaining C<sup>_∗_</sup> -symmetries 



<!-- Start of picture text -->
n +1<br>W 1 = � C yJ . (2.74)<br>J =1<br>J̸ = I<br><!-- End of picture text -->

> 6We will not distinguish the real and complexified version of symmetry groups in this paper. 

22 

Here the index of C _w_ determines the weight _w_ of the equivariant C<sup>_∗_</sup> -action on the onedimensional vector space C at the fixed point labeled by _I_ . Due to the stability condition (2.55) of a triple ( _B, a, b_ ), we decompose the vector space _V_ into the direct sum of one-dimensional vector spaces as 



<!-- Start of picture text -->
d− 1<br>V = � B α ◦ a ( W 0) . (2.75)<br>α =0<br><!-- End of picture text -->

For a basis respecting this decomposition of _V_ , a representative ( _B, a, b_ ) of the fixed point with respect to the symmetry _Tq × TF_ reads 



<!-- Start of picture text -->
 0 · · · 0 0  λ 0<br> λ 1 · · · 0 0  0 <br>B =   a  =   b  = 0 , (2.76)<br> ... ... ... ...   ... <br>0 · · · λd− 1 0 0<br>  ,   ,<br><!-- End of picture text -->

with the non-vanishing entries _λ_ 0 _, . . . , λd−_ 1 _∈_ C<sup>_∗_</sup> . The _Tq × TF_ -transformation maps the triple ( _B, a, b_ ) to ( _qB, a yI_<sup>_−_1</sup><sup>_, q_Diag(</sup><sup>_y_1</sup><sup>_, . . . ,y_�</sup><sup>_I, . . . , yn_+1)</sup><sup>_b_), which is compensated by a GL(</sup><sup>_V_)-</sup> transformation (2.53) with the group element 



<!-- Start of picture text -->
g = Diag � yI − 1 , y I − 1 q, . . . , y I − 1 qd− 1� ∈ GL( V  ) . (2.77)<br><!-- End of picture text -->

This demonstrates that the triple (2.76) indeed represents a fixed GL( _V_ )-orbit. As a result, the deformations ( _δB, δa, δb_ ) modulo GL( _V_ )-transformations can be realized by the pair ( _δB, δb_<sup>�</sup> ), where _δB_<sup>�</sup> deforms the last column of _B_ in the triple (2.76) while _δb_ deforms all entries of _b_ .<sup>7</sup> Geometrically, these deformations realize equivariant sections of the conormal bundle _Nd,I_<sup>_∗_tothe</sup><sup>_I_-thfixedpoint,andtheirequivariantweightsaredeterminedfromthe</sup> combined _Tq × TF_ - and GL( _V_ )-transformation 



<!-- Start of picture text -->
( δB, δb )  �→ ( q g − 1 δB g, q  Diag ( y 1 , . . . , y � I, . . . , yn +1)  δb g ) . (2.78)<br><!-- End of picture text -->

Therefore, the conormal bundle enjoys the equivariant decomposition 



<!-- Start of picture text -->
n +1 d<br>Nd,I ∗ = � � C yJ yI− 1 q −k . (2.79)<br>J =1 k =1<br><!-- End of picture text -->

Moreover, the bundle _Ed_<sup>_∗_oftheunreducedHiggsbranch</sup><sup>_XH_isidentifiedinthequiver</sup> variety _Dd_ with Hom(<sup>�</sup><sup>_n_</sup> _j_ =1<sup>+1C</sup><sup>_y_</sup> _j_ + _n_ +1<sup>_, V_),where</sup><sup>_yn_+2</sup><sup>_, . . . , y_2</sup><sup>_n_+2aretheadditionalweightsas-</sup> sociated to the flavor symmetries of the chiral fields _φj_ , _j_ = 1 _, . . . , n_ + 1, of the canonical gauge theory _T_ can. Taking into account the GL( _V_ )-transformation (2.77), the bundle _Ed_<sup>_∗_at</sup> the _I_ -th fixed point decomposes as 



<!-- Start of picture text -->
n +1 d<br>Ed,I = � � C yj + n +1 yI qk− 1 . (2.80)<br>j =1 k =1<br><!-- End of picture text -->

> 7Infinitesimal deformations to the entries of _a_ and to the first ( _d −_ 1) columns of _B_ realize infinitesimal transformations along the GL( _V_ )-orbits. 

23 

Now, all the ingredients are assembled to calculate the vortex partition function (2.71) using equivariant localization. Namely, with the Atiyah–Bott localization formula, upon dividing by the equivariant Euler class _e_ ( _Dd_ ) the integral over the vortex moduli space _M_ vor _,d ≃Dd_ simplifies to a sum over the described equivariant fixed points, which applied to our situation results in 



<!-- Start of picture text -->
n +1 θ ( qτ εE d ∗ ,I )<br>Z vor ,d ( qτ , q, y 1 , . . . , y 2 n +2) = � (2.81)<br>I =1 θ ( Nd,I ∗ ) .<br><!-- End of picture text -->

Inserting the weights (2.79) and (2.80), we arrive at the expression 



<!-- Start of picture text -->
n +1 � nj =1+1 � dk =1 θ ( yj + n +1 s− 1 qkq τ ε ;  qτ )<br>.<br>Z vor ,d = � (2.82)<br>I =1 � nJ +1=1 � dk =1 θ ( yJ sq−k ;  qτ ) ����� s = yI − 1<br><!-- End of picture text -->

Here, the _I_ -th fixed point of _TF_ action on _XH_ si specified by relation the relation _s_ = _yi_<sup>_−_1.</sup> Finally, adding the contributions of all degree _d_ vortices yields for the canonical gauge theory _T_ can the non-perturbative vortex partition function 



<!-- Start of picture text -->
+ ∞ n +1 � nj =1+1 � dk =1 θ ( yj + n +1 s− 1 qkq τ ε ;  qτ )<br>Z vor = � � Q d . (2.83)<br>d =0 I =1 � nJ +1=1 � dk =1 θ ( yJ sq−k ;  qτ ) ����� s = yI − 1<br><!-- End of picture text -->

Using the more powerful machinery of quasimaps, we rederive this result in Section 4, which allows us to generalize our findings beyond the canonical gauge theory _T_ can. In particular, the generalization of the vortex partition function for the more general gauge theory _T_ reads<sup>8</sup> 



<!-- Start of picture text -->
+ ∞ n +1 � aj =1 � d lk =1 j θ ( yj + n +1 s−lj qk− 1+q j / 2 q τ ε ;  qτ )<br>Z vor = � � Q d . (2.84)<br>d =0 I =1 � nJ +1=1 � dk =1 θ ( yJ sq−k +q J / 2;  qτ ) ����� s = yI − 1 q − q I / 2<br><!-- End of picture text -->

In the following, we focus on the Ramond sector _ε_ = 0. The following discussions work analogously for the Neveu–Schwarz sector _ε_ =<sup><u>1</u></sup> 2<sup>aswell.</sup> 

## **2.6 Integral Representation of the Vortex Partition Function** 

In this section we interpret the non-perturbative partition function _Z_ 4d<sup>npofeq.(2.39)as</sup> arising from four-dimensional supersymmetric _N_ = 1 localization on the space-time geometry _Tτ_<sup>2</sup><sup>_×ε_</sup> 1<sup>_,ε_</sup> 2<sup>_D_2.Inthisformulationthegaugetheorypathintegrallocalizeson</sup><sup>_N_=(0</sup><sup>_,_2)</sup> vortex configurations and simplifies to a finite dimensional integral, which can be evaluated by standard residue calculus techniques. In order to arrive at the integral representation of the non-perturbative partition function _Z_ 4d<sup>np,weconsiderasatoymodeltheclassicalU(1)gaugetheorywithasingle</sup><sup>_N_=1chiral</sup> multiplet of gauge charge one and R-charge zero with Neumann boundary conditions at the space-time boundary _∂_ ( _Tτ_<sup>2</sup><sup>_×ε_</sup> 1<sup>_,ε_</sup> 2<sup>_D_2)</sup><sup>_≃T_3.Thischiraltheoryisanomalousandhence</sup> 

> 8Note the peculiar R charge shift _q_ q _j,ϕ/_ 2 comes from additional _qR/_ 2 twists in the index counting (2.37) 

24 

inconsistent at the quantum level. Nevertheless, the integral representation of the nonperturbative partition _Z_ 4d<sup>npcanbededucedfromtheclassicalfieldtheoryperspective.From</sup> eq. (2.82) we see that such a chiral multiplet yields the non-perturbative partition function 



<!-- Start of picture text -->
+ ∞<br>1<br>Z 4d,chiral np ( Q, qτ , q, y ) = � Q d , (2.85)<br>d =0 � dk =1 θ ( ysq−k ;  qτ ) ����� s = y − 1<br><!-- End of picture text -->

where _y_ is the fugacity of the classical U(1)-flavor symmetry.<sup>9</sup> From the localization techniques of supersymmetric U(1)-gauge theories [30], we expect that this partition functions together with its perturbative decorations enjoys an integral representation of the form 



<!-- Start of picture text -->
1 d s<br>Z 4d,chiral( Q, qτ , q, y ) = (2.86)<br>2 π i � C s F ( Q, qτ , q, sy ) ,<br><!-- End of picture text -->

in terms of a holomorphic integrand _F_ ( _Q, qτ , q, sy_ ) and along a suitable contour _C_ . From the expression (2.85) we deduce that the non-perturbative vortex contributions up to degree _d_ from the integrand _F_ ( _Q, qτ , q, sy_ ) arise from a tower of poles in the _s_ -plane — encircled by the contour _C_ — at _s_ = _y_<sup>_−_1</sup> _q_<sup>_k_</sup> , _k_ = 1 _, . . . , d_ . The form of the partition function (2.85) implies that the integrand satisfies the difference equation with respect to the variable _q_ 



<!-- Start of picture text -->
θ ( z ;  qτ )  F ( Q, qτ , q, z ) =  Q F ( Q, qτ , q, zq ) . (2.87)<br><!-- End of picture text -->

It has the solution 



<!-- Start of picture text -->
F ( Q, qτ , q, z ) = e − log1  q log  Q ·  log  z Γ( z ;  q, qτ ) , (2.88)<br><!-- End of picture text -->

where Γ( _z_ ; _q, qτ_ ) is the double elliptic Gamma function [65] 



<!-- Start of picture text -->
1  − q k +1 qτ l +1 z − 1<br>.<br>Γ( z ;  q, qτ ) = � (2.89)<br>1  − q k qτ l z<br>k,l≥ 0<br><!-- End of picture text -->

Due to the functional equations 



<!-- Start of picture text -->
θ ( z ;  qτ ) Γ( z ;  q, qτ ) = Γ( zq ;  q, qτ ) , θ ( z ;  q ) Γ( z ;  q, qτ ) = Γ( zqτ ;  q, qτ ) . (2.90)<br><!-- End of picture text -->

it is straightforward to verify this solution to the difference equation (2.87). As the double elliptic Gamma function has poles at _z_ = _q_<sup>_−k_</sup> _qτ_<sup>_−l_, the contour</sup><sup>_C_of the integral (2.86) encircles</sup> only the poles at _z_ = _q_<sup>_−k_</sup> for non-negative integers _k_ . 

Let us now consider a few generalizations of this result. First of all, changing Neumann to Dirichlet boundary condition of the four-dimensional _N_ = 1 chiral multiplet along the space time boundary _T_<sup>3</sup> multiplies the integrand with the theta function _θ_ ( _sy_ ; _q_ ). Therefore, the integrand _F_ ( _Q, qτ , q, y_ ) of a U(1)-gauge theory of a chiral multiplet with Dirichlet boundary conditions reads 



<!-- Start of picture text -->
1 1 1<br>F ( Q, qτ , q, z ) = e − log  q log  Q ·  log  s Γ( z ;  q, qτ ) θ ( z ;  q ) = e − log  q log  Q ·  log  z (2.91)<br>Γ( qz − 1 ;  q, qτ ) ,<br><!-- End of picture text -->

> 9For a single chiral multiplet the U(1)-gauge symmetry coincides with the U(1)-flavor symmetry. However, in order to generalize to theories with multiple chiral multiplets, it is convenient here to introduce the flavor fugacity _y_ as well. 

25 

where we use the relation (2.90) together with the inversion formula for double elliptic Gamma functions 



<!-- Start of picture text -->
Γ( z ;  q, qτ ) Γ( qq z τ ;  q, qτ ) = 1 . (2.92)<br><!-- End of picture text -->

Second of all, considering a chiral multiplet with U(1)-gauge charge _β_ and non-zero R-charge q replaces the argument _z_ = _sy_ of the double elliptic Gamma function by _z_ = _s_<sup>_β_</sup> _yq_<sup>q</sup><sup>_/_2</sup> because the U(1) gauge charge scales and the R-charge shifts the location of the poles of the integrand accordingly. 

In summary, for a U(1)-gauge theory with several four-dimensional _N_ = 1 chiral multiplets with gauge charges _βI_ and R-charges q _I_ , we arrive at the partition function in the integral form 



<!-- Start of picture text -->
1 d s 1 � {I| N bdry } Γ( sβI yIq q I / 2;  q, qτ )<br>log  q log  Q ·  log  s .<br>Z 4d( Q, qτ , q, yI ) = (2.93)<br>2 π i � C s e − � {J| D bdry } Γ( q s 1 βJ− q J / yJ 2 ;  q, qτ )<br><!-- End of picture text -->

Here, _yI_ are the fugacities of the classical U(1) flavor symmetries of the individual chiral multiplets. The product over the contributions of the chiral multiplets is split among multiplets with Neumann and Dirichlet boundary conditions in the numerator and denominator, respectively. The contour _C_ is again chosen in such a way that it only picks up poles of the integrand that do not have a dependence on _qτ_ and satisfies the Jeffrey–Kirwan residue prescription [66].<sup>10</sup> 

From the perspective of the supersymmetric localization, the integrand _F_ of the partition function (2.93) factors into the two contributions 



<!-- Start of picture text -->
1 � {I| N bdry } Γ( sβI yIq q I / 2;  q, qτ )<br>F U(1) = e − log  q log  Q ·  log  s , F matter = , (2.94)<br>� {J| D bdry } Γ( q s 1 βJ− q J / yJ 2 ;  q, qτ )<br><!-- End of picture text -->

where these respective factors arise from the four-dimensional U(1) vector multiplet and the four-dimensional chiral matter multiplets. Applying the abelian/non-abelian correspondence, we deduce that the vector multiplet of a semi-simple gauge group _G_ contributes the factor 



<!-- Start of picture text -->
1<br>FG ( qτ , q, s ) = � (2.95)<br>Γ( s α ;  q, qτ ) ,<br>α∈ ∆<br><!-- End of picture text -->

where the product is taken over the roots ∆of the Lie algebra Lie( _G_ ) and where _s_<sup>_α_</sup> is the short-hand multi-index notation for the fugacities _s_ 1 _, . . . , s_ rank _G_ of the maximal torus of the Lie group _G_ exponentiated with the root _α_ . Furthermore, chiral matter multiplets in the irreducipble representations _RI_ of the gauge group _G_ with U(1) _R_ charge q _I_ yield the matter factor 



<!-- Start of picture text -->
� {RI | N bdry } � βI ∈w ( RI ) Γ( sβI q q I / 2;  q, qτ )<br>F matter( qτ , q, s ) = , (2.96)<br>� {RJ | D bdry } � βJ ∈w ( RJ ) Γ( q 1 − s βJ q J / 2 ;  q, qτ )<br><!-- End of picture text -->

10The selection of Jeffrey–Kirwan residue depends on the Fayet–Illiopolus parameter, which appears in our integral as<sup>lo</sup> log<sup><u>g</u></sup><sup>_<u>Q</u>_</sup> _q_<sup>.</sup> 

26 

Here the products run over the irreducible representations _RI_ of the chiral matter fields and their set of weights _w_ ( _RI_ ). As for the U(1) gauge group, the contributions of the matter fields in the numerator and the denominator come from matter multiplets with Neumann and Dirichlet boundary conditions, respectively. Notice that these building blocks are the same as the holomorphic blocks on _Tτ_<sup>2</sup><sup>_×ε_</sup> 1<sup>_,ε_</sup> 2<sup>_D_2proposedinrefs.[46,67]uptoaphasefactorthat</sup> become constant for anomaly free theories. Hence, the building blocks obtained from oneloop calculation in supersymmetric localization [46] are naturally related to non-perturbative vortex partition function that we calculated in Section 2.5. This reflects a standard lore in supersymmetric localization, particularly in lower dimensions with 4 or more supercharges, that the vortex partition function usually admits an integral expression that is related to Coulomb branch one loop calculation. 

## **2.7 Anomalies and the Vortex Partition Function** 

In comparison to two-dimensional _N_ = (2 _,_ 2) gauge theories and three-dimensional _N_ = 2 supersymmetric gauge theories with four supercharges, four-dimensional _N_ = 1 gauge theories are subject to anomalies.<sup>11</sup> For such four-dimensional gauge theory to be consistent at the quantum level, the gauge symmetry must be non-anomalous. For the four-dimensional gauge theory _T_ with the spectrum in Table 2.1 the condition for the gauge anomaly to vanish is spelt out explicitly by the constraint _κ_ G = 0 in eq. (2.41). In addition, these field theories may possess additional classical global symmetries that are anomalous at the quantum level. For instance in the gauge theory _T_ , such an Adler–Bell–Jackiw anomaly may occur for the U(1) _R_ -symmetry, which vanishes for _κ_ R = 0 according to eq. (2.42). While such an anomaly does not render the quantum field theory inconsistent, the index (2.37) and the related supersymmetric localization on the space-time geometry _Tτ_<sup>2</sup><sup>_×ε_</sup> 1<sup>_,ε_</sup> 2<sup>_D_2isnot</sup> well-defined if the U(1) _R_ symmetry is anomalous. Furthermore, as discussed in Section 2.4 for the gauge theory _T_ an Adler–Bell–Jackiw anomaly breaks the classical flavor symmetry group U(1)<sup>_n_+1+</sup><sup>_a_</sup> to a quantum flavor subgroup U(1)<sup>_n_+</sup><sup>_a_</sup> . In addition to these anomalies, the four-dimensional quantum field theory may possess global quantum symmetries that cannot be gauged consistently due to the presence of ’t Hooft anomalies [71]. 

To investigate the incarnation of anomalies on the level of the non-perturbative vortex partition function, we examine gauge transformations on the space-time background _Tτ_<sup>2</sup><sup>_×ε_</sup> 1<sup>_,ε_</sup> 2 _D_<sup>2</sup> in some detail. In particular, we study large U(1) gauge transformations _Gn,m_ on the topological retraction of the space-time _Tτ_<sup>2</sup><sup>_×ε_</sup> 1<sup>_,ε_</sup> 2<sup>_D_2to</sup><sup>_T_</sup> _τ_<sup>2.Such large gauge transformations</sup> are topologically characterized by the winding numbers _n, m ∈_ Z and induce a shift of the holonomy _µ_ of the U(1) connection as _µ �→ µ_ + _n_ + _τm_ . Thus the fugacity _s_ = e<sup>2</sup><sup>_π_i</sup><sup>_µ_</sup> of the U(1) gauge theory transforms as (c.f., eqs. (2.18) and (2.20)) 



<!-- Start of picture text -->
Gn,m : s �→ s qτ m . (2.97)<br><!-- End of picture text -->

> 11Three-dimensional _N_ = 2 supersymmetric gauge theories are subject to parity anomalies [68, 69], which can be compensated by a choice of suitable Chern–Simons terms [70]. 

27 

For explicitness, let us now consider for the gauge theory _T_ the degree _d_ vortex contributions 



<!-- Start of picture text -->
� aj =1 � d lk =1 j θ ( yj + n +1 s−lj qk− 1+q j / 2;  qτ )<br>F vor ,d ( s, qτ , q, y ) = , (2.98)<br>� nJ +1=1 � dk =1 θ ( yJ sq−k +q ϕ/ 2;  qτ )<br><!-- End of picture text -->

which according to eq. (2.84) determine the vortex partition functions as 



<!-- Start of picture text -->
+ ∞ n +1<br>Z vor = � � F ( s, qτ , q, y ) |s = yI− 1 q − q ϕ/ 2  Qd . (2.99)<br>d =0 I =1<br><!-- End of picture text -->

Due to the transformation behavior (2.22) of the theta function (2.21), we readily compute that the degree _d_ contribution _F_ vor _,d_ transforms under the transformations _Gn,m_ as 



<!-- Start of picture text -->
F vor ,d ( s qτ m, qτ , q, y ) =  fm ( s, qτ , q, y )  F vor ,d ( s, qτ , q, y ) , (2.100)<br><!-- End of picture text -->

where 



<!-- Start of picture text -->
n +1<br>lj 2 1 12 m ( m− 1) d κ G<br>fm ( s, qτ , q, y ) = � yj + n +1 � yJ ( −s ) md κ G q 2 md ( d κ G+ κ R) qτ<br>� j =1 a J =1 � md<br>12 md  � a j =1 l j 2( lj − 1)<br>· qτ . (2.101)<br><!-- End of picture text -->

Here _κ_ G and _κ_ R encode the anomaly (2.41) of the gauge symmetry and the anomaly (2.42) of the R-symmetry. 

The transition functions _fm_ under large gauge transformations _Gn,m_ determine that the degree _d_ vortex contribution _F_ vor _,d_ is a meromorphic section of a degree _d κ_ G line bundle _L_ G _,d_ over the Jacobian _J_ ( _Tτ_<sup>2)</sup><sup>_≃Eq_</sup> _τ_<sup>_,s_,whichisassociatedtothegaugegroupU(1)asintroduced</sup> in Section 2.2. In particular, for a consistent anomaly-free quantum gauge theory _T_ with _κ_ G = 0, the transition function _fm_ simplifies to 



<!-- Start of picture text -->
lj 2 n +1 1 21 md  � a j =1 l j 2( lj − 1)<br>fm ( s, qτ , q, y ) |κ G=0 = � yj + n +1 � yJ q 2 md κ R qτ . (2.102)<br>� j =1 a J =1 � md<br><!-- End of picture text -->

Recall further that the index (2.37) is only consistent for an anomaly-free U(1) _R_ symmetry, and that it is only a well-defined as function of the flavor fugacities of the quantum flavor symmetries. The former requirement imposes _κ_ R = 0, whereas the latter condition yields 



<!-- Start of picture text -->
a n +1<br>l 2<br>Y F( y ) = 1 with YF ( y ) = � yjj + n +1 � yJ , (2.103)<br>j =1 J =1<br><!-- End of picture text -->

because this is the condition for the flavor fugacities to parametrize the anomaly-free flavor subgroup U(1)<sup>_n_+</sup><sup>_a_</sup> of the classical flavor group U(1)<sup>_n_+1+</sup><sup>_a_</sup> , c.f., Section 2.4. Imposing these further consistency requirements yields the transition functions 



<!-- Start of picture text -->
21 md  � a j =1 l j 2( lj − 1)<br>fm ( s, qτ , q, y ) |κ G=0 ,κ R=0 ,Y F( y )=1 =  qτ . (2.104)<br><!-- End of picture text -->

28 

Since<sup>�</sup><sup>_a_</sup> _j_ =1<sup>_l_</sup> _j_<sup>2(</sup><sup>_lj−_1)isalwayseven,therighthandsideofthistransitionfunctionisa</sup> monomial _qτ_<sup>_α_withanintegralexponent</sup><sup>_α∈_Z.Asthefactor</sup><sup>_q_</sup> _τ_<sup>_α_,</sup><sup>_α∈_Zinthetransition</sup> function is a global holomorphic function on the covering space C<sup>_∗_</sup> of the elliptic curve _Eqτ ≃_ C<sup>_∗_</sup> _/qτ_<sup>Z,thisfactorsimplychangesthelocaltrivializationofthelinebundle</sup><sup>_L_G</sup><sup>_,d_,c.f.,</sup> for instance ref. [72]. Hence, the transition function (2.104) implies that the line bundle _L_ G _,d_ is isomorphic to the trivial line bundle _OEqτ_ , and _F_ vor _,d_ is a meromorphic section thereof. The trivialization of the line bundle _LG,d_ depends on the chosen regularization scheme and can be modified by adding counter terms to the gauge theory action. Thus the factors _q_<sup>_α_</sup> , _α ∈_ Z, on the right-hand side of eq. (2.104) do not have a scheme-independent physical meaning. Therefore, we often do not keep track of such factors in the following. 

Putting our findings in the geometric context of Section 2.2, we find that the vortex contributions _F_ vor _,d_ at degree _d_ are meromorphic sections of the line bundles _L_ vor _,d_ over the abelian variety 



<!-- Start of picture text -->
M flat ,T  2 τ =  M flat,G  × M flat,R  × M flat,F , (2.105)<br><!-- End of picture text -->

where _M_ flat,G = _×rk_ =1<sup>_Eqτ,si_is the</sup><sup>_r_-fold Cartesian product associated to the rank</sup><sup>_r_maximal</sup> torus _T_ of the gauge group _G_<sup>12</sup> , _M_ flat,R = _Eqτ ,q_ is the elliptic curve for the U(1) _R_ -symmetry, and _M_ flat,F = _×rkF_ =1<sup>_Eqτ_isthe</sup><sup>_rF_-foldCartesianproductfortherank</sup><sup>_rF_abelianflavor</sup> symmetries. The vortex partition function _Z_ vor( _qτ , q, y_ ) is now a consistent observable as function of the fugacity _q_ and _y_ , if for any embedding 



<!-- Start of picture text -->
ι  :  M flat,G �→M flat ,T  2 τ , (2.106)<br><!-- End of picture text -->

the line bundles _ι_<sup>_∗_</sup> _L_ vor _,d_ is isomorphic to the trivial line bundle _OM_ flat,G. This condition ensures that the gauge symmetry _G_ and the U(1) _R_ -symmetry are anomaly free and that the abelian flavor symmetries corresponding to the fugacities _y_ prevail at the quantum level. Finally, let us remark that studying the line bundles _j_<sup>_∗_</sup> _L_ vor _,d_ obtained from embeddings _j_ : _M_ flat,F _�→M_ flat _,T_ 2 _τ_<sup>allowsustoanalyze’tHooftanomaliesoftheflavorsymmetriesby</sup> the same technique. 

## **2.8 The Twisted Chiral Ring** 

The operator product expansion of chiral quantum fields of supersymmetric gauge theories with four supercharges form a ring, which is called the chiral ring of such supersymmetric gauge theories [5]. In addition to the chiral ring, two-dimensional _N_ = (2 _,_ 2) supersymmetric gauge theories possess a twisted chiral ring that arises from the operator product expansion of twisted chiral fields [38, 73], which arise from the twisted chiral field strength of the vector multiplets [74]. Upon compactifying three-dimensional _N_ = 2 supersymmetric gauge theories on a circle _S_<sup>1</sup> and four-dimensional _N_ = 1 gauge theories on two-dimensional a torus _T_<sup>2</sup> , we obtain an effective two-dimensional _N_ = (2 _,_ 2) supersymmetric field theory with an infinity number of two-dimensional fields arising from the infinite tower of Kaluza–Klein modes. From this perspective, the resulting effective two-dimensional _N_ = (2 _,_ 2) field theories from such compactifications define again a twisted chiral ring [75]. 

> 12When _G_ is non-abelian, _M_ flat,G needs to be further quotient by Weyl group action _W_ ( _G_ ). 

29 

The twisted chiral ring of two-dimensional _N_ = (2 _,_ 2) supersymmetric gauge theories plays a very important role in many different contexts such as the Bethe/Gauge correspondence [21,75–77]. Of particular interest to us is that the twisted chiral ring determines the quantum cohomology of the gauge theory Higgs branch. Specifically, for massive and isolated vacua in a generic flavor symmetry background, the twisted chiral ring is one-loop exact and gives the equivariant quantum cohomology ring of the Higgs branch [6]. 

To illustrate the concepts, we focus on a two-dimensional _N_ = (2 _,_ 2) supersymmetric gauge theory with gauge group U(1). The spectrum consists of the _N_ = (2 _,_ 2) chiral multiplets _ϕ_<sup>_I_</sup> , _I_ = 1 _, . . . , n_ + 1, with gauge charges one and with the canonical U(1)<sup>_n_+1</sup> -flavor symmetry.<sup>13</sup> For this basic example of the two-dimensional _N_ = (2 _,_ 2) supersymmetric U(1)gauge theory the Higgs branch is the projective space P<sup>_n_</sup> . For a generic flavor background the one-loop exact twisted superpotential _W_ reads [6, 22, 38, 76]<sup>14</sup> 



<!-- Start of picture text -->
n +1<br>1<br>W 2d( σ ) = � ( σ  +  νI ) (log( σ  +  νI )  − 1) + 2 π i  t σ , t  = 2 π i ( −ξ  + 2 π i ϑ ) . (2.107)<br>I =1<br><!-- End of picture text -->

Here _σ_ is the complex scalar field of the two-dimensional twisted chiral super-field strength of the U(1)-vector multiplet. The field _σ_ and the constants _νI_ , _I_ = 1 _, . . . , n_ +1, parametrize the Coulomb branch and the flavor background of the two-dimensional gauge theory, respectively, and _t_ is the complexified Fayet–Iliopoulos parameter. In this effective twisted superpotential the logarithmic terms arise at one loop, whereas the last term corresponds to the tree-level twisted superpotential. 

The twisted chiral ring of the described two-dimensional _N_ = (2 _,_ 2) supersymmetric gauge theory becomes the polynomial ring of the complex scalar field _σ_ modulo the relation 



<!-- Start of picture text -->
n +1<br>∂σW 2d = 0 ⇒ � ( σ  +  νI ) =  Q with Q  = e − 2 π i t , (2.108)<br>I =1<br><!-- End of picture text -->

such that we arrive at the well-known equivariant quantum cohomology ring [25] 



<!-- Start of picture text -->
QHT • (P n )  ≃ C[ σ, νI ][[ Q ]] � ( σ  +  νI )  − Q , (2.109)<br>�� nI =1+1 �<br><!-- End of picture text -->

where _σ_ becomes the hyperplane class _c_ 1( _O_ (1)P _n_ ) and _νI_ are the characters of the canonical (C<sup>_∗_</sup> )<sup>_n_+1</sup> -action on the homogeneous coordinates of the projective space P<sup>_n_</sup> . 

This simple example already illustrates the correspondence between supersymmetric gauge theories and geometry of its Higgs branch. Namely, the flavor symmetry of the gauge theory realizes a group action on the Higgs branch target space, such that the flavor background parameters become the equivariant parameters of the quantum cohomology of the Higgs branch target space. 

> 13The diagonal U(1)-flavor subgroup of the flavor symmetry U(1) _n_ +1 coincides with the U(1)-gauge symmetry and hence is redundant. Nevertheless, it is convenient to include this symmetry in the flavor group U(1)<sup>_n_+1</sup> as well. 

> 14The one-loop correction _W_ 2d,1-loop to the effective twisted superpotential _W_ 2d depends on the energy scale Λ, i.e., _W_ 2d,1-loop =<sup>�</sup> _I_<sup>(</sup><sup>_σ_+</sup><sup>_νI_)</sup> �log<sup>_<u>σ</u>_</sup><sup><u>+</u></sup> Λ<sup>_<u>νI</u>_</sup> _−_ 1�. Here we set the energy scale Λ to one. 

30 

Let us now consider the three-dimensional _N_ = 2 supersymmetric U(1)–gauge theory with ( _n_ + 1) chiral multiplets of charge one and flavor symmetry U(1)<sup>_n_+1</sup> . For a vanishing flavor background the semi-classical Higgs branch target space is again the projective space P<sup>_n_</sup> . Compactified on a circle _S_<sup>1</sup> of radius _R_ the resulting effective _N_ = (2 _,_ 2) twisted superpotential reads 



<!-- Start of picture text -->
n +1<br>W 3d( σ ) = � � σ  +  νI + i k log σ  +  νI + i k − 1 + 2 π i  t σ . (2.110)<br>I =1 k∈ Z � R �� � R � �<br><!-- End of picture text -->

Here the effective two-dimensional complex scalar field _σ_ = _σ_ R + _R_<sup><u>i</u></sup> � _S_<sup>1</sup><sup>_A_is the real scalar field</sup> _σ_ R of the three-dimensional _N_ = 2 vector multiplet complexified with the U(1) Wilson line modulus along the space-time circle _S_<sup>1</sup> . In a similar fashion the three-dimensional real Fayet– Iliopoulos _ξ_ R and the three-dimensional real flavor backgrounds _ν_ R _,I_ get complexified to the effective two-dimensional complex Fayet–Iliopoulos parameter _t_ and the complexified flavor background parameters _νI_ . The infinite sum over the integers _k_ in the twisted superpotential _W_ 3d occurs due to the Kaluza–Klein modes of the three-dimensional _N_ = 2 chiral multiplets along the space-time circle _S_<sup>1</sup> . The resulting effective two-dimensional _N_ = (2 _,_ 2) chiral Kaluza–Klein multiplets carry a twisted mass because of their discrete momenta _Rk_<sup>along</sup> the compact space-time circle _S_<sup>1</sup> of radius _R_ , which enter in at the one-loop level of the quantum-corrected twisted superpotential _W_ 3d. 

The twisted superpotential (2.110) determines the twisted chiral ring relations<sup>15</sup> 



<!-- Start of picture text -->
n +1<br>∂σW 3d = 0 ⇒ � � log σ  +  νI + i k =  − 2 π i t . (2.111)<br>I =1 k∈ Z � R �<br><!-- End of picture text -->

The infinite sum over the Kaluza–Klein modes can be regularized with the Hurwitz _ζ_ -function as<sup>16</sup> 



<!-- Start of picture text -->
� log σ  +  νI + i k ∼ reg log �1  − e 2 πR ( σ + νI )� , (2.112)<br>� R �<br>k∈ Z<br><!-- End of picture text -->

> 15The three-dimensional _N_ = 2 gauge theory depends on a choice of Chern–Simons terms [14, 15, 70, 77]. The stated twisted chiral ring relations arise from a standard choice of such terms. 16Using 



<!-- Start of picture text -->
1<br>k � ∈ Z log ( a ( k  +  b ))  ∼ reg − d d z �� k∈ Z ( a ( k + b )) z ������ z =0 =  − d d z � ζ ( z, b ) +  ζ ( z,  1  − b )� � ��� z =0 + i π ζ (0 ,  1  − b ) ,<br><!-- End of picture text -->

in terms of the Hurwitz _ζ_ -functions _ζ_ ( _z, u_ ) =<sup>�+</sup> _k_ =0<sup>_∞_</sup> ( _z_ +1 _u_ )<sup>_z_with</sup><sup>_ζ_(0</sup><sup>_, u_)=</sup> <u>12</u><sup>_−u_andtheLechformula</sup> <u>d</u> Γ( _u_ <u>)</u> d _z_<sup>_ζ_(</sup><sup>_z, u_)</sup><sup>_|z_=0= log</sup> � _~~√~~_ 2 _π_ � one obtains 



<!-- Start of picture text -->
� log ( a ( k  +  b ))  ∼ reg log �1  − e 2i πb � .<br>k∈ Z<br><!-- End of picture text -->

31 

such that we arrive at the twisted chiral ring relation 



<!-- Start of picture text -->
n +1<br>� �1  − e 2 πR ( σ + νI )� =  Q with Q  = e − 2 π i t . (2.113)<br>I =1<br><!-- End of picture text -->

Upon identifying the factor e<sup>2</sup><sup>_πR_(</sup><sup>_σ_+</sup><sup>_νI_)</sup> with _P_ Λ _I_ , where _P ≃O_ ( _−_ 1)P _n_ is the tautological line bundle over the projective space P<sup>_n_</sup> and Λ _I_ the flavor character, we arrive at the equivariant quantum K theory ring [13, 75, 78, 79] 



<!-- Start of picture text -->
QKT (P n )  ≃ C[ P ± 1 ,  Λ ± I 1][[ Q ]] � (1  − P Λ I )  − Q , (2.114)<br>�� nI =1+1 �<br><!-- End of picture text -->

Let us now consider the generalization to a four-dimensional _N_ = 1 supersymmetric gauge theory compactified on the torus _Tτ_<sup>2, such that each four-dimensional chiral field yields</sup> a double Kaluza–Klein tower of effective two-dimensional _N_ = (2 _,_ 2) chiral fields that enter in the two-dimensional effective superpotential _W_ 4d. For the four-dimensional _N_ = 1 supersymmetric U(1)-gauge theory with the same chiral field contents as in the previous three-dimensional example, we arrive at the effective twisted chiral superpotential [21, 22, 80] 



<!-- Start of picture text -->
n +1<br>W 4d( σ ) = � � � σ  +  νI + i( k  +  τl )�� log � σ  +  νI + i( k  +  τl )� − 1� + 2 π i  t σ , (2.115)<br>I =1 k,l∈ Z<br><!-- End of picture text -->

where the effective two-dimensional complex scalar field _σ_ arises now from the Wilson line moduli of the two holonomies along the space-time torus _Tτ_<sup>2with complex structure modulus</sup> _τ_ , and where the parameter _t_ is defined as _t_ = _−_ � _Tτ_<sup>2</sup><sup>_F_�+ i</sup><sup>_ξ_vol(</sup><sup>_T_</sup> _τ_<sup>2)withtheU(1)dualfield</sup> strength _F_<sup>�</sup> . Then the resulting twisted chiral superpotential relation reads 



<!-- Start of picture text -->
n +1<br>∂σW 4d = 0 ⇒ � � log � σ  +  νI + i( k  +  τl )� =  − 2 π i t . (2.116)<br>I =1 k,l∈ Z<br><!-- End of picture text -->

We regularize the non-negative Kaluza–Klein modes _l ≥_ 0 and the negative Kaluza–Klein modes _−m_ = _l <_ 0 analogously as in the three-dimensional example with the Hurwitz _ζ_ -functions regularization prescription (2.112), i.e., 



<!-- Start of picture text -->
+ ∞ + ∞<br>� � log � σ  +  νI + i( k  +  τl )� ∼ reg log � �1  − e 2 π ( σ + νI +i τl )� ,<br>k∈ Z l =0 l =0<br>∞ + ∞ (2.117)<br>� � log �( − 1)( −σ − νI + i( k  +  τm )� ∼ reg log � �1  − e 2 π ( −σ−νI +i τm )� ,<br>k∈ Z m =1 m =1<br><!-- End of picture text -->

such that we get altogether with eq. (2.21) the twisted chiral superpotential relation 



<!-- Start of picture text -->
n +1<br>� θ ( syI ;  qτ ) =  Q with s  = e 2 πσ , yI = e 2 πνI , qτ = e 2 πiτ , Q  = e − 2 π i t . (2.118)<br>I =1<br><!-- End of picture text -->

32 

where _s_ and _yI_ are identified with the gauge and flavor symmetry fugacities, respectively. 

We observe that the four-dimensional twisted chiral superpotential relation (2.118) is not consistent as it stands, because it is not invariant with respect to large gauge transformations (2.97) along the space-time torus _Tτ_<sup>2.Namely,thethetafunctions</sup><sup>_θ_(</sup><sup>_syI_;</sup><sup>_qτ_)onthe</sup> left-hand side transform non-trivially, whereas the background parameter _Q_ on the righthand side is a constant.<sup>17</sup> This inconsistency in the description does not come as a surprise, as the four-dimensional gauge theory is ill-defined due to a U(1) gauge anomaly, c.f., with eq. (2.41). By introducing additional four-dimensional chiral multiplets with negative gauge charges _−lj_ , _j_ = 1 _, . . . , a_ , we arrive at the generalized effective twisted chiral superpotential relation 



<!-- Start of picture text -->
� nI =+11 θ ( syI ; qτ )<br>(2.119)<br>� aj =1 θ ( s−lj yn +1+ j ;  qτ ) lj =  Q .<br><!-- End of picture text -->

As the background parameter _Q_ is constant, this relation becomes consistent if the lefthand side is constant as well, which implies that the ratio of theta functions become a holomorphic section of a trivial line bundle over the elliptic curve _Eqτ ,s_ . As _θ_ ( _s_<sup>_k_</sup> _y_ ; _qτ_ ) is a holomorphic section of a line bundle of degree _k_<sup>2</sup> , the ratio of theta functions on the left-hand side (2.119) is a meromorphic section of a degree zero line bundle, if and only if the anomaly constraint (2.41) is fulfilled. Furthermore, if the ratio of theta functions is restricted to those flavor fugacities _yI_ , _I_ = 1 _, . . . , n_ + 1 + _a_ , associated to non-anomalous flavor symmetries (2.103), it is straight forward to check that the left-hand side is indeed invariant under large gauge transformations (2.97), and the ratio of theta functions becomes a holomorphic section of the trivial line bundle over the elliptic curve _Eqτ ,s_ . As a result — upon imposing these anomaly constraints — the variable _Q_ on the right-hand side of eq. (2.119) describes indeed a constant gauge-theory background. 

These stringent consistency conditions arising from eq. (2.119) can be relaxed, if we regard the parameter _Q_ on the right-hand side as a section of a non-trivial line bundle over the elliptic curve _Eqτ ,s_ as well. Recall that the complex fugacity _Q_ defined in eq. (2.38) arises from a background linear multiplet. Turning _Q_ into a section of a non-trivial line bundle over _Eqτ ,s_ thus implies that the background linear multiplet becomes dynamically. We do not further entertain this possibility in this work. 

## **2.9 Ward Identities From Surface Operators** 

The quantum twisted chiral rings of supersymmetric gauge theories relate distinct nonperturbative sectors among each others. More specifically, for two-dimensional _N_ = (2 _,_ 2) supersymmetric gauge theories, the exponent of the variable _Q_ labels the degree of the instanton background, such that the _Q_ -dependent quantum cohomology condition (2.108) relates distinct instanton sectors. Similarly, for the three-dimensional _N_ = 2 supersymmetric gauge theories, the variable _Q_ enumerates the degree of vortex sectors that are non-trivially 

> 17In principle, the relation can be made covariant upon assigning a transformation behavior to _Q_ . Such a modification suggests that the background parameter _t_ becomes part of the dynamics of the gauge theory. As the physics interpretation of such a phenomenon remains subtle, we do not consider this possibility further in this work. 

33 

related in the K-theoretic twisted chiral ring via the _Q_ -dependent quantum K theory constraint (2.113). It is well-established that these quantum twisted chiral ring structures are also encoded in the non-perturbative partition functions of these gauge theories. Namely, the hemisphere partition functions of two-dimensional _N_ = (2 _,_ 2) gauge theories fulfills a differential equation with respect to the variable _Q_ [33–35], whereas the _S_<sup>1</sup> _×D_<sup>2</sup> -partition function of three-dimensional _N_ = 2 gauge theories obeys a certain difference equation [10, 13, 32, 81]. These equations enjoy a physical interpretation in terms of Ward identities of point-like operators and of line operators, respectively. In the context of the quantum twisted chiral ring relations of four-dimensional _N_ = 1 supersymmetric gauge theories, the _Tτ_<sup>2</sup><sup>_× D_2partition</sup> function connects the quantum twisted chiral ring to Ward identities among surface operators in terms of difference equations in a similar fashion. 

For the four-dimensional _N_ = 1 gauge theory _T_ given in Table 2.1, the derived vortex partition function (2.99) arises from the degree _d_ vortex contributions (2.98), which obey the recursion relation 



<!-- Start of picture text -->
F vor ,d +1( s, qτ , q, y ) = � aj =1 � lkj =1 θ ( yj + n +1 s−lj qd lj + k− 1+q j / 2;  qτ ) F vor ,d ( s, qτ , q, y ) . (2.120)<br>� nJ +1=1 θ ( yJ sq−d− 1+q ϕ/ 2;  qτ )<br><!-- End of picture text -->

From the _q_ -difference operator _q_<sup>_Q∂Q_</sup> and more generally from the _q_ -difference operator function _f_ ( _q_<sup>_Q∂Q_</sup> ) (built from an analytic function _f_ ) acting on the variable _Q_ as 

_q_<sup>_αQ∂Q_</sup> _· Q_<sup>_d_</sup> = _q_<sup>_αd_</sup> _Q_<sup>_d_</sup> _, f_ ( _q_<sup>_αQ∂Q_</sup> ) _· Q_<sup>_d_</sup> = _f_ ( _q_<sup>_αd_</sup> ) _· Q_<sup>_d_</sup> for any _α, d ∈_ Z _,_ (2.121) 

we define for the gauge theory _T_ the difference operator 



<!-- Start of picture text -->
n +1 a lj<br>L q = � θ ( yJ sq −Q∂Q +q ϕ/ 2 ;  qτ )  − Q � � θ ( yj + n +1 s −lj q lj Q∂Q + k− 1+q j / 2 ;  qτ ) . (2.122)<br>J =1 j =1 k =1<br><!-- End of picture text -->

As a consequence of the recursion relation (2.120), this difference operator annihilates the sum of vortex degree _d_ contributions, i.e., 



<!-- Start of picture text -->
L q � F vor ,dQ d = 0 . (2.123)<br>� d +=0 ∞ �<br><!-- End of picture text -->

We now give a physical interpret to the difference equation (2.123) associated to the gauge theory _T_ . As discussed in the context of three-dimensional _N_ = 2 supersymmetric gauge theories in ref. [13], the difference equations (2.123) annihilating the _S_<sup>1</sup> _× D_<sup>2</sup> -partition function enjoys the interpretation of a Ward identity among line operators, as the action of a _q_ -difference operator corresponds to inserting a Wilson line along the circle _S_<sup>1</sup> at the origin of the disk _D_<sup>2</sup> . These considerations can be generalized to the _Tτ_<sup>2</sup><sup>_×ε_</sup> 1<sup>_,ε_</sup> 2<sup>_D_2partition function</sup> of four-dimensional _N_ = 1 supersymmetric gauge theories, where the difference operators L _q_ encode Ward identities among _N_ = (0 _,_ 2) surface defects along the space-time torus _Tτ_<sup>2at</sup> the tip of the disk _D_<sup>2</sup> . As derived in Section 2.6 (imposing Neumann boundary conditions for all chiral fields) we arrive for the partition function at the expression 



<!-- Start of picture text -->
1 d s 1<br>Z 4d( Q, qτ , q, y ) = log  q log  Q ·  log  s F matter( qτ , q, y, s ) , (2.124)<br>2 π i � C s e −<br><!-- End of picture text -->

34 

with the matter integrand of double elliptic Gamma functions 



<!-- Start of picture text -->
n +1 a<br>F matter( qτ , q, y, s ) = � Γ( syIq q ϕ/ 2 ;  q, qτ ) � Γ( s −lj yn +1+ jq q j / 2 ;  q, qτ ) . (2.125)<br>I =1 j =1<br><!-- End of picture text -->

The contour _C_ is chosen in such a way that the contributing residues to the integral in the _s_ -plane yield the vortex contributions at degree _d_ , namely for 



<!-- Start of picture text -->
s  =  yI − 1 q−d− q ϕ/ 2 with I = 0 , . . . , n  + 1 , d ∈ N0 . (2.126)<br><!-- End of picture text -->

Viewing the difference operator (2.123) as an identity between the vortex sectors at degree _d_ and degree _d_ + 1, it amounts to comparing the poles at _yI_<sup>_−_1</sup><sup>_q−d−_q</sup><sup>_ϕ/_2withthepolesat</sup> _yI_<sup>_−_1</sup><sup>_q−d−_1</sup><sup>_−_q</sup><sup>_ϕ/_2,whichdifferbytheshiftoftheintegrationvariablefrom</sup><sup>_s_to</sup><sup>_sq_.Suchashift</sup> realizes the functional relation of the integrand of the form 



<!-- Start of picture text -->
� nJ +1=1 θ ( yJ sq q ϕ/ 2; qτ )<br>F matter( qτ , q, y, sq ) = F matter( qτ , q, y, s ) . (2.127)<br>� aj =1 � lkj =1 θ ( yj + n +1 s−lj q−k +q j / 2;  qτ )<br><!-- End of picture text -->

Assuming further that the residues (2.126) are invariant with respect to the redefinition _s �→ sq_ — which is the case for a suitable choice of the contour _C_ and together with a properly chosen flavor fugacities — we have the integral identity 



<!-- Start of picture text -->
d s 1 d s 1<br>� C s e − log  q log  Q ·  log  s F matter( qτ , q, y, sq ) = � C s e − log  q log  Q ·  log  s F matter( qτ , q, y, s ) . (2.128)<br><!-- End of picture text -->

It further implies the integral relation 



<!-- Start of picture text -->
d s 1 � nJ +1=1 θ ( yJ sq q ϕ/ 2; qτ )<br>0 = � C s e − log  q log  Q ·  log  s � Q − � aj =1 � lkj =1 θ ( yj + n +1 s−lj q−k +q j / 2;  qτ ) � F matter( qτ , q, y, s ) .<br>(2.129)<br><!-- End of picture text -->

According to the discussion in Section 2.2, the second contribution of a ratio of theta functions enjoys the interpretation as an insertion of a _N_ = (0 _,_ 2) BPS surface defect with elliptic genus _I_ 2d( _qτ , q, y, s_ ), such that the integral identity becomes 



<!-- Start of picture text -->
d s 1<br>0 = � C s e − log  q log  Q ·  log  s ( Q − I 2d( qτ , q, y, s ))  F matter( qτ , q, y, s ) . (2.130)<br><!-- End of picture text -->

Hence, the insertion of a _N_ = (0 _,_ 2) BPS surface defect with elliptic genus _I_ 2d( _qτ , q, y, s_ ) is equivalent to reducing the vortex degree by one. Furthermore, the integration kernel of the identity (2.129) can be obtained from _q_ -difference operator L _q_ by first using 



<!-- Start of picture text -->
a lj a lj<br>Q � � θ ( yj + n +1 s −lj q lj Q∂Q + k− 1+q j / 2 ;  qτ ) = � � θ ( yj + n +1 s −lj q lj Q∂Q−k +q j / 2 ;  qτ ) Q ,<br>j =1 k =1 j =1 k =1<br><!-- End of picture text -->

35 

and then dividing by<sup>�</sup><sup>_a_</sup> _j_ =1 � _lkj_ =1<sup>_θ_(</sup><sup>_yj_+</sup><sup>_n_+1</sup><sup>_s−ljqljQ∂Q−k_+q</sup><sup>_j/_2;</sup><sup>_qτ_)andsetting</sup><sup>_Q∂Q→_0.This</sup> shows that the _q_ -difference operators L _q_ of four-dimensional _N_ = 1 gauge theories physically realize Ward identities among _N_ = (0 _,_ 2) BPS surface defects. 

Let us finally remark that the _q_ -difference equation (2.122) realizes the quantum twisted chiral ring relation (2.119) in the limit _q →_ 1. This reflects the fact that in derivation of the quantum twisted chiral ring relations in Section 2.8, the (non-anomalous) U(1) _R_ symmetry is not used. However, as discussed in the context of the vortex partition function on the space-time background _Tτ_<sup>2</sup><sup>_×ε_</sup> 1<sup>_,ε_</sup> 2<sup>_D_2the symmetry associated to the fugacity</sup><sup>_q_is essential for</sup> the definition of the vortex partition function. As a consequence the quantum twisted chiral ring relations (2.119) are enhanced to the _q_ -difference equation (2.122) associated to vortex partition function. Conversely — analogously as in ref. [13] for three-dimensional _N_ = 2 supersymmetric gauge theories — we can explicitly calculate from the _q_ -difference operators (2.122) the quantum twisted chiral ring relations of four-dimensional _N_ = 1 supersymmetric gauge theories. 

# **3 Equivariant Elliptic Cohomology and the Thom Sheaf** 

In this section, we introduce classical equivarant elliptic cohomology. Our exposition is tailored towards the applications we have in mind. On the one hand this means to highlight the differences between K theory and elliptic cohomology, and on the other hand, we want to provide the tools to use push-forwards and localization in the rest of this paper. We start out with a discussion of the simplest possible geometry: the point. Even in this simple example, one can understand that while K theoretic rings correspond to affine spaces, elliptic cohomology enforces a generalization, replacing affine space by projective schemes. A slightly more involved example is C with a U(1) action. Physically this models a single flavor, and hence serves as building block for a larger class of models. Mathematically, it can be viewed as a vector bundle over a point, providing the simplest example of a bundle. We discuss the Thom isomorphism in K theory for this example, and show how it fails in elliptic cohomology. Generalizing, the Thom isomorphism is provided by a Thom class, whose pull back along the zero section of the vector bundle yields the Euler class. 

In equivariant localization, the Euler class features prominently as its inverse relates integrals over the full range to that of the fixed point sets. We investigate integration and push-forward for equivariant elliptic cohomology, with the conclusion, that push-forwards require a twist by the Thom sheaf. In K theory, this is trivial, in elliptic cohomology it is not. We propose a concrete form of the elliptic Euler class and a prescription for the pushforward in elliptic cohomology. We will make extensive use of this when discussing elliptic quantum cohomology. 

## **3.1 The Simplest Case: The Point** 

The simplest geometry one may imagine is a single point. K theory describes equivalence classes of vector bundles. If the geometry is just a point, a vector bundle reduces to a vector 

36 

space, and its equivalence class is given by its dimension. Furthermore, we can take tensor products of vector spaces and vector bundles, so that K theory has a ring structure. In the equivariant case, the vector spaces are equipped with a group action, and the ring structure comes from the tensor product of representations, such that 



<!-- Start of picture text -->
KG ( pt ) =  R ( G ) ,<br><!-- End of picture text -->

where _R_ ( _G_ ) is the representation ring of the group. It can also be regarded as the ring of characters. Most relevant for us in this paper is the abelian case, where _G_ = _T_ = U(1)<sup>_r_</sup> and we get 



<!-- Start of picture text -->
KT ( pt ) = Z[ χ 1 ± 1 , . . . , χ± r 1] .<br><!-- End of picture text -->

Throughout this paper, we complexify by tensoring with C and write 



<!-- Start of picture text -->
KT ( pt ) = C[ u 1 ± 1 , . . . , u± r 1] . (3.1)<br><!-- End of picture text -->

In algebraic geometry, we are instructed to associate spaces to rings, such that the geometric space is the spectrum of the ring. For K theory of a point, it means 



<!-- Start of picture text -->
Spec  KT ( pt ) = (C ∗ ) r . (3.2)<br><!-- End of picture text -->

We can furthermore interpret this space in terms of line bundles on _S_<sup>1</sup> , which are characterized by their holonomies Hom( _π_ 1( _S_<sup>1</sup> ) _, T_ )<sup>_∼_</sup> = _T_ . 

The starting point for our discussion of elliptic cohomology is eq. (3.2). In the rank one case, Spec( _K_ U(1)( _pt_ )) is simply C<sup>_∗_</sup> . Elliptic cohomology instructs us to ‘periodify’ the Spec of the corresponding K theory by dividing out _qτ_<sup>Z.Thisisthemultiplicativeversionofthe</sup> more familiar additive construction, where the elliptic curve is obtained as C _/_ (Z + _τ_ Z), and _qτ_ and _τ_ are related by _qτ_ = e<sup>2</sup><sup>_π_i</sup><sup>_τ_</sup> . In the simple example, this yields 



<!-- Start of picture text -->
Ell U(1)( pt ) = C ∗ /qτ Z ∼ =  Eq τ .<br><!-- End of picture text -->

For higher rank, one gets 



<!-- Start of picture text -->
EllT ( pt ) ∼ =  Eq r τ .<br><!-- End of picture text -->

This is no longer the spectrum of a ring, so we cannot go back to any elliptic cohomology ring. Furthermore, there are no interesting global holomorphic functions on _Eqτ_ . To obtain something interesting, we instead have to consider sections of line bundles. On the level of sections, we still have a possibility to multiply, however, if we multiply two sections of line bundles, then the result will be a section of the tensor product of the two initial line bundles. 

Extrapolating the fact that (3.2) may be interpreted in terms of _S_<sup>1</sup> bundles, we may now regard _Eqτ_ as the moduli space of degree zero U(1) line bundles on _Eqτ_ 



<!-- Start of picture text -->
Bun 0 U(1) ( Eq τ )  ∼ =  Eq τ ,<br><!-- End of picture text -->

and similarly for higher rank 



<!-- Start of picture text -->
Bun 0 U(1) r ( Eq τ )  ∼ =  E q r τ . (3.3)<br><!-- End of picture text -->

37 

This is indeed also useful for generalizations to other spaces. 

We omit at this point a separate discussion of equivariant cohomology, as over C we can relate K theory and cohomology theory via the Chern character. In particular, it relates line bundles to their first Chern class, ch( _L_ ) = e<sup>_c_1(</sup><sup>_L_)</sup> . Equivariant cohomology of a point becomes 



<!-- Start of picture text -->
HT • ( pt ) = C[ u 1 , . . . , ur ] .<br><!-- End of picture text -->

## **3.2 General Case** 

Consider now equivariant K theory in the more general case, _KT_ ( _X_ ). Examples we have in mind are projective space, as well as total spaces of bundles over projective space. K theory ‘decategorifies’ the derived category of coherent sheaves, taking equivalence classes. The space of equivalence classes inherits a monoidal structure from the original category, and, including formal differences, forms a ring, the Grothendieck ring. In the equivariant case, the K theory classes originate from equivariant vector bundles. The K theory ring associated to a point acts naturally on this ring, as we can tensor representations in _R_ ( _T_ ) with equivariant bundles. 

Algebraically, K theory is thought of as a category of _OX_ modules. For a point, _OX_ = _pt_ = C and we recover (virtual) vector spaces, the case discussed in the previous paragraph. The product structure is inherited from the relative tensor product over _OX_ . The action of _KT_ ( _pt_ ) is given by the ordinary tensor product over the field C. This means that equivariant K theory exhibits a ring as well as a module structure. We are hence instructed to associate a space (Spec of K-theoretical ring) to a space _X_ with a _T_ action. On the level of spaces, the action of _KT_ ( _pt_ ) on _K_ ( _X_ ) translates to the (decategorification of the) fiber product. Also the ring structure may be interpreted in this way: the relative tensor product of _OX_ modules _M_ 1 and _M_ 2 over _OX_ corresponds to the fiber product Spec _M_ 1 _×X_ Spec _M_ 2 on the geometric side. 

To generalize to elliptic cohomology, our starting point is the idea that equivariant cohomology theories can be thought of in terms of ‘spaces’, which in the case of elliptic cohomology are no longer spectra of rings. The precise formulation is that _EllT_ is a functor from _T_ -spaces to ‘spaces that are acted on by _EllT_ ( _pt_ )’ 



<!-- Start of picture text -->
EllT ( ∗ ) :  { T-spaces X} → (super) schemes over EllT ( pt ) . (3.4)<br><!-- End of picture text -->

_EllT_ is covariant in _T_ and _X_ . Let us elaborate on the target category. If there was an elliptic cohomology ring, then the right hand side would be its Spec. Since there is no such ring, the target is not an affine scheme, but rather a more general projective scheme. ‘Super’ refers to the possibility that there can be odd elements in cohomology, which however do not show up in the simple examples we consider in this paper. The functor in particular associates _ET_<sup>_∼_</sup> = _E_<sup>_r_</sup> to the point. For a general _T_ -space _X_ , the projection _X → pt_ induces a map _EllT_ ( _X_ ) _→ Ell_ ( _pt_ ), since the functor is covariant. This allows us to see _EllT_ ( _X_ ) as a sheaf over _EllT_ ( _pt_ ), which in turn is the moduli space of _T_ -bundles over _E_ . One difference between K theory and elliptic cohomology is that elliptic cohomology is no longer the Grothendieck ring of a single category. However, as we pointed out, the tensor product in K theory can be understood in terms of fiber products, and this point of view can be generalized to more general schemes. 

38 

The work of Grojnowski [82] provides a concrete construction of this sheaf in terms of fixed point sets in _X_ of subgroups of _T_ . To give a flavor of the construction, Grojnowski gives a prescription how to associate to any point _a ∈ ET_ a subgroup _T_ ( _a_ ) _⊂ T_ . While _ET_ does not act on _X_ , _T_ ( _a_ ) does, and the fiber at _a_ is determined in terms of the fixed point set _X_<sup>_T_(</sup><sup>_a_)</sup> of _T_ ( _a_ ). More precisely, the stalk at _a_ is 



<!-- Start of picture text -->
EllT ( X ) a =  HT ( X T ( a ) ) ⊗O C r ( O C r )0 ,<br><!-- End of picture text -->

where _O_ C _r,_ 0 is the local ring of germs of holomorphic functions at 0 on C<sup>_r_</sup> . 

For a generic point _a ∈ ET_ , the subgroup _T_ ( _a_ ) is the full group. Of interest are the ‘torsion points’ in _ET_ , whose defining property is that their elements become trivial if applied a finite number of times. In additive notation, the element 0 of an elliptic curve is an example and _T_ (0) is trivial, such that the stalk at zero is _HT_<sup>_•_(</sup><sup>_X_)</sup><sup>_⊗O_</sup> C<sup>_r_(</sup><sup>_O_</sup> C<sup>_r_)0.</sup> 

The local patches of the sheaf _EllT_ ( _X_ ) are built from the fixed point data _X_<sup>_T_(</sup><sup>_a_)</sup> . We refer to refs. [83–85] for more detailed accounts of Grojnowki’s construction, including a prescription of how to glue the different patches to a full sheaf. 

The work of Ginzburg–Kapranov–Vasserot takes a more abstract point of view on equivariant elliptic cohomology. They regard equivariant elliptic cohomology as a sheaf on the moduli space of _T_ -bundles, and characterize it axiomatically. Their perspective on the geometry given by a single point is provided by eq. (3.3). Their work goes beyond the case of abelian groups, and they show that in the abelian case it agrees with Grojnowski’s construction. 

Finally, Lurie takes further steps in abstraction [86], and ties the subject of elliptic cohomology closer to recent developments in derived algebraic geometry. 

In a one-line summary, following the lectures [87], one can learn a lot about equivariant elliptic cohomology by regarding it as ‘periodified K theory’, i.e., 



<!-- Start of picture text -->
.<br>EllT ( X ) = Spec( KT ( X )) /qτ Hom(C ∗,T ) (3.5)<br><!-- End of picture text -->

This is a rough picture, where one also has to replace ‘functions’ by ‘sections of line bundles’. 

## **3.3 Thom Isomorphism and Euler Classes** 

An important difference between equivariant K theory and elliptic cohomology is the fact that for K theory (and also ordinary equivariant cohomology) there exists a Thom isomorphism. Very roughly, the Thom isomorphism relates the compactly supported cohomology (or K theory) of the total space of a vector bundle to that of its base. The basic idea is to ‘integrate over the fiber’. A more precise discussion requires to introduce mathematical machinery around the concepts of Thom spaces, Thom class and Thom sheaf. We will be somewhat loose in our discussion, referring to ref. [87] for a mathematical discussion, and instead explain what the individual notions mean in the very simple example of a one dimensional U(1) equivariant vector bundle over a point. We take the U(1)-action on C to have weight 1 and use the notation C1 for this. 

To understand the difference between K theory and elliptic cohomology, we first compute the Thom space of this bundle. Geometrically, one starts with the normal bundle to the zero 

39 

section embedding of the base into the total space of the vector bundle. One then collapses infinity to a point. An algebraic construction for this can be found in ref. [87], where 



<!-- Start of picture text -->
Thom( V  ) = P X ( V ⊕ C) / P X ( V  ) ,<br><!-- End of picture text -->

for a vector bundle _V_ over a base _X_ . Here, the hyperplane P _X_ ( _V_ ) that is taken out refers to the collapsed space at infinity. Further, P _X_ refers to a projective closure. In our example, this prescription reduces to 



<!-- Start of picture text -->
Thom(C1) = P(C1  ⊕ C0) / P(C1) ,<br><!-- End of picture text -->

where the C0 refers to a weight 0 action and should be regarded as _O_ ( _pt_ ). Note that the space in the numerator inherits a U(1) action from the original space, and it is isomorphic to P<sup>1</sup> . The space in the denominator is simply a point, as it is the projectivization of a onedimensional space that we need to collapse, so P(C1) = _{∞}_ . Collapsing it does not change the topology of P<sup>1</sup> , but makes the point at _∞_ a distinguished base point and we obtain 



<!-- Start of picture text -->
Thom(C1) = P1 /{∞} ,<br><!-- End of picture text -->

where, again, the slash refers to the collapsing. As the space inherits a U(1) action, we can now compute its equivariant K theory. It is different than the K theory of P1, as we collapsed the point, and hence restrict the K theory to those classes that vanish at the base point. We hence obtain 



<!-- Start of picture text -->
K U(1)(P 1 /{∞} ) ∼ = (1  − u − 1 ) R (U(1)) .<br><!-- End of picture text -->

This is isomorphic to _K_ U(1)( _pt_ )! The isomorphism, called Thom isomorphism, is in this special case given by multiplication with (1 _− u_<sup>_−_1</sup> ). The isomorphism is given by multiplication with the Thom class. For a general vector bundle, the Euler class is the pullback of the Thom class along the zero-section. We record that the K-theoretic Euler class for our example is 



<!-- Start of picture text -->
e K = (1  − u − 1 ) .<br><!-- End of picture text -->

An explicit calculation of elliptic cohomology for our example, as well as the more general weight _n_ case, can be found in ref. [84], using the gluing prescription of ref. [82], with the result 



<!-- Start of picture text -->
EllU (1)(Thom(C1)) =  OE ( − [0]) .<br><!-- End of picture text -->

Here, _OE_ ( _−_ [0]) denotes the line bundle corresponding to the divisor at the identity point of the elliptic curve. Its characteristic section is the _θ_ function _θ_ ( _u, qτ_ ). A first lesson we learn at this point is that<sup>18</sup> 



<!-- Start of picture text -->
(1  − e 2 πiz )  ↔ θ ( z, τ )<br><!-- End of picture text -->

when passing from K-theory to elliptic cohomology. 

> 18See refs. [83,87] for relevant discussions on this point. Another way to see theta function as elliptic Euler class is applying the localization calculation in ref. [88]. 

40 

To make the last statements more precise, we first identify the space in which _e_<sup>_K_</sup> = (1 _− u_<sup>_−_1</sup> ) lives, 



<!-- Start of picture text -->
e K (C ∗ )(:= 1  − u − 1 )  ∈ Hom O C ∗ ( O ( − [0]C ∗ ) , O C ∗ ) . (3.6)<br><!-- End of picture text -->

Connecting to our previous discussion, one would further expect that in equivariant elliptic cohomology, the corresponding cohomology of the Thom space P(C1 _⊕_ C0) _/_ P(C1) is the ideal sheaf 



<!-- Start of picture text -->
Ell U(1)(P(C1  ⊕ C0) / P(C1)) =  Ell U(1)(P 1 /{∞} ) =  OE ( − [0] E ) .<br><!-- End of picture text -->

In particular, one would want to regard the elliptic Euler class as a global section in<sup>19</sup> 



<!-- Start of picture text -->
Hom OE ( OE ( − [0] E ) , OE ) = Γ( E ;  OE ([0] E )) ,<br><!-- End of picture text -->

analogously to the K theoretic discussion. 

Note that in elliptic cohomology _EllU_ (1)( _pt_ ) = _OE_ , the structure sheaf on the elliptic curve. We in particular find that there is no Thom isomorphism! Instead, we need to twist by a non-trivial line bundle to go from the elliptic cohomology of the Thom space of a vector bundle to the one of the point. 

## **3.4 The Point of View of Localization** 

Localization essentially relates cohomology at a fixed locus to that of the full space. In our paper, we focus our attention on abelian groups and isolated fixed points. Let us quickly recall how localization works in ordinary equivariant cohomology. For an abelian group, the equivariant cohomology of a point is 



<!-- Start of picture text -->
HT • ( pt ) = C[ u 1 , . . . , ur ] ,<br><!-- End of picture text -->

and its spectrum is C<sup>_r_</sup> . The ring acts on the equivariant cohomology of another space _X_ . Once one localizes away from torsion part of the module _HT_<sup>_•_(</sup><sup>_X_)overthebasering</sup><sup>_H_</sup> _T_<sup>_•_(</sup><sup>_pt_)</sup> equivariant cohomology is determined by what happens at the fixed point locus _X_<sup>_T_</sup> , i.e. 



<!-- Start of picture text -->
HT • ( X )  ⊗ C[ u 1 ,...u r ] C( u 1 , . . . ur ) =  H T • ( X T )  ⊗ C[ u 1 ,...u r ] C( u 1 , . . . ur ) .<br><!-- End of picture text -->

Here, C( _u_ 1 _, . . . ur_ ) is the field of fractions. By tensoring with it, we localize away from the torsion part of _HT_<sup>_•_(</sup><sup>_X_).Theequationexpressesthatequivariantcohomologyisexpressedby</sup> equivariant cohomology of the fixed locus — once one allows for division of the equivariance parameters _ui_ . 

For ordinary cohomology, Atiyah–Bott fixed-point theorem says that integration of equivariant differential forms on _X_ can be reduced to an integration over the fixed point locus _X_<sup>_T_</sup> of the group action 



<!-- Start of picture text -->
f ∗ α<br>α  =<br>� X � X T eT ( N ) ,<br><!-- End of picture text -->

> 19The explicit realizations of the elliptic Euler class in terms of theta functions is ambiguous up to factors _qτ_<sup>_α_,</sup><sup>_α∈_Z.AnalogouslyasinSection2.7suchambiguitiescomefromdifferentchoicesoflocaltrivialization</sup> of the line bundle _OE_ ([0]) and are therefore geometrically unimportant. 

41 

where _f_ denotes the inclusion _f_ : _X_<sup>_T_</sup> _→ X_ , and _f_<sup>_∗_</sup> _α_ the pullback of the differential form to the fixed point set. _eT_ ( _N_ ) denotes the Euler class of the normal bundle to the fixed point locus _X_<sup>_T_</sup> . It is invertible after localization, and the identity on _HT_<sup>_•_canbeexpressedas</sup> 



<!-- Start of picture text -->
1<br>1 =  f∗ eT ( N ) f ∗ .<br><!-- End of picture text -->

The Euler class enters the integration formula, since it is the pullback of the Thom class. It summarizes the contributions of the normal bundle to the integration. For any _X_ , we denote by _π_<sup>_X_</sup> the map _X → pt_ . The push-forward in cohomology is _π∗_<sup>_X_:</sup><sup>_H_</sup> _T_<sup>_•_(</sup><sup>_X_)</sup><sup>_→H_</sup> _T_<sup>_•_(</sup><sup>_pt_).It</sup> corresponds to the integration of a class _α ∈ HT_<sup>_•_(</sup><sup>_X_).The above integration formula can then</sup> be stated as 



<!-- Start of picture text -->
f ∗ α<br>π∗ X =  π ∗ X T eT ( N ) .<br><!-- End of picture text -->

Consider a _T_ action with weights _ai_ . In this case the Euler class is given by 



<!-- Start of picture text -->
eT ( N ) = �( ai ) . (3.7)<br>i<br><!-- End of picture text -->

Similarly, localization theorems hold in equivariant K theory and equivariant elliptic cohomology where the Euler class has to be chosen accordingly. As we discussed in the last section, in equivariant K theory it is given by 



<!-- Start of picture text -->
e K T ( N ) = �(1  − e −ai ) , (3.8)<br>i<br><!-- End of picture text -->

and in equivariant elliptic cohomology: 



<!-- Start of picture text -->
e ell T ( N ) = � θ ( e −ai ;  q ) , (3.9)<br>i<br><!-- End of picture text -->

which is a section of the non-trivial line bundle over the underlying scheme in equivariant elliptic cohomology. 

In contrast to the case of equivariant cohomology and K theory, the push-forward in equivariant elliptic cohomology needs to be twisted by the Thom sheaf. To motivate this, we start from our simple example C1, which already exhibits the main features. The simplest push-forward would be the one to a point, so we consider an equivariant map _f_ : C1 _→ pt_ and its push-forward _f∗_<sup>_ell_</sup> in elliptic cohomology. Elliptic cohomology is homotopy invariant [89]. Thus, we expect that _Ell_ C _∗_ (C1) _≃Ell_ C _∗_ ( _pt_ ), as C1 is contractible to a point. _Ell_ C _∗_ ( _pt_ ) is given by _OE_ . On the other hand, we explained in the previous section that the push-forward is given in terms of the Euler class, which in the case of elliptic cohomology is a _θ_ -function with non-trivial transformation properties. To remedy this situation, we need to compensate for the non-trivial transformation properties, multiplying with a section of a meromorphic line bundle _L_ . Summarizing, the push-forward _f∗_<sup>_ell_</sup> in equivariant elliptic cohomology becomes 



<!-- Start of picture text -->
1<br>f∗ ell (= e ell (C1) ) : Ell C ∗ (C1)  ⊗L ≃OE ⊗L →Ell C ∗ ( pt )  ≃OE , (3.10)<br><!-- End of picture text -->

42 

In order for the push-forward (3.10) to exhibit the correct transformation properties, <u>1</u> _e_<sup>_ell_</sup> (C1) should be valued in meromorphic sections Γ _mero_ ( _E_ ; _L_<sup>_−_1</sup> ) and _L_ = _OE_ ([0] _E_ ). 

We see in this simple example that the push-forward in equivariant elliptic cohomology requires a twist by a line bundle. This line bundle is called Thom sheaf and is denoted by Θ(C1). 

An immediate generalization is the case of higher dimensional vector spaces with different weights 



<!-- Start of picture text -->
V = � C ai . (3.11)<br><!-- End of picture text -->

The required twist appearing in the push-forward (3.10) is by the tensor product of line bundles _⊗iLi_ . Here, _Li_ is line bundle over _Eqτ_ with one of its global sections the Euler class _θ_ ( _u_<sup>_−ai_</sup> ; _qτ_ ). Rather obviously in this class of simple example, the Thom sheaf should satisfy 



<!-- Start of picture text -->
Θ �� C ai � = � Θ(C ai ) .<br><!-- End of picture text -->

In more generality, these novel phenomena in equivariant elliptic cohomology have been addressed in ref. [89]. We refer to it for general constructions and properties of the Thom sheaf. Let us simply state that for a general _T_ -equivariant map 



<!-- Start of picture text -->
f :  X → Y , (3.12)<br><!-- End of picture text -->

the equivariant push-forward needs to be twisted by a non trivial Thom sheaf valued in Pic( _EllT_ ( _X_ )): 



<!-- Start of picture text -->
f∗ :  EllT ( X )  ⊗ Θ( −Nf )  →EllT ( Y  ) , Nf =  f ∗ TY ⊖ TX ∈ KT ( X ) . (3.13)<br><!-- End of picture text -->

Θ satisfies Θ( _V_ 1 _⊕ V_ 2) = Θ( _V_ 1) _⊗_ Θ( _V_ 2) (which is an abstraction of the observations discussed around eq. (3.11)) and can be regarded as a group homomorphism 



<!-- Start of picture text -->
Θ :  KT ( X )  → Pic( EllT ( X )) . (3.14)<br><!-- End of picture text -->

_Nf_ is the normal bundle associated to the map _f_ . For the explicit construction and description of Thom sheaf and the map Θ, we refer the readers to the original paper [89]. In this paper, we focus on _XH_ whose T-fixed loci are isolated points. With the help of localization techniques in equivariant elliptic cohomology, Thom sheaves of type (3.4) and the associated Euler classes play a central role in our calculations. 

To conclude, equivariant localization in elliptic cohomology requires a twist given by related Thom sheaf, and this Thom sheaf can be topologically non-trivial. 

## **3.5 Comparison With Physics** 

Our toy example suggests a direct relation between equivariant elliptic cohomology and _N_ = (0 _,_ 2) surface defects. Indeed, we discussed how the supersymmetric index of a free chiral multiplet with a U(1) action inherited from the bulk transform as sections of line bundles. 

43 

This statement implies that the physical theory exhibits an anomaly, which is global from the point of the _N_ = (0 _,_ 2) theory, but a gauge anomaly from the perspective of the fourdimensional _N_ = 1 theory. 

From the mathematical side, we see that the appearance of the non-trivial sections originates from the fact that there is a non-trivial Thom sheaf. This is a feature of equivariant elliptic cohomology. At the classical, geometric level, there is of course nothing wrong with this. The problem arises once one tries to pass to the yet-to-be-defined version of quantum elliptic cohomology. Whatever its final interpretation and formulation will be, it requires us to deform ‘products of sections’ by numbers. If that is to make sense, then those products need to transform trivially. To see the restrictions explicitly, we have to consider topologically non-trivial configurations. This is the purpose of the next sections. 

# **4 Towards a Mathematical Formulation of the Vortex Partition Function** 

In this section, we outline a mathematical interpretation of the physical results obtained in Section 2. For this, it is necessary to move to a framework that goes beyond classical elliptic cohomology, as we expect quantum mechanical effects from the non-perturbative sector. The aim of the current section is to outline a mathematical argument for the vortex partition function 



<!-- Start of picture text -->
Z ell<br>vor = � Q d Z vor; d ,<br>d≥ 0<br><!-- End of picture text -->

and to motivate an elliptic version of Givental’s I function. 

Our strategy is to relate the vortex partition function to the moduli space of quasimaps from a curve to a target space _XH_ , which physically is the Higgs branch. In the case of quantum K theory, the starting point of the discussion is the moduli space of quasimaps with one marked point. The K-theoretic vortex partition function is then given by 



<!-- Start of picture text -->
Z K<br>vor = � Q d evd,∗ ( O vir ) .<br>d≥ 0<br><!-- End of picture text -->

It requires the formulation of an evaluation map that uses the marked point to map the moduli space of quasimaps to _XH_ , as well as the existence of a virtual structure sheaf. Such sheafs, or their associated virtual classes, are important in the context of integration theory on moduli spaces such as the moduli space of stable maps or the moduli space of quasimaps. These moduli spaces are in particular singular and the virtual structure sheaf can be viewed as a method to develop an integration and intersection theory on them. For K theory, the virtual structure sheaf is constructed in ref. [90]. 

Furthermore, the construction of the K-theoretic vortex partition function makes use of the symmetries of the problem and applies localization arguments. As the relevant quasimap moduli spaces are non-compact [87, 91], equivariant localization techniques for K-theoretic vortex partition functions are necessary rather than just a convenient technical tool. 

44 

We subsequently extrapolate the arguments to the elliptic case and conjecture the form of the vortex partition function, which in the case of elliptic cohomology becomes a meromorphic section of a Thom sheaf. We use the same toolbox as for K theory. In particular, symmetry and localization arguments are still available, though different since localization requires a twist by the Thom sheaf. To conclude our argument, we conjecture that a virtual object exists also in elliptic cohomology. The precise definition or form does not affect our arguments. 

Let us however comment on the possibility to invoke concepts of derived algebraic geometry to study the virtual objects we need, as initially proposed by Kontsevich [92]. Derived concepts have proven useful whenever an actual dimension does not agree with the expected, or virtual, dimension. The construction of Lee [90] is revisited from that perspective in ref. [93]. In particular, they obtain the virtual structure sheaf in terms of an actual structure sheaf on its derived enhancement. It is suggestive that these ideas generalize to the elliptic case, in the sense that it would be natural to consider the Thom sheaf of the structure sheaf on the derived enhancement. Interpreting this again in terms of the _virtual_ structure sheaf, one is led to introduce a Thom sheaf associated with the virtual structure sheaf. This is a natural proposal for the virtual object in elliptic cohomology. 

The remaining part of this section is organized as follows. To start, we review the moduli space of quasimaps and explain how it encodes the ultra-violet data of the physical system. We further elaborate on its mathematical definition and properties and hint why it is the right framework to formulate generalized difference equations, as we proposed in the previous section. We then proceed and formulate the K-theoretic vortex partition functions via localization. Following an analogous strategy, we propose the form of the elliptic vortex partition function. 

## **4.1 The Moduli Space of Quasimaps** 

**Motivation and Definition:** A mathematical model for Higgs branch of a supersymmetric gauge theory has as its basic ingredients the compact gauge group _G_ and the matter representations _V_ . In many cases the Higgs branch can also be described by a geometric invariant theory (GIT) quotient with respect to the complexified gauge group _G_ C, see for instance ref. [94]. The Higgs branch _XH_ can then be regarded as the stable locus of the quotient stack _YH_ 



<!-- Start of picture text -->
XH ⊂ YH := [ V/G C] . (4.1)<br><!-- End of picture text -->

For our main example _T_ of Section 2, the Higgs branch _XH_ is given by the symplectic quotient (2.44), which also enjoys the description in terms of a GIT quotient 



<!-- Start of picture text -->
XH = � Hom(C n ,  C)  ⊕ Hom(C ,  C a )� //  C ∗ := � Hom(C n ,  C)  ⊕ Hom(C ,  C a )�s / C ∗ , (4.2)<br>where � Hom(C n ,  C)  ⊕ Hom(C ,  C a )�s is the stable locus of V = Hom(C n,  C)  ⊕ Hom(C ,  C a ).<br>The stack YH reads<br><!-- End of picture text -->



<!-- Start of picture text -->
YH = [Hom(C n ,  C)  ⊕ Hom(C ,  C a ) / C ∗ ] . (4.3)<br><!-- End of picture text -->

The difference between _XH_ and _YH_ is that the construction of _XH_ requires a choice of stability condition that relates to the parameter _ζ >_ 0, such that the unstable locus is excluded before 

45 

passing to the quotient. For _ζ >_ 0 the unstable locus is given by _ϕ_<sup>1</sup> 0<sup>=</sup><sup>_. . ._=</sup><sup>_ϕn_+1=0with</sup> the variables _φ_<sup>_i_</sup> unconstrained. From the orbits of the unstable locus _ϕ_<sup>1</sup> = _. . . , ϕ_<sup>_n_+1</sup> = 0 the quotient _YH_ contains ‘stacky’ points that are not contained in _XH_ . As a consequence, the GIT quotient _XH_ is a ‘conventional’ geometric space, whereas the algebraic quotient _YH_ is a stack. 

Associated to the GIT quotient _XH_ there are different moduli spaces of maps 



<!-- Start of picture text -->
f : P 1 → XH , (4.4)<br><!-- End of picture text -->

that are given by different stability conditions. Two prominent examples are stable maps and quasimaps. While stable maps are preferred in string theory, quasimaps naturally appear in gauge theory as discussed below. 

**Quasimaps:** Here we give a brief and non-rigorous description of the theory of quasimaps [95–97]. To start, consider a genus _g_ curve _Cg,m_ with at most nodal singularities and _m_ marked points. A quasimap _Cg,m →_ [ _M/G_ ] is defined to be a principal _G_ -bundle _P → C_ together with a section _f_ of the associated _M_ bundle _P ×G M → C_ whose base locus _f_<sup>_−_1</sup> ( _M_ unstable) is zero-dimensional and disjoint from nodes and marked points. To unpack this definition, consider the abelian rank one gauge group _G_ = C<sup>_∗_</sup> and _M_ = C<sup>_n_</sup> with _M //_ C<sup>_∗_</sup> = P<sup>_n−_1</sup> . In this case, the unstable locus is 0 _∈_ C<sup>_n_</sup> and we have _M //_ C<sup>_×_</sup> _⊂_ [C<sup>_n_</sup> _/_ C<sup>_∗_</sup> ]. In that case, principal C<sup>_∗_</sup> bundles are equivalent to line bundles over _C_ . Furthermore, the associated line bundle is _L ×_ C _×_ C<sup>_n_</sup> _≃ L_<sup>_⊕n_</sup> . A section _f_ of _L_<sup>_⊕n_</sup> takes the form 



<!-- Start of picture text -->
f = ( f 1 , . . . , fn ) , fi ∈ H 0 ( C, L ) .<br><!-- End of picture text -->

Instead of imposing _f_ ( _C_ ) _⊂ M //_ C<sup>_∗_</sup> = P<sup>_n−_1</sup> , for quasimaps one allows a finite number of points _x ∈ C_ taking values _f_ ( _x_ ) = 0 _∈_ [C<sup>_n_</sup> _/_ C<sup>_∗_</sup> ]. 

Let us emphasize that quasimaps naturally have a degree — originating from the Picard lattice Pic( _V // G_ C) of _V // G_ C — which is given by 



<!-- Start of picture text -->
L ∈ Pic( V // G C) , deg  f = c 1( f ∗ L ) . (4.5)<br>� C<br><!-- End of picture text -->

We will discuss the difference equation of vortex partition function associated with this grading structure at the end of Section 4.3. 

As indicated above, one may specify a number of marked points _x_ 1 _, . . . , xk ∈ C_ . For the physics applications that we have in mind, the relevant case is _C_ = P1 and the target space _XH_ , the classical Higgs branch of the gauge theory _T_ . In this case, the grading of quasimaps is the same as the grading given in terms of the second homology class [ _f∗_ (P<sup>1</sup> )] = _β ∈ H_ 2( _XH_ ; Z). 

For a homology class _β ∈ H_ 2( _XH_ ; Z), the quasimap moduli space _QM_ 0 _,k_ ( _XH_ ; _β_ ) is given by 



<!-- Start of picture text -->
f : (P 1 , x 1 , . . . , xk ∈ P 1 )  → YH, f ( x 1 ,...,k )  ∈ XH, [ f∗ (P 1 )] =  β ∈ H 2( XH ; Z) , (4.6)<br><!-- End of picture text -->

46 

together with the condition that: 



<!-- Start of picture text -->
Only finitely many points x ∈ P 1 such that f ( x ) ∈/ XH . (4.7)<br><!-- End of picture text -->

That is to say, only a finite number of points in P<sup>1</sup> gets mapped to ‘stacky’ points in _YH_ . We refer to these points as defect points. These points must not coincide with the marked points. Using the grading, we can decompose 



<!-- Start of picture text -->
QM 0 ,k ( XH ) =  ⊔d≥ 0 QM 0 ,k ( XH ;  d ) . (4.8)<br><!-- End of picture text -->

As we will explain, the physically relevant case for us is _k_ = 1. The moduli space of quasimaps has many nice properties. 

- _QM_ 0 _,_ 1( _XH_ ) admits an equivariant action by the group _TF ×_ C<sup>_∗_</sup> _q_<sup>.Here,</sup><sup>_TF_physically</sup> corresponds to the flavor symmetry group of the theory, which also naturally acts on _XH_ . C<sup>_∗_</sup> _q_<sup>isthesymmetrythatrotatesthesourceP1withfixedpoints0</sup><sup>_, ∞_andacts</sup> trivially on _XH_ . The C<sup>_∗_</sup> _q_<sup>fixedpointsin</sup><sup>_QM_0</sup><sup>_,_1(</sup><sup>_XH_)aregivenbyquasimaps</sup><sup>_f_that</sup> only map 0 to the unstable locus, i.e., _YH \ XH_ . 

- _QM_ 0 _,_ 1( _XH_ ) has the following natural map provided by the marked point: 



<!-- Start of picture text -->
ev :  QM 0 , 1( XH )  → XH<br><!-- End of picture text -->

This map is _TF ×_ C<sup>_∗_</sup> _q_<sup>equivariant.Werefertoitsrestrictionsto</sup><sup>_QM_0</sup><sup>_,_1(</sup><sup>_XH_;</sup><sup>_d_)as</sup><sup>_evd_.</sup> 

**Physical Origin of Quasimaps:** Based on the gauge theory _T_ , in Section 2.4 we discussed the physics of vortices form a geometric point of view. We argued that vortex solutions arose only for vanishing expectation values of the negatively charged fields, which led to the reduced Higgs branch _XH,_ red _≃_ P<sup>_n_</sup> of the gauge theory _T_ . Vortex solutions of degree _d_ were described in eq. (2.51) in terms of the flag _ϕ_ : _O_ ( _−d_ ) _�→O_<sup>_⊕_(</sup><sup>_n_+1)</sup> , where the embedding _ϕ_ is concretely specified by ( _n_ + 1) polynomials (2.49) of degree _d_ . We further discussed in Section 2.4 common zeros of the embedding _ϕ_ , and we referred to such field configurations as small vortices that appear at the boundary of the vortex moduli space. 

In the context of the moduli space of quasimaps, a small vortex correspond to base point of the quasimap, whereas the quasimap sends the marked point _∞∈_ P<sup>1</sup> properly to the Higgs branch _XH_ . As the boundary _∂D_<sup>2</sup> of the spacetime disk _D_<sup>2</sup> _⊂ Tτ_<sup>2</sup><sup>_×ϵ_</sup> 1<sup>_,ϵ_</sup> 2<sup>_D_2collapses</sup> to the marked point _∞∈_ P<sup>1</sup> in the quasimap description, the image of the marked point in the Higgs branch _XH_ describes the Higgs vacuum of the gauge theory. As a consequence, since defect points of vortices can be arbitrarily close to the boundary while remaining in the interior of the disk _D_<sup>2</sup> , we see from a physics point of view that the marked point cannot coincide with defect points, which thus furnishes an open condition. From this observation we see that the quasimap moduli space _QM_ 0 _,_ 1( _XH_ ) is non-compact. 

Finally, we note that the mathematically equivariant push-forward in eq. (4.10) with respect to the C<sup>_∗_</sup> _q_<sup>-symmetry,hasaphysicalcounterpartinthespace-timegeometry</sup><sup>_T_</sup> _τ_<sup>2</sup><sup>_×ε_</sup> 1<sup>_,ε_</sup> 2 _D_<sup>2</sup> , as BPS _N_ = (0 _,_ 2) surface defects along the torus _Tτ_ are localized at the center of the disk _D_<sup>2</sup> . 

47 

## **4.2 Vortex Partition Function and Quasimaps** 

As the moduli space _QM_ 0 _,_ 1( _XH_ ) is in general non-compact, the symmetries discussed above are important to formulate the vortex partition function with equivariant localization techniques in the context of equivariant cohomology, K theory, or elliptic cohomology. Specifically, we define the push-forward<sup>20</sup> 



<!-- Start of picture text -->
ev∗ = � Q d evd,∗ with evd,∗ : E ( QM 0 , 1( XH ;  d ))  → E ( XH ) , (4.9)<br>d≥ 0<br><!-- End of picture text -->

where _E_ ( _−_ ) refers to a generalized cohomology theory. There are three important choices 



<!-- Start of picture text -->
• E ( − ) =  HT • F × C ∗ q ( − ): TF ×  C q ∗ -equivariant cohomology theory.<br>• E ( − ) =  KTF × C ∗q ( − ): TF ×  C q ∗ -equivariant K theory.<br>• E ( − ) =  EllT ∗ F × C ∗ q ( − ): TF ×  C q ∗ -equivariant elliptic cohomology theory.<br><!-- End of picture text -->

With the defined push-forward (4.9), the vortex partition function is formulated as 



<!-- Start of picture text -->
Z vor = � Q k Z vor ,k = � Q k evd,∗ ( 1 vir ) ∈ E ( XH )[[ Q ]] . (4.10)<br>d≥ 0 d≥ 0<br><!-- End of picture text -->

In this mathematical context _Q_ is now a formal variable. Furthermore, we assume the existence of a virtual fundamental object **1**<sup>vir</sup> , which is constructed for quantum cohomology in ref. [98] and for quantum K theory in ref. [90], but remains an assumption for quantum elliptic cohomology. 

In the following, we discuss the computation of the evaluation map (4.10) using equivariant localization techniques. Before we explicitly carry out this computation for our main example of the gauge theory _T_ , we outline the general strategy. 

We compute the push-forward _evd,∗_ ( **1**<sup>_vir_</sup> ) by applying equivariant localization according to the commutative diagram 



<!-- Start of picture text -->
ι 1<br>q<br>QM 0 , 1( XH ;  d ) TF × C ∗ QM 0 , 1( XH ;  d )<br>evd T evd (4.11)<br>XHTF × C ∗ q ι 2 XH<br><!-- End of picture text -->

where 

• _XHTF ×_ C<sup>_∗_</sup> _q_ and _QM_ 0 _,_ 1( _XH_ ; _d_ )<sup>_TF ×_C</sup> _q_<sup>_∗_</sup> are the _TF ×_ C<sup>_∗_</sup> _q_<sup>fixedlocioftheHiggsbranch</sup><sup>_XH_</sup> and the quasimap moduli space _QM_ 0 _,_ 1( _XH_ ; _d_ ), respectively. For our main example _T_ , the fixed points _XHTF ×_ C<sup>_∗_</sup> _q_ are the points _p_ 1 = [1 : 0 : _. . ._ : 0] _, . . . , pn_ +1 = [0 : 0 : 

> 20More precisely, since we apply equivariant localization to the push-forward _ev∗_ , it should be defined with a localized version _E_ C _∗q_ ( _QM_ 0 _._ 1( _XH , d_ )) _loc_ of _E_ C _∗q_ ( _QM_ 0 _._ 1( _XH , d_ )). We omit the subscript _loc_ here and in the following. 

48 

_. . ._ : 1] in the base P<sup>_n_</sup> at the zero section of the bundle _E_ , whereas the fixed quasimaps _QM_ 0 _,_ 1( _XH_ ; _d_ )<sup>_TF ×_C</sup> _q_<sup>_∗_</sup> are _f_ 1 = [ _z_<sup>_d_</sup> : 0 : _. . ._ : 0] _, . . . , fn_ +1 = [0 : 0 : _. . ._ : _z_<sup>_d_</sup> ] with _fI_ ( _∞_ ) = _pI_ and contracting to the basepoint _fI_ (0) _∈/ XH_ , _I_ = 1 _, . . . , n_ = 1. Thus, the image of the marked point _∞∈_ P provides a canonical identification between the fixed quasimaps _fI_ and the fixed points _pI_ . 

- _q_ and _X TF ×_ C<sup>_∗_</sup> _q_ into the 

- • _ι_ 1 and _ι_ 2 are the embeddings of the fixed loci _QM_ 0 _,_ 1( _XH_ ; _d_ )<sup>_TF ×_C</sup><sup>_∗_</sup> _H_ quasimap moduli space _QM_ 0 _,_ 1( _XH_ ; _d_ ) and into the Higgs branch _XH_ , respectively. 

- _evd_<sup>_T_istherestrictionofthemap</sup><sup>_evd_tothefixedloci.Thus,theevaluationmap</sup><sup>_ev_</sup> _d_<sup>_T_</sup> identifies fixed points in _QM_ 0 _,_ 1( _XH_ ; _d_ ) and with fixed points in _XH_ , as detailed for the example _T_ . 

Applying equivariant localization to the diagram (4.11) gives 



<!-- Start of picture text -->
evd,∗ =  ι 2 ,∗ ◦ evd, T ∗ ◦ ι− 1 ,∗ 1 , (4.12)<br><!-- End of picture text -->

such that 



<!-- Start of picture text -->
evd,∗ ( 1 vir d ) =  ι 2 ,∗ ◦ ev d, T ∗ ◦ ι− 1 , 1 ∗ ( 1 d vir)<br>e E ( NXH ,I ) 1<br>=<br>� � (4.13)<br>I∈ Fixed points e E ( NQM,I ) = I∈ Fixed points e E ( NQM vir ,I ⊖NX H ,I ) .<br><!-- End of picture text -->

Here _NXH ,I_ and _NQM_<sup>_vir_</sup> _,I_<sup>arethe(virtual)normalbundlesofthe</sup><sup>_I_-thfixedpointin</sup><sup>_XH_</sup> and _QM_ 0 _,_ 1( _XH_ ; _d_ )). Furthermore, _e_<sup>_E_</sup> ( _NQM_<sup>vir</sup> _,I_<sup>)and</sup><sup>_eE_(</sup><sup>_NX_</sup> _H_<sup>_,I_)arethe(multiplicative)Euler</sup> classes of these bundles in equivariant generalized cohomology theory _E_ ( _−_ ). 

## **4.3 Explicit Computation for the Quasimap Moduli Space** 

The next step is to determine for the example of the gauge theory _T_ the sections of the normal bundles _NQM_<sup>_vir_</sup> _,I_<sup>and</sup><sup>_NX_</sup> _H_<sup>_,I_at the fixed loci of the quasimap moduli space</sup><sup>_QM_0</sup><sup>_,_1(</sup><sup>_XH_;</sup><sup>_d_) and</sup> the Higgs branch _XH_ . Recall that according to eqs. (2.48) and (4.1) the relevant quasimaps are 



<!-- Start of picture text -->
a<br>f : P 1 ��� XH = Tot( ⊕jO ( −lj )  → P n ) ⊂ YH = � C −lj ⊕ C1 n +1 C ∗ . (4.14)<br>�� j =1 �� �<br><!-- End of picture text -->

Let the hyperplane bundle _L_ = _O_ P _n_ (1) of the projective space P<sup>_n_</sup> be the generator of the Picard group Pic( _XH_ ), then the degree of quasimap (4.14) is given by 



<!-- Start of picture text -->
deg  f = (4.15)<br>�P 1  f ∗ ( c 1( L )) = �P 1  f ∗ ( c 1( O P n (1))) = �P 1  O P1( d ) =  d .<br><!-- End of picture text -->

We now work out the action of the symmetry group _TF ×_ C<sup>_∗_</sup> _q_<sup>onthemodulistack</sup><sup>_YH_and</sup> hence on the quasimap moduli space: 

49 

- The characters of the symmetry group _TF_ are _yI_ , _I_ = 1 _, . . . , n_ + 1, for the summand C<sup>_n_</sup> 1<sup>+1</sup> and _yn_ +1+ _j_ , _j_ = 1 _, . . . , a_ , for the summand<sup>�</sup> _j_<sup>C</sup><sup>_−l_</sup> _j_<sup>.ThesymmetryfactorC</sup> _q_<sup>_∗_</sup> acts trivially on the vector space<sup>�</sup><sup>_a_</sup> _j_ =1<sup>C</sup><sup>_−l_</sup> _j_<sup>_⊕_C</sup> 1<sup>_n_+1</sup> . 

- While the symmetry _TF_ acts trivially on the domain curve P<sup>1</sup> of the quasimap (4.14), the symmetry C<sup>_∗_</sup> _q_<sup>actsonP1as</sup> 



<!-- Start of picture text -->
C ∗ q : [ u  :  v ]  ∈ P1 �→ [ qu  :  v ]  ∈ P1 , (4.16)<br><!-- End of picture text -->

where we have introduced homogeneous coordinates [ _u_ : _v_ ] for P<sup>1</sup> such that the marked point in terms of the affine coordinate _z_ =<sup>_<u>u</u>_</sup> _v_<sup>at</sup><sup>_z_=</sup><sup>_∞_.</sup> 

- According to eq. (4.14) the _TF ×_ C<sup>_∗_</sup> _q_<sup>-group action on the quasimap moduli space is now</sup> obtained according from pre-composition of the C<sup>_∗_</sup> _q_<sup>-actiononthedomaincurveP1and</sup> from post-composition of the _TF_ -action on the codomain _XH_ . 

On the Higgs branch _XH_ , each summand C _−lj_ gives rise to a line bundle _O_ P _n_ ( _−lj_ ) together with _n_ +1 line bundles _O_ P _n_ (1) from the summand C1<sup>_n_+1</sup> . Therefore, the virtual tangent bundle of the quasimap moduli space at the point _f_ given by a quasimap (4.14) reads 



<!-- Start of picture text -->
H 0 (P 1 , f ∗ TXH )  ⊖ H 1 (P 1 , f ∗ TXH ) , (4.17)<br><!-- End of picture text -->

where each component has an explicit description. Namely, with eq. (4.14) each quasimap can be viewed as a map from P<sup>1</sup> into the quotient stack _YH_ , which in turn corresponds to a map from P<sup>1</sup> into the vector space<sup>�</sup> _j_<sup>C</sup><sup>_−l_</sup> _j_<sup>_⊕_C</sup> 1<sup>_n_+1</sup> modulo C<sup>_∗_</sup> -equivalences. 

The map _f_ has the components _f_ = ( _fj_ ( _u, v_ ); _FI_ ( _u, v_ )), where _fj_ , _j_ = 1 _, . . . , a_ , and _FI_ , _I_ = 1 _, . . . , n_ + 1, take values in C _−lj_ and C1, respectively. Upon taking the GIT quotient, the vector space components C _−lj_ and C1 become the line bundles _O_ P _n_ ( _−lj_ ) and _O_ P _n_ (1) over the base P<sup>_n_</sup> of _XH_ , such that the deformation part _H_<sup>0</sup> (P<sup>1</sup> _, f_<sup>_∗_</sup> _TXH_ ) and obstruction part _H_<sup>1</sup> (P<sup>1</sup> _, f_<sup>_∗_</sup> _TXH_ ) of the virtual tangent bundle become with _f_<sup>_∗_</sup> ( _O_ P _n_ (1)) = _O_ P1( _d_ ) 



<!-- Start of picture text -->
n +1 a n +1<br>H 0 (P 1 , f ∗ TXH )  ≃ � H 0 (P 1 ;  O ( d ))  ⊕ � H 0 (P 1 ;  O ( −dlj ))  ≃ � H 0 (P 1 ;  O ( d )) ,<br>I =1 j =1 I =1<br>n +1 a a (4.18)<br>H 1 (P 1 , f ∗ TXH )  ≃ � H 1 (P 1 ;  O ( d ))  ⊕ � H 1 (P 1 ;  O ( −dlj ))  ≃ � H 1 (P 1 ;  O ( −dlj )) .<br>I =1 j =1 j =1<br><!-- End of picture text -->

Here we use that only positive line bundles over P<sup>1</sup> have global holomorphic sections, i.e., dim _H_<sup>0</sup> (P<sup>1</sup> _, O_ ( _k_ )) = _k_ +1 for _k ≥_ 0 and dim _H_<sup>0</sup> (P<sup>1</sup> _, O_ ( _k_ )) = 0 for _k <_ 0. Hence, only the line bundles _O_ P1( _d_ ) contribute to the deformation part of the virtual tangent bundle. Moreover, Serre duality _H_<sup>1</sup> (P<sup>1</sup> _, O_ ( _k_ )) _≃ H_<sup>0</sup> (P<sup>1</sup> _, O_ ( _−k −_ 2))<sup>_∨_</sup> implies dim _H_<sup>1</sup> (P<sup>1</sup> _, O_ ( _k_ )) = _−k −_ 1 for _k ≤ −_ 1 and dim _H_<sup>1</sup> (P<sup>1</sup> _, O_ ( _k_ )) = 0 for _k ≥−_ 1, such that only the negative line bundles _O_ ( _−dlj_ ) contribute to the obstruction part of the virtual tangent bundle. 

As a result the quasimap moduli space _QM_ 0 _,_ 1( _XH, d_ ) is the same as _QM_ 0 _,_ 1(P<sup>_n_</sup> _, d_ ) because they share the same deformation bundle. However, the line bundles _O_ ( _−lj_ ) in _XH_ introduce obstructions that modify the virtual fundamental class of the quasimap moduli spaces associated to the Higgs branch _XH_ compared to the quasimap moduli space of the projective space P<sup>_n_</sup> . 

50 

**The deformation bundle** _H_<sup>0</sup> (P<sup>1</sup> _, f_<sup>_∗_</sup> _TXH_ ) **of quasi map moduli:** The deformation bundle _H_<sup>0</sup> (P<sup>1</sup> _, f_<sup>_∗_</sup> _TXH_ ) is given by _FI_ ( _u, v_ ) _∈_ Γ(P<sup>1</sup> ; _O_ P1( _d_ )), _I_ = 1 _, .., n_ +1, modulo the C<sup>_∗_</sup> -action _s ∈_ C<sup>_∗_</sup> : ( _F_ 1( _u, v_ ) _, . . . , Fn_ +1( _u, v_ )) _�→_ ( _s_<sup>_−_1</sup> _F_ 1( _u, v_ ) _, . . . , s_<sup>_−_1</sup> _Fn_ +1( _u, v_ )) _._ (4.19) 

As _FI_ ( _u, v_ ) _∈_ Γ(P<sup>1</sup> ; _O_ P1( _d_ )), it can be expanded in terms of monomials of degree _d_ in the homogeneous coordinates _u_ and _v_ 



<!-- Start of picture text -->
FI ( u, v ) =  cI,du d +  . . .  +  cI,ru r v d−r +  . . .  +  cI, 0 v d , I = 1 , . . . , n  + 1 , (4.20)<br><!-- End of picture text -->



<!-- Start of picture text -->
where u r v d−r , r = 0 , . . . , d , form a basis of Γ(P 1 ;  O P1( d )). The C ∗ q -action (4.16) maps<br>C ∗ q : urvd−r �→ qrurvd−r. (4.21)<br><!-- End of picture text -->

The C<sup>_∗_</sup> _q_<sup>-invariantquasimapssatisfy</sup> 



<!-- Start of picture text -->
( F 1( qu, v ) , . . . , Fn ( qu, vr )) =  λ ( q )( F 1( u, v ) , . . . , Fn ( u, vr )) ,<br><!-- End of picture text -->

where _λ_ may depend non-trivially on _q_ . Hence the C<sup>_∗_</sup> _q_<sup>-fixedpointlocusis</sup> 



<!-- Start of picture text -->
� [ c 1 ,r :  c 2 ,r : . . . :  cn +1 ,r ] q r u r v d−r ,<br>r =0 ,...,d<br><!-- End of picture text -->

i.e., a disjoint union of _d_ + 1 copies of P<sup>_n_</sup> . In addition we need to impose the condition that the marked point is mapped to _XH_ . Taking it to be [1 : 0] singles out _r_ = 0. Hence, the C<sup>_∗_</sup> _q_<sup>-fixedlocusofthequasimapmodulispaceofdegree</sup><sup>_d_isthesameasthebaseP</sup><sup>_n_of</sup><sup>_XH_.</sup> In addition, we need to consider the _TF_ action, which the space of maps inherits from the target by postcomposition. Their fixed points are 



<!-- Start of picture text -->
[1 : 0 :  . . . ,  : 0] , . . . ,  [0 :  . . . ,  : 1]  ∈ P n<br><!-- End of picture text -->

labeling _n_ +1 points. On the level of characters, they are singled out by the condition _syI_ = 1, _I_ = 1 _, . . . , n_ + 1. The contributions to the normal bundle to these fixed points come from two places: 



<!-- Start of picture text -->
• cI,r, ∀I ∈{ 1 , .., n + 1 }, r ∈ 1 , .., d . The TF × C ∗ q weights of cI,r is s− 1 y I − 1 qr . Their<br>contribution is<br>n +1 d<br>� � C s− 1 yJ− 1 qr ��� syI =1 . (4.22)<br>J =1 r =1<br><!-- End of picture text -->

• The normal bundle at each fixed point in P<sup>_n_</sup> reads 



<!-- Start of picture text -->
n +1<br>N P n|syI =1 = � C s− 1 yJ− 1 , (4.23)<br>J =1<br><!-- End of picture text -->

which is exactly the _r_ = 0 term from the first contribution. We will remove this part eventually. 

The sum of the two contributions is 



<!-- Start of picture text -->
n +1 d<br>� � C s− 1 yJ− 1 qr ��� syI =1 . (4.24)<br>J =1 r =0<br><!-- End of picture text -->

51 

**The obstruction bundle** _H_<sup>1</sup> (P<sup>1</sup> _, f_<sup>_∗_</sup> _TXH_ ) **of quasi map moduli:** Now we turn to the obstruction bundle of the quasi map moduli space of degree _d_ . Our above analysis showed that the _TF ×_ C<sup>_∗_</sup> _q_<sup>fixedlocusofthequasimapmodulispaceisgivenby</sup><sup>_n_+ 1pointssingled</sup> out by _syI_ = 1. Now we study the _TF ×_ C<sup>_∗_</sup> _q_<sup>weightsoftheobstructionbundleatthesefixed</sup> points. Using Serre duality, we can analyze the one-from contribution with 

_fj ∈ H∂_<sup>0</sup> ¯<sup>_,_1(P1</sup><sup>_, O_(</sup><sup>_−dl_</sup> _j_<sup>))</sup><sup>_≃H_1(P1</sup><sup>_, O_</sup> P<sup>1(</sup><sup>_−dl_</sup> _j_<sup>))</sup><sup>_≃H_0(P1;</sup><sup>_O_</sup> P<sup>1(</sup><sup>_dl_</sup> _j_<sup>_−_2))</sup><sup>_∨,_</sup> _lj >_ 0 _._ (4.25) The above equation does not yet involve the various gradings that we need to take into account. In particular, Serre duality on P<sup>1</sup> involves a pairing between _H_<sup>0</sup> (P<sup>1</sup> ; _O_ P1( _dlj −_ 2)) and _H∂_<sup>0</sup> ¯<sup>_,_1(P1</sup><sup>_, O_(</sup><sup>_−dl_</sup> _j_<sup>))obtainedbywedgingwiththecanonicalsectionandintegratingover</sup> P<sup>1</sup> . This symplectic pairing has a _−_ 1 shift, as C<sup>_∗_</sup> _q_<sup>actsnon-triviallyonderivatives.Onthe</sup> other hand, the weights of the flavor symmetries do not obtain shifts under the duality, and we merely need to take into account a shift by _n_ . Our discussion hence parallels the one from above. Compared to eq. (4.24) we need to replace the degrees _d_ by _dlj −_ 2. The summation over _r_ is thus different for each variable, and accordingly we refer to the different summation variables as _rj_ . The _rj_ summation a priori starts at 0, just as in eq. (4.24). The powers of _q_ get inverted, since Serre duality involves a dual of bundles, and as mentioned, shifted. Furthermore, the weight under the bulk gauge symmetry is given by _−lj_ , so that _s_ comes with this power, and the summation over the flavor representation needs to be shifted to the appropriate range. Taken together, we get for the obstruction bundle 



<!-- Start of picture text -->
a dlj − 2<br>� � C slj yn− +1+1 j q−rj − 1 ��� syI =1 . (4.26)<br>j =1 rj =0<br><!-- End of picture text -->

Note that the powers of _q_ in this sum start at _q_<sup>_−_1</sup> and decrease till _q_<sup>_−dlj_+2</sup> . Now we can combine eqs. (4.22), (4.23) and (4.26) to summarize the weights of the virtual deformation bundle (4.17) at the fixed points _syI_ = 1: 



<!-- Start of picture text -->
d  a dlj − 2 <br>N vir<br>QM,I = � � C s− 1 yJ− 1 qr ��� syI =1 ⊕N P n|syI =1  ⊖ � � C slj yn− +1+1 j q−rj − 1 ��� syI =1<br>� Jn +1=1 r =1 �  j =1 rj =0  (4.27)<br><!-- End of picture text -->

However, recall that we want to construct the BPS vortex partition function with the zero sector normalized to one. This means we need to take out the contribution of the degree zero quasimaps moduli space, which is simply _XH_ . The weights of _TXH_ at the fixed point _syI_ = 1 are 



<!-- Start of picture text -->
a<br>NXH ,I = TXH|syI =1 =  N P n ⊕ � C slj yn− +1+1 j ��� syI =1 . (4.28)<br>j =1<br><!-- End of picture text -->

Hence, we obtain 



<!-- Start of picture text -->
d  a rj = dlj − 1 <br>NQM vir ,I ⊖NX H ,I = � � C s− 1 yI− 1 q r ��� syI =1 ⊖ � � C slj yn− +1+1 j q−rj ��� syI =1<br>� Jn +1=1 r =1 � j =1 0<br>  . (4.29)<br><!-- End of picture text -->

Substituting into eq. (4.13) gives the vortex partition function in an equivariant generalized cohomology theory _E_ ( _−_ ). 

52 

**Difference equation:** Based on the properties of the quasimap moduli space in combination with the Euler class, we observe that the vortex partition functions (4.10) satisfy difference equations. 

The virtual normal bundle with respect to the _TF ×_ C<sup>_∗_</sup> _q_<sup>-fixedpointsof</sup><sup>_QM_(</sup><sup>_XH_;</sup><sup>_d_)for</sup> each degree _d_ are given by eq. (4.29). Together with equivariant localization, they provide another interpretation of Ward identities formed by Wilson lines and surface operators in the three- and four-dimensional case, respectively. We note that: 

- The degree _d_ quasimap (4.20) can be naturally embedded into degree _d_ + 1 quasimap. This embedding is given by sending _u_<sup>_r_</sup> _v_<sup>_d−r_</sup> to _u_<sup>_r_</sup> _v_<sup>1+</sup><sup>_d−r_</sup> . As a result, we have: 



<!-- Start of picture text -->
 a q ( d +1) lj − 1 <br>Nd +1  ⊖Nd|syI = �� Jn +1=1 C s− 1 yJ− 1 qd +1 � ⊖ � j =1 a �= q dlj C s−lj yn− +1+1 j q−a ��� syI =1 (4.30)<br><!-- End of picture text -->

   - = _E_ 1 _,d ⊖E_ 2 _,d ._ 

- The (multiplicative) Euler class _e_ ( _E_ ) in equivariant K theory and equivariant elliptic cohomology satisfies 



<!-- Start of picture text -->
e ( E 1 ,d ⊖E 2 ,d ) = e ( E 1 ,d ) (4.31)<br>e ( E 2 ,d )<br><!-- End of picture text -->

This makes the structure of vortex partition function clear, i.e., 



<!-- Start of picture text -->
.<br>e ( Nd +1) |syI =1 = e ( Nd ) e ( E 1 ,d ) (4.32)<br>e ( E 2 ,d )���� syI =1<br><!-- End of picture text -->

_e_ <u>(</u> _E_ 2 _<u>,d</u>_ <u>)</u> By multiplying _e_ ( _E_ 1 _,d_ )<sup>,wecangofrom(</sup><sup>_d_+1)-vortexsector(degree</sup><sup>_d_+1quasimaps)to</sup> _d_ -vortex sector (degree _d_ quasimaps). There exists a canonical operator L _q_ as function of _q_<sup>_Q∂Q_</sup> such that for every _d ≥_ 0 we get 



<!-- Start of picture text -->
1 1 1<br>=<br>L q Q d +1 Q d +1 (4.33)<br>� e ( Nd +1)� � e ( Nd +1)� ee (( EE 12 ,,dd )) =  Qd +1 e ( Nd ) .<br><!-- End of picture text -->

Hence, the operator L _q −Q_ annihilates the vortex partition function and gives Ward identities in three- and four-dimensions. Note that the above arguments are not special to the example. We have described the structure of the quasimap moduli space in terms of bundles at the beginning of Section 4.1. This description shows that there is a manifest action of the Picard group on the moduli space, relating quasimaps of different degrees. Likewise, the cited property of the Euler class does not depend on the example. 

## **4.4 K-Theoretic Vortex Partition Function and Quasimaps** 

Here we specialize _E_ ( _−_ ) to be the equivariant K theory _KTF ×_ C _∗q_ ( _−_ ). In this case, **1**<sup>_vir_</sup> is the virtual structure sheaf _Od_<sup>vir</sup> _∈ KTF ×_ C _∗q_ ( _QM_ 0 _,_ 1( _XH_ ; _d_ )) [90]. As a result, the K-theoretic vortex partition function is 



<!-- Start of picture text -->
Zvor K = � Q k evd,∗ ( Od vir) ∈ KT F × C ∗ q ( XH ) , (4.34)<br>d≥ 0<br><!-- End of picture text -->

53 

with 

_Od_<sup>vir</sup> _∈ KTF ×_ C _∗q_ ( _QM_ 0 _,_ 1( _XH_ ; _d_ )) _, evd.∗_ : _KTF ×_ C _∗q_ ( _QM_ 0 _,_ 1( _XH_ ; _d_ )) _→ KTF ×_ C _∗q_ ( _XH_ ) _._ (4.35) 

Applying equivariant localization (4.13) yields 



<!-- Start of picture text -->
evd,∗ ( Od vir ) =  ι 2 ,∗ ◦ ev d, T ∗ ◦ ι− 1 , 1 ∗ ( O d vir )<br>e K ( NXH ,I ) 1<br>=<br>� � (4.36)<br>I∈ Fixed points e K ( NQM vir ,I ) = I∈ Fixed points e K ( NQM vir ,I ⊖NX H ,I ) ,<br><!-- End of picture text -->

such that eq. (4.29) gives the K-theoretic vortex partition function 



<!-- Start of picture text -->
n +1 � aj =1 � lrjjd =0 − 1 (1  − s−lj yn +1+ jqrj )<br>Z vor K = � Q d � . (4.37)<br>d≥ 0 I =1 � nJ +1=1 � dk =1 (1  − syJ q−k ) ����� syI =1<br><!-- End of picture text -->

Here we used the fact that K-theoretic Euler class _e_<sup>_K_</sup> ( _V_ ) is _∧_<sup>_∗_</sup> _V_<sup>_∨_</sup> , so for _V_ = _⊕Li_ , _e_<sup>_K_</sup> ( _⊕Li_ ) = � _i_<sup>(1</sup><sup>_−L_</sup> _i_<sup>_∨_).This is exactly the same as vortex partition function of three-dimensional</sup><sup>_N_= 2</sup> supersymmetric gauge theory with the same spectrum as the four-dimensional _N_ = 1 theory _T_ [11,13]. The _q_ -difference operator L _q_ in eq. (4.33) is equivalent to the _q_ -difference operator 



<!-- Start of picture text -->
n +1 a lj − 1<br>Lˆ q = � �1  − syIq −Q∂Q � − Q � � �1  − s −lj yn +1+ jq lj Q∂Q + rj � . (4.38)<br>I =1 j =1 rj =0<br><!-- End of picture text -->

## **4.5 Elliptic Vortex Partition Function and Anomalies** 

Now we lift the above K-theoretic discussion to the case of equivariant elliptic cohomology and propose a mathematical formulation of the vortex partition function of _T_ computed from a physical perspective in Section 2. While there are essential differences between K theory and elliptic cohomology, the main steps required in the calculation in section 4.4 are also available in equivariant elliptic cohomology. Most prominently, we can make use of localization, taking into account a non-trivial Thom sheaf in the definition of the push-forward (3.13). We find that the Thom sheaf is linked to anomalies in four-dimensional _N_ = 1 supersymmetric gauge theories. 

Let us work out the equivariant elliptic cohomology of the Higgs branch _XH_ first. One efficient way is to start with the underlying scheme in K theory and subsequently quotient by _qτ_<sup>Z(inthespiritthat</sup><sup>_Eq_</sup> _τ_<sup>= C</sup><sup>_∗/q_</sup> _τ_<sup>Z,leadingtoeq.(3.5)).TheequivariantKtheoryringis</sup> given by 



<!-- Start of picture text -->
KTF × C ∗q ( XH ) = O �(C ∗ ) rank TF ×  C ∗ q ×  C s ∗ � � (1  − syI ) = 0 . (4.39)<br>� nI =1+1<br><!-- End of picture text -->

To this ring one associates a scheme, which is obtained from 



<!-- Start of picture text -->
Spec( O [(C ∗ ) rank TF ×  C ∗ q ×  C s ∗ ]) = C ∗, rank( TF  )+2 ,<br><!-- End of picture text -->

54 

by cutting out a hypersurface defined by 



<!-- Start of picture text -->
n +1<br>� (1  − syI ) = 0 .<br>I =1<br><!-- End of picture text -->

This equation is satisfied whenever 1 = _syI_ for a single _I_ . Instructed by eq. (3.5), quotienting by _qτ_<sup>Z,theambientschemebecomes21</sup> 



<!-- Start of picture text -->
C ∗,rF  +2 /qτ Z =  Eq τ ,T F × Eq τ ,q × Eq τ ,s . (4.40)<br><!-- End of picture text -->

The scheme _EllTF ×_ C _∗q_ is cut out from this by the equation 



<!-- Start of picture text -->
n +1<br>� θ ( syI ;  qτ ) = 0 . (4.41)<br>I =1<br><!-- End of picture text -->

Indeed, the vanishing locus consists of a union of lines, each of which is the vanishing locus of _syI −_ 1 for a single _I_ , just like in K theory. 

We furthermore have a natural embedding: 



<!-- Start of picture text -->
ι  :  EllTF × C ∗q ( XH )  �→ Eqτ ,TF × Eqτ ,q × Eqτ ,s . (4.42)<br><!-- End of picture text -->

It is more convenient to discuss the extended scheme _Eqτ ,TF × Eqτ ,q × Eqτ ,s_ . The natural mathematical formulation of vortex partition function would be 



<!-- Start of picture text -->
Z vor ell = � Q d Z vor ell ,d , Z vor ell ,d =  evd,∗ ( 1 vir) , (4.43)<br>d≥ 0<br><!-- End of picture text -->

with 



<!-- Start of picture text -->
evd,∗ : Coh ( EllTF × C ∗q ( QM 0 , 1( XH ;  d ))))  →EllTF × C ∗q ( XH ) .<br><!-- End of picture text -->

As we already said, there is no known explicit virtual fundamental object **1**<sup>vir</sup> in elliptic cohomology and we simply assume its existence and denote it by **1**<sup>vir</sup> . A natural candidate for it is the Thom sheaf Θ( _E_ ) associated to the obstruction bundle _E_ ,<sup>22</sup> which takes values in the coherent sheaves over the elliptic scheme _Coh_ ( _EllTF ×_ C _∗q_ ( _QM_ 0 _,_ 1( _XH_ ; _d_ )))), and not just in the structure sheaf _EllTF ×_ C _∗q_ ( _QM_ 0 _,_ 1( _XH_ ; _d_ )). In our case, we can take **1**<sup>vir</sup> = Θ( _E_ ) and the virtual object is taken into account via equivariant localization, i.e., the normal bundle is a virtual bundle, see eq. (4.29). Hence, we now proceed in this way without developing in full generality a definition for the virtual object **1**<sup>vir</sup> in equivariant elliptic cohomology. 

With this in mind, we can now use eq. (4.11) for the elliptic case in order to compute the push-forward _evd,∗_ ( **1**<sup>vir</sup> ) as detailed in the following: 

> 21This scheme has a physical meaning in _T_ , _Eqτ ,TF_ is the moduli of flat _TF_ background on spacetime _Tτ_ 2<sup>,</sup> _Eqτ ,q, Eqτ ,s_ are the moduli of flat Omega background and U(1) gauge holonomy on spacetime _Tτ_<sup>2.</sup> 

> 22Notice that the virtual fundamental sheaf _O_ vir in K theory over the respective moduli space _M_ is, roughly speaking given by the Koszul complex of the obstruction bundle _E_ , i.e., _∧_<sup>_∗_</sup> _E_<sup>_∨_</sup> _∈ K_ 0( _M_ ). The elliptic lift of this class, would be valued in the Thom sheaf Θ( _E_ ) using eq. (3.14), which is valued in the space of coherent sheaves of the underlying scheme _EllT_ ( _M_ ). 

55 



<!-- Start of picture text -->
• Equivariant localization gives evd,∗ =  ι 2 ,∗ ◦ evd, T ∗ ◦ ι 1 − ,∗ 1.<br>• ι − 1 , 1 ∗ is defined by<br><!-- End of picture text -->



<!-- Start of picture text -->
ι − 1 , 1 ∗ :  Coh ( EllT F × C ∗ q ( QM 0 , 1( XH ;  d )))  →<br><!-- End of picture text -->



<!-- Start of picture text -->
EllTF × C ∗q ( QM 0 , 1( XH ;  d ) TF × C q ∗ )  ⊗ Θ( −NQM vir ) . (4.44)<br><!-- End of picture text -->

More precisely, after localization we have 



<!-- Start of picture text -->
s<br>ι − 1 ,∗ 1( s ) = (4.45)<br>e ell ( NQM vir ) ,<br><!-- End of picture text -->

where _NQM_<sup>_vir_isthevirtualnormalbundle(4.27)ofthefixedpointsin</sup><sup>_QM_0</sup><sup>_,_1(</sup><sup>_XH_;</sup><sup>_d_).</sup> • _evd_<sup>_T_isidentity,hence</sup><sup>_ev_</sup> _d,_<sup>_T_</sup> _∗_<sup>=</sup><sup>_id_.</sup> 

• _ι_ 2 _,∗_ is defined as 



<!-- Start of picture text -->
ι 2 ,∗ :  EllTF × C ∗q ( XHTF × C ∗ q )  ⊗ Θ( −NXH )  →EllTF × C ∗q ( XH ) . (4.46)<br><!-- End of picture text -->

After localization we have: 



<!-- Start of picture text -->
ι 2 ,∗ ( η ) =  η · e ell ( NXH ) . (4.47)<br><!-- End of picture text -->

Finally, we get 



<!-- Start of picture text -->
evd,∗ ( 1 vir ) =  ι 2 ,∗ ◦ evd, T ∗ ◦ ι− 1 , 1 ∗ (1  ⊗ Θ( O d vir))<br>e ell ( NXH ,I ) 1<br>=<br>� � (4.48)<br>e ell ( NQM,I ) = e ell ( NQM,I ⊖NXH ,I ) .<br>I∈ Fixed points I∈ Fixed points<br><!-- End of picture text -->

Using eq. (4.29), we have 



<!-- Start of picture text -->
n +1 � aj =1 �0 k = −lj d +1 θ ( s−lj yn +1+ jq−k ;  qτ )<br>Z vor ell = � � Q d . (4.49)<br>I =1 d≥ 0 � nJ +1=1 � dk =1 θ ( syJ q−k ;  qτ ) �����<br>syI =1<br><!-- End of picture text -->

This agrees with the vortex partition function of the gauge theory _T_ derived in the Section 2.5, up to the dependence on the U(1) _R_ charges. The latter is natural as in the mathematical formulation one a priori only sees certain fixed choices, namely R-charges q = 0 for bundle geometry or R-charges q = 2 for superbundle geometry. After shifting the U(1) _R_ charge as is needed for the index counting from the physics perspective (2.37), based on the precise U(1) _R_ charge assignment of theory _T_ , we obtain the vortex partition function derived in last section<sup>23</sup> 



<!-- Start of picture text -->
n +1 � aj =1 �0 k = −lj d +1 θ ( s−lj yn +1+ jq−k +q j / 2;  qτ )<br>Z vor ell = � � Q d . (4.50)<br>I =1 d≥ 0 � nJ +1=1 � dk =1 θ ( syJ q−k +q I / 2;  qτ ) ����� syI q q I / 2 =1<br><!-- End of picture text -->

> 23Although general R-charge assignments are natural from a physics perspective, their geometric significance is more subtle. As discussed in Section 2.7, in the context of the four-dimensional chiral field theory the assignment of R-charges is constraint by the Adler–Bell–Jackiw anomaly for quantum elliptic cohomology. 

56 

Here (4.50) is derived in terms of equivariant elliptic Euler classes, which are global meromorphic sections of Thom sheaves Θ( _NQM,I ⊖NXH ,I_ ) that are needed for the push-forward map in equivariant elliptic cohomology. This makes this computation agree with the vortex partition function of _T_ . The anomaly discussions therefore imply the following conditions on these Thom sheaves:<sup>24</sup> 

As the vortex partition function (4.50) is required to be invariant under the transformations _s → sqτ_<sup>Zbytheanomaly-freecondition,itimpliesforanyembeddingofalgebraic</sup> varieties 

_ι_ : _Eqτ ,s �→ Eq,s × Eqτ ,TF × Eqτ ,q ,_ 

that the pull back of the Thom sheaf _ι_<sup>_∗_</sup> Θ( _NQM ⊖NXH_ ) should be a trivial holomorphic line bundle. 

Although the R-charge shift in eq. (4.50) is suggested from physics, we see that it has a mathematical meaning. The component _Eqτ ,q_ of elliptic scheme requires this modification by the R-charge in order to make the Thom sheaf trivial along _Eqτ ,s_ . The choices of such a shift is the same as the physical condition that the U(1) _R_ symmetry does not suffer from an Adler–Bell–Jackiw anomaly. 

Similarly to the equivariant cohomology and equivariant K theory case, from (4.50) we obtain the elliptic analogue of Givental’s I function 



<!-- Start of picture text -->
� aj =1 �0 k = −lj d +1 θ ( s−lj yn +1+ jq−k +q j / 2;  qτ )<br>I ell = � Q d , (4.51)<br>d≥ 0 � nI =1+1 � dk =1 θ ( syIq−k +q I / 2;  qτ )<br><!-- End of picture text -->

and _q_ -difference operator (4.33) becomes 



<!-- Start of picture text -->
n +1 a lj − 1<br>� θ ( s − 1 yIq −Q∂Q +q I / 2 )  − Q � � θ ( s −lj yn +1+ jq lj Q∂Q + k +q j / 2 ) .<br>I =1 j =1 k =0<br><!-- End of picture text -->

**A subtlety of ‘elliptic Givental’s I function’:** In cohomology and K theory, Givental’s I function of the of _XH_ is a function valued in cohomology and K theory ring of _XH_ . As such an explicit ring structure is absent in equivariant elliptic cohomology, we understand _I_<sup>_ell_</sup> as a meromorphic section of the (extended) Thom sheaves Θ( _NQM,i ⊖NXH ,i_ ) restricted to the subscheme defined by eq. (4.41). It would be interesting to see if this elliptic generalization of the Givental’s I function contains any enumerative information, as is the case in the context of quantum cohomology and quantum K theory. 

> 24A priori Θ( _NQM,i ⊖NXH ,i_ ) is defined as a (virtual) line bundle over the scheme _EllTF ×_ C _∗q_ ( _XH_ ), a subscheme of the extended scheme _Eqτ ,TF × Eqτ ,q × Eqτ ,s_ , see eq. (4.42). It can be viewed as coming from a (virtual) line bundle over the extended scheme restrict to the subscheme _EllTF ×_ C _∗q_ ( _XH_ ). It is common to view various objects over the underlying scheme _EllT_ ( _X_ ) of a large class of GIT quotient _X_ in equivariant elliptic cohomology as pulled back from some extended schemes which contain _EllT_ ( _X_ ) as a subscheme. See, for example, the elliptic stable envelope constructed in ref. [99]. 

57 

## **4.6 Generalizations to Other Cases** 

Although we only considered gauge group U(1) so far, the discussion can be easily generalized to higher rank abelian gauge groups U(1)<sup>_r_</sup> as well as non-abelian unitary groups U( _r_ ), provided the gauge theory has a non-trivial classical Higgs branch _XH_ . Although the quasimap moduli space associated with these Higgs branches will be more complicated, the building block of the computations will be the Higgs branch of theory _T_ we discussed in detail, as in quantum cohomology and quantum K theory. Hence we will not repeat the details here. 

**Four-dimensional** _N_ = 1 **supersymmetric** U(1)<sup>_r_</sup> **gauge theories:** Consider fourdimensional _N_ = 1 abelian gauge theories with U(1)<sup>_r_</sup> gauge group and _nf_ chirals with gauge charge ( _qv_<sup>_i_),</sup><sup>_v_=1</sup><sup>_, . . . , r_,</sup><sup>_i_=1</sup><sup>_, . . . , rF_.ProvidedthataclassicalHiggsbranch</sup><sup>_XH_</sup> exists of the form of line bundles over a compact smooth toric variety, the discussions and calculations of the ‘elliptic Givental’s I function’ can easily be generalized to this case. The corresponding Givental’s I function reads 



<!-- Start of picture text -->
� ni =1 f �0 k = −∞ θ ( siyiq−k +q i/ 2;  qτ )<br>I ell = � Q d evd,∗ ( 1 vir ) = � � r Q d v v , (4.52)<br>d≥ 0 d 1 ≥ 0 ,...,dr≥ 0 v =1 � ni =1 f � kqiv = d−∞v θ ( siyiq−k +q i/ 2;  qτ )<br><!-- End of picture text -->

_v_ where _si_ =<sup>�</sup><sup>_r_</sup> _v_ =1<sup>_s_</sup> _v_<sup>_−qi_</sup> and the _yi_ , _i_ = 1 _, . . . , rF_ , are the characters of (the maximal torus of) the flavor symmetry _TF_ . The topological constraints of the Thom sheaf and its relations to the anomaly are the same as in the U(1) case, namely: 



<!-- Start of picture text -->
U(1) r is anomaly free  ≡ Any U(1) subgroup of U(1) r is anomaly free (4.53)<br><!-- End of picture text -->

**Four-dimensional** _N_ = 1 **supersymmetric** U( _r_ ) **gauge theories:** Consider the fourdimensional _N_ = 1 supersymmetric U( _r_ ) gauge theory with _nf > r_ fundamental flavors.<sup>25</sup> The classical Higgs branch _XH_ is described by _nf_ copies of the tautological vector bundles over the Grassmannian Gr( _r, nf_ ). Although four-dimensional non-abelian gauge theories have different dynamics from four-dimensional abelian ones, their vortex partition function (or elliptic Givental’s I function of the corresponding Higgs branch _XH_ ) are closely related by abelian/non-abelian correspondence [100–105]. 

U(1) _R_ **charges in four-dimensional** U( _r_ ) **supersymmetric gauge symmetry:** In the previous discussion, we saw that the physical interpretation of Givental’s I function is the vortex partition function of a supersymmetric gauge theory. The existence of non-trivial vortex configurations requires a gauge group with _π_ 1( _G_ ) _̸_ = 0, this is why we consider the gauge group U( _r_ ) gauge group instead of the simple gauge group SU( _r_ ). On the other hand, the center U(1) of the gauge group U( _r_ ) gives additional conditions for the U(1) _R_ symmetry to be anomaly free, i.e., 



<!-- Start of picture text -->
nf<br>�(q I − 1) + (q ′ I − 1) = 0 , (4.54)<br>I =1<br><!-- End of picture text -->

> 25The condition _nf > r_ is needed for supersymmetry not being dynamically broken. 

58 

while the SU( _r_ ) gauge group imposes the constraint 



<!-- Start of picture text -->
nf<br>�(q I − 1) + (q ′ I − 1) =  − 2 r , (4.55)<br>I =1<br><!-- End of picture text -->

where q _I_ and q<sup>_′_</sup> _I_<sup>are the U(1)</sup><sup>_R_charge of</sup><sup>_I_-th fundamental flavor and anti-fundamental flavor</sup> chiral multiplets, respectively. The contribution _−_ 2 _r_ of the right-hand side of the anomaly constraint (4.55) comes from gauginos in the SU( _r_ ) vector multiplets. (4.55) and (4.54) cannot simultaneously be satisfied. For the given spectrum we see an interesting tension in the four-dimensional theory:<sup>26</sup> The central U(1) is needed to support non-trivial vortex configurations, while at the same time its presence spoils the U(1) _R_ symmetry! Both are essential for applying gauge theoretic methods to define in our setup quantum geometry on the classical Higgs branch _XH_ . This problem has already appeared in various other contexts of four-dimensions gauge theories [106, 107]. Here we apply the interpretations of these works, treating the central U(1) as background and likewise the corresponding BPS vortex configurations as non-trivial background, or consider the central U(1) is very weakly gauged. In other words, we want (4.55) to be satisfied. Applying abelian/non-abelian correspondence in equivariant elliptic cohomology, we can then read off the elliptic Givental’s I function for _XH_ 



<!-- Start of picture text -->
I ell = � Q � rv =1 dv<br>d 1 ≥ 0 ,...,dr≥ 0<br>� rv =1 � nI =1 f �0 k = −∞ θ ( svyIq−k +q I / 2;  qτ ) θ ( s v − 1 y i ′q−k +q I ′ / 2 ;  qτ )<br>×<br>� rv =1 � nI =1 f � dkv = −∞ θ ( svyIq−k +q I / 2;  qτ ) � − k = dv −∞ θ ( s v − 1 y i ′q−k +q I ′ / 2 ;  qτ )<br>� dka = −−∞db θ ( s s a b q−k ;  qτ )<br>×<br>� (4.56)<br>1 ≤a̸ = b≤r �0 k = −∞ θ ( s s a b q−k ;  qτ )<br><!-- End of picture text -->

<u>�</u> _dak_ = _−−∞db_<sup>_θ_(</sup><sup>_<u>sa</u>_</sup> _sb_<sup>_q−k_;</sup><sup>_qτ_)</sup> The physical origin of the last part<sup>�</sup> 1 _≤a̸_ = _b≤r_ <u>�0</u> _k_ = _−∞_<sup>_θ_(</sup><sup>_<u>sa</u>_</sup> _sb_<sup>_q−k_;</sup><sup>_qτ_)isthegauginocontributionto</sup> the BPS vortex partition function. Here the shift q _I/_ 2 _,_ q<sup>_′_</sup> _I_<sup>_/_2 of the argument</sup><sup>_q_in eq. (4.56) are</sup> preassigned U(1) _R_ charges for the fundamental and anti-fundamental chirals which cannot be fully determined by localization in equivariant elliptic cohomology, analogously as in the U(1) case discussed before. The mathematical elliptic I function (4.56) obtained using equivariant elliptic cohomology also contains anomaly information in physics. Under large gauge transformation _sv → svq_<sup>_nv_</sup> , _v_ = 1 _, .., r_ , the I function (4.56) produces additional factors involving arguments _q, yi, yi_<sup>_′_,butnoton</sup><sup>_sv_.Independenceof</sup><sup>_sv_reflectsthefactthatthe</sup> related four-dimensional _N_ = 1 supersymmetric theory is free of gauge anomaly. Moreover, <u>�</u> _dak_ = _−−∞db_<sup>_θ_(</sup><sup>_<u>sa</u>_</sup> _sb_<sup>_qk_;</sup><sup>_qτ_)</sup> the gaugino contribution<sup>�</sup> 1 _≤a̸_ = _b≤r_ <u>�0</u> _k_ = _−∞_<sup>_θ_(</sup><sup>_<u>sa</u>_</sup> _sb_<sup>_qk_;</sup><sup>_qτ_)itselfdoesnotproducefactorof</sup><sup>_sv_under</sup> large gauge transformations. This is in agreement with the fact that gauginos transform in 

> 26One possible way to resolve the tension is introducing additional chiral multiplets in the determinantal representation of U( _r_ ). Here we focus on the minimal setup instead of introducing these determinantal chirals. 

59 

real representation of gauge groups and therefore do not contribute to four-dimensional gauge anomalies. Requiring that the involvement of the factors _q, yi, yi_<sup>_′_istrivialimplies:</sup> 

- <sup>�</sup><sup>_n_</sup> _i_ =1<sup>_fyiy_</sup> _i_<sup>_′_= 1,thesameastheconditionofflavorsymmetriesbefreeof</sup><sup>_ABJ_anomaly</sup> 

- _dak_ = _−−∞db_<sup>_θ_(</sup><sup>_<u>sa</u>_</sup> _sb_<sup>_qk_;</sup><sup>_qτ_)</sup> 

- • Due to the presence of the factor<sup>�</sup> 1 _≤a̸_ = _b≤r_ <u>�0</u> _k_ = _−∞_<sup>_θ_(</sup><sup>_<u>sa</u>_</sup> _sb_<sup>_qk_;</sup><sup>_qτ_),theIfunction(4.56)does</sup> not generate _q_ -factors under large gauge transformation. The U(1) _R_ charges q _I,_ q<sup>_′_</sup> _I_<sup>need</sup> to satisfy eq. (4.55) when restricted to the SU( _r_ ) gauge transformation, i.e.,<sup>�</sup> _nv_ = 0. This is in agreement with the fact that the gauginos modify the U(1) _R_ anomaly-free condition from eq. (4.54) to eq. (4.55). 

The relation between Thom sheaf and anomalies in gauge theory is thus similar to the U(1) case: 

- The gauge anomaly of U( _r_ ) is the same as the anomaly of the Cartan torus U(1)<sup>_r_</sup> .<sup>27</sup> As gauginos are in the adjoint representation and do not contribute to anomalies (nonabelian gauginos only contribute to the Adler–Bell–Jackiw anomaly of the U(1) _R_ symmetry, but this can also be captured by the Thom sheaf). As the I function (4.56) is invariant under SU( _r_ ) gauge transformations _sv → svq_<sup>_nv_</sup> _,_<sup>�</sup> _nv_ = 0 gives the U(1) _R_ anomaly free condition (4.55). 

- Gauge anomaly of U(1)<sup>_r_</sup> can be further reduced to gauge anomaly of a single U(1) by eq. (4.53). 

To conclude, we see a close relation between anomalies in four-dimensional _N_ = 1 gauge theories and equivariant elliptic cohomology: 

The anomaly condition in four-dimensional _N_ = 1 gauge theory imposes topological and holomorphic conditions on the class of Thom sheaves from quasimaps. These conditions are non-trivial because the underlying scheme of equivariant elliptic cohomology is projective with non-trivial Picard group in general. 

Note that this relation can also be generalized to two-dimensional _N_ = (2 _,_ 2) supersymmetric gauge theories and three-dimensional _N_ = 2 supersymmetric gauge theory in the following sense: Requiring that such gauge theories are free of continuous chiral anomalies also imposes topological and holomorphic constraints on the Thom sheaves obtained from the quasimaps. But in quantum cohomology and in quantum K theory the Thom sheaves are automatically trivial, and hence these conditions are always empty. From the physics perspective this reflects the fact that these supersymmetric gauge theories in two and three dimensions are always free of continuous perturbative chiral anomalies. 

> 27The Weyl group WU( _r_ ) of U( _r_ ) is not relevant for the perturbative chiral anomalies discussed here. Mathematically, the underlying elliptic schemes are different but closely related, namely _Ell_ U( _r_ )( _pt_ ) = _Ell_ U(1) _r_ ( _pt_ ) _/_ WU( _r_ ). The discussion here is compatible with this further Weyl group quotient. 

60 

# **5 Conclusions** 

In this paper, we studied a gauge theoretic approach towards a quantum deformation of equivariant elliptic cohomology, using four-dimensional minimal supersymmetric gauge theory. On the physics side, we studied the (normalized) vortex partition function of four-dimensional gauge theory on _Tτ_<sup>2</sup><sup>_×ε_</sup> 1<sup>_,ε_</sup> 2<sup>CbycountingBPSstatesandanalyzedhowitencodesvarious</sup> anomaly information of the four-dimensional minimal supersymmetric gauge theory. Gauge theories with four supercharges can be defined in dimensions up to four, and provide a natural physical setting for the study of different cohomology theories and their deformations: 



<!-- Start of picture text -->
2 d N = (2 ,  2) → 3 d N = 2 → 4 d N = 1 (5.1)<br><!-- End of picture text -->

There is a repeating pattern, in the sense that (B-type) boundary conditions in the twodimensional theories are given in terms of K theory, while the quantum deformation of the K-theoretic ring is a feature of the three-dimensional theory. Note that this is natural from a physics perspective, as the multiplicative structure is related to ‘merging’ line operators – an operation that is not available for boundary conditions. Going up in dimensions, the boundary conditions in three dimensions are related to elliptic cohomology, whose quantum deformation, the subject of this paper, is a property of the four-dimensional theory. 

The gauge theory in four dimensions is significantly different from two dimensions and three dimensions due to the appearance of various anomalies.<sup>28</sup> Via compactifying this theory on _Tτ_<sup>2andstudyingtheexacttwistedchiralringrelation,wefoundanon-trivial</sup><sup>_ε_1</sup><sup>_, ε_2back-</sup> ground dependence that promoted the twisted chiral ring relations to difference equations. These difference equations, unlike the twisted chiral ring relations, will depend on the U(1) _R_ charge of chiral multiplets via the deformation parameter _ε_ 1 _, ε_ 2. The difference equations are interpreted as Ward identities formed by surface operators given by _N_ = (0 _,_ 2) chiral and Fermi multiplets. 

From the math side, we formulated the vortex partition function in four dimensions via applying localization techniques to the quasimap moduli space in equivariant elliptic cohomology. To provide a mathematical formulation of the vortex partition function, we furthermore postulated the existence of a virtual object in elliptic cohomology. As a result, we found that the anomaly information is tied to the Thom sheaf, an object that is essential in equivariant elliptic cohomology. Like perturbative chiral anomalies of four-dimensional gauge theories with four supercharges, the Thom sheaf is in general a non-trivial holomorphic line bundle in equivariant elliptic cohomology and is trivial in equivariant cohomology and K theory. We found that the condition for unitary groups to be anomaly free in four dimensions becomes the condition for the Thom sheaf to be trivial over the underlying elliptic (sub-)scheme given by the flat group holonomies along the spacetime torus _Tτ_<sup>2.Moreover,wearguedthatthe</sup> Adler–Bell–Jackiw and ’t Hooft anomalies can be viewed in a similar way. This relationship between the non-triviality of Thom sheaf and chiral perturbative anomalies provides a novel explanation for these anomalies to be absent in two-dimensional _N_ = (2 _,_ 2) and three-dimensional _N_ = 2 supersymmetric gauge theories, as the Thom sheaf in equivariant cohomology and in equivariant K theory is always trivial by construction. 

> 28In this paper we focus on perturbative chiral anomalies 

61 

Another point is that the quasimap moduli space of the Higgs branch _XH_ contains more information than the Higgs branch itself, which is essential for our analysis at the quantum level. Namely, equivariant elliptic cohomology is described in terms of a scheme embedded in an ambient space, acted upon by the symmetries used for equivariant localization. Compared to the Higgs branch _XH_ , the associated quasimap moduli spaces features the additional factor _Eqτ ,q_ attributed to the U(1) _R_ -symmetry, c.f., eq. (4.40), which enters into the Thom sheaf of the push-forward (4.11). Therefore, the Thom sheaf of the quasimap moduli space of the Higgs branch _XH_ — and not the Thom sheaf of the Higgs branch _XH_ itself — encodes the Adler–Bell–Jackiw anomaly of the U(1) _R_ symmetry. 

There are many directions to explore, and we list a few of them here: 

- _G_ -Equivariant elliptic cohomology can in general be defined for any general algebraic variety with a _G_ -equivariant action. Our four-dimensional _N_ = 1 gauge theoretic approach allows us to formulate a quantum deformation of the Higgs branch _XH_ for anomaly free gauge theories.<sup>29</sup> Here, we regard the variable _Q_ as a fixed parameter, specified by the value of the background FI parameter _ζ_ (and its bosonic partner in the linear multiplet). These observations suggest further investigation in two different directions. 

Firstly, it is suggestive to view the Novikov variable _Q_ no longer as a constant, but as a section of a non-trivial line bundle that admits non-trivial transformations under large gauge transformations along the spacetime torus _Tτ_<sup>2.Ingaugetheory,thiswould</sup> mean that the background fields (specified by the variable _Q_ ) will transform under gauge transformation.<sup>30</sup> For such an approach one needs a suitable generalization for the relevant background fields. 

Secondly, while our findings offered an interpretation of the anomaly in terms of the Thom sheaf, one may ask how ‘anomaly-free’ geometries are mathematically distinguished from geometries ‘with anomalies’. 

- BPS _N_ = (0 _,_ 2) surface defects in four-dimensional _N_ = 1 gauge theory would naturally give rise to representatives of would-be equivariant elliptic cohomology classes.<sup>31</sup> In this paper we built surface operators from two-dimensional _N_ = (0 _,_ 2) Fermi and chiral multiplets and coupled them to the bulk. In this way we only realized a subclass of BPS _N_ = (0 _,_ 2) surface operators. A complete classification of such surface defects would be valuable, both from the physics and the mathematics perspective. This direction is currently systematically investigated in ref. [108]. 

> 29The mathematical calculation in Section 4 applies to more general algebraic varieties, although we restrict in this work to the geometries coming from four-dimensional anomaly-free gauge theories. 

> 30A consequence of making _Q_ transform non-trivially is that every term graded by _Qd_ in the function (4.50) will be a meromorphic section of a different line bundle. 

> 31To the best of our knowledge, we are not aware of a satisfying and concrete definition of elliptic equivariant elliptic cohomology class of a general algebraic variety. 

62 

- In this paper, we focused on indices of a certain class of surface operators. These operators are, however, equipped with more structure, including defects of lower dimensions. It would be interesting to keep track of refined information. From the perspective of surface operators, the appearance of two categorical layers in elliptic cohomology seems natural. This may well tie in with the mathematical expectation that elliptic cohomology is not 1-categorical in nature [86, 109]. 

- In this paper, we restricted our attention to quasimaps with one non-singular point from P<sup>1</sup> to the Higgs branch _XH_ . It is natural to generalize this set up, e.g., quasimaps with relative points and associated gluing properties. In quantum K theory, ref. [110] discusses quasimaps with non-singular and relative points, as well as associated gluing properties, where vertex partition functions serve as one of the basic building blocks. It would be quite interesting to explore such possibilities for the elliptic case. 

- For gauge theories with 8 supercharges, there is a similar pattern: 



<!-- Start of picture text -->
4 d N = 2 → 5 d N = 1 → 6 d N = (1 ,  0) . (5.2)<br><!-- End of picture text -->

The perturbative chiral gauge anomaly does not appear in four and five dimensions, but it imposes strong conditions in six dimensions. From the mathematical side, fourand five-dimensional gauge theories are related to counting instantons in equivariant cohomology and K theory. It seems natural to suspect that six-dimensional gauge theories are related to counting instantons in equivariant elliptic cohomology. Some discussions on this aspect can be found in refs. [111–114]. Note that the gauge anomaly cancellation in six dimensions requires a generalized Green–Schwarz mechanism, which involves (anti) self-dual tensor multiplets. It would be interesting to explore their role in the context of equivariant elliptic cohomology and their implications on the to-beconstructed Thom sheaves.<sup>32</sup> 

- Cohomological and K theoretic Gromov–Witten invariants are symplectic invariants that are formulated in terms of the moduli space of stable maps. These invariants can be related to the non-perturbative indices calculated over the moduli space of quasimaps in terms of the wall-crossing description along the lines of ref. [115]. From the physics point of view, for two- and three-dimensional supersymmetric gauge theories the invariants of the quasimap moduli space and the invariants of the stable map moduli space are respectively attributed to the ultraviolet and the infrared regime of these gauge theories. This observation triggers the question whether elliptic Gromov–Witten 

> 32One key difference between the two series (5.1) and (5.2) are types of moduli spaces associated to their non-perturbative sectors. For theories in the sequence (5.1) — discussed in this work — the moduli spaces of vortices play the central role. The existence of vortex configurations requires that the gauge group _G_ contains abelian factors, i.e., rank( _π_ 1( _G_ )) _>_ 0. For theories in the sequence (5.2), we need to consider the moduli spaces of instantons. Instanton configurations require that the gauge group contains non-abelian factors such that rank( _π_ 3( _G_ )) _>_ 0. Due to the non-abelian nature of the required gauge groups, the associated partial differential equations are non-linear. It would be interesting to compare vortex counting for the gauge theories (5.1) to instanton counting for the gauge theories (5.2) in a systematic and unified manner. Notice that vortex configurations and instanton configurations are often closely related, see, e.g., refs. [56, 61]. 

63 

invariants can also be defined for the moduli space of stable maps in the context of four-dimensional supersymmetric gauge theories. If so, it would be interesting to know if one can formulate a wall-crossing description between the quasimap moduli spaces and the stable map moduli spaces along the lines of ref. [115], in order to calculate elliptic Gromov–Witten invariants explicitly. 

We hope to address some of these questions in the future. 

# **Acknowledgements** 

We would like to thank Cyril Closset, Peter Mayr, Ilarion Melnikov, Yuan-Pin Lee, Ingmar Saberi, and Eric Sharpe for interesting discussions and useful correspondences. We are in particular thankful to Yuan-Pin Lee for sharing and explaining his insights on various aspects of quantum K theory and quantum elliptic cohomology. We are grateful to Ziheng Cao, Eric Sharpe, Hao Zhang for patiently coordinating with us the submission of their own work on quantum elliptic cohomology. The authors would like to express special thanks to the Mainz Institute for Theoretical Physics (MITP) of the Cluster of Excellence PRISMA++ (Project ID 390831469), for its hospitality and support. I.B. thanks the organizers of the workshop ‘Quantum field theory with boundaries, impurities and defects’ for an inspiring workshop and the Isaac Newton Institute for hospitality and support during the workshop. This research has received funding from the Cluster of Excellence PRISMA++ (EXC 2118/2, Project ID 390831469) as well as the the Cluster of Excellence ORIGINS EXC-2094-390783311 funded by the German Research Foundation (DFG) within the Germany Excellence Strategy. 

64 

# **References** 

- [1] N. Seiberg, _Exact results on the space of vacua of four-dimensional SUSY gauge theories_ , _Phys. Rev. D_ **49** (1994) 6857 [ `hep-th/9402044` ]. 

- [2] K.A. Intriligator, R.G. Leigh and N. Seiberg, _Exact superpotentials in four-dimensions_ , _Phys. Rev. D_ **50** (1994) 1092 [ `hep-th/9403198` ]. 

- [3] N. Seiberg and E. Witten, _Electric - magnetic duality, monopole condensation, and confinement in N=2 supersymmetric Yang-Mills theory_ , _Nucl. Phys. B_ **426** (1994) 19 [ `hep-th/9407087` ]. 

- [4] V. Kaplunovsky and J. Louis, _Field dependent gauge couplings in locally supersymmetric effective quantum field theories_ , _Nucl. Phys. B_ **422** (1994) 57 [ `hep-th/9402005` ]. 

- [5] W. Lerche, C. Vafa and N.P. Warner, _Chiral Rings in N=2 Superconformal Theories_ , _Nucl. Phys. B_ **324** (1989) 427. 

- [6] D.R. Morrison and M.R. Plesser, _Summing the instantons: Quantum cohomology and mirror symmetry in toric varieties_ , _Nucl. Phys. B_ **440** (1995) 279 [ `hep-th/9412236` ]. 

- [7] C. Closset, S. Cremonesi and D.S. Park, _The equivariant A-twist and gauged linear sigma models on the two-sphere_ , _JHEP_ **06** (2015) 076 [ `1504.06308` ]. 

- [8] A. Gerhardus, H. Jockers and U. Ninad, _The Geometry of Gauged Linear Sigma Model Correlation Functions_ , _Nucl. Phys. B_ **933** (2018) 65 [ `1803.10253` ]. 

- [9] A. Kapustin, B. Willett and I. Yaakov, _Exact Results for Wilson Loops in Superconformal Chern-Simons Theories with Matter_ , _JHEP_ **03** (2010) 089 [ `0909.4559` ]. 

- [10] C. Beem, T. Dimofte and S. Pasquetti, _Holomorphic Blocks in Three Dimensions_ , _JHEP_ **12** (2014) 177 [ `1211.1986` ]. 

- [11] Y. Yoshida and K. Sugiyama, _Localization of three-dimensional N_ = 2 _supersymmetric theories on S_<sup>1</sup> _× D_<sup>2</sup> , _PTEP_ **2020** (2020) 113B02 [ `1409.6713` ]. 

- [12] P. Koroteev, P.P. Pushkar, A.V. Smirnov and A.M. Zeitlin, _Quantum K-theory of quiver varieties and many-body systems_ , _Selecta Math._ **27** (2021) 87 [ `1705.10419` ]. 

- [13] H. Jockers and P. Mayr, _A 3d Gauge Theory/Quantum K-Theory Correspondence_ , _Adv. Theor. Math. Phys._ **24** (2020) 327 [ `1808.02040` ]. 

- [14] H. Jockers, P. Mayr, U. Ninad and A. Tabler, _Wilson loop algebras and quantum K-theory for Grassmannians_ , _JHEP_ **10** (2020) 036 [ `1911.13286` ]. 

- [15] H. Jockers, P. Mayr, U. Ninad and A. Tabler, _BPS indices, modularity and perturbations in quantum K-theory_ , _JHEP_ **02** (2022) 044 [ `2106.07670` ]. 

65 

- [16] K. Ueda and Y. Yoshida, _3d N = 2 Chern-Simons-matter theory, Bethe ansatz, and quantum K-theory of Grassmannians_ , _JHEP_ **08** (2020) 157 [ `1912.03792` ]. 

- [17] W. Gu, L. Mihalcea, E. Sharpe and H. Zou, _Quantum K theory of symplectic Grassmannians_ , _J. Geom. Phys._ **177** (2022) 104548 [ `2008.04909` ]. 

- [18] W. Gu, L.C. Mihalcea, E. Sharpe and H. Zou, _Quantum K theory of Grassmannians, Wilson line operators, and Schur bundles_ , _SIGMA_ **13** (2025) e140 [ `2208.01091` ]. 

- [19] W. Gu, L. Mihalcea, E. Sharpe, W. Xu, H. Zhang and H. Zou, _Quantum K theory rings of partial flag manifolds_ , _J. Geom. Phys._ **198** (2024) 105127 [ `2306.11094` ]. 

- [20] C. Closset and O. Khlaif, _Grothendieck lines in 3d N = 2 SQCD and the quantum K-theory of the Grassmannian_ , _JHEP_ **12** (2023) 082 [ `2309.06980` ]. 

- [21] N.A. Nekrasov and S.L. Shatashvili, _Quantization of Integrable Systems and Four Dimensional Gauge Theories_ , in _16th International Congress on Mathematical Physics_ , pp. 265–289, 2010, DOI [ `0908.4052` ]. 

- [22] N.A. Nekrasov and S.L. Shatashvili, _Supersymmetric vacua and Bethe ansatz_ , _Nucl. Phys. B Proc. Suppl._ **192-193** (2009) 91 [ `0901.4744` ]. 

- [23] E. Witten, _Topological Sigma Models_ , _Commun. Math. Phys._ **118** (1988) 411. 

- [24] E. Witten, _Two-dimensional gravity and intersection theory on moduli space_ , _Surveys Diff. Geom._ **1** (1991) 243. 

- [25] W. Fulton and R. Pandharipande, _Notes on stable maps and quantum cohomology_ , in _Algebraic geometry—Santa Cruz 1995_ , vol. 62, Part 2 of _Proc. Sympos. Pure Math._ , pp. 45–96, Amer. Math. Soc., Providence, RI (1997) [ `alg-geom/9608011` ]. 

- [26] D.R. Morrison, _Mathematical aspects of mirror symmetry_ , in _Complex algebraic geometry (Park City, UT, 1993)_ , vol. 3 of _IAS/Park City Math. Ser._ , pp. 265–327, Amer. Math. Soc., Providence, RI (1997) [ `alg-geom/9609021` ]. 

- [27] G. Festuccia and N. Seiberg, _Rigid Supersymmetric Theories in Curved Superspace_ , _JHEP_ **06** (2011) 114 [ `1105.0689` ]. 

- [28] T.T. Dumitrescu, G. Festuccia and N. Seiberg, _Exploring Curved Superspace_ , _JHEP_ **08** (2012) 141 [ `1205.1115` ]. 

- [29] C. Closset, T.T. Dumitrescu, G. Festuccia and Z. Komargodski, _The Geometry of Supersymmetric Partition Functions_ , _JHEP_ **01** (2014) 124 [ `1309.5876` ]. 

- [30] V. Pestun, _Localization of gauge theory on a four-sphere and supersymmetric Wilson loops_ , _Commun. Math. Phys._ **313** (2012) 71 [ `0712.2824` ]. 

66 

- [31] A. Gadde, S. Gukov and P. Putrov, _Walls, Lines, and Spectral Dualities in 3d Gauge Theories_ , _JHEP_ **05** (2014) 047 [ `1302.0015` ]. 

- [32] T. Dimofte, D. Gaiotto and N.M. Paquette, _Dual boundary conditions in 3d SCFT’s_ , _JHEP_ **05** (2018) 060 [ `1712.07654` ]. 

- [33] K. Hori and M. Romo, _Exact Results In Two-Dimensional (2,2) Supersymmetric Gauge Theories With Boundary_ , `1308.2438` . 

- [34] D. Honda and T. Okuda, _Exact results for boundaries and domain walls in 2d supersymmetric theories_ , _JHEP_ **09** (2015) 140 [ `1308.2217` ]. 

- [35] S. Sugishita and S. Terashima, _Exact Results in Supersymmetric Field Theories on Manifolds with Boundaries_ , _JHEP_ **11** (2013) 021 [ `1308.1973` ]. 

- [36] J. Kinney, J.M. Maldacena, S. Minwalla and S. Raju, _An Index for 4 dimensional super conformal theories_ , _Commun. Math. Phys._ **275** (2007) 209 [ `hep-th/0510251` ]. 

- [37] C. R¨omelsberger, _Counting chiral primaries in N = 1, d=4 superconformal field theories_ , _Nucl. Phys. B_ **747** (2006) 329 [ `hep-th/0510060` ]. 

- [38] E. Witten, _Phases of N=2 theories in two-dimensions_ , _Nucl. Phys. B_ **403** (1993) 159 [ `hep-th/9301042` ]. 

- [39] M.J. Hopkins, _Algebraic topology and modular forms_ , in _Proceedings of the International Congress of Mathematicians, ICM 2002, Beijing, China, August 20–28, 2002. Vol. I: Plenary lectures and ceremonies_ , pp. 291–317, Beijing: Higher Education Press; Singapore: World Scientific/distributor (2002) [ `math/0212397` ]. 

- [40] D. Gepner and L. Meier, _On equivariant topological modular forms_ , _Compos. Math._ **159** (2023) 2638 [ `2004.10254` ]. 

- [41] S. Stolz and P. Teichner, _Supersymmetric field theories and generalized cohomology_ , in _Mathematical foundations of quantum field theory and perturbative string theory._ , pp. 279–340, Providence, RI: American Mathematical Society (AMS) (2011) [ `1108.0189` ]. 

- [42] K.S. Stelle and P.C. West, _Minimal Auxiliary Fields for Supergravity_ , _Phys. Lett. B_ **74** (1978) 330. 

- [43] M.F. Sohnius and P.C. West, _An Alternative Minimal Off-Shell Version of N=1 Supergravity_ , _Phys. Lett. B_ **105** (1981) 353. 

- [44] K. Honda, _Local properties of self-dual harmonic 2-forms on a 4-manifold_ , _J. Reine Angew. Math._ **577** (2004) 105 [ `dg-ga/9705010` ]. 

- [45] C. Closset and I. Shamir, _The N_ = 1 _Chiral Multiplet on T_<sup>2</sup> _× S_<sup>2</sup> _and Supersymmetric Localization_ , _JHEP_ **03** (2014) 040 [ `1311.2430` ]. 

67 

- [46] P. Longhi, F. Nieri and A. Pittelli, _Localization of 4d N_ = 1 _theories on_ D<sup>2</sup> _×_ T<sup>2</sup> , _JHEP_ **12** (2019) 147 [ `1906.02051` ]. 

- [47] M. Bullimore, S. Crew and D. Zhang, _Boundaries, Vermas, and Factorisation_ , _JHEP_ **04** (2021) 263 [ `2010.09741` ]. 

- [48] R. Eager, I. Saberi and J. Walcher, _Nilpotence varieties_ , _Annales Henri Poincare_ **22** (2021) 1319 [ `1807.03766` ]. 

- [49] S. Gukov and E. Witten, _Gauge Theory, Ramification, and the Geometric Langlands Program_ , `hep-th/0612073` . 

- [50] A. Gadde and S. Gukov, _2d Index and Surface operators_ , _JHEP_ **03** (2014) 080 [ `1305.0266` ]. 

- [51] P. Griffiths and J. Harris, _Principles of algebraic geometry._ , Wiley Class. Libr., New York, NY: John Wiley & Sons Ltd., 2nd ed. ed. (1994). 

- [52] E. Witten, _Elliptic Genera and Quantum Field Theory_ , _Commun. Math. Phys._ **109** (1987) 525. 

- [53] E. Witten, _The Index of the Dirac Operator in Loop Space_ , _Lect. Notes Math._ **1326** (1988) 161. 

- [54] F. Benini, R. Eager, K. Hori and Y. Tachikawa, _Elliptic genera of two-dimensional N=2 gauge theories with rank-one gauge groups_ , _Lett. Math. Phys._ **104** (2014) 465 [ `1305.0533` ]. 

- [55] P. Cheng and H.P. De Freitas, _Dai-Freed anomalies and level matching in heterotic asymmetric orbifolds_ , `2604.19634` . 

- [56] A. Hanany and D. Tong, _Vortex strings and four-dimensional gauge dynamics_ , _JHEP_ **04** (2004) 066 [ `hep-th/0403158` ]. 

- [57] M. Shifman and A. Yung, _Critical String from Non-Abelian Vortex in Four Dimensions_ , _Phys. Lett. B_ **750** (2015) 416 [ `1502.00683` ]. 

- [58] B. Assel, D. Cassani, L. Di Pietro, Z. Komargodski, J. Lorenzen and D. Martelli, _The Casimir Energy in Curved Space and its Supersymmetric Counterpart_ , _JHEP_ **07** (2015) 043 [ `1503.05537` ]. 

- [59] A. Givental, _Permutation-equivariant quantum K-theory VI. Mirrors_ , `1509.07852` . 

- [60] A. Hanany and D. Tong, _Vortices, instantons and branes_ , _JHEP_ **07** (2003) 037 [ `hep-th/0306150` ]. 

- [61] H. Nakajima, _Handsaw quiver varieties and finite W -algebras_ , _Mosc. Math. J._ **12** (2012) 633 [ `1107.5073` ]. 

68 

- [62] A. Losev, N. Nekrasov and S.L. Shatashvili, _The Freckled instantons_ , `hep-th/9908204` . 

- [63] A. Losev, N. Nekrasov and S.L. Shatashvili, _Freckled instantons in two-dimensions and four-dimensions_ , _Class. Quant. Grav._ **17** (2000) 1181 [ `hep-th/9911099` ]. 

- [64] M.F. Atiyah, N.J. Hitchin, V.G. Drinfeld and Y.I. Manin, _Construction of Instantons_ , _Phys. Lett. A_ **65** (1978) 185. 

- [65] A. Narukawa, _The modular properties and the integral representations of the multiple elliptic gamma functions_ , _Adv. Math._ **189** (2004) 247 [ `math/0306164` ]. 

- [66] L.C. Jeffrey and F.C. Kirwan, _Localization for nonabelian group actions_ , _Topology_ **34** (1995) 291 [ `alg-geom/9307001` ]. 

- [67] F. Nieri and S. Pasquetti, _Factorisation and holomorphic blocks in 4d_ , _Journal of High Energy Physics_ **2015** (2015) . 

- [68] A.N. Redlich, _Gauge Noninvariance and Parity Violation of Three-Dimensional Fermions_ , _Phys. Rev. Lett._ **52** (1984) 18. 

- [69] A.N. Redlich, _Parity Violation and Gauge Noninvariance of the Effective Gauge Field Action in Three-Dimensions_ , _Phys. Rev. D_ **29** (1984) 2366. 

- [70] O. Aharony, A. Hanany, K.A. Intriligator, N. Seiberg and M.J. Strassler, _Aspects of N=2 supersymmetric gauge theories in three-dimensions_ , _Nucl. Phys. B_ **499** (1997) 67 [ `hep-th/9703110` ]. 

- [71] G. ’t Hooft, _Naturalness, chiral symmetry, and spontaneous chiral symmetry breaking_ , _NATO Sci. Ser. B_ **59** (1980) 135. 

- [72] A. Beauville, _Theta functions, old and new_ , in _Open problems and surveys of contemporary mathematics_ , pp. 99–132, Somerville, MA: International Press; Beijing: Higher Education Press (2013). 

- [73] K. Hori and C. Vafa, _Mirror symmetry_ , `hep-th/0002222` . 

- [74] S.J. Gates, Jr., C.M. Hull and M. Roˇcek, _Twisted Multiplets and New Supersymmetric Nonlinear Sigma Models_ , _Nucl. Phys. B_ **248** (1984) 157. 

- [75] N.A. Nekrasov and S.L. Shatashvili, _Supersymmetric vacua and Bethe ansatz_ , _Nucl. Phys. B Proc. Suppl._ **192-193** (2009) 91 [ `0901.4744` ]. 

- [76] N.A. Nekrasov and S.L. Shatashvili, _Quantum integrability and supersymmetric vacua_ , _Prog. Theor. Phys. Suppl._ **177** (2009) 105 [ `0901.4748` ]. 

- [77] N. Nekrasov and S. Shatashvili, _Bethe Ansatz and supersymmetric vacua_ , _AIP Conf. Proc._ **1134** (2009) 154. 

69 

- [78] A. Givental and Y.-P. Lee, _Quantum K-theory on flag manifolds, finite-difference Toda lattices and quantum groups_ , _Invent. Math._ **151** (2003) 193 [ `math/0108105` ]. 

- [79] H. Iritani, T. Milanov and V. Tonita, _Reconstruction and Convergence in Quantum K-Theory via Difference Equations_ , _Int. Math. Res. Not._ **2015** (2015) 2887 [ `1309.3750` ]. 

- [80] C. Closset, H. Kim and B. Willett, _N = 1 supersymmetric indices and the four-dimensional A-model_ , _JHEP_ **08** (2017) 090 [ `1707.05774` ]. 

- [81] T. Dimofte, D. Gaiotto and S. Gukov, _Gauge Theories Labelled by Three-Manifolds_ , _Commun. Math. Phys._ **325** (2014) 367 [ `1108.4389` ]. 

- [82] I. Grojnowski, _Delocalised equivariant elliptic cohomology_ , in _Elliptic cohomology. Geometry, applications, and higher chromatic analogues. Selected papers of the workshop, Cambridge, UK, December 9–20, 2002_ , pp. 114–121, Cambridge: Cambridge University Press (2007). 

- [83] N. Ganter, _The elliptic Weyl character formula_ , _Compositio Mathematica_ **150** (2014) 1196–1234 [ `1206.0528` ]. 

- [84] I. Rosu, _Equivariant elliptic cohomology and rigidity_ , _Am. J. Math._ **123** (2001) 647 [ `math/9912089` ]. 

- [85] M. Ando, _Power operations in elliptic cohomology and representations of loop groups_ , _Trans. Am. Math. Soc._ **352** (2000) 5619. 

- [86] J. Lurie, _A survey of elliptic cohomology_ , in _Algebraic topology. The Abel symposium 2007. Proceedings of the fourth Abel symposium, Oslo, Norway, August 5–10, 2007_ , pp. 219–277, Berlin: Springer (2009). 

- [87] A. Okounkov, “33 lectures on quasimaps and elliptic stable envelopes.” Lecture notes available online: https://www.math.columbia.edu/˜okounkov/33lectures.pdf, 2022. 

- [88] N.A. Nekrasov and S.L. Shatashvili, _Bethe/Gauge correspondence on curved spaces_ , _JHEP_ **01** (2015) 100 [ `1405.6046` ]. 

- [89] V. Ginzburg, M. Kapranov and E. Vasserot, _Elliptic algebras and equivariant elliptic cohomology_ , `q-alg/9505012` . 

- [90] Y.-P. Lee, _Quantum K-theory. I: Foundations_ , _Duke Math. J._ **121** (2004) 389 [ `math/0105014` ]. 

- [91] M. Dedushenko and N. Nekrasov, _Interfaces and Quantum Algebras, II: Cigar Partition Function_ , `2306.16434` . 

- [92] M. Kontsevich, _Enumeration of rational curves via Torus actions_ , `hep-th/9405035` . 

70 

- [93] D. Kern, E.<sup>´</sup> Mann, C. Manolache and R. Picciotto, _Derived moduli of sections and push-forwards_ , _Sel. Math., New Ser._ **31** (2025) 46 [ `2210.11386` ]. 

- [94] R.P. Thomas, _Notes on GIT and symplectic reduction for bundles and varieties_ , in _Essays in geometry in memory of S. S. Chern_ , pp. 221–273, Somerville, MA: International Press (2006) [ `math/0512411` ]. 

- [95] I. Ciocan-Fontanine and B. Kim, _Moduli stacks of stable toric quasimaps_ , _Advances in Mathematics_ **225** (2010) 3022–3051 [ `0908.4446` ]. 

- [96] I. Ciocan-Fontanine, B. Kim and D. Maulik, _Stable quasimaps to GIT quotients_ , _J. Geom. Phys._ **75** (2014) 17 [ `1106.3724` ]. 

- [97] B. Kim, _Stable quasimaps_ , _Commun. Korean Math. Soc._ **27** (2012) 571 [ `1106.0804` ]. 

- [98] J. Li and G. Tian, _Virtual moduli cycles and Gromov-Witten invariants of algebraic varieties_ , _J. Am. Math. Soc._ **11** (1998) 119 [ `alg-geom/9602007` ]. 

- [99] M. Aganagic and A. Okounkov, _Elliptic stable envelopes_ , _J. Am. Math. Soc._ **34** (2021) 79 [ `1604.00423` ]. 

- [100] K. Hori and C. Vafa, _Mirror symmetry_ , `hep-th/0002222` . 

- [101] A. Bertram, I. Ciocan-Fontanine and B. Kim, _Two proofs of a conjecture of Hori and Vafa_ , _Duke Math. J._ **126** (2005) 101 [ `math/0304403` ]. 

- [102] A. Bertram, I. Ciocan-Fontanine and B. Kim, _Gromov-Witten invariants for abelian and nonabelian quotients._ , _J. Algebr. Geom._ **17** (2008) 275 [ `math/0407254` ]. 

- [103] I. Ciocan-Fontanine, B. Kim and C. Sabbah, _The Abelian/Nonabelian correspondence and Frobenius manifolds_ , _Inventiones mathematicae_ **171** (2007) 301–343 [ `math/0610265` ]. 

- [104] S. Cecotti, D. Gaiotto and C. Vafa, _tt_<sup>_∗_</sup> _geometry in 3 and 4 dimensions_ , _JHEP_ **05** (2014) 055 [ `1312.1008` ]. 

- [105] R. Webb, _The abelian-nonabelian correspondence for I-functions_ , _Int. Math. Res. Not._ **2023** (2023) 2592 [ `1804.07786` ]. 

- [106] D. Gaiotto, L. Rastelli and S.S. Razamat, _Bootstrapping the superconformal index with surface defects_ , _JHEP_ **01** (2013) 022 [ `1207.3577` ]. 

- [107] D. Gaiotto and H.-C. Kim, _Surface defects and instanton partition functions_ , _JHEP_ **10** (2016) 012 [ `1412.2781` ]. 

- [108] P. Cheng, C. Closset, R.I. Garcia and A. Keyes, “Work in progress.” 

- [109] S. Scherotzke and N. Sibilla, _Equivariant elliptic cohomology, toric varieties, and derived equivalences_ , _Int. Math. Res. Not._ **2024** (2024) 14600 [ `2210.10862` ]. 

71 

- [110] A. Okounkov, _Lectures on K-theoretic computations in enumerative geometry_ , in _Geometry of moduli spaces and representation theory. Lecture notes from the 2015 IAS/Park City Mathematics Institute (PCMI) Graduate Summer School, Park City, UT, USA, June 28 – July 18, 2015_ , pp. 251–380, Providence, RI: American Mathematical Society (AMS); Princeton, NJ: Institute for Advanced Study (IAS) (2017) [ `1512.07363` ]. 

- [111] S. Gukov, D. Pei, P. Putrov and C. Vafa, _4-manifolds and topological modular forms_ , _JHEP_ **05** (2021) 084 [ `1811.07884` ]. 

- [112] S. Gukov, V. Krushkal, L. Meier and D. Pei, _A new approach to (3+1)-dimensional TQFTs via topological modular forms_ , `2509.12402` . 

- [113] H. Kim, J. Manschot, G.W. Moore, R. Tao and X. Zhang, _Path Integral Derivations Of K-Theoretic Donaldson Invariants_ , `2509.23042` . 

- [114] N. Nekrasov, V. Pestun and S. Shatashvili, _Quantum geometry and quiver gauge theories_ , _Commun. Math. Phys._ **357** (2018) 519 [ `1312.6689` ]. 

- [115] I. Ciocan-Fontanine and B. Kim, _Wall-crossing in genus zero quasimap theory and mirror maps_ , _Algebr. Geom._ **1** (2014) 400 [ `1304.7056` ]. 

72 

