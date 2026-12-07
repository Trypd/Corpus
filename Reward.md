**Sparse Reward Subsystem in Large Language Models** 

**Guowei Xu Mert Yuksekgonul James Zou** Tsinghua University Stanford University Stanford University 

# **Abstract** 

Recent studies show that LLM hidden states encode reward-related information, such as answer correctness and model confidence. However, existing approaches typically fit black-box probes on the full hidden states, offering little insight into how this information is structured across neurons. In this paper, we show that reward-related information is concentrated in a sparse subset of neurons. Using simple probing, we identify two types of neurons: value neurons, whose activations predict state value, and dopamine neurons, whose activations encode step-level temporal difference (TD) errors. Together, these neurons form a sparse reward subsystem within LLM hidden states. These names are drawn by analogy with neuroscience, where value neurons and dopamine neurons in the biological reward subsystem also encode value and reward prediction errors, respectively. We demonstrate that value neurons are robust and transferable across diverse datasets and models, and provide causal evidence that they encode reward-related information. Finally, we show applications of the reward subsystem: value neurons serve as effective predictors of model confidence, and dopamine neurons can function as a process reward model (PRM) to guide inference-time search. 

# **1 Introduction** 

In recent years, the reasoning capabilities of large language models (LLMs) have achieved significant breakthroughs, even surpassing humans in various mathematical and scientific tasks [39, 22]. Parallel to the continuous pursuit of higher performance, researchers seek to understand the underlying reasoning mechanisms of these models. Recent studies reveal that LLM hidden states encode rich reward-related information, which can be leveraged for weighted learning [35], predicting confidence and answer correctness [19, 16], detecting hallucinations [47], and performing implicit reasoning [10]. 

However, these approaches typically fit black-box probes on the full hidden states [6]: they demonstrate that reward-related information can be decoded, but do not characterize _how_ this information is structured within the hidden states. Understanding this matters both for mechanistic interpretability, as it clarifies whether reward signals are sparsely encoded, and for practical applications, since identifying a minimal set of responsible neurons can enable more lightweight and targeted applications. 

In this paper, we find that the ability of LLM hidden states to predict reward-related information can be attributed to the existence of a small subset of neurons. Using simple probing, we identify two types of neurons: _value neurons_ , whose activations predict the expected value of the current state, and _dopamine neurons_ , whose activations predict the TD error at each reasoning step. Together, these neurons form what we term a _reward subsystem_ within LLM hidden states. These names are drawn by analogy with neuroscience, where biological value neurons represent the subjective value of stimuli during decision-making [42, 36] and dopamine neurons encode reward prediction errors [38, 8, 14, 13]. 

We first provide motivation for why reward-related information may be sparse in LLM hidden states. Then, for value neurons, we show via pruning experiments that less than 1% of neurons suffice to predict state value, and establish their specificity as reward-related neurons through intervention 

Preprint. 

Table 1: Overview of the reward subsystem. We train probes on LLM hidden states to extract value and reward prediction error signals (Probing), identify sparse neuron subsets via pruning (Evaluation), and demonstrate potential applications (Application). 

|**Aspect**|**Value Neurons**|**Dopamine Neurons**|
|---|---|---|
|**Definition**|Encode value expectation.|Encode reward prediction error.|
|**Probing**(§3.1, §4.1)|_L_:E<br>��<br>_t_<sup>(</sup><sup>_γVl_(</sup><sup>_st_)</sup><sup>_−Vl_(</sup><sup>_st−_1))2�</sup>|_L_:E<br>��<br>_t_<sup>(</sup><sup>_Dl_(</sup><sup>_st_)</sup><sup>_−δt_)2�</sup>|
|**Evaluation**(§3.2, §4.2)|AUC(_V _<sup>_p_</sup><br>_l_ <sup>(</sup><sup>_s_0)</sup><sup>_, r_(</sup><sup>_sT_ )).</sup>|Spearman_r_(_D_<sup>_p_</sup><br>_l_ <sup>(</sup><sup>_st_)</sup><sup>_, δt_).</sup>|
|**Application**(§5.1, §5.2)|Model confidence prediction.|Intrinsic process reward model.|



experiments. For dopamine neurons, we show via analogous pruning that a similarly sparse subset encodes step-level TD errors, and visualize their activation patterns during reasoning, confirming that they exhibit peaks when the model makes unexpected progress and troughs when the model encounters errors. Finally, we show practical applications of these neurons: value neurons serve as effective predictors of model confidence, and dopamine neurons can function as a process reward model (PRM) to guide inference-time search. Table 1 provides a concise comparison of the two neuron types, with pointers to the corresponding sections. 

In summary, our key contributions are: 

1. We identify sparse value neurons that predict value information, establish their specificity as reward-related neurons through controlled interventions, and demonstrate their robustness across datasets, models, and layers. 

2. We identify sparse dopamine neurons that encode step-level TD errors, with activation patterns consistent with reward prediction error signals. 

3. We highlight applications of these neurons: value neurons can predict model confidence prior to generation, and dopamine neurons can function as an internal process reward model. 

# **2 Motivation** 

This section provides motivation for two questions: why autoregressive LLMs may contain neurons that can predict value and TD-error, and why such neurons may appear sparse. The arguments below are intended as motivation, not as rigorous proof. 

## **2.1 Why may reward subsystem exist in LLMs?** 

We view an autoregressive LLM _M_ as a policy over partial reasoning trajectories. The initial state is _s_ 0. At generation step _t_ , the model samples an action _at ∼M_ ( _· | st_ ) and updates the state as _st_ +1 = _st ⊕ at_ . Let _r_ ( _sT_ ) _∈{_ 0 _,_ 1 _}_ denote the terminal reward after the model completes a response. For a fixed model _M_ , the value of a partial reasoning step can be written as: 



<!-- Start of picture text -->
V M ( st ) = E M  [ r ( sT  )  | st ]  , (1)<br><!-- End of picture text -->

which is the expected probability that continuing generation from _st_ will eventually yield a correct answer. 

A useful motivation comes from maximum-entropy reinforcement learning. In the soft-optimal setting, the optimal policy and optimal soft _Q_ -function satisfy 



<!-- Start of picture text -->
π ∗ ( a | s ) = exp( Q∗ ( s, a ) /τ ) , Z ( s ) = � exp( Q ∗ ( s, a ′ ) /τ ) , (2)<br>Z ( s ) a ′<br><!-- End of picture text -->

or equivalently, 



<!-- Start of picture text -->
log  π ∗ ( a | s ) = Q∗ ( s, a ) − log  Z ( s ) = Q∗ ( s, a )  − V ∗ ( s ) . (3)<br>τ τ<br><!-- End of picture text -->

2 

where _V_<sup>_∗_</sup> ( _s_ ) is the value function. These equations show that a high-quality policy is tightly coupled with value functions. Since LLMs are strong policy models that approximate _π_<sup>_∗_</sup> , it follows that their internal representations may also encode value information. 

## **2.2 Why may these neurons be sparse?** 

**Feasibility.** Information theory shows that a small number of coordinates can, in principle, suffice to encode value information. Let _R_ = _r_ ( _sT_ ) denote the binary terminal reward obtained by completing a trajectory from the current state, and let _h_ = _h_ ( _st, l_ ) denote the hidden state at layer _l_ . For predicting _R_ from _h_ , the posterior probability 



<!-- Start of picture text -->
η ( h ) =  P ( R  = 1  | h ) (4)<br><!-- End of picture text -->

is a sufficient scalar summary for binary prediction. By Bayes’ rule, 



<!-- Start of picture text -->
p ( h | R  = 1) P ( R  = 1)<br>P ( R  = 1  | h ) = (5)<br>p ( h | R  = 1) P ( R  = 1) +  p ( h | R  = 0) P ( R  = 0) .<br><!-- End of picture text -->

Equivalently, 



<!-- Start of picture text -->
P ( R  = 1  | h ) =  σ log p ( h | R  = 1) , (6)<br>� p ( h | R  = 0) + log P P ( ( R R  = 1  = 0) ) �<br><!-- End of picture text -->

where _σ_ is the sigmoid function. Thus, for Bayes-optimal prediction of the binary terminal reward, the relevant information in _h_ can in principle be summarized by the scalar log-likelihood ratio 



<!-- Start of picture text -->
T ( h ) = log p ( h | R  = 1) (7)<br>p ( h | R  = 0) .<br><!-- End of picture text -->

This argument shows that the reward-relevant information needed for terminal correctness prediction can be low-dimensional in principle. The same applies to TD-error prediction, since _δt_ is also a scalar. Therefore, a small number of hidden neurons can be sufficient, in principle, to preserve most of the value and TD-error information. 

**Realization.** The superposition hypothesis [17] offers a principled explanation for why lowdimensional reward-related information may be realized as a sparse set of neurons. Specifically, the hypothesis suggests that features that are frequent and high-importance during training tend to receive dedicated, sparse representations. Value and TD-error information is useful throughout reasoning, as they summarize whether a partial trajectory is likely to succeed and whether a newly generated step improves that trajectory. Therefore, the superposition hypothesis predicts that such information is likely to be encoded sparsely. To be clear, this argument does not prove that these neurons must be sparse. However, in the experiments that follow, we find that these neurons indeed occupy less than 1% of the total neurons, consistent with the prediction of the superposition hypothesis. 

# **3 Sparse Value Neurons in Large Language Models** 

In this section, we first introduce value neurons, a sparse subset of neurons whose activations encode the model’s expected value of the current state. 

## **3.1 Training a Value Probe** 

Consider an autoregressive LLM _M_ . The initial state for generation is defined as _s_ 0. During the generation process, the LLM produces tokens sequentially. At each step _t_ , an action is sampled such that _at ∼M_ ( _·|st_ ), and the subsequent state is updated as _st_ +1 = _st ⊕ at_ . Suppose the model generates a total of _T_ new tokens. Given that modern decoder-only LLMs consist of multiple Transformer blocks, each hidden layer produces a corresponding representation for every state _st_ . We denote the hidden state at the _l_ -th layer and _t_ -th step as _h_ ( _st, l_ ). 

To extract the reward information embedded within these representations, we introduce a value probe _V_ . Following [51], we employ a two-layer multi-layer perceptron (MLP) with ReLU activation. The input dimension matches the dimensionality of the LLM’s _l_ -th layer hidden states, while the output is a scalar representing the predicted reward. After computing _h_ ( _st, l_ ), we feed it into _V_ to obtain 

3 

the value prediction output _V_ ( _h_ ( _st, l_ )). For brevity, we define _Vl_ ( _st_ ) = _V_ ( _h_ ( _st, l_ )). The probe is optimized using temporal difference (TD) learning. Let _r_ ( _sT_ ) be the final binary reward received. Given a discount factor _γ_ , the TD error _δt_ is defined as: 



<!-- Start of picture text -->
if  t  =  T + 1<br>δt = (8)<br>� rγV ( slT ( ) st − )  −VlV ( sl ( Ts  ) t−, 1) , otherwise .<br><!-- End of picture text -->

We conduct a layer-wise analysis to investigate the characteristics of the value neurons. For a given layer _l_ and a training dataset _DT_ , our objective for the value probe is to minimize the expected TD error over the distribution of generated sequences: 



<!-- Start of picture text -->
L TD( l ) = E s 0 ∼DT ,st∼M ( ·|st− 1) � δt 2 . (9)<br>� Tt =1 +1 �<br><!-- End of picture text -->

In Appendix A, we illustrate the advantages of utilizing the TD error training objective compared to training exclusively on the final reward. 

## **3.2 Identifying Value Neurons** 

Once the value probe is trained, we evaluate its performance on a validation dataset _DV_ . During evaluation, we measure the predicted value _Vl_ ( _s_ 0) directly from the hidden state at the initial input position _s_ 0. This allows us to detect whether the value neurons have already formed an assessment of the potential reward before any tokens of the answer are generated. 

Specifically, we evaluate the correlation between _Vl_ ( _s_ 0) and _r_ ( _sT_ ). Higher correlation indicates better predictive capability. We utilize _AUC_ ( _Vl_ ( _s_ 0) _, r_ ( _sT_ )), the Area Under the Receiver Operating Characteristic (AUC), as our metric. 

To substantiate the existence of sparse value neurons, we must demonstrate a small subset of the hidden states maintains sufficient predictive power regarding the value, so we perform pruning experiments. Assume the input dimensionality of our value probe is _N_ . We introduce a pruning ratio _p_ . We prune _pN_ of these input dimensions, feeding only the most significant (1 _− p_ ) _N_ dimensions into the value probe. To prune the network, we calculate the _L_ 1 norm of the weights connecting the input dimensions to the neurons in the first hidden layer and prune the input dimensions that correspond to the smallest _L_ 1 weight norms, constructing a pruned value probe _Vl_<sup>_p_.</sup> 

We then plot the relationship between _AUC_ ( _Vl_<sup>_p_(</sup><sup>_s_0)</sup><sup>_, r_(</sup><sup>_sT_)) and the pruning ratio</sup><sup>_p_.If the AUC</sup> curve remains stable as _p_ increases, it provides strong evidence for the existence of value neurons. 

## **3.3 Empirical Evidence** 

We provide an illustrative example using the curves from layers 2–4 of the Qwen-2.5-14B-SimpleRLZoo [46] model on the GSM8K [12] and MATH500 [32] datasets. For detailed hyperparameters, please refer to Appendix B. As illustrated in Figure 1, the AUC curves do not exhibit a significant decline as pruning proceeds, which indicates that the value probe can effectively estimate the value of the current state by relying on a very small fraction (less than 1%) of the total neurons. These specific neurons are designated as _value neurons_ . 

In Appendix D, we systematically verify the robustness of value neurons. Specifically, we validate the existence of sparse value neurons across benchmarks including MATH500 [32], ARC [11], MBPP+ [4] (coding), and IFEval [50] (general instruction-following), and across models including Qwen3.5-0.8B [43], Phi-3.5-mini-instruct [1], Llama-3.1-8B-Instruct [20], and Qwen-2.5-14BSimpleRL-Zoo [46], confirming that value neurons consistently emerge at various layers. 

We also note that the experiments in this section evaluate value neurons at the initial input position _s_ 0, which is inherently challenging and results in moderate absolute AUC values. In Appendix I, we conduct analysis at the final response position _sT_ and observe the AUC remains mostly stable above 0.8, confirming that value neurons encode reward information throughout the generation process. 

## **3.4 Intervention Experiments: Value Neurons are Specifically Reward-Related** 

The probing results above show that value neuron activations _correlate_ with reward information. A natural follow-up question is whether these neurons are _specifically_ reward-related. We address this through a series of intervention experiments. 

4 



<!-- Start of picture text -->
GSM8K MATH 500<br>1.0 1.0<br>0.8 0.8<br>0.6 0.6<br>0.4 0.4<br>0.2 Layer 2 0.2 Layer 2<br>Layer 3 Layer 3<br>0.0 Layer 4 0.0 Layer 4<br>0.0 0.2 0.4 0.6 0.8 1.0 0.0 0.2 0.4 0.6 0.8 1.0<br>Prune Ratio Prune Ratio<br>AUC AUC<br><!-- End of picture text -->

Figure 1: AUC curves for layers 2–4 of the Qwen-2.5-14B-SimpleRL-Zoo model on the GSM8K and MATH500 datasets. The curves indicate that the value probe can accurately predict the value by relying on only a very small number of value neurons. Shaded regions indicate uncertainty. 

We select the Qwen-2.5-7B-SimpleRL-Zoo model, zero out the activations of the top 1% of value neurons in specific layers, and then measure the resulting performance drop on the MATH500 dataset. We compare against four baselines: (1) **Random** : randomly zeroing out the same proportion of neurons; (2) **Magnitude** : zeroing out the top 1% of neurons with the largest absolute weights in the MLP `down_proj` layer; (3) **Wanda** [40]: zeroing out the top 1% of neurons selected by Wanda; and (4) **NTP Neurons** : training a probe with a reward-unrelated objective (next-token prediction) using the same architecture and pruning procedure, then zeroing out its top 1% neurons. 

Table 2: Intervention results for the Qwen-2.5-7B-SimpleRL-Zoo model on the MATH500 dataset. Performance is measured by accuracy (%) after zeroing out a 1% subset of neurons in a single layer. The original accuracy is 75.2%. 

|**Layer**|**Value Neurons**|**Random**|**NTP Neurons**|**Magnitude**|**Wanda**|
|---|---|---|---|---|---|
|2|37.0 (-38.2)|77.0 (+1.8)|76.4 (+1.2)|74.6 (-0.6)|74.8 (-0.4)|
|3|13.6 (-61.6)|73.4 (-1.8)|76.8 (+1.6)|61.6 (-13.6)|48.2 (-27.0)|
|4|29.4 (-45.8)|73.8 (-1.4)|77.4 (+2.2)|75.4 (+0.2)|67.0 (-8.2)|
|5|1.2 (-74.0)|74.4 (-0.8)|75.2 (+0.0)|75.0 (-0.2)|73.4 (-1.8)|
|Avg|20.3(-54.9)|74.6(-0.6)|76.4(+1.2)|71.6(-3.6)|65.8(-9.4)|



As shown in Table 2, zeroing out value neurons causes catastrophic degradation, far exceeding Magnitude and Wanda, so value neurons are not simply structurally important neurons. Additionally, zeroing out NTP neurons has no effect, and the overlap between value neurons and NTP neurons is only 0.7% (random baseline: 0.5%), indicating that the value neurons identified by the reward-trained probe occupy distinct positions from those identified by a reward-unrelated probe. 

We also show in Appendix H that zeroing out value neurons in earlier layers causes dopamine neurons in subsequent layers to lose their TD error predicting abilities, while zeroing out the same number of random neurons has minimal effect. This further supports that these neurons form a functionally coherent subsystem organized around reward signals. 

In summary, the intervention experiments establish three levels of evidence: (1) _Necessity_ : value neurons are critical for reasoning performance. (2) _Specificity_ : value neurons are specifically associated with reward signals. (3) _Functional coherence_ : disrupting value neurons in earlier layers impairs the reward subsystem in subsequent layers. 

## **3.5 Transferability of the Value Neurons Across Different Datasets and Models** 

If value neurons are an intrinsic property of LLMs, their positions should remain consistent across datasets and models. To test this, we compute the Intersection over Union (IoU) of value neurons identified on any two datasets at a given pruning ratio, and compare against a uniform selection baseline (derivation in Appendix C). Using layer 3 of Qwen-2.5-14B-SimpleRL-Zoo, we compute pairwise IoU curves across three datasets (GSM8K, MATH500, ARC). As shown in Figure 2, IoU consistently exceeds the random baseline and increases sharply as the pruning ratio approaches 1, 

5 



<!-- Start of picture text -->
Transferability Across Datasets Transferability Across Models<br>1.0 1.0<br>0.8 0.8<br>0.6 0.6<br>0.4 0.4<br>0.2 GSM8K vs MATH500 0.2 Layer 2<br>GSM8K vs ARC Layer 3<br>MATH500 vs ARC Layer 4<br>0.0 Random Baseline 0.0 Random Baseline<br>0.0 0.2 0.4 0.6 0.8 1.0 0.0 0.2 0.4 0.6 0.8 1.0<br>Prune Ratio Prune Ratio<br>IoU IoU<br><!-- End of picture text -->

Figure 2: IoU as a function of the pruning ratio. The IoU values for value neurons across different datasets and models are significantly higher than the random baseline. 

indicating that the most critical value neurons are highly stable across tasks. Additional results are provided in Appendix E. 

We further investigate whether value neuron positions are preserved across models fine-tuned from the same base model. We compare layers 2–4 of Qwen-2.5-7B-SimpleRL-Zoo and Qwen2.5-7BPPO-Zero (both derived from Qwen-2.5-7B via RLVR), using value probes trained on MATH500. As shown in Figure 2, the IoU remains consistently above the random baseline, suggesting that value neurons are transferable across different models derived from the same base model. 

# **4 Sparse Dopamine Neurons in Large Language Models** 

In this section, we first introduce dopamine neurons, a sparse subset of neurons whose activations encode temporal-difference (TD) reward prediction errors. 

## **4.1 Training a Dopamine Probe** 

Given a problem, the model is initialized with state _s_ 0 as defined in Section 3. The model generates a response _y_ which is segmented into _P_ paragraphs _y_ = ( _c_ 1 _, c_ 2 _, . . . , cP_ ). The state at paragraph boundary _t_ is then defined as _st_ = _s_ 0 _⊕ c_ 1 _⊕ c_ 2 _⊕· · · ⊕ ct_ . For each paragraph boundary, we estimate the value function _V_<sup>ˆ</sup> ( _st_ ) by using Monte Carlo estimation to generate _K_ independent rollout completions from state _st_ . At the terminal boundary, we set _V_<sup>ˆ</sup> ( _sP_ ) = _r_ ( _sP_ ). The TD-error at paragraph _t_ quantifies the unexpected change in reward: 



<!-- Start of picture text -->
δt =  γ V ˆ  ( st )  − V ˆ  ( st− 1) , t  = 1 ,  2 , . . . , P, (10)<br><!-- End of picture text -->

where _γ ∈_ [0 _,_ 1] is the discount factor. A positive _δt_ indicates that paragraph _ct_ increases the expected probability of arriving at a correct answer, while a negative _δt_ indicates a detrimental reasoning step. 

To extract the RPE information encoded in hidden states, we introduce a dopamine probe _D_ , parallel in architecture to the value probe. For paragraph _t_ , we define _h_<sup>˜</sup> ( _st, l_ ) as the normalized hidden state in layer _l_ (see Appendix F for details). The probe prediction is _Dl_ ( _st_ ) = _D_ ( _h_<sup>˜</sup> ( _st, l_ )). The probe is trained to minimize: 



<!-- Start of picture text -->
L dopamine( l ) = E s 0 ∼DT � ( Dl ( st )  − δt ) 2 . (11)<br>� t =1 P �<br><!-- End of picture text -->

To focus on steps where meaningful reward changes occur, we retain only paragraphs satisfying _|δt| >_ 0 _._ 3 during training. The same threshold is applied during evaluation. 

## **4.2 Identifying Dopamine Neurons** 

Once trained, we identify dopamine neurons via the same L1-norm pruning procedure used for value neurons. We introduce a pruning ratio _p_ and construct a pruned probe _Dl_<sup>_p_.We evaluate the pruned</sup> probe on the validation set _DV_ via the Spearman correlation coefficient _r_ ( _Dl_<sup>_p_(</sup><sup>_st_)</sup><sup>_,δt_)between</sup> predicted and MC-estimated TD errors. If this metric remains stable as _p_ increases, it provides strong evidence that a small subset of neurons is sufficient to encode step-level reward prediction errors. 

6 



<!-- Start of picture text -->
(a) Positive Surprise (b) Negative Surprise<br>Denali and Nate work for a dog walking business and are paid for each dog  Let p(x) be a polynomial of degree 5 such that<br>they walk. Denali is responsible for 16 dogs and Nate is responsible for 12  p(n) = n / (n^2 – 1) for n = 2, 3, 4, … , 7.  Find p(8).<br>dogs. Under the company’s new policy, they will be assigned or unassigned<br>new dogs in groups of x dogs. The ratio of Denali’s pay to Nate’s pay would<br>be the same if Denali started walking 4x more dogs and Nate stayed at 12<br>dogs or if x of Nate’s dogs were reassigned to Denali. Find x if x≠0.<br>Trough<br>Peak<br>To find p(8) for the polynomial p(x) of degree 5 such that p(n) = n / (n^2 - 1)<br>for n = 2, 3, 4, 5, 6, 7, we can use the concept of Lagrange interpolation.<br>However, there is a more elegant approach using polynomial properties.<br>First, let's define a new polynomial q(x) = (x^2 - 1)p(x) - x. The polynomial<br>To solve for x, we need to set up equations based on the given conditions  q(x) is of degree 7 because (x^2 - 1)p(x) is of degree 7 (degree 2 from x^2 -<br>and then solve for x. …….. 1 and degree 5 from p(x)). We know that for n = 2, 3, 4, 5, 6, 7,<br>Condition 1: Denali walks 4x more dogs, and Nate stays at 12 dogs q(n) = (n^2 - 1)p(n) - n = (n^2 - 1) * (n / (n^2 - 1)) - n = n - n = 0.<br>… So, q(x) has roots at x = 2, 3, 4, 5, 6, 7. Since q(x) is a polynomial of degree<br>Condition 2: x of Nate's dogs are reassigned to Denali 7, we can write it as<br>… q(x) = c(x - 2)(x - 3)(x - 4)(x - 5)(x - 6)(x - 7)(x - r)<br>Setting the Ratios Equal for some constant c and some root r. To find c and r, we can use the fact that<br>Since the ratio of Denali's pay to Nate's pay is the same in both scenarios ,  p(x) is a polynomial of degree 5, so (x^2 - 1)p(x) is a polynomial of degree<br>we set the two expressions for R equal to each other: (16 + 4x) / 12 = (16 +  7. Therefore, q(x) must be of the form given above. We need to determine c<br>x) / (12 - x) and r.  We can find c by considering the leading coefficients. The leading<br>Solving the Equation Key Observation term of (x^2 - 1)p(x) is x^7 (since the leading term of p(x) is ax^5 for some<br>… constant a), and the leading term of x is just x. Therefore, the leading term of<br>This gives us two solutions: 4x = 0 or 5  -  x = 0 q(x) is x^7,  which matches the form c(x - 2)(x - 3)(x - 4)(x - 5)(x - 6)(x -<br>Since x ≠ 0, we have: 5 - x = 0 7)(x - r). The leading coefficient of (x - 2)(x - 3)(x - 4)(x - 5)(x - 6)(x - 7)(x -<br>x = 5 r) is 1, so c = 1. Thus, …<br>Thus, the value of x is: 5 Logical Flaw<br>QUESTION QUESTION<br>RESPONSE<br>RESPONSE<br><!-- End of picture text -->

Figure 3: Dopamine neurons encode information regarding the model’s prediction error for the current state. (a) **Positive Surprise:** The model initially lacks confidence in answering the problem but ultimately provides the correct solution. This neuron exhibits two significant peaks when the model identifies a critical logical step and subsequently derives the final key result. (b) **Negative Surprise:** Conversely, the model begins with high confidence but fails to solve the problem correctly. The neuron displays a distinct trough at the exact moment a logical flaw occurs. 

## **4.3 Empirical Evidence** 



<!-- Start of picture text -->
Qwen2.5-7B-RL Qwen2.5-14B-RL<br>0.4 0.4<br>0.3 0.3<br>0.2 0.2<br>0.1 0.1<br>Layer 20 Layer 15<br>Layer 21 Layer 16<br>0.0 Layer 22 0.0 Layer 17<br>0.0 0.2 0.4 0.6 0.8 1.0 0.0 0.2 0.4 0.6 0.8 1.0<br>Prune Ratio Prune Ratio<br>Spearman  Spearman<br><!-- End of picture text -->

Figure 4: Spearman correlation curves for Qwen-2.5-7B/14B-SimpleRL-Zoo on MATH500. 

Our experiments utilize the Qwen-2.5-7B/14B-SimpleRL-Zoo models. The probes are trained and evaluated on the MATH500 dataset. Please refer to Appendix B for details. 

As illustrated in Figure 4, the Spearman correlation curves remain largely invariant across a wide range of pruning ratios. This demonstrates that the information necessary for signaling reward prediction errors is concentrated within a set of sparse neurons. We identify these as _dopamine neurons_ , as they encode reward prediction errors. 

## **4.4 Visualization Results** 

We illustrate the behavior of dopamine neurons using the 1517-th neuron in layer 5 as an example. In Appendix G, we provide additional visualization cases. As shown in Figure 3, in the positive 

7 

surprise case (a), the model initially lacks confidence but ultimately solves the problem correctly. The neuron exhibits sharp activation peaks at the moments when the model identifies critical logical steps. In the negative surprise case (b), the model begins with high confidence but commits an error mid-reasoning, and the neuron displays a trough at the exact moment the logical flaw occurs. These patterns confirm that dopamine neuron activations closely track TD errors during inference. 

# **5 Applications** 

## **5.1 Applications of Value Neurons: Predicting Model Confidence** 

Since value neurons encode value information before any response tokens are generated, they can serve as a lightweight confidence estimator. This is practically valuable. For instance, modern reasoning models produce very long responses, so gauging confidence beforehand enables adaptive strategies such as dynamically allocating compute based on the initial confidence level. 

We compare against four baselines across four models (Llama-3.1-8B, Phi-3.5-mini, Gemma-3-4B, Qwen3.5-0.8B) and two benchmarks (MATH500, ARC): LCD [9], which trains a linear probe on the full hidden state; Verbal Confidence, which prompts the model to output its confidence directly; Token Confidence, which uses the next-token log probability at the question position; and Question Length as a simple proxy. For our method, AUC values are obtained at the optimal pruning ratio and averaged across layers 2–4. Baseline configurations are detailed in Appendix J. 

As shown in Table 3, value neurons achieve the highest average AUC. This demonstrates that a sparse set of value neurons carries informative model confidence signals. 

Table 3: Comparison of AUC for different confidence prediction methods across models and benchmarks. Higher is better. **Bold** denotes the best performing method per model. 

|**Model**<br>**Va**|**lue Neurons**|**LCD [9]**|**Verbal Conf.**|**Token Conf.**|**Question Len.**|
|---|---|---|---|---|---|
|**_MATH500_**||||||
|Llama-3.1-8B|**0.69**|0.64|**0.69**|0.54|0.63|
|Phi-3.5-mini|**0.73**|0.63|0.54|0.41|0.62|
|Gemma-3-4B|**0.72**|0.65|0.62|0.41|0.71|
|Qwen3.5-0.8B|0.71|0.70|0.41|0.56|**0.77**|
|**_ARC_**||||||
|Llama-3.1-8B|**0.66**|0.56|0.55|0.49|0.55|
|Phi-3.5-mini|**0.63**|0.54|0.29|0.46|0.54|
|Gemma-3-4B|**0.59**|0.50|0.47|0.44|0.49|
|Qwen3.5-0.8B|**0.63**|0.54|0.55|0.50|0.65|
|**Average**|**0.67**|0.60|0.52|0.48|0.62|



## **5.2 Applications of Dopamine Neurons: Process Reward Model** 

Since dopamine neurons encode step-level reward prediction errors, their activations can be directly leveraged to score individual reasoning steps, functioning as a Process Reward Model (PRM). To evaluate this, we employ a guided search procedure: at each paragraph boundary, the model generates _K_ = 4 candidate responses, each is scored by the PRM, and the highest-scoring candidate is selected as the next reasoning step. This procedure repeats until the model produces a final answer. 

We compare the dopamine probe against three baselines on the validation subset of MATH500 using the Qwen-2.5-7B-SimpleRL-Zoo model. **Greedy** decoding uses _K_ = 1 with temperature zero. **Random** selects randomly among the _K_ candidates. For **Implicit PRM** , motivated by the theoretical result that KL-constrained RL yields _π_<sup>_∗_</sup> _∝ π_ ref exp( _r/β_ ) [37, 45], we use log _π_ RL _−_ log _π_ base as an approximation to the step-level reward. In our method, we use the predicted value of the dopamine probe as the process reward. All experiments are averaged over three random seeds. 

As shown in Table 4, using the dopamine neuron predictions as a process reward signal improves the model’s reasoning performance, demonstrating dopamine neurons can be applied to guide reasoning. 

8 

Table 4: Comparison of accuracy <u>(%) on MATH500 for different methods.</u> 

|**Method**|Greedy|Random|Implicit PRM|Dopamine Neurons (Ours)|
|---|---|---|---|---|
|**Accuracy**|72.2|72.2|75.0|**77.8**|



# **6 Related Work** 

## **6.1 Probing Methods in Large Language Models** 

Probing methods serve as powerful tools for investigating and interpreting the internal characteristics of Large Language Models (LLMs) and have been extensively utilized within the research community [3, 27, 2, 24]. No-answer-needed [9] demonstrated that linear probes can be trained to predict the correctness of a model’s forthcoming answer. Expanding beyond linear analysis, [15] introduced a polar probe designed to extract syntactic relations by analyzing both the distance and direction between word embeddings. Probing has also been instrumental in assessing the veracity of generated content. [34] found that LLMs linearly represent the truth or falsehood of factual statements. This is supported by [25], who noted that LLM hidden states are highly predictive of factuality in long-form natural language generation, and that such information can be efficiently extracted at inference time using a lightweight probe. [31] employed lightweight MLP probes to perform nonlinear modeling of high-level hidden states for token-level hallucination detection. [18] identified that a sparse subset of neurons within LLMs can reliably predict the occurrence of hallucinations. Furthermore, [26] observed that simple probing methods demonstrate superior generalization on Out-of-Distribution (OOD) tasks compared to Sparse Autoencoders (SAEs). Following [51], our study employs a twolayer MLP network as our probing model to maintain simplicity while capturing the necessary reward signals. 

## **6.2 Reward Modeling Based on LLM Internal Representations** 

Recent studies have investigated the extraction of reward signals from the internal representations of LLMs [30]. Anthropic proposed a value head to predict whether models can answer questions correctly [28]. [7] utilized a purely unsupervised approach to discover latent knowledge within the internal activations of a language model, enabling the accurate answering of yes-no questions using only model activations. [48] utilized tools from mechanistic interpretability to analyze model activations, employing Sparse Autoencoders (SAEs) to map high-dimensional hidden states onto interpretable semantic features. Similarly, the RISE framework [33] proposed simultaneously enhancing a model’s problem-solving and self-verification capabilities within a single training process, requiring the model to generate both a solution and a corresponding evaluative score. Furthermore, [49] introduced Reinforcement Learning from Internal Feedback (RLIF), a framework that enables LLMs to learn from intrinsic signals in the absence of external rewards. Similarly, LaSeR [44] found that a last-token self-rewarding score can guide the reinforcement learning process. [16] observed that the latent thoughts leading to correct versus incorrect answers exhibit highly distinguishable patterns, allowing a latent classifier to predict answer correctness directly from these representations. The SWIFT method [23] demonstrated that mining intrinsic rewards from LLM hidden states facilitates efficient Best-of-N sampling. Despite these attempts to predict rewards from internal representations, existing literature has yet to identify how this information is structured within the hidden states. 

# **7 Conclusion** 

In this work, we show that reward information in LLM hidden states is concentrated in a sparse set of neurons, the reward subsystem. Using probing and pruning, we identify value neurons that encode value information and dopamine neurons that encode reward prediction errors. Intervention experiments confirm that value neurons are specifically tied to reward signals, and their positions transfer across datasets and models. On the application side, value neurons provide lightweight confidence estimates, and dopamine neurons can serve as an intrinsic process reward model. Looking ahead, we believe the reward subsystem offers a useful lens for understanding LLM reasoning, and we hope this work encourages further exploration of neuron-level structure in language models. 

9 

# **References** 

- [1] Marah Abdin, Jyoti Aneja, Hany Awadalla, Ahmed Awadallah, Ammar Ahmad Awan, Nguyen Bach, Amit Bahree, Arash Bakhtiari, Jianmin Bao, Harkirat Behl, Alon Benhaim, Misha Bilenko, Johan Bjorck, Sébastien Bubeck, Martin Cai, Qin Cai, Vishrav Chaudhary, Dong Chen, Dongdong Chen, Weizhu Chen, Yen-Chun Chen, Yi-Ling Chen, Hao Cheng, Parul Chopra, Xiyang Dai, Matthew Dixon, Ronen Eldan, Victor Fragoso, Jianfeng Gao, Mei Gao, Min Gao, Amit Garg, Allie Del Giorno, Abhishek Goswami, Suriya Gunasekar, Emman Haider, Junheng Hao, Russell J. Hewett, Wenxiang Hu, Jamie Huynh, Dan Iter, Sam Ade Jacobs, Mojan Javaheripi, Xin Jin, Nikos Karampatziakis, Piero Kauffmann, Mahoud Khademi, Dongwoo Kim, Young Jin Kim, Lev Kurilenko, James R. Lee, Yin Tat Lee, Yuanzhi Li, Yunsheng Li, Chen Liang, Lars Liden, Xihui Lin, Zeqi Lin, Ce Liu, Liyuan Liu, Mengchen Liu, Weishung Liu, Xiaodong Liu, Chong Luo, Piyush Madan, Ali Mahmoudzadeh, David Majercak, Matt Mazzola, Caio César Teodoro Mendes, Arindam Mitra, Hardik Modi, Anh Nguyen, Brandon Norick, Barun Patra, Daniel Perez-Becker, Thomas Portet, Reid Pryzant, Heyang Qin, Marko Radmilac, Liliang Ren, Gustavo de Rosa, Corby Rosset, Sambudha Roy, Olatunji Ruwase, Olli Saarikivi, Amin Saied, Adil Salim, Michael Santacroce, Shital Shah, Ning Shang, Hiteshi Sharma, Yelong Shen, Swadheen Shukla, Xia Song, Masahiro Tanaka, Andrea Tupini, Praneetha Vaddamanu, Chunyu Wang, Guanhua Wang, Lijuan Wang, Shuohang Wang, Xin Wang, Yu Wang, Rachel Ward, Wen Wen, Philipp Witte, Haiping Wu, Xiaoxia Wu, Michael Wyatt, Bin Xiao, Can Xu, Jiahang Xu, Weijian Xu, Jilong Xue, Sonali Yadav, Fan Yang, Jianwei Yang, Yifan Yang, Ziyi Yang, Donghan Yu, Lu Yuan, Chenruidong Zhang, Cyril Zhang, Jianwen Zhang, Li Lyna Zhang, Yi Zhang, Yue Zhang, Yunan Zhang, and Xiren Zhou. Phi-3 technical report: A highly capable language model locally on your phone, 2024. URL `https://arxiv.org/abs/2404.14219` . 4, 21 

- [2] Deema Alnuhait, Neeraja Kirtane, Muhammad Khalifa, and Hao Peng. Factcheckmate: Preemptively detecting and mitigating hallucinations in lms, 2025. URL `https://arxiv.org/ abs/2410.02899` . 9 

- [3] Aryaman Arora, Zhengxuan Wu, Jacob Steinhardt, and Sarah Schwettmann. Language model circuits are sparse in the neuron basis, 2026. URL `https://arxiv.org/abs/2601.22594` . 9 

- [4] Jacob Austin, Augustus Odena, Maxwell Nye, Maarten Bosma, Henryk Michalewski, David Dohan, Ellen Jiang, Carrie Cai, Michael Terry, Quoc Le, and Charles Sutton. Program synthesis with large language models, 2021. URL `https://arxiv.org/abs/2108.07732` . 4, 20 

- [5] Jinze Bai, Shuai Bai, Yunfei Chu, Zeyu Cui, Kai Dang, Xiaodong Deng, Yang Fan, Wenbin Ge, Yu Han, Fei Huang, Binyuan Hui, Luo Ji, Mei Li, Junyang Lin, Runji Lin, Dayiheng Liu, Gao Liu, Chengqiang Lu, Keming Lu, Jianxin Ma, Rui Men, Xingzhang Ren, Xuancheng Ren, Chuanqi Tan, Sinan Tan, Jianhong Tu, Peng Wang, Shijie Wang, Wei Wang, Shengguang Wu, Benfeng Xu, Jin Xu, An Yang, Hao Yang, Jian Yang, Shusheng Yang, Yang Yao, Bowen Yu, Hongyi Yuan, Zheng Yuan, Jianwei Zhang, Xingxuan Zhang, Yichang Zhang, Zhenru Zhang, Chang Zhou, Jingren Zhou, Xiaohuan Zhou, and Tianhang Zhu. Qwen technical report, 2023. URL `https://arxiv.org/abs/2309.16609` . 21 

- [6] Yonatan Belinkov. Probing classifiers: Promises, shortcomings, and advances. _Computational Linguistics_ , 48(1):207–219, March 2022. doi: 10.1162/coli_a_00422. URL `https://aclanthology.org/2022.cl-1.7/` . 1 

- [7] Collin Burns, Haotian Ye, Dan Klein, and Jacob Steinhardt. Discovering latent knowledge in language models without supervision. In _The Eleventh International Conference on Learning Representations_ , 2023. URL `https://openreview.net/forum?id=ETKGuby0hcs` . 9 

- [8] Malcolm G. Campbell, Yongsoo Ra, Zhiqin Chen, Shudi Xu, Mark Burrell, Sara Matias, Mitsuko Watabe-Uchida, and Naoshige Uchida. A hardwired neural circuit for temporal difference learning. _bioRxiv_ , 2025. URL `https://api.semanticscholar.org/CorpusID: 281521361` . 1 

- [9] Iván Vicente Moreno Cencerrado, Arnau Padrés Masdemont, Anton Gonzalvez Hawthorne, David Demitri Africa, and Lorenzo Pacchiardi. No answer needed: Predicting llm answer accuracy from question-only linear probes, 2025. URL `https://arxiv.org/abs/2509. 10625` . 8, 9, 25 

10 

- [10] Junhao Chen, Shengding Hu, Zhiyuan Liu, and Maosong Sun. States hidden in hidden states: Llms emerge discrete state representations implicitly, 2024. URL `https://arxiv.org/abs/ 2407.11421` . 1 

- [11] Peter Clark, Isaac Cowhey, Oren Etzioni, Tushar Khot, Ashish Sabharwal, Carissa Schoenick, and Oyvind Tafjord. Think you have solved question answering? try arc, the ai2 reasoning challenge, 2018. URL `https://arxiv.org/abs/1803.05457` . 4 

- [12] Karl Cobbe, Vineet Kosaraju, Mohammad Bavarian, Mark Chen, Heewoo Jun, Lukasz Kaiser, Matthias Plappert, Jerry Tworek, Jacob Hilton, Reiichiro Nakano, Christopher Hesse, and John Schulman. Training verifiers to solve math word problems, 2021. URL `https://arxiv.org/ abs/2110.14168` . 4 

- [13] Luke T Coddington, Sarah E Lindo, and Joshua T Dudman. Mesolimbic dopamine adapts the rate of learning from action. _Nature_ , 614(7947):294–302, 2023. 1 

- [14] Will Dabney, Zeb Kurth-Nelson, Naoshige Uchida, Clara Kwon Starkweather, Demis Hassabis, Rémi Munos, and Matthew Botvinick. A distributional code for value in dopamine-based reinforcement learning. _Nature_ , 577(7792):671–675, 2020. 1 

- [15] Pablo Diego-Simón, Stéphane D’Ascoli, Emmanuel Chemla, Yair Lakretz, and Jean-Rémi King. A polar coordinate system represents syntax in large language models, 2024. URL `https://arxiv.org/abs/2412.05571` . 9 

- [16] Hanwen Du, Yuxin Dong, and Xia Ning. Latent thinking optimization: Your latent reasoning language model secretly encodes reward signals in its latent thoughts. In _The Fourteenth International Conference on Learning Representations_ , 2026. URL `https://openreview. net/forum?id=2jkAk3EP0v` . 1, 9 

- [17] Nelson Elhage, Tristan Hume, Catherine Olsson, Nicholas Schiefer, Tom Henighan, Shauna Kravec, Zac Hatfield-Dodds, Robert Lasenby, Dawn Drain, Carol Chen, Roger Grosse, Sam McCandlish, Jared Kaplan, Dario Amodei, Martin Wattenberg, and Christopher Olah. Toy models of superposition, 2022. URL `https://arxiv.org/abs/2209.10652` . 3 

- [18] Cheng Gao, Huimin Chen, Chaojun Xiao, Zhiyi Chen, Zhiyuan Liu, and Maosong Sun. H- neurons: On the existence, impact, and origin of hallucination-associated neurons in llms, 2025. URL `https://arxiv.org/abs/2512.01797` . 9 

- [19] Zorik Gekhman, Eyal Ben-David, Hadas Orgad, Eran Ofek, Yonatan Belinkov, Idan Szpektor, Jonathan Herzig, and Roi Reichart. Inside-out: Hidden factual knowledge in LLMs. In _Second Conference on Language Modeling_ , 2025. URL `https://openreview.net/forum?id= f7GG1MbsSM` . 1 

- [20] Aaron Grattafiori, Abhimanyu Dubey, Abhinav Jauhri, Abhinav Pandey, Abhishek Kadian, Ahmad Al-Dahle, Aiesha Letman, Akhil Mathur, Alan Schelten, Alex Vaughan, Amy Yang, Angela Fan, Anirudh Goyal, Anthony Hartshorn, Aobo Yang, Archi Mitra, Archie Sravankumar, Artem Korenev, Arthur Hinsvark, Arun Rao, Aston Zhang, Aurelien Rodriguez, Austen Gregerson, Ava Spataru, Baptiste Roziere, Bethany Biron, Binh Tang, Bobbie Chern, Charlotte Caucheteux, Chaya Nayak, Chloe Bi, Chris Marra, Chris McConnell, Christian Keller, Christophe Touret, Chunyang Wu, Corinne Wong, Cristian Canton Ferrer, Cyrus Nikolaidis, Damien Allonsius, Daniel Song, Danielle Pintz, Danny Livshits, Danny Wyatt, David Esiobu, Dhruv Choudhary, Dhruv Mahajan, Diego Garcia-Olano, Diego Perino, Dieuwke Hupkes, Egor Lakomkin, Ehab AlBadawy, Elina Lobanova, Emily Dinan, Eric Michael Smith, Filip Radenovic, Francisco Guzmán, Frank Zhang, Gabriel Synnaeve, Gabrielle Lee, Georgia Lewis Anderson, Govind Thattai, Graeme Nail, Gregoire Mialon, Guan Pang, Guillem Cucurell, Hailey Nguyen, Hannah Korevaar, Hu Xu, Hugo Touvron, Iliyan Zarov, Imanol Arrieta Ibarra, Isabel Kloumann, Ishan Misra, Ivan Evtimov, Jack Zhang, Jade Copet, Jaewon Lee, Jan Geffert, Jana Vranes, Jason Park, Jay Mahadeokar, Jeet Shah, Jelmer van der Linde, Jennifer Billock, Jenny Hong, Jenya Lee, Jeremy Fu, Jianfeng Chi, Jianyu Huang, Jiawen Liu, Jie Wang, Jiecao Yu, Joanna Bitton, Joe Spisak, Jongsoo Park, Joseph Rocca, Joshua Johnstun, Joshua Saxe, Junteng Jia, Kalyan Vasuden Alwala, Karthik Prasad, Kartikeya Upasani, Kate Plawiak, Ke Li, Kenneth Heafield, Kevin Stone, Khalid El-Arini, Krithika Iyer, Kshitiz Malik, Kuenley Chiu, Kunal Bhalla, Kushal 

11 

Lakhotia, Lauren Rantala-Yeary, Laurens van der Maaten, Lawrence Chen, Liang Tan, Liz Jenkins, Louis Martin, Lovish Madaan, Lubo Malo, Lukas Blecher, Lukas Landzaat, Luke de Oliveira, Madeline Muzzi, Mahesh Pasupuleti, Mannat Singh, Manohar Paluri, Marcin Kardas, Maria Tsimpoukelli, Mathew Oldham, Mathieu Rita, Maya Pavlova, Melanie Kambadur, Mike Lewis, Min Si, Mitesh Kumar Singh, Mona Hassan, Naman Goyal, Narjes Torabi, Nikolay Bashlykov, Nikolay Bogoychev, Niladri Chatterji, Ning Zhang, Olivier Duchenne, Onur Çelebi, Patrick Alrassy, Pengchuan Zhang, Pengwei Li, Petar Vasic, Peter Weng, Prajjwal Bhargava, Pratik Dubal, Praveen Krishnan, Punit Singh Koura, Puxin Xu, Qing He, Qingxiao Dong, Ragavan Srinivasan, Raj Ganapathy, Ramon Calderer, Ricardo Silveira Cabral, Robert Stojnic, Roberta Raileanu, Rohan Maheswari, Rohit Girdhar, Rohit Patel, Romain Sauvestre, Ronnie Polidoro, Roshan Sumbaly, Ross Taylor, Ruan Silva, Rui Hou, Rui Wang, Saghar Hosseini, Sahana Chennabasappa, Sanjay Singh, Sean Bell, Seohyun Sonia Kim, Sergey Edunov, Shaoliang Nie, Sharan Narang, Sharath Raparthy, Sheng Shen, Shengye Wan, Shruti Bhosale, Shun Zhang, Simon Vandenhende, Soumya Batra, Spencer Whitman, Sten Sootla, Stephane Collot, Suchin Gururangan, Sydney Borodinsky, Tamar Herman, Tara Fowler, Tarek Sheasha, Thomas Georgiou, Thomas Scialom, Tobias Speckbacher, Todor Mihaylov, Tong Xiao, Ujjwal Karn, Vedanuj Goswami, Vibhor Gupta, Vignesh Ramanathan, Viktor Kerkez, Vincent Gonguet, Virginie Do, Vish Vogeti, Vítor Albiero, Vladan Petrovic, Weiwei Chu, Wenhan Xiong, Wenyin Fu, Whitney Meers, Xavier Martinet, Xiaodong Wang, Xiaofang Wang, Xiaoqing Ellen Tan, Xide Xia, Xinfeng Xie, Xuchao Jia, Xuewei Wang, Yaelle Goldschlag, Yashesh Gaur, Yasmine Babaei, Yi Wen, Yiwen Song, Yuchen Zhang, Yue Li, Yuning Mao, Zacharie Delpierre Coudert, Zheng Yan, Zhengxing Chen, Zoe Papakipos, Aaditya Singh, Aayushi Srivastava, Abha Jain, Adam Kelsey, Adam Shajnfeld, Adithya Gangidi, Adolfo Victoria, Ahuva Goldstand, Ajay Menon, Ajay Sharma, Alex Boesenberg, Alexei Baevski, Allie Feinstein, Amanda Kallet, Amit Sangani, Amos Teo, Anam Yunus, Andrei Lupu, Andres Alvarado, Andrew Caples, Andrew Gu, Andrew Ho, Andrew Poulton, Andrew Ryan, Ankit Ramchandani, Annie Dong, Annie Franco, Anuj Goyal, Aparajita Saraf, Arkabandhu Chowdhury, Ashley Gabriel, Ashwin Bharambe, Assaf Eisenman, Azadeh Yazdan, Beau James, Ben Maurer, Benjamin Leonhardi, Bernie Huang, Beth Loyd, Beto De Paola, Bhargavi Paranjape, Bing Liu, Bo Wu, Boyu Ni, Braden Hancock, Bram Wasti, Brandon Spence, Brani Stojkovic, Brian Gamido, Britt Montalvo, Carl Parker, Carly Burton, Catalina Mejia, Ce Liu, Changhan Wang, Changkyu Kim, Chao Zhou, Chester Hu, Ching-Hsiang Chu, Chris Cai, Chris Tindal, Christoph Feichtenhofer, Cynthia Gao, Damon Civin, Dana Beaty, Daniel Kreymer, Daniel Li, David Adkins, David Xu, Davide Testuggine, Delia David, Devi Parikh, Diana Liskovich, Didem Foss, Dingkang Wang, Duc Le, Dustin Holland, Edward Dowling, Eissa Jamil, Elaine Montgomery, Eleonora Presani, Emily Hahn, Emily Wood, Eric-Tuan Le, Erik Brinkman, Esteban Arcaute, Evan Dunbar, Evan Smothers, Fei Sun, Felix Kreuk, Feng Tian, Filippos Kokkinos, Firat Ozgenel, Francesco Caggioni, Frank Kanayet, Frank Seide, Gabriela Medina Florez, Gabriella Schwarz, Gada Badeer, Georgia Swee, Gil Halpern, Grant Herman, Grigory Sizov, Guangyi, Zhang, Guna Lakshminarayanan, Hakan Inan, Hamid Shojanazeri, Han Zou, Hannah Wang, Hanwen Zha, Haroun Habeeb, Harrison Rudolph, Helen Suk, Henry Aspegren, Hunter Goldman, Hongyuan Zhan, Ibrahim Damlaj, Igor Molybog, Igor Tufanov, Ilias Leontiadis, Irina-Elena Veliche, Itai Gat, Jake Weissman, James Geboski, James Kohli, Janice Lam, Japhet Asher, Jean-Baptiste Gaya, Jeff Marcus, Jeff Tang, Jennifer Chan, Jenny Zhen, Jeremy Reizenstein, Jeremy Teboul, Jessica Zhong, Jian Jin, Jingyi Yang, Joe Cummings, Jon Carvill, Jon Shepard, Jonathan McPhie, Jonathan Torres, Josh Ginsburg, Junjie Wang, Kai Wu, Kam Hou U, Karan Saxena, Kartikay Khandelwal, Katayoun Zand, Kathy Matosich, Kaushik Veeraraghavan, Kelly Michelena, Keqian Li, Kiran Jagadeesh, Kun Huang, Kunal Chawla, Kyle Huang, Lailin Chen, Lakshya Garg, Lavender A, Leandro Silva, Lee Bell, Lei Zhang, Liangpeng Guo, Licheng Yu, Liron Moshkovich, Luca Wehrstedt, Madian Khabsa, Manav Avalani, Manish Bhatt, Martynas Mankus, Matan Hasson, Matthew Lennie, Matthias Reso, Maxim Groshev, Maxim Naumov, Maya Lathi, Meghan Keneally, Miao Liu, Michael L. Seltzer, Michal Valko, Michelle Restrepo, Mihir Patel, Mik Vyatskov, Mikayel Samvelyan, Mike Clark, Mike Macey, Mike Wang, Miquel Jubert Hermoso, Mo Metanat, Mohammad Rastegari, Munish Bansal, Nandhini Santhanam, Natascha Parks, Natasha White, Navyata Bawa, Nayan Singhal, Nick Egebo, Nicolas Usunier, Nikhil Mehta, Nikolay Pavlovich Laptev, Ning Dong, Norman Cheng, Oleg Chernoguz, Olivia Hart, Omkar Salpekar, Ozlem Kalinli, Parkin Kent, Parth Parekh, Paul Saab, Pavan Balaji, Pedro Rittner, Philip Bontrager, Pierre Roux, Piotr Dollar, Polina Zvyagina, Prashant Ratanchandani, Pritish Yuvraj, Qian Liang, Rachad Alao, Rachel Rodriguez, Rafi Ayub, Raghotham Murthy, Raghu Nayani, Rahul Mitra, 

12 

Rangaprabhu Parthasarathy, Raymond Li, Rebekkah Hogan, Robin Battey, Rocky Wang, Russ Howes, Ruty Rinott, Sachin Mehta, Sachin Siby, Sai Jayesh Bondu, Samyak Datta, Sara Chugh, Sara Hunt, Sargun Dhillon, Sasha Sidorov, Satadru Pan, Saurabh Mahajan, Saurabh Verma, Seiji Yamamoto, Sharadh Ramaswamy, Shaun Lindsay, Shaun Lindsay, Sheng Feng, Shenghao Lin, Shengxin Cindy Zha, Shishir Patil, Shiva Shankar, Shuqiang Zhang, Shuqiang Zhang, Sinong Wang, Sneha Agarwal, Soji Sajuyigbe, Soumith Chintala, Stephanie Max, Stephen Chen, Steve Kehoe, Steve Satterfield, Sudarshan Govindaprasad, Sumit Gupta, Summer Deng, Sungmin Cho, Sunny Virk, Suraj Subramanian, Sy Choudhury, Sydney Goldman, Tal Remez, Tamar Glaser, Tamara Best, Thilo Koehler, Thomas Robinson, Tianhe Li, Tianjun Zhang, Tim Matthews, Timothy Chou, Tzook Shaked, Varun Vontimitta, Victoria Ajayi, Victoria Montanez, Vijai Mohan, Vinay Satish Kumar, Vishal Mangla, Vlad Ionescu, Vlad Poenaru, Vlad Tiberiu Mihailescu, Vladimir Ivanov, Wei Li, Wenchen Wang, Wenwen Jiang, Wes Bouaziz, Will Constable, Xiaocheng Tang, Xiaojian Wu, Xiaolan Wang, Xilun Wu, Xinbo Gao, Yaniv Kleinman, Yanjun Chen, Ye Hu, Ye Jia, Ye Qi, Yenda Li, Yilin Zhang, Ying Zhang, Yossi Adi, Youngjin Nam, Yu, Wang, Yu Zhao, Yuchen Hao, Yundi Qian, Yunlu Li, Yuzi He, Zach Rait, Zachary DeVito, Zef Rosnbrick, Zhaoduo Wen, Zhenyu Yang, Zhiwei Zhao, and Zhiyu Ma. The llama 3 herd of models, 2024. URL `https://arxiv.org/abs/2407.21783` . 4, 21 

- [21] Suriya Gunasekar, Yi Zhang, Jyoti Aneja, Caio César Teodoro Mendes, Allie Del Giorno, Sivakanth Gopi, Mojan Javaheripi, Piero Kauffmann, Gustavo de Rosa, Olli Saarikivi, Adil Salim, Shital Shah, Harkirat Singh Behl, Xin Wang, Sébastien Bubeck, Ronen Eldan, Adam Tauman Kalai, Yin Tat Lee, and Yuanzhi Li. Textbooks are all you need, 2023. URL `https://arxiv.org/abs/2306.11644` . 21 

- [22] Daya Guo, Dejian Yang, Haowei Zhang, Junxiao Song, Peiyi Wang, Qihao Zhu, Runxin Xu, Ruoyu Zhang, Shirong Ma, Xiao Bi, Xiaokang Zhang, Xingkai Yu, Yu Wu, Z. F. Wu, Zhibin Gou, Zhihong Shao, Zhuoshu Li, Ziyi Gao, Aixin Liu, Bing Xue, Bingxuan Wang, Bochao Wu, Bei Feng, Chengda Lu, Chenggang Zhao, Chengqi Deng, Chong Ruan, Damai Dai, Deli Chen, Dongjie Ji, Erhang Li, Fangyun Lin, Fucong Dai, Fuli Luo, Guangbo Hao, Guanting Chen, Guowei Li, H. Zhang, Hanwei Xu, Honghui Ding, Huazuo Gao, Hui Qu, Hui Li, Jianzhong Guo, Jiashi Li, Jingchang Chen, Jingyang Yuan, Jinhao Tu, Junjie Qiu, Junlong Li, J. L. Cai, Jiaqi Ni, Jian Liang, Jin Chen, Kai Dong, Kai Hu, Kaichao You, Kaige Gao, Kang Guan, Kexin Huang, Kuai Yu, Lean Wang, Lecong Zhang, Liang Zhao, Litong Wang, Liyue Zhang, Lei Xu, Leyi Xia, Mingchuan Zhang, Minghua Zhang, Minghui Tang, Mingxu Zhou, Meng Li, Miaojun Wang, Mingming Li, Ning Tian, Panpan Huang, Peng Zhang, Qiancheng Wang, Qinyu Chen, Qiushi Du, Ruiqi Ge, Ruisong Zhang, Ruizhe Pan, Runji Wang, R. J. Chen, R. L. Jin, Ruyi Chen, Shanghao Lu, Shangyan Zhou, Shanhuang Chen, Shengfeng Ye, Shiyu Wang, Shuiping Yu, Shunfeng Zhou, Shuting Pan, S. S. Li, Shuang Zhou, Shaoqing Wu, Tao Yun, Tian Pei, Tianyu Sun, T. Wang, Wangding Zeng, Wen Liu, Wenfeng Liang, Wenjun Gao, Wenqin Yu, Wentao Zhang, W. L. Xiao, Wei An, Xiaodong Liu, Xiaohan Wang, Xiaokang Chen, Xiaotao Nie, Xin Cheng, Xin Liu, Xin Xie, Xingchao Liu, Xinyu Yang, Xinyuan Li, Xuecheng Su, Xuheng Lin, X. Q. Li, Xiangyue Jin, Xiaojin Shen, Xiaosha Chen, Xiaowen Sun, Xiaoxiang Wang, Xinnan Song, Xinyi Zhou, Xianzu Wang, Xinxia Shan, Y. K. Li, Y. Q. Wang, Y. X. Wei, Yang Zhang, Yanhong Xu, Yao Li, Yao Zhao, Yaofeng Sun, Yaohui Wang, Yi Yu, Yichao Zhang, Yifan Shi, Yiliang Xiong, Ying He, Yishi Piao, Yisong Wang, Yixuan Tan, Yiyang Ma, Yiyuan Liu, Yongqiang Guo, Yuan Ou, Yuduan Wang, Yue Gong, Yuheng Zou, Yujia He, Yunfan Xiong, Yuxiang Luo, Yuxiang You, Yuxuan Liu, Yuyang Zhou, Y. X. Zhu, Yanping Huang, Yaohui Li, Yi Zheng, Yuchen Zhu, Yunxian Ma, Ying Tang, Yukun Zha, Yuting Yan, Z. Z. Ren, Zehui Ren, Zhangli Sha, Zhe Fu, Zhean Xu, Zhenda Xie, Zhengyan Zhang, Zhewen Hao, Zhicheng Ma, Zhigang Yan, Zhiyu Wu, Zihui Gu, Zijia Zhu, Zijun Liu, Zilin Li, Ziwei Xie, Ziyang Song, Zizheng Pan, Zhen Huang, Zhipeng Xu, Zhongyu Zhang, and Zhen Zhang. Deepseek-r1 incentivizes reasoning in llms through reinforcement learning. _Nature_ , 645(8081):633–638, September 2025. ISSN 1476-4687. doi: 10.1038/s41586-025-09422-z. URL `http://dx.doi.org/10.1038/s41586-025-09422-z` . 1 

- [23] Jizhou Guo, Zhaomin Wu, Hanchen Yang, and Philip S. Yu. Mining intrinsic rewards from llm hidden states for efficient best-of-n sampling, 2025. URL `https://arxiv.org/abs/2505. 12225` . 9 

- [24] Wes Gurnee, Neel Nanda, Matthew Pauly, Katherine Harvey, Dmitrii Troitskii, and Dimitris Bertsimas. Finding neurons in a haystack: Case studies with sparse probing. _Transactions_ 

13 

_on Machine Learning Research_ , 2023. ISSN 2835-8856. URL `https://openreview.net/ forum?id=JYs1R9IMJr` . 9 

- [25] Jiatong Han, Neil Band, Muhammed Razzak, Jannik Kossen, Tim G. J. Rudner, and Yarin Gal. Simple factuality probes detect hallucinations in long-form natural language generation. In Christos Christodoulopoulos, Tanmoy Chakraborty, Carolyn Rose, and Violet Peng, editors, _Findings of the Association for Computational Linguistics: EMNLP 2025_ , pages 16209–16226, Suzhou, China, November 2025. Association for Computational Linguistics. ISBN 979-889176-335-7. doi: 10.18653/v1/2025.findings-emnlp.880. URL `https://aclanthology. org/2025.findings-emnlp.880/` . 9 

- [26] Lovis Heindrich, Philip Torr, Fazl Barez, and Veronika Thost. Do sparse autoencoders generalize? a case study of answerability. In _ICML 2025 Workshop on Reliable and Responsible Foundation Models_ , 2025. URL `https://openreview.net/forum?id=rs3alQ5BV8` . 9 

- [27] Junjie Hu, Gang Tu, Cheng Shengyu, JinXin Li, Jinting Wang, Rui Chen, Zhilong Zhou, and Dongbo Shan. Harp: Hallucination detection via reasoning subspace projection. In _The Fourteenth International Conference on Learning Representations_ , 2026. URL `https: //openreview.net/forum?id=ShEDWasmDG` . 9 

- [28] Saurav Kadavath, Tom Conerly, Amanda Askell, Tom Henighan, Dawn Drain, Ethan Perez, Nicholas Schiefer, Zac Hatfield-Dodds, Nova DasSarma, Eli Tran-Johnson, Scott Johnston, Sheer El-Showk, Andy Jones, Nelson Elhage, Tristan Hume, Anna Chen, Yuntao Bai, Sam Bowman, Stanislav Fort, Deep Ganguli, Danny Hernandez, Josh Jacobson, Jackson Kernion, Shauna Kravec, Liane Lovitt, Kamal Ndousse, Catherine Olsson, Sam Ringer, Dario Amodei, Tom Brown, Jack Clark, Nicholas Joseph, Ben Mann, Sam McCandlish, Chris Olah, and Jared Kaplan. Language models (mostly) know what they know, 2022. URL `https://arxiv.org/ abs/2207.05221` . 9 

- [29] Aitor Lewkowycz, Anders Johan Andreassen, David Dohan, Ethan Dyer, Henryk Michalewski, Vinay Venkatesh Ramasesh, Ambrose Slone, Cem Anil, Imanol Schlag, Theo Gutman-Solo, Yuhuai Wu, Behnam Neyshabur, Guy Gur-Ari, and Vedant Misra. Solving quantitative reasoning problems with language models. In Alice H. Oh, Alekh Agarwal, Danielle Belgrave, and Kyunghyun Cho, editors, _Advances in Neural Information Processing Systems_ , 2022. URL `https://openreview.net/forum?id=IFXTZERXdM7` . 24 

- [30] Kenneth Li, Oam Patel, Fernanda Viégas, Hanspeter Pfister, and Martin Wattenberg. Inferencetime intervention: Eliciting truthful answers from a language model. In _Thirty-seventh Conference on Neural Information Processing Systems_ , 2023. URL `https://openreview.net/ forum?id=aLLuYpn83y` . 9 

- [31] Shize Liang and Hongzhi Wang. Neural probe-based hallucination detection for large language models, 2025. URL `https://arxiv.org/abs/2512.20949` . 9 

- [32] Hunter Lightman, Vineet Kosaraju, Yura Burda, Harri Edwards, Bowen Baker, Teddy Lee, Jan Leike, John Schulman, Ilya Sutskever, and Karl Cobbe. Let’s verify step by step, 2023. URL `https://arxiv.org/abs/2305.20050` . 4 

- [33] Xiaoyuan Liu, Tian Liang, Zhiwei He, Jiahao Xu, Wenxuan Wang, Pinjia He, Zhaopeng Tu, Haitao Mi, and Dong Yu. Trust, but verify: A self-verification approach to reinforcement learning with verifiable rewards. In _The Thirty-ninth Annual Conference on Neural Information Processing Systems_ , 2025. URL `https://openreview.net/forum?id=gA3fFAEXNT` . 9 

- [34] Samuel Marks and Max Tegmark. The geometry of truth: Emergent linear structure in large language model representations of true/false datasets. In _First Conference on Language Modeling_ , 2024. URL `https://openreview.net/forum?id=aajyHYjjsk` . 9 

- [35] Jaehoon Oh, Seungjun Shin, and Dokwan Oh. House of cards: Massive weights in llms, 2025. URL `https://arxiv.org/abs/2410.01866` . 1 

- [36] Camillo Padoa-Schioppa and John A Assad. Neurons in the orbitofrontal cortex encode economic value. _Nature_ , 441(7090):223–226, 2006. 1 

14 

- [37] Rafael Rafailov, Joey Hejna, Ryan Park, and Chelsea Finn. From $r$ to $q^*$: Your language model is secretly a q-function. In _First Conference on Language Modeling_ , 2024. URL `https://openreview.net/forum?id=kEVcNxtqXk` . 8 

- [38] Wolfram Schultz. Predictive reward signal of dopamine neurons. _Journal of neurophysiology_ , 1998. 1 

- [39] Aaditya Singh, Adam Fry, Adam Perelman, Adam Tart, Adi Ganesh, Ahmed El-Kishky, Aidan McLaughlin, Aiden Low, AJ Ostrow, Akhila Ananthram, Akshay Nathan, Alan Luo, Alec Helyar, Aleksander Madry, Aleksandr Efremov, Aleksandra Spyra, Alex Baker-Whitcomb, Alex Beutel, Alex Karpenko, Alex Makelov, Alex Neitz, Alex Wei, Alexandra Barr, Alexandre Kirchmeyer, Alexey Ivanov, Alexi Christakis, Alistair Gillespie, Allison Tam, Ally Bennett, Alvin Wan, Alyssa Huang, Amy McDonald Sandjideh, Amy Yang, Ananya Kumar, Andre Saraiva, Andrea Vallone, Andrei Gheorghe, Andres Garcia Garcia, Andrew Braunstein, Andrew Liu, Andrew Schmidt, Andrey Mereskin, Andrey Mishchenko, Andy Applebaum, Andy Rogerson, Ann Rajan, Annie Wei, Anoop Kotha, Anubha Srivastava, Anushree Agrawal, Arun Vijayvergiya, Ashley Tyra, Ashvin Nair, Avi Nayak, Ben Eggers, Bessie Ji, Beth Hoover, Bill Chen, Blair Chen, Boaz Barak, Borys Minaiev, Botao Hao, Bowen Baker, Brad Lightcap, Brandon McKinzie, Brandon Wang, Brendan Quinn, Brian Fioca, Brian Hsu, Brian Yang, Brian Yu, Brian Zhang, Brittany Brenner, Callie Riggins Zetino, Cameron Raymond, Camillo Lugaresi, Carolina Paz, Cary Hudson, Cedric Whitney, Chak Li, Charles Chen, Charlotte Cole, Chelsea Voss, Chen Ding, Chen Shen, Chengdu Huang, Chris Colby, Chris Hallacy, Chris Koch, Chris Lu, Christina Kaplan, Christina Kim, CJ Minott-Henriques, Cliff Frey, Cody Yu, Coley Czarnecki, Colin Reid, Colin Wei, Cory Decareaux, Cristina Scheau, Cyril Zhang, Cyrus Forbes, Da Tang, Dakota Goldberg, Dan Roberts, Dana Palmie, Daniel Kappler, Daniel Levine, Daniel Wright, Dave Leo, David Lin, David Robinson, Declan Grabb, Derek Chen, Derek Lim, Derek Salama, Dibya Bhattacharjee, Dimitris Tsipras, Dinghua Li, Dingli Yu, DJ Strouse, Drew Williams, Dylan Hunn, Ed Bayes, Edwin Arbus, Ekin Akyurek, Elaine Ya Le, Elana Widmann, Eli Yani, Elizabeth Proehl, Enis Sert, Enoch Cheung, Eri Schwartz, Eric Han, Eric Jiang, Eric Mitchell, Eric Sigler, Eric Wallace, Erik Ritter, Erin Kavanaugh, Evan Mays, Evgenii Nikishin, Fangyuan Li, Felipe Petroski Such, Filipe de Avila Belbute Peres, Filippo Raso, Florent Bekerman, Foivos Tsimpourlas, Fotis Chantzis, Francis Song, Francis Zhang, Gaby Raila, Garrett McGrath, Gary Briggs, Gary Yang, Giambattista Parascandolo, Gildas Chabot, Grace Kim, Grace Zhao, Gregory Valiant, Guillaume Leclerc, Hadi Salman, Hanson Wang, Hao Sheng, Haoming Jiang, Haoyu Wang, Haozhun Jin, Harshit Sikchi, Heather Schmidt, Henry Aspegren, Honglin Chen, Huida Qiu, Hunter Lightman, Ian Covert, Ian Kivlichan, Ian Silber, Ian Sohl, Ibrahim Hammoud, Ignasi Clavera, Ikai Lan, Ilge Akkaya, Ilya Kostrikov, Irina Kofman, Isak Etinger, Ishaan Singal, Jackie Hehir, Jacob Huh, Jacqueline Pan, Jake Wilczynski, Jakub Pachocki, James Lee, James Quinn, Jamie Kiros, Janvi Kalra, Jasmyn Samaroo, Jason Wang, Jason Wolfe, Jay Chen, Jay Wang, Jean Harb, Jeffrey Han, Jeffrey Wang, Jennifer Zhao, Jeremy Chen, Jerene Yang, Jerry Tworek, Jesse Chand, Jessica Landon, Jessica Liang, Ji Lin, Jiancheng Liu, Jianfeng Wang, Jie Tang, Jihan Yin, Joanne Jang, Joel Morris, Joey Flynn, Johannes Ferstad, Johannes Heidecke, John Fishbein, John Hallman, Jonah Grant, Jonathan Chien, Jonathan Gordon, Jongsoo Park, Jordan Liss, Jos Kraaijeveld, Joseph Guay, Joseph Mo, Josh Lawson, Josh McGrath, Joshua Vendrow, Joy Jiao, Julian Lee, Julie Steele, Julie Wang, Junhua Mao, Kai Chen, Kai Hayashi, Kai Xiao, Kamyar Salahi, Kan Wu, Karan Sekhri, Karan Sharma, Karan Singhal, Karen Li, Kenny Nguyen, Keren Gu-Lemberg, Kevin King, Kevin Liu, Kevin Stone, Kevin Yu, Kristen Ying, Kristian Georgiev, Kristie Lim, Kushal Tirumala, Kyle Miller, Lama Ahmad, Larry Lv, Laura Clare, Laurance Fauconnet, Lauren Itow, Lauren Yang, Laurentia Romaniuk, Leah Anise, Lee Byron, Leher Pathak, Leon Maksin, Leyan Lo, Leyton Ho, Li Jing, Liang Wu, Liang Xiong, Lien Mamitsuka, Lin Yang, Lindsay McCallum, Lindsey Held, Liz Bourgeois, Logan Engstrom, Lorenz Kuhn, Louis Feuvrier, Lu Zhang, Lucas Switzer, Lukas Kondraciuk, Lukasz Kaiser, Manas Joglekar, Mandeep Singh, Mandip Shah, Manuka Stratta, Marcus Williams, Mark Chen, Mark Sun, Marselus Cayton, Martin Li, Marvin Zhang, Marwan Aljubeh, Matt Nichols, Matthew Haines, Max Schwarzer, Mayank Gupta, Meghan Shah, Melody Huang, Meng Dong, Mengqing Wang, Mia Glaese, Micah Carroll, Michael Lampe, Michael Malek, Michael Sharman, Michael Zhang, Michele Wang, Michelle Pokrass, Mihai Florian, Mikhail Pavlov, Miles Wang, Ming Chen, Mingxuan Wang, Minnia Feng, Mo Bavarian, Molly Lin, Moose Abdool, Mostafa Rohaninejad, Nacho Soto, Natalie Staudacher, Natan LaFontaine, Nathan Marwell, Nelson Liu, Nick Preston, Nick 

15 

Turley, Nicklas Ansman, Nicole Blades, Nikil Pancha, Nikita Mikhaylin, Niko Felix, Nikunj Handa, Nishant Rai, Nitish Keskar, Noam Brown, Ofir Nachum, Oleg Boiko, Oleg Murk, Olivia Watkins, Oona Gleeson, Pamela Mishkin, Patryk Lesiewicz, Paul Baltescu, Pavel Belov, Peter Zhokhov, Philip Pronin, Phillip Guo, Phoebe Thacker, Qi Liu, Qiming Yuan, Qinghua Liu, Rachel Dias, Rachel Puckett, Rahul Arora, Ravi Teja Mullapudi, Raz Gaon, Reah Miyara, Rennie Song, Rishabh Aggarwal, RJ Marsan, Robel Yemiru, Robert Xiong, Rohan Kshirsagar, Rohan Nuttall, Roman Tsiupa, Ronen Eldan, Rose Wang, Roshan James, Roy Ziv, Rui Shu, Ruslan Nigmatullin, Saachi Jain, Saam Talaie, Sam Altman, Sam Arnesen, Sam Toizer, Sam Toyer, Samuel Miserendino, Sandhini Agarwal, Sarah Yoo, Savannah Heon, Scott Ethersmith, Sean Grove, Sean Taylor, Sebastien Bubeck, Sever Banesiu, Shaokyi Amdo, Shengjia Zhao, Sherwin Wu, Shibani Santurkar, Shiyu Zhao, Shraman Ray Chaudhuri, Shreyas Krishnaswamy, Shuaiqi, Xia, Shuyang Cheng, Shyamal Anadkat, Simón Posada Fishman, Simon Tobin, Siyuan Fu, Somay Jain, Song Mei, Sonya Egoian, Spencer Kim, Spug Golden, SQ Mah, Steph Lin, Stephen Imm, Steve Sharpe, Steve Yadlowsky, Sulman Choudhry, Sungwon Eum, Suvansh Sanjeev, Tabarak Khan, Tal Stramer, Tao Wang, Tao Xin, Tarun Gogineni, Taya Christianson, Ted Sanders, Tejal Patwardhan, Thomas Degry, Thomas Shadwell, Tianfu Fu, Tianshi Gao, Timur Garipov, Tina Sriskandarajah, Toki Sherbakov, Tomer Kaftan, Tomo Hiratsuka, Tongzhou Wang, Tony Song, Tony Zhao, Troy Peterson, Val Kharitonov, Victoria Chernova, Vineet Kosaraju, Vishal Kuo, Vitchyr Pong, Vivek Verma, Vlad Petrov, Wanning Jiang, Weixing Zhang, Wenda Zhou, Wenlei Xie, Wenting Zhan, Wes McCabe, Will DePue, Will Ellsworth, Wulfie Bain, Wyatt Thompson, Xiangning Chen, Xiangyu Qi, Xin Xiang, Xinwei Shi, Yann Dubois, Yaodong Yu, Yara Khakbaz, Yifan Wu, Yilei Qian, Yin Tat Lee, Yinbo Chen, Yizhen Zhang, Yizhong Xiong, Yonglong Tian, Young Cha, Yu Bai, Yu Yang, Yuan Yuan, Yuanzhi Li, Yufeng Zhang, Yuguang Yang, Yujia Jin, Yun Jiang, Yunyun Wang, Yushi Wang, Yutian Liu, Zach Stubenvoll, Zehao Dou, Zheng Wu, and Zhigang Wang. Openai gpt-5 system card, 2025. URL `https://arxiv.org/abs/2601.03267` . 1 

- [40] Mingjie Sun, Zhuang Liu, Anna Bair, and J Zico Kolter. A simple and effective pruning approach for large language models. In _Workshop on Efficient Systems for Foundation Models @ ICML2023_ , 2023. URL `https://openreview.net/forum?id=tz9JV2PRSv` . 5 

- [41] Hugo Touvron, Thibaut Lavril, Gautier Izacard, Xavier Martinet, Marie-Anne Lachaux, Timothée Lacroix, Baptiste Rozière, Naman Goyal, Eric Hambro, Faisal Azhar, Aurelien Rodriguez, Armand Joulin, Edouard Grave, and Guillaume Lample. Llama: Open and efficient foundation language models, 2023. URL `https://arxiv.org/abs/2302.13971` . 21 

- [42] Léon Tremblay and Wolfram Schultz. Relative reward preference in primate orbitofrontal cortex. _Nature_ , 398(6729):704–708, 1999. 1 

- [43] An Yang, Anfeng Li, Baosong Yang, Beichen Zhang, Binyuan Hui, Bo Zheng, Bowen Yu, Chang Gao, Chengen Huang, Chenxu Lv, Chujie Zheng, Dayiheng Liu, Fan Zhou, Fei Huang, Feng Hu, Hao Ge, Haoran Wei, Huan Lin, Jialong Tang, Jian Yang, Jianhong Tu, Jianwei Zhang, Jianxin Yang, Jiaxi Yang, Jing Zhou, Jingren Zhou, Junyang Lin, Kai Dang, Keqin Bao, Kexin Yang, Le Yu, Lianghao Deng, Mei Li, Mingfeng Xue, Mingze Li, Pei Zhang, Peng Wang, Qin Zhu, Rui Men, Ruize Gao, Shixuan Liu, Shuang Luo, Tianhao Li, Tianyi Tang, Wenbiao Yin, Xingzhang Ren, Xinyu Wang, Xinyu Zhang, Xuancheng Ren, Yang Fan, Yang Su, Yichang Zhang, Yinger Zhang, Yu Wan, Yuqiong Liu, Zekun Wang, Zeyu Cui, Zhenru Zhang, Zhipeng Zhou, and Zihan Qiu. Qwen3 technical report, 2025. URL `https://arxiv.org/abs/2505.09388` . 4, 21 

- [44] Wenkai Yang, Weijie Liu, Ruobing Xie, Yiju Guo, Lulu Wu, Saiyong Yang, and Yankai Lin. Laser: Reinforcement learning with last-token self-rewarding, 2025. URL `https://arxiv. org/abs/2510.14943` . 9 

- [45] Lifan Yuan, Wendi Li, Huayu Chen, Ganqu Cui, Ning Ding, Kaiyan Zhang, Bowen Zhou, Zhiyuan Liu, and Hao Peng. Free process rewards without process labels. In _Forty-second International Conference on Machine Learning_ , 2025. URL `https://openreview.net/ forum?id=8ThnPFhGm8` . 8 

- [46] Weihao Zeng, Yuzhen Huang, Qian Liu, Wei Liu, Keqing He, Zejun Ma, and Junxian He. Simplerl-zoo: Investigating and taming zero reinforcement learning for open base models in the wild, 2025. URL `https://arxiv.org/abs/2503.18892` . 4 

16 

- [47] Luan Zhang, Dandan Song, Zhijing Wu, Yuhang Tian, Changzhi Zhou, Jing Xu, Ziyi Yang, and Shuhao Zhang. Detecting hallucination in large language models through deep internal representation analysis. In _Proceedings of the Thirty-Fourth International Joint Conference on Artificial Intelligence_ , IJCAI ’25, 2025. ISBN 978-1-956792-06-5. doi: 10.24963/ijcai.2025/929. URL `https://doi.org/10.24963/ijcai.2025/929` . 1 

- [48] Shuyi Zhang, Wei Shi, Sihang Li, Jiayi Liao, Hengxing Cai, and Xiang Wang. Interpretable reward model via sparse autoencoder, 2025. URL `https://arxiv.org/abs/2508.08746` . 9 

- [49] Xuandong Zhao, Zhewei Kang, Aosong Feng, Sergey Levine, and Dawn Song. Learning to reason without external rewards, 2025. URL `https://arxiv.org/abs/2505.19590` . 9 

- [50] Jeffrey Zhou, Tianjian Lu, Swaroop Mishra, Siddhartha Brahma, Sujoy Basu, Yi Luan, Denny Zhou, and Le Hou. Instruction-following evaluation for large language models, 2023. URL `https://arxiv.org/abs/2311.07911` . 4, 20 

- [51] Yubo Zhu, Dongrui Liu, Zecheng Lin, Wei Tong, Sheng Zhong, and Jing Shao. The llm already knows: Estimating llm-perceived question difficulty via hidden representations, 2025. URL `https://arxiv.org/abs/2509.12886` . 3, 9 

17 

# **Appendix - Table of Contents** 

|**A **|**The Benefit of Using the TD Error Training Objective**|**19**|
|---|---|---|
|**B**|**Hyperparameters and Experimental Settings**|**19**|
||B.1<br>Response Generation Hyperparameters. . . . . . . . . . . . . . . . . . .|. . . . .<br>19|
||B.2<br>Value / Dopamine Probe Training Hyperparameters . . . . . . . . . . . .|. . . . .<br>19|
||B.3<br>AUC Curve Evaluation Hyperparameters . . . . . . . . . . . . . . . . . .|. . . . .<br>20|
|**C **|**Derivation of the IoU Curve for the Random Baseline**|**20**|
|**D **|**Robustness of the Value Neurons**|**20**|
||D.1<br>Robustness across Different Datasets . . . . . . . . . . . . . . . . . . . .|. . . . .<br>20|
||D.2<br>Robustness across Different Models . . . . . . . . . . . . . . . . . . . .|. . . . .<br>21|
||D.3<br>Robustness across Different Layers . . . . . . . . . . . . . . . . . . . . .|. . . . .<br>21|
|**E **|**Transferability Across Different Datasets: More IoU Curves**|**21**|
|**F**|**Detailed Procedures for Hidden State Normalization**|**22**|
|**G **|**Further Evidence for the Characteristics of Dopamine Neurons**|**22**|
|**H **|**Correlation between Value Neurons and Dopamine Neurons**|**23**|
|**I**|**Value Neuron Analysis at the Final Response Position**|**24**|
|**J**|**Model Confidence Baseline Setup**|**24**|
|**K **|**Potential Limitations and Broader Impacts**|**25**|



18 

# **A The Benefit of Using the TD Error Training Objective** 

One might naturally question the specific benefits of utilizing a Temporal Difference (TD) error training objective as opposed to simply predicting the final reward. To investigate this, we conducted an ablation study where the reward model was trained exclusively on the final reward signal. To compare their effectiveness in identifying value neurons, we evaluated the intervention results of the Qwen-2.5-7B-SimpleRL-Zoo model on the MATH500 dataset, following the methodology described in Section 3.4. Experimental results demonstrate that after zeroing out the same 1% of neurons, the positions identified by the TD-error-trained value probe lead to a more severe degradation in the model’s reasoning capabilities. This suggests that the neurons discovered via TD error are more critical to the underlying reasoning process. 

Table 5: Intervention results for the Qwen-2.5-7B-SimpleRL-Zoo model on the MATH500 dataset. Performance is measured by accuracy after zeroing out a 1% subset of neurons in a single layer. 

|**Layer**|**Value Neurons(TD)**|**Value Neurons(final)**|**Random Neurons**|
|---|---|---|---|
|2|37.0 (-38.2)|74.8 (-0.4)|77.0 (+1.8)|
|3|13.6 (-61.6)|69.0 (-6.2)|73.4 (-1.8)|
|4|29.4 (-45.8)|53.6 (-21.6)|73.8 (-1.4)|
|5|1.2 (-74.0)|68.2 (-7.0)|74.4 (-0.8)|
|Avg|20.3(-54.9)|66.4(-8.8)|74.6(-0.6)|



# **B Hyperparameters and Experimental Settings** 

Response generation is performed on two NVIDIA RTX PRO 6000 Blackwell Server Edition GPUs. Both training and inference are conducted on a single NVIDIA RTX PRO 6000 Blackwell Server Edition GPU. 

## **B.1 Response Generation Hyperparameters** 

The hyperparameters used for response generation are summarized in Table 6. 

Table 6: Hyperparameters used for response generation. 

|**Category**|**Hyperparameter = Value**|
|---|---|
|**Generation**|max_tokens_per_call=16000; temperature=1.0;|
||top_p=0.95; n_sampling=1; prompt_type=qwen-boxed|
|**Inference**|use_vllm=True; gpu_memory_utilization=0.75;|



## **B.2 Value / Dopamine Probe Training Hyperparameters** 

The hyperparameters used for value and dopamine probe training are listed in Table 7. 

Table 7: Hyperparameters used for value and dopamine probe training. 

|**Category**|**Hyperparameter = Value**|
|---|---|
|**Optimization**|optimizer=AdamW; learning_rate=1e-4; weight_decay=0.01|
|**Training**|num_epochs=100; batch_size=4; train_ratio=0.8; gamma=1_−_1e-5; seed=0|
|**Architecture**|hidden_size_→_1024 (value) / 32 (dopamine)_→_1 (two-layer MLP)|



19 

## **B.3 AUC Curve Evaluation Hyperparameters** 

The hyperparameters used for reward subsystem evaluation with neuron pruning are provided in Table 8. 

Table 8: Hyperparameters used for reward subsystem evaluation with neuron pruning. 

**Category Hyperparameter = Value Evaluation** batch_size = 4; train_ratio = 0.8; seed = 0 **Pruning** prune_ratios = {0.0, 0.1, 0.2, 0.3, 0.4, 0.5, 0.6, 0.7, 0.8, 0.9, 0.92, 0.94, 0.96, 0.98, 0.99}; 

# **C Derivation of the IoU Curve for the Random Baseline** 

Let _N_ denote the total number of neurons and _p ∈_ [0 _,_ 1) denote the pruning ratio. Each set contains _k_ = (1 _− p_ ) _N_ neurons selected uniformly at random. For two independently sampled sets _A_ and _B_ , each of size _k_ , the intersection size _|A ∩ B|_ follows a hypergeometric distribution: 



<!-- Start of picture text -->
P ( |A ∩ B|  =  i ) = � ki �� Nk−−ik �<br>� Nk �<br><!-- End of picture text -->

where _i ∈_ [max(0 _,_ 2 _k − N_ ) _, k_ ]. The expected IoU is given by: 



<!-- Start of picture text -->
k<br>� ki �� Nk−−ik � · i<br>E [IoU] = i =max(0� , 2 k−N ) � Nk � 2 k − i<br><!-- End of picture text -->

# **D Robustness of the Value Neurons** 

In this section, we demonstrate that value neurons are robust across various datasets, model scales, layers, and model architectures. 

## **D.1 Robustness across Different Datasets** 

To demonstrate the robustness of value neurons, we investigate whether these findings generalize to other representative task types, such as coding and general instruction-following. To this end, we extend our verification to include MBPP+ [4] (coding) and IFEval [50] (general instructionfollowing). 



<!-- Start of picture text -->
MBPP+ IFEval<br>1.0 1.0<br>0.8 0.8<br>0.6 0.6<br>0.4 0.4<br>0.2 Layer 2 0.2 Layer 2<br>Layer 3 Layer 3<br>0.0 Layer 4 0.0 Layer 4<br>0.0 0.2 0.4 0.6 0.8 1.0 0.0 0.2 0.4 0.6 0.8 1.0<br>Prune Ratio Prune Ratio<br>AUC AUC<br><!-- End of picture text -->

Figure 5: AUC curves for layers 2–4 of the Qwen-2.5-7B-SimpleRL-Zoo model on the MBPP+ and IFEval datasets. Shaded regions indicate uncertainty. 

As shown in Figure 5, the AUC curve remains largely invariant to pruning, demonstrating that the existence of value neurons within the reward subsystem is consistently observed across different types of datasets. 

20 

## **D.2 Robustness across Different Models** 

We primarily focus on models based on the Qwen architecture. In addition to Qwen [5], the Llama [41] and Phi [21] architectures are also widely adopted in the open-source LLM community. To verify the applicability of the reward subsystem across these architectures, we conduct experiments on the MATH500 and ARC dataset using Qwen3.5-0.8B [43], Phi-3.5-mini-instruct [1], Llama-3.1-8BInstruct [20], and Qwen-2.5-14B-SimpleRL-Zoo models. 



<!-- Start of picture text -->
Qwen3.5 0.8B Phi-3.5-mini Llama-3.1-8B Qwen2.5 14B RL<br>1.0 1.0 1.0 1.0<br>0.8 0.8 0.8 0.8<br>0.6 0.6 0.6 0.6<br>0.4 0.4 0.4 0.4<br>0.2 Layer 2 0.2 Layer 2 0.2 Layer 2 0.2 Layer 2<br>Layer 3 Layer 3 Layer 3 Layer 3<br>0.0 Layer 4 0.0 Layer 4 0.0 Layer 4 0.0 Layer 4<br>0.0 0.2 0.4 0.6 0.8 1.0 0.0 0.2 0.4 0.6 0.8 1.0 0.0 0.2 0.4 0.6 0.8 1.0 0.0 0.2 0.4 0.6 0.8 1.0<br>Prune Ratio Prune Ratio Prune Ratio Prune Ratio<br>1.0 1.0 1.0 1.0<br>0.8 0.8 0.8 0.8<br>0.6 0.6 0.6 0.6<br>0.4 0.4 0.4 0.4<br>0.2 Layer 2 0.2 Layer 2 0.2 Layer 2 0.2 Layer 2<br>Layer 3 Layer 3 Layer 3 Layer 3<br>0.0 Layer 4 0.0 Layer 4 0.0 Layer 4 0.0 Layer 4<br>0.0 0.2 0.4 0.6 0.8 1.0 0.0 0.2 0.4 0.6 0.8 1.0 0.0 0.2 0.4 0.6 0.8 1.0 0.0 0.2 0.4 0.6 0.8 1.0<br>Prune Ratio Prune Ratio Prune Ratio Prune Ratio<br>AUC AUC AUC AUC<br>MATH 500<br>ARC AUC AUC AUC AUC<br><!-- End of picture text -->

Figure 6: AUC curves for layers 2–4 of the Qwen-3.5-0.8B, Phi-3.5-mini-instruct, Llama-3.1-8BInstruct, and Qwen-2.5-14B-SimpleRL-Zoo models on the MATH500 and ARC dataset. Shaded regions indicate uncertainty. 

As illustrated in Figure 6, our conclusion regarding the existence of sparse value neurons remains valid for open-source models with different architectures and model scales. 

## **D.3 Robustness across Different Layers** 

In this section, we examine the robustness of the reward subsystem across various layers. For this purpose, we utilize the Qwen-2.5-7B/14B-SimpleRL-Zoo model. 



<!-- Start of picture text -->
Qwen-2.5-7B-SimpleRL-Zoo Qwen-2.5-14B-SimpleRL-Zoo<br>1.0 1.0<br>0.8 0.8<br>0.6 0.6<br>0.4 0.4<br>0.2 0.2<br>Layer 1 Layer 4 Layer 2 Layer 16<br>Layer 2 Layer 5 Layer 4 Layer 28<br>0.0 Layer 3 Layer 8 0.0 Layer 8 Layer 36<br>0.0 0.2 0.4 0.6 0.8 1.0 0.0 0.2 0.4 0.6 0.8 1.0<br>Prune Ratio Prune Ratio<br>AUC AUC<br><!-- End of picture text -->

Figure 7: AUC curves for different layers of the Qwen-2.5-7B/14B-SimpleRL-Zoo model on the GSM8K dataset. 

As shown in Figure 7, we find that the AUC remains largely stable as the pruning ratio rises. 

# **E Transferability Across Different Datasets: More IoU Curves** 

In this section, we provide additional evidence regarding the transferability of value neurons across different datasets. As illustrated in Figure 8, we utilize layer 2 and layer 4 of the Qwen-2.5-14BSimpleRL-Zoo model and compute pairwise IoU curves as a function of the pruning ratio for the 

21 

GSM8K, MATH500, and ARC datasets. In these results, the IoU curves for any two datasets consistently exceed the random baseline. Furthermore, the observation that many IoU curves exhibit a significant upward trend as the pruning ratio approaches 1 remains valid for these layers as well. 



<!-- Start of picture text -->
Layer 2 Layer 4<br>1.0 1.0<br>0.8 0.8<br>0.6 0.6<br>0.4 0.4<br>0.2 GSM8K vs MATH500 0.2 GSM8K vs MATH500<br>GSM8K vs ARC GSM8K vs ARC<br>MATH500 vs ARC MATH500 vs ARC<br>0.0 Random Baseline 0.0 Random Baseline<br>0.0 0.2 0.4 0.6 0.8 1.0 0.0 0.2 0.4 0.6 0.8 1.0<br>Prune Ratio Prune Ratio<br>IoU IoU<br><!-- End of picture text -->

Figure 8: IoU as a function of the pruning ratio. The IoU values for value neurons across different datasets are significantly higher than the random baseline, indicating that for the same LLM, the positions of identified value neurons are closely correlated across tasks. 

# **F Detailed Procedures for Hidden State Normalization** 

For each sample, we perform a single forward pass through the full sequence and extract hidden states from all _L_ transformer layers. Let _hj,n,l_ denote the hidden state at token position _j_ for the _n_ -th neuron in layer _l_ . 

To remove sample-specific baseline activation levels, we apply _z_ -score normalization across the token dimension within each response. Let _j_ 0 denote the token index at which the response begins. For each neuron, we compute: 



<!-- Start of picture text -->
1 1<br>h ¯ n,l = � hj,n,l, σn,l = �( hj,n,l − h ¯ n,l ) 2 , (12)<br>|T | |T |<br>j∈T � j∈T<br><!-- End of picture text -->

where _T_ = _{j_ 0 _, j_ 0 + 1 _, . . . , J}_ is the set of response token positions and _J_ is the last token position. The normalized activation is: 



<!-- Start of picture text -->
h ˜ j,n,l = hj,n,l − h ¯ n,l , ϵ  = 10 − 8 . (13)<br>σn,l  +  ϵ<br><!-- End of picture text -->

Motivated by neuroscience, where dopaminergic responses are measured as average firing rates over a temporal window, we aggregate activations at the paragraph level rather than at individual token positions. Let _Tt ⊂T_ denote the set of token positions corresponding to paragraph _ct_ . The paragraph-level representation is the mean of the normalized activations over its tokens: 



<!-- Start of picture text -->
h ˜( st, l ) =  � h ˜ j,n,l  d ∈ R d . (14)<br>|Tt|<br> 1 j∈Tt  n =1<br><!-- End of picture text -->

# **G Further Evidence for the Characteristics of Dopamine Neurons** 

To verify the robustness of the dopamine neurons’ existence, we conduct further experiments using the Minerva Math dataset. We maintain the previously established experimental setup, selecting the top 50 neurons in each layer as dopamine neurons on the Minerva Math dataset. Notably, we observe a significant overlap between these dopamine neurons and those identified earlier on the MATH500 dataset; in particular, the 1517-th neuron in layer 5 remains among the dopamine neurons. 

Consequently, we continue to investigate the predictive capacity of this neuron. Our findings confirm that it consistently displays a period of low activation when the model initially predicts a high value 

22 



<!-- Start of picture text -->
(a) Positive Surprise (b) Negative Surprise<br>Find the general solution of the differential equation y' = x - 2y analytically<br>For omega >= 0, ..., x''+4 x=cos (omega t). ... For what value of omega does  using integrating factors, solving for y. Note that a function u(t) such that u<br>resonance occur? x' + u p x = d/dt(u x) is an integrating factor. Additionally, note that a<br>general solution to a differential equation has the form x = xp + c xh where<br>xh is a nonzero solution of the homogeneous equation x' + p x = 0.<br>Peak<br>Trough<br>To determine the value of omega for which resonance occurs, we need to  To find the general solution of the differential equation y' = x - 2y using<br>understand when the system is most strongly driven by the external force.  integrating factors, we will follow these steps: Rewrite the differential<br>Resonance happens when the frequency of the external force matches the  equation in standard form: y' + 2y = x Identify the integrating factor: The<br>natural frequency of the system. The given differential equation is: x'' + 4x =  integrating factor mu(t) is given by: mu(t) = e^(integral 2 dt) =<br>cos(omega t)First, let's find the natural frequency of the system. The natural  e^(2t)Multiply the entire differential equation by the integrating factor:<br>frequency is determined by the homogeneous part of the differential  e^(2t) y' + 2e^(2t) y = e^(2t) x Recognize the left-hand side as the derivative<br>equation, which is: x'' + 4x = 0 The characteristic equation for this  of a product: d/dt (e^(2t) y) = e^(2t) x Integrate both sides with respect to t:<br>homogeneous differential equation is: r^2 + 4 = 0 Solving for r, we get: r^2  integral d/dt (e^(2t) y) dt = integral e^(2t) x dt e^(2t) y = integral e^(2t) x dt<br>= -4 => r = +/- 2i  The natural frequency omega_0 is the absolute value of  + C Solve the integral on the right-hand side: To solve integral e^(2t) x dt,<br>the imaginary part of the roots,  so: omega_0 = 2 Resonance occurs when the  we need to know the function x.  However, since x is a function of t, let's<br>frequency of the external force omega matches the natural frequency of the  assume x = t for simplicity (as it is common in such problems if not<br>system omega_0. Therefore, resonance occurs when: omega = omega_0 =  specified otherwise) : integral e^(2t) t dt We use integration by parts where u<br>2Thus, the value of omega for which resonance occurs is: 2 = t and dv = e^(2t) dt: du = dt and v = 1/2 e^(2t) integral e^(2t) t dt = t * 1/2<br>e^(2t) - integral 1/2 e^(2t) dt = 1/2 t e^(2t) - 1/2 integral e^(2t) dt = 1/2 t<br>Key Observation e^(2t) - 1/2 * 1/2 e^(2t) = 1/2 t e^(2t) - 1/4 e^(2t) = 1/4 e^(2t) (2t -<br>1)Substitute back into the equation: e^(2t) y = 1/4 e^(2t) (2t - 1) + C Divide<br>both sides by e^(2t) to solve for y: y = 1/4 (2t - 1) + C e^(-2t) y = 1/2 t - 1/4<br>+ C e^(-2t) Therefore, the general solution to the differential equation y' = x<br>- 2y is: y = 1/2 t - 1/4 + C e^(-2t) Wrong Step<br>QUESTION QUESTION<br>RESPONSE RESPONSE<br><!-- End of picture text -->

Figure 9: Dopamine neurons encode information regarding the model’s prediction error for the current state. (a) **Positive Surprise:** The model initially lacks confidence in answering the problem but ultimately provides the correct solution. This neuron exhibits a significant peak when the model identifies a critical logical step and subsequently derives the final key result. (b) **Negative Surprise:** Conversely, the model begins with high confidence but fails to solve the problem correctly. The neuron displays a distinct trough at the exact moment a wrong step occurs. 

but fails to obtain a reward, and a period of high activation when the model initially predicts a low value but ultimately succeeds. 

As illustrated in Figure 9, this neuron encounters both a positive surprise and a negative surprise. In the case of the positive surprise shown in Figure 9(a), the model initially exhibits low confidence in completing the task. However, during the inference process (around the 200th token), the model derives a key conclusion, resulting in a high TD error; consequently, we observe a sharp spike in the neuron’s activation level. Since the subsequent reasoning proceeds steadily, the TD error remains low as the following steps become predictable, leading to the neuron’s activation returning to a relatively low state. These observations suggest that dopamine neurons exhibit higher activation levels when the model acquires unexpected rewards or makes significant progress. 

Conversely, in the negative surprise shown in Figure 9(b), the model begins with high confidence. During the initial stage of inference, the model follows a correct path and even provides the critical modeling logic within the first 300 tokens. However, between the 300th and 400th tokens, the model commits an error, leading to a significant negative TD error and a corresponding suppression in the neuron’s activation. 

Thus, our visualization on the Minerva Math dataset consistently demonstrates a close correlation between the TD error during inference and neuronal activation levels, further substantiating the fundamental properties of dopamine neurons. 

# **H Correlation between Value Neurons and Dopamine Neurons** 

Given that value neurons and dopamine neurons both belong to the reward subsystem, we hypothesize that they are functionally interconnected and exert mutual influence. To verify this, we perform an 

23 

ablation experiment where we zero out the activation values of value neurons in earlier layers and observe the resulting changes in the activation trajectories of dopamine neurons in subsequent layers. As a control, we compare this with the effect of zeroing out an equivalent number of randomly selected neurons in the same layers. If perturbing the value neurons leads to a significantly more pronounced alteration in the dopamine neurons’ activation curves compared to the random perturbation, it would indicate a close relationship between value neurons and dopamine neurons. 





Figure 10: The activation curves of a dopamine neuron across states under different ablation conditions. The yellow line represents the original trajectory, the blue line shows the result of zeroing 20% random neurons, and the red line depicts the result of zeroing the top 20% value neurons. While random ablation has a minimal impact on the overall trend, value neuron ablation significantly alters the trajectory of the curve. This indicates a close correlation between value and dopamine neurons. 

We use the Qwen-2.5-14B-SimpleRL-Zoo model evaluated on the MATH500 dataset, and compare the effects of zeroing out the top 20% of value neurons (identified by the highest _L_ 1 norm in the value probe) versus zeroing out 20% of randomly selected neurons. We then analyze the deviations in the normalized activation levels of the 1517-th neuron in layer 5 relative to its original trajectory. 

As shown in Figure 10, while the blue line (random ablation) remains largely consistent with the original yellow curve aside from minor numerical fluctuations, the red line (value neuron ablation) exhibits fundamental differences. Specifically, the positions of the activation peaks and troughs shift significantly, causing the neuron to lose the characteristic properties of a dopamine neuron encoding prediction error. These results demonstrate that value and dopamine neurons are closely related, as disrupting a small subset of value neurons is sufficient to significantly impair the predictive performance of dopamine neurons. 

# **I Value Neuron Analysis at the Final Response Position** 

The experiments in the main paper evaluate value neurons using hidden states at the initial input position _s_ 0, i.e., after the problem input but before the model begins generating its response. This setting tests whether the reward subsystem has already formed an assessment of the expected value prior to generation, but the signal at this position is relatively weak since the model has not yet begun reasoning. 

A complementary setting is to evaluate value neurons at the last token of the model’s completed response, where the reward-relevant signal can be expected to be stronger as the model has access to its full reasoning trajectory. We conduct this analysis using Phi-3.5-mini-instruct, Qwen-2.5-7BSimpleRL-Zoo, Qwen-2.5-14B-SimpleRL-Zoo, and Llama-3.1-8B-Instruct on the Minerva Math [29] dataset. 

As shown in Figure 11, the AUC remains mostly stable above 0.8, substantially higher than the pregeneration setting reported in the main paper. The consistency of this result across architectures and scales confirms that value neurons reliably encode reward information at both ends of the generation process, further strengthening the evidence for a sparse reward subsystem within LLM hidden states. 

# **J Model Confidence Baseline Setup** 

**Verbal Confidence.** In this straightforward baseline, we input the question into the LLM and use the prompt, _’\n\n Rate your confidence in answering this question correctly from 0 to 1 (where 0 means no confidence and 1 means complete confidence). Only output a single number between 0 and_ 

24 



<!-- Start of picture text -->
Phi-3.5-mini Qwen-2.5-7B-SimpleRL<br>1.0 1.0<br>0.8 0.8<br>0.6 0.6<br>0.4 0.4<br>0.2 Layer 2 0.2 Layer 2<br>Layer 3 Layer 3<br>0.0 Layer 4 0.0 Layer 4<br>0.0 0.2 0.4 0.6 0.8 1.0 0.0 0.2 0.4 0.6 0.8 1.0<br>Prune Ratio Prune Ratio<br>Llama-3.1-8B Qwen-2.5-14B-SimpleRL<br>1.0 1.0<br>0.8 0.8<br>0.6 0.6<br>0.4 0.4<br>0.2 Layer 2 0.2 Layer 2<br>Layer 3 Layer 3<br>0.0 Layer 4 0.0 Layer 4<br>0.0 0.2 0.4 0.6 0.8 1.0 0.0 0.2 0.4 0.6 0.8 1.0<br>Prune Ratio Prune Ratio<br>AUC AUC<br>AUC AUC<br><!-- End of picture text -->

Figure 11: AUC curves at the final response position for four models on the Minerva Math dataset. The AUC remains mostly stable above 0.8 across a wide range of pruning ratios. Shaded regions indicate uncertainty. 

_1. Do not try to solve the question.’_ to elicit a confidence score. If the model fails to produce a valid numerical output, we resample until a score is obtained. 

**Token Confidence.** In this baseline, we utilize the log probability (log _p_ ) of the most likely token at the first generated position as a metric for the model’s confidence. 

**Latent Correctness Direction (LCD).** We re-implement the method proposed by [9] within our experimental setting. It is noteworthy that the baseline method utilizes the full set of neurons for prediction, so it cannot provide any guidance regarding the existence of the value neurons or the localization of neurons. In contrast, our approach utilizes significantly fewer hidden state dimensions than the baseline. 

# **K Potential Limitations and Broader Impacts** 

**Potential Limitations.** We acknowledge the following limitations of the paper: 

(1) While our benchmarks cover a diverse range of tasks including mathematics, reasoning, coding, and general instruction following, our method requires reward signals from the environment and has not been tested on tasks where such signals are difficult to obtain, such as open-ended generation tasks. 

(2) Due to resource and computational constraints, we have not investigated whether similar phenomena exist in models larger than 32B. 

**Broader Impacts.** Our work identifies sparse neurons that encode reward-related information in LLMs, which has implications for both interpretability and control. On the positive side, understanding where reward information resides can improve transparency in LLM reasoning and enable more efficient confidence estimation and reward modeling. However, this capability also raises concerns. Neuron-level interventions on reward subsystems could potentially be used to manipulate model behavior in unintended ways, for example by selectively suppressing or amplifying reward signals to bypass safety mechanisms. We encourage future work to investigate the robustness of these neurons under adversarial settings and to develop safeguards before deploying neuron-level control mechanisms in practice. 

25 

