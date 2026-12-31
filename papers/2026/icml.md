<!-- Generated from data/*.yaml by scripts/render.py. Do not edit directly. -->

# ICML 2026

[返回目录](../../README.md) · 15 篇

| 年份 / Venue | 论文 | 方法或应用与 LLM 的关系 |
| --- | --- | --- |
| 2026 · ICML | [A Judge-Aware Ranking Framework for Evaluating Large Language Models without Ground Truth](https://proceedings.mlr.press/v306/xu26ay.html) | 缺少标准答案时，增加评审模型数量可能使错误排序看起来更确定。论文从成对判断中联合估计参评模型的潜在质量和评审模型的可靠性。 |
| 2026 · ICML | [A Probabilistic Framework for LLM-Based Model Discovery](https://proceedings.mlr.press/v306/wahl26a.html) | 作者把机制模型发现写成概率推断问题。语言模型反复修改候选模型，算法根据候选对数据的解释能力更新权重。作者在所测系统中报告后验预测检验有所改善。 |
| 2026 · ICML | [Beyond Benchmarks: Toward Causally Faithful Evaluation of Large Language Models](https://proceedings.mlr.press/v306/tian26d.html) | 同一个模型在不同测评流程中可能得到不同分数。作者把模型、提示、解码方式和题目变化纳入同一实验设计，分析各环节及其组合对成绩的影响。 |
| 2026 · ICML | [Beyond Reactivity: Proactive Adaptive Conformal Inference for Online LLM Factuality](https://proceedings.mlr.press/v306/liu26eu.html) | 当用户关心的话题随时间变化时，历史误差可能来不及反映新的风险。作者将分布变化和近期覆盖偏差一起用于更新校准规则，在所测数据流上报告覆盖表现改善。 |
| 2026 · ICML | [CauSciBench: Can LLMs Automate Causal Inference in Real-World Scientific Research?](https://proceedings.mlr.press/v306/acharya26a.html) | 在真实研究任务中，语言模型能写代码，却可能选错识别方法。CauSciBench 将变量和方法选择、效应计算与解释放在同一评测流程，作者报告真实数据上的表现弱于模拟数据。 |
| 2026 · ICML | [CausalGame: Benchmarking Causal Thinking of LLM Agents in Games](https://proceedings.mlr.press/v306/chen26l.html) | CausalGame 让模型自行设计实验、收集观测并解释结果。作者发现，在存在隐藏混杂、选择偏差或测量噪声的游戏中，受测智能体常常无法找出决定结果的因果关系。 |
| 2026 · ICML | [Conformal Thinking: Risk Control for Reasoning on a Compute Budget](https://proceedings.mlr.press/v306/wang26hd.html) | 作者在验证集上校准提前停止推理的规则，分别处理模型已有较高把握和继续计算也难以答对的情形。在所测任务中，作者报告该规则能在给定风险目标下节约计算。 |
| 2026 · ICML | [Domain-Shift-Aware Conformal Prediction for Large Language Models](https://proceedings.mlr.press/v306/lin26t.html) | 当测试问题与校准样本来自不同领域时，直接沿用校准结果可能使预测集合漏掉更多正确答案。作者根据样本与问题的接近程度调整权重，在 MMLU 实验中报告了更稳定的覆盖率。 |
| 2026 · ICML | [Efficient Inference for Noisy LLM-as-a-Judge Evaluation](https://proceedings.mlr.press/v306/chen26cq.html) | 把有系统误差的LLM评审视为带噪声代理，比较直接误分类校正与用少量人工标签校准的预测辅助推断；通过半参数效率理论分析均值、基准平均分或两两胜率的估计。 |
| 2026 · ICML | [Generative Augmented Inference](https://proceedings.mlr.press/v306/lu26am.html) | 部分样本有人工标签，其余样本只有模型输出时，作者学习模型输出与人工标签之间的关系，用来改进统计估计。作者在所测数据中报告估计误差下降，区间表现改善。 |
| 2026 · ICML | [How to Correctly Report LLM-as-a-Judge Evaluations](https://proceedings.mlr.press/v306/lee26bl.html) | 用模型判断回答是否合格时，误判会改变总体合格率。作者用人工标注的校准样本修正评审误差，构造同时考虑测试样本与校准样本波动的区间。 |
| 2026 · ICML | [HumanLM: Simulating Users with State Alignment Beats Response Imitation](https://proceedings.mlr.press/v306/wu26k.html) | HumanLM 先生成描述用户信念和情绪的文字，再生成回答。作者根据真实回复训练模拟器，在公开数据评测和参与者研究中报告模拟回答更接近观察到的回答。 |
| 2026 · ICML | [Quantifying Biases in LLM-as-a-Judge Evaluations](https://proceedings.mlr.press/v306/dubois26a.html) | 评审模型可能偏好较长的回答或与自己同系列的模型。作者将这些偏好与待评价的能力放进同一统计模型，估计不同评分来源对结论的影响。 |
| 2026 · ICML | [Spiked-CFR: Causal Representation Learning from LLMs via Wasserstein Projection Pursuit](https://proceedings.mlr.press/v306/wang26ke.html) | 比较处理组与对照组的长文本时，高维表示使两组难以直接匹配。作者在低维投影中平衡组间差异，并在所测半合成与临床数据上报告效应估计表现改善。 |
| 2026 · ICML | [Who can we trust? LLM-as-a-jury for Comparative Assessment](https://proceedings.mlr.press/v306/qian26i.html) | 不同模型做两两比较时，给出的胜出概率可能相互矛盾。作者在自然语言生成评价基准上报告，区分评审者的判别能力有助于改进简单平均得到的排名。 |
