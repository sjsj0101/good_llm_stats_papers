<!-- Generated from data/*.yaml by scripts/render.py. Do not edit directly. -->

# EMNLP 2026

[返回目录](../../README.md) · 14 篇

| 年份 / Venue | 论文 | 方法或应用与 LLM 的关系 |
| --- | --- | --- |
| 2026 · EMNLP | [Before You Poll with LLMs: A Deliberative Diagnostic Framework](https://aclanthology.org/2026.emnlp-main.2291/) | 研究让模拟受访者和真人接触相同的新增信息，再比较态度变化。作者发现，模拟回答即使在起点接近真人，也可能把变化方向预测反，或几乎不随材料变化。 |
| 2026 · EMNLP | [Beyond the Final Layer: Intermediate Representations for Better Multilingual Calibration in Large Language Models](https://aclanthology.org/2026.emnlp-main.958/) | 作者比较多语种问答中的置信度和实际正确率，发现部分非英语任务的校准误差偏大，接近输出端的中间层有时比最终层提供更好的置信度信号。 |
| 2026 · EMNLP | [CAS: Conformalized Agentic Search via Adaptive Retrieval and Policy Weighting](https://aclanthology.org/2026.emnlp-main.1054/) | 作者让搜索智能体随问题调整保留的文档数量，并用校准后的答案置信信息调整训练。文中报告，所测问答任务的准确率提高，重复搜索减少。 |
| 2026 · EMNLP | [CLASP: A Closed-Loop Behavior Alignment Framework for Social Media Agent Simulation](https://aclanthology.org/2026.emnlp-main.1426/) | CLASP 按用户行为预测中的偏差更新人物画像，再用新画像生成下一步动作。作者报告，在 Bluesky 行为序列上，模拟与真实行为更接近，长序列的表现也更稳定。 |
| 2026 · EMNLP | [Can LLMs Use Linguistic Uncertainty Markers to Reliably Reflect Intrinsic Confidence?](https://aclanthology.org/2026.emnlp-main.2529/) | 论文检验模型说“可能”等措辞时，对应的把握程度能否在不同任务间保持稳定。作者发现，措辞的相对排序较稳定，但对应的置信水平会随分布变化。 |
| 2026 · EMNLP | [Confidence Before Answering: A Paradigm Shift for Efficient LLM Uncertainty Estimation](https://aclanthology.org/2026.emnlp-main.1057/) | CoCA 让模型先报告本题答对的概率，再生成答案。作者报告，在数学、代码与事实问答测试中，置信度和实际正确率更接近，答案质量得以保持。 |
| 2026 · EMNLP | [Confident Rankings with Fewer Items: Adaptive LLM Evaluation with Continuous Scores](https://aclanthology.org/2026.emnlp-main.2068/) | 比较生成模型时，两个模型的得分差距有多大把握反映真实排序？作者把自适应测验推广到连续评分，报告在所测基准中，先校准题目再按需选题能用更少的题目恢复模型排序。 |
| 2026 · EMNLP | [Conformalized Large Language Models under Configuration Shift](https://aclanthology.org/2026.emnlp-main.786/) | 作者改变提示模板、解码温度和权重量化方式，发现沿用旧配置的校准结果时，预测集合可能漏掉更多正确答案，集合大小却变化不大。 |
| 2026 · EMNLP | [PALMs: Using Multi-Construct Grounded Rationales for Modeling Population Preferences in LLMs](https://aclanthology.org/2026.emnlp-main.888/) | PALMs 用心理和文化构念解释群体偏好，把生成的理由用于偏好训练。作者报告，在所测国家的人格、价值观、规范和道德任务上，这种训练优于其对照方法。 |
| 2026 · EMNLP | [PRICE: Preemptive Confidence Estimation in LLMs via Internal Representations](https://aclanthology.org/2026.emnlp-main.1445/) | PRICE 在模型开始作答前估计它答对的把握。作者报告，使用一次前向计算提取的信号，在所测模型与任务中可与依赖分类器的方法竞争。 |
| 2026 · EMNLP | [Per-Step Conformal Calibration Does Not Transfer to Agent Trajectories](https://aclanthology.org/2026.emnlp-main.1808/) | 逐步校准的智能体连续行动时，整条轨迹中至少一次超出阈值的概率会随步骤累积。作者报告，按步骤分配错误概率能改善所测任务的整段覆盖。 |
| 2026 · EMNLP | [Understanding Reliability in LLM-based Human Behavior Simulation](https://aclanthology.org/2026.emnlp-main.1269/) | 作者用 ReliMap 分开考察模型能否模拟某个人的回答，以及汇总后的回答能否匹配群体分布。提供个人特征可以减少部分偏差，但个体预测改善时，群体分布也可能偏得更远。 |
| 2026 · EMNLP | [When Accuracy Aligns and Fails: Diagnosing Human–LLM Response Alignment at Population Scale](https://aclanthology.org/2026.emnlp-main.1944/) | 作者把韩国大学入学考试的群体答题分布与模型作答对照。模型正确率与选项分布的相似程度有关，但汇总多少模型、选用哪些模型也会改变测得的一致性。 |
| 2026 · EMNLP | [When Calibration Rankings Reverse: Accuracy-Controlled Evaluation for Fair Comparison of LLMs](https://aclanthology.org/2026.emnlp-main.1144/) | 直接比较两个模型的校准误差，容易把答题正确率差异混进结论。作者报告，在对齐正确率后，部分模型原有的校准优势缩小，有些排名发生反转。 |
