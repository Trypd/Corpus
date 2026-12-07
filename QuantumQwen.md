## **Multi-head Quantum Neural Networks: Replacing Transformer Blocks with NISQ Modules inside a 30-Billion-Parameter LLM** 

Maforikan Amoussou,<sup>1, 2</sup> Borja Aizpurua,<sup>3, 4</sup> Sukhbinder Singh,<sup>1</sup> Rom´an Or´us,<sup>3, 5, 6</sup> and Hans-Arno Jacobsen<sup>2</sup> 

> 1 _Multiverse Computing, Toronto, Ontario, Canada_ 

> 2 _The Edward S. Rogers Sr. Department of Electrical and Computer Engineering - University of Toronto, Toronto, Ontario, Canada_ 

> 3 _Multiverse Computing, San Sebasti´an, Spain_ 

> 4 _Department of Basic Sciences, Tecnun - University of Navarra, San Sebasti´an, Spain_ 

> 5 _Donostia International Physics Center, San Sebasti´an, Spain_ 

> 6 _Ikerbasque Foundation for Science, Bilbao, Spain_ 

We introduce the multi-head quantum neural network (QNN), a quantum module compatible with noisy intermediate-scale quantum (NISQ) devices that can replace transformer blocks inside pre-trained large language models (LLMs) with little loss in accuracy and with far fewer parameters than the blocks it replaces. Encoding a model’s _D_ hidden neurons into a qubit register is the obstacle: amplitude encoding scales poorly in circuit depth and angle encoding in qubit count, so neither is practical at production-scale width. We instead partition the hidden space into _k_ disjoint heads, angle-encode each into its own _nq_ -qubit register, process the heads in parallel, and couple them through constrained classical linear layers, the _mixers_ . Performing surgery on Qwen330B-A3B-Instruct-2507, we show that a single multi-head QNN with 145 281 trainable parameters ( _D_ = 2048, _k_ = 32, _nq_ = 8, _L_ = 4) can replace a contiguous span of eight transformer blocks, displacing 16 _._ 33% of the model’s parameters. Ablations show that, for a single replaced block, the quantum heads (circuits followed by a learned readout), and not the classical mixers alone, recover the displaced function, whereas for fused spans the mixers alone come within 1–3% of the full module in perplexity. Whether this benefit is specific to trained, entangling quantum circuits is not established: controls that switch the entangler off (two seeds), or freeze the circuit at its initial or at uniformly random angles (one seed), beat the full module on held-out perplexity, and a parameter-matched classical multilayer perceptron remains a few percent ahead of the full module. We train classically with exact statevector simulation, then execute the quantum heads of our fusion checkpoints on a 156-qubit IBM Heron processor, showing that NISQ-scale quantum modules can be installed in a production-scale LLM and run on existing hardware. 

### **I. INTRODUCTION** 

Quantum machine learning (QML) has been developed almost entirely at small scale. QML models are trained on low-dimensional inputs and benchmark tasks of a few dozen features [1, 2], while modern classical machine learning models carry hidden states of thousands of dimensions inside networks of hundreds of billions of weights. QML work that has reached large language models (LLMs) at all has either adapted classical layers (converting trained weights into quantum-executable form through tensor-network disentanglers [3, 4], or training unitary adapters on a converted model, which changes its function, and executing them on quantum hardware [3, 5]), or added quantum components to small language models, as in the hybrid quantum transformer HyQuT [6], which replaces about 10% of the parameters of a 150-million-parameter model. Other groups have pursued quantum-assisted LLMs along related lines, including fine-tuning [7], distillation [8, 9] and naturallanguage generation [10]. Quantum self-attention layers have been proposed for small text and image classifiers [11, 12] and inside hybrid transformers [13]. 

In this paper, we introduce a quantum module, the _multi-head quantum neural network_ (QNN), a straightforward way of encoding an activation vector of the _D_ 

input neurons into a quantum state and then processing that state with a QNN whose outputs, with one upload per feature, are multilinear trigonometric polynomials of the encoded features with one learned frequency per feature. We partition _D_ neurons into _k_ heads of size _dh ≪ D_ , dense angle-encode [14] each segment into its own small register, and process the heads in parallel with independent QNNs. 

We then demonstrate one application of multihead QNNs: they can replace transformer blocks inside Qwen3-30B-A3B-Instruct-2507 [15, 16] (hereafter Qwen3-30B-A3B), a production-scale LLM. The module is not specific to this application, and QNNs of this kind are widely studied as machine-learning models [17–22]; here it approximates the function of a displaced block. It embeds narrow, shallow quantum circuits inside a wide classical network, and the growing width of the host model is absorbed by the number of heads rather than by the size of any one register. 

It is not obvious that a transformer block should be replaceable by a quantum component at all. The reason to think it might be is redundancy. A trained transformer tolerates the outright removal of entire blocks with surprisingly little loss [23, 24], trained lightweight modules can stand in for the removed layers [25], and the same premise underwrites pruning [26], quantization [27], and low-rank or tensor-network factorization [28]: the func- 

2 

tion of a block can often be supplied by something far smaller than the block itself. Nothing then requires that what supplies it be a classical neural network. 

We demonstrate that a multi-head QNN can indeed effectively replace a span of eight blocks (the widest we tested that stays within about 1% of the unmodified model in perplexity on both held-out sets), displacing 16.33% of the model’s parameters. We execute the quantum heads of the five fusion checkpoints on a 156-qubit IBM Heron quantum processor for the first prompt token, and for _N_ = 8 at every decoding step of two 15-token generations, with the rest of the model on GPUs (Sec. III D). These runs show that the circuits execute as compiled on hardware that exists today. To our knowledge, this is the first replacement of transformer-block function by a quantum module in an LLM of this size. We claim no quantum advantage and nothing here is a new capability for the LLM itself; a parameter-matched classical multilayer perceptron (MLP) is ahead of it in perplexity, by a few percent, in all but one of our comparisons. What is new is the application: a demonstration that NISQscale circuits can take on part of a production model’s function at all, where the classical analogue, replacing pruned layers with a trained lightweight module [25], is established. 

Our principal motivation is the engineering question of whether a large-scale hybrid quantum–classical LLM can be built and run, and this is the only question the paper addresses. A further, more forward-looking motivation is _parameter efficiency_ : a circuit layer on _nq_ qubits stores _O_ ( _nq_ ) parameters while acting on a 2<sup>_nq_</sup> - dimensional space, so a circuit that supplies the function of a transformer block may do so with far fewer stored weights. At NISQ scale this concerns parameter counts alone, since circuits of the size we use can be simulated exactly on classical hardware. Larger circuits would leave that regime, though whether a useful window exists there remains unclear: trainability degrades as circuits grow [29–32], and the structural restrictions that mitigate this may also preserve classical simulability [33]. 

Our contributions are: 

- the multi-head QNN, whose width scales with the number of heads rather than with any one register (Sec. II); 

- replacement of one block, or of spans of up to sixteen blocks, of Qwen3-30B-A3B by one such module, against identity-skip, ablations and a parameter-matched MLP, with near-parity on heldout perplexity up to eight fused blocks (Sec. III); 

- execution of the trained heads of the five fusion checkpoints on a 156-qubit IBM Heron processor, with per-observable deviations from statevector simulation measured for _N_ = 8 over full generations (Sec. III D); and 

- an analysis of the learned readout and a statement of what the evidence does not show, including circuit controls showing that the benefit does not re- 

quire trained or entangled circuits, and the controls it still lacks (Sec. IV). 

Sec. II describes the architecture, Sec. III the replacement experiments and the hardware execution (Sec. III D), Sec. IV the comparison with a parametermatched (classical) MLP and the limits of the replacement, and Sec. V concludes. Complete data and protocols are given in the appendices. 

### **II. MULTI-HEAD QUANTUM NEURAL NETWORKS** 

Amplitude encoding is the most qubit-efficient way of encoding data into a quantum circuit, packing _D_ amplitudes into log2 _D_ qubits. The cost, however, is hidden in state preparation: loading a generic _D_ - dimensional vector into log2 _D_ qubits requires circuits of depth _O_ ( _D_ ) [34, 35], far beyond what NISQ hardware can execute coherently. 

Angle encoding inverts the trade-off. Each activation is written into the rotation angle of a single-qubit gate, so state preparation costs a single shallow layer of gates and remains well within the coherence budget of presentday devices. The width, however, now grows linearly rather than logarithmically with the number of encoded features, and, given current frontier models’ hidden dimensions, is far outside the NISQ regime. 

Neither is practical at the scale of a contemporary LLM. A multi-head QNN instead distributes the hidden state across many small QNNs evaluated in parallel, each using dense angle encoding (DAE) together with layerwise uploads [36] across _L_ circuit layers, so that a single circuit ingests 2 _nqL_ features. While the number of qubits available to one QNN is constrained by hardware and by the onset of barren plateaus [29, 32], no such constraint applies to the number of independent QNNs evaluated in parallel. We accordingly instantiate _k_ heads such that _D_ = 2 _nqLk_ , partitioning the _D_ -dimensional feature vector **x** into _k_ disjoint subspaces and assigning one QNN to apply a nonlinear transformation to each. Here _nq_ and _L_ are chosen to keep the resulting circuits executable on current hardware at tolerable error rates, and _k_ absorbs the remaining width of the model. We write _dh_ = 2 _nqL_ for the width of a single head’s subspace (for a single upload pass; variants with several passes re-upload features, see Appendix A1). 

Both register width and circuit depth constrain this choice. On the hardware side, error accumulates with both: more qubits means more physical error channels held coherent at once, and more layers means a longer two-qubit chain in which those errors compound. On the optimization side, both enter the barren-plateau literature [29–32, 37], where the variance of the loss gradient decays exponentially in the system size and is further suppressed as the circuit approaches the expressivity of a random unitary at increasing depth. Depth, set by the ( _nq −_ 1) _L_ two-qubit rotations of a head, dominates the 

3 

compiled cost we report in Sec. III D and is the more limiting of the two in getting a circuit to execute at useful fidelity. 

The construction partitions along width, holding _nq_ small and absorbing the model’s growth into _k_ , rather than deepening or widening a single register; the open _Rzz_ chain and fractional-gate compilation (Sec. III D) keep each register cheap to execute. 

### **A. Mixers** 

The construction above has one immediate limitation. Because the heads are mutually independent, they cannot exchange information, and the map they collectively realize is block-separable in the _D_ -dimensional feature vector **x** : each of the _k_ blocks is transformed independently. Attention heads inside a multi-head attention block likewise act on separate subspaces of the activation space, but they are coupled by dense projections into and out of those subspaces [38]; a purely blockseparable quantum module, with no communication between heads, would therefore be poorly matched to the computation it replaces. 

The activation **x** is first mixed by a constrained linear transform **M** 1 = **Λ** 2 **HΛ** 1, where **H** is the fixed normalized Sylvester–Hadamard matrix and **Λ** _i_ = diag( **_λ_** _i_ ) are trainable diagonal matrices. A hyperbolic tangent then bounds the mixed features before they are embedded as rotation angles. Each head acts on its own subspace of the resulting vector, and a second transform **M** 2 of the same form, carrying its own independent pair of diagonals, mixes the head outputs. The total module is thus 



<!-- Start of picture text -->
g Θ ( x ) =  M 2  f QNNs(tanh( M 1 x ))  , (1)<br><!-- End of picture text -->

where **Θ** collects all trainable parameters of the module. It is shown schematically in Fig. 1. 

Hybrid quantum–classical models risk having a classical component expressive enough to solve the task alone, reducing the quantum module to an ornament [40]; we use the constrained form above, rather than an unconstrained dense matrix, to guard against this. It also grows linearly rather than quadratically in _D_ (a threeorder-of-magnitude reduction at _D ∼_ 10<sup>3</sup> ) and the fixed Hadamard factor admits an _O_ ( _D_ log _D_ ) evaluation via the fast Walsh–Hadamard transform. Sec. III quantifies the quantum and mixer components’ contributions directly. 

### **B. Circuit design and readout** 

Individual head circuits depart from standard QNN practice in three respects, each motivated by the need to route a large hidden state through a small register. 

The first concerns how data enters the circuit. Contemporary QNNs rely heavily on data re-uploading, in 

which the same features are encoded repeatedly on the same qubits across successive layers [41]; this enlarges the Fourier spectrum accessible to the model and, with it, its expressivity [42]. We instead employ layerwise uploads [36], encoding _different_ features on the same qubits at different layers. This raises the number of features a single circuit can accept without increasing the qubit count, at the cost of the additional frequencies that repetition would have supplied. In effect we trade accessible frequencies for a different form of nonlinearity, namely multivariate interactions among the encoded features in the expectation values of the measured Pauli strings. The circuits additionally apply a trainable affine map _xi → aixi_ + _bi_ to each feature before encoding (here _xi_ denotes the _i_ -th component of a head’s input tanh( **M** 1 **x** ), not of the raw activation), so that every head can learn its own Fourier scales rather than inheriting a fixed spectrum from the encoding [43]. 

The second architectural deviation concerns how information leaves the circuit. Writing _U_ ( **x** _,_ **_θ_** ) for the full unitary of a head, the measured features are the expectation values 



<!-- Start of picture text -->
ϕi ( x ) =  ⟨ 0 | ⊗nq U † ( x ,  θ )  Pi U ( x ,  θ ) | 0 ⟩ ⊗nq , i  = 1 , . . . , m,<br>(2)<br><!-- End of picture text -->

where _{Pi}_<sup>_m_</sup> _i_ =1<sup>isapoolof</sup><sup>_m_operatorsratherthanthe</sup> single first-order observable that is conventionally used. The candidate pool comprises the 4 _nq_ single-qubit terms _{I, X, Y, Z}_ on every qubit (the _I_ terms are constant and act as a bias in the readout), together with the 9 two-qubit strings _{X, Y, Z} ⊗{X, Y, Z}_ on each of the _nq_ nearest-neighbour pairs of the ring (including the wraparound pair, although the entangler below is an open chain), for 13 _nq_ candidates. It is filled to _m_ observables per head by taking all 4 _nq_ single-qubit terms and drawing the remaining _m −_ 4 _nq_ from the two-qubit candidates by a fixed seeded sample without replacement; here _m_ = _dh_ = 64, so 32 single-qubit terms are joined by 32 of the 72 two-qubit candidates. Reading out a single string would discard an overwhelming fraction of the 4<sup>_nq_</sup> _−_ 1 non-identity Pauli observables available on _nq_ qubits, and since different strings are unequally informative for a given ansatz, committing to one in advance is a strong and largely arbitrary restriction. Although many of these observables commute, evaluating a pool of them provides a richer set of nonlinear basis functions for the readout than a single expectation value can. The twoqubit subset is drawn at random rather than ranked by an expressibility criterion because standard expressibility measures are defined over the circuit ensemble rather than over individual observables [44], leaving no efficient way to order Pauli strings for this task in advance; random selection also avoids an unexamined bias in which correlations the model can access. Restricting the twoqubit candidates to nearest-neighbour pairs rather than all � _n_ 2 _q_ � keeps the pool aligned with the correlations a shallow local entangler can generate. The third architectural deviation concerns what is done with the measured features. Following common 

4 



<!-- Start of picture text -->
Original Layer<br>Qwen3-30B-A3B-Instruct-2507<br>48 layers · hidden dim 2048 · MoE: 128 experts, 8 active<br>Token<br>Embedding MoE<br>Self- router →<br>Transformer Block 0 x RMSNorm + RMSNorm ... ... + y<br>Attention 8 of 128<br>Transformer Block 1 experts<br>...<br>Target Transformer Block replace<br>...<br>Transformer Block 47 QNNs<br>Constrained 32 heads Constrained<br>RMSNorm x tanh ... ... ×α + y<br>Linear Mixer ( j = 1 , . . . , k ) Linear Mixer<br>8 qubits each<br>LM Head<br>residual x<br>Multi-head QNN Layer<br><!-- End of picture text -->

FIG. 1. Integration of the multi-head QNN block into Qwen3-30B-A3B, a 48-layer mixture-of-experts (MoE) model with hidden dimension _D_ = 2048. **Left:** a standard transformer block, consisting of self-attention preceded by RMSNorm [39] and a sparse MoE feed-forward network that routes each token to 8 of 128 experts, each wrapped in a residual connection. **Right:** the multi-head QNN block that replaces it at the target layer. The activation **x** is mixed by the constrained linear transform **M** 1 = **Λ** 2 **HΛ** 1, bounded by a tanh nonlinearity, distributed across _k_ = 32 independent 8-qubit QNN heads acting on disjoint 64-dimensional subspaces, and recombined by a second constrained transform **M** 2. The block output is scaled by _α_ and returned to the residual stream. All remaining blocks of the base model are left untouched. 

practice in QML, we place a trainable linear readout after measurement [45, 46]. This is natural on physical grounds: observables are Hermitian, and any real linear combination of Pauli operators is Hermitian by linearity, so the readout does not take the model outside the space of valid measurements. The output of head _j_ is therefore 

tive by the processor’s fractional gate set, the head’s logical two-qubit rotations map one-to-one onto device gates with zero routing overhead. A single layer of the eightqubit circuit is shown in Fig. 2. 

### **C. Instantiation in Qwen3-30B-A3B** 



<!-- Start of picture text -->
m<br>zr ( j ) = � Wri ( j ) ϕ ( i j )( x ) , r = 1 , . . . , dh, (3)<br>i =1<br><!-- End of picture text -->

with _W_<sup>(</sup><sup>_j_)</sup> a real _dh × m_ weight matrix and _ϕ_<sup>(</sup> _i_<sup>_j_)</sup> the nonlinear basis functions generated by the circuit. Taken together, the Pauli pool and the learned readout realize _dh_ Hermitian observables per head, _Or_<sup>(</sup><sup>_j_)</sup> =<sup>�</sup> _i_<sup>_W_(</sup> _ri_<sup>_j_)</sup><sup>_Pi_,</sup> which are optimized directly for the task. Because each head acts only within its own subspace, the readout across all heads is block diagonal, and its parameter count is small relative to that of a dense _D × D_ readout. 

For the ansatz itself we use a DAE circuit in which each layer encodes two features per qubit through _Ry_ and _Rz_ rotations, applies a layer of variational _Rx_ gates, and entangles with an open, linearly connected chain of _nq −_ 1 _Rzz_ gates (no wraparound edge). We adopt this construction for its hardware efficiency, its simplicity, and its avoidance of costly routing: all two-body gates act on nearest neighbours, so no SWAP networks are required on a linear-connectivity device [47, 48]. This choice is made for the device rather than justified after the fact, and Sec. III D reports what it buys: with _Rzz_ made na- 

In this paper, we use multi-head QNNs to replace transformer blocks of the open-weight model Qwen3-30BA3B, a 30-billion-parameter mixture-of-experts transformer in which only the top-ranked experts are activated for any given token, so that roughly 3 billion parameters are active per token [49–51]. As illustrated in Fig. 1, we replace a target transformer block with a multi-head QNN block whose contribution to the residual stream is scaled by a learned factor _α_ [52, 53], 



<!-- Start of picture text -->
y  =  x  +  α g Θ ( x ) , (4)<br><!-- End of picture text -->

where **y** is the transformed activation. The role of _α_ is to stabilize training and to keep the residual addition at a scale the surrounding network can absorb. In practice _α_ settles to small values over training, and its magnitude is _not_ on its own a valid measure of the block’s influence, because the diagonal factors of **M** 1 and **M** 2 are free to rescale the signal internally; Sec. IV sets out the one limit in which the gate is nonetheless informative. 

In practice we set _nq_ = 8, _L_ = 4 and _k_ = 32, so that _D_ = 2 _nqLk_ = 2048 matches the hidden dimension of Qwen3-30B-A3B and each head is responsible for 

5 



<!-- Start of picture text -->
one layer, repeated L times (each repeat encodes new features)<br>| 0 ⟩ Ry ( a 1 x 1+ b 1) Rz ( a 2 x 2+ b 2) Rx ( θ 1)<br>Rzz ( γ 1)<br>| 0 ⟩ Ry ( a 3 x 3+ b 3) Rz ( a 4 x 4+ b 4) Rx ( θ 2)<br>Rzz ( γ 2)<br>| 0 ⟩ Ry ( a 5 x 5+ b 5) Rz ( a 6 x 6+ b 6) Rx ( θ 3)<br>Rzz ( γ 3)<br>| 0 ⟩ Ry ( a 7 x 7+ b 7) Rz ( a 8 x 8+ b 8) Rx ( θ 4)<br>Rzz ( γ 4)<br>| 0 ⟩ Ry ( a 9 x 9+ b 9) Rz ( a 10 x 10+ b 10) Rx ( θ 5)<br>Rzz ( γ 5)<br>| 0 ⟩ Ry ( a 11 x 11+ b 11) Rz ( a 12 x 12+ b 12) Rx ( θ 6)<br>Rzz ( γ 6)<br>| 0 ⟩ Ry ( a 13 x 13+ b 13) Rz ( a 14 x 14+ b 14) Rx ( θ 7)<br>Rzz ( γ 7)<br>| 0 ⟩ Ry ( a 15 x 15+ b 15) Rz ( a 16 x 16+ b 16) Rx ( θ 8)<br><!-- End of picture text -->

**Pauli pool, after layer** _L_ 

FIG. 2. One layer of an eight-qubit head circuit of the multihead QNN. Each qubit receives two features through dense angle encoding, as _Ry_ and _Rz_ rotations whose angles are trainable affine functions _aixi_ + _bi_ of the input, allowing each head to learn its own Fourier scales [43]. A layer of variational _Rx_ ( _θ_ ) gates follows, and entanglement is generated by an open chain of _nq −_ 1 = 7 separate nearest-neighbour _Rzz_ ( _γj_ ) gates with no wraparound edge, matching the linearconnectivity ansatz described in the text and the two-qubit gate counts reported in Sec. III D (the gates commute, so the chain is drawn in two parallel steps). The dashed box is repeated _L_ = 4 times in the deployed model; successive layers encode distinct features rather than re-uploading the same ones, so that a single circuit ingests 2 _nqL_ = 64 features, and the Pauli observables are measured once, after layer _L_ . 

a _dh_ = 2 _nqL_ = 64-dimensional subspace of the activations. Table I summarizes the resulting parameter budget; Appendix A1 gives the same breakdown for every ablation condition and for the register-width and uploaddepth variants, together with the fixed min–max interface buffers that Eq. (4) suppresses. 

The entire block carries 1 _._ 45 _×_ 10<sup>5</sup> trainable parameters, of which the learned readout accounts for roughly 90% at this choice of _m_ ; the two constrained mixers together contribute 8 192, against the 8 _._ 4 _×_ 10<sup>6</sup> that two unconstrained 2048 _×_ 2048 matrices would require, and against the 6 _._ 23 _×_ 10<sup>8</sup> of the block being replaced. Because the readout scales as _dh · m · k_ while the circuit parameters scale as _O_ ( _nqLk_ ), the readout dominates the budget whenever _m_ is comparable to _dh_ , and the parameter accounting below should be read as specific to _m_ = _dh_ = 64 rather than as a property of the architecture. 

We probe three levels of replacement. The first is single-block replacement, in which one target transformer block is replaced by a single multi-head QNN block as in Eq. (4), isolating the contribution of one instance of the module at one depth. The second replacement level is _block fusion_ , in which a contiguous span of several transformer blocks is collapsed into a _single_ multi-head QNN block trained to reproduce the joint effect of the span. 

The third is disjoint multi-block replacement, in which several non-adjacent target blocks are each replaced by their own independent multi-head QNN block within the same model. Together these scenarios probe three separate questions: whether a single block is replaceable, whether multiple adjacent blocks are jointly replaceable, and whether replacement composes across depth. 

Training proceeds in two stages. The base model’s weights are frozen throughout, and the multi-head QNN is the only trainable component. 

In Stage 1 we train the multi-head QNN to reproduce the output of the target transformer block, without regard to the output of the full model. We pass calibration data through the network and record the activation entering the target block as **x** , and the activation leaving it (that is, entering the following block) as **y** . Writing **y** ˜ for the multi-head QNN’s output on the same input **x** , we minimize the combination of a mean squared error (MSE) and a cosine-similarity term, 



<!-- Start of picture text -->
L  = MSE( y ,  ˜ y )  − 0 . 1 cos( y ,  ˜ y ) , (5)<br><!-- End of picture text -->

where the MSE enforces agreement in magnitude and the cosine term, weighted by 0 _._ 1, enforces agreement in direction. 

In Stage 2 we fine-tune the resulting module end to end on the model’s usual next-token prediction loss. The multi-head QNN remains the only trainable component; all other transformer blocks and the MoE routers stay frozen. 

Both stages use _webmix_ , an internal training mixture of web, encyclopedic and educational text sources (Wikipedia, FineWeb-Edu, DCLM-Edu and smaller math and synthetic-text components), and the Adam optimizer [54]. The per-stage optimizer settings, including learning rate, batch size and step budget for each stage, are given in Appendix A2. Checkpoints are selected by validation perplexity on a disjoint 256-sequence tail evaluated every 500 steps; the full protocol and the separation between training, validation and evaluation corpora are set out in Appendix A2. Since webmix contains Wikipedia, we checked the overlap: no 13-gram of WikiText-2 test and fewer than 0 _._ 005% of those of C4 validation occur in the training subset (Appendix A2). Head circuits are simulated with a tensor-contraction-based statevector simulator implemented in PyTorch [55], allowing training to proceed entirely on classical hardware. Hardware inference, in which the trained model is deployed with the head circuits executed on a quantum processor by packing the _k_ heads onto disjoint patches of the device, is reported in Sec. III D. 

### **III. RESULTS** 

We measure generalization with token-level perplexity (PPL) on two corpora held out from training: the WikiText-2-raw test set [56] and the C4 English validation set [57]. We also report perplexity on `webmix-recon` , 

6 

TABLE I. Trainable parameter budget of a single multi-head QNN block at _nq_ = 8, _L_ = 4 and _k_ = 32, corresponding to a hidden dimension of _D_ = 2 _nqLk_ = 2048. Frozen buffers, including the fixed Sylvester–Hadamard factor **H** , are excluded. The learned readout has shape _dh × m_ per head, with _m_ = 2 _nqL_ = 64 in this instantiation (Sec. II B); in general the readout parameter count is _dh · m · k_ . The two constrained mixers together account for 8 192 parameters, compared with 8 _._ 4 _×_ 10<sup>6</sup> for two unconstrained dense matrices of the same shape. 

|Component|Expression|Count|
|---|---|---|
|Input mixer **M**1|2_D_|4 096|
|Encoding scales and biases|4_nqLk_|4 096|
|Variational _Rx_ gates|_nqLk_|1 024|
|_Rzz_ entanglers|(_nq −_1)_Lk_|896|
|Learned readout|_dh · m · k_|131 072|
|Output mixer **M**2|2_D_|4 096|
|Residual scale _α_|1|1|
|Total||145 281|



a 1024-sequence sample drawn from the training file itself. This shows how closely the multi-head QNN replacement fits the data it was trained on but is not evidence of generalization. We test downstream ability on seven standard tasks with the `lm-evaluation-harness` [58] ( `lm-eval` ): LAMBADA [59], HellaSwag [60], ARC-easy and ARC-challenge [61], PIQA [62], WinoGrande [63], and BoolQ [64]. Finally, we measure how closely each replacement tracks the original model, using top-1 nexttoken agreement on C4. 

Three points govern how the results below should be read. First, each of these measurements carries two kinds of noise, and we keep them separate. Evaluation noise comes from the choice of text: scoring the same trained model on a different sample gives a slightly different result. We quantify it by rescoring the model on many resampled versions of the evaluation text and reporting the range that covers 95% of the resulting scores. Where perdocument scores are available for both models in a comparison, we evaluate them on the same documents, which cancels out differences in document difficulty; otherwise we fall back on a worst-case bound, which is wide and registers only large differences (Appendix A7). Training noise comes from the random seed: the same configuration trained twice gives slightly different models. We quantify it as the standard deviation over three seeds. We never merge the two into a single figure. A value quoted as a mean with a standard deviation is taken over the three seeds, individual-seed values are given in the appendices, and we call a comparison _resolved_ when its 95% interval excludes zero. Full estimators are given in Appendix A2, Sec. A2.1. 

Second, there is a training asymmetry: the original model is not fine-tuned on the data used to train the replacement module. Specifically, each replacement module is trained for 20 000 steps on webmix, while the original model receives no further training, so gains at small 

span sizes may partly reflect this extra training rather than the module itself. The _identity-skip_ baseline (the same layers deleted, with nothing trained in their place) does not isolate this effect, since nothing is trained; it marks what removal alone costs, and we quote it wherever the comparison is at issue. A fine-tuned base model or a healed truncated model would be the matched controls, and neither is part of this study. 

Third, different experiments target different depths. Block fusion replaces layers in the redundant middle of the network, whereas single-block and disjoint replacement target more sensitive layers, early layers 1–6 and 8 and the tail layers 38–46. These are different regimes, and we report them separately rather than comparing them directly. 

Target layers are chosen by identity-skip: each of the 48 decoder layers is turned into the identity map in turn, by zeroing its additive contribution to the residual stream, and WikiText-2 perplexity is re-measured, the model being restored between measurements. We take the resulting ∆PPL against the unmodified baseline of 8 _._ 810 as the necessity signal; this ranking uses `lm-eval` word-level perplexity, whereas the results reported below use token-level perplexity (the one exception being the noise check of Sec. III D), for which the unmodified baseline is 8 _._ 672. The ranking is measured on the WikiText-2 test split, which is also one of the evaluation sets below; every comparison is made at the same layers across conditions, so the choice of layers does not favour any condition, but it was not made on held-out data, and selecting the span on WikiText-2 can favour every replaced model over the unmodified one on that set; C4 is the selection-independent check. Repeating the ranking on the 256-sequence validation tail of the training corpus (Appendix A2), disjoint from every evaluation set, gives nearly the same order: the Spearman rank correlation with the WikiText-2 ranking over the 46 interior layers is 0 _._ 95, layer 1 is again the most necessary (+2 _._ 07 on a baseline of 6 _._ 89), the tail layers 42 to 46 and layer 3 follow, and layers 10 to 17 rank 30th to 46th. The sets of the eight and sixteen most necessary layers differ from the WikiText-2 ones by one layer each. The two boundary layers dominate and are excluded as replacement targets (∆PPL = +84 _._ 97 at layer 0 and +11 _._ 55 at layer 47); among the remainder, layer 1 is the most necessary (+5 _._ 06), followed by the tail layers 45, 44, 43, 46 and 42 (+1 _._ 61 down to +0 _._ 84), while layers 10 to 17 are among the most redundant (+0 _._ 03 to +0 _._ 14). Singleblock and disjoint multi-block replacement accordingly target the head of this ranking, the _N_ -block sets being its first _N_ entries; block fusion targets the contiguous span beginning at layer 10, in the redundant middle. 

Next, subsections A–C below establish that the multihead QNN substitution works, how far it can be pushed, and where it stops working, and subsection D describes model execution on an actual quantum device. 

7 

### **A. Block fusion (main result)** 

Our principal result is that one multi-head QNN block can replace a contiguous span of several transformer blocks at once, and that the cost of doing so grows slowly with the size of the span. A multi-head QNN of fixed size (145 281 trainable parameters) is trained to replace the contiguous span from transformer block 10 to block (9+ _N_ ) for _N ∈{_ 1 _,_ 2 _,_ 4 _,_ 8 _,_ 16 _}_ . Test perplexity appears as the red series in Fig. 3. 

Measured against the identity-skip baseline (simply deleting the same span of blocks), the multi-head QNN performs better on all three evaluation sets at all five spans _N ∈{_ 1 _,_ 2 _,_ 4 _,_ 8 _,_ 16 _}_ . The margin is smaller at _N_ = 1, where WikiText-2 perplexity falls from 8 _._ 791 to 8 _._ 144, but grows at _N_ = 16, where it falls from 13 _._ 115 to 9 _._ 918. Degradation with span size is gradual rather than abrupt: WikiText-2 perplexity rises from 8 _._ 144 to 8 _._ 748 between _N_ = 1 and _N_ = 8, while top-1 agreement with the base model falls from 0 _._ 883 to 0 _._ 838 over the same interval. 

The resulting hybrid model is even better than the original model at _N_ = 1, 2 and 4 on both test corpora, reaches the crossover at _N_ = 8, where it is worse on WikiText-2 by 0 _._ 9% and unresolved on C4 and on `webmix-recon` , and is resolved worse at _N_ = 16. The gains at _N ≤_ 4 should be read with the training asymmetry in mind, and at _N_ = 8 we claim only near-parity on the held-out sets. Repeating _N_ = 4 and _N_ = 8 at a second training seed reproduces test log-likelihood to within 0 _._ 0016, so the shape of the curve in Fig. 3 is not a seed artifact. 

### _Compression_ 

Figure 4(left) shows the local compression ratio. Each removed transformer block contains 6 _._ 23 _×_ 10<sup>8</sup> parameters while the multi-head QNN carries 1 _._ 45 _×_ 10<sup>5</sup> parameters (regardless of span size), so the compression ratio is set entirely by how many layers the span covers. At _N_ = 8 this removes 16 _._ 33% of the full 30 _._ 5-billionparameter model for a reduction factor of 1 _._ 195, and at _N_ = 16 it removes 32 _._ 65% for a factor of 1 _._ 485; on the active-parameter basis, which governs inference cost, the same spans remove 13 _._ 57% and 27 _._ 14% of the 3 _._ 35 billion active parameters. The local ratio of Fig. 4 is set by the size of the module, and identity-skip removes the same 16 _._ 33% at _N_ = 8; Appendix A6 gives the accounting. _N_ = 8 is the widest span at which the replaced model stays within about 1% of the original in perplexity on both held-out sets (resolved worse on WikiText-2, unresolved on C4), and _N_ = 4 is the widest at which neither held-out set is resolved worse; we present _N_ = 16 only as the outer edge of graceful degradation. Fig. 4(left) makes the gap concrete: WikiText-2 perplexity is essentially at parity at _N_ = 8 (+0 _._ 9%) and far above it at _N_ = 16 (+14 _._ 4%). 

_Additive contribution of the quantum circuits_ 

The results above establish that the multi-head QNN as a whole recovers the function of the displaced blocks. We now ask how much of that recovery each part contributes, comparing the full block with variants obtained by deleting named components of Fig. 1 and training everything else identically. 

The _circuit-only_ variant deletes the learned readout and nothing else: the _m_ = 64 Pauli expectation values of each of the 32 heads pass straight to the output mixer **M** 2, leaving 14 209 parameters. The _no-circuit_ variant deletes the heads and the readout as well, reducing the block to its classical path **y** = **x** + _α_ **M** 2 tanh( **M** 1 **x** ) at 8 193 parameters, and isolates what the heads and readout add on top of the mixing alone. As an external classical reference, we also train a parameter-matched MLP. 

The full block beats the no-circuit variant at every span size on every evaluation set, as a single-seed point estimate. The no-circuit variant nonetheless improves on the base model at _N ≤_ 4, reaching 8 _._ 315 on WikiText-2 at _N_ = 1 against 8 _._ 672, and stays below identity-skip at every span size. However, when replacing a single highly sensitive layer (a different layer from the _N_ = 1 case; see Sec. III B), the same circuit-free replacement ends up above identity-skip on test WikiText-2 at all three seeds (Table AVI), so we read the improvement at _N ≤_ 4 with caution, as reflecting the low sensitivity of the blocks replaced and the replacement’s fine-tuning on a tailored dataset rather than any capability of the mixers themselves. 

The circuit-only results are more consequential: at _N_ = 4 the variant reaches 8 _._ 441 on WikiText-2 and 14 _._ 024 on C4, within 2% of the full block, while carrying 14 209 trainable parameters against the 2 _._ 49 _×_ 10<sup>9</sup> of the span it replaces, a local compression ratio of 1 _._ 75 _×_ 10<sup>5</sup> (Fig. 4(right)); the learned readout, 90% of the full block’s parameters, purchases a further improvement that is consistent in sign but modest. Isolating the circuit itself, the circuit-only variant leads the no-circuit variant, as a single-seed point estimate, at _N_ = 1, 2 and 4 on all three evaluation sets and the two are statistically indistinguishable beyond _N_ = 4, the circuit’s isolated contribution being unresolved at these depths. The matched MLP leads the full block in perplexity in all but one comparison (C4 at _N_ = 16, where the two differ by 0 _._ 002); however, downstream accuracy and top-1 agreement do not consistently show this lead (Appendix A4); see Sec. IV for further discussion. 

Complete per-condition values, including a frozenreadout arm omitted from Fig. 3 for legibility, are given in Appendix A4. 

The span ablation is consistent with a contribution from the heads but, being single-seed and bound-only, cannot resolve it, and the displaced blocks were not highly sensitive. The next subsection resolves it by replacing a single, highly sensitive block. 

8 



<!-- Start of picture text -->
WikiText-2 C4<br>16<br>10<br>15<br>9<br>14<br>8<br>13<br>1 2 4 8 16 1 2 4 8 16<br>Fused span size N Fused span size N<br>Full block: mixers + circuits + readout Circuit-only: mixers + circuits<br>No-circuit: mixers only Matched MLP<br>C4PPL<br>WikiText-2tokenPPL<br><!-- End of picture text -->

FIG. 3. Test perplexity as a function of fused span size _N_ on WikiText-2 and C4, for a single multi-head QNN block of 145 281 parameters, fixed across _N_ , trained to replace a contiguous span of _N_ transformer blocks under the four matched conditions defined in the text, all sharing an identical schedule and seed. Series are horizontally offset at each _N_ for legibility; error bars show 95% bootstrap confidence intervals, and dashed lines mark the unmodified base model. 



<!-- Start of picture text -->
100 , 000<br>Full block Circuit-only: mixers + circuits<br>Matched MLP 1 , 000 , 000 No-circuit: mixers only<br>10 10<br>10 , 000 0 0<br>100 , 000<br>− 10 − 10<br>1 2 4 8 16 1 2 4 8 16<br>(scale)Locallogcompressionratio  ×  , Fused span size N Fused span size N (%)WikiText-2changebaselinePPLvs.<br><!-- End of picture text -->

FIG. 4. Local compression ratio (bars, left axis, logarithmic) and WikiText-2 token perplexity change relative to the base model (lines, right axis) against fused span size _N_ . Compression ratio is the parameter count of the _N_ removed transformer blocks (total-parameter basis), _N ×_ 623 120 640, divided by the trainable replacement count: 145 281 for the full block, 142 537 for the MLP, 14 209 for circuit-only and 8 193 for the no-circuit control. **Left:** the full block and the parameter-matched MLP occupy nearly identical compression ratios, the MLP being the lower in perplexity. **Right:** the readout-free conditions reach substantially higher compression ratios at a correspondingly higher perplexity cost, the no-circuit control achieving the highest of any condition tested on both counts. Dashed gray lines mark parity with the unmodified model; the two panels use different compression-ratio ranges for the two parameter regimes. 

### **B. Single-block replacement** 

The previous experiment could not resolve the circuit’s contribution because the displaced blocks had relatively little effect on model performance. When the blocks matter little, even a poor replacement looks adequate, and the still smaller contribution of the circuit within that replacement is harder to resolve. We therefore repeat the experiment on a highly sensitive block, layer 1 (layers 

are indexed from 0), training three seeds per condition. At seed 42 we retain per-document scores for every condition, so the conditions can be compared on the same documents. This resolves the comparison that the fusion ablation could not. Perplexity and top-1 agreement are given in Table II and downstream accuracy in Table III; the individual runs behind both appear in Appendix A3. 

Removing the quantum heads while holding the mixing scaffold, the interface, the residual gate and the training 

9 

schedule fixed is costly for this block replacement. The full multi-head QNN reaches 9 _._ 309 _±_ 0 _._ 079 on WikiText-2 against 12 _._ 787 _±_ 0 _._ 838 for the no-circuit control, a mean separation of 3 _._ 5 perplexity points that ranges from 2 _._ 8 to 4 _._ 4 across the individual seeds, resolved on all nine combinations of seed and evaluation set. The full multihead QNN is likewise resolved better than identity-skip (11 _._ 941) on all three evaluation sets. This is the cleanest evidence in the paper that the quantum heads perform work beyond that of the classical components; Sec. IV A shows that this does not require the circuits to be trained or entangled. The no-circuit control removes the circuits and the readout together; in the readout ablations of Table AVIII (seed 42), removing only the readout raises WikiText-2 perplexity from 9 _._ 230 to 9 _._ 508 (unresolved), and also removing the circuits raises it to 12 _._ 050. The no-circuit variant is also far less stable across seeds than the full block, at _±_ 0 _._ 838 against _±_ 0 _._ 079 on WikiText-2 perplexity; this dispersion is discussed in Sec. IV. 

In the opposite direction the matched MLP keeps its advantage, beating the full multi-head QNN by 2 _._ 9 to 6 _._ 7% in perplexity at all nine combinations of seed and evaluation set, although only seed 42 is resolved. Both conditions train stably, and the gap between them exceeds both the spread across seeds and the within-run evaluation noise. 

Downstream, the full multi-head QNN and the matched MLP agree within seed dispersion on six of the seven tasks (LAMBADA is the exception), but how much they recover of what identity-skip forfeits depends on the task. On WinoGrande both recover most of the gap, reaching 0 _._ 715 and 0 _._ 711 against the identity value of 0 _._ 663 and a base value of 0 _._ 728 (80% and 74% of the gap); on LAMBADA, the task most dependent on longrange context, the recovery is partial, at 0 _._ 668 and 0 _._ 684 against 0 _._ 653 and a base value of 0 _._ 711 (26% and 53%), a contrast we return to in Sec. IV. BoolQ behaves differently: the full block and the matched MLP land at 0 _._ 833 and 0 _._ 830 against the base model’s 0 _._ 885, while identityskip at 0 _._ 881 and the near-identity no-circuit variant at 0 _._ 877 barely fall, which is consistent with fine-tuning on webmix rather than the architecture. 

### **C. Disjoint multi-block replacement** 

In this subsection, we test whether our block replacement composes by replacing _N_ scattered transformer blocks with _N_ independent multi-head QNN blocks and optimizing the latter jointly. The results are shown in Fig. 5. Trainable parameters here scale as _N_ times 145 281, unlike the fusion setting, where we replaced with only a single multi-head QNN. Per- _N_ perplexity, downstream accuracy and layer sets are tabulated in Appendix A5. 

Each substitution individually succeeds. At every _N_ the multi-replacement model is better than identity-skip, and the margin widens sharply with _N_ , reaching 149 _._ 252 



<!-- Start of picture text -->
Disjoint multi-block (most-sensitive layers )<br>100<br>10<br>1 2 4 8 16<br>Number of independently-replaced blocks N<br>WikiText-2tokenPPL<br><!-- End of picture text -->

FIG. 5. WikiText-2 token perplexity against the number of independently-replaced blocks _N_ , at scattered depths among the model’s most sensitive non-boundary layers, jointly finetuned. Trainable parameters scale as _N ×_ 145 281, unlike the fusion setting. Error bars show 95% bootstrap confidence intervals; the dashed gray line marks the unmodified base model. The _N_ = 1 point (8 _._ 946) and the single-block result of Table II (9 _._ 309 _±_ 0 _._ 079) come from different training procedures, the former warm-started and jointly fine-tuned even at _N_ = 1, and should not be read as two measurements of one quantity (Appendix A5). 

against 1 _._ 19 _×_ 10<sup>5</sup> on WikiText-2 at _N_ = 16. What fails is composition. Absolute performance degrades faster than linearly, from 8 _._ 946 at _N_ = 1 to 13 _._ 700 at _N_ = 4 and 149 _._ 252 at _N_ = 16, while top-1 agreement falls from 0 _._ 851 to 0 _._ 430 and LAMBADA accuracy collapses to 0 _._ 089. Replacements that are separately viable are therefore not jointly viable at this scale, at least under joint fine-tuning from independently warm-started blocks. Besides the missing token mixing, a likely, untested contributor is distribution shift: Stage 1 fits each module to activations of the unmodified model, which downstream modules no longer see. 

We present this as separate and weaker evidence rather than as a controlled contrast with block fusion. The scattered layer set is the head of the identity-skip sensitivity ranking with the two boundary layers excluded, running from layer 1 through the tail layers 38 to 46 and the early layers 2 to 6 and 8, whereas the fusion span is contiguous and occupies the least sensitive middle of the stack, and their identity-skip baselines differ by four orders of magnitude at _N_ = 16. Whatever separates the two families is accordingly dominated by which layers were removed rather than by the mechanism of removal, and the corresponding figures should not be directly compared against one another. 

### **D. Execution on quantum hardware** 

Every result above was obtained with the quantum circuits simulated classically. To establish that the trained circuits also run on a present-day quantum device as com- 

10 

TABLE II. Single-block replacement at layer 1 for _nq_ = 8 and _L_ = 4: test and in-sample perplexity, given as the mean and sample standard deviation across three training seeds, together with top-1 agreement with the unmodified model at seed 42. The identity-skip row bypasses the target layer entirely without training and has no seed variance. The no-circuit variant retains the constrained mixers, the bounding nonlinearity and the residual gate, removes all 32 quantum heads and the learned readout, and is trained identically to the full block. All values are token perplexity, for which lower is better. 

|Condition|WikiText-2|C4|webmix-recon|top-1 agreement|
|---|---|---|---|---|
|Baseline (unmodified)|8.672|14.305|8.120|–|
|Identity-skip|11.941|18.706|11.079|0.800|
|No-circuit (mixers only)|12_._787_±_0_._838|18_._055_±_0_._839|10_._640_±_0_._677|0.812|
|Full multi-head QNN|9_._309_±_0_._079|15_._099_±_0_._104|8_._436_±_0_._061|0.856|
|Matched MLP|9_._008_±_0_._032|14_._315_±_0_._032|7_._964_±_0_._026|0.853|



TABLE III. Single-block replacement at layer 1: downstream task accuracy and validation best perplexity, each given as the mean and sample standard deviation (SD) across three training seeds. LAMBADA, WinoGrande and BoolQ report `acc` (accuracy), while HellaSwag, ARC-easy (ARC-e), ARC-challenge (ARC-c) and PIQA report `acc` ~~`n`~~ `orm` (length-normalized accuracy). Validation best perplexity is the checkpoint-selection metric of Appendix A2.1 and is shown for reference only. The dispersion quoted here is optimization variability across seeds and is separate from evaluation-set noise, for which the `lm-eval` bootstrap standard error ranges from 0 _._ 004 to 0 _._ 015 across tasks. Baseline and identity-skip are single runs and carry no seed variance. No multiple-comparison correction is applied across the seven tasks. 

|Condition|LAMBADA|HellaSwag|ARC-e|ARC-c|PIQA|WinoG|BoolQ|
|---|---|---|---|---|---|---|---|
|Baseline|0.711|0.798|0.835|0.628|0.805|0.728|0.885|
|Identity-skip|0.653|0.781|0.803|0.599|0.781|0.663|0.881|
|No-circuit|0_._653_±_0_._004|0_._779_±_0_._001|0_._817_±_0_._020|0_._622_±_0_._017|0_._788_±_0_._004|0_._654_±_0_._023|0_._877_±_0_._003|
|Full multi-head QNN|0_._668_±_0_._006|0_._784_±_0_._002|0_._841_±_0_._006|0_._644_±_0_._011|0_._800_±_0_._003|0_._715_±_0_._002|0_._833_±_0_._009|
|Matched MLP|0_._684_±_0_._004|0_._785_±_0_._002|0_._842_±_0_._005|0_._633_±_0_._004|0_._803_±_0_._000|0_._711_±_0_._005|0_._830_±_0_._006|
|||Validat|ion best PPL,|mean and sam|ple SD at _n_=|3 seeds||
|Identity-skip|||8_._9535, sin|gle run without|fine-tuning|||
|No-circuit||||8_._5152_±_0_._3727||||
|Full multi-head QNN||||7_._0081_±_0_._0372||||
|Matched MLP||||6_._6473_±_0_._0118||||



piled, we executed them for the five fusion checkpoints of Sec. III A, _N ∈{_ 1 _,_ 2 _,_ 4 _,_ 8 _,_ 16 _}_ , on `ibm` ~~`b`~~ `asquecountry` , a 156-qubit IBM Heron r2 processor. No parameter was retrained, rescaled or recalibrated for this step: the circuits submitted are the ones whose perplexities appear in Fig. 3. 

Only the per-head map from a 64-dimensional input chunk to its 64 Pauli expectation values is executed on the device; the constrained mixers, the bounding nonlinearity, the learned readout and the residual gate remain in floating point, in the same arrangement as in deployment. Expectation values are estimated with `EstimatorV2` at 8 192 shots per circuit and resilience level 1, that is, twirled readout error extinction (TREX) with no zero-noise extrapolation, since gate twirling and extrapolation are not available in combination with the native two-qubit rotation we rely on below. Before any device time was spent, the compiled circuits and the observable ordering were checked against the trained statevector simulator and agreed to _∼_ 10<sup>_−_5</sup> in the expectation values, which validates the translation, not the noise model. 

The open _Rzz_ nearest-neighbour chain of Sec. II B is what makes this cheap to run on a quantum device. Each head carries ( _nq −_ 1) _L_ = 28 two-qubit rotations and no 

wraparound edge, so its interaction graph is an 8-qubit path. Opting the compilation target into the processor’s fractional gate set makes _Rzz_ ( _θ_ ) native, and the 28 logical rotations then map one-to-one onto 28 device two-qubit gates at two-qubit depth 13 and total instruction-setarchitecture (ISA) depth 42, with zero routing swaps. Without that basis each _Rzz_ decomposes into two `CZ` s and the two-qubit count doubles; a closed ring would in addition require the router to break the chain. 

The heads never interact, each acting on its own 64dimensional chunk of the activation, so several can be executed side by side in a single circuit; the 8-qubit path shape is what leaves the device room for many of them at once. We pack 14 heads onto vertex-disjoint 8-qubit paths of the coupling map, using 112 of the 156 physical qubits, and the packed circuit carries 392 two-qubit gates at an unchanged two-qubit depth of 13 with zero routing swaps, its total ISA depth rising only from 42 to between 45 and 46. Packing is therefore nearly free in circuit depth and, in the noiseless case, exact in outcome, since disjoint patches reproduce the sequential perhead expectation values. On hardware, crosstalk between packed patches could matter; we did not compare packed with isolated execution. The _k_ = 32 heads of one token are covered by three circuits in a 14 _/_ 14 _/_ 4 split, on 112, 

11 

112 and 32 qubits respectively, and one such submission occupies the processor for roughly 1 _._ 5 minutes. 

Table IV reports the compiled cost at each _N_ . It is essentially constant, which is the expected consequence of the block having a fixed size: fusing a wider span changes the trained angles but not the circuit, so a 16-layer replacement costs the device essentially what a single-layer one does. This is the sense in which the fusion result matters for hardware, and it is why we regard the width of the absorbed span rather than the width of the register as the axis to push at fixed device capability. 

What the device runs for the five checkpoints is the quantum heads of the first prompt token, after which the block continues classically for the remaining decoding steps; for _N_ = 8 we also ran the block at every decoding step (below). Computing perplexity through the quantum processor is out of reach by a wide margin: at three circuits per token, the WikiText-2 test split alone would require of order 10<sup>6</sup> submissions, against 15 for the firsttoken runs and 135 (3 runs _×_ 15 tokens _×_ 3) for the _N_ = 8 campaign. As a measured output, the five fusion models with the hardware expectation values substituted for the first token answer the prompt “What is the capital of Spain?” with “The capital of Spain is Madrid.”; a single prompt is a weak test. The perplexities of Fig. 3 are accordingly simulated numbers throughout, and what the hardware runs add is that the circuits behind them execute at the stated depth, gate count and qubit budget, not that they were executed for every token of the evaluation sets. 

We also run a simple, hardware-informed noise check on our trained models. We approximate the device as a global depolarizing channel, which damps every Pauli expectation the trained circuits output by a single factor derived from the median gate errors of `ibm` ~~`b`~~ `asquecountry` and the per-head gate counts of the deployed ansatz (Sec. II B), with expectation values sampled at the same 8 192 shots. At _N_ = 8, on WikiText-2 ( `lm-eval` wordlevel perplexity), the noisy replacement is 6.4% worse in perplexity than the noiseless simulation and 1.4% better than deleting the same span, so the circuits retain part of their function at this noise budget, though the margin over identity-skip narrows substantially. The model is coarse — one factor for all heads and observables, no coherent errors or crosstalk — so it is indicative only. Per-head deviations were measured for the _N_ = 8 checkpoint, whose block was run on the device at every decoding step rather than only the first: 15 generated tokens for each of two prompts, one of them in two independent sessions (3 runs, 32 heads _×_ 64 observables per token). Against the noiseless statevector values at the same inputs, the hardware expectation values deviate by 0 _._ 051–0 _._ 054 on average, including the 8 constant identity terms per head that cannot deviate (95th percentile 0 _._ 157–0 _._ 165, maximum 1 _._ 03), with per-head means between 0 _._ 027 and 0 _._ 150 and roughly constant along the sequence. The deviation is as large for non-identity singlequbit as for two-qubit observables (0 _._ 059–0 _._ 063 against 

0 _._ 058–0 _._ 061) and about six times the shot-noise scale of 0 _._ 0088 at 8 192 shots, so gate and readout error, not sampling, dominate. The density-matrix simulation, which uses the gate-specific and readout errors of the device’s calibration snapshot rather than a single damping factor, gives the order of magnitude but not the size (mean deviation 0 _._ 015, a factor 3 _._ 4–3 _._ 6 below the device) and only weakly the pattern across observables (correlation 0 _._ 14–0 _._ 15). The depolarizing model of the check above, which multiplies every expectation by 0 _._ 901 (a depolarizing strength of 0 _._ 099), implies a mean deviation of 0 _._ 026 on the same inputs, about half the measured value, which suggests that check is optimistic; the top-1 agreement below is the more direct evidence. Through the model, the top-1 prediction agrees with the unmodified model at 15 of 15 positions on one prompt and 13 of 15 on the other, as for the noiseless block, whereas knocking out the circuit outputs of the trained block (replacing them by the head’s own bounded input chunk, with mixers and readout kept) keeps 1 and 0; the mean Kullback–Leibler divergence from the unmodified model, teacher-forced on the hardware tokens, is 0 _._ 14 (noiseless 0 _._ 04) on the first prompt and 0 _._ 81 and 1 _._ 15 (noiseless 0 _._ 71) on the second. The two sessions on the same prompt differ by 0 _._ 34, comparable to the gap to the noiseless block, so we draw no ranking from them. A systematic study of noise propagation beyond these runs is left to future work. 

### **IV. DISCUSSION** 

### **A. What the ablations of Secs. III A–C establish** 

Hybrid quantum–classical models are vulnerable to a specific criticism: that the classical components surrounding the circuit are expressive enough to solve the task alone, leaving the quantum module as decoration [40]. The multi-head QNN was designed against this failure, and the single-block ablation tests it directly. The manner of the no-circuit control’s failure is as informative as the 3 _._ 5-perplexity-point magnitude: the gate it learns collapses toward the vanishing limit ( _α_ = 0 _._ 0056 and 0 _._ 0042 at two of three seeds, against 0 _._ 16–0 _._ 18 for the full block at every seed), so given only the mixers, optimization converges to identity-skip rather than learning a replacement for it, and its test perplexity on WikiText2 lands above the identity-skip reference at every seed (Sec. III B, Table AVI). The mixers alone are therefore not a substitute for the heads they surround. 

Three further controls bear on what it is about the heads that matters (Appendix A3.2, Table AIX; seed 42, with one repeat). Setting every entangler angle to zero and freezing it, so that each head is a product state, gives 8 _._ 994 on WikiText-2 and 14 _._ 369 on C4 at seed 42, against 9 _._ 230 and 15 _._ 001 for the full block (8 _._ 994 and 9 _._ 002 at seeds 42 and 123, against 9 _._ 230 and 9 _._ 309). Freezing every circuit parameter at its initial values, where the variational and entangling angles are small, gives 9 _._ 039 and 

12 

TABLE IV. Compiled cost of one multi-head QNN head bank on `ibm` ~~`b`~~ `asquecountry` (156-qubit Heron r2), for the fusion checkpoint absorbing a span of _N_ layers, at 8 192 shots and resilience level 1 with the native fractional _Rzz_ enabled. Each column describes one packed group of 14 heads, the largest and most demanding of the three; the _k_ = 32 heads of a token are covered by three such groups in a 14 _/_ 14 _/_ 4 split on 112 _/_ 112 _/_ 32 qubits. The checkpoints are the ones whose perplexities are reported in Fig. 3; nothing was retrained for this step. 

||_N_=1|_N_=2|_N_=4|_N_=8|_N_=16|
|---|---|---|---|---|---|
|Total ISA depth|45|46|46|45|45|
|Two-qubit depth|13|13|13|13|13|
|Two-qubit gates|392|392|392|392|392|
|Total gates|3020|2960|3009|3002|3008|
|Physical qubits|112|112|112|112|112|
|Routing swaps|0|0|0|0|0|



14 _._ 389, and freezing it at uniformly random angles gives 9 _._ 077 and 14 _._ 449; in all three cases the readout, mixers and gate are trained. At seed 42 all three lie below the full block by more than the paired-bootstrap interval of the evaluation documents, and within 0 _._ 02–0 _._ 11 perplexity points of the parameter-matched MLP. Taken at face value, the single-block recovery does not require trained or entangled circuits: a fixed circuit followed by a learned linear readout recovers as much. These controls are single-seed apart from the entangler-off repeat, and the full block’s three seeds span 9 _._ 230–9 _._ 387 on WikiText2, so we read them as removing the claim that the benefit is specific to trained entangled circuits, not as a ranking of the controls against each other or against the full block. 

A second finding concerns where the parameters sit relative to where the capability sits, and the two do not coincide. The learned readout accounts for 90% of the block’s trainable parameters at _m_ = _dh_ and purchases 1 _._ 5% in perplexity on WikiText-2 at _N_ = 4, and 0 _._ 8% on C4. This suggests a reading of its role different from the one that motivated it: its function is not to supply nonlinearity, which the encoding, the circuit and the measurement already provide, but to align the measured Pauli expectations with the basis the surrounding network expects at that point in the residual stream. 

### **B. Comparison with the parameter-matched MLP** 

A parameter-matched MLP outperforms the full block at single-block depth by between 2 _._ 9 and 6 _._ 7% and leads it at nearly every span size in the block fusion setting. Therefore, the quantum module buys no accuracy over a classical module of the same parameter budget under identical training, and any future version of this construction has to close that gap. The comparison bounds the cost of this construction relative to a parameter-matched MLP, at a few percent; the margin by which a mature classical model leads a construction forced through an eight-qubit encoding bottleneck is the quantity to watch as circuit design, encoding strategies and hardware develop [32]. 

Our results establish competitiveness with a classi- 

cal module of the same parameter budget, not with the best available classical compression. We hold parameter count fixed while varying only whether the computation is quantum, whereas practical compression combines pruning or layer removal with healing, quantization and tensor-network factorization [23–28], which we do not compare against. 

### **C. Limitations** 

The multi-head QNN does not mix across tokens, and this is the limit that matters. It is a position-wise map, but the transformer block it replaces contains selfattention, so every replacement deletes all cross-token mixing at that depth (Sec. III). The surrounding layers carry contextual information past the replaced depth, but only up to a point: the signature appears in the fusion saturation at large _N_ , in the failure of scattered replacements to compose, and downstream, where layer 1 recovers only 0 _._ 015 of the 0 _._ 058 that identity-skip forfeits on LAMBADA, the task most dependent on long-range context, against 0 _._ 052 of 0 _._ 065 on WinoGrande. Any extension to wider or more numerous replacements will have to address token mixing directly. 

The choices that make the module trainable and executable (small registers, shallow depth, independent heads) also keep it classically simulable [33], and all training here uses exact statevector simulation, which would not be available beyond that regime. The hardware run therefore demonstrates executability, not advantage, and its cost grows with tokens _×_ heads _×_ layers _×_ shots. We did not benchmark the wall-clock cost of simulating the module against the block it replaces. 

Several controls are missing. The no-circuit control removes the circuits and the readout together, so it shows that the slot needs capacity and nonlinearity, not that this capacity must be quantum; in fusion it comes within 1–3% of the full module in perplexity. We ran three controls on the circuits themselves (Appendix A3.2): an entangler-off, product-state head, and circuits frozen at their small initial angles and at uniformly random angles; all beat the full block at seed 42, so the bene- 

13 

fit we report cannot be attributed to trained entangled circuits. A classical trigonometric head of matched parameter count was not run, and the controls were not repeated over three seeds (the entangler-off control has two). Classical surrogates are known for several classes of parameterized-circuit models [65, 66], which motivates the trigonometric-head control. Identity-skip is untrained, so a fine-tuned base model and a healing baseline are also missing, as is a replacement of the MoE feed-forward network alone, which holds 97% of a layer’s parameters and would keep attention. We leave these to future work. 

Two further limits apply to the evidence. Only the headline configurations were trained at more than one seed, so the width, depth, fusion-ablation and multiblock comparisons cannot separate a real effect from run-to-run variation. And when we say a replacement matches the unmodified model, we mean that across multiple metric evaluations they are nearly the same, not exactly the same. Appendix A7.1 lists the remaining caveats, of which the most important is the training asymmetry of Sec. III. 

### **V. CONCLUSIONS** 

We asked whether a quantum module can be installed into a production-scale language model, trained to take over the function of the transformer blocks it displaces, evaluated against the unmodified model, and then executed on hardware that exists. At the scale we tested, it can. A multi-head QNN block of 145 281 trainable parameters, replacing a contiguous span of eight transformer blocks in Qwen3-30B-A3B, removes 16 _._ 33% of the model’s parameters and stays within about 1% of the original model in perplexity on both held-out sets; the quantum heads within it (circuits and readout) are loadbearing, costing 3 _._ 5 perplexity points when deleted at a sensitive depth (Table AVIII separates the two), although a product-state or frozen circuit followed by the learned readout recovers at least as much (Appendix A3.2); and the trained circuits behind those numbers compile onto a 156-qubit Heron processor at two-qubit depth 13 with zero routing swaps, 14 heads at a time on 112 qubits. 

The multi-head QNN acts on each token independently, so every replacement deletes the cross-token mixing at that depth and the surrounding attention layers must carry it instead. How much of that can be removed before the model degrades is what bounds the method. 

What would have to change for this construction to 

- [1] H.-Y. Huang, M. Broughton, M. Mohseni, R. Babbush, S. Boixo, H. Neven, and J. R. McClean, Power of data in quantum machine learning, Nature Communications **12** , 2631 (2021). 

be preferable rather than merely feasible? Executing the quantum heads is not the obstacle. Two other things are. The first is throughput: the _k_ = 32 heads of one token do not fit on the device at once and are covered in a 14 _/_ 14 _/_ 4 split, so every token costs three submissions, and inference through the device is many orders of magnitude slower than the classical forward pass it replaces. The second is register width: widening _nq_ runs into gradient pathologies that grow exponentially with the qubit count [29, 32], and entangling the heads, the design lever that would take the module beyond the classically simulable regime, would likely raise the same concern. Circuit depth, by contrast, remains open for trainability (the depth limit of Sec. II concerns hardware fidelity): better ans¨atze, native gate sets and error mitigation all have room to work there. 

The results point to three further directions. The first is a replacement that carries some analogue of attention, which would remove the sharpest structural limit we encountered. The second is a comparison against real compression methods rather than a matched control. The third is an account of why replacements that work individually fail to compose, which we leave open here. Whether a quantum module could also support interpretability, for example through quantities with no classical counterpart, is a question we do not address. 

What this work establishes is narrower. A quantum module can be carried end to end (installed, trained, evaluated, and executed) inside a production-scale language model, and we have marked where the boundaries of that lie. Whether such a module becomes preferable to a classical one of the same size depends on the circuit designs and the hardware that follow. 

### **ACKNOWLEDGMENTS** 

We acknowledge the Donostia International Physics Center (DIPC), Ikerbasque Foundation for Science, Basque Government, Diputaci´on de Gipuzkoa, European Innovation Council (EIC), Tecnun and Spanish Government for constant support. We thank the IBM Quantum Network & BasQ for access to IBM Quantum System Two ( `ibm` ~~`b`~~ `asquecountry` , a Heron r2 processor). We also acknowledge Mitacs Canada (grant IT37546) for the award and support for M.J.A. This research has been supported in part through the Quantum Software Consortium (QSC), under grant #ALLRP587590-23 from the Natural Sciences and Engineering Research Council of Canada (NSERC) Alliance Consortia Quantum Grants program. 

- [2] M. C. Caro, H.-Y. Huang, M. Cerezo, K. Sharma, A. Sornborger, L. Cincio, and P. J. Coles, Generalization in quantum machine learning from few training data, Nature Communications **13** , 4919 (2022). 

14 

- [3] B. Aizpurua, F. Lor´en, S. S. Jahromi, S. Singh, and R. Or´us, Quantum large language models via tensor network disentanglers (2026), arXiv:2410.17397v2. 

- [4] B. Aizpurua, S. Singh, and R. Or´us, Classical neural networks on quantum devices via tensor network disentanglers: A case study in image classification, Physical Review Research **8** , 023030 (2026), arXiv:2509.06653. 

- [5] B. Aizpurua, S. Singh, A. Kshetrimayum, S. S. Jahromi, and R. Orus, Quantum-enhanced large language models on quantum hardware via Cayley unitary adapters (2026), arXiv:2605.05914. 

- [6] D. Kong, X. Cui, J. Jin, J. Xu, and D. Wang, Hybrid quantum transformer for language generation (2025), arXiv:2511.10653. 

- [7] X. Kong, L. Li, Z. Chen, C. Xue, X. Xu, H. Liu, Y. Wu, Y. Fang, H. Fang, K. Chen, Y. Yang, M. Dou, and G. Guo, Quantum-enhanced LLM efficient fine tuning (2025), arXiv:2503.12790. 

- [8] L. Li, Y. Wang, J. Fan, J. Li, S. Qin, Q. Wen, and F. Gao, Quantum knowledge distillation for large language models (2025), arXiv:2505.13205. 

- [9] C.-Y. Liu, K.-C. Chen, K. Murota, S. Y.-C. Chen, and E. Rinaldi, Quantum relational knowledge distillation, in _Proceedings of UniReps: the Third Edition of the Workshop on Unifying Representations in Neural Models_ , Proceedings of Machine Learning Research, Vol. 322 (2026) pp. 212–234. 

- [10] C.-S. Chen and E.-J. Kuo, Quantum-enhanced natural language generation: A multi-model framework with hybrid quantum-classical architectures (2025), arXiv:2508.21332. 

- [11] G. Li, X. Zhao, and X. Wang, Quantum selfattention neural networks for text classification (2022), arXiv:2205.05625. 

- [12] R.-X. Zhao, J. Shi, and X. Li, QKSAN: A quantum kernel self-attention network (2023), arXiv:2308.13422. 

- [13] C.-S. Chen and E.-J. Kuo, Quantum adaptive selfattention for quantum transformer models (2025), arXiv:2504.05336. 

- [14] R. LaRose and B. Coyle, Robust data encodings for quantum classifiers, Physical Review A **102** , 032420 (2020). 

- [15] Qwen Team, Qwen3 technical report (2025), arXiv:2505.09388. 

- [16] Qwen Team, Qwen3-30B-A3B-Instruct-2507 model card, Hugging Face, `https://huggingface.co/Qwen/ Qwen3-30B-A3B-Instruct-2507` (2025). 

- [17] J. Biamonte, P. Wittek, N. Pancotti, P. Rebentrost, N. Wiebe, and S. Lloyd, Quantum machine learning, Nature **549** , 195 (2017). 

- [18] K. Mitarai, M. Negoro, M. Kitagawa, and K. Fujii, Quantum circuit learning, Physical Review A **98** , 032309 (2018). 

- [19] M. Benedetti, E. Lloyd, S. Sack, and M. Fiorentini, Parameterized quantum circuits as machine learning models, Quantum Science and Technology **4** , 043001 (2019). 

- [20] M. Cerezo, A. Arrasmith, R. Babbush, S. C. Benjamin, S. Endo, K. Fujii, J. R. McClean, K. Mitarai, X. Yuan, L. Cincio, and P. J. Coles, Variational quantum algorithms, Nature Reviews Physics **3** , 625 (2021). 

- [21] M. Schuld and N. Killoran, Quantum machine learning in feature Hilbert spaces, Physical Review Letters **122** , 040504 (2019). 

- [22] V. Havl´ıˇcek, A. D. C´orcoles, K. Temme, A. W. Harrow, A. Kandala, J. M. Chow, and J. M. Gambetta, Super- 

   - vised learning with quantum-enhanced feature spaces, Nature **567** , 209 (2019). 

- [23] X. Men, M. Xu, Q. Zhang, Q. Yuan, B. Wang, H. Lin, Y. Lu, X. Han, and W. Chen, ShortGPT: Layers in large language models are more redundant than you expect, in _Findings of the Association for Computational Linguistics: ACL 2025_ (2025) pp. 20192–20204, arXiv:2403.03853. 

- [24] A. Gromov, K. Tirumala, H. Shapourian, P. Glorioso, and D. A. Roberts, The unreasonable ineffectiveness of the deeper layers, in _International Conference on Learning Representations (ICLR)_ (2025), arXiv:2403.17887. 

- [25] X. Chen, Y. Hu, J. Zhang, Y. Wang, C. Li, and H. Chen, Streamlining redundant layers to compress large language models, in _International Conference on Learning Representations (ICLR)_ (2025), arXiv:2403.19135. 

- [26] E. Frantar and D. Alistarh, SparseGPT: Massive language models can be accurately pruned in one-shot, in _International Conference on Machine Learning (ICML)_ , Proceedings of Machine Learning Research, Vol. 202 (2023) pp. 10323–10337, arXiv:2301.00774. 

- [27] E. Frantar, S. Ashkboos, T. Hoefler, and D. Alistarh, GPTQ: Accurate post-training quantization for generative pre-trained transformers, in _International Conference on Learning Representations (ICLR)_ (2023), arXiv:2210.17323. 

- [28] A. Tomut, S. S. Jahromi, A. Sarkar, U. Kurt, S. Singh, F. Ishtiaq, C. Mu˜noz, P. S. Bajaj, A. Elborady, G. del Bimbo, M. Alizadeh, D. Montero, P. Martin-Ramiro, M. Ibrahim, O. T. Alaoui, J. Malcolm, S. Mugel, and R. Or´us, CompactifAI: Extreme compression of large language models using quantum-inspired tensor networks, in _Proceedings of the 33rd European Symposium on Artificial Neural Networks, Computational Intelligence and Machine Learning (ESANN)_ (2025) pp. 531–537, arXiv:2401.14109. 

- [29] J. R. McClean, S. Boixo, V. N. Smelyanskiy, R. Babbush, and H. Neven, Barren plateaus in quantum neural network training landscapes, Nature Communications **9** , 4812 (2018). 

- [30] M. Cerezo, A. Sone, T. Volkoff, L. Cincio, and P. J. Coles, Cost function dependent barren plateaus in shallow parametrized quantum circuits, Nature Communications **12** , 1791 (2021). 

- [31] M. Ragone, B. N. Bakalov, F. Sauvage, A. F. Kemper, C. Ortiz Marrero, M. Larocca, and M. Cerezo, A Lie algebraic theory of barren plateaus for deep parameterized quantum circuits, Nature Communications **15** , 7172 (2024). 

- [32] M. Larocca, S. Thanasilp, S. Wang, K. Sharma, J. Biamonte, P. J. Coles, L. Cincio, J. R. McClean, Z. Holmes, and M. Cerezo, Barren plateaus in variational quantum computing, Nature Reviews Physics **7** , 174 (2025). 

- [33] M. Cerezo, M. Larocca, D. Garc´ıa-Mart´ın, N. L. Diaz, P. Braccia, E. Fontana, M. S. Rudolph, P. Bermejo, A. Ijaz, S. Thanasilp, E. R. Anschuetz, and Z. Holmes, Does provable absence of barren plateaus imply classical simulability?, Nature Communications **16** , 7907 (2025). 

- [34] V. V. Shende, S. S. Bullock, and I. L. Markov, Synthesis of quantum-logic circuits, IEEE Transactions on Computer-Aided Design of Integrated Circuits and Systems **25** , 1000 (2006), arXiv:quant-ph/0406176. 

- [35] M. Plesch and C.<sup>ˇ</sup> Brukner, Quantum-state preparation 

15 

with universal gate decompositions, Physical Review A **83** , 032302 (2011), arXiv:1003.5760. 

- [36] G. Barru´e, T. Quertier, and O. Zang, Layered uploading for quantum convolutional neural networks, Quantum Machine Intelligence **7** , 60 (2025), arXiv:2404.09750. 

- [37] C. Ortiz Marrero, M. Kieferov´a, and N. Wiebe, Entanglement-induced barren plateaus, PRX Quantum **2** , 040316 (2021). 

- [38] A. Vaswani, N. Shazeer, N. Parmar, J. Uszkoreit, L. Jones, A. N. Gomez, �L. Kaiser, and I. Polosukhin, Attention is all you need, in _Advances in Neural Information Processing Systems_ , Vol. 30 (2017). 

- [39] B. Zhang and R. Sennrich, Root mean square layer normalization, in _Advances in Neural Information Processing Systems_ , Vol. 32 (2019), arXiv:1910.07467. 

- [40] M. Cerezo, G. Verdon, H.-Y. Huang, L. Cincio, and P. J. Coles, Challenges and opportunities in quantum machine learning, Nature Computational Science **2** , 567 (2022). 

- [41] A. P´erez-Salinas, A. Cervera-Lierta, E. Gil-Fuster, and J. I. Latorre, Data re-uploading for a universal quantum classifier, Quantum **4** , 226 (2020). 

- [42] M. Schuld, R. Sweke, and J. J. Meyer, Effect of data encoding on the expressive power of variational quantummachine-learning models, Physical Review A **103** , 032430 (2021). 

- [43] B. Jaderberg, A. A. Gentile, Y. Achari Berrada, E. Shishenina, and V. E. Elfving, Let quantum neural networks choose their own frequencies, Physical Review A **109** , 042421 (2024). 

- [44] S. Sim, P. D. Johnson, and A. Aspuru-Guzik, Expressibility and entangling capability of parameterized quantum circuits for hybrid quantum-classical algorithms, Advanced Quantum Technologies **2** , 1900070 (2019). 

- [45] M. Schuld, A. Bocharov, K. M. Svore, and N. Wiebe, Circuit-centric quantum classifiers, Physical Review A **101** , 032308 (2020). 

- [46] S. Y.-C. Chen, H.-H. Tseng, H.-Y. Lin, and S. Yoo, Learning to measure quantum neural networks, in _2025 IEEE International Conference on Acoustics, Speech, and Signal Processing Workshops (ICASSPW)_ (2025) pp. 1–5, arXiv:2501.05663. 

- [47] A. Kandala, A. Mezzacapo, K. Temme, M. Takita, M. Brink, J. M. Chow, and J. M. Gambetta, Hardwareefficient variational quantum eigensolver for small molecules and quantum magnets, Nature **549** , 242 (2017). 

- [48] L. Leone, S. F. E. Oliviero, L. Cincio, and M. Cerezo, On the practical usefulness of the hardware efficient ansatz, Quantum **8** , 1395 (2024). 

- [49] R. A. Jacobs, M. I. Jordan, S. J. Nowlan, and G. E. Hinton, Adaptive mixtures of local experts, Neural Computation **3** , 79 (1991). 

- [50] N. Shazeer, A. Mirhoseini, K. Maziarz, A. Davis, Q. Le, G. Hinton, and J. Dean, Outrageously large neural networks: The sparsely-gated mixture-of-experts layer, in _International Conference on Learning Representations (ICLR)_ (2017). 

- [51] W. Fedus, B. Zoph, and N. Shazeer, Switch transformers: Scaling to trillion parameter models with simple and efficient sparsity, Journal of Machine Learning Research **23(120)** , 1 (2022). 

- [52] T. Bachlechner, B. P. Majumder, H. H. Mao, G. W. Cottrell, and J. McAuley, ReZero is all you need: Fast convergence at large depth, in _Conference on Uncer-_ 

_tainty in Artificial Intelligence (UAI)_ , Proceedings of Machine Learning Research, Vol. 161 (2021) pp. 1352– 1361, arXiv:2003.04887. 

- [53] H. Touvron, M. Cord, A. Sablayrolles, G. Synnaeve, and H. J´egou, Going deeper with image transformers, in _IEEE/CVF International Conference on Computer Vision (ICCV)_ (2021) pp. 32–42, arXiv:2103.17239. 

- [54] D. P. Kingma and J. Ba, Adam: A method for stochastic optimization, in _International Conference on Learning Representations (ICLR)_ (2015), arXiv:1412.6980. 

- [55] A. Paszke, S. Gross, F. Massa, A. Lerer, J. Bradbury, G. Chanan, T. Killeen, Z. Lin, N. Gimelshein, L. Antiga, _et al._ , PyTorch: An imperative style, high-performance deep learning library, in _Advances in Neural Information Processing Systems_ , Vol. 32 (2019), arXiv:1912.01703. 

- [56] S. Merity, C. Xiong, J. Bradbury, and R. Socher, Pointer sentinel mixture models, in _International Conference on Learning Representations (ICLR)_ (2017), arXiv:1609.07843. 

- [57] C. Raffel, N. Shazeer, A. Roberts, K. Lee, S. Narang, M. Matena, Y. Zhou, W. Li, and P. J. Liu, Exploring the limits of transfer learning with a unified text-totext transformer, Journal of Machine Learning Research **21(140)** , 1 (2020), arXiv:1910.10683. 

- [58] L. Gao, J. Tow, B. Abbasi, S. Biderman, S. Black, _et al._ , A framework for few-shot language model evaluation (2023), Zenodo, version v0.4.0, December 2023, doi:10.5281/zenodo.10256836. 

- [59] D. Paperno, G. Kruszewski, A. Lazaridou, Q. N. Pham, R. Bernardi, S. Pezzelle, M. Baroni, G. Boleda, and R. Fern´andez, The LAMBADA dataset: Word prediction requiring a broad discourse context, in _Proceedings of the 54th Annual Meeting of the Association for Computational Linguistics (ACL)_ (2016) pp. 1525–1534, arXiv:1606.06031. 

- [60] R. Zellers, A. Holtzman, Y. Bisk, A. Farhadi, and Y. Choi, HellaSwag: Can a machine really finish your sentence?, in _Proceedings of the 57th Annual Meeting of the Association for Computational Linguistics (ACL)_ (2019) pp. 4791–4800, arXiv:1905.07830. 

- [61] P. Clark, I. Cowhey, O. Etzioni, T. Khot, A. Sabharwal, C. Schoenick, and O. Tafjord, Think you have solved question answering? Try ARC, the AI2 reasoning challenge (2018), arXiv:1803.05457. 

- [62] Y. Bisk, R. Zellers, R. Le Bras, J. Gao, and Y. Choi, PIQA: Reasoning about physical commonsense in natural language, in _Proceedings of the AAAI Conference on Artificial Intelligence (AAAI)_ , Vol. 34 (2020) pp. 7432– 7439, arXiv:1911.11641. 

- [63] K. Sakaguchi, R. Le Bras, C. Bhagavatula, and Y. Choi, WinoGrande: An adversarial Winograd schema challenge at scale, in _Proceedings of the AAAI Conference on Artificial Intelligence (AAAI)_ , Vol. 34 (2020) pp. 8732– 8740, arXiv:1907.10641. 

- [64] C. Clark, K. Lee, M.-W. Chang, T. Kwiatkowski, M. Collins, and K. Toutanova, BoolQ: Exploring the surprising difficulty of natural yes/no questions, in _Proceedings of the 2019 Conference of the North American Chapter of the Association for Computational Linguistics (NAACL-HLT)_ (2019) pp. 2924–2936, arXiv:1905.10044. 

- [65] J. Landman, S. Thabet, C. Dalyac, H. Mhiri, and E. Kashefi, Classically approximating variational quantum machine learning with random Fourier features, in _International Conference on Learning Representations_ 

16 

_(ICLR)_ (2023), arXiv:2210.13200. 

- [66] F. J. Schreiber, J. Eisert, and J. J. Meyer, Classical surrogates for quantum learning models, Physical Review Letters **131** , 100803 (2023). 

# **Appendices** 

The appendices report the complete per-run data behind the results of the main text, together with the training and evaluation protocol in full, the statistical resolution status of every claim we make, and the caveats that attach to specific numbers. All values were recomputed from checkpoint state dictionaries, training logs, benchmark output, and the base-model tensor headers; configuration was read from the saved checkpoints rather than inferred from run names. Every number reported in the main text and in these appendices comes from a single two-stage training configuration, identical across every reported arm: Stage 1 trains at learning rate 10<sup>_−_3</sup> with batch size 256 on recorded activations, and Stage 2 trains at learning rate 10<sup>_−_4</sup> with batch size 1 for 20 000 steps. No result obtained under any other optimizer setting is reported or used anywhere in this work. 

### **A1.3. Architecture conditions and parameter composition** 

Table AII lists every condition reported in the main text, with its forward path and trainable parameter count, and Table AIII decomposes those counts by component. The variational circuit tensors proper — the single-qubit rotation angles and the entangler angles — account for only 1 920 parameters, or 1 _._ 3% of the full block. Table AIII also carries the register-width and upload-depth variants of an exploratory grid. An _upload pass_ encodes each of a head’s _dh_ = 64 input features once, so a circuit with _p_ passes has _L_ = _p dh/_ (2 _nq_ ) layers and the relation _dh_ = 2 _nqL_ holds only for a single pass, as in the deployed configuration ( _nq_ = 8, _p_ = 1). Since those cells are single-seed and differ in observablepool composition as well as in register width, no width or depth claim is drawn from them; the deployed configuration was selected on the grounds of circuit executability set out in the main text. Counts exclude the Pauli-index selection buffer, of shape (32 _,_ 64), which fixes which 64 observables each head measures and is architecture rather than a fitted quantity. 

### **Appendix A2: Training and evaluation protocol** 

### **Appendix A1: Model, installation, and parameter accounting** 

### **A1.1. Base model** 

All compression figures in the main text are computed on the total-parameter basis of Table AI. Replacing a decoder layer bypasses its attention, its sparse mixture-ofexperts feed-forward block, and both of its RMSNorms, removing the full 623 120 640 parameters of that layer. 

### **A1.2. Installation and interface** 

Each replacement is installed as a hook on one decoder layer. Writing _g_ **Θ** for the multi-head QNN block of Eq. (1) of the main text, the installed map is 



<!-- Start of picture text -->
y  =  x  +  α S − 1 ( g Θ ( S ( x )))  , (A1)<br><!-- End of picture text -->

where _S_ and _S_<sup>_−_1</sup> are fixed min–max affine maps stored as non-trainable buffers (4 _×_ 2048 floats), recovered once during Stage 1 and held constant thereafter. They rescale the activation into the range the encoding contract requires and undo that rescaling on the way out; they carry no trainable parameters and are excluded from all parameter counts. The residual gate _α_ is a single scalar parameter, and _α_ = 0 reproduces identity-skip exactly, which is the property the vanishing-gate argument of the main text relies on. 

Table AIV states the shared training configuration of every reported run and the separation between training, validation and evaluation data, and Table AV the reference values of the unmodified model. The separation was also checked by word-level _n_ -gram overlap between the training subset and the held-out sets: no 13-gram of WikiText-2 test occurs in the training subset (0 of 205 974) and 0 _._ 005% of those of C4 validation do (17 of 361 957, in 3 of 999 documents); the overlap of 8-grams is 0 _._ 02% for both sets. The full Wikipedia pool does contain 9 _._ 0% of the WikiText-2 13-grams. 

### **A2.1. Metrics and uncertainty** 

Two sources of uncertainty are kept separate throughout and never combined into a single figure. _Evaluation uncertainty at fixed weights._ Perplexity intervals are document bootstraps over 1000 resamples at a fixed bootstrap seed, computed on the negative log-likelihood (NLL) scale and exponentiated, so the intervals are asymmetric; downstream accuracy carries the `lm-eval` bootstrap standard error; top-1 agreement is a sequence bootstrap over 32 sequences only, and its intervals are correspondingly wide. _Optimization variability._ Reported as the sample standard deviation over three training seeds; at _n_ = 3 this estimates seed sensitivity, not a population confidence interval. _Paired bootstrap._ Twelve conditions (the nine of the main campaign and the three seed-42 circuit controls) retain per-document negative log-likelihood vectors, allowing a paired bootstrap in 

17 

TABLE AI. Parameter accounting for the base model, Qwen3-30B-A3B-Instruct-2507. 

|Property|Value|
|---|---|
|Total parameters|30 532 122 624|
|Decoder layers|48|
|Parameters per decoder layer|623 120 640|
|of which MoE experts (128 experts)|603 979 776|
|of which attention (_q, k, v, o_ proj. and _q, k_ norm)|18 874 624|
|of which MoE router|262 144|
|of which two RMSNorms|4 096|
|Active parameters per layer (top-8 of 128)|56 889 600|
|Active parameters, whole model|3 353 032 704|
|Non-layer parameters (embedding, LM head, final norm)|622 331 904|



which the same document indices are resampled for both arms, so shared document difficulty cancels; where the vectors were not retained we fall back on the Cauchy– Schwarz worst-case bound (the sum of the two standard errors), which is conservative and resolves fewer comparisons. Validation perplexity is the minimum over 40 measurements on the 256-sequence tail: a checkpointselection metric carrying min-of-40 optimism, not an unbiased test estimate, and never used for a cross-condition claim in the main text. Downstream tasks are LAMBADA OpenAI (5 153 items, `acc` ), HellaSwag (10 042, `acc` ~~`n`~~ `orm` ), ARC-easy (2 376, `acc` ~~`n`~~ `orm` ), ARC-challenge (1 172, `acc` ~~`n`~~ `orm` ), PIQA (1 838, `acc` ~~`n`~~ `orm` ), WinoGrande (1 267, `acc` ), and BoolQ (3 270, `acc` ); no multiplecomparison correction is applied across the seven tasks. 

### **A3.1. Readout ablations** 

Table AVIII isolates the learned readout at layer 1 under three separate treatments, all at seed 42 and sharing the interface, gate, schedule and seed of the full block. Removing the readout entirely and freezing it at a random initialization cost almost the same amount, 0 _._ 278 and 0 _._ 257 perplexity on WikiText-2, which is consistent with the readout performing a fitted basis alignment rather than supplying representational capacity that the rest of the block lacks; replacing it with a per-head LayerNorm, at 18 305 parameters, recovers most of the gap. This family is single-seed; removing the readout and replacing it with a LayerNorm are resolved against the full block by a paired bootstrap, while the frozen-readout arm rests on the Cauchy–Schwarz bound only. 

### **A3.2. Circuit controls** 

### **Appendix A3: Single-block replacement: per-seed data and readout ablations** 

Layer 1, _nq_ = 8, _L_ = 4, three training seeds per condition. Table AVI gives every individual run behind the seed-aggregated values of Table II of the main text, and Table AVII the aggregates themselves. On WikiText-2 the across-seed dispersion of the full block on the log scale is 0 _._ 00845 against a mean within-run bootstrap standard error of 0 _._ 01526, a ratio of 0 _._ 55: optimization variability is roughly half the measurement noise, which is why the two are reported separately. 

The gate column of Table AVI supports the main-text argument about the manner of the no-circuit control’s failure: two of its three seeds converge to gates of a few thousandths and land near the identity-skip reference, while the full block holds its gate between 0 _._ 157 and 0 _._ 178 at every seed. Gate magnitudes are not comparable across conditions in the nonzero regime, since the trainable diagonals of the mixers can rescale internally; only the vanishing limit carries an unambiguous reading. 

Three controls test whether the single-block benefit depends on the circuits being trained and entangled. All use the recipe of the full block (layer 1, _nq_ = 8, _L_ = 4, open _Rzz_ chain, 200 000 local samples for 30 epochs, then 20 000 global steps at learning rate 10<sup>_−_4</sup> ), and keep the mixers, the learned readout and the gate trainable. _No entangler_ : every _Rzz_ angle is set to zero and frozen (896 parameters), so each head is a product state; 144 385 parameters are trainable. _Frozen circuit, initial values_ : the variational _Rx_ angles, the _Rzz_ angles and the affine encoding angles are frozen at their initial values (6 016 parameters); the variational and entangling angles start as 0 _._ 1 _N_ (0 _,_ 1) and the encoding weights at _π_ , so this is a fixed encoding followed by weak rotations, not a random circuit; 139 265 parameters are trainable. _Frozen circuit, uniformly random_ : as the previous arm, but the _Rx_ and _Rzz_ angles are first redrawn from _U_ (0 _,_ 2 _π_ ) with a fixed generator (seed 42); the encoding affines keep their initial values. Held-out evaluation uses the same harness as Table AVI; the results are in Table AIX. 

Paired bootstrap over the evaluation documents (4 000 resamples; seed-42 control minus seed42 reference, in perplexity points, with 95% in- 

18 

TABLE AII. Architecture conditions. Trainable counts exclude frozen buffers, including the fixed Sylvester–Hadamard factor, the min–max interface maps of Eq. (A1), and the Pauli-index selection buffer. Mixer denotes the constrained mixer **Λ** 2 **HΛ** 1 of the main text. 

|Condition|Forward path|Trainable|
|---|---|---|
|Full multi-head QNN|mixer _→_tanh_→_QNN bank _→_learned readout _→_mixer|145 281|
|Circuit-only|as above, learned readout removed; raw expectations pass through|14 209|
|Frozen-readout|as full, readout held at its 0_._1_·_randn initialization|14 209|
|LayerNorm readout|as full, learned readout replaced by per-head LayerNorm|18 305|
|No-circuit (mixers only)|mixer _→_tanh_→_identity _→_mixer; all 32 heads removed|8 193|
|Matched MLP|2048_→_34_→_tanh_→_34_→_34_→_tanh_→_34_→_2048|142 537|
|Identity-skip|**y**=**x**; additive contribution zeroed at the hook|0|
|No entangler|as full, every _Rzz_ angle set to 0 and frozen (product-state heads)|144 385|
|Frozen circuit (initial values)|as full, circuit and encoding angles frozen at their initial values|139 265|
|Frozen circuit (uniform random)|as full, _Rx_ and _Rzz_ angles redrawn from _U_(0_,_2_π_) and frozen|139 265|



TABLE AIII. Trainable parameters by group for all reported conditions, including the exploratory register/depth grid cells and the three circuit controls (frozen groups are not trainable). “Circuit” is the sum of trainable encoding, single-qubit and entangler parameters. The total additionally includes the single residual scale _α_ , which belongs to no group. 

|Condition|Angles|Entangler|Encoding|Circuit|Readout|Mixers|Total|
|---|---|---|---|---|---|---|---|
|Full multi-head QNN (_nq_ = 8, _L_= 4)|1 024|896|4 096|6 016|131 072|8 192|145 281|
|Circuit-only|1 024|896|4 096|6 016|0|8 192|14 209|
|Frozen readout|1 024|896|4 096|6 016|frozen|8 192|14 209|
|LayerNorm readout|1 024|896|4 096|6 016|4 096|8 192|18 305|
|No-circuit (mixers only)|0|0|0|0|0|8 192|8 193|
|Matched MLP|–|–|–|–|–|–|142 537|
|No entangler|1 024|frozen|4 096|5 120|131 072|8 192|144 385|
|Frozen circuit, initial values|frozen|frozen|frozen|0|131 072|8 192|139 265|
|Frozen circuit, uniform random|frozen|frozen|frozen|0|131 072|8 192|139 265|
|_nq_ = 4, _L_= 8|1 024|768|4 096|5 888|131 072|8 192|145 153|
|_nq_ = 4, _L_= 16|2 048|1 536|8 192|11 776|131 072|8 192|151 041|
|_nq_ = 4, _L_= 24|3 072|2 304|12 288|17 664|131 072|8 192|156 929|
|_nq_ = 8, _L_= 8|2 048|1 792|8 192|12 032|131 072|8 192|151 297|
|_nq_ = 8, _L_= 12|3 072|2 688|12 288|18 048|131 072|8 192|157 313|
|Fused block, any _N_|1 024|896|4 096|6 016|131 072|8 192|145 281|



TABLE AIV. Training protocol and data separation. All primary and ablation runs share this configuration. Only `webmix-recon` overlaps the training corpus; it is reported as an in-corpus descriptive quantity throughout and never as evidence of generalization. 

|Parameter|Value|
|---|---|
|Stage 1|Local reconstruction, per-layer input/output fit|
|Stage 2|Full-model causal-LM optimization of the replacement block|
|Objective|Stage 1: MSE_−_0_._1 cos reconstruction loss; Stage 2: next-token negative log-likelihood|
|Training corpus|`webmix`<br>~~`c`~~`alib`, up to 10 000 sequences|
|Validation|256 sequences from the disjoint tail, no gradients|
|In-corpus evaluation|`webmix-recon`, 1 024 sequences; overlaps the training portion|
|Held-out evaluation|WikiText-2-raw test (583 sequences) and C4 English validation (1 024); never loaded|
|Stage 1 optimizer|learning rate 10<sup>_−_3</sup>, batch size 256, _≤_30 epochs on recorded activations<br>|
|Stage 2 optimizer|learning rate 10<sup>_−_4</sup>, batch size 1|
|Sequence length|1024 tokens|
|Training steps (stage 2)|20 000|
|Evaluation frequency|every 500 steps, giving 40 curve points|
|Checkpoint selection|best validation perplexity over the 40 points|
|Training seeds|42, 123, 7 (single-block); 42, with 123 replication at _N_ = 4_,_8 (fusion)|
|Observable selection seed|fixed; architecture, not a replicate|
|Simulation|classical statevector, complex64; no device noise or sampling error|
|Hardware|NVIDIA H200, two jobs per device with gradient checkpointing|



19 

TABLE AV. Unmodified Qwen3-30B-A3B reference values, with 95% intervals for perplexity and `lm-eval` standard errors for accuracy. 

|Metric|Value|
|---|---|
|WikiText-2 token PPL|8_._672 [8_._417_,_ 8_._935]|
|C4 token PPL|14_._305 [13_._870_,_ 14_._754]|
|`webmix-recon` PPL|8_._120 [7_._834_,_ 8_._415]|
|LAMBADA|0_._711_±_0_._006|
|HellaSwag|0_._798_±_0_._004|
|ARC-easy|0_._835_±_0_._008|
|ARC-challenge|0_._628_±_0_._014|
|PIQA|0_._805_±_0_._009|
|WinoGrande|0_._728_±_0_._012|
|BoolQ|0_._885_±_0_._006|



terval; WikiText-2 then C4). Against the full block: no entangler _−_ 0 _._ 236 [ _−_ 0 _._ 269 _, −_ 0 _._ 204] and _−_ 0 _._ 632 [ _−_ 0 _._ 674 _, −_ 0 _._ 592]; frozen circuit, initial values, _−_ 0 _._ 191 [ _−_ 0 _._ 224 _, −_ 0 _._ 160] and _−_ 0 _._ 612 [ _−_ 0 _._ 655 _, −_ 0 _._ 574]; frozen circuit, uniform random, _−_ 0 _._ 153 [ _−_ 0 _._ 182 _, −_ 0 _._ 123] and _−_ 0 _._ 552 [ _−_ 0 _._ 591 _, −_ 0 _._ 514]. Against the matched MLP: no entangler +0 _._ 022 [+0 _._ 004 _,_ +0 _._ 040] and +0 _._ 018 [ _−_ 0 _._ 001 _,_ +0 _._ 037]; initial values +0 _._ 067 [+0 _._ 049 _,_ +0 _._ 086] and +0 _._ 038 [+0 _._ 019 _,_ +0 _._ 057]; uniform random +0 _._ 105 [+0 _._ 087 _,_ +0 _._ 123] and +0 _._ 098 [+0 _._ 079 _,_ +0 _._ 117]. These intervals capture evaluation-set sampling only, not seed variation, which for the full block spans 9 _._ 230–9 _._ 387 on WikiText-2 (Table AVI); per-document likelihoods were not retained for the seed-123 runs, so no paired interval is given for them. During training the no-entangler arm fluctuated by about 0 _._ 3 validation perplexity points between evaluations in its last 2 000 steps at seed 42, so its selected checkpoint carries selection optimism of the kind described in Sec. A7.1. A classical trigonometric head of matched parameter count was not run. 

### **Appendix A4: Block fusion: complete data** 

One block of 145 281 trainable parameters, fixed across _N_ , replaces the contiguous span from layer 10 to layer 9 + _N_ , with all _N_ original layers bypassed. Table AX is the complete numerical basis of Fig. 3 of the main text, and additionally reports the frozen-readout arm omitted from that figure for legibility. Three orderings from this table are quoted in the main text. The full block is below the no-circuit control on all three evaluation sets at all five widths, 15 of 15. The circuit-only arm leads the nocircuit control on WikiText-2 at _N_ = 1, 2 and 4 and inverts by 0 _._ 013 and 0 _._ 002 at _N_ = 8 and _N_ = 16; on C4 it leads at every width. The matched MLP leads the full block on WikiText-2 and `webmix-recon` at every width, the two separated by only 0 _._ 002 on C4 at _N_ = 16. 

Downstream accuracy (Table AXI) does not reproduce the perplexity ordering: within a given _N_ the spread across the five conditions sits at or below the standard er- 

ror on HellaSwag, PIQA and WinoGrande, and where it exceeds it (BoolQ, ARC-challenge) the condition ranking is unstable across _N_ , so the main text draws its component conclusions from perplexity alone. Degradation _with N_ , by contrast, is orderly and common to all five conditions, steepest on the tasks most dependent on long-range context. Top-1 agreement (Table AXII) falls monotonically with _N_ for every condition, does not separate the conditions at any width, and does not track perplexity — the circuit-only arm has the highest agreement at _N_ = 1 despite being worse than the full block — which is why agreement and quality are reported as separate quantities. 

Fusion at _N_ = 4 and _N_ = 8 was replicated at a second seed (Table AXIII): seed 123 reproduces seed 42 to within _|_ ∆NLL _| ≤_ 0 _._ 0016 on every evaluation set (the table gives WikiText-2; on C4 and `webmix-recon` the values are at most 0 _._ 0010 in magnitude), an order of magnitude below the bootstrap standard error, so the shape of the fusion curve is not a seed artifact (a two-point check, not a variance estimate). 

### **Appendix A5: Disjoint multi-block replacement** 

Trainable parameters scale as _N ×_ 145 281, unlike the fusion setting. Table AXIV reports perplexity against the identity-skip reference of each layer set, and Table AXV downstream accuracy and top-1 agreement. As stated in the main text, this family is not a controlled contrast with block fusion: the scattered layer set is drawn from the model’s most sensitive layers, while the fusion span occupies the least sensitive middle of the stack, and the two identity-skip references differ by four orders of magnitude at _N_ = 16. The _N_ = 1 cell is the same architecture at the same layer as the single-block headline of Sec. A3 but reaches a different value in validation perplexity (6 _._ 4992 against 7 _._ 0081) because the warm start and gate initialization differ; the two are not comparable. 

### **Appendix A6: Compression accounting** 

Writing _P_ base = 30 532 122 624 for the base parameter count, _ℓ_ = 623 120 640 for the per-layer count, and _n_ add for the trainable parameters added, 



<!-- Start of picture text -->
P resulting =  P base  − Nℓ +  n add ,<br>P base<br>reduction = Nℓ − n add , ratio = . (A2)<br>P base P resulting<br><!-- End of picture text -->

Table AXVI applies these definitions to every reported configuration; the table is on the total-parameter basis. On the active-parameter basis (3 353 032 704 active parameters, 56 889 600 per layer) the reductions are 1 _._ 69%, 3 _._ 39%, 6 _._ 78%, 13 _._ 57% and 27 _._ 14% for _N_ = 1, 2, 4, 8 and 16. The operating point we defend is fusion at _N_ = 8: a 

20 

TABLE AVI. Single-block replacement at layer 1, per seed. Validation PPL is the checkpoint-selection metric of Sec. A2.1. The gate column is the converged residual scale _α_ . Identity-skip is untrained and has no seed variance; its Val PPL entry is the validation-set value of the model with the layer bypassed. 

|Condition|Seed|Val PPL|Gate _α_|WikiText-2|C4|`webmix-recon`|top-1|
|---|---|---|---|---|---|---|---|
|Baseline|–|–|–|8_._672|14_._305|8_._120|–|
|Identity-skip|–|8_._9535|0|11_._941|18_._706|11_._079|0_._800|
|Full multi-head QNN|42|6_._9706|0_._1744|9_._230|15_._001|8_._376|0_._856|
|Full multi-head QNN|123|7_._0087|0_._1777|9_._309|15_._087|8_._433|0_._854|
|Full multi-head QNN|7|7_._0451|0_._1571|9_._387|15_._208|8_._497|0_._853|
|Matched MLP|42|6_._6605|0_._5632|8_._972|14_._351|7_._989|0_._853|
|Matched MLP|123|6_._6377|0_._5598|9_._021|14_._289|7_._938|0_._852|
|Matched MLP|7|6_._6437|0_._5682|9_._031|14_._303|7_._965|0_._854|
|No-circuit|42|8_._0862|0_._0332|12_._050|17_._091|9_._858|0_._812|
|No-circuit|123|8_._7004|0_._0056|13_._698|18_._618|11_._022|0_._795|
|No-circuit|7|8_._7591|0_._0042|12_._613|18_._455|11_._039|0_._798|



TABLE AVII. Single-block aggregates corresponding to Table II of the main text, mean and sample standard deviation at _n_ = 3 seeds. 

|Condition|Val PPL|WikiText-2|C4|`webmix-recon`|
|---|---|---|---|---|
|Full multi-head QNN|7_._0081_±_0_._0372|9_._3087_±_0_._0787|15_._0987_±_0_._1038|8_._4356_±_0_._0606|
|Matched MLP|6_._6473_±_0_._0118|9_._0075_±_0_._0316|14_._3146_±_0_._0324|7_._9640_±_0_._0255|
|No-circuit|8_._5152_±_0_._3727|12_._7870_±_0_._8375|18_._0548_±_0_._8387|10_._6395_±_0_._6770|



TABLE AVIII. Readout ablations at layer 1, seed 42. The three treatments remove the readout, freeze it at its random initialization, and replace it with a per-head LayerNorm. The no-circuit control is a different architecture, listed for reference. 

|Condition|Trainable|Val PPL|Gate _α_|Wiki|Text-2||C4|`webmix-recon`|
|---|---|---|---|---|---|---|---|---|
|Full multi-head QNN (reference)|145 281|6_._9706|0_._1744|9_._230 [8_._957_,_|9_._511]|15_._001 [14_._545_,_|15_._471]|8_._376 [8_._078_,_ 8_._686]|
|LayerNorm readout|18 305|7_._0396|0_._3925|9_._332 [9_._055_,_|9_._618]|15_._094 [14_._636_,_|15_._568]|8_._466 [8_._166_,_ 8_._777]|
|Frozen readout|14 209|7_._1555|0_._1844|9_._487 [9_._208_,_|9_._775]|15_._249 [14_._785_,_|15_._728]|8_._597 [8_._295_,_ 8_._911]|
|Circuit-only|14 209|7_._1753|0_._2091|9_._508 [9_._228_,_|9_._795]|15_._284 [14_._819_,_|15_._764]|8_._645 [8_._342_,_ 8_._958]|
|No-circuit (mixers only)|8 193|8_._0862|0_._0332|12_._050 [11_._325_,_|12_._822]|17_._091 [16_._504_,_|17_._699]|9_._858 [9_._509_,_ 10_._219]|



TABLE AIX. Circuit controls at layer 1. Reference rows are those of Table AVI. Validation PPL for the controls is the best value of the training log on the same 256-sequence webmix tail. All control rows are one run; the no-entangler arm was run at two seeds. 

|Condition|Seed|Val PPL|WikiText-2|C4|top-1|
|---|---|---|---|---|---|
|Full multi-head QNN|42|6_._9706|9_._230|15_._001|0_._856|
|Full multi-head QNN|123|7_._0087|9_._309|15_._087|0_._854|
|Matched MLP|42|6_._6605|8_._972|14_._351|0_._853|
|No entangler|42|6_._6733|8_._994|14_._369|0_._859|
|No entangler|123|6_._6659|9_._002|14_._402|0_._853|
|Frozen circuit (initial values)|42|6_._6618|9_._039|14_._389|0_._853|
|Frozen circuit (uniform random)|42|6_._6946|9_._077|14_._449|0_._856|



21 

16 _._ 33% reduction in stored parameters, a factor of 1 _._ 195. The local compression ratios quoted in the main text are defined against the replaced span alone, as _Nℓ_ divided by the trainable replacement count. 

### **Appendix A7: Statistical resolution and caveats** 

A comparison is called _resolved_ when its 95% interval excludes the null; resolved statements below rest on the paired bootstrap where per-document vectors were retained and on the conservative Cauchy–Schwarz bound elsewhere. 

_a. Resolved at 95%._ The single-block full multihead QNN is better than identity-skipping the same layer (three of three evaluation sets at seed 42) and better than the no-circuit control (nine of nine seed-by-set combinations); every fused span is better than dropping the same span (15 of 15); fusion at _N_ = 1, 2 and 4 is better than the unmodified model (nine of nine, subject to the training-asymmetry confound below); fusion at _N_ = 8 is worse on WikiText-2 with C4 and `webmix-recon` unresolved (the parity statement of the main text); fusion at _N_ = 16 is worse on all three sets; removing the readout at a single depth costs a resolved amount; the single-block full multi-head QNN is worse than the matched MLP at seed 42; disjoint multi-block replacement at _N ≥_ 4 is worse than the unmodified model; at seed 42 all three circuit controls are better than the full block on WikiText2 and C4, the entangler-off control is worse than the matched MLP on WikiText-2 (+0 _._ 022; C4 unresolved), and the two frozen-circuit controls are worse than the matched MLP on both. 

_b. Directional but not resolved._ The full multi-head QNN is worse than the matched MLP at all nine seedby-set combinations, by 2 _._ 9 to 6 _._ 7%; only seed 42 is resolved. The frozen-readout ablation costs roughly 2–3% perplexity (bound only). Every cross-condition comparison within the fusion ablation is bound-only. 

_c. Bound-only nulls._ Register width and upload depth: the single-seed grid cells differ from the deployed configuration by _|_ ∆NLL _| <_ 0 _._ 017, none resolved; since these cells also differ in observable-pool composition (caveat 6 below), no width or depth conclusion is drawn. 

Table AXVII gives the paired-bootstrap comparisons underlying the fusion claims of the main text. 

### **A7.1. Caveats and confounds** 

1. **Training asymmetry.** The replacement is trained for 20 000 steps on `webmix` ~~`c`~~ `alib` and the 

base model is not; gains over the unmodified model are not a capability claim, since identity-skip is untrained and no fine-tuned base model was run. 

2. **`webmix-recon` is not held out** (in-corpus, descriptive only). 

3. **Validation perplexity is a selection metric** (minimum of 40 measurements) and carries the corresponding optimism; no cross-condition claim rests on it. 

4. **The BoolQ drop is consistent with finetuning, not architecture:** the full block and the matched MLP reach 0 _._ 83 against 0 _._ 885 for the base. 

5. **Register-width cells** differ in observable-pool composition as well as qubit count; no width comparison is made. 

6. **Per-document likelihoods** were retained for twelve conditions only; every other comparison rests on the conservative bound. 

7. **Circuit controls are largely single-seed** (Appendix A3.2); only the entangler-off control has a second seed. 

8. **Beyond the headline configurations the campaign is single-seed.** 

**Anomalies, disclosed rather than smoothed over.** One seed-7 cell shows an anomalous word-level perplexity (38 _._ 128 against a token perplexity of 9 _._ 387); word-level perplexity is excluded from every aggregate and comparison. Some evaluation curves show large transient spikes (the _nq_ = 4 three-pass cell reaches 7 _._ 768 at step 20 000 against a best of 7 _._ 0175). One block of the _N_ = 8 multi-block configuration converges to a negative residual gate, _α_ = _−_ 0 _._ 0339; undiagnosed. The _N_ = 12 fused span was trained but never benchmarked, and is not reported. 

**What this evidence does not establish.** No quantum advantage; no claim that a quantum module is _necessary_ , only that, at a sensitive block, the one built performs work beyond that of the surrounding classical components; no preservation of all model capabilities (the position-wise structure removes cross-token mixing at every replaced depth); no qubit-count or depthscaling law; and no comparison against practical compression pipelines; and, given the circuit controls of Appendix A3.2, no claim that the single-block recovery is specific to trained or entangled circuits. 

22 

TABLE AX. Fusion ablation, held-out and in-corpus perplexity with 95% bootstrap intervals. The identity-skip rows drop the same span without supplying a replacement. The frozen-readout arm is reported here only; it is omitted from Fig. 3 of the main text. 

|_N_|Condition|WikiText-2|C4|`webmix-recon`|
|---|---|---|---|---|
|–|Baseline|8_._672 [8_._417_,_ 8_._935]|14_._305 [13_._870_,_ 14_._754]|8_._120 [7_._834_,_ 8_._415]|
|1|Identity-skip|8_._791<br>|14_._432<br>|8_._240<br>|
|1|Full multi-head QNN|8_._144 [7_._903_,_ 8_._392]|13_._628 [13_._221_,_ 14_._046]|7_._595 [7_._321_,_ 7_._879]|
|1|Frozen readout|8_._204 [7_._963_,_ 8_._454]|13_._732 [13_._323_,_ 14_._154]|7_._659 [7_._383_,_ 7_._945]|
|1|Circuit-only|8_._194 [7_._952_,_ 8_._443]|13_._664 [13_._255_,_ 14_._085]|7_._648 [7_._373_,_ 7_._932]|
|1|No-circuit|8_._315 [8_._070_,_ 8_._567]|13_._853 [13_._440_,_ 14_._278]|7_._800 [7_._523_,_ 8_._088]|
|1|Matched MLP|7_._969 [7_._733_,_ 8_._212]|13_._323 [12_._925_,_ 13_._733]|7_._371 [7_._102_,_ 7_._651]|
|2|Identity-skip|8_._899|14_._604|8_._362|
|2|Full multi-head QNN|8_._250 [8_._008_,_ 8_._499]|13_._711 [13_._303_,_ 14_._131]|7_._674 [7_._399_,_ 7_._958]|
|2|Frozen readout|8_._257 [8_._014_,_ 8_._508]|13_._765 [13_._355_,_ 14_._186]|7_._717 [7_._441_,_ 8_._004]|
|2|Circuit-only|8_._277 [8_._033_,_ 8_._529]|13_._820 [13_._409_,_ 14_._243]|7_._782 [7_._506_,_ 8_._069]|
|2|No-circuit|8_._377 [8_._130_,_ 8_._630]|13_._975 [13_._561_,_ 14_._402]|7_._902 [7_._623_,_ 8_._191]|
|2|Matched MLP|8_._030 [7_._793_,_ 8_._273]|13_._336 [12_._940_,_ 13_._745]|7_._417 [7_._147_,_ 7_._697]|
|4|Identity-skip|8_._951|14_._848|8_._582|
|4|Full multi-head QNN|8_._314 [8_._069_,_ 8_._567]|13_._913 [13_._501_,_ 14_._338]|7_._836 [7_._558_,_ 8_._123]|
|4|Frozen readout|8_._401 [8_._155_,_ 8_._655]|14_._004 [13_._590_,_ 14_._431]|7_._896 [7_._619_,_ 8_._184]|
|4|Circuit-only|8_._441 [8_._191_,_ 8_._698]|14_._024 [13_._609_,_ 14_._452]|7_._920 [7_._641_,_ 8_._209]|
|4|No-circuit|8_._488 [8_._239_,_ 8_._744]|14_._152 [13_._736_,_ 14_._581]|8_._044 [7_._763_,_ 8_._334]|
|4|Matched MLP|8_._186 [7_._945_,_ 8_._434]|13_._577 [13_._175_,_ 13_._991]|7_._582 [7_._309_,_ 7_._865]|
|8|Identity-skip|9_._659|15_._459|9_._066|
|8|Full multi-head QNN|8_._748 [8_._493_,_ 9_._011]|14_._310 [13_._888_,_ 14_._744]|8_._170 [7_._886_,_ 8_._464]|
|8|Frozen readout|8_._825 [8_._569_,_ 9_._088]|14_._479 [14_._053_,_ 14_._919]|8_._257 [7_._971_,_ 8_._552]|
|8|Circuit-only|8_._850 [8_._592_,_ 9_._115]|14_._528 [14_._100_,_ 14_._969]|8_._339 [8_._053_,_ 8_._636]|
|8|No-circuit|8_._837 [8_._580_,_ 9_._101]|14_._543 [14_._116_,_ 14_._984]|8_._344 [8_._057_,_ 8_._641]|
|8|Matched MLP|8_._562 [8_._311_,_ 8_._820]|14_._238 [13_._818_,_ 14_._672]|8_._036 [7_._754_,_ 8_._328]|
|16|Identity-skip|13_._115|19_._898|12_._129|
|16|Full multi-head QNN|9_._918 [9_._633_,_ 10_._212]|15_._785 [15_._325_,_ 16_._258]|9_._220 [8_._909_,_ 9_._542]|
|16|Frozen readout|9_._902 [9_._617_,_ 10_._194]|15_._843 [15_._382_,_ 16_._317]|9_._245 [8_._933_,_ 9_._567]|
|16|Circuit-only|10_._091 [9_._801_,_ 10_._391]|16_._084 [15_._615_,_ 16_._566]|9_._400 [9_._085_,_ 9_._727]|
|16|No-circuit|10_._089 [9_._799_,_ 10_._387]|16_._185 [15_._714_,_ 16_._671]|9_._493 [9_._176_,_ 9_._820]|
|16|Matched MLP|9_._868 [9_._584_,_ 10_._160]|15_._787 [15_._325_,_ 16_._263]|9_._114 [8_._804_,_ 9_._435]|



TABLE AXI. Fusion downstream accuracy, seed 42. The `lm-eval` bootstrap standard error is given in the final row and is essentially constant within a column across conditions and widths. 

|_N_|Condition|LAMBADA|HellaSwag|ARC-e|ARC-c|PIQA|WinoG|BoolQ|
|---|---|---|---|---|---|---|---|---|
|1|Full multi-head QNN|0_._706|0_._795|0_._838|0_._634|0_._813|0_._725|0_._841|
|1|Frozen readout|0_._700|0_._796|0_._845|0_._625|0_._812|0_._732|0_._839|
|1|Circuit-only|0_._698|0_._799|0_._838|0_._619|0_._815|0_._739|0_._847|
|1|No-circuit|0_._699|0_._798|0_._840|0_._618|0_._806|0_._725|0_._850|
|1|Matched MLP|0_._710|0_._797|0_._827|0_._607|0_._817|0_._736|0_._824|
|2|Full multi-head QNN|0_._711|0_._795|0_._842|0_._623|0_._815|0_._724|0_._831|
|2|Frozen readout|0_._699|0_._795|0_._851|0_._617|0_._820|0_._728|0_._855|
|2|Circuit-only|0_._695|0_._796|0_._819|0_._589|0_._811|0_._721|0_._806|
|2|No-circuit|0_._703|0_._792|0_._838|0_._605|0_._810|0_._727|0_._838|
|2|Matched MLP|0_._721|0_._799|0_._829|0_._607|0_._817|0_._730|0_._840|
|4|Full multi-head QNN|0_._688|0_._787|0_._822|0_._599|0_._814|0_._711|0_._827|
|4|Frozen readout|0_._688|0_._788|0_._840|0_._608|0_._818|0_._724|0_._849|
|4|Circuit-only|0_._689|0_._788|0_._843|0_._622|0_._804|0_._717|0_._842|
|4|No-circuit|0_._688|0_._785|0_._838|0_._618|0_._813|0_._712|0_._844|
|4|Matched MLP|0_._709|0_._790|0_._823|0_._593|0_._814|0_._719|0_._798|
|8|Full multi-head QNN|0_._683|0_._768|0_._835|0_._605|0_._802|0_._704|0_._865|
|8|Frozen readout|0_._664|0_._764|0_._835|0_._599|0_._801|0_._707|0_._862|
|8|Circuit-only|0_._685|0_._766|0_._827|0_._596|0_._799|0_._707|0_._857|
|8|No-circuit|0_._666|0_._768|0_._812|0_._571|0_._805|0_._700|0_._847|
|8|Matched MLP|0_._687|0_._774|0_._823|0_._583|0_._807|0_._702|0_._845|
|16|Full multi-head QNN|0_._637|0_._721|0_._767|0_._496|0_._783|0_._605|0_._762|
|16|Frozen readout|0_._627|0_._718|0_._774|0_._500|0_._787|0_._611|0_._767|
|16|Circuit-only|0_._619|0_._719|0_._757|0_._495|0_._782|0_._617|0_._741|
|16|No-circuit|0_._618|0_._718|0_._775|0_._512|0_._784|0_._612|0_._759|
|16|Matched MLP|0_._636|0_._720|0_._790|0_._521|0_._789|0_._613|0_._784|
|`lm-e`|`val` s.e.|0_._006–0_._007|0_._004–0_._005|0_._007–0_._009|0_._014–0_._015|0_._009–0_._010<br>|0_._012–0_._014|0_._006–0_._008|



23 

TABLE AXII. Top-1 next-token agreement with the unmodified model on C4, with 95% sequence-bootstrap intervals over 32 sequences. 

|_N_|Full multi-head QNN|Frozen readout|Circuit-only|No-|circuit<br>M|atched MLP|
|---|---|---|---|---|---|---|
|1|0_._883 [0_._875_,_ 0_._892]|0_._882 [0_._873_,_ 0_._892]<br>0_._890 [|0_._881_,_ 0_._899]|0_._888 [0_._880_,_|0_._896]<br>0_._873|[0_._863_,_ 0_._882]|
|2|0_._875 [0_._866_,_ 0_._884]|0_._878 [0_._869_,_ 0_._888]<br>0_._876 [|0_._867_,_ 0_._886]|0_._880 [0_._871_,_|0_._889]<br>0_._859|[0_._849_,_ 0_._868]|
|4|0_._861 [0_._850_,_ 0_._872]|0_._867 [0_._857_,_ 0_._877]<br>0_._866 [|0_._857_,_ 0_._875]|0_._863 [0_._854_,_|0_._873]<br>0_._854|[0_._844_,_ 0_._864]|
|8|0_._838 [0_._829_,_ 0_._848]|0_._847 [0_._838_,_ 0_._857]<br>0_._840 [|0_._830_,_ 0_._850]|0_._839 [0_._827_,_|0_._851]<br>0_._835|[0_._825_,_ 0_._847]|
|16|0_._775 [0_._764_,_ 0_._788]|0_._780 [0_._768_,_ 0_._792]<br>0_._779 [|0_._768_,_ 0_._792]|0_._773 [0_._761_,_|0_._785]<br>0_._778|[0_._766_,_ 0_._789]|



TABLE AXIII. Fusion seed replication at _N_ = 4 and _N_ = 8; ∆NLL is the WikiText-2 change relative to seed 42. The seed123 logs carry no evaluation curve, so no validation perplexity is available. 

|||||`webmix-`||∆NLL|
|---|---|---|---|---|---|---|
|_N_|Seed|WikiText-2|C4|`recon`|top-1|vs. s42|
|4|42|8_._314|13_._913|7_._836|0_._861|–|
|4|123|8_._307|13_._927|7_._832|0_._862|_−_0_._0008|
|8|42|8_._748|14_._310|8_._170|0_._838|–|
|8|123|8_._762|14_._316|8_._175|0_._839|+0_._0016|



TABLE AXIV. Disjoint multi-block replacement. The identity-skip column is the reference for the corresponding layer set, that is, the model with the same layers removed and nothing trained. 

|_N_|Layer set|Trainable|Val PPL|WikiText-2|Identity-skip|C4|`webmix-recon`|
|---|---|---|---|---|---|---|---|
|1|_{_1_}_|145 281|6_._4992|8_._946|11_._941|14_._146|7_._766|
|2|_{_1_,_45_}_|290 562|6_._9116|9_._758|13_._460|14_._874|8_._201|
|4|_{_1_,_43_,_44_,_45_}_|581 124|8_._4892|13_._700|22_._379|17_._870|10_._139|
|8|_{_1_,_3_,_40_,_42_,_43_,_44_,_45_,_46_}_|1 162 248|14_._1309|33_._861|558_._5|29_._635|17_._005|
|16|_{_1–6_,_8_,_38–46_}_|2 324 496|42_._4301|149_._252|1_._19_×_10<sup>5</sup>|84_._600|50_._512|



TABLE AXV. Disjoint multi-block downstream accuracy and top-1 agreement. 

|_N_|LAMBADA|HellaSwag|ARC-e|ARC-c|PIQA|WinoG|BoolQ|top-1|
|---|---|---|---|---|---|---|---|---|
|1|0_._694|0_._782|0_._847|0_._648|0_._801|0_._714|0_._835|0_._851|
|2|0_._611|0_._775|0_._829|0_._635|0_._801|0_._721|0_._858|0_._819|
|4|0_._651|0_._729|0_._789|0_._596|0_._761|0_._700|0_._846|0_._759|
|8|0_._515|0_._646|0_._693|0_._504|0_._713|0_._665|0_._717|0_._636|
|16|0_._089|0_._423|0_._419|0_._305|0_._608|0_._549|0_._635|0_._430|



TABLE AXVI. Whole-model compression accounting. 

|Condition|_N_|Removed|Added|Resulting|Reduction|
|---|---|---|---|---|---|
|Single-block, full multi-head QNN|1|623 120 640|145 281|29 909 147 265|2_._0404%|
|Single-block, MLP|1|623 120 640|142 537|29 909 144 521|2_._0404%|
|Single-block, no-circuit|1|623 120 640|8 193|29 909 010 177|2_._0408%|
|Identity-skip|1|623 120 640|0|29 909 001 984|2_._0409%|
|Fusion _N_ = 1|1|623 120 640|145 281|29 909 147 265|2_._0404%|
|Fusion _N_ = 2|2|1 246 241 280|145 281|29 286 026 625|4_._0813%|
|Fusion _N_ = 4|4|2 492 482 560|145 281|28 039 785 345|8_._1630%|
|**Fusion** _N_ = 8|8|4 984 965 120|145 281|25 547 302 785|**16**_._**3265**%|
|Fusion _N_ = 16|16|9 969 930 240|145 281|20 562 337 665|32_._6534%|
|Multi-block _N_ = 2|2|1 246 241 280|290 562|29 286 171 906|4_._0808%|
|Multi-block _N_ = 4|4|2 492 482 560|581 124|28 040 221 188|8_._1616%|
|Multi-block _N_ = 8|8|4 984 965 120|1 162 248|25 548 319 752|16_._3231%|
|Multi-block _N_ = 16|16|9 969 930 240|2 324 496|20 564 516 880|32_._6463%|



24 

TABLE AXVII. Paired bootstrap, fused block against the stated reference, per evaluation set. ∆NLL is negative when the fused model is better. Intervals are 95% on the perplexity ratio; a comparison is resolved when the interval excludes 1. 

|Comparison|Eval set|∆NLL|Ratio|95% CI|Resolved|
|---|---|---|---|---|---|
|Fusion _N_ = 1 vs. baseline|WikiText-2|_−_0_._0628|0_._939|[0_._936_,_ 0_._943]|yes|
|Fusion _N_ = 1 vs. baseline|C4|_−_0_._0485|0_._953|[0_._951_,_ 0_._955]|yes|
|Fusion _N_ = 1 vs. baseline|`webmix-recon`|_−_0_._0668|0_._935|[0_._929_,_ 0_._942]|yes|
|Fusion _N_ = 2 vs. baseline|WikiText-2|_−_0_._0499|0_._951|[0_._948_,_ 0_._955]|yes|
|Fusion _N_ = 2 vs. baseline|C4|_−_0_._0424|0_._958|[0_._956_,_ 0_._961]|yes|
|Fusion _N_ = 2 vs. baseline|`webmix-recon`|_−_0_._0565|0_._945|[0_._939_,_ 0_._952]|yes|
|Fusion _N_ = 4 vs. baseline|WikiText-2|_−_0_._0422|0_._959|[0_._955_,_ 0_._962]|yes|
|Fusion _N_ = 4 vs. baseline|C4|_−_0_._0278|0_._973|[0_._970_,_ 0_._975]|yes|
|Fusion _N_ = 4 vs. baseline|`webmix-recon`|_−_0_._0356|0_._965|[0_._958_,_ 0_._972]|yes|
|Fusion _N_ = 8 vs. baseline|WikiText-2|+0_._0087|1_._009|[1_._005_,_ 1_._013]|yes|
|Fusion _N_ = 16 vs. baseline|WikiText-2|+0_._1342|1_._144|[1_._137_,_ 1_._150]|yes|
|Fusion _N_ = 16 vs. identity-skip|WikiText-2|_−_0_._2794|0_._756|[0_._752_,_ 0_._761]|yes|



