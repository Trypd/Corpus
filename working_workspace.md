DOES THE WORKSPACE DO THE WORK? A CAUSAL PROTOCOL FOR VERIFYING GLOBAL-WORKSPACE COMPUTATION IN A LANGUAGE MODEL 

**Diaoxuan (Nora) He** University of Debrecen 

## **Linqian Wu**<sup>_∗_</sup> 

University of Waterloo Perimeter Institute for Theoretical Physics lwu1@perimeterinstitute.ca 

# ABSTRACT 

Global Workspace Theory (GWT), a leading theory of consciousness, holds that information becomes conscious when it is broadcast to specialized processes that use it. Building a workspace into a network does not reveal what the trained network computes with it: a module that reports an answer may have combined a broadcast message with its own knowledge, or merely forwarded an answer computed elsewhere, and task accuracy and ablation cannot tell these apart. We introduce a causal protocol that identifies who computes when modules communicate. Its central test transplants a message from another input, chosen so that ignoring, relaying and recombining it predict three different answers. On networks built to relay or to recombine, the test assigns the right computation in every case. Among trained workspace models it finds all three outcomes: one leaves its broadcast nearly unused, and of two models that differ only in their training data, one relays and the other recombines. In AFGW, a language model whose modules communicate only through a learned workspace, a transplanted message yields the answer that recombination predicts in 97% of cases, and its content acts by redirecting what the receiver retrieves from its own memory. The tests carry over to other communication designs and to a known interface of a pretrained Transformer, turning GWT’s central claim into a testable property of trained models. 

# 1 INTRODUCTION 

When the modules of a network communicate, which of them does the computing? The question sits at the heart of Global Workspace Theory (GWT; Baars, 1988; Dehaene et al., 1998; Dehaene and Changeux, 2011; Mashour et al., 2020), a leading scientific theory of consciousness. GWT holds that information becomes consciously accessible when it enters a limited-capacity workspace and is broadcast to specialized processes that _use_ it (Block, 1995). On this view, what makes information conscious is not where it is stored but whether other processes can access and use it, so the theory’s central claim is a claim about use. Indicator-based assessments check models for workspace properties (Butlin et al., 2023; Chalmers, 2023), interpretability work reports workspace-like representations in pretrained language models (Gurnee et al., 2026), and networks with trained workspaces serve as experimental substrates for the theory (Goyal et al., 2022; Albantakis, 2025). All three raise one question: does a system that has a workspace perform the computation the theory assigns to it? 

This is rarely tested, and task accuracy and ablation cannot test it. Consider two modules that exchange messages (Figure 1, top). The source knows who holds each object, and the receiver knows where each person is. Asked “Where is the football?”, the network answers correctly, and it fails when the channel is cut. These facts fit two opposite computations. The source may send the holder’s name, which the receiver looks up in its own memory. This is _recombination_ , the computation GWT describes. Or the message may already carry the final answer, which the receiver merely forwards. This is _relay_ . Ablation shows only that information flows through the channel. Swapping in a message from another input, the standard patch, does not settle the matter either when, as is 

> _∗_ Corresponding author. 

1 



<!-- Start of picture text -->
“Where is the<br>Normal run no intervention After the transplant message replaced<br>football?”<br>donor’s<br>Relay<br>source sends Source room Receiver room Source kitchen Receiver kitchen<br>the answer<br>input Jeff holds , in the room donor Bill holds , in the kitchen<br>Recombination receiver looks the Source Jeff Receiver room Source Bill Receiver hospital<br>content up inits own memory Jeff room Jeff room hybrid<br>its memory its memory<br>Bill hospital Bill hospital<br>Both predict  room . Accuracy cannot separate them. Relay predicts  kitchen , recombination  hospital .<br>Trained systems channel cut accuracy outputs after the transplant<br>Relay reference 4% 100% donor Y in 100%<br>Recombination reference 26% 100% hybrid Z in 100%<br>Single-reader workspace 98.5% 100% recipient X in 100%<br>AFGW trained to relay 10% 99.8% donor Y in 99.8%<br>Its control 25% 100% hybrid Z in 100%<br>AFGW 24% 98% hybrid Z in 97.2%<br>Three verdicts: ignored (X), relayed (Y), recombined (Z). hybrid Z donor Y recipient X other<br><!-- End of picture text -->

Figure 1: **One swapped message separates relay from recombination, which accuracy and ablation cannot.** Top: the same question answered by relay and by recombination, before and after the donor’s message is swapped in. Bottom: accuracy with the channel intact and cut, and the outputs after the transplant, for trained reference systems of each kind, a single-reader workspace model that ignores its broadcast, an AFGW model trained to relay with its control, and the four main AFGW models. _X_ , _Y_ and _Z_ are the answers that ignoring, relaying and recombining the message predict. 

usual, the forwarded and the recombined answer are the same string. We call the distance between building a channel and knowing what a trained network computes with it the _verification gap_ . 

We close this gap with a causal protocol that identifies how communicating modules divide computational work. Its central test chooses the swapped-in message so that the candidate computations predict different answers. In the recipient input, Jeff holds the football and is in the room, while Bill is in the hospital. In the donor input, Bill holds the football and is in the kitchen. After the donor’s message is transplanted, ignoring it predicts _room_ , relaying the donor’s answer predicts _kitchen_ , and combining the message with the receiver’s own memory predicts _hospital_ . We call this third answer the _hybrid answer_ . Three further tests ask whether the model depends on the channel, how the content acts inside the receiver, and whether one message serves many receivers (Figure 3). The protocol builds on established interventions (Zhang and Nanda, 2024; Geiger et al., 2024; Wang et al., 2023; Variengien and Winsor, 2025; Prakash et al., 2026) and adds three things: a design that gives each competing account of communication its own prediction, a calibration on systems whose computation is known, and a test of how communicated content is consumed. We make three contributions. 

- **A calibrated protocol that identifies who computes.** Each of its four tests pairs an intervention with the alternative it rules out (Section 3, Table 2). On reference systems built to relay or to recombine, it assigns the right computation in every one of 4,096 cases. On trained workspace models it returns all three verdicts: a single-reader model ignores its broadcast, a second model relays and a third recombines. The last two differ only in their training data, and accuracy, ablation and a standard patch give the same result for both. 

- **A verified mechanism in a learned workspace.** AFGW is a 6.9M-parameter language model whose modules exchange information only through a learned workspace, with nothing supervised except answer tokens. In four models that answer 98% of held-out composition questions, one transplanted message yields the hybrid answer in 97% of cases, against 0.4% without intervention. The content acts by redirecting retrieval: restoring only the receiver’s memory queries undoes the transplant in 2,047 of 2,048 cases, and installing only the queries the transplant induces reproduces it in 2,047 (Section 5). 

2 

- **Evidence that the tests travel.** These results hold in worlds twice as large, across communication and memory-reading designs, and at a known interface of a pretrained Transformer. When a second route makes the workspace replaceable, zero-ablation calls it nearly unnecessary, yet the transplant still detects its use (Section 5.6, Figure 6). 

The results serve two fields. For the science of consciousness, they turn GWT’s central functional claim into a property that can be measured, and refuted, in trained systems. For interpretability, they supply a test of who computes wherever modules, experts, retrievers or agents pass messages, and a model organism with exact counterfactual ground truth on which such methods can be calibrated. 

# 2 AFGW: A MODEL ORGANISM BUILT FOR VERIFICATION 

In a large pretrained model, an intervention on a candidate workspace leaves other pathways open. We therefore first apply the protocol to a model organism (Elhage et al., 2022; Nanda et al., 2023) in which every route can be enumerated. AFGW (Access-First Global Workspace) is built around access, the availability of broadcast content to other modules. It builds in three commitments of GWT, specialized processors, competition for limited shared access and global broadcast, and leaves the fourth, use of that content by receivers, to the protocol (Figure 2; Table 6 in Appendix C). 



<!-- Start of picture text -->
receiver Eo  ( o ∈ {1, 2}): final state and lexical read only<br>“Where is football?” Question + prefix E 1 h 1 E 2 h 2<br>binding reader location reader<br>obj.→person person→location<br>Encoder<br>Vocabulary head<br>g ,  ut ,  h 4 o ,  ℓ o<br>public  ut ,  g Global workspace → next token / EOS<br>to every moduleand the head b r +1  = ∑ e π r e  pr e × no direct path from the<br>packet  pe ∈ ℝ 640 π r  (+NULL) workspace to the output<br>c ℓ e1 ℓ e2<br>competitive write 0 1 2 3 ∅<br>global broadcast<br>×4 rounds per token; h 0 E 0 E 3 h 3<br>states reset every token control control<br>no memory no memory<br><!-- End of picture text -->

_specialized processors compete for one limited-capacity workspace, whose content is broadcast to all_ 

Figure 2: **AFGW computes each generated token in four rounds.** In each round, every module writes a packet. The packets compete with a NULL option, and the pooled message is broadcast to all modules before their next read. A packet holds a control block _c_ and its lexical reads _ℓ_ . 

**Task.** Each input describes a small world of four objects, four people, and four locations through two kinds of fact records. Binding records map objects to people (“The holder of football is Jeff.”). Location records map people to locations (“Jeff is in the room.”). Local questions query one relation. Composition questions need both: “Where is the football?” requires the holder of the football and then that person’s location. Reverse questions map a location back to an object. 

**Modules.** AFGW has four recurrent modules. The binding reader _E_ 1 reads only binding records, the location reader _E_ 2 reads only location records, and _E_ 0 and _E_ 3 have no memory and only compete for the workspace. Records are encoded independently, so composition requires information to cross between modules. The question type determines the answering module, the _receiver o_ ( _E_ 2 for “Where is the football?”). The other fact reader, which holds the fact the receiver lacks ( _E_ 1 here), is the _source_ . 

**Rounds.** Each generated token is computed in four rounds, _r_ = 0 _, . . . ,_ 3, starting from zero private states _he_ and an empty workspace. In each round, a fact-reading module _e_ queries its own memory _Be_ . The queries depend on its private state, on features that every module sees ( _g_ of the question, _ut_ of the question and the answer so far), and on the current broadcast _b_<sup>_r_</sup> : 



<!-- Start of picture text -->
qe r =  Qe ( hr e , br, ut, g ) , ℓ r e = Read( q e r, Be ) . (1)<br><!-- End of picture text -->

3 

The read returns a contextual summary of the selected records and the _lexical read ℓ_<sup>_r_</sup> _e_<sup>, a weighted</sup> sum of token embeddings that the output head can emit as words. The module updates its state from the contextual summary and the broadcast with a gated recurrent unit (Cho et al., 2014) and writes a packet _p_<sup>_r_</sup> _e_<sup>, a control block computed from its reads plus the lexical reads themselves, which we call</sup> write _r_ . The packets compete for the workspace, and the broadcast is their weighted mixture 



<!-- Start of picture text -->
b r +1 = � e π e rpr e , (2)<br><!-- End of picture text -->

where _π_<sup>_r_</sup> is a learned softmax over the four modules and an empty NULL option. Every module receives the same broadcast, and it enters every reader’s query in the next round. Write _r_ is thus read in round _r_ + 1: write 2 enters the broadcast _b_<sup>3</sup> and shapes the receiver’s round-3 read, its last before it answers. One module’s knowledge can therefore change what another module retrieves next. All states reset at every token, and the last round’s packet is never read, a built-in negative control. 

**Output and identifiability.** The vocabulary head sees only _ut_ and _g_ , the receiver’s final state _ho_<sup>4</sup> (its state after the four rounds), and the receiver’s final lexical read. It has no direct input from the workspace, so broadcast content can matter only through what a receiver does with it. Without this boundary and the split memory, a trained model can bypass its broadcast (Section 5.5). Decoding is greedy and ends with an end-of-sequence token (EOS). Everything except memory access and the choice of answering module is learned from final-answer tokens (Appendix C). Two further properties make the tests exact. The workspace is the only route between modules, so switching it off has a provable information bound (Proposition 1). And the broadcast reaches a receiver by two routes, through its memory queries and directly through its private state, so which route carries the content is left to learning. 

# 3 THE PROTOCOL: FROM PRESENCE TO USE 

Building a broadcast channel establishes only that it is present. The protocol asks four further questions in order, each answered by one intervention that rules out the alternative left open by the previous one (Figure 3, Table 2). We call the four tests rungs: rung 2 is the _content test_ , and the two interventions of rung 3 are the _read tests_ . Table 1 defines the terms on a running example. 

### **1 Dependence** 

### **2 Content use** 

### **3 Mechanism** 

### **4 Breadth** 



<!-- Start of picture text -->
Is the channel needed? Forwarded, or recombined? How does the content act? One packet, many readers?<br>Source Source Source Source<br>packet from<br>Jeff Bill Bill packet kept one packet Bill<br>a donor input<br>workspace workspace workspace workspace<br>set to zero query replaced<br>Receiver memory Receiver memory Receiver memory place color access<br>prediction answer packet query answer place Bill’s place<br>composition accuracy drops recipient  X room Bill Jeff room color Bill’s color<br>donor  Y kitchen<br>local accuracy changes little recombination  Z hospital Jeff Bill hospital access Bill’s access<br><!-- End of picture text -->

Figure 3: **Four tests, from dependence to breadth.** The same schematic locates each intervention: zeroing every received broadcast, replacing the source’s packet with its packet from a donor input, restoring or installing the receiver’s queries, and delivering one packet to three receivers (Table 2). 

## 3.1 RUNG 1: IS THE CHANNEL NEEDED? 

The first test switches the workspace off and compares composition questions, which need both memories, with local questions, which need one. 

**Definition 1** (OFF) **.** _OFF sets to zero every broadcast b_<sup>_r_</sup> _received by every module, in every round r_ = 1 _,_ 2 _,_ 3 _(b_<sup>0</sup> _is already zero) and at every generated token including EOS. Memories, reads, state updates, packet writes, routing, and the output head are unchanged._ 

4 

Table 1: Terms used throughout, illustrated with the running example (“Where is the football?”). 

|Term|Meaning|In the example|
|---|---|---|
|recipient, donor|the input on which the model is run and intervened on, and the input from which<br>a packet is taken|Jeff holds the football. Bill does.|
|receiver, source|the module that answers the question, and the other fact reader, which holds the<br>fact the receiver lacks|_E_2 (locations),_E_1 (bindings)|
|_X_,_Y_,_Z_<br>native, transplant|the correct answers in the recipient world, the donor world, and the hybrid world,<br>which takes the source’s facts from the donor and the receiver’s facts from the<br>recipient (the primary evaluation sets use only cases where all three differ)<br>a run with no intervention, and the same run with a packet of the source replaced<br>by its packet from the donor’s native run (write 2 unless stated)|room, kitchen, hospital. The hybrid<br>world has the donor’s bindings and<br>the recipient’s locations.<br>answers room. _E_1’s packet names<br>Bill.|
|relay, recombination|the receiver passes on the donor’s answer (_Y_), or it combines the transplanted<br>content with its own memory (_Z_)|kitchen, hospital|



**Proposition 1** (OFF information bound) **.** _Under OFF, the receiver’s complete generated answer equals Fθ_ ( _Q, Bo_ ) _, a deterministic function of the question Q and the records Bo in the receiver’s own memory. Inputs that agree on Q and Bo therefore receive the same answer, and OFF accuracy is at most that of the best predictor that sees only_ ( _Q, Bo_ ) _, the memory-only ceiling._ 

The proposition holds because decoding is deterministic, records are encoded independently, and the workspace is the only input that crosses between modules (proof in Appendix F.1). It bounds what the receiver’s memory alone can support, and how far a trained model falls below this bound is measured in Section 5.1. Rung 2 then asks _what_ flows through the channel. 

## 3.2 RUNG 2: IS THE CONTENT USED, OR ONLY RELAYED? 

The second test keeps the channel and changes its content. We run the model on the recipient input and replace one packet of the source, its write-2 packet on the first token of the answer, with the packet the same module wrote on the donor input. Everything else evolves freely, including the competition for the workspace. The candidate computations now predict different outputs. Ignoring the transplant predicts room ( _X_ ). Relaying the donor’s answer predicts kitchen ( _Y_ ), the outcome that models trained to relay produce (Section 5.5). Combining the transplanted content (Bill) with the receiver’s own location memory predicts hospital ( _Z_ ). In a standard two-value patch, _Y_ and _Z_ coincide, and an output that follows the donor cannot separate computing from relaying. Following Variengien and Winsor (2025), Prakash et al. (2026), and Gur-Arieh et al. (2026), we therefore evaluate only three-value cases, in which _X_ , _Y_ , and _Z_ are pairwise distinct. They are selected symbolically from the worlds and never from model outputs. Transplanted packets are the donor’s own activations, so no correct answer is ever inserted. Controls replace the packet with itself and transplant at the never-read write 3 (Appendix F). 

**Calibration: the test reports relay when relay is the computation.** We built two small reference networks, separate from AFGW, that fix where the computation happens and trained each with two seeds (Appendix I.6). In the relay design, the receiver’s decoder sees only the source’s packet, so the source must compute the answer. In the recombination design, the source sends the intermediate person and the receiver reads its own memory. All four models answer every held-out composition question, and all depend on their channel. The transplant separates them completely: the relay models give the donor’s answer _Y_ and the recombination models the hybrid answer _Z_ , in all 1,024 cases of every model (Figure 1, bottom). 

## 3.3 RUNGS 3 AND 4: HOW DOES THE CONTENT ACT, AND FOR HOW MANY RECEIVERS? 

Content use leaves open how the content acts. Our hypothesis is that it changes what the receiver retrieves from its own memory: the broadcast redirects the location reader’s query from Jeff’s record to Bill’s. The transplant enters the computation only through the broadcast _b_<sup>3</sup> , which reaches the output either through the receiver’s round-3 queries and the records they retrieve (route a) or directly through the receiver’s final state (route b). 

Two complementary interventions on the receiver’s queries test route (a). _Restoration_ keeps the transplant but restores the receiver’s round-3 queries to those of its native run. This closes route (a) and leaves route (b) open, so if the native output returns, redirected retrieval is necessary. _Installation_ (the query-only transplant) keeps the native broadcast but installs the round-3 queries that the transplant 

5 

induced. If it reproduces the transplant’s output, redirected retrieval is sufficient. With the native and transplant runs, these form a 2 _×_ 2 design over broadcast and queries (Figure 5a, Appendix H.3). Rung 4 applies rungs 2 and 3 to a variant in which one source packet reaches three receivers with different knowledge, as a global broadcast should. 

Table 2: What each rung changes and leaves alone, its prediction, and the alternative ruled out. Values after an intervention are recomputed. “Write 2” and “round 3” are on the first answer token. 

|Rung|Changes|Not intervened on|Prediction tested|Rules out|
|---|---|---|---|---|
|1 Dependence|every received broadcast set to zero<br>(OFF)|memories, reads,<br>updates, output head|composition accuracy falls, local<br>accuracy stays|an ignored channel|
|2 Content use|the source’s write-2 packet replaced<br>by its packet from the donor input|everything else (later<br>steps evolve freely)|_X_ if the packet is ignored,_Y_ if<br>relayed,_Z_ if the receiver recombines|relay of the donor’s<br>answer|
|3 Mechanism|the receiver’s round-3 queries:<br>native ones restored, or induced ones<br>installed alone|broadcast, private<br>state, memories,<br>output head|restoration gives the native output,<br>installation alone the transplant’s<br>output|an output change<br>through the receiver’s<br>state alone<br>i|
|4 Breadth|one source packet read by three<br>receivers (separate variant)|each receiver’s own<br>memory|each receiver gives its own_Z_, and<br>rung 3 holds per receiver|use confined to one<br>receiver|



# 4 EXPERIMENTAL SETUP 

**Data and training.** A family fixes four objects, people and locations, and its 432 questions cross binding and location permutations, record orders, six question types (four local and two composition), and queried entities. Each model trains in stages, first on local questions and then on a mix of local and composition questions (Appendix D). 

**Models.** We generated two corpora, A and B, each with 32 training families and 16 held-out evaluation families, and trained two initializations on each. We call these four the _main models_ . Their evaluation panels (a panel is a fixed evaluation set), intervention site (write 2 and read 3 on the first answer token) and metrics were fixed before the models were evaluated (Appendix I.1). Four confirmation models, trained on 8 families per corpus under a plan fixed before training, give the same verdicts (Appendix E). Table 3 lists the systems we study. 

Table 3: Systems in the main text, grouped by the question they answer.<sup>_∗_</sup> Trained on 8 families per corpus. 

|System|_n_|Differs from the main models in|Figure|App.|
|---|---|---|---|---|
|_How broadcast content is used (Sections 5.1–_|_5.4)_||||
|Main AFGW models|4|—|1, 4, 5, 6b|I.1|
|No direct lexical read<br>|4|the output head|6b|I.2|
|Three receivers<sup>_∗_</sup>|2|one source and three receivers|4c, 6b|G, I.3|
|_Who computes (Sections 3.2 and 5.5)_<br>||i|||
|Relay and recombination references<sup>_∗_</sup>|2+2|small networks built to fix who computes|1|I.6|
|One module reads both memories|4+4|memory access of the source or the receiver|—|I.4|
|Relay-trained models and their control|5+1|memory access, output head, training data|1|I.4|
|Single-reader workspace|2|one module reads all records; a second task|1|I.5|
|_Whether the tests travel (Section 5.6)_|||||
|Dual-route<sup>_∗_</sup>|2|a learned second route between the readers|6a|I.7|
|Eight-entity worlds|4|evaluation only, no retraining<br>i|6b|I.8|
|Uniform routing|4|routing weights fixed at1_/_5|6b|I.4|
|Point-to-point, slot, order-invariant reader<sup>_∗_</sup>|2 each|the communication design or the reader|6b|I.9|
|Qwen2.5-1.5B-Instruct|1|a pretrained Transformer|6b|I.10|



**Panels and metrics.** The primary panel has 512 symbolically selected three-value cases per model. All metrics use the full panel, including cases the model answers wrongly without intervention, and require exact match of the complete answer and EOS. The hybrid rate is the fraction of outputs equal to _Z_ . A second panel of new worlds repeats the tests (Appendix I.1). 

# 5 RESULTS 

- 5.1 RUNG 1 (DEPENDENCE): THE TRAINED MODEL DEPENDS ON ITS WORKSPACE 

The four main models answer 98% of held-out composition questions (2,006 of 2,048) and 99% of local questions. Switching the workspace off removes 69–78 points of composition accuracy and at 

6 



<!-- Start of picture text -->
a Workspace on and off b Outputs, native and transplant c Three receivers<br>memory-only reference: 46.5–52.9% hybrid Z donor Y recipient X other place<br>100% 0.4% Source color<br>0 to  − 2.3 pp native one packet access<br>Z rate of each model<br>all three give hybrid Z<br>50<br>transplant 97.2% 3.1% 84.0%<br>− 69 to  − 78 pp<br>0 50 100%<br>0 0 50 100%<br>on off on off 1,024 episodes, dots are seeds<br>composition local After the transplant: donor Y 1.0%, recipient X 0.7% joint donor copies: 0/1,024<br><!-- End of picture text -->

Figure 4: **Communication supports receiver-specific computation.** (a) Accuracy with the workspace on and off for the four main models (512 questions per model and task). The band is the expected score of the best memory-only predictor for the two corpora. (b) Output categories on the 2,048 primary cases, natively and after the transplant. (c) Three receivers: rate at which all three give their hybrid answers jointly, natively and after one write-2 packet (1,024 episodes). 

most 2.3 points of local accuracy (Figure 4a). The deficit is larger than the architecture requires. With the workspace off, the best predictor that uses the receiver’s memory alone still answers 46–53% of these questions (Proposition 1; band in Figure 4a), and the models answer 21–27%. How strongly a model comes to depend on its workspace is therefore learned (Appendix F.1). 

## 5.2 RUNG 2 (CONTENT USE): RECEIVERS COMPUTE WITH BROADCAST CONTENT 

One transplanted packet yields the hybrid answer _Z_ in 97.2% of cases (1,990 of 2,048), against 0.4% without the transplant. The donor’s answer _Y_ accounts for 1.0% of outputs and the original answer _X_ for 0.7% (Figure 4b), so the receiver computes with the transplanted content. Scoring relay against the donor’s actual output gives the same verdict (Appendix I.1). 

## 5.3 RUNG 3 (MECHANISM): CONTENT ACTS BY REDIRECTING THE RECEIVER’S RETRIEVAL 

The broadcast acts as a key: it tells the receiver whose record to retrieve (Figure 5a). **Redirected retrieval is necessary.** With the transplanted packet still in place, restoring only the receiver’s round-3 queries recovers the complete native output in 2,047 of 2,048 cases, while the direct route into the receiver’s state stays open. **Redirected retrieval is sufficient.** With the native broadcast in place, installing only the transplant-induced queries reproduces the transplant’s complete output in 2,047 of 2,048 cases. Both read tests hold in 2,013 of the 2,015 cases the transplant changes. The effect is specific to the final read: random query changes of the same size leave 93–97% of it in place, and with all three source packets transplanted, restoring the round-2 queries instead undoes none of the changes. The same holds on a second panel and on chains never seen in training (Appendix I.1). 

**The queries name the person to look up.** Under the transplant, the receiver’s final read shifts from Jeff’s record to Bill’s (read mass, the weight a read places on a record, rises on the record needed for _Z_ from 0.01 to 0.52–0.63; Figure 5b), and restoration shifts it back. When a second donor gives the football to a third person, Cara, installing only the queries its packet induces yields Cara’s hybrid answer in 572 of 586 cases, against 2 natively (Figure 5c). 

**Retrieval persists without the direct lexical read.** AFGW’s output head reads the receiver’s final lexical read directly, which could favor retrieval. Four matched models without this direct read compose equally well, and the read tests over reads 1–3 hold in 98.8–100% of the outputs that a three-packet transplant changes (Figure 6b, Appendix I.2). 

## 5.4 RUNG 4 (BREADTH): ONE BROADCAST PACKET SERVES THREE RECEIVERS 

We trained a variant (two seeds) in which one source that knows who holds what feeds three receivers that know people’s locations, colors and access rights, so one source packet implies a different hybrid answer at each receiver (Appendix G). Its workspace is computed once per input and read by all three. On a panel from four new families, the source’s write-2 packet alone makes all three receivers give 

7 



<!-- Start of picture text -->
a The output follows the receiver’s queries b Where the final read lands<br>receiver’s queries native record hybrid record<br>native transplant-induced 0.8<br>Native Installation<br>0.6<br>native Z = 0.4% (9) Z = 97.2% (1,990)<br>0.4<br>same in 2,047/2,048 same in 2,047/2,048<br>0.2<br>trans- Restoration Full transplant<br>planted Z = 0.4% (9) Z = 97.2% (1,990) 0 Native Installation<br>Restoration Full transplant<br>Z: hybrid rate, counts of 2,048 per cell.<br>native queries transplant-induced queries<br>Both equalities hold in 2,013/2,015 changed cases.<br>hybrid answer for the third person<br>c Queries select which local fact is used<br>native 2/586, 0.3%<br>queries for Cara Cara’s record hybrid answer installation 572/586, 97.6%<br>receiver memory fixed Same output as the full transplant: 586/586<br>read mass<br>broadcast<br><!-- End of picture text -->

Figure 5: **The receiver’s queries recover and reproduce the transplant’s effect.** (a) Hybrid rates in the 2 _×_ 2 design over broadcast and queries (2,048 cases per cell). Arrows give the agreement of complete outputs. (b) Final-read mass on the native and hybrid records in four conditions. (c) With the receiver’s memory fixed, queries induced by a second donor yield the corresponding hybrid answer. 

their own hybrid answers jointly in 84% of episodes, against 3% natively, and no episode copies the donor’s joint output (Figure 4c). Rung 3 holds receiver by receiver: both read tests hold in 2,894 of the 2,926 outputs the packet changes, and intervening on one receiver leaves the other two unchanged (Appendix I.3). 

- 5.5 WHO COMPUTES IS LEARNED: RECOMBINATION, RELAY, OR A NEARLY UNUSED BROADCAST 

**Training selects recombination where relay is available.** In eight further models one module reads both memories and could compute the answer alone (the source in four, the receiver in four). All eight still give _Z_ in 97% of cases, and when records are replaced at inference the answer follows the receiver’s memory (98%), not the source’s copy (under 1%). 

**The same architecture learns relay.** Two models, in which the source reads both memories and the output head has no direct lexical read, differ only in their training data. In one, the receiver’s records, which hold the answer, are resampled at random during training, so only the source can compute it. Both answer at least 511 of 512 held-out questions and fail without the workspace. A standard patch, whose donor answer is also the hybrid answer, moves both to the donor’s answer in every case. The three-value transplant (writes 0–2) gives the donor’s answer in 511 of 512 cases in the first and the hybrid answer in all 512 in the second. Replacing either module’s records at inference confirms both verdicts. Four further models, two per corpus, whose receiver’s records are resampled on only a quarter of the training examples, relay in 428 to 512 of 512 cases (Appendix I.4). 

**A built-in broadcast can go nearly unused.** We trained a workspace model like AFGW, with four recurrent modules, four rounds and a competitive broadcast, but in which one module reads all records and the output head also reads the workspace. It learns a second two-hop task, posed as short narratives (Appendix I.5). Two such models answer every held-out question, half of them compositions. The protocol shows that their modules do so without the broadcast: zeroing everything the modules receive from it leaves 2,017 of 2,048 answers correct, and a donor’s broadcast in all four rounds changes none of 2,048 outputs. The one reader chains its own reads, so nothing crosses between modules. AFGW’s two boundaries, split memories and no path from the workspace to the output, close this bypass, and what then crosses the workspace is still learned. 

8 

### **a A replaceable route is still used** 



<!-- Start of picture text -->
correct answers lost new hybrid answers<br>workspace<br>workspace zeroed 22, 6 donor packet 76, 134<br>Source Receiver workspace resampled 96, 84 matched noise 3, 2<br>both routes zeroed 244, 216 0 50 100 150<br>second route<br>0 100 200 A B 512 cases per model<br>both read tests /<br>b The same tests across settings native transplant, hybrid rate<br>changed cases<br>main models (4) 2,013/2,015<br>eight-entity worlds (4) 1,005/1,008<br>AFGW no direct lexical read (4) 2,016/2,027<br>fixed uniform routing (4) 1,890/1,914<br>three receivers, jointly (2) † 2,894/2,926<br>point-to-point messages (2) 898/901<br>Other<br>designs slot workspace (2) 541/566<br>order-invariant reader (2) 866/866<br>Qwen2.5-1.5B-Instruct 70/72<br>Pretrained attention rows random rows: 2/72<br>0 50 100% wrong layers: 0/72<br>†rate over 1,024 episodes, counts over receiver–episode pairs<br><!-- End of picture text -->

Figure 6: **The content and read tests across routes, designs and interfaces.** (a) The two dual-route models, one per corpus: correct answers lost when the workspace is zeroed, resampled from another input, or zeroed together with the second route, and new hybrid answers from the donor packet and from matched noise. (b) Hybrid rates natively and after the transplant, with the main models as reference. Counts on the right give the changed cases in which both read tests hold. The row without the direct lexical read uses writes 0–2 and reads 1–3. Table 3 lists the models. 

## 5.6 BEYOND AN EXCLUSIVE CHANNEL: REPLACEABLE ROUTES AND OTHER INTERFACES 

**A replaceable route still contributes to computation.** We added a learned second route between the two memory readers and trained this dual-route model with the workspace zeroed on half of its training examples, so that either route can sustain performance (two models; Appendix I.7). Zeroing the workspace costs only 22 and 6 of 512 answers, so zero-ablation would call it nearly unnecessary. Yet its transplant moves 76 and 134 outputs to the hybrid answer, against 3 and 2 for matched packet noise, and the read tests hold in 305 of 309 changed cases. 

**The signature holds across scale and designs.** By the _signature_ we mean a transplant that raises hybrid answers together with both read tests (Figure 6b). The main models, never retrained, carry the mechanism to eight-entity worlds, where the transplant raises hybrid answers from 0.4% to 95% (Appendix I.8). The tests also transfer unchanged to other designs, among them point-topoint messages between modules and a slot-based workspace in the style of Goyal et al. (2022) (Appendix I.9). In every setting, both read tests hold in at least 95% of changed cases. 

**A pretrained Transformer.** We ran rungs 2 and 3 on Qwen2.5-1.5B-Instruct (Qwen Team, 2024) at a known interface, a name that the model generates and a later turn looks up in a table of codes. Transplanting the name’s representation raises hybrid answers from 12 to 71 of 128. The read tests act on the attention rows of the answer position, in the layers where it attends to the table, and jointly succeed in 70 of 72 changed cases, against 2 of 72 for matched random rows (Appendix I.10). 

# 6 RELATED WORK 

**Consciousness science and AI.** GWT is among the theories from which indicator properties for AI are derived (Butlin et al., 2023), and philosophical analyses ask whether language models or agents meet its conditions (Chalmers, 2023; Goldstein and Kirk-Giannini, 2024). Such criteria establish that a workspace is present. We contribute a test of whether its content is used and a model organism in which the test is exact, as argued for toy models of consciousness theories (Albantakis, 2025). 

9 

**Workspaces in AI.** Trained neural workspaces aid coordination, generalization, and transfer (Goyal et al., 2021; 2022; VanRullen and Kanai, 2021; Devillers et al., 2024; Maytié et al., 2024; Dossa et al., 2024; Chateau-Laurent and VanRullen, 2025), but they are evaluated by performance and ablation, which show that a workspace helps and leave open how it is used. Learned channels that are necessary yet not used as intended are well documented, from answer codes in emergent communication (Kottur et al., 2017; Lowe et al., 2019) to labels leaked through rationales and concept bottlenecks (Yu et al., 2019; Havasi et al., 2022). Gurnee et al. (2026) discover workspace-like representations in pretrained LLMs and study their downstream roles, an analytic route that retains scale, whereas our constructive route makes every pathway enumerable (Appendix B.1). 

**Causal analysis of neural networks.** The protocol builds on activation patching and mediation (Vig et al., 2020; Meng et al., 2022), interchange interventions and causal abstraction (Geiger et al., 2021; 2024), and path patching (Wang et al., 2023; Goldowsky-Dill et al., 2023). Zhang and Nanda (2024) show that patching choices can change conclusions. As they advise, we use real-input donors and vary ablation and metric, with the same verdicts (Appendix E.3). Distinct-output counterfactuals appear in causal-abstraction work on retrieval and binding (Variengien and Winsor, 2025; Prakash et al., 2026; Gur-Arieh et al., 2026; Mueller et al., 2025). We turn this design into a symbolic inclusion rule, fixed before any output is seen, calibrate it on systems whose computation is known, and pair it with interventions on the receiver’s reads. The combination answers a question that a two-value patch leaves open: who computes with communicated content, and how (Section 5.5). 

# 7 DISCUSSION AND CONCLUSION 

**What the architecture fixes and what training selects.** The architecture fixes which information each module can see, not how it is used. The size of the OFF deficit and the route through retrieval are both learned (Sections 5.1 and 5.3), and so is the division of work: the same modules learn to recombine or to relay depending on training data, and a single-reader workspace leaves its broadcast nearly unused (Section 5.5). Use is learned even where it is optional: a receiver that reads both memories and could compose alone still loses 75 points under OFF (Appendix I.4). 

**The content and read tests travel beyond an exclusive pathway.** Table 5 (Appendix B.2) states what each rung requires. Only the bound of Proposition 1 needs the workspace to be the only cross-module input. The content and read tests need a carrier and a reader, not an exclusive wire, and they detect use even where a second route compensates and ablation shows almost no deficit (Section 5.6). 

**Implications for consciousness science.** GWT’s central claim is functional: broadcast content is consciously accessible because consumers use it. Indicator-based assessments of AI systems ask whether a system _has_ a workspace (Butlin et al., 2023). Our results show that this underdetermines the computation, so whether broadcast content is used, and how, has to be tested. We suggest that claims of workspace-like organization, designed or discovered, be supported by content-level and route-specific causal evidence. Use does not depend on how access is allocated: it holds with learned and with uniform routing (Table 6). Further GWT properties such as ignition, capacity limits, maintenance and report can be tested with the same logic, and workspace-like representations discovered in large models (Gurnee et al., 2026) are the natural next target. 

**Conclusion.** Building a theory-mandated component is half the task. The other half is showing what the learned system computes with it. In a model organism built to make these distinctions exact, broadcast content is used and acts by redirecting the receiver’s retrieval, and the same signature appears across scales, routes, designs and a pretrained Transformer. We offer the protocol, with AFGW as its reference instantiation, as a reusable standard for turning the functional claims of consciousness science into falsifiable properties of trained systems. 

10 

## AI USE STATEMENT 

Generative AI tools were used for grammatical correction and language polishing of author-written text to improve clarity and readability. 

# REPRODUCIBILITY STATEMENT 

Appendix C specifies the architecture, Appendix D the data and training, Appendix I.1 the main models, and Appendix F the intervention definitions and metrics. Table 3 lists the systems of the main text and the appendix that reports each. 

# REFERENCES 

- Larissa Albantakis. On the utility of toy models for theories of consciousness. arXiv:2508.00190, 2025. URL https://arxiv.org/abs/2508.00190. To appear in _The Scientific Study of Consciousness: Experimental and Theoretical Approaches_ (Springer Nature). 

- Bernard J. Baars. _A Cognitive Theory of Consciousness_ . Cambridge University Press, 1988. 

- Yoshua Bengio. The consciousness prior. arXiv:1709.08568, 2017. URL https://arxiv.org/ abs/1709.08568. 

- Ned Block. On a confusion about a function of consciousness. _Behavioral and Brain Sciences_ , 18(2): 227–247, 1995. doi: 10.1017/S0140525X00038188. 

- Patrick Butlin, Robert Long, Eric Elmoznino, Yoshua Bengio, Jonathan Birch, Axel Constant, George Deane, Stephen M. Fleming, Chris Frith, Xu Ji, Ryota Kanai, Colin Klein, Grace Lindsay, Matthias Michel, Liad Mudrik, Megan A. K. Peters, Eric Schwitzgebel, Jonathan Simon, and Rufin VanRullen. Consciousness in artificial intelligence: Insights from the science of consciousness. arXiv:2308.08708, 2023. URL https://arxiv.org/abs/2308.08708. Version 3. 

- David J. Chalmers. Could a large language model be conscious? arXiv:2303.07103, 2023. URL https://arxiv.org/abs/2303.07103. 

- Hugo Chateau-Laurent and Rufin VanRullen. Learning to chain operations by routing information through a global workspace. arXiv:2503.01906, 2025. URL https://arxiv.org/abs/ 2503.01906. Version 2. 

- Kyunghyun Cho, Bart van Merriënboer, Caglar Gulcehre, Dzmitry Bahdanau, Fethi Bougares, Holger Schwenk, and Yoshua Bengio. Learning phrase representations using RNN encoder–decoder for statistical machine translation. In _Proceedings of EMNLP_ , pages 1724–1734, 2014. doi: 10.3115/v1/D14-1179. 

- Stanislas Dehaene and Jean-Pierre Changeux. Experimental and theoretical approaches to conscious processing. _Neuron_ , 70(2):200–227, 2011. doi: 10.1016/j.neuron.2011.03.018. 

- Stanislas Dehaene, Michel Kerszberg, and Jean-Pierre Changeux. A neuronal model of a global workspace in effortful cognitive tasks. _Proceedings of the National Academy of Sciences_ , 95(24): 14529–14534, 1998. doi: 10.1073/pnas.95.24.14529. 

- Benjamin Devillers, Léopold Maytié, and Rufin VanRullen. Semi-supervised multimodal representation learning through a global workspace. _IEEE Transactions on Neural Networks and Learning Systems_ , 2024. URL https://arxiv.org/abs/2306.15711. 

- Rousslan Fernand Julien Dossa, Kai Arulkumaran, Arthur Juliani, Shuntaro Sasai, and Ryota Kanai. Design and evaluation of a global workspace agent embodied in a realistic multimodal environment. _Frontiers in Computational Neuroscience_ , 18:1352685, 2024. doi: 10.3389/fncom.2024.1352685. 

- Nelson Elhage, Tristan Hume, Catherine Olsson, Nicholas Schiefer, Tom Henighan, Shauna Kravec, Zac Hatfield-Dodds, Robert Lasenby, Dawn Drain, Carol Chen, Roger Grosse, Sam McCandlish, Jared Kaplan, Dario Amodei, Martin Wattenberg, and Christopher Olah. Toy models of superposition. Transformer Circuits Thread, 2022. URL https://transformer-circuits.pub/ 2022/toy_model/index.html. 

11 

- Stan Franklin, Tamas Madl, Sidney D’Mello, and Javier Snaider. LIDA: A systems-level architecture for cognition, emotion, and learning. _IEEE Transactions on Autonomous Mental Development_ , 6(1):19–41, 2014. URL https://ccrg.cs.memphis.edu/assets/papers/2013/ franklin-ieee-tamd11.pdf. 

- Atticus Geiger, Hanson Lu, Thomas Icard, and Christopher Potts. Causal abstractions of neural networks. In _Advances in Neural Information Processing Systems_ , volume 34, 2021. URL https://arxiv.org/abs/2106.02997. 

- Atticus Geiger, Zhengxuan Wu, Christopher Potts, Thomas Icard, and Noah Goodman. Finding alignments between interpretable causal variables and distributed neural representations. In _Proceedings of the Third Conference on Causal Learning and Reasoning_ , volume 236, pages 160–187, 2024. URL https://proceedings.mlr.press/v236/geiger24a.html. 

- Nicholas Goldowsky-Dill, Chris MacLeod, Lucas Sato, and Aryaman Arora. Localizing model behavior with path patching. arXiv:2304.05969, 2023. URL https://arxiv.org/abs/ 2304.05969. 

- Simon Goldstein and Cameron Domenico Kirk-Giannini. A case for AI consciousness: Language agents and global workspace theory. arXiv:2410.11407, 2024. URL https://arxiv.org/ abs/2410.11407. 

- Anirudh Goyal, Alex Lamb, Jordan Hoffmann, Shagun Sodhani, Sergey Levine, Yoshua Bengio, and Bernhard Schölkopf. Recurrent independent mechanisms. In _International Conference on Learning Representations_ , 2021. URL https://arxiv.org/abs/1909.10893. 

- Anirudh Goyal, Aniket Didolkar, Alex Lamb, Kartikeya Badola, Nan Rosemary Ke, Nasim Rahaman, Jonathan Binas, Charles Blundell, Michael Mozer, and Yoshua Bengio. Coordination among neural modules through a shared global workspace. In _International Conference on Learning Representations_ , 2022. URL https://arxiv.org/abs/2103.01197. 

- Satchel Grant, Simon Jerome Han, Alexa R. Tartaglini, and Christopher Potts. Addressing divergent representations from causal interventions on neural networks. In _International Conference on Learning Representations_ , 2026. URL https://arxiv.org/abs/2511.04638. 

- Yoav Gur-Arieh, Mor Geva, and Atticus Geiger. Mixing mechanisms: How language models retrieve bound entities in-context. In _International Conference on Learning Representations_ , 2026. arXiv:2510.06182. 

- Wes Gurnee, Nicholas Sofroniew, Adam Pearce, Mateusz Piotrowski, Isaac Kauvar, Runjin Chen, Anna Soligo, Paul Bogdan, Euan Ong, Rowan Wang, Ben Thompson, David Abrahams, Subhash Kantamneni, Emmanuel Ameisen, Joshua Batson, and Jack Lindsey. Verbalizable representations form a global workspace in language models. arXiv:2607.15495, 2026. URL https://arxiv. org/abs/2607.15495. Preprint. 

- Marton Havasi, Sonali Parbhoo, and Finale Doshi-Velez. Addressing leakage in concept bottleneck models. In _Advances in Neural Information Processing Systems_ , volume 35, 2022. 

- Pengbo Hu and Xiang Ying. Unified mind model: Reimagining autonomous agents in the LLM era. arXiv:2503.03459, 2025. URL https://arxiv.org/abs/2503.03459. 

- Shruti Joshi, Aaron Mueller, David Klindt, Wieland Brendel, Patrik Reizinger, and Dhanya Sridhar. Position: Causality is key for interpretability claims to generalise. arXiv:2602.16698, 2026. URL https://arxiv.org/abs/2602.16698. 

- Arthur Juliani, Kai Arulkumaran, Shuntaro Sasai, and Ryota Kanai. On the link between conscious function and general intelligence in humans and machines. _Transactions on Machine Learning Research_ , 2022. URL https://openreview.net/forum?id=LTyqvLEv5b. 

- Ryota Kanai. A control-theoretic formulation of global workspace theory. arXiv:2608.15926, 2026. URL https://arxiv.org/abs/2608.15926. Preprint. 

12 

- Satwik Kottur, José M. F. Moura, Stefan Lee, and Dhruv Batra. Natural language does not emerge ‘naturally’ in multi-agent dialog. In _Proceedings of the 2017 Conference on Empirical Methods in Natural Language Processing_ , 2017. 

- Brenden M. Lake and Marco Baroni. Generalization without systematicity: On the compositional skills of sequence-to-sequence recurrent networks. In _Proceedings of the 35th International Conference on Machine Learning_ , volume 80 of _Proceedings of Machine Learning Research_ , pages 2873–2882, 2018. URL https://proceedings.mlr.press/v80/lake18a.html. 

- Jason Lee, Kyunghyun Cho, and Douwe Kiela. Countering language drift via visual grounding. In _Proceedings of the 2019 Conference on Empirical Methods in Natural Language Processing and the 9th International Joint Conference on Natural Language Processing_ , 2019. 

- Ilya Loshchilov and Frank Hutter. Decoupled weight decay regularization. In _International Conference on Learning Representations_ , 2019. URL https://arxiv.org/abs/1711.05101. 

- Ryan Lowe, Jakob Foerster, Y-Lan Boureau, Joelle Pineau, and Yann Dauphin. On the pitfalls of measuring emergent communication. In _Proceedings of the 18th International Conference on Autonomous Agents and MultiAgent Systems_ , 2019. 

- George A. Mashour, Pieter Roelfsema, Jean-Pierre Changeux, and Stanislas Dehaene. Conscious processing and the global neuronal workspace hypothesis. _Neuron_ , 105(5):776–798, 2020. doi: 10.1016/j.neuron.2020.01.026. 

- Léopold Maytié, Benjamin Devillers, Alexandre Arnold, and Rufin VanRullen. Zero-shot cross-modal transfer of reinforcement learning policies through a global workspace. _Reinforcement Learning Journal_ , 2024. URL https://arxiv.org/abs/2403.04588. 

- Maxime Méloux, Giada Dirupo, François Portet, and Maxime Peyrard. The dead salmons of AI interpretability. arXiv:2512.18792, 2025a. URL https://arxiv.org/abs/2512.18792. 

- Maxime Méloux, François Portet, Silviu Maniu, and Maxime Peyrard. Everything, everywhere, all at once: Is mechanistic interpretability identifiable? In _International Conference on Learning Representations_ , 2025b. URL https://proceedings.iclr.cc/paper_files/paper/ 2025/hash/51157713f1f1f572a05647e1aef1b1ed-Abstract-Conference. html. 

- Kevin Meng, David Bau, Alex Andonian, and Yonatan Belinkov. Locating and editing factual associations in GPT. In _Advances in Neural Information Processing Systems_ , volume 35, pages 17359–17372, 2022. URL https://arxiv.org/abs/2202.05262. 

- Aaron Mueller, Atticus Geiger, Sarah Wiegreffe, et al. MIB: A mechanistic interpretability benchmark. In _Proceedings of the 42nd International Conference on Machine Learning_ , volume 267 of _Proceedings of Machine Learning Research_ , pages 45069–45108, 2025. 

- Neel Nanda, Lawrence Chan, Tom Lieberum, Jess Smith, and Jacob Steinhardt. Progress measures for grokking via mechanistic interpretability. In _International Conference on Learning Representations_ , 2023. URL https://arxiv.org/abs/2301.05217. 

- Judea Pearl. Direct and indirect effects. In _Proceedings of the Seventeenth Conference on Uncertainty in Artificial Intelligence_ , pages 411–420, 2001. URL https://ftp.cs.ucla.edu/pub/ stat_ser/R273.pdf. 

- Nikhil Prakash, Natalie Shapira, Arnab Sen Sharma, Christoph Riedl, Yonatan Belinkov, Tamar Rott Shaham, David Bau, and Atticus Geiger. Language models use lookbacks to track beliefs. In _International Conference on Learning Representations_ , 2026. arXiv:2505.14685. 

- Ofir Press, Noah A. Smith, and Mike Lewis. Train short, test long: Attention with linear biases enables input length extrapolation. In _International Conference on Learning Representations_ , 2022. URL https://arxiv.org/abs/2108.12409. 

13 

- Ofir Press, Muru Zhang, Sewon Min, Ludwig Schmidt, Noah A. Smith, and Mike Lewis. Measuring and narrowing the compositionality gap in language models. In _Findings of the Association for Computational Linguistics: EMNLP 2023_ , pages 5687–5711, 2023. doi: 10.18653/v1/2023. findings-emnlp.378. URL https://aclanthology.org/2023.findings-emnlp. 378/. 

- Qwen Team. Qwen2.5 technical report. arXiv:2412.15115, 2024. URL https://arxiv.org/ abs/2412.15115. 

- Murray Shanahan. A cognitive architecture that combines internal simulation with a global workspace. _Consciousness and Cognition_ , 15(2):433–449, 2006. doi: 10.1016/j.concog.2005.11.005. 

- Wenlong Shang. Theater of mind for LLMs: A cognitive architecture based on global workspace theory. arXiv:2604.08206, 2026. URL https://arxiv.org/abs/2604.08206. 

- Sanjay Subramanian, Ben Bogin, Nitish Gupta, Tomer Wolfson, Sameer Singh, Jonathan Berant, and Matt Gardner. Obtaining faithful interpretations from compositional neural networks. In _Proceedings of the 58th Annual Meeting of the Association for Computational Linguistics_ , 2020. 

- Rufin VanRullen and Ryota Kanai. Deep learning and the global workspace theory. _Trends in Neurosciences_ , 44(9):692–704, 2021. doi: 10.1016/j.tins.2021.04.005. 

- Alexandre Variengien and Eric Winsor. Look before you leap: Universal emergent mechanism for retrieval in language models. In _International Conference on Learning Representations_ , 2025. arXiv:2312.10091. 

- Jesse Vig, Sebastian Gehrmann, Yonatan Belinkov, Sharon Qian, Daniel Nevo, Yaron Singer, and Stuart Shieber. Investigating gender bias in language models using causal mediation analysis. In _Advances in Neural Information Processing Systems_ , volume 33, 2020. URL https:// belinkov.com/assets/pdf/neurips2020.pdf. 

- Boshi Wang, Xiang Yue, Yu Su, and Huan Sun. Grokked transformers are implicit reasoners: A mechanistic journey to the edge of generalization. In _Advances in Neural Information Processing Systems_ , volume 37, 2024. URL https://arxiv.org/abs/2405.15071. 

- Kevin Ro Wang, Alexandre Variengien, Arthur Conmy, Buck Shlegeris, and Jacob Steinhardt. Interpretability in the wild: A circuit for indirect object identification in GPT-2 small. In _International Conference on Learning Representations_ , 2023. URL https://openreview.net/forum? id=NpsVSN6o4ul. 

- Sohee Yang, Elena Gribovskaya, Nora Kassner, Mor Geva, and Sebastian Riedel. Do large language models latently perform multi-hop reasoning? In _Proceedings of the 62nd Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers)_ , pages 10210–10229, 2024. doi: 10.18653/v1/2024.acl-long.550. URL https://aclanthology.org/2024. acl-long.550/. 

- Mo Yu, Shiyu Chang, Yang Zhang, and Tommi Jaakkola. Rethinking cooperative rationalization: Introspective extraction and complement control. In _Proceedings of the 2019 Conference on Empirical Methods in Natural Language Processing and the 9th International Joint Conference on Natural Language Processing_ , 2019. 

- Fred Zhang and Neel Nanda. Towards best practices of activation patching in language models: Metrics and methods. In _International Conference on Learning Representations_ , 2024. URL https://arxiv.org/abs/2309.16042. 

14 

# A NOTATION AND READER’S GUIDE 

This guide says where each piece of evidence is reported and collects the notation. 

**Models.** The main text reports the four main models (A3, A4, B3 and B4) and the variants listed in Table 3. The main models are trained on 32 families per corpus for 12,288 updates (Appendix I.1). Four further models with the same architecture, corpora and evaluation panels, trained on 8 families per corpus for 4,096 updates under a plan fixed before training, are the confirmation models (A1, A2, B1 and B2). They give the same verdicts, and Appendix E collects them together with every analysis run on them. 

**Where to find the evidence.** The appendix has two parts. Appendices B–D and F–H support the main text: extended related work and discussion (B), architecture (C), data and training (D), intervention definitions and the proof of Proposition 1 (F), the three-receiver variant (G), and analytical properties (H). Appendix I reports the experiments on the main models, their variants and other systems in the order of Section 5, and Appendix E reports the confirmation models. Table 4 lists the question each experiment answers and where it is reported. 

Table 4: Questions answered by the experiments of Appendices I (top) and E (bottom), and where each is reported. 

|Question|Section|
|---|---|
|Do rungs 1–3 hold in models that answer 98% of composition questions?|I.1|
|Does retrieval persist without the direct lexical read?|I.2|
|Rung 4 with a single packet, different-map donors, new families, and rung 3 per receiver|I.3|
|Does training ever select relay, and does the protocol detect it? Do matched variants at high<br>accuracy recombine?|I.4|
|Does a trained workspace model ever leave its broadcast nearly unused? What are AFGW’s<br>boundaries for?|I.5|
|Does the three-value test report relay when relay is the mechanism?|I.6|
|What does each rung license without an exclusive channel?|I.7|
|Do rungs 1–3 carry over to worlds with twice as many entities?|I.8|
|Do the rungs run on other communication architectures and an order-invariant reader?|I.9|
|Can rungs 2 and 3 be run in a pretrained Transformer?|I.10|
|Is rung 1 robust to the ablation method, and how does it compare with the memory-only<br>reference?|E.3|
|Does rung 2 exclude relay on actual donor outputs, where a two-value patch cannot?<br>i|E.4|
|Do rungs 2 and 3 replicate on unseen panels? Does the redirected query carry a specific entity?|E.5|
|What do the routing weights_π_do at the transplant site? Does a model trained with uniform<br>routing keep the signature?|E.6|
|When relay is available, does training select it, and does the three-value verdict match lesion<br>ground truth?|E.7|



**Worlds and answers.** The recipient world ( _B_ 0 _, S_ 1), with bindings _B_ and locations _S_ , is the input on which the model is run and intervened on. The donor world ( _B_ 1 _, S_ 0) is the input from which the transplanted packet is taken. The hybrid world ( _B_ 1 _, S_ 1) combines the donor’s bindings with the recipient’s locations. This notation is written for object _→_ location questions, where the source holds the bindings. For location _→_ object questions the two relations exchange roles. _X_ , _Y_ , and _Z_ are the correct answers in the recipient, donor, and hybrid worlds. The primary panel contains only cases in which _X_ , _Y_ , and _Z_ are pairwise distinct. 

**Modules and sites.** The source is the binding reader _E_ 1 for object _→_ location questions and the location reader _E_ 2 for location _→_ object questions, and the receiver _o_ is the other reader. Write _r_ is the packet written in round _r_ , which enters the broadcast _b_<sup>_r_+1</sup> . Read _r_ is the receiver’s memory read in round _r_ , whose queries depend on _b_<sup>_r_</sup> . The primary site is write 2 followed by read 3, both on the first answer token. 

**Interventions.** The appendix uses the names of the main text. OFF (Definition 1) zeroes every module’s received broadcast in every round of every generated token. The transplant replaces the source’s packet. Restoration keeps the transplant and restores the receiver’s native queries. Installation, also called the query-only transplant, keeps the native broadcast and installs the queries that the transplant induced. Query noise keeps the transplant and changes the receiver’s queries by a random 

15 

displacement with the norm of the restoration displacement. Appendix H.3 indexes the four runs of the 2 _×_ 2 design by broadcast and queries: native 00, transplant 11, restoration 10, and installation 01. 

**Metrics.** The hybrid rate is exact match to _Z_ followed by EOS. Hybrid agreement is identity with the same model’s native output on the hybrid world, errors included. Native recovery is identity with the unperturbed output. 

**Routes (Figure 8, right).** Route (a) runs from _b_<sup>3</sup> through the receiver’s round-3 queries and reads to the output. Route (b) runs from _b_<sup>3</sup> directly into the receiver’s final private state. 

# B EXTENDED RELATED WORK AND DISCUSSION 

## B.1 EXTENDED RELATED WORK 

**Consciousness science meets AI.** GWT and its neuronal variant (Baars, 1988; Dehaene et al., 1998; Dehaene and Changeux, 2011; Mashour et al., 2020) are among several theories now used to derive functional criteria for assessing AI systems (Butlin et al., 2023). Following Block’s (1995) distinction, these criteria concern access consciousness, that is, the availability of information for reasoning, report, and control. Philosophical analyses have asked whether LLMs or LLM-based agents meet GWT’s conditions (Chalmers, 2023; Goldstein and Kirk-Giannini, 2024). The consciousness prior (Bengio, 2017) and Juliani et al. (2022) link conscious-access functions to learning and generalization, and Kanai (2026) recently proposed a control-theoretic criterion that identifies a workspace as a mediating subnetwork. Our contribution complements these analyses. It specifies what evidence shows that a learned system uses a theory-mandated organization, and it supplies a model organism in which that evidence is decisive. This follows the broader case for toy models as a way to make theories of consciousness concrete and testable (Albantakis, 2025). 

**Scaffolded workspaces.** Classical cognitive architectures implemented GWT-like cycles symbolically (Shanahan, 2006; Franklin et al., 2014), and their modern successors orchestrate pretrained LLMs around a central buffer. The Unified Mind Model builds an autonomous agent around GWT (Hu and Ying, 2025), Global Workspace Agents run an event-driven broadcast among heterogeneous LLM agents (Shang, 2026), and Goldstein and Kirk-Giannini (2024) argue that such language agents may satisfy GWT’s conditions. In all of these systems, the workspace is external text passed between model calls, so the communication interface is specified by design. 

**Trained neural workspaces.** Goyal et al. (2022) replaced pairwise communication among neural modules with a limited-capacity shared workspace, reporting gains across tasks that include a nextword prediction experiment. Related modular designs include Recurrent Independent Mechanisms (Goyal et al., 2021). The Global Latent Workspace (VanRullen and Kanai, 2021) has been realized as a shared multimodal latent space that supports semi-supervised learning and zero-shot policy transfer (Devillers et al., 2024; Maytié et al., 2024). Dossa et al. (2024) embodied a workspace agent in a multimodal environment, and Chateau-Laurent and VanRullen (2025) routed information through a workspace to chain operations. These works establish that workspace bottlenecks can be useful. AFGW differs from them in three respects. It is an autoregressive language generator. Its information boundaries make the broadcast the only possible cross-module route, so what switching it off can achieve is bounded by a provable receiver-memory ceiling (Proposition 1, Corollary 1). And it comes with causal tests that ask what broadcast content does inside the receiver. Section 5.6 applies the same tests to a slot-based workspace in the style of Goyal et al. (2022). 

**Discovered workspaces.** Gurnee et al. (2026) use a Jacobian lens to identify a small set of verbalizable representations in pretrained LLMs that show functional hallmarks of a global workspace, including use by downstream computations, a striking finding because these models were never designed to have one. Their analytic route and our constructive route are complementary. The constructive route brings the architecture closer to the one GWT describes, with specialized modules, competition for access, and recurrent broadcast as explicit components. The workspace is a specified part of the computation, so its identity does not depend on an analysis tool. And because the broadcast is the only route between modules, interventions on it change exactly the information we intend to change, whereas a candidate workspace that shares the residual stream with all other computation may leave redundant routes open. The discovered-workspace approach offers scale and naturalness, 

16 

and the constructive approach offers exact control. The content and read tests apply to a discovered representation once its consumers are identified. 

**Channels that are not used as intended.** Trained global-workspace models are evaluated by performance, ablation and transfer, which establish task success and dependence on the channel, not what the channel carries. Whether such a model uses its broadcast as intended has therefore gone untested, and Appendix I.5 reports a trained workspace model that leaves its broadcast nearly unused. Elsewhere in machine learning, learned channels that are necessary for the task yet carry something other than what they were designed to carry are well documented. Agents trained to communicate develop answer codes instead of compositional messages (Kottur et al., 2017), and standard measures can credit a speaker with informative messages that barely change what the listener does (Lowe et al., 2019). Fine-tuned translation agents drift away from the pivot language they were meant to use (Lee et al., 2019). Rationales can leak the label instead of explaining it (Yu et al., 2019), concept bottlenecks can pass task information through soft concept scores (Havasi et al., 2022), and the modules of compositional neural module networks can stop performing their intended sub-functions while the whole still answers correctly (Subramanian et al., 2020). In each case an ablation would show that the channel is needed, and only a test of content would show that it is not used as intended. AFGW fixes which module reads which memory, but what the broadcast carries is learned, so the same gap applies. 

**Causal analysis of neural computation.** Our interventions build on activation patching and causal mediation analysis (Vig et al., 2020; Meng et al., 2022; Zhang and Nanda, 2024), interchange interventions and causal abstraction (Geiger et al., 2021; 2024), path-level patching (Wang et al., 2023; Goldowsky-Dill et al., 2023), and the distinction between direct and indirect effects (Pearl, 2001). Recent work cautions that interpretability claims can outrun their evidence: candidate explanations may be non-identifiable (Méloux et al., 2025b), plausible-looking findings can arise even in randomly initialized networks (Méloux et al., 2025a), interventions can push representations off the model’s natural distribution (Grant et al., 2026), and counterfactual claims are hard to verify without controlled supervision (Joshi et al., 2026). Our protocol is designed with these concerns in mind. Every rung is tested against an explicit alternative hypothesis, transplanted packets are the donor’s native activations, symbolic worlds supply exact counterfactual targets, and panels, sites and metrics are fixed before evaluation. Choosing counterfactuals whose competing hypotheses predict distinct outputs is established practice in causal-abstraction work: Variengien and Winsor (2025) track the recipient’s, the donor’s, and a hybrid label; Prakash et al. (2026) use patches whose predicted answer matches neither run; Gur-Arieh et al. (2026) score pairwise-distinct predictions with a separate bin for mixed outputs; and MIB (Mueller et al., 2025) shows how a correlated output variable can masquerade as an intermediate one. We adopt this design. Our addition is to make pairwise-distinct _X_ , _Y_ , _Z_ a symbolic inclusion rule, fixed before any output is seen, to score relay against the donor’s actual output as well as its symbolic answer, and to calibrate the verdict on systems whose computation is known. Zhang and Nanda (2024) study a complementary question, how the corruption method, metric, and patching window affect patching conclusions. Because the architecture enforces its information boundaries, we can also enumerate all paths from the intervention point to the output (Section 3.3), which makes query restoration a sharp test of which route carries the effect. 

**Compositional reasoning.** Our tasks are two-hop relational compositions. In this setting, neural sequence models struggle with systematic generalization (Lake and Baroni, 2018), and LLMs show a gap between knowing facts and composing them (Press et al., 2023; Yang et al., 2024; Wang et al., 2024). We use composition as a lever, not as a benchmark: it forces information held by one module to be used by another. 

17 

## B.2 EXTENDED DISCUSSION 

Table 5: What each rung requires and supports, with and without an exclusive route. 

|Rung|Requires|Supports|Without an exclusive route|
|---|---|---|---|
|1 Dependence|a channel that can be switched off, and<br>exclusivity for the ceiling of Prop. 1<br>i|dependence on the channel|a deficit still shows dependence, but a<br>small deficit no longer implies little use|
|2 Content use|an identifiable carrier, and exact targets<br>with_X_,_Y_,_Z_ distinct<br>i|use of the carried content by the<br>receiver, not relay|informative for the content that carrier<br>delivers|
|3 Mechanism|an identifiable read interface on the<br>receiver|redirected reads are necessary and<br>sufficient for the change|locates where content is consumed|
|4 Breadth|the requirements of rungs 2 and 3 at<br>each receiver|one packet serves several receivers|as for rungs 2 and 3|



**Beyond GWT.** GWT is our test case, and the verification gap arises whenever a theory-mandated component is built into a learned system. The other theories surveyed by Butlin et al. (2023) also yield indicators stated as functional roles of components, and implementing any of them opens the same distance between presence and use. Within GWT, we test one functional property at the heart of conscious access: broadcast content is globally available for other processes to use. We ask whether that property can be built into a language model, acquired through learning, and verified causally. 

**Interpretability by design.** An explicit broadcast with enforced information boundaries offers interpretability by design. For any computation, one can state which module could have known what and test which route carried the answer. Model organisms with exact counterfactual ground truth can in turn serve as testbeds for interpretability methods, whose conclusions are otherwise hard to validate (Méloux et al., 2025a; Joshi et al., 2026). 

**Toward scale.** Rungs 2–4 are stated in terms of an identifiable carrier, exact counterfactual targets, and a receiver-side read interface, not in terms of AFGW’s modules, so they apply to other architectures that provide these (Table 5). We have validated the protocol in AFGW and related variants at 6.9M parameters and at a known interface of a pretrained 1.5B-parameter Transformer (Appendix I.10). A natural next step is to insert an AFGW-style workspace between specialist or retrieval components of a pretrained Transformer, where exact three-value counterfactuals remain constructible with synthetic knowledge bases. 

# C ARCHITECTURE SPECIFICATION 

## C.1 FROM THEORY TO DESIGN: COMMITMENTS AND OVERVIEW 

We use GWT to choose architectural commitments, and we choose their implementation so that each rung of the protocol in Section 3 can be applied exactly (Figure 2). We also explicitly separate what we supply by design from what training must discover (Table 6). We supply each module’s memory access and specify which module produces the answer for each question type. Everything else must be learned from final-answer supervision alone: what to communicate, when to communicate it, and how to use what is received. Intermediate entities, supporting records, and routing sequences are never supervised. 

**Local encoding with enforced boundaries.** The base model, AFGW as used in the main text, has 6,891,784 parameters, an 8,192-token vocabulary, and 256-dimensional token representations. Two causal-attention layers with ALiBi biases (Press et al., 2022) encode each fact record independently, while the question and the generated prefix form a separate segment. We denote the current representation of that segment by _ut_ , and we denote a fixed projection of the question anchor by _g_ . Because each record is encoded in isolation, no information crosses between memory banks inside the encoder. Four recurrent modules receive the public features _ut_ and _g_ , and the public question type determines the answering module, the receiver _o ∈{_ 1 _,_ 2 _}_ . 

18 

Table 6: GWT commitments, their implementation, and what our experiments test. 

|GWT function|Implementation in AFGW|What is supplied vs. established|
|---|---|---|
|Specialized, parallel<br>processing|Four recurrent modules with private states.<br>_E_1 reads only binding records;_E_2 reads<br>only location records;_E_0 and_E_3 have no<br>memory access.|Supplied: memory types and the<br>answering module. Learned: the local<br>tasks.|
|Limited-capacity<br>shared access|One 640-dimensional packet per round,<br>allocated by learned competition that<br>includes a NULL option.|Established: the channel is used<br>(Section 5.1). Use holds with learned<br>and with uniform routing: a matched<br>model trained with fixed uniform<br>routing retains rungs 1–3<br>(Appendices I.4 and E.6).<br>i|
|Global broadcast|The same message reaches every module<br>before its next read and update.|Established: content-specific effects<br>(Section 5.2); one broadcast serving<br>three receivers (Section 5.4).|
|Content-dependent<br>use by receivers|The received broadcast and the private state<br>jointly form each receiver’s memory<br>queries.|Established: restoring the receiver’s<br>queries abolishes the content effect in<br>all four main models, and installing the<br>induced queries alone reproduces it<br>(Section 5.3).|



**One internal round.** For each predicted token, the private states _he_ and the workspace _b_ start at zero, and four internal rounds _r_ = 0 _,_ 1 _,_ 2 _,_ 3 follow. In each round, a fact-reading module _e_ first forms two 128-dimensional queries and reads from its own memory bank _Be_ (Eq. 1). The contextual read _C_ and the lexical read _ℓ_ use the same joint record/token weights; their values come from contextual states and from normalized token embeddings, respectively. Record selection is sigmoid-gated and order-sensitive: it favors the last matching record, and any unallocated mass becomes an explicit NULL read (Section C.3 gives the exact reader). After a GRU-style update of its private state (Cho et al., 2014), each module writes a packet consisting of a 128-dimensional control block and two 256-dimensional lexical blocks, the latter being zero for non-readers. The packets then compete for the workspace (Eq. 2). Here the routing distribution _π_<sup>_r_</sup> is a softmax over the four modules and NULL, whose packet is zero. Its query depends on the goal and the previous workspace control state, while the module keys depend on the updated private states. Crucially, every module receives the same _b_<sup>_r_+1</sup> , and this broadcast enters every reader’s next query. The write at _r_ = 3 is not used in any later step, so it serves as a built-in negative control. 

**Generation without a workspace shortcut.** A tied-embedding vocabulary head receives only four inputs: _g_ , the receiver’s final state _h_<sup>4</sup> _o_<sup>, the prefix representation</sup><sup>_ut_, and the receiver’s final lexical reads.</sup> It has no direct input from the workspace _b_ , from any other module’s state, or from an unrestricted read of the full memory. Decoding is greedy over the full vocabulary and must terminate with an EOS token, without any candidate-answer restriction or output repair. Record encodings may be cached, but private and workspace states reset at every token, so the four-round core reruns for each generated token. 

## C.2 BASE-MODEL DIMENSIONS AND ANSWERING MODULES 

Table 7 specifies the base model used for the main capability and query-path experiments. A fourentity world has eight records and an eight-entity world sixteen. The three-receiver variant changes the fact interfaces and the decoding schedule (Appendix G). 

The public grammar assigns the four local questions and two composition questions to their receivers. Person-to-location and location-to-person use _E_ 2; person-to-object and object-to-person use _E_ 1. Object-to-location uses _E_ 2, while location-to-object uses _E_ 1. 

19 

<u>Table 7: Base architecture.</u> 

|Quantity|Value|Quantity|Value|
|---|---|---|---|
|Trainable parameters|6,891,784|Vocabulary|8,192|
|Token/model dimension|256|Private-state dimension|192|
|Control dimension|128|Retrieval key dimension|128|
|Modules|4|Internal rounds per token|4|
|Reader heads per reader|2|Packet dimension|640|
|Local encoder layers|2|Attention heads per layer|4|
|Feed-forward dimension|512|Local attention window|32|
|Maximum records|16|Tokens per record|32|
|Maximum question tokens|64|Generation limit|32|
|Logit scale|1_/_16|Training arithmetic|FP32|



## C.3 INDEPENDENT LOCAL ENCODING AND COUPLED RETRIEVAL 

Each record is flattened into an independent batch element before the local encoder. ALiBi positions restart within each segment. Contextual token states are _Hav ∈_ R<sup>256</sup> , for record _a_ and token _v_ . Learned pooling forms a record representation; learned maps form record keys _ka_ , token keys _Kav_ , and contextual values _Vav_ . A lexical value is instead a normalized raw embedding: 



<!-- Start of picture text -->
E ( xav )<br>Lav = √ 256 (3)<br>max( ∥E ( xav ) ∥ 2 , ϵ ) .<br><!-- End of picture text -->

The question/prefix is a separately encoded segment. Its last valid position provides _ut_ , while the fixed question anchor _uq_ gives _g_ = tanh( _Wguq_ ). Let _Ve_ ( _a_ ) _∈{_ 0 _,_ 1 _}_ be the visibility mask. Each reader uses two queries and the following ordered record selector: 



<!-- Start of picture text -->
m r eha =  Ve ( a )  σ ( qeh r ) ⊤ka/ √ 128 +  βeh , (4)<br>� �<br>weha r =  m eha r �(1  − m r ehj ) , weh, r NULL = �(1  − m r eha ) . (5)<br>j>a a<br><!-- End of picture text -->

The last matching record is favored; the selector is not permutation invariant. A softmax over valid tokens within a visible record gives 



<!-- Start of picture text -->
αehav r = softmax v∈ valid( a ) �( qeh r ) ⊤Kav/ √ 128� . (6)<br><!-- End of picture text -->

The same joint weights produce both outputs: 



<!-- Start of picture text -->
Ceh r = � weha r α ehav r Vav, ℓ r eh = � weha r α ehav r Lav. (7)<br>a,v a,v<br><!-- End of picture text -->

Padding and invisible records have zero weight, and the record weights sum to 1 _− w_ NULL. 

C.4 PRIVATE RECURRENCE, WRITES, AND THE VOCABULARY HEAD 

The implemented query dependence can be written as 



<!-- Start of picture text -->
fe r =  W e  f [ hr e ;  g ;  br ] , x r e =  W u e [ ut ;  g ] , (8)<br>qe r = reshape 2 × 128 W q e [ hr e ;  f e  r ;  ut ] , (9)<br>h r e +1 = GRU e � tanh( x r e +  f e  r +  ρr e ) , hr e � , (10)<br><!-- End of picture text -->

where _ρ_<sup>_r_</sup> _e_<sup>is a projection of the two contextual reads for fact readers and zero for non-readers.Maps</sup> are module-specific, implemented in grouped form. For a reader, the control block _ce_<sup>_r_is a bounded</sup> projection of the contextual reads; for a non-reader it is a projection of the updated private state. Lexical blocks are zero for non-readers. 



<!-- Start of picture text -->
The write key is  ke r = tanh( W e  khr e +1 ). With  s r =  Ws [ g ;  b r ctrl ], routing is<br>0 3<br>π r = softmax ctrl ) . (11)<br>� ( s √ r )128 ⊤kr , . . . , ( s √ r ) 128 ⊤kr , η ( g, br �<br><!-- End of picture text -->

20 

The final score belongs to NULL; its packet is zero. Source-packet interventions take place after the current write keys are computed, so they do not directly replace the current routing scores. They can alter future routing through recurrence. 



<!-- Start of picture text -->
For the receiver  o , let  at  combine  g  and a projection of  h 4 o . Vocabulary logits are<br>2<br>zt =  sE LN ϕ ( at ) +  σ ( λ ) Wuut  + 1 2 � tanh( γh ( at )) ℓ last oh , s  = 1 / 16 . (12)<br>� h =1 �<br><!-- End of picture text -->

The projection is tied to the vocabulary embedding. Only the receiver’s state and its own lexical reads enter this head. The PAD embedding is constrained to zero. Teacher forcing supplies earlier answer tokens during training. Algorithm 1 summarizes the computation of one token. 

**Algorithm 1** One native answer token in the base model 

**Require:** Independently encoded records; question anchor; receiver _o_ ; generated prefix 

- 1: Compute _ut, g_ ; initialize _h_<sup>0</sup> _e_<sup>= 0 and</sup><sup>_b_0= 0</sup> 

- 2: **for** _r_ = 0 _,_ 1 _,_ 2 _,_ 3 **do** 

- 3: Each module receives _b_<sup>_r_</sup> ; fact readers form queries and read only visible records 

- 4: Compute coupled contextual/lexical reads and update private states 

- 5: Construct module keys and control-plus-lexical packets 

- 6: Compute competition with NULL and pool _b_<sup>_r_+1</sup> =<sup>�</sup> _e_<sup>_π_</sup> _e_<sup>_rpr_</sup> _e_ 

- 7: **end for** 

- 8: Produce logits from the public features, receiver’s state, and receiver’s last lexical reads 

- 9: Emit the next token; if generation continues, reset private/workspace states for the next token 

# D DATA AND TRAINING 

## D.1 PAIRED RELATIONAL WORLDS 

For _n_ entities, each family fixes inventories of _n_ people, objects, and locations. Binding _B_ and location _S_ are bijections. Three permutations of each relation, two record orders, six question types, and all _n_ query sides yield 3 _×_ 3 _×_ 2 _×_ 6 _× n_ = 108 _n_ cases per family. Four local types query a relation or its inverse; the two composition types query _S ◦ B_ or its inverse. The public forms include [bind] The holder of OBJECT is PERSON. and [state] PERSON is in the LOCATION. Records contain static facts. 

The generator checks that no world is duplicated. Entity strings include multi-token values, and exact match includes the complete sequence. 

## D.2 CURRICULUM 

Each model trains in two stages. In the local stage, which lasts 2,048 updates, both fact readers can read both kinds of records, and each module receives only its own gated packet as feedback in the next round, in place of the shared broadcast. The mixed stage starts from that checkpoint with a fresh optimizer, restricts each reader to its own record type and replaces the private feedback by the shared broadcast. 

The batch size is 32. Mixed updates contain sixteen local cases and sixteen compositions, balanced across task types. The objective is 



<!-- Start of picture text -->
L  = 1 � − log  P ( yt | x, y<t ) + 0 . 1 � − log  P ( yt | x, y<t ) , (13)<br>Nv Ne<br>t∈V t∈E<br><!-- End of picture text -->

with value and EOS denominators computed across the batch. Optimization uses AdamW (Loshchilov and Hutter, 2019), ( _β_ 1 _, β_ 2) = (0 _._ 9 _,_ 0 _._ 95), _ϵ_ = 10<sup>_−_8</sup> , weight decay 0.01, norm clipping at one, and FP32 arithmetic. The mixed-stage peak learning rate is 10<sup>_−_4</sup> , with sixteen warmup updates and cosine decay to 10<sup>_−_5</sup> , shown here for a mixed stage of 2,048 updates: 



<!-- Start of picture text -->
10 − 4 u/ 16 , u ≤ 16 ,<br>lr( u ) = (14)<br>10 − 4 �0 . 1 + 0 . 9 1 + cos( π ( u 2  − 16) / 2032) � , u >  16 .<br><!-- End of picture text -->

21 

The local stage uses a peak of 3 _×_ 10<sup>_−_4</sup> : a cosine schedule over its first 256 updates (cosine denominator 496), followed by continuous decay to 3 _×_ 10<sup>_−_5</sup> . 

The main models train on 32 families per corpus for 12,288 updates (Appendix I.1), and the confirmation models on 8 families for 4,096 updates (Appendix E), which takes about 21 minutes per model with under 1 GB of allocated tensor memory. Training lengths are fixed in advance and every result uses its complete panel, so no checkpoint or subset is selected by its intervention effect. 

# E THE CONFIRMATION MODELS: FROZEN CONFIRMATION AND FURTHER ANALYSES 

This appendix collects everything measured on the confirmation models (A1, A2, B1 and B2). They have the architecture, corpora and evaluation panels of the main models and were trained on 8 families per corpus for 4,096 updates, under a plan fixed before training. Sections E.1 and E.2 report the frozen confirmation. Sections E.3–E.7 report further analyses of these models. A _lineage_ is one confirmation model together with the variants trained from its local-stage checkpoint. The main models are reported in Appendix I.1. 

## E.1 RESULTS BY RUNG 

Table 8 gives every primary count for every model. 

Table 8: The confirmation models. Accuracy is complete-answer exact match including EOS. The workspace on/off rows and all rows below them use 512 cases per model. Restoration, query noise and installation are defined in Section 3.3. Changed cases are those in which the transplant changes the native output. 

||A1|A2|B1|B2|
|---|---|---|---|---|
|Composition accuracy on the held-out split (of 2,304)|1,499|1,475|1,651|1,739|
|Composition correct, workspace on|332|332|360|404|
|Composition correct, workspace off|117|120|129|140|
|Local correct, workspace on|417|394|432|446|
|Local correct, workspace off|410|390|430|441|
|Hybrid answers_Z_ without intervention|65|56|44|25|
|Hybrid answers_Z_ after the transplant|312|317|368|374|
|Hybrid answers_Z_ with restoration|65|56|44|25|
|Hybrid answers_Z_ with query noise|303|309|359|371|
|Hybrid answers_Z_ with installation alone|311|317|367|373|
|Transplant output = the model’s output on the hybrid world|469|487|490|462|
|Restoration output = native output|512|512|512|511|
|Both read tests hold, of changed cases|356/357|377/377|397/398|421/423|



**Rung 1: dependence.** All four models fit all 3,456 training questions. On held-out worlds, composition accuracy is 64–75% and local accuracy 79–86%. Switching the workspace off lowers composition accuracy by 41–52 points and local accuracy by 0.4–1.4 points. The loss is not a net of offsetting changes: 243–277 composition answers per model flip from correct to wrong, against 13–31 in the other direction. 

**Rung 2: content.** The write-2 transplant yields the hybrid answer _Z_ in 61–73% of cases, against 5–13% without intervention. The transplanted output equals the same model’s native output on the hybrid world in 90–96% of cases, errors included, so the receiver behaves as though it had been given the hybrid world, and most misses reproduce the model’s own error on that world (Appendix H.1). On secondary panels of 128 cases, self-replacement and a transplant at the never-read write 3 leave every output unchanged. Earlier writes have smaller effects (16–27 hybrid answers at write 0 and 31–41 at write 1, against 81–96 for writes 0–2), as expected when the final read consumes content written late. A donor with the same facts in a different record order changes 13–32 outputs, which Appendix I.9 traces to the order-sensitive reader. 

22 



<!-- Start of picture text -->
(a)  Query-restoration test, 512 cases/model (b)  All 64 family contrasts > 0 (c)  Retrieval shift<br>Transplant + noise transplant − restore noise − restore native record<br>100 + native  q native rate 100 0.6<br>hybrid record<br>75 72 70 73 72 75<br>61 59 62 60 0.4<br>50<br>50<br>25 0.2<br>25 min 21.9<br>13 11 9 5<br>0<br>0 0.0<br>A1 A2 B1 B2 A1 A2 B1 B2 trans- + native + noise<br>Confirmation model (new corpus / init.) 16 families per model; bar = median plant queries<br>Hybrid-target EM (%) Family contrast (pp) Final-round read mass<br><!-- End of picture text -->

Figure 7: **The retrieval route in the confirmation models.** (a) The source packet is transplanted at write _r_ = 2; the other two conditions additionally restore, or perturb with matched norm, the receiver’s _r_ = 3 queries. Each bar covers all 512 preselected cases per model; numbers are percentages, and dotted lines show the native rate of hybrid answers. (b) Family-level differences in hybrid rate, one point per family (32 related recipients); bars mark medians and the dashed line the smallest transplant-minus-restoration difference. (c) Final-round read mass on the record needed for the hybrid answer and on the native record; thin lines are models, thick lines their mean. 

**Rung 3: mechanism.** With the transplant in place, restoring the receiver’s native queries returns the number of hybrid answers exactly to its native value in every model and recovers the complete native output in 2,047 of 2,048 cases (Figure 7a). Query noise of the same norm keeps 97–99% of the effect. Installing only the transplant-induced queries gives a hybrid rate within one case of the transplant’s in every model, and both read tests hold in 1,551 of the 1,555 cases the transplant changes (Appendix H.3). The four remaining cases are retained in every count. The final read follows the queries: its mass on the record needed for _Z_ is 0.32–0.44 under the transplant and 0.04–0.09 under restoration (Figure 7c). The effect holds in every family. The hybrid rate under the transplant exceeds that under restoration in all 64 family–initialization combinations, by at least 21.9 points (Figure 7b), and a one-sided sign test over the 32 families gives _p_ = 2<sup>_−_32</sup> _<_ 10<sup>_−_9</sup> . 

## E.2 PLAN, DATA AND TRAINING 

Before any confirmation training, we fixed two data-generator seeds and four model seeds, the 6,891,784-parameter architecture, the two-stage curriculum and its learning rates, the training length, the primary intervention site (write 2 and read 3), and the membership of all panels. No evaluation of a confirmation model was used to change any of them. 

Corpus A uses generator seed 20260923401, with model seeds 20260923411 (A1) and 20260923412 (A2). Corpus B uses generator seed 20260923402, with model seeds 20260923421 (B1) and 20260923422 (B2). Each corpus contains 8 training, 4 development, and 16 confirmation families of 432 questions each. No complete fact world is shared across the six corpus and split combinations, so the confirmation split tests recombination in new worlds under the same generating setup. Each model trains its local-stage ancestor for 2,048 updates and its mixed-stage branch for another 2,048 with a fresh optimizer and batch size 32, as described in Appendix D. 

The primary panel selects 16 eligible cases per composition direction within each of the 16 confirmation families, 512 recipients per model. Eligibility is defined by the symbolic distinction of _X_ , _Y_ and _Z_ , never by a model output, and the two initializations of a corpus use the same panel. Secondary write sites and controls each use 128 predetermined cases. 

## E.3 RUNG 1: ABLATION METHOD AND THE MEMORY-ONLY REFERENCE 

We re-ran the four confirmation models on their original OFF panels. Besides zero-OFF (Definition 1), we applied mean ablation (a task-matched mean broadcast from different worlds, per token position and round) and resample ablation (the whole broadcast of a random different-world case of the same task; three draws). Table 9 gives composition accuracy together with the memory-only reference. 

23 

Table 9: Composition OFF panels (512 cases per lineage). Memory-only: expected panel score of the Bayes-optimal predictor that sees only the receiver’s memory. Resample: mean of three draws. 

|Lineage|Native|Memory-only|Zero-OFF|Mean-OFF|Resample-OFF|
|---|---|---|---|---|---|
|A1|332|271.0|117|115|114.0|
|A2|332|271.0|120|120|108.3|
|B1|360|238.0|129|131|120.0|
|B2|404|238.0|140|118|114.3|



**Findings.** (i) Every OFF method leaves 108–140 correct, 98–163 cases below the memory-only reference; under OFF the models fall far short of what their own memory would allow. (ii) By exact match, the composition deficit holds under every ablation method in all 8 runs (four lineages, on the original panels and on unseen panels), each costing 205–293 cases. By teacher-forced sequence log-probability it holds for every method that ablates the whole answer. Mean ablation of the first answer token alone lowers the model’s confidence without changing its answer, and shows the deficit in 3 of 8 runs. (iii) On local questions, zero and mean ablation change accuracy by _−_ 14 to +17 cases, whereas resample ablation, which inserts a foreign broadcast, costs 8–76 cases. Zero-OFF remains the primary method because its outputs are constant within each information class, as Proposition 1 requires (0 violations in every run). (iv) The rung-2 verdict does not depend on the metric: exact match and teacher-forced sequence log-probability agree in all 32 comparisons (eight runs, single-packet and trajectory transplants, three-value and two-value panels). 

**Site control and a probe of the pre-read state.** Restoring the receiver’s round-2 queries instead of its round-3 queries returns 0–3 of the trajectory transplant’s changed cases to native, against 99.3–100% for round-3 restoration (site-specific in 8 of 8 runs). A ridge probe does not decode the receiver’s alternative person _→_ place assignments from the pre-read state _h_<sup>3</sup> beyond what the question cue alone gives (35.1–36.1% with _h_<sup>3</sup> , against 34.7–35.0% for the cue alone; chance 33.3%), although the same probe decodes the model’s own answer from the round-3 read with 94.0–98.5% accuracy (positive control). The state _h_<sup>3</sup> carries the native answer (57–71% for the true _X_ ). The causal test of route (b) is the decomposition of Appendix H.3, in which the broadcast changes no output once the native queries are restored. 

## E.4 RUNG 2: RELAY ON ACTUAL DONOR OUTPUTS, AND TWO-VALUE PATCHING 

The symbolic donor answer _Y_ differs from _Z_ by construction, but a model can answer the donor input wrongly, so relay is scored on the donor’s actual output. The informative cases are those in which this output is neither the native output nor _Z_ , where relay and recombination predict different strings. For the main models the transplant copies the donor in 12 of 1,994 such cases and gives _Z_ in 1,969 (Appendix I.1). For the confirmation models it copies the donor in 99 of 1,257 and gives _Z_ in 1,050. It does not raise outputs of the donor’s symbolic answer _Y_ above the native rate (202 against 204 of 2,048 on the unseen panels), and the receiver’s read mass on the record holding the donor’s value stays at or below 0.10 in every transplant condition. **Two-value patching.** With a standard donor, whose answer is also the hybrid answer, the same transplant “follows the donor” in 316–380 of 512 cases per run, the same headline as the three-value panel. Relay and recombination predict the same string in every such case, so the two-value design cannot separate them. 

Appendix E.7 scores the three-value verdict blind against lesion ground truth in trained variants in which the source can read the receiver’s memory, so that relay is available. 

## E.5 RUNGS 2 AND 3 ON UNSEEN PANELS, AND A THIRD-ENTITY CONTROL 

To repeat the 2 _×_ 2 design on unseen data, we generated two new panels, one per corpus, with the unchanged data generator of the confirmation study. Each holds 512 three-value cases from 16 families, and no complete world and no entity set is shared with any earlier training, development or confirmation data, or between the two panels. The panels and the evaluation plan were fixed before the first forward pass. The two lineages of a corpus are evaluated on the same panel, so the 2,048 cases are model–case pairs over 1,024 distinct recipients. We reran the 2 _×_ 2 design unchanged on the four confirmation models (Table 10). 

24 

Table 10: The 2 _×_ 2 design on unseen panels (512 three-value cases per lineage). Changed: the transplant changes the native output. Restore: restoring the receiver’s round-3 queries gives the native output. Query-only: installing only the transplant-induced queries reproduces the transplant output. Joint: both hold, among changed cases. 

|Lineage|Native_X_|Accidental_Z_|Transplant_Z_|Changed|Restore|Query-only|Joint|
|---|---|---|---|---|---|---|---|
|A1|352|46|332|392|512/512|508/512|388/392|
|A2|333|53|332|391|512/512|512/512|391/391|
|B1|364|64|360|392|512/512|512/512|392/392|
|B2|359|64|341|359|512/512|512/512|359/359|
|Total|1,408|227|1,365|1,534|2,048/2,048|2,044/2,048|1,530/1,534|



The unseen panels reproduce the confirmation results. The transplant yields _Z_ in 1,365 of 2,048 cases, against 227 by accident. Restoring the receiver’s native queries returns every output to native, and installing only the induced queries reproduces the full transplant in 2,044 cases. The four exceptions all come from lineage A1 and are retained. The transplanted recipient matches the model’s own native output on the hybrid world in 1,920 of 2,048 cases. 

A redirected query could in principle act as a generic disturbance that happens to land on _Z_ . The third-entity control rules this out. For forward-composition cases we chose a second donor that binds the queried object to a third person _C_ , different from the people in the recipient and the primary donor, such that _X_ , _Z_ , the third-entity hybrid answer _ZC_ and that donor’s answer are distinct. With the receiver’s memory unchanged, installing only the round-3 queries that this donor’s packet induces yields _ZC_ in 200 of 272 eligible model–case pairs (53/74, 47/74, 53/62 and 47/62 for A1, A2, B1 and B2), against 24 of 272 natively, and it reproduces the full third-entity transplant’s output in 272 of 272. The receiver’s queries therefore carry which person to look up, not merely a change of query. 

**Larger worlds.** On the eight-entity panels of Appendix I.8, the confirmation models answer 508 of 1,024 composition questions without retraining, and OFF lowers this to 120. The transplant raises hybrid answers from 77 to 513, about as many as the models answer correctly natively. Restoration returns 1,020 of 1,024 outputs to native, query-only installation reproduces the transplant in 1,021, and both hold in 798 of 804 changed cases. 

## E.6 ROUTING AT THE TRANSPLANT SITE 

**(a) Routing weights in the confirmation models.** At write 2 of the first answer token, the router puts mean weight 0.956–0.995 on the source module in every lineage and composition direction, and the source has the largest weight in every case (0/256 exceptions per lineage and direction). Scaling the source’s weight to _w_ while transplanting scales the effect: the share of the transplant effect obtained is 0.01–0.03 at _w_ = 0 _._ 01, 0.46–0.60 at _w_ = 0 _._ 3, and 1.00–1.02 at _w_ = 0 _._ 97. Setting the source’s weight to zero at write 2 lowers native composition accuracy from 333–364 to 198–236 of 512 when the weight is moved to NULL, and to 168–266 when the other weights are renormalized instead. Routing weights at write 2 vary little across inputs: their mean total-variation distance between recipient and donor (0.018–0.034) is below that between two unrelated recipients of the same task (0.023–0.038). 

**(b) Trained uniform-routing baseline (plan fixed in advance).** For each lineage we trained a uniform-routing model whose routing weights are fixed at 1 _/_ 5 on all five slots (four modules and NULL). It runs the mixed stage (same data order, schedule, and 2,048 updates) from the lineage’s own local-stage checkpoint. The local stage has no inter-module competition, so the uniformrouting model never experiences competition. The analysis and its reading were fixed before any uniform-routing checkpoint was evaluated. 

**Result.** All four lineages retain the signature (Table 11). Capability and the OFF deficit match learned routing, the transplant exceeds the accidental rate by 202–288 cases, restoration returns every changed case to native, and query-only reproduces the transplant in 1,312 of 1,315 changed cases. Broadcast use therefore holds with and without learned competition (Table 6). 

Learned routing concentrates the content in one packet. Under uniform routing the single write-2 packet yields _Z_ less often in every lineage, whereas the transplant of writes 0–2 yields _Z_ as often 

25 

Table 11: Learned routing (L, the confirmation models) versus trained uniform routing (U), 512 three-value cases per lineage. OFF deficit: native _X_ minus zero-OFF _X_ . Transplant: single write-2 packet, with the accidental (native) _Z_ count in parentheses. Restore: transplant-changed cases returned to native by round-3 query restoration. Trajectory: writes 0–2. 

||Nativ|e_X_|OFF i|deficit|T|ransp|lant_Z_|Res|tore|Traject|ory_Z_|
|---|---|---|---|---|---|---|---|---|---|---|---|
|Lineage|L|U|L|U||L|U|L|U|L|U|
|A1|352|351|222|222|332|(46)|250 (44)|392/392|309/309|342|341|
|A2|333|333|217|227|<br>332|<br>(53)|<br>308 (49)|391/391|358/358|345|349|
|B1|364|370|241|245|<br>360|<br>(64)|<br>342 (54)|392/392|373/373|361|365|
|B2|359|361|216|208|<br>341|<br>(64)|<br>265 (63)|359/359|275/275|346|352|



as under learned routing (341–365 against 342–361 of 512). This is what fixed weights predict: the source’s write-2 packet becomes one of five equally weighted terms instead of carrying a learned weight of 0.956–0.995. 

E.7 RELAY-CAPABLE VARIANTS, SCORED BLIND AGAINST LESION GROUND TRUTH 

**Design.** In the confirmation models the source never reads the receiver’s memory (typed visibility), so it has no direct access to the facts that the donor’s answer requires. We trained variants that change only what each module may read on composition rows, each on the four lineages: one mixed stage of 2,048 updates from the lineage’s local-stage ancestor with the original recipe. In _FREE_ the source reads both memories, so relay is available but not rewarded. _RECOMB_ is FREE with the source’s view of the receiver-type records resampled at random during training, so only recombination solves the task. In _SELF_ the receiver reads both memories, so it could compose without the workspace. FREE and SELF are the variants that Appendix I.4 calls “source reads both memories” and “receiver reads both memories” on the main models. A resampled record keeps its slot and person and draws its answer uniformly from the world’s four candidates. Local rows are never altered, and labels are always true. 

**Ground truth and blinding.** Independently of the protocol, inference-time lesions on the 512 three-value recipients show which memory each checkpoint’s answers come from. We resample the receiver’s own records, the source’s view of them, or the workspace (three draws each). A model _recombines_ if its output follows the resampled receiver record in at least half of the informative cases while the source lesion breaks fewer than 20%, and it _relays_ in the mirror case. The three-value verdict is _relay_ if most informative outputs copy the donor’s actual output and _recombination_ if most are _Z_ . Both rules were fixed before any forward pass on these checkpoints. The checkpoints (the variants and the four confirmation models) were coded at random, and both rules ran on the coded outputs before unblinding. 

Table 12: What each check concludes, per arm (ranges over 4 lineages; 512 three-value recipients per checkpoint). AFGW denotes the four confirmation models. Informative: cases in which the donor’s actual output is neither native nor _Z_ and the transplant changes the output. Lesion columns count (correct case, draw) pairs over three draws: for the receiver and source lesions, pairs whose resampled record differs from the truth (source breaks are out of the same pairs); for the workspace lesion, pairs <u>whose donor answer differs.</u> 

||native|zero-OFF|three-value|transplant (S|, write 2)|le|sion ground tru|th|verdict|
|---|---|---|---|---|---|---|---|---|---|
|Arm|comp.|comp.|informative|copies dono|r<br>_Z_|follows receiver|source breaks|workspace breaks|= truth|
|AFGW|333–364|116–143|285–313|15–30|251–265|722–783 / 744–821|0|653–704 / 861–936|4/4|
|FREE|338–365|121–165|290–315|19–26|236–272|722–792 / 751–824|1–6|653–705 / 873–940|4/4|
|RECOMB|343–367|119–148|304–326|19–29|248–273|728–794 / 764–827|1–2|650–710 / 883–951|4/4|
|SELF|335–364|113–138|299–309|21–31|241–267|713–787 / 744–828|0|662–692 / 865–941|4/4|



**When relay is available, all four lineages still recombine.** By lesion ground truth (Table 12), FREE computes its answers from the receiver’s memory in 4/4 lineages: under the receiver lesion the output follows the resampled record in 722–792 of 751–824 informative pairs, while the source lesion breaks 1–6. RECOMB and SELF do the same, and so do the confirmation models, for which the source lesion is an exact no-op. The three-value verdict says recombination for every one of these 16 checkpoints, on both the single-packet and the trajectory transplant, and so agrees with the 

26 

blind ground truth in 16/16. Because all 16 recombine, this agreement shows that the check does not call relay where there is none. Appendix I.6 shows the complementary property, that it reports relay where relay occurs. OFF (zero, mean and resample) shows a deficit and the two-value transplant shows content transfer (356–404 of 394–426 eligible cases) in all 16, as in the main results. Read-3 restoration returns 6,159 of the 6,164 changed cases to native. 

**A receiver that could bypass the workspace still uses it.** Zero-OFF costs 214–246 of 512 compositions, the transplant gives _Z_ in 241–267 of 299–309 informative cases, and the workspace lesion breaks 662–692 of 865–941 correct answers. Although its receiver can read both memories, training from the local-stage ancestor still makes it key its own memory on the broadcast person, as the confirmation models do. Use of the workspace is thus learned even where the architecture makes it optional. 

# F INTERVENTION DEFINITIONS AND METRICS 

## F.1 EXTENDED PROTOCOL DESCRIPTION 

**Proof of Proposition 1.** Fix a generated token _t_ and apply OFF (Definition 1): every module receives _b_<sup>_r_</sup> = 0 in every round. The receiver’s feedback input _fo_<sup>_r_=</sup><sup>_W_</sup> _o_<sup>_f_[</sup><sup>_hr_</sup> _o_<sup>;</sup><sup>_g_; 0] and query</sup><sup>_q_</sup> _o_<sup>_r_then depend</sup> only on ( _h_<sup>_r_</sup> _o_<sup>_, ut, g_).Its reads depend only on that query and on the records of its own bank</sup><sup>_Bo_, each of</sup> which is encoded independently of every other record. Its update _h_<sup>_r_</sup> _o_<sup>+1</sup> depends only on _h_<sup>_r_</sup> _o_<sup>,</sup><sup>_ut_,</sup><sup>_g_,</sup><sup>_f_</sup> _o_<sup>_r_,</sup> and those reads. By induction over _r_ from _h_<sup>0</sup> _o_<sup>= 0, both</sup><sup>_h_4</sup> _o_<sup>and the receiver’s final lexical reads are</sup> functions of ( _ut, g, Bo_ ). The other modules’ states, packets, and routing weights are still computed, but under OFF they reach the receiver only through broadcasts that are zeroed on receipt. The head uses only _g_ , _h_<sup>4</sup> _o_<sup>,</sup><sup>_ut_, and the receiver’s final lexical reads, and greedy decoding is deterministic, so</sup> token _t_ is a function of ( _ut, g, Bo_ ). Here _g_ depends only on the question, and _ut_ depends only on the question and the tokens generated before _t_ . Induction over tokens, with the receiver fixed by the question type, shows that the complete sequence, including EOS, is a function of the question and _Bo_ . 

**Corollary 1** (Memory-only ceiling) **.** _Partition any panel (fixed evaluation set) of n cases with answers yi into classes κ of cases with the same question and the same Bo. OFF answers all cases of a class identically, so OFF accuracy is at most the memory-only ceiling n_<sup><u>1</u></sup> � _κ_<sup>max</sup><sup>_a |{i∈κ_:</sup><sup>_yi_=</sup><sup>_a}|._</sup> _Over a distribution of inputs, it is at most the accuracy of the Bayes-optimal predictor that sees only the question and Bo._ 

**Proof of Corollary 1.** Within a class of cases with the same question and the same _Bo_ , OFF produces one output, which is correct for at most the cases whose answer equals it; the best case is the most frequent answer of the class. Summing over classes gives the panel bound. For a distribution, the same argument conditional on the question and _Bo_ gives at most max _a P_ ( _y_ = _a |_ question _, Bo_ <u>),</u> whose expectation is the accuracy of the Bayes-optimal receiver-memory-only predictor. 

**How far the models fall below it.** As the memory-only reference we use the expected score of the Bayes-optimal predictor that sees only the question and the receiver’s memory, which is 271.0 (corpus A) and 238.0 (corpus B) of the 512 composition cases. The main models answer 490–508 of these cases natively and 108–137 with the workspace off (21–27%, against 46–53% for the reference), 119–147 cases below the reference (Appendix I.1). The confirmation models answer 332–404 natively and 117–140 with the workspace off, 98–154 cases below it (Appendix E.3). For local questions the receiver’s memory determines the answer, and local accuracy barely changes under OFF. The trained models thus route composition information through the workspace, and they depend on it beyond what the architecture requires. 

**Routes.** Figure 8 traces the running example of the main text, a real case from the primary panel, through the model. In the primary intervention the transplanted packet enters the computation only through _b_<sup>3</sup> , which reaches the output by two routes. Along route (a), _b_<sup>3</sup> changes the receiver’s round-3 queries and hence its reads, which enter the output head and the receiver’s final state. Along route (b), _b_<sup>3</sup> enters the receiver’s final state directly. The other modules’ round-3 updates only produce _b_<sup>4</sup> , which nothing reads. 

**What the controls match.** Contextual and lexical reads share their queries, so the read tests address them together. Query noise matches the size of the query change that restoration makes, measured by 

27 



<!-- Start of picture text -->
Three-value transplant : “Where is football?” Routes from the packet to the output<br>(a) retrieval route<br>Donor  ( B 1 , S 0) Recipient  ( B 0 , S 1)<br>E 1: football  �→ Bill E 1: football  �→ Jeff qo 3 Read( Bo )<br>E 2: Bill  �→ kitchen E 2: Jeff  �→ room restore: qo 3 ← q o, 3 nat<br>packet  p 2 1 replace b 3 E 2: Bill  �→ hospital p 2 1 b 3 noise: ∥qo 3 ϵ∥ + matched ϵ , head<br>answer  Y = kitchen at  r =2 answer  X  = roomqueried with “Bill” b 4 (from  r =3<br>Possible recipient outputs writes) is neverread: unused (b) direct state route h 4 o<br>observed: 95.1–99.8%<br>X =  room Y =  kitchen Z =  hospital<br>Restore severs (a), leaves (b) open: Z drops to the native rate<br>transplant ignored donor answer relayed content  ×  own memory and 2,047/2,048 native outputs return.<br>Noise of equal norm at the same site keeps 92.9–96.9% of the<br>X, Y, Z are pairwise distinct, so Z is neither relay nor no-op. effect.<br><!-- End of picture text -->

Figure 8: **The content and mechanism tests on a real case from the primary panel.** Left: the donor’s write-2 packet from the binding reader replaces the recipient’s. Room ( _X_ ), kitchen ( _Y_ ), and hospital ( _Z_ ) indicate an ignored transplant, relay, and recombination. Right: the packet reaches the output only through _b_<sup>3</sup> , either via the receiver’s round-3 queries and reads (route a) or directly via its final state (route b). Restoration closes route (a) and leaves route (b) open. 

its Euclidean norm. The third-entity control of Appendix E.5 matches its kind: a query redirected to a different person yields that person’s answer. 

## F.2 WORLDS, PACKET SITES, AND EXACT TARGETS 

For a forward composition, write the donor world ( _B_ 1 _, S_ 0), the recipient world ( _B_ 0 _, S_ 1) and the hybrid world ( _B_ 1 _, S_ 1), with answers _Y_ , _X_ and _Z_ . The primary panel requires the three to be pairwise distinct. For a reverse composition the two relations exchange roles. One symbolic interpreter computes every target from the records. 

The transplant acts on the source module on the first answer token, at one or more writes in _{_ 0 _,_ 1 _,_ 2 _}_ . It replaces the entire 640-dimensional packet, after key construction and before pooling, with the donor’s own activation. Other packets and the current routing scores are left as they are, later states are recomputed, and generation proceeds without intervention after the first answer token. 

## F.3 NATIVE-QUERY RESTORATION AND ITS NOISE CONTROL 

Restoration overwrites the receiver’s read queries at every round after the earliest intervened write with the queries recorded on the same recipient input without intervention: 



<!-- Start of picture text -->
qoh k ← q oh, k native , k >  min  W, h ∈{ 1 ,  2 }, (15)<br><!-- End of picture text -->

where _W_ is the set of intervened writes. For the primary site ( _W_ = _{_ 2 _}_ ), only the final read at _k_ = 3 is restored. Only the queries are overwritten. Private states, records, source packets and the output head are recomputed. 

The noise condition keeps the transplant and moves the receiver’s query � _qh_<sup>_k_along a seeded random</sup> unit direction � _ϵ_<sup>_k_</sup> _h_<sup>by the distance that restoration moves it:</sup> 



<!-- Start of picture text -->
qh, k noise = q � h k +  ∥q h, k native − a h k∥ 2 � ϵk h , (16)<br><!-- End of picture text -->

where _a_<sup>_k_</sup> _h_<sup>is the query that restoration replaces.The distance is measured for each example, round</sup> and head. 

## F.4 CONTENT AND IMPLEMENTATION CONTROLS 

Five controls accompany the transplant. Self-replacement shows that the intervention itself changes nothing. A donor that holds the same facts in a different record order keeps the relations and changes the ordered reader’s input. An irrelevant-source change keeps the facts that a local question needs and alters the other memory. A transplant at write 3 tests a site that nothing reads. Packet noise replaces the difference between the donor’s and the recipient’s packet with random directions of the same norm, separately in the control block and in each lexical block. Block-isolation conditions transplant only the control block or only the lexical blocks (Appendix I.1). 

28 

## F.5 METRICS 

All quantities use the full preselected panel, including cases that the model answers wrongly without intervention. The hybrid rate is exact match to _Z_ followed by EOS. Hybrid agreement is identity with the same model’s native output on the hybrid world, errors included, and asks whether the receiver behaves as if it had been given the hybrid world. Native recovery is identity with the unperturbed output. Read mass is the weight that a read places on the record that the native or the hybrid answer requires, with the NULL mass kept in the total. 

# G THREE-RECEIVER VARIANT 

## G.1 DESIGN AND EVALUATION 

GWT’s broadcast is meant to be globally available. To test this property directly, we trained a separate variant with one source module that reads object _→_ person bindings and three receivers that read person _→_ location, person _→_ color, and person _→_ access mappings. One transplanted source packet therefore implies a different hybrid answer at each receiver. We trained two initializations (seeds 106101 and 106102) with answer-only loss. 

**Evaluation.** Rung 4 is evaluated with the source’s single write-2 packet, donors whose maps differ from the recipient’s, a panel of 512 joint episodes from four new families fixed in advance, and rung 3 per receiver (Section 5.4; full results in Appendix I.3). With such donors the donor’s answers differ from the hybrid answers, so the test separates relay from recombination at each receiver. A separate selectivity test transplants the source’s whole write trajectory with donors that share the recipient’s maps: changing one receiver’s mapping, or cutting one receiver’s input, leaves the other two receivers’ outputs unchanged (zero changes in 1,024 comparisons per condition and seed). 

## G.2 ARCHITECTURE, DECODING SCHEDULE, AND TRAINING 

Each module reads its own typed memory. Four rounds process the shared question, and each receiver obtains private cached answer features and lexical reads, from which its later tokens are decoded, so no receiver’s answer tokens re-enter the shared rounds or reach another receiver. Each family uses four entities, two deranged choices for each of the four relation maps, two record orders, and four query sides, which gives 2<sup>4</sup> _×_ 2 _×_ 4 = 128 joint episodes per family. A joint episode requires three complete answers, and eight training families yield 1,024 joint episodes. Local and mixed stages each use 2,048 updates with batch size 32 and final-answer losses, and the mixed stage combines sixteen local questions with sixteen joint episodes. The evaluation transplants write 2 alone, writes 0 and 1 alone as controls, and the trajectory of writes 0–2. Write 3 is never read. 

# H ANALYTICAL PROPERTIES OF THE INTERVENTION DESIGN AND THE QUERY-ONLY TEST 

## H.1 FIDELITY VERSUS HYBRID RATE 

A transplant can miss the hybrid answer _Z_ for two reasons. The content may not have been used, or it was used and the model errs on the hybrid world as it does without any intervention. The two are told apart by comparing the transplanted output with the same model’s native output on the hybrid world. If _t_ transplanted outputs equal _Z_ and _a_ equal the model’s hybrid-world output, then at least _a − t_ of these agreements are errors that the model also makes natively. For the confirmation models (Table 8) this accounts for at least 537 of the 677 misses (157, 170, 122 and 88 per model), so the hybrid rate there is limited mainly by task accuracy. For the main models the transplanted output equals the hybrid-world output in 2,021 of 2,048 cases (Appendix I.1). 

29 

## H.2 FIRST-TOKEN EQUIVALENCE UNDER PER-TOKEN RESETS 

**Proposition 2** (First-token equivalence) **.** _Assume deterministic greedy decoding, the base model’s per-token reset of all private and workspace states, unchanged input memories, and an intervention I that acts only during the first generated token. Then the first token after the intervention equals the native first token if and only if the complete generated sequences, including EOS, are equal._ 

_Proof._ If the first tokens agree, the next computation has the same prefix, question and memories. The reset states are identical and no intervention remains, so the next token is identical. Induction over tokens gives the same sequence. The converse is immediate. 

Rungs 2 and 3 intervene on the first answer token only, so a recovered first token is a recovered complete sequence. The three-receiver variant decodes from private caches and is evaluated on complete answers directly (Appendix G). 

## H.3 NECESSITY, SUFFICIENCY, AND INTERACTION 

Consider the first answer token and the write at _r_ = 2, followed by the receiver’s read at _r_ = 3. Let ( _b_ native _, q_ native) be the native broadcast and queries of the recipient and ( _b_ trans _, q_ trans) the values that the transplant produces in that same recipient. The receiver’s two queries are taken together. Table 13 gives the four conditions. 

Table 13: The four conditions at the receiver’s final read. The index gives the broadcast and the queries (0 native, 1 transplanted). 

|Index|Condition|Broadcast|Retrieval queries|
|---|---|---|---|
|00|Native|_b_native|_q_native|
|11|Transplant|_b_trans|_q_trans|
|10|Restoration|_b_trans|_q_native|
|01|Installation (query-only transplant)|_b_native|_q_trans|



Installation and restoration override only the receiver’s queries. The private state, the memory records, the output head and all later steps are recomputed, and both contextual and lexical retrieval run on the overridden queries. 

**Proposition 3** (Exact factorial decomposition) **.** _For any scalar response mij of these four runs,_ 

_m_ 11 _− m_ 00 = ( _m_ 01 _− m_ 00) + ( _m_ 10 _− m_ 00) + ( _m_ 11 _− m_ 10 _− m_ 01 + _m_ 00) _._ (17) 

_The three terms are the change due to the queries alone, the change due to the broadcast at the native queries, and their interaction._ 

The identity holds by cancellation. It shows why two tests are needed. Restoration measures the second term and so tests whether redirected retrieval is necessary. Installation measures the first term and so tests whether it is sufficient. A response such as _m_ ( _b, q_ ) = _bq_ would pass under restoration and fail under installation. 

**Results.** For the main models, restoration returns the native output in 2,047 of 2,048 cases, installation reproduces the transplant’s output in 2,047, and both hold in 2,013 of the 2,015 cases the transplant changes (Table 14). For the confirmation models (Table 8), installation yields 311, 317, 367 and 373 hybrid answers of 512, against 312, 317, 368 and 374 for the transplant, and both tests hold in 1,551 of 1,555 changed cases. In the decomposition of the hybrid rate, the term due to the broadcast at the native queries is zero in every model, and the interaction is at most one case in 512. Redirected queries are therefore necessary and sufficient for the change of output. Appendix E.5 repeats the design on unseen panels. 

30 

## H.4 ORDER SENSITIVITY 

AFGW’s reader favors the last matching record. With a gate _ma ∈_ [0 _,_ 1] for record _a_ and its tokenweighted value _V_<sup>¯</sup> _a_ , the read is _R_ =<sup>�</sup> _a_<sup>_wa_¯</sup><sup>_Va_with</sup><sup>_wa_=</sup><sup>_ma_</sup> � _j>a_<sup>(1</sup><sup>_−mj_).Swapping two adjacent</sup> records _a_ and _b_ changes the read by 



<!-- Start of picture text -->
R swap  − R original =  T mamb (  V ¯ a − V ¯ b ) , T = � (1  − mj ) , (18)<br>j after both<br><!-- End of picture text -->

and leaves all other record weights and the NULL mass unchanged. Reordering therefore matters only when two records both match the query and hold different values. A reader that weights records by a softmax over record scores, with a fixed NULL option, is invariant to record order by construction. Appendix I.9 trains such a reader, and the mechanism is unchanged. 

# I EXPERIMENTS ON THE MAIN MODELS, THEIR VARIANTS AND OTHER SYSTEMS 

This appendix reports the main models, their variants and the other systems of the main text, in the order of Section 5. Table 4 in Appendix A lists the question each experiment answers. Analyses of the confirmation models are in Appendix E. Where an experiment’s panels and analysis were fixed before its checkpoints were evaluated, its section says so. Models that share a corpus share its data order, and every count is given as _k/n_ . 

## I.1 MAIN MODELS: TRAINING AND COMPLETE RESULTS 

**Models.** The main models are A3 and A4 (corpus A) and B3 and B4 (corpus B). Their architecture is that of the confirmation models, unchanged. Training adds 24 families per corpus, drawn from the same word pools, to the eight training families of the confirmation models, and runs for 12,288 updates, against 4,096 for the confirmation models. Within a corpus the two models share data order and differ only in initialization. They are evaluated on the primary panels of the confirmation study (512 three-value cases per corpus), at its primary site (write 2 and read 3 on the first answer token) and with its metrics, and the panels and the analysis were fixed before the first evaluation. A second panel of 512 three-value cases per corpus, built from new worlds, repeats every test. 

Table 14: Main models on the primary panel and on the second panel (512 three-value cases per model). Accidental _Z_ : the native output equals _Z_ . Changed: the write-2 transplant changes the native output. Restore: restoring the receiver’s round-3 queries gives the native output. Query-only: installing only the transplant-induced queries reproduces the transplant output. Joint: both hold, among changed cases. 

|Panel|Model|Native_X_|OFF_X_|Accidental_Z_|Transplant_Z_|Changed|Restore|Query-only|Joint|
|---|---|---|---|---|---|---|---|---|---|
|Primary|A3|490|137|2|487|501|511/512|512/512|500/501|
||A4|505|124|3|496|500|512/512|511/512|499/500|
||B3|503|119|1|496|505|512/512|512/512|505/505|
||B4|508|108|3|511|509|512/512|512/512|509/509|
||Total|2,006|488|9|1,990|2,015|2,047/2,048|2,047/2,048|2,013/2,015|
|Second|A3|496|107|5|481|491|511/512|512/512|490/491|
||A4|502|128|5|501|500|512/512|512/512|500/500|
||B3|492|126|4|482|500|512/512|511/512|499/500|
||B4|508|100|1|505|510|512/512|512/512|510/510|
||Total|1,998|461|15|1,969|2,001|2,047/2,048|2,047/2,048|1,999/2,001|



The following counts are for the primary panel unless stated. 

**Rung 1.** Local accuracy is 2,027 of 2,048 natively and 2,011 under OFF (changes of 0, 4, 12 and 0 questions per model). The composition deficit is 353 to 400 cases per model, and OFF accuracy is 119 to 147 cases below the memory-only reference (Appendix F.1). 

**Rung 2.** Natively the 2,048 outputs are _X_ in 2,006 cases, _Y_ in 17, _Z_ in 9 and something else in 16. After the transplant they are _Z_ in 1,990, _Y_ in 20, _X_ in 15 and something else in 23. Among the 1,994 changed cases in which the donor’s actual output is neither the native output nor _Z_ , the transplant copies the donor in 12 and gives _Z_ in 1,969. The transplanted recipient gives the model’s 

31 

own output on the hybrid world in 2,021 of 2,048 cases (508, 499, 503 and 511). Self-replacement and a transplant at the never-read write 3 leave all 2,048 outputs unchanged. Transplanting only the lexical blocks of the packet yields _Z_ in 1,741 cases, against 41 for the control block alone. 

**Rung 3.** Under restoration the number of _Z_ outputs equals the native number in every model (2, 3, 1 and 3). Matched-norm query noise leaves _Z_ in 1,890 cases, which is 92.9–96.9% of the transplant effect per model, and returns 16 of the 2,015 changed cases to native. The transplant of writes 0–2 changes 2,026 outputs. Restoring the round-2 queries returns none of them to native, and restoring the round-3 queries returns 2,025. The final read’s mass on the record needed for _Z_ is 0.006–0.009 natively and 0.52–0.63 under the transplant, and its mass on the record needed for _X_ falls from 0.69– 0.76 to 0.007–0.019. Restoration gives the native values and query-only installation the transplant values. On the 550 cases whose hybrid chain (the object, the person and the location that the question links) never occurs in the training pool, the transplant changes 534 outputs and restoration returns all 534 to native (526 of 527 on the second panel). Native accuracy on the 534 cases whose own chain never occurs in training is 517. 

**Third-entity control.** Installing only the round-3 queries induced by a second donor that names a third person yields that person’s hybrid answer in 572 of 586 cases, against 2 natively, and gives the same output as that donor’s full transplant in 586 of 586 (633 of 660, against 7, and 659 of 660 on the second panel). 

## I.2 A HEAD WITHOUT THE DIRECT LEXICAL READ 

AFGW’s output head adds the receiver’s final lexical read to the logits directly (Eq. 12), which could favor a mechanism that runs through retrieval. This section removes that term. 

**Models.** For each main model (Appendix I.1) we trained a matched model with the same seed, corpus and training whose output head has no direct lexical-read term. Panels and analysis were fixed before the first evaluation. 

**Results.** The four models answer 2,035 of 2,048 composition questions on the primary panels, and 483 with the workspace off. On a separate unseen panel their composition accuracy is 97.83–100% in every model and direction, transplanting the source’s writes 0–2 yields _Z_ in 2,021 of 2,048 cases (503–509 of 512 per model), and restoration and installation at reads 1–3 both hold in 2,016 of the 2,027 changed cases (98.8–100% per model). 

**Where the content is read.** Table 15 compares the two heads under the same transplant, on the cases of the primary panels whose hybrid chain never occurs in training. A chain is the object, the person and the location that a composition question links. With the direct term, restoring the final read returns every changed case to native. Without it, restoring reads 1–3 returns 546 of 547, and the final read alone returns 487. The read spreads over rounds when the direct term is removed, and the protocol detects this shift in where content is consumed. This head is therefore tested with the source’s three packets and the receiver’s reads 1–3. 

Table 15: Rung 3 for the two output heads under the transplant of writes 0–2, on the cases of the primary panels whose hybrid chain never occurs in training, pooled over the four models of each head. Changed: the transplant changed the native output. Restore and noise: changed cases returned to native. 

|Head|Site|Changed|Restore|Noise|
|---|---|---|---|---|
|with the direct term (main models)|read 3|541/550|541/541|1/541|
|without it|reads 1–3|547/550|546/547|2/547|
|without it|read 3 alone|547/550|487/547|—|



32 

## I.3 RUNG 4: SINGLE-PACKET THREE-RECEIVER EVALUATION 

**Design.** Two three-receiver checkpoints (seeds 106101 and 106102), a panel of 512 joint episodes from four new families fixed in advance, and donors whose maps differ from the recipient’s. The three receivers hold locations, colors, and access rights. We transplant the source’s write-2 packet alone (the single-packet condition), writes 0 or 1 alone, and the trajectory of writes 0–2. Because this variant computes the workspace once on the prefix and decodes each receiver from a private cache, every prefix intervention persists through the whole answer of every receiver, and the three receivers consume one shared broadcast. Write 3 is never consumed (a write-3 transplant leaves all outputs native, 512/512). 

Table 16: Joint outcomes (all three receivers; 512 episodes per seed). Accidental: native joint output equals the hybrid answers. Donor copy: <u>joint output equals the donor’s actual joint output.</u> 

|Seed|Native|Accidental|Write 2|Writes 0–2|Write 0|Write 1|OFF|
|---|---|---|---|---|---|---|---|
|106101|458|20|448|458|20|20|25|
|106102|416|12|412|416|12|12|80|



**Joint results.** The single write-2 packet yields all three hybrid answers jointly in 448/512 and 412/512 episodes; writes 0 or 1 alone stay at the accidental rate (Table 16). The donor’s joint output is copied in 0/512 episodes under every transplant. Under the trajectory transplant, all 512 joint outputs equal the model’s own outputs on the hybrid world in each seed, errors included, while joint correctness is 458 and 416 of 512. In each receiver’s donor-informative cases, donor copies number 0/156, 0/392, and 0/276 (106101) and 4/192, 0/376, and 8/300 (106102). OFF leaves 25/512 and 80/512 jointly correct; the memory-only ceiling is 256/512, and OFF outputs are constant within every ceiling group. 

Table 17: Rung 3 per receiver under the write-2 packet (analysis fixed in advance). Changed: the transplant changes that receiver’s output. Restore: restoring the receiver’s round-3 queries gives its native output. Query-only: installing only the induced round-3 queries reproduces the transplant output. Noise: matched-norm noise gives the native output. Last column: hybrid answers within the receiver’s _X/Y_ _<u>/Z</u>_ -distinct cases. 

|Seed|Receiver|Changed|Restore|Query-only|Noise|_Z_, distinct cases|
|---|---|---|---|---|---|---|
|106101|location|482/512|482/482|472/482|0/482|132/160|
|106101|color|480/512|480/480|480/480|0/480|348/384|
|106101|access|476/512|476/476|476/476|1/476|260/288|
|106102|location|496/512|496/496|490/496|2/496|132/160|
|106102|color|496/512|496/496|480/496|0/496|316/384|
|106102|access|496/512|496/496|496/496|0/496|256/288|



**Rung 3 per receiver.** Read 3 feeds only the patched receiver, so a per-receiver test is exact: patching one receiver leaves its two siblings’ first-token logits, cached features, lexical reads, and full outputs bitwise unchanged (512/512 for every receiver and seed). Restoration and query-only installation jointly hold in 96.8–100% of changed cases for all three receivers in both seeds (Table 17). 

These results establish breadth for a workspace that is computed once per input and read by three receivers. 

## I.4 TRAINING DECIDES WHO COMPUTES: MATCHED VARIANTS AND A LEARNED RELAY 

**Matched variants.** For each main model we trained three variants from the same local-stage checkpoint, with the same data order and the same 12,288-update budget. In the first, the routing weights are fixed at 1 _/_ 5 on the four modules and NULL. In the second, the receiver reads both memories on composition questions, so it could answer without the workspace. In the third, the source reads both memories, so it could compute the answer and send it. All twelve models are reported (Table 18). 

33 

Table 18: Matched variants on the primary panel, pooled over four models (2,048 three-value cases). Accid. _Z_ : the native output equals _Z_ . One packet: the write-2 transplant. Writes 0–2: all three source packets. Joint: restoration and query-only installation both hold, among the outputs the one-packet transplant changes. 

|Models|Native_X_|OFF_X_|Accid._Z_|One packet_Z_|Writes 0–2_Z_|Joint|
|---|---|---|---|---|---|---|
|Main models|2,006|488|9|1,990|2,001|2,013/2,015|
|Uniform routing|2,001|495|15|1,835|2,001|1,890/1,914|
|Receiver reads both memories|2,002|458|14|1,991|2,001|2,010/2,012|
|Source reads both memories|2,000|508|11|1,991|1,996|2,013/2,015|



All variants match the main models in accuracy, depend on the workspace and recombine. Under uniform routing a single packet yields _Z_ less often (1,835 against 1,990 of 2,048), whereas the three-packet transplant yields _Z_ equally often, so learned routing concentrates the content in one packet (Appendix E.6). On the second panel the joint counts are 1,874 of 1,902 (uniform routing), 1,996 of 2,000 (receiver reads both) and 2,001 of 2,005 (source reads both). 

To see whose memory the answer is computed from, we resampled one module’s records at inference (three fixed draws per recipient, counting the 4,650 draws whose symbolic answer changes). Where the source reads both memories, the output follows the answer implied by the changed receiver memory in 4,578 draws. Changing the source’s copy of the same facts leaves the output identical to the native one in 4,626 draws and makes it follow the changed copy in 33. Where the receiver reads both memories, the output follows its changed memory in 4,569 draws. 

**Recombination without the local stage.** The variants above start from a local-stage checkpoint (Appendix D). We also trained the two variants that read both memories from random initialization, with composition questions from the first update and the same 12,288-update budget (eight models, both initializations of each corpus). They recombine as well. They answer 500 to 512 of 512 questions on each panel, and 97 to 142 with the workspace off. Under the transplant of writes 0–2 they give the hybrid answer in 501 to 512 cases and the donor’s answer in at most 7, and at inference their output follows the changed memory of the receiver in 9,253 of 9,300 draws. 

**A learned relay.** With the output head that has no direct lexical read (Appendix I.2), we trained a pair of models from the same local-stage checkpoint (the first initialization of corpus A), with the same data order and budget. In both, the source reads both memories. In the relay-trained model, the receiver’s records of the answer type are resampled independently on every composition training example, with the question and the answer label unchanged, so the receiver’s memory carries no information about the answer and only the source can compute it. In the control, the receiver’s records are intact. No packet content and no output is set to relay, and at evaluation both models see intact memories. 

Table 19: Relay-trained models and their control (512 three-value cases per panel) under the transplant of the source’s writes 0–2. Resampled: the share of composition training examples on which the receiver’s records are resampled. Corpus, init.: the corpus and its first or second initialization. _Y_ / _Z_ : outputs equal to the donor’s answer and to the hybrid answer. Read tests: restoration and query-only installation at reads 1–3 both hold, among the outputs that the transplant changes. 

|Model|Resampled|Corpus, init.|Panel|Native_X_|OFF_X_|_Y_ /_Z_|Read tests|
|---|---|---|---|---|---|---|---|
|Relay-trained|100%|A, 1|primary|511|45|511 / 0|0/511|
|Relay-trained|100%|A, 1|second|511|57|511 / 0|0/512|
|Relay-trained|25%|A, 1|primary|512|68|511 / 1|0/512|
|Relay-trained|25%|A, 1|second|512|89|512 / 0|0/512|
|Relay-trained|25%|B, 1|primary|512|77|512 / 0|0/512|
|Relay-trained|25%|B, 1|second|508|66|508 / 2|0/511|
|Relay-trained|25%|A, 2|primary|495|105|482 / 18|0/503|
|Relay-trained|25%|A, 2|second|500|102|478 / 17|0/505|
|Relay-trained|25%|B, 2|primary|475|83|433 / 39|9/495|
|Relay-trained|25%|B, 2|second|482|68|428 / 44|7/498|
|Control|0%|A, 1|primary|512|121|0 / 512|512/512|
|Control|0%|A, 1|second|512|139|0 / 512|512/512|



34 

The two models cannot be told apart by accuracy, and both depend on the workspace (Table 19). The transplant gives opposite verdicts: the relay-trained model outputs the donor’s answer and the control the hybrid answer. Resampling one module’s records at inference confirms both verdicts (1,171 draws whose symbolic answer changes, primary panel). In the relay-trained model the output follows the changed copy of the source in 1,168 draws and the changed memory of the receiver in none. In the control it follows the changed memory of the receiver in 1,171 draws and the changed copy of the source in none. The read tests separate the two models as well. In the relay-trained model, restoring the receiver’s native queries returns none of the changed outputs to native, as expected when content does not act through the receiver’s retrieval. 

**A standard patch does not tell the two models apart.** On a further panel of 512 held-out recipients we ran the same transplant with two kinds of donor. On this panel the relay-trained model and the control answer 512 and 510 questions, and 90 and 119 with the workspace off. A standard donor differs from the recipient only in the source’s facts, so its answer is also the hybrid answer. With it, the output becomes the donor’s answer in 512 of 512 cases in both models. With a three-value donor on the same recipients, the relay-trained model gives _Y_ in all 512 cases and the control gives _Z_ in all 512. The patch, its site and the models are the same in both designs. Only the choice of donor differs, and only the three-value donor shows which module computes. 

**Relay needs little pressure.** We repeated the relay training with the receiver’s records resampled on a random 25% of the composition training examples and intact on the rest, from both initializations of each corpus. All four models relay, and all fail without the workspace (Table 19). Two give the donor’s answer in at least 508 of 512 cases, as the first model does. The other two give it in 428 to 482 cases and the hybrid answer in 17 to 44. At inference the output of the four follows the changed copy of the source in 4,441 of 4,650 draws and the changed memory of the receiver in 172, and a standard patch moves all four to the donor’s answer (473 to 512 of 512 cases). With the receiver’s memory reliable on three in four of these training examples, the source computes most or all of the answers. 

## I.5 A TRAINED WORKSPACE MODEL WHOSE BROADCAST GOES NEARLY UNUSED 

The verification gap would be empty if a trained model always used the workspace it was given. This section gives a concrete case in which it does not. The case also shows what AFGW’s two boundaries are for. 

**Design.** The single-reader model has the kinds of component that AFGW has: four recurrent modules, four rounds per generated token with all states reset at every token, a record memory read by learned queries, a competitive write with a NULL option, and a broadcast that every module receives in the next round and that enters the reader’s queries. It differs in two respects. A single module reads all records, so a composition can be answered without any information crossing between modules. And the output head reads the workspace directly, in addition to the reader’s lexical reads. The workspace has two slots, a goal slot set from the question and an evidence slot into which the modules’ proposals are pooled by competition. The evidence slot is the broadcast. The model has 5,868,166 parameters. 

**Task and models.** Inputs are narratives of 6 or 12 sentences in which people move between places and pick up objects (“Anna went to the bathroom.”, “Anna picked up the milk.”). Direct questions ask where a person is. Composition questions ask where an object is, which needs its holder and then the holder’s last location. We trained two models (seeds 39101 and 39102), each from a pretrained checkpoint, for 8,315 and 8,319 updates on 42,220 examples that include the 512 training families of this task. The update counts, the panels and the conditions below were fixed before training. Each model answers all 2,048 questions of each of two held-out panels of 128 families, so 8,192 of 8,192 in all. Half of the questions in each panel are compositions. 

**Tests.** On the first 32 families of each panel (512 cases per model and panel, half of them compositions) we applied the two tests that need no second memory. For rung 1 we zeroed what the modules receive from the workspace in every round and at every generated token, either the broadcast alone or the broadcast and the goal slot together. For rung 2 we replaced the broadcast that the modules receive in all four rounds of the first answer token with the broadcast recorded on a donor input. The donor is the same narrative with the other person or object queried. Its answer differs from the recipient’s. This tests whether the recipient’s output follows the donor’s answer. A further condition zeroes the workspace where the output head reads it. 

35 

Table 20: The single-reader workspace model (two models, two panels of 512 cases each). Correct: complete answer and EOS, of 1,024 cases per model. Compositions: correct composition answers, of 1,024 over both models. Unchanged: outputs identical to the native output, of 2,048 over both models. 

|Condition|Model 1|Model 2|Compositions|Unchanged|
|---|---|---|---|---|
|No intervention|1,024|1,024|1,024|—|
|Broadcast to the modules zeroed|1,024|1,024|1,024|2,048|
|Broadcast and goal to the modules zeroed|1,023|994|994|2,011|
|Donor broadcast to the reader, four rounds|1,024|1,024|1,024|2,048|
|Donor broadcast to all modules, four rounds|1,024|1,024|1,024|2,048|
|Matched-norm noise in place of the donor broadcast|1,024|1,024|1,024|2,048|
|Workspace zeroed at the output head|860|783|917|1,643|
|Zeroed for the modules and at the output head|832|702|855|1,534|



**Results.** Both models answer every case natively (Table 20). Zeroing the broadcast changes no output. Zeroing everything the modules receive from the workspace leaves 2,017 of 2,048 answers correct, and 994 of 1,024 on compositions. A donor broadcast in all four rounds changes none of the 2,048 outputs, and no output follows the donor. The content of the broadcast therefore does not enter the computation, and nothing needs to cross between modules: the single reader chains its reads through its own recurrent state. Zeroing the workspace at the output head costs 405 answers, 298 of them on direct questions. 

**Reading.** The single-reader model has every component that an architectural assessment looks for: specialized modules, a limited shared workspace filled by competition, and a broadcast to all modules. It is trained end to end and solves its task. Its broadcast is nevertheless nearly unused, and accuracy does not show this. In the terms of Section 3.2 the protocol returns the first of its three verdicts, an ignored message. The relay-trained model of Appendix I.4 gives the second, and the main models give the third (Section 5.2). AFGW’s two boundaries remove both ways around the broadcast. With the memory split between two readers, a composition cannot be answered inside one module. With no path from the workspace to the output, the workspace cannot serve as an output buffer. These boundaries make dependence possible, and Section 5.1 shows that the trained models depend on the workspace beyond what the boundaries require. They do not decide what the broadcast carries or how the receiver uses it, which is what rungs 2 and 3 test. 

## I.6 CONSTRUCTED RELAY AND RECOMBINATION REFERENCES 

A test of whether the three-value transplant reports relay when relay occurs needs systems whose computation is known in advance. We built two small reference designs in which the architecture fixes where the computation can happen, and trained each from random initialization. They serve as positive controls for the test and are separate from AFGW. 

**Design.** Both designs read the same typed records and public question and communicate through a single 640-dimensional broadcast with a fixed schedule: the receiver writes an encoded table of its own records at write 0, and the source, which reads its own memory and this broadcast, writes a learned 32-dimensional packet at write 2. In the _relay_ design, the receiver’s decoder sees only that packet, so the source must compute the answer and send it. In the _recombination_ design, the source sends information about the intermediate person, and the receiver uses the decoded person to read its own private map. No intermediate quantity is supervised. Each design was trained with two seeds (384 AdamW updates, final-answer loss only, on all training composition questions of both confirmation corpora), all four models are reported, and none was selected. Evaluation uses the unseen three-value panels of Appendix E.5 (1,024 composition cases per model). 

36 

Table 21: Constructed references (per model, 1,024 three-value composition cases). Accuracy is exact match on the native, donor and hybrid worlds. Transplant columns give the output class under the write-2 transplant. 

|Design|Seed<br>Accuracy|(each world)|OFF correct|Transplant=_Y_|Transplant=_Z_|Other|
|---|---|---|---|---|---|---|
|relay|1|1,024/1,024|27|1,024|0|0|
|relay|2|1,024/1,024|62|1,024|0|0|
|recombination|1|1,024/1,024|269|0|1,024|0|
|recombination|2|1,024/1,024|262|0|1,024|0|



**Results.** Both designs solve the task perfectly, both depend on their channel (OFF leaves 27–62 and 262–269 of 1,024 correct), and in both the transplant changes every output (Table 21). Accuracy, OFF and a test of whether the transplant changes the output therefore give the same verdict on both designs. The three-value test separates them completely: the relay references output the donor’s answer _Y_ in every case and the recombination references the hybrid answer _Z_ in every case. Together with Appendix E.7, which shows that the test does not report relay where trained AFGW variants recombine, this gives evidence of both sensitivity and specificity. 

## I.7 A NON-EXCLUSIVE ROUTE: THE BYPASS EXPERIMENT 

**Design (plan fixed in advance).** We added a learned second route between the two reader modules. At every round, a linear map of _E_ 2’s state is added to _E_ 1’s recurrent input at the next round, and vice versa (98,816 parameters). Each model runs the mixed stage from its lineage’s local-stage checkpoint (lineages A1 and B1; 2,048 updates). In the first arm, the zero-start arm, the bypass starts at zero and is free to be learned. In the second, the forced arm, the bypass starts at a default initialization and the workspace is dropped (zero-OFF) on a random half of the training examples, so that the bypass is sometimes the only route. We analyzed each model twice. The blind analysis applies the workspace-only protocol as if the bypass were unknown, as it would be in a pretrained Transformer; the oracle analysis applies OFF and transplants to each route separately and jointly. 

Table 22: The forced arm (512 three-value cases per lineage). OFF columns: correct answers ( _X_ ). Transplant columns: cases moved to _Z_ . Workspace and bypass OFF use resample ablation (zero-OFF in parentheses); the bypass-only transplant is a trajectory (writes 0–2), because a round-2 bypass message reaches the receiver only after its round-3 read. 

||||OFF|(_X_)||Transpl|ant (move|d to_Z_)|
|---|---|---|---|---|---|---|---|---|
|Lineage|Native|workspace|b|ypass|both|ws, write 2|ws, traj.|bypass, traj.|
|A1|364|268 (342)|240 (|363)|109 (120)|76|158|171|
|B1|363|279 (357)|304 (|366)|124 (147)|134|211|123|



**Results.** The forced arm behaved as predicted in advance in both lineages (Table 22). Rung 1 understates use. The bypass is used: resample-OFF of the bypass costs 124 and 59 cases, and a bypass-only transplant moves 171 and 123 cases to _Z_ . Yet zero-OFF of the workspace costs only 22 and 6 cases, so a blind analysis would read the workspace as barely needed, although its content is used (below). This arm was trained with the workspace zeroed on half of its rows, so it is robust to exactly that ablation. The bound of Proposition 1 therefore holds only when the workspace is the sole route. Rungs 2 and 3 survive. The workspace transplant still moves 76 and 134 cases to _Z_ , against 3 and 2 under matched-norm packet noise, and restoration and query-only jointly hold in 132/136 and 173/173 changed cases. In the zero-start arm the bypass stays unused (every usage measure _≤_ 5 _/_ 512), and the workspace-only verdicts are unchanged. 

**Both routes are consumed through one read.** Restoring the receiver’s round-3 queries also undoes the bypass-only transplant (265/266 and 154/154 changed cases), because bypass content reaches the output through the same read. Rung 3 therefore locates where content is consumed, not which route carried it. Dividing the work between routes requires per-route transplants: the trajectory effect splits 48:52 (A1) and 64:36 (B1) between workspace and bypass, nearly additively. 

37 

Resample ablation of the workspace costs 96 and 84 answers (Figure 6a), so the kind of ablation decides what rung 1 reports here, while rungs 2 and 3 certify content use at the site with either route present (Table 5). 

## I.8 WORLDS WITH TWICE AS MANY ENTITIES 

**Design (panels fixed in advance).** We applied rungs 1–3, without any fine-tuning, to models trained only on four-entity worlds, on worlds with eight objects, eight people and eight locations (sixteen records). New eight-entity families were generated with the original data generator. From each of the first eight confirmation families we took the first 16 legal three-value pairs per composition direction (256 composition cases per model) and four cases per local task (128 local cases), choosing by symbolic inputs only. Decoding, the write-2 transplant, round-3 restoration and query-only installation are exactly as in Section 3.3. 

**Main models.** The four main models (Appendix I.1) answer 973 of 1,024 eight-entity composition questions, against 119 under OFF, while local accuracy changes from 496 to 487 of 512. The write-2 transplant yields _Z_ in 973 of 1,024 cases, against 4 natively, and changes 1,008 outputs. Restoration returns 1,022 of 1,024 outputs to native, query-only installation reproduces the transplant in 1,023, and both hold in 1,005 of the 1,008 changed cases. The mechanism identified on four-entity worlds thus carries over, without retraining, to worlds twice as large. 

## I.9 OTHER COMMUNICATION ARCHITECTURES 

We applied rungs 2 and 3 to two variants: _p2p_ , in which each receiver attends over the other modules’ packets, and _slot_ , a Goyal-style shared workspace of 4 _×_ 160 slots (Goyal et al., 2022). Each has two models (seeds 104101 and 104102), trained on a separate corpus of eight families, and is evaluated on the unseen corpus-A panel (512 three-value cases). For p2p, the transplant yields _Z_ in 410 and 399 cases (accidental 23 and 18), and restoration and query-only jointly hold in 454/454 and 444/447 changed cases. For the slot workspace, the transplant changes fewer outputs (286 and 280) and yields _Z_ in 235 and 213 cases (accidental 22 and 24), with the joint rung-3 equalities in 277/286 and 264/280 changed cases; matched-norm noise returns 36/286 and 30/280 of them to native. The slot workspace spreads its content over its writes. Transplanting the source’s writes 0–2 yields _Z_ in 432 and 416 cases, as often as the models answer the hybrid world natively (433 and 416), and restoration and installation at reads 1–3 then jointly hold in 469/471 and 457/462 changed cases. 

**An order-invariant reader.** AFGW’s reader favors the last matching record (Appendix C.1), so reordering identical facts can change what it reads; this explains the 13–32 of 128 outputs that changed in the record-order control. To check that the mechanism does not depend on this order sensitivity, we evaluated a variant with a permutation-invariant set reader (Appendix H.4; seeds 104101 and 104102) on the same unseen corpus-A panel. Reordering the records changes none of its native, donor or transplant outputs (0/512 each). Its signature is intact: the transplant yields _Z_ in 392 and 426 cases (accidental 35 and 24), and restoration and query-only jointly hold in 424/424 and 442/442 changed cases. 

38 

## I.10 RUNGS 2 AND 3 AT A KNOWN CARRIER IN A PRETRAINED TRANSFORMER 

This experiment runs rungs 2 and 3 where the channel is not exclusive and the read interface is attention. It tests the portability of the protocol to a pretrained Transformer, with a carrier that is known by construction. 

**Design.** We used Qwen2.5-1.5B-Instruct with greedy decoding in a two-stage task with an explicit carrier. In the first stage the model answers an ownership question with a name; the generated name token is the carrier. In the second stage a new user turn shows a register that maps names to locker codes and asks for the code of the name in the previous answer. The native world gives answer _X_ (the code of the native owner), the donor world gives _Y_ , the hybrid world (the donor’s ownership, the native register) gives _Z_ , and _X_ , _Y_ and _Z_ are pairwise distinct. The transplant replaces the carrier’s layer-4 residual with the donor’s. For rung 3 we restore or install the answer position’s post-softmax attention rows over a read window, with values left live. The window, layers 20–27, was chosen by a rule applied to native attention on a development panel alone (the layers that hold 80% of the excess attention to the owner’s register row). The rule, the data and the analysis were fixed before the evaluation panel was run, an unseen panel of 128 cases from 16 families. 

**Results.** The transplant yields _Z_ in 71 of 128 cases, against 12 natively (59 gains, no losses; _Z_ exceeds the native rate in 16/16 families), and it copies the donor’s own answer in 11, against 5 natively. It changes the native output in 72 cases. On those, restoring the native attention rows at the window returns the native output in 71/72, installing the transplant-induced rows into the native run reproduces the transplant output in 71/72, and both hold in 70/72. Random rows matched to the same per-head total-variation distance give 12/72 and 9/72 (joint 2/72), and an equally sized early window (layers 5–12) gives 0/72 throughout. Restoring the values alone, with transplant rows, returns only 18/72, so the effect runs through where the answer position reads rather than what it reads. Mean-ablating the carrier’s keys and values at all layers lowers native accuracy from 100/128 to 69/128, so the carrier is not an exclusive route, and an OFF test would understate its use. 

39 

