# 二进制补丁与脚本实现详解（`antigravity_context_unlock.py`）

> 本文档面向开发者、系统管理员与逆向工程研究人员，详细说明 `antigravity_context_unlock.py` 的内部实现原理、Go 1.18+ `pclntab` 动态符号解析算法、`CheckpointConfig` 构造链路中的两重约束、68 字节指令窗口与 10 字节补丁在 `antigravity 2.33.0-1` 上的反汇编对比、备份与还原安全状态机，以及早期 `antigravity 2.31.0-1`（`CL 1017595969`）上的受控 A/B 实测数据。
> - 通俗导读与通道差异见 [《原理与使用指南》（`overview-and-guide.md`）](overview-and-guide.md)
> - 全部命令选项、升级同步与支持契约见 [《CLI 命令参考、安全机制与支持契约》（`cli-and-support-scope.md`）](cli-and-support-scope.md)
> - 双通道深度取证报告见 [《Google OAuth 原生通道技术报告》（`mechanism-native-oauth.md`）](mechanism-native-oauth.md) 与 [《企业网关通道技术报告》（`mechanism-enterprise-gateway.md`）](mechanism-enterprise-gateway.md)

---

## 1. 设计目标与架构概览

Antigravity 桌面端的核心推理与会话编排引擎 `/opt/Antigravity/resources/bin/language_server` 是一个体积约 224.7 MB（`2.33.0-1` 实测 `224,658,120` 字节）的 Go 语言 Linux x86-64 PIE（位置无关可执行）二进制文件。虽然标准 ELF 符号表已被剥离（stripped），但二进制内部完整保留了 Go 运行时函数表（`pclntab`）。

与命令行工具 `antigravity-cli`（`/usr/bin/agy`）不同，桌面端并未在前端或配置文件中预留被门禁隐藏的上下文档位切换闭环（见 [《Google OAuth 原生通道技术报告》](mechanism-native-oauth.md) 第 6 节）。因此，`antigravity_context_unlock.py` 采用了针对桌面端引擎量身定制的最小侵入架构：

1. **零外部依赖**：完全基于 Python 3 标准库（`struct`、`hashlib`、`json`、`tempfile`、`os`）实现 ELF64 与 Go 1.18+ `pclntab` 解析，无需安装 `objdump`、`radare2` 或任何第三方包。
2. **动态符号解析 + 全文件唯一 68 字节指令窗口**：先通过 `pclntab` 定位目标函数 `utils.ClampCheckpointConfigForModelInfo` 的精确可执行文件偏移区间 `[start, end)`，再校验由前序指令（29 B）+ 补丁站点（10 B）+ 后序指令（29 B）组成的 **68 字节上下文窗口**在全文件中唯一出现且整体位于函数边界内。
3. **单点 10 字节无条件物理上界写入**：不向二进制注入任何硬编码 Token 常数，而是将引擎自身已算入寄存器 `r8d` 的模型物理上界（`MaxTokens - MaxOutputTokens`）从“超限才截断”改为“无条件写入 `CheckpointConfig.MaxTokenLimit`”，同时完整保留后续针对独立摘要模型策略（`Strategy == 3`）的二次钳位分支。
4. **严格故障闭合（Fail-Closed）的备份与配对机制**：通过 `os.link` 原子创建原版备份与 SHA256 侧车元数据，写入前复核文件身份（`inode / dev / size / mtime_ns`），还原时基于单次内存快照验证内容级配对关系。

---

## 2. ELF64 与 Go `pclntab` 动态符号解析器

脚本前部由 `ELFFile` 与 `GoSymbols` 两个核心类组成，负责在不依赖外部工具的情况下还原全部 Go 函数的名称与起止地址（以下实测数值基于 `antigravity 2.33.0-1`）：

```text
[读取 ELF64 二进制文件: 224,658,120 字节]
        │
        ▼
1. 解析段表与节表 (ELFFile)
   ├── 校验 ELF64 小端序与 EM_X86_64 (0x3e)
   ├── 建立仅限可执行区间的地址转换 va_to_off_exec (检查 SHF_EXECINSTR=0x4 / PF_X=0x1)
   └── 扫描 SHT_RELA 重定位节，提取全部 R_X86_64_RELATIVE (type 8) 重定位映射
        │
        ▼
2. 定位 Go 1.18+ 主函数表 (GoSymbols._find_pclntab)
   ├── 搜索魔数 0xFFFFFFF1 (小端字节 f1 ff ff ff 00 00)
   ├── 校验 minLC (1/2/4)、指针宽度 (8)、函数总数 nfunc 及首函数名可见 ASCII 字符
   └── 结合 SHT_RELA 重定位槽，优先选取被 runtime.moduledata (+0xa0 minpc == +0xb0 text) 引用的主表
        │
        ▼
3. 还原代码段基址与函数边界 (_find_text_base & _build)
   ├── 从指向 pclntab_va 的 moduledata 重定位槽读取 +0xb0 (text)，获得 text_base = 0x56a6080
   │   （并对抽样函数入口做可执行性与非 0x00/0xCC 填充字节校验）
   └── 遍历 functab 的 (entryoff, funcoff) 条目（nfunc = 175,248）：
       • 注意 Go 1.18+ 布局中 _func 记录基址为 pcln_off + funcoff（无符号 uint32），
         函数名偏移为 _func+4 处的有符号 int32（相对 funcnametab）
       • 排序后得到每个函数的精确虚拟地址区间 [text_base + eo, text_base + next_eo)
```

与此同时，`embedded_profiles()` 函数可在只读数据段（`2.33.0-1` 中位于文件偏移 `0xa98ed58` / VA `0xb18ed58`，长 `82,113` 字节）自动定位并解析内嵌的 JSON 配置表，供 `info` 子命令直接读取各模型家族的内置默认 `max_token_limit`。

---

## 3. `CheckpointConfig` 构造链路与两道本地预算天花板

在桌面端引擎的 `cortex/config` 与 `cortex/utils` 包中，单次会话组装 `CheckpointConfig` 的完整调用链如下（虚拟地址为 `antigravity 2.33.0-1` 实测值）：

```text
cortex.(*CascadeManager).getCascadeConfig                        0x7d34280
 └─ config.GetCascadeConversationalConfigWithExperiment          0x6e0f420
     ├─ config.augmentConversationalConfigWithExperiment         0x6e0ca00
     │   └─ config.applyFeatureProviderCheckpointOverrideConfig  0x6e0eb00
     │       ├─ config.resolveDefaultCheckpointConfig            0x6e10620
     │       │   └─ utils.GetCheckpointConfigForModelInfo        0x6c81860
     │       │       ├─ utils.GetCheckpointConfig                0x6c81320  ◄── 天花板 ①（Provider 默认钳位）
     │       │       │   └─ utils.GetDefaultCheckpointConfigForModel 0x6c80fa0
     │       │       └─ utils.ClampCheckpointConfigForModelInfo  0x6c81d20  （合并前首次调用）
     │       ├─ config.selectCheckpointExperimentKey             0x6e0e920
     │       └─ config.MergeConfigsDedup[go.shape.*uint8]        0x6e17020  ◄── 合并策略 "max_token_limit": "256000"/"512000"
     └─ config.clampAndValidateConfig                            0x6e0f880
         ├─ utils.ClampCheckpointConfigForModelInfo              0x6c81d20  ◄── 天花板 ②（合并后再次调用，补丁位点）
         └─ config.validateConfig                                0x6e107c0
             └─ utils.ValidateCheckpointConfigForModelInfo       0x6c81e80
```

### 3.1 天花板 ①：`utils.GetCheckpointConfig`（`0x6c81320`）的 Provider 门禁钳位

```asm
6c8135a: cmp  edx, 0x3          ; apiProvider == 3  (API_PROVIDER_GOOGLE_VERTEX) ?
6c8135d: je   6c8136e
6c81360: cmp  edx, 0x18         ; apiProvider == 24 (API_PROVIDER_GOOGLE_GEMINI) ?
6c81363: je   6c8136e
6c81365: cmp  edx, 0x1a         ; apiProvider == 26 (API_PROVIDER_ANTHROPIC_VERTEX) ?
6c81368: jne  6c816b1           ; 其他 provider（如企业网关 31）-> 直接跳过 256K 钳位
...
6c81442: cmp  edx, 0x3e800      ; 0x3e800 == 256000
6c81448: mov  esi, 0x3e800
6c8144d: cmovb esi, edx         ; esi = min(默认推导预算, 256000)
```

在 Google OAuth 原生通道下，原生 Gemini 与 Anthropic Vertex 模型的 `apiProvider` 命中上述分支，将 `GetDefaultCheckpointConfigForModel` 算出的默认预算压低为 `256,000`。

### 3.2 策略合并与天花板 ②：为什么必须修补 `ClampCheckpointConfigForModelInfo`

紧接着在 `applyFeatureProviderCheckpointOverrideConfig`（`0x6e0eb00`）中，引擎查找该模型的实验策略键 `CASCADE_USE_EXPERIMENT_CHECKPOINTER`（内嵌配置表中声明 `"max_token_limit": "256000"` 或 `"512000"`），并通过 `config.MergeConfigsDedup`（`0x6e17020`）用非零策略字段覆盖第 1 步生成的默认配置。

因此，如果只把天花板 ① 的 `0x3e800` 改大，合并进来的策略值依然会把 `MaxTokenLimit` 重新写成 `256,000` 或 `512,000`。

而在策略合并完成之后，`config.clampAndValidateConfig`（`0x6e0f880`）会第二次调用 **`utils.ClampCheckpointConfigForModelInfo`（`0x6c81d20`）**。在 `2.33.0-1` 中，该函数在参数列表最前面新增了一个 2 寄存器的模型查询接口参数（供内部调用 `utils.summaryModelInfo` 使用），按 Go x86-64 寄存器 ABI 后续参数整体右移两个寄存器，观察其完整机器码逻辑：

```asm
; 目标函数：utils.ClampCheckpointConfigForModelInfo (0x6c81d20 .. 0x6c81e80, 352 字节)
; 参数寄存器：rax/rbx = 模型查询接口, rcx = *CheckpointConfig, rdi = *ModelInfo, esi = maxOutputTokens

6c81d52: cmp   DWORD PTR [rcx+0xc], 0      ; CheckpointConfig.MaxTokenLimit == 0 ?
6c81d56: jne   6c81d77                     ; 非零则跳至上界检查
6c81d58: movsxd rdx, DWORD PTR [rdi+0x14]  ; rdx = ModelInfo.MaxTokens
6c81d60: cmp   rdx, 0x9c40                 ; 与 40,000 比较
6c81d67: jg    6c81d6d
6c81d69: xor   edx, edx
6c81d6b: jmp   6c81d74
6c81d6d: add   rdx, -0x9c40                ; rdx = MaxTokens - 40000
6c81d74: mov   DWORD PTR [rcx+0xc], edx    ; 零值兜底写入

; ── 上界计算与条件存储区（68 字节上下文窗口覆盖 0x6c81d6d .. 0x6c81db1）──
6c81d77: mov   edx, DWORD PTR [rdi+0x14]   ; edx = ctx (ModelInfo.MaxTokens)
6c81d7a: test  edx, edx
6c81d7c: jle   6c81d94                     ; ctx <= 0 -> 跳至 .after_clamp，不做改动
6c81d7e: mov   r8d, edx                    ; r8d = ctx
6c81d81: sub   edx, esi                    ; edx = ctx - MaxOutputTokens
6c81d83: cmp   esi, r8d
6c81d86: cmovb r8d, edx                    ; 若 MaxOutputTokens < ctx (无符号)，则 r8d = ctx - MaxOutputTokens

6c81d8a: cmp   DWORD PTR [rcx+0xc], r8d    ; ◄── 10 字节补丁站点起点 (0x6c81d8a)
6c81d8e: jbe   6c81d94                     ; 若 MaxTokenLimit <= r8d，跳过写入（保留 256,000/512,000）
6c81d90: mov   DWORD PTR [rcx+0xc], r8d    ; MaxTokenLimit = r8d

; ── .after_clamp：2.33.0-1 新增的独立摘要模型策略分支 ──
6c81d94: cmp   DWORD PTR [rcx+0x40], 0x3   ; cfg.Strategy == CHECKPOINT_STRATEGY_CHECKPOINT_MODEL ?
6c81d98: je    6c81dbe                     ; 若使用独立摘要模型，则调用 utils.summaryModelInfo 二次钳位
6c81d9a: mov   rax, QWORD PTR [rcx+0x50]   ; 否则检查 UseSameModel 并钳位 MaxOutputTokens
```

> **调用次数与下游边界说明**：
> - 由于补丁直接修改 `ClampCheckpointConfigForModelInfo` 的函数体，上述调用树中的**两次调用**（策略合并前在 `resolveDefaultCheckpointConfig` 内、策略合并后在 `clampAndValidateConfig` 内）都会执行修改后的指令；其中真正覆盖掉实验策略 `"256000"` / `"512000"` 的是合并后的第二次调用。
> - 在 `getCascadeConfig` 返回之后，引擎中仍存在 `config.MergeCascadeConfigsWithOverwrites`（`0x6e15740`），若上层 RPC 调用方在请求参数 `CascadeConfig.CheckpointConfig` 中显式传入了非零的 `MaxTokenLimit` 覆盖值，仍会在更下游覆盖该字段。在常规桌面会话与受控实测中，调用方传入的 `user_config` 不携带 `checkpoint_config`（见网关报告第 3.4 节），故物理上界全程稳定生效。

---

## 4. 10 字节补丁指令对比与 68 字节安全签名窗口

### 4.1 补丁站点前后指令逐字节对比

补丁位点位于 `utils.ClampCheckpointConfigForModelInfo + 0x6a`（`2.33.0-1` 中 VA 与文件偏移均为 `0x6c81d8a`）：

```text
修改前 (10 字节: 44 39 41 0c 76 04 44 89 41 0c):
  6c81d8a: 44 39 41 0c             cmp    DWORD PTR [rcx+0xc], r8d
  6c81d8e: 76 04                   jbe    6c81d94
  6c81d90: 44 89 41 0c             mov    DWORD PTR [rcx+0xc], r8d

修改后 (10 字节: 44 89 41 0c eb 04 90 90 90 90):
  6c81d8a: 44 89 41 0c             mov    DWORD PTR [rcx+0xc], r8d
  6c81d8e: eb 04                   jmp    6c81d94
  6c81d90: 90 90 90 90             nop ; nop ; nop ; nop
```

对比前后两个 10 字节序列（偏移 `+0` 仍为 `44`、`+2/+3` 仍为 `41 0c`、`+5` 仍为 `04`），**全文件 224,658,120 个字节中实际发生数值变化的仅有 6 个偏移**：`0x6c81d8b`、`0x6c81d8e`、`0x6c81d90`、`0x6c81d91`、`0x6c81d92`、`0x6c81d93`。

### 4.2 为什么采用 68 字节上下文窗口而非仅匹配 10 字节

如果补丁器仅搜索 10 字节 `44 39 41 0c 76 04 44 89 41 0c`，在大型二进制文件中存在两个潜在风险：一是未来编译器在别处生成相同的短指令序列，二是某条立即数或只读数据表中恰好包含相同字节（参见原生通道报告第 6.2 节中对 `.text` 段 32 处 `00 e8 03 00` 字节假阳性的实证分析）。

为此，`antigravity_context_unlock.py` 定义了横跨前后完整基本块的 **68 字节签名窗口**：
- **`SITE_PREFIX`（前 29 字节，`0x6c81d6d..0x6c81d8a`）**：包含零值兜底末尾 `add rdx, -0x9c40; mov [rcx+0xc], edx` 及完整的物理上界计算指令链 `mov edx, [rdi+0x14] ... cmovb r8d, edx`；
- **补丁站点（中 10 字节，`0x6c81d8a..0x6c81d94`）**：`ORIGINAL_SITE` 或 `PATCH_PHYSICAL_MAX`；
- **`SITE_SUFFIX`（后 29 字节，`0x6c81d94..0x6c81db1`）**：包含 `Strategy == 3` 分支判断 `cmp dword [rcx+0x40], 3; je 0x6c81dbe` 及 `.done` 块起始的 `mov rax, [rcx+0x50]; ... jle .ret` 指令序列。

`locate_site()` 强制要求：
1. `CONTEXT_PRISTINE` 与 `CONTEXT_PATCHED` 在**整个二进制文件**中的出现次数之和必须严格等于 `1`（既排除多处重名，也拒绝同时含两种形态或全不匹配的未知文件）；
2. 整个 68 字节窗口区间 `[ctx_off, ctx_off + 68)` 必须**完全落在** `pclntab` 解析出的 `utils.ClampCheckpointConfigForModelInfo` 函数体 `[start, end)` 内部。

### 4.3 与 `ValidateCheckpointConfigForModelInfo`（`0x6c81e80`）的兼容性分析

紧随 `ClampCheckpointConfigForModelInfo` 之后，`clampAndValidateConfig` 会调用 `config.validateConfig`（`0x6e107c0`）并传入 `PlannerConfig.MaxOutputTokens` 调用 `utils.ValidateCheckpointConfigForModelInfo`（`0x6c81e80`），校验两项约束：
1. **主模型约束**：无符号比较 `MaxTokenLimit <= plannerModel.MaxTokens - plannerMaxOutputTokens`（等号合法）。对于官方原生目录中的所有主力对话模型——包括 `Gemini 3.8 Flash` / `Gemini 4 Argon`（`65,536 < 1,048,576` → `r8d = 983,040`）、`Claude Opus 5.5` / `Claude Sonnet 5.5`（`128,000 < 1,000,000` → `r8d = 872,000`）以及单次输出上限扩展至 256 Ki 的 `Gemini 4 Carbon`（`262,144 < 1,048,576` → `r8d = 786,432`）——`cmovb` 算出的 `r8d` 均恰好等于校验上界，可通过校验。
2. **独立摘要模型约束（`2.33.0-1` 新增）**：当 `cfg.Strategy == 3`（`CHECKPOINT_STRATEGY_CHECKPOINT_MODEL`）时，`ValidateCheckpointConfigForModelInfo` 会进一步调用 `utils.summaryModelInfo` 并校验 `MaxTokenLimit <= summaryModel.MaxTokens - max(0, summaryModel.MaxOutputTokens)`。由于本补丁保留了 `0x6c81d94..0x6c81e22` 的摘要模型二次钳位分支，在该策略下 `MaxTokenLimit` 会继续收敛到摘要模型物理上界以内，与双模型校验保持一致。
3. **理论边界说明**：若未来某个异常模型目录条目配置了 `maxOutputTokens >= maxTokens`（例如仅用于图像生成的 `gemini-3.1-flash-image` 宣告 `65,536 / 65,536`），`Clamp` 处的无符号 `cmovb` 会保留 `r8d = ctx`，而 `Validate` 的上界为 `0`，两者算式并非在一切退化参数下恒等。

### 4.4 明确保持不变的引擎组件

| 引擎组件 / 行为 | 是否修改 | 说明 |
|---|---:|---|
| `utils.GetCheckpointConfig` 的 `min(x, 256000)` | 否 | 被下游合并后的 `ClampCheckpointConfigForModelInfo` 无条件覆盖，无需改动 |
| 实验策略合并 `config.MergeConfigsDedup` | 否 | 完整保留 `use_model_reported_token_count`、`token_threshold`、`strategy`、`is_sync` 等字段 |
| 单条用户消息约 `192 KB` 截断（`MaxTokensPerUserInputStep = 64000`） | 否 | 属于单步输入转换配置，与多轮总预算独立 |
| 独立摘要请求生成与 `step_type = 23` 落库逻辑 | 否 | 当真实混合计数达到新上限（如 `983,040`）时，仍可正常触发摘要归档 |
| 网络通信协议与请求 JSON 键集合 | 否 | 纯本地配置上界调整，不改变任何出站 HTTP/HTTPS 请求格式 |

---

## 5. 备份、配对还原与并发防护状态机

为确保对约 225 MB 引擎文件的原地修补安全可逆，脚本实现了以下工程约束：

1. **前置备份状态机（`check_backup`）**：
   在执行任何写入前，脚本检查同目录下的 `<binary>.ctxunlock-backup` 及其侧车文件 `<binary>.ctxunlock-backup.json`，区分六种状态：
   - `missing`：备份不存在，先通过临时文件 + `fsync` + **`os.link`** 原子发布备份与侧车，复核变为 `usable` 后再继续修补。
   - `usable`：普通可读文件，SHA256 与当前原版二进制一致且侧车记录一致，直接复用。
   - `wrong-build`（属于旧版本的备份）：
     - 默认情况下以退出码 `3` 拒绝，保留旧备份且不修改目标文件。
     - 显式使用 `patch --yes --refresh-backup` 时，先在临时文件中写完当前原版备份与新侧车并 `fsync`，再以 `os.replace` 原子替换旧备份、更新侧车并同步目录，复核为 `usable` 后再修补目标二进制。
     - 刷新流程仅保留最新构建的一份备份，不生成历史归档，也不自动清理旧工具留下的归档。
     - 备份与侧车的替换分步进行：先移除旧侧车以避免中断时新备份与旧元数据冲突；若替换备份或侧车失败，目标二进制均不修补，且侧车缺失仍可按既有内容配对逻辑安全重试与还原。
     - `--refresh-backup` 不绕过目标函数与指令窗口校验，也不改变 `--strict-build` 行为；未传 `--yes` 时仅预览，已修补目标保持幂等且不刷新备份。
   - `dangling`、`unreadable`、`bad-meta`：悬空符号链接、非普通/不可读文件或侧车哈希不一致时，统一以退出码 `3` 拒绝提交补丁；刷新操作同样拒绝替换符号链接或非普通文件。
2. **单快照决策与写前身份守卫（`_snapshot` & `_identity_changed`）**：
   每个命令只在启动时读取一次二进制文件内存快照。在即将调用 `atomic_write` 替换目标前，重新执行 `os.stat` 比对 `(st_ino, st_dev, st_size, st_mtime_ns)`；若期间软件包管理器升级替换了磁盘文件，脚本立即中止。
3. **单快照内容级配对还原（`cmd_restore` & `_pairs_with`）**：
   `restore` 仅读取一次备份文件字节到内存，后续原版状态校验、侧车核对、与当前安装二进制的配对检验（验证将备份的 10 字节站点替换为 `PATCH_PHYSICAL_MAX` 后其整文件 SHA256 是否严格等于当前目标文件）以及最终原子写回，全部基于**同一份内存字节**完成，杜绝二次读盘（TOCTOU）竞态。

### 退出码规范

| 退出码 | 含义 |
|---:|---|
| `0` | 操作成功，或目标已处于期望状态（重复 `patch` 已修补文件、重复 `restore` 已还原文件均幂等返回 `0`） |
| `1` | 状态校验不符（如对未修补二进制执行 `verify`、备份本身已被修补、还原时缺少备份） |
| `2` | 预览/干跑模式（执行 `patch` 或 `restore` 时未传 `--yes`，未写入任何文件）或命令行参数非法 |
| `3` | 故障闭合拒绝执行（符号/68 字节窗口不匹配、ELF 损坏、备份属于其他版本或不可用、检测到并发替换） |

---

## 6. 受控长会话 A/B 实测验证（历史基线：`2.31.0-1` / `CL 1017595969`）

### 6.1 实验条件与核心结果对比

在 `antigravity 2.31.0-1`（`Built at CL: 1017595969`）上，使用 Google OAuth 原生通道，以 `--standalone` 模式独立拉起 `language_server`，通过本地 Connect/HTTPS 接口（`StartCascade` + `SendUserCascadeMessage`）驱动受控长对话，每轮追加 **80 KiB** 固定随机种子生成的英文单词填充文本，测试模型固定为 **`Gemini 3.8 Flash (High)`**（`MODEL_PLACEHOLDER_M318`）。两组实验除引擎是否应用 8 字节补丁外，其余参数完全一致：

| 观测指标 | 未修补基线（Pristine） | 应用 8 字节补丁后（Patched） |
|---|---:|---:|
| 引擎二进制 SHA256 | `e49711c4f7b2fa0e...` | `a1ceb2f206483527...` |
| 会话数据库前缀 | `36e5ea53…` | `fa19d7d5…` |
| **`max_context_tokens`（`maxctx` ①）** | **`256,000`** | **`983,040`**（**3.840×**） |
| SQLite `gen_metadata` 生成行数 | 23 行（22 轮提交，含压缩重生成） | 40 行（22 轮首测 + 18 轮同会话续跑） |
| **`steps` 表 `step_type = 23` 压缩步骤数** | **`1` 条**（位于 `steps idx=31`） | **`0` 条** |
| 是否触发自动摘要压缩 | **是**（第 15 行回落，`reason = 2`） | **否**（全程 40 行 `reason = 0`） |
| 本地诊断估算 `est` 峰值 | `426,910` | **`1,117,452`** |
| 会话末行 `est` | `188,871` | **`1,117,452`** |
| 单轮请求 HTTP 状态与耗时中位数 | 22/22 `HTTP 200`（中位数 `6.2s`） | 40/40 `HTTP 200`（首段 `7.5s` / 续跑 `10.2s`） |

### 6.2 逐轮实测数据对照表（基线 23 行 vs. 补丁后 40 行）

| DB 行 `idx` | 基线 `est` ② | 基线 `reason` | 基线 `maxctx` ① | 补丁后 `est` ② | 补丁后 `reason` | 补丁后 `maxctx` ① | 阶段说明 |
|---:|---:|---:|---:|---:|---:|---:|---|
| 0 | 41,428 | 0 | 256,000 | 41,429 | 0 | 983,040 | 会话首轮 |
| 1 | 69,104 | 0 | 256,000 | 69,198 | 0 | 983,040 | |
| 2 | 96,628 | 0 | 256,000 | 96,801 | 0 | 983,040 | |
| 3 | 124,139 | 0 | 256,000 | 124,377 | 0 | 983,040 | |
| 4 | 151,663 | 0 | 256,000 | 151,954 | 0 | 983,040 | |
| 5 | 179,190 | 0 | 256,000 | 179,508 | 0 | 983,040 | |
| 6 | 206,700 | 0 | 256,000 | 207,074 | 0 | 983,040 | |
| 7 | 234,221 | 0 | 256,000 | 234,637 | 0 | 983,040 | |
| 8 | 261,747 | 0 | 256,000 | 262,199 | 0 | 983,040 | |
| 9 | 289,275 | 0 | 256,000 | 289,759 | 0 | 983,040 | |
| 10 | 316,801 | 0 | 256,000 | 317,350 | 0 | 983,040 | |
| 11 | 344,328 | 0 | 256,000 | 344,909 | 0 | 983,040 | |
| 12 | 371,857 | 0 | 256,000 | 372,495 | 0 | 983,040 | |
| 13 | 399,384 | 0 | 256,000 | 400,131 | 0 | 983,040 | |
| **14** | **426,910** | **0** | **256,000** | **427,721** | **0** | **983,040** | **基线压缩前末行** |
| **15** | **19,162** | **2** | **256,000** | **455,311** | **0** | **983,040** | **基线触发压缩回落；补丁版继续线性增长** |
| 16 | 23,374 | 0 | 256,000 | 482,902 | 0 | 983,040 | |
| 17 | 51,140 | 0 | 256,000 | 510,513 | 0 | 983,040 | |
| 18 | 78,686 | 0 | 256,000 | 538,106 | 0 | 983,040 | |
| 19 | 106,232 | 0 | 256,000 | 565,696 | 0 | 983,040 | |
| 20 | 133,778 | 0 | 256,000 | 593,284 | 0 | 983,040 | |
| 21 | 161,324 | 0 | 256,000 | 620,878 | 0 | 983,040 | 补丁版首段 22 轮结束 |
| 22 | 188,871 | 0 | 256,000 | 648,468 | 0 | 983,040 | 基线 22 轮结束；补丁版进入续跑 |
| 23–29 | — | — | — | 676,055 → 841,574 | 0 | 983,040 | 补丁版每轮稳定递增约 27.6K `est` |
| 30–34 | — | — | — | 869,159 → 979,511 | 0 | 983,040 | 补丁版持续无压缩 |
| 35 | — | — | — | 1,007,101 | 0 | 983,040 | `DB est` 跨过 100 万诊断值 |
| 36 | — | — | — | 1,034,688 | 0 | 983,040 | |
| 37 | — | — | — | 1,062,275 | 0 | 983,040 | |
| 38 | — | — | — | 1,089,864 | 0 | 983,040 | |
| **39** | — | — | — | **1,117,452** | **0** | **983,040** | **补丁版第 40 轮结束（全程 0 压缩）** |

> **为什么第 39 行 `est = 1,117,452` 超过了 `maxctx = 983,040` 仍未触发压缩？**
> 如 [《原理与使用指南》](overview-and-guide.md) 第 1.2 节所述，`DB est` 是按字节近似算法事后生成的诊断值，在英文单词填充下约为服务端真实分词数的 **1.82–1.87 倍**。第 39 行的 `est = 1,117,452` 对应的真实混合计量约为 **60 万 tokens**，尚未触及 `983,040` 的新预算上限。因此本实验证实的是**客户端本地门禁已从 `256,000` 抬升至 `983,040`**，并非取消压缩机制本身。

---

## 7. 命令行接口参考

常用命令速查如下（全部选项、升级刷新规则、Pacman Hook 部署、诊断工具与故障排查详见 [《CLI 命令参考、安全机制与支持契约》](cli-and-support-scope.md)）：

```bash
# 1. 只读自检：解析 Go 符号表、校验 68 字节上下文签名并打印摘要（不修改文件）
python3 antigravity_context_unlock.py self-test
python3 antigravity_context_unlock.py self-test --strict-build

# 2. 干跑预览补丁操作（不加 --yes 时不会创建备份或修改目标文件，返回退出码 2）
python3 antigravity_context_unlock.py patch

# 3. 执行原地修补（自动创建并校验 .ctxunlock-backup 与 .ctxunlock-backup.json）
sudo python3 antigravity_context_unlock.py patch --yes

# 4. 软件包升级后刷新最新备份并重新修补
sudo python3 antigravity_context_unlock.py patch --yes --refresh-backup

# 5. 只读校验补丁状态与备份配对情况
sudo python3 antigravity_context_unlock.py verify

# 6. 查看二进制内嵌的各模型家族默认 Checkpoint 预算表（支持按名称子串过滤）
python3 antigravity_context_unlock.py info
python3 antigravity_context_unlock.py info --model M400

# 7. 从配对的原版备份原子还原二进制文件
sudo python3 antigravity_context_unlock.py restore --yes
```
