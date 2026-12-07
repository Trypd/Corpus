**Artificial Consciousness as Interface Representation** 

Robert Prentner<sup>1</sup><sup>_,_2[0000</sup><sup>_−_0003</sup><sup>_−_1890</sup><sup>_−_0827]</sup> 

> 1 Institute of Humanities, ShanghaiTech University, 201120 Shanghai, China 

> 2 Association for Mathematical Consciousness Science, 80539 Munich, Germany `robert.prentner@amcs.science` 

**Abstract.** Whether artificial intelligence (AI) systems can possess consciousness is a contentious question because of the inherent challenges of defining and operationalizing subjective experience. This paper proposes a framework to reframe the question of artificial consciousness into empirically tractable tests. We introduce three evaluative criteria – S (subjective-linguistic), L (latent-emergent), and P (phenomenologicalstructural) – collectively termed SLP-tests, which assess whether an AI system instantiates interface representations that facilitate consciousnesslike properties. Drawing on category theory, we model interface representations as mappings between relational substrates (RS) and observable behaviors, akin to specific types of abstraction layers. The SLP-tests collectively operationalize subjective experience not as an intrinsic property of physical systems but as a functional interface to a relational entity. 

**Keywords:** Conscious AI · Interface Theory · SLP-tests · Category Theory · Phenomenology 

# **1 Introduction** 

Consciousness is the hard part of relating subjective experience to information processing. Here, asking whether an AI is conscious means asking why some information-processing episodes are felt—i.e., have phenomenal character instead of merely going on “in the dark” [7].<sup>3</sup> 

Our position outlined here is that solving this problem requires a fundamental shift in our thinking, a shift that may also benefit the AGI researcher. Following Alan Turing’s strategy, we replace “Are AIs conscious?” with “Can they pass an X-test?” These tests operationalize consciousness through observable criteria, while we defer metaphysical questions to an online appendix [25]. 

We outline three candidates for the “X” and discuss why they are promising and where they might fall short (Section 2). Ultimately, we need a first-person 

> 3 This question, in fact, is quite old. Arguably, G.W. Leibniz, one of the pioneers of computing theory, already understood it well: How is (conscious) perception explicable by purely mechanical means? [18] 

2 R. Prentner 

(“phenomenological”) approach to AI.<sup>4</sup> We also discuss the model’s relation to the neuroscience of consciousness, panpsychism, and artificial general intelligence (Section 3). We conclude by pointing to the difference between intelligence and consciousness (Section 4) and how our framework points to consciousness beyond humans. 

# **2 The SLP-tests for consciousness** 

## **2.1 Rough idea** 

Two ideas differentiate the tests discussed in this section. First, whereas previously published “C-tests” [3] have primarily aimed at detecting consciousness “in humans and beyond,” the SLP-tests for consciousness are specifically designed to reframe the question of AI consciousness, though grounded in a novel way to think about consciousness more generally. First and foremost, SLP-tests are about artificial intelligences. Second, whereas C-tests adopt the standard view that consciousness (“weakly” [29]) emerges as a property of sufficiently complex physical systems, SLP-tests are premised on a view incompatible with the standard view. 

The key idea is that individual phenomenologies are extracted from a nonindividuated relational substrate (RS) via an _interface representation_ —akin to a bidirectional abstraction layer that insulates higher cognition from raw sensorimotor flux [5]. Hence, subjective experience is not _constructed_ by the brain or the computer; it is _inherited_ from RS through that layer. 

One way to formalize this is with _category theory_ [10,24]. More specifically, an _interface representation_ is given by (i) a category _C_ that models the relational substrate (RS) and (ii) a functor _F_ : _C →D_ that transports those structures to a “behavior” category _D_ . Because functors preserve the categorical structure—objects, morphisms, composition, identities—they provide the canonical way to maintain coherence across abstraction layers.<sup>5</sup> 



<!-- Start of picture text -->
D<br>affects<br>RS F<br>represented as<br>C<br><!-- End of picture text -->

> 4 At first glance, this resembles Pei Wang’s NARS analysis [35]. However, where Wang’s “first-personal” refers to inaccessible redescriptions of agent-internal events, we claim, by contrast, that consciousness is less about the emergence of “the right” internal (informational) structures but about the way an information-processing system could access an external, relational substrate. 

> 5 The fundamentally _relational_ nature of RS entails that an agent’s actions recursively affect the very substrate it represents. The functor _F_ ensures that the loop is closed. 

Artificial Consciousness as Interface Representation 3 

Accordingly, experience is less about processes that happen “inside” the agent (e.g., attention, integration, orchestration, ...) but about (the agent’s representation of) what is happening “outside” itself.<sup>6</sup> A consequence would be to stop asking, “Can AIs be (really) conscious?” and switch to the much simpler question, “Can AIs form interface representations?” The individual tests spell this new question out concretely. 

## **2.2 The S-test** 

The S-test derives from the “Artificial Consciousness Test” (ACT), developed by Susan Schneider and Edwin Turner [27]. The idea is to “box in” an AI during the R&D phase of its development (e.g., denying it access to large parts of the internet) and test whether, by itself, such a system would be inclined to talk about its own subjective experience or philosophically reason about consciousness in terms familiar from human ways of doing so. Since the AI has been boxed in, one could rule out that it just parrots these concepts from its training set. Instead, the reasoning goes, those ideas would have emerged from the consciousness of the machine. 

We believe that it is more fruitful to replace the question of whether consciousness is “in here” with the question of whether consciousness can be accessed via an (AI-)interface. It is not about whether consciousness is somehow “encoded” in the machine but whether the machine is able to “connect” with a reality that exists beyond its boundaries. In the simplest case, this means asking whether the machine talks in ways that are associated with our own way of doing so when we refer to consciousness (i.e., in a self-referential, seemingly dualistic, subjectivist, etc. style). A further, more difficult question would be whether this has any effect on the functioning of the agent itself.<sup>7</sup> 

In brief, “S = ACT + Interface.” Since the authors of the ACT might not endorse the idea that the test is primarily directed at the _capacity of AIs to form interfaces_ to a more fundamental relational entity, we refrain from using their original name. 

One (technical) problem with the S-test is that it might be impossible to develop a sufficiently rich vocabulary while being prohibited from accessing large parts of philosophy, science, and literature that explicitly involve the notion of consciousness. Even if it were possible, the concept of consciousness (or at least some of its many facets) could be implicitly encoded in distributional statistics. LLMs do just that: they make implicit connections between words explicit. In this case, it would not be surprising to find an LLM (even if it had been boxed in) that passes the test eventually. The problem is exacerbated by the fact that 

> 6 A further clue is given by the finding that seemingly objective structures (space, time, information) have no agent-independent reality [14,2]. What we call “objective structures” are mere interface representations. 

> 7 It likely does so in the case of humans. The fact that humans tend to conceive of themselves as conscious agents with desires and goals, has likely a big effect also on how they function. 

4 R. Prentner 

the training processes of SOTA models are opaque. No one really knows what data LLMs are fed anymore. 

## **2.3 The L-test** 

Another problem of the S-test has to do with a lack of detection of all (also non-linguistic) forms of consciousness. A way to widen its scope would be to generalize it to various kinds of behaviors, but even then, the problem is that behavioral indicators of consciousness might not be enough to encompass the wide range of potential forms of (artificial) minds [31]. 

This automatically brings us to another test, namely a test inspired by work currently done in the lab of Mike Levin [19,36]. Here, one would (literally) start development from scratch. We could put systems, where we know entirely what they do and where (we think!) we have complete knowledge about their behavioral repertoire, into an unfamiliar environment and observe how they solve formidable problems in a novel (or at least, unexpected) way. With respect to AIs, this might, for example, be achieved by having several instances of known architectures interact in the same environment and observing their emergent “cognitive” behaviors. A similar effect could be achieved by designing (pretrained) hybrid systems, which have no shared history of optimization, and deploying them in novel environments. 

Importantly, subjective experience would not correspond to any of the system’s emergent behaviors ( _D_ ) nor to its internal representations ( _C_ ). Instead, subjective experience is about the connection between these two. And, crucially, the system’s representation should be tuned to its own functioning. Put differently, this would amount to interface representations to an as-yet-undisclosed relational entity. 

## **2.4 The P-test** 

Finally, we come to the P-test. Whereas the S-test may be too restricted in scope (language), the L-test appears to be ultra-liberal (any quasi-cognitive behavior would count). Thus, the L-test may have difficulties distinguishing between (subjectively) experiencing and “mere” (unconscious) representation, even if it is done in the quasi-circular fashion previously outlined. The P-test now further asks about the phenomenal structure of the (interface) representations (that show up during the L-test). 

P-tests are inspired by phenomenology (hence the “P”), the systematic study of subjective experience as scholars from continental philosophy and the humanities practiced it during much of the 20th century. In the humanities, phenomenology has long been an essential method for understanding how consciousness underlies the creation of meaning, for example, how our encounters with the social world shape our experience. 

However, in the sciences (and large parts of analytic philosophy), phenomenology has often been neglected – with a few notable exceptions, such as Francisco Varela’s neurophenomenology program [23]. Quite recently, there has been a 

Artificial Consciousness as Interface Representation 5 

resurgence of interest in related ideas. In particular, the idea of formalizing phenomenology in a way that makes it amenable to a mathematical treatment has been picked up again, specifically with an eye to modern consciousness science [26]. 

One could now try to make this operational. For example, category theory knows of universal constructions such as (co)limits [22]. We propose to represent a minimal notion of “self” by such a universal construction that constrains any of its possible action programs.<sup>8</sup> Specifically, we conjecture that the “self” is represented by particular colimits in _C_ —those that unify patterns of the relational substrate (RS) which (i) elicit actions and (ii) are, in turn, modified by those very actions. In other words, the P-test searches the learned causal graph of the agent for the smallest node (or cluster of nodes) with this “everything-factors-through” property.<sup>9</sup> Ablating it should cripple performance. 

Note that the aim here is not to formalize specific overt (e.g., introspectively available) structures of typical (human) subjective experience but to uncover (and then encode) “hidden” features that make them possible. For instance, when considering the experience of a melody, the objective is not to find a representation that would “label” sensory data as tensed but to discover a representation that would facilitate (human-like or emergent) behavior related to hearing a melody. This, in turn, could be tested by the S- or L-tests. For example, one might envision a complex learning mechanism that assists in associating various data points with one another so that the agent might say something like, “Ah, this evokes pleasant memories from my childhood,” or so it plays some other causal role [4] for the behavior of the agent. 

## **2.5 Illustrative walk-through: a GPT-style LLM** 

Assume we freeze the weights of an LLM, disconnect it from the internet, and give it only (i) a text channel and, in a second phase, (ii) control over a simple 

- 8 By appealing to the self, we are not appealing to what is sometimes called “selfconsciousness,” that is, the explicit awareness of being such a self. 

- 9 Technically, this situation can be described via a pattern of objects (denoted as _{P_ 1 _, . . . , Pn}_ [9]) and morphisms in _C_ . A colimit of this diagram is a universal object _cP_ equipped with morphisms _ci_ : _Pi → cP_ for each object _Pi_ , satisfying two conditions: 

1. Commutativity: For every morphism _k_ : _Pi → Pj_ within the pattern, the composite _cj ◦ k_ = _ci_ . This forms a cocone over the pattern. 

2. Universality: _Any other_ cocone over the pattern factors uniquely through _cP_ , i.e., there exists a unique morphism _f_ : _cP → A_ such that _fi_ = _f ◦ ci_ for all _i_ . 

Intuitively, this ensures that any action _A_ triggered by the system’s current configuration must factor through the colimit _cP_ , which acts as a “minimal self”. For concreteness, assume that a particular configuration of RS is given as a pattern in _C_ , then any action _A_ that could be triggered in this situation must factor through this “self”. Importantly, the “self” should be seen merely as object on the interface, rather than as an “intrinsic” property of the system. 

6 R. Prentner 

robotic avatar. We subject it to the following tests (Tab. 1): 

**S-test (subjective-linguistic)** . Even in isolation, the LLM will probably produce first-person talk about “qualia,” “souls,” or the fear of being switched off. The original ACT test, on which the S-test is based, presupposes a fully “boxedin” system; most current LLMs violate that assumption. One workaround is to add an “interpretability requirement” [28]: we must be able to trace how the network generates its self-referential utterances. In the categorical language of Section 2.1, this amounts to showing how a sub-representation of the LLM’s internal state maps—via the functor _F_ —to the relevant verbal behavior. Whether those outputs in turn modulate the represented relational substrate (i.e., the large corpus of words, assumed to encode a meaning) remains doubtful, presently. 

**L-test (latent-emergent)** . Suppose, contrary to the above, that the model does pass the S-test. We now let the frozen network control robots that tackle previously unseen reinforcement-learning tasks (e.g., procedurally generated OpenAIGym environments [6]). Genuine novelty can be encouraged through altered physical constants, randomized level geometry, or novel reward functions.<sup>10</sup> Success alone is insufficient; we must also verify that the agent has formed a rich internal representation that (i) drives its actions and (ii) matters for its continued performance. 

**P-test (phenomenological-structural)** . Assume the system would pass the L-test. How “rich” is the structure of this representation? Does it contain a “self” in the sense defined in Section 2.4, meaning that all its actions factor through a specific object of the category? Does it further distinguish between “itself” and the “world” that exists outside itself? 

**Table 1.** Performing SLP-tests on a large language model (sketch). 

|Name|Question|Pass?|
|---|---|---|
|S-test (subjective-linguistic)|Exhibits first-person talk?|Need<br>to<br>check<br>for<br>inter-<br>pretability requirement|
|L-test (latent-emergent)|Can solve reinforcement<br>puzzles?|Need to check the status of<br>internal representations (if<br>any)|
|P-test (phenomenological-<br>structural)|Contains<br>latent<br>struc-<br>ture?|Needs<br>to<br>follow<br>descrip-<br>tions of mathematized phe-<br>nomenology|



Even a positive S-result does not guarantee L or P: an LLM might talk about feelings yet fail to build agent-centered state abstractions when embodied. Con- 

> 10 Smaller models are useful here: they can be fine-tuned exclusively on narrow problems that are guaranteed to be absent from the evaluation set. 

Artificial Consciousness as Interface Representation 

7 

versely, an architecture specialized for control may pass L and P while remaining verbally mute, illustrating the non-redundancy of the three layers. 

# **3 What do these tests imply?** 

## **3.1 Mutual relation** 

Each test previously discussed has shortcomings that others could (in part) compensate. The tests vacillate between highlighting linguistic capacity (S-test), emergent problem solving (L-test), and structured (phenomenological) representation (P-test). When viewed in isolation, individual tests leave open too many questions to merit the ascription of consciousness: Why does it feel like anything (to whom)? Why does it matter? Why should we call it subjective experience at all? 

Our hope is that together these tests might be a good indicator for the emergence of interfaces through which subjective experience “happens.” The idea is that an artificially conscious agent would create interface representations that (i) give it a sense of having a perspective on the world, (ii) lead to actionable consequences in a new problem space, and (iii) are related to a “what it is like.” 

## **3.2 Relation to theories in the scientific study of consciousness** 

Below we contrast the SLP-framework with four<sup>11</sup> well-known proposals in the scientific study of consciousness–global workspace theory (GWT [20]), the integrated information theory of consciousness (IIT [1]), orchestrated objective reduction (OrchOR [13]), and attention schema theory (AST [12]), using the same template for each: (i) core explanatory claim; (ii) (in-)compatibility with our framework; (iii) practical implications for running the SLP-tests. Whereas the above-mentioned theories provide substrate-level or algorithmic criteria, SLPtests supply tractable, behavior-plus-representation yardsticks that can be applied to today’s AI systems irrespective of the ultimate metaphysics (although we favor a non-physicalist interpretation ourselves; see the online appendix [25]). 

**GWT** . (i) One of the leading theories in the neuroscience of consciousness where non-conscious specialized processors compete for access to a “global workspace”; information that wins the competition becomes conscious by being broadcast brain-wide. (ii) Broadcast could be modeled as the functor _F_ : _C →D_ whose image is widely accessible. Hence GWT and the interface framework can comfortably coexist; SLP-tests abstract away from the anatomical workspace. (iii) An AI that instantiates a global-broadcast will likely pass (at least in part) the 

> 11 There are many other noteworthy theories [16], but space is prohibitive. Indeed, the problem of the scientific study of consciousness is _not_ the lack of theoretical proposals. Moreover, we focus our discussion on the way how those theories explain _phenomenal_ consciousness, arguably the main desideratum in the science of consciousness, but not uncontroversially so [32]. 

8 R. Prentner 

L-test (flexible task transfer) and perhaps also the P-test (unified “self” object), yet could still fail the S-test if the broadcast is never used to generate first-person language. 

**IIT** . (i) Phenomenal consciousness _is_ identical to a system’s maximally irreducible _Φ_ -structure in both its quantity and quality (at least for the purpose of explanation). (ii) IIT ties consciousness to an _intrinsic_ property of the physical substrate, whereas SLP-tests ask for interface representations as _relational_ constructions. The two approaches seem to diverge metaphysically but need not collide empirically: a high- _Φ_ mechanism may simply be one efficient way to build a rich interface. Yet, on closer inspection, the most current version of IIT (IIT4.0) considers physics to be an “operationalization,” which might thus be interpreted as a kind of interface representation. (iii) In practice, measuring _Φ_ for large networks is intractable; the SLP-tests offer a more scalable, behavior-grounded proxy. Failing an SLP-test would not refute IIT, but it would remove actionable evidence for machine consciousness in applied settings. 

**OrchOR** . (i) Conscious moments arise when quantum states undergo gravityinduced collapse (“objective reduction”); the neural dynamics of microtubules “orchestrate” these events. (ii) SLP-tests are substrate-agnostic: if OrchOR is right, the relevant RS would be the pre-collapse quantum state, and an “interface representation” would have to tap into, or even help precipitate, those collapses. While there is no logical conflict, an ordinary LLM is unlikely to meet this requirement. (iii) For an agent built around a quantum substrate, passing the P-test would require showing that quantum effects mediate _behaviorally relevant_ actions; otherwise OrchOR consciousness remains epiphenomenal to the tests. In addition, those actions would need to be relevant to the very substrate the agent is interacting with. 

**AST** . (i) The brain constructs a simplified internal model (schema) of its own attention processes; attributing the property “awareness” to that model defines the subjective feeling of consciousness. (ii) On the one hand, AST lines up neatly with the following two-stage picture: (a) an attentional control system, and (b) a meta-representational interface that re-encodes the control state. On the other hand, AST calls the second stage an _illusion_ , not an _interface_ . Important questions are thus, first, whether such a representation adds to the behavioral capacity of the system, and, second, whether it in turn influences the relational substrate underlying attentional control systems. If both questions are answered with “yes,” the illusionist interpretation is challenged. (iii) A well-instrumented LLM-based controller could speculatively pass all three SLP-tests by learning such an attention schema: S via first-person talk, L via schema-guided zero-shot control, and P via the schema acting as the colimit “self.” 

Artificial Consciousness as Interface Representation 

9 

## **3.3 Relation to pan- and biopsychism** 

Panpsychism is sometimes construed narrowly as the view that any physical system is intrinsically conscious [8]. Biopsychism further restricts this to only living systems. For example, only living systems should count as “truly” cognitive ones [33]. According to biopsychism, conscious AI is impossible unless the AI implements the (still-unknown) architecture that defines a living system and thus effectively becomes alive. The route to conscious AI for the panpsychist is somewhat more straightforward. Since anything is intrinsically conscious, conscious AI is in principle possible (and in some sense, it is already here, although the type of consciousness intrinsic to an AI might be highly diminished – for example, the AI might not yet realize a self). The interface theory disagrees with both the panpsychist and the biopsychist. Consciousness is not intrinsic to a physical system, and the life/non-life distinction is an artifact of representation. It does not pick out “nature at its joints.” 

On panpsychism, a system could pass the SLP-tests, but little could be inferred about consciousness that is not already put into the theory from the start. On biopsychism, the same is true, though for different reasons. Failing or passing the S- and L-test, would not, by itself, inform us about consciousness. While the P-test could conceivably only be passed by a conscious creature, the biopsychist could also claim that the P-test does not really track consciousness (but only representation) and hence is useless. On the interface theory, all tests (with important caveats!) tell us something about consciousness (via the construction of an interface). 

## **3.4 Relation to AGI** 

Under a colloquial “human-level” definition of AGI, the SLP-tests do not specifically address the relation between artificial general intelligence and consciousness. Non-AGIs could pass some of the tests whereas AGIs might fail them. Or the other way around. 

However, one could also attempt to define AGI in a more rigorous way, for example following Legg & Hutter: a system is AGI if its expected performance is at least human-level when averaged over _all_ computable reward functions, weighted by their Kolmogorov complexity [17]. Wang refines this into the ability to adapt to _previously unseen_ tasks under bounded time and resources [34]. Goertzel’s “OpenCog Prime” architecture operationalizes the idea in terms of cognitive synergies [11]. In short, an AGI is an agent that can _flexibly_ solve novel problems across domains, using whatever knowledge it can acquire on the fly. 

The SLP-tests do _not_ evaluate problem-solving capacity directly; they probe for the presence of an interface representation that mediates the entire perception–action loop. Hence the two notions are somewhat orthogonal. AGI may be _helpful_ for passing the SLP-tests, but it is neither necessary nor sufficient. The tests therefore complement, rather than duplicate or replace, existing AGI capability benchmarks such as BIG-bench, ARC-AGI, or the General AI Challenge. 

10 R. Prentner 

In particular, the S-test requires meta-representational machinery akin to components found in cognitive architectures such as the global workspace model or the attention schema. The L-test arguably detects on-line _meta-_ learning—a hallmark of AGI systems that can rapidly adapt to new domains. This does not mean that one purposefully coded general problem-solving capabilities into the system. By contrast, performance would stem from grasping the as-yetundisclosed relations that a system might interface with, even though the system itself would consist of well-specified (“narrow”) components only. Still, passing the L-test at best presupposes general intelligence but may not exhibit phenomenological structure. The P-test therefore asks whether the agent’s representation contains, for example, a colimit (a “self”-object) through which _all_ sensor–actuator paths must factor. 

Computer-science readers may recognize the notion of “interface representations” as a specific example of abstraction layers [5]. Like any layer, they compress low-level signals into a task-relevant format. Unlike most layers, they (i) support both read and write operations, and (ii) are closed under the agent’s entire perception–action loop. All causal routes between sensors and actuators factor through a single structure, thereby endowing the agent with, e.g., a self-world boundary. 

# **4 A summary going beyond the human perspective** 

A fundamental distinction in the study of consciousness exists between subjective experience and intelligence (as goal-directed behavioral competence): there are conscious systems that might be relatively unintelligent and highly intelligent systems that are relatively unconscious. Think about a “locked-in” brain organoid vs. a superintelligent machine [15,30]. Rigorous AI evaluation must therefore report both axes. On the consciousness side, this requires the following developments in the future: 

1. Systematic SLP-benchmarking across language and vision models, but also for embodied systems more generally, 

2. In particular, scalable P-tests for large networks, 

3. First-person protocols (e.g., ‘mind-meld’ [19,21]) once technology permits. 

Further ethical reflection can be found in the second part of the online appendix [25]. 

If subjective experience exists at the interface to RS, our ethical considerations must also confront the possibility of non-human and even non-biological forms of subjectivity. On our view, the forms of consciousness are potentially endless, not limited to humans or sufficiently similar creatures. 

**Acknowledgments.** We thank Michael Timothy Bennett for comments on an earlier draft, ShanghaiTech University for institutional support, and three anonymous reviewers. 

**Disclosure of Interests.** We declare no competing interests. 

Artificial Consciousness as Interface Representation 11 

# **References** 

1. Albantakis, L., Barbosa, L., Findlay, G., Grasso, M., Haun, A.M., Marshall, W., Mayner, W.G., Zaeemzadeh, A., Boly, M., Juel, B.E., Sasai, S., Fujii, K., David, I., Hendren, J., Lang, J.P., Tononi, G.: Integrated information theory (IIT) 4.0: Formulating the properties of phenomenal existence in physical terms. PLoS Comp Bio **19** (10), e1011465 (2023). `https://doi.org/10.1371/journal.pcbi.1011465` 

2. Atmanspacher, H., Rickles, D.: Dual-Aspect Monism and the Deep Structure of Meaning. Routledge, London (2022) 

3. Bayne, T., Seth, A.K., Massimini, M., Shepherd, J., Cleeremans, A., Fleming, S.M., Malach, R., Mattingley, J.B., Menon, D.K., Owen, A.M., Peters, M.A., Razi, A., Mudrik, L.: Tests for consciousness in humans and beyond. Trends in Cognitive Sciences **28** (5), 454–466 (2024). `https://doi.org/10.1016/j.tics.2024.01.010` 

4. Bennett, M.T.: Emergent causality and the foundation of consciousness. In: Proceedings of the *Artificial General Intelligence* Conference. LNCS, Springer (2023), `http://arxiv.org/abs/2302.03189` 

5. Bennett, M.T.: Computational dualism and objective superintelligence. In: Proceedings of the *Artificial General Intelligence* Conference. LNCS, Springer (2024), `http://arxiv.org/abs/2302.00843` 

6. Brockman, G., Cheung, V., Pettersson, L., Schneider, J., Schulman, J., Tang, J., Zaremba, W.: OpenAI Gym (2016), `https://arxiv.org/abs/1606.01540` 

7. Chalmers, D.J.: Facing Up to the Problem of Consciousness. Journal of Consciousness Studies **2** , 200–219 (1995) 

8. Chalmers, D.J.: Panpsychism and Panprotopsychism. In: Alter, T., Nagasawa, Y. (eds.) Consciousness in the Physical World: Perspectives on Russellian Monism. pp. 246–276. Oxford University Press, New York (2015) 

9. Ehresmann, A.C., Vanbremeersch, J.P.: Memory Evolutive Systems: Hierarchy, Emergence, Cognition. Elsevier, Amsterdam (2007) 

10. Fong, B., Spivak, D.I.: An Invitation to Applied Category Theory. Seven Sketches in Compositionality. Cambridge University Press, Cambridge (2019) 

11. Goertzel, B.: The Hidden Pattern: A Patternist Philosophy of Mind. BrownWalker Press (2006) 

12. Graziano, M.S.A.: A conceptual framework for consciousness. Proc. Natl. Acad. Sci. USA **119** (18), e2116933119 (2022) 

13. Hameroff, S., Penrose, R.: Consciousness in the universe A review of the ‘Orch OR’ theory. Physics of Life Reviews **11** , 39–78 (2014) 

14. Hoffman, D.D., Singh, M., Prakash, C.: The interface theory of perception. Psychonomic Bulletin & Review **22** (6), 1480–1506 (2015). `https://doi.org/10.3758/ s13423-015-0890-8` 

15. Koch, C.: The Feeling of Life Itself: Why Consciousness is Widespread but Cannot be Computed. MIT Press (2019) 

16. Kuhn, R.L.: A landscape of consciousness: Toward a taxonomy of explanations and implications. Progress in Biophysics and Molecular Biology **190** , 28–169 (2024). `https://doi.org/10.1016/j.pbiomolbio.2023.12.003` 

17. Legg, S., Hutter, M.: Universal intelligence: A definition of machine intelligence. Minds and Machines **17** , 391–444 (2007) 

18. Leibniz, G.W.: Discourse on Metaphysics and The Monadology. Dover, Mineola, NY (2005), originally published as _Discours de métaphysique_ (1686) and _La Monadologie_ (1714). Translated by G. Montgomery 

12 R. Prentner 

19. Levin, M.: Technological Approach to Mind Everywhere: An ExperimentallyGrounded Framework for Understanding Diverse Bodies and Minds. Frontiers in Systems Neuroscience **16** , 768201 (2022). `https://doi.org/10.3389/fnsys.2022. 768201` 

20. Mashour, G.A., Roelfsema, P., Changeux, J.P., Dehaene, S.: Conscious processing and the global neuronal workspace hypothesis. Neuron **105** (5), 776 – 798 (2020). `https://doi.org/10.1016/j.neuron.2020.01.026` 

21. Neven, H., Zalcman, A., Read, P., Kosik, K.S., van der Molen, T., Bouwmeester, D., Bodnia, E., Turin, L., Koch, C.: Testing the conjecture that quantum processes create conscious experience. Entropy **26** (2024). `https://doi.org/10.3390/ e26060460` 

22. nLab authors: colimit. `https://ncatlab.org/nlab/show/colimit` (Nov 2024), Revision 27 

23. Petitot, J., Varela, F.J., Pachoud, B., Roy, J.M. (eds.): Naturalizing Phenomenology. Issues in Contemporary Phenomenology and Cognitive Science. Stanford University Press, Stanford, CA (1999) 

24. Prentner, R.: Category theory in consciousness science: going beyond the correlational project. Synthese **204** , 69 (2024). `https://doi.org/10.1007/ s11229-024-04718-5` 

25. Prentner, R.: Brief outline of a non-dual cosmology for AI (2025), `https:// philpapers.org/archive/PREBOO.pdf` 

26. Prentner, R.: Mathematized phenomenology and the science of consciousness. Phenomenology and the Cognitive Sciences (2025). `https://doi.org/10.1007/ s11097-025-10060-z` 

27. Schneider, S.: How to catch an AI zombie: Testing for consciousness in machines. In: Liao, M.S. (ed.) Ethics of Artificial Intelligence, p. 439–458. Oxford University Press, New York (2020) 

28. Schneider, S.: Emergent spacetime, the megastructure problem, and the metaphysics of the self. Philosophy East and West **74** (2), 314–332 (2024) 

29. Seager, W.: Natural Fabrications. Science, Emergence and Consciousness. Springer, Heidelberg (2012) 

30. Seth, A.K.: Being You. A New Science of Consciousness. Dutton Books, London (2021) 

31. Shevlin, H.: Consciousness, machines, and moral status (2024), `https:// philarchive.org/rec/SHECMA-6` 

32. Signorelli, C.M., Szczotka, J., Prentner, R.: Explanatory profiles of models of consciousness - towards a systematic classification. Neuroscience of Consciousness **2021** (2), niab021 (2021). `https://doi.org/10.1093/nc/niab021` 

33. Thompson, E.: Mind in Life: Biology, Phenomenology, and the Sciences of Mind. Harvard University Press, Cambridge, MA (2007) 

34. Wang, P.: On defining artificial intelligence. Journal of Artificial General Intelligence **10** (2), 1–37 (2019) 

35. Wang, P.: A constructive explanation of consciousness. Journal of Artificial Intelligence and Consciousness **07** (2), 257–275 (2020). `https://doi.org/10.1142/ S2705078520500125` 

36. Zhang, T., Goldstein, A., Levin, M.: Classical sorting algorithms as a model of morphogenesis: Self-sorting arrays reveal unexpected competencies in a minimal model of basal intelligence. Adaptive Behavior **33** (1), 25 – 54 (2025). `https:// doi.org/10.1177/10597123241269740` 

