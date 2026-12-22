# 审稿回复示例：事实边界、同行语气与有据反驳

以下所有审稿意见、研究场景、章节号与数值均为**合成教学示例**，不对应真实论文或期刊。回复篇幅、结构与允许提交的材料以具体 venue 规则为准。

## 示例一：已完成的修改（信息缺口保留占位）

### User Input

```text
Reviewer: The novelty of the proposed method is unclear.
我们已经在修订稿的 3.1 节加了一段说明，并新增了 Table 6。
```

### Expected Output

```text
Comment:
> The novelty of the proposed method is unclear.

Response:
Thank you for pointing this out. We have added a clarifying paragraph in Section 3.1 and included Table 6 in the revised manuscript. [请提供具体技术区别、修订段落与 Table 6 内容，以便说明如何直接回应创新性质疑。]

Revision:
- Location: Section 3.1; Table 6
- Before: [请提供 3.1 节修改前原文；若为新增段落请标明“Added at the end of Section 3.1”]
- After: [请粘贴实际修订后的说明段落与 Table 6 标题]

Status: Completed (text excerpts pending author input)
```

说明：陈述作者确认的新增位置，不猜测 Table 6 是消融实验，也不替作者默认承认原文表述糟糕。

## 示例二：标准差归属未知

### User Input

```text
ICLR 审稿人：The improvement over baselines is marginal and may be within noise.
我们跑了 5 个种子，均值提升 2.1 个点，标准差 0.3。
```

### Expected Output

```text
We evaluated 5 seeds and observed a mean improvement of 2.1 points.
[请确认 0.3 是方法得分、baseline 得分，还是逐种子配对差值的标准差，
并补充对应统计分析后再回应波动问题。]
```

说明：均值差不能单独排除随机波动；不补写审稿编号、Table 2、显著性结论或修订承诺；标准差不等于方差。

## 示例三：作者已确认统计量与计划

### User Input

```text
同一评测协议下，5 对种子结果的平均差值为 2.1 个百分点；0.3 个百分点是这 5 个
配对差值的样本标准差。我们已决定在修订稿的补充材料中提供逐种子结果，尚未添加。
暂未提供显著性检验。
```

### Expected Output

```text
Across 5 paired seeds under the same evaluation protocol, the mean difference
was 2.1 percentage points, with a sample standard deviation of 0.3 percentage
points for the paired differences. We will provide the per-seed results in the
supplementary material of the revision.
```

说明：不再追问已确认的定义或计划；仍不据此推断统计显著性或写成“已添加”。

## 示例四：有据礼貌反驳（医学 / 回顾性临床队列，英文合成示例）

### User Input

```text
Reviewer 2, Comment 4: The authors should perform a randomized subgroup comparison
between early and late treatment initiation to confirm whether earlier dosing causes
lower 90-day readmission.
作者说明：本研究是基于某医院 2019–2023 年电子病历的回顾性观察队列（n = 412），
不存在随机分组，无法开展随机亚组比较；也不同意把结果写成因果结论。我们已在修订稿
Section 4.2（Discussion – Limitations）末尾加了一句说明回顾性设计与非随机分组边界。
原句末尾是：“Second, residual confounding from unmeasured comorbidities cannot be excluded.”
修订后在其后新增：“Third, because treatment timing was determined clinically rather than by
randomization in this retrospective cohort (n = 412), our findings reflect an observational
association rather than a causal effect of earlier dosing.”
```

### Expected Output

```text
Comment (Reviewer 2, Comment 4):
> The authors should perform a randomized subgroup comparison between early and late
> treatment initiation to confirm whether earlier dosing causes lower 90-day readmission.

Response:
Thank you for raising this methodological point. We agree that randomization is required
to establish a causal effect of earlier dosing on 90-day readmission. However, because this
study is a retrospective observational cohort drawn from 2019–2023 electronic health records
(n = 412), treatment timing was determined clinically and no randomized allocation exists
in the dataset. Consequently, a randomized subgroup comparison cannot be conducted on these
data, and we retain an associational rather than causal framing. To make this design boundary
explicit, we have added a clarifying limitation in Section 4.2.

Revision:
- Location: Section 4.2 (Discussion – Limitations)
- Before: "Second, residual confounding from unmeasured comorbidities cannot be excluded."
- After: "Second, residual confounding from unmeasured comorbidities cannot be excluded.
  Third, because treatment timing was determined clinically rather than by randomization in
  this retrospective cohort (n = 412), our findings reflect an observational association rather
  than a causal effect of earlier dosing."

Status: Completed (respectful disagreement with rationale; clarifying limitation added)
```

说明：不卑微道歉，也不强硬反击；先认可方法学前提，再依据回顾性队列的客观边界平稳说明为何无法采纳，并如实列出作者已完成的前后修改文本与锁定数值（`2019–2023`、`n = 412`、`90-day`）。

## 示例五：去过度讨好腔并改写为标准化回复（经管 / 政策评估，中文合成示例）

### User Input

```text
请帮我润色这段中文审稿回复，去掉太卑微的语气，改成规范格式。
审稿意见（专家 1，意见 2）：样本仅涵盖东部三省 2016–2022 年制造业上市公司，结论能否推广到中西部企业尚不明确。
作者草稿：非常抱歉给审稿专家带来了极大困扰，感谢您极其深刻、高屋建瓴的宝贵意见！这确实是我们极其严重的疏忽。
我们目前无法获取中西部未上市企业数据，所以没有扩大样本，但已在第 5.2 节修改了表述，把原句
“本政策对我国制造业企业研发投入具有普遍促进作用。”改成了
“在东部三省 2016–2022 年制造业上市公司样本中，该政策与企业研发投入增加显著相关（系数 0.084，p < 0.01）；
这一结论是否适用于中西部地区及非上市企业，仍需后续研究检验。”
```

### Expected Output

```text
Comment（专家 1，意见 2）：
> 样本仅涵盖东部三省 2016–2022 年制造业上市公司，结论能否推广到中西部企业尚不明确。

Response：
感谢审稿专家指出样本外推范围的问题。我们同意，当前样本仅覆盖东部三省 2016–2022 年
制造业上市公司，结论不宜直接推广至中西部地区或非上市企业。由于目前缺乏中西部非上市企业
数据，本次修订未扩充样本，但我们已在第 5.2 节收紧结论表述，明确限定适用范围。

Revision：
- Location：第 5.2 节
- Before：“本政策对我国制造业企业研发投入具有普遍促进作用。”
- After：“在东部三省 2016–2022 年制造业上市公司样本中，该政策与企业研发投入增加显著相关
  （系数 0.084，p < 0.01）；这一结论是否适用于中西部地区及非上市企业，仍需后续研究检验。”

Status：Completed（未新增样本；已收紧结论适用范围）
```

说明：删去“极其严重的疏忽”“高屋建瓴”等卑微与奉承措辞，保持同行学者平实语气；完整保留样本范围、年份、系数 `0.084` 与 `p < 0.01`，如实交代未扩充样本的原因。
