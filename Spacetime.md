# **Spacetime Emergence in the Memory of a Learning Agent** 

Philip A. LeMaitre<sup>1,</sup><sup>_∗_</sup> and T. Rick Perche<sup>2,</sup><sup>_†_</sup> 

> 1 _University of Innsbruck, Institute for Theoretical Physics,_ 

_Technikerstrasse 21a, A-6020 Innsbruck, Austria_ 

> 2 _Nordita, KTH Royal Institute of Technology and Stockholm University, Hannes Alfv´ens v¨ag 12, 23, SE-106 91 Stockholm, Sweden_ 

(Dated: November 3, 2026) 

We show that the causal structure of spacetime can emerge within the memory of a learning agent performing a quantum information task. We train a model-based reinforcement-learning agent to maximize the quantum mutual information between localized quantum probes interacting with a quantum field in Minkowski spacetime, without directly providing it with information regarding the spacetime metric or causal structure. In learning to accomplish this task, the reinforcementlearning agent constructs an internal predictive model whose planner develops the characteristic null structure of spacetime, allowing us to reconstruct the causal structure of the Minkowski metric with high accuracy. Within this task, spacetime geometry is obtained from an agent’s successful predictions and actions, providing a first step toward showing that spacetime concepts emerge from operational quantum experience. 

## **I. INTRODUCTION** 

General relativity is our most successful description of spacetime and has passed a remarkably broad range of experimental tests to date [1], yet the geometry described by the theory — commonly represented by a Lorentzian metric tensor, which is an object encoding spacetime distances, angles, and causal relationships [2, 3] — is never accessed directly in experiment but is instead inferred from the records left by physical systems interacting with matter and fields [3, 4]. Whether through families of causal trajectories or the responses of localized detectors, every observation provides only finite operational information from which the underlying geometry must be reconstructed [3, 5–11]. This operational viewpoint shifts the emphasis from geometry itself to the physical records encoding that geometry, motivating broader questions that lie at the heart of spacetime reconstruction: what kind of records are sufficient for an observer to recover the structure of the underlying spacetime and to what extent do they preserve the geometric information of the spacetime that generated them? 

Multiple approaches have been developed to try and answer these questions, with quantum-information-based schemes being of particular interest with regards to what will be considered in the current work (introduced further down). For instance, Ref. [12] reconstructs spatial geometry from the entanglement structure of a Hilbert space factorization by using mutual information to define effective distances before fitting an emergent geometry. Ref. [13] advocates for replacing spacetime distance by correlation strength, treating abstract correla- 

> _∗_ Philip.Lemaitre@uibk.ac.at 

> _†_ rick.perche@su.se 

tors as the primary structure from which spacetime and fields may arise as approximate descriptions. Additionally, Ref. [14] analyzes how relative distance can be associated with mutual information in entanglement-based emergent-spacetime scenarios while showing that simple entangled systems already contain ambiguities in such reconstructions. 

Relativistic quantum information (RQI) arguably provides the most natural framework in which to address this question. In particular, Unruh–DeWitt (UDW) detectors [15, 16] furnish a simple model of localized quantum systems interacting with quantum fields [17, 18] while remaining sufficiently tractable that the resulting detector states can be analyzed using the tools of quantum information theory [19–21]. It is through these interactions that geometric and causal relationships as well as field correlations become encoded into finitedimensional quantum states whose operational properties can be studied directly. UDW systems have consequently become one of the principal tools [22] for investigating how spacetime structure is reflected in quantum information, leading to a variety of protocols for reconstructing geometric quantities from detector data [9, 10, 23]. 

The perspective adopted here is somewhat different to the above mentioned works in that we ask whether a learning agent interacting only with operational quantum data sourced from quantum systems embedded in a spacetime (and with no _a priori_ knowledge of spacetime), can itself acquire an internal representation that reflects the geometry of the spacetime generating those observations. The question is therefore whether successful interaction with a relativistic quantum environment naturally gives rise to representations from which that geometry can subsequently be extracted. Viewed in this way, a learning agent serves as a concrete operational observer whose internal memory is shaped by experience. More concretely, our setting considers model-based 

2 

reinforcement-learning (RL) agents acting on an environment defined by the outcomes of a quantum information protocol performed in spacetime. RL converts the structure of that environment into a memory of actions that we can attempt to query to ascertain whether it contains a recoverable metric structure. 

Our application of machine learning in pursuit of answering this question is a somewhat recent development with only a relatively small number of works employing the same strategy, and fewer still using RL. For example, the authors of Ref. [24] train a model on entanglement features so that the learned tensor-network geometry reproduces the entanglement structure of a quantum many-body state; the authors of Refs. [25, 26] use deep learning in AdS/CFT-inspired settings to infer emergent bulk metrics from field-theoretic or lattice data, and more recently used interpretable neural architectures to reconstruct gravitational metrics from linear-response data [27]; recent holographic reconstruction work uses entanglement-entropy data as input to a machine-learning inverse problem for the bulk metric [28]; and in the RQI sphere, Ref. [29] uses deep learning to distinguish field states, detect field thermalization, and sense spacetime boundaries. Work on quantumenhanced agents and causal machine learning in quantum settings comes closer still by treating agents as active participants whose actions and records mediate what can be learned about a quantum environment [30]. Our approach combines this active participant idea with RL in an RQI setting in a way that answers the original questions, but also distinguishes itself from these other works by drawing attention to the agentic aspect of learning new concepts from acting. In this respect, the problem is also related to work on intuitive physics and physical concept learning, where predictive models acquire internal representations of physical regularities from experience rather than having access to an explicit symbolic theory [31]. 

To investigate these questions, we construct a detectorgenerated environment in which one Gaussian-smeared UDW detector remains fixed while a second is translated across a two-dimensional grid of spacetime smearing centres x = ( _x, t_ ). Their interaction with a real massless scalar quantum field in (3 + 1)-dimensional Minkowski spacetime, holding two spatial dimensions fixed, generates a transformed quantum mutual-information objective that provides the sole reward to a model-based RL agent with no initial conception of spacetime. The underlying spacetime structure is implicitly encoded in this reward and so the RL agent must learn a predictive representation of the environment — and thus the spacetime structure — through interaction with it. We then ask whether the memory supporting its successful behaviour retains enough of the structure underlying the operational quantum information for the spacetime geometry to be reconstructed from it. For this we apply a mask to the learned planner representation that mini- 

mally identifies lightcone-like branches, to which we fit a quadratic form whose coefficients yield the metric tensor components _gtt ≃−_ 0 _._ 99988 and _gtx ≃_ 7 _._ 79 _×_ 10<sup>_−_8</sup> (after fixing the conformal freedom by setting _gxx_ = 1) with null slopes _dx/dt ≃±_ 0 _._ 99994, in close agreement with the corresponding Minkowski values. Since null structure determines the Lorentzian metric only up to a conformal factor [3, 7, 8], this demonstrates that an internal representation learned solely for prediction and action can preserve sufficient operational information for the local conformal geometry of the spacetime to then be recovered. 

The remainder of the paper is organized as follows. Section II establishes the basics of the UDW model and the framework of Algebraic Quantum Field Theory (AQFT), then derives the relevant quantities for the detectorgenerated reward landscape. Section III briefly introduces the basics of RL and details the architecture of the learning agent. The details of the learning task and RL agent training procedure are then given in Section IV, and subsequently Section V presents the reconstruction of the spacetime metric from the learned representation in the RL agent’s memory. Finally, Section VI discusses the implications, limitations, and possible extensions of the framework. The code used to obtain the results can be found in an accompanying GitHub repository [32]. 

## **II. UNRUH-DEWITT MODEL** 

The UDW model bridges quantum information with relativity in a concrete way such that a learning task based on quantum information may be phrased in a spacetime setting. From the choice of a spacetime region to couple the detector to and a field state, one can determine the final finite-dimensional detector state whose correlations are then used to construct the reward landscape. The RL agent has access only to this resulting reward, while the spacetime geometry and field-theoretic quantities from which it is generated remain directly inaccessible. Each point in the environment therefore corresponds to a possible spacetime smearing centre for detector 2, with the value assigned to that point determined by the correlations induced through its interaction with the field. 

UDW detectors were introduced as probes of quantum fields and observer-dependent particle content [15, 16, 33]. Their appeal in relativistic quantum information comes from the fact that a finite-dimensional quantum system can be coupled locally to a quantum field while keeping the operational output on the level of detector states. This has made the model remarkably useful for studying the transition probabilities, field noise, signalling, covariance, and the dependence of detector response on switching and localization [19–21, 34, 35]; as well as providing a means for operationalizing spacetime properties into quantum information and computation 

3 

resources for use in entanglement/contextuality harvesting [36–38] and relativistic quantum computing [39–43]. Work also shows how detector models capture fundamental features of the light-matter interaction [44] and how they extend to linearized-gravity settings [45]. 

For the purpose of this manuscript, we consider two qubit UDW detectors interacting with a real massless scalar quantum field _ϕ_<sup>ˆ</sup> (x) in 3+1-dimensional Minkowski spacetime, whose dynamics are prescribed by the KleinGordon equation 



<!-- Start of picture text -->
∇ µ ∇µϕ ˆ (x) = 0  , (1)<br><!-- End of picture text -->

and can be decomposed as 



<!-- Start of picture text -->
d 3 k<br>ϕ ˆ(x) = � � 2(2 π 3 ) | k | � a ˆ † k ei ( | k |t− k · x ) + ˆ a k e−i ( | k |t− k · x )� ,<br>(2)<br><!-- End of picture text -->

where _a_ ˆ **_k_** _,_ ˆ _a_<sup>_†_</sup> **_k_**<sup>arethefieldladderoperatorssatisfyingthe</sup> commutation relation [ˆ _a_ **_k_** _,_ ˆ _a_<sup>_†_</sup> **_k_**<sup>_′_] =</sup><sup>_δ_3(</sup><sup>**_k_**</sup><sup>_−_</sup><sup>**_k_**</sup><sup>_′_).</sup> 

The detectors are modeled as qubits with Hilbert spaces _H_ 1<sup>_∼_</sup> = _H_ 2<sup>_∼_</sup> = C<sup>2</sup> , each moving along comoving inertial timelike worldlines z<sup>_µ_</sup> _d_<sup>(</sup><sup>_t_)=(</sup><sup>_t,_</sup><sup>**_x_**</sup><sup>_d_)</sup><sup>_, d∈{_1</sup><sup>_,_2</sup><sup>_}_,where</sup><sup>_t_</sup> is an affine inertial time parameter that also represents the detectors’ proper time. Along each worldline, each qubit has internal dynamics governed by a free Hamiltonian _H_<sup>ˆ</sup> _d_ =<sup><u>Ω</u></sup> 2<sup>_<u>d</u>_(1</sup><sup>_−σ_ˆ</sup> _z_<sup>(</sup><sup>_d_)),whereΩ</sup> _d_<sup>denotestheenergy</sup> gap between the ground and excited states _|_ 0 _d⟩_ and _|_ 1 _d⟩_ , respectively, so that _σ_ ˆ _z_<sup>(</sup><sup>_d_)</sup> = _|_ 0 _d⟩⟨_ 0 _d| −|_ 1 _d⟩⟨_ 1 _d|_ . Additionally, each qubit interacts with a massless scalar quantum field _ϕ_<sup>ˆ</sup> (x) locally around their trajectories. In the local description of field theory (see e.g. Ref. [11]), the scalar field _ϕ_<sup>ˆ</sup> (x) satisfies the commutation relation 



<!-- Start of picture text -->
ϕ ˆ(x) ,  ˆ ϕ (x ′ ) =  iE (x ,  x ′ )1 (3)<br>� �<br><!-- End of picture text -->

where _E_ (x _,_ x<sup>_′_</sup> ) = _GR_ (x _,_ x<sup>_′_</sup> ) _− GA_ (x _,_ x<sup>_′_</sup> ) is called the causal propagator, with _GR_ (x _,_ x<sup>_′_</sup> ) and _GA_ (x _,_ x<sup>_′_</sup> ) being the retarded and advanced propagators of the field, respectively. The causal propagator is related to the Wightman function of the field _W_ (x _,_ x<sup>_′_</sup> ) = _⟨ϕ_<sup>ˆ</sup> (x) _ϕ_<sup>ˆ</sup> (x<sup>_′_</sup> ) _⟩ρ_ ˆ _ϕ_ , through the decomposition 



<!-- Start of picture text -->
W (x ,  x ′ ) = 2 1 �� ϕ ˆ(x) ,  ˆ ϕ (x ′ )�� ρ ˆ ϕ + 1 2 �� ϕ ˆ(x) ,  ˆ ϕ (x ′ )�� ρ ˆ ϕ<br>= 1 (4)<br>2 H (x ,  x ′ ) + 2 i E (x ,  x ′ )<br><!-- End of picture text -->

where _H_ (x _,_ x<sup>_′_</sup> ) = _⟨{ϕ_<sup>ˆ</sup> (x) _ϕ_<sup>ˆ</sup> (x<sup>_′_</sup> ) _}⟩ρ_ ˆ _ϕ_ is called the Hadamard function. Since the field commutator is proportional to the identity operator of the field, it is clear that the causal propagator is independent of the field’s state _ρ_ ˆ _ϕ_ . The causal propagator encodes information that propagates between different events through the field. The Hadamard function on the other hand, contains all of the 

state-dependence (including the quantum degrees of freedom) of the field since different field states will not necessarily commute with the anti-commutator of the field. 

The qubit-field interaction is prescribed by the interaction Hamiltonian density, in the interaction picture, as 



<!-- Start of picture text -->
h ˆ d (x) =  λd Λ d (x)ˆ µd ( t )  ⊗ ϕ ˆ(x) , (5)<br><!-- End of picture text -->

where the _λ_ is a coupling constant, _µ_ ˆ _d_ ( _t_ ) = _e_<sup>_i_Ω</sup><sup>_t_</sup> _|_ 1 _d⟩⟨_ 0 _d|_ + _e_<sup>_−i_Ω</sup><sup>_t_</sup> _|_ 0 _d⟩⟨_ 1 _d|_ is the time-evolved operator _σ_ ˆ _x_<sup>(</sup><sup>_d_)</sup> acting on qubit _d_ , and Λ _d_ (x) are spacetime smearing functions, which define the shape of the interaction in spacetime. The functions Λ _d_ (x) are each strongly supported around the detectors’ trajectories z _d_ ( _t_ ). The smearing functions Λ _d_ (x) also define smeared versions of the field 



<!-- Start of picture text -->
ϕ ˆ(Λ d ) = d 4 x Λ d (x) ϕ ˆ (x) . (6)<br>�<br><!-- End of picture text -->

The UDW system starts in the initial state _ρ_ ˆ( _t_ 0) = _ρ_ ˆ12( _t_ 0) _⊗ ρ_ ˆ _ϕ_ =<sup>�2</sup> _d_<sup>_|_0</sup><sup>_⟩d⟨_0</sup><sup>_| ⊗ρ_ˆ</sup><sup>_ϕ_,where</sup><sup>_ρ_ˆ</sup><sup>_ϕ_ischosento</sup> be the vacuum state of the field _|_ 0 _⟩ϕ⟨_ 0 _|_ and _|_ 0 _⟩d_ are the ground states of _H_<sup>ˆ</sup> _d_ . Time evolution of this state to a final time _t_ is given by 



<!-- Start of picture text -->
ρ ˆ( t ) = U ˆ ( t, t 0)ˆ ρ ( t 0)  U ˆ † ( t, t 0)  , (7)<br><!-- End of picture text -->

with the time-evolution operators defined by 



<!-- Start of picture text -->
U ˆ ( t, t 0) =  Tt  exp d 4 x h ˆ (x)  , (8)<br>� t 0 t<br><!-- End of picture text -->

where _h_<sup>ˆ</sup> (x) = _h_<sup>ˆ</sup> 1(x) + _h_<sup>ˆ</sup> 2(x) is the Hamiltonian density of the full system and _Tt_ exp denotes the time-ordered exponential with respect to the time parameter _t_ [21]. 

The spacetime-smearing functions Λ _d_ (x) we consider in this work are given by 



<!-- Start of picture text -->
Λ d (x) = 1 − ( x − 2 σ x ¯ d 2 d ) 2 − ( t− 2 Tt ¯ dd 2 ) 2 , (9)<br>(2 πσd 2)3 / 2 e<br><!-- End of picture text -->

where _Td ∈_ R+ is the temporal width for system _d_ , _σd ∈_ R+ is the spatial width for system _d_ , _t_<sup>¯</sup> _d ∈_ R is the temporal centre for system _d_ , and **_x_** ¯ _d ∈_ R<sup>3</sup> is the spatial centre vector for system _d_ . 

Field-mediated detector correlations have been studied extensively in entanglement harvesting and relativistic quantum communication, where it has been shown that localized detectors can extract correlations from the vacuum and exchange quantum information through a relativistic quantum field [36, 37, 46–49]. This literature separates symmetric and causal field correlations and taskdependent information measures computed from detector states. The environment that the RL agent learns in is an RQI setup of two qubit detectors interacting with a real massless scalar quantum field, with the feedback the 

4 

RL agent receives in the form of a reward function that depends on the quantum mutual information: 



<!-- Start of picture text -->
I ( i  :  j ) =  S (ˆ ρi ) +  S (ˆ ρj )  − S (ˆ ρij ) , (10)<br><!-- End of picture text -->

where _S_ ( ˆ _ρi_ ) is the von Neumann entropy for the reduced state of system _i_ , _ρ_ ˆ _i_ : 



<!-- Start of picture text -->
S (ˆ ρi ) =  − Tr (ˆ ρi  log(ˆ ρi )) . (11)<br><!-- End of picture text -->

Notice that both _I_ ( _i_ : _j_ ) and _S_ (ˆ _ρi_ ) can be computed explicitly in terms of the spectrum of the operators _ρ_ ˆ _i_ , _ρ_ ˆ _j_ and _ρ_ ˆ _ij_ . 

In our protocol, we will consider the case where the detectors have trivial internal dynamics, with Ω= 0. This case is particularly convenient for studying protocols that involve non-infinitesimal coupling constants, as the model can be solved non-perturbatively in these cases [50]. Indeed, in Ref. [51], the final state of two gapless detectors was found in closed form in terms of smeared Hadamard and retarded Green’s functions of the scalar field _ϕ_<sup>ˆ</sup> (x) along the detectors’ spacetime smearing functions Λ _d_ (x). In particular, if the detector interaction regions are related by a spacetime translation (Λ1(x) = Λ2(x _−_ v)) and considering the detectors to be initialized in their ground state (ˆ _ρd_ ( _t_ 0) = _|_ 0 _d⟩⟨_ 0 _d|_ ), their final state at a time _t_ after the interactions _ρ_ ˆ12( _t_ ) = Tr _ϕ_ (ˆ _ρ_ ( _t_ )) in the _σ_ ˆ _x_ basis, is given by 



<!-- Start of picture text -->
1 ∗ e −H e 1 − 2i G 21 ee −−H 2( H e −− 2i HG 1212) ee −− 2( HH e +2i HG 1212) <br>ρ ˆ12( t ) = 1 4  ∗ ∗ 1 e −H e 2i G 21 <br>∗ ∗ ∗ 1<br> <br>(12)<br><!-- End of picture text -->

where we defined 



<!-- Start of picture text -->
H =  λ 2 H (Λ1 ,  Λ1) =  λ 2 H (Λ2 ,  Λ2) ,<br>H 12 =  λ 2 H (Λ1 ,  Λ2) =  λ 2 H (Λ2 ,  Λ1) , (13)<br>Gij =  λ 2 GR (Λ i,  Λ j ) ,<br><!-- End of picture text -->



<!-- Start of picture text -->
1 e −H cos(2 G 21)<br>ρ ˆ2( t ) = 1 . (16)<br>2 � e −H cos(2 G 21) 1 �<br><!-- End of picture text -->

In particular, the eigenvalues of _ρ_ ˆ12 are 



<!-- Start of picture text -->
λ 1 , 2 = 1 4 − 1 4 e− 2 H  cosh(2 H 12) (17)<br>∓ 1 4 e− 2 H � 4 e 2 H sin 2 ( E 12) + sinh 2 (2 H 12) ,<br>λ 3 , 4 = 1 4 + 1 4 e− 2 H  cosh(2 H 12) (18)<br>∓ 1 4 e− 2 H � 4 e 2 H cos 2 ( E 12) + sinh 2 (2 H 12)  ,<br><!-- End of picture text -->

with _Eij_ = _Gij − Gji_ and the reduced eigenvalues are 



<!-- Start of picture text -->
Spec(ˆ ρ 1( t )) = �1  ± e −H cos(2 G 12) , (19)<br>� 12 � �<br>Spec(ˆ ρ 2( t )) = �1  ± e −H cos(2 G 21) . (20)<br>� 21 � �<br><!-- End of picture text -->

We can see that the quantum mutual information only depends on the following parameters: the coupling constant _λ_ , the spatial smearing width _σ_ 1 = _σ_ 2 = _σ_ , the temporal smearing width _T_ 1 = _T_ 2 = _T_ , the spatial smearing centre **_x_** ¯2, and the temporal smearing centre _t_<sup>¯</sup> 2. In this work we will fix _λ, σ, T_ while allowing the relative spacetime position of the detectors (encoded in _t_<sup>¯</sup> 2 and **_x_** ¯2) to be varied. 

The core idea of our paper is to allow an RL agent to move the second detector relative to the first, attempting to maximize the quantum mutual information between the two detectors after their interaction with the field. More precisely, we will describe _t_<sup>¯</sup> 2 and **_x_** ¯2 as values in a spacetime grid, constituting the RL agents’ environment. The RL agent then explores the environment by changing the spacetime placement of the second detector, receiving a reward function based on how well it is able to improve the quantum mutual information through local changes in _t_<sup>¯</sup> 2 and **_x_** ¯2. This task updates the RL agent’s model of the environment and updates its memory at each step. We will discuss the task structure and the RL agent’s model in further detail in the following two sections. 

with 



<!-- Start of picture text -->
H (Λ i,  Λ j ) = d 4 xd 4 x ′ H (x ,  x ′ )Λ i (x)Λ j (x ′ ) , (14)<br>�<br><!-- End of picture text -->

## **III. REINFORCEMENT-LEARNING AND AGENT ARCHITECTURE** 

and similarly for _GR_ (Λ _i,_ Λ _j_ ). 

Notice that in Eq. (12), the retarded propagators _Gij_ yield non-diagonal phases, while the _H_ and _Hij_ terms are associated with decoherence. Specifically, the _H_ terms determine the local noise experienced by each detector, while the _Hij_ terms correspond to correlated decoherence terms between them. The corresponding reduced states are 



<!-- Start of picture text -->
1 e −H cos(2 G 12)<br>ρ ˆ1( t ) = 1 , (15)<br>2 � e −H cos(2 G 12) 1 �<br><!-- End of picture text -->

In this section we will introduce the reinforcementlearning (RL) framework and RL agent architecture needed to formulate the learning task and to analyze the RL agent’s learned representation in the next sections. We first introduce some basics of RL that are required for the present work before describing the model architecture used by the RL agent, which is shown schematically in Fig. 1. Readers already familiar with RL may proceed directly to the description of the model architecture below, and those already versed in machine learning more 

5 

generally are welcome to proceed directly to the next section without loss of understanding. 

As we are interested in an agentic perspective on learning spacetime structure, the problem is naturally formulated in terms of RL. The basic agent–environment interaction loop of RL starts with the agent observing a state and deciding to select an action, then receiving a reward as feedback, and finally updating a memory function via a learning update rule whose purpose is to maximize future rewards [52]. In the present setting the state is a spacetime smearing centre for detector 2, the action is a local displacement on the spacetime grid, and the reward is a function of the quantum mutual information, so the RL formulation keeps the operational character of the task explicit. 

The RL task is formalized as a Markov Decision Process (MDP), written as the 4-tuple ( _S, A, R, P_ ). Here _S_ , _A_ , _R_ are the state, action, and reward spaces, respectively; we will generally denote their elements as _s ∈S_ , _a ∈A_ , _r ∈ R_ . The full transition kernel _P_ specifies the probability of each possible next state and reward, given the current state and the chosen action: 



<!-- Start of picture text -->
P ( s ′ , r | s, a ) = P( St +1 =  s ′ , Rt +1 =  r | St =  s, At =  a )  ,<br>(21)<br><!-- End of picture text -->

with _St, At, Rt_ denoting random variables at time _t_ who can take values from the state, action, and reward spaces, respectively. From these quantities we can also define the state-transition kernel (where we keep the symbol _P_ , but omit its second argument) as 



<!-- Start of picture text -->
P ( s ′ | s, a ) = � P ( s ′ , r | s, a ) (22)<br>r∈R<br><!-- End of picture text -->

and the expected reward function from a reward being delivered when transitioning from state _s_ to _s_<sup>_′_</sup> , _s → s_<sup>_′_</sup> while taking the action _a_ , as 



<!-- Start of picture text -->
R ( s, a, s ′ ) = E[ Rt | St =  s, At =  a, St +1 =  s ′ ]<br>= � r P ( s′, r | s, a ) (23)<br>P ( s ′ | s, a ) ,<br>r∈R<br><!-- End of picture text -->

where E[ _·|·_ ] is the conditional expectation value. The behaviour of the RL agent (i.e. how it will act given some state) at some time _t_ can be described by the stochastic policy _π_ ( _a | s_ ) = P _π_ ( _At_ = _a | St_ = _s_ ), and the RL agent’s goal is typically to maximize their expected discounted return (called the value function) 



<!-- Start of picture text -->
vπ ( s ) = E π [ Gt | St =  s ] (24)<br><!-- End of picture text -->

where 



<!-- Start of picture text -->
∞<br>Gt = � γ k Rt + k +1 (25)<br>k =0<br><!-- End of picture text -->

is called the discounted return and _γ ∈_ [0 _,_ 1) is called a discount factor, which controls the strength of future 

rewards [52, 53]; _γ_ both makes the return finite under standard bounded-reward assumptions and determines how strongly later detector placements influence present actions. 

There are two broad ways in which an RL agent can use experience to improve its decisions: model-free valuebased methods and model-based methods. The modelfree value-based methods, such as Q-learning [54, 55], directly learn the expected long-term return associated with taking an action in a state, which works quite well for small- to moderate-sized problems. For large state spaces, these value functions can be more efficiently represented by artificial neural networks, which provide flexible parameterized function approximators capable of generalizing between states rather than storing a separate value for every state-action pair [56–59]. Modelbased methods on the other hand, have the RL agent instead learn an internal predictive model of the environment and use that model to evaluate possible actions before executing them [52]. 

We adopt the model-based approach to model the RL agent’s memory and decision-making faculties, which in our case, consists of an encoder, decoder, transition model, reward model, and a planning rule that combines their predictions into a decision (see Fig. 1 for how these components fit together). We will refer to the collection of these learned internal models as the _agent’s memory_ , since it is the orchestration of these learned models that retains the necessary behavioural information to act in the environment. This model-based approach is important for our purposes because the learned agent model provides explicit internal objects that can be interrogated after training, meaning that we can also examine whether the representations and predictions supporting its behaviour retain information about the spacetime structure that generated the reward landscape. 

To distinguish the physical state from its representations within the agent, let _st ∈S_ denote the physical environment state and _ot_ = _o_ ( _st_ ) _∈O_ the normalized observation supplied to the encoder neural network (this will be shown in the next section) at step _t_ . In the present problem, _st_ specifies the spacetime smearing centre of detector 2 and _ot_ is a normalized version of it. The decisionmaking process begins with the encoder, which maps this observation to an internal latent state 



<!-- Start of picture text -->
zt =  EθE ( ot )  ∈Z, Z ⊆ R dz , (26)<br><!-- End of picture text -->

where _θE_ denotes the trainable parameters of the encoder, _dz_ is the latent dimension, and the latent space _Z_ is internal to the agent, having elements that are internal vector representations of the observations whose individual components are not assigned any intrinsic physical or geometric meaning. It is the encoder that determines which information about the observation is retained in the internal representation and must preserve enough information to support later dynamics and reward prediction, as well as reconstruction by the decoder. 

6 



<!-- Start of picture text -->
Planner H = 1<br>Execute action a ϵ -greedy exploration during training<br>a ⋆ = arg max a∈A Jθ<br>Eight neighbouring actions; off-grid moves are clipped and penalized<br>Learned World Model EθE , FθF , RθR , DθD<br>301  ×  301 grid<br>x, t ∈ [ − 10 ,  10] o ∈ [0 ,  1] 2 z<br>Environment<br>UDW Detector Pair o ( s ) EθE z FθF (128 ,  128) + z � ′ RθR (64 ,  64)<br>Encoder Latent Dynamics Reward Model<br>( z, ea ) ( z, � z ′ , ea )<br>R 20<br>(64 ,  64) Replay z ′ =  EθE  ( o ′ )<br>Sample o, o ′<br>Lr<br>I �= ( I/I max) 1 / 4 DθD (64 ,  64) � o RθR ( z, z ′ , ea )  ≈ r<br>r =  R ( s, a, s ′ ) Decoder � o ′<br>Store Transition<br>L dyn : � z ′ ≈ sg( z ′ )<br>L dec : DθD ( z )  ≈ o<br>L enc , dyn : z ′ ≈ sg(� z ′ )<br>Step Replay L dec , dyn : DθD (� z ′ )  ≈ o ′<br>( o, a, r, o ′ ) L cyc : EθE  ( DθD ( z ))  ≈ z L dyn , cyc : � z ← ≈ z<br>AdamW min θ � j λj Lj updates EθE , FθF , RθR , DθD<br>g fit = � ggtxtt g 1 tx �( t,x ) Quadratic Metric Fit Neighbour Mask Score Field<br>gtt ∆ t 2 + 2 gtx ∆ t ∆ x  + ∆ x 2 ≈ 0 # {S≥ nbr0 .< 70 S}/ 8 J ( s, a ) = 1 5 �5 m =1 Jθm ( s, a )<br>Conformal Geometry Least Squares; gxx = 1 Radius 1; incomplete edge S ( s ) = � a J ( s, a ) p 2( a | s )<br>windows rejected<br>Planning Replay Learning Geometric Readout<br>�() = Js, arθ<br>Afterfreezeandevaluatethegridtraining:parameters<br><!-- End of picture text -->

FIG. 1. A schematic of the agent architecture and learning pipeline. Detector 1 is fixed at the origin and the ( _x, t_ ) grid represents the spacetime smearing centres of detector 2. The thumbnail is Fig. 2, showing the transformed quantum mutual information contained in the reward (Eq. (43)) received by the agent. All eight local actions remain available during planning and exploration, with proposed off-grid moves being clipped by the environment and given a boundary penalty. Here _eat_ is the one-hot representation of the action, and numbers beside network symbols specify hidden-layer widths, while dashed connections show step-replay learning with shared network parameters. The RL agent chooses these actions by initially using the encoder to map the normalized observation _ot_ to the latent state _zt_ = _EθE_ ( _ot_ ) _∈_ R<sup>20</sup> , then the residual dynamics predicts _z_ � _t_ +1 = _zt_ + _FθF_ ( _zt, eat_ ) which is then fed into the reward model that predicts _r_ � _t_ +1 = _RθR_ ( _zt,_ � _zt_ +1 _, eat_ ). Since the planning horizon is _H_ = 1, the planner score is simply _Jθ_ ( _st, at_ ) = _r_ � _t_ +1. Reward training uses _zt_ +1 = _EθE_ ( _ot_ +1), the encoded observed next state, whereas planning uses the model-predicted state _z_ � _t_ +1. The decoder acts separately on encoded and predicted latent states. Its two displayed outputs are the reconstructed observation _o_ � _t_ = _DθD_ ( _zt_ ) and predicted next observation _o_ � _t_ +1 = _DθD_ ( _z_ � _t_ +1); coordinate reconstruction is also applied to the encoded next observation _zt_ +1. The seven loss constraints Eqs. (47),(49), and (52)- (55) are shown alongside their corresponding predictions, with sg denoting stop-gradient and _z_ � _t_<sup>_←_</sup> the reverse-action prediction obtained from _z_ � _t_ +1. The _λj_ denote the corresponding loss weights. The purple branch first averages the planner action-score fields from the five trained agents into _J_ ( _s, a_ ) and then forms the scalar softmax-average field _S_ . A cell enters the candidate lightcone mask when its score exceeds that of at least 70% of the eight neighbouring cells in a radius-1 square. Cells without a complete neighbourhood are rejected. Least squares then fits the quadratic form to the extracted branch points, with displacements measured relative to the fixed detector and the conformal freedom fixed by _gxx_ = 1, yielding a representative of the conformal metric in ( _t, x_ ) coordinate order. 

The RL agent’s decision-making then proceeds through planning over this latent representation. A general finitehorizon model-based planner considers candidate action 

sequences _a_ 0: _H−_ 1 comprised of _H_ simulated future actions ( _H_ is called the planning horizon), by internally predicting the transitions and rewards generated by each 

7 

sequence, and subsequently executes the first action of the sequence with the largest predicted discounted return. Here and below, the index _t_ labels actual interactions with the environment, whereas _k_ = 0 _, . . . , H_ labels model-predicted steps within one of these planning rollouts (defined further down), and we use hats to denote quantities predicted by the learned model. Starting from the encoded current state _z_ �0 = _zt_ , the planner generates the model-predicted latent trajectory 



<!-- Start of picture text -->
z � k +1 = z � k  +  FθF  ( z � k, eak )  , (27)<br><!-- End of picture text -->

where _FθF_ is the learned latent dynamics model with trainable parameters _θF_ and the vector _eak_ is a one-hot encoding of action _ak_ (meaning that its component corresponding to _ak_ is one and all remaining components are zero). We choose the form of Eq. (27) because it makes _FθF_ learn action-dependent displacements in latent space rather than just predicting the next latent state. 

For the initial planning step _o_ �0 = _ot_ , while subsequent predicted observations are obtained from the decoder _DθD_ : _Z →O_ , which maps latent states back to observed normalized coordinates and has trainable parameters _θD_ . To distinguish reconstructions of actual observations from model-predicted future observations, we use tildes to denote the reconstruction of the current observation, 



<!-- Start of picture text -->
o ˜ t =  DθD ( zt ) (28)<br><!-- End of picture text -->

whereas a decoded model prediction during planning is denoted with a hat 



<!-- Start of picture text -->
o � k +1 =  DθD ( z � k +1) . (29)<br><!-- End of picture text -->

The role of the decoder encourages 



<!-- Start of picture text -->
DθD ( EθE ( ot ))  ≃ ot , (30)<br><!-- End of picture text -->

i.e. it encourages that decoded predicted next states should lie near the corresponding observed next coordinates. The decoder anchors the latent representation to the detector coordinates without imposing a particular geometry upon that representation, which is a key distinction because although the encoder receives detector coordinates as input, the latent variables themselves are not amenable to a geometric interpretation _a priori_ . 

The last learned component is the reward model _RθR_ , which during training predicts the next reward given the current latent state _zk_ and the encoded observed next latent state _zk_ +1 = _EθE_ ( _ok_ +1) under action _ak_ , as 



<!-- Start of picture text -->
rk ′ +1 =  Rθ R ( zk, zk +1 , ea k )  , (31)<br><!-- End of picture text -->

with _θR_ denoting its trainable parameters. The planner instead uses the model-predicted transition _z_ � _k → z_ � _k_ +1 under action _ak_ since the future state _zk_ +1 is unavailable to them, which is given by 



<!-- Start of picture text -->
r � k +1 =  RθR ( z � k,  � zk +1 , eak )  . (32)<br><!-- End of picture text -->

This procedure thus channels all of the previous machinery into building the representation _r_ � that is finally used to assign a candidate action sequence the score 



<!-- Start of picture text -->
H− 1<br>Jθ ( st, a 0: H− 1) = � γ k r � k +1 , θ = ( θE, θF , θD, θR ) ,<br>k =0<br><!-- End of picture text -->



<!-- Start of picture text -->
(33)<br><!-- End of picture text -->

and then promptly select the action<sup>1</sup> 



<!-- Start of picture text -->
a ⋆ t = arg max . (34)<br>� a 0: H− 1 Jθ ( st, a 0: H− 1) �0<br><!-- End of picture text -->

Importantly, a model-predicted rollout here refers to a sequence generated internally by the learned dynamics and reward models rather than one actually executed in the environment. In the present work we use the planning horizon _H_ = 1, meaning that the planner predicts the next latent state and immediate reward associated with each valid local action from the current encoded state _zt_ , then choosing the action with the largest predicted reward 



<!-- Start of picture text -->
a ⋆ t = arg max a∈A RθR ( zt, zt  +  FθF  ( zt, ea ) , ea )  . (35)<br><!-- End of picture text -->

Thus, although the observations supplied to the encoder are detector coordinates, action evaluation is mediated entirely by the learned latent representation and predictive models. 

To learn the consequences of a broad range of actions, the RL agent must sometimes explore alternatives to the planner’s recommendations. The agent therefore follows the planner’s recommendation with probability 1 _− ϵ_ and selects an action uniformly at random with probability _ϵ_ , where 0 _≤ ϵ ≤_ 1. For a specified constant _ϵ_ , this is implemented by drawing a number _u_ uniformly from [0 _,_ 1]: if _u ≥ ϵ_ , the agent follows the planner’s recommendation; otherwise, it samples an action uniformly from the available actions. This procedure is known as _ϵ_ -greedy exploration. An exploration schedule is also implemented, in which _ϵ_ varies with the cumulative number _n_ of environment steps according to _ϵ_ ( _n_ ) = 0 _._ 1 + 0 _._ 9 _e_<sup>_−n/ϵ_decay</sup> . This schedule starts at _ϵ_ = 1 and gradually approaches 0 _._ 1, so that early training is dominated by uniformly random actions that populate the replay memory with a broad range of local transitions (more on this below), while later training increasingly uses the planner’s output. 

Figure 1 demonstrates how the learning process unfolds through each of the above components. The training and associated loss functions will be described in the next section. 

> 1 The dependence of the score on the other trainable parameters besides _θR_ comes in implicitly through the latent vector representations _z_ � _k_ that _r_ � _k_ is a function of. 

8 

## **IV. LEARNING TASK** 

In this section we introduce and describe the details of the learning task and parameter choices of the RL agent architecture. The question we are interested in addressing in this work is whether a learning agent performing a quantum information task that is embedded in spacetime — with no _a priori_ notion of spacetime — can develop a representation of that spacetime within its memory after successfully completing the task. More concretely, given the predictive models and behaviour policy of a (modelbased) RL agent tasked with maximizing a monotonic function of the quantum mutual information between two UDW qubit systems, both embedded in a spacetime, can we extract the causal or metric structure of the spacetime from them? The simplicity of the UDW model, combined with how it connects quantum information and spacetime geometry, makes it an ideal choice for setting up the problem environment. Note that from now on, we will hold two of the spatial dimensions of the (3 + 1) dimensional spacetime fixed and consider a (1 + 1)-dimensional slice. 

In our setting, the MDP that represents the task, ( _S, A, R, P_ ), has a state space _S_ consisting of a 301 _×_ 301 grid whose cells index spacetime smearing centres 



<!-- Start of picture text -->
x = ( x, t ) , x, t ∈ [ − 10 ,  10] , (36)<br><!-- End of picture text -->

for detector 2, with detector 1 fixed at the origin. If _ix, it ∈{_ 0 _, . . . ,_ 300 _}_ , the physical coordinates are 



<!-- Start of picture text -->
x ( ix ) =  − 10 +  ix ∆ , (37)<br><!-- End of picture text -->



<!-- Start of picture text -->
t ( it ) =  − 10 +  it ∆ , (38)<br><!-- End of picture text -->



<!-- Start of picture text -->
20<br>∆= (39)<br>301  − 1 ,<br><!-- End of picture text -->

and the observed input to the model at interaction step _t_ is the normalized coordinate representation 



<!-- Start of picture text -->
ot =  o ( st ) = , t  + 10 ∈ [0 ,  1] 2 . (40)<br>� x  + 1020 20 �<br><!-- End of picture text -->

The goal state of the task corresponds to the centre of the physical grid (0 _,_ 0) _∈_ [ _−_ 10 _,_ 10]<sup>2</sup> where the detectors’ interaction regions coincide. Since quantum mutual information measures the total information content of the joint system excluding correlations between subsystems, it is maximized in our setting when the detectors’ interactions are as close as possible; the reason being that field-mediated correlations and communication can decay rapidly with detector separation. An episode terminates when the RL agent reaches this goal state, corresponding to the maximum transformed quantum mutual information _I_<sup>˜</sup> max, or when the maximum number of allowed steps is reached. An episode is considered successful if the RL agent reaches the goal state before this maximum. 

The action set _A_ consists of the eight nearest-neighbour grid moves 



<!-- Start of picture text -->
A  =  { ( δx, δt ) :  δx, δt ∈{− 1 ,  0 ,  1 }} \ { (0 ,  0) }, (41)<br><!-- End of picture text -->



<!-- Start of picture text -->
10.0<br>1.0<br>7.5<br>0.8<br>5.0<br>2.5<br>0.6<br>0.0<br>2.5 0.4<br>5.0<br>0.2<br>7.5<br>10.0<br>10.0 7.5 5.0 2.5 0.0 2.5 5.0 7.5 10.0<br>x<br>t<br>()I tx,<br><!-- End of picture text -->

FIG. 2. The transformed quantum mutual information landscape Eq. (42), navigated by the agent. The plot shows the broad central high-information region corresponding to small detector separation and the diagonal ridge structure associated with the light cone that the RL agent samples only through the reward. 

so that an action changes the integer cell by ( _ix_ + _δx, it_ + _δt_ ), corresponding to a physical displacement of (∆ _x,_ ∆ _t_ ) = ( _x_ ( _ix_ + _δx_ ) _− x_ ( _ix_ ) _, t_ ( _it_ + _δt_ ) _− t_ ( _it_ )). Notice that each state in _S_ corresponds to a run of the experiment where the separation between the detectors is ( _x, t_ ). The agent’s decision to move the relative interaction centres by (∆ _x,_ ∆ _t_ ) then corresponds to another run of the experiment associated with the new relative separations ( _x_ + ∆ _x, t_ + ∆ _t_ ). The environment also prevents proposed moves that would leave the grid and assigns a corresponding boundary penalty _bt_ = 0 _._ 2 **1** boundary( _st, at_ ). The spacetime grid transition itself is deterministic, and the stochasticity during training comes from the _ϵ_ -greedy exploration rule rather than from stochastic spacetime dynamics or from sampling the detector state. 

To increase the contrast and visibility of the quantum mutual information further away from the centre of the spacetime grid without breaking its monotonicity as an information measure, we use the normalized power transform of the quantum mutual information 



<!-- Start of picture text -->
I (x)<br>I ˜(x) = , p  = 1 (42)<br>� maxy  I (y) � p 4 .<br><!-- End of picture text -->

The detector parameters used for this landscape are<sup>2</sup> _T_ = 0 _._ 15, _σ_ = 0 _._ 15, and _λ_ = 1, with the initially uncorrelated 

> 2 In principle _T_ and _σ_ must have units of length and time. Throughout the manuscript we write them assuming an arbitrary timescale _T_ 0. For instance, we have _T_ = 0 _._ 15 _T_ 0 and _σ_ = 0 _._ 15 _cT_ 0 in this example, where _c_ is the speed of light. Our results are valid for any choice of _T_ 0 due to the conformal character of the massless field. 

9 

product detector state given in Sec. II. The bare quantum mutual information range is [3 _._ 1929 _×_ 10<sup>_−_8</sup> _,_ 6 _._ 5477 _×_ 10<sup>_−_2</sup> ] and the transformed range is approximately [0 _._ 02643 _,_ 1]. Figure 2 visualizes this function, highlighting the dependence of the quantum mutual information on the properties of spacetime through the central, diagonal lightcone ridges. 

The reward from the environment is comprised of four terms: 



<!-- Start of picture text -->
R ( st, at, st +1) = � I ˜( st +1)  − I ˜max� + 0 . 02  1 ∆˜ It≥ 0<br>− 0 . 05  1 ∆˜ It< 0  − bt, (43)<br><!-- End of picture text -->

where the realized reward is _rt_ +1 = _R_ ( _st, at, st_ +1), _bt_ is the boundary penalty defined previously, ∆ _I_<sup>˜</sup> _t_ = _I_<sup>˜</sup> ( _st_ +1) _− I_ ˜( _st_ ), _I_ ˜max = 1 in this case, and no additional terminal reward is assigned upon reaching the goal state. The first term merely rewards the RL agent for being in large magnitude states and subtracting off the maximum from it essentially creates a penalty field, while termination upon reaching the maximum prevents the RL agent from exploiting the reward by hovering near the goal state. The next two terms, 0 _._ 02 **1** ∆˜ _It≥_ 0 and _−_ 0 _._ 05 **1** ∆˜ _It<_ 0, measure the progress of the RL agent towards the goal state, with the former term giving a small positive reward for moves that do not decrease the quantum mutual information and the latter term giving a slightly larger penalty for moves that do. The reward inherits the dependence on spacetime structure from the quantum mutual information, and since the RL agent does not know what this function is or represents, from the agent’s perspective, this feedback is only implicitly associated with said structure. 

The purpose of using a model-based architecture in this work is to add an extra element of genuine discovery of the environment structure by the agent. The reward already masks the explicit structure, but the RL agent still receives spacetime coordinates, and so the job of the model is to first translate them into an internal latent state via the trainable encoder (only implicitly dependent on spacetime coordinates), whereas the job of the decoder is to make this representation somewhat faithful. After this point, the RL agent does all of its decisionmaking based on the internal latent states: training a reward model of the environment reward and a latent dynamics model of the environment transition probability to simulate the environment from their own internal viewpoint. In this sense, the model really can be argued to be discovering the spacetime structure autonomously from scratch. 

During training, the RL agent learns to navigate the environment by updating its models from feedback via the minimization of a composite _loss function_ over uniformly sampled experience replay mini-batches. Experience replay works as a memory buffer that holds observed transitions ( _st, at, rt_ +1 _, st_ +1)—-including episodeboundary markers so that sampled windows do not cross 

resets—-from which randomly sampled subsets of onestep transitions or mini-batches are subsequently used for parameter updates [59, 60]. A sampled mini-batch contains transitions ( _ob,k, ab,k, rb,k_ +1 _, ob,k_ +1) consisting of the current normalized coordinates _ob,k_ , action _ab,k_ , realized reward _rb,k_ +1, and next normalized coordinates _ob,k_ +1, with batch index _b_ . We denote encoded latent states _zb,k_ and predicted next latent states _z_ � _b,k_ +1 by 



<!-- Start of picture text -->
zb,k =  EθE ( ob,k ) , (44)<br><!-- End of picture text -->



<!-- Start of picture text -->
zb,k +1 =  EθE ( ob,k +1) , (45)<br><!-- End of picture text -->



<!-- Start of picture text -->
z � b,k +1 =  zb,k  +  FθF � zb,k, eab,k � , (46)<br><!-- End of picture text -->

and use _⟨·⟩_ for the uniform average over the sampled replay mini-batch. The norm we will use for the loss functions below is the mean-square norm _∥v∥_<sup>2</sup> = _d_<sup>_−_1 �</sup><sup>_d_</sup> _i_ =1<sup>_v_</sup> _i_<sup>2</sup> for vectors _v ∈_ R<sup>_d_</sup> . The composite loss function is a linear combination of a series of individual loss functions that play different roles. Let us now go through each term of the composite loss function. 

The first loss term is the reward-prediction loss, and it trains the local reward model _rb,k_<sup>_′_</sup> +1<sup>ontheimmediate</sup> realized reward _rb,k_ +1: 



<!-- Start of picture text -->
Lr = �� rb,k ′ +1 − rb,k +1 �2 � , (47)<br><!-- End of picture text -->

where 



<!-- Start of picture text -->
rb,k ′ +1 =  Rθ R � zb,k, zb,k +1 , eab,k � (48)<br><!-- End of picture text -->

is computed from _zb,k_ , _zb,k_ +1, and _ab,k_ . The next loss term is the latent dynamics loss, and it trains the latent transition model to land near the encoded next observation: 



<!-- Start of picture text -->
L dyn = , (49)<br>� ∥z � b,k +1  − sg( zb,k +1) ∥ 2�<br><!-- End of picture text -->

where sg( _·_ ) denotes the stop-gradient operation, which blocks the flow of gradients during optimization so that the encoded target is detached in the main dynamics term and the transition model does not chase a moving encoder. The next two loss terms act as consistency constraints, keeping this separation from becoming a loophole. If _a_<sup>_−_</sup> _b,k_<sup>1denotesthereversegridaction,thenthe</sup> corresponding latent dynamics update is 



<!-- Start of picture text -->
z � b,k ← = z � b,k +1 +  Fθ F � z � b,k +1 , ea−b,k 1 � , (50)<br><!-- End of picture text -->

and the loss terms are given by 



<!-- Start of picture text -->
L dyn , cyc = ���� zb,k← − zb,k ��2 � , (51)<br><!-- End of picture text -->



<!-- Start of picture text -->
L enc , dyn = . (52)<br>� ∥ sg( z � b,k +1)  − zb,k +1 ∥ 2�<br><!-- End of picture text -->

The first term enforces an imagined forward step followed by the reverse action to return to the original latent state, while the second term applies the same transition mismatch with the predicted latent state detached, so that 

10 



<!-- Start of picture text -->
0<br>1000<br>2000<br>3000<br>4000<br>0 500 1000 1500 2000 2500 3000 3500 4000<br>Episode Number<br>4000<br>3000<br>2000<br>1000<br>0<br>0 500 1000 1500 2000 2500 3000 3500 4000<br>Episode Number<br>Reward<br>Step Number<br><!-- End of picture text -->

FIG. 3. Learning curves for the model. On top is the episode return and below that is the episode length over 4000 episodes, both showing rapid convergence to the optimal policy and stability thereafter. Each plot is an average over 5 agents with the shaded regions representing the standard deviation around the average curve with respect to the 5 agents. 

the encoder is also pressured to remain compatible with the latent dynamics model. The last batch of loss terms are associated with the decoder, and their job is to anchor the latent state to the observed coordinates: 



<!-- Start of picture text -->
L dec = , (53)<br>� ∥DθD ( zb,k )  − ob,k∥ 2�<br>L dec , dyn = , (54)<br>� ∥DθD ( z � b,k +1)  − ob,k +1 ∥ 2�<br>L cyc = . (55)<br>� ∥EθE ( DθD ( zb,k ))  − zb,k∥ 2�<br><!-- End of picture text -->

The first term reconstructs the normalized coordinate features from encoded latent states, the second term tries to constrain predicted next latent states to decode near the observed next coordinate, and the third term prevents the decoder from being accurate only after leaving the encoder’s latent representation. Putting all these loss terms together, the composite loss function is therefore 



<!-- Start of picture text -->
L total =  Lr  + 2 . 5  L dyn<br>+ 0 . 2  L dec + 0 . 2  L dec , dyn + 0 . 05  L cyc<br>+ 0 . 5  L dyn , cyc + 0 . 8  L enc , dyn . (56)<br><!-- End of picture text -->

As is standard practice when working with deep neural networks, the weights attached to the loss function terms are tuned so the learning scheme can be successful. The largest weight falls on the dynamics term because the planner needs a usable one-step latent model before its score surface can carry meaningful action information. The reward loss ties the latent transition to the environment reward, which is crucial for properly navigating the environment and completing the task, so it has a weight of 1. The latent transition loss terms also have relatively large weights because of the previously stated importance of the transition model. Finally, the decoder loss terms keep the latent representation tied to the observed detector grid, which is useful but not as important as the other terms, so they have small weights. 

The training hyperparameters we used are as follows. The run uses _N_ ep = 4000 episodes with at most _T_ max = 4000 environment steps per episode, which fixes the maximum number of detector placements the RL agent can sample before an episode terminates. Since the planner uses horizon _H_ = 1, its score contains only the 

11 

predicted immediate reward, so _γ_ = 0 _._ 97 does not affect action selection and the reported episode return is likewise the undiscounted sum<sup>�</sup> _t_<sup>_rt_+1oftheshapedre-</sup> wards. As we mentioned earlier, exploration is _ϵ_ -greedy with _ϵ_ start = _ϵ_ (0) = 1 _._ 0, _ϵ_ final _∼_ 0 _._ 1 (with a maximum number of steps _n_ max = _N_ ep _T_ max), and a stepbased decay constant _ϵ_ decay = 8 _._ 0 _×_ 10<sup>4</sup> . Episode starts are sampled uniformly during the first 35% of training, from a 70% uniform and 30% edge-biased mixture during the next 35%, and from a 40% uniform and 60% edgebiased mixture during the final phase. In each phase, the stated probabilities first select the corresponding region and the starting state is then sampled uniformly from that region, with edge starts drawn from a band of 25 cells near the grid boundary. This start schedule forces the planner to learn from longer moves across the finite grid rather than only from starts near the central high-information region, which assists in grid coverage and reinforcing far away states. The latent dimension is set to _dz_ = 20 so the internal latent representation can be rich enough. The stochastic gradientdescent optimization is implemented by the AdamW algorithm from PyTorch with a batch size for experience replay of _B_ = 256, a learning rate for the AdamW step size of _η_ = 10<sup>_−_4</sup> , a weight decay of _λ_ wd = 10<sup>_−_5</sup> , and a gradient-norm cutoff of _∥∇∥_ max = 7 to prevent occasional high-error replay batches from destabilizing the learned model. The stated weight decay is applied to multidimensional weights, while biases and one-dimensional parameters have zero weight decay, otherwise all other AdamW settings retain their PyTorch defaults. The step-replay memory has capacity _C_ replay = 5 _×_ 10<sup>4</sup> , and replay updates begin once it contains _N_ replay<sup>min=4000usabletran-</sup> sition windows. Each eligible environment step performs one gradient update, and after the first 50 episodes, the update interval is selected adaptively from (1 _,_ 4 _,_ 8 _,_ 16 _,_ 32) steps using the preceding 50 episodes. The adaptive routine requires a recent success rate of at least 0 _._ 9, a recent mean episode length no more than 1 _._ 25 times the lower quartile among successful episodes, a recent mean return no more than 0 _._ 10 robust return-scale below the historical upper quartile, and a recent mean prediction error no more than 1 _._ 25 times its historical median. The interval is set by the number of satisfied criteria, with a failure returning the schedule to the initial one-step interval. Each of the predictive objects uses a multi-layered neural network with SiLU activation functions 



<!-- Start of picture text -->
x<br>SiLU( x ) = (57)<br>1 +  e −x<br><!-- End of picture text -->

and linear output layers. The encoder maps the twodimensional observation to the _dz_ = 20 dimensional latent state, while the decoder maps the latent state back to the two-dimensional observation. The encoder, decoder, and reward models all have hidden-layer widths of (64 _,_ 64), and the latent dynamics model uses (128 _,_ 128). From the definitions above, the dynamics model takes the latent state and one-hot action as input and outputs a _dz_ -dimensional latent displacement, while the reward 

model takes the current and encoded observed next latent states together with the one-hot action and outputs a single predicted reward. 

Training is performed for five different agent-parameter and environment random-generator seed initializations, and the final diagnostic fields used for plotting and metric recovery are averaged over these trained runs. The RL agent seed controls the network initialization, exploration, replay mini-batch sampling, and planner sampling, and edge/arm curriculum starts, while the environment seed controls selection of the starting state. After each training run, the network parameters are frozen and the model is evaluated over 1000 episodes with exploration disabled and starting states sampled uniformly from the full grid with a separate seed. The maximum number of allowed steps remains _T_ max = 4000, and an evaluation episode is successful when the RL agent reaches the goal state (0 _,_ 0) before this limit. Every trained RL agent reaches a success rate of 1 _._ 0 and a mean final objective _I_<sup>˜</sup> = 1 _._ 0. The average of the five evaluation summaries gives a mean episode length of approximately 103 _._ 85 and a mean undiscounted shaped return of approximately _−_ 76 _._ 85. The training loop can be visualized in Fig. 1 and the learning curves in Fig. 3. 

## **V. GEOMETRIC FEATURES OF THE AGENT MEMORY** 

Figure 3 shows that the RL agent has essentially converged to the optimal policy for completing the task. If the predictive models supporting this converged policy have retained the spacetime dependence encoded indirectly in the reward landscape, this structure should therefore be detectable in its transition _FθF_ and reward _RθR_ model memories as well as its internal latent state. The planner uses these learned objects to predict the outcomes of candidate local actions and optimize the score Eq. (33), allowing us to explicitly inspect whether its decisions retain information about the causal structure underlying the detector environment. The question is then: do the relations within these objects retain enough information for the causal geometry underlying the detector environment to be reconstructed? We train five independent agents, indexed by _m_ = 1 _, . . . ,_ 5, and average the corresponding diagnostic fields over these agents unless otherwise stated. 

We will study the memory of the planner to try and answer the above question using two fields that provide complementary views of this learned memory. For each spacetime grid point x = ( _x, t_ ), let _s_ (x) denote its corresponding environment state. The first diagnostic is the best-action planner score 



<!-- Start of picture text -->
5<br>B (x) = 1 5 � B ( m ) (x) , (58)<br>m =1<br><!-- End of picture text -->

12 

which is the average over the best-action planner scores (Eq. (33)) for each RL agent _m_ : 



<!-- Start of picture text -->
B ( m ) (x) = max a∈A Jθ ( m )( s (x) , a ) , (59)<br><!-- End of picture text -->

where the active settings use the full eight-action set _A_ at every x, so this assigns to each detector placement the score of its most favourable action _a_<sup>_∗_</sup> _t_<sup>(Eq.(34)).The</sup> second diagnostic is the expected action obtained from a softmax distribution over planner scores: 



<!-- Start of picture text -->
exp[ βJθ ( m )( s (x) , a )]<br>ξ ¯ θ ( m )(x) = � ξa , (60)<br>a∈A � exp[ βJθ ( m )( s (x) , b )]<br>b∈A<br><!-- End of picture text -->

where _ξa_ = ( _δx, δt_ ) is the grid displacement associated with action _a_ and _β_ acts like an inverse temperature parameter that governs how spread out the distribution is. We average this field over the five agents and use it to visualize how the relative action scores determine an overall preferred direction of motion. For the geometric reconstruction, we first average the action scores themselves 



<!-- Start of picture text -->
5<br>J (x , a ) = 5 1 � Jθ ( m )( s (x) , a ) , (61)<br>m =1<br><!-- End of picture text -->

and then form the scalar softmax-average score 



<!-- Start of picture text -->
exp[ β ′ J (x , a )]<br>S (x) = � J (x , a ) , (62)<br>a∈A � exp[ β ′ J (x , b )]<br>b∈A<br><!-- End of picture text -->

with _β_<sup>_′_</sup> = 2 giving the best results for the reconstruction procedure. 

Figure 4 shows these fields after the training. The softmax expected-action field illustrates how the planner directs the RL agent towards higher-information regions along gradient-like flows according to the underlying spacetime structure present in Fig. 2, which is most visible amongst the trajectories moving along or into the diagonal arms of the lightcone. The best-score field also displays these features and closely resembles Fig. 2 in structure, preserving both its broad central support and distinctive diagonal ridges. The best-score field additionally highlights that planning does alter the original landscape, most noticeably through thicker diagonal arms and widening diagonal edges. A likely explanation for the first is that wider favourable regions can receive high scores whenever one of the available actions leads towards them, while the second may arise from propagation of a weaker signal that makes it harder for the RL agent to differentiate the optimal path. However, the two plots put together provide us with an approximate representation of the spacetime structure. 

We can now inspect the quality of the internal model acquired by the RL agent. There are a few useful measures we can use to assess this quality, which we plot 

in Fig. 5. The first two plots (a)—(b) show the two largest encoder principal components obtained from the encoded detector-grid observations, which indicate the two directions accounting for the greatest variation in the latent representation. Both have a clear boundary that they vary smoothly across over the detector grid, indicating that the latent representation retains spatial variation relevant to planning. The next plot (c) shows the mean one-step latent dynamics error between the predicted next latent state _z_ � _t_ +1 and encoded observed next state _zt_ +1, averaged over the available actions at each grid point, which we see remains essentially negligible across the explored region. The decoder reconstruction error in plot (d) is given by 



<!-- Start of picture text -->
ε dec(x) =  ∥DθD ( EθE ( o (x)))  − o (x) ∥ , (63)<br><!-- End of picture text -->

and shows that the latent states remain anchored to the observed detector-placement grid in the regions of interest, also demonstrating the poor edge representation and pointing to a root cause of bad transition model predictivity on edges. Plot (e) displays the planner action gap 



<!-- Start of picture text -->
∆ Jθ (x) =  Jθ (1)(x)  − J θ (2)(x) , (64)<br><!-- End of picture text -->

where _Jθ_<sup>(1)(x)</sup><sup>_≥J_</sup> _θ_<sup>(2)(x)arethetwolargestactionscores</sup> at that grid point. This indicates that the best action to take along the lightcone branches is distinct relative to the next best, corroborating the story from Fig. 4. The planner selected-action reward in the final plot (f) exhibits the same lightcone-like support learned from the detector environment. Together, the plots in Fig. 5 show that the RL agent has developed a predictively useful internal model whose latent representation, dynamics, and action preferences retain structured information about the detector environment. Further diagnostics are collected in Appendix A. 

Figures 4 and 5 clearly show the remnants of the spacetime structure exhibited in Fig. 2. We will now use the local structure of _S_ to recover the causal geometry of the underlying spacetime, which in this case is flat (1 + 1)-dimensional Minkowski spacetime with metric tensor components _gtt_ = _−_ 1, _gtx_ = _gxt_ = 0, _gxx_ = 1, and eigenvalues _v±_ = _±_ 1. To do this, we will define a procedure to extract the relevant lightcone data _{_ (∆ _ti,_ ∆ _xi_ ) _}i_ and then use it to determine the coefficients of the quadratic form 



<!-- Start of picture text -->
q (∆ t,  ∆ x ) =  gtt ∆ t 2 + 2 gtx ∆ t  ∆ x  +  gxx ∆ x 2 , (65)<br><!-- End of picture text -->

by solving for the null (lightlike) case _q_ (∆ _t,_ ∆ _x_ ) = 0. In (1 + 1) dimensions, two null directions determine the conformal class of a Lorentzian metric, and so writing _v_ = _dx/dt_ , the null condition becomes 



<!-- Start of picture text -->
gtt  + 2 gtxv  +  gxxv 2 = 0 . (66)<br><!-- End of picture text -->

For lightcone branch slopes _v_ + and _v−_ , their sum and product satisfy 



<!-- Start of picture text -->
v + +  v− =  − 2 gtx , (67)<br>gxx<br><!-- End of picture text -->

13 



<!-- Start of picture text -->
10.0 10.0<br>1.0 0.0<br>7.5 7.5<br>5.0 0.8 5.0 0.2<br>2.5 2.5<br>0.6 0.4<br>0.0 0.0<br>2.5 0.4 2.5 0.6<br>5.0 5.0<br>0.2 0.8<br>7.5 7.5<br>10.0 10.0<br>10.0 7.5 5.0 2.5 0.0 2.5 5.0 7.5 10.0 10.0 7.5 5.0 2.5 0.0 2.5 5.0 7.5 10.0<br>x x<br>t t<br>() tx, ()B tx,<br><!-- End of picture text -->

FIG. 4. Average planner memory output plots. Left: softmax expected-action field using _β_ = 0 _._ 7 and normalized arrows, with the choice of _β_ used only for visualization and not entering into training or planning. Right: averaged best planner score _B_ at each detector placement. The trained planner maps the detector-generated reward landscape to a local action flow and a score surface that retain the underlying spacetime features (especially visible are the diagonal lightcone arms) inherited from the field correlations appearing in the quantum mutual information Eq. (10). 



<!-- Start of picture text -->
a) b) c)<br>10.0 10.0 8 10.0<br>10<br>7.5 7.5 6 7.5 0.05<br>5.0 5 5.0 4 5.0 0.04<br>2.5 2.5 2 2.5<br>0.0 0 0.0 0 0.0 0.03<br>2.5 5 2.5 2 2.5 0.02<br>5.0 5.0 4 5.0<br>0.01<br>7.5 10 7.5 6 7.5<br>10.0 10.0 8 10.0<br>10 5 0 5 10 10 5 0 5 10 10 5 0 5 10<br>x x x<br>d) e) f)<br>10.0 10.0 10.0 0.0<br>0.0040<br>7.5 0.0035 7.5 0.05 7.5<br>5.0 5.0 5.0 0.2<br>0.0030 0.04<br>2.5 2.5 2.5<br>0.0025 0.4<br>0.0 0.0 0.03 0.0<br>0.0020<br>2.5 2.5 2.5 0.6<br>0.0015 0.02<br>5.0 5.0 5.0<br>0.0010<br>0.01 0.8<br>7.5 7.5 7.5<br>0.0005<br>10.0 10.0 10.0<br>10 5 0 5 10 10 5 0 5 10 10 5 0 5 10<br>x x x<br>t t t<br>t t t<br><!-- End of picture text -->

FIG. 5. Internal diagnostics for the trained planner. Panels (a) and (b) show the first two principal components of the latent encoder; panel (c) shows the mean one-step latent dynamics error; panel (d) shows the current-state decoder reconstruction error; panel (e) shows the planner action gap; and panel (f) shows the planner-step reward on the selected action. Together, these quantities describe the latent representation, its one-step predictive dynamics, its connection to the observed detectorplacement space, and the action preferences produced by the planner. 



<!-- Start of picture text -->
v + v− = gtt , (68)<br>gxx<br><!-- End of picture text -->

choose to be _gxx_ = 1, after which the lightcone branch geometry determines _gtt_ and _gtx_ . For the extracted lightcone branch points (∆ _ti,_ ∆ _xi_ ), these coefficients are ob- 

with conformal freedom in the choice of _gxx_ that we 

14 

tained with equal weighting from the least-squares problem 



<!-- Start of picture text -->
( g � tt,  � gtx ) = arg g min tt,gtx � � gtt ∆ t 2 i + 2 gtx ∆ ti ∆ xi + ∆ x 2 i �2  .<br>i<br>(69)<br><!-- End of picture text -->

We now need to find a good way of defining what points lie on the lightcone branches, as seen from the agent’s memory. Since the planner assigns value according to locally accessible outcomes, the central high-reward region extends into neighbouring cells from which favourable states can be reached, so an absolute score threshold then selects much of this broad basin. The diagonal lightcone branches are more clearly characterized by their local prominence, which motivates comparing each planner score with the scores in its immediate neighbourhood; we will denote this 8-cell neighbourhood (excluding x itself) by _N_ 1(x). We then construct the binary neighbourcomparison mask to be 



<!-- Start of picture text -->
M (x) =  1  8 � 1 S (x) >S ( y ) ≥ 0 . 7  (70)<br> 1 y ∈N 1(x)  ,<br><!-- End of picture text -->

which thus retains cells whose scalar softmax-average score exceeds at least 70% of the scores in their local neighbourhood, excluding cells with neighbourhoods outside the grid boundary. The idea is that this mask will strip away enough of the score-field features to leave just the central ridges of the lightcone branches, which can then be compared with the null directions of Eq. (65). 

Branch extraction is then performed row by row on this binary mask, where the effective mask threshold is _M_ (x) _>_ 0 _._ 5, so only cells with _M_ (x) = 1 are active, and the lightcone centre is fixed at ( _xc, tc_ ) = (0 _,_ 0). For each retained time row _tj_ , the active cells are divided into the left and right regions _x < xc_ and _x > xc_ , with rows sufficiently close to _tc_ excluded from the fit. Within each side, the active cells are divided into contiguous runs, so if a run contains _N_ cells with mask values _pk_ , it is assigned the score 



<!-- Start of picture text -->
S = pk √ N. (71)<br>�� k∈ run �<br><!-- End of picture text -->

Since the present mask is binary, this reduces to _S_ = _N_<sup>3</sup><sup>_/_2</sup> , so the widest contiguous active run on each side is retained. A representative branch coordinate is then obtained from the peak cell of the selected run, and at most one left and one right branch point are retained for each time row. The upper and lower lightcone arms are both included through the positive and negative time rows, and the resulting left and right branch points are combined using 



<!-- Start of picture text -->
∆ ti =  ti − tc, (72)<br><!-- End of picture text -->



<!-- Start of picture text -->
∆ xi =  xi − xc, (73)<br><!-- End of picture text -->

which are then compared with the null directions of Eq. (65) to compute the components of the metric tensor. 

The results are shown in Fig. 6. 

In the coordinate ordering ( _t, x_ ), the resulting coefficients obtained from the five-agent averaged field are assembled into the metric representative 



<!-- Start of picture text -->
− 0 . 999878 7 . 787  ×  10 − 8<br>g fit = 7 . 787  ×  10 − 8 1 , (74)<br>� �<br><!-- End of picture text -->

whose eigenvalues are approximately ( _−_ 0 _._ 999878 _,_ 1) with determinant _−_ 0 _._ 999878 and corresponding null slopes _v± ≃_ ( _−_ 0 _._ 999939 _,_ 0 _._ 999939), thus yielding a metric with Lorentzian signature. For comparison, flat (1 + 1)dimensional Minkowski spacetime has _gtt_ = _−_ 1, _gtx_ = 0, _gxx_ = 1, and _v±_ = _±_ 1. The reconstructed time component differs from its exact value by approximately 1 _._ 22 _×_ 10<sup>_−_4</sup> , the fitted off-diagonal contribution is negligible relative to the diagonal entries, and the null slopes differ from _±_ 1 by approximately 6 _._ 10 _×_ 10<sup>_−_53</sup> . Within the conformal convention _gxx_ = 1, the result therefore recovers a representative of the conformal class that closely approximates the Minkowski metric in these coordinates, demonstrating that the learned planner representation retains sufficient geometric information to approximately reconstruct the causal structure of the underlying spacetime. 

## **VI. DISCUSSION AND OUTLOOK** 

The results from Section V provide a clear picture where an RL agent given a quantum information task embedded in a spacetime learns to accomplish that task while adhering to the geometry of the underlying spacetime. Through construction of a rich internal model of the environment that contains enough geometric and causal information, the agent is able to quantitatively reconstruct the Lorentzian metric of spacetime. Not only is the spacetime information implicitly hidden in the RL agent’s environment feedback—-in addition to the fact that the RL agent is initialized with no information about what spacetime is—-but the architecture of the RL agent also scrambles that information into an internal latent representation, disconnected with the exterior spacetime grid. This connects the present construction to work on _intuitive physics_ , where agents can acquire internal representations supporting physical prediction without explicitly evaluating any equations of motion [31, 61, 62]. In 

> 3 These values characterize the fit to the averaged planner field and should not be confused with a statistical uncertainty on the metric reconstruction. Estimating such an uncertainty would require, for example, fitting the agents separately or resampling the extracted lightcone branches. 

15 



<!-- Start of picture text -->
10.0 10.0<br>1.0 100<br>7.5 7.5<br>75<br>0.8<br>5.0 5.0 50<br>2.5 2.5 25<br>0.6<br>0.0 0.0 0<br>0.4<br>2.5 2.5 25<br>5.0 5.0 50<br>0.2<br>75<br>7.5 7.5<br>0.0 100<br>10.0 10.0<br>10.0 7.5 5.0 2.5 0.0 2.5 5.0 7.5 10.0 10.0 7.5 5.0 2.5 0.0 2.5 5.0 7.5 10.0<br>x x<br>t t<br><!-- End of picture text -->

FIG. 6. Reconstruction of the conformal metric from the scalar softmax-average planner score _S_ . Left: local neighbourcomparison mask obtained by retaining cells whose _S_ value exceeds at least 70% of the values in a radius-1 neighbourhood. Right: quadratic form displaying Lorentzian signature fitted to the extracted lightcone branches with the conformal convention _gxx_ = 1. The resulting null directions closely reproduce those of conformally flat (1 + 1)-dimensional Minkowski spacetime. 

particular, predictive models have been shown to acquire identifiable physical concepts from experience despite the absence of them in the explicit output of the prediction task [31]. 

This suggests an operational perspective on _spacetime concept formation_ , where an RL agent does not need to possess an explicit symbolic representation of a Lorentzian manifold in order for spacetime structure to organize its behaviour. Instead, regularities in its interactions can become encoded as relations among internal states, predictions, and actions. In the present model the planner never explicitly evaluates _gµν_ ∆ _x_<sup>_µ_</sup> ∆ _x_<sup>_ν_</sup> = 0 when choosing an action, yet the memory supporting those choices becomes sensitive to operational regularities from which this null condition can subsequently be recovered. In this restricted sense, the learned representation provides a primitive model of a spacetime concept as an action-relevant organization of experience that implicitly captures causal relations, analogous to the metric tensor. This is consistent with the view that memory goes beyond functioning as just an inert storage device, but plays a more active role as a resource for generating future behaviour [63–65]. 

This point of view does highlight an important distinction however, which is that the RL agent does not carry the actual metric tensor object in its memory. As we saw earlier, it’s memory acquires a geometric flavour from learning, and the metric tensor is subsequently extracted using external tools supplied when studying it, such as lightcone masking and conformal gauge fixing. While using such geometrically informed post-processing procedures is unsatisfactory compared to the larger vision of explicitly emergent causal or metric structure in the RL agent’s memory, we view this work as merely a first step towards this setting. A stronger realization of this pro- 

gramme could of course make geometric inference itself part of the learned world model, for instance as a learned sub-network of the RL agent’s internal model. 

Minkowski spacetime also provides a deliberately simple test of the above ideas that gives us increased clarity by making every step of the reconstruction process inspectable, especially the memory of the RL agent. Of course its recovery — particularly in the (1 + 1)dimensional case — is not in and of itself surprising, since the causal structure is known analytically and is already reflected in the known field correlations from which the detector data are generated. One should realize however, that the architecture and problem setup are agnostic to the underlying geometry of the data, so in the general setting they can still be employed to learn the structure even when it is not known in advance, meaning that the same strategy can be applied when detector generated quantum information is available but the spacetime from which it originates is not. More robust tests of the reconstruction under coordinate changes and different detector smearings should be undertaken as well before making this step. This would substantially strengthen the evidence that the learned relations represent spacetime structure as opposed to contingent properties of the chosen coordinates or probes. 

The question of how far we can take this interpretation will require several extensions. First, quantum mutual information is not a pure measure of signalling as it contains both causally mediated and state-dependent correlations, including correlations at spacelike separation. Future agents should thus receive several complementary operational quantities that can tease these differences apart, such as signalling estimators or spin correlations, and more generally observables that are separately sensitive to commutator and anticommutator contributions. 

16 

These may then allow for causal propagation and scale information to be distinguished and could provide the additional operational information required to reconstruct more than just the conformal structure. The setting should likewise be extended to (3 + 1)-dimensional and curved spacetimes, where the local causal structure varies across the environment and cannot be identified with two globally straight lightcone branches like in Minkowski. 

Finally, one can consider more challenging or practical quantum information tasks as the learning objective, since maximizing a scalar function of mutual information provides a nice transparent proof of principle, but a more compelling test would place the RL agent in a task for which learning spacetime structure is actually necessary for completing the task. Quantum communication or adaptive entanglement distribution through detector networks could be natural and interesting possibilities, which may also require the RL agent to utilize longerhorizon planning that would test how it progresses from implicitly exploiting causal regularities to constructing increasingly general representations of the spacetime in which it acts. The quantum information task studied here shows how the causal structure of Minkowski spacetime can emerge in the memory of an agent, opening the doors to the more ambitious question of whether agents can autonomously discover an explicit spacetime representation from operational experience alone. 

## **ACKNOWLEDGMENTS** 

The authors would like to thank Hans J. Briegel for initial discussions leading to the conception of the project, as 

- [1] C. M. Will, The confrontation between general relativity and experiment, Living Reviews in Relativity **17** , 4 (2014). 

- [2] R. M. Wald, _General Relativity_ (University of Chicago Press, Chicago, 1984). 

- [3] J. Ehlers, F. A. E. Pirani, and A. Schild, Republication of: The geometry of free fall and light propagation, General Relativity and Gravitation **44** , 1587 (2012), originally published in 1972. 

- [4] S. A. Basri, Operational foundation of einstein’s general theory of relativity, Reviews of Modern Physics **37** , 288 (1965). 

- [5] J. L. Synge, _Relativity: The General Theory_ (NorthHolland, Amsterdam, 1960). 

- [6] V. Perlick, On the radar method in general-relativistic spacetimes, in _Lasers, Clocks and Drag-Free Control: Exploration of Relativistic Gravity in Space_ , edited by H. Dittus, C. L¨ammerzahl, and S. G. Turyshev (Springer, Berlin, Heidelberg, 2008) pp. 131–152. 

- [7] S. W. Hawking, A. R. King, and P. J. McCarthy, A new topology for curved space-time which incorporates the causal, differential, and conformal structures, Journal of 

well as for ongoing discussions and feedback on drafts. This research was funded in whole or in part by the European Union (ERC Advanced Grant, QuantAI, No. 101055129) and the Austrian Science Fund (FWF) [SFB BeyondC F7102, 10.55776/F7102]. The views and opinions expressed in this article are however those of the author(s) only and do not necessarily reflect those of the European Union or the European Research Council — neither the European Union nor the granting authority can be held responsible for them. For open access purposes, the authors have applied a CC BY public copyright license to any author-accepted manuscript version arising from this submission. T. R. Perche is hosted at the Physics Department of Stockholm University through a Wenner-Gren Fellowship and is thankful for partial financial support from the Olle Engkvist Foundation (no.2250062). 

The authors would also like to disclose the use of AI tools (OpenAI Codex with GPT-5.5) for the creation of Fig. 1 as well as code generation for obtaining plots, optimizing and debugging code, and automation of standard and publicly available code blocks. All ideas, results, and scientific conclusions originate with the authors. We have verified everything thoroughly and take full responsibility for everything contained in the manuscript. 

Mathematical Physics **17** , 174 (1976). 

- [8] D. B. Malament, The class of continuous timelike curves determines the topology of spacetime, Journal of Mathematical Physics **18** , 1399 (1977). 

- [9] M. Saravani, S. Aslanbeigi, and A. Kempf, Spacetime curvature in terms of scalar field propagators, Physical Review D **93** , 045026 (2016). 

- [10] T. R. Perche and E. Mart´ın-Mart´ınez, Geometry of spacetime from quantum measurements, Phys. Rev. D **105** , 066011 (2022). 

- [11] R. Haag, _Local Quantum Physics: Fields, Particles, Algebras_ , 1st ed. (Springer Publishing Company, Incorporated, 2012). 

- [12] C. Cao, S. M. Carroll, and S. Michalakis, Space from hilbert space: Recovering geometry from bulk entanglement, Physical Review D **95** , 024031 (2017). 

- [13] A. Kempf, Replacing the notion of spacetime distance by the notion of correlation, Frontiers in Physics **9** , 655857 (2021). 

- [14] G. Franzmann, S. M. D. Jovancic, and M. Lawson, Relative distance of entangled systems in emergent spacetime scenarios, Physical Review D **107** , 066008 (2023). 

17 

- [15] W. G. Unruh, Notes on black-hole evaporation, Phys. Rev. D **14** , 870 (1976). 

- [16] B. S. DeWitt, Quantum gravity: the new synthesis, in _General Relativity: An Einstein Centenary Survey_ , edited by S. W. Hawking and W. Israel (Cambridge University Press, Cambridge, 1979) pp. 680–745. 

- [17] C. J. Fewster and R. Verch, Quantum fields and local measurements, Communications in Mathematical Physics **378** , 851 (2020). 

- [18] D. Grimmer, B. d. S. L. Torres, and E. Mart´ın-Mart´ınez, Measurements in QFT: Weakly coupled local particle detectors and entanglement harvesting, Physical Review D **104** , 085014 (2021). 

- [19] J. Louko and A. Satz, Transition rate of the unruh–DeWitt detector in curved spacetime, Class. Quantum Gravity **25** , 055012 (2008). 

- [20] E. Mart´ın-Mart´ınez, Causality issues of particle detector models in qft and quantum optics, Physical Review D **92** , 104019 (2015). 

- [21] E. Mart´ın-Mart´ınez, T. R. Perche, and B. d. S. L. Torres, Broken covariance of particle detector models in relativistic quantum information, Physical Review D **103** , 025007 (2021). 

- [22] L. C. B. Crispino, A. Higuchi, and G. E. A. Matsas, The unruh effect and its applications, Reviews of Modern Physics **80** , 787 (2008). 

- [23] E. Mart´ın-Mart´ınez, A. R. H. Smith, and D. R. Terno, Spacetime structure and vacuum entanglement, Phys. Rev. D **93** , 044001 (2016). 

- [24] Y.-Z. You, Z. Yang, and X.-L. Qi, Machine learning spatial geometry from entanglement features, Physical Review B **97** , 045153 (2018). 

- [25] K. Hashimoto, S. Sugishita, A. Tanaka, and A. Tomiya, Deep learning and the ads/cft correspondence, Physical Review D **98** , 046019 (2018). 

- [26] K. Hashimoto, S. Sugishita, A. Tanaka, and A. Tomiya, Deep learning and holographic qcd, Physical Review D **98** , 106014 (2018). 

- [27] K. Hashimoto, K. Matsuo, M. Murata, G. Ogiwara, and D. Takeda, Machine-learning emergent spacetime from linear response in future tabletop quantum gravity experiments, Machine Learning: Science and Technology **6** , 015030 (2025). 

- [28] B. Ahn, H.-S. Jeong, K.-Y. Kim, and K. Yun, Holographic reconstruction of black hole spacetime: machine learning and entanglement entropy, arXiv preprint arXiv:2406.07395 (2024), arXiv:2406.07395 [hep-th]. 

- [29] D. Grimmer, I. Melgarejo-Lermas, J. Polo-G´omez, and E. Mart´ın-Mart´ınez, Decoding quantum field theory with machine learning, Journal of High Energy Physics **2023** , 31 (2023). 

- [30] S. Shrapnel, G. Milburn, and M. Kewming, Quantumenhanced agents: causal machine learning in a quantum world, in _Emerging Topics in Artificial Intelligence 2020_ , Vol. 11469 (SPIE, 2020) p. 114690Y. 

- [31] L. S. Piloto, A. Weinstein, P. Battaglia, and M. Botvinick, Intuitive physics learning in a deeplearning model inspired by developmental psychology, Nature Human Behaviour **6** , 1257 (2022). 

- [32] P. A. LeMaitre, `https://github.com/AntiPhoton47/ Learning-Spacetime-from-Quantum-Info` . 

- [33] S. Takagi, Vacuum Noise and Stress Induced by Uniform Acceleration: Hawking-Unruh Effect in Rindler Manifold of Arbitrary Dimension, Prog. Theor. Phys. Supp. **88** , 1 

(1986). 

- [34] S. Schlicht, Considerations on the unruh effect: Causality and regularization (2003). 

- [35] J. de Ram´on, M. Papageorgiou, and E. Mart´ın-Mart´ınez, Causality and signalling in non-compact detector-field interactions, Physical Review D **108** , 045015 (2023). 

- [36] A. Pozas-Kerstjens and E. Mart´ın-Mart´ınez, Harvesting correlations from the quantum vacuum, Phys. Rev. D **92** , 064042 (2015). 

- [37] A. Pozas-Kerstjens and E. Mart´ın-Mart´ınez, Entanglement harvesting from the electromagnetic vacuum with hydrogenlike atoms, Phys. Rev. D **94** , 064074 (2016). 

- [38] P. A. LeMaitre, Harvesting contextuality from the vacuum, Physical Review D **113** , 045001 (2026). 

- [39] E. Martin-Martinez, D. Aasen, and A. Kempf, Processing quantum information with relativistic motion of atoms, Phys. Rev. Lett. **110** , 160501 (2013). 

- [40] D. E. Bruschi, A. Dragan, A. R. Lee, I. Fuentes, and J. Louko, Relativistic motion generates quantum gates and entanglement resonances, Phys. Rev. Lett. **111** , 090504 (2013). 

- [41] E. Mart´ın-Mart´ınez and C. Sutherland, Quantum gates via relativistic remote control, Phys. Lett. B **739** , 74–82 (2014). 

- [42] E. Aspling and M. Lawler, Universal quantum computing with field-mediated unruh–dewitt qubits (2024), arXiv:2402.10173. 

- [43] P. A. LeMaitre, T. R. Perche, M. Krumm, and H. J. Briegel, Universal quantum computer from relativistic motion, Phys. Rev. Lett. **134** , 190601 (2025). 

- [44] R. Lopp and E. Mart´ın-Mart´ınez, Quantum delocalization, gauge, and quantum optics: Light-matter interaction in relativistic quantum information, Physical Review A **103** , 013703 (2021). 

- [45] T. R. Perche, B. Ragula, and E. Mart´ın-Mart´ınez, Harvesting entanglement from the gravitational vacuum, Physical Review D **108** , 085025 (2023), arXiv:2210.14921 [gr-qc, physics:hep-th, physics:quant-ph]. 

- [46] A. Valentini, Non-local correlations in quantum electrodynamics, Phys. Lett. A **153** , 321 (1991). 

- [47] B. Reznik, Entanglement from the vacuum, Found. Phys. **33** , 167 (2003). 

- [48] R. H. Jonsson, K. Ried, E. Martin-Martinez, and A. Kempf, Transmitting qubits through relativistic fields, Journal of Physics A: Mathematical and Theoretical **51** , 485301 (2018). 

- [49] P. Simidzija, A. Ahmadzadegan, A. Kempf, and E. Mart´ın-Mart´ınez, Transmission of quantum information through quantum fields, Physical Review D **101** , 036014 (2020). 

- [50] A. G. S. Landulfo, Nonperturbative approach to relativistic quantum communication channels, Phys. Rev. D **93** , 104019 (2016). 

- [51] T. R. Perche, Closed-form expressions for smeared bidistributions of a massless scalar field: Nonperturbative and asymptotic results in relativistic quantum information, Phys. Rev. D **110** , 025013 (2024). 

- [52] R. S. Sutton and A. G. Barto, _Reinforcement Learning: An Introduction_ , 2nd ed. (MIT Press, 2018). 

- [53] R. Bellman, _Dynamic Programming_ (Princeton University Press, 1957). 

- [54] C. J. C. H. Watkins, _Learning from Delayed Rewards_ , Ph.D. thesis, King’s College, Cambridge (1989). 

- [55] C. J. C. H. Watkins and P. Dayan, Q-learning, Machine 

18 

Learning **8** , 279–292 (1992). 

- [56] G. Cybenko, Approximation by superpositions of a sigmoidal function, Mathematics of Control, Signals and Systems **2** , 303–314 (1989). 

- [57] K. Hornik, M. Stinchcombe, and H. White, Multilayer feedforward networks are universal approximators, Neural Networks **2** , 359–366 (1989). 

- [58] V. Mnih, K. Kavukcuoglu, D. Silver, A. Graves, I. Antonoglou, D. Wierstra, and M. Riedmiller, Playing atari with deep reinforcement learning, arXiv preprint arXiv:1312.5602 (2013). 

- [59] V. Mnih, K. Kavukcuoglu, D. Silver, A. A. Rusu, J. Veness, M. G. Bellemare, A. Graves, M. Riedmiller, A. K. Fidjeland, G. Ostrovski, S. Petersen, C. Beattie, A. Sadik, I. Antonoglou, H. King, D. Kumaran, D. Wierstra, S. Legg, and D. Hassabis, Human-level control through deep reinforcement learning, Nature **518** , 529–533 (2015). 

- [60] L.-J. Lin, Self-improving reactive agents based on re- 

   - inforcement learning, planning and teaching, Machine Learning **8** , 293–321 (1992). 

- [61] P. W. Battaglia, J. B. Hamrick, and J. B. Tenenbaum, Simulation as an engine of physical scene understanding, Proceedings of the National Academy of Sciences **110** , 18327 (2013). 

- [62] B. M. Lake, T. D. Ullman, J. B. Tenenbaum, and S. J. Gershman, Building machines that learn and think like people, Behavioral and Brain Sciences **40** , e253 (2017). 

- [63] H. J. Briegel and G. De las Cuevas, Projective simulation for artificial intelligence, Scientific Reports **2** , 400 (2012), arXiv:1104.3787. 

- [64] P. A. LeMaitre, M. Krumm, and H. J. Briegel, Multi-excitation projective simulation with a manybody physics inspired inductive bias, arXiv:2402.10192 10.48550/arXiv.2402.10192 (2024). 

- [65] H. J. Briegel and T. M¨uller, _Projective Simulation in Action: Quantum-Mechanical Perspectives on the Problem of Agency_ (Springer Nature, 2025). 

## **APPENDICES** 

## **Appendix A: Supplementary Internal Diagnostics** 

Figure 5 in Section V displayed some of the important diagnostics for assessing the quality of the RL agent’s internal model, and here we will provide more complementary diagnostics to those plots. These remaining plots shown in Fig. 7 provide a more detailed look at the properties of the model components, and their role is to solidify that the score generated by the planner, which is used for the metric extraction, is produced by properly functioning internal predictive models along with the encoder/decoder. 

Plot (a) displays the argmax action map and records how the planner partitions the grid into local action regions, clearly displaying the lightcone structure on the diagonals but also drawing attention to different local action domains. Plots (b) and (c) give the decoded coordinates which unambiguously show that the _x_ and _t_ coordinate organization is preserved by the encoder and decoder. Plot (d) gives the latent norm, which remains finite and spatially structured over the grid, and indicates that the latent state components are better shaped as we move closer to the goal state. Plots (e) and (f) display the action-conditioned dynamics error and the mean predicted latent step norm, both of which have the lightcone structure somewhat visible in them, with the first indicating that action-conditioned dynamics becomes slightly less reliable the further away from the goal that we move, and the second showing that the imagined latent displacement across the grid remains fairly controlled. Plots (g)—(i) show that the next-state reconstruction errors remain small away from the extreme boundary region. Finally, plots (j)—(l) compare three reward model projections: the mean over actions, the maximum over actions, and the reward assigned to the plannerselected action. Their common lightcone-shaped support is consistent with the reward range reported in Sec. V and with the planner-step reward shown in Fig. 5. Thus, all plots are consistent with and support the narrative that the RL agent learned a useful representation of the spacetime to recover the Lorentzian quadratic form in Eq. (74). 

19 



<!-- Start of picture text -->
a) b) c)<br>10.0 10.0 10.0 10.0<br>7<br>7.5 7.5 7.5 7.5 7.5<br>6<br>5.0 5.0 5.0 5.0 5.0<br>5<br>2.5 2.5 2.5 2.5 2.5<br>4<br>0.0 0.0 0.0 0.0 0.0<br>3<br>2.5 2.5 2.5 2.5 2.5<br>2<br>5.0 5.0 5.0 5.0 5.0<br>1<br>7.5 7.5 7.5 7.5 7.5<br>0<br>10.0 10.0 10.0<br>10 5 0 5 10 10 5 0 5 10 10 5 0 5 10<br>x x x<br>d) e) f)<br>10.0 20 10.0 10.0<br>7.5 18 7.5 0.0030 7.5 0.115<br>5.0 16 5.0 0.0025 5.0<br>0.110<br>2.5 14 2.5 2.5<br>0.0020<br>12<br>0.0 0.0 0.0 0.105<br>10 0.0015<br>2.5 2.5 2.5<br>8 0.100<br>5.0 5.0 0.0010 5.0<br>6<br>7.5 4 7.5 0.0005 7.5 0.095<br>10.0 10.0 10.0<br>10 5 0 5 10 10 5 0 5 10 10 5 0 5 10<br>x x x<br>g) h) i)<br>10.0 0.0040 10.0 10.0<br>7.5 0.0035 7.5 0.0035 7.5 0.0035<br>5.0 0.0030 5.0 0.0030 5.0 0.0030<br>2.5 0.0025 2.5 0.0025 2.5 0.0025<br>0.0 0.0020 0.0 0.0020 0.0 0.0020<br>2.5 0.0015 2.5 0.0015 2.5 0.0015<br>5.0 5.0 5.0<br>0.0010 0.0010 0.0010<br>7.5 7.5 7.5<br>0.0005 0.0005 0.0005<br>10.0 10.0 10.0<br>10 5 0 5 10 10 5 0 5 10 10 5 0 5 10<br>x x x<br>j) k) l)<br>10.0 10.0 0.0 10.0 0.0<br>7.5 7.5 7.5<br>0.2<br>5.0 5.0 0.2 5.0 0.2<br>2.5 0.4 2.5 2.5<br>0.4 0.4<br>0.0 0.0 0.0<br>2.5 0.6 2.5 0.6 2.5 0.6<br>5.0 5.0 5.0<br>0.8<br>0.8 0.8<br>7.5 7.5 7.5<br>10.0 10.0 10.0<br>10 5 0 5 10 10 5 0 5 10 10 5 0 5 10<br>x x x<br>t t t<br>t t t<br>t t t<br>t t t<br><!-- End of picture text -->

FIG. 7. Supplementary internal diagnostics for the trained planner. Plot (a) shows the argmax action splitting into each action direction; plots (b) and (c) show the decoded coordinates; plot (d) shows the latent norm; plot (e) shows the dynamics error; plot (f) shows the mean predicted latent step norm; plots (g)—(i) show next-state reconstruction errors; and plots (j)—(l) show reward model projections. 

