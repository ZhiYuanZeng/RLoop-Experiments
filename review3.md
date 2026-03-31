Summary:
This paper introduces a new post-training method that combines RL and SFT. It begins by identifying a key problem in standard RL post-training: with prolonged RL training, validation performance often plateaus and can even deteriorate relative to earlier training stages. The authors argue that this decline is driven by policy over-specialization and catastrophic forgetting, supported by analyses of learning and forgetting dynamics across training steps. To address this issue, they propose RLoop, an iterative framework with two phases in each cycle. In the RL phase, the model collects trajectories through policy training. In the SFT phase, the method applies rejection sampling to retain successful trajectories, which are then used to supervised fine-tune the policy. The updated policy is subsequently used to initialize the next round of RL training and trajectory collection. Through experiments, the paper shows that RLoop improves generalization, mitigates forgetting, and yields more stable performance than conventional GRPO for LLMs.

Strengths And Weaknesses:
Strengths: The paper is overall technically sound, and the method is presented clearly and coherently. The core idea is easy to follow, and the main claims are generally supported by the experiments. The work also addresses an important limitation of RLVR, namely its tendency to sharpen the base model’s existing distribution rather than develop genuinely new capabilities. Empirically, the results suggest that RLoop can improve pass@k over time while preserving diversity, entropy, and training stability. The combination of SFT and RL is also novel, and the idea of using the RL phase primarily for trajectory collection is particularly interesting.

Weaknesses: The evaluation is relatively limited, as it only considers one open-source model in a single domain, which weakens the strength of the empirical conclusions. In addition, while the overall method is novel, the motivation for using the RL phase mainly for data collection could be better justified. This design choice is interesting, but its rationale and advantages over plausible alternatives are not yet fully clear, as discussed in Question 4.

Soundness: 2: fair
Presentation: 3: good
Significance: 3: good
Originality: 3: good
Key Questions For Authors:
It would be helpful to clarify how the expert dataset evolves across iterations. For instance, what proportion of expert trajectories from early iterations is retained in later rounds of training? If trajectories from the first iteration continue to be preserved and reused, this could itself help explain why forgetting is mitigated.

I would also be interested in understanding how the quality of the expert data affects training efficiency. In particular, an ablation on the active-learning or rejection threshold would be informative, as this threshold likely mediates the tradeoff between data quality, coverage, and final performance.
·
Regarding Figure 5(c), could the authors clarify why the entropy of both vanilla RL and RLoop increases over training? Additionally, why does RLoop appear to yield even higher entropy at later iterations?

In the RL phase, have the authors considered using the base model, rather than the current RL policy, to sample candidate solutions? The base model may maintain higher entropy and, in some cases, higher pass@k, whereas RLVR is argued to reduce pass@k. A comparison where the data collection phase is driven by the base model would help clarify whether RLoop’s gains come from the iterative framework itself or from the particular policy used for trajectory generation.

Limitations:
The main limitation of this paper is the relatively limited scope of its evaluation, both in terms of model scale and application domains. Expanding the empirical study to include a broader range of models and tasks would strengthen the evidence for the generality of RLoop and substantially increase the paper’s overall impact.

Overall Recommendation: 4: Weak accept: Technically solid paper that advances at least one sub-area of AI, with a contribution that others are likely to build on, but with some weaknesses that limit its impact (e.g., limited evaluation). Please use sparingly.
Confidence: 4: You are confident in your assessment, but not absolutely certain. It is unlikely, but not impossible, that you did not understand some parts of the submission or that you are unfamiliar with some pieces of related work.
Compliance With LLM Reviewing Policy: Affirmed.
Code Of Conduct Acknowledgement: Affirmed.