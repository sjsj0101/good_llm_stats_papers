<!-- Generated from data/*.yaml by scripts/render.py. Do not edit directly. -->

# 因果发现与识别

[返回目录](../README.md) · 13 篇主目录论文

| 年份 / Venue | 论文 | 方法或应用与 LLM 的关系 |
| --- | --- | --- |
| 2026 · CLeaR | [IV Co-Scientist: Multi-Agent LLM Framework for Causal Instrumental Variable Discovery](https://proceedings.mlr.press/v323/sheth26a.html) | 提出多智能体 IV Co-Scientist，为给定处理—结果对提出、批判和改进工具变量，并检验能否复现已知及避开失效 IV。 |
| 2026 · CLeaR | [Retrieving Classes of Causal Orders with Inconsistent Knowledge Bases](https://proceedings.mlr.press/v323/baldo26a.html) | 把易幻觉的 LLM 因果知识转化为成对一致性分数，恢复因果顺序的抽象与最优无环竞赛图集合，并用于效应估计。 |
| 2026 · ICML | [CausalGame: Benchmarking Causal Thinking of LLM Agents in Games](https://proceedings.mlr.press/v306/chen26l.html) | CausalGame 让模型自行设计实验、收集观测并解释结果。作者发现，在存在隐藏混杂、选择偏差或测量噪声的游戏中，受测智能体常常无法找出决定结果的因果关系。 |
| 2026 · UAI | [Leveraging Large Language Models for Causal Discovery: a Constraint-based, Argumentation-driven Approach](https://proceedings.mlr.press/v337/li26e.html) | 提出 ABAPC-LLM，将 LLM 从变量名和描述提取的语义结构约束作为不完美专家意见，与统计证据通过因果假设论证框架保守整合。 |
| 2025 · ACL | [On the Reliability of Large Language Models for Causal Discovery](https://aclanthology.org/2025.acl-long.471/) | 利用可访问预训练语料的 OLMo 和 BLOOM 分析 LLM 因果发现的可靠性，区分记忆、错误预训练关系和上下文变化的影响。 |
| 2025 · ICLR | [Causal Order: The Key to Leveraging Imperfect Experts in Causal Inference](https://openreview.net/forum?id=9juyeCqL0u) | 指出成对提示无法区分直接与间接效应，提出以因果顺序作为 LLM 专家接口，并用三变量提示和投票减少环与下游效应误差。 |
| 2025 · IJCAI | [Causal-aware Large Language Models: Enhancing Decision-Making Through Learning, Adapting and Acting](https://www.ijcai.org/proceedings/2025/478) | 用 LLM 初始化环境因果图，再利用环境反馈更新结构并指导决策。 |
| 2025 · KDD | [Causal Discovery through Synergizing Large Language Model and Data-Driven Reasoning](https://doi.org/10.1145/3711896.3736874) | LLM-CD 将变量语义先验与数据驱动的因果发现迭代结合。 |
| 2025 · NeurIPS | [Revealing Multimodal Causality with Large Language Models](https://proceedings.neurips.cc/paper_files/paper/2025/hash/92e9846e694ccee9c80260d47053d8b5-Abstract-Conference.html) | 提出 MLLM-CD，从多模态非结构化数据发现因果因子与关系，结合对比因子发现、统计结构学习和多模态反事实迭代。 |
| 2024 · ICLR | [Can Large Language Models Infer Causation from Correlation?](https://openreview.net/forum?id=vqIH0ObdqL) | 构建超过 20 万样本的 Corr2Cause 基准，把相关性陈述映射为因果关系问题，显示多种 LLM 在分布外扰动下接近随机表现。 |
| 2024 · ICLR | [Causal Modelling Agents: Causal Graph Discovery through Synergising Metadata- and Data-driven Reasoning](https://openreview.net/forum?id=pAoqRlTBtY) | 提出 Causal Modelling Agent，将 LLM 从变量元数据提取的知识与深层结构因果模型的数据证据协同用于因果图发现。 |
| 2024 · NeurIPS | [Discovery of the Hidden World with Large Language Models](https://proceedings.neurips.cc/paper_files/paper/2024/hash/b99a07486702417d3b1bd64ec2cf74ad-Abstract-Conference.html) | 提出 COAT，让 LLM 从非结构化观测提出并标注高层变量，再由因果发现算法构图并反馈迭代改进变量。 已关联2026年JMLR扩展版，不另计篇数。 |
| 2024 · TMLR | [Causal Reasoning and Large Language Models: Opening a New Frontier for Causality](https://openreview.net/forum?id=mqoxLkX210) | 系统评测 LLM 生成因果论证的能力，涵盖成对因果发现、反事实推理和事件必要性/充分性，并讨论与形式因果工具结合。 |
