# Day 4 · 进程与线程

> 时长:1h (阅读 25 min + 实战 30 min + 自检 5 min)

## 1. 引子

"Node 是单线程"这话只对了一半。

**真相**:Node 主线程 (运行你 JS 代码的那个) 是单线程,事件循环也跑在它上面。但 Node 自带:
- **libuv 线程池** (默认 4):处理文件 I/O、DNS、加密等阻塞操作
- **V8 GC 线程**:垃圾回收
- **worker_threads** (Node 12+ 稳定;10.5+ 实验性):你显式开的 JS 工作线程
- **child_process**:子进程
- **cluster**:多进程复用一个端口

所以 Node 可以充分利用多核 —— 但前提是你得**正确选型**:CPU 密集任务用什么?I/O 密集用什么?调外部命令用什么?

今天讲清这三种"并行"机制的边界,周末 repo-stat 项目里你要用 worker_threads 并行扫文件 + child_process 调 git。

## 2. 原理:三种并行机制对比

| | `cluster` | `worker_threads` | `child_process` |
|---|---|---|---|
| 隔离粒度 | 进程 | 线程 (同进程 V8 isolate) | 进程 |
| 启动开销 | 大 (~50ms) | 中 (~10ms) | 大 (~50ms) |
| 通信开销 | 大 (IPC + 序列化) | 小 (transfer 可零拷贝) | 大 (IPC + 序列化) |
| 共享内存 | 否 | 是 (SharedArrayBuffer) | 否 |
| 崩溃影响 | 隔离 | 整个进程挂 | 隔离 |
| 典型场景 | 多核 HTTP 服务 | CPU 密集 JS 任务 | 调外部命令 / 跑独立程序 |

## 3. 原理:cluster — 历史地位 + 现状

`cluster` 是 Node 自带的多进程方案,fork 多个子进程**共享同一个监听端口**:
```js
import cluster from 'node:cluster';
import { availableParallelism } from 'node:os';

if (cluster.isPrimary) {
  for (let i = 0; i < availableParallelism(); i++) cluster.fork();
} else {
  // 每个 worker 跑这段,共享 3000 端口
  http.createServer(...).listen(3000);
}
```

OS 内核负责 accept 连接的负载均衡 (Linux 默认 round-robin,Windows 共享 socket)。

**现状**:现代项目几乎不直接用 cluster,有更好的替代:
- **PM2 cluster 模式**:用 PM2 包装,自带重启、日志、零停机部署
- **容器副本 + 反向代理**:每个容器一个 Node 进程,K8s/Nginx 做负载均衡 —— 这是云原生标准
- **Bun / Deno**:运行时自带 worker 池

了解 cluster 的存在就行,本课程不深入。

## 4. 原理:worker_threads — 真正的多线程

worker_threads 在**同一进程内**开多个 V8 isolate,每个 isolate 有独立的 JS heap + 事件循环,但**共享原生模块和 SharedArrayBuffer**。

主线程:
```js
// playground/week1/day-4/main.mjs
import { Worker } from 'node:worker_threads';

const worker = new Worker(new URL('./worker.mjs', import.meta.url), {
  workerData: { start: 0, end: 1_000_000 },
});

worker.on('message', (result) => {
  console.log('got result:', result);
});

worker.on('error', (err) => console.error(err));
worker.on('exit', (code) => console.log('worker exited:', code));
```

worker:
```js
// playground/week1/day-4/worker.mjs
import { parentPort, workerData } from 'node:worker_threads';

let sum = 0;
for (let i = workerData.start; i < workerData.end; i++) sum += i;

parentPort.postMessage(sum);
```

### 通信:transfer vs structured clone

`postMessage(value)` 默认会**结构化克隆** —— 深拷贝传递。大对象代价大。

`postMessage(value, [transferList])` 可以**转移所有权** —— 零拷贝,但传送后原线程不能再用:
```js
const buf = new ArrayBuffer(1024 * 1024);
worker.postMessage({ buf }, [buf]);   // buf 被转移
// 现在主线程 buf.byteLength === 0
```

可以 transfer 的:`ArrayBuffer`、`MessagePort`、`ReadableStream`、`WritableStream`、`TransformStream`。

### SharedArrayBuffer:真正的共享内存

```js
const shared = new SharedArrayBuffer(1024);
const view = new Int32Array(shared);
worker.postMessage(shared);  // 不需要 transferList,本来就是共享
// 主线程和 worker 都能读写同一份内存

// 多线程读写需要 Atomics 保证一致性
Atomics.add(view, 0, 1);
```

**少用**。SharedArrayBuffer 的用例非常窄 (Web Worker 风格的并发数据结构),大多数 JS 业务场景不需要,且并发数据结构很容易写错。

### 什么时候用 worker_threads

✅ **CPU 密集 JS 计算**:大数组排序、加密、压缩、AST 解析
✅ **想要主线程响应不阻塞**:HTTP 服务跑 worker,主线程继续接请求

❌ **I/O 密集**:Node 主线程异步 I/O 已经够好,开 worker 反而增加开销
❌ **少量短任务**:启动 worker (10ms) 比任务本身还慢
❌ **需要进程隔离 (崩溃不影响主进程)**:worker 崩了整个进程挂,要隔离用 child_process

### worker pool 模式

实战中很少一次性开一堆 worker,更多是用**池**:N 个常驻 worker,任务排队分发。手写不难,但有现成库 [piscina](https://github.com/piscinajs/piscina) (作者就是 Node 核心成员),Week 5 我们会对比"用 piscina vs 自己写"。

## 5. 原理:child_process — 子进程

`child_process` 起一个全新的进程,可以是任何可执行文件 (不止 Node)。

三个核心 API:

### `spawn(command, args, options)` — 通用,流式

```js
import { spawn } from 'node:child_process';

const child = spawn('git', ['log', '--pretty=format:%h %s', '-n', '20'], {
  cwd: '/Users/sam/some-repo',
});

child.stdout.on('data', (chunk) => process.stdout.write(chunk));
child.stderr.on('data', (chunk) => process.stderr.write(chunk));
child.on('exit', (code) => console.log('exit', code));
```

stdout / stderr 都是 Readable,可以 pipe / pipeline。这是处理**大输出**的正确方式。

### `exec(command, callback)` — 一次性,buffer

```js
import { exec } from 'node:child_process';

exec('git log --oneline -n 20', { cwd: '/path' }, (err, stdout, stderr) => {
  console.log(stdout);
});
```

把所有 stdout 缓存在内存里给你。**默认 maxBuffer 1MB,超出抛错**。只适合小输出的一次性命令 (查个 git 版本号、读个环境变量)。

调外部命令处理大输出 → **必须用 spawn**。

### `fork(modulePath, args, options)` — Node 专用

`fork` 是 `spawn` 的特化,专门 fork 另一个 Node 模块,自动建立 IPC channel:
```js
const child = fork('./worker.mjs');
child.send({ task: 'compute', n: 100 });
child.on('message', (result) => console.log(result));
```

比 worker_threads 重 (独立进程),但**隔离更好** —— 子进程崩了不影响父进程。

**worker_threads vs fork 选型**:
- 短小 CPU 任务 + 大量通信 → worker_threads (轻、共享内存可选)
- 长时间运行 + 想要崩溃隔离 + 通信不频繁 → fork

## 6. 实战练习 (30 min)

```bash
mkdir -p /Users/sam/learn/full-lesson/playground/week1/day-4
cd /Users/sam/learn/full-lesson/playground/week1/day-4
```

### 练习 1:worker_threads 并行 hash (15 min)

任务:计算 1 到 1e8 的某种简单 hash 累加 (比如 `sum += (i * 2654435761) >>> 0`),对比:
- 单线程串行
- 4 个 worker 平分区间并行

要求:
- 用 `performance.now()` 测时间
- 主线程 fork 4 个 worker,每个跑 25M 范围,收集结果汇总
- 比较两者耗时

预期:并行约是串行的 1/3 ~ 1/4 (有 worker 启动开销 + 协调开销)。

提示骨架:
```js
// main.mjs
import { Worker } from 'node:worker_threads';
import { performance } from 'node:perf_hooks';

function runWorker(start, end) {
  return new Promise((resolve, reject) => {
    const w = new Worker(new URL('./hash-worker.mjs', import.meta.url), {
      workerData: { start, end },
    });
    w.on('message', resolve);
    w.on('error', reject);
  });
}

const N = 100_000_000;
const t = performance.now();
const results = await Promise.all([
  runWorker(0, N/4),
  runWorker(N/4, N/2),
  runWorker(N/2, N*3/4),
  runWorker(N*3/4, N),
]);
console.log('parallel:', performance.now() - t, 'ms', 'sum:', results.reduce((a,b)=>a+b, 0));
```

### 练习 2:spawn git log 流式读取 (10 min)

任务:用 spawn 调 `git log --since='7 days ago' --name-only --pretty=format:` 流式读取输出,统计每个文件出现次数,输出 top 10。

要求:
- **流式**,不要 `exec` 一次性吞
- 用 Day 2 的行解析 Transform 把 chunk 切成行
- pipeline 串起来

这段代码周末 repo-stat 项目直接复用。

提示:
```js
import { spawn } from 'node:child_process';
import { pipeline } from 'node:stream/promises';
import { Transform } from 'node:stream';

const git = spawn('git', ['log', '--since=7 days ago', '--name-only', '--pretty=format:'], {
  cwd: process.argv[2] ?? process.cwd(),
});

const counts = new Map();

await pipeline(
  git.stdout,
  /* TODO: 行解析 Transform */,
  /* TODO: 计数 Transform */,
  /* TODO: sink (写一个 Writable 啥也不输出,只收数据) */,
);

console.log([...counts.entries()].sort((a,b) => b[1]-a[1]).slice(0, 10));
```

### 练习 3:故意让 worker 崩,观察 (5 min)

在 worker 里写 `throw new Error('boom')`,看主线程会发生什么。然后改用 `fork` 跑同样的崩溃代码,对比差异。

理解为什么"崩溃隔离"是 fork (child_process) 而不是 worker_threads 的优势。

## 7. 与 Agent 项目的关联

- **周末 repo-stat**:文件读取并行用 worker_threads,git 命令用 child_process spawn 流式读
- **Week 4 BullMQ worker**:每个任务可能 fork 独立进程做 tree-sitter (Python 端的 worker),用 child_process 模式
- **Week 5 Python 切分服务**:对应到 Python 的 multiprocessing,概念完全一致 (GIL 让 Python 多线程在 CPU 密集场景没用,必须多进程),你今天学的选型逻辑直接迁移

## 8. 推荐进阶资源

- 📖 [Node 官方 · Worker threads](https://nodejs.org/api/worker_threads.html) —— 完整 API reference,resourceLimits / SharedArrayBuffer / MessageChannel 详细参数都在这里
- 💻 [piscina](https://github.com/piscinajs/piscina) —— 业界标杆 worker pool,作者是 Node 核心成员。源码不长 (< 2000 行),通读一遍学到的东西比看 10 篇博客多
- 📖 [Node 官方 · Child process](https://nodejs.org/api/child_process.html) —— spawn / exec / fork / execFile 的完整说明,stdio 配置选项很多
- 📖 [Don't Block the Event Loop · CPU-intensive tasks](https://nodejs.org/en/learn/asynchronous-work/dont-block-the-event-loop) —— 何时把 CPU 密集移出主线程的决策框架
- 📺 在 YouTube 搜 "James Snell worker threads" —— Node 核心成员讲 worker_threads 内部
- 📖 [Bryan Cantrill · "Debugging Node.js in Production"](https://www.youtube.com/results?search_query=bryan+cantrill+debugging+node) —— 不直接讲 worker,但讲多进程 Node 的运维问题极有启发

## 9. 自检题

1. CPU 密集任务用 worker_threads 还是 child_process?为什么?
2. `worker_threads` 之间默认是 copy 还是 transfer 数据?
3. `exec` 和 `spawn` 处理 git log 大量输出时哪个会出问题?为什么?
4. worker 抛 unhandled error,主线程会怎样?fork 出来的子进程崩呢?
5. 什么时候用 `SharedArrayBuffer`?它的代价是什么?

## 10. 答案

<details>
<summary>展开</summary>

1. 优先 worker_threads。同进程内,启动开销小,通信成本低 (尤其大 buffer 可 transfer 零拷贝)。child_process 适合"需要崩溃隔离"或"调用非 Node 程序"。
2. 默认 **structured clone** (深拷贝)。要零拷贝得显式传 transferList,且仅限可 transfer 的对象 (ArrayBuffer / MessagePort / Stream)。SharedArrayBuffer 不需要 transfer 本来就共享。
3. `exec` 默认 maxBuffer 1MB,大仓库 git log 会超限抛错。`spawn` stdout 是 Readable,流式消费,无上限。处理大输出**只能** spawn。
4. worker 抛 unhandled error → 默认主线程进程退出 (worker 是同进程内的)。除非主线程注册 `worker.on('error', ...)`。fork 的子进程崩溃只是子进程退出,父进程通过 `child.on('exit', code)` 知道,不受影响。
5. 真正需要多线程**共享数据结构** (比如并发计数器) 时用,配合 `Atomics`。代价:并发数据结构容易写错,且 Spectre 漏洞后浏览器需要 COOP/COEP 头,Node 没这个限制但生态库少。日常 99% 场景不用。

</details>
