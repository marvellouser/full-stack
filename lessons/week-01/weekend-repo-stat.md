# 周末验收 · `repo-stat` CLI

> 时长:~3h
> 这是 Week 1 的可交付物,把 Day 1-5 学的所有东西揉到一起

## 1. 项目目标

实现一个命令行工具,扫描任意本地 git 仓库,输出:

```bash
$ repo-stat /path/to/repo

📁 repo-stat /path/to/repo
─────────────────────────────────────────
Total files:        12,847
Total LOC:          1,924,331

By language:
  ts        842,194 LOC   (4,213 files)
  js        612,887 LOC   (2,891 files)
  py        298,442 LOC   (1,204 files)
  go         98,712 LOC     (412 files)
  md         54,310 LOC     (812 files)
  ...

Top 10 largest files:
  1. packages/x/vendor.min.js                12.4 MB
  2. ...

Top 10 most-changed (last 7 days):
  1. src/api/auth.ts                          42 commits
  2. ...

📊 Memory peak: 87 MB
⏱  Elapsed:    4.2s
```

## 2. 硬性要求 (必须满足才算过)

✅ 用 **Day 5 的 monorepo 模板**,结构合理 (至少 `apps/repo-stat` + 一个 `packages/*`)
✅ 扫描一个 10k+ 文件的仓库 (拿你自己最大的项目或 [microsoft/TypeScript](https://github.com/microsoft/TypeScript) clone) **RSS 峰值 < 200MB**
✅ 文件遍历**流式** (`fs.opendir` async iterator 或 `fast-glob` 的 stream 模式),不能 `readdir` 全量加载
✅ 行数统计用 **worker_threads** 并行 (至少 4 worker pool)
✅ git 命令用 **`child_process.spawn` 流式消费**,不能 `exec` 或同步
✅ 用 **`pipeline`** 串接 stream,不用 `.pipe()`
✅ 显示**内存峰值** (`process.memoryUsage().rss`) 和总耗时

## 3. 推荐架构

```
apps/repo-stat/
├── src/
│   ├── index.ts            # CLI 入口,arg parsing,orchestration
│   └── render.ts           # 输出渲染 (ASCII 表格)
├── package.json
├── tsconfig.json
└── tsup.config.ts

packages/scanner/
├── src/
│   ├── walk.ts             # 流式文件遍历 (Readable<FileEntry>)
│   ├── count-loc.ts        # 行数统计 (Transform)
│   ├── language.ts         # 扩展名 → 语言名
│   ├── worker-pool.ts      # worker_threads 池实现 (或用 piscina)
│   └── index.ts
└── package.json

packages/git-helper/
├── src/
│   ├── recent-changes.ts   # spawn git log,流式解析
│   └── index.ts
└── package.json
```

整体数据流:
```
fs.opendir (Readable)
    ↓
filter (.git/, node_modules/ 排除) (Transform)
    ↓
worker pool 分发 (count-loc + 文件 stat)
    ↓
聚合 Writable (累加各语言行数,维护 top-10 堆)
```

并行链:`spawn git log` → 行解析 Transform → 计数 Transform → 取 top-10

## 4. 关键决策点 (你需要自己定的)

### 4.1 文件遍历方案

**选项 A**:自己用 `fs.opendir` 写流式遍历
```js
async function* walk(dir) {
  for await (const dirent of await fs.opendir(dir)) {
    const full = path.join(dir, dirent.name);
    if (dirent.isDirectory()) yield* walk(full);
    else if (dirent.isFile()) yield full;
  }
}
```
优点:零依赖,完全可控
缺点:要自己处理 `.gitignore` / `node_modules` 排除

**选项 B**:用 `fast-glob` 的 stream 模式
```js
import fg from 'fast-glob';
const stream = fg.stream(['**/*'], { ignore: ['node_modules', '.git'], stats: true });
```
优点:成熟、配套 ignore 规则
缺点:多一个依赖

**推荐**:第一版用 A 学练手,跑通后看依赖必要性。

### 4.2 worker pool 实现

**选项 A**:自己写
```ts
class WorkerPool {
  workers: Worker[];
  queue: Task[];
  // ...
}
```
能学到东西,但有些状态机细节 (worker 状态管理、任务取消) 容易写错。

**选项 B**:用 [piscina](https://github.com/piscinajs/piscina)
```ts
import Piscina from 'piscina';
const pool = new Piscina({ filename: './count-loc-worker.js' });
const lines = await pool.run({ filePath });
```
2 行搞定,作者是 Node 核心成员。

**推荐**:先用 piscina 跑通,理解 API 设计。**有时间再自己实现一遍对照**(这才学得最深)。

### 4.3 文件读取在 worker 里还是主线程?

**选项 A**:主线程读文件 → buffer transfer 给 worker → worker 统计
- 利用 transfer 零拷贝,但主线程 I/O 多

**选项 B**:worker 自己开 `createReadStream` 读文件
- 主线程只传文件路径,但 I/O 分散到多个线程 (libuv 线程池就是 4 个,可能并不会更快)

**推荐**:选 B (简单),跑通后用 `perf` 或 `--prof` 测下,真有瓶颈再优化。

### 4.4 git 命令的选择

最近 7 天改动最频繁的文件,git 命令:
```bash
git log --since='7 days ago' --name-only --pretty=format:
```
- `--pretty=format:` (空) 让每个 commit 只输出文件列表
- 输出是: `file1\nfile2\n\nfile3\n...`(commit 之间空行分隔)

或用 `--diff-filter=AM` 限定增删改类型。

`spawn` 而不是 `exec` —— 大仓库这个输出可能几 MB,exec 1MB 限制会爆。

## 5. 提示 (不给答案,自己想)

- **行数统计**:用 `createReadStream` + `readline` 按行读,统计行数 (空行算不算?注释呢?— 自己决定,第一版按"非空行"算就行)
- **worker 间通信成本**:不要每个文件都开关一次 worker,用 pool 复用
- **聚合 top-10**:维护一个最小堆 (size = 10),新元素比堆顶大就替换。手写麻烦,用 `heap-js` 或自己用排序数组凑合
- **避免一次性把所有文件放进数组**:Stream 全程,聚合也是 Writable
- **内存监控**:`setInterval` 每 200ms 记一次 `rss`,`unref()` 避免阻塞退出
- **测试方法**:
  - 小仓库 (这门课的 lessons 目录) 验证正确性
  - 中仓库 (你的某个 React 项目) 验证流程跑通
  - 大仓库 (microsoft/TypeScript clone 或 你 `~/` 下找最大的项目) 验证内存
  - `time node dist/index.js /path` 看耗时

## 6. 提交标准

完成后:
1. 推到 GitHub (新建一个 repo,公开)
2. README 截图:扫一个 10k+ 文件仓库的输出 + RSS 峰值
3. README 写下:你遇到过的 3 个坑、自己最骄傲的一个设计、给后续(Week 5 切代码用的)留的 TODO

## 7. 与后续周次的关联 (你将来会感谢自己花时间做这个)

- **Week 5 · Python tree-sitter 切分服务**:你 worker 里现在统计的是"行数",Week 5 把它扩展成"按函数/类切分代码块"。同样的并行模式 (worker pool 分发文件路径),换个处理函数。
- **Week 6 · Agent 工具 `list_dir` / `read_file`**:repo-stat 里写的文件遍历直接抽出来变成 Agent 的工具实现。
- **Week 7 · 跨进程评测**:你今天用 worker_threads 做进程内并行,Week 7 学跨进程消息队列时,回头对比"什么时候 worker 够,什么时候必须上 MQ"。
- **Week 8 · 容器化**:这个 CLI 可以打 docker image,作为你第一个被部署的 Node 应用,熟悉打包流程。

## 8. Stretch goals (做完基础版还有时间)

- 支持 `--json` 输出格式 (将来给其他工具消费)
- 排除 `.gitignore` 里的文件 (用 `ignore` npm 包解析)
- 显示 top-10 最大**目录** (递归计算目录总大小)
- 加进度条 (用 `ora` 或自己 ANSI):"已扫描 5,432 / ~10,000 files"
- `--watch` 模式:仓库变化时自动重跑 (`chokidar` 监听 `.git/HEAD`)

## 9. 推荐进阶资源

做 repo-stat 时可对照参考:

- 💻 [tokei](https://github.com/XAMPPRocky/tokei) —— Rust 写的代码统计工具,你的简化版可对照它的输出验证准确度
- 💻 [scc](https://github.com/boyter/scc) —— Go 写的同类工具,性能极强,Cloc / Sloccount 的现代继任者
- 💻 [piscina](https://github.com/piscinajs/piscina) —— worker pool 参考实现,Node 核心成员作品
- 💻 [fast-glob](https://github.com/mrmlnc/fast-glob) —— stream 模式遍历文件的事实标准库
- 💻 [simple-git](https://github.com/steveukx/git-js) —— Node 调 git 的封装,看它怎么 spawn 子进程并解析输出
- 📖 [Node 官方 · AbortController](https://nodejs.org/api/globals.html#class-abortcontroller) —— 优雅取消正在跑的 worker / spawn 任务
- 📖 [Github 仓库:nodejs-stream-best-practices](https://github.com/goldbergyoni/nodebestpractices) —— Node 工程最佳实践合集,有 stream / 内存管理章节

## 10. 完成 Checklist

代码层:
- [ ] monorepo 结构清晰,有 README
- [ ] `pnpm dev`、`pnpm build`、`pnpm test`、`pnpm typecheck` 都能跑
- [ ] 至少一个单测 (比如 count-loc 逻辑)

功能层:
- [ ] 输出准确 (跟 `cloc` 或 `tokei` 等成熟工具对比误差 < 5%)
- [ ] 10k+ 文件仓库 RSS < 200MB
- [ ] 耗时合理 (Apple Silicon 上 10k 文件应该 5 秒内)

学习层:
- [ ] 能讲清你为什么选 worker_threads 而不是 child_process
- [ ] 能讲清你的背压在哪里 (哪几段 stream)
- [ ] 知道如果做错了哪些事情会让内存爆

---

做完跟我说一声 "周末验收做完了",发我 GitHub repo 链接或代码片段,我帮你 code review,标出后续会复用的部分,以及 Week 2 开始前需要打磨的点。
