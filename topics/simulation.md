<!-- Generated from data/*.yaml by scripts/render.py. Do not edit directly. -->

# LLM 行为、经济与社会模拟

[返回目录](../README.md) · 17 篇主目录论文

| 年份 / Venue | 论文 | 方法或应用与 LLM 的关系 |
| --- | --- | --- |
| 2026 · ACL | [Survey Response Generation: Generating Closed-Ended Survey Responses In-Silico with Large Language Models](https://aclanthology.org/2026.acl-long.1927/) | 同一份封闭式问卷，如何让模型选出答案会影响模拟结果。作者报告，在所测政治态度调查中，限定可选答案的生成方法总体表现较好，要求给出推理过程的收益并不稳定。 |
| 2026 · ACL | [Valid Survey Simulations with Limited Human Data: The Roles of Prompting, Fine-Tuning, and Rectification](https://aclanthology.org/2026.acl-long.498/) | 比较LLM调查回答的提示、微调与PPI式事后校正，显示仅合成带来显著偏差，而把多数有限真人预算用于校正可大幅降低总体均值估计偏差。 |
| 2026 · EMNLP | [Before You Poll with LLMs: A Deliberative Diagnostic Framework](https://aclanthology.org/2026.emnlp-main.2291/) | 研究让模拟受访者和真人接触相同的新增信息，再比较态度变化。作者发现，模拟回答即使在起点接近真人，也可能把变化方向预测反，或几乎不随材料变化。 |
| 2026 · EMNLP | [CLASP: A Closed-Loop Behavior Alignment Framework for Social Media Agent Simulation](https://aclanthology.org/2026.emnlp-main.1426/) | CLASP 按用户行为预测中的偏差更新人物画像，再用新画像生成下一步动作。作者报告，在 Bluesky 行为序列上，模拟与真实行为更接近，长序列的表现也更稳定。 |
| 2026 · EMNLP | [PALMs: Using Multi-Construct Grounded Rationales for Modeling Population Preferences in LLMs](https://aclanthology.org/2026.emnlp-main.888/) | PALMs 用心理和文化构念解释群体偏好，把生成的理由用于偏好训练。作者报告，在所测国家的人格、价值观、规范和道德任务上，这种训练优于其对照方法。 |
| 2026 · EMNLP | [Understanding Reliability in LLM-based Human Behavior Simulation](https://aclanthology.org/2026.emnlp-main.1269/) | 作者用 ReliMap 分开考察模型能否模拟某个人的回答，以及汇总后的回答能否匹配群体分布。提供个人特征可以减少部分偏差，但个体预测改善时，群体分布也可能偏得更远。 |
| 2026 · EMNLP | [When Accuracy Aligns and Fails: Diagnosing Human–LLM Response Alignment at Population Scale](https://aclanthology.org/2026.emnlp-main.1944/) | 作者把韩国大学入学考试的群体答题分布与模型作答对照。模型正确率与选项分布的相似程度有关，但汇总多少模型、选用哪些模型也会改变测得的一致性。 |
| 2026 · ICML | [HumanLM: Simulating Users with State Alignment Beats Response Imitation](https://proceedings.mlr.press/v306/wu26k.html) | HumanLM 先生成描述用户信念和情绪的文字，再生成回答。作者根据真实回复训练模拟器，在公开数据评测和参与者研究中报告模拟回答更接近观察到的回答。 |
| 2026 · Marketing Science | [Large Language Models for Market Research: A Data-Augmentation Approach](https://pubsonline.informs.org/doi/10.1287/mksc.2025.0009) | 用少量人类数据校正 LLM 合成选择数据，提高联合分析中的偏好估计效率。 |
| 2026 · TACL | [Psychometric Item Validation Using Virtual Respondents with Trait-Response Mediators](https://aclanthology.org/2026.tacl-1.63/) | 相同心理特质可以通过不同途径影响作答。作者让虚拟受访者分别模拟这些途径，筛查回答与目标特质的关联能否保持稳定，并报告这种筛选有助于识别合适的量表题目。 |
| 2025 · Marketing Science · 数据报告 | [Database Report: Twin-2K-500: A Data Set for Building Digital Twins of over 2,000 People Based on Their Answers to over 500 Questions](https://pubsonline.informs.org/doi/10.1287/mksc.2025.0262) | 提供 2,058 人、四轮、500 多道问题的数据及重测基准，用于构建和验证个人数字孪生。 |
| 2025 · NeurIPS | [TwinMarket: A Scalable Behavioral and Social Simulation for Financial Markets](https://proceedings.neurips.cc/paper_files/paper/2025/hash/5bf234ecf83cd77bc5b77a24ba9338b0-Abstract-Conference.html) | 在股票市场与社交环境中模拟异质投资者，研究个体互动形成的市场集体现象。 |
| 2024 · ACL | [EconAgent: Large Language Model-Empowered Agents for Simulating Macroeconomic Activities](https://aclanthology.org/2024.acl-long.829/) | 用带感知与记忆的异质 LLM agents 模拟劳动、消费决策及宏观经济动态。 |
| 2024 · Journal of Marketing | [AI–Human Hybrids for Marketing Research: Leveraging Large Language Models (LLMs) as Collaborators](https://journals.sagepub.com/doi/10.1177/00222429241276529) | 通过合成受访者、访谈和调查复现，评估人类与 LLM 协作开展营销研究的有效性。 |
| 2024 · Marketing Science | [Frontiers: Can Large Language Models Capture Human Preferences?](https://pubsonline.informs.org/doi/10.1287/mksc.2023.0306) | 比较 LLM 与人类跨期偏好，并用 chain-of-thought conjoint 分析偏好差异。 |
| 2024 · Marketing Science | [Frontiers: Determining the Validity of Large Language Models for Automated Perceptual Analysis](https://pubsonline.informs.org/doi/10.1287/mksc.2023.0454) | 研究 LLM 生成品牌感知数据与人类调查数据的一致性及适用范围。 |
| 2023 · ICML | [Using Large Language Models to Simulate Multiple Humans and Replicate Human Subject Studies](https://proceedings.mlr.press/v202/aher23a.html) | 用 Turing Experiments 模拟参与者群体，复现经济学、语言和社会心理实验并识别系统偏差。 |

## 补充阅读（23 篇）

预印本、名单外 venue、特别轨或背景指南，均不计入上方主目录数。具体理由见[补充列表](../docs/supplementary.md)。

| 年份 / Venue | 论文 | 方法或应用与 LLM 的关系 |
| --- | --- | --- |
| 2026 · Proceedings of the National Academy of Sciences | [Evaluating the statistical realism of LLM-generated social science data](https://www.pnas.org/doi/10.1073/pnas.2538145123) | 提出SSDataBench，以五类总体统计模式和显著性检验评估15个LLM生成社会科学样本的统计现实性。 |
| 2026 · arXiv · 预印本 | [Valid Inference with Synthetic Data via Task Exchangeability](https://arxiv.org/abs/2606.13629) | 利用同时具有真实与合成数据的历史任务，为当前仅有合成数据的任务构造具有有效性保证的推断。 |
| 2023 · UIST | [Generative Agents: Interactive Simulacra of Human Behavior](https://doi.org/10.1145/3586183.3606763) | 用记忆、反思和规划构建 25 个虚拟人物，展示个体与群体行为的交互式模拟。 |
| 2024 · arXiv · 预印本 | [LLM Agents Grounded in Self-Reports Enable General-Purpose Simulation of Individuals](https://arxiv.org/abs/2411.10109) | 基于 1,052 人的访谈、调查或二者组合构建个人代理，并对照人类重测表现验证预测。 |
| 2025 · ACL · industry | [A Parallelized Framework for Simulating Large-Scale LLM Agents with Realistic Environments and Interactions](https://aclanthology.org/2025.acl-industry.94/) | AgentSociety 将现实社会环境与并行交互结合，支持大规模 LLM 社会代理仿真。 |
| 2023 · NBER Working Paper · 预印本 | [Large Language Models as Simulated Economic Agents: What Can We Learn from Homo Silicus?](https://www.nber.org/papers/w31122) | 给 LLM 设定禀赋、信息和偏好，模拟经济行为并对照既有实验结果。 |
| 2026 · arXiv · 预印本 | [Causally Fair Generation with Large Language Models](https://arxiv.org/abs/2610.04444) | 以参考人群数据和因果图约束LLM生成，选择性移除用户指定的因果路径效应，并保留被允许的路径；同时处理不按因果顺序给出信息的查询。 |
| 2026 · NBER Working Paper · 预印本 | [HouseholdBench: Evaluating Large Language Models as Predictors of Household Economic Behavior](https://www.nber.org/papers/w35927) | 将家庭调查中的消费、收入、劳动、预期与住房行为组织为多类型预测任务，对照不变预测和梯度提升树，评估LLM作为家庭行为代理的预测能力及偏差。 |
| 2026 · AI | [Are Human and LLM-Generated Observations Statistically Comparable? Rethinking Sampling Units, Variability, and Statistical Inference](https://www.mdpi.com/2673-2688/7/11/446) | 区分人群抽样的异质性与LLM重复生成的算法变异，提出按推断目标、抽样单位、依赖结构和验证证据组织人机数据比较的流程。 |
| 2026 · Nature Computational Science | [Cognitive grounding improves LLM simulation of collective human behavior](https://www.nature.com/articles/s43588-026-01080-z) | 向供应链博弈中的LLM角色提供行为决策规则的定性描述，再比较多角色交互轨迹与人类校准参照。作者报告轨迹拟合得到改善，但不同角色和模型的参数对齐并不均匀。 |
| 2026 · arXiv · 预印本 | [Validating LLM-Generated Synthetic Survey Samples: A Use-Dependent Multi-Dimensional Framework for Social-Science Applications](https://arxiv.org/abs/2611.00256) | 以合成样本的使用目的区分个体预测、边际分布与实质关系三种验证目标，在欧盟居民AI态度调查上比较由真实受访者画像条件生成的LLM回答。作者报告不同模型、结果和验证维度表现不一致，不能用单一准确率判断可用性。 |
| 2026 · SSRN · 预印本 | [Completions, Not Convictions: Can LLM Outputs Proxy for Human Expectations?](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7265538) | 对照预测市场、分析师预测和家庭调查，检验LLM生成预期能否替代人类测量。作者报告替代会扭曲部分群体差异与下游回归结论，真人验证数据可减小部分估计偏差。 |
| 2026 · arXiv · 预印本 | [Training decision models for simulating human respondents](https://arxiv.org/abs/2611.31613) | 用历史个体选择数据训练决策模型，再在未参与训练的研究中评估合成受访者对下游偏好与处理效应的恢复。作者报告跨研究训练能降低部分任务误差，但更低的选择预测损失不必然带来更准确的效应估计。 |
| 2026 · arXiv · 预印本 | [Using AI Predictions to Augment Rather Than Replace Surveys](https://arxiv.org/abs/2611.06743) | 将调查数据与大规模辅助信息结合，用预测辅助推断评价AI预测能否提高总体均值估计效率，而不是直接用合成回答替代调查。作者比较监督预测器和LLM代理，报告后者也有较小的正向效率收益。 |
| 2026 · arXiv · 预印本 | [Necessary for What? Auditing Demographic Disclosure to LLM Synthetic Respondents](https://arxiv.org/abs/2611.20606) | 通过替换受访者画像来源、归属和字段数量，分别审计个人回答预测、总体估计和群体比较。作者发现人口属性对不同用途的帮助不同，群体差异的复现仍可能主要依赖提示中的群体标签，不能据此认定个人代理可信。 |
| 2026 · arXiv · 预印本 | [Answering the persona, not the person: Over-determination in the construction of synthetic respondents](https://arxiv.org/abs/2611.27449) | 把合成受访者与提供画像的真实个人逐一匹配，作者发现模型回答更接近该画像的典型反应，却较少保留个体差异。聚合结果相似不足以验证个人数字孪生，还需检查条件变异和回答结构。 |
| 2026 · arXiv · 预印本 | [Using AI to Simulate the Behaviour of European Populations](https://arxiv.org/abs/2611.33503) | 用公开群体回答分布微调语言模型，预测各群体相对参考分布的偏离，无须用个人访谈或个体记录训练。作者报告同类调查上的改进，同时指出新问题仍有泛化差距。 |
| 2026 · Nature | [Artificial intelligence and the future of public opinion research](https://www.nature.com/articles/s41586-026-11396-5) | 区分生成式AI在调查设计、实施、分析和合成受访者中的角色，讨论何时可能支持或损害民意测量。文章主张按具体用途评价风险，并通过方法披露支持外部判断。 |
| 2026 · Frontiers in Research Metrics and Analytics | [Using large language models to generate synthetic respondents in survey research: a scoping review of applications, validity, and methodological challenges](https://www.frontiersin.org/journals/research-metrics-and-analytics/articles/10.3389/frma.2026.1995393/full) | 梳理LLM模拟调查受访者的应用与验证证据，区分总体分布拟合、个体回答一致性、群体代表性及统计性质。综述指出，表面统计相似不能直接证明模型能替代真实受访者。 |
| 2026 · Findings of the Association for Computational Linguistics: EMNLP · findings | [FairSynth: Instrument-Relative Evaluation and Calibration of LLM Survey Simulations for Measurement Fairness](https://aclanthology.org/2026.findings-emnlp.714/) | 逐题回答比例接近真人时，合成受访者仍可能把题目间的相关关系或群体差异方向弄错。FairSynth 同时检查这些偏差，并以已有调查为参照校准作答概率。 |
| 2026 · Findings of the Association for Computational Linguistics: EMNLP · findings | [Emulate or Estimate? The Divergent Strengths of Base and Post-Trained Language Models for Opinion Simulation](https://aclanthology.org/2026.findings-emnlp.1379/) | 同一道调查题可以先模拟个人再汇总，也可以直接预测群体比例。作者在 Pew 调查上发现，基础模型更擅长前者，后训练模型通常更擅长后者。 |
| 2026 · Findings of the Association for Computational Linguistics: ACL · findings | [Distribution Shift Alignment Helps LLMs Simulate Survey Response Distributions](https://aclanthology.org/2026.findings-acl.457/) | 作者让模型先学习回答分布，再学习不同受访背景下比例如何变化，报告在所测公开调查上得到更接近目标分布的估计。 |
| 2026 · EMNLP System Demonstrations | [Alyas: Evidence-Grounded Synthetic Populations for Simulated Social and Market Research](https://aclanthology.org/2026.emnlp-demos.30/) | Alyas 根据统计资料构造合成人群，再由语言模型生成受访者画像和回答。作者用意大利与美国留出数据核对人口结构，并在意大利样本上比较子群回答。 |

[按应用场景阅读](../docs/marketing-simulation.md)。
