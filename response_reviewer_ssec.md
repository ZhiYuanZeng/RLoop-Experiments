# Reviewer ssec

We thank you for your detailed feedback. We address each concern concisely below.

**Weakness 1: Novelty vs iterative frameworks (incl. IRPO).**  
RLoop is not only an iterative wrapper. Compared with IRPO-style methods, it differs in three aspects:
- **Target problem:** RLoop is designed for RLVR overfitting/forgetting and gradient instability.
- **Data dependency:** RLoop is self-improving and does not require external imperfect demonstrations.
- **Mechanism/cost:** RLoop consolidates trajectories already produced during RL (no extra sampling pass), and introduces learning/forgetting/similarity matrices as diagnostics for RL overfitting.

**Weakness 2: Unclear descriptions (Q2-Q8).**  
- **Trajectory source (Q2):** Exploration trajectories are sampled only from DAPO-17k training data; no validation/test sampling.
- **Hard problems (Q3):** Defined as success rate < 10% for the current policy during RL. We will move this definition earlier in Method.
- **M/I projections citation (Q4):** We will add standard citations at first mention and in Appendix A (Csiszar, 1975; Amari & Nagaoka, 2000).
- **Figure 2 axes/triangles (Q5):** We will explicitly define cell (i,j), clarify learning vs forgetting semantics, and fix upper/lower-triangle wording.
- **Table 1 scale/metrics (Q6):** Table 1 reports selected-checkpoint values, while Figure 1 reports peak-over-time values; Avg@32 and pass@k definitions will be stated explicitly.
- **Figure 4 dataset (Q7):** We will explicitly state AIME-2024 in the caption.
- **Incomplete sentence (Q8):** We will complete the sentence and explicitly list acc and pass@k.

**Weakness 3: Experimental concerns (single model, entropy behavior, AIME overlap).**  
- **Additional model evidence:** We attempted DAPO-17k on Llama-3-8B, but it failed to bootstrap (mostly negative rewards, early entropy collapse).
- **Preliminary cross-model result (Qwen3-1.7B):** In matched steps 20-140, baseline acc@32 drops 0.3698 -> 0.3271, while RLoop rises 0.3490 -> 0.3958. Baseline entropy keeps rising to 1.1324 (step 500), while RLoop is more moderate in the matched window (0.6218 -> 0.7594). This indicates better stability in current runs.
- **Entropy specificity (Q9):** Entropy growth is consistent with DAPO's exploration-oriented design (e.g., Clip-Higher, token-level aggregation), and is not unique to our original Qwen-2.5-7B-Math run.
- **AIME overlap (Q10):** In current runs, AIME-2024 is used for checkpoint selection only (no extra hyperparameter tuning). We will additionally report zero-shot AIME-2025 and held-out-validation results in the revision.

**Weakness 4: Reference quality (Q11).**  
We will update arXiv references to published conference versions where available, and replace informal blog citations with peer-reviewed sources whenever possible.