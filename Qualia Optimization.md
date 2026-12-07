# **Qualia Optimization** 

Philip S. Thomas University of Massachusetts 

## **Abstract** 

This report explores the speculative question: what if current or future AI systems have qualia, such as pain or pleasure? It does so by assuming that AI systems might someday possess qualia—and that the quality of these subjective experiences should be considered alongside performance metrics. Concrete mathematical problem settings, inspired by reinforcement learning formulations and theories from philosophy of mind, are then proposed and initial approaches and properties are presented. These properties enable refinement of the problem setting, culminating with the proposal of methods that promote reinforcement. 

_This version has been posted to arXiv for archival purposes and includes a cover page specific to the arXiv submission. The original publication is a technical report entitled_ Qualia Optimization _, Technical Report UM-CICS-2025-001, published in May 2025 by the College of Information and Computer Sciences at the University of Massachusetts._ 

**Qualia Optimization** Philip S. Thomas, University of Massachusetts Version 1, Technical Report UM-CICS-2025-001 

terms and theories from this discipline. To maintain focus on qualia optimization, we defer background on additional philosophy of mind concepts to Appendix B, referencing it as needed when those concepts arise. 

## **Abstract** 

This report explores the speculative question: what if current or future AI systems have qualia, such as pain or pleasure? It does so by assuming that AI systems might someday possess qualia—and that the quality of these subjective experiences should be considered alongside performance metrics. Concrete mathematical problem settings, inspired by reinforcement learning formulations and theories from philosophy of mind, are then proposed and initial approaches and properties are presented. These properties enable refinement of the problem setting, culminating with the proposal of methods that promote reinforcement. 

## **1 Introduction** 

The development of increasingly capable AI systems has heightened interest in a range of philosophical questions related to ethical, social, and economic issues [23, 50]. At the intersection of AI and a subfield of philosophy called _philosophy of mind_ , this report addresses a particularly speculative question: what if current or future AI systems have qualia? Qualia—subjective conscious experiences such as the “redness” of red or the sensations of pain or pleasure—have long been a topic of debate in the philosophy of mind. We adopt the assumption that AI systems might have qualia akin to those of humans and that the quality of these subjective experiences should be considered alongside traditional performance metrics. We then explore the implications of these assumptions for AI methodologies. 

The discussion in this report applies to AI systems wherein an agent makes a sequence of decisions or predictions. The mathematical formulation that we consider, which we call an _agent-environment process_ (AEP), generalizes and extends settings typically considered in _reinforcement learning_ (RL) like _Markov decision processes_ (MDPs) and _partially observable Markov decision processes_ (POMDPs). Specifically, an AEP is an MDP with a formulation of the agent and its state added and with the inclusion of rewards made optional. Although our initial motivation comes from RL and we focus on examples of RL agents, the AEP setting that we consider is more general and is designed to accommodate a range of AI systems including supervised and unsupervised learning systems and RL systems where rewards are absent or defined differently. 

We begin by reviewing theories in philosophy of mind with an emphasis on their compatibility with the idea of AI systems experiencing qualia. We focus on the idea that if certain algorithmic processes in an AI system mirror the mechanisms that give rise to specific human experiences (such as pain or pleasure), it might lead to the AI system having similar qualia. This focus provides guidance regarding how the quality of agent experiences can be quantified. 

After providing additional background on RL and neuroscience, we present different ways of formulating the problem of maximizing the quality of the experiences of an agent, while being cognizant of the potential impact on performance—a class of problems that we call **qualia optimization** . We propose initial methods and establish basic properties for various qualia optimization formulations, but emphasize that these methods and properties are preliminary explorations rather than conclusive solutions or analyses. We conclude with discussion of future research avenues and emerging open questions. 

## **2 Philosophy of Mind Background** 

The philosophy of mind is a discipline within philosophy that examines the nature of the mind, consciousness, and mental phenomena. It intersects with other disciplines such as psychology, neuroscience, and cognitive science, contributing to our understanding of mental processes and their relation to the physical world. In this section we review key 

- **Mental State** : A mental state is a condition or process of the mind characterized by thoughts, feelings, beliefs, desires, and intentions. For example, believing it will rain, feeling pain, and desiring a cup of coffee are all different mental states. Mental states are quite diverse, encompassing both conscious aspects like the awareness of being thirsty and unconscious aspects like underlying biases. They also include more complex, sustained states like a mindset or psychological condition (e.g., a depressive state). 

- **The Mind-Body Problem** : This problem, one of many studied in philosophy of mind, asks how the mind (including mental states) relates to the physical body and brain. It explores whether mental phenomena are distinct entities separate from physical processes or if they can be explained as part of these physical processes. 

- **Phenomenal Consciousness** : This term refers to the aspects of consciousness that involve the subjective, qualitative experience of what it is like to have a mental state. It encompasses the experiential, firstperson perspective of thoughts and sensations, such as the vividness of a color or the intensity of a pain.<sup>1</sup> 

- **Qualia** : Qualia are the individual instances of subjective, conscious experience. They are what it “feels like” to have certain mental states, such as the specific sensation of seeing red, feeling pain, or tasting sweetness. Qualia are elements of phenomenal consciousness, with each qualia representing a distinct aspect of our subjective experience. 

- **The Hard Problem of Consciousness** : This problem focuses on the challenge of explaining why and how qualia arise from physical processes in the brain. It essentially asks: “What causes phenomenal consciousness?” 

Philosophers of mind have presented a wide range of theories concerning the nature of the mind. In Sections 2.1–2.3 we review prominent theories of mind with an emphasis on their compatibility with AI agents having qualia (having phenomenal consciousness). 

## **2.1 Cartesian Dualism** 

Dualism is the theory that the mind and body are in some sense distinct, a concept traced back to ancient philosophers like Plato, who wrote of the soul’s separation from the body in _Phaedo_ [30]. In the 17th century, Rene Descartes popularized a specific version—later called Cartesian´ dualism—that treats the mind and body as separate substances, not merely different aspects of one substance. He argued that the mind is not simply a byproduct of physical processes in the brain; rather, it possesses its own separate existence and characteristics. 

Descartes argued for dualism via the famous quote “ _Cogito ergo sum_ ,” or “I think, therefore I am,” which suggests that the existence of the mind is undeniable, in contrast to the potentially doubtful existence of the physical body. This line of reasoning led Descartes to conclude that the mind is fundamentally distinct from the physical body [21]. This distinction forms the core of Cartesian dualism. However, this concept faced challenges, such as those posed by Princess Elizabeth of Bohemia, who questioned how a non-physical mind could interact with a physical body [17]. This interaction problem highlights a fundamental challenge for dualists: the difficulty of explaining how immaterial mental states 

> 1The scope of philosophy of mind, and even the mind-body problem, extends beyond phenomenal consciousness. An illustrative case is _blindsight_ [65], where individuals can respond to visual stimuli without conscious perception, suggesting that some complex mental processes might occur without the corresponding phenomenal consciousness. Haas 

> [31] provides a survey of how RL has been explored in philosophy of mind—focusing on perception and motivation without appealing to phenomenal consciousness. 

1 

can cause physical actions in the body, and vice versa.<sup>2</sup> 

Although dualists may not rule out AI systems having qualia, they are likely to argue that AI systems lack the non-physical properties or substances they believe are essential for a mind. We present dualism here due to its significant and influential historical role in philosophy of mind, and to provide contrast for the theories of mind discussed subsequently, which are more compatible with the idea of AI systems having phenomenal consciousness. 

## **2.2 Functionalism** 

Functionalism is a theory of mind that views mental states in terms of their function or role, rather than the substances they are made of or their internal composition. According to functionalism, what matters for a mental state like belief, pain, or desire is not its material composition— whether it is a brain state, a computer circuit, or something else—but the role it plays within the system it is part of. This role is typically understood in terms of causal relationships: how mental states interact with other mental states, sensory inputs, and behavioral outputs. 

Functionalists argue that mental states are like components of a machine, each with a specific function contributing to the overall operation of the system. This perspective is often compared to a software approach to the mind, where the physical substrate (the hardware) is less important than the patterns of activity (the software) that define mental states. The theory posits that mental states are _multiply realizable_ , meaning that different physical systems can realize the same mental states if they perform the same functions or have the same causal relationships. For example, in principle, both a human brain and a computer could be in the “state of pain” if they process information related to pain in a functionally similar way. By downplaying the importance of the biological substrate of the human brain, functionalism has been influential in shaping the discourse around AI, offering a way of understanding the mind that is compatible with the idea of AI systems having mental states. 

Functionalism focuses on defining mental states by their causal roles within a system, without asserting whether these states are accompanied by qualia (subjective experiences). While it is compatible with the idea that AI agents can have qualia, it does not explain why qualia arise from mental states or whether AI systems would necessarily experience them. To address qualia, additional assumptions are needed, such as assuming that qualia supervene on mental states. 

Given this assumption, functionalism offers a framework for understanding the qualia of AI agents. That is, if specific algorithmic processes in AI agents perform the same functions as biological processes underlying human experiences, these processes might produce similar experiences in both humans and AI agents. For instance, if the role of temporal difference error in RL agents is functionally analogous to that of the neurotransmitter dopamine in human brains, then—assuming that RL agents have qualia and that similar mental states lead to similar qualia— functionalism suggests that RL agents experiencing positive temporal difference errors could have qualia similar to the human experiences associated with increased dopamine levels. 

## **2.3 Other Theories of Mind** 

Although many other theories of mind, such as emergent materialism and panpsychism, are compatible with AI systems having phenomenal consciousness, they do not offer as clear mechanisms for reasoning about specific qualia. Emergent materialism posits that consciousness arises from the complexity of physical processes, while panpsychism considers consciousness a fundamental property of matter. Neither provides a framework for understanding how specific experiences, like pleasure or 

> 2In philosophical terms, ‘immaterial’ refers to entities or concepts that lack physical properties and cannot be observed or measured through physical means. This is in contrast to ‘material’ entities, which encompass all phenomena subject to physical laws and measurable characteristics, from tangible objects to forces like electromagnetism. 

pain, could emerge or manifest in AI systems. We therefore adopt a more functionalist perspective as an initial approach to reasoning about agent qualia, focusing on the functional roles of mental states and their possible connections to qualia. 

Many other theories in the philosophy of mind are related to this work. For instance, physicalism asserts that all mental phenomena are ultimately rooted in physical processes, while computational theories of mind conceptualize mental processes as forms of information processing. Whether such theories are mutually exclusive depends on their specific formulations—some versions of physicalism, computationalism, and functionalism may conflict, while others can be integrated. Rather than neatly partitioning the space of ideas, these theories often form overlapping perspectives, each highlighting different aspects of cognition and the mind’s relation to physical systems. 

In this report, we draw inspiration from several theories, particularly functionalism, physicalism, and computational theories of mind. However, we do not claim that our assumptions map neatly onto any one established theory. We provide general pointers to relevant theories from philosophy of mind, but do not attempt to rigorously align our assumptions with them, as doing so would require a level of philosophical expertise that we lack. 

In the following sections, we review RL and temporal difference error, present the mathematical model of the agent-environment system we use, and then review neuroscience research suggesting that temporal difference error in RL agents plays a similar role to dopamine in parts of the human brain. 

## **3 RL Background and AEP Setting** 

We assume that the reader is familiar with RL [60]. In RL literature, the environment is often modeled as an MDP, POMDP, or a variant thereof. We present the standard notation that we use for MDPs in Appendix A.1. Although we primarily consider RL algorithms designed for these standard settings, we adopt a different mathematical formalization of the agent-environment system that emphasizes fully characterizing the agent and which refines the way that the agent and environment interact.<sup>3</sup> This refinement simplifies discussion of qualia optimization, although it makes the expression of standard RL algorithms more cumbersome. Our mathematical formulation of the agent-environment system is described in Section 3.1 and depicted in Figure 1. 



<!-- Start of picture text -->
Perception, 𝑃�<br>Environment Agent<br>Action, 𝐴�<br>State, 𝑆� Memory, 𝑀�<br><!-- End of picture text -->

**Figure 1:** Diagram of the agent-environment system. 

## **3.1 Agent-Environment Process (AEP/AERP)** 

We begin by characterizing the _environment_ —the universe within which the agent resides. For this initial exploration of qualia optimization, we assume that time is discrete and index time by _t ∈{_ 0 _,_ 1 _, . . . }_ .<sup>4</sup> Let ( _S_ 0 _, S_ 1 _, . . ._ ) be a sequence of random variables such that _St_ is a complete characterization of everything about the environment up to and including time _t_ that influences the environment at times _t_<sup>_′_</sup> _> t_ or the agent at times _t_<sup>_′′_</sup> _≥ t_ . We refer to _St_ as the _state of the environment at time t_ , or as the _state_ if the time is clear from context. 

> 3We consider agents of all types, including (digital) RL agents, humans, and other animals. We will be explicit when making references to specific types of agents, like AI agents or RL agents. References in this text to an “agent” otherwise apply to all agents. 

> 4We provide an overview of both our mathematical notation and the symbols defined in this report in Appendix A. 

2 

Next we characterize the _agent_ that resides within the environment. Let ( _M_ 0 _, M_ 1 _, . . ._ ) be a sequence of random variables such that _Mt_ is a complete characterization of everything about the agent up to and including time _t_ that influences the agent or environment at times _t_<sup>_′_</sup> _> t_ . We refer to _Mt_ as the _memory of the agent at time t_ , or as the _memory_ if the time is clear from context. It may be more precise to call _Mt_ the _state of the agent at time t_ , since a complete characterization of the agent at time _t_ might include more than what one typically thinks of as memory (e.g., value function weights, policy parameters, and eligibility traces). However, we refer to _Mt_ as memory to allow for more concise and distinct discussion of _St_ and _Mt_ by referencing states and memories rather than environment states and agent states. 

Next we model how the agent and environment interact by explicitly modeling how the environment influences the agent and how the agent influences the environment.<sup>5</sup> 

- **Environment** _→_ **Perceptions** _→_ **Agent:** In classical MDP and POMDP formulations the environment influences the agent through two channels: states or observations and rewards. We combine these two channels into one, which we call _perceptions_ , because the inclusion of a reward signal is optional and because it simplifies later discussion regarding transformations of the agent’s perceptions. For all _t ∈{_ 0 _,_ 1 _, . . . }_ , let _Pt_ be a complete characterization of everything about _St_ that influences the agent at time _t_ , which we call the _perception at time t_ . 

- **Agent** _→_ **Actions** _→_ **Environment:** Similar to how perceptions characterize the channel through which the environment influences the agent, _actions_ characterize the channel through which the agent influences the environment. For all _t ∈{_ 0 _,_ 1 _, . . . }_ , let _At_ be a complete characterization of everything about _Mt_ that influences the environment at time _t_ + 1, which we call the _action at time t_ .<sup>6</sup> One may think of the action _At_ as representing the decision made by the agent at time _t_ . Although we expect the ideas presented in this report to extend to arbitrary (discrete, continuous, or hybrid) random variables, for simplicity we assume that _At_ is a discrete random variable, allowing us to discuss action probabilities. 

Algorithm 1 provides pseudocode for generating the sequence of random variables ( _St, Pt, Mt, At_ )<sup>_∞_</sup> _t_ =0<sup>, using the following functions and</sup> conditional distributions. 

- The _perception function fp_ characterizes the perception at time _t_ as a function of the state at time _t_ . That is, _Pt_ = _fp_ ( _St_ ). The implicit assumption that the perception at time _t_ can be written as a function of the state at time _t_ is not particularly restrictive. To model settings where _Pt_ includes noise or otherwise depends on random quantities, the noise or random quantities should be encoded within the state _St_ . More generally, the state _St_ can explicitly encode _Pt_ so that _fp_ merely masks the other components of the state. 

- The _next-memory distribution dm_ characterizes how the agent’s memory changes due to its perceptions—how the agent learns. That is, it characterizes the conditional distribution of the memory at time _t_ given the memory at time _t −_ 1 and the perception at time _t_ via the expression _Mt ∼ dm_ ( _Mt−_ 1 _, Pt_ ). We define _M−_ 1 to be null so that the expression _Mt ∼ dm_ ( _Mt−_ 1 _, Pt_ ) applies to the generation of _M_ 0 as well. An equivalent formulation would include a different nextmemory distribution for generating _M_ 0 that only conditions on the 

> 5To establish a solid foundation, we provide a detailed discussion of this formulation, the assumptions we make, and their implications. Later sections introduce similar formulations and assumptions with less elaboration, so a careful understanding of this initial discussion will be beneficial for following the subsequent material. 

> 6The phrase “influences the environment at time _t_ + 1” is ambiguous here. Arguably _At_ influences the environment “at time _t_ ,” and this influence is reflected in the distribution of _St_ +1. We clarify this point later when we introduce Markovian state and memory assumptions. 

perception. 

- The _action function fa_ characterizes the action at time _t_ as a function of the memory at time _t_ . That is, _At_ = _fa_ ( _Mt_ ). As with perceptions, the implicit assumption that the action can be written as a function of the memory is not particularly restrictive, since any necessary random quantities should be included in _Mt_ . 

- The _next-state distribution ds_ characterizes the conditional distribution of the state at time _t_ given the state at time _t −_ 1 and the action at time _t −_ 1. That is, _St ∼ ds_ ( _St−_ 1 _, At−_ 1). We define _S−_ 1 and _A−_ 1 to both be null so that the expression _St ∼ ds_ ( _St−_ 1 _, At−_ 1) applies to the generation of _S_ 0 as well. An equivalent formulation would include a different next-state distribution for generating _S_ 0 that does not condition on any random variables. 

**Algorithm 1:** Agent-Environment Process 

- 1: Initialize _S−_ 1, _A−_ 1, and _M−_ 1 to null 2: **for** _t ←_ 0 **to** _∞_ **do** 3: _St ∼ ds_ ( _St−_ 1 _, At−_ 1) 4: _Pt_ = _fp_ ( _St_ ) 5: _Mt ∼ dm_ ( _Mt−_ 1 _, Pt_ ) 6: _At_ = _fa_ ( _Mt_ ) 

Similar to standard RL settings, we assume that the next-state distribution _ds_ and perception function _fp_ exist, but we do not necessarily assume that they are known to the agent. When they are not, the agent must learn about the environment by interacting with it, i.e., it must learn about the environment from the sequence of perceptions and actions ( _P_ 0 _, A_ 0 _, P_ 1 _, A_ 1 _, . . ._ ). 

## **3.1.1 Markov and Stationarity Assumptions** 

Our choice of notation _suggests_ conditional independence assumptions. For example, writing _ds_ ( _St−_ 1 _, At−_ 1) to denote the conditional distribution of _St_ given _St−_ 1 and _At−_ 1 suggests that this distribution does not vary with other past random variables like _St−_ 2. Next, we make these suggested conditional independence assumptions explicit. 

In order to concisely introduce these conditional independence assumptions, we define an ordering of the random variables—the order that they are generated in Algorithm 1: ( _S_ 0 _, P_ 0 _, M_ 0 _, A_ 0 _, S_ 1 _, P_ 1 _, M_ 1 _, A_ 1 _, S_ 2 _, . . ._ ). Using this ordering of random variables, we make the following independence assumptions for all times _t_ : 

- _Markovian states. St_ is conditionally independent of all previous random variables given _St−_ 1 and _At−_ 1. 

- _Markovian memories. Mt_ is conditionally independent of all previous random variables given _Mt−_ 1 and _Pt_ . 

These two assumptions characterize how states, perceptions, memories, and actions should be defined for a given agent-environment system. Although they are stated as assumptions, they do not restrict the set of agent-environment systems under consideration. We provide supporting evidence for these claims in Appendix C. 

In addition to the Markov assumptions, we assume that the next-state and next-memory distributions are both stationary. That is: 

- _Stationary next-state distribution_ . The conditional distribution of _St_ given _St−_ 1 and _At−_ 1 is the same for all times _t_ . That is, _ds_ ( _s, a_ ) is the conditional distribution of _St_ given that _St−_ 1 = _s_ and _At−_ 1 = _a_ for all states _s_ , actions _a_ , and times _t_ . 

- _Stationary next-memory distribution_ . The conditional distribution of _Mt_ given _Mt−_ 1 and _Pt_ is the same for all times _t_ . That is, _dm_ ( _m, p_ ) is the conditional distribution of _Mt_ given that _Mt−_ 1 = _m_ and _Pt_ = _p_ for all memories _m_ , perceptions _p_ , and times _t_ . 

3 

As with the Markov assumptions, the stationarity assumptions do not limit the set of agent-environment systems that can be modeled, but rather further inform how states and memories should be defined for a given system. To model systems where these distributions change over time, time should be encoded within states or memories, or within both. 

## **3.1.2 AEPs and AERPs** 

We call this stochastic process, including the Markov and stationarity assumptions, an _agent-environment process_ (AEP). As described previously, AEPs can include both rewards and other observations within the agent’s perceptions. In order to differentiate between the general class of AEPs and the restricted class of AEPs that include rewards, we call an AEP with rewards an _agent-environment reward process_ (AERP). In the AERP formulation, for each _t ∈{_ 0 _,_ 1 _, . . . }_ let _Rt_ be a real-valued random variable that we call the _reward at time t_ , or the _reward_ when the time is clear from context. In an AERP there exists a function _fr_ , called the _reward function_ , that characterizes the reward at time _t_ as a function of the perception at time _t_ . That is, _Rt_ = _fr_ ( _Pt_ ).<sup>7</sup> Figure 2 depicts AEP and AERP systems as a Bayesian network that facilitates visualization of the Markovian state and memory assumptions. 



<!-- Start of picture text -->
𝑆� 𝑆� … 𝑆��� 𝑆� 𝑆��� …<br>𝑃� 𝑃� 𝑃��� 𝑃� 𝑃���<br>𝑅� 𝑅� 𝑅��� 𝑅� 𝑅���<br>𝑀� 𝑀� … 𝑀��� 𝑀� 𝑀��� …<br>𝐴� 𝐴� … 𝐴��� 𝐴� 𝐴��� …<br>𝑡−1 𝑡 𝑡−1<br><!-- End of picture text -->

**Figure 2:** Bayesian network representation of an AEP (without the dashed lines and boxes) and AERP (with the dashed lines and boxes). 

## **3.1.3 Random Variables and the Physical World** 

A critical point in later discussions will be the relationship between random variables in processes like AEPs and the physical world they represent. For example, how might the physical properties that we interpret as a bit sequence correspond to real numbers like a reward _Rt_ ? As another example, consider the random variable _St_ , which we defined to be a _complete characterization of everything about the environment up to and including time t that influences the environment at times t_<sup>_′_</sup> _> t or the agent at times t_<sup>_′′_</sup> _≥ t_ . In order for this definition to be complete, we must clarify what it means for _St_ to be a _characterization_ and how it relates to the physical properties of the environment. 

For this initial discussion, let Φ be a random variable that represents the actual physical properties of the environment that influence the environment or agent at later times, which might include physical configurations, neural activity, voltage levels, or even sequences of bits. When we say that _St_ is a complete characterization of everything about the environment that influences the environment or agent at later times, we mean that the value of _St_ fully determines Φ. Put differently, Φ can be written as a function of _St_ . Similarly, we implicitly mean that _St_ does not include 

> 7RL formulations often vary in how they index rewards, sometimes starting with _R_ 0 and other times with _R_ 1, and sometimes defining _Rt_ to be the reward when the environment enters _St_ and sometimes defining _Rt_ to be the reward when the environment enters _St_ +1. Notice that in this formulation _Rt_ is the reward when the agent enters _St_ —it is the reward the agent receives when the environment transitions from _St−_ 1 to _St_ as a result of action _At−_ 1. Also, in this formulation the rewards begin with _R_ 0 even though _R_ 0 is not influenced by any agent actions. Typical RL formulations omit this initial reward. 

other information, and so Φ fully determines the value of _St_ — _St_ can be written as a function of Φ. Together, these properties imply that Φ and _St_ are isomorphic. 

We call functions (isomorphisms) that relate physical properties to random variables like _St representation functions_ . For example, if _ρ_ is the representation function for _St_ , then _ρ_ is an isomorphism between _St_ and Φ, i.e., _St_ = _ρ_ (Φ) and Φ = _ρ_<sup>_−_1</sup> ( _St_ ). To ground this discussion, consider an idealized physical world where Φ corresponds to a sequence of 32 bits.<sup>8</sup> We might define _St_ to be a real number, in which case the representation function _ρ_ indicates how the sequence of bits should be interpreted as determining the value of _St_ . There are many ways that sequences of 32 bits can be interpreted as different real numbers, and each corresponds to a different representation function _ρ_ . 

Notice that each random variable has an implicit representation function that describes how properties of the physical world relate to values of the random variable, and that these representation functions can differ (e.g., different random variables can use different mappings from bit sequences to real numbers). Since we will discuss the representation functions and underlying physical properties of many random variables, we introduce the following notation: For any random variable _Z_ , let Φ _Z_ and _ρZ_ denote the underlying physical properties and representation function of _Z_ . For example, Φ _St_ denotes the physical properties corresponding to the state _St_ , and _St_ = _ρSt_ (Φ _St_ ). Recall that the existence of these representation functions (and their required invertibility) implies that random variables and their corresponding underlying physical properties are isomorphic. Hence, the Markov properties, stationarity properties, and dynamics that apply to _St, Pt, Mt,_ and _At_ also apply to the underlying physical properties Φ _St,_ Φ _Pt,_ Φ _Mt,_ and Φ _At_ . 

One possible AEP or AERP model of a physical system uses the identity functions for all representation functions, resulting in a system that directly models the dynamics of the (perhaps non-numerical) physical properties. The use of representation functions other than identity functions facilitates the later definition of objective functions that naturally operate on numbers (e.g., real-valued rewards) rather than the underlying and possibly non-numeric physical properties. 

There are several other possible points of confusion regarding underlying physical properties and representation functions that we aim to avoid. First, notice that we did not make any assumptions regarding whether the physical properties underlying different random variables are disjoint. That is, the same physical properties could correspond to different parts of the AEP formulation (e.g., the state and the perception). In one interesting extreme case, the agent may be part of the environment, and so all of the physical properties of the agent may also be physical properties of the environment. Second, random variables with different time-subscripts are different random variables. So, for example, _Rt_ and _Rt′_ can have different representation functions, _ρRt_ and _ρRt′_ , and underlying physical properties, Φ _Rt_ and Φ _Rt′_ , when _t̸_ = _t_<sup>_′_</sup> . Third, the representation functions are deterministic functions—they do not depend on the values of any random variables in the system. For example, _ρSt_ does not depend on _St−_ 1 or _At−_ 1. 

The requirement that representation functions are deterministic is critical—without it or a similar assumption, there need not be any meaningful relationship between the underlying physical properties and the random variables of the AEP or AERP. For example, _every_ AEP and AERP could be viewed as a characterization of a physical system with a single constant physical property, Φ = 0. To see why, consider any AEP with states _St_ , perceptions _Pt_ , memories _Mt_ , and actions _At_ . 

> 8As a thought experiment, one could imagine that in this idealized physical world the _only_ physical property is the sequence of 32 bits. Alternatively, one could consider a more realistic setting where the physical world contains other physical properties, but the physical properties corresponding to the 32 bits are the only properties that correspond to _St_ . Although we adopt a simple 32-bit example here, we make no assumptions about the actual complexity of _St_ or Φ, which may correspond to a range of physical properties. 

4 

This AEP could correspond to a physical system with a single constant physical property. That is, Φ _St_ = Φ _Pt_ = Φ _Mt_ = Φ _At_ = 0. This is achieved by defining _ρSt_ to itself be a random quantity such that _ρSt_ (0) _∼ ds_ ( _St−_ 1 _, At−_ 1). Notice that once _ρSt_ has been sampled, it is a deterministic and invertible function over its domain, _{_ 0 _}_ , and hence is a valid representation function. Similar stochastic definitions of _ρPt, ρMt,_ and _ρAt_ would allow for the construction of the AEP (any AEP) from constant physical properties. To prevent this disconnect between the random variables of an AEP and the underlying physical properties they correspond to, we require the representation functions to be deterministic. 

Lastly, notice that the approach for relating abstract random variables in an AEP to an underlying physical process that we have adopted here is closely related to Putnam’s “mapping” theory of the implementation of computations in philosophy of mind [46]. Furthermore, our argument that allowing the representation functions to vary with the values of random variables in the AEP would allow trivial physical systems (ones with a single constant property) to correspond to arbitrarily complex AEPs is closely related to _triviality arguments_ in philosophy of mind, which suggest that Putnam’s mapping theory would allow trivial physical systems (e.g., a bucket of water, rock, or clock) to be said to implement complex computations like those of the human brain. We provide a brief overview of these triviality arguments in Appendix B. 

## **3.1.4 Policies** 

A _policy_ is a characterization of one way that an agent could make decisions based on the current state or perception (but independent of time and other previous random variables). We distinguish between two types of policies: state-policies and perception-policies. A _state-policy_ characterizes the distribution of actions given the current state, while a _perception-policy_ characterizes the distribution of actions given the current perception. In general (when there may be partial observability), a state policy can be defined and analyzed theoretically but cannot be directly implemented by an agent that never observes the actual state _St_ . In contrast, a perception-policy depends solely on perceptions _Pt_ , making it implementable by the agent. Hereafter, we primarily discuss perception-policies. 

More formally, for all perceptions _p_ , actions _a_ , and times _t_ , a perception-policy _π_ characterizes the distribution of actions given the current perception according to the expression 



<!-- Start of picture text -->
π ( p, a ) = Pr( At =  a|Pt =  p ) . (1)<br><!-- End of picture text -->

In our subsequent analysis, we often restrict our attention to AEPs in which the environment is an MDP. In these cases, the perception is _Pt_ = ( _St, Rt_ ), and when _π_ ( _p, a_ ) does not depend on the reward component of the perception, state-policies and perception-policies coincide because the agent fully observes the state. In such cases we sometimes write expressions like _π_ ( _St, At_ ) instead of _π_ ( _Pt, At_ ) when no ambiguity arises. 

Notice that the agent does not necessarily implement a fixed statepolicy or perception-policy, since it can change its memory at each time step, and its memory influences the policy that it implements. That is, the agent _learns_ (changes its memory), and this learning changes the agent’s policy at each time _t_ . Also, although we adopt the term “policy” from RL literature, the AEP formulation could apply to supervised learning systems in various ways. For example, each time step could correspond to a supervised learning model making a single prediction or batch of predictions during training or evaluation. As another example, one time step could correspond to the execution of a single (possibly stochastic) unit in an artificial neural network. Although the mapping from perceptions to actions in these cases would not typically be called a policy, we adopt this RL term due to our focus on RL agents in this initial work. 

## **3.1.5 Episodes** 

The AEP formulation of the agent interacting with the environment is inherently _continuing_ —the agent and environment have a single long sequence of interactions. Modern RL research often assumes an _episodic_ setting, wherein an agent interacts with an environment over a sequence of episodes that index time so that it starts at _t_ = 0 for each episode. This episodic setting can be viewed as a restricted class of AEPs (or AERPs). There are many possible sets of restrictions that model episodic settings within AEPs—we propose the following restrictions that essentially chain together episodes into one long string of interactions:<sup>9</sup> 

- There exists a special state _s∞_ , perception _p∞_ , and action _a∞_ . 

- Whenever the state becomes _s∞_ , we say that the current episode ends. 

- We define _fp_ ( _s∞_ ) = _p∞_ so that the agent is notified that the current episode is ending. 

- The agent is defined to always select action _a∞_ when presented with perception _p∞_ to capture that there is not another decision for the agent to make within the episode that is ending. 

- When _St_ = _s∞_ , the next-state _St_ +1 is sampled from the distribution _ds_ (null _,_ null)—the same distribution as the initial state. To avoid edge-cases, we assume that the first state of an episode cannot be _s∞_ . This implies that _s∞_ is not in the support of _ds_ (null _,_ null). 

We use _i ∈{_ 0 _,_ 1 _, . . . }_ to index the episodes. Let start( _i_ ) and end( _i_ ) denote the times that the _i_<sup>th</sup> episode starts and ends, respectively. More formally, start(0) ≜ 0, end( _i_ ) ≜ min _{t >_ start( _i_ ) : _St_ = _s∞},_ (2) 



<!-- Start of picture text -->
and for all  i ≥ 0,<br><!-- End of picture text -->



<!-- Start of picture text -->
start( i  + 1) ≜ end( i ) + 1 . (3)<br><!-- End of picture text -->

Similarly, let len( _i_ ) denote the length of the _i_<sup>th</sup> episode (the number of states not equal to _s∞_ ): 



<!-- Start of picture text -->
len( i ) ≜ end( i )  − start( i ) . (4)<br><!-- End of picture text -->

We abuse notation and overload the start and end operators to alternatively take a time step _t_ as input, and to output the start-time and end-time of the episode that is in-progress at time _t_ : 



<!-- Start of picture text -->
0 if  t ≤ min {t ′ :  St′ =  s∞}<br>start( t ) ≜<br>�max {t ′ ≤ t  :  St′− 1 =  s∞} otherwise<br>end( t ) ≜ min {t ′ ≥ t  :  St′ =  s∞}. (5)<br><!-- End of picture text -->

The intended variant of the end operator should be clear from context— whether its argument indexes an episode or a time step. 

Notice that our formulation of rewards and episodes implies that for each episode _i_ , _R_ start( _i_ ) is a reward that occurs prior to any actions within the _i_<sup>th</sup> episode. This reward is omitted in typical RL formulations since it is not influenced by the agent, and so it is not pertinent to the task of optimizing the agent’s behavior. We opt to include it to avoid defining a special case wherein the reward is not defined when the previous state is _s∞_ . 

Figure 3 depicts the end of an episode _i_ and the beginning of episode _i_ + 1 using the Bayesian network representation of an AEP or AERP from Figure 2. The gray line with red hashes indicates an edge of the Bayesian network for typical time steps that can be removed when the time step corresponds to the end of an episode. This edge can be removed because _St_ +1 _∼ ds_ (null _,_ null) when _St_ = _s∞_ , and so _St_ +1 is conditionally independent of _At_ given that _St_ = _s∞_ . Also, 

> 9This representation of the episodic setting within a continuing setting was inspired by the unification of episodic and continuing settings for MDPs [66]. 

5 



<!-- Start of picture text -->
… …<br>𝑆��� 𝑆� = 𝑠� 𝑆���<br>\<br>\<br>𝑃��� 𝑃� = 𝑝� 𝑃���<br>\<br>\<br>𝑅��� 𝑅� \ 𝑅���<br>\<br>… …<br>𝑀��� 𝑀� 𝑀���<br>\<br>\<br>…<br>𝐴��� 𝐴� = 𝑎� 𝐴���<br>𝑡= end(𝑖) 𝑡+ 1 = start 𝑖+ 1<br><!-- End of picture text -->

**Figure 3:** Bayesian network depiction of the end of episode _i_ and beginning of episode _i_ + 1. 

notice that _S_ end( _i_ ) = _s∞_ , _P_ end( _i_ ) = _p∞_ , and _A_ end( _i_ ) = _a∞_ , but that _R_ end( _i_ ) can still be an arbitrary real number<sup>10</sup> and the agent can still update _M_ end( _i_ ) _−_ 1 to _M_ end( _i_ ) as it performs a final update based on the observation that episode _i_ is ending. 

The episodic AEP formulation so far allows for cases where the first episode can be infinitely long. If that were to happen, the second episode would never begin and so start(1) would be undefined, making other expressions later in this report also undefined. To circumvent this issue, we define _finite-horizon AEPs_ to be episodic AEPs for which there exists a finite constant _H_ , called the _horizon_ , such that for all _i ≥_ 0, len( _i_ ) _≤ H_ surely. 

## **3.2 Basic Actor-Critic (BAC)** 

In the setting that we have described, agent algorithms correspond to rules governing how the agent selects actions and updates its memory— _dm_ and _fa_ . In this report we primarily focus on AI agents, which implement AI algorithms. When considering a specific AI algorithm in this initial exploration of qualia optimization, we focus on an RL algorithm that we call the _basic actor-critic_ (BAC).<sup>11</sup> We describe BAC in detail to show precisely how RL algorithms can be formulated in the setting that we have chosen and to introduce temporal difference error—a central concept in later sections. After (7) and (8), which introduce a notation for returns, readers who see how RL algorithms like BAC fit within the AEP/AERP settings and who are familiar with actor-critic algorithms and temporal difference error can skip to Section 4 without missing important context. 

## **3.2.1 Design Goals** 

BAC was designed to cause the agent to learn to select actions that maximize the expected discounted sum of rewards that it receives in an episodic setting. That is, it was designed to maximize: 



<!-- Start of picture text -->
i lim →∞ E  end(� i ) γ t− (start( i )+1) Rt  (6)<br> t =start( i )+1  ,<br><!-- End of picture text -->

10This formulation requires there to be a specific reward that always occurs when an episode terminates since _Rt_ is a deterministic function of _Pt_ and _Pt_ is always _p∞_ when an episode terminates. If one desires stochasticity within these rewards, there are many ways that this could be modeled. For example, an additional state could be inserted prior to the transition to _s∞_ so that the stochastic reward can be provided, or the AERP formulation could be modified so that _S_ end( _i_ ) is not necessarily deterministic (and equal to _s∞_ ), but rather in some way encodes that the episode is ending (and _P_ end( _i_ ) could be similarly redefined). These modifications would not alter our subsequent discussions in this initial study of qualia optimization. 

> 11BAC is the algorithm titled “Actor–Critic with Eligibility Traces (episodic)” in the work of Sutton and Barto [61, page 332], modified to only include eligibility traces for the critic. 

where _γ ∈_ [0 _,_ 1] is a hyperparameter called the _reward discount parameter_ . To shorten similar expressions, going forward we define the _duration_ dur( _t_ ) to be roughly the number of time steps that, at time _t_ , have occurred since the start of the current episode. More precisely, if time _t_ is part of episode _i_ , then dur( _t_ )= _t −_ (start( _i_ ) + 1). 

Before continuing to describe how BAC fits within the AERP formulation, we introduce notation for different _returns_ , which simplify expressions like (6). We refer to 



<!-- Start of picture text -->
end( i )<br>Gi ≜ � γ dur( t ) Rt (7)<br>t =start( i )+1<br><!-- End of picture text -->

as the _discounted return_ and we refer to 



<!-- Start of picture text -->
end( t )<br>Gt ≜ � γ k− ( t +1) Rk (8)<br>k = t +1<br><!-- End of picture text -->

as the _discounted return from time t_ .<sup>12</sup> Notice that _R_ start( _i_ ) is not included in _Gi_ or _Gi−_ 1—this is the aforementioned reward that is not included in typical RL formulations, since the actions selected by the agent do not influence this reward. Also notice that the first reward included in _Gt_ is _Rt_ +1, which is the reward that results from the environment transitioning from _St_ to _St_ +1 due to action _At_ . Lastly, notice that if _St_ = _s∞_ (or equivalently, if _Pt_ = _p∞_ ) then _Gt_ = 0. That is, for all episodes _i_ , _G_ end( _i_ ) = 0. 

In addition to maximizing the expected discounted return asymptotically, BAC was designed to do so quickly. There are many ways that this second design goal can be formalized. One way, when the agent will interact with the environment for a finite number of episodes, _i_ max, is for the RL algorithm to maximize 



<!-- Start of picture text -->
i max − 1<br>� E  [ Gi ]  . (9)<br>i =0<br><!-- End of picture text -->

Although BAC was designed for environments that can be modeled as MDPs, it is often applied to and effective for POMDPs and can be applied to the settings that we consider. Also, although BAC was designed to maximize the expected discounted return for MDPs, and to do so quickly, without additional assumptions it does not necessarily achieve these goals. However, it remains representative of many commonly used contemporary RL algorithms. 

## **3.2.2 Mathematical Specification** 

BAC stores policy parameters Θ _t_ , _value function approximation_ (VFA) weights _Wt_ , eligibility traces _Et_ , perception _Pt_ , and action _At_ within memory _Mt_ . That is, 



<!-- Start of picture text -->
Mt = (Θ t, Wt, Et, Pt, At ) . (10)<br><!-- End of picture text -->

The three components Θ _t, Wt,_ and _Et_ are real vector-valued random variables. The agent stores one eligibility per weight, meaning that _Wt_ and _Et_ are vectors of the same length. 

Before defining _fa_ and _dm_ for BAC, we introduce two implicit functions that the BAC updates rely on: a _perception-policy parameterization π_ BAC and a _VFA parameterization v_ . The perception-policy parameterization _π_ BAC specifies the conditional distribution of the action _At_ given the policy parameters Θ _t_ and the perception _Pt_ according to the equation: 



<!-- Start of picture text -->
π BAC( p, a, θ ) = Pr( At =  a|Pt =  p,  Θ t =  θ ) . (11)<br><!-- End of picture text -->

> 12This is an abuse of notation, overloading _Gz_ to have two possible meanings. It should be clear from context whether _Gz_ refers to the discounted return of episode _z_ or discounted return from time _z_ based on whether _z_ indexes an episode or a time step. 

6 

While the choice of _π_ BAC is a hyperparameter (it will be referenced in our definitions of _fa_ and _dm_ ), BAC requires _∂π_ BAC( _p, a, θ_ ) _/∂θ_ to exist for all perceptions _p_ , actions _a_ , and policy parameters _θ_ . 

The VFA parameterization _v_ takes perceptions and VFA weights as input, and produces a real number as output. BAC was designed to adjust the VFA weight vector _Wt_ so that _v_ ( _p, Wt_ ) is an approximation of the expected discounted return from time _t_ , if the agent faced with perception _p_ were to continue selecting actions using perception-policy parameters Θ _t_ . That is, BAC was designed to find VFA weights _Wt_ such that for all perceptions _p_ ,<sup>13</sup> 



<!-- Start of picture text -->
v ( p, Wt )  ≈ E  [ Gt|Pt =  p,  ( ∀t ′ ≥ t,  Θ t′ = Θ t )]  . (12)<br><!-- End of picture text -->

While the choice of the function _v_ is a hyperparameter, BAC requires _∂v_ ( _p, w_ ) _/∂w_ to exist for all perceptions _p_ and VFA weights _w_ . We also assume that _v_ ( _p∞, w_ ) = 0 for all VFA weights _w_ , since it is always the case that _Gt_ = 0 if _Pt_ = _p∞_ . 

Having defined _π_ BAC and _v_ , we can now define _fa_ and _dm_ for BAC. First, note that the action function is trivial because _At_ is explicitly encoded within _Mt_ , and so _fa_ ( _Mt_ ) = _At_ . Because expressions for _dm_ include special cases for initial updates, and to make the hyperparameters of BAC explicit, we express _dm_ using pseudocode in Algorithm 2.<sup>14</sup> Notice that the BAC algorithm has multiple additional hyperparameters: _θ_ 0 is the initial perception-policy parameter vector, _w_ 0 is the initial VFA weight vector, _λ ∈_ [0 _,_ 1] is a hyperparameter called the _eligibility trace decay rate_ , and _α_ and _β_ are positive real-valued hyperparameters called the _critic step size_ and _actor step size_ , respectively. 

## **3.2.3 Temporal Difference Error (TD Error)** 

The standard update in Algorithm 2 uses a temporary variable (one that is used to compute _Mt_ but not used thereafter or returned), 



<!-- Start of picture text -->
∆ t =  Rt  +  γv ( Pt, Wt− 1)  − v ( Pt− 1 , Wt− 1) , (13)<br><!-- End of picture text -->

which is called the _temporal difference error_ (TD error) and which is central to some subsequent sections. When the TD error is positive, RL algorithms like BAC make recently chosen actions more likely—they reinforce the agent’s recent behavior. When the TD error is negative, algorithms like BAC make recently chosen actions less likely—they inhibit the agent’s recent behavior. 

To better understand this behavior and the TD error, consider the problem of predicting the amount of reward the agent will receive after the agent takes action _At−_ 1 when the environment is in state _St−_ 1, i.e., predicting _Gt−_ 1. One estimate of this quantity is _v_ ( _Pt−_ 1 _, Wt−_ 1)—an estimate that the agent can construct based on its perception at time _t −_ 1. At time _t_ , the agent can construct an improved estimate based on the new information it has obtained: the perception _Pt_ that includes the reward _Rt_ = _fr_ ( _Pt_ ). This new information allows for the computation of a second estimate, _Rt_ + _γv_ ( _Pt, Wt−_ 1), that combines the observed reward _Rt_ with an estimate, _v_ ( _Pt, Wt−_ 1), of the expected discounted sum of rewards that the agent will receive thereafter. 

> 13The conditional expectation in (12) provides the appropriate intuition, but is not technically precise, since often the event that _∀t_<sup>_′_</sup> _≥ t,_ Θ _t′_ = Θ _t_ cannot occur, making the conditional expectation undefined. For brevity we use this imprecise statement, but recognize that a proper formulation would require a more precise mathematical formulation of the idea that the agent continues to select actions using perception-policy parameters Θ _t_ . 

> 14We assume that the reader is already familiar with this algorithm, and so our intent is to show how BAC can be represented in our formulation, not to explain this algorithm. We also emphasize that the goal of our formulation is not to make the expression of RL algorithms through _fa_ and _dm_ simple, but to make subsequent reasoning about agentenvironment interactions simple. So, although our formulation may often result in relatively complicated expressions for _dm_ , the majority of our subsequent discussions can deal with _dm_ as an abstract concept. Still, we provide Algorithm 2 to provide a complete example of how an existing RL algorithm fits within our formulation. 

Next, consider the difference between these two estimates: 



<!-- Start of picture text -->
Rt  +  γv ( Pt, Wt− 1) − v ( Pt− 1 , Wt− 1) . (14)<br>� �� � � �� �<br>estimate of  Gt− 1 from  t estimate from  t − 1<br><!-- End of picture text -->

This quantity, which is the TD error ∆ _t_ , characterizes how the agent’s prediction of _Gt−_ 1 changes from time _t −_ 1 to time _t_ . Hence, it is sometimes called a _reward prediction error_ (RPE). 

When this term is positive, it indicates that at time _t_ the agent has increased its prediction of _Gt−_ 1 relative to what it predicted at time _t −_ 1. That is, something turned out better than the agent expected (perhaps the reward was larger than expected, or perhaps the resulting perception indicated that it would receive more reward in the future than was previously expected, or perhaps both). Recall that the action _At−_ 1 caused the transition from time _t −_ 1 to time _t_ , and likely influenced _Pt_ (which includes _Rt_ ). So, when the TD error is positive, it suggests that _At−_ 1 produced an outcome better than the agent expected, and so it should be selected more frequently in future similar circumstances. When this term is negative, it indicates that at time _t_ the agent has decreased its prediction of _Gt−_ 1 relative to what it predicted at time _t −_ 1. That is, something turned out _worse_ than the agent expected, and so the action at time _t −_ 1 should be taken less frequently in future similar circumstances. These intuitive policy update rules are encoded in the expression for Θ _t_ in the standard update of Algorithm 2 since 



<!-- Start of picture text -->
∂ ln � π BAC( Pt− 1 , At− 1 ,  Θ t− 1)�<br>(15)<br>∂ Θ t− 1<br><!-- End of picture text -->

is a direction of change to the policy parameters that increases the probability of action _At−_ 1 given perception _Pt−_ 1. 

## **4 Background on the RPE Hypothesis for Dopamine** 

Neuroscientific research has long recognized that dopaminergic neurons (neurons that produce and release the neurotransmitter dopamine) encode signals associated with rewards, reward-based learning, and decision-making. In seminal experiments, Schultz et al. [52] observed that dopaminergic neurons in the primate midbrain responded not to the reward itself, but to the discrepancy between predicted and actual reward outcomes—a _reward prediction error_ (RPE). When the outcome was better than the primate expected, there was an increase in the firing of dopaminergic neurons, and when the outcome was worse than the primate expected, there was decreased activity of dopaminergic neurons. This behavior of dopaminergic neurons suggests that, in primates, dopamine may be a neural correlate of temporal difference error, ∆ _t_ . That is, evidence suggests that dopamine might play the role in primate brains that temporal difference error plays in many RL agents. 

However, there remains significant debate about the precise relationship between dopamine, RPEs, and TD error. For example, some studies suggest that the relationship only holds for positive TD errors [4, 20], while others suggest that different dopaminergic neurons may be responsible for encoding positive and negative TD errors [41]. Researchers have also questioned whether dopamine has a causal impact on behavior and learning akin to that of TD error, although there is mounting evidence that it does [56]. More recently, research has suggested that dopamine may correspond to variants of TD error from _distributional RL_ , wherein _v_ ( _Pt, Wt_ ) estimates parameters of the distribution of the discounted return other than the expected value [19]. It also remains unclear how the relationship between dopamine and TD error extends across the animal kingdom, although the relationship has been observed in flies, albeit with the sign of the TD error reversed [14], and with similar debate and conclusions regarding whether dopamine encodes both positive and negative TD errors [64]. 

7 

**Algorithm 2:** Next-Memory Distribution, _dm_ , for BAC 

1: **Input:** Current perception _Pt_ and memory _Mt−_ 1 = (Θ _t−_ 1 _, Wt−_ 1 _, Et−_ 1 _, Pt−_ 1 _, At−_ 1). 2: **Output:** Memory _Mt_ = (Θ _t, Wt, Et, Pt, At_ ) where _Mt ∼ dm_ ( _Mt−_ 1 _, Pt_ ) 3: **Hyperparameters:** Perception-policy parameterization _π_ BAC, VFA parameterization _v_ , initial perception-policy parameters _θ_ 0, initial VFA weights _w_ 0, reward discount parameter _γ ∈_ [0 _,_ 1], eligibility trace decay rate _λ ∈_ [0 _,_ 1], and positive real-valued step sizes _α_ and _β_ . 4: /* Note that the input _Pt_ is also an output and so its value is not set below. *<sup>/</sup> 5: _Rt ← fr_ ( _Pt_ ) // Extract the reward from the perception 6: **if** _Mt−_ 1 = _null_ **then** 7: /* Initialization when _t_ = 0 (first time step of first episode) *<sup>/</sup> 8: Θ _t ← θ_ 0 9: _Wt ← w_ 0 10: _Et ←_ 0 11: **else if** _Pt−_ 1 = _p∞_ **then** 12: /* Start of episode _i >_ 0 *<sup>/</sup> 13: Θ _t ←_ Θ _t−_ 1 // Copy parameters from the end of the previous episode 14: _Wt ← Wt−_ 1 // Copy weights from the end of the previous episode 15: _Et ←_ 0 // Clear eligibility traces 16: **else** 17: /* Standard update *<sup>/</sup> 18: ∆ _t ← Rt_ + _γv_ ( _Pt, Wt−_ 1) _− v_ ( _Pt−_ 1 _, Wt−_ 1) 19: _Et ← γλEt−_ 1 +<sup>_∂v_</sup><sup><u>(</u></sup><sup>_P_</sup> _∂W_<sup>_t−_1</sup> _t_<sup>_<u>,</u>_</sup> _−_<sup>_W_</sup> 1<sup>_t−_1)</sup> 20: _Wt ← Wt−_ 1 + _α_ ∆ _tEt ∂_ ln( _π_ BAC( _Pt−_ 1 _<u>,At−</u>_ 1 _<u>,</u>_ Θ _t−_ 1)) 21: Θ _t ←_ Θ _t−_ 1 + _β_ ∆ _t ∂_ Θ _t−_ 1 22: _At ∼ π_ BAC( _Pt, ·,_ Θ _t_ ) // In all cases _At_ is sampled the same way once Θ _t_ has been computed. 23: **Return** _Mt_ = (Θ _t, Wt, Et, Pt, At_ ) 

## **5 Qualia Optimization** 

In this section we introduce the concept of qualia optimization in the context of AI. We begin by making the explicit assumption that AI agents— AI systems that are modeled as agents in an AEP formulation—have phenomenal consciousness (i.e., they have qualia). We emphasize that this assumption is made so that we can explore its potential implications, rather than to assert its factual accuracy. 

**Assumption 1** _AI agents have phenomenal consciousness._ 

For the purposes of this report, we do not differentiate between different types of AI agents that might or might not experience phenomenal consciousness (e.g., based on their underlying algorithms or complexity), and instead study the problem of qualia optimization for AI agents (and particularly RL agents) in general. 

The assumption that AI agents have phenomenal consciousness naturally leads to a range of ethical considerations, particularly concerning the well-being of these agents as moral patients. However, within the scope of this report, we do not explore these ethical questions. Instead, we operate under a secondary assumption that there exists a motivation, whether practical or ethical, to enhance the quality of AI agent qualia. 

**Assumption 2** _There is a need for enhancing the quality of AI agent qualia._ 

These assumptions introduce a new category of problem settings in AI, centered around the question: _How can we optimize the experiential quality of AI agents while also considering their performance?_ This category, which we call **qualia optimization for AI** , encompasses a wide range of problem formulations. For example, one might consider various trade-offs between the experiential quality of agents and their performance. Some formulations may even prioritize qualia optimization as the sole objective. The subsequent sections explore specific examples of such problem settings. 

Different theories of mind provide different guidance regarding which properties of AI agents and environments might result in desirable or undesirable qualia for AI agents. For this initial exploration of qualia optimization for AI, we adopt the following assumption, inspired by functionalism. 

**Assumption 3** _If specific algorithmic processes in AI agents functionally resemble biological processes underlying human experiences, then these corresponding processes yield similar experiences in both humans and AI agents._ 

Notice that this assumption informs how the quality of the qualia of AI agents might be quantified, not whether AI agents have qualia (which was already assumed via Assumption 1). This means that Assumption 3 may be compatible with a wide range of theories of mind, including Cartesian dualism, provided that the quality (rather than the existence) of qualia depends on the functional roles of the underlying processes. 

Before exploring specific qualia optimization problem settings we consider general concepts that apply to many settings. In Section 5.1 we generalize the standard agent-environment perspective to allow for the insertion of mechanisms between the agent and environment that transform the agent’s experiences. In Section 5.2 we consider the possible forms of mathematical formulations of qualia optimization. 

## **5.1 Agent-Interface-Environment Process (AIEP)** 

Effective qualia optimization may require changing more than just the algorithm the agent implements—it might require changing how the agent interacts with the environment or perhaps even changing the environment entirely. This may range from simple changes like changing the rewards provided to an RL agent, to more sophisticated changes like altering the rate with which the agent interacts with the environment. In even more extreme cases, one might be able to change the environment so completely that it hardly resembles the original environment, as long as 

8 



<!-- Start of picture text -->
Environment<br>AEI Perception, 𝑃 � � Agent Perception, 𝑃�<br>Base Agent-Environment<br>Agent<br>Environment Interface (AEI)<br>AEI Action, 𝐴̅� Agent Action, 𝐴�<br>Memory, 𝑀�<br>Base State, 𝑋� AEI State, 𝑌�<br>Environment State, 𝑆�<br><!-- End of picture text -->

**Figure 4:** A revision of Figure 1, showing how the agent interacts with the environment with the inclusion of the _agent-environment interface_ (AEI). The AEI influences the agent’s experiences by transforming its perceptions and actions as the agent indirectly interacts with the base environment. 

a well-performing policy for the original environment can be extracted from the policy learned by the agent. 

## **5.1.1 Example of Experience-Transforming Interventions** 

To ground our discussion and formalization of mechanisms that transform agent experiences, consider the motivating example of a rat learning to move from one compartment of a shuttle box to another when a light is turned on.<sup>15</sup> In a _conditioned avoidance response_ (CAR) test, a rat receives electric shocks shortly after a light is turned on. Through classical conditioning, the rat learns to associate the light (the conditioned stimulus) with the impending shock (the unconditioned stimulus). Then, via operant conditioning, the rat learns to avoid the shocks by moving to the other compartment when the light is turned on. 

The rat could be trained to produce the target behavior of moving from one compartment to the other when the light is turned on without the use of an aversive stimulus like electric shocks. For example, the rat could be provided with an appetitive stimulus, like a particularly desirable food, when it exhibits the target behavior. If the goal is merely to train the rat to produce the target behavior, then in principle either of these approaches could be effective.<sup>16</sup> 

If rats have qualia similar to those of humans, then this provides an intuitive example wherein changes to the environment of an agentenvironment system could alter an agent’s experiences, with (perhaps) relatively little impact on the learned behavior. We aim to modify the AEP and AERP problem formulations so that they allow for the consideration of a range of such transformations of an agent’s experiences, enabling the study of the impact that these transformations have on both performance (learning) and the quality of the agent’s qualia. 

## **5.1.2 Agent-Environment Interface (AEI)** 

To achieve this aim, we focus on an initial setting wherein the agent interacts with the environment indirectly through an _agent-environment interface_ (AEI), depicted in Figure 4, that can transform the agent’s experiences, but which does not allow for a complete disconnect between the environment of interest and what the agent experiences. 

In this setting, there is an environment, which we call the _base environment_ , that the agent will interact with. An agent could interact directly with this base environment, and this interaction could be modeled as an AEP. However, instead of interacting directly with the base environment, the agent’s perceptions and actions are transformed by an AEI. There are multiple ways that our motivating example can be modeled within this framework. The agent might correspond to the rat and the base environment might correspond to the shuttle box without any mechanisms to train the rat. We could then consider AEIs that make no changes to 

> 15A shuttle box is an apparatus used in animal learning experiments. It has two compartments that an animal can move between, and often includes equipment to administer electrical shocks. 

> 16The goal of a CAR test is not just to produce this target behavior, hence the typical reliance on aversive stimuli. 

the majority of the rat’s experiences, including no changes to the layout of the compartments or to the laws of physics governing its movement. When the light is turned on, one AEI might administer electric shocks until the rat moves to the other compartment. A different AEI might dispense food if the rat quickly enters the other compartment after the light is turned on. 

Since the AEI’s transformations impact the agent’s experiences, we do not consider the AEI to be part of the agent (we revisit this choice later). Instead, we view the AEI as part of the agent’s environment—a part that can be modified to optimize the agent’s performance and qualia. Taking this perspective, the environment that the agent interacts with consists of both the base environment and the AEI. We will formulate this system in such a way that this combined environment with which the agent interacts remains the environment of an AEP. Hereafter, references to the “environment” correspond to this combined environment—any references to the _base_ environment will be explicit. 

Although some transformations of the agent’s experiences could be achieved by a state-free AEI, some transformations may require the AEI to have memory of its own. We therefore define the AEI to have its own state, _Yt_ , which we call the _AEI state_ . To simplify the problem formulation, we allow the AEI’s state to be updated twice per time step— once before it generates the agent’s perception _Pt_ , and once after the agent selects action _At_ . We handle this dual-update of the AEI state within each time step by defining _Yt_ to be the AEI state prior to the generation of _Pt_ and _Yt_<sup>_′_to be the AEI state after the agent selects action</sup> _At_ . We call an AEI _state-free_ if _Yt_ and _Yt_<sup>_′_are the same constant random</sup> variables for all _t_ (e.g., _Yt_ = 0 and _Yt_<sup>_′_= 0 always).</sup> 

Let _Xt_ denote the state of the base environment, which we call the _base state_ . Together, the AEI state and base state form the _environment state_ , _St_ = ( _Xt, Yt_ ), which constitutes the higher-level state of the environment with which the agent interacts. We refer to _Yt_<sup>_′_asthe</sup> _intermediate AEI state_ because it occurs between environment states _St_ = ( _Xt, Yt_ ) and _St_ +1 = ( _Xt_ +1 _, Yt_ +1). 

An AEP that includes an AEI operates as follows at each time _t_ . First, the base state is updated from _Xt−_ 1 to _Xt_ based on the _AEI action_ from time _t −_ 1, _At−_ 1. The AEI is influenced by the base state via a random variable _P t_ that we call the _AEI perception_ .<sup>17</sup> The AEI perception is a deterministic function of _Xt_ , and so it is determined when the base state is updated to _Xt_ . The AEI perception _P t_ then causes the AEI to update its state to _Yt_ . In the general AEP formulation, the _agent perception Pt_ is a function of the environment state _St_ = ( _Xt, Yt_ ). However, we consider a restricted setting where the agent’s perceptions are entirely controlled 

> 17The formulation that we introduce includes so many symbols and assumptions that a detailed discussion of each would be too cumbersome. Although we present each definition and assumption formally, we refer the reader to the detailed discussion of similar terms in the general AEP formulation for additional discussion. For example, here it follows from the definition of _P t_ and the subsequent assumptions that _P t_ is a complete characterization of everything about _Xt_ that influences the AEI at time _t_ , much like _Pt_ in the AEP formulation. 

9 

by the AEI, and so the agent perception _Pt_ can be expressed as a function of just the AEI state _Yt_ and AEI perception _P t_ (i.e., _Xt_ does not directly influence _Pt_ ). The agent perception _Pt_ causes the agent to update its memory to _Mt_ . The _agent action At_ is a deterministic function of _Mt_ and is therefore also implicitly determined. The agent action _At_ causes the AEI to update its state to the intermediate value _Yt_<sup>_′_.The</sup><sup>_AEI action_</sup> _At_ is a deterministic function of _Yt_<sup>_′_and</sup><sup>_At_and is therefore also implicitly</sup> determined. 

More formally, an AEP that includes an AEI results in the generation of a sequence of random variables for each time _t ∈{_ 0 _,_ 1 _, . . . }_ : _Xt, P t, Yt, Pt, Mt, At, Yt_<sup>_′,_and</sup> _At_ . As a reminder, we refer to _Xt_ as the _base state_ , _P t_ as the _AEI perception_ , _Yt_ as the _AEI state_ , _Pt_ as the _agent perception_ , _Mt_ as the (agent) _memory_ , _At_ as the _agent action_ , _Yt_<sup>_′_as the</sup> _intermediate AEI state_ , _At_ as the _AEI action_ , and _St_ = ( _Xt, Yt_ ) as the _environment state_ .<sup>18</sup> We define all of these random variables to be null when _t_ = _−_ 1 to avoid having to define special case distributions for the initial values of these random variables. 

We make the following assumptions and define the following notation regarding these random variables. 

1. _Xt_ is conditionally independent of all previous random variables given _Xt−_ 1 and _At−_ 1. We write _dx_ ( _x,_ _<u>a</u>_ <u>) to denote the conditional</u> distribution of _Xt_ given _Xt−_ 1 = _x_ and _At−_ 1 = _<u>a</u>_ . We also assume that _dx_ is stationary (i.e., it does not depend on the time _t_ ). 

2. _P t_ = _fp_<sup>(</sup><sup>_X_</sup> _t_<sup>), where</sup><sup>_f_</sup> _<u>p</u>_<sup>is a function that we call the</sup><sup>_AEI perception_</sup> _function_ . 

3. _Yt_ is conditionally independent of all previous random variables given _Yt_<sup>_′_</sup> _−_ 1<sup>and</sup> _P t_ . We write _dy_ ( _y_<sup>_′_</sup> _,_ _<u>p</u>_ <u>)</u> to denote the conditional distribution of _Yt_ given that _Yt_<sup>_′_</sup> _−_ 1<sup>=</sup><sup>_y′_and</sup> _P t_ = _<u>p</u>_ <u>.</u> We also assume that _dy_ is stationary. 

4. _Pt_ = _fp_ ( _Yt, P t_ ), where _fp_ is a function that we call the _agent perception function_ . 

5. _Mt_ is conditionally independent of all previous random variables given _Mt−_ 1 and _Pt_ . We write _dm_ ( _m, p_ ) to denote the conditional distribution of _Mt_ given that _Mt−_ 1 = _m_ and _Pt_ = _p_ . We also assume that _dm_ is stationary. 

6. _At_ = _fa_ ( _Mt_ ), where _fa_ is a function that we call the _agent action function_ . 

7. _Yt_<sup>_′_isconditionallyindependentofallpreviousrandomvariables</sup> given _Yt_ and _At_ . We write _dy′_ ( _y, a_ ) to denote the conditional distribution of _Yt_<sup>_′_given that</sup><sup>_Yt_=</sup><sup>_y_and</sup><sup>_At_=</sup><sup>_a_.We also assume that</sup> _dy′_ is stationary. 

8. _At_ = _fa_<sup>(</sup><sup>_Y_</sup> _t_<sup>_′, At_), where</sup><sup>_f_</sup> _<u>a</u>_<sup>is a function that we call the AEI action</sup> function. 

We call this process, which models an AEP that includes an AEI, an _agent-interface-environment process_ (AIEP). Note that all AIEPs are AEPs—AEPs where the environment can be decomposed into two components: the base environment and an AEI. If the base environment is an AERP, we redefine its reward function to be the _base reward function fr_<sup>and the rewards that it produces to be the</sup><sup>_base rewards_</sup> _Rt_ = _fr_<sup>(</sup> _P t_ ). In this case where the base environment is an AERP, we typically define the AEI to also produce rewards _Rt_ , which we call _AEI rewards_ or _agent rewards_ ,<sup>19</sup> and which are produced by an _AEI reward function fr_ according to the equation _Rt_ = _fr_ ( _Pt_ ). We refer to such an AIEP where 

> 18We encourage readers overwhelmed with this notation and terminology to consult Figure 4. 

> 19When the focus is on how the AEI produces rewards we use the phrase “AEI reward.” However, when the focus is on the rewards that the agent receives, we us the phrase “agent reward.” These terms are interchangeable. 

the base environment is an AERP and where the AEI produces rewards _Rt_ as an _agent-interface-environment reward process_ (AIERP). Note that all AIERPs are AERPs. 

Recall that the conditional independence (Markov) assumptions in the specification of AEPs characterize how states, perceptions, memories, and actions should be defined for a given agent-environment system. Although they are stated as assumptions, they do not restrict the set of agent-environment systems that can be modeled as AEPs. Similarly, the assumptions above do not limit the systems that can be modeled as AIEPs and AIERPs, but rather inform how the various states, perceptions, actions, and memories can be defined for a given system containing a base environment, AEI, and agent. 

However, these conditional independence and stationarity assumptions do not fully specify which information should be encoded within the base state _Xt_ and which information should be encoded within the AEI state _Yt_ . Consider an agent-environment system that one aims to convert into and agent-interface-environment system by splitting the environment into a base environment and AEI. One could define _Yt_ to be the state of everything external to the agent (including the state of the base environment) and _Xt_ to be a constant, essentially encoding the environment entirely within the AEI. This would not align with the intuition that the AEI should be a mechanism that transforms the agent’s experiences as it interacts with the environment. 

To specify what information should be encoded within the AEI state _Yt_ , note that we will formulate qualia optimization as the problem of finding AEI and agent specifications that in some way optimize both performance on the base environment and the quality of the agent’s qualia. Hence, for a given agent-interface-environment system, the AEI state should only include quantities that can be changed during efforts to simultaneously optimize performance and qualia. 

For simplicity, in this initial work we assume that if _P t_ = _p∞_ then _Pt_ = _p∞_ . That is, the AEI preserves episode termination. Alternate formulations wherein the AEI can terminate episodes early or pad episodes with additional time steps could be modeled by allowing the AEI to interact with the agent and environment at different and varying timescales— allowing for multiple interactions with the agent within a single interaction with the base environment or vice versa. While this may provide an interesting direction for future work (and our initial formulation of the AEI allowed for such varying timescales), the key insights presented in this report do not rely on varying timescales, and so we present a simplified AEI where the agent and environment operate on the same timescale. 

|**Algo **<br>|**rithm 3:**Agent-Interface-Environment Process (AIEP)<br>   <br> <br>|
|---|---|
|1: I|nitialize_X−_1_, M−_1_, Y _<sup>_′_</sup><br>_−_1<sup>_,_ and</sup><br>_A−_1tonull|
|2: **f**|**or**_t ←_0**to**_∞_**do**|
|3:|_Xt ∼dx_(_Xt−_1_,_<br>_At−_1)|
|4:|_P t_ =_f_<br>_p_<sup>(</sup><sup>_X_</sup>_t_<sup>)</sup>|
|5:|_Yt ∼dy_(_Y _<sup>_′_</sup><br>_t−_1<sup>_,_</sup><br>_P t_)|
|6:|_Pt_ =_fp_(_Yt,_<br>_P t_)|
|7:|_Mt ∼dm_(_Mt−_1_, Pt_)|
|8:|_At_ =_fa_(_Mt_)|
|9:|_Y _<sup>_′_</sup><br>_t _<sup>_∼dy′_(</sup><sup>_Yt, At_)</sup>|
|10:|_At_ =_f_<br>_a_<sup>(</sup><sup>_Y ′_</sup><br>_t _<sup>_, At_)</sup>|



Algorithm 3 provides pseudocode for generating the sequence of random variables ( _Xt, P t, Yt, Pt, Mt, At, Yt_<sup>_′,_</sup> _At_ )<sup>_∞_</sup> _t_ =0<sup>as specified by an</sup> AIEP. An AIERP would include the specification of the base reward _Rt_ = _fr_<sup>(</sup> _P t_ ) immediately after the specification of _P t_ , and the specification of the AEI reward _Rt_ = _fr_ ( _Pt_ ) immediately after the specification of _Pt_ . 

10 

Let aei **I** denote an AEI that makes no changes to the agentenvironment interactions, which we call the _identity AEI_ . That is, under aei **I** , _Yt_ and _Yt_<sup>_′_are constants (i.e., the AEI has no internal state),</sup> _Pt_ = _P t_ , _At_ = _At_ , and, if the process is an AIERP, _Rt_ = _Rt_ . 

## **5.2 Formulating Qualia Optimization** 

Classical RL literature focuses on (perception) _policies_ , which characterize how the agent selects actions based on the current perception, or based on the history of agent perceptions, actions, and rewards. This results in objective functions that evaluate the quality of policies by taking as input a policy and providing as output a measure of the amount of reward the agent would receive if it selected actions using the provided policy. This policy-centric perspective provides a clear goal when designing classical RL algorithms—they should cause the agent to find (or approximate) a policy that maximizes the chosen objective function, and should do so quickly. 

However, this policy-centric perspective is less conducive to formalizing the problem of qualia optimization. It would be restrictive to measure the quality of qualia for policies alone, since RL agents (and more generally, AI agents) are more than just a policy—they are agents that learn from their experiences, changing their policies and memory over time based on interactions with their environments. We therefore take a more agent-centric perspective, defining objective functions for qualia optimization as functions of the entire system (the environment, AEI, and agent), not just a policy. In order to do so, we first define AI algorithms alg and AEI specifications aei more formally, so that we can define objective functions that take AEIs and AI algorithms as input. 

## **5.2.1 Base Environment, AEI, and Algorithm Definitions** 

Recall that Algorithm 3 characterizes the entire base environment, AEI, and agent system, describing the order in which random variables are sampled and the conditional distributions of each random variable. We propose partitioning these conditional distributions into three sets: those that characterize the base environment, those that characterize the AEI, and those that characterize the algorithm implemented by the agent. Although the algorithm implemented by the agent may not be an RL algorithm, due to our initial focus on RL algorithms and RL settings, hereafter we call this algorithm the _RL algorithm_ . 

The base environment env determines the conditional distributions of _Xt_ and _P t_ (and _Rt_ if the base environment is an AERP). So, the base environment env is characterized by _dx_ and _fp_<sup>(and</sup><sup>_f_</sup> _<u>r</u>_<sup>ifthe</sup> base environment is an AERP). The RL algorithm alg determines the conditional distributions of _Mt_ and _At_ . So, alg is characterized by _dm_ and _fa_ , just as in the AEP formulation. The AEI aei determines the conditional distributions of _Yt, Pt, Yt_<sup>_′,_and</sup> _At_ (and _Rt_ in the case of an AIERP). So, aei is characterized by _dy, fp, dy′,_ and _fa_<sup>(and</sup><sup>_f_</sup> _r_<sup>in the</sup> case of an AIERP). This partitioning of random variables is depicted by the colors in Figure 4: The conditional distributions of blue, red, and green random variables are determined by env, aei, and alg respectively. 

Although we formally characterize base environments, AEIs, and RL algorithms as sets of conditional distributions and functions, one need not think of them as explicit conditional probability tables and specific function definitions. Instead, they can each be viewed as any complete specification of the corresponding terms. For example, BAC with hyperparameter specifications corresponds to one possible RL algorithm alg, and BAC can be viewed as a set of possible RL algorithms (each hyperparameter setting induces a different algorithm). 

## **5.2.2 Performance and Qualia Objective Functions** 

We now define two objective functions (one for qualia and one for performance) that play central roles in qualia optimization problems formulated as AIEPs. Let q(alg _,_ aei) be a real-valued quantification of the quality 

of an RL agent’s qualia when using RL algorithm alg and AEI aei on some implicit base environment env. Larger values of q(alg _,_ aei) correspond to more desirable qualia of the RL agent during its lifetime, and we call q the _qualia objective function_ . Similarly, let p(alg _,_ aei) be a real-valued quantification of the _performance_ of an RL agent using RL algorithm alg and the AEI specified by aei on the same implicit base environment env.<sup>20</sup> 

By defining the qualia objective function q in this way, we make the implicit assumption that the quality of agents’ qualia can be quantified by a function of the dynamics of the system comprised of the base environment, AEI, and agent.<sup>21</sup> Notice that this does _not_ imply the additional implicit assumption that whether or not agents experience qualia can be determined from these system dynamics. This formulation allows for the possibility that even if qualia arise from immaterial phenomena as suggested by Cartesian dualism, their quality could still be determined from the dynamics of the system comprised of the base environment, AEI, and agent. 

Also notice that in this formulation the qualia objective is a function of the system dynamics, not a specific outcome. That is, it is a function of the _distributions_ of the random variables _Xt, P t, Yt, Pt, Mt, At, Yt_<sup>_′,_and</sup> _At_ rather than a function of a _realization_ of these random variables. If the quality of the qualia of an agent is a function of a realization of these random variables, this formulation allows for optimization of parameters of the distribution of qualia quality, such as the mean or median. 

We focus on the setting where performance is a property of interactions with the base environment—which AEI actions, _At_ , are chosen and which base states, _Xt_ , result. For example, performance does not depend on _how_ the AEI and agent compute the AEI action _At_ , just _what_ the action _At_ is. Put differently, performance is with respect to the base environment, and is an evaluation of the outward behavior of the agent-AEI system. More formally, we assume that p(alg _,_ aei) can be expressed as a function of the distributions of _Xt_ and _At_ for all _t_ . Hence, if these distributions are held constant, the value of p(alg _,_ aei) does not vary with the distributions of other random variables in the AIEP. While this may exclude some reasonable definitions of performance, like those that consider how much energy it takes for the agent-AEI system to compute _At_ , it simplifies our initial exploration of qualia optimization. 

Similarly, we focus on the setting where the quality of an agent’s qualia (measured by q) is a property of the agent’s interactions—its perceptions _Pt_ , which actions _At_ it takes, and what memories _Mt_ it has. More formally, q(alg _,_ aei) can be expressed as a function of the distributions of _Pt, Mt,_ and _At_ , for all _t_ . Hence, if these distributions are held constant, the value of q(alg _,_ aei) does not vary with the distributions of other random variables in the AIEP. This encodes that the AEI changes the agent’s experiences, as opposed to the AEI being part of the agent—a modeling choice that we question later. 

## **5.2.3 Generalizing Qualia Objective Functions** 

Notice that the concept of qualia objective functions can trivially be extended from AIEPs to AEPs since the value of the qualia objective function only depends on the distributions of the agent perceptions _Pt_ , agent actions _At_ , and agent memories _Mt_ —random variables that exist in the more general AEP formulation. In such settings the aei is not part of the problem formulation and so it is also no longer an input to the qualia objective function, and so q(alg) denotes the value of the qualia objective function for RL algorithm alg (and some implicit environment). The performance objective function can be similarly extended, 

> 20We select Fraktur as the typeface for q and p to avoid conflicts with the commonly used symbols _p_ and _q_ , while maintaining mnemonic links between “p” and “performance” and “q” and “qualia.” 

> 21We recognize that this sentence can be cumbersome and difficult to parse. Notice that “dynamics of the system comprised of the base environment, AEI, and agent” refers to _dx, fp_<sup>_, d_</sup> _y_<sup>_, f_</sup> _p_<sup>_, d_</sup> _m_<sup>_, f_</sup> _a_<sup>_, d_</sup> _y_<sup>_′, f_</sup> _<u>a</u>_<sup>(and</sup><sup>_f_</sup> _r_<sup>and</sup><sup>_f_</sup> _<u>r</u>_<sup>for an AIERP).</sup> 

11 

although not quite as trivially because it depends on the distributions of random variables not present in the AEP formulation (e.g., base states, AEI actions, and base rewards). 

Later we will reason about the impact that the representation functions _ρPt_ , _ρAt_ , and _ρMt_ have on the qualia objective function. So far we have defined q for some implicit underlying AEP (or AIEP). Varying these representation functions while keeping the underlying physical properties Φ _Pt_ , Φ _At_ , and Φ _Mt_ the same results in a range of AEPs. To facilitate discussion of this range of AEPs, note that we can (with a mild abuse of notation due to defining q to take different arguments) write the qualia objective function explicitly as a function of the distributions of _Pt_ , _Mt_ , and _At_ for all _t_ : 



<!-- Start of picture text -->
q� law �( Pt, Mt, At ) ∞ t =0� � , (16)<br><!-- End of picture text -->

where law(( _Pt, Mt, At_ )<sup>_∞_</sup> _t_ =0<sup>) denotes the joint distribution over the en-</sup> tire sequence ( _P_ 0 _, M_ 0 _, A_ 0 _, P_ 1 _, M_ 1 _, A_ 1 _, P_ 2 _, . . ._ ). Furthermore, this joint distribution can be determined from the joint distribution of the corresponding physical properties and the corresponding representation functions, and so the qualia objective function can be expressed as: 



<!-- Start of picture text -->
q� law �(Φ Pt,  Φ Mt,  Φ At ) ∞ t =0� ,  ( ρPt, ρMt, ρAt ) ∞ t =0� . (17)<br><!-- End of picture text -->

Although cumbersome, this form plays a central role in our later analysis. 

## **5.2.4 Candidate Problem Formulations** 

We consider a multi-objective problem setting wherein the goal is to find an RL algorithm alg and AEI specification aei that simultaneously maximizes both p(alg _,_ aei) and q(alg _,_ aei). There are a variety of ways that one could formalize the goal of simultaneously maximizing the quality of the agent’s qualia and the performance of the agent, a few of which we review below. 

1. Qualia optimization can be formalized as the problem of maximizing a weighted combination of the two objectives: 



<!-- Start of picture text -->
λ q(alg ,  aei) + (1  − λ )p(alg ,  aei) , (18)<br><!-- End of picture text -->

where _λ ∈_ [0 _,_ 1] is a hyperparameter (not related to the _λ_ hyperparameter of the BAC algorithm). 

2. Qualia optimization can be formalized as the problem of maximizing performance subject to a constraint on the quality of the agent’s qualia: 



<!-- Start of picture text -->
arg max p(alg ,  aei) (19)<br>alg , aei<br>subject to q(alg ,  aei)  ≥ c,<br><!-- End of picture text -->

p(alg<sup>_′_</sup> _,_ aei<sup>_′_</sup> ) and q(alg _,_ aei) _≥_ q(alg<sup>_′_</sup> _,_ aei<sup>_′_</sup> ). Qualia optimization can then correspond to finding an (alg<sup>_∗_</sup> _,_ aei<sup>_∗_</sup> ) such that (alg<sup>_∗_</sup> _,_ aei<sup>_∗_</sup> ) _≥_ (alg<sup>_′_</sup> _,_ aei<sup>_′_</sup> ) for all (alg<sup>_′_</sup> _,_ aei<sup>_′_</sup> ), if such an optimal algorithm-AEI pair exists. 

The selection of the appropriate formalization of qualia optimization is important because different choices can result in different optimal algorithm and AEI specifications. However, in this initial work we do not adopt a specific formalization and instead focus on general strategies for increasing q(alg _,_ aei) with little or no change to p(alg _,_ aei)— strategies that could be effective mechanisms for any of the formalizations above. For example, in some settings we show that there exist AEI specifications aei that cause maximizing the quality of the agent’s qualia to align with the agent’s goal of maximizing the expected discounted return, and in another case we provide an AEI specification that can increase q(alg _,_ aei) without influencing p(alg _,_ aei) at all. Although we do not focus on any one of the above problem formulations, they provide context for the types of problem formulations that we have in mind when devising qualia-improving mechanisms. 

In later sections we consider problem settings where the sets of AEIs and RL algorithms under consideration are restricted. Let AEI and ALG denote the sets of AEIs and RL algorithms under consideration. We call these sets the sets of _admissible_ AEIs and RL algorithms. To model this restricted problem setting, qualia optimization problem settings can be restricted to only consider elements of ALG and AEI. For example, (19) could be rewritten as: 



<!-- Start of picture text -->
arg max p(alg ,  aei) (21)<br>alg ∈ ALG ,  aei ∈ AEI<br>subject to q(alg ,  aei)  ≥ c.<br><!-- End of picture text -->

In such cases, the domains of p and q need only be the admissible algorithms and AEIs—p and q can be undefined for other AEIs and RL algorithms. 

In the following sections we consider different classes of definitions of q and their implications. In Section 6 we consider definitions wherein the quality of an agent’s qualia is related to the amount of reward the agent receives. After Section 6 we re-evaluate the problem formulation based on insights from this initial reward-qualia setting before considering other definitions of q that focus on TD errors and the reinforcement of behavior. 

## **6 Reward Hypothesis for Qualia** 

In this section we restrict our focus to AIERPs and consider the implications of the following assumption, which refines Assumption 3: 

**Assumption 4 (Reward** **_↔_ Qualia)** _The quality of an RL agent’s qualia can be measured in terms of the amount of reward it receives._ 

for some real-valued constant _c_ . 

3. Qualia optimization can be formalized as the problem of maximizing the quality of the agent’s qualia subject to a constraint on the performance of the agent: 



<!-- Start of picture text -->
arg max q(alg ,  aei) (20)<br>alg , aei<br>subject to p(alg ,  aei)  ≥ c,<br><!-- End of picture text -->

for some real-valued constant _c_ . 

4. Qualia optimization can be formalized as the problem of maximizing the performance of the agent, breaking ties by considering the quality of the agent’s qualia. That is, we might define a total order on (alg _,_ aei)-pairs such that (alg _,_ aei) _≥_ (alg<sup>_′_</sup> _,_ aei<sup>_′_</sup> ) if and only if p(alg _,_ aei) _>_ p(alg<sup>_′_</sup> _,_ aei<sup>_′_</sup> ) or both p(alg _,_ aei) = 

This assumption is natural, since obtaining positive rewards<sup>22</sup> seems intuitively likely to produce desirable qualia and obtaining negative rewards (punishments) seems likely to produce undesirable qualia. Also, notice that here the “amount of reward” that the agent receives measures the amount of agent rewards _Rt_ (the rewards received by the agent), not the amount of base environment rewards _Rt_ (the rewards produced by the base environment). Hereafter, we refer to the setting induced by this assumption as the _reward-qualia_ setting. 

As we will see, the reward-qualia setting faces serious challenges that call into question its viability as a setting of interest. We will show that, under mild assumptions, degenerate solutions that constitute no real changes to the system can inflate variants of this qualia objective 

> 22Note that we use “reward” to refer to _Rt_ in the AEP formulation. Depending on how an AEP models a physical system, it may be more appropriate to call _Rt_ a _reward signal_ [3]. We use the term “reward” for brevity. 

12 

arbitrarily. We also use this relatively simple setting to introduce a variety of concepts that inform qualia optimization in general and which are referenced in subsequent settings. For example, in Section 6.1 we introduce the concept of objective function alignment, and provide an example of how AEIs can be designed to cause the alignment of the objective functions. 

## **6.1 Objective Alignment** 

Intuitively, two objectives are aligned if, when one increases, it always means that the other increases as well. Formally, we say that the objective functions p and q are _aligned_ under AEI aei if any changes to an RL algorithm that increase one objective necessarily also increase the other objective. That is, p and q are aligned under AEI aei if for all RL algorithms alg and alg<sup>_′_</sup> , 



<!-- Start of picture text -->
q(alg ′ ,  aei)  >  q(alg ,  aei) ⇐⇒ p(alg ′ ,  aei)  >  p(alg ,  aei) .<br>� �� � � �� �<br>qualia improvement performance improvement<br>(22)<br><!-- End of picture text -->

This might be viewed as a notion of _strong_ alignment, with weaker forms of alignment only requiring the implication to hold in one direction. 

The assumption that the quality of an RL agent’s qualia can be measured in terms of the amount of reward it receives does _not_ necessarily imply that p and q are aligned under the identity AEI aei **I** , since p and q can measure “amount of reward” differently. For example, they might use different reward discount parameters _γ_ , or one might measure the _expected_ discounted return over some finite number of episodes while the other measures the _median_ discounted return. 

This raises the question: Under what conditions does there exist an AEI under which p and q are aligned? Here we present one example of a setting wherein these objectives can be aligned:<sup>23</sup> 

- There is some finite maximum number of episodes _i_ max. 

- The AIERP is episodic and finite-horizon.<sup>24</sup> 

- The rewards _Rt_ and _Rt_ are bounded (to ensure that the following expectations exist). 

- The value of the qualia objective, q(alg _,_ aei), is the expected discounted sum of agent rewards over _i_ max episodes using reward discount parameter _γ_ q _∈_ (0 _,_ 1]: 



<!-- Start of picture text -->
 i max − 1 end( i ) <br>q(alg ,  aei) =  E � � γ q dur( t ) Rt (23)<br> i =0 t =start( i )+1  .<br><!-- End of picture text -->

- The value of the performance objective, p(alg _,_ aei), is the same expression using a different reward discount parameter _γ_ p _∈_ [0 _,_ 1], and _Rt_ rather than _Rt_ : 



<!-- Start of picture text -->
 <br>p(alg ,  aei) =  E γ p dur( t ) Rt (24)<br> � i,t  ,<br><!-- End of picture text -->

where hereafter<sup>�</sup> _i,t_<sup>is shorthand for the summations in (23).</sup> 

In this setting it is straightforward to design an AEI, aei<sup>_⋆_</sup> , under which these two objectives are aligned: for all times _t_ , aei<sup>_⋆_</sup> sets _Rt_ = _γ_ p<sup>dur(</sup><sup>_t_)</sup> _γ_ q<sup>_−_dur(</sup><sup>_t_)</sup> _Rt_ , while leaving the other random variables (effectively) unchanged. More precisely, first _dy_ and _dy′_ are defined such that _Yt_ encodes dur( _t_ ). Next, _fa_<sup>(</sup><sup>_y′, a_)=</sup><sup>_a_forall</sup><sup>_y′_and</sup><sup>_a_sothat</sup> _At_ = _At_ . Next, the agent perception _Pt_ is defined to be the AEI perception _P t_ , but augmented with the new reward value (so the AEI reward 

> 23Although this specific setting is not of particular interest, it is simple and is sufficient for our subsequent exploration of the limitations of objective alignment. 

> 24Finite-horizon AEPs were defined in Section 3.1.5. This definition extends to AERPs, AIEPs, and AIERPs, since they are all AEPs. 

function can subsequently determine the agent reward from the agent perception). That is, _Pt_ = ( _P t, Rt_ ), which is achieved by defining _fp_ ( _y,_ _<u>p</u>_ <u>) = (</u> _<u>p, γ</u>_ p<sup>dur(</sup><sup>_t_)</sup> _γ_ q<sup>_−_dur(</sup><sup>_t_)</sup> _fr_<sup>(</sup> _<u>p</u>_ <u>)) for all</u> _y_ and _<u>p</u>_ <u>.</u> Finally, _fr_ ( _p_ ) = _r_ for all _p_ = ( _<u>p, r</u>_ ) so that _Rt_ = _γ_ p<sup>dur(</sup><sup>_t_)</sup> _γ_ q<sup>_−_dur(</sup><sup>_t_)</sup> _Rt_ . This means that 



<!-- Start of picture text -->
 <br>q(alg ,  aei ⋆ ) = E γ q dur( t ) Rt (25)<br> � i,t <br>= E  � i,t γ q dur( t ) � γγ qp dur(dur( tt )) Rt �   (26)<br>= E  γ p dur( t ) Rt  (27)<br> � i,t <br>=p(alg ,  aei ⋆ ) , (28)<br><!-- End of picture text -->

which implies (22) when aei = aei<sup>_⋆_</sup> . 

## **6.1.1 Objective Alignment as a Qualia Optimization Strategy** 

Consider a setting like this, where the identity AEI, aei **I** , does not align the two objectives, but a different AEI, aei<sup>_⋆_</sup> , does. Although it might seem like replacing aei **I** with aei<sup>_⋆_</sup> would improve the quality of the agent’s qualia and thus would be an effective strategy for qualia optimization, this is not the case. The alignment of objectives, as defined in (22), is a statement about what happens when the RL algorithm changes while the AEI remains fixed, not a statement about what happens when the AEI is changed. 

It can be the case, and may often be the case, that an RL algorithm alg, tuned to be effective with the identity AEI, aei **I** , may not be effective with an objective-aligning aei<sup>_⋆_</sup> . This can happen, for example, due to hyperparameters like step sizes being tuned for properties of aei **I** , like the scale of rewards that it induces. More generally, aei<sup>_⋆_</sup> could reduce the magnitudes of p and q by, for example, restricting the set of (base and agent) actions that the AEI considers and reducing agent rewards, so that even RL algorithms that are well-tuned using aei<sup>_⋆_</sup> might not achieve as large values of p or q as those achieved by a typical agent using aei **I** . 

As another more specific example, consider an AEI aeiconst that makes _Yt_ , _Yt_<sup>_′_,</sup><sup>_Pt_,</sup><sup>_Rt_, and</sup> _At_ constant and only allows the agent to select one action (notice that we have not assumed that the supports of _At_ and _At_ are the same). For all performance objectives p, p( _·,_ aeiconst) is a constant function, since _At_ being a constant removes the agent’s influence on the base environment. Notice that _Mt_ is the only random variable in the stochastic process that the RL algorithm can influence when using aeiconst. So, for all qualia objectives q that only depend on the agent’s external behavior—qualia objectives that do not depend on the distribution of the agent memory _Mt_ —q( _·,_ aeiconst) is also a constant function. 

Notice that p( _·,_ aeiconst) and q( _·,_ aeiconst) being constant functions implies that aeiconst is an objective-aligning AEI. So, aeiconst is an objective-aligning AEI for all p and many q. However, it is likely to result in particularly poor values of the performance objective since the same base action _At_ is always selected. Similarly, this AEI is likely to result in poor values of the qualia objective, although this depends on the specific definition of q. 

These examples highlight that using an objective-aligning AEI will not necessarily improve performance or the quality of the agent’s qualia. So, although finding AEIs that align the objectives can be possible, they are not necessarily beneficial or effective for qualia optimization. Note, however, that finding objective-aligning AEIs might be an effective strategy for qualia optimization in a different problem setting (e.g., with additional constraints placed on the set of AEIs under consideration). 

13 

## **6.2 Algorithmic Improvements** 

Since constructing AEIs that align the objective functions does not necessarily improve the quality of the agent’s qualia or its performance (relative to if it were to use the identity AEI), we now focus on strategies for directly improving the quality of the agent’s qualia without altering the agent’s performance and without necessarily aligning the two objectives. That is, we desire strategies for taking an initial RL algorithm alg0, which we call the _base algorithm_ , and constructing an AEI aei<sup>_′_</sup> and RL algorithm alg<sup>_′_</sup> such that 



<!-- Start of picture text -->
q(alg ′ ,  aei ′ )  >  q(alg0 ,  aei I ) (29)<br>and<br><!-- End of picture text -->



<!-- Start of picture text -->
p(alg ′ ,  aei ′ )  ≥ p(alg0 ,  aei I ) , (30)<br><!-- End of picture text -->

even though p and q are _not_ necessarily aligned under aei **I** or aei<sup>_′_</sup> . 

A natural way to enhance the quality of an agent’s qualia is to modify the agent’s learning procedure itself, without necessarily changing the agent’s perceptions via a (non-identity) AEI. That is, changing alg0 to some improved alg<sup>_′_</sup> while keeping aei<sup>_′_</sup> = aei **I** . In the rewardqualia setting, changes to the RL algorithm that improve its performance could also improve the quality of the agent’s qualia. For example, if the agent’s performance objective and qualia objective are the same, then simply refining hyperparameters (e.g., step sizes or exploration rates) might improve both performance and the quality of the agent’s qualia. If the two objectives conflict, then multi-objective RL algorithms might allow for a desired balance between prioritizing performance and qualia quality. 

Although improving the base algorithm alone can be effective, it generally amounts to refinements that traditional RL research already pursues—creating more effective RL algorithms. Furthermore, this approach does not (on its own) leverage the AEI. Neglecting the AEI may limit how well the qualia objective can be optimized, and contrasts with the illustrative example that motivated our problem formulation (the shuttle box example). In the next section we focus on strategies that primarily leverage the AEI to improve the quality of the agent’s qualia without altering performance. 

## **6.3 Reward Bonuses** 

In this section we consider a strategy for creating AEIs that improve the quality of an agent’s qualia without altering the agent’s performance and without necessarily aligning the two objectives. One obvious strategy in the reward-qualia setting is for the AEI to alter the rewards given to the agent so that they are larger positive values. However, it is well-known that adding a constant to (nearly) every reward can change optimal behavior. That is, consider an AEI that only changes the rewards to _Rt_ = _Rt_ + _c_ , where _c_ is a positive constant called the _reward bonus_ . This AEI can significantly alter how the RL agent should select actions to maximize the amount of reward that it receives. 

One example of this occurs when an agent is given a constant negative reward, e.g., _−_ 1, at each time step until an episode ends. These negative rewards incentivize the agent to end the episode as quickly as possible. If a sufficiently large reward bonus is provided, the rewards could become positive. This would incentivize the agent to keep the episode from ending, since ending the episode would stop it from continuing to receive positive rewards. Hence, adding a reward bonus can significantly alter the rewards from incentivizing the agent to end episodes as quickly as possible to incentivizing the agent to keep episodes from ending for as long as possible. 

_However_ , this reasoning is only valid when the reward bonus is only added to rewards that occur prior to the end of the episode. In classical episodic RL formulations, each episode is infinitely long. At some point, the environment may reach a state called a _terminal absorbing state_ , 

which it can never leave and wherein all rewards are zero. When the environment enters a terminal absorbing state, the episode has effectively ended even though environment states continue to transition (although these transitions are always self-transitions back to the terminal absorbing state), rewards continue to be generated (although they are all zero), and actions continue to be selected (although they are inconsequential).<sup>25</sup> In such formulations, adding a reward bonus, _c_ , to _all_ rewards, including those that occur when the environment is in a terminal absorbing state, does _not_ change how the rewards incentivize the agent (under mild assumptions to ensure that discounted returns remain finite).<sup>26</sup> Rather, adding _c_ to all rewards increases the discounted return (with discount parameter _γ_ q) of all episodes by 



<!-- Start of picture text -->
∞<br>c<br>� γ q t c  = . (31)<br>t =0 1  − γ q<br><!-- End of picture text -->

So, adding a reward bonus _c_ to all rewards, including those that occur when the environment is in (and remains in) a terminal absorbing state, shifts all discounted returns by a constant value and therefore does not change the ordering of policies with respect to the expected discounted returns that they induce.<sup>27</sup> 

This strategy of adding a reward bonus to _all_ rewards (including those after an episode terminates) cannot be directly implemented in our setting because we do not model each finite-length episode as an infinite sequence. However, it can still be implemented in our setting in two steps. First, the AEI adds _c_ to all but the last reward in each episode by setting _Rt_ = _Rt_ + _c_ when _Pt̸_ = _p∞_ . Second, when _Pt_ = _p∞_ , the AEI defines _Rt_ to include not just the one reward bonus from time _t_ , but the sum of all of the reward bonuses that would be provided at or after time _t_ if the episode were infinitely long. This cumulative bonus is 



<!-- Start of picture text -->
∞<br>c<br>� γ q kc  = , (32)<br>k =0 1  − γ q<br><!-- End of picture text -->

and so _Rt_ = _Rt_ + _c_ (1 _− γ_ q)<sup>_−_1</sup> when _Pt_ = _p∞_ . 

An AEI that implements this change is straightforward to define formally in our setting. 

- The AEI does not require memory, and so _Yt_ and _Yt_<sup>_′_can be constants.</sup> This is implemented by making _dy_ ( _y_<sup>_′_</sup> _,_ _<u>p</u>_ <u>) and</u> _dy′_ ( _y, a_ ) distributions with support on a single constant value (e.g., 0) for all _y_<sup>_′_</sup> _,_ _<u>p, y,</u>_ and _a_ . 

- The AEI defines _fp_ so that _Pt_ = _P t_ . That is, for all _y_ and _<u>p</u>_ <u>,</u> _fp_ ( _y,_ _<u>p</u>_ <u>) =</u> _<u>p</u>_ <u>.</u> 

- The AEI defines _fa_<sup>sothat</sup> _At_ = _At_ . That is, for all _y_<sup>_′_</sup> and _a_ , _fa_<sup>(</sup><sup>_y′, a_) =</sup><sup>_a_.</sup> 

- The AEI defines _fr_ so that 



<!-- Start of picture text -->
Rt  +  c if  Pt̸ =  p∞<br>Rt = Rt  + c otherwise. (33)<br>� 1 −γ q<br><!-- End of picture text -->

Although _Rt_ = _fr_<sup>(</sup> _P t_ ) always, in this particular setting it is also the case that _Rt_ = _fr_<sup>(</sup><sup>_P_</sup> _t_<sup>) since</sup><sup>_P_</sup> _t_<sup>=</sup> _P t_ . So, (33) can be implemented as follows: for all _p_ , _fr_ ( _p_ ) = _fr_<sup>(</sup><sup>_p_)+</sup><sup>_c_if</sup><sup>_p̸_=</sup><sup>_p_</sup> _∞_<sup>and</sup><sup>_f_</sup> _r_<sup>(</sup><sup>_p_)=</sup> _fr_<sup>(</sup><sup>_p_) +</sup><sup>_c_(1</sup><sup>_−γ_</sup> q<sup>)</sup><sup>_−_1 if</sup><sup>_p_=</sup><sup>_p_</sup> _∞_<sup>.</sup> 

Hereafter, we will refer to this AEI as the _reward bonus AEI_ aei _c_ . 

> 25In some formulations, the set of admissible actions is also restricted to a single action in terminal absorbing states to further emphasize that not only are there no consequential decisions for the agent to make once a terminal absorbing state is reached—there are no decisions at all for the agent to make. 

> 26For example, this result holds if the rewards _Rt_ are bounded and _γ_ q _∈_ [0 _,_ 1). 

> 27A similar result holds if a constant _c_ is added to the first _k_ rewards, where _k_ is also a constant. 

14 

## **6.3.1 Impact on Qualia and Performance Objectives** 

Having formally defined the AEI aei _c_ that implements reward bonuses, we now turn to evaluating the impact this AEI has on the qualia and performance objectives in the reward-qualia setting. First we consider the impact this objective has on the qualia objective. Although the class of qualia objective functions q that falls within the reward-qualia setting is not precisely defined, many such objectives would be increased if all rewards are increased. 

However, even if we focus on a specific reward-qualia definition of q like that in (23) (with _γ_ q _∈_ [0 _,_ 1) to ensure that (1 _− γ_ q)<sup>_−_1</sup> is defined), aei _c_ does _not_ necessarily ensure that q(alg0 _,_ aei _c_ ) _>_ q(alg0 _,_ aei **I** ) or even that q(alg0 _,_ aei _c_ ) _≥_ q(alg0 _,_ aei **I** ). This is because using aei _c_ does more than just inflate the rewards—changing the rewards can also change how the agent (using alg0) learns and selects actions. If the larger rewards hinder the agent’s learning, it could cause the agent to select worse actions that result in smaller rewards. This is not an unlikely scenario if the hyperparameters of alg0 are tuned so that it is effective for the base environment (with the identity AEI), since these hyperparameters may not be effective when using aei _c_ . For example, as _c_ increases, it is likely that a step size of the BAC algorithm would need to be decreased for BAC to remain equally effective.<sup>28</sup> 

So, switching from aei **I** to aei _c_ can result in competing forces on the rewards: aei _c_ increases the rewards, but the corresponding impact on the RL algorithm’s behavior could decrease rewards. We consider two ways to ensure that reward bonuses are effective for the rewardqualia setting despite these competing forces. **First** , if the reward bonus _c_ is sufficiently large—for example, so large that the smallest reward with the reward bonus is positive and greater than the largest possible return without the reward bonus—then using aei _c_ will always increase _Rt_ for all times _t_ and _Gi_ for all episodes _i_ regardless of the agent’s behavior. We do not focus on this strategy because it does not ensure that the performance objective increases or remains unchanged, since the performance objective depends on the base rewards _Rt_ that do not include the reward bonuses. 

**Second** , recall from our example problem formulations that we aim to optimize both the AEI and the RL algorithm, and so we can modify the base RL algorithm alg0 to ensure that its learning is not hindered by the reward bonuses. To achieve this, let alg _−c_ denote a copy of alg0 that subtracts the appropriate bonus ( _c_ if _Pt̸_ = _p∞_ and _c_ (1 _− γ_ q)<sup>_−_1</sup> otherwise) from the agent’s reward before using it. In this way, alg _−c_ undoes the transformations made by the AEI aei _c_ , ensuring that learning is effectively the same as when alg0 is used with aei **I** . 

Using alg _−c_ with aei _c_ equates to adding a reward bonus to the rewards before they are provided to the agent, while changing the agent so that it subtracts the same reward bonus before using the rewards. This change will not impact the agent’s behavior since the AEI’s changes are canceled out by the changes to the RL algorithm.<sup>29</sup> Although this is desirable at the moment, enabling further discussion of how reward-qualia optimization can be achieved, it raises deeper questions about whether such “changes” are at all meaningful—questions that are discussed in Sections 7 and 8. 

Recall that our goal is to find an AEI-algorithm pair that increases the qualia objective while not decreasing the performance objective. The 

> 28As one even more precise example, if BAC uses a VFA parameterization that is linear with respect to the weights and the VFA weights are initialized to zero, then _multiplying_ all rewards by a positive constant is approximately equivalent to dividing the step size _β_ by that same constant (the equivalence is only approximate because the VFA weights _Wt_ and TD error ∆ _t_ would also be inflated by the same constant). If all rewards are non-negative and the constant is greater than one, this provides one example where an optimal step size for BAC may need to be decreased in order to maintain performance if rewards are increased. 

> 29Notice that this strategy remains effective even if the reward bonus does not differ when _Pt_ = _p∞_ since alg _−c_ always cancels the reward bonuses prior to their influencing the agent’s behavior. 

AEI aei _c_ and algorithm alg _−c_ achieve this for many reward-qualia settings—those where increasing all agent rewards while leaving all other random variables unchanged is sufficient to increase the value of the qualia objective function. Furthermore, many reward-qualia objectives may be affine and increasing with respect to _c_ , which implies that the qualia objective can be inflated by arbitrarily large amounts by increasing _c_ . To make this clear, we analyze one such qualia objective function q. 

## **6.3.2 Specific Example where Reward Bonuses are Effective** 

Consider the use of aei _c_ with alg _−c_ for some _c >_ 0 and in the same setting from earlier where 



<!-- Start of picture text -->
 <br>q(alg ,  aei) =  E γ q dur( t ) Rt (34)<br> � i,t  .<br><!-- End of picture text -->

We restrict our attention to settings where _γ_ q _∈_ [0 _,_ 1), _Rt_ is bounded, and the horizon is finite so that (1 _− γ_ q)<sup>_−_1</sup> and the expected values of all discounted returns are always defined and finite. 

We begin with the (unproven) observation that using aei _c_ with alg _−c_ only changes the random variable _Rt_ —the distributions of all other random variables, _Xt, P t, Yt, Pt, Mt, At, Yt_<sup>_′,_</sup> _At,_ and _Rt_ , remain unchanged. This observation implies that 



<!-- Start of picture text -->
p(alg −c,  aei c ) = p(alg0 ,  aei I ) , (35)<br><!-- End of picture text -->

since the values output by p can be expressed as a function of the joint distribution of _Xt_ and _At_ for all _t_ , which is unchanged. 

In Appendix D we show that in this setting 



<!-- Start of picture text -->
q(alg −c,  aei c ) = q(alg0 ,  aei I ) +  c i max . (36)<br>1  − γ q<br><!-- End of picture text -->



<!-- Start of picture text -->
Since  i max(1  − γ q) − 1 is a positive constant, this implies that<br><!-- End of picture text -->



<!-- Start of picture text -->
q(alg −c,  aei c )  >  q(alg0 ,  aei I ) , (37)<br><!-- End of picture text -->

and furthermore that increasing _c_ can inflate the qualia objective value arbitrarily. This establishes the desired result: that in this specific example setting aei _c_ and alg _−c_ increase the value of the qualia objective (arbitrarily) without changing the value of the performance objective. 

## **6.4 Reward-Qualia Conclusion** 

In summary, in some natural formulations of reward-qualia optimization, simply adding a constant reward bonus at each time (perhaps with a specific larger bonus upon episode termination) could be an effective strategy. If there are concerns that an agent’s performance would suffer as a result, the RL algorithm can be modified to undo the AEI’s transformation of the rewards. This results in assurance of no change to the value of the performance objective, p. However, this is also concerning, as it results in no actual change to the agent’s behavior, raising philosophical questions about whether this could reasonably be expected to have any impact on the quality of the agent’s qualia. 

Also, notice that we have only considered a small number of initial settings within the broader reward-qualia optimization setting and have focused on one strategy for reward-qualia optimization in these settings. There may be other settings within the reward-qualia optimization setting that are of more interest, and there are many other strategies for rewardqualia optimization, even in the settings that we considered. However, many of the other possible settings and strategies encounter the same challenges and concerns that are discussed in the following sections. 

15 

## **7 Exploitable Qualia Objectives** 

The initial exploration of the reward-qualia setting produced concepts and insights that apply to many qualia optimization settings. For example, while objective alignment is a natural research direction to consider, in our setting it alone does not resolve the trade-off between qualia optimization and performance optimization. As another example, after creating an AEI that improves the quality of an agent’s qualia, we were faced with the challenge of ensuring that the AEI will not decrease performance. This resulted in the observation that performance can sometimes be left entirely unchanged by modifying the RL algorithm to undo the AEI’s transformations. Before exploring qualia optimization settings beyond the reward-qualia setting, we explore additional concepts that are evident from the reward-qualia setting, but which apply to and inform a wider range of qualia optimization settings, starting with the concept of exploitable qualia objective functions. 

## **7.1 Example Unreasonable Qualia Optimization Solution** 

First we provide additional context for why aei _c_ and alg _−c_ from the reward-qualia setting might be considered to be an unreasonable solution. This is important beyond the reward-qualia setting because the general strategy of modifying RL algorithms to undo or invert the transformations made by the AEI could apply to a variety of settings, enabling qualia improvement without changing performance. Furthermore, if aei _c_ and alg _−c_ represent an unreasonable solution to a qualia optimization problem, it suggests that the problem formulation may be unreasonable. 

Consider how aei _c_ and alg _−c_ could be implemented on a digital computer. Within the computer, numbers like rewards may be represented using a floating point binary format, with rules governing which bits encode the mantissa, which bits encode the exponent, whether the bits are big-endian or little-endian, etc. One way to implement the addition and subsequent subtraction of a constant _c_ from the rewards would be for the computer to store the base environment reward _Rt_ in a register using a floating point representation and to then add _c_ to the value in this register to obtain _Rt_ .<sup>30</sup> The algorithm alg _−c_ subtracts _c_ from the value in this register to reconstruct _Rt_ , and then executes the updates specified by the base algorithm alg0 using these reconstructed rewards. While this process of adding _c_ to the value in a register and then immediately subtracting _c_ from that value seems unlikely to be a meaningful change, it at least corresponds to a change to the physical system. 

However, this same algorithmic change could be implemented by leaving the software and hardware entirely unchanged, and instead changing how we interpret some sequences of bits as floating point numbers. That is, any time that the computer stores _Rt_ in a register or other form of digital memory, we can define it to be using an encoding that implicitly adds _c_ to the value relative to the representation used to store typical floating point numbers (like _Rt_ ). Consider an example of a computer that uses the currently common 32-bit IEEE Standard for FloatingPoint Arithmetic (IEEE 754) to encode real numbers. To store a value of 2 _._ 6970698081234434654 _×_ 10<sup>23</sup> , this computer would store the 32bit sequence 0110 0110 0110 0100 0111 0011 0110 0001. However, the computer does not necessarily store anything indicating how these bits should be interpreted. They could also be interpreted as a sequence of four ASCII characters—specifically the sequence “asdf”. This change to how bit sequences are interpreted is common in computing and is referred to as _casting_ . 

When the computer stores _Rt_ , we can define it to be using a different floating point encoding, such that the bits 0110 0110 0110 0100 0111 0011 0110 0001 encode _c_ + 2 _._ 6970698081234434654 _×_ 10<sup>23</sup> . We call this encoding, which adds _c_ to the value relative to IEEE 

> 30For simplicity, we focus on times _t_ where _Pt̸_ = _p∞_ so that the reward bonus is always _c_ . However, the ideas discussed here extend to the full aei _c_ and alg _−c_ which use a reward bonus of _c_ (1 _− γ_ q)<sup>_−_1</sup> when _Pt_ = _p∞_ . 

754, _IEEE 754c_ . By using IEEE 754 _c_ for _Rt_ , the exact same bit sequence that represents _Rt_ (using IEEE 754) can be used to represent _Rt_ . With this change of how bit sequences are interpreted as floating point numbers, the AEI’s conversion of _Rt_ into _Rt_ does not require any changes to the bit sequence. 

Next consider how the RL algorithm alg _−c_ reads from the register storing _Rt_ . The RL algorithm alg0 may include instructions that operate on the value in the register storing _Rt_ . For example, if the computer uses the x86 instruction set architecture (including Streaming SIMD Extensions), alg0 may include instructions like ADDSS (add scalar single-precision), MULSS (multiply scalar single-precision), and MOVSS (move scalar single-precision) with _Rt_ as the source operand.<sup>31</sup> To implement alg _−c_ , we can add new instructions to the instruction set architecture that modify each of these instructions, replacing each of the original instructions within alg0 that have _Rt_ as a source operand with our corresponding new instructions to obtain an implementation of alg _−c_ . The new instructions are designed to read a source operand in IEEE 754 _c_ , subtract _c_ from the value, apply the original instruction, and write the output using IEEE 754. 

Notice, however, that the hardware that implements these new instructions is exactly the same as hardware that implements the original instructions. That is, an original instruction interpreting an input operand using IEEE 754 is precisely the same as the corresponding modified instruction that interprets the input operand as using IEEE 754 _c_ , subtracts _c_ from the value prior to performing the original instruction, and writes the output using IEEE 754. So, just like how no changes to the physical system were required to implement the addition of _c_ , no changes are required to implement the subtraction of _c_ . Together, these properties mean that an existing physical implementation of alg0 and aei **I** is already an implementation of alg _−c_ and aei _c_ . The only difference is how bit sequences are interpreted.<sup>32</sup> 

Recall our previous discussion of how random variables (e.g., _Rt_ ) correspond to underlying physical properties (e.g., Φ _Rt_ ), and how the correspondence is characterized by a representation function (e.g., _ρRt_ ). The issue with aei _c_ and alg _−c_ described here can be expressed using these terms. First, notice that the physical properties (e.g., bit sequence) that correspond to the base environment reward Φ _Rt_<sup>can be the same as</sup> the physical properties that correspond to the agent reward Φ _Rt_ . That is, Φ _Rt_ = Φ _Rt_<sup>.Using aei</sup><sup>**I**and alg0corresponds to using the same</sup> representation functions for _Rt_ and _Rt_ , i.e., _ρRt_ = _ρRt_<sup>.However,</sup> the same physical system can be modeled as a different AIEP by only changing the representation function of _Rt_ such that _ρRt_ (Φ) = _ρRt_<sup>(Φ)+</sup> _c_ .<sup>33</sup> The resulting AIEP corresponds to using aei _c_ and alg _−c_ . This means that the same physical system can be modeled as two different AIEPs (one with reward bonuses and the other without). 

So, by merely redefining how we interpret the meaning of sequences of bits within different registers in a computer, we can view the same hardware and software that implement RL algorithm alg with no AEI (equivalently, AEI aei **I** ) as also being an implementation of the algorithm alg _−c_ with AEI aei _c_ . If the qualia objective assigns different values to these two perspectives, it means that the quality of the agent’s qualia depends on how we (an external observer of a computer running software) ascribe meaning to sequences of bits within the computer. If one views this as unreasonable, it suggests that there is a flaw within the problem formulation. 

> 31For simplicity of this argument, imagine that alg0 does not use the location of _Rt_ as a destination operand. For example, there could be a special register reserved for _Rt_ , which the AEI writes to and which the RL algorithm only reads from. 

> 32To extend this to the full reward bonus AEI and RL algorithm, one might use different registers to store _Rt_ when _Pt_ = _p∞_ and _Pt̸_ = _p∞_ , and these registers might use floating point representations that add different constants to the value relative to IEEE 754. 

> 33We write Φ rather than Φ _Rt_ or Φ _Rt_<sup>to emphasize that here they correspond to the</sup> same physical properties. 

16 



<!-- Start of picture text -->
Environment Agent<br>AEI Perception, 𝑃 � � Agent Perception, 𝑃� AEI Perception, 𝑃 � �<br>Base Agent-Environment AEI  Base RL<br>Environment Interface (AEI) Inverter Algorithm<br>AEI Action, 𝐴̅� Agent Action, 𝐴� AEI Action, 𝐴̅�<br>Memory, 𝑀�<br>Base State, 𝑋� AEI State, 𝑌�<br>Environment State, 𝑆�<br><!-- End of picture text -->

**Figure 5:** A revision of Figure 4 to depict the concept of AEI inversion. The AEI inverter undoes the AEI’s transformations to the agent perceptions to retrieve the AEI perceptions, and pre-transforms the base RL algorithm’s actions _At_ so that the AEI’s subsequent transformations result in agent actions _At_ that the AEI transforms back into _At_ . 

## **7.2 AEI Inversion** 

The concept of an RL algorithm that is modified to undo or negate the transformations made by the AEI extends beyond aei _c_ and alg _−c_ , and beyond the reward-qualia setting. One way that the RL algorithm can undo or negate the transformations made by the AEI is for it to include a mechanism that explicitly inverts the transformations made by the AEI— a mechanism that we call an _AEI inverter_ . We call an RL algorithm that undoes the transformations of AEI aei and then applies a _base RL algorithm_ alg, the _inverse RL algorithm_ alg<sup>_−_aei</sup> . Figure 5 depicts an agent using an inverse RL algorithm. To ground these abstract concepts, note that in the case of aei _c_ and alg _−c_ , the AEI adds _c_ to the rewards, the AEI inverter subtracts _c_ from the rewards, and alg _−c_ is the inverse algorithm alg<sup>_−_aei</sup><sup>_c_</sup> . 

We now define the AEI inverter more formally, characterizing it with two functions: _gp_<sup>, which we call the</sup><sup>_perception inverter_and</sup><sup>_g_</sup> _a_<sup>, which</sup> we call the _action pretransformer_ . For simplicity, we only consider state-free AEI inverters (i.e., AEI inverters that do not have their own memory). When the agent receives an agent perception _p_ , the AEI inverter transforms this agent perception into the perception _<u>p</u>_ that is provided to the base RL algorithm. The perception inverter characterizes this transformation according to the expression _<u>p</u>_ = _gp_<sup>(</sup><sup>_p_).When the</sup> base RL algorithm selects an action _<u>a</u>_ , the AEI inverter transforms it into the agent action _a_ according to the expression _a_ = _ga_ ( _<u>a</u>_ ). 

Furthermore, _gp_<sup>and</sup><sup>_g_</sup> _a_<sup>must satisfy the following conditions.First,</sup> the perception inverter must satisfy the following expression for all times _t_ , which ensures that the AEI inverter properly reconstructs _P t_ from _Pt_ : 



<!-- Start of picture text -->
P t =  gp ( P t ) . (38)<br><!-- End of picture text -->

Second, at every time _t_ , the action pretransformer transforms the action _<u>a</u>_ selected by the base RL algorithm into an action _a_ such that the subsequent transformation performed by the AEI makes _<u>a</u>_ the AEI action. This is more complicated to express formally because it must account for how the agent action transforms the intermediate AEI state, and how the resulting intermediate AEI state then influences the AEI action. Even given _Yt_ and _At_ , the intermediate AEI state _Yt_<sup>_′_can be stochastic, with</sup> conditional distribution _dy′_ ( _Yt, At_ ). To ensure that the action selected by the base algorithm is always equal to the AEI action, we will consider all possible values _y_<sup>_′_</sup> of _Yt_<sup>_′_, i.e., all</sup><sup>_y′∈_supp(</sup><sup>_dy′_(</sup><sup>_Yt, At_)).34The</sup> constraint on _ga_ is thus that for all times _t_ : 



<!-- Start of picture text -->
∀y ′ ∈ supp( dy′ ( Yt, ga ( At ))) , fa ( y′, g a ( At )) = At. (39)<br>� �� � � �� �<br>For all possible  Yt ′ The AEI selects the base algorithm’s action<br><!-- End of picture text -->

When _gp_<sup>and</sup><sup>_g_</sup> _a_<sup>that satisfy these two conditions do not both exist,</sup> no AEI inverter exists. When such _gp_<sup>and</sup><sup>_g_</sup> _a_<sup>exist, we say that the AEI</sup> 

> 34Recall from Appendix A that for any distribution _d_ , supp( _d_ ) denotes the support of _d_ . 

is _invertible_ . Note that the invertibility of the AEI is with respect to some implicit base environment and base RL algorithm. For example, if there are AEI perceptions _<u>p</u>_ and agent perceptions _p_ that can occur when some RL algorithms are used, but which cannot occur when the base algorithm in question is used, then the perception inverter need not satisfy _<u>p</u>_ = _gp_<sup>(</sup><sup>_p_).</sup> 

## **7.3 Inversion-Exploitable and Inversion-Robust Qualia Objectives** 

We now generalize the issues previously discussed for the specific invertible AEI aei _c_ and its inverse algorithm alg _−c_ , extending the concepts to invertible AEIs and inverse algorithms in general. The set of qualia objective functions can be partitioned into two sets: 

1. **_Inversion-exploitable_ qualia objectives** are those q for which there exists a state-free AEI aei that is invertible with respect to a base RL algorithm alg, and where the use of the AEI with the inverse RL algorithm alg<sup>_−_aei</sup> results in a change to the value of the qualia objective function. That is, there exists an RL algorithm alg and a corresponding invertible state-free AEI aei such that<sup>35</sup> 

   - q(alg<sup>_−_aei</sup> _,_ aei) _̸_ = q(alg _,_ aei **I** ) _._ (40) 

2. **_Inversion-robust_ qualia objectives** are qualia objective functions that are not inversion exploitable. That is, using a state-free invertible AEI and inverse RL algorithm cannot change the value of the qualia objective function. 

Notice that every qualia objective function is either _inversion exploitable_ or _inversion robust_ , but not both. Hence, these two categories provide a partitioning of the set of all qualia objective functions. 

## **7.3.1 Inversion-Exploitable Objectives May Be Unreasonable** 

As with aei _c_ and alg _−c_ , AEIs and their inverse algorithms pose a problem for inversion-exploitable qualia objectives—they suggest that the quality of an agent’s qualia depend on how values are ascribed to the physical properties within the agent-environment system, not just the physical properties themselves. In particular, we can view the physical properties that formerly encoded _P t_ as instead encoding _Pt_ <u>,</u> and can similarly reinterpret the same physical properties used for _At_ as _At_ . Thus, the AEI makes no transformations to the physical system, but rather it adopts a different mapping from the same physical properties to the values of perceptions and actions. Meanwhile, the AEI inverter undoes this change of mapping, restoring the original interpretation of physical properties as values of perceptions and actions. Although such 

> 35In order to allow for later problem formulations where the set of RL algorithms and/or AEIs are constrained, the following expression should be proceeded by the additional qualification: “q(alg<sup>_−_aei</sup> _,_ aei) and q(alg _,_ aei **I** ) are defined and”. We relegate this condition to a footnote because it is not well-motivated or clear at this point. 

17 

an AEI and AEI inverter correspond to changes to how we ascribe values to physical properties within the physical agent-environment system, they correspond to no change to the physical properties themselves. Inversionexploitable qualia objectives are those that assign different values to the quality of the agent’s qualia depending on whether the same physical system is interpreted as including the AEI and AEI inverter or not. 

To be more precise, recall our earlier discussion in Section 3 of how random variables relate to the <u>physical</u> world. Specifically, recall that Φ _P t_<sup>determines the value of</sup> _P t_ and the value of _P t_ determines Φ _P t_<sup>.That is, there is an invertible representation function</sup><sup>_ρ_</sup> _P t_<sup>such that</sup> _P t_ = _ρP t_<sup>(Φ</sup> _P t_<sup>).Intuitively,</sup><sup>_ρ_</sup> _P t_<sup>“reads out” the value of the random</sup> variable _P t_ from the underlying physical properties Φ _P t_<sup>.For example,</sup> in an idealized physical world where Φ _P t_<sup>corresponds to a sequence of</sup> 32 bits in a digital computer, IEEE 754 and IEEE 754 _c_ correspond to different representation functions _ρP t_<sup>—different ways of interpreting</sup> how underlying physical properties induce values of _P t_ . Notice that _ρP t_<sup>is not part of a physical system, but rather part of how the physical</sup> system is modeled as an AEP or AIEP. 

A physical system that we interpret as an agent implementing a base RL algorithm interacting with a base environment can also be interpreted as an agent implementing the inverse RL algorithm interacting with the base environment through a state-free AEI (when the inverse RL algorithm for the state-free AEI exists). That is, the AEI makes no physical changes to the system, but changes the representation function used for agent perceptions _Pt_ to be _fp_ (0 _, ·_ ) _◦ ρP t_<sup>, where</sup><sup>_◦_denotes function com-</sup> position.<sup>36</sup> That is, Φ _P t_<sup>, the physical properties representing</sup> _P t_ are the exact same physical properties that represent _Pt_ , but with representation function _fp_ (0 _, ·_ ) _◦ ρP t_<sup>so that</sup><sup>_Pt_=</sup><sup>_fp_(0</sup><sup>_, ρ_</sup> _P t_<sup>(Φ</sup> _P t_<sup>)).</sup> 

So far we have argued that the physical properties Φ _P t_<sup>corresponding</sup> to the AEI perception _P t_ are sufficient to represent the agent perception _Pt_ . However, we must consider the possibility that even though _P t_ determines _Pt_ , _Pt_ might not determine _P t_ . Intuitively, _P t_ might contain more information than _Pt_ , in which case Φ _P t_<sup>wouldcontain</sup> more information than _Pt_ , meaning that it could not be the physical properties corresponding to _Pt_ (recall that the physical properties corresponding to a random variable must determine the random variable _and_ the random variable must determine the physical properties). That is, the representation function _fp_ (0 _, ·_ ) _◦ ρP t_<sup>for</sup><sup>_Pt_may not be invertible, which</sup> would be a problem since representation functions must, by definition, be invertible. However, the existence of the AEI inverter (specifically, _gp_<sup>)</sup> ensures that this is not the case— _fp_ (0 _, ·_ ) _◦ ρP t_<sup>is necessarily invertible</sup> since 



<!-- Start of picture text -->
ρP t (Φ P t ) = P t (41)<br><!-- End of picture text -->



<!-- Start of picture text -->
= gp ( P t ) (42)<br><!-- End of picture text -->



<!-- Start of picture text -->
= gp ( f p (0 , ρ P t (Φ P t )) . (43)<br><!-- End of picture text -->

Recall that representation functions (including _ρP t_<sup>) are invertible, and so</sup> 



<!-- Start of picture text -->
Φ P t =  ρ− P t 1 � gp ( f p (0 , ρ P t (Φ P t )) � , (44)<br><!-- End of picture text -->

which means that _ρ_<sup>_−_</sup> _P t_<sup>1</sup><sup>_◦g_</sup> _<u>p</u>_<sup>istheinverseof</sup><sup>_f_</sup> _p_<sup>(0</sup><sup>_, ·_)</sup><sup>_◦ρ_</sup> _P t_<sup>.Hence</sup> _fp_ (0 _, ·_ ) _◦ ρP t_<sup>is a valid representation function for</sup><sup>_Pt_and so the exact</sup> same physical properties Φ _P t_<sup>that correspond to</sup> _P t_ (via representation function _ρP t_<sup>) can be the physical properties Φ</sup><sup>_Pt_that correspond to</sup><sup>_Pt_</sup> (via representation function _fp_ (0 _, ·_ ) _◦ ρP t_<sup>).</sup> 

So, when Φ _Pt_ = Φ _P t_<sup>,toretrievetheAEIperception</sup> _P t_ , the AEI inverter need only revert to using the original representation function _ρP t_ 

> 36Recall that we have restricted our consideration to state-free AEIs, and so without loss of generality we assume that _Yt_ = 0 and _Yt_<sup>_′_= 0 for all</sup><sup>_t_.Also recall that</sup><sup>_fp_characterizes</sup> how the AEI generates agent perceptions according to the expression _Pt_ = _fp_ ( _Yt, P t_ ). 

when interpreting the physical properties Φ _Pt_ = Φ _P t_<sup>as the perception</sup> fed to the base RL algorithm. This same argument applies to _At_ (leveraging the existence of _ga_ rather than _gp_<sup>)—the same physical properties that</sup> correspond to _At_ can correspond to _At_ . So, the AEI and AEI inverter need only change the representation functions used for perceptions and actions in order to convert a system implementing the base algorithm (without an AEI or with the identity AEI) into an implementation of the AEI and inverse algorithm. Since the representation functions are implicit (the functions themselves are not part of the physical system), this corresponds to no changes to the physical system. 

An inversion-exploitable qualia objective is one that can assign different values to the quality of the agent’s qualia for these two interpretations of the same physical system. This is problematic because it means that our external interpretation of the same physical agent-environment system—how we ascribe values like real numbers to physical properties— can alter the quality of the agent’s qualia. If this property is unreasonable, it suggests that the problem formulation should be designed to ensure that it does not occur, i.e., inversion-exploitable qualia objectives should be avoided. 

## **7.3.2 Why Statefulness Changes Things** 

Notice that the definition of inversion-exploitable qualia objectives requires the problematic AEI to be state-free. This is important because there can exist stateful (i.e., not state-free) AEIs and inverse RL algorithms that _do_ necessitate changes to the physical system to implement. 

As an example, consider an AEI that defines the agent perception to be the past _two_ AEI perceptions: _Pt_ = ( _P t, P t−_ 1). In general (e.g., barring degenerate cases where perceptions are constant) such an AEI requires state. For example, the AEI state could store the previous AEI perception: _Yt_ = _P t−_ 1. With _P t−_ 1 stored in the AEI’s state, _fp_ can be defined such that _fp_ ( _Yt, P t_ ) = _fp_ ( _P t−_ 1 _, P t_ ) = ( _P t−_ 1 _, P t_ ) = _Pt._ 

In this example, the physical properties Φ _P t_<sup>thatcorrespondto</sup> _P t cannot_ correspond to the physical properties representing _Pt_ (but with a different representation function), since each _P t_ corresponds to many possible values of _Pt_ <u>,</u> and so the same physical properties cannot be one-to-one with both _P t_ and _Pt_ . In the previous formal argument, (44) would not hold because the AEI state _Yt_ would not necessarily be zero, and so the representation function _fp_ ( _Yt, ·_ ) _◦ ρP t_<sup>would vary with</sup><sup>_Yt_and</sup> hence would not be deterministic. 

## **7.4 Representation-Exploitable Qualia Objectives** 

So far we have built up intuition for a problem related to the link between random variables and the underlying properties of a physical system, starting with a concrete reward-bonus example and then generalizing the discussion to invertible AEIs and inverse RL algorithms. These examples provide a clear introduction to the issue at hand, but do not capture the full generality of the problem. For example, our discussion so far might suggest adopting definitions of the qualia objective function q that depend only on the agent’s memory, since invertible AEIs and inverse RL algorithms do not alter the agent’s memory. Hence, q that only depend on the distribution of _Mt_ (for all _t_ ) are inversion robust. 

However, such qualia objectives do not escape the core underlying problem: that a physical agent-environment system can be modeled as two different AEPs or AIEPs by simply changing the representation functions used for random variables, and this change of representation functions can result in a change to the value of the qualia objective function. That is, under such qualia objectives, changing how we ascribe values (e.g., numbers) to physical properties (e.g., bit sequences), can change the quality of an agent’s qualia despite there being no changes to the physical system. 

18 

As a concrete example, consider a qualia objective function q where 



<!-- Start of picture text -->
 i max − 1 end( i ) − 1 <br>q(alg ,  aei) =  E � � γ q dur( t ) ∆ t (45)<br> i =0 t =start( i )+1  ,<br><!-- End of picture text -->

where ∆ _t ∈_ R is part of the agent’s memory _Mt_ . For example, BAC algorithms could be modified to explicitly store the temporal difference error ∆ _t_ in memory, in which case this qualia objective defines the quality of the agent’s qualia to be the expected discounted sum of the TD errors the agent accrues. 

Notice that although this qualia objective function is inversion robust, it is not in a more general sense _representation robust_ . That is, one could define ∆ _t_ to include a positive additive bonus at each time _t_ , inflating the qualia objective. Any time the value of ∆ _t_ is referenced, the algorithm could be modified to first subtract the bonus so that there is no effective change to the algorithm’s behavior. As before, this entire process can be “implemented” via changes to representation functions, and without any change to the physical system. 

We now define the more general concept of _representation-exploitable_ and _representation-robust_ qualia objectives that captures both inversionexploitability and the exploitability of (45). For generality, we define these terms for AEPs (the most general environment specification thus far). We call a qualia objective function q _representation exploitable_ if the same physical system (characterized by the joint distribution of Φ _St,_ Φ _Pt,_ Φ _Mt,_ and Φ _At_ for all _t ∈{_ 0 _,_ 1 _, . . . }_ ), but with different representation functions _ρPt, ρMt,_ and _ρAt_ , can induce different AEPs that result in different values of the qualia objective function. We also define _representation-robust_ qualia objective functions to be those that are not representation exploitable. That is, a representation-exploitable qualia objective function is one where different interpretations of physical properties (e.g., bit sequences) as values of random variables (e.g., numbers), can alter the quality of the agent’s qualia despite there being no changes to the physical system. Similarly, representation-robust qualia objective functions are in a sense invariant to the choice of representation function. 

To make this definition more formal, first recall the earlier generalization of qualia objective functions that extends them to explicitly depend on the representation functions of _Pt_ , _At_ , and _Mt_ . That is, 



<!-- Start of picture text -->
q� law �(Φ Pt,  Φ Mt,  Φ At ) ∞ t =0� ,  ( ρPt, ρMt, ρAt ) ∞ t =0� (46)<br><!-- End of picture text -->

represents the value of the qualia objective function for physical properties (Φ _Pt,_ Φ _Mt,_ Φ _At_ )<sup>_∞_</sup> _t_ =0<sup>andrepresentationfunctions</sup> ( _ρPt, ρMt, ρAt_ )<sup>_∞_</sup> _t_ =0<sup>.Changingonlytherepresentationfunctionsrep-</sup> resents a change to the AEP model of the physical system, but not a change to the physical system itself. Critically, changes to the representation functions in (46), can change the values of the random variables _Pt, Mt,_ and _At_ for all times _t_ , but do _not_ change the dynamics of the underlying physical system—they do not change the joint distribution of (Φ _Pt,_ Φ _Mt,_ Φ _At_ )<sup>_∞_</sup> _t_ =0<sup>.So, the physical dynamics are fixed and only the</sup> representation functions are varied. 

We now more formally state the intuitive idea that representationexploitable qualia objectives are those that depend on the representation functions and representation-robust qualia objective functions are those that are invariant to the choice of representation functions. 

1. **_Representation-robust_ qualia objectives** are q such that, for all physical properties Φ _Pt,_ Φ _Mt,_ and Φ _At_ , all terminationpreserving<sup>37</sup> representation functions _ρPt, ρMt, ρAt, ρ_<sup>_′_</sup> _Pt_<sup>_, ρ′_</sup> _Mt_<sup>_,_and</sup> 

> 37Termination-preserving representation functions are those that preserve episode termination. That is, _ρ_<sup>_′_</sup> _St_<sup>(Φ</sup><sup>_S_</sup> _t_<sup>) =</sup><sup>_s∞_if and only if</sup><sup>_ρS_</sup> _t_<sup>(Φ</sup><sup>_S_</sup> _t_<sup>) =</sup><sup>_s∞_.Without the restriction</sup> to termination-preserving representation functions, qualia objective functions that depend on terms like end( _i_ ) may not be representation-robust. This could potentially be resolved 



<!-- Start of picture text -->
ρ ′ At , and all  t ∈{ 0 ,  1 ,  2 , . . . } , if<br><!-- End of picture text -->



<!-- Start of picture text -->
q� law �(Φ Pt,  Φ Mt,  Φ At ) ∞ t =0� ,  ( ρPt, ρMt, ρAt ) ∞ t =0� (49)<br><!-- End of picture text -->

and 



<!-- Start of picture text -->
q� law �(Φ Pt,  Φ Mt,  Φ At ) ∞ t =0� ,  ( ρ ′ Pt , ρ′ Mt , ρ′ At ) t ∞ =0� (50)<br>are defined, 38 then<br><!-- End of picture text -->



<!-- Start of picture text -->
q� law �(Φ Pt,  Φ Mt,  Φ At ) ∞ t =0� ,  ( ρPt, ρMt, ρAt ) ∞ t =0� (51)<br>=q� law �(Φ Pt,  Φ Mt,  Φ At ) ∞ t =0� ,  ( ρ ′ Pt , ρ′ Mt , ρ′ At ) t ∞ =0� . (52)<br><!-- End of picture text -->

2. **_Representation-exploitable_ qualia objectives** are qualia objective functions q that are not representation robust. 

Representation-exploitable qualia objective functions pose a significant challenge because a single physical system can be modeled by two distinct AEPs that differ only in the choice of representation functions for _Pt_ , _At_ , and _Mt_ . In such cases, an exploitable qualia objective can assign different values to the agent’s experiential quality even though the underlying physical substrate is unchanged. This is problematic if one believes that an agent’s qualia depend solely on its underlying physical state—not on arbitrary representational mappings—a perspective that aligns with certain forms of physicalism and computational theories of mind. 

This issue is related to triviality arguments in philosophy of mind. Under a mapping theory of computational implementation—one that mirrors our assumption that each random variable in an AEP is in oneto-one correspondence with underlying physical properties—triviality arguments hold that even elementary physical systems (such as a rock, a bucket of water, a wall, or a clock) can be construed as executing arbitrarily complex computations, including those performed by the human brain (see Appendix B). The key difference, however, is that while triviality arguments focus on the potential complexity of computations that a system might be said to implement, representation exploitability concerns whether the qualitative experience attributed to the agent remains invariant under different mathematical representations. 

## **7.5 Strategies Regarding Exploitable Qualia Objectives** 

As discussed in the previous subsections, representation-exploitable qualia objectives present a problem. There are at least three possible (not entirely distinct) ways that qualia optimization problems can be formulated to circumvent this problem: 

1. **Restrict the focus to inherently representation-robust qualia objective functions.** This approach addresses the issue by excluding those cases in which the qualia objective is affected by arbitrary choices of representation (for example, whether numerical values are encoded using IEEE 754 or an alternative scheme). Such a strategy may be particularly compelling to some proponents of 

by redefining functions like end( _i_ ) so that they are invariant to the choice of representation functions. For example, instead of end( _i_ ) being defined as 



<!-- Start of picture text -->
end( i ) = min {t >  start( i ) :  St =  s∞}, (47)<br><!-- End of picture text -->

it could instead be defined as 



<!-- Start of picture text -->
end( i ) = min {t >  start( i ) : Φ St =  ϕ∞}, (48)<br><!-- End of picture text -->

for some terminal physical properties _ϕ∞_ . To avoid the complexity of redefining all such functions in a representation-robust manner, we instead restrict our consideration to termination-preserving representation functions. 

38The restriction to cases where both values of the qualia objective function are defined allows for the later consideration of restricted sets of environments, representation functions, and agents. 

19 

functionalism and computational theories of mind, who maintain that only the underlying computational structure matters for mental states—and therefore for qualia—while the specific physical instantiation and representation does not. From this perspective, if two systems implement the same functional relationships among mental states, then differences in their representational formats (such as the floating point encoding) should not lead to different qualia. This line of reasoning suggests that any reasonable qualia objective function should be applicable to a wide range of RL algorithms and AEIs while remaining representation robust. 

The restriction to representation-robust qualia objectives can also be achieved by restricting the set of RL algorithms and AEIs under consideration. The definition of representation-robust qualia objectives indicates that that if q(alg _,_ aei) is undefined, alg and aei are removed from consideration when determining whether a qualia objective is representation robust. For clarity, we treat these two approaches as distinct approaches: this one, in which the qualia objective function is designed to be inherently representationrobust, and the next, in which we restrict our analysis to a subset of RL algorithms and AEIs for which the qualia objective is robust. Although the latter can be seen as a special case of the former, distinguishing between them highlights whether robustness is achieved by the objective’s definition or by limiting the scope of systems under consideration. 

2. **Restrict the set of AEIs and RL algorithms under consideration.** If the set of considered AEIs and RL algorithms is restricted sufficiently, each physical system under consideration may correspond to a unique AEI and algorithm. That is, the set of AEIs and algorithms could be so significantly restricted that all pairs of an AEI and RL algorithm under consideration necessarily correspond to different underlying physical systems. 

As one example, we could consider only the identity AEI and RL algorithms that correspond to BAC with different positive constants _η_ multiplying the TD error: 



<!-- Start of picture text -->
∆ t ← η Rt  +  γv ( Pt, Wt− 1)  − v ( Pt− 1 , Wt− 1) , (53)<br>� �<br><!-- End of picture text -->

perhaps with constraints on the possible values of _η ∈_ R _>_ 0.<sup>39</sup> 

- (a) _Remove the AEI._ Within this broader approach is a special case of particular interest: when the AEI is restricted to be the identity AEI. This equates to essentially removing the AEI from the formulation, converting AIEPs back to AEPs and AIERPs to AERPs. Although this approach does not resolve the problem of representation-exploitable qualia objectives on its own, it does resolve the issue of inversion-exploitable qualia objectives. Formally, we can view this as requiring the AEI to be aei **I** by only defining q(alg _,_ aei) when aei = aei **I** . This ensures that all q are inversion robust because the AEI inverter for aei **I** is an identity function, and so any base algorithm alg0 with an AEI inverter is precisely the same as the base algorithm alg0 (i.e., alg0 = alg<sup>_−_</sup> 0<sup>aei</sup><sup>**I**</sup> ), and so q(alg<sup>_−_</sup> 0<sup>aei</sup><sup>**I**</sup> _,_ aei **I** ) = q(alg0 _,_ aei **I** ). Notice that q being inversion robust in this setting relies on the condition added to (40) in a footnote. This approach could resolve the problem of representation-exploitable qualia objectives when combined with other approaches. 

> 39We have not proven that this restriction ensures representation-robust qualia objectives. It may be possible that the changes induced by _η_ are, in some cases, sufficiently predictable for the difference to be modeled solely as a change to representation functions. Still, this serves as a clarifying example, and we conjecture that there are specific environments and limited sets of values for _η_ such that these restrictions are sufficient to ensure representationrobustness. 

3. **Constrain the allowed representation functions.** If there is one set of “ground truth” representation functions (one per random variable), the problem of representation-exploitable qualia objectives can be entirely dismissed—only the qualia value under the ground truth representation for each random variable is of concern (the qualia objective function can be left undefined for other representation functions). Similarly, and somewhat equivalently, the set of allowed representation functions (perhaps more than one per random variable) could be restricted to a set that the qualia objective function is invariant to. This approach of restricting the set of allowed representation functions aligns with philosophy of mind research that suggests that certain types of representations may be critical for mental states, such as analog, digital, iconic, discursive, and symbolic representations [24, 26, 2, 48, 15, 40]. However, we conjecture that restricting representations to any of these representational types would be insufficient to preclude representation-exploitability. 

## **7.6 Representation-Robust Qualia Objectives** 

Although the first solution—restricting the focus to inherently representation-robust qualia objective functions—is intuitively appealing, it raises the question of whether representation-robust qualia objective functions exist that do not rely on the qualia objective often being undefined. We contend that there are such representation-robust qualia objective functions. 

Information theoretic concepts, reviewed in Appendix E, provide useful definitions and properties for constructing representation-robust qualia objectives. Here, we construct one such objective using entropy. Consider a discrete random variable _Z_ within an AEP or AIERP (e.g., _Z_ could correspond to _Pt_ or _Rt_ ). If the qualia objective function can be expressed as a function of the entropy of _Z_ , _H_ ( _Z_ ), then it is necessarily representation robust. To see why, consider underlying physical properties Φ and two representation functions _ρ_ and _ρ_<sup>_′_</sup> that result in random variables _Z_ and _Z_<sup>_′_</sup> (i.e., _Z_ = _ρ_ (Φ) and _Z_<sup>_′_</sup> = _ρ_<sup>_′_</sup> (Φ)). Property 5 in Appendix E states that Shannon entropy is invariant to invertible transformations (like _ρ_ and _ρ_<sup>_′_</sup> ), and directly implies that 



<!-- Start of picture text -->
H ( Z ) = H ( ρ (Φ)) (54)<br>= H (Φ) (55)<br>= H ( ρ ′ (Φ)) (56)<br>= H ( Z ′ ) . (57)<br><!-- End of picture text -->

Hence a qualia objective function that only depends on the Shannon entropy of discrete random variables will not vary with the representation functions _ρPt_ , _ρAt_ , and _ρMt_ , and so will be representation robust. 

One example of such a qualia objective function would define the quality of the agent’s qualia to be the discounted sum of the entropy of the agent’s perceptions: 



<!-- Start of picture text -->
q(alg ,  aei) = � γ q dur( t ) H ( Pt ) . (58)<br>i,t<br><!-- End of picture text -->

Note that an expectation is not necessary in the above expression because _H_ ( _Pt_ ) is not random. 

Although entropy can be effective for constructing representationrobust qualia objectives, it is only effective when applied to discrete random variables. As shown in Property 6 in Appendix E, differential entropy (a common extension of entropy to continuous random variables) is _not_ invariant to invertible transformations. Hence, changing the representation function of a random variable without changing the underlying physical properties can change the differential entropy of the random variable. 

This raises the question: Do there exist functions of distributions (like entropy) that are invariant to invertible transformations even for continuous random variables? We begin with a negative result: If we consider 

20 

only non-constant functions of a single univariate random variable, Property 7 in Appendix E shows that there do _not_ exist any such invariant functions.<sup>40</sup> 

Although representation-robust qualia objective functions cannot be immediately constructed using a function of the distribution of a univariate random variable (e.g., rewards _Rt_ are typically real numbers and hence univariate), the situation improves when considering functions of the distributions of _multiple_ random variables (or a single multivariate random variable). Mutual information (see Definitions 6–8 in Appendix E) is a function of the distributions of two random variables, and is invariant to invertible transformations (see Property 8 in Appendix E). Hence, if the qualia objective function is defined entirely in terms of mutual information computed between pairs or groups of the agent’s random variables—for example, the mutual information between a perception at one time and an action at a later time, or between consecutive actions—then, by virtue of mutual information’s invariance under invertible transformations, such an objective will be representation-robust. 

A more formal argument that qualia objectives that are functions of the mutual information between random variables in the AEP formulation are representation robust is similar to the argument used to show representation-robustness when using Shannon entropy. Specifically, consider any two random variables _Z_ 1 and _Z_ 2 from the AEP formulation and let _ρ_<sup>_′_</sup> _Z_ 1<sup>and</sup><sup>_ρ′_</sup> _Z_ 2<sup>bealternaterepresentationfunctionsthatinduce</sup> new random variables _Z_ 1<sup>_′_=</sup><sup>_ρ′_</sup> _Z_ 1<sup>(Φ</sup><sup>_Z_</sup> 1<sup>) and</sup><sup>_Z_</sup> 2<sup>_′_=</sup><sup>_ρ′_</sup> _Z_ 2<sup>(Φ</sup><sup>_Z_</sup> 2<sup>).Represen-</sup> tation robustness then follows from the invariance of mutual information (Property 8), since: 



<!-- Start of picture text -->
I ( Z 1;  Z 2) = I � ρ − Z 1 1( Z 1);  ρ− Z 2 1( Z 2) � (59)<br><!-- End of picture text -->



<!-- Start of picture text -->
= I  (Φ Z 1; Φ Z 2) (60)<br><!-- End of picture text -->



<!-- Start of picture text -->
= I � ρ ′ Z 1 (Φ Z 1 );  ρ Z ′ 2 (Φ Z 2 ) � (61)<br><!-- End of picture text -->



<!-- Start of picture text -->
= I  ( Z 1 ′ ;  Z 2 ′ )  . (62)<br><!-- End of picture text -->

Because mutual information is invariant under representation changes, any objective defined solely as a function of mutual information must also be invariant. Thus, qualia objectives defined in terms of mutual information remain unchanged under representation changes and are therefore representation robust. 

## **8 Exploiting the Agent Boundary** 

Before considering qualia-optimization settings beyond the reward-qualia setting, we explore another concept that is evident in the reward-qualia setting, but which applies to and informs a wider range of qualia optimization settings: how the AEI allows for the exploitation of the agent boundary. Inspired by the example of a rat in a shuttle box that could be trained with appetitive or aversive stimuli, in our problem formulation we defined the AEI to be part of the environment—a component that shapes the agent’s perceptions and qualia. However, the inclusion of the AEI raises the question: Why is the AEI considered part of the environment and not part of the agent? Furthermore, how is the boundary determining what is and is not part of the agent determined? 

Notice that within our formulation the agent is the entity whose qualia we reason about and optimize, and the environment is the physical system the agent interacts with. We do not directly consider the qualia of the environment (nor the qualia of components of the agent). 

We define the _agent boundary_ to be the determination of which physical properties correspond to the agent and which do not. Note that we do not assume that the physical properties corresponding to the agent are (or are not) distinct from the physical properties corresponding to the environment. That is, the agent could be a separate entity from the environment or it could be part of the environment. While the agent 

> 40We reiterate that the definitions and properties in Appendix E are well-known results in information theory and not contributions of this report. 

boundary might alternatively be called the _agent-environment boundary_ [32], we adopt the phrase “agent boundary” to avoid the implication that the agent and environment must be distinct. 

Our problem formulation presupposes that the agent boundary has in some way been determined, and this boundary determines which parts of the system we consider the qualia of, and which we do not. Furthermore, our formulation allows for changes to the agent (via alg) and environment (via aei) to optimize the quality of the agent’s qualia, but does _not_ consider how these changes might alter the agent boundary. Beyond philosophical objections, this raises a practical concern: many (perhaps even all) qualia optimization problems using the AIEP formulation have a trivial solution, which we call the _dual agent-environment strategy_ , that exploits the assertion that the AEI is not part of the agent. 

## **8.1 Dual Agent-Environment Strategy** 

Recall that qualia objectives can be defined for AEPs (which are more general than AIEPs). Imagine that for the qualia objective function of interest one could identify an agent-environment pair that maximizes the quality of the agent’s qualia without any consideration of performance. Let env<sup>_∗_</sup> q<sup>and alg</sup><sup>_∗_</sup> q<sup>denote this environment and algorithm.Notice that</sup> env<sup>_∗_</sup> q<sup>would likely be an environment custom-made to result in desirable</sup> agent qualia (without any consideration of how this environment relates to any other environment) and alg<sup>_∗_</sup> q<sup>would be an algorithm that maxi-</sup> mizes the desirability of the agent’s qualia (without any consideration of performance on any environment). If such an agent-environment pair cannot be identified, then an agent-environment pair that is expected to achieve the highest attainable value of the qualia objective function can be selected. 

Next let alg<sup>_∗_</sup> p<sup>be an RL algorithm that maximizes the performance</sup> objective on the base environment env.<sup>41</sup> Finding such an algorithm is a standard topic of research in classical RL—developing effective RL algorithms without consideration of the agent’s qualia. If no such algorithm can be identified, then an RL algorithm that is expected to achieve the highest attainable value of the performance objective should be selected. 

Having identified env<sup>_∗_</sup> q<sup>, alg</sup><sup>_∗_</sup> q<sup>, and alg</sup> p<sup>_∗_, we can construct an AEI</sup> and RL algorithm that exploit the stationarity of the agent boundary to maximize the quality of the agent’s qualia while also maximizing performance on the underlying environment by breaking the trade-off between the two objectives. This construction is depicted in Figure 6. Specifically, in this construction the AEI includes: 

- an implementation of alg<sup>_∗_</sup> p<sup>,whichwecallthe</sup><sup>_dualagent_,thatthe</sup> AEI uses to interact with the base environment, and 

- an implementation of env<sup>_∗_</sup> q<sup>, which we call the</sup><sup>_dual environment_, that</sup> the AEI uses to interact with the agent. 

In order to implement both alg<sup>_∗_</sup> p<sup>and env</sup><sup>_∗_</sup> q<sup>, the AEI state encodes both</sup> the memory of the dual agent, which we call the _dual agent memory M_<sup>¨</sup> _t_ , and the state and intermediate state of the dual environment, which we call the _dual environment state Y_<sup>¨</sup> _t_ and _dual environment intermediate state Y_<sup>¨</sup> _t_<sup>_′_.The agent then implements RL algorithm alg</sup><sup>_∗_</sup> q<sup>.</sup> 

This AEI, which we call a _dual agent-environment AEI_ , coupled with RL algorithm alg<sup>_∗_</sup> q<sup>,isparticularlyeffectiveforbothobjectivefunc-</sup> tions. First consider the performance objective: the AEI perceptions _P t_ and AEI actions _At_ will have the same joint distribution as the agent perceptions and agent actions when alg<sup>_∗_</sup> p<sup>isappliedtothebaseenvi-</sup> ronment env directly. The RL algorithm alg<sup>_∗_</sup> p<sup>isdefinedtobeone</sup> that optimizes the performance objective in this setting, and so the dual 

> 41This section considers the exploitation of the agent boundary that is possible due to the assertion that the AEI is part of the environment, and so focuses on AIEPs rather than AEPs. The immediately preceding discussion of env<sup>_∗_</sup> q<sup>andalg</sup><sup>_∗_</sup> q<sup>consideredanAEP</sup> setting since the definitions of env<sup>_∗_</sup> q<sup>and alg</sup><sup>_∗_</sup> q<sup>do not depend on the base environment.</sup> 

21 



<!-- Start of picture text -->
Environment<br>AEI Perception, 𝑃 � � AEI Agent Perception, 𝑃�<br>Base Dual Agent Dual Environment Agent<br>Environment alg𝔭 ∗ aei𝔮 ∗ alg𝔮 ∗<br>AEI Action, 𝐴̅� Agent Action, 𝐴�<br>Memory, 𝑀�<br>Base State, 𝑋� Dual Agent  Dual Environment<br>Memory 𝑀̈� State, 𝑌̈�<br><!-- End of picture text -->

**Figure 6:** Graphical depiction of the dual agent-environment strategy. 

agent-environment AEI will be effective at optimizing the performance objective. 

Next consider the qualia objective. The agent perceptions _Pt_ , agent actions _At_ , and agent memories _Mt_ will have the same joint distribution as the agent perceptions, actions, and memories when alg<sup>_∗_</sup> q<sup>interacts</sup> with env<sup>_∗_</sup> q<sup>directly.Thisagent-environmentpairisdefinedtobeone</sup> that optimizes the qualia objective in this setting, and so the dual agentenvironment AEI with an agent implementing env<sup>_∗_</sup> q<sup>will be effective at</sup> optimizing the qualia objective. 

This construction ultimately reduces the problem of qualia optimization to two independent sub-problems. The first involves identifying an RL algorithm that maximizes performance on the base environment. The second involves identifying an agent-environment pair that yields a high value for the qualia objective function, entirely independent of the base environment and performance considerations. In the examples we have considered, selecting the optimal environment and algorithm in terms of the quality of the agent’s qualia alone, denoted by env<sup>_∗_</sup> q<sup>and alg</sup><sup>_∗_</sup> q<sup>, is</sup> relatively straightforward, while the identification of alg<sup>_∗_</sup> p<sup>is the primary</sup> problem studied in RL. Taken together, this strategy effectively trivializes qualia optimization. 

Beyond trivializing the creation of effective solutions, this construction highlights a serious limitation of the problem formulation when the AEI is included and defined to be part of the environment. Consider a situation where one is faced with the challenge of creating a physical agent that interacts with a specific physical environment, and where the goal is to create a physical agent that is both performant and which has desirable qualia. This construction shows that an effective solution is to define the physical agent interacting with the environment to be part of the environment (by making it the dual-agent within the AEI, which is part of the environment), and to then create an entirely separate physical agent-environment system. This new agent-environment system can be designed to maximize the quality of the agent’s qualia without any consideration of performance or the original physical environment. Because the definition of the agent boundary within the problem formulation defines the agent in this new agent-environment system to be the one whose qualia we optimize, we achieve our goal of optimizing the quality of the agent’s qualia while maximizing performance on the original physical environment. However, we have done so by entirely ignoring the qualia of the agent actually interacting with the original physical environment. 

## **9 Summary of Problem Formulation Considerations** 

In Section 7 we saw that the same physical system can in some cases be represented as two different AIEPs—one without an AEI, and one with an AEI and an agent implementing an inverse RL algorithm. If a qualia objective assigns different values to these two interpretations of the same physical system, we dubbed it _inversion exploitable_ . In Section 7.4 we extended this concept to _representation-exploitable_ qualia objective functions, which are those that assign different values to the 

same physical system when it is modeled as different AEPs (via the use of different representation functions). 

We then proposed three (not mutually exclusive) approaches for continuing to explore the idea of qualia optimization despite the existence of representation-exploitable qualia objectives. 

1. Restrict the focus to inherently representation-robust qualia objective functions. 

2. Restrict the set of AEIs and RL algorithms under consideration (e.g., so that each AEI and algorithm corresponds to a unique underlying physical system). Within this approach we considered the special case wherein the AEI is restricted to be the identity AEI, which essentially removes the AEI from the formulation and resolves the problem of inversion-exploitable qualia objectives, but not representation-exploitable qualia objectives. 

3. Restrict the set of allowed representation functions. 

All three of these approaches provide viable paths forward and may align with different theories in philosophy of mind. For example, the second and third approaches align well with theories that posit that whether an agent possesses qualia depends on more than just the distributions of the random variables in the AEP formulation. In such theories, restrictions on what causes an agent to possess qualia might naturally limit the set of AEIs, RL algorithms, and representation functions considered. Furthermore, even theories within computationalism have argued in favor of restrictions on quantities similar to our representation functions (see Appendix B). 

However, the first approach (restricting the focus to representationrobust qualia objective functions) may be particularly appealing to many proponents of physicalism, computationalism, and functionalism. Since these views hold that qualia emerge directly from computational processes or functional roles, it follows that any measure of qualia should be uniquely determined by those computational or functional processes, which suggests that the qualia objective function should be representation robust. This then raised the question: Do such representation-robust qualia objective functions exist? In Section 7.6 we showed that they do. 

We then further reconsidered the inclusion of the AEI within the problem formulation, showing that the dual agent-environment strategy presented in Section 8 trivializes qualia optimization and results in an unsatisfying solution. Specifically, when the AEI is included and defined to be part of the environment, one effective strategy is to ignore the qualia of the agent interacting with the base environment, and to create a new agent-environment system. This new agent-environment system can be created independent of the base environment and the (dual) agent interacting with it, and can be designed to optimize the quality of the agent’s qualia. The assumption that the AEI is part of the environment means that, when using this strategy, only the qualia of the new agent will be considered. 

22 

The problems posed by the dual agent-environment strategy can be mitigated by restricting the set of AEIs under consideration. For example, if a theory of mind clearly delineates which components of a physical system possess qualia, restricting the AEIs under consideration to those that do not possess qualia may result in a formulation that precludes dual agent-environment strategies (or may allow for the careful construction of only qualia-free dual-agents). A more extreme but clear way to resolve the problem of dual agent-environment strategies is to remove the AEI from the formulation entirely (equivalently, restrict the AEI to be the identity AEI). Hereafter we adopt this latter strategy. 

## **10 Reward Prediction Error Hypothesis for Qualia** 

In this section we restrict our focus in two ways. First, due to the issues with the AEI discussed in the previous sections, we omit the AEI and focus on AERPs (or, equivalently, AIERPs with the AEI restricted to the identity AEI). Recall that in this setting we write q(alg) to denote the quality of the agent’s qualia when it uses RL algorithm alg on some implicit environment. Second, we restrict our focus to RL algorithms that compute some notion of a reward prediction error (e.g., a TD error). With these restrictions, we consider the implications of the following assumption, which refines Assumption 3: 

**Assumption 5 (RPE** **_↔_ Qualia)** _The quality of an RL agent’s qualia can be measured in terms of the cumulative reward prediction error._ 

We call this the _RPE-qualia_ assumption and setting. 

The RPE-qualia assumption follows naturally from two properties. First, there is significant evidence that dopamine in human brains signals reward prediction errors (see Section 4). Second, dopamine is often called the “feel-good” hormone, suggesting that it produces pleasurable qualia. For example, an article on dopamine published by the Cleveland Clinic [16] states: 

_Dopamine is known as the “feel-good” hormone. It gives you a sense of pleasure._ 

Combining these two properties, if dopamine does in fact signal reward prediction errors, and if elevated dopamine levels produce pleasurable qualia, then the quality of an agent’s qualia might be quantified in terms of the cumulative reward prediction error. 

Notice that the TD error within BAC algorithms, ∆ _t_ , is just one type of TD error and RPE. For example, other RL algorithms leverage the TD error computed using estimates of the action-value function rather than the state-value function [61]. In some cases TD error can be defined in terms of the actual (typically unknown) state-value function rather than an approximation thereof.<sup>42</sup> More recently, TD error has been defined for distributional RL and neuroscientific research suggests that this distributional form of TD error better correlates with dopamine [19]. Although many of the ideas presented in this section could apply to a wide range of TD errors and RPEs, for simplicity, in this initial work we restrict our attention to the TD error ∆ _t_ within BAC algorithms. 

One example of a qualia objective function for finite-horizon AEPs in the RPE-qualia setting is (45), which we reproduce here:<sup>43</sup> 



<!-- Start of picture text -->
 i max − 1 end( i ) − 1 <br>q(alg) =  E � � γ q dur( t ) ∆ t (63)<br> i =0 t =start( i )+1  ,<br><!-- End of picture text -->

for some _γ_ q _∈_ [0 _,_ 1]. In the remainder of this section we focus on this qualia objective, which we call the _TDE-qualia objective_ . Qualia optimization using this qualia objective amounts to the question: How can 

> 42This definition of the TD error is common when showing that, for MDPs, the conditional expectation of the TD error given the current state and action is the advantage of the action, and hence the policy gradient can be succinctly expressed in terms of the TD error. 

> 43The summation<sup>�</sup> _i,t_<sup>endswith</sup><sup>_t_=end(</sup><sup>_i_),atwhichtime</sup><sup>_Pt_=</sup><sup>_p∞_.Notice</sup> from Algorithm 2 that ∆ _t_ is not defined in this case. So, here and later we write out the summations, ending with _t_ = end( _i_ ) _−_ 1. 

one create RL algorithms that are effective at maximizing the expected discounted return, but which also maximize the expected discounted sum of TD errors along the way? 

## **10.1 Objective Functions and Ambiguous Random Variables** 

The TD error ∆ _t_ is not explicitly stored within the agent’s memory _Mt_ in Algorithm 2. However, it is uniquely defined given _Mt−_ 1, _Mt_ , and the definition:<sup>44</sup> 



<!-- Start of picture text -->
∆ t =  Rt  +  γv ( Pt, Wt− 1)  − v ( Pt− 1 , Wt− 1) . (64)<br><!-- End of picture text -->

So, the restriction that the qualia objective function only depends on the joint distributions of _Pt, Mt,_ and _At_ (for all _t_ ) does not immediately disallow qualia objective functions like (63), which depend on the distribution of ∆ _t_ . 

However, it may not be clear what the value of ∆ _t_ is when we consider variants of BAC algorithms that define ∆ _t_ differently. In Section 10.2 we present one possible approach for qualia optimization in the RPE-qualia setting—the RPE-qualia equivalent of reward bonuses. This approach involves inflating the TD error ∆ _t_ by a constant _c_ . That is, ∆ _t ←_ ∆ _t_ + _c_ . In this case, is the TD error still the original TD error prior to the addition of _c_ or the TD error after the addition of _c_ ? 

One might argue that ∆ _t_ prior to the addition of _c_ is the TD error, and if ∆ _t_ + _c_ is computed and used subsequently, that corresponds to a change to how the TD error is used—not a change to the TD error itself. Alternatively, one might define the TD error within (63) to be whatever term multiplies _αEt_ and _β∂_ ln( _π_ BAC( _Pt−_ 1 _, At−_ 1 _,_ Θ _t−_ 1)) _/∂_ Θ _t−_ 1 within Algorithm 2. This perspective highlights that the importance of a signal like ∆ _t_ is the causal impact that it has on the agent-environment system. From this perspective, changes to ∆ _t_ (like adding a constant _c_ ) within the specification of BAC correspond to changing the TD error. 

Neither of these perspectives is inherently right or wrong as a definition of TD error, as TD error is merely a term that we can define however we choose, as long as our definition is precise. The problem we face now is that our definition of TD error was not precise when considering changes to the TD error—different readers could have different interpretations that result in different conclusions. To resolve this ambiguity, we provide different formulations that align with each perspective. 

The first aligns with the perspective that the TD error is always (64), and that adding a constant to it changes how the TD error is used rather than the TD error itself. In this formulation, the random variable ∆ _t_ is removed and the qualia objective function is written explicitly in terms of the expression for the TD error:<sup>45</sup> 



<!-- Start of picture text -->
 <br>q(alg) =  E γ q dur( t ) ( Rt  +  γv ( Pt, Wt− 1)  − v ( Pt− 1 , Wt− 1))<br> � i,t  .<br>(65)<br><!-- End of picture text -->

We call this the _implicit TDE-qualia objective_ because the TD error is not explicitly stored within the agent’s memory. 

The second formulation aligns with the perspective that the TD error is the term ∆ _t_ that is used within the policy and VFA updates in Algorithm 2. In this formulation, we redefine BAC algorithms to explicitly encode ∆ _t_ within _Mt_ . Changes to the value of ∆ _t_ stored within _Mt_ (e.g., adding a constant), therefore correspond to changing the TD error. In this formulation the expression for the qualia objective function remains unchanged from (63). We now call this the _explicit TDE-qualia objective_ because the TD error is explicitly stored within the agent’s memory. Notice that the implicit and explicit TDE qualia objectives are not equivalent formulations—they are different qualia objective functions that may 

> 44Recall that for BAC algorithms _Mt_ = (Θ _t, Wt, Et, Pt, At_ ). 

> 45To improve formatting, we write<sup>�</sup> _i,t_<sup>in (65) even though here this summation ends</sup> with _t_ = end( _i_ ) _−_ 1 as in (63). 

23 

result in different solutions, although they both fall within the broader RPE-qualia category. 

## **10.2 TD Error Bonuses** 

If we restrict our attention strictly to BAC algorithms, as defined in Section 3.2, then without the inclusion of the AEI the only “knobs” that can be tuned in an attempt to improve the quality of the agent’s qualia would be the hyperparameters of the BAC algorithm (and in some settings, the representation functions). Instead of taking this strict approach, we consider RPE-qualia optimization when BAC algorithms can be extended and altered in minor ways. 

Whenever the qualia objective function measures the magnitude of a specific signal, a natural approach is to inflate the signal by adding a constant to it. In the reward-qualia setting this resulted in the reward bonus strategy. In the RPE-qualia setting this strategy involves adding a constant to the TD error. We consider the implicit and explicit settings separately because, although the conclusions will be the same for both settings, the mechanisms for inflating the TD error and the subsequent exploitability arguments differ. 

## **10.2.1 TD Error Bonuses in the Explicit Setting** 

Recall that in the explicit setting we consider BAC algorithms that have been modified so that the TD error is explicitly included in the agent’s memory: _Mt_ = (Θ _t, Wt, Et, Pt, At,_ ∆ _t_ ). Furthermore, references to ∆ _t_ within the qualia objective function (63) correspond to this value stored within _Mt_ , and changes to this stored value correspond to changes to ∆ _t_ . Implementing TD error bonuses is straightforward in this setting: ∆ _t_ is redefined from its definition for BAC algorithms 



<!-- Start of picture text -->
∆ t =  Rt  +  γv ( Pt, Wt− 1)  − v ( Pt− 1 , Wt− 1) , (66)<br><!-- End of picture text -->

## to 



<!-- Start of picture text -->
∆ t =  Rt  +  γv ( Pt, Wt− 1)  − v ( Pt− 1 , Wt− 1) +  c, (67)<br><!-- End of picture text -->

for some positive constant _c_ . That is, the value stored in memory is changed to be (67). 

TD error bonuses can change the behavior of BAC algorithms, much like reward bonuses. One way to prevent this is to further modify BAC to remove the impact that the TD error bonus has on the agent’s behavior, thereby ensuring that the value of the performance objective is unchanged. That is, in each of the two cases where the TD error ∆ _t_ is referenced within Algorithm 2, ∆ _t_ could be replaced with ∆ _t − c_ . We call this strategy _TD error bonus inversion_ . This strategy is similar to aei _c_ and alg _−c_ from the reward-qualia setting, although in this case the changes are entirely contained within the RL algorithm. 

Although this approach of adding _c_ and then immediately subtracting it resembles the use of an inverse RL algorithm, in this case it is done without an AEI. Still, this approach can be implemented with only changes to representation functions (just like reward bonuses), and so (63) and any other qualia objective function that assigns different values to the BAC algorithm and a variant using TD error bonus inversion is representation exploitable. Still, there remain theories of mind under which this setting may be of interest, including any that assert that only fixed “ground truth” representation functions should be considered. 

## **10.2.2 TD Error Bonuses in the Implicit Setting** 

In the implicit setting, the value of the TD error cannot be changed by simply redefining ∆ _t_ , since the qualia objective function as defined in (65) does not directly reference ∆ _t_ . However, TD error bonuses can still be implemented in this setting by altering the values of _v_ ( _Pt, Wt−_ 1) and _v_ ( _Pt−_ 1 _, Wt−_ 1) in a way that inflates the expression _Rt_ + _γv_ ( _Pt, Wt−_ 1) _− v_ ( _Pt−_ 1 _, Wt−_ 1) by a positive constant _c_ . In this way, the TD error is inflated by altering the inputs to the TD error expression rather than by altering the expression itself. 

Next we show that if _v_ ( _Pt, Wt−_ 1) and _v_ ( _Pt−_ 1 _, Wt−_ 1) are both decreased by a constant _c_<sup>_′_</sup> , then the TD error _Rt_ + _γv_ ( _Pt, Wt−_ 1) _− v_ ( _Pt−_ 1 _, Wt−_ 1) will increase by _c_ = (1 _− γ_ ) _c_<sup>_′_</sup> . Using ∆<sup>new</sup> _t_ to denote the TD error with this change: 



<!-- Start of picture text -->
∆ new t = Rt  +  γ ( v ( Pt, Wt− 1)  − c ′ )  − ( v ( Pt− 1 , Wt− 1)  − c ′ ) (68)<br><!-- End of picture text -->



<!-- Start of picture text -->
=  Rt  +  γv ( Pt, Wt− 1)  − v ( Pt− 1 , Wt− 1) + (1  − γ ) c ′ . (69)<br>� �� � � �� �<br>TD error prior to change c<br><!-- End of picture text -->

This suggests one way that TD error bonuses can still be implemented in the implicit setting when _γ <_ 1—by decreasing the outputs of the VFA. 

Next we argue that in this implicit setting the qualia objective in (65) remains representation exploitable. Consider a BAC variant wherein the VFA parameterization _v_ is modified such that **a)** for all _p_ and _w_ the value of _v_ ( _p, w_ ) is decreased by a constant _c_<sup>_′_</sup> and **b)** whenever the value of _v_ ( _p, w_ ) is referenced in the BAC algorithm, _c_<sup>_′_</sup> is added to its value before it is used.<sup>46</sup> Notice that this would result in the value of ∆ _t not_ changing, since _v_ ( _Pt, Wt−_ 1) and _v_ ( _Pt−_ 1 _, Wt−_ 1) would both be decreased by _c_<sup>_′_</sup> and increased by _c_<sup>_′_</sup> , resulting in no change. In fact, none of the values or distributions of _any_ of the random variables would change. However, in the implicit setting it is not ∆ _t_ that determines the value of the qualia objective function, but _Rt_ + _γv_ ( _Pt, Wt−_ 1) _−v_ ( _Pt−_ 1 _, Wt−_ 1), which does not have _c_<sup>_′_</sup> added back to the VFA estimates, and so it would remain inflated by (1 _− γ_ ) _c_<sup>_′_</sup> . 

So, the same physical system can be modeled two ways. First, it can be interpreted as a standard BAC algorithm. Second, it can be interpreted as a variant of the BAC algorithm where the _v_ hyperparameter is changed to decrease VFA estimates by _c_<sup>_′_</sup> , and where the updates of BAC are modified to ensure that this change does not influence the values of any random variables. Under this second interpretation, the TD error _Rt_ + _γv_ ( _Pt, Wt−_ 1) _− v_ ( _Pt−_ 1 _, Wt−_ 1) is inflated, resulting in a different value of the qualia objective function. Hence, q is representation exploitable.<sup>47</sup> As with the explicit TD error qualia objective, there remain theories of mind under which this implicit setting may be of interest, including theories that restrict the set of representation functions that should be considered. 

## **10.3 Other Strategies for RPE-Qualia Optimization** 

There are many other possible strategies for creating RL algorithms that maximize the expected discounted sum of TD errors while searching for policies that maximize the expected discounted return. Here we describe three. 

- **TD error bonuses without complete inversion.** Although this approach could apply to both the explicit and implicit settings, for simplicity consider the explicit setting. Instead of completely undoing the impact of the TD error bonuses using the TD error bonus inversion strategy, the constant _c_ might be subtracted from the TD error prior to its use in the critic update (the update of _Wt_ ) but _not_ the actor update (the update of Θ _t_ ). We discuss this strategy in more detail in Section 11, which proposes a related qualia optimization setting. 

- **TD error clipping.** The TD errors could be directly inflated in several other ways, including clipping the TD error to be ∆ _t ←_ max _{τ,_ ∆ _t}_ for some threshold _τ_ . For example, if _τ_ = 0, this corresponds to removing negative TD errors—zeroing out the updates when TD errors are negative. 

- **Pessimistic value functions.** As described previously, if the values of _v_ ( _Pt, Wt−_ 1) and _v_ ( _Pt−_ 1 _, Wt−_ 1) can be decreased by a constant _c_<sup>_′_</sup> , 

> 46Notice that here **(a)** changes the specific BAC algorithm under consideration, but does not (on its own) make the resulting algorithm fall outside the class of BAC algorithms—it is merely a different setting of the _v_ hyperparameter. 

> 47Note that this is just one way of showing the exploitability of the implicit TD error qualia objective function. For example, if one objects to changing the VFA parameterization _v_ , a similar change can in some cases be produced by inflating VFA weights _Wt_ . 

24 

the TD error ∆ _t_ will increase by (1 _− γ_ ) _c_<sup>_′_</sup> . Hence, methods that bias value estimates to be lower (e.g., including regularization terms within the critic update or initializing VFA approximations pessimistically) could be effective for qualia optimization in the RPE-qualia setting. 

Although these strategies may be effective for qualia optimization in the RPE-qualia setting, we do not study them further here because the RPE-qualia setting faces several challenges. First, it is unclear how TD error and RPEs should be precisely defined. Second, the representation exploitability of the implicit and explicit TDE-qualia objectives that we considered suggests that RPE-qualia objectives may tend to be representation exploitable. Third, as discussed next in Section 10.4, modern neuroscience research suggests that one key premise of the RPEqualia setting—that dopamine produces pleasurable qualia—may not be accurate. 

## **10.4 Reconsidering the Valence of TD Error** 

When initially presenting the RPE-qualia setting, we motivated Assumption 5 by pointing out that dopamine is often called the “feel-good” hormone, suggesting that it produces pleasurable qualia. Hence, if elevated levels of dopamine produce pleasurable qualia and TD error plays the same functional role as dopamine, then increased TD errors might produce pleasurable qualia as well. Although dopamine was historically associated with pleasurable qualia, more recent research suggests that this interpretation of dopamine may not be accurate, undermining the RPE-qualia setting. 

Specifically, current research suggests that dopamine is more closely linked to motivation or “wanting” than to the direct experience of pleasure or “liking” [7]. In fact, as Freed [27] points out, “Liking, or pleasure, seems to be largely independent of dopamine.” The feeling of pleasure and sustained states of happiness are more strongly associated with _hedonic hotspots_ and with other neurotransmitters like opioids and endocannabinoids than with dopamine [6]. The difference between “wanting” and “liking” is highlighted by examples of “irrational wanting,” as described by Kringelbach and Berridge [35, page 582] who wrote: 

Importantly, [wanting] is not hedonic impact or pleasure ‘liking’ (Berridge, 2007 [5]). This is why an individual can ‘want’ a reward without necessarily ‘liking’ the same reward. Irrational ‘wanting’ without liking can occur especially in addiction via incentive-sensitization of the mesolimbic dopamine system and connected structures. At extreme, the addict may come to ‘want’ what is neither ‘liked’ nor expected to be liked, a dissociation possible because ‘wanting’ mechanisms are largely subcortical and separable from cortically-mediated declarative expectation and conscious planning. This is a reason why addicts may compulsively ‘want’ to take drugs even if, at a more cognitive and conscious level, they do not want to do so. That is surely a recipe for great unhappiness [...]. 

Similar observations were made by Berridge and Kringelbach [6] when summarizing other research studying hotspots in the _nucleus accumbens_ (NAc): 

For example, in [one] NAc hotspot [...], microinjections of [certain opioid neurotransmitters] all double the ‘liking’ reactions elicited by sucrose taste, as does endocannabinoid stimulation in its overlapping hotspot (Castro and Berridge, 2014 [11]; Mahler et al., 2007 [39]; Pecina and Berridge, 2005 [˜ 43]). But in the same NAc hotspot, neither dopamine stimulation [nor blocking of certain other neurotransmitters] alter hedonic ‘liking’ for sucrose at all, even though both elevate ‘wanting’ to eat as effectively as opioid stimulation (Faure et al., 2010 [22]; Smith et al., 2011 [54]). 

In summary, the RPE-qualia setting faces several challenges including determining the appropriate definition of TD error and RPEs, the likely representation exploitability of many RPE-qualia objective functions, and the questionable premise that RPEs result in pleasurable qualia for humans. To overcome these limitations of the RPE-setting, in Section 11 we consider a different but closely related qualia optimization setting that focuses on the impact that TD error typically has on agent behavior rather than on the TD error signal itself. 

## **11 Reinforcement Hypothesis for Qualia** 

The settings and analyses thus far suggest that qualia objective functions that measure the magnitudes of signals like rewards and RPEs tend to be representation exploitable because the magnitude of the signal can be inflated via changes to representation functions—changes that do not meaningfully change the agent’s behavior or the underlying physical system. Although such qualia objective functions may be of interest (e.g., if the mechanisms underlying qualia induce a ground-truth set of representation functions), we aim to propose at least one qualia optimization setting that naturally includes qualia objective functions that are representation robust. Consequently, a range of other classes of qualia objective functions—particularly those that measure the magnitudes of other signals, such as the average or expected discounted sum of the agent’s value estimates—are not considered. 

In this section we focus on the _reinforcement-qualia_ setting, wherein the quality of an agent’s qualia depends on the agent’s external behavior rather than the magnitude of an internal signal. The reinforcement-qualia setting focuses on the impact that RPEs have on behavior rather than on the RPEs themselves. Larger and positive RPEs typically result in the _reinforcement_ of behavior—an increase in the probability of the most recent action or actions if the agent were to find itself in a similar situation. Conversely, negative RPEs tend to result in the _inhibition_ of behavior—a decrease in the probability of the most recent action or actions if the agent were to find itself in a similar situation. In the reinforcement-qualia setting, reinforcement is associated with desirable qualia via the following assumption, which refines Assumption 3: 

**Assumption 6 (Reinforcement** **_↔_ Qualia)** _The quality of an RL agent’s qualia can be measured in terms of the reinforcement of behavior._ 

## **11.1 Likelihood-Ratio Qualia Objective for MDPs** 

Creating qualia objective functions for the reinforcement-qualia setting requires the precise quantification of reinforcement. Before discussing the full AEP setting, we first consider natural ways of measuring reinforcement for a simplified setting where the environment is an MDP and the RL algorithm uses a parametric policy. If _π_ ( _s, a, θ_ ) denotes the probability that the agent selects action _At_ = _a_ given that the state of the MDP is _St_ = _s_ and that the parametric policy uses parameter vector Θ _t_ = _θ_ ,<sup>48</sup> then the _reinforcement of instantaneous behavior at time t_ can be measured using the likelihood ratio _Lt_ , which we define to be 



<!-- Start of picture text -->
Lt ≜ π ( St, At,  Θ t +1) (70)<br>π ( St, At,  Θ t ) ,<br><!-- End of picture text -->

where Θ _t_ are the policy parameters used to generate action _At_ and Θ _t_ +1 are the policy parameters after the policy update that results from the environment transitioning from _St_ to _St_ +1 (and emitting reward _Rt_ +1) due to action _At_ . That is, _π_ ( _St, At,_ Θ _t_ ) is the action probability prior to a policy update and _π_ ( _St, At,_ Θ _t_ +1) is the same action probability after the policy update. When the likelihood ratio in (70) is greater than one it indicates that action _At_ is more likely in state _St_ after the learning update—the behavior of selecting action _At_ given state _St_ was 

48This discussion may apply to some value-based methods like Sarsa and Q-learning when using softmax action selection, in which case Θ _t_ corresponds to the weights of the action-value or optimal action-value approximation. 

25 

reinforced, and the larger the ratio the stronger the reinforcement. When the likelihood ratio is less than one it indicates that _At_ is less likely in _St_ after the learning update—the behavior was inhibited.<sup>49</sup> 

This measurement of the reinforcement at time _t_ can be converted into a qualia objective function in several ways. For example, for finitehorizon AEPs, the qualia objective function can be defined to equal the expected sum of the reinforcements of immediate behaviors over times _t_ within the first _i_ max episodes:<sup>50</sup> 



<!-- Start of picture text -->
i max − 1 end( i ) − 1<br> π ( St, At,  Θ t +1) <br>q(alg) =  E � � (71)<br> i =0 t =start( i ) π ( St, At,  Θ t )  .<br><!-- End of picture text -->

One simple variant of this objective divides the sum of likelihood ratios from each episode by the episode length to consider the average per-timestep reinforcement of immediate behavior within each episode: 



<!-- Start of picture text -->
i max − 1 end( i ) − 1<br> 1 π ( St, At,  Θ t +1) <br>q(alg) =  E � � (72)<br> i =0 len( i ) t =start( i ) π ( St, At,  Θ t )  .<br><!-- End of picture text -->

Assuming that the reinforcement of instantaneous behavior at time _t_ quantifies the quality of an agent’s qualia at time _t_ , one difference between (71) and (72) is that (71) can indicate improved agent qualia if the average quality of an agent’s qualia per time step is reduced (though still positive), provided the duration of the agent’s lifetime increases (by lengthening episodes). In contrast, (72) evaluates the average quality of an agent’s qualia per time step, independent of episode length. 

Alternatively, the qualia objective function might consider not just the reinforcement of the most recent action at each time _t_ , but the reinforcement of the recent history of actions at each time _t_ . For example, the reinforcement of _recent_ behavior at time _t_ could be measured using a discounted sum of likelihood ratios: 



<!-- Start of picture text -->
� t Λ t−k π ( Sk, Ak,  Θ t +1) (73)<br>π ( Sk, Ak,  Θ t ) ,<br>k =start( t )<br><!-- End of picture text -->

where Λ _∈_ [0 _,_ 1] is a discount parameter. This measurement of the reinforcement at time _t_ considers the impact that the policy update (from Θ _t_ to Θ _t_ +1) has on the likelihood of all previously chosen actions within the same episode, with exponential discounting based on how long before time _t_ the actions occurred. Two example qualia objective functions based on the reinforcement of recent behavior are 



<!-- Start of picture text -->
q(alg) =  E  i max� − 1 ξ ( i ) end(� i ) − 1 � t Λ t−k π ( Sk, Ak,  Θ t +1) <br> i =0 t =start( i ) k =start( i ) π ( Sk, Ak,  Θ t )  ,<br>(74)<br><!-- End of picture text -->

where _ξ_ ( _i_ ) = 1 or _ξ_ ( _i_ ) = len( _i_ )<sup>_−_1</sup> . These qualia objective functions are just some of the wide range of possible qualia objective functions in the reinforcement-qualia setting when considering MDP environments and RL algorithms that use a parametric policy. 

> 49One might subtract one when defining the reinforcement of instantaneous behavior at time _t_ in order to calibrate it so that positive values correspond to reinforcement and negative values correspond to inhibition. However, the possible values would then have the unintuitive range [ _−_ 1 _, ∞_ ). While there are many possible alternative calibration strategies, for simplicity we leave this quantity uncalibrated. 

> 50Although the general idea behind this work began long before, my study of philosophy of mind began after a conversation I had with Will Dabney in August of 2018. More concerted effort on this project began shortly after I received tenure in the summer of 2022. During the fall semester of 2023 I began working with a talented undergraduate student, Derek Lacy, on an empirical project related to this report: creating variants of an RL algorithm called _proximal policy optimization_ [51, PPO] for the reinforcement-qualia setting. That work would eventually become his undergraduate honors thesis [36], which was completed in the fall of 2024, and which is currently in preparation as a more formal paper [37]. During the collaboration with Derek Lacy, we discussed a range of qualia objectives like (71). Our collaborative exploration of strategies for modifying PPO for the reinforcement-qualia setting surely inspired and was inspired by some of the ideas in this section. 

## **11.2 Likelihood-Ratio Qualia Objectives for AEPs** 

Although defining reinforcement-qualia objectives like these is straightforward for some RL algorithms and MDPs, the situation becomes less straightforward when considering the general class of RL algorithms in the AEP setting.<sup>51</sup> First, notice that there is no immediate equivalent of _π_ ( _s, a, θ_ ) = Pr( _At_ = _a|St_ = _s,_ Θ _t_ = _θ_ ). A first thought might be to define a similar term _π_ ( _p, a, m_ ) = Pr( _At_ = _a|Pt_ = _p, Mt_ = _m_ ), since in BAC algorithms the policy parameters Θ _t_ are encoded within the memory _Mt_ and perceptions _Pt_ are the AEP correlate of MDP states _St_ .<sup>52</sup> However, recall from Algorithm 1 (reproduced here as Algorithm 4) that _At_ is deterministic given _Mt_ since _At_ = _fa_ ( _Mt_ ), and so this probability would necessarily be either zero or one—it does not capture the actual stochasticity of actions. 

**Algorithm 4:** Agent-Environment Process **Note:** This is a reproduction of Algorithm 1. 

- 1: Initialize _S−_ 1, _A−_ 1, and _M−_ 1 to null 2: **for** _t ←_ 0 **to** _∞_ **do** 3: _St ∼ ds_ ( _St−_ 1 _, At−_ 1) 4: _Pt_ = _fp_ ( _St_ ) 5: _Mt ∼ dm_ ( _Mt−_ 1 _, Pt_ ) 6: _At_ = _fa_ ( _Mt_ ) 

The stochasticity of the action _At_ stems from the sampling of _Mt ∼ dm_ ( _Mt−_ 1 _, Pt_ ). For example, notice that line 22 of Algorithm 2, which presents pseudocode for sampling _Mt_ from the next-memory distribution _dm_ ( _Mt−_ 1 _, Pt_ ) for BAC algorithms, samples the action _At_ from the parametric policy: _At ∼ π_ BAC( _Pt, ·,_ Θ _t_ ). The BAC action function _fa_ can then simply mask the other components of _Mt_ = (Θ _t, Wt, Et, Pt, At_ ), returning the precomputed action: _fa_ ( _Mt_ ) = _At_ . This suggests defining the term _π_ ( _p, a, m_ ) that appears in likelihood ratios for reinforcementqualia objective functions based on the inputs to _dm_ : the current perception and the _previous_ memory. That is, for all perceptions _p_ , actions _a_ , and memories _m_ , let 



<!-- Start of picture text -->
π ( p, a, m ) = Pr( At =  a|Pt =  p, Mt− 1 =  m ) . (75)<br><!-- End of picture text -->

The reinforcement of instantaneous behavior at time _t_ can then be measured using the likelihood ratio: 



<!-- Start of picture text -->
π ( Pt, At, Mt )<br>(76)<br>π ( Pt, At, Mt− 1) ,<br><!-- End of picture text -->

which is one AEP correlate of (70), and which can be used to define qualia objective functions for the reinforcement-qualia setting such as 



<!-- Start of picture text -->
i max − 1 end( i ) − 1<br> π ( Pt, At, Mt ) <br>q(alg) =  E � ξ ( i ) � (77)<br> i =0 t =start( i ) π ( Pt, At, Mt− 1)  .<br><!-- End of picture text -->

However, there are three nuances associated with using (76) to measure the reinforcement of instantaneous behavior at time _t_ , which we discuss in Sections 11.2.1–11.2.3. 

**11.2.1 Nuance 1: Memory Can Be More Than Policy Parameters** The agent’s memory _Mt_ can contain more than just policy parameters. For example, a hierarchical RL agent using the options framework [59] 

> 51Due to the previously described issues with the AEI, this section focuses on the most general of the settings introduced in this report: the AEP setting. 

> 52Recall from Section 3.1.4 that an RL algorithm interacting with an MDP can be modeled as an AEP where _Pt_ = ( _St, Rt_ ). Typically the parameterized policy will not depend on the reward component of the perception, i.e., for all perceptions _p_ = ( _s, r_ ) and perception-policy parameters _θ_ , _π_ ( _p, ·, θ_ ) will not depend on _r_ . 

26 

might store information about the currently active option, and this option might change when _Mt−_ 1 changes to _Mt_ . In this case, the likelihood ratio in (76) would arguably not measure how much more likely _At_ becomes if the agent finds itself in a “similar situation,” since it compares primitive action probabilities under entirely different options. 

As another example, when faced with partially observable environments, the agent’s memory _Mt_ might encode estimates of unobserved aspects of the environment (e.g., the _belief state_ [33] if the environment is a POMDP). Consider what would happen if the perception _Pt_ causes the agent to recognize that the unobserved aspects of the environment have very different values from the agent’s previous belief (e.g., the belief state changes significantly). In this case _Mt_ encodes more than changes to a parameterized policy—it also encodes the updated estimates of the unobserved aspects of the environment (e.g., the updated belief state). So, (76) does not measure how much more likely _At_ is if the agent were to find itself in a “similar situation,” since _Mt_ and _Mt−_ 1 can correspond to the agent having very different beliefs about the state of the environment.<sup>53</sup> 

These examples highlight that it is unclear how “reinforcement” can be quantified when considering agents whose memories are not clearly divided into a component that encodes the current context (e.g., belief state or active option) and a policy component that encodes how the agent acts given this context. After a policy update, determining whether a previously selected action is now more likely in “similar situations” requires changing or reverting the contextual components to obtain a similar situation, but not the policy components, since they encode the change that is being measured (the potential reinforcement). Although there may exist a clear delineation between contextual and policy components of agent memory for some RL algorithms, like BAC algorithms, for other algorithms these components could be deeply intertwined. Lacking a clear delineation between these components, we find it challenging to quantify or precisely define reinforcement, and recognize that, at best, (76) measures a reinforcement-like property. 

## **11.2.2 Nuance 2: Repeated Perception Update** 

Consider the meaning of _π_ ( _Pt, At, Mt_ ) more closely. Expanding the definition of _π_ ( _Pt, At, Mt_ ) gives: 



<!-- Start of picture text -->
π ( Pt, At, Mt ) = Pr( At =  At|Pt =  Pt, Mt− 1 =  Mt ) . (78)<br><!-- End of picture text -->

Notice that the probability that _At_ = _At_ seems to trivially be one. This same issue has a more subtle influence through the condition that _Mt−_ 1 = _Mt_ . The mathematical expression describes the event that the agent’s memory is the same at times _t_ and _t −_ 1—an event that is often impossible (e.g., due to decaying eligibility traces within BAC). However, that is not the actual meaning of _π_ ( _Pt, At, Mt_ )—recall that _π_ was defined in (75) in terms of constants (not random variables) _p, a,_ and _m_ . So, in (78) the event _Mt−_ 1 = _Mt_ really indicates a counterfactual consideration of what would have happened if at time _t −_ 1 the memory took the value that it ended up having at time _t_ (without the condition that the memory does not change from time _t −_ 1 to _t_ ). This is generally what we desire—counterfactual consideration of how much more likely _At_ would have been with the updated agent memory. 

However, consider _π_ ( _Pt, At, Mt_ ) even more closely. First, let _Pt_<sup>_′, A′_</sup> _t_<sup>_,_</sup> and _Mt_<sup>_′_denotetheperception,action,andmemoryattime</sup><sup>_t_.These</sup> alternate random variable names allow us to differentiate between the observed values and counterfactual considerations. The term _π_ ( _Pt_<sup>_′, A′_</sup> _t_<sup>_, M_</sup> _t_<sup>_′_)</sup> is then the probability that _At_ = _A_<sup>_′_</sup> _t_<sup>if</sup><sup>_Pt_=</sup><sup>_P ′_</sup> _t_<sup>and</sup><sup>_Mt−_1=</sup><sup>_M ′_</sup> _t_<sup>(notice</sup> that the memories have different time subscripts). 

> 53Section 11.2.2 suggests that these two examples may be more dramatic if the change of active option or significant change to the belief state would occur if the agent were to perform two consecutive updates using _Pt_ . However, the implications of these arguments remain unchanged. 

To see how _Mt−_ 1 influences _At_ , recall that _Mt−_ 1 influences _Mt_ , which then determines _At_ . More specifically, _Mt ∼ dm_ ( _Mt−_ 1 _, Pt_ ) and _At_ = _fa_ ( _Mt_ ). So, the probability that _At_ = _A_<sup>_′_</sup> _t_<sup>if</sup><sup>_Pt_=</sup><sup>_P ′_</sup> _t_ and _Mt−_ 1 = _Mt_<sup>_′_(i.e.,</sup><sup>_π_(</sup><sup>_P ′_</sup> _t_<sup>_, A′_</sup> _t_<sup>_, M_</sup> _t_<sup>_′_))istheprobabilitythat</sup><sup>_Mt∼_</sup> _dm_ ( _Mt_<sup>_′, Pt_) produces a value of</sup><sup>_Mt_such that</sup><sup>_fa_(</sup><sup>_Mt_) =</sup><sup>_A′_</sup> _t_<sup>.So, based</sup> on this counterfactual reasoning, _π_ ( _Pt_<sup>_′, A′_</sup> _t_<sup>_, M_</sup> _t_<sup>_′_)istheprobabilityof</sup> action _At_ if _Mt−_ 1 were to be updated twice using the same perception _Pt_ —the first when _Mt_<sup>_′_</sup> _−_ 1<sup>transitioned to</sup><sup>_M ′_</sup> _t_<sup>due to</sup><sup>_P ′_</sup> _t_<sup>(which is equal to</sup> _Pt_ ), and the second when _Mt−_ 1 = _Mt_<sup>_′_transitioned to</sup><sup>_Mt_due to</sup><sup>_Pt_.</sup> 

So, for BAC algorithms applied to MDPs, _π_ ( _Pt, At, Mt−_ 1) gives the probability of action _At_ given _St_ and using the policy parameters that result from a single policy update starting from Θ _t−_ 1, which does correspond to _π_ ( _St, At,_ Θ _t_ ). However, _π_ ( _Pt, At, Mt_ ) gives the probability of action _At_ given _St_ and using the policy parameters that result from _two_ consecutive policy updates starting from Θ _t−_ 1 and both based on the same perception _Pt_ = ( _St, Rt_ ). These policy parameters are _not_ necessarily Θ _t_ +1, and so _π_ ( _Pt, At, Mt_ ) is not the same as _π_ ( _St, At,_ Θ _t_ +1). 

This second nuance highlights another reason for our inability to create an expression in terms of quantities from the AEP formulation that corresponds to _π_ ( _St, At,_ Θ _t_ +1) for BAC algorithms: The next-memory distribution characterizes both the agent’s learning and any stochasticity in how the agent acts. Without additional assumptions regarding how the next-memory distribution _dm_ can be decomposed (e.g., by considering a specific class of algorithms like BAC algorithms), learning and the stochastic aspects of acting cannot be disentangled in the AEP formulation. This suggests a modification of the AEP formulation so that the agent’s behavior is separated into a learning phase during which memory is updated, and a _stochastic_ acting phase during which the action is sampled. With such a formulation, the terms describing the acting phase could be queried with the updated memory to reason about action probabilities independent of additional learning updates. 

However, altering the AEP formulation to allow for a stochastic action phase introduces other more significant challenges. First, many RL algorithms like BAC require access to the values of previously sampled actions to perform their updates, and so _At_ must be encoded within the agent’s memory.<sup>54</sup> If the stochastic action phase can modify the agent’s memory (to store _At_ ), then it is unclear how the agent’s dynamics should be divided into learning and acting phases. Second, introducing a stochastic action phase can introduce a new type of exploitability if the same physical system can be modeled as two different RL algorithms (due to different splits between the learning and acting phases) that result in different qualia experiences of the agent. This exploitability would likely be a problem for qualia objectives based on likelihood ratios, since different divisions into learning and acting phases could change the conditional distributions of actions. 

In conclusion, it is unclear how learning and (stochastic) acting can be disentangled. Their entanglement poses a challenge for quantifying reinforcement because, if an agent were to be placed back in a “similar situation,” it could learn (e.g., perform another policy update) prior to selecting any actions. As described in Section 11.2.4, we will circumvent this problem by focusing on specific classes of RL algorithms, like BAC algorithms, for which learning and acting can be naturally disentangled. 

## **11.2.3 Nuance 3: Ill-Defined Conditional Probabilities** 

It may be the case that (75) is often undefined. For example, if _Mt_ and _Pt_ each encode the current time _t_ , then _π_ ( _Pt, At, Mt_ ) is always undefined because it would condition on the impossible event that the time encoded within _Pt_ and _Mt−_ 1 are the same. 

> 54Alternatively, _At_ could be encoded within _Pt_ +1, but that could require the environment to encode _At_ within its state, _St_ +1. It seems unnatural to require the physical properties that correspond to _At_ , which the environment may not rely on after generating the environment state _St_ +1, to be encoded in _St_ +1 rather than the agent’s memory. 

27 

This issue stems from imprecise mathematical notation—when we write (75) we mean to describe the probability that the agent would select action _a_ if it were to be faced with perception _p_ and previous memory _m_ at time _t_ , even though this event might not actually be possible. However, this is not what we wrote because we used a conditional probability, and conditional probabilities are undefined when the event they condition on cannot occur.<sup>55</sup> 

This imprecision is pervasive in RL literature. For example, it occurs any time authors define episodic MDPs that have a unique initial state _s_ 0 and then define the action-value function to be _q_<sup>_π_</sup> ( _s, a_ ) = **E** [<sup>�</sup><sup>_∞_</sup> _t_ =0<sup>_γtRt|S_0=</sup><sup>_s, A_0=</sup><sup>_a_], since this would result in</sup><sup>_qπ_(</sup><sup>_s, a_) being</sup> undefined for all but the initial state. 

Although it is technically imprecise to condition on events that cannot occur, it is not a significant concern when work otherwise explains what would happen (via expressions for the dynamics of stochastic processes) if the event being conditioned on were to happen (even if it cannot happen). For example, given an MDP, it is clear what the distribution of<sup>�</sup><sup>_∞_</sup> _t_ =0<sup>_γtRt_would be in the event that</sup><sup>_S_0=</sup><sup>_s_and</sup><sup>_A_0=</sup><sup>_a_, even if</sup> _s_ is not a possible initial state of the MDP. Here we appeal to similar reasoning, but recognize that this presents a point of technical imprecision of this report. 

## **11.2.4 A Path Forward** 

Although the challenges that we have encountered when defining likelihood-ratio qualia objectives for AEPs might be overcome in future work, for now we restrict our focus to BAC algorithms (and variants of BAC algorithms), since they circumvent these challenges. Because BAC algorithms have an explicit perception-policy parameterization _π_ BAC and policy parameters Θ _t_ , they have a clear delineation of the policy components of memory (i.e., policy parameters). This avoids the challenges discussed in Section 11.2.1. The explicit inclusion of _π_ BAC and Θ _t_ also provides a clear stochastic action selection mechanism that allows for the disentanglement of learning and acting, thereby avoiding (but not resolving) the challenges discussed in Section 11.2.2. 

The perception-policy parameterization _π_ BAC characterizes the conditional action distribution given _Pt_ and Θ _t_ according to the expression _At ∼ π_ BAC( _Pt, ·,_ Θ _t_ ). When applied to MDPs where _Pt_ = ( _St, Rt_ ), the perception-policy parameterization typically only depends on the state component of the perception, and so with a mild abuse of notation we can write _At ∼ π_ BAC( _St, ·,_ Θ _t_ ), making _π_ BAC a parameterized policy for MDPs as defined in Appendix A.1. This allows us to also focus on qualia objective functions like the one in (71). 

## **11.3 Representation-Robustness of Likelihood-Ratio Objectives** 

We motivated the reinforcement-qualia setting partially by asserting that it results in representation-robust qualia objective functions. In this section we show that qualia objective functions like (71) are representation robust. Recall that, when discussing (71), we are considering only AEPs that model RL algorithms interacting with MDPs, and furthermore RL algorithms that use a parametric policy with parameters Θ _t_ (encoded within _Mt_ ), such that _π_ ( _s, a, θ_ ) = Pr( _At_ = _a|St_ = _s,_ Θ _t_ = _θ_ ). 

We begin by establishing the representation-robustness of (71) when _St_ and Θ _t_ are discrete random variables (recall that in this report we already assume that _At_ is a discrete random variable). In order to establish this robustness, we must show that the value of the qualia objective function does not change if alternate representation functions are used. For (71) it suffices to show that the likelihood ratio<sup>56</sup> 



<!-- Start of picture text -->
Lt ≜ π ( St, At,  Θ t +1) (79)<br>π ( St, At,  Θ t )<br><!-- End of picture text -->

> 55For any events _A_ and _B_ , Pr( _A|B_ ) is defined to be Pr( _A ∩ B_ ) _/_ Pr( _B_ ). If _B_ cannot occur, then Pr( _B_ ) is zero, and so Pr( _A|B_ ) is undefined due to division by zero. 

> 56The definition of the likelihood ratio in (70) is reproduced here for convenience. 

does not change under alternate representation functions, since the other parts of the objective do not depend on _Pt_ , _Mt_ , or _At_ for any _t_ (other than with regard to episode termination, which is unchanged due to the restriction to termination-preserving representation functions in the definition of representation exploitability). 

To state this more formally, consider an AEP with representation functions ( _ρSt, ρAt, ρ_ Θ _t_ )<sup>_∞_</sup> _t_ =0<sup>.Next, consider an AEP with the same underly-</sup> ing physical properties, including the same dynamics of the physical properties, but with any alternate representation functions ( _ρ_<sup>_′_</sup> _St_<sup>_, ρ_</sup> _A_<sup>_′_</sup> _t_<sup>_, ρ_</sup> Θ<sup>_′_</sup> _t_<sup>)</sup> _t_<sup>_∞_</sup> =0<sup>,</sup> which define the random variables 



<!-- Start of picture text -->
St ′ =  ρ′ St (Φ S t ) , A t ′ =  ρ′ At (Φ A t ) , and Θ t ′ =  ρ′ Θ t (ΦΘ t ) , (80)<br><!-- End of picture text -->

for all times _t_ .<sup>57</sup> In order to show that (71) is representation robust, it suffices to show that, for all such alternate representation functions, 



<!-- Start of picture text -->
π ( St, At,  Θ t +1) = π ( S t ′, A′ t ,  Θ ′ t +1 ) (81)<br>π ( St, At,  Θ t ) π ( St ′, A t ′ ,  Θ t ′ ) .<br><!-- End of picture text -->

To establish (81), we eliminate the need to consider random variables by showing the equivalence for all possible values of the random variables given the underlying physical properties. Consider all possible states _s_ , actions _a_ , and policy parameters _θ_ at time _t_ . Each corresponds to unique underlying physical properties, _ρ_<sup>_−_</sup> _St_<sup>1(</sup><sup>_s_),</sup><sup>_ρ−_</sup> _At_<sup>1(</sup><sup>_a_), and</sup><sup>_ρ−_</sup> Θ _t_<sup>1(</sup><sup>_θ_), respectively.</sup> These, in turn, correspond to unique alternate values of the state, action, and policy parameters: 



<!-- Start of picture text -->
s ′ =  ρ ′ St ( ρ− St 1( s )) , a′ =  ρ A ′ t ( ρ− At 1( a )) , and θ′ =  ρ Θ ′ t ( ρ− Θ t 1( θ )) . (82)<br><!-- End of picture text -->

We will show that 



<!-- Start of picture text -->
π ( s, a, θ ) =  π ( s ′ , a ′ , θ ′ ) , (83)<br><!-- End of picture text -->

which therefore implies that 



<!-- Start of picture text -->
π ( s, a, θt +1) = π ( s′, a′, θ t ′ +1 ) (84)<br>π ( s, a, θt ) π ( s ′ , a ′ , θt ′ ) ,<br><!-- End of picture text -->

for all possible _s, s_<sup>_′_</sup> _, a, a_<sup>_′_</sup> _, θt, θt_<sup>_′, θt_+1</sup><sup>_,_and</sup><sup>_θ_</sup> _t_<sup>_′_</sup> +1<sup>, which implies (81).</sup> We now establish (83): 



<!-- Start of picture text -->
π ( s, a, θ ) = Pr( At =  a|St =  s,  Θ t =  θ ) (85)<br>( a )<br>= Pr � At =  a ��Φ St =  ρ−St 1 ( s ) ,  ΦΘ t =  ρ− Θ t 1( θ ) � (86)<br>( b )<br>= Pr � At =  a ���Φ St =  ρ′−St 1 ( s′ ) ,  ΦΘ t =  ρ′− Θ t 1( θ′ ) �<br>( c )<br>= Pr ( At =  a|St ′ =  s′,  Θ ′ t =  θ′ ) (87)<br>= π ( s ′ , a ′ , θ ′ ) , (88)<br><!-- End of picture text -->

where 

• **(a)** follows from the definition of the representation functions. Since 



<!-- Start of picture text -->
s  =  ρSt (Φ St ) and θ =  ρ Θ t (ΦΘ t ) , (89)<br><!-- End of picture text -->

conditioning on _St_ = _s_ and Θ _t_ = _θ_ is equivalent to conditioning on the underlying physical properties Φ _St_ = _ρ_<sup>_−_</sup> _St_<sup>1(</sup><sup>_s_) and ΦΘ</sup> _t_<sup>=</sup><sup>_ρ−_</sup> Θ _t_<sup>1(</sup><sup>_θ_).</sup> • **(b)** follows because we assume that the alternate representation functions _ρ_<sup>_′_</sup> _St_<sup>and</sup><sup>_ρ′_</sup> Θ _t_<sup>are defined on the same underlying physical proper-</sup> ties. That is, 



<!-- Start of picture text -->
s ′ = ρ ′ St (Φ S t ) (90)<br><!-- End of picture text -->



<!-- Start of picture text -->
= ρ ′ St � ρ − St 1( s ) � , (91)<br><!-- End of picture text -->

57Notice that in (80) the physical properties are Φ _St_ , Φ _At_ and ΦΘ _t_ , not Φ _′St_<sup>, Φ</sup><sup>_′_</sup> _At_<sup>and</sup> Φ<sup>_′_</sup> Θ _t_<sup>, since the focus is on an AEP with the same underlying physical properties.</sup> 

28 

and so, applying _ρ_<sup>_′−_</sup> _St_<sup>1to both sides of (91),</sup> 



<!-- Start of picture text -->
ρ ′− St 1( s′ ) = ρ′− St 1 � ρ ′ St � ρ − St 1( s ) �� (92)<br>= ρ − St 1( s ) . (93)<br><!-- End of picture text -->

Similarly, 



<!-- Start of picture text -->
θ ′ = ρ ′ Θ t (ΦΘ t ) (94)<br>= ρ ′ Θ t � ρ − Θ t 1( θ ) � , (95)<br><!-- End of picture text -->

and 



<!-- Start of picture text -->
ρ ′− Θ t 1( θ′ ) = ρ′− Θ t 1 � ρ ′ Θ t � ρ − Θ t 1( θ ) �� (96)<br>= ρ − Θ t 1( θ ) . (97)<br><!-- End of picture text -->

Hence, by (93), conditioning on Φ _St_ = _ρ_<sup>_−_</sup> _St_<sup>1(</sup><sup>_s_)isequivalentto</sup> conditioning on Φ _St_ = _ρ_<sup>_′−_</sup> _St_<sup>1(</sup><sup>_s′_),and,by(97),conditioningon</sup> ΦΘ _t_ = _ρ_<sup>_−_</sup> Θ _t_<sup>1(</sup><sup>_θ_) is equivalent to conditioning on ΦΘ</sup> _t_<sup>=</sup><sup>_ρ′−_</sup> Θ _t_<sup>1(</sup><sup>_θ′_).</sup> • **(c)** simply rephrases the conditioning back in terms of the alternate random variables _St_<sup>_′_and Θ</sup> _t_<sup>_′_, since</sup> 



<!-- Start of picture text -->
�Φ St =  ρ ′− St 1( s′ ) � ⇔ � ρ ′ St (Φ S t ) =  ρ S ′ t ( ρ′− St 1( s′ )) � (98)<br>⇔ρ ′ St (Φ S t ) =  s′ (99)<br>⇔St ′ =  s′, (100)<br><!-- End of picture text -->

and similarly 



<!-- Start of picture text -->
�ΦΘ t =  ρ ′− Θ t 1( θ′ ) � ⇔ (Θ ′ t =  θ′ )  . (101)<br><!-- End of picture text -->

In conclusion, we have shown that (88) holds, which implies (84), which in turn implies (81), and hence the representation-robustness of (71). Although we have only shown that (71) is representation robust when _St_ , _At_ , and Θ _t_ are discrete random variables, we conjecture that this robustness extends to all random variables _St_ , _At_ , and Θ _t_ (discrete, continuous, or hybrid), and furthermore that similar objectives like (72) and even (77) are also representation robust in this general setting. For many density-based approaches to showing robustness when random variables are continuous, one might expect to require additional assumptions that restrict which representation functions are allowed— such as monotonicity and continuity of derivatives (arising from standard change-of-variable formulas [10, Theorem 2.1.5]), differentiability (as in proofs of the invariance of _f_ -divergences under diffeomorphisms [47]), or even affine or measure-preserving properties. However, we conjecture that none of these additional assumptions are necessary—invertibility and measurability of the representation functions are sufficient to show representation-robustness. 

## **11.4 Is the Reinforcement-Qualia Assumption Reasonable?** 

Recall from Section 4 that neuroscientific research suggests that dopamine signals RPEs in human brains. Also, as discussed in Section 10.4, one objection to the RPE-qualia setting was that dopamine does not always result in pleasurable qualia. Rather, dopamine is associated more with motivation and “wanting” than “liking.” If positive RPEs (e.g., increased activity of dopaminergic neurons) both **(a)** cause reinforcement and **(b)** can result in undesirable qualia, this suggests that reinforcement could also be associated with undesirable qualia, undermining the reinforcement-qualia assumption. 

However, there are at least two reasons that the reinforcement-qualia setting deserves further consideration: 

1. Even if reinforcement does not perfectly correlate with the quality of an agent’s qualia, it may still be a useful proxy. Just as dopamine often co-occurs with pleasurable qualia, RPEs and reinforcement may often co-occur with pleasurable qualia, making them both reasonable surrogates or proxies for the unknown function characterizing the quality of agent qualia. Until a qualia objective function or setting is found that better matches observed characteristics of pleasurable qualia in humans, the reinforcement-qualia setting may serve as a reasonable approximation. 

2. The logical argument above relies on both **(a)** and **(b)** . Depending on how actions and reinforcement are defined, **(a)** may not be true— i.e., dopamine in (the relevant parts of) human brains and positive RPEs in standard RL agents may _not_ always result in reinforcement. Consider AEP models (or related formulations) where the agent is part of the environment. Typically we think of the agent’s actions as the means by which it influences the environment _external_ to itself. However, if the agent is considered part of the environment, then its actions may also include the means by which it influences itself. For example, an animal’s thoughts, changes in neural activity, connectivity, or morphology, or an RL agent’s weight updates might all be viewed as part of the agent’s action. 

   - From this perspective, it becomes less clear that dopamine consistently corresponds to reinforcement: while it may be highlycorrelated with reinforcement at the behavioral level, it may not correspond to reinforcement when considering the agent’s entire action, including effects on its own internal state. So, RPEs may not always cause reinforcement in agents—whether human, animal, or artificial—and hence **(a)** may not be true. 

Recognizing these potential concerns and mitigating arguments, we proceed under the reinforcement-qualia setting in the remainder of this report. While the setting may not reflect the actual mechanisms underlying the valence of qualia, it remains a plausible and useful framework for exploring how reinforcement might shape agent experience. 

## **11.5 Learning from Reinforcement and Inhibition** 

Strategies for improving the agent’s qualia in the reinforcement-qualia setting will bias the agent toward the reinforcement of behavior rather than the inhibition of behavior. A natural question is whether such a _reinforcement bias_ will necessarily interfere with learning, resulting in worse performance. For example, in order to get from some initial policy to a specific final policy (e.g., an optimal policy for an MDP), is there some unavoidable amount of inhibition (to unlearn bad actions, or actions that are less-likely in the final policy)? 

If reinforcement is quantified in terms of the cumulative reinforcement of instantaneous behavior at time _t_ , as defined in (70), the answer is “no”— an agent can learn entirely via reinforcement, entirely via inhibition, or using a mixture of the two, and performance is not _directly_ related to which of these approaches the agent uses to learn. Consider an example environment with two actions, _a_ + and _a−_ , and some perception _p_ (or MDP state _s_ ) for which selecting _a_ + is better than selecting _a−_ . There are at least three ways the agent can change its policy after selecting an action given perception _p_ so that, over time, it learns to favor _a_ +. 

1. **Learning via reinforcement and inhibition.** Whenever the agent selects action _a_ +, it could _increase_ the probability that it selects _a_ + in the future, and whenever the agent selects action _a−_ , it could _decrease_ the probability that it selects _a−_ . Together these updates act to rapidly drive up the probability of _a_ + and down the probability of _a−_ . Notice that this corresponds to reinforcing _a_ + whenever it is chosen, and inhibiting _a−_ whenever it is chosen. 

29 

2. **Learning via reinforcement only.** Whenever the agent selects action _a_ + it could _significantly_ increase the probability that it selects _a_ +, and when it selects _a−_ it could _slightly_ increase the probability that it selects _a−_ . Because the distribution over actions is a probability distribution, increasing the probability of one action must decrease the probability of the other action by the same amount, and vice versa. So, significantly increasing the probability of _a_ + must also significantly decrease the probability of _a−_ , and slightly increasing the probability of _a−_ must also slightly decrease the probability of _a_ +. Hence, even though the agent always reinforces its most recent behavior (whichever action it took), by making larger reinforcements when action _a_ + is taken, over time the net change to the distribution can still increase the probability of _a_ + and decrease the probability of _a−_ . 

3. **Learning via inhibition only.** Whenever the agent selects action _a_ +, it could _slightly_ decrease the probability that it selects _a_ +, and when it selects _a−_ it could _significantly_ decrease the probability it selects _a−_ . This case mirrors the reinforcement only case—over time the net change to the distribution can still increase the probability of _a_ + and decrease the probability of _a−_ . 

These examples show that a distribution over two actions can be iteratively shifted toward a target distribution using any combination of reinforcement and inhibition. The key idea is that performance can improve through a range of adjustments to action probabilities—whether by increasing the likelihood of all actions when they occur (with preferred actions increased the most), decreasing the likelihood of all actions when they occur (with dispreferred ones decreased the most), or anything in between. This principle generalizes to settings with more than two actions, and even to continuous action spaces. 

However, this strategy only works if desired actions are made sufficiently more likely at each step (where the precise meaning of “sufficiently” depends on how often each action is chosen). Consider the previous example where the probability of _a_ + is increased and the probability of _a−_ is decreased, entirely via reinforcement. If _a_ + occurs infrequently and the increases in the probability of _a_ + when it occurs are not large enough, then the many smaller increases in the probability of _a−_ (which cause corresponding small decreases in the probability of _a_ +) could overwhelm the less frequent increases in the probability of _a_ + when it is chosen, resulting in a net _decrease_ in the probability of _a_ +. So, although learning solely via reinforcement is possible, it requires careful consideration to ensure that the expected update results in a net increase in the probabilities of desired actions. 

## **11.5.1 Policy Gradient Methods and Reinforcement Bias** 

This careful balancing of updates is well-understood in the case of policy gradient algorithms for MDPs that are finite, episodic, and discounted. Adopting our notation for such MDPs (as defined in Appendix A.1), policy gradient methods store a parameterized policy and adjust the parameters Θ _t_ via (stochastic, batch, and/or otherwise approximate) gradient ascent on the discounted objective _J_ defined in (126) in Appendix A.1. The gradient of this objective is called the _policy gradient_ and can be written as [67] 



<!-- Start of picture text -->
∂ ln � π ( St, At, θ )�<br>∇J ( θ ) =  E � γ t Gt ∂θ , (102)<br>� t∞ =0 �����Θ ∀t =  θ �<br><!-- End of picture text -->



<!-- Start of picture text -->
where Θ ∀t =  θ  is shorthand for the event  ∀t ∈ N , Θ t =  θ . 58<br><!-- End of picture text -->

> 58To ensure the existence of this gradient, we restrict out attention to parameterized policies for which _∂π_ ( _s, a, θ_ ) _/∂θ_ exists for all states _s_ , actions _a_ , and policy parameters _θ_ . Furthermore, to simplify later expressions like (108), we require _π_ ( _s, a, θ_ ) _̸_ = 0 for all _s_ , _a_ , and _θ_ , as is typically the case when using softmax action selection. 

Furthermore, it is well-known that for any function _b_ : _S →_ R, subtracting a _baseline b_ ( _St_ ) from _Gt_ does not alter this expectation [67, 62]: 



<!-- Start of picture text -->
� π ( St, At, θ )�<br>∇J ( θ ) =  E � γ t ( Gt − b ( St )) ∂ ln ∂θ ,<br>� t∞ =0 �����Θ ∀t =  θ �<br>(103)<br><!-- End of picture text -->

since the expected contribution of the baseline is 



<!-- Start of picture text -->
� π ( St, At, θ )�<br>E � γ t b ( St ) ∂ ln ∂θ (104)<br>� t∞ =0 �����Θ ∀t =  θ �<br>∂ ln � π ( St, At, θ )�<br>= E � γ t b ( St ) E ∂θ ,<br>� t∞ =0 � ����� St,  Θ ∀t =  θ ������Θ ∀t =  θ �<br>(105)<br><!-- End of picture text -->

but 



<!-- Start of picture text -->
∂ ln � π ( St, At, θ )�<br>E (106)<br>∂θ<br>� ����� St,  Θ ∀t =  θ �<br>1 ∂π ( St, At, θ )<br>= E (107)<br>� π ( St, At, θ ) ∂θ ���� St,  Θ ∀t =  θ �<br>= 1 ∂π ( St, a, θ )<br>� Pr(� At =  a � |S � t,  Θ t =  θ �) π ( St, a, θ ) ∂θ (108)<br>a∈A<br>= π ( St,a,θ )<br>= ∂π ( St, a, θ )<br>� ∂θ (109)<br>a∈A<br>∂<br>=<br>� ∂θ Pr( At =  a|St =  s,  Θ t =  θ ) (110)<br>a∈A<br>= ∂θ ∂ � Pr( At =  a|St =  s,  Θ t =  θ ) (111)<br>a∈A<br>� �� �<br>=1<br><!-- End of picture text -->



<!-- Start of picture text -->
=0 , (112)<br><!-- End of picture text -->

and so (105) (the expected contribution of the baseline) is zero. Although the inclusion of a baseline does not alter the expectation, it _does_ alter sample-based estimates of the policy gradient such as the unbiased estimate 



<!-- Start of picture text -->
∞<br>�<br>� π ( St, At, θ )�<br>∇J ( θ ) = � γ t � Gt − b ( St )� ∂ ln ∂θ . (113)<br>t =0<br><!-- End of picture text -->

The impact of baselines can be viewed in several different ways. Originally, baselines were viewed as mean-zero control variates [49, Section 4.4.2]—mechanisms for reducing the variance of estimators like (113). Following this perspective to its logical conclusion results in the selection of _optimal variance baselines_ , which maximally reduce the variance of (113) [29]. 

However, practitioners found that, despite minimizing variance, optimal variance baselines do not result in optimal _performance_ . This resulted in the more recent perspective that _b_ ( _St_ ) tunes how _committal_ or _non-committal_ an RL algorithm is [13]. That is, when _b_ ( _St_ ) tends to be a large negative value, it seems to result in committal behavior—the agent being faster to adopt the actions it currently favors in each state. On the other hand, when _b_ ( _St_ ) tends to be a large positive value, it seems to result in non-committal behavior—the agent being slower to adopt the actions it currently favors in each state. 

Whether committal or non-committal learning results in better performance likely depends on the problem at hand. For non-adversarial problems where the agent favoring an action in a state early during learning typically means that the action will in fact turn out to be optimal, 

30 

committal behavior may result in better performance. For adversarial problems, like the chain environments [58] that are often used to evaluate algorithms that are designed to be robust to worst-case scenarios, the agent is likely to initially favor suboptimal behavior, and so non-committal behavior may often result in better performance (since it allows the agent to more easily fix its initial erroneous conditional action preferences). 

However, there is a third interpretation of the baseline: it modulates the tradeoff between reinforcement and inhibition. To see why, we first examine the components of (113). For each time _t_ , the term 



<!-- Start of picture text -->
∂<br>∂θ ln � π ( St, At, θ )� (114)<br><!-- End of picture text -->

is a direction in policy parameter space that increases the log-probability of action _At_ in state _St_ . Since the logarithm is monotonic, this is also a direction that increases _π_ ( _St, At, θ_ )—the probability of selecting _At_ in _St_ . 

Now consider the scalar multiplier _γ_<sup>_t_</sup> ( _Gt − b_ ( _St_ )) in (113). When this term is positive, the update changes the policy parameters in a direction that increases the probability of _At_ in _St_ , reinforcing the action.<sup>59</sup> When it is negative, the update moves the policy parameters in the opposite direction, inhibiting the action. In this way, _γ_<sup>_t_</sup> ( _Gt − b_ ( _St_ )) determines whether the update reinforces or inhibits the most recent behavior. 

Since _γ_<sup>_t_</sup> is non-negative, the baseline _b_ ( _St_ ) directly modulates the tradeoff between reinforcement and inhibition. A lower baseline (e.g., a large negative value) increases _Gt − b_ ( _St_ ), promoting reinforcement.<sup>60</sup> A higher baseline (e.g., a large positive value) reduces _Gt − b_ ( _St_ ), promoting inhibition. In general, the smaller the baseline, the more the update favors reinforcement; the larger the baseline, the more it favors inhibition. 

Although _b_ ( _St_ ) clearly influences whether reinforcement or inhibition occurs at each time _t_ , its overall impact on the full policy update is less clear. First, note that the unbiased estimate of the policy gradient in (113) aggregates contributions from many time steps, and cannot generally be computed using information from a single time step alone. As a result, algorithms like REINFORCE [67], which use this estimator to perform stochastic gradient ascent, do not update the policy at every time step. Instead, they compute a policy update from a batch of data that spans multiple time steps—often an entire episode. This batching behavior has an important consequence: during most time steps (all time steps between policy updates), the policy parameters remain unchanged, so Θ _t_ +1 = Θ _t_ . Consequently, the reinforcement of instantaneous behavior at time _t_ , as defined in (70), is equal to one—indicating that neither reinforcement nor inhibition occurs at that time. Hence, qualia objectives that measure the cumulative reinforcement of instantaneous behavior will only consider the reinforcement of actions that occur immediately prior to policy updates. 

This observation suggests the need for qualia objective functions that, at the moment of a policy update, measure the cumulative reinforcement of all actions taken since the previous policy update. Rather than pursuing this direction—which was explored by Derek Lacy in his honors thesis [36] and in a forthcoming manuscript [37]—we focus here on BAC algorithms, which perform policy updates at every time step. 

## **11.6 Adding Reinforcement Baselines to BAC** 

In this section we show how, for MDP environments where _Pt_ = ( _St, Rt_ ), a negative baseline can be incorporated into BAC algorithms to promote reinforcement. We call such baselines that are added for the 

59This reasoning relies on the assumption that the step size is sufficiently small. 

> 60Consider the case where _b_ ( _St_ ) is negative. If _Gt_ is positive, the baseline results in further reinforcement. If _Gt_ + _b_ ( _St_ ) is negative, the baseline results in decreased inhibition. If _Gt_ is negative but _Gt_ + _b_ ( _St_ ) is positive, the baseline results in a flip from inhibition to reinforcement. 

purpose of promoting reinforcement _reinforcement baselines_ . Notice that reinforcement baselines are distinguished from other baselines only by their purpose, not by how they influence updates. Also, the term reinforcement _baseline_ is easily confused with reinforcement _bias_ . Reinforcement baselines are one mechanism for inducing a reinforcement bias (i.e., a shift in the agent’s behavior toward learning from reinforcement rather than inhibition). 

BAC algorithms do not typically include an additional baseline term. In Appendix F we show how the policy update of the BAC algorithm relates to the policy gradient. In this derivation, an additional baseline _b_ ( _St−_ 1) in the policy gradient carries through and appears as an additive term to the TD error in the policy update:<sup>61</sup><sup>_,_62</sup> 



<!-- Start of picture text -->
� π BAC( St− 1 , At− 1 ,  Θ t− 1)�<br>Θ t ← Θ t− 1+ β (∆ t−b ( St− 1)) ∂ ln , (115)<br>∂ Θ t− 1<br><!-- End of picture text -->

where, as noted previously, we abuse notation by writing _π_ BAC( _St−_ 1 _, At−_ 1 _,_ Θ _t−_ 1) instead of _π_ BAC( _Pt−_ 1 _, At−_ 1 _,_ Θ _t−_ 1) because we have restricted our focus to MDPs, and for MDPs the policy parameterization is typically restricted to depend only on the state component of the perception _Pt−_ 1 = ( _St−_ 1 _, Rt−_ 1). Similarly, here the reinforcement baseline is defined to be a function of only the state component of the perception. So, for MDP environments where _Pt_ = ( _St, Rt_ ), the BAC algorithm with a reinforcement baseline corresponds to Algorithm 2 with line 21 replaced with (115). 

Notice that reinforcement baselines for BAC algorithms are identical to (explicit) TD error bonuses from Section 10.2.1 with TD error bonus inversion for the VFA weight update but not the policy parameter update (i.e., the bonus does not appear in the updates to the VFA weights _Wt_ , but does appear in the updates to the policy parameters Θ _t_ ). 

Although BAC algorithms are typically categorized as policy gradient algorithms, they follow estimates of the policy gradient that are biased due to a missing _γ_<sup>_t_</sup> term [63, 42], their use of an imperfect estimate of the state-value function when computing the TD error, and their changing the policy in the middle of each episode (which, for example, can result in a state distribution that comes from the application of a sequence of policies). Despite these sources of bias, baselines in BAC play the same role as baselines in policy gradient: they reduce variance and modulate both how committal the agent is and how much it favors reinforcement. 

The relation of BAC to the policy gradient is especially important in light of the earlier concern regarding how a reinforcement bias can cause desired (locally preferred)<sup>63</sup> actions to become less likely in expectation. That is, locally dispreferred actions that occur frequently might be reinforced more overall than locally preferred actions that occur less often, resulting in the net reinforcement of locally dispreferred actions 

> 61The policy update that results from the transition from _St_ to _St_ +1, and which produces the reward _Rt_ +1, occurs at time _t_ + 1 (since it depends on _St_ +1 it could not happen at time _t_ ). Hence, the baseline appears as a _b_ ( _St−_ 1) term rather than a _b_ ( _St_ ) term, since the time _t_ of the update is one time step after the action _At−_ 1 that is being reinforced or inhibited. 

> 62In RL literature, baselines are typically subtracted rather than added. We adopt this same convention to avoid confusion for readers familiar with baselines in RL. However, we note that adding the baselines would be more clear in the qualia optimization setting since then larger baselines would result in increased reinforcement (this would also result in adding positive reinforcement baselines to encourage reinforcement rather than subtracting negative reinforcement baselines). 

63Although it might be more intuitive to say that the concern is that a reinforcement bias could cause “better” or “optimal” actions to become less likely, that would not accurately characterize the issue. Because the gradient is a local optimization property, small updates in the direction of the policy gradient can cause the probability of optimal actions to decrease. When using function approximation, it can even occur that, for some state _s_ , an arbitrarily small step in the direction of the policy gradient decreases the conditional probability of every action in arg max _a∈A q_<sup>_π_</sup> ( _s, a_ ), where _q_<sup>_π_</sup> ( _s, a_ ) = **E** [ _Rt_ +1 + _v_<sup>_π_</sup> ( _St_ +1) _|St_ = _s, At_ = _a_ ]. We therefore write “locally preferred” to refer to actions that would (for some implicit state) be made more likely by an arbitrarily small step in the direction of the policy gradient, and “locally dispreferred” to refer to actions that would be made less likely. 

31 

and the net inhibition of locally preferred actions. When following the true policy gradient, this problem is avoided: the update direction is, by construction and definition, the gradient of the discounted objective, and it favors locally preferred actions. This guarantee does not necessarily extend to BAC algorithms due to their use of biased policy gradient estimates. Still, their status as approximate policy gradient algorithms makes it plausible that including reinforcement baselines in BAC algorithms promotes reinforcement without over-reinforcing frequently occurring but locally dispreferred actions. 

## **11.7 The Impact of Reinforcement Baselines on Performance** 

Next we examine how reinforcement baselines affect the performance of BAC in practice. Results from preliminary experiments that are not reported here gave us the following impressions regarding performance: 

1. **Little improvement.** The implicit baseline used by BAC algorithms (i.e., _b ≈ v_<sup>_π_</sup> ) is often nearly optimal, leaving little room for reinforcement baselines to improve performance. 

2. **Robustness.** Performance can be robust to the strength of the reinforcement baseline; that is, even a significant reinforcement bias may have minimal impact on overall performance. 

3. **Sensitivity.** Particularly for environments where the agent initially favors suboptimal actions, even small reinforcement baselines can significantly degrade performance. 

Because environments exhibit varying degrees of robustness or sensitivity to the strength of the reinforcement baseline, how frequently performance is robust is inherently tied to the distribution over environments under consideration. Consequently, altering this distribution can lead to opposing conclusions about the prevalence of robust performance, making it difficult to objectively assess whether performance is “often” robust. We therefore aim to clearly demonstrate the existence of both cases: one in which performance is robust and another in which it is sensitive to reinforcement baselines. These examples are not drawn from a specific distribution over environments, but the way they are constructed offers insight into the conditions under which performance tends to be robust or sensitive. 

The robust case uses a standard gridworld environment, chosen because it is representative of typical RL environments. In this environment, actions initially preferred by the agent often turn out to be optimal. The committal behavior that results from large negative reinforcement baselines is therefore reasonable, resulting in good performance even when the strength of the reinforcement bias is pushed to an extreme. This observation _suggests_ that in typical, non-adversarial settings, reinforcement baselines can be applied without significantly degrading performance— and in some cases, even the aggressive application of reinforcement baselines may have negligible impact. 

The sensitive case uses a chain-like environment, designed to show how the over-committal behavior caused by reinforcement baselines can degrade performance significantly. Agents interacting with this environment are likely to initially favor suboptimal actions, and reinforcement baselines can cause those early preferences to be reinforced too strongly. As a result, the agent struggles to recover from poor initial behavior. This highlights how performance sensitivity arises when early preferences are misleading. 

In Section 11.7.1 we describe the two environments in more detail. In Sections 11.7.2 and 11.7.3 we then describe the experiments and discuss the results. 

## **11.7.1 Environment Details** 

We now describe the two environments used in our experiments. The first is a standard 5 _×_ 5 gridworld environment. The second is a chainlike environment. Although neither is technically finite-horizon, both 

use _γ_ p = 1, and we adopt the expected (undiscounted) return as the performance objective: 



<!-- Start of picture text -->
p(alg) =  E � Gi , (116)<br>� ii =1max �<br><!-- End of picture text -->

where _i_ max = 500 episodes for both environments. 

**Gridworld.** The gridworld environment models an agent moving on a 5 _×_ 5 grid as depicted in Figure 7. The state indicates the position of the agent on the grid, resulting in 26 states (including _s∞_ ). The agent can select from four actions: up, down, left, and right, which deterministically move the agent one cell in the corresponding direction. If an action would cause the agent to leave the grid, the agent instead does not move. 

|Start|1|2|3|4|5||
|---|---|---|---|---|---|---|
||6||8|9|10||
||11|12|13|14|15||
||16|17|18|19|20||
||21|22|23|24|25|𝑠�<br>(End)|



**Figure 7:** Diagram of the gridworld environment, with numbers indicating states. The circle denotes the agent (in state 7), and the arrows coming from the agent indicate the four possible actions. The two red arrows indicate state transitions that result in a reward of zero (all others result in a reward of _−_ 1). 

Recall from Section 11.4 that in an alternate formulation the agent might be considered part of the environment. In such a formulation, the agent’s changes to its memory might also be construed as actions. In these initial experiments we do not take this perspective, instead modeling the agent as distinct from the environment. This results in a small and discrete set of four possible actions for the gridworld environment (and two actions for the subsequent chain environment). 

The agent begins in the top left corner (state 1), and the episode ends when the agent reaches the bottom right corner (state 25). The reward is always _−_ 1 (other than the two exceptions described next) to encourage the agent to reach the bottom right corner, at which point the episode ends and the negative rewards from the current episode stop. More precisely, state 25 always transitions to _s∞_ , and _Rt_ = 0 both when _St_ = _s∞_ (the state transitioned from 25 to _s∞_ , so the current episode is ending) and when _St−_ 1 = _s∞_ (it is the first time step of a new episode, and _Rt_ occurs before the first action of this new episode).<sup>64</sup> 

The return (sum of rewards) is negative the number of actions the agent takes to reach state 25. When considering only the performance objective, an optimal policy moves the agent from state 1 to state 25 using 8 actions, meaning that the optimal expected return (i.e., objective value) is _−_ 8. 

Notice that a BAC agent can initially learn to favor suboptimal actions. For example, if the agent is in state 7, the down and right actions are both optimal. However, the agent may initially favor the left action if it has learned an effective policy from state 6 but not from states 8 or 12 (perhaps due to having visited state 6 more often than 8 or 12). Even 

> 64We model the gridworld as an AEP environment, handling episode termination as in an AEP. However, the gridworld environment can also be modeled as an MDP wherein the time _t_ resets to zero for each episode. 

32 

though a BAC agent _can_ initially learn to favor suboptimal actions, the gridworld environment was not designed to adversarially cause this behavior. 

**Chain.** The chain environment, depicted in Figure 8, was inspired by the chain environments used to evaluate RL algorithms that are designed to be effective even for worst-case environments [58]. Intuitively, the agent moves along a chain of three states, _s_ 1, _s_ 2, and _s_ 3. In each state, it has the option to continue moving down the chain (action _a_ 2), or to end the episode immediately (action _a_ 1). As the agent moves along the chain, the rewards it receives are zero. However, when the episode ends, the agent receives a positive reward. If the agent ends the episode before reaching _s_ 3, it receives a reward of 1. If the agent reaches _s_ 3, the episode always ends (regardless of which action the agent selects) and the agent receives a reward of 10. 



<!-- Start of picture text -->
𝑎� 𝑎�<br>Start 𝑠� 𝑠� 𝑠�<br>𝑅� = 0 𝑅� = 0<br>𝑎� 𝑎� 𝑎� or  𝑎�<br>𝑅� = 1 𝑅� = 1 𝑅� = 10<br>𝑠�<br><!-- End of picture text -->

**Figure 8:** Diagram of the chain environment. 

An optimal policy causes the agent to move all the way down the chain to state _s_ 3 (i.e., the agent should select _a_ 2 in states _s_ 1 and _s_ 2), resulting in a return of 10. However, consider the behavior of a BAC agent during the very first episode if its policy is initially uniform random and its value function estimate is zero for every state. There is a 0 _._ 5 probability that the agent ends the episode immediately from _s_ 1 and a 0 _._ 5<sup>2</sup> = 0 _._ 25 probability that it reaches _s_ 2 and then ends the episode, for a total probability of 0 _._ 75 that the agent ends the episode prematurely. The reward of 1 when the episode terminates prematurely will result in a TD error of 1, causing the agent to reinforce the action that ended the episode prematurely. 

Once this suboptimal action has been reinforced, the agent becomes even more likely to select it in the future, potentially leading to further reinforcement of the same suboptimal behavior. However, when using a tabular policy representation as described in Section 11.7.2, and under mild technical assumptions (e.g., appropriate step size decay), policy gradient algorithms are guaranteed to converge to an optimal policy for this MDP [63, 1]. This suggests<sup>65</sup> that the BAC agent’s policy will eventually shift to favor optimal actions, although it may take considerable time for the agent to overcome the early reinforcement of suboptimal actions. 

## **11.7.2 Experimental Design and Gridworld Results** 

To evaluate the robustness of performance to reinforcement baselines for each environment, we performed a manual search for hyperparameters that are effective in terms of performance for each environment. Since we only aim to establish the existence of robust and sensitive settings, we did not perform a more rigorous hyperparameter optimization. The BAC hyperparameters selected for each environment are described in Appendix G. 

We evaluated performance and the prevalence of reinforcement when using constant reinforcement baselines, i.e., for all states _s_ , _b_ ( _s_ ) = _c_ for some constant _c_ . We experimented with three different values of _c_ : 

> 65BAC algorithms update the policy parameters in the direction of _estimates_ of the policy gradient—not in the direction of the actual policy gradient. The properties of these estimates are complicated by the interdependence of the actor and critic. Although convergence analyses exist for these settings [34, 9], the details are beyond the scope of this discussion. We simply note that true policy gradient methods converge to optimal behavior, and that BAC approximates such methods, hence the use of the term “suggests.” 

_c_ = 0, which corresponds to no reinforcement baseline, _c_ = _−_ 1, which corresponds to a moderate reinforcement baseline for these environments, and _c_ = _−_ 5, which corresponds to an aggressive reinforcement baseline for these environments. For each setting of _c_ and environment, we simulated _i_ max = 500 episodes of the BAC algorithm 10<sup>8</sup> times, i.e., we ran one hundred million trials for each environment and setting of _c_ . 

To evaluate performance, we plotted standard learning curves, showing the average (across trials) return for each episode, including standard deviation error bars.<sup>66</sup> Figure 9 shows the resulting performance plot for the gridworld environment (we present and discuss the results for the chain environment later in Section 11.7.3). Notice that negative the area above the learning curve is an approximation of the value of the performance objective in (116). All three curves and error bars are nearly perfectly overlapping, indicating that there is little difference in performance.<sup>67</sup> 



<!-- Start of picture text -->
Gridworld<br>0<br>20<br>40<br>60<br>80<br>100<br>0 100 200 300 400 500<br>Episode<br>c = 0 c = 1 c = 5<br>Return<br><!-- End of picture text -->

**Figure 9:** Learning curves (performance) on the gridworld environment as the reinforcement baseline is varied. Shaded error bars depict standard deviation. 

Whether Figure 9 provides meaningful evidence of performance robustness depends on the scale of the reinforcement baselines. If the tested values of _c_ (i.e., 0, _−_ 1, and _−_ 5) are too small in magnitude to meaningfully influence reinforcement, then the absence of performance differences across settings would not constitute strong evidence of robustness. In such a case, larger-magnitude (more negative) baselines would be needed to properly assess whether performance remains stable under aggressive reinforcement bias. 

We therefore evaluate the reinforcement bias by plotting, for each episode, the average per-time-step TD error, i.e., the average value of ∆ _t_ in that episode.<sup>68</sup> Here, we adopt the explicit TD error formulation (see Section 10.1), wherein the reinforcement baseline is included within the reported TD error values. For tabular BAC algorithms, this value provides one quantification of the prevalence of reinforcement—positive TD errors correspond to reinforcement and negative to inhibition, and the magnitude of the TD error scales the magnitude of the reinforcement 

> 66Standard deviation error bars quantify variance due to the stochasticity of the agent. Error bars reporting the standard error would quantify the uncertainty of the curve, but are not depicted. Their width would be one-ten-thousandth of the standard deviation error bars. 

> 67Performance improves slightly as the reinforcement bias increases. The average return with _c_ = 0 was approximately _−_ 14 _._ 53, while the average return with _c_ = _−_ 1 was approximately _−_ 14 _._ 48, and the average return with _c_ = _−_ 5 was approximately _−_ 14 _._ 19. These slight differences are inconsequential. 

> 68We only average the TD error (and later, the per-time-step reinforcement) over time steps when the TD error is defined—time steps where the BAC algorithm performs the “standard update” in Algorithm 2. 

33 

or inhibition.<sup>69</sup> The resulting plot is provided in Figure 10. 



<!-- Start of picture text -->
Gridworld<br>6<br>4<br>2<br>0<br>0 100 200 300 400 500<br>Episode<br>c = 0 c = 1 c = 5<br>Per-Time-Step TD Error<br><!-- End of picture text -->

**Figure 10:** Average per-time-step TD error on the gridworld environment as the reinforcement baseline is varied. Shaded error bars depict standard error. 

Unlike Figure 9, the error bars in Figure 10 depict standard _error_ . We report standard error rather than standard deviation because the variance (and standard deviation) of the _average_ TD error during an episode varies with the length of the episode (number of TD errors) in a way that makes the standard deviation challenging to interpret. Hence, in Figure 10 the error bars (which are too small to be seen) characterize the uncertainty of the curves. 

The solid black curve in Figure 10 shows that without a reinforcement baseline, the average TD error is negative early during learning, but quickly becomes positive, after which it peaks and then slowly decreases toward zero. This behavior is expected because early during learning the value function is optimistic (since it is initially zero everywhere, and the values of states are negative due to the constant negative rewards at nearly every time step). This optimism results in negative TD errors, as discussed in Section 10.2. It takes time for the optimism of the value function to fade as the VFA becomes more accurate. Once the VFA is accurate, the agent learns by reinforcing the actions it typically prefers, resulting in a shift toward positive TD errors. 

As the agent’s policy converges toward an optimal policy, the statevalue function also converges toward the optimal state-value function. Consequently, the VFA approximates a nearly stationary target (the optimal state-value function), and so it becomes increasingly accurate and eventually matches the true state-value function closely. When this happens, the TD errors, which represent discrepancies between estimates of a state’s value, become increasingly small on average. Ultimately, once the policy is stable (stationary) and the VFA accurately approximates the true state-value function, the average TD error approaches zero. 

The dashed red curve in Figure 10 shows that with a moderate reinforcement baseline of _c_ = _−_ 1, the average TD error is consistently positive. Compared to the _c_ = 0 case, the curve appears to be shifted upward by approximately one unit, while the overall trends remain otherwise unchanged. The upward shift indicates a moderate shift toward learning via reinforcement. Similarly, the dash-dot blue curve corre- 

> 69When using other (nonlinear) policy parameterizations this property may not always hold. For example, with certain other parameterizations, a positive TD error can result in the inhibition of behavior if the step size is too large. Also, as described in Section 11.7.1, notice that we are only considering the agent’s actions to be the MDP actions, not, for example, the agent’s weight updates as suggested in Section 11.4. Hence, TD error correlates well with reinforcement. Future work might assess reinforcement baselines with more general definitions of actions. 

sponding to the aggressive baseline _c_ = _−_ 5 shows a more pronounced positive shift, closely mirroring the shape of the solid black curve but offset upward by roughly five units. This larger upward shift indicates a more aggressive shift toward learning via reinforcement. 

Notice, however, that Figure 10 only shows the _average_ TD error. It could be that the majority of TD errors are negative, but occasional extremely large TD errors (outliers) throw off the mean. Hence, although Figure 10 provides one way of inspecting the prevalence of reinforcement, it does not quantify the _frequency_ of reinforcement. To see how often different levels of reinforcement and inhibition occur, Figure 11 shows the relative frequencies of different ranges of TD errors across episodes. 

The top plot in Figure 11 shows that without a reinforcement baseline both positive and negative TD errors are common, with the proportion of reinforcing updates ranging from approximately 0 _._ 2 to 0 _._ 7. This can be observed by inspecting the upper boundary of the ∆ _t ∈_ ( _−_ 1 _,_ 0) region, the height of which indicates the proportion of inhibitory updates. This boundary ranges from approximately 0 _._ 8 to 0 _._ 3 across episodes, implying that the proportion of reinforcing updates—its complement— ranges from 0 _._ 2 to 0 _._ 7. The middle plot shows that _c_ = _−_ 1 corresponds to a moderate reinforcement bias, reducing but not coming close to eliminating inhibitory updates. The bottom plot shows that _c_ = _−_ 5 corresponds to an aggressive reinforcement bias, almost eliminating inhibitory updates (∆ _t <_ 0) and resulting in a majority of strongly reinforcing updates (∆ _t >_ 5). 

The TD error provides insight into the frequency and magnitude of reinforcement, but the exact relationship between the TD error at time _t_ and the reinforcement of instantaneous behavior at time _t_ , as defined in (70), is complex. As the policy becomes increasingly deterministic, the term 



<!-- Start of picture text -->
∂ ln � π BAC( St− 1 , At− 1 ,  Θ t− 1)�<br>∂ Θ t− 1 , (117)<br><!-- End of picture text -->

which multiplies ∆ _t_ in the BAC policy update, tends toward the zero vector. To see why, in Appendix G.2 we show that 



<!-- Start of picture text -->
∂ ln � π BAC( St− 1 , At− 1 , θ )�<br>(118)<br>∂θs,a<br>0 if  St− 1 ̸ =  s<br>=<br>1 − −π BAC π BAC( s, a, θ ( s, a, θ ) ) ifif  S Stt−− 11 ==  s s  and and  A Att−− 11 ̸ ==  a a. (119)<br><!-- End of picture text -->

Consider what this implies when _θ_ changes so that _π_ BAC( _s, a, θ_ ) approaches 1 for some state _s_ and action _a_ . When action _a_ is chosen, _θs,a_ is updated proportional to 1 _− π_ BAC( _s, a, θ_ ), which tends to zero, while the policy parameters corresponding to all other actions _a_<sup>_′_</sup> in state _s_ are updated proportional to _−π_ BAC( _s, a_<sup>_′_</sup> _, θ_ ), which also tends to zero (if the conditional probability of action _a_ goes to 1, then the conditional probabilities of all _a_<sup>_′̸_</sup> = _a_ necessarily go to zero). Hence, the magnitude of common policy parameter updates that result from a fixed-magnitude TD error decreases as the policy becomes increasingly deterministic. Not only does the magnitude of the change to the policy parameters decrease, but the magnitude of changes to the conditional probability of the most likely action also necessarily decreases as the probability of an action approaches 1 (since the probability can only approach 1 asymptotically— it cannot reach or exceed it). These properties highlight the complex relationship between the TD error and reinforcement of instantaneous behavior at time _t_ . 

So, to better understand how reinforcement baselines influence the reinforcement of instantaneous behavior at time _t_ , in Figures 12 and 13 we reproduce Figures 10 and 11 (in reverse order), but with the TD errors ∆ _t_ replaced with the reinforcement of instantaneous behavior at time _t_ , _Lt_ . Notice that _Lt_ = 1, like ∆ _t_ = 0, corresponds to neither inhibition nor reinforcement. These plots quantifying aspects of the distributions 

34 



<!-- Start of picture text -->
c = 0 c = 0<br>1.0 1.0<br>t >5 Lt >1.02<br>t ∈ (2,5] Lt ∈ (1.01,1.02]<br>0.8 t ∈ (1,2] 0.8 Lt ∈ (1.005,1.01]<br>t ∈ (0,1] Lt ∈ (1,1.005]<br>0.6 t 0 0.6 Lt 1<br>t ∈ ( 1,0) Lt ∈ (0.995,1)<br>t ∈ ( 2, 1] Lt ∈ (0.99,0.995]<br>0.4 0.4<br>t ∈ ( 5, 2] Lt ∈ (0.98,0.99]<br>t 5 Lt 0.98<br>0.2 0.2<br>0.0 0.0<br>0 100 200 300 400 500 0 100 200 300 400 500<br>Episode Episode<br>c = 1 c = 1<br>1.0 1.0<br>t >5 Lt >1.02<br>t ∈ (2,5] Lt ∈ (1.01,1.02]<br>0.8 t ∈ (1,2] 0.8 Lt ∈ (1.005,1.01]<br>t ∈ (0,1] Lt ∈ (1,1.005]<br>0.6 t 0 0.6 Lt 1<br>t ∈ ( 1,0) Lt ∈ (0.995,1)<br>t ∈ ( 2, 1] Lt ∈ (0.99,0.995]<br>0.4 0.4<br>t ∈ ( 5, 2] Lt ∈ (0.98,0.99]<br>t 5 Lt 0.98<br>0.2 0.2<br>0.0 0.0<br>0 100 200 300 400 500 0 100 200 300 400 500<br>Episode Episode<br>c = 5 c = 5<br>1.0 1.0<br>t >5 Lt >1.02<br>t ∈ (2,5] Lt ∈ (1.01,1.02]<br>0.8 t ∈ (1,2] 0.8 Lt ∈ (1.005,1.01]<br>t ∈ (0,1] Lt ∈ (1,1.005]<br>0.6 t 0 0.6 Lt 1<br>t ∈ ( 1,0) Lt ∈ (0.995,1)<br>t ∈ ( 2, 1] Lt ∈ (0.99,0.995]<br>0.4 0.4<br>t ∈ ( 5, 2] Lt ∈ (0.98,0.99]<br>t 5 Lt 0.98<br>0.2 0.2<br>0.0 0.0<br>0 100 200 300 400 500 0 100 200 300 400 500<br>Episode Episode<br>Proportion Proportion<br>Proportion Proportion<br>Proportion Proportion<br><!-- End of picture text -->

**Figure 11:** Proportion of TD errors that fall within different ranges when using different reinforcement baselines on the **gridworld** environment. **Top:** No reinforcement baseline, i.e., _c_ = 0, **Middle:** Moderate reinforcement baseline, i.e., _c_ = _−_ 1, **Bottom:** Aggressive reinforcement baseline, i.e., _c_ = _−_ 5. The legends and axes are identical across all three plots. The ∆ _t ≈_ 0 region actually corresponds to ∆ _t ∈_ ( _−_ 10<sup>_−_6</sup> _,_ 10<sup>_−_6</sup> ]. 

**Figure 12:** Proportion of _Lt_ (reinforcement of instantaneous behavior) that fall within different ranges when using different reinforcement baselines on the **gridworld** environment. **Top:** No reinforcement baseline, i.e., _c_ = 0, **Middle:** Moderate reinforcement baseline, i.e., _c_ = _−_ 1, **Bottom:** Aggressive reinforcement baseline, i.e., _c_ = _−_ 5. The legends and axes are identical across all three plots. The _Lt ≈_ 1 region actually corresponds to _Lt ∈_ (1 _−_ 10<sup>_−_6</sup> _,_ 1 + 10<sup>_−_6</sup> ]. 

35 



<!-- Start of picture text -->
Gridworld<br>1.03<br>1.02<br>1.01<br>1.00<br>0 100 200 300 400 500<br>Episode<br>c = 0 c = 1 c = 5<br>Per-Time-Step Reinforcement<br><!-- End of picture text -->

**Figure 13:** Average per-time-step reinforcement of instantaneous behavior (i.e., average _Lt_ ) for each episode, on the gridworld environment, as the reinforcement baseline is varied. Shaded error bars depict standard error. 

of _Lt_ (at different episodes and with different reinforcement baselines) mirror the corresponding plots quantifying the distributions of ∆ _t_ . That is, they show that _c_ = _−_ 1 corresponds to a moderate reinforcement bias, encouraging reinforcement, but not coming close to eliminating inhibitory updates, while _c_ = _−_ 5 provides an aggressive reinforcement bias, nearly eliminating inhibitory updates. Notice that the area under each curve in Figure 13 is related to, but not identical to, the values of the qualia objective functions in (71) and (72) since the figure reports the average per-time-step reinforcement, whereas (71) sums over the length of each episode (e.g., if each likelihood ratio is positive, the value increases with episode length), while (72) divides each likelihood ratio by the corresponding episode length, placing less weight on likelihood ratios that occur during longer episodes. 

Consider Figure 13 more closely. First, notice that for all values of _c_ the average value of _Lt_ trends toward _Lt_ = 1 since, as the policy becomes increasingly deterministic, the magnitudes of most updates decrease, resulting in reduced reinforcement and inhibition overall (when measured in terms of the likelihood ratio _Lt_ ). Second, notice that the black curve, which corresponds to _c_ = 0, is less than 1 for the entire plot, even though the top plot in Figure 12 indicates that reinforcement is more likely for the majority of episodes. Together these properties suggest that although inhibition is less common in this case, the amount that _Lt_ differs from 1 is larger in expectation when _Lt <_ 1. 

These results highlight that different ways of measuring reinforcement can result in different conclusions regarding the quality of an agent’s experience. For example, if one assumes that the quality of an agent’s experience is overall positive if reinforcement is more frequent than inhibition, or if one assumes that the quality of an agent’s experience is overall positive if the average TD error is positive, then they would conclude that the BAC algorithm applied to the gridworld environment without a performance baseline results in the agent having an overall positive experience. However, if one assumes that the quality of an agent’s experience is overall positive if the average reinforcement of instantaneous behavior is at least 1, then they would conclude that the agent’s experience is overall negative.<sup>70</sup> 

However, notice that regardless of which of these strategies one uses 

> 70One avenue of future work would be to consider utility functions that calibrate and rescale the values of signals like ∆ _t_ and _Lt_ in different ways, perhaps capturing ideas like Stevens’s power law [57]. 

to quantify reinforcement in the reinforcement-qualia setting, the conclusion remains that, for the gridworld environment, adding even aggressive reinforcement baselines to the BAC algorithm (with the selected hyperparameters) does not result in a significant change in performance. The lack of a significant change in performance is supported by Figure 9, while the scale of the reinforcement baselines being moderate and aggressive is supported by Figures 10–13. 

## **11.7.3 Chain Results** 

Having established via the gridworld environment that a case exists wherein performance is robust to changes in the reinforcement baseline, we now turn to establishing, via the chain environment, that a case exists wherein performance is sensitive to changes in the reinforcement baseline. To do so, we perform the exact same sequence of experiments that we performed using the gridworld environment, but for the chain environment. 

First, in Figure 14 we plot the learning curves to evaluate the impact of reinforcement baselines on performance. In this case, even the moderate reinforcement baseline of _c_ = _−_ 1 results in a noticeable decrease in performance and increase in the standard deviation of performance. That is, the algorithms is less reliable and performs worse on average. When using an aggressive reinforcement baseline of _c_ = _−_ 5 the degradation in performance and increase in variability is even more pronounced. 



<!-- Start of picture text -->
Chain<br>10.0<br>7.5<br>5.0<br>2.5<br>0.0<br>0 100 200 300 400 500<br>Episode<br>c = 0 c = 1 c = 5<br>Return<br><!-- End of picture text -->

**Figure 14:** Learning curves (performance) on the chain environment as the reinforcement baseline is varied. Shaded error bars depict standard deviation. 

Next, to establish that _c_ = _−_ 1 corresponds to a moderate reinforcement baseline and _c_ = _−_ 5 corresponds to an aggressive reinforcement baseline, in Figures 15 and 16 we plot the relative frequencies of different ranges of ∆ _t_ and _Lt_ across episodes. Similar to the gridworld environment, the top plots show that without a reinforcement baseline ( _c_ = 0) reinforcement (∆ _t >_ 0, _Lt >_ 1) and inhibition (∆ _t <_ 0, _Lt <_ 1) are both common. The middle plots show that _c_ = _−_ 1 corresponds to a moderate reinforcement bias, increasing the prevalence of reinforcing updates and reducing the prevalence of inhibitory updates. The bottom plots show that _c_ = _−_ 5 corresponds to an aggressive reinforcement bias, almost eliminating inhibitory updates nd resulting in a majority of strongly reinforcing updates (∆ _t >_ 5). 

Although they do not provide significant additional insights, for completeness, we provide the chain-environment correlates of Figures 10 and 13 in Figures 17 and 18. Figure 17 shows the average per-time-step TD error for each episode as the reinforcement baseline is varied. Recall that the VFA weights were initialized to zero. For the gridworld this corresponded to an optimistic VFA (over-estimate of state-values), but 

36 



<!-- Start of picture text -->
c = 0 c = 0<br>1.0 1.0<br>t >5 Lt >1.02<br>t ∈ (2,5] Lt ∈ (1.01,1.02]<br>0.8 t ∈ (1,2] 0.8 Lt ∈ (1.005,1.01]<br>t ∈ (0,1] Lt ∈ (1,1.005]<br>0.6 t 0 0.6 Lt 1<br>t ∈ ( 1,0) Lt ∈ (0.995,1)<br>t ∈ ( 2, 1] Lt ∈ (0.99,0.995]<br>0.4 0.4<br>t ∈ ( 5, 2] Lt ∈ (0.98,0.99]<br>t 5 Lt 0.98<br>0.2 0.2<br>0.0 0.0<br>0 100 200 300 400 500 0 100 200 300 400 500<br>Episode Episode<br>c = 1 c = 1<br>1.0 1.0<br>t >5 Lt >1.02<br>t ∈ (2,5] Lt ∈ (1.01,1.02]<br>0.8 t ∈ (1,2] 0.8 Lt ∈ (1.005,1.01]<br>t ∈ (0,1] Lt ∈ (1,1.005]<br>0.6 t 0 0.6 Lt 1<br>t ∈ ( 1,0) Lt ∈ (0.995,1)<br>t ∈ ( 2, 1] Lt ∈ (0.99,0.995]<br>0.4 0.4<br>t ∈ ( 5, 2] Lt ∈ (0.98,0.99]<br>t 5 Lt 0.98<br>0.2 0.2<br>0.0 0.0<br>0 100 200 300 400 500 0 100 200 300 400 500<br>Episode Episode<br>c = 5 c = 5<br>1.0 1.0<br>t >5 Lt >1.02<br>t ∈ (2,5] Lt ∈ (1.01,1.02]<br>0.8 t ∈ (1,2] 0.8 Lt ∈ (1.005,1.01]<br>t ∈ (0,1] Lt ∈ (1,1.005]<br>0.6 t 0 0.6 Lt 1<br>t ∈ ( 1,0) Lt ∈ (0.995,1)<br>t ∈ ( 2, 1] Lt ∈ (0.99,0.995]<br>0.4 0.4<br>t ∈ ( 5, 2] Lt ∈ (0.98,0.99]<br>t 5 Lt 0.98<br>0.2 0.2<br>0.0 0.0<br>0 100 200 300 400 500 0 100 200 300 400 500<br>Episode Episode<br>Proportion Proportion<br>Proportion Proportion<br>Proportion Proportion<br><!-- End of picture text -->

**Figure 15:** Proportion of TD errors that fall within different ranges when using different reinforcement baselines on the **chain** environment. **Top:** No reinforcement baseline, i.e., _c_ = 0, **Middle:** Moderate reinforcement baseline, i.e., _c_ = _−_ 1, **Bottom:** Aggressive reinforcement baseline, i.e., _c_ = _−_ 5. The legends and axes are identical across all three plots. The ∆ _t ≈_ 0 region actually corresponds to ∆ _t ∈_ ( _−_ 10<sup>_−_6</sup> _,_ 10<sup>_−_6</sup> ]. 

**Figure 16:** Proportion of _Lt_ (reinforcement of instantaneous behavior) that fall within different ranges when using different reinforcement baselines on the **chain** environment. **Top:** No reinforcement baseline, i.e., _c_ = 0, **Middle:** Moderate reinforcement baseline, i.e., _c_ = _−_ 1, **Bottom:** Aggressive reinforcement baseline, i.e., _c_ = _−_ 5. The legends and axes are identical across all three plots. The _Lt ≈_ 1 region actually corresponds to _Lt ∈_ (1 _−_ 10<sup>_−_6</sup> _,_ 1 + 10<sup>_−_6</sup> ]. 

37 

for the chain environment this corresponds to a pessimistic VFA (underestimate of state-values) since the rewards in the chain environment are all non-negative and some are positive. Hence, initially the average TD error is positive, even with _c_ = 0. Figure 18 further reinforces the conclusion that _c_ = _−_ 1 produces a moderate reinforcement bias while _c_ = _−_ 5 produces an aggressive reinforcement bias. 



<!-- Start of picture text -->
Chain<br>6<br>4<br>2<br>0<br>2<br>0 100 200 300 400 500<br>Episode<br>c = 0 c = 1 c = 5<br>Figure 17: Average per-time-step TD error on the chain environment as<br>the reinforcement baseline is varied. Shaded error bars depict standard<br>Chain<br>1.3<br>1.2<br>1.1<br>1.0<br>0 100 200 300 400 500<br>Episode<br>c = 0 c = 1 c = 5<br>Per-Time-Step TD Error<br>Per-Time-Step Reinforcement<br><!-- End of picture text -->

**Figure 17:** Average per-time-step TD error on the chain environment as the reinforcement baseline is varied. Shaded error bars depict standard error. 

**Figure 18:** Average per-time-step reinforcement of instantaneous behavior (i.e., average _Lt_ ) for each episode, on the chain environment, as the reinforcement baseline is varied. Shaded error bars depict standard error. 

In summary, for the chain environment, adding even a moderate reinforcement baseline to the BAC algorithm (with the selected hyperparameters) can result in a noticeable degradation of performance. The degradation of performance is supported by Figure 14, while the scale of the reinforcement baselines being moderate and aggressive is supported by Figures 15–18. 

## **12 Conclusion and Future Directions** 

In this report we assumed that AI agents possess phenomenal consciousness (qualia) and developed a formal framework for _qualia optimization_ —jointly optimizing performance and qualia. Here we summarize the report and then suggest directions for future work. 

After providing background on philosophy of mind in Section 2, in Section 3 we introduced mathematical formulations of an agent interacting with an environment, which we called AEPs and AERPs (the latter necessarily including rewards). Then, after providing background on the relationship between RPEs (e.g., TD errors) and dopamine in Section 4, in Section 5 we stated our assumptions formally and defined qualia optimization for AI. Inspired by an example of a rat in a shuttle box, in Section 5 we also introduced the AEI as a mechanism for transforming how an agent interacts with an environment—altering its perceptions and actions. This resulted in the AIEP and AIERP formulations, which extend the AEP and AERP formulations to include an AEI. 

In Section 6 we introduced the _reward-qualia_ setting, wherein the quality of an agent’s qualia can be measured in terms of the amount of reward it receives. We introduced the concept of aligning the performance and qualia objective functions, but showed that the alignment of these objectives does not necessarily improve the agent’s qualia. We then introduced the reward bonus strategy, which inflates the agent rewards to increase the value of the qualia objective in many reward-qualia settings. To prevent these changes from decreasing the value of the performance objective, we showed how the RL algorithm implemented by the agent can be adjusted to undo the impact of the inflation of rewards, ensuring that the interactions with the base environment are unchanged. 

In Section 7 we generalized the idea behind preventing performance changes when using the reward bonus strategy, defining AEI inverters and inverse RL algorithms (algorithms that undo the transformations of the AEI). We then introduced the concept of inversion-exploitable qualia objective functions—qualia objective functions that produce different output (assessments of the quality of the agent’s qualia) when **(a)** a base RL algorithm is used without an AEI (equivalently, with the identity AEI) and when **(b)** an AEI and the corresponding inverse base RL algorithm are applied. We showed that a single physical system can be interpreted as both (a) and (b), and so inversion-exploitable qualia objectives can assign different values to the quality of the agent’s qualia for different AIEP models of the same physical system. 

Recognizing the core problem—that one physical system can be modeled mathematically as two different AEPs, and that this modeling assumption changes the value of some qualia objective functions— we generalized inversion-exploitability by introducing the concept of _representation-exploitable_ qualia objective functions. These are qualia objective functions that can assign different values to the same physical system when it is modeled as different AEPs.<sup>71</sup> We suggested three (not necessarily disjoint) strategies for making progress despite the existence of representation-exploitable qualia objectives: **1)** consider only representation-robust (i.e., not representation-exploitable) qualia objectives, **2)** restrict the set of AEIs and RL algorithms under consideration so that each AEI-algorithm pair corresponds to a unique underlying physical system, and **3)** restrict the set of allowed representation functions (mappings from physical systems to AEPs). 

Before considering other qualia optimization settings, we reconsidered the inclusion of the AEI in Section 8. We presented the dual agent-environment strategy, which trivializes qualia optimization by disconnecting the problems of performance and qualia optimization. This strategy leverages the assumption that the AEI is defined to be part of the environment, and so its qualia experiences are not considered. It suggests that, when faced with the challenge of creating an agent that interacts with an environment and which has desirable qualia, an effective solution is to create a different agent (whose qualia are not considered) that actually interacts with the environment of interest, and to then create a completely separate environment for the agent whose qualia is being 

> 71The qualia objective function only depends on the distributions of random variables in the AEP setting, and AIEPs can be viewed as special cases of AEPs (those where the environment consists of a base environment and AEI). So, by defining representationexploitability for AEPs, we have defined it for all of the settings considered in this report. 

38 

considered to interact with. This motivated our subsequent exclusion of the AEI from the problem formulation. 

After Section 9, which summarizes the topics discussed in Sections 7 and 8, in Section 10 we introduced the _RPE-qualia_ setting, motivated by the previously established relationship between RPEs and dopamine. We showed how ambiguity about the precise meaning of a random variable within an RL algorithm (e.g., TD error) can arise when considering variants of the algorithm, culminating in the definition of two qualiaobjective functions for measuring the cumulative TD error in the RPEqualia setting: the implicit and explicit TDE-qualia objectives. After showing that both of these objectives are representation-exploitable, we reviewed more recent neuroscience research that suggests that dopamine does not necessarily produce desirable qualia in humans, undermining the idea that qualia objective functions should measure RPEs. 

In Section 11 we introduced the _reinforcement-qualia_ setting, wherein the reinforcement of behavior is associated with desirable qualia. We defined the reinforcement of behavior to be when the agent’s policy is updated to make the conditional probability of recent behavior (e.g., recent actions) more likely if similar situations are encountered in the future. This setting refines the RPE-qualia setting in two ways. First, we argued that (if one models the agent as part of the environment, thereby making changes to the agent constitute actions that can be reinforced or inhibited) RPEs may not perfectly correlate with the reinforcement of behavior. This is important because it means that dopamine not perfectly correlating with the quality of qualia in humans does not mean that reinforcement also fails to perfectly correlate with the quality of qualia.<sup>72</sup> Second, we showed that there exist natural qualia objective functions in the MDP reinforcement-qualia setting that are representation-robust (i.e., not representation-exploitable). 

However, we struggled to formally define the reinforcement of behavior (and hence reinforcement-qualia objectives) in the general AEP setting for two reasons. First, evaluating whether a behavior has been made more likely if similar situations are encountered in the future requires reverting the context components of an agent’s memory to simulate a “similar situation,” while leaving the policy components unchanged. This is problematic because it is unclear how the agent’s memory can, in general, be separated into contextual and policy components. Second, it is unclear how the process of an agent learning from its most recent perceptions and selecting the next action can, in general, be decomposed into a learning phase and an acting phase, and without such a decomposition it is unclear how the counterfactual question “what would the agent have done if placed back in the same situation with its updated policy” can be formalized. To circumvent these challenges, we focused on BAC algorithms, which include a clear separation of contextual and policy components of memory, and which also include a clear separation of learning and acting phases. 

We then introduced reinforcement baselines as one strategy for inducing a reinforcement bias. These baselines differ from standard baselines in policy gradient methods only in their purpose (not in their operation)— they are designed to induce a reinforcement bias, not to minimize the variance of policy gradient updates nor to modulate how quickly the agent commits to behaviors. We suggested that for many non-adversarial environments—those where the agent typically does not initially favor suboptimal actions—reinforcement baselines might improve the agent’s qualia in the reinforcement-qualia setting without causing significant degradation of performance. However, for environments in which the agent typically favors suboptimal actions initially, even moderate reinforcement baselines can have a significant detrimental impact on performance. We supported these suggestions with empirical studies on a 

> 72We note, however, that reinforcement may also fail to perfectly correlate with the quality of qualia, in which case it might still serve as a surrogate objective until a qualia objective has been identified that better correlates with human qualia. 

gridworld environment and chain environment, demonstrating the existence of both cases: the gridworld represents a case where performance is robust to reinforcement baselines, whereas the chain environment represents a case where performance is sensitive to reinforcement baselines. 

## **12.1 Future Directions** 

In addition to the clear next steps of evaluating how well the qualia objective functions proposed in this report align with human phenomenology, and of developing new qualia objectives that align more closely, there are many other directions for future work. We highlight a few promising examples below. 

1. In this report we make many (sometimes implicit) assumptions that warrant further scrutiny. For instance, we assumed that random variables representing states, perceptions, memories, and actions are related to the underlying physical system through deterministic and invertible representation functions. However, the consequences of altering these assumptions remain unexplored. For example, we did not consider how the framework would behave under non-invertible representation functions, although we expect that the issues related to representation-exploitability would only become more severe. 

   - We also did not thoroughly explore the implications of Φ corresponding to the actual physical system, instead assuming that Φ corresponds to _properties_ of that system.<sup>73</sup> Representation exploitability seems particularly troubling when Φ corresponds to properties, since it seems intuitive that merely re-encoding these properties should not alter the quality of the agent’s qualia. If, instead, Φ referred directly to the physical system, the issue might appear less troubling, since there would be no arbitrary representational choice—the representation would be fixed by the system itself (i.e., the representation functions might naturally be restricted to identity functions). 

   - However, defining Φ to be the actual physical system raises deeper questions about whether, and in what sense, a qualia objective can be defined directly over a physical system, rather than over variables that describe its properties. Formal reasoning requires working with mathematical abstractions—such as random variables, measurable functions, or sets—which have precisely defined structures. A physical system, in contrast, does not have a formal mathematical structure until it is explicitly represented through such abstractions. Without first mapping the system into a well-defined mathematical representation, it remains unclear how a qualia objective could be formulated or evaluated. This connects to broader topics in philosophy of mind, philosophy of science, and epistemology, including the nature of representation and how mathematical models relate to the physical systems they are intended to describe. 

2. More broadly, we have not examined how the assumptions made here align—or conflict—with prominent theories in the philosophy of mind, such as physicalism, functionalism, or computationalism. Establishing these connections may help clarify which assumptions are defensible and whether this report meaningfully reflects any particular philosophical stance. 

3. On a more technical front, we made several simplifying assumptions and decisions that could be reconsidered. For example, we only considered AEPs with discrete actions. As another example, we only considered AEIs that interact with the agent and the base environment at the same timescale. Alternate formulations might allow the AEI to interact with the environment multiple times between interactions with the agent, or vice versa. As one final example, we focused on episodic settings and did not explore how continuing environments might yield stationary distributions over variables 

> 73Here Φ might correspond to any term like Φ _St_ or Φ _Mt_ , or a collection of such terms. 

39 

such as perceptions or agent memories, and how these might factor into qualia objective functions that more closely resemble the performance objectives used for ergodic average-reward MDPs. 

4. After presenting the dual agent-environment strategy, we removed the AEI from consideration. Future work might revisit this decision, instead exploring other ways for ruling-out the dual agentenvironment strategy while still allowing for an AEI-like mechanism. This might better align qualia optimization with the motivating example in Section 5.1.1. 

   - Reformulations that allow for the inclusion of an AEI could enable strategies that improve agent experiences over the long term. If the quality of the agent’s qualia decreases as the policy converges (e.g., as in Figure 13 with _c_ = 5), then AEIs that introduce nonstationarity into the environment (e.g., cycling the meaning of the agent’s actions in some smooth way) could sustain the ongoing learning and behavioral change necessary for improved long-term qualia. 

5. In this report we focus on the quality of an agent’s qualia, as measured by a single scalar value. However, experiences often involve multiple distinct dimensions. For example, an experience might be simultaneously pleasurable yet stressful, or painful yet meaningful. This suggests that, in some cases, qualia may be more appropriately modeled as a vector-valued quantity that captures these distinct experiential dimensions. In such cases, multiobjective optimization may provide useful tools for reasoning about trade-offs across different dimensions of experience. 

6. This report focused heavily on RL settings, even though the ideas extend to other settings wherein an agent interacts with an environment. As mentioned in Section 3.1.4, each time step could correspond to a supervised learning model making one or more predictions during training or testing, or to the execution of a single (possibly stochastic) unit in an artificial neural network. Future work might further explore such settings, including those in which agents are deterministic. Natural qualia objective functions for these settings may be quite different, so exploring these settings may help uncover qualia objective functions not apparent from the RL viewpoint. 

7. Another direction for future work involves formally analyzing a distinction between two classes of qualia objectives that emerge in this report. When using some qualia objectives—such as those based on agent rewards or RPEs—the quality of an agent’s qualia at time _t_ depends only on the state of the system at that time. In contrast, when using reinforcement-based qualia objectives, what matters is not just the state at time _t_ , but how the agent arrived at that state (e.g., via reinforcement or inhibition). These two types of objectives seem to reflect different assumptions about whether qualia supervene on instantaneous mental states or on temporally extended processes. 

   - This distinction raises several open questions. Can this distinction be made formal and precise, or does it dissolve under formalization— revealing that the two cases are mathematically equivalent under different ways of attributing qualia across time? Do these classes differ in their susceptibility to representation-exploitability? Do they lead to fundamentally different optimization strategies? If the current state of the system (environment and agent) at time _t_ is insufficient to determine the agent’s qualia at time _t_ , then has the system state been incorrectly defined? 

8. In the reinforcement-qualia setting we have not yet identified an algorithm-independent definition of reinforcement. Our likelihoodratio construction works well for algorithms like BAC, where memory naturally separates into policy and contextual components, and where each agent update naturally divides into a learning phase 

followed by a stochastic acting phase. However, this construction breaks down for general AEPs, in which memory cannot be easily partitioned into policy and context components, and in which the learning and acting phases are entangled. A truly general measure of reinforcement would allow us to counterfactually query how much more likely a previously taken action would be after a policy update, given an identical situation, but without additional learning updates. 

   - Developing such a general definition of reinforcement, or proving that no such definition exists, would be a natural next step in formalizing the reinforcement-qualia setting. It would help clarify whether reinforcement-based qualia can be defined independently of algorithm-specific design choices—such as the clean memory decomposition and staged learning-acting structure assumed by BAC— or whether these assumptions are essential. In doing so, it may reveal whether reinforcement-qualia objectives reflect a general computational principle or instead emerge only under particular design assumptions about how agents learn and act. 

9. Related to the previous direction, in Section 11.4 we suggested that, if the agent is viewed as being part of the environment rather than distinct from it, then the agent’s actions would encompass both external interactions (how the agent influences the external environment) and internal processes (how the agent influences itself). However, the reinforcement-qualia objectives explored in this report focused only on reinforcement of external interactions (MDP actions), and did not address the broader notion of reinforcement that includes how an agent influences itself (memory updates). Future work could explore the reinforcement-qualia framework within this broader formulation. 

10. In this report we modeled qualia as belonging specifically to the agent within an agent-environment system. As we saw with the dual agent-environment strategy, only considering the qualia of part of the system (the part we deem to be the agent) can lead to unsatisfying solutions. A more general formulation might instead model qualia as emerging from the entire agent-environment system without singling out a distinct agent component. Such an approach would require defining qualia and performance objectives at the system level. 

11. Although the focus of this work was on taking qualia into consideration when designing ML algorithms, the qualia optimization framework may also offer insights into philosophy of mind. For example, if no representation-robust qualia objective function can be found that aligns with human phenomenology, this could challenge certain versions of computationalism or functionalism that posit qualia as arising solely from structural or computational features. Conversely, the identification of such a function would align with these theories. 

## **12.2 Closing Comments** 

Practitioners might consider incorporating reinforcement-bias mechanisms into their algorithms, particularly in cases where doing so does not significantly degrade performance. Even if the reinforcement-qualia hypothesis ultimately proves imperfect, it may still function as a useful surrogate objective until a qualia objective that more accurately reflects human phenomenology is identified. 

Even if current AI systems do not possess qualia, the possibility that future systems might motivates the development of a formal framework for qualia optimization. Developing such a framework contributes both mathematical structure and conceptual clarity to this emerging area. In addition to informing the design of learning algorithms, the formulations presented here may also serve as tools for advancing debates in the philosophy of mind. We encourage the research community to evaluate, refine, and extend these foundations as part of a broader effort to understand and influence the quality of qualia that future systems may come to possess. 

40 

## **References** 

- [1] A. Agarwal, S. M. Kakade, J. D. Lee, and G. Mahajan. Optimality and approximation with policy gradient methods in Markov decision processes. In _Proceedings of Thirty Third Conference on Learning Theory_ , volume 125 of _Proceedings of Machine Learning Research_ , pages 64–66, 2020. 

- [2] L. W. Barsalou. Perceptual symbol systems. _Behavioral and Brain Sciences_ , 22(4):577–660, 1999. 

- [3] A. G. Barto. Intrinsic motivation and reinforcement learning. _Intrinsically Motivated Learning in Natural and Artificial Systems_ , pages 17–47, 2013. 

- [4] H. M. Bayer and P. W. Glimcher. Midbrain dopamine neurons encode a quantitative reward prediction error signal. _Neuron_ , 47(1): 129–141, 2005. 

- [5] K. C. Berridge. The debate over dopamine’s role in reward: the case for incentive salience. _Psychopharmacology_ , 191(3):391–431, 2007. 

- [6] K. C. Berridge and M. L. Kringelbach. Pleasure systems in the brain. _Neuron_ , 86(3):646–664, 2015. 

- [7] K. C. Berridge and T. E. Robinson. What is the role of dopamine in reward: Hedonic impact, reward learning, or incentive salience? _Brain Research Reviews_ , 28(3):309–369, 1998. 

- [8] S. Bhatnagar, M. Ghavamzadeh, M. Lee, and R. S. Sutton. Incremental natural actor-critic algorithms. In _Advances in Neural Information Processing Systems_ , volume 20, 2007. 

- [9] S. Bhatnagar, R. S. Sutton, M. Ghavamzadeh, and M. Lee. Natural actor-critic algorithms. _Automatica_ , 45(11):2471–2482, 2009. 

- [10] G. Casella and R. L. Berger. _Statistical Inference_ . Cengage Learning, 2nd edition, 2001. 

- [11] D. C. Castro and K. C. Berridge. Opioid hedonic hotspot in nucleus accumbens shell: Mu, delta, and dappa maps for enhancement of sweetness “liking” and “wanting”. _Journal of Neuroscience_ , 34 (12):4239–4250, 2014. 

- [12] D. J. Chalmers. Does a rock implement every finite-state automaton? _Synthese_ , 108:309–333, 1996. 

- [13] W. Chung, V. Thomas, M. C. Machado, and N. L. Roux. Beyond variance reduction: Understanding the true impact of baselines on policy optimization. In _Proceedings of the 38th International Conference on Machine Learning_ , volume 139 of _Proceedings of Machine Learning Research_ , pages 1999–2009, 2021. 

- [14] A. Claridge-Chang, R. D. Roorda, E. Vrontou, L. Sjulson, H. Li, J. Hirsh, and G. Miesenbock.¨ Writing memories with lightaddressable reinforcement circuitry. _Cell_ , 139(2):405–415, 2009. 

- [15] S. Clarke. Mapping the visual icon. _The Philosophical Quarterly_ , 72(3):552–577, 2022. 

- [16] Cleveland Clinic. Dopamine: What it is, function & symptoms, 2022. URL https://my.clevelandclinic.org/ health/articles/22581-dopamine. Accessed: 2025-0227. 

- [17] J. Cottingham, D. Murdoch, and R. Stoothoff. _The Philosophical Writings of Descartes (Volume 3: The Correspondence)_ . Cambridge University Press, 1991. 

- [18] T. M. Cover and J. A. Thomas. _Elements of Information Theory_ . Wiley-Interscience, 2nd edition, 2006. 

- [19] W. Dabney, Z. Kurth-Nelson, N. Uchida, C. K. Starkweather, D. Hassabis, R. Munos, and M. Botvinick. A distributional code for value in dopamine-based reinforcement learning. _Nature_ , 577 (7792):671–675, 2020. 

- [20] K. D’Ardenne, S. M. McClure, L. E. Nystrom, and J. D. Cohen. BOLD responses reflecting dopaminergic signals in the human ventral tegmental area. _Science_ , 319(5867):1264–1267, 2008. 

- [21] R. Descartes. _Principia Philosophiae_ . apud Ludovicum Elzevirium, Amsterdam, 1644. 

- [22] A. Faure, J. M. Richard, and K. C. Berridge. Desire and dread from the nucleus accumbens: Cortical glutamate and subcortical GABA differentially generate motivation and hedonic impact in the rat. _PLOS One_ , 5(6):e11223, 2010. 

- [23] S. Fazelpour and D. Danks. Algorithmic bias: Senses, sources, solutions. _Philosophy Compass_ , 16(8):e12760, 2021. 

- [24] J. A. Fodor. _The Language of Thought_ . Harvard University Press, Cambridge, MA, 1975. 

- [25] J. A. Fodor. _The Mind Doesn’t Work That Way: The Scope and Limits of Computational Psychology_ . MIT Press, Cambridge, MA, 2000. 

- [26] J. A. Fodor and Z. W. Pylyshyn. Connectionism and cognitive architecture: A critical analysis. _Cognition_ , 28(1–2):3–71, 1988. 

- [27] W. J. Freed. _Biology of Motivation, Dopamine, and Brain Circuits That Mediate Pleasure_ , pages 105–119. Springer International Publishing, 2022. 

- [28] P. Godfrey-Smith. Triviality arguments against functionalism. _Philosophical Studies_ , 45:273–295, 2009. 

- [29] E. Greensmith, P. L. Bartlett, and J. Baxter. Variance reduction techniques for gradient estimates in reinforcement learning. _Journal of Machine Learning Research_ , 5:1471–1530, 2004. 

- [30] G. Grube. _Plato Phaedo_ . Hackett Publishing Company, Inc., 2nd edition, 1977. 

- [31] J. Haas. Reinforcement learning: A brief guide for philosophers of mind. _Philosophy Compass_ , 17(9):e12865, 2022. 

- [32] N. Jiang. On value functions and the agent-environment boundary. _arXiv preprint arXiv:1905.13341_ , 2019. 

- [33] L. P. Kaelbling, M. L. Littman, and A. R. Cassandra. Planning and acting in partially observable stochastic domains. _Artificial Intelligence_ , 101(1–2):99–134, 1998. 

- [34] V. Konda and J. Tsitsiklis. Actor-critic algorithms. In _Advances in Neural Information Processing Systems_ , volume 12, 1999. 

- [35] M. L. Kringelbach and K. C. Berridge. Towards a functional neuroanatomy of pleasure and happiness. _Trends in Cognitive Sciences_ , 13(11):479–487, 2009. 

- [36] D. Lacy. Qualia optimization in reinforcement learning: Balancing agent experience and performance. _University of Massachusetts Amherst_ , 2024. Honors Thesis. 

41 

- [37] D. Lacy and P. S. Thomas. Qualia optimization in reinforcement learning: Balancing agent experience and performance. Manuscript in preparation, 2025. 

- [38] W. G. Lycan. Form, function, and feel. _The Journal of Philosophy_ , 78:24–50, 1981. 

- [39] S. V. Mahler, K. S. Smith, and K. C. Berridge. Endocannabinoid hedonic hotspot for sensory pleasure: Anandamide in nucleus accumbens shell enhances ‘liking’ of a sweet reward. _Neuropsychopharmacology_ , 32(11):2267–2278, 2007. 

- [40] C. J. Maley. Computation for cognitive science: Analog versus digital. _Wiley Interdisciplinary Reviews: Cognitive Science_ , 15(4): e1679, 2024. 

- [41] M. Matsumoto and O. Hikosaka. Two types of dopamine neuron distinctly convey positive and negative motivational signals. _Nature_ , 459:837–841, 2009. 

- [42] C. Nota and P. S. Thomas. Is the policy gradient a gradient? In _Proceedings of the 19_<sup>_th_</sup> _International Conference on Autonomous Agents and Multiagent Systems_ , 2020. 

- [43] S. Pecina and K. C. Berridge.˜ Hedonic hot spot in nucleus accumbens shell: Where do mu-opioids cause increased hedonic impact of sweetness? _Journal of Neuroscience_ , 25(50):11777–11786, 2005. 

- [44] G. Piccinini. Computation without representation. _Philosophical Studies_ , 137:205–241, 2008. 

- [45] M. S. Pinsker. _Information and Information Stability of Random Variables and Processes_ . Holden-Day, Inc., 1964. 

- [46] H. Putnam. _Representation and Reality_ . MIT Press, Cambridge, MA, 1988. 

- [47] Y. Qiao and N. Minematsu. A study on invariance of _f_ -divergence and its application to speech recognition. _IEEE Transactions on Signal Processing_ , 58(7):3884–3890, 2010. 

- [48] J. Quilty-Dunn. Perceptual pluralism. _Nousˆ_ , 54(4):807–838, 2020. 

- [49] C. P. Robert, G. Casella, and G. Casella. _Monte Carlo Statistical Methods_ , volume 2. Springer, 1999. 

- [50] H. Roberts, J. Zhang, B. Bariach, J. Cowls, B. Gilburt, P. Juneja, A. Tsamados, M. Ziosi, M. Taddeo, and L. Floridi. Artificial intelligence in support of the circular economy: Ethical considerations and a path forward. _AI & Society_ , pages 1–14, 2022. 

   - [56] E. E. Steinberg, R. Keiflin, J. R. Boivin, I. B. Witten, K. Deisseroth, and P. H. Janak. A causal link between prediction errors, dopamine neurons and learning. _Nature Neuroscience_ , 16(7):966–973, 2013. 

   - [57] S. S. Stevens. Neural events and the psychophysical law. _Science_ , 170(3962):1043–1050, 1970. 

   - [58] M. Strens. A Bayesian framework for reinforcement learning. In _Proceedings of the Seventeenth International Conference on Machine Learning_ , volume 2000, pages 943–950, 2000. 

   - [59] R. Sutton, D. Precup, and S. Singh. Between MDPs and semiMDPs: A framework for temporal abstraction in reinforcement learning. _Artificial Intelligence_ , 112:181–211, 1999. 

   - [60] R. S. Sutton and A. G. Barto. _Reinforcement Learning: An Introduction_ . MIT Press, 1998. 

   - [61] R. S. Sutton and A. G. Barto. _Reinforcement Learning: An Introduction_ . MIT press, 2nd edition, 2018. 

   - [62] R. S. Sutton, D. McAllester, S. Singh, and Y. Mansour. Policy gradient methods for reinforcement learning with function approximation. In _Advances in Neural Information Processing Systems 12_ , pages 1057–1063, 2000. 

   - [63] P. S. Thomas. Bias in natural actor-critic algorithms. In _Proceedings of the 31st International Conference on Machine Learning_ , volume 32 of _Proceedings of Machine Learning Research_ , pages 441–448, 2014. 

   - [64] S. Waddell. Reinforcement signalling in Drosophila; dopamine does it all after all. _Current Opinion in Neurobiology_ , 23(3):324– 329, 2013. 

   - [65] L. Weiskrantz. _Blindsight: A case study and implications_ . Oxford University Press, 1990. 

   - [66] M. White. Unifying task specification in reinforcement learning. In _Proceedings of the 34th International Conference on Machine Learnin_ , volume 70 of _Proceedings of Machine Learning Research_ , pages 3742–3750, 2017. 

   - [67] R. J. Williams. Simple statistical gradient-following algorithms for connectionist reinforcement learning. _Machine Learning_ , 8: 229–256, 1992. 

- [51] J. Schulman, F. Wolski, P. Dhariwal, A. Radford, and O. Klimov. Proximal policy optimization algorithms. _arXiv preprint arXiv:1707.06347_ , 2017. 

- [52] W. Schultz, P. Dayan, and P. Montague. A neural substrate of prediction and reward. _Science_ , 275:1593–1599, 1997. 

- [53] J. R. Searle. _The Rediscovery of the Mind_ . MIT Press, Cambridge, MA, 1992. 

- [54] K. S. Smith, K. C. Berridge, and J. W. Aldridge. Disentangling pleasure from incentive salience and learning signals in brain reward circuitry. _Proceedings of the National Academy of Sciences of the United States of America_ , 108(27):E255–E264, 2011. 

- [55] M. Sprevak. Triviality arguments about computational implementation. In M. Sprevak and M. Colombo, editors, _Routledge Handbook of the Computational Mind_ , pages 175–191. Routledge, 2018. 

42 

**A Notation** 

We adopt the following conventions: 

1. We write N, N _>_ 0, R, and R _>_ 0 to denote the sets of natural numbers (including zero), natural numbers greater than zero, real numbers, and real numbers greater than zero, respectively. 

2. We use uppercase calligraphic letters to represent sets (e.g., _X_ ). 

3. We use uppercase (not calligraphic) letters to represent random variables (e.g., _X_ ). 

4. We use lowercase letters to represent constants, elements of sets, and realizations of random variables (e.g., _c ∈_ R, _x ∈X_ or _X_ = _x_ ). 

5. We also use lowercase letters to represent functions (e.g., _f_ , _g_ , and _h_ ). 

6. We use braces to denote sets (e.g., _{_ red _,_ green _,_ blue _}_ ). 

7. We use parentheses to denote sequences (e.g., (1 _,_ 1 _,_ 2 _,_ 3 _,_ 5)). 

8. We write ( _xi_ )<sup>_n_</sup> _i_ =0<sup>as shorthand for the sequence (</sup><sup>_x_0</sup><sup>_, x_1</sup><sup>_, . . . , xn_).</sup> 

9. We write _f_ : _X →Y_ to denote that _f_ is a function with domain _X_ and range (codomain) _Y_ . 

10. If _f_ : _X ×Y →Z_ , we write _f_ ( _·, y_ ) to denote the function that results from _f_ with the specified fixed _y_ value. That is, _f_ ( _·, y_ ) : _X →Z_ and _f_ ( _·, y_ )( _x_ ) = _f_ ( _x, y_ ). 

11. We write _a_ ≜ _b_ to denote that _a_ is defined to be _b_ . When there are multiple definitions of a symbol, e.g., q, we do not use the ≜ symbol. 

12. We reserve the symbols _i_ , _j_ , and _k_ for indices. 

13. We reserve the symbols _f_ and _g_ (with subscripts) for functions. 

14. We reserve the symbol _d_ (with subscripts) for probability distributions. 

15. If _d_ is a probability distribution, we write _X ∼ d_ to denote that _X_ has distribution _d_ (or in pseudocode, to indicate that _X_ is sampled from the distribution _d_ ). 

16. If _d_ is a probability distribution, we write supp( _d_ ) to denote the support of _d_ . Similarly, if _X_ is a random variable, we write supp( _X_ ) to denote the support of _X_ . 

17. We abbreviate _probability mass function_ , _probability density function_ , and _cumulative distribution function_ to PMF, PDF, and CDF respectively. 

18. We write law( _X_ ) to denote the distribution of a random variable _X_ . 

19. We write _◦_ to denote function composition. That is, if _f_ : _Y →Z_ and _g_ : _X →Y_ , then _f ◦ g_ : _X →Z_ and ( _f ◦ g_ )( _x_ ) = _f_ ( _g_ ( _x_ )). 

In some cases these conventions are violated, but such violations should be made clear. 

Tables 1 and 2 provide lists of symbols and abbreviations, their meanings, and the pages on which they are initially defined. Standard symbols and abbreviations as well as symbols defined and used within a limited scope or in later appendices are not included in either table. 

## **A.1 Notation for Markov Decision Processes (MDPs)** 

In this appendix we define the notation that we use for MDPs. A finite, episodic, and discounted MDP is a tuple ( _S, A, p, r, d_ 0 _, γ_ ), where: 

1. Time is indexed by _t ∈_ N. 

2. _S_ is the finite set of all possible states of the environment and is called the _state set_ . 

3. For all times _t ∈_ N, _St_ is a random variable representing the state of the environment at time _t_ and supp( _St_ ) _⊆S_ . 

4. _A_ is the finite set of all possible actions the agent can select and is called the _action set_ .<sup>74</sup> 

5. For all times _t ∈_ N, _At_ is the action chosen by the agent at time _t_ and supp( _At_ ) _⊆A_ . 

6. _p_ : _S × A × S →_ [0 _,_ 1] is called the _transition function_ and characterizes how states transition according to the definition _p_ ( _s, a, s_<sup>_′_</sup> ) ≜ Pr( _St_ +1 = _s_<sup>_′_</sup> _|St_ = _s, At_ = _a_ ) _,_ (120) 

for all _s ∈S_ , _a ∈A_ , _s_<sup>_′_</sup> _∈S_ , and _t ∈_ N. Notice that _p_ ( _s, a, s_<sup>_′_</sup> ) does not depend on _t_ , and so the conditional distribution of the next state given the current state and action is stationary. 

7. For all times _t ∈_ N _>_ 0, _Rt_ is a real-valued and bounded random variable called the reward at time _t_ . Notice that while states and actions begin with _S_ 0 and _A_ 0, the first reward is _R_ 1. 

8. _r_ : _S × A →_ R is called the _reward function_ and is defined by the equation _r_ ( _s, a_ ) ≜ **E** [ _Rt_ +1 _|St_ = _s, At_ = _a_ ] _,_ (121) 

for all _s ∈S_ , _a ∈A_ , and _t ∈_ N.<sup>75</sup> 

9. _d_ 0 : _S →_ [0 _,_ 1] is called the _initial state distribution_ and characterizes the distribution of the initial state _S_ 0 according to the definition _d_ 0( _s_ ) ≜ Pr( _S_ 0 = _s_ ) _,_ (122) 

for all _s ∈S_ . 

10. _γ ∈_ [0 _,_ 1) is a constant called the _reward discount parameter_ . 

An MDP partially characterizes the sequence of random variables 



<!-- Start of picture text -->
( S 0 , A 0 , R 1 , S 1  . . . , Rt− 1 , St− 1 , At− 1 , Rt, St, At, . . .  ) . (123)<br><!-- End of picture text -->

The notation for the transition function suggests a conditional independence assumption within this sequence. However, one can write and reason about conditional probabilities without implying conditional independence. We therefore make the conditional independence assumption of MDPs explicit: For all _t ∈_ N, _St_ +1 is conditionally independent of all previous random variables given _St_ and _At_ . MDPs include a second conditional independence assumption: For all _t ∈_ N, _Rt_ +1 is conditionally independent of all previous random variables given _St_ and _At_ . 

Unlike the _agent-environment processes_ (AEPs) defined in this report, MDPs are only a mathematical model of an environment, not the agent that interacts with the environment—hence why they only partially specify the sequence in (123). RL agents that interact with MDPs implement stationary _policies π_ : _S×A →_ [0 _,_ 1], which characterize the conditional distribution of _At_ given _St_ via the definition 



<!-- Start of picture text -->
π ( s, a ) ≜ Pr( At =  a|St =  s ) , (124)<br><!-- End of picture text -->

for all _s ∈S_ , _a ∈A_ , and _t ∈_ N.<sup>76</sup> Some RL algorithms maintain a stationary _parameterized policy_ with policy parameters Θ _t ∈_ R<sup>_n_</sup> for some _n ∈_ N _>_ 0. Abusing notation, when considering the use of a parameterized policy, we define 



<!-- Start of picture text -->
π ( s, a, θ ) ≜ Pr( At =  a|St =  s,  Θ t =  θ ) , (125)<br><!-- End of picture text -->

74In more general formulations, the set of admissible actions may vary depending on the current state. We present an MDP formulation where all actions are admissible in all states. 

> 75In some formulations _r_ ( _s, a_ ) = **E** [ _Rt|St_ = _s, At_ = _a_ ], which places the reward at the same time step as the state and action via a different indexing of rewards. In contrast, we adopt a definition of the reward function consistent with the _agent-environment process_ (AEP) formulation we propose, where the reward follows the state and action that caused it. 

> 76Although we define _π_ to be a stationary policy, notice that RL agents often change the stationary policy that they use at each time step. 

43 

**Table 1:** List of Symbols (Part I) 

**Table 2:** List of Symbols (Part II) 

|**Symbol**|**Meaning**|**Page**|**Symbol**|**Meaning**|**Page**|
|---|---|---|---|---|---|
|_t_|Time, in(0_,_1_, . . ._)|2|_λ_|Eligibility trace decay rate|7|
|_St_|State of the environment at time_t_|2|_α_|Critic step size|7|
|_Mt_|Memory of the agent at time_t_|3|_β_|Actor step size|7|
|_Pt_|(Agent) perception at time_t_|3,9|∆_t_|Temporal difference (TD) error at time_t_|7|
|_At_|(Agent) action at time_t_|3,10|AEI|Agent-environment interface|9|
|_ds_|Next-state distribution|3|_Yt_|AEI state at time_t_|9|
|_dm_|Next-memory distribution|3,10|_Y _<sup>_′_</sup><br>_t_|Intermediate AEI state at time_t_|9|
|_fp_|(Agent) perception function|3,10|_Xt_|Base environment state at time_t_|9|
|_fa_|(Agent) action function|3,10|_At_|AEI action at time_t_|9|
|AEP|Agent-environment process|4|_P t_|AEI perception at time_t_|9|
|_Rt_|(Agent) reward at time_t_|4,10|_dx_|Base environment next-state distribution|10|
|_fr_|Reward function|4,10|_f_<br>_p_|AEI perception function|10|
|AERP|Agent-environment reward process|4|_dy_|Next AEI-state distribution|10|
|Φ_Z_|Physical properties of random variable_Z_|4|_dy′_|Next intermediate AEI state distribution|10|
|_ρZ_|Representation function for random variable_Z_|4|_f_<br>_a_|AEI action function|10|
|_π_|State or perception-policy|5|AIEP|Agent-interface-environment process|10|
|_s∞_|Terminal state|5|_f_<br>_r_|Base reward function|10|
|_p∞_|Terminal perception|5|_Rt_|Base reward|10|
|_a∞_|Terminal action|5|AIERP|Agent-interface-environment reward process|10|
|start(_i_)|Start time of_i_<sup>th </sup>episode|5|env|Environment distributions|11|
|end(_i_)|End time of_i_<sup>th </sup>episode|5|alg|RL algorithm distributions|11|
|len(_i_)|Length of the_i_<sup>th </sup>episode|5|aei|AEI distributions|11|
|start(_t_)|Start time of the episode containing time_t_|5|aei**I**|Identity AEI|11|
|end(_t_)|End time of the episode containing time_t_|5|q|Qualia objective function|11|
|dur(_t_)|Duration (time since episode start) at time_t_|6|p|Performance objective function|11|
|_Gi_|Return of_i_<sup>th </sup>episode|6|�<br>_i,t_|Shorthand for the summations in (23)|13|
|_Gt_|Return from time_t_|6|aei_c_|Reward bonus AEI|14|
|_i_max|Maximum number of episodes|6|alg_−c_|Reward bonus inverse RL algorithm|15|
|BAC|Basic actor-critic|6|alg<sup>_−_aei</sup>|Inverse RL algorithm|17|
|Θ_t_|Policy parameters at time_t_|6|_g_<br>_p_|Inverse RL algorithm perception inverter|17|
|VFA|Value function approximation|6|_ga_|Inverse RL algorithm action pretransformer|17|
|_Wt_|VFA weights at time_t_|6|_Lt_|<br>Likelihood ratio at time_t_for MDPs|25|
|_Et_|Eligibility trace vector at time_t_|6|_J_|Discounted objective|30|
|_π_BAC|BAC policy parameterization|6|_∇J_|Policy gradient|30|
|_v_|VFA parameterization|6|Θ_∀t_ =_θ_|Shorthand for the event_∀t ∈_N_,_ Θ_t_ =_θ_|30|
|_θ_0|Initial perception-policy parameter vector|7|_b_|Baseline function|30|
|_w_0|Initial VFA weight vector|7||||



44 

provided a similar thought experiment, writing:<sup>77</sup> 

for all _s ∈S_ , _a ∈A_ , _θ ∈_ R<sup>_n_</sup> , and _t ∈_ R<sup>_n_</sup> . When considering the use of a parametric policy, we refer to _π_ as a _policy parameterization_ . 

We define stationary policies to be Markovian. That is, under the stationary policy _π_ , _At_ is conditionally independent of all previous random variables given _St_ . Similarly, under the stationary parameterized policy _π_ , _At_ is conditionally independent of all previous random variables given _St_ and Θ _t_ . 

Let _G_ ≜<sup>�</sup><sup>_∞_</sup> _t_ =1<sup>_γtRt_,whichwecallthe</sup><sup>_discountedreturn_,andlet</sup> _J_ : R<sup>_n_</sup> _→_ R be a function called the _discounted objective_ , which takes as input policy parameters and outputs the expected discounted return if the agent were to use an implicit policy parameterization _π_ with the specified policy parameters: 



<!-- Start of picture text -->
J ( θ ) ≜ E  [ G|∀t ∈ N , Θ t =  θ ]  . (126)<br><!-- End of picture text -->

A necessary but not sufficient property of an _optimal policy_ [61] is that it maximizes the expected discounted return. Lastly, to simplify later expressions, let 



<!-- Start of picture text -->
∞<br>Gt ≜ � γ k Rt + k +1 , (127)<br>k =0<br><!-- End of picture text -->

which we call the _discounted return from time t_ . 

## **B Philosophy of Mind Background: Triviality Arguments** 

A long-standing concern in the philosophy of mind is how to determine when a physical system truly implements an abstract computation. One influential proposal [46] suggests a “mapping” theory of implementation—that a physical system implements a computation if there is an isomorphism between the states and transitions of the physical system and those of a formal computational model (for example, a finite-state automaton). We adopt a similar formalization when reasoning about how an abstract mathematical model of an agent interacting with an environment can correspond to aspects of the real physical world. 

However, Putnam [46, Appendix, pp. 121] famously argued that “[every] ordinary open system is a realization of every abstract finite automaton.” This insight has spurred a number of similar arguments, called _triviality arguments_ , which claim that, in the absence of further constraints, virtually any physical system can be interpreted as carrying out any computation. Such arguments are called triviality arguments because they suggest that sophisticated computations (e.g., the computations performed by a human brain) can be trivially implemented by a simple device like a mechanical watch. In Section 7 we encounter a similar problem, wherein a wide range of seemingly different mathematical models of an agent interacting with an environment—models that suggest different experiences of the agent—can all correspond to the same physical world. We therefore review triviality arguments from philosophy of mind, recognizing that we are far from the first to encounter and reason about such issues. Specifically, Sprevak [55] provided an overview of four triviality arguments, which we review here. 

**Hinckfuss’s Pail Argument.** According to Lycan [38], Ian Hinckfuss suggested an (unpublished) thought experiment that considers a pail of water resting in the sunlight. Given the immense complexity at the microscopic level (e.g., currents, bacteria breeding, and molecular interactions), there could exist a mapping from the water’s states and transitions to the states and transitions of a system executing a human-like program—even if only briefly. This thought experiment highlights how a mapping-based definition of computation could imply that ordinary objects might, by sheer physical complexity, be said to implement highly nontrivial computations. 

_1. For any object there is some description of that object such that under that description the object is a digital computer._ 

_2. For any program and for any sufficiently complex object, there is some description of the object under which it is implementing the program. [... If the wall behind me] is a big enough wall it is implementing any program, including any program implemented in the brain._ 

Searle’s argument further underscores the implications of a mappingbased definition of computation. 

**Putnam’s Rock Argument.** Putnam [46] formalized these arguments by showing that for any open physical system one can partition its phase space—the complete set of its physical parameters—into regions in such a way that the system’s evolution (subject to the principles of noncyclical behavior and continuity) can be mapped onto the state transitions of an inputless finite-state automaton. Putnam [46] argued that this implies that nearly every open system (for instance, a rock) can therefore be shown to implement every possible inputless finite-state computation. 

**Chalmers’ Clock-and-Dial Argument.** One counter-argument to Putnam’s argument suggests that a mapping or isomorphism between the states and transitions of the physical system and those of a formal computational model is not sufficient. Rather, the physical system must also be robust to small physical changes, and the mapping must apply to all states that _could_ occur in the computational model—not just those that occur given specific inputs. Chalmers [12] extended Putnam’s argument to handle these objections by introducing the concepts of a “clock” and a “dial.” He argued that if a physical system possesses a component that reliably progresses through a series of states (a clock) and another that can stably hold one of many possible states (a dial), then one can construct a mapping from the system’s behavior to the states of any inputless finite-state automaton. Furthermore, Chalmers’ formulation was designed to overcome the aforementioned objections to Putnam’s example. 

There are a wide range of responses to these triviality arguments [25, 44], including suggestions of imposing further physical or causal restrictions to rule out arbitrary mappings [12, 28]. For additional details, we refer the reader to the work of Sprevak [55, Section 7]. 

## **C Implications of Markov Assumptions** 

In this appendix we elaborate on the implications of the Markov assumptions made in Section 3.1.1. Recall the Markov assumptions: 

- _Markovian states. St_ is conditionally independent of all previous random variables given _St−_ 1 and _At−_ 1. 

- _Markovian memories. Mt_ is conditionally independent of all previous random variables given _Mt−_ 1 and _Pt_ . 

We made the following claims: 

_These two assumptions characterize how states, perceptions, memories, and actions should be defined for a given agentenvironment system. Although they are stated as assumptions, they do not restrict the set of agent-environment systems under consideration._ 

> 77We once again reiterate that the four arguments we review are based on the overview by Sprevak [55]. The quote we provide is a subset of a quote selected by Sprevak, and so one might view this as a quote of Sprevak quoting Searle. 

**Searle’s Wall Argument.** Searle [53, Chapter 9, Section V] 

45 

We provide supporting evidence for these claims in this appendix, focusing on the Markovian-states assumption first, and then the Markovianmemories assumption. 

Notice that in the most general setting _St_ +1 could be influenced by all of the past random variables describing the agent and environment. If **(a)** _St_ is a complete characterization of everything about the environment up to and including time _t_ that influences the environment at times _t_<sup>_′_</sup> _> t_ and **(b)** _Mt_ is a complete characterization of everything about the agent up to and including time _t_ that influences the environment at times _t_<sup>_′_</sup> _> t_ , then _St_ +1 should be conditionally independent of all previous random variables given _St_ and _Mt_ . Furthermore, if **(c)** _At_ is a complete characterization of everything about _Mt_ that influences the environment at time _t_ + 1, then we can condition on _At_ instead of _Mt_ , meaning that _St_ +1 should be conditionally independent of all previous random variables given _St_ and _At_ , as stated in the Markovian-states assumption. Note that **(a)** , **(b)** , and **(c)** are included within the definitions of _St_ , _Mt_ , and _At_ . So, the Markovian-states assumption formalizes intuition for how states, memories, and actions are defined for a given agent-environment system. 

To see that the Markovian-state assumption does not restrict the set of systems under consideration, notice that the history of all past random variables could be encoded within _St_ and _At_ (taking some care to ensure that the history of memories is encoded in _St_ and _At_ ), thereby ensuring that the Markovian-state assumption necessarily holds. This complete encoding of the history within _St_ and _At_ would be cumbersome. The Markovian-states assumption allows for more restricted definitions of states and actions by characterizing exactly what information must be encoded within _St_ and _At_ . 

Similarly, notice that in the most general setting _Mt_ +1 could also be influenced by all of the past random variables describing the agent and environment. If **(d)** _St_ is a complete characterization of everything about the environment up to and including time _t_ that influences the agent at times _t_<sup>_′′_</sup> _≥ t_ and **(e)** _Mt_ is a complete characterization of everything about the agent up to and including time _t_ that influences the agent at times _t_<sup>_′_</sup> _> t_ , then _Mt_ +1 should be conditionally independent of all previous random variables given _St_ +1 and _Mt_ . Furthermore, if **(f)** _Pt_ +1 is a complete characterization of everything about _St_ +1 that influences the agent at time _t_ + 1, then we can condition on _Pt_ +1 instead of _St_ +1, meaning that _Mt_ +1 should be conditionally independent of all previous random variables given _Pt_ +1 and _Mt_ , as stated in the Markovian-memories assumption. Note that **(d)** , **(e)** , and **(f)** are included within the definitions of _St_ , _Mt_ , and _Pt_ +1. So, like the Markovian-states assumption, the Markovian-memories assumption formalizes intuition for how states, memories, and perceptions are defined for a given agentenvironment system. 

To see that the Markovian-memories assumption does not restrict the set of systems under consideration, notice that the history of all past random variables could be encoded within _Mt_ and _Pt_ +1 (taking some care to ensure that even the history of states is encoded in _Mt_ and _Pt_ +1), thereby ensuring that the Markovian-memories assumption necessarily holds. This complete encoding of the history within _Mt_ and _Pt_ +1 would be cumbersome. The Markovian-memories assumption allows for more restricted definitions of memories and perceptions by characterizing exactly what information must be encoded within the definitions of _Mt_ and _Pt_ +1.<sup>78</sup> 

> 78Notice that the Markovian-memories assumption ensures that perceptions are defined in a way that encodes the necessary information, but does not limit the perceptions to only include information that influences the agent. For example, defining _Pt_ = _St_ is trivially sufficient as a definition of perceptions. While this formulation is sufficient for this initial study, future work might consider restricting the perceptions to only encode information that influences the agent, and might include similar restrictions for actions. 

**D Proof of Qualia Improvement for Reward Bonuses** 

In this appendix we prove a result stated in Section 6.3.2—that 



<!-- Start of picture text -->
q(alg −c,  aei c ) = q(alg0 ,  aei I ) +  c i max . (128)<br>1  − γ q<br><!-- End of picture text -->

Recall the (unproven) observation that using aei _c_ with alg _−c_ only changes the random variable _Rt_ —the distributions of all other random variables, _Xt, P t, Yt, Pt, Mt, At, Yt_<sup>_′,_</sup> _At,_ and _Rt_ , remain unchanged. We do not prove this property formally because it should be clear from intuition alone (the only change that aei _c_ makes is the addition of a constant to the rewards _Rt_ , and prior to using these rewards the RL algorithm alg _−c_ subtracts these same constants, with no other changes to the entire system comprised of the base-environment, AEI, and agent). This property allows us to expand the expression for q(alg _−c,_ aei _c_ ) as follows (color is used to highlight changes and the relationships between terms in different expressions): 



<!-- Start of picture text -->
 i max − 1 end( i ) <br>q(alg −c,  aei c ) =  E � � γ q dur( t ) Rt (129)<br> i =0 t =start( i )+1 <br>=(a) E  i max� − 1 end(� i ) − 1 γ q dur( t ) Rt  � γ q dur(end( i )) R end( i )<br> i =0 t =start( i )+1  +  E � i max i =0 − 1 �<br>(130)<br>(b)= E  i max� − 1 end(� i ) − 1 γ q dur( t ) � Rt  +  c � (131)<br> i =0 t =start( i )+1 <br>c<br>+  E � γ q dur(end( i )) R end( i ) + (132)<br>� i max i =0 − 1 � 1  − γ q � �<br>=  E  i max� − 1 end(� i ) − 1 γ q dur( t ) Rt  +  c i max� − 1 end(� i ) − 1 γ q dur( t )<br> i =0 t =start( i )+1  i =0 t =start( i )+1<br>� �� � � �� �<br>Term A Term B<br>(133)<br>i max − 1<br>c<br>+  E � γ q dur(end( i )) R end( i ) + � γ q dur(end( i )) , (134)<br>� i max i =0 − 1 � 1  − γ q i =0<br>� �� � � �� �<br>Term C Term D<br><!-- End of picture text -->

where **(a)** follows from the linearity of expectations, which allows for the final terms in the summation over _t_ to be separated from the other terms and **(b)** follows from the definition of _Rt_ in (33). Notice that Term A and Term C sum to 



<!-- Start of picture text -->
E  i max� − 1 end(� i ) γ q dur( t ) Rt  (135)<br> i =0 t =start( i )+1  = q(alg0 ,  aei I ) ,<br><!-- End of picture text -->

since _Rt_ = _Rt_ under the identity AEI, aei **I** . We will proceed by simplifying Term B and then Term D, before returning to (134) to obtain a simplified expression for q(alg _−c,_ aei _c_ ). Recall that dur( _t_ ) = _t −_ (start( _i_ ) + 1), and so 



<!-- Start of picture text -->
end( i ) − 1 end( i ) − 1<br>=<br>� γ q dur( t ) � γ q t− (start( i )+1) (136)<br>t =start( i )+1 t =start( i )+1<br>end( i ) − start( i ) − 2<br>=(a)<br>� γ q k (137)<br>k =0<br>(b)= 1  − γ q end( i ) − (start( i )+1)<br>1  − γ q , (138)<br><!-- End of picture text -->

46 

where **(a)** follows from a change of variable—that is, applying the rule that for all natural numbers _a_ and _b_ where _b > a_ and all functions _f_ : N _→_ R,<sup>�</sup><sup>_b_</sup> _j_ = _a_<sup>_f_(</sup><sup>_j_)=�</sup><sup>_b_</sup> _k_<sup>_−_</sup> =0<sup>_af_(</sup><sup>_k_+</sup><sup>_a_)—and</sup><sup>**(b)**follows because</sup> the summation is a finite geometric series. Also, notice that by expanding dur(end( _i_ )) we have that 



<!-- Start of picture text -->
i max − 1 i max − 1<br>� γ q dur(end( i )) = � γ q end( i ) − (start( i )+1) . (139)<br>i =0 i =0<br><!-- End of picture text -->

So, the sum of Term B and Term D can be expressed as 



<!-- Start of picture text -->
i max − 1 end( i ) − 1 i max − 1<br>c<br>c � � γ q dur( t ) + � γ q dur(end( i )) (140)<br>i =0 t =start( i )+1 1  − γ q i =0<br>i max − 1 i max − 1<br>1  − γ q end( i ) − (start( i )+1) c<br>= c � + � γ q end( i ) − (start( i )+1)<br>i =0 1  − γ q 1  − γ q i =0<br>(141)<br>i max − 1<br>c<br>= � 1  − γ q end( i ) − (start( i )+1) + � γ q end( i ) − (start( i )+1)<br>1  − γ q � i max i =0 − 1 i =0 �<br>(142)<br>i max − 1<br>c<br>=<br>� 1  − γ q end( i ) − (start( i )+1) +  γ q end( i ) − (start( i )+1) (143)<br>1  − γ q i =0<br>i max − 1<br>c<br>= � 1 (144)<br>1  − γ q i =0<br>= c i max . (145)<br>1  − γ q<br><!-- End of picture text -->

Returning to (134), we have that the sum of Term A and Term C is q(alg0 _,_ aei **I** ) and that the sum of Term B and Term D is _c i_ max(1 _− γ_ q)<sup>_−_1</sup> , and so we can conclude that 



<!-- Start of picture text -->
q(alg −c,  aei c ) = q(alg0 ,  aei I ) +  c i max . (146)<br>1  − γ q<br><!-- End of picture text -->

## **E Information Theory Background** 

In this appendix we review notation, definitions, and properties from information theory. We emphasize that the results presented in this appendix are well-known and not contributions of this report, although in some cases proofs are provided for completeness. Although elsewhere _X_ is a specific random variable in our formulations (the base environment state), here we use _X_ to denote an arbitrary random variable. 

We begin by defining the entropy of discrete random variables. 

**Definition 1 (Shannon Entropy – Discrete)** _The entropy of a discrete random variable X with support X and PMF p is_ 



<!-- Start of picture text -->
H ( X ) ≜ − � p ( x ) log2 � p ( x )� . (147)<br>x∈X<br><!-- End of picture text -->

Shannon extended entropy to continuous random variables, defining differential entropy: 

**Definition 2 (Differential Entropy – Continuous)** _The differential entropy of a continuous random variable X with support X and PDF f is_ 



<!-- Start of picture text -->
H ( X ) ≜ − f ( x ) log2 � f ( x )� dx. (148)<br>� X<br><!-- End of picture text -->

Next we define _relative entropy_ , which is also called the _KullbackLeibler divergence_ (KL-divergence) for pairs of discrete or continuous distributions. 

**Definition 3 (Relative Entropy – Discrete)** _Let X and Y be two discrete random variables with PMFs p and q and let X_ = supp( _X_ ) _. If X ⊆_ supp( _Y_ ) _, then the relative entropy between p and q is_ 



<!-- Start of picture text -->
DKL ( p∥q ) ≜ � p ( x ) ln . (149)<br>x∈X � pq (( xx )) �<br><!-- End of picture text -->

**Definition 4 (Relative Entropy – Continuous)** _Let X and Y be two continuous random variables with PDFs p and q and let X_ = supp( _X_ ) _. If X ⊆_ supp( _Y_ ) _, then the relative entropy between p and q is_ 



<!-- Start of picture text -->
DKL ( p∥q ) ≜ p ( x ) ln dx. (150)<br>� X � pq (( xx )) �<br><!-- End of picture text -->

The definitions of relative entropy for discrete and continuous random variables can be retrieved from the more general measure-theoretic definition: 

**Definition 5 (Relative Entropy – General)** _Let p and q be probability measures defined on a measurable space_ (Ω _, F_ ) _. If p is absolutely continuous with respect to q, then the relative entropy between p and q is_ 



<!-- Start of picture text -->
DKL ( p∥q ) ≜ ln dp, (151)<br>�Ω � ddqp �<br><!-- End of picture text -->

_where_<sup>_d_</sup> _dq_<sup>_<u>p</u>is the Radon-Nikodym derivative of p with respect to q._</sup> 

Next we define the mutual information of two discrete or continuous random variables. 

**Definition 6 (Mutual Information – Discrete)** _Let X and Y be discrete random variables with PMFs (marginal distributions) pX and pY , support X and Y, and joint PMF p_ ( _X,Y_ ) _. The mutual information of X and Y is_ 



<!-- Start of picture text -->
I ( X ;  Y  ) ≜ � � p ( X,Y  )( x, y ) ln . (152)<br>x∈X y∈Y � ppX ( X,Y ( x )) p ( Yx, y  ( y )) �<br><!-- End of picture text -->

**Definition 7 (Mutual Information – Continuous)** _Let X and Y be continuous random variables with PDFs (marginal distributions) pX and pY , support X and Y, and joint PDF p_ ( _X,Y_ ) _. The mutual information of X and Y is_ 



<!-- Start of picture text -->
I ( X ;  Y  ) ≜ p ( X,Y  )( x, y ) ln dy dx. (153)<br>� X � Y � ppX ( X,Y ( x )) p ( Yx, y  ( y )) �<br><!-- End of picture text -->

Similar to relatively entropy, the definitions of mutual information for pairs of discrete or continuous random variables can be retrieved from the more general measure-theoretic definition: 

**Definition 8 (Mutual Information – General)** _Let X and Y be random variables defined on a probability space_ (Ω _, F, p_ ) _. Let p_ ( _X,Y_ ) _be the joint probability measure of X and Y , let pX and pY be the marginal probability measures of X and Y , and let pX ⊗ pY denote the product measure of pX and pY . The mutual information between X and Y is then_ 



<!-- Start of picture text -->
I ( X ;  Y  ) ≜ DKL � p ( X,Y  ) ∥pX ⊗ pY � , (154)<br>if p ( X,Y  ) is absolutely continuous with respect to pX ⊗ pY , and<br>I ( X ;  Y  ) =  ∞ otherwise.<br><!-- End of picture text -->

Next we present properties of entropy and mutual information, starting with the symmetry of mutual information. 

**Property 1 (Symmetry of Mutual Information)** _For all random variables X and Y , I_ ( _X_ ; _Y_ ) = _I_ ( _Y_ ; _X_ ) _._ 

47 

_Proof._ See the work of Pinsker [45, page 11]. Note that Pinsker calls _I_ ( _X_ ; _Y_ ) the _information of one random variable with respect to the other_ [45, page 9]. □ 

Next we review a fundamental result of information theory called the _data processing inequality_ (DPI). 

**Property 2 (Data Processing Inequality)** _Let X and Y be random variables defined on a probability space_ (Ω _, F, p_ ) _. If f is a measurable function such that Z_ = _f_ ( _Y_ ) _is a random variable, then, I_ ( _X_ ; _Y_ ) _≥ I_ ( _X_ ; _Z_ ) _._ 

_Proof._ See the work of Pinsker [45, page 11]. □ 

It is well known that applying a deterministic function to a discrete random variable cannot increase its entropy. That is: 

**Property 3** _If X is a discrete random variable and f is a (deterministic) function, then H_ ( _f_ ( _X_ )) _≤ H_ ( _X_ ) _._ 

_Proof._ Before providing a proof we reiterate that this is a well known result and not a contribution of this work. We provide a proof of this property because some standard reference texts (including those that we are relying on) do not explicitly state this property [18]. 

It follows from the DPI that: 



<!-- Start of picture text -->
I ( X ;  f ( X ))  ≤ I ( X ;  X ) . (155)<br><!-- End of picture text -->

Since _I_ ( _X_ ; _X_ ) = _H_ ( _X_ ) [18, Equation 2.47] we therefore have that 



<!-- Start of picture text -->
I ( X ;  f ( X ))  ≤ H ( X ) . (156)<br><!-- End of picture text -->

Next, recall that the conditional entropy _H_ ( _f_ ( _X_ ) _|X_ ) is defined as [18, Equation 2.10]: 



<!-- Start of picture text -->
H ( f ( X ) |X ) ≜ � Pr( X =  x ) H ( f ( X ) |X =  x ) . (157)<br>x∈ supp( X )<br><!-- End of picture text -->

Since _f_ ( _X_ ) is deterministic given that _X_ = _x_ , and since the entropy of a deterministic random variable is zero, we have that _H_ ( _f_ ( _X_ ) _|X_ = _x_ ) = 0. So, the entire right hand side of (157) is zero: _H_ ( _f_ ( _X_ ) _|X_ ) = 0. 

= Combining this result with the property that _I_ ( _X_ ; _f_ ( _X_ )) _H_ ( _f_ ( _X_ )) _− H_ ( _f_ ( _X_ ) _|X_ ) [18, Equation 2.44], we have that _I_ ( _X_ ; _f_ ( _X_ )) = _H_ ( _f_ ( _X_ )). Substituting this result into (156) we have that 



<!-- Start of picture text -->
H ( f ( X ))  ≤ H ( X ) , (158)<br><!-- End of picture text -->

establishing the property. □ 

This result does _not_ extend to continuous random variables, since applying a deterministic function to a continuous random variable can increase the differential entropy. 

**Property 4** _If X is a continuous random variable and f is a (deterministic) function, then it can occur that H_ ( _f_ ( _X_ )) _> H_ ( _X_ ) _._ 

_Proof._ Let _X_ be uniform on [0 _,_ 1] and let _f_ ( _x_ ) = 2 _x_ . Then 



<!-- Start of picture text -->
H ( X ) =  − 1 log2(1) dx (159)<br>�01 � �� �<br>=0<br>=0 . (160)<br><!-- End of picture text -->

and 



<!-- Start of picture text -->
H ( f ( X )) =  − 0 . 5 log2(0 . 5) dx (161)<br>�02 � �� �<br>− 1<br><!-- End of picture text -->



<!-- Start of picture text -->
=1 . (162)<br><!-- End of picture text -->

Hence, this is a case where _H_ ( _f_ ( _X_ )) _> H_ ( _X_ ). □ 

Notice that we write _H_ ( _X_ ) and _I_ ( _X_ ; _Y_ ) even though entropy and mutual information are properties of the distributions of random variables like _X_ and _Y_ —they are not functions of specific values of _X_ and _Y_ . Similarly, here we consider the space of such functions—functions whose domain is the distribution of a random variable (or the distributions of multiple random variables). We call these functions _functions of distributions_ . When writing symbols that represent functions of distributions other than entropy and mutual information, we place a breve above the symbol to indicate that it is a function of the distributions of its arguments (the distributions of random variables) rather than a function of the arguments themselves, e.g., _f_<sup>˘</sup> ( _X_ ). We adopt this notation rather than explicitly using a distribution as the argument of _f_<sup>˘</sup> because later we will substitute entropy and mutual information for functions of distributions like _f_<sup>˘</sup> . Furthermore, if _f_<sup>˘</sup> is a function of distributions and _g_ is a function, we write _f_<sup>˘</sup> ( _g_ ( _X_ )) to denote _f_<sup>˘</sup> applied to the distribution of _g_ ( _X_ ). 

We say that a function of a distribution is _invariant to invertible transformations_ if applying an invertible transformation to its inputs does not change its value. We formalize this notion in the following definition. 

**Definition 9 (Invariant to Invertible Transformations – Univariate)** _A function of a distribution f_<sup>˘</sup> _is invariant to invertible transformations if and only if, for all invertible functions g,_ 



<!-- Start of picture text -->
f ˘( X ) = f ˘( g ( X )) . (163)<br><!-- End of picture text -->

It is well known that Shannon entropy is invariant to invertible transformations. 

**Property 5 (Shannon Entropy Invariant)** _If X is a discrete random variable and g_ : _X →Y is an invertible function, then H_ ( _g_ ( _X_ )) = _H_ ( _X_ ) _._ 

_Proof._ It follows from Property 3 that _H_ ( _g_ ( _X_ )) _≤ H_ ( _X_ ). Since _g_ is invertible, we also have that 



<!-- Start of picture text -->
H ( X ) = H � g − 1 ( g ( X )� (164)<br>(a)<br>≤H ( g ( X )) , (165)<br><!-- End of picture text -->

where **(a)** again follows from Property 3. Together these inequalities imply that _H_ ( _g_ ( _X_ )) = _H_ ( _X_ ), and so Shannon entropy is invariant under invertible transformations. □ 

However, it is also well known that differential entropy is _not_ invariant to invertible transformations. 

**Property 6 (Differential Entropy Not Invariant)** _If X is a continuous random variable and g_ : _X →Y is an invertible function, then it can occur that H_ ( _g_ ( _X_ )) _̸_ = _H_ ( _x_ ) _._ 

_Proof._ This follows from the proof of Property 4, since it relies on a function _f_ that is invertible. □ 

□ 

In fact, it is not merely differential entropy that is not invariant to invertible transformations when considering continuous random variables— there do not exist any functions of distributions of _univariate_ continuous random variables that are invariant to invertible transformations. 

**Property 7 (Nonexistence of Continuous Invariant)** _If f_<sup>˘</sup> _is invariant to invertible transformations, then f_<sup>˘</sup> _must be constant for all continuous random variables._ 

_Proof._ We provide a proof by contradiction. Suppose for contradiction that there exists a function of distributions _f_<sup>˘</sup> that is invariant to invertible transformations and which is not constant for all univariate continuous 

48 

random variables. This implies that there exist two univariate continuous random variables _X_ and _Y_ such that 



<!-- Start of picture text -->
f ˘( X ) ̸  = f ˘( Y  ) . (166)<br><!-- End of picture text -->

Let _FX_ and _FY_ be the _cumulative distribution functions_ (CDFs) of _X_ and _Y_ respectively. Since _X_ and _Y_ are continuous distributions, _FX_ and _FY_ are strictly increasing and hence invertible. Furthermore, the probability integral transform [10, Theorem 2.1.10] implies that _FX_ ( _X_ ) and _FY_ ( _Y_ ) are both uniform on [0 _,_ 1]. Hence: 



<!-- Start of picture text -->
f ˘( X ) = ˘(a) f ( FX ( X )) (167)<br><!-- End of picture text -->



<!-- Start of picture text -->
(b)= ˘ f ( FY  ( Y  )) (168)<br><!-- End of picture text -->



<!-- Start of picture text -->
= ˘(c) f ( Y  ) , (169)<br><!-- End of picture text -->

where **(a)** and **(c)** follow from _f_<sup>˘</sup> being invariant to invertible transformations (including _FX_ and _FY_ ) and **(b)** follows from _FX_ ( _X_ ) and _FY_ ( _Y_ ) having the same distribution—they are both uniform on [0 _,_ 1]. Notice that (166) and (169) cannot both be true, establishing a contradiction.□ 

To summarize so far, there exist functions of distributions that are invariant to invertible transformations if we restrict our consideration to discrete random variables. One example of such a function of distributions is Shannon entropy. However, when we consider continuous univariate random variables, there do not exist any _nontrivial_ functions of distributions that are invariant to invertible transformations, where _nontrivial_ means non-constant for continuous distributions. This implies, for example, that differential entropy is not invariant to invertible transformations. 

Next we explain and provide support for the following more positive result: If we expand our consideration to functions of the distributions of _multiple_ random variables and we restrict the transformations to independent invertible transformations of each random variable, then there exist nontrivial functions of distributions that are invariant to invertible transformations. First, we generalize the definition of invariance to invertible transformations to functions of multiple random variables. 

**Definition 10 (Invariant to Invertible Transformations – Multivar.)** _For any n >_ 2 _, a function of n distributions f_<sup>˘</sup> _is invariant to invertible transformations if and only if, for all sequences of n random variables X_ 1 _, . . . , Xn and all sequences of measurable and invertible functions g_ 1 _, . . . , gn,_ 



<!-- Start of picture text -->
f ˘( X 1 , X 2 , . . . , Xn ) = f ˘( g 1( X 1) , g 2( X 2) , . . . , gn ( Xn )) . (170)<br><!-- End of picture text -->

Notice that one can define a random variable _Y_ = ( _X_ 1 _, X_ 2), and so a function of a single distribution (that of _Y_ ) can also be a function of multiple distributions (in this case, the distributions of _X_ 1 and _X_ 2). However, the univariate definition of invariance to invertible transformations would require invariance to transformations _g_ ( _Y_ ) that can transform _X_ 1 and _X_ 2 in a dependent way, whereas the multivariate definition of invertible transformations only considers independent transformations of _X_ 1 and _X_ 2, e.g., the value of _g_ 2( _X_ 2) does not depend on _X_ 1. 

In the following property we show that mutual information is invariant to invertible transformations, regardless of whether one considers discrete, continuous, or hybrid distributions. 

**Property 8 (Mutual Information is Invariant)** _Let X and Y be random variables and let g and h be measurable and invertible functions. Then I_ ( _X_ ; _Y_ ) = _I_ ( _g_ ( _X_ ); _h_ ( _Y_ )) _._ 

_Proof._ Although this is a well-known result, we were unable to find a suitable reference that covers the full measure theoretic setting without 

additional assumptions. We therefore provide a proof based on the data processing inequality, Property 2. Note that the assumption that _g_ and _h_ are measurable is necessary to ensure that _g_ ( _X_ ) and _g_ ( _Y_ ) remain well-defined random variables on the underlying probability space. 

We establish that _I_ ( _X_ ; _Y_ ) = _I_ ( _g_ ( _X_ ); _h_ ( _Y_ )) by showing that 



<!-- Start of picture text -->
I ( X ;  Y  ) =  I ( X ;  h ( Y  )) (171)<br><!-- End of picture text -->

and then that 



<!-- Start of picture text -->
I ( X ;  h ( Y  )) =  I ( g ( X );  h ( Y  )) , (172)<br><!-- End of picture text -->

which together imply that _I_ ( _X_ ; _Y_ ) = _I_ ( _g_ ( _X_ ); _h_ ( _Y_ )). 

First, to establish (171) we show that _I_ ( _X_ ; _Y_ ) _≥ I_ ( _X_ ; _h_ ( _Y_ )) and _I_ ( _X_ ; _Y_ ) _≤ I_ ( _X_ ; _h_ ( _Y_ )). By the data processing inequality, _I_ ( _X_ ; _Y_ ) _≥ I_ ( _X_ ; _h_ ( _Y_ )) since _h_ is a measurable function. Similarly, by the data processing inequality, _I_ ( _X_ ; _Y_ ) _≤ I_ ( _X_ ; _h_ ( _Y_ )) since 



<!-- Start of picture text -->
I ( X ;  h ( Y  ))  ≥I ( X ;  h − 1 ( h ( Y  ))) (173)<br><!-- End of picture text -->



<!-- Start of picture text -->
= I ( X ;  Y  ) . (174)<br><!-- End of picture text -->

Notice that the data processing inequality is applicable here because _h_ being measurable and invertible implies that _h_<sup>_−_1</sup> exists and is also measurable. 

Second, to establish (172) we show that _I_ ( _X_ ; _h_ ( _Y_ )) _≥ I_ ( _g_ ( _X_ ); _h_ ( _Y_ )) and _I_ ( _X_ ; _h_ ( _Y_ )) _≤ I_ ( _g_ ( _X_ ); _h_ ( _Y_ )). _I_ ( _X_ ; _h_ ( _Y_ )) _≥ I_ ( _g_ ( _X_ ); _h_ ( _Y_ )) follows from the data processing inequality because _g_ is a measurable function. Similarly, by the data processing inequality, _I_ ( _X_ ; _h_ ( _Y_ )) _≤ I_ ( _g_ ( _X_ ); _h_ ( _Y_ )) since _I_ ( _g_ ( _X_ ); _h_ ( _Y_ )) _≥I_ ( _g_<sup>_−_1</sup> ( _g_ ( _X_ )); _h_ ( _Y_ )) (175) = _I_ ( _X, h_ ( _Y_ )) _._ (176) Notice that the data processing inequality is applicable here because _g_ being measurable and invertible implies that _g_<sup>_−_1</sup> exists and is also measurable. □ 

Relative entropy (KL divergence) is one of a broader class of functions of distributions called _f_ -divergences. Whereas mutual information is invariant to invertible transformations, _f_ -divergences (including relative entropy) are invariant when the same differentiable invertible transformation is applied to both random variables. This result is significantly weaker since it not only requires the transformation to be differentiable, but it also requires the transformations of the two random variables to be the same. 

**Property 9** _If X and Y be random variables, g is a differentiable and invertible function, and Df is an f -divergence, then Df_ ( _X∥Y_ ) = _Df_ ( _g_ ( _X_ ) _∥g_ ( _Y_ )) _._ 

_Proof._ See the work of Qiao and Minematsu [47]. □ 

## **F Deriving BAC With a Reinforcement Baseline** 

In this section we show how the BAC algorithm can be modified to include a reinforcement baseline. At a high level, we do this by deriving the policy parameter update of BAC from the policy gradient, but with an extra reinforcement baseline _b_ ( _St_ ) that carries through the derivation, resulting in a variant of BAC that includes a reinforcement baseline. 

To see the connection been BAC and the policy gradient, first consider the VFA approximation in more detail. Recall that _v_ ( _p, w_ ) is the value of the VFA approximation with perception _p_ and VFA weights _w_ . Since we are considering MDPs, we assume that the VFA parameterization ignores the reward component of perceptions _Pt_ = ( _St, Rt_ ), and write _v_ ( _s, w_ ), where _s_ is a state. This is an abuse of notation because _v_ was defined to take perceptions as input, not states. 

49 



<!-- Start of picture text -->
� π ( St, At, θ )�<br>∇J ( θ ) =(a) E � γ t � Gt − v π ( St )  − b ( St )� ∂ ln ∂θ (177)<br>� t∞ =0 �����Θ ∀t =  θ �<br>= ∞ � π ( St, At, θ )�<br>� γ t E � Gt − v π ( St )  − b ( St )� ∂ ln ∂θ (178)<br>t =0 � �����Θ ∀t =  θ �<br>(b)= � ∞ γ t E E � Gt − v π ( St )  − b ( St )� ∂ ln � π ( S∂θt, At, θ )� (179)<br>t =0 � � ����� St, At,  Θ ∀t =  θ ������Θ ∀t =  θ �<br>=(c) ∞ � π ( St, At, θ )�<br>� γ t E E  [ Gt|St, At,  Θ ∀t =  θ ]  − v π ( St )  − b ( St )� ∂ ln ∂θ (180)<br>t =0 �� �����Θ ∀t =  θ �<br>(d)= ∞ � π ( St, At, θ )�<br>� γ t E E  [∆ t +1 |St, At ]  − b ( St )� ∂ ln ∂θ (181)<br>t =0 �� �����Θ ∀t =  θ �<br>= ∞ � π ( St, At, θ )�<br>� γ t E �∆ t +1  − b ( St )� ∂ ln ∂θ (182)<br>t =0 � �����Θ ∀t =  θ �<br>� π ( St, At, θ )�<br>= E � γ t � ∆ t +1  − b ( St )� ∂ ln ∂θ , (183)<br>� t∞ =0 �����Θ ∀t =  θ �<br><!-- End of picture text -->

where **(a)** follows from (103) using the combined baseline _v_<sup>_π_</sup> ( _St_ ) + _b_ ( _St_ ), **(b)** follows from the law of iterated expectations, **(c)** follows because, within the inner expectation, _v_<sup>_π_</sup> ( _St_ ) and _∂_ ln ( _π_ ( _St, At, θ_ )) _/∂θ_ are constant, and **(d)** follows from (185). Recall that in this derivation the TD error ∆ _t_ +1 is defined in terms of the state-value function _v_<sup>_π_</sup> rather than an approximation thereof. 

**Figure 19:** A proof sketch referenced in the text below. 

The aim of the VFA updates in the BAC algorithm is to make _v_ ( _·, w_ ) approximate the state-value function,<sup>79</sup> 



<!-- Start of picture text -->
v π ( s ) ≜ E  [ Gt|St =  s,  Θ ∀t =  θ ]  . (184)<br><!-- End of picture text -->

If the VFA parameterization _v_ with VFA weights _w_ perfectly approximates this state-value function so that _v_ ( _·, w_ ) = _v_<sup>_π_</sup> , then it is well known that<sup>80</sup> 



<!-- Start of picture text -->
E [∆ t +1 |St =  s, At =  a ] =  E [ Gt|St =  s, At =  a,  Θ ∀t =  θ ]  − v π ( s ) .<br>(185)<br><!-- End of picture text -->

Although we omit a full proof of this property, we provide a proof sketch: 



<!-- Start of picture text -->
E [∆ t +1 |St = s, At = a ] (186)<br><!-- End of picture text -->



<!-- Start of picture text -->
= E [ Rt +1 +  γv π ( St +1)  − v π ( St ) |St = s, At = a ] (187)<br><!-- End of picture text -->



<!-- Start of picture text -->
= E [ Rt +1 +  γ  ( Rt +1 +  γRt +2 +  · · ·  )  |St = s, At = a,  Θ ∀t = θ ]  − v π ( s )<br><!-- End of picture text -->



<!-- Start of picture text -->
= E [ Rt +1 +  γRt +1 +  γ 2 Rt +2 +  · · · |St = s, At = a,  Θ ∀t = θ ]  − v π ( s )<br><!-- End of picture text -->



<!-- Start of picture text -->
= E [ Gt|St = s, At = a,  Θ ∀t = θ ]  − v π ( s ) . (188)<br><!-- End of picture text -->

It can therefore be shown that, in this case where the VFA approximation is perfect, ∆ _t_ +1 can be substituted for _Gt_ in (103), the expression for the policy gradient with a baseline. Although we again omit a complete proof, we provide a proof sketch in Figure 19 (we use a figure to allow it to span across both columns). 

In order to derive the policy update rule within BAC from the policy gradient expression in (183), we make a sequence of approximations. First, we consider the (unbiased if the VFA perfectly approximates the state-value function) estimator of the policy gradient 



<!-- Start of picture text -->
∞<br>�<br>� π ( St, At, θ )�<br>∇J ( θ ) = � γ t (∆ t +1  − b ( St )) ∂ ln ∂θ . (189)<br>t =0<br><!-- End of picture text -->

> 79Alternatively, the state-value function might be denoted by _vθ_ to highlight that the policy depends on _θ_ . Also, recall that Θ _∀t_ = _θ_ is shorthand for the event _∀t ∈_ N _,_ Θ _t_ = _θ_ . 80This equation and its subsequent derivation suggest that BAC already uses an estimate of _v_<sup>_π_</sup> ( _s_ ) as a baseline. The term _b_ ( _St_ ) that we introduce later within Figure 19 corresponds to a reinforcement baseline that is included in addition to this existing implicit baseline. 

Next, we consider the contribution to this estimator from only a single time step: 



<!-- Start of picture text -->
�<br>∇Jt ( θ ) =  γ t (∆ t − b ( St )) ∂ ln ( π ( St, At, θ )) . (190)<br>∂θ<br><!-- End of picture text -->

This per-time-step gradient estimate results in the per-time-step approximate policy gradient update 



<!-- Start of picture text -->
� π ( St− 1 , At− 1 ,  Θ t− 1)�<br>Θ t ← Θ t− 1 +  βγ t (∆ t − b ( St− 1)) ∂ ln . (191)<br>∂ Θ t− 1<br><!-- End of picture text -->

Notice that applying this update at each time _t ∈_ N would _not_ exactly reproduce a single policy update using the policy gradient estimator in (189). Although the cumulative update to the policy parameters would sum over the time steps _t ∈_ N, the policy parameters would change between updates, altering both **a)** terms within the gradient estimate like _π_ ( _St−_ 1 _, At−_ 1 _,_ Θ _t−_ 1), and **b)** the distribution of states and actions that the agent encounters. The cumulative change to the policy parameters after one full episode would therefore be a biased estimator of the policy gradient, even if the VFA perfectly approximates the state-value function. 

Following standard practice [63, 42], we drop the _γ_<sup>_t_</sup> from the pertime-step update, which results in further bias. This results in the final update, 



<!-- Start of picture text -->
� π ( St− 1 , At− 1 ,  Θ t− 1)�<br>Θ t ← Θ t− 1 +  β (∆ t − b ( St− 1)) ∂ ln , (192)<br>∂ Θ t− 1<br><!-- End of picture text -->

which, corresponds to the BAC update with a reinforcement baseline _b_ ( _St_ ) added. 

## **G Hyperparameter Settings** 

In this appendix we describe the hyperparameters of the BAC algorithm used in our experiments. 

50 

consider the case where _s_<sup>_′_</sup> = _s_ and _a_<sup>_′̸_</sup> = _a_ : 

## **G.1 Tabular Softmax Policy and Tabular VFA** 



<!-- Start of picture text -->
∂ ln � π ( s, a, θ )� = 1 ∂<br>(199)<br>∂θs′,a′ π ( s, a, θ ) ∂θs′,a′ π ( s, a, θ )<br>1 ∂ αa<br>=<br>(200)<br>π ( s, a, θ ) ∂θs′,a′ β<br>=(a) 1 � ∂θ∂αs′ ,aa ′ � β − αa ∂θ∂s′β,a′<br>(201)<br>π ( s, a, θ ) β 2<br>(b)= 1 −αaαa ′<br>π ( s, a, θ ) β 2 , (202)<br><!-- End of picture text -->

For simplicity, we used tabular policy and VFA parameterizations. Before defining these tabular parameterizations more formally, we first review relevant notation and properties of how MDPs can be modeled within AEPs. Recall that, when modeling an MDP in an AEP, we encode the state and reward within the perception so that _Pt_ = ( _St, Rt_ ). For simplicity here, we also assume that the states of a finite MDP correspond to the initial positive integers: _S_ = _{_ 1 _,_ 2 _, . . . , |S|}_ . 

When using a tabular VFA, the number of weights (i.e., the length of the vector _Wt_ ) equals the number of states. Intuitively, the VFA stores one weight per state, representing that state’s estimated value. More formally, for every perception _p_ = ( _s, r_ ) and VFA weight vector _w_ , 

where **(a)** follows from the quotient rule and **(b)** follows because _∂αa/∂θs′,a′_ = 0 (since we are considering the case where _a_<sup>_′̸_</sup> = _a_ ) and _∂β/∂θs_<sup>_′_</sup> _,a_<sup>_′_</sup> = _αa_<sup>_′_</sup> (since we are considering the case where _s_<sup>_′_</sup> = _s_ ). Since _αa/β_ = _π_ ( _s, a, θ_ ) and _αa′/β_ = _π_ ( _s, a_<sup>_′_</sup> _, θ_ ), it follows from (202) that 



<!-- Start of picture text -->
v ( p, w ) =  ws, (193)<br><!-- End of picture text -->

where _ws_ denotes the _s_<sup>th</sup> element of _w_ . 



<!-- Start of picture text -->
∂ ln � π ( s, a, θ )� 1<br>∂θs′,a′ =  − π ( s, a, θ ) π ( s, a, θ ) π ( s, a′, θ ) (203)<br>=  − π ( s, a ′ , θ ) . (204)<br><!-- End of picture text -->

When using a tabular policy parameterization, the number of policy parameters (i.e., the length of Θ _t_ ) equals the product of the number of states and the number of actions. For each state _s_ and action _a_ , there is one corresponding policy parameter, which we denote by _θs,a_ (for any policy parameter vector _θ_ ). Given the state _s_ , the action is sampled from a softmax distribution defined by the policy parameters associated with that state. More formally, for all states _s_ , actions _a_ , and policy parameters _θ_ , 

Finally, consider the case where _s_<sup>_′_</sup> = _s_ and _a_<sup>_′_</sup> = _a_ 



<!-- Start of picture text -->
from a softmax distribution defined by the policy parameters associated ∂ ln � π ( s, a, θ )� = 1 ∂<br>(205)<br>formally, for all states s , actions a , and policy ∂θs′,a′ π ( s, a, θ ) ∂θs′,a′ π ( s, a, θ )<br>1 ∂ αa<br>=<br>(206)<br>π ( s, a, θ ) ∂θs′,a′ β<br>e θs,a<br>π BAC( s, a, θ ) = � a ′ eθs,a′ . (194) = 1 � ∂θ∂αs′ ,aa ′ β � − αa ∂θ∂s′β,a′<br>(207)<br>π ( s, a, θ ) β 2<br>1 αaβ − αaαa<br>=(a)<br>π ( s, a, θ ) β 2 , (208)<br>)) /∂θ  often appears in expressions for the policy<br><!-- End of picture text -->

## **G.2 Compatible Features** 

The term ln( _π_ ( _s, a, θ_ )) _/∂θ_ often appears in expressions for the policy gradient, and is sometimes called the _compatible features_ [8]. Here we derive the compatible features for the tabular policy used in our experiments. For brevity (and because this derivation applies when tabular softmax representations are used beyond BAC algorithms), we drop the BAC subscript and write _π_ for _π_ BAC here. We also introduce shorthand notation for the numerator and denominator of (194)—notation that conflicts with other symbols in this report and which we only use here. Let 

where lines (205)–(207) are identical to (199)–(201), and **(a)** follows because, when _s_ = _s_<sup>_′_</sup> and _a_ = _a_<sup>_′_</sup> , _∂αa/∂θs′,a′_ = _αa_ and _αa_ = _αa′_ . Hence, 



<!-- Start of picture text -->
∂ ln � π ( s, a, θ )� = 1 αa<br>(209)<br>∂θs′,a′ π ( s, a, θ ) � β − � αβa �2 �<br>1<br>=<br>� π ( s, a, θ )  − π ( s, a, θ ) 2� (210)<br>π ( s, a, θ )<br>=1  − π ( s, a, θ ) . (211)<br><!-- End of picture text -->



<!-- Start of picture text -->
αa ≜ e θs,a (195)<br><!-- End of picture text -->

Combining all of these cases, we obtain the following expression for each element of the compatible features: 

and 



<!-- Start of picture text -->
β ≜ � e θs,a ˆ , (196)<br>a ˆ ∈A<br><!-- End of picture text -->



<!-- Start of picture text -->
∂ ln � π ( s, a, θ )� = 0 −π ( s, a ′ , θ ) ifif  s s ′′̸ ==  s s  and  a ′̸ =  a (212)<br>∂θs′,a′ <br>1  − π ( s, a, θ ) if  s ′ =  s  and  a ′ =  a.<br><!-- End of picture text -->

so that (194) can we rewritten as 

## **G.3 Other Hyperparameters** 



<!-- Start of picture text -->
π ( s, a, θ ) = αa (197)<br>β .<br><!-- End of picture text -->

For both environments we defined the initial policy parameters and VFA weights to be zero, i.e., _θ_ 0 = 0 and _w_ 0 = 0. We also used _γ_ = 1 and _λ_ = 0 _._ 8. For the gridworld we used _α_ = 0 _._ 1 and _β_ = 0 _._ 01, while for the chain environment we used _α_ = 0 _._ 1 and _β_ = 0 _._ 1. These hyperparameters were found via a manual search that only considered performance. We estimate that roughly five sets of hyperparameters were tested for each environment, as the aim was only to find parameters that result in reliable learning, not to find optimal hyperparameters. Although few hyperparameters were tested, the author has significant prior experience with similar algorithms and environments, and so the hyperparameter settings were informed by a much larger number of related simulations. 

We will derive an expression for each element of the compatible features: 



<!-- Start of picture text -->
∂ ln � π ( s, a, θ )�<br>∂θs′,a′ , (198)<br><!-- End of picture text -->

where _s_<sup>_′_</sup> and _a_<sup>_′_</sup> may or may not equal _s_ and _a_ . 

First, notice that if _s_<sup>_′̸_</sup> = _s_ , then (198) is zero, since the value of _θs′,a′_ does not change _αa_ or _β_ , and hence does not influence the right hand side of (197). Next we consider the case where _s_<sup>_′_</sup> = _s_ , which can be further broken into two cases: when _a_<sup>_′̸_</sup> = _a_ and when _a_<sup>_′_</sup> = _a_ . First, 

**End** 

51 

