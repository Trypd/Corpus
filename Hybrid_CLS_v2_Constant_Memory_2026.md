# Hybrid CLS-v2: Constant-Memory O(1) Context Compression for Real-World Code and Language via Dual-Store Fast Weights, Structural Salience, and Fail-Closed Spill Boundaries

**Symbolia Systems Research**  
December 2026

> **Conversion note.** The text, 18 numbered equations, seven tables, five figure captions, references and both algorithms are transcribed from the 18-page PDF. The graphical panels are omitted. Tables use fixed-width text, and figures and tables are placed between complete passages.

## Abstract

Standard autoregressive Transformer serving stores an O(L) Key–Value (KV) cache whose memory footprint scales linearly with context length L—requiring 1.0–32.0 GiB in BF16 across 4k–128k tokens for a standard 64-layer 35B GQA-8 model (40–1,280 MiB in FP8 even for a 3:1 hybrid Gated DeltaNet/GQA architecture). Yet worst-case Shannon source coding bounds govern uniform incompressible noise (8.0 b/B), whereas real-world source code and English prose occupy a low-entropy structured manifold (1.09–2.25 b/B under universal compression; 2.59–3.03 b/B under a 10.7M byte-level language model) whose predictive mutual information saturates at 4.0% of prefix entropy by L = 32 KiB. Across model scales from 10.7M to 35B parameters, BF16 KV caches exhibit $10^4$×–$10^6$× raw headroom over source entropy, factorizing cleanly into architecture/quantization, KV representation bloat (4,096×–524,288×), and lossless data-manifold redundancy (3.55×–7.36×, compounded further by lossy predictive compression).

We introduce Hybrid CLS-v2, a domain-general, constant-memory O(1) context compression engine modeled on Complementary Learning Systems (CLS) and hardened via blind adversarial red-teaming. Designed as a universal long-context memory layer for coding agents, long-document Q&A (legal, financial, clinical, multilingual, SQL, research), 16 GB local devices, and high-assurance systems, Hybrid CLS-v2 executes four strictly O(L)-prefill, O(1)-storage stages: (1) an O(L) 3-regime ambient surprisal router ($\tau_{\mathrm{noise}}$ = 5.5 b/B, flanking windows, Shannon-clamped empirical rates) paired with a Zero-Regex Minimal Domain-General Semantic Hippocampus (`salience_mode="intrinsic"`, adding +0.0415% FLOPs on Stage 1’s existing probabilities) plus optional pluggable extractors (`salience_mode="hybrid"`: SiteTable for code and `DocumentSalienceExtractor` for contracts) and exact O(L) BPE token-piece alignment (`piece_align`); (2) a Neocortex fast-weight store (≥ 90% of budget B) packing INT8/FP8 LoRA updates across all 7 hybrid GQA and Gated DeltaNet linear projections (`q_proj`, `k_proj`, `v_proj`, `o_proj`, `in_proj_qkv`, `in_proj_z`, `out_proj`) with mandatory FP32 MoE router preservation and an Online-TTT Trust-Region & Synaptic Habituation Law (length-invariant effective LR, biological shingle/loss habituation, and an exact $O(r^2(d_{\mathrm{in}}+d_{\mathrm{out}}))$ per-module Frobenius norm clamp $\lVert \frac{\alpha}{\sqrt r}BA\rVert_F \le 0.15$); (3) a Hippocampus episodic store (≤ 10% of B) with once-per-session INT4/INT8 KV materialization; and (4) a fixed 128 B (1,024-bit) Whole-Symbol Bloom SPILL Boundary with a 50% popcount saturation fuse (`BLOOM_SATURATED -> GLOBAL_SPILL`) converting silent hallucination past the Shannon cliff $L^*$ into fail-closed O(L) escalation.

In controlled blind ablations on a 10.72M-parameter RoPE Transformer across L ∈ {128, …, 4096} and B ∈ {2, …, 512} KiB, Hybrid CLS strictly Pareto-dominates pure virtual-KV and pure fast-weight baselines on blind Python code (KL = 0.027 nats at 1,732 B, 2,700× compression, 18.6× cleaner than random bytes) and English prose (KL = 0.037 at 32 KiB) while surfacing four prototype flaws mathematically eliminated in CLS-v2. Validated zero-shot on live silicon (single 48 GB NVIDIA L40S, Qwen4-35B-A3B-TableFree, 4k → 128k), Hybrid CLS-v2 passes (i) 6/6 structural serving gates with a flat 27.19 MiB (28,515,492 B) register (47.07× smaller than the hybrid model’s 1,280 MiB FP8 KV and 1,205× smaller than a 32.0 GiB reference 35B GQA-8 BF16 KV cache), flat peak VRAM (35.53 GiB ± 2.5 MiB), flat 176.2 ms p50 query latency, 100% deep logic-flip (24/24) and buried UUID (12/12) recall, 100% noise shedding / 0% false shedding, 0.00% Bloom decoy FPR (0/200), and 0/24 silent false positives; and (ii) 5-suite end-to-end generative parity (`max_new_tokens = 24`), achieving 16/16 (100.0%) exact match on RULER MK-NIAH + 3-hop tracking (4k → 64k, KL = 0.0087–0.0172 nats, 27.19 MiB vs. 1,449.0 MB Full KV at 64k), 16/16 (100.0%) on 16k/32k Legal Contracts before and after `update_diff()` amendments (892 ms at 32k, 16.16× speedup, 0 escalations), 3/3 (100.0%) in zero-regex `salience_mode="intrinsic"` on a 16k French + SQL document (KL = 0.00279 nats), 8/8 (100.0%) fail-closed E2E (75% raw, 0 silent false passes) on 16k Code Q&A, and 341.3 ms generative query p50 vs. 324.5 ms Full KV (0.951×) after our Online-TTT Trust-Region Law collapsed next-token KL by 171×–710× (0% → 100.0% at 32k/64k).

## 1. Introduction

Autoregressive Transformers [21] avoid quadratic recomputation during decoding by caching layer-wise Key–Value (KV) tensors whose footprint scales linearly as O(L) with sequence length L. At 35B scale, a standard 64-layer Grouped-Query Attention (GQA-8) model [1] allocates 256 KiB/token (2,097,152 bits/token) in BF16, reaching 32.0 GiB per session at L = 128k. Even modern 3:1 hybrid Gated DeltaNet + GQA architectures [23] quantized to FP8 grow linearly by 32.0× from 4k to 128k tokens (40 MiB → 1,280 MiB per session), turning multi-repository serving and local workstation inference into an HBM capacity wall.

Biological intelligence demonstrates that O(L) memory is unnecessary for structured real-world streams. The human brain operates in a fixed O(1) physical envelope (1.4 kg, 20 W), processing roughly $10^{10}$ linguistic and cognitive tokens over an 80-year lifetime using ∼8.6 × $10^{10}$ neurons and ∼$10^{14}$ synapses. At Bartol et al.’s [2] nanoconnectomic capacity of 4.7 bits/synapse, total raw synaptic storage is approximately 58.8 TB. Over $10^{10}$ lifetime tokens, a 35B Dense MHA BF16 KV cache requires 20.97 PB (357× brain capacity), a 35B GQA-8 BF16 cache requires 2.62 PB (44.6×), and even 35B MLA-512 BF16 [5] requires 0.655 PB (11.1×)—yet the Shannon lossless information content of $10^{10}$ English BPE tokens (9.00 bits/tok) is only 11.2 GB (5,222× smaller than human synapses). Biology resolves this gap via Complementary Learning Systems (CLS) [12]: a high-capacity consolidated semantic manifold (Neocortex) paired with a sparse episodic store (Hippocampus), supplemented by external O(L) records whenever arbitrary verbatim recall exceeds capacity.

Worst-case information theory [17] appears to forbid O(1) memory only because it analyzes uniform incompressible noise (H = 8.0 b/B). Real software repositories and technical prose occupy a low-entropy manifold (1.09–2.25 b/B under universal compression; 2.59–3.03 b/B under a small causal LM), sitting $10^4$×–$10^6$× inside BF16 KV storage. Yet our empirical ablations uncover an equally sharp constraint: pure neural compression fails on exact low-surprisal code semantics, and pure unsupervised surprisal fails on logic flips. Specifically:

- Pure virtual-KV compressors (Perceiver [9], Online SVD [11], Sink+Recent+SVD [22]) and hypernetworks collapse to 0% directional accuracy ($\Delta_{\mathrm{flip}}$ = 0.00) on deep single-character logic flips (> vs. >=, return True vs. return False).

- Pure online fast weights (TTT-LoRA [16, 8, 19]) preserve deep logic-flip polarity (100% directional accuracy), yet suffer catastrophic weight corruption on sustained random noise (KL = 3.680, NCRS = −2.80).

- Pure unsupervised surprisal gating sheds random noise with 100% precision/recall, yet exhibits a provable blind spot on return True/False (2.46 nats, z = +0.26, yielding 0% episodic sketch survival).

**Figure 1.** Four-stage Hybrid CLS-v2 hourglass architecture separating learned semantic fast weights (≥ 90% of B) from deterministic structural anchors (≤ 10% of B) and a calibrated 128 B whole-symbol SPILL boundary.

The *Right Lesson* is a domain-general narrow-waist separation of concerns applicable wherever worst-case barriers (such as Shannon’s random-noise bound or Rice’s Theorem [14] in program analysis) overstate structured real-world complexity—across coding agents, long-document enterprise Q&A, consumer edge inference, and high-assurance systems. In Hybrid CLS-v2 (Figure 1), we separate (i) learned fast-weight manifold compression (Neocortex $\Delta W$, shielded from noise and bounded by an Online-TTT Trust-Region & Synaptic Habituation Law), (ii) a Zero-Regex Minimal Domain-General Semantic Hippocampus (`salience_mode="intrinsic"`) optionally composed with lightweight domain plugins (SiteTable for code, `DocumentSalienceExtractor` for contracts) and materialized once per session, and (iii) an explicit fail-closed overflow boundary (128 B Whole-Symbol Bloom SPILL) that escalates to exact O(L) retrieval whenever irreducible bindings exceed the Shannon capacity cliff $L^*$.

## 2. Information-Theoretic Capacity Bounds and the Shannon Cliff $L^*$

### 2.1. Exact KV-Cache Accounting and Three-Way Headroom Factorization

For Multi-Head or Grouped-Query Attention with $L_{\mathrm{layers}}$ full-attention layers, $n_{\mathrm{kv}}$ KV heads, head dimension $d_{\mathrm{head}}$, and element width b ∈ {16, 8, 4} bits (BF16, FP8, INT4), KV storage per token is

$$
\mathrm{KV}_{\mathrm{MHA/GQA}}(b)=2\cdot L_{\mathrm{layers}}\cdot n_{\mathrm{kv}}\cdot d_{\mathrm{head}}\cdot b,\tag{1}
$$

while Multi-Head Latent Attention (MLA) [5] with joint latent dimension $d_c$ and decoupled RoPE dimension $d_R$ requires

$$
\mathrm{KV}_{\mathrm{MLA}}(b)=L_{\mathrm{layers}}\cdot(d_c+d_R)\cdot b.\tag{2}
$$

### Table 1

Empirical entropy rates across multi-megabyte real corpora and uniform noise, alongside live blind cross-entropy of our 10.72M byte-level RoPE Transformer (`blind_test`, zero overlap).

```text
Domain (Sample Size)                                  H₀      H₂ʰᵒ WB      zstd-19        lzma-9 Heff         BPE (∼ 4B)           Toy LM            Ratio vs.
                                                   (b/B)         (b/B)       (b/B)             (b/B)           (bits/tok)           (b/B)         Python LM
Real Rust Code (2.00 MiB)                          4.872          2.569        1.0986           1.0868                4.35          3.8024             1.47×
Real Python Code (2.00 MiB)                        4.566          2.658        1.5078           1.4814                5.93         2.5897              1.00×
Real English Prose (1.41 MiB)                      5.048          3.096        2.3042           2.2509                9.00         3.0326              1.17×
Uniform Random ASCII-95 (2.00 MiB)                 6.570          6.770        6.6490           6.5699               26.28         8.8869              3.43×
Uniform Random Bytes-256 (2.00 MiB)                8.000          8.726        8.0002           8.0000               32.00        13.7097              5.29×
```

### Table 2

Exact KV bits/token and 3-way headroom factorization across scales (10.7M → 35B). Because Toy 10.7M is byte-level (9.0 KiB/B) and GPT-2 Small is BPE (36 KiB/4 B), per-byte KV bloat is identical.

```text
Model Scale & Precision      KV bits/tok     Eaten vs. MHA          Repr. Bloat         Rust (1.09)      Python (1.48)       English (2.25)         Rand (8.00)
Toy RoPE 10.7M (BF16)               73,728             1.0×              9,216×             67,840×            49,769×             32,755×               9,216×
GPT-2 Small 124M (BF16)            294,912             1.0×              9,216×             67,840×            49,769×             32,755×               9,216×
7B Dense MHA (BF16)              4,194,304             1.0×            131,072×           964,829×           707,828×            465,847×              131,072×
7B GQA-8 (BF16 / INT4)      1.05M / 262K           4 × /16×    32.8K× → 8.2K×       241K× → 60K×       177K× → 44K×        116K× → 29K×        32.8K× → 8.2K×
35B Dense MHA (BF16)            16,777,216             1.0×            524,288×             3.86M×             2.83M×              1.86M×              524,288×
35B GQA-8 (BF16 / INT4)     2.10M / 524K           8 × /32×   65.5K× → 16.4K×      482K× → 121K×       354K× → 88K×        233K× → 58K×       65.5K× → 16.4K×
35B MLA-512 (BF16 / INT4)    524K / 131K         32 × /128×     16.4K × /4,096×     121K × /30.2K×    88.5K × /22.1K×     58.2K × /14.6K×       16.4K × /4,096×
```

To separate architectural tensor bloat from intrinsic data compressibility, every dense headroom ratio relative to BF16 MHA factorizes identically as

$$
\underbrace{\frac{\mathrm{KV}_{\mathrm{MHA,BF16}}}{H_{\mathrm{source}}}}_{\text{Total dense headroom}}
=\underbrace{\frac{\mathrm{KV}_{\mathrm{MHA,BF16}}}{\mathrm{KV}_{\mathrm{arch,prec}}}}_{\text{(1) Arch / Quant}}
\times\underbrace{\frac{\mathrm{KV}_{\mathrm{arch,prec}}}{8\cdot b_{\mathrm{tok}}}}_{\text{(2) KV Repr. Bloat}}
\times\underbrace{\frac{8.0}{H_{\mathrm{bpb}}}}_{\text{(3) Lossless Redundancy}},\tag{3}
$$

where $b_{\mathrm{tok}}$ is bytes per token (1.0 for byte-level models; 4.0 BPE baseline). Table 1 reports empirical source entropy on ≥ 1.41 MiB real code, English prose, and uniform pseudorandom corpora using plug-in $H_0$, held-out 80/20 Witten–Bell smoothed $H_2^{\mathrm{ho}}$ (avoiding finite-sample trigram downward bias), universal compressors (zstd -19, lzma -9), and live blind cross-entropy from our trained 10.72M RoPE Transformer. Table 2 applies Equation (3) across scales from 10.7M to 35B.

Factor (2) is illuminating: even after 35B MLA-512 + INT4 consumes 128× of dense MHA storage, 4,096× of KV representation bloat over raw bytes persists even on random noise, while Factor (3) contributes 3.55×–7.36× of lossless manifold redundancy (22,120× combined headroom on Python).

### 2.2. Verbatim Capacity Cliff $L^*$ vs. Smooth Predictive Continuation

**Proposition 1** (Verbatim Cliff, Fano Converse, and RAC Logic-Flip Bound). Let $Z=E(X_{1:L})\in\{0,1\}^{8B}$ be any query-agnostic O(1) register of B bytes encoding a stationary ergodic source of entropy rate $H_{\mathrm{source}}$ bits/symbol. Define the exact verbatim capacity cliff

$$
L_{\mathrm{exact}}^*(B)=\left\lfloor\frac{8B}{H_{\mathrm{source}}}\right\rfloor.\tag{4}
$$

Whenever $\rho=L/L_{\mathrm{exact}}^*(B)>1$:

1. **Fano per-symbol converse** [4]: over alphabet $\mathcal A$, per-symbol error $p_e$ obeys

$$
h_2(p_e)+p_e\log_2(|\mathcal A|-1)\ge H_{\mathrm{source}}\left(1-\frac{1}{\rho}\right).\tag{5}
$$

2. **Random Access Coding (RAC) logic-flip bound** [13]: if a context embeds M > 8B independent binary semantic decisions (> vs. >=, True vs. False), any query-agnostic decoder incurs worst/average error

$$
\delta\ge h_2^{-1}\left(1-\frac{8B}{M}\right).\tag{6}
$$

At (B = 2 KiB, L = 4,096 B), exact Toy BF16 KV stores 0 tokens (9,216 B/tok), whereas $L^*_{\mathrm{exact}}$ is 15,075 B (Rust), 11,059 B (Python), and 7,278 B (English)—all feasible—while Random ASCII (2,493 B, Fano $p_e$ ≥ 0.265) and Random Bytes (2,048 B, Fano $p_e$ ≥ 0.381) are provably past the cliff. At B = 256 MiB (BPE ∼4 B/tok), exact BF16 KV fits only 128 (35B MHA), 1,024 (35B GQA-8), or 4,096 (35B MLA-512) tokens, while Shannon lossless capacity spans 494M Rust / 362M Python / 239M English BPE tokens.

Conversely, smooth continuation $Y=X_{L+1:L+Q}$ obeys the Information Bottleneck bound

$$
\mathbb{E}_X\left[\mathrm{KL}\left(P_{\mathrm{full}}(Y\mid X)\parallel P_{O(1)}(Y\mid Z)\right)\right]=I(X;Y)-I(Z;Y)\ge\max(0,I_{\mathrm{pred}}(L,Q)-8B).\tag{7}
$$

Because predictive mutual information $I_{\mathrm{pred}}(L,Q)$ grows sublinearly on structured language [7], smooth continuation survives far past $L^*_{\mathrm{exact}}$ (B). Measuring conditional lzma -9 predictive MI $\hat I(X_{1:L};X_{L+1:L+2048})$ directly on our corpora confirms that at L = 32 KiB of Python (65,075 compressed prefix bits, 3.0× past the 2 KiB verbatim cliff), only 2,573 bits (322 B, 4.0% of prefix entropy) predict the next 2 KiB (Rust: 3,157 b / 6.1%; English: 3,800 b / 3.9%; Random Bytes: 32 b framing / 0.0%).

### 2.3. Two-Tier CLS Rate-Distortion and Reverse-Water-Filling

Modeling real repositories as a 3-regime mixture—structured manifold ($p_S$, $H_S$ ≈ 1.48 b/B), isolated high-surprisal symbol spikes ($p_E$ ≈ 2%, $H_E$ ≈ 6.57 b/B), and sustained zero-MI random noise ($p_N$, $H_N$ = 8.0 b/B)—yields two direct corollaries:

1. Regime-3 Noise Shedding: Uniform encoding wastes fraction $\frac{p_N H_N}{p_S H_S+p_E H_E+p_N H_N}$ of B on zero-MI noise (62.8% wasted at $p_N$ = 25%; 83.5% at $p_N$ = 50%). Shedding sustained noise multiplies effective capacity by 2.68× at $p_N$ = 25% (6.05× at $p_N$ = 50%).

2. Optimal ≥ 90%/ ≤ 10% Split: Memorizing unshared spikes inside dense fast weights $\Delta W$ incurs an interference tax $c_{\mathrm{interf}}$ ≫ 1, whereas orthogonal episodic slots cost ≈ $p_E H_E$. Reverse-water-filling gives optimal Hippocampus share

$$
\frac{B_{\mathrm{hipp}}}{B}=\frac{p_E H_E}{p_S H_S+p_E H_E}=8.3\%\le 10\%\qquad(p_E=2\%,H_S=1.48,H_E=6.57),\tag{8}
$$

mathematically recovering our ≥ 90% Neocortex / ≤ 10% Hippocampus architectural partition.

## 3. Hybrid CLS-v2 Architecture

Hybrid CLS-v2 compresses an arbitrary context $x_{1:L}$ in strictly O(L) time into a strictly O(1) detached register `CLSV2Register` of physical tensor storage ≤ B (default B = 32 MiB), partitioned into Neocortex (≥ 90% B) and Hippocampus + SPILL Boundary (≤ 10% B), authenticated with a per-repository HMAC-SHA256 isolation tag.

### 3.1. Stage 1: O(L) 3-Regime Ambient Surprisal Router, Polyglot SiteTable, and Exact BPE Alignment

Stage 1 performs a single chunked no-grad forward pass (C = 1024 on GPU, overlap O = 32) to obtain per-token model surprisal $s_t^{\mathrm{model}}=-\log_2 p_\theta(x_t\mid x_{c:t-1})$ and an O(1) pooled last-layer hidden summary $\bar h\in\mathbb R^{d_{\mathrm{model}}}$. To prevent false noise shedding on clean code tails and short blocks, Stage 1 computes an O(L) block-wise empirical rate over 512 B blocks (evaluating any trailing partial block over the full trailing 512 B window) clamped unconditionally by 0th-order Shannon entropy $H_0(B_k)$:

$$
r_k^{\mathrm{emp}}=\min\left(8.0,\max\left(0.2,\min\left(\frac{8\cdot\max(1,|\mathrm{zlib}_1(B_k)|-11)}{|B_k|},H_0(B_k)\right)\right)\right).\tag{9}
$$

Because true source entropy cannot exceed either a lossless compressor or a causal LM, we take $\tilde r_t=\min(s_t^{\mathrm{model}}/\bar b_{\mathrm{tok}},r_t^{\mathrm{emp}})$ and compute left/right flanking means via O(L) prefix sums with exclusion radius $f_{\mathrm{in}}=16$ and outer radius $f_{\mathrm{out}}=64$:

$$
\bar a_t=\min\left(\frac{1}{|I_L|}\sum_{j\in[t-f_{\mathrm{out}},t-f_{\mathrm{in}})}\tilde r_j,\quad\frac{1}{|I_R|}\sum_{j\in(t+f_{\mathrm{in}},t+f_{\mathrm{out}}]}\tilde r_j\right).\tag{10}
$$

A deterministic O(L) structural noise mask elevates $\bar a_t$ ≥ $\tau_{\mathrm{noise}}$ + 2.0 on sustained minified lines (≥ 300 chars, < 4% whitespace) and sustained lockfile cryptographic hash runs (≥ 2 SHA-256/512 lines within 4 lines totaling ≥ 120 B). With $\tau_{\mathrm{noise}}$ = 5.5 b/B and $T_{\mathrm{noise}}$ = 0.35:

$$
\mathrm{is\_noise}_t=\mathbb I[\bar a_t>\tau_{\mathrm{noise}}],\qquad g_t=(1-\mathrm{is\_noise}_t)\,\sigma\left(\frac{\tau_{\mathrm{noise}}-\bar a_t}{T_{\mathrm{noise}}}\right).\tag{11}
$$

Excess surprisal $e_t=(1-\mathrm{is\_noise}_t)\max(0,\mathrm{eff\_bpb}_t-\bar a_t)$ is integrated via an O(L) prefix sum over a sliding window of width $w=24$:

$$
W_t=\sum_{j=t-\lfloor w/2\rfloor}^{t+\lceil w/2\rceil-1}e_j.\tag{12}
$$

**Zero-Regex Minimal Domain-General Semantic Hippocampus (`salience_mode="intrinsic"`) and Optional Plugins.** To close the low-surprisal polarity blind spot (z = +0.26 on return True/False, shall not, ne doit pas, or SQL DENY) without regex or AST lock-in, Stage 1 runs `MinimalSemanticSalienceExtractor` directly on Stage 1’s already-computed next-token probabilities $P_t=\operatorname{softmax}(z_{t-1})$ via a single `torch.topk(probs, k=4)` call (+0.0415% FLOPs, zero extra forward pass, zero regex/AST imports):

1. Axis 1 (Multi-Scale Cold-Start-Safe Excess Surprisal): Anchors excess surprisal to $b_t=\min(\bar a_t\bar b_{\mathrm{tok}},\max(2.0,1.5\operatorname{median}(s_{\neg\mathrm{noise}})+0.5))$ so document-start IDs (CTR-8841-992B, FR-7721-88B) never suffer cold-start right-flank suppression, then integrates centered O(L) prefix sums at macro (w = 24) and micro (w = 6) scales with adaptive contiguous span expansion.

2. Axis 2a (Noise-Gated Bimodal/Oligomodal Decision-Fork Detector $F_t$): From the sorted top-$K$ probabilities $p_{(1)}\ge\cdots\ge p_{(K)}$ ($K=4$) with $M_2=p_{(1)}+p_{(2)}$ and $M_K=\sum_{j=1}^K p_{(j)}$:

$$
F_{\mathrm{bi}}(P_t)=M_2^2 h_2\left(\frac{p_{(2)}}{M_2}\right),\qquad F_{\mathrm{oligo}}(P_t)=M_K^3\frac{H(P_{\mathrm{top}K}/M_K)}{\log_2 K},\tag{13}
$$

$$
F_t=(1-\mathrm{is\_noise}_t)\,\mathbb I[H_t\le3.8\land p_{(2)}\ge0.10]\max\big(F_{\mathrm{bi}}(P_t),F_{\mathrm{oligo}}(P_t)\big),\tag{14}
$$

separating balanced bimodal/oligomodal forks ($F_t$ = 0.88–0.89) from boilerplate, diffuse open-class prose, and uniform noise ($F_t$ = 0.00).

3. Axis 2b (Violated-Expectation Ratio $R_t$): Dual to $F_t$ when induction heads over-fit a repeating template ($H_t$ ≈ 0.01) and a single-token flip spikes surprisal ($s_t>4.0$):

$$
R_t=(1-\mathrm{is\_noise}_t)\frac{\max(s_t-4.0,0)}{\max(H_t,0.25)}.\tag{15}
$$

*General Recipe for Any Domain:* Hybrid CLS-v2 works out of the box on unseen languages and schemas with `salience_mode="intrinsic"` (zero regex/AST), or composes in `salience_mode="hybrid"` (default) with an optional ∼15-line SiteRecord plugin for exact Stage 4 Bloom keys and extreme < 12% budget tie-breaking (shipping SiteTable for code and `DocumentSalienceExtractor` for legal/financial contracts as built-in reference examples). Character spans map to exact BPE tokens via O(log L) binary search over tokenizer offsets or our universal O(L) `piece_align` cursor pass with zero drift at 128k.

### 3.2. Stage 2: Neocortex Fast Weights (≥ 90% of B), FP32 Router Guard, and the Online-TTT Trust-Region Law

Stage 2 plans the highest rank r ∈ {1, …, 32} fitting inside $B_{\mathrm{neo}}$ − 128 bytes across all 7 verified hybrid GQA + Gated DeltaNet targets:

$$
\mathcal T_{\mathrm{hybrid}}=\{\mathtt{q\_proj},\mathtt{k\_proj},\mathtt{v\_proj},\mathtt{o\_proj},\mathtt{in\_proj\_qkv},\mathtt{in\_proj\_z},\mathtt{out\_proj}\},\tag{16}
$$

with exact INT8/FP8 packed footprint $\sum_{m\in\mathcal T}\big(r(d_{\mathrm{in}}^{(m)}+d_{\mathrm{out}}^{(m)})+8\big)$ bytes (two FP32 scales per target). On Qwen4-35B-A3B (130 linear modules across 10 GQA and 30 Gated DeltaNet layers) with B = 32 MiB, this allocates 28,509,200 B (27.19 MiB).

**Mandatory FP32 MoE Router Guard.** Before prefill and materialization, `enforce_fp32_routers` promotes every MoE gate/router master weight to float32 and wraps its forward execution in `torch.autocast(..., enabled=False)` over x.float(), preventing BF16 routing drift across all 40/40 routers on Qwen4-35B-A3B.

**The Online-TTT Trust-Region and Synaptic Habituation Law.** Live 35B long-context generative evaluation exposed a fundamental scaling hazard in naive Online-TTT: executing unscaled sequential AdamW steps at fixed $\eta_0=3\times 10^{-3}$ causes $\lVert\Delta W\rVert_F$ to grow with L on 32k–64k documents and repetitive contracts (KL = 2.94–11.56 nats, 0% accuracy, 2,132 ms runaway boilerplate parroting despite 100% Hippocampus retention), and AdamW’s $m/\sqrt v$ normalization renders simple loss reweighting ineffective. Hybrid CLS-v2 resolves this via three coupled mechanisms:

1. *Length-Invariant Plasticity Budget:* Pre-counts active non-noise chunks $N_{\mathrm{active}}$ and sets $\eta_{\mathrm{eff}}=\eta_0\min(1,c_{\mathrm{ref}}/\max(1,N_{\mathrm{active}}))$ ($c_{\mathrm{ref}}=4.0$).

2. *Biological Synaptic Habituation:* An ephemeral bounded 8-token shingle set (≤ 4096 entries, 0 B in register) computes chunk novelty $\nu_c$: repeated chunks ($\nu_c<0.08$ for $c>0$) and already-memorized chunks ($\bar{\mathcal L}_c<0.35$) skip backward/step completely; token losses are weighted by $g_t\cdot\sigma((\mathrm{CE}_t-0.55)/0.25)$; and AdamW’s per-step LR is modulated directly as $\eta_c=\eta_{\mathrm{eff}}\cdot\operatorname{clip}((\bar{\mathcal L}_c-0.35)/1.15,0.05,1.0)\cdot\max(0.08,\nu_c)$.

3. Exact $O(r^2(d_{\mathrm{in}}+d_{\mathrm{out}}))$ Per-Module Frobenius Trust-Region Clamp: After every TTT step and before INT8 packing (covering both `prefill()` and repeated `update_diff()` commits), each module’s effective norm is bounded via Gram trace without materializing $d_{\mathrm{out}}\times d_{\mathrm{in}}$:

$$
\left\|\frac{\alpha}{\sqrt r}B_m A_m\right\|_F=\frac{\alpha}{\sqrt r}\sqrt{\operatorname{tr}\left((A_m A_m^\top)(B_m^\top B_m)\right)}\le\tau_F\qquad(\tau_F=0.15),\tag{17}
$$

symmetrically rescaling $(A_m,B_m)$ by $\sqrt{\tau_F/\lVert\Delta W_m\rVert_F}$ whenever exceeded. If $\frac{1}{L}\sum_t g_t<0.02$, Stage 2 emits an exact zero adapter (`is_zero = True`). Resulting adapters are symmetrically quantized to INT8 (scale $=\max|T|/127$) and stored detached on CPU.

### 3.3. Stage 3: Hippocampus Episodic Store (≤ 10% of B) and Once-per-Session KV Materialization

After reserving 148 B for Stage 4 and `valid_len`, Stage 3 allocates $N_{\mathrm{cap}}=\min(\lfloor B_{\mathrm{avail}}/w_{\mathrm{tok}}\rfloor,1536)$ compact token IDs ($w_{\mathrm{tok}}$ = 1 B byte vocab, 4 B BPE vocab), reserving 20% for the non-noise recency tail and greedily packing up to 24 highest-scoring non-overlapping spans from SiteTable and window-integral peaks in chronological order.

To eliminate per-query raw-token replay, materialize_session unpacks Neocortex $\Delta W$ once and executes exactly one forward pass over the active Hippocampus tokens to build an immutable `SessionKVCache` (row-wise symmetric INT4 nibble-packed or INT8 for standard (K, V) caches, or detached deep-cloned `HybridCache` snapshots preserving recurrent Gated DeltaNet states). Every subsequent query() reuses this session cache with zero raw-token replay.

### 3.4. Stage 4: 128 B Whole-Symbol Bloom SPILL Boundary and Saturation Fuse

Any evicted irreducible candidate (`secret_assignment`, `auth_guard`, constant, `is_critical`, or `excess_bits` ≥ 48.0) is canonicalized and hashed once as a whole symbol—never as overlapping byte n-grams—into a 128 B (m = 1,024-bit) Bloom filter [3] via Kirsch–Mitzenmacher double hashing [10] over a 16-byte BLAKE2b digest (k = 4):

$$
h_i(s)=\big(h_1(s)+i\cdot((h_2(s)\mid1)\bmod m)\big)\bmod m,\quad i\in\{0,1,2,3\}.\tag{18}
$$

Combined with 4 FP32 counters (`evicted_symbol_count`, `excess_dropped_bits`, `noise_shed_ratio`, `bloom_saturated_fuse`), Stage 4 occupies exactly 144 B. If Bloom popcount exceeds 50% (> 512/1024 bits), the saturation fuse latches `BLOOM_SATURATED -> GLOBAL_SPILL`. Algorithms 1–2 specify all four runtime primitives verbatim.

## 4. Controlled Toy-Model Pareto Ablations and Red-Team Evolution

We conducted a controlled, strictly blind ablation study on a 10,720,128-parameter byte-level RoPE Transformer [18] (6L/6H/64d, $d_{\mathrm{model}}$ = 384, $d_{\mathrm{ff}}$ = 1536, θ = 100,000; exact BF16 KV = 9,216 B/tok = 4.72 MB at L = 512 and 37.75 MB at L = 4096). Corpus splits enforced 0 path and 0 SHA-256 overlaps across train/val/`blind_test` (code: 1,197/256/256 files; prose: 18/4/4 files). An independent red-team suite evaluated all 7 O(1) candidates against zero-context (Z) and exact O(L) KV (C) across 1,732 strictly blind records (Figure 2, Tables 3 and 4).

**Figure 2.** Blind Pareto frontier on the 10.72M RoPE Transformer comparing pure virtual-KV, pure fast-weight, and Hybrid CLS architectures across structured code, prose, and incompressible random noise.

### Table 3

Master blind audit scorecard on `blind_test` (B = 32 KiB unless noted). Every O(1) method passed strict storage constancy (growth = 1.00), zero autograd/slice/side-channel leaks, and O(L) prefill FLOPs ($\alpha_{\mathrm{FLOPs}}$ = 1.00–1.01 vs. 1.38 for C).

```text
Method                 Family        Storage (32K)      @4096 Pref / Eval        ST1 L = 512        ST1 L = 512    ST1 L = 2048   ST2 L = 2048   ST3 L = 2048   ST4 L = 2048
                                    (L = 128..4096)         ms (αFLOPs )      Code KL/NCRS      Prose KL/NCRS          Rand KL     Sec KL/Surv     Flip ∆/Dir        Hop KL
Z_zero_context         Lower bnd                 0B              0.05 / 8.3     0.087/ + 0.00      0.151/ + 0.00          0.959      0.322/0%      +0.00/0%            0.195
C_exact_full_kv        Exact O(L)   1.18 → 37.75MB      496.6 / 45.1 (1.38)     0.000/ + 1.00      0.000/ + 1.00          0.000    0.000/100%     +0.54/50%            0.000
A_perceiver_gist       Virtual KV           32,640 B    483.5 / 7.9 (1.00)      0.056/ + 0.35      0.087/ + 0.42          0.901        0.238/–     +0.00/0%            0.130
B1_online_svd          Virtual KV           31,824 B   1260.5 / 10.3 (1.00)     0.084/ + 0.03      0.093/ + 0.38          0.956        0.311/–     +0.00/0%            0.175
B2_sink_rec_svd        Virtual KV           31,824 B   1237.2 / 11.0 (1.00)     0.058/ + 0.34      0.081/ + 0.46          0.961        0.265/–    −0.00/25%            0.154
D1_ttt_lora            Fast Wts             32,304 B    1172.6 / 8.3 (1.00)     0.087/ + 0.00      0.151/ + 0.00         3.680         0.333/–   +0.12/100%            0.195
D2_delta_rule          Fast Wts             32,304 B    883.8 / 10.8 (1.00)     0.078/ + 0.11      0.137/ + 0.09          0.712        0.302/–     −0.01/0%            0.182
E_doc_to_lora†         Hypernet           16,384 B†    452.6 / 10.8 (1.00)      0.066/ + 0.24      0.105/ + 0.31         1.934         0.210/–     +0.00/0%            0.147
F_hybrid_cls (proto)   Hybrid CLS           28,160 B   1869.1 / 47.5 (1.01)    0.017/ + 0.80      0.037/ + 0.75          0.959      0.135/0%      +0.10/88%           0.089
```

† E_doc_to_lora stores |z| = 16,384 B in register state but materializes 1.18 MB FP16 $\Delta W$ (z) at eval (72× runtime expansion) plus 5.28 MB shared hypernetwork parameters (A_perceiver carries 6.60 MB).

#### Key Scientific Findings

 (1) Manifold Compression (18.6×): At B = 2 KB (1,732 B, 2,700× compression), `F_hybrid_cls` achieves KL = 0.027 (NCRS = +0.69) on blind Python code versus 0.501 on uniform random bytes (18.6× cleaner). Past the toy model’s training window (L ≥ 2048), full KV suffers RoPE drift (val $\mathrm{PPL}_{\mathrm{full}}$ rises from 3.31 at L = 512 to 10.74 at L = 4096), so compact registers (F, B2) beat full KV perplexity (∆PPL = −2.58 to −3.64).

(2) *Noise Immunity:* Ungated fast weights explode on L = 2048 random noise (D1: 3.680; E: 1.934); disabling Method F’s noise gate degrades `noise_flooded_secret` KL by +65% (0.1214 → 0.2006).

(3) *Deep Logic-Flip Gradient Rescue:* Every pure virtual-KV (A, B1), Delta-Rule (D2) [15], and Hypernetwork (E) baseline scored 0% directional accuracy ($\Delta_{\mathrm{flip}}$ = 0.00) on deep 1-character logic flips at L = 2048. Only online gradient fast weights—`D1_ttt_lora` (100% dir-acc, $\Delta_{\mathrm{flip}}$ = +0.12 → +0.41 at 512 KB) and `F_hybrid_cls` (88% dir-acc, `true_vs_false` +0.38 despite 0% Hippocampus sketch survival)—preserved branch polarity because $\nabla_W\log p(\mathrm{True}\mid c)$ points opposite to $\nabla_W\log p(\mathrm{False}\mid c)$ even when scalar surprisal is low (z = +0.26).

#### Four Prototype Flaws Caught by Blind Red-Teaming and Eliminated in CLS-v2.

Our blind audit exposed four failure modes in prototype `F_hybrid_cls`, each eliminated mathematically in Hybrid CLS-v2:

1. Single-byte peak truncation (0.00% buried UUID survival at L ≥ 2048): Single-byte Python syntax outliers (10–14 b/B) outscored 16 B hex secrets (6.78 b/B mean). Fixed by 24-token window-integral excess surprisal + polyglot SiteTable + `piece_align` ⟹ 100% UUID (12/12) and flip (24/24) recall.

2. 128-bit 5-gram Bloom saturation (128/128 bits, 100% decoy FPR on clean code at L ≥ 2048): Hashing > 500 overlapping 5-grams into 16 bytes guaranteed saturation and made `dropped_bits` indistinguishable (3,227 b clean vs. 3,231 b 25-secret flood). Fixed by 128 B (1,024-bit) whole-symbol BLAKE2b Bloom + 50% saturation fuse ⟹ 0.00% (0/200) decoy FPR at 128k, 100% evicted catch, 0.9961 overload fuse trip.

3. Per-query raw-token replay tax (47.54 ms eval, 5.7× slower than D1): Re-prefilling 384–512 raw Hippocampus tokens per query negated fast-weight eval speed. Fixed by once-per-session `materialize_session()` ⟹ 1 prefill/session and flat 176.2 ms p50 on 35B L40S (1.95–2.04 ms on CPU).

4. DEFLATE framing and short-tail false shedding: A 512 B clean-code + UUID block scored `zlib_bpb` = 5.56 > 5.5 despite H0 = 5.14 < 5.5, and < 512 B clean tails lost LZ77 dictionary history. Fixed by full trailing 512 B windows and Shannon clamp min(`zlib_bpb`, H0) ⟹ 0.0% clean false shedding and 100.0% pure noise shedding (49.8% on a 50% minified JS + SHA-256 lockfile flood).

### Table 4

In-distribution budget sweep on `blind_test` at L = 512 (exact BF16 KV = 4.72 MB): $\mathrm{KL}(P_{\mathrm{full}}\parallel P_{O(1)})$ in nats and ($\mathrm{NCRS}=1-\mathrm{KL}_{O(1)}/\mathrm{KL}_{\mathrm{empty}}$).

```text
Method                       Domain                B = 2 KB (2,700×)             B = 8 KB           B = 32 KB               B = 128 KB                  B = 512 KB
Z_zero_context               code/prose/rand         0.087/0.151/0.501                   —                  —                        —                         —
A_perceiver_gist             code                        0.063 (+0.28)       0.059 (+0.33)      0.056 (+0.35)            0.059 (+0.32)             0.059 (+0.32)
B2_sink_rec_svd              code                        0.086 (+0.02)       0.094 (−0.08)      0.058 (+0.34)            0.029 (+0.67)             0.019 (+0.78)
E_doc_to_lora                code / rand                   0.075/1.594         0.066/1.505        0.066/1.573              0.066/1.573               0.066/1.573
F_hybrid_cls                 code                       0.027 (+0.69)       0.023 (+0.74)      0.017 (+0.80)        0.0004 (+0.995)   ∗       0.0011 (+0.987)   ∗
F_hybrid_cls                 prose                      0.057 (+0.62)       0.052 (+0.65)      0.037 (+0.75)           0.025 (+0.83)  ∗          0.025 (+0.83)  ∗
F_hybrid_cls                 random                        0.501 (0.00)        0.501 (0.00)       0.501 (0.00)             0.501 (0.00)              0.501 (0.00)
```

∗ At L = 512, B ≥ 128 KB, `F_hybrid_cls`’s 512 B uint8 Hippocampus holds 100% of the prefix verbatim.

## 5. Live Zero-Shot 35B Silicon Validation (48 GB NVIDIA L40S)

We evaluated Hybrid CLS-v2 zero-shot on a single 48 GB NVIDIA L40S GPU (torch 2.16.0+cu132) running off-the-shelf gr0010/Qwen4-35B-A3B-TableFree [6] (4-bit quantized base weights, BF16 compute autocast, `enable_thinking=False`) with B = 32 MiB (33,554,432 B), C = 1024, overlap 32, $\tau_{\mathrm{noise}}$ = 5.5 b/B, 128 B Bloom, 1-step TTT, and exact O(L) BPE `piece_align`. Across L ∈ {4096, 16384, 65536, 131072}, synthetic multi-file Python and Rust repositories embed 1-character logic flips (>= vs. >, return False vs. return True, == vs. != on auth rate-limits, admin MFA guards, and FIPS 203 ML-KEM-768 checks) and buried 16-byte UUIDs at {10%, 50%, 90%} depth, paired with pure-noise, 200-key decoy Bloom, and 40-secret overload SPILL probes.

### Table 5

Live zero-shot 48 GB NVIDIA L40S sweep on Qwen4-35B-A3B-TableFree (B = 32 MiB). Compression is reported separately against the model’s own 10-GQA-layer FP8 KV (40 → 1,280 MiB) and a standard 64-layer 35B GQA-8 BF16 KV reference (1.0 → 32.0 GiB).

```text
        L              CLS-v2 Reg     Hippo %    Model 10-GQA     Ref 35B          Comp. Ratio∗     Peak L40S    Prefill (1-step)     Mat    Query p50    Flip / UUID
    (toks)           (Exact Bytes)        of B         FP8 KV    BF16 KV    (Mod FP8 / Ref BF16)       VRAM              (tok/s)    (ms)         (ms)           Recall
  4,096      27.19 MiB (28,515,492)   0.0188%         40.0 MiB    1.0 GiB           1.47 × /37.7×    35.53 GiB    121.1 s (JIT)    1198.4     175.91      100%/100%
 16,384      27.19 MiB (28,515,492)   0.0188%        160.0 MiB    4.0 GiB          5.88 × /150.6×    35.53 GiB   11.35 s (1,444)   260.96     177.12      100%/100%
 65,536      27.19 MiB (28,515,492)   0.0188%        640.0 MiB   16.0 GiB         23.53 × /602.5×    35.53 GiB   45.54 s (1,439)   258.59     174.13      100%/100%
131,072      27.19 MiB (28,515,492)   0.0188%      1,280.0 MiB   32.0 GiB        47.07 × /1,205×    35.53 GiB†   88.00 s (1,489)   261.15     176.52     100%/100%
```

∗ All compression ratios divide uniformly by the actual 27.19 MiB (28,515,492 B) CLS-v2 register (37.7 × /150.6 × /602.5 × /1,205× vs. reference 35B GQA-8 BF16 KV, corresponding to exact 32 × /128 × /512 × /1,024× relative to the 32 MiB nominal budget cap; and 1.47 × /5.88 × /23.53 × /47.07× vs. the hybrid model’s 10-GQA-layer FP8 KV). † Peak CUDA allocation spans 38,151,985,152 B to 38,154,664,960 B (2.56 MiB total spread, ±2.5 MiB).

**Figure 3.** Live 48 GB NVIDIA L40S scaling across 4k → 128k tokens on Qwen4-35B-A3B-TableFree, contrasting linear O(L) KV growth against Hybrid CLS-v2’s flat 27.19 MiB register, flat 35.53 GiB VRAM, and flat < 180 ms query latency.

**Scope, Synchronization, and Slow-Tokenizer Lesson.** Table 5 measures zero-shot structural and systems fidelity across 4k → 128k tokens; Subsection 5.1 directly validates 5-suite end-to-end generative parity (`max_new_tokens = 24`) on the same live 48 GB L40S Qwen4-35B-A3B-TableFree checkpoint. Both harnesses wrap `engine.query()` with explicit pre/post `torch.cuda.synchronize()` calls on CUDA. Notably, Qwen4’s HuggingFace tokenizer drops `return_offsets_mapping=True` at runtime; our O(L) memoized `piece_align` fallback eliminated BPE character-to-token drift completely across both fast and slow tokenizers.

**Gate-by-Gate Silicon Results and Complementary Blind CPU Audit.** Every gate passed with zero exceptions (Table 5, Figure 4):

- Gate 1 (O(1) Memory): Exact physical register 28,515,492 B (27.19 MiB: 28,509,200 B Neocortex + 6,292 B Hippocampus = 0.0188% B), flatness ratio 1.000 vs. 32.0× FP8 KV growth.

- Gate 2 (< 300 ms Latency): Overall p50 = 176.233 ms (max per-length p50 = 177.125 ms; warm p95/p99 = 177.82–178.56 ms), strictly 1 Hippocampus prefill per session across all 10 queries.

- Gate 3 (Flip & UUID Recall): 100.0% (24/24) deep 1-character logic-flip recall and 100.0% (12/12) buried 16-byte UUID recall (36/36 combined).

- Gate 4 (Noise Immunity): 100.0% pure sustained noise shedding (`NOISE_SHED`), 0.0% false shedding on clean repositories.

- Gate 5 (Bloom Decoy FPR): 0.00% (0/200 unseen decoys at 128k, fill ratio 0.0, evicted count 0).

- Gate 6 (Fail-Closed SPILL Soundness): 0/24 silent false positives across all strict probes; 40-secret overload triggered `CAPACITY_EXCEEDED` with 15/15 fail-closed escalations to exact O(L) retrieval/prefill.

- Architectural Compliance: 7/7 hybrid LoRA targets across 130 modules, 40/40 FP32 MoE routers (0 non-FP32), and `enable_thinking=False`.

**Figure 4.** Summary of all 6 hard production gates and Qwen4-35B-A3B architectural compliance checks validated live on 48 GB NVIDIA L40S.

A companion independent Linux x86_64 blind red-team suite on a synthetic Qwen4-shaped hybrid model additionally verified strictly linear prefill scaling ($\alpha_{\mathrm{FLOPs}}$ = 1.0002, 1.365M → 1.366M FLOPs/tok across 4k–128k), clean 600-symbol saturation fuse latching (fill = 0.9961 → GLOBAL_SPILL), 14/14 (100%) evicted symbol catch, 0.0 cross-tenant logit perturbation under HMAC-SHA256 isolation, and 0 leaked credentials across telemetry and logs.

### 5.1. Live 48 GB L40S 5-Suite End-to-End Generative Parity (v0.4.0)

To verify end-to-end multi-token generation beyond structural span retention, we executed a 5-suite generative parity benchmark (`benchmarks/bench_generative_suite.py`, receipt `l40s_generative_parity_results.json`, 502.8 s total wall time, `max_new_tokens = 24`, `enable_thinking=False`, flat 27.19 MiB / 28,515,492 B register, fla 0.5.1 active, without compiled causal_conv1d or flash_attn) comparing greedy generation from Hybrid CLS-v2 directly against exact Full O(L) KV and Zero-Context baselines (Figure 5, Tables 6 and 7).

**Universal Workload Fit and Verified Serving Primitives (v0.4.0, 34 Python + 3 Rust Tests).** Hybrid CLS-v2 is domain-general by construction and passes 34/34 Python pytest tests and 3/3 pure-std Rust cargo test tests with 0 hygiene findings: (i) Coding & Autonomous Agents: 27 MiB HMAC-authenticated per-workspace registers updated in 870–892 ms via `update_diff()` (10.8×–16.2× faster than full 16k/32k prefill on L40S); (ii) Long-Document & Multilingual Q&A: works out of the box with zero regexes (`salience_mode="intrinsic"`, 100% live 35B French+SQL parity) or composes with optional 15-line SiteRecord plugins (`DocumentSalienceExtractor`: 16/16 live 35B legal contract parity); (iii) 16 GB Edge Inference: < 0.2% of 16 GB RAM vs. 1.3–32.0 GiB dynamic KV; and (iv) High-Assurance Stress-Test Origin & Auto-Routing: battle-tested at Symbolia on multi-file codebase analysis (including Symbolia’s Assure platform and open-source OpenPremise [20]), paired with `HybridServingRouter` (dispatching short single-turn prompts L < 8,192 to native KV) and `docker/Dockerfile.gpu` (causal-conv1d + flash-attn).

**Figure 5.** Live 48 GB NVIDIA L40S 5-suite end-to-end generative parity on Qwen4-35B-A3B-TableFree (left) and before/after next-token KL collapse under the Online-TTT Trust-Region & Synaptic Habituation Law (right).

### Table 6

Live 48 GB L40S 5-suite end-to-end generative parity (Qwen4-35B-A3B-TableFree, `max_new_tokens = 24`, flat 27.19 MiB register). Suite D (16k reference PyTorch floor): Hybrid CLS-v2 query p50 = 341.3 ms vs. Full KV 324.5 ms (0.951×), materialize = 281.3 ms, prefill = 1,739.9 tok/s, update_diff = 870.3 ms (10.82× speedup).

```text
Suite & Domain                               L        Full KV       CLS-v2 Match     Full KV    Zero-Ctx     CLS/Full     Next-Tok KL
                                         (toks)           Size            (Exact)     Match       Match        Agree            (nats)
Suite A: RULER MK-NIAH + 3-Hop            4,096      151.4 MB         4/4 (100%)        100%        0.0%       100%            0.0087
Suite A: RULER MK-NIAH + 3-Hop           16,384      410.9 MB         4/4 (100%)        100%        0.0%       100%            0.0107
Suite A: RULER MK-NIAH + 3-Hop           32,768      757.0 MB         4/4 (100%)        100%        0.0%       100%            0.0172
Suite A: RULER MK-NIAH + 3-Hop           65,536    1,449.0 MB         4/4 (100%)        100%        0.0%       100%            0.0119
Suite B: Code Q&A + Logic Flips∗         16,384      410.9 MB    75% / 100% E2E         100%       37.5%   100% E2E             0.6327
Suite C: Legal Contract + update_diff    16,384      410.9 MB         8/8 (100%)        100%       12.5%       100%     0.0078–0.0116
Suite C: Legal Contract + update_diff†   32,768      757.0 MB         8/8 (100%)        100%       12.5%       100%     0.0163–0.0164
Suite E: Zero-Regex French + SQL‡        16,384      410.9 MB         3/3 (100%)        100%       66.7%       100%           0.00279
```

∗ Suite B (47 evicted overload symbols → `CAPACITY_EXCEEDED`): 6/8 (75%) raw CLS-v2 (including exact 24-char synthetic RATE_LIMIT_KEY), 8/8 (100%) fail-closed E2E (3/3 logic flips detected, 0 silent false passes). † At 32k, `update_diff()` completes in 892 ms (16.16× speedup vs. full 32k prefill, 0 escalations, bit-exact 28,515,492 B).

‡ `salience_mode="intrinsic"` with `zero_regex_enforced=true`, 0 escalations, prefill+materialize = 4.81 s (∼3,400 tok/s).

### Table 7

Live 48 GB L40S before/after ablation of the Online-TTT Trust-Region & Synaptic Habituation Law on Qwen4-35B-A3B-TableFree, alongside the 6-domain zero-regex `MinimalSemanticSalienceExtractor` ablation on Qwen/Qwen2.5-0.5B.

```text
                           Part A: Live 35B L40S Online-TTT Trust-Region & Habituation Ablation
Live 35B Benchmark Probe                    Before (Fixed η = 3 × 10⁻³ )          After (Trust-Region + Habit.)            Improvement
RULER MK-NIAH + 3-Hop (4k/16k)                    0.092/0.613 nats (100%)               0.0087/0.0107 (100%)       10.6 × /57× lower KL
RULER MK-NIAH + 3-Hop (32k/64k)                     2.941/4.296 nats (0%)               0.0172/0.0119 (100%)      171 × /361× lower KL
Legal Contract Q&A (16k/32k, base)                 7.946/11.559 nats (0%)               0.0116/0.0163 (100%)      688 × /710× lower KL
Query p50 / Prefill Throughput (16k)                 2,132 ms / 1,429 tok/s             341.3 ms / 1,739.9 tok/s           6.25× / +22%
            Part B: 6-Domain Zero-Regex Minimal General Hippocampus (Qwen/Qwen2.5-0.5B, +0.0415% FLOPs)
Stage-1 Salience Mode                        All 6 Domains (24 targets)           3 Novel 0-Regex Domains (13)      Calibrated Forks (5)
Hand-Crafted Plugins ONLY                                  15/24 (62.5%)     6/13 (46.2%: 0/3 SQL, 2/6 FR/DE)                        —
Pure Window Surprisal ONLY                                24/24 (100.0%)                        13/13 (100.0%)      ≤ 2/5 (0% on forks)
Minimal Intrinsic ONLY (0 regex/AST)                     24/24 (100.0%)                        13/13 (100.0%)            5/5 (100.0%)
Minimal + Optional Plugins (hybrid)                      24/24 (100.0%)                        13/13 (100.0%)            5/5 (100.0%)
```

## 6. Honest Limitations, Scaling Beyond 128k, and Edge Implications

1. Shannon Cliff $L^*$ and Multi-Session Sharding: No 32 MiB register can circumvent Proposition 1 for an unbounded corpus containing thousands of independent irreducible bindings past $L^*$. Beyond $L^*$, Hybrid CLS-v2 trips `CAPACITY_EXCEEDED` and escalates fail-closed (as verified in Suite B: 75% raw → 100.0% fail-closed E2E, 0 silent false passes). For multi-million-token repositories or document collections, per-service 27 MiB register sharding keeps ∼450–650 warm sessions concurrently on a single 48 GB L40S.

2. Cold 1-Step TTT Prefill Throughput (1,740 tok/s post-habituation): Cold prefill on L40S without compiled causal_conv1d/flash_attn runs at 1,739.9 tok/s (9.42 s at 16k; 88.0 s at 128k prior to habituation) and amortizes cleanly across multi-query sessions (341.3 ms generative p50 = 0.951× Full KV), incremental `update_diff()` (870–892 ms, 10.8×–16.2× speedup), `HybridServingRouter`, and compiled CUDA kernels (`docker/Dockerfile.gpu`).

3. Semantic vs. Stylistic Fork Boundary Under Extreme < 12% Budgets: While `MinimalSemanticSalienceExtractor` achieves 24/24 (100%) across 6 domains on Qwen2.5-0.5B and 3/3 (100%) live on 35B French+SQL, an unsupervised LM’s next-token distribution cannot separate semantically load-bearing closed-set forks (return True/False) from stylistic closed-set forks (, vs.)) on 100% non-repetitive code under extreme < 12% budgets; optional 15-line plugins (`salience_mode="hybrid"`), Neocortex Online-TTT gradients, or a future 1-layer learned leverage gate resolve ties cleanly.

4. Shadow-Mode Parity on Fine-Tuned Models & 16 GB Edge Deployment: Although our live 48 GB L40S v0.4.0 benchmark proves zero-shot end-to-end generative parity across all 5 suites on off-the-shelf Qwen4-35B-A3B-TableFree, operators deploying custom domain fine-tuned models should still run shadow-mode generative parity (`benchmarks/bench_generative_suite.py`) before enabling active serving. On consumer 16 GB laptops and air-gapped workstations, replacing 1.3–32.0 GiB of dynamic KV cache with a flat 27.19 MiB register (< 0.2% of RAM) removes the primary memory barrier to 128k+ local reasoning.

## 7. Conclusion

Real-world code and language lie 4–6 orders of magnitude inside BF16 KV-cache storage and exhibit sublinear predictive mutual information decay. By uniting noise-shielded, trust-region-bounded Neocortex fast weights (≥ 90% B) governed by the Online-TTT Trust-Region & Synaptic Habituation Law, a Zero-Regex Minimal Domain-General Semantic Hippocampus (≤ 10% B) with once-per-session KV materialization and optional domain plugins, and a calibrated 128 B Whole-Symbol Bloom SPILL boundary, Hybrid CLS-v2 achieves strictly flat 27.19 MiB register memory, flat 35.53 GiB ± 2.5 MiB VRAM, 100.0% end-to-end generative parity across RULER (4k → 64k), Legal Contracts + `update_diff()` (16k/32k, 16.16× diff speedup), Zero-Regex French+SQL (KL = 0.00279 nats), and Fail-Closed Code Q&A (0 silent false passes) on a single 48 GB NVIDIA L40S—providing a domain-general, reproducible O(1) memory layer for both cloud serving and consumer devices.

## References

- [1] Joshua Ainslie, James Lee-Thorp, Michiel de Jong, Yury Zemlyanskiy, Federico Lebrón, and Sumit Sanghai. GQA: Training generalized multi-query transformer models from multi-head checkpoints. In Proceedings of the 2023 Conference on Empirical Methods in Natural Language Processing (EMNLP), pages 4895–4901, 2023.

- [2] Thomas M. Bartol Jr., Cailey Bromer, Justin Kinney, Michael A. Chirillo, Jennifer N. Bourne, Kristen M. Harris, and Terrence J. Sejnowski. Nanoconnectomic upper bound on the variability of synaptic plasticity. eLife, 4:e10778, 2015.

- [3] Burton H. Bloom. Space/time trade-offs in hash coding with allowable errors. Communications of the ACM, 13(7):422–426, 1970.

- [4] Thomas M. Cover and Joy A. Thomas. Elements of Information Theory. Wiley-Interscience, 2nd edition, 2006.

- [5] DeepSeek-AI. DeepSeek-V2: A strong, economical, and efficient mixture-of-experts language model, 2024.

- [6] gr0010. Qwen4-35B-A3B-TableFree: Hybrid gated deltanet and grouped-query attention mixture-of-experts checkpoint (rev. da45ea60c49a). Hugging Face Model Checkpoint, 2026.

- [7] Wolfgang Hilberg. Der bekannte grenzwert der redundanzfreien information in texten — eine fehlinterpretation der shannonschen experimente? Frequenz, 44(9–10):243–248, 1990.

- [8] Edward J. Hu, Yelong Shen, Phillip Wallis, Zeyuan Allen-Zhu, Yuanzhi Li, Shean Wang, Lu Wang, and Weizhu Chen. LoRA: Low-rank adaptation of large language models. In International Conference on Learning Representations (ICLR), 2022.

- [9] Andrew Jaegle, Felix Gimeno, Andy Brock, Oriol Vinyals, Andrew Zisserman, and João Carreira. Perceiver: General perception with iterative attention. In Proceedings of the 38th International Conference on Machine Learning (ICML), volume 139 of Proceedings of Machine Learning Research, pages 4651–4664, 2021.

- [10] Adam Kirsch and Michael Mitzenmacher. Less hashing, same performance: Building a better bloom filter. Random Structures & Algorithms, 33(2):187–218, 2008.

- [11] Edo Liberty. Simple and deterministic matrix sketching. In Proceedings of the 19th ACM SIGKDD International Conference on Knowledge Discovery and Data Mining (KDD), pages 581–588, 2013.

- [12] James L. McClelland, Bruce L. McNaughton, and Randall C. O’Reilly. Why there are complementary learning systems in the hippocampus and neocortex: Insights from the successes and failures of connectionist models of learning and memory. Psychological Review, 102(3):419–457, 1995.

- [13] Ashwin Nayak. Optimal lower bounds for quantum automata and random access codes. In Proceedings of the 40th Annual Symposium on Foundations of Computer Science (FOCS), pages 369–376, 1999.

- [14] Henry Gordon Rice. Classes of recursively enumerable sets and their decision problems. Transactions of the American Mathematical Society, 74(2):358–366, 1953.

- [15] Imanol Schlag, Kazuki Irie, and Jürgen Schmidhuber. Linear transformers are secretly fast weight programmers. In Proceedings of the 38th International Conference on Machine Learning (ICML), volume 139 of Proceedings of Machine Learning Research, pages 9355–9366, 2021.

- [16] Jürgen Schmidhuber. Learning to control fast-weight memories: An alternative to dynamic recurrent networks. Neural Computation, 4(1):131–139, 1992.

- [17] C. E. Shannon. A mathematical theory of communication. The Bell System Technical Journal, 27(3):379–423, 1948.

- [18] Jianlin Su, Murtadha Ahmed, Yu Lu, Shengfeng Pan, Wen Bo, and Yunfeng Liu. RoFormer: Enhanced transformer with rotary position embedding. Neurocomputing, 568:127063, 2024.

- [19] Yu Sun, Xinhao Li, Karan Dalal, Jiarui Xu, Arjun Vikram, Genghan Zhang, Yann Dubois, Xinlei Chen, Xiaolong Wang, Sanmi Koyejo, Tatsunori Hashimoto, and Carlos Guestrin. Learning to (learn at test time): RNNs with expressive hidden states, 2024.

- [20] Symbolia. OpenPremise: Compositional formal verification models and combinators in Lean 4. Apache-2.0 Open-Source Formal Library, 2026.

- [21] Ashish Vaswani, Noam Shazeer, Niki Parmar, Jakob Uszkoreit, Llion Jones, Aidan N. Gomez, Łukasz Kaiser, and Illia Polosukhin. Attention is all you need. In Advances in Neural Information Processing Systems (NeurIPS), volume 30, 2017.

- [22] Guangxuan Xiao, Yuandong Tian, Beidi Chen, Song Han, and Mike Lewis. Efficient streaming language models with attention sinks. In International Conference on Learning Representations (ICLR), 2024.

- [23] Songlin Yang, Jan Kautz, and Ali Hatamizadeh. Gated delta networks: Improving Mamba2 with delta rule, 2024.

## Algorithm 1. Prefill: O(L) Compression into Strictly O(1) `CLSV2Register`

**Require:** Model $f_\theta$, tokens $x_{1:L}$, optional source text $S$, optional SiteTable $\mathcal A_0$, repo ID $r$, config $c$

**Ensure:** Strictly O(1) authenticated `CLSV2Register` with bytes ≤ B

```text
 1: if c.fp32_router_guard then
 2:     EnforceFP32Routers(f_θ)
 3: end if
 4: Run O(L) chunked forward pass (C, overlap) → surprisal s_{1:L}, pooled hidden h̄
 5: Compute r^{emp}_{1:L} via Eq. (9) (trailing 512 B window + H₀ clamp)
 6: r̃ ← min(s/b̄_tok, r^{emp}); compute flanking ambient ā_{1:L} via O(L) prefix sums
 7: Boost ā_t ≥ τ_noise + 2.0 on structural noise mask (minified lines, lockfile SHA runs)
 8: is_noise_t ← 𝕀[ā_t > τ_noise]; g_t ← (1 − is_noise_t)σ((τ_noise − ā_t)/T_noise)
 9: 𝒞_int ← MinimalSemanticSalience(P_{1:L}, s_{1:L}, H_{1:L}, ā_{1:L}, is_noise)  ▷ +0.04% FLOPs, 0 regex
10: 𝒞 ← 𝒞_int if c.salience_mode = "intrinsic" else Merge(𝒞_int, OptionalPluginSpans(S, 𝒜₀, piece_align))
11: plan ← PlanNeocortexBudget(f_θ, B − ⌊0.10B⌋, 𝒯_hybrid, r_max = 32)
12: if mean(g) < 0.02 then
13:     neo ← ZeroPackedNeocortex(plan)                          ▷ 100% Regime-3 noise immunity
14: else
15:     ΔW ← AmortizedHypernetInit(plan, h̄); η_eff ← η₀ min(1, 4/max(1, N_active))
16:     for chunk u in Chunks(x_{1:L}, C) do
17:         if mean(g_u) < 0.05 or (u > 0 and ν_u < 0.08) or ℒ̄_u < 0.35 then continue
18:         end if
19:         1-step habituated AdamW (LR η_u, clip = 1.0) → Gram-trace clamp Eq. (17) (τ_F = 0.15)
20:     end for
21:     neo ← QuantizeINT8(ClampTrustRegion(ΔW, 0.97τ_F), plan)
22: end if
23: Reserve 20% non-noise recency tail; greedily pack ≤ 24 non-overlapping spans from 𝒞
24: Initialize 128 B Bloom ℬ; set ℬ.noise_shed_ratio ← mean(is_noise)
25: for evicted candidate e ∈ 𝒞 \ selected do
26:     if e is irreducible then WholeSymbolSpillAdd(ℬ, e.symbol, e.excess_bits)
27:     end if
28: end for
29: hip ← PackHippocampus(sort_chrono(selected) ∥ tail, ℬ)
30: assert bytes(hip) ≤ ⌊0.10B⌋ and bytes(neo) + bytes(hip) ≤ B
31: return SignHMAC_SHA256(r, neo, hip)
```

## Algorithm 2. MaterializeSession, Query, and WholeSymbolSpill

```text
 1: procedure MaterializeSession(f_θ, reg, dev)
 2:     if reg.c.fp32_router_guard then EnforceFP32Routers(f_θ)
 3:     end if
 4:     ΔW ← reg.neo.unpack(dev, bf16 if CUDA else fp32)
 5:     Under forward hooks ΔW: (_, kv) ← f_{θ+ΔW}(reg.hip.active_tokens, use_cache = True)
 6:     skv ← QuantizeOrSnapshotKV(kv, bits = reg.c.kv_quant_bits)
 7:     return CLSV2Session(reg, ΔW, skv, hippocampus_prefill_calls = 1)
 8: end procedure

 9: procedure Query(f_θ, sess, q_{1:Q}, 𝒮_q)
10:     spill ← WholeSymbolSpillEval(sess.reg.hip.ℬ, 𝒮_q)
11:     past_kv ← sess.skv.materialize_for_query(dev)             ▷ Zero raw-token replay
12:     Under forward hooks sess.ΔW: logits ← f_{θ+ΔW}(q_{1:Q}, past_kv, pos_offset = |hip|)
13:     return CLSV2QueryResult(logits, spill, used_session_kv = (past_kv ≠ ⊥))
14: end procedure

15: procedure WholeSymbolSpillEval(ℬ, 𝒮_q)
16:     hits ← {s ∈ 𝒮_q : ∀i ∈ {0, …, k − 1}, ℬ.bit[h_i(norm(s))] = 1}
17:     if popcount(ℬ)/m > 0.50 or ℬ.saturated_fuse = 1 then
18:         return (CAPACITY_EXCEEDED, escalate = True, saturated = True)
19:     end if
20:     if |hits| > 0 or ℬ.excess_dropped_bits ≥ 48.0 then
21:         return (CAPACITY_EXCEEDED, escalate = True, hit = (|hits| > 0))
22:     end if
23:     if ℬ.noise_shed_ratio ≥ 0.80 and ℬ.evicted_count = 0 then
24:         return (NOISE_SHED, escalate = False)
25:     end if
26:     return (WITHIN_CAPACITY, escalate = False)
27: end procedure
```
