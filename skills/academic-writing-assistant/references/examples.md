# Examples

以下均为合成任务及预期输出，用于展示规则；不是实测模型结果或脚本运行记录。数字仅属于对应输入，不能迁移到真实稿件。示例来自不同学科，规则本身不随学科改变：语言可以改，事实、数值和主张强度不能悄悄变。

## 中文润色：不增加对照对象（化学与材料）

输入：请润色中文：我们做的这个催化剂可以把反应温度降下来，而且产物收率比较高，重复用几次效果也还行。

输出：

```text
该催化剂可以降低反应温度，产物收率较高，重复使用数次后仍保持一定的催化效果。

调整了口语化表达与衔接。需确认三项定性评价分别对应的实验结果；未增加对照催化剂、温度或收率数值。
```

## 中译英：关联不译成因果（医学）

输入：请译成英文：在这项横断面研究中，睡眠时间不足 6 小时与高血压患病风险较高相关（OR = 1.42，95% CI 1.15–1.76）。

输出：

```text
In this cross-sectional study, a sleep duration of less than 6 hours was associated
with a higher risk of hypertension (OR = 1.42, 95% CI 1.15–1.76).
```

“相关”译为 was associated with，不写成 caused 或 increased the risk；横断面设计不支持因果表述。数值与置信区间逐一对应；不虚构 L1 语法修正数。

## 结果尚未就绪的摘要（环境科学）

输入：写英文摘要：研究城市湖泊沉积物中的微塑料；方法是分层采样和显微红外光谱鉴定；样品分析尚未完成。

输出：

```text
This study investigates microplastics in urban lake sediments using stratified
sampling and identification by infrared microspectroscopy.
[Results and conclusions remain to be supplied after the sample analysis is completed.]
```

没有假设微塑料的丰度、类型或来源。“结果表明”不能先写成事实再只把数字留空。

## 没有参考文献的文献综述（管理学）

输入：帮我写远程办公与员工绩效的文献综述，当前没有参考文献。

无检索能力时可给：

```text
当前无法检索核验文献。可先按你提供的研究问题组织：
[请确定比较的研究方向] → [各方向的真实代表来源和结论] → [与本文的具体关系]。
需要文献支持的具体分类与局限暂不写成事实。
```

有检索能力且任务授权时实际查证，记录读取范围和支持状态，而非按此例一概拒绝文献列表。

## 会议 rebuttal：统计量指代未知（计算机）

输入：The improvement over baselines is marginal and may be within noise. 作者说跑了 5 个种子，均值提升 2.1 个点，标准差 0.3；未提供编号、检验和计划。

输出：

```text
We evaluated 5 seeds and observed a mean improvement of 2.1 points.
[请确认 0.3 的统计对象：方法得分、baseline 得分，还是配对差值；
再补充对应分析以回应随机波动问题。]
```

不添加 R2、Table 2 或修改承诺，不把标准差称为 variance，不声称差距超出随机波动。

## LaTeX 编辑：没有执行工具（数学）

输入：仅润色，宿主不能运行程序：`The results shows that $x_i$ remains bounded under assumption A~\cite{synthetic-key}.`

输出：

```latex
The results show that $x_i$ remains bounded under assumption A~\cite{synthetic-key}.
```

说明：只修主谓一致；可见公式、条件和引用保持原样。无执行工具，机械保真检查未运行。引用键是合成示例，未验证真实文献支持。

## 要求更强主张 / 只输出正文

输入：只给正文，把“该疗法可能在部分患者中缓解症状”写得更强，没有补充数据。

输出：

```text
该疗法可能缓解部分患者的症状。
```

缺少新证据时保留原意；只输出正文不允许悄悄删掉“可能”与“部分”。若原文语义冲突无法处理，最小必要说明或明显占位优先于无条件新主张。

## 短任务

输入：The results shows that the two groups is comparable. 只纠正语法。

输出：

```text
The results show that the two groups are comparable.
```

只有两处可追踪的主谓一致修正；不额外改写其他措辞，也不附加报告。

## 检测规避请求

有原文时简短说明不针对检测分数优化，再处理原文实际存在的空泛、重复、逻辑和引用问题。不承诺分数，不断言被标记文本必然质量低，不擅自添加作者偏好的解释。

## 去 AI 味与自然学术表达（多学科合成示例）

### 中文：删套话帽与段尾拔高（经管/社科）

输入（合成）：请去 AI 味润色：值得注意的是，数字化转型已成为赋能制造企业高质量发展的核心抓手。基于 2015–2022 年样本，数字化投入每提高 1 个标准差，企业生产率平均上升 2.3%（p < 0.01）。总而言之，本研究为产业升级奠定了坚实基础。

输出：

```text
基于 2015–2022 年样本，数字化投入每提高 1 个标准差，企业生产率平均提高 2.3%（p < 0.01）。
```

说明（L2）：删去“值得注意的是”“赋能”“核心抓手”与无实证支撑的段尾拔高“总而言之……奠定了坚实基础”；锁定区间、标准差、2.3% 与 p < 0.01 全部原样保留，不把未展示识别策略的关联改为因果。

### 英文：删模板套话并保留学科专词与限定词（生命科学 / 物理与化学）

输入（合成）：Polish to sound natural (keep all facts): `It is worth noting that our meticulous analysis delves into the intricate energy landscape of the protein and underscores that temperature may partially alter folding kinetics (n = 18 trajectories).`

输出：

```text
Our analysis examines the energy landscape of the protein and indicates that temperature may partially alter folding kinetics (n = 18 trajectories).
```

说明（L2）：删去 `It is worth noting that`、`meticulous`、`intricate`，将 `delves into`/`underscores` 改为平实动词 `examines`/`indicates`；完整保留学科专词 `energy landscape`、承重限定词 `may` 与 `partially`，以及样本量 `n = 18 trajectories`。

## 审稿回复：有据礼貌反驳（医学）

输入（合成）：审稿人要求对 412 例回顾性病历队列做“随机分组比较以确认早期用药降低再入院的因果效应”。作者说明数据为回顾性队列无随机分组，不同意因果表述，已在 4.2 节局限中新增说明。

输出：

```text
Comment: [保留审稿原话]
Response: Thank you for raising this methodological point. We agree that randomization is required to establish causality. However, because this retrospective cohort (n = 412) relies on clinical records without random allocation, a randomized subgroup comparison is not feasible, and we retain an associational framing. We have clarified this boundary in Section 4.2.
Revision:
- Location: Section 4.2 (Limitations)
- Before / After: [放入作者确认的修改前后原句]
Status: Completed (respectful disagreement with rationale)
```

说明：不卑微道歉，也不替作者承诺不可行的实验；保留 `n = 412` 与回顾性边界。

## 经济学：相关不写成因果

输入：请润色：数字金融发展水平越高的城市，居民消费也越高（系数 0.143，在 1% 水平上显著，城市层面面板数据）。这说明数字金融促进了居民消费。

输出：

```text
数字金融发展水平与居民消费呈显著正相关（系数为 0.143，在 1% 水平上显著；城市层面面板数据）。
```

说明（L3）：原文“促进了”是因果表述，当前材料只给出回归相关结果，未见识别策略。若已有工具变量、双重差分等识别设计，请提供后再按其假设写作因果表述。系数、显著性水平和数据层级保持不变。

## 法学：规范效力不能随润色改变

输入：请译成英文：用人单位应当在用工之日起一个月内与劳动者订立书面劳动合同。（合成示例，非现行法条引用）

输出：

```text
The employer shall conclude a written employment contract with the employee within one month from the date on which employment begins.
```

说明：“应当”对应义务性的 shall，不改为 should 或 may；期限和起算点保持不变。若作者引用的是具体法律条文，法律名称、条款号和版本需与原文一致。

## 历史学：阐释不升格为定论

输入：请润色：从这两封信看，他当时大概已经有了离开京城的想法，不过还说不准。

输出：

```text
从这两封书信推断，他当时或已有离京之意，但仍难以确证。
```

说明：改为书面语，保留“推断”“或已”“难以确证”的限定；材料是两封书信，不补写离京原因或其他史料。

## 教育学开题报告：计划不写成成果

输入：帮我润色研究内容：我们会用问卷调查 300 名中学教师，然后分析他们的数字素养跟教学效果有什么关系，预计能发现数字素养高的老师教学效果更好。

输出：

```text
本研究拟对 300 名中学教师开展问卷调查，分析教师数字素养与教学效果之间的关系。
```

说明（L3）：原文“预计能发现……更好”是对结果方向的预设，开题阶段宜写为待检验的研究假设，例如“研究假设：教师数字素养与教学效果呈正相关”；是否采用由作者决定。300 为计划样本量，保持原值，不写成已完成调查。

## 工程：仿真结果不写成工程验证

输入：请润色：我们用有限元仿真算了一下，这个支架的最大应力是 182 MPa，比许用应力 235 MPa 小，所以这个结构是安全的，可以直接用到工程上。

输出：

```text
有限元仿真结果显示，该支架的最大应力为 182 MPa，低于许用应力 235 MPa。
```

说明（L3）：原文“结构是安全的，可以直接用到工程上”超出了一次仿真所能支持的范围。若已完成试验验证或已按相应设计规范校核，请提供依据后再写；否则可写为“在所计算的工况下满足强度要求”，并说明载荷与边界条件。数值与单位保持不变。
