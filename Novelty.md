**Academia** AI and Applications 

10.20935/AcadAI8424 

Research Article 

# **Characterizing robustness of strategies to novelty in zero-sum open worlds** 

Mayank Kejriwal<sup>1,</sup> *, Shilpa Thomas<sup>1</sup> , Hongyu Li<sup>1</sup> 

> 1 Information Sciences Institute, University of Southern California, Los Angeles, CA, USA * Correspondence: kejriwal@isi.edu 

**Received:** 8 April 2026 | **Accepted:** 2 July 2026 | **Published:** 23 July 2026 

## **Abstract** 

**Introduction:** In open-world environments, artificial agents must often contend with novel conditions that deviate from their training or design assumptions. This paper studies the robustness of fixed-strategy agents to such novelty in two-player competitive settings. 

**Materials and methods:** We present a general framework for characterizing the impact of environmental novelties, such as changes in payoff structure or action constraints, on agent performance in two domains: Iterated Prisoner’s Dilemma (IPD) and heads-up Texas Hold’em Poker. Novelty is operationalized as a perturbation of the game’s rules or scoring mechanics, while agent behavior remains fixed. To measure the effects, we introduce two metrics: _per-agent robustness_ , summarizing post-novelty tournament performance across opponents, and global impact, summarizing the population-wide disruption caused by a novelty. Experiments comprise 30 IPD agents across 20 payoff-matrix novelties and 10 Poker agents across 5 rule-based novelties. 

**Results:** The experiments reveal systematic variation in robustness across both domains. In IPD, several novelties produce severe population-wide disruption, while others have near-zero impact because they preserve the strategic ordering of the game. In Poker, brittleness is concentrated in a smaller subset of simple heuristic agents, while more conservative or stochastic agents remain comparatively stable under the evaluated novelties. The results support the interpretation that robustness under novelty depends not only on absolute performance but also on whether the governing rules preserve, erase, or invert the strategic assumptions encoded in a policy. 

**Conclusions:** The study provides an exploratory, cross-domain methodology for quantifying how fixed strategies respond to novelty and offers a quantitative basis for future work on safer and more resilient autonomous systems in adversarial and dynamic environments. 

**Keywords** : novelty; iterated prisoner’s dilemma; poker; simulation; game theory 

## **1. Introduction** 

The recent maturation of autonomous systems has led to a growing recognition of open-world learning, defined as the capacity of artificial agents to maintain or regain performance when novelties are introduced into their environment [1–3]. While there exists a long-standing tradition of research focusing on adjacent problems, such as anomalous example detection [4], change-point analysis [5], and zero-shot or few-shot generalization [6–8], the study of agents operating in complex, stochastic environments under rule-based or 

_Academia AI and Applications_ 

1 

10.20935/AcadAI8424 

2026, Vol 2 

payoff-based perturbations remains significantly underdeveloped. Previous work has often focused on the detection of the “unknown unknown” [9] or surveying steps toward open-world recognition [2, 10]. However, advanced open-world learning that evaluates the interplay between fixed strategic behavior and environmental mutation in zero-sum settings is still almost unheard of in the literature. 

In this study, we do not attempt to implement new learning or adaptation algorithms. Instead, our goal is to provide rigorous empirical evidence for the necessity of such learning by demonstrating the inherent fragility of fixed strategies. We show that agents display highly varied levels of robustness under different classes of novelty, emphasizing that a strategy successful in a closed-world benchmark may fail catastrophically when game-theoretic assumptions are violated [11, 12]. By characterizing how agents behave across a wide spectrum of injected novelties, ranging from payoff shifts in the Prisoner’s Dilemma [13] to action constraints in Poker [14, 15], we highlight a critical gap in current AI evaluation. Our work provides a domain-agnostic methodology [16, 17] to analyze robustness and global impact, serving as a foundational step toward the broader question of how agents must be modified to thrive in truly open worlds. We therefore position the paper as a cross-domain exploratory methodology study rather than as a complete theory of robustness under all possible novelties. To the best of our knowledge, the specific comparative combination of fixed-strategy Iterated Prisoner’s Dilemma (IPD) and Poker evaluations under systematic rule or payoff mutations has not been previously detailed in the academic record. 

Artificial agents are increasingly expected to operate beyond tightly scoped benchmarks and into open worlds—settings where unforeseen changes in rules, pay-offs or environment dynamics can arise without warning [10, 18–20]. Robust behavior under such novelty is particularly critical in competitive arenas, where any brittleness may be exploited by an adversary [11, 21]. 

Zero-sum games furnish a principled, mathematically grounded lens for studying these issues because (i) payoffs have a clear conservation property, (ii) equilibrium concepts such as Nash optimality are well-defined, and (iii) agents’ objectives are perfectly opposed, making performance degradation easy to detect. Yet, despite decades of work on strategic learning and opponent modelling [22–24], comparatively little empirical evidence exists on how fixed strategies respond when the underlying game itself mutates after deployment [12]. 

The Defense Advanced Research Projects Agency Science of Artificial Intelligence and Learning for Open-world Novelty (DARPA SAIL-ON) programme has recently catalyzed research on open-world learning, formally separating the ability to detect, characterize, and adapt to novelty [1–3]. Our focus in this article is on the second capability (characterization) with specific emphasis on measuring how much performance of entrenched strategies degrades once a novelty is introduced [25, 26]. Rather than endowing agents with explicit adaptation mechanisms, we treat each agent as immutable, echoing real-world situations in which updating a fielded system may be impossible or too slow to mitigate risk [27]. This framing naturally raises two questions: 

Q1 How can we quantify the robustness of a particular strategy to an arbitrary novelty? 

Q2 How disruptive is a given novelty when averaged over a diverse population of strategies? 

To address these questions we study two canonical, but qualitatively distinct, two-player competitive domains. The first is the Iterated Prisoner’s Dilemma (IPD), long used to probe cooperation and retaliation dynamics [28]. IPD is not itself a zero-sum game; rather, in our experiments we map repeated IPD outcomes into a normalized tournament score so that pairwise results can be represented in a common agent matrix and compared with Poker (our second competitive domain) on the same analytic scale. IPD offers clean, interpretable pay-off matrices that can be perturbed directly, yielding twenty systematic novelties that range from benign affine 

_Academia AI and Applications_ 

2 

10.20935/AcadAI8424 

2026, Vol 2 

transformations to complete reversals of the canonical temptation hierarchy [13]. The second domain is heads-up Texas Hold’em Poker. Unlike IPD, Poker is partially observable, features stochastic state transitions, and possesses a far richer action space [29, 30]. We inject five novelties that reorder hand rankings, swap hole cards, or constrain betting actions, thereby stressing different facets of strategic reasoning [14, 15]. By exploring both domains we demonstrate that our analysis framework is not artefact-specific but transfers across games with fundamentally different information structures. 

Our methodology revolves around an agent matrix representation [4]. For a fixed set of agents, we run round-robin tournaments both before and after novelty injection, recording each bilateral match-up as an element of a square matrix. Element-wise comparisons yield (i) a per-agent robustness score, capturing the mean directional change in an agent’s win ratio or cash share; and (ii) a global novelty-impact statistic, capturing the magnitude and variability of performance shifts across the entire population [31, 32]. The role of these metrics in the paper is descriptive: they summarize how fixed strategies and entire populations move when the governing rules are perturbed, rather than claiming to estimate a universal latent robustness parameter. We accompany these metrics with significance analyses and visualizations (e.g., heat-maps and boxplots) to surface macro-level phenomena such as shifts in dominance hierarchies or emergence of pathological equilibria. 

**Contributions.** The main contributions of this work are four-fold: 

- (1) We introduce a _domain-agnostic_ matrix formalism and two complementary metrics— _Per-Agent Robustness_ and _Global Impact_ —for quantifying the effects of novelty in zero-sum competitive settings [16, 17]. 

- (2) We construct a broad experimental corpus of novelty injections in IPD (30 agents × 20 novelties) and heads-up Poker (10 agents × 5 novelties), releasing code, parameter files, and result matrices for reproducibility. 

- (3) Through comparative descriptive analyses and exploratory statistical tests, we identify (a) which canonical IPD agents remain relatively resilient, (b) which Poker strategies are susceptible to rule changes, and (c) how certain novelties flatten otherwise skewed competitive landscapes. 

- (4) We provide practical guidelines for researchers designing evaluation suites where robustness to environmental change is a first-class objective [33], and we discuss implications for deploying real-world autonomous systems without closed-loop retraining. 

The remainder of this article is organized as follows. Section 2 formalizes novelty in zero-sum open worlds [8, 34] and details the two game domains, including defining our robustness and impact metrics. Section 2.4 describes the experimental setup, including agent libraries, novelty parameterizations, and statistical protocols. Results for IPD and Poker are presented in Section 3. Section 4 discusses broader implications, limitations, and avenues for future work. Finally, Section 5 summarizes key findings and outlines next steps. 

## **2. Materials and methods** 

To study novelty in open worlds, we devise experiments in two game-theoretic domains: _iterated prisoner’s dilemma (IPD)_ and heads-up Poker (Texas Hold’em). 

Iterated Prisoner’s Dilemma (IPD): The Prisoner’s Dilemma is a canonical 2 × 2 non-zero-sum game where each player 𝑖∈{1, 2} chooses an action 𝑥𝑖 ∈{𝐶, 𝐷}, representing cooperation and defection respectively. The payoffs are defined by a matrix 𝑀, where 𝑀(𝑥1, 𝑥2) = (𝑝1, 𝑝2) denotes the reward for each player ( **Figure 1** ). In the classic setting, the payoffs satisfy the hierarchy 𝑇> 𝑅> 𝑃> 𝑆, where 𝑇 is the temptation to defect, 𝑅 is the reward for 

_Academia AI and Applications_ 

3 

10.20935/AcadAI8424 

2026, Vol 2 

mutual cooperation, 𝑃 is the punishment for mutual defection, and 𝑆 is the “sucker’s payoff”. Formally, a single stage of the game is defined such that defection is a strictly dominant strategy, leading to the unique Nash equilibrium (𝐷, 𝐷), despite (𝐶, 𝐶) yielding a higher collective payoff. 



**Figure 1.** Payoff matrix for the original Prisoner’s Dilemma game, which serves as the baseline for our novelty injections. A and B are the two players who can either cooperate or defect. R, S, T, and P represent numerical rewards that each player gets depending on their (and their opponent’s) action. 

The iterated version (IPD) extends this to a sequence of 𝑇 rounds. At each round 𝑡∈{1, … , 𝑇}, players choose actions based on the history of previous play 𝐻𝑡−1 = {(𝑥1,1, 𝑥2,1), … , (𝑥1,𝑡−1, 𝑥2,𝑡−1)}. This repetition allows for the emergence of reciprocal strategies, as agents can condition their current behavior on the past actions of their opponent to punish defection or reward cooperation. 

Because our cross-domain analysis requires a common tournament-level representation, we do not treat the underlying IPD payoff matrix as zero-sum. Instead, after repeated play, we summarize each agent’s performance against each opponent using a normalized tournament score. This normalization induces a zero-sum comparison at the level of the evaluation metric, allowing us to compare pairwise outcomes across both domains without claiming that the underlying IPD stage game itself is zero-sum. 

The IPD framework is particularly suited for novelty studies because the environmental dynamics are succinctly captured by the four payoff parameters. To test the effects of novelty, we admit out-of-distribution injections at the level of the payoff matrix. By perturbing the values or the ordering of {𝑅, 𝑆, 𝑇, 𝑃}, we can transition the game from a coordination-friendly regime to one where the fundamental strategic incentives are inverted. Detailed descriptions of the core IPD agent strategies are provided in **Table S1** and **Table S2** in **supplementary material S1** . 

Heads-Up Texas Hold’em Poker: The second domain we consider is heads-up Texas Hold’em Poker, which introduces several complexities absent from IPD. While IPD is a game of perfect information regarding the game state (if not the opponent’s intent), Poker is an imperfect information game. The state space is defined by a deck of 52 cards, where each player 𝑖 is dealt two private “hole” cards 𝑐𝑖, and up to five communal cards 𝐶𝑝𝑢𝑏 are dealt across four betting rounds: pre-flop, flop, turn, and river. 

Formally, Poker introduces three core challenges for robust strategic reasoning: 

- (1) Stochasticity and Hidden Information: The transition between game states is governed by a stochastic deck, and players must reason over the distribution of an opponent’s possible hole cards (their range) rather than a known state. 

_Academia AI and Applications_ 

4 

10.20935/AcadAI8424 

2026, Vol 2 

- (2) Multi-stage Decision Space: Unlike the single-choice nature of a IPD round, a Poker hand involves sequential betting. In each round 𝑘, an agent chooses an action 𝑎∈{fold, call, check, raise, all-in}, affecting the size of the pot 𝑃. The utility is determined by the final pot share at the end of the river or when one player folds. 

- (3) Asymmetric Payoffs: The rewards in Poker are not fixed by a matrix but are dynamically determined by player aggression and hand strength relative to the opponent. 

These features make Poker an ideal testbed for evaluating strategy robustness in the face of rich state spaces. We introduce targeted novelty injections, e.g., reordering hand rankings or swapping hole cards, to observe how strategies calibrated for standard Poker logic collapse under mutated rules. We model agent behavior using a fixed suite of ten strategies ranging from simple rule-based agents to more structured policies that adjust aggression based on hand rank categories or betting history. Detailed descriptions of these strategies across different rounds are provided in **Table S3** , **Table S4** and **Table S5** in **supplementary material S2** . To simulate novelty in Poker, we introduce targeted perturbations that alter either the semantics of game rules or the decision constraints imposed on players. These include reordering the standard ranking of hands (e.g., making a straight beat a flush), modifying card-rank hierarchies (e.g., inverting the value of face cards), exchanging hands between players before showdown, and restricting the action space during specific betting phases. 

### **2.1. Metrics for quantifying impact** 

Given a set of 𝑛≥2 agents 𝐴= {𝑎1, … , 𝑎𝑛}, and a sequence of two-player tournaments in which exactly two agents can participate at any given time, we compute an agent vector⃗𝑎𝑖 for an agent 𝑎𝑖 ∈𝐴 by assigning a normalized tournament score to 𝑎𝑖 when it plays against any agent 𝑎𝑗 ≠𝑎𝑖. The vector has dimensionality 𝑛−1, since there are 𝑛−1 agents that 𝑎𝑖 can play against. An systematic way to represent all the agent vectors is to construct an agent matrix **A** = 𝐴× 𝐴, with a ‘dummy’ value such as 1.0 on the diagonal. A cell (𝑎𝑖, 𝑎𝑗) is the tournament score achieved by 𝑎𝑖 when it plays in a tournament against 𝑎𝑗. Per this construction, the row corresponding to 𝑎𝑖 is referred to as 𝑎𝑖’s agent vector. 

The manner in which the tournament score is computed will depend on several factors, including the domain. The key requirement for the present framework is not that the underlying world be intrinsically zero-sum, but that the evaluation metric induce a normalized two-player comparison that can be stored consistently in the agent matrix. One simple (and universally applicable) choice is the win ratio, defined as the proportion of games in the tournament that an agent has won. When used as the tournament score, win ratio makes each pairwise comparison zero-sum at the level of evaluation: a higher win ratio for one player necessarily reduces the win ratio for the other player, since (not including ties), the two win ratios must always add to 1. More generally, while **A** is generally asymmetric, there is a special relation between the cells (𝑎𝑖, 𝑎𝑗) and (𝑎𝑗, 𝑎𝑖). Assuming a normalized zero-sum metric such as win ratio (with another Poker-specific metric described below), the values in both cells must necessarily add to 1.0. This also justifies why we chose 1.0 as our diagonal dummy value, as it allows us to maintain this property. 

Alternatively, in most real-world games such as Poker, other zero-sum metrics can also be defined. For example, we may choose not to compute the number of hands won by a player, but to only consider the total amount of money the player possesses at the end of the tournament, which is the true measure of decision-making success in such high-variance games. If each player starts with the same amount of money at the beginning of the tournament (the ‘buy in’, to use Poker terminology), and assuming money never leaves the table, the total amount of cash, summed over all players, will always be a constant at any point in the tournament. However, a superior player will have ended up increasing their share by the end of the tournament, which by definition, 

_Academia AI and Applications_ 

5 

10.20935/AcadAI8424 

2026, Vol 2 

must come at the expense of one or more players. In heads-up Poker (with only two players), it must come at the expense of the only other player. The tournament score in such a setup would then be the ratio of the agent’s final cash balance to the total cash. This is also a zero-sum metric, and must add to 1.0 for both players. 

While we do not need to settle upon a single canonical way of defining a tournament score, even for a particular domain or world, we note that it could influence the interpretation of the results. Hence, the choice of tournament score, just like the choice of novelties and agent-set, are important empirical concerns. Nevertheless, in domains where each game’s score is computed independently, the win ratio is a sound choice for the tournament score. That is, unlike games like Poker where the cash balance carries forward, the score ‘resets’ at the beginning of the next game in the tournament, and in theory, each of the two agents has a chance to win the game. The IPD domain is a good example. Note that agent performance on each game in the tournament is not necessarily independent, since agents that take any ‘history’ of play into account (as do most well-performing agents, including Tit-for-Tat) will learn something from the previous games, especially when playing against the same opponent in a repeated setting. 

With this formalism in place, we note that, in order to characterize agent robustness and novelty impacts, we will need to construct a separate ‘default’ agent matrix **A**<sup>−</sup> for the tournaments that are played using the default version of the world (without novelty), and another matrix **A**<sup>+</sup> representing agent performance on tournaments with the novelty. Since there might be multiple novelties, the ‘with-novelty’ matrix **A**<sup>+</sup> will depend on the novelty (but the default matrix **A**<sup>−</sup> will not). We illustrate the 30 × 30 pre-novelty matrix **A**<sup>−</sup> for the 30 agents we used in this study (described further in Section 2.4 and also in **Table S1** and **Table S2** (IPD) and **Table S3** , **Table S4** and **Table S5** (Poker) in **supplementary material S1** and **supplementary material S2** , respectively) in **Figure 2** . 



**Figure 2.** Pre-novelty 30 × 30 agent matrix for Iterated Prisoner’s Dilemma (IPD). 

_Academia AI and Applications_ 

6 

10.20935/AcadAI8424 

2026, Vol 2 

We assume a set of 𝑘 novelties **N** = {𝑁1, … , 𝑁𝑘} and use a subscript when we are distinguishing a with-novelty agent matrix by novelty. For example, **A**<sup>+</sup> 𝑖<sup>represents the with-novelty matrix constructed for tournaments where</sup> the novelty 𝑛𝑖 was introduced. As detailed in Section 2.4, we devised 𝑘= 20 novelties for the experiments in this paper. 

We present two metrics below, one of which ( _Per-Agent Robustness_ ) is calculated across all novelties for each _agent_ , while the other ( _Global Impact_ ) is calculated across all agents for each _novelty_ . We use this pair because the first summarizes stability of a fixed strategy under repeated perturbations, whereas the second summarizes how strongly a novelty reorganizes the population as a whole. We assume that **A** and **N** have been set by the experimenter, although knowledge of the novelties is withheld from the agents. 

### **2.2. Per-agent robustness** 

The first metric we propose is _Per-Agent Robustness_ , which we use as a descriptive summary of how well a fixed agent preserves tournament-level performance under environmental novelty. Formally, given a set of 𝑘 novelties **N** = {𝑁1, … , 𝑁𝑘}, and a fixed set of agents 𝐴= {𝑎1, … , 𝑎𝑛}, we compute for each agent 𝑎𝑖 ∈𝐴 a robustness vector 𝑟𝑎𝑖 ∈ℝ<sup>𝑘</sup> . Each element 𝑟𝑎<sup>(𝑗)</sup> 𝑖 of this vector captures the mean tournament score of agent 𝑎𝑖 under novelty 𝑁𝑗, computed by averaging 𝑎𝑖’s normalized performance across all pairwise matchups against agents 𝑎𝑗 ≠𝑎𝑖 under that novelty. 

This definition is intentionally simple: by averaging across opponents for a fixed novelty, it isolates how well one strategy continues to perform at the tournament level without conflating that summary with any single opponent-specific matchup. The metric is therefore useful for comparing relative stability across agents even when the underlying novelties differ in severity. 

To compute these scores, we rely on the agent matrix formalism described earlier. For a given novelty 𝑁𝑗, we first construct a tournament matrix **A**<sup>+</sup> 𝑗<sup>whose (𝑖, 𝑗)-th entry records the tournament score of agent 𝑎𝑖when playing</sup> against 𝑎𝑗. We then extract the 𝑖-th row of this matrix (excluding the diagonal), which represents 𝑎𝑖’s relative performance vector against the other agents under that novelty. The robustness score 𝑟𝑎<sup>(𝑗)</sup> 𝑖<sup>is computed as the</sup> mean of these entries via **Equation (1)** below. 



<!-- Start of picture text -->
1<br>𝑟𝑎 (𝑗) 𝑖 = 𝑛−1 � A + 𝑗 (𝑖, 𝑚) (1)<br>𝑎𝑚∈𝐴<br>𝑚≠𝑖<br><!-- End of picture text -->

This process yields a 𝑘-dimensional robustness vector for each agent. These vectors allow us to compare how consistently each agent performs across all injected novelties. In our experiments, we interpret this quantity as an aggregate post-novelty performance summary rather than as a standalone estimate of baseline-relative change, and we assess change relative to baseline by comparing these values with the corresponding prenovelty agent matrix and associated visual summaries. An agent whose robustness vector exhibits low variance and values close to its pre-novelty performance can be considered robust to novelty. Conversely, agents whose robustness vectors show large declines or variability are more sensitive to environmental perturbations. 

To summarize these trends visually, we construct a boxplot for each agent, aggregating their 𝑘 robustness values—across all 30 agents and 20 novelties in the IPD domain. Because these boxplots summarize postnovelty tournament performance, their interpretation in the paper is always tied back to the pre-novelty matrix rather than treated as self-sufficient evidence of performance decline. Robust agents are expected to have narrow boxplots centered around high scores, while vulnerable ones should show wide distributions or 

_Academia AI and Applications_ 

7 

10.20935/AcadAI8424 

2026, Vol 2 

consistent drops. Hence, these plots reveal which agents are consistently strong performers and which are brittle in the face of changing rules. We further complement this analysis with statistical tests (detailed in Section 2.4) to assess whether the observed changes are statistically significant. 

### **2.3. Global impact** 

While per-agent robustness focuses on individual agent responses to novelty, the _Global Impact_ metric is intended as a population-level descriptive measure of how strongly a novelty reorders the observed competitive landscape. This allows us to rank novelties by their systemic effects, identifying which ones induce the largest shifts in competitive dynamics. 

The rationale for this second metric is complementary to the first: two agents may each remain individually stable while a novelty still produces substantial reorganization across the broader interaction matrix, and conversely a novelty may strongly affect a few agents without globally reshaping the population. Measuring mean absolute matrix change therefore provides a direct summary of population-level disruption that is not reducible to any one agent’s trajectory. 

For a given novelty 𝑁𝑗, we construct two agent matrices: the baseline matrix **A**<sup>−</sup> (pre-novelty) and the noveltyspecific matrix **A**<sup>+</sup> 𝑗<sup>(post-novelty). Both matrices are of size 𝑛× 𝑛, where 𝑛is the number of agents. Because the</sup> diagonal entries are placeholders (set to 1.0), we focus only on the off-diagonal entries. Let Δ𝑗 denote the set of absolute differences in corresponding entries between these two matrices, as expressed in **Equation (2)** . 



<!-- Start of picture text -->
Δ𝑗 = �� A + 𝑗 (𝑖, 𝑚) − A −(𝑖, 𝑚)��𝑖≠𝑚�. (2)<br><!-- End of picture text -->

The global impact of novelty 𝑁𝑗 is then defined as the mean of these differences, expressed in **Equation (3)** . 



<!-- Start of picture text -->
1<br>Impact(𝑁𝑗) = 𝑛(𝑛−1) � � A + 𝑗 (𝑖, 𝑚) − A −(𝑖, 𝑚)�. (3)<br>𝑖≠𝑚<br><!-- End of picture text -->

This scalar value captures the average perturbation induced by novelty 𝑁𝑗 across all agent match-ups. A higher global impact score implies that the novelty substantially alters relative agent performance, whereas a lower score suggests the novelty has little systemic effect. 

Together with the per-agent robustness results, the global impact metric provides a dual perspective on the effects of novelty—one agent-centric, the other system-centric—enabling a richer characterization of robustness in adversarial open-world environments. 

### **2.4. Experimental setup** 

To evaluate the robustness of strategies in zero-sum open worlds, we implemented a simulation-based experimental framework across our two target domains. In both domains, we adhere to a methodology of fixed-strategy evaluation under environmental perturbation. 

Our experimental protocol is deliberately focused on novelties that alter game rules, payoff semantics, or action constraints rather than perturbations confined to the input space. In that sense, the study is complementary to robustness benchmarks centered on adversarial examples in perception systems, out-of-distribution detection, or broader transfer and generalization benchmarks in simulated environments. Those benchmark families 

_Academia AI and Applications_ 

8 

10.20935/AcadAI8424 

2026, Vol 2 

typically ask whether a policy or model remains effective when observations, tasks, or deployment conditions shift, whereas our emphasis is on the more structural question of how fixed strategic behavior degrades when the rules of the interactive environment itself are changed [21, 35–42]. 

This distinction is especially important for competitive settings. A strategy may be robust to noisy observations yet remain brittle when payoff incentives are reordered, when legal actions are removed, or when the semantics of winning hands are changed. Our methodology is therefore intended not as a replacement for existing robustness evaluations, but as a benchmark layer for open-world settings in which the environment’s governing rules mutate after deployment. 

### **2.4.1. Iterated prisoner’s dilemma (IPD) setup** 

In the IPD domain, we utilized the Axelrod Python library, a recognized benchmark for reproducible gametheoretic research [28] that is available at [43]. This repository consists of a library of over 200 agents with different strategies based on which the agent decides to either cooperate or defect. We cloned and modified this repository to allow for injection of novelties, and to facilitate calculation of average tournament scores for agents when they play against each other. 

We selected a diverse cohort of 30 agents representing a wide spectrum of strategic logic, including classic Titfor-Tat variants, stochastic players, and memory-intensive retaliatory strategies [44, 45]. Technical descriptions for each of these agents can be found in **Table S1** and **Table S2** in **supplementary material S1** . For each agent pair, we conducted tournaments consisting of 100 rounds of the game. Across 20 simulated novelty scenarios ( **Table 1** ), we systematically modified the payoff matrix {𝑅, 𝑆, 𝑇, 𝑃} from the baseline configuration ( **Figure 1** ) [46]. These modifications succinctly describe how the game environment transforms, helping us understand the effects of novelty on player performance and the impact of their respective strategies on the score. A systematic way to represent all the agent vectors is to construct an agent matrix **A** = 𝐴× 𝐴. **Figure 2** illustrates this representation for the pre-novelty IPD tournaments. 

### **2.4.2. Heads-up poker setup** 

In the Poker domain, we developed a custom heads-up Texas Hold’em environment. Our agent library for Poker consists of 10 distinct strategies, described in **Table 2** . These include rule-based heuristic agents (e.g., Raise, Call), threshold-driven aggression models (e.g., Call-AT, Raise-Aggressive), and more complex baseline players (Background V1 and V2) that maintain multi-stage betting policies across pre-flop, flop, turn, and river rounds. Specifically, according to each phase (pre-flop, flop, turn, and river), agents have different strategies. Only background agents V1 and V2 have strategies in turn and river rounds; the other agents, in both turn and river rounds, use the same strategies as in the flop round. Detailed descriptions of these strategies across different rounds are provided in **Table S3** , **Table S4** and **Table S5** in **supplementary material S2** . Summary descriptions are provided in **Table 3** and **Table 4** . 

_Academia AI and Applications_ 

9 

10.20935/AcadAI8424 

2026, Vol 2 

**Table 1.** A summary of novelties considered in the Iterated Prisoner’s Dilemma (IPD) experimental study. 

|**Novelty ID**|**R**<sup>′</sup>|**S**<sup>′</sup>|**T**<sup>′</sup>|**P**<sup>′</sup>|**Notes**|
|---|---|---|---|---|---|
|_Default_|_R = 6_|_S = 0_|_T = 10_|_P = 1_||
|1|R×100|S×100|T×100|P×100|All values multiplied by 100|
|2|R×10|S×10|T×10|P×10|All values multiplied by 10|
|3|R×10|0|T×100|6|Inequality still remains (𝑇> 𝑅> 𝑃> 𝑆) but values have been<br>randomly changed|
|4|1|0|10|6|𝑃> 𝑅and the inequality now becomes𝑇> 𝑃> 𝑅> 𝑆|
|5|1|10|0|6|Inequality is reversed to𝑇< 𝑅< 𝑃< 𝑆|
|6|6|10|0|1|𝑇< 𝑃< 𝑅< 𝑆|
|7|6000|20|1|10,000|𝑇< 𝑆< 𝑅< 𝑃|
|8|60|20,000|1|100|𝑇< 𝑅< 𝑃< 𝑆|
|9|60|20,000|20,000|60|𝑅= 𝑃< 𝑇= 𝑆|
|10|60,000|20|20|60,000|𝑅= 𝑃,𝑇= 𝑆and𝑃≫𝑇|
|11|10|1|1|10|𝑅= 𝑃> 𝑇= 𝑆|
|12|100|100|100|100|𝑅= 𝑃= 𝑇= 𝑆|
|13|10|10|1000|1000|𝑅= 𝑆and𝑇= 𝑃|
|14|10|1000|10|1000|𝑅= 𝑇and𝑆= 𝑃|
|15|1000|1000|10|1000|𝑅= 𝑆= 𝑃> 𝑇|
|16|1000|10|1000|1000|𝑅= 𝑇= 𝑃> 𝑆|
|17|10|1000|1000|1000|𝑆= 𝑃= 𝑇> 𝑅|
|18|1000|1000|1000|10|𝑅= 𝑆= 𝑇> 𝑃|
|19|8520|0|1011|102|𝑅> 𝑇> 𝑃> 𝑆|
|20|6|15,200|1110|1|𝑆> 𝑇> 𝑅> 𝑃|



**Table 2.** Summary of key strategic elements of the implemented Poker agents. 

|**Agent**|**Strategic summary**|
|---|---|
|Raise|Doubles previous bet if cash allows; aggressive bias.|
|Call|Matches any bet; passive persistence.|
|Random|Stochastic action selection (fold, call, raise, all-in).|
|Call-AT/Raise-AT|Conditioned on hole card strength (7–7+ or 10-A combinations).|
|Raise-Aggressive|Multiplies previous bet by 10 for strong hole cards.|
|Call-TopPair|Restricted to high-face hole cards (Jack to Ace).|
|Call-Flop|Post-flop specialist; calls only on pairs or suit matches.|
|Background V1/V2|Categorical risk management; multi-stage policies for turn and river.|



_Academia AI and Applications_ 

10 

10.20935/AcadAI8424 

2026, Vol 2 

**Table 3.** Poker pre-flop round strategies. 

|**ID**|**Agent**|**Pre-flop round description**|
|---|---|---|
|1|Raise|If agent has amount of cash larger than twice of the previous bet, it would raise this amount.|
|2|Call|If agent has amount of cash larger or equal to the previous bet on the table, it calls that amount.|
|3|Random|The agent takes random actions if those actions are allowable during the current phase.|
|4|Call-AT|The agent would call only if it gets a pair between 7 and Ace, or 10-Ace combinations.|
|5|Raise-AT|The agent would double the previous bet only if it gets high-value hole cards.|
|6|Raise-Aggressive|The agent raises the bet aggressively (10×) for strong hole cards.|
|7|Call-TopPair|The agent calls only for hole cards between Jack and Ace.|
|8|Call-Flop|The agent calls only for pairs between 7 and Ace, or 10-Ace combinations.|
|9|Background V1|Categorical percent limits for betting based on hole card strength.|
|10|Background V2|Strategy for pre-flop round is same as agent V1.|



**Table 4.** Poker flop round strategies. 

|**ID**|**Agent**|**Flop round description**|
|---|---|---|
|1|Raise|Doubles the bet on the table if cash allows. Folds if opponent goes all-in.|
|2|Call|Calls with the bet on the table. Folds if opponent goes all-in.|
|3|Random|Takes random allowable actions.|
|4|Call-AT|Calls with the bet on the table. Folds if opponent goes all-in.|
|5|Raise-AT|Doubles the bet on the table. Folds if opponent goes all-in.|
|6|Raise-Aggressive|Raises the bet 10 times. Folds if opponent goes all-in.|
|7|Call-TopPair|Calls with the bet on the table. Folds if opponent goes all-in.|
|8|Call-Flop|Calls only if current hands have≥3cards with same values or same suits.|
|9|Background V1|All-in if in top 1–3 pairs. Strategic folding under specific thresholds.|
|10|Background V2|Strategy for flop round is same as agent V1.|



For each novelty injection, we simulated 1000 hands per agent pairing to ensure statistical stability in the face of card-draw stochasticity. We implemented five rule-based novelties, detailed further in **Table S6** in **supplementary material S2** and enumerated briefly below: 

- Exchange Hand: Hands are moved between active players before showdown. 

- Reorder Hand Ranking: Shuffles the hierarchy of hands (e.g., High Card beats Full House). 

- Reorder Number Ranking: Shuffles individual card values (e.g., 5 beats Ace). 

- Royal Texas: Limits the deck to cards with values 10 and above. 

- Action Constraints: Restricts actions to Call/Fold (pre-flop) or All-in/Fold (flop). 

_Academia AI and Applications_ 

11 

10.20935/AcadAI8424 

2026, Vol 2 

These novelties are injected into the Poker simulator to characterize the robustness of strategies under out-of-distribution rule mutations. Because only five Poker novelties are included in the present study, we treat that domain as a deliberately limited exploratory testbed rather than as an exhaustive robustness benchmark. 

### **2.4.3. Significance analysis protocol** 

To quantify the significance of the observed shifts in performance, we employed a one-sample 𝑡-test for each agent across the injected novelties as an exploratory diagnostic rather than as a definitive inferential claim about a well-specified population distribution. The null hypothesis assumes that the mean per-agent robustness score under novelty is statistically indistinguishable from the baseline performance. Because the novelty scenarios are hand-crafted and finite, these tests should be interpreted cautiously; they are used here to flag large departures from baseline, not to establish universal generalization guarantees. This limitation is especially salient in the Poker domain, where only five novelty conditions are analyzed. Accordingly, throughout the paper we treat the statistical outputs as supporting context for descriptive comparisons rather than as the primary basis for broad claims about robustness in unseen novelty distributions. We evaluated these tests at 95% and 99% confidence levels to identify strategies with significant deviations from their expected performance. All simulations were conducted using NumPy 1.21.0, SciPy 1.7.0, and Matplotlib 3.4.2, standard stable releases as of mid-2021. 

## **3. Results** 

### **3.1. Iterated prisoner’s dilemma** 

**Figure 3** presents the distribution of per-agent robustness across the 30 evaluated agents, where each box plot represents the performance variance of a specific agent across 20 distinct novelty scenarios. We observe substantial heterogeneity in agent performance, indicating that an agent’s architectural design and strategy significantly dictate its capacity to maintain performance in unforeseen environments. This variability is most pronounced in baseline strategies such as the pure Cooperator and Defector, which exhibit the highest variance, with robustness values spanning a wide range from approximately 0.35 to 0.65. This suggests that these simplistic strategies are highly sensitive to the specific nature of the environmental novelty. 

The tabulated statistics in **Table S7** in **supplementary material S3** sharpen this interpretation. TitForTat and AdapTitforTat have zero interquartile range, while Appeaser has an interquartile range of only 0.005, making them the most stable IPD strategies in the present novelty set. At the opposite extreme, Defector and Competitor have interquartile ranges of 0.285 and 0.275 respectively, confirming that the largest boxes in **Figure 3** correspond to the least stable policies. The same appendix also clarifies baseline-relative movement: Competitor and DefHunter improve from default scores of 0.330 and 0.370 to median post-novelty values of 0.500, whereas Defector, HardProber, HandShake, and Grudger all fall from default values above 0.600 toward the same median of 0.500. This pattern makes the figure easier to read numerically and reinforces the broader point that novelty compresses many strategies toward the population center while preserving major differences in variability. 

The three illustrative novelties in **Figure 4** , **Figure 5** and **Figure 6** help interpret this dispersion. Novelty 1 produces essentially no change because it preserves the ordinal incentive structure of the original game, so agents that encode reciprocal or retaliatory behavior encounter the same strategic environment despite the rescaling of raw payoffs. Novelty 9 collapses meaningful strategic distinctions by making the key outcome categories payoff-equivalent, thereby forcing the entire population toward the same average score. Novelty 20 does the 

_Academia AI and Applications_ 

12 

10.20935/AcadAI8424 

2026, Vol 2 

opposite: by reversing a central incentive relation, it rewards agents whose policies are already biased toward cooperation and penalizes agents that are tuned to exploit the canonical temptation-to-defect regime. Taken together, these cases show that robustness in IPD is governed not just by absolute payoff magnitudes, but by whether a novelty preserves, erases, or reverses the strategic ordering on which a policy implicitly relies. 



**Figure 3.** Distribution of per-agent robustness values for 30 agents. Each box plot summarizes the distribution of robustness metrics calculated across 20 distinct novelty scenarios. **Table S7** in **supplementary material S3** tabulates supporting quantitative data underlying the figure. 



**Figure 4.** Post-novelty payoff matrix under Novelty 1 (Linear Scaling), demonstrating invariant agent performance compared to the baseline. 

_Academia AI and Applications_ 

13 

10.20935/AcadAI8424 

2026, Vol 2 



**Figure 5.** Post-novelty payoff matrix under Novelty 9 (𝑅= 𝑃, 𝑆= 𝑇), where strategy convergence leads to uniform payoffs across the agent population. 



**Figure 6.** Post-novelty payoff matrix under Novelty 20 (𝑆> 𝑇), illustrating the performance advantage of cooperative strategies in a modified incentive landscape. 

Conversely, more sophisticated strategies like Tit-for-Tat and its variants demonstrate remarkably narrow distributions, suggesting a high degree of consistency and reliable robustness across diverse novelty conditions. Other agents, such as Punisher, Inverse Punisher, and Adapter Brief, occupy a middle ground; while they exhibit greater variance than Tit-for-Tat, their robustness remains considerably more stable than that of the pure 

_Academia AI and Applications_ 

14 

10.20935/AcadAI8424 

2026, Vol 2 

Cooperator or Defector. Collectively, these results underscore a central finding of this study: the choice of agent strategy is a critical determinant of system robustness. The ability to navigate novelty that was not explicitly anticipated during the design phase is not a uniform trait but is instead strongly modulated by the agent’s underlying strategic logic. A pragmatic interpretation or application of this finding is that different agents will require different degrees of adaptation to novelties, at least on average, and this should be taken into consideration when designing a novelty adaptation system. 

In terms of statistical significance, analysis of the per-agent robustness values across the 20 novelty scenarios reveals that the majority of the population was affected by the environmental shifts. Out of the 30 agents evaluated, 27 exhibited significant changes in robustness at the 99% confidence level, while one agent showed significance at the 95% confidence level. In contrast, the Appeaser and AdapTitForTat agents did not exhibit statistically significant shifts in their post-novelty robustness, indicating a unique level of invariance to the introduced novelty scenarios. 

The impact of specific environmental modifications is further illustrated through the agent interaction matrices in **Figure 4** , **Figure 5** and **Figure 6** . 

Novelty 1 represents a linear scaling of the default pre-novelty payoff matrix, where each value is multiplied by a factor of 100. Since this transformation preserves the relative incentives and the Nash equilibrium of the underlying game, it is expected to have no functional effect on agent behavior. Indeed, the average scores in the post-novelty phase remain identical to those in the pre-novelty baseline, as shown in the interaction matrix in **Figure 4** . 

In Novelty 9, the payoff structure is modified such that 𝑅= 𝑃 and 𝑆= 𝑇. Under these conditions, the rewards for cooperation and defection are equalized, rendering the choice of strategy irrelevant to the resulting payoff. Consequently, all agents receive an identical average score of 0.5 regardless of their strategic orientation, a result clearly visible in the uniform distribution shown in **Figure 5** . 

Novelty 20 introduces a fundamental shift in the game’s incentive structure by setting 𝑆> 𝑇 while maintaining 𝑅 > 𝑃. By reversing the traditional inequality between the “sucker’s payoff” (𝑆) and the “temptation to defect” (𝑇), cooperation is transformed into the dominant strategy. As shown in **Figure 6** , agents that exhibit a higher propensity for cooperation achieve significantly higher scores in this environment compared to those favoring defection. 

**Figure 7** presents the global impact of each novelty, aggregated across the entire agent population. In contrast to the per-agent robustness distribution shown in **Figure 3** , which highlights how different agents respond to environmental shifts, this figure illustrates how the specific nature of the novelty itself dictates the magnitude of the disruption. Here, the x-axis represents each of the 20 distinct novelty scenarios, while the y-axis indicates the resulting global impact value. 

We observe that the choice of novelty is a critical factor in determining the overall impact on the system. For instance, novelties 1, 2, and 3 exhibit minimal impact, suggesting that these specific environmental modifications do not fundamentally alter the strategic landscape or agent performance. Conversely, novelties 5-8, 14, 15, and 20 result in high global impact, representing scenarios where the agents’ pre-existing strategies are significantly challenged. Other modifications, such as novelties 10, 11, 17, and 18, result in moderate impact levels. While the standard errors are discernible, they are notably narrower than the wide variance observed in the per-agent robustness boxes. These findings parallel our observations regarding agent strategy: just as the choice of agent 

_Academia AI and Applications_ 

15 

10.20935/AcadAI8424 

2026, Vol 2 

significantly influences robustness, the specific characteristics of the novelty itself are a primary determinant of whether a global impact is observed across the population. 



**Figure 7.** The global impact of each novelty in the IPD domain (with standard errors). Supporting data is tabulated in **Table S8** in **supplementary material S4** . 

**Table S8** in **supplementary material S4** makes these rankings explicit. The single most disruptive IPD novelty is novelty 6 (global impact 0.210), followed closely by novelty 15 (0.205), novelties 5, 8, and 14 (all 0.200), novelty 7 (0.190), and novelty 20 (0.185). By contrast, novelty 1 has exactly zero impact, while novelties 2, 3, 13, 16, and 19 remain at or below 0.010. These tabulated values support the interpretation that the highest-impact cases are not arbitrary fluctuations but a coherent cluster of payoff reorderings that materially restructure the incentive landscape, whereas affine rescalings or near-equivalent transformations leave the tournament hierarchy almost unchanged. 

### **3.2. Texas hold’em heads-up poker** 

The pre-novelty interaction matrix in **Figure 8** establishes the baseline performance of the ten Poker agents. We observe that agent efficacy is highly dependent on the specific opponent being faced. For instance, the background agent V1 generally maintains a cash ratio between 0.46 and 0.56 against most opponents, indicating relatively balanced matches; however, it exhibits a significant performance dip when playing against player_random, where the ratio drops to 0.24. A similar trend is evident for background agent V2, which remains within the 0.45 to 0.55 range across the majority of its match-ups but also struggles against player_random. In contrast, agents employing more extreme fixed strategies, such as player_call and player_raise, demonstrate high volatility, with cash ratios deviating substantially from the evenly matched baseline of 0.5 depending on the opponent’s propensity to fold or remain in the pot. 

_Academia AI and Applications_ 

16 

10.20935/AcadAI8424 

2026, Vol 2 



**Figure 8.** Pre-novelty interaction matrix for Poker, showing the baseline cash ratio between agents. 

The distribution of per-agent robustness across the ten Poker agents is captured in **Figure 9** . Similar to the patterns observed in the IPD domain, there is significant variation in how individual Poker strategies tolerate environmental novelty. Strategies such as player_call and player_raise exhibit high sensitivity to rule changes, with robustness values ranging from 0.45 to 0.55 and possessing large variance. This suggests that the performance of these simplistic betting strategies is highly contingent on the specific structural nature of the novelty introduced. 

**Table S9** in **supplementary material S5** provides a more direct numerical summary of this figure. The two most variable Poker agents are player_raise and player_call, with interquartile ranges of 0.110 and 0.090 and total ranges of 0.22 and 0.23 respectively, substantially larger than those of the background agents. In contrast, background_agent_V1 and background_agent_V2 each have interquartile range 0.020, while player_random has the highest median post-novelty robustness at 0.560 with a comparatively narrow interquartile range of 0.030. These table-based summaries therefore confirm that the visual spread in **Figure 10** is concentrated in a small subset of brittle heuristic agents rather than being distributed evenly across the full Poker population. 

_Academia AI and Applications_ 

17 

10.20935/AcadAI8424 

2026, Vol 2 



**Figure 9.** Distribution of per-agent robustness for ten Poker agents. Each box plot summarizes performance across five distinct novelty scenarios. 



**Figure 10.** Post-novelty cash ratio matrix under the “exchange hand” novelty scenario. 

_Academia AI and Applications_ 

18 

10.20935/AcadAI8424 

2026, Vol 2 

Conversely, more sophisticated or specialized agents, including raise_AT and raise_aggressive, maintain remarkably narrow robustness distributions, indicating a consistent performance profile across diverse novelty conditions. This trend is even more pronounced for the background agents and the random player, where the robustness values remain constrained to a very limited range. Notably, the random player achieves the highest average per-agent robustness. This finding, while potentially counterintuitive, reflects the inherent difficulty for rule-based or hand-ranking novelties to systematically degrade a strategy that lacks a deterministic or patterned response, thereby making it more invariant to specific environmental disruptions than more rigid agents. 

The post-novelty matrices support the interpretation that the more disruptive Poker novelties are those that directly invalidate simple action heuristics. In particular, exchanging hands before showdown and imposing allin/fold constraints at the flop remove or distort the link between local betting rules and ultimate reward, which disproportionately affects agents such as player_call and player_raise that rely on stable action semantics. By contrast, the lower-impact novelties preserve more of the original decision flow, so they perturb relative rankings less severely. Within the scope of our five novelties, the random player’s comparatively high robustness is therefore most naturally read as invariance to rule-specific failures rather than as evidence that random play is generally strong; the paper supports the narrower claim that highly specialized fixed heuristics can become liabilities when the semantics of the environment shift. 

The disparate impacts of specific novelty types are further evidenced in the post-novelty cash ratio matrices illustrated in **Figure 10** , **Figure 11** , **Figure 12** , **Figure 13** and **Figure 14** . Parallel to our findings in the IPD domain, the precise nature of the environmental perturbation dictates the resulting competitive landscape. For instance, the “exchange hand” novelty ( **Figure 10** ) primarily disrupts the performance of simple strategies like player_call and player_raise, suggesting that hand-swapping mechanics specifically penalize rigid betting patterns. 

In contrast, the “reorder hand rank” ( **Figure 11** ) and “reorder number rank” ( **Figure 12** ) scenarios exhibit a more muted impact relative to the baseline, though they still induce noticeable shifts for player_raise. The “Royal Texas” novelty ( **Figure 13** ) presents a markedly different matrix structure, as the truncation of the deck alters the probabilistic foundations of the game, thereby favoring agents whose strategies align with the higher hand densities. Collectively, these results emphasize that robustness is not merely a function of the agent’s logic, but is deeply intertwined with the specific rules being modified. The interaction between agent architecture and novelty type determines the extent to which a competitive hierarchy is preserved or overturned. 

The global impact of the five Poker novelties is summarized in **Figure 15** . In contrast to the IPD domain, where numerous novelties induced significant population-wide disruption, the Poker novelties generally exhibit relatively low global impact. The “exchange hand” and “All-in/fold at flop round” novelties are the primary exceptions, with global impact values of approximately 0.09 and 0.07, respectively. These scenarios also demonstrate higher variance, though the results remain statistically meaningful. The remaining three novelties—reorder hand rank, reorder number rank, and Royal Texas—show markedly lower impact, suggesting that the agent population is more resilient to these specific mechanical shifts. This difference between domains may be a consequence of the larger agent and novelty pools evaluated in the IPD experiments; it is plausible that a broader search space of Poker novelties would reveal a similar spectrum of high-impact disruptions. However, within the scope of these five injections, only the hand exchange and flop round constraints represent moderate to high disruptions to the competitive equilibrium. 

_Academia AI and Applications_ 

19 

10.20935/AcadAI8424 

2026, Vol 2 

Taken together with **Table S9** in **supplementary material S5** , these Poker results support a more precise conclusion than the figures alone convey: the highest-impact novelties are the ones that sever the usual mapping between local betting heuristics and final reward, and the agents that suffer most are precisely the fixed policies whose decision rules are most tightly coupled to those standard semantics. This is why the exchange-hand and flop-constraint novelties stand out globally, while the milder rule reorderings leave the more conservative or stochastic agents comparatively close to baseline. 



**Figure 11.** Post-novelty cash ratio matrix under the “reorder hand rank” novelty scenario. 

_Academia AI and Applications_ 

20 

10.20935/AcadAI8424 

2026, Vol 2 



**Figure 12.** Post-novelty cash ratio matrix under the “reorder number rank” novelty scenario. 



**Figure 13.** Post-novelty cash ratio matrix under the “Royal Texas” novelty scenario. 

_Academia AI and Applications_ 

21 

10.20935/AcadAI8424 

2026, Vol 2 



**Figure 14.** Post-novelty cash ratio matrix under the “All-in/fold at flop round” novelty scenario. 



**Figure 15.** The global impact of each novelty in the Poker domain (with standard errors). 

_Academia AI and Applications_ 

22 

10.20935/AcadAI8424 

2026, Vol 2 

## **4. Discussion** 

The results presented in this work demonstrate that agent robustness is not a uniform trait but a highly context-dependent property that varies significantly across different classes of novelty. While our matrixbased methodology provides a rigorous framework for quantifying these effects, several limitations must be acknowledged. First, our study is confined to two-player zero-sum games. While IPD and Poker represent diverse information structures, it remains to be seen how these metrics scale to multi-agent cooperative or mixed-motive environments where the conservation of utility does not hold [47]. In such settings, a novelty might not just shift performance but fundamentally alter the social welfare properties of the system. 

A further implication of our novelty design is that the perturbations can be interpreted as stylized surrogates for several real-world failures of environmental assumptions. In autonomous driving, a rule change in the environment may correspond not only to altered traffic regulations [48, 49] but also to sensor degradation or lane-marking failures that effectively change which actions are safe or available to the deployed policy. In cyber-security games, analogous novelties arise when an adversary changes the payoff structure by shifting attack costs, revealing deceptive signals, or introducing new constraints on defensive actions. In algorithmic trading or other competitive decision systems, altered market microstructure, delayed signals, or exchangespecific rule changes can similarly invalidate heuristics that were tuned to a previously stable reward structure. Our experiments do not reproduce those application domains directly, but they do provide a controlled way to study what happens when a strategy remains fixed while the operational semantics of the environment mutate. 

This perspective also helps interpret the generalizability of the findings. The paper does not claim that a particular payoff perturbation in IPD or a particular hand-ranking novelty in Poker maps one-to-one onto a deployment scenario. Rather, the claim is that these novelties instantiate broader categories of open-world disruption: changed incentives, changed action constraints, and changed outcome semantics. Observing substantial performance shifts under such controlled mutations strengthens the broader argument that robust deployment requires more than closed-world optimization, especially in adversarial settings where an opponent may exploit any mismatch between a strategy and the rules it implicitly assumes. 

Second, the novelties we injected were discrete and well-defined rule or payoff perturbations. In real-world open worlds, environmental changes may be continuous, gradual, or multi-faceted, making it difficult to pinpoint the exact onset or nature of the novelty. Furthermore, our analysis treats agents as black boxes with fixed strategies. This approach, while useful for establishing a baseline for the necessity of learning, does not account for the internal state representations or inductive biases that might make certain agents more naturally resilient than others. Our study is primarily descriptive rather than predictive; we can measure the impact of a novelty after the fact, but we lack a generative model to forecast how a previously unseen novelty will disrupt a specific strategic hierarchy without running the actual tournaments. 

## **5. Conclusions** 

In this paper, we characterized the robustness of fixed-strategy agents in zero-sum open worlds using a domain-agnostic analytical framework. By evaluating a large corpus of agents across varied novelties in both IPD and Poker, we demonstrated that even highly optimized strategies can exhibit surprising fragility when their environmental assumptions are violated. These findings serve as a strong empirical justification for the development of advanced open-world learning systems that go beyond simple detection to active characterization and adaptation. 

_Academia AI and Applications_ 

23 

10.20935/AcadAI8424 

2026, Vol 2 

Future research should expand this investigation along several critical dimensions. A primary requirement is the inclusion of significantly more domains, especially those involving Large Language Models (LLMs) and the more recent wave of agentic AI systems. One promising direction is to instantiate our framework in negotiation, debate, or game-playing environments mediated by language, where novelty could take the form of prompt hijacking, conflicting background knowledge, shifting conversational norms, or changes in the external tools and APIs that an agent is allowed to invoke. In such settings, the analogue of a rule mutation is not merely noisy input, but a change in the semantic contract that the agent assumes while planning and acting. 

A second direction is to move beyond purely fixed-strategy evaluation and study bounded online adaptation. For example, one could endow agents with limited opportunities to revise strategy after novelty detection and then analyze how adaptation speed, adaptation budget, or memory depth interacts with the initial robustness measures introduced here. This would connect descriptive robustness analysis with the practical question of whether agents that are initially brittle can nevertheless recover quickly enough to remain deployable. 

Furthermore, we aim to extend this work from a post hoc analysis toward a predictive and prescriptive paradigm. This includes developing methods to automatically identify the robustness of an agent before deployment and to predict the global impact of a novelty based on its mathematical or semantic distance from the original environment. Ultimately, the most significant challenge remains the modification prong of open-world learning: creating algorithms that can not only detect and characterize novelty in stochastic environments but also autonomously update an agent’s policy to mitigate performance degradation. Such advancements will be essential for deploying truly resilient autonomous systems in the unconstrained environments of the future. 

## **Acknowledgments** 

The authors acknowledge the use of the AI tool ChatGPT version 5.4 for minor writing-related paraphrasing and grammatical checking. All edits were carefully reviewed and validated by the authors to ensure accuracy, compliance with academic standards, and research integrity. The authors fully support Academia.edu Journals’ adherence to COPE guidelines on AI in publication ethics and confirm that this use has been managed responsibly and ethically. 

## **Funding** 

This research was sponsored by the Defense Advanced Research Projects Agency (DARPA) Science of Artificial Intelligence and Learning for Open-world Novelty (SAIL-ON) program under grant number W911NF2020003. 

## **Author contributions** 

Conceptualization, M.K.; methodology, M.K.; software, H.L. and S.T.; validation, S.T.; formal analysis, S.T.; investigation, M.K.; resources, M.K.; data curation, S.T. and H.L.; writing—original draft preparation, S.T. and M.K.; writing— review and editing, M.K.; visualization, S.T.; supervision, M.K.; project administration, M.K.; funding acquisition, M.K. All authors have read and agreed to the published version of the manuscript. 

_Academia AI and Applications_ 

24 

10.20935/AcadAI8424 

2026, Vol 2 

## **Conflict of interest** 

The authors declare that they have no competing interests, and that the funding sponsors played no role in the study’s conception, design, execution, or interpretation, or with the writing of this manuscript. 

## **Data availability statement** 

All data supporting the findings of this publication are available within this article and its supplementary materials. 

## **Supplementary materials** 

The supplementary materials are available at https://doi.org/10.20935/AcadAI8424. 

## **Publisher’s note** 

Academia.edu Journals stays neutral regarding jurisdictional claims in published maps and institutional affiliations. All claims expressed in this article are solely those of the authors and do not necessarily represent those of their affiliated organizations, or those of the publisher, the editors, and the reviewers. Any product that may be evaluated in this article, or claim that may be made by its manufacturer, is not guaranteed or endorsed by the publisher. 

## **Copyright** 

© 2026 copyright by the authors. This article is an open access article distributed under the terms and conditions of the Creative Commons Attribution (CC BY) license. 

## **References** 

1. Senator T. Science of artificial intelligence and learning for open-world novelty (sail-on). Arlington, VA, USA: DARPA; 2019. 

2. Boult TE, Cruz S, Dhamija AR, Gunther M, Henrydoss J, Scheirer WJ. Learning and the unknown: surveying steps toward open world recognition. Proc AAAI Conf Artif Intell. 2019; 33 (1): 9801–7. doi: 10.1609/aaai.v33i01.33019801 

3. Boult T, Grabowicz P, Prijatelj D, Stern R, Holder L, Alspector J, et al. Towards a unifying framework for formal theories of novelty. Proc AAAI Conf Artif Intell. 2021; 35 (17): 15047–52. doi: 10.1609/aaai.v35i17.17766 

4. Bulusu S, Kailkhura B, Li B, Varshney PK, Song D. Anomalous example detection in deep learning: a survey. IEEE Access. 2020; 8: 132330–47. doi: 10.1109/ACCESS.2020.3010274 

5. Killick R, Eckley I. Changepoint: an R package for changepoint analysis. J Stat Softw. 2014; 58 (3): 1–19. doi: 10.18637/jss.v058.i03 

_Academia AI and Applications_ 

25 

10.20935/AcadAI8424 

2026, Vol 2 

6. Pourpanah F, Abdar M, Luo Y, Zhou X, Wang R, Lim CP, et al. A review of generalized zero-shot learning methods. IEEE Trans Pattern Anal Mach Intell. 2022; 45 (4): 4051–70. doi: 10.1109/TPAMI.2022.3191696 

7. Xian Y, Lampert CH, Schiele B, Akata Z. Zero-shot learning—a comprehensive evaluation of the good, the bad and the ugly. IEEE Trans Pattern Anal Mach Intell. 2018; 41 (9): 2251–65. doi: 10.1109/tpami.2018.2857768 

8. Wang Y, Yao Q, Kwok JT, Ni LM. Generalizing from a few examples: a survey on few-shot learning. ACM Comput Surv CSUR. 2020; 53 (3): 1–34. doi: 10.1145/3386252 

9. Lakkaraju H, Kamar E, Caruana R, Horvitz E. Identifying unknown unknowns in the open world: representations and policies for guided exploration. Proc AAAI Conf Artif Intell. 2017; 31 (1): 2124–32. doi: 10.1609/aaai.v31i1.10821 

10. Kejriwal M, Kildebeck E, Shrivastava A. Designing artificial intelligence for open worlds. In: Proceedings of the AAAI Spring Symposium 2022; 21–23 March 2022; Virtual. 2022. Available from: https://usc-isi-i2.github.io /AAAI2022SS/ 

11. Heaven D. Why deep-learning AIs are so easy to fool. Nature. 2019; 574 (7777): 163–6. doi: 10.1038/d41586019-03013-5 

12. Marcus G. Deep learning: a critical appraisal. arXiv. 2018. doi: 10.48550/arXiv.1801.00631 

13. Kejriwal M, Thomas S. A multi-agent simulator for generating novelty in monopoly. Simul Model Pract Theory. 2021; 112: 102364. doi: 10.1016/j.simpat.2021.102364 

14. Cincotti A, Iida H, Yoshimura J. Refinement and complexity in the evolution of chess. In: Information sciences 2007. Singapore: World Scientific; 2007. p. 650–4. 

15. Berger ER, Dubbs A. Winning strategies in multimove chess (i, j). J Inf Process. 2015; 23 (3): 272–5. doi: 10.2197/ipsjjip.23.272 

16. Horner K. Polycraft team wins DARPA grant to lay groundwork for smarter AI. 2020. Available from: https: //news.utdallas.edu/science-technology/polycraft-world-darpa-2020/ 

17. Molineaux M, Dannenhauer D. An environment transformation-based framework for comparison of openworld learning agents. 2022. Available from: https://usc-isi-i2.github.io/AAAI2022SS/papers/SSS-22_pape r_49.pdf 

18. Musliner DJ, Pelican MJ, McLure M, Johnston S, Freedman RG, Knutson C. Openmind: planning and adapting in domains with novelty. In: Proceedings of the Ninth Annual Conference on Advances in Cognitive Systems; 15–18 November 2021; Virtual. 2021. p. 1–20. 

19. Parmar J, Chouhan S, Raychoudhury V, Rathore S. Open-world machine learning: applications, challenges, and opportunities. ACM Comput Surv. 2023; 55 (10): 1–37. doi: 10.1145/3561381 

20. Zhu F, Ma S, Cheng Z, Zhang X-Y, Zhang Z, Tao D, et al. Open-world machine learning: a review and new outlooks. arXiv. 2024. doi: 10.48550/arXiv.2403.01759 

21. Tu J, Li H, Yan X, Ren M, Chen Y, Liang M, et al. Exploring adversarial robustness of multi-sensor perception systems in self driving. In: Faust A, Hsu D, Neumann G, editors. Proceedings of the Conference on Robot Learning; 8–11 November 2021; London, UK. 2021. vol. 164. p. 1013–24. Available from: https://proceedings.ml r.press/v164/tu22a.html 

_Academia AI and Applications_ 

26 

10.20935/AcadAI8424 

2026, Vol 2 

22. Silver D, Hubert T, Schrittwieser J, Antonoglou I, Lai M, Guez A, et al. A general reinforcement learning algorithm that masters chess, shogi, and go through self-play. Science. 2018; 362 (6419): 1140–4. doi: 10.1126/science.aar6404 

23. Nashed S, Zilberstein S. A survey of opponent modeling in adversarial domains. J Artif Intell Res. 2022; 73: 277–327. doi: 10.1613/jair.1.12889 

24. Chernyavskiy A, Skrynnik A, Panov A. Applying opponent and environment modelling in decentralised multiagent reinforcement learning. Cogn Syst Res. 2025; 89: 101306. doi: 10.1016/j.cogsys.2024.101306 

25. Pinto V, Renz J, Xue C, Zhang P, Doctor K, Aha DW. Measuring the performance of open-world ai systems. In: Proceedings of the AAAI Conference on Artificial Intelligence, Designing Artificial Intelligence for Open Worlds; 21–23 March 2022; Virtual. 2022. 

26. Langley P. Constraints on theories of open-world learning. Washington, DC, USA: Association for the Advancement of Artificial Intelligence; 2022. 

27. Naudé W. Artificial intelligence vs COIVD-19: limitations, constraints and pitfalls. AI Soc. 2020; 35: 761–5. doi: 10.1007/s00146-020-00978-0 

28. Axelrod R. Effective choice in the prisoner’s dilemma. J Confl Resolut. 1980; 24 (1): 3–25. doi: 10.1177/002200278002400101 

29. Paterson A, Sanders C. Playing the player: a heuristic framework for adaptive poker ai. arXiv. 2025. doi: 10.48550/arXiv.2512.04714 

30. Zhuang R, Gupta A, Yang R, Rahane A, Li Z, Anumanchipalli G. Pokerbench: training large language models to become professional poker players. Proc AAAI Conf Artif Intell. 2025; 39: 26175–82. doi: 10.1609/aaai.v39i24.34814 

31. Jiang X, Cooper GF, Neill DB. Generalized amoc curves for evaluation and improvement of event surveillance. In: AMIA annual symposium proceedings. vol. 2009. Washington, DC, USA: American Medical Informatics Association; 2009. p. 281. 

32. Gamage C, Pinto V, Xue C, Stephenson M, Zhang P, Renz J. Novelty generation framework for ai agents in angry birds style physics games. In: Proceedings of the 2021 IEEE Conference on Games (CoG); 17–20 August 2021; Copenhagen, Denmark. 2021. p. 1–8. 

33. Goss SA, Steininger RJ, Narayanan D, Olivença DV, Sun Y, Qiu P, et al. Polycraft world ai lab (pal): an extensible platform for evaluating artificial intelligence agents. arXiv. 2023. doi: 10.48550/arXiv.2301.11891 

34. Zhang Y, Yang Q. An overview of multi-task learning. Natl Sci Rev. 2018; 5 (1): 30–43. doi: 10.1093/nsr/nwx105 

35. Hamon R, Junklewitz H, Sanchez Martin J. Robustness and explainability of artificial intelligence. Luxembourg: Publications Office of the European Union; 2020. p. 207. 

36. Drenkow N, Sani N, Shpitser I, Unberath M. A systematic review of robustness in deep learning for computer vision: mind the gap? arXiv. 2021. doi: 10.48550/arXiv.2112.00639 

37. Doorenbos L, Sznitman R, Márquez-Neila P. Data invariants to understand unsupervised out-of-distribution detection. In: Proceedings of the Computer Vision–ECCV 2022: 17th European Conference; 23–27 October 2022; Tel Aviv, Israel. Proceedings, Part XXXI. Cham, Switzerland: Springer; 2022. p. 133–50. 

_Academia AI and Applications_ 

27 

10.20935/AcadAI8424 

2026, Vol 2 

38. Erdil E, Chaitanya K, Karani N, Konukoglu E. Task-agnostic out-of-distribution detection using kernel density estimation. In: Uncertainty for safe utilization of machine learning in medical imaging, and perinatal imaging, placental and preterm image analysis: 3rd international workshop, UNSURE 2021, and 6th international workshop, PIPPI 2021, held in conjunction with MICCAI 2021, Strasbourg, France, 1 October 2021, Proceedings 3. Cham, Switzerland: Springer; 2021. p. 91–101. 

39. Shama Sastry C, Oore S. Detecting out-of-distribution examples with gram matrices. In: Proceedings of the International Conference on Machine Learning; 13–18 July 2020; Virtual. 2020. p. 8491–501. 

40. Gao R, Si Z, Chang Y, Clarke S, Bohg J, Fei-Fei L, et al. Objectfolder 2.0: a multisensory object dataset for sim2real transfer. In: Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition; 18–24 June 2022; New Orleans, LA, USA. 2022. p. 10598–608. 

41. Hofer S, Bekris K, Handa A, Gamboa JC, Mozifian M, Golemo F, et al. Sim2real in robotics and automation: applications and challenges. IEEE Trans Autom Sci Eng. 2021; 18 (2): 398–400. doi: 10.1109/tase.2021.3064065 

42. Kadian A, Truong J, Gokaslan A, Clegg A, Wijmans E, Lee S, et al. Sim2real predictivity: does evaluation in simulation predict real-world performance? IEEE Robot Autom Lett. 2020; 5 (4): 6670–7. doi: 10.1109/lra.2020.3013848 

43. Axelrod Project. Axelrod: iterated prisoner’s dilemma library. Available from: https://axelrod.readthedocs.io/ 

44. Press WH, Dyson FJ. Iterated prisoner’s dilemma contains strategies that dominate any evolutionary opponent. Proc Natl Acad Sci USA. 2012; 109 (26): 10409–13. doi: 10.1073/pnas.1206569109 

45. Li J, Hingston P, Kendall G. Engineering design of strategies for winning iterated prisoner’s dilemma competitions. IEEE Trans Comput Intell AI Games. 2011; 3 (4): 348–60. doi: 10.1109/tciaig.2011.2166268 

46. Mittal S, Deb K. Optimal strategies of the iterated prisoner’s dilemma problem for multiple conflicting objectives. IEEE Trans Evol Comput. 2009; 13 (3): 554–65. doi: 10.1109/tevc.2008.2009459 

47. Chen L, Deng P, Li L, Hu X. Mixed motivation driven social multi-agent reinforcement learning for autonomous driving. IEEE/CAA J Autom Sin. 2025; 12 (6): 1272–82. doi: 10.1109/jas.2025.125201 

48. Wang W, Wang L, Zhang C, Liu C, Sun L. Social interactions for autonomous driving: a review and perspectives. Found Trends Robot. 2022; 10 (3–4): 198–377. doi: 10.1561/2300000078 

49. Atakishiyev S, Salameh M, Yao H, Goebel R. Explainable artificial intelligence for autonomous driving: a comprehensive overview and field guide for future research directions. IEEE Access. 2024; 12: 101603–25. doi: 10.1109/access.2024.3431437 

_Academia AI and Applications_ 

28 

