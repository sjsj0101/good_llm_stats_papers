# 来源与核验

[返回目录](../README.md)

首轮检索截止 2026-09-09，结合公开网络与维护者本地 EDITH 文献库。发表状态回到 PMLR、ACL Anthology、会议官方页面、OpenReview 的正式决定、JMLR 或期刊出版社核验。

EDITH 共 41,873 条文献记录。本轮为避免本地年份错误导致漏检，对经济学五大刊全部年份的 13,038 条原文和对应摘要做了关键词扫描，缺失路径为零。扫描摘要前删除了元数据，避免把摘要生成模型的名称当作论文内容。此步骤不是逐篇人工全文审读。

首轮的 75 条主目录记录中，58 条与官方页面可机器读取的引用元数据进行了比较；17 条通过官方页面内容、正式名单或 PDF 补证。另对 2026 年因果论文、TMLR 和统计期刊样本做了独立复查，并修正 JRSS-B 的在线日期为 2025-09-22。

公开仓库保存论文的公开元数据、原创摘要、方法说明、查询信息和纳入理由。本地原文、索引数据库、完整网页响应、临时日志及电脑路径不随仓库发布。部分 `evidence_locator` 会描述本地读取位置；可公开核查的文献入口由 `official_url` 和 `source_urls` 提供。

首轮按 29 个 venue、145 个年份单元记录覆盖：63 个 partial、82 个 search-only，均未宣称穷尽。多数记录核查至摘要，部分读了正文相关内容；尚未逐篇审计全部证明或复现实验。参见[覆盖与缺口](coverage.md)及[逐条筛选理由](../data/decisions.jsonl)。

## 2026-09-09：营销与行为模拟扩展

新增 Marketing Science、Journal of Marketing Research、Journal of Marketing、Journal of Consumer Research 四本目标期刊，当前共 33 个 venue、165 个年份单元。EDITH 对应四刊全部年份的 7,562 条原文及摘要均已只读扫描，缺失路径为零；原文命中 106 条、去除元数据后的摘要命中 51 条，二者重叠且包含参考文献提及，不能当成纳入数。扫描前后数据库大小与修改时间一致。对相关候选进行定向核验，不宣称已人工审读全部命中。

此次新增 13 条文献记录（6 条主目录、7 条补充），并将已有 3 篇 Marketing Science 从补充移入主目录。该次完成时共 84 篇主目录、27 篇补充、1 篇待核验；主目录中 82 篇正式发表、2 篇官方已接收稿。新加记录主要依据官方摘要；AI–Human Hybrids、Twin-2K-500 另核对 EDITH 原文首页与引言，TwinMarket 读取官方 PDF 第 1–3 页。未逐篇复现实验或审计全部证明。

修正的版本问题包括：AI–Human Hybrids 按 2024 年首次在线发表归档，卷期为 2025；JMR 的 Causal Prediction Framework 标记为官方已接收稿；1,000 People 论文采用 arXiv 2026 年 v3 的新标题和 11 位作者，并保留旧标题；Homo Silicus 采用 NBER 2026 年修订版的三位作者。

## 2026-10-08：GPI 与非结构化数据因果推断定向更新

正式新增 PNAS [GPI](https://doi.org/10.1073/pnas.2530532123) 与 9 篇近邻，共 **10 篇**（3 篇主目录、7 篇补充）。当前主目录 **87**、补充 **34**、待核验 **1**；主目录为 85 篇正式发表、2 篇已接收稿。PNAS 和 Management Science 在目标期刊名单之外，编码型语言模型近邻按方法背景补充，未扩大主目录 venue 范围。

该条目的身份和日期由 National Academy of Sciences 提交的 [Crossref 登记](https://api.crossref.org/works/10.1073/pnas.2530532123)、[出版 PDF](https://imai.sites.fas.harvard.edu/research/files/GPI.pdf) 及 [PubMed 索引](https://pubmed.ncbi.nlm.nih.gov/42691082/) 交叉核对。首次在线为 2026-09-03，卷期日期为 2026-09-08。PNAS 网页转 cookie 页面、PMC 页面未能读取，未据此声称直接读过出版社网页。正文及附录关键段落已局部阅读，没有复现实验或逐项审计证明。

**本轮 EDITH 查询成功。** 2026-10-08 15:15:47–15:17:03（Asia/Hong_Kong）扫描当前库 16 本期刊的 **41,873 条元数据及 41,873 份本地生成摘要**，不限年份以避免本地年份错误；再按 2022–2026 的正式日期口径筛选。该库不含 PNAS，也不覆盖全部统计/CS 目标 venue。实际 FTS 查询包括锚点完整标题、`"Imai" AND "Nakamura"`、`"causal" AND "unstructured"`、`"confounding" AND "text"` 等 10 组，另以语言模型/非结构化数据和因果调整的关键词组合扫描摘要。

精确锚点命中 **0**；宽关键词组合命中 **354 条记录**，按 DOI 或规范化标题粗去重为 **339 篇**。354 条均完成标题/元数据筛查及原文自动关键词定位，其中 **12 条**做了重点正文段落核查；其余 **342 条**未推进，不能视作已全文证实排除。生成摘要与参考文献命中仅用于发现，不能证明发表身份或科学结论。源数据库前后大小、修改时间、SHA-256 相同，未写源库。

EDITH 推进 1 篇 BERT 评论分析应用，官方在线年核实为 2022，现已正式列入补充；另 1 篇词袋/ReLU 的文本 DML 近邻因模型角色不符未推进。本轮 **EDITH 来源正式新增 1 篇**。网络另找到 8 篇近邻，与 EDITH 这篇合为 9 篇，经标题、DOI、arXiv 交叉查重后收录为 3 篇主目录、6 篇补充。加上 PNAS GPI，本轮共新增 10 篇。见 [GPI 与相近论文阅读指南](unstructured-causal.md)。

本轮实际查询、失败与恢复过程、筛查记录及候选证据保存在本机研究日志中，入口见本机交接；没有把 EDITH 原文、数据库或完整摘要加入公开仓库。本次收录继续使用同一轮已完成的 EDITH 和网络核验记录，没有另行扩大检索；逐条 `verified_on` 保留实际核验日期。基础覆盖台账仍为 **2026-09-09**，仅本页指定方向增补至 **2026-10-08**；没有将任何 venue-year 标记为穷尽完成。

## 2026-11-11：因果公平生成定向补充

核验 [Causally Fair Generation with Large Language Models](https://arxiv.org/abs/2610.04444) 的三位作者、2026-10-03首发日期、摘要与部分正文。仅确认预印本身份，加入补充、不计主目录，不推断顶会或期刊录用。因果约束针对生成分布，不是LLM采用效果研究；数据代表性与因果图假设仍是适用条件。

本轮重新实际查询文献库：4项精确短语，0命中、无截断；另做网络发现和原始来源核验。基础2026-09-09及既有定向覆盖边界不变，不声称已补齐其后的全部成果；未复现实验。

## 2026-11-13：JMR OnlineFirst 状态修正

[Evaluating Novel Unstructured Treatments with Generative AI](https://journals.sagepub.com/doi/10.1177/00222437261476639) 的官方页面现显示 Research article / OnlineFirst，首次在线日期为2026-08-03。将原 accepted 更新为 published，移除题名前缀 EXPRESS，并核对四位作者（官方署名 James C. Reeder 含 III 后缀）；保留原稳定ID、DOI及2026归档，不重复计数，也不把今天写成发表日期。主目录仍87篇，其中86篇正式发表、1篇已接收。

本轮文献库3项精确短语查询成功，0命中、无截断；另做官方来源定向核验。内容短评仍为摘要层级，未通读全文或复现实验；基础覆盖日期与其他条目核验日期不变。

## 2026-11-14：Biometrika 水印论文正式卷期修正

[Optimal watermark generation under Type I and Type II errors](https://doi.org/10.1093/biomet/asag049) 的OUP官方可读索引显示113(4)、文章asag049，2026-08-08在线发表、2026-10-26完成排版。出版商提交的[Crossref记录](https://api.crossref.org/works/10.1093/biomet/asag049)交叉确认六位作者、卷期、在线日期及VoR链接；直接OUP页面返回访问验证，未绕过或据此声称阅读全文。将原accepted改为published，按官方题名调整大小写，保留稳定ID、DOI与2026归档。主目录仍87篇，现均为正式发表；补充35、待核验1不变。排版历史不等于科学更正声明。

本轮文献库3项精确短语查询成功、0命中、无截断；定向网络核验只更新本条元数据，内容短评仍依据摘要，未审计理论证明或复现实验。基础覆盖日期和其他论文核验日期不变。

## 2026-11-17：家庭行为预测工作论文

定向补入[HouseholdBench](https://www.nber.org/papers/w35927)，与[arXiv 2610.07563](https://arxiv.org/abs/2610.07563)按同一研究去重。NBER官方可读索引确认七位作者、工作论文35927、2026年10月及DOI；直接页面403。内容以arXiv摘要为主，另读作者项目链接的代码README，确认评分入口、部分数据需独立授权及时间切分限制，未运行代码或复现实验。只列补充，不推断顶会顶刊录用。

本库本轮文献库3项精确短语查询成功、0命中、无截断；新增来自网络。主目录87、补充36、待核验1；原2026-09-09全库覆盖基线及既有候选证据缺口不变，不声称穷尽检索。

## 2026-11-19：人机观测的统计可比性

补充[Are Human and LLM-Generated Observations Statistically Comparable?](https://www.mdpi.com/2673-2688/7/11/446)。官方页核验六位作者、2026-11-01、AI 7(11):446、DOI及Communication类型；仅读摘要、引言、结论与数据声明。文章未产生或分析新数据，作为合成受访者推断的方法评论，不当作新理论或实证验证。名单外期刊仅列补充，主目录87、补充37、待核验1。

本库本轮3项文献库精确短语查询成功、0命中、无截断；新增来自网络。原2026-09-09覆盖基线和其他候选证据缺口保留，不声称全量检索或实验复现。

## 2026-11-27：LLM 生成人类预期的有效性

按用户提供的链接补入 [Completions, Not Convictions: Can LLM Outputs Proxy for Human Expectations?](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7265538)。SSRN 可读检索记录核对三位作者（Stefan Nagel、Claire Tseng、Dacheng Xiu）、DOI、2026-08-13 首次发布和 2026-11-09 修订；[Chicago Booth Fama-Miller 官方页](https://www.chicagobooth.edu/research/fama-miller/finance-research/working-papers/2026/completions-not-convictions)交叉确认当前标题、摘要与工作论文身份。保留旧标题，与同一 SSRN ID 的其他版本合并为一篇。未取得目标 venue 正式发表或接收证据，新增 1 篇补充；当前主目录 89、补充 40、待核验 1。

最新版内容短评仅依据官方摘要。SSRN 直接页面与下载返回 403，学校下载链接失效；取得的作者托管 PDF 是 2026-08-11 的 75 页旧版，仅局部阅读引言和第 6 节，未取得 80 页最新版全文。条目以 `abstract-only` 标明当前修订版的阅读深度；不混用新旧版本的数值结论或校正细节，没有复现实验。

同轮适配评估已于 2026-11-27 21:39:43（Asia/Hong_Kong）实际搜索 EDITH：按完整标题关键词、新旧副标题和三位作者组合执行 4 组 FTS 查询，并查标题/DOI，均成功、零命中、无截断。范围为当前库全部 16 刊、41,873 条记录的元数据索引，不是全库原文扫描；源库 SHA-256、大小和修改时间保持。EDITH 来源最终纳入 0，用户链接经网络原始来源核验后纳入 1。本次收录继续使用该轮查询，未另起搜索或宣称全领域覆盖；实际 SQL、时间、筛查与版本证据保存在本机交接所指日志中。基础覆盖日期、venue 注册表及主目录覆盖计数保持不变。

## 2026-12-04：合成调查与民意研究定向补充

新增两篇arXiv预印本与一篇Nature Perspective，均列补充；主目录89篇、覆盖基线和已有待核验条目不变。

- [Answering the persona](https://arxiv.org/abs/2611.27449)：PDF首页交叉确认作者姓名，阅读摘要与引言选段，区分群体典型反应与个人异质性。
- [European Populations](https://arxiv.org/abs/2611.33503)：仅摘要级，公开群体统计训练不等同个人数字孪生；留出问题多来自已有调查系列，交通模拟预测尚待未来检验。
- [AI and public opinion research](https://www.nature.com/articles/s41586-026-11396-5)：官方页面确认2026-12-02发表、九位作者与Perspective类型，仅读摘要，不当作实证效果研究。

本轮EDITH三项定向查询成功、零命中，新增来自原始网络来源；未复现实验，不宣称完整主题或venue-year覆盖。

## 2026-12-05：主动多预测器推断

补充收录[AM-PPI](https://arxiv.org/abs/2605.08429)预印本，依据2026-11-27的v2。除摘要和元数据外，读取LLM监测实验选段：其标签来自人为扰动，并非临床专家金标准；v2已把全局最优表述改为条件最优，未独立核验理论证明或复现。

本轮EDITH三项查询成功、零命中，新增来自原始预印本；主目录、基础覆盖日期及正式待核验数量保持。

## 2026-12-06：排行榜比较的统计审计

补充收录[RankCert](https://arxiv.org/abs/2612.04061)预印本。核验十位作者及2026-12-02首发，阅读摘要与审计界、结论类型和LLM评审实验选段。肯定性认证依赖有效误差上界与抽样条件；否定性判断也不是无条件保证。未通读证明、核验正式录用或复现实验。

本轮EDITH三项定向查询成功、零命中，新增来自原始网络来源。ICML2026的conformal-PPI论文已确认发表，但LLM相关性待正文核验，未纳入。主目录、基础覆盖日期及正式待核验清单保持。

## 2026-12-28 多种模型评分下的回归推断

补充收录 [Generative Measurement Systems](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7441858)。[Crossref 注册信息与摘要](https://api.crossref.org/works/10.2139/ssrn.7441858)确认预印本类型，作者按 SSRN 和注册记录列为 Kun Li、Lin Hu、Bin Gu。[WISE 2026 议程](https://wiseconf2026.github.io/WISE-2026-Program.pdf?v=20261214)列出同题短文报告，署名顺序不同，按同一研究处理。

作者在模拟和受控测试中检查能否恢复已知回归系数。众筹样本中，项目披露的风险程度缺少可直接核对的真值，作者用留出的评分数据检验模型预测的相关性。全文未取得，导读依据摘要，未复现实验。[文本测量目录的导读](https://github.com/sjsj0101/text-measurement-papers/blob/main/topics/measurement-error-and-inference.md#li-2026-generative-measurement-systems)侧重多个评分流程之间的共同误差。

本轮面向 EDITH 全部期刊和年份，按题名、作者、校准案例和共享测量误差执行五项元数据查询，另核对题名和 DOI。检索成功，零命中，EDITH 纳入 0 篇。网络核验后新增 1 篇补充，沿用原有主目录覆盖范围。
