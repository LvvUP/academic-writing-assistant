# 安装、验证、升级与卸载

支持 **Claude Code、Codex、Grok Build、OpenCode、WorkBuddy、Antigravity、Pi** 共 7 个平台。所有平台共用同一份 Skill，均由仓库自带的 `scripts/install_skill.py` 准备文件：

- **Claude Code、Codex、Grok Build、OpenCode、Antigravity、Pi**：脚本将 Skill 安装到对应 Agent 的 Skills 目录。
- **WorkBuddy**：脚本导出技能包，在 WorkBuddy 的「上传技能」中导入。

你可以让 AI Agent 替你运行脚本，也可以自己在终端运行，结果完全一致。脚本需要 Python 3.9 或更新版本，只使用标准库，不联网。各平台目录规范与多工具共用建议见 [兼容说明](compatibility.md)。

## 让 Agent 替你安装（推荐）

### Claude Code、Codex、Grok Build、OpenCode、Antigravity、Pi

把下面这段提示词发给你的 Agent：

```text
请帮我安装（已安装则更新）学术写作 Skill「academic-writing-assistant」，全程只用仓库自带的安装脚本：
1. 判断你是哪个 Agent，确定 --host：Claude Code → claude，Codex → codex，Grok Build → grok-build，OpenCode → opencode，Antigravity → antigravity，Pi → pi。不是这六个就告诉我并停止。
2. 把 https://github.com/LvvUP/academic-writing-assistant（main 分支）git clone --depth 1 到一个临时文件夹，在其中运行（需 Python 3.9+；Windows 可用 py -3 代替 python3）：
   python3 -B scripts/install_skill.py install --host <上面的值> --home-root "$HOME"
3. 如果提示已安装，把 install 换成 update 再运行；如果提示需要 --backup-existing，就按提示改用 update 并加上它再运行（旧副本会移到备份文件夹，不会删除）。遇到其他错误就原样告诉我并停止：不要手动复制或删除文件、不要绕过检查、不要用 sudo。
4. 验证：把上面命令里的 install 换成 verify 再运行一次，应输出 verified 和版本号。
5. 删除临时文件夹，把安装路径、版本、备份位置（如有）和脚本输出的 note 提示告诉我，并说明调用方式、是否需要新开会话。
```

### WorkBuddy

WorkBuddy 通过客户端界面导入自备技能包：先让它准备技能包，再由你上传。把下面这段提示词发给 WorkBuddy：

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

不想运行命令时，也可以直接在 [Releases 页面](https://github.com/LvvUP/academic-writing-assistant/releases) 下载最新版本附带的 `academic-writing-assistant.zip` 上传。

## 自己在终端运行

```sh
git clone --depth 1 https://github.com/LvvUP/academic-writing-assistant.git
cd academic-writing-assistant
python3 -B scripts/install_skill.py install --host claude --home-root "$HOME"
python3 -B scripts/install_skill.py verify --host claude --home-root "$HOME"
```

| 平台 | `--host` | 安装位置（相对于 `--home-root`） |
|---|---|---|
| Claude Code | `claude` | `.claude/skills/academic-writing-assistant` |
| Codex | `codex` | `.agents/skills/academic-writing-assistant` |
| Grok Build | `grok-build` | `.agents/skills/academic-writing-assistant`（同时兼容 Agents Window 与 Terminal UI） |
| OpenCode | `opencode` | `.config/opencode/skills/academic-writing-assistant` |
| Antigravity | `antigravity` | `.gemini/config/skills/academic-writing-assistant` |
| Pi | `pi` | `.pi/agent/skills/academic-writing-assistant` |

为 WorkBuddy 导出技能包（`--destination` 的最后一级必须是 `academic-writing-assistant`）：

```sh
python3 -B scripts/install_skill.py export \
  --destination "$HOME/awa-package/academic-writing-assistant" --archive
```

更新与卸载使用相同的参数：

```sh
git pull --ff-only    # 或重新 clone 一份
python3 -B scripts/install_skill.py update --host claude --home-root "$HOME"
python3 -B scripts/install_skill.py uninstall --host claude --home-root "$HOME"
```

Windows 可用 `py -3` 或 `python` 代替 `python3`。PowerShell 中 `"$HOME"` 可直接使用；cmd 中请写 `"%USERPROFILE%"`。加 `--json` 可得到结构化结果。

成功时脚本会输出安装路径和版本，更新时显示 `旧版本 -> 新版本`。

### 安装到项目目录或指定路径

只想在某个项目中使用时，用 `--destination` 指定完整路径（末尾必须是 `academic-writing-assistant`）：

```sh
python3 -B scripts/install_skill.py install \
  --destination "/path/to/project/.claude/skills/academic-writing-assistant"
```

**Grok Build 云端同步：** 如果在 Grok Build Agents Window 中启用了 **Settings → Agents → Sync Skills for Cloud Agents**，云端同步仅扫描 `~/.cursor/skills/`，可改用 `--destination` 安装到该目录：

```sh
python3 -B scripts/install_skill.py install \
  --destination "$HOME/.cursor/skills/academic-writing-assistant"
```

`update`、`verify`、`uninstall` 使用同一个 `--destination`。各平台的项目级目录见 [兼容说明](compatibility.md)。

## 验证安装成功

**第一步：检查文件。** `verify` 是只读操作，逐个核对已安装文件与安装记录是否一致：

```sh
python3 -B scripts/install_skill.py verify --host claude --home-root "$HOME"
```

输出 `verified: <路径> (version 0.6.0, …)` 表示副本完整且未被改动；否则以 `Not verified:` 开头说明原因，退出码为 1。

**第二步：确认 Agent 已加载。**

| 平台 | 怎么确认 | 没有出现时 |
|---|---|---|
| Claude Code | 运行 `/skills` 或输入 `/` 查看列表；v2.1.233+ 也可运行 `claude plugin validate ~/.claude/skills` 校验 | 支持实时热监听；`~/.claude/skills/` 为新建目录时运行 `/reload-skills` |
| Codex | 运行 `/skills`，或输入 `$` 选中 `academic-writing-assistant`（ChatGPT 桌面端用 `@` 或侧栏 **Skills**） | 重启 Codex。注意 Codex CLI 0.176+ 初始列表默认省略描述，任务未命中名称时可直接用 `$academic-writing-assistant` 显式调用 |
| Grok Build | **Agents Window**：打开侧栏 **Customize → Skills** 或输入 `/`；**Terminal UI**：运行 `/skills` 打开扩展面板 | 新开会话或重启客户端 |
| OpenCode | 在提示词中写 `@academic-writing-assistant`，能加载即已生效 | 新开会话 |
| WorkBuddy | 「专家·技能·连接器 → 技能 → 已安装」中有 `academic-writing-assistant` 且开关为开启状态；对话框输入 `/` 可唤起列表（5.12+ 也可在会话 `+` 菜单查看） | 新开对话；在「已安装」中确认技能开关未被关闭 |
| Antigravity | App 输入 `/` 或在 **Settings → Projects → [项目] → Customizations → Skills**（及 **Plugins → Installed**）查看；CLI 运行 `/skills`；IDE 查看侧栏 **Customizations** | 每轮前自动重读；CLI 刷新斜杠命令列表可运行 `/skills reload` |
| Pi | 启动时查看加载诊断清单，或输入 `/skill:academic-writing-assistant`（注意 `/skill:` 前缀） | 运行 `/reload` 热重载 |

也可以直接试一句：“请润色这句话并说明重要改动：该方法可能在部分场景下改善性能。” 正常时，“可能”和“部分”会被保留。

## 升级与迁移

**0.6.0** 新增 Antigravity 和 Pi 支持；原 Cursor 已归并至 **Grok Build**，`--host grok-build` 的默认安装目录调整为 `~/.agents/skills/academic-writing-assistant`（同时兼容 Agents Window 与 Terminal UI）。其他平台的安装路径保持不变。

| 你的情况 | 怎么升级 |
|---|---|
| 用安装提示词或安装脚本装的（Claude Code / Codex / OpenCode） | 再发送一次上方的安装提示词；或在新下载的仓库里运行 `update` |
| 原 Cursor 用户或 v0.5.0 Grok Build 用户 | 见下方 [从原 Cursor 或 v0.5.0 Grok Build 迁移](#从原-cursor-或-v050-grok-build-迁移) |
| 手动复制、用 `npx skills` 等其他工具装的，或改过里面的文件 | 同样发送安装提示词。脚本会说明原因并要求加 `--backup-existing`：旧副本整体移到备份文件夹（不删除），再安装新副本 |
| WorkBuddy | 重新导出技能包（或从 Releases 下载 0.6.0 压缩包），在「已安装」中卸载旧版本后上传 |
| 同时为多个 Agent 安装了多份 | 对每个 `--host` 分别 `update`，保持版本一致 |

升级后可以用 `verify` 确认版本号。

### 从原 Cursor 或 v0.5.0 Grok Build 迁移

- **原 Cursor 用户（曾装在 `~/.cursor/skills/academic-writing-assistant`）：**
  1. 向 Grok Build 发送新版安装提示词，或在终端运行 `python3 -B scripts/install_skill.py install --host grok-build --home-root "$HOME"`，将 0.6.0 安装到双端共读目录 `~/.agents/skills/academic-writing-assistant`。
  2. 验证生效后，如需清理旧副本，运行：
     ```sh
     python3 -B scripts/install_skill.py uninstall --host cursor --home-root "$HOME"
     ```
  3. 兼容性说明：`--host cursor` 保留为弃用别名。运行 `install --host cursor` 时，脚本会打印迁移提示并重定向安装到 `grok-build` 路径（`~/.agents/skills/academic-writing-assistant`），若检测到旧 `~/.cursor/skills/` 副本会提醒清理命令，**绝不自动删除旧副本**；若仅存在旧副本且新路径尚未安装时运行 `update --host cursor`，脚本会提示先改用 `install --host grok-build` 安装到新路径，再按提示清理旧副本（当新路径已存在副本时，`update --host cursor` 会重定向更新新路径）；运行 `verify` 或 `uninstall --host cursor` 会优先核验或清理旧 `~/.cursor/skills/` 副本。

- **v0.5.0 Grok Build 老用户（曾装在 `~/.grok/skills/academic-writing-assistant`）：**
  1. 发送新版安装提示词或运行 `python3 -B scripts/install_skill.py install --host grok-build --home-root "$HOME"`，在 `~/.agents/skills/` 装入 0.6.0。
  2. 脚本会提示旧 `~/.grok/skills/` 副本的位置与清理命令，但不会自动删除它；确认新副本正常工作后，运行以下命令清理旧副本以避免重复加载（请勿在已装入新副本后运行 `uninstall --host grok-build`，否则会卸载 `~/.agents/skills/` 中的新副本）：
     ```sh
     python3 -B scripts/install_skill.py uninstall --destination "$HOME/.grok/skills/academic-writing-assistant"
     ```
  3. 如果尚未装入 `~/.agents/skills/`，直接运行 `verify` 或 `uninstall --host grok-build` 仍会自动兼容旧 `~/.grok/skills/` 副本并给出迁移提示。

## 已有旧副本：`--backup-existing`

如果目标位置已有一份不是由本脚本安装的副本（例如以前手动复制、用 `npx skills` 等其他工具安装），或者副本里的文件被修改过、多了 `__pycache__` 等文件，`install` 和 `update` 都会拒绝并说明原因，不会改动任何文件。

确认要换成新版本时运行：

```sh
python3 -B scripts/install_skill.py update --host claude --home-root "$HOME" --backup-existing
```

脚本会把整个旧文件夹**移到**备份位置（不删除、不合并），再安装一份由脚本管理的新副本。备份位于 Skills 目录之外，例如 `~/.claude/.academic-writing-assistant-backups/<时间>/academic-writing-assistant`，所以 Agent 不会把它当成第二份 Skill。确认不再需要后，你可以自行删除备份。安装失败时，旧副本会被放回原处。

## 输出中的 note：其他位置的同名副本

多个平台会共同读取 `~/.agents/skills/`（Codex、Grok Build、OpenCode、Antigravity、Pi），OpenCode 与 Grok Build 也会读取 `~/.claude/skills/`。安装或更新后，如果其他被读取的目录里还有本 Skill 的副本，脚本会列出来并说明哪些平台可能看到两份：

```text
note: another copy exists at ~/.agents/skills/academic-writing-assistant (keep it current with update --host codex); Grok Build, OpenCode may list the Skill twice.
```

脚本不会动这些副本。同时使用多个 Agent 时，可参考 [避免重复安装](compatibility.md#避免重复安装) 决定保留哪几份；保留多份时，用对应的 `--host` 分别更新。

## 安全保护

- 只复制 [包清单](../skills/academic-writing-assistant/package-manifest.json) 列出的文件，不包含测试、文档或缓存；导出的压缩包同样只含这些文件。
- 目标已存在时 `install` 拒绝操作；`update` 和 `uninstall` 会先逐一核对安装记录中的文件哈希，你修改或新增的文件会让操作停止。
- `--backup-existing` 只移动旧副本，从不删除；`export` 不覆盖已存在的文件夹或压缩包；`verify` 不写入任何文件。
- Skills 目录和安装包内部的符号链接、Windows 目录联接、硬链接和 `..` 路径都会被拒绝。仓库所在位置和 `--home-root` 本身会先解析为真实路径，因此从 macOS 的 `/tmp` 等系统链接位置运行也没有问题。
- 不需要 `sudo`，不修改 Agent 的设置。

## 常见问题

- **Agent 里看不到这个 Skill：** 先运行 `verify`，再按 [验证安装成功](#验证安装成功) 中的表格处理。
- **提示 `Already installed ... by this tool`：** 已经安装过，把 `install` 换成 `update`。
- **提示需要 `--backup-existing`：** 见上文 [已有旧副本](#已有旧副本--backup-existing)。
- **提示 `Symlink or reparse-point path refused`：** Skills 目录或 `--destination` 路径中有符号链接（例如把 `~/.agents/skills` 链接到别处）。脚本出于安全考虑不会写入，请改用真实目录，或用 `--destination` 指定链接指向的真实路径。
- **提示 `Archive already exists`：** 导出位置已有同名压缩包。换一个目录，或确认不再需要后自行删除旧的导出结果。
- **使用的 Agent 不在这七个之中：** 目前正式支持这七个平台。其他支持 Agent Skills 规范的工具，可以用 `--destination` 安装到对应的 Skills 目录。
- **没有 Python：** 安装脚本需要 Python 3.9+。WorkBuddy 用户可以直接下载 Releases 中的压缩包。安装后的写作功能本身不依赖 Python，只有可选的机械核查脚本需要它。

脚本退出码：`0` 成功；`1` 拒绝操作、验证未通过或文件系统错误（错误信息说明原因，已有文件不会被删除）；`2` 参数用法错误。

## English quick start

All seven supported platforms use the bundled `scripts/install_skill.py`, run either by your agent (paste the prompt from [README_EN.md](../README_EN.md#install)) or by you:

```sh
python3 -B scripts/install_skill.py install --host claude --home-root "$HOME"
python3 -B scripts/install_skill.py verify --host claude --home-root "$HOME"
```

`--host` is one of `claude`, `codex`, `grok-build`, `opencode`, `antigravity` or `pi`. Use `update` / `uninstall` with the same options. `--host grok-build` installs into `~/.agents/skills/academic-writing-assistant` so both Grok Build Agents Window and Terminal UI load it; if you need Agents Window's **Sync Skills for Cloud Agents**, install with `--destination "$HOME/.cursor/skills/academic-writing-assistant"`. `--host cursor` remains as a deprecated alias: `install --host cursor` redirects to `grok-build` (and if only the legacy copy exists, `update --host cursor` prompts you to run `install --host grok-build` first), while `verify`/`uninstall --host cursor` manages an existing `~/.cursor/skills/academic-writing-assistant` copy.

The installer copies only the files in the package manifest and verifies hashes before updating or removing. A copy it did not install (or one that was modified) is never overwritten; `update --backup-existing` moves it to a backup folder outside the skills directory and installs a managed copy. `verify` is read-only and confirms that every installed file matches the installation record.

For WorkBuddy, export a Skill package and upload it in the client under **专家·技能·连接器 → 技能 → 添加技能 → 上传技能** (Skills → Add skill → Upload skill; these English labels translate the Chinese UI):

```sh
python3 -B scripts/install_skill.py export \
  --destination "$HOME/awa-package/academic-writing-assistant" --archive
```

The command writes the Skill folder and `academic-writing-assistant.zip` with `SKILL.md` at the top level.
