---
name: agent-automation-scheduler
description: Design a multi-agent automation system with a central scheduler, direct-entry bypasses, three-store separation, single-writer queues with known bottlenecks, and verified archiving. Use when dispatching tasks to several AI agents/workers without collisions, duplicate work, or lost results. v2
---

# Agent Automation Scheduler v2 / 多Agent调度中心

## When to use / 适用
Several agents, cron jobs, or workers collide: duplicate tasks, quota squeezes, "done" claimed before verification, files overwritten, no audit trail.
多个Agent/定时任务并行，重复派活、额度挤兑、未验收先报完成、文件互覆盖、无审计。

## Core architecture / 核心架构
1. **Scheduler owns background dispatch — not everything.** It registers, merges identical in-flight demand, staggers same-source calls, checks time window/dependency/eligibility/resource admission, wakes on conditions, supports cancel/recovery, and collects receipts (done / waiting / failed / resource released), then decides retry or next run from the actual result. User queries, help, manual checks, and third-party API requests use **direct entries that bypass the scheduler**; drawing that boundary is part of the design. / 调度中心管后台登记、合并、错峰、准入、条件唤醒、撤销恢复与回执；用户直查、帮助、手动检查、第三方API走直达入口绕过调度，边界判定本身是设计。
2. **Number modules by responsibility, watch reused numbers.** A mature design may reuse one number across layers (e.g. scheduler vs market-data service, chart session vs view query). Always state which object you mean. / 按职责编号，警惕跨层同编号，派活注明指哪个对象。
3. **Business objects decide, workers execute.** Each module owns one responsibility and decides what to write; compute/fetch/projection and persistence run in isolated workers. Display data and execution data are different channels — never execute on display quotes. / 业务对象决定写什么，计算与读写隔离到Worker；展示数据与执行数据分通路。
4. **Three-store separation.** Scratch store (in-flight), formal store (verified records), diagnostics store (errors/corrections/logs), plus settings file. Readers read **committed results only** — committed scratch snapshots are readable; uncommitted in-flight data is not. / 临时/正式/诊断三库+设置文件；只读已提交结果，不读在途未提交。
5. **Settings via atomic replace.** Publish an effective config version; the scheduler recomputes affected schedules. / 配置原子替换发布生效版本，调度重算排期。
6. **Generation guard.** When a user switches context (symbol, page, task), bump a generation counter; stale results from the old generation must not write back. / 上下文切换核代次，旧结果不回写。

## Target vs current state / 目标与现行
Label every mechanism: target / current / to-build / proposed / undecided. A review diagram is not a shipped system. Known-bottleneck honesty: if some writes still run synchronously on the main thread, or two modules share one command queue (head-of-line blocking: the first queued command can stall the other store), write that down instead of claiming full isolation. / 每项机制标注目标/现行/待补/拟改/待确认；主线程同步写、共享队列队头阻塞等瓶颈如实写，不冒充全隔离。

## Concurrency rules / 并发规则
- Parallelize: independent targets, research, drafting, checks; archive and account maintenance may run in parallel. Concurrency is bounded by worker capacity and same-source rate limits. / 独立目标可并发，受执行端容量与同源限流约束。
- Merge duplicate in-flight requests (same target, same day, same caliber). / 同类在途合并。
- Serialize: same-target snapshot version check before commit; same-batch fund/quota allocation in order; same-account ledger in one transaction; single exclusive channel (e.g. one audio channel). / 同目标核版本、同批按序分配、同账一笔事务、独占通道串行。
- Single-writer per store: two write transactions to the same store queue for the write lock even for different tables; different stores may write in parallel; cross-store atomicity needs drain-then-single-connection commit and still cannot promise power-loss atomicity across files. / 同库文件级单写，异库可并发，跨库先排空再单连接提交，断电原子性不承诺。
- Money/account/publishing single-writer queue is our added mapping of this pattern — with its head-of-line cost stated. / 钱/账号/发布单写是本Skill的落地映射，队头阻塞代价一并写明。

## Task lifecycle / 任务生命周期
Register → merge/stagger → admit → wake on condition → execute → receipt → verify → archive.
- Complete only after verification. / 验收后才算完成。
- Failure releases resources and records the cause; the scheduler reschedules from the actual result. Retry caps/backoff are our added rule — set them explicitly. / 失败释放资源记原因；限次重试为自加规则，须明示。
- No catch-up fabrication for raw feeds missed while down; recompute only from stored data, mark gaps. / 原始数据停机不回补，缺口标注。

## Archive in four steps / 归档四步
1. Read source. 2. Commit per item to formal store. 3. Read back committed values. 4. Only then clear the source. Note who actually triggers archiving in the current system — it may differ from the target diagram. / 读源→逐项提交→回读核对→清源；归档实际唤醒方与目标图出入要标注。

## Honest status / 诚实标注
Paused means paused; to-build means not built; unknown auth on a local API means do not assume it is safe. Never present in-flight progress as a finished result. / 暂停/待补明示；本地API鉴权未知不假设安全；在途不冒充完成。

## Checklist / 自检清单
- [ ] Scheduler boundary drawn: background vs direct entries
- [ ] Module numbers unambiguous across layers
- [ ] Duplicate-merge, stagger, capacity/rate-limit admission defined
- [ ] Committed-only reads; generation guard on context switch
- [ ] Single-writer per store; cross-store procedure and limits stated
- [ ] Target/current/to-build labels on every mechanism; bottlenecks named
- [ ] Archive four steps; config atomic replace; diagnostics separate

## Disclaimer / 免责声明
Workflow guidance only, distilled and rewritten from studied material; not a copy of any product. No guarantee of income, uptime, or results. You are responsible for your own systems, credentials, and compliance. / 仅提供工作流方法学习，原创改写蒸馏，不保证收益或结果；系统、密钥与合规责任自负。
