<!-- Generated from data/*.yaml by scripts/render.py. Do not edit directly. -->

# LLM 辅助统计推断

[返回目录](../README.md) · 48 篇主目录论文

| 年份 / Venue | 论文 | 方法或应用与 LLM 的关系 |
| --- | --- | --- |
| 2026 · ACL | [Demystifying Uncertainty in LLMs: Active Calibration between Concepts and Human Evaluations](https://aclanthology.org/2026.acl-long.259/) | 信息不全时，模型可以先问一个澄清问题。作者用校准误差选择追问内容，报告互动后模型对任务的判断与评价信号更一致。 |
| 2026 · ACL | [Quantifying Aleatoric Uncertainty of In-Context Learning for Robust Measure of LLM Prediction Confidence](https://aclanthology.org/2026.acl-long.95/) | 少样本提示后的低置信度可能来自数据噪声，也可能来自模型没学会任务。作者用模型内部表示估计前一种不确定性，在合成任务和真实数据上分别检验两种来源。 |
| 2026 · ACL | [Valid Survey Simulations with Limited Human Data: The Roles of Prompting, Fine-Tuning, and Rectification](https://aclanthology.org/2026.acl-long.498/) | 比较LLM调查回答的提示、微调与PPI式事后校正，显示仅合成带来显著偏差，而把多数有限真人预算用于校正可大幅降低总体均值估计偏差。 |
| 2026 · AISTATS | [Evaluation of Large Language Models via Coupled Token Generation](https://proceedings.mlr.press/v300/benz26a.html) | 建立共享外生随机性的耦合自回归因果模型，使不同 LLM 在相同随机源下比较，并证明基准评测可显著减少样本。 |
| 2026 · Biometrika | [Optimal watermark generation under Type I and Type II errors](https://doi.org/10.1093/biomet/asag049) | 在同时约束第一类和第二类错误下求解LLM水印生成的最小保真损失，并构造达到下界的分布与采样规则。 |
| 2026 · CLeaR | [Unveiling Causal Calibration: How LLM Scale Influences Statistical Information Interpolation](https://proceedings.mlr.press/v323/englberger26a.html) | 作者研究模型能否把表格和情景中隐含的统计信息，与文字明确陈述的概率或因果关系结合。实验提示，较大模型在两类信息之间的迁移较明显。 |
| 2026 · EMNLP | [CAS: Conformalized Agentic Search via Adaptive Retrieval and Policy Weighting](https://aclanthology.org/2026.emnlp-main.1054/) | 作者让搜索智能体随问题调整保留的文档数量，并用校准后的答案置信信息调整训练。文中报告，所测问答任务的准确率提高，重复搜索减少。 |
| 2026 · EMNLP | [Confident Rankings with Fewer Items: Adaptive LLM Evaluation with Continuous Scores](https://aclanthology.org/2026.emnlp-main.2068/) | 比较生成模型时，两个模型的得分差距有多大把握反映真实排序？作者把自适应测验推广到连续评分，报告在所测基准中，先校准题目再按需选题能用更少的题目恢复模型排序。 |
| 2026 · EMNLP | [Conformalized Large Language Models under Configuration Shift](https://aclanthology.org/2026.emnlp-main.786/) | 作者改变提示模板、解码温度和权重量化方式，发现沿用旧配置的校准结果时，预测集合可能漏掉更多正确答案，集合大小却变化不大。 |
| 2026 · EMNLP | [Per-Step Conformal Calibration Does Not Transfer to Agent Trajectories](https://aclanthology.org/2026.emnlp-main.1808/) | 逐步校准的智能体连续行动时，整条轨迹中至少一次超出阈值的概率会随步骤累积。作者报告，按步骤分配错误概率能改善所测任务的整段覆盖。 |
| 2026 · EMNLP | [Understanding Reliability in LLM-based Human Behavior Simulation](https://aclanthology.org/2026.emnlp-main.1269/) | 作者用 ReliMap 分开考察模型能否模拟某个人的回答，以及汇总后的回答能否匹配群体分布。提供个人特征可以减少部分偏差，但个体预测改善时，群体分布也可能偏得更远。 |
| 2026 · EMNLP | [When Accuracy Aligns and Fails: Diagnosing Human–LLM Response Alignment at Population Scale](https://aclanthology.org/2026.emnlp-main.1944/) | 作者把韩国大学入学考试的群体答题分布与模型作答对照。模型正确率与选项分布的相似程度有关，但汇总多少模型、选用哪些模型也会改变测得的一致性。 |
| 2026 · ICLR | [CoFact: Conformal Factuality Guarantees for Language Models under Covariate Shift](https://proceedings.iclr.cc/paper_files/paper/2026/hash/bd074b828bbd782d4bece89306caff84-Abstract-Conference.html) | CoFact 针对提问分布随时间变化的情形，在线估计权重并重新校准事实过滤阈值。作者给出平均幻觉率偏离目标值的界。 |
| 2026 · ICLR | [Counterfactual LLM-based Framework for Measuring Rhetorical Style](https://proceedings.iclr.cc/paper_files/paper/2026/hash/085b4b5d1f81ad9e057ad2b3de922ad4-Abstract-Conference.html) | 研究让多个模型角色围绕同一研究内容改写，再将成对风格判断转成量表。作者将量表与人工判断比较，并在会议投稿样本中研究措辞和后续关注度的关联。 |
| 2026 · ICLR | [Multiple-Prediction-Powered Inference](https://proceedings.iclr.cc/paper_files/paper/2026/hash/d79ead018586772763ee1e486bd12b3a-Abstract-Conference.html) | 在昂贵高质量测量与多个成本、精度和相关性不同的预测代理之间分配预算，构造多预测器辅助估计。作者在LLM评测中比较估计误差，并给出MultiPPI的条件性理论分析。 |
| 2026 · ICLR | [Noisy but Valid: Robust Statistical Evaluation of LLMs with Imperfect Judges](https://proceedings.iclr.cc/paper_files/paper/2026/hash/08a67eb74bfb9ded9e949dd52973e997-Abstract-Conference.html) | 作者用少量人工标签估计自动评委的误判率，再检验模型的失败率是否低于指定上限。研究比较了校准误差对检验效力的影响。 |
| 2026 · ICLR | [SAFER: Risk-Constrained Sample-then-Filter in Large Language Models](https://proceedings.iclr.cc/paper_files/paper/2026/hash/582e9771ac8527cb6390e5e9444a0fee-Abstract-Conference.html) | 开放问答可能在抽样阶段就漏掉正确答案。SAFER 分别校准采样次数与过滤阈值，并在采样上限内无法满足风险要求时允许弃答。 |
| 2026 · ICML | [A Judge-Aware Ranking Framework for Evaluating Large Language Models without Ground Truth](https://proceedings.mlr.press/v306/xu26ay.html) | 缺少标准答案时，增加评审模型数量可能使错误排序看起来更确定。论文从成对判断中联合估计参评模型的潜在质量和评审模型的可靠性。 |
| 2026 · ICML | [A Probabilistic Framework for LLM-Based Model Discovery](https://proceedings.mlr.press/v306/wahl26a.html) | 作者把机制模型发现写成概率推断问题。语言模型反复修改候选模型，算法根据候选对数据的解释能力更新权重。作者在所测系统中报告后验预测检验有所改善。 |
| 2026 · ICML | [Beyond Benchmarks: Toward Causally Faithful Evaluation of Large Language Models](https://proceedings.mlr.press/v306/tian26d.html) | 同一个模型在不同测评流程中可能得到不同分数。作者把模型、提示、解码方式和题目变化纳入同一实验设计，分析各环节及其组合对成绩的影响。 |
| 2026 · ICML | [Conformal Thinking: Risk Control for Reasoning on a Compute Budget](https://proceedings.mlr.press/v306/wang26hd.html) | 作者在验证集上校准提前停止推理的规则，分别处理模型已有较高把握和继续计算也难以答对的情形。在所测任务中，作者报告该规则能在给定风险目标下节约计算。 |
| 2026 · ICML | [Efficient Inference for Noisy LLM-as-a-Judge Evaluation](https://proceedings.mlr.press/v306/chen26cq.html) | 把有系统误差的LLM评审视为带噪声代理，比较直接误分类校正与用少量人工标签校准的预测辅助推断；通过半参数效率理论分析均值、基准平均分或两两胜率的估计。 |
| 2026 · ICML | [Generative Augmented Inference](https://proceedings.mlr.press/v306/lu26am.html) | 部分样本有人工标签，其余样本只有模型输出时，作者学习模型输出与人工标签之间的关系，用来改进统计估计。作者在所测数据中报告估计误差下降，区间表现改善。 |
| 2026 · ICML | [How to Correctly Report LLM-as-a-Judge Evaluations](https://proceedings.mlr.press/v306/lee26bl.html) | 用模型判断回答是否合格时，误判会改变总体合格率。作者用人工标注的校准样本修正评审误差，构造同时考虑测试样本与校准样本波动的区间。 |
| 2026 · ICML | [Quantifying Biases in LLM-as-a-Judge Evaluations](https://proceedings.mlr.press/v306/dubois26a.html) | 评审模型可能偏好较长的回答或与自己同系列的模型。作者将这些偏好与待评价的能力放进同一统计模型，估计不同评分来源对结论的影响。 |
| 2026 · ICML | [Who can we trust? LLM-as-a-jury for Comparative Assessment](https://proceedings.mlr.press/v306/qian26i.html) | 不同模型做两两比较时，给出的胜出概率可能相互矛盾。作者在自然语言生成评价基准上报告，区分评审者的判别能力有助于改进简单平均得到的排名。 |
| 2026 · JASA | [Causal Inference with Generative Artificial Intelligence: Application to Texts as Treatments](https://www.tandfonline.com/doi/full/10.1080/01621459.2026.2689629) | 利用生成或再生成文本的 LLM 内部表示，识别和估计指定文本特征对人类评价的平均因果效应。 |
| 2026 · JASA | [Towards Better Statistical Understanding of Watermarking LLMs](https://www.tandfonline.com/doi/full/10.1080/01621459.2026.2618290) | 把红绿词表水印的质量—可检测性权衡写成约束优化问题，并给出在线生成算法和渐近最优性分析。 |
| 2026 · Marketing Science | [Large Language Models for Market Research: A Data-Augmentation Approach](https://pubsonline.informs.org/doi/10.1287/mksc.2025.0009) | 用少量人类数据校正 LLM 合成选择数据，提高联合分析中的偏好估计效率。 |
| 2026 · NeurIPS · 已接收稿 | [Prediction-Powered Inference Across Many Tasks for AI Evaluation and Social Science Research](https://neurips.cc/virtual/2026/poster/149115) | 在多个相关评测任务之间学习代理评分的重新校准关系，再用每个任务自己的人工标签校正估计。作者在语言模型选举信息回答的审计中检验少量标注下的区间效率，并强调单任务推断仍须依赖该任务的数据。 |
| 2025 · Annals of Statistics | [A statistical framework of watermarks for large language models: Pivot, detection efficiency and optimal rules](https://projecteuclid.org/journals/annals-of-statistics/volume-53/issue-1/A-statistical-framework-of-watermarks-for-large-language-models/10.1214/24-AOS2468.short) | 建立LLM水印统一统计框架，以枢轴量和大偏差效率比较检测规则并推导最优检验。 |
| 2025 · EMNLP | [Benchmarking Debiasing Methods for LLM-based Parameter Estimates](https://aclanthology.org/2025.emnlp-main.1000/) | 在有限专家标注下比较PPI与设计型监督学习对LLM文本标注所致参数偏差的修正，刻画随标注量变化的偏差—方差权衡。 |
| 2025 · ICLR | [Conformal Language Model Reasoning with Coherent Factuality](https://iclr.cc/virtual/2025/poster/30640) | 定义考虑推理步骤依赖的“连贯事实性”，在可推导图的子图上使用分割共形预测，过滤并排序LLM推理声明。 |
| 2025 · ICML | [Isolated Causal Effects of Natural Language](https://proceedings.mlr.press/v267/lin25k.html) | 区分目标语言属性的独立效应与伴随属性效应，结合双重稳健估计、表示信息保真、重叠和敏感性分析。 |
| 2025 · JASA | [Debiasing Watermarks for Large Language Models via Maximal Coupling](https://www.tandfonline.com/doi/abs/10.1080/01621459.2025.2520455) | 用最大耦合构造无偏LLM水印，在保持原生成分布的同时维持可检测性，并分析其统计性质。 |
| 2025 · JRSS-B | [Robust detection of watermarks for large language models under human edits](https://doi.org/10.1093/jrsssb/qkaf056) | 研究人工编辑后LLM水印的稳健检测，提出截断拟合优度检验并刻画不同编辑强度下的检测边界。 |
| 2025 · NeurIPS | [Conformal Prediction Beyond the Seen: A Missing Mass Perspective for Uncertainty Quantification in Generative Models](https://proceedings.neurips.cc/paper_files/paper/2025/hash/2e5911cb61db978c225cf62b6c029192-Abstract-Conference.html) | 在仅能查询黑箱生成模型时，以missing mass和Good–Turing估计构造CPQ，联合权衡覆盖、查询预算与预测集合信息量。 |
| 2025 · NeurIPS | [Scaling Up Active Testing to Large Language Models](https://proceedings.neurips.cc/paper_files/paper/2025/hash/fdb11be1acf5e3724737dd585e590146-Abstract-Conference.html) | 评估大模型时，如何用有限的标注预算估计整个测试集的平均损失？作者用较小的模型挑选信息量高的样本，再按抽样方式调整权重。在所测任务中，这种方法通常比随机抽样估得更准。 |
| 2025 · NeurIPS | [Signal and Noise: A Framework for Reducing Uncertainty in Language Model Evaluation](https://proceedings.neurips.cc/paper_files/paper/2025/hash/18b3b2947174ae9b1a8fc91ff89f4eb6-Abstract-Conference.html) | 定义基准区分模型的信号与对训练步随机性的噪声，分析信噪比对小规模决策和缩放律预测误差的影响，并测试降低噪声的干预。 |
| 2025 · UAI | [Multi-group Uncertainty Quantification for Long-form Text Generation](https://proceedings.mlr.press/v286/liu25a.html) | 揭示长文本声明校准和共形保证在总体上成立却可在群组内失效，并用多重校准与多重有效共形预测改善群组内保证。 |
| 2025 · UAI | [The Consistency Hypothesis in Uncertainty Quantification for Large Language Models](https://proceedings.mlr.press/v286/xiao25a.html) | 把“生成一致性可代理置信度”形式化为三个可检验命题，设计统计检验与符合度指标，并据此构造无数据黑箱UQ方法。 |
| 2024 · ICLR | [Conformal Language Modeling](https://iclr.cc/virtual/2024/poster/17755) | 为语言模型采样校准停止规则和拒绝规则，构造至少含一个可接受回答的候选集合，并对回答片段给出分布无关保证。 |
| 2024 · ICML | [Language Models with Conformal Factuality Guarantees](https://proceedings.mlr.press/v235/mohri24a.html) | 把语言模型输出正确性转化为不确定性集合问题，提出逐步降低回答具体度的共形事实性框架，以少量人工标注获得高概率正确性保证。 |
| 2024 · NAACL | [ARES: An Automated Evaluation Framework for Retrieval-Augmented Generation Systems](https://aclanthology.org/2024.naacl-long.20/) | 以合成训练数据训练轻量语言模型评审器，并用少量人工标注通过PPI校正，估计RAG系统的上下文相关性、忠实性和答案相关性。 |
| 2024 · NeurIPS | [Large language model validity via enhanced conformal prediction methods](https://proceedings.neurips.cc/paper_files/paper/2024/hash/d02ff1aeaa5c268dc34790dd1ad21526-Abstract-Conference.html) | 针对LLM回答过滤的条件有效性与效用损失，扩展条件共形方法以自适应放宽保证，并通过可微条件共形过程改进评分器。 |
| 2024 · NeurIPS | [Prediction-Powered Ranking of Large Language Models](https://proceedings.neurips.cc/paper_files/paper/2024/hash/cd47cd67caa87f5b1944e00f6781598f-Abstract-Conference.html) | 用少量人类两两偏好和大量强LLM偏好构造每个候选模型的排名集合，并给出对人类偏好真排名的渐近覆盖保证。 |
| 2024 · NeurIPS | [Stratified Prediction-Powered Inference for Effective Hybrid Evaluation of Language Models](https://proceedings.neurips.cc/paper_files/paper/2024/hash/c9fcd02e6445c7dfbad6986abee53d0d-Abstract-Conference.html) | 提出分层预测增强推断StratPPI，以少量人工标签和大量自动标签构造任意维参数的有效置信区间，并通过分层与样本分配提高LLM评估效率。 |
| 2023 · EMNLP | [Text-Transport: Toward Learning Causal Effects of Natural Language](https://aclanthology.org/2023.emnlp-main.82/) | 用文本分布比权重迁移语言属性效应，比较 GPT-3 概率与嵌入分类器两种权重构造。 |
