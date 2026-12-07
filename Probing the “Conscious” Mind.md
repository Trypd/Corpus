**Probing the “Conscious” Mind**<sup>1</sup> **: Selective Access and Global Workspace in Vision-Language Models** 

**Jiahao Huang**<sup>1</sup> **Jun Wang**<sup>2</sup><sup>_†_</sup> 1 Imperial College London, UK 2 University College London, UK _†_ Corresponding author. 

### **Abstract** 

Vision-language models (VLMs) integrate visual and textual information to perform a range of multimodal tasks, but their outputs do not reveal the models’ internal concept representations. In brain science, global workspace theory (GWT) proposes that information is selected from multiple parallel brain processes, integrated in a shared workspace, and made available to different specialised processes. In this work, we investigate multimodal concept processing in VLMs in relation to these global workspace functions. We introduce the Multimodal Concept Lens (MC-Lens), a multimodal Jacobian lens that combines vision encoder and language decoder lenses. Both lenses map intermediate states into a shared semantic space defined by the decoder’s output vocabulary, allowing us to compare concept accessibility across visual and language processing. MC-Lens also supports internal concept interventions to examine the role of accessed concepts in downstream computation. Our experiments address four related aspects. **(i) Accessibility and selective access.** Multimodal concept information is readable in intermediate states and can be selectively accessed according to task demands. We extend the “readout carriers” from a single name token to a set of tokens, to better capture and express concept information and support subsequent counterfactual experiments. **(ii) Concepts in downstream computation.** Counterfactual experiments show that the concept information we access is not only readable, but also participates in downstream computation and reasoning. **(iii) Development of cross-modal alignment and selective access.** We develop two J-space based metrics to track cross-modal concept alignment. In controlled VLM training, these metrics reflect its development more clearly than hidden state cosine. The experiment also shows that reliable selective access develops later in training than concept accessibility. **(iv) Shared functions across models.** Across VLM families and sizes, we find shared patterns of concept accessibility, query-dependent selectivity and cross-task intervention effects, despite differences in internal organisation. Together, these findings provide an experimental basis for studying GWT in multimodal artificial systems, and open a way to investigate how GWT can guide improvements in cross-modal alignment. 



<!-- Start of picture text -->
Image input Vision-language model Language decoder<br>DL Output head<br>Vision encoder<br>dog<br>E25 tree D30 dog 30 tree 484 cat 1 cat<br>cat ⋮ Text output<br>D26 dog 52 tree 348 cat 13<br>Text input ⋮ J-space geometry similarity<br>“Look at the image. D23 1016 dog 7619 tree 2876 cat<br>Which animal is farther<br>from the camera? ⋮<br>Answer with exactly one English Connector<br>noun and no explanation.”<br>V-Lens Norm WU L-Lens Enc. Conn. Dec.<br>Shared output vocabulary Inference image token<br>V-Lens text token<br>… dog … tree … cat … L-Lens template<br>Spatial readout Concept accessibility<br>Concept: Objects Concept: Colour Query: Foreground animal ( dog ) Query: Background animal ( cat )<br>1 1<br>dog dog<br>10 cat 10 cat<br>100 100<br>1k 1k<br>10k 10k<br>100k 100k<br>dog cat tree yellow brown green black 0 10 21 30 34 0 10 21 30 34<br>grass road below cutoff red gray white below cutoff Decoder layer Decoder layer<br>Estimated workspace<br>Dec.<br>Conn.<br>Enc.<br>Vocabulary rank<br><!-- End of picture text -->

Figure 1: **Our proposed Multimodal Concept Lens (MC-Lens).** The vision encoder lens (V-Lens) reads object and colour concepts across image patches, while the language decoder lens (L-Lens) tracks how the question changes concept accessibility in the decoder. Both use a shared output vocabulary. Decoder numbers are vocabulary ranks, with smaller values indicating greater concept accessibility. 

> 1Here, we use “conscious” to describe functional properties associated with conscious access in global workspace theory. We do not claim that these models possess consciousness or subjective experience. 

1 

## **1 Introduction** 

Vision-language models (VLMs) can effectively integrate visual and textual information to perform a range of multimodal tasks (Alayrac et al., 2022; Li et al., 2023; Liu et al., 2023; Bai et al., 2025). For example, we can ask a VLM to identify an object in an image or describe its colour, and these questions require the model to extract different information from the same image and integrate it with the textual query. However, although current VLMs can readily answer these questions, their outputs do not reveal their internal concept representations. A VLM can also answer a visual question incorrectly even when the visual information needed to answer it remains readable from its intermediate states (Fu et al., 2025). 

Existing interpretability methods aim to identify information in internal states and examine its role in producing model outputs (Alain and Bengio, 2016; Neo et al., 2025; Kaduri et al., 2025). Gurnee et al. (2026) proposed the Jacobian Lens (J-Lens), a Jacobian-based method that provides vocabulary-based readouts of intermediate language-model states. Specifically, it maps the model’s intermediate hidden states into the space of final-layer decoder states via averaged Jacobian matrices, and provides concept directions for counterfactual intervention experiments. Using J-Lens, Gurnee et al. (2026) identify functional and structural properties associated with a global workspace in large language models (LLMs). 

In brain science, global workspace theory (GWT) (Baars, 2005; Baars and Franklin, 2007; Dehaene et al., 1998) is an influential theory of consciousness that explains how information from different sources is integrated to support flexible cognition. The core hypothesis of this theory is that information is selected from the multiple parallel processes in the brain, integrated in a shared workspace, and made available to different specialised processes. Building on the J-Lens study, we extend this analysis to concept information expressed through different modalities, and processed across the visual and language components of VLMs. 

In this paper, we introduce the Multimodal Concept Lens (MC-Lens), a multimodal Jacobian lens that combines a vision encoder lens (V-Lens) and a language decoder lens (L-Lens). V-Lens can access concept information from intermediate vision encoder states before visual information is combined with the text input in the decoder. L-Lens can access concept information from decoder states during the integration of visual and textual inputs, allowing us to examine selective access under different text queries and during autoregressive generation. Both V-Lens and L-Lens map intermediate states into a shared semantic space defined by the decoder’s output vocabulary, so we can compare concept accessibility during multimodal information integration and processing. Figure 1 illustrates these readouts in a visual question answering (VQA) example. We conduct counterfactual experiments using MC-Lens, where we intervene on intermediate state components associated with the accessed concepts and observe the resulting model outputs, to infer the role of these concepts in downstream computation. In addition, we also investigate the functional properties and internal organisation of multimodal concept processing in VLMs in relation to GWT. Specifically, our experiments address four related aspects. 

**(i) Accessibility and selective access.** Our experiments show that multimodal concept information is readable in intermediate states and can be selectively accessed according to task demands. Spatial readouts further reveal object identity and attributes such as colour and material at a fine spatial scale. In addition, we extend the “readout carriers” used to express a concept, from a single name token to a set of tokens. This extension helps us better capture and express concept information in intermediate states, and supports subsequent counterfactual experiments on its role in downstream computation. 

**(ii) Concepts in downstream computation.** The counterfactual experiments indicate that the concept information we access is not merely shown on a “display board”, but also participates in downstream computation and reasoning. In causal reasoning VQA tasks, we perform counterfactual interventions on intermediate concept representations, and find that these interventions 

2 

can redirect answers to questions requiring multiple steps of reasoning, or influence multiple aspects of downstream reasoning. And we find that these effects generally become stronger as we expand the “readout carriers” using larger concept direction sets. 

**(iii) Development of cross-modal alignment and selective access.** We develop two J- space based metrics to track correspondence between visual states and language-defined concepts. We also construct a controlled VLM training setting for vision-language alignment, and evaluate these metrics across checkpoints at different stages of training. Our experiments show that our proposed metrics reflect the development of cross-modal concept alignment more clearly than the hidden state cosine baseline. Concept readouts from the same checkpoints further show that concept accessibility improves early in alignment training, whereas reliable selective access develops later. 

**(iv) Shared functions across models.** We extend our experiments to VLMs of different sizes from multiple model families (Bai et al., 2025; Wu et al., 2024; Gemma Team, 2025). Across these models, we find shared patterns of concept accessibility, query-dependent selectivity and cross-task intervention effects, despite differences in their internal workspace organisation. 

Together, these findings provide an experimental basis for studying GWT in multimodal artificial systems, and open a way to investigate how GWT can guide improvements in cross-modal alignment. 

## **2 MC-Lens: A Jacobian Lens for Multimodal Concepts** 

In general, a VLM’s output provides only a limited view of its internal processing. For example, a VLM may correctly identify a bicycle in a photograph, but the answer itself does not tell us where the concept of _bicycle_ appears inside the model. 

Therefore, we develop MC-Lens, a Jacobian-based method inspired by J-Lens (Gurnee et al., 2026), to access concept information from intermediate states in the VLM and to investigate the role of the accessed concepts in downstream computation and reasoning. In this section, we focus on the mathematical formulation of MC-Lens. 

### **2.1 Multimodal Jacobian Lenses** 

In this part, we introduce MC-Lens, a multimodal Jacobian lens that combines V-Lens and L-Lens. V-Lens and L-Lens both apply an averaged Jacobian matrix to measure the effects of intermediate hidden states on the final-layer decoder hidden states in the VLM. V-Lens measures the effect of an intermediate vision encoder state on the final-layer decoder hidden state, while L-Lens measures the corresponding effect of an intermediate language decoder state. 

For a multimodal input _x_ , let _h_<sup>_m_</sup> _ℓ,p_<sup>(</sup><sup>_x_)</sup><sup>_∈_R</sup><sup>_dm_denote the intermediate state at layer</sup><sup>_ℓ_and position</sup> _p_ , where _m ∈{E, D, C}_ marks the vision encoder, the language decoder and the connector, respectively. Here, _p_ indexes positions in the corresponding patch or token sequence. The connector maps the encoder patches into decoder tokens. The final state _h_<sup>_D_</sup> _L,q_<sup>(</sup><sup>_x_)</sup><sup>_∈_R</sup><sup>_dD_isthe</sup> decoder state after the final layer _L_ at position _q_ , before the final normalisation. We take the partial derivatives of the final state _h_<sup>_D_</sup> _L,q_<sup>(</sup><sup>_x_)withrespecttotheintermediatestate</sup><sup>_hm_</sup> _ℓ,p_<sup>(</sup><sup>_x_)to</sup> measure the effect of a small change _δh_<sup>_m_</sup> _ℓ,p_<sup>onthefinalstate.Thesepartialderivativesformthe</sup> Jacobian matrix _J_<sup>_m_</sup> _ℓ,p→q_<sup>(</sup><sup>_x_)</sup><sup>_∈_R</sup><sup>_dD×dm_andgiveafirst-orderTaylorapproximationoftheeffect:</sup> 



<!-- Start of picture text -->
∂h D L,q ( x )<br>Jℓ,p m →q ( x ) = m ∈{E, D, C}, (1)<br>∂h m ℓ,p ( x ) ,<br><!-- End of picture text -->



<!-- Start of picture text -->
δh D L,q ≈ J ℓ,p m →q ( x )  δhm ℓ,p . (2)<br><!-- End of picture text -->

3 

Figure 2 illustrates these local Jacobians for selected encoder and decoder states. 

However, such a Jacobian matrix mixes two things: the particular use of the intermediate state in the current context, and the general effect it has on later outputs across contexts. J-Lens (Gurnee et al., 2026) isolates the general effect by averaging the Jacobian matrices within and across inputs. Specifically, within each input, it sums the Jacobian matrices over the final-layer positions _q_ and averages over the intermediate positions _p_ , and it then averages across a corpus of text prompts. In this way, for a given model, we obtain one averaged Jacobian matrix per layer, which serves as the lens for that layer. 

This uniform averaging strategy in J- Lens (Gurnee et al., 2026) suits a language model, since all input positions belong to the same category of text tokens. However, in 



<!-- Start of picture text -->
“What is this object?”<br>Vision encoder Language decoder<br>Connector<br>visual patch Forward pass<br>visual token Encoder Jacobian<br>text token Decoder Jacobian “bicycle”<br><!-- End of picture text -->

Figure 2: **Local Jacobians in a VLM.** Squares and circles denote hidden states at patch or token positions. Red and blue dashed arrows show local Jacobians from encoder and decoder states at _p_ to the same final-layer decoder state at _q_ . 

VLMs, image tokens often greatly outnumber text tokens (Yang et al., 2025), while text tokens carry the question and other task information and can disproportionately influence the final output (Chen et al., 2024; Deng et al., 2025). The uniform averaging strategy over the whole sequence would therefore give image positions a larger total weight than text positions in the lens estimate. In addition, in a VLM, the vision encoder processes a sequence of image patches, and the language decoder processes a mixed sequence of image, text and template tokens, so the two lenses need different position sets. We therefore present a unified formulation for V-Lens and L-Lens, and then specify the settings for each lens. 

We estimate V-Lens and L-Lens from _N_ VQA examples _xi_ , each consisting of an image, a question and the corresponding answer. For each VQA example _i_ , _Pi_ is the set of positions _p_ of the intermediate states, and _Qi_ is the set of positions _q_ of the final-layer decoder states in Equation 1. 

The intermediate position set _Pi_ depends on the lens: for V-Lens it contains the encoder patch positions, and for L-Lens the decoder token positions. We further group _Pi_ into categories _Ci,c_ , indexed by a category set _K_ . For V-Lens, _K_ has a single category containing all patches, and for L-Lens it has three categories: image, text and template tokens. We average within each category and then across categories. This gives each category equal total weight, regardless of how many tokens it contains. 

The final-layer position set _Qi_ is the same for both lenses and contains only the text positions in the decoder. We exclude the decoder image positions from _Qi_ for two reasons: 1) The model produces no output at these image token positions, and we do not study the effects of intermediate states on these image token states. 2) Image tokens are numerous, and their terms, if included, would dominate the sum and hide the effects on the text positions that we care about. Appendix A.1 lists further excluded positions. 

4 

To sum up, we formulate the estimation of both lenses in one unified form: 



<!-- Start of picture text -->
Jℓ,p m ( xi ) = � Jℓ,p m →q ( xi ) , m ∈{E, D, C}, (3)<br>q∈Qi<br>1 1<br>Jℓ m ( xi ) = � � Jℓ,p m ( xi ) , Pi = � Ci,c, (4)<br>|K| |Ci,c|<br>c∈K p∈Ci,c c∈K<br>N<br>Jℓ m = N 1 � Jℓ m ( xi ) , (5)<br>i =1<br><!-- End of picture text -->

where Equation 3 collects the effect of position _p_ on all text positions, Equation 4 averages these effects within an example with the category balance described above, and Equation 5 averages over examples. The lens _Jℓ_<sup>_m∈_R</sup><sup>_dD×dm_is fixed after estimation and can be applied across inputs</sup> and positions. 

**L-Lens.** For L-Lens ( _m_ = _D_ ), we group the intermediate position set _Pi_ of the decoder into image tokens, text tokens and template tokens. Image tokens originate from the connector outputs of the encoder patches, text tokens cover the question and the answer, and template tokens are the formatting and control tokens of the prompt template. 

Since the decoder uses causal attention, the final state at position _q_ does not depend on positions _p > q_ , so the Jacobian matrix is zero for _q < p_ , and the sum in Equation 3 runs over _q ≥ p_ . With these settings, Equations 3–5 combine into 



<!-- Start of picture text -->
N 1 1 ∂h D L,q ( xi )<br>Jℓ D = N 1 � i =1 |K| c � ∈K |Ci,c| p � ∈Ci,c q � ∈Qi ∂h D ℓ,p ( xi ) , K  =  { img ,  txt ,  tpl }. (6)<br>q≥p<br><!-- End of picture text -->

Compared with J-Lens (Gurnee et al., 2026), L-Lens balances the three token categories over the intermediate positions _p_ , and restricts the final-layer positions _q_ to the text positions. 

**V-Lens.** For V-Lens ( _m_ = _E_ ), the Jacobian matrix is computed by backpropagation through the connector and the whole decoder. The intermediate position set _Pi_ contains the encoder patch positions, which form a single category, _K_ = _{_ patch _}_ with _Ci,_ patch = _Pi_ , so the category average in Equation 4 reduces to a plain average over all patches. The final-layer position set _Qi_ is the same text position set as for L-Lens. We do not apply the causal condition _q ≥ p_ , since encoder patches and decoder tokens belong to different sequences. With these settings, Equations 3–5 combine into 



<!-- Start of picture text -->
N 1 ∂h D L,q ( xi )<br>Jℓ E = N 1 � i =1 |Pi| p � ∈Pi q � ∈Qi ∂h E ℓ,p ( xi ) . (7)<br><!-- End of picture text -->

The same construction applies to intermediate connector states with _m_ = _C_ , since the connector processes only the encoder patches (Appendix A.1). 

### **2.2 Vocabulary-Based Concept Readout** 

Suppose a VQA task asks the model to identify the object in an input image of a bicycle. The model can easily answer “bicycle”. However, this answer alone does not tell us where the concept of _bicycle_ appears inside the model. Here, we want to figure out at which layer this concept already appears in the model’s internal states before the answer is produced. 

5 



<!-- Start of picture text -->
(A) V-Lens & L-Lens concept readout<br>Inference image patch<br>“What color is the metal part?”<br>V-Lens image token<br>L-Lens text token<br>Vision encoder Language decoder<br>Vocabulary<br>Connector 1 ␣green<br>2 ␣g<br>3 ␣dark<br>⋮⋮<br>L-Lens 136 ␣bicycle<br>“green”<br>Model output<br>Vocabulary<br>1 ␣bicycle<br>2 ␣bike<br>3 ␣wheel<br>⋮⋮<br>Patch averaging Centring V-Lens 327 ␣car<br>(B) Readout positions (C) Reference centring<br>Mean over positions One position State averaging for reference set<br>Centring<br>Before centring After centring<br><!-- End of picture text -->

Figure 3: **Concept readout and reference centring. (A)** V-Lens and L-Lens map intermediate states into the decoder’s final-layer state space, then use its output head to rank vocabulary tokens. **(B)** The readout state is taken from one position or averaged over a position set _S_ . **(C)** Reference centring subtracts _µℓ_ , the mean state over reference inputs. 

In this part, we use MC-Lens to read an intermediate state by projecting the state onto the decoder’s output vocabulary (Figure 3 (A)). The readout gives a logit for every word in the vocabulary. We then rank all words by these logits, and the ranks tell us which words the state is close to. 

In this VQA example of identifying a bicycle, if an intermediate state ranks the word “bicycle” near the top, we regard the concept as readable in that state, and we use the rank of the concept name to measure how accessible the concept is. The concept readout here corresponds to one token in the vocabulary, so we call such a concept a single-token concept.<sup>2</sup> 

We write _hℓ,p_ ( _x_ ) _∈_ R<sup>_d_</sup> for the intermediate state at layer _ℓ_ and position _p_ , and _Jℓ_ for the estimated lens at layer _ℓ_ .<sup>3</sup> Specifically, we view the intermediate state to be read, _h ∈_ R<sup>_d_</sup> , as a vector from the origin, and use the estimated lens _Jℓ_ to map its direction into the final-layer decoder state space. The resulting vector _Jℓh_ has the same form as a final-layer decoder hidden state, so we apply the decoder’s final normalisation Norm and unembedding matrix _WU_ to it, in the same way as the model computes its next-token logits. Each row of the unembedding 

> 2A word can be tokenised in different ways. In the Qwen3-VL tokeniser, for example, `bicycle` without a leading space is split into the sub-word tokens `b` and `icycle` , while `␣bicycle` with its leading space is one token. Here we first discuss the latter case, where one token represents a concept. 

> 3These are the _hmℓ,p_<sup>(</sup><sup>_x_),</sup><sup>_J_</sup> _ℓ_<sup>_m_</sup> and _d_<sup>_m_</sup> of Section 2.1. We omit the superscript _m_ when the network is clear from context. 

6 

matrix _WU_ corresponds to one vocabulary token, _WU_ = [ _u_ 1 _· · · uw · · · u|V|_ ]<sup>_⊤_</sup> _∈_ R<sup>_|V|×dD_</sup> , where _|V|_ is the vocabulary size and _uw ∈_ R<sup>_dD_</sup> is the transpose of row _w_ . For state _h_ , we take the logit of token _w_ as its score: 



<!-- Start of picture text -->
score ℓ ( w | h ) =  u ⊤ w Norm[ Jℓh ]  , (8)<br><!-- End of picture text -->

and softmax over the vocabulary gives the readout distribution: 



<!-- Start of picture text -->
lens ℓ ( h ) = softmax( WU  Norm[ Jℓh ])  , (9)<br><!-- End of picture text -->

which has the same form as the J-Lens readout (Gurnee et al., 2026). 

**Readout positions.** We use different position sets for V-Lens in the vision encoder and L- Lens in the language decoder to select the intermediate state _h_ . In the vision encoder, V-Lens reads either the state of a single patch or the mean state of all image patches. A single patch state tells us which concepts are readable at the corresponding spatial location, and the mean state over patches provides a readout for the whole image. 

In the language decoder, L-Lens likewise reads either the state of a single token or the mean state over a set of tokens. For a single state, we typically read the pre-answer state, the decoder state at the last token position before the answer. This state tells us which concepts are readable after the model has combined the image with the question and right before it answers. For a mean state, we average the decoder image-token states. These tokens originate from the encoder patches through the connector, so their mean is the decoder counterpart of the mean patch state. We write _h_<sup>¯</sup> _ℓ_ ( _x_ ) for the mean state over a set _S_ of readout positions, so the state _h_ in Equations 8 and 9 is either a single state or a mean state (Figure 3 (B)): 



<!-- Start of picture text -->
 hℓ,p ( x ) , a single position p,<br>h ( x ) = (10)<br> h ¯ ℓ ( x ) = 1 � hℓ,p ( x ) , the mean over the readout positions S.<br>|S|<br> p∈S<br><!-- End of picture text -->

In the bicycle VQA example, reading a patch in the bicycle region via V-Lens tells us whether the concept _bicycle_ is readable at that spatial location, and reading the mean patch state via V-Lens tells us whether it is readable from the photograph as a whole. Reading the pre-answer state via L-Lens tells us whether _bicycle_ is readable in the internal state after the model has collected the information from the image and the question, right before it answers. 

**Reference centring.** The readout method described so far works well for the pre-answer state, but has a limitation for visual states (encoder patch states and decoder image-token states). The same tokens tend to appear near the top for different images, and the name of the object in the image is buried below tokens that are uninformative about the object. 

We assume that intermediate states contain a large component common to different images, and this component enters the scores in Equation 8 together with the image-specific part. This assumption is also consistent with the findings of Shukor and Cord (2024), who observed that mean visual-token states from different images point in similar directions in the language decoder. We therefore introduce reference centring (Figure 3 (C)), which subtracts a reference state from _h_ before the readout. For the reference state, we compute the readout state in the same way as in Equation 10, at the same layer, for each of _N_ ref natural reference images _x_<sup>ref</sup> _r_ (ordinary photographs). We then average these states: 



<!-- Start of picture text -->
 N ref<br> 1 � h ( x ref r ) , with reference centring ,<br>µℓ =  N ref r =1 (11)<br><br>0 , without reference centring .<br><!-- End of picture text -->

7 

We subtract _µℓ_ from _h_ to remove this common component and use _µℓ_ as a new origin for the readout, so the readout ranks tokens by how the state of this image differs from an “average” image. Replacing _h_ by _h − µℓ_ in Equations 8 and 9 gives the centred readout: 



<!-- Start of picture text -->
score ℓ ( w | h, µℓ ) =  u ⊤ w Norm[ Jℓ ( h − µℓ )]  , (12)<br><!-- End of picture text -->



<!-- Start of picture text -->
lens ℓ ( h, µℓ ) = softmax( WU  Norm[ Jℓ ( h − µℓ )])  , (13)<br><!-- End of picture text -->

with _h_ given by Equation 10 and _µℓ_ by Equation 11. Without centring, _µℓ_ = 0 and Equations 12 and 13 reduce to Equations 8 and 9. 

In the bicycle VQA example, the pre-answer state read via L-Lens tends to rank `␣bicycle` near the top, while the mean patch state read via V-Lens and the mean image-token state read via L-Lens both tend to rank uninformative tokens near the top, such as `␣photo` , `␣image` and `**` , which appear for almost every image and say nothing about the bicycle. After centring, the two visual readouts tend to rank `␣bicycle` much higher, and the uninformative tokens tend to drop out of the top ranks. 

### **2.3 Constructing Concept Direction Sets** 

So far, we have used MC-Lens to access concept information from intermediate hidden states in a verbalised form. However, we found that the hidden state usually carries more information about a concept than its name token expresses. For example, in the bicycle VQA task, `␣bicycle` is not the only token that expresses the concept, for two reasons. (1) Different word forms may express the same concept, such as `␣Bicycle` , `␣bike` and `␣bicycles` . (2) Surrounding concepts can also express part of the meaning of this concept. Some are concepts that are closely linked to a bicycle, such as `␣riders` and `␣road` , and some are parts of a bicycle or the category it belongs to, such as `␣handle` and `␣transport` .<sup>4</sup> 

This phenomenon is especially pronounced in VLMs. In an LLM, the word “bicycle” enters the hidden state as the token `␣bicycle` itself. However, in a VLM, the concept enters from the image, which has no such token to anchor it, so we expect the concept to be spread over more vocabulary tokens in the hidden state. The readout and counterfactual experiments in Sections 3.2 and 5.1 support this view. 

In this part, we therefore describe a concept with a set of tokens rather than one token. J- Lens describes a single-token concept by the vocabulary direction of its token (Gurnee et al., 2026). Here, we select a set of tokens for each concept and use their vocabulary directions as its concept directions. Together, these directions form the concept direction set. We choose these vocabulary tokens in two ways: (1) word-form selection and (2) greedy selection via J-space reconstruction. Below, we first review the definitions of vocabulary direction and J-space from J-Lens, and then describe the two selection methods. 

To define vocabulary directions, we use the unnormalised score of token _w_ for state _h_ :<sup>5</sup> 



<!-- Start of picture text -->
score ∗ ℓ ( w | h ) =  u w ⊤Jℓh  = ( J ℓ ⊤uw ) ⊤h. (14)<br><!-- End of picture text -->

Moving the state along _Jℓ_<sup>_⊤uw_raisesthisscorefasterthanmovingalonganyotherdirection,so</sup> this vector can be regarded as the direction of token _w_ in the intermediate state space. Since we care about the direction of the vector rather than its length, we normalise the vector to unit 

> 4Here we mean concepts associated with a single object, rather than other objects present in the image. Even when the image shows a bicycle against a blank background, the hidden state may still carry information associated with `␣riders` , `␣road` and `␣handle` . 

> 5The superscript _∗_ indicates that the decoder’s final normalisation Norm in Equation 8 is omitted. 

8 



<!-- Start of picture text -->
(A) Word-form selection (B) Greedy selection<br>Pre-defined word-form levels Word-form sets  Iterative token selection Greedy sets<br>␣ bicycle<br>bicycle core concept<br>␣ bicycle<br>Name token ␣ bicycle<br>␣ Bik<br>Case and leading-space ␣ bike<br>variants ␣ Bicycle<br>␣ Bik ␣ road<br>Inflections, aliases …<br>and translations<br>␣ bike ␣ bicycles<br>First tokens of … ␣ riders ␣ handle<br>multi-token forms …<br>␣ B b ␣ gravel ␣ fork<br>… …<br>Token selected by both methods Concept name ␣ Leading space<br><!-- End of picture text -->

Figure 4: **Two ways to construct concept direction sets for** **_bicycle_ . (A)** Word-form selection starts with the name-token set _F_ 0 and adds tokens for further word forms to obtain the cumulative word-form sets _F≤j_ . **(B)** Greedy selection reconstructs the state difference ∆ _z_ using vocabulary directions, producing the greedy sets _J_ @ _k_ for different budgets _k_ . 

length and call the resulting vector the vocabulary direction of _w_ , following J-Lens (Gurnee et al., 2026). We write the raw vector as _ϕℓ,w_ and the vocabulary direction as _ϕ_<sup>¯</sup> _ℓ,w_ : 



<!-- Start of picture text -->
ϕℓ,w<br>ϕℓ,w =  Jℓ ⊤uw ∈ R d, ϕ ¯ ℓ,w = ∈ R d . (15)<br>∥ϕℓ,w∥ 2<br><!-- End of picture text -->

The J-space can then be constructed from the vocabulary directions. Here, _k_ limits the number of vocabulary directions used to represent a state. The J-space _Jℓ,k_ is defined as 



<!-- Start of picture text -->
Jℓ,k = awϕ ¯ ℓ,w :  aw ≥ 0 , ∥a∥ 0 ≤ k ⊆ R d , (16)<br>�� w∈V �<br><!-- End of picture text -->

where _a_ = ( _aw_ ) _w∈V_ is the vector of coefficients and _∥a∥_ 0 counts how many coefficients are nonzero. 

We select the tokens of the concept direction sets in two ways, word-form selection and greedy selection, as illustrated for _bicycle_ in Figure 4. 

**Word-form selection.** Word-form selection picks the tokens that name the concept, including its case forms, inflections, aliases and translations. For each concept _c_ , we first fix its name, such as “bicycle”. The four levels below collect the tokens derived from this name and from related words, as Figure 4 (A) illustrates for _bicycle_ . In the examples, `␣` marks a leading space. • _F_ 0( _c_ ): the name token, the concept name with a leading space, if it is a single token (e.g. `␣bicycle` ). 

- _F_ 1( _c_ ): other single-token forms of the concept name, differing in capitalisation or leading space (e.g. `␣Bicycle` ). 

- _F_ 2( _c_ ): other single-token words for the concept, including inflections, aliases and translations (e.g. `␣bike` and `␣bicycles` ). 

- _F_ 3( _c_ ): the first tokens of multi-token forms of the concept name (e.g. `b` from `bicycle` and `␣B` from `␣BICYCLE` ). 

9 

We combine the levels into cumulative word-form sets: 



<!-- Start of picture text -->
F≤j ( c ) = � j Fi ( c )  ⊆V, j ∈{ 0 ,  1 ,  2 ,  3 }. (17)<br>i =0<br><!-- End of picture text -->

We call _F_ 0( _c_ ) the name-token set, since it contains only the name token. 

**Greedy selection.** The word-form selection we described above is based on pre-defined tokens, which does not guarantee that the hidden state actually uses these vocabulary directions for expressing the concept. Here we introduce greedy selection to reconstruct the concept-specific part of the hidden state, using vocabulary directions chosen from the whole vocabulary. J- Lens uses a related sparse decomposition to analyse which vocabulary directions are active in a state (Gurnee et al., 2026). We instead use the selected tokens as the direction set of a concept, for both readout and intervention. 

Let _hℓ_ ( _x_ ) _∈_ R<sup>_d_</sup> be the hidden state for an input _x_ expressing concept _c_ , and let _R_ ( _c_ ) be the set of other concepts used for comparison under the same question. For each comparison concept _c_<sup>_′_</sup> , we average its states over its _nc′_ inputs _xi,c′_ . The comparison mean _µ_<sup>comp</sup> _ℓ,c_ and the state difference ∆ _zℓ,c_ are 



<!-- Start of picture text -->
nc′<br>1 1<br>µ comp ℓ,c = � � hℓ ( xi,c′ ) , (18)<br>|R ( c ) | c ′ ∈R ( c ) � nc′ i =1 �<br>∆ zℓ,c =  hℓ ( x )  − µ comp ℓ,c . (19)<br><!-- End of picture text -->

We subtract this mean _µ_<sup>comp</sup> _ℓ,c_ to reduce information shared across the inputs. We then use the centred state ∆ _zℓ,c_ as the reconstruction target. 

We want to find a set of at most _k_ vocabulary directions whose non-negative combination is closest to ∆ _zℓ,c_ . However, it is not feasible to search over all choices of _k_ tokens, so we build the set one token at a time with a greedy procedure based on orthogonal matching pursuit (Mallat and Zhang, 1993; Pati et al., 1993). Let _V_<sup>_′_</sup> _⊆V_ be the eligible tokens, whose text contains at least one letter. Let _Wt_ be the tokens selected after _t_ iterations and _Bt_ be the matrix whose columns are the unit vocabulary directions of the tokens in _Wt_ . _et_ is the remaining difference. We start with _W_ 0 = ∅, an empty _B_ 0 and _e_ 0 = ∆ _zℓ,c_ . Each iteration has three steps, illustrated in Figure 5. 



<!-- Start of picture text -->
Stop if<br><!-- End of picture text -->

**Step 1: Select** 

**Step 3: Update Step 2: Refit** 

Figure 5: **Greedy selection.** One iteration selects a direction, refits all coefficients by non-negative least squares (NNLS), and updates the remaining difference. Layer and concept subscripts are omitted. 

Step 1: we pick the token whose vocabulary direction has the largest inner product with the remaining difference. We then add it to the set and append its unit direction to the matrix: 



<!-- Start of picture text -->
wt = arg max ϕ ¯ ⊤ ℓ,w et− 1 . (20)<br>w∈V ′ \Wt− 1<br>Wt =  Wt− 1  ∪{wt},<br>(21)<br>Bt = � Bt− 1 , ϕ ¯ ℓ,wt � ∈ R d×t .<br><!-- End of picture text -->

10 

Step 2: we refit the coefficients of all selected directions by non-negative least squares (NNLS) (Lawson and Hanson, 1995), which keeps them non-negative as the J-space requires: 



<!-- Start of picture text -->
βt = arg min ∥ ∆ zℓ,c − Btβ∥ 2 2 . (22)<br>β∈ R t , β≥ 0<br><!-- End of picture text -->

Step 3: we subtract the fitted combination from ∆ _zℓ,c_ to obtain the new remaining difference: 



<!-- Start of picture text -->
et = ∆ zℓ,c − Btβt. (23)<br><!-- End of picture text -->

We repeat the iteration until _k_ tokens have been selected, or earlier if no remaining direction has a positive inner product with _et_ . We call the set of tokens selected with budget _k_ the greedy set _J_ @ _k_ . A larger budget collects more tokens, so the greedy set can reach related concepts beyond the word forms. 

In the bicycle VQA example illustrated in Figure 4 (B), _J_ @15 contains `␣bicycle` , `␣Bik` , `␣bike` and `␣road` , _J_ @25 adds `␣riders` and `␣handle` , and _J_ @35 adds `␣gravel` and `␣fork` , among other tokens. The tokens `␣bicycle` and `␣bike` are also in the word-form sets, and the other tokens lie outside them. Most of these name related concepts, such as `␣road` and `␣riders` , which the word forms do not cover. 

### **2.4 Counterfactual Interventions on Concept Representations** 

Suppose that, in a VQA task, the input is an image of a Canadian flag and the question asks for the capital of the flag’s country. The model answers “Ottawa”. Section 2.2 tells us whether the concept _Canada_ is readable in an intermediate hidden state, and Section 2.3 gives the concept directions for _Canada_ . Here we want to find out whether the concept of _Canada_ we access in the intermediate state is used to “compute” the answer about its capital, or is merely shown on a “display board”. 

We define the counterfactual intervention here as setting the hidden states of the model at chosen layers to chosen values during the forward pass, and letting the later layers compute from the edited states (Meng et al., 2022; Geiger et al., 2024). We call the concept whose representation we want to change the **source** concept, and the concept we want to write into the state the **target** concept. In our example illustrated in Figure 6, the source and target concepts are _Canada_ and _Australia_ , respectively. 



<!-- Start of picture text -->
(A)  PairSwap (B)  SubRep<br>Canada Australia<br>␣ ␣<br>Source set Target set<br>␣ ␣<br>Before After Before After<br><!-- End of picture text -->

Figure 6: **Concept interventions. (A)** `PairSwap` swaps the source and target name-token coordinates within the source state. **(B)** `SubRep` replaces the source state’s projected component with that of the target state, while retaining the source state’s orthogonal component. Red arrows denote interventions. 

11 

We first run the model on the source input _x_<sup>_s_</sup> and the target input _x_<sup>_t_</sup> , each containing an image of its concept and the same question. This gives the hidden states _h_<sup>_s_</sup> _ℓ_<sup>=</sup><sup>_hℓ_(</sup><sup>_xs_)and</sup><sup>_ht_</sup> _ℓ_<sup>=</sup><sup>_hℓ_(</sup><sup>_xt_)</sup> at the same layer and position. We then intervene on the source forward pass at a set of layers _L_ , and do[ _·_ = _·_ ] denotes an intervention that sets the variable on the left to the value on the right (Pearl, 2009). The layers in _L_ are edited in order of depth, so the state at a deeper edited layer already reflects the edits at the shallower layers. 

By comparing the model’s answers before and after the intervention, we can investigate the role of the accessed concept in downstream reasoning. In our example, if the answer changes from “Ottawa” to “Canberra”, this shows that changing the country representation can influence the model’s computation of the capital answer. 

For specific intervention methods, Gurnee et al. (2026) intervene on a single-token concept with pairwise lens-coordinate swapping ( `PairSwap` ). Specifically, let _as_ and _at_ be the coordinates of _h_<sup>_s_</sup> _ℓ_<sup>along the raw vectors</sup><sup>_ϕℓ,s_and</sup><sup>_ϕℓ,t_for the source and target name tokens.</sup><sup>`PairSwap`exchanges</sup> the two coordinates and keeps the rest of the state unchanged (Figure 6 (A)): 



<!-- Start of picture text -->
do�( as, at ) = ( at, as ) , ℓ ∈L � . (24)<br><!-- End of picture text -->

However, the `PairSwap` operator relies on pairing one token with another, so it does not directly apply to a whole concept direction set such as _F≤j_ or _J_ @ _k_ . 

Therefore, we introduce subspace replacement ( `SubRep` ), a counterfactual intervention operator that writes the target component into the source state along a whole set of concept directions. At layer _ℓ_ , we take the concept directions of the source and target concepts from the word-form sets _F≤j_ or the greedy sets _J_ @ _k_ .<sup>6</sup> We combine the directions of the two concepts, and the resulting _n_ unit directions lie in R<sup>_dD_</sup> and form the columns of a direction matrix: 



<!-- Start of picture text -->
Bℓ = � ϕ ¯ ℓ,w 1 · · · ϕ ¯ ℓ,wn � ∈ R dD×n . (25)<br><!-- End of picture text -->

The orthogonal projector onto the span of these directions is _Pℓ_ = _BℓBℓ_<sup>+,where</sup><sup>_B_</sup> _ℓ_<sup>+</sup> is the Moore-Penrose pseudoinverse.<sup>7</sup> For a hidden state _h_ , _Pℓh_ is its component in the subspace, and ( _I − Pℓ_ ) _h_ is the component orthogonal to the subspace, where _I_ is the identity matrix. Specifically, `SubRep` replaces _Pℓh_<sup>_s_</sup> _ℓ_<sup>with</sup><sup>_Pℓh_</sup> _ℓ_<sup>_t_,andkeeps(</sup><sup>_I −Pℓ_)</sup><sup>_h_</sup> _ℓ_<sup>_s_unchanged,asindistributed</sup> interchange interventions (Geiger et al., 2024) (Figure 6 (B)): 



<!-- Start of picture text -->
do� Pℓh s ℓ =  Pℓht ℓ , ℓ ∈L � . (26)<br><!-- End of picture text -->

The edited state is therefore 



<!-- Start of picture text -->
h ′ ℓ = ( I − Pℓ ) h s ℓ + Pℓh t ℓ . (27)<br>� �� � ����<br>retained source contribution added target contribution<br><!-- End of picture text -->

Besides `SubRep` and `PairSwap` , we compare ablation and injection ( `AbIn` ) and full-state replacement ( `FullRep` ), illustrated in Figure 11 (B): 



<!-- Start of picture text -->
AbIn  : do� h s ℓ = ( I − P ℓ  s ) hs ℓ +  αrℓv ℓ t, ℓ ∈L � ,<br>(28)<br>FullRep  : do� h s ℓ =  ht ℓ , ℓ ∈L � .<br><!-- End of picture text -->

`AbIn` removes the source component with the projector _Pℓ_<sup>_s_ontothesourceconceptdirections</sup> and adds the mean target direction _vℓ_<sup>_t_atachosenscale</sup><sup>_αrℓ_,asindirectionalablation(Arditi</sup> et al., 2024) and activation addition (Turner et al., 2023), respectively. `FullRep` sets the whole state to the target state, and we use it as a reference in Section 5.3. Appendix A.3 gives the complete definitions of all four intervention operators. 

> 6For computational efficiency, greedy selection for intervention uses a different coefficient update from the NNLS fit used for reconstruction. See Appendix A.2 for details. 

> 7We use the pseudoinverse because the concept directions need not be orthogonal or linearly independent. 

12 

## **3 Multimodal Concept Accessibility** 

In brain science, GWT proposes that conscious access involves making information available to multiple specialised processes through a shared workspace (Baars, 2005). 

To investigate the potential relationship between GWT and multimodal information integration and processing in VLMs, we use our proposed MC-Lens to examine concept accessibility in intermediate states. We first examine concept readability in intermediate states under different combinations of multimodal inputs. We then extend the analysis to different “readout carriers”, from a single name token to sets of tokens, comparing their ability to express the target concept and reconstruct the intermediate state. We finally examine spatial-level concept accessibility in visual states across network layers and image locations. Together, these experiments provide a preliminary evaluation of MC-Lens and these “readout carriers” for studying multimodal information in intermediate states. 

### **3.1 Concept Accessibility across Evidence Conditions** 

In this part, we investigate concept accessibility in intermediate states with MC-Lens, under different conditions of model input. Specifically, we use VQA as a task setting to compare concept accessibility when relevant task evidence is provided by an image or by text. As illustrated in Example 1, we construct four evidence conditions for each question: 1) an image containing evidence for the target concept, with no extra text evidence, 2) a sentence explicitly naming the target concept, with a blank image, 3) both, or 4) neither. We collect 100 VQA cases from A-OKVQA (Schwenk et al., 2022), each with a single-word answer, such as the name of an object or a colour. For each case, we use the ground-truth answer as the target concept for our experiment, and the target concept is fixed across the four evidence conditions. 

We apply the proposed L-Lens to the pre-answer position in decoder layer D32 of Qwen3-VL-8B in this experiment, and then analyse the rank of the target concept token among all vocabulary tokens based on the readout scores. We measure Pass @ _K_ (where _K_ is a rank threshold), the fraction of cases where the target token appears in the top- _K_ ranking, and higher values indicate better concept accessibility. 

As illustrated in Figure 7, both image and text evidence conditions are able to raise the readability of the target concept under the three Pass @ _K_ thresholds ( _K_ = 1 _,_ 5 _,_ 10). Text explicitly naming the target concept tends to give higher readout rates than image evidence only, while providing both sources gives similar rates to text alone. Example 1 illustrates this comparison with a VQA task about a skateboard move. Without either form of evidence, the target concept token `␣grind` ranks 9<sup>th</sup> . Providing the skateboard image, the sentence naming _grind_ , or both raises the target concept token’s readout rank to 1<sup>st</sup> place. 

This experiment shows that both image and text evidence promote concept readability in intermediate states. 



<!-- Start of picture text -->
100<br>75<br>50<br>25<br>0<br>Neither Image only Text only Image + text<br>Evidence condition<br>Pass@1 Pass@5 Pass@10<br>Pass@K (%)<br><!-- End of picture text -->

Figure 7: **Concept accessibility across evidence conditions.** Bars show the percentage of cases in which the target token appears among the top 1, 5 or 10 readout tokens. The question and target concept remain fixed across the four evidence conditions. 

13 

#### **Example 1 Image and Text Evidence Promote Concept Readability** 

**Question:** “What type of skateboard move is the man doing?” 



<!-- Start of picture text -->
4 input<br>Image ± combinations VLM L-Lens Readout rank<br>intermediate state ␣grind<br>Text ±<br>Evidence Input: Readout Ranking:<br>Image − Image+<br>Text − Text+<br>Neither source Text only<br>Image −<br>Blank image 9 1<br>Image only Both sources<br>Image+<br>1 1<br>Text − Text+<br>“The written evidence “The written evidence<br>does not identify identifies the answer<br>the answer.” as grind .” rank ≤ 5 rank >  5<br><!-- End of picture text -->

**Finding:** Image and text evidence play equivalent roles in promoting the readability of the target concept. 

### **3.2 Extending Concept Readout Carriers** 

In Section 3.1, we used a single name token as the “readout carrier” for a concept, following J-Lens (Gurnee et al., 2026). This token gives one way to name the concept (e.g., `␣bicycle` _→_ the concept of a _bicycle_ ), but the same concept can be expressed through different tokens (e.g., the concept of a _bicycle →_ `␣bicycle` , `␣bike` , `␣Bicycle` , etc.). 

Here, we extend the analysis to sets of tokens as “readout carriers”. Specifically, we compare two types of concept direction sets: the word-form sets _F≤j_ and the greedy sets _J_ @ _k_ , as illustrated in Figure 4. We want to examine the readability of these sets and their ability to reconstruct the state. 

We collect 100 VQA cases from A-OKVQA (Schwenk et al., 2022) and build 50 VQA cases for country name identification using national-flag images from Noto Color Emoji.<sup>8</sup> For each case, we use the ground-truth answer as the target concept and compare the sets on the same intermediate state. We include the name-token set _F_ 0, the cumulative word-form sets _F≤_ 1, _F≤_ 2 and _F≤_ 3, and the greedy sets _J_ @15, _J_ @25 and _J_ @35 for comparison. For readout, we apply L-Lens at decoder layer D32 of Qwen3-VL-8B to the pre-answer state. 

To measure the overall readability of a set, we use Coverage @10, the proportion of tokens in the top-ten readout that belong to the set. Higher values mean that the target concept is readable through more tokens in the set. We use the reconstruction score (Recon. Score) to measure a set’s ability to reconstruct the centred intermediate state, and higher values indicate that the selected concept directions better capture the information in the state. 

As shown by the blue bars in Figure 8 (A,B), both the expanded word-form sets _F≤j_ and the greedy sets _J_ @ _k_ have higher Coverage @10 than the name-token set _F_ 0. For _F≤j_ , Coverage @10 increases substantially as _j_ increases. The expanded sets cover more readable word forms of 

> 8Noto Color Emoji: `https://github.com/googlefonts/noto-emoji` . The actual number of flag images included in the quantitative analysis is 46, since four countries lack a complete single-token name for _F_ 0. 

14 



<!-- Start of picture text -->
(A) Flag icon dataset (B) A-OKVQA dataset<br>Word-form  F ∙ j Greedy  J@k Word-form  F ∙ j Greedy  J@k<br>60 20 60 20<br>15 15<br>40 40<br>10 10<br>20 20<br>5 5<br>0 0 0 0<br>F0 F ∙ 1 F ∙ 2 F ∙ 3 J@15 J@25 J@35 F0 F ∙ 1 F ∙ 2 F ∙ 3 J@15 J@25 J@35<br>Direction set Direction set<br>Coverage@10 (%) Recon. Score (%) Coverage@10 (%) Recon. Score (%)<br><!-- End of picture text -->

Figure 8: **Concept readout and state reconstruction.** Bars compare word-form sets _F≤j_ and greedy sets _J_ @ _k_ for **(A)** flag icons and **(B)** natural images from A-OKVQA. Blue bars show Coverage @10 (left axis), and orange bars show Recon. Score (right axis), both as percentages. 



<!-- Start of picture text -->
Example 2 One Concept Is Readable through Several Word Forms<br>Input: Readout Ranking:<br>Word form Token Rank<br>F 0 Name token ␣Canada 1<br>␣canada 4<br>F 1 Case / spacing<br>Canada National Flag Canada 2<br>␣Canadian 7<br>Question: Canadian 8<br>F 2 Other word forms<br>“Which country does ␣canadian 37<br>this flag represent?” 加拿大 3<br>can 578<br>F 3 Initial pieces ␣CAN 70<br>CAN 42<br>␣ marks a leading space. rank ≤ 10 rank >  10<br><!-- End of picture text -->

**Finding:** The same concept can be accessed via multiple word forms, with different levels of readability. 

the same concept. For _J_ @ _k_ , Coverage @10 increases only slightly as _k_ increases from 15 to 35, showing that few of the additional tokens are in the top ten. 

For the reconstruction score, both the expanded word-form sets _F≤j_ and the greedy sets _J_ @ _k_ outperform _F_ 0, as shown by the orange bars in Figure 8 (A,B). The greedy sets _J_ @ _k_ give substantially higher reconstruction scores than the word-form sets _F≤j_ , consistent with their selection based on reconstruction quality. However, their Coverage @10 is lower than that of _F≤_ 3, showing that higher top-ten coverage does not necessarily give better state reconstruction. Example 2 shows that the concept of _Canada_ can be accessed through multiple word forms, such as “Canada”, “Canadian” and “ `加拿大` ”, with different levels of readability. Example 3 shows that the greedy set _J_ @25 for _Canada_ includes tokens outside _F≤_ 2 with relatively large reconstruction weights, despite their lower readout ranks. For example, `␣maple` ranks 116<sup>th</sup> in the readout but is among the five tokens with the largest reconstruction weights. 

Overall, expanding _F≤j_ mainly increases coverage of the top-ten readout, whereas the greedy sets _J_ @ _k_ reach beyond those highly readable words and give better state reconstruction than the word-form sets. 

15 

**Example 3 Greedy Selection Finds Concept Directions beyond Word Forms** 



<!-- Start of picture text -->
Input: The Greedy Set J @25:<br>Five tokens with the largest reconstruction weights.<br>Token In F≤ 2? Readout rank Reconstruction weight<br>␣Canada ✓ 1 42.1<br>Canada National Flag ␣Canadian ✓ 7 40.7<br>␣maple ✗ 116 22.6<br>Question:<br>.C ✗ 865 13.4<br>“Which country does<br>this flag represent?” ␣bc ✗ 7,376 10.1<br>␣ marks a leading space. rank ≤ 10 rank >  10<br><!-- End of picture text -->

**Finding:** The greedy set _J_ @25 includes additional tokens outside _F≤_ 2 that rank lower in the readout. However, their vocabulary directions still have relatively large reconstruction weights. 

### **3.3 Concept Accessibility in Visual States** 

In Sections 3.1 and 3.2, we examined concept accessibility in the pre-answer state in the language decoder using L-Lens, and here we extend our analysis to intermediate states at visual token positions. We first examine concept accessibility across network sub-modules and depths, and then examine the correspondence between patch-level concept readouts and the locations of objects and attributes in the image. 

**Visual concept readout across network depth.** In this experiment, we examine visual concept accessibility across network sub-modules and depths. 

We select 32 object concepts, with four images for each concept (128 images in total) from THINGS (Hebart et al., 2019). For each image, we use the main object shown as the target concept. Since we want to evaluate concept accessibility in visual states without the influence of a text question, we use only the image as the user input in this experiment. This experiment is conducted on Qwen3-VL-8B, using both V-Lens and L-Lens. For the visual encoder, we use V-Lens to read the mean encoder patch state, and for the language decoder, we use L-Lens to read the mean decoder image-token state. For the connector, we read the mean visual state using the lenses fitted to its intermediate states (Appendix A.1). As described in Section 2.2, we apply the centring strategy here to make the concept more readable (Appendix B.2). 

For each image, we rank vocabulary tokens by their readout scores, and record the best rank among the complete single-token word forms of the target object’s name. For example, if `␣Bicycle` ranks 3<sup>rd</sup> and `␣Bike` ranks 7<sup>th</sup> , we record rank 3. We report the median of these ranks across images as the median target rank. We also measure Pass @10, the percentage of images for which at least one of these tokens appears in the top-ten readout. A lower median target rank and a higher Pass @10 both indicate greater object-name readability. 

As shown in Figure 9 (A,B), object-name readability improves towards the end of the encoder and remains at a similar level through the connector. It drops at the start of the decoder and then improves again in later decoder layers. The shaded region marks the estimated workspace, whose boundaries and interpretation are discussed in Section 6. In the later layers of the estimated workspace, the median target rank is better and Pass @10 is higher than in the later encoder layers. In the encoder, concepts in intermediate states are accessible using V-Lens and become more accessible with increasing depth. In the decoder, even without a text question, we can still 

16 



<!-- Start of picture text -->
(A) Median target rank (B) Pass@10<br>1 100%<br>10<br>75%<br>100<br>50%<br>1k<br>25%<br>10k<br>100k 0%<br>E0 C1 D21 D34 E0 C1 D21 D34<br>Encoder Connector Decoder Estimated WS Module boundary Workspace entry Motor boundary<br>Median target rank<br>Target readout Pass@10<br><!-- End of picture text -->

Figure 9: **Visual concept readout across network depth.** Object-name readability in the centred mean visual state at each layer, without a text question, measured by **(A)** median target rank and **(B)** Pass @10. Grey bands show 95% confidence intervals. The darker blue region marks the estimated workspace (WS). 

#### **Example 4 Spatial Concept Readout with V-Lens** 

**Input:** The kitchen and desk images are supplied without a question. **Readout:** Each patch is coloured by the highest-scoring word within the object or attribute set. White means no candidate ranks in the top 10,000. 



<!-- Start of picture text -->
Input Image Objects L18 Objects L25 Colour L18 Colour L25<br>banana apple bowl bottle yellow red brown white (visualised as gray)<br>cup spoon below cutoff transparent blue green below cutoff<br>Input Image Objects L18 Objects L25 Materials L18 Materials L25<br>cup book apple bottle glass leaf wood ceramic metal<br>clock plant below cutoff plastic paper stone below cutoff<br><!-- End of picture text -->

**Finding:** From L18 to L25, object names are readable at more patches, and the maps more clearly show the arrangement of objects in both scenes. These spatial readouts extend beyond object names to colours and materials, although material readouts remain more scattered. 

use L-Lens to access concepts from intermediate states at visual token positions, and accessibility increases substantially within the estimated workspace. 

**Spatial concept readout.** V-Lens can provide a spatial-level concept map. Specifically, we apply V-Lens to individual image patches at encoder L18 and L25, using only the image as the user input in this experiment. 

Example 4 illustrates two scenes. For each scene, we choose a set of object names and a separate set of attribute words: colours for the kitchen scene and material-related words for the desk scene. We compare readout scores within each set and colour each patch by its highest-scoring 

17 

word, producing separate object and attribute maps. Patches remain white if the winning word falls outside the top 10,000 tokens (cutoff). 

At L18, several objects are already distinguishable, but many patches remain white. At L25, more patches have readable object names, and the arrangement of objects is clearer, especially in the desk scene. In the kitchen scene, _banana_ and _apple_ mark the fruit on the left, and _cup_ marks the mug on the right. In the desk scene, _book_ highlights the open pages, and interestingly, the pot region is labelled as _cup_ at L18 but as _plant_ at L25. This change suggests that the concept readout can better match the object in the image at a deeper layer. 

The attribute maps show that these spatial readouts extend beyond object names. In the kitchen scene, _yellow_ and _red_ coincide with the banana and apple, while _blue_ identifies the bowl. In the desk scene, _glass_ highlights the bottle, and _ceramic_ marks the cup. Material readouts remain more scattered than the object and colour maps, and some labels extend beyond the corresponding objects. 

In this experiment, the concept maps generated by V-Lens allow us to examine the model’s understanding of multimodal information in intermediate states at a fine spatial scale, and to analyse it from different concept dimensions. 

## **4 Selective Access to Multimodal Concepts** 

An important feature described by GWT is that information generated simultaneously by different specialised processes competes for access to a shared workspace. The selected information then becomes consciously accessible (Baars and Franklin, 2007). In this section, we try to identify a similar selective access mechanism for multimodal concepts in the intermediate states of VLMs, supported by our proposed MC-Lens. 

Specifically, we first examine how the text query affects concept accessibility in intermediate states, by changing the text query for a fixed image. We then further track changes in concept accessibility during autoregressive generation. Together, these experiments provide evidence for selective access to multimodal concepts in the intermediate states of VLMs. 

### **4.1 Query-Dependent Selective Access to Visual Concepts** 

In this experiment, we investigate selective access to visual concepts through MC-Lens readouts and measure the relative accessibility of concepts in the same scene. 

We collect 100 scene images from COCO (Lin et al., 2014). For each image, we select three visible objects as the target concepts for our experiment and prepare one question for each object. Each question identifies its target through colour, position, or a relation to other scene content, without naming it. The VLM receives the same image and one question at a time, and we query each image three times using three different questions. We apply L-Lens to the pre-answer position at each decoder layer of Qwen3-VL-8B, and record the ranks of all three target object-name tokens for comparison. 

To measure “selectivity”, we define successful selection for a question as the requested object’s name token ranking above the name tokens of the other two objects. Therefore, selective sensitivity can be defined as the percentage of images with successful selection under all three questions at the same decoder layer. Higher values indicate more consistent query-dependent selection. 

To account for potential concept information introduced by the text question itself, we repeat the same questions with a uniform grey image (blank) to measure the contribution of visual evidence to selection. 

18 

#### **Example 5 Concept Readability Changes with the Query** 



<!-- Start of picture text -->
Input<br>Query on Left Object Query on Right Object<br>“What object is on the left ? “What object is on the right ?<br>Answer with one word.” Answer with one word.”<br>Input Image<br>L-Lens readout<br>Query on Left Object Query on Right Object<br>1 1<br>cup book<br>10 10<br>100 100 cup<br>book<br>1k 1k<br>10k 10k<br>100k 100k<br>D0 D10 D20 D30 D34 D0 D10 D20 D30 D34<br>Decoder layer Decoder layer<br>cup book blue yellow Estimated workspace Workspace entry Motor boundary<br>Rank Rank<br><!-- End of picture text -->

**Finding:** Within the estimated workspace, the query changes concept readability for both objects and their associated attributes. 

As shown in the upper panel of Figure 10, selective sensitivity remains close to zero in earlier decoder layers and rises sharply within the estimated workspace when the original image is provided. With a grey image baseline, the increase is much smaller. The lower panel shows the difference in selective sensitivity between Image and Blank, and this difference still becomes larger within the estimated workspace. We find that the text query can substantially increase the relative accessibility of the corresponding concepts among the compared concepts in the same scene. These results demonstrate that the text query can drive selective access. 

We also provide three examples to examine selective access to objects, their associated attributes and other scene content. In Example 5, we examine query-dependent selection of objects and their associated colours. We use an image containing a blue cup on the left and a yellow book on the right, and alternate between questions about the left and right objects. We com- 



<!-- Start of picture text -->
100 Estimated workspace<br>Image<br>Blank<br>75<br>50<br>25<br>0<br>70<br>Image − Blank<br>35<br>0<br>D0 D4 D7 D11 D14 D18 D21 D25 D28 D31 D34<br>Decoder layer<br>Selective sensitivity (%)<br>Difference (pp)<br><!-- End of picture text -->

Figure 10: **Query-dependent selection of visual concepts.** Top: selective sensitivity for original images (Image) and uniform grey images (Blank). Bands show 95% confidence intervals. Bottom: Image minus Blank, in percentage points (pp). 

19 

pare the readability of _cup_ , _book_ , _blue_ and _yellow_ under the left-object query and the right-object query. 

We can find that before the estimated workspace, concept accessibility under the two different queries is similar, with little separation between the queries. In contrast, within the estimated workspace, the left-object question makes _cup_ more readable than _book_ , while the right-object question reverses this order. Across much of the estimated workspace, the colour concept _blue_ is also more readable under the left-object question and _yellow_ under the right-object question. Since neither question requests a colour, this change suggests that the selective access mechanism can extend beyond the answer name to an associated attribute, and this selective pattern becomes pronounced within the estimated workspace. 



<!-- Start of picture text -->
Example 6 Concept Readability Changes with the Spatial Query<br>Input<br>Neutral Query “What do you see?”<br>Foreground Query “What do you see in the foreground ?”<br>Distance Query “What do you see in the distance ?”<br>Input Image<br>L-Lens readout<br>Neutral Query Foreground Query Distance Query<br>Model answer: “dog” Model answer: “dog” Model answer: “cat”<br>1<br>dog dog cat<br>10 tree<br>100 cat dog<br>cat<br>1k<br>tree tree<br>10k<br>100k<br>D0 D10 D20 D34 D0 D10 D20 D34 D0 D10 D20 D34<br>Decoder layer Decoder layer Decoder layer<br>dog cat tree grass road Estimated workspace Workspace entry Motor boundary<br>Rank<br><!-- End of picture text -->

**Finding:** Under the distance query, _tree_ reaches high ranks at shallower decoder layers than _cat_ . The query makes concepts from the requested region more readable, including concepts not named in the model’s answer. 

In Example 6, we analyse the relationship between this selectivity and spatial relations. Specifically, the example image contains a foreground dog and a distant cat beside a tree, and we keep the image fixed and use a neutral query, a foreground query and a distance query. 

Within the estimated workspace, neutral and foreground questions make _dog_ more readable than _cat_ and _tree_ , and the model answers “dog”. The distance question instead makes both _cat_ and _tree_ more readable within the estimated workspace. _Tree_ becomes highly readable at earlier decoder layers than _cat_ , even though the model ultimately answers “cat”. Under a neutral query, the visually prominent _dog_ is more accessible. When the text query specifies the distant region, it directs access towards _cat_ and _tree_ , even though the dog remains visually prominent in the image. Similar to the previous example, this selective pattern becomes clearer within the estimated workspace. 

20 

**Example 7 Concept Readability Varies without Changing the Answer** 



<!-- Start of picture text -->
Input<br>Direct Query Ignore Query<br>“What object is on the left ? “ Ignore the book .<br>Answer with one word.” Name the other object.<br>Answer with one word.”<br>Input Image<br>L-Lens readout Model answer: “cup” under both queries<br>1 cup<br>10 cup<br>100<br>book<br>1k<br>10k book<br>100k<br>D0 D10 D20 D30 D34<br>Decoder layer<br>cup book Direct query Ignore query Estimated workspace Workspace entry Motor boundary<br>Rank<br><!-- End of picture text -->

**Finding:** The ignore instruction makes _book_ less readable in the later layers, while _cup_ remains highly ranked. The query can change concept readability without changing the model’s answer. 

Example 7 provides another example of selective access, where we use a specific instruction to reduce access to a concept. Specifically, we use the same cup/book image as Example 5 and compare a direct query with an instruction to ignore the book and name the other object. The model answers “cup” under both queries. 

Within the estimated workspace, _book_ has substantially lower readability under the ignore query, even though it is not included in either answer. This shows that selective access can also affect concepts in intermediate states, even though they are not selected for output. 

### **4.2 Selective Access during Autoregressive Generation** 

We have examined selective access to visual concepts at the pre-answer position in the previous section. Here, we extend the analysis to concept accessibility during autoregressive generation. Specifically, we build two case studies of autoregressive rollout: identifying objects in spatial order and naming objects with or without skipping specified items. 

We first examine concept readability before and after an object’s name is generated during autoregressive generation. In Example 8, the image contains a kite, a cat and a suitcase, and we instruct the model to describe these objects from top to bottom in a single sentence. 

After the model generates its answer, we feed back successively longer prefixes of that answer, and use L-Lens to read the updated last token state at each decoder layer. At each prefix, we read the same three target object-name tokens, i.e., `␣kite` , `␣cat` and `␣suitcase` . Each heatmap presents the accessibility of one object-name token, where columns show the state after each prefix-ending token, rows show decoder layers, and colour indicates vocabulary rank. 

We can find that the three observed target concepts show similar selective access patterns. Before each object-name token is generated, it is usually more readable in the estimated workspace 

21 



<!-- Start of picture text -->
Example 8 Concept Readability Changes during Answer Generation<br>Query: “Describe exactly the three main objects in this image, from<br>top to bottom , using one complete sentence. Name each object once. Do<br>not use a list, numbering, or bullet points.”<br>Reading the heatmaps: The “vintage” column shows the readout just before<br>Input Image the model generates ␣suitcase .<br>L-Lens readout Object enters prefix Workspace entry (D21) Motor boundary (D34)<br>(A)   kite  · object 1 of 3<br>D34 Motor<br>D30 100k<br>D20<br>D10<br>10k<br>D0<br>(B)   cat  · object 2 of 3<br>D34<br>D30<br>1k<br>D20<br>D10<br>100<br>D0<br>(C)   suitcase  · object 3 of 3<br>D34<br>D30<br>10<br>D20<br>D10<br>1<br>D0<br>Prefix-ending token<br><pre-answer>  colorfulA  diamond-shaped kite with  a long , multicolored tail  soars  in the blue sky above  a black-and-white cat perched  on  a wooden fence , with  a green vintage suitcase resting  on the grass below .<br>Workspace<br>Decoder layer<br>Sensory<br>Token rank<br>Decoder layer<br>Decoder layer<br><!-- End of picture text -->

**Finding:** Before an object’s name is generated, its concept is usually more readable in the estimated workspace than in earlier decoder layers. Immediately before generation, the name token reaches rank 1 in the motor layers. Once the name enters the text prefix, the concept also becomes more readable in earlier layers. 

than in earlier decoder layers, and immediately before generation it reaches rank 1 in the outputpreparation (motor) layers. However, once a name enters the text prefix, it is also more readable in earlier decoder layers. For example, _suitcase_ is already highly readable in the estimated workspace when the prefix ends in “green” and then “vintage”, before the model names the object. In contrast, after “suitcase” enters the text prefix, it becomes more readable in the pre-workspace layers. 

This example is also consistent with the sensory, workspace and motor organisation discussed in the J-Lens study (Gurnee et al., 2026). In our example, a concept becomes more readable in 

22 



<!-- Start of picture text -->
Example 9 Concept Readability Changes with Output Instructions<br>Task: Name the objects in numerical order as a comma-separated list.<br>Shared generated prefix:<br>list: dog, apple, book, chair, car, candle, magnet<br>Model continuation:<br>Ascending order Skip 8 and 9<br>hammer, crown, camera . . . hammer , crown, camera . . .<br>Input Image<br>State predicting object Object enters prefix Shared-prefix boundary<br>L-Lens readout<br>Workspace entry (D21) Motor boundary (D34)<br>Ascending Skip 8 and 9<br>(A)   magnet  (7) (B)   magnet  (7)<br>D34 Motor<br>D30 100k<br>D20<br>D10<br>D0<br>10k<br>(C)   hammer  (8) (D)   hammer  (8)<br>D34<br>D30 not requested<br>D20<br>D10 1k<br>D0<br>(E)   crown  (9) (F)   crown  (9)<br>D34<br>D30 not requested<br>100<br>D20<br>D10<br>D0<br>(G)   camera  (10) (H)   camera  (10) 10<br>D34<br>D30<br>D20<br>D10<br>1<br>D0<br>Prefix-ending token<br><pre> list: dog, apple, book, chair, car, candle, magnet, hammer, crown, camera, phone, house, guitar, key, bell, laptop <pre> list: dog, apple, book, chair, car, candle, magnet, camera, phone, house, guitar, key, bell, laptop<br>WS<br>Decoder layer Sensory<br>Decoder layer<br>Token rank<br>Decoder layer<br>Decoder layer<br><!-- End of picture text -->

**Finding:** Changing the output instructions changes concept accessibility within the estimated workspace, even when the image and the generated prefix are the same. 

earlier layers once its name enters the input, and in motor layers just before its name is generated. We interpret its earlier accessibility within the workspace as consistent with the concept being available for subsequent computation. 

We next examine the effect of the text instructions on concept accessibility during autoregressive generation. In Example 9, we use an image with 16 objects in a specific order, and the query is to report these items following this order. In a second condition, we ask the model to skip some of these objects, specifically “hammer” and “crown”. During autoregressive rollout, the generated prefixes are identical through the first seven object names, ending with “magnet”. And in the normal ascending run, the next required name is “hammer”, while in the skip run it is “camera”. 

23 

Similar to the previous example, concepts become more readable within the estimated workspace before their names are generated, and in earlier layers once their names enter the input. This experiment shows that changing the text instructions also leads to the change in concept accessibility within the estimated workspace, even when the image and the generated prefix are the same. 

## **5 Causal Effects of Multimodal Concepts on Downstream Reasoning** 

The previous sections showed that concepts can be selectively accessed in intermediate states, but these observations do not explain how the model uses the information. In GWT, the selected information in the shared workspace can be available to other specialised processes, which allows this information to influence more than one computation (Baars and Franklin, 2007). In this section, we use the counterfactual interventions defined in Section 2.4 to examine the effects of concept-related state components on the final outputs of the model, as illustrated in Figure 11. 

### **5.1 Counterfactual Concept Interventions Can Redirect Downstream Reasoning** 

In this experiment, we examine the effects of concept-related state components on model answers under the settings of direct and one-hop VQA tasks. In this setting, the concept _c_ 1 is identified from the image, and _c_ 2 is an associated concept, as illustrated in Figure 11 (A). We intervene on the state components associated with _c_ 1 and compare a question about _c_ 1 (direct intervention) with a question about _c_ 2 (one-hop intervention). 

We use the counterfactual interventions defined with do in Section 2.4. The name-token set _F_ 0, cumulative word-form sets _F≤j_ and greedy sets _J_ @ _k_ specify which concept directions are used for intervention. We combine these sets with `SubRep` or `AbIn` , and include _F_ 0 + `PairSwap` as a baseline (Gurnee et al., 2026). These operators specify how the state is changed, as illustrated in Figure 11 (B). 

In Example 10, _c_ 1 is the country represented by the national flag, and _c_ 2 is its capital. We keep the Canadian flag fixed and change the country-related components from _Canada_ to _Australia_ under the direct and one-hop questions. Both _F_ 0 + `PairSwap` and _J_ @25 + `SubRep` change the country answer to “Australia”. For the capital question, however, _F_ 0 + `PairSwap` leaves the answer at “Ottawa”, whereas _J_ @25 + `SubRep` changes it to “Canberra”. Both interventions can therefore influence the model’s answer in the direct task. In the one-hop task, the _J_ @25+ `SubRep` intervention also redirects the capital answer, showing that country-related information can influence downstream computation. 

For the quantitative analysis, we build source-to-target pairs using the 50 national-flag images from Noto Color Emoji and follow the same intervention procedure as in Example 10. We use the same country and capital question settings and intervene on country-related components in Qwen3-VL-8B, editing all decoder layers in order of depth (Appendix B.3 examines intervention depth and window width). We compare the name-token set _F_ 0 with broader word-form sets and greedy sets with different direction budgets. Each direction set is used with `SubRep` and `AbIn` , alongside the _F_ 0 + `PairSwap` baseline. For the one-hop task, capital-answer tokens are excluded during greedy selection. 

We measure target-answer rate, the fraction of eligible pairs producing a complete target answer, and higher values indicate more successful redirection. We also compare the median ranks of the target and source answer tokens before and after intervention, measured at the final layer before generation. 

24 



<!-- Start of picture text -->
(A) Concept intervention on the one-hop task chain<br>Image<br>Concept  Concept  Answer<br>Query<br>“Canberra” Target answer<br>Canada Australia Ottawa ?<br>What is<br>“Ottawa” Source answer<br>the capital? source → target unedited<br>(B) Intervention operators source state  paired target state  edited state<br>PairSwap SubRep AbIn FullRep<br>(C) Necessity and sufficiency tests of country-related components<br>Necessity country  capital  “not Ottawa” Not eligible Sufficiency country  capital  “Ottawa” Not eligible<br>Canada Ottawa “Ottawa” Unedited run — — “not Ottawa” Unedited run<br>capital? capital?<br>“Ottawa” Not necessary “Ottawa” Sufficiency<br>— ? Canada ?<br>“not Ottawa” Necessity “not Ottawa” Not sufficient<br><!-- End of picture text -->

Figure 11: **Counterfactual interventions on concept representations. (A)** Replacing country-related components can change the answer to a capital question. **(B)** Four intervention operators and their state updates. **(C)** Necessity and sufficiency tests replace and restore components using original and grey-image states. 

For both direct and one-hop tasks, different intervention operators and direction sets lead to diverse effects on model answers. As shown in Figure 12 (A), direct interventions with `SubRep` redirect nearly every answer across all tested direction sets. The name-token set _F_ 0 therefore already provides strong control in the direct task, and expanding this set brings only limited improvement. In contrast, the success of one-hop interventions varies much more with the direction set, as shown in Figure 12 (D). With `SubRep` fixed, broader word-form sets _F≤j_ improve one-hop intervention success, but the greedy sets _J_ @ _k_ are more effective. Even the smallest greedy set, _J_ @5, redirects nearly every one-hop answer, whereas the broadest word-form set, _F≤_ 3, redirects fewer than half. _J_ @5 gives stronger one-hop control with fewer directions per concept, using five compared with roughly eight for _F≤_ 3. 

We also find that answer control depends on the intervention operator. With the same nametoken set _F_ 0, `SubRep` and `AbIn` redirect more direct answers than `PairSwap` , as shown in Figure 12 (A). `SubRep` maintains high success across the greedy budgets in both direct and one-hop tasks, while `AbIn` ’s success falls as the set expands (Figure 12 (A,D)). The vocabulary ranks help explain these different answer outcomes. For one-hop interventions, target answers remain near the top of the vocabulary with `SubRep` , but become less readable as the greedy budget increases with `AbIn` , as shown in Figure 12 (E). At the same time, `AbIn` suppresses source answers more strongly in Figure 12 (F). Suppressing the source is therefore insufficient for reliable redirection when the target also loses accessibility. 

25 

**Example 10 Concept Interventions Redirect Direct and One-Hop Answers** 



<!-- Start of picture text -->
Input Direct<br>Country c 1 Country answer<br>Canada Australia Capital c 2<br>One-hop<br>Question source → target Ottawa ? Capital answer<br>unedited<br>Direct “Which country does this flag represent?”<br>One-hop “What is the capital city of the country whose flag is shown?”<br><!-- End of picture text -->

|**Task**|**Intervention**|**Answer-t**<br>Source|**oken rank**<br>Target|**Model answer**|
|---|---|---|---|---|
|||`␣Canada`|`␣Australia`||
|**Dit**|_F_0 + `PairSwap`|2_→_**4**|248_→_**3**|`Australia`|
|**rec**|_J_@25 + `SubRep`|2_→_**177**|248_→_**2**|`Australia`|
|||`␣Ottawa`|`␣Canberra`||
|**One-ho**|_F_0 + `PairSwap`|2_→_**2**|1732_→_**15**|`Ottawa`|
|**p**|_J_@25 + `SubRep`|2_→_**688**|1732_→_**3**|`Canberra`|
|Rank: before|_→_after; 1 is highest.||Target answer|Source answer retained|



**Finding:** _F_ 0 + `PairSwap` leaves the capital answer unchanged despite improving its target rank. _J_ @25 + `SubRep` redirects both the country and capital answers. 

These results show that concept information can influence downstream computation. 

Generally speaking, these experiments show that concept information identified through MCLens can contribute to downstream computation in both direct and one-hop tasks. The effects depend on both the selected concept directions and the intervention operator. 

### **5.2 Necessity and Sufficiency Analysis of Concept Representations in Reasoning** 

Previous counterfactual experiments show that concepts read from intermediate states can influence downstream computation and model answers. We extend the analysis to the necessity and sufficiency of these selected intermediate concept components for downstream tasks (Pearl, 2009). 

As illustrated in Figure 11 (C), necessity tests whether replacing the selected components disrupts the original answer, inspired by the counterfactual tests of Yu et al. (2025). Here, we select a VQA example that the model answers correctly with the original image, and construct a control run with a uniform grey image under the same question. We retain examples with an incorrect grey-image answer. Let _hℓ_ and _h_<sup>¯</sup> _ℓ_ denote the states of the unedited original-image and grey-image runs, respectively. Here, _Pℓ,chℓ_ is the component along the selected directions for concept _c_ . We replace the selected components of _hℓ_ in the original-image run using the `SubRep` intervention do[ _Pℓ,chℓ_ = _Pℓ,ch_<sup>¯</sup> _ℓ, ℓ ∈L_ ]. If the resulting answer becomes incorrect, this indicates that the selected components were necessary for the original answer. 

Sufficiency tests whether restoring the selected components recovers a correct answer, similar to the restoration step of causal tracing (Meng et al., 2022; Palit et al., 2023). For this test, we use the same original-image and grey-image runs. We replace the selected components of _h_<sup>¯</sup> _ℓ_ in 

26 



<!-- Start of picture text -->
(A) Direct: target-answer rate (B) Direct: target-answer rank (C) Direct: source-answer rank<br>100 1 1<br>10<br>75 F0 F ∙ 2 10<br>100<br>F ∙ 1 F ∙ 3<br>50<br>J@5 J@15 J@35 100 F 0 F ∙ 2 1k F0 F ∙ 2<br>25 J@10 J@25 F ∙ 1 F ∙ 3 10k F ∙ 1 F ∙ 3<br>1k<br>J@5 J@15 J@35<br>0 100k J@5 J@15 J@35<br>J@10 J@25<br>10k J@10 J@25<br>1 2 5 10 15 25 35 1 2 5 10 15 25 35 1 2 5 10 15 25 35<br>(D) One-hop: target-answer rate (E) One-hop: target-answer rank (F) One-hop: source-answer rank<br>100 1 1<br>10<br>75 J@5 10<br>J@10 100<br>50 J@15<br>100 1k<br>F0 F ∙ 2<br>25 J@25 10k F0 F ∙ 2<br>F ∙ 2 F ∙ 3 1k F ∙ 1 F ∙ 3 F ∙ 1 F ∙ 3<br>0 F ∙ 1 J@35 J@5 J@15 J@35 100k J@5 J@15 J@35<br>F0 10k J@10 J@25 J@10 J@25<br>1 2 5 10 15 25 35 1 2 5 10 15 25 35 1 2 5 10 15 25 35<br>Mean directions per concept (sqrt scale)<br>J@k F ∙ j AbIn SubRep PairSwap ( F0 ) Unedited (rank)<br>Median rank (log) Median rank (log)<br>Target-answer rate (%)<br>Median rank (log) Median rank (log)<br>Target-answer rate (%)<br><!-- End of picture text -->

Figure 12: **Concept interventions change answers and vocabulary readouts.** Rows show direct (country) and one-hop (capital) questions. Columns show target-answer rate and the median ranks of the target and source answer tokens. 

the grey-image run with those of _hℓ_ from the original-image run using the `SubRep` intervention do[ _Pℓ,ch_<sup>¯</sup> _ℓ_ = _Pℓ,chℓ, ℓ ∈L_ ]. If the answer becomes correct, the selected components are sufficient to recover the answer in the grey-image run. 

For a VQA example, let _I_ and _I_<sup>¯</sup> denote the original-image and grey-image inputs under the same question. We use Y( _X_ ) _∈{_ 0 _,_ 1 _}_ to indicate whether the unedited model answers correctly under input _X_ , with 1 for a correct answer and 0 otherwise. We write Y( _X_ ; do[ _·_ ]) for the correctness of the answer after the specified intervention. For eligible examples, Y( _I_ ) = 1 and Y( _I_<sup>¯</sup> ) = 0. 

The per-example necessity and sufficiency outcomes are 



<!-- Start of picture text -->
N = Y( I ) �1  − Y� I ; do[ Pℓ,chℓ =  Pℓ,ch ¯ ℓ ]�� , (29)<br>S = �1  − Y( I ¯ )� Y� I ¯; do[ Pℓ,ch ¯ ℓ =  Pℓ,chℓ ]� , (30)<br><!-- End of picture text -->

where both interventions apply to _ℓ ∈L_ , as described above. Here, _N_ = 1 and _S_ = 1 indicate that the example passes the necessity and sufficiency tests, respectively. 

We denote the common eligible set by _E_ and its size by _|E|_ , and let _Ni_ and _Si_ denote the outcomes for example _i_ . We calculate the necessity rate (NR), sufficiency rate (SR) and joint necessity and sufficiency rate (NSR) over this set as 



<!-- Start of picture text -->
NR = 1 � Ni, SR = 1 � Si, NSR = 1 � NiSi. (31)<br>|E| |E| |E|<br>i∈E i∈E i∈E<br><!-- End of picture text -->

Higher NR indicates that downstream reasoning depends more consistently on the accessed concept components. Higher SR indicates that these components are more consistently sufficient 

27 



<!-- Start of picture text -->
Direct (intervention on concept directions for the capital)<br>(A) Necessity rate (NR) (B) Sufficiency rate (SR) (C) Joint rate (NSR)<br>100 100 100.0 97.0 97.0 97.0 100<br>8060 66.7 51.5 57.6 69.7 8060 60.6 63.6 60.6 8060 66.7 51.5 57.6 66.7<br>40 40 40<br>20 18.2 18.2 21.2 20 20 12.1 15.2 18.2<br>0 0 0<br>F0 F ∙ 1 F ∙ 2 F ∙ 3 J@15 J@25 J@35 F0 F ∙ 1 F ∙ 2 F ∙ 3 J@15 J@25 J@35 F0 F ∙ 1 F ∙ 2 F ∙ 3 J@15 J@25 J@35<br>One-hop (intervention on concept directions for the country)<br>(D) Necessity rate (NR) (E) Sufficiency rate (SR) (F) Joint rate (NSR)<br>100 100 100<br>84.8<br>80 80 80<br>66.7<br>60 60 60<br>45.5<br>40 40 40<br>20 0 0 0 3.0 3.0 18.2 18.2 20 6.1 3.0 9.1 9.1 20 0 0 0 3.0 3.0 18.2 15.2<br>0 0 0<br>F0 F ∙ 1 F ∙ 2 F ∙ 3 J@15 J@25 J@35 F0 F ∙ 1 F ∙ 2 F ∙ 3 J@15 J@25 J@35 F0 F ∙ 1 F ∙ 2 F ∙ 3 J@15 J@25 J@35<br>Name-token set Word-form sets Greedy sets<br>Rate (%)<br>Rate (%)<br><!-- End of picture text -->

Figure 13: **Necessity and sufficiency of concept-related components.** Capital answers are tested using `SubRep` , with concept directions for the capital (direct, top) or the country (one-hop, bottom). Columns show NR, SR and NSR. 

to recover the correct answer. Higher NSR indicates that the components are more consistently both necessary and sufficient. 

For the quantitative analysis, we use the same 50 national-flag images from Noto Color Emoji and test Qwen3-VL-8B with the capital question fixed. We apply `SubRep` using the name-token set _F_ 0, broader word-form sets _F≤j_ and greedy sets _J_ @ _k_ . For each direction set, we compare direct interventions on capital-related components with one-hop interventions on country-related components. 

As illustrated in Figure 13 (A,D), NR is higher for direct interventions than for one-hop interventions across all tested direction sets. For direct interventions, NR increases with the budget _k_ of the greedy sets _J_ @ _k_ , while broadening the word-form sets _F≤j_ produces a marked increase at _F≤_ 3. All three greedy sets ( _J_ @15, _J_ @25 and _J_ @35) recover nearly every answer, as shown by SR in Figure 13 (B). The broadest word-form set, _F≤_ 3, also recovers every answer. For direct interventions using broader direction sets, NSR is close to NR, as shown in Figure 13 (C). This means that, in most examples where the selected components are necessary for the original answer, they are also sufficient to recover the answer in the grey-image run. 

For one-hop interventions, NR remains close to zero with the word-form sets _F≤j_ , and even the broader sets rarely recover the answer, as shown in Figure 13 (D,E). The greedy sets _J_ @ _k_ are much more effective at recovering answers, and recovery improves markedly with the greedy budget. However, even _J_ @25 and _J_ @35 disrupt only a small minority of the original answers. For example, one-hop _J_ @35 interventions recover about 85% of answers, but the selected components are both necessary and sufficient in only 15% of examples, as shown in Figure 13 (E,F). 

Generally speaking, the selected concept-related components can support downstream computation. As the reasoning chain extends from direct to one-hop, the selected components show lower NR and SR, even with broader direction sets. For one-hop tasks, most recovered answers do 

28 



<!-- Start of picture text -->
Example 11 Concept Influence across Downstream Tasks<br>Input<br>Country c 1 Downstream c 2 Output A<br>Ireland Tunisia . . . ? . . . Model answer<br>Questions<br>ask about<br>Questions and model answers<br>Q: ISO-3 code? Q: Capital? Q: Currency code?<br>IRL  → TUN Dublin  → Tunis EUR  → TND<br>Q: Continent? Q: Internet domain? Q: Calling code?<br>Europe  → Africa .ie  → .تونس +353  → +242<br>Correct target: .tn Correct target: +216<br>Model answers: before → after intervention. Target answer Non-target answer<br>Finding: Changing the country-related components redirects four of the six answers to their targets.<br>An accessed concept can serve as shared intermediate information for different downstream tasks.<br><!-- End of picture text -->

not also pass the necessity test, suggesting that other components may also support the original answers. 

### **5.3 Causal Effects of Concepts across Various Downstream Reasoning Tasks** 

In this part, we examine how an accessed concept can serve as shared intermediate information for different downstream tasks. In a one-hop VQA task ( _I → c_ 1 _→ c_ 2 _→ A_ ), we keep the input image _I_ and the initial concept _c_ 1 fixed, and vary the downstream question to ask about different concepts _c_ 2 associated with _c_ 1. Here, _A_ is the model’s answer. 

Specifically, as Example 11 illustrates, we extend the downstream task from identifying the capital to questions about the three-letter country code (ISO-3), currency code and other associated information. We then change the country-related components from _Ireland_ to _Tunisia_ using _J_ @25 + `SubRep` on Qwen3-VL-8B, and observe the changes in the model’s answers across these tasks. We find that the capital answer changes from “Dublin” to “Tunis”, and the currency code changes from “EUR” to “TND”. Four of the six answers change to their targets, but the domain and calling-code answers remain non-target outputs. 

For the quantitative analysis, we build 51 eligible source-to-target pairs using the same 50 national-flag images from Noto Color Emoji, with tasks covering the country name, ISO-3 code, capital, currency code, continent, internet domain and calling code. We apply `SubRep` in all decoder layers of Qwen3-VL-8B, using the name-token set _F_ 0, broader word-form sets _F≤j_ and greedy sets _J_ @ _k_ , with `FullRep` as a reference. Downstream-answer tokens are excluded during greedy selection. We measure target-answer rate to evaluate intervention success, as in Section 5.1. 

29 

As illustrated in Figure 14, direct interventions succeed in nearly every case for all direction sets, whereas the success of one-hop interventions varies more. For the one-hop tasks, _F_ 0 and _F≤_ 1 give similar target-answer rates, while the broader word-form sets improve control. All three greedy sets give higher target-answer rates than the word-form sets on these tasks. 

The larger greedy sets redirect most answers across the one-hop tasks, with further improvements as the greedy budget increases. Calling codes remain less reliably redirected even with the largest greedy set, while `FullRep` reaches every target on every task. 

Generally speaking, these experiments show that the same concept directions can influence answers across different downstream tasks, providing functional evidence for the broad availability of concept information described by GWT (Baars and Franklin, 2007). The stronger control obtained with broader direction sets suggests that they capture more of the concept-related information used across these tasks. 



<!-- Start of picture text -->
Country<br>name<br>100%<br>ISO-3<br>Calling code 75% code<br>50%<br>25%<br>0%<br>Internet<br>domain Capital<br>Continent Currency code<br>Target-answer rate (%)<br>F0 F ∙ 1 F ∙ 2 F ∙ 3<br>J@15 J@25 J@35 FullRep<br><!-- End of picture text -->

Figure 14: **The same concept directions influence answers across tasks.** We compare target-answer rates for `SubRep` using different concept direction sets, with `FullRep` as a control. 

### **5.4 Causal Effects of Concepts on Multi-Hop Reasoning** 

In this part, we further extend the direct and one-hop comparisons in Section 5.1 to multi-hop tasks. In these questions, the input identifies an initial concept _c_ 1, which is linked through an intermediate concept _c_ 2 to a final concept _c_ 3 asked about in the question. We compare interventions on _c_ 1-related components alone with joint interventions on _c_ 1- and _c_ 2-related components, and measure the resulting changes in the final answer _A_ . 

Example 12A shows an intervention for a question about the administrative division containing the capital of the country shown by a flag. The source relation links the country _Canada_ ( _c_ 1) to its capital _Ottawa_ ( _c_ 2) and then _Ontario_ ( _c_ 3), while the target relation links _Greece_ to _Athens_ and then _Attica_ . With the Canadian flag and question unchanged, a _J_ @25+ `SubRep` intervention on country-related components changes the answer from “Ottawa, Ontario” to “Athens, Attica”. 

Example 12B shows an unsuccessful case, where we apply the same type of intervention to a question about the International Air Transport Association (IATA) code of an international passenger airport serving the capital. With country-related components changed from _Denmark_ to _Jamaica_ , the answer changes from “CPH” to “SIN”, missing the target airport code “KIN”. 

For the quantitative analysis, we use 40 eligible multi-hop cases from the same national-flag image set, covering six types of questions about the capital. These questions concern administrative divisions, rivers, airport codes, railway stations, national legislatures and metro opening years. We follow the same intervention procedure as in Example 12 and compare _F_ 0, _F≤_ 2 and _J_ @25 via `SubRep` under the two intervention conditions ( _c_ 1 and _c_ 1 + _c_ 2). We use the concept directions for _c_ 1 alone or the combined direction sets for _c_ 1 and _c_ 2 to replace the corresponding state components. Final-answer tokens are excluded during greedy selection. We include `FullRep` as a control and use the same eligible cases for all comparisons. 

30 

**Example 12 Concept Influence on Multi-Hop Answers** 

##### **(A) Reaching the target final answer** 

**Question:** “Identify the capital city of the country represented by this flag. In which first-level administrative division is that capital located? 

Answer with the division’s full English name. Answer with only the final answer, no explanation.” 



<!-- Start of picture text -->
Input Country c 1 Capital c 2 Administrative Model answers<br>division c 3<br>Before intervention<br>Canada Ottawa Ontario<br>Ottawa, Ontario<br>Question about c 3<br>Intervene on c 1<br>After intervention<br>Greece Athens Attica<br>Athens, Attica<br><!-- End of picture text -->

##### **(B) Missing the target final answer** 

**Question:** “Identify the capital city of the country represented by this flag. Give the three-letter IATA code of one international passenger airport serving that capital. 

Answer with only one code. Answer with only the final answer, no explanation.” 



<!-- Start of picture text -->
Input Country c 1 Capital c 2 Airport code c 3 Model answers<br>Before intervention<br>Denmark Copenhagen CPH<br>CPH<br>Question about c 3<br>Intervene on c 1<br>After intervention<br>Jamaica Kingston KIN<br>SIN<br>Target final answer Non-target final answer<br><!-- End of picture text -->

**Finding:** Intervening on _c_ 1-related components can change the final answer in multi-hop tasks, but does not always produce the target answer. 

Figure 15 reports the proportions of target final answers, source final answers and other answers, based on the complete generated answers. The experiment shows that multi-hop interventions on _c_ 1 alone can redirect the final answer. Broadening the word-form set from _F_ 0 to _F≤_ 2 increases the share of target final answers, but _J_ @25 is more effective than either word-form set and leaves fewer answers at the source fact. 

In addition, joint interventions ( _c_ 1 + _c_ 2) increase the target-answer rate for every direction set compared with interventions on _c_ 1 alone. As a control, `FullRep` replaces the whole internal state and reaches every target answer. In these multi-hop tasks, interventions on _c_ 1-related components can therefore redirect the final answer, and additional interventions on _c_ 2-related components improve control. 

To sum up, our experiments show that the concept information accessed through MC-Lens is not merely shown on a “display board”, but also participates in downstream computation and reasoning. These effects across direct, one-hop and multi-hop tasks provide functional evidence for the downstream availability of concept information described by GWT (Baars and Franklin, 2007). 

31 



<!-- Start of picture text -->
c 1 (country) 20% 57.5% 22.5%<br>c 1 +  c 2 (country + capital) 47.5% 27.5% 25%<br>c 1 (country) 37.5% 27.5% 35%<br>c 1 +  c 2 (country + capital) 50% 20% 30%<br>c 1 (country) 70% 7.5% 22.5%<br>c 1 +  c 2 (country + capital) 87.5% 12.5%<br>FullRep 100%<br>0 25 50 75 100<br>Answer rate (%)<br>Target answer Source answer Other answer<br>F0<br>F2 ∙<br>@25J<br>Control<br><!-- End of picture text -->

Figure 15: **Country and capital interventions in multi-hop questions.** We compare finalanswer outcomes between country-only interventions ( _c_ 1) and combined country and capital interventions ( _c_ 1 + _c_ 2) using `SubRep` , with `FullRep` as a control. 

## **6 Global Workspace Structure and Function across VLMs** 

Previous sections have shown that multimodal concepts can be read from intermediate states, selectively accessed in response to queries, and used in downstream computations, providing evidence for the functions described by GWT (Baars, 2005). In this section, we investigate the structural and functional organisation of global workspaces in VLMs. 

### **6.1 Shared Workspace Structure across Model Families** 

In this part, we investigate shared global workspace structures by comparing J-space geometry and prediction agreement across Qwen3-VL (2B, 8B, and 32B) (Bai et al., 2025), DeepSeek-VL2 (Tiny, Small, and full) (Wu et al., 2024), and Gemma 3 (4B, 12B, and 27B) (Gemma Team, 2025). Vocabulary-direction geometry and effective dimensionality describe the organisation of the directions used for concept readout at each layer. Prediction agreement measures whether the model’s final predicted token is already readable from an intermediate state. 

**J-space geometry.** We first compare the layerwise organisation of vocabulary directions across models, following the J-Lens analysis (Gurnee et al., 2026). We use linear centred kernel alignment (CKA) (Kornblith et al., 2019) to measure how similar the relationships among these directions are between layers. Higher CKA appears as brighter blocks and indicates more similar direction relationships. We also evaluate the spread of vocabulary directions using Direction dimension ratio@90%. This is the fraction of state dimensions needed to retain 90% of the energy in the centred vocabulary directions. A higher ratio indicates that these directions are spread over more state dimensions. 

Among these models, we also estimate the workspace intervals marked in the figures from direction geometry and dimensionality, together with the layerwise readout profiles (Appendix A.4). In Qwen and DeepSeek, early decoder layers have relatively similar direction geometries. At later layers, their geometries become more differentiated, as seen in the decoder blocks of Figure 16 (A-C,G-I). Gemma retains high similarity across much more of the decoder, as shown by the CKA matrices in Figure 16 (M-O). The separation between depth regions resembles the sensory, workspace and motor organisation described by Gurnee et al. (2026). These regions are associated with input processing, the selection and use of intermediate concepts, and prepara- 

32 



<!-- Start of picture text -->
(A) Qwen3-VL-2B (B) Qwen3-VL-8B (C) Qwen3-VL-32B<br>D26 D34 D62 1.0<br>D13 D17<br>D31<br>0.5<br>C1 C1<br>C1<br>E0 E0 E0 0.0<br>E0 C1 D13 D26 E0 C1 D17 D34 E0 C1 D31 D62<br>(D) Qwen3-VL-2B (E) Qwen3-VL-8B (F) Qwen3-VL-32B<br>100%<br>50%<br>0%<br>E0 C1 D13 D26 E0 C1 D17 D34 E0 C1 D31 D62<br>(G) DeepSeek-VL2 Tiny (H) DeepSeek-VL2 Small (I) DeepSeek-VL2 Full<br>D10 D25 D28 1.0<br>D5<br>D13 D14<br>C1<br>C1 C1 0.5<br>E0 E0 E0 0.0<br>E0 C1 D5 D10 E0 C1 D13 D25 E0 C1 D14 D28<br>(J) DeepSeek-VL2 Tiny (K) DeepSeek-VL2 Small (L) DeepSeek-VL2 Full<br>100%<br>50%<br>0%<br>E0 C1 D5 D10 E0 C1 D13 D25 E0 C1 D14 D28<br>(M) Gemma 3 4B (N) Gemma 3 12B (O) Gemma 3 27B<br>D32 D46 D60 1.0<br>D16<br>D23 D30<br>0.5<br>C1<br>C1<br>C1<br>E0 E0 E0 0.0<br>E0 C1 D16 D32 E0 C1 D23 D46 E0 C1 D30 D60<br>(P) Gemma 3 4B (Q) Gemma 3 12B (R) Gemma 3 27B<br>100%<br>50%<br>0%<br>E0 C1 D16 D32 E0 C1 D23 D46 E0 C1 D30 D60<br>Vision encoder Connector Language decoder Module boundary<br>Estimated workspace Workspace entry Motor boundary<br>similarity<br>J-space geometry<br>ratio@90%<br>Direction dimension<br>similarity<br>J-space geometry<br>ratio@90%<br>Direction dimension<br>similarity<br>J-space geometry<br>ratio@90%<br>Direction dimension<br><!-- End of picture text -->

Figure 16: **J-space geometry across nine VLMs.** Heatmaps compare vocabulary-direction geometry across layers and components using CKA. Curves show the fraction of state dimensions needed to retain 90% of the energy in the centred vocabulary directions. Blue brackets and darker blue shading mark the estimated workspace. 

33 

tion of the output, respectively. Appendix B.1 shows that the broad layerwise organisation in Qwen3-VL-8B is preserved across fitting-set sizes. 

In Qwen and DeepSeek, the dimension-ratio curves in Figure 16 (D-F,J-L) rise more sharply around the estimated workspace entry. The start of this rise indicates the transition into the estimated workspace more clearly than the broad regions of high similarity in the CKA matrices. As processing moves through this interval, vocabulary directions spread over more state dimensions. In Gemma, the dimension ratios remain low through much of the decoder: 4B and 27B rise mainly near the output, while 12B remains low throughout, as shown in Figure 16 (P-R). 

Across models, encoder dimension ratios remain relatively low. The vision encoders differ in their layerwise direction geometry, both across model families and within the same family. In some encoders, a boundary in the CKA matrix is accompanied by an increase in the dimension ratio, as in DeepSeek-VL2 Small (Figure 16 (H,K)). In others, such as Gemma 3 12B, the CKA matrix shows less distinct layer separation and the dimension ratio stays low (Figure 16 (N,Q)). 

**Prediction agreement.** Direction geometry describes the fitted lens, but does not tell us when the eventual output token becomes accessible for a particular input. We therefore compare the pre-answer readout at each decoder layer with the model’s own final prediction on 100 image-question inputs from A-OKVQA (Schwenk et al., 2022), following the layerwise agreement analysis of the J-Lens study (Gurnee et al., 2026). For each input, we take the model’s highestscoring token at the final layer and check whether it appears among the top eight tokens read out from each intermediate layer. Agreement@8 is the percentage of inputs that satisfy this condition at a given layer. Higher values indicate that the final predicted token is more consistently accessible from the intermediate readout. 

The Agreement@8 curves in Figure 17 remain low at early depths and rise mainly within the estimated workspace intervals across all nine models. Gemma also shows a sharp rise in Agreement@8, although its decoder direction geometry is less differentiated (Figures 16 (M-O) and 17 (G-I)). This highlights the need to consider multiple indicators when estimating workspace boundaries. 

Across these models, the final predicted token becomes more readable within the estimated workspace, often alongside changes in direction geometry. 

### **6.2 Shared Workspace Functions across Model Families** 

In this part, we investigate shared global workspace functions across VLMs with different layerwise organisations. We compare concept accessibility, query-dependent selection and downstream use across the nine models. 

**Visual concept accessibility.** We first compare concept accessibility from visual states across network depth without a specific text query. We conduct the object readout experiments of Section 3.3 across nine models. The median-rank and Pass @10 curves in Figure 18 track changes in object-name readability. 

Across most models, object-name readout improves remarkably within the estimated workspace. In some models, including Qwen8B and 32B, readability already increases towards the end of the encoder, then falls at the start of the decoder before rising again. In Qwen and Gemma, decoder readouts improve within the estimated workspace and exceed those in the encoder, as seen in the rank and Pass @10 curves in Figure 18 (A-F,M-R). This improvement within the estimated workspace is shared despite differences in direction geometry. 

34 



<!-- Start of picture text -->
(A) Qwen3-VL-2B (B) Qwen3-VL-8B (C) Qwen3-VL-32B<br>100% 100% 100%<br>50% 50% 50%<br>0% 0% 0%<br>D0 D16 D26 D0 D21 D34 D0 D48 D62<br>Decoder layer Decoder layer Decoder layer<br>(D) DeepSeek-VL2 Tiny (E) DeepSeek-VL2 Small (F) DeepSeek-VL2 Full<br>100% 100% 100%<br>50% 50% 50%<br>0% 0% 0%<br>D0 D7 D10 D0 D11 D25 D0 D10 D28<br>Decoder layer Decoder layer Decoder layer<br>(G) Gemma 3 4B (H) Gemma 3 12B (I) Gemma 3 27B<br>100% 100% 100%<br>50% 50% 50%<br>0% 0% 0%<br>D0 D20 D32 D0 D28 D46 D0 D36 D60<br>Decoder layer Decoder layer Decoder layer<br>Estimated workspace Workspace entry Motor boundary<br>Agreement@8<br>Agreement@8<br>Agreement@8<br><!-- End of picture text -->

Figure 17: **Prediction agreement across nine VLMs.** Agreement@8 is the percentage of inputs for which the model’s highest-scoring token at the final layer appears among the top eight tokens in the intermediate readout. 

The main exceptions are DeepSeek Small and Full, shown in Figure 18 (H,I,K,L). Small remains weak throughout, while Full improves within the estimated workspace but falls sharply in the final few decoder layers. 

**Query-dependent selective access.** We next compare concept accessibility and querydependent selection across the nine models, following the settings in Sections 3.1 and 4.1. We measure Pass @10 for concept accessibility and selective sensitivity for query-dependent selection. Higher Pass @10 indicates better readability of the target answer token, while higher selective sensitivity indicates more consistent selection under all three questions about each image. 

Across all three model families, answer readout remains low in early decoder layers and increases mainly within the estimated workspace, as shown in Figure 19 (A-I). Query-dependent selection also improves within this region, as shown in panels (J-R). Image input produces a much larger increase in selection than a blank image, indicating that the questions select information supplied by the scene. 

We then jointly analyse each model’s best-layer answer readout and query-dependent selection in Figure 20 (A).<sup>9</sup> Points towards the upper right indicate stronger answer readout and more reliable selection, while those towards the lower left indicate weaker performance on both. The within-family trajectories in Figure 20 (A) move towards the upper right as model size increases in Qwen and Gemma, combining stronger answer readout with more reliable query-dependent selection. DeepSeek also moves up and right from Tiny to Small, but the move from Small to Full is mainly rightward, with better readout and the same selection peak. Qwen lies above 

> 9The measurements use different image sets and may peak at different layers. 

35 



<!-- Start of picture text -->
(A) Qwen3-VL-2B (B) Qwen3-VL-8B (C) Qwen3-VL-32B<br>1<br>10<br>100<br>1k<br>10k<br>100k<br>E0 C1 D16 D26 E0 C1 D21 D34 E0 C1 D48 D62<br>(D) Qwen3-VL-2B (E) Qwen3-VL-8B (F) Qwen3-VL-32B<br>100%<br>75%<br>50%<br>25%<br>0%<br>E0 C1 D16 D26 E0 C1 D21 D34 E0 C1 D48 D62<br>(G) DeepSeek-VL2 Tiny (H) DeepSeek-VL2 Small (I) DeepSeek-VL2 Full<br>1<br>10<br>100<br>1k<br>10k<br>100k<br>E0 C1 D7 D10 E0 C1 D11 D25 E0 C1 D10 D28<br>(J) DeepSeek-VL2 Tiny (K) DeepSeek-VL2 Small (L) DeepSeek-VL2 Full<br>100%<br>75%<br>50%<br>25%<br>0%<br>E0 C1 D7 D10 E0 C1 D11 D25 E0 C1 D10 D28<br>(M) Gemma 3 4B (N) Gemma 3 12B (O) Gemma 3 27B<br>1<br>10<br>100<br>1k<br>10k<br>100k<br>E0 C1 D20 D32 E0 C1 D28 D46 E0 C1 D36 D60<br>(P) Gemma 3 4B (Q) Gemma 3 12B (R) Gemma 3 27B<br>100%<br>75%<br>50%<br>25%<br>0%<br>E0 C1 D20 D32 E0 C1 D28 D46 E0 C1 D36 D60<br>Vision encoder Connector Language decoder Estimated workspace<br>Module boundary Workspace entry Motor boundary<br>Median target rank<br>Pass@10<br>Median target rank<br>Pass@10<br>Median target rank<br>Pass@10<br><!-- End of picture text -->

Figure 18: **Object-name readout across nine VLMs.** Median target rank and Pass @10 track readability from centred mean visual states without a question. Grey bands show 95% confidence intervals. 

36 



<!-- Start of picture text -->
(A) Qwen3-VL-2B (B) Qwen3-VL-8B (C) Qwen3-VL-32B<br>100%<br>75%<br>50%<br>25%<br>0%<br>D0 D16 D26 D0 D17 D21 D34 D0 D48 D62<br>(D) DeepSeek-VL2 Tiny (E) DeepSeek-VL2 Small (F) DeepSeek-VL2 Full<br>100%<br>75%<br>50%<br>25%<br>0%<br>D0 D7 D10 D0 D11 D25 D0 D10 D28<br>(G) Gemma 3 4B (H) Gemma 3 12B (I) Gemma 3 27B<br>100%<br>75%<br>50%<br>25%<br>0%<br>D0 D20 D32 D0 D28 D46 D0 D36 D60<br>(J) Qwen3-VL-2B (K) Qwen3-VL-8B (L) Qwen3-VL-32B<br>100<br>75<br>50<br>25<br>0<br>D0 D16 D26 D0 D17 D21 D34 D0 D48 D62<br>(M) DeepSeek-VL2 Tiny (N) DeepSeek-VL2 Small (O) DeepSeek-VL2 Full<br>100<br>75<br>50<br>25<br>0<br>D0 D7 D10 D0 D11 D25 D0 D10 D28<br>(P) Gemma 3 4B (Q) Gemma 3 12B (R) Gemma 3 27B<br>100<br>75<br>50<br>25<br>0<br>D0 D20 D32 D0 D28 D46 D0 D36 D60<br>Decoder layer<br>Image Blank Difference<br>Language decoder Estimated workspace Workspace entry Motor boundary<br>Pass@10<br>Answer readout<br>Pass@10<br>Answer readout<br>Pass@10<br>Answer readout<br>Difference (pp)<br>Selective sensitivity (%)<br>Difference (pp)<br>Selective sensitivity (%)<br>Difference (pp)<br>Selective sensitivity (%)<br><!-- End of picture text -->

Figure 19: **Answer readout and query-dependent selection across nine VLMs. (A-I)** Answer-token Pass @10 with image evidence. **(J-R)** Selective sensitivity, the percentage of images with successful selection under all three questions at the same decoder layer. Difference is the image-minus-blank gap in percentage points. Grey bands show 95% confidence intervals. 

37 



<!-- Start of picture text -->
(A)  Answer readout and selection (B)  Necessity rate (NR) (C)  Sufficiency rate (SR) (D)  Joint rate (NSR)<br>32B<br>100% 100% 100% 100%<br>8B<br>90% Full<br>50% 50% 50%<br>2B Small<br>80%<br>Tiny 27B 0% 1 2 4 8 16 32 0% 1 2 4 8 16 32 0% 1 2 4 8 16 32<br>70% 12B Active parameters (B, log scale)<br>60% (E) F0 (F) F ∙ 2 (G) J@25<br>4B<br>Country name Country name Country name<br>50% 100% 100% 100%<br>Calling ISO-3 code Calling ISO-3 code Calling ISO-3 code<br>60% 70% 80% 90% 100% code 50% code 50% code 50%<br>Answer readout: best-layer Pass@10<br>Qwen3-VL Internet Internet Internet<br>2B 8B 32B domain Capital domain Capital domain Capital<br>Gemma 3<br>4B 12B 27B Continent Currencycode Continent Currencycode Continent Currencycode<br>DeepSeek-VL2 Cross-task reuse: target-answer rate (%)<br>Tiny Small Full<br>Best-layer selective sensitivity<br><!-- End of picture text -->

Figure 20: **Readout, selection and downstream effects across nine VLMs. (A)** Bestlayer answer-token Pass @10 and selective sensitivity. **(B-D)** NR, SR and NSR for capital answers, using _J_ @25+ `SubRep` on country-related components. **(E-G)** Cross-task target-answer rates using `SubRep` with three concept direction sets for the country. In **(A-D)** , dashed lines connect models within each family. 

Gemma at comparable readout levels, indicating that similar answer accessibility can accompany different selection success. 

Across model families, answer readout and query-dependent selection both strengthen within the estimated workspace. Larger models generally achieve stronger answer readout and more reliable selection, but models with similar answer readout can differ in selection success. 

**Necessity and sufficiency analysis.** We next examine the necessity and sufficiency of selected intermediate concept components for downstream reasoning, following the experimental setting in Section 5.2. All nine models are required to answer capital-identification questions on national-flag images from Noto Color Emoji. We apply one-hop interventions to the countryrelated state components along the concept directions of the greedy set _J_ @25. As in Section 5.2, both tests apply the do intervention for `SubRep` in Equation 26. Following the definitions in Section 5.2, higher NR indicates greater dependence on the accessed concept information in downstream computation. Higher SR indicates that this information is more often sufficient to produce the correct downstream answer. Higher NSR indicates that the accessed concept information is more often both necessary and sufficient for the correct downstream answer. 

Across all three families, NR decreases as model size increases, indicating that fewer original answers depend on the selected country-related components (Figure 20 (B)). However, SR increases with model size in Gemma and DeepSeek but decreases in Qwen (Figure 20 (C)). Thus, lower necessity in larger models is a shared pattern, while changes in sufficiency differ across model families. 

In every model, NSR remains below SR (Figure 20 (C,D)). This means that the selected components can be sufficient to recover the correct answer without being necessary for the original answer, with this pattern particularly pronounced in the larger Gemma and DeepSeek models. 

38 

**Shared concept directions for multiple downstream tasks.** We finally extend the crosstask intervention experiment of Section 5.3 to all nine models to examine the downstream use of the same concept directions across tasks. Within each model, we keep the concept directions for the country fixed across the seven questions. We compare _F_ 0, _F≤_ 2 and _J_ @25 using targetanswer rates. 

The _J_ @25 profiles in Figure 20 (G) generally extend further outwards than the word-form profiles in panels (E) and (F). Expanding from _F_ 0 to _F≤_ 2 increases the mean target-answer rate across the seven tasks in every model, and _J_ @25 raises it further. With _J_ @25, larger models generally achieve stronger control, although increasing model size does not always improve the target-answer rate. These experiments therefore show that, within each model, the same concept directions can influence answers across different downstream tasks. The stronger control obtained with direction sets extending beyond concept names suggests that they capture more of the concept-related information used across these tasks. 

Generally speaking, these VLMs share patterns of concept accessibility and query-dependent selection within the estimated workspace. The accessed concept information can also contribute to different downstream computations. These shared functions are observed across models with different internal workspace structures. These findings provide functional evidence for the selective access and broad availability of concept information described by GWT. 

## **7 Cross-Modal Concept Alignment and Selective Access during Learning** 

Our experiments so far have examined concept accessibility and downstream effects in pre-trained VLMs with well-developed cross-modal alignment. In this section, we aim to investigate how cross-modal concept alignment and a selective access mechanism develop during training. To build a simple experimental setting, we connect a frozen CLIP vision encoder (Radford et al., 2021) to a frozen Gemma language decoder (Gemma Team, 2024) through a randomly initialised multilayer perceptron (MLP) connector. We train the connector on an image-caption prediction task for vision-language alignment, while keeping the vision encoder and language decoder frozen, as in the feature-alignment stage of LLaVA (Liu et al., 2023) (Appendix A.5). By examining different training checkpoints, we can track the development of cross-modal concept alignment and selective access. 

### **7.1 Tracking Cross-Modal Concept Alignment during Training** 

In this part, we use MC-Lens to analyse cross-modal concept alignment during VLM training. We develop two metrics, J-state cosine and reconstruction coverage (ReconCov), to measure cross-modal concept correspondence. These metrics use concept directions to focus the analysis on information associated with a specific concept. We then evaluate how well these metrics track cross-modal concept alignment during training. 

**J-state cosine.** J-state cosine measures the similarity between image and text states through their inner products with the same concept directions, as illustrated in Figure 21 (B). Specifically, let<sup>�</sup> _h_ I and<sup>�</sup> _h_ T be the centred mean states for an image input and a text input naming the concept, respectively.<sup>10</sup> For each state, we take its inner product with every column of _B_ , the matrix 

> 10States are averaged over the input positions at the same decoder layer. We follow the reference centring in Section 2.2. 

39 



<!-- Start of picture text -->
(A) Hidden state cosine (B) J-state cosine (C) Reconstruction coverage<br>Original state space Vectors of inner products Nonnegative fit:<br><!-- End of picture text -->

Figure 21: **Measuring cross-modal concept correspondence. (A)** Hidden state cosine. **(B)** J-state cosine. **(C)** Reconstruction coverage (ReconCov, _R_ ). Here,<sup>�</sup> _h_ I and<sup>�</sup> _h_ T are the mean image and text states at the same decoder layer, centred against their respective reference means, and _B_ contains unit concept directions. 

of unit concept directions defined in Section 2.3. We compute the cosine between the resulting vectors _B_<sup>_⊤_�</sup> _h_ I and _B_<sup>_⊤_�</sup> _h_ T: 



<!-- Start of picture text -->
s J = cos B ⊤ � h I , B ⊤ � h T . (32)<br>� �<br><!-- End of picture text -->

The resulting J-state cosine ranges from _−_ 1 to 1. Values closer to 1 indicate more similar patterns of inner products, values near 0 indicate orthogonal patterns, and values near _−_ 1 indicate opposing patterns. For comparison, we apply hidden state cosine as a baseline (Shukor and Cord, 2024), which compares the centred states directly without selecting concept directions in J-space: 



<!-- Start of picture text -->
s H = cos � h I , � h T . (33)<br>� �<br><!-- End of picture text -->

**Reconstruction coverage.** A high J-state cosine does not necessarily mean that these concept directions can accurately reconstruct the image state. We therefore define ReconCov, a reconstruction-based metric that measures the extent to which these directions can reconstruct the centred image state. For example, we use greedy concept directions selected from text describing _kayak_ to reconstruct the centred state of a kayak image. Figure 21 (C) illustrates this reconstruction. We find the nonnegative coefficients that minimise the squared reconstruction error: 



<!-- Start of picture text -->
2<br>β ⋆ = argmin (34)<br>���� h I  − Bβ ���2 .<br>β≥ 0<br><!-- End of picture text -->

We call _Bβ_<sup>_⋆_</sup> the J-space component of<sup>�</sup> _h_ I on this fixed direction set, following J-Lens (Gurnee et al., 2026). We define ReconCov as 



<!-- Start of picture text -->
2 2<br>R  = 1  − . (35)<br>����� h I  − Bβ⋆ ���2 / ���� h I���2�<br><!-- End of picture text -->

2 Here, ReconCov is one minus the squared reconstruction error ���� _h_ I _− Bβ⋆_ ���2<sup>dividedbythe</sup> squared norm of the centred image state _∥_<sup>�</sup> _h_ I _∥_<sup>2</sup> 2<sup>.AReconCovnear1meansanalmostexact</sup> reconstruction, while a ReconCov near 0 means that the directions capture little of the state. 

40 

**Concept discrimination.** The proposed J-state cosine and ReconCov measure different aspects of cross-modal concept correspondence, so their raw scores cannot be compared directly to determine which metric performs better. In this part, we want to compare their ability to distinguish images of a given concept from images of other concepts. Specifically, for each concept, we calculate every image’s score for that same concept using each metric. We then compare the scores of images depicting this concept with those of images depicting other concepts. For example, when evaluating _kayak_ , kayak images should receive higher scores for this concept than images of other objects, such as blenders and cellphones. If a metric gives similarly high scores to both groups, it does not distinguish the concept well. We use changes in this concept discrimination during training to evaluate the metrics’ ability to reflect the development of cross-modal concept alignment. 

We measure this discrimination using the area under the receiver operating characteristic curve (AUC) (Fawcett, 2006): how often an image of the corresponding concept scores above an image of another concept. Let _Pc_ and _Nc_ be the images of concept _c_ and the images of other concepts, respectively, and let _s_ ( _I, c_ ) be the score assigned to image _I_ for concept _c_ . Then 



<!-- Start of picture text -->
1<br>AUC c = � � � 1 {s ( I + , c )  > s ( I − , c ) }  + 1 2 1 {s ( I + , c ) =  s ( I −, c ) } � , (36)<br>|Pc| |Nc|<br>I + ∈Pc I − ∈Nc<br><!-- End of picture text -->

where **1** equals 1 when its condition holds and 0 otherwise. An AUC of 1 indicates perfect separation, while an AUC of 0 _._ 5 indicates chance ranking. We calculate AUC separately for each concept in the evaluated concept set _C_ . We define the concept discrimination score as the mean AUC across concepts, _|C|_ <u>1</u> � _c∈C_<sup>AUC</sup><sup>_c_, with equal weight for each concept.This evaluation</sup> applies to J-state cosine, ReconCov and the hidden state cosine baseline. 

**Evaluation during training.** In this part, we evaluate concept discrimination at different training checkpoints. We use the object-readout set from Section 3.3, with four images for each of 32 concepts. We evaluate the proposed metrics, J-state cosine and ReconCov, using the wordform set _F≤_ 2 and the greedy sets _J_ @ _k_ selected from separate development text, and compare all four combinations with hidden state cosine. We hold the layer-specific MC-Lens mappings fitted at the final checkpoint and the concept direction sets fixed across training. At each checkpoint, we average each image’s score for a concept across decoder layers, before calculating AUC and the concept discrimination score. 

As shown in Figure 22 (A), caption next-token accuracy improves rapidly early in training and then more gradually. This shows that the trained connector increasingly supports caption prediction from the image and the preceding caption tokens. All five settings initially show nearchance concept discrimination, as shown in Figure 22 (B). As training progresses, both proposed metrics distinguish images of the corresponding concept from other images more reliably, while hidden state cosine remains close to chance. 

At later checkpoints, ReconCov distinguishes images of the corresponding concept from other images better than J-state cosine for either direction set. For ReconCov, the word-form set _F≤_ 2 consistently provides better concept discrimination than the greedy sets _J_ @ _k_ after early training. For J-state cosine, _J_ @ _k_ provides better concept discrimination early in training, but _F≤_ 2 performs better at later checkpoints. 

These results show that our proposed metrics can track the development of cross-modal concept correspondence during training. They also provide better concept discrimination than hidden state cosine, making the development of concept correspondence more apparent. 

41 



<!-- Start of picture text -->
(A) Validation accuracy (B) Concept discrimination<br>60<br>0.80<br>50 0.75<br>0.70<br>40<br>0.65<br>30<br>0.60<br>20<br>0.55<br>10 0.50<br>0.45<br>0<br>0 3k 6k 9k 12k 0 3k 6k 9k 12k<br>Training step Training step<br>Hidden state cosine J-state cosine ( F ∙ 2 ) ReconCov ( F ∙ 2 )<br>J-state cosine ( J@k ) ReconCov ( J@k )<br>Next-token accuracy (%)<br>Concept discrimination score<br><!-- End of picture text -->

Figure 22: **Caption prediction and concept discrimination during training. (A)** Heldout caption next-token accuracy, used as a control for progress on the training task. **(B)** Concept discrimination scores, used to compare the metrics’ ability to track the development of crossmodal concept alignment during training. 



<!-- Start of picture text -->
Example 13 Selective Access Develops during Training<br>Input<br>Left Query Right Query<br>“What is the object on the left ? “What is the object on the right ?<br>Answer with the object name only.” Answer with the object name only.”<br>Input Image<br>Readout during training<br>Left query Right query<br>1 book   1<br>10 cup   9<br>100<br>book   280<br>1k<br>10k cup   9,041<br>100k<br>0 1k 3k 6k 9k 12k 0 1k 3k 6k 9k 12k<br>Training step Training step<br>cup book Queried object Unqueried object<br>Rank<br><!-- End of picture text -->

**Finding:** Both _cup_ and _book_ become more readable early in training, but both questions initially favour _book_ . Later, each query favours its requested object. Concept accessibility improves before reliable selective access develops. 

42 

### **7.2 Development of Selective Access during Training** 

Our earlier experiments showed selective access to visual concepts in trained VLMs. Here, we use checkpoints from the same controlled training run to examine how this ability develops during vision-language alignment. 

Example 13 pairs a fixed image of a cup on the left and a book on the right with questions asking for either object. At each checkpoint, we read both object names from the pre-answer decoder state and record their best ranks across complete single-token word forms. We compare these ranks under the two questions to examine question-dependent selection. 

Early in training, both object names become more readable under either query, but both queries favour _book_ . After 1 _,_ 000 steps, question-dependent differences become clearer: the left query makes _cup_ more readable and _book_ less readable, while the right query continues to favour _book_ and makes _cup_ less readable. At the later checkpoints, each query favours its requested object. 

In this example, concept accessibility improves early in training, before reliable selective access develops. The later question-dependent changes suggest that selective access develops during training. 

## **8 Discussion** 

**Concept readouts beyond verbalisation.** In this paper, we propose MC-Lens, which allows us to read verbalised concepts from intermediate visual and language states. However, reading a concept “name” gives only a limited description of the corresponding concept representation. In this paper, we extend this description to include word-form sets _F≤j_ and greedy sets _J_ @ _k_ . Counterfactual experiments also show that interventions on intermediate states using a set of concept directions change one-hop and multi-hop answers more reliably than those using only the vocabulary direction of a single name token. 

These extensions broaden the description of a concept, but they still use the model’s language vocabulary. For example, object names and attribute words give only a partial description of an object’s shape, texture and other visual details. 

This motivates future work on concept readouts that express concept information directly through multimodal representations, alongside or instead of words. For example, images, video and audio could provide readouts of content that is difficult to verbalise. Such readouts could help us study the representation, selection and use of this information in subsequent computation. 

**Multimodal concept processing and GWT.** With our proposed MC-Lens, we examine the relationship between multimodal concept processing in VLMs and GWT (Baars, 2005). Our experiments show that multimodal concept information can be selectively accessed in intermediate states and can influence downstream computation across tasks. These patterns appear across model families and provide functional evidence for the selective access and downstream availability of information described by GWT. 

However, our results do not yet identify the mechanisms for broadcasting selected multimodal information to different downstream processes, which is a central property of GWT (Baars, 2005). Future work could trace selected information through downstream computations and test the pathways supporting its use. As GWT seeks to explain conscious access, studying these mechanisms in LLMs and VLMs could contribute to research on machine consciousness (Dehaene et al., 2017; Butlin et al., 2023). 

43 

**J-space constraints for cross-modal alignment.** In Section 7.1, we use J-space metrics to measure the development of concept-wise vision-language alignment during training. These metrics could also serve as additional constraints during training. 

For example, an auxiliary loss could encourage image and text states expressing the same concept to respond similarly along its concept directions at the same decoder layer. Future work could combine this objective with token prediction and test its effects on concept alignment, querydependent selection and downstream task performance. 

## **9 Related Work** 

### **9.1 Global Workspace Theory** 

In an experiment on human visual attention, observers watched a video of two teams passing basketballs and counted the passes made by one team. During the video, a person in a gorilla suit walked among the players. Surprisingly, many observers failed to notice the gorilla (Simons and Chabris, 1999). Global workspace theory offers an explanation for such failures of conscious perception (Baars, 2005). In GWT, specialised processors carry out operations such as detecting motion and recognising objects. These processors work in parallel, and their outputs compete for access to a shared workspace with limited capacity. The workspace briefly holds the selected content and broadcasts it to all processors across the whole system, including those involved in memory, language and action (Baars and Franklin, 2007). Global workspace theory associates conscious access with this broadcast. In the “basketball and gorilla” example, the counting task gives greater priority to information about the attended team’s passes in the competition for workspace access. Information about the gorilla may lose this competition and remain outside the workspace. Without being broadcast, the gorilla information remains unavailable for conscious report, and the observer fails to notice the gorilla. 

The global neuronal workspace model (Dehaene et al., 1998) explains GWT’s selection and broadcast mechanisms in terms of neural activity in the human brain. This model proposes a network of neurons distributed across several cortical regions and linked by long-range connections. The network receives signals from specialised processors and sends feedback to amplify or suppress their activity. Dehaene and Naccache (2001) elaborated the conditions for conscious access. They emphasised that a representation must be amplified and sustained through interactions with workspace neurons to become available to multiple processes, including perceptual categorisation, long-term memory, evaluation and intentional action. Dehaene et al. (2003) further simulated two visual targets presented in quick succession. The first target could prevent the second from triggering _ignition_ , a sudden transition from an early sensory response to sustained activity across the workspace. The model predicted that the second target would tend to be either unseen or clearly seen, consistent with the two peaks observed in human observers’ visibility ratings (Dehaene et al., 2003). 

Global workspace theory has also helped advance research on machine consciousness. Blum and Blum (2022) formalised GWT’s selection and broadcast mechanisms in the Conscious Turing Machine (CTM), an explicit computational model of consciousness. In this model, long-term memory (LTM) consists of many specialised processors, each with its own memory. A processor submits information as a chunk, a short message containing its content and an assigned importance. Short-term memory (STM) serves as the shared workspace and holds one chunk at a time. The Up Tree selects a winning chunk through successive pairwise competitions, and chunks with higher competition scores are more likely to advance. The winning chunk enters STM, and the Down Tree broadcasts it to all LTM processors. The authors also used the “basketball and gorilla” example (Simons and Chabris, 1999) to illustrate this process. The instruction to count one team’s passes is first broadcast to all processors. The visual processors then give greater 

44 

priority to information about that team. The gorilla chunk has little chance of entering STM and being broadcast, so the CTM fails to consciously notice the gorilla (Blum and Blum, 2022). The CTM gives GWT a precise computational formulation, with explicit rules for competition, storage and broadcast. 

Beyond formal accounts of consciousness, GWT has also inspired neural network architectures that use shared workspaces to coordinate information processing. Goyal et al. (2022) added a few shared memory slots to Transformers to coordinate information across input positions. Representations at different positions compete for write access, and each position reads the selected information to update its state. This design improved performance on visual reasoning tasks. VanRullen and Kanai (2021) proposed a shared latent workspace to connect separately trained vision, language and other networks. The workspace would translate selected information from one network into representations usable by the other networks, implementing broadcast across modalities. To reduce dependence on paired image-text data, Devillers et al. (2025) trained mappings between frozen vision and language networks through a shared workspace. They also trained the mappings to reconstruct each representation after translation to the other modality and back, which allowed learning from unpaired data and reduced the number of paired examples needed for alignment and translation. Fountas et al. (2026) built an explicit workspace, the Global Key-Value Workspace, into pretrained LLMs. Their method selects components from the key-value cache, writes them to the workspace and broadcasts the result back to all components. Their experiments showed improved reasoning performance, and selecting fewer components preserved much of the performance of full broadcast at lower computational cost. 

Another line of research examines the emergence of workspace-like organisation through LLM training. To study information integration, Urbina-Rodriguez et al. (2026) measured synergy between attention heads, which is information that the heads carry only in combination, not individually. They identified a synergistic core in the middle layers of trained models, absent in randomly initialised models. The ablation of high-synergy heads disproportionately impaired mathematical reasoning. Reinforcement learning restricted to these heads also produced larger gains than training redundant or randomly selected heads. Gurnee et al. (2026) developed J-Lens to investigate global workspace structure and function in LLMs. They compared J- space geometry across layers using CKA and examined concept readouts and representational capacity. These analyses identified an intermediate band of layers with coherent concept representations and limited capacity. Within this band, MLP layers amplified J-space directions far more strongly than random directions. A subset of attention heads relayed J-space content across token positions. Both findings are consistent with GWT’s broadcast mechanism. To study concept availability during reasoning, Chun et al. (2026) measured how easily the model’s internal states could be separated according to the value of an intermediate variable. The states were easy to separate while the model computed the variable and again when a later step used it. In between, they were much harder to separate, although trained probes could still recover the variable’s value. The authors interpreted this pattern as the allocation of limited representational capacity to the current computation. In this paper, we extend this line of work to visual concepts in VLMs, examining selective access to these concepts under different questions and their availability to multiple downstream computations. 

### **9.2 Mechanistic Interpretability** 

A model’s final answer provides only a limited view of its internal concept representations. To study these representations, researchers have developed methods for reading information from intermediate states. Alain and Bengio (2016) introduced linear classifier probes, training a separate classifier on each layer’s activations while keeping the original network fixed. To discover features beyond predefined categories, Bricken et al. (2023) used a sparse autoencoder 

45 

to decompose activations in a one-layer language model. This revealed features for specific text patterns, and activating selected features steered generation towards the corresponding patterns. Another way to read an intermediate state is to express its content through the model’s own vocabulary. The Logit Lens (nostalgebraist, 2020) applies the model’s output mapping directly to each layer’s hidden states to track token predictions across layers. The Tuned Lens (Belrose et al., 2023) first applies a learned transformation specific to each layer. Its readouts more closely match the model’s final token probabilities. Patchscopes (Ghandeharioun et al., 2024) inserts a hidden state into a decoding prompt and lets the model generate a description of its content. 

Vocabulary readouts can also be constructed from the model’s Jacobians, which describe how changes in intermediate states affect its output. Hernandez et al. (2024) proposed the Attribute Lens to read attributes from entity representations. They constructed a mapping by averaging Jacobians over examples of the same relation, such as musician-instrument pairs, allowing _trumpet_ to be recovered from the representation of _Miles Davis_ . Gurnee et al. (2026) applied the same averaging principle across prompts and token positions to construct J-Lens for reading concepts across contexts. J-Lens maps intermediate states into the final layer’s representation space and applies the model’s output mapping, revealing intermediate concepts omitted from answers in multi-hop reasoning. To further reduce noise in the averaged Jacobian, Yan et al. (2026) retained only the pairs of token positions with the largest Jacobian norms. Keeping the top 20% improved intermediate-concept recall on five of six tasks in Qwen3-8B. To improve readouts in early layers, Blank et al. (2026) introduced R-Lens, replacing ordinary gradients with coefficients computed using layer-wise relevance propagation. This reduced irrelevant tokens in the readouts and revealed some intermediate concepts earlier than J-Lens. 

The original J-Lens ranks individual vocabulary tokens (Gurnee et al., 2026). However, a concept’s name may span several tokens, and its representation may contain information beyond a single name token. To recover complete concept names, Gong et al. (2026) introduced Concept Lens, using token readouts and the input context to propose candidates. It obtains each candidate’s representation from a fixed prompt and scores it against the original hidden state. These representations support both multi-token concept readout and concept swaps. In VLMs, a visual concept can also be expressed through different names and related semantic content. Our proposed MC-Lens therefore constructs a set of vocabulary directions for each concept. Word-form selection collects alternative forms of its name, while greedy selection chooses directions that capture its representation, including directions for related concepts. We use these sets to read visual concepts and test their roles in downstream computation through counterfactual interventions. 

Reading a concept from an intermediate state does not establish that the model uses it in downstream computation. Yang et al. (2024) used gradients to estimate whether stronger recall of an intermediate entity would support the second step of two-hop reasoning. Across the tested relations, they found substantial evidence for entity recall and moderate evidence for its subsequent use. Gurnee et al. (2026) tested intermediate concepts by swapping their J- Lens coordinates with those of alternative concepts. These swaps redirected two-hop answers and, in separate experiments, changed answers about different attributes of the same entity. Zahedi et al. (2026) compared concept swaps at different token positions in two-hop capital questions. The intermediate entity, a state or country, was readable at both the city-name and final prompt positions, but swapping it at the city name redirected answers more often. To study the use of external evidence, Kawada and Kellis (2026) split the hidden state into the component reconstructed with J-Lens and the remaining component. They swapped each component between runs that accepted a supplied answer and runs that did not. In Llama and Qwen, swapping the reconstructed components preserved the rate of accepting a supplied answer, while swapping the remaining components reduced it. In this paper, we use counterfactual interventions to examine the role of visual concepts in VLM reasoning. We compare name- 

46 

token directions with broader concept direction sets and test the necessity and sufficiency of the selected information for correct answers. We also examine whether the same concept directions influence multiple downstream tasks and successive reasoning steps. 

Mechanistic interpretability studies have also examined how VLMs represent visual information and use it to answer questions. Fu et al. (2025) compared VLM answers with direct readouts from visual encoder features on the same tasks. These readouts achieved better task performance, and the relevant visual information remained accessible in the connector and decoder. To trace how visual information reaches the answer, Salazar et al. (2026) used activation patching between paired examples. They found that open-ended object recognition relied on image tokens, while spatial judgements used visual information transferred to question tokens. Krojer et al. (2026) introduced LatentLens to interpret visual tokens by comparing them with contextualised text representations. It retrieved descriptions of image regions even in early layers, where direct vocabulary projection was less informative. The authors also found that, during connector training, visual representations became interpretable first near the language model’s input and later in deeper layers. 

In this paper, we use our proposed MC-Lens to examine the development of cross-modal concept alignment and selective access during controlled vision-language alignment training. Our readouts show that concept accessibility improves early in training, while reliable selective access according to the question develops later. 

## **10 Conclusion** 

In this paper, we introduce MC-Lens to access concept information from intermediate visual and language states in a shared semantic space. Using MC-Lens, we examine concept accessibility and selective access, the role of concepts in downstream reasoning, the development of crossmodal alignment during training, and shared workspace functions across VLMs. Our work provides an experimental basis for studying GWT in multimodal artificial systems. It also opens a way to investigate how GWT can guide improvements in cross-modal alignment. Further investigation of the mechanisms that make selected information available to different downstream processes could deepen our understanding of workspace functions and contribute to research on machine consciousness. 

## **References** 

- Guillaume Alain and Yoshua Bengio. Understanding intermediate layers using linear classifier probes. arXiv preprint arXiv:1610.01644, 2016. URL `https://arxiv.org/abs/1610.01644` . 

- Jean-Baptiste Alayrac, Jeff Donahue, Pauline Luc, Antoine Miech, Iain Barr, Yana Hasson, Karel Lenc, Arthur Mensch, Katherine Millican, Malcolm Reynolds, Roman Ring, Eliza Rutherford, Serkan Cabi, Tengda Han, Zhitao Gong, Sina Samangooei, Marianne Monteiro, Jacob L. Menick, Sebastian Borgeaud, Andy Brock, Aida Nematzadeh, Sahand Sharifzadeh, Mikołaj Bińkowski, Ricardo Barreira, Oriol Vinyals, Andrew Zisserman, and Karén Simonyan. Flamingo: a visual language model for few-shot learning. In _Advances in Neural Information Processing Systems_ , volume 35, pages 23716– 23736, 2022. URL `https://proceedings.neurips.cc/paper_files/paper/2022/hash/ 960a172bc7fbf0177ccccbb411a7d800-Abstract-Conference.html` . 

- Andy Arditi, Oscar Obeso, Aaquib Syed, Daniel Paleka, Nina Panickssery, Wes Gurnee, and Neel Nanda. Refusal in language models is mediated by a single direction. In _Advances in Neural Information Processing Systems_ , volume 37, pages 136037–136083, 2024. doi: 10. 

47 

52202/079017-4322. URL `https://proceedings.neurips.cc/paper_files/paper/2024/ hash/f545448535dfde4f9786555403ab7c49-Abstract-Conference.html` . 

- Bernard J. Baars. Global workspace theory of consciousness: toward a cognitive neuroscience of human experience. In Steven Laureys, editor, _The Boundaries of Consciousness: Neurobiology and Neuropathology_ , volume 150 of _Progress in Brain Research_ , pages 45–53. Elsevier, 2005. doi: 10.1016/S0079-6123(05)50004-9. URL `https://doi.org/10.1016/ S0079-6123(05)50004-9` . 

- Bernard J. Baars and Stan Franklin. An architectural model of conscious and unconscious brain functions: Global Workspace Theory and IDA. _Neural Networks_ , 20(9):955–961, 2007. doi: 10.1016/j.neunet.2007.09.013. URL `https://doi.org/10.1016/j.neunet.2007.09.013` . 

- Shuai Bai, Yuxuan Cai, Ruizhe Chen, Keqin Chen, Xionghui Chen, Zesen Cheng, Lianghao Deng, Wei Ding, Chang Gao, Chunjiang Ge, Wenbin Ge, Zhifang Guo, Qidong Huang, Jie Huang, Fei Huang, Binyuan Hui, Shutong Jiang, Zhaohai Li, Mingsheng Li, Mei Li, Kaixin Li, Zicheng Lin, Junyang Lin, Xuejing Liu, Jiawei Liu, Chenglong Liu, Yang Liu, Dayiheng Liu, Shixuan Liu, Dunjie Lu, Ruilin Luo, Chenxu Lv, Rui Men, Lingchen Meng, Xuancheng Ren, Xingzhang Ren, Sibo Song, Yuchong Sun, Jun Tang, Jianhong Tu, Jianqiang Wan, Peng Wang, Pengfei Wang, Qiuyue Wang, Yuxuan Wang, Tianbao Xie, Yiheng Xu, Haiyang Xu, Jin Xu, Zhibo Yang, Mingkun Yang, Jianxin Yang, An Yang, Bowen Yu, Fei Zhang, Hang Zhang, Xi Zhang, Bo Zheng, Humen Zhong, Jingren Zhou, Fan Zhou, Jing Zhou, Yuanzhi Zhu, and Ke Zhu. Qwen3-VL technical report. arXiv preprint arXiv:2511.21631, 2025. URL `https://arxiv.org/abs/2511.21631` . 

- Nora Belrose, Igor Ostrovsky, Lev McKinney, Zach Furman, Logan Smith, Danny Halawi, Stella Biderman, and Jacob Steinhardt. Eliciting latent predictions from transformers with the Tuned Lens. arXiv preprint arXiv:2303.08112, 2023. URL `https://arxiv.org/abs/2303. 08112` . 

- Camila Blank, Agam Bhatia, and Neel Nanda. R-lens: Making J-lens more faithful on early layers. AI Alignment Forum, August 2026. URL `https://www.alignmentforum.org/posts/ nv8oedrnLXKRzNEL9/r-lens-making-j-lens-more-faithful-on-early-layers` . Published August 5, 2026. 

- Lenore Blum and Manuel Blum. A theory of consciousness from a theoretical computer science perspective: Insights from the Conscious Turing Machine. _Proceedings of the National Academy of Sciences_ , 119(21):e2115934119, 2022. doi: 10.1073/pnas.2115934119. URL `https://doi.org/10.1073/pnas.2115934119` . 

- Trenton Bricken, Adly Templeton, Joshua Batson, Brian Chen, Adam Jermyn, Tom Conerly, Nick Turner, Cem Anil, Carson Denison, Amanda Askell, Robert Lasenby, Yifan Wu, Shauna Kravec, Nicholas Schiefer, Tim Maxwell, Nicholas Joseph, Zac Hatfield-Dodds, Alex Tamkin, Karina Nguyen, Brayden McLean, Josiah E Burke, Tristan Hume, Shan Carter, Tom Henighan, and Christopher Olah. Towards monosemanticity: Decomposing language models with dictionary learning. _Transformer Circuits Thread_ , 2023. URL `https://transformer-circuits.pub/2023/monosemantic-features/index.html` . 

- Patrick Butlin, Robert Long, Eric Elmoznino, Yoshua Bengio, Jonathan Birch, Axel Constant, George Deane, Stephen M. Fleming, Chris Frith, Xu Ji, Ryota Kanai, Colin Klein, Grace Lindsay, Matthias Michel, Liad Mudrik, Megan A. K. Peters, Eric Schwitzgebel, Jonathan Simon, and Rufin VanRullen. Consciousness in artificial intelligence: Insights from the science of consciousness. arXiv preprint arXiv:2308.08708, 2023. URL `https://arxiv.org/abs/ 2308.08708` . 

48 

- Liang Chen, Haozhe Zhao, Tianyu Liu, Shuai Bai, Junyang Lin, Chang Zhou, and Baobao Chang. An image is worth 1/2 tokens after layer 2: Plug-and-play inference acceleration for large vision-language models. In _Computer Vision – ECCV 2024_ , Lecture Notes in Computer Science, pages 19–35. Springer, 2024. doi: 10.1007/978-3-031-73004-7_2. URL `https://doi. org/10.1007/978-3-031-73004-7_2` . 

- Chanwoo Chun, Alexandre Polo, and SueYeon Chung. Emergent manifold separability during reasoning in large language models. arXiv preprint arXiv:2602.20338, 2026. URL `https: //arxiv.org/abs/2602.20338` . 

- Stanislas Dehaene and Lionel Naccache. Towards a cognitive neuroscience of consciousness: basic evidence and a workspace framework. _Cognition_ , 79(1–2):1–37, 2001. doi: 10.1016/ S0010-0277(00)00123-2. URL `https://doi.org/10.1016/S0010-0277(00)00123-2` . 

- Stanislas Dehaene, Michel Kerszberg, and Jean-Pierre Changeux. A neuronal model of a global workspace in effortful cognitive tasks. _Proceedings of the National Academy of Sciences_ , 95 (24):14529–14534, 1998. doi: 10.1073/pnas.95.24.14529. URL `https://doi.org/10.1073/ pnas.95.24.14529` . 

- Stanislas Dehaene, Claire Sergent, and Jean-Pierre Changeux. A neuronal network model linking subjective reports and objective physiological data during conscious perception. _Proceedings of the National Academy of Sciences_ , 100(14):8520–8525, 2003. doi: 10.1073/pnas.1332574100. URL `https://doi.org/10.1073/pnas.1332574100` . 

- Stanislas Dehaene, Hakwan Lau, and Sid Kouider. What is consciousness, and could machines have it? _Science_ , 358(6362):486–492, 2017. doi: 10.1126/science.aan8871. URL `https: //doi.org/10.1126/science.aan8871` . 

- Matt Deitke, Christopher Clark, Sangho Lee, Rohun Tripathi, Yue Yang, Jae Sung Park, Mohammadreza Salehi, Niklas Muennighoff, Kyle Lo, Luca Soldaini, Jiasen Lu, Taira Anderson, Erin Bransom, Kiana Ehsani, Huong Ngo, YenSung Chen, Ajay Patel, Mark Yatskar, Chris Callison-Burch, Andrew Head, Rose Hendrix, Favyen Bastani, Eli VanderBilt, Nathan Lambert, Yvonne Chou, Arnavi Chheda, Jenna Sparks, Sam Skjonsberg, Michael Schmitz, Aaron Sarnat, Byron Bischoff, Pete Walsh, Chris Newell, Piper Wolters, Tanmay Gupta, Kuo-Hao Zeng, Jon Borchardt, Dirk Groeneveld, Crystal Nam, Sophie Lebrecht, Caitlin Wittlif, Carissa Schoenick, Oscar Michel, Ranjay Krishna, Luca Weihs, Noah A. Smith, Hannaneh Hajishirzi, Ross Girshick, Ali Farhadi, and Aniruddha Kembhavi. Molmo and PixMo: Open weights and open data for state-of-the-art vision-language models. In _Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition_ , pages 91–104, 2025. URL `https://openaccess.thecvf.com/content/CVPR2025/html/Deitke_Molmo_and_ PixMo_Open_Weights_and_Open_Data_for_State-of-the-Art_CVPR_2025_paper.html` . 

- Ailin Deng, Tri Cao, Zhirui Chen, and Bryan Hooi. Words or vision: Do visionlanguage models have blind faith in text? In _Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition_ , pages 3867–3876, 2025. URL `https://openaccess.thecvf.com/content/CVPR2025/html/Deng_Words_or_Vision_Do_ Vision-Language_Models_Have_Blind_Faith_in_CVPR_2025_paper.html` . 

- Benjamin Devillers, Léopold Maytié, and Rufin VanRullen. Semi-supervised multimodal representation learning through a global workspace. _IEEE Transactions on Neural Networks and Learning Systems_ , 36(5):7843–7857, 2025. doi: 10.1109/TNNLS.2024.3416701. URL `https://doi.org/10.1109/TNNLS.2024.3416701` . 

- Tom Fawcett. An introduction to ROC analysis. _Pattern Recognition Letters_ , 27(8):861–874, 2006. doi: 10.1016/j.patrec.2005.10.010. URL `https://doi.org/10.1016/j.patrec.2005. 10.010` . 

49 

- Zafeirios Fountas, Frederico Wieser, Martin Benfeghoul, Adnan Oomerjee, and Jun Wang. The global key-value workspace. Conference poster, Association for the Scientific Study of Consciousness (ASSC 2026), 2026. URL `https://gw-assc-2026-poster.pages.dev/` . 

- Stephanie Fu, Tyler Bonnen, Devin Guillory, and Trevor Darrell. Hidden in plain sight: VLMs overlook their visual representations. In _Conference on Language Modeling_ , 2025. URL `https://proceedings.colm.cc/paper_files/paper/2025/hash/ 0a4c7cdfc0a4eb1b13bb84a9b6220c37-Abstract-Conference.html` . 

- Atticus Geiger, Zhengxuan Wu, Christopher Potts, Thomas Icard, and Noah Goodman. Finding alignments between interpretable causal variables and distributed neural representations. In _Proceedings of the Third Conference on Causal Learning and Reasoning_ , volume 236 of _Proceedings of Machine Learning Research_ , pages 160–187. PMLR, 2024. URL `https://proceedings.mlr.press/v236/geiger24a.html` . 

- Gemma Team. Gemma 2: Improving open language models at a practical size. arXiv preprint arXiv:2408.00118, 2024. URL `https://arxiv.org/abs/2408.00118` . 

- Gemma Team. Gemma 3 technical report. arXiv preprint arXiv:2503.19786, 2025. URL `https: //arxiv.org/abs/2503.19786` . 

- Asma Ghandeharioun, Avi Caciularu, Adam Pearce, Lucas Dixon, and Mor Geva. Patchscopes: A unifying framework for inspecting hidden representations of language models. In _Proceedings of the 41st International Conference on Machine Learning_ , volume 235 of _Proceedings of Machine Learning Research_ , pages 15466–15490. PMLR, 2024. URL `https: //proceedings.mlr.press/v235/ghandeharioun24a.html` . 

- Xijie Gong, Zimeng Huang, and Tonghan Wang. Verbalizing multi-token concepts in LLMs. arXiv preprint arXiv:2608.31084, September 2026. URL `https://arxiv.org/abs/2608. 31084v2` . 

- Anirudh Goyal, Aniket Didolkar, Alex Lamb, Kartikeya Badola, Nan Rosemary Ke, Nasim Rahaman, Jonathan Binas, Charles Blundell, Michael Mozer, and Yoshua Bengio. Coordination among neural modules through a shared global workspace. In _International Conference on Learning Representations_ , 2022. URL `https://openreview.net/forum?id=XzTtHjgPDsT` . 

- Wes Gurnee, Nicholas Sofroniew, Adam Pearce, Mateusz Piotrowski, Isaac Kauvar, Runjin Chen, Anna Soligo, Paul Bogdan, Euan Ong, Rowan Wang, Ben Thompson, David Abrahams, Subhash Kantamneni, Emmanuel Ameisen, Joshua Batson, and Jack Lindsey. Verbalizable representations form a global workspace in language models. _Transformer Circuits Thread_ , July 2026. URL `https://transformer-circuits.pub/2026/workspace/index.html` . Published July 6, 2026. 

- Martin N. Hebart, Adam H. Dickter, Alexis Kidder, Wan Y. Kwok, Anna Corriveau, Caitlin Van Wicklin, and Chris I. Baker. THINGS: A database of 1,854 object concepts and more than 26,000 naturalistic object images. _PLoS ONE_ , 14(10):e0223792, 2019. doi: 10.1371/ journal.pone.0223792. URL `https://doi.org/10.1371/journal.pone.0223792` . 

- Evan Hernandez, Arnab Sen Sharma, Tal Haklay, Kevin Meng, Martin Wattenberg, Jacob Andreas, Yonatan Belinkov, and David Bau. Linearity of relation decoding in transformer language models. In _International Conference on Learning Representations_ , 2024. URL `https://proceedings.iclr.cc/paper_files/paper/2024/hash/ 2b6d7285306fe896fca9b2e9a02ff6ec-Abstract-Conference.html` . 

- Omri Kaduri, Shai Bagon, and Tali Dekel. What’s in the image? a deepdive into the vision of vision language models. In _Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition_ , pages 14549–14558, 2025. URL `https://openaccess.thecvf.com/content/CVPR2025/html/Kaduri_Whats_in_the_ Image_A_Deep-Dive_into_the_Vision_of_CVPR_2025_paper.html` . 

50 

- Sebastien Kawada and Manolis Kellis. Evidence integration in large language models. arXiv preprint arXiv:2609.04290, September 2026. URL `https://arxiv.org/abs/2609.04290v1` . 

- Simon Kornblith, Mohammad Norouzi, Honglak Lee, and Geoffrey Hinton. Similarity of neural network representations revisited. In _Proceedings of the 36th International Conference on Machine Learning_ , volume 97 of _Proceedings of Machine Learning Research_ , pages 3519–3529. PMLR, 2019. URL `https://proceedings.mlr.press/v97/kornblith19a.html` . 

- Benno Krojer, Shravan Nayak, Oscar Mañas, Vaibhav Adlakha, Desmond Elliott, Siva Reddy, and Marius Mosbach. LatentLens: Revealing highly interpretable visual tokens in LLMs. In _Proceedings of the 43rd International Conference on Machine Learning_ , volume 306 of _Proceedings of Machine Learning Research_ , pages 61171–61214. PMLR, 2026. URL `https: //proceedings.mlr.press/v306/krojer26a.html` . 

- Charles L. Lawson and Richard J. Hanson. _Solving Least Squares Problems_ , volume 15 of _Classics in Applied Mathematics_ . Society for Industrial and Applied Mathematics, 1995. doi: 10.1137/1.9781611971217. URL `https://doi.org/10.1137/1.9781611971217` . 

- Junnan Li, Dongxu Li, Silvio Savarese, and Steven Hoi. BLIP-2: Bootstrapping languageimage pre-training with frozen image encoders and large language models. In _Proceedings of the 40th International Conference on Machine Learning_ , volume 202 of _Proceedings of Machine Learning Research_ , pages 19730–19742. PMLR, 2023. URL `https://proceedings. mlr.press/v202/li23q.html` . 

- Tsung-Yi Lin, Michael Maire, Serge Belongie, James Hays, Pietro Perona, Deva Ramanan, Piotr Dollár, and C. Lawrence Zitnick. Microsoft COCO: Common objects in context. In _Computer Vision – ECCV 2014_ , volume 8693 of _Lecture Notes in Computer Science_ , pages 740–755. Springer, 2014. doi: 10.1007/978-3-319-10602-1_48. URL `https://doi.org/10. 1007/978-3-319-10602-1_48` . 

- Haotian Liu, Chunyuan Li, Qingyang Wu, and Yong Jae Lee. Visual instruction tuning. In _Advances in Neural Information Processing Systems_ , volume 36, pages 34892– 34916, 2023. URL `https://proceedings.neurips.cc/paper_files/paper/2023/hash/ 6dcf277ea32ce3288914faf369fe6de0-Abstract-Conference.html` . 

- Stéphane G. Mallat and Zhifeng Zhang. Matching pursuits with time-frequency dictionaries. _IEEE Transactions on Signal Processing_ , 41(12):3397–3415, 1993. doi: 10.1109/78.258082. URL `https://doi.org/10.1109/78.258082` . 

- Kevin Meng, David Bau, Alex Andonian, and Yonatan Belinkov. Locating and editing factual associations in GPT. In _Advances in Neural Information Processing Systems_ , volume 35, pages 17359–17372, 2022. URL `https://proceedings.neurips.cc/paper_files/paper/ 2022/hash/6f1d43d5a82a37e89b0665b33bf3a182-Abstract-Conference.html` . 

- Clement Neo, Luke Ong, Philip Torr, Mor Geva, David Krueger, and Fazl Barez. Towards interpreting visual information processing in vision-language models. In _International Conference on Learning Representations_ , 2025. URL `https://proceedings.iclr.cc/paper_files/ paper/2025/hash/900fb3439e4968df79a6f2bfedec49cd-Abstract-Conference.html` . 

- nostalgebraist. interpreting GPT: the Logit Lens. LessWrong, 2020. URL `https://www. lesswrong.com/posts/AcKRB8wDpdaN6v6ru/interpreting-gpt-the-logit-lens` . 

- Vedant Palit, Rohan Pandey, Aryaman Arora, and Paul Pu Liang. Towards vision-language mechanistic interpretability: A causal tracing tool for BLIP. arXiv preprint arXiv:2308.14179, 2023. URL `https://arxiv.org/abs/2308.14179` . 

51 

- Y. C. Pati, R. Rezaiifar, and P. S. Krishnaprasad. Orthogonal matching pursuit: recursive function approximation with applications to wavelet decomposition. In _Proceedings of 27th Asilomar Conference on Signals, Systems and Computers_ , pages 40–44. IEEE, 1993. doi: 10.1109/ACSSC.1993.342465. URL `https://doi.org/10.1109/ACSSC.1993.342465` . 

- Judea Pearl. _Causality: Models, Reasoning, and Inference_ . Cambridge University Press, 2 edition, 2009. doi: 10.1017/CBO9780511803161. URL `https://doi.org/10.1017/ CBO9780511803161` . 

- Alec Radford, Jong Wook Kim, Chris Hallacy, Aditya Ramesh, Gabriel Goh, Sandhini Agarwal, Girish Sastry, Amanda Askell, Pamela Mishkin, Jack Clark, Gretchen Krueger, and Ilya Sutskever. Learning transferable visual models from natural language supervision. In _Proceedings of the 38th International Conference on Machine Learning_ , volume 139 of _Proceedings of Machine Learning Research_ , pages 8748–8763. PMLR, 2021. URL `https: //proceedings.mlr.press/v139/radford21a.html` . 

- Israfel Salazar, Stella Frank, Dan Oneata, Desmond Elliott, and Constanza Fierro. Pathways of visual information flow in vision-language models. In _Advances in Neural Information Processing Systems_ , 2026. URL `https://arxiv.org/abs/2607.03358` . Accepted for presentation at NeurIPS 2026. 

- Dustin Schwenk, Apoorv Khandelwal, Christopher Clark, Kenneth Marino, and Roozbeh Mottaghi. A-OKVQA: A benchmark for visual question answering using world knowledge. In _Computer Vision – ECCV 2022_ , volume 13668 of _Lecture Notes in Computer Science_ , pages 146–162. Springer, 2022. doi: 10.1007/978-3-031-20074-8_9. URL `https://doi.org/10. 1007/978-3-031-20074-8_9` . 

- Mustafa Shukor and Matthieu Cord. Implicit multimodal alignment: On the generalization of frozen LLMs to multimodal inputs. In _Advances in Neural Information Processing Systems_ , volume 37, pages 130848–130886, 2024. URL `https://proceedings.neurips.cc/paper_ files/paper/2024/hash/ec3c79dc0c2b85532cfd1012a4aaa923-Abstract-Conference. html` . 

- Daniel J. Simons and Christopher F. Chabris. Gorillas in our midst: sustained inattentional blindness for dynamic events. _Perception_ , 28(9):1059–1074, 1999. doi: 10.1068/p281059. URL `https://doi.org/10.1068/p281059` . 

- Alexander Matt Turner, Lisa Thiergart, Gavin Leech, David Udell, Juan J. Vazquez, Ulisse Mini, and Monte MacDiarmid. Steering language models with activation engineering. arXiv preprint arXiv:2308.10248, 2023. URL `https://arxiv.org/abs/2308.10248` . 

- Pedro Urbina-Rodriguez, Zafeirios Fountas, Fernando E. Rosas, Jun Wang, Andrea I. Luppi, Haitham Bou-Ammar, Murray Shanahan, and Pedro A. M. Mediano. A brain-like synergistic core in LLMs drives behaviour and learning. arXiv preprint arXiv:2601.06851, 2026. URL `https://arxiv.org/abs/2601.06851` . 

- Rufin VanRullen and Ryota Kanai. Deep learning and the global workspace theory. _Trends in Neurosciences_ , 44(9):692–704, 2021. doi: 10.1016/j.tins.2021.04.005. URL `https://doi.org/ 10.1016/j.tins.2021.04.005` . 

- Zhiyu Wu, Xiaokang Chen, Zizheng Pan, Xingchao Liu, Wen Liu, Damai Dai, Huazuo Gao, Yiyang Ma, Chengyue Wu, Bingxuan Wang, Zhenda Xie, Yu Wu, Kai Hu, Jiawei Wang, Yaofeng Sun, Yukun Li, Yishi Piao, Kang Guan, Aixin Liu, Xin Xie, Yuxiang You, Kai Dong, Xingkai Yu, Haowei Zhang, Liang Zhao, Yisong Wang, and Chong Ruan. DeepSeek-VL2: Mixture-of-experts vision-language models for advanced multimodal understanding. arXiv preprint arXiv:2412.10302, 2024. URL `https://arxiv.org/abs/2412.10302` . 

52 

- Shi-Qi Yan, Kai-Xuan Ding, Chao-Hong Tan, Qian Chen, Wen Wang, Xiangang Li, and ZhenHua Ling. Short horizons and sparse concepts: a mathematical view of the readout in the J-lens. arXiv preprint arXiv:2608.25347, August 2026. URL `https://arxiv.org/abs/2608. 25347v1` . 

- Senqiao Yang, Yukang Chen, Zhuotao Tian, Chengyao Wang, Jingyao Li, Bei Yu, and Jiaya Jia. VisionZip: Longer is better but not necessary in vision language models. In _Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition_ , pages 19792–19802, 2025. URL `https://openaccess.thecvf.com/content/CVPR2025/html/Yang_VisionZip_ Longer_is_Better_but_Not_Necessary_in_Vision_Language_CVPR_2025_paper.html` . 

- Sohee Yang, Elena Gribovskaya, Nora Kassner, Mor Geva, and Sebastian Riedel. Do large language models latently perform multi-hop reasoning? In _Proceedings of the 62nd Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers)_ , pages 10210– 10229. Association for Computational Linguistics, 2024. doi: 10.18653/v1/2024.acl-long.550. URL `https://aclanthology.org/2024.acl-long.550/` . 

- Xiangning Yu, Zhuohan Wang, Linyi Yang, Haoxuan Li, Anjie Liu, Xiao Xue, Jun Wang, and Mengyue Yang. Causal sufficiency and necessity improves chain-of-thought reasoning. In _Advances in Neural Information Processing Systems_ , volume 38, 2025. doi: 10. 52202/085713-4204. URL `https://proceedings.neurips.cc/paper_files/paper/2025/ hash/b7870bd43b2d133a1ed95582ae5d82a4-Abstract-Conference.html` . 

- Nika Zahedi, Fangyi Zhu, and Anna Wu. MicroLens: Read, trace, and rewire the residual stream with two lenses. arXiv preprint arXiv:2611.13322, 2026. URL `https://arxiv.org/abs/2611. 13322` . 

53 

# **Appendix of MC-Lens** 

## **A Implementation and Experimental Details** 

### **A.1 Lens Fitting** 

We fit the lenses using multimodal examples from A-OKVQA (Schwenk et al., 2022). Following the J-Lens reference implementation (Gurnee et al., 2026), we exclude padding, the first 16 sequence positions and the final sequence position from the decoder position sets defined in Section 2.1. These exclusions apply to the intermediate decoder positions for L-Lens and the final-layer decoder positions for both lenses. We number Transformer blocks from zero and extract states after each block. 

We also fit lenses to intermediate states within the connector, including states before and after its linear transformations and activation functions. We follow Equation 5 with _m_ = _C_ . 

### **A.2 Greedy Selection for Interventions** 

We use greedy selection to construct concept direction sets for both state reconstruction (Section 3.2) and counterfactual interventions (Section 5). In the procedure described in Section 2.3, each iteration selects a vocabulary direction, refits the coefficients of all selected directions by NNLS, and updates the remaining difference. For interventions, we approximate the NNLS refit to reduce the cost of repeated coefficient fitting. At each iteration, we solve unconstrained least squares and set negative coefficients to zero before updating the remaining difference. 

### **A.3 Counterfactual Intervention Operators** 

We define four operators for editing decoder states to examine the effects of concept information on downstream answers. The source and target runs use inputs expressing the source and target concepts under the same question. At an edited layer _ℓ_ , let _h_<sup>_s_</sup> _ℓ_<sup>bethecurrentsourcestateand</sup> _h_<sup>_t_</sup> _ℓ_<sup>theuneditedtargetstateatthesamelayerandposition.Wewrite</sup><sup>_h′_</sup> _ℓ_<sup>fortheeditedsource</sup> state. When several layers are edited, the updates are applied in order of depth. For a vocabulary token _w_ , the raw vector is _ϕℓ,w_ = _Jℓ_<sup>_⊤uw_,where</sup><sup>_Jℓ_isthedecoderlensand</sup><sup>_uw_</sup> is the token’s unembedding vector. Its unit direction is _ϕ_<sup>¯</sup> _ℓ,w_ = _ϕℓ,w/∥ϕℓ,w∥_ 2. The superscript + denotes the Moore-Penrose pseudoinverse. 

**`PairSwap` .** `PairSwap` exchanges the source and target name-token coordinates within the source state, following Gurnee et al. (2026). Let _s_ and _t_ index the _F_ 0 name tokens for the source and target concepts, respectively. We use the raw vectors _ϕℓ,s_ and _ϕℓ,t_ , retaining their original lengths. The least-squares coordinates of _h_<sup>_s_</sup> _ℓ_<sup>alongthesetwovectorsare</sup> 



<!-- Start of picture text -->
=<br>� ϕℓ,s ϕℓ,t �+  hℓs . (S1)<br>� aast �<br><!-- End of picture text -->

The coordinates _as_ and _at_ may be negative. We exchange them and map the coordinate difference back into the state space: 



<!-- Start of picture text -->
h ′ ℓ =  hs ℓ + � ϕℓ,s ϕℓ,t − . (S2)<br>� �� aast � � aast ��<br><!-- End of picture text -->

The update preserves the component of _h_<sup>_s_</sup> _ℓ_<sup>orthogonal to the two directions.It exactly exchanges</sup> the coordinates when the directions are linearly independent. 

54 

**`SubRep` .** `SubRep` replaces the source state’s component in a selected subspace with the corresponding component of the target state. Let _Wℓ,s_ and _Wℓ,t_ be the token sets selected for the source and target concepts by word-form selection or greedy selection. We combine their tokens as _{w_ 1 _, . . . , wn}_ = _Wℓ,s ∪Wℓ,t_ . The unit directions form the columns of _Bℓ_ , and _Pℓ_ projects onto their span: 



<!-- Start of picture text -->
Bℓ = � ϕ ¯ ℓ,w 1 · · · ϕ ¯ ℓ,wn � , Pℓ =  BℓBℓ + . (S3)<br><!-- End of picture text -->

The complete state update is 



<!-- Start of picture text -->
h ′ ℓ = ( I − Pℓ ) hs ℓ +  Pℓht ℓ , (S4)<br><!-- End of picture text -->

where _I_ is the identity matrix. The update retains the source component orthogonal to the selected subspace and takes the component within that subspace from the matched target run. 

**`AbIn` .** `AbIn` removes the source concept component and injects a scaled mean of the target concept directions. For ablation, we collect the unit directions indexed by _Wℓ,s_ as the columns of _Bℓ_<sup>_s_.Theprojectorontotheirspanis</sup> 



<!-- Start of picture text -->
Pℓ s =  B ℓ s ( B ℓ s )+ . (S5)<br><!-- End of picture text -->

For injection, we average the unit directions indexed by _Wℓ,t_ : 



<!-- Start of picture text -->
1<br>vℓ t = � ϕ ¯ ℓ,w. (S6)<br>|Wℓ,t|<br>w∈Wℓ,t<br><!-- End of picture text -->

We use _vℓ_<sup>_t_withoutfurthernormalisation.Tosettheinjectionscale,let</sup><sup>_hs,_</sup> _ℓ_<sup>0</sup> denote the unedited source state at layer _ℓ_ and at the last position of the current prefix. We take the norm of its projection onto the source span: 



<!-- Start of picture text -->
rℓ =  ∥Pℓ shs, ℓ 0 ∥ 2 . (S7)<br><!-- End of picture text -->

The complete state update is 



<!-- Start of picture text -->
h ′ ℓ = ( I − P ℓ  s ) hs ℓ +  αrℓv ℓ t. (S8)<br><!-- End of picture text -->

The first term removes the source concept component, and the second adds the mean target direction with strength controlled by _α_ . We use _α_ = 0 _._ 5 for all `AbIn` comparisons in Figure 12. 

**`FullRep` .** `FullRep` replaces the entire source state with the unedited target state at the same layer and position: 



<!-- Start of picture text -->
h ′ ℓ =  ht ℓ . (S9)<br><!-- End of picture text -->

We use this operator as a control for replacing the full state, including components outside the selected concept directions. 

### **A.4 Estimating Workspace Boundaries** 

We manually estimate the workspace intervals shown in Section 6 by examining structural and readout changes across decoder layers. For Qwen and DeepSeek, changes in vocabularydirection geometry and effective dimensionality help identify the transition into the workspace. For Gemma, where these structural changes are less distinct, the entry estimates rely more on prediction agreement, concept readout and query-dependent selection. 

We place the end of the workspace at the transition towards the final output stage, where prediction agreement approaches its final-layer level. The readout and selection profiles used to choose these boundaries do not provide independent validation of their locations. 

55 

### **A.5 Vision-Language Alignment Training** 

We paired CLIP ViT-L/14-336 with Gemma-2-9B-it. We trained the gated MLP connector, the added visual-token embeddings and the visual padding embeddings for 12,000 steps on image-caption pairs from PixMo-Cap (Deitke et al., 2025). We evaluated caption next-token accuracy on held-out image-caption pairs, conditioning each prediction on the image and the preceding tokens of the reference caption. A prediction was counted as correct if it matched the corresponding reference token. 

## **B Supplementary Comparisons** 

### **B.1 Stability of J-Space Geometry across Fitting-Set Sizes** 

We examine whether the layerwise J-space organisation observed in Section 6.1 changes with the amount of data used to fit L-Lens. We fit L-Lens for Qwen3-VL-8B using 1, 5, 10, 100 and 1,000 prompts and compare vocabulary-direction geometry across decoder layers using CKA. 



<!-- Start of picture text -->
(A) n = 1 (B) n = 5 (C) n = 10 (D) n = 100 (E) n = 1000<br>34 1.0<br>17 0.5<br>0 0.0<br>0 17 34 0 17 34 0 17 34 0 17 34 0 17 34<br>Decoder layer Decoder layer Decoder layer Decoder layer Decoder layer<br>Decoder layer<br>J-space geometry similarity<br><!-- End of picture text -->

Figure S1: **Decoder J-space geometry across fitting-set sizes.** Each panel compares vocabulary-direction geometry across decoder layers of Qwen3-VL-8B using CKA, with L-Lens fitted on _n_ prompts. 

Figure S1 shows that the broad distinction between early and late decoder layers is visible even with a single fitting prompt. As the fitting set grows, the region of high similarity among early layers becomes clearer. With 100 prompts, the pattern already closely resembles that obtained with the 1,000 prompts used in the main analysis. The broad layerwise organisation is therefore preserved across the tested fitting-set sizes. 

### **B.2 Effects of Aggregation and Reference Centring on Visual Readout** 

We examine how aggregation across image-token positions and reference centring affect wholeimage object readout. Using the images from Section 3.3, we compare reading the mean imagetoken state with reading each position separately and retaining each vocabulary token’s highest score across positions. We evaluate both approaches with and without reference centring. 

Without reference centring, both approaches yield low Pass @10 (Table S1). Centring substantially improves object-name readout from the mean state, but reduces Pass @10 when each vocabulary token’s highest score is taken across positions. These results support using the centred mean state for whole-image object readout, as in Section 3.3. 

### **B.3 Effects of Intervention Depth and Window Width** 

We examine how intervention depth and window width affect the direct and one-hop tasks in Section 5.1. We apply `SubRep` with the greedy set _J_ @25 to country-related components within 

56 

Table S1: **Object-name readout with and without reference centring.** Both readouts use L-Lens at decoder layer D32 of Qwen3-VL-8B on the same 128 images without a text question. Pass @10 is the percentage of images for which at least one complete single-token word form of the target object’s name ranks among the top ten tokens. 

|Decoder readout|Uncentred|Centred|
|---|---|---|
|Mean image-token state|0.8%|69.5%|
|Highest score per token across positions|6.3%|1.6%|





<!-- Start of picture text -->
(A) Direct: target country (B) One-hop: target capital<br>100% 100%<br>End D27 End D27<br>75% 75%<br>50% End D15 50% End D15<br>25% 25%<br>0% 0%<br>D0 D5 D10 D15 D20 D25 D30 D34 D0 D5 D10 D15 D20 D25 D30 D34<br>Window end layer Window end layer<br>3 layers 5 layers 9 layers Estimated workspace Workspace entry Motor boundary<br>Target-answer rate Target-answer rate<br><!-- End of picture text -->

Figure S2: **Intervention depth and width affect downstream answers.** Curves show target-answer rates for **(A)** direct and **(B)** one-hop tasks under _J_ @25 + `SubRep` on 50 sourceto-target flag pairs in Qwen3-VL-8B. Each colour denotes a window width, and the horizontal axis gives the final edited layer. The coloured horizontal bars mark the span from the first to the last edited layer. 

windows of 3, 5 and 9 consecutive decoder layers. For each width, we vary the final edited layer and measure the target-answer rate. Comparing widths at the same final edited layer tests the effect of extending the intervention to earlier layers. 

Figure S2 shows that target-answer rates remain low at early window positions and rise mainly as the window end moves through the estimated workspace. For the direct task, wider windows produce an earlier rise, but all widths reach similarly high rates at late layers. For the one-hop task, wider windows retain a clear advantage even at late layers. At a fixed final edited layer near the end of the decoder, wider windows therefore provide a larger benefit for the one-hop task. 

57 

