# How minimal is the minimal theory of adaptive perception?

Comment on “On the minimal theory of consciousness implicit in active inference” by Whyte et al.

**Shervin Safavi**<sup>1,2</sup>

[arXiv:2612.37999v1](https://arxiv.org/abs/2612.37999v1) · [PDF](https://arxiv.org/pdf/2612.37999v1) · CMC Unit preprint, December 24, 2026 · [Paper by Whyte et al.](./Minimal_Theory_of_Consciousness_Whyte_2024.md)

1. Computational Neuroscience, Department of Child and Adolescent Psychiatry, Faculty of Medicine, TU Dresden, Dresden, Germany
2. Department of Computational Neuroscience, Max Planck Institute for Biological Cybernetics, Tübingen, Germany

Correspondence research@shervinsafavi.org (SS)

## Abstract

Whyte et al. [1] offer a constructive and, in our view, rather appealing proposal on the adaptive nature of perception. Instead of building a theory around a favored experimental paradigm, they start from a normative framework that casts perception and action as approximate Bayesian inference in a generative model (active inference), and ask what account of conscious processing is already implicit in the models that have been built within it. The resulting synthesis has several features that we find attractive. Phenomena that are ordinarily studied by separate communities (the contents of perception, global brain states, and interoceptive and self-related processing) are treated within a single formalism, so that the same quantities can be compared across them. All of the models optimize the same two objective functions, and these decompose into a small set of interpretable terms (accuracy, complexity, risk, ambiguity, and novelty), which makes it possible to ask which term accounts for which effect. Importantly, the framework is accompanied by a process theory that maps certain normative accounts onto neuronal dynamics, so that the models yield quantitative predictions about measurable signals. Most notably, the account is anchored in the adaptive nature of the computations that brains perform, rather than in a taxonomy of phenomenological distinctions. Precisely because it stems from first principles, however, it also opens a number of novel questions worth asking. Here, we focus on one of them: the role played by the structure of the agent’s internal model, and suggest that perceptual multistability, studied across species, offers a particularly suitable test bed for addressing it.

## The centrality of the generative model

A key pillar of the framework of Whyte et al. [1] is that animals and humans (generically, agents) build an internal, generative model of their (sensory) world, and that perception and action amount to inverting and optimizing this model. Whyte et al. [1] are admirably explicit that the variational principle alone does not deliver the full computational basis; as they put it, “a complete theory of consciousness needs more than the principles of optimising an internal model through action and perception. It must specify the properties of the model itself to be scientifically useful”. We agree, and would like to take the point somewhat further. Across the models they review, essentially all of the explanatory work is carried by choices about the structure of the generative model – which hidden state factors exist, what is conditionally dependent on what, how deep the hierarchy runs, and how precise each mapping is taken to be. These structural choices are, at present, largely underdetermined by the framework. This leaves open which structures are required, how complex they need to be, and, most consequentially for an account grounded in adaptation, whether that complexity varies across agents.

We suggest that perceptual multistability (the dynamical alternation of perception that arises when a single sensory input admits more than one interpretation) is a particularly apt domain in which to examine this question. It has long served as a window onto conscious and unconscious visual processing [see, e.g., 2–14], it is discussed at some length by Whyte et al. [1] and, as we argue below, it is a case in which the structure of the agent’s model is unusually legible in behavior.

## Perceptual multistability and the dynamics of the environment

Perceptual multistability has a notable advantage as a scientific tool: the external input remains constant while perception fluctuates, so that the switches isolate internal processes from external ones. In the account that Whyte et al. [1] review, these switches are computationally active [12]: a perceptual switch is an attentional policy switch. Two structural commitments generate it. First, the agent’s beliefs about state transitions [the $\mathbf B$ matrix in the formulation of 1] are never fully precise, on the grounds that the world is “capricious”. Second, the precision of the likelihood mapping is made conditionally dependent on the attentional state. Attention sharpens the posterior over the dominant percept while the posterior over the suppressed one decays toward a uniform distribution; its predictive entropy grows; and the ambiguity term of expected free energy eventually makes a switch epistemically attractive. In terms we have used elsewhere [12], there is a “push” from the currently dominant percept, whose information has been exhausted, and a “pull” from the suppressed one, about which ignorance accumulates. Switches are thus internal actions that occasion dominance and suppression, rather than passive oscillations – a reframing that we find congenial, having argued for it on independent grounds [12, 15].

It is worth noting, however, where the dynamics of the environment live in this account: entirely within $\mathbf B$. In binocular rivalry the physical stimulus does not change at all; the alternation is generated by the agent’s model of environmental volatility rather than by volatility in the environment. The precision of $\mathbf B$ thereby sets the characteristic dominance durations, and in the models at hand it is set by the modeler rather than being derived from, or learned from, the statistics of any particular niche. This is not a criticism of the models, which are deliberately minimal. Rather, it indicates where the framework’s own logic points. If switching dynamics are governed by an agent’s internal model of how quickly the world changes, then agents whose models differ – because their ecologies, or their capacities for building such models, differ – should switch differently. Hence, depending on the complexity of the models that animals build of their environment’s dynamics, the characteristics of perceptual switching should change.

There is reason to take this expectation seriously on both sides. On the one hand, there is substantial evidence that the pace of a species’ ecology drives the tempo of its visual perception across the animal kingdom [16–18]. On the other, perceptual multistability is itself strikingly conserved, having been reported in a wide variety of species, from Drosophila through mice and monkeys to humans [e.g., 19–24], suggesting an evolutionarily preserved, adaptive computational principle [25]. A cross-species approach to perceptual multistability could therefore be a suitable test bed for investigating whether, and how, frameworks based on active inference can explain one of the most venerable phenomena affiliated with consciousness.

## Simple and sophisticated agents

Taking this approach, perceptual switches may stem from a rich internal model of environmental dynamics – which, as we have seen, is also a crucial component of active inference models – but they need not. Active inference internalizes everything, which is faithful to its first principles but leaves comparatively little room for the environment, and for the agent’s response to it, as explanatory variables in their own right. An agent facing a volatile world need not build a rich generative model of that volatility; it may instead rely on a rather simple heuristic that performs nearly as well at a fraction of the cost. Some animals plausibly do the former and others the latter, and the same animal may do either depending on the demands of the task. The framework as presented, however, has no natural place for the agent that largely does not model. This becomes more relevant once one takes into account the ubiquity of perceptual multistability across sensory modalities and across a diverse range of cognitive functions and dysfunctions, including psychiatric conditions in which the dynamics of switching are systematically altered [26]. A phenomenon of such reach calls for a fundamental computational treatment in which both the agent and its environment are allowed to vary.

## A reinforcement learning perspective

An alternative approach to perceptual multistability that also stems from the adaptive nature of human and animal behavior is reinforcement learning [RL; 27–29]. It explains perceptual switches on grounds similar to those discussed by Whyte et al. [1], as internal decisions responding to value and to value-related information [12, 15], but offers a fuller body of computational treatments that bear on the caveat above. The active inference models discussed by Whyte et al. [1] are model-based by design, whereas RL encompasses a broader class of approaches, from model-free control through to fully model-based planning [28]. This breadth matters because different species have distinct sensory-motor constraints, cognitive capacities, and environments, which limit the strategies available to them for adaptive behavior; indeed, recent cross-species work suggests that the degree of reliance on an internal model is itself one of the dimensions along which species differ [30]. With RL models one can incorporate a hierarchy of complexities both at the level of the agent (from simple heuristics, through Markov decision processes and their partially observable extensions, to active inference as one member of the family) and, independently, at the level of the environment. Model comparison across this two-dimensional space is what a systematic cross-species study of a phenomenon such as perceptual multistability requires.

## Perceptual switching as internal foraging

An interesting perspective that emerges from the RL approach is to conceive of perceptual switches as a form of foraging [12]. In foraging, an animal must repeatedly decide whether to continue exploiting a depleting resource, such as a food patch, or to leave in search of alternatives [31, 32]. In multistability, each percept can be treated as a “perceptual patch” with a dynamic value determined by properties of the sensory input [33]; the value of the currently dominant percept gradually decays, while the expected value of the suppressed one rises, and a switch occurs when the latter exceeds the former [15]. Leaving a perceptual patch and leaving a food patch then become, conceptually, the same decision problem. This correspondence is supported by neural data: responses in the anterior cingulate cortex preceding perceptual switches closely resemble those observed in the same structure during patch-leaving decisions in foraging tasks [24, 34].

The reinforcement learning perspective resonates with the active inference account, which also casts rivalry in terms of the exploration–exploitation dilemma [1], but it further connects to the wide range of policies that have been developed to explain foraging across species, from the marginal value theorem to fully model-based decisions [35]. That range is precisely the hierarchy of model complexity whose absence we noted above, and which rung an agent occupies is consequential. For instance, when patches replenish slowly, fixed-threshold policies such as the marginal value theorem cease to be optimal, and a complete model of environmental dynamics becomes necessary [35]. Translated to perception, the richness of an agent’s model of environmental dynamics should be legible in its switching statistics – a prediction that can be tested across species.

Whyte et al. [1] classify value-based accounts of this kind among “related approaches based upon reinforcement learning”, which may, in principle, be formally equivalent to active inference. We do not disagree that equivalences can be constructed within a given task. The more substantive question, however, is whether epistemic value and perceptual value lead to different predictions about which agents, in which environments, switch in which ways; here we suspect that the two framings will come apart, most visibly across species. The foraging perspective also offers a novel angle for active inference models themselves, suggesting how they might approach phenomena such as perceptual switching – and the balance between exploration and exploitation that underlies it – more precisely.

## Concluding remarks

Minimal theories earn their keep by being tractable, and Whyte et al. [1] have built one that deserves to be taken seriously. Our suggestion is that the way to make such a theory richer, while keeping it minimal, is to let ecological and evolutionary incentives carry some of the explanatory load that is currently borne by hand-specified model structure. Future minimal frameworks for higher cognitive functions can leverage these incentives to become richer yet remain simple. A theory that explains not only how a perceptual switch is computed, but why switching exists at all and why its tempo differs across the animal kingdom, would be a substantial addition to the minimal theory proposed by Whyte et al. [1].

## References

**[1]** Whyte et al. “On the Minimal Theory of Consciousness Implicit in Active Inference”. Physics of Life Reviews 56 (2026), pp. 4–28. ISSN: 1571-0645. DOI: <https://doi.org/10.1016/j.plrev.2025.11.002>.

**[2]** Leopold and Logothetis. “Multistable Phenomena: Changing Views in Perception”. Trends in cognitive sciences 3.7 (1999), pp. 254–264. ISSN: 1879-307X (Electronic) 1364-6613 (Linking). DOI: <https://doi.org/10.1016/S1364-6613(99)01332-7>.

**[3]** Brascamp et al. “Multistable Perception and the Role of the Frontoparietal Cortex in Perceptual Inference”. Annual review of psychology 69 (2018), pp. 77–103.

**[4]** Seth and Bayne. “Theories of Consciousness”. Nature Reviews Neuroscience (2022), pp. 1–14. ISSN: 1471-0048. DOI: <https://doi.org/10.1038/s41583-022-00587-4>.

**[5]** Blake and Logothetis. “Visual Competition”. Nat. Rev. Neurosci. 3.1 (2002), pp. 13–21. ISSN: 1471-003X (Print) 1471-003X (Linking). DOI: <https://doi.org/10.1038/nrn701>.

**[6]** Kapoor et al. “Decoding Internally Generated Transitions of Conscious Contents in the Prefrontal Cortex without Subjective Reports”. Nature Communications 13.1 (2022), p. 1535. ISSN: 2041-1723. DOI: <https://doi.org/10.1038/s41467-022-28897-2>.

**[7]** Dwarakanath et al. “Bistability of Prefrontal States Gates Access to Consciousness”. Neuron (2023). ISSN: 0896-6273. DOI: <https://doi.org/10.1016/j.neuron.2023.02.027>.

**[8]** Safavi et al. “Is the Frontal Lobe Involved in Conscious Perception?” Front. Psychol. 5 (2014). ISSN: 1664-1078. DOI: <https://doi.org/10.3389/fpsyg.2014.01063>.

**[9]** Zou, He, and Zhang. “Binocular Rivalry from Invisible Patterns”. Proc Natl Acad Sci U S A 113.30 (2016), pp. 8408–13. ISSN: 1091-6490 (Electronic) 0027-8424 (Linking). DOI: <https://doi.org/10.1073/pnas.1604816113>.

**[10]** He. “Towards a Pluralistic Neurobiological Understanding of Consciousness”. Trends in Cognitive Sciences (2023). ISSN: 1364-6613. DOI: <https://doi.org/10.1016/j.tics.2023.02.001>.

**[11]** Wang. “Theory of the Multiregional Neocortex: Large-Scale Neural Dynamics and Distributed Cognition”. Annual Review of Neuroscience 45.1 (2022), pp. 533–560. ISSN: 0147-006X, 1545-4126. DOI: <https://doi.org/10.1146/annurev-neuro-110920-035434>.

**[12]** Safavi and Dayan. “Multistability, Perceptual Value, and Internal Foraging”. Neuron (2022). ISSN: 0896-6273. DOI: <https://doi.org/10.1016/j.neuron.2022.07.024>.

**[13]** Hesse et al. “Rapid alternation of conscious and suppressed stimulus representations in the primate brain”. bioRxiv (2026), pp. 2026–10.

**[14]** Hesse and Tsao. “A New No-Report Paradigm Reveals That Face Cells Encode Both Consciously Perceived and Suppressed Stimuli”. eLife 9 (2020). Ed. by Meng, e58360. ISSN: 2050-084X. DOI: <https://doi.org/10.7554/eLife.58360>.

**[15]** Safavi and Dayan. “A Decision-Theoretic Model of Multistability: Perceptual Switches as Internal Actions” (2024). DOI: <https://doi.org/10.1101/2024.12.06.627286>.

**[16]** Haarlem et al. “Pace of Ecology Drives the Tempo of Visual Perception across the Animal Kingdom”. Nature Ecology & Evolution 10.4 (2026), pp. 712–720. ISSN: 2397-334X. DOI: <https://doi.org/10.1038/s41559-026-02994-7>.

**[17]** Cisek. “Resynthesizing Behavior through Phylogenetic Refinement”. Attention, Perception, & Psychophysics 81.7 (2019), pp. 2265–2287. ISSN: 1943-393X. DOI: <https://doi.org/10.3758/s13414-019-01760-1>.

**[18]** Singhal, Birch, and Seth. “Timescapes of non-human experience”. Trends in Cognitive Sciences (2026).

**[19]** Carter et al. “Perceptual Rivalry across Animal Species”. Journal of Comparative Neurology 528.17 (2020), pp. 3123– 3133.

**[20]** Sun et al. “Neural Signatures of Dynamic Stimulus Selection in Drosophila”. Nature Neuroscience 20.8 (2017), pp. 1104– 1113. ISSN: 1546-1726. DOI: <https://doi.org/10.1038/nn.4581>.

**[21]** Fernandes et al. “Neural Circuitry for Stimulus Selection in the Zebrafish Visual System”. Neuron (2021). DOI: <https://doi.org/10.1016/j.neuron.2020.12.002>.

**[22]** Bogatova, Smirnakis, and Palagina. Tug-of-Peace: Visual Rivalry and Atypical Visual Motion Processing in MECP2 Duplication Syndrome of Autism. 2023. DOI: <https://doi.org/10.1101/2022.09.23.509144>.

**[23]** Drew et al. “Binocular Rivalry: Evaluating the Role of Theta Power as a Neural Index of Conflict”. European Journal of Neuroscience 63.1 (2026), e70372. ISSN: 1460-9568. DOI: <https://doi.org/10.1111/ejn.70372>.

**[24]** Gelbard-Sagiv et al. “Human Single Neuron Activity Precedes Emergence of Conscious Perception”. Nat. Commun. 9.1 (2018), p. 2057. ISSN: 2041-1723. DOI: <https://doi.org/10.1038/s41467-018-03749-0>.

**[25]** Knudsen. “Neural Circuits That Mediate Selective Attention: A Comparative Perspective”. Trends in Neurosciences 41.11 (2018), pp. 789–805. ISSN: 0166-2236. DOI: <https://doi.org/10.1016/j.tins.2018.06.006>.

**[26]** Safavi et al. “Perceptual Multistability: A Multifaceted Window into Brain Dysfunctions”. Trends in Cognitive Sciences (2026). ISSN: 1364-6613. DOI: <https://doi.org/10.1016/j.tics.2026.02.008>.

**[27]** Sutton and Barto. Reinforcement Learning: An Introduction. Second edition. Adaptive Computation and Machine Learning Series. Cambridge, Massachusetts: The MIT Press, 2018. ISBN: 978-0-262-03924-6.

**[28]** Dayan and Daw. “Decision Theory, Reinforcement Learning, and the Brain”. Cognitive, Affective, & Behavioral Neuroscience 8.4 (2008), pp. 429–453. ISSN: 1530-7026, 1531-135X. DOI: <https://doi.org/10.3758/CABN.8.4.429>.

**[29]** Neftci and Averbeck. “Reinforcement Learning in Artificial and Biological Systems”. Nature Machine Intelligence 1.3 (2019), pp. 133–143. ISSN: 2522-5839. DOI: <https://doi.org/10.1038/s42256-019-0025-4>.

**[30]** Menichini et al. “Different Learning Algorithms Achieve Shared Optimal Outcomes in Humans, Rats, and Mice” (2025). DOI: <https://doi.org/10.1101/2023.01.30.526119>.

**[31]** Mobbs et al. “Foraging for Foundations in Decision Neuroscience: Insights from Ethology”. Nature Reviews Neuroscience 19.7 (2018), pp. 419–427. ISSN: 1471-0048. DOI: <https://doi.org/10.1038/s41583-018-0010-7>.

**[32]** Grima et al. “Foraging as an Ethological Framework for Neuroscience”. Trends in Neurosciences (2025). ISSN: 0166-2236. DOI: <https://doi.org/10.1016/j.tins.2025.08.006>.

**[33]** Brielmann and Dayan. “A Computational Model of Aesthetic Value”. Psychological Review (2022), No Pagination Specified–No Pagination Specified. ISSN: 1939-1471. DOI: <https://doi.org/10.1037/rev0000337>.

**[34]** Hayden, Pearson, and Platt. “Neuronal Basis of Sequential Foraging Decisions in a Patchy Environment”. Nature Neuroscience 14.7 (2011), pp. 933–939. ISSN: 1546-1726. DOI: <https://doi.org/10.1038/nn.2856>.

**[35]** Zeraati et al. “Optimal foraging by learning the world model”. Proceedings of the Conference on Cognitive Computational Neuroscience (CCN). Cognitive Computational Neuroscience (CCN). 2025.
