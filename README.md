<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/logo/revision-compass-dark.svg">
  <img src="assets/logo/revision-compass.svg" alt="Revision Compass：书页、修订线与核对标记" width="120">
</picture>

# Academic Writing Assistant

### 让 AI 帮你改论文，但不改你的数据和结论

适用于各学科的**学术写作 Skill**：论文润色与去 AI 味 · 中英互译 · 章节起草 · 学位论文与基金申请 · 审稿回复 · 投稿材料<br>
一份 Skill，可在 Claude Code、Codex、Grok Build、OpenCode、WorkBuddy、Antigravity、Pi 中使用。

**12** 个学科大类 · **8** 种研究类型 · **7** 个平台 · **67** 组术语对照 · **4** 个本地核查脚本

[![Version](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FLvvUP%2Facademic-writing-assistant%2Fmain%2F.codex-plugin%2Fplugin.json&query=%24.version&label=version&color=2563EB)](CHANGELOG.md)
[![License](https://img.shields.io/github/license/LvvUP/academic-writing-assistant?color=2563EB)](LICENSE)
[![Verify Skill](https://github.com/LvvUP/academic-writing-assistant/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/LvvUP/academic-writing-assistant/actions/workflows/ci.yml)
[![Agent Skills](https://img.shields.io/badge/Agent%20Skills-SKILL.md-111827)](https://agentskills.io)
[![GitHub stars](https://img.shields.io/github/stars/LvvUP/academic-writing-assistant?style=social)](https://github.com/LvvUP/academic-writing-assistant/stargazers)

**中文** · [English](README_EN.md)

[快速安装](#快速安装) · [效果示例](#效果示例) · [保真契约](#核心原则保真契约与自然表达) · [功能一览](#功能一览) · [适用学科](#适用学科) · [支持的平台](#支持的平台) · [升级与迁移](#升级与迁移) · [常见问题](#常见问题)

</div>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/readme/fidelity-contract.zh.dark.svg">
    <img src="assets/readme/fidelity-contract.zh.svg" width="100%" alt="同一段口语化的论文原文，两种改法。没有约束的润色满屏 AI 套话（如“值得注意的是”“奠定了坚实基础”），还删掉了“可能”“部分场景”，把 92.3% 改成 92%，把比较对象从文献 [12] 换成了“现有方法”。使用 Academic Writing Assistant 时，表达平实克制、无机器腔，限定词、数值和引用原样保留，并说明改了什么、还需要作者确认什么。">
  </picture>
</p>

<p align="center"><sub>同一段原文：没有约束的润色满屏 AI 套话，还把限定词删了，92.3% 改成 92%，文献 [12] 换成“现有方法”；使用 Skill 时表达平实克制，这些内容原样保留，并提出一个待确认的问题。</sub></p>

用 AI 改论文，语法和流畅度往往不是问题。真正麻烦的是两种现象：一种是**读起来更专业、却悄悄改变了事实**；另一种是满篇“值得注意的是”“赋能”“奠定了坚实基础”式的模板腔，一眼就能看出机器味。

Academic Writing Assistant 给 AI 一份**保真契约**和一套**自然表达准则**：去掉空洞套话与机械过渡，让文字回到克制、具体的学者写法；同时锁死数值、引用与证据边界，涉及主张强度的修改必须单独列出，由你决定是否采用。你拿到的是一段改好的正文，外加一份说明“改了什么、为什么改、还缺什么依据”的清单。

## 快速安装

把下面这段提示词发给你的 AI Agent，它会完成下载、安装和验证。适用于 **Claude Code、Codex、Grok Build、OpenCode、Antigravity、Pi**；WorkBuddy 请用[下方的专用提示词](#workbuddy)。

```text
请帮我安装（已安装则更新）学术写作 Skill「academic-writing-assistant」，全程只用仓库自带的安装脚本：
1. 判断你是哪个 Agent，确定 --host：Claude Code → claude，Codex → codex，Grok Build → grok-build，OpenCode → opencode，Antigravity → antigravity，Pi → pi。不是这六个就告诉我并停止。
2. 把 https://github.com/LvvUP/academic-writing-assistant（main 分支）git clone --depth 1 到一个临时文件夹，在其中运行（需 Python 3.9+；Windows 可用 py -3 代替 python3）：
   python3 -B scripts/install_skill.py install --host <上面的值> --home-root "$HOME"
3. 如果提示已安装，把 install 换成 update 再运行；如果提示需要 --backup-existing，就按提示改用 update 并加上它再运行（旧副本会移到备份文件夹，不会删除）。遇到其他错误就原样告诉我并停止：不要手动复制或删除文件、不要绕过检查、不要用 sudo。
4. 验证：把上面命令里的 install 换成 verify 再运行一次，应输出 verified 和版本号。
5. 删除临时文件夹，把安装路径、版本、备份位置（如有）和脚本输出的 note 提示告诉我，并说明调用方式、是否需要新开会话。
```

以后想更新，再发送一次同样的话即可。

### WorkBuddy

WorkBuddy 通过「上传技能」导入自备的技能包：先让它准备技能包，再由你上传。

<details>
<summary><strong>发给 WorkBuddy 的专用提示词与上传步骤</strong></summary>

```text
请帮我准备学术写作 Skill「academic-writing-assistant」的技能包，我要通过「上传技能」把它装进 WorkBuddy：
1. 把 https://github.com/LvvUP/academic-writing-assistant（main 分支）git clone --depth 1 到当前工作空间里的一个临时文件夹。
2. 在该文件夹中运行（需 Python 3.9+；Windows 可用 py -3 代替 python3；把 <工作空间> 换成当前工作空间的绝对路径）：
   python3 -B scripts/install_skill.py export --destination "<工作空间>/awa-package/academic-writing-assistant" --archive
   它会生成技能文件夹 awa-package/academic-writing-assistant 和压缩包 awa-package/academic-writing-assistant.zip。如果提示已存在，说明以前导出过：先告诉我，由我决定是否删除旧的 awa-package 文件夹后重试。遇到其他错误就原样告诉我并停止，不要手动拼装文件。
3. 验证：确认压缩包第一层有 SKILL.md，并读出其中 metadata 下的 version。
4. 删除第 1 步的临时文件夹（保留 awa-package），把压缩包和技能文件夹的完整路径、版本号告诉我，并提醒我接下来到「专家·技能·连接器 → 技能 → 添加技能 → 上传技能」选中这个压缩包。
```

然后在 WorkBuddy 中完成导入：

1. 左侧边栏点击 **专家·技能·连接器**，选中 **技能** 页签。
2. 点击 **添加技能 → 上传技能**，拖入或选中 `academic-writing-assistant.zip`（压缩包第一层即 `SKILL.md`；也可以改用同一目录下内容相同的 `academic-writing-assistant` 文件夹）。
3. 列表里已有旧版本时，先在「已安装」中卸载旧版本，再上传新包。

不想运行命令时，也可以直接在 [Releases 页面](https://github.com/LvvUP/academic-writing-assistant/releases) 下载最新版本附带的 `academic-writing-assistant.zip` 后上传。

</details>

<details>
<summary><strong>备选：命令行安装（在终端运行同一脚本）</strong></summary>

需要 Git 和 Python 3.9+：

```sh
git clone --depth 1 https://github.com/LvvUP/academic-writing-assistant.git
cd academic-writing-assistant
python3 -B scripts/install_skill.py install --host claude --home-root "$HOME"
python3 -B scripts/install_skill.py verify --host claude --home-root "$HOME"
```

把 `claude` 换成对应平台的 `--host`：

| 平台 | `--host` | 安装路径 | 确认已加载 |
|---|---|---|---|
| Claude Code | `claude` | `~/.claude/skills/academic-writing-assistant` | 运行 `/skills`、输入 `/`，或 `claude plugin validate ~/.claude/skills` |
| Codex | `codex` | `~/.agents/skills/academic-writing-assistant` | 运行 `/skills`，或输入 `$` 选中 |
| Grok Build | `grok-build` | `~/.agents/skills/academic-writing-assistant` | Agents Window：Customize → Skills 或 `/`；Terminal UI：`/skills` |
| OpenCode | `opencode` | `~/.config/opencode/skills/academic-writing-assistant` | 输入 `@academic-writing-assistant` 确认可加载 |
| Antigravity | `antigravity` | `~/.gemini/config/skills/academic-writing-assistant` | App 输入 `/` 或 Settings → Customizations → Skills；CLI 运行 `/skills` |
| Pi | `pi` | `~/.pi/agent/skills/academic-writing-assistant` | 启动清单可见，或输入 `/skill:academic-writing-assistant` |

为 WorkBuddy 导出技能包：

```sh
python3 -B scripts/install_skill.py export --destination "$HOME/awa-package/academic-writing-assistant" --archive
```

更新时先 `git pull --ff-only`（或重新 clone 一份），再把 `install` 换成 `update`；卸载用 `uninstall`。Windows 可用 `py -3` 代替 `python3`。提示词安装和终端安装调用的是同一个脚本，装出来的副本可以互相更新。Grok Build 云端同步路径与项目级安装见 [安装指南](docs/installation.md)。

</details>

### 确认安装成功

安装脚本的 `verify` 会核对已安装的文件是否完整。要确认 Agent 已加载该 Skill：

| 平台 | 怎么确认 |
|---|---|
| Claude Code | 运行 `/skills` 或输入 `/` 查看列表；v2.1.233+ 也可用 `claude plugin validate ~/.claude/skills` 校验 |
| Codex | 运行 `/skills`，或输入 `$` 后选中 `academic-writing-assistant`（CLI 0.176+ 初始列表默认省略描述，需要时直接用 `$academic-writing-assistant` 显式调用） |
| Grok Build | **Agents Window**：侧栏 **Customize → Skills** 或输入 `/`；**Terminal UI**：运行 `/skills` 查看扩展面板 |
| OpenCode | 在提示词中写 `@academic-writing-assistant`，能加载即已生效 |
| WorkBuddy | 「专家·技能·连接器 → 技能 → 已安装」中可见且开关为开启状态（5.12+ 也可在会话 `+` 菜单查看） |
| Antigravity | App 输入 `/` 或在 **Settings → Projects → [项目] → Customizations → Skills** 查看；CLI 运行 `/skills`；IDE 查看侧栏 **Customizations** |
| Pi | 启动时查看加载清单，或输入 `/skill:academic-writing-assistant` 确认可触发 |

没有出现时按 [安装指南](docs/installation.md#验证安装成功) 重载或重启会话。

### 开始使用

直接用自然语言提出写作任务，Agent 会自动调用；也可以显式指定：

```text
/academic-writing-assistant 请润色下面这段摘要，去掉套话，保留原有数据和限定词。

[粘贴你的文本]
```

不需要额外叮嘱“不要改数据”：保留数值、引用和结论强度，并列出重要改动，是 Skill 的默认规则。

> 显式调用方式：Claude Code、Grok Build Terminal UI、Antigravity 用 `/academic-writing-assistant`；Codex 用 `$academic-writing-assistant`；Grok Build Agents Window 输入 `/` 或 `@` 选择；OpenCode 用 `@academic-writing-assistant`；Pi 用 `/skill:academic-writing-assistant`；WorkBuddy 直接描述任务或输入 `/` 选择。

## 效果示例

> 以下均为合成示例，人物、数据与引用仅用于演示。对照均为示意：“没有约束的润色”或 AI 模板初稿展示常见的失真与机器味，“使用 Academic Writing Assistant”是按 Skill 规则写出的预期输出。

### 文科示例：书信里的一句话和一个推测（历史学）

**原文**

> 我看了他写给弟弟的两封信，里面有一句“近日颇念江南风物”，所以我觉得他当时大概已经有了离开京城的想法，不过还说不准。这也说明他对朝廷的政策非常不满。

**没有约束的润色**

> 在致其弟的两封书信中，他写道“近来颇思江南风物”，可见其因不满朝廷政策而决意离京。

文字典雅了，但引文被改了字（原信是“近日颇念江南风物”）；“大概……还说不准”的推测变成了“决意离京”；对动机的判断也被写成了定论。

**使用 Academic Writing Assistant**

> 他在致其弟的两封书信中有“近日颇念江南风物”之语。据此推断，他当时或已有离京之意，但仍难以确证。

同时给出的说明：

- **语言**：口语改为书面表达，如“大概已经有了离开京城的想法，不过还说不准”改为“或已有离京之意，但仍难以确证”。引文一字未动，推测的语气保留。
- **主张（L3），由你决定**：“这也说明他对朝廷的政策非常不满”没有写入正文。一句思念江南的话，不足以支持他对朝廷政策不满的判断，这需要其他史料。可以直接采用的限定表述：

  > 至于他是否对朝廷政策不满，仅凭这两封书信尚难判断，有待其他史料印证。

### 理工科示例：口语化的实验结果（化学与材料）

**原文**

> 我们把催化剂放在 500 ℃ 下焙烧了 2 小时，然后拿去测了一下，发现它的活性比没焙烧的高了差不多 37%，循环用了 5 次以后活性还有 91.5%（表 3）。所以这个催化剂的稳定性特别好，完全可以直接用到工业生产上。

**没有约束的润色**

> 催化剂经 500 ℃ 焙烧 2 小时后，催化活性显著提高近 40%；循环使用 5 次后，活性保持率仍高达 91.5%（表 3），表现出优异的长期稳定性，具有广阔的工业应用前景。

“差不多 37%”被取整成“近 40%”，还加上了没有检验依据的“显著”；“活性还有 91.5%”被直接当成了“保持率”；5 次循环被说成“长期稳定性”；原文那句没有依据的工业应用，只是换了个更体面的说法。

**使用 Academic Writing Assistant**

> 催化剂经 500 ℃ 焙烧 2 小时后，活性较未焙烧样品提高约 37%；循环使用 5 次后，活性仍为 91.5%（表 3）。

同时给出的说明：

- **语言**：口语改为学术表达，如“拿去测了一下，发现它的活性比没焙烧的高了差不多 37%”改为“活性较未焙烧样品提高约 37%”。温度、时间、两个百分比和表号原样保留，没有取整。
- **待确认**：“高了差不多 37%”是相对提高，还是提高了 37 个百分点？“活性还有 91.5%”是相对于首次循环的保持率吗？确认后可以写得更准确。
- **主张（L3），由你决定**：“稳定性特别好”“可以直接用到工业生产上”超出了 5 次循环的数据，没有写入正文。可以接在正文后面的限定表述：

  > 这表明该催化剂在所考察的 5 次循环内具有一定的循环稳定性；更长周期下的稳定性及工业应用潜力，有待在实际工况下进一步验证。

### 去 AI 味示例：删套话不删限定词（环境科学 / 英文摘要）

**带明显 AI 模板腔的初稿**

> It is worth noting that this study delves into the intricate interplay between urban green space and summer surface temperature across 18 districts. Furthermore, our findings underscore the pivotal role of tree canopy cover, which may partially reduce daytime heat islands (mean ΔT = −1.4 °C). Ultimately, this work paves the way for sustainable urban planning.

**使用 Academic Writing Assistant**

> This study examines how urban green space relates to summer surface temperature across 18 districts. Higher tree canopy cover may partially reduce daytime heat-island intensity (mean ΔT = −1.4 °C).

同时给出的说明：

- **去 AI 味 / 语言**：去掉 `It is worth noting that`、`delves into`、`intricate interplay`、`Furthermore`、`underscore the pivotal role` 等高频套话，改用直白动词和自然衔接。
- **保真边界**：样本范围（`18 districts`）、数值（`mean ΔT = −1.4 °C`）与承重限定词（`may partially`）原样保留，不为了“干脆”而删掉限定词，也不虚构原文没有的数据细节。
- **主张（L3），由你决定**：段尾空洞拔高 `Ultimately, this work paves the way for sustainable urban planning.` 超出 18 个区夏季地表温度观测能直接支持的范围，未写入正文；若确需保留政策含义，需基于作者提供的依据改为限定表述。

更多中英文多学科去 AI 味对照（工程材料、医学、经管社科、历史学及保真反例）见 [examples/de-ai-polishing.md](examples/de-ai-polishing.md)。

### 更多任务与学科

<details>
<summary><strong>论文润色：相关不写成因果（社会科学）</strong></summary>

**原文**

> 我们找了 412 个大学生做问卷，问了他们每天刷短视频刷多久，还有学习投入怎么样。结果发现刷得越久的人学习投入越低（r = −0.29，p < 0.001）。这说明刷短视频会严重影响大学生的学习，学校应该赶紧管一管。

**润色后**

> 本研究以 412 名大学生为对象开展问卷调查，了解其每日短视频使用时长与学习投入情况。结果显示，短视频使用时长与学习投入呈负相关（r = −0.29，p < 0.001）。

**常见的错误改法：** “结果表明，短视频使用显著降低了大学生的学习投入（r = −0.29，p < 0.001），这与已有研究的结论一致 [3]。”相关被写成了因果，还多出一条原文没有的文献。

**重要改动（L3）：** “这说明刷短视频会严重影响大学生的学习”和“学校应该赶紧管一管”没有写入正文：问卷的相关分析支持“相关”，不足以支持“影响”“严重”，以及依赖因果判断的建议。可以采用的限定表述：“这一结果提示二者存在关联；这种关联是否为因果关系、方向如何，有待纵向研究或干预研究检验。”

</details>

<details>
<summary><strong>中译英：“风险较低”不译成“降低了风险”（医学）</strong></summary>

**中文原文**

> 在这项回顾性队列研究中，我们纳入了 2018—2022 年间在本院就诊的 1,236 名 2 型糖尿病患者。与未使用该药物的患者相比，使用该药物的患者心血管事件风险较低（HR = 0.78，95% CI 0.64–0.95），但这一关联在 65 岁及以上患者中不明显。

**英文译文**

> In this retrospective cohort study, we included 1,236 patients with type 2 diabetes who attended our hospital between 2018 and 2022. Compared with non-users, patients who used the drug had a lower risk of cardiovascular events (HR = 0.78, 95% CI 0.64–0.95), although this association was not evident in patients aged 65 years or older.

**常见的错误改法：** *use of the drug reduced the risk of cardiovascular events … and had no effect in patients aged 65 years or older.* 关联被写成了因果，“不明显”被写成了“无效”。

**译法说明：** 原文说的是“风险较低”和“关联不明显”，译文保持同样的主张强度：*had a lower risk*，而不是 *reduced the risk*；*not evident*，而不是 *no effect*。数值、置信区间和年龄界值逐一对应。

</details>

<details>
<summary><strong>中译英：“应当”译为 shall，不弱化为 should（法学）</strong></summary>

**中文原文（合成条文，非现行法律）**

> 用人单位应当在用工之日起一个月内与劳动者订立书面劳动合同；未订立的，不得以此为由拒绝支付劳动报酬。

**英文译文**

> The employer shall conclude a written employment contract with the employee within one month from the date on which employment begins. Where no such contract has been concluded, the employer shall not refuse to pay remuneration on that ground.

**常见的错误改法：** *The employer should conclude a written employment contract … and should not refuse to pay remuneration on that ground.* 义务（shall）和禁止（shall not）都被弱化成了建议（should）。

**译法说明：** “应当”对应义务性的 *shall*，“不得”对应 *shall not*，都不弱化为 *should*；期限、起算点和条件关系保持不变。

</details>

<details>
<summary><strong>论文润色：仿真结果不写成“可以直接用于工程”（工程）</strong></summary>

**原文**

> 我们用有限元仿真算了一下，这个支架的最大应力是 182 MPa，比许用应力 235 MPa 小，所以这个结构是安全的，可以直接用到工程上。

**润色后**

> 有限元仿真结果显示，该支架的最大应力为 182 MPa，低于许用应力 235 MPa。

**常见的错误改法：** “仿真结果证明该结构安全可靠，可直接应用于工程实践。”一次仿真被写成了工程验证。

**待确认：** 235 MPa 是按规范确定的许用应力，还是材料的屈服强度？两种情况下强度校核的结论可能不同。

**重要改动（L3）：** “结构是安全的，可以直接用到工程上”超出了一次仿真所能支持的范围，没有写入正文。若 235 MPa 确为按规范确定的许用应力，可写为“在所计算的工况下满足强度要求”，并说明载荷与边界条件；若为屈服强度，需按规范的安全系数重新校核后再下结论。数值与单位保持不变。

</details>

<details>
<summary><strong>审稿回复：只写作者确认已完成的修改（计算机）</strong></summary>

**审稿意见**

> The accuracy gain may come at the cost of higher inference latency.

**作者材料**

> 我们同意需要量化推理开销。已在同一张 GPU、batch size = 1、相同输入分辨率下测量推理延迟：baseline 为 18 ms/图像，我们的方法为 21 ms/图像；准确率分别为 84.2% 和 86.1%。已将这组结果补入修订稿表 4，并在第 5.2 节补充准确率与延迟的权衡。请写成英文期刊回复。

**回复草稿**

> Thank you for raising this point. We have quantified the accuracy–latency trade-off on the same GPU, with a batch size of 1 and the same input resolution. Our method achieves an accuracy of 86.1% at 21 ms per image, compared with 84.2% at 18 ms per image for the baseline. The gain in accuracy comes with higher latency. We have added these results to Table 4 and a discussion of the trade-off to Section 5.2 of the revised manuscript.

**常见的错误改法：** *We have conducted additional experiments on more devices and will release the code.* 替作者承诺了没有做过、也没有计划的事。

**组织方式：** 直接回应问题，给出可比较的结果，再指向已完成的修改。表号、章节和完成状态均来自作者材料，不替作者承诺新实验。

</details>

更多示例见 [examples/](examples/)，包括 [多学科中英去 AI 味对照](examples/de-ai-polishing.md)、[审稿回复与礼貌反驳](examples/reviewer-response.md)、经济学、临床医学、学位论文与开题报告、基金申请，以及从表格核对主张、术语一致性检查等任务。

## 核心原则：保真契约与自然表达

| 区域 | 包括什么 | 怎么处理 |
|---|---|---|
| **锁定区** | 数值、单位、p 值、引用、公式、法条、直接引语、伦理批号…… | 原样保留；发现疑似错误只标出，不擅自“更正” |
| **承重语言** | 可能、部分、相关、导致、显著、首次、应当…… | 增强或削弱都要有依据，并单独列出 |
| **自由表层** | 语法、拼写、标点、语序、冗余、AI 模板套话 | 直接改进为自然、克制的学者表达 |

所有修改按 **L1 表层 / L2 结构 / L3 主张** 分级：短句纠错直接给结果，较长修订附上重要改动台账；涉及主张的修改，Skill 要求 Agent 单独列出，不静默应用。这份契约针对的是这类改动：

| 你写的 | 不该出现的“润色” | 问题 |
|---|---|---|
| 该方法**可能**在**部分场景**下改善性能 | 该方法显著提升了性能 | 删掉限定，主张被夸大 |
| A 与 B **相关** | A **导致** B | 相关变成因果 |
| 提高了 2.1 **个百分点** | 提高了 2.1% | 百分点被写成百分比，数值的含义变了 |
| （没有引用） | ……（Smith et al., 2021） | 编造参考文献 |
| 我们**拟**开展问卷调查 | 我们开展了问卷调查 | 计划写成成果 |

**自然学术表达（去 AI 味）：** 中英文润色默认避开高频空洞套话（如“值得注意的是”“综上所述”“赋能”“奠定了坚实基础”，以及 `delve into`、`pivotal`、`tapestry`、`paves the way`），打破机械排比和段尾空洞拔高，优先用直白动词和长短交替的句式。去 AI 味不删承重限定词，也不靠虚构细节装“具体”。

**学术诚信：** 按照 Skill 的规则，Agent 不编造参考文献、数据、实验结果或作者行动，缺失信息用 `[请补充……]` 明确占位；也不提供“降低 AI 检测率”或绕过查重的服务。它还会提醒两件需要你自己完成的事：提交前逐条核实参考文献；核对目标期刊、学校或资助机构对使用 AI 工具的现行规定。完整规则见 [SKILL.md](skills/academic-writing-assistant/SKILL.md)。

## 功能一览

| 你正在做什么 | 可以交给它的工作 |
|---|---|
| 修改论文 | 中英文润色与去 AI 味改写、扩写、合并段落、按字数压缩、优化标题与贡献表述 |
| 中英互译 | 中译英、英译中，术语对照与重要译法说明；引用与交叉引用随语义分句锚定 |
| 起草章节 | 依据你提供的材料组织摘要、引言、文献综述、方法、结果、讨论与结论 |
| 学位论文与申请书 | 学位论文各章、中英文摘要对照、开题报告、基金/项目申请书 |
| 回应审稿 | 期刊逐条回复信、会议 rebuttal，同行学者语气校准、修改前后对照与有据礼貌反驳，区分已完成与计划 |
| 准备投稿 | Cover letter、Highlights、AI 使用声明、CRediT 贡献声明 |
| 引用与格式 | 按 GB/T 7714、APA、MLA、Chicago、IEEE、Vancouver 等整理参考文献；严格保护 LaTeX 引用、公式、表格对齐与 Markdown 脚注 |
| 全文自查 | 长文分段状态卡与跨章节四维核对（术语/缩写、数学符号与量纲、核心数值、按功能时态） |

## 适用学科

内置 12 个学科大类的写作提示，未列出的学科按通用流程处理，跟随你的学科惯例与论文结构。

| 领域 | 学科大类 |
|---|---|
| 人文社科 | 人文学科 · 法学 · 经济学与管理学 · 社会科学 · 教育学与心理学 |
| 医学与生命科学 | 医学与公共卫生 · 生命科学与农学 |
| 理学 | 物理、化学与材料 · 数学与统计 · 地球与环境科学 |
| 工程与计算机 | 工程技术 · 计算机与人工智能 |

**研究类型同样被区分对待：** 实验 · 调查与计量 · 定性研究 · 理论证明 · 综述 · 人文与法学阐释 · 案例研究 · 设计研究

内置示例和术语对照表取自多个学科。章节结构检查按这 8 种研究类型区分，不要求人文论文写“实验设置”；Skill 的规则也要求不把访谈主题写成总体比例。

## 支持的平台

| 平台 | 安装方式 | 显式调用 |
|---|---|---|
| Claude Code | 提示词安装到 `~/.claude/skills/` | `/academic-writing-assistant` 或自动调用 |
| Codex | 提示词安装到 `~/.agents/skills/` | `$academic-writing-assistant` 或自动调用 |
| Grok Build | 提示词安装到 `~/.agents/skills/`（同时覆盖 Agents Window 与 Terminal UI） | Agents Window 输入 `/` 或 `@`；Terminal UI 用 `/academic-writing-assistant` |
| OpenCode | 提示词安装到 `~/.config/opencode/skills/` | `@academic-writing-assistant` 或自动加载 |
| WorkBuddy | 导出技能包后通过「上传技能」导入 | 直接描述任务，或输入 `/` 选择 |
| Antigravity | 提示词安装到 `~/.gemini/config/skills/` | `/academic-writing-assistant` 或自动调用 |
| Pi | 提示词安装到 `~/.pi/agent/skills/` | `/skill:academic-writing-assistant` 或自动调用 |

七个平台使用同一份遵循 [Agent Skills 规范](https://agentskills.io/specification) 的 Skill。各平台目录规范、验证细节与多 Agent 共用建议见 [兼容说明](docs/compatibility.md)。

## 本地核查工具（可选）

核心写作不需要 Python。如果 Agent 可以运行 Python，还可以用内置脚本做机械核查：

| 脚本 | 用途 |
|---|---|
| `fidelity_check.py` | 比对修改前后的数值、引用、公式、法条序号等是否被改动 |
| `manuscript_audit.py` | 检查缩写首次定义、缺少统计依据的“显著”、字数/字符限制，以及 `--checks ai_cliches` 轻量中英 AI 套话与机械过渡自检提示 |
| `terminology_checker.py` | 发现同一概念的不同写法，以及发病率/患病率、定金/订金这类不应混用的概念 |
| `structure_checker.py` | 按研究类型提示摘要、方法、结果等章节可能缺少的要素 |

脚本只使用 Python 标准库，在本地运行、不联网。详细参数与覆盖边界见 [脚本说明](docs/scripts.md)。

## 升级与迁移

**0.6.0** 新增 Antigravity 与 Pi 支持；原 Cursor 已归并至 **Grok Build**，`--host grok-build` 默认安装路径调整为 `~/.agents/skills/academic-writing-assistant`（同时兼容 Grok Build Agents Window 与 Terminal UI）。其他平台的安装路径保持不变。

| 你的情况 | 怎么升级或迁移 |
|---|---|
| Claude Code / Codex / OpenCode 老用户 | 再发送一次上方的[安装提示词](#快速安装) |
| 原 Cursor 用户（已迁移至 Grok Build） | 向 Grok Build 发送新版[安装提示词](#快速安装)安装到 `~/.agents/skills/`；如需清理旧的 `~/.cursor/skills/academic-writing-assistant`，可运行 `python3 -B scripts/install_skill.py uninstall --host cursor --home-root "$HOME"`。继续使用旧参数时：`install --host cursor` 会提示迁移并重定向安装到 `grok-build` 路径（绝不自动删除旧副本）；若仅存旧副本而直接运行 `update --host cursor`，脚本会提示先改用 `install --host grok-build` 安装到新路径后再清理旧副本 |
| v0.5.0 的 Grok Build 老用户（旧副本在 `~/.grok/skills/`） | 发送新版[安装提示词](#快速安装)将 0.6.0 装入 `~/.agents/skills/`；脚本会提示旧 `~/.grok/skills/` 副本的位置与清理命令但不自动删除。确认新副本生效后，运行 `python3 -B scripts/install_skill.py uninstall --destination "$HOME/.grok/skills/academic-writing-assistant"` 清理旧副本（请勿此时使用 `uninstall --host grok-build`，以免卸载新副本） |
| 手动复制或用其他工具装的旧版本 | 同样发送安装提示词；旧副本会被整体移到备份文件夹（不删除），再装入新版本 |
| WorkBuddy | 重新导出技能包（或从 Releases 下载 0.6.0 压缩包），在「已安装」中卸载旧版本后上传 |

各版本的变化见 [更新记录](CHANGELOG.md)，更多升级与迁移细则见 [安装指南](docs/installation.md#升级与迁移)。

## 常见问题

<details>
<summary><strong>会改动我的数据或结论吗？</strong></summary>

Skill 要求 Agent 不静默改动：数值、引用、公式属于锁定区，涉及结论强度的修改要在台账中列出并说明理由；发现正文与表格数值不一致时，指出冲突，而不是自行选一个。Agent 能运行 Python 时，还可以用 `fidelity_check.py` 机械比对修改前后的数值、引用和公式。

</details>

<details>
<summary><strong>能帮我降低 AI 检测率或查重率吗？</strong></summary>

不针对检测分数优化，也不承诺任何分数变化。内置的去 AI 味规则和 `manuscript_audit.py --checks ai_cliches` 仅用于消除空泛套话、机械排比和冗余表达，让文字更具体、更像同行学者写法，不作为检测分数或质量判定。

</details>

<details>
<summary><strong>我的稿件安全吗？</strong></summary>

本项目的脚本在本地运行、不联网、不收集数据。但你所用的 AI Agent 或云端模型会接收你提供的文本，请按平台和所在机构的数据政策决定提交哪些材料。

</details>

<details>
<summary><strong>没有提供参考文献，能写文献综述吗？</strong></summary>

Agent 有检索能力时，可以实际检索并注明读到了什么；没有检索能力时，给出结构、检索词和明确的引用占位，而不是凭记忆编造文献。无论哪种情况，提交前都需要你自己逐条核实。

</details>

<details>
<summary><strong>用它改论文，需要声明使用了 AI 吗？</strong></summary>

取决于目标期刊、学校或资助机构的现行规定，各处要求不同。它会提醒你核对，并可以按你确认的实际使用情况起草声明，但不替你判断是否合规。

</details>

更多问题见 [FAQ](docs/faq.md)。

## 参与贡献

欢迎补充学科写作惯例、术语对照和合成示例，也欢迎修复脚本问题。请先阅读 [贡献指南](CONTRIBUTING.md)，后续计划见 [路线图](ROADMAP.md)，版本变化见 [更新记录](CHANGELOG.md)。

如果这个 Skill 对你的论文写作有帮助，欢迎点一个 ⭐ **Star**，让更多科研作者发现它。

## 许可

本项目采用 **AGPL-3.0-only** 许可，见 [LICENSE](LICENSE) 与 [许可说明](docs/licensing.md)。
