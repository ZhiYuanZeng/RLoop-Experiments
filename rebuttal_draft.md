# RLoop Rebuttal Draft

## General Response

### 1. Clarification on Novelty & Comparison with Iterative Frameworks (Reviewer 51Ax, Reviewer ssec, Reviewer wGWK)

We thank the reviewers for noting the structural similarities with iterative frameworks. Below we detail the key distinctions with each line of related work:

**vs. STaR, ReST & iterative DPO/KTO (iterative offline RL)**:

- **Common structure**: STaR, ReST, and iterative DPO/KTO all belong to the same broad family—iterative offline RL—where each round collects trajectories or preferences (typically by sampling from a more-or-less fixed policy) and then applies an offline update (SFT, distillation, or DPO/KTO).
- **RLoop's contrast**: RLoop runs online RL as targeted search on hard problems, then offline consolidation (currently RFT). The online phase produces a sequence of evolving policies, which supports stronger trajectory search than repeatedly sampling from a comparatively static policy.
- **Advantage of RLoop**: Online RL shares updates across the batch, helping current hard problems; iterative offline RL relies on sample-and-filter under a near-static policy, with weak in-collection cross-task transfer—less sample-efficient for rare successes.
- **Compatibility note**: RLoop is compatible with DPO-style consolidation—the RFT step can be replaced by DPO if we collect positive/negative pairs from RL trajectories.

**vs. LUFFY (interleaving SFT & RL with external demonstrations)**:

- LUFFY interleaves SFT and RL (effectively combining on‑policy and off‑policy RL) but relies on external expert demonstrations to anchor the policy and improve reward‑model alignment.
- RLoop is a fully self‑improving framework that requires no external demonstrations. It uses the short RL phase as a trajectory generator to discover solutions on hard problems, then consolidates them via RFT—creating its own expert data iteratively.

**vs. Iterative Regularized Policy Optimization (IRPO, mentioned by Reviewer ssec)**:
We acknowledge the structural similarity: both IRPO and RLoop employ iterative frameworks that alternate between policy improvement and regularization/consolidation. However, their core objectives, mechanisms, and requirements differ substantially:

- **Objective & Problem Focus**: IRPO aims to regularize policy updates using pre‑existing imperfect demonstrations, typically in the context of general policy optimization. RLoop is specifically designed to address RLVR's challenge of catastrophic forgetting and gradient instability.
- **Data Dependency**: IRPO requires pre‑existing imperfect demonstrations as regularization anchors. RLoop is fully self‑improving—it generates its own expert trajectories via RL‑driven search on hard problems, then consolidates them through explicit RFT, requiring no external demonstration set.
- **Mechanistic Design**: IRPO iteratively uses the RL‑improved policy to sample and update the demonstration dataset (SFT data), incurring additional sampling costs at each iteration. RLoop, by contrast, collects and filters trajectories already generated during the RL process itself, requiring no extra sampling beyond the RL exploration. This design makes RLoop more efficient while simultaneously leveraging the diversity of policies across RL steps to construct a richer expert dataset.
- **Diagnostic Contribution**: RLoop introduces learning/forgetting/similarity matrices (Figure 2) as a novel diagnostic tool to visualize and analyze "RL overfitting" in RLVR, providing insights that are orthogonal to IRPO's regularization framework.

**Core distinctions of RLoop**:

1. **Diagnostic Contribution**: RLoop introduces learning/forgetting/similarity matrices (Figure 2)—the systematic visualization tool to diagnose “RL overfitting” in RLVR.
2. **Problem‑Specific Design**: RLoop is engineered to solve RLVR's unique challenge (catastrophic forgetting & gradient instability).
3. **Mechanistic Innovation**: RLoop is fully self‑improving (no external data needed), collects high‑quality trajectories directly from the RL process (no extra sampling cost), and exploits policy diversity across RL steps for richer data.

Thus, RLoop's novelty lies in its diagnostic insight and tailored solution to a previously unanalyzed problem in RLVR, not merely its iterative structure.

### 2. Generalization to Other Models and Algorithms (Reviewer ssec, Reviewer 5j5x, Reviewer wGWK)

Reviewers asked whether our conclusions hinge on Qwen-2.5-7B-Math and DAPO alone. We note that some high-impact recent LLM RL papers—including DAPO and VAPO—anchor their main results on a single model and RL recipe, which matches common practice in the area. We agree that additional models and RL settings would make the empirical case more solid; accordingly, we attempted the same DAPO-17k RL setup on Llama-3-8B, but this run failed to train: the dataset is too difficult for this initialization, rewards are almost always negative, and policy entropy collapses to near zero within the first few dozen steps. We therefore ran a controlled preliminary comparison on Qwen3-1.7B (same task setting, evaluated on AIME 2024 validation set) to test whether RLoop improves *training stability* relative to vanilla DAPO.

For transparency, we provide the raw checkpoint-level results below.

DAPO baseline (Qwen3-1.7B, DAPO-17k):


| step | acc@32              | entropy             |
| ---- | ------------------- | ------------------- |
| 20   | 0.3697916666666667  | 0.30692043900489807 |
| 40   | 0.3802083333333333  | 0.3498833179473877  |
| 60   | 0.3958333333333333  | 0.4156273305416107  |
| 80   | 0.3729166666666667  | 0.4694676101207733  |
| 100  | 0.35833333333333334 | 0.5499626398086548  |
| 120  | 0.34270833333333334 | 0.6155085563659668  |
| 140  | 0.32708333333333334 | 0.6473968625068665  |
| 160  | 0.3104166666666667  | 0.7128324508666992  |
| 180  | 0.30416666666666664 | 0.7171280384063721  |
| 200  | 0.30625             | 0.7750735878944397  |
| 220  | 0.31145833333333334 | 0.7820107340812683  |
| 240  | 0.27708333333333335 | 0.7987915873527527  |
| 260  | 0.27708333333333335 | 0.8353490233421326  |
| 280  | 0.296875            | 0.821168065071106   |
| 300  | 0.27395833333333336 | 0.8617227673530579  |
| 320  | 0.2604166666666667  | 0.8823750615119934  |
| 340  | 0.265625            | 0.9176796078681946  |
| 360  | 0.26875             | 0.9235664010047913  |
| 380  | 0.215625            | 0.9867187142372131  |
| 400  | 0.20729166666666668 | 1.0451107025146484  |
| 420  | 0.23854166666666668 | 1.0497496128082275  |
| 440  | 0.196875            | 1.0054025650024414  |
| 460  | 0.18229166666666666 | 1.0397933721542358  |
| 480  | 0.15625             | 1.0999674797058105  |
| 500  | 0.17395833333333333 | 1.1323976516723633  |


**RLoop (round 1, Qwen3-1.7B, DAPO-17k):**


| step | acc@32              | entropy            |
| ---- | ------------------- | ------------------ |
| 20   | 0.3489583333333333  | 0.6218180060386658 |
| 40   | 0.3489583333333333  | 0.7365626692771912 |
| 60   | 0.3927083333333333  | 0.7368864417076111 |
| 80   | 0.3697916666666667  | 0.7688796520233154 |
| 100  | 0.3625              | 0.722344696521759  |
| 120  | 0.38229166666666664 | 0.7805007696151733 |
| 140  | 0.3958333333333333  | 0.7593876123428345 |


Experimental setup details: For this preliminary comparison, we used trajectories from the baseline's first 200 steps, sorted problems by success rate (lowest to highest), and selected 10k samples for RFT. To expedite the rebuttal experiments, we used a smaller batch size of 128 while keeping all other hyperparameters consistent with the original Qwen-2.5-Math-7B setup.

Trend analysis (from raw checkpoints):

- Matched window (steps 20–140) on acc@32: baseline drops from 0.3698 to 0.3271 after an early peak at step 60, while RLoop rises from 0.3490 to 0.3958 and reaches its peak at step 140.
- Entropy dynamics: baseline entropy increases faster in the matched window (0.3069 → 0.6474) and keeps rising to 1.1324 by step 500, while RLoop grows more moderately over steps 20–140 (0.6218 → 0.7594) without the same long-horizon divergence signal.

Overall, these checkpoint-level trends indicate that RLoop provides more stable optimization behavior than vanilla DAPO in the currently available runs. We are continuing longer runs and additional model/algorithm settings and will report complete results in the revision/camera-ready.

---

## Reviewer 51Ax

**Q1: Why choose ACC as a proxy for selecting data for SFT instead of diversity? Ablation on metrics?**  
Thank you for this insightful question. Our choice of ACC as the selection criterion is motivated by two key considerations:

1. **Signal Quality**: In the RL phase, our immediate goal is to extract *valid* reasoning trajectories—those that actually solve the problem—since these provide the strongest learning signal for consolidating the base policy. ACC directly measures this validity.
2. **Implicit Diversity**: On hard problems (success rate $< 10$), any successful trajectory is inherently novel and non-trivial; the base model could not produce it initially. Thus, ACC-filtering on these hard problems implicitly enforces diversity: the surviving trajectories are not only correct but also represent distinct reasoning modes that the model previously lacked.

We agree that an explicit diversity metric could be an alternative. As an ablation, we will compare ACC-filtering with a diversity‑based filter (e.g., n-gram/embedding similarity) and report the trade‑offs. 

**Q2: What happens if you use KL divergence to control the model from drifting too far from the initial model?**  
While standard KL divergence penalties (as used in standard RL formulations) are essential, our theoretical and empirical analyses show that they are often insufficient to prevent catastrophic forgetting and OOD hacky behaviors in the long term. As detailed in Appendix A, RL updates with KL penalties act as M-projection-like conservative reweightings (Eq. 5), but continuous long-horizon RL still accumulates distributional drift over time. By physically halting the RL phase and performing Rejection-sampling Fine-Tuning (RFT). RLoop provides a much firmer "re-anchoring" reset. This bounds the policy drift and strictly eliminates gradient instability, something a soft KL penalty struggles to achieve alone over many steps.

**Q3: The RFT phase entirely discards failed trajectories. Exposing the model to its own refutations (contrastive signal) is currently ignored.**  
We agree that leveraging failed trajectories through contrastive learning is a promising direction. Incorporating contrastive signals (e.g., via DPO or a negative‑example loss) could indeed provide additional learning signals from failures. We will add a dedicated “Future Work” subsection discussing this extension and its potential to further improve sample efficiency. Thank you for this valuable suggestion.

Note on limitations mentioned in the review:

- *"The paper is limited to verifiable rewards and math tasks."* RLoop is currently evaluated on mathematical reasoning with verifiable rewards. This choice allows us to rigorously measure forgetting and generalization. We believe the core idea—periodic re‑anchoring to prevent RL drift—could extend to other domains with measurable rewards, and we will discuss this direction in the Future Work section.
- *"The paper lacks comparisons against other contemporary methods that also attempt to interleave SFT and RL (e.g., LUFFY), or iterative frameworks like DPO/KTO applied in loops."* Thank you for raising this point. Please see General Response #1 for a detailed comparison with LUFFY, iterative DPO/KTO, and other related iterative frameworks.

---

## Reviewer ssec

We thank you for your detailed feedback. We will address each of your points below. Some of the information you requested is already in the manuscript but may not have been sufficiently clear; we will improve the exposition accordingly.

**Q1: Poor in novelty compared to iterative training frameworks.**
We respectfully disagree. While RLoop shares an iterative structure with prior frameworks, its contributions are novel and distinct. Please refer to the detailed comparison in General Response #1, which contrasts RLoop with STaR, ReST, LUFFY, iterative DPO/KTO, and the "Iterative Regularized Policy Optimization" work you mentioned.

**Q2: Are the new trajectories sampled only from problems within the DAPO-17k dataset?**
Yes. In the Exploration Phase, trajectories are exclusively sampled from the training dataset (DAPO-17k). We do not sample from or train on any validation or test sets.

**Q3: The term "hard problems" is not clearly defined.**
Thank you for raising this. The definition is already provided in Section 4.1 (*RLoop Setup*): we define "hard problems" as those for which the model's success rate during the RL phase is below 10%. By filtering RL-generated trajectories to successes on these hard problems, the active-learning stage focuses on reasoning paths that are difficult for the current policy. We will move this definition forward into the Method section (Section 3) and restate it in the setup paragraph for clarity.

**Q4: M/I projections citation (line 249)**  
Thank you for pointing this out. The M/I projection terminology is explained in detail in Appendix A (Theoretical Grounding), where we derive the formal connection between RL updates (M-projection-like) and RFT (I-projection). In the revised manuscript we will cite the standard sources: I-projection (RFT / forward-KL side) will be cited to Csiszár (1975), *I-Divergence Geometry of Probability Distributions and Minimization Problems*, *The Annals of Probability*; M-projection (RL / dual projection side) will be cited to Amari & Nagaoka (2000), *Methods of Information Geometry*. We will add these citations at the first use in the main text (around line 249) and in Appendix A alongside the existing discussion.

**Q5: Figure 2 axis labels ($i$, $j$) and upper/lower triangle descriptions**
We will make this explicit in the revised caption: each cell $(i,j)$ compares two checkpoints, i.e., the policy at step $i$ and the policy at step $j$ ($i<j$). In the **learning matrix**, $(i,j)$ is the fraction of validation problems solved by step-$j$ but not by step-$i$ (what is newly learned from $i \rightarrow j$). In the **forgetting matrix**, $(i,j)$ is the fraction solved by step-$i$ but not by step-$j$ (what is forgotten from $i \rightarrow j$). We will also correct the "upper/lower triangle" reference as you noted.

**Q6: Table 1 scores measurement and scale consistency with Figure 1**
Table 1 averages results over AIME, MinervaMath, Omni-Math, and MATH. Avg@32 is the mean correctness rate across 32 independent samples per problem (verifier on each sample). pass@k (elsewhere in the paper) is the fraction of problems for which *at least one* of k samples is correct. 

Regarding the apparent scale mismatch between Table 1 and Figure 1: in Table 1, each row reports the result of one selected checkpoint, not the peak-over-time value. Figure 1 reports peak values over training. In Table 1, checkpoints are selected by peak accuracy (Avg@32); therefore, on the accuracy metric, Table 1 and Figure 1 are on a consistent scale.

**Q7: Figure 4 dataset specification**  
Figure 4 shows accuracy vs. training steps. The dataset used is AIME-2024. We will add this explicit reference in the figure caption for clarity.

**Q8: Incomplete sentence (line 255)**
We will complete the unfinished sentence in the Experiments section to explicitly state that we use accuracy (acc) and pass@k as evaluation metrics to assess model performance.

**Q9: Are the entropy increase in Fig.5(c) and other phenomena specific to Qwen-2.5-7b-Math?**  
The observed entropy increase is not specific to our original Qwen-2.5-7B-Math run. As noted in the DAPO paper (DAPO: An Open-Source LLM Reinforcement Learning System at Scale), similar entropy growth has also been observed on larger models (e.g., Qwen-2.5-32B), indicating that this behavior is tied to DAPO's exploration-oriented design—concretely, mechanisms such as Clip-Higher and token-level loss aggregation make entropy drift upward more easily than under a vanilla PPO-style recipe.

**Q10: AIME as a validation set and test set overlapping.**
In the current setup, AIME 2024 is used only for checkpoint selection; we do not perform additional hyperparameter tuning based on AIME 2024. Moreover, as shown in Figure 4, RLoop maintains a consistently better and more stable trajectory than the baseline across training steps, so the advantage is not tied to a single cherry-picked checkpoint. To fully remove any residual concern about validation/test overlap, we will additionally report zero-shot performance on AIME 2025 in the revised manuscript.

**Q11: Reference quality**
We appreciate the reviewer's attention to reference quality. We note that many of our arXiv citations correspond to work that has since been published in top-tier conferences (NeurIPS, ICLR, etc.); we will update these to their officially published versions where applicable. Regarding the blog posts we cited (e.g., the blogs about train-infer mismatch), we selected them because they are provide high‑quality, accessible summaries of important concepts. Nonetheless, we will review all citations and, where possible, replace informal sources with peer‑reviewed alternatives. We are committed to ensuring the reference list meets scholarly standards.

---

## Reviewer 5j5x

**Response to Weaknesses**

1. **Limited evaluation scope (model/domain):** Additional backbones and domains would further strengthen generality. As described in General Response #2, we already provide preliminary cross-model evidence on Qwen3-1.7B and are continuing longer runs. We will include a broader multi-model evaluation in the revision.
2. **Justification of RL phase mainly for data collection:** We will make this motivation clearer in the revision. As discussed in General Response #1, sampling from a fixed/base model corresponds to an iterative offline RL pattern (sample/filter, then offline update). RLoop instead optimizes the policy online during collection, then consolidates offline. Concretely, online RL shares updates across the batch, so improvements learned on other problems can transfer to the current hard problem during collection; base-model sampling lacks this in-collection cross-problem transfer and relies mainly on local trial-and-error. This is why RLoop finds useful trajectories more sample-efficiently on hard problems.

**Response to Key Questions**

**Q1: How does the expert dataset evolve across iterations? What proportion of early trajectories is retained?**
Thank you for the careful read. As written in Algorithm 1, we do not maintain a growing replay buffer of expert trajectories. In each iteration $i$, we form $D_{\text{expert}}^i$ only from successful trajectories in the current RL pool $D_{\text{RL}}^i$, and RFT trains on that round’s $D_{\text{expert}}^i$ alone. No explicit proportion of earlier trajectories is retained in the SFT data—earlier successes are not re-fed as raw trajectories in later rounds.

How capability still compounds across iterations: the policy weights carry knowledge forward—iteration $i{+}1$ starts RL from $\pi_{\theta_{i+1}}$, which already absorbed iteration $i$’s RFT update. Thus the loop is self-improving through chained weight updates, not through dataset accumulation. We will state this distinction clearly in Section 3.1 / the Algorithm caption so it matches the pseudocode.

**Q2: Ablation on the active-learning or rejection threshold.**
We have run this ablation and report the current results below (threshold defined by problem success rate during RL):

| threshold | acc | pass@16 | pass@32 |
|---|---:|---:|---:|
| acc < 0.1 | 38.33 | 66.64 | 76.66 |
| acc < 0.2 | 35.50 | 66.90 | 73.33 |
| acc < 0.4 | 32.08 | 64.84 | 70.00 |

These results show a clear trade-off: looser thresholds increase data coverage but introduce more noisy/easy trajectories, which reduces final performance; stricter filtering improves trajectory quality. In the current runs, 10% gives the best overall accuracy and pass@32.

**Q3: Why does entropy increase for both vanilla RL and RLoop over training? Why does RLoop yield even higher entropy?**
Entropy rise in vanilla RL is largely expected under DAPO, which is explicitly designed to promote exploration (e.g., Clip-Higher, token-level aggregation, and related tricks in the DAPO stack). Those mechanisms intentionally keep policy entropy from collapsing too quickly during RL.

On “RLoop vs. vanilla” entropy: we should not over-interpret Figure 5c as showing that RLoop has higher policy entropy than vanilla DAPO. In our runs, vanilla RL becomes unstable and effectively cannot be continued to $\sim$700–800 steps (training breakdown), whereas RLoop keeps training. The apparent gap at the far right of the plot is therefore partly an artifact of unequal reachable horizons, not a clean apples-to-apples statement that RLoop maintains higher entropy under the same training length.

Within RLoop, Figure 5c has a clear pattern: each RFT phase reduces entropy—which is natural, because SFT concentrates mass on successful demonstrations—while the subsequent RL segments push entropy up again. Overall, RLoop’s entropy growth trend is broadly similar to vanilla RL’s over comparable RL segments.

**Q4: Why use the RL policy rather than the base model to sample candidate solutions?**
Please refer to Response to Weaknesses #2 (Justification of RL phase mainly for data collection).

---

## Reviewer wGWK

**Response to Weaknesses**

- **Single-model/single-algorithm evaluation scope:** As in General Response #2, we provide preliminary cross-model evidence on Qwen3-1.7B and are continuing broader runs across model/algorithm settings (including GRPO/PPO where feasible) for the revision.
- **Theoretical analysis is largely conceptual:** Appendix A is intentionally conceptual grounding rather than a formal convergence guarantee. We will revise the appendix to state that scope up front and spell out the limitations.
- **AIME 2024 validation/test overlap:** In the current pipeline, AIME 2024 is used only for checkpoint selection (without extra hyperparameter tuning), and Figure 4 shows RLoop's gain is stable over training rather than dependent on one selected checkpoint. We will additionally report zero-shot results on fully held-out AIME 2025 in the revision.
- **Relation to iterative frameworks (STaR/ReST/iterative DPO-KTO):** Please see General Response #1 for the full comparison. The core distinction is that STaR/ReST/iterative DPO-KTO are iterative offline loops (sample/filter, then update offline), whereas RLoop optimizes the policy online during collection and then consolidates offline. This matters most on hard problems: online collection enables in-collection cross-problem transfer and therefore finds useful trajectories more sample-efficiently than fixed-policy trial-and-error sampling.

**Response to Key Questions**

**Q1: Algorithm 1, line 10 ambiguity: Does fine-tuning initialize from the pre-RL checkpoint or the original pre-training checkpoint? How does knowledge accumulate?**
Thank you for pointing out this ambiguity. 
In our approach, the SFT phase in iteration $i$ initializes an abstract SFT policy $\pi_\theta$ from $\pi_{\theta_i}$, which is the SFT checkpoint of the *previous* iteration $i-1$ (with iteration 0 starting from the original base model). We will fix the wording on line 11 of Algorithm 1 (which mistakenly said `original base` instead of just `the preceding iteration's base`).
Therefore, knowledge accumulation in our current implementation is primarily through weight updates:

1. Through weight updates: each SFT phase starts from $\pi_{\theta_i}$ (the previous iteration's consolidated checkpoint), so capabilities are carried forward in the parameters while avoiding instability from prolonged continuous RL.
2. Expert data is per-iteration: in Algorithm 1, $D_{\text{expert}}^i$ is built from the current iteration's $D_{\text{RL}}^i$ and used in that round only; we do not maintain a cross-iteration replay buffer of trajectories.

We will clarify this distinction (what accumulates in weights vs. what is rebuilt per iteration in data) in Algorithm 1 and the main text.

**Q2: Evaluated with alternative base models or RL algorithms?**
As described in General Response #2, we are evaluating generalization across model/algorithm choices. In our DAPO-17k setup, RL training on Llama‑3‑8B failed to bootstrap: because the problems are too difficult for this initialization, rewards are almost always negative and entropy drops to near zero within a few dozen steps, causing early training collapse.

To provide concrete rebuttal evidence now, we report preliminary results on Qwen3-1.7B: compared with vanilla DAPO, RLoop shows clearly more stable entropy and validation behavior over the currently completed horizon (see General Response #2 table). We are continuing longer runs and additional GRPO/PPO comparisons and will include full results in the revision/camera-ready.

**Q3: AIME 2024 results on a completely separate held-out validation set?**
In our current pipeline, AIME 2024 is used only to select checkpoints (no extra hyperparameter tuning on that set), and Figure 4 shows that RLoop's improvement is stable over training rather than dependent on one selected checkpoint. We will report zero-shot performance on AIME 2025 in the revised manuscript.

**Q4: Comparison with STaR or ReST-style iterative approaches.**
Please see General Response #1 for the full comparison. Briefly, STaR/ReST-style methods follow an iterative offline pattern: sample/filter trajectories from a fixed or slowly changing policy, then update offline. RLoop instead alternates online optimization during collection with offline consolidation, so collection itself improves over the round. On hard problems, this enables in-collection cross-problem transfer and typically finds useful trajectories more sample-efficiently than fixed-policy trial-and-error sampling.