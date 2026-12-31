<!-- Generated from data/*.yaml by scripts/render.py. Do not edit directly. -->

# 因果估计与推断

[返回目录](../README.md) · 15 篇主目录论文

| 年份 / Venue | 论文 | 方法或应用与 LLM 的关系 |
| --- | --- | --- |
| 2026 · CLeaR | [IV Co-Scientist: Multi-Agent LLM Framework for Causal Instrumental Variable Discovery](https://proceedings.mlr.press/v323/sheth26a.html) | 提出多智能体 IV Co-Scientist，为给定处理—结果对提出、批判和改进工具变量，并检验能否复现已知及避开失效 IV。 |
| 2026 · CLeaR | [Retrieving Classes of Causal Orders with Inconsistent Knowledge Bases](https://proceedings.mlr.press/v323/baldo26a.html) | 把易幻觉的 LLM 因果知识转化为成对一致性分数，恢复因果顺序的抽象与最优无环竞赛图集合，并用于效应估计。 |
| 2026 · ICML | [CauSciBench: Can LLMs Automate Causal Inference in Real-World Scientific Research?](https://proceedings.mlr.press/v306/acharya26a.html) | 在真实研究任务中，语言模型能写代码，却可能选错识别方法。CauSciBench 将变量和方法选择、效应计算与解释放在同一评测流程，作者报告真实数据上的表现弱于模拟数据。 |
| 2026 · ICML | [Generative Augmented Inference](https://proceedings.mlr.press/v306/lu26am.html) | 部分样本有人工标签，其余样本只有模型输出时，作者学习模型输出与人工标签之间的关系，用来改进统计估计。作者在所测数据中报告估计误差下降，区间表现改善。 |
| 2026 · ICML | [Spiked-CFR: Causal Representation Learning from LLMs via Wasserstein Projection Pursuit](https://proceedings.mlr.press/v306/wang26ke.html) | 比较处理组与对照组的长文本时，高维表示使两组难以直接匹配。作者在低维投影中平衡组间差异，并在所测半合成与临床数据上报告效应估计表现改善。 |
| 2026 · JASA | [Causal Inference with Generative Artificial Intelligence: Application to Texts as Treatments](https://www.tandfonline.com/doi/full/10.1080/01621459.2026.2689629) | 利用生成或再生成文本的 LLM 内部表示，识别和估计指定文本特征对人类评价的平均因果效应。 |
| 2026 · Journal of Marketing Research | [Evaluating Novel Unstructured Treatments with Generative AI: A Causal Prediction Framework](https://journals.sagepub.com/doi/10.1177/00222437261476639) | 用 LLM 表示历史营销内容，并通过拒绝采样约束外推，预测新内容的因果效果。 |
| 2025 · ICLR | [Causal Order: The Key to Leveraging Imperfect Experts in Causal Inference](https://openreview.net/forum?id=9juyeCqL0u) | 指出成对提示无法区分直接与间接效应，提出以因果顺序作为 LLM 专家接口，并用三变量提示和投票减少环与下游效应误差。 |
| 2025 · ICML | [Isolated Causal Effects of Natural Language](https://proceedings.mlr.press/v267/lin25k.html) | 区分目标语言属性的独立效应与伴随属性效应，结合双重稳健估计、表示信息保真、重叠和敏感性分析。 |
| 2025 · ICML | [Preference Learning for AI Alignment: a Causal Perspective](https://proceedings.mlr.press/v267/kobalczyk25a.html) | 将 LLM 奖励模型的偏好学习放入因果框架，识别因果错识别、偏好异质性和用户特定混杂，并提出面向干预的数据收集要求。 |
| 2024 · NAACL | [DoubleLingo: Causal Estimation with Large Language Models](https://aclanthology.org/2024.naacl-short.71/) | 将 LLM 作为文本混杂变量的灵活 nuisance 模型嵌入双重机器学习，获得理论一致的因果效应估计。 |
| 2024 · NeurIPS | [COLD: Causal reasOning in cLosed Daily activities](https://proceedings.neurips.cc/paper_files/paper/2024/hash/09265e2568cf7a6ff47b506acbc2c6eb-Abstract-Conference.html) | 构建基于日常封闭活动的约 900 万个因果查询，在现实语义和形式验证之间搭桥，并以背门准则衡量事件因果强度。 |
| 2024 · NeurIPS | [Does Reasoning Emerge? Examining the Probabilities of Causation in Large Language Models](https://proceedings.neurips.cc/paper_files/paper/2024/hash/d5a1f97d2b922da92e880d13b7d2bf02-Abstract-Conference.html) | 以因果必要性概率和充分性概率为核心，建立评估 LLM 是否能近似现实推理机制的理论与实践框架。 |
| 2024 · UAI | [Optimizing Language Models for Human Preferences is a Causal Inference Problem](https://proceedings.mlr.press/v244/lin24a.html) | 把基于直接结果数据的语言模型偏好优化形式化为因果问题，提出 CPO 与双重稳健 DR-CPO 以降低偏差和方差。 |
| 2023 · EMNLP | [Text-Transport: Toward Learning Causal Effects of Natural Language](https://aclanthology.org/2023.emnlp-main.82/) | 用文本分布比权重迁移语言属性效应，比较 GPT-3 概率与嵌入分类器两种权重构造。 |
