Summary:
The paper studies overfitting in reinforcement learning for vision-language reasoning (RLVR), where training rewards increase but generalization (measured by accuracy on held-out problems and pass@k) degrades. The authors use learning, forgetting, and similarity matrices (Figure 2) to analyze this effect. The main observation is that RLVR models show catastrophic forgetting: performance can drop by up to 35% between distant checkpoints, even as new skills are acquired at each step. This suggests that learned behaviors are not reliably consolidated across iterations.

The proposed method, RLoop, aims to address this by alternating short RL phases (200 steps) with supervised consolidation. After each RL phase, successful trajectories from the most difficult problems (those with less than 10% success rate) are selected, and the base policy is fine-tuned on these before the next RL iteration. Experiments use Qwen-2.5-7b-Math with the DAPO algorithm, evaluated on AIME 2024, MinervaMath, OmniMath, and MATH-500. Reported results show an average accuracy gain of +9% and a +15% pass@32 improvement over the baseline. Gradient norm analysis indicates that baseline RL exhibits instability (norms exceeding 50.0 after about 600 steps), while RLoop keeps gradient norms below 0.3 across three iterations.

Strengths And Weaknesses:
Strengths:
The diagnostic framework represents the paper's most substantial contribution. The learning, forgetting, and similarity matrices presented in Figure 2 provide a quantitative, transparent analysis of training dynamics. The observation that models acquire diverse behaviors at each RL step, yet this diversity does not persist across iterations, is well-supported empirically and directly motivates the proposed solution.
Figure 6 offers clear evidence of gradient instability in the baseline. The gradient norm exceeds 50.0 after about 600 steps, suggesting a significant optimization issue, while RLoop maintains norms below 0.3 across three iterations. This comparison supports the claim that re-anchoring helps avoid unstable optimization regions.
The active learning filter design is well-justified. The reduction from approximately 1.5M trajectories to approximately 10k (150x reduction) is substantial yet computationally practical. Focusing on problems with sub-10% success rates concentrates the training signal on examples with the highest learning value while maintaining feasibility.
The paper is clearly written with natural motivation flow and transparent problem formulation. The method is presented in accessible terms.
Figures contribute meaningfully to the narrative. The learning, forgetting, and similarity matrices effectively convey training dynamics, and the gradient norm comparison immediately communicates the stability benefits.
Overfitting in reinforcement learning for vision-language reasoning is timely and practically significant. As reasoning models scale, understanding generalization collapse during RL training is an important research direction. The problem choice is appropriate.
The method is simple and practical. The supervised fine-tuning component operates on approximately 10k trajectories, introducing minor computational overhead relative to the RL phase. Low overhead and straightforward implementation facilitate adoption.
The diagnostic framework—specifically the learning, forgetting, and similarity matrices—provides an analytical tool that is independently useful. Practitioners could adopt this framework independently of RLoop to analyze their own training runs and gain insights into overfitting.
The combination of short RL exploration, difficulty-based trajectory filtering, and consolidation via supervised fine-tuning is well-motivated, with each component serving clear purposes.

Weaknesses:
The main limitation is the focus on a single base model (Qwen-2.5-7b-Math) and RL algorithm (DAPO). While the paper frames RLVR overfitting and RLoop as general, the evidence is limited to this configuration. It is unclear whether the findings extend to larger models (14B, 70B), alternative algorithms (PPO, GRPO), or different reward setups, which may limit the results' relevance.

The theoretical analysis in Appendix A uses M- and I-projections to frame the problem, but the treatment is largely conceptual. Lemma A.3 applies standard Pinsker inequality bounds on KL divergence and forgetting. The claim that "bounded excursion plus re-anchoring prevents drift" is plausible, but there are no quantitative guarantees tied to RLoop's specific design. As written, the theory serves more as a conceptual justification rather than a predictive analysis.

The discussion of related iterative methods such as STaR (Zelikman et al., 2022), ReST (Gulcehre et al., 2023), and recent iterative DPO variants is limited. These methods also use cycles of generation, filtering, and distillation, and the conceptual overlap with RLoop is considerable. The paper would benefit from a more detailed explanation of what distinguishes RLoop beyond implementation details.

There is a methodological concern with the use of AIME 2024 for both checkpoint selection and as a test benchmark. Although the authors acknowledge this overlap and note that AIME results are "particularly pronounced," simply noting the confound does not resolve it. This overlap reduces confidence in the AIME-specific results. Evaluation on a fully held-out test set would address this issue.

Algorithm 1 contains an ambiguity at line 10 about initialization for supervised fine-tuning. The text says fine-tuning starts "from the original base 
 " but also refers to "the initial policy 
." It is unclear whether this refers to the pre-RL checkpoint of the current iteration or to the original pre-training checkpoint. This distinction matters for understanding whether knowledge accumulates in model weights across iterations or is preserved only in the expert trajectory dataset.

Soundness: 3: good
Presentation: 3: good
Significance: 3: good
Originality: 3: good
Key Questions For Authors:
Algorithm 1, line 10: When fine-tuning initializes "from the original base 
," does this refer to the pre-RL checkpoint of the current iteration or to the original pre-training checkpoint? How does knowledge accumulate across iterations - exclusively through the expert trajectory dataset, or through weight updates as well?
Have you evaluated this approach with alternative base models (such as Llama-3-8B) or alternative RL algorithms (standard PPO with KL penalty)? Even a single additional configuration would substantially strengthen the generalization claim.
Can you provide AIME 2024 results where AIME is held out entirely from checkpoint selection, using a completely separate held-out validation set instead?
How does RLoop compare empirically to STaR or ReST-style iterative distillation approaches? The conceptual overlap is substantial. Either an empirical comparison or a detailed qualitative differentiation of key differences would clarify the relative positioning.
Limitations:
The paper acknowledges evaluation on a single model but does not address this limitation in depth. The theoretical analysis is intuitive but lacks quantitative guarantees. The AIME 2024 validation-test overlap is acknowledged but not resolved. There is also no direct empirical or detailed qualitative comparison with STaR and ReST, despite clear conceptual similarities.

Overall Recommendation: 4: Weak accept: Technically solid paper that advances at least one sub-area of AI, with a contribution that others are likely to build on, but with some weaknesses that limit its impact (e.g., limited evaluation). Please use sparingly.
Confidence: 4: You are confident in your assessment, but not absolutely certain. It is unlikely, but not impossible, that you did not understand some parts of the submission or that you are unfamiliar with some pieces of related work.
Compliance With LLM Reviewing Policy: Affirmed.
Code Of Conduct Acknowledgement: Affirmed.