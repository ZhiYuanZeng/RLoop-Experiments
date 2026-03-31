# Reviewer wGWK

We thank you for your detailed and insightful feedback.

**Response to Weaknesses**

- **Weakness 1: Single-model/single-algorithm evaluation scope.**
  We note that some high-impact recent LLM RL papers—including DAPO and VAPO—anchor their main results on a single model and RL recipe, which matches common practice in the area. We agree that additional models and RL settings would make the empirical case more solid; accordingly, we attempted the same DAPO-17k RL setup on Llama-3-8B, but this run failed to train: the dataset is too difficult for this initialization, rewards are almost always negative, and policy entropy collapses to near zero within the first few dozen steps. We therefore ran a controlled preliminary comparison on Qwen3-1.7B (same task setting, evaluated on AIME 2024 validation set) to test whether RLoop improves *training stability* relative to vanilla DAPO.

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

- **Weakness 2: Theoretical analysis is largely conceptual.** Appendix A is intentionally conceptual grounding rather than a formal convergence guarantee. We will revise the appendix to state that scope up front and spell out the limitations.
- **Weakness 3: AIME 2024 validation/test overlap.** In the current pipeline, AIME 2024 is used only for checkpoint selection (without extra hyperparameter tuning), and Figure 4 shows RLoop's gain is stable over training rather than dependent on one selected checkpoint. We will additionally report zero-shot results on fully held-out AIME 2025 in the revision.
- **Weakness 4: Relation to iterative frameworks (STaR/ReST/iterative DPO-KTO).** Complete comparison details are below:
  **vs. STaR, ReST & iterative DPO/KTO (iterative offline RL)**:
  
  - **Common structure**: STaR, ReST, and iterative DPO/KTO all belong to the same broad family—iterative offline RL—where each round collects trajectories or preferences (typically by sampling from a more-or-less fixed policy) and then applies an offline update (SFT, distillation, or DPO/KTO).
  - **RLoop's contrast**: RLoop runs online RL as targeted search on hard problems, then offline consolidation (currently RFT). The online phase produces a sequence of evolving policies, which supports stronger trajectory search than repeatedly sampling from a comparatively static policy.
  - **Advantage of RLoop**: Online RL shares updates across the batch, helping current hard problems; iterative offline RL relies on sample-and-filter under a near-static policy, with weak in-collection cross-task transfer—less sample-efficient for rare successes.
  - **Compatibility note**: RLoop is compatible with DPO-style consolidation—the RFT step can be replaced by DPO if we collect positive/negative pairs from RL trajectories.

**Response to Key Questions**

**Q1: Algorithm 1, line 10 ambiguity: Does fine-tuning initialize from the pre-RL checkpoint or the original pre-training checkpoint? How does knowledge accumulate?**
In our approach, the SFT phase in iteration $i$ initializes an abstract SFT policy $\pi_\theta$ from $\pi_{\theta_i}$, which is the SFT checkpoint of the *previous* iteration $i-1$ (with iteration 0 starting from the original base model). We will fix the wording on line 11 of Algorithm 1 (which mistakenly said `original base` instead of just `the preceding iteration's base`).
Therefore, knowledge accumulation in our current implementation is primarily through weight updates:

1. Through weight updates: each SFT phase starts from $\pi_{\theta_i}$ (the previous iteration's consolidated checkpoint), so capabilities are carried forward in the parameters while avoiding instability from prolonged continuous RL.
2. Expert data is per-iteration: in Algorithm 1, $D_{\text{expert}}^i$ is built from the current iteration's $D_{\text{RL}}^i$ and used in that round only; we do not maintain a cross-iteration replay buffer of trajectories.

We will clarify this distinction (what accumulates in weights vs. what is rebuilt per iteration in data) in Algorithm 1 and the main text.

**Q2: Evaluated with alternative base models or RL algorithms?**
Please see **Response to Weaknesses – Weakness 1: Single-model/single-algorithm evaluation scope** above for the complete cross-model evidence (including Llama-3-8B failure mode, Qwen3-1.7B checkpoint-level results, and trend analysis).
**Q3: AIME 2024 results on a completely separate held-out validation set?**
In the current rebuttal runs, AIME 2024 is used for checkpoint selection. Figure 4 shows that RLoop's improvement is stable over training rather than dependent on one selected checkpoint. To directly address the held-out concern, we will report results using a separate held-out validation set for checkpoint selection (with AIME 2024 used only as test), and we will also include zero-shot AIME 2025 in the revised manuscript.

**Q4: Comparison with STaR or ReST-style iterative approaches.**
Please see **Response to Weaknesses – Weakness 4: Relation to iterative frameworks (STaR/ReST/iterative DPO-KTO)** above for the complete comparison.
