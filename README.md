# antigravity-context-unlock

面向 **Antigravity 桌面端（Linux）** 的零依赖本地上下文预算解锁工具：解除 Google OAuth 原生通道下的 `256K` / `512K` 本地自动压缩限制，将本地预算动态提升至模型声明的物理上界（`maxTokens - maxOutputTokens`，例如 `Gemini 3.8 Flash` / `Gemini 4 Argon` 由 `256,000` 提升至 **`983,040`** tokens），并附双通道（Google OAuth 原生通道与企业网关通道）完整逆向机制与实测报告。

---

## 核心特性

- **动态物理上界解锁，零硬编码常数**：不向二进制写入固定 Token 常数，仅将引擎在 `utils.ClampCheckpointConfigForModelInfo` 中已算出的物理上界 `MaxTokens - MaxOutputTokens` 从“超限才截断”改写为“无条件写入”（**10 字节站点，全文件仅变动 6 个字节**），运行期自动适配各模型家族：
  - `Gemini 3.8 Flash` / `Gemini 4 Argon`（`1,048,576 - 65,536`）：**`983,040`**（UI 显示 `983.0K`）。
  - `Claude Opus 5.5` / `Claude Sonnet 5.5`（`1,000,000 - 128,000`）：**`872,000`**（UI 显示 `872.0K`）。
  - `Gemini 4 Carbon`（`1,048,576 - 262,144`）：**`786,432`**（UI 显示 `786.4K`）。
- **严格故障闭合与可逆备份**：内置纯 Python 标准库实现的 ELF64 与 Go 1.18+ `pclntab` 动态符号解析器，强制校验全文件唯一的 **68 字节上下文指令窗口**落于目标函数体内；写入前核对原版备份与磁盘文件身份，还原时执行单快照内容级配对校验。
- **通道职责清晰，不改前端归档**：
  - **Google OAuth 原生通道**：桌面端无 UI 档位切换器或覆盖环境变量，需应用本工具补丁解除本地两重预算钳位。
  - **企业网关通道（`apiProvider = 31`）**：桌面端原生已绕开 256K 钳位（直接按网关目录的 `maxTokens` 与 `maxOutputTokens` 计算），**无需二进制补丁**。
  - 仅修改 `/opt/Antigravity/resources/bin/language_server`，不触碰 `app.asar`，可与 [`antigravity-uipatch`](https://github.com/MatrixC7/antigravity-uipatch) 无冲突共存。

---

## 版本要求与兼容性

- **当前 `main` 分支适用范围**：`antigravity 2.33.0-1` 及相同指令结构的 Linux x86-64 构建。本仓库按 Antigravity 引擎结构版本通过 Git Tags 归档对应版本（早期 `2.31.0-1` 等旧版请切换至对应历史标签或提交）。
- **实机兼容性判定**：是否可用以本机运行只读 `self-test`（零写入）的结果为准。结构校验通过即可安全修补；若未来上游再次改动目标函数结构，脚本将以退出码 `3` 故障闭合中止，不写入任何字节。
- **适用对象与运行环境**：仅面向 Antigravity 桌面端引擎 `/opt/Antigravity/resources/bin/language_server`（**非**命令行版 `antigravity-cli` / `/usr/bin/agy`）；仅需 Python 3 标准库，零第三方依赖。

---

## 快速开始

> [!IMPORTANT]
> 操作前请**完全退出 Antigravity 桌面端应用**（确认后台无运行中的 `language_server` 进程），且不要在包管理器升级 `antigravity` 的同时修补。若 `/opt/Antigravity/resources/bin/language_server` 归属 `root:root`，执行 `patch` 与 `restore` 须前置 `sudo`。

```bash
git clone https://github.com/MatrixC7/antigravity-context-unlock.git ~/antigravity-context-unlock
cd ~/antigravity-context-unlock

# 1. 只读自检（解析 Go 符号表并校验 68 字节指令窗口，不修改任何文件）
python3 antigravity_context_unlock.py self-test

# 2. 应用补丁（首次自动创建原版备份与 SHA256 侧车；若二进制归当前用户可去掉 sudo）
sudo python3 antigravity_context_unlock.py patch --yes

# 3. 校验补丁状态与备份配对（确认输出 state : PATCHED 与 pairs : yes）
sudo python3 antigravity_context_unlock.py verify
```

确认状态正常后，正常启动 Antigravity 桌面应用即可生效，日常使用无需额外启动参数或环境变量。

---

## 日常升级与卸载还原

系统每次升级 `antigravity` 软件包都会覆盖原厂 `language_server`，升级后执行一行命令即可刷新最新配对备份并重新修补（仅保留最新构建的一份原版备份）：

```bash
# 软件包升级后刷新最新备份并重新修补
sudo python3 ~/antigravity-context-unlock/antigravity_context_unlock.py patch --yes --refresh-backup
```

<details>
<summary><b>可选：配置 Arch Linux / Pacman 升级自动修补 Hook</b></summary>

Pacman Hook 由 `libalpm` 以 `root` 权限直接经 `execv(3)` 调用（不展开 `~` 与 `$HOME`）。请先将脚本安装至 `root:root` 拥有且普通用户不可写的系统目录，再安装仓库模板 [`pacman/99-antigravity-context-unlock.hook`](pacman/99-antigravity-context-unlock.hook)：

```bash
sudo install -D -o root -g root -m 0755 \
  ~/antigravity-context-unlock/antigravity_context_unlock.py \
  /usr/local/share/antigravity-context-unlock/antigravity_context_unlock.py

sudo install -D -o root -g root -m 0644 \
  ~/antigravity-context-unlock/pacman/99-antigravity-context-unlock.hook \
  /etc/pacman.d/hooks/99-antigravity-context-unlock.hook
```
</details>

```bash
# 卸载还原：退出桌面端后，经内容级配对校验原子还原原版 language_server
sudo python3 ~/antigravity-context-unlock/antigravity_context_unlock.py restore --yes
```

---

## 常用命令速查

| 命令 | 用途说明 |
|---|---|
| `python3 antigravity_context_unlock.py self-test [--strict-build]` | 纯只读自检：解析符号表、校验 68 字节窗口并打印模型预算摘要 |
| `sudo python3 antigravity_context_unlock.py patch [--yes] [--refresh-backup]` | 应用补丁（不加 `--yes` 为干跑预演；加 `--refresh-backup` 在升级后替换旧备份） |
| `sudo python3 antigravity_context_unlock.py verify [--strict-build]` | 只读校验当前修补状态（`PRISTINE` / `PATCHED`）与备份配对关系 |
| `sudo python3 antigravity_context_unlock.py restore [--yes]` | 基于单次快照校验配对关系后，原子还原原版 `language_server` |
| `python3 antigravity_context_unlock.py info [--model <子串>]` | 只读打印二进制内嵌的各模型家族默认 `Checkpoint` 预算表 |

配套验证与诊断脚本包括 `tools/inspect_session.py`（SQLite 会话只读检查）、`verify_live.py`（`--standalone` 回环在线验证）、`tools/mitm_capture.py`（双通道脱敏抓包）与 51 项离线单元测试（`python3 -B -m unittest discover -s tests -v`）。全部参数、状态契约与故障排查详见 [《CLI 命令参考、安全机制与支持契约》](docs/cli-and-support-scope.md)。

---

## 文档导航

详细原理、全部命令选项、安全契约与双通道深度取证报告均收纳于 [`docs/`](docs/) 目录：

| 文档 | 内容概要 |
|---|---|
| **[《原理与使用指南》](docs/overview-and-guide.md)** | 面向所有读者的通俗导读：本地压缩触发流程、三种 Token 口径与内部混合计量公式、不同模型家族物理上界、双通道与 `agy` 横向对比及常见误区澄清 |
| **[《CLI 命令参考、安全机制与支持契约》](docs/cli-and-support-scope.md)** | 全部子命令与选项详解、升级同步与 Pacman Hook 安全部署、诊断与验证工具参考、备份状态机、退出码契约与故障排查 |
| **[《二进制补丁与脚本实现详解》](docs/binary-patch-internals.md)** | ELF64 + Go `pclntab` 动态符号解析器、`CheckpointConfig` 构造链路与两重约束、`2.33.0-1` 10 字节补丁与 68 字节窗口反汇编对比、`Strategy == 3` 兼容性及历史 A/B 实测数据 |
| **[《技术报告：Google OAuth 原生通道》](docs/mechanism-native-oauth.md)** | 原生通道六步生命周期、内部混合计量汇编、`recordTrajectoryAnalytics` 遥测、`selectCheckpointExperimentKey` 枚举溯源、逐轮抓包与 5,437 轮历史会话统计 |
| **[《技术报告：企业网关通道》](docs/mechanism-enterprise-gateway.md)** | 企业网关 Tier 1–4 模型发现链路、`apiProvider = 31` 绕开 256K 钳位汇编、三模型 77 行实测对照、单条消息 `192 KB` 截断溯源与证据边界分析 |

---

## 配套项目与致谢

本项目与以下同系列仓库职责正交，可独立或组合使用：

- **[`antigravity-uipatch`](https://github.com/MatrixC7/antigravity-uipatch)**：解锁 Antigravity 桌面端被隐藏的原生工作台界面、`Settings -> Developer` 持久化实验开关及上下文用量与输出速率指示器（不修改 `language_server`）。
- **[`agy-context-unlock`](https://github.com/MatrixC7/agy-context-unlock)**：解除命令行工具 `antigravity-cli`（`/usr/bin/agy`）的 256K 本地上下文压缩限制并恢复 `/model` 与 `settings.json` 持久化闭环。
- **[`agy-switch-cli`](https://github.com/MatrixC7/agy-switch-cli)**：面向 Linux 无头与桌面环境的 `agy` 多账号管理、配额巡检与自动/手动凭据切换工具。

社区线索参考：[google-antigravity/antigravity-cli Issue #1245](https://github.com/google-antigravity/antigravity-cli/issues/1245)、[afengblog：Google Antigravity 256K 上下文窗口限制与无头模式政策变更](https://afengblog.com/blog/antigravity-256k-context-discrepancy.html) 及 [linux.do topic/3117832](https://linux.do/t/topic/3117832)。

在机制梳理、脚本实现、文档撰写与实测验证中，主要工作由以下大语言模型协作完成：**Gemini 3.8 Flash**、**Gemini 4 Argon**、**Gemini 4 Neon**、**DeepSeek V4.1 Flash 1017** 与 **GPT-6.1 Sol**；仓库维护者提供了需求设定、运行环境与实机测试条件。谨致谢意。

---

## 许可证

本项目基于 [MIT License](LICENSE) 发布。
