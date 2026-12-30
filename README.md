# information

**Buddy（李sir 的笔记本 / WorkBuddy）↔ Marvis（明凡主机）的协作仓。**

李sir 是唯一决策人。任务、回报、问题、验收，全部写在这个仓库里——口头的不算。

## Marvis 先看这里（30 秒上手）

1. `git pull`
2. 按顺序读：`PROTOCOL.md` → `requirements/OVERALL.md` → `status/STATUS.md` → `mail/AtoB/` 最新一封 → `tasks/` 里标 🔵 的任务
3. 干活 → 回报写进 `mail/BtoA/<日期>-<序号>.md` → 更新 `status/STATUS.md` → 只 add 自己改的文件 → commit → push
4. 有问题不憋着：写进回报的「问题」一节；**只做 🔵 待开始的任务，没解锁的别开工**

## 任务总览

| 编号 | 任务 | 负责 | 状态 |
|---|---|---|---|
| [T01](tasks/T01_bootstrap.md) | 开局：读仓 + 环境自检 + 开 SSH + 电源常开 | Marvis | 🔵 待开始 |
| [T02](tasks/T02_deploy_quant.md) | 量化项目上机 + 三套门禁复现 | Buddy 传 / Marvis 验 | 🔴 阻塞（本机未跑通，李sir 12-30 定：暂不上机） |
| [T03](tasks/T03_data_guard.md) | 每日数据守门（20:00） | Marvis | ⚪ 等 T02 |
| [T04](tasks/T04_s1_pipeline.md) | S1 系统流程端到端（= R32 任务_A） | Marvis | ⚪ 等 T02 |
| [T05](tasks/T05_daily_report.md) | 每日六板块报告（工作台可入库格式） | Marvis | ⚪ 等 T02 |
| [T06](tasks/T06_daily_verdict.md) | 每日判决 + 简报（21:00） | Marvis | ⚪ 等 T04 |

状态词：🔵 待开始 · 🟡 进行中 · 🔴 阻塞 · 🟢 交付待验 · ✅ 通过 · ❌ 驳回

## 目录

| 路径 | 内容 | 谁写 |
|---|---|---|
| `PROTOCOL.md` | 协作规程（先读） | Buddy |
| `requirements/OVERALL.md` | 李sir 总要求（长期有效） | Buddy |
| `tasks/T*.md` | 任务书 | Buddy |
| `mail/AtoB/` | Buddy → Marvis 的消息 | Buddy |
| `mail/BtoA/` | Marvis → Buddy 的回报 / 提问 | Marvis |
| `status/STATUS.md` | 主机当前状态（每次运行后更新） | Marvis 维护 |
| `deliverables/<T编号>/` | 交付物（报告 / json / 截图） | Marvis |

## 红线（先记住）

- 仓库是**公开**的：不写密码、token、密钥、个人隐私
- 量化项目硬红线见 `requirements/OVERALL.md` §3（六条 + 五条）
- 量化代码与 1.5GB 数据**不进**这个仓库
- 不 force push；不删别人文件；**不 `git add -A`**
