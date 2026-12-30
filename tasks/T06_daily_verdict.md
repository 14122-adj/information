# T06 每日判决 + 简报（交易日 21:00）

- 状态：⚪ 等 T04
- 负责：Marvis
- 依赖：T04（T03 / T05 同日跑完）
- 频率：每个交易日 21:00

## 产出

### 1. `deliverables/T06/verdict_<YYYY-MM-DD>.json`

```json
{
  "date": "2026-12-30",
  "data_guard": "pass",
  "s1_pipeline": "pass",
  "report_ingest_ready": true,
  "signals_used": [],
  "warnings": [],
  "notes": ""
}
```

- `data_guard`: pass | fail（来自 T03）
- `s1_pipeline`: pass | fail | na（来自 T04）
- `report_ingest_ready`: true | false（来自 T05）
- 字段拿不到就写 `null` 并在 `notes` 说明原因——**不许编**

### 2. `deliverables/T06/daily_brief_<YYYY-MM-DD>.md`（一页，给人看）

固定四节：

1. **今日数据健康**：stale？缺失？异常项
2. **模拟盘**：净值、当日盈亏、回撤、对账差异（bp）
3. **今日信号与判决**：有用 / 没用 / 未跑；三口径 + 基准（若 T04 有计划）
4. **异常与待人工确认**

### 3. 任一 fail：`mail/BtoA/` 单独告警

一句话：哪一步、卡在哪、等谁。

## 规则

- 数字必须来自当日实际输出，不许手写、不许拍脑袋
- 每条结论要么有数、要么写"未知 + 原因"

## 验收（Buddy 做）

- json 字段齐全、类型正确
- brief 四节齐全，数字能对上 T03/T04/T05 产出
