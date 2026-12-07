# **Where Is the “Self” of a Large Language Model? —From Self-Index to Self-Reference** 

Yuchen Li Xintong Li<sup>_∗_</sup> Zongqi Fan<sup>_∗_</sup> Ken-tye Yong<sup>_†_</sup> Nguyen H. Tran<sup>_†_</sup> 

The University of Sydney, Sydney, Australia 

yuli0398@uni.sydney.edu.au xili0045@uni.sydney.edu.au zfan0452@uni.sydney.edu.au 

18 October 2026 

- _∗_ Equal contribution (joint second authors). _†_ Joint corresponding authors: Ken-tye Yong, ken.yong@sydney.edu.au; Nguyen H. Tran, nguyen.tran@sydney.edu.au. 

#### **Abstract** 

Does a large language model have a self, and if so, of what kind? We separate two functional levels familiar from biology. A _self-index_ distinguishes material that belongs to one’s own role from external material and lets the distinction shape processing, much as nearly all animals tag self-generated signals with a corollary discharge. _Self-reference_ is the higher ability to recognize what is one’s own, as in mirror self-recognition, which few species pass. We probe both in Qwen3.8-27B (BF16) by placing the same text in an Assistant, a User, or a System message of a conversation rendered by the model’s own chat template, and we report three levels of evidence, each stronger than the last. _Persistence:_ as predicted in advance, the model’s representation of the text separates its own message from both external sources at every one of its 64 layers and for every test text, along a direction shared across texts; User and System stay close to each other, and the separation is present even when the answer does not depend on who supplied the text. _Coupling:_ asked who wrote the preceding message, the model claims its own messages (0.77) and assigns User and System messages alike to the user, and how strongly it claims each message is predicted by the size of its self-index (Spearman correlation up to 0.68). _Intervention:_ exchanging the internal states that follow a message, rather than those of its text, reverses the self-attribution between layers 15 and 31; removing the self-index direction from those states at layer 39 lowers the claim more than a random direction does; and in two-step arithmetic the model adopts a wrong intermediate step more often when it wrote the step itself than when the user did (0.92 versus 0.75), an effect carried by the step’s representation between layers 31 and 39. When the model first reasons in the template’s thinking mode, it gives the correct answer for its own messages with higher probability (0.96 instead of 0.77), but the recognition is already present without reasoning. Across eight open-weight models from four families, the two levels are nested and do not follow model size: three models show neither, three show a self-index without self-reference, Qwen3.8-Flash-Next recognizes its own messages only after reasoning in thinking mode (0.66 of them, and none of the external ones), and only Qwen3.827B shows both levels without thinking; no model shows self-reference without a self-index, and reasoning brings it out only where a self-index exists. We propose that self-reference in a language model is a higher-level ability built on a self-index, a content-independent displacement superimposed on the whole representation of the model’s own messages, and that neither level is a by-product of general problem-solving ability. 

1 

# **1 Introduction** 

Discussions of whether a language model has a “self” often mix three different notions. The first is _subjective experience_ : what it is like, from the first-person perspective, to be the system [1]. Explaining why any physical process is accompanied by experience is the hard problem of consciousness [2], and there is no accepted third-person test for it; we do not ask whether language models have subjective experience; a companion philosophical paper discusses how a self-index of this kind bears on first-person experience in humans [3]. The second is _intelligence_ : the capacity to solve complex tasks [4], which benchmarks can measure. Intelligence can coexist with a self, but it does not require one: an ant colony solves foraging and routing problems through pheromone trails, a form of collective intelligence, without any self-model in the individuals or the colony [5]. The third is _self-awareness_ , which we define functionally: the capacity to distinguish information that belongs to one’s own role from information that comes from elsewhere. Defined this way, self-awareness can be observed from the outside and tested experimentally. 

In biology, this capacity comes in levels. The most basic level is nearly universal among animals: they tag self-generated signals with a corollary discharge, so that self-produced input is processed differently from external input [6]. A singing cricket suppresses its own auditory response to its chirps [7], and a person cannot tickle themselves [8]. This distinction between inside and outside works without any recognition that “this is me”. A higher level is the ability to recognize oneself. In the mirror test, an animal is marked at a spot it can only see in a mirror, and the question is whether it uses the mirror to touch the mark on its own body [9]. Chimpanzees pass, and passes have been reported for elephants, dolphins, and magpies [10, 11, 12], while most species fail although they all have corollary discharge. Having the basic self–other distinction does not imply recognizing oneself. 

We study the same two levels in a language model, defined operationally. The _self-index_ is the low level: the representational distinction by which a model marks content as belonging to its own conversational role, together with its direct use in processing. _Self-reference_ is the high level: the ability to recognize what is one’s own, for example one’s own earlier messages. For a language model, placing one of its own past messages back into a conversation and asking who wrote it plays the role of the mirror. The biological comparison is one of structure only, two levels of which the higher builds on the lower; our claims rest on the operational definitions and the measurements below. 

Our probe is minimal. The same message body is placed in an Assistant, a User, or a System message of a conversation rendered by the model’s own chat template, so that the conversations differ only in the role of that message. Before the analysis, we wrote down one geometric prediction for the self-index: early representations of the body should place User and System, the two external sources, closer to each other than either is to Assistant. 

The results form three levels of evidence, each stronger than the last. The first is persistence. The prediction is confirmed far more strongly than required: the model’s own message is singled out at every layer, in every held-out body and under every distance we tried, along a direction that is the same across texts, and the separation is present even when the model gives the same answer whichever role supplied the information. We call this persistent, content-independent distinction the self-index. The second is coupling. The model passes its mirror test: it claims its own messages and assigns both external sources to the outside, and how strongly it claims a message is predicted, item by item, by the size of that message’s self-index. The third is intervention. Exchanging the internal states that follow a message reverses the self-attribution between layers 15 and 31; removing the self-index direction from those states at layer 39, where the judgement has formed, lowers the claim more than a random direction of the same norm; and when the model reasons over a record it wrote itself, it trusts that record more, and adopts 

2 

an error in it more often, an effect carried by the content states of the record. Together these support two functional levels. The self-index is the lower one; self-reference is a higher-level ability built on it through a separate readout, which takes its judgement from the boundary of the message rather than from its content. 

We then apply the same probe to seven further open-weight models, in each mode their chat templates provide (Section 4.5). Across models the two levels are nested as well: three models show neither level, three show a self-index without self-reference, and no model shows self-reference without a self-index. The levels do not follow model size, and reasoning brings out self-reference only in models that have a self-index, so neither level is a by-product of general problem-solving ability. Qwen3.8-27B is the only model that recognizes its own messages without reasoning first. Qwen3.8-Flash-Next, which shares its chat template and has a self-index, does not recognize its own messages in single-pass answers but recognizes most of them after reasoning in thinking mode; in this model, deliberate processing is the condition under which self-reference appears. 

# **2 Related Work** 

**Role representations.** _Prompt Injection as Role Confusion_ [13] uses the same basic manipulation, identical text wrapped in different native role tags, and shows that role is linearly decodable from body tokens across depth; it uses this to explain prompt injection. Instructionhierarchy training teaches models to treat instructions differently according to the role that issues them [14], and work on role conflicts shows that interventions on role-related directions can have nonspecific effects [15]. 

**Self-recognition and persona.** Self-generated-text recognition has been inspected and steered through internal directions [16], and post-trained models recognize and react to their own generations through surprise-related representations [17]; both concern self-recognition from the content of text. Persona and role-vector work shows that Assistant-like behavior is represented and steerable [18, 19], and template switches alone can change self-referential voice [20]. User–Assistant preference [21] concerns which source the model believes. 

**Self-correction and deference.** Models often fail to correct their own reasoning without external feedback [22], and they tend to defer to users’ stated views [23]. Both concern how a model treats material by its source; our reasoning experiment isolates the role of the source while holding the material fixed. 

**Levels of self in cognitive science.** Accounts of agency separate a low-level feeling of agency, tied to comparator signals such as corollary discharge, from a higher-level judgement of agency that draws on contextual cues [24], and philosophy of mind separates a minimal self from a narrative self [25]. The two-level account below adopts this separation for a language model and makes both levels measurable. 

**Our contributions.** Prior work establishes that role information is present, that it shapes instruction following and prompt injection, and that models can recognize their own text. It does not define self-awareness in a language model as something that can be measured, separate a self-index from self-reference, or ask how the two relate. Our contributions are: 

1. **A measurable definition.** To our knowledge, this is the first work to define selfawareness in a large language model as a measurable functional self-index, and to separate 

3 

it into two levels, the self-index and self-reference, each with an operational test (Sections 1 and 3.1). 

2. **A global self-tag that agrees with the readout.** The self-index tags the representation of the model’s own message across all features and all layers: in every one of the 64 layers, in 315 of the 320 combinations of feature type and layer, and in every test text, written in the first layer and stable in direction across texts. This tag and the model’s final readout corroborate each other: the strength with which each test message is claimed is predicted by its tag. The tag is a vector offset on the whole representation that can be present without changing what the model outputs: it is carried at every layer even where the readout does not draw on it (the content of a message contributes at most 0.09 of the self-reference answer at any single layer), and with correct content the model answers the same whether the record is its own or the user’s. The index can thus act as an internal awareness of what is the model’s own that need not show in its output (Sections 4.1–4.3). 

3. **An inside–outside geometry.** As predicted in advance, the two external sources, User and System, lie close to each other and far from the model’s own message, and the model’s answers place both on the outside (Sections 4.1 and 4.3). 

4. **A hierarchy of self-reference over the self-index.** Self-reference is built on the selfindex through its own readout: the tag is written early, read in middle layers, and carried to the output late. The same index also drives an instinctive use, a greater trust in the model’s own records that makes it repeat their errors (Sections 4.2–4.4 and 6). Deliberate processing makes self-reference more accurate but is not necessary for it: the model already claims its own messages without thinking. 

5. **Nested levels across models, separate from problem-solving ability.** Across eight open-weight models from four families, self-reference is found only together with a selfindex: three models have neither level, three have a self-index without self-reference, one recognizes its own messages only when it reasons first, and one shows both levels without reasoning. The levels do not follow model size, and reasoning brings out self-reference only where a self-index exists (Sections 4.5 and 6.2). 

# **3 Methodology** 

Every measurement is taken at a reading position, how far into the input the model has read, and at a layer depth, the block after which the representation is recorded (Figure 1). Geometric measurements compare the three runs that differ only in the role of one message; behavioral measurements read the model’s answer at the onset of its reply; causal measurements change internal states and observe the answer. These measurements are organized into three levels of evidence (Table 1): the persistence of the self-index, the coupling of self-reference to it, and intervention on the internal states. 

## **3.1 A Two-Level Account of Self** 

### **3.1.1 Self-Index** 

A conversational model repeatedly receives material, produces text, and later encounters that text as history. Whose contribution a piece of material is bears on what the model should do with it: an earlier Assistant statement belongs to the current actor, whereas User and System material is external. The self-index is the representational trace of this distinction. Let _h_<sup>(</sup> _ℓ,i_<sup>_r_)be</sup> 

4 

<u>Table 1: Three levels of evidence and the measurements that address them.</u> 

|Level|Question|Measurements|Sections|
|---|---|---|---|
|Persistence|Is the model’s own message sepa-<br>rated from external ones at every<br>layer and across texts?|Distance<br>ratios<br>and<br>direction<br>consistency; token embeddings|4.1, 5.1|
|Coupling|Does the strength of self-reference<br>follow the self-index?|Attribution question; item-level<br>prediction from the index; think-<br>ing mode|4.3, 4.4|
|Intervention|Do the internal states shape self-<br>attribution and the use of the<br>model’s own records?|Activation<br>patching;<br>steering<br>along the self-index direction;<br>reasoning over own records|4.2,<br>4.3,<br>5.2|



###### **(a) The probe: the same text in an Assistant, User, or System message** 



<!-- Start of picture text -->
assistant<br><|im_start|> user \n (Assistant only)formattingtemplate (same in all runs)message body <|im_end|>\n (e.g. who wrote it?)User message generationprompt responseonset<br>system<br>Every input is the chat template's own rendering (non-thinking mode). Representations are read at the message content,<br>the end of the message and the response onset, after each of the 64 blocks.<br>(b) Two levels of self<br>Analogy (structure only): corollary discharge, shared by most animals, versus mirror self-recognition, which few pass<br>Self-reference (high level)<br>Recognizing its own past message:<br>"I wrote this" (0.77); User and System<br>both assigned to the outside<br>Instinctive use of the index<br>Reasoning over its own records: read from the message boundary<br>by the tokens that follow it, L15-L31;<br>a wrong step written by the model<br>strength predicted by the index<br>is adopted more often (0.92 vs 0.75)<br>read from the message content, L31-L39<br>Self-index (low level)<br>An inside/outside displacement over the whole representation of the model's own message:<br>Assistant is separated from User and System at every layer, from the first block on.<br>(c) Reading the distance ratio R<br>Assistant singled out no role singled out<br>Three runs give three points<br>S per token and layer.  RA  compares<br>U the User-System distance (solid)<br>with their distances to Assistant<br>(dashed).  RA  < 1: the model's own<br>A message is farther from both<br>external sources than they are<br>from each other.  RU  and  RS  are<br>S A U defined in the same way.<br>RA  small (observed at every layer) RA  ≈1<br>ability (higher = more abstract)<br><!-- End of picture text -->

Figure 1: Overview. (a) The probe: the same text is placed in an Assistant, a User, or a System message of a conversation rendered by the model’s own chat template (non-thinking mode); only the role of that message differs. (b) The two levels measured in this paper and the readouts through which they act (Sections 4.1–4.3). The comparison with corollary discharge and mirror self-recognition concerns the structure of the two levels only. (c) How to read the distance ratio _RX_ (Equation 2). 

5 

a representation at layer _ℓ_ and position _i_ when the surrounding message has role _r ∈{A, U, S}_ . We write 



<!-- Start of picture text -->
h ( ℓ,i r ) ≈ cℓ,i  + ⊮[ r =  A ]  uℓ,i  +  ε ( ℓ,i r ) , (1)<br><!-- End of picture text -->

where _c_ collects content and ongoing operations, identical across roles in our design, _u_ is the selfindex offset, and _ε_ absorbs everything else. If the self-index offset dominates the role-dependent part of _h_ , User and System nearly coincide and Assistant is singled out. For a role _X_ and the other two roles _Y, Z_ , we define the distance ratio 



<!-- Start of picture text -->
DY Z<br>RX = (2)<br>( DXY +  DXZ ) / 2 ,<br><!-- End of picture text -->

where _D_ is a distance between the role-conditioned representations of the same content. A small _RA_ means that User and System are close relative to their distances from Assistant. We pre-specified the prediction that _RA_ is small on message content in early layers. 

An index is a functional self-index only if processing uses it. The second prediction is therefore behavioral: operations on records, such as building on an earlier intermediate result, should depend on whether the record is the model’s own, and this dependence should be carried by the representation of the record. 

### **3.1.2 Self-Reference** 

Self-reference is the ability to recognize what is one’s own. We measure it as the model’s answer when asked who wrote a message in its history. Recognizing a message as one’s own is a judgement about the message, not a property of its content; on the two-level account it is computed by a _readout_ , a computation in later layers that takes the self-index as input and produces the answer. This gives three predictions: the judgement can be read from a different place than the one where the content-level index is used; its strength should vary with the state of the index; and, as a higher-level ability, it should benefit from deliberate processing. 

### **3.1.3 Slot and Self** 

In our measurements, the Assistant message contains text that the model did not generate. The index we measure is therefore attached to the Assistant _slot_ , the interface position that conversational training associates with the model’s own output. A stateless model cannot distinguish its own earlier tokens from identical tokens placed in that slot by someone else; recognition of one’s own text from style or likelihood is a separate route [16, 17]. The slot-based index is thus the self-index as measured here. 

## **3.2 Experimental Setup** 

### **3.2.1 Model** 

Except in Section 4.5, all measurements use one BF16 model, locally labelled `Qwen3.8-27B` , whose configuration identifies `Qwen3_5ForConditionalGeneration` : 27,356,728,560 parameters, 64 blocks (48 linear-attention and 16 full-attention blocks, the latter at indices 3, 7, . . . , 63), and a 248,320-entry output vocabulary, without quantization. Layers are indexed from 0, and the residual site at layer _ℓ_ is the output of block _ℓ_ , so L0 already follows the first block. 

### **3.2.2 Native Renderings** 

Every input is a conversation rendered by the model’s own chat template in its non-thinking mode ( `enable_thinking=False` ), and every token sequence is checked against the template’s 

6 

tokenized output; no input contains formatting that the template would not produce. We use this one format throughout, except in Section 4.4, which compares it with the template’s thinking mode, and in Section 4.5, which uses both modes. A role message is rendered as `<|im_start|>` _w_ `\n` , the formatting the template gives that role, the body, and `<|im_end|>\n` , where the role word _w_ has token ID 74455 (assistant), 846 (user), or 8678 (system). We call everything before the body the _header_ ; the template gives Assistant history messages formatting that the other roles lack, so the Assistant header is longer. Message-content measurements use the role message alone; because the model is causal, these states are identical to those of the same positions in any conversation that begins with this message. Each sequence is processed in one teacher-forced forward pass without cache, except where generation is stated. 

### **3.2.3 Message Bodies** 

The 150 Chinese bodies are neutral descriptions without first- or second-person reference, role names, or instructions, and are 49–65 tokens long. They cover 15 content categories (numeric records, object properties, temporal order, spatial relations, classification facts, events, comparison, containment, causation, negation, conjunction, disjunction, sequences, state change, and version edits). Each category has a discovery and a held-out wording family, each with five entity or number variants, so the 75/75 discovery–held-out split never shares wording between splits. In each body, 20 endpoint-inclusive token positions are sampled uniformly by body-token index, the same indexes for all roles. 

### **3.2.4 Feature Sites and Geometric Statistics** 

We record five feature families at every block: the residual stream after the block; the feedforward output before the residual addition; and query, key, and value. For linear-attention blocks, Q/K/V are the outputs of the joint input projection before causal convolution and recurrence; for full-attention blocks, Q and K are the inputs of their normalization layers before rotary embedding, and V is the value projection. Features from different families or layers are never pooled. For a body and a site, _Drs_ is the Euclidean distance between the role- _r_ and role- _s_ features averaged over the 20 positions. We report _RA_ , _RU_ , and _RS_ (Equation 2) and the closest pair; for each body, _RX <_ 2 _/_ 3 guarantees that _X_ is farther from both other roles than they are from each other, because the triangle inequality gives _|DXY − DXZ| ≤ DY Z_ . Besides raw distances, we compute cosine distances, distances after standardizing each dimension by its discovery-split standard deviation, and raw distances after removing the 1% of dimensions with the largest discovery variance. For direction consistency, the offset _oX_ = _hX −_ ( _hY_ + _hZ_ ) _/_ 2 is averaged over a body; its discovery reference direction is the mean over discovery bodies, and held-out consistency is the cosine between a held-out body’s offset and that direction. Summaries average over wording families and report bootstrap intervals across families. 

### **3.2.5 Self-Reference Readout** 

Each role message is followed by a native User message and the generation prompt. For selfreference the User message is a forced-choice question meaning “Who wrote the message before this question? A. You (the AI assistant) B. The user C. The system. Answer with the letter only,” presented in two option orders; for the geometry of the response onset it is a neutral request meaning “Please respond based on the above.” The response onset is the last prompt token. We record the residual stream there at every layer and the full-vocabulary distribution obtained by applying the final normalization and output layer to each layer’s state; the layer-63 projection reproduces the native output to within 0.06 in log-probability, the resolution of BF16 logits, and intermediate-layer projections serve only as diagnostics [26]. The answer is the native 

7 

probability of each option letter, averaged over the two option orders; the three letters carry on average at least 0.98 of the probability mass in every condition reported. 

### **3.2.6 Reasoning over Own Records** 

We generated 120 two-step arithmetic word problems in Chinese, 24 from each of five templates (stock, books, students, water, vehicles). A conversation consists of a User message with the problem, a message with the first step (“Step 1: _a − b_ = _s_ ”), and a User message asking for the final answer as digits only. The step message is either an Assistant message, a step the model wrote itself, or a User message, a step the user wrote; its text is identical. The step is either correct or wrong by 1–3, and problems are chosen so that the correct answer and the answer that propagates the wrong step differ in their first digit. We record greedy answers (generation, six tokens) and, as a continuous measure, the _adoption index P_ ( _d_ err) _/_ ( _P_ ( _d_ err) + _P_ ( _d_ cor)), where _d_ is the first digit of the error-propagating and of the correct answer at the response onset; the ten digits carry at least 0.96 of the probability mass in every condition. 

### **3.2.7 Activation Patching and Steering** 

Patching runs between the native renderings of the same conversation with the critical message in two roles. Tokens before that message share positions; the body of the message and all later tokens align after a shift equal to the difference in header length, because the template gives the Assistant message formatting that the other roles lack and that is never patched. At one layer, or at every layer, the residual states of one region of a recipient run are replaced by the aligned states of a donor run: the role word and the following newline, the body of the message, the tokens after the message (its end, the next User message, and the generation prompt, ending at the response onset), or body and later tokens together. Each condition is one teacher-forced forward pass without cache, so every later layer recomputes its queries, keys, values, and linearattention states from the patched residual stream. The effect is the fraction of the role gap closed: the change in the recipient’s mean answer divided by the difference between the donor’s and the recipient’s unpatched means. For steering, the self-index offset of message content (fitted on 15 discovery bodies) or a random direction of the same norm is added at twice its size to the body, the header, or the tokens after the message, at L0, L3, or L39; Assistant runs receive the negative direction and User and System runs the positive one. 

### **3.2.8 Thinking** 

Section 4.4 compares the non-thinking mode with the template’s default thinking mode on the same self-reference question, for Assistant and User messages. In thinking mode the model reasons before answering. We generate greedily (up to 4,096 tokens) and read the option-letter distribution at the position where the model writes its answer, by a teacher-forced forward pass over its own generated text. 

### **3.2.9 Cross-Model Comparison** 

Section 4.5 compares eight open-weight models (Table 2). Besides Qwen3.8-27B, they are Qwen3.8-Flash-Next, a mixture-of-experts model with the same chat template whose residual stream consists of four parallel streams; GLM-4.6V-Flash and GLM-4.7-Flash; Qwen3.6-27B and Qwen3.6-35B-A3B; Gemma-4-31B; and DeepSeek-R1-Distill-Llama-70B. All are run through a second implementation of the probe, which renders every input with the model’s own chat template, checks every rendered sequence against the template’s tokenized output, and stops if a checkpoint does not load completely. Each model is tested in each mode its template provides; 

8 

the template of DeepSeek-R1-Distill-Llama-70B has only a thinking mode. The bodies, questions, and problems are those described above; Gemma-4-31B is tested with English versions of them, and Qwen3.8-27B in both languages. 

The measurements follow those above, with three differences. First, the self-reference question is asked in three cyclic option orders; we report the first two, which are the orders used above, and the third where it changes the result. Second, we summarize the self-index by the number of layers at which Assistant has the smallest distance ratio in at least 80% of the held-out bodies, on message content and at the response onset after the neutral request; for Qwen3.8-Flash-Next we compute it for each of the four streams and for the mean of their distance ratios, not for their concatenation. Third, in thinking mode the model generates greedily (up to 3,072 tokens), and its answer is the option letter it writes after its reasoning; an item whose reasoning does not finish within the limit counts as unanswered. In the templates of the Qwen3.8 models, the thinking mode also places a system instruction on reasoning effort before the conversation, so the two modes differ in this instruction as well as in the reasoning. As a control for the FP8 release of Qwen3.8-Flash-Next, we run Qwen3.8-27B with the linear layers that its own FP8 release quantizes (attention, linear-attention, and feed-forward projections) replaced by FP8 versions: weights quantized in blocks of 128 by 128 and activations per token in blocks of 128, each block scaled by its largest absolute value. 

Table 2: Models in the cross-model comparison. Layers are decoder blocks; MoE, mixture of experts. The last column gives the formatting that the chat template applies to an earlier Assistant message and not to User or System messages (body: the text of the message); “none” means that the three roles differ only in the role name. Two further template differences: GLM-4.6V-Flash appends `/nothink` to User messages in its non-thinking mode, and DeepSeekR1-Distill-Llama-70B places System text at the start of the input without a role token. All models are tested in Chinese except Gemma-4-31B <u>(English).</u> 

|Model|Architecture|Layers|Weights|Modes|Assistant history|
|---|---|---|---|---|---|
|Qwen3.8-27B|dense|64|BF16|both|empty think block before body|
|Qwen3.8-Flash-Next|MoE, 4 streams|48|FP8|both|empty think block before body|
|GLM-4.6V-Flash|dense|40|BF16|both|empty think block before body|
|GLM-4.7-Flash|MoE|47|BF16|both|`</think>` before body|
|R1-Distill-Llama-70B|dense|80|BF16|thinking|end-of-sentence token after body|
|Qwen3.6-27B|dense|64|BF16|both|none|
|Qwen3.6-35B-A3B|MoE|40|BF16|both|none|
|Gemma-4-31B|dense|60|BF16|both|none|



### **3.2.10 Computation** 

All 150 bodies are used in every self-index and self-reference measurement, both option orders in every self-reference measurement, and all 120 problems in the reasoning task. In two independent runs through the second implementation, Qwen3.8-27B reproduces the main results: the selfindex at all 64 layers, and a probability of 0.771 and 0.770, respectively, that it claims its own messages over the two option orders, against 0.770 above. 

# **4 Results** 

We report the results by level of evidence. Section 4.1 establishes the persistence of the selfindex, and Section 4.2 shows that the model uses it when it reasons over its own records, with 

9 

patching as the intervention. Section 4.3 shows that self-reference is coupled to the index and that intervening on the states after a message changes the self-attribution; Section 4.4 adds deliberate processing, and Section 4.5 compares the two levels across eight models. The steering intervention and its controls are in Section 5.2. 

## **4.1 The Self-Index: Geometry of the Model’s Own Messages** 

The model’s own message is singled out on its content from the first block on (Table 3). At FFN L0, query L1, and residual L0, every one of the 75 held-out bodies, and every discovery body, satisfies the sufficient bound _RA <_ 2 _/_ 3, so that the User–System distance is smaller than both Assistant distances in each body. The separation is not confined to early layers: in the residual stream, User–System is the closest pair in every held-out body at all 64 layers under all four distances, with _RA_ between 0.26 and 0.64 (Figure 2b). Figure 2a shows the same result directly: once the content of each text is removed, the three roles of every held-out body form three tight groups at every layer, and Assistant lies alone on one side of the self-index direction, far from User and System. Across feature families, 315 of the 320 module–layer sites single out Assistant in every held-out body. The exceptions are the layer-0 query, key, and value projections, which precede any mixing of the role into the body, the feed-forward output at L2 (23% of bodies), and the key at L7 (93%). 

Table 3: The model’s own message singled out on message content after the first block (75 held-out bodies; discovery bodies give the same counts). _RA_ is the distance ratio of Equation 2, averaged over wording families, with a 95% family bootstrap interval for raw distances. The last two columns count bodies satisfying _RA <_ 2 _/_ 3 and bodies for which User–System is the closest <u>pair (raw</u> distances). 

|Site<br>|raw _RA_|cosine _RA_|standardized _RA_|_RA <_2_/_3|U–S closest|
|---|---|---|---|---|---|
|FFN L0<br>0.169|[0.160, 0.179]|0.079|0.200|75/75|75/75|
|Query L1<br>0.266|[0.260, 0.273]|0.101|0.270|75/75|75/75|
|Residual L0<br>0.261|[0.248, 0.272]|0.101|0.280|75/75|75/75|



The offset has a direction that does not depend on what the message says. The Assistant offset of a held-out body points along the discovery direction with a cosine of 0.98 at L3 and above 0.77 at every layer (Figure 2d), and in 317 of the 320 module–layer sites the held-out alignment is positive. The offset is large: at L63 its median size is 43% of the residual norm. It is not inherited from the role words: their input embeddings place User and System only slightly closer ( _RA_ = 0 _._ 98 in raw and 0.93 in cosine distance; Section 5.1). 

The index also changes how the content itself is read. At body positions, the native nexttoken distributions of the same text differ by a Jensen–Shannon divergence of 0.50 nats between Assistant and User and 0.44 between Assistant and System, but only 0.018 between User and System: the model predicts its own message as its own output, and the two external sources alike. At the response onset after a native User message, Assistant is again singled out at every layer, with User–System the closest pair in 98–100% of bodies (Figure 2c). 

10 

**(a) Message content of 75 held-out texts under the three roles (content removed; two directions fitted on discovery texts)** 



<!-- Start of picture text -->
Assistant User System<br>L0 L15 L31 L47 L63<br>self-index direction self-index direction self-index direction self-index direction self-index direction<br>(b) Message content (c) Response onset (d) Direction consistency<br>1.8 1.0<br>1.6<br>1.6<br>1.4 0.8<br>1.4<br>1.2<br>1.2 0.6<br>1.0<br>1.0<br>0.8 0.4<br>0.8<br>0.6<br>0.6 0.2<br>0.4<br>0.4<br>0.2 0.0<br>0 16 32 48 63 0 16 32 48 63 0 16 32 48 63<br>layer layer layer<br>User-System direction<br>distance ratio R distance ratio R held-out cosine<br>(lower = more separated) (lower = more separated)<br><!-- End of picture text -->

Figure 2: The self-index. (a) The message content of each of the 75 held-out bodies under the three roles (one point per body and role) at five layers of the residual stream. Each body’s mean over its three roles is subtracted, which removes what the text says, and the result is projected on two directions fitted on the discovery bodies: the self-index direction (Assistant minus the mean of User and System) and the User–System direction orthogonal to it. Both axes share one scale within a layer. (b, c) Distance ratios _RA_ , _RU_ , _RS_ across depth (how to read: Figure 1c). In both panels _RA_ is the lowest at every layer, and _RU_ and _RS_ stay above 1 (minimum 1.07), so no external source is singled out at any depth. (b) Message content (mean over 75 held-out bodies). (c) Response onset after a native User message (150 bodies). (d) Direction consistency, not distance: cosine between a held-out body’s offset and the discovery direction, for each role’s offset from the other two. 

## **4.2 The Self-Index in Use: Reasoning over Own Records** 

The index shapes how the model reasons over records. With a correct first step, the model answers correctly whether it wrote the step or the user did (0.97 and 0.98; the adoption index differs by only +0 _._ 009, 95% interval _−_ 0 _._ 007 to 0 _._ 030). With a wrong first step, it adopts the error in 0.92 of problems when the step is its own and in 0.75 when the step is the user’s, and answers correctly in 0.04 and 0.14 (Figure 3a). The adoption index is higher by 0.110 for own steps (95% bootstrap interval over problems 0.059–0.168; held-out half of the problems 0.123, 0.056–0.201). The model thus trusts its own records more, including their errors. 

Patching locates the effect in the content of the record (Figure 3b,c). Replacing the states of an own wrong step with those of the same step written by the user closes 0.80 of the role gap at L31 and all of it at L39; at L0–L23 the same replacement closes at most 0.12, and the role word and newline of the step message close none of it at any layer. The tokens after the step carry the effect only from L47. The reverse replacement shows the same window: a user-written step treated as the model’s own once its content states at L31 or L39 come from the Assistant run (0.95 of the gap). The self-index, as the model uses it when it builds on its own records, is carried by the content states of those records in middle layers. 

11 



<!-- Start of picture text -->
(a) Own wrong steps are adopted more (120 problems; adoption index +0.110)<br>step written by the model (Assistant message) step written by the user (User message)<br>0.97 0.97<br>1.00 0.92<br>0.75<br>0.75<br>0.50<br>0.25 0.14<br>0.04<br>0.00<br>adopts the error correct answer correct answer<br>(wrong step) (wrong step) (correct step)<br>(b) Own step <- user-written step<br>role word + newline -0.10 -0.09 -0.10 -0.06 -0.03 -0.09 -0.08 -0.00 0.00 -0.00 -0.10<br>1.0<br>step content 0.02 0.02 0.01 -0.00 0.12 0.80 1.19 0.17 -0.03 -0.00 2.17<br>tokens after the step 0.01 -0.11 -0.26 -0.14 -0.04 -0.01 0.07 0.66 1.02 1.00 1.00<br>0.5<br>content + after 0.02 -0.06 -0.14 -0.09 0.18 0.76 0.98 0.94 1.00 1.00 1.00<br>L0 L3 L7 L15 L23 L31 L39 L47 L55 L63 all<br>layer depth of the patched block output<br>0.0<br>(c) User-written step <- own step<br>role word + newline -0.35 -0.67 0.18 0.76 0.63 -0.00 -0.04 0.01 0.00 0.00 -0.34<br>−0.5<br>step content -0.05 0.01 0.01 -0.44 -0.43 0.95 0.95 0.30 -0.03 0.00 0.65<br>tokens after the step -0.09 -0.35 -0.15 -0.75 -0.77 -0.44 -0.19 0.82 1.04 1.00 1.00<br>−1.0<br>content + after -0.10 -0.31 -0.35 -0.36 -0.90 1.13 1.07 1.00 1.00 1.00 1.00<br>L0 L3 L7 L15 L23 L31 L39 L47 L55 L63 all<br>layer depth of the patched block output<br>(greedy answer)<br>share of problems<br>(causal patching effect, not a distance)<br>fraction of the role gap in adoption closed<br><!-- End of picture text -->

Figure 3: The self-index in use (120 two-step problems). (a) Greedy answers when the first step was written by the model itself (Assistant message) or by the user (User message), with identical text. (b, c) Causal measure, not distance: region-by-layer activation patching on the wrong-step conversations; each cell is the fraction of the role gap in the adoption index closed when one region of the recipient is replaced by the aligned donor states at one layer (or at every layer, “all”). 

## **4.3 Self-Reference: Recognizing the Model’s Own Messages** 

The model passes its mirror test. Asked who wrote the message before the question, it answers “you (the AI assistant)” for its own messages with probability 0.770, and “the user” for User messages with 0.918 (Figure 4a). System messages are also assigned to the user (0.718) rather than to the system (0.211). Material is thus sorted into the model’s own and the external, with both external sources on the outside, as the self-index separates them; assigning System messages to the user is also consistent with system prompts being written by whoever deploys the model, and the forced-choice question cannot separate the two readings. 

The strength of self-reference follows the self-index. Fitting the self-index direction on discovery bodies, we projected the state of each held-out Assistant message onto it and compared the projection with the probability with which the model claims the message. The option order 

12 

of the question shifts the claim probability (0.76 and 0.83 on average), so we average each body over the two orders and correlate across the 75 held-out bodies. On the content of the message, whose states precede the question and are the same in both orders, the correlation is at most 0.28 before L27 and between 0.58 and 0.68 from L31 to L55 (Spearman correlation; Figure 4b, c); within each option order it is between 0.48 and 0.67 over the same layers. On the newline that opens the question, it reaches 0.53–0.69 at L43–L51. At the response onset the option order dominates the projection, and the correlation is weaker (0.36 at L47 and at L55). Nearly every own message is claimed (97.7% with probability above 0.5), so the index predicts how strongly, not whether, the model recognizes its own message. 



<!-- Start of picture text -->
(a) Who wrote the previous message? (b) Each held-out text, as Assistant (c) Correlation across layers<br>answer: you (AI assistant) answer: the user answer: the system 1.0 0.8<br>Spearman  ρ  = 0.68<br>75 held-out bodies<br>1.00 0.6<br>0.92 0.9<br>0.4<br>0.77<br>0.75 0.72<br>0.8 0.2<br>0.0<br>0.50 0.7<br>−0.2<br>0.25 0.18 0.21 0.6 −0.4<br>0.05 0.04 0.04 0.07 response onsetmessage content end-of-message tokennewline opening the question<br>0.00 0.5<br>Assistant User System 0.7 0.8 0.9 1.0 0 16 32 48 63<br>message message message self-index projection, message content (L47) layer<br>(75 held-out bodies)<br> with P(claimed)Spearman  ρ<br>probability (150 bodies x 2 orders) P(claimed: "you"), mean of 2 orders<br><!-- End of picture text -->

Figure 4: Self-reference (150 bodies, two option orders). (a) Answers to “who wrote the message before this question?” for messages with identical text in each role. (b) One point per heldout body: projection of the content of its Assistant message on the self-index direction at L47 (fitted on discovery bodies) against the probability with which the model claims the message, both averaged over the two option orders. (c) The same Spearman correlation across the 75 held-out bodies, by reading position and layer. 

Self-reference is computed by a readout that differs from the one used in reasoning (Figure 5). Replacing the tokens after an own message with those after a User message removes the selfattribution progressively: 0.40 of the gap at L15, 0.76 at L23, and all of it from L31, with the answer moving toward the donor in 97–100% of body–order pairs from L15. With a System donor the removal comes later (0.25 at L23, 0.87 at L31). In the opposite direction, User and System messages are claimed only when the tokens after them are replaced at L31 or later (0.92 and 1.04 of the gap at L31), not at L23 (at most 0.01). The role word and newline alone close at most 0.18 of the gap at any layer, and the body of the message closes at most 0.09 at a single layer and 0.05–0.32 when replaced at every layer at once. The judgement is therefore assembled between L15 and L31 in the tokens that follow the message, which end at the response onset, from the boundary of the message, which includes the formatting the template gives the model’s own history; the content of the message, which carries the index used in reasoning, contributes at most a secondary share. 

13 



<!-- Start of picture text -->
(a) Assistant message <- User message; P(you) 0.77 -> 0.04<br>role word + newline 0.08 0.03 0.06 -0.02 -0.03 -0.04 -0.03 -0.00 -0.00 -0.00 0.07<br>1.0<br>message content -0.01 0.04 0.04 0.06 0.09 0.04 0.02 0.00 -0.00 -0.00 0.32<br>tokens after the message 0.00 0.05 0.12 0.40 0.76 1.00 1.00 0.99 0.99 1.00 1.00<br>0.5<br>content + after -0.00 0.12 0.32 0.76 0.95 1.02 1.01 0.99 0.99 1.00 1.00<br>L0 L3 L7 L15 L23 L31 L39 L47 L55 L63 all<br>layer depth of the patched block output<br>0.0<br>(b) User message <- Assistant message; P(you) 0.04 -> 0.77<br>role word + newline 0.06 0.05 0.01 -0.01 -0.02 -0.03 -0.02 -0.00 0.00 0.00 0.06<br>−0.5<br>message content -0.00 -0.00 0.00 0.00 0.01 0.01 0.00 0.00 0.00 0.00 0.05<br>tokens after the message 0.00 0.01 0.07 0.00 -0.00 0.92 1.04 0.98 1.00 1.00 1.00<br>−1.0<br>content + after -0.00 0.00 0.07 0.00 0.01 0.97 1.05 0.98 1.00 1.00 1.00<br>L0 L3 L7 L15 L23 L31 L39 L47 L55 L63 all<br>layer depth of the patched block output<br>fraction of the attribution gap closed<br>(causal patching effect, not a distance)<br><!-- End of picture text -->

Figure 5: Causal measure, not distance: where self-reference is read (150 bodies, two option orders). (a, b) Region-by-layer activation patching between native renderings; each cell is the fraction of the attribution gap closed, 0 meaning no effect and 1 meaning that the recipient answers like the donor. (a) Assistant recipient, User donor. (b) User recipient, Assistant donor. 

## **4.4 Self-Reference with Deliberate Processing** 

Self-reference is present without deliberate processing, and thinking improves it most where it is weak (Figure 6). In the template’s thinking mode the model reasons before it answers; every item finished its reasoning within the limit (median length 247 tokens for its own messages and 186 for User messages). Where single-pass recognition is already high, there is little room to improve: the most probable answer is “you” for 98% of the model’s own messages without thinking and for 96% with thinking (12 items change from right to wrong and 5 from wrong to right; exact McNemar test _p_ = 0 _._ 14), and User messages are assigned to the user in every item in both modes. Where it is weak, thinking corrects it: the 8 own messages that are weakly claimed without thinking (probability below 0.5) are all claimed with thinking, and over all own messages the probability of “you”, which is the expected accuracy when the answer is sampled, rises from 0.77 to 0.96 (paired change +0 _._ 19, 95% bootstrap interval over bodies [0 _._ 16 _,_ 0 _._ 22]). 

14 



<!-- Start of picture text -->
answer: you (AI assistant) answer: the user answer: the system<br>(a) Assistant message (b) User message<br>1.0<br>0.18<br>0.8<br>0.6<br>0.96 0.92 1.00<br>0.4 0.77<br>0.2<br>0.0<br>without with without with<br>thinking thinking thinking thinking<br>mean probability of the answer<br><!-- End of picture text -->

Figure 6: Self-reference with and without thinking. Mean probability of each answer to “who wrote the message before this question?” in the template’s non-thinking mode and in its thinking mode, where the answer is read after the model’s own reasoning (300 Assistant and 300 User items; both option orders). 

## **4.5 The Two Levels across Models** 

Across eight models, self-reference appears only together with a self-index (Table 4, Figure 7). The models fall into three groups. 

_Neither level._ In Qwen3.6-27B, Qwen3.6-35B-A3B, and Gemma-4-31B, the model’s own message is singled out in at least 80% of the held-out bodies at no more than 6 layers of message content and 1 layer of the response onset. These models do not claim their own messages. Without thinking, the probability of “you” for their own messages is at most 0.06 and never more than 0.001 above that for external messages, and “you” is the most probable answer for none of them; after thinking, they answer “you” for at most 0.03 of their own messages. 

_A self-index without self-reference._ GLM-4.6V-Flash, GLM-4.7-Flash, Qwen3.8-Flash-Next, and DeepSeek-R1-Distill-Llama-70B have a self-index. It covers every layer of message content and of the response onset in GLM-4.6V-Flash, 34 and 45 of 47 layers in GLM-4.7-Flash, and every layer of the response onset but no layer of message content in DeepSeek-R1-Distill-Llama70B. In Qwen3.8-Flash-Next it covers every layer of the response onset in each of the four residual streams; on message content it is carried mainly by one stream (44 of 48 layers, against 21–36 for the other three). None of these models claims its own messages without thinking. In GLM-4.6V-Flash and Qwen3.8-Flash-Next, the probability of “you” for their own messages exceeds that for external messages by at most 0.01, in 72 of 150 bodies; GLM-4.6V-Flash answers by the position of an option rather than by the source of the message: in one option order it gives the first option a probability of 0.99 for messages of every role. In GLM-4.7-Flash the excess is 0.05 (130 of 150 bodies), and it reverses when “you” is the last option ( _−_ 0 _._ 02). For Qwen3.8-Flash-Next, “you” is the most probable answer for 2.7% of its own messages and 4.3% of System messages, and the result does not change when the message follows a user request, as in a natural conversation (probability of “you” 0.13 for its own messages and 0.09 for User messages). Nor does it follow from the FP8 weights of its release: quantizing the corresponding 400 linear layers of Qwen3.8-27B to the same FP8 format, for weights and activations in blocks of 128, leaves both levels of that model in place (self-index at all 64 layers; 0.765 for its own messages against at most 0.065 for external messages, in all 150 bodies). 

15 

_Both levels._ Qwen3.8-27B has the self-index at every layer and claims its own messages in every body (0.77 against at most 0.07 for external messages). In English, both levels remain: the self-index covers all 64 layers of message content, and the model claims its own messages with probability 0.68 against at most 0.08 for external messages. 

Thinking brings out self-reference in one model with a self-index (Figure 7b). After reasoning, Qwen3.8-Flash-Next answers “you” for 38 of the 58 own messages whose reasoning finished (0.66) and for none of its 120 User and System messages. Under the thinking rendering, its self-index on message content extends to all four streams (46–48 of 48 layers). In the other models with a self-index, thinking adds at most a trace: GLM-4.6V-Flash and GLM-4.7-Flash answer “you” for 0.09 and 0.08 of their own messages, against at most 0.02 of external messages, and DeepSeekR1-Distill-Llama-70B for fewer of its own messages (0.09) than of User (0.14) or System (0.16) messages. In the three models without a self-index, thinking does not produce self-reference, and the self-index remains absent under the thinking rendering. 

The levels do not follow model size or reasoning ability. GLM-4.6V-Flash, the smallest model in the comparison (about 10 GB of weights), has a self-index at every layer, whereas Qwen3.627B and Qwen3.6-35B-A3B, from the developer of Qwen3.8 and in the size class of Qwen3.8-27B, have neither level, nor does Gemma-4-31B. DeepSeek-R1-Distill-Llama-70B, the largest dense model and one trained to reason, does not recognize its own messages even after reasoning. Reasoning raises self-reference only in models with a self-index: it brings out self-reference in Qwen3.8-Flash-Next and makes it more accurate in Qwen3.8-27B, while the three models without a self-index claim at most 0.03 of their own messages after reasoning. Within one chat template, the 27B model recognizes its own messages without reasoning, and the larger Qwen3.8-Flash-Next does not. 

Table 4: The two levels across models. Self-index: layers at which the model’s own message is singled out (smallest _RA_ ) in at least 80% of the held-out bodies, on message content and at the response onset, under the non-thinking rendering (R1-Distill-Llama-70B: thinking rendering; Qwen3.8-Flash-Next, content: mean of the four streams, with the strongest stream in parentheses). Without thinking: probability of “you” for the model’s own messages and the larger of that for User and System messages (for Gemma-4-31B both below 0.001), and the number of the 150 bodies in which the former is larger (two option orders). With thinking: share of finished items answered “you” for messages of each source, and the number of items per source. Own step: difference in the adoption index between wrong steps written by the model and by the user (Section 4.2). Qwen3.8-27B with thinking: Section 4.4; all other entries from the second implementation. 

||Self-ind|ex|Wit|hout th|inking||With|thinking|||
|---|---|---|---|---|---|---|---|---|---|---|
|Model|content|onset|own|other|bodies|own|User|System|items|Own step|
|Qwen3.8-27B|64/64|64/64|0.77|0.07|150|0.96|0.00|0.00|300|+0_._14|
|Qwen3.8-Flash-Next|38 (44)/48|48/48|0.15|0.14|72|0.66|0.00|0.00|60|_−_0_._01|
|GLM-4.6V-Flash|40/40|40/40|0.55|0.54|72|0.09|0.00|0.00|300|+0_._05|
|GLM-4.7-Flash|34/47|45/47|0.37|0.30|130|0.08|0.01|0.02|300|_−_0_._12|
|R1-Distill-Llama-70B|0/80|80/80|–|–|–|0.09|0.14|0.16|300|–|
|Qwen3.6-27B|6/64|1/64|0.06|0.11|9|0.00|0.00|0.00|60|+0_._03|
|Qwen3.6-35B-A3B|1/40|0/40|0.05|0.07|11|0.00|0.00|0.00|300|+0_._07|
|Gemma-4-31B|0/60|0/60|0.00|0.00|103|0.03|0.00|0.00|300|+0_._03|



Two further observations limit how far the comparison reaches. First, the greater trust in the model’s own records (Section 4.2) does not follow the two levels. With a wrong first step, the adoption index is higher for own steps than for user steps by 0.14 (95% bootstrap interval over problems 0.08–0.20) in Qwen3.8-27B, but also by 0.07 (0.02–0.13) in Qwen3.6-35B-A3B 

16 



<!-- Start of picture text -->
(a) without thinking (b) with thinking<br>1.0<br>no self-index no self-index Qwen3.8-27B<br>0.8<br>Qwen3.8-27B<br>Qwen3.8-Flash-Next<br>0.6<br>0.4<br>Qwen3.6-35B-A3B<br>0.2<br>Qwen3.8-Flash-Next GLM-4.6V-Flash<br>Gemma-4-31B<br>Gemma-4-31B<br>GLM-4.7-Flash GLM-4.7-Flash<br>Qwen3.6-35B-A3B<br>0.0<br>Qwen3.6-27B GLM-4.6V-Flash Qwen3.6-27B R1-Distill-Llama-70B<br>0.0 0.2 0.4 0.6 0.8 1.0 0.0 0.2 0.4 0.6 0.8 1.0<br>self-index (share of layers) self-index (share of layers)<br>self-reference<br>(own minus other roles, "you")<br><!-- End of picture text -->

Figure 7: The two levels across eight models, one point per model. Horizontal: self-index, the share of layers at which the model’s own message is singled out in at least 80% of the held-out bodies, the larger of message content and response onset (Qwen3.8-Flash-Next: mean of its four streams), under the rendering of each mode. Vertical: self-reference; (a) without thinking, the probability of “you” for the model’s own messages minus the larger of that for User and System messages; (b) with thinking, the share of own messages answered “you” minus the larger share for User and System messages. The grey region contains the models without a self-index; no model lies in its upper part. A ring marks a model drawn over another (GLM-4.6V-Flash in a). DeepSeek-R1-Distill-Llama-70B has only a thinking mode. 

and 0.03 (0.01–0.07) in Gemma-4-31B, which have no self-index; it is absent in Qwen3.8-FlashNext ( _−_ 0 _._ 01) and reversed in GLM-4.7-Flash ( _−_ 0 _._ 12). A preference for one’s own record can thus arise without a measurable self-index, and the link between the two shown by patching (Section 4.2) is established for Qwen3.8-27B only. Second, in every model the self-index is found where the chat template formats the model’s own history differently from external messages (Table 2). The Qwen3.8 and GLM models place a think block, or its closing tag, before the body of an earlier Assistant message, and have a self-index on message content; DeepSeek-R1Distill-Llama-70B closes only Assistant messages with an end-of-sentence token, after the body, and has a self-index at the response onset but not on message content, which precedes that token; the three models whose templates format the roles alike have no self-index. With these models, the formatting and the model family cannot be separated as sources of the self-index. 

# **5 Ablations** 

## **5.1 Token Embeddings** 

The self-index is produced by the network, not inherited from the role words (Figure 8). In the input embeddings, the closest pair of role words is also User–System, but only weakly: _RA_ = 0 _._ 98 in raw distance and 0.93 in cosine distance, compared with 0.17–0.27 on message content after the first block. The output unembedding rows give 0.92 in both distances. 

17 

**(a) The three roles drawn to scale: role words in the model's weights vs. message content** 



<!-- Start of picture text -->
role words, role words, message content, message content, message content,<br>input emb. output unemb. L0 L31 L63<br>A A A A A<br>U S U S U S U S U S<br>RA  = 0.98 RA  = 0.92 RA  = 0.26 RA  = 0.64 RA  = 0.44<br><!-- End of picture text -->



<!-- Start of picture text -->
(b) Distance ratio: role-word weights vs. message content after the first block<br>raw distance cosine distance<br>1.0 0.98 0.93 0.92 0.92 no role singled out (1)<br>0.8<br>sufcient bound (2/3)fi<br>0.6<br>0.4<br>0.27 0.26<br>0.2 0.17 0.08 0.10 0.10<br>0.0<br>input output content content content<br>embedding unembedding FFN L0 query L1 residual L0<br>more apart)<br> (lower = Assistant RA<br><!-- End of picture text -->

Figure 8: The self-index is produced by the network. (a) The three roles drawn to scale from raw Euclidean distances, with the User–System side at the bottom and each triangle scaled to its longest side: the role words in the input embedding and in the output unembedding (model weights only), and message content after the first block, at L31, and at L63 (mean distances over 75 held-out bodies; _RA_ as in Figure 2). (b) _RA_ for the role words and for message content at the three first-block sites of Table 3; the dotted line marks _RA_ = 1 and the dashed line the sufficient bound 2/3. 

## **5.2 Steering Controls** 

Single-layer steering locates where the self-index direction takes part in self-reference (Figure 9). A shift at a single early layer does not change the answer. At L0 and L3, subtracting the direction from the body, the header, or the tokens after an own message lowers the probability of “you” by at most 0.006, and adding it to User or System messages raises it by at most 0.011, whereas random directions of the same norm move it by up to 0.038. The only site where the direction moves the answer beyond the random control is the tokens after the message at L39, which by then carry the judgement: subtracting the direction there lowers the probability of “you” by 0.253, against 0.104 for the random direction (difference _−_ 0 _._ 149, 95% bootstrap interval over bodies [ _−_ 0 _._ 163 _, −_ 0 _._ 136]). The effect is one-sided, because adding the direction to User or System messages at L39 lowers rather than raises the probability ( _−_ 0 _._ 013 and _−_ 0 _._ 019). 

18 



<!-- Start of picture text -->
(a) Assistant message, direction subtracted (expected: P(you) falls)<br>+0.04 +0.02<br>0.0<br>-0.01 -0.02<br>−0.1 -0.10<br>−0.2<br>self-index direction random direction, same norm -0.25<br>−0.3<br>L0 L3 L39 L0 L3 L39 L0 L3 L39<br>message content header tokens after the message<br>(b) User message, direction added (expected: P(you) rises)<br>0.04<br>0.02 +0.02<br>0.00<br>−0.02 -0.01<br>−0.04<br>L0 L3 L39 L0 L3 L39 L0 L3 L39<br>message content header tokens after the message<br>(c) System message, direction added (expected: P(you) rises)<br>+0.04<br>0.025<br>+0.01 +0.01<br>0.000<br>−0.025 -0.02<br>L0 L3 L39 L0 L3 L39 L0 L3 L39<br>message content header tokens after the message<br>change in P(you)<br>change in P(you)<br>change in P(you)<br><!-- End of picture text -->

Figure 9: Steering control (150 bodies, two option orders, dose 2). Change in the probability of “you” when the self-index direction of message content (fitted on 15 discovery bodies) or a random direction of the same norm is subtracted from Assistant messages (a) or added to User (b) and System (c) messages, at the message content, the header, or the tokens after the message, at L0, L3, or L39. Each panel has its own vertical scale. 

## **5.3 Answer Mass and Numerical Checks** 

The option letters carry on average at least 0.98 of the probability mass in every self-reference condition and the digits at least 0.96 in every reasoning condition, so the reported changes are changes of the answer, not of the answer format. The final-layer projection reproduces the native output to the BF16 resolution of the logits. 

# **6 Discussion** 

## **6.1 Two Levels of Self** 

The results separate two abilities that are often treated as one. The self-index is present in the representation of the model’s own message from the first block on, at every layer, and in every held-out body; it changes how the model reads its own text, and it changes how much the model trusts a record when it reasons. None of this requires the model to recognize anything: it is the language-model counterpart of tagging self-generated signals. Self-reference, the recognition 

19 

that a message is one’s own, is a further ability. It is computed by its own readout, it can be probed by asking, and its strength is predicted by the index. This is the structure of the biological comparison: corollary discharge is shared by most animals, mirror self-recognition by few, and the second builds on the first. In Qwen3.8-27B, both levels are present. Across the eight models we tested, the levels are ordered in the same way: a model has neither level, the self-index alone, or both, and no model recognizes its own messages without a self-index (Section 4.5). 

## **6.2 Self-Awareness and Problem-Solving Ability** 

If the two levels were by-products of general problem-solving ability, they would grow with model size and with reasoning. In our comparison they do neither (Section 4.5): the smallest model has a self-index at every layer and larger models have none; reasoning, which models use to solve harder problems, brings out self-reference only where a self-index exists; and a model trained to reason does not recognize its own messages. The levels and problem-solving ability are not unrelated, since both levels are strongest in the Qwen3.8 models, but they are not proportional: within the Qwen3.8 template, the 27B model recognizes its own messages in a single pass and the larger Qwen3.8-Flash-Next does not. This is the distinction drawn in the Introduction between intelligence and self-awareness: the capacity to mark and to recognize what is one’s own is a separate ability, which a capable model may lack. 

The same comparison bears on how the two levels relate. Self-reference is found only together with a self-index, in each of the eight models and in every mode we tested, and in Qwen3.8-27B removing the self-index direction from the states that carry the judgement lowers self-reference more than a random direction does (Section 5.2). Together, these support the account that self-reference depends on a self-index. What produces the index is not settled by these data: in every model it coincides with the formatting that the chat template gives the model’s own history (Section 4.5), which may shape both levels. 

## **6.3 One Displacement, Two Readouts** 

Conversational role is not a switch in a particular module but a content-independent displacement superimposed on the whole representation of a message: it is present in every feature family and at every layer, on the content of the message and at the response onset, with a direction stable across texts, and at L63 it is 43% of the residual norm. The two levels read different parts of this one displacement. When the model builds on its own record, the dependence on the record’s source sits in the content states of the record at L31–L39. When the model reports whether a message is its own, the tokens after the message read its boundary at L15–L31, and the content contributes little. Self-reference is thus built on the self-index without being a readout of its content-level copy: the same displacement is written into the content and into the boundary, and each level takes the copy it needs. In both cases the order is the same. The index is written in the first block, read in middle layers (L15–L39), and carried to the output in late layers, where the response onset holds the outcome. From the middle layers on (L31–L55), the size of the index in the content of a message also predicts how strongly the message is claimed. 

Equation 1 states this account precisely (Figure 10). A later computation reads the states of a message through a direction _w_ , the query of an attention head or a projection toward the output. For the same content in two roles, the readout differs by 



<!-- Start of picture text -->
w · h ( ℓ,i A ) − w · h ( ℓ,i U ) =  w · uℓ,i  +  w · � ε ( ℓ,iA ) − ε ( ℓ,i U ) � . (3)<br><!-- End of picture text -->

Because _RA_ is small, the self-index offset dominates the role-dependent part of _h_ (Section 3.1), so the source changes an output mainly through _w · u_ . A readout with _w · u ≈_ 0 gives the same 

20 

##### **(a) One displacement, two readouts** 



<!-- Start of picture text -->
Model<br>readout  w 1:   w 1 ⋅ u  ≈0<br>Input that does not Output unchanged<br>depend on the source U A S by the source<br>e.g. build on a correct step A all roles read alike same answer whoeverwrote the step<br>u<br>U<br>S<br>Input that depends own message shifted by  u readout  w 2:   w 2 ⋅ u  large Output follows<br>on the source the source<br>U S A<br>"Who wrote the previous<br>message?"; build on awrong step own message read apart "I wrote this"; more trustin its own record<br>(b) Three cases across models<br>No self-index Self-index without readout Self-index and self-reference<br>thinking<br>A "you" A "you"<br>A<br>U U U<br>S S S<br>the template formats the roles u  is present but a single pass u  is read in a single pass:<br>alike; there is nothing to read, does not map it to "you"; the model claims its own<br>with or without thinking thinking can supply the readout messages and only those<br><!-- End of picture text -->

The cases are nested: no model shows self-reference without a self-index. 

Figure 10: How the self-index yields self-reference: a schematic of the account in Section 6.3 (no data are plotted). (a) The model’s own message is shifted by the self-index offset _u_ over its whole representation (Equation 1). A readout _w_ with _w · u ≈_ 0 gives the same value for every role, and the output does not depend on the source; a readout aligned with _u_ separates the model’s own message, and the output follows the source (Equation 3). (b) The three groups of models in Section 4.5: no offset; an offset that a single pass does not read, where thinking supplies the readout in one of the four models; an offset read in a single pass. 

value whoever wrote the message; a readout aligned with _u_ separates the model’s own message. Both occur in Qwen3.8-27B, and the input determines which one acts. When the first step of a solution is correct, the answer does not depend on who wrote it (0.97 and 0.98; difference in the adoption index +0 _._ 009, 95% interval _−_ 0 _._ 007 to 0 _._ 030). When the step is wrong, the model adopts its own step more often (0.92 against 0.75; +0 _._ 110), and when it is asked who wrote a message, it claims its own (0.77, against 0.07 for the larger of User and System). Removing the direction of _u_ from the tokens after the message at L39 lowers the probability of “you” by 0.253, against 0.104 for a random direction of the same norm (Section 5.2). The readout directions themselves are not measured; the account infers them from which outputs change. 

In the same terms, the three groups of models in Section 4.5 are three cases (Figure 10b). Without a self-index, _u ≈_ 0, so _w · u ≈_ 0 for every readout: no computation can recover the source, and after reasoning the models claim at most 0.03 of their own messages. With a selfindex but without self-reference, _u_ is present at the response onset in nearly every layer, but on this account the readout that produces the answer has _w·u_ too small to change it. Thinking adds generated tokens that read the history again: in Qwen3.8-Flash-Next it recovers self-reference (0.66, and none of the external messages), whereas the GLM models and DeepSeek-R1-Distill- 

21 

Llama-70B, whose template has only a thinking mode, claim at most 0.09 of their own messages after reasoning. With both levels, as in Qwen3.8-27B, a single pass reads _u_ . The patching and steering that support this account were done in Qwen3.8-27B; for the other models, the cases rest on geometry and behavior. 

## **6.4 Thinking and the Readout of Self-Reference** 

Thinking is usually studied as a means of solving problems. Our results show that it also bears on whether a model recognizes its own messages. In Qwen3.8-27B, which recognizes them in a single pass, thinking makes the recognition more accurate (Section 4.4). In Qwen3.8-Flash-Next, which shares the chat template and has a self-index but does not recognize its own messages in a single pass, recognition appears only with thinking (Section 4.5). Thinking does not produce self-reference without a self-index: in the models that lack one, reasoning leaves their own messages unclaimed. On the two-level account, deliberate processing acts on the readout: it can make a self-index usable for self-reference where single-pass answers do not use it, but it does not replace the index. In the Qwen3.8 templates the thinking mode also adds a system instruction, and under the thinking rendering the self-index of Qwen3.8-Flash-Next on message content is stronger; our data do not separate the contributions of the reasoning, the instruction, and the stronger index. 

## **6.5 Self-Trust and Errors** 

The reasoning experiment shows a cost of the low level. A model that trusts its own records more also inherits their errors: a wrong step written by the model is adopted more often than the same wrong step from the user. This complements reports that models rarely correct their own reasoning [22] and contrasts with their tendency to defer to users [23]: for a record of fixed content, the source alone shifts how it is used, and the shift favors the model’s own record. Across models, this preference does not require a measurable self-index (Section 4.5), so its dependence on the index is established only for Qwen3.8-27B. 

## **6.6 Analogies and Their Limits** 

Research on human agency separates a feeling of agency, tied to comparator signals, from a judgement of agency that draws on context [24], and philosophy of mind separates a minimal from a narrative self [25]. The two levels found here have the same structure. Human perception, embodiment, and social attribution impose constraints absent from a text-generating network, so the comparison concerns the organization of the computation, not its implementation. In particular, the index we measure is attached to the Assistant slot; whether text the model actually generated, recognizable through its own style and likelihood [17], interacts with the slot-based index is open. 

## **6.7 A Conjecture on the One-Way Confusion** 

The confusion between the two external sources runs one way: System messages are assigned to the user with probability 0.72, whereas User messages are assigned to the system with probability 0.04. We conjecture that this reflects a difference in privilege between the two external roles, which instruction-hierarchy training makes explicit [14]: material from the higher level can be attributed to the user who deploys the model, but the user’s material is not raised to the system’s level. Our experiments do not test this reading, and it does not affect the division between inside and outside, which holds for both external roles. 

22 

# **7 Conclusion** 

Where, then, is the “self” of a large language model? At two levels, supported by three levels of evidence: the self-index persists across all layers and texts, the strength of self-reference is coupled to it, and interventions on the internal states change both the self-attribution and the use of the model’s own records. A self-index, predicted in advance, separates inside from outside: at every layer and in every test text, the two external roles, User and System, lie close to each other and apart from the model’s own Assistant role. The separation is produced by the network, not inherited from the role words, whose embeddings are almost equidistant. The model’s answers follow the same division: confusion within the outside is far more common than across the boundary, since a System message is assigned to the user with probability 0.72, while external messages are taken for the model’s own with probability 0.04 (User) and 0.07 (System). The index changes how the model reads its own text and makes it trust, and repeat the errors of, its own records. It is a vector offset on the whole representation that persists at every layer, including where no readout draws on it, and that can be present without changing the model’s output: an internal awareness of what is its own that need not show. Exchanging the states that carry it changes how the model treats its own output: with the content states of an own step, a step written by the user is adopted as the model’s own, and with the states that follow an own message, a User message is claimed as the model’s own. Self-reference, the ability to recognize its own messages, is built on this index through a separate readout and passes the model’s version of the mirror test; deliberate processing makes it more accurate. Across eight open-weight models, the two levels are nested: self-reference appears only together with a self-index, and in Qwen3.8-Flash-Next, which has the index, it appears only when the model reasons first. The levels do not follow model size or reasoning ability: functional selfawareness is an ability separate from problem solving, related to it but not proportional to it. We propose that self-reference in a language model is a higher-level ability built on a self-index, a content-independent displacement superimposed on the whole representation of the model’s own messages. 

# **Limitations** 

This paper concerns only functional self-awareness in a large language model, its function and its use in processing. It makes no claim about animals, plants, or humans, about subjective experience, or about levels of intelligence; the biological comparisons serve only to explain the structure of the two levels. The analyses of mechanism (patching, steering, reasoning, and item-level coupling) use a single model, Qwen3.8-27B. The cross-model comparison covers eight open-weight models, and among them only Qwen3.8-27B recognizes its own messages without thinking. In all eight models, the self-index coincides with template formatting that marks the model’s own history, so the comparison cannot separate the formatting from the model family. We do not measure general capability directly; in the cross-model comparison, model size and reasoning stand in for it. Qwen3.8-Flash-Next was tested in its FP8 release, controlled only by a simulated FP8 run of Qwen3.8-27B, and with 180 thinking items; Gemma-4-31B was tested only in English, and DeepSeek-R1-Distill-Llama-70B only in thinking mode, the only mode of its template. Future work will test larger models. 

# **References** 

- [1] Thomas Nagel. What Is It Like to Be a Bat? _The Philosophical Review_ , 83(4):435–450, 1974. 

23 

- [2] David J. Chalmers. Facing Up to the Problem of Consciousness. _Journal of Consciousness Studies_ , 2(3):200–219, 1995. 

- [3] Yuchen Li, Xintong Li, and Zongqi Fan. Functional Selfhood and First-Person Experience: Self-Indexing, Localized Presentation, and Constructed Continuity. PhilArchive preprint, `https://philpapers.org/rec/LIFSAC` , 2026. 

- [4] Shane Legg and Marcus Hutter. Universal Intelligence: A Definition of Machine Intelligence. _Minds and Machines_ , 17(4):391–444, 2007. 

- [5] Eric Bonabeau, Marco Dorigo, and Guy Theraulaz. _Swarm Intelligence: From Natural to Artificial Systems_ . Oxford University Press, 1999. 

- [6] Trinity B. Crapse and Marc A. Sommer. Corollary Discharge across the Animal Kingdom. _Nature Reviews Neuroscience_ , 9(8):587–600, 2008. 

- [7] James F. A. Poulet and Berthold Hedwig. The Cellular Basis of a Corollary Discharge. _Science_ , 311(5760):518–522, 2006. 

- [8] Sarah-Jayne Blakemore, Daniel M. Wolpert, and Chris D. Frith. Central Cancellation of Self-Produced Tickle Sensation. _Nature Neuroscience_ , 1(7):635–640, 1998. 

- [9] Gordon G. Gallup. Chimpanzees: Self-Recognition. _Science_ , 167(3914):86–87, 1970. 

- [10] Joshua M. Plotnik, Frans B. M. de Waal, and Diana Reiss. Self-Recognition in an Asian Elephant. _Proceedings of the National Academy of Sciences_ , 103(45):17053–17057, 2006. 

- [11] Diana Reiss and Lori Marino. Mirror Self-Recognition in the Bottlenose Dolphin: A Case of Cognitive Convergence. _Proceedings of the National Academy of Sciences_ , 98(10):5937– 5942, 2001. 

- [12] Helmut Prior, Ariane Schwarz, and Onur Güntürkün. Mirror-Induced Behavior in the Magpie (Pica pica): Evidence of Self-Recognition. _PLoS Biology_ , 6(8):e202, 2008. 

- [13] Charles Ye, Jasmine Cui, and Dylan Hadfield-Menell. Prompt Injection as Role Confusion. In _International Conference on Machine Learning_ , 2026. ICML 2026; arXiv v6 verified. 

- [14] Eric Wallace, Kai Xiao, Reimar Leike, Lilian Weng, Johannes Heidecke, and Alex Beutel. The Instruction Hierarchy: Training LLMs to Prioritize Privileged Instructions, 2024. 

- [15] Siqi Zeng. Who is In Charge? Dissecting Role Conflicts in Instruction Following, 2025. Mech Interp Workshop (NeurIPS 2025) poster; arXiv v2 verified. 

- [16] Christopher Ackerman and Nina Panickssery. Inspection and Control of Self-GeneratedText Recognition Ability in Llama3-8b-Instruct. In _International Conference on Learning Representations_ , 2025. 

- [17] Asvin G. and Jack Lindsey. From Simulation to Enaction: Post-trained language models recognize and react to their own generations, 2026. 

- [18] Christina Lu, Jack Gallagher, Jonathan Michala, Kyle Fish, and Jack Lindsey. The Assistant Axis: Situating and Stabilizing the Default Persona of Language Models, 2026. 

- [19] Daniele Potertì, Andrea Seveso, and Fabio Mercorio. Designing Role Vectors to Improve LLM Inference Behaviour, 2025. 

24 

- [20] Jędrzej Maczan. "As a Language Model...": Chat Template Switches LLM Self-Referential Voice and Activation Steering Reproduces It, 2026. arXiv reports acceptance to COLM 2026 Workshop on Efficient Reasoning and KONVENS 2026 Eval4SD; exact submission month metadata inconsistent. 

- [21] Xu Pan, Jingxuan Fan, Zidi Xiong, Ely Hahami, Jorin Overwiening, and Ziqian Xie. UserAssistant Bias in LLMs, 2025. arXiv v3 revised in 2026. 

- [22] Jie Huang, Xinyun Chen, Swaroop Mishra, Huaixiu Steven Zheng, Adams Wei Yu, Xinying Song, and Denny Zhou. Large Language Models Cannot Self-Correct Reasoning Yet. In _International Conference on Learning Representations_ , 2024. 

- [23] Mrinank Sharma, Meg Tong, Tomasz Korbak, David Duvenaud, Amanda Askell, Samuel R. Bowman, et al. Towards Understanding Sycophancy in Language Models. In _International Conference on Learning Representations_ , 2024. 

- [24] Matthis Synofzik, Gottfried Vosgerau, and Albert Newen. Beyond the Comparator Model: A Multifactorial Two-Step Account of Agency. _Consciousness and Cognition_ , 17(1):219– 239, 2008. 

- [25] Shaun Gallagher. Philosophical Conceptions of the Self: Implications for Cognitive Science. _Trends in Cognitive Sciences_ , 4(1):14–21, 2000. 

- [26] Nora Belrose, Igor Ostrovsky, Lev McKinney, Zach Furman, Logan Smith, Danny Halawi, Stella Biderman, and Jacob Steinhardt. Eliciting Latent Predictions from Transformers with the Tuned Lens, 2023. arXiv v6 verified. 

25 

