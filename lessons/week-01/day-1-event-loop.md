# Day 1 · Node 事件循环深度

> 时长:1h (阅读 25 min + 实验 30 min + 自检 5 min)

## 1. 引子

你在浏览器写了 6 年 React,`setTimeout` / `Promise.then` / `queueMicrotask` 的执行顺序你比谁都熟。但 Node 服务端的事件循环和浏览器**不是同一套实现**,有几个关键差别,如果不知道会写出微妙 bug。

举个真实场景:你在 Node 后端实现一个滑动窗口限流,用 `setTimeout(release, 1000)` 在 1 秒后释放令牌。压测时发现高并发下令牌释放慢了几百毫秒,有的请求被错误限流。原因不是代码 bug,而是你以为的 1000ms 在 Node 事件循环里**至少**是 1000ms,且如果 poll phase 有大量 I/O 在排队,timer phase 会被推迟。这是浏览器开发者不会遇到的陷阱。

今天的目标:把 Node 事件循环的执行模型彻底搞清,后续 Week 4 (BullMQ 限流) 和 Week 6 (Agent stream 转发) 不会再有"诡异"的时序问题。

## 2. 原理:Node 事件循环的全貌

Node 事件循环不是**一个队列**,而是 **6 个 phase (阶段)** 按固定顺序循环执行:

```
   ┌───────────────────────────┐
┌─>│           timers          │  setTimeout / setInterval 到期回调
│  └─────────────┬─────────────┘
│  ┌─────────────┴─────────────┐
│  │     pending callbacks     │  上一轮残留的系统级 callback
│  └─────────────┬─────────────┘
│  ┌─────────────┴─────────────┐
│  │       idle, prepare       │  Node 内部用,无视
│  └─────────────┬─────────────┘
│  ┌─────────────┴─────────────┐
│  │           poll            │  I/O 完成的 callback;无 I/O 时阻塞等
│  └─────────────┬─────────────┘
│  ┌─────────────┴─────────────┐
│  │           check           │  setImmediate 回调
│  └─────────────┬─────────────┘
│  ┌─────────────┴─────────────┐
└──┤      close callbacks      │  socket.on('close'), stream.on('close')
   └───────────────────────────┘
```

要记住的关键事实:

1. **每个 phase 都有自己独立的回调队列**,只跑该队列里的回调
2. **每个 callback 执行完之后**,会清空两个特殊队列:
   - `process.nextTick` 队列 (先)
   - Promise microtask 队列 (后)
3. 跑完一轮 6 个 phase 算一个 **tick**

> ⚠️ 历史变化:Node 10 及之前,两个队列在"整个 phase 跑完后"才清空。Node 11+ 改成"**每个 callback 之间都清**",以对齐浏览器行为。本课程基于 Node 20+,所有时序分析都按 Node 11+ 模型。如果你在网上看到老资料说"phase 结束才清",那是 Node 10 时代的旧描述。

浏览器只有一个宏任务队列 + 一个微任务队列。Node 把宏任务**按来源拆成 6 个队列**,加上 nextTick 独立优先队列 —— 这是核心差别。

## 3. 代码实验 1:setTimeout vs setImmediate

直觉上 `setTimeout(fn, 0)` 在 timers phase 跑,`setImmediate(fn)` 在 check phase 跑。timers 在 check 之前,所以 setTimeout 应该总是先?

跑跑看:

```js
// playground/week1/day-1/exp1.mjs
setTimeout(() => console.log('timeout'), 0);
setImmediate(() => console.log('immediate'));
```

跑 10 次:
```bash
for i in {1..10}; do node exp1.mjs; done
```

你会看到**输出顺序不稳定**,有时 timeout 在前,有时 immediate 在前。

### 为什么?

`setTimeout(fn, 0)` 内部最少是 **1ms**(Node 实现)。脚本从启动到第一次进入 timers phase 有个准备时间,这个时间是否超过 1ms 决定了输出顺序:

- 准备时间 < 1ms:进 timers phase 时 timer 还没到期 → 跳过 → 走到 check phase → setImmediate 先执行 → 下一轮 timers phase → setTimeout 后执行 → **顺序:immediate, timeout**
- 准备时间 > 1ms:进 timers phase 时 timer 已到期 → setTimeout 先执行 → 然后 check phase → setImmediate 后执行 → **顺序:timeout, immediate**

你的电脑、负载、Node 版本都会影响这个 1ms 边界。所以脚本顶层这俩谁先**不可预测**。

## 4. 代码实验 2:I/O 上下文里顺序稳定了

```js
// playground/week1/day-1/exp2.mjs
import fs from 'node:fs';

fs.readFile('./exp2.mjs', () => {
  setTimeout(() => console.log('timeout'), 0);
  setImmediate(() => console.log('immediate'));
});
```

跑 10 次,**永远是 immediate 在前,timeout 在后**。

### 为什么?

`fs.readFile` 的 callback 在 **poll phase** 触发。poll phase 之后下一个 phase 是 **check** —— 所以 setImmediate 一定先跑。然后绕回 timers phase,setTimeout 后跑。

### 结论 (拿走就用)

**在 I/O callback 内要"下一轮立即执行"时,用 `setImmediate` 而不是 `setTimeout(fn, 0)`** —— 顺序稳定,语义清晰。`setTimeout(fn, 0)` 在脚本顶层的行为是不可预测的。

## 5. 原理:process.nextTick + Promise microtask

`nextTick` 和 `Promise.then` 都**不属于任何 phase**,它们是 phase 之间的"插队队列"。

精确顺序 (Node 11+):

1. 当前 callback 跑完 (或者主同步代码跑完)
2. **先清空 nextTick 队列**(全部跑完,期间新增的 nextTick 也要清)
3. **再清空 Promise microtask 队列**
4. 才继续下一个 callback (或进入下一 phase)

跑这段:
```js
// playground/week1/day-1/exp3.mjs
setTimeout(() => console.log('timeout'), 0);
setImmediate(() => console.log('immediate'));
process.nextTick(() => console.log('nextTick'));
Promise.resolve().then(() => console.log('promise'));
console.log('sync');
```

输出固定的前三行:
```
sync           ← 同步代码先跑
nextTick       ← 同步代码完后,先清 nextTick
promise        ← 再清 microtask
... (timeout 和 immediate 顺序不稳定)
```

### 浏览器对比

- 浏览器**没有** `process.nextTick`,只有 microtask
- 浏览器的 `queueMicrotask(fn)` 等价于 `Promise.resolve().then(fn)`
- Node 也有 `queueMicrotask`,行为和浏览器一致 (microtask 队列)
- Node 的 `process.nextTick` **优先级比 microtask 还高**,是 Node 独有的

### 一个常见误区

很多人以为 `process.nextTick` 就是"下一个 tick 执行" —— 不是,它是"**当前 phase 立即结束后、下一 phase 之前**"。比"下一个 tick"早得多。

如果你要的真是"下一个 tick" (让事件循环跑一圈再回来),用 `setImmediate`。

## 6. nextTick 饥饿陷阱

因为 nextTick 在每个 phase 之间都要被清空,如果一个 nextTick callback 又调度一个 nextTick:

```js
// 危险!不要在真实代码这么写
function loop() {
  process.nextTick(loop);
}
loop();
setTimeout(() => console.log('timer never fires'), 100);
```

这段代码会让事件循环**永远卡在 nextTick 队列清理上**,timers / poll / check 全都进不去 —— I/O 不响应,定时器不触发,服务器假死。

业务代码不会直接写这种递归,但**库代码里链式 nextTick + 边界条件没处理好**就可能出现。Node 内部代码 (Stream 实现里的某些事件触发) 用了 nextTick,所以你写 Transform / Writable 实现时要警觉。

**经验**:业务代码用 `queueMicrotask` 或 `setImmediate`,几乎用不到 `process.nextTick`。后者主要给框架/库作者用,用来确保"事件触发在异步上下文里"(避免同步抛错破坏调用约定)。

## 7. 实战练习 (30 min)

新建工作目录:
```bash
mkdir -p /Users/sam/learn/full-lesson/playground/week1/day-1
cd /Users/sam/learn/full-lesson/playground/week1/day-1
```

### 练习 1:预测输出 (10 min)

不要先跑,自己分析下面这段会输出什么顺序:

```js
// exp4.mjs
console.log('A');

setTimeout(() => {
  console.log('B');
  process.nextTick(() => console.log('C'));
  Promise.resolve().then(() => console.log('D'));
}, 0);

setImmediate(() => {
  console.log('E');
  process.nextTick(() => console.log('F'));
});

process.nextTick(() => console.log('G'));
Promise.resolve().then(() => console.log('H'));

console.log('I');
```

写下你的预测,跑一遍,对照差异。如果错了,回到 §3-§5 再看一次。

(答案见文末 §11)

### 练习 2:复现一次 nextTick 饥饿 (10 min)

写一段代码,用 nextTick 递归调度,**让一个 100ms 后的 setTimeout 永远不触发**。然后改一行代码 (把 `process.nextTick` 换成 `setImmediate`),让 setTimeout 能正常触发。理解前后差别。

### 练习 3:I/O 上下文里的稳定顺序 (10 min)

写一段代码,在 `fs.readFile` callback 里同时调度 `setTimeout(fn, 0)` 和 `setImmediate(fn)`,跑 20 次确认 immediate 永远在前。然后**把 readFile 换成 setImmediate**(也就是从 poll 上下文换到 check 上下文),再跑 20 次,观察顺序是否还稳定 (会发现仍稳定,但具体顺序变了)。思考为什么。

## 8. 与 Agent 项目的关联

今天学的几处在后续直接用到:

- **Week 4 · BullMQ 限流**:理解 `setTimeout` 在事件循环里的真实精度,选对滑动窗口的实现 (Redis 时间戳 vs 本地 setTimeout)
- **Week 6 · Agent streamText 转发**:LLM SSE 流到 Node,再转发给前端 SSE,中间用到 `queueMicrotask` 控制刷新节奏
- **Week 7 · 跨服务通信**:实现"超时 + 重试"时,setTimeout 不准会导致重试时机偏差,用 `performance.now()` 校准

## 9. 推荐进阶资源

想再深挖事件循环 (按优先级排序):

- 📺 [Bert Belder · "Everything You Need to Know About Node.js Event Loop"](https://www.youtube.com/watch?v=PNa9OMajw9w) — NodeConf EU 2016,Node 核心贡献者的 30 分钟演讲,看完抵半本书
- 📖 [Node 官方 · Don't Block the Event Loop](https://nodejs.org/en/learn/asynchronous-work/dont-block-the-event-loop) — 生产环境哪些操作会卡死事件循环,以及怎么测延迟
- 📖 在 [blog.insiderattack.net](https://blog.insiderattack.net) 搜 "New Changes to Timers and Microtasks in Node v11" — 详细讲 Node 11 行为变化的前因后果
- 📖 [Node 官方 · The Node.js Event Loop](https://nodejs.org/en/learn/asynchronous-work/event-loop-timers-and-nexttick) — §2 必读的官方文档,深入再读一遍
- 🔧 [libuv 文档](https://docs.libuv.org/) — 事件循环的 C 实现在 libuv,想看底层从这里入

## 10. 自检题

回答完再看答案 (§11):

1. 为什么 `setTimeout(fn, 0)` 实际不是 0ms?最少是多少?
2. `process.nextTick` 和 `queueMicrotask` 的优先级关系是什么?哪个先?
3. 在 `fs.readFile` 的 callback 里调度 `setTimeout` 和 `setImmediate`,哪个先?为什么?
4. nextTick 饥饿是什么?业务代码什么时候要担心这个?
5. 浏览器和 Node 在事件循环上最大的两个差异是什么?

## 11. 答案

<details>
<summary>展开</summary>

**练习 1 输出**:
```
A    ← 同步
I    ← 同步
G    ← nextTick (优先级最高)
H    ← microtask
E 或 B 不稳定 (timeout vs immediate 在顶层不稳)
... 假设 B 先(timer 已到期):
B
C    ← B 内部的 nextTick,B 结束后立刻清
D    ← B 内部的 promise,nextTick 清完后清
E
F    ← E 内部的 nextTick
```
或者 E 先:
```
A, I, G, H, E, F, B, C, D
```

**自检答案**:

1. Node 实现 `setTimeout` 最小延迟为 **1ms** (历史是 4ms,后来改为 1)。如果你传 0,会被规整成 1。
2. `nextTick` 优先级高于 `queueMicrotask`/`Promise.then`。nextTick 队列先清空,microtask 队列后清空。
3. `setImmediate` 先。fs.readFile callback 在 poll phase,poll → check (setImmediate) → 下一轮 timers (setTimeout)。
4. nextTick 在每个 phase 间清空,如果链式递归会让事件循环永远停在清 nextTick 上,I/O 全部饥饿。业务代码自己不会写,但写 Stream / EventEmitter 自定义实现时可能踩到。
5. (1) 浏览器一个宏任务队列,Node 6 个 phase 分队列;(2) Node 有 `process.nextTick`,浏览器没有 (优先级高于 microtask)。

</details>
