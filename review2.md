Summary:
This paper identifies an overfitting problem when fine-tuning LLMs with RL. Through experimental analysis, the authors attribute this overfitting to catastrophic forgetting. Further experiments reveal that policies at different training steps are substantially distinct, a property that aids exploration. Based on these findings, the authors propose an iterative RL training framework. In this method, during the RL fine-tuning process, demonstrations are continuously sampled, which are then used to initialize the next round of the RL policy. The authors conducted experiments on Qwen-2.5-7b-Math, training on the DAPO-17k dataset and evaluating on AIME, MinervaMath, Omini-Math, and MATH. The experimental results indicate that the proposed method can improve the performance of the RL policy.

Strengths And Weaknesses:
Strengths
The paper has a clear motivation and presents detailed experimental analysis.

Weaknesses
This paper is poor in novelty. The core idea of an iterative training framework that uses data sampled from RL fine-tuned policies to aid future offline/online RL learning is not new. Similar approaches already exist, such as "Iterative Regularized Policy Optimization with Imperfect Demonstrations." Although the motivation and experimental settings may differ, the core methodology is similar.

There are some unclear descriptions:

The paper does not specify the task set on which the trajectories in the "Exploration Phase" are sampled. Are these new trajectories sampled only from problems within the DAPO-17k dataset?
Line 272 mentions "hard problems," but the term "hard" is not clearly defined. Does it refer to problems that are inherently difficult, or problems that are challenging for the current checkpoint?
The "M/I projections" mentioned in line 249 lack a proper citation.
Fig.2 lacks an explanation of which axis represents i and which represents j. Furthermore, the reference to the "upper triangle" in the right column of page 122 seems to be referring to the "lower triangle."
Table 1 does not clearly explain how the scores were measured. Additionally, the scores in Table 1 and the scores in Fig.1 appear to be on different numerical scales.
Fig. 4 does not specify the dataset on which the Acc was evaluated.
The last sentence in the right column of line 255 is incomplete.
There exists some unconvincing experimental details:
The authors conducted experiments on only a single base model, Qwen-2.5-7b-Math. Different LLM base models can exhibit varying behaviors during RL training. For instance, it is unclear whether the increase in entropy observed during RL training in Fig.5(c) is a general phenomenon or one specific to Qwen-2.5-7b-Math.
The authors chose AIME as a validation set. Consequently, AIME should not have appeared in the test results presented in Table 1.
The reference quality is poor. The references include a large number of papers that are not yet published (arXiv, under review), as well as several blog posts, which detracts from the scholarly rigor of the paper.
Soundness: 2: fair
Presentation: 1: poor
Significance: 2: fair
Originality: 2: fair
Key Questions For Authors:
Refer to weaknesses.

Limitations:
yes

Overall Recommendation: 2: Reject: For instance, a paper with technical flaws, weak evaluation, inadequate reproducibility, incompletely addressed ethical considerations, or writing so poor that it is not possible to understand its key claims.
Confidence: 4: You are confident in your assessment, but not absolutely certain. It is unlikely, but not impossible, that you did not understand some parts of the submission or that you are unfamiliar with some pieces of related work.
Compliance With LLM Reviewing Policy: Affirmed.
Code Of Conduct Acknowledgement: Affirmed.