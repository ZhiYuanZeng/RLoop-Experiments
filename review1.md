summary:
This paper tackles "RL overfitting" in Reinforcement Learning for Verifiable Rewards (RLVR), a phenomenon where prolonged training increases in-distribution rewards but causes catastrophic forgetting and degrades out-of-distribution generalization. To harness the valuable but fleeting "inter-step policy diversity" generated during training, the authors propose RLoop, an iterative self-improving framework . RLoop alternates between short RL exploration phases to discover diverse reasoning trajectories and Rejection-sampling Fine-Tuning (RFT) exploitation phases that consolidate successful solutions to create a stronger base policy. By employing an active learning filter that only retains successful trajectories from "hard" problems (those with a success rate 
), RLoop efficiently curates an expert dataset without excessive computational overhead. Ultimately, compared to vanilla RL, RLoop significantly boosts generalization (e.g., boosting pass@32 by over 15%), reverses pass@k degradation, and maintains stable gradient norms, successfully preventing the catastrophic training collapse common in continuous RL fine-tuning .

Strengths And Weaknesses:
Strength:

This paper provides an intuitive preliminary study that highlights what happens in an on-policy RL training. The model learns' new problems but forgets' old ones. The inter-trajectory diversity drops, indicating that the rich ideas of the initial model are lost during training.
The idea of first RL then SFT is interesting, mirroring what cutting-edge work like Deepseek-V3.2 does. They also use the RL process as some kind of a feature selector. This direction worths more exploration.
Weakness

The criteria in the active learning process seem a bit off from the preliminary study. Why do you choose ACC as a proxy for selecting the data for SFT. Is diversity a better fit for your story? At least, you should ablate the performance between metrics.
What happens if you use KL divergence to control the model from drifting too far from the intial model?
The RFT phase entirely discards failed trajectories, exclusively distilling what the model got right. Exposing the model to its own refutations or forcing it to self-challenge by learning from what it cannot answer could provide a crucial contrastive signal that this framework currently ignores
Soundness: 3: good
Presentation: 3: good
Significance: 3: good
Originality: 2: fair
Key Questions For Authors:
See weakness.

Limitations:
No.

The paper is limited to verifiable rewards and math tasks.
The paper lacks comparisons against other contemporary methods that also attempt to interleave SFT and RL(e.g. LUFFY), or iterative frameworks like DPO/KTO applied in loops.
Overall Recommendation: 4: Weak accept: Technically solid paper that advances at least one sub-area of AI, with a contribution that others are likely to build on, but with some weaknesses that limit its impact (e.g., limited evaluation). Please use sparingly.
Confidence: 4: You are confident in your assessment, but not absolutely certain. It is unlikely, but not impossible, that you did not understand some parts of the submission or that you are unfamiliar with some pieces of related work.
Compliance With LLM Reviewing Policy: Affirmed.
Code Of Conduct Acknowledgement: Affirmed.