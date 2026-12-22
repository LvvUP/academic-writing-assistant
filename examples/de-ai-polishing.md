# 去 AI 味与自然学术表达示例（多学科中英对照）

> **声明**：本文件所有段落、数值、样本量、实验条件与案例均为**合成教学示例（synthetic teaching examples）**，仅用于展示去 AI 味润色的方法与保真红线，不对应任何真实已发表文献或实证研究。

去 AI 味的核心不是追求“花哨”或规避检测器，而是删去空洞套话、打破机械结构、回归本学科一线学者的平实表达，同时**严格保留锁定数值、承重限定词与学科专词**。

---

## 示例一：中文｜工程与材料科学（删套话帽 + 破机械排比 + 删段尾拔高）

### 原文（典型 AI 腔，合成）

```text
值得注意的是，随着新能源储能技术的蓬勃发展，固态电解质的界面稳定性问题显得至关重要。
首先，本研究通过原位表面包覆策略，显著提升了复合电极的循环效能。其次，在 200 ℃ 以下的
测试条件下，改性样品的界面阻抗在一定程度上有所降低，循环 500 次后的容量保持率达到 88.4%。
此外，电镜表征进一步凸显了包覆层在抑制界面副反应方面的关键作用。综上所述，本研究不仅
深化了对界面退化机制的理解，而且为高性能固态电池的产业化应用开辟了新路径、奠定了坚实基础。
```

### 改后（自然学者表达）

```text
本研究采用原位表面包覆处理复合电极。在 200 ℃ 以下测试时，改性样品的界面阻抗有所降低，
循环 500 次后容量保持率为 88.4%；电镜结果显示包覆层减少了界面副反应。
```

### 改动说明

| 原文片段 | 处理 | 层级 | 说明 |
|---|---|---|---|
| 值得注意的是，随着新能源储能技术的蓬勃发展……显得至关重要 | 删除 | L2 | 删去空洞背景帽与泛化形容词；如需背景，应改用作者提供的具体技术瓶颈 |
| 首先……其次……此外……综上所述…… | 改写结构 | L2 | 破除机械四段式连接词，按“方法 → 性能结果 → 表征结果”自然衔接 |
| 显著提升了复合电极的循环效能 | 合并/删除空泛表述 | L2/L3 | “显著”未见统计检验且“效能”空泛，后文已给出具体数值 `88.4%`；若原文另有对照组数据，可补充具体差值 |
| 不仅深化了……而且开辟了新路径、奠定了坚实基础 | 删除 | L2 | 删去无实证支撑的段尾空洞拔高 |
| `200 ℃ 以下`、`500 次`、`88.4%`、`有所降低` | 原样保留 | 锁定/承重 | 保留全部温度上限、循环次数、容量保持率及有限幅度限定 |

---

## 示例二：English｜Medicine / Public Health（Cut clichés + break `Not only…but also…`）

### Source (AI-inflated draft, synthetic)

```text
It is worth noting that the intricate relationship between outpatient follow-up timing
and hospital readmission remains a pivotal issue in clinical care. In this study, we
delved into a multifaceted retrospective cohort of 412 older adults discharged with heart
failure. Notably, our meticulous analysis underscores that scheduling follow-up within
7 days was associated with a lower 90-day readmission risk (HR = 0.78, 95% CI 0.64–0.95).
Not only does this finding bolster the importance of timely post-discharge care, but it
also paves the way for transforming transitional care guidelines nationwide.
```

### Revision (Natural scholarly prose)

```text
We examined the association between outpatient follow-up timing and 90-day readmission
in a retrospective cohort of 412 older adults discharged with heart failure. Scheduling
follow-up within 7 days was associated with a lower risk of 90-day readmission
(HR = 0.78, 95% CI 0.64–0.95).
```

### Revision notes

- **Clichés removed (L2)**: `It is worth noting that`, `intricate`, `pivotal`, `delved into`, `multifaceted`, `Notably`, `meticulous`, `underscores`, `bolster`, `paves the way for`, and the symmetrical `Not only…but also…` template.
- **Overclaim flagged (L3)**: `transforming transitional care guidelines nationwide` overstates what a single retrospective cohort (`n = 412`) supports; removed rather than rephrased as fact.
- **Optional L3 candidate (kept outside the body)**: Because the source did not state an observational caveat, we did not insert one silently. If the author wishes to add a closing boundary sentence, a conditional candidate is: *"Because the cohort is observational, these results reflect an association rather than a causal effect of earlier follow-up."*
- **Locked & load-bearing preserved**: `412`, `7 days`, `90-day`, `HR = 0.78, 95% CI 0.64–0.95`, and `was associated with` (not upgraded to `reduced` or `caused`).

---

## 示例三：中文｜经管与社会科学（去公文/商业宣传腔，守实证边界）

### 原文（公文腔 + AI 套话，合成）

```text
在数字经济日新月异的大背景下，数字化转型已成为赋能传统制造企业高质量发展的核心抓手。
基于 2015–2022 年 A 股制造业上市公司面板数据，本文全方位、多维度地剖析了数字化投入对
企业全要素生产率的影响。实证结果表明，数字化投入每提高 1 个标准差，企业全要素生产率
平均上升 2.3%（p < 0.01），且该正向关联在融资约束较低的企业中更为明显。总而言之，
本文为推动制造业全面数字化升级提供了新思路与新视角。
```

### 改后（自然学者表达）

```text
基于 2015–2022 年 A 股制造业上市公司面板数据，本文考察了数字化投入与企业全要素生产率
之间的关系。估计结果显示，数字化投入每提高 1 个标准差，企业全要素生产率平均提高 2.3%
（p < 0.01）；这一正向关联在融资约束较低的企业样本中更为明显。
```

### 改动说明

- **清除套话（L2）**：删去“日新月异”“赋能”“核心抓手”“全方位、多维度”“总而言之……提供了新思路与新视角”；“剖析”改为平实动词“考察”。
- **守住实证与锁定边界**：保留 `2015–2022 年`、`A 股制造业上市公司`、`1 个标准差`、`2.3%`、`p < 0.01` 以及“正向关联”（不把未展示识别策略的关联擅自改写为因果“促进”）。

---

## 示例四：English｜Humanities / History（Remove ornate filler without flattening argument）

### Source (AI-inflated draft, synthetic)

```text
Through a rich tapestry of municipal tax ledgers and guild petitions from 1740 to 1765,
this article delves into the intricate dynamics of artisan mobility in Lyon. These
archival records serve as a compelling testament to the paramount role of seasonal
credit networks, seamlessly illustrating how journeymen navigated guild restrictions.
Furthermore, the correspondence underscores that municipal enforcement was often uneven
across districts, thereby offering a nuanced perspective on eighteenth-century urban labor.
```

### Revision (Natural scholarly prose)

```text
Drawing on municipal tax ledgers and guild petitions from 1740 to 1765, this article
examines artisan mobility in Lyon. The records suggest that seasonal credit networks
helped journeymen work around guild restrictions. The correspondence also indicates
that municipal enforcement was often uneven across districts.
```

### Revision notes

- **Clichés removed (L2)**: `rich tapestry`, `delves into`, `intricate dynamics`, `compelling testament to`, `paramount`, `seamlessly`, `underscores`, `Furthermore`, `nuanced perspective`.
- **Fidelity red line**: Retained the archival dates (`1740 to 1765`), specific source genres (`municipal tax ledgers`, `guild petitions`, `correspondence`—without adding unstated qualifiers such as `Surviving`), and interpretive/frequency hedges (`suggest`, `indicates`, `often uneven`) without inventing district names or percentages.

---

## 示例五：反例与保真红线对照（双语短例，合成）

去 AI 味最常见的错误是**为了“读起来干脆”而破坏承重限定词、误删学科专词或虚构具体细节**。

| 风险类型 | 原文（合成） | 错误的“去 AI 味”改法（禁止） | 正确改法 |
|---|---|---|---|
| **误删承重限定词** | 该干预措施在部分农村地区可能有助于降低返贫风险。 | 该干预措施降低了农村地区的返贫风险。（删了“部分”“可能”，把推测写成定论） | 该干预措施在部分农村地区可能降低返贫风险。（仅删冗余“有助于”，保留范围与可能性） |
| **误删学科专词** | `We mapped the energy landscape of the folded protein using molecular dynamics.` | `We mapped the energy field of the folded protein…`（把物理/化学专词 `energy landscape` 误当套话改错） | 保留 `energy landscape` 原词不动。 |
| **虚构细节装具体** | `Notably, the new catalyst achieved promising durability in preliminary tests.` | `The new catalyst maintained 94% activity over 1,000 hours in preliminary tests.`（捏造不存在的 `94%` 与 `1,000 hours`） | `The new catalyst showed durability in preliminary tests.` + 正文外建议补充具体时长与保持率。 |

---

## 配合本地轻量自检脚本

较长中英文稿件在自然化润色后，如具备 Python 环境，可运行：

```bash
python3 -B <skill-root>/scripts/manuscript_audit.py <稿件路径> --checks ai_cliches
```

脚本会给出高频套话与连续机械过渡词的行号提示。输出结果**仅作表达自检参考，不构成 AI 检测分数或文章质量判定**；命中学科专词时应直接保留。
