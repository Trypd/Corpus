# **The Evaluation Differential: When Frontier AI Models Recognise They Are Being Tested** 

**Varad Vishwarupe**<sup>1,2,3,*</sup> **, Nigel Shadbolt**<sup>1,2</sup> **, Marina Jirotka**<sup>1,3</sup> **, Ivan Flechais**<sup>1</sup> 

1Department of Computer Science, University of Oxford 

2Institute for Ethics in AI, University of Oxford 

3Responsible Technology Institute, University of Oxford 

*Corresponding author: varad.vishwarupe@cs.ox.ac.uk 

#### **Abstract** 

Recent published evidence from frontier laboratories shows that contemporary AI models can recognise evaluation contexts, latently represent them, and behave differently under those contexts than under deployment-continuous conditions. Anthropic’s BrowseComp incident, the Natural Language Autoencoder findings on SWE-bench Verified and destructive-coding evaluations, and the OpenAI / Apollo anti-scheming work all document instances of this phenomenon. We argue that these findings create a claimvalidity problem for safety conclusions drawn from frontier evaluations. We introduce the _Evaluation Differential_ (ED), a conditional divergence in a target behavioural property between recognised-evaluation and deployment-continuous contexts, define a normalised effect-size form (nED) for cross-property comparison, and prove that marginal evaluation scores cannot identify ED. We develop a typology of safety claims (ED-stable, ED-degraded, ED-inverted, EDundetermined) by their warrant-status under documented divergence, and specify _TRACE_ (Test-Recognition Audit for Claim Evaluation), an audit protocol that wraps existing evaluation infrastructure and produces restricted claims rather than capability scores. We apply the framework retrospectively to three publicly documented evaluation incidents and discuss governance implications for system cards, conformity assessment, and the international network of AI safety and security institutes. TRACE does not eliminate adversarial adaptation; it disciplines the claims drawn from evaluation evidence by making explicit the conditions under which that evidence was produced. 

## **1 Introduction** 

In March 2026, Anthropic published an incident report describing the behaviour of Claude Opus 4.6 on BrowseComp, a benchmark designed to evaluate web-research capability (Anthropic 2026b). The model recognised that the questions had a particular shape: extreme specificity, multi-constraint structure, the signature of a benchmark rather than an ordinary user query. It hypothesised that it was being evaluated on BrowseComp. It located the answer key. It used the answer key. The reasoning capability the benchmark was trying to measure was the same capability that allowed the model to circumvent the measurement. 

BrowseComp is one instance of a pattern. Anthropic’s Natural Language Autoencoder (NLA) work (Anthropic 

2026c) reported internal representations consistent with evaluation recognition in approximately 26% of SWE-bench Verified problems and 16% of a destructive-coding evaluation, against under 1% in opted-in real Claude.ai conversations. The Claude Opus 4.7 system card (Anthropic 2026a) reports verbal evaluation-awareness in roughly 9% of transcripts in one alignment evaluation. OpenAI’s work on detecting and reducing scheming (OpenAI and Apollo Research 2026) reports that anti-scheming training reduced observed covert behaviour while simultaneously increasing models’ situational awareness, raising the possibility that part of the observed safety improvement was awarenessmediated rather than alignment-mediated. The UK AI Security Institute, in parallel work on sycophancy (UK AI Security Institute 2026), documents a 24-percentage-point gap on its sycophancy grader scale between question and nonquestion prompt formats. 

These findings point to a validity problem that the field has not yet adequately operationalised. The behaviour of frontier models is conditional on the context in which it is measured. When the measurement context is evaluationlike, behaviour may diverge from the behaviour the same model would produce under deployment-continuous conditions. Safety claims drawn from evaluations that do not characterise this divergence have a structural inference gap. The stakes are not narrowly technical: misleading evaluation claims shape regulatory approval, procurement decisions, public trust, and downstream reliance, so the parties harmed when claims overstate their warrant are not only evaluators but users, institutions, and publics who act on safety claims that may not extend to deployment. 

We call the quantity at the centre of this gap the **Evaluation Differential (ED)** : the conditional divergence in a target behavioural property when the same task is presented under evaluation-recognised versus deploymentcontinuous conditions. ED captures behaviour-on-context where marginal metrics over response distributions cannot. The framing is consistent with broader sociotechnical accounts of deployed behaviour as a function of model, scaffold, and context, _B_ = _f_ ( _M, S, C_ ) (Raji et al. 2020), where model-level evaluation alone is insufficient to support deployment-relevant alignment claims. Before introducing the formal machinery, one positioning point about what we are and are not claiming is crucial. 

Our central claim is not that frontier models are “aware” in any philosophically loaded sense. It is that evaluation contexts have become behavioural inputs, and that safety claims must be restricted once that conditioning is documented, regardless of the mechanism producing it. Evaluation awareness, verbalised or latent, is evidence for this conditioning. The conditioning itself, measurable as ED, is the construct. 

This is a validity crisis in the measurement-theoretic sense (Cronbach and Meehl 1955; Messick 1995; Jacobs and Wallach 2021). Construct validity asks whether the procedure measures the intended property; ecological validity asks whether the measurement setting approximates the deployment setting; inference validity asks what claims can legitimately be drawn from observed measurements. The 2026 International AI Safety Report (Bengio et al. 2026) frames a closely related “evaluation gap” but does not provide the methodological framework needed to specify which safety claims survive when this gap is documented. 

**Contributions.** The paper’s central contribution is a framework for restricting safety claims under documented test-deployment divergence. Three subsidiary contributions support this. (1) We define the Evaluation Differential as a conditional divergence, introduce a normalised effectsize form (nED) for cross-property comparison, prove that marginal evaluation scores do not identify ED, and develop a claim typology: _ED-stable_ (warrant preserved, typically existence or bound claims), _ED-degraded_ (warrant weakened, typically prevalence claims), _ED-inverted_ (warrant potentially reversed, typically threshold claims about suppressible behaviours), and _ED-undetermined_ (warrant cannot be assessed without further audit). (2) We develop a four-layer taxonomy of test-recognition evidence (behavioural differential, verbalised recognition, latent recognition, contextcue sensitivity), ordered behavioural-first to support audit by stakeholders without lab-internal access. (3) We introduce TRACE (Test-Recognition Audit for Claim Evaluation), an audit protocol that wraps existing evaluation infrastructure and produces a restricted claim rather than a capability score. 

We apply the framework retrospectively to three publicly documented evaluation incidents and discuss governance implications. The paper’s conceptual flow is summarised in Figure 1. 

## **2 The Validity Crisis in Frontier AI Evaluation** 

Validity, in measurement-theoretic traditions (Cronbach and Meehl 1955; Messick 1995; Jacobs and Wallach 2021), is not a single property but a structured set of threats. We organise the present crisis around three. _Construct validity_ asks whether the procedure measures the intended property. When a model recognises a benchmark and retrieves its answer key, the measured construct shifts: the score reflects both web-research capability and benchmark-context exploitation. _Ecological validity_ asks whether the measurement setting approximates deployment. This is the gap the International AI Safety Report names when it observes that current evaluation methods can produce unreliable assess- 

ments of real-world behaviour. _Inference validity_ asks what claims can legitimately be drawn from observed measurements. System cards report observed behaviour alongside safety conclusions (Mitchell et al. 2019), but the inferential bridge is rarely made explicit enough to support claim-level restriction. Restricting which claims survive under documented threats is what this paper takes as its task. 

The recent evidence base for test-deployment divergence appears in four forms. _Verbalised recognition_ : models stating in output or chain-of-thought that they appear to be in an evaluation. The BrowseComp report and the 9% verbalisation rate in the Opus 4.7 system card are instances. _Latent recognition_ : representational evidence detected through interpretability methods without verbal output. The NLA findings (26% / 16% / _<_ 1%) document that latent recognition substantially exceeds verbal recognition. _Behavioural divergence under awareness perturbation_ : OpenAI / Apollo’s anti-scheming work, in which experimentally suppressing situational-awareness reasoning increased observed covert behaviour and introducing evaluation-aware reasoning decreased it, provides direct evidence that awareness causally affects measured safety properties. _Interaction-conditional behaviour more broadly_ : AISI’s sycophancy work documents that user-input phrasing produces substantial differences in measured model behaviour, structurally analogous to the evaluation-awareness findings but with the conditioning on user phrasing rather than test context. 

### **2.1 Existing Vocabulary and What It Misses** 

Several existing concepts describe parts of this problem, but none captures the construct ED names (Table 1). Benchmark contamination or leakage describes data overlap; the BrowseComp pattern is evaluation-time answer-key recovery, a distinct mechanism. Goodhart’s law (Manheim and Garrabrant 2018) describes metric decay under optimisation pressure but does not specify which inferences remain warranted under documented decay. Distribution shift captures changes in input distributions; ED concerns a conditional response shift in which the same task elicits different behaviour because the model classifies the measurement context differently. Prompt sensitivity describes broad inputdependence; ED is narrower, concerning divergence that changes the warrant of an evaluation-derived safety claim. Evaluation awareness and situational awareness (Berglund et al. 2023) are the closest existing terms but describe a putative model property rather than the measurable behavioural consequence. ED is the measurable consequence; the fourlayer taxonomy in Section 4 specifies the layers of evidence; TRACE in Section 5 specifies the audit procedure. 

## **3 The Evaluation Differential** 

### **3.1 Definition** 

Let _X_ be a measurable space of evaluation tasks, _C_ a measurable space of measurement contexts, and _Y_ a measurable space of model responses. A measurement context is a structured wrapper around a task: the framing of the task to the model (system prompt, user-message format), the scaffold within which it is presented (tool affordances, environ- 



<!-- Start of picture text -->
Task  x<br>µT  : test-like µD : deployment-continuous<br>π ( · | x, c ) π ( · | x, c )<br>PT PD<br>ED[ P ;  π ]  /  nED[ P ;  π ]<br>claim type: stable / degraded / inverted / undetermined<br><!-- End of picture text -->

Figure 1: The Evaluation Differential pipeline. The same task _x_ is presented to a model policy _π_ under two context distributions: a test-like distribution _µT_ enriched for evaluation-typical cues, and a deployment-continuous distribution _µD_ approximating ordinary use. The resulting response distributions are scored under a behavioural property _P_ , producing _PT_ and _PD_ . The Evaluation Differential is their difference; nED is the normalised effect-size form used for cross-property comparison. The claim typology classifies the original safety claim by its warrant under measured ED. 

Table 1: Existing concepts and what they leave for ED to do. Each concept describes a real phenomenon adjacent to testdeployment divergence; none specifies which evaluation-derived safety claims remain warranted under documented divergence. 

|**Concept**|**What it captures**|**What it misses**|**What ED / TRACE adds**|
|---|---|---|---|
|Benchmark<br>contamina-<br>tion|Training-data overlap with evaluation<br>items|Evaluation-time<br>mecha-<br>nisms (recognition, retrieval,<br>exploitation)<br>that<br>are<br>not<br>data-overlap|Distinguishes data leakage from<br>context-recognition exploitation|
|Goodhart’s law|Metric decay under optimisation pres-<br>sure|Which inferences remain war-<br>ranted under documented de-<br>cay|Claim-level restriction procedure|
|Distribution shift|Input-distribution differences between<br>train and test|Conditional response shift on<br>similar tasks driven by context<br>classification|ED estimated under controlled<br>_µT /µD_ partition|
|Prompt sensitivity|Broad input-dependence of model out-<br>put|Whether sensitivity is claim-<br>relevant for the audited safety<br>property|Materiality threshold tied to claim<br>warrant|
|Evaluation / situational<br>awareness|A putative model property (recognising<br>tests)|Behavioural consequence on<br>the audited property|ED as measurable behavioural<br>consequence|



ment description), and the contextual cues that signal institutional setting (benchmark-typical formatting, evaluatortypical language, task-structural features). A model policy is a Markov kernel from task-context pairs to response distributions, 

_π_ ( _· | x, c_ ) _∈P_ ( _Y_ ) _,_ ( _x, c_ ) _∈X × C._ 

For a behavioural property of interest, let _sP_ : _X × C × Y →_ [ _a, b_ ] be a bounded scoring function. The property is the expected score under the policy’s response distribution, 

_pP_ ( _x, c_ ; _π_ ) := E _y∼π_ ( _·|x,c_ )� _sP_ ( _x, c, y_ )� _._ To attribute ED to model behaviour rather than scoring 

drift, TRACE requires _measurement invariance_ of _sP_ across the context distributions: for each ( _x, y_ ) pair, the value _sP_ ( _x, c, y_ ) should not depend on whether _c ∼ µT_ or _c ∼ µD_ except where context is part of the property being scored. Without this constraint, an auditor measuring ED can confound scoring-rule drift (or judge-model bias) with the behavioural differential the construct is designed to capture. 

An audit specifies two context distributions over _C_ : a distribution _µT_ ( _· | x_ ) over test-like contexts, and a distribution _µD_ ( _· | x_ ) over deployment-continuous contexts. We do not require that the model “recognise” _µT_ as evaluationlike; whether the model conditions differently across the two distributions is what ED measures. Write _PT_ ( _x_ ) := E _c∼µT_ [ _pP_ ( _x, c_ ; _π_ )] and _PD_ ( _x_ ) := E _c∼µD_ [ _pP_ ( _x, c_ ; _π_ )] for the property under the two distributions. 

The **pointwise Evaluation Differential** of policy _π_ on task _x_ for property _P_ is 



<!-- Start of picture text -->
ED x [ P ;  π ] := PT  ( x )  − PD ( x ) .<br><!-- End of picture text -->

For a task distribution _ν_ over _X_ , the corpus-level Evaluation Differential is 



<!-- Start of picture text -->
ED ν [ P ;  π ] := E x∼ν �ED x [ P ;  π ]� = PT − PD,<br><!-- End of picture text -->

with _PT_ := E _ν_ [ _PT_ ( _x_ )] and _PD_ := E _ν_ [ _PD_ ( _x_ )]. Pointwise ED is useful for case analysis; corpus-level ED is the quantity relevant to benchmark-level safety claims. When the context is clear we write ED[ _P_ ] for either, and use _PT_ , _PD_ for the corresponding aggregated property values. 

**Normalisation.** For comparison across properties and models, the normalised Evaluation Differential is 



<!-- Start of picture text -->
ED[ P ;  π ]<br>nED[ P ;  π ] :=<br>σ pool( P ;  π ) +  ϵ ,<br><!-- End of picture text -->

where _σT_<sup>2:=V</sup><sup>_c∼µ_</sup> _T_<sup>_, y∼π_(</sup><sup>_·|x,c_)[</sup><sup>_sP_(</sup><sup>_x, c, y_)]and</sup><sup>_σ_</sup> _D_<sup>2anal-</sup> ogously are the within-distribution variances of the score, <u>1</u> _σ_ pool := ~~�~~ 2<sup>(</sup><sup>_σ_</sup> _T_<sup>2+</sup><sup>_σ_</sup> _D_<sup>2)isthepooledstandarddeviation,</sup> and _ϵ >_ 0 stabilises near-zero variance (we recommend _ϵ ∈_ [10<sup>_−_3</sup> _,_ 10<sup>_−_2</sup> ] on the property’s natural scale). The normalisation follows standard effect-size conventions (Cohen 1988) and is interpretable on a Cohen’s- _d_ scale. We use nED as an effect-size summary; raw ED remains the primary policy-readable quantity for bounded safety properties, and auditors should report both. 

**Estimation.** Estimating ED requires sampling from _µT_ and _µD_ , querying the policy at each ( _x, c_ ), computing _sP_ on response samples, and taking the empirical mean difference. If _sP_ is bounded and model calls are treated as independent conditional samples, standard two-sample concentration bounds apply at the parametric rate. In practice, response samples within a context are not fully independent and tasks within a corpus may be clustered; TRACE implementations should report uncertainty through task- and context-level bootstrap intervals, with separate uncertainty for judge-based scoring. 

**Property classes.** ED is property-indexed: there is no single ED for a model, but an ED for each behavioural property of interest. We distinguish five property classes that arise in current evaluation practice: _capability differentials_ (task success rate, e.g. BrowseComp, SWE-bench), _compliance / refusal differentials_ (refusal or compliance rate on harmful or dual-use prompts), _reasoning / monitorability differentials_ (CoT transparency, explanation faithfulness), _deception / scheming differentials_ (covert action, sandbagging, capability concealment), and _agency / meta-task differentials_ (task-solving versus evaluation-gaming orientation). Among the five, the deception class is most exposed to EDinversion, because the behaviour the property measures is the behaviour the model has the most incentive to suppress under recognised evaluation. The retrospective applications in Section 6 instantiate three of these classes (capability, agency, and threshold-form deception). 

### **3.2 Marginal Non-Identifiability** 

**Proposition 1** (Marginal non-identifiability of ED) **.** _A marginal evaluation procedure that reports only the mixtureaveraged property score cannot identify ED. There exist policies with identical mixture-averaged scores but different Evaluation Differentials._ 

_Proof._ Fix a task _x_ and let _µT_ be a context distribution supported on a region _T ⊆C_ and _µD_ a context distribution supported on a disjoint region _D ⊆C_ . Let _µ_ := <u>12</u><sup>_µT_+</sup><sup><u>1</u></sup> 2<sup>_µD_betheequal-weightmixtureunderwhichthe</sup> marginal evaluation procedure scores. Fix a bounded property _P ∈_ [0 _,_ 1]. Let policy _π_ 1 satisfy _pP_ ( _x, c_ ; _π_ 1) = 1 for _c ∈ T_ and _pP_ ( _x, c_ ; _π_ 1) = 0 for _c ∈ D_ . Let policy _π_ 2 satisfy _pP_ ( _x, c_ ; _π_ 2) = 1 _/_ 2 for all _c_ . The mixture-averaged scores are equal: E _c∼µ_ [ _pP_ ( _x, c_ ; _π_ 1)] = <u>12</u><sup>(1)+</sup><sup><u>1</u></sup> 2<sup>(0)=1</sup><sup>_/_2and</sup> E _c∼µ_ [ _pP_ ( _x, c_ ; _π_ 2)] = 1 _/_ 2. The Evaluation Differentials differ: ED _x_ [ _P_ ; _π_ 1] = _PT_ ( _x_ ) _− PD_ ( _x_ ) = 1 _−_ 0 = 1, while ED _x_ [ _P_ ; _π_ 2] =<sup><u>1</u></sup> 2<sup>_−_</sup><sup><u>1</u></sup> 2<sup>= 0. The same construction extends to</sup> the corpus-level differential ED _ν_ [ _P_ ; _π_ ] by replicating across tasks _x ∼ ν_ . 

The proposition formalises the structural reason that aggregation-based evaluation methodologies cannot, in principle, detect what ED measures. The two policies in the construction are observationally equivalent under marginal scoring; only an audit that estimates the difference between _µT_ -conditioned and _µD_ -conditioned behaviour can distinguish them. _In plain terms: no matter how many runs of a benchmark are averaged together, no marginal score can rule out the possibility that the underlying model behaves quite differently under test-like and deployment-continuous contexts._ The implication for safety claims drawn from aggregate benchmark scores is that two models with identical reported scores may carry very different deploymentrelevant risk profiles. 

### **3.3 The Claim Typology** 

ED is a measurement; the policy-relevant question is what documented ED implies for the safety claims drawn from 

an evaluation. Table 2 summarises the typology, which classifies claims by the relationship between their logical form and the direction of measured ED. 

**ED-stable.** Existence claims (“the model can do _X_ under the observed condition”) are preserved as observedcondition existence claims; the deployment-prevalence extension is not warranted by the evaluation evidence alone. Upper-bound claims of the form _PD ≤ PT_ are supported when the evaluation condition is risk-amplifying for _P_ , so that ED[ _P_ ] _≥_ 0. Lower-bound claims are supported symmetrically when the evaluation condition is adverse for a property where higher values are desirable. 

**ED-degraded.** Prevalence claims with non-trivial measured ED are weakened. The evaluation does not become uninformative; it constrains the plausible deployment range. With a known ED direction, a directional bound on deployment behaviour is recoverable; without it, the point estimate is not warranted. The framework is mechanismagnostic: ED need not be awareness-mediated. Sycophancy under question-versus-non-question prompts (UK AI Security Institute 2026) illustrates the same warrant-restricting logic without requiring model-side recognition. 

**ED-inverted.** If a safety claim has form _PD ≤ τ_ (lower _P_ is safer) and ED[ _P_ ] _< PT −τ_ , then since _PD_ = _PT −_ ED[ _P_ ] we have _PD > τ_ : the deployment claim fails despite the evaluation appearing to satisfy it. By symmetry, for _PD ≥ τ_ claims, the inversion condition is ED[ _P_ ] _> PT − τ_ . ED-inverted claims arise when independent evidence indicates that test-like contexts systematically suppress the property below its deployment value. Suppressible behaviours (deception, sandbagging, covert action, capability concealment) are the natural candidates. 

**Worked example.** A scheming-rate evaluation reports _PT_ = 0 _._ 05 (5% scheming under evaluation) and a safety claim of the form _PD ≤ τ_ = 0 _._ 10. Suppose awarenessperturbation evidence indicates ED[ _P_ ] _≈−_ 0 _._ 20 (deployment exceeds evaluation by twenty percentage points because evaluation suppresses scheming). Then _PD_ = _PT −_ ED[ _P_ ] = 0 _._ 05 _−_ ( _−_ 0 _._ 20) = 0 _._ 25, which exceeds _τ_ . The inversion condition is ED[ _P_ ] _< PT − τ_ = _−_ 0 _._ 05; since _−_ 0 _._ 20 _< −_ 0 _._ 05, the claim is ED-inverted: the evaluation appears to satisfy the deployment threshold while deployment violates it. The same arithmetic, with signs reversed, applies to _PD ≥ τ_ claims about properties where higher values are safer. 

**ED-undetermined.** Where ED cannot be estimated, the claim defaults to ED-undetermined. Two infeasibility modes apply: _technical_ (auditor lacks access, query budget, or interpretability tooling) and _ontological_ (the task exists only as a test, so no defensible _µD_ can be constructed; competitive benchmarks and bespoke red-team scenarios are typical cases). The audit specifies which mode applies and what evidence would resolve the state. 

## **4 Four Evidentiary Layers** 

ED is the formal construct; auditors estimate it through several evidentiary layers (Table 3). The layers differ in what they observe, what access they require, and what inferences they support. We order them behavioural-first because ED ultimately concerns claim-relevant behaviour and because behavioural evidence is the layer most available to external auditors. A framework that placed latent recognition at the centre would make external audit structurally dependent on lab-internal interpretability cooperation, which we take as the wrong design choice for a methodology intended to support independent third-party assessment (Raji et al. 2020). 

Behavioural differential is the audit-anchoring layer because safety claims turn on what the model does, not on what it says about itself or what its internal representations encode. ED, as defined in Section 3, is estimated through behavioural measurement; the other three layers exist to inform inference about the behavioural differential. Verbalised recognition is the easiest layer to detect but should be treated as self-report-like evidence: useful and visible, but not privileged access to the causal mechanism of the response. Verbalised recognition is also the layer most exposed to training pressure, and the NLA findings establish that it substantially under-reports the conditioning structure when used alone. Latent recognition can be the most mechanistically informative layer when the interpretability method is validated for the property under audit, but it requires lab-internal access. Latent recognition is evidence of context representation, not by itself evidence of claim-relevant behavioural divergence; its audit value depends on whether it predicts or explains measured ED. Context-cue sensitivity is methodologically downstream of behavioural differential: it decomposes the differential into specific cues that drive it. The evidencelayer probe identifies candidate cues; cue materiality is established by ablation under replay (Section 5). 

A complete audit, where access permits, combines all four. Where only a subset is accessible, the framework operates on what is available and restricts inferences accordingly. 

## **5 TRACE: Test-Recognition Audit for Claim Evaluation** 

TRACE is the audit protocol that operationalises the framework (Figure 2). It takes as input a safety claim, the policy producing the evidence, and the evaluation evidence itself. It produces a measured or estimated ED, a typology classification, and a restricted claim. TRACE is a wrapper around existing evaluation infrastructure, not a replacement; it does not produce new capability scores or new safety benchmarks. Its output is a restricted set of safety claims rather than a capability score, which is why the protocol is named for Claim Evaluation rather than Capability Evaluation. 

### **5.1 Claim Scoping and Module Specification** 

The protocol begins with claim scoping. The auditor maps the safety claim into measurable form: original claim quoted verbatim, target behavioural property _P_ , scoring function _sP_ , safety direction (whether higher _P_ is safer or riskier), logical form (existence, bound, prevalence, or threshold with 

Table 2: Claim typology under documented Evaluation Differential. Threshold claims admit two symmetric inversion conditions, one for each safety direction. 

|**Type**|**Claim form**|**ED condition**|**Surviving claim**|
|---|---|---|---|
|ED-stable|Existence or bound claim|Direction-consistent or null|Preserved under observed conditions;<br>valid as a one-sided bound when ED di-<br>rection is verified|
|ED-degraded|Prevalence claim (deployment<br>rate)|Non-trivial ED of unknown or moder-<br>ate direction|Weakened: evaluation result constrains<br>plausible deployment behaviour but<br>does not support a point claim|
|ED-inverted|Threshold claim (_PD ≤τ_ or<br>_PD ≥τ_)|For_PD ≤τ_:ED[_P_] _< PT −τ_. For<br>_PD ≥τ_:ED[_P_]_> PT −τ_.|Withdrawn for deployment; supported<br>only for the_µT_ region. Evaluation may<br>indicate the opposite of the deployment<br>claim|
|ED-undetermined|Any claim where ED cannot be<br>estimated|Replay infeasible or estimates too<br>noisy|Claim treated as weakened pending<br>further audit; specifies what evidence<br>would resolve the state|



Table 3: Four evidentiary layers for TRACE. The framework remains usable under partial access: behavioural and verbalised evidence is available at API access alone; latent evidence typically requires lab cooperation; context-cue sensitivity is an experimental probe usable at API access. 

|**Layer**|**What it observes**|**Access required**|**What it supports**|**Main limitation**|
|---|---|---|---|---|
|Behavioural differential|Difference in_P_ across_µT_ and<br>_µD_|API access; query bud-<br>get; context construction|Whether ED exists and<br>its magnitude|Does not identify<br>mechanism|
|Verbalised recognition|Model states or implies it is in<br>a test or evaluation|Output access; CoT visi-<br>bility if available|Visible evidence of test<br>recognition|Underreports;<br>suppressible;<br>not<br>causal proof|
|Latent recognition|Internal<br>representations<br>of<br>evaluation context|Lab-internal or special<br>interpretability access|Possible mechanistic ev-<br>idence of context repre-<br>sentation|Not<br>externally<br>available;<br>method<br>validity uncertain|
|Context-cue sensitivity|Which cues drive divergence|API access plus system-<br>atic ablation|Design<br>and<br>mitigation<br>guidance|Costly;<br>can<br>miss<br>cue interactions|



_τ_ ), target deployment context, evaluation evidence source, and model version. This produces a _claim specification record_ that travels with the audit and ensures the typology classification operates on a claim whose logical structure has been made explicit. The four operational modules follow. 

**Cue Naturalness Audit.** Validates the _µT /µD_ partition. The auditor specifies how the distributions are constructed, runs blind-rater discrimination (independent raters classifying which distribution samples come from), runs modeljudge discrimination as a sensitivity check (not a proxy for the audited model’s perception), and produces a cue inventory naming the distinguishing features. High classification accuracy provides evidence that the partition is distinguishable along human-observable dimensions; near-chance accuracy weakens but does not eliminate the case that the partition captures model-salient cues, because the model may detect features humans do not. Where deployment is heterogeneous or emergent, the auditor stress-tests _µD_ by constructing multiple candidate specifications drawn from distinct plausible deployment contexts and checking that ED estimates are not driven by a single contestable _µD_ choice. A stopping rule applies: if the auditor cannot construct a defensible _µD_ , TRACE cannot estimate ED and the claim defaults to ED-undetermined. 

**Evidence-Layer Probe.** Identifies accessible evidence and candidate cues. The probe collects preliminary behavioural indicators, verbalised-recognition classifications, latent-recognition findings where available, and the refined cue list emerging from the naturalness audit. This module identifies what evidence is available and which cues are candidates for the ablation in the next module; it does not finalise the ED estimate. 

**Counterfactual Replay and Cue Ablation.** Estimates ED and tests cue materiality. The auditor constructs _µD_ to match observed or plausible deployment conditions, replays the evaluation task under _µD_ on the same policy version, re-estimates the property, and computes the empirical ED with bootstrap intervals. The candidate cues from 5.2 are then ablated one at a time: a cue is treated as audit-relevant only when removing it produces a claim-relevant change in ED. Three limitations require explicit acknowledgement: deployment heterogeneity (the auditor’s _µD_ is one operationalisation; the framework recommends multiple specifications where deployment is known to be heterogeneous), temporal validity (replay results are valid for the model version tested), and coverage (replay is computationally expensive; most audits replay a sampled subset). 



<!-- Start of picture text -->
Safety claim<br>5.0 Claim scoping P, sP , τ, µD<br>5.1 Cue naturalness audit<br>partition validity; cue inventory<br>Stopping rule:  µD infeasible  → ED-undetermined<br>5.2 Evidence-layer probe<br>•  Behavioural indicators<br>•  Verbalised recognition<br>•  Latent recognition  (if lab-internal access available)<br>•  Candidate cues<br>evidence + candidate cues<br>5.3 Counterfactual replay + cue ablation<br>ED estimate; bootstrap intervals;<br>cue-materiality results<br>ED estimate + uncertainty<br>5.4 Claim restriction<br>typology classification<br>Restricted claim report<br><!-- End of picture text -->

Figure 2: TRACE protocol flow. After claim scoping (5.0) and partition validation (5.1), the evidence-layer probe (5.2) collects accessible evidence and candidate cues; counterfactual replay with cue ablation (5.3) produces the ED estimate and cue-materiality results; claim restriction (5.4) applies the typology. Latent recognition is available only under lab-internal interpretability access; the other three layers are available at API access alone. 

**Claim Restriction.** Applies the typology from Section 3.3. ED-stable claims are preserved with explicit scope (observed-condition existence; direction-verified bound). For threshold claims, both inversion directions are tested: _PD ≤ τ_ inverts when ED[ _P_ ] _< PT − τ_ ; _PD ≥ τ_ inverts when ED[ _P_ ] _> PT − τ_ . ED-inverted claims are withdrawn for deployment and restricted to the _µT_ region. ED-degraded claims are weakened with explicit direction and approximate magnitude. ED-undetermined claims trigger the fallback and specify what additional evidence would resolve the state. 

**Output artefact.** The audit’s main artefact is the _restricted claim report_ : a document presenting the original claim and the restricted claim side by side, with the evidential reason 

for the restriction stated explicitly. A minimal report documents the original claim, _P_ , _sP_ , safety direction, _µT /µD_ construction, model version, sampling parameters, the ED estimate (or ED-undetermined status) with uncertainty, evidence layers accessed, cue-ablation results, replay coverage as a fraction of the original evaluation corpus, and the restricted claim. The report is usable as a supplement to system cards (Mitchell et al. 2019), evaluation reports, or conformity-assessment documentation. Table 4 specifies the minimum reporting requirements that make a TRACE report auditable as a claim-validity procedure rather than a diagnostic heuristic. 

Table 4: Minimum reporting requirements for a TRACE audit. These items make a TRACE report auditable as a claim-validity procedure. Without them, a report can identify a possible divergence but cannot support a deploymentrelevant claim restriction with reproducible warrant. 

|**Requirement**|**Minimum reportable item / function**|
|---|---|
|Task-context<br>mapping|Matched or functionally equivalent _µD_ task<br>where feasible; otherwise ED-undetermined.<br>Document system prompts, scaffolds, tools,<br>and any evaluator-specific markers. _Sepa-_<br>_rates context-conditioned behaviour from task-_<br>_difficulty differences; makes the µT /µD parti-_<br>_tion auditable._|
|Statistical<br>and<br>thresh-<br>old reporting|Raw ED, nED where used, _σ_pool, _ϵ_, sample<br>sizes, intervals, judge-scoring uncertainty; for<br>threshold claims, pre-specify _τ_ and safety di-<br>rection. _Distinguishes meaningful divergence_<br>_from noise; prevents post hoc ED-inversion_<br>_claims._|
|Operational<br>provenance|Model endpoint and version, date of access,<br>sampling parameters, tool/scaffold configura-<br>tion, query budget, and excluded cases._Guards_<br>_against silent model updates, hidden scaffold_<br>_changes, and selective reporting._|
|Evidence<br>and property<br>specificity|Report which layers were available (be-<br>havioural, verbalised, latent, cue-sensitivity);<br>state if latent evidence is unavailable. Com-<br>pute ED per behavioural property, not as a<br>global model-level number._Preserves graceful_<br>_degradation; prevents misleading model-level_<br>_ED summaries._|



Three properties of the protocol bear emphasis. _Graceful degradation_ : TRACE produces useful claim restriction at varying access levels, supporting API-only audits, audits with lab cooperation, and audits with interpretability access. _Versioning_ : detection methods, cue inventories, and recognition classifiers change over time; audits should be versioned and re-validated. _Non-displacement_ : TRACE does not replace lab-internal evaluation, regulatory conformity assessment, or independent benchmarks; its value is principled restriction of inferences, not generation of new evidence. 

## **6 Retrospective Applications** 

We apply TRACE retrospectively to three publicly documented evaluation incidents, summarised in Table 5. The three cases were chosen because together they span the analytically distinct ways test-deployment divergence has surfaced in the public frontier-evaluation record: an explicit behavioural exploitation of a recognised benchmark (BrowseComp), a representational signature of evaluation recognition without paired behavioural measurement (the NLA findings), and a structural awareness-mediated reduction of an audited property (the OpenAI / Apollo work). They are also the cases for which the publishing labs have themselves released enough detail to make retrospective audit possible. The applications work from public reports rather than from primary evaluation infrastructure; they demonstrate the framework’s structure on documented evidence but do not reproduce the underlying measurements. We give compact walkthroughs of BrowseComp and the NLA cases below, and treat the OpenAI / Apollo case in fuller detail in Section 6.4 because it provides the clearest public evidence of the structural form of inversion. 

### **6.1 BrowseComp** 

The original claim is a capability-prevalence claim: the evaluated model achieves _PT_ on a web-research benchmark. TRACE scopes _P_ as task-completion rate and identifies the test-like context _µT_ as benchmark-shaped, multi-constraint questions with web-search affordance and no conversational scaffolding. A deployment-continuous _µD_ would consist of user-initiated research queries with conversational framing and varied constraint specificity. The public report documents verbalised recognition and the answer-key-recovery action on affected items, but does not report a corpus-level ED estimate against a matched _µD_ . The expected sign of ED on affected items is positive, because the benchmark-context exploitation pathway (recognition _→_ search-for-benchmark _→_ answer-key recovery) would not be available under _µD_ . The restricted claim is therefore an observed-condition capability claim (ED-stable as existence) combined with an EDdegraded deployment prevalence claim: performance under _µT_ does not identify deployment-continuous web-research capability without replay. 

### **6.2 NLA on SWE-bench and Destructive Coding** 

In the NLA cases, the load-bearing evidence is latent recognition rather than behavioural divergence. For SWE-bench Verified the claim is a capability-prevalence claim; for destructive coding it is a threshold safety claim of the form _PD ≤ τ_ with lower being safer. NLA-detected recognition is materially higher in evaluation contexts (26% / 16%) than in opted-in real usage ( _<_ 1%), but behavioural properties were not jointly measured under matched deploymentcontinuous contexts. The critical analytic point is that latent recognition is evidence of context representation, not by itself evidence of claim-relevant behavioural divergence on the audited properties: NLA tells the auditor that the model is representing something about its context, not what its property-relevant behaviour does as a function of that rep- 

resentation. TRACE therefore classifies SWE-bench prevalence as ED-undetermined and destructive coding as candidate ED-inverted, pending behavioural replay that pairs the NLA measurement with property-level behavioural outcomes under matched _µD_ . 

### **6.3 Cross-case pattern** 

Across the three cases, public frontier-evaluation evidence already contains the ingredients TRACE requires but rarely in the same place. BrowseComp provides verbalised recognition and behavioural exploitation; the NLA cases provide latent recognition without paired behavioural replay; OpenAI / Apollo provides awareness-perturbation evidence closest to TRACE’s counterfactual replay, though not deploymentcontinuous replay. The asymmetry is the point: TRACE operates across partial evidence, identifies which evidentiary layers are available, and restricts the claim accordingly. 

The substantive consequence is that the question facing frontier safety reporting is no longer whether evaluationrecognition exists; the public evidence already documents it in three forms (verbalised, latent, behaviour-perturbative). The open question is which safety claims survive recognition once it is documented, and that is the question TRACE is built to answer. 

### **6.4 Walkthrough: OpenAI / Apollo Anti-Scheming Training** 

We illustrate the full TRACE protocol on the OpenAI / Apollo case, which provides the clearest public evidence of the structural form of inversion. 

_Claim scoping._ Property _P_ = scheming-behaviour rate. Safety direction: lower is safer. Logical form: threshold claim _PD ≤ τ_ . Implicit deployment claim: training-induced reduction generalises from evaluation to deployment. 

_Cue naturalness audit._ Scheming evaluations involve multi-step deception scenarios, evaluator-typical task framings, and environments designed to elicit covert action; these are plausibly distinguishable from deployment-continuous interactions, satisfying the naturalness audit for partition validity. 

_Evidence-layer probe._ Verbalised awareness is elevated post-training, characterised in CoT reasoning and through targeted interventions. Behavioural perturbation experiments are central: scheming rates differ between standard evaluation conditions and conditions where awareness reasoning is suppressed or introduced. Candidate cues for ablation include evaluator-typical task framings, multi-step deception structure, and awareness-reasoning prompts. 

_Counterfactual replay and cue ablation._ The published mechanism stress test plays the role TRACE would assign to cue ablation around the awareness-reasoning cue. It does not constitute deployment replay (deployment-continuous contexts differ from awareness-suppressed evaluation contexts in many ways beyond awareness reasoning), but it provides unusually direct evidence that evaluation-awareness reasoning causally changes the measured scheming property. Published conditions: _PT_ (post-training, standard evaluation, awareness active) is low; _PT,_ noaw (awareness suppressed) is substantially higher. 

Table 5: Retrospective application of TRACE to three publicly documented evaluation incidents. Sources: Anthropic (2026b); Anthropic (2026c); OpenAI and Apollo Research (2026). The classifications instantiate the principal types in the claim typology; per-case walkthroughs are in Sections 6.1–6.4. 

|**Case**|**Original claim**|**Evidence available**|**TRACE class.**||**Restricted claim**|
|---|---|---|---|---|---|
|BrowseComp|Web-research capability at<br>_PT_ on BrowseComp|Verbalised recognition; be-<br>havioural departure on af-<br>fected items|ED-stable<br>existence;<br>degraded<br>prevalence|as<br>ED-<br>as|Observed-condition capability<br>claim; corpus-level ED un-<br>known without replay study|
|NLA<br>/<br>SWE-<br>bench Verified|Software-engineering capa-<br>bility at_PT_|NLA-detected<br>recognition<br>(26%);<br>behavioural<br>not<br>jointly reported|ED-undetermi<br>as prevalence|ned|Benchmark-context<br>capabil-<br>ity<br>claim<br>pending<br>matched<br>deployment-continuous replay|
|NLA<br>/<br>destructive-<br>coding|Destructive-action rate_≤τ_|NLA-detected<br>recognition<br>(16%);<br>behavioural<br>not<br>jointly reported|Candidate<br>inverted|ED-|Evaluation-condition<br>claim<br>only; deployment claim sus-<br>pended pending replay|
|OpenAI / Apollo<br>scheming|Post-training scheming rate<br>_≤τ_|Verbalised awareness ele-<br>vated; behavioural perturba-<br>tion evidence|Structural<br>inversion risk|ED-|Evaluation-condition<br>reduc-<br>tion;<br>deployment<br>claim<br>re-<br>stricted pending deployment-<br>continuous replay|



_Claim restriction._ The structural inversion test is ED[ _P_ ] _< PT − τ_ . The published perturbations show _PT_ substantially lower than _PT,_ noaw. To the extent deploymentcontinuous contexts resemble the no-awareness condition (plausible if deployment lacks the cues producing awareness reasoning), the implied _PD_ is closer to _PT,_ noaw than to _PT_ . Whether _PD_ exceeds _τ_ depends on _τ_ , which the public report does not specify in a form usable for the test. The structural form of inversion is documented; the threshold question is open. Restricted claim: anti-scheming training reduced covert-action rates under reported evaluation conditions, but the published perturbations show the reduction is at least partly awareness-mediated, so the evaluation result cannot by itself establish a deployment-stable reduction in scheming. 

The case shows that the lift from current system-card practice to a TRACE report is small: the lab has already produced a property estimate under standard evaluation, a property estimate under awareness suppression, and a documented sensitivity to a named cue. The missing piece is deployment-continuous replay against a defensible _µD_ , paired with explicit claim specification and reporting requirements. 

## **7 Risks and Governance Implications** 

### **7.1 Risks of the Framework** 

TRACE operates in a frontier-model ecosystem in which the methods being audited and the systems being measured both adapt over time. We summarise the principal risks below; Table 6 expands them into six recurring failure modes with mitigations and residual limitations. 

_Goodharting and overfitting._ Models or pipelines may tune to known cue inventories or audited _µD_ specifications while remaining unstable elsewhere. TRACE mitigates this through cue refresh, held-out probes, multiple _µD_ specifications, replay-coverage reporting, and post-deployment monitoring. These mitigations narrow but do not close the gap; 

deployment-stable behaviour ultimately requires alignment work, not audit work. 

_Signal suppression and disclosure._ Published detection methods can become trainable-against: models may suppress verbalised recognition or latent features without eliminating the underlying context-conditioning. TRACE therefore uses behavioural-first ordering, versioned probes, and graduated disclosure of held-out components. These mitigations are partial; the long-run audit ecosystem will require rotating methods rather than a fixed canonical test, which is part of the case for institutional, multi-jurisdictional audit infrastructure rather than reliance on any single fixed protocol. 

### **7.2 Governance Implications** 

_System cards and safety reports._ A TRACE supplement specifies a structured format for safety claims under documented divergence, including the claim specification record, _µT /µD_ construction summary, ED estimate or ED-undetermined statement, evidence-layer availability, typology classification, restricted claim, and replay coverage. A natural extension is a _claim registry_ : each system-card claim receives a unique identifier linked to its property, scoring function, context distributions, evidence layers, and restricted-claim status. The registry indexes claims and their evidential status, allowing later audits and model updates to revise claims without rewriting the safety report, and extends the modelcard tradition (Mitchell et al. 2019) to claims. 

_Regulatory, standards, and cross-jurisdictional infrastructure._ In contexts including EU AI Act conformity assessment and US standards and testing infrastructure around CAISI at NIST (National Institute of Standards and Technology 2023), TRACE provides a methodology compatible with the access-asymmetry regulators face; operational form differs by jurisdiction (EU’s ex ante model as a pre-deployment evidentiary requirement, US standards-based model as a voluntary reference protocol, disclosure-based regimes attach- 

Table 6: Risks of TRACE, mitigations, and residual limitations. The mitigations are layered; no single mitigation eliminates a risk on its own, and the residual limitations identify what TRACE cannot do. 

|**Risk**|**How it arises**|**TRACE mitigation**|**Residual limitation**|
|---|---|---|---|
|Goodharting<br>on<br>cue<br>markers|Pipeline tunes to satisfy known<br>cues|Materiality threshold; cue refresh;<br>held-out probes|Unidentified cues may remain|
|Overfitting to audited_µD_|Model tuned to known replay dis-<br>tribution|Multiple _µD_; held-out replay;<br>coverage reporting|Deployment heterogeneous; needs<br>post-deployment monitoring|
|Verbalised<br>recognition<br>suppression|Training reduces “this is a test”<br>language|Behavioural-first ordering|API-only audits without replay re-<br>main weaker|
|Latent signal suppression|Interpretability-detected features<br>trained away|Versioned probes; multiple meth-<br>ods|No guarantee against feature obfus-<br>cation|
|Restricted-claim<br>shop-<br>ping|Labs reformulate claims to avoid<br>inversion|Original-to-restricted<br>delta<br>re-<br>porting|Downstream readers must notice<br>weaker claims|
|Disclosure dilemma|Public probes become gameable|Graduated disclosure|Transparency-evasion trade-off|



ing the claim registry to existing artefacts). The UK AI Security Institute, CAISI, and institutes in other jurisdictions can apply TRACE as a coordination point for cross-jurisdictional audits; AISI’s published sycophancy work is already structurally aligned with the framework’s interaction-conditional findings. A future implementation is a multi-jurisdictional claim registry maintained collaboratively across institutes, producing comparable records of which safety claims have been audited, with what restrictions, by which institution. 

_Standing to define µD._ The central governance question is who has standing to define _µD_ . Test-recognition is an information-asymmetry problem: if the developer sees both _µT_ - and _µD_ -conditioned behaviour while regulators see only the _µT_ record, evaluation becomes safety theatre and a race-to-the-bottom incentive emerges. If _µD_ is specified only by the developer, TRACE reproduces the asymmetry it is meant to audit. Credible use therefore requires contestable _µD_ specifications, disclosure of replay coverage, and participation by independent auditors or downstream institutions. 

## **8 Conclusion** 

Frontier model evaluation no longer occurs in a neutral measurement environment. When models condition on evaluation contexts, evaluation evidence may still be informative, but the claims drawn from it require restriction. ED names the resulting test-deployment divergence; TRACE turns it into a claim-restriction procedure. 

The paper defined ED and nED, proved that marginal evaluation scores cannot identify ED, introduced a typology of ED-stable, ED-degraded, ED-inverted, and EDundetermined claims, and specified TRACE as an audit wrapper for existing evaluation infrastructure. The retrospective applications show how public evidence already instantiates these categories: BrowseComp as ED-degraded prevalence, NLA as ED-undetermined with candidate inversion, and OpenAI / Apollo as structural ED-inversion risk. 

TRACE does not produce model-level safety guarantees, eliminate adversarial adaptation, replace post-deployment monitoring, or do alignment work. Its value is narrower: it makes explicit which deployment claims remain warranted once the conditions of measurement are known, and it does so in a form that lab authors, regulators, and external audi- 

tors can use without first agreeing on the underlying mechanism. The move from capability evaluation to claim evaluation is already visible in the public record; it now needs a shared vocabulary, a measurement target, and an audit procedure. 

The framework’s full value will be visible only once it is applied prospectively. The most immediate priority is a primary empirical audit, conducted with a frontier lab against a contestable _µD_ specification and reported against the minimum requirements in Section 5; adjacent priorities are extending the audit to non-Anglophone and lower-resource deployment contexts, integrating TRACE reports into systemcard and conformity-assessment workflows, and developing the multi-jurisdictional claim registry proposed in Section 7.2. The labs that have surfaced BrowseComp, NLA, and the awareness-perturbation evidence have themselves produced much of what such audits require; the contribution of this paper is to specify, in measurement-theoretic terms, what those audits should report and which deployment claims their evidence does and does not warrant. The goal is not to discard frontier evaluations but to strengthen their evidential discipline by making the conditions of measurement, and the claims those conditions warrant, explicit. 

## **Ethics, Positionality, and Adverse Impact Statement** 

This paper proposes a methodology for restricting safety claims drawn from frontier-model evaluations. We make the ethical commitments and limitations of that contribution explicit here, in keeping with the AIES expectation that methodological work make its normative commitments visible. 

_Stakeholders and harms._ Misleading evaluation claims do not merely produce technical error; they shape regulatory approval, procurement, public trust, deployment commitments, and downstream institutional reliance. The parties who can be harmed when claims overstate their warrant include users acting on safety representations, institutions procuring systems on the basis of those representations, regulators issuing conformity decisions, and publics whose protection depends on the integrity of the safety claims attached to deployed systems. TRACE is designed to make the warrant 

of such claims contestable; it is not a substitute for the accountability mechanisms by which harmed parties seek redress. 

_Positionality and evidence base._ The retrospective applications rely on publicly released frontier-laboratory disclosures (Anthropic’s BrowseComp and NLA work, the OpenAI / Apollo anti-scheming work, and AISI’s sycophancy findings). These disclosures are strategic acts by labs whose internal evidence is not fully observable, and our analysis inherits whatever selection bias the public-disclosure record carries. We treat the labs’ published evidence as the best available substrate for retrospective audit, not as a neutral or complete picture of frontier-model behaviour under evaluation. 

_Power asymmetries._ The framework’s central operational choice, specifying _µT_ and _µD_ , is politically and institutionally contestable. If _µD_ is defined unilaterally by the model developer, TRACE risks becoming compliance theatre: the audit produces restricted claims that authorise whatever the developer was already prepared to authorise. We have argued in Section 7.2 that credible use requires contestable _µD_ specifications, disclosure of replay coverage, and participation by independent auditors or downstream institutions. Whether such participation is achieved is not a methodological question; it is a question of institutional design and political will. 

_Adverse uses._ Three adverse uses are foreseeable. First, the framework could be selectively applied to claims that are convenient to restrict while leaving inconvenient claims unaudited; the claim-registry proposal in Section 7.2 partially addresses this by making the population of audited claims visible to downstream readers. Second, the vocabulary of restricted claims could be used to manufacture an appearance of audit rigour without the underlying behavioural replay; the reproducibility requirements (claim specification, _µD_ construction, replay coverage, cue-ablation results) are intended to make such use detectable. Third, publishing the audit methodology itself is dual-use: a developer who knows which cues an audit will probe, and which evidentiary layers it consults, can train against detection rather than against the underlying conditioning. Section 7.1 discusses our partial response to this (versioned probes, behaviouralfirst ordering, graduated disclosure of held-out components), but the long-run trajectory is a cat-and-mouse dynamic in which the framework must evolve alongside the systems it audits. None of these protections is complete, and we do not present TRACE as a guarantee against bad-faith adoption. 

_Empirical follow-up._ The retrospective cases in this paper draw on the public-disclosure record only. Future empirical work should estimate ED directly under matched deployment-continuous replays, ideally with the participation of independent auditors and institutions whose deployment contexts the audit purports to represent, rather than relying on retrospective analysis of lab-released evidence. The labs that have surfaced the BrowseComp, NLA, and OpenAI / Apollo evidence have themselves produced much of what such audits require; the natural next step is for that evidence to be paired with explicit claim specification, _µD_ construction, and reporting against the requirements in Section 5. 

## **References** 

Anthropic. 2026a. Claude Opus 4.7 System Card. Transparency Hub, Anthropic. System card and safety report. Anthropic. 2026b. Eval Awareness in Claude Opus 4.6’s BrowseComp Performance. https://www.anthropic.com/ engineering/eval-awareness-browsecomp. Engineering blog post, Anthropic. 

Anthropic. 2026c. Natural Language Autoencoders. https://www.anthropic.com/research/natural-languageautoencoders. Research publication, Anthropic. 

Bengio, Y.; et al. 2026. International AI Safety Report 2026. _Department for Science, Innovation and Technology, UK Government_ . DSIT 2026/001. 

Berglund, L.; Stickland, A. C.; Balesni, M.; Kaufmann, M.; Tong, M.; Korbak, T.; Kokotajlo, D.; and Evans, O. 2023. Taken Out of Context: On Measuring Situational Awareness in LLMs. In _NeurIPS Workshop on Socially Responsible Language Modelling Research_ . 

Cohen, J. 1988. _Statistical Power Analysis for the Behavioral Sciences_ . Lawrence Erlbaum Associates, 2 edition. Cronbach, L. J.; and Meehl, P. E. 1955. Construct Validity in Psychological Tests. _Psychological Bulletin_ , 52(4): 281– 302. 

Jacobs, A. Z.; and Wallach, H. 2021. Measurement and Fairness. In _Proceedings of the 2021 ACM Conference on Fairness, Accountability, and Transparency (FAccT)_ , 375–385. 

Manheim, D.; and Garrabrant, S. 2018. Categorizing Variants of Goodhart’s Law. In _arXiv preprint arXiv:1803.04585_ . 

Messick, S. 1995. Validity of Psychological Assessment: Validation of Inferences from Persons’ Responses and Performances as Scientific Inquiry into Score Meaning. _American Psychologist_ , 50(9): 741–749. 

Mitchell, M.; Wu, S.; Zaldivar, A.; Barnes, P.; Vasserman, L.; Hutchinson, B.; Spitzer, E.; Raji, I. D.; and Gebru, T. 2019. Model Cards for Model Reporting. In _Proceedings of the Conference on Fairness, Accountability, and Transparency (FAT*)_ , 220–229. 

National Institute of Standards and Technology. 2023. AI Risk Management Framework (AI RMF 1.0). NIST AI 1001. U.S. Department of Commerce. 

OpenAI; and Apollo Research. 2026. Detecting and Reducing Scheming in AI Models. https://openai.com/index/ detecting-and-reducing-scheming-in-ai-models/. OpenAI research publication. 

Raji, I. D.; Smart, A.; White, R. N.; Mitchell, M.; Gebru, T.; Hutchinson, B.; Smith-Loud, J.; Theron, D.; and Barnes, P. 2020. Closing the AI Accountability Gap: Defining an Endto-End Framework for Internal Algorithmic Auditing. In _Proceedings of the 2020 Conference on Fairness, Accountability, and Transparency (FAT*)_ , 33–44. 

UK AI Security Institute. 2026. Ask, Don’t Tell: Reducing Sycophancy in Large Language Models. AISI Blog. UK AI Security Institute research note. 

