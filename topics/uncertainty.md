<!-- Generated from data/*.yaml by scripts/render.py. Do not edit directly. -->

# 不确定性、校准与统计评测

[返回目录](../README.md) · 48 篇主目录论文

| 年份 / Venue | 论文 | 方法或应用与 LLM 的关系 |
| --- | --- | --- |
| 2026 · ACL | [Demystifying Uncertainty in LLMs: Active Calibration between Concepts and Human Evaluations](https://aclanthology.org/2026.acl-long.259/) | 信息不全时，模型可以先问一个澄清问题。作者用校准误差选择追问内容，报告互动后模型对任务的判断与评价信号更一致。 |
| 2026 · ACL | [Quantifying Aleatoric Uncertainty of In-Context Learning for Robust Measure of LLM Prediction Confidence](https://aclanthology.org/2026.acl-long.95/) | 少样本提示后的低置信度可能来自数据噪声，也可能来自模型没学会任务。作者用模型内部表示估计前一种不确定性，在合成任务和真实数据上分别检验两种来源。 |
| 2026 · ACL | [Survey Response Generation: Generating Closed-Ended Survey Responses In-Silico with Large Language Models](https://aclanthology.org/2026.acl-long.1927/) | 同一份封闭式问卷，如何让模型选出答案会影响模拟结果。作者报告，在所测政治态度调查中，限定可选答案的生成方法总体表现较好，要求给出推理过程的收益并不稳定。 |
| 2026 · AISTATS | [Evaluation of Large Language Models via Coupled Token Generation](https://proceedings.mlr.press/v300/benz26a.html) | 建立共享外生随机性的耦合自回归因果模型，使不同 LLM 在相同随机源下比较，并证明基准评测可显著减少样本。 |
| 2026 · Biometrika | [Optimal watermark generation under Type I and Type II errors](https://doi.org/10.1093/biomet/asag049) | 在同时约束第一类和第二类错误下求解LLM水印生成的最小保真损失，并构造达到下界的分布与采样规则。 |
| 2026 · EMNLP | [Beyond the Final Layer: Intermediate Representations for Better Multilingual Calibration in Large Language Models](https://aclanthology.org/2026.emnlp-main.958/) | 作者比较多语种问答中的置信度和实际正确率，发现部分非英语任务的校准误差偏大，接近输出端的中间层有时比最终层提供更好的置信度信号。 |
| 2026 · EMNLP | [CAS: Conformalized Agentic Search via Adaptive Retrieval and Policy Weighting](https://aclanthology.org/2026.emnlp-main.1054/) | 作者让搜索智能体随问题调整保留的文档数量，并用校准后的答案置信信息调整训练。文中报告，所测问答任务的准确率提高，重复搜索减少。 |
| 2026 · EMNLP | [Can LLMs Use Linguistic Uncertainty Markers to Reliably Reflect Intrinsic Confidence?](https://aclanthology.org/2026.emnlp-main.2529/) | 论文检验模型说“可能”等措辞时，对应的把握程度能否在不同任务间保持稳定。作者发现，措辞的相对排序较稳定，但对应的置信水平会随分布变化。 |
| 2026 · EMNLP | [Confidence Before Answering: A Paradigm Shift for Efficient LLM Uncertainty Estimation](https://aclanthology.org/2026.emnlp-main.1057/) | CoCA 让模型先报告本题答对的概率，再生成答案。作者报告，在数学、代码与事实问答测试中，置信度和实际正确率更接近，答案质量得以保持。 |
| 2026 · EMNLP | [Confident Rankings with Fewer Items: Adaptive LLM Evaluation with Continuous Scores](https://aclanthology.org/2026.emnlp-main.2068/) | 比较生成模型时，两个模型的得分差距有多大把握反映真实排序？作者把自适应测验推广到连续评分，报告在所测基准中，先校准题目再按需选题能用更少的题目恢复模型排序。 |
| 2026 · EMNLP | [Conformalized Large Language Models under Configuration Shift](https://aclanthology.org/2026.emnlp-main.786/) | 作者改变提示模板、解码温度和权重量化方式，发现沿用旧配置的校准结果时，预测集合可能漏掉更多正确答案，集合大小却变化不大。 |
| 2026 · EMNLP | [PRICE: Preemptive Confidence Estimation in LLMs via Internal Representations](https://aclanthology.org/2026.emnlp-main.1445/) | PRICE 在模型开始作答前估计它答对的把握。作者报告，使用一次前向计算提取的信号，在所测模型与任务中可与依赖分类器的方法竞争。 |
| 2026 · EMNLP | [Per-Step Conformal Calibration Does Not Transfer to Agent Trajectories](https://aclanthology.org/2026.emnlp-main.1808/) | 逐步校准的智能体连续行动时，整条轨迹中至少一次超出阈值的概率会随步骤累积。作者报告，按步骤分配错误概率能改善所测任务的整段覆盖。 |
| 2026 · EMNLP | [When Calibration Rankings Reverse: Accuracy-Controlled Evaluation for Fair Comparison of LLMs](https://aclanthology.org/2026.emnlp-main.1144/) | 直接比较两个模型的校准误差，容易把答题正确率差异混进结论。作者报告，在对齐正确率后，部分模型原有的校准优势缩小，有些排名发生反转。 |
| 2026 · ICLR | [Multiple-Prediction-Powered Inference](https://proceedings.iclr.cc/paper_files/paper/2026/hash/d79ead018586772763ee1e486bd12b3a-Abstract-Conference.html) | 在昂贵高质量测量与多个成本、精度和相关性不同的预测代理之间分配预算，构造多预测器辅助估计。作者在LLM评测中比较估计误差，并给出MultiPPI的条件性理论分析。 |
| 2026 · ICML | [A Judge-Aware Ranking Framework for Evaluating Large Language Models without Ground Truth](https://proceedings.mlr.press/v306/xu26ay.html) | 缺少标准答案时，增加评审模型数量可能使错误排序看起来更确定。论文从成对判断中联合估计参评模型的潜在质量和评审模型的可靠性。 |
| 2026 · ICML | [Beyond Reactivity: Proactive Adaptive Conformal Inference for Online LLM Factuality](https://proceedings.mlr.press/v306/liu26eu.html) | 当用户关心的话题随时间变化时，历史误差可能来不及反映新的风险。作者将分布变化和近期覆盖偏差一起用于更新校准规则，在所测数据流上报告覆盖表现改善。 |
| 2026 · ICML | [Conformal Thinking: Risk Control for Reasoning on a Compute Budget](https://proceedings.mlr.press/v306/wang26hd.html) | 作者在验证集上校准提前停止推理的规则，分别处理模型已有较高把握和继续计算也难以答对的情形。在所测任务中，作者报告该规则能在给定风险目标下节约计算。 |
| 2026 · ICML | [Domain-Shift-Aware Conformal Prediction for Large Language Models](https://proceedings.mlr.press/v306/lin26t.html) | 当测试问题与校准样本来自不同领域时，直接沿用校准结果可能使预测集合漏掉更多正确答案。作者根据样本与问题的接近程度调整权重，在 MMLU 实验中报告了更稳定的覆盖率。 |
| 2026 · ICML | [Efficient Inference for Noisy LLM-as-a-Judge Evaluation](https://proceedings.mlr.press/v306/chen26cq.html) | 把有系统误差的LLM评审视为带噪声代理，比较直接误分类校正与用少量人工标签校准的预测辅助推断；通过半参数效率理论分析均值、基准平均分或两两胜率的估计。 |
| 2026 · ICML | [How to Correctly Report LLM-as-a-Judge Evaluations](https://proceedings.mlr.press/v306/lee26bl.html) | 用模型判断回答是否合格时，误判会改变总体合格率。作者用人工标注的校准样本修正评审误差，构造同时考虑测试样本与校准样本波动的区间。 |
| 2026 · ICML | [Quantifying Biases in LLM-as-a-Judge Evaluations](https://proceedings.mlr.press/v306/dubois26a.html) | 评审模型可能偏好较长的回答或与自己同系列的模型。作者将这些偏好与待评价的能力放进同一统计模型，估计不同评分来源对结论的影响。 |
| 2026 · ICML | [Who can we trust? LLM-as-a-jury for Comparative Assessment](https://proceedings.mlr.press/v306/qian26i.html) | 不同模型做两两比较时，给出的胜出概率可能相互矛盾。作者在自然语言生成评价基准上报告，区分评审者的判别能力有助于改进简单平均得到的排名。 |
| 2026 · JASA | [Towards Better Statistical Understanding of Watermarking LLMs](https://www.tandfonline.com/doi/full/10.1080/01621459.2026.2618290) | 把红绿词表水印的质量—可检测性权衡写成约束优化问题，并给出在线生成算法和渐近最优性分析。 |
| 2026 · JMLR | [UQLM: A Python Package for Uncertainty Quantification in Large Language Models](https://www.jmlr.org/papers/v27/25-1557.html) | 提供统一的LLM不确定性量化软件接口，把多类幻觉检测和回答可靠性评分标准化为0到1的置信分数，并支持黑盒与白盒模型。 |
| 2026 · NeurIPS · 已接收稿 | [Prediction-Powered Inference Across Many Tasks for AI Evaluation and Social Science Research](https://neurips.cc/virtual/2026/poster/149115) | 在多个相关评测任务之间学习代理评分的重新校准关系，再用每个任务自己的人工标签校正估计。作者在语言模型选举信息回答的审计中检验少量标注下的区间效率，并强调单任务推断仍须依赖该任务的数据。 |
| 2026 · TACL | [Psychometric Item Validation Using Virtual Respondents with Trait-Response Mediators](https://aclanthology.org/2026.tacl-1.63/) | 相同心理特质可以通过不同途径影响作答。作者让虚拟受访者分别模拟这些途径，筛查回答与目标特质的关联能否保持稳定，并报告这种筛选有助于识别合适的量表题目。 |
| 2025 · AISTATS | [On Subjective Uncertainty Quantification and Calibration in Natural Language Generation](https://proceedings.mlr.press/v258/wang25i.html) | 从贝叶斯决策论定义自由文本生成的任务相关主观不确定性与校准，并以缺失数据和超额风险刻画认知不确定性。 |
| 2025 · Annals of Statistics | [A statistical framework of watermarks for large language models: Pivot, detection efficiency and optimal rules](https://projecteuclid.org/journals/annals-of-statistics/volume-53/issue-1/A-statistical-framework-of-watermarks-for-large-language-models/10.1214/24-AOS2468.short) | 建立LLM水印统一统计框架，以枢轴量和大偏差效率比较检测规则并推导最优检验。 |
| 2025 · ICLR | [Conformal Language Model Reasoning with Coherent Factuality](https://iclr.cc/virtual/2025/poster/30640) | 定义考虑推理步骤依赖的“连贯事实性”，在可推导图的子图上使用分割共形预测，过滤并排序LLM推理声明。 |
| 2025 · ICML | [Isolated Causal Effects of Natural Language](https://proceedings.mlr.press/v267/lin25k.html) | 区分目标语言属性的独立效应与伴随属性效应，结合双重稳健估计、表示信息保真、重叠和敏感性分析。 |
| 2025 · JASA | [On the Algorithmic Bias of Aligning Large Language Models with RLHF: Preference Collapse and Matching Regularization](https://www.tandfonline.com/doi/abs/10.1080/01621459.2025.2555067) | 研究RLHF中标准KL正则化导致奖励最大化与目标偏好分布错配的算法偏差，并提出概率匹配正则化。 |
| 2025 · JRSS-B | [Robust detection of watermarks for large language models under human edits](https://doi.org/10.1093/jrsssb/qkaf056) | 研究人工编辑后LLM水印的稳健检测，提出截断拟合优度检验并刻画不同编辑强度下的检测边界。 |
| 2025 · NeurIPS | [Conformal Information Pursuit for Interactively Guiding Large Language Models](https://proceedings.neurips.cc/paper_files/paper/2025/hash/823a3d2cf462fb815978314023e48f65-Abstract-Conference.html) | 用共形预测集合平均大小替代失准的LLM条件熵来指导顺序提问，在交互问答中减少查询并保持预测能力。 |
| 2025 · NeurIPS | [Conformal Prediction Beyond the Seen: A Missing Mass Perspective for Uncertainty Quantification in Generative Models](https://proceedings.neurips.cc/paper_files/paper/2025/hash/2e5911cb61db978c225cf62b6c029192-Abstract-Conference.html) | 在仅能查询黑箱生成模型时，以missing mass和Good–Turing估计构造CPQ，联合权衡覆盖、查询预算与预测集合信息量。 |
| 2025 · NeurIPS | [Exploiting LLMs for Automatic Hypothesis Assessment via a Logit-Based Calibrated Prior](https://proceedings.neurips.cc/paper_files/paper/2025/hash/338b4df24eeed6767d6f72b983b845ce-Abstract-Conference.html) | 从LLM输出logit诱导变量对相关系数的连续校准先验，用先验预期程度衡量观察相关关系的新颖性，并报告可信区间覆盖。 |
| 2025 · NeurIPS | [Scaling Up Active Testing to Large Language Models](https://proceedings.neurips.cc/paper_files/paper/2025/hash/fdb11be1acf5e3724737dd585e590146-Abstract-Conference.html) | 评估大模型时，如何用有限的标注预算估计整个测试集的平均损失？作者用较小的模型挑选信息量高的样本，再按抽样方式调整权重。在所测任务中，这种方法通常比随机抽样估得更准。 |
| 2025 · NeurIPS | [Signal and Noise: A Framework for Reducing Uncertainty in Language Model Evaluation](https://proceedings.neurips.cc/paper_files/paper/2025/hash/18b3b2947174ae9b1a8fc91ff89f4eb6-Abstract-Conference.html) | 定义基准区分模型的信号与对训练步随机性的噪声，分析信噪比对小规模决策和缩放律预测误差的影响，并测试降低噪声的干预。 |
| 2025 · UAI | [Multi-group Uncertainty Quantification for Long-form Text Generation](https://proceedings.mlr.press/v286/liu25a.html) | 揭示长文本声明校准和共形保证在总体上成立却可在群组内失效，并用多重校准与多重有效共形预测改善群组内保证。 |
| 2025 · UAI | [The Consistency Hypothesis in Uncertainty Quantification for Large Language Models](https://proceedings.mlr.press/v286/xiao25a.html) | 把“生成一致性可代理置信度”形式化为三个可检验命题，设计统计检验与符合度指标，并据此构造无数据黑箱UQ方法。 |
| 2024 · ICLR | [Conformal Language Modeling](https://iclr.cc/virtual/2024/poster/17755) | 为语言模型采样校准停止规则和拒绝规则，构造至少含一个可接受回答的候选集合，并对回答片段给出分布无关保证。 |
| 2024 · ICML | [Language Models with Conformal Factuality Guarantees](https://proceedings.mlr.press/v235/mohri24a.html) | 把语言模型输出正确性转化为不确定性集合问题，提出逐步降低回答具体度的共形事实性框架，以少量人工标注获得高概率正确性保证。 |
| 2024 · NeurIPS | [Benchmarking LLMs via Uncertainty Quantification](https://proceedings.neurips.cc/paper_files/paper/2024/hash/1bdcb065d40203a00bd39831153338bb-Abstract-Datasets_and_Benchmarks_Track.html) | 建立把共形预测不确定性纳入LLM基准评估的框架，比较九个模型系列在五类NLP任务中的准确率与确定性。 |
| 2024 · NeurIPS | [Large language model validity via enhanced conformal prediction methods](https://proceedings.neurips.cc/paper_files/paper/2024/hash/d02ff1aeaa5c268dc34790dd1ad21526-Abstract-Conference.html) | 针对LLM回答过滤的条件有效性与效用损失，扩展条件共形方法以自适应放宽保证，并通过可微条件共形过程改进评分器。 |
| 2024 · NeurIPS | [Prediction-Powered Ranking of Large Language Models](https://proceedings.neurips.cc/paper_files/paper/2024/hash/cd47cd67caa87f5b1944e00f6781598f-Abstract-Conference.html) | 用少量人类两两偏好和大量强LLM偏好构造每个候选模型的排名集合，并给出对人类偏好真排名的渐近覆盖保证。 |
| 2024 · NeurIPS | [Stratified Prediction-Powered Inference for Effective Hybrid Evaluation of Language Models](https://proceedings.neurips.cc/paper_files/paper/2024/hash/c9fcd02e6445c7dfbad6986abee53d0d-Abstract-Conference.html) | 提出分层预测增强推断StratPPI，以少量人工标签和大量自动标签构造任意维参数的有效置信区间，并通过分层与样本分配提高LLM评估效率。 |
| 2024 · TMLR | [Generating with Confidence: Uncertainty Quantification for Black-box Large Language Models](https://openreview.net/forum?id=DWkJCSxKU5) | 面向只能采样、不能读取logit的黑盒LLM，区分候选回答间的语义离散度与单个回答的可靠置信度，并用该不确定性支持选择性生成和幻觉检测。 |
| 2023 · ICLR | [Semantic Uncertainty: Linguistic Invariances for Uncertainty Estimation in Natural Language Generation](https://iclr.cc/virtual/2023/oral/12609) | 提出语义熵，把意义等价的不同表述聚类后度量LLM生成不确定性，在问答上比词面或概率基线更能预测正确性。 |
