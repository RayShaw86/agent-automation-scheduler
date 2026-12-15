---
name: agent-automation-scheduler
description: Design a multi-agent automation system with a central scheduler, three-store separation, single-writer queues, and verified archiving. Use when dispatching tasks to several AI agents/workers without collisions, duplicate work, or lost results.
---

# Agent Automation Scheduler / 多Agent调度中心

## When to use / 适用
You run several agents, cron jobs, or workers and hit: duplicate tasks, quota collisions, results claimed before verification, files overwritten, no audit trail.
多个Agent/定时任务并行，出现重复派活、额度挤兑、未验收先报完成、文件互覆盖、无审计。

## Core architecture / 核心架构
1. **One scheduler owns dispatch.** Workers never self-assign. The scheduler registers, merges, staggers, wakes on conditions, and collects receipts. / 调度中心统一登记、合并同类需求、同源错峰、条件唤醒、回执验收；执行端不自行接活。
2. **Business objects decide, workers execute.** Each module/agent owns one responsibility and decides what to write; heavy work runs isolated so one slow task never blocks the main line. / 业务对象按职责归位决定写什么，重活隔离到执行端。
3. **Three-store separation.** Scratch store (in-flight), formal store (verified records: money, accounts, customers), diagnostics store (errors, corrections, logs). Reports read only the formal store. / 临时库/正式库/诊断库分离，汇报只读已验收的正式库。
4. **Settings via atomic replace.** Write config to a temp file in the same directory, then rename. Never half-write a live config. / 配置同目录临时文件+原子替换。

## Concurrency rules / 并发规则
- Parallelize: research, learning, drafting, independent checks. / 学习研发巡检可并发。
- Serialize through a single-writer queue: money, account changes, external publishing, anything where order matters. Check version before commit; one in-flight command per queue. / 钱/账号/对外发布走单写队列，先核版本再提交。
- Merge duplicate in-flight requests (same target, same day, same caliber) instead of running them twice. / 同类在途需求合并。
- Stagger same-source calls to respect rate limits and quotas. / 同源错峰防限流。

## Task lifecycle / 任务生命周期
Register → merge/stagger → wake on condition → execute → receipt (done / waiting / failed) → verify → archive.
- A task is complete only after verification, not after execution. / 验收后才算完成。
- Failure releases resources and records the cause; retry with a cap, never infinite. / 失败释放资源、记原因、限次重试。
- No catch-up fabrication: if the system was down, mark the gap; recompute only from stored data. / 停机不补、不编造，缺口如实标注。

## Archive in four steps / 归档四步
1. Read the source. 2. Commit to the formal store. 3. Read back and verify the committed value. 4. Only then clear the scratch source. / 读源→提交→回读核对→清源，核对后才清。

## Honest status / 诚实标注
Mark unfinished modules as paused/pending, consistency limits explicitly (e.g. cross-store writes cannot promise atomicity on power loss). Never present in-flight progress as a finished result. / 未完成明示暂停，一致性边界写清，在途不冒充完成。

## Checklist / 自检清单
- [ ] Every task registered with owner, condition, and receipt format
- [ ] Duplicate-merge and same-source stagger rules defined
- [ ] Single-writer queue for money/accounts/publishing
- [ ] Three stores separated; reports read formal only
- [ ] Archive four steps enforced; config atomic replace
- [ ] Retry caps, failure causes logged to diagnostics

## Disclaimer / 免责声明
Workflow guidance only. No guarantee of income, uptime, or results. You are responsible for your own systems, credentials, and compliance. / 仅提供工作流方法学习，不保证收益或结果；系统、密钥与合规责任自负。
