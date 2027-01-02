<!-- Generated from data/*.yaml by scripts/render.py. Do not edit directly. -->

<div align="center">

# Good LLM Stats Papers

Curated research on LLMs, statistics, causal inference, marketing, and behavioral simulation.

2022–2026 · 计算机、统计、经济与营销：方法和应用

[![Papers](https://img.shields.io/badge/Papers-131-0B7285?style=flat-square)](#paper-index) [![Target%20venues](https://img.shields.io/badge/Target_venues-33-364FC7?style=flat-square)](docs/coverage.md) [![Verified](https://img.shields.io/badge/Verified-2026--09--09-5F3DC4?style=flat-square)](data/coverage.yaml) [![License](https://img.shields.io/badge/License-CC_BY_4.0-2B8A3E?style=flat-square)](LICENSE)

[**Suggest a Paper**](https://github.com/sjsj0101/good_llm_stats_papers/issues/new?template=paper-suggestion.yml)

</div>

## Scope

收集 LLM 与统计推断、因果发现/识别/估计、统计学习理论、不确定性评测和合成数据有效性有实质结合的研究，同时纳入营销研究、消费者/经济行为模拟、数字孪生与多智能体社会模拟的实证应用及验证数据集。主目录要求目标 venue 的正式发表或官方录用证据。

**排除**：以 LLM 使用、引入或普及为处理变量，研究其对生产率、就业、工资、学习或其他现实结果之因果效应的论文；仅将 causal language modeling 当作因果推断、仅讨论 inference acceleration、以及仅使用 LLM 写代码或润色的论文也不纳入。

期刊按首次正式在线发表年份归类，另保留卷期年份；会议采用会议年份。Findings、特别轨、综述、名单外期刊与预印本保留在补充列表。

本仓库是持续整理的证据目录，已补充营销与 simulation 应用。覆盖状态为 partial / search-only，不宣称逐年穷尽；未命中不代表该领域没有相关论文。保存原创中文摘要和来源链接，论文版权属于原作者及出版方。

## At a Glance

| Metric | Value |
| --- | ---: |
| 主目录论文 | 131 |
| 正式发表 / 官方已接收稿 | 130 / 1 |
| 补充 / 待核验 | 64 / 1 |
| 目标 venue / 年份单元 | 33 / 165 |
| 基础检索截止日 | 2026-09-09 |

后续定向增补的范围、日期与限制见[来源与核验](docs/sources.md)；不代表其他主题或全部 venue 已同步更新。

## How to Use

- [中文研究地图与 8 篇方法优先阅读](docs/research-map.zh.md)
- [营销与 simulation 应用指南](docs/marketing-simulation.md)
- [覆盖与缺口](docs/coverage.md) · [数据字段与口径](docs/metadata.md) · [来源与核验](docs/sources.md)
- [补充文献](docs/supplementary.md) · [待核验候选](docs/pending.md) · [官方已接收稿](docs/accepted.md)
- [CSV](exports/papers.csv) · [BibTeX](exports/references.bib) · [结构化主目录](data/papers.yaml)

## Browse by Topic

- [LLM 辅助统计推断](topics/stats-inference.md)：48 篇
- [统计学习理论与上下文学习](topics/statistical-theory.md)：24 篇
- [不确定性、校准与统计评测](topics/uncertainty.md)：53 篇
- [因果发现与识别](topics/causal-discovery.md)：13 篇
- [因果估计与推断](topics/causal-estimation.md)：15 篇
- [因果推理能力与评测](topics/causal-reasoning.md)：21 篇
- [LLM 的因果与概率分析](topics/causal-llm-analysis.md)：10 篇
- [合成数据与调查有效性](topics/synthetic-data.md)：20 篇
- [营销研究与消费者洞察](topics/marketing.md)：7 篇
- [LLM 行为、经济与社会模拟](topics/simulation.md)：17 篇

主题允许交叉，数量不可直接相加。

## Coverage: 2022–2026

| Venue | 2026 | 2025 | 2024 | 2023 | 2022 |
| --- | ---: | ---: | ---: | ---: | ---: |
| ICML | [15](papers/2026/icml.md) | [7](papers/2025/icml.md) | [1](papers/2024/icml.md) | [2](papers/2023/icml.md) | 0 |
| NeurIPS | [1](papers/2026/neurips.md) | [8](papers/2025/neurips.md) | [8](papers/2024/neurips.md) | [7](papers/2023/neurips.md) | [2](papers/2022/neurips.md) |
| ICLR | [7](papers/2026/iclr.md) | [2](papers/2025/iclr.md) | [3](papers/2024/iclr.md) | [1](papers/2023/iclr.md) | [1](papers/2022/iclr.md) |
| AISTATS | [2](papers/2026/aistats.md) | [2](papers/2025/aistats.md) | 0 | 0 | 0 |
| UAI | [1](papers/2026/uai.md) | [2](papers/2025/uai.md) | [1](papers/2024/uai.md) | 0 | 0 |
| COLT | [1](papers/2026/colt.md) | 0 | [1](papers/2024/colt.md) | 0 | 0 |
| CLeaR | [3](papers/2026/clear.md) | [1](papers/2025/clear.md) | 0 | 0 | 0 |
| ACL | [7](papers/2026/acl.md) | [1](papers/2025/acl.md) | [1](papers/2024/acl.md) | 0 | 0 |
| EMNLP | [14](papers/2026/emnlp.md) | [1](papers/2025/emnlp.md) | [1](papers/2024/emnlp.md) | [1](papers/2023/emnlp.md) | 0 |
| NAACL | 0 | 0 | [2](papers/2024/naacl.md) | 0 | 0 |
| AAAI | [1](papers/2026/aaai.md) | [1](papers/2025/aaai.md) | 0 | 0 | 0 |
| IJCAI | 0 | [1](papers/2025/ijcai.md) | 0 | 0 | 0 |
| KDD | 0 | [1](papers/2025/kdd.md) | 0 | 0 | 0 |
| JMLR | [1](papers/2026/jmlr.md) | 0 | [1](papers/2024/jmlr.md) | 0 | 0 |
| TMLR | 0 | 0 | [2](papers/2024/tmlr.md) | [1](papers/2023/tmlr.md) | 0 |
| TACL | [1](papers/2026/tacl.md) | 0 | 0 | 0 | 0 |
| AER | 0 | 0 | 0 | 0 | 0 |
| Econometrica | 0 | 0 | 0 | 0 | 0 |
| QJE | 0 | 0 | 0 | 0 | 0 |
| JPE | 0 | 0 | 0 | 0 | 0 |
| REStud | 0 | 0 | 0 | 0 | 0 |
| Review of Economics and Statistics | 0 | 0 | 0 | 0 | 0 |
| Journal of Econometrics | 0 | 0 | 0 | 0 | 0 |
| Quantitative Economics | 0 | 0 | 0 | 0 | 0 |
| Econometric Theory | 0 | 0 | 0 | 0 | 0 |
| JASA | [2](papers/2026/jasa.md) | [2](papers/2025/jasa.md) | 0 | 0 | 0 |
| JRSS-B | 0 | [1](papers/2025/jrss-b.md) | 0 | 0 | 0 |
| Annals of Statistics | 0 | [1](papers/2025/annals-of-statistics.md) | 0 | 0 | 0 |
| Biometrika | [1](papers/2026/biometrika.md) | 0 | 0 | 0 | 0 |
| Marketing Science | [1](papers/2026/marketing-science.md) | [1](papers/2025/marketing-science.md) | [3](papers/2024/marketing-science.md) | 0 | 0 |
| Journal of Marketing Research | [1](papers/2026/journal-of-marketing-research.md) | 0 | 0 | 0 | 0 |
| Journal of Marketing | 0 | 0 | [1](papers/2024/journal-of-marketing.md) | 0 | 0 |
| Journal of Consumer Research | 0 | 0 | 0 | 0 | 0 |

表格为已核验收录数；所有来源均未宣称穷尽，详细状态见 [coverage.yaml](data/coverage.yaml)。

## Browse by Year and Venue

- **2026** · [UAI](papers/2026/uai.md) — 1 篇
- **2026** · [TACL](papers/2026/tacl.md) — 1 篇
- **2026** · [NeurIPS](papers/2026/neurips.md) — 1 篇
- **2026** · [Marketing Science](papers/2026/marketing-science.md) — 1 篇
- **2026** · [Journal of Marketing Research](papers/2026/journal-of-marketing-research.md) — 1 篇
- **2026** · [JMLR](papers/2026/jmlr.md) — 1 篇
- **2026** · [JASA](papers/2026/jasa.md) — 2 篇
- **2026** · [ICML](papers/2026/icml.md) — 15 篇
- **2026** · [ICLR](papers/2026/iclr.md) — 7 篇
- **2026** · [EMNLP](papers/2026/emnlp.md) — 14 篇
- **2026** · [COLT](papers/2026/colt.md) — 1 篇
- **2026** · [CLeaR](papers/2026/clear.md) — 3 篇
- **2026** · [Biometrika](papers/2026/biometrika.md) — 1 篇
- **2026** · [AISTATS](papers/2026/aistats.md) — 2 篇
- **2026** · [ACL](papers/2026/acl.md) — 7 篇
- **2026** · [AAAI](papers/2026/aaai.md) — 1 篇
- **2025** · [UAI](papers/2025/uai.md) — 2 篇
- **2025** · [NeurIPS](papers/2025/neurips.md) — 8 篇
- **2025** · [Marketing Science](papers/2025/marketing-science.md) — 1 篇
- **2025** · [KDD](papers/2025/kdd.md) — 1 篇
- **2025** · [JRSS-B](papers/2025/jrss-b.md) — 1 篇
- **2025** · [JASA](papers/2025/jasa.md) — 2 篇
- **2025** · [IJCAI](papers/2025/ijcai.md) — 1 篇
- **2025** · [ICML](papers/2025/icml.md) — 7 篇
- **2025** · [ICLR](papers/2025/iclr.md) — 2 篇
- **2025** · [EMNLP](papers/2025/emnlp.md) — 1 篇
- **2025** · [CLeaR](papers/2025/clear.md) — 1 篇
- **2025** · [Annals of Statistics](papers/2025/annals-of-statistics.md) — 1 篇
- **2025** · [AISTATS](papers/2025/aistats.md) — 2 篇
- **2025** · [ACL](papers/2025/acl.md) — 1 篇
- **2025** · [AAAI](papers/2025/aaai.md) — 1 篇
- **2024** · [UAI](papers/2024/uai.md) — 1 篇
- **2024** · [TMLR](papers/2024/tmlr.md) — 2 篇
- **2024** · [NeurIPS](papers/2024/neurips.md) — 8 篇
- **2024** · [NAACL](papers/2024/naacl.md) — 2 篇
- **2024** · [Marketing Science](papers/2024/marketing-science.md) — 3 篇
- **2024** · [Journal of Marketing](papers/2024/journal-of-marketing.md) — 1 篇
- **2024** · [JMLR](papers/2024/jmlr.md) — 1 篇
- **2024** · [ICML](papers/2024/icml.md) — 1 篇
- **2024** · [ICLR](papers/2024/iclr.md) — 3 篇
- **2024** · [EMNLP](papers/2024/emnlp.md) — 1 篇
- **2024** · [COLT](papers/2024/colt.md) — 1 篇
- **2024** · [ACL](papers/2024/acl.md) — 1 篇
- **2023** · [TMLR](papers/2023/tmlr.md) — 1 篇
- **2023** · [NeurIPS](papers/2023/neurips.md) — 7 篇
- **2023** · [ICML](papers/2023/icml.md) — 2 篇
- **2023** · [ICLR](papers/2023/iclr.md) — 1 篇
- **2023** · [EMNLP](papers/2023/emnlp.md) — 1 篇
- **2022** · [NeurIPS](papers/2022/neurips.md) — 2 篇
- **2022** · [ICLR](papers/2022/iclr.md) — 1 篇

## Contributing

通过 [Suggest a Paper](https://github.com/sjsj0101/good_llm_stats_papers/issues/new?template=paper-suggestion.yml) 提交论文链接与方法相关性说明，由维护者审核。也可修改 `data/*.yaml` 后提交 PR。

```bash
python3 -m pip install -r requirements-dev.txt
python3 scripts/render.py
python3 scripts/validate.py
python3 scripts/render.py --check
```

详见 [CONTRIBUTING.md](CONTRIBUTING.md)。

## Paper Index

### UAI 2026

| 年份 / Venue | 论文 | 方法或应用与 LLM 的关系 |
| --- | --- | --- |
| 2026 · UAI | [Leveraging Large Language Models for Causal Discovery: a Constraint-based, Argumentation-driven Approach](https://proceedings.mlr.press/v337/li26e.html) | 提出 ABAPC-LLM，将 LLM 从变量名和描述提取的语义结构约束作为不完美专家意见，与统计证据通过因果假设论证框架保守整合。 |

### TACL 2026

| 年份 / Venue | 论文 | 方法或应用与 LLM 的关系 |
| --- | --- | --- |
| 2026 · TACL | [Psychometric Item Validation Using Virtual Respondents with Trait-Response Mediators](https://aclanthology.org/2026.tacl-1.63/) | 相同心理特质可以通过不同途径影响作答。作者让虚拟受访者分别模拟这些途径，筛查回答与目标特质的关联能否保持稳定，并报告这种筛选有助于识别合适的量表题目。 |

### NeurIPS 2026

| 年份 / Venue | 论文 | 方法或应用与 LLM 的关系 |
| --- | --- | --- |
| 2026 · NeurIPS · 已接收稿 | [Prediction-Powered Inference Across Many Tasks for AI Evaluation and Social Science Research](https://neurips.cc/virtual/2026/poster/149115) | 在多个相关评测任务之间学习代理评分的重新校准关系，再用每个任务自己的人工标签校正估计。作者在语言模型选举信息回答的审计中检验少量标注下的区间效率，并强调单任务推断仍须依赖该任务的数据。 |

### Marketing Science 2026

| 年份 / Venue | 论文 | 方法或应用与 LLM 的关系 |
| --- | --- | --- |
| 2026 · Marketing Science | [Large Language Models for Market Research: A Data-Augmentation Approach](https://pubsonline.informs.org/doi/10.1287/mksc.2025.0009) | 用少量人类数据校正 LLM 合成选择数据，提高联合分析中的偏好估计效率。 |

### Journal of Marketing Research 2026

| 年份 / Venue | 论文 | 方法或应用与 LLM 的关系 |
| --- | --- | --- |
| 2026 · Journal of Marketing Research | [Evaluating Novel Unstructured Treatments with Generative AI: A Causal Prediction Framework](https://journals.sagepub.com/doi/10.1177/00222437261476639) | 用 LLM 表示历史营销内容，并通过拒绝采样约束外推，预测新内容的因果效果。 |

### JMLR 2026

| 年份 / Venue | 论文 | 方法或应用与 LLM 的关系 |
| --- | --- | --- |
| 2026 · JMLR | [UQLM: A Python Package for Uncertainty Quantification in Large Language Models](https://www.jmlr.org/papers/v27/25-1557.html) | 提供统一的LLM不确定性量化软件接口，把多类幻觉检测和回答可靠性评分标准化为0到1的置信分数，并支持黑盒与白盒模型。 |

### JASA 2026

| 年份 / Venue | 论文 | 方法或应用与 LLM 的关系 |
| --- | --- | --- |
| 2026 · JASA | [Causal Inference with Generative Artificial Intelligence: Application to Texts as Treatments](https://www.tandfonline.com/doi/full/10.1080/01621459.2026.2689629) | 利用生成或再生成文本的 LLM 内部表示，识别和估计指定文本特征对人类评价的平均因果效应。 |
| 2026 · JASA | [Towards Better Statistical Understanding of Watermarking LLMs](https://www.tandfonline.com/doi/full/10.1080/01621459.2026.2618290) | 把红绿词表水印的质量—可检测性权衡写成约束优化问题，并给出在线生成算法和渐近最优性分析。 |

### ICML 2026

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

### ICLR 2026

| 年份 / Venue | 论文 | 方法或应用与 LLM 的关系 |
| --- | --- | --- |
| 2026 · ICLR | [CoFact: Conformal Factuality Guarantees for Language Models under Covariate Shift](https://proceedings.iclr.cc/paper_files/paper/2026/hash/bd074b828bbd782d4bece89306caff84-Abstract-Conference.html) | CoFact 针对提问分布随时间变化的情形，在线估计权重并重新校准事实过滤阈值。作者给出平均幻觉率偏离目标值的界。 |
| 2026 · ICLR | [Counterfactual LLM-based Framework for Measuring Rhetorical Style](https://proceedings.iclr.cc/paper_files/paper/2026/hash/085b4b5d1f81ad9e057ad2b3de922ad4-Abstract-Conference.html) | 研究让多个模型角色围绕同一研究内容改写，再将成对风格判断转成量表。作者将量表与人工判断比较，并在会议投稿样本中研究措辞和后续关注度的关联。 |
| 2026 · ICLR | [Multi-LLM Adaptive Conformal Inference for Reliable LLM Response](https://proceedings.iclr.cc/paper_files/paper/2026/hash/b7971d31a7d5eb0f1eed2f8f6f368195-Abstract-Conference.html) | MACI 合并多个模型对陈述的评分，并按组校准筛选标准。作者在所测任务中报告，在达到目标覆盖率时能保留更多内容。 |
| 2026 · ICLR | [Multiple-Prediction-Powered Inference](https://proceedings.iclr.cc/paper_files/paper/2026/hash/d79ead018586772763ee1e486bd12b3a-Abstract-Conference.html) | 在昂贵高质量测量与多个成本、精度和相关性不同的预测代理之间分配预算，构造多预测器辅助估计。作者在LLM评测中比较估计误差，并给出MultiPPI的条件性理论分析。 |
| 2026 · ICLR | [Noisy but Valid: Robust Statistical Evaluation of LLMs with Imperfect Judges](https://proceedings.iclr.cc/paper_files/paper/2026/hash/08a67eb74bfb9ded9e949dd52973e997-Abstract-Conference.html) | 作者用少量人工标签估计自动评委的误判率，再检验模型的失败率是否低于指定上限。研究比较了校准误差对检验效力的影响。 |
| 2026 · ICLR | [SAFER: Risk-Constrained Sample-then-Filter in Large Language Models](https://proceedings.iclr.cc/paper_files/paper/2026/hash/582e9771ac8527cb6390e5e9444a0fee-Abstract-Conference.html) | 开放问答可能在抽样阶段就漏掉正确答案。SAFER 分别校准采样次数与过滤阈值，并在采样上限内无法满足风险要求时允许弃答。 |
| 2026 · ICLR | [Trained on Tokens, Calibrated on Concepts: The Emergence of Semantic Calibration in LLMs](https://proceedings.iclr.cc/paper_files/paper/2026/hash/39b228b1a83232b14a1c81b0ed5a7a05-Abstract-Conference.html) | 论文将含义相近的回答归为一类，考察模型给该类答案的置信度与实际正确率能否对应。作者发现，指令微调和链式推理会改变所测任务上的校准表现。 |

### EMNLP 2026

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

### COLT 2026

| 年份 / Venue | 论文 | 方法或应用与 LLM 的关系 |
| --- | --- | --- |
| 2026 · COLT | [Universal Priors: Solving Empirical Bayes via Bayesian Inference and Pretraining](https://proceedings.mlr.press/v336/cannella26a.html) | 把经验贝叶斯问题改写为在合成任务分布上预训练后进行贝叶斯预测，并在Poisson经验贝叶斯中给出接近最优的统一遗憾界与后验收缩结果。 |

### CLeaR 2026

| 年份 / Venue | 论文 | 方法或应用与 LLM 的关系 |
| --- | --- | --- |
| 2026 · CLeaR | [IV Co-Scientist: Multi-Agent LLM Framework for Causal Instrumental Variable Discovery](https://proceedings.mlr.press/v323/sheth26a.html) | 提出多智能体 IV Co-Scientist，为给定处理—结果对提出、批判和改进工具变量，并检验能否复现已知及避开失效 IV。 |
| 2026 · CLeaR | [Retrieving Classes of Causal Orders with Inconsistent Knowledge Bases](https://proceedings.mlr.press/v323/baldo26a.html) | 把易幻觉的 LLM 因果知识转化为成对一致性分数，恢复因果顺序的抽象与最优无环竞赛图集合，并用于效应估计。 |
| 2026 · CLeaR | [Unveiling Causal Calibration: How LLM Scale Influences Statistical Information Interpolation](https://proceedings.mlr.press/v323/englberger26a.html) | 作者研究模型能否把表格和情景中隐含的统计信息，与文字明确陈述的概率或因果关系结合。实验提示，较大模型在两类信息之间的迁移较明显。 |

### Biometrika 2026

| 年份 / Venue | 论文 | 方法或应用与 LLM 的关系 |
| --- | --- | --- |
| 2026 · Biometrika | [Optimal watermark generation under Type I and Type II errors](https://doi.org/10.1093/biomet/asag049) | 在同时约束第一类和第二类错误下求解LLM水印生成的最小保真损失，并构造达到下界的分布与采样规则。 |

### AISTATS 2026

| 年份 / Venue | 论文 | 方法或应用与 LLM 的关系 |
| --- | --- | --- |
| 2026 · AISTATS | [An Information-Theoretic Approach to Understanding Transformers’ In-Context Learning of Variable-Order Markov Chains](https://proceedings.mlr.press/v300/zhou26b.html) | 研究Transformer在上下文中学习变阶马尔可夫链的有限样本准确率，并构造可精确实现贝叶斯context-tree weighting的多层Transformer。 |
| 2026 · AISTATS | [Evaluation of Large Language Models via Coupled Token Generation](https://proceedings.mlr.press/v300/benz26a.html) | 建立共享外生随机性的耦合自回归因果模型，使不同 LLM 在相同随机源下比较，并证明基准评测可显著减少样本。 |

### ACL 2026

| 年份 / Venue | 论文 | 方法或应用与 LLM 的关系 |
| --- | --- | --- |
| 2026 · ACL | [Can Large Language Models Infer Causal Relationships from Real-World Text?](https://aclanthology.org/2026.acl-long.1003/) | 构建来自真实学术文献的 ReCITE 基准，按显式性、关系数量、文本长度和领域评估 LLM 从复杂文本推断因果关系。 |
| 2026 · ACL | [Demystifying Uncertainty in LLMs: Active Calibration between Concepts and Human Evaluations](https://aclanthology.org/2026.acl-long.259/) | 信息不全时，模型可以先问一个澄清问题。作者用校准误差选择追问内容，报告互动后模型对任务的判断与评价信号更一致。 |
| 2026 · ACL | [METER: Evaluating Multi-Level Contextual Causal Reasoning in Large Language Models](https://aclanthology.org/2026.acl-long.1668/) | 提出 METER，在统一上下文中覆盖因果阶梯三层，并结合错误模式与内部信息流追踪分析 LLM 随层级上升的性能退化。 |
| 2026 · ACL | [NoisyCausal: A Benchmark for Evaluating Causal Reasoning Under Structured Noise](https://aclanthology.org/2026.acl-long.1833/) | 构建从真值因果图生成、含干扰项、数值扰动、混杂与部分可观测性的 NoisyCausal，并提出显式构图后再推理的模块化方法。 |
| 2026 · ACL | [Quantifying Aleatoric Uncertainty of In-Context Learning for Robust Measure of LLM Prediction Confidence](https://aclanthology.org/2026.acl-long.95/) | 少样本提示后的低置信度可能来自数据噪声，也可能来自模型没学会任务。作者用模型内部表示估计前一种不确定性，在合成任务和真实数据上分别检验两种来源。 |
| 2026 · ACL | [Survey Response Generation: Generating Closed-Ended Survey Responses In-Silico with Large Language Models](https://aclanthology.org/2026.acl-long.1927/) | 同一份封闭式问卷，如何让模型选出答案会影响模拟结果。作者报告，在所测政治态度调查中，限定可选答案的生成方法总体表现较好，要求给出推理过程的收益并不稳定。 |
| 2026 · ACL | [Valid Survey Simulations with Limited Human Data: The Roles of Prompting, Fine-Tuning, and Rectification](https://aclanthology.org/2026.acl-long.498/) | 比较LLM调查回答的提示、微调与PPI式事后校正，显示仅合成带来显著偏差，而把多数有限真人预算用于校正可大幅降低总体均值估计偏差。 |

### AAAI 2026

| 年份 / Venue | 论文 | 方法或应用与 LLM 的关系 |
| --- | --- | --- |
| 2026 · AAAI | [CounterBench: Evaluating and Improving Counterfactual Reasoning in Large Language Models](https://ojs.aaai.org/index.php/AAAI/article/view/40287) | 构建 1200 道基于形式规则的 CounterBench，覆盖多种因果图、难度和无意义名称，并提出迭代推理与回溯方法 CoIn。 |

### UAI 2025

| 年份 / Venue | 论文 | 方法或应用与 LLM 的关系 |
| --- | --- | --- |
| 2025 · UAI | [Multi-group Uncertainty Quantification for Long-form Text Generation](https://proceedings.mlr.press/v286/liu25a.html) | 揭示长文本声明校准和共形保证在总体上成立却可在群组内失效，并用多重校准与多重有效共形预测改善群组内保证。 |
| 2025 · UAI | [The Consistency Hypothesis in Uncertainty Quantification for Large Language Models](https://proceedings.mlr.press/v286/xiao25a.html) | 把“生成一致性可代理置信度”形式化为三个可检验命题，设计统计检验与符合度指标，并据此构造无数据黑箱UQ方法。 |

### NeurIPS 2025

| 年份 / Venue | 论文 | 方法或应用与 LLM 的关系 |
| --- | --- | --- |
| 2025 · NeurIPS | [Conformal Information Pursuit for Interactively Guiding Large Language Models](https://proceedings.neurips.cc/paper_files/paper/2025/hash/823a3d2cf462fb815978314023e48f65-Abstract-Conference.html) | 用共形预测集合平均大小替代失准的LLM条件熵来指导顺序提问，在交互问答中减少查询并保持预测能力。 |
| 2025 · NeurIPS | [Conformal Prediction Beyond the Seen: A Missing Mass Perspective for Uncertainty Quantification in Generative Models](https://proceedings.neurips.cc/paper_files/paper/2025/hash/2e5911cb61db978c225cf62b6c029192-Abstract-Conference.html) | 在仅能查询黑箱生成模型时，以missing mass和Good–Turing估计构造CPQ，联合权衡覆盖、查询预算与预测集合信息量。 |
| 2025 · NeurIPS | [Exploiting LLMs for Automatic Hypothesis Assessment via a Logit-Based Calibrated Prior](https://proceedings.neurips.cc/paper_files/paper/2025/hash/338b4df24eeed6767d6f72b983b845ce-Abstract-Conference.html) | 从LLM输出logit诱导变量对相关系数的连续校准先验，用先验预期程度衡量观察相关关系的新颖性，并报告可信区间覆盖。 |
| 2025 · NeurIPS | [Revealing Multimodal Causality with Large Language Models](https://proceedings.neurips.cc/paper_files/paper/2025/hash/92e9846e694ccee9c80260d47053d8b5-Abstract-Conference.html) | 提出 MLLM-CD，从多模态非结构化数据发现因果因子与关系，结合对比因子发现、统计结构学习和多模态反事实迭代。 |
| 2025 · NeurIPS | [Scaling Up Active Testing to Large Language Models](https://proceedings.neurips.cc/paper_files/paper/2025/hash/fdb11be1acf5e3724737dd585e590146-Abstract-Conference.html) | 评估大模型时，如何用有限的标注预算估计整个测试集的平均损失？作者用较小的模型挑选信息量高的样本，再按抽样方式调整权重。在所测任务中，这种方法通常比随机抽样估得更准。 |
| 2025 · NeurIPS | [Self-Verification Provably Prevents Model Collapse in Recursive Synthetic Training](https://proceedings.neurips.cc/paper_files/paper/2025/hash/3380e8116452e0efbf36f35d95e88c94-Abstract-Conference.html) | 证明递归合成训练在缺少足量真实数据时产生指数误差增长，并给出仅靠模型内部置信度自验证即可避免崩溃的有限样本误差界。 |
| 2025 · NeurIPS | [Signal and Noise: A Framework for Reducing Uncertainty in Language Model Evaluation](https://proceedings.neurips.cc/paper_files/paper/2025/hash/18b3b2947174ae9b1a8fc91ff89f4eb6-Abstract-Conference.html) | 定义基准区分模型的信号与对训练步随机性的噪声，分析信噪比对小规模决策和缩放律预测误差的影响，并测试降低噪声的干预。 |
| 2025 · NeurIPS | [TwinMarket: A Scalable Behavioral and Social Simulation for Financial Markets](https://proceedings.neurips.cc/paper_files/paper/2025/hash/5bf234ecf83cd77bc5b77a24ba9338b0-Abstract-Conference.html) | 在股票市场与社交环境中模拟异质投资者，研究个体互动形成的市场集体现象。 |

### Marketing Science 2025

| 年份 / Venue | 论文 | 方法或应用与 LLM 的关系 |
| --- | --- | --- |
| 2025 · Marketing Science · 数据报告 | [Database Report: Twin-2K-500: A Data Set for Building Digital Twins of over 2,000 People Based on Their Answers to over 500 Questions](https://pubsonline.informs.org/doi/10.1287/mksc.2025.0262) | 提供 2,058 人、四轮、500 多道问题的数据及重测基准，用于构建和验证个人数字孪生。 |

### KDD 2025

| 年份 / Venue | 论文 | 方法或应用与 LLM 的关系 |
| --- | --- | --- |
| 2025 · KDD | [Causal Discovery through Synergizing Large Language Model and Data-Driven Reasoning](https://doi.org/10.1145/3711896.3736874) | LLM-CD 将变量语义先验与数据驱动的因果发现迭代结合。 |

### JRSS-B 2025

| 年份 / Venue | 论文 | 方法或应用与 LLM 的关系 |
| --- | --- | --- |
| 2025 · JRSS-B | [Robust detection of watermarks for large language models under human edits](https://doi.org/10.1093/jrsssb/qkaf056) | 研究人工编辑后LLM水印的稳健检测，提出截断拟合优度检验并刻画不同编辑强度下的检测边界。 |

### JASA 2025

| 年份 / Venue | 论文 | 方法或应用与 LLM 的关系 |
| --- | --- | --- |
| 2025 · JASA | [Debiasing Watermarks for Large Language Models via Maximal Coupling](https://www.tandfonline.com/doi/abs/10.1080/01621459.2025.2520455) | 用最大耦合构造无偏LLM水印，在保持原生成分布的同时维持可检测性，并分析其统计性质。 |
| 2025 · JASA | [On the Algorithmic Bias of Aligning Large Language Models with RLHF: Preference Collapse and Matching Regularization](https://www.tandfonline.com/doi/abs/10.1080/01621459.2025.2555067) | 研究RLHF中标准KL正则化导致奖励最大化与目标偏好分布错配的算法偏差，并提出概率匹配正则化。 |

### IJCAI 2025

| 年份 / Venue | 论文 | 方法或应用与 LLM 的关系 |
| --- | --- | --- |
| 2025 · IJCAI | [Causal-aware Large Language Models: Enhancing Decision-Making Through Learning, Adapting and Acting](https://www.ijcai.org/proceedings/2025/478) | 用 LLM 初始化环境因果图，再利用环境反馈更新结构并指导决策。 |

### ICML 2025

| 年份 / Venue | 论文 | 方法或应用与 LLM 的关系 |
| --- | --- | --- |
| 2025 · ICML | [Can Transformers Learn Full Bayesian Inference in Context?](https://proceedings.mlr.press/v267/reuter25a.html) | 构建可在上下文中输出完整后验样本的Transformer框架，覆盖广义线性模型与潜因子模型，并与MCMC和变分推断比较。 |
| 2025 · ICML | [Collapse or Thrive: Perils and Promises of Synthetic Data in a Self-Generating World](https://proceedings.mlr.press/v267/kazdan25a.html) | 比较纯替换、累积混合及固定子样本三种递归合成训练流程，在高斯估计、核密度估计和语言模型微调中区分爆炸崩溃、稳定与缓慢退化。 |
| 2025 · ICML | [How to Synthesize Text Data without Model Collapse?](https://proceedings.mlr.press/v267/zhu25d.html) | 发现合成文本比例与LM性能负相关，并以分布偏移和n-gram过度集中解释；提出对人类文本做token编辑的半合成方案并给出有限测试误差上界。 |
| 2025 · ICML | [Internal Causal Mechanisms Robustly Predict Language Model Out-of-Distribution Behaviors](https://proceedings.mlr.press/v267/huang25af.html) | 用内部因果变量进行反事实模拟和值探测，在符号操作、知识检索和指令跟随任务上预测 LLM 分布外正确性。 |
| 2025 · ICML | [Isolated Causal Effects of Natural Language](https://proceedings.mlr.press/v267/lin25k.html) | 区分目标语言属性的独立效应与伴随属性效应，结合双重稳健估计、表示信息保真、重叠和敏感性分析。 |
| 2025 · ICML | [Preference Learning for AI Alignment: a Causal Perspective](https://proceedings.mlr.press/v267/kobalczyk25a.html) | 将 LLM 奖励模型的偏好学习放入因果框架，识别因果错识别、偏好异质性和用户特定混杂，并提出面向干预的数据收集要求。 |
| 2025 · ICML | [Teaching Transformers Causal Reasoning through Axiomatic Training](https://proceedings.mlr.press/v267/vashishtha25a.html) | 提出因果公理训练，将传递性和 d-separation 等规则转化为示范，使小型 transformer 能从线性链泛化到更长、反序和分支图。 |

### ICLR 2025

| 年份 / Venue | 论文 | 方法或应用与 LLM 的关系 |
| --- | --- | --- |
| 2025 · ICLR | [Causal Order: The Key to Leveraging Imperfect Experts in Causal Inference](https://openreview.net/forum?id=9juyeCqL0u) | 指出成对提示无法区分直接与间接效应，提出以因果顺序作为 LLM 专家接口，并用三变量提示和投票减少环与下游效应误差。 |
| 2025 · ICLR | [Conformal Language Model Reasoning with Coherent Factuality](https://iclr.cc/virtual/2025/poster/30640) | 定义考虑推理步骤依赖的“连贯事实性”，在可推导图的子图上使用分割共形预测，过滤并排序LLM推理声明。 |

### EMNLP 2025

| 年份 / Venue | 论文 | 方法或应用与 LLM 的关系 |
| --- | --- | --- |
| 2025 · EMNLP | [Benchmarking Debiasing Methods for LLM-based Parameter Estimates](https://aclanthology.org/2025.emnlp-main.1000/) | 在有限专家标注下比较PPI与设计型监督学习对LLM文本标注所致参数偏差的修正，刻画随标注量变化的偏差—方差权衡。 |

### CLeaR 2025

| 年份 / Venue | 论文 | 方法或应用与 LLM 的关系 |
| --- | --- | --- |
| 2025 · CLeaR | [Counterfactual Token Generation in Large Language Models](https://proceedings.mlr.press/v275/chatzi25a.html) | 基于 Gumbel-Max 结构因果模型建立 token 生成的反事实耦合，使现有 LLM 无需微调即可生成“若早先 token 不同”的反事实文本。 |

### Annals of Statistics 2025

| 年份 / Venue | 论文 | 方法或应用与 LLM 的关系 |
| --- | --- | --- |
| 2025 · Annals of Statistics | [A statistical framework of watermarks for large language models: Pivot, detection efficiency and optimal rules](https://projecteuclid.org/journals/annals-of-statistics/volume-53/issue-1/A-statistical-framework-of-watermarks-for-large-language-models/10.1214/24-AOS2468.short) | 建立LLM水印统一统计框架，以枢轴量和大偏差效率比较检测规则并推导最优检验。 |

### AISTATS 2025

| 年份 / Venue | 论文 | 方法或应用与 LLM 的关系 |
| --- | --- | --- |
| 2025 · AISTATS | [On Subjective Uncertainty Quantification and Calibration in Natural Language Generation](https://proceedings.mlr.press/v258/wang25i.html) | 从贝叶斯决策论定义自由文本生成的任务相关主观不确定性与校准，并以缺失数据和超额风险刻画认知不确定性。 |
| 2025 · AISTATS | [What and How does In-Context Learning Learn? Bayesian Model Averaging, Parameterization, and Generalization](https://proceedings.mlr.press/v258/zhang25d.html) | 证明理想预训练LLM在动态提示模型下执行贝叶斯模型平均，并用PAC-Bayes界分解预训练误差，得到上下文平均误差率。 |

### ACL 2025

| 年份 / Venue | 论文 | 方法或应用与 LLM 的关系 |
| --- | --- | --- |
| 2025 · ACL | [On the Reliability of Large Language Models for Causal Discovery](https://aclanthology.org/2025.acl-long.471/) | 利用可访问预训练语料的 OLMo 和 BLOOM 分析 LLM 因果发现的可靠性，区分记忆、错误预训练关系和上下文变化的影响。 |

### AAAI 2025

| 年份 / Venue | 论文 | 方法或应用与 LLM 的关系 |
| --- | --- | --- |
| 2025 · AAAI | [Causal Prompting: Debiasing Large Language Model Prompting Based on Front-Door Adjustment](https://ojs.aaai.org/index.php/AAAI/article/view/34777) | 将思维链设为中介，利用前门调整构造去偏提示方法。 |

### UAI 2024

| 年份 / Venue | 论文 | 方法或应用与 LLM 的关系 |
| --- | --- | --- |
| 2024 · UAI | [Optimizing Language Models for Human Preferences is a Causal Inference Problem](https://proceedings.mlr.press/v244/lin24a.html) | 把基于直接结果数据的语言模型偏好优化形式化为因果问题，提出 CPO 与双重稳健 DR-CPO 以降低偏差和方差。 |

### TMLR 2024

| 年份 / Venue | 论文 | 方法或应用与 LLM 的关系 |
| --- | --- | --- |
| 2024 · TMLR | [Causal Reasoning and Large Language Models: Opening a New Frontier for Causality](https://openreview.net/forum?id=mqoxLkX210) | 系统评测 LLM 生成因果论证的能力，涵盖成对因果发现、反事实推理和事件必要性/充分性，并讨论与形式因果工具结合。 |
| 2024 · TMLR | [Generating with Confidence: Uncertainty Quantification for Black-box Large Language Models](https://openreview.net/forum?id=DWkJCSxKU5) | 面向只能采样、不能读取logit的黑盒LLM，区分候选回答间的语义离散度与单个回答的可靠置信度，并用该不确定性支持选择性生成和幻觉检测。 |

### NeurIPS 2024

| 年份 / Venue | 论文 | 方法或应用与 LLM 的关系 |
| --- | --- | --- |
| 2024 · NeurIPS | [Benchmarking LLMs via Uncertainty Quantification](https://proceedings.neurips.cc/paper_files/paper/2024/hash/1bdcb065d40203a00bd39831153338bb-Abstract-Datasets_and_Benchmarks_Track.html) | 建立把共形预测不确定性纳入LLM基准评估的框架，比较九个模型系列在五类NLP任务中的准确率与确定性。 |
| 2024 · NeurIPS | [COLD: Causal reasOning in cLosed Daily activities](https://proceedings.neurips.cc/paper_files/paper/2024/hash/09265e2568cf7a6ff47b506acbc2c6eb-Abstract-Conference.html) | 构建基于日常封闭活动的约 900 万个因果查询，在现实语义和形式验证之间搭桥，并以背门准则衡量事件因果强度。 |
| 2024 · NeurIPS | [Discovery of the Hidden World with Large Language Models](https://proceedings.neurips.cc/paper_files/paper/2024/hash/b99a07486702417d3b1bd64ec2cf74ad-Abstract-Conference.html) | 提出 COAT，让 LLM 从非结构化观测提出并标注高层变量，再由因果发现算法构图并反馈迭代改进变量。 已关联2026年JMLR扩展版，不另计篇数。 |
| 2024 · NeurIPS | [Does Reasoning Emerge? Examining the Probabilities of Causation in Large Language Models](https://proceedings.neurips.cc/paper_files/paper/2024/hash/d5a1f97d2b922da92e880d13b7d2bf02-Abstract-Conference.html) | 以因果必要性概率和充分性概率为核心，建立评估 LLM 是否能近似现实推理机制的理论与实践框架。 |
| 2024 · NeurIPS | [Large language model validity via enhanced conformal prediction methods](https://proceedings.neurips.cc/paper_files/paper/2024/hash/d02ff1aeaa5c268dc34790dd1ad21526-Abstract-Conference.html) | 针对LLM回答过滤的条件有效性与效用损失，扩展条件共形方法以自适应放宽保证，并通过可微条件共形过程改进评分器。 |
| 2024 · NeurIPS | [Prediction-Powered Ranking of Large Language Models](https://proceedings.neurips.cc/paper_files/paper/2024/hash/cd47cd67caa87f5b1944e00f6781598f-Abstract-Conference.html) | 用少量人类两两偏好和大量强LLM偏好构造每个候选模型的排名集合，并给出对人类偏好真排名的渐近覆盖保证。 |
| 2024 · NeurIPS | [Stratified Prediction-Powered Inference for Effective Hybrid Evaluation of Language Models](https://proceedings.neurips.cc/paper_files/paper/2024/hash/c9fcd02e6445c7dfbad6986abee53d0d-Abstract-Conference.html) | 提出分层预测增强推断StratPPI，以少量人工标签和大量自动标签构造任意维参数的有效置信区间，并通过分层与样本分配提高LLM评估效率。 |
| 2024 · NeurIPS | [Unveiling Causal Reasoning in Large Language Models: Reality or Mirage?](https://proceedings.neurips.cc/paper_files/paper/2024/hash/af2bb2b2280d36f8842e440b4e275152-Abstract-Conference.html) | 以新鲜语料 CausalProbe-2024 区分参数记忆与真正因果推理，并提出结合一般知识和目标提示的 G²-Reasoner。 |

### NAACL 2024

| 年份 / Venue | 论文 | 方法或应用与 LLM 的关系 |
| --- | --- | --- |
| 2024 · NAACL | [ARES: An Automated Evaluation Framework for Retrieval-Augmented Generation Systems](https://aclanthology.org/2024.naacl-long.20/) | 以合成训练数据训练轻量语言模型评审器，并用少量人工标注通过PPI校正，估计RAG系统的上下文相关性、忠实性和答案相关性。 |
| 2024 · NAACL | [DoubleLingo: Causal Estimation with Large Language Models](https://aclanthology.org/2024.naacl-short.71/) | 将 LLM 作为文本混杂变量的灵活 nuisance 模型嵌入双重机器学习，获得理论一致的因果效应估计。 |

### Marketing Science 2024

| 年份 / Venue | 论文 | 方法或应用与 LLM 的关系 |
| --- | --- | --- |
| 2024 · Marketing Science | [Can AI and AI-Hybrids Detect Persuasion Skills? Salesforce Hiring with Conversational Video Interviews](https://pubsonline.informs.org/doi/10.1287/mksc.2023.0149) | 把销售访谈的语言、互动和肢体线索转为理论驱动特征，以专家评分作为预测目标，比较AI与人机联合评价。提供LLM参与营销能力测量和人员筛选的应用案例。 |
| 2024 · Marketing Science | [Frontiers: Can Large Language Models Capture Human Preferences?](https://pubsonline.informs.org/doi/10.1287/mksc.2023.0306) | 比较 LLM 与人类跨期偏好，并用 chain-of-thought conjoint 分析偏好差异。 |
| 2024 · Marketing Science | [Frontiers: Determining the Validity of Large Language Models for Automated Perceptual Analysis](https://pubsonline.informs.org/doi/10.1287/mksc.2023.0454) | 研究 LLM 生成品牌感知数据与人类调查数据的一致性及适用范围。 |

### Journal of Marketing 2024

| 年份 / Venue | 论文 | 方法或应用与 LLM 的关系 |
| --- | --- | --- |
| 2024 · Journal of Marketing | [AI–Human Hybrids for Marketing Research: Leveraging Large Language Models (LLMs) as Collaborators](https://journals.sagepub.com/doi/10.1177/00222429241276529) | 通过合成受访者、访谈和调查复现，评估人类与 LLM 协作开展营销研究的有效性。 |

### JMLR 2024

| 年份 / Venue | 论文 | 方法或应用与 LLM 的关系 |
| --- | --- | --- |
| 2024 · JMLR | [Trained Transformers Learn Linear Models In-Context](https://jmlr.org/papers/v25/23-1042.html) | 分析单层线性自注意力在随机线性回归任务上的梯度流，证明合适初始化下收敛到全局最优，并刻画新提示分布中的预测误差与协变量偏移脆弱性。 |

### ICML 2024

| 年份 / Venue | 论文 | 方法或应用与 LLM 的关系 |
| --- | --- | --- |
| 2024 · ICML | [Language Models with Conformal Factuality Guarantees](https://proceedings.mlr.press/v235/mohri24a.html) | 把语言模型输出正确性转化为不确定性集合问题，提出逐步降低回答具体度的共形事实性框架，以少量人工标注获得高概率正确性保证。 |

### ICLR 2024

| 年份 / Venue | 论文 | 方法或应用与 LLM 的关系 |
| --- | --- | --- |
| 2024 · ICLR | [Can Large Language Models Infer Causation from Correlation?](https://openreview.net/forum?id=vqIH0ObdqL) | 构建超过 20 万样本的 Corr2Cause 基准，把相关性陈述映射为因果关系问题，显示多种 LLM 在分布外扰动下接近随机表现。 |
| 2024 · ICLR | [Causal Modelling Agents: Causal Graph Discovery through Synergising Metadata- and Data-driven Reasoning](https://openreview.net/forum?id=pAoqRlTBtY) | 提出 Causal Modelling Agent，将 LLM 从变量元数据提取的知识与深层结构因果模型的数据证据协同用于因果图发现。 |
| 2024 · ICLR | [Conformal Language Modeling](https://iclr.cc/virtual/2024/poster/17755) | 为语言模型采样校准停止规则和拒绝规则，构造至少含一个可接受回答的候选集合，并对回答片段给出分布无关保证。 |

### EMNLP 2024

| 年份 / Venue | 论文 | 方法或应用与 LLM 的关系 |
| --- | --- | --- |
| 2024 · EMNLP | [Can Large Language Models Learn Independent Causal Mechanisms?](https://aclanthology.org/2024.emnlp-main.381/) | 以独立因果机制原则设计多个稀疏交互语言建模模块，研究这种因果约束能否改善分布外抽象与因果推理。 |

### COLT 2024

| 年份 / Venue | 论文 | 方法或应用与 LLM 的关系 |
| --- | --- | --- |
| 2024 · COLT | [Training Dynamics of Multi-Head Softmax Attention for In-Context Learning: Emergence, Convergence, and Optimality (extended abstract)](https://proceedings.mlr.press/v247/siyu24a.html) | 研究多头softmax注意力学习多任务线性回归时的梯度流，证明适当初始化下全局收敛、注意力头发生任务分配，并给出相对最优多头模型的常数因子性能界。 |

### ACL 2024

| 年份 / Venue | 论文 | 方法或应用与 LLM 的关系 |
| --- | --- | --- |
| 2024 · ACL | [EconAgent: Large Language Model-Empowered Agents for Simulating Macroeconomic Activities](https://aclanthology.org/2024.acl-long.829/) | 用带感知与记忆的异质 LLM agents 模拟劳动、消费决策及宏观经济动态。 |

### TMLR 2023

| 年份 / Venue | 论文 | 方法或应用与 LLM 的关系 |
| --- | --- | --- |
| 2023 · TMLR | [Causal Parrots: Large Language Models May Talk Causality But Are Not Causal](https://openreview.net/forum?id=tv46tCzs83) | 提出 meta-SCM 视角，区分语言中因果事实的相关性复述与可干预的真正因果模型，并用实验检验大模型是否只是“因果鹦鹉”。 |

### NeurIPS 2023

| 年份 / Venue | 论文 | 方法或应用与 LLM 的关系 |
| --- | --- | --- |
| 2023 · NeurIPS | [CLadder: Assessing Causal Reasoning in Language Models](https://proceedings.neurips.cc/paper_files/paper/2023/hash/631bb9434d718ea309af82566347d607-Abstract-Conference.html) | 构建 CLadder 自然语言因果推理基准，覆盖关联、干预和反事实查询，并提出 CausalCoT 提示策略。 |
| 2023 · NeurIPS | [Does Localization Inform Editing? Surprising Differences in Causality-Based Localization vs. Knowledge Editing in Language Models](https://proceedings.neurips.cc/paper_files/paper/2023/hash/3927bbdcf0e8d1fa8aa23c26f358a281-Abstract-Conference.html) | 检验基于表示去噪的 Causal Tracing 是否能指示知识编辑位置，发现其定位结论通常不能预测最佳编辑层。 |
| 2023 · NeurIPS | [Interpretability at Scale: Identifying Causal Mechanisms in Alpaca](https://proceedings.neurips.cc/paper_files/paper/2023/hash/f6a8b109d4d4fd64c75e94aaf85d9697-Abstract-Conference.html) | 提出 Boundless DAS，以因果抽象和可学习对齐搜索定位 Alpaca 在数值推理任务中的可解释内部因果变量。 |
| 2023 · NeurIPS | [MoCa: Measuring Human-Language Model Alignment on Causal and Moral Judgment Tasks](https://proceedings.neurips.cc/paper_files/paper/2023/hash/f751c6f8bfb52c60f43942896fe65904-Abstract-Conference.html) | 汇集认知科学中的因果与道德判断情境，用统计分析比较 LLM 与人类对规范、可避免性等因素的权重。 |
| 2023 · NeurIPS | [Passive learning of active causal strategies in agents and language models](https://proceedings.neurips.cc/paper_files/paper/2023/hash/045c87def0c02e3ad0d3d849766d7f1e-Abstract-Conference.html) | 研究仅从被动数据学习的智能体能否在测试时形成主动干预策略，并显示语言解释可帮助语言模型泛化到新因果结构。 |
| 2023 · NeurIPS | [Pretraining task diversity and the emergence of non-Bayesian in-context learning for regression](https://proceedings.neurips.cc/paper_files/paper/2023/hash/2e10b2c2e1aa4f8083c37dfe269873f8-Abstract-Conference.html) | 发现预训练任务多样性存在上下文学习涌现阈值：阈值下模型接近基于预训练任务先验的贝叶斯估计，阈值上则转向近似岭回归并能处理新任务。 |
| 2023 · NeurIPS | [Transformers as Statisticians: Provable In-Context Learning with In-Context Algorithm Selection](https://proceedings.neurips.cc/paper_files/paper/2023/hash/b2e63e36c57e153b9015fece2352a9f9-Abstract-Conference.html) | 构造并分析可在上下文中实现最小二乘、岭回归、Lasso与广义线性模型学习的Transformer，并证明预测能力、规模与预训练样本复杂度。 |

### ICML 2023

| 年份 / Venue | 论文 | 方法或应用与 LLM 的关系 |
| --- | --- | --- |
| 2023 · ICML | [Transformers as Algorithms: Generalization and Stability in In-context Learning](https://proceedings.mlr.press/v202/li23l.html) | 把上下文学习形式化为算法学习问题，以算法稳定性连接Transformer的超额风险，并给出多任务与新任务泛化界。 |
| 2023 · ICML | [Using Large Language Models to Simulate Multiple Humans and Replicate Human Subject Studies](https://proceedings.mlr.press/v202/aher23a.html) | 用 Turing Experiments 模拟参与者群体，复现经济学、语言和社会心理实验并识别系统偏差。 |

### ICLR 2023

| 年份 / Venue | 论文 | 方法或应用与 LLM 的关系 |
| --- | --- | --- |
| 2023 · ICLR | [Semantic Uncertainty: Linguistic Invariances for Uncertainty Estimation in Natural Language Generation](https://iclr.cc/virtual/2023/oral/12609) | 提出语义熵，把意义等价的不同表述聚类后度量LLM生成不确定性，在问答上比词面或概率基线更能预测正确性。 |

### EMNLP 2023

| 年份 / Venue | 论文 | 方法或应用与 LLM 的关系 |
| --- | --- | --- |
| 2023 · EMNLP | [Text-Transport: Toward Learning Causal Effects of Natural Language](https://aclanthology.org/2023.emnlp-main.82/) | 用文本分布比权重迁移语言属性效应，比较 GPT-3 概率与嵌入分类器两种权重构造。 |

### NeurIPS 2022

| 年份 / Venue | 论文 | 方法或应用与 LLM 的关系 |
| --- | --- | --- |
| 2022 · NeurIPS | [Locating and Editing Factual Associations in GPT](https://proceedings.neurips.cc/paper_files/paper/2022/hash/6f1d43d5a82a37e89b0665b33bf3a182-Abstract-Conference.html) | 通过因果干预定位 GPT 中决定事实预测的神经激活，并提出 ROME 直接编辑中层前馈权重中的事实关联。 |
| 2022 · NeurIPS | [What Can Transformers Learn In-Context? A Case Study of Simple Function Classes](https://proceedings.neurips.cc/paper_files/paper/2022/hash/c529dba08a146ea8d6cf715ae8930cbe-Abstract-Conference.html) | 用线性、稀疏线性及非线性函数类检验Transformer的上下文学习能力，显示其在受控问题上可接近最小二乘、Lasso等经典估计器。 |

### ICLR 2022

| 年份 / Venue | 论文 | 方法或应用与 LLM 的关系 |
| --- | --- | --- |
| 2022 · ICLR | [An Explanation of In-context Learning as Implicit Bayesian Inference](https://iclr.cc/virtual/2022/poster/6893) | 在预训练文本由混合隐马尔可夫模型生成的理论设定中，把上下文学习解释为对共享潜在概念的隐式贝叶斯推断，并刻画预训练与提示分布失配时仍能成立的条件。 |

## Acknowledgements and License

目录组织参考 [Good Quant AI Papers](https://github.com/sjsj0101/good-quant-ai-papers)。本仓库的原创文献整理与说明采用 [CC BY 4.0](LICENSE)；链接的论文、代码和数据适用各自许可。
