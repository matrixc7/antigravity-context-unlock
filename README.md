# antigravity-context-unlock

面向 Linux x86-64 版 **Antigravity 桌面端**（`/opt/Antigravity/resources/bin/language_server`）的零依赖本地上下文预算解锁工具。

- 解除 Google OAuth 原生通道的 `256K` / `512K` 本地自动压缩限制，按模型物理上界（`maxTokens - maxOutputTokens`）动态解锁，不硬编码固定常数。
- 企业网关通道原生已绕开 `256K` 钳位，无需打补丁；仅修改 `language_server`，不触碰 `app.asar`，可与 [`antigravity-uipatch`](https://github.com/MatrixC7/antigravity-uipatch) 共存。
- 仅依赖 Python 3 标准库，通过 Go 符号表定位并校验唯一指令窗口，支持原子备份、内容级配对校验与安全还原。

---

## 快速开始

> [!IMPORTANT]
> 操作前请**完全退出 Antigravity 桌面端**（确认后台无运行中的 `language_server` 进程），且不要在包管理器升级 `antigravity` 的同时修补。若目标文件归属 `root:root`，执行 `patch`、`verify` 与 `restore` 须前置 `sudo`。

```bash
git clone https://github.com/MatrixC7/antigravity-context-unlock.git ~/antigravity-context-unlock
cd ~/antigravity-context-unlock

# 1. 只读自检（解析 Go 符号表并校验指令窗口，不修改任何文件）
python3 antigravity_context_unlock.py self-test

# 2. 应用补丁（首次自动创建原版备份与 SHA256 侧车）
sudo python3 antigravity_context_unlock.py patch --yes

# 3. 校验修补状态与备份配对（确认 state : PATCHED 与 pairs : yes）
sudo python3 antigravity_context_unlock.py verify
```

确认校验通过后，正常启动 Antigravity 桌面端即可生效，日常使用无需额外参数或环境变量。

---

## 日常升级、还原与命令速查

软件包升级 `antigravity` 后会覆盖原厂 `language_server`，执行一次刷新备份并重新修补即可：

```bash
# 升级后刷新最新备份并重新修补
sudo python3 ~/antigravity-context-unlock/antigravity_context_unlock.py patch --yes --refresh-backup

# 卸载还原为原版 language_server（需先退出桌面端）
sudo python3 ~/antigravity-context-unlock/antigravity_context_unlock.py restore --yes
```

<details>
<summary><b>可选：配置 Arch Linux / Pacman 升级自动修补 Hook</b></summary>

Pacman Hook 由 `libalpm` 以 `root` 直接调用且不展开 `~` / `$HOME`，需先将脚本安装至系统只读目录，再安装仓库内的 Hook 模板：

```bash
sudo install -D -o root -g root -m 0755 \
  ~/antigravity-context-unlock/antigravity_context_unlock.py \
  /usr/local/share/antigravity-context-unlock/antigravity_context_unlock.py

sudo install -D -o root -g root -m 0644 \
  ~/antigravity-context-unlock/pacman/99-antigravity-context-unlock.hook \
  /etc/pacman.d/hooks/99-antigravity-context-unlock.hook
```

</details>

| 子命令 | 用途说明 |
|---|---|
| `self-test [--strict-build]` | 只读自检：解析符号表、校验指令窗口并打印模型预算摘要 |
| `patch [--yes] [--refresh-backup]` | 应用补丁（不加 `--yes` 为干跑预演；加 `--refresh-backup` 升级后替换旧备份） |
| `verify [--strict-build]` | 只读校验修补状态（`PRISTINE` / `PATCHED`）与备份配对关系 |
| `restore [--yes]` | 经内容级配对校验后原子还原原版 `language_server` |
| `info [--model <子串>]` | 只读打印二进制内嵌的各模型家族默认预算表 |

全部命令选项、验证脚本（`tools/inspect_session.py`、`verify_live.py`、`tools/mitm_capture.py`）与离线单测见 [《CLI 命令参考、安全机制与支持契约》](docs/cli-and-support-scope.md)。

---

## 兼容性

- **适用范围**：Linux x86-64 版 Antigravity 桌面端引擎 `/opt/Antigravity/resources/bin/language_server`（不适用于命令行版 `/usr/bin/agy`），仅需 Python 3 标准库。
- **版本支持与 Tag**：
  - `main`：持续维护分支，支持 `antigravity >= 2.33`。
  - `v2.33`：对应 `2.33.0-1` 结构版本。
  - `v2.31`：历史结构版本，对应早期 `2.31.0-1` 构建。
- **兼容性自检**：运行 `python3 antigravity_context_unlock.py self-test` 即可确认本机版本是否可修补；结构不匹配时脚本会以退出码 `3` 安全中止且不写入任何字节。详细版本策略与备份状态机见 [《CLI 命令参考、安全机制与支持契约》](docs/cli-and-support-scope.md#41-已验证环境与版本标签策略)。
- **模型物理上界**：补丁按各模型声明的 `MaxTokens - MaxOutputTokens` 动态生效，各模型家族（`Argon` / `Flash`、`Claude 5.5`、`Carbon` / `Neon` 及企业网关通道）的生效表现与实测对照见 [《原理与使用指南》](docs/overview-and-guide.md)。

---

## 文档导航

详细原理、底层汇编、全部命令选项与双通道取证报告均收纳于 [`docs/`](docs/)：

| 文档 | 内容概要 |
|---|---|
| **[《原理与使用指南》](docs/overview-and-guide.md)** | 本地压缩机制、三种 Token 口径与混合计量、模型物理上界及双通道与 `agy` 横向对比 |
| **[《CLI 命令参考、安全机制与支持契约》](docs/cli-and-support-scope.md)** | 全部命令选项、升级与 Pacman Hook 部署、验证工具、备份状态机、退出码与故障排查 |
| **[《二进制补丁与脚本实现详解》](docs/binary-patch-internals.md)** | ELF64 + Go `pclntab` 符号解析、`CheckpointConfig` 约束链路与核心补丁反汇编对比 |
| **[《技术报告：Google OAuth 原生通道》](docs/mechanism-native-oauth.md)** | 原生通道生命周期、混合计量汇编、遥测与实验枚举溯源及长会话统计 |
| **[《技术报告：企业网关通道》](docs/mechanism-enterprise-gateway.md)** | 企业网关模型发现链路、原生绕行 256K 钳位证据、多模型实测与配置边界 |

---

## 配套项目与致谢

以下同系列项目职责正交，可独立或组合使用：

- **[`antigravity-uipatch`](https://github.com/MatrixC7/antigravity-uipatch)**：解锁 Antigravity 桌面端隐藏工作台、开发者持久化开关与上下文用量指示器（不修改 `language_server`）。
- **[`agy-context-unlock`](https://github.com/MatrixC7/agy-context-unlock)**：解除命令行工具 `antigravity-cli`（`/usr/bin/agy`）的 256K 本地上下文压缩限制，并支持 `/model` 持久化与 Kettu 等 ACP 无头模式。
- **[`agy-switch-cli`](https://github.com/MatrixC7/agy-switch-cli)**：面向 Linux 环境的 `agy` 多账号管理、配额巡检与凭据切换工具。

社区线索参考：[google-antigravity/antigravity-cli Issue #1245](https://github.com/google-antigravity/antigravity-cli/issues/1245)、[afengblog：Google Antigravity 256K 上下文窗口限制与无头模式政策变更](https://afengblog.com/blog/antigravity-256k-context-discrepancy.html) 及 [linux.do topic/3117832](https://linux.do/t/topic/3117832)。

在机制梳理、脚本实现、文档撰写与实测验证中，主要工作由以下大语言模型协作完成：**Gemini 3.8 Flash**、**Gemini 4 Argon**、**Gemini 4 Neon**、**DeepSeek V4.1 Flash 1017** 与 **GPT-6.1 Sol**；仓库维护者提供了需求设定、运行环境与实机测试条件。谨致谢意。

---

## 许可证

本项目基于 [MIT License](LICENSE) 发布。
