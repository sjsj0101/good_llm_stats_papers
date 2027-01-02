<!-- Generated from data/*.yaml by scripts/render.py. Do not edit directly. -->

# ICLR 2026

[返回目录](../../README.md) · 7 篇

| 年份 / Venue | 论文 | 方法或应用与 LLM 的关系 |
| --- | --- | --- |
| 2026 · ICLR | [CoFact: Conformal Factuality Guarantees for Language Models under Covariate Shift](https://proceedings.iclr.cc/paper_files/paper/2026/hash/bd074b828bbd782d4bece89306caff84-Abstract-Conference.html) | CoFact 针对提问分布随时间变化的情形，在线估计权重并重新校准事实过滤阈值。作者给出平均幻觉率偏离目标值的界。 |
| 2026 · ICLR | [Counterfactual LLM-based Framework for Measuring Rhetorical Style](https://proceedings.iclr.cc/paper_files/paper/2026/hash/085b4b5d1f81ad9e057ad2b3de922ad4-Abstract-Conference.html) | 研究让多个模型角色围绕同一研究内容改写，再将成对风格判断转成量表。作者将量表与人工判断比较，并在会议投稿样本中研究措辞和后续关注度的关联。 |
| 2026 · ICLR | [Multi-LLM Adaptive Conformal Inference for Reliable LLM Response](https://proceedings.iclr.cc/paper_files/paper/2026/hash/b7971d31a7d5eb0f1eed2f8f6f368195-Abstract-Conference.html) | MACI 合并多个模型对陈述的评分，并按组校准筛选标准。作者在所测任务中报告，在达到目标覆盖率时能保留更多内容。 |
| 2026 · ICLR | [Multiple-Prediction-Powered Inference](https://proceedings.iclr.cc/paper_files/paper/2026/hash/d79ead018586772763ee1e486bd12b3a-Abstract-Conference.html) | 在昂贵高质量测量与多个成本、精度和相关性不同的预测代理之间分配预算，构造多预测器辅助估计。作者在LLM评测中比较估计误差，并给出MultiPPI的条件性理论分析。 |
| 2026 · ICLR | [Noisy but Valid: Robust Statistical Evaluation of LLMs with Imperfect Judges](https://proceedings.iclr.cc/paper_files/paper/2026/hash/08a67eb74bfb9ded9e949dd52973e997-Abstract-Conference.html) | 作者用少量人工标签估计自动评委的误判率，再检验模型的失败率是否低于指定上限。研究比较了校准误差对检验效力的影响。 |
| 2026 · ICLR | [SAFER: Risk-Constrained Sample-then-Filter in Large Language Models](https://proceedings.iclr.cc/paper_files/paper/2026/hash/582e9771ac8527cb6390e5e9444a0fee-Abstract-Conference.html) | 开放问答可能在抽样阶段就漏掉正确答案。SAFER 分别校准采样次数与过滤阈值，并在采样上限内无法满足风险要求时允许弃答。 |
| 2026 · ICLR | [Trained on Tokens, Calibrated on Concepts: The Emergence of Semantic Calibration in LLMs](https://proceedings.iclr.cc/paper_files/paper/2026/hash/39b228b1a83232b14a1c81b0ed5a7a05-Abstract-Conference.html) | 论文将含义相近的回答归为一类，考察模型给该类答案的置信度与实际正确率能否对应。作者发现，指令微调和链式推理会改变所测任务上的校准表现。 |
