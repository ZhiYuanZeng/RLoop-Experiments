# General Response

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
