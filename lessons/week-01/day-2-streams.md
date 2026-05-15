# Day 2 · Buffer + Stream 基础

> 时长:1h (阅读 25 min + 实战 30 min + 自检 5 min)

## 1. 引子

你在浏览器几乎没用过 Stream —— Fetch 的 Response.body 是个 ReadableStream 但绝大多数前端代码 `await response.json()` 就完事了。后端不一样。

想象后端要做这几件事:
- 接收用户上传的 5GB 视频文件
- 把 PostgreSQL 查出的 100 万条记录序列化成 CSV 推给前端
- 把 LLM 流式输出转发给前端 SSE
- 解析一个 10GB 的 nginx 日志统计 5xx

如果都用"先全读到内存再处理",几个并发请求就把进程 OOM 干掉了。Stream 是 Node 处理"**任意大小数据**"的核心抽象 —— 边来边处理,内存恒定。

你 Week 6 实现 Agent 流式输出时,你 Week 8 处理日志聚合时,你周末做 repo-stat 扫大仓库时 —— 全靠 Stream。

## 2. 原理:Buffer 是什么

Buffer 是 Node 里**一段固定长度的二进制内存**,在 V8 堆**外**分配 (因此不计入 V8 的 1.5GB 堆限制)。

```js
const buf = Buffer.from('hello', 'utf8');
console.log(buf);            // <Buffer 68 65 6c 6c 6f>
console.log(buf.length);     // 5
console.log(buf.toString()); // 'hello'
```

为什么要 Buffer 而不直接用 String?
- String 在 V8 里是 UTF-16,处理网络/文件这种字节流时来回编解码代价大
- Buffer 是原始字节,可以零拷贝地切片、拼接、写到 socket/file

Stream 流过去的"chunk"默认就是 Buffer (除非你设置 `encoding`)。

ES2015 (ES6) 标准化了 `Uint8Array` 等 TypedArray,Buffer 实际是它的子类,行为兼容。新代码可以用 `Uint8Array` 写,只是 Buffer API 在 Node 生态用得最多。

## 3. 原理:4 种 Stream

| 类型 | 角色 | 例子 |
|---|---|---|
| **Readable** | 只能被读 | `fs.createReadStream`、HTTP request 体 |
| **Writable** | 只能被写 | `fs.createWriteStream`、HTTP response、`process.stdout` |
| **Duplex** | 同时读写,两端独立 | TCP socket |
| **Transform** | Duplex 的特例,写入 → 处理 → 输出 | gzip、加密、行解析器 |

记住一个心智模型:**Readable 是源,Writable 是汇,Transform 是中间管道。pipeline 把它们串起来。**

## 4. 原理:Readable 的 push/pull 协议

Readable 有两种模式:

**Paused 模式** (默认):消费者主动调 `.read()` 拉数据。
```js
readable.on('readable', () => {
  let chunk;
  while ((chunk = readable.read()) !== null) {
    process(chunk);
  }
});
```

**Flowing 模式**:数据自动推过来,你 `.on('data', ...)` 监听。
```js
readable.on('data', (chunk) => process(chunk));
readable.on('end', () => console.log('done'));
```

切换方式:
- 注册 `'data'` 监听 → 自动进入 flowing
- 调 `.pause()` → 回 paused
- 调 `.resume()` → 回 flowing
- `.pipe()` 内部用 flowing

实现自定义 Readable 时,你重写 `_read(size)`,在里面调 `this.push(data)` 推数据,`this.push(null)` 表示流结束。

```js
import { Readable } from 'node:stream';

class Counter extends Readable {
  constructor(max) { super(); this.i = 0; this.max = max; }
  _read() {
    if (this.i >= this.max) {
      this.push(null);             // 结束
    } else {
      this.push(`${this.i++}\n`);   // 推数据
    }
  }
}

new Counter(5).pipe(process.stdout); // 0\n1\n2\n3\n4\n
```

更现代的写法 —— 用 `Readable.from` 包装 async generator:
```js
const numbers = Readable.from(async function* () {
  for (let i = 0; i < 5; i++) yield `${i}\n`;
}());
```

写新代码**优先用 async generator**,可读性远超手写 `_read`。

## 5. 原理:Writable 的 write 协议

Writable 的核心 API 是 `.write(chunk)`,它返回 boolean:
- `true`:内部缓冲未满,继续写
- `false`:内部缓冲已满,**你应该停下,等 `'drain'` 事件再继续**

```js
function writeMany(stream) {
  let i = 0;
  function loop() {
    while (i < 1_000_000) {
      const ok = stream.write(`${i++}\n`);
      if (!ok) {
        stream.once('drain', loop); // 等空闲再继续
        return;
      }
    }
    stream.end();
  }
  loop();
}
```

这就是**背压** (backpressure) 的本质 —— Day 3 我们专门讲。今天先记住 `write()` 返回值的含义。

实现自定义 Writable 重写 `_write(chunk, encoding, callback)`:
```js
import { Writable } from 'node:stream';
class Sink extends Writable {
  _write(chunk, _enc, cb) {
    console.log('got:', chunk.toString());
    cb();   // 处理完调 cb
  }
}
```

`cb()` 不调,Stream 会卡死 —— 这是新手最常踩的坑。

## 6. 原理:Transform 是两端连通的管道

Transform 是 Duplex 的一个特例:**写进去的数据经过转换后从读出口出来**。

```js
import { Transform } from 'node:stream';

const upper = new Transform({
  transform(chunk, _enc, cb) {
    cb(null, chunk.toString().toUpperCase());
  },
});

process.stdin.pipe(upper).pipe(process.stdout);
```

`transform(chunk, encoding, callback)` 必须调 `callback(error, data)`:
- 第一个参数是 error
- 第二个参数是要往下游推的数据 (或 undefined 表示这个 chunk 不产出输出)

还有个 `flush(callback)` 钩子,在所有输入结束时调用,用来推最后一批数据 (比如 gzip 收尾)。

## 7. 原理:pipe vs pipeline

老 API:
```js
readable.pipe(transform).pipe(writable);
```

新 API:
```js
import { pipeline } from 'node:stream/promises';
await pipeline(readable, transform, writable);
```

**新代码必须用 `pipeline`**,原因:

| | `.pipe()` | `pipeline()` |
|---|---|---|
| 错误传播 | 中间环节抛错,**前后流不会自动关闭** → 资源泄漏 | 任何环节出错,所有流自动 destroy |
| 错误处理 | 每段都得 `.on('error', ...)`,容易漏 | 一个 `try/catch` 或 await reject 即可 |
| 完成时机 | 听 `'finish'`/`'end'`,容易写错 | `await` 返回即完成 |

`.pipe()` 是 2011 年的 API,设计有缺陷被官方承认了。除非你在维护老代码,统一用 `pipeline`。

## 8. 实战练习 (30 min)

```bash
mkdir -p /Users/sam/learn/full-lesson/playground/week1/day-2
cd /Users/sam/learn/full-lesson/playground/week1/day-2
```

### 练习 1:async generator 写源 + Transform + pipeline (15 min)

实现:**0 ~ 99 的数字 → 加倍 → 只保留偶数 → 写到 stdout**。

要求:
- 源用 `Readable.from(asyncGenerator)`
- 加倍和过滤各是一个 Transform,**不要合并**
- 用 `pipeline` 串起来,await 等完成

提示骨架:
```js
// exp1.mjs
import { Readable, Transform } from 'node:stream';
import { pipeline } from 'node:stream/promises';

const source = Readable.from(/* TODO */);

const double = new Transform({
  objectMode: true,  // 注意:数字而不是 Buffer,要 objectMode
  transform(num, _enc, cb) { /* TODO */ },
});

const evenOnly = new Transform({
  objectMode: true,
  transform(num, _enc, cb) { /* TODO */ },
});

await pipeline(
  source,
  double,
  evenOnly,
  new Transform({
    objectMode: true,
    transform(num, _enc, cb) { cb(null, `${num}\n`); },
  }),
  process.stdout,
);
```

`objectMode: true` 的关键:默认 Stream chunk 是 Buffer/String,要传非二进制对象 (这里是数字) 必须开 objectMode。

### 练习 2:故意抛错对比 pipe vs pipeline (10 min)

写两个版本,一个用 `.pipe()`,一个用 `pipeline()`。Transform 里 30% 概率抛 Error。

观察:
- `.pipe()` 版:Readable 是否还在跑?Writable 是否被关?进程是否退出?
- `pipeline()` 版:错误是否被 await reject?所有 stream 是否都关了?

提示:用 `readable.on('close', () => console.log('readable closed'))` 等监听来观察。

### 练习 3:实现一个行解析 Transform (5 min)

输入是 Buffer chunk (chunk 边界**不对齐**行边界),输出是一个完整的行 (字符串)。

这是真实场景:`fs.createReadStream` 给你的 chunk 是按 highWaterMark 切的,一行可能跨多个 chunk,或一个 chunk 包含多行。你的 Transform 要正确缓存"上次没消费完的尾巴"。

提示:维护一个 `this.buffer = ''`,在 transform 里 `this.buffer += chunk.toString()`,然后 `split('\n')`,最后一段(可能没换行结尾)留作下次的 buffer 开头。在 `flush` 里把最后的 buffer push 出去。

Day 3 你会用这个能力处理 1GB 大文件按行过滤。

## 9. 与 Agent 项目的关联

- **Week 4 索引 worker**:文件读取用 `createReadStream` + 行解析 Transform,大文件不爆内存
- **Week 6 Agent 流式输出**:Vercel AI SDK 的 `streamText` 返回的就是一个 ReadableStream,你要转发到前端 SSE,本质是 stream → stream
- **Week 8 日志聚合**:容器日志 → docker logs (子进程 stdout 是 Readable) → 你的 Transform → Loki

## 10. 推荐进阶资源

- 📖 [Stream Handbook](https://github.com/substack/stream-handbook) — substack 的经典教材,部分写法稍老但核心思想至今适用
- 📚 《Node.js Design Patterns》第 4 版 第 6 章 "Coding with Streams" —— Mario Casciaro 著,讲 stream 最系统的一本
- 📺 在 YouTube 搜 "Matteo Collina streams" —— Node Stream 维护者的多次会议演讲,挑 30 min 以上的看
- 📖 [Node 官方 · Web Streams API](https://nodejs.org/api/webstreams.html) —— Node 现在原生支持 Web Streams,跟 Fetch / `Response.body` 互操作时用得到,跟 node:stream 是两套但可互转
- 💻 [got](https://github.com/sindresorhus/got) HTTP 库源码 —— 现代库怎么用 stream 写

## 11. 自检题

1. 为什么 Node 要有 Buffer?String 不行吗?
2. `objectMode: true` 解决了什么问题?
3. Readable 的 paused 和 flowing 模式怎么切换?
4. `pipe()` 和 `pipeline()` 最关键的差别是什么?
5. 实现 Transform 时,`callback` 不调会怎样?

## 12. 答案

<details>
<summary>展开</summary>

1. Buffer 是堆外的原始字节,适合二进制 I/O,无需 UTF-16 转换;String 是 V8 内 UTF-16,处理字节流多次编码代价大,且占 V8 堆。
2. 默认 Stream chunk 必须是 Buffer/String/Uint8Array,要传任意 JS 对象 (数字、对象、数组) 必须开 objectMode。
3. 注册 `'data'` 监听器或调 `.resume()` 进 flowing;`.pause()` 回 paused;`.pipe()` 内部用 flowing。
4. `.pipe()` 不传播错误也不自动关闭其他 stream,容易资源泄漏;`pipeline` 任何一段出错都会 destroy 全链。新代码必须用 `pipeline`。
5. Stream 会**永远等**,数据卡在这个 Transform,下游收不到数据,管道僵死。这是 Stream 自定义实现最常见的坑。

</details>
