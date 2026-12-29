<!-- Generated from data/*.yaml by scripts/render.py. Do not edit directly. -->

# ICML 2026

[返回目录](../../README.md) · 7 篇

| 年份 / Venue | 论文 | 方法或应用与 LLM 的关系 |
| --- | --- | --- |
| 2026 · ICML | [A Judge-Aware Ranking Framework for Evaluating Large Language Models without Ground Truth](https://proceedings.mlr.press/v306/xu26ay.html) | 缺少标准答案时，增加评审模型数量可能使错误排序看起来更确定。论文从成对判断中联合估计参评模型的潜在质量和评审模型的可靠性。 |
| 2026 · ICML | [A Probabilistic Framework for LLM-Based Model Discovery](https://proceedings.mlr.press/v306/wahl26a.html) | 作者把机制模型发现写成概率推断问题。语言模型反复修改候选模型，算法根据候选对数据的解释能力更新权重。作者在所测系统中报告后验预测检验有所改善。 |
| 2026 · ICML | [CauSciBench: Can LLMs Automate Causal Inference in Real-World Scientific Research?](https://proceedings.mlr.press/v306/acharya26a.html) | 在真实研究任务中，语言模型能写代码，却可能选错识别方法。CauSciBench 将变量和方法选择、效应计算与解释放在同一评测流程，作者报告真实数据上的表现弱于模拟数据。 |
| 2026 · ICML | [Efficient Inference for Noisy LLM-as-a-Judge Evaluation](https://proceedings.mlr.press/v306/chen26cq.html) | 把有系统误差的LLM评审视为带噪声代理，比较直接误分类校正与用少量人工标签校准的预测辅助推断；通过半参数效率理论分析均值、基准平均分或两两胜率的估计。 |
| 2026 · ICML | [How to Correctly Report LLM-as-a-Judge Evaluations](https://proceedings.mlr.press/v306/lee26bl.html) | 用模型判断回答是否合格时，误判会改变总体合格率。作者用人工标注的校准样本修正评审误差，构造同时考虑测试样本与校准样本波动的区间。 |
| 2026 · ICML | [Quantifying Biases in LLM-as-a-Judge Evaluations](https://proceedings.mlr.press/v306/dubois26a.html) | 评审模型可能偏好较长的回答或与自己同系列的模型。作者将这些偏好与待评价的能力放进同一统计模型，估计不同评分来源对结论的影响。 |
| 2026 · ICML | [Who can we trust? LLM-as-a-jury for Comparative Assessment](https://proceedings.mlr.press/v306/qian26i.html) | 不同模型做两两比较时，给出的胜出概率可能相互矛盾。作者在自然语言生成评价基准上报告，区分评审者的判别能力有助于改进简单平均得到的排名。 |
