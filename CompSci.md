# **A Theory of Consciousness from a Theoretical Computer Science Perspective: Insights from the Conscious Turing Machine** 

Lenore Blum and Manuel Blum<sup>**†**</sup> 

## **Abstract** 

The quest to understand consciousness, once the purview of philosophers and theologians, is now actively pursued by scientists of many stripes. We examine consciousness from the perspective of **Theoretical Computer Science (TCS)** , a branch of mathematics concerned with understanding the underlying principles of computation and complexity, including the implications and surprising consequences of resource limitations. 

We are inspired by Alan Turing’s simple yet powerful definition of a computer, the **Turing Machine (TM)** , and by the **Global Workspace Theory (GWT)** of consciousness originated by cognitive neuroscientist Bernard Baars and further developed by him, Stanislas Dehaene, JeanPierre Changeux, George Mashour and others. We are _not_ looking for a complex model of the brain nor of cognition but for a simple substrate independent _computational_ model of (the admittedly complex concept of) consciousness. 

We do this by defining the **Conscious Turing Machine (CTM)** , also called a Conscious AI, and then we define consciousness and related notions _in the_ **_CTM_** . While these are only mathematical **TCS** definitions, we suggest _why_ the **CTM** has _feelings_ of consciousness. The **TCS** perspective provides a simple _framework_ to employ tools from computational complexity theory and machine learning to help us understand consciousness and related concepts. 

Previously we explored explanations for the feelings of pain and pleasure in the **CTM** . Here we consider additional phenomena generally associated with consciousness, again from the perspective of the **CTM** . We start with three examples related to vision (blindsight, inattentional blindness, and change blindness), then follow with a discussion of dreams, altered states, and free will. We give explanations _derived from the model_ and draw confirmation from consistencies _at a high level_ – well above the level of neurons – with the psychology and neuroscience literature. This paper is intended to be an introduction to a much-expanded monograph, in preparation. 

**Key words:** feelings of consciousness, theoretical computer science, substrate independent model, computational model, global workspace, multi-modal, model of the world, phenomenal consciousness, the hard problem. 

> **†** The work of Lenore Blum and Manuel Blum was supported in part by CMU, in part by a sabbatical year from CMU at the Simon’s Institute for the Theory of Computing, and in part by a gift from UniDT. Email addresses: lblum@cs.cmu.edu and <u>mblum@cs.cmu.edu . The definition of the</u> **Conscious Turing Machine** ( **CTM** ) first appeared in (Blum & Blum, 2021). To be self-contained, a streamlined version of the basic definition of the model is presented here as well as amplification of key components and arguments for the “feeling of consciousness”. The sections in this paper on _Blindsight, Inattentive Blindness, Change Blindness, Illusions, Dream Creation, Free Will, and Altered States of Consciousness_ in the **CTM** are new. A version of this paper has been published in _PNAS_ (Blum & Blum, 2022). 

<mark>© 2022 Blum & Blum</mark> 

1 

## **Introduction: Why a Theoretical Computer Science Perspective?** 

Thanks to major advances in cognitive neuroscience, humanity is now on the brink of understanding how the brain achieves consciousness. In 1988, cognitive neuroscientist Bernard Baars proposed a **Global Workspace Theory (GWT)** of the brain, sketched its architecture, and outlined its implications for understanding consciousness. See (Baars B. J., 1988)<sup>**2**</sup> and (Baars B. J., 2019). That, together with the invention of fMRI in 1990, and the seminal investigations by Francis Crick and Christof Koch (Crick & Koch, 1990) into the neural correlates of consciousness, helped shake off the taboo on the scientific study of consciousness. As a consequence, the quest to understand consciousness is now actively pursued by scientists of many stripes.<sup>**3**</sup> 

We study consciousness from the perspective of **Theoretical Computer Science (TCS)** , a branch of mathematics concerned with understanding the _underlying principles_ of _computation_ .<sup>**4**</sup> These principles largely include the _complexity_ of computation, which deals with the consequences and _unexpected usefulness_ of taking resource limitations into account. This perspective has provided not only a theoretical foundation for the computer revolution but also surprising new concepts and ingenious applications stemming from considerations of computational complexity. **TCS** is our principal tool. We claim that its perspective and unique insights _add_ to the understanding of consciousness and related concepts such as qualia and free will. Demonstrating this is a major goal of our work. 

With this in mind, we give a simple abstract substrate-independent _computational_ model of consciousness that we call the **Conscious Turing Machine (CTM)** (see Chapter 10). The **CTM** is inspired by Alan Turing’s simple yet powerful model of computation, the **Turing Machine (TM)** , by Bernard Baars’ **GWT** , and by the **Global Neuronal Workspace Theory (GNWT)** of (Dehaene & Changeux, 2011) and (Mashour, Roelfsema, Changeux, & Dehaene, 2020). 

We are not looking to model the brain or suggest neural correlates of consciousness – however interesting that may be. We are looking to understand consciousness and how a machine might experience feelings. Our intent is to come to terms, eventually, with the hard problem (Chalmers, 1995). Our view is that consciousness is a property of all properly organized computing systems, whether made of flesh and blood or metal and silicon. Confirmation for explanations from the **CTM** come from consistencies _at a high level_ – well above the level of 

> **2** Baars’ **GWT** is strongly influence by earlier work in cognitive science, much of which was done at Carnegie Mellon: (Simon, 1969), (Reddy, 1976), (Newell, 1990) and (Anderson, 1996). 

> **3** The various approaches to the study of consciousness include _psychological_ (James, 1890) and (Freud S. , 1900); _philosophical_ (Dennett D. C., 1991) and (Chalmers, 1996); _information theoretic_ measures of consciousness (Tononi, 2004) and (Tononi & Koch, 2015); _structura_ l (Baddeley & Hitch, 1974); and _neural correlates_ (Dehaene & Changeux, 2011). Our approach to consciousness is _architectural_ . It is informed by and close in spirit to (Baars B. J., 1997) and (Dehaene S. , Consciousness and the Brain: Deciphering How the Brain Codes Our Thoughts, 2014). 

The architectural approach to the study of consciousness was inspired by the architectural models of cognition. These were developed largely at Carnegie Mellon University by Herb Simon’s Sciences of the Artificial (Simon, 1969), Raj Reddy’s Blackboard Model (Reddy, 1976), Allen Newell’s Unified Theories of Cognition (Newell, 1990), and John Anderson’s ACT-R (Anderson, 1996). The global workspace idea is due to Newell. An important more recent architectural model of cognition is LIDA (Baars & Franklin, 2009). 

> **4** (Sipser, 2013) is a great introduction to **TCS** . 

2 

<mark>© 2022 Blum & Blum</mark> 

neurons – with the psychology and neuroscience literature,<sup>**5**</sup> and from agreement with aspects of other theories of consciousness (see Chapter 5). 

In this introduction, we present a brief overview of **TCS** and **CTM** using popular terms as they are typically informally understood. The perspective on **TCS** includes an example of the relevant seemingly paradoxical concept of pseudo-randomness that got defined and understood by **TCS.** In those same terms, we outline some of our understanding of consciousness from the **CTM** . These informal definitions and understandings from **CTM** are formalized after this introduction. 

**The reader who wants the formal treatment straightaway can skip from here directly to Chapter 10.** 

What is **Theoretical Computer Science (TCS)?** Alan Turing’s seminal paper “On computable numbers” (Turing A. M., 1937) is arguably the genesis of **TCS** . That paper presents a formal mathematical definition of a “computing machine”, now known as the **Turing Machine (TM)** . In it, Turing defines a simple theoretical universal programmable computer<sup>**6**</sup> that can compute any function computable by any computer or supercomputer, though of course it looks nothing like any modern-day computing machine. It was not until a decade later that Turing wrote the specs for a possible implementation.<sup>**7**</sup> Theorems are the raison d'être of mathematical theories, and Turing proved what might be called the first theorem of **TCS** , namely the _unsolvability_ of the _Halting Problem_ . In modern parlance, this theorem proves there can be no universal (debugger) program for determining which computer programs halt and which do not: it is just not possible to construct one. This result is equivalent to the undecidability of elementary number theory (Church, 1936), and it implies a weak form of Kurt Gödel’s First Incompleteness Theorem (Gödel, 1931).<sup>**8**</sup> 

After Gödel and Turing, mathematical logicians started categorizing which problems were solvable, which not, as well as investigating the esoteric hierarchy of unsolvable problems. 

With the advent and wider availability of computing machines in the 1960’s, it soon became clear that a number of important problems that were solvable in principle could not in fact be solved, not even with the fastest conceivable computers, and that this was not a problem with the state of technology but something deeper.<sup>**9**</sup> 

> **5** We note a historical synergy between theoretical computer science and neuroscience. Turing’s simple computer model led neuroscientist Warren S. McCulloch and mathematician Walter Pitts to define their formal neuron, itself a simple model of a neuron (McCulloch & Pitts, 1943). Mathematics forced their model to have inhibition, not just excitation - because without inhibition, (loop-free) circuits of formal neurons can only compute monotonic functions - and these do not suffice to build a universal Turing Machine. The McCulloch-Pitts neuron also gave rise to the mathematical formalization of neural nets (Wikipedia, 2022) and subsequent deep learning algorithms (Goodfellow, Bengio, & Courville, 2016), further illustrating ongoing synergies. 

> **6** In the mathematical tradition going back to Euclid, of formulating axioms (basic premises) and proving theorems (deriving consequences), Turing identified fundamental principles (the Turing Machine) that lead to unexpected consequences (universal Turing Machine, the halting problem, etc.) and a deep understanding of computation. Many other models of discrete computation such as the lambda calculus of Alonzo Church (Church, 1936) give rise to the same set of computable functions. This gives credence to the ChurchTuring thesis that no reasonable model of computation can compute more than what a Turing Machine can compute. (See (Yao, 2003) for implications to classical physics.) 

> **7** Although Turing’s 1937 paper was strictly a paper in mathematical logic – there were no computers at the time – Turing did intend to construct a practical programmable computing machine. In 1945, he brought with him to the British National Physical Laboratory an 86page detailed blueprint for an Automatic Computing Engine (ACE), a universal programable computer, which he intended to build (Turing A. M., 1945). Politics intervened and it was never built, only the less ambitious Pilot ACE (Hodges, 1992). 

> **8** Before Gödel and Turing, mathematicians had the unshakable belief that with enough knowledge and work, any mathematical problem could be solved. As the mathematician David Hilbert famously said in 1930 at his retirement address (Dawson, 1997): “This conviction of the solvability of every mathematical problem is a powerful incentive to the worker. We hear within us the perpetual call: There is the problem. Seek its solution. You can find it by pure reason, for in mathematics there is no _ignorabimus_ [sic].” 

> **9** Suppose that when program P is run on computer C, on any input of length n, it has run time 2n. Let C+ be the same computer except that C<sup>+</sup> runs twice as fast as C. Then program P, run on computer C<sup>+</sup> , on any input of length n+1, will have run time 2<sup>n+1</sup> /2 = 2<sup>n</sup> , which is 

3 

<mark>© 2022 Blum & Blum</mark> 

Researchers in the emerging field of theoretical computer science<sup>**10**</sup> realized that among natural finite (and therefore solvable) problems there appeared to be a dichotomy between those problems that were _feasibly (efficiently) solvable_ and those that were not, mirroring the earlier dichotomy between solvable and unsolvable. Feasibly solvable became formalized mathematically as _solvable_ ( _by some computer program) in polynomial time (_ **_P_** _)_ . Furthermore, the realization emerged that problems solvable in polynomial time and problems _checkable in polynomial time (_ **_NP_** _)_ might not be equivalent.<sup>**11**</sup> Indeed, deciding the equivalence (or not) would answer the famous million-dollar **_P =? NP_** question, see (Goldreich, 2010). 

Besides defining a hierarchy of serial fast (poly time) computational complexity classes, **TCS** defines a hierarchy of parallel superfast ( _polylog time_ ) computational complexity classes. Both hierarchies inform the definitions and choices employed in our model. 

Understanding the dichotomy between _easy_ and _hard_ , _quick_ and _slow,_ and their implications launched a complexity revolution with a rich theory, reframing of ideas, novel concepts and stunning applications. Indeed, developments in computational complexity over the past 40 years have shown how to use hardness to our advantage, to deal with seemingly impossible problems. This has created a paradigm shift in mathematics, namely the ability to exploit the hardness of some problems to resolve others.<sup>**12**</sup> 

We illustrate with the (relevant) concept of a _computer-generated random sequence,_ called a _pseudo-random sequence_ . 

On the face of it, the very idea of a _pseudo-random sequence_ is so incongruous that von Neumann joked (von Neumann, 1951), “Anyone who considers arithmetical methods of producing random digits is, of course, in a state of sin.” 

More precisely, a _pseudo-random sequence generator_ is a _feasible (polynomial time)_ computer program for generating sequences that cannot be distinguished from truly random sequences (generated by independent tosses of a fair coin) by any feasible computer program. Thus, in the polynomial time world in which we live, pseudo-random sequences are, for all intents and purposes, truly random.<sup>**13**</sup> This understanding was impossible without the clarifications made by **TCS** and the distinctions between polynomial and superpolynomial complexity. (See (Yao, 1982) and (Yao, 2003).) 

An application of the above ideas is to replace the use of random sequences in the Conscious Turing Machine ( **CTM** ) by sequences produced by pseudo-random generators supplied with (short) random seeds. In particular, 

the same running time as C on any input of length n. **TCS** considers the increased speed of C<sup>+</sup> (and therefore C<sup>++</sup> , C<sup>+++</sup> , …) over that of C to be insignificant for running P when n is large. 

> **10** Early researchers in computational complexity included Jack Edmonds (Edmonds, 1965), Stephen Cook (Cook, 1971), Richard Karp (Karp, 1972), and Leonid Levin (Levin, 1973). 

> **11** Solvable in polynomial time ( **P** ) means it is possible to find a solution in time polynomial in the size of the problem instance. Checkable in polynomial time ( **NP** ) means that given a purported solution, its correctness can be checked in time that is polynomial in the size of the problem instance. On the face of it, finding a solution seems harder than checking it. Properly coloring the nodes of a graph with 3 colors is hard ( **NP** -hard so likely not in **P** ), while checking if a 3-coloring is proper, meaning that no edge joins two nodes of the same color, is easy (in **P** ). 

> **12** Modern secure communication is based on mathematically embedding hard number theoretic problems, e.g., the integer factoring problem, in digital messages. Breaking the security would be tantamount to solving the hard problem. 

> **13** Such pseudo-random sequence generators are randomness amplifiers. From a short random seed, they efficiently generate long sequences that are indistinguishable in polynomial time from truly random sequences of the same length. 

4 

<mark>© 2022 Blum & Blum</mark> 

if the probabilistic **CTM** has “free will”, as will be argued, then so does this deterministic **CTM** . This free will of a deterministic **CTM** is counter to some and perhaps much of the thinking on determinism.<sup>**14**</sup> 

**Now for consciousness.** The **TCS** perspective is employed in defining the Conscious Turing Machine ( **CTM** ), a simple machine that formalizes a modified version of the Global Workspace Theory ( **GWT** ) of consciousness. 

Baars describes _consciousness_ through a theater analogy as the activity of actors in a play performing on the stage of Working Memory, their performance under observation by a huge audience of unconscious processors sitting in the dark (Baars B. J., 1997).<sup>**15**</sup> 

In the **CTM** , the stage is represented by a Short Term Memory ( **STM** ) that at any moment in time contains **CTM** ’s **conscious content** . The audience members are represented by an enormous collection of powerful processors – each with its own expertise – that make up **CTM’s** Long Term Memory ( **LTM** ) (section 1.1.1). These **LTM** processors make predictions and get feedback from **CTM’s** world. Based on this feedback, **learning** algorithms Internal to each processor improve that processor’s behavior (section 0). 

**LTM** processors, each with their own specialty, **compete** (sections 1.1.2 and 1.3) to get their questions, answers, and information in the form of **chunks** (section 1.1.3) on the stage for immediate **broadcast** to the audience. **Conscious awareness** (elsewhere called **attention** ) is defined formally in the **CTM** as the reception by the **LTM** processors of the broadcast of **CTM** ’s conscious content. In time, some of these processors become connected by **links** (section 1.1.4) turning **conscious communication** (through **STM** ) into **unconscious communication** (through **links** ) between **LTM** processors. Communication via links about a broadcasted chunk reinforces its conscious awareness, a process that Dehaene, Changeaux, et al call **ignition** (Dehaene & Changeux, 2005). 

While these definitions are natural, they are merely definitions: they do not prove that the **CTM** is conscious in the sense that the term is normally used. For that, we argue that these definitions and explanations capture commonly accepted intuitive concepts of consciousness (Chapters 2) and agree, at a high-level, with cognitive neuroscience explanations of phenomena generally associated with consciousness. (Chapter 3). 

Complexity considerations enter into fixing the detailed definition of **CTM** . These details include, for example, 

1. the formal definition of a **chunk** , which is the information that each **LTM** processor puts into the _competition_ for consciousness at each and every tick of the clock (section 1.2), 

2. the fast **probabilistic competition algorithm** that selects which one of the many competing chunks reaches consciousness (sections 1.3 and 1.4), 

3. the **machine learning algorithms** (section 0) in each processor that use feedback from global broadcasts, other processors, and the outside world, to update the **CTM’s** competitiveness and reliability, and 

4. the **memory** that in each **LTM** processor is **random access** rather than the **linear access (FILO)** of Turing machine tapes, because random access is needed for such things as fast binary search. 

Complexity considerations, particularly the consequences of limited resources, play a crucial role in our high level explanations for consciousness-related phenomena such as change blindness and the feeling of free will.<sup>**16**</sup> 

> **14** “ <mark>Many thinkers, indeed, believe that the determinism we find in the physical world seems to be incompatible with freedom in the sense implied by f</mark> ree will” (Lavazza, 2019). The fact that a random number generator can be replaced by a pseudo-random number generator equipped with a small random seed, on the other hand, suggests otherwise. 

> **15** See Figure 2-1 on page 42 & 43 of (Baars B. J., 1997). 

> **16** Eric Horvitz has pointed out the role limited resources plays for intelligent systems, see e.g., (Gershman, Horvitz, & Tenenbaum, 2015). 

5 

<mark>© 2022 Blum & Blum</mark> 

Although inspired by Turing’s simple yet powerful model of a computer, the **CTM** is **_not_** a standard Turing Machine. That’s because what gives the **CTM** its “feeling of consciousness”, whether it is awake (Chapter 2) or dreaming (section 3.5), is not its computing power nor its input-output maps, but its _Global Workspace architecture,_ its _predictive dynamics_ (cycles of prediction, feedback and learning, section 0), its _rich multi-modal inner language_ (which we call **Brainish** , section 1.2) and certain _special_ **LTM** _processor_ s including an **Inner generalized Speech processor** and a **Model-of-the-World processor** (Chapter 2). 

As we have said, we are not looking for a model of the brain but for a simple model of consciousness, and even there, the **CTM** model can hardly be expected to explain everything: it is too simple for that. The reasonableness of the model (and its **TCS** perspective) should be judged by its contribution to the discussion and understanding of consciousness and related “hard” problems. 

This paper presents an overview of the **CTM** model: we refer the reader to our first paper (Blum & Blum, 2021) for additional details. Whereas that (first) paper explores explanations for the feelings of pain and pleasure in the **CTM**<sup>**17**</sup> , this (second) paper explores other phenomena generally associated with consciousness (in Chapter 3) such as dreams and free will. We also consider three examples related to vision (blindsight, inattentional blindness, and change blindness), then follow with a discussion of dreams, free will and altered states. We give explanations derived from the model and draw confirmation from consistencies at a high level with the cognitive neuroscience literature. Confirmation for the model also comes from agreement with aspects of other theories of consciousness. 

These two papers are intended to be an introduction to an expanded monograph (Blum, Blum, & Blum, monograph in preparation). 

> **17** For an update on pain and pleasure in the **CTM** , see Chapter 4, _The Hard Problem for Pain and Pleasure_ , in https://arxiv.org/abs/2011.09850. 

6 

<mark>© 2022 Blum & Blum</mark> 

#### **TABLE OF CONTENTS** 

|**ABSTRA**|**CT .......................................................................................................................................................................... 1**|
|---|---|
|**INTROD**|**UCTION: WHY A THEORETICAL COMPUTER SCIENCE PERSPECTIVE? ....................................................................... 2**|
|**1**<br>**TH**|**E CTM MODEL ....................................................................................................................................................... 8**|
|1.1|BASICCTM STRUCTURE+ DEFINITION OF“CONSCIOUSNESS IN THECTM” ................................................................................ 8|
||_Short Term Memory (STM) & Long Term Memory (LTM) Processors .................................................................... 8_|
||_The Up-Tree & Down-Tree ..................................................................................................................................... 8_|
||_Conscious Content, Conscious Awareness & Streams of Consciousness ................................................................ 9_|
||_Links, Unconscious Communication & Global Ignition ........................................................................................... 9_|
||_Input & Output Maps, Sensors & Actuators ......................................................................................................... 10_|
||_Summary of Connections ..................................................................................................................................... 10_|
|1.2|BRAINISH(THECTM’SMULTI-MODALINNERLANGUAGE), CHUNKS& GISTS........................................................................... 11|
|1.3|(PROBABILISTIC) UP-TREECOMPETITION, COIN-FLIPNEURON& COMPETITIONFUNCTIONS....................................................... 12|
|1.4|COMPLEXITY OFCOMPUTATION& TIMEDELAY FORCONSCIOUSAWARENESS........................................................................... 14|
|1.5|MEMORIES& THEHIGHLEVELSTORY............................................................................................................................... 14|
|1.6|PREDICTIVEDYNAMICS= PREDICTION+ FEEDBACK+ LEARNING(SLEEPINGEXPERTSALGORITHM) ................................................ 15|
|1.7|COMPARISON OFCTMWITH THEGLOBALWORKSPACETHEORYMODEL................................................................................. 16|
|**2**<br>**TH**|**E FEELING OF CONSCIOUSNESS ............................................................................................................................ 17**|
|**3**<br>**HIG**|**H LEVEL EXPLANATIONS ..................................................................................................................................... 20**|
|3.1|BLINDSIGHT................................................................................................................................................................. 20|
|3.2|INATTENTIONALBLINDNESS............................................................................................................................................. 20|
|3.3|CHANGEBLINDNESS...................................................................................................................................................... 21|
|3.4|ILLUSIONS.................................................................................................................................................................... 22|
|3.5|DREAMCREATION......................................................................................................................................................... 23|
|3.6|ALTEREDSTATES OFCONSCIOUSNESS................................................................................................................................ 25|
|3.7|FREEWILL................................................................................................................................................................... 26|
|**4**<br>**SU**|**MMARY .............................................................................................................................................................. 28**|
|**5**<br>**REL**|**ATION TO OTHER THEORIES OF CONSCIOUSNESS ............................................................................................... 29**|
|**ACKNOW**|**LEDGEMENTS .................................................................................................................................................... 30**|
|**FAQ ......**|**........................................................................................................................................................................... 31**|
|**ABOUT T**<br>**REFEREN**|**HE AUTHORS OF THE EXPANDED MONOGRAPH (BLUM, BLUM, & BLUM, MONOGRAPH IN PREPARATION). ...... 37**<br>**CES .................................................................................................................................................................... 38**|



7 

<mark>© 2022 Blum & Blum</mark> 

## **1 The CTM Model** 

### **1.1 Basic CTM Structure + Definition of “Consciousness in the CTM”** 

Throughout this paper, statements about the Conscious Turing Machine ( **CTM** ) are printed in black. Examples of human and animal consciousness, generally printed in burgundy, are intended merely to clarify concepts and arguments. Burgundy-colored statements also refer to features that a human or animal _would_ have if it were correctly modeled by **CTM** . 

The **CTM** is (a device that is defined by) a **7** -tuple, 



<!-- Start of picture text -->
< STM, LTM, Up-Tree, Down-Tree, Links, Input, Output > , 18<br><!-- End of picture text -->

whose components are described in the rest of this section 1.1 (for more details, see (Blum & Blum, 2021)). The **CTM** has a clock that measures time in discrete clock ticks, **t = 0, 1, 2, …, T ≈ 10**<sup>**10**</sup> **,** roughly **10** ticks per second, that being the alpha rhythm of the brain. The **CTM** has a finite lifetime, **T** . It is born at time **0** , and dies at time **T** . 



##### **Short Term Memory (STM) & Long Term Memory (LTM) Processors** 

In the **CTM** , the stage (conscious arena) is represented by a Short Term Memory ( **STM** ). This is a small memory capable of holding a single **chunk** (defined in section 1.2). 

The audience (in the unconscious arena) is represented by a massive collection of **N > 10**<sup>**7**</sup> powerful parallel random-access processors **,** each with their own random-access memory, each memory large enough to hold a small multiple of **T** chunks. These together make up the **Long Term Memory** ( **LTM** ). Each **LTM** processor runs a number of algorithms, one of which is the processor’s personal **Sleeping Experts** algorithm (section 0). All processors are in **LTM** , none in **STM** , so when we say processor, we always mean **LTM** processor. 

Certain special ( **LTM** ) processors are particularly responsible for **CTM** ’s “feeling of consciousness”. These include especially a **Model-of-the-World processor** and other **Inner generalized Speech processors** for handling **inner speech, inner vision** , **inner tactile sensation** , and so on (see Chapter 2). 



##### **The Up-Tree & Down-Tree** 

The **Up-Tree** is an up-directed binary tree of height **h** having **N** leaves, one leaf per **LTM** processor, and a single root in **STM** . Every directed path from leaf up to the root is of length **h** . Information in the **Up-Tree** travels from the leaves below to the root above<sup>**19**</sup> . The **Down-Tree** is a simple down-directed tree of height **1** with a single root in **STM** and **N** edges directed from that root to the **N** leaves, one edge per processor, which carry information from the root to all **N** leaves. 

**LTM** processors, each with their own specialty, compete via the **Up-Tree competition** (section 1.3) to get their questions, answers, and information in the form of **chunks** (section 1.2) into **STM** . The competition takes **h** clock ticks. 

At each time **t** , all **LTM** processors submit information to the competition for **STM** . One of those processors wins access to **STM** at time **t+h** , and all processors receive the winning broadcast from **STM** at time **t+h+1** . 

> **18** Coincidently, the classical **Turing Machine** is also defined as a **7** -tuple, **< Q, Σ, Γ,** d **, q0, qaccept, qreject>** , where **Q** is a finite set of **States** , **Σ** is the **Input** alphabet, **Γ** is the **Tape** alphabet, d is the **Transition** function, **q0** is the **Start** state, **qaccept** is the **Accept** state, and **qreject** is the **Reject** state. 

> **19** In TCS jargon, “trees” are generally up-side down. They should perhaps have been called “roots”. 

8 

<mark>© 2022 Blum & Blum</mark> 



##### **Conscious Content, Conscious Awareness & Streams of Consciousness** 

The **chunk** that **wins** the **Up-Tree competition** (to get into **STM** ) that began at time **t-h** is called _the_ **_conscious content_** _of_ **_CTM_** _at time_ **_t_** .<sup>**20**</sup> We say that **CTM** becomes **_consciously aware_** of that conscious content, which appeared at time **t** in **STM** , when it is received at time **t+1** by all **LTM** processors.<sup>**21**</sup> 

We have defined conscious awareness as the _reception_ by all **LTM** processors of **STM’s** _broadcast_ , rather than as the appearance in **STM** of the winning chunk _, to emphasize_ that the _feeling_ of consciousness arises after all processors, including especially the **Model-of-the-World** and **Inner generalized Speech processors** (see Chapter 2) receive the broadcast and act on it. 

Our _definition_ of **conscious awareness** in the **CTM** (i.e., the _reception_ by all **LTM** processors of **STM’s** _broadcast_ ) aligns roughly with what cognitive neuroscientists call “attention”. See for example (Graziano, Guterstam, Bio, & Wilterson, 2020) and (Mashour, Roelfsema, Changeux, & Dehaene, 2020). Reverberation of chunks via processor links immediately following reception is related to what (Dehaene & Changeux, 2005) call “ignition”. What cognitive neuroscientists call “awareness”, or “subjective consciousness _”_ , align roughly with what we call “the _feeling_ of consciousness” in the **CTM** (see Chapter 2). 

One reason to keep the number of chunks in **STM** small (exactly one in our model) is to ensure that all processors focus on the same information in the broadcast from **STM** . Another reason is to keep the model as simple as is reasonably possible for an understanding of consciousness.<sup>**22**</sup> 

**CTM** is constantly bubbling with the activity of chunks competing for **STM** , its winners being (constantly) broadcast from **STM** to **LTM.**<sup>**23**</sup> The time-ordered chunks that are broadcast from **STM** to **LTM** form **a** **_stream of consciousness_** . This stream, as argued in Chapter 2, is part of the subjective _“_ feeling of consciousness _”_ . 



##### **Links, Unconscious Communication & Global Ignition** 

All communication between any two processors occurs _initially_ (at birth and until links are formed) via **STM** . For example, processor **A** can submit a query to the **Up-Tree competition** . If the query wins the competition, it is broadcast to all processors. Processor **B** may then submit an answer via the competition, which if it wins gets 

> **20** For simplicity, **STM** holds only one chunk at any moment in time. In humans, the storage capacity of short-term memory is roughly 7±2 chunks (Miller, 1956), where a chunk can be a word, a phrase, a digit, and so on. A few chunks cycling through **STM** can simulate some aspects of an **STM** that holds several chunks. Cycling can happen via the **Up-Tree competition** and the **Down-Tree broadcasts. I** n this way, **CTM** can keep thoughts alive in **STM** continuously through many cycles by sending the thought from **processor** to **STM** to **processors** to **STM** to …. 

> **21** For simplicity, we stipulate reception of the broadcast by _all_ **LTM** processors. This is a simplification of what goes on in humans, as the dorsal stream of vision is never conscious, only the ventral stream is conscious. 

> **22** Leslie Valiant (Valiant, 2013, pp. 127-128) does not assert that focus is primary. He asserts instead that limited computational resources and constraints imposed by the need to learn are the primary reasons for the small size of conscious information. While these are reasonable factors, the principle factor in our opinion is the required focus. 

> **23** This bottom-up/top-down cycle is analogous to the Global Neuronal Workspace ( **GNW** ) hypothesis (Dehaene, Changeux, & Naccache, 2011) that “conscious access proceeds in two successive phases … . In a first phase, lasting from **≈** 100 to **≈** 300 ms, the stimulus climbs up the cortical hierarchy of processors in a primarily bottom–up and non-conscious manner. In a second phase, if the stimulus is selected for its adequacy to current goals and attention state, it is amplified in a top–down manner and becomes maintained by sustained activity of a fraction of **GNW** neurons, the rest being inhibited. The entire workspace is globally interconnected in such a way that only one such conscious representation can be active at any given time … .” 

The d _ynamic_ of chunk submission to competition for **STM** (the stage) and subsequent broadcast of the winning chunk to the **LTM** processors (the audience) corresponds roughly to the **GNW** global _ignition_ property. However, **GNW** ignition is significantly more subtle and complicated, depending, e.g., on strength (or absence) of sensory inputs), and having variable duration. 

9 

<mark>© 2022 Blum & Blum</mark> 

broadcast, and so on. If **A** acknowledges that **B** ’s answer is useful, and this occurs sufficiently often, then a bidirectional **link** forms (or an existing one is strengthened) between **A** and **B** .<sup>**24**</sup> 

In addition to processors putting chunks into the **Up-Tree competition** , processors can send chunks through **links** . When chunks are sent through **links** that formerly went through **STM** , **_conscious communication_** (through **STM** ) between **A** and **B** turns into **_unconscious communication_** between **A** and **B** .<sup>**25**</sup> As additional links form between **A** and **B** we say the link between **A** and **B** is **_strengthened_** . 

**Links** are channels for transmitting information between processors. Those chunks sent between linked processors following the broadcast of **CTM** ’s **conscious content** , can re-enforce and sustain **conscious awareness** .<sup>**26**</sup> This re-enforcement is related to what (Dehaene & Changeux, 2005) call “global ignition” in their Global Neuronal Workspace Theory ( **GNWT** ). 



##### **Input & Output Maps, Sensors & Actuators** 

**CTM** ’s **environment (Env)** is a subset of **R**<sup>**m**</sup> **(t)** where **R** denotes the real numbers, **m** is a positive integer dimension, and **t** , a non-negative integer, is time. 

**Input** maps take (time-varying) environmental information acquired by **CTM** ’s **sensors** , and send it to designated processors to convert into chunks (section 1.2). 

**Output** maps take chunks from designated processors, convert them to command instructions, and send those instructions to **actuators** that act on the **environment** . 



##### **Summary of Connections** 

In summary, there are five kinds of connections in the **CTM** that provide paths and mechanisms for transmitting information. The five, shown in _Figure 1_ , are: 

1. **Env** à **LTM:** directed edges from the environment via **sensors** to processors of the sensory data. 

2. **LTM** à **STM:** via the **Up-Tree** edges. 

3. **STM** à **LTM:** via the **Down-Tree** edges. 

4. **LTM** à **LTM:** bi-directional edges ( **links** ) between processors. 

5. **LTM** à **Env:** directed edges from specific processors (like those that generate instructions for finger movement) to the environment via **actuators** (like the fingers that receive instructions from these processors) that act on the environment. 

> **24** Linking is reminiscent of the Hebbian principle (Hebb, 1949) “Neurons that fire together wire together”. 

> **25** If the **CTM** has 107 **LTM** processors, corresponding to **≈** 107 cortical columns in the brain, and if all pairs of processors are initially linked, there will be **≈** 10<sup>14</sup> links, which is a large possibly infeasible number of links: in the brain, a link is an axon, part of a neuron, at most one axon per neuron, and since the brain has less than 10<sup>11</sup> neurons, it has less than 10<sup>11</sup> links, so not all processors can be linked. 

Worse yet, a processor with 10<sup>7</sup> inputs might need to run its own personal competition to decide what to look at. 

Although one might want certain special processors linked initially, we choose for simplicity to have no processors linked at birth. 

> **25** The question arises: Why is a tree necessary? Why not just compute **f(chunkp,t,0) / ∑all N LTM processors p’ f(chunkp’,t,0)** in. 

> **26** “Global ignition occurs when a broadcast excitation exceeds a threshold and becomes self-reinforcing, with some neurons exciting others that, in turn, return the excitation. The connected burst into a self-sustained state of high level activity, a reverberating ‘cell assembly,’ as Hebb called it,” is what (Dehaene S. , Consciousness and the Brain: Deciphering How the Brain Codes Our Thoughts, 2014) calls global ignition. 

10 

<mark>© 2022 Blum & Blum</mark> 



_Figure 1  Edge connections in_ **_CTM_** _to and from an_ **_LTM processor_** _._ 

### **1.2 Brainish (the CTM’s Multi-Modal Inner Language), Chunks & Gists** 

**Brainish** is **CTM** ’s **inner language** used (by the gists in chunks) to communicate _between_ **processors** ,<sup>**27**</sup> whether via the competition and broadcasts or directly through **links** . Brainish is the language used to express **inner speech** , **inner vision** , **inner sensations** (Chapter 2), **imaginings** and **dreams** (section3.5 ). It includes coded representations of **inputs** and **outputs** all expressed with succinct **multi-modal** Brainish words and phrases called **gists** . A gist can hold the essence of a scene or the (high level expandable) idea of a proof. It can be an answer to a query, an insight of some sort, a dream image, a description of pain, and so on. Brainish is able to express and manipulate images, sounds, tactile sensations, and thoughts – including unsymbolized thoughts – _better_ than **spoken outer languages** such as English, Chinese or “doggish” (Slobodchikoff, 2012). We claim that having an expressive inner language is an important component of the _feeling_ of consciousness (Chapter 2).<sup>**28**</sup> Information is carried on all edges between **LTM** processors, between **STM** and **LTM** , from **input** to **LTM** , and from **LTM** to **output** , by **chunks** . 

A **chunk** is a **6** -tuple, **< address, t, gist, weight, intensity, mood >** , where 

- **<mark>address</mark>** <mark>is the address</mark><sup>**29**</sup> <mark>of the</mark> **<mark>LTM</mark>** <mark>processor that produced the chunk,</mark> 

- **<mark>t</mark>** <mark>is the time that the chunk got produced (put into the competition),</mark> 

- **<mark>gist</mark>** <mark>is the information, “concisely expressed” in</mark> **<mark>Brainish</mark>** <mark>, that the processor intends to communicate. A</mark> **<mark>gist</mark>** <mark>can hold the essence of a scene or the (high level expandable) idea of a proof. It can be an answer to a query, an insight of some sort, a dream image, a description of pain such as from a torn ligament, and so on.</mark> 

- **<mark>weight</mark>** <mark>is a valanced real number that the processor gives the gist,</mark> 

- **<mark>intensity</mark>** <mark>starts off as</mark> **<mark>|weight|</mark>** <mark>, and</mark> 

- **<mark>mood</mark>** <mark>starts off as</mark> **<mark>weight</mark>** <mark>.</mark> 

We note that the **size** of a chunk (and hence the size of its components, including its gist) will necessarily be bounded by computational complexity considerations to be described (see section 1.4 and (Blum & Blum, 2021) for more specifics). 

> **27** The language used internally by a processor, as opposed to between processors, varies in general from one processor to another; it includes but is not restricted to Brainish. 

> **28** Representing and learning multimodal inputs is an important aspect of machine learning **(ML** ). Paul Liang, PhD student in ML at Carnegie Mellon, is developing Brainish, **CTM** ’s multimodal language. 

> **29** If the **CTM** has 107 **LTM** processors, corresponding to **≈** 107 cortical columns in the brain, then the address is a 7 digit number. 

11 

<mark>© 2022 Blum & Blum</mark> 

### **1.3 (Probabilistic) Up-Tree Competition, Coin-Flip Neuron & Competition Functions** 

The **Up-Tree competition** is the mechanism that determines which **LTM** processor will get its **chunk** into **STM** . At each clock tick **t = 0, 1, …., T** , the **t**<sup>**th**</sup> competition starts with each processor **p** putting its chunk, with its time set to **t** , into its leaf of the **Up-Tree** . After a chunk is submitted to the **Up-Tree** competition and while it moves up the competition tree, its **address, t, gist,** and **weight** remain unchanged; but its **intensity** and **mood** get updated to incorporate ever more global information. 

Deciding whether or not a chunk (a variant of the original chunk) moves up one level in the **Up-Tree** or drops out is made by a fast tiny parallel circuit, one such circuit located in each of the non-leaf nodes of the **Up-Tree** , each making its decision in one clock tick (the time between two successive clock ticks). 

The **probabilistic Up-Tree** , rather than the **deterministic Up-Tree** , is the right one to consider<sup>**30**</sup> . In the **probabilistic Up-Tree** , each node has and uses a **coin-flip neuron** ( _Figure 2_ ) in its built-in circuit. A **coin-flip neuron** is a device that takes as input an (ordered) pair **(a, b)** of non-negative real numbers ( **a ≥ 0** and **b ≥ 0** ), and _in one step_ – a fraction of a clock tick – does the following: 

if **a+b > 0** , it outputs **a** with probability **a/(a+b)** , else **b** ; ; if **a = b = 0** , it outputs **a** with probability **½** , else **b** . 



_Figure 2  A coin-flip neuron on an input_ **_(a, b)_** _with_ **_a + b > 0._** 

At each clock tick, the circuit in a non-leaf node **v** runs a _local_ competition that probabilistically selects one of **v** ’s two (sibling) children based on a comparison of the chunks they contain, then moves (a variant of) that chunk into **v** . That chunk is said to be the **winner of the local competition** at/for **v** . 

The local competition employs the **Up-Tree’s** (i.e., **CTM** ’s) **competition function f** , a function that maps chunks to non-negative real numbers in a fraction of a clock tick, to choose the local winner. 

Specifically, suppose at level **s** , **0 < s ≤ h** , node **vs** at level **s** , **chunkp(L)** and **chunkp(R)** are the chunks in **vs** ‘s left and right children respectively. Then: 

1. <mark>with probability</mark> **<mark>{ f(chunk</mark> p(L)** **<mark>) / (f(chunk</mark> p(L)** **<mark>) + f(chunk</mark> p(R)** **<mark>))</mark>** <mark>if the denominator ≠</mark> **<mark>0</mark>** <mark>, or with probability</mark> **<mark>½</mark>** <mark>if the denominator =</mark> **<mark>0 }</mark>** <mark>,</mark> **<mark>chunk</mark> p(L)** <mark>is the</mark> **<mark>local winner</mark>** <mark>,</mark> 

2. <mark>else chunk</mark> p(R) <mark>is the local winner.</mark> 

We now specify the chunk that moves into **vs.** Suppose the local winner at **vs** is the variant of **chunkp,t,0** having **addressp** , **t** , **gistp,t,0** , and **weightp,t,0** . Then the chunk that moves into **vs** will be: 

**chunkp,t,s = < addressp, t, gistp,t,s, weightp,t,s, intensityp,t,s, moodp,t,s >** , where 

**gistp,t,s = gistp,t,0,  weightp,t,s = weightp,t,0, intensityp,t,s = (intensityp(L),t,s-1) + (intensityp(R),t,s-1)** , and **moodp,t,s** = **(moodp(L),t,s-1)** + **(moodp(R),t,s-1)** . 

Note that **intensityp,t,s = ∑ p’ (intensityp’,t,0)** and **moodp,t,s** = **∑ p’ (moodp’,t,0)** , where the two sums **∑p’** are over all **LTM** processors **p’** in the subtree rooted at **vs** . 

> **30** For a partial explanation, see **Q7** of the **FAQ** . 

12 

<mark>© 2022 Blum & Blum</mark> 

We call a **CTM** with a probabilistic **Up-Tree** competition a **_probabilistic CTM_** .  In this paper, except where otherwise stated, all **CTM** s will from now on be probabilistic. 

**REMARK.** Updating the chunk at node **vs** consists in computing the **f** -values of the two sibling children of **vs** , using that as input to a **coin-flip neuron** to choose the local winner, and then making the needed additions to get **intensity** and **mood** . This must all be done in **1 clock tick** , which puts bounds on both the _amount of computation_ that can be performed in a node and _the size_ of the **chunk** in that node. (See section 1.4 and (Blum & Blum, 2021) for more specifics.) 

By a simple induction, the **winner of the Up-Tree competition** (the _conscious content_ of **CTM** at time **t+h** ) will be: 

**chunkp,t,h = < addressp, t, gistp,t,0, weightp,t,0, intensityp,t,h, moodp,t,h >** 

where **intensityp,t,h = ∑** all **N** processors **p’** in **LTM (intensityp’,t,0)** and **moodp,t,s** = **∑** all **N** processors **p’** in **LTM (moodp’,t,0)** .<sup>**31**</sup> 

Let **t ≥ h** . The **_current mood_** of **CTM** at time **t** , **_moodt_** , is defined to be the **mood** of the **chunk** that is broadcast from **STM** at time **t** . Thus **CTM** becomes _consciously aware_ of **moodt** at time **t + 1** . 

**REMARK. moodt** = **∑** all **N LTM** processors **p moodp,t-h,0** , so **moodt** / **N** is the average mood of the chunks submitted to the competition at time **t - h** . 

**_Moodt_** is defined to be **CTM** ’s mood, **“** optimistic/happy” if positive, “pessimistic/sad” if negative, at time **t** when the winning chunk is in **STM.**<sup>**32**</sup> (Alternatively, **Moodt** could have been defined to be the mood at time **t-h** when the winning chunk was put into the competition, or the mood at time **t+1** when the chunk was received by all processors by broadcast). **_Intensityt_** is defined similarly to be **CTM** ’s level of **“** energy/enthusiasm/confidence” at time **t** . 

We say that a competition function **f** is **_additive_** if **f(chunkp,t,s (vs)) = f(chunkL(vs)) + f(chunkR(vs))** . Examples of additive competition functions include **f(chunkp,t,s )** = **intensityp,t,s** , or more generally, 

**f(chunkp,t,s )** = **intensityp,t,s + c** · **moodp,t,s** for any real **c** , **-1 ≤ c ≤ +1** , but not **f(chunkp,t,s )** = **|moodp,t,s|** . 

**f(chunkp,t,s )** = **|moodp,t,s|** is **_not_** additive, because **|a + -a| ≠ |a| + |-a|** . 

**THEOREM.** If the **competition function f** of a **probabilistic CTM** is **additive** , then every chunk submitted to the **Up-Tree competition** gets a fraction of time in **STM** proportional to its **f-value** , its importance as determined by **f** . Specifically, the probability that a submitted **chunkp,t,0** gets into **STM** is 

**f(chunkp,t,0)/∑** all **N LTM** processors **p’ f(chunkp’,t,0)** .<sup>**33**</sup> 

As a consequence, for additive **f** , the permutation chosen to assign processors to leaves of the **Up-Tree** has no effect on the sequence of broadcasts from **STM** (see (Blum & Blum, 2021) for more specifics including the statements of these theorems and their proofs). 

> **31** The question arises: Why not just compute **intensityp,t,h = ∑all LTM processors p’ (intensityp’,t,0)** in one step to get the intensity of the chunk winning the competition? (Similar question for **moodp,t,s** = **∑all LTM processors p’ (moodp’,t,0 )** .) Answer: however you do it, you need log **N** steps to compute the **∑** . Note that processors in general do not know what chunks other processors have entered into the competition. Global information is accumulated locally at each step of the **Up-Tree competition** . 

> **32** (Kringelbach & Berridge, 2017) argue that in humans “emotion is always valenced—either pleasant or unpleasant—and dependent on the pleasure system”. 

> **33** The question again arises: Why not just compute **f(chunkp,t,0) / ∑all N LTM processors p’ f(chunkp’,t,0)** in one step to get the probability of a chunk winning the competition? One of many answers: however you do it, you need **log2N** steps to compute the **∑** . 

13 

<mark>© 2022 Blum & Blum</mark> 

We note that **f(chunkp,t,s )** = **|moodp,t,s|** is a bad choice for more reasons than that it is not additive: If at level **0,** two sibling chunks have **weight** s **+100** and **-100** and all other chunks have **weight** = +1, then neither of the two high **intensity** siblings will reach **STM** . This might occur if you spy a $10 bill on the ground, but someone else picks it up. In that case, the pleasure of finding the $10 bill and the pain of losing it will never reach consciousness. You would be unconscious of both. This seems unlikely to us. 

**EXAMPLE.** let **f = |mood|** . Set **w1 = 100, w2 = -100, w3 = 1, w4 = 2** . Then the **competition Up-Tree** looks like this: 

Mood =                         6   <— **Pr (A) = pr(B) = 0 Pr(C) = 1/3    Pr(D) = 2/3** ／ ＼ Mood =               0                 6   <— **Pr(C) = 1/3     Pr(D) = 2/3** /    \             /   \ Weight = Mood =      100   -100       2     4 **A         B        C     D** 

_Figure 3  Up-Tree competition for f(chunk) = |mood|_ . 

### **1.4 Complexity of Computation & Time Delay for Conscious Awareness** 

For **t ≥ 0** and **s > 0** , the _computation_ to update the chunk at node **vs** in the **Up-Tree competition** consists of: 

1. <mark>two</mark> **<mark>fast</mark>** <mark>computations off</mark> **<mark>f</mark>** <mark>, a sum and division of their values, and a fast probabilistic selection,</mark><sup>**34**</sup> 

2. <mark>putting the</mark> **<mark>address, gist</mark>** <mark>and</mark> **<mark>weight</mark>** <mark>of the selected chunk into</mark> **<mark>v</mark> s** <mark>, and</mark> 

3. <mark>summing the</mark> **<mark>intensities</mark>** <mark>and</mark> **<mark>moods</mark>** <mark>of the chunks associated with</mark> **<mark>v</mark> s** <mark>’s children, and setting those sums to be the</mark> **<mark>intensity</mark>** <mark>and</mark> **<mark>mood</mark>** <mark>respectively of the chunk at</mark> **<mark>v</mark> s** 

These computations, all three of which must be completed in **1 clock tick** put a bound on both _the size_ of the **chunk** in a node and the _amount of computation_ that can be performed in that node.<sup>**35**</sup> 

If **1 clock tick** is **100ms** long and there are **10**<sup>**7**</sup> **LTM** processors, then the time from a chunk being placed into competition by an (unconscious) **LTM** processor to becoming **CTM’** s _conscious content_ will be about 2.3 seconds. If the broadcast takes another 100ms, the total time to _conscious awareness_ will be about 2.4 second. Curiously, this seems to be about how much time it takes for humans to become consciously aware of decisions made unconsciously (Smith, 2008). This time can be reduced from 2.4 seconds to .7 sec if the interior nodes of the uptree each have 10 children instead of 2. (See section 3.7 for implications of an **Up-Tree** delay on free will in the **CTM** and/or humans.) 

### **1.5 Memories & The High Level Story** 

We assume that each processor **p** stores in its internal memory at time **t** , the **chunkp,t,0** that it submitted to the competition, the chunk it received by broadcast from **STM** , and a select subset<sup>**36**</sup> of chunks it received from **links** or from **Input maps** . These stores are a substantial part of **CTM** ’s **_memories_** . 

> **34** Alternatively, if **f** is included with the chunk in the node, then a sum and a fast probabilistic selection will do it faster. 

> **35** The space required to store a chunk must be large enough to store a **log2N** bit address, and to store a **gist** whose length is no greater than what is required to store approximately one line of English or its equivalent in Brainish, very roughly 2<sup>10</sup> bits. 

> **36** Assuming **CTM** is a good model for the brain, it is not possible for each of its **N ≈ 107** processors to record from all other  N **-1** processors, as that would require **CTM** to have more links than there are neurons in the brain. 

14 

<mark>© 2022 Blum & Blum</mark> 

This “history” provides a **high level story** of what **p** saw and did. High level stories account in large part for **CTM** ’s sense of self in its “feeling of consciousness” (Chapter 2). They are called upon when **CTM** creates dreams (section 3.5). 

Periodically, this stored information may be pruned so only “salient” chunks remain, the most “salient” being those that represent terrible, wonderful, or unexpected events.<sup>**37**</sup> In general (see section 0), every processor makes predictions regarding the chunks it generates, modifies, reconstructs, reconsolidates, and stores. 

### **1.6 Predictive Dynamics = Prediction + Feedback + Learning (Sleeping Experts Algorithm)** 

Processors require **feedback** to _assess correctness, detect errors_ , and **learn** how to boost correctness (diminish and _correct_ errors). 

- **<mark>Predictions</mark>** <mark>in</mark> **<mark>CTM</mark>** <mark>are made by</mark> **<mark>LTM</mark>** <mark>processors both within their internal algorithms and implicitly when they submit chunks elsewhere, whether to the competition for</mark> **<mark>STM</mark>** <mark>, to other processors through</mark> **<mark>links</mark>** <mark>, or to</mark> **<mark>actuators</mark>** <mark>that effect the</mark> **<mark>environment</mark>** <mark>.</mark> 

- **<mark>Feedback</mark>** <mark>comes from chunks that are received in broadcasts from</mark> **<mark>STM</mark>** <mark>, through</mark> **<mark>links</mark>** <mark>, and from sensors of the</mark> **<mark>environment</mark>** <mark>via</mark> **<mark>Input maps</mark>** <mark>, indicating correctness or detecting errors in predictions.</mark> 

- **<mark>All learning</mark>** <mark>and</mark> **<mark>error correcting</mark>** <mark>take place within processors.</mark> 

<mark>There is a continuous cycling of prediction, feedback and learning within</mark> **<mark>CTM</mark>** <mark>. T</mark> he **CTM** needs to be alert to anything unusual, surprises of any kind, in order to deal with such things if necessary and to improve its understanding of the world in any case. Prediction errors (e.g., “surprises”) are minimized by this cycling. 

Processors especially need to know if they were too timid or too bold in setting their **|weights|** so they can correct their weight-assigning algorithms. **Sleeping Experts Algorithms** are a class of **learning algorithms** employed by **LTM** processors to do just that. See (Blum A. , 1995) and (Blum, Hopcroft, & Kannan, 2015) for one of the simplest versions of the **Sleeping Experts Algorithms (SEA)** .<sup>**38**</sup> Here is the idea: 

In general, **SEA** will _embolden_ its processor – pushing it to raise the _intensity_ it gives its chunks – if 

1. <mark>its chunk did not get into</mark> **<mark>STM</mark>** <mark>,</mark> _<mark>and</mark>_ 

2. <mark>its information is more valuable (in the</mark> **<mark>SEA</mark>** <mark>’s opinion) than what got into</mark> **<mark>STM</mark>** <mark>.</mark> 

The **SEA** will _hush_ its processor – pushing it to lower the _intensity_ it gives its chunks – if 

1. <mark>its chunk got into</mark> **<mark>STM</mark>** <mark>, and</mark> 

2. <mark>the information in that chunk is found to be less valuable than that of another chunk that failed to get into</mark> **<mark>STM</mark>** <mark>. (This hushing will typically occur sometime later when the</mark> **<mark>SEA</mark>** <mark>becomes aware of the more highly valued information.)</mark> 

**Sleeping Experts Algorithms** play a role in whether or not processors get their chunks into **STM** . They also play a role in whether or not processors “pay attention” to gists in chunks that are sent to them via **links** . The **|weight|** of a chunk is an indication of how important the processor that created the chunk believes its gist to be, and this will influence whether or not a processor that receives the chunk will pay attention to it. 

> **37** Might the **CTM** also use compression for this storage? (Al Roumi, Marti, Wang, Amalric, & Dehaene, 2020) discuss mental compression of spatial sequences in human memory. 

> **38** More sophisticated **Sleeping Experts Algorithms** will be presented in an expanded monograph (Blum, Blum, & Blum, monograph in preparation). See also, (Blum A. , 1995), (Blum A. , 1997), (Freund, Schapire, Singer, & Warmuth, 1999), (Blum & Mansour, 2007), (Luo & Schapire, 2015) and (Blum, Hopcroft, & Kannan, 2015). 

15 

<mark>© 2022 Blum & Blum</mark> 

### **1.7 Comparison of CTM with the Global Workspace Theory Model** 

We conclude this chapter with a comparison between the **CTM** and Baars’ **GWT** model ( _Figure 4_ ). 

Aiming for simplicity, we have eliminated or simplified many features in **GWT.** For example, the **CTM** has just one “actor” on stage holding just one chunk at a time. Additionally, in the **CTM** , all processors are in **LTM** . We have eliminated the Central Executive since its sequence of directions, opinions, questions, answers and so on, as all this can come from processors. In the **CTM, inputs** and **outputs** go directly to and from **LTM** processors, not directly through **STM** . This modification is consistent with the neuroscience literature (Liljenström, 2021). 

In the **CTM, chunks** compete in a _well-defined_ **competition** to get onto the stage ( **STM** ). _Conscious awareness (attention)_ is the reception by all **LTM** processors of the broadcasted **winning chunk** (i.e., **CTM** ’s _conscious content_ ), not an event that occurs between **Input** and **STM** . The roles of Baddeley and Hitch’s Verbal Rehearsal and Visuospatial Sketchpads (Baddeley & Hitch, 1974) are assumed by **LTM** processors. 

_Predictive dynamics_ (cycles of prediction, feedback and learning), a multi-modal inner language ( _Brainish_ ) as well as computational and complexity considerations, are explicit key **CTM** features. 

Finally, as in the “Extended Mind Theory" of (Clark & Chalmers, 1998), **CTM** can have access to existing technology such as Google, Wikipedia, WolframAlpha, AlphaGo, and so on, in the form of **LTM** processors tasked to use these apps. This is one way to ensure that **CTM** has a huge collection of powerful processors at the start of its life ( **t = 0** ), a collection that is augmentable throughout its life. 



_Figure 4  Baars’_ **_GWT_** _model (l);_ **_CTM_** _(r)._ 

Key features of the **CTM** model and its dynamics resonate with properties of consciousness that <mark>(Dennett D. C., 2018)</mark> outlines **:** 

[Neither] a Master Scheduler, nor a Boss Neuron, nor a Homunculus or Res Cogitans [govern the transitions of our conscious minds]. [What governs] must be a dynamical, somewhat competitive process of contents vying for fame, for cerebral celebrity ... or relative clout against the competition. What determines the winners? Something like micro-emotions, the strength of positive and negative valences that accompany and control the destiny of all contents, not just obviously emotionally salient events such as obsessive memories of suffering or embarrassment or lust, but the most esoteric and abstract theoretical reflections. 

<mark>Although inspired by Baars’</mark> **<mark>GWT</mark>** <mark>architecture, the</mark> **<mark>CTM</mark>** <mark>integrates features essential for its</mark> _<mark>feeling of consciousness</mark>_ <mark>. This is the focus of the next chapter.</mark> 

16 

<mark>© 2022 Blum & Blum</mark> 

## **2 The Feeling of Consciousness** 

While **CTM** is **consciously aware** _by definition_ of the **conscious content** broadcast from **STM** (section 1.1.3), this and related notions formalized in the **CTM** are just definitions. Their reasonableness lies in explanations derived from the model that draw confirmation at a high level with the psychology and neuroscience literature. 

Here we consider the _feeling_ of consciousness in the **CTM** and summarize arguments given in (Blum & Blum, 2021) about how this feeling is generated in the **CTM** .<sup>**39**</sup> In Chapter 3 we will discuss how the **CTM** provides high level explanations for a range of phenomena generally associated with consciousness. Section 3.5 on **Dream Creation** is particularly relevant to the discussion on the feeling of consciousness. 

We argue that the _feeling_ of consciousness in **CTM** is a consequence principally of its extraordinarily expressive multi-modal inner language, **Brainish** ,<sup>**40**</sup> coupled with **CTM** ’s architecture, certain special processors, and **CTM** ’s **predictive dynamics** (cycles of prediction, feedback and learning): 

**1.** **<mark>Brainish.</mark>** <mark>The multimodal Brainish language describes the sensory world as it is perceived. This perception consists of</mark> **<mark>gists</mark>** <mark>in the multimodal language of sensations. Its words include gists for odors (the odors as they are perceived by the nostrils), pains (the terribly unpleasant sensations of pains), faces (what one sees when looking at someone’s face), and so on. Dreams are important because they show that gists can perfectly express the world when the</mark> **<mark>CTM</mark>** <mark>has neither</mark> **<mark>input</mark>** <mark>nor</mark> **<mark>output</mark>** <mark>.</mark> 

To the extent that the **CTM** is successful in the world, that success owes much to the fact that **Brainish gists** give **CTM** its knowledge of the world. Gists are short multi-modal encodings that encapsulate important features of **CTM** ’s **inner** and **outer worlds** (definitions in 33 below). A sequence of gists can be a kind of multisensory movie (see **the high level story** in section 1.3). As we shall see, gists are crucial for giving the **CTM** its sense of being alive in the world. 

**2.** **<mark>Architecture.</mark>** <mark>This includes the</mark> **<mark>Up-Tree</mark>** _<mark>competition</mark>_ <mark>to gain access to</mark> **<mark>STM</mark>** <mark>(section 1.3) and subsequent</mark> **<mark>Down-Tree</mark>** _<mark>broadcast of the winner</mark>_ <mark>to all</mark> **<mark>LTM</mark>** <mark>processors, particularly all processors that play a special role in generating the</mark> _<mark>feeling</mark>_ <mark>of consciousness.</mark> 

**3.** **<mark>Special Processors.</mark>** <mark>We single out a few (such) processors that have specialized algorithms built into them at birth:</mark> 

   - a. <mark>The</mark> **<mark>Model-of-the-World processor</mark>** <mark>constructs</mark> **<mark>models</mark>** <mark>of</mark> **<mark>CTM</mark>** <mark>’s worlds based on information it gets either directly from the environment or from stored possibly modified inner memories.</mark><sup>**41**</sup> <mark>The</mark> **<mark>Model-of-the-World processor</mark>** <mark>also has direct output maps to</mark> **<mark>CTM</mark>** <mark>actuators, and that some are labeled by past experience, others not.</mark><sup>**42**</sup> <mark>We define</mark> **<mark>CTM’s</mark>** **_<mark>inner world</mark>_** <mark>to be the rough approximate simplified model</mark> **<mark>“CTM”</mark>** <mark>that the</mark> **<mark>Model-of-the-World</mark>** 

> **39** Integrated Information Theory ( **IIT** ) defines a measure of consciousness **PHI** (Tononi, 2004) which roughly speaking measures the amount of feedback in a system. The **CTM** has positive **PHI** , but we wonder if having consciousness according to this measure implies that the entity has the “feeling of consciousness”. 

> **40** As will be discussed in section 3.5, <mark>dreams help demonstrate the enormous power of Brainish to generate</mark> _<mark>feelings</mark>_ <mark>such as the</mark> _<mark>f</mark> eeling of consciousness_ . 

> **41** The **Model-of-the-World** processor’s **inner memories** are memories stored in the  processor itself or memories gotten from other processors via links. 

> **42** Can you wiggle your ears?  What are you doing in your head when you try to do it?  To the extent that the human brain is a **CTM** , the human typically decides this by wiggling her ears in her **Model-of-the-World** and looking in a mirror to see (or feeling her ears with her hands to tell) if her ears wiggle.   This assumes that the ears in the **Model-of-the-World** , having already been linked to the ears by their sense of touch and hearing, are linked to the actuators of the ear muscles, if any. 

17 

<mark>© 2022 Blum & Blum</mark> 

**<mark>processor</mark>** <mark>creates of the</mark> **<mark>CTM</mark>** <mark>. We define</mark> **<mark>CTM</mark>** <mark>’s</mark> **_<mark>outer world</mark>_** <mark>to be the model it creates of the</mark> **<mark>environment</mark>** <mark>. Importantly the</mark> **<mark>Model-of-the-World processor</mark>** <mark>tags parts of its</mark> **<mark>models of the world</mark>** <mark>(</mark> **<mark>inner</mark>** <mark>and</mark> **<mark>outer</mark>** <mark>) with</mark> _<mark>labels and descriptions</mark>_ <mark>annotated in</mark> **<mark>Brainish</mark>** <mark>gists with sensations they can have and actions they can perform.</mark> 

- b. <mark>The</mark> **<mark>Inner Speech processor</mark>** <mark>extracts whatever speech is encoded in the gist broadcast by</mark> **<mark>STM</mark>** <mark>and sends it to the</mark> _<mark>same location</mark>_ <mark>s that the</mark> **<mark>Input map</mark>** <mark>sends gists of</mark> **<mark>outer speech</mark>** <mark>, the latter being the speech gists created by the</mark> **<mark>Input maps</mark>** <mark>. The</mark> **<mark>CTM</mark>** <mark>uses</mark> **<mark>inner speech</mark>** <mark>to recollect its past, predict its future, and make plans. The gists of</mark> **<mark>inner speech</mark>** <mark>(such as occur in talking to oneself or the talking and hearing in a dream) are nearly indistinguishable from the gists of</mark> **<mark>outer speech</mark>** <mark>. In humans, inner speech sounds so much like outer speech that it can be difficult, as in disorders like schizophrenia, to distinguish between Inner and outer speech (Rosen, et al., 2018).</mark> 

- c. **<mark>Inner Vision</mark>** <mark>,</mark> **<mark>Inner Hearing</mark>** <mark>and</mark> **<mark>Inner</mark>** <mark>(tactile)</mark> **<mark>Sensation</mark>** <mark>processors map whatever images, sounds and sensations are broadcast from</mark> **<mark>STM</mark>** <mark>to whatever locations the Input maps send outer scenes and outer sensations. The gists of inner vision can be barely distinguishable from the gists of outer vision, the visual gists created by the Input maps.</mark> **<mark>CTM’s</mark>** <mark>memories and predictive abilities enable</mark> **<mark>CTM</mark>** <mark>to create the inner images, sounds and sensations that</mark> **<mark>CTM</mark>** <mark>uses to generate imaginings and dreams (section 3.5). To thwart schizophrenic hallucinations, the human brain distinguishes inner images from outer images. The brain has various tricks for doing this, one being to make dreams hard to remember.</mark> 

These processors inform the “eyes” and “skin” in the **Model-of-the-World** to “see” whatever the **CTM** recalls from visual memory and to “tactilely sense” whatever **CTM** recalls from sensory memory - or creates with its prediction algorithms. These “eyes” and “skin” are **CTM** ’s **_mind’s eye_** and **_mind’s skin_** . 

We consider these processors, together with the **Inner Speech processor** , as constituting an **_Inner generalized Speech_ processor** . 

Together with the **Model-of-the-World processor** , the **Inner generalized Speech processor** enables **CTM** to recollect its past, predict its future, and make plans. 

We emphasize that the **CTM** does not consciously experience the environment directly. The **CTM** sees, hears and senses tactilely what is in its **models of the world** , since inputs go directly to **LTM** processors not (directly) to **STM** . 

**4.** **<mark>Predictive Dynamics</mark>** <mark>. Additionally, we argue that</mark> **<mark>CTM’s</mark>** <mark>continuous cycling through prediction, feedback and learning (section 0) together with the</mark> **<mark>stream of consciousness</mark>** <mark>(section 1.1.3), play a role in</mark> **<mark>CTM’</mark>** <mark>s feelings of consciousness (see (James, 1890)). The feelings are enhanced by (parallel) predictive dynamics in</mark> **<mark>CTM</mark>** <mark>’s</mark> **<mark>Model-of-the-World</mark>** <mark>where planning and testing is constantly carried out, often before action is taken by the</mark> **<mark>CTM</mark>** <mark>. Positive feedback gives</mark> **<mark>CTM</mark>** <mark>an indication that it understands what is going on; negative feedback – unless it is about something that could not have been predicted such as an unexpectedly loud noise – gives</mark> **<mark>CTM</mark>** <mark>evidence of something that it did not know or understand.</mark> 

We also add, but do not develop here: 

**5.** <mark>A minimal (general) ability to think and make plans, and</mark> 

**6.** **<mark>Motivation</mark>** <mark>(</mark> **<mark>= energy + drive</mark>** <mark>) to make a plan and then pursue it.</mark> 

We now return to the **Model-of-the-World processor** to describe one of its central tasks, that of tagging various constituent parts of its models as either **self** or **not-self** (else unknown). 

18 

<mark>© 2022 Blum & Blum</mark> 

How does the **Model-of-the-World processor** determine what is or is not **self** ? If the broadcast of a chunk (a **CTM** thought) is immediately followed by an actuator carrying out an action in the environment– and that same thought leads to the same action consistently and repeatedly – then that indicates the actuator is part of self. 

For example, suppose the **CTM** wishes to lift a rock in the environment “with the power of thought”. This means that a processor attempts to lift the rock in the **real world** (i.e., environment) - without using any of its known actuators – merely by lifting the rock in the **Model-of-the-World** directly. If that request succeeds in the real world, meaning the **CTM** detects that the real world rock got lifted this way, then the **Model-of-the-World processor** labels the rock and the thought (gist) that lifts it as **self** . 

The **Model-of-the-World processor** has additional important jobs that give the **CTM** its **_sense of self_** , including creating imaginings; creating maps of its environment; registering movements in its environment; helping to plan actions in the environment; helping to predict the actions of **self** and **not-self** in the environment; and correcting predicted actions of **self** . 

We emphasize that the **“self”** in the **models of the world** is (appears to be) the **self** in the real world as far as the **CTM** is concerned. Brainish gists are much more than English labels: they are descriptions of conscious thoughts every bit as convincing as the descriptions that appear in dreams (see section 3.5). 

When (through broadcasts) the **CTM** detects itself thinking about its own consciousness, the **Model-of-theWorld** processor tags the “ **CTM”** in its models as “ **conscious”** . 

We now look at why the **CTM** considers itself conscious. It cannot be because the **Model-of-the-World processor** or any other processor feels it is conscious, as processors are just machines running algorithms – and (such) machines have no feelings. We propose that **CTM** as a whole **_feels_ conscious** , as the term is normally understood, as a consequence in part of the fact that the **Model-of-the-World processor** views the “ **CTM** ” in its model of the world, as “conscious”, and that this view is broadcast to all processors.<sup>**43**</sup> Here, **“CTM”** is a simple learned representation of the much more complex **CTM** . 

Our argument for the feeling of consciousness aligns with Michael Graziano’s argument for m-consciousness in the **<mark>Attention Schema Theory</mark>** <mark>(</mark> **<mark>AST</mark>** <mark>). See</mark> (Graziano, Guterstam, Bio, & Wilterson, 2020). 



> **43** Shimon Edelman says (personal communication) “This [explanation for the feeling of consciousness in the **CTM** ] reminds me strongly of the explanation offered by (Metzinger, 2004)”. 

19 

<mark>© 2022 Blum & Blum</mark> 

## **3 High Level Explanations** 

We now explore how **CTM** might experience a variety of phenomena generally associated with consciousness. We believe that our explanations, _derived from the model,_ provide a _high level_ understanding of how conscious experiences might be generated. These draw confirmation from consistencies with the psychology and neuroscience literature, again at a _high level_ . Indeed, we argue that a very simple well-defined device, the **CTM** , supports _high level_ explanations for a great many phenomena whose explanations are otherwise extremely complex. 

Previously (Blum & Blum, 2021) we explored explanations for the feelings of pain and pleasure in the **CTM** . Here we consider additional phenomena, again from the perspective of the **CTM** . We start with three examples related to vision (blindsight, inattentional blindness, and change blindness), then follow with a discussion of dreams, free will and altered states. 

### **3.1 Blindsight** 

_Blindsight_ provides a striking example of the difference between conscious and unconscious awareness (Striemer, Chapman, & Goodale, 2009). In blindsight, the person does not _consciously_ see the outer world. When asked to fetch something across a cluttered room, a typical response is “But I cannot see.” Nevertheless, the person responds adeptly if cautiously to the request. What is going on? 

In the **CTM,** visual **Inpu** t goes directly from the **vision sensors** to a subset of **LTM** processors that process visual input. But in the blindsighted **CTM** , due to some malfunction, perhaps a break in the **Up-Tree** or some other inability for the **Vision processors** to enter chunks competitively into the competition, this information does not get up to **STM** and hence does not get globall _y_ **broadcast** . For this reason, **CTM** is _not_ **consciously aware** that it can see. However, information can still be communicated between (unconscious) processors via **links** . So visual information received by the **Vision processors** can be sent through links to the **Walk Processor** that controls the leg actuators. 

At a high level, this explanation is consistent with explanations of blindsight in humans given by (Ajina & Bridge, 2018).<sup>**44**</sup> 

### **3.2 Inattentional Blindness** 

_Inattentional blindness_ occurs when an individual fails to perceive a visual stimulus that is in plain sight. It is “the failure to notice the existence of something unexpected when attention is focused on some other task” (Jensen, Yao, Street, & Simons, 2011). 

For example, in the famous _selective attention test_ of (Chabris & Simons, 1999), viewers of the “invisible gorilla” film were asked to “count how many times the players wearing white shirts pass the basketball” ( _Figure 5_ ). Nearly all viewers gave close to the correct number (15), but were stunned when asked, “Did you see the gorilla?” 

> **44** (Ajina & Bridge, 2018) assert that when the primary visual cortex (V1) is damaged impairing conscious vision, blindsighted individuals still have functional connections between the lateral geniculate nucleus (which receives input from the retina and projects this information to V1) and hMT+ (the cortical area that detects motion). This functional connection was absent in V1 impaired patients without blindsight. 

In blindsighted individuals, some retinal input travels (unconsciously) directly to hMT+ bypassing V1. We view it likely that this information is transferred (unconsciously) to, and acted on, by the motor cortex. 

20 

<mark>© 2022 Blum & Blum</mark> 

##### **Selective attention test:** 







_Figure 5 Screen shots from video, “The original selective attention task” (Chabris & Simons, 1999)._ 

What is going on? 

Let’s suppose the **CTM** is viewing the film. The **Input** query about the white shirted players gains access to **STM** and is then immediately broadcast to all **LTM** processors. To carry out the task, **CTM** ’s **Vision processors** assign high intensities to white shirted gists and very low (possibly zero) intensities to anything black. The chunk with the “gorilla” gist has little chance to enter **STM** . The **CTM** does not consciously see the gorilla. 

The **CTM** explanation of inattentional blindness reduces to the differential intensities given to gists, lower intensities given to irrelevant ones, and the competing advantages of chunks with higher intensities. 

According to simulations performed by (Dehaene & Changeux, 2005), during certain “ignited” states, “spontaneous activity can block external sensory processing.” They relate this blocking to the cause of inattentional blindness. In our view, blocking the “sensory processing” in human brains of black objects is roughly equivalent to the **CTM** dramatically lowering the intensity of black gists in chunks, thus lowering the chances of those chunks to enter **STM** . The effect of differential intensities in the **CTM** is also consistent with theoretical implications that inattentional blindness in humans “can serve as a filter for irrelevant information.” It may also filter out unexpected events (Jensen, Yao, Street, & Simons, 2011). 

### **3.3 Change Blindness** 

_Change blindness_ occurs when individuals fail to notice large changes in pictures or scenes (Rensink, O’Regan, & Clark, 1997). It is “the failure to notice when something has changed from one moment to another” (Jensen, Yao, Street, & Simons, 2011). 

An instructive example is the (Test Your Awareness : Whodunnit?) video. A detective enters a murder scene proclaiming, “Clearly somebody in this room murdered Lord Smythe” and immediately interrogates each suspect in turn. The maid proclaims, “I was polishing the brass in the master bedroom,” the butler “I was buttering his Lordship’s scones,” and Lady Smythe “I was planting my petunias in the potting shed.” Enough information for the clever detective to solve the murder on the spot.<sup>**45**</sup> 

But why didn’t we notice the many incongruous scene morphs between the beginning screen shot and the end? (See _Figure 6_ .) 

> **45** Detective: “Constable, arrest Lady Smythe.” Lady Smythe: But, but, how did you know?” Detective: “Madam as any horticulturist will tell you, one does not plant petunias until May.” 

21 

<mark>© 2022 Blum & Blum</mark> 



<!-- Start of picture text -->
The  Whodunnit  video:<br><!-- End of picture text -->



_Figure 6 Beginning and ending screen shots from video (Test Your Awareness : Whodunnit?, 2008)._ 

From the perspective of the **CTM** : 

In viewing the _Whodunnit_ video ( _Figure_ 6), **CTM** has the impression of seeing the whole but doesn’t notice the changes that take place as trench coat, flowers, painting, and so on are replaced by variants. That is because: 

1. The filming is cleverly staged so that there are cuts from the whole scene to the suspects (e.g., the maid alone), eliminating transitions that show the dark trench coat replaced by the white one, the bear replaced by the suit of armor, the rolling pin by the candelabra, the dead man now with a change of clothes and raised leg, and so on. The video **Input** never signals **CTM** ’s **Vision processor** that the “scene” has been modified. 

2. And more importantly, the same gist describes both the beginning and ending scenes equally well: “The living room of a mansion with detective, butler, maid, others, and a man apparently dead on the floor.” 

Under these conditions, the **CTM** experiences _change blindness_ . 

Again, the **CTM** explanation is consistent with literature on change blindness in humans. For example, according to (Jensen, Yao, Street, & Simons, 2011) confirming earlier work of (Rensink, O’Regan, & Clark, 1997): 

“Given that change detection requires adequate representation of the pre- and post-change scenes as well as a comparison, any task characteristics that influence the richness of the representation or the tendency to compare representations should affect detection. The semantic importance of the changing object appears to have the biggest influence on the likelihood the subject will attend, and therefore notice, the change.” 

In other words, detecting change in the _Whodunnit?_ video would have required significant changes in the gists describing the beginning and ending scenes. But size limitations on conscious content (and the clever scene transitions) caused the high level descriptions to be essentially the same. 

### **3.4 Illusions** 

Inattentional Blindness and Change Blindness might be considered examples of illusions. 

The **CTM** is consciously aware (by definition) of the gists (in chunks) that are broadcast from **STM** . (Those gists reached **STM** from **LTM** . **LTM** got them directly from **sensors** via **Input maps** , from other **LTM** processors through **links** , and from **STM** by **broadcasts** .). The gists are stored in **LTM** memories for many reasons, one being for use by **SEAs** , another to supply the processors’ high level stories (section 1.3) such as those that occur in dreams. 

In **CTM** , the **stream of consciousness** is the sequence of gists broadcast from **STM** (section 1.1.3). Each visual gist at each moment gives the **CTM** the sense that it sees the entire scene before its eyes, though in truth it sees at 

22 

<mark>© 2022 Blum & Blum</mark> 

most a tiny fraction of the scene. The illusion of the whole has several explanations, the main one being that a multi-modal Brainish gist can describe a hugely complex scene like “I’m standing before a Japanese style garden containing a brook, path, bridge and trees.” Could that gist contain the details of a 12 million pixel photograph from an iphone camera, which is what it _feels_ like we are seeing? The illusion of the whole is a consequence of the highly suggestive information in a gist. The **CTM** conjures up the scene in a kind of magic act. Keith Frankish (Frankish, 2016) calls this the _illusionism theory of consciousness_ . 

### **3.5 Dream Creation** 

Dreams are the ultimate illusions. Some people claim not to dream, but most do (Herlin, Leu-Semenescu, Chaumereuil, & Arnulf, 2015). Their dreams may be visual, auditory, tactile, etcetera. They are often related to emotional processes (Freud S. , 1900), (Scarpelli, Bartolacci, D'Atri, Gorgoni, & De Gennaro, 2019). They can express great pain and fear (nightmares), or great pleasure (as in flying dreams). One can feel crippling pain in the leg and wake up to find that the pain is completely illusory: there is no pain at all. One can be lying face down and wake face up. 

In the **CTM** , a built-in **Sleep processor** keeps track of time, habits, day/night etc. and has internal algorithms to monitor the need for sleep. If and when the **Sleep processor** determines that sleep is needed, it takes control by raising the intensity of its own chunks enough to get them into **STM** and to keep other chunks out. This has roughly the same effect as lowering the intensities of chunks from other **LTM** processors. It also _blocks_ or _greatly reduces_ the intensity of various inputs (eyes and ears), and it _blocks signals that activate outputs_ (such as to limbs). The **CTM** sleeps. This is the **sleep state** . 

The **Sleep processor** continuously monitors the need for sleep, and as that need diminishes, reduces the intensity of its own chunks proportionately. This eventually permits **dream gists** (in chunks) to reach **STM** . This is the **dream state** . Finally, when the **Sleep processor** releases its choke hold on inputs and outputs, the **CTM** wakes up. That’s in the **CTM** . In humans, non-REM and REM sleep can alternate several times before awakening (Vyazovskiy & Delogu, 2014). 

When **CTM** is in the dream state, a processor acting as **Dream Creator** becomes active (that is, starts getting its chunks into **STM** ). The gists in these chunks contain kernels of ideas (typically based on earlier **CTM** activities, concerns, imaginations). When these chunks are broadcast, _all_ processors, including those that play key roles in the feeling of consciousness, receive those broadcasts and compete to respond. This gives the **CTM** the same sense of being alive while in the dream state as when it is awake. 

The **Dream Creator** and the other processors take turns interacting back and forth. The conversation – the back and forth interaction – between **Dream Creator** and the gamut of processors is the sequence of gists that constitutes the **Dream** . This sequence is the **dream stream** of consciousness. 

The **Dream** essentially stitches together this sequence of chunks to produce a **dream stream of consciousness** , aka **inner movie** , that 

1. <mark>sees, hears, and senses the dream world, and</mark> 

2. <mark>affects what appears in that dream world.</mark> 

Such an (interactive) inner movie displays a range of sensory inputs (images, smells and sounds) and generates a range of actions. 

When the **CTM** is asleep but not dreaming, most processors cannot get their chunks into **STM.** Exceptions include detectors of especially loud noises, and the **Sleep processor** itself. The **Sleep processor’s** chunk in **STM** blocks most other processors’ chunks from reaching **STM** . By design, it holds an empty gist, so the **CTM** is not conscious or barely so. 

23 

<mark>© 2022 Blum & Blum</mark> 

After the **CTM** leaves the **sleep state** to enter the **dream state,** a fraction of **LTM** processors such as the **Inner Vision processor** can get their chunks into **STM** . Thus, while dreaming, the **CTM** is conscious and can experience events vividly. 

Dreams demonstrate the power of **Brainish gists** . What **CTM** sees, hears, feels and does in a dream are necessarily _fabrications_ by processors that can recall, modify, and submit creations to the competition for **STM** . These fabrications are realistic because they use the same gists that are generated while awake. Thus, dreams generate the sense of a realistic world even while **CTM** is completely divorced from external inputs. As a consequence, they can appear so realistic that for **CTM** , as for humans (Corlett, Canavan, Nahum, Appah, & Morgan, 2014), it may become hard to distinguish dreams from reality. (This problem is avoided in humans if dreams are hard to remember.) 

<mark>Confirmation: In</mark> _<mark>When Brains Dream</mark>_ <mark>, (Zadra & Stickgold, 2021) refer to research by (Horikawa, Tamaki, Miyawaki, & Kamitani, 2013) demonstrating that in humans, the same neural pattern of activity occurs when one sees a face, brings the face back from memory, or when the face appears in a dream. They also point out that in REM sleep, the activation of the motor cortex in a dream, when one has the sensation of movement, is the same activation as when awake.</mark> 

As discussed earlier (Chapter 2), key processors such as those for **Inner Speech** , **Inner Vision, Inner Sensations,** and **Model-of-the-World** play special roles in generating the “feeling of consciousness” in **CTM** . These processors play similar roles when **CTM** is dreaming. 

Here are some examples of how processors help with dream creation: 

- <mark>The</mark> **<mark>Inner Speech processor</mark>** <mark>culls the inner speech from the multi-modal gists broadcast from</mark> **<mark>STM</mark>** <mark>and sends that speech to the same processor that receives outer speech.</mark><sup>**46**</sup> <mark>This process causes speech in dreams to sound like outer speech. The</mark> **<mark>Inner Vision</mark>** <mark>and</mark> **<mark>Inner Sensation</mark>** <mark>processors help in a similar way with dream creation.</mark> 

- <mark>The</mark> **<mark>Model-of-the-World processor</mark>** <mark>predicts the effect that</mark> **<mark>CTM</mark>** <mark>’s actions will have in its (inner and outer) world. It does this from the effect of those actions in its models of the world. The</mark> **<mark>Dream Creator</mark>** <mark>can use this same prediction machinery to create dreams.</mark> 

<mark>Dreams also enable the</mark> **<mark>CTM</mark>** <mark>to test itself in unknown and possibly dangerous situations. In both humans and</mark> **<mark>CTM</mark>** <mark>, dreams can be laboratories for experimenting with various possible solutions.</mark> 

<mark>However, unlike what occurs in waking consciousness, inconsistencies are</mark> _<mark>more likely</mark>_ <mark>to occur unnoticed in dreams than while awake since the</mark> **<mark>CTM’s</mark>** <mark>“consistency checkers” in its</mark> **<mark>Model-of-theWorld</mark>** <mark>are not getting input from the environment. Hence the</mark> **<mark>CTM</mark>** <mark>can fly in its dreams</mark> 

(Zadra & Stickgold, 2021) <mark>assert that in humans, “Dreams don’t replay memories exactly; they create a narrative that has the same gist as some recent memory and could have the same title.” They note that “REM sleep provides a brain state in which weak and unexpected associations are more strongly activated than normal strong associations, explaining how it aids in finding the remote associates and perhaps explaining the bizarreness in our REM sleep dreams.”</mark> 

> **46** Spoken speech is not heard as speech until the appropriate links between speaker and hearer are created. These links would appear most likely early in the life of the **CTM** . 

24 

<mark>© 2022 Blum & Blum</mark> 

### **3.6 Altered States of Consciousness** 

Under psychedelics or meditation, humans can experience altered states of consciousness ranging from a heightened sense of awareness to dissolution of self (feelings of being “one with the world”). We agree with (Bayne & Carter, 2018) that these are _states_ , not levels, of consciousness. We disagree, however, with their assessment that the global/global neuronal workspace theories are too simple to explain these altered states. Indeed, the beauty of those theories lies in the significant understanding that comes of their simplicity. 

To show how the **CTM** might experience a simple form of _dissolution of self_ , we start by describing a **Mindful Meditation processor (MMp)** that a **CTM** might have. 

The conscious decision to meditate would be the concern of an **MMp** that creates and submits a sequence of chunks to the competition for **STM** . Through repeated practice, this processor gains strength and increases the intensity of its chunks. It can be surprisingly difficult for the **MMp** to keep other chunks from entering **STM** : the difficulty is not in the sense of lifting a heavy weight or proving a difficult theorem, but in the sense of demanding focused concentrated attention and practice. (Rathi, 2021) explains how a human, using the _Mantra_ meditation technique, accomplishes this. 

When the **MMp** is successful, its chunks get into **STM** and are broadcast. Those broadcasts generally contain feedback that other processors use, through their **Sleeping Experts Algorithm** , to _hush_ their own selfevaluations (section 0). Thus during successful meditation, the **MMp** ’s chunks get the lion's share of time in **STM** . 

Additionally, during successful meditation, chunks that get communicated via **links** from all processors except the **MMp** get hushed – by the incoming broadcasts from **MMp** – and thus processors are unlikely to pay their usual attention to the chunks they receive through links.<sup>**47**</sup> 

This “hushing” or diminishing of functional connectivity is observed in studies on effects of psychedelics and meditation. For example, brain imaging and electromagnetic studies on effects of certain psychedelics (psilocybin) suggest that the dissolution of self (“ego-dissolution”) is due to “disintegration” of functional connectivity (Calvey & Howells, 2018).<sup>**48**</sup> This decreased connectivity accounts in part for the sense of dissolution of spatial boundaries, which in turn leads to the feeling of being “one with the world”. 

> **47** During successful meditation, the hushing of chunks to be communicated via links diminishes link communication. This in effect diminishes the **Model-of-the-World** processor’s ability to communicate to others what is **self** and what is **not-self** . 

Neuroimaging studies on various forms of meditation from distinct traditions share some common neural correlates, see (Millière, Carhart-Harris, Roseman, Trautwein, & Berkovich-Ohana, 2018). Importantly, the latter report that in several forms of meditation there is “attenuation for either activity or functional connectivity” in the medial prefrontal cortex and in the posterior cingular cortex, key nodes of the so-called default mode network (DMN). The DMN i <mark>s active when a person is daydreaming or mind-wandering. It is also active when a person is thinking about others or themselves, remembering the past, or planning for the future, see (Buckner, Andrews-Hanna, & Schacter, 2008) and (Lieberman, 2013). Thus attenuation of functional connectivity in these areas may also account for dissolution of self.</mark> 

> **48** Referencing (Carhart-Harris, et al., 2016), (Calvey & Howells, 2018) suggest that this “disintegration” is due at least in part to decreased connectivity between the parahippocampal place area (PPA) and the retrosplenial complex (RSC). According to (Epstein, 2008), the PPA is “concerned with representation of the local visual scene” while the RSC is “more concerned with situating the scene within the broader spatial environment.” 

25 

<mark>© 2022 Blum & Blum</mark> 

### **3.7 Free Will**<sup>**49**</sup> 

It matters not how strait the gate, How charged with punishments the scroll, I am the master of my fate, I am the captain of my soul. 

- William Ernest Henley (1875) 

**The Problem of Free Will** is ancient. It appears in Lucretius [ _De Rerum Natura,_ 1<sup>st</sup> century BC]: 

“If all movement is always interconnected, the new arising from the old in a determinate order – if the atoms never swerve so as to originate some new movement that will snap the bonds of fate, the everlasting sequence of cause and effect - what is the source of the free will possessed by living things throughout the earth?” (Lucretius & Ferguson Smith (translator), 1969). 

**The Paradox of Free Will** is captured by Dr. Samuel Johnson’s (1709-1784) observation (Boswell, 1791): “All theory _is against_ the freedom of the will; all experience _is for it_ .” 

Stanislas Dehaene (Dehaene S. , Consciousness and the Brain: Deciphering How the Brain Codes Our Thoughts, 2014) supplies a contemporary voice: 

“Our brain states are clearly not uncaused and do not escape the laws of physics – nothing does. But our decisions are genuinely free whenever they are based on a conscious deliberation that proceeds autonomously, without any impediment, carefully weighing the pros and cons before committing to a course of action. When this occurs, we are correct in speaking of a voluntary decision – even if it is, of course, ultimately caused by our genes [and circumstances].” 

We add to Dehaene: computation takes time. To make a decision, a **CTM** evaluates its alternatives, and such an evaluation takes time. During that time the **CTM** is free, can use its **inner speech** to tell itself it is free, can _feel_ free, to choose whichever outcome it deems (i.e., computes) best. 

The **TCS** perspective directly addresses **The Paradox of Free Will** and informs our definitions of **Free Will** and the **_feeling of_ free will:** 

First, **Free will** is the ability to make a decision that violates the laws of physics.  As that is impossible,<sup>**50**</sup> no one has Free Will. 

Second, the **_feeling_ of free will** is the **_conscious_** _knowledge_ , when one has it, that when faced with a choice, one can compute the consequences of different courses of action – or as much of those consequences as is possible with the available resources (time, space, computational power, and information) – and choose whichever course of action best suits one’s utility and goals.  That _feeling_ of free will _is_ something one can have. 

This definition incorporates both _predictive dynamics_ (compute the consequences of different courses of action) and _resource constraints_ (time, space, computational power, and information). 

For example, consider a **CTM** that is called on to play a given position in a game of chess. Different processors suggest different moves. The **CTM** ’s main chess-playing processor (assuming one exists, else a processor that has a “high level” view of the game) indicates, by broadcast of a chunk from **STM** , that it recognizes it has a choice of 

> **49** See also, (Blum & Blum, A Theoretical Computer Science Perspective on Free Will, 2022) **.** 

> **50** Violating the laws of physics is clearly impossible in a deterministic world. It is also impossible in a probabilistic world in which all actions are random selections from a well-defined probability distribution. 

26 

<mark>© 2022 Blum & Blum</mark> 

possible moves and that the decision which move to make merits a careful look at the consequences of each move. At this point, faced with a selection of possible moves but not yet having evaluated the consequences of those moves, the **CTM** is free to choose whichever move it reckons best – _within_ the time constraints. 

Will the **CTM** _feel_ that it has **free will** ? 

1. <mark>Consider the moment that the</mark> **<mark>CTM</mark>** <mark>asks itself “What move should I make?” meaning this question has risen to the</mark> **<mark>STM</mark>** <mark>stage and, through broadcast, has reached the audience of</mark> **<mark>LTM</mark>** <mark>processors. In response, a number of those processors submit suggestions to the competition. The winner of the competition reaches the stage and gets broadcast. Because gists are short, any such broadcast is short and therefore reasonably articulable.</mark> 

2. <mark>The continued back and forth comments, commands, questions, suggestions and answers that appear in</mark> **<mark>STM</mark>** <mark>are globally broadcast to</mark> **<mark>LTM</mark>** <mark>. They give the</mark> **<mark>CTM</mark>** **_<mark>conscious</mark>_** _<mark>knowledge of its control</mark>_ <mark>: If the</mark> **<mark>CTM</mark>** <mark>were asked how it generated a specific suggestion, i.e., what thinking went into making that suggestion, its processors, with the help of its</mark> **<mark>Inner Speech</mark>** <mark>processor, would be able to articulate the fraction of conversation that reached the stage (though perhaps not much more than that in the short term).</mark> 

3. <mark>Many</mark> **<mark>LTM</mark>** <mark>processors compete to produce the</mark> **<mark>CTM</mark>** <mark>’s final decision, but</mark> **<mark>CTM</mark>** <mark>is only</mark> _<mark>consciously aware</mark>_ <mark>of what got into</mark> **<mark>STM</mark>** <mark>, which is not all of what was submitted to the competition. Moreover, much of</mark> **<mark>CTM</mark>** <mark>, meaning most of its processors, are not privy to the unconscious chatter (through links) among processors. To the</mark> **<mark>CTM</mark>** <mark>, enough is consciously</mark> _<mark>unknown</mark>_ <mark>about the process that the decision can appear at times to be</mark> _<mark>plucked from thin air</mark>_ <mark>. Even so, although</mark> **<mark>CTM</mark>** <mark>does not consciously know</mark> _<mark>how</mark>_ <mark>its decisions were arrived at, except for what is in the high level broad strokes broadcast by</mark> **<mark>STM</mark>** <mark>, it</mark> _<mark>knows</mark>_ <mark>that its decisions came from inside itself. The</mark> **<mark>CTM</mark>** <mark>can rightly take credit for making its decisions (after all, they did come from inside the</mark> **<mark>CTM</mark>** <mark>), can explain some of them with high level stories (see section 1.3), and as for what it cannot explain, it can say “I don’t know” or “I don’t remember.” It is the knowledge that there are choices, that it (the</mark> **<mark>CTM</mark>** <mark>) has knowledge of those choices – and that it has ignorance as well – that generates the</mark> _<mark>feeling</mark>_ <mark>of free will. Deterministic or not, the</mark> _<mark>experiential feeling</mark>_ <mark>is one of free will.</mark> 

How important is randomness for this explanation of the _feeling_ of free will? Notice that _no quantum physics_ is required in the **CTM** for the above explanation. The only randomness is that of the **coin-flip neurons** in the **UpTree competition** and whatever randomness, if any, the processors use in their probabilistic algorithms. It can be shown, moreover, that the above argument for the _feeling_ of free will still applies for a _completely deterministic_ **CTM** , e.g. one that uses pseudo-randomness, i.e., the output of a pseudorandom generator that has been provided with a (short) random seed in place of true randomness. It follows – and we expect this will be a source of contention – that even in a _completely deterministic_ world, the **CTM** will _feel_ it has free will. 

What is the significance of the _time delay_ (section 1.4) between chunks being submitted by the unconscious processors into competition and **CTM** becoming consciously aware of the winner? Some such delay is necessary to select one of **N** chunks for broadcast (plus the single tick for the broadcast). This delay is consistent with the (Libet, 1985) experiments showing delay between unconscious decisions and conscious actions. 

About the Libet experiments: there has been substantial controversy over the interpretation of the Libet experiments for the existence or not of free will (Gholipour, 2019). For example, some research shows that the measured delay may be due to effects of stochastic fluctuations (Schurger, Sitt, & Dehaene, 2012), some argue that the distinction between deliberate or arbitrary decisions have to be taken into account (Maoz, Yaffe, Koch, & Mudrik, 2019). Other research on volition qualitatively corroborates the earlier results, e.g., (Fried, Mukamel, & Kreiman, 2011) and (Haggard, 2011). While those results present insight into brain dynamics, we do not view them as providing arguments for or against free will. 

27 

<mark>© 2022 Blum & Blum</mark> 

## **4 Summary** 

We consider consciousness from the perspective of theoretical computer science ( **TCS** ), a nonexperimental area of mathematics. Inspired by Alan Turing’s simple yet powerful model of a computer, the Turing Machine ( **TM** ), and by Bernard Baars’ _Theater of Consciousness,_ we define a computational model of consciousness, the **Conscious Turing Machine** ( **CTM** ). 

The **CTM** is _defined formally_ (Chapter 0) as a **7** -tuple, **< STM, LTM, Up-Tree, Down-Tree, Links, Input, Output >** . The theory includes a precise definition of George Miller’s informally defined **chunk** , and a precise definition of a **competition** for deciding which of the (10<sup>7</sup> or more) **Long Term Memory (LTM)** processors gets access to **Short Term Memory (STM)** . 

Bi-directional **links** between processors that _emerge_ in the life of the **CTM** enable conscious processing to become unconscious. Links are also especially crucial for the “global ignition”, described by (Dehaene & Changeux, 2005) in their **Global Neuronal Workspace Theory (GNWT)** , that re-enforces and sustains conscious awareness. **Input/Output** maps enable communication between the **CTM** and its **environment** . Other features of the model can be found in (Blum & Blum, 2021). 

In particular, we argue (Chapter 2) that the _feeling_ of consciousness arises in **CTM** as a consequence of: 

1. the global workspace _architecture,_ which enables all processors, including _especially those that are particularly responsible for consciousness_ – **inner Speech** , **Inner Vision** , **Inner Sensations** and **Model-ofthe-World** – to be privy to the same (conscious) content of **STM** , 

2. the _expressive power_ of **CTM** ’s multi-modal inner language _Brainish_ , 

3. the close correspondence between _gists_ of outer speech (what we say and hear in the world), outer vision (what we see in the world), and so on, to gists of **inner speech** (what we say to ourselves), inner vision (what we see in dreams), and the like, and 

4. _predictive dynamics_ = cycles of prediction, feedback, and learning that help **CTM** develop its understanding – its ability to deal with – its environment and inner world. 

We argue (Chapter 3) that the _feeling_ of free will in the **CTM** , like the _experiences_ of illusions and dreams, are direct consequences of **CTM** ’s _architecture,_ certain _special processors_ such as the **Model-of-the-World** _processor_ and the **_Inner generalized Speech_** _processor_ , the _expressive power of_ **_Brainish_** , and its _predictive dynamics_ . 

The paper (Blum & Blum, 2021) and an expanded monograph (Blum, Blum, & Blum, Towards a Conscious AI: A theorectical computer science model of consciousness inspired by cognitive neuroscience, monograph in preparation) cover the topics presented here in considerably more detail, including especially **Brainish** , the **Sleeping Experts Algorithms** , the **Hard Problem** (Chalmers, 1995) for **pain** and **pleasure** and properties of the **LTM** processors. 

28 

<mark>© 2022 Blum & Blum</mark> 

## **5 Relation to Other Theories of Consciousness** 

The **CTM** is an abstract computational model designed to consider consciousness from a **TCS** perspective. It is not intended to model the brain nor the neural correlates of consciousness. Nevertheless, the **CTM** is both inspired by, and has certain features in common with, neural, cognitive, and philosophical theories of consciousness. 

The **CTM** is directly influenced by Bernard Baars’ **GWT** (Baars B. J., 1997), which is supported by (Dehaene & Changeux, 2011), (Dehaene S. , Consciousness and the Brain: Deciphering How the Brain Codes Our Thoughts, 2014) and (Mashour, Roelfsema, Changeux, & Dehaene, 2020) in their investigation of neural correlates of consciousness known as the Global Neuronal Workspace Theory ( **GNWT** ). We are inspired by David Mumford’s 1991 work on the computational architecture of the neocortex (Mumford, 1991), which we view as an early proposal for **GNWT** . 

Like the **LIDA** model of cognition (Baars & Franklin, 2007) and (Baars & Franklin, 2009), **CTM** is architectural. Unlike **LIDA** , which is a more elaborate model of **GWT** , the **CTM** is intended to be a _minimal_ model of **GWT** sufficient to explain a wide range of conscious phenomena and, in particular, the _feeling_ of consciousness. 

_Predictive dynamics_ (the ensemble of prediction, feedback, and learning) is an additional key feature of the **CTM** . It is related to the notion of predictive processing ( **PP** ), see (Lee & Mumford, 2003) (Friston, 2003) (Friston, 2005) (Cleeremans, 2014) <mark>(Clark, 2015)</mark> (Seth, 2015) (Hohwy & Seth, 2020). 

We see a kinship between the **CTM** and the self-aware robots developed by (Chella, Pipitone, Morin, & Racy, 2020). We also see a kinship between the **CTM** and the Global Latent Workspace ( **GLW** ) proposed by (VanRullen & Kanai, 2021) for deep learning. We view the **CTM** as providing a framework for machine consciousness. The properties of C0, C1, C2 that (Dehaene, Lau, & Kouider, 2017) suggest for machine consciousness map nicely to like properties of the **CTM** . 

Our explanation for **CTM** ’s “feeling of consciousness” aligns closely with Michael Graziano’s Attention Schema Theory ( **AST** ) (Graziano, Guterstam, Bio, & Wilterson, 2020). As in **AST** , **CTM** is consciously aware of both external and internal events. Basic **AST** is similar to **GWT** : its i-consciousness (i for information) aligns somewhat with **CTM** ’s conscious awareness. Full **AST** ’s m-consciousness is similar to **CTM** ’s “feeling of consciousness”.<sup>**51**</sup> 

However, we do not agree with Graziano et al. that **GWT** “leaves unexplained how people end up believing they have subjective experience” i.e., that it leaves an explanatory gap. Instead, we argue that in our model, the feeling of subjective experience arises when “winning chunks” from imaginings and dreams, for example, are received by the same (unconscious) processors that receive chunks directly from the environment via **Input maps** . Additionally, the **Model-of-the-World processor** incorporates the information gotten from the winning chunks (i.e., the **conscious content** of the **CTM** ) into its **models of the world** , as appropriate, tagging the “ **CTM”** in all its **models of the world** as “conscious”. This is similar to Graziano’s argument for consciousness in the **AST** . Fuller discussion for the _feeling_ of consciousness in the **CTM** is in Chapters 2 and 3 **,** and in (Blum & Blum, 2021). 

Philosophically, we align with much of Daniel Dennett’s functionalist perspective (Dennett D. C., 1991) except we don’t agree with his view that we are the only species to have consciousness (Dennett D. C., 1978) (Dennett D. C., 2019). As for animal consciousness, we agree with (Mumford, 2019) that consciousness is a matter of degree. Here he cites (Merker, 2007) that consciousness does not need a cerebral cortex: it arises from midbrain structures. We would also cite other studies, e.g., (Slobodchikoff, 2012). 

> **51** Full **AST** has three neural networks ( **A** for receiving information, **B** for constructing an attention schema, and **C** for reporting to the outside world) to obtain a system which purportedly thinks it has subjective experience (m-consciousness, m for mysterious). 

29 

<mark>© 2022 Blum & Blum</mark> 

We do not see the _explanatory gap_ (Levine, 1983) between functional and phenomenological consciousness as insurmountable. This viewpoint aligns closely with Baars (see (Kaufman, 2020) interview) and (Dennett D. C., 2016). Indeed, we see the **CTM** ’s ability to tag and test features in its **models of the world** as playing a role in the feeling of “what it is like” (Nagel, 1974). 

Both **AST** and **CTM** appear to embody illusionist notions of consciousness proposed by (Dennett D. C., 2019) and Keith Frankish (Frankish, 2016). Saying that the feeling of consciousness is an illusion does not deny the existence of that feeling. As a familiar example, the fact that a movie is made up of (many) discrete still images does not affect the feeling of continuity one gets from viewing it. The feeling of continuity is an illusion. 

By utilizing existing technology (or apps) to supplement its supply of **LTM** processors (section 0), **CTM** incorporates elements similar to those advocated by (Clark & Chalmers, 1998)’s “extended minds”. 

Integrated Information Theory ( **IIT** ), the theory of consciousness developed by Giulio Tononi, (Tononi, 2004) and supported by Koch (Tononi & Koch, 2015), proposes a measure of consciousness called **PHI** , defined using Shannon’s information theory that essentially measures the amount of feedback in a system. It is a mechanism’s intrinsic ability to influence itself, rather than its input-output information processing, that determines its consciousness. 

This is consistent with **CTM** ’s _intrinsic_ predictive dynamics (of prediction, feedback and learning). Tononi proposes five “axioms” (properties) necessary for any causal system to have consciousness.<sup>**52**</sup> Given a detailed specification of a **CTM** , one could in principle compute its **PHI** and compare it to the **PHI** of any other precisely defined causal system. It turns out that many causal physical systems have non-zero measures of **PHI** . **IIT** would validate animal consciousness. 

With regard to the “adversarial collaboration” between advocates of **GNWT** and **IIT** , (Reardon, 2019) and (Melloni, Mudrik, Pitts, & Koch, 2021), the **CTM** shares features of both basic theories, as pointed out above. Our view is that both theories add to the discussion of consciousness. The adversarial aspects between the theories arise mainly from the advocates’ differing views on brain regions primarily responsible for consciousness –prefrontal cortex for **GNWT** , posterior cortex for **IIT** . We note however, it is possible to have some **level** of consciousness without a cerebral cortex at all (Merker, 2007) and suspect that in such cases, as in the **CTM** , aspects of the basic **GWT** and **IIT** are still in play. 

Our view on **free will** (section 3.5) is close to Dehaene’s (Dehaene S. , Consciousness and the Brain: Deciphering How the Brain Codes Our Thoughts, 2014). Our explanation of the _feeling_ of free will in the **CTM** incorporates additionally and _especially,_ resource limits imposed by computational complexity considerations. 

## **Acknowledgements** 

We are especially grateful to Jean-Louis Villecroze for his comments, suggestions, and painstaking multiple reviews of our drafts, his pointers to the literature, and his ongoing work to simulate **CTM** (Villecroze, Personal Communication), (Villecroze, 2019). We thank Paul Liang for his insight and work with us, for teaching us about multi-modal machine learning, and for developing our multi-modal language Brainish (Liang, 2022). We thank the students and faculty at CMU and PKU for their feedback in our courses. We are grateful to our friend Michael Xuan for his enormous personal support and encouragement. We thank UniDT for their grant supporting our work. We also thank the reviewers of early versions of this paper who provided truly thoughtful constructive suggestions. 

> **52** In (Koch, The Feeling of Life Itself: Why Consciousness Is Widespread but Can't Be Computed, 2019), Christof Koch outlines the axioms: “[E]very conscious experience has five distinct and undeniable properties: each one exists for itself, is structured, informative, integrated and definite”. 

30 

<mark>© 2022 Blum & Blum</mark> 

### **FAQ** 

###### **Q1. Since a Universal Turing Machine (UTM) can simulate the CTM, won’t it also be conscious?** 

**A1. Short Answer.** The **UTM** can simulate the **CTM** as a Turing Machine, but not as a **Conscious Turing Machine** . **Long Answer.** We argue that the **CTM** has the _feeling_ it is conscious, not that it is conscious. **CTM** ’s “feeling of consciousness” does not come from its input-output function but from its architecture and the events happening inside the machine: its internal multi-modal language ( **Brainish** ), its predictive dynamics (cycles of prediction, feedback and learning), certain special processors (especially, **Model-of-the-World** and **Inner generalized Speech** ), and from resource considerations.<sup>**53**</sup> Simulating the **CTM** on a universal Turing machine significantly alters those properties. 

For example, conscious awareness in the **CTM** is defined as the _simultaneous_ reception by all processors of a broadcast from the Short Term Memory ( **STM** ) stage and the subsequent immediate reinforcing ignition. The **UTM** simulation loses the simultaneity completely, and simultaneity is an essential component of the _feeling_ of consciousness. The **UTM** will record the existence of a simultaneous reception but not experience it. 

As with Tononi’s Integrated information Theory ( **IIT** ) of consciousness (Tononi, 2004), completely unwinding the **CTM** would eliminate its consciousness (Kleiner, 2020). 

**Q2. Since the CTM has Free Will, won’t a UTM simulating the CTM also have Free Will?** 

**<mark>A2.</mark>** <mark>We don’t argue that the</mark> **<mark>CTM</mark>** <mark>has</mark> **<mark>Free Will</mark>** <mark>but that it has the</mark> **_<mark>feeling</mark>_** **<mark>of free will</mark>** <mark>.  Recall (section 3.7):</mark> 

<mark>We define</mark> **<mark>free will</mark>** <mark>as the ability to make a decision that violates the laws of physics.  From this it follows</mark> that no one has free will. 

<mark>We define the</mark> **_<mark>feeling</mark>_** **<mark>of free will</mark>** <mark>as the</mark> _<mark>conscious knowledge</mark>_ <mark>that, when faced with a choice, the</mark> **<mark>CTM</mark>** <mark>(knows that it) can do computations to (help) make the decision, i.e., based on those computations and its utility (the game it is playing), it (knows that it) can make a better decision than can be made if it did not do the computations. That</mark> **_<mark>feeling</mark>_** **<mark>of free will</mark>** <mark>is something one can have.</mark> 

<mark>As argued in</mark> **<mark>A1</mark>** <mark>above, a</mark> **<mark>UTM</mark>** <mark>simulating a</mark> **<mark>CTM</mark>** <mark>will not be a</mark> **<mark>CTM</mark>** <mark>as It has no</mark> _<mark>conscious knowledge</mark>_ <mark>– no broadcasting of knowledge to all processors - and thus (from the definition of the feeling of free will) the</mark> **<mark>UTM</mark>** <mark>does not have the</mark> _<mark>feeling</mark>_ <mark>of free will.</mark> 

<mark>Without such a distinction between</mark> **<mark>Free Will</mark>** <mark>and the</mark> **_<mark>feeling</mark>_** **<mark>of free will</mark>** <mark>, the concept of</mark> **<mark>Free Will</mark>** <mark>is paradoxical. It was a puzzle at least as far back as Lucretius (100-50 BCE).  And it led Samuel Johnson (17091784) to wonder how it can be that “All science is against the freedom of the will; all experience is for it.”</mark> 

###### **<mark>Q3. Is the CTM a blueprint for a conscious AI?</mark>** 

**<mark>A3.</mark>** <mark>We view the</mark> **<mark>CTM</mark>** <mark>as a framework for understanding (animal or machine) consciousness, not a blueprint for designing a conscious AI. The</mark> **<mark>CTM</mark>** <mark>is a purposely simple stripped down substrate independent model for understanding consciousness.  Indeed, to keep the</mark> **<mark>CTM</mark>** <mark>simple and understandable, adding features to it should be done only with the utmost care, and only if doing so is (arguably) necessary.  That said, we do not claim that the</mark> **<mark>CTM</mark>** <mark>is the only possible machine model of consciousness, just as the Turing machine is not the only possible model of computation.</mark> 

> **53** <mark>Taking limited resources into account, in particular time limitations, is a theoretical computer science (</mark> **<mark>TCS</mark>** <mark>) feature that we have incorporated into the global workspace theory (</mark> **<mark>GWT</mark>** <mark>) in constructing the</mark> **<mark>CTM</mark>** <mark>.</mark> 

31 

<mark>© 2022 Blum & Blum</mark> 

###### **<mark>Q4. What is the advantage of having the CTM architecture?</mark>** 

**<mark>A4.</mark>** <mark>When a processor doesn’t know where to find the information it is looking for, a global broadcast requesting that information can get other processors engaged in finding it. That’s one advantage. Multi-modal integration of information is another functionality achieved by this architecture.</mark> 

###### **<mark>Q5. Why does the STM hold only one chunk?</mark>** 

**<mark>A.</mark>** <mark>George Miller suggested the magic number 7±2 for the number of chunks in human short-term memory (Miller, 1956). Having a small number such as this is important for focusing attention. Some folks are incredulous that so few chunks will suffice. The</mark> **<mark>CTM</mark>** <mark>emphasizes this point by having just 1 chunk.</mark> 

###### **<mark>Q6. Why is the CTM defined in the specific format given (and not some other)?</mark>** 

**<mark>A.</mark>** <mark>Other formats may be just as good. Some format had to be chosen. Turing chose quintuples for his machines. Post used quadruples.</mark> 

###### **<mark>Q7. What distinguishes conscious (STM) and unconscious (LTM) processes?</mark>** 

**<mark>A</mark>** <mark>. Conscious processing is what gets broadcast from</mark> **<mark>STM</mark>** <mark>plus whatever communications about that broadcast through links between processors continue to keep it alive, what (Dehaene & Changeux, 2005) call “ignition”. Unconscious processing is all the rest. Processing that does not reach</mark> **<mark>STM</mark>** <mark>does not get broadcast and therefore remains unconscious.</mark> 

###### **<mark>Q8. Why is the Up-Tree a strictly binary tree?</mark>** 

**<mark>A</mark>** <mark>. The binary</mark> **<mark>Up-Tree</mark>** <mark>could more generally be a</mark> **<mark>k</mark>** <mark>-ary tree for some small</mark> **<mark>k</mark>** <mark>,</mark> **<mark>k</mark>** <mark>much less than</mark> **<mark>N</mark>** <mark>(the number of processors). The original Turing Machine (</mark> **<mark>TM</mark>** <mark>) had just one read/write head and one 1-dimensional tape. Since then, others have considered</mark> **<mark>TM</mark>** <mark>’s with multiple tapes, multiple heads per tape, multi-dimensional tapes, and so on. In a similar way, the</mark> **<mark>Up-Tree</mark>** <mark>is made binary because binary is both</mark> _<mark>simple</mark>_ <mark>and</mark> _<mark>sufficient</mark>_ <mark>, and because the choice between 2 chunks at a node is slightly simpler to describe.</mark> 

###### **<mark>Q9. Why is the resolution mechanism (in the Up-Tree competition) the specific one that is proposed.</mark>** 

**<mark>A.</mark>** <mark>For the probabilistic</mark> **<mark>CTM</mark>** <mark>, the decision made at each interior node of the</mark> **<mark>Up-Tree</mark>** <mark>– namely which one of the node’s two children’s chunks should win the match - is decided by which chunk has the larger</mark> **<mark>f</mark>** <mark>-value. As processor</mark> **<mark>p</mark>** <mark>’s chunk works its way up the tree, its</mark> **<mark>f</mark>** <mark>-value is affected by those processors that neighbor</mark> **<mark>p</mark>** <mark>. It is a surprising consequence of this mechanism that if</mark> **<mark>f</mark>** <mark>is additive then the probability that a chunk rises to</mark> **<mark>STM</mark>** <mark>is independent of its location, that is to say, the location of the processor that generated it, on (the leaves of) the competition tree. As a consequence, the competition is permutation independent.</mark> 

<mark>There are other completely different and even more important reasons for making</mark> **<mark>f</mark>** <mark>additive: for one, when</mark> **<mark>f</mark>** <mark>is not additive, in each and every one of the many examples considered, something always goes terribly wrong. For example, if</mark> **<mark>f (chunk) = |mood|</mark>** <mark>then a strong positive mood and a strong negative mood appearing in two siblings, children of a node, completely cancel: neither becomes conscious (i.e., reaches</mark> **<mark>STM</mark>** <mark>) even when all other chunks are relatively unimportant.</mark> 

For example, consider the following **Up-Tree** with **f = |mood|** and **w1 = 100, w2 = -100, w3 = 1, w4 = 2** . Then the **Up-Tree competition** looks like this: 

32 

<mark>© 2022 Blum & Blum</mark> 



<!-- Start of picture text -->
f = |mood|          Mood =                         6   <—    Pr (A) = pr(B) = 0 Pr(C) = 1/3    Pr(D) = 2/3<br>／ ＼<br>                       Mood =               0                 6   <—    Pr(C) = 1/3     Pr(D) = 2/3<br>                                                 /    \             /   \<br>      Weight = Mood =      100   -100       2     4<br>                                                     A         B        C     D<br><!-- End of picture text -->

<mark>For another example, if</mark> **<mark>f(chunk) = |weight| (</mark>** <mark>see figure in answer</mark> **<mark>A1</mark>** <mark>to</mark> **<mark>Q12)</mark>** <mark>, then two chunks having the same maximum</mark> **<mark>|weight|</mark>** <mark>can have vastly different probabilities of reaching</mark> **<mark>STM</mark>** <mark>. This does not happen if</mark> **<mark>f</mark>** <mark>is additive.</mark> 

**<mark>Q10. Why do you focus on the probabilistic rather than the deterministic CTM as being the correct model?</mark>** 

**<mark>A.</mark>** <mark>There are</mark> _<mark>many</mark>_ <mark>reasons for this. For one, as noted above, with any additive competition function such as</mark> **<mark>f(chunk) = intensity</mark>** <mark>, the competition is permutation independent if</mark> **<mark>CTM</mark>** <mark>is probabilistic. This is not the case if</mark> **<mark>CTM</mark>** <mark>is deterministic, not even if</mark> **<mark>f</mark>** <mark>is additive:</mark> 



###### _<mark>Deterministic Competition with Competition Function</mark>_ **_<mark>f: chunk</mark>_** <mark>à</mark> **_<mark>intensity</mark>_** _<mark>.</mark>_ 

<mark>For another, in the probabilistic</mark> **<mark>CTM</mark>** <mark>, gists submitted to the competition, even those with small intensity, get into</mark> **<mark>STM</mark>** <mark>with probability proportional to their estimated importance (</mark> **<mark>f</mark>** <mark>-value). Again, this is not the case for a deterministic</mark> **<mark>CTM</mark>** <mark>.</mark> 

###### **<mark>Q11. Why an Up-Tree at all?</mark>** 

**<mark>A.</mark>** <mark>We need a vehicle for</mark> **<mark>LTM</mark>** <mark>processors to get</mark> **<mark>CTM</mark>** <mark>to pay attention to the “most important” information</mark> . We chose the **Up-Tree** to execute the competition in part because it computes locally <mark>(between 2 siblings) t</mark> o get the globally most important information into **<mark>STM.</mark>** <mark>With an additive competition function, the</mark> **<mark>Up-Tree</mark>** <mark>structure and competition ensure that processors get their chunks into</mark> **<mark>STM</mark>** <mark>with probability proportional to their</mark> **<mark>f</mark>** <mark>-value, which is arguably the correct way to do it. We consider the</mark> **<mark>Up-Tree</mark>** <mark>and the decisions it makes to be of fundamental importance.</mark> 

###### **<mark>Q12. Why do the authors choose to have intensity and mood in the chunk? It seems equally valid to discard them.</mark>** 

**A1** . Without **intensity** and **mood** in the chunk, every “reasonable” competition function such as **f(chunk) = |weight|** is non-additive, which leads to the possibility of a weird lopsided kind of consciousness. For example, suppose the competition tree has **N/2** chunks each of a _heavy_ **weight W** in the left-hand subtree ( **LHST** ), exactly 

33 

<mark>© 2022 Blum & Blum</mark> 

**1** chunk of the same weight **W** in the right-hand subtree ( **RHST** ), and that all other chunks have _negligible_ **weight** , as in the next figure. In that case, though **CTM** considers all heavily weighted chunks equally important, the (heavily weighted) chunks in the **LHST** each have negligible probability **1/N** to get into **STM** , while the single heavily weighted chunk in the **RHST** has probability almost **1/2** to get into **STM** : 

**weight = 100** ⇠ ---- **pr{A} = pr{B} = pr{C} = pr{D} ≈ 1/8;   pr{E} ≈ 1/2** 

**/ \ weight = 100 100 /         \                  /** \ **weight = 100         100 100** 1 **/   \         /   \          /** \        /   \ **weight = 100 100 100 100   100** 1    1      1 

**A      B     C      D      E** F   G H ⇠ ---- **N=8** 

**A2.** At time **t+h** , the winning chunk contains the **weight** that was originally assigned to it at time **t** when it got put into the competition. The **intensity** and **mood** of that winning chunk, which were set to **|weight|** and **weight** respectively at time **t** , got continuously modified as the chunk moved up the competition tree until the chunk entered the **STM** at time **t+h** , at which time the **intensity** and **mood** are indicators of ( **N** times) the average intensity and mood of the entire **CTM** at time **t** . We believe that humans are normally consciously aware of their global intensity and mood, a fact that makes it entirely reasonable to include **intensity** and **mood** in the chunk. 

**<mark>A3.</mark>** <mark>Chess and tennis tournaments use seeding to give players of equal strength roughly equal chances of winning the tournament. The</mark> **<mark>Up-Tree competition</mark>** <mark>with</mark> _<mark>additive</mark>_ <mark>competition function assures that even without seeding, all players have a probability of winning proportional to their ability/expertise.</mark> 

###### **<mark>Q13. Where does feedback come from?</mark>** 

**<mark>A.</mark>** <mark>Feedback comes from chunks that are received in</mark> **<mark>broadcasts</mark>** <mark>from</mark> **<mark>STM</mark>** <mark>, through</mark> **<mark>links</mark>** <mark>, and from the environment via</mark> **<mark>Input maps</mark>** <mark>, all of which have information that can be graded as “erroneous” or “correct” in comparison to (stored) predictions.</mark> 

###### **<mark>Q14. How do processors judge whether or not their information is valuable?</mark>** 

**A.** Judgements are based on feedback. Each processor has a **Sleeping Experts Algorithm (SEA)** that learns, based on feedback, what the weight-giving power of its processor should have been, so that weight assignments eventually settle down to something more or less correct. Roughly speaking, when a **|weight|** is too low, the **SEA** multiplies the weight-giving power by **2** (more generally by some constant **c > 1** ). When too high, the **SEA** multiplies it by **½** (more generally by **1/c** ). 

###### **<mark>Q15. Why would chunks contain queries and answers?</mark>** 

**<mark>A.</mark>** <mark>For example, when you meet a person at a party and can’t remember her name, a chunk produced by a processor can pose the query “What’s her name?”. When this chunk wins the competition for</mark> **<mark>STM</mark>** <mark>, its query is broadcast to all</mark> **<mark>LTM</mark>** <mark>processors. Sometime later, another processor answers, “I think her name begins with</mark> **<mark>T</mark>** <mark>,” which rises to</mark> **<mark>STM</mark>** <mark>and gets broadcast. This can later, perhaps much later, trigger another processor to answer, “Her name is</mark> **<mark>Tina</mark>** <mark>.”</mark> 

34 

<mark>© 2022 Blum & Blum</mark> 

###### **<mark>Q16: Must the CTM have a Model-of-the-World processor?</mark>** 

**<mark>A1:</mark>** <mark>The</mark> **<mark>Model-of-the-World processor</mark>** <mark>is a fundamental component of consciousness. Our explanation for the “feeling of consciousness” is for a</mark> **<mark>CTM</mark>** <mark>that has a</mark> **<mark>Model-of-the-World</mark>** <mark>. We don’t see how to do without it.</mark> 

**<mark>A2.</mark>** <mark>Our argument that</mark> **<mark>CTM</mark>** _<mark>feels</mark>_ <mark>conscious depends on it having a</mark> **<mark>Model-of-the-World processor</mark>** <mark>and is akin to the argument given by the Attention Schema of (</mark> Graziano, Guterstam, Bio, & Wilterson, 2020) <mark>. We argue that</mark> **<mark>CTM’s</mark>** _<mark>feeling</mark>_ <mark>of consciousness, in the sense that the term is normally understood, is a consequence of the fact that what the</mark> **<mark>CTM</mark>** <mark>consciously knows of the world and of itself in the world</mark> _<mark>is</mark>_ <mark>the</mark> **<mark>Model-of-the-World processor’s</mark>** <mark>view of the world, and its view of the “</mark> **<mark>CTM</mark>** <mark>” in its</mark> **<mark>model of the world</mark>** <mark>; and that this view, which includes that the “</mark> **<mark>CTM</mark>** <mark>” is conscious, is broadcast to all processors.</mark> 

###### **<mark>Q17. Isn’t naming specific processors, such as the Model-of-the-World processor, in definite and final terms, an over-specification of the model?</mark>** 

**<mark>A.</mark>** <mark>The proposed</mark> **<mark>Model-of-the-World processor</mark>** <mark>is only an example of how such a processor might work. It is not meant to be the definitive final specification. It’s kind of like Turing’s universal machine. The idea is important, as is having a description of such a machine. The particular machine is less important.</mark> 

**<mark>Q18. Why would the whole cortex not constitute a M</mark> odel-of-the-World processor** **<mark>(as commonly assumed in neuroscience) and not just the Model-of-the-World processor?</mark>** 

**<mark>A.</mark>** <mark>The whole cortex may well be viewed as a model of the world in both the human brain and the</mark> **<mark>CTM</mark>** <mark>. We don’t suggest otherwise.</mark> 

###### **<mark>Q19. Why would the lack of input from the environment lead to incoherent thoughts in dreams?</mark>** 

**<mark>A.</mark>** <mark>No, no, we’re not saying that dreams</mark> _<mark>must</mark>_ <mark>be incoherent, only that they</mark> _<mark>can</mark>_ <mark>be incoherent, and that this is especially the case in dreams because the processors involved in a dream are not getting feedback from the environment. For example, in a dream, one might believe that one can fly.</mark> 

**<mark>Q20. What question does the theory address that is not already accounted for by the standard GWT-related theories?</mark>** 

**A1.** Unlike standard **<mark>GWT</mark>** <mark>-related theories of consciousness</mark> , **CTM** is a substrate independent computational model of consciousness, not a model of the brain. Its purpose is to explain how a machine can _experience_ feelings. As Arlindo Oliveira has pointed out: “The proposed model is not a model of human consciousness, but a computational model that can explain many features of conscious behavior and that address directly the hard problem of consciousness, as defined by Chalmers. [It <mark>explains] why systems that are subject to the laws of physics can have subjective experiences.”</mark> 

**A2.** No other **<mark>GWT</mark>** <mark>-related theory gives a substantive idea how processors might decide among themselves what information to send to the stage.</mark> 

###### **<mark>Q21. How does the theory argue that CTM has free will?</mark>** 

**<mark>A.</mark>** <mark>We don’t. We argue that</mark> **<mark>CTM</mark>** <mark>has the</mark> _<mark>feeling</mark>_ <mark>of free will. Our argument is two-fold.</mark> 

<mark>The first part of the argument has to do with resource limitations - a complexity theory argument. For example, when the</mark> **<mark>CTM</mark>** <mark>plays chess, it can be f</mark> aced with a selection of possible moves but, not yet having evaluated the consequences of those moves, the **CTM** is free (and knows it is free) to choose whichever move it reckons best - within the time constraints. 

35 

<mark>© 2022 Blum & Blum</mark> 

The second part of the argument is that **CTM** ’s **Model-of-the-World processor** tags the “ **CTM** ” in its **models-ofthe-world** with a multi-modal Brainish gist asserting that **CTM** is in the process of choosing <mark>its next move - meaning that it (the</mark> **<mark>CTM</mark>** <mark>) is free to choose its next move. Of course, its decision is deterministic (assuming as we do Newton’s deterministic physics). However, this labeling of</mark> **<mark>CTM</mark>** <mark>as having</mark> **<mark>free will</mark>** <mark>gives</mark> **<mark>CTM</mark>** <mark>its knowledge that its processors may now suggest the next move, and this knowledge is conveyed by a</mark> _<mark>feeling of</mark>_ **<mark>free will</mark>** <mark>. This argument is similar to our argument that</mark> **<mark>CTM</mark>** _<mark>feels</mark>_ <mark>it is conscious.</mark> 

###### **<mark>Q22. Do you have an implementation of the CTM?</mark>** 

**<mark>A</mark>** <mark>. We do not. That said, Jean-Louis Villecroze is working on an implementation as we speak, and Paul Liang is working on developing the multi-modal language, Brainish, in his PhD research on multi-modal machine learning. Our own focus is on understanding the hard problem of consciousness and some essential related features. We are not attempting to provide novel biological predictions, nor AI implementations - as wonderful as those would be - but to provide a simple machine model for consciousness.</mark> 

<mark>We note that it took Alan Turing almost a decade (mostly due to his war work) to go from his theoretical one tape universal machine to his complete circuit specification for the implementation of a universal computer – a description so complete that it included vacuum tube choices, resistor and capacitor values, mercury delay line memories, and even the cost of the computer in pounds. Unfortunately, due to politics, Turing’s Automatic Computing Engine (ACE) never saw the light of day; only a more primitive computer, the Pilot ACE, was constructed.</mark> 

###### **<mark>Q23. Why is there little mention of neural correlates of consciousness, particularly with respect to the phenomenal aspects of consciousness?</mark>** 

**<mark>A1.</mark>** <mark>The</mark> **<mark>CTM</mark>** <mark>is a computational substrate-independent model of consciousness, not a model of human or animal consciousness. (That said, a number of explanations from</mark> **<mark>CTM</mark>** <mark>of phenomenal aspects of consciousness such as blindsight are corroborated at a high level by cognitive neuroscience literature.)</mark> 

**<mark>A2</mark>** <mark>. Even a complete knowledge of the “circuitry” of the brain and a complete knowledge of the neural correlates of consciousness – as wonderful and desirable as it would be to have these - cannot explain how the</mark> _<mark>feeling</mark>_ <mark>of consciousness arises. To understand that feeling, something else is needed. That something is what we are proposing to get a handle on with the</mark> **<mark>CTM</mark>** <mark>.</mark> 

###### **<mark>Q24. Could brain dynamics and competition between attractors be a more neurally plausible explanation for how the brain works?</mark>** 

**A** . Perhaps, but... we’re not looking to model the brain or brain dynamics but to understand consciousness. For this purpose, we use the mathematics that we find most helpful. 

**<mark>Q25. Assuming the brain is a CTM, what are some conditions for a part of the brain to be considered the STM? A.</mark>** <mark>The</mark> **<mark>STM</mark>** <mark>has a very small memory, a relatively small direct input, and an output that goes almost everywhere. In "A Brain Structure Looking for a Function" (Koch, 2014), Christof Koch suggests that the claustrum might fit the bill.</mark> 

36 

<mark>© 2022 Blum & Blum</mark> 

### **About the Authors** of the expanded monograph **(Blum, Blum, & Blum, monograph in preparation)** . 

**Manuel** has been motivated to understand the mind/body problem since he was in second grade when his teacher told his mom she should not expect him to get past high school. As an undergrad at MIT, he spent a year studying Freud and then apprenticed himself to the great anti-Freud<sup>54</sup> neurophysiologist, Dr. Warren S. McCulloch, who became his intellectual mentor. When he told Warren (McCulloch) and Walter (Pitts) that he wanted to study consciousness, he was told in no uncertain terms that he was verboten to do so - and why (there was no fMRI at the time). As a graduate student, he asked and got Marvin Minsky to be his thesis advisor. Manuel is one of the founders of complexity theory, a Turing Award winner, and has mentored many in the field who have chartered new directions ranging from computational learning, cryptography, zero knowledge, interactive proofs, proof checkers, and human computation. He is a Fellow of AAAS1, AAAS2, NAS, NAE. 

**Manuel Blum mblum@cs.cmu.edu** 

**Lenore** has been passionate about mathematics since she was 10. She attributes that to having dropped out of school when she was 9 to wander the world, then hit the ground running when she returned and became fascinated with the Euclidean Algorithm. Her interests turned to non-standard models of mathematics, and of computation. As a graduate student at MIT, she showed how to use saturated model theory to get new results in differential algebra. Later, with Mike Shub and Steve Smale, she developed a foundational theory for computing and complexity over continuous domains such as the real or complex numbers. The theory generalizes the Turing-based theory (for discrete domains) and has been fundamental for computational mathematics. 

Lenore is internationally known for her work in increasing the participation of girls and women in STEM and is proud that CMU has gender parity in its undergraduate CS program. Over the years, she has been active in the mathematics community: as President of the Association for Women in Mathematics, Vice-President of the American Mathematical Society, Chair of the Mathematics Section of the American Association for the Advancement of Science, Deputy Director of the Mathematical Sciences Research Institute, and as Inaugural and current President of the Association for Mathematical Consciousness Science (AMCS). She is a Fellow of AAAS, AMS, AWM. **Lenore Blum lblum@cs.cmu.edu** 

**<mark>Avrim</mark>** <mark>had an earlier start than the elder Blums. He spent his first two years at MIT, in his mom’s office in the Math Department, and in his dad’s office in McCulloch’s lab. In sixth grade, he solved an extra credit math problem by programming his home-made computer to get a feel for the problem, then (once he saw what was going on) stated and proved the desired result. Because he used a computer, he got no credit. Odd, because he was pointing to a novel way (at the time) to solve a math problem. Avrim’s expertise is Machine Learning Theory. He has been an advisor to many of the young leaders in the field.</mark> 

<mark>Avrim is an active member of the computer science community. He has served as Program Chair for the IEEE Symposium on Foundations of Computer Science (FOCS), the Innovations in Theoretical Computer Science Conference (ITCS), and the Conference on Learning Theory (COLT). He has served as Chair of the ACM SIGACT Committee for the Advancement of Theoretical Computer Science and on the SIGACT Executive Committee. He is recipient of the AI Journal Classic Paper Award, the ICML/COLT 10-Year Best Paper Award, a Sloan Fellowship, the NSF National Young Investigator Award, and the Herbert Simon Teaching Award. He is a Fellow of the ACM.</mark> **<mark>Avrim Blum avrim.blum@gmail.com</mark>** 

All three Blums received their PhDs at MIT and spent a cumulative 65 wonderful years on the faculty of the Computer Science Department at CMU. Currently the elder two are emeriti and the younger is Professor and Chief Academic Officer at TTIC (Toyota Technological Institute at Chicago), a PhD-granting computer science research institute focusing on areas of machine learning, algorithms, AI (robotics, natural language, speech, and vision), data science and computational biology, and located on the University of Chicago campus. Manuel Blum is Emeritus Professor of Computer Science at UC Berkeley and CMU. Lenore Blum has been a Distinguished Career Professor of Computer Science at CMU and is currently a Distinguished Professor-in-Residence at UC Berkeley. 

> **54** Where Freud had written _The Future of an Illusion_ (Freud S. , 1927) , McCulloch followed with “The Past of a Delusion” (McCulloch W. S., 1953). 

37 

<mark>© 2022 Blum & Blum</mark> 

## **References** 

- Ajina, S., & Bridge, H. (2018). Blindsight relies on a functional connection between hMT+ and the lateral geniculate nucleus, not the pulvinar. PLoS Biol 16(7): e2005769. https://doi.org/10.1371/journal.pbio.2005769. _PLoS Biol, 16_ (7). 

Al Roumi, F., Marti, S., Wang, L., Amalric, M., & Dehaene, S. (2020, November 20). _Mental compression of spatial sequences in human working memory using numerical and geometrical primitives ._ Retrieved from bioRxiv: https://doi.org/10.1101/2020.01.16.908665 

- Anderson, J. R. (1996). ACT: A simple theory of complex cognition. _American Psychologist, 51(4)_ , 355-365. 

Baars, B. J. (1988). _A Cognitive Theory of Consciousness._ Cambridge: Cambridge University Press. 

- Baars, B. J. (1997). _In the Theater of Consciousness._ New York: Oxford University Press. 

- Baars, B. J. (1997). In the Theater of Consciousness: A rigorous scientific theory of consciousness. _Journal of Consciousness Studies 4, No. 4_ , 292-309. 

- Baars, B. J. (2019). _ON CONSCIOUSNESS: Science & Subjectivity - Updated Works on Global Workspace Theory._ New York: Nautilus Press. 

- Baars, B. J., & Franklin, S. (2007, November). An architectural model of conscious and unconscious brain functions: Global Workspace Theory and IDA. _Neural Networks Special Issue, 20_ (9), 955-961. Retrieved from https://doi.org/10.1016/j.neunet.2007.09.013 

- Baars, B. J., & Franklin, S. (2009). Consciousness is computational: The LIDA model of Global Workspace Theory. _International Journal of Machine Consciousness, 1(1)_ , 23-32. 

- Baddeley, A. D., & Hitch, G. J. (1974). Working memory. In G. A. Bower (Ed.), _The Psychology of Learning and Motivation_ (pp. 47-89). New York: Academic Press. 

- Bayne, T., & Carter, O. (2018, September 19). Dimensions of consciousness and the psychedelic state. _Neuroscience of consciousness,_ . 

Blum, A. (1995, July). Empirical support for winnow and weighted-majority algorithms: Results on a calendar scheduling domain. _Proceedings of the Twelfth International Conference on Machine Learning, pages 64-72, July 1995_ , 64-72. Blum, A. (1997). Empirical support for winnow and weighted-majority algorithms: Results on a calendar scheduling domain. _Machine Learning, 26_ (1), 5-23. 

- Blum, A., & Mansour, Y. (2007). From external to internal regret. _Journal of Machine Learning Research_ , 1307-1324. 

Blum, A., Hopcroft, J., & Kannan, R. (2015). _Foundations of Data Science._ Ithaca. Retrieved from https://www.cs.cornell.edu/jeh/book.pdf 

- Blum, L., & Blum, M. (2022, June). _A Theoretical Computer Science Perspective on Free Will._ Retrieved from arXiv: https://arxiv.org/abs/2206.13942 

- Blum, L., & Blum, M. (2022, May 24). A theory of consciousness from a theoretical computer science perspective: Insights from the Conscious Turing Machine. _PNAS, 119_ (21), https://www.pnas.org/doi/epdf/10.1073/pnas.2115934119. 

- Blum, M., & Blum, L. (2021, March). A Theoretical Computer Science Perspective on Consciousness. _JAIC, 8_ (1), 1-42. https://www.worldscientific.com/doi/epdf/10.1142/S2705078521500028. 

- Blum, M., Blum, L., & Blum, A. (monograph in preparation). _Towards a Conscious AI: A theorectical computer science model of consciousness inspired by cognitive neuroscience._ 

Boswell, J. (1791). _The Life of Samuel Johnson ._ 

- Buckner, R. L., Andrews-Hanna, J. R., & Schacter, D. L. (2008, April 3). The Brain's Default Network: Anatomy, Function, and Relevance to Disease. _1124_ (1), 1-38. https://doi.org/10.1196/annals.1440.011 Volume 1124, Issu. 

Calvey, T., & Howells, F. M. (2018). An introduction to psychedelic neuroscience. _Progress in brain research_ , 1-23. 

Carhart-Harris, R., Muthukumaraswamy, S., Roseman, L., Kaelen, M., Droog, W., Murphy, K., . . . Leech, R. (2016, April). 

Neural correlates of the LSD experience revealed by multimodal neuroimaging Proc. Natl. A. _PNAS, 113_ (17), 4853– 4858. 

Chabris, C., & Simons, D. (1999). _The Invisible Gorilla_ . Retrieved from http://www.theinvisiblegorilla.com/videos.html Chalmers, D. J. (1995). Facing Up to the Problem of Consciousness. _Journal of Consciousness Studies, 2_ (3), 200-219. Chalmers, D. J. (1996). _The Conscious Mind: In Search of a Fundamental Theory._ New York: Oxford University Press. Chella, A., Pipitone, A., Morin, A., & Racy, F. (2020, February). Developing Self-Awareness in Robots via Inner Speech . 

_Frontiers in Robotics and AI, 7_ . Retrieved from https://www.frontiersin.org/article/10.3389/frobt.2020.00016 

Church, A. (1936, April). An Unsolvable Problem of Elementary Number Theory. _American Journal of Mathematics , 58_ (2), 345-363. 

38 

<mark>© 2022 Blum & Blum</mark> 

Clark, A. (2015). Embodied prediction. In T. Metzinger, & J. Windt, _Open Mind._ Frankfurt am Main: MIND Group. Clark, A., & Chalmers, D. (1998, January). The Extended Mind. _Analysis, 58_ (a), 7-19. 

- Cleeremans, A. (2014). Prediction as a computational correlate of consciousness. _International Journal of Anticipatory Computing Systems, 29_ , 3-13. 

- Cook, S. A. (1971). The complexity of theorem-proving procedures. _Proceedings of the third annual ACM Symposium on Theory of Computing_ , (pp. 151-158). 

Corlett, P. R., Canavan, S. V., Nahum, L., Appah, F., & Morgan, P. T. (2014). Dreams, reality and memory: confabulations in lucid dreamers implicate reality-monitoring dysfunction in dream consciousness. Cognitive neuropsychiatry, 19(6), 540–553. https://. _Cognitive neuropsychiatry, 19_ (6), 540–553. 

Crick, F., & Koch, C. (1990). Towards a neurobiological theory of consciousness. _Seminars in Neuroscience 2_ , 263–275. 

Dawson, J. W. (1997). _Logical Dilemmas: The Life and Work of Kurt Gödel._ Wellesley, MA, USA: A. K. Peters. 

Dehaene, S. (2014). _Consciousness and the Brain: Deciphering How the Brain Codes Our Thoughts._ New York: Viking Press. Dehaene, S., & Changeux, J.-P. (2005). Ongoing Spontaneous Activity Controls Access to Consciousness: A Neuronal Model for Inattentional Blindness. _PLoS Biol, 3_ (5). 

Dehaene, S., & Changeux, J.-P. (2011). Experimental and theoretical approaches to conscious processing. _Neuron; 70(2)_ , 200-227. 

Dehaene, S., Changeux, J.-P., & Naccache, L. (2011). The Global Neuronal Workspace Model of Conscious Access: From Neuronal Architectures to Clinical Applications. In S. Dehaene, & Y. (. Christen, _Characterizing Consciousness: From Cognition to the Clinic?. Research and Perspectives in Neurosciences._ Berlin, Heidelberg: Springer-Verlag. 

Dehaene, S., Lau, H., & Kouider, S. (2017, October 27). What is consciousness, and could machines have it? _Science, 358_ (6362), 486-492, DOI: 10.1126/science.aan8871. 

Dennett, D. C. (1978). Why You Can't Make a Computer That Feels Pain. _Synthese Vol. 38, No. 3, Automaton-Theoretical Foundations of Psychology and Biology, Part I_ , 415-456. 

Dennett, D. C. (1991). _Consciousness Explained._ Boston; Toronto; London: Little, Brown and Co. 

Dennett, D. C. (2016). Illusionism as the Obvious Default Theory of Consciousness. _Journal of Consciousness Studies, 23_ (1112), 65-72. 

Dennett, D. C. (2018, July 30). Facing up to the hard question of consciousness. _Philosophical transactions of the Royal_ 

_Society of London. Series B, Biological sciences, 373_ (1755). Retrieved from http://dx.doi.org/10.1098/rstb.2017.0342 

Dennett, D. C. (2019, December). Consciousness, Qualia and the "Hard Problem". (L. Godbout, Interviewer) Retrieved from https://youtu.be/eSaEjLZIDqc, starting time for quote 5:40 

Edmonds, J. (1965). Paths, trees, and flowers. _Can. J. Math., 17_ , 449-467. 

Epstein, R. A. (2008). Parahippocampal and retrosplenial contributions to human spatial navigation. _Trends in cognitive sciences , 12_ (10), 388-396 doi:10.1016/j.tics.2008.07.004. 

- Frankish, K. (2016). Illusionism as a Theory of Consciousness,. _Journal of Consciousness Studies, 23_ ((11-12)), 11-39. 

Freud, S. (1900). _The Interpretation of Dreams_ (Vols. IV–V, Standard Edition). London: Hogarth. 

Freud, S. (1927). _The Future of an Illusion._ 

Freund, Y., Schapire, R. E., Singer, Y., & Warmuth, M. K. (1999). Using and combining predictors that specialize. _Proc. 29th_ 

_Annual ACM Symposium on the Theory of Computing._ 

- Fried, I., Mukamel, R., & Kreiman, G. j. (2011, February 10). Internally Generated Preactivation of Single Neurons in Human Medial Frontal Cortex Predicts Volition. _Neuron, 69_ (3), 548-562. 

- Friston, K. (2003). Learning and inference in the brain. _Neural Netw. doi:10.1016/j.neunet.2003.06.005, 16_ (9), 1325-1352. Friston, K. (2005, April 29). A theory of cortical responses. _Phil. Trans. R. Soc. B doi:10.1098/rstb.2005.1622, 360_ , 815-836. 

Gödel, K. (1931). Uber formal unentscheidbare Satze der Principia Mathematica und verwandter Systeme I. _Monatshefte fur Mathematik und Physik, 38_ , 173-198. 

- Gershman, S., Horvitz, E., & Tenenbaum, J. (2015, July 16). Computational Rationality: A Converging Paradigm for Intelligence in Brains, Minds, and Machines. _Science , 349_ (6245), 273-278. 

- Gholipour, B. (2019, March 21). _Philosophers and neuroscientists join forces to see whether science can solve the mystery of free will._ Retrieved from ScienceMag.org: https://www.sciencemag.org/news/2019/03/philosophers-andneuroscientists-join-forces-see-whether-science-can-solve-mystery-free 

- Goldreich, O. (2010). _P, NP, and NP-Completeness._ Cambridge: Cambridge University Press; 

https://www.wisdom.weizmann.ac.il/~oded/bc-drafts.html. Retrieved from P versus NP problem: https://en.wikipedia.org/wiki/P_versus_NP_problem 

39 

<mark>© 2022 Blum & Blum</mark> 

Goodfellow, I., Bengio, Y., & Courville, A. (2016). _Deep Learning._ Cambridge, MA: MIT Press. 

Graziano, M. S., Guterstam, A., Bio, B., & Wilterson, A. (2020, May-June). Toward a standard model of consciousness: Reconciling the attention schema, global workspace, higher-order thought, and illusionist theories. _Cognitive Neuropsychology, 37_ (3-4), 155-172. Retrieved from doi:10.1080/02643294.2019.1670630 

Graziano, M. S., Guterstam, A., Bio, B., & Wilterson, A. (2020, May-June). Toward a standard model of consciousness: Reconciling the attention schema, global workspace, higher-order thought, and illusionist theories. _Cognitive Neuropsychology, 37_ (3-4), 155-172. Retrieved from doi:10.1080/02643294.2019.1670630 

Haggard, P. (2011, February 11). Decision Time for Free Will6. _Neuron, 69_ (3), 404-406. 

Hebb, D. O. (1949). _The Organization of Behavior._ New York: Wiley & Sons. 

Herlin, B., Leu-Semenescu, S., Chaumereuil, C., & Arnulf, I. (2015, December). Evidence that non-dreamers do dream: a REM sleep behaviour disorder model. _J Sleep Res., 24_ (6), 602-609. 

Hodges, A. (1992). _Alan Turing: The enigma._ Vintage. 

Hohwy, J., & Seth, A. (2020). Predictive processing as a systematic basis for identifying the neural correlates of 

consciousness (preprint). _PsyArXiv Preprints_ (psyarxiv.com/nd82g). 

Horikawa, T., Tamaki, M., Miyawaki, Y., & Kamitani, Y. (2013, May 3). Neural Decoding of Visual Imagery During Sleep. _Science, 340_ (6132), 639-642. 

James, W. (1890). _The Principles of Psychology (2 vols.)._ New York: Henry Holt (Reprinted Bristol: Thoemmes Press, 1999). 

Jensen, M., Yao, R., Street, W., & Simons, D. (2011). Change blindness and inattentional blindness. _WIREs Cogn Sci, 2_ , 529546. 

Karp, R. M. (1972). Reducibility Among Combinatorial Problems. In R. E. Miller, J. W. Thatcher, (eds.), R. E. Miller, & J. W. (eds.) (Eds.), _Complexity of Computer Computations_ (pp. 85- 103). New York: Plenum. 

Kaufman, S. B. (2020, May 26). _On Consciousness: Science and Subjectivity: A Q&A with Bernard Baars_ . Retrieved from https://blogs.scientificamerican.com/beautiful-minds/on-consciousness-science-and-subjectivity-a-q-a-withbernard-baars/ Kleiner, J. (2020). Brain states matter. A reply to the unfolding argument. _Consciousness and Cognition, 85_ . Koch, C. (2014, November). A Brain Structure Looking for a Function" in SA Mind 25, 6, 24-27 (November 2014)],. _SA Mind, 25_ (6), pp. 24-27. 

Koch, C. (2019). _The Feeling of Life Itself: Why Consciousness Is Widespread but Can't Be Computed._ Cambridge: MIT Press. Kringelbach, M., & Berridge, K. C. (2017). The Affective Core of Emotion: Linking Pleasure, Subjective Well-Being, and 

Optimal Metastability in the Brain. _Emot Rev. doi:10.1177/1754073916684558, 9_ (3), 191-199. 

Lavazza, A. (2019, February 26). Why Cognitive Sciences Do Not Prove That Free Will Is an Epiphenomenon. _Front. Psychol._ , https://doi.org/10.3389/fpsyg.2019.00326. 

Lee, T. S., & Mumford, D. (2003). Hierarchical Bayesian inference in the visual cortex. _Journal of the Optical Society of America, Optics, image science and vision, 20_ (7), 1434-1448. 

Levin, L. A. (1973). Universal Sequential Search Problems. _Probl. Peredachi Inf., 9_ (3), 115-116. 

Levine, J. (1983). Materialism and Qualia: The Explanatory Gap. _Pacific Philosophical Quarterly, 64_ , 354–361. 

Liang, P. P. (2022, May 3). _Brainish: Formalizing A Multimodal Language for Intelligence and Consciousness._ Retrieved May 8, 2022, from arXiv: https://arxiv.org/abs/2205.00001 

Libet, B. (1985). Unconscious cerebral initiative and the role of conscious will in voluntary action. _Behavioral and Brain Sciences, 8_ (4), 529-539. 

Lieberman, M. D. (2013). _Social: Why our brains are wired to connect._ New York, NY: Crown. 

Liljenström, H. (2021, May 28). Consciousness, decision making, and volition: freedom beyond chance and necessity. _Theory Biosci._ , https://doi.org/10.1007/s12064-021-00346-6. 

Lucretius, & Ferguson Smith (translator), M. (1969). _On the Nature of Things._ Hackett Publishers. 

Luo, H., & Schapire, R. E. (2015). Achieving all with no parameters: Adanormal-hedge. _Conference on Learning Theory_ , (pp. 1286-1304). 

Maoz, U., Yaffe, G., Koch, C., & Mudrik, L. (2019, October 23). Neural precursors of decisions that matter-an ERP study of deliberate and arbitrary choice. _eLife, 8_ (doi:10.7554/eLife.39787). 

Mashour, G. A., Roelfsema, P., Changeux, J.-P., & Dehaene, S. C. (2020). Conscious Processing and the Global Neuronal Workspace Hypothesis. _Neuron, 195_ (5), 776-798. 

McCulloch, W. S. (1953, October). The Past of a Delusion. The Chicago Literacy Club. 

McCulloch, W. S., & Pitts, W. (1943). A logical calculus of the ideas immanent in nervous activity. _A logical calculus of the ideas immanent in nervous activity, 5_ , 115-133. 

40 

<mark>© 2022 Blum & Blum</mark> 

- Melloni, L., Mudrik, L., Pitts, M., & Koch, C. \. (2021, May 28). Making the hard problem of consciousness easier Lucia Melloni1,2, Liad Mudrik3, Michael Pitts4, Christof Koch5,6 See all authors and affiliations Science 28 May 2021: Vol. 372, Issue 6545, pp. 911-912 DOI: 10.1126/science.abj3259. _Science 28 May 2021: Vol. 372, Issue 6545, pp. 911-912 DOI: 10.1126/science.abj3259, 372_ (6545), 911-912. 

- Merker, B. (2007). Consciousness without a cerebral cortex: a challenge for neuroscience and medicine. _Behav. Brain Sci. 30_ , 63-81. 

- Metzinger, T. (2004). The subjectivity of subjective experience: A representationalist analysis of the first-person perspective. _Networks, 3-4_ , 33-64. 

- Miller, G. A. (1956). The Magical Number Seven, Plus or Minus Two: Some Limits on our Capacity for Processing Information. _Psychological Review, 63_ , 81-97. 

- Millière, R., Carhart-Harris, R. L., Roseman, L., Trautwein, F.-M., & Berkovich-Ohana, A. T.-C. (2018). Psychedelics, Meditation, and Self-Consciousness. _Frontiers in Psychology , 9_ . 

- Mumford, D. (1991). On the computational architecture of the neocortex. _Biological Cybernetics, 65_ , 135-145. 

- Mumford, D. (2019). _Thoughts on Consciousness._ Retrieved from 

http://www.dam.brown.edu/people/mumford/beyond/papers/2019--Thoughts%20on%20ConsciousnessB.pdf 

Nagel, T. (1974). What Is It Like To Be a Bat? _Philosophical Review, 83_ , 435–450. 

- Newell, A. (1990). _Unified Theories of Cognition._ Cambridge: Harvard University Press. 

- Rathi, N. (2021). _Explaining the Process of Meditation via the Blum Model of Conscious Turing Machine._ Indian Institute fo Science, Computer Sciemce and Automation, Bangalore. 

- Reardon, S. (2019, October 16). _Outlandish’ competition seeks the brain’s source of consciousness._ Retrieved from sciencemag.org: doi:10.1126/science.aaz8800 

- Reddy, D. R. (1976, April). Speech Rcogniton by Machine: A Review. _Proceedings of the IEEE_ , 501-531. Retrieved from http://www.rr.cs.cmu.edu/sr.pdf 

- Rensink, R. A., O’Regan, J. K., & Clark, J. J. (1997). To See or not to See: The Need for Attention to Perceive Changes in Scenes. _Psychological Science, 8_ (5), 368-373. 

- Rosen, C., McCarthy-Jones, S., Chase, K. A., Humpston, C., Melbourne, J. K., Kling, L., & Sharma, R. P. (2018, June). The tangled roots of inner speech, voices and delusions. _Psychiatry Res._ , 281-289. 

- Scarpelli, S., Bartolacci, C., D'Atri, A., Gorgoni, M., & De Gennaro, L. (2019, March). he Functional Role of Dreaming in Emotional Processes. . _Frontiers in psychology, 10_ . 

- Schurger, A., Sitt, J. D., & Dehaene, S. (2012, October 16). An accumulator model for spontaneous neural activity prior to self-initiated movement. _PNAS, 109_ (42), E2904-E2913. 

- Seth, A. K. (2015). The Cybernetic Bayesian Brain - From Interoceptive Inference to Sensorimotor Contingencies. In T. T. Metzinger, & J. M. Windt, _Open MIND._ Frankfurt am Main: MIND Group. doi: 10.15502/9783958570108 23 | 24. 

- Simon, H. A. (1969). _The Sciences of the Artificial._ Cambridge, MA, USA: MIT Press. 

- Sipser, M. (2013). _Introduction to the Theory of Computation, 3rd edition._ Boston: Cengage Learning. 

- Slobodchikoff, C. N. (2012). _Chasing Doctor Dolittle: Learning the Language of Animals._ New York: St. Martin's Press. 

- Smith, K. (2008). Brain makes decisions before you even know it. . _Nature_ , https://doi.org/10.1038/news.2008.751. 

- Striemer, C. L., Chapman, C. S., & Goodale, M. A. (2009, September 15). ’Real-time’ Obstacle Avoidance in the Absence of Primary Visual Cortex. _Proc Natl Acad Sci U S A_ . 

_Test Your Awareness : Whodunnit?_ (2008, November 3). Retrieved from YouTube: 

https://www.youtube.com/watch?v=ubNF9QNEQLA&list=PLr4EeJcghrfSnnBO8YFu0qnz4IrpQEUaZ&index=1 

Tononi, G. (2004). An information integration theory of consciousness. _BMC Neuroscience 5_ , 42-72. 

- Tononi, G., & Koch, C. (2015). Consciousness: here, there and everywhere? _Philosophical Transactions of the Royal Society of London B: Biological Sciences, 370 (1668)_ . 

- Turing, A. M. (1937). On Computable Numbers, with an Application to the Entscheidungsproblem. _Proceedings of the London Mathematical Society, 2_ , 230-265. 

- Turing, A. M. (1945). _Proposal for development in the Mathematics Division of an Automatic Computing Engine (ACE). ._ Report E.882, Executive Committee, NPL, Mathematics. 

- Valiant, L. (2013). _Probably Approximately Correct._ New York: Basic Books Perseus Group. 

VanRullen, R., & Kanai, R. (2021, May 14). Deep learning and the Global Workspace Theory. _Trends in Neurosciences_ . Villecroze, J.-L. (2019, June 16). _An Introduction to Conscious Turing Machines with fizz_ . Retrieved from 

https://f1zz.org/downloads/ctm.pdf. 

Villecroze, J.-L. (n.d.). Personal Communication. 

41 

<mark>© 2022 Blum & Blum</mark> 

von Neumann, J. (1951). Various Techniques Used in Connection with Random Digits. _Monte Carlo Method. 12_ , pp. 48-50. Washington, DC: United States Government Printing Office. 

Vyazovskiy, V., & Delogu, A. (2014, June). NREM and REM Sleep: Complementary Roles in Recovery after Wakefulness. _Neuroscientist, 20_ (3), 203-219. 

Wikipedia. (2022). _History of artificial neural networks_ . Retrieved March 2022, from 

https://en.wikipedia.org/wiki/History_of_artificial_neural_networks 

Yao, A. C.-C. (1982). Theory and applications of trapdoor functions. _Proceedings of the 23rd IEEE Symposium on Foundations of Computer Science._ 

Yao, A. C.-C. (2003, January). Classical physics and the Church--Turing Thesis . _Journal of the ACM, 50_ (1), 100-105. Zadra, A., & Stickgold, R. (2021). _When Brains Dream Exploring the Science and Mystery of Sleep._ New York: W. W. Norton. 

42 

<mark>© 2022 Blum & Blum</mark> 

