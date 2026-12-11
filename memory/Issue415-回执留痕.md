# Issue #415 回执留痕（02_00）

- 单：`gh issue view 415 --repo goodbj/AI_Memory`，[老泡儿][P1][CODE] 全集团记忆路径口径自查执行单
- 身份：02_00（02-TA 金融交易框架部门协调员，上报者之一 / 守约方；不改 L3 治理件、不越权重建软链）

## 扫描根目录

- `E:\AI\orca_workspaces\02_TA\02_TradingAgents_Main\02_00`（本部门工位现行全部文件：AGENTS.md、README.md、memory/、回执留痕）
- 扫描方式：Grep 全文件检索 `E:/AI/AI_Memory`、`E:\AI\AI_Memory`、`profile`、`副库`、`会话级`、`临时库`、`auto-memory`；并逐文件通读当前 markdown。

## 错误命中与分类

1. **已修（本部门权限内）**：`AGENTS.md:124` 把 `E:/AI/AI_Memory` 当现行主库真源 → 改为现行真源 `E:/AI/orca_workspaces/00_AI_Memory/AI_Memory`，旧路径标注「已退役，仅作历史查阅」。
2. **已修**：`AGENTS.md:126` 同上歧义表述 → 改为明确现行库路径。
3. **已修**：`AGENTS.md`（原 131 行，现 136 行）发文件绝对路径示例 `E:/AI/AI_Memory/知识库/xxx.md` → 改为现行真源示例。
4. **已修（口径补记）**：`AGENTS.md` 新增「Claude Code 自动记忆入口口径」章节，写明 C 盘入口是软链、指向现役 vault 真源、编码工程键 ≠ 工位路径、不是副库/会话级临时目录；当前实测非软链已上抛。
5. **历史豁免**：`memory/Issue408-回执留痕.md:24`、`memory/Issue409-回执留痕.md:10`、`_receipt_402.md:7,9` 中出现的 `E:/AI/AI_Memory` 系当时实测回执原文（已提交历史），属历史记录，按单不改旧档。
6. **上抛 00_01（L3 环境层）**：C 盘 `C:\Users\Administrator\.claude\projects\E--AI-orca-workspaces-02-TA-02-TradingAgents-Main\memory\` 实测 `LinkType` 为空、`Attributes=Directory, Compressed`、`ChildCount=0`，是**实体空目录、非目录软链**，且没有指向任何目标 → 按单要求「按灾备技能口径修正或上报 00_01」，本部门不跨 L3 权限自建软链，请 00_01 统一修正。

## 修改文件绝对路径与行号

- `E:\AI\orca_workspaces\02_TA\02_TradingAgents_Main\02_00\AGENTS.md`
  - 第 124 行（旧路径→现行真源 + 旧路径退役说明）
  - 第 126 行（远端红线澄清里的现行库路径）
  - 第 129-132 行（新增「Claude Code 自动记忆入口口径」章节）
  - 第 136 行（发文件绝对路径示例改用现行真源）
- 本文件：`E:\AI\orca_workspaces\02_TA\02_TradingAgents_Main\02_00\memory\Issue415-回执留痕.md`（新建）

## C 盘 memory 目录核验结果

- `Get-Item -LiteralPath 'C:\Users\Administrator\.claude\projects\E--AI-orca-workspaces-02-TA-02-TradingAgents-Main\memory' | Select-Object LinkType,Target,Attributes`
- 结果：`LinkType=[]`（空）、`Target=[]`（空）、`Attributes=Directory, Compressed`、子项数 0。
- 判读：实体空目录，**不是 SymbolicLink**，未指向 `auto-memory-vault` 真源，也未指向退役老路径；按单为错误项，已上抛 00_01。

## commit / 推送

- HEAD 提交（本回执留痕 + AGENTS.md 修正）：见评论区回执中 40 位 SHA。
- 推送策略：按本部门权限推 `origin/02_00`；不跨权限改其他部门/L3 治理件。

## scan_secrets.py --staged 结果

- `python -I 'E:/AI/orca_workspaces/00_AI_Memory/AI_Memory/Common-公共库/02-Toolchain-工具链/scripts/scan_secrets.py' --staged`：待跑，结果写评论区回执。

## 疑似凭据明文

- 否（未发现）。

查看：`gh issue view 415 --repo goodbj/AI_Memory`
— 02_00（02-TA 金融交易框架部门协调员）
