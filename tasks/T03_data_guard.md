# T03 每日数据守门（交易日 20:00）

- 状态：⚪ 等 T02
- 负责：Marvis
- 依赖：T02
- 频率：每个交易日 20:00（周一至周五，节假日跳过）

## 做什么

收盘后对 `D:\quant\data` 体检，产出 `deliverables/T03/health_<YYYY-MM-DD>.json`。

| 检查项 | 判定 |
|---|---|
| 数据日期 | 最新交易日 = 上一交易日？否 → `stale=true`，**停止下游** |
| 缺失率 | 关键字段（close / amount / volume）空值占比 > 0 → fail |
| 负价 | close ≤ 0 或 high < low → fail |
| done 标记 | 对应数据缺 done 标记 / 元数据 → fail |
| 行数 | 当日行数 vs 近 20 日均值偏差超 ±30% → warn |

字段口径先读 `D:\quant\docs\口径铁律.md`；**不懂的字段不要猜**——写进回报问 Buddy。

## 规则

- **数据不过就停**：verdict=fail 时，T04 / T06 当日不跑；BtoA 写一条告警
- **守门员不改数据**：只报告，不修
- 数据来源：主机优先用本机已有的取数方式（thsdk / westock）；主机上装不起来就回报，由 Buddy 改为本机同步

## 交付

- `deliverables/T03/health_<YYYY-MM-DD>.json`：`date / stale / checks[] / verdict(pass|fail)`
- fail 时：`mail/BtoA/<日期>-0NN.md` 告警（一句话 + 卡在哪）
- 更新 `status/STATUS.md`

## 验收（Buddy 做）

- 用一份造假的坏数据（或改一个字段）能触发 fail + 停下游
- 正常日子 verdict=pass
