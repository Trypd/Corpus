**Academia** Neuroscience and Brain Research 

10.20935/AcadNeurosci8395 

Review Article 

# **Stochastic oscillations in neural models with static and dynamic Hopf bifurcation parameters** 

Priscilla E. Greenwood<sup>1</sup> , Lawrence M. Ward<sup>2,3,</sup> * 

> 1 Department of Mathematics, University of British Columbia, Vancouver, Canada 

> 2 Department of Psychology, University of British Columbia, Vancouver, Canada 

> 3 Djavad Mowafaghian Centre for Brain Health, University of British Columbia, Vancouver, Canada 

- Correspondence: lward@psych.ubc.ca 

**Received:** 13 March 2026 | **Accepted:** 18 June 2026 | **Published:** 7 July 2026 | **Corrected:** 22 September 2026 

## **Abstract** 

Here, we review how and when stochastic oscillations arise in stochastic dynamical model neural systems with supercritical Hopf bifurcations, and point to relevant mathematical results. We focus on four models of neural activity, all of which display supercritical Hopf bifurcations. To address neural plasticity we study two-time, slow– fast versions of these models in which the bifurcation parameter is slowly changing. We display with simulations the effect of noise on the dynamics of both base system (fixed bifurcation parameter) and slow–fast system (changing bifurcation parameter) models. Adding noise to a slow–fast model eliminates the bifurcation delay and induces what we term ‘noisy-delay-cycles’ during what would be the delay period in a deterministic solution. We measure both quasi-cycles, when the slow parameter is below the Hopf point, and noisy-delay-cycles during the delay period above the Hopf point. We also compute the power spectral density for each of the models, showing that all are versions of Lorentzians with peaks at the inflection points, representing the model-generated oscillations. We conclude that, given the similarities of the local dynamics of these models near the Hopf point under moderate noise, there is little reason to favour one model over another when studying the behaviour of large groups of neurons, i.e., when used as neural mass models, particularly as part of whole-brain network models. 

**Keywords** : stochastic oscillations; Hopf bifurcation; bifurcation delay; quasi-cycles; slow–fast models; neural mass models; whole-brain models 

## **1. Introduction** 

Most animal brains, including those of insects, fish, reptiles, birds, rodents, monkeys, humans and other apes, display (noisy) periodic oscillations [1–6]. There has been some controversy and a lack of understanding about the role(s) such oscillations play, and especially about whether they are causally involved in information transmission in the brain [7–12]. Nonetheless, there continues to be a plethora of theoretical and experimental work investigating their origin and possible functions, e.g., [13–17]. Oscillations, together with fixed points, play an important role in model neural systems, e.g., [18–21]. Many neural and related systems expressing oscillations are well modelled by processes having a Poincaré–Andronov–Hopf bifurcation (henceforth Hopf bifurcation). 

_Academia Neuroscience and Brain Research_ 

1 

10.20935/AcadNeurosci8395 

2026, Vol 2 

A Hopf bifurcation occurs at a critical value of a bifurcation parameter of a two-dimensional dynamical system, one side on which stable fixed point solutions exist for one set of parameter values, whereas on the other side, for other parameter values, stable periodic solutions, called limit cycles, exist. Hopf bifurcations are relatively well understood in the deterministic regime [22]. More recently their role in the dynamics of particular stochastic systems has been studied, e.g., [23–26], and more general treatments have appeared, e.g., [27–29]. 

Neural mass models produce oscillations through dynamic interactions between excitatory and inhibitory neurons. In this paper we study four differently derived models of brain oscillations that display a (deterministic) Hopf bifurcation, including a useful novel model, and then characterize the effects of neural noise on the dynamics of these model neural systems. We study the behaviours of these models of stochastic neural systems as parameter changes, and find that they are highly similar. Critically, the noisy transition between states as the parameter changes is the result of how each model behaves in a neighbourhood of the Hopf point. This study is especially relevant to neural models that have synaptic efficacies as parameters, as these can change over a number of time scales by several different mechanisms [30–35]. 

We take a sample path approach to characterizing the behaviour of such neural models, as in [27], although we do not use their Center Manifold approach. This means that we simulate and discuss the dynamics/stochastic dynamics of the processes themselves, rather than following the more abstract Wentzel–Kramers–Brillouin (WKB) approximation approach to exploring these dynamics (cf. [36–38]). Although the stochastic dynamics are our main focus, an understanding of the underlying deterministic behaviour is essential. The corresponding stochastic analysis is currently unavailable (see the final chapter of [27]), although an analytic approach employing phase-amplitude decoupling via the stochastic averaging method (SAM) does address some of these ideas for specific models [26]. 

Our aim in this paper is to illustrate a number of characteristics of path-wise solutions of several important, bounded, neural models with Hopf bifurcations, and in particular of their stochastic (stochastically bounded) versions. These characteristics are relevant to the role of noise in the brain, and should be of interest to neuroscientists who wish to model brain activity at a neural mass level. In Section 2 we review the characteristics of deterministic dynamical systems that display supercritical Hopf bifurcations, including the role of a ‘bifurcation parameter’ that determines whether the system is on one side or the other of a Hopf bifurcation point. In Section 3 we describe several neural models that display Hopf bifurcations, similar to each other in their structure and basic deterministic dynamics, although with some interesting modelling-related differences as well. In addition, we develop a simple, representative, new model of neural activity that may become a prominent member of this group of dynamical systems. Finally, in this section, we provide simulations of these models that illustrate their similar deterministic dynamics. In Section 4 we exploit the idea of ‘slow–fast,’ or ‘two-time,’ systems in order to describe the effects of a slowly changing bifurcation parameter on the dynamics of our example systems. Such systems are said to experience a ‘delayed bifurcation’ relative to the location of the Hopf bifurcation in the set of systems with fixed, distinct, parameter values in established bifurcation theory. Simulations of our slow–fast models confirm that they display the delay phenomenon, and help us to develop a path-based understanding of this phenomenon. 

The first four sections of this paper are preparation for Sections 5–10 where we describe, and cite relevant mathematics about, how the presence of noise affects the dynamics of the systems we study, especially how it reduces or eliminates delay and smooths the transition when a bifurcation parameter crosses the Hopf bifurcation point. We illustrate, in Section 8, some other aspects of the effects of noise in these models, including addressing the origins of what we term the ‘noisy-delay-cycles’ that occur during what would be delay periods in deterministic versions. In Section 9 we present results for effects of noise on systems with slowly decreasing 

_Academia Neuroscience and Brain Research_ 

2 

10.20935/AcadNeurosci8395 

2026, Vol 2 

bifurcation parameters, and in Section 10 we illustrate the similar power spectral densities of these models. In Section 11, we discuss the implications of our results for understanding local and whole brain dynamics, as well as directions for future work. 

## **2. Hopf bifurcation in 2D deterministic dynamical systems** 

The Stuart–Landau model from physics is a canonical, zero-centred, two-dimensional system of nonlinear ordinary differential equations (ODEs) that exhibits a Hopf bifurcation. This model is also considered to be a normal form for such systems (see, e.g., [26, 39, 40]). In a slightly different form (see later), it has been used as a model for neural activity in several contexts. It can be written as **Equation (1)** : 



<!-- Start of picture text -->
𝑑𝑋1 = (𝑎𝑋1 −𝑋2 −𝑋1(𝑋1 2 + 𝑋 2 2))𝑑𝑡<br>𝑑𝑋2 = (𝑋1 + 𝑎𝑋2 −𝑋2(𝑋1 2 + 𝑋 2 2))𝑑𝑡. (1)<br><!-- End of picture text -->

When 𝑎 is in a range near 0 such that the Jacobian matrix of **Equation (1)** has complex eigenvalues 𝜆± 𝑖𝜔, the system is said to have a _supercritical_ Hopf bifurcation. This occurs at (𝑋1, 𝑋2) = (0, 0), with 𝑎= 𝜆= 0, 𝜔= 1. If 𝑎= 𝜆< 0, the solutions of the state equations display a stable fixed point, and if 𝑎= 𝜆> 0, the fixed point is unstable and the system exhibits periodic oscillations, or limit cycles. Moreover, the equations are symmetric, and the limit cycles that appear when 𝑎> 0 are circles with radius <u>√𝑎.</u> **Equation (1)** is special in that its bifurcation parameter, 𝑎, is the same as the real part, 𝜆, of the eigenvalues, in the linear neighbourhood of the ‘Hopf point,’ 𝜆= 0, which separates regions of expansion and contraction. In the other systems we will consider in what follows, the bifurcation parameter will not be identical to the real part of the eigenvalues of the Jacobian matrix. Rather, a chosen parameter of the system, sometimes called a ‘metaparameter’, denoted by 𝑆, will be the bifurcation parameter. It will be responsible for rendering the real part, 𝜆, of the eigenvalues of the Jacobian matrix at the Hopf point as either negative or positive, and thus affecting the stability of the system. In some other models, including Hodgkin–Huxley and related neuron firing models, there exist in addition somewhat different Hopf bifurcations, called ‘subcritical,’ showing similar behaviour. 

In what follows we will refer to system **Equation (1)** , and also to the group of related models we describe, as the ‘base’ system, what Su [41] called the ‘frame system,’ and Berglund and Gentz [27] called the ‘frozen’ system. The value of 𝜆 for any base solution is fixed, and the dynamics will reflect only that one static value. It is important to emphasize this construction in order to avoid confusion between (1) the base system, which comprises a discrete _set_ of systems with values of the bifurcation parameter that are different but constant in time for each member of the set, and (2) the associated slow–fast systems to be introduced in Section 4. In the latter, the bifurcation parameter of the base system becomes a continuous variable, for example, as synaptic efficacy changes, and thus the dynamics are changing according to an additional function of time, from a particular initial behaviour of the system at the initial value of the moving bifurcation parameter. 

**Figure 1** illustrates the bifurcation dynamics of the base system for **Equation (1)** . The figure shows how the dynamics of the base system are different for values of 𝜆< 0 and 𝜆> 0. In particular, the figure shows how the solution 𝕏(𝑡) = (𝑋1(𝑡), 𝑋2(𝑡))<sup>′</sup> of the system _winds in_ , as 𝑡 increases with 𝜆< 0 constant, toward a stable fixed point from arbitrary initial values 𝕏(0), and _winds out_ toward a stable limit cycle from arbitrary initial values 𝕏(0) inside the limit cycle if 𝜆> 0. If the initial values 𝕏(0) were to be outside the limit cycle the system would wind _in_ toward the limit cycle. These interpretations of the dynamics will be important for orientation when we discuss, in Section 4, what is called a ‘slow–fast,’ or ‘two-time,’ system, in which a bifurcation parameter is slowly 

_Academia Neuroscience and Brain Research_ 

3 

10.20935/AcadNeurosci8395 

2026, Vol 2 

changed, with a different time parameter, 𝜏, so that the related 𝜆(𝜏) changes from negative to positive over 𝜏 time. 



<!-- Start of picture text -->
X1 X1 X1<br>𝛌<br>X2 X2<br>X2<br>𝛌 < 0 𝛌 > 0<br><!-- End of picture text -->

**Figure 1.** Two-dimensional Hopf supercritical bifurcation base system for **Equation (1)** as a function of 𝜆, the real part of the eigenvalues of the Jacobian. For fixed 𝜆< 0 the orange line indicates winding in from an initial position toward a stable fixed point at 𝑋1 = 𝑋2 = 0, where 𝑋1, 𝑋2 are the state variables. For fixed 𝜆> 0 the orange line indicates winding out from an unstable fixed point, or indeed any other initial values for 𝑋1, 𝑋2. If the model is bounded, as in **Equation (1)** , the winding out is toward a stable limit cycle represented by the green circle. The rightmost diagram shows how the dynamics differs for values of 𝜆< 0 through 𝜆> 0. 

## **3. Model descriptions** 

In this section we describe the base system of four models often used as neural mass models. These examples of neural mass models are stochastic differential equation (SDE) models. They are closely related to neural spiking models, as illustrated by the work of Wallace and colleagues [42] for the Wilson–Cowan model, and by several authors for the FitzHugh–Nagumo model (e.g., [36, 41, 43]). The Stuart–Landau model has been used in whole-brain models by Sanz Perl and colleagues [44]. These (deterministic) systems are all bounded, real, differentiable, and there is a limit cycle for each fixed 𝑆 in (𝑆> 𝑆𝐻) [45]. We describe the full base systems here, including an additive noise term representing noise exterior to the local model at hand, but we will develop only the deterministic dynamics in this section, leaving the stochastic dynamics for Section 5. 

### **3.1. Stuart–Landau model** 

As described earlier, the Stuart–Landau model has a stable fixed point for values of 𝑎< 0 and stable oscillations for values of bifurcation parameter 𝑎> 0 [26, 39, 46]. We display in **Equation (2)** a stochastic and neurally directed version of the model with additional parameters 𝜔, that controls the frequency of spiralling in or out, and 𝜎1 and 𝜎2, that are intensities of standard Wiener noise processes, 𝑑𝑊𝑖: 



<!-- Start of picture text -->
𝑑𝑋= ([𝑎−𝑋 2 −𝑌 2 ]𝑋−𝜔𝑌)𝑑𝑡+ 𝜎1𝑑𝑊1<br>𝑑𝑌= ([𝑎−𝑋 2 −𝑌 2 ]𝑌+ 𝜔𝑋)𝑑𝑡+ 𝜎2𝑑𝑊2, (2)<br><!-- End of picture text -->

where 𝑋 and 𝑌 are excitatory and inhibitory processes, respectively; 𝑎 is the bifurcation parameter, as before; 𝜔 and 𝜎𝑖 are constants; and 𝑑𝑊𝑖 are increments of standard Wiener noise processes. This model, with 𝜎1, 𝜎2 > 0, was used by Dagnino et al. [46] to simulate functional magnetic resonance imaging (fMRI), blood oxygen level 

_Academia Neuroscience and Brain Research_ 

4 

10.20935/AcadNeurosci8395 

2026, Vol 2 

dependent (BOLD) activity in the brain in their study of ways to stimulate consciousness in damaged brains. It has appeared in many other papers, notably those by Sanz Perl, Deco, Kringlebach and colleagues, e.g., [44], where it is used to generate oscillations at each node of a ‘whole-brain Hopf model.’ 

### **3.2. Wilson–Cowan model** 

Here, we write the much-studied Wilson–Cowan model [47] as **Equation (3)** in a form similar to that expressed by Wallace and colleagues [42]: 



<!-- Start of picture text -->
𝑑𝑉𝐸 = −𝛼𝐸𝑉𝐸 + [1 −𝑉𝐸𝛽𝐸 (1/[1 + exp(−<br>(𝑆𝐸𝐸𝑉𝐸 −𝑆𝐸𝐼𝑉𝐼 + ℎ𝐸))]) −1 ]𝑑𝑡+ 𝜎𝐸𝑑𝑊𝐸<br>(3)<br>𝑑𝑉𝐼 = −𝛼𝐼𝑉𝐼 + [1 −𝑉𝐼𝛽𝐼 (1/[1 + exp(−<br>(𝑆𝐼𝐸𝑉𝐸 −𝑆𝐼𝐼𝑉𝐼 + ℎ𝐼))]) −1 ]𝑑𝑡+ 𝜎𝐼𝑑𝑊𝐼,<br><!-- End of picture text -->

where 𝑉𝐸 and 𝑉𝐼 are excitatory and inhibitory activity; 𝛼𝐸, 𝛼𝐼, 𝛽𝐸, and 𝛽𝐼 represent rates of transitions from active neuron firing to quiet or from quiet to active firing; ℎ𝐸 and ℎ𝐼 are constants; and 𝑆𝐸𝐸, 𝑆𝐸𝐼, 𝑆𝐼𝐸, and 𝑆𝐼𝐼 are synaptic efficacies, comprising the parameters of the model. The 𝑑𝑊𝑖 are increments of standard Wiener noise processes. Wallace et al. [42] showed that various values of 𝑆𝐸𝐸, 𝑆𝐸𝐼, 𝑆𝐼𝐸, and 𝑆𝐼𝐼, with other parameters fixed, yielded solutions with either a fixed point or periodic oscillations, suggesting a Hopf bifurcation. The model becomes stochastic when 𝜎𝐸, 𝜎𝐼 > 0. In this form, the model produces quasi-cycles in the fixed-point regime, and noisy limit cycles in the periodic regime [26, 42]. Holding all other parameters constant, we can choose 𝑆= 𝑆𝐸𝐸 as the bifurcation parameter and investigate, in terms of the slow–fast model introduced in the next section, how the solutions change as 𝑆𝐸𝐸 slowly changes. 

### **3.3. tanhKang model** 

Our next example, which we will call the ‘tanhKang’ model, arises from an earlier model developed by Kang et al. [48] and developed further, slightly modified, by Greenwood et al. [20]. The earlier model, **Equation (4)** , can be written as 



<!-- Start of picture text -->
𝜅𝐸𝑑𝑉𝐸 = (−𝑉𝐸 + 𝑆𝐸𝐸𝑉𝐸 −𝑆𝐸𝐼𝑉𝐼)𝑑𝑡+ 𝜎𝐸𝑑𝑊𝐸<br>𝜅𝐼𝑑𝑉𝐼 = (−𝑉𝐼 −𝑆𝐼𝐼𝑉𝐼 + 𝑆𝐼𝐸𝑉𝐸)𝑑𝑡+ 𝜎𝐼𝑑𝑊𝐼. (4)<br><!-- End of picture text -->

The model describes the time evolution of the local field potentials (LFPs) of excitatory and inhibitory neuron pairs, 𝑉𝐸 and 𝑉𝐼, respectively. The 𝑆𝑖𝑗 are synaptic coupling strengths, the 𝜅𝑖 are relative time constants between the excitatory and inhibitory neuron populations, the 𝜎𝑖 are noise amplitudes, and the 𝑑𝑊𝑖 are increments of standard Wiener noise processes. If a set of parameters 𝑆𝑖𝑗 in **Equation (4)** yields a Jacobian with complex eigenvalues, 𝜆± 𝑖𝜔, as for example in **Equation (1)** , **Equation (4)** produces sustained, noisy oscillations, called quasi-cycles, with frequency distributed in a narrow band around 𝜔. The parameters in **Equation (4)** can be adjusted to give a wide range of noisy oscillation frequencies within the range relevant to brain activity related to mental processes [20]. 

The model **Equation (4)** is linear, and, when 𝜎𝑖 = 0, it has a stable solution only for 𝜆< 0. For 𝜆> 0, 𝜎𝑖 = 0, the process is unbounded. In order to bound the model for 𝜆> 0, 𝜎𝑖 = 0, we introduce the hyperbolic tangent, ‘tanh’, 

_Academia Neuroscience and Brain Research_ 

5 

10.20935/AcadNeurosci8395 

2026, Vol 2 

transform in **Equation (5)** : 



<!-- Start of picture text -->
𝜅𝐸𝑑𝑉𝐸 = (−𝑉𝐸 + tanh(𝑆𝐸𝐸𝑉𝐸 −𝑆𝐸𝐼𝑉𝐼))𝑑𝑡+ 𝜎𝐸𝑑𝑊𝐸<br>𝜅𝐼𝑑𝑉𝐼 = (−𝑉𝐼 − tanh(𝑆𝐼𝐼𝑉𝐼 + 𝑆𝐼𝐸𝑉𝐸))𝑑𝑡+ 𝜎𝐼𝑑𝑊𝐼. (5)<br><!-- End of picture text -->

The presence of tanh in **Equation (5)** bounds the model so that there is a limit cycle around 𝑉𝐸 = 𝑉𝐼 = 0 when 𝜆> 0, 𝜎𝑖 = 0. Note that if we take 𝜂(𝑥) = 1/(1 + 𝑒<sup>𝑥</sup> ), the standard logistic, and tanh(𝑥) = (𝑒<sup>𝑥</sup> −𝑒<sup>−𝑥</sup> )/(𝑒<sup>𝑥</sup> + 𝑒<sup>−𝑥</sup> ), we have tanh(𝑥) = 2𝜂(2𝑥) −1; that is, tanh(𝑥) is a rescaled version of the logistic sigmoid function used by [47]. We fix all of the parameters in **Equation (5)** except for 𝑆𝐸𝐸, and choose 𝑆= 𝑆𝐸𝐸 as the bifurcation parameter. The model **Equation (5)** is _stochastically_ bounded when 𝜎𝑖 > 0. The Jacobian for **Equation (5)** is **Equation (6)** : 



<!-- Start of picture text -->
− 𝑆𝐸𝐸(tanh(𝛼 𝜅𝐸 2) −1) + 1 𝑆𝐸𝐼(tanh𝜅(𝛼𝐸 2 ) −1) ⎞<br>𝔸=  ⎛ ⎜ ⎟ , (6)<br>⎝ − 𝑆𝐼𝐸(tanh 𝜅 (𝛽 𝐼 2) −1) 𝑆𝐼𝐼(tanh(𝛽𝜅 2 𝐼) −1) −1 ⎠<br><!-- End of picture text -->

where 𝛼= 𝑆𝐸𝐸𝑉𝐸 −𝑆𝐸𝐼𝑉𝐼 and 𝛽= 𝑆𝐼𝐸𝑉𝐸 −𝑆𝐼𝐼𝑉𝐼. 

### **3.4. FitzHugh–Nagumo model** 

A model that has been carefully analyzed (e.g., [36, 41, 43]) with regard to its supercritical Hopf bifurcation is the FitzHugh–Nagumo model in part of the range of the parameter 𝐼. This model is a simpler form of the iconic Hodgkin–Huxley model in part of the range of its parameter 𝐼. In the form we use here, **Equation (7)** , it bears a close resemblance to **Equation (2)** , in which a negative cubic term bounds the solutions for 𝜎𝑖 = 0: 



<!-- Start of picture text -->
𝑑𝑣= (−𝑣(𝑣−𝑎)(𝑣−1) −𝑤+ 𝐼)𝑑𝑡+ 𝜎𝑣𝑑𝑊𝑣<br>𝑑𝑤= (𝑏(𝑣−𝛾𝑤))𝑑𝑡+ 𝜎𝑤𝑑𝑊𝑤, (7)<br><!-- End of picture text -->

where 𝑣 is voltage across a neuron external membrane; 𝑤 is a ‘recovery current’; 𝐼 is the applied current, or input, in a particular range; and 𝑎, 𝑏, 𝜎𝑖, and 𝛾 are fixed parameters. In this model, 𝐼 is the bifurcation parameter that determines the value of 𝜆, the real part of the eigenvalues of the Jacobian at the Hopf value of 𝐼= 𝐼𝐻, called 𝐼− in [36]. Again, when 𝜎𝑖 > 0, the added noise, 𝑑𝑊𝑖, which are increments of standard Wiener processes, produces quasi-cycles for values of 𝐼 for which 𝜆< 0 and noisy limit cycles for values of 𝐼 for which 𝜆> 0. 

There are forms of the FitzHugh–Nagumo model, and others such as the Hodgkin–Huxley and Morris–Lecar, that contain a _subcritical_ Hopf bifurcation, in which the dynamics are different from those in the supercritical bifurcation with respect to the eigenvalues of the Jacobian [49]. These models are bistable in an interval of 𝐼 below 𝐼𝐻. The behaviour of this subcritical bifurcation version of the FitzHugh–Nagumo model in its quiescent phase, near 𝐼𝐻, is similar to the version studied here. Previous studies of the subcritical Hopf bifurcation of the FitzHugh–Nagumo and related models are [23, 24, 49]. The deterministic versions of these models are described in the book of Izhikevich [19]. 

There are models of other types of systems that are related to those just described. One of these is a different type of neural mass model based on micro-circuits of model neurons [50, 51]. We do not discuss these somewhat more complex models, but they are highly useful alternatives to our models and display many of the same properties. Prominent among non-neural model systems are predator–prey models such as the 

_Academia Neuroscience and Brain Research_ 

6 

10.20935/AcadNeurosci8395 

2026, Vol 2 

Crowley–Martin model [52], which also exhibit Hopf bifurcation points separating parameter regions of fixed points and periodic orbits. Finally, somewhat less relevant to our main points, models of non-living systems, such as the Belusov–Zhabotinsky chemical reaction [53], also display Hopf bifurcations. The B-Z reaction has been modelled by Field and Noyes as a simpler dynamical system [54], termed the ‘Oregonator.’ Several models of bursting neural firing, such as the Morris–Lecar bursting model, are also closely related to neural mass models. 

### **3.5. Deterministic base system behaviour** 

In this subsection, using simulations, we illustrate the deterministic dynamics of the base versions of our models for fixed values of 𝑆 below and above the Hopf point. In all of these simulations we employed the Euler method to solve the ODE versions of the equations numerically using double-precision representation in 64-bit Matlab 2024b. This precision allows for 15–16 significant decimal digits with exponents of ±308. We ran all of the simulations for 1 M time points. We should emphasize that our purpose here is not to model brain activity, or to introduce new analytic results to this much studied area, but rather to illustrate the properties of the several models in order to appreciate, when we come to Section 5, the similarities and differences in their stochastic dynamics in slow–fast versions. 

**Figure 2A** displays the results of simulations of the Stuart–Landau base model, **Equation (2)** , with 𝜎1 = 𝜎2 = 0, and the fixed parameter values listed in **Table 1** . The values of the bifurcation parameter, 𝑆= 𝑎, are near the Hopf point 𝑆𝐻 = 0. The left side of **Figure 2A** displays the winding in from the initial values (𝑋, 𝑌) = (0.1, 0.1) toward the fixed point, where (𝑋, 𝑌) ≈(0, 0), for 𝑎= −0.9 < 𝑆𝐻. The right side of **Figure 2A** shows winding out toward a limit cycle around the unstable fixed point from the initial values of (𝑉𝐸, 𝑉𝐼) = (0.05, 0.05), with 𝑎= 0.5 > 𝑆𝐻. 



**Figure 2.** Simulation of base models for different fixed bifurcation parameter values, 𝑆< 𝑆𝐻 and 𝑆> 𝑆𝐻. ( **A** ) Stuart–Landau model: Only the first 50 s of the 5000 s run is shown; **left** : with 𝑆= 𝑎= −0.9 and initial values of the state variables (𝑋, 𝑌) = (0.1, 0.1), winding in toward the fixed point is apparent; **right** : with 𝑆= 𝑎= 0.5 and initial values (𝑋, 𝑌) = (0.05, 0.05), winding out toward a limit cycle is apparent. ( **B** ) Wilson–Cowan model: Only the first 1000 s of the 5000 s run is shown as the remainder of the run is highly similar; initial values of the state variables (𝑉𝐸, 𝑉𝐼) = (0.1, 0.1); **left** : with 𝑆= 𝑆𝐸𝐸 = 23, the winding in to the fixed point is apparent; **right** : with 𝑆= 𝑆𝐸𝐸 = 25, the winding in toward the limit cycle is apparent. ( **C** ) tanhKang model: Only the first 1 s of the 50 s run is shown as the remainder of the run is highly similar; initial values (𝑉𝐸, 𝑉𝐼) = (0.1, 0.1); **left** : with 𝑆= 𝑆𝐸𝐸 = 1.45, the winding in toward the fixed point is apparent; **right** : with 𝑆= 𝑆𝐸𝐸 = 1.6, the winding out toward a limit cycle is apparent. ( **D** ) FitzHugh–Nagumo model: Only the first 1000 s of the 5000 s run is shown as the remainder of the run is highly similar; initial values of the state variables (𝑣, 𝑤) = (0.1, 0.1); **left** : with 𝑆= 𝐼= 0.25, the winding in to the fixed point is apparent; **right** : with 𝑆= 𝐼= 0.3, the winding in toward a limit cycle is apparent. 

_Academia Neuroscience and Brain Research_ 

7 

10.20935/AcadNeurosci8395 

2026, Vol 2 

**Table 1.** Fixed parameters of models used in simulations. 

|**Variable**|**Value**|**Units**|
|---|---|---|
|**Stuart–Landau Equation (2)**|||
|𝜔|17.133|rad/s|
|Δ𝑡|0.00005|s|
|**Wilson–Cowan Equation (3)**|||
|𝑆𝐸𝐼|26.3|dimensionless|
|𝑆𝐼𝐼|1.5|dimensionless|
|𝑆𝐼𝐸|32|dimensionless|
|𝛽𝐸|1|dimensionless|
|𝛽𝐼|2|dimensionless|
|𝛼𝐸|0.1|dimensionless|
|𝛼𝐼|0.2|dimensionless|
|ℎ𝐸|−3.8|dimensionless|
|ℎ𝐼|−9.2|dimensionless|
|Δ𝑡|0.005|s|
|**tanhKang Equation (5)**|||
|𝑆𝐸𝐼|1.0|dimensionless|
|𝑆𝐼𝐼|0.1|dimensionless|
|𝑆𝐼𝐸|4.0|dimensionless|
|𝜅𝐸|0.003|s|
|𝜅𝐼|0.006|s|
|Δ𝑡|0.000005|s|
|**FitzHugh–Nagumo Equation (7)**|||
|𝑎|0.2|V|
|𝑏|0.05|dimensionless|
|𝛾|0.4|dimensionless|
|Δ𝑡|0.005|s|



**Figure 2B** displays the results of simulations of the Wilson–Cowan base model, **Equation (3)** , with 𝜎𝐸 = 𝜎𝐼 = 0, and the fixed parameter values listed in **Table 1** . These values of the bifurcation parameter, 𝑆= 𝑆𝐸𝐸, are near the Hopf point 𝑆𝐻 = 24. The left side of **Figure 2B** displays the winding in toward the fixed point, where (𝑉𝐸, 𝑉𝐼) ≈ 

_Academia Neuroscience and Brain Research_ 

8 

10.20935/AcadNeurosci8395 

2026, Vol 2 

(0.1691, 0.1507), for 𝑆𝐸𝐸 = 23 < 𝑆𝐻. The right side of **Figure 2B** shows winding _in_ toward the limit cycle around the unstable fixed point from the initial values of (𝑉𝐸, 𝑉𝐼) = (0.1, 0.1), with 𝑆𝐸𝐸 = 25. 

**Figure 2C** displays examples of simulations of the tanhKang base model, **Equation (5)** , with 𝜎𝐸 = 𝜎𝐼 = 0 and fixed parameter values listed in **Table 1** . With these parameter values the Hopf point occurs in this model for 𝑆𝐻 = 𝑆𝐸𝐸 = 1.55. The left side of **Figure 2C** displays the winding in from the initial values of (𝑉𝐸, 𝑉𝐼) = (0.1, 0.1) toward the stable fixed point, where (𝑉𝐸, 𝑉𝐼) = (0, 0), for 𝑆𝐸𝐸 = 1.45 < 𝑆𝐻. The right side of **Figure 2C** shows winding out toward the limit cycle around the unstable fixed point from the initial values of (𝑉𝐸, 𝑉𝐼) = (0.1, 0.1), with 𝑆𝐸𝐸 = 1.56. 

**Figure 2D** displays the results of simulations of the FitzHugh–Nagumo base model, **Equation (7)** , with the fixed parameters shown in **Table 1** . In this model, the bifurcation parameter is 𝑆= 𝐼, the injected current, and its initial value is (𝑣, 𝑤) = (0.1, 0.1). With these parameter values, the supercritical Hopf point occurs at approximately 𝑆𝐻 = 𝐼= 0.273 [36]. The left side of **Figure 2D** shows a winding in from initial values (𝑣, 𝑤) = (0.1, 0.1) toward a fixed point, (𝑣, 𝑤) = (0.0964, 0.2410) for 𝐼= 0.25 < 𝑆𝐻 = 0.273. The right side of **Figure 2D** shows a winding in toward a limit cycle for 𝐼= 0.3. This is a non-typical view of the FitzHugh–Nagumo model. Some previous studies, especially those interested in it as a model of neural spiking, only considered the periodic behaviour of the 𝑣 variable (e.g., [36, 37, 41]). 

## **4. Deterministic slow–fast systems** 

A striking property of dynamical systems that display Hopf bifurcations is the phenomenon of ‘delayed bifurcation’ (e.g., [27, 36, 41]). This phenomenon is observed in nature, including in neural systems, and its understanding is essential to our story about the stochastic dynamics of the slow–fast systems introduced here. In this section we consider an extension of our models to slow–fast, or ‘two-time,’ systems corresponding to our base systems, again with noise intensities equal to 0, and show with simulations that delay is indeed a property of all of these slow–fast models, and is not a phenomenon in their base systems. We also show that the understanding of delay based on WKB approximations, as in, e.g., [36], can be enriched by considering high-precision simulations of deterministic paths of the state variables. In the following sections (Sections 5–10), we explain the effects of noise on the dynamics of these models and, in particular, the effect of noise on transitions across Hopf points and on delayed bifurcation. Again, we emphasize that this study of deterministic dynamics is designed to provide a framework within which to develop our subsequent study of stochastic dynamics in these systems, rather than to provide new insight into slow–fast systems. The neural modelling relevance is through neural plasticity and will become apparent in later sections. 

### **4.1. Definitions and notation** 

We introduce a three-dimensional slow–fast system in which the first two equations correspond to members of our two-dimensional deterministic parametric base systems. The third equation represents the slow change in the value of the parameter 𝑆, which becomes the slow variable, 𝑆(𝜏), in the three-dimensional slow–fast system, with the process 𝕏= (𝑋1, 𝑋2) as the fast process. We write our slow-fast system as **Equations (8)** and **(9)** : 



<!-- Start of picture text -->
𝑑𝕏= 𝔽(𝕏, 𝑆(𝜏))𝑑𝑡 (8)<br><!-- End of picture text -->



<!-- Start of picture text -->
𝑑𝑆(𝜏) = 𝜖𝑑𝜏, (9)<br><!-- End of picture text -->

_Academia Neuroscience and Brain Research_ 

9 

10.20935/AcadNeurosci8395 

2026, Vol 2 

where (𝐹) stands for any of the functions of 𝕏 in our four example models; 𝜖 is a parameter governing the magnitude of change per unit slow time, 𝜏, in the bifurcation parameter 𝑆(𝜏); and 𝑡 is fast time. It is stated in [27] that one can think of the systems **Equations (8)** and **(9)** as a ‘perturbation’ of the associated base system, 𝑑𝕏= 𝔽(𝕏, 𝑆)𝑑𝑡. We emphasize, however, that the slow–fast system, although related to any base system by the first equation, is _not_ a version of the base system, but rather a wholly new dynamical system. It is not to be understood as simply adding a third equation to the base system. The two time scales and the continuously changing bifurcation parameter value are what set it apart from the associated base system. A changing parameter value, such as a synaptic efficacy, is a common feature of neural systems. 

Because each associated base system has a value of 𝑆= 𝑆𝐻, at which there is a Hopf bifurcation, the question arises: what is the behaviour of systems **Equations (8)** and **(9)** in an 𝑆-neighbourhood of 𝑆𝐻? An answer is provided in Section 2.2.5 of [27], ‘Hopf bifurcation and bifurcation delay’. The Implicit Function Theorem implies that there is an 𝑆-neighbourhood of 𝑆𝐻 (having the same value 𝑆𝐻 in both systems) where 𝔽(𝕏, 𝑆(𝜏)) = 0, i.e., 𝕏- fixed points of the fast system. We denote by 𝜆𝑆(𝜏) ± 𝑖𝜔𝑆(𝜏) the eigenvalues of the Jacobian matrix 𝜕𝕏(𝔽(𝕏, 𝑆(𝜏))), and note that 𝜆𝑆𝐻 = 0, 𝜆𝑆(𝜏) < 0 if 𝑆(𝜏) < 𝑆𝐻, and 𝜆𝑆(𝜏) > 0 if 𝑆(𝜏) > 𝑆𝐻. 

Theorem 2.2.12 (‘Dynamic Hopf Bifurcation’) of [27], a version of a theorem of Neishtadt (e.g., [55]), applies to the slow–fast system, represented by **Equations (8)** and **(9)** , telling us that the slow change in the bifurcation parameter, 𝑆(𝜏), causes 𝜆𝑆(𝜏) to cross a Hopf point, 𝑆𝐻, where 𝜆𝑆(𝜏) = 0. The continuous change in the value of 𝜆𝑆(𝜏) from 𝜆𝑆(𝜏) < 0 to 𝜆𝑆(𝜏) > 0 causes the winding in toward the stable fixed point that has been proceeding, ever more slowly as long as 𝜆𝑆(𝜏) < 0, to change to winding out when 𝜆𝜏 > 0. Depending on how long the system has been winding in, with 𝜆𝜏 < 0, producing ever smaller values of 𝕏, and given that the rate of winding out near 𝜆𝑆(𝜏) = 0 is also slow, it now takes some time before the system actually reaches the region where the attraction to the limit cycle is ‘felt’. The early mathematics about this point is in [41]. Thus, the winding-out solutions of the system stay ‘near’ the fixed point for some time, even while 𝜆𝑆(𝜏) > 0 is increasing, before winding out exponentially quickly, or ‘jumping’, toward a limit cycle [27]. **Figure 3** illustrates this process in one dimension. 



**Figure 3.** Simulation of a two-dimensional Hopf bifurcation system (tanhKang model, **Equation (5)** ) as the critical bifurcation parameter, 𝑆(𝜏), is slowly changed, when the initial value of 𝑆(𝜏) is close to the Hopf point where the real eigenvalue 𝜆𝑆(𝜏) = 0. Only one dimension is shown: (𝑉𝐸), the excitatory state variable. On the left, for low values of the parameter 𝑆(𝜏), the system winds ‘down’ toward a fixed point from the starting values of the state variables 𝑉𝐸 = 𝑉𝐼 = 0.1. Then, at a point somewhat after the point where the value of the parameter 𝑆(𝜏) causes the real part of the eigenvalues of the Jacobian, 𝜆𝑆(𝜏), to become positive (=1.55, shown by dashed vertical line, see later), around 1.65, the system executes an observable, exponential, winding out from the region near the stable equilibrium solution toward stable limit cycles around the unstable fixed point. This behaviour is explained by the analysis and Theorem 2.2.12 in [27]. 

_Academia Neuroscience and Brain Research_ 

10 

10.20935/AcadNeurosci8395 

2026, Vol 2 

### **4.2. The delay phenomenon** 

In our context, as explained above, the slowly changing value of 𝑆(𝜏) should, according to the base system, cause the system to ‘lose stability’ as the Hopf point of the base system is crossed [55], and a stable limit cycle ‘should’ emerge from the resulting unstable fixed point. In the case of a slow movement of the bifurcation parameter, however, in the slow–fast system with 𝜎= 0, the solution of the fast system has been observed, and shown analytically (e.g., [27, 36–38]) to stay close to the equilibrium solution of the base system, i.e., to the stable fixed point, until 𝜆𝑆(𝜏) is considerably larger than 0, before ‘jumping’ toward the stable limit cycle. This phenomenon is termed the ‘delay of bifurcation’. This has been regarded as a surprising result in view of the similarity of the fast system to the associated base system. It is important to emphasize, however, that this ‘delay’ is relative to the Hopf point computed in the base system. It is not a ‘delay’ per se, but rather an inherent property of the slow–fast system. Moreover, the amount of delay depends critically on the initial value of the bifurcation parameter, in the particular computation at hand, i.e., on the initial value of 𝜆(𝑆(𝜏)) < 0 [27, 36, 41, 43], as well as on the initial value of 𝕏 (see Section 4.3). 

Delay of bifurcation, relative to an experiment comprising various fixed values of a bifurcation parameter, has been observed in neural systems, e.g., squid giant axon [56], as the bifurcation parameter (input current this case) is slowly changed so that the real part of the complex eigenvalues changes from negative to positive. 

### **4.3. Deterministic slow–fast model simulations** 

To illustrate the delay of bifurcation for our models we used the Euler method to simulate solutions to **Equations (8)** and **(9)** for each of the models with 𝜎𝑖 = 0, so that the bifurcation parameter changed slowly from 𝑆<sup>0</sup> such that 𝜆𝑆(𝜏) < 0 to a value of 𝑆 such that 𝜆𝑆(𝜏) > 0. We solved the equations over 1 M time points. We began these simulations at 𝕏0 = 0.1. **Table 2** lists the values of 𝜖 and Δ𝜏 we used for **Equation (9)** in each model. Note that Δ𝜏 is always larger than Δ𝑡 ( **Table 1** ) for each model in these simulations, defining the relation between slow and fast times. **Figure 4** displays the results of the simulations. In all cases, a delay is present relative to the Hopf point in the base model, and the delay is larger for larger distances of 𝑆<sup>0</sup> from this point. 

As predicted by theory [27, 36, 41], the delay depends on the distance in terms of 𝑆(𝜏), and/or time Δ𝜏 (i.e., the speed at which the bifurcation parameter is changing), from the base system Hopf point at which a simulation is begun. What really matters for the extent of the delay, however, is the value of (𝕏) attained just before the Hopf point is crossed, however those values arise. To illustrate this, we performed a simulation of the tanhKang model that began at 𝕏0 = (𝑉𝐸, 𝑉𝐼) = (10<sup>−40</sup> , 10<sup>−40</sup> ), 𝑆<sup>0</sup> = 1.5, with the same values of 𝜖, slow time Δ𝜏, and fast time Δ𝑡 ( **Table 1** and **Table 2** ) as in **Figure 4C** . As the Hopf point occurs in this model at around 𝑆𝐸𝐸 = 1.55, the delay should be very small according to the distance dependence alone, similar to that on the right side of **Figure 4C** . In fact, in this simulation, the delay was large, about 0.5, larger than that of the run with 𝑆<sup>0</sup> = 1.5 where 𝕏0 = 0.1 (0.05), and similar to that on the left side of **Figure 4C** (0.23), where 𝑆<sup>0</sup> = 1.3 was much further from the Hopf point. 

_Academia Neuroscience and Brain Research_ 

11 

10.20935/AcadNeurosci8395 

2026, Vol 2 

**Table 2.** Parameter values 𝜖, the magnitude of change in slow time, Δ𝜏, of deterministic slow–fast model simulations. 

|**Variable**|**Value**|
|---|---|
|**Stuart–Landau**||
|𝜖|0.00001|
|Δ𝜏|0.1|
|**Wilson–Cowan**||
|𝜖|0.00004|
|Δ𝜏|0.1|
|**tanhKang**||
|𝜖|0.00004|
|Δ𝜏|0.001|
|**FitzHugh–Nagumo**||
|𝜖|0.000005|
|Δ𝜏|0.1|





**Figure 4.** Illustrations of delayed bifurcation in deterministic slow–fast versions of our models. Dashed vertical lines indicate the location of the Hopf point for each model. ( **A** ) Stuart–Landau Hopf point at bifurcation parameter 𝑎= 0. **Left** side: with starting value of the bifurcation parameter 𝑆<sup>0</sup> = −0.5, the jump point is about 0.4, so the delay is about 0.4; **Right** side: with 𝑆<sup>0</sup> = −0.1, the jump point is about 0.1, so the delay is about 0.1. ( **B** ) Wilson–Cowan model Hopf point at bifurcation parameter 𝑆𝐸𝐸 = 24. **Left** side: with 𝑆<sup>0</sup> = 22, the jump point is about 25.8, so the delay is about 1.8; **Right** side: with 𝑆<sup>0</sup> = 23, the jump point is about 24.5, so the delay is 0.5. ( **C** ) tanhKang model Hopf point at 𝑆𝐸𝐸 = 1.55. **Left** side: with 𝑆<sup>0</sup> = 1.3, the jump point is approximately 1.78, so the delay is about 0.23; **Right** side: with 𝑆<sup>0</sup> = 1.5, the jump point is about 1.6, so the delay is about 0.05. ( **D** ) FitzHugh–Nagumo model Hopf point at bifurcation parameter 𝐼= 0.273. **Left** side: with 𝑆<sup>0</sup> = 0.05, the jump point is about 0.3815 and the delay is about 0.1085; **Right** side: with 𝑆<sup>0</sup> = 0.2, the ‘jump’ point is about 0.320, so the delay is about 0.047. 

_Academia Neuroscience and Brain Research_ 

12 

10.20935/AcadNeurosci8395 

2026, Vol 2 

It is useful to note, at this point, that although we can only see the exponential jump toward a limit cycle at some time after the Hopf point is crossed by a slowly moving bifurcation parameter, the change from winding in toward the stable fixed point to winding out toward the stable limit cycle takes place as soon as the Hopf point is crossed. This is illustrated in **Figure 5** by a short segment of the simulation shown on the left side of **Figure 4C** for the tanhKang model. In **Figure 5** the change in winding occurs just as the bifurcation parameter crosses the Hopf point, 𝑆𝐸𝐸 = 1.55, although the exponential jump will not happen until 𝑆𝐸𝐸 ≈1.6. Note the scale of the 𝑉𝐼, 𝑉𝐸 axes: 𝒪(10<sup>−4</sup> ). This fact will become important when we consider the effects of noise in slow–fast models in Sections 6 and 8. 



**Figure 5.** A segment of the simulation of the tanhKang model in **Figure 4C** . Here, note the change from winding in toward the stable fixed point toward the stable limit cycle at a value of 𝑆𝐸𝐸 = 1.55 (shown by dashed line) quite far from the exponential jump at 𝑆𝐸𝐸 ≈1.6. 

## **5. The effect of noise for base system Hopf bifurcations** 

In this section we show by simulations, and verify where possible by references to general theory, some aspects of the stochastic processes in our example models when noise is included in the model. For the simulations we used the Euler–Maruyama method for numerically integrating stochastic differential equations. As we noted earlier, all brain systems are subject to various sources of noise, including noisy synaptic input and channel noise, from both nearby and more distant areas [57–59]. Hence, the ‘real’ environment of any of our models should be taken as ‘noisy.’ We used additive noise here because we expect synaptic noise to dominate channel noise in the context of oscillations [58, 60]. Multiplicative noise is seldom used in the context of such models (e.g., [29]). It is of interest, however, that multiplicative noise likely would affect the behaviour of the systems in the vicinity of the Hopf point, in particular causing a kind of bifurcation delay, similar to what we described earlier, in physical systems such as the Brusselator [61, 62]. Although intriguing, this phenomenon is beyond the scope of this article and so is left for future study in the context of neural models. 

### **5.1. Noisy base systems below the Hopf point** 

If 𝑆< 𝑆𝐻 and 𝜎𝑖 > 0 in a base system in one of our models, the solution has frequency 𝜔𝑆 quasi-cycles centred at the equilibrium solution (̃𝑋1(𝑆),̃ 𝑋2(𝑆)) [63, 64]. An example of this for the Stuart–Landau model with 𝑎= −0.9 < 

_Academia Neuroscience and Brain Research_ 

13 

10.20935/AcadNeurosci8395 

2026, Vol 2 

𝑆𝐻 = 0 is displayed in **Figure 6A** , an example for the Wilson–Cowan model with 𝑆𝐸𝐸 = 23 < 𝑆𝐻 ≈24 is displayed in **Figure 7A** , an example for the tanhKang model with 𝑆𝐸𝐸 = 1.45 < 𝑆𝐻 = 1.55 is displayed in **Figure 8A** , and an example for the FitzHugh–Nagumo model with 𝐼= 0.22 < 𝑆𝐻 ≈0.273 is displayed in **Figure 9A** . In all cases, the deterministic solution winds in from the initial values of 𝑋1 = 𝑋2 = 0.1 toward the stable fixed point, whereas the noisy solution produces quasi-cycles around the fixed point. Notice that the noise keeps the quasi-cycles well away from the fixed point. Theoretical results about quasi-cycles can be found in [20, 63, 64]. 

### **5.2. Noisy base systems above the Hopf point** 

If 𝑆> 𝑆𝐻 and 𝜎𝑖 > 0 in a base system in one of our models, then the solution has noisy limit cycles centred at 𝑋1(𝑆), 𝑋2(𝑆). Because the equation for 𝑆 is linear, the sign of 𝑆−𝑆𝐻 is the same as that of 𝜆, so we can use the results in, e.g., [27]. An example of this for the Stuart–Landau model with 𝑎= 0.2 > 𝑆𝐻 = 0 is displayed in **Figure 6B** , an example for the Wilson–Cowan model with 𝑆𝐸𝐸 = 27 > 𝑆𝐻 ≈24 is displayed in **Figure 7B** , an example for the tanhKang model **Equation (5)** with 𝑆𝐸𝐸 = 1.6 > 𝑆𝐻 = 1.55 is displayed in **Figure 8B** , and an example for the FitzHugh–Nagumo model with 𝐼= 0.4 > 𝑆𝐻 ≈0.273 is displayed in **Figure 9B** . The deterministic solution winds from the initial values of 𝑋1 = 𝑋2 = 0.1 toward the stable limit cycle, and the noisy solution produces noisy limit cycles around the unstable fixed point. Notice that with these noise levels the noisy limit cycles stay near to, or actually cycle around, the deterministic limit cycles. Other examples of noisy limit cycles in the Wilson–Cowan model appear in [26, 42]. 



**Figure 6.** Simulation of Stuart–Landau model **Equation (2)** with fast time step Δ𝑡= 0.00005 s, bifurcation parameter 𝑎𝐻 = 0. ( **A** ) Base model quasi-cycles with 𝑎= −0.9, noise 𝜎1 = 𝜎2 = 0.001. ( **B** ) Base model noisy limit cycles with 𝑎= 0.2, noise 𝜎1 = 𝜎2 = 0.0053. ( **C** ) Slow–fast system with 𝑎 increasing from −0.4 to 0.8, crossing the Hopf point at 𝑎𝐻 = 0, slow-time bifurcation parameter step size 𝜖= 0.0012, slow time step Δ𝜏= 0.001, noise 𝜎1 = 𝜎2 = 0.0053. ( **D** ) Same as ( **C** ) but with noise 𝜎1 = 𝜎2 = 10<sup>−60</sup> . Vertical dashed line in ( **C** , **D** ) indicates location of the Hopf point. 

_Academia Neuroscience and Brain Research_ 

14 

10.20935/AcadNeurosci8395 

2026, Vol 2 



<!-- Start of picture text -->
B<br>VI<br>VI<br>VE<br>(s) VE (s)<br>VI<br>VI<br>VE<br>SEE VE SEE<br><!-- End of picture text -->

**Figure 7.** Simulation of Wilson–Cowan model **Equation (3)** with fast-time Δ𝑡= 0.005 s. ( **A** ) Base model quasicycles with bifurcation parameter 𝑆𝐸𝐸 = 23 and noise 𝜎𝐸 = 𝜎𝐼 = 0.002. ( **B** ) Base model noisy limit cycles with 𝑆𝐸𝐸 = 27 and noise 𝜎𝐸 = 𝜎𝐼 = 0.002. ( **C** ) Slow–fast system with 𝑆𝐸𝐸 = 22.5 to 𝑆𝐸𝐸 = 26.5, bifurcation parameter step size 𝜖= 4 × 10<sup>−5</sup> , slow-time step size Δ𝜏= 0.1, and noise 𝜎𝐸 = 𝜎𝐼 = 0.001. ( **D** ) Same as ( **C** ) but with noise 𝜎𝐸 = 𝜎𝐼 = 2 × 10<sup>−9</sup> . Dashed vertical line in ( **C** , **D** ) indicates location of the Hopf point. 



**Figure 8.** Simulation of tanhKang model **Equation (5)** with fast time Δ𝑡= 0.000005 s and Hopf point 𝑆𝐻 = 1.55. ( **A** ) Base model quasi-cycles with bifurcation parameter 𝑆𝐸𝐸 = 1.45 and noise 𝜎𝐸 = 𝜎𝐼 = 0.002. ( **B** ) Base model noisy limit cycles with 𝑆𝐸𝐸 = 1.6 and noise 𝜎𝐸 = 𝜎𝐼 = 0.002. ( **C** ) Slow–fast system with 𝑆𝐸𝐸 = 1.4 to 𝑆𝐸𝐸 = 1.9, crossing 𝑆𝐻 ≈1.55, bifurcation parameter step size 𝜖= 0.0012, slow-time step size Δ𝜏= 0.001, and noise 𝜎𝐸 = 𝜎𝐼 = 0.002. ( **D** ) Same as ( **C** ) but with noise 𝜎𝐸 = 𝜎𝐼 = 10<sup>−10</sup> . Dashed vertical line in ( **C** , **D** ) indicates location of the Hopf point. 

_Academia Neuroscience and Brain Research_ 

15 

10.20935/AcadNeurosci8395 

2026, Vol 2 



<!-- Start of picture text -->
(s) (s)<br><!-- End of picture text -->

**Figure 9.** Simulation of FitzHugh–Nagumo model **Equation (7)** with fast time Δ𝑡= 0.002 s. ( **A** ) Base model quasi-cycles with bifurcation parameter 𝐼= 0.22 and noise 𝜎𝐸 = 𝜎𝐼 = 0.001. ( **B** ) Base model noisy limit cycles with 𝐼= 0.4 and noise 𝜎𝑣 = 𝜎𝑤 = 0.001. ( **C** ) Slow–fast system with 𝐼= 0.05 to 𝐼= 0.55, bifurcation parameter step size 𝜖= 5 × 10<sup>−6</sup> , slow-time step size Δ𝜏= 0.1, and noise 𝜎𝑣 = 𝜎𝑤 = 0.02. ( **D** ) Same as ( **C** ) but with noise 𝜎𝑣 = 𝜎𝑤 = 10<sup>−20</sup> . Dashed vertical line in ( **C** , **D** ) indicates location of the Hopf point. 

## **6. Noisy slow–fast systems** 

Here, we add 𝜎𝑑𝕎, 𝜎> 0 and not too small, to **Equation (8)** in the dynamic, slow–fast model of Section 4: 



<!-- Start of picture text -->
𝑑𝕏= 𝔽(𝕏, 𝑆(𝜏))𝑑𝑡+ 𝜎𝑑𝕎, (10)<br><!-- End of picture text -->



<!-- Start of picture text -->
𝑑𝑆= 𝜖𝑑𝜏. (11)<br><!-- End of picture text -->

The following simulation results are illustrated in parts C of **Figure 6** , **Figure 7** , **Figure 8** , and **Figure 9** . When 𝑆(𝜏) < 𝑆𝐻 and moving toward 𝑆𝐻, the component 𝕏= (𝑋1, 𝑋2) of the solution (𝕏, 𝑆(𝜏)) exhibits noisy cycles that are much like quasi-cycles, although at this point quasi-cycles are defined only for each fixed bifurcation parameter of the base system. We will call them quasi-cycles in what follows, but we note that their characterization requires additional analysis. When 𝑆𝐻 < 𝑆(𝜏) < 𝑆𝐽, and moving toward 𝑆𝐽, where 𝑆𝐽 (𝐽 for ‘Jump’) is the value of 𝑆 at which noisy limit cycles become apparent, noisy oscillations, similar to quasi-cycles, occur. We will call these noisy oscillations ‘noisy-delay-cycles’. We use the term ‘noisy-delay-cycle’ instead of ‘noisy limit cycle’ because there is no limit cycle present in the deterministic solutions for these values of 𝑆(𝜏) owing to the delay 𝑆𝐻 < 𝑆< 𝑆𝐽. In the simulated noisy slow–fast system we observe no delay in the transition between quasi-cycles and the increase in amplitude of noisy-delay-cycles, i.e., moderate noise ‘eliminates’ the delay. Mathematical studies [27] indicate that the delay depends on 𝜎𝑖, being shorter for larger noise. Also, the noisy-delay-cycles increase in amplitude with distance between 𝑆(𝜏) and 𝑆𝐻. Finally, for 𝑆(𝜏) > 𝑆𝐽, we observe that noisy limit cycles appear, 

_Academia Neuroscience and Brain Research_ 

16 

10.20935/AcadNeurosci8395 

2026, Vol 2 

and the noisy-delay-cycles merge, without an obvious gap, into the noisy limit cycles. We are not aware of any analytical study of the noisy-delay-cycles produced by **Equations (10)** and **(11)** , beyond what is said in [27]. 

An example of the noisy slow–fast solutions for the Stuart–Landau system is displayed in **Figure 6C** with both the deterministic and a stochastic path included. An example for the Wilson–Cowan model is displayed in **Figure 7C** , an example for the tanhKang system is displayed in **Figure 8C** , and an example for the FitzHugh–Nagumo model is displayed in **Figure 9C** . In each figure the quasi-cycles merge into noisy-delay-cycles and then into noisy limit cycles in the noisy sample path without an obvious transition point, whereas the usual delay is present in the deterministic sample path, with jump points (exponential winding out) in the latter, as also shown on the left sides of **Figure 4A–D** . A similar point was made by Powanwe and Longtin [26] in the context of sets of base models with different (fixed) bifurcation parameter values. They showed that the maxima of stationary distributions of base solutions of stochastic models, such as those we study here (Stuart–Landau and Wilson–Cowan), increase without a large gap across the Hopf point for a set of discrete values of the bifurcation parameter. 

When there is sufficient noise during either the time of deterministic small-amplitude winding in (damping) or winding out (delay), the noise generates noisy cycles. When there is winding in toward the fixed point as 𝑆(𝜏) approaches 𝑆𝐻 from below, quasi-cycles are generated; when there is winding out toward a limit cycle as 𝑆(𝜏) > 𝑆𝐻 moves away from 𝑆𝐻, noisy-delay-cycles are generated. Note that the values computed for 𝜆𝑆(𝜏), the damping or expanding rate (which is determined by 𝑆(𝜏)), and for 𝜔(𝜏), the winding rate, which appear in the eigenvalues of the Jacobian at a fixed point in the deterministic model, **Equations (8)** and **(9)** , also affect the stochastic paths. The sizes of the noisy-delay-cycles are determined by these variables plus the noise amplitude. Just how this happens in the slow–fast system, **Equations (10)** and **(11)** , is an open theoretical problem. We note that the asymptotic approximation of the size of quasi-cycles as 𝜆→0<sup>−</sup> , in [64], holds for 𝜆𝑆 > 0 as well as for 𝜆𝑆 < 0. Thus, we speculate that noisy-delay-cycles and quasi-cycles in the slow–fast models are created by the same mechanism as are quasi-cycles in noisy base system models. In addition, there is no visible discontinuity in transition from quasi-cycles to noisy-delay-cycles when noise is sufficiently large. The questions of how and why this is the case, what ‘sufficiently large’ noise amounts to, and how the distribution of delay length varies with noise amplitude are discussed further in the next section. 

## **7. Noise amplitude** 

A caveat about the result about noise replacing delay by noisy-delay-cycles in Section 6 is that the noise has to be of sufficient amplitude, for it to be true. For very small noise the slow–fast system appears like the deterministic system where 𝜎𝑖 = 0, and so does exhibit the delay phenomenon (cf. [27]). This is illustrated for the Stuart–Landau model in **Figure 6D** , for the Wilson–Cowan model in **Figure 7D** , for the tanhKang model in **Figure 8D** , and for the FitzHugh–Nagumo model in **Figure 9D** . In all cases the noisy path and the deterministic path are indistinguishable for very small noise (specific noise levels are listed in the figure captions). One nuance of this result is that the rate of change of the slow bifurcation variable, 𝑆(𝜏), interacts with the noise level to produce it. If the rate of change is very slow, then a very small amount of noise will erase the delay and produce noisy-delay-cycles for values of 𝑆(𝜏) close to the Hopf point. For example, in **Figure 8D** the rate of change is relatively fast; slowing it by an order of magnitude results in virtually no delay at all for the same amount of noise. The distribution of delay length in the stochastic model does not simply scale with noise amplitude when the bifurcation parameter is slowly changing. Note that, in these examples, we have chosen a very small value for 𝜎𝑖, utilizing the same values for Δ𝜏 and for the other parameters as in the previous simulations, to illustrate the phenomenon. We have not explored in detail just how large 𝜎𝑖 must be, for various configurations of parameter 

_Academia Neuroscience and Brain Research_ 

17 

10.20935/AcadNeurosci8395 

2026, Vol 2 

values, especially Δ𝜏 and 𝜖, to eliminate the delay. The subtle relationship between 𝜖, Δ𝜏, 𝜎𝑖 and delay length, with other parameters being unchanged, is a target for further exploration and theoretical development. 

Multiplicative noise, which could be implemented in the model **Equation (10)** by inserting a factor of 𝕏 or the square roots of its components in front of 𝜎𝑑𝑊, would be used if we wished to express that noise is small near the Hopf point. The results would change to those near the deterministic case. Here, however, we focus on the effect of noise near the Hopf point. Further, the accepted belief is that in the brain, local dynamics at each point are primarily affected by less local—e.g., network origin—synaptic noise [58, 60]. 

Moreover, as in all models, large enough noise simply results in random values of (𝑋1, 𝑋2) regardless of the rate of change of the bifurcation parameter. Thus, there is a version of ‘stochastic resonance’ [59] at play here, with noise in a certain range obscuring, in the simulations and no doubt also in the neural reality, the transition between quasi-cycles and noisy-delay-cycles. Importantly, the range of noise present in different parts of the brain also seems to depend on the strength of signal being processed by each relevant group of neurons, as well as on the overall state of arousal in the brain (e.g., [59, 65, 66]), and thus could significantly affect the dynamics of these systems. 

We may want to model the ‘slow’ bifurcation parameter, 𝑆(𝜏), as being instead a random process, such as an Ornstein–Uhlenbeck process centred at 𝑆𝐻, resulting in random alternations between quasi-cycles and noisy limit cycles or noisy-delay-cycles. In this case, the otherwise ‘deterministic’ system (𝜎𝑖 = 0) would exhibit a variety of behaviours that are a mix of the stable limit point and limit cycle, but only for very short periods of time as the bifurcation parameter, 𝑆, is constantly changing at random. An otherwise deterministic example for the tanhKang model is shown in **Figure 10A** , where the value of 𝑆𝐻 = 1.55. In contrast, when 𝜎𝑖 > 0, there are noisy cycles regardless of the value of the randomly changing bifurcation parameter, as in **Figure 10B** . This possibility has not been explored in theoretical work. 



<!-- Start of picture text -->
A<br>B<br>VI<br>VI<br>VE<br>(s)<br>VE (s)<br><!-- End of picture text -->

**Figure 10.** Simulation of tanhKang model **Equation (5)** with fast-time step Δ𝑡= 0.00005 s. ( **A** ) Noise 𝜎𝑖 = 0 but at each time point the value of the bifurcation parameter 𝑆𝐸𝐸 changed, 𝑆𝐸𝐸(𝑡) = 𝑟𝑎𝑛𝑑𝑛(𝑡)+1.55, where 𝑟𝑎𝑛𝑑𝑛(𝑡) is a sample from the standard Gaussian N(0,1) and the Hopf point 𝑆𝐻 = 1.55 for the tanhKang base system. ( **B** ) Same as ( **A** ) but with 𝜎𝑖 = 0.002. 

_Academia Neuroscience and Brain Research_ 

18 

10.20935/AcadNeurosci8395 

2026, Vol 2 

## **8. Noisy cycle size** 

It is clear from the figures and discussion in Section 6 that the sizes of the noisy cycles change as a function of 𝑆(𝜏). We estimated the noisy cycle size as follows. Because each variable in the two-dimensional fast system oscillates periodically, albeit noisily, we estimated the amplitude of the analytic signal, or ‘Gabor amplitude’, from the Hilbert transform [26, 67] on the sample paths of the oscillating variables, computed separately for each component variable, 𝑋1, 𝑋2. In our example displayed in **Figure 11A** , we simulated the tanhKang model with Δ𝑡= 0.000005, Δ𝜏= 0.001, 𝜖= 0.0008, and 𝑆<sup>0</sup> = 1.1. We averaged the Gabor amplitude of 𝑉𝐸 over each set of 1000 𝑡-time-points to obtain a mean Gabor amplitude for each mean value of 𝑆𝐸𝐸 over that same interval of slow time. These values are the data points displayed in **Figure 11B–D** . 



**Figure 11.** Simulation of noisy (𝜎𝑖 = 0.002) tanhKang model **Equation (5)** with fast time step Δ𝑡= 0.000005 s, slow-time step Δ𝜏= 0.001, bifurcation step size 𝜖= 0.0008, and initial bifurcation parameter value 𝑆<sup>0</sup> = 1.1. ( **A** ) Plot of excitatory state variable 𝑉𝐸 sample path versus changing bifurcation parameter 𝑆(𝜏); inhibitory state variable 𝑉𝐼 is highly similar. Note the absence of limit cycles for bifurcation parameter 𝑆𝐸𝐸 > 𝑆𝐻 = 1.55 (dashed vertical line). ( **B** ) Plot of mean Gabor amplitudes (see text) versus mean 𝑆𝐸𝐸. ( **C** ) Plot of mean Gabor amplitudes for values of 𝑆(𝜏) <≈1.5, with fit of linear model. ( **D** ) Plot of mean Gabor amplitudes for values of 𝑆(𝜏) >≈1.5, with fit of linear model. Vertical dashed lines in ( **A** , **B** ) indicate location of the Hopf point. Data points are coloured differently in ( **B** ) and ( **C** , **D** ) for visibility. Blues lines in ( **C** , **D** ) display linear fit. 

_Academia Neuroscience and Brain Research_ 

19 

10.20935/AcadNeurosci8395 

2026, Vol 2 

There are several features to note in **Figure 11** . By choice of initial values (𝑉𝐸<sup>0, 𝑉</sup> 𝐼<sup>0, 𝑆0),wehavearrangedthat</sup> the delay in **Figure 11A** is so long that limit cycles do not appear in the deterministic solutions, and we can get a good look at the sizes of the quasi-cycles and the noisy-delay-cycles around the Hopf point, 𝑆𝐻 = 1.55. This simulation was begun at 𝑆<sup>0</sup> = 𝑆𝐸𝐸 = 1.1. We fitted adjoining lines to two segments of the data, given the obvious elbow and the fact that it occurs at around the Hopf point for this model where quasi-cycles change to noisy-delay-cycles. **Figure 11C,D** display the resulting two linear fits. The fit for the quasi-cycles, for mean 𝑆𝐸𝐸 < 1.5, is poor (𝑅<sup>2</sup> = 0.2574), mostly because the wider upward spread of Gabor amplitudes near 𝑆𝐸𝐸 = 1.5 pulls the fitted line to a larger slope. The slope of the line, 0.2032, is about 1/7 of the slope of the fitted line for the Gabor sizes of the noisy-delay-cycles for 𝑆𝐸𝐸 > 1.5, at 1.512. For these values of mean 𝑆𝐸𝐸, the fit is much better, 𝑅<sup>2</sup> = 0.8548. Notice also that the Gabor amplitudes are particularly variable around the approximate Hopf point. We would expect this from the analysis in [64] as the quantity 𝜎/√𝜆 grows as 𝜆 approaches 0. Indeed, **Figure 11B** indicates that one might discern an approximate 𝑆𝐻 from data via Gabor amplitudes, at least in the case of large delay, whereas doing so from **Figure 11A** would be more difficult. 

Theoretically, it is known that for 𝑆< 𝑆𝐻 the sizes of the quasi-cycles grow with (𝜎𝑖/√−𝜆)‖ℚ‖ under certain conditions [64]. Here, 𝜎𝑖 is the noise standard deviation, ℚ is a normalizing matrix, and 𝜆≈(𝑆𝐸𝐸 −𝑆𝐻) < 0. From the way in which noisy-delay-cycles grow in size with increasing values of the bifurcation parameter, however, it would seem that their sizes must be related to the sizes of the deterministic base system limit cycles that would occur for those values of the bifurcation parameter. We tested this conjecture by computing the relationship between a set of noisy-delay-cycle sizes for the tanhKang model related to the scenario in **Figure 11** , and a set of base system limit cycle sizes with the bifurcation parameter fixed at the same values as those of the moving bifurcation parameter, 1.0 ≤𝑆𝐸𝐸 ≤1.9. Because we wished to compare noisy-delay-cycle sizes with base limit cycle sizes for precise values of 𝑆𝐸𝐸, we used a different approach to generate noisy-delay-cycles. We adjusted 𝑆𝐸𝐸 in small increments every 1000 𝑡-time points, and averaged Gabor amplitudes over each interval of 1000 𝑡-time points. This gives comparable results to those obtained by solving the ODE for 𝑆(𝜏), including inducing a bifurcation delay, except that the jumps in 𝑆(𝜏) are larger and slower, and the nominal value of 𝑆𝐸𝐸 remains the same for 1000 𝑡-time points, so the noisy-delay-cycles all refer to a single value of 𝑆𝐸𝐸. Mindful of the relationship between noise and limit cycle sizes, we did this for several noise levels. The results in **Figure 12A,B** show that there is indeed such a relationship, including its dependence on the noise level. For large noise (𝜎= 0.01) the sizes of the noisy-delay-cycles are substantially larger than the base system limit cycles, and increase with the value of 𝑆𝐸𝐸 at a slower rate. On the other hand, for moderate (𝜎𝑖 = 0.002) and small (𝜎𝑖 = 0.0001) noise, the average noisy-delay-cycle sizes are virtually identical to the base system limit cycle sizes except for 1.55 < 𝑆𝐸𝐸 < 1.6, which is near the Hopf point. Indeed, the stochastic path with small noise in **Figure 12A** closely resembles the deterministic path of the tanhKang system when the slow–fast simulation is begun near the Hopf point, as on the right side of **Figure 4C** . Recall that all of the noisy-delay-cycle results are based on stochastic paths during the delay period given the very small initial value of the bifurcation parameter with 𝕏≈𝒪1. 

_Academia Neuroscience and Brain Research_ 

20 

10.20935/AcadNeurosci8395 

2026, Vol 2 



<!-- Start of picture text -->
A<br>1<br>0.9<br>0.8<br>0.7<br>0.6<br>VE<br>0.5<br>0.4<br>0.3<br>0.2<br>0.1 VE1-det-base sigma0.01 sigma0.002 sigma0.0001<br>0<br>1.5 1.55 1.6 1.65 1.7 1.75 1.8 1.85 1.9 1.95<br>SEE value<br>(s)<br>1<br>0.9 B<br>0.8<br>0.7<br>0.6<br>0.5<br>0.4<br>0.3<br>0.2<br>0.1 VE1-det-baseVE base sigma0.01!=0.01 sigma0.002!=0.002 sigma0.0001!=0.0001<br>0<br>1.5 1.55 1.6 1.65 1.7 1.75 1.8 1.85 1.9 1.95<br>SEE valueSEE<br>Mean Gabor amplitude<br>Mean Gabor amplitude<br><!-- End of picture text -->

**Figure 12.** Dependence of amplitude of noisy-delay-cycles on noise 𝜎 and bifurcation parameter 𝑆. Simulation of noisy tanhKang model **Equation (5)** with fast time step Δ𝑡= 0.00005 s, slow-time step Δ𝜏= 0.001, bifurcation parameter step size 𝜖= 0.0008, initial value of bifurcation parameter 𝑆<sup>0</sup> = 1.0, and range of bifurcation parameter 1.0 ≤𝑆𝐸𝐸 ≤1.9. ( **A** ) Plot of deterministic and noisy excitatory state variable 𝑉𝐸 sample paths with slowly increasing bifurcation parameter; inhibitory state variable 𝑉𝐼 is highly similar. Note the absence of limit cycles. In this plot, noise 𝜎𝑖 = 0.0001. ( **B** ) Plot of mean Gabor amplitudes over 100 instantiations (see text) of 𝑉𝐸 versus 𝑆𝐸𝐸 for each of three noise levels and for the deterministic base system. Base system values are the mean Gabor amplitude over 1 M time points for single runs with fixed bifurcation parameter values of 𝑆𝐸𝐸. 

## **9. Decreasing bifurcation parameter** 

It is understood from various analyses (e.g., [55]) that if the bifurcation parameter in a deterministic dynamical system with a supercritical Hopf bifurcation, such as our examples with 𝜎𝑖 = 0, is slowly decreasing in value, causing 𝜆(𝜏) to decrease from 𝜆(𝜏) > 0 to 𝜆(𝜏) < 0, then stable limit cycles persist, while decreasing in amplitude, until the 𝜆(𝜏) = 0 point is crossed, at which time there is an exponential descent of the persisting limit cycle solutions toward a stable fixed point. There is no delay in this case. However, it is not known what effect noise would have on this process. **Figure 13A** shows an example for the slow–fast tanhKang model of a slowly descending bifurcation parameter value both for the deterministic case and for the noisy case with 

_Academia Neuroscience and Brain Research_ 

21 

10.20935/AcadNeurosci8395 

2026, Vol 2 

𝜎𝑖 = 0.002. In the noisy case there is a smooth transition from noisy limit cycles above the point where 𝜆(𝜏) = 0 to quasi-cycles below that point. There is no apparent delay in the transition, and the quasi-cycle and noisy limit cycle amplitudes are highly similar to the noisy-delay-cycle and noisy limit cycle amplitudes for the case where the bifurcation parameter is slowly increasing in value ( **Figure 13B** ; cf. **Figure 11B** ). 



**Figure 13.** Dependence of noisy limit cycle amplitude on descending value of 𝑆(𝜏). Simulation of noisy slow–fast tanhKang model **Equation (5)** with fast time step Δ𝑡= 0.000005 s, slow-time step Δ𝜏= 0.001, bifurcation step size 𝜖= −0.0008, and initial bifurcation parameter value 𝑆<sup>0</sup> = 1.9, for bifurcation parameter 𝑆𝐸𝐸 _descending_ in value, bifurcation parameter range 1.9 ≥𝑆𝐸𝐸 ≥1.1. ( **A** ) Plot of deterministic (blue curve) and noisy (green curve) excitatory state variable 𝑉𝐸 sample path with changing bifurcation parameter; inhibitory state variable 𝑉𝐼 is highly similar. Dashed vertical line indicates the location of the Hopf point. In this plot, noise 𝜎𝑖 = 0.002 and initial values of state variables 𝑉𝐸<sup>0= 𝑉</sup> 𝐼<sup>0= 0.1. (</sup><sup>**B**) Plot of mean Gabor amplitudes (blue circles) of noisy cycles (limit or quasi-)</sup> (see text) of 𝑉𝐸 versus mean 𝑆𝐸𝐸. Each point represents mean Gabor amplitudes over 1000 𝑡-time points at each value of mean 𝑆𝐸𝐸 over that interval. 

## **10. Power spectral densities** 

It might seem that a limitation of the present study is that the Gaussian noise we added to our models is perhaps not the most characteristic of brain noise. The power spectral density (psd) of Gaussian (white) noise does not change with frequency, whereas that of brain noise usually decreases with increasing frequency. Indeed, an intriguing aspect of real brains is the fact that they display 1/𝑓<sup>𝛼</sup> -like noise spectra at both large (EEG, MEG) and small (single-unit, intracranial recordings) scales, e.g., [68–71]. This type of noise has been said to be related to optimal brain function, and changes with age [72] and with some brain disorders [73]. 

Quite a few studies have indicated that the psd of the brain noise closely either resembles a Lorentzian with one or more ‘bumps’, or a bumpy 1/𝑓<sup>𝛼</sup> distribution with 0 < 𝛼≤3, e.g., [68]. Also, Lorentzians are the psds of Ornstein–Uhlenbeck (OU) or AR1 processes [74]. In log–log plots, Lorentzians are flat at lower frequencies and, after an inflection point (or bump) that depends on the parameters of the process, descend linearly with frequency, and with a slope of approximately −2, although steeper slopes are possible. A theorem in [64] shows that the processes represented in **Figure 6A** , **Figure 7A** , **Figure 8A** , and **Figure 9A** are all approximated by the product of a rotation and an OU process. Thus, we might expect that the psds of the models we have studied here would resemble Lorentzians, with a bump (or peak) at some frequency related to the frequency of the 

_Academia Neuroscience and Brain Research_ 

22 

10.20935/AcadNeurosci8395 

2026, Vol 2 

oscillation (rotation). Indeed, there is an analytic derivation available for the psd of the Stuart–Landau model and it is a Lorentzian, 𝑆(𝑓) = 𝜎<sup>2</sup> /(2𝜋𝑓−𝜔0<sup>2</sup> ) + 𝑎<sup>2</sup> ), with a bump appearing at 𝜔0, the nominal frequency of oscillation in the model [75]. In fact, as expected, all of the models studied here indeed do exhibit Lorentzian psds with bumps at the inflection point that are associated with the frequency (rotation) of quasi-cycles. This is shown from time series of the excitatory variable (e.g., 𝑋1) of each model in **Figure 14** . Moreover, as shown in [74], the sum of several Lorentzians with different inflection points is 1/𝑓<sup>𝛼</sup> -like for a large range of possible values of 𝛼. Adding the outputs of several copies of, say, the tanhKang model, with different or changing parameter values, should result in a 1/𝑓<sup>𝛼</sup> -like psd, with bumps, that would model the psd of recordings of noisy brain activity. Thus, the models we studied here have the potential to illuminate additional aspects of brain function [76]. 



<!-- Start of picture text -->
A B<br>C D<br><!-- End of picture text -->

**Figure 14.** Power spectral density plots from time series of the excitatory variable (e.g., 𝑋1) for each of our four models. Note that the frequency of the peak (or bump) for these models depends on other parameters in addition to the bifurcation parameter. We have not attempted to adjust these parameters to equalize the frequencies of the peaks. ( **A** ) Stuart–Landau model **Equation (2)** ; bifurcation parameter value 𝑎= −1.5, rotation parameter 𝜔= 17.133, noise 𝜎𝑖 = 0.0002, and fast time step Δ𝑡= 0.005 s. ( **B** ) Wilson–Cowan model **Equation (3)** ; bifurcation parameter value 𝑆𝐸𝐸 = 23, 𝜎𝑖 = 0.0002, and Δ𝑡= 0.005 s. ( **C** ) tanhKang model **Equation (5)** ; 𝑆𝐸𝐸 = 1.5, 𝜎𝑖 = 0.002, and Δ𝑡= 0.00005 s. ( **D** ) FitzHugh–Nagumo model **Equation (7)** ; bifurcation parameter value 𝐼= 0.03, 𝜎𝑖 = 0.0002, and Δ𝑡= 0.005 s. Black lines in each plot represent the slope, −2, of the steeply descending part of the power spectral density. 

_Academia Neuroscience and Brain Research_ 

23 

10.20935/AcadNeurosci8395 

2026, Vol 2 

## **11. Discussion** 

### **11.1. Relationship to other work** 

In this paper, among other things, we have studied and clarified the relationship between (1) the study [64] of quasi-cycles, which are noise-induced cycles from otherwise damped oscillations toward a stable fixed point, and (2) the noisy limit cycles themselves. The quasi-cycles are shown in [64] to be, in distribution, the product of a rotation and an Ornstein–Uhlenbeck process around the fixed point. We argued that the approximation in [64] extends to the neighbourhood to the ‘right’ of the Hopf point. 

Other works studying the role of noise in destroying delays in Hopf bifurcations are [24] for FitzHugh–Nagumo bursters, and [23] for more general bursters. Both [24] and [23] are about subcritical Hopf bifurcations where there is a similar phenomenon to that in the supercritical case studied here. 

The delay phenomenon has been studied, in both deterministic and stochastic settings, by a variety of authors using various approaches, such as the WKB approximation (e.g., [36, 37]) and a path approach (e.g., [27, 55]) on slow–fast dynamical systems. Both approaches address some of the results illustrated here for certain neural models. In particular, Baer and Gaekel [37] showed that different ways of changing the bifurcation parameter, e.g., acceleration versus deceleration, increase or decrease the delay period respectively. This is expected because acceleration of the parameter change rate would result in a smaller value of 𝕏 just before the Hopf point is crossed, and thus a longer delay. Deceleration, in contrast, would result in a larger value of 𝕏, and thus a shorter delay period. 

The early motivation of the work of Berglund and Gentz was about certain questions in stochastic neural path dynamics, similar to ours. One avenue of further work on our group of models would be to continue in the vein of Chapter 5 of [27] to study properties of quasi-cycles and noisy-delay-cycles or limit cycles appearing near Hopf points. A different approach would be to extend stochastic approximation theory arguments like those in [64, 77], but now for slow–fast stochastic models **Equations (10)** and **(11)** . Finally, the stochastic averaging approach of Powanwe and Longtin [26] could be extended to our group of slow–fast systems. An important hint to the relation of the noisy-delay-cycles in the (deterministic) delay period to the limit cycles that would otherwise appear (without delay or noise) is the fact we have demonstrated here that the amplitudes of these noisy-delay-cycles are simply related to those of the limit cycles that would otherwise appear in the base system (without delay or noise). 

### **11.2. Limitations and future directions** 

We explored the effects of noise on the dynamics of our model class using simulations. We have found in the mathematical literature proofs that certain aspects of our conclusions are correct. It would be preferable, however, to have found theorems regarding, particularly, the amplitudes of noisy-delay-cycles during the delay period in the slow–fast model. The book by Berglund and Gentz [27] presents a formal analysis of a very general slow–fast model in the parametric neighbourhood of a Hopf point. They focus on how long solutions to the deterministic slow–fast system remain near what they call the ‘frozen’ solution, which we call the base system solutions, for values of 𝜆< 0. They do not, however, consider the magnitudes of either quasi-cycles below the Hopf point or noisy-delay-cycles in the delay period. 

_Academia Neuroscience and Brain Research_ 

24 

10.20935/AcadNeurosci8395 

2026, Vol 2 

We can conclude from our results that it may be difficult to distinguish, from data, between a noisy fixed point and a (small) noisy delay or limit cycle if any of them occur in connection with a Hopf bifurcation. We used a slow–fast system where a slowly varying parameter increased across a Hopf value. Probably equally common in real brains is a decreasing bifurcation parameter value, i.e., a slowly decreasing synaptic efficacy. An exploratory example indicated that in our model class there is a smooth transition across the Hopf point in this case, from noisy limit cycles to quasi-cycles; in fact, most theoretical analyses consider only increasing parameter values (but cf. [37]). 

We have set the stage for an effort to relate these models more firmly and in more detail to real brains, especially regarding expected noise levels, and to explore further their relationship to the various spiking neuron models. This should be fairly easy for models such as the FitzHugh–Nagumo model, which is a simplification of the Hodgkin–Huxley spiking model. This has been done to some extent for the Wilson–Cowan model that, in addition to being derived from ideas about neural spiking, has been shown to summarize a range of properties of a spiking model, including sparse firing and both quasi-cycles and noisy limit cycles [42]. Some progress has been made by Ermentrout [78] in reducing conductance-based models with ‘slow synapses’ to firing rate models. His approach is related to the slow–fast systems we study here. 

In order to apply our results, further study is needed of how synaptic efficacy changes in real systems and how these changes affect the dynamics of systems. We mentioned earlier several studies of relatively fast-changing synapses [30–35]. But synapses change over many time scales, from hundreds of milliseconds to minutes or even hours or days, and in both directions, as a function of spike-timing dependence and repeated stimulation. Given that the dynamics of our model systems change with the values of bifurcation parameters, which can depend on synaptic efficacies as in the tanhKang and Wilson–Cowan examples, and the likelihood of ‘slow’ changes in those efficacies, it is important to understand in detail the ways in which changing synaptic efficacies affect modelled Hopf points in the brain. 

The four neural activity models we have studied are roughly equivalent when used as neural mass models. But the models are, of course, differently parametrized. This enables a great deal of modelling versatility. At the same time it poses the challenge of understanding how the various models are related with respect to their parameterizations. Both the tanhKang and Wilson–Cowan models have synaptic efficacies as parameters, whereas neither the Stuart–Landau nor the FitzHugh-Nagumo model uses these parameters. In contrast, the Stuart–Landau neuron model has an oscillation frequency parameter, and the FitzHugh–Nagumo model has a current input parameter (which acts as its bifurcation parameter). This means that a more nuanced application of the models is possible. For example, the Stuart–Landau model was used by Sanz Perl and colleagues in developing a ‘whole-brain Hopf model’ for application to fMRI data [44, 46, 75, 79]. This is convenient because the single frequency parameter, which is separate from the bifurcation parameter, can be adjusted easily to allow computation of synchronization indices at any desired frequencies, especially at the low frequencies in fMRI data. Such an application would be possible using any of the other models, although more awkward because the oscillation frequency in those models depends on several, interacting, parameter values. In contrast, applications targeting effects of synaptic efficacy changes on oscillation frequencies would be more easily and directly implemented in models that include synaptic efficacies as parameters, such as the tanhKang and Wilson–Cowan models. Models like the Wilson–Cowan and FitzHugh–Nagumo, which contain parameters relevant to neural spiking, would be more appropriate for studying the relationship between spiking and oscillations. Finally, a number of recent articles suggest that brain dynamics should be viewed as a neural field structured as a weighted connectome, together with dynamics at the nodes modelled as a Hopf-type system, often taken to be a Stuart–Landau system [44, 46, 79, 80]. Here, we have shown in detail that other, perhaps more convenient, 

_Academia Neuroscience and Brain Research_ 

25 

10.20935/AcadNeurosci8395 

2026, Vol 2 

Hopf-type systems could well be used instead. Thus, depending on the context, one or all of the models we studied here might yield the desired insights. 

## **12. Conclusions** 

We have been concerned with characterizing the dynamics of several models of neural activity that display Hopf bifurcations. This is because these models generate oscillations, which are arguably important in a variety of neural functions. We began by first reviewing the properties of deterministic dynamical systems with Hopf bifurcations that modulate the transition from stable fixed points into oscillatory regimes. To complete the picture we also described ‘base system’ dynamics, in which values of all parameters of the system are fixed, including that of the bifurcation parameter, and thus the value of 𝜆, the real part of the eigenvalues of the Jacobian of the model, and the resulting dynamics, are also uniquely determined. 

We explored models of neural activity, all of which display supercritical Hopf bifurcations in their deterministic form, and thus can generate either winding in toward a fixed point or winding out toward a limit cycle and oscillations. Which dynamics is evident depends on the eigenvalues of the Jacobian matrix, which in turn depend on the values of the model parameters, in particular that of a designated bifurcation parameter. These models include several popular models of neural activity, including the Wilson–Cowan model, the FitzHugh–Nagumo model, the Stuart–Landau model, and also a new model, called the tanhKang model. Using simulations we demonstrated the base system deterministic dynamics for these models. 

We then introduced the two-time, slow–fast, version of our models, in which the bifurcation parameter, instead of being fixed, changes on a time scale slower than that of the other system variables. Using simulations, we demonstrated the effects of the slowly changing bifurcation parameter on the deterministic dynamics, in particular that all of our models displayed delayed bifurcation relative to the Hopf bifurcation point observed in the base system dynamics. We showed that the expected path change from winding in to winding out that should occur at the Hopf point indeed does occur there in the slow–fast system. Moreover, we showed that the delay depends on the values of state variables that are reached just before the Hopf point is crossed, regardless of how those values are reached, either by a prolonged period of winding in or by adjusting the starting values of the state variables. We also argued, and demonstrated in an example, that approaching the Hopf point from ‘above,’ that is with initial 𝜆(𝜏) > 0 and decreasing with 𝜏-time, did _not_ give rise to a delay in the collapse of limit cycles toward the fixed point. We argued that our path approach enriched our understanding of the phenomenon of delayed bifurcation. 

We displayed, using simulations, the effect of noise added to the variables on the dynamics of both base system and slow–fast system models. First, adding noise to base system models with 𝜆< 0 results in quasi-cycles, whereas adding noise when 𝜆> 0 results in noisy limit cycles. Second, adding noise to a slow–fast model during the slow change in the bifurcation parameter across the Hopf point eliminates the apparent delay, as the noisy cycles change from quasi-cycles to what we have named noisy-delay-cycles near the base system Hopf point, and then finally to noisy limit cycles at what, in the deterministic system, would be the ‘jump’ point after a delay. 

We showed, using simulations, that the amplitudes of quasi-cycles, noisy-delay-cycles, and noisy limit cycles after delay change with 𝜆 as |𝜆| moves toward 0, and appear to be continuous as S moves across the Hopf point. The fact that the slope of cycle size versus 𝜆 changes at or near the Hopf point may allow identification of that point in experimental data. We showed that the sizes of noisy-delay-cycles during the delay period approximate those of deterministic base system limit cycles for the same bifurcation parameter values until 

_Academia Neuroscience and Brain Research_ 

26 

10.20935/AcadNeurosci8395 

2026, Vol 2 

the noise becomes quite large. We also considered the effects of a noisy bifurcation parameter, showing that it caused similar stochastic dynamics even when the remainder of the model was deterministic. 

As a general conclusion, we offer the following: given the similarities of the dynamics of these models under moderate noise, which erases bifurcation delay and causes quasi-cycles to merge smoothly with noisy-delaycycles and then with noisy limit cycles, there is little reason to favour one model over another when studying the behaviour of large groups of neurons, i.e., when used as neural mass models. For example, when simulating brain area interactions, any of the models could be used to similar effect. 

## **Funding** 

This research was sponsored by the Natural Sciences and Engineering Research Council of Canada (NSERC) under grant number F19-05283. 

## **Author contributions** 

Conceptualization, P.E.G. and L.M.W.; methodology, P.E.G. and L.M.W.; software, L.M.W.; validation, P.E.G. and L.M.W.; formal analysis, P.E.G. and L.M.W.; investigation, L.M.W.; resources, L.M.W.; data curation, L.M.W.; writing—original draft preparation, P.E.G. and L.M.W.; writing—review and editing, P.E.G. and L.M.W.; visualization, L.M.W.; supervision, P.E.G. and L.M.W.; project administration, P.E.G. and L.M.W.; funding acquisition, L.M.W. All authors have read and agreed to the published version of the manuscript. 

## **Conflict of interest** 

The authors declare that they have no competing interests, and that the funding sponsors played no role in the study’s conception, design, execution, or interpretation, or with the writing of this manuscript. 

## **Data availability statement** 

The computer code used in this study is publicly available at https://github.com/lward77/Hopf. 

## **Publisher’s note** 

Academia.edu Journals stays neutral regarding jurisdictional claims in published maps and institutional affiliations. All claims expressed in this article are solely those of the authors and do not necessarily represent those of their affiliated organizations, or those of the publisher, the editors, and the reviewers. Any product that may be evaluated in this article, or claim that may be made by its manufacturer, is not guaranteed or endorsed by the publisher. 

## **Copyright** 

© 2026 copyright by the authors. This article is an open access article distributed under the terms and conditions of the Creative Commons Attribution (CC BY) license. 

_Academia Neuroscience and Brain Research_ 

27 

10.20935/AcadNeurosci8395 

2026, Vol 2 

## **References** 

1. Varela F, Lachaux JP, Rodriguez E, Martinerie J. The brainweb: phase synchronization and large-scale integration. Nat Rev Neurosci. 2001; 2 (4): 229–39. doi: 10.1038/35067550 

2. Grabowska MJ, Jeans R, Steeves J, van Swinderen B. Oscillations in the central brain of _Drosophila_ are phase locked to attended visual features. Proc Natl Acad Sci USA. 2020; 117 (47): 29925–36. doi: 10.1073/pnas.2010749117 

3. Hatori S, Yamaguchi ST, Kobayashi R, Okamoto K, Zhou Z, Kotake KT, et al. Sleep homeostasis in lizards and the role of the cortex. Proc Natl Acad Sci USA. 2025; 122 (16): e2415929122. doi: 10.1073/pnas.2415929122 

4. Blanco I, Caccavano A, Wu J-Y, Vicini S, Glasgow E, Conant K. Coupling of sharp wave events between zebrafish hippocampal and amygdala homologs. J Neurosci. 2024; 44 (17): e1467232024. doi: 10.1523/JNEUROSCI.1467-23.2024 

5. Whyte-Fagundes P, Marafiga JR, Zhu B, Baraban SC. Zebrafish models of developmental epileptic encephalopathy accurately reflect clinical electrographic biomarkers. Epilepsia. 2025; 67 (2): 923–33. doi: 10.1111/epi.18681 

6. Hoffman SJ, Dotson NM, Lima V, Gray CM. The primate cortical LFP exhibits multiple spectral and temporal gradients and widespread task dependence during visual short-term memory. J Neurophysiol. 2024; 132 (1): 206–25. doi: 10.1152/jn.00264.2023 

7. Rolls ET, Treves A. The neuronal encoding of information in the brain. Prog Neurobiol. 2011; 95 (3): 448–90. doi: 10.1016/j.pneurobio.2011.08.002 

8. Fries P. Rhythms for cognition: communication through coherence. Neuron. 2015; 88 (1): 220–35. doi: 10.1016/j.neuron.2015.09.034 

9. Quax S, Jensen O, Tiesinga P. Top-down control of cortical gamma-band communication via pulvinar induced phase shifts in the alpha rhythm. PLoS Comput Biol. 2017; 13 (5): e1005519. doi: 10.1371/journal.pcbi.1005519 

10. Schneider M, Broggini AC, Dann B, Tzanou A, Uran C, Sheshadri S, et al. A mechanism for inter-areal coherence through communication based on connectivity and oscillatory power. Neuron. 2021; 109 (24): 4050–67. doi: 10.1016/j.neuron.2021.09.037 

11. Greenwood PE, Ward LM. Attentional selection and communication through coherence: scope and limitations. PLoS Comput Biol. 2024; 20 (8): e1011431. doi: 10.1371/journal.pcbi.1011431 

12. Drebitz E, Rausch L-P, Kreiter AK. Gamma-band synchronization between neurons in the visual cortex is causal for effective information processing and behavior. Nat Commun. 2025; 16: 7380. doi: 10.1038/s41467025-62732-8 

13. Ward LM. Synchronous neural oscillations and cognitive processes. Trends Cog Sci. 2003; 7 (12): 553–9. doi: 10.1016/j.tics.2003.10.012 

14. Buszaki G, Draguhn A. Neuronal oscillations in cortical networks. Science. 2004; 304 (5679): 1926–9. doi: 10.1126/science.1099745 

15. Buzsaki G, Vöröslakos M. Brain rhythms have come of age. Neuron. 2023; 111 (7): 922–6. doi: 10.1016/j.neuron.2023.03.018 

16. Singer W. Neuronal oscillations: unavoidable and useful? Euro J Neurosci. 2018; 48 (7): 2389–98. doi: 10.1111/ejn.13796 

17. Donoghue T, Schaworonkow N, Voytek B. Methodological considerations for studying neural oscillations. Euro J Neurosci. 2022; 55 (11–2): 3502–27. doi: 10.1111/ejn.15361 

18. Guckenheimer J, Holmes P. Nonlinear oscillations, dynamical systems and bifurcations of vector fields. New York, NY, USA: Springer; 1983. 

_Academia Neuroscience and Brain Research_ 

28 

10.20935/AcadNeurosci8395 

2026, Vol 2 

19. Izhikevich EM. Dynamical systems in neuroscience: the geometry of excitability and bursting. Cambridge, MA, USA: The MIT Press; 2007. 

20. Greenwood PE, McDonnell MD, Ward LM. Dynamics of gamma bursts in local field potentials. Neural Comput. 2015; 27: 74–103. doi: 10.1162/NECO_a_00688 

21. Coombes S, Wedgwood KCA. Neurodynamics: an applied mathematics perspective. Cham, Switzerland: Springer; 2023. 

22. Hale J, Koçak H. Dynamics and bifurcations. New York, NY, USA: Springer; 1991. 

23. Su J, Rubin J, Terman D. Effects of noise on elliptic bursters. Nonlinearity. 2004; 17 (1): 133. doi: 10.1088/09517715/17/1/009 

24. Kuske R, Baer SM. Asymptotic analysis of noise sensitivity in a neuronal burster. Bull Math Biol. 2002; 64 (3): 447–81. doi: 10.1006/bulm.2002.0279 

25. Berglund N, Gentz B. Pathwise description of dynamic pitchfork bifurcations with additive noise. Probab Theory Relat Fields. 2002; 122 (3): 341–88. doi: 10.1007/s004400100174 

26. Powanwe AS, Longtin A. Amplitude-phase description of stochastic neural oscillators across the Hopf bifurcation. Phys Rev Res. 2021; 3: 033040. doi: 10.1103/PhysRevResearch.3.033040 

27. Berglund N, Gentz B. Noise-induced phenomena in slow-fast dynamical systems: a sample-paths approach. London, UK: Springer; 2006. 

28. Kuehn C. A mathematical framework for critical transitions: bifurcations, fast-slow systems and stochastic dynamics. Phys D. 2011; 240 (12): 1020–35. doi: 10.1016/j.physd.2011.02.012 

29. Pérez-Cervera A, Gutkin B, Thomas PJ, Lindner B. A universal description of stochastic oscillators. Proc Natl Acad Sci USA. 2023; 120 (29): e2303222120. doi: 10.1073/pnas.2303222120 

30. Markram H, Lubke J, Frotscher M, Sakman B. Regulation of synaptic efficacy by coincidence of postsynaptic APs and EPSPs. Science. 1997; 275 (5297): 213–5. doi: 10.1126/science.275.5297.213 

31. Zucker RS, Regehr WG. Short-term synaptic plasticity. Ann Rev Physiol. 2002; 64: 355–405. doi: 10.1146/annurev.physiol.64.092501.114547 

32. Campagnola L, Seeman SC, Chartrand T, Kim L, Hoggarth A, Gamlin C, et al. Local connectivity and synaptic dynamics in mouse and human neocortex. Science. 2022; 375 (6585): eabj5861. doi: 10.1126/science.abj5861 

33. Lin KH, Taschenberger H, Neher E. A sequential two-step priming scheme reproduces diversity in synaptic strength and short-term plasticity. Proc Natl Acad Sci USA. 2022; 119 (34): e2207987119. doi: 10.1073/pnas.2207987119 

34. Neher E. Interpretation of presynaptic phenotypes of synaptic plasticity in terms of a two-step priming process. J Gen Physiol. 2024; 156 (1): e202313454. doi: 10.1085/jgp.202313454 

35. Yu Q, Tsodyks M, Sompolinsky H, Schmitz D, Gütig R. Interactions between long- and short-term synaptic plasticity transform temporal neural representations into spatial. Proc Natl Acad Sci USA. 2025; 122 (47): e2426290122. doi: 10.1073/pnas.2426290122 

36. Baer SM, Erneux T, Rinzel J. The slow passage through a Hopf bifurcation: delay, memory effects, and resonance. SIAM J Appl Math. 1989; 49 (1): 55–71. doi: 10.1137/0149003 

37. Baer SM, Gaekel EM. Slow acceleration and deacceleration through a Hopf bifurcation: power ramps, target nucleation, and elliptic bursting. Phys Rev E. 2008; 78 (3): 036205. doi: 10.1103/PhysRevE.78.036205 

38. Bilinsky LM, Baer SM. Slow passage through a Hopf bifurcation in excitable nerve cables: spatial delays and spatial memory effects. Bull Math Biol. 2018; 80 (1): 130–50. doi: 10.1007/s11538-017-0366-2 

39. Kuznetsov YA. Andronov-Hopf bifurcation. Scholarpedia. 2006; 1 (10): 1858. doi: 10.4249/scholarpedia.1858 

40. Castaldo F, de Palma Aristides R, Clusella P, Garcia-Ojalvo J, Ruffini G. Rosetta stone of neural mass models. Phys Rep. 2026; 189: 1–49. doi: 10.1016/j.physrep.2026.05.004 

_Academia Neuroscience and Brain Research_ 

29 

10.20935/AcadNeurosci8395 

2026, Vol 2 

41. Su J. Delayed oscillation phenomena in the FitzHugh nagumo equation. J Differ Eq. 1993; 105 (1): 180–215. doi: 10.1006/jdeq.1993.1087 

42. Wallace E, Benayoun M, van Drongelen W, Cowan JD. Emergent oscillations in networks of stochastic spiking neurons. PLoS ONE. 2011; 6 (5): e14804. doi: 10.1371/journal.pone.0014804 

43. Su J. The phenomenon of delayed bifurcation and its analyses. In: Jones CKRT, Khibnik A, editors. Multipletime-scale dynamical systems. New York, NY, USA: Springer; 2001. p. 203–14. 

44. Sanz Perl Y, Zamora-Lopez G, Montbrió E, Monge-Asensio M, Vohryzek J, Fittipaldi S, et al. The impact of regional heterogeneity in whole-brain dynamics in the presence of oscillations. Network Neurosci. 2023; 7 (2): 632–60. doi: 10.1162/netn_a_00299 

45. Ciesielski K. The Poincaré—Bendixson theorem: from Poincaré to the XXIst century. Cent Eur J Math. 2012; 10 (6): 2110–28. doi: 10.2478/s11533-012-0110-y 

46. Dagnino PC, Escrichs A, López-González A, Gosseries O, Annen J, Sanz Perl Y, et al. Re-awakening the brain: forcing transitions in disorders of consciousness by external in silico perturbation. PLoS Comput Biol. 2024; 20 (5): e1011350. doi: 10.1371/journal.pcbi.1011350 

47. Wilson HR, Cowan JD. Excitatory and inhibitory interactions in localized populations of model neurons. Biophys J. 1972; 12 (1): 1–24. doi: 10.1016/S0006-3495(72)86068-5 

48. Kang K, Shelley M, Henrie JA, Shapley R. LFP spectral peaks in V1 cortex: network resonance and corticocortical feedback. J Comput Neurosci. 2010; 29 (3): 495–507. doi: 10.1007/s10827-009-0190-2 

49. Sehgal S, Foulkes AJ. Numerical analysis of subcritical Hopf bifurcations in the two-dimensional FitzHughNagumo model. Phys Rev E. 2020; 102 (1): 012212. doi: 10.1103/PhysRevE.102.012212 

50. Amari S. A method of statistical neurodynamics. Kybernetik. 1974; 14 (4): 201–15. doi: 10.1007/BF00274806 

51. Cooray GK, Rosch RE, Friston KJ. Global dynamics of neural mass models. PLoS Comput Biol. 2023; 19 (2): e1010915. doi: 10.1371/journal.pcbi.1010915 

52. Lv J, Zou X, Li Y. Dynamical properties of a stochastic predator-prey model with functional response. J Appl Anal Comput. 2020; 10 (4): 1242–55. doi: 10.11948/20190104 

53. Zhabotinsky AM. Belousov-Zhabotinsky reaction. Scholarpedia. 2007; 2 (9): 1435. doi: 10.4249/scholarpedia.1435 

54. Field RJ, Noyes RM. Oscillations in chemical systems 4. Limit cycle behavior in a model of a real chemical reaction. J Chem Phys. 1974; 60 (5): 1877–84. doi: 10.1063/1.1681288 

55. Neishtadt AI. Persistence of stability loss for dynamical bifurcations. II. Differ Uravn 1988; 24 (2): 226–33. 

56. Jakobsson E, Guttman R. Continuous stimulation and threshold of axons: the other legacy of Kenneth Cole. In: Adelman WJ Jr, Goldman DE, editors. The biophysical approach to excitable systems. New York, NY, USA: Plenum Press; 1981. p. 197–211. 

57. Faisal AA, Selen LPJ, Wolpert DM. Noise in the nervous system. Nat Rev Neurosci. 2008; 9 (4): 292–303. doi: 10.1038/nrn2258 

58. Manwani A, Koch C. Detecting and estimating signals in noisy cable structures, I: neuronal noise sources. Neural Comp. 1999; 11 (8): 1797–829. doi: 10.1162/089976699300015972 

59. McDonnell MD, Ward LM. The benefits of noise in neural systems: bridging theory and experiment. Nat Rev Neurosci. 2011; 12 (7): 415–25. doi: 10.1038/nrn3061 

60. Destexhe A, Rudolph M, Paré D. The high-conductance state of neocortical neurons in vivo. Nat Rev Neurosci. 2003; 4 (9): 739–51. doi: 10.1038/nrn1198 

61. Lefever R, Turner JW. Sensitivity of a Hopf bifurcation to multiplicative colored noise. Phys Rev Lett. 1986; 56 (16): 1631–4. doi: 10.1103/PhysRevLett.56.1631 

_Academia Neuroscience and Brain Research_ 

30 

10.20935/AcadNeurosci8395 

2026, Vol 2 

62. Fronzoni L, Mannella R, McClintock PVE, Moss F. Postponement of Hopf bifurcations by multiplicative colored noise. Phys Rev A. 1987; 36 (2): 834–43. doi: 10.1103/PhysRevA.36.834 

63. Bressloff PC. Metastable states and quasicycles in a stochastic Wilson-Cowan model of neuronal population dynamics. Phys Rev E. 2010; 82 (5 Pt1): 051903. doi: 10.1103/PhysRevE.82.051903 

64. Baxendale PH, Greenwood PE. Sustained oscillations for density dependent Markov processes. J Math Biol. 2011; 63 (3): 433–57. doi: 10.1007/s00285-010-0376-2 

65. Amil AF, Albesa-González A, Verschure PFMJ. Theta oscillations optimize a speed- precision trade-off in phase coding neurons. PLoS Comput Biol. 2024; 20 (12): e1012628. doi: 10.1371/journal.pcbi.1012628 

66. Overwiening J, Tesler F, Guarino D, Destexhe A. A multi-scale study of thalamic state-dependent responsiveness. PLoS Comput Biol. 2024; 20 (12): e1012262. doi: 10.1371/journal.pcbi.1012262 

67. Ward LM, Doesburg SM. Synchronization analysis in EEG and MEG. In: Handy T, editor. Brain signal analysis: advances in neuroelectric and neuromagnetic methods. Cambridge, MA, USA: MIT Press; 2009. p. 171–204. 

68. Bédard C, Destexhe A. Macroscopic models of local field potentials and the apparent 1/f noise in brain activity. Biophys J. 2009; 96 (7): 2589–603. doi: 10.1016/j.bpj.2008.12.3951 

69. Milstein J, Mormann F, Fried I, Koch C. Neuronal shot noise and Brownian 1/𝑓<sup>2</sup> behavior in the local field potential. PLoS ONE. 2009; 4 (2): e4338. doi: 10.1371/journal.pone.0004338 

70. He BJ. Scale-free brain activity: past, present, and future. Trends Cogn Sci. 2014; 18 (9): 480–7. doi: 10.1016/j.tics.2014.04.003 

71. Donoghue T, Haller M, Peterson EJ, Varma P, Sebastian P, Gao R, et al. Parameterizing neural power spectra into periodic and aperiodic components. Nat Neurosci. 2020; 23: 1655–65. doi: 10.1038/s41593-020-00744-x 

72. Voytek B, Kramer MA, Case J, Lepage KQ, Tempesta ZR, Knight RT, et al. Age-related changes in 1/𝑓 neural electrophysiological noise. J Neurosci. 2015; 35 (38): 13257–65. doi: 10.1523/JNEUROSCI.2332-14.2015 

73. Donoghue T. A systematic review of aperiodic neural activity in clinical investigations. Eur J Neurosci. 2025; 62 (7): e70255. doi: 10.1111/ejn.70255 

74. Erland S, Greenwood PE, Ward LM. ‘1/𝑓<sup>𝛼</sup> noise’ is equivalent to an eigenstructure power relation. EuroPhys Let. 2011; 95 (6): 60006. doi: 10.1209/0295-5075/95/60006 

75. Ponce-Alvarez A, Deco G. The Hopf whole-brain model and its linear approximation. Sci Rep. 2024; 14: 2615. doi: 10.1038/s41598-024-53105-0 

76. Greenwood PE, Erland S, Ward LM. Power spectral density and the brain. Can J Stat. 2026; 54 (3). 

77. Mata MA, Tyson RC, Greenwood PE. Random fluctuations around a stable limit cycle in a stochastic system with parametric forcing. J Math Biol. 2019; 79 (14): 2133–55. doi: 10.1007/s00285-019-01423-7 

78. Ermentrout B. Reduction of conductance based models with slow synapses to neural nets. Neural Comput. 1994; 6 (4): 679–95. doi: 10.1162/neco.1994.6.4.679 

79. Deco G, Perl YS, Jerotic K, Escrichs A, Kringelbach ML. Turbulence as a framework for brain dynamics in health and disease. Neurosci Biobehav Rev. 2025; 169: 105988. doi: 10.1016/j.neubiorev.2024.105988 

80. Nartallo-Kaluarachchi R, Kringelbach M, Deco G, Lambiotte R, Gorielya A. Nonequilibrium physics of brain dynamics. Phys Rep. 2026; 1152: 1–43. doi: 10.1016/j.physrep.2025.10.003 

_Academia Neuroscience and Brain Research_ 

31 

