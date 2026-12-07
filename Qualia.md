Section 5: Mathematical and Computational Approaches to Study Consciousness | Chapter 5.4: The Qualia Structure Paradigm 

# **The Qualia Structure Paradigm** 

_Naotsugu Tsuchiya_<sup>_1,2,3,4_</sup> 

1. School of Psychological Sciences, Faculty of Medicine, Nursing, and Health Sciences, 

Monash University, Melbourne, Victoria, Australia 

2. Center for Information and Neural Networks (CiNet), National Institute of Information and 

Communications Technology (NICT), Suita-shi, Osaka 565-0871, Japan 

3. Laboratory of Qualia Structure, ATR Computational Neuroscience Laboratories, 

2-2-2 Hikaridai, Seika-cho, Soraku-gun, Kyoto 619-0288, Japan. 

4. Theoretical Sciences Visiting Program (TSVP), Okinawa Institute of Science and 

Technology Graduate University, Onna, 904-0495, Japan 

**Corresponding author:** naotsugu.tsuchiya@monash.edu 

**ORCID:** https://orcid.org/0000-0003-4216-8701 

## **Abstract** 

In this chapter, I address one of the central challenges in consciousness science: how to formalize objective scientific approaches on the relationship between qualia and their physical substrates. I argue that progress has been limited because qualia are difficult to characterise directly on their own. Verbal reports and simple behavioural responses capture only partial aspects of experience and therefore cannot fully specify the richness and structure of qualia. I propose that, although describing a quale in isolation is difficult, comparing one quale with another is more tractable. This relational insight forms the basis of the Qualia Structure paradigm. Drawing inspiration from category theory, especially the Yoneda lemma, the chapter develops the idea that qualia can be characterised by their relations to other qualia. By mapping these relations systematically, the paradigm aims to reveal the structural organisation of experience and, ultimately, to construct an organising framework for both qualia and their physical substrates, analogous to a Mendeleevian periodic table. I further argue that a satisfactory theory of consciousness must connect these two domains in a structure-preserving way. Such a framework may transform, or potentially dissolve, the Hard Problem in its current form. 

### **Keywords** 

1 

Section 5: Mathematical and Computational Approaches to Study Consciousness | Chapter 5.4: The Qualia Structure Paradigm 

qualia; structure; category theory; hard problem; consciousness; integrated information theory 

### **Funding information** 

NT was supported by National Health Medical Research Council (GNT1183280, GNT2037172), Australian Research Council (DP240102680), Japan Society for the Promotion of Science Grant-in-Aid for Transformative Research Areas (A) (23H04829, 23H04830), Japan Science and Technology (JST) Moonshot R&D Grant (JPMJMS2295) and CREST (Grant No. JPMJCR23P4), and Theoretical Sciences Visiting Program, Okinawa Institute of Science and Technology. 

### **Declaration of interests** 

none 

2 

Section 5: Mathematical and Computational Approaches to Study Consciousness | Chapter 5.4: The Qualia Structure Paradigm 

## **1. Introduction** 

## **1.1 Definition of qualia** 

Do subjective experiences and objective brain states belong to completely different worlds? How do qualia, qualitative aspects of consciousness, relate to the physical material of the brain? Qualia are the properties that characterize the moment of our conscious experience in terms of what it is like to have them (Chalmers, 2003; Nagel, 1974). There are various terminologies used to refer to the concept of qualia, such as phenomenal consciousness, contents of consciousness, feelings and others (Tye, 2021; Van Gulick, 2022). 

One useful distinction to reduce confusions about qualia is its definition in a narrower or broader sense (Balduzzi & Tononi, 2009; Kanai & Tsuchiya, 2012). Qualia, in the broadest sense, refers to the entire experience of consciousness in a given moment. For example, when you are watching a sunset on the beach, the qualia includes not only the ocean and the sunset, but also the sound of the waves, the sensation of the sand, and your thoughts at that moment. In a narrower sense, it refers to an aspect of a momentary subjective experience, such as the "redness" of the sunset, the shape of the sun, and so on. In this chapter, we mainly discuss qualia in a narrower sense. However, it is important to note that a fuller understanding of qualia requires characterization of how narrower and broader qualia relate to each other (See Section 4.4 on this issue) (Lee-Youngzie et al., 2024). 

Qualia have been considered as outside of the realm of science, as they appear to be intrinsic and private, only directly available and accessible to the experiencer. The ineffability, or impossibility of full description in words, seems to make qualia impossible to compare in an objective and intersubjective manner (Dennett, 1988)<sup>1</sup> . 

> 1 The Qualia Structure paradigm is naturally consistent with a philosophical view, grouped as “qualia realism”. Realists take qualia as some phenomena that exist. Qualia are the target of scientific explanation. While other philosophical views, such as illusionism (Frankish, 2016), are inconsistent with qualia realism, they may or may not be incompatible with the resulting data arising from the Qualia Structure paradigm. For discussions on the structural approaches and various philosophical options, see (Doerig et al., 2019; Fleming & Shea, 2024; Ellia & Tsuchiya, 2024; Tsuchiya et al., 2020). For a highly relevant philosophical position, called Ontic Structural Realism, see (Ladyman et al., 2007; Laudisa & Rovelli, 2021; Loorits, 2014). 

3 

Section 5: Mathematical and Computational Approaches to Study Consciousness | Chapter 5.4: The Qualia Structure Paradigm 

## **1.2 Current status of consciousness research** 

Perhaps due to a prevailing pessimistic attitude, an earlier generation of consciousness researchers tended to focus on experimental paradigms where participants report on a single aspect of experience, where questions tend to be about its presence or absence. There, responses tended to be restricted in the form of binary yes or no, categorization, or rating along one dimension of visibility or confidence. While powerful and important, the results from this paradigm with simple responses are explainable by many theories of consciousness. Indeed, upon accumulated evidence in the neural correlates of consciousness over the last 30 years (Koch et al., 2016; Mashour et al., 2020), we have seen explosions of theories of consciousness (Del Pin et al., 2020; Doerig et al., 2021; Kleiner, 2024; Kuhn, 2024; Seth & Bayne, 2022), some of which at least explains this type of literature relatively well. If the main reason for accumulating empirical evidence was to provide tighter constraints on theories of consciousness, an explosion of theories has been rather ironic. The Qualia Structure paradigm proposes to accumulate evidence in a way to constrain the possibility space for theories of consciousness. 

## **2 Introducing the Qualia Structure paradigm** 

## **2.1 Relational characterizations of qualia and its mathematical foundation in category theory** 

How does it do it? While it is impossible to describe any quale exhaustively in words, a quale can be compared and related with other qualia easily and intuitively (Chalmers, 1996; Fink et al., 2021; Kleiner, 2024; Lee, 2021; Nagel, 1974; Tsuchiya & Saigo, 2021). This relational characterisation of qualia underlies the Qualia Structure paradigm. 

Though relational methodology and concepts are immensely rich and deep topics, little has yet been applied to consciousness research. In this chapter, we take “similarity” as an example relation, yet there are many more relational characterizations. For example, “inclusion” has been used to study space qualia (A. Haun & Tononi, 2019) and topology in mathematics (Robinson, 2014; Rosiak, 2022). “Similarity” has a rich and long history in psychology (Roads & Love, 2024; Shepard & Cooper, 1992). Interestingly, however, even fundamental questions, 

4 

Section 5: Mathematical and Computational Approaches to Study Consciousness | Chapter 5.4: The Qualia Structure Paradigm 

such as whether similarity between qualia satisfies the axioms of distance (minimality, symmetry, and triangle inequality) is not yet resolved (Epping et al., 2023; Pothos et al., 2013; Rowe et al., 2024; Tversky, 1977). 

Relatedly, while various types of “spaces” for qualia have been proposed (Fekete & Edelman, 2011; Prentner, 2019; D. Rosenthal, 2015; Stanley, 1999), it is unclear if all qualia can be regarded as points in some high-dimensional space (Tsuchiya et al., 2024). At this stage, it may be better to step back a little, putting a wider net, rather than assuming the existence of some spaces for qualia, and to search for possible mathematical “structures” of qualia. This explains the origin of the name of our paradigm, the Qualia Structure. 

Category theory was invented as a formal way of transforming structures, introduced as “natural transformations” (Eilenberg & Mac Lane, 1945). To define natural transformations, functors were introduced. And to define functors, categories were introduced (Mac Lane, 1998). In other words, category theory was constructed to characterize the “sameness” between different “structures”, such as geometry and algebra, as some form of “transformation”. Transformation and similarity are related, but the latter is more to do with some kind of "distance" between two entities. We posit that similarity between two qualia structures can be dealt with in the same manner as sameness between two structures by the mathematical framework of category theory. For a formal introduction to category theory, we recommend (Awodey, 2010; Leinster, 2014; Riehl, 2017). For accessible introductions to category theory, we recommend (Cheng, 2022; Lawvere & Schanuel, 2009; Spivak, 2014). 

One of the most powerful tools in category theory is its toolkit to offer mathematically precise and different levels of “structural similarities” (Tsuchiya et al., 2016) (Figure 1a). Categories can have a functor (a structure-preserving map) or have a pair of adjoint functors, which relates two categories through a weak form of equivalence (Tsuchiya et al., 2023). Categories can be equivalent, isomorphic, or identical. The strength of the structural sameness differs substantially between them in a precise manner. 

While consciousness science tends to assume or aspire to assume the “identity” (Oizumi et al., 2014) or to find “isomorphism” (Fink et al., 2021) between the subjective and the physical, the reality may turn out to be elsewhere and more nuanced. As an empirical research program, 

5 

Section 5: Mathematical and Computational Approaches to Study Consciousness | Chapter 5.4: The Qualia Structure Paradigm 

the Qualia Structure advocates quantifying the nature of structural similarity between the domain of qualia and the domain of physical substrates (Tsuchiya et al., 2016). 



**_Figure 1: Category theory as the mathematical foundation of the Qualia Structure paradigm._** _a) Different levels of sameness between categories (reproduced from (Tsuchiya et al., 2016)). b) The Yoneda lemma in a nutshell. To test if objects A and B in a category are the same or not, a web of relationships among all objects can be compared as an indirect characterization of the sameness. c) The QR code for an intuitive video description of the Yoneda lemma._ 

## **2.2 The Yoneda lemma in Category Theory** 

In addition to the different levels of sameness, category theory offers a mathematical foundation for the structural approach, the Yoneda lemma.<sup>2</sup> “Lemma” is usually presented as a prelude to an important theorem. However, the lemma discovered by Nobuo Yoneda earlier than 1960 turned out to be one of the most powerful and insightful results from category theory (Bradley, 2017; Cheng, 2022; Tsuchiya & Saigo, 2021). = 

> 2 Editors’ note: For more context on formal and mathematical toolkits in consciousness science, including categorytheoretic approaches, see Ch. 5.1. 

6 

Section 5: Mathematical and Computational Approaches to Study Consciousness | Chapter 5.4: The Qualia Structure Paradigm 

The most relevant consequence of the Yoneda lemma is that one can characterize an object in a category through its relationships with all other objects in the category. This statement makes sense intuitively when one considers how the meaning of a word is determined by its web of relationships with other words (c.f., Saussure’s structural linguistics (Gasparri & Marconi, 2015)). This type of indirect characterization has been employed in science when an object in question is difficult to define or characterize on its own. The benefits of the mathematical approach, such as the Yoneda lemma, is to provide precise conditions when such an inference is possible. Importantly, this inference is valid about an object in a category. Objects in a category have to satisfy a few axioms. For example, one of the axioms is “composition”. Suppose that “objects” {A, B, C} and “arrows” {f, g} form a category. Composition axiom requires that, if objects {A, B, C} are related to each other through two arrows f:A→B, g:B→C, then A and C must be related by the compositional relation g○f:A→C. 

An astute reader might be concerned here that “similarity” relation does not satisfy the requirement of category. Similarities between qualia can subjectively feel graded. Considering a case of gradual changes in experience, compositions appear to be violated. Consider the color qualia of the sky near sunset. Spot A may be similar to B in color, and spot B may be similar to C. Yet, A may not be similar at all to C. 

To address this type of concern, one can consider enriched category theory (Kelly, 1982; Lawvere, 1973), which extends the notion of “relation” into “generalized metric”<sup>3</sup> . For enriched categories, an enriched version of the Yoneda lemma can be applied. Thus, even if relationships among objects are neither binary nor categorical, we can apply the Yoneda lemma for the enriched categories in consciousness research (Tsuchiya et al., 2022). For a relatively technical discussion on the Consideration of mathematical properties of similarity about qualia, see also Appendix. 

> 3 Note that enriched category is not the only way to deal with this issue. See Chapter 8.2 in Eugenia Chen’s Joy of abstraction and “sorites paradox” in Stanford Encyclopedia 

7 

Section 5: Mathematical and Computational Approaches to Study Consciousness | Chapter 5.4: The Qualia Structure Paradigm 

## **2.3 What are Qualia Structures?** 

What do we mean by Qualia Structures? Broadly speaking, they are the underlying mathematical structures behind qualia. We hypothesize the existence of such structures, part of which can be characterized by behavioral similarity ratings between their different elements. 

For example, in the narrow sense qualia of color, we can measure a set of similarity relationships among different color qualia. Consider a color qualia structure of a person X as a category (category QCX). Likewise, consider a qualia structure that describes the structural relationship among qualia for visual motion, emotion, space, and time,... for person X as category QMX, QEX, QSX, QTX,... etc. Grouping all of these, we can consider a category Q*X, whose objects are these categories and arrows describe structural relationships between these categories, for person X’s qualia. 

For a particular qualia category, we can also construct a category of categories to describe interindividual differences. For example, consider a color qualia structure for neurotypical and atypical populations QCN and QCA. We can also consider the underlying developmental trajectory of color qualia as a function of age as QCi, where i is the age of a person. These concepts can be also extended to different species S for QCS<sup>4</sup> . 

## **2.4 Three pillars of the Qualia Structure paradigm** 

The Qualia Structure paradigm consists of the three distinct research approaches. 

First, it tries to characterize qualia structures. This includes development of experimental methodologies and computational analysis techniques, such that we can estimate, visualize, and compare the relational structures of qualia from empirical data (Figure 2a). We will review recent advances along this line in Section 3. 

> 4 In this formulation, it is perhaps too restrictive to assume all these different categories as an element in a set or a point in a space with proper metric. This is one of the reasons why we prefer a more general term, “structure”. Eventually, the concept of structures and space can be coherently subsumed at the level of another mathematical concept, called “topos” (Fong & Spivak, 2019; Goldblatt, 2014; Phillips, 2024). As of now, we promote the concept of “structures” over the more (currently) popular term of “space” as the latter seems to induce (unnecessary) theoretical restrictions and assumptions that may prevent us from revealing the nature of the underlying mathematical structures behind qualia. We hope that the usefulness of abstract formulation of the Quala Structure becomes clearer as you read on, especially Section 3. 

8 

Section 5: Mathematical and Computational Approaches to Study Consciousness | Chapter 5.4: The Qualia Structure Paradigm 



**_Figure 2: Three pillars of the Qualia Structure paradigm and the final goal of establishing commutative diagrams to dissolve the Hard Problem of Consciousness._** _a) Characterizing and comparing qualia structures. Comparisons can be within-person across different times or space (Zeleznikow-Johnston et al., 2023) or across-persons (Kawakita et al., 2025; Moriguchi et al., 2025). b) Proposing and comparing different algorithms for extracting causal structures from physical substrates. The example is from Integrated Information Theory (Albantakis et al., 2023). c) Quantifying the degree of structural similarity between qualia structures and causal structures proposed by various theories. d) Establishment of commutative diagrams that is necessary to compare different individuals and species horizontally (within the domain) and between qualia and its underlying physical/causal basis vertically (across the domains). Such diagrams would dissolve the Hard Problem of Consciousness._ _<mark>Reproduced with permission from Hendren, Jeremiah, Matteo Grasso, Bjørn Erik Juel, and Giulio Tononi. “Overview: IIT as a Theory of Consciousness.” In Integrated Information Theory Wiki. Center for Sleep and Consciousness, University of Wisconsin–Madison, 2024. Last modified 30 June 2024. DOI: 10.5281/zenodo.14160283. https://www.iit.wiki/overview</mark>_ 

9 

Section 5: Mathematical and Computational Approaches to Study Consciousness | Chapter 5.4: The Qualia Structure Paradigm 

Second, it tries to propose and compare the candidate computational algorithms, which extracts the qualia-relevant structures from physical substrates. Among available theories of consciousness (Kuhn, 2024; Seth & Bayne, 2022), Integrated Information Theory (IIT) (Albantakis et al., 2023; Balduzzi & Tononi, 2009; A. Haun & Tononi, 2019; Oizumi et al., 2014; Tononi, 2004) has been most advanced in this front. In this book chapter, we call the hypothetical “qualia-relevant structures extracted from physical substrates” simply as “causal structures”. Note that the Qualia Structure paradigm is compatible with any other alternative theories, as long as they are specific enough to provide causal structures. Along this direction, candidate structures based on entropy and mutual information have been pitted against the integrated information structures (A. Haun et al., 2017) (See later for details).<sup>5</sup> 

Third, it tries to clarify the nature of the relationship between qualia structures and causal structures. The Qualia Structure paradigm does not start from the assumption that qualia structures are identical to some causal structure proposed by a particular theory. Rather, the Qualia Structure aims to characterize the degree of the structural similarity between qualia structures and causal structures, proposed by different theoretical proposals (Tsuchiya et al., 2016). 

As a result of these three approaches, the Qualia Structure paradigm eventually tries to establish commuting diagrams as in Figure 2d, which allows structural characterization of horizontal (within a domain) and vertical (across domains) directions. As elaborated later, this is a step necessary to achieve the dissolution of the Hard Problem. 

In the last section of this chapter, we briefly sketch a Qualia Periodic Table hypothesis, to provide further inspiration on where the Qualia Structure paradigm is trying to head towards. 

> 5 A causal structure is an object in a category of causal structures (or CStr). A category of CStr consists of a collection of these objects with appropriate arrows. A candidate object is a cause-effect structure in IIT, which is hypothesized to correspond to a structure of a moment of a single experience (see also IIT Wiki) or a broad quale. We can also consider different types of causal structures, CStr-sub, which consists of a subset of the IIT’s causeeffect structure, such that it reflects only one type of narrow qualia. For example, it is plausible that a subset of the cause-effect structures unfolded from the IIT’s complex may correspond to a color aspect of experience at the fovea. Call such a collection of causal structures as objects with appropriate arrows as a category, CStr-c. Similar categories can be constructed for other types of narrow qualia (e.g., visual motion, space, time). Now, a collection of (these smaller) CStr-* can also form a category of categories. For example, focusing on how CStr-c changes over time, we can consider CStr-c-dev. Or how CStr-c relates from one person to another, CStr-c-individualdifferences. These two categories of categories are most directly comparable to the Qualia Structure discussed in Section 3. 

10 

Section 5: Mathematical and Computational Approaches to Study Consciousness | Chapter 5.4: The Qualia Structure Paradigm 

The hypothesis proposes a Mendeleevian approach to organize different types of qualia structures and causal structures as a possible extension of the horizontal relationship in Figure 2d. The hypothesis also proposes the two tables to be “dual” to each other. The dual relationship is a possible extension of the vertical relationship in Figure 2d. These mappings themselves are further organized in a tertiary structure, which specifies the relationships among different secondary structures as in natural transformation in category theory. Such tight hierarchical structures would leave little rooms for arbitrary thought experiments, and constrain logically possible worlds. When such a table is obtained, human knowledge may advance to the level that dissolves or reframes the original formulation of the hard problem of consciousness (Chalmers, 1996)<sup>6</sup> . 

## **3. Empirical research** 

## **3.1 Estimation, visualization and quantification of qualia structures** 

## **3.1.1 Color qualia structures at the fovea and the periphery** 

Qualia structures can be inferred from introspection, to some extent. However, the history in psychological studies tells us that as the proper measurement and analysis methods are developed, we can reveal the structure with less distortion due to individual differences in memory, report capability and cognitive bias. 

With respect to color qualia structures, the nature of peripheral color has been disputed. One school of thought claims that color in the periphery is pure illusion, filled in by memory and expectation, facilitated by human ability to make saccades to the periphery (Carroll & Dennett, 2020.; Chater, 2018; Cohen et al., 2020; Cohen & Rubenstein, 2020; Giron et al., 2018)<sup>7</sup> . The core of this claim is the undeniable fact that the density of the cones in the retina decreases substantially towards the periphery (Curcio et al., 1990) (Figure 3a and b). 

> 6 Editors’ note: For further background on the hard problem of consciousness, see Ch. 1.2. 

> 7 Introduction in Zeleznikow-Johnston et al 2023 collects the following comments: “perceptual experience lacks a surprising amount of colour” (Cohen & Rubenstein, 2020), “introspection [about peripheral colour] cannot be truly reliable” (Giron et al., 2018), “our intuitive sense of a rich, colorful visual world is largely incorrect” (Cohen et al., 2020), and “... it seems that our color vision goes right way out to the edge of our vision. It doesn’t.” (Carroll & Dennett, 2020) as well as Discussion ‘subjective visual world’ is richly coloured...must be an illusion” (Chater, 2018). 

11 

Section 5: Mathematical and Computational Approaches to Study Consciousness | Chapter 5.4: The Qualia Structure Paradigm 



**_Figure 3: Within-subject color qualia structure comparisons between the fovea and the periphery._** _a) Eccentricity of a widefield display (-90 to +90 degree visual angle (dva) across the horizontal direction). Two arrows indicate a possible position of a briefly (250 ms) presented color patch without mask. b) Estimated cone density as a function of eccentricity. c) The wide field display. One arrow points to a very small stimulus (0.1 or 2 dva) at fovea (1 dva from the fixation). The other arrow points to x27 magnified (2.7 or 54 dva) at the far periphery (60 dva from the fixation). Mean dissimilarity matrix (d, e) and its multidimensional scaling (f, g), demonstrating color qualia structures that are equivalent between the fovea and periphery. Modified from (Zeleznikow-Johnston et al., 2023); © 2023 Massachusetts Institute of Technology. All rights reserved._ 

The other school holds that color qualia in the periphery is actually perceived and experienced, not filled in from expectation, memory or eye movements. This stance is close to most people’s intuition, and it is also supported by the empirical vision science (Tyler, 2015) when cortical magnification factor is properly considered. Along with many other dimensions of visual properties (Anstis, 1998), too small stimuli at the periphery would be simply indistinguishable, but this is not limited to color qualia. 

12 

Section 5: Mathematical and Computational Approaches to Study Consciousness | Chapter 5.4: The Qualia Structure Paradigm 

To empirically compare these claims, we performed a Registered Report study, where we fixed all experimental parameters before conducting an experiment to fairly compare the two theories. To be decisive, we briefly presented stimuli (250ms) at the far periphery (60 dva) using the widefield display (Figure 3c). Then we asked participants to rate the subjective similarity of two color patches (typically, from -4 being very dissimilar to +4 being very similar. See the demonstration of the task used in (Moriguchi et al., 2025). Figure 3d-g summarize the results, clearly in support of equivalent color qualia structures between the fovea and periphery (Zeleznikow-Johnston et al., 2023). This is consistent with previous studies, which used appropriately magnified colored stimuli at the periphery (Abramov et al., 1991; Hasen et al., 2009), as well as a formal modeling study (A. M. Haun, 2021). 

Theoretically speaking, structural comparisons of qualia (not necessarily color) at the fovea and periphery are a great testing ground that can be utilized further. A given person can directly compare and report similarities of qualia at these locations. Thus, the investigated set of color qualia and its similarity relations across the entire visual field can form an enriched category, where the Yoneda lemma applies (See section 2.2). When similarity is obtained from different individuals, this Yoneda inference is not valid on its own. However, we can still learn many structural facts from intersubjective characterization of qualia structure, as we see next. 

## **3.1.2 Color qualia structures across development** 

In one line of the research, we have been examining how qualia structures can change across development over the childhood. During childhood, cognitive capabilities such as language, categorization and memory improves massively. Can the changes in the cognitive capabilities alter the structures of qualia? 

Previous color studies (Forbes & Plunkett, 2023; Pitchford & Mullen, 2003; Saji et al., 2020) have established that color categorization in infants and children are distinct from that of adults. For example, the similarity of naming responses for a given color patch to another patch can be defined as intersubjective naming consistency between the two colors. With such a measure, (Saji et al., 2020) demonstrated that 3-year-old children very often confuse color names, for example, blue and green (Figure 4a). Does a confused and indiscrete color structure obtained from naming experiments reflect children’s color qualia structure? 

13 

Section 5: Mathematical and Computational Approaches to Study Consciousness | Chapter 5.4: The Qualia Structure Paradigm 



**_Figure 4: Development of color qualia structures._** _a) Color naming results, represented by 2- dimensional multidimensional scaling (MDS), based on the similarity matrix inferred from confusion error in color naming (Saji et al., 2020). b) Touch panel devices are intuitive to children, minimizing errors associated with reports (e.g., mouse click, verbal responses). c) Color similarity matrix, directly obtained from participants in (Moriguchi et al., 2025). d) MDS across age groups from 3-years to adults, Japanese and Chinese, with nearly the same structures._ 

To test this, we developed a similarity rating task for young children. With intuitive touch devices (Figure 4b) and instructions, we obtained nearly equivalent color similarity structures across development from 3- through 12-year-old to adult (Figure 4c, d). To understand more fine grained equivalence and development of color qualia structures, we need a larger scale experiment with more color gradations, such as the one we explain next. 

14 

Section 5: Mathematical and Computational Approaches to Study Consciousness | Chapter 5.4: The Qualia Structure Paradigm 

## **3.1.3 A massive online experiment with similarity ratings** 

One of the reasons why similarity experiments have not been widespread in consciousness research may be related to expected cost of experiments due to a large amount of data required. As we show next, this issue has been alleviated thanks to the development of online experimental platforms, where it is fast and easy to recruit a large number of participants. Although online experiments were not rapidly adopted initially due to skepticism in response accuracy, recent experiments have provided high reliability and validity in perceptual experiments (Bridges et al., 2020; Chuyin et al., 2022; Crump et al., 2013; Hebart et al., 2020; Li et al., 2020; Qianchen et al., 2022; Sheehan, 2018). 

Consider the set of 93 colors used in color-naming experiments (Saji et al., 2020). With a naming task, a participant can name the color of a given patch for all colors just in 93 trials. If one were to consider a similarity rating experiment using the same set, there are 8649 combinations, distinguishing the order of presentation and including the trials with the same color pairs. There are ways to economically estimate the similarity “judgments”, such as the “inverse MDS” method by (Kriegeskorte & Mur, 2012). However, for the estimation of qualia structures, similarity “experience” matters. To equate experience, it is critical to control the duration of stimulus presentation and location of eye fixation. To achieve a tighter control on these parameters, it is straightforward to rate subjective similarity between a pair of synchronously (or asynchronously, with minimal delay) presented stimuli. 

While we can collect 8649 trials from a particular individual in the lab, it is much more efficient to distribute stimulus combinations across many participants and average them, to obtain a rough idea of underlying qualia structures that are shared across the target populations. Such large-scale online experiments can be followed up with complementary in-lab testing with fewer participants to overcome environmental limitations (e.g., size of the visual field) (Zeleznikow-Johnston et al., 2023). 

We have conducted online experiments, collecting the similarity responses from >400 color typical and >250 color atypical populations (Kawakita et al., 2024, 2025). While each individual rated similarities of 80-160 color combinations, aggregated responses converge relatively quickly as assessed by the method for unsupervised alignment (See below). 

15 

Section 5: Mathematical and Computational Approaches to Study Consciousness | Chapter 5.4: The Qualia Structure Paradigm 

Similar strategies can be applied to other dimensions of qualia. Our ongoing experiments include similarity ratings among piano sounds, visual motion, emotional movies (Lin et al., 2023), words, sentences and so on. There have been various influential similarity rating experiments (Shepard, 1982; Shepard & Cooper, 1992), which informed subsequent structural theories of consciousness. We believe it is worthwhile to revisit the literature and try to replicate them in large-scale online experiments, perhaps recording the individual differences. With such approaches, there are many questions that can be addressed as we saw in the developmental study (Moriguchi et al., 2025). Are qualia structures innate from birth? How malleable are they due to development, learning, language, culture and psychological states? Are different types of qualia structures affected by these factors differently? How much are qualia structures intersubjectivity shared? 

## **3.1.4 Unsupervised alignment of qualia structures** 

With the Qualia Structure paradigm, we can address a fundamental question of “is my red similar to your red?” from a structural perspective (Kawakita et al., 2025). 

Unlike the within-subject comparisons of similarity structures in the last section, however, across-subjects comparisons of similarity structures are not as straightforward to interpret. While the Yoneda lemma applies to an (enriched) category, a category needs to have a relationship between objects, such as color qualia within a single person. At this stage, it is not clear whether we can form a category in an across-subject manner. Thus, we cannot apply the Yoneda lemma directly. 

As an alternate pathway, recently we have proposed the unsupervised alignment as a way to find the violation of the necessary condition for two people to have the same qualia (Kawakita et al., 2025). That is, the structural equivalence between the two persons is one of the necessary conditions for two people to have the same qualia. Let us walk through the examples in Figure 5 to make this point. 

16 

Section 5: Mathematical and Computational Approaches to Study Consciousness | Chapter 5.4: The Qualia Structure Paradigm 



**_Figure 5: Schematic representation of structural differences and structural equivalence with item difference._** _a) Experienced dissimilarity relations are represented as the length of lines. For this hypothetical person, black feels very different from red and orange. b) For another hypothetical person, all three colors feel similar to the same degree. c) Structural difference. The structures cannot be “aligned”. d) Structural equivalence. The structures can be aligned, without knowing the labels. e) The item-level labels match between the aligned structures. f) While two structures match, the item-level labels do not match. This may be a case of inverted qualia between the two persons._ 

Figure 5a depicts a hypothetical person’s color qualia structure. This is similar to most people’s color qualia structure, where black appears very different from red and orange. Figure 5b is another person’s color qualia structure where all three colors are similar in the same way. The three dissimilarities are the same. Figure 5c shows that these two structures (or shape in the dissimilarity space) cannot be matched with any combination of rotation, reflection, scaling and translation (called the Affine transformation). Figure 5d is a case where with some degrees of inaccuracy (thus we talk about “equivalence”, see Figure 1a), we can match the two shapes. Figure 5e is a case where “after” matching the shape without knowing the item-level labels (thus, it is called “unsupervised alignment”), all three labels turned out to match with each other. Figure 5f is an intriguing possibility, where the structures are equivalent between the two, but the labels are swapped. Figure 5f, if empirically found, is a possible candidate case of “inverted qualia” in reality (Palmer, 1999)<sup>8</sup> . 

> 8Inverted color qualia structure might be proven theoretically (im)possible, for example, due to the (non)permutability of the underlying structure. This is highly speculative, but it is a potential project for the future. In mathematics, Galois theory provides a very elegant answer to the question of the existence of a formula for the roots of a 5-th (or higher) degree polynomial equation in terms of the coefficients of the polynomial with some 

17 

Section 5: Mathematical and Computational Approaches to Study Consciousness | Chapter 5.4: The Qualia Structure Paradigm 

With this notion at hand, we applied one of the unsupervised alignment methods, called the Gromov Wasserstein Optimal Transport (GWOT) method (Alvarez-Melis & Jaakkola, 2018; Mémoli, 2011; Sasaki et al., 2023), to test the alignment of color qualia structures, between >400 color typical and >250 atypical participants. Color atypical participants were screened with online-version of the Ishihara test. 

A dissimilarity matrix obtained from color typical participants is actually highly correlated with that from color atypical participants (Pearson correlation coefficient of ρ~0.66 for the data subsampled from 128 participants each, Figure 6a and b). However, correlations do not imply structural equivalence. In fact, correlation coefficients and unsupervised alignment performance are dissociable (Kawakita et al., 2024, 2025; Sasaki et al., 2023). 



restrictions (Leinster, 2024b). One of the key insights of the Galois theory is the equivalence between the solvability of equations and presence of a certain structure of the permutation group of its roots. It may be a far-fetched conjecture, but it is plausible that a similar approach may be applied to qualia structure. For example, a possibility of qualia inversion may turn out to be equivalent to the presence of certain structural characteristics of the underlying mathematical structure of qualia. 

18 

Section 5: Mathematical and Computational Approaches to Study Consciousness | Chapter 5.4: The Qualia Structure Paradigm 

**_Figure 6: Unsupervised alignment._** _a) and b) Dissimilarity matrices for 93 color patches for a) color typical participants (estimated from N=128 subset of participants) and b) color atypical participants (N=128). c and d) Results of the unsupervised alignment. c) Two separate cohorts of color typical participants (T1 and T2; for 3D rendering with rotation, see https://drive.google.com/file/d/1UnZZYsrq7P-qfEqK3bWLuC2BMaCYtno-/view). d) Color typical (T1) and color atypical (A1) participants (https://drive.google.com/file/d/1UarebXVMK2oh0NUMcVE3YhTUkJd9BZub/view). Greenish and reddish points are separated for T1 but not for A1, as expected from the onlineIshihara test. Modified from (Kawakita et al., 2025)._ 

Unsupervised alignment techniques are powerful tools to perform structural analysis of the data. Here we depicted its application to qualia structures, but it can be also applied to neural data (Thual et al., 2022). Further, this type of unsupervised alignment techniques might be applied to the comparisons of structures across the domains (e.g., qualia and causal structures at the level of category of categories), which is one of the most exciting projects in the future. 

Computational analysis techniques, such as alignments, enable us to analyze the similarity data in a concrete way, while category theory provides an abstract and mathematical basis. Crosstalks between computational analyses and category theory are likely to bring us further useful techniques, even beyond the scope of the Qualia Structure paradigm (Leinster, 2024a; Willerton, 2021). 

In this regard, further computational and mathematical analysis of the nature of the “failure” of unsupervised alignment would be very interesting. What does it mean exactly when color qualia structures from typical participants do not align with those from atypical participants? At the abstract mathematical level, does it correspond to a different level of sameness proposed in Figure 1a? If so, can we formalize it using category theory? At the computational level, can we invent an algorithm to quantify such different levels of sameness? 

## **3.1.5 What does it mean for two systems to generate a set of behavioral similarity matrices that can be aligned?** 

19 

Section 5: Mathematical and Computational Approaches to Study Consciousness | Chapter 5.4: The Qualia Structure Paradigm 

Computational alignment analysis can be applied to analyze behavioral outputs from any systems, ranging from a simple computational model to a complex large language model, such as GPT (Binz & Schulz, 2023; Bubeck et al., 2023). Indeed, GPT demonstrates human-level (or better) performance on highly complex cognitive psychological questions, whose accuracy is likely to improve over the years. 

GPT can also generate similarity ratings between pairs of perceptual stimuli (Marjieh et al., 2023). In (Kawakita et al., 2024), we reported that outputs from GPT4 can be aligned with human color-typical similarity data at a 91.4% matching rate, substantially better than GPT3.5 (11.8%). The difference between GPT4 and GPT3.5 might be due to the massive difference in their architecture and the data used for learning (e.g., multimodal training for GPT4). In contrast, popular perceptual models of color, such as RGB or LAB, do not produce similarity matrices that can be aligned well with the human similarity matrix. Alignment performances were quite low, with matching rates for RGB and LAB being 5.38% and 4.30%, respectively. 

The difference in the alignment accuracy (from >90% to <5%) contrasts uniformly high Spearman correlation (ρ~0.6-0.77) among all model outputs, compared to the similarity ratings from color typical humans, dissociating the outcomes of alignment of structures from simpler statistical correlation. 

This type of new direction of research is at an early stage and likely to progress rapidly. From a research perspective, efficient use of AI would facilitate understanding of qualia structures of humans and provide a novel experimental design for efficient data collection. From a societal perspective, this line of research may identify limits and discrepancies of the AI with respect to humans’ experience, which may lead to the improvement of the AI to expand its capabilities<sup>9</sup> . 

Would alignment of behavioral outputs between AIs and humans be sufficient to guarantee the alignment of underlying qualia? From this type of results, can we say anything about AI consciousness? We claim that alignment of (behavioral) similarity structures is just a necessary condition and that it does not guarantee alignment of qualia structures. Alignment analysis “alone” does not provide any means to reject or support the presence or absence of qualia in a 

> 9 Editors’ note: For broader discussion of the possibility of AI consciousness and the related theoretical and ethical considerations, see Ch. 6.1. 

20 

Section 5: Mathematical and Computational Approaches to Study Consciousness | Chapter 5.4: The Qualia Structure Paradigm 

given individual, animal species, insects, plants, AIs or robots. An inference of the presence/absence of qualia needs to come from elsewhere. This topic is outside the scope of this chapter, but we will touch upon this issue from a viewpoint of causal structural theories of consciousness<sup>10</sup> . 

## **3.2. Causal structures of neural networks, estimated from connectivity and activity states** 

One of the most promising candidate physical substrates that supports qualia is some subset of the causal structures in the human brain (Lamme, 2006; Tononi, 2004; Tononi et al., 2016; Tsuchiya et al., 2020). For alternative views, see (Butlin et al., 2023; Doerig et al., 2019; Fleming & Shea, 2024). 

Let us unpack the above statement. Likely physical aspects in the brain supporting qualia are the neurons that interact with each other. Converging evidence from clinical patients demonstrates that loss of particular brain areas are related to loss of particular qualia and that artificial electrical stimulation of the same area invokes the same type of the qualia (Boly et al., 2017; Fox et al., 2020; Penfield & Rasmussen, 1950; Ramachandran & Blakeslee, 1998). At the coarse level, visual, auditory, tactile, olfactory and gustatory qualia are supported by the respective cortical areas. In addition, particular types of activity patterns within each cortical area are correlated with particular types of qualia in each modality. 

Based on these robust observations, then, what would be reasonable to assume as physical substrates that can support different types of qualia in their specific and unique ways? We 

> 10 When considering artificial consciousness, similarity relationships among functions (or reports from the artificial systems) is not sufficient. We claim that qualia similarity relationships in humans (or animals) are likely to prove much more powerful and meaningful to constrain theories of qualia (and consciousness more in general) in biological systems, compared to the hitherto dominant detection / discrimination paradigms. However, treating these behavioral reports alone will easily fall into a play of (methodological) behaviorism, easily attributing consciousness to artificial entities. The GPT4 result demonstrates that artificial systems can achieve behavioral / functional equivalence about “reports” on color similarity with color typical humans. This satisfies the minimal requirement of color qualia equivalence between two systems. To establish qualia structure equivalence, equivalence of causal structures is necessary (See also the end of Section 3). 

21 

Section 5: Mathematical and Computational Approaches to Study Consciousness | Chapter 5.4: The Qualia Structure Paradigm 

believe that it is a combination of the neural connectivity patterns AND the evoked activation patterns in respective areas (Balduzzi & Tononi, 2009; Tsuchiya, 2017). 

Currently, there is an immense technical difficulty in measuring neural structures from BOTH anatomical connectivity AND activation patterns WHILE obtaining estimates of qualia structures<sup>11</sup> . However, we can make empirical progress to achieve this ideal level of data collections. Even if slow, an effort towards this direction is necessary to account for the links between structures of qualia and physical substrates. 

Recently, neuroimaging studies have started addressing the neural correlates of experiential similarity structures, including color qualia (Brouwer & Heeger, 2009, 2013; I. A. Rosenthal et al., 2021). In these studies, however, behavioral testing might have been omitted based on physical stimulus properties, inferred from responses from other participants, or collected outside of the scanner. 

To extend this line of research, we combined similarity rating tasks during fMRI scanning (Hirao et al., 2025) – Figure 7. To investigate possible effects of rating responses on the neural activity, participants either actively rated similarity or viewed the stimuli in the scanner in the no-report paradigm (Frassle et al., 2014; Lumer & Rees, 1999; Tsuchiya et al., 2015). The simultaneous measurements of neuroimaging data with similarity responses allow us to disentangle participant-specific qualia correlates from average human brain correlates. At this stage, however, the individual anatomical connectivity information is lacking to estimate the causal structures on an individual basis. 

> 11 Note that micro/macro scale anatomical connectivities (e.g., synaptic structures and its strength, hormonal modulation) can change quickly. Structural differences across individuals are likely to explain some variance of interindividual differences in qualia structures. 

22 

Section 5: Mathematical and Computational Approaches to Study Consciousness | Chapter 5.4: The Qualia Structure Paradigm 



**_Figure 7: Neuroimaging during similarity ratings of color qualia._** _a) An fMRI experiment while participants were judging the similarity of colors, comparing two colors across time. Half of the trials involved active similarity rating, while the other half were passive, no-report condition. b) Resulting activation brain map, based on seeing color per se in this study (reddish hues) in comparison with previous studies (greenish hues). Modified from (Hirao et al., 2025)._ 

## **3.3 Relationship between causal structures and qualia structures** 

If we can obtain connectivity and activity information at a reasonable resolution and accuracy, what would be the next concrete step in the Qualia Structure paradigm? From connectivity and activity, how can we extract candidate causal structures that would have a tight structural relationship with qualia structures? 

Currently, there exist not so many attempts to directly answer these questions. Exceptions are the explicit algorithms that have been proposed by the research program of the Integrated Information Theory (IIT) of consciousness (Balduzzi & Tononi, 2009; A. Haun & Tononi, 2019; Tononi, 2004)<sup>12</sup> . IIT aspires to construct a theory, which accounts for all qualia that are known. IIT identifies the phenomenological axioms (or essential properties), then translates them into algorithms for deriving the cause-effect structures from physical substrates. While the core philosophy remains the same, different versions of IIT propose different algorithms. IIT has been criticized in its testability by the critics (Doerig et al., 2019; Gomez-Marin & Seth, 2025; Herzog et al., 2022; Klincewicz et al., 2025). For replies, see (Albantakis, 2023; Tononi et al., 2025; Usher et al., 2023). As the proponents of IIT admit, it is infeasible to precisely 

> 12 Editors’ note: For a detailed account of IIT (including its axioms and predictions), see Ch. 2.5. 

23 

Section 5: Mathematical and Computational Approaches to Study Consciousness | Chapter 5.4: The Qualia Structure Paradigm 

apply the entire framework of IIT to more than a few artificial neurons (Albantakis et al., 2023; Oizumi et al., 2014). Yet, it provides various explanatory and predictive power to make IIT testable. In particular, IIT is falsifiable. The Qualia Structure paradigm tries to falsify IIT by empirically testing structural sameness between a (partial) causal structure and the relevant qualia structure. 

It is also important to acknowledge that the current IIT has not yet provided an explicit link with the Qualia Structure paradigm. For example, it is not clear how to consider “similarity” of two aspects of narrow qualia within a single moment of experience. In IIT, a single moment of experience, or a broad quale, is hypothesised to correspond to a cause-effect structure of the relevant main complex. It is also unclear yet how two broad qualia can be compared to obtain a global impression of similarity of two experiences over time in the IIT framework. 

Nonetheless, a relevant qualia structure can be compared with various candidate causal structures, derived from different approximations of IIT (Barrett & Seth, 2011; Hidaka & Oizumi, 2018; P. Mediano et al., 2018; P. A. M. Mediano et al., 2022; Oizumi, Tsuchiya, et al., 2016; Tegmark, 2016; Toker & Sommer, 2016). Using an approximation of IIT 2.0 (Oizumi, Amari, et al., 2016), (A. M. Haun et al., 2017) compared three causal structures, derived from entropy, mutual information and integrated information. The integrated information structure was best correlated perceptual reports from patients. While what Haun et al 2017 tried to achieve is conceptually relevant to the qualia structure paradigm, the approximation algorithms based on the IIT 2.0 critically lack the consideration of “composition”, which is the most relevant IIT’s aspects in relation to the qualia structure paradigm. From IIT 3.0, this composition aspect is explicitly translated into postulates. (Leung et al., 2021) applied the IIT 3.0 framework to the local field potential recordings. They developed a procedure to construct estimation of the transitional probability matrix (TPM), from which all the IIT algorithms follow. Ideal next step is to apply Leung’s algorithm to the neural data that is concurrently obtained in the qualia structure relevant paradigms. Experiments with explicit similarity ratings during recordings, as in (Hirao et al., 2025), would be highly promising future projects, especially when combined with systematic comparisons of various versions of approximations of IIT’s structural measures (Cliff et al., 2023; P. Mediano et al., 2018). 

24 

Section 5: Mathematical and Computational Approaches to Study Consciousness | Chapter 5.4: The Qualia Structure Paradigm 

Causal structures, as proposed from the IIT, require due consideration of both connectivity and activation patterns of the neurons, in a principled algorithm. In IIT, construction of the entire TPM corresponds to the knowledge of connectivity. Specification of the activation patterns of the neurons corresponds to a particular row (or column) of the matrix (e.g., the first row of the TPM may encode neurons A and B to be both inactive = [0 0]). 

Figure 8 gives a simplistic schema, contrasting “activity pattern”-centered traditional thinking (Figure 8a and b for activity pattern A1 and A2) and the causal structural thinking (Figure 8c-f). Consider 9 neurons recorded, without knowing their connectivity patterns (Figure 8a and b). The majority of neuroscience experiments operate in this domain, assuming similar connectivity across participants. In Figure 8c and d, we consider a parallel and feedforward network (connectivity pattern C1). In Figure 8e and f, we add bilateral connectivity between these three feedforward chains (connectivity pattern C2). Let us define a function, called “CES”, which computes the causal structure of an activity state A given a network connectivity C, as in CES (A | C). Let us also consider a hypothetical distance, d, which quantifies the structural similarity between two CESs. For example, d( CES (A1 | C1), CES (A1 | C2) ) is the distance between Figure 8c and 8e, comparing causal structures due to the same activity states (A1) in distinct connectivity patterns, C1 and C2. 



25 

Section 5: Mathematical and Computational Approaches to Study Consciousness | Chapter 5.4: The Qualia Structure Paradigm 

**_Figure 8: causal structures requires measurement of both connectivity and activity patterns of neurons._** _a) Hypothetical 9 neurons. Neurons 2, 5, 7 are active (Activity state = A1). b) Neurons 2, 4, 8 are active (A2). c) The neurons are connected in a parallel and feedforward connectivity scheme (C1) in the activity state A1. d) The C1 network is in the A2 state. e) The neurons are now connected with additional bidirectional lateral connectivity (C2) in the A1 state. f) The C2 network in the A2 state. If the neural activation pattern is only considered, c and e are predicted to support the same qualia, as well as d and f. With a distance, d, which computes structural similarity between two causal structures (CES) of a network connectivity C in an activity state A, the predicted qualia can be very different from those expected from the activity patterns alone. Values of d in this figure are hypothetical for explanation purposes._ 

The exact formula of d remains unclear at this stage. Although we do not know the precise formula for d, it is possible to conceive effective experiments along this line. A key here is to alter neural connectivity with minimal changes in activity patterns. Such experiments should discriminate between theories which only consider activity patterns alone from those that consider causal structures (Figure 8c-f). (Song et al., 2017) performed such an experiment utilizing the perceptual learning paradigm. Ongoing adversarial collaboration experiments (Olcese et al., 2024) also aim to alter the effective connectivity by “inactivating already inactive neurons”<sup>13</sup> . In both cases, causal structural theories predict specific changes in qualia. 

Other than the IIT, there can be many other theories that propose different types of causal structures arising from the neural connectivity and activity patterns. The Qualia Structure paradigm proposes to compare these theories through comparisons between qualia structures and causal structures in a theory neutral way. For a functionalist perspective on this issue, see (Fleming & Shea, 2024). 

Without these causal structural considerations, one may wonder how it is possible for us to experience entirely distinct qualia, such as vision and hearing, both supported by similar neurons. Differences in causal structures extracted from the respective relevant neural structures for vision and hearing are expected to reflect such phenomenological differences (Kanai & Tsuchiya, 2012; Tsuchiya, 2017). Systematic exploration across different qualia types and links 

> 13 Editors’ note: See Ch. 2.7 for a detailed account of adversarial collaboration in consciousness science and its function in evaluating theories of consciousness. 

26 

Section 5: Mathematical and Computational Approaches to Study Consciousness | Chapter 5.4: The Qualia Structure Paradigm 

to their underlying causal structures is expected to necessitate some kind of guiding / organizing principle, such as the Qualia Periodic Table hypothesis as presented below. 

## **4. Future outlook: Constructing Qualia Periodic Table to Dissolve the Hard Problem of Consciousness** 

## **4.1 Qualia Periodic Table Hypothesis** 

Qualia Periodic Table Hypothesis proposes that types of qualia can be tabulated in a structurally organized manner. It proposes that each type of qualia can be considered as a category of category (or an object in a functor category). Relationships between types of qualia are functors in this level of category (or natural transformations in the original category level). Critically, as a dual of the qualia periodic table, it also proposes an existence of a causal structural periodic table. These dual periodic tables are hypothesized to be related in a functorial manner (or through natural transformations from a base category perspective). The existence of the underlying organizing mathematical principles for this periodic table is speculative at this moment. 

Following the previous section, here, we present a sketch of one possible future research direction: a Qualia Periodic Table hypothesis. This idea is inspired by a periodic table proposed by Mendelev in 1869 (Scerri & Worrall, 2001). Mendelev’s table explained and organized the known properties of atoms and to predict then-unknown atoms. When appropriately translated to the domain of qualia structures and causal structures, Mendeleev's approach might inspire future research and provide clearer ideas. 

## **4.2 A Mendelevian approach for organizing structures of qualia and causal** 

So far, the Qualia Structure project has been focusing on color qualia as the starting point to establish a common ground for the interdisciplinary studies, ranging from online and in-lab psychophysics, development in perception and language, computational analysis, category theory, and neuroimaging. 

Future research expands the target qualia into many different types, including visual motions, sounds, emotions, words and sentences and so on. The expansion of research on 

27 

Section 5: Mathematical and Computational Approaches to Study Consciousness | Chapter 5.4: The Qualia Structure Paradigm 

different qualia types would naturally require some organizing principles. At that point, we foresee construction of the Qualia Periodic Table as one viable hypothesis. (Note the idea of the Qualia Periodic Table is just for an analogy and does not imply simple periodicity in qualia structures. Also we do not foresee a simple “atomic number” like scaler for organization.) 

Mendelev’s periodic table of atoms (Figure 9a) played a central role in the coherent explanation in physics and chemistry since its publication in 1869. The table served as the basis of explanation of known properties of physical and chemical phenomena, as well as to predict then-unknown particles, principles for constructing new molecules, which eventually led to development of quantum mechanics in the 1920s. 



**_Figure 9: Qualia Periodic Table: a Mendeleevian approach to organize qualia types._** _a) Original periodic table by Mendeleev (1869). 63 atoms were organized in the order of the atomic number. Unknown atoms were left blank (3 of them were discovered while Mendeleev was alive). b) A tentative Qualia Periodic Table. Various types of qualia, such as space (Sp), time (Ti), pain (Pa), smell (Sm), visual motion (Mo), visual texture (Te), visual shape (Sh), sound (So), touch (To), taste (Ta), visual color (Co), visual object (Ob), emotions (Emo) are organized based on the author’s intuition. Unlike the atomic number in Mendeleev's table, we have not discovered any organizing principle of qualia (e.g., more space-like, more timelike…). Yet, we can conceive of a category (a category of categories) among these qualia types (see the main text). c) A dual of the Qualia Periodic Table, listing the corresponding qualia types in terms of underlying all physically realizable causal structures. A category of causal structures can be also considered. A critical aspect of this proposal is a prediction of the existence of a functor (F or G). The functor maps from one category to the other while preserving the internal structures of the source category. Future theories of consciousness need_ 

28 

Section 5: Mathematical and Computational Approaches to Study Consciousness | Chapter 5.4: The Qualia Structure Paradigm 

_to constrain and explain different ways of translating between these functorial mappings (natural transformation, NT)._ 

What should a successful mapping between some qualia structure and causal structure bring us? Let’s assume a successful mapping from a category of color qualia to a category of its physical substrates, color causal structures. 

Once such mapping is established for a single case, it is natural to expand the same effort to expand such an approach to the other qualia types. Figure 9b anticipates the eventual organizing table for distinct qualia types. Here “distinction” of qualia types are initially guided by intersubjectively-agreed and research-informed distinctions, such as space, time, vision, sound, touch, smell, and taste. Within each modality, further subdivisions are likely. Within visual modality, color, texture, motion, shape, and other properties may possess distinct qualia structure types. 

Theoretically, it would be an ideal goal or aim to arrive at two domains of periodic tablelike structures for Q and C as complete as possible, with precise mapping of F (or its inverse). Seeking for precise mapping, however, is unlikely to result in empirical progress. In mathematics, an effective strategy is often to start from a solution to a simpler problem. Then, try to see if the obtained solution can be extended to a larger scope of the problem gradually (e.g., the Galois extension and original introduction of the Kan extension in category theory). In this generalization framework, natural transformation is one of the most powerful and fundamental conceptual tools. Natural transformation gives precise formulation about what kind of constraints need to be satisfied for such transformation of a collection of categories and functors to another. Further, above and beyond natural transformation, it is not necessary to consider further meta mapping (e.g., functor category consists of functors as categories and natural transformations as functors). 

Applied to the qualia structure paradigm, this would correspond to starting from focusing on a particular qualia type in Q (e.g., color) and its causal structure in C with a possible mapping Fc. At the moment of construction of Fc, the domain of Q outside of color can be mapped into something like an empty set in C. If the domain of Fc can be extended to include more qualia types, such as visual motion, then a more general mapping G can be formulated as NT: F⇒G. 

29 

Section 5: Mathematical and Computational Approaches to Study Consciousness | Chapter 5.4: The Qualia Structure Paradigm 

## **4.3 Research directions implied from the Qualia Periodic Table hypothesis** 

While highly speculative and abstract, this tentative Qualia Periodic Table is hoped to clarify several future research directions. 

First, it proposes a search for relationships between different qualia types. The hypothesis proposes an organizing structure among qualia types as a category. As mentioned earlier, a category consists of objects (in this case, a particular qualia type) and arrows (or directed relationships) among the objects, which satisfies certain axioms. In this case, we could potentially define structural sameness or inclusion relations between qualia types as an arrow in an ordinary category (or perceived sameness in an enriched category). If successful, any given qualia type’s characteristics should be definable from the relationships with other qualia types, through the Yoneda lemma. 

Second, perhaps in analogy with how atoms compose a molecule, one can start asking the organizing principles of how narrower qualia compose into broader qualia (Balduzzi & Tononi, 2009; Kanai & Tsuchiya, 2012; Lee-Youngzie et al., 2024). How do local and narrower qualia compose to a global and unified broad quale? Are all narrower qualia internally consistent with each other within a broader qualia at a given moment? These questions may be formally addressed by sheaf theory, which is closely related to category theory (Phillips, 2018, 2020; Rosiak, 2022). 

Third, the duality of the table proposes a corresponding category in the domain of causal structures. In this category, objects are a collection of all physically realizable causal structures supporting each corresponding qualia type while arrows are structural sameness. Relational structures between qualia types need to be reflected in the causal structure side, due to the duality of the table. Can the organizing principle be some scalar, like atomic number? Or should it be more abstract mathematical objects, such as classifications of groups or graphs? Would it be some type of topological invariants? 

Fourth, related to the duality, it demands the search for a functor, structure-preserving mapping, from Category of Qualia structures (Figure 9b) to Category of causal structures (Figure 9c). If there exists a functor in the other direction as well, then the next level of the 

30 

Section 5: Mathematical and Computational Approaches to Study Consciousness | Chapter 5.4: The Qualia Structure Paradigm 

search is to see if the two functors form an adjoint pair or not (Awodey, 2010; Leinster, 2014; Mac Lane, 1998; Spivak, 2014). For accessible explanation of adjoint functors, see (Rosiak, 2022; Tsuchiya et al., 2023). Existence of adjoint functors is mathematically highly non-trivial. Establishing structural sameness beyond adjunction might be very tough with empirical approaches. 

Fifth, it also specifies a requirement of future satisfactory meta-theories of consciousness. This level of future theory explains how different theories relate to each other (Eilenberg & Mac Lane, 1945; John C. Baez & Mike Stay, 2009). Such a meta-theory would help resolve Cambrian-explosion of the theories of consciousness (Kleiner, 2020, 2024; Seth & Bayne, 2022). 

## **4.4 Dissolution of the hard problem of consciousness?** 

This level of meta-theory, in turn, provides a rather strict structural specification at the level of the underlying categories, both Categories of Qualia structures and causal structures (Figure 9b and c). 

As an empirical project, establishing adjoint relationships between Categories of Qualia structures and Categories of causal structures would be already extremely challenging. Such empirical challenges would constrain even stronger top-down theoretical proposals of identity in IIT (Oizumi et al., 2014), isomorphism (Fink et al., 2021) or psychophysical coherence (Chalmers, 1996). Any hint of successful convergence between empirical and theoretical studies would severely constrain naturally possible states of the universe that we live in. This level of fundamental understanding of the universe must include the relationship between qualia and their physical substrates. 

Are behaviorally obtained qualia structures between two species (e.g., humans, animals, AIs etc) enough to argue for the equivalence of qualia structures? What does it tell us about the possibility of qualia inversions or swaps (Palmer, 1999)? While structural characterization of qualia is much richer and more subtle than traditional behavioral responses (including verbal responses), it is still a collection of behaviors. As such, total reliance of “behavioral” structural approaches to establish equivalence of qualia structures is subject to the same previous 

31 

Section 5: Mathematical and Computational Approaches to Study Consciousness | Chapter 5.4: The Qualia Structure Paradigm 

criticisms on the logical possibilities of philosophical zombie, inverted qualia etc (Chalmers, 2003). As emphasized in Figure 2d, it is a joint characterization of horizontal (within a domain) and vertical (across domains) relationships, which can only establish reliable answers towards these questions. 

Once science reaches that level of understanding, or even better the natural laws that link between the two domains, then the hard problem of consciousness dissolves (Chalmers, 1996). If we reach that level, meta-physical thought experiments lose their relevance to this world even logically. Thought experiments, such as inverted qualia, may be replaced with empirical prescription of exactly when and under what conditions it may be empirically found (Figure 5f). 

Anticipated changes in the levels of questions may be akin to what happened to physics in the 19-th century. After Mendeleev’s periodic table, further deeper questions were asked, culminating our modern understanding of general relativity, quantum theory, and standard models of particle physics. In the course of the progress, philosophical understanding of the ontology, the nature of the things, underwent substantial revisions. Likewise, in consciousness science, fundamental problems would not disappear entirely, yet the original hard problem may start to fade away and dissolve in the background and may be replaced by even more interesting, mysterious and fundamental questions. 

## **5. Conclusion** 

In this chapter, we reviewed recent empirical interdisciplinary approaches to investigate qualia, the Qualia Structure paradigm. The fundamental mathematical basis of this paradigm is category theory, a branch of mathematics developed to analyze structural sameness. The Yoneda lemma from category theory inspires a novel structural way to completely characterize qualia through massive relationships with other qualia. With this principle at its core, empirical research results are beginning to emerge. Of importance is development in computational analyses (e.g., unsupervised alignment) that bridge abstract mathematical ideas on structures to concrete structural data (e.g., similarity matrix, causal structures of a network). Comparisons of predictions from various theories of consciousness can be achieved once we obtain data for qualia structures and their candidate physical substrates with their connectivity and activity. 

32 

Section 5: Mathematical and Computational Approaches to Study Consciousness | Chapter 5.4: The Qualia Structure Paradigm 

Finally we summarized a Qualia Periodic Table hypothesis, inspired by Mendeleev's approach. The hypothesis paves several future directions for empirical research, such as identification of the organizing principle of the different qualia types. Further structural approaches and understanding may alter the level of philosophical and scientific inquiry, dissolving the traditional concern of the hard problem of consciousness. 

A key to the success in unlocking the mystery of qualia and physical substrates lies in the future generation of consciousness researchers. The Qualia Structure paradigm anticipates the key players in the next generation with broad interdisciplinary background knowledge and skills. Among the skills, perhaps, communications skills are critical. Category theory can possibly facilitate such interdisciplinary communications (Cheng, 2022; Spivak, 2014). In addition to the limits in how much depth and width one can acquire, keeping distinct or apparently inconsistent ideas and theories is extremely hard intellectual exercise, due to known human cognitive biases of confirmation biases (Kahneman, 2011; Sharot, 2017). We hope that the interdisciplinary nature of the Qualia Structure paradigm inspires future generations to dissolve or reframe the hard problem of consciousness. 

## **Acknowledgements** 

Due to the limit in space and time, the author misses many potentially important references and work by others, which have shaped the idea of this chapter. Rather than listing all of them, the author chose to represent recent progress from the Qualia Structure project, supported by Japan Society for the Promotion of Science Grant-in-Aid for Transformative Research Areas (B) 20H05709 and 20H05710 and (A) 23H04829 and 23H04830. The author takes responsibility for any errors and inaccuracies of the descriptions. The idea of the Qualia Periodic Table is the author’s, not discussed much with the members of the Qualia Structure project. The project’s latest update is available at https://en.qualia-structure. The author appreciates discussions on the contents of the paper with the members of the Qualia Structure project as well as the participants of the Qualia Structure Summer school 2024. He also appreciates Masafumi Oizumi, Steve Phillips, Hayato Saigo, Yusuke Moriguchi, Ariel Zeleznikow-Johnston, Alex Maier and Davide Alde for their helpful comments on the earlier version of this manuscript. He is also supported by the National Health and Medical Research 

33 

Section 5: Mathematical and Computational Approaches to Study Consciousness | Chapter 5.4: The Qualia Structure Paradigm 

Council Ideas Grant GNT1183280, Australian Research Council Discovery Projects DP240102680. The funders had no role in the decision to publish, or preparation of the manuscript. 

## **Appendix: Definitions and examples of category and functor in category** 

## **theory** 

A category consists of objects (which can be some types of qualia) and arrows. Arrows denote the relationship between objects. There are a few rules (or axioms) that these objects and arrows have to satisfy to be regarded as a category. The rules include: 1) every object has to have a self-referencing arrow (called the identity), 2) two arrows should be composable, when their starting (domain) and ending (codomain) objects match, 3) when 3 arrows compose, the order of compositions does not matter. 

To understand this in a concrete example, let’s consider a category of Qualia. One possible set of objects {A, B, C, …} would be all colors that I can experience. For these objects, we can define an arrow f:A→B to mean “A is indistinguishably similar to B”. Let A (and B) be my color qualia that I experience when I see a red ♦ in deck X (and Y) of playing cards. If A and B are “indistinguishably similar” to me, then there is an arrow from A to B, that is, f:A→B exists. But if I can distinguish the redness of the red diamond from that of a reddish sunset (=C), then there exists no arrow from A (or B) to C. Further, let’s define color qualia D (and E) for ♥ in deck X (and Y). Then, for me, g:B→D and h:D→E exist. We can compose f and g to obtain i: (f then g) A→D to mean that ♦ in deck X is indistinguishably similar to ♥ in deck X. The results of two composition of j:[f then (g then h)] and k:[(f then g) then h] are the same (i.e., ♦ in deck X is indistinguishably similar to ♥ in deck Y). For more qualia relevant examples, see Tsuchiya & Saigo 2021. 

A functor can be considered as an arrow from one category to another category, which preserves two properties of the original category, 1) identity arrows and 2) compositions. 

Coming back to the example of a category Qualia. We consider a category of Nouns, which consists of nouns as objects. An arrow α:W→V is defined as “W means the same as V”. Then, a functor F: ColorQualia→Nouns preserves the identity (e.g., 1A: A→A) in ColorQualia 

34 

Section 5: Mathematical and Computational Approaches to Study Consciousness | Chapter 5.4: The Qualia Structure Paradigm 

category into Noun category (e.g,. F(1A)=1F(A)=”red”→”red”). Similarly, composition in the ColorQualia category is preserved in the Noun category. For more qualia relevant examples, see (Tsuchiya & Saigo 2021, Tsuchiya, Saigo, Phillips 2023). 

## **Appendix: Consideration of mathematical properties of similarity about qualia** 

In our empirical examples, color qualia structures are most extensively studied, where similarity relations are regarded as arrows in the enriched category of color qualia (Tsuchiya, Saigo, Phillips 2023). 

Whether similarity relations satisfy all conditions as arrows for the enriched category is an empirical question. It is important to verify and test if the data that is used for the structure approaches, which assumes the metric properties of the collected data. In fact, axioms of symmetry and identity along with triangle inequality can be violated in the studies of perceptual similarities, when the similarities were treated as “distance”(Epping et al., 2023; Rosch, 1975; Tversky, 1977). 

In a recent work, (Rowe et al., 2024) provided one way to deal with this issue. They considered any quale at a given time and space is only maximally similar to itself (satisfying the axiom of minimality). Two qualia at a given time but two spaces are treated as different points. In this framework, similarity of two distinct qualia at the same time and space can be only theoretically defined/extrapolated. This also removes any violation of symmetry. 

With respect to violations of triangle inequality, there are various mathematical methods to deal with, such as a kernel method (Jäkel et al., 2008). Quantum cognition models of similarity also substantially reduced the violations of triangle inequality compared to classical distance models (Epping et al., 2023). 

The precise characterization of the mathematical characterization and formulation of qualia similarity is one of the open areas of the research. 

35 

Section 5: Mathematical and Computational Approaches to Study Consciousness | Chapter 5.4: The Qualia Structure Paradigm 

## **References** 

Abramov, I., Gordon, J., & Chan, H. (1991). Color appearance in the peripheral retina: Effects of stimulus size. _Journal of the Optical Society of America, A, Optics, Image & Science_ , _8_ (2), 404–414. https://doi.org/10.1364/JOSAA.8.000404 

Albantakis, L. (2023, October 20). _IIT criticisms and replies (a non-exhaustive list)_ . Conscious(Ness) Realist. https://consciousnessrealist.com/IIT-criticism-replies/ 

Albantakis, L., Barbosa, L., Findlay, G., Grasso, M., Haun, A. M., Marshall, W., Mayner, W. G. P., Zaeemzadeh, A., Boly, M., Juel, B. E., Sasai, S., Fujii, K., David, I., Hendren, J., Lang, J. P., & Tononi, G. (2023). Integrated information theory (IIT) 4.0: Formulating the properties of phenomenal existence in physical terms. _PLOS Computational Biology_ , _19_ (10), e1011465. https://doi.org/10.1371/journal.pcbi.1011465 

Alvarez-Melis, D., & Jaakkola, T. S. (2018). Gromov-Wasserstein Alignment of Word Embedding Spaces. _arXiv:1809.00013 [Cs]_ . http://arxiv.org/abs/1809.00013 

Anstis, S. (1998). Picturing Peripheral Acuity. _Perception_ , _27_ (7), 817–825. https://doi.org/10.1068/p270817 

Awodey, S. (2010). _Category theory_ (2nd ed). Oxford University Press. 

Balduzzi, D., & Tononi, G. (2009). Qualia: The geometry of integrated information. _PLoS Comput Biol_ , _5_ (8), e1000462. https://doi.org/10.1371/journal.pcbi.1000462 

Barrett, A. B., & Seth, A. K. (2011). Practical measures of integrated information for timeseries data. _PLoS Comput Biol_ , _7_ (1), e1001052. https://doi.org/10.1371/journal.pcbi.1001052 

Binz, M., & Schulz, E. (2023). Using cognitive psychology to understand GPT-3. _Proceedings of the National Academy of Sciences_ , _120_ (6), e2218523120. https://doi.org/10.1073/pnas.2218523120 

Boly, M., Massimini, M., Tsuchiya, N., Postle, B. R., Koch, C., & Tononi, G. (2017). Are the Neural Correlates of Consciousness in the Front or in the Back of the Cerebral Cortex? Clinical and Neuroimaging Evidence. _J Neurosci_ , _37_ (40), 9603–9613. https://doi.org/10.1523/JNEUROSCI.3218-16.2017 

36 

Section 5: Mathematical and Computational Approaches to Study Consciousness | Chapter 5.4: The Qualia Structure Paradigm 

Bradley, T.-D. (2017). _The Yoneda Perspective_ . https://www.math3ma.com/blog/the-yonedaperspective 

Bridges, D., Pitiot, A., MacAskill, M. R., & Peirce, J. W. (2020). The timing mega-study: Comparing a range of experiment generators, both lab-based and online. _PeerJ_ , _8_ , e9414. https://doi.org/10.7717/peerj.9414 

Brouwer, G. J., & Heeger, D. J. (2009). Decoding and Reconstructing Color from Responses in Human Visual Cortex. _The Journal of Neuroscience_ , _29_ (44), 13992–14003. https://doi.org/10.1523/JNEUROSCI.3577-09.2009 

Brouwer, G. J., & Heeger, D. J. (2013). Categorical Clustering of the Neural Representation of Color. _The Journal of Neuroscience_ , _33_ (39), 15454–15465. https://doi.org/10.1523/JNEUROSCI.2472-13.2013 

Bubeck, S., Chandrasekaran, V., Eldan, R., Gehrke, J., Horvitz, E., Kamar, E., Lee, P., Lee, Y. T., Li, Y., Lundberg, S., Nori, H., Palangi, H., Ribeiro, M. T., & Zhang, Y. (2023). _Sparks of Artificial General Intelligence: Early experiments with GPT-4_ (arXiv:2303.12712). arXiv. https://doi.org/10.48550/arXiv.2303.12712 

Butlin, P., Long, R., Elmoznino, E., Bengio, Y., Birch, J., Constant, A., Deane, G., Fleming, S. M., Frith, C., Ji, X., Kanai, R., Klein, C., Lindsay, G., Michel, M., Mudrik, L., Peters, M. A. K., Schwitzgebel, E., Simon, J., & VanRullen, R. (2023). _Consciousness in Artificial Intelligence: Insights from the Science of Consciousness_ (arXiv:2308.08708). arXiv. http://arxiv.org/abs/2308.08708 

Carroll, S., & Dennett, D. C. (Directors). (2020). _Daniel Dennett on minds, patterns, and the scientific image – Sean Carroll (No. 78)._ (78) [Broadcast]. https://www.preposterousuniverse.com/podcast/2020/01/06/78-daniel-dennett-on-mindspatterns-and-the-scientific-image/ 

Chalmers, D. J. (1996). _The conscious mind_ (白楊社, Trans.). OUP. 

Chalmers, D. J. (2003). Consciousness and its place in nature. _The Blackwell Guide to Philosophy of Mind_ , 102–142. 

37 

Section 5: Mathematical and Computational Approaches to Study Consciousness | Chapter 5.4: The Qualia Structure Paradigm 

Chater, N. (2018). _The mind is flat: The illusion of mental depth and the improvised mind_ . Penguin UK. 

Cheng, E. (2022). _The Joy of Abstraction An Exploration of Math, Category Theory, and Life_ . Cambridge University Press. 

Chuyin, Z., Koh, Z. H., Gallagher, R., Nishimoto, S., & Tsuchiya, N. (2022). What can we experience and report on a rapidly presented image? Intersubjective measures of specificity of freely reported contents of consciousness [version 2; peer review: 2 approved]. _F1000Research_ , _11_ (69), 34. https://doi.org/10.12688/f1000research.75364.2 

Cliff, O. M., Bryant, A. G., Lizier, J. T., Tsuchiya, N., & Fulcher, B. D. (2023). Unifying pairwise interactions in complex dynamics. _Nature Computational Science_ . https://doi.org/10.1038/s43588-023-00519-x 

Cohen, M. A., Botch, T. L., & Robertson, C. E. (2020). The limits of color awareness during active, real-world vision. _Proceedings of the National Academy of Sciences_ , _117_ (24), 13821– 13827. https://doi.org/10.1073/pnas.1922294117 

Cohen, M. A., & Rubenstein, J. (2020). How much color do we see in the blink of an eye? _Cognition_ , _200_ , 104268. https://doi.org/10.1016/j.cognition.2020.104268 

Crump, M. J. C., McDonnell, J. V., & Gureckis, T. M. (2013). Evaluating Amazon’s Mechanical Turk as a Tool for Experimental Behavioral Research. _PLOS ONE_ , _8_ (3), e57410. https://doi.org/10.1371/journal.pone.0057410 

Curcio, C. A., Sloan, K. R., Kalina, R. E., & Hendrickson, A. E. (1990). Human photoreceptor topography. _The Journal of Comparative Neurology_ , _292_ (4), 497–523. https://doi.org/10.1002/cne.902920402 

Del Pin, S. H., Skóra, Z., Sandberg, K., Overgaard, M., & Wierzchoń, M. (2020). Comparing theories of consciousness: Object position, not probe modality, reliably influences experience and accuracy in object recognition tasks. _Consciousness and Cognition_ , _84_ , 102990. https://doi.org/10.1016/j.concog.2020.102990 

Dennett, D. C. (1988). Quining qualia. In A. J. Marcel & E. Bisiach (Eds.), _Consciousness in_ 

38 

Section 5: Mathematical and Computational Approaches to Study Consciousness | Chapter 5.4: The Qualia Structure Paradigm 

_Contemporary Science_ (pp. 42–77). Clarendon Press/Oxford University Press. 

Doerig, A., Schurger, A., & Herzog, M. H. (2021). Hard criteria for empirical theories of consciousness. _Cognitive Neuroscience_ , _12_ (2), 41–62. 

https://doi.org/10.1080/17588928.2020.1772214 

Doerig, A., Schurger, A., Hess, K., & Herzog, M. H. (2019). The unfolding argument: Why IIT and other causal structure theories cannot explain consciousness. _Consciousness and Cognition_ , _72_ , 49–59. 

Eilenberg, S., & Mac Lane, S. (1945). General Theory of Natural Equivalences. _Transactions of the American Mathematical Society_ , 231–294. 

Ellia, F., & Tsuchiya, N. (2024). _Beyond Accommodation: On the Structural Turn in Computational Functionalist Theories of Consciousness_ . OSF. https://doi.org/10.31234/osf.io/qc5ty 

Epping, G. P., Fisher, E. L., Zeleznikow‐Johnston, A. M., Pothos, E. M., & Tsuchiya, N. (2023). A Quantum Geometric Framework for Modeling Color Similarity Judgments. _Cognitive Science_ , _47_ (1). https://doi.org/10.1111/cogs.13231 

Fekete, T., & Edelman, S. (2011). Towards a computational theory of experience. _Consciousness and Cognition_ , _20_ (3), 807–827. https://doi.org/10.1016/j.concog.2011.02.010 

Fink, S. B., Lyre, H., & Kob, L. (2021). A structural constraint on neural correlates of consciousness. _Philosophy and the Mind Sciences_ , _2_ . https://doi.org/10.33735/phimisci.2021.79 

Fleming, S. M., & Shea, N. (2024). Quality space computations for consciousness. _Trends in Cognitive Sciences_ . https://doi.org/10.1016/j.tics.2024.06.007 

Fong, B., & Spivak, D. I. (2019). _An Invitation to Applied Category Theory: Seven Sketches in Compositionality_ (1st ed.). Cambridge University Press. https://doi.org/10.1017/9781108668804 

Forbes, S. H., & Plunkett, K. (2023). Colour perception changes with basic colour word comprehension. _Developmental Science_ , _26_ (6), e13406. https://doi.org/10.1111/desc.13406 

39 

Section 5: Mathematical and Computational Approaches to Study Consciousness | Chapter 5.4: The Qualia Structure Paradigm 

Fox, K. C. R., Shi, L., Baek, S., Raccah, O., Foster, B. L., Saha, S., Margulies, D. S., Kucyi, A., & Parvizi, J. (2020). Intrinsic network architecture predicts the effects elicited by intracranial electrical stimulation of the human brain. _Nature Human Behaviour_ , _4_ (10), 1039– 1052. https://doi.org/10.1038/s41562-020-0910-1 

Frankish, K. (2016). Illusionism as a Theory of Consciousness. _Journal of Consciousness Studies_ , _23_ (11–12), 11–39. 

Frassle, S., Sommer, J., Jansen, A., Naber, M., & Einhauser, W. (2014). Binocular Rivalry: Frontal Activity Relates to Introspection and Action But Not to Perception. _Journal of Neuroscience_ , _34_ (5), 1738–1747. https://doi.org/10.1523/JNEUROSCI.4403-13.2014 

Gasparri, L., & Marconi, D. (2015). _Word Meaning_ . https://seop.illc.uva.nl/entries/wordmeaning/#pagetopright 

Giron, C., Lau, H., & Knotts, J. D. (2018). _Are Open Interviews Superior to Button Presses? A Commentary on Haun et al. (2017)_ . 

Goldblatt, R. (2014). _Topoi: The categorial analysis of logic_ (Vol. 98). Elsevier. 

Gomez-Marin, A., & Seth, A. K. (2025). A science of consciousness beyond pseudo-science and pseudo-consciousness. _Nature Neuroscience_ , 1–4. https://doi.org/10.1038/s41593-02501913-6 

Hansen, T., Pracejus, L., & Gegenfurtner, K. R. (2009). Color perception in the intermediate periphery of the visual field. _Journal of Vision_ , _9_ (4), 26–26. https://doi.org/10.1167/9.4.26 

Haun, A., Kawasaki, H., Kovach, C., Oya, H., Howard, M. A., Adolphs, R., & Tsuchiya, N. (2017). Conscious perception as integrated information patterns in human electrocorticography. _eNeuro_ , doi: 10.1101/039032. 

Haun, A. M. (2021). What is visible across the visual field? _Neuroscience of Consciousness_ , _2021_ (1), niab006. https://doi.org/10.1093/nc/niab006 

Haun, A. M., Oizumi, M., Kovach, C. K., Kawasaki, H., Oya, H., Howard, M. A., Adolphs, R., & Tsuchiya, N. (2017). Conscious Perception as Integrated Information Patterns in Human Electrocorticography. _Eneuro_ , _4_ (5), ENEURO.0085-17.2017. 

40 

Section 5: Mathematical and Computational Approaches to Study Consciousness | Chapter 5.4: The Qualia Structure Paradigm 

https://doi.org/10.1523/ENEURO.0085-17.2017 

Haun, A., & Tononi, G. (2019). Why Does Space Feel the Way it Does? Towards a Principled Account of Spatial Experience. _Entropy_ , _21_ (12), 1160. 

Hebart, M. N., Zheng, C. Y., Pereira, F., & Baker, C. I. (2020). Revealing the multidimensional mental representations of natural objects underlying human similarity judgements. _Nature Human Behaviour_ , _4_ (11), 1173–1185. https://doi.org/10.1038/s41562-020-00951-3 

Herzog, M. H., Schurger, A., & Doerig, A. (2022). First-person experience cannot rescue causal structure theories from the unfolding argument. _Consciousness and Cognition_ , _98_ , 103261. https://doi.org/10.1016/j.concog.2021.103261 

Hidaka, S., & Oizumi, M. (2018). Fast and exact search for the partition with minimal information loss. _PLOS ONE_ , _13_ (9), e0201126. https://doi.org/10.1371/journal.pone.0201126 

Hirao, T., Miyamae, M., Matsuyoshi, D., Inoue, R., Takado, Y., Obata, T., Higuchi, M., Tsuchiya, N., & Yamada, M. (2024). _A neuroimaging dataset during sequential color qualia similarity judgments with and without reports_ (p. 2024.05.16.594267). bioRxiv. https://doi.org/10.1101/2024.05.16.594267 

Hirao, T., Miyamae, M., Matsuyoshi, D., Inoue, R., Takado, Y., Obata, T., Higuchi, M., Tsuchiya, N., & Yamada, M. (2025). A neuroimaging dataset during sequential color qualia similarity judgments with and without reports. _Scientific Data_ , _12_ (1), 389. https://doi.org/10.1038/s41597-025-04511-0 

Jäkel, F., Schölkopf, B., & Wichmann, F. A. (2008). Similarity, kernels, and the triangle inequality. _Journal of Mathematical Psychology_ , _52_ (5), 297–303. https://doi.org/10.1016/j.jmp.2008.03.001 

John C. Baez, & Mike Stay. (2009). Physics, Topology, Logic and Computation: A Rosetta Stone. _Arxiv_ . 

Kahneman, D. (2011). _Thinking, fast and slow_ . Macmillan. 

Kanai, R., & Tsuchiya, N. (2012). Qualia. _Curr Biol_ , _22_ (10), R392-6. https://doi.org/10.1016/j.cub.2012.03.033 

41 

Section 5: Mathematical and Computational Approaches to Study Consciousness | Chapter 5.4: The Qualia Structure Paradigm 

Kawakita, G., Zeleznikow-Johnston, A., Takeda, K., Tsuchiya, N., & Oizumi, M. (2025). _Is my “red” your “red”?: Unsupervised alignment of qualia structures via optimal transport_ . https://doi.org/10.31234/osf.io/h3pqm 

Kawakita, G., Zeleznikow-Johnston, A., Tsuchiya, N., & Oizumi, M. (2024). Gromov– Wasserstein unsupervised alignment reveals structural correspondences between the color similarity structures of humans and large language models. _Scientific Reports_ , _14_ (1), 15917. https://doi.org/10.1038/s41598-024-65604-1 

Kelly, G. M. (1982). _Basic Concepts of Enriched Category Theory_ . Cambridge University Press. 

Kleiner, J. (2020). Mathematical Models of Consciousness. _Entropy_ , _22_ (6), 609. https://doi.org/10.3390/e22060609 

Kleiner, J. (2024). Towards a structural turn in consciousness science. _Consciousness and Cognition_ , _119_ , 103653. https://doi.org/10.1016/j.concog.2024.103653 

Klincewicz, M., Cheng, T., Schmitz, M., Sebastián, M. Á., & Snyder, J. S. (2025). What makes a theory of consciousness unscientific? _Nature Neuroscience_ , 1–5. https://doi.org/10.1038/s41593-025-01881-x 

Koch, C., Massimini, M., Boly, M., & Tononi, G. (2016). Neural correlates of consciousness: Progress and problems. _Nat Rev Neuro_ , _17_ (5), 307–321. https://doi.org/10.1038/nrn.2016.22 

Kriegeskorte, N., & Mur, M. (2012). Inverse MDS: Inferring Dissimilarity Structure from Multiple Item Arrangements. _Frontiers in Psychology_ , _3_ . https://doi.org/10.3389/fpsyg.2012.00245 

Kuhn, R. L. (2024). A landscape of consciousness: Toward a taxonomy of explanations and implications. _Progress in Biophysics and Molecular Biology_ , _190_ , 28–169. https://doi.org/10.1016/j.pbiomolbio.2023.12.003 

Ladyman, J., Ross, D., Spurrett, D., & Collier, J. G. (2007). _Every thing must go: Metaphysics naturalized_ . Oxford University Press. 

Lamme, V. A. (2006). Towards a true neural stance on consciousness. _Trends in Cognitive_ 

42 

Section 5: Mathematical and Computational Approaches to Study Consciousness | Chapter 5.4: The Qualia Structure Paradigm 

_Sciences_ , _10_ (11), 494–501. 

Laudisa, F., & Rovelli, C. (2021). Relational Quantum Mechanics. In E. N. Zalta (Ed.), _The Stanford Encyclopedia of Philosophy_ (Winter 2021). Metaphysics Research Lab, Stanford University. https://plato.stanford.edu/archives/win2021/entries/qm-relational/ 

Lawvere, F. W. (1973). Metric spaces, generalized logic, and closed categories. _Rendiconti Del Seminario Matématico e Fisico Di Milano_ , _43_ (1), 135–166. 

Lawvere, F. W., & Schanuel, S. H. (2009). _Conceptual mathematics: A first introduction to categories_ . Cambridge University Press. 

Lee, A. Y. (2021). Modeling Mental Qualities. _The Philosophical Review_ , _130_ (2), 263–298. https://doi.org/10.1215/00318108-8809919 

Lee-Youngzie, Z., Tsuchiya, N., & Monti, M. M. (2024). _Towards a Mathematical Structure of Global Phenomenal Consciousness_ . OSF. https://doi.org/10.31234/osf.io/2u37y 

Leinster, T. (2014). _Basic category theory_ . Cambridge University Press. 

Leinster, T. (2024a). _Entropy and Diversity: The Axiomatic Approach_ (arXiv:2012.02113). arXiv. https://doi.org/10.48550/arXiv.2012.02113 

Leinster, T. (2024b). _Galois Theory_ (arXiv:2408.07499). arXiv. https://doi.org/10.48550/arXiv.2408.07499 

Leung, A., Cohen, D., van Swinderen, B., & Tsuchiya, N. (2021). Integrated information structure collapses with anesthetic loss of conscious arousal in Drosophila melanogaster. _PLOS Computational Biology_ , _17_ (2), e1008722. https://doi.org/10.1371/journal.pcbi.1008722 

Li, Q., Joo, S. J., Yeatman, J. D., & Reinecke, K. (2020). Controlling for Participants’ Viewing Distance in Large-Scale, Psychophysical Online Experiments Using a Virtual Chinrest. _Scientific Reports_ , _10_ (1), 904. https://doi.org/10.1038/s41598-019-57204-1 

Lin, L., Naotsugu, T., & Zhang, C. (2023, July). _Qualia Structure Meeting presentation: Emotion video similarity task_ . Zenodo. https://doi.org/10.5281/zenodo.8151547 

Loorits, K. (2014). Structural qualia: A solution to the hard problem of consciousness. _Frontiers_ 

43 

Section 5: Mathematical and Computational Approaches to Study Consciousness | Chapter 5.4: The Qualia Structure Paradigm 

_in Psychology_ , _5_ . https://doi.org/10.3389/fpsyg.2014.00237 

Lumer, E. D., & Rees, G. (1999). Covariation of activity in visual and prefrontal cortex associated with subjective visual perception. _Proc Natl Acad Sci U S A_ , _96_ (4), 1669–1673. 

Mac Lane, S. (1998). Categories for the working mathematician. 1998. _Graduate Texts in Mathematics_ , _5_ . 

Marjieh, R., Sucholutsky, I., van Rijn, P., Jacoby, N., & Griffiths, T. L. (2023). _Large language models predict human sensory judgments across six modalities_ (arXiv:2302.01308). arXiv. https://doi.org/10.48550/arXiv.2302.01308 

Mashour, G. A., Roelfsema, P., Changeux, J.-P., & Dehaene, S. (2020). Conscious Processing and the Global Neuronal Workspace Hypothesis. _Neuron_ , _105_ (5), 776–798. https://doi.org/10.1016/j.neuron.2020.01.026 Mediano, P. A. M., Rosas, F. E., Bor, D., Seth, A. K., & Barrett, A. B. (2022). The strength of weak integrated information theory. _Trends in Cognitive Sciences_ . https://doi.org/10.1016/j.tics.2022.04.008 Mediano, P., Seth, A., & Barrett, A. (2018). Measuring Integrated Information: Comparison of Candidate Measures in Theory and Simulation. _Entropy_ , _21_ (1), 17. https://doi.org/10.3390/e21010017 

Mémoli, F. (2011). Gromov–Wasserstein Distances and the Metric Approach to Object Matching. _Foundations of Computational Mathematics_ , _11_ (4), 417–487. https://doi.org/10.1007/s10208-011-9093-5 

Moriguchi, Y., Watanabe, R., Sakata, C., Zeleznikow-Johnston, A., Wang, J., Saji, N., & Tsuchiya, N. (2024). _Comparing color qualia structures through a novel similarity task in young children versus adults_ . https://doi.org/10.31234/osf.io/wdcu7 

Moriguchi, Y., Watanabe, R., Sakata, C., Zeleznikow-Johnston, A., Wang, J., Saji, N., & Tsuchiya, N. (2025). Comparing color qualia structures through a similarity task in young children versus adults. _Proceedings of the National Academy of Sciences_ , _122_ (11), e2415346122. https://doi.org/10.1073/pnas.2415346122 

44 

Section 5: Mathematical and Computational Approaches to Study Consciousness | Chapter 5.4: The Qualia Structure Paradigm 

Nagel, T. (1974). What Is It Like to Be a Bat? _The Philosophical Reveiw_ , _83_ (4), 435–450. 

Oizumi, M., Albantakis, L., & Tononi, G. (2014). From the phenomenology to the mechanisms of consciousness: Integrated Information Theory 3.0. _PLoS Computational Biology_ , _10_ (5), e1003588. https://doi.org/10.1371/journal.pcbi.1003588 

Oizumi, M., Amari, S., Yanagawa, T., Fujii, N., & Tsuchiya, N. (2016). Measuring Integrated Information from the Decoding Perspective. _PLoS Comp_ , _12_ (1), e1004654. https://doi.org/10.1371/journal.pcbi.1004654 

Oizumi, M., Tsuchiya, N., & Amari, S. I. (2016). Unified framework for information integration based on information geometry. _PNAS_ , _113_ (51), 14817–14822. https://doi.org/10.1073/pnas.1603583113 

Olcese, U., Muckli, L., Boly, M., Hohwy, J., Corcoran, A. W., Dorman, R., Haun, A., Yuste, R., Cavanagh, P., Peli, E., Kovacs, G., Takahashi, K., Fiorilli, J., Quero, S. P., Abbatecola, C., Petro, L., Monai, E., Cruz, B. M. M. de la, Hwang, D., … Pennartz, C. (2024). _Accelerating research on consciousness: An adversarial collaboration to test contrasting predictions of the Integrated Information Theory and Predictive Processing accounts of consciousness - version 2_ . https://doi.org/10.17605/OSF.IO/4RN85 

Palmer, S. E. (1999). Color, consciousness, and the isomorphism constraint. _BEHAVIORAL AND BRAIN SCIENCES_ , 67. 

Penfield, W., & Rasmussen, T. (1950). _The cerebral cortex of man; a clinical study of localization of function_ (pp. xv, 248). Macmillan. 

Phillips, S. (2018). Going Beyond the Data as the Patching (Sheaving) of Local Knowledge. _Frontiers in Psychology_ , _9_ , 1926. https://doi.org/10.3389/fpsyg.2018.01926 

Phillips, S. (2020). Sheaving—A universal construction for semantic compositionality. _Philosophical Transactions of the Royal Society B: Biological Sciences_ , _375_ (1791), 20190303. https://doi.org/10.1098/rstb.2019.0303 

Phillips, S. (2024). A category theory perspective on the Language of Thought: LoT is universal. _Frontiers in Psychology_ , _15_ . https://doi.org/10.3389/fpsyg.2024.1361580 

45 

Section 5: Mathematical and Computational Approaches to Study Consciousness | Chapter 5.4: The Qualia Structure Paradigm 

Pitchford, N., & Mullen, K. (2003). The development of conceptual colour categories in preschool children: Influence of perceptual categorization. _Visual Cognition_ , _10_ (1), 51–77. https://doi.org/10.1080/713756669 

Pothos, E. M., Busemeyer, J. R., & Trueblood, J. S. (2013). A quantum geometric model of similarity. _Psychological Review_ , _120_ (3), 679–696. https://doi.org/10.1037/a0033142 

Prentner, R. (2019). Consciousness and topologically structured phenomenal spaces. _Consciousness and Cognition_ , _70_ , 25–38. https://doi.org/10.1016/j.concog.2019.02.002 

Qianchen, L., Gallagher, R. M., & Tsuchiya, N. (2022). How much can we differentiate at a brief glance: Revealing the truer limit in conscious contents through the massive report paradigm (MRP). _R. Soc. Open Sci._ , _9_ (210394), 26. https://doi.org/10.1098/rsos.210394 

Ramachandran, V. S., & Blakeslee, S. (1998). _Phantoms in the Brain: Probing the Mysteries of the Human Mind_ . William Morrow. 

Riehl, E. (2017). Category theory in context. _Dover Publications_ . 

Roads, B. D., & Love, B. C. (2024). Modeling Similarity and Psychological Space. _Annual Review of Psychology_ , _75_ (1), 215–240. https://doi.org/10.1146/annurev-psych-040323-115131 

Robinson, M. (2014). _Topological Signal Processing_ . Springer Berlin Heidelberg. https://doi.org/10.1007/978-3-642-36104-3 

Rosch, E. (1975). Cognitive reference points. _Cognitive Psychology_ , _7_ (4), 532–547. https://doi.org/10.1016/0010-0285(75)90021-3 

Rosenthal, D. (2015). Quality Spaces and Sensory Modalities. In P. Coates & S. Coleman (Eds.), _Phenomenal Qualities_ (pp. 33–65). Oxford University Press. https://doi.org/10.1093/acprof:oso/9780198712718.003.0002 

Rosenthal, I. A., Singh, S. R., Hermann, K. L., Pantazis, D., & Conway, B. R. (2021). Color Space Geometry Uncovered with Magnetoencephalography. _Current Biology_ , _31_ (3), 515526.e5. https://doi.org/10.1016/j.cub.2020.10.062 

Rosiak, D. (2022). _Sheaf theory through examples_ . The MIT Press. 

46 

Section 5: Mathematical and Computational Approaches to Study Consciousness | Chapter 5.4: The Qualia Structure Paradigm 

Rowe, E., Takeda, K., Oizumi, M., D’Souza, J., Van Boxtel, J., & Tsuchiya, N. (2024). _Qualia structures collapse for geometric shapes, but not faces, when spatial attention is withdrawn_ . https://doi.org/10.31234/osf.io/x3pcn 

Saji, N., Imai, M., & Asano, M. (2020). Acquisition of the Meaning of the Word _Orange_ Requires Understanding of the Meanings of _Red_ , _Pink_ , and _Purple_ : Constructing a Lexicon as a Connected System. _Cognitive Science_ , _44_ (1). https://doi.org/10.1111/cogs.12813 

Sasaki, M., Takeda, K., Abe, K., & Oizumi, M. (2023). _Toolbox for Gromov-Wasserstein optimal transport: Application to unsupervised alignment in neuroscience_ (p. 2023.09.15.558038). bioRxiv. https://doi.org/10.1101/2023.09.15.558038 

Scerri, E. R., & Worrall, J. (2001). Prediction and the periodic table. _Studies in History and Philosophy of Science Part A_ , _32_ (3), 407–452. https://doi.org/10.1016/S0039-3681(01)000231 

Seth, A. K., & Bayne, T. (2022). Theories of consciousness. _Nature Reviews Neuroscience_ , _23_ (7), 439–452. https://doi.org/10.1038/s41583-022-00587-4 

Sharot, T. (2017). _The influential mind: What the brain reveals about our power to change others_ . Henry Holt. 

Sheehan, K. B. (2018). Crowdsourcing research: Data collection with Amazon’s Mechanical Turk. _Communication Monographs_ , _85_ (1), 140–156. 

https://doi.org/10.1080/03637751.2017.1342043 

Shepard, R. N. (1982). Geometrical Approximations to the Structure of Musical Pitch. _PSYCHOLOGICAL REVIEW_ . 

Shepard, R. N., & Cooper, L. A. (1992). Representation of Colors in the Blind, Color-Blind, and Normally Sighted. _Psychological Science_ , _3_ (2), 97–104. https://doi.org/10.1111/j.14679280.1992.tb00006.x 

Song, C., Haun, A. M., & Tononi, G. (2017). Plasticity in the Structure of Visual Space. _Eneuro_ , _4_ (3), ENEURO.0080-17.2017. https://doi.org/10.1523/ENEURO.0080-17.2017 

Spivak, D. I. (2014). _Category theory for the sciences_ . MIT Press. 

47 

Section 5: Mathematical and Computational Approaches to Study Consciousness | Chapter 5.4: The Qualia Structure Paradigm 

Stanley, R. P. (1999). Qualia space. _Journal of Consciousness Studies_ , _6_ (1), 49–60. 

Tegmark, M. (2016). Improved Measures of Integrated Information. _PLoS Comput Biol_ , _12_ (11), e1005123. https://doi.org/10.1371/journal.pcbi.1005123 

Thual, A., Tran, H., Zemskova, T., Courty, N., Flamary, R., Dehaene, S., & Thirion, B. (2022). _Aligning individual brains with Fused Unbalanced Gromov-Wasserstein_ (arXiv:2206.09398). arXiv. http://arxiv.org/abs/2206.09398 

Toker, D., & Sommer, F. (2016). Moving Past the Minimum Information Partition: How To Quickly and Accurately Calculate Integrated Information. _arXiv.Org_ , 1–21. 

Tononi, G. (2004). An information integration theory of consciousness. _BMC Neurosci_ , _5_ , 42. 

Tononi, G., Albantakis, L., Barbosa, L., Boly, M., Cirelli, C., Comolatti, R., Ellia, F., Findlay, G., Casali, A. G., Grasso, M., Haun, A. M., Hendren, J., Hoel, E., Koch, C., Maier, A., Marshall, W., Massimini, M., Mayner, W. G., Oizumi, M., … Zaeemzadeh, A. (2025). Consciousness or pseudo-consciousness? A clash of two paradigms. _Nature Neuroscience_ , 1–9. https://doi.org/10.1038/s41593-025-01880-y 

Tononi, G., Boly, M., Massimini, M., & Koch, C. (2016). Integrated information theory: From consciousness to its physical substrate. _Nat Rev Neuro_ , _17_ (7), 450–461. https://doi.org/10.1038/nrn.2016.44 

Tsuchiya, N. (2017). What is it like to be a bat?"—A pathway to the answer from the Integrated Information Theory. _Philosophy Compass_ , e12407. https://doi.org/DOI 10.1111/phc3.12407 

Tsuchiya, N., Andrillon, T., & Haun, A. (2020). A reply to “the unfolding argument”: Beyond functionalism/behaviorism and towards a science of causal structure theories of consciousness. _Consciousness and Cognition_ , _79_ , 102877. https://doi.org/10.1016/j.concog.2020.102877 

Tsuchiya, N., Bruza, P. D., Yamada, M., Saigo, H., & Pothos, E. (2024). A Quantum-like Qualia hypothesis: From Quantum Cognition to Quantum Perception. _Front Psychol_ . https://doi.org/10.31234/osf.io/9m5yp 

Tsuchiya, N., Phillips, S., & Saigo, H. (2022). Enriched category as a model of qualia structure based on similarity judgements. _Consciousness and Cognition_ , _101_ , 103319. 

48 

Section 5: Mathematical and Computational Approaches to Study Consciousness | Chapter 5.4: The Qualia Structure Paradigm 

https://doi.org/10.1016/j.concog.2022.103319 

Tsuchiya, N., & Saigo, H. (2021). A relational approach to consciousness: Categories of level and contents of consciousness. _Neuroscience of Consciousness_ , _2021_ (2). https://doi.org/10.1093/nc/niab034 

Tsuchiya, N., Saigo, H., & Phillips, S. (2023). An adjunction hypothesis between qualia and reports. _Frontiers in Psychology_ , _13_ . 

https://www.frontiersin.org/articles/10.3389/fpsyg.2022.1053977 

Tsuchiya, N., Taguchi, S., & Saigo, H. (2016). Using category theory to assess the relationship between consciousness and integrated information theory. _Neuroscience Research_ , _107_ , 1–7. https://doi.org/10.1016/j.neures.2015.12.007 

Tsuchiya, N., Wilke, M., Frässle, S., & Lamme, V. A. (2015). No-Report Paradigms: Extracting the True Neural Correlates of Consciousness. _TICS_ , _19_ (12), 757–770. 

Tversky, A. (1977). Features of similarity. _Psychological Review_ , _84_ (4), 327. https://doi.org/10.1037/0033-295X.84.4.327 

Tye, M. (2021). Qualia. In E. N. Zalta (Ed.), _The Stanford Encyclopedia of Philosophy_ (Fall 2021). Metaphysics Research Lab, Stanford University. https://plato.stanford.edu/archives/fall2021/entries/qualia/ 

Tyler, C. W. (2015). Peripheral Color Demo. _I-Perception_ , _6_ (6), 204166951561367. https://doi.org/10.1177/2041669515613671 

Usher, M., Negro, N., Jacobson, H., & Tsuchiya, N. (2023). When philosophical nuance matters: Safeguarding consciousness research from restrictive assumptions. _Frontiers in Psychology_ , _14_ , 1306023. https://doi.org/10.3389/fpsyg.2023.1306023 

Van Gulick, R. (2022). Consciousness. In E. N. Zalta & U. Nodelman (Eds.), _The Stanford Encyclopedia of Philosophy_ (Winter 2022). Metaphysics Research Lab, Stanford University. https://plato.stanford.edu/archives/win2022/entries/consciousness/ 

Willerton. (2021, June 6). _Optimal Transport and Enriched Categories I | The n-Category Café_ . https://golem.ph.utexas.edu/category/2021/06/duality_in_transport_problems.html 

49 

Section 5: Mathematical and Computational Approaches to Study Consciousness | Chapter 5.4: The Qualia Structure Paradigm 

Zeleznikow-Johnston, A., Aizawa, Y., Yamada, M., & Tsuchiya, N. (2023). Are Color Experiences the Same across the Visual Field? _Journal of Cognitive Neuroscience_ , 1–34. https://doi.org/10.1162/jocn_a_01962 

50 

