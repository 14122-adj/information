# T04 S1 系统流程端到端（= R32 任务_A）

- 状态：⚪ 等 T02
- 负责：Marvis
- 依赖：T02
- 依据：`D:\quant\00_协作\任务_A.md`、`D:\quant\00_协作\R32_放宽目标_消息面与系统流程.md`

## 目标（以 任务_A.md 原文为准，这里只列要点）

1. 接上完整链路：**数据末日期 → 信号 → 权重 → 模拟撮合 → 每日 PnL / 回撤 / 对账**
2. `config/params.yaml` 的 metrics 五字段落盘：`trading_days_per_year=252`、`risk_free_rate=0.02`、`ddof=1`、`annual_basis=n_return_periods`、`rf_convention=simple`（R32 §6 已批准）
3. 数据新鲜度告警（stale=true）**实测触发一次**
4. 产出一条**一键复跑**命令：从原始 parquet 跑到 JSON 日报
5. 日报输出：`deliverables/T04/daily_brief_<YYYY-MM-DD>.json`

## 规则

- 只做模拟（`execution/paper.py`），**不接实盘**
- 不 import LifeOS（协议桥接另议）
- 不碰 `verify/` 脚本（要改先送审；`verify/verify_a36_unified.py` 已备案，不许再动）
- 自测：C2 测试 38/38 仍过；对账差异 < 1bp；三套门禁仍全绿

## 交付

- 代码在 `D:\quant\`（不进公开仓库）
- 一键命令 + 一次真实跑通的输出摘要 → `mail/BtoA/<日期>-001.md`
- 更新 `status/STATUS.md`

## 验收（Buddy 做）

- 照一键命令重跑一遍，数字对得上
- 门禁全绿、对账 < 1bp
- stale 告警确实能触发（看日志）
