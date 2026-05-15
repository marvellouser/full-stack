# 全栈进阶课程 · 8 周 / 60 小时

> 学员画像:6 年前端 (React/Next),Node 有基础但不深,有架构经验
> 目标:能独立承担中级后端工程师工作 + 数据/AI 集成方向 + 够用的运维能力
> 节奏:每天 1 小时,每周 ~7.5 小时,2 个月

## 设计原则

1. **跳过你已经会的**:JS/TS 语法、HTTP 协议、异步、工程化、Git、模块化 —— 这些前 6 年已经积累,课程不重复。
2. **Node 走深,Python 够用**:Node 占 ~55%(主语言+企业级框架+Agent 主控),Python 占 ~25%(代码切分/批量向量化),其余 20% 是数据库/中间件/运维。
3. **主线项目贯穿 8 周**:每周的学习内容都直接落到同一个项目上,8 周累计出一个可上线的真实 Agent。
4. **学一项,用一项**:每周末有一个 2-3 小时的小验收,不通过不进入下周。

---

## 主线项目 · Code Onboarding Agent

**一句话**:多仓库代码探索 Agent。自然语言问代码库任何问题,Agent 用工具迭代式探索 (search/grep/read_file/git_log) 后给出**带文件路径和行号**的有依据回答。

### 技术选型 (已确认)

- **AI SDK**:Vercel AI SDK (TS/Node 一等公民,工具调用 + 流式 + 类型安全)
- **模型**:DeepSeek-V3 或 Qwen-Max,两者都 OpenAI 兼容,通过 AI SDK 的 `@ai-sdk/openai-compatible` 接入。最终模型选型在 Week 6 对比后决定 (留接口可切换)。
- **代码切分**:tree-sitter (Python 端做,生态最成熟)
- **向量库**:pgvector (Postgres 自带扩展,免运维额外服务)

### 为什么选这个项目

- Next.js 前端聊天 UI 几乎零成本,焦点彻底落到后端 Agent
- 涵盖完整后端能力 (CRUD + 鉴权 + 异步任务 + 多仓库权限 + 限流)
- 训练**真正的 Agent** 而非朴素 RAG (工具调用、多轮决策、可观测) —— 数据/AI 方向最值钱的能力
- Node 业务/Agent 主控 + Python 数据/切分服务,服务拆分自然
- 学完即自己日常工具,有持续迭代动力;开源版本作品集含金量高

### 最终架构

```
Next.js 前端 (Chat UI + 仓库管理)
   ↓
NestJS API (Vercel AI SDK Agent / 仓库 / 鉴权)
   ├─→ Postgres + pgvector (代码块 + 对话 + 评测)
   ├─→ Redis           (缓存 / 限流 / 会话状态)
   └─→ Redis Stream / BullMQ
            ↓
       Python FastAPI (tree-sitter 切分 / 批量 embedding / 增量索引)
            ↓
       Postgres (写入 chunk)
```

### Agent 工具集 (Week 6 全部实现)

| 工具 | 用途 |
|---|---|
| `search_code(query)` | pgvector 语义检索,返回 top-k 代码块 |
| `grep(pattern, path?)` | 精确文本搜索 |
| `read_file(path, range?)` | 读文件指定行 |
| `list_dir(path)` | 列目录 |
| `git_log(path?)` | 历史变更 |
| `git_blame(file, line)` | 某行作者/commit |

---

## Week 1 · Node 运行时与工程化深入

**为什么先学这个**:你写过 Node,但多半没系统理解过事件循环、流、进程模型 —— 中级后端的"内功"。

**主题**
- 事件循环 / libuv / 微任务宏任务在 Node 里的实际表现
- Stream 与 Buffer:大文件、管道、背压
- 进程与线程:cluster、worker_threads、child_process 的边界
- TS + ESM 现代工程化模板 (tsx / tsup / vitest)
- 包管理:pnpm workspace、依赖解析、lockfile 调试

**资源**
- Node.js 官方文档 Stream 和 Event Loop 章节 (必读)
- 视频:Node.js Event Loop in Depth (Bert Belder 经典演讲)

**周末验收 (2h)**:写一个 CLI,扫描一个本地 git 仓库,流式统计:总文件数、各语言行数、最大的 10 个文件、最近一周改动最频繁的 10 个文件。要求大仓库 (10k+ 文件) 也能跑且内存稳定。**这是 Agent 切分能力的最简版,Week 5 会重写成 tree-sitter 智能切分。**

---

## Week 2 · NestJS + REST API + 项目骨架

**为什么是 NestJS**:国内外大厂 Node 后端的事实标准,模块化/DI/装饰器/分层 —— 与企业项目和你已有的架构经验天然契合。

**主题**
- NestJS 核心:Module / Controller / Provider / DI 容器
- 中间件 / 守卫 / 拦截器 / 管道的区别和场景
- DTO + class-validator
- 分层架构:Controller → Service → Repository
- REST 资源设计 + OpenAPI / Swagger 自动生成
- 鉴权:JWT vs Session,refresh token 设计,密码哈希
- 错误处理与统一响应格式

**资源**
- NestJS 官方文档 (Overview + Techniques 两部分)
- Microsoft API guidelines (REST 设计参考)

**周末验收 (3h)**:搭起 Onboarding Agent 的 NestJS 骨架:
- 用户注册/登录/JWT 鉴权,refresh token 机制
- `Workspace` 概念分隔多人/多团队权限
- `POST /repos` 接 Git URL 入参 (先只入库,真正 clone 留到 Week 4)
- `POST /chat` 占位接口,先返回 mock 流式响应
- 完整 Swagger 文档

---

## Week 3 · PostgreSQL + Prisma + pgvector

**为什么是 Postgres**:综合最强,JSON/全文检索/向量(pgvector)都能干,Agent 项目正好用到。

**主题**
- 关系建模 / 范式 / 反范式权衡
- 索引:B-tree / Hash / GIN 用在什么场景
- 事务隔离级别 (READ COMMITTED vs REPEATABLE READ),什么时候会脏读/不可重复读/幻读
- 锁:行锁 / 表锁 / 死锁排查
- Prisma 实战 (TS 友好,社区主流)
- N+1 问题与 `include` / DataLoader
- EXPLAIN ANALYZE 实战:慢查询定位
- pgvector 扩展:HNSW vs IVFFLAT 索引,distance operator

**资源**
- 《Designing Data-Intensive Applications》第 2、7 章
- Prisma 官方教程
- Use The Index, Luke 网站 (索引必修)
- pgvector README

**周末验收 (3h)**:为项目设计完整数据模型,Prisma 迁移建表:
- `User / Workspace / Repo / File / CodeChunk (含 embedding vector(1536) 列) / Conversation / Message / Eval(Week 7 用)`
- 启用 pgvector,给 `CodeChunk.embedding` 建 HNSW 索引
- 手动塞 ~50 个 mock chunk 进库,写 `POST /search` 接口跑通 top-k 检索 (cosine 距离)
- 至少有 3 个有意义的业务索引,用 EXPLAIN 验证生效

---

## Week 4 · Redis + 任务队列 + 增量索引雏形

**主题**
- Redis 五大数据结构 + 实际场景 (String/Hash/List/Set/ZSet)
- 缓存模式:Cache-Aside / Read-Through / Write-Behind
- 三大典型问题:穿透 / 击穿 / 雪崩 + 解法
- 分布式锁 (SETNX / Redlock 争议)
- 限流 (滑动窗口 / 令牌桶) 用 Redis 实现
- BullMQ:Node 任务队列首选,job options / 重试 / 死信
- Redis Stream:跨语言消息队列 (Week 7 给 Python 用)

**资源**
- Redis 官方 commands 文档
- BullMQ 官方文档
- 文章:Caching Best Practices (AWS Builder's Library)

**周末验收 (3h)**:实现仓库索引异步链路 (Node 单边版,Python 在 Week 5 接入):
- `POST /repos` 后入 BullMQ 队列
- worker 拉队列 → `git clone` 到本地缓存目录 → 按文件简单切分 (Week 5 替换为 tree-sitter) → mock embedding (Week 6 接 DeepSeek/Qwen) → 写入 pgvector
- embedding 缓存 (相同 content hash 不重复算)
- 索引接口限流 (一个用户 10 分钟最多 3 个仓库)

---

## Week 5 · Python 速成 + FastAPI + tree-sitter

**这是切换语言的一周,要快**

**主题**
- 语法 1 日通:对比 TS 学,重点抓不同 (装饰器/生成器/with/上下文管理器/魔术方法)
- 类型注解 + mypy (TS 直觉直接迁移)
- 包管理:`uv` (新一代,推荐) ,虚拟环境
- FastAPI:路由 / Pydantic / 依赖注入 / 异步
- SQLAlchemy 2.0 异步用法 (类比 Prisma)
- tree-sitter:多语言 AST 解析、按函数/类切分,处理 TS / Python / Go
- 测试:pytest + httpx

**资源**
- 《Fluent Python》第 2 版"数据模型"章节 (只读这一章,够用)
- FastAPI 官方教程 (到 Dependencies 即可)
- tree-sitter 官方文档 + tree-sitter-languages 包

**周末验收 (3h)**:Python 索引服务上线:
- 监听 Redis Stream 上的"index repo"消息
- 用 tree-sitter 智能切分 (TS/JS/Py/Go 至少 2 种语言,按函数和类为单位)
- 调一个 embedding API (DeepSeek 或 Qwen,先调通)
- SQLAlchemy 写入 Postgres 的 `code_chunk` 表
- 跟 Week 4 的简单切分对比,同样问题下检索质量应有可见提升

---

## Week 6 · Vercel AI SDK + Agent 工具调用 · 整门课的高潮

**目标**:把前 5 周积累的能力集成成一个真 Agent。

**主题**
- Vercel AI SDK 核心:`generateText` / `streamText` / `generateObject` / `tool`
- 接入 DeepSeek / Qwen:用 `@ai-sdk/openai-compatible`,配 `baseURL` + `apiKey`,适配两家字段差异
- 模型选型对比:DeepSeek-V3 (推理 / 价格) vs Qwen-Max (中文长上下文);Agent 主控用推理强的,工具内嵌的小任务可降配。**评测后定型并写到项目 README。**
- 用 Zod 定义工具 schema:`search_code` / `grep` / `read_file` / `list_dir` / `git_log` / `git_blame`
- `maxSteps` 多轮工具循环,理解 stop reason、finish reason
- 流式输出 + 工具调用流式回传到前端 (`useChat` hook 配合)
- Prompt 工程:System prompt 设计、工具描述写法、强制引用文件:行号、避免幻觉
- 上下文管理:历史压缩、工具结果截断、避免上下文爆炸

**资源**
- Vercel AI SDK 官方文档 (Foundations + Tools and Tool Calling 必看)
- 文章:Anthropic "Building effective agents" (思想通用)
- DeepSeek / Qwen 官方 API 文档 (确认 OpenAI 兼容字段差异)

**周末验收 (3h)**:Agent MVP 跑通 ——
- 前端聊天界面问 "鉴权逻辑在哪",Agent 经 search → read_file → 可能再 grep 后,**流式**输出带文件路径和行号的答案
- 至少能正确回答 3 个真实问题 (针对你自己用 Next.js 写的某个项目)
- 工具调用过程在前端可见 (展开能看到 Agent 调了什么工具、参数、结果)

---

## Week 7 · 服务通信 + 分布式基础 + Agent 评测

**主题**
- 完整跨语言通信:Node ↔ Python 通过 Redis Stream / RabbitMQ (二选一深入)
- 同步通信:REST vs gRPC,什么时候上 gRPC
- 分布式核心问题:幂等 / 重试 / 超时 / 补偿 / 分布式事务 (Saga 简介)
- 可观测性三件套:Logs / Metrics / Traces
- 结构化日志 + correlation id 跨服务追踪 (Pino + structlog)
- **Agent 评测**:golden question 集、LLM-as-judge、retrieval@k、回归基线 (这是从"玩具"到"产品"的分水岭)

**资源**
- 《Designing Data-Intensive Applications》第 8、11 章
- 文章:Idempotency in REST APIs (Stripe blog)
- Anthropic 关于 Agent 评测的文章

**周末验收 (3h)**:
- Node ↔ Python 全链路:索引/重索引/查询都跑通,失败重试 + 幂等 + 跨服务 trace id 串起来
- 建评测集:10 个 golden questions + 期望命中的关键文件
- 跑 Agent 自动评分 (LLM-as-judge + retrieval@k),结果入 `Eval` 表
- 形成回归基线,后续改 prompt / 工具实现都能跑评测看进步还是回退

---

## Week 8 · 上线 + 运维 + LLM 可观测性

**主题**
- Linux 关键技能:ps / top / htop / iostat / netstat / ss / lsof / strace 入门、journalctl、tmux
- Docker:Dockerfile 多阶段构建、docker-compose 编排、镜像瘦身
- Nginx:反向代理 / HTTPS (Let's Encrypt) / gzip / 静态文件
- CI/CD:GitHub Actions 跑测试 + 构建镜像 + 推送 + SSH 部署
- 部署:一台云主机 (阿里云 / Vultr / Hetzner 任选) docker-compose 上线
- 监控速成:Prometheus + Grafana + Node Exporter,核心 4 个黄金指标
- 日志聚合:Loki (轻,推荐) → Grafana
- **LLM 应用特有可观测性**:token 计数、单次 Agent 工具调用次数、工具调用耗时分布、检索命中率、模型成本日报

**资源**
- 《The Linux Command Line》挑相关章节
- Docker 官方 best practices
- Grafana Labs 入门教程

**周末验收 (3h)**:完整上线 ——
- Next.js + NestJS + FastAPI + Postgres (含 pgvector) + Redis 全部 docker-compose 部署到云主机
- 挂域名 + HTTPS
- GitHub Actions 实现 push main 自动部署
- Grafana 看板:API 延迟 / 错误率 / token 消耗 / 工具调用次数分布 / 检索命中率
- 接入你自己的真实代码仓库 (1-2 个),从此日常用起来,持续记 bug 列表

---

## 学习方法建议 (针对你的背景)

1. **不要从零看教程**:你 6 年开发功底,大部分概念有迁移基础。优先官方文档 + 直接动手,出问题再回头。
2. **每周写一篇"对比笔记"**:`这周学的 X 在前端世界里类似 Y,差异在 Z`。把新知识嫁接到已有认知最快的方式。
3. **不要追求看完所有书**:推荐的书都只读指定章节。中级工程师不是读出来的。
4. **每周固定一天复盘**:周日花 30 分钟回顾,标记没消化的点,放到下周开始时补。
5. **GitHub 公开主线项目**:8 周后这是你最有说服力的作品集,而且 Onboarding Agent 是真正能持续迭代的产品。

## 进度追踪

- [ ] Week 1 · Node 运行时与工程化
- [ ] Week 2 · NestJS + 项目骨架
- [ ] Week 3 · PostgreSQL + Prisma + pgvector
- [ ] Week 4 · Redis + 任务队列 + 增量索引雏形
- [ ] Week 5 · Python + FastAPI + tree-sitter
- [ ] Week 6 · Vercel AI SDK + Agent 工具调用
- [ ] Week 7 · 服务通信 + Agent 评测
- [ ] Week 8 · 上线 + LLM 可观测性

## 风险与调整

- **如果某周明显跟不上**:不要硬推,优先完成周末验收的核心 (项目能跑),理论部分留到后续补。
- **如果某周提前完成**:把剩余时间投入到主线项目的打磨上 (更多语言支持、更智能的切分、更好的 prompt),而不是预习下周。
- **如果工作太忙某周完全断档**:整套课程顺延,不要跳过。
- **模型选型悬而未决期**:Week 5 embedding 调用先用任一家跑通,Week 6 再做 DeepSeek vs Qwen 的小规模 A/B 评测决定主模型。
