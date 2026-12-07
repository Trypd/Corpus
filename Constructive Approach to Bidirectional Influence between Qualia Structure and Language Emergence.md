# **Constructive Approach to Bidirectional Influence between Qualia Structure and Language Emergence** 

**Tadahiro Taniguchi**<sup>1</sup><sup>_,_2</sup><sup>_∗_</sup> **, Masafumi Oizumi**<sup>3</sup> **, Noburo Saji**<sup>4</sup> **, Takato Horii**<sup>5</sup> **and Naotsugu Tsuchiya**<sup>6</sup> 

- 1 _Graduate School of Informatics, Kyoto University, Kyoto, Japan_ 

- 2 _Research Organization of Science and Technology, Ritsumeikan University, Kyoto, Japan_ 

- 3 _Graduate School of Arts and Sciences, The University of Tokyo, Tokyo, Japan_ 

- 4 _Faculty of Human Science, Waseda University, Tokorozawa, Japan_ 

- 5 _Graduate School of Engineering Science, Osaka University, Osaka_ 

- 6 _School of Psychological Sciences, Monash University, Melbourne, Australia_ 

- 7 _Center for Information and Neural Networks (CiNet), National Institute of Information and Communications Technology (NICT), Suita-shi, Osaka, Japan_ 

- 8 _Laboratory of Qualia Structure, ATR Computational Neuroscience Laboratories, Soraku-gun, Kyoto, Japan._ 

Correspondence*: 

Tadahiro Taniguchi taniguchi@i.kyoto-u.ac.jp 

### **ABSTRACT** 

This perspective paper explores the bidirectional influence between language emergence and the relational structure of subjective experiences, termed qualia structure, and lays out a constructive approach to the intricate dependency between the two. We hypothesize that the emergence of languages with distributional semantics (e.g., syntactic-semantic structures) is linked to the coordination of internal representations shaped by experience, potentially facilitating more structured language through reciprocal influence. This hypothesized mutual dependency connects to recent advancements in AI and symbol emergence robotics, and is explored within this paper through theoretical frameworks such as the collective predictive coding. Computational studies show that neural network-based language models form systematically structured internal representations, and multimodal language models can share representations between language and perceptual information. This perspective suggests that language emergence serves not only as a mechanism creating a communication tool but also as a mechanism for allowing people to realize shared understanding of qualitative experiences. The paper discusses the implications of this bidirectional influence in the context of consciousness studies, linguistics, and cognitive science, and outlines future constructive research directions to further explore this dynamic relationship between language emergence and qualia structure. 

**Keywords: qualia structure, symbol emergence, large language model, representation learning, emergent systems, consciousness** 

## **1 INTRODUCTION** 

The relationship between language and qualia—qualitative aspects of consciousness—is an intriguing research topic (Winawer et al., 2007; Zlatev, 2008). One of the closest contacts between the two fields has been the issue of the dependency of perception on language as studied in developmental psychology and 

**1** 

cross-linguistic studies. For example, the Sapir-Whorf hypothesis (Deutscher, 2010)—which posits that the structure of a language can influence its speakers’ patterns of thought and perception—has been tested in these contexts, providing a conceptual bridge between the two domains. 

This paper considers a related, yet distinct issue: bidirectional influence between language emergence and qualia structure (Kawakita et al., 2025; Tsuchiya, 2024; Kleiner, 2024; Tsuchiya and Saigo, 2021; Lyre, 2022; Tallon-Baudry, 2022; Malach, 2021; Fink et al., 2021). Relationships between different qualia, such as the quale of red being closer to pink than to blue, define what we term a qualia structure. This notion has roots in the classic inverted-spectrum debate, where structural similarity within a quality space was taken to underpin phenomenal character (Shoemaker, 1982; White, 1985). Recent computational work—including our own—builds on this idea by quantifying such structural relations with data-driven metrics (Kawakita et al., 2023). Computational focus in this paper is mainly motivated by findings in artificial intelligence (AI) and symbol emergence in robotics (Mikolov et al., 2013b; Huh et al., 2024; Taniguchi et al., 2016, 2019). Neural network-based language models are known to form internal representations that hold structural relationships. Also, multimodal language models form internal representations shared by language and perceptual information. Artificial cognitive systems develop internal representations<sup>1</sup> through a dual process: bottom-up integration of sensory-motor information and top-down incorporation of linguistic knowledge, resulting in multimodal internal representations. Language, by imposing structure on these representations, may significantly influence how sensory-motor information is organized internally. For humans, sharing language may lead to structurally similar qualia structures across individuals. Thus, language serves not just as a communication tool, but as an aligning force for subjective experiences. Harmonization of sensory-motor and linguistic information into internal representations fundamentally shapes our perception, interpretation, and interaction with the world, underscoring the profound influence of language on human cognition and conscious experience, while language itself emerges in human society on the basis of our physical and social interactions, i.e., language emergence. Although the exact relationship between qualia and neural activity in the brain (i.e., internal representations) has not yet been elucidated, in this paper we assume that the relational structure of neural activity would correlate with the relational structure of qualia. For the specific purpose of exploring language-structure interactions via the constructive approach outlined here, we proceed under the working assumption that modifications to the relational structure of internal representations, as manipulated or observed in our models, can serve as indicators of potential modifications to the corresponding qualia structure. We acknowledge, however, that the precise mapping between representational structure and qualia structure is known to be complex and likely indirect.<sup>2</sup> 

We use qualia in the broad sense proposed by (Chalmers, 2002): the subjective “what-it-is-like” character of conscious states—for example, what it is like to see green or to feel a toothache. This definition carries no commitment to claims about qualia being intrinsically private or ineffable. Because our goal is to analyse how such experiential qualities are organized rather than to address the metaphysical “hard problem,” we retain the concise term qualia instead of longer equivalents such as quality of experience. 

> 1 In this paper, “internal representations” simply refer to neural activation patterns in natural and artificial neural networks. Note that the usage of the term “internal representations” does not imply that the authors hold computationalism as in classical symbolic AI (Newell, 1980). 

> 2 Indeed, the actual relationship between the structure of internal representations and qualia structure is highly complex, rather than a simple one-to-one mapping assumed here as a working hypothesis. Evidence from various domains, including recovery processes in neurorehabilitation (Stefaniak and Fink, 2011), phenomena like anosognosia for visual deficits (Michel et al., 2024), and studies on the neural correlates of perception (Pollen, 1999), suggests that significant changes in neural states or representations do not always entail straightforward changes in subjective experience. Such complexities may potentially be understood through concepts like neural plasticity and degeneracy (i.e., the ability of structurally different neural systems to yield the same output or function) (Tononi and Edelman, 1998; Price and Friston, 2002). A detailed analysis of this intricate neural-phenomenal mapping problem is beyond the scope of the present paper, which focuses specifically on the interplay between emergent language and qualia structure. 

**2** 

We refer to the relational pattern formed by these experiential qualities as a qualia structure. This notion corresponds to what others call a quality-space structure, but we adopt “structure” because it is both briefer and, mathematically, more general, allowing for richer relational descriptions beyond simple metric spaces (Kleiner (2024); see also Lee and Fink (2023)). While the present paper does not attempt to resolve the hard problem, we assume—following Kawakita et al. (2025)—that certain phenomenal properties can be empirically investigated by focusing on the relationships among qualia. 

In psychological studies, language is considered to exert some top-down influence on perceptual internal representations. It is natural to assume that speakers of the same language will share a similar structure of internal representations to some degree, despite the private nature of their subjective perceptual experiences (i.e., the fact that one cannot directly access or experience another person’s sensations, thoughts, or qualia). However, notably, as a famous philosophical riddle of “inverted qualia” implies, structural relationships between language and qualia are not straightforward. Given a set of the same external stimuli, qualia for the corresponding stimuli can be consistently labeled and communicated with each other even if qualia are inverted between two persons. Thus, structural equivalence at the level of language does not guarantee that of qualia structure. 

Meanwhile, linguistic communication faces similar challenges in sharing meanings. Consider that the meanings of two words are swapped between the two persons, yet they do not notice it. This is a rather likely scenario. While the mechanisms underlying mutual understanding through language are complex and debated (involving factors such as triangulation, which relies on joint attention towards external referents, and pragmatic inference (e.g., Davidson, 1984; Grice, 1989)), there is also an intuition that some alignment occurs at the level of internal representations linked to subjective experience. This paper does not offer a complete theory of understanding, but instead focuses on exploring this potential alignment, specifically how the structure of emergent language might influence the structure of internal representations. We suggest that a constructive approach, using data-driven computational models (like the collective predictive coding framework and Metropolis-Hastings naming games discussed later, which explicitly incorporate joint attention), provides a promising alternative to purely speculative methods for investigating these underlying alignment mechanisms. 

This challenge of grounding shared meaning is related to the symbol grounding problem in cognitive science and AI (Harnad, 1990). This implies that there are underlying mechanisms in our brains, the world, and society that enable the emergence of communication and symbol systems that share coordinated internal representations and sign usage. Note that “emergence” in the context of language or symbol emergence, as discussed here, refers to weak emergence, where higher-level patterns arise from lower-level interactions but supervenience is maintained (e.g., Bedau (1997)). Research in this field investigates both how linguistic properties (such as structure, usage, and meaning) form through interactions among agents and, reciprocally, how these emergent systems subsequently influence agents’ perception and behavior (e.g., Steels (2005); Taniguchi et al. (2016)). Investigating the mutual dependency between language emergence and qualia structure alignment, therefore, may shed an interesting light to address an age-old problem in the study of consciousness. 

To study the formation and alignment of qualia structure and its dependency to language, we think that taking constructive approaches is promising. The constructive approach, which is often employed in complex systems, neuroscience, and cognitive science, is a methodology that focuses on building and analyzing artificial systems to understand how the target system works (Pfeifer and Scheier, 2001; Asada et al., 2001; Taniguchi et al., 2016). By building artificial systems that simulate cognitive processes, we can observe how internal representations emerge and evolve. These representations can then be analyzed in the 

**3** 



<!-- Start of picture text -->
Language Language Language<br>Bottom-up Top-down<br>organization constraint<br>Environment Environment Environment<br>(a) Upward organization (b) Downward constraint (c) Bidirectional influence<br><!-- End of picture text -->

**Figure 1.** Schematic diagrams illustrating bidirectional influence between language and internal representational structure. (a) Upward organization: Internal representational structure, formed through perceptual experience of the environment, influences language emergence. (b) Downward constraint: Language structure affects the structure of internal representations. (c) Bidirectional influence: Mutual interaction combining upward organization and downward constraint. Note: Each brain depicted internally forms and possesses a representational structure (illustrated schematically). The existence of multiple agents (i.e., multiple brains) is crucial for the actual bottom-up organization of language, although we describe a single brain for each panel to avoid complicating the figure. 

model. Critically, the constructive approach allows us to explore the potential causal mechanisms behind the formation of qualia structures in a controlled, observable environment. It provides a way to bridge the gap between abstract philosophical concepts and concrete, implementable models, potentially offering new insights into the nature of subjective experience and its structural properties. 

As such, this paper introduces a constructive approach and explains how this approach can address the issue of bidirectional influence between qualia structure formation and language emergence (see Section 2). Bidirectional influence in the context of emergent and complex systems refers to the idea that causality in such systems is not unidirectional, but instead involves mutual influences between different levels or components of the system (Kalantari et al., 2020; Polanyi, 1966; Maturana and Varela, 1980). This means that while lower-level components (e.g., individual agents or parts of the system) can form higher-level patterns or orders to emerge (upward organization), the emergent higher-level properties or structures can, in turn, influence or constrain the behavior of the lower-level components (downward constraint). 

In studies on language emergence and symbol emergence in robotics, it is considered that language is formed in society on the basis of human perceptual experiences in a bottom-up manner (Steels, 2005; Lazaridou and Baroni, 2020; Taniguchi et al., 2016, 2019). At the same time, the formed language gives top-down constraints to people’s perception and actions. This kind of bidirectional influence is introduced in the holistic view of language emergence, called symbol emergence systems (Taniguchi et al., 2016, 2019). With this view, a series of constructive studies on symbol emergence in robotics have been conducted. Recently, Taniguchi (2024) proposed an idea called collective predictive coding (CPC) and provided a computational and theoretical relationship between cognitive systems modeled by predictive coding and the free-energy principle, and symbol or language emergence, explicitly modeling the bidirectional influence in language emergence mathematically. Extending this view, this paper is the first to discuss the intersection of bidirectional influence in language emergence and qualia structure. 

**4** 

The rest of the paper is organized as follows. Section 2 discusses the emergence of language and qualia structure, introducing the concept of bidirectional influence and CPC. It also explores psychological perspectives on language and perception, and introduces a hierarchy of qualia levels. Section 3 explores the constructive approach to the mutual influence between qualia structure and language emergence, examining representational alignment and structural influences both within individuals and between people. It also discusses the constructive approach to investigating this relationship, including recent developments in neural network models and representational similarity analysis. Section 4 presents a discussion and concludes this paper. 

## **2 EMERGENCE OF LANGUAGE AND QUALIA STRUCTURE** 

### **2.1 Bidirectional influence between qualia and language** 

Qualia affects language and vice versa. Considering the phenomena of language (or symbol) emergence, (internal) representation learning, and (grounded) language acquisition, this can be regarded as bidirectional influence. This section summarizes the perspectives on the bidirectional influence between qualia and language following the diagram shown in Figure 1. 

First, Figure 1 (a) shows the upward organization. We should not forget that language systems evolve on top of our brains through human biological and cultural adaptation to the environment (Deacon, 1998; Christiansen and Chater, 2023; Kirby and Hurford, 2002; Steels, 2005). We employ language as a means of adapting to our environment, enabling us to engage in the physical and social interactions necessary for thriving in our environment. From a developmental perspective, Piaget conventionally introduced the idea of a schema system that is structurally formed through physical interactions with an infant’s environment using sensory-motor systems (Flavell, 2011). He described how cognitive systems dynamically develop their structure through interaction. In the context of AI and cognitive robotics, this process is represented by representation learning (or world model learning (Friston et al., 2021)). On such a basis, language emerges within a society based on cognitive systems (Taniguchi et al., 2019; Taniguchi, 2024). Through representation learning, agents learn internal representations that model the world’s structure from multimodal perceptual information. As a result, the structure of these learned internal representations may come to reflect the structure of the world to a certain extent<sup>3</sup> . 

Considering that language emerges on the basis of internal representations reflecting individuals’ experienced worlds, the structure of language, which is encoded as distributional semantics, may collectively reflect the structure inherent in the internal representations formed by the participating individuals through their diverse experiences as well (Huh et al., 2024; Taniguchi, 2024; Taniguchi et al., 2024). This is the upward organization between qualia and language. This topic is related to the emergence of language and symbol systems. Note that language (or symbol) emergence is not just in a single brain, but is achieved through the interaction between many brains via communication using language (see Figure 2 and the caption of Figure 1). 

Second, Figure 1 (b) shows the downward constraint. This has been a long-standing topic regarding the effect of language on thoughts and perceptions (see Section 2.2). Evidence from the field of natural language processing shows that distributional semantics can reconstruct structural relationships between concepts (see Section 3.3) (e.g., Mikolov et al. (2013b)). There is a substantial body of psycholinguistic research 

> 3 Note that, as qualia are subjective experiences, their structure does not necessarily reflect the structure of the objective world. Qualia structures can accommodate phenomena such as dreams, hallucinations, and other non-veridical experiences. For a more detailed discussion on this topic, please see Prakash et al. (2020). 

**5** 

investigating the influence of language on perception. For example, Winawer et al. (2007) demonstrated that Russian speakers, who lexically distinguish between light blue and dark blue, were faster at performing perceptual discrimination tasks involving these two shades than English speakers, whose language does not make this lexical distinction. Furthermore, (Thierry et al., 2009) employed event-related potentials (ERPs) to examine the temporal dynamics of such language-related perceptual differences following stimulus presentation. Their findings revealed that these effects emerged as early as 100 ms post-stimulus, a time window associated with activity in the primary and secondary visual cortices. These results suggest that early stages of color perception can be modulated by one’s native language. Furthermore, recent studies have argued that since closely related non-human primates do not exhibit human-like color categories, the emergence of consensus-based color categories in humans likely depends on language (e.g., Garside et al. (2025)). These findings suggest that language play a significant role in shaping human perceptual categorization. Furthermore, distributional semantics argues that a word’s meaning can be determined by analyzing its statistical distribution and co-occurrence patterns with other words in large text corpora. Large language models (LLMs) exploit the nature of distributional semantics. However, while distributional semantics derived from linguistic co-occurrence is well-studied in NLP, how this language structure interacts with representations derived from perceptual experience, and how this interplay influences the overall representational structure relevant to qualia, remains insufficiently explored — particularly from a constructive modeling perspective aimed at understanding the formation of qualia structure. 

Third, Figure 1 (c) shows the bidirectional influence. The bidirectional influence is the combination of upward and downward constraint. This kind of dynamic systems view of language and internal representation has been referred to as _symbol emergence systems_ (Taniguchi et al., 2016, 2019). Even if one argues that language has a dominant effect on internal representations, language itself emerges in human society based on multimodal sensory-motor perceptual experiences and social interactions. This is a discussion of language and symbol emergence on embodied cognitive systems. Therefore, an important question to ask regarding the bidirectional influence is how humans could form a language that involves a structure capable of exerting such influence on qualia structure. 

If we stand at the viewpoint of bidirectional influence, we consider that both qualia structure and language are dynamically evolving. They change through ongoing reciprocal influence. So, what is the source of information for organizing structures of language and qualia? We hypothesize that one of the essential sources for both language and qualia structures is our embodied multimodal experience of the world. 

### **2.2 Psychological perspectives** 

How has psychology addressed the issue of bidirectional influence between language and perception? Specifically, what is known about the causal effects of language on perception, and what role does perceptual experience play in shaping the structure of language? 

The first question, often associated with the so-called Sapir-Whorf hypothesis, has attracted significant attention from psychologists, linguists, and anthropologists. Empirical studies have approached this issue with two main questions in mind: how speakers of different languages perceive the world (e.g., Berlin and Kay (1969)) and how children’s perception of the world changes as they acquire their native languages (e.g., Roberson et al. (2004)). Research to date has revealed two key findings: 1) biologically based perceptual experience forms the foundation for language acquisition, and 2) individual languages exert a powerful influence on the perceptual experiences of speakers. A well-known traditional example of the first is the study in the domain of color. Linguistic and anthropological studies have reported that many languages share a part of color lexicon, suggesting the existence of a universal perceptual basis in human 

**6** 

beings (Berlin and Kay (1969); Regier et al. (2005)). Moreover, developmental studies have demonstrated that even pre-linguistic infants perceive such colors categorically (Yang et al. (2016)). Moriguchi et al. (2025) examined how children and adults in Japan and China judge the relationships among multiple colors using a similarity judgment task. Remarkably, the results revealed no substantial differences in the structure of color similarity across cultures or age groups. These findings, we believe, further suggest the existence of universal aspects of color categorization. The second point has sparked more intense debate. While many earlier studies reported that the influence of language on perception is limited to experimental tasks where language can be implicitly engaged (e.g., Winawer et al. (2007); Roberson et al. (2000); Davidoff et al. (1999); Gilbert et al. (2006) ), more recent studies increasingly show that language effects manifest even in purely non-linguistic contexts (e.g.,Thierry et al. (2009)). Thus, the current focus of psychological research is not whether language affects perception (i.e., the issue originally asked in the Sapir-Whorf hypothesis), but rather in what task contexts and to what extent language influences perception (Imai et al., 2016). However, current evidence, considered across all cognitive and perceptual domains, has not reached convergence. It is possible that the degrees of these influences are highly dependent on various factors that are currently unknown. 

The second question—how perceptual experience influences language structure—has been primarily explored by linguists. Cognitive linguists, in particular, have long examined how the structure of language is influenced by perceptual experience, aiming to uncover how the abstract meanings and grammatical structures are grounded in our bodies (e.g., Lakoff (1987)). However, most researchers in this area employ descriptive approach, making it challenging to provide empirical evidence on this motivational issue. Especially the descriptive approach cannot establish a causal link between factors, which a constructive approach can complement. Thus, a new approach is needed to address the relationships between language and perception, whether considering upward or downward influence. 

### **2.3 Collective Predictive Coding and the Bidirectional Influence** 

Bidirectional influence is, generally, a characteristic feature of emergent systems<sup>4</sup> . Taniguchi et al. (2016, 2019) put forward the view that symbolic communication, including language, is an emergent function that is based on this type of emergent system. Specifically, they call the system a _symbol emergence system_ . The collective predictive coding (CPC) hypothesis posits that language emerges through CPC (Taniguchi, 2024). Figures 2 and 3 show the diagram and probabilistic graphical model (PGM) representation of the CPC, respectively. Throughout the paper, in the CPC, _w_ , _z_ and _o_ represent language, internal representations, and (perceptual) observations, respectively, following the convention of the original and related papers. This idea extends the concept of predictive coding (Hohwy, 2013) from the individual cognitive system level to the collective (social) systems level, and provides a viewpoint to formalize the symbol (language) emergence as a decentralized Bayesian inference (Hagiwara et al., 2019; Taniguchi et al., 2023b). In other words, language as a distribution of sentences is sampled from the posterior distribution of latent variables given agents’ distributed observations. This idea is closely related to the free-energy principle and world models (Friston, 2019; Parr et al., 2022; Friston et al., 2021; Taniguchi et al., 2023a). 

This paper extends the idea of CPC to the structural level and lays out future directions for the constructive study of qualia structure. Specifically, we aim to clarify the mutual influence between the latent syntacticsemantic structure of language, i.e., distributional semantics, and the structure of perceptual internal 

> 4 Emergent systems are complex systems that have emergent properties. Orders or structures that emerge in a bottom-up manner at the higher hierarchical level give top-down constraints onto the agents who interact with each other. This bidirectional influence brings about emergent functions to the system. 

**7** 



<!-- Start of picture text -->
Collective predictive coding<br>Interpretation Action<br>Internal representations<br>Utterance Perception<br>(World models)<br>Language Environment<br>(Emergent symbol system) (World)<br>Symbol emergence<br><!-- End of picture text -->

**Figure 2.** Shematic diagram of collective predictive coding. 



<!-- Start of picture text -->
Downward constraint<br>Generation  Generation<br>as language understanding as predictive processing<br>𝑤 𝑧 � 𝑜 �<br>Language Internal representations Observations<br>Inference  Inference<br>via language game via representation learning<br>Upward organization<br><!-- End of picture text -->

**Figure 3.** Probabilistic graphical model representing the CPC and bidirectional influence involved in symbol emergence systems. 

representations (Figure 4). Additionally, we suggest that the structures of internal representations of agents are influenced and becoming similar when mediated by language (Figure 4). 

The CPC in the simplest case can be described mathematically as follows: 



<!-- Start of picture text -->
Generative model: p � {o k }k, {z k }k, w � =  p ( w ) � p � o k | z k � p � z k | w � (1)<br>k<br><!-- End of picture text -->



<!-- Start of picture text -->
Inference model: q � w, {z k }k | {o k }k � =  q � w | {z k }k �� q � z k | o k � (2)<br>k<br><!-- End of picture text -->

**8** 

Here, _o_<sup>_k_</sup> represents the perceptual observation of the _k_ -th agent, _z_<sup>_k_</sup> is their corresponding internal representation (a latent variable), and _w_ is a latent variable representing the shared language (e.g., a word or sentence). The notation _{·}k_ denotes the set of variables for all agents _k_ in the group. 

Equation 1 describes the assumed generative process: it posits that the shared language ( _w_ ) influences each agent’s internal representation ( _z_<sup>_k_</sup> ) (cf. downward constraint), which in turn is used to predict that agent’s perceptual observation ( _o_<sup>_k_</sup> ). The term _p_ ( _w_ ) represents the prior probability of the language itself. 

Equation 2 describes the corresponding inference process (often approximated using variational inference, hence the notation _q_ ( _·_ ) instead of _p_ ( _·_ )): it models how agents might estimate the shared language ( _w_ ) and their own internal representations ( _z_<sup>_k_</sup> ) given their observations ( _{o_<sup>_k_</sup> _}k_ ). This inference is decomposed into two parts: first, each agent _k_ infers their own internal representation _z_<sup>_k_</sup> from their observation _o_<sup>_k_</sup> (i.e., perceptual representation learning, _q_ ( _z_<sup>_k_</sup> _|o_<sup>_k_</sup> )). Second, the shared language _w_ is inferred based on the collection of all agents’ internal representations _{z_<sup>_k_</sup> _}k_ (i.e., upward organization, _q_ ( _w|{z_<sup>_k_</sup> _}k_ )), which, as noted below, is assumed to be achievable through communicative interactions like language games. 

Here, _p_ ( _·_ ) and _q_ ( _·_ ) are assumed to be true probability density functions and approximate posterior probability density functions, respectively, following the conventional notation of variational inference. Here, the inference of _q_ � _z_<sup>_k_</sup> _| o_<sup>_k_�</sup> corresponds to representation learning by the _k_ -th agent, and the inference of _q_ � _w | {z_<sup>_k_</sup> _}k_ � is assumed to be achieved through a language game, e.g., naming game, within a group (Taniguchi et al., 2023b; Hoang et al., 2024; Inukai et al., 2023). As a whole, symbol emergence by a group is performed to estimate _q_ � _w, {z_<sup>_k_</sup> _}k | {o_<sup>_k_</sup> _}k_ � in a decentralized manner. 

We extend the idea of bidirectional influence in symbol emergence systems from the structural viewpoint. The bidirectional influence in symbol emergence systems can be described as follows (Figure 1): 

**Downward constraint** : Language shared within a society gives top-down constraints to our internal representations via distributional semantics as a prior distribution. Computational studies suggest that distributional semantics embedded in language facilitate agents to form internal representations with a certain structure (e.g., (Mikolov et al., 2013b)). This may lead to the structural alignment of agents’ internal representations in the computational agent models. Moreover, such internal representations give top-down constraints to how the agent interprets sensory-motor information via predictive processing. 

**Upward organization** : Language itself is formed through language games while the meaning of each word and sentence is drifting or adapting in an evolutionary manner through time. The distribution of language is affected by agents’ internal representation systems, allowing them to communicate with each other. Assuming the CPC hypothesis, the language _w_ is formed through language games, and the games play a role of decentralized Bayesian inference. As a result, the language _w_ becomes a representation of the agents’ internal representations _{z_<sup>_k_</sup> _}k_ in terms of representation learning. This means language encodes the structure of internal representations in a collective manner. One influential framework for understanding the structure of such internal representations and concepts, particularly their grounding in perception and relation to language, is Gardenfors’ theory of Conceptual Spaces (G¨ ardenfors, 2000). Also, the internal¨ representation system _z_<sup>_k_</sup> of the _k_ -th agent reflects the structure of sensory-motor information of the _k_ -th agent’s perceptual world. If the structures embedded in each agent’s sensory-motor information _{o_<sup>_k_</sup> _}k_ are structurally similar, this may cause the structure of agents’ internal representations to be structurally similar. Additionally, it causes the variable _w_ acting as a parameter of prior distributions of _{z_<sup>_k_</sup> _}k_ to result in having distributional semantics encoding a certain type of structure shared by the distributions of _{z_<sup>_k_</sup> _}k_ . 

**9** 

We consider that studying this bidirectional influence between language and perceptual internal representations is essential to understanding qualia structure. Note that we do not take a position on either side of binary claims, such as “language is dominant in qualia structure alignment than sensorymotor experiences,” or “perceptual experience is more dominant than language.” This is because language itself emerges from, and is shaped by, the latent structure of sensory-motor experiences grounded in our embodied interactions with the world. The central theme in this paper is this bidirectional influence. 

### **2.4 Levels of visual phenomenology and language** 

The nature of the relationship between perceptual experiences and linguistic expressions varies, suggesting that the downward constraints imposed by language might differentially affect various aspects of subjective experience. While the emergence and sharing of language, potentially developed through interactive processes like language games, likely relies on and co-evolves with some form of shared representational structures enabling communication (Steels, 2005; Taniguchi et al., 2016; Taniguchi, 2024), this does not necessarily mean all aspects of experience are equally constrained. It remains plausible that more conceptual or categorized aspects of perception are significantly shaped by these linguistic constraints, whereas more basic sensory aspects might be less susceptible. Understanding this potential variation benefits from considering distinctions within subjective experience itself. 

For further discussion, let us introduce a hierarchy of visual phenomenology adapted from Haun and Tononi (2024). Table 1 describes the three-level hierarchy of visual phenomenology. Base-level visual phenomenology is expected to have less influence from the structure of language (i.e., less subjected to downward constraints from language) because it may reflect the fundamental structure of sensory input. Intermediate-level visual phenomenology might be influenced by language to some extent because categorization processes are involved. Higher-level visual phenomenology, concerning the recognition of objects, scenes, and events based on multimodal information, memory, and conceptual knowledge, is expected to be most susceptible to linguistic influence (downward constraints). This potential susceptibility could arise from factors including its greater abstractness, the cultural dependency often involved in its categorization, and the fact that it does not emerge directly from raw perceptual input. However, it is important to acknowledge the ongoing debate within philosophy concerning cognitive phenomenology -– that is, whether conceptual thought itself possesses a distinct, non-sensory phenomenal character (representing diverse views in this debate, see e.g., Smithies, 2013a,b). While our discussion touches upon 

|**Levels of visual**<br>**phenomenology**|**Definition**|**Examples**<br>l|
|---|---|---|
|High Level|- Recognition of objects and their relationships<br>within a scene - Conceptual understanding and<br>categorization of visual inputs|- A bird flying in the<br>blue<br>sky,<br>a<br>person<br>smiling, a car driving on<br>the road|
|Intermediate<br>Level|- Groupings of visual features such as colors,<br>edges, and textures - Formation of contours,<br>surfaces, and basic objects from visual features|-<br>Edges<br>of<br>a<br>table,<br>the color gradient of a<br>sunset, the texture of a<br>fabric<br>|
|Base Level|- Basic visual field composed of regions and<br>locations - Perception of spatial relations and<br>simple visual elements like points and regions|- The empty canvas<br>of visual space, spatial<br>arrangement of dots on<br>a screen|



**Table 1.** Levels of visual phenomenology and Examples based on Haun and Tononi (2024) 

**10** 

conceptually-rich phenomenology, fully engaging with the cognitive phenomenology debate is beyond the scope of this paper, which primarily focuses on the structure of perceptual (specifically visual) experience and its interaction with language. 

From the viewpoint of language understanding, we have far higher levels of internal representations, like abstract concepts. The issues of qualia about concepts are controversial within consciousness research, e.g., Kemmerer (2016); McClelland and Bayne (2016). Higher representations become more abstract. Importantly, to build abstract concepts, we need to explain them using compositional (or syntactic) language descriptions. For example, consider the question, “What is a democratic country?” Utilizing the compositional and syntactic nature of language, we can build abstract concepts within society by explaining them using sentences—compositions of words, some of which are perceptually grounded—and reaching consensus. Similarly, in the realm of qualia, lower-level qualia can influence higher-level qualia structures, while the effects of language on higher-level qualia can propagate down to perception, potentially leading to alignment across different levels of conscious experience. This is also a downward constraint that may be occurring in one’s mind at its qualia level. 

This explains the perspective on the bidirectional influence between language emergence and qualia structure alignment. Empirical evidence based on constructive studies and psychological studies is both required to clarify this point. In the following, we discuss the existing studies and future directions of this field. 

## **3 CONSTRUCTIVE APPROACH** 

### **3.1 Overview** 

In this paper, we propose to investigate the bidirectional influence between language and qualia structures based on a constructive approach. The basic research strategy is to train neural network models with certain learning mechanisms (e.g., CPC introduced in the previous sections) and to extract the internal representations of the neural network to external inputs. Then, we compare the structure of the internal representation of the trained models with the qualia structure of humans estimated by behavioral experiments. If we find a certain degree of sameness between the structure of the internal representations of the model and the qualia structure, we can say that these learning mechanisms used in the model could also be used in humans. 

The goal of this constructive approach is (1) to understand which learning mechanisms can generate the internal representations that resemble human qualia structures, (2) to understand the properties of the internal structures in more detail. In the model, by systematically manipulating the learning mechanisms and the stimuli used to train and test the model, we can pursue these questions in a way that is not possible in real experiments. We should note that the goal is not to create a “conscious AI”. Even if we create a neural network model whose internal representation mimics the human qualia structure, this does not necessarily mean that the neural network model has consciousness and that its conscious experiences are similar to those of humans. All we can say is that the structural correspondence is one of the necessary conditions, but not a sufficient condition, for a neural network model to have conscious experiences similar to those of humans. Accordingly, this paper only proposes to use neural network models as a tool to infer the mechanisms of learning. 

**11** 



<!-- Start of picture text -->
Language Language Language<br>𝑤<br>Language-induced<br>internal representations<br>internal representationsStructure of 𝑧 � representationsInternal 𝑧 �<br>Perception-induced<br>internal representations<br>Observations<br>Language-perception 𝑜 � 𝑜 �<br>structural influence Perception Perception<br>𝐴 𝐵<br>Environment<br>Generation<br>as predictive processing<br><!-- End of picture text -->

**Figure 4. Bidirectional influence between language, perception, and internal representations.** This figure illustrates how the structure of an individual’s internal representations ( _z_ ) is shaped by both bottomup processing of perceptual observations ( _o_ ) from the environment and top-down constraints from language (illustrated conceptually on the left and right sides). Simultaneously, the language emergence process shown in the center depicts how internal representations ( _z_<sup>_A_</sup> _, z_<sup>_B_</sup> ) formed by multiple agents (A, B) observing a shared environment can inform the emergence of a shared language system ( _w_ ) through communicative interaction (e.g., language games). This emergent language system ( _w_ ) then acts as a prior, imposing downward constraints that influence individual representations ( _z_<sup>_A_</sup> _, z_<sup>_B_</sup> ) and can promote their alignment across agents. 

Figure 4 illustrates the structural influence in qualia and language through a probabilistic generative model representing language emergence, following the theory of CPC. The diagram depicts the languageperception structural influence within an individual. The bidirectional arrows represent the mutual influence between two qualia structures, one inferred from language and the other from perception. These structures together form an integrated qualia structure influenced by both sources. The figure also shows the inter-personal structural influence, demonstrating how language acts as a medium for aligning internal representations, and consequently, qualia structures between individuals who share a common language system. This aspect relates to how the qualia structures of different agents might be shaped and aligned through linguistic interaction. The diagram emphasizes that the language system itself is not static but is continuously updated through ongoing communication using language, reflecting the internal representation formed through interactions with the environment. 

### **3.2 Qualia Structure and Representational Alignment** 

Comparing internal representations of humans and models has become a hot topic (see Sucholutsky et al. (2023) for a review), partly due to the recent rapid development of deep learning. In addition to the developments in machine learning, construction and public-sharing of large datasets about human behaviors 

**12** 

make human-machine comparisons feasible and meaningful. In particular, the creative use of online cloud sourcing has generated massive behavioral datasets of unprecedented size. For example, Hebart et al. created similarity judgment datasets on 1,854 natural objects by collecting about 6,000,000 similarity judgment responses (Hebart et al., 2020), and Roads and Love created similarity judgment datasets on 50,000 images from the ILSVRC validation dataset by collecting about 400,000 similarity judgment responses (Roads and Love, 2020). As another example, Kawakita et al. created similarity judgment datasets of 93 colors from color-neurotypical and atypical participants, a total of about 700 participants (Kawakita et al., 2025, 2023). Such massive datasets, in which qualia structures can be estimated, should be readily used to investigate the mutual influence between language and internal representations discussed in this article. 

A standard method for comparing different representational structures is Representational Similarity Analysis (RSA) (Kriegeskorte et al., 2008). RSA compares representational structures, such as representational similarity matrices for the same stimulus set, obtained as behavioral data, neural measurements, or model outputs. Then, the representational similarity matrices are compared based on, for example, a correlation coefficient. A high correlation indicates the similarity of the two representational structures. Typically, this type of comparison assumes predefined correspondences, such as a given item in one domain is correspondingly represented as the same item in the other domain. Such comparisons are called “supervised comparison” or “supervised alignment”. Supervised comparison (or alignment) gives us a rough idea of the similarity between representational structures. 

To evaluate a stronger or finer level of similarity, we should consider “unsupervised alignment” methods (Kawakita et al., 2025; Sasaki et al., 2023). Unsupervised alignment does not assume correspondences between the representations of the stimuli beforehand, but rather finds optimal correspondences during the optimization processes of the Gromov-Wasserstein distance<sup>5</sup> . This allows us to test the validity of the very assumption that, for example, the internal representations of the set of same stimuli should correspond to those inferred from behavioral responses. For example, Kawakita et al. explored the possibility that the experience of colors might be relationally different between different individuals (Kawakita et al., 2025). In assessing the similarity between the structures of human qualia and the internal representations of models, we encourage the use of unsupervised alignment to assess a stronger level of structural similarity or a finer level of structural difference beyond a simple correlation coefficient (Kawakita et al., 2023; Sasaki et al., 2023; Takahashi et al., 2024). 

Here we review one of the attempts to use unsupervised alignment methods to assess whether the internal representations of neural network models resemble the representational structures of human behavior. Using the aforementioned large dataset of 93 color similarity judgments, Kawakita et al. showed that a state-of-the-art multimodal language model (GPT4) has strikingly similar representations of 93 colors to those of color-neurotypical humans, to the point where the two representations are almost perfectly aligned in an unsupervised manner (Kawakita et al., 2023). On the other hand, GPT3.5, which is an earlier version and an unimodal language model without vision, did not have similar representations unlike GPT4. Yet, GPT3.5 still has better alignment performance compared to popular simple color models such as RGB and CIELAB. At this point, it is unclear which factors of GPT4 make such remarkably good alignment with humans. In the context of the topic in this paper, it is intriguing to investigate whether such internal representations can be obtained through visual learning alone (i.e., upward organization), or they require a combination of language and vision learning (i.e., bidirectional influence). 

> 5 The Gromov-Wasserstein distance is a metric used in optimal transport theory to compare the structure of two metric measure spaces without relying on any prior point-to-point correspondence, making it suitable for unsupervised comparison of relational structures (see e.g., M´emoli, 2011). 

**13** 

### **3.3 Structural Influence of Language on Internal Representations** 

As depicted in Figure 4, we can identify two pathways of influence, through which qualia structures can be influenced: via perception or via language. Recent empirical evidence based on constructive approaches has been accumulating, as described in the following discussion. In a way, this complements the psychological research reviewed in Section 2.2. 

Intra-personal structural influence, or language-perception influence, has been extensively studied in machine learning and cognitive robotics. Note that the studies referred to in this section assume the language system itself is static and given, and do not consider the dynamics of the language system itself. 

Cognitive systems can form internal representations from perceptual sensations. Neural networks and probabilistic generative models can form internal representations from multimodal data, including images, through representation learning. Variational autoencoders and disentangled representation learning are representative approaches in this domain (Kingma and Welling, 2014; Rezende et al., 2014; Srivastava and Sutton, 2017; Oord et al., 2017; Suzuki et al., 2016; Suzuki and Matsuo, 2022; Higgins et al., 2016; Mathieu et al., 2019; Carbonneau et al., 2022). In the context of symbol emergence in robotics and developmental robotics, studies have shown that robots obtaining multimodal perceptual data (visual, audio, and haptic) can form object categories in a bottom-up manner (Taniguchi et al., 2016; Nakamura et al., 2012a; Araki et al., 2012; Ando et al., 2013; Nakamura et al., 2012b, 2014; Taniguchi et al., 2020). It was often reported that simultaneous learning of language and multimodal sensory data results in different internal representations in these studies compared to learning from sensory data alone. This corresponds to the ’upward organization’ pathway where experience shapes internal structures. 

Modeling the distribution of linguistic corpora leads internal representations to form a certain type of structure. Distributional semantics (Harris, 1954; Firth, 1957; Boleda, 2020), a key concept in recent natural language processing successes, has revealed that neural networks can discover syntactic-semantic structures in the latent space by modeling the distribution of word sequences in large corpora. Word2vec, for instance, can solve analogy tasks by capturing relationships between words in vector space (Mikolov et al., 2013a,b). Lample et al. (2018) showed that structural similarity between distributional internal representations of word embeddings allows machine translation systems to perform word translation without parallel data, relying on distributional semantics of different languages. Large language models (LLMs) are believed to exploit this nature, capturing high-level latent structures of language. Recent studies have shown that LLMs can form perceptual structures similar to humans, including color representations (Marjieh et al., 2023; Loyola et al., 2023; Kawakita et al., 2023; Huh et al., 2024). 

Multimodal LLMs, such as vision-language models, merge language and perceptual representation learning. Contrastive Language–Image Pre-training (CLIP), trained on contrastive learning between language and vision information, has proven effective in various tasks across natural language processing, computer vision, and robotics (Radford et al., 2021). CLIP’s training approach, which increases cosine similarity between internal representations formed by language and vision, serves as a computational model of language-perception structural influence. Theoretically, frameworks like predictive coding also suggest mechanisms where language could act as a prior, providing top-down constraints that shape perceptual inference and the resulting internal representations (Hohwy, 2013; Friston, 2019). 

A concrete example illustrating how shared symbols emerging from communication can exert downward constraints on individual representations comes from studies using probabilistic generative models and naming games. For instance, Taniguchi et al. (2023b), using a Metropolis-Hastings naming game (where agents converge on shared names based on joint attention, representing upward organization), demonstrated 

**14** 

that these emergent shared signs subsequently influenced the agents’ internal perceptual representations (learned via VAEs). Specifically, the communication process led to changes in the distribution of internal representations such that categorization became more consistent between the two agents, demonstrating a form of downward constraint where the emergent symbol system shapes individual representations (Taniguchi et al., 2023b). 

Reflecting on such constructive examples naturally leads to implications for inter-personal alignment. If multiple individuals within a community are similarly influenced by the downward constraints imposed by a shared, emergent linguistic system (like the signs developed in the naming game), it follows that their internal representational structures would tend towards greater coordination or similarity with each other. Indeed, computational studies in emergent communication provide supporting evidence for this possibility; for example, visually-grounded referential games have shown that language emergence can lead to aligned internal representations among agents (though challenges remain in capturing deeper conceptual properties) (Bouchacourt and Baroni, 2018), and explicitly encouraging alignment during the learning process can improve performance on tasks requiring compositionality (Kouwenhoven et al., 2024). While these studies demonstrate this potential, the emergence of more complex compositional or syntactic language and its potential to align the deeper relational structure of internal representations across individuals remains a significant challenge and direction for future constructive research. Nonetheless, this perspective highlights the potential pathway from individual experience, through emergent communication, to inter-personally coordinated representational structures, outlining a key aspect of the bidirectional influence this paper explores. 

Huh et al. (2024) proposed the Platonic Representation Hypothesis, which suggests that internal representations formed by language and vision result in similar latent structures, arguing for a pre-existing structure of the world independent of perceptual modalities and different deep neural networks converge toward having structurally similar internal representations if they are sufficiently deep and trained with a sufficient amount of data. However, when considering the bidirectional influence in symbol emergence systems, the data they presented as evidence for their hypothesis can be interpreted differently. If the CPC hypothesis holds, distributional semantics in language encode structural information about the world (see Figure 2) (Taniguchi, 2024). Language emerges from perceptual information (i.e., upward organization) and subsequently influences internal representations (i.e., downward constraint), resulting in similar latent structures formed by language and vision. It is important to note that their hypothesis was evaluated using a vision-image dataset developed mainly for image-captioning tasks, where the similarity in latent representations is most evident when the target data is closely correlated. In this way, the Platonic Representation Hypothesis can be seen as an alternative explanation for inter-personal structural influence. 

In summary, constructive approaches provide valuable tools and evidence for exploring both the upward organization of internal representations from experience and the downward influence of language structure on those representations within individuals. They also offer a framework for hypothesizing about the consequent effects on representational coordination across individuals sharing an emergent language. 

### **3.4 Future Directions for Constructive Investigation** 

The constructive approach, as outlined in this paper, offers a powerful methodology for moving beyond correlations to investigate the potential causal mechanisms underlying the bidirectional influence between language emergence and the structure of subjective experience (qualia structure). By building and manipulating computational models, we can systematically test specific hypotheses about these complex dynamics. This section outlines key directions for future research using this approach. 

**15** 

For upward organization (Figure 1 (a)), a crucial direction is to develop computational models that explain how language structures featuring properties like distributional semantics or basic syntax can emerge from agents’ interactions grounded in their perceptual experiences. While neural network-based language models are known to capture structural relationships of word meanings in vector spaces by learning word distributions (see Section 3.3), bridging the gap between interaction-based emergence and the creation of semantically rich linguistic systems remains a key challenge. 

For downward constraint (Figure 1 (b)), constructive experiments should investigate how different types of linguistic input shape the relational structure of internal perceptual representations. For example, one could train multimodal models (e.g., VAEs conditioned by language models, potentially inspired by recent Vision-Language Models) with different linguistic inputs—comparing, perhaps, simple labels versus compositional descriptions, or languages with distinct categorical structures (cf. Sec 2.2). The resulting internal representations could then be analyzed using methods like RSA or unsupervised alignment (e.g., Gromov-Wasserstein distance, Sec 3.2) and compared against human qualia structures derived from behavioral data (e.g., similarity judgments) to test specific hypotheses about language’s structuring effects. 

Regarding bidirectional influence (Figure 1 (c)), the ultimate goal is to construct integrated models that incorporates the co-development of perceptual representation learning, interaction-based language emergence, and the resulting downward constraints from the emergent language back onto perception, simulating the full loop depicted in Figure 2. 

Recent developments in modeling emergent communication with deep generative models provide valuable starting points. For instance, the Metropolis-Hastings Naming Game framework demonstrates how shared word-level labels can emerge through decentralized Bayesian inference based on joint attention, and how these emergent labels subsequently exert downward constraints influencing agents’ internal representations and improving categorization consistency (Taniguchi et al., 2023b). Extensions incorporating sophisticated Vision-Language Models (VLMs) explore related dynamics in tasks like image captioning, where communication games facilitate knowledge fusion between pre-trained models (Matsui et al., 2025). Relatedly, other work explores how compositional structures might emerge in similar game settings (Hoang et al., 2024). Building upon these approaches, future models should aim to simulate the co-emergence of more complex, potentially compositional or syntactic, language structures and rigorously evaluate their influence on the “relational structure” of learned perceptual representations, going beyond simple categorization alignment. A key methodological challenge will be developing robust techniques to quantify and compare the “relational structure” of internal representations in these models with human qualia structures derived empirically. 

Ultimately, this constructive research program, tightly coupled with empirical validation using behavioral and potentially neural data, holds the potential to dissect the complex interplay proposed in this paper and provide computationally grounded insights into how shared language might contribute to shaping the structure of our subjective world. 

## **4 DISCUSSION** 

This paper presented a perspective centered on the bidirectional influence between language emergence and qualia structure, investigated via a constructive approach. This discussion section elaborates on the value and context of this approach, addresses key challenges and limitations, and considers broader implications. 

While psychological experiments can only find correlations and rarely claim causal relationships (Pearl and Mackenzie, 2018), the constructive approach can, in principle, examine causal influences through 

**16** 

explicit control and interventions. This makes the constructive approach particularly attractive in studying the complex dynamics between language emergence and qualia structure formation, offering an alternative to purely speculative accounts by grounding hypotheses in computational mechanisms. 

The issues discussed here connect deeply with long-standing problems such as the symbol grounding problem (Harnad, 1990), questioning how symbols acquire meaning through connection to the nonsymbolic world. Our approach resonates with work in cognitive linguistics emphasizing the embodiment of meaning and the grounding of abstract concepts in perceptual experience (Lakoff, 1987), while extending these ideas through dynamic modeling of emergence and bidirectional influence. 

Attention should also be paid to the varying levels of visual phenomenology mentioned in Section 2.4, and the degree of dependence on language at each level. Investigating how the proposed bidirectional influence manifests differently across these levels is an important challenge. Designing constructive experiments and model-based analysis techniques sensitive to these distinctions is crucial. 

In the field of semiotics research based on psychological experiments, there is a subfield called experimental semiotics (Galantucci, 2009; Galantucci and Garrod, 2011). For example, Okumura et al. have verified the validity of a symbol emergence model based on the Metropolis-Hastings naming game through behavioral experiments (Okumura et al., 2023). Building on such approaches, experimental semiotics may offer further avenues for empirically investigating the interdependence between language emergence processes and the formation or alignment of qualia structures. Crucially, computational models developed through the constructive approach, such as the Metropolis-Hastings naming game model mentioned above, can play a vital role in designing informative behavioral experiments and interpreting their results within a mechanistic framework, further underscoring the value of integrating constructive and empirical methods to tackle these complex questions. 

Several challenges and limitations inherent to this research program must be acknowledged. One significant challenge concerns the interpretation of findings from computational models—particularly the difficulty in distinguishing qualia structures from purely linguistic structures when comparing models to human data or other AI systems. While our framework explicitly aims to model the interaction between linguistic structure and the structure of perceptual experience (cf. qualia structure), we do not insist that computational models possess genuine qualia. The scientific value lies in using these models to investigate the emergence, interaction, and potential coordination of structural patterns that are hypothesized to correlate with subjective experience in humans. This allows analysis that goes beyond linguistic structure alone, focusing on the dynamics of potentially qualia-relevant representational geometries. Further limitations include the inherent difficulty in precisely characterizing the mapping between internal representational structures and qualia structures, given the complexities of neural coding, plasticity, and degeneracy (as noted in Footnote 2). 

Considering wider categories of qualia is another future direction for studies. While the CPC hypothesis has primarily discussed the emergence of language and qualia structure based on predictive coding of sensory signals from outside the body (i.e., external world), the bidirectional influence between language emergence and qualia structure is also exemplified by emotional experiences and categories, which are grounded to interoceptive sensation (i.e., internal world). Investigations by Seth and Friston (2016) into the predictive coding of interoceptive signals have elucidated the critical function of predicting and processing prediction errors in somatic sensations for the formation of emotional experiences<sup>6</sup> . The 

> 6 Complementing this perspective, Barrett (2017)’s constructivist theory of emotion posits that, in addition to interoceptive sensations, contextual information from the external environment, particularly linguistic input, plays a fundamental role in shaping emotional categories. Gendron and Barrett (2018) further 

**17** 

link between emotional qualia and predictive coding enables the application of the CPC hypothesis to illuminate the bidirectional influence between emotional experiences (as qualia) and emotional categories (as linguistic constructs). While the ineffability of qualia is a fundamental challenge across all sensory domains, emotional experiences present unique additional challenges for the CPC hypothesis. Emotional qualia are heavily dependent on interoceptive sensations that may have fewer established linguistic conventions and social coordination mechanisms compared to visual or auditory qualia that are more frequently referenced in everyday communication<sup>7</sup> . To address these intricate issues, there is an increasing need to focus on constructive approaches. The CPC framework provides important insights into how emotional qualia are constructed and shared through linguistic interactions across populations with different bodily characteristics, social affiliations, and between typical and atypical populations. In other words, the framework explains how the multimodal sensations (such as somatic, visual, and auditory) contribute via cognitive processes to the subjective experience of emotion, and how this experience in turn contributes to the emergence of emotional words (e.g., “happy” and “sad”) that are shared with others. 

Despite these challenges, we believe the proposed perspective and constructive methodology offer a promising avenue for integrating insights from philosophy, cognitive science, AI, and robotics to make tangible progress on understanding the deep entanglement of language, perception, and subjective experience. 

## **5 CONCLUSION** 

In this paper, we presented a novel perspective on the bidirectional influence between language emergence and qualia structure formation, and laid out a constructive approach for investigating this complex relationship. We proposed that language, with its syntactic-semantic structures, may have emerged through the coordination of internal representations shaped by experience, and that such coordination may, in turn, facilitate more structured language. This bidirectional influence is supported by recent advances in AI, symbol emergence robotics; the collective predictive coding (CPC) hypothesis, explored within this paper, offers a specific theoretical framework aligned with these dynamics. Furthermore, we suggest that the constructive methodology detailed herein is particularly well-suited for investigating the underlying mechanisms and dynamics beyond correlational findings. We explored how computational studies, particularly those involving neural network-based language models and multimodal language models, demonstrate the formation of systematically structured internal representations that can be shared between language and perceptual information. This perspective suggests that the emergence of language serves not only as a mechanism to create a communication tool, but also as a means to allow people to realize a shared understanding of qualitative experiences, despite their private nature. While significant challenges remain in bridging computational models with subjective experience and addressing the complexities discussed, the specific research directions outlined for the constructive approach offer tangible pathways forward. Ultimately, this perspective motivates a research program aimed at understanding, through integrated computational and empirical efforts, how language emerging through social interaction becomes deeply intertwined with the very structure of our subjective world. 

> expand this conceptualization, asserting that the formation of emotional categories is not limited to individual cognitive processes but is significantly influenced by interpersonal interactions and broader sociocultural and historical factors. 

> 7 This complexity is further illuminated by studies on alexithymia and the differences in emotional processing between individuals with Autism Spectrum Disorder (ASD) and neurotypical individuals, revealing diverse relationships and structures in emotional qualia across these populations. 

**18** 

## **FUNDING** 

This work was supported by JSPS KAKENHI Grant Numbers JP21H04904, JP23H04835, JP23H04829, and JP23H04830. 

## **REFERENCES** 

- Ando, Y., Nakamura, T., and Nagai, T. (2013). Formation of hierarchical object concept using hierarchical latent dirichlet allocation. _IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS)_ , 2272–2279 

- Araki, T., Nakamura, T., Nagai, T., Nagasaka, S., Taniguchi, T., and Iwahashi, N. (2012). Online learning of concepts and words using multimodal LDA and hierarchical pitman-yor language model. _IEEE/RSJ International Conference on Intelligent Robots and Systems_ , 1623–1630 

- Asada, M., MacDorman, K. F., Ishiguro, H., and Kuniyoshi, Y. (2001). Cognitive developmental robotics as a new paradigm for the design of humanoid robots. _Robotics and Autonomous systems_ 37, 185–193 

- Barrett, L. F. (2017). The theory of constructed emotion: an active inference account of interoception and categorization. _Social cognitive and affective neuroscience_ 12, 1–23 

- Bedau, M. A. (1997). Weak emergence. _Philosophical perspectives_ 11, 375–399 

Berlin, B. and Kay, P. (1969). _Basic Color Terms_ 

Boleda, G. (2020). Distributional semantics and linguistic theory. _Annual Review of Linguistics_ 6, 213–234 Bouchacourt, D. and Baroni, M. (2018). How agents see things: On visual representations in an emergent 

   - language game. In _Proceedings of the 2018 Conference on Empirical Methods in Natural Language Processing_ , eds. E. Riloff, D. Chiang, J. Hockenmaier, and J. Tsujii (Brussels, Belgium: Association for Computational Linguistics), 981–985. doi:10.18653/v1/D18-1119 

- Carbonneau, M.-A., Zaidi, J., Boilard, J., and Gagnon, G. (2022). Measuring disentanglement: A review of metrics. _IEEE transactions on neural networks and learning systems_ 

- Chalmers, D. (2002). The components of content. _Philosophy of mind: Classical and contemporary readings_ , 608–633 

- Christiansen, M. H. and Chater, N. (2023). _The Language Game: How improvisation created language and changed the world_ (Penguin (Transworld)), ペーパーバック edn. 

- Davidoff, J., Davies, I., and Roberson, D. (1999). Colour categories in a stone-age tribe. _Nature_ 398, 203–204 

- Davidson, D. (1984). _Inquiries into truth and interpretation_ (Clarendon Press) 

- Deacon, T. W. (1998). _The symbolic species: The co-evolution of language and the brain_ (W. W. Norton & Company) 

- Deutscher, G. (2010). _Through the language glass: Why the world looks different in other languages_ (Metropolitan books) 

- Fink, S. B., Kob, L., and Lyre, H. (2021). A structural constraint on neural correlates of consciousness. _PhiMiSci_ 2 

- Firth, J. (1957). A synopsis of linguistic theory, 1930-1955. _Studies in Linguistic Analysis, special volume/Blackwell_ 

- Flavell, J. H. (2011). _The Developmental Psychology of Jean Piaget_ (Literary Licensing, LLC) 

Friston, K. (2019). A free energy principle for a particular physics. _arXiv preprint arXiv:1906.10184_ 

Friston, K., Moran, R. J., Nagai, Y., Taniguchi, T., Gomi, H., and Tenenbaum, J. (2021). World model learning and inference. _Neural Networks_ 144, 573–590 

**19** 

- Galantucci, B. (2009). Experimental semiotics: A new approach for studying communication as a form of joint action. _Topics in Cognitive Science_ 1, 393–410. doi:https://doi.org/10.1111/j.1756-8765.2009. 01027.x 

- Galantucci, B. and Garrod, S. (2011). Experimental semiotics: A review. _Frontiers in Human Neuroscience_ 5. doi:10.3389/fnhum.2011.00011 

G¨ardenfors, P. (2000). _Conceptual spaces: The geometry of thought_ (MIT press) 

- Garside, D. J., Chang, A. L. Y., Selwyn, H. M., and Conway, B. R. (2025). The origin of color categories. _Proceedings of the National Academy of Sciences_ 122, e2400273121. doi:10.1073/pnas.2400273121 

- Gendron, M. and Barrett, L. F. (2018). Emotion perception as conceptual synchrony. _Emotion Review_ 10, 101–110 

- Gilbert, A. L., Regier, T., Kay, P., and Ivry, R. B. (2006). Whorf hypothesis is supported in the right visual field but not the left. _Proceedings of the National Academy of Sciences_ 103, 489–494. doi:10.1073/pnas. 0509868103 

- Grice, H. P. (1989). _Studies in the Way of Words_ (Harvard University Press) 

- Hagiwara, Y., Kobayashi, H., Taniguchi, A., and Taniguchi, T. (2019). Symbol emergence as an interpersonal multimodal categorization. _Frontiers in Robotics and AI_ 6, 134. doi:10.3389/frobt. 2019.00134 

Harnad, S. (1990). The symbol grounding problem. _Physica D: Nonlinear Phenomena_ 42, 335–346 Harris, Z. (1954). Distributional structure. _Word_ 10, 146–162 

- Haun, A. and Tononi, G. (2024). The unfathomable richness of seeing. _PsyArXiv Preprints_ 

- Hebart, M. N., Zheng, C. Y., Pereira, F., and Baker, C. I. (2020). Revealing the multidimensional mental representations of natural objects underlying human similarity judgements. _Nat Hum Behav_ 4, 1173–1185 

- Higgins, I., Matthey, L., Pal, A., Burgess, C., Glorot, X., Botvinick, M., et al. (2016). beta-vae: Learning basic visual concepts with a constrained variational framework 

- Hoang, N. L., Taniguchi, T., Hagiwara, Y., and Taniguchi, A. (2024). Emergent communication of multimodal deep generative models based on Metropolis-Hastings naming game. _Frontiers in Robotics and AI_ 10, 1290604 

- Hohwy, J. (2013). _The predictive mind_ (Oxford University Press) 

- Huh, M., Cheung, B., Wang, T., and Isola, P. (2024). The platonic representation hypothesis. _arXiv [cs.LG]_ Imai, M., Kanero, J., and Masuda, T. (2016). The relation between language, culture, and thought. _Current Opinion in Psychology_ 8, 70–77 

- Inukai, J., Taniguchi, T., Taniguchi, A., and Hagiwara, Y. (2023). Recursive Metropolis-Hastings naming game: Symbol emergence in a multi-agent system based on probabilistic generative models. _Frontiers in Artificial Intelligence_ 6 

- Kalantari, S., Nazemi, E., and Masoumi, B. (2020). Emergence phenomena in self-organizing systems: a systematic literature review of concepts, researches, and future prospects. _Journal of Organizational Computing and Electronic Commerce_ 30, 224–265 

- Kawakita, G., Zeleznikow-Johnston, A., Takeda, K., Tsuchiya, N., and Oizumi, M. (2025). Is my “red” your “red”?: Evaluating structural correspondences between color similarity judgments using unsupervised alignment. _iScience_ 28 

- Kawakita, G., Zeleznikow-Johnston, A., Tsuchiya, N., and Oizumi, M. (2023). Gromov–Wasserstein unsupervised alignment reveals structural correspondences between the color similarity structures of humans and large language models. _Sci. Rep._ 14 

**20** 

- Kemmerer, D. (2016). Do language-specific word meanings shape sensory and motor brain systems? the relevance of semantic typology to cognitive neuroscience. _Linguistic Typology_ 20, 623–634 

- Kingma, D. P. and Welling, M. (2014). Stochastic gradient vb and the variational auto-encoder. In _Second International Conference on Learning Representations (ICLR)_ . vol. 19, 121 

- Kirby, S. and Hurford, J. R. (2002). The emergence of linguistic structure: An overview of the iterated learning model. _Simulating the Evolution of Language_ , 121–147 

- Kleiner, J. (2024). Towards a structural turn in consciousness science. _Consciousness and cognition_ 119, 103653 

- Kouwenhoven, T., Peeperkorn, M., Van Dijk, B., Raaijmakers, S., and Verhoef, T. (2024). The curious case of representational alignment: Unravelling Visio-Linguistic tasks in emergent communication 

- Kriegeskorte, N., Mur, M., and Bandettini, P. (2008). Representational similarity analysis - connecting the branches of systems neuroscience. _Front. Syst. Neurosci._ 2, 4 

- Lakoff, G. (1987). Woman, fire, and dangerous things. _What Categories Reveal about the Mind_ 

- Lample, G., Conneau, A., Ranzato, M., Denoyer, L., and Jegou,´ H. (2018). Word translation without parallel data. In _International conference on learning representations_ 

- Lazaridou, A. and Baroni, M. (2020). Emergent multi-agent communication in the deep learning era. _arXiv preprint arXiv:2006.02419_ 

- Lee, A. Y. and Fink, S. B. (2023). Structuralism in the science of consciousness – editorial introduction. _PsyArXiv Preprint_ 

- Loyola, P., Marrese-Taylor, E., and Hoyos-Idobro, A. (2023). Perceptual structure in the absence of grounding for LLMs: The impact of abstractedness and subjectivity in color language 

- Lyre, H. (2022). Neurophenomenal structuralism. a philosophical agenda for a structuralist neuroscience of consciousness. _Neurosci Conscious_ 2022, niac012 

- Malach, R. (2021). Local neuronal relational structures underlying the contents of human conscious experience. _Neurosci Conscious_ 2021, niab028 

- Marjieh, R., Sucholutsky, I., van Rijn, P., Jacoby, N., and Griffiths, T. L. (2023). Large language models predict human sensory judgments across six modalities. _arXiv preprint arXiv:2302.01308_ 

- Mathieu, E., Rainforth, T., Siddharth, N., and Teh, Y. W. (2019). Disentangling disentanglement in variational autoencoders. In _International conference on machine learning_ (PMLR), 4402–4412 

- Matsui, Y., Yamaki, R., Ueda, R., Shinagawa, S., and Taniguchi, T. (2025). Metropolis-Hastings captioning game: Knowledge fusion of vision language models via decentralized bayesian inference. _arXiv preprint arXiv:2504.09620_ 

- Maturana, H. and Varela, F. (1980). Autopoiesis and cognition: the realization of the living. _Dordrecht: Reidel_ , 2–62 

- McClelland, T. and Bayne, T. (2016). Concepts, contents, and consciousness. _Neuroscience of Consciousness_ 2016, niv012 

- Memoli, F. (2011). Gromov–Wasserstein distances and the metric approach to object matching.´ _Foundations of Computational Mathematics_ 11, 417–487 

- Michel, M., Gao, T., Mazor, M., Kletenik, I., and Rahnev, D. (2024). When visual metacognition fails: widespread anosognosia for visual deficits. _Trends in Cognitive Sciences_ 

- Mikolov, T., Corrado, G., Chen, K., and Dean, J. (2013a). Efficient Estimation of Word Representations in Vector Space. In _International Conference on Learning Representations (ICLR)_ . 1–12 

- Mikolov, T., Sutskever, I., Chen, K., Corrado, G. S., and Dean, J. (2013b). Distributed representations of words and phrases and their compositionality. In _NIPS_ . 3111–3119 

**21** 

- Moriguchi, Y., Watanabe, R., Sakata, C., Zeleznikow-Johnston, A., Wang, J., Saji, N., et al. (2025). Comparing color qualia structures through a similarity task in young children versus adults. _Proceedings of the National Academy of Sciences_ 122, e2415346122. doi:10.1073/pnas.2415346122 

- Nakamura, T., Araki, T., Nagai, T., and Iwahashi, N. (2012a). Grounding of word meanings in LDA-based multimodal concepts. _Advanced Robotics_ 25, 2189–2206 

- Nakamura, T., Nagai, T., Funakoshi, K., Nagasaka, S., Taniguchi, T., and Iwahashi, N. (2014). Mutual learning of an object concept and language model based on MLDA and NPYLM. In _IEEE/RSJ International Conference on Intelligent Robots and Systems_ . 600–607. doi:10.1109/IROS.2014.6942621 

- Nakamura, T., Nagai, T., and Iwahashi, N. (2012b). Bag of multimodal hierarchical dirichlet processes: Model of complex conceptual structure for intelligent robots. In _2012 IEEE/RSJ International Conference on Intelligent Robots and Systems_ (IEEE), 3818–3823 

- Newell, A. (1980). Physical symbol systems. _Cognitive Science_ 4, 135–183 

- Okumura, R., Taniguchi, T., Hagiwara, Y., and Taniguchi, A. (2023). Metropolis-Hastings algorithm in joint-attention naming game: experimental semiotics study. _Frontiers in Artificial Intelligence_ 6. doi:10.3389/frai.2023.1235231 

- Oord, A. v. d., Vinyals, O., and Kavukcuoglu, K. (2017). Neural discrete representation learning. _Advances in Neural Information Processing Systems (NIPS)_ 

- Parr, T., Pezzulo, G., and Friston, K. J. (2022). _Active Inference: The Free Energy Principle in Mind, Brain, and Behavior (English Edition)_ (The MIT Press) 

Pearl, J. and Mackenzie, D. (2018). _The book of why: the new science of cause and effect_ (Basic books) Pfeifer, R. and Scheier, C. (2001). _Understanding intelligence_ (MIT press) 

- Polanyi, M. (1966). _The Tacit Dimension_ (The University of Chicago Press) 

- Pollen, D. A. (1999). On the neural correlates of visual perception. _Cerebral Cortex_ 9, 4–19 

- Prakash, C., Fields, C., Hoffman, D. D., Prentner, R., and Singh, M. (2020). Fact, fiction, and fitness. _Entropy_ 22, 514 

- Price, C. J. and Friston, K. J. (2002). Degeneracy and cognitive anatomy. _Trends in cognitive sciences_ 6, 416–421 

- Radford, A., Kim, J. W., Hallacy, C., Ramesh, A., Goh, G., Agarwal, S., et al. (2021). Learning transferable visual models from natural language supervision. In _International conference on machine learning_ (PMLR), 8748–8763 

- Regier, T., Kay, P., and Cook, R. S. (2005). Focal colors are universal after all. _Proceedings of the National Academy of Sciences_ 102, 8386–8391. doi:10.1073/pnas.0503281102 

- Rezende, D. J., Mohamed, S., and Wierstra, D. (2014). Stochastic backpropagation and approximate inference in deep generative models. In _International Conference on Machine Learning_ (PMLR), 1278–1286 

- Roads, B. D. and Love, B. C. (2020). Enriching ImageNet with human similarity judgments and psychological embeddings. _arXiv [cs.CV]_ 

- Roberson, D., Davidoff, J., Davies, I., and Shapiro, L. (2004). The development of color categories in two languages: a longitudinal study. _Journal of Experimental Psychology: General_ 133, 554–571. doi:10.1037/0096-3445.133.4.554. Roberson, D., Davidoff, J., Davies, I. R. L., and Shapiro, L. R. (2004). The Development of Color Categories in Two Languages: A Longitudinal Study. Journal of Experimental Psychology: General, 133(4), 554-571. 

- Roberson, D., Davies, I., and Davidoff, J. (2000). Color categories are not universal: replications and new evidence from a stone-age culture. _Journal of experimental psychology: General_ 129, 369 

**22** 

- Sasaki, M., Takeda, K., Abe, K., and Oizumi, M. (2023). Toolbox for gromov-wasserstein optimal transport: Application to unsupervised alignment in neuroscience. _bioRxiv_ , 2023–09 

- Seth, A. K. and Friston, K. J. (2016). Active interoceptive inference and the emotional brain. _Philosophical Transactions of the Royal Society B: Biological Sciences_ 371, 20160007 

- Shoemaker, S. (1982). The Inverted Spectrum. _The Journal of Philosophy_ 79, 357–381 

- Smithies, D. (2013a). The nature of cognitive phenomenology. _Philosophy Compass_ 8, 744–754. doi:10. 1111/phc3.12058 

- Smithies, D. (2013b). The significance of cognitive phenomenology. _Philosophy Compass_ 8, 731–743. doi:10.1111/phc3.12057 

- Srivastava, A. and Sutton, C. (2017). Autoencoding variational inference for topic models. _ICLR_ 

- Steels, L. (2005). The emergence and evolution of linguistic structure: from lexical to grammatical communication systems. _Connection Science_ 17, 213–230. doi:10.1080/09540090500269088 

- Stefaniak, T. and Fink, G. R. (2011). Reorganization of the Injured Brain: Implications for Studies of the Neural Substrate of Cognition. _Frontiers in Psychology_ 2, 7 

- Sucholutsky, I., Muttenthaler, L., Weller, A., Peng, A., Bobu, A., Kim, B., et al. (2023). Getting aligned on representational alignment. _arXiv [q-bio.NC]_ 

- Suzuki, M. and Matsuo, Y. (2022). A survey of multimodal deep generative models. _Advanced Robotics_ 36, 261–278 

- Suzuki, M., Nakayama, K., and Matsuo, Y. (2016). Joint multimodal learning with deep generative models. _International Conference on Learning Representations_ 

- Takahashi, S., Sasaki, M., Takeda, K., and Oizumi, M. (2024). Self-supervised learning facilitates neural representation structures that can be unsupervisedly aligned to human behaviors. In _ICLR 2024 Workshop on Representational Alignment_ 

- Tallon-Baudry, C. (2022). The topological space of subjective experience. _Trends Cogn. Sci._ 

- Taniguchi, T. (2024). Collective predictive coding hypothesis: Symbol emergence as decentralized Bayesian inference. _Frontiers in Robotics and AI_ 11, 1353870 

- Taniguchi, T., Murata, S., Suzuki, M., Ognibene, D., Lanillos, P., Ugur, E., et al. (2023a). World models and predictive coding for cognitive and developmental robotics: frontiers and challenges. _Advanced Robotics_ 37, 780–806. doi:10.1080/01691864.2023.2225232 

- Taniguchi, T., Nagai, T., Nakamura, T., Iwahashi, N., Ogata, T., and Asoh, H. (2016). Symbol emergence in robotics: a survey. _Advanced Robotics_ 30, 706–728 

- Taniguchi, T., Nakamura, T., Suzuki, M., Kuniyasu, R., Hayashi, K., Taniguchi, A., et al. (2020). Neuroserket: development of integrative cognitive system through the composition of deep probabilistic generative models. _New Generation Computing_ , 1–26 

- Taniguchi, T., Ueda, R., Nakamura, T., Suzuki, M., and Taniguchi, A. (2024). Generative emergent communication: Large language model is a collective world model. _arXiv preprint arXiv:2501.00226_ 

- Taniguchi, T., Ugur, E., Hoffmann, M., Jamone, L., Nagai, T., Rosman, B., et al. (2019). Symbol emergence in cognitive developmental systems: A survey. _IEEE Transactions on Cognitive and Developmental Systems_ 11, 494–516. doi:10.1109/TCDS.2018.2867772 

- Taniguchi, T., Yoshida, Y., Matsui, Y., Hoang, N. L., Taniguchi, A., and Hagiwara, Y. (2023b). Emergent communication through Metropolis-Hastings naming game with deep generative models. _Advanced Robotics_ 37, 1266–1282. doi:10.1080/01691864.2023.2260856 

- Thierry, G., Athanasopoulos, P., Wiggett, A., Dering, B., and Kuipers, J.-R. (2009). Unconscious effects of language-specific terminology on preattentive color perception. _Proceedings of the National Academy of Sciences_ 106, 4567–4570. doi:10.1073/pnas.0811155106 

**23** 

- Tononi, G. and Edelman, G. M. (1998). Consciousness and complexity. _Science_ 282, 1846–1851 

- Tsuchiya, N. (2024). The qualia structure paradigm: towards a construction of a qualia periodic table for the dissolution of the hard problem of consciousness. _PsyArXiv Preprints_ 

- Tsuchiya, N. and Saigo, H. (2021). A relational approach to consciousness: categories of level and contents of consciousness. _Neurosci Conscious_ 2021 

- White, N. P. (1985). Shoemaker and So-Called Qualia of Experience. _Philosophical Studies_ 47, 369–383 Winawer, J., Witthoft, N., Frank, M. C., Wu, L., Wade, A. R., and Boroditsky, L. (2007). Russian blues 

   - reveal effects of language on color discrimination. _Proceedings of the National Academy of Sciences_ 104, 7780–7785. doi:10.1073/pnas.0701644104 

- Yang, J., Kanazawa, S., Yamaguchi, M. K., and Kuriki, I. (2016). Cortical response to categorical color perception in infants investigated by near-infrared spectroscopy. _Proceedings of the National Academy of Sciences_ 113, 2370–2375 

- Zlatev, J. (2008). The dialectics of consciousness and language. _Journal of Consciousness Studies_ 15, 5–14 

**24** 

