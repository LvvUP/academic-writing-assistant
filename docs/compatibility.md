# 兼容说明 / Compatibility

本项目遵循开放的 [Agent Skills 规范](https://agentskills.io/specification)：一个包含 `SKILL.md` 的文件夹，外加按需读取的 `references/`、`scripts/` 和 `assets/`。七个正式支持的平台共用同一份 Skill，无需为不同平台维护不同版本。

`SKILL.md` 的 frontmatter 仅使用开放规范定义的 4 个字段：`name`（与文件夹同名）、`description`（不超过 1024 字符）、`license` 和 `metadata`，兼容七个平台的本地加载以及云端上传校验。

## 支持的平台

### 安装到 Skills 目录的 Agent

安装脚本把 Skill 放到下表的**用户级目录**，在该平台的所有项目中可用；用 `--destination` 放到**项目级目录**则只在该项目中生效。Windows 下 `~` 指 `%USERPROFILE%`。

| 平台 | `--host` | 用户级主目录 | 项目级目录 | 还会读取的用户级目录 | 调用方式 |
|---|---|---|---|---|---|
| [Claude Code](https://code.claude.com/docs/en/skills) | `claude` | `~/.claude/skills/` | `.claude/skills/` | — | `/academic-writing-assistant` 或自动调用 |
| [Codex](https://learn.chatgpt.com/docs/build-skills) | `codex` | `~/.agents/skills/` | `.agents/skills/` | 见下方说明 | `$academic-writing-assistant`、`/skills` 或自动调用 |
| [Grok Build](https://docs.grok.com/build/agents-window/skills) | `grok-build` | `~/.agents/skills/` | Agents Window：`.agents/skills/`、`.cursor/skills/`；Terminal UI：`.grok/skills/` | Agents Window：`~/.cursor/skills/`、`~/.claude/skills/`、`~/.codex/skills/`；Terminal UI：`~/.grok/skills/`、`~/.cursor/skills/`、`~/.claude/skills/` | Agents Window：输入 `/` 或 `@`，或自动调用；Terminal UI：`/academic-writing-assistant` 或自动调用 |
| [OpenCode](https://opencode.ai/docs/skills) | `opencode` | `~/.config/opencode/skills/` | `.opencode/skills/` | `~/.agents/skills/`、`~/.claude/skills/` | 自动加载，或在提示词中写 `@academic-writing-assistant` |
| [Antigravity](https://antigravity.google/docs/skills) | `antigravity` | `~/.gemini/config/skills/` | `.agents/skills/` | `~/.agents/skills/`、`~/.gemini/antigravity/skills/`（IDE 旧路径）；CLI 另读 `~/.gemini/antigravity-cli/skills/`、`~/.gemini/skills/` | `/academic-writing-assistant` 或自动调用 |
| [Pi](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/skills.md) | `pi` | `~/.pi/agent/skills/` | `.pi/skills/`、`.agents/skills/` | `~/.agents/skills/` | `/skill:academic-writing-assistant` 或自动调用 |

### 通过上传技能包安装的平台

| 平台 | 安装方式 | 调用方式 |
|---|---|---|
| [WorkBuddy](https://www.codebuddy.cn/docs/workbuddy/From-Beginner-to-Expert-Guide/Function-Description/Skills-Market) | 用 `export --archive` 导出技能包，在「专家·技能·连接器 → 技能 → 添加技能 → 上传技能」中导入 | 在对话中直接提出写作任务；输入 `/` 唤起技能列表 |

### 各平台规范要点（核对日期：2026 年 12 月 22 日）

- **Claude Code：** 支持实时热监听，新建 `~/.claude/skills/` 目录时可运行 `/reload-skills`；验证可运行 `/skills` 或 `claude plugin validate ~/.claude/skills`（v2.1.233+）。仅保留开放规范 frontmatter 字段，确保同时兼容 claude.ai、Cowork 与 Skills API。参考：[Claude Code Skills](https://code.claude.com/docs/en/skills)。
- **Codex：** 用户级目录为 `~/.agents/skills/`。Codex CLI 0.176.0 及以后版本在初始列表默认省略 `description`（`omit_skill_descriptions = true`），优先依据名称匹配；当任务描述未直接命中名称时，可用 `$academic-writing-assistant` 显式调用，或在 `~/.codex/config.toml` 的 `[features]` 中设置 `omit_skill_descriptions = false`。旧版 `~/.codex/skills/` 已不在现行文档中，安装脚本不写入该目录，但会检测并提示其中的同名副本。参考：[Codex Build Skills](https://learn.chatgpt.com/docs/build-skills)。
- **Grok Build（含原 Cursor 合并）：** Grok Build 包含 **Agents Window**（原 Cursor 桌面端）与 **Terminal UI**（`grok` CLI）。Agents Window 读取 `~/.agents/skills/` 与 `~/.cursor/skills/`（不读 `~/.grok/skills/`），Terminal UI 读取 `~/.grok/skills/` 与 `~/.agents/skills/`（且 `[compat.cursor]`、`[compat.claude]` 默认为 `true`）。`~/.agents/skills/` 是唯一双端共读的用户级目录，因此 `--host grok-build` 默认装入此处。如需在 Agents Window 中使用 **Settings → Agents → Sync Skills for Cloud Agents**，请用 `--destination "$HOME/.cursor/skills/academic-writing-assistant"` 安装。原 `--host cursor` 保留为弃用兼容别名，详见 [升级与迁移](installation.md#从原-cursor-或-v050-grok-build-迁移)。参考：[Agents Window Skills](https://docs.grok.com/build/agents-window/skills)、[Terminal UI Skills](https://docs.grok.com/build/features/skills-plugins-marketplaces)、[自定义路径](https://docs.grok.com/build/agents-window/customize-cursor)、[设置参考](https://docs.grok.com/build/settings/reference)。
- **OpenCode：** Skill ID 由目录名决定（保持 `academic-writing-assistant`），支持通过 `opencode.jsonc` 中的 `permissions` 管控加载权限。参考：[OpenCode Skills](https://opencode.ai/docs/skills)。
- **WorkBuddy：** 自备技能包通过「添加技能 → 上传技能」导入，由客户端托管并在导入时执行安全扫描；技能描述取自 `SKILL.md` 的 frontmatter，对话中输入 `/` 可唤起技能列表；5.12.0 起亦可在会话 `+` 菜单统一查看与切换开关。默认权限以工作空间为边界，因此安装提示词将技能包导出到当前工作空间，压缩包把 `SKILL.md` 放在第一层并附带同名文件夹。参考：[技能市场与上传](https://www.codebuddy.cn/docs/workbuddy/From-Beginner-to-Expert-Guide/Function-Description/Skills-Market)、[更新日志](https://www.codebuddy.cn/docs/workbuddy/Changelog)、[权限模式](https://www.codebuddy.cn/docs/workbuddy/From-Beginner-to-Expert-Guide/Function-Description/Permission-Modes)。
- **Antigravity：** `~/.gemini/config/skills/` 是 App、CLI 与 IDE 统一的用户级主路径（优先级高于 `~/.agents/skills/`）。`skills/` 仅扫描一层，`<skill-name>/SKILL.md` 必须直接位于其下；每轮对话前自动重读，CLI 可用 `/skills reload` 刷新斜杠命令列表。参考：[Antigravity Skills](https://antigravity.google/docs/skills)、[发现规则](https://antigravity.google/docs/customization-discovery)。
- **Pi：** 原生主路径为 `~/.pi/agent/skills/`（可由 `PI_CODING_AGENT_DIR` 或 `--agent-dir` 覆盖），同时兼容 `~/.agents/skills/`。显式调用需带 `/skill:` 前缀（`/skill:academic-writing-assistant`），热重载命令为 `/reload`。参考：[Pi 官网](https://pi.dev)、[Pi Skills 文档](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/skills.md)、[配置文档](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/configuration.md)。
- **通用约束：** 文件夹名必须保持为 `academic-writing-assistant`，与 `SKILL.md` 中的 `name` 一致。其他支持 Agent Skills 规范的工具，可用 `--destination` 安装到对应的 Skills 目录。逐个平台的加载确认步骤见 [安装指南](installation.md#验证安装成功)。

## 避免重复安装

多个平台会共同读取 `~/.agents/skills/` 或 `~/.claude/skills/`。如果为多个 Agent 分别安装，同一平台可能看到两份同名 Skill。安装脚本会在输出的 `note` 中列出其他目录里的同名副本，但不会自动修改它们。

多工具共用建议：

- **同时使用 Codex、Grok Build、OpenCode、Antigravity、Pi 中的任意几个：** 这 5 个平台都读取 `~/.agents/skills/`。只需用 `--host codex` 或 `--host grok-build` 安装**一份**到 `~/.agents/skills/academic-writing-assistant`，即可在全部 5 个平台中生效，更新也只需一次。
- **同时使用 Claude Code 与 Grok Build / OpenCode：** Claude Code 只读 `~/.claude/skills/`，而 Grok Build 与 OpenCode 也会读取它；若只使用这几个平台，装 `--host claude` 一份即可。
- **同时使用 Claude Code 与 Codex / Antigravity / Pi：** 需要两份——一份 `--host claude`（`~/.claude/skills/`），一份 `--host codex`（`~/.agents/skills/`）。更新时对两个 `--host` 分别运行 `update`，保持版本一致。
- 不要把旧版本改名后留在 Skills 目录里；`update --backup-existing` 会把旧副本移到 Skills 目录之外。
- WorkBuddy 的技能由客户端独立托管，与上述本地目录互不影响。

## 能力差异

Skill 的核心是文字指令，任何能加载 `SKILL.md` 的 Agent 都能完成写作任务。其他能力取决于 Agent 本身：

| Agent 提供的能力 | 可以做的事 | 没有该能力时 |
|---|---|---|
| 读取文件 | 按需读取 `references/` 中的详细规则、术语表和你的稿件 | 使用已加载的核心规则，并说明哪些资料未读取 |
| 运行 Python | 用 `scripts/` 中的脚本做数值、引用、术语和表达套话的机械核查 | 继续文本层面核查，说明机械检查未执行 |
| 联网检索、解析文档 | 查证文献与投稿政策，读取 PDF、Word 等格式 | 给出检索方向与明确占位，不凭记忆编造来源 |

没有原生 Skills 功能的聊天工具，也可以手动上传或粘贴 `SKILL.md` 及当前任务需要的参考文件来使用。

## Python 与操作系统

核心写作不需要 Python。可选的核查脚本和安装工具只使用 Python 标准库，需要 **Python 3.9 或更新版本**（推荐 3.12），支持 macOS、Linux 和 Windows；持续集成在这三个系统上运行测试。

脚本在本地运行、不联网。本地脚本不联网并不代表云端模型不会接收你的稿件，请按所用平台和机构的数据政策选择提交的材料。

## Codex 插件包装

仓库保留了可选的 `.codex-plugin/plugin.json`，供需要插件形式的 Codex 环境使用。直接安装 Skill 文件夹不依赖它。
