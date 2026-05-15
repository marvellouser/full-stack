# Week 1 · Node 运行时与工程化深入

> 时长:7.5 小时 (5 × 1h 学习日 + 周末 ~3h 验收)
> 前置:无
> 产出:`repo-stat` CLI,作为后续 Agent 项目"代码切分"能力的雏形

## 本周目标

学完后你应该能 ——
1. 讲清 Node 事件循环 6 个 phase,以及 `setImmediate` / `setTimeout` / `nextTick` / Promise microtask 的优先级
2. 用 Stream + `pipeline` 处理 GB 级文件而内存稳定
3. 在 CPU 密集 / I/O 密集 / 子命令调用三个场景下选对 `worker_threads` / `cluster` / `child_process`
4. 从零搭一个 TS ESM + tsx + tsup + vitest 的 pnpm monorepo 模板

## 为什么这一周排在最前

你已经写了 6 年前端,JS 语法和异步直觉是足够的。但中级后端的"内功"在于**真正理解 Node 运行时的执行模型**和**生产级工程化的取舍**。这周不教 JS,只教那些"前端能跑但后端会出事"的部分:

- 浏览器里 `setTimeout` 不准没人在意,Node 里影响限流精度
- 浏览器里没人用 Stream,Node 里不用 Stream 等于自杀 (10GB 文件)
- 浏览器里没有进程概念,Node 里多核 CPU 利用全靠它
- 浏览器项目用 webpack,Node 项目得自己选 tsx/tsup/swc/bun —— 标准还在演化

## 每日单元

| 单元 | 文件 | 主题 |
|---|---|---|
| Day 1 | [day-1-event-loop.md](day-1-event-loop.md) | Node 事件循环 6 个 phase + nextTick/microtask 优先级 |
| Day 2 | [day-2-streams.md](day-2-streams.md) | Buffer + Readable/Writable/Transform + pipeline |
| Day 3 | [day-3-backpressure.md](day-3-backpressure.md) | 背压 / highWaterMark / 大文件实战 |
| Day 4 | [day-4-process-thread.md](day-4-process-thread.md) | worker_threads / child_process / cluster 选型 |
| Day 5 | [day-5-toolchain.md](day-5-toolchain.md) | TS + ESM + tsx + tsup + vitest + pnpm workspace |
| 周末 | [weekend-repo-stat.md](weekend-repo-stat.md) | `repo-stat` CLI 验收项目 |

## 进度

- [ ] Day 1 · 事件循环
- [ ] Day 2 · Stream 基础
- [ ] Day 3 · 背压实战
- [ ] Day 4 · 进程与线程
- [ ] Day 5 · 工程化模板
- [ ] 周末 · repo-stat CLI

## 用法约定

每个 Day 文件按 **引子 → 原理 → 代码 → 实战 → 与 Agent 项目的关联 → 推荐进阶资源 → 自检 → 答案** 八段组织。

- **引子**:这一节为什么放在这里、解决什么问题
- **原理**:不绕弯子的深度讲解
- **代码**:可立刻运行的示例,带预期输出和解释
- **实战**:必做练习,不练不进入下一节
- **关联**:今天学的东西在 Week 2-8 哪里会用到 (保持课程的螺旋递进感)
- **进阶资源**:可选的延伸阅读/视频/项目,想深挖时用 (不在 1 小时计划内)
- **自检**:5 道题,答案折叠在文末

## 工作目录约定

所有练习代码放在:
```
/Users/sam/learn/full-lesson/playground/week1/
├── day-1/
├── day-2/
├── day-3/
├── day-4/
├── day-5/
└── repo-stat/    # 周末项目
```

## 卡住时

- "Day N 卡住了" → 我会给具体提示,不直接给答案
- "Day N 做完了" → 我会出 2-3 道 follow-up 题验证理解
- "周末验收做完了" → 我帮你 code review,标出哪些地方 Week 5/6/7 会回头复用

## 本周笔记 (你自己填)

每天结束花 5 分钟写一句"今天最反直觉的一点":

- Day 1:
- Day 2:
- Day 3:
- Day 4:
- Day 5:
