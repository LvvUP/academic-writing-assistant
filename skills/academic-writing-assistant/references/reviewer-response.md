# Reviewer Response and Rebuttal

审稿回复要准确呈现审稿意见、作者立场、实际工作状态与证据，语气保持**不卑不亢的同行学者交流姿态**。期刊回复信和会议 rebuttal 形式有别，篇幅、允许材料与修订时机以目标 venue 现行规则为准。

## Before drafting

先从用户材料确认四件事（已确认项不反复追问，缺口集中标出，可保真的回复先写）：

- 审稿人具体说了什么。仅有概述时可先写带占位初稿并注明未见原话，不假装逐字引用。
- 作者立场：同意、部分同意，还是有依据地不同意。未知时不替作者全盘认错。
- 实际行动状态：哪些修订已完成、哪些是作者确认的计划、哪些只是可选建议。
- 证据与位置：哪些数据、修订位置、实验/分析条件与统计检验已提供。

## 语气校准：去过度讨好腔 → 不卑不亢同行学者语气

审稿人是学术同行，不是评判者或上级。过度卑微道歉和浮夸奉承既无助于说服，还容易把并未犯错的合理设计写得心虚。

| 过度讨好 / 卑微道歉腔（避免） | 不卑不亢的同行学者表达（推荐） |
|---|---|
| `We sincerely apologize for this grave oversight and deeply regret any confusion caused.` | `Thank you for pointing this out. We have clarified [specific point] in [Section X].` |
| `Thank you for this brilliant, insightful, and extraordinary comment that greatly elevated our paper.` | `Thank you for this helpful comment.` / `We appreciate the reviewer raising this point.` |
| `We are truly sorry that our writing was so poor and unclear.` | `We have revised [Section X] to state [specific point] more clearly.` |
| `With all due respect, we humbly beg to differ with the reviewer's esteemed opinion…` | `We appreciate this suggestion; however, [evidence-based reason].` |
| 非常抱歉给审稿专家带来了极大困扰，这是我们极其严重的疏忽。 | 感谢审稿专家指出这一问题。我们已在第 X 节补充说明了[具体内容]。 |
| 感谢您极其深刻、极具启发性、高屋建瓴的宝贵意见！ | 感谢审稿专家的宝贵意见。 / 感谢指出这一关键问题。 |
| 由于我们水平有限，原文表述非常糟糕，在此深表歉意。 | 原文此处表述不够明确，我们已在第 X 节修订如下。 |
| 冒昧向专家汇报，我们实在不敢苟同…… | 感谢专家的建议。结合本研究的[具体设计/数据/规范]，我们倾向于保留原处理，理由如下： |

## 标准化逐条回应模板

逐条回应按 `Comment → Response → Revision (Location + Before/After) → Status` 组织；仅填入用户已提供或确认的真实信息：

```text
Comment [原编号；无原编号时标明“整理编号 Comment 1”]:
> [审稿意见原文或已标明为概述的要点]

Response:
[直接表态（同意 / 部分同意 / 有据礼貌不同意）+ 核心依据与解释，语气平实克制]

Revision:
- Location: [真实章节 / 页码 / 行号 / 表图号；若未改稿则写“No manuscript change”并说明原因]
- Before: "[修改前原文片段]"
- After: "[修改后修订片段]"

Status: [Completed / Planned (author-confirmed) / No text change (with rationale) / Pending author input]
```

### 行动状态用语边界

| 状态 | 可用表述 |
|---|---|
| 作者明确已完成，且提供内容/位置 | `We have revised [真实位置] to [已提供的改动].` / “我们已在[真实位置]修订为……” |
| 作者明确决定未来做 | `We will [已确认计划].` / “我们计划在修订稿中……” |
| Agent 建议作者考虑 | 放正文外：“建议补充……”；绝不代写成 `We will` |
| 未知 | `[请确认是否已完成及真实位置/结果]` |

不凭空生成审稿人编号、表号、章节号、新实验、修订承诺或作者立场。统计量必须写清归属（方法得分、baseline 还是配对差值）；SD、variance 与显著性不可混用。

## 有据礼貌反驳（Respectful disagreement）

作者有充分理由不同意审稿意见时，按三步平稳回应，既不防守情绪化，也不违心妥协：

1. **承认关注点**：简短认可审稿人提问的出发点（如“We understand the concern regarding…” / “我们理解专家对……的关切”），不讽刺也不奉承。
2. **呈现具体依据**：用研究设计边界、已有数据/统计检验、理论前提或现行学科规范直接说明为何不采纳该改动（例如回顾性队列无法补随机分组、文本史料不存在某字段、不同识别假设对应不同估计量）。
3. **说明是否补充澄清**：仅当作者确认已在稿件中新增解释时，才在 `Revision` 中给出 `Location + Before/After`；未改稿则如实标 `No text change (with rationale)`，不假称“已修改某节”。

## 期刊回复信与会议 Rebuttal 差异

- **期刊回复信**（多数学科主流）：通常逐条回应全部意见，保留原编号与原话，在 `Revision` 附上真实定位与前后对照文本。
- **会议 rebuttal**（计算机等以会议为主的领域）：在篇幅限制下优先覆盖核心技术争议；同类问题可合并但不遗漏独立异议。不从“会议”自动推断必须承诺修订或允许追加实验，按具体年份与轨道政策处理。

## 疑难场景处理

- **创新性不清**：依据已有材料说明与最近工作的具体差异；缺对比材料时留占位，不靠 `novel`/`first` 硬顶。
- **无法补实验 / 补数据**：只写作者确认的客观限制与替代说明；Agent 的补救想法列在正文外供作者决定。
- **审稿人误解**：直接引用原文位置与已有证据澄清；除非作者确认，不替作者揽责称“我们写得不清楚”。
- **多位审稿人意见矛盾**：点明冲突并提供可选取舍，待作者确认后再写入回复。
- **语气不友好的意见**：只回应学术内容，保持专业克制；是否联系编辑作为可选建议由作者决定。

## 合成示例（简版）

输入（合成）：审稿意见是 `The sample is drawn from a single province, so the generalizability of the findings is unclear.` 作者说明：“同意，已在 5.3 节研究局限里补充说明，没有新增数据；原文该段未提及单省样本限制，修订后加入该句。”

```text
Comment: The sample is drawn from a single province, so the generalizability of the findings is unclear.

Response: Thank you for pointing this out. We agree that drawing the sample from a single province limits the generalizability of our findings.

Revision:
- Location: Section 5.3 (Limitations)
- Before: [请提供 5.3 节原句，若为新增段可标“Added at the end of Section 5.3”]
- After: [请粘贴作者在 5.3 节实际补充的英文/中文修订句]

Status: Completed (text excerpt pending confirmation; no new data added)
```

说明：如实记录作者确认的立场、修改位置与“未新增数据”，不替作者承诺补采其他省份样本，也不把“已交代局限”写成“问题已解决”。更多完整多学科示例（含“有据礼貌反驳”与去讨好腔改写）见仓库 `examples/reviewer-response.md`。
