# Reviewer 51Ax

We thank you for your thoughtful and constructive feedback.

**Response to Weaknesses**

**Weakness 1: ACC vs. diversity for SFT data selection (and ablation request).**  
Our choice of ACC as the selection criterion is motivated by two considerations:

1. **Signal Quality**: In the RL phase, our immediate goal is to extract *valid* reasoning trajectories—those that actually solve the problem—since these provide the strongest learning signal for consolidating the base policy. ACC directly measures this validity.
2. **Implicit Diversity**: On hard problems (success rate $< 10$), successful trajectories are often novel and non-trivial relative to the current policy. Therefore, ACC-filtering on these hard problems can preserve useful diversity in practice: selected trajectories are correct while still reflecting reasoning modes the model has not yet expressed reliably. We view this as an empirical tendency rather than a strict guarantee, and will validate it with the diversity-based ablation above.

We agree that an explicit diversity metric could be an alternative. As an ablation, we will compare ACC-filtering with a diversity‑based filter (e.g., n-gram/embedding similarity) and report the trade‑offs.

**Weakness 2: Whether KL control alone can prevent drift.**  
While KL penalties are important, they are often insufficient to prevent long-horizon drift and forgetting. As discussed in Appendix A, KL-regularized RL remains a soft constraint: RL updates can still accumulate distribution shift over time even under KL control. RLoop adds an explicit re-anchoring step (RFT) between RL phases, which more directly limits drift and improves optimization stability compared with relying on KL alone.

**Weakness 3: Failed trajectories are discarded (missing contrastive signal).**  
We agree that leveraging failed trajectories through contrastive learning is promising (e.g., DPO or negative-example losses). This can provide additional learning signal from near-miss and incorrect attempts. We will add this as a concrete future-work direction.

**Response to Limitations**

- *"The paper is limited to verifiable rewards and math tasks."* RLoop is currently evaluated on mathematical reasoning with verifiable rewards. This choice allows us to rigorously measure forgetting and generalization. We believe the core idea could extend to other domains with measurable rewards, and we will discuss this direction in the Future Work section.
- *"The paper lacks comparisons against other contemporary methods that also attempt to interleave SFT and RL (e.g., LUFFY), or iterative frameworks like DPO/KTO applied in loops."* Thank you for raising this point. Briefly:
  - STaR/ReST/iterative DPO-KTO are primarily iterative offline loops (sample/filter, then offline update), while RLoop performs online RL search during collection and then consolidates offline.
  - This online collection enables in-collection cross-problem transfer on hard problems, improving trajectory search efficiency.
  - Compared with LUFFY, RLoop is fully self-improving and does not require external demonstrations.
  - RLoop also contributes dedicated diagnostics (learning/forgetting/similarity matrices) for RL overfitting analysis.
  - RLoop is also compatible with DPO-style consolidation (i.e., replacing RFT with preference-based updates when positive/negative pairs are available).
