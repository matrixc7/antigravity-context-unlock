# CLI 命令参考、安全机制与支持契约

> 本文档完整收录 `antigravity_context_unlock.py` 的全部子命令与参数说明、首次安装与软件包升级同步流程、Pacman 自动 Hook 部署、诊断与测试工具、安全防护机制、已知运行边界、备份状态机与退出码契约（Support Scope）。
> - 通俗概念导读与双通道差异见 [《原理与使用指南》（`overview-and-guide.md`）](overview-and-guide.md)
> - 底层 ELF64 / Go `pclntab` 解析与 10 字节补丁反汇编细节见 [《二进制补丁与脚本实现详解》（`binary-patch-internals.md`）](binary-patch-internals.md)
> - 双通道深度取证报告见 [《Google OAuth 原生通道技术报告》（`mechanism-native-oauth.md`）](mechanism-native-oauth.md) 与 [《企业网关通道技术报告》（`mechanism-enterprise-gateway.md`）](mechanism-enterprise-gateway.md)

---

## 1. CLI 子命令与全部选项详解（`antigravity_context_unlock.py`）

### 1.1 子命令速查表

| 子命令 | 是否修改磁盘文件 | 核心作用 |
|---|:---:|---|
| `self-test` | 否（纯只读） | 解析 ELF64 与 Go `pclntab` 符号表，校验 68 字节上下文指令窗口、当前修补状态及内嵌模型预算表 |
| `patch` | 仅带 `--yes` 时修改 | 校验或创建原版配对备份，并将目标 10 字节条件钳位改写为无条件写入物理上界（不加 `--yes` 为零写入预演） |
| `verify` | 否（纯只读） | 输出目标二进制 SHA256、构建识别结果、修补状态（`PRISTINE` / `PATCHED`）以及同目录备份的配对情况 |
| `restore` | 仅带 `--yes` 时修改 | 基于单次备份快照核对内容级配对关系后，将原版二进制原子还原（不加 `--yes` 为零写入预演） |
| `info` | 否（纯只读） | 扫描二进制只读段中的内嵌 JSON 配置表，打印各模型家族默认的 `max_token_limit` 与压缩策略 |

### 1.2 全局与各子命令选项说明

- **顶层选项**
  - `--version`：打印脚本版本号（如 `antigravity-context-unlock 2.33.0`）并退出。
  - `-h` / `--help`：打印顶层或对应子命令的帮助信息。
- **全部子命令通用选项**
  - `--binary <path>`：指定目标引擎二进制路径，默认为 `/opt/Antigravity/resources/bin/language_server`。测试临时副本或非标准安装路径时可通过此选项覆盖。
  - `--yes`：确认并执行磁盘写入。仅对 `patch` 与 `restore` 生效；不传 `--yes` 时这两条命令进入干跑预演模式（退出码 `2`），不会创建备份或改写任何文件。
- **`self-test` / `patch` / `verify` 专属选项**
  - `--strict-build`：启用整文件 SHA256 白名单校验，要求目标文件哈希严格匹配脚本内置的 `KNOWN_BUILDS` 列表；未启用时只要通过 Go 符号解析与 68 字节指令窗口唯一性校验即可识别。
- **`patch` 专属选项**
  - `--refresh-backup`：当同目录已有备份属于旧版本构建（`wrong-build` 状态）且当前磁盘文件为通过结构校验的新版原文件时，使用当前原文件原子替换旧备份及其 `.json` 侧车，再继续修补。需配合 `--yes` 才会执行写入。
- **`restore` 专属选项**
  - `--force`：在备份与当前二进制不配对时仍强制执行还原。该操作可能将旧版本引擎覆盖到新版安装目录中，仅应在明确知晓风险时使用。
- **`info` 专属选项**
  - `--model <substring>`：按不区分大小写的模型占位符名称子串过滤输出（例如 `--model M400` 或 `--model M417`）。

### 1.3 首次安装与状态确认

开始操作前，请先确认以下前置条件：
- 完全退出 Antigravity 桌面端应用，确保后台没有残留运行中的 `language_server` 进程。
- 不要在系统包管理器（如 `pacman`、`apt`）升级 `antigravity` 软件包的同时执行修补。
- 确认 `/opt/Antigravity/resources/bin/language_server` 的属主权限：标准系统软件包安装通常归属 `root:root`（权限 `0755`），此时执行 `patch` 与 `restore` 需前置 `sudo`；若目录归属当前用户，可直接运行。

完整步骤如下：

```bash
git clone https://github.com/MatrixC7/antigravity-context-unlock.git ~/antigravity-context-unlock
cd ~/antigravity-context-unlock

# 1. 只读自检：确认符号表与 68 字节窗口均通过校验
python3 antigravity_context_unlock.py self-test

# 2. 可选：先干跑预演（退出码 2，不写入任何文件）
python3 antigravity_context_unlock.py patch

# 3. 正式应用补丁（首次运行自动在同目录创建原子备份与 SHA256 侧车）
sudo python3 antigravity_context_unlock.py patch --yes

# 4. 只读复核最终状态与备份配对关系
python3 antigravity_context_unlock.py verify
```

`verify` 输出字段解读：
- `state  : PATCHED`：目标二进制的 10 字节站点已处于无条件写入物理上界状态。
- `build  : patched : antigravity 2.33.0-1` 或 `unlisted (passed structural checks)`：表示整文件命中已知白名单，或为未收录但通过结构校验的新构建。
- `pairs  : yes`：表示同目录的 `language_server.ctxunlock-backup` 为原版文件，且对其重施 10 字节补丁后可逐字节复现当前磁盘上的 `language_server`。

> 注：如果同目录的备份文件由 `sudo` 创建且权限为 `root:root 0600`，普通用户运行 `verify` 时可能因无法读取备份而在 `pairs` 行提示权限错误；此时可用 `sudo python3 antigravity_context_unlock.py verify` 完整校验备份配对。

### 1.4 软件包升级后的两种处理方式

`/opt/Antigravity/resources/bin/language_server` 由系统软件包管理，每次升级 `antigravity` 都会用新版原厂二进制覆盖该文件。升级后可按以下两种方式之一重新应用补丁。

#### 方式一：手动刷新备份并修补

升级完成后，先运行只读自检确认新版二进制是否仍兼容当前 68 字节结构签名，再执行刷新修补：

```bash
# 1. 只读检查新版结构签名
python3 ~/antigravity-context-unlock/antigravity_context_unlock.py self-test

# 2. 刷新配对备份并重新修补
sudo python3 ~/antigravity-context-unlock/antigravity_context_unlock.py patch --yes --refresh-backup

# 3. 确认状态
sudo python3 ~/antigravity-context-unlock/antigravity_context_unlock.py verify
```

`--refresh-backup` 在不同前置状态下的精确行为如下：
- **同目录无备份（`missing`）**：按常规首次修补流程创建新版备份与侧车并打补丁。
- **已有备份属于当前构建且校验一致（`usable`）**：直接复用现有备份，不重复改写备份或侧车。
- **已有备份属于其他旧构建（`wrong-build`）**：
  - 未传 `--yes` 时：仅打印将要替换备份的预览信息并以退出码 `2` 退出，不修改任何文件。
  - 传入 `--yes` 时：先在同目录临时文件中写入新版原文件与新 `.json` 侧车并执行 `fsync`，随后先删除旧侧车、再用 `os.replace` 原子替换旧备份与新侧车并同步目录；复核新备份为 `usable` 后，再修补目标二进制。
  - 仅保留最新构建的一份原版备份，不生成历史归档文件，也不会自动删除旧版本工具遗留的归档。
- **目标文件已处于修补状态（`patched`）**：幂等返回退出码 `0`，不刷新也不改动现有备份。
- **异常与安全拦截场景**：
  - 若目标二进制未通过符号与 68 字节结构校验（或启用 `--strict-build` 但哈希不在白名单中），直接以退出码 `3` 退出，原有备份与侧车保持不动。
  - 若已有备份是符号链接、非普通文件、不可读文件，或侧车哈希与当前构建备份不一致（`bad-meta`），直接以退出码 `3` 拒绝刷新与修补。
  - 若写入前检测到目标文件的 `(inode, dev, size, mtime_ns)` 发生变化（疑似并发升级），立即中止且不写入。
  - 若刷新备份阶段因磁盘空间不足或替换失败而中断，旧备份仍保留或新备份已完整就位，目标二进制不会被修补；清理异常后重试即可恢复。

#### 方式二（可选）：Arch Linux / Pacman 升级自动修补 Hook

在 Arch Linux、EndeavourOS 或 CachyOS 上，可配置 Pacman `PostTransaction` Hook，使 `pacman -Syu` 升级 `antigravity` 后自动执行 `patch --yes --refresh-backup`。仓库模板位于 [`pacman/99-antigravity-context-unlock.hook`](../pacman/99-antigravity-context-unlock.hook)。

部署时请注意以下安全边界：
- Pacman Hook 由 `libalpm` 以 `root` 权限直接经 `execv(3)` 调用，不经过 shell，因此 `Exec` 路径中的 `~` 与 `$HOME` 不会被展开，必须填写绝对路径。
- 鉴于 Hook 以 `root` 身份运行，脚本文件及其各级父目录均应归属 `root:root` 且对普通用户不可写；请将单文件脚本安装到系统只读目录（例如 `/usr/local/share/antigravity-context-unlock/`），不要让 Hook 直接指向普通用户主目录下的仓库克隆。
- 若本机同时启用了 [`antigravity-uipatch`](https://github.com/MatrixC7/antigravity-uipatch) 的 `99-antigravity-uipatch.hook`，两个 Hook 分别作用于 `language_server` 与 `app.asar`，按字典序先后执行且互不冲突。

标准安装命令：

```bash
# 1. 将脚本安装到 root:root 只读系统目录
sudo install -D -o root -g root -m 0755 \
  ~/antigravity-context-unlock/antigravity_context_unlock.py \
  /usr/local/share/antigravity-context-unlock/antigravity_context_unlock.py

# 2. 安装 Pacman PostTransaction Hook（默认已指向上述系统路径）
sudo install -D -o root -g root -m 0644 \
  ~/antigravity-context-unlock/pacman/99-antigravity-context-unlock.hook \
  /etc/pacman.d/hooks/99-antigravity-context-unlock.hook
```

每次本仓库升级适配新版 Antigravity 后，记得重新执行第 1 步覆盖 `/usr/local/share/antigravity-context-unlock/antigravity_context_unlock.py`。

### 1.5 一键还原与卸载清理

如需恢复原厂二进制并移除自动 Hook：

```bash
# 1. 先完全退出 Antigravity 桌面端，再从配对备份原子还原原版 language_server
sudo python3 ~/antigravity-context-unlock/antigravity_context_unlock.py restore --yes

# 2. 如曾配置 Pacman Hook，一并移除 Hook 与系统目录副本
sudo rm -f /etc/pacman.d/hooks/99-antigravity-context-unlock.hook
sudo rm -rf /usr/local/share/antigravity-context-unlock

# 3. 可选：确认原版已还原且不再需要后，移除同目录备份与侧车文件
sudo rm -f /opt/Antigravity/resources/bin/language_server.ctxunlock-backup \
           /opt/Antigravity/resources/bin/language_server.ctxunlock-backup.json
```

还原安全规则说明：
- 默认情况下，`restore` 会单次读取备份到内存，校验备份本身为原版状态、侧车哈希一致，并且将备份的 10 字节站点替换为补丁字节后整文件 SHA256 与当前磁盘文件严格相等，确认配对后才执行原子写回。
- 若当前磁盘文件已经与备份逐字节一致（`already pristine`），`restore` 幂等返回 `0`，不做无谓写入。
- 若磁盘文件已被包管理器升级为新版而备份仍是旧版，默认拒绝还原（退出码 `3`）；仅在显式传入 `--force` 时才跳过配对检查。

---

## 2. 诊断、在线验证与离线测试工具

### 2.1 静态状态校验与内嵌预算表查看

```bash
# 查看当前补丁状态、构建匹配信息及备份配对情况
python3 antigravity_context_unlock.py verify

# 查看二进制内嵌的全部模型 Checkpoint 预算表
python3 antigravity_context_unlock.py info

# 按模型占位符名称过滤
python3 antigravity_context_unlock.py info --model M400
```

### 2.2 SQLite 会话数据库只读检查（`tools/inspect_session.py`）

用于在不启动桌面应用的前提下，检查某场会话实际生效的 `max_context_tokens`、本地估算增长曲线及 `step_type = 23` 压缩触发记录。脚本通过 SQLite `mode=ro` URI 与 `PRAGMA query_only=ON` 双重只读保护打开数据库，仅解码数值型诊断元数据，不读取也不打印对话正文。

用法与选项：
- `<session>`（位置参数，必填）：会话 UUID（自动在 `~/.gemini/antigravity/conversations/<uuid>.db` 下查找）或 `.db` 文件完整路径。
- `--rows`：逐行输出 `gen_metadata` 中每一轮的 `idx`、`est`、`reason`、`maxctx`、`last_step`。
- `--json`：以格式化 JSON 输出完整摘要、逐行数据与 `step_type = 23` 列表。

```bash
# 查看单场会话摘要
python3 tools/inspect_session.py <conversation-uuid-or-db-path>

# 逐行查看每轮诊断数值
python3 tools/inspect_session.py <conversation-uuid-or-db-path> --rows

# 导出 JSON 供脚本进一步统计
python3 tools/inspect_session.py <conversation-uuid-or-db-path> --json
```

### 2.3 独立引擎回环在线验证（`verify_live.py`）

以 `--standalone` 模式在本地回环端口拉起独立的 `language_server` 实例（不启动 Electron GUI），通过本地 Connect/HTTPS 接口向 Google OAuth 原生通道发送短对话，随后发送 `SIGTERM` 优雅停止引擎，并调用 `tools/inspect_session.py` 只读检验落库的 `max_context_tokens` 是否与预期一致。

全部命令行选项：

| 选项 | 默认值 | 说明 |
|---|---|---|
| `--binary <path>` | `/opt/Antigravity/resources/bin/language_server` | 待测试引擎二进制路径 |
| `--model <enum>` | `MODEL_PLACEHOLDER_M318` | 发送请求所用的模型枚举名 |
| `--turns <N>` | `2` | 发送的测试对话轮数（须 `>= 1`） |
| `--kb <N>` | `80` | 每轮附加的确定性随机英文填充文本大小（KiB，须 `>= 1`） |
| `--port <port>` | `24560` | 本地回环 HTTPS 监听端口（`1..65535`，端口已占用时退出码 `2`） |
| `--csrf <token>` | `ctxunlock-verify-csrf` | 本地回环请求使用的 CSRF 校验令牌 |
| `--proxy <url>` | 继承 `HTTPS_PROXY` / `HTTP_PROXY` | 显式指定出站 HTTP/HTTPS 代理（同时自动设置 `NO_PROXY=127.0.0.1,localhost,::1`） |
| `--expect <tokens>` | 无（仅打印观测值） | 期望观测到的 `max_context_tokens`，不匹配时返回退出码 `1` |
| `--keep-engine` | 否 | 验证结束后不停止独立引擎进程，便于人工继续排查 |
| `--timeout <sec>` | `600` | 单轮 RPC 请求超时秒数 |

使用示例：

```bash
# 验证补丁生效后落库预算为 983040（按需通过 --proxy 或 HTTPS_PROXY 指定代理）
python3 verify_live.py --expect 983040

# 显式指定代理与测试模型
python3 verify_live.py --proxy http://127.0.0.1:7890 --model MODEL_PLACEHOLDER_M124 --expect 983040

# 对照组：对未修补原版二进制验证预算为 256000
python3 verify_live.py --expect 256000
```

> 代理提示：Linux 桌面环境的“系统代理”通常不会自动注入终端环境变量。若当前网络需经代理访问 Google 服务，请通过 `--proxy` 或 `export HTTPS_PROXY=...` 显式传入。

### 2.4 双通道脱敏流量抓包脚本（`tools/mitm_capture.py`）

面向希望独立复现网络取证的开发者，提供适用于 `mitmproxy` / `mitmdump` 的脱敏审计插件，覆盖 Google OAuth 原生通道与企业网关通道的推理和目录接口。

- **隐私与脱敏设计**：仅提取请求/响应的 JSON 键树结构、配置相关数值字段及 Token 用量统计；绝不记录消息正文、提示词、工具输出、文件内容或鉴权请求头，且输出文件自动设置为 `0600` 权限。
- **环境变量**：`CAPTURE_OUT` 用于指定 JSONL 输出路径，默认为 `/tmp/antigravity-desktop-capture.jsonl`。

```bash
CAPTURE_OUT=/tmp/capture.jsonl mitmdump -s tools/mitm_capture.py -p 8080
```

### 2.5 离线单元测试套件

仓库内置 **51 项自动化单元测试**（不修改已安装的原厂二进制，涉及真实二进制的往返测试均在 `/tmp` 临时隔离副本中完成）：
- **合成 Go 1.18+ ELF64 夹具与基础流程**：验证 `self-test`、`locate_site`、`patch`、幂等重复 `patch`、`verify`、`restore` 与干跑模式。
- **字节签名与故障闭合负向测试**：校验 10 字节站点与 68 字节窗口长度与汇编语义、拦截指令立即数中的伪造位点、拦截重复或混合状态、拦截跨出函数边界的窗口、拦截截断 ELF 与缺失符号，以及明确拒绝旧版 `2.31` 函数布局。
- **备份、刷新与并发防护状态机**：覆盖悬空符号链接、跨版本旧备份、损坏侧车、`--refresh-backup` 干跑/幂等/多次升级单份覆盖/暂存失败/替换失败恢复、写前身份变化检测，以及单快照 `restore` 防止 TOCTOU 替换。
- **本机真实二进制只读与隔离往返校验**：当 `/opt/Antigravity/resources/bin/language_server` 存在且可读时，校验站点唯一性、内嵌配置表解析，以及在 `/tmp` 副本上完成 `patch -> 校验 SHA256 -> restore -> 还原 SHA256` 全链路往返。
- **辅助工具单测**：覆盖 `tools/inspect_session.py` 的 Protobuf 解码、缺失 `steps` 表报错保护，以及 `verify_live.py` 的参数合法性校验。

运行命令：

```bash
python3 -B -m unittest discover -s tests -v
```

---

## 3. 安全防护机制与已知运行边界

### 3.1 安全防护设计

- **全文件唯一 68 字节指令上下文窗口**：同时锚定补丁点前 29 字节、补丁点 10 字节与补丁点后 29 字节，强制要求整个 68 字节窗口在全文件中仅出现 1 次且完整落在 `pclntab` 解析出的 `utils.ClampCheckpointConfigForModelInfo` 函数范围 `[va, end)` 内，防止误命中立即数或数据表。
- **故障闭合（Fail-Closed）策略**：上游一旦重构目标函数签名或指令布局导致窗口失配，脚本以退出码 `3` 立即中止，绝不猜测偏移或盲目写入。
- **前置原版备份与侧车校验**：首次修补通过 `os.link` 原子发布备份文件与 `.ctxunlock-backup.json` 哈希侧车，仅在复核备份为 `usable` 后才允许改写目标二进制。
- **单快照决策与写前身份守卫**：每次命令启动时仅读取一次二进制到内存，正式写盘前重新核对磁盘 `(st_ino, st_dev, st_size, st_mtime_ns)`，捕获期间发生的并发软件包升级。
- **原子文件替换**：所有写盘均采用“同目录临时文件 → `flush` + `fsync` → 保留原权限 `chmod` → `os.replace` → 目录 `fsync`”，避免进程中断留下半截损坏的二进制。
- **内容级配对还原**：`restore` 基于单次内存快照校验备份可逐字节复现当前目标文件，杜绝跨版本误还原。

### 3.2 已知运行边界

- **本地门禁解除不等同于扩容云端物理窗口**：补丁仅放宽客户端本地发起自动摘要压缩的预算阈值（`MaxTokenLimit`）；实际长对话能否接近 1M tokens，仍受上游云端模型的真实窗口容量、请求超时限制及账号配额约束。
- **作用范围覆盖所有经过该函数的原生模型**：补丁直接修改 `utils.ClampCheckpointConfigForModelInfo` 函数体，对所有经过该函数且 `maxTokens > 0` 的原生模型统一生效，不提供按单一模型开关的过滤参数。
- **独立摘要模型策略（`Strategy == 3`）的二次钳位**：`2.33.0-1` 在补丁位点之后新增了 `CHECKPOINT_STRATEGY_CHECKPOINT_MODEL` 分支（调用 `utils.summaryModelInfo`）。本补丁保留该分支不变：当某模型使用独立摘要模型且该摘要模型上下文小于主模型时，预算仍会按摘要模型物理上界收敛，以保证通过 `ValidateCheckpointConfigForModelInfo` 的双模型校验。
- **单条用户输入截断独立存在**：引擎在 `TrajectoryConversionConfig.MaxTokensPerUserInputStep` 中默认对单条用户输入限制约 `192 KB`（`64,000 × 3` 字节），该限制独立于多轮会话总预算，本补丁不修改此参数。
- **不涉及命令行版 `agy`**：本工具仅适用于 Antigravity 桌面端引擎 `/opt/Antigravity/resources/bin/language_server`。命令行工具 `/usr/bin/agy` 的配置路径与补丁位点完全不同，需使用 [`agy-context-unlock`](https://github.com/MatrixC7/agy-context-unlock)。

---

## 4. 支持范围、备份状态机与退出码契约

### 4.1 已验证环境与版本标签策略

| 项目 | 说明 |
|---|---|
| 目标平台 | Linux x86-64（ELF64 小端序 Go 1.18+ PIE 二进制） |
| 运行依赖 | Python 3 标准库（零第三方包依赖） |
| 当前 `main` 适配构建 | `antigravity 2.33.0-1`（原版 `SHA256: 6bc1f046c4974fb4cfa52733ae7857115cd22af415e1bcfbff8bcadc38bdc97b`；补丁版 `SHA256: 993f16e60f7cbbeea6b6c63cef30aac584ccf09e094382d2909f9e0010cc5bc1`） |
| 版本归档策略 | 本仓库按 Antigravity 桌面端结构版本以 Git Tag 对应维护（例如 `v2.33` 对应 `2.33.0-1` 的 10 字节 / 68 字节窗口结构）；早期 `2.31.0-1`（8 字节 / 59 字节窗口结构）保存在对应历史提交与标签中，脚本主线不保留跨代兼容代码 |
| 未测中间版本判定 | 当本机安装的构建哈希不在 `KNOWN_BUILDS` 中时，先运行只读 `self-test` 即可验证是否通过结构签名；通过即可安全修补，未通过请切换至匹配的仓库 Tag 或等待新版适配 |

### 4.2 备份状态机（`check_backup`）六种状态处理规则

| 备份状态 | 判定条件 | `patch --yes` 默认行为 | `patch --yes --refresh-backup` 行为 |
|---|---|---|---|
| `usable` | 备份为普通可读文件，SHA256 与当前原版一致，且侧车（若存在）一致 | 直接复用备份并修补 | 直接复用备份并修补 |
| `missing` | 备份路径不存在 | 通过 `os.link` 原子创建备份与侧车后修补 | 通过 `os.link` 原子创建备份与侧车后修补 |
| `wrong-build` | 备份为可读文件，但 SHA256 与当前原版不同 | 退出码 `3` 拒绝，保留旧备份，不修改目标 | 暂存并 `fsync` 新备份与侧车，原子替换旧备份后修补 |
| `dangling` | 备份路径为悬空符号链接 | 退出码 `3` 拒绝，提示手动清理 | 退出码 `3` 拒绝（不替换符号链接） |
| `unreadable` | 备份非普通文件或无读权限（如非 root 读取 `0600` 备份） | 退出码 `3` 拒绝 | 退出码 `3` 拒绝 |
| `bad-meta` | 备份内容与当前原版一致，但 `.json` 侧车记录的 SHA256 不一致 | 退出码 `3` 拒绝 | 退出码 `3` 拒绝 |

### 4.3 退出码契约

| 退出码 | `antigravity_context_unlock.py` | `verify_live.py` | `tools/inspect_session.py` |
|---:|---|---|---|
| `0` | 操作成功，或目标已处于期望状态（重复 `patch` / 重复 `restore` 幂等返回 `0`） | 在线运行成功且实测 `max_context_tokens` 符合 `--expect`（或未指定 `--expect`） | 只读解析与输出成功 |
| `1` | 状态校验不符（如对原版执行 `verify`、备份本身已被修补、还原时无备份、`info` 未找到内嵌表） | 观测值与 `--expect` 不符、无落库行、模型不匹配或 RPC 失败 | 数据库不存在、SQLite 读取失败或缺少 `steps` 表 |
| `2` | 干跑预演模式（`patch` / `restore` 未传 `--yes`，未写入任何文件）或命令行参数错误 | 参数非法、本地端口被占用或独立引擎启动失败 | 命令行参数错误 |
| `3` | 故障闭合拒绝执行（符号/68 字节窗口失配、ELF 损坏、`--strict-build` 未命中、备份不可用或属旧版、检测到并发替换、写盘 `OSError`） | — | — |

### 4.4 常见故障排查

- **报错 `expected exactly one recognisable site in the file, found 0 pristine + 0 patched`**
  - 原因：本机安装的 `antigravity` 引擎版本与当前脚本所适配的目标函数结构不一致（例如客户端刚升级导致寄存器 ABI 或函数体变更，或当前脚本停留在旧版本）。
  - 处理：检查 `pacman -Q antigravity` 或客户端版本，确认拉取了对应版本的脚本与仓库 Tag；在问题确认前脚本不会修改任何文件。
- **报错 `existing backup is not usable (unreadable): cannot read ... Permission denied`**
  - 原因：旧备份由 `sudo` 创建，权限为 `root:root 0600`，当前以普通用户身份运行 `patch` 无法读取备份或写入 `/opt/Antigravity/resources/bin/language_server`。
  - 处理：在命令前加上 `sudo` 重新执行。
- **报错 `existing backup is not usable (wrong-build)`**
  - 原因：系统升级 `antigravity` 后，`language_server` 已变为新版原文件，但同目录仍留有上一版本的 `.ctxunlock-backup`。
  - 处理：先运行 `self-test` 确认新版通过结构校验，再使用 `sudo python3 antigravity_context_unlock.py patch --yes --refresh-backup` 刷新备份并修补。
- **报错 `the binary changed while we were working (concurrent upgrade?)`**
  - 原因：脚本执行期间磁盘文件发生替换（例如后台包管理器正在升级 `antigravity`）。
  - 处理：等待包管理器事务完全结束后重新运行。
- **打补丁后前端上下文上限数值没有变化**
  - 检查是否完全退出了 Antigravity 桌面端及后台残留的 `language_server` 进程（可执行 `pgrep -a language_server` 确认无旧进程后再重新启动）。
  - 检查是否在已开启的旧会话上观察：请新建会话或发送一轮新消息后再观察最新一轮的 `max_context_tokens`（也可用 `tools/inspect_session.py` 核实落库值）。
- **`verify_live.py` 启动或请求超时**
  - 检查本地代理是否正确传入 `--proxy` 或 `HTTPS_PROXY`，并确认端口未被占用（默认 `24560`，可用 `--port` 更换）。
