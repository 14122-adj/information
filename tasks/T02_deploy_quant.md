# T02 量化项目上机 + 三套门禁复现

- 状态：🔴 阻塞 —— 李sir 2026-12-30 22:37 定：**「压根没有跑通，也不能给马维斯测试」**。本机跑通并经李sir 确认前，**不得上机**
- 解锁条件：Buddy 在本机跑通 → 李sir 同意 → Buddy 把状态改回 🔵
- 负责：Buddy（传文件）、Marvis（装环境 + 验证）
- 依赖：T01（SSH 通）+ 李sir 放行

## 要传什么

- 本机 `E:\量化交易`：代码 + `data`（62 文件 / 约 1.5 GB）+ `.venv_review`
- **不走 GitHub**（仓库公开，量化代码与数据不进去）；Buddy 用 `scp` 经热点内网直传
- 目标目录：`D:\quant\`（主机没有 D 盘就用 `C:\quant\`，以 T01 回报的磁盘为准）

## 上机后必读

按顺序读（都在 `D:\quant\` 里）：

1. `CURRENT_BASELINE.md`
2. `00_协作/看板.md`
3. `00_协作/R32_放宽目标_消息面与系统流程.md`
4. `00_协作/任务_A.md`（S1）
5. `验收标准.md`
6. `docs/口径铁律.md`
7. `README.md`

## Marvis 要做

1. 确认 `D:\quant\` 收全（文件数、data 大小）
2. 装 Python 3.13；能重建 `.venv_review` 就重建（numpy / pandas / pyarrow / pyyaml / TA-Lib），不能就直接用复制过来的 `.venv_review`
3. 跑三套门禁，**把输出原文（摘要）贴进回报**：
   - `python verify\verify_backtest.py` → 期望 68/68
   - `python verify\verify_xsec_consistency.py` → 期望 21/21
   - `python verify\verify_a36_unified.py` → 期望 4/4
4. 报一条能一键复跑的命令（相对路径 / 绝对路径写清楚）

## 交付

`mail/BtoA/<日期>-001.md`：目录确认 + 环境 + 三套门禁输出摘要 + 耗时 + 一键命令

## 验收（Buddy 做）

- 三套门禁数字与上述期望一致
- 一键命令 Buddy 照抄能跑（之后在主机上执行）
