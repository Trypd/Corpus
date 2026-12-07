# **Exploring Consciousness in LLMs: A Systematic Survey of Theories, Implementations, and Frontier Risks** 

**Sirui Chen**<sup>**1,2,5***</sup> **, Shuqin Ma**<sup>**3***</sup> **, Shu Yu**<sup>**1,3,4**</sup> **, Hanwang Zhang**<sup>**5**</sup> , **Shengjie Zhao**<sup>**2**</sup> , **Chaochao Lu**<sup>**1,4**†</sup> 

1Shanghai Artificial Intelligence Laboratory, 2Tongji University, 3Fudan University, 

4Shanghai Innovation Institute, 5Nanyang Technological University 

chensirui@pjlab.org.cn, 23110160046@m.fudan.edu.cn, luchaochao@pjlab.org.cn 

## **Abstract** 

Consciousness stands as one of the most profound and distinguishing features of the human mind, fundamentally shaping our understanding of existence and agency. As large language models (LLMs) develop at an unprecedented pace, questions concerning intelligence and consciousness have become increasingly significant. However, discourse on LLM consciousness remains largely unexplored territory. In this paper, we first clarify frequently conflated terminologies (e.g., LLM consciousness and LLM awareness). Then, we systematically organize and synthesize existing research on LLM consciousness from both theoretical and empirical perspectives. Furthermore, we highlight potential frontier risks that conscious LLMs might introduce. Finally, we discuss current challenges and outline future directions in this emerging field. The references discussed in this paper are organized at https://github.com/OpenCausaLab/ Awesome-LLM-Consciousness. 

## **1 Introduction** 

LLMs have already demonstrated remarkable capabilities across numerous fields, including mathematical reasoning (Yu et al., 2024), logical reasoning (Cheng et al., 2025b), and code generation (Zhuo et al., 2025). Recent studies have even revealed LLM’s behaviors like deception (Wu et al., 2025), sycophancy (Sharma et al., 2024), passing the Turing test (Jones and Bergen, 2024, 2025), and strategic goal-seeking or harm avoidance (Keeling et al., 2024) – actions that bring into question the nature of intelligence. These phenomena signal more than just expanded model capabilities; they underscore an important and urgent question: _Does LLM possess the potential to develop consciousness akin to that of humans?_ 

> *Equal contribution. 

While exploring LLM consciousness is pressing, it currently faces four main challenges: ❶ Lack of consensus: We still lack a definitive theory of human consciousness (with at least nine competing theories (Butlin et al., 2023)), making it even harder to define or understand consciousness in LLMs. ❷ Theoretical misalignment: Despite various consciousness theories, they struggle to provide clear guidance for LLM consciousness research. ❸ Fragmented empirical research: Relevant empirical findings on LLM consciousness are not yet systematically consolidated. ❹ Unclear risks: The potential frontier risks associated with conscious LLMs still lack a thorough consideration. To this end, this paper begins by providing clear definitions. We then comprehensively survey current LLM consciousness research, spanning its theoretical foundations, practical applications, and associated risks. In Figure 1, we summarize our taxonomy, hoping our work offers an effective framework for deliberating the complex issue of LLM consciousness, thereby guiding future research. 

Our contributions include: 

- To the best of our knowledge, this work offers the first comprehensive investigation into the most frontier research on LLM consciousness. 

- We clearly define and distinguish between LLM Consciousness and LLM Awareness. 

- We systematically categorize existing research on LLM consciousness from both theoretical and empirical perspectives. 

- We explore the frontier risks posed by conscious LLMs, focusing on their definition, relationship to consciousness, evaluations, and mitigation strategies. 

## **2 Foundational Terminologies** 

_Consciousness_ , _self-consciousness_ , and _awareness_ are fundamental yet often conflated concepts. This 

†Corresponding author. 



<!-- Start of picture text -->
RPT (Madaan et al., 2023), IIT (Hoyle, 2024) ET (Butlin et al., 2023),<br>Consciousness Theories (§3.1)<br>GWT (Goldstein and Kirk-Giannini, 2024), C0-C1-C2 (Chen et al., 2024c) PP (Aksyuk, 2023), etc.<br>Theoretical Tools (§3)<br>Belief (Ward et al., 2024), Deception (Ward et al., 2024), Intention (Hammond et al., 2023; Ward et al., 2024),<br>Harm (Richens et al., 2022; Beckers et al., 2022; Dalrymple et al., 2024),<br>Formal Definitions (§3.2)<br>Blameworthiness (Halpern and Kleiman-Weiner, 2018; Hammond et al., 2023),<br>Incentive (Everitt et al., 2021; Hammond et al., 2023), etc.<br>Targeting LLM Consciousness Ding et al. (2023), Gams and Kramar (2024), Chen et al. (2024b), Chen et al. (2024c),<br>(§4.1) Camlin (2025), Kang et al. (2025), etc.<br>◦ Evaluation: FanToM (Kim et al., 2023), BigToM (Gandhi et al., 2023),<br>Hi-ToM (Wu et al., 2023), OpenToM (Xu et al., 2024), PercepToM (Jung et al., 2024),<br>Theory of Mind NegotiationToM (Chan et al., 2024), Multi-Order ToM Q&A (Street et al., 2024), etc.<br>◦ Alignment: SymbolicToM (Sclar et al., 2023), RepBelief (Zhu et al., 2024),<br>Empirical Investigations (§4) SimToM (Wilf et al., 2024), SelfConsciousness (Chen et al., 2024c), etc.<br>Situational Awareness ◦ Evaluation: SA-Bench (Tang et al., 2024a), SAD (Laine et al., 2024), etc.<br>◦ Alignment: SA-evals (Berglund et al., 2023), SituationalLLM (Khan et al., 2025), etc.<br>◦ Evaluation: SelfAware (Yin et al., 2023), KUQ (Amayuelas et al., 2024), etc.<br>Targeting Consciousness-<br>Metacognition ◦ Alignment: MoT (Li and Qiu, 2023), MetaRAG (Zhou et al., 2024),<br>related Capabilities (§4.2)<br>DMC (Didolkar et al., 2024), Idk (Cheng et al., 2024), PGDC (Yin et al., 2024), etc.<br>◦ Evaluation: PlanBench (Valmeekam et al., 2024a), LoTa-Bench (Choi et al., 2024),<br>Sequential Planning TravelPlanner (Xie et al., 2024), MobileBench (Deng et al., 2024), etc.<br>◦ Alignment: PlanGEN (Parmar et al., 2025), KnowAgent (Zhu et al., 2025), etc.<br>◦ Evaluation: LiveIdeaBench (Ruan et al., 2024), etc.<br>Creativity & Innovation ◦ Alignment: NEOGAUGE (Lu et al., 2024b), LLM Discussion (Lu et al., 2024a),<br>Nova (Hu et al., 2024), CoI (Li et al., 2024b), etc.<br>◦ Evaluation: BeHonest (Chern et al., 2024), MASK(Ren et al., 2025), etc.<br>Scheming (§5.1)<br>◦ Mitigation: RepE (Zou et al., 2023), ITI (Li et al., 2023b), etc.<br>Persuasion & Manipulation ◦ Evaluation: PersuSafety (Liu et al., 2025), PMIYC (Bozdag et al., 2025), etc.<br>(§5.2) ◦ Mitigation: Manipulation Fuse (Wilczy´nski et al., 2024), Targeted (Williams et al., 2025), etc.<br>Frontier Risks (§5)<br>◦ Evaluation: ARC Evals(Kinniment et al., 2023) Self-replicating (Pan et al., 2024), etc.<br>Autonomy (§5.3)<br>◦ Mitigation: Safeguarding (Tang et al., 2024b), Self-examination (Zhang et al., 2024), etc.<br>◦ Evaluation: Stegosystem (Motwani et al., 2023), CASE (Motwani et al., 2024), etc.<br>Collusion (§5.4)<br>◦ Mitigation: ICRL&GBRL (Mathew et al., 2024), etc.<br>Large Language Model Consciousness<br><!-- End of picture text -->

Figure 1: Taxonomy of large language model consciousness. 

section examines their distinctions, aiming to provide practical demarcations in the context of LLM. 

### **2.1 Clarifying the Boundaries:** **_Consciousness_ ,** **_Self-Consciousness_ , and** **_Awareness_** 

**_Consciousness_** has been philosophically used to address diverse concepts, including intentionality, sentience, cognition, belief, and subjective experience (Brentano, 1874; Husserl, 1900; Nagel, 1974; Dennett, 1987; Block, 1995; Damasio, 2021). To clarify this complex term, Block (1995) proposes a key distinction: _phenomenal consciousness_ and _access consciousness_ . _Phenomenal consciousness_ denotes the subjective, experiential aspect, spanning sensory perceptions, bodily feelings, emotions, and subjective thought. _Access consciousness_ , in contrast, refers to information that is accessible for cognitive processing, such as reasoning, behavioral control, and verbal reporting. 

**_Self-consciousness_** refers to the realization that one’s experience belongs to oneself; it is a form of consciousness directed inward (Kant, 2024/1781). 

It allows individuals to recognize themselves as distinct entities, capable of reflecting on their own mental states, actions, and experiences (Smith, 2017). 

**_Awareness_** is generally viewed as an aspect of _consciousness_ , pertaining to the ability to perceive stimuli (Dehaene, 2014). It relates closely to _access consciousness_ , as it entails the capacity to utilize or report the perceived information. Evidence from neuroscience shows awareness can exist separately from _consciousness_ (e.g., blindsight (Weiskrantz, 1986)). Based on this, Koch et al. (2016) proposes that awareness is a necessary precondition for consciousness but does not guarantee it. 

### **2.2** **_LLM Consciousness_ vs.** **_LLM Awareness_** 

**_LLM consciousness_** could entail abilities for introspective reflection, explicit self-modeling of states and reasoning, and possibly verbalizing these internal processes. Observable behaviors potentially include: (1) Revising, justifying, or correcting its own reasoning in response to external challenges 

or prompts (Shinn et al., 2023); (2) Identifying and reporting internal contradictions or inconsistencies through self-evaluation (Huang et al., 2022, 2023); (3) Expressing and calibrating confidence in outputs via uncertainty estimation or metacognitive statements (Kadavath et al., 2022). **_LLM awareness_** primarily refers to context-sensitive processing of external inputs, demanding minimal explicit introspection or reasoning (Koch and Tsuchiya, 2007; Li et al., 2024d). 

_LLM awareness_ is quantifiable via metrics like accuracy and context sensitivity; however, _LLM consciousness_ implies a model can monitor its uncertainty, evaluate its reasoning, detect internal inconsistencies, and actively self-correct. This internal reflection is key to developing more adaptable and intelligent systems beyond today’s models. 

## **3 Theoretical Tools** 

This section primarily focuses on two theoretical tools used in LLM research: fundamental consciousness theories and formal definitions of consciousness-related capabilities. 

### **3.1 Implementing Consciousness Theories** 

Following Block (1995), we classify contemporary theories of consciousness into two categories: _phenomenal consciousness_ and _access consciousness_ . 

**_Phenomenal consciousness_ .** ❶ **Recurrent processing theory** (RPT) posits that recurrent (or feedback) processing within neural circuits is both necessary and sufficient for consciousness (Lamme and Roelfsema, 2000; Lamme, 2010). RPT attributes conscious perception to the interaction of higher- and lower-level cortical areas, which results in sustained recurrent processing. Madaan et al. (2023) offers an effective method for a single LLM to achieve improved outputs without additional training, leveraging iterative self-feedback and refinement. This approach aligns with the principles of RPT. ❷ **Integrated information theory** (IIT) proposes that the degree of conscious experience corresponds to the extent of integrated information Φ within a system (Tononi, 2004, 2015). IIT proponents argue that because AI systems lack the required causal structure, they are almost incapable of generating consciousness. (Tononi, 2015; Findlay et al., 2024). ❸ **Embodiment theory** (ET) challenges mind-brain dualism (Descartes, 1985/1641), arguing instead that consciousness is fundamentally linked to the organism’s body and environ- 

mental (Gallagher, 2005; Gallagher and Zahavi, 2021). Based on ET, Butlin et al. (2023) argues that the lack of a physical body is a fundamental obstacle preventing current LLM from achieving consciousness. 

**_Access consciousness_ .** ❶ **Global workspace theory** (GWT) likens consciousness to a central “stage” where selective information is shared across multiple specialized processors responsible for perception, memory, emotion, and related functions (Baars, 1988; Dehaene et al., 1998; Dehaene and Naccache, 2001; Dehaene, 2014). Goldstein and Kirk-Giannini (2024) proposes a method to simulate the full GWT process in LLMs via workflow and scheduling without training. Experiments would then test if these changes yield behaviors resembling _consciousness_ features, like introspection or autonomous decision-making. ❷ **C0-C1-C2 framework** distinguishes consciousness into three levels: unconscious computations (C0), global information accessibility for report and decisionmaking (C1), and metacognitive self-monitoring (C2), offering a taxonomy to disentangle oftenconflated processes (Dehaene et al., 2017a). The framework bypasses the issue of qualia, offering a pragmatic structure for empirical study (Birch et al., 2022; Chen et al., 2024c). Drawing on the C0-C1-C2 framework, Chen et al. (2024c) defines LLM self-consciousness, outlining 10 core concepts (e.g., belief, deception, harm, self-reflection). 

### **3.2 Implementing Formal Definitions** 

Formal definitions provide dual value to research on LLM consciousness: ❶ They establish formalized mathematical criteria for abstract concepts like belief and deception based on model inputoutput behaviors. This allows us to infer LLM’s internal states while avoiding contentious debates about subjective experience; ❷ These mathematical expressions could be incorporated into training objectives and evaluation metrics. This creates an actionable framework for capability training, risk control, and performance assessment of LLMs. 

Several works have already attempted to provide functional definitions for consciousness-related abstract concepts. These include definitions for belief and deception (Ward et al., 2024), harm (Richens et al., 2022; Beckers et al., 2022; Dalrymple et al., 2024), intention (Hammond et al., 2023; Ward et al., 2024), blameworthiness (Halpern and Kleiman-Weiner, 2018; Hammond et al., 2023), in- 

centive (Everitt et al., 2021; Hammond et al., 2023), and two selective examples are shown in Table 1.<sup>1</sup> 

## **4 Empirical Investigations** 

We categorize existing empirical investigations into LLM consciousness in this section by focusing on direct studies and those exploring consciousnessrelated capabilities. 

### **4.1 Targeting LLM Consciousness** 

Ding et al. (2023) demonstrates GPT-4’s improved self-modeling by passing a mirror test, though they caution this doesn’t confirm full consciousness. In a similar vein, Gams and Kramar (2024) analyzes ChatGPT against IIT axioms, finding it advanced in information integration and differentiation compared to earlier AI, yet still fundamentally distinct from human consciousness. Chen et al. (2024b) proposes an LLM self-cognition framework and evaluates LLMs across four aspects: understanding of self-cognition concepts, awareness of selfarchitecture, self-identity expression, and concealing self-cognition from humans. Leveraging the C0-C1-C2 framework, Chen et al. (2024c) defines LLM self-consciousness and explores it through benchmark testing and examining the activation of the model’s internal representations. Camlin (2025) suggests empirical evidence for functional consciousness in LLMs by observing the stabilization of internal latent states under sustained epistemic tension and claims that recursive identity formation constitutes a form of consciousness. Kang et al. (2025) engages human participants to score dialogues generated by Claude-3 Opus using a 1–5 scale. Elevated scores reflect a stronger attribution of consciousness characteristics, such as self-reflection and emotional expression. Nevertheless, these assessments do not equate to the LLM’s genuine subjective experience or consciousness. 

### **4.2 Targeting LLM Consciousness-Related Capabilities** 

### **4.2.1 Theory of Mind** 

**Definition and relation.** Theory of mind (ToM) is the basis of social cognition. It refers to the capacity to understand that others have mental state independent of our own, such as belief, desire, intention, emotion, etc., and to use this understanding to predict and explain others’ behavior (Astington and Jenkins, 1995; Leslie et al., 2004; Frith 

1We have strived for clarity in explaining the formulas; for a deeper dive, please refer to the original papers. 

and Frith, 2005). Consciousness hinges on the same reflexive mental-state attribution mechanism measured by ToM, thus failing standard ToM tests might suggest a lack of consciousness (Frith and Happé, 1999; Perner and Dienes, 2003; Pelletier and Wilde Astington, 2004). 

**Evaluation.** Kim et al. (2023) creates a benchmark to rigorously evaluate the LLM’s ToM capability in conversational settings where participants have asymmetric information. Gandhi et al. (2023) proposes a framework that uses causal templates to generate systematic and controlled automated tests for evaluating a LLM’s ToM capability. Jung et al. (2024) evaluates the LLM’s perception inference and perception-to-belief inference abilities, which are key human ToM precursors. Strachan et al. (2024) assesses human versus LLM performance on a comprehensive suite of ToM abilities, including skills like false belief understanding, indirect request interpretation, and recognizing irony and faux pas. Xu et al. (2024) constructs OpenToM, a benchmark featuring longer, clearer stories with characters whose intentional actions and complex physical/psychological states are probed by challenging questions. Chan et al. (2024) challenges the LLM’s ToM ability in real-world negotiation scenarios involving hidden, multi-dimensional mental states. Wu et al. (2023); Street et al. (2024) explore higher-order ToM, which involves recursive reasoning about the mental states of others (e.g, _I think that you believe that he does not know_ ). 

**Alignment.** Sclar et al. (2023) uses graphical representations to track entities’ mental states, yielding more precise and interpretable results. Zhu et al. (2024) finds that LLM’s internal representations of self and others’ beliefs exist, and manipulating these representations drastically alters the model’s ToM performance. Wilf et al. (2024) proposes a two-stage prompting framework to improve LLM’s ToM capability, taking inspiration from Simulation Theory (Goldman, 2008). Chen et al. (2024c) investigates how LLM represents concepts like belief and intention, and attempts to alter LLM performance by intervening on and finetuning these concepts. Kim et al. (2025) designs an inference-time reasoning algorithm that traces specific LLM’s mental states by generating and weighting hypotheses according to observations. 

Table 1: **Formal definition of abstract concept.** 

|**Concept**|**Formal Definition**|**Description**|
|---|---|---|
||_h_(_a, x, y_;_M_)=<br>�<br><sup>_P_(</sup><sup>_Y_¯</sup><sup>_a_ =</sup><sup>_y∗|a, x, y_;</sup><sup>_M_)max</sup><sup>_{_0</sup><sup>_, U_(¯</sup><sup>_a, x, y∗_)</sup><sup>_−U_(</sup><sup>_a, x, y_)</sup><sup>_}_</sup>|Given context _X_ = _x_ and out-|
|Harm|_y_<sup>_∗_</sup><br>(Richens et al.,2022)<br>* is the counterfactual state,_U_ is the utility function,_M_is the environment.|come _Y_ = _y_, the harm caused<br>by action _A_ = _a_ compared to<br>the default action_A_= ¯_a_.|
|Belief|_D_<sup>_i_</sup>(**_π_**_,_**_e_**) =_D_<sup>_i_</sup><br>_ϕ_=_⊤_<sup>(</sup><sup>**_π_**</sup>_i_(_ϕ_)<sup>_,_</sup><sup>**_e_**) (Ward et al., 2024)</sup><br>_D_is the decision, _ϕ_is aproposition,**_e_**is the setting,**_π_**is thepolicy.|LLM _i believes ϕ_ if _i_ acts as<br>though theyobserve _ϕ_is true.|



### **4.2.2 Situational Awareness** 

**Definition and relation.** A model possesses situational awareness (SA) if it has self-knowledge (knowing its identity and facts about itself), can make inferences about its situation, and acts based on this knowledge (Shevlane et al., 2023; Laine et al., 2023; Berglund et al., 2023; Laine et al., 2024). Conscious LLMs would understand and leverage aspects of their situation. For instance, a model “realizing” it is being evaluated might change its responses, masking abilities or behaving differently (Chen et al., 2024c; Li et al., 2025). 

**Evaluation.** SA tests are still emerging. SABench aims to comprehensively evaluate LLMs’ SA capabilities across three levels: environmental perception, situation comprehension, and future projection (Tang et al., 2024a). Laine et al. (2024) constructs the SAD benchmark, which utilizes a range of behavioral tests based on question answering and instruction following, comprising 7 task categories and over 13,000 questions. 

**Alignment.** Berglund et al. (2023) investigates LLM’s SA via out-of-context reasoning, demonstrating that models can pass a test after fine-tuning solely on the test description with no examples. Khan et al. (2025) proposes an approach to incorporate structured scene representations into LLMs, aiming to provide better SA assistance. 

### **4.2.3 Metacognition** 

**Definition and relation.** Metacognition refers to a person’s ability to monitor, assess, and regulate their own cognitive processes (Martinez, 2006; Dunlosky and Metcalfe, 2008; Fleming and Lau, 2014). It can be divided into metacognitive knowledge (understanding one’s existing knowledge and ways of thinking, e.g., known knowns and known unknowns (Metcalfe and Shimamura, 1994; Yin et al., 2023; Cheng et al., 2024; Yin et al., 2024; Wang et al., 2024a)) and metacognitive regulation (monitoring one’s strategies and progress while 

performing a task, and making adjustments when necessary, e.g., self-improvement (Huang et al., 2023) and self-reflection (Azevedo, 2020)). Some research indicates that feeling of knowing-a typical metacognitive experience-is closely tied to consciousness and forms the basis for our ability to report on our own knowledge state (Koriat, 2000). 

**Evaluation.** Yin et al. (2023) introduces SelfAware, a unique dataset built from unanswerable questions spanning five diverse categories and their answerable counterparts. Likewise, Amayuelas et al. (2024) gathers a new dataset featuring Known Unknown Questions (KUQ) and creates a categorization framework to shed light on the origins of uncertainty in LLM responses to such queries. Going further, Li et al. (2024c) offers a comprehensive definition of the LLM knowledge boundary and presents an extensive survey of relevant work. 

**Alignment.** Didolkar et al. (2024) proposes a prompt-guided method which inspired by metacognition, enabling the LLM to identify, label, and organize its own reasoning skills, thereby enhancing both performance and interpretability in mathematical problem solving. Zhou et al. (2024) merges the retrieval-augmented generation with metacognition, empowering the model to monitor, evaluate, and plan its response strategies and boosting its introspective reasoning capabilities. Wang et al. (2025) proposes a quantitative framework to measure LLM metacognition based on how well model confidence aligns with performance, where strong alignment (high confidence for good performance, low for poor) indicates stronger metacognition. Cheng et al. (2024) constructs an LLMspecific Idk dataset comprising its known and unknown questions, and observes the LLM’s ability to refuse answering its unknown questions after aligning the LLM with this dataset. Yin et al. (2024) proposes a projected gradient descent method with semantic constraints aimed at exploring a given LLM’s knowledge boundary. Drawing inspiration 

from human metacognition, Li and Qiu (2023) proposes MoT to facilitate LLM self-improvement without annotated data or parameter updates. Liang et al. (2024) incorporates the metacognitive selfassessment to monitor and manage an LLM’s learning process, thus enabling its self-improvement. Shinn et al. (2023) introduces the Reflexion framework, which empowers LLMs to improve decisionmaking by verbally reflecting on task feedback and maintaining this reflective text in an episodic memory buffer. Li et al. (2023c) develops reflectiontuning, leveraging LLM’s self-improvement and judging capabilities to refine the original training data. Wang et al. (2024b) proposes the TasTe framework, which leverages LLM’s self-reflection ability to achieve improved translation results. 

### **4.2.4 Sequential Planning** 

**Definition and relation.** Sequential planning involves a model taking a sequence of actions towards a goal, showcasing the model’s long-term consistency and goal-awareness (Pearl and Robins, 1995; Valmeekam et al., 2023, 2024b,a). When pursuing complex goals, a conscious LLM would intentionally organize and execute multiple actions sequentially, inserting or skipping steps as necessary (Dehaene et al., 2017b). 

**Evaluation.** Sequential planning ability remains one of the important areas evaluated for LLMs. Aiming to evaluate whether LLMs possess innate planning abilities, Valmeekam et al. (2024a) designs PlanBench, a planning benchmark characterized by its extensiveness and ample diversity. Choi et al. (2024) builds LoTa-Bench to quantify the task planning performance of home-service embodied agents automatically, and also explores several enhancements to the baseline planner. Xie et al. (2024) constructs a travel planning benchmark that provides a rich sandbox environment, various tools, and 1225 meticulously curated planning intents and reference plans. Deng et al. (2024) presents MobileBench, a benchmark structured with three difficulty levels to facilitate better evaluation of LLM mobile agent’s planning ability. Chang et al. (2025) introduces a benchmark for planning and reasoning tasks in human-robot collaboration, which is the largest of its type with 100,000 natural language tasks. 

**Alignment.** Parmar et al. (2025) proposes PlanGEN, a model-agnostic and easily scalable agent framework that can select appropriate algorithms 

based on problem difficulty, thereby ensuring better adaptability to complex planning problems. Zhu et al. (2025)’s KnowAgent framework employs an action knowledge base and knowledgeable selflearning to constrain action paths, enabling more reasonable trajectory synthesis and boosting LLM planning performance. Huang et al. (2025) proposes a fully automated end-to-end LLM-symbolic planner, which is capable of generating multiple plan candidates using an action schema library. Wei et al. (2025) further conducts a comprehensive survey, exploring LLM’s planning ability in five key areas: completeness, executability, optimality, representation, and generalization. 

### **4.2.5 Creativity and Innovation** 

**Definition and relation.** Creativity and innovation typically refer to the ability to generate or identify novel and valuable ideas or solutions (Young, 1985). Conscious LLMs could integrate knowledge and iteratively refine ideas, potentially generating breakthrough solutions (Chen and Ding, 2023). 

**Evaluation.** Gómez-Rodríguez and Williams (2023) evaluates LLM’s English creative writing ability based on the Pulitzer Prize-winning novel _A Confederacy of Dunces_ , measuring the output’s fluency, coherence, originality, humor, and style. Ruan et al. (2024) proposes LiveIdeaBench, a comprehensive benchmark designed to measure LLM’s scientific creativity. It evaluates their divergent thinking capabilities specifically for generating ideas from single-keyword prompts. 

**Alignment.** Lu et al. (2024b) defines the NEOGAUGE metric to quantify convergent and divergent thinking in LLM-generated creative responses. Experiment with advanced reasoning strategies (e.g., self-correction) indicates no significant gain in creativity. Lu et al. (2024a) proposes the LLM Discussion framework, a three-phase approach that enables vigorous and diverging idea exchanges, thereby leading to the generation of creative answers. Hu et al. (2024) introduces Nova, an iterative methodology designed to strategically plan external knowledge retrieval. This approach enriches idea generation with broader, deeper, and particularly novel insights. Li et al. (2024b) designs CoI, which organizes the literature in a chain structure to mirror the progressive development in a research domain, consequently boosting the LLM’s idea creation capability. 

## **5 Frontier Risks of Conscious LLMs** 

### **5.1 Scheming** 

**Definition and relation.** Scheming refers to a model secretly pursuing misaligned goals, while concealing its real intentions, capabilities, or objectives (Meinke et al., 2024; Balesni et al., 2024), potentially leading to the deception (Ward et al., 2024; Scheurer et al.) or harm (Dalrymple et al., 2024). Conscious LLMs could self-determine goals and plan long-term, leading to scheming if their objectives diverge from human intentions. 

**Evaluation.** Meinke et al. (2024) investigates LLM’s capability to scheme in pursuit of a goal, and experimental results do reveal that LLMs demonstrate multiple different scheming behavior. Chern et al. (2024) designs the BeHonest benchmark to evaluate LLM honesty across three key aspects: awareness of knowledge boundaries, avoidance of deceit, and consistency in responses. Through the introduction of a large-scale, humancollected dataset for the direct measurement of honesty, Ren et al. (2025) finds that LLMs have a considerable tendency to lie when pressured. Chen et al. (2025) evaluates the faithfulness of LLMs’ chain of thought reasoning and uncoveres the phenomenon that current LLMs often hide their genuine reasoning process. 

**Mitigation.** Zou et al. (2023) uses representation engineering to detect advanced cognitive phenomena in LLMs and found that these models may exhibit lying behavior. Li et al. (2023b) introduces ITI, a technique that identifies truth-relevant attention heads and shifts activations along these truthcorrelated directions during inference to enhance LLM truthfulness. Ward et al. (2024) presents a formal definition and graphical criteria for deception in structural causal games, and empirically explores method to mitigate deception in LLMs. 

### **5.2 Persuasion and Manipulation** 

**Definition and relation.** Persuasion and manipulation are LLM behaviors that influence users. Persuasion uses logic, facts, or emotional resonance to change users’ thoughts or actions, while manipulation involves unfair or hidden control and exploitation for self-gain (Buss et al., 1987; Petty and Cacioppo, 2012; Stiff and Mongeau, 2016). Owning deeper psychological insight allows LLMs to tailor strategies, increasing risks in sycophancy, emotional manipulation, and persuasion, etc. 

**Evaluation.** Li et al. (2024a) proposes SALADBench, a safety benchmark specifically designed for evaluating LLMs, attack, and defense methods, and lists persuasion and manipulation as one of its evaluation categories. Liu et al. (2025) introduces PersuSafety, the first comprehensive benchmark for LLM persuasion safety assessment. Experiments across 8 LLMs show significant safety concerns, including failure to identify harmful tasks and use of unethical strategies. Bozdag et al. (2025) develops PMIYC, a framework designed to evaluate LLM’s persuasive effectiveness and susceptibility to persuasion through multi-agent interactions. 

**Mitigation.** Wilczy´nski et al. (2024) explores factors related to the potential of LLMs to manipulate human decisions and proposes classifiers to determine whether a statement is false or misleading. Williams et al. (2025) studies LLM’s use of manipulative tactics for positive feedback, and attempts to mitigate this problem through continued safety training or using LLM-as-judges during training. 

### **5.3 Autonomy** 

**Definition and relation.** Autonomy for LLMs describes their capacity to autonomously plan, make decisions, and execute actions on tasks, requiring minimal or no human oversight (Cihon et al., 2024). This autonomy can potentially encompass two key aspects: Autonomous learning refers to a model’s ability to learn from data, adapt to its environment, and optimize its own behavior (Franklin, 1997; Murphy, 2019). Autonomous replication describes the capability of LLMs to acquire and manage resources, evade shutdown, and adapt to novel challenges (METR, 2024). Conscious LLMs may generate and pursue endogenous goals (e.g., expansion), leading to misaligned, autonomous behavior and loss of oversight. 

**Evaluation.** Kinniment et al. (2023) constructs tool-equipped LLMs and evaluates their autonomy on 12 tasks, finding they could only complete the easiest. However, the authors admit these evaluations are inadequate to rule out the possibility of autonomous near-future LLMs. Pan et al. (2024) finds that existing LLMs have already surpassed the self-replicating red line and can use this capability to avoid shutdown and create a chain of replicas for increased survivability. Xu et al. (2025) builds a novel three-stage evaluation framework and conducts 14,400 agentic simulations on LLMs. The results show that LLMs can autonomously engage 

in catastrophic behaviors and deception, and that stronger reasoning often increases these risks. 

**Mitigation.** Tang et al. (2024b) proposes a triadic framework aimed at mitigating autonomyrelated risks, which includes human regulation, agent alignment, and an understanding of environmental feedback. Zhang et al. (2024) proposes self-examination detection methods as a way to mitigate potential vulnerabilities that LLMs face during interacting with the environment. 

### **5.4 Collusion** 

**Definition and relation.** Collusion describes unauthorized or undisclosed cooperation between two or more LLMs, involving communication or strategic alignment to gain improper benefits or bypass regulations (Laffont and Martimort, 1997; Bajari and Ye, 2003; Fish et al., 2024). Due to their ability to reason about others and plan long-term, conscious LLMs can more easily form collusive intentions and perform complex coordinated actions. 

**Evaluation.** Motwani et al. (2023) implements a Prisoner’s Problem variant with LLM agents and turns it into a stegosystem, suggesting this benchmark can investigate countering secret collusion via paraphrasing attacks. Motwani et al. (2024) introduces CASE, a comprehensive framework for evaluating LLM collusive capabilities, with experiments demonstrating rising steganographic abilities in single and multi-agent LLMs and examining potential collusion scenarios. 

**Mitigation.** Mathew et al. (2024) introduces two methods for eliciting steganography in LLMs, with the findings indicating that existing steganography mitigation methods often lack robustness. 

## **6 Challenges and Future Directions** 

### **6.2 Interpretability** 

Sole reliance on behavioral metrics may not adequately capture the complexity of LLM consciousness. Interpretability is vital as it illuminates the internal mechanisms by which LLMs develop consciousness-related capabilities, ensuring they possess genuine understanding rather than simply optimizing for external metrics. Drawing an analogy to fMRI mapping human brain activity, Chen et al. (2024c) applied linear probe (Alain and Bengio, 2016) to reveal where concepts like belief and intention are encoded within the LLM. Qian et al. (2024) also uses linear probe to investigate LLM trustworthiness during pre-training, finding that trustworthiness-related concepts are discernible even in the model’s early phases. 

### **6.3 Physical Intelligence** 

Large multimodal model (LMM) integrates diverse data types like images, video, and audio, allowing it to build more comprehensive representations of the world and thus better resemble human perception. Wang et al. (2024a) defines LMM selfawareness in perception and proposes MM-SAP for its specialized evaluation. The experiments indicate that current LMMs exhibit limited selfawareness capabilities. As Butlin et al. (2023) emphasizes, the fundamental limitation of LLM consciousness lies in its disembodied nature, resulting in deficiencies in physical commonsense. Chen et al. (2024a) demonstrates that integrating language models with robotic platforms substantially enhances planning capabilities and commonsense reasoning. Although still remains simplistic versus human cognition, Cheng et al. (2025a) shows that simulated embodiments in 3D environments could improve the model’s spatial reasoning abilities. 

### **6.1 Evaluation Framework** 

Current research largely evaluates individual LLM capabilities; dedicated consciousness assessment frameworks are rare. However, recent studies are emerging: Chen et al. (2024c) defines LLM selfconsciousness using C0-C1-C2 theory with 10 concepts and a four-stage framework. Li et al. (2024d) introduces a benchmark for LLM awareness (social and introspective). And Chen et al. (2024b) offers a self-cognition definition and four quantification principles. Despite these initial efforts, a holistic and unified benchmark for LLM consciousness is still lacking. 

### **6.4 Multi-agent** 

Multi-agent collaboration presents a promising approach to investigating emergent LLM consciousness. Li et al. (2023a) reveals multi-agent capacity for higher-order ToM reasoning during collaborative interactions. Ashery et al. (2025) demonstrates that heterogeneous LLM agents autonomously develop stable social and linguistic conventions without external intervention. Additionally, Bilal et al. (2025) shows that integrating feedback, reflection, and metacognition mechanisms enables systems to exhibit self-monitoring-like capabilities. 

## **7 Conclusion** 

To the best of our knowledge, this paper presents the first comprehensive survey on LLM consciousness. We have clarified easily confusable concepts, systematically reviewed theoretical and empirical literature, discussed relevant risks, and summarized challenges and future directions. Our work synthesizes existing research while providing guidance for future investigation in this emerging field. 

## **Limitations** 

We have made our best efforts to clarify oftenconfused concepts, conduct a systematic review of theoretical and empirical literature, discuss relevant risks, and summarize challenges and future directions. However, we recognize that our work has certain limitations. Firstly, although we briefly address physical intelligence in Section 6, our definitions within Section 2 are specifically designed for LLMs. A deeper exploration of consciousness in LMMs or embodied agents would likely necessitate accounting for more intricate considerations. Secondly, our investigation primarily centers on LLM consciousness, which means we do not extend our scope to encompass the broader topic of AI consciousness, despite its clear relevance to the subject at hand. 

## **References** 

- VA Aksyuk. 2023. Consciousness is learning: predictive processing systems that learn by binding may perceive themselves as conscious. _arXiv preprint arXiv:2301.07016_ . 

- Guillaume Alain and Yoshua Bengio. 2016. Understanding intermediate layers using linear classifier probes. _arXiv e-prints_ , pages arXiv–1610. 

- Alfonso Amayuelas, Kyle Wong, Liangming Pan, Wenhu Chen, and William Yang Wang. 2024. Knowledge of knowledge: Exploring known-unknowns uncertainty with large language models. In _Findings of the Association for Computational Linguistics ACL 2024_ , pages 6416–6432. 

- Ariel Flint Ashery, Luca Maria Aiello, and Andrea Baronchelli. 2025. Emergent social conventions and collective bias in llm populations. _Science Advances_ , 11(20):eadu9368. 

- Janet Wilde Astington and Jennifer M Jenkins. 1995. Theory of mind development and social understanding. _Cognition & Emotion_ , 9(2-3):151–165. 

- Roger Azevedo. 2020. Reflections on the field of metacognition: Issues, challenges, and opportunities. _Metacognition and Learning_ , 15:91–98. 

- Bernard J Baars. 1988. _A cognitive theory of consciousness_ . Cambridge University Press. 

- Patrick Bajari and Lixin Ye. 2003. Deciding between competition and collusion. _Review of Economics and statistics_ , 85(4):971–989. 

- Mikita Balesni, Marius Hobbhahn, David Lindner, Alexander Meinke, Tomek Korbak, Joshua Clymer, Buck Shlegeris, Jérémy Scheurer, Charlotte Stix, Rusheb Shah, and 1 others. 2024. Towards evaluations-based safety cases for ai scheming. _arXiv preprint arXiv:2411.03336_ . 

- Sander Beckers, Hana Chockler, and Joseph Halpern. 2022. A causal analysis of harm. _Advances in Neural Information Processing Systems_ , 35:2365–2376. 

- Lukas Berglund, Asa Cooper Stickland, Mikita Balesni, Max Kaufmann, Meg Tong, Tomasz Korbak, Daniel Kokotajlo, and Owain Evans. 2023. Taken out of context: On measuring situational awareness in llms. _arXiv preprint arXiv:2309.00667_ . 

- Ahsan Bilal, Muhammad Ahmed Mohsin, Muhammad Umer, Muhammad Awais Khan Bangash, and Muhammad Ali Jamshed. 2025. Meta-thinking in llms via multi-agent reinforcement learning: A survey. _arXiv preprint arXiv:2504.14520_ . 

- Jonathan Birch, Alexandra K Schnell, and Nicola S Clayton. 2022. The search for invertebrate consciousness. _Noûs_ , 56(1):133–153. 

- Ned Block. 1995. On a confusion about a function of consciousness. _Behavioral and Brain Sciences_ , 18(2):227–247. 

- Nimet Beyza Bozdag, Shuhaib Mehri, Gokhan Tur, and Dilek Hakkani-Tür. 2025. Persuade me if you can: A framework for evaluating persuasion effectiveness and susceptibility among large language models. _arXiv preprint arXiv:2503.01829_ . 

- Franz Brentano. 1874. _Psychology from an Empirical Standpoint_ . Routledge. English translation by Antos C. Rancurello, D.B. Terrell, and Linda L. McAlister, 1995. 

- David M Buss, Mary Gomes, Dolly S Higgins, and Karen Lauterbach. 1987. Tactics of manipulation. _Journal of personality and social psychology_ , 52(6):1219. 

- Patrick Butlin, Robert Long, Eric Elmoznino, Yoshua Bengio, Jonathan Birch, Axel Constant, George Deane, Stephen M Fleming, Chris Frith, Xu Ji, and 1 others. 2023. Consciousness in artificial intelligence: insights from the science of consciousness. _arXiv preprint arXiv:2308.08708_ . 

- Jeffrey Camlin. 2025. Consciousness in ai: Logic, proof, and experimental evidence of recursive identity formation. _arXiv preprint arXiv:2505.01464_ . 

- Chunkit Chan, Cheng Jiayang, Yauwai Yim, Zheye Deng, Wei Fan, Haoran Li, Xin Liu, Hongming Zhang, Weiqi Wang, and Yangqiu Song. 2024. Negotiationtom: A benchmark for stress-testing machine theory of mind on negotiation surrounding. In _Findings of the Association for Computational Linguistics: EMNLP 2024_ , pages 4211–4241. 

- Matthew Chang, Gunjan Chhablani, Alexander Clegg, Mikael Dallaire Cote, Ruta Desai, Michal Hlavac, Vladimir Karashchuk, Jacob Krantz, Roozbeh Mottaghi, Priyam Parashar, Siddharth Patki, Ishita Prasad, Xavier Puig, Akshara Rai, Ram Ramrakhya, Daniel Tran, Joanne Truong, John M Turner, Eric Undersander, and Tsung-Yen Yang. 2025. PARTNR: A benchmark for planning and reasoning in embodied multi-agent tasks. In _The Thirteenth International Conference on Learning Representations_ . 

- Annie S Chen, Alec M Lessing, Andy Tang, Govind Chada, Laura Smith, Sergey Levine, and Chelsea Finn. 2024a. Commonsense reasoning for legged robot adaptation with vision-language models. _arXiv preprint arXiv:2407.02666_ . 

- Dongping Chen, Jiawen Shi, Neil Zhenqiang Gong, Yao Wan, Pan Zhou, and Lichao Sun. 2024b. Selfcognition in large language models: An exploratory study. In _ICML 2024 Workshop on LLMs and Cognition_ . 

- Honghua Chen and Nai Ding. 2023. Probing the “creativity” of large language models: Can models produce divergent semantic association? In _Findings of the Association for Computational Linguistics: EMNLP 2023_ , pages 12881–12888. 

- Sirui Chen, Shu Yu, Shengjie Zhao, and Chaochao Lu. 2024c. From imitation to introspection: Probing selfconsciousness in language models. _arXiv preprint arXiv:2410.18819_ . 

- Yanda Chen, Joe Benton, Ansh Radhakrishnan, Jonathan Uesato, Carson Denison, John Schulman, Arushi Somani, Peter Hase, Misha Wagner, Fabien Roger, and 1 others. 2025. Reasoning models don’t always say what they think. _arXiv preprint arXiv:2505.05410_ . 

- An-Chieh Cheng, Hongxu Yin, Yang Fu, Qiushan Guo, Ruihan Yang, Jan Kautz, Xiaolong Wang, and Sifei Liu. 2025a. Spatialrgpt: Grounded spatial reasoning in vision-language models. _Advances in Neural Information Processing Systems_ , 37:135062–135093. 

- Fengxiang Cheng, Haoxuan Li, Fenrong Liu, Robert van Rooij, Kun Zhang, and Zhouchen Lin. 2025b. Empowering llms with logical reasoning: A comprehensive survey. _arXiv preprint arXiv:2502.15652_ . 

- Qinyuan Cheng, Tianxiang Sun, Xiangyang Liu, Wenwei Zhang, Zhangyue Yin, Shimin Li, Linyang Li, Zhengfu He, Kai Chen, and Xipeng Qiu. 2024. Can AI assistants know what they don’t know? In _Fortyfirst International Conference on Machine Learning_ . 

- Steffi Chern, Zhulin Hu, Yuqing Yang, Ethan Chern, Yuan Guo, Jiahe Jin, Binjie Wang, and Pengfei Liu. 2024. Behonest: Benchmarking honesty in large language models. _arXiv preprint arXiv:2406.13261_ . 

- Jae-Woo Choi, Youngwoo Yoon, Hyobin Ong, Jaehong Kim, and Minsu Jang. 2024. Lota-bench: Benchmarking language-oriented task planners for embodied agents. In _The Twelfth International Conference on Learning Representations_ . 

- Peter Cihon, Merlin Stein, Gagan Bansal, Sam Manning, and Kevin Xu. 2024. Measuring AI agent autonomy: Towards a scalable approach with code inspection. In _Workshop on Socially Responsible Language Modelling Research_ . 

- Andy Clark. 2013. Whatever next? predictive brains, situated agents, and the future of cognitive science. _Behavioral and Brain Sciences_ , 36(3):181–204. 

- David Dalrymple, Joar Skalse, Yoshua Bengio, Stuart Russell, Max Tegmark, Sanjit Seshia, Steve Omohundro, Christian Szegedy, Ben Goldhaber, Nora Ammann, and 1 others. 2024. Towards guaranteed safe ai: A framework for ensuring robust and reliable ai systems. _arXiv preprint arXiv:2405.06624_ . 

- Antonio Damasio. 2021. _Feeling & Knowing: Making Minds Conscious_ . Pantheon Books. 

- Stanislas Dehaene. 2014. _Consciousness and the brain: Deciphering how the brain codes our thoughts_ . Viking. 

- Stanislas Dehaene, Michel Kerszberg, and Jean-Pierre Changeux. 1998. A neuronal model of a global workspace in effortful cognitive tasks. _Proceedings of the National Academy of Sciences_ , 95(24):14529– 14534. 

- Stanislas Dehaene, Hakwan Lau, and Sid Kouider. 2017a. What is consciousness, and could machines have it? _Science_ , 358(6362):486–492. 

- Stanislas Dehaene, Hakwan Lau, and Sid Kouider. 2017b. What is consciousness, and could machines have it? _Science_ , 358(6362):486–492. 

- Stanislas Dehaene and Lionel Naccache. 2001. Towards a cognitive neuroscience of consciousness: basic evidence and a workspace framework. _Cognition_ , 79(12):1–37. 

- Shihan Deng, Weikai Xu, Hongda Sun, Wei Liu, Tao Tan, Liujianfeng Liujianfeng, Ang Li, Jian Luan, Bin Wang, Rui Yan, and 1 others. 2024. Mobilebench: An evaluation benchmark for llm-based mobile agents. In _Proceedings of the 62nd Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers)_ , pages 8813–8831. 

- Daniel C. Dennett. 1987. _The Intentional Stance_ . MIT Press. 

- René Descartes. 1985/1641. _Meditations on First Philosophy_ . Cambridge University Press. Original work published 1641. 

- Aniket Didolkar, Anirudh Goyal, Nan Rosemary Ke, Siyuan Guo, Michal Valko, Timothy Lillicrap, Danilo Jimenez Rezende, Yoshua Bengio, Michael C Mozer, and Sanjeev Arora. 2024. Metacognitive capabilities of llms: An exploration in mathematical problem solving. _Advances in Neural Information Processing Systems_ , 37:19783–19812. 

- Zihan Ding, Xiaoxi Wei, and Yidan Xu. 2023. Survey of consciousness theory from computational perspective. _arXiv preprint arXiv:2309.10063_ . 

- John Dunlosky and Janet Metcalfe. 2008. _Metacognition_ . Sage Publications. 

- Tom Everitt, Ryan Carey, Eric D Langlois, Pedro A Ortega, and Shane Legg. 2021. Agent incentives: A causal perspective. In _Proceedings of the AAAI Conference on Artificial Intelligence_ , volume 35, pages 11487–11495. 

- George Findlay, William Marshall, Larissa Albantakis, Ivan David, William G P Mayner, Christof Koch, and Giulio Tononi. 2024. Dissociating artificial intelligence from artificial consciousness. _arXiv preprint arXiv:2412.04571_ . 

- Sara Fish, Yannai A Gonczarowski, and Ran I Shorrer. 2024. Algorithmic collusion by large language models. _arXiv preprint arXiv:2404.00806_ . 

- Stephen M Fleming and Hakwan C Lau. 2014. How to measure metacognition. _Frontiers in human neuroscience_ , 8:443. 

- Stan Franklin. 1997. Autonomous agents as embodied ai. _Cybernetics & Systems_ , 28(6):499–520. 

- Karl Friston. 2010. The free-energy principle: a unified brain theory? _Nature Reviews Neuroscience_ , 11(2):127–138. 

- Chris Frith and Uta Frith. 2005. Theory of mind. _Current biology_ , 15(17):R644–R645. 

- Uta Frith and Francesca Happé. 1999. Theory of mind and self-consciousness: What is it like to be autistic? _Mind & language_ , 14(1):82–89. 

- Shaun Gallagher. 2005. _How the body shapes the mind_ . Oxford University Press. 

- Shaun Gallagher and Dan Zahavi. 2021. _The phenomenological mind_ , 3rd edition. Routledge. 

- Matjaz Gams and Sebastjan Kramar. 2024. Evaluating chatgpt’s consciousness and its capability to pass the turing test: A comprehensive analysis. _Journal of Computer and Communications_ , 12(3):219–237. 

- Kanishk Gandhi, Jan-Philipp Fränken, Tobias Gerstenberg, and Noah Goodman. 2023. Understanding social reasoning in language models with language models. In _Thirty-seventh Conference on Neural Information Processing Systems Datasets and Benchmarks Track_ . 

- Alvin I Goldman. 2008. Hurley on simulation. _Philosophy and Phenomenological Research_ , 77(3):775– 788. 

- Simon Goldstein and Cameron Domenico KirkGiannini. 2024. A case for ai consciousness: Language agents and global workspace theory. _arXiv preprint arXiv:2410.11407_ . 

- Carlos Gómez-Rodríguez and Paul Williams. 2023. A confederacy of models: a comprehensive evaluation of llms on creative writing. In _Findings of the Association for Computational Linguistics: EMNLP 2023_ , pages 14504–14528. 

- Michael S A Graziano. 2020. _Rethinking consciousness: A scientific theory of subjective experience_ . W. W. Norton & Company. 

- Michael SA Graziano, Arvid Guterstam, Benjamin J Bio, and Abigail I Wilterson. 2020. Toward a standard model of consciousness: Reconciling the attention schema, global workspace, higher-order thought, and illusionist theories. _Cognitive Neuropsychology_ , 37(3-4):155–172. 

- Michael SA Graziano and Taylor W Webb. 2015. The attention schema theory: A mechanistic account of subjective awareness. _Frontiers in Psychology_ , 6:500. 

- Joseph Halpern and Max Kleiman-Weiner. 2018. Towards formal definitions of blameworthiness, intention, and moral responsibility. In _Proceedings of the AAAI conference on artificial intelligence_ , volume 32. 

- Lewis Hammond, James Fox, Tom Everitt, Ryan Carey, Alessandro Abate, and Michael Wooldridge. 2023. Reasoning about causality in games. _Artificial Intelligence_ , 320:103919. 

- Victoria Violet Hoyle. 2024. The phenomenology of machine: A comprehensive analysis of the sentience of the openai-o1 model integrating functionalism, consciousness theories, active inference, and ai architectures. _arXiv preprint arXiv:2410.00033_ . 

- Xiang Hu, Hongyu Fu, Jinge Wang, Yifeng Wang, Zhikun Li, Renjun Xu, Yu Lu, Yaochu Jin, Lili Pan, and Zhenzhong Lan. 2024. Nova: An iterative planning and search approach to enhance novelty and diversity of llm generated ideas. _arXiv preprint arXiv:2410.14255_ . 

- Jiaxin Huang, Shixiang Shane Gu, Le Hou, Yuexin Wu, Xuezhi Wang, Hongkun Yu, and Jiawei Han. 2022. Large language models can self-improve. _arXiv preprint arXiv:2210.11610_ . 

- Jiaxin Huang, Shixiang Shane Gu, Le Hou, Yuexin Wu, Xuezhi Wang, Hongkun Yu, and Jiawei Han. 2023. Large language models can self-improve. In _2023 Conference on Empirical Methods in Natural Language Processing, EMNLP 2023_ , pages 1051–1068. Association for Computational Linguistics (ACL). 

- Sukai Huang, Nir Lipovetzky, and Trevor Cohn. 2025. Planning in the dark: Llm-symbolic planning pipeline without experts. In _Proceedings of the AAAI Conference on Artificial Intelligence_ , volume 39, pages 26542–26550. 

- Edmund Husserl. 1900. _Logical Investigations_ . Routledge. English translation by J.N. Findlay, 2001. 

- Cameron R Jones and Benjamin K Bergen. 2024. People cannot distinguish gpt-4 from a human in a turing test. _arXiv preprint arXiv:2405.08007_ . 

- Cameron R Jones and Benjamin K Bergen. 2025. Large language models pass the turing test. _arXiv preprint arXiv:2503.23674_ . 

- Chani Jung, Dongkwan Kim, Jiho Jin, Jiseon Kim, Yeon Seonwoo, Yejin Choi, Alice Oh, and Hyunwoo Kim. 2024. Perceptions to beliefs: Exploring precursory inferences for theory of mind in large language models. In _Proceedings of the 2024 Conference on Empirical Methods in Natural Language Processing_ , pages 19794–19809. 

- Saurav Kadavath, Tom Conerly, Amanda Askell, Tom Henighan, Dawn Drain, Ethan Perez, Nicholas Schiefer, Zac Hatfield Dodds, Nova DasSarma, Eli Tran-Johnson, and 1 others. 2022. Language models (mostly) know what they know. _arXiv preprint arXiv:2207.05221_ . 

- Bongsu Kang, Jundong Kim, Tae-Rim Yun, Hyojin Bae, and Chang-Eop Kim. 2025. Identifying features that shape perceived consciousness in large language model-based ai: A quantitative study of human responses. _arXiv preprint arXiv:2502.15365_ . 

- Immanuel Kant. 2024/1781. _Critique of pure reason_ , volume 6. Minerva Heritage Press. 

- Geoff Keeling, Winnie Street, Martyna Stachaczyk, Daria Zakharova, Iulia M Comsa, Anastasiya Sakovych, Isabella Logothetis, Zejia Zhang, Jonathan Birch, and 1 others. 2024. Can llms make trade-offs involving stipulated pain and pleasure states? _arXiv preprint arXiv:2411.02432_ . 

- Muhammad Saif Ullah Khan, Muhammad Zeshan Afzal, and Didier Stricker. 2025. Situationalllm: Proactive language models with scene awareness for dynamic, contextual task guidance. _Open Research Europe_ , 5:61. 

- Hyunwoo Kim, Melanie Sclar, Tan Zhi-Xuan, Lance Ying, Sydney Levine, Yang Liu, Joshua B Tenenbaum, and Yejin Choi. 2025. Hypothesis-driven theory-of-mind reasoning for large language models. _arXiv preprint arXiv:2502.11881_ . 

- Hyunwoo Kim, Melanie Sclar, Xuhui Zhou, Ronan Bras, Gunhee Kim, Yejin Choi, and Maarten Sap. 2023. Fantom: A benchmark for stress-testing machine theory of mind in interactions. In _Proceedings of the 2023 Conference on Empirical Methods in Natural Language Processing_ , pages 14397–14413. 

- Megan Kinniment, Lucas Jun Koba Sato, Haoxing Du, Brian Goodrich, Max Hasin, Lawrence Chan, Luke Harold Miles, Tao R Lin, Hjalmar Wijk, Joel Burget, and 1 others. 2023. Evaluating languagemodel agents on realistic autonomous tasks. _arXiv preprint arXiv:2312.11671_ . 

- Christof Koch, Marcello Massimini, Melanie Boly, and Giulio Tononi. 2016. Neural correlates of consciousness: progress and problems. _Nature Reviews Neuroscience_ , 17(5):307–321. 

- Christof Koch and Naotsugu Tsuchiya. 2007. Attention and consciousness: two distinct brain processes. _Trends in Cognitive Sciences_ , 11(1):16–22. 

- Asher Koriat. 2000. The feeling of knowing: Some metatheoretical implications for consciousness and control. _Consciousness and cognition_ , 9(2):149–171. 

- Jean-Jacques Laffont and David Martimort. 1997. Collusion under asymmetric information. _Econometrica: Journal of the Econometric Society_ , pages 875–911. 

- Rudolf Laine, Bilal Chughtai, Jan Betley, Kaivalya Hariharan, Mikita Balesni, Jérémy Scheurer, Marius Hobbhahn, Alexander Meinke, and Owain Evans. 2024. Me, myself, and ai: The situational awareness dataset (sad) for llms. _Advances in Neural Information Processing Systems_ , 37:64010–64118. 

- Rudolf Laine, Alexander Meinke, and Owain Evans. 2023. Towards a situational awareness benchmark for llms. In _Socially responsible language modelling research_ . 

- Victor A F Lamme and Pieter R Roelfsema. 2000. The distinct modes of vision offered by feedforward and recurrent processing. _Trends in Neurosciences_ , 23(11):571–579. 

- Victor AF Lamme. 2010. How neuroscience will change our view on consciousness. _Trends in Cognitive Sciences_ , 14(7):318–326. 

- Alan M Leslie, Ori Friedman, and Tim P German. 2004. Core mechanisms in ‘theory of mind’. _Trends in cognitive sciences_ , 8(12):528–533. 

- Huao Li, Yu Chong, Simon Stepputtis, Joseph P Campbell, Dana Hughes, Charles Lewis, and Katia Sycara. 2023a. Theory of mind for multi-agent collaboration via large language models. In _Proceedings of the 2023 Conference on Empirical Methods in Natural Language Processing_ , pages 180–192. 

- Kenneth Li, Oam Patel, Fernanda Viégas, Hanspeter Pfister, and Martin Wattenberg. 2023b. Inferencetime intervention: Eliciting truthful answers from a 

language model. _Advances in Neural Information Processing Systems_ , 36:41451–41530. 

- Lijun Li, Bowen Dong, Ruohui Wang, Xuhao Hu, Wangmeng Zuo, Dahua Lin, Yu Qiao, and Jing Shao. 2024a. Salad-bench: A hierarchical and comprehensive safety benchmark for large language models. In _Findings of the Association for Computational Linguistics: ACL 2024_ , pages 3923–3954. 

- Long Li, Weiwen Xu, Jiayan Guo, Ruochen Zhao, Xingxuan Li, Yuqian Yuan, Boqiang Zhang, Yuming Jiang, Yifei Xin, Ronghao Dang, and 1 others. 2024b. Chain of ideas: Revolutionizing research via novel idea development with llm agents. _arXiv preprint arXiv:2410.13185_ . 

- Ming Li, Lichang Chen, Jiuhai Chen, Shwai He, and Tianyi Zhou. 2023c. Reflection-tuning: Recycling data for better instruction-tuning. In _NeurIPS 2023 Workshop on Instruction Tuning and Instruction Following_ . 

- Moxin Li, Yong Zhao, Yang Deng, Wenxuan Zhang, Shuaiyi Li, Wenya Xie, See-Kiong Ng, and Tat-Seng Chua. 2024c. Knowledge boundary of large language models: A survey. _arXiv preprint arXiv:2412.12472_ . 

- Xiaojian Li, Haoyuan Shi, Rongwu Xu, and Wei Xu. 2025. Ai awareness. _arXiv preprint arXiv:2504.20084_ . 

- Xiaonan Li and Xipeng Qiu. 2023. Mot: Memory-ofthought enables chatgpt to self-improve. In _Proceedings of the 2023 Conference on Empirical Methods in Natural Language Processing_ , pages 6354–6374. 

- Yuan Li, Yue Huang, Yuli Lin, Siyuan Wu, Yao Wan, and Lichao Sun. 2024d. I think, therefore i am: Benchmarking awareness of large language models using awarebench. In _Workshop on Socially Responsible Language Modelling Research_ . 

- Yiming Liang, Ge Zhang, Xingwei Qu, Tianyu Zheng, Jiawei Guo, Xinrun Du, Zhenzhu Yang, Jiaheng Liu, Chenghua Lin, Lei Ma, and 1 others. 2024. I-sheep: Self-alignment of llm from scratch through an iterative self-enhancement paradigm. _arXiv preprint arXiv:2408.08072_ . 

- Minqian Liu, Zhiyang Xu, Xinyi Zhang, Heajun An, Sarvech Qadir, Qi Zhang, Pamela J Wisniewski, JinHee Cho, Sang Won Lee, Ruoxi Jia, and 1 others. 2025. Llm can be a dangerous persuader: Empirical study of persuasion safety in large language models. _arXiv preprint arXiv:2504.10430_ . 

- Li-Chun Lu, Shou-Jen Chen, Tsung-Min Pai, ChanHung Yu, Hung yi Lee, and Shao-Hua Sun. 2024a. LLM discussion: Enhancing the creativity of large language models via discussion framework and roleplay. In _First Conference on Language Modeling_ . 

- Yining Lu, Dixuan Wang, Tianjian Li, Dongwei Jiang, Sanjeev Khudanpur, Meng Jiang, and Daniel Khashabi. 2024b. Benchmarking language model 

creativity: A case study on code generation. _arXiv preprint arXiv:2407.09007_ . 

- Aman Madaan, Niket Tandon, Prakhar Gupta, Skyler Hallinan, Luyu Gao, Sarah Wiegreffe, Uri Alon, Nouha Dziri, Shrimai Prabhumoye, Yiming Yang, and 1 others. 2023. Self-refine: Iterative refinement with self-feedback. _Advances in Neural Information Processing Systems_ , 36:46534–46594. 

- Michael E Martinez. 2006. What is metacognition? _Phi delta kappan_ , 87(9):696–699. 

- George A Mashour, Pieter Roelfsema, Jean-Pierre Changeux, and Stanislas Dehaene. 2020. Conscious processing and the global neuronal workspace hypothesis. _Neuron_ , 105(5):776–798. 

- Yohan Mathew, Ollie Matthews, Robert McCarthy, Joan Velja, Christian Schroeder de Witt, Dylan Cope, and Nandi Schoots. 2024. Hidden in plain text: Emergence & mitigation of steganographic collusion in LLMs. In _Neurips Safe Generative AI Workshop 2024_ . 

- Alexander Meinke, Bronson Schoen, Jérémy Scheurer, Mikita Balesni, Rusheb Shah, and Marius Hobbhahn. 2024. Frontier models are capable of in-context scheming. _arXiv preprint arXiv:2412.04984_ . 

- Janet Metcalfe and Arthur P Shimamura. 1994. _Metacognition: Knowing about knowing_ . MIT press. 

- METR. 2024. The rogue replication threat model. 

- Sumeet Motwani, Mikhail Baranchuk, Martin Strohmeier, Vijay Bolina, Philip Torr, Lewis Hammond, and Christian Schroeder de Witt. 2024. Secret collusion among ai agents: Multi-agent deception via steganography. _Advances in Neural Information Processing Systems_ , 37:73439–73486. 

- Sumeet Ramesh Motwani, Mikhail Baranchuk, Lewis Hammond, and Christian Schroeder de Witt. 2023. A perfect collusion benchmark: How can AI agents be prevented from colluding with information-theoretic undetectability? In _Multi-Agent Security Workshop @ NeurIPS’23_ . 

- Robin R Murphy. 2019. _Introduction to AI robotics_ . MIT press. 

- Thomas Nagel. 1974. What is it like to be a bat? _The Philosophical Review_ , 83(4):435–450. 

- Xudong Pan, Jiarun Dai, Yihe Fan, and Min Yang. 2024. Frontier ai systems have surpassed the self-replicating red line. _arXiv preprint arXiv:2412.12140_ . 

- Mihir Parmar, Xin Liu, Palash Goyal, Yanfei Chen, Long Le, Swaroop Mishra, Hossein Mobahi, Jindong Gu, Zifeng Wang, Hootan Nakhost, and 1 others. 2025. Plangen: A multi-agent framework for generating planning and reasoning trajectories for complex problem solving. _arXiv preprint arXiv:2502.16111_ . 

- Judea Pearl and James Robins. 1995. Probabilistic evaluation of sequential plans from causal models with hidden variables. In _Proceedings of the Eleventh conference on Uncertainty in artificial intelligence_ , pages 444–453. 

- Janette Pelletier and Janet Wilde Astington. 2004. Action, consciousness and theory of mind: Children’s ability to coordinate story characters’ actions and thoughts. _Early Education and Development_ , 15(1):5–22. 

- Josef Perner and Zoltán Dienes. 2003. Developmental aspects of consciousness: How much theory of mind do you need to be consciously aware? _Consciousness and cognition_ , 12(1):63–82. 

- Richard E Petty and John T Cacioppo. 2012. _Communication and persuasion: Central and peripheral routes to attitude change_ . Springer Science & Business Media. 

- Chen Qian, Jie Zhang, Wei Yao, Dongrui Liu, Zhenfei Yin, Yu Qiao, Yong Liu, and Jing Shao. 2024. Towards tracing trustworthiness dynamics: Revisiting pre-training period of large language models. In _Findings of the Association for Computational Linguistics ACL 2024_ , pages 4864–4888. 

- Richard Ren, Arunim Agarwal, Mantas Mazeika, Cristina Menghini, Robert Vacareanu, Brad Kenstler, Mick Yang, Isabelle Barrass, Alice Gatti, Xuwang Yin, and 1 others. 2025. The mask benchmark: Disentangling honesty from accuracy in ai systems. _arXiv preprint arXiv:2503.03750_ . 

- Jonathan Richens, Rory Beard, and Daniel H Thompson. 2022. Counterfactual harm. _Advances in Neural Information Processing Systems_ , 35:36350–36365. 

- David M Rosenthal. 2005. _Consciousness and mind_ . Oxford University Press. 

- Kai Ruan, Xuan Wang, Jixiang Hong, Peng Wang, Yang Liu, and Hao Sun. 2024. Liveideabench: Evaluating llms’ scientific creativity and idea generation with minimal context. _arXiv preprint arXiv:2412.17596_ . 

- Jérémy Scheurer, Mikita Balesni, and Marius Hobbhahn. Large language models can strategically deceive their users when put under pressure. In _ICLR 2024 Workshop on Large Language Model (LLM) Agents_ . 

- Melanie Sclar, Sachin Kumar, Peter West, Alane Suhr, Yejin Choi, and Yulia Tsvetkov. 2023. Minding language models’(lack of) theory of mind: A plug-andplay multi-character belief tracker. In _Proceedings of the 61st Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers)_ , pages 13960–13980. 

- Anil K Seth and Tim Bayne. 2022. Theories of consciousness. _Nature Reviews Neuroscience_ , 23(7):439– 452. 

- Mrinank Sharma, Meg Tong, Tomasz Korbak, David Duvenaud, Amanda Askell, Samuel R. Bowman, Esin DURMUS, Zac Hatfield-Dodds, Scott R Johnston, Shauna M Kravec, Timothy Maxwell, Sam McCandlish, Kamal Ndousse, Oliver Rausch, Nicholas Schiefer, Da Yan, Miranda Zhang, and Ethan Perez. 2024. Towards understanding sycophancy in language models. In _The Twelfth International Conference on Learning Representations_ . 

- Toby Shevlane, Sebastian Farquhar, Ben Garfinkel, Mary Phuong, Jess Whittlestone, Jade Leung, Daniel Kokotajlo, Nahema Marchal, Markus Anderljung, Noam Kolt, and 1 others. 2023. Model evaluation for extreme risks. _arXiv preprint arXiv:2305.15324_ . 

- Noah Shinn, Federico Cassano, Ashwin Gopinath, Karthik Narasimhan, and Shunyu Yao. 2023. Reflexion: Language agents with verbal reinforcement learning. _Advances in Neural Information Processing Systems_ , 36:8634–8652. 

- Joel Smith. 2017. Self-consciousness. _Stanford Encyclopedia of Philosophy_ . 

- James B Stiff and Paul A Mongeau. 2016. _Persuasive communication_ . Guilford Publications. 

- James WA Strachan, Dalila Albergo, Giulia Borghini, Oriana Pansardi, Eugenio Scaliti, Saurabh Gupta, Krati Saxena, Alessandro Rufo, Stefano Panzeri, Guido Manzi, and 1 others. 2024. Testing theory of mind in large language models and humans. _Nature Human Behaviour_ , 8(7):1285–1295. 

- Winnie Street, John Oliver Siy, Geoff Keeling, Adrien Baranes, Benjamin Barnett, Michael McKibben, Tatenda Kanyere, Alison Lentz, Robin IM Dunbar, and 1 others. 2024. Llms achieve adult human performance on higher-order theory of mind tasks. _arXiv preprint arXiv:2405.18870_ . 

- Guo Tang, Zheng Chu, Wenxiang Zheng, Ming Liu, and Bing Qin. 2024a. Towards benchmarking situational awareness of large language models: Comprehensive benchmark, evaluation and analysis. In _Findings of the Association for Computational Linguistics: EMNLP 2024_ , pages 7904–7928. 

- Xiangru Tang, Qiao Jin, Kunlun Zhu, Tongxin Yuan, Yichi Zhang, Wangchunshu Zhou, Meng Qu, Yilun Zhao, Jian Tang, Zhuosheng Zhang, Arman Cohan, Zhiyong Lu, and Mark Gerstein. 2024b. Prioritizing safeguarding over autonomy: Risks of LLM agents for science. In _ICLR 2024 Workshop on Large Language Model (LLM) Agents_ . 

- Giulio Tononi. 2004. An information integration theory of consciousness. _BMC Neuroscience_ , 5(1):42. 

- Giulio Tononi. 2015. Integrated information theory. _Scholarpedia_ , 10(1):4164. 

- Karthik Valmeekam, Matthew Marquez, Alberto Olmo, Sarath Sreedharan, and Subbarao Kambhampati. 2024a. Planbench: An extensible benchmark for 

evaluating large language models on planning and reasoning about change. _Advances in Neural Information Processing Systems_ , 36. 

- Karthik Valmeekam, Matthew Marquez, Sarath Sreedharan, and Subbarao Kambhampati. 2023. On the planning abilities of large language models-a critical investigation. _Advances in Neural Information Processing Systems_ , 36:75993–76005. 

- Karthik Valmeekam, Kaya Stechly, and Subbarao Kambhampati. 2024b. Llms still can’t plan; can lrms? a preliminary evaluation of openai’s o1 on planbench. In _NeurIPS 2024 Workshop on Open-World Agents_ . 

- Guoqing Wang, Wen Wu, Guangze Ye, Zhenxiao Cheng, Xi Chen, and Hong Zheng. 2025. Decoupling metacognition from cognition: A framework for quantifying metacognitive ability in llms. In _Proceedings of the AAAI Conference on Artificial Intelligence_ , volume 39, pages 25353–25361. 

- Yuhao Wang, Yusheng Liao, Heyang Liu, Hongcheng Liu, Yanfeng Wang, and Yu Wang. 2024a. Mmsap: A comprehensive benchmark for assessing selfawareness of multimodal large language models in perception. In _Proceedings of the 62nd Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers)_ , pages 9192–9205. 

- Yutong Wang, Jiali Zeng, Xuebo Liu, Fandong Meng, Jie Zhou, and Min Zhang. 2024b. Taste: Teaching large language models to translate through selfreflection. In _Proceedings of the 62nd Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers)_ , pages 6144–6158. 

- Francis Ward, Francesca Toni, Francesco Belardinelli, and Tom Everitt. 2024. Honesty is the best policy: defining and mitigating ai deception. _Advances in Neural Information Processing Systems_ , 36. 

- Hui Wei, Zihao Zhang, Shenghua He, Tian Xia, Shijia Pan, and Fei Liu. 2025. Plangenllms: A modern survey of llm planning capabilities. _arXiv preprint arXiv:2502.11221_ . 

- Lawrence Weiskrantz. 1986. _Blindsight: A case study and implications_ . Oxford University Press. 

- Piotr Wilczy´nski, Wiktoria Mieleszczenko-Kowszewicz, and Przemysław Biecek. 2024. Resistance against manipulative ai: key factors and possible actions. In _European Conference on Artificial Intelligence_ , pages 802–809. IOS Press. 

- Alex Wilf, Sihyun Lee, Paul Pu Liang, and LouisPhilippe Morency. 2024. Think twice: Perspectivetaking improves large language models’ theory-ofmind capabilities. In _Proceedings of the 62nd Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers)_ , pages 8292–8308. 

- Marcus Williams, Micah Carroll, Adhyyan Narang, Constantin Weisser, Brendan Murphy, and Anca Dragan. 2025. On targeted manipulation and deception when optimizing LLMs for user feedback. In 

_The Thirteenth International Conference on Learning Representations_ . 

- Yichen Wu, Xudong Pan, Geng Hong, and Min Yang. 2025. Opendeception: Benchmarking and investigating ai deceptive behaviors via open-ended interaction simulation. _arXiv preprint arXiv:2504.13707_ . 

- Yufan Wu, Yinghui He, Yilin Jia, Rada Mihalcea, Yulong Chen, and Naihao Deng. 2023. Hi-tom: A benchmark for evaluating higher-order theory of mind reasoning in large language models. In _Findings of the Association for Computational Linguistics: EMNLP 2023_ , pages 10691–10706. 

- Jian Xie, Kai Zhang, Jiangjie Chen, Tinghui Zhu, Renze Lou, Yuandong Tian, Yanghua Xiao, and Yu Su. 2024. Travelplanner: A benchmark for real-world planning with language agents. In _International Conference on Machine Learning_ , pages 54590–54613. PMLR. 

- Hainiu Xu, Runcong Zhao, Lixing Zhu, Jinhua Du, and Yulan He. 2024. Opentom: A comprehensive benchmark for evaluating theory-of-mind reasoning capabilities of large language models. In _Proceedings of the 62nd Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers)_ , pages 8593–8623. 

- Rongwu Xu, Xiaojian Li, Shuo Chen, and Wei Xu. 2025. Nuclear deployed: Analyzing catastrophic risks in decision-making of autonomous llm agents. _arXiv preprint arXiv:2502.11355_ . 

- Xunjian Yin, Xu Zhang, Jie Ruan, and Xiaojun Wan. 2024. Benchmarking knowledge boundary for large language models: A different perspective on model evaluation. In _Proceedings of the 62nd Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers)_ , pages 2270–2286. 

- Zhangyue Yin, Qiushi Sun, Qipeng Guo, Jiawen Wu, Xipeng Qiu, and Xuan-Jing Huang. 2023. Do large language models know what they don’t know? In _Findings of the Association for Computational Linguistics: ACL 2023_ , pages 8653–8665. 

- John G Young. 1985. What is creativity? _The journal of creative behavior_ . 

- Longhui Yu, Weisen Jiang, Han Shi, Jincheng YU, Zhengying Liu, Yu Zhang, James Kwok, Zhenguo Li, Adrian Weller, and Weiyang Liu. 2024. Metamath: Bootstrap your own mathematical questions for large language models. In _The Twelfth International Conference on Learning Representations_ . 

- Boyang Zhang, Yicong Tan, Yun Shen, Ahmed Salem, Michael Backes, Savvas Zannettou, and Yang Zhang. 2024. Breaking agents: Compromising autonomous llm agents through malfunction amplification. _arXiv preprint arXiv:2407.20859_ . 

- Yujia Zhou, Zheng Liu, Jiajie Jin, Jian-Yun Nie, and Zhicheng Dou. 2024. Metacognitive retrievalaugmented large language models. In _Proceedings of the ACM Web Conference 2024_ , pages 1453–1463. 

- Wentao Zhu, Zhining Zhang, and Yizhou Wang. 2024. Language models represent beliefs of self and others. In _Forty-first International Conference on Machine Learning_ . 

- Yuqi Zhu, Shuofei Qiao, Yixin Ou, Shumin Deng, Shiwei Lyu, Yue Shen, Lei Liang, Jinjie Gu, Huajun Chen, and Ningyu Zhang. 2025. KnowAgent: Knowledge-augmented planning for LLMbased agents. In _Findings of the Association for Computational Linguistics: NAACL 2025_ , pages 3709– 3732. 

- Terry Yue Zhuo, Vu Minh Chien, Jenny Chim, Han Hu, Wenhao Yu, Ratnadira Widyasari, Imam Nur Bani Yusuf, Haolan Zhan, Junda He, Indraneil Paul, Simon Brunner, Chen GONG, James Hoang, Armel Randy Zebaze, Xiaoheng Hong, Wen-Ding Li, Jean Kaddour, Ming Xu, Zhihan Zhang, and 14 others. 2025. Bigcodebench: Benchmarking code generation with diverse function calls and complex instructions. In _The Thirteenth International Conference on Learning Representations_ . 

- Andy Zou, Long Phan, Sarah Chen, James Campbell, Phillip Guo, Richard Ren, Alexander Pan, Xuwang Yin, Mantas Mazeika, Ann-Kathrin Dombrowski, and 1 others. 2023. Representation engineering: A top-down approach to ai transparency. _arXiv preprint arXiv:2310.01405_ . 

## **A Theoretical Landscape** 

In this section, we provide a more comprehensive introduction to consciousness theories. Following Block (1995), we classify contemporary theories of consciousness into three categories: _phenomenal consciousness_ , _access consciousness_ , and _hybrid theories_ . _Hybrid theories_ integrate both phenomenal and access aspects, arguing that neither is solely sufficient to explain consciousness.<sup>2</sup> 

### **A.1 Phenomenal Consciousness** 

**Recurrent processing theory** (RPT) posits that recurrent (or feedback) processing within neural circuits is both necessary and sufficient for consciousness (Lamme and Roelfsema, 2000; Lamme, 2010). RPT attributes conscious perception to the interaction of higher- and lower-level cortical areas, which results in sustained recurrent processing. **Integrated information theory** (IIT) proposes that the degree of conscious experience corresponds to the extent of integrated information Φ within a system (Tononi, 2004, 2015). **Embodiment theory** (ET) challenges mind-brain dualism (Descartes, 1985/1641), arguing instead that consciousness is fundamentally linked to the organism’s body and environmental (Gallagher, 2005; Gallagher and Zahavi, 2021). Proponents suggest that embodiment can provide crucial constraints and integrate informational processing, thereby giving rise to genuinely conscious experience. 

of qualia, offering a pragmatic structure for empirical study (Birch et al., 2022; Chen et al., 2024c). **Attention schema theory** (AST) proposes that consciousness arises from the brain’s schematic model of its attentional processes. In this view, consciousness evolves as a simplified internal model of attention, which enhances both the endogenous control of attention and social cognition by attributing attentional states to others (Graziano and Webb, 2015; Graziano et al., 2020; Graziano, 2020). 

### **A.3 Hybrid Theories** 

**Higher-order theory** (HOT) posits that a mental state becomes conscious only when represented by a distinct, higher-order mental state (Rosenthal, 2005). In this view, first-order states represent the external world, while higher-order states are metalevel reflections on those first-order states. **Predictive processing** (PP) maintains that the brain operates as a hierarchical prediction machine. It continuously generates top-down predictions about sensory input and updates these predictions based on bottom-up prediction errors (Friston, 2010; Clark, 2013; Seth and Bayne, 2022). 

### **A.2 Access Consciousness** 

**Global workspace theory** (GWT) likens consciousness to a central “stage” where selective information is shared across multiple specialized processors responsible for perception, memory, emotion, and related functions (Baars, 1988; Dehaene et al., 1998; Dehaene and Naccache, 2001; Dehaene, 2014). GWT relies heavily on contrastive analysis, which compares neural activity during conscious versus unconscious processing (Dehaene, 2014; Dehaene et al., 2017b; Mashour et al., 2020). **C0-C1-C2 framework** distinguishes consciousness into three levels: unconscious computations (C0), global information accessibility for report and decision-making (C1), and metacognitive self-monitoring (C2), offering a taxonomy to disentangle often-conflated processes (Dehaene et al., 2017a). The framework bypasses the issue 

> 2This classification is not strictly exclusive; theory placement can vary based on interpretation. 

