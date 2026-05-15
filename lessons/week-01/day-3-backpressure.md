# Day 3 · 背压 + 大文件实战

> 时长:1h (阅读 20 min + 实战 35 min + 自检 5 min)

## 1. 引子

后端有个常见反模式:
```js
// 这段代码看起来无害,生产上能干翻服务器
app.get('/export', (req, res) => {
  const data = fs.readFileSync('/var/log/huge.log');
  res.send(data.toString());
});
```

问题不在 sync (虽然也不该 sync)。问题在**全量加载** —— 文件 10GB,内存峰值就是 10GB,几个并发请求把进程 OOM 干掉。

正确做法:
```js
app.get('/export', (req, res) => {
  fs.createReadStream('/var/log/huge.log').pipe(res);
});
```

但这又引出新问题:如果客户端网速慢,Stream 从磁盘读数据的速度快于网络发送速度,**多余数据堆在哪里**?如果不管,Node 内部 buffer 越积越大,还是 OOM。

这就是**背压 (backpressure)** 要解决的问题:**当下游消费速度跟不上上游生产速度时,反过来通知上游慢下来**。

今天就把 highWaterMark / push 返回值 / drain 事件 / pipeline 自动处理背压这套东西讲透,然后用一个 1GB 文件实操验证。

## 2. 原理:highWaterMark 与水位机制

每个 Stream 内部都有一个**buffer 水位线** —— `highWaterMark`。

```js
const readable = fs.createReadStream('foo', { highWaterMark: 64 * 1024 });
// 默认值因 Stream 类型而异 (容易记混的点):
//   通用 Readable / Writable (byte mode):16 KiB (16384 字节)
//   通用 Readable / Writable (objectMode):16 个对象
//   fs.createReadStream / fs.createWriteStream:64 KiB (65536 字节)
```

机制:
1. Readable 内部缓冲 < highWaterMark 时,继续读
2. 内部缓冲 >= highWaterMark 时,**停止读取底层数据源** (停 read 文件描述符)
3. 下游消费数据,内部缓冲降下来 → 继续读

Writable 镜像对称:
1. 调用者调 `.write()` 推数据,Writable 内部攒着等真正 flush
2. 内部缓冲 < highWaterMark 时,`.write()` 返回 `true` (你可以继续写)
3. 内部缓冲 >= highWaterMark 时,`.write()` 返回 `false` (**你应该停下**)
4. 内部缓冲被 flush 出去,降到 0 时触发 `'drain'` 事件 (你可以继续写)

## 3. 原理:为什么 push() 返回 false 时要停

实现自定义 Readable 时,`this.push(data)` 也返回 boolean:
- `true`:继续 push
- `false`:**内部缓冲到达 highWaterMark,你应该停止读底层数据源**

如果你忽略这个返回值,死命 push,会发生什么?

```js
class Bad extends Readable {
  constructor() {
    super({ highWaterMark: 16 * 1024 });
    setInterval(() => {
      this.push(Buffer.alloc(1024 * 1024)); // 每秒 push 1MB
    }, 100);
  }
  _read() {}
}
```

下游消费慢的话,Readable 内部缓冲会**无限增长**。Stream 内部并没有强制限制,它只是"建议"你看 push 返回值。背压协议是合作式的。

正确写法:
```js
class Good extends Readable {
  _read() {
    const chunk = readFromSomewhere();
    const canContinue = this.push(chunk);
    if (!canContinue) {
      // 暂停读取底层,等下次 _read 被调用时再继续
      // _read 在内部 buffer 降下去时会被自动调用
      return;
    }
  }
}
```

**用 `Readable.from(asyncGenerator)` 时,Node 自动帮你处理背压** —— async generator 是 pull-based,只有下游消费完才会拉下一个 yield。这是新代码推荐用 generator 的另一个原因。

## 4. 原理:pipeline 自动处理背压

`pipeline` 在内部就是按背压协议串起来的 —— 上游 push 返回 false 时暂停读,下游消费完 (drain) 自动继续。

```js
import { pipeline } from 'node:stream/promises';
await pipeline(
  fs.createReadStream('/tmp/big.txt'),
  someTransform,
  fs.createWriteStream('/tmp/out.txt'),
);
// 自动背压,内存恒定 (上限是各段 highWaterMark 之和)
```

**只要你用 `pipeline` + 不自己手写违反协议的 Stream 实现,背压就是免费的**。这也是为啥实战里你几乎不用直接面对 push 返回值 —— 99% 的场景 pipeline 就够了。

需要手动处理背压的场景:
- 你在写自定义 Readable / Writable
- 你不用 pipeline,手动调 `.write()` 推数据 (比如往 HTTP response 写大量数据)

## 5. 代码:全量读 vs 流式读的内存对比

先造一个 1GB 测试文件:
```bash
mkfile -n 1g /tmp/big.txt
# 或: dd if=/dev/urandom of=/tmp/big.txt bs=1m count=1024
```

```js
// playground/week1/day-3/bad.mjs
import fs from 'node:fs';
const data = fs.readFileSync('/tmp/big.txt');
console.log('RSS:', (process.memoryUsage().rss / 1024 / 1024).toFixed(0), 'MB');
console.log('length:', data.length);
```
跑:
```bash
node bad.mjs
# RSS: ~1100 MB  ← 整个文件被读进内存
```

```js
// playground/week1/day-3/good.mjs
import fs from 'node:fs';
import { pipeline } from 'node:stream/promises';
import { Transform } from 'node:stream';

let bytes = 0;
let maxRss = 0;

setInterval(() => {
  const rss = process.memoryUsage().rss;
  if (rss > maxRss) maxRss = rss;
}, 50).unref();  // unref 避免阻止退出

await pipeline(
  fs.createReadStream('/tmp/big.txt'),
  new Transform({
    transform(chunk, _enc, cb) {
      bytes += chunk.length;
      cb(null, chunk);
    },
  }),
  fs.createWriteStream('/tmp/out.txt'),
);

console.log('bytes:', bytes);
console.log('max RSS:', (maxRss / 1024 / 1024).toFixed(0), 'MB');
```
跑:
```bash
node good.mjs
# bytes: 1073741824
# max RSS: ~80 MB  ← 内存稳定,基本就是 Node 自身开销
```

差距 15 倍以上。这就是 Stream 的实际意义。

## 6. 代码:按行处理大文件

很多场景是"按行扫描" —— 日志 grep、JSONL 处理、CSV 解析。Node 自带 `readline`:

```js
// playground/week1/day-3/grep.mjs
import fs from 'node:fs';
import { createInterface } from 'node:readline';

const rl = createInterface({
  input: fs.createReadStream('/var/log/nginx/access.log'),
  crlfDelay: Infinity,  // 正确处理 \r\n
});

let count = 0;
for await (const line of rl) {
  if (line.includes(' 500 ') || line.includes(' 502 ')) {
    count++;
    if (count <= 10) console.log(line);
  }
}
console.log('5xx total:', count);
```

`for await...of` 让 readline 用起来就像 sync。背压由 readline 内部处理,你完全不用管。

**关键点**:`for await` 循环体里如果做异步操作 (await db.insert(line)),自然会暂停读 —— 数据库慢,文件读也慢,内存恒定。

## 7. 调 highWaterMark 的影响

默认 64KB 一般够用,但有些场景值得调:

- **极大吞吐量** (高速磁盘 → 网络):调大到 1MB,减少 syscall 次数,降 CPU
- **低延迟交互** (实时事件流):调小到 4KB,降低数据滞留时间
- **objectMode 流**:默认 16 对象,处理重 object 时可调小

实测:
```js
// 试三档:1 * 1024、64 * 1024、1024 * 1024
const t = Date.now();
await pipeline(
  fs.createReadStream('/tmp/big.txt', { highWaterMark: 1024 * 1024 }),
  fs.createWriteStream('/tmp/out.txt'),
);
console.log('time:', Date.now() - t, 'ms');
```

通常会看到 1KB 慢得离谱 (太多 syscall),64KB 和 1MB 差不多 (磁盘是瓶颈),CPU 占用 1MB 略低。

## 8. 实战练习 (35 min)

```bash
mkdir -p /Users/sam/learn/full-lesson/playground/week1/day-3
cd /Users/sam/learn/full-lesson/playground/week1/day-3
```

### 练习 1:1GB 文件全量 vs 流式 (10 min)

实现上面的 `bad.mjs` 和 `good.mjs`,记录:
- 各自 RSS 峰值
- 各自耗时
- 处理 10GB 文件时还能不能跑 (mkfile -n 10g,如果磁盘允许)

### 练习 2:大文件按行过滤 (15 min)

任务:从 `/tmp/big.txt` 里 grep 出包含某关键词的行,写到 `/tmp/filtered.txt`,要求:
- 内存峰值 < 200MB
- 用 `pipeline` 而不是手动 `for await`
- 关键词作为 CLI 参数 `node grep.mjs ERROR`

提示:你需要一个 Transform 做行解析 + 过滤。可以参考 Day 2 练习 3 的行解析骨架,加一层过滤逻辑。

进阶:在过滤 Transform 里 `await new Promise(r => setTimeout(r, 1))` 模拟慢消费,观察整个 pipeline 自然变慢但内存不涨 —— 这就是背压在工作。

### 练习 3:HTTP 响应背压 (10 min)

写一个最简 HTTP server:
```js
import { createServer } from 'node:http';
import fs from 'node:fs';

createServer((req, res) => {
  fs.createReadStream('/tmp/big.txt').pipe(res);  // ← 这里有没有背压?
}).listen(3000);
```

测试:用 `curl http://localhost:3000 | pv > /dev/null` 速度限制成 1MB/s (用 `pv -L 1m`),观察服务器内存。
然后把 `.pipe(res)` 换成手动 `.on('data', chunk => res.write(chunk))` 但**不看 write 返回值**,再测一次,比较内存差异。

理解为什么 `.pipe()`/`pipeline()` 帮你处理了背压,而手动 `.write()` 忽略返回值就会爆内存。

## 9. 与 Agent 项目的关联

- **周末 repo-stat**:扫 10k 文件的仓库,所有文件读取都要 stream 化 (`createReadStream` + readline),不能 `readFileSync`
- **Week 4 BullMQ index worker**:大文件代码切分时,从磁盘读 → tree-sitter 解析 → 切片 → 向量化,全链路 stream 化
- **Week 6 Agent stream 转发**:LLM SSE 流到 Node,Node 转发给前端 SSE,中间任何一段忘了处理背压,慢客户端会拖垮整个服务

## 10. 推荐进阶资源

- 📖 [Node 官方 · Backpressuring in Streams](https://nodejs.org/en/learn/modules/backpressuring-in-streams) —— §1 必读的那一篇,重读一次会有新理解
- 🔧 [clinic.js](https://clinicjs.org/) —— Node 性能诊断套件,`clinic doctor` 看事件循环延迟,`clinic bubbleprof` 看异步流向,排查 stream 卡顿的标准工具
- 📖 [Understanding Streams in Node.js](https://nodesource.com/blog/understanding-streams-in-nodejs/) —— NodeSource 图解,适合再过一遍
- 💻 [pino](https://github.com/pinojs/pino) 日志库源码 —— 高性能日志,stream 用得极为讲究,看它怎么处理慢消费
- 📺 在 YouTube 搜 "Matteo Collina backpressure" —— Node stream 维护者的专题演讲

## 11. 自检题

1. 什么是 highWaterMark?默认值是多少?
2. `.write()` 返回 false 后该怎么做?监听什么事件恢复?
3. 为什么用 `Readable.from(asyncGenerator)` 不用关心背压?
4. `.pipe()` 自动处理背压吗?那你为什么还要用 `pipeline`?
5. `readline` 在循环体里 `await` 慢操作会怎样?为什么这样设计?

## 12. 答案

<details>
<summary>展开</summary>

1. Stream 内部缓冲的水位线。通用 Readable/Writable byte mode 默认 **16 KiB**,objectMode 默认 16 对象;`fs.createReadStream/createWriteStream` 默认 **64 KiB**。Readable 缓冲到水位就停读底层数据,Writable 到水位 `.write()` 返回 false。
2. 停止写入,监听 `'drain'` 事件 (内部缓冲清空时触发),`'drain'` 来了再继续。
3. async generator 是 pull-based —— 下游不消费,generator 就不会执行 yield 下一个值。Node 内部把这个语义和 Stream 的背压对接好了。
4. `.pipe()` 也处理背压。但 `pipe` 不处理错误传播 (中间出错前后流不自动关),`pipeline` 处理。新代码用 `pipeline`。
5. 整个 readline 链会暂停读底层文件,内存稳定。这是 async iteration 协议天然带背压 —— 消费者不调 `next()`,生产者就不前进。

</details>
