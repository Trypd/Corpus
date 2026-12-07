# _§_ State University of New York Physics Department—University of Maryland Center for String and Particle Theory & Physics Department—Delaware State University DAMTP **~~�~~ �** **~~� �~~** October 22, 2018 UMDEPP 07-012/SUNY-O/663 **Relating Doubly-Even Error-Correcting Codes, Graphs, and Irreducible Representations of** **_N_ -Extended Supersymmetry**<sup>_1_</sup> **C.F. Doran**<sup>_a_</sup> **, M.G. Faux**<sup>_b_</sup> **, S.J. Gates, Jr.**<sup>_c_</sup> **, T. H¨ubsch**<sup>_d_</sup> **, K.M. Iga**<sup>_e_</sup> **and G.D. Landweber**<sup>_f_</sup> _aDepartment of Mathematics, University of Washington, Seattle, WA 98105,_ `doran@math.washington.edu` _bDepartment of Physics, State University of New York, Oneonta, NY 13825,_ `fauxmg@oneonta.edu` _cCenter for String and Particle Theory, Department of Physics, University of Maryland, College Park, MD 20472,_ `gatess@wam.umd.edu` _dDepartment of Physics & Astronomy, Howard University, Washington, DC 20059,_ `thubsch@howard.edu` _Department of Applied Mathematics and Theoretical Physics, Delaware State University, Dover, DE 19901 eNatural Science Division, Pepperdine University, Malibu, CA 90263,_ `Kevin.Iga@pepperdine.edu` _f Department of Mathematics, Bard College, Annandale-on-Hudson, NY 12504-5000,_ `gregland@bard.edu` **ABSTRACT** Previous work **[** 1 **]** has shown that the classification of indecomposable off-shell representations of _N_ -supersymmetry, depicted as _Adinkras_ , may be factored into specifying the _topologies_ available to Adinkras, and then the height-assignments for each topological type. The latter problem being solved by a recursive mechanism that generates all height-assignments within a topology **[** 1 **]** , it remains to classify the former. Herein we show that this problem is equivalent to classifying certain ( **1** ) graphs and ( **2** ) error-correcting codes. _Mathematics Subject Classification_ . Primary: 81Q60; Secondary: 15A66, 16W70 _Keywords_ : Supersymmetry, Error-Correcting Codes, Graphs **1 The Statement of the Problem** Supersymmetry algebras are a special case of super-algebras, where the odd generators, _Q_ , form a spin-<sup><u>1</u></sup> 2<sup>representationoftheLorentzalgebracontainedintheevenpartand</sup><sup>_{Q, Q}_necessarily</sup> contains the translation generators in the even part. Systems exhibiting such symmetry have been studied over more than three decades and find many applications, although experimental evidence that Nature also employs supersymmetry is ironically lacking within high-energy particle physics, where it was originally invented. Nevertheless, as the only known systematic mechanism for stabilizing the vacuum<sup>_2_</sup> , supersymmetry is also a keystone in most contemporary attempts at unifying all fundamental physics, such as string theory and its _M_ - and _F_ -theory extensions. There, one typically needs a large number, _N ≤_ 32, of supersymmetry generators, in which case _off-shell_ descriptions, indispensable for a full understanding of the quantum theory, are sorely absent. _1_ To appear in _Discrete and Computational Mathematics_ , Eds: F. Liu, _et. al._ , (Nova Science Publishers, Inc.,2008). _2_ Vacuum here denotes the space of absolute ground states in these _quantum_ theories. 

> _1_ To appear in _Discrete and Computational Mathematics_ , Eds: F. Liu, _et. al._ , (Nova Science Publishers, Inc.,2008). 

> _2_ Vacuum here denotes the space of absolute ground states in these _quantum_ theories. _§_ University of Washington Mathematics Department—Pepperdine University Natural Sciences Division—Bard College Mathematics Department 

## _1.1 Reduction to 1 Dimensions_ 

This has motivated some of the recent interest **[** 2,3,4,5,6,7,8 **]** in the 1-dimensional dimensional reduction of supersymmetric field theories<sup>_3_</sup> , whereupon the supersymmetry algebra is specified: 



<!-- Start of picture text -->
� QI , QJ � = 2  δIJ H , � H , QI  ] = 0 , I, J = 1 , · · · , N , (1)<br><!-- End of picture text -->

where _H_ is the Hamiltonian, generating the 1-dimensional Poincar´e group: time-translations. This defers the incorporation of the higher-dimensional non-abelian Lorentz algebras till after the classification of (1 _|N_ )-supermultiplets (= representations of (1 _|N_ )-supersymmetry) **[** 2 **]** . Thereby, the non-abelian nature of higher-dimensional Lorentz algebras gives rise to a collection of obstructions of dimensionally _oxidizing_ some of the (1 _|N_ )-supermultiplets into their higher-dimensional analogues; the unobstructed ones are then the representations of supersymmetry algebras in 2- and higher-dimensional spacetimes. 

## _1.2 Adinkras and Representations of_ (1 _|N_ ) _-Supersymmetry_ 

In particular, Refs. **[** 9,1,10 **]** introduce, hone and apply a graphical device, akin to wiring schematics, which can fully encode all requisite details about (1 _|N_ )-supersymmetry, its action within off-shell supermultiplets and the possible couplings of all off-shell supermultiplets—for all _N_ . These graphs, called _Adinkras_ , are closely related to the rigorous underpinning of off-shell representation theory in supersymmetry **[** 11 **]** , but are also intuitively easy to understand and manipulate. We restrict to (1 _|N_ )-supersymmetry without central charges, and to supermultiplets upon which the supersymmetry acts by a Z<sup>_×_</sup> 2<sup>-monomial</sup><sup>_4_lineartransformation.</sup> 

Adinkras represent component bosons in a supermultiplet as white nodes, fermions as black. A white and a black node are connected by an edge, drawn in the _I_<sup>th</sup> color if the _I_<sup>th</sup> supersymmetry transforms the corresponding component fields one into another. A sign/parity degree of freedom **[** 9 **]** in the supersymmetry transformation of a component field into another is represented by solid _vs_ . dashed edges. In the natural units (ℏ = 1 = _c_ ), all physical fields have a definite engineering dimension defined up to an overall additive constant, and we accordingly stack the nodes at heights that reflect the engineering dimensions of the corresponding component fields: 





<!-- Start of picture text -->
(2)<br><!-- End of picture text -->

These two Adinkras depict two (1 _|_ 4)-supermultiplets, consisting of four bosons and four fermions; the action of each of the four supersymmetry generators is represented by the edges colored in one 

> _3_ We refer to _N_ -extended supersymmetry in 1-dimensional time as “(1 _|N_ )-supersymmetry”. Besides dimensional reduction of field theories in higher-dimensional spacetime (including here world-sheet theories for superstrings) to their 1-dimensional shadows, (1 _|N_ )-supersymmetry is also present in the study of supersymmetric wave functionals in _any supersymmetric quantum field theory_ , and so applies to all of them also in this other, more fundamental way. 

> _4_ Monomial matrices have a single non-zero entry in every row and column; by Z _×_ 2<sup>-monomialwemeanthat</sup> the nonzero entries are _±_ 1, forming a multiplicative Z2 group. 

2 

of the four colors. The two top white nodes in the left-most Adinkra correspond to bosons the engineering dimension of which is 1 mass-unit more than those of the bosons corresponding to the bottom two; the engineering dimension of the fermions, depicted by the black nodes in the mid-level, is half-way between these. By contrast, in the right-most Adinkra, there is only one boson with the lowest engineering dimension, and three have 1 mass-unit more than that. The supersymmetry transformation rules may be read off the Adinkras (2) straightforward manner, but we defer the details to the literature **[** 9,1 **]** ; suffice it here to draw the Reader’s attention to the fact that every quadrangle must contain an odd number of dashed edges. This corresponds to the fact that the supersymmetry generators, _QI_ , _anticommute_ . 

— _⋆_ — 

In general, then, (1 _|N_ )-supermultiplets are then obtained, in terms of Adinkras, using standard techniques in linear algebra, by: ( **1** ) specifying (1 _|N_ )-sypersymmetry preserving maps between direct sums of Adinkras, including the “0” (empty) Adinkra, and ( **2** ) specifying the kernels and cokernels of such maps, iterating such constructions as needed; we return to this in section 2.4. 

## _1.3 Adinkra Topologies_ 

Given any Adinkra, let _topology_ denote the overall connectivity of the nodes within an Adinkra, including the choice of dashed _vs_ . full edges but up to sign-redefinition of every node<sup>_5_</sup> . Let the collection of all Adinkras that share the same topology be called a _family_ . Ref. **[** 1 **]** specifies the (superdifferential) operators that implement a recursive procedure whereby the nodes may be repositioned in all possible height arrangements, starting from any one of them, while maintaining the topology. This procedure thus reconstructs the entire family of Adinkras (and supermultiplets which they represent) from any one of them. 

It then remains to specify all the possible Adinkra topologies, given _N_ , the number of supersymmetries, and this is the subject of Ref. **[** 12 **]** . We prove therein that all Adinkras have the topology of the form of a _k_ -fold iterated Z2-quotient of the _N_ -cube, _I_<sup>_N_</sup> , in which the number of supersymmetries is preserved and the supersymmetry action upon the Adinkra remains linear and 1–1 in each iteration. We defer to Ref. **[** 12 **]** for the rigorous proofs, but present here the gist of this result. 

### 1.3.1 The Nature of the Quotients 

To begin with, we associate to every monomial _µj_ := _Q_ 1 _aj_ 1 _Qa_ 2 _j_ 2 _· · · QaNjN_<sup>, with</sup><sup>_αjl∈{_0</sup><sup>_,_1</sup><sup>_}_, the point</sup> ( _aj_ 1 _, aj_ 2 _, · · · , ajN_ ) _∈_ [0 _,_ 1]<sup>_N_</sup> _⊂_ R<sup>_N_</sup> ; clearly, there are 2<sup>_N_</sup> such monomials and points (nodes). The _I_ - labeled edges then connect every point to the one that differs from it only in the _I_<sup>th</sup> coordinate, _i.e._ , they connect every monomial to one that differs only in whether it contains _QI_ or not. The same structure is obtained by letting now all the monomials _µj_ act upon a single field, _φ_ —the ‘lowest component field’, each _µj_ producing a (1 _|N_ )-superpartner, ( _µjφ_ ). The collection of so-obtained component fields, _{φ,_ ( _µ_ 1 _φ_ ) _,_ ( _µ_ 2 _φ_ ) _, · · · }_ , has inherited the _N_ -cubical topology, admits a linear, 1–1 and off-shell action of the supersymmetry, and will be called herein the _free_ supermultiplet<sup>_6_</sup> . Owing 

> _5_ By changing the sign of a node, _i.e._ , the component field corresponding to it, every edge connected to it will flip from dashed to full and _vice versa_ . 

> _6_ This supermultiplet is also referred to as ‘unconstrained’, ‘Salam-Strathdee’, and in contrast to subsequent constructions, ‘unprojected’. 

3 

to this, operations performed on the _N_ -cube of _QI_ -monomials have an obvious analogue on the _N_ -cubical free supermultiplet, and we shan’t bother with notational distinctions between these. 

To preserve _N_ , the number of supersymetries, the action with respect to which we intend to perform the quotient must not permute any of the _QI_ ’s. That is, all _N_ directions in [0 _,_ 1]<sup>_N_</sup> _⊂_ R<sup>_N_</sup> must remain fixed. It then remains to perform simultaneous reflections about mid-points of some of the edges of the _N_ -cube, the effect of which is the identification of the endpoints of those edges. This is implemented by operators of the form ( _αH_<sup>_β_</sup> + _γµj_ ), for some constants _α, β, γ_ . 

For an operator ( _αH_<sup>_β_</sup> + _γµj_ ) to be idempotent and serve as a projection operator for a quotient, only those _µj_ may be used that square, upon using (1), to an integral power of _H_ . Such _µj_ all must be constructed from a doubly-even (divisible by 4) number of different _QI_ ’s and we denote: 



<!-- Start of picture text -->
N<br>µ ˆ j :=  Qa 1 j 1 Qa 2 j 2 · · · QaNjN , such that � ajl = 0 mod 4 . (3)<br>l =1<br><!-- End of picture text -->

The projection operators<sup>_7_</sup> 



<!-- Start of picture text -->
Π j := � H βj ±  ˆ µj � / (2 H βj ) , where βj = deg(ˆ µj ) (4)<br><!-- End of picture text -->

impose on the _N_ -cube and the associated free supermultiplet relations of the form 



<!-- Start of picture text -->
H 2 ≃ QI 1 QI 2 QI 3 QI 4 , for some different I 1 , I 2 , I 3 , I 4 , (5)<br><!-- End of picture text -->

where the monomial on the right-hand side of (5) is doubly-even, _i.e._ , its degree is divisible by four. Such a relation implies a whole host of others, obtained by multiplying through with one or more of the _QI_ ’s; for example: 



<!-- Start of picture text -->
Eq. (5) ×QI 5 : H 2 QI 5 ≃ QI 1 QI 2 QI 3 QI 4 QI 5 ; (6)<br><!-- End of picture text -->



<!-- Start of picture text -->
Eq. (5) ×QI 4 : H 2 QI 4 ≃ QI 1 QI 2 QI 3 QI 4 QI 4 =  QI 1 QI 2 QI 3  H ,<br>so H QI 4 ≃ QI 1 QI 2 QI 3 ; (7)<br><!-- End of picture text -->



<!-- Start of picture text -->
Eq. (5) ×QI 3 : H 2 QI 3 ≃ QI 1 QI 2 QI 3 QI 4 QI 3 =  −QI 1 QI 2  H QI 4 ,<br>so H QI 3 ≃−QI 1 QI 2 QI 4 ; (8)<br><!-- End of picture text -->



<!-- Start of picture text -->
Eq. (5) ×QI 4 QI 3 : H 2 QI 4 QI 3 ≃ QI 1 QI 2 QI 3 QI 4 QI 4 QI 3 =  QI 1 QI 2  H 2 ,<br>so QI 4 QI 3 ≃ QI 1 QI 2 ; (9)<br><!-- End of picture text -->

and so on. This operation may be pictured as the identification of all points mapped into each other through a simultaneous reflection through the mid-points of all _I_ 1,- _I_ 2,- _I_ 3- and _I_ 4-edges. 

An equation such as (5) then clearly projects on the zero-set (kernel) of Π _j_ := ( _H_<sup>2</sup> _−µ_ ˆ _j_ ) _/_ (2 _H_<sup>2</sup> ). It is not hard to show that Π _j_ are all idempotent, and Π _j_ +Π<sup>¯</sup> _j_ = 1l, for every _j_ , if Π<sup>¯</sup> _j_ := ( _H_<sup>2</sup> +ˆ _µj_ ) _/_ (2 _H_<sup>2</sup> ). 

> _7_ It is possible to ‘clear the denominator’ and avoid negative powers of the Hamiltonian, _H_ , by first transforming the free supermultiplet, using the vertex-raising of Ref. **[** 1 **]** , into the corresponding ‘base’ supermultiplet **[** 9 **]** , where all bosons and all fermions, respectively, have the same engineering dimension. This effectively replaces _H_ in the present discussion with the identity operator. 

4 

The reflection map _H_<sup>2</sup> _↔ µ_ ˆ _j_ , with respect to which an equation of the form (5) describes the quotient will also be called _µ_ ˆ _j_ ; each such map is an _involution_ of the _N_ -cube, _i.e._ , a Z2-reflection. Consequently, division by the action of any _µ_ ˆ _j_ halves the number of nodes. 

For an iterated quotient, say (( _I_<sup>_N_</sup> _/µ_ ˆ _i_ ) _/µ_ ˆ _j_ ), it is necessary and sufficient that [ˆ _µi,_ ˆ _µj_ ] = 0. This implies that _µ_ ˆ _i_ and _µ_ ˆ _j_ must have an even number (possibly none) of _Q_ 1 _, · · · , QN_ in common. 

It then remains “merely” to find all such possible inequivalent combinations of such ˆ _µj_ -projections, counting two combinations equivalent if one can be turned into the other by a permutation of the _Q_ 1 _, · · · , QN_ and of the _µ_ ˆ1 _, · · · ,_ ˆ _µk_ . 

### 1.3.2 Listing the Quotients 

The first few cases are easy to list (for complete proofs, see Ref. **[** 12 **]** ): 

- For _N <_ 4, no projection can exist—we need at least four _QI_ ’s. Thus, for each of _N_ = 1 _,_ 2 _,_ 3, we have a single topology: 

   - **_∗_** _I_<sup>1</sup> (interval), _I_<sup>2</sup> (square) and _I_<sup>3</sup> (cube). 

- For _N_ = 4, there is only one projection 4 _n_ -omial, _µ_ ˆ1 = _Q_ 1 _Q_ 2 _Q_ 3 _Q_ 4 =: _µ_ [1234], which identifies the antipodal nodes in a 4-cube. The topology of the quotient, _I_<sup>4</sup> _/µ_ ˆ1, can be depicted easily, by identifying the antipodal nodes in the Adinkra with the _I_<sup>4</sup> (the hypercube) topology, as illustrated here: 





<!-- Start of picture text -->
(10)<br><!-- End of picture text -->

Thus, for _N_ = 4, we have two distinct topologies: 

**_∗_** _I_<sup>4</sup> and _D_ 4 := ( _I_<sup>4</sup> _/µ_ ˆ1), depicted respectively to the left and to the right in (10). 

- For _N_ = 5, there are �45� = 5 choices of which four _QI_ ’s to include in _µ_ ˆ _j_ , but these are all equivalent by _QI_ -permutations. All of these leave one of the five lattice directions in the 5- cube intact, so that the result of this quotient must be a direct product of the _N_ = 4 quotient and the fifth, unprojected direction. Thus, there exist two _N_ = 5 topologies: **_∗_** _I_<sup>5</sup> and _I_<sup>1</sup> _×D_ 4. 

- For _N_ = 6, there are two mutually commuting _µ_ ˆ _j_ ’s; up to a _QI_ -permutation, these are _µ_ ˆ1 = _µ_ [1234] and _µ_ ˆ2 = _µ_ [1256]. Notice that their composition, _µ_ ˆ1 _◦ µ_ ˆ2 = _µ_ [3456], also satisfies the above requirements, which we may call _µ_ ˆ1+2. It is not hard to see that ( _I_<sup>6</sup> _/µ_ ˆ1) _≃_ ( _I_<sup>6</sup> _/µ_ ˆ2) _≃_ ( _I_<sup>6</sup> _/µ_ ˆ1+2) _≃_ ( _I_<sup>2</sup> _×D_ 4), where ‘ _≃_ ’ denotes equivalence by _QI_ - and _µ_ ˆ _j_ -permutations. However, we can now also form a double quotient, ( _I_<sup>6</sup> _/µ_ ˆ _i_ ) _/µ_ ˆ _j_ , where _µ_ ˆ _i,_ ˆ _µj_ are any two of _µ_ ˆ1 _,_ ˆ _µ_ 2 _,_ ˆ _µ_ 1+2; they all give equivalent results. Note that, on any such a double quotient, the third _µ_ ˆ _j_ acts trivially, so that there is no triple quotient. We thus have the following three inequivalent 

5 

topologies: 

   - **_∗_** _I_<sup>6</sup> , ( _I_<sup>2</sup> _×D_ 4) and _D_ 6 := (( _I_<sup>6</sup> _/µ_ ˆ1) _/µ_ ˆ2). 

- For _N_ = 7, there are three mutually commuting reflection operators, up to a _QI_ -permutation: _µ_ ˆ1 = _µ_ [1234], _µ_ ˆ2 = _µ_ [1256] and _µ_ ˆ3 = _µ_ [1357]. Their compositions, _µ_ ˆ1 _◦ µ_ ˆ2 = _µ_ [3456] _, µ_ ˆ1 _◦ µ_ ˆ3 = _µ_ [2457] _, µ_ ˆ2 _◦ µ_ ˆ3 = _µ_ [2367] _, µ_ ˆ1 _◦ µ_ ˆ2 _◦ µ_ ˆ3 = _µ_ [1467] _,_ (11) 

also satisfy the above requirements. Extending thus the previous procedure, we now have the following four inequivalent topologies: 

   - . 

   - **_∗_** _I_<sup>7</sup> , ( _I_<sup>3</sup> _×D_ 4), ( _I_<sup>1</sup> _×D_ 6) and _E_ 7 := �(( _I_<sup>6</sup> _/µ_ ˆ1) _/µ_ ˆ2) _/µ_ ˆ3� 

- For _N_ = 8, there are four mutually commuting _µ_ ˆ _j_ ’s, up to a _QI_ -permutation: _µ_ ˆ1 _,_ ˆ _µ_ 2 _,_ ˆ _µ_ 3 from the previous cases, plus _µ_ ˆ4 = _µ_ [2468]. Their compositions (11) plus 



<!-- Start of picture text -->
µ ˆ1  ◦ µ ˆ4 =  µ [1368] , µ ˆ2  ◦ µ ˆ4 =  µ [1458] , µ ˆ3  ◦ µ ˆ4 =  µ [12345678] ,<br>µ ˆ1  ◦ µ ˆ2  ◦ µ ˆ4 =  µ [2358] , µ ˆ1  ◦ µ ˆ3  ◦ µ ˆ4 =  µ [5678] , µ ˆ2  ◦ µ ˆ3  ◦ µ ˆ4 =  µ [3478] , (12)<br>µ ˆ1  ◦ µ ˆ2  ◦ µ ˆ3  ◦ µ ˆ4 =  µ [1278] ,<br><!-- End of picture text -->

also satisfy the above requirements. Extending thus the previous procedure, we now have the following seven inequivalent topologies: 

- **_∗_** _I_<sup>8</sup> , _A_ 8 := ( _I_<sup>8</sup> _/µ_ [12345678]), ( _I_<sup>4</sup> _×D_ 4), ( _D_ 4 _×D_ 4), ( _I_<sup>2</sup> _×D_ 6), _D_ 8, ( _I_<sup>1</sup> _×E_ 7) and, finally, _E_ 8 := ��(( _I_<sup>6</sup> _/µ_ ˆ1) _/µ_ ˆ2) _/µ_ ˆ3� _/µ_ ˆ4�. 

Notice the ‘new’ construction, ( _D_ 4 _×D_ 4), which uses the facts that: 

1. _I_<sup>8</sup> = _I_ 1234<sup>4</sup><sup>_×I_</sup> 5678<sup>4—the 8-cube is the direct product of the 4-cube generated by</sup><sup>_Q_1</sup><sup>_, · · ·, Q_4</sup> and _I_ 5678<sup>4generatedby</sup><sup>_Q_5</sup><sup>_, · · ·, Q_8;</sup> 

2. _µ_ ˆ1 operates exclusively within _I_ 1234<sup>4</sup><sup>_⊂I_8,andthecombinedreflection(ˆ</sup><sup>_µ_1</sup><sup>_◦µ_ˆ3</sup><sup>_◦µ_ˆ8)</sup> exclusively within _I_ 5678<sup>4</sup><sup>_⊂I_8.</sup> 

Thus, _D_ 4 _×D_ 4 := ( _I_<sup>4</sup> _/µ_ ˆ1) _×_ ( _I_<sup>4</sup> _/_ (ˆ _µ_ 1 _◦ µ_ ˆ3 _◦ µ_ ˆ8)). 

The notation “( _D_ 4 _×D_ 4)” does not preclude monomials that contain _QI_ ’s from among both _Q_ 1 _, · · · , Q_ 4 and _Q_ 5 _, · · · , Q_ 8. Instead, it means that it is possible to _generate_ the entire collection of these monomials from the two disjoint sets, _{µ_ [1234] _}_ and _{µ_ [5678] _}_ . So, in fact, the full set is ( _D_ 4 _×D_ 4) = _{_ 1l _, µ_ [1234] _, µ_ [5678] _, µ_ [12345678] _}_ , and indeed may also be generated by the non-disjoint _µ_ [5678] and _µ_ [12345678], say. While this does not obstruct the identification of the set as ( _D_ 4 _×D_ 4), since it _can_ be generated from the disjoint _{µ_ [1234] _}_ and _{µ_ [5678] _}_ , it does point to an ambiguity that makes is difficult to identify mutually commuting monomial sets each given in terms of a generating set only. 

Although we have examined only the few lowest- _N_ cases, it is obvious that there is an upper limit on how many mutually commuting 4 _n_ -omials can be found, constructed from a fixed number, _N_ , of _QI_ ’s. We give here a recursive definition of this function: 



<!-- Start of picture text -->
0 for 0  ≤ N <  4;<br>κ( N ) := � ( N − 44)2 � + 1 for N = 4 ,  5 ,  6 ,  7; (13)<br><br>κ( N − 8) + 4 for N >  7, recursively .<br><!-- End of picture text -->

6 

and refer to the literature **[** 13,12 **]** for proofs. 

Finally, the topologies obtained by using _µ_ ˆ _j_ -projection operators from two mutually commuting sets that are related by _QI_ - and _µ_ ˆ _j_ -permutations are indistinguishable. We thus proceed to classify the different types of such iterated Z2-quotients up to _QI_ - and _µ_ ˆ _j_ -permutations. 

## **2 Reformulations of the Problem** 

The recursive procedure started in section 1.3 is fairly clear and intuitive. It may be summarized as the following algorithm: 

1. Find all inequivalent maximal sets, _Sα_ , of mutually commuting doubly-even _QI_ -monomials, 

2. For each _Sα_ , construct the power-set, _P_ ( _Sα_ ), of all products of _QI_ -monomials within _Sα_ , then identify those elements of _P_ ( _Sα_ ) which are equivalent up to _QI_ - and _µ_ ˆ _j_ -permutations; call this set _P∗_ ( _Sα_ ). 

3. Construct all iterated quotients of the form ( _I_<sup>_N_</sup> _/µ_ ˆ _α,j_ ), for _µ_ ˆ _α,j ∈ P∗_ ( _Sα_ ). 

However, explicit constructions demonstrate that this becomes humanly intractable for larger _N_ , and more efficient approaches are desired **[** 12 **]** . 

The first objective is to efficiently address the task 1 in the above algorithm. Thereafter, the task 2 is straightforward, but obviously computation-intensive: it involves first the construction of the power-set, _P_ ( _Sα_ ), for each set _Sα_ and then the sifting for _QI_ - and _µ_ ˆ _j_ -permutation inequivalent elements to obtain the set of permutation-inequivalent subsets, _P∗_ ( _Sα_ ); a pre-selective construction of the latter would be clearly preferable. 

## _2.1 A Graphic Depiction_ 

Since the supersymmetry generators, _QI_ , may be freely permuted, one may think of them as an unordered set, _V_ , represented graphically by _N_ nodes. The desired _QI_ -monomials (3) then correspond to _wi_ -gons, _G_ ( _iwi_ ) _⊂ V_ , for which Eq. (3) implies 



<!-- Start of picture text -->
( wi ) ( wi )<br>µ ˆ i �→ Gi , |Gi |  =  wi = 0 mod 4 (14)<br><!-- End of picture text -->

and are representable as _wi-gons_ within _V_ ; to distinguish the _Gi_ ( _wi_ )’s, we may color them distinctly. 

The function 



<!-- Start of picture text -->
d ( G ( iwi ) , G ( jwj )) :=  wi  +  wj − 2�� Gi ( wi ) ∩ G ( jwj )�� , (15)<br><!-- End of picture text -->

counts in how many nodes _G_ ( _iwi_ ) and _G_ ( _jwj_ ) differ. Corresponding to the identity 1l = _µ_ [ _−_ ] (the empty _QI_ monomial, with no _QI_ ’s), we denote the empty graph (no nodes and no edges) by ‘ **0** ’. We then have that 



<!-- Start of picture text -->
d ( G ( iwi ) ,  0 ) =  wi , ∀i & 0  ≤ wi ≤|V | . (16)<br><!-- End of picture text -->

The condition that _µ_ ˆ _i_ and _µ_ ˆ _j_ have an even number of _QI_ ’s in common implies that 



<!-- Start of picture text -->
|Gi ( wi ) ∩ G ( jwj ) | ≡ 0 mod 2 . (17)<br><!-- End of picture text -->



<!-- Start of picture text -->
7<br><!-- End of picture text -->

Eqs. (14) and (17) then imply that: 



<!-- Start of picture text -->
d ( Gi ( wi ) , G ( jwj )) ≡ 0 mod 4 . (18)<br><!-- End of picture text -->

Thus, by iteratively listing _G_ ( _iwi_ )’s subject to conditions (14) and (17), the condition (18) is guaranteed for every pair in such a list. Furthermore, writing: 

we have that: 



<!-- Start of picture text -->
G ( iwi ) +  G ( jwj ) := ( G ( iwi ) ∪ G ( jwj ))  \  ( Gi ( wi ) ∩ G ( jwj )) , (19)<br>G ( iwi ) +  G ( jwj ) =  G ( kwk ) , with wk =  d ( Gi ( wi ) , G ( jwj )) (18) ≡ 0 mod 4 . (20)<br><!-- End of picture text -->

That is, the sum of any two of our 4 _n_ -gons is also a 4 _n_ -gon. From this, it also follows that: 



<!-- Start of picture text -->
If G ( iwi ) ∩ G ( jwj ) =  ∅ , then wi, wj < |Gi ( wi ) +  G ( jwj ) | ; (21)<br>If G ( iwi ) ⊂ G ( jwj ) , then Gi ( wi ) ∩ G ( jwj ) =  Gi ( wi ) , and<br>( wi ) ( wj ) ( wj ) ( wi )<br>Gi +  Gj =  Gj \ Gi . (22)<br><!-- End of picture text -->

( _wi_ ) ( _wj_ ) The results (21)–(22) permit us to systematically select the smaller _wi_ -gons: For _Gi_ + _Gj_ to ( _wj_ ) be smaller than _Gj_ and so its more efficient replacement, Eqs. (20) and (15) would have to imply that 



<!-- Start of picture text -->
�� G ( iwi ) +  G ( jwj )�� < gj , i.e. �� G ( iwi ) ∩ G ( jwj )�� > 21 gi . (23)<br><!-- End of picture text -->

Now, 

1. If _wi_ = 4, then (23) implies that _|Gi_ ( _wi_ ) _∩ G_ ( _jwj_ ) _| >_ 2, _i.e._ , _|Gi_ ( _wi_ ) _∩ G_ ( _jwj_ ) _| ≥_ 4 whereupon _G_ ( _iwi_ ) _⊂ G_ ( _jwj_ ), so that _G_ ( _jwj_ ) may be replaced by the smaller _Gi_ ( _wi_ ) + _G_ ( _jwj_ ), by Eq. (22). 

2. If _wi_ = 8, then (23) implies that _|G_ ( _iwi_ ) _∩ G_ ( _jwj_ ) _| >_ 4, and owing to (20) then _|Gi_ ( _wi_ ) _∩ G_ ( _jwj_ ) _| ≥_ 8; but then _G_ ( _iwi_ ) _⊂ G_ ( _jwj_ ), so that _G_ ( _jwj_ ) may be replaced by the smaller _Gi_ ( _wi_ ) + _G_ ( _jwj_ ), by Eq. (22). 

3. If _wi_ = 12, then (23) implies that _|Gi_ ( _wi_ ) _∩ G_ ( _jwj_ ) _| >_ 6, _i.e._ , _|Gi_ ( _wi_ ) _∩ G_ ( _jwj_ ) _| ≥_ 8; it then remains ( _wi_ ) ( _wj_ ) ( _wi_ ) ( _wj_ ) 

undetermined which are the smaller two from among _Gi , Gj_ and _Gi_ + _Gj_ . 

This proves: 

**Proposition 2.1** _Let G_ ( _iwi_ ) _, G_ ( _jwj_ ) _both be w∗-gons satisfying the conditions (14) and (17). Then,_ ( _wj_ ) _for wi ≤_ 8 _, the condition (23) is both necessary and sufficient for replacing Gj with the smaller G_ ( _iwi_ ) + _Gj_ ( _wj_ ) _; for wi ≥_ 12 _, Eq. (23) is only necessary._ 

## _2.2 Error-Detecting/Correcting Codes_ 

We note that every monomial constructed from the _N_ supersymmetry generators _QI_ corresponds, in a 1–1 fashion, to a binary _N_ -digit number ( _N_ -vector), the digits (components) of which are read off as follows: 



<!-- Start of picture text -->
µ ˆ j =  Q 1 aj 1 Q 2 aj 2 · · · QNajN �→ a j := ( aj 1 , aj 2 , · · · , ajN ) , ajl ∈{ 0 ,  1 } . (24)<br>8<br><!-- End of picture text -->

and where 



<!-- Start of picture text -->
N<br>� ajl =  wj ≡ 0 mod 4 , j = 1 , · · · , k , (3 ′ )<br>l =1<br><!-- End of picture text -->

echoes Eqs. (3) and (14). Thus, for example: 



<!-- Start of picture text -->
 µ ˆ1 �→ 0001111 ,<br><br> µ ˆ2 �→ 0111100 ,<br><br> µ ˆ1 �→ 001111 ,  µ ˆ1  ◦ µ ˆ2 �→ 0110011 ,<br>N =6 : µ ˆ2 �→ 111100 , N =7 : µ ˆ3 �→ 1010101 , (25)<br> <br> µ ˆ1  ◦ µ ˆ2 �→ 110011 ;  µ ˆ1  ◦ µ ˆ3 �→ 1011010 ,<br> µ ˆ2  ◦ µ ˆ3 �→ 1101001 ,<br><br> µ ˆ1  ◦ µ ˆ2  ◦ µ ˆ3 �→ 1100110 ;<br><!-- End of picture text -->

and so on. 

It turns out that each such collection of _k_ binary _N_ -digit numbers ( _N_ -vectors) forms an (2error-detecting and 1-error-correcting) [ _N, k_ ]-code **[** 14,15 **]** , and their double-evenness (divisibility of _wi_ by 4) by virtue of Eq. (20), guarantees that they are all _self-orthogonal_ . In fact, most of the preceding section, _§_ 2.1, is straightforward to re-cast into the corresponding statements about such [ _N, k_ ]-codes. In fact, the function (15) is well known as the _Hamming distance_ between two code-words, and (16) as the _Hamming weight_ of a code-word. 

Just as the monomials _µ_ ˆ1 = _Q_ 1 _Q_ 2 _Q_ 3 _Q_ 4 _,_ ˆ _µ_ 2 = _Q_ 3 _Q_ 4 _Q_ 5 _Q_ 6 for _N_ = 6, and _µ_ ˆ1 = _Q_ 1 _Q_ 2 _Q_ 3 _Q_ 4 _,_ ˆ _µ_ 2 = _Q_ 3 _Q_ 4 _Q_ 5 _Q_ 6 _,_ ˆ _µ_ 3 = _Q_ 1 _Q_ 3 _Q_ 5 _Q_ 7 for _N_ = 7, _etc._ , generate all the others in the collections (25), every other set, _Sα_ of mutually commuting, doubly-even monomials in _Q_ 1 _, · · · , QN_ has a _generating set_ . These generating sets are by no means unique: the full collection of _µ_ ˆ _j_ -monomials for _N_ = 6 is equally well generated by either two from among _µ_ ˆ1 _,_ ˆ _µ_ 2 _,_ (ˆ _µ_ 1 _◦ µ_ ˆ2), and all choices are equivalent to each other via _QI_ - and _µ_ ˆ _j_ -permutations. For higher _N_ , 

1. the number of such distinct generating sets is combinatorially larger, 

2. they are not all equivalent to each other, 

3. both the automorphism groups and the number of inequivalent classes grows combinatorially. 

The situation is identical with the [ _N, k_ ]-codes specified by the mapping (24). 

There is a considerable body of literature, even in book form **[** 14,15 **]** , on error-detecting/correcting codes, but much of the research in this field focuses on codes containing code-words with weights no smaller than a certain minimum. By contrast, the very definition (14) implies that we are interested in codes consisting only of doubly-even code-words, _i.e._ , the Hamming weight of every code-word must be divisible by 4, not merely ‘larger than 3’. 

Furthermore, (1 _|N_ )-supersymmetry and its representations occur in physics applications in at least three different ways: ( **1** ) dimensional reduction of the ( _real_ ) spacetime in field theories, ( **2** ) dimensional reduction of the “underlying” theory<sup>_8_</sup> of string-theory and its _M_ - and _F_ -theory extensions, and ( **3** ) effective supersymmetry in the Hilbert space of all supersymmetric quantum field 

> _8_ This is well understood for (super)string theory, where the “underlying” theory is a quantum field theory with the world-sheet of the string as the domain space; it is not known precisely what sort of theories constitute the “underlying” theories of _M_ - and _F_ -theory. 

9 

theories. In case ( **1** ), _N_ will be limited, except for the low, _N_ = 1 _,_ 2 _,_ 3 cases, to being divisible by 4. However, in the remaining two cases, this restriction is far less strict and depends on the details of the dynamics of the concrete model considered. However, various considerations place a relatively well-accepted _upper_ bound: _N ≤_ 32 from considerations in _M_ -theory **[** 16 **]** . 

Given a fixed _N_ , it is desirable to find _all_ indecomposable representations of (1 _|N_ )-supersymmetry, as all these may, conceivably, serve as building blocks in various such theories. This implies that we _do_ need all possible Adinkra topologies, _i.e._ , all [ _N, k_ ]-codes, where _k ≤_ κ( _N_ ) as defined in Eq. (13). 

Binary [ _N,_ κ( _N_ )]-codes are _maximal_ in the information-theoretic sense guaranteed by Shannon’s theorem: the fraction _k/N_ is called the _information rate_ of an [ _N, k_ ]-code and measures how much of the information is being transmitted. The maximal κ( _N_ ) therefore corresponds to the maximal information rate: κ( _N_ ) _/N ≤_ 50 %, and κ( _N_ ) _/N_ = 50 % only when _N_ = 0 mod 8. 

In turn, for any fixed _N_ , the [ _N,_ κ( _N_ )]-codes also correspond to _maximal_ iterated Z2-quotients of _I_<sup>_N_</sup> ; that is, the iterated quotient is done the maximal, κ( _N_ ), number of times. Dually, the number of nodes in the resulting Adinkra is _minimal_ for the fixed _N_ : the size of the corresponding indecomposable (1 _|N_ )-supermultiplet, (2<sup>_N−k−_1</sup> _,_ 2<sup>_N−k−_1</sup> ), is minimal for _k_ = κ( _N_ ). 

Note, however, that these codes and Adinkra topologies for _N >_ 9 are _not unique_ ! For example, rather famously, there exist two distinct maximal binary doubly-even [16 _,_ 8]-codes, corresponding to the Lie algebras _E_ 8 _×E_ 8 and _D_ 16 

Now, every [ _N, k_ ]-code has a generating set consisting of _k N_ -digit binary numbers, which corresponds to a binary matrix of _k_ rows and _N_ columns. This matrix is of maximal rank **[** 15 **]** . Using Gauss-Jordan row operations and column-permutations only (and so replacing a generating set by an equivalent one), this matrix can then be brought into the format [ 1l _k |_ A ], where A is an ( _N −k_ ) _× k_ binary matrix, called the _redundancy part_ , and 1l _k_ is the _k × k_ identity matrix. 

It is then tempting to ( _falsely_ ) conclude that all binary [ _N, k_ ]-codes are classified by classifying all smaller ( _N −k_ ) _× k_ matrices, A. 

On one hand, the list of all inequivalent binary ( _N −k_ ) _× k_ matrices will be redundant as a list of all binary [ _N, k_ ]-codes, since the complete generator set matrix, [ 1l _k |_ A ] admits more columnpermutations than A alone: inequivalent A-matrices may correspond to equivalent [ 1l _k |_ A ]-matrices. With this problem alone, we could still classify all inequivalent A-matrices, and thereafter sort out the ‘external’ equivalences due to the larger automorphism group of [ 1l _k |_ A ]. 

On the other hand, however, a list of inequivalent binary A-matrices also provides an _incomplete_ list of binary [ _N, k_ ]-codes: 

**Proposition 2.2** _The redundancy parts of generator sets of binary_ [ _N, k_ ] _-codes are not all submatrices of the redundancy parts of the generator sets of_ maximal _binary_ [ _N,_ κ( _N_ )] _-codes._ 

**Proof:** Since the redundancy part has ( _N −k_ ) columns, every binary [ _N, k_ ]-code can be generated by code-words of Hamming weight no more than ( _N −k_ )+1: at most ( _N −k_ ) 1’ in the redundancy part, and precisely one 1 in 1l _k_ . 

10 

But, for _k <_ κ( _N_ ), this means that a binary [ _N, k_ ]-code may well have generators of weight □<sup>✓</sup> ( _N −k_ ) _>_ ( _N −_ κ( _N_ )), and so not be equivalent to any subcode of any binary [ _N,_ κ( _N_ )]-code. **Remark 2.1** : An extreme example is provided as follows: binary [32 _,_ 16]-codes are maximal in that they are generated by the maximal number of generators, 16 = κ(32). The redundancy part of such codes’ generator sets is a 16 binary matrix. The maximal weight of the generators is then no more than 16 + 1, and having to be divisible by four, it must be 16. The maximal weight of the redundancy part of any generator must therefore be 15. 

By contrast, the generator 1111 1111 1111 1111 1111 1111 1111 1111 of the binary [32 _,_ 1]-code has weight 32. The weight of its redundancy part is 31, and so could not be a sub-matrix of the redundancy part of any binary [32 _,_ 16]-code. 

**Remark 2.2** : Of course, the _full_ binary [32 _,_ 16]-codes may well (in fact, they always do) contain the above weight-32 codeword, so that another generator set of _any_ binary [ _N, k_ ]-code would have contained this code-word. 

In fact, we have: 

**Proposition 2.3** _For every k <_ κ( _N_ ) _, every binary_ [ _N, k_ ] _-code is a subcode of some binary_ [ _N,_ κ( _N_ )] _-code._ 

**Proof:** It follows from the proofs of Theorem 7 and Lemma 7 of Ref. **[** 13 **]** , that every binary, doublyeven [ _N, k_ ]-code, with _k <_ κ( _N_ ), may be completed to a binary, doubly-even [ _N,_ κ( _N_ )]-code by adding (κ( _N_ ) _−k_ ) linearly independent generators and the generated code-words; see Ref. **[** 12 **]** . □<sup>✓</sup> However, this may be difficult to discern from any preferred choice of generator sets. 

_2.3_ 1 _≤ N ≤_ 8 

The results for 1 _≤ N ≤_ 8 are presented in Fig 1. Then, for example, the code-word corresponding to the tetragon _G_ (4)1<sup>=</sup><sup>_{_1</sup><sup>_,_2</sup><sup>_,_3</sup><sup>_,_4</sup><sup>_}_correspondstothebinarynumber</sup><sup>_· · ·_00001111,</sup><sup>_G_</sup> (4)2<sup>=</sup><sup>_{_1</sup><sup>_,_3</sup><sup>_,_4</sup><sup>_,_6</sup><sup>_}_</sup> corresponds to _· · ·_ 00101101, _G_ (4)3 = _{_ 1 _,_ 2 _,_ 5 _,_ 6 _}_ corresponds to _· · ·_ 00110011, and so on. The codes 



<!-- Start of picture text -->
I 1 I 2 I 3 D 4 I 1 ×D 4 D 6 E 7 E 8<br>1111 0 1111 00 1111 000 1111 0000 1111<br>11 1100 011 1100 0011 1100<br>101 0101 1111 0000<br>0101 0101<br><!-- End of picture text -->

**Figure 1** : The tetragons representing the binary [ _N,_ κ( _N_ )]-codes’ generator sets for 1 _≤ N ≤_ 8. 

are then read off the graphs by identifying the nodes as binary digits, following the pattern: 



<!-- Start of picture text -->
1 3 5 7 · · ·<br>(26)<br>2 4 6 8 · · ·<br><!-- End of picture text -->

11 

Initially, the code-words themselves are given underneath the graphs, inked in a color that corresponds to the tetragons in the graphs. Note that the blue tetragon is depicted as a straight line, present in the _E_ 7 and _E_ 8 graphs, whereas the red, green and yellow ones are squares; this appearance is of course immaterial. There are also many other depictions of the same and equivalent colored subsets; the essential is, however, the adherence to Eq. (17). 

Also, for each _N_ , the generator sets of the _maximal_ codes are presented. This then corresponds to a _maximal_ iterated Z2-quotient of _I_<sup>_N_</sup> ; ‘intermediate’ topologies are obtained by dropping one or more of the generators, _i.e._ , binary vectors, _i.e._ , Z2 quotients from the iteration. 

Combining the well known fact **[** 15 **]** that binary [ _N, k_ ]-codes can be obtained from binary [ _N_<sup>_′_</sup> _, k_ ]- codes by _puncturing_ when _N_<sup>_′_</sup> = _N_ +1 and the above results, we see that all binary doubly-even [ _N, k_ ]-codes with _N ≤_ 32 and _k ≤_ κ( _N_ ) may be obtained one from another, and so form a tree: one starts from the empty code, which is the case for 



<!-- Start of picture text -->
N = 1 : [1 ,  0] = [0] , N = 2 : [2 ,  0] = [00] , N = 3 : [3 ,  0] = [000] , (27)<br><!-- End of picture text -->

and obtains the first non-empty code at 



<!-- Start of picture text -->
N = 4 : [4 ,  0] = [0000]  ⊂ [4 ,  1] = [ 0000 1111 ] , (28)<br><!-- End of picture text -->

with the empty code its subset. To conserve space, we revert to only listing a generator set rather than the full code. Adopting the notation [G]<sup>_N_</sup> _k_<sup>,whereGisageneratorsetofacode,wehavethe</sup> initial stages of our tree of codes, based on the results from _§_ 1.3.2 and also given in Figure 1: 



<!-- Start of picture text -->
[ − ] 1 0 [ − ] 2 0 [ − ] 3 0 [ − ] 4 0 [ − ] 5 0 [ − ] 6 0 [ − ] 7 0 [ − ] 8 0<br>A<br>PPP [11111111]18<br>A<br>A<br>[0001111] 1 7 HH [ 00001111]1 8<br>[1111]1 4 [01111]1 5 @@ [001111]1 6 [ 00001111 11110000 ] 82<br>[ 001111 111100 ] 62 [ 0001111 0111100 ] 72 [ 00001111 00111100 ] 82<br>B (29)<br>B 00111100<br>B @@ �0000111111110000�83<br>0111100 0011 1100<br>BB �00011111010101�73 �0000111101010101�83<br>00111100<br>11110000<br>@@ �0000111101010101�84<br><!-- End of picture text -->

12 

|**1**|**2**|**3**|**4**|**_N_**<br>**5**|**6**|**7**|**8**|||
|---|---|---|---|---|---|---|---|---|---|
|_I_<sup>1</sup><br>(1;1)|_I_<sup>2</sup><br>(2;2)|_I_<sup>3</sup><br>(4;4)|_I_<sup>4</sup><br>(8;8)|_I_<sup>5</sup><br>(16;16)|_I_<sup>6</sup><br>(32;32)|_I_<sup>7</sup><br>(64;64)|_I_<br>(128;|<sup>8</sup><br>128)|_I_<sup>8</sup><br>**�**<br>**�**<br>**@@**<br>**R**|
||||_D_4<br>(4;4)|_I_<sup>1</sup>_×D_4<br>(8;8)|_I_<sup>2</sup>_×D_4<br>(16;16)|_I_<sup>3</sup>_×D_4<br>(32;32)|_I_<sup>4</sup>_×D_4<br>(64;64)<br>|_A_8<br>(64;64)|_I_<sup>4</sup>_×D_4<br>_A_8<br>**?**<br>****<br>****<br>****<br>**+**<br>**?**|
||||||_D_6<br>(8;8)|_I_<sup>1</sup>_×D_6<br>(16;16)|_D_4_×D_4<br>(32;32)|_I_<sup>2</sup>_×D_6<br>(32;32)|<br><br>_D_4_×D_4<br>_I_<sup>2</sup>_×D_6<br><br>****<br>****<br>|
|||||||_E_7<br>(8;8)|_D_8<br>(16;16)<br><br>_E_<br>(8;|_I_<sup>1</sup>_×E_7<br>(16;16)<br>8<br>8)|**?**<br> <br>****<br>**+**<br>**?**<br>_I_<sup>1</sup>_×E_7<br>_D_8<br>**@@**<br>**R**<br>**�**<br>**�**<br>_E_8|



**Table 1** : The ‘fundamental’ indecomposable (1 _|N_ )-supermultiplet families for 1 _≤ N ≤_ 8, indicated by their Adinkra topology label and the number of bosons and fermions. To the right is the pattern of quotient iterations for _N_ = 8, the lowest case where this is not linear. 

corresponding to the (evolutionary) tree of Adinkra topologies, named in _§_ 1.3.2 and also in Figure 1: 



<!-- Start of picture text -->
I 1 I 2 I 3 I 4 I 5 I 6 I 7 I 8<br>J XXXX  A 8<br>J<br>J<br>I 4 ×D 4<br>J  D 4 I 1 ×D 4 I 2 ×D 4  I 3 ×D 4 HH<br>D 4 ×D 4<br>(30)<br>ZZZ  D 6 I 1 ×D 6 I 2 ×D 6<br>PPP<br>P D 8<br>ZZZZ  E 7 I 1 ×E 7<br>aaaaa E 8<br><!-- End of picture text -->

and each of which, by virtue of the ‘hanging gardens theorem’ of Ref. **[** 1 **]** , corresponds to a _family_ of indecomposable representations of (1 _|N_ )-supersymmetry, growing combinatorially with _N_ . 

In “reading” the trees (29)–(30) from right to left, the links indicate “puncturing” **[** 15 **]** : dropping a supersymmetry generator, so _N �→_ ( _N −_ 1), whereas the left-to-right direction corresponds to “extending” the codes. On the other hand, each column in these, horizontal depictions of the trees (29)–(30)—corresponding to horizontal _levels_ in the more traditional, vertical depiction, is clearly seen to be partitioned by variable _k_ . A code [G]<sup>_N_</sup> _k_<sup>may then be obtained from [G</sup><sup>_′_]</sup><sup>_N_</sup> _k_ +1<sup>by the</sup> _lateral_ transformation of dropping one of the generators, and _vice versa_ , from [G<sup>_′′_</sup> ]<sup>_N_</sup> _k−_ 1<sup>byadding</sup> a generator. These four operations provide the basic transformations of codes (and so Adinkra topologies) from one into another. Additional, more complex operations are also possible **[** 15 **]** . 

To conclude, we list the number of bosons and fermions in the supermultiplets with the corresponding topologies (30) in Table 1. 

13 

## _2.4 Even More Than That!_ 

Recall that additional supermultiplets may be defined using the ‘fundamental’ ones and linear algebra, in precise analogy with representations of Lie algebras; the difference is only that the number of ‘fundamental’ indecomposable representations with which to construct other ones is increasingly larger as _N_ grows<sup>_9_</sup> . 

For example, let **_X_** be a (1 _|_ 4)-supermultiplet with the _D_ 4 topology, and **_Y_** the direct sum of two (1 _|_ 4)-supermultiplets with the _I_<sup>4</sup> topology. Using the hanging garden theorem of Ref. **[** 1 **]** , the bosons and the fermions may be redefined so that, in order of increasing engineering dimension, their numbers are: (2; 4; 2) for **_X_** , and (2; 8; 12; 8; 2) for **_Y_** . It is now possible to define the (1 _|_ 4)supermultiplet **_Y_** _/_ **_X_** with (0; 4; 10; 8; 2) independent component fields, having gauged away the lowest (2; 4; 2) component fields of **_Y_** by **_X_** . This is the cokernel of a supersymmetry-preserving map **_X_** _→_ **_Y_** . 

Alternatively, we may shift the engineering dimensions of **_X_** , so its top component is on par with the top component of **_Y_** ; denote this **_X_**<sup>_′_</sup> . We may then constrain **_Y_** to the kernel of a supersymmetry-preserving map **_Y_** _→_ **_X_**<sup>_′_</sup> , which has (2; 8; 10; 4; 0) independent component fields. This in fact fits the usual definition of a complex-linear superfield from (4 _|_ 1)-supersymmetry, where the map is provided by the quadratic superderivative _D_<sup>¯</sup> _α_ ˙ _D_<sup>¯</sup><sup>_α_˙</sup> : a complex-linear supermultiplet **Ψ** _⊂_ **_Y_** is defined to satisfy _D_<sup>¯</sup> ˙ _αD_<sup>¯</sup><sup>_α_˙</sup> **Ψ** = 0, this being the kernel of _D_<sup>¯</sup> _α_ ˙ _D_<sup>¯</sup><sup>_α_˙</sup> **_Y_** _→_ **_X_**<sup>_′_</sup> . 

Quite clearly, this provides for a recursive explosion of (1 _|N_ )-representations, foreshadowed in Ref. **[** 1 **]** , which presents a semi-infinite sequence of such, ever-larger representations of the lowest non-trivial (1 _|_ 3)-supersymmetry. 

## _2.5_ 9 _≤ N ≤_ 16 



<!-- Start of picture text -->
Without further ado, we find:<br>N = 9 N = 10 N = 11 N = 12 N = 13 N = 14<br>E 8 ×I 1 E 8 ×I 2 E 8 ×I 3 E 8 ×D 4 E 8 ×D 4 ×I 1 E 8 ×D 6<br>D 10 D 10 ×I 1 D 12 D 12 ×I 1 D 14<br>(31)<br>D 4 ×E 7 D 6 ×E 7 E 7 ×E 7<br>E 13 E 14<br><!-- End of picture text -->

for _N ∈_ [9 _,_ 14], each column with a fixed, indicated _N_ , and which correspond to the codes indicated in Table 2. 

> _9_ By sharp contrast, Lie algebras have a finite number of ‘fundamental’ representations _fixed per type_ : for all _n_ , _An_ has the complex ( _n_ +1)-vector and its conjugate, _Bn_ the (pseudo-)real 2<sup>_n_</sup> -spinor, _Cn_ the pseudo-real 2 _n_ -vector, _Dn_ the two 2<sup>_n−_1</sup> -spinors, and _G_ 2 _, F_ 4 _, E_ 6 _, E_ 7 and _E_ 8 their 7,- 26,- 27,- 56- and 248-dimensional representations. All other representations are obtained from these as (iterated) kernels and cokernels of maps between tensor products of these ‘fundamental’ representations. 

14 

|**_N_ = 9**|**_N_ = 10**|**_N_ = 11**|**_N_ = 12**|**_N_ = 13**|**_N_ = 14**|
|---|---|---|---|---|---|
|_I_<sup>1</sup>_×E_8<br>0 00001111<br>0 00111100|_I_<sup>2</sup>_×E_8<br>00 00001111<br>00 00111100|_I_<sup>3</sup>_×E_8<br>000 00001111<br>000 00111100|_D_4_×E_8<br>0000 00001111<br>0000 00111100<br>0000 11110000|_I_<sup>1</sup>_×D_4_×E_8<br>00000 00001111<br>00000 00111100<br>00000 11110000|_D_6_×E_8<br>000000 00001111<br>000000 00111100<br>000000 11110000<br>000000 01010101|
|0 11110000<br>0 01010101|00 11110000<br>00 01010101|000 11110000<br>000 01010101|0000 01010101<br>1111 00000000|00000 01010101<br>01111 00000000|001111 00000000<br>111100 00000000|
||_D_10<br>0000001111<br>0000111100<br>0011110000<br>1111000000|_I_<sup>1</sup>_×D_10<br>0 0000001111<br>0 0000111100<br>0 0011110000<br>0 1111000000|_D_12<br>000000001111<br>000000111100<br>000011110000<br>001111000000<br>111100000000|_I_<sup>1</sup>_×D_12<br>0 000000001111<br>0 000000111100<br>0 000011110000<br>0 001111000000<br>0 111100000000|_D_14<br>00000000001111<br>00000000111100<br>00000011110000<br>00001111000000<br>00111100000000<br>11110000000000|
|||_E_7_×D_4<br>0000000 1111<br>0001111 0000<br>0111100 0000<br>1010101 0000||_E_7_×D_6<br>0000000 001111<br>0000000 111100<br>0001111 000000<br>0111100 000000<br>1010101 000000|_E_7_×E_7<br>0000000 0001111<br>0000000 0111100<br>0000000 1010101<br>0011110 0000000<br>1111000 0000000<br>1010101 0000000|
|||||_E_13<br>0000000001111<br>0000000111100<br>0000011110000<br>0001111000000<br>1110101010101|_E_14<br>00000000001111<br>00000000111100<br>00000011110000<br>00001111000000<br>00111100000000<br>11010101010101|



**Table 2** : The code-bases corresponding to the graphs (31), headed with the names of the corresponding Cliffordinkras. 

Finally, for _N_ = 15 _,_ 16, we find: 



<!-- Start of picture text -->
N = 15 N = 16<br>E 8 ×E 7 E 8 ×E 8<br>(32)<br>E 15 D 16<br><!-- End of picture text -->

which correspond to the codes in Table 3. 

|**_N_ **|**= 15**|**_N_ =**|**16**|
|---|---|---|---|
|||_E_8_×E_8|_D_16|
|_E_7_×E_8|_E_15|00000000 00001111|0000000000001111|
|0000000 00001111|000000000001111|00000000 00111100|0000000000111100|
|0000000 00111100|000000000111100|00000000 11110000|0000000011110000|
|0000000 11110000|000000011110000|00000000 01010101|0000001111000000|
|0000000 01010101|000001111000000|00001111 00000000|0000111100000000|
|0001111 00000000|000111100000000|00111100 00000000|0011110000000000|
|0111100 00000000|011110000000000|11110000 00000000|1111000000000000|
|1010101 00000000|101010101010101|01010101 00000000|1010101010101010|



**Table 3** : The code-bases corresponding to the graphs (32), headed with the names of the corresponding Cliffordinkras. 

15 

**Remark 2.3** : A remark about our notation is in order. The Adinkra topology types, _D_ 2 _n_ , occurring for example in the middle row of Table 2, derive their name from the corresponding standard in the coding literature **[** 13,14,15 **]** . In all _n̸_ = 0 mod 4 cases, the _D_ 2 _n_ -type codes have _k_ = ( _n−_ 1) generators. However, at _n_ = 0 mod 4, the codes in this straightforward sequence of _D_ 2 _n_ -type become non-maximal, since an additional, weight-2 _n_ generator becomes available. For _n_ = 4, the addition of this extra generator results in the _E_ 8 code, but for _n_ = 8 _,_ 12 _,_ 16 _, · · ·_ , it is this _augmented_ , maximal code that is called _D_ 2 _n_ , rather than the non-maximal one. It would have been more reasonable to keep _D_ 2 _n_ for the uniform sequence: 



<!-- Start of picture text -->
D 14<br>D 12<br>1111 D 4 001111 D 6 0000111100111100 D 8 & 0000111100111100 E 8 00000011110000111100 D 10 000000001111000000111100000011110000 000000000011110000000011110000000011110000 (33)<br>111100 11110000 0011110000 00001111000000<br>11110000 � 01010101� 1111000000 001111000000 00111100000000<br>111100000000<br>11110000000000<br><!-- End of picture text -->

and so also have: 



<!-- Start of picture text -->
E 16<br>D 16<br>0000000000001111<br>0000000000001111<br>0000000000111100<br>0000000000111100<br>0000000011110000<br>00000000111100000000001111000000 and 0000001111000000 , (34)<br>0000111100000000<br>0000111100000000<br>0011110000000000<br>0011110000000000<br>1111000000000000<br>1111000000000000<br>0101010101010101<br><!-- End of picture text -->

and so on, following the _N_ = 8 naming convention. In fact however, the standard nomenclature has no _E_ 16, and instead labels: 

|No Name<br>0000000000001111<br>0000000000111100<br>0000000011110000<br>0000001111000000<br>0000111100000000<br>0011110000000000<br>1111000000000000|and|_D_16<br>0000000000001111<br>0000000000111100<br>0000000011110000<br>0000001111000000<br>0000111100000000<br>0011110000000000<br>1111000000000000<br>0101010101010101|(35)|
|---|---|---|---|



We then call the (non-maximal) code in the left-hand side of (35) _D_ 16<sup>_∗_,asitmaybeobtainedfrom</sup> _D_ 16 by omitting the largest-weight generator. 

Other than that, the _EN_ -type graphs presented here share a certain ‘sequential resemblance’, best gleaned from the corresponding graphs in (31) and (32). Also, we have used the multiplicative notation, as in _I_<sup>2</sup> _×D_ 4, since we are primarily interested in the Adinkra topology types; for codes, this should be interpreted as the direct sum **[** 14,15 **]** . 

The fact that graphs turn out to be quite useful in listing codes is not surprising: the issue of code-(in)equivalence is closely related to graph-(in)equivalence **[** 17 **]** . For not too large _N_ , however, innate human perception and pattern recognition then aids us in more easily discerning inequivalent graphs than the corresponding codes. 

The code and Adinkra topology trees (29)–(30) are then extended by the maximal codes in Tables 2 and 3, and all their subcodes, following the procedure discussed for the 1 _≤ N ≤_ 8 cases. There are clearly many more codes and corresponding Adinkra topologies in the 9 _≤ N ≤_ 16 and 0 _≤ k ≤_ κ( _N_ ) batch than in the previous, 1 _≤ N ≤_ 8 and 0 _≤ k ≤_ κ( _N_ ) cases, and we omit listing them all and assembling into the extension of the trees (29)–(30). 

16 

## _2.6 N >_ 16 

The grahical and combinatorial complexity of the task of finding even just the maximal codes now begins to surpass the common observational pattern-recognition for _exhaustively and effectively_ constructing all inequivalent graphs and so all the codes and all the Adinkra topologies. We thus seek a computer code that would do so. 

## **3 Conclusions** 

Previous work has shown that the problem of classifying the finite-dimensional, off-shell, linear representations of (1 _|N_ )-supersymmetry, known as (1 _|N_ )-supermultiplets, may be factored **[** 1 **]** . All such representations consist of a graded vector space, spanned by an equal number of bosonic and fermionic component fields, which supersymetry transforms into each other. 

The coarse classification of these representations consists of specifying the _topologies_ available to the graphical rendition, Adinkras, of (1 _|N_ )-supermultiplets. With a topology fixed, the hanging garden theorem of Ref. **[** 1 **]** constructs, recursively, all the Adinkras, and so supermultiplets, with that topology. 

In this note, we describe a relationship between the topologies available to Adinkras, graphs designed to list them, and doubly-even error-correcting [ _N, k_ ]-codes. Here, _N_ denotes, respectively, the number of supersymmetry generators, the number of graph nodes, and the length of the binary codewords; in turn, _k_ parametrizes the size of the (1 _|N_ )-supermultiplets as (2<sup>_N−k−_1</sup> ; 2<sup>_N−k−_1</sup> )- dimensional, the number of certain 4 _n_ -gon subgraphs, and the number of generators of the code. We then present the complete results for 1 _≤ N ≤_ 16, with the maximal choice, _k_ = κ( _N_ ) in sections 2.3 and 2.5. The task of listing all the non-maximal cases 0 _≤ k <_ κ( _N_ ) is done for 1 _≤ N ≤_ 8 in section 2.3, resulting in the tree-diagrams (29)–(30). The particular results pertaining to error-correcting codes have been known before **[** 14,15 **]** , but have never been related to the iterated Z2-quotients of the _N_ -cube, much less to the topological structure of representations of any algebra, least of all supersymmetry. 

This now established connection, however, points to the inherent and formidable complexity in the task of the coarse classification, leading to a previously unsuspected abundance of representations so defined. In fact, not only is, as established here, the number of topologies available to Adinkras combinatorially growing with _N_ , so is the number of Adinkras _per_ topology **[** 1 **]** . Furthermore, the so constructed (1 _|N_ )-supermultiplets are merely the starting point in the usual recursive construction of higher-than-fundamental representations of any algebra, the simplest non-trivial infinite sequence of which was presented in Ref. **[** 1 **]** . 

**Acknowledgments:** The research of S.J.G. is supported in part by the National Science Foundation Grant PHY-0354401. T.H. is indebted to the generous support of the Department of Energy through the grant DE-FG02-94ER-40854. The Adinkras were drawn with the aid of _Adinkramat ⃝_ c 2008 by G. Landweber. 

17 

## **References** 

- [1] C. F. Doran, M. G. Faux, S. J. Gates, Jr., T. H¨ubsch, K. M. Iga, G. D. Landweber, _On graph-theoretic identifications of Adinkras, supersymmetry representations and superfields_ , Int. J. Mod. Phys. A22 (2007) 869–930. `math-ph/0512016` 

- [2] S. J. Gates, Jr., L. Rana, _Ultramultiplets: A new representation of rigid 2-d, N =8 supersymmetry_ , Phys. Lett. B342 (1995) 132–137. `hep-th/9410150` 

- [3] S. J. Gates, Jr., L. Rana, _A theory of spinning particles for large N -extended supersymmetry_ , Phys. Lett. B 352 (1-2) (1995) 50–58. `hep-th/9504025` 

- [4] S. J. Gates, Jr., L. Rana, _A theory of spinning particles for large N -extended supersymmetry. II_ , Phys. Lett. B 369 (3-4) (1996) 262–268. `hep-th/9510151` 

- [5] Z. Kuznetsova, M. Rojas, F. Toppan, _Classification of irreps and invariants of the N -extended supersymmetric quantum mechanics_ , JHEP 03 (2006) 098. `hep-th/0511274` 

- [6] F. Toppan, _Irreps and off-shell invariant actions of the N -extended supersymmetric quantum mechanics_ . `hep-th/0610180` 

- [7] S. J. Gates, Jr., W. Linch, J. Phillips, L. Rana, _The fundamental supersymmetry challenge remains_ , Gravit. Cosmol. 8 (1-2) (2002) 96–100. `hep-th/0109109` 

- [8] S. J. Gates, Jr., W. D. Linch, III, J. Phillips, _When superspace is not enough_ . `hep-th/0211034` 

- [9] M. Faux, S. J. Gates, Jr., _Adinkras: A graphical technology for supersymmetric representation theory_ , Phys. Rev. D (3) 71 (2005) 065002. `hep-th/0408004` 

- [10] C. F. Doran, M. G. Faux, S. J. Gates, Jr., T. H¨ubsch, K. M. Iga, G. D. Landweber, _Adinkras and the dynamics of superspace prepotentials_ . `hep-th/0605269` 

- [11] C. F. Doran, M. G. Faux, S. J. Gates, Jr., T. H¨ubsch, K. M. Iga, G. D. Landweber, _Off-shell supersymmetry and filtered Clifford supermodules_ . `math-ph/0603012` 

- [12] C. F. Doran, M. G. Faux, S. J. Gates, Jr., T. H¨ubsch, K. M. Iga, G. D. Landweber, _Topology Types of Adinkras and the Corresponding Representations of N -Extended Supersymmetry_ . `forthcoming` 

- [13] P. Gaborit, _Mass formulas for self-dual codes over Z_ 4 _and Fq_ + _uFq rings_ , IEEE Trans. Inform. Theory 42 (4) (1996) 1222–1228. 

- [14] F. J. MacWilliams, N. J. A. Sloane, _The Theory of Error-Correcting Codes_ , North-Holland, Amsterdam, 1977. 

- [15] W. C. Huffman, V. Pless, _Fundamentals of Error-Correcting Codes_ , Cambridge Univ. Press, 2003. 

- [16] J. Polchinski, _String theory_ , Cambridge Monographs on Mathematical Physics, Cambridge University Press, Cambridge, 1998. 

- [17] E. Petrank, R. M. Roth, _Is code equivalence easy to decide?_ , IEEE Trans. Inform. Theory IT-43 (5) (1997) 1602–1604. 

18 

