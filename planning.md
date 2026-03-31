# RLoop Rebuttal 详细回复计划 (Planning)

基于四位审稿人的意见，以下是为您制定的 Rebuttal 策略与具体行动计划。

## 1. 审稿意见宏观分析 (Meta-Analysis)
- **Reviewer 1**: Weak Accept (4分)
- **Reviewer 2**: Reject (2分)
- **Reviewer 3**: Weak Accept (4分)
- **Reviewer 4**: Weak Accept (4分)

**整体情况**：Reviewer 1, 3, 4 对文章的评价非常积极。他们高度赞赏本文用于诊断“RL灾难性遗忘”的分析框架（如学习/遗忘/相似度矩阵），并认为提出的 RLoop 框架直观有效且显著提升了训练稳定性。
**核心挑战**：Reviewer 2 给出了拒稿（2分），主要理由是：方法新意不足（与现有迭代框架类似）、文中存在多处未解释清楚的细节与笔误、以及实验不够充分。需要注意的是，Reviewer 2 提到的部分问题（如缺乏多模型实验、AIME数据泄露）也被其他几位审稿人共同提及。只要我们在 Rebuttal 中重点解决这些共性问题，就能极大提升文章的竞争力，并很大机会说服 Area Chair 和提升 Reviewer 2 的评分。

---

## 2. 全局答复策略 (对应 General Response)

我们应当在 General Response 中统一回复大家最关心的几个核心痛点：

### A. 补充额外的模型/算法实验 (扩展泛化性)
**针对对象**: R2, R3, R4
**痛点**: 目前论文仅在 Qwen-2.5-7B-Math 和 DAPO 算法上进行了实验，审稿人质疑结论是否能在更大模型或其他 RL 算法上成立。
**行动计划**: 
- **必须立刻补充实验**：在 Rebuttal 期间，至少跑通一组新的配置。例如将基座模型换为 **Llama-3-8B**，或者将 RL 算法换为标准的 **PPO / GRPO**。
- 即使在新配置下只跑规模较小的实验，只要能展示出 RLoop 同样能缓解遗忘并提升性能，就能直接击破这个最大的 Weakness。

### B. 解决 AIME 2024 数据泄露的疑虑 (Data Leakage)
**针对对象**: R2, R4
**痛点**: AIME 2024 既被用来做验证集（挑选 Checkpoint），又被用来做最终的测试集，这降低了大家对性能提升（+9% accuracy）的信任度。
**行动计划**: 
- 引入一个全新的、完全 held-out 的高难度测试集（例如 **AIME 2025** 或是其他未出现在训练与验证库中的题目）。
- 直接将 RLoop 现在的最优 Checkpoint 在这个干净的测试集上进行 Zero-shot 跑测。通过证明其在没有任何选择偏差(Selection Bias)的新试卷上依然有显著提升，即刻且有力地化解 Data Leakage 这项质疑。

### C. 厘清 Novelty 并对比其他迭代框架
**针对对象**: R1, R2, R4
**痛点**: 审稿人认为 RLoop 在概念上和 STaR, ReST, LUFFY 以及 Iterative DPO/KTO 非常相似（都是生成数据 -> 过滤 -> 重新 SFT/DPO 的循环）。
**行动计划**: 
- **明确核心区别**：现有的迭代生成框架主要是为了“数据增强(Data Augmentation)”或单纯利用正确答案；而 RLoop 的核心 Motivation 是为了解决 RL 训练导致的**灾难性遗忘与泛化能力崩溃 (RLVR Overfitting)**。
- **机制差异**：在 RLoop 中，短暂的 RL 阶段更像是一个极其高效的“多样性特征选择器 (Active Learning Feature Selector)”，专门用来在困难问题(Hard Problems)上发掘那些 Base Model 直接 sample 不出来的 trajectory。我们利用这些短期暴涨的解来巩固基础策略，并保持梯度稳定。

### D. 算法细节与超参数澄清
**针对对象**: R3, R4
**痛点**: 缺乏具体的实施细节。例如 Algorithm 1 第 10 行的模型初始化问题。
**行动计划**: 
- **初始化说明**：在文中及回复中明确解释，进入下一次 SFT 阶段时，模型是从最原始的 Base Model 权重初始化，还是从上一轮迭代的 SFT 权重初始化（解释知识是如何通过权重或者数据保留的）。
- **“Hard Problems” 的定义**：给出明确的阈值和定义体系（例如：当前模型/基座模型 Success Rate < 10% 的那些题目）。

---

## 3. 针对每位 Reviewer 的具体回复与 Action Items

### Reviewer 1 (Weak Accept)
1. **指标消融实验 (ACC vs. Diversity proxy)**:
   - *回复点*: 解释为什么在 Active Learning 过滤时使用了 ACC (正确率/阈值限制) 作为指标而不是直接测算 Diversity。如果有时间，可以跑一个简单的去重/多样性选择 Ablation 实验，或者在回复中展示 ACC 过滤后留下来的轨迹本身就具备高度多样性。
2. **KL 散度控制的疑问**:
   - *回复点*: 解释为什么单靠 KL 散度惩罚（像 PPO/GRPO 那样）在中长期的 RL 训练中不足以防止 OOD (Out-of-Distribution) 技巧的发生灾难性遗忘，可引用相关文献作证。
3. **引入对比学习 (利用失败的 Trajectories)**:
   - *回复点*: 认可这是一个非常棒且有洞察力的建议。说明 RLoop 的第一阶段主要集中在提纯成功经验（保证 Signal 质量）。利用对比学习（比如在 RLoop 中结合 DPO 而非仅仅是 SFT）是一项非常值得探索的 Future Work。

### Reviewer 2 (Reject)
*(需非常礼貌、细致地回答并修复文章格式问题)*
1. **描述不清、笔误与漏引用的修复**:
   - 立刻在论文中修复：补充 M/I projection 的引用；修正 Figure 2 坐标轴（i 和 j）的解释并修改 "upper vs lower triangle" 的错位问题；修正第 255 行未写完的半句话；在文中明确说明 Figure 4 测试的具体 Dataset；统一 Table 1 和 Fig 1 的数值 Scale。
2. **勘探阶段 (Exploration Phase) 数据集的说明**:
   - *回复点*: 明确说明在 Exploration 阶段采样的 Trajectory 确实仅来自于 DAPO-17k（或你实际用到的集），并清晰定义“困难问题”。
3. **参考文献质量**:
   - *回复点*: 将文中大量的 arXiv 引用更新为正式会议版本（如 ICLR, NeurIPS 等已有录用的 paper）。
4. **现象非 Qwen 独有 (Generalization)**:
   - *回复点*: 结合我们在全局策略中跑的 Llama-3-8B（或 PPO/GRPO）实验结果，证明熵增与灾难性遗忘是普遍现象，非特定模型导致。

### Reviewer 3 (Weak Accept)
1. **专家数据 (Expert Dataset) 在迭代间的演进**:
   - *回复点*: 讲清楚我们在迭代过程中，旧的 trajectory 是被清空了还是被累积(accumulated)下来了？（如果累积下来了，这恰好是缓解遗忘的关键，可以将其作为重要的 insight 写出来）。
2. **Active-Learning 阈值消融实验**:
   - *回复点*: 补充一个表格，展示主动学习成功率阈值（如设为 5%, 10%, 20% 分别选取样本）在性能、Cost 和数据覆盖率上的 Trade-off。
3. **关于 Figure 5(c) 熵增的解释**:
   - *回复点*: 回答为什么经过 RLoop 后，熵甚至比 Vanilla RL 更高？原因在于周期性地重新做 SFT 巩固（re-anchoring），这能够将概率质量重新分配给多样化的 Token（防止 RL 坍缩到单一解），保持了极强的探索能力。
4. **为何用 RL Policy 采样而不是 Base Model**:
   - *回复点*: 解释由于“困难问题(Hard Problems)”的存在，Base Model 直接采样（Zero-shot）出来的正确率非常极低，甚至碰不到正确解；而在这一短暂的 RL 阶段，RL Policy 虽然过拟合，但它的 in-distribution pass@k 会短暂上升，这样才能“发掘”出高质量、多样化的解答轨迹。

### Reviewer 4 (Weak Accept)
1. **理论分析的局限性**:
   - *回复点*: 坦率承认附录中的理论分析（基于 M/I 投影）是属于**概念性框架 (Conceptual Framework)**，旨在建立一个直观连贯的防漂移(drift)理解模型，而非定量的收敛边界证明。但这与实验中观察到的梯度严重失稳完美吻合。
2. **Algorithm 1 第 10 行初始化歧义**:
   - *回复点*: 同全局策略 D 里的答复。清晰区分到底知识是只靠 Expert Trajectory Dataset 保留，还是在 Weights 更新中也有延续。

---

## 4. 建议执行时间表 (Timeline & Tasks)

**🔥 最紧急优先（实验类）**:
1. 立即起草/拉起 **Llama-3-8B** 或 **GRPO** 的 baseline 对比实验进程。
2. 准备好全新的测试集（如 AIME 2025 的数据），给现有的最终 Checkpoint 跑一遍推理，拿到一份无 Data Leakage 争议的成绩单作为 Rebuttal 有力依据。
3. （可选）跑一下 Active Learning Threshold ($<$ 10%, $<$ 20%) 的简易消融实验。

**📝 文档修改方案**:
1. 开一个 LaTeX 分支，先把所有错字、漏引、图表坐标系错位（R2提到的那些）修掉。
2. 根据 Section 2 的提纲，撰写一段约 300 词的 `Global Response`。
3. 针对各个 Reviewer 草拟一条条逐点回复（Point-by-point response）。
