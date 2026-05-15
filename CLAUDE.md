# Full-Stack Learning Project

8 周 / 60 小时全栈进阶课程的工作区。本文件给 AI 助手提供项目上下文,跨设备拉取代码后无需额外配置即可继续协作。

---

## 学员画像

- 6 年前端经验,主力栈 React + Next.js,有项目架构经验
- Node 有基础但不深,无 Python 经验,工作中无后端经验
- 目标 (2026-05 启动):转中级后端工程师 + 数据/AI 方向
- 节奏:2 个月 / 60 小时 / 每天 1 小时
- Node 主深,Python 辅"够用",运维深度也是"够用即可" (单机 Docker + 基础监控)

**讲解视角应用**:

- 跳过 JS/TS 语法、HTTP 协议、异步、工程化、Git、模块化等前端已掌握内容
- 介绍后端新概念时优先用"在前端世界里类似 X"的类比锚定
- 不解释基础工程素养 (包管理、版本控制、调试器使用等)

---

## 主线项目 · Code Onboarding Agent

多仓库代码探索 Agent。用户用自然语言问代码库任何问题,Agent 用工具集 (search/grep/read_file/git_log 等) 迭代式探索,给出**带文件路径和行号**的有依据回答。

### 技术选型 (用户确认)

- **AI SDK**:Vercel AI SDK (TS/Node 一等公民,工具调用 + 流式 + 类型安全)
- **模型**:DeepSeek-V3 或 Qwen-Max,两者 OpenAI 兼容,通过 `@ai-sdk/openai-compatible` 接入。最终选型在 Week 6 对比后决定 (留接口可切换)。
- **代码切分**:tree-sitter (Python 端,生态最成熟)
- **向量库**:pgvector (Postgres 扩展,免运维额外服务)

### 架构

```
Next.js 前端 (Chat UI + 仓库管理)
   ↓
NestJS API (Vercel AI SDK Agent / 仓库 / 鉴权)
   ├─→ Postgres + pgvector (代码块 + 对话 + 评测)
   ├─→ Redis             (缓存 / 限流 / 会话)
   └─→ 消息队列
            ↓
       Python FastAPI (tree-sitter / 批量 embedding / 增量索引)
            ↓
       Postgres
```

### 8 周节奏 (详见 [SYLLABUS.md](SYLLABUS.md))

1. **Node 运行时与工程化** → `repo-stat` CLI
2. **NestJS + 项目骨架** → API + 鉴权 + Swagger
3. **PostgreSQL + Prisma + pgvector** → 数据模型 + HNSW + search 接口
4. **Redis + 任务队列 + 增量索引雏形** → Node 端索引链路
5. **Python + FastAPI + tree-sitter** → Python 索引服务上线
6. **Vercel AI SDK + Agent 工具调用** → Agent MVP 流式工具调用
7. **服务通信 + Agent 评测** → 跨语言链路 + golden 评测集
8. **上线 + LLM 可观测性** → docker-compose + Grafana

---

## 课程生成工作流

**触发关键词**:用户说 "开始 Week N" / "生成 Week N 课程" / "做 Week N lesson" / "Week N 课程"。

### 标准流程

1. 读 [SYLLABUS.md](SYLLABUS.md),定位第 N 周的主题、资源、周末验收
2. Bash 创建 `lessons/week-NN/` 文件夹 (两位数补零)
3. Write 7 个文件:`README.md` + `day-1-<topic>.md` ~ `day-5-<topic>.md` + `weekend-<project>.md`
4. **Fact-check pass (强制)**:回读每个 lesson 文件,逐项核对:
   - 版本号 / API 引入版本 / TC39 提案阶段
   - API 默认值 (`highWaterMark` / `maxBuffer` / `UV_THREADPOOL_SIZE` 等容易记混的常量)
   - 标准/规范的归属年份 (ES6/2015 vs 2017 vs 2020 别混)
   - 行为变化的临界版本 (Node 11 microtask / Node 18 fetch / Node 22 TS strip 等)
   - 第三方库的关键 API 用法 (有把握再写,否则引官方文档链接)
   - 代码示例输出 (实际推演一遍,别想当然)
   - 文档内章节交叉引用 (§N 编号、链接相对路径)
   - 发现错误**显式列表报告 + 修正** —— 不偷偷改
5. 对话给简短摘要,不重复 lesson 内容

### 每个 Day 文件的八段结构 (固定顺序)

`day-N-<topic>.md` 必须按此顺序:

1. **引子** — 真实工作场景或陷阱故事,说明这一节为什么重要
2. **原理** — 不绕弯子的深度讲解,包含 ASCII 图、对比表、关键概念
3. **代码** — 可立即运行的示例,带预期输出和"为什么是这个输出"的解释
4. **实战** — 2-3 个必做练习,每个 5-15 min,有具体输入输出要求
5. **与 Agent 项目的关联** — 今天学的东西在 Week 2-8 哪里会用到 (螺旋递进)
6. **推荐进阶资源** — 4-7 条延伸资源,用 emoji 标类型 (📖 文章 / 📚 书 / 📺 视频 / 💻 项目 / 🔧 工具),URL 只用有把握的,否则写 "在 X 搜 Y"
7. **自检** — 5 道题,答案折叠在文末 `<details>`
8. **答案** — 折叠的答案

每个文件 3000-5000 字中文 (15-25 min 阅读 + 30 min 动手 = 1 小时)。推荐进阶资源**不计入 1 小时**,是可选延伸。

### 文件命名

- 周文件夹:`lessons/week-01/`(两位数)
- 每日文件:`day-1-event-loop.md`(单位数 + kebab-case 主题词)
- 周末文件:`weekend-repo-stat.md`

### 写作要点

- 用前端类比锚定新概念 (浏览器事件循环 / RxJS / Vite 等)
- 重 "为什么" 轻 "是什么":语法 API 一句话带过,把篇幅给 "为什么是这个设计" / "什么时候选 A 不选 B"
- 代码示例必须带预期输出和原因
- 必读资源严格控制,首选官方文档章节,不堆砌
- 实战可立即动手:给项目路径 + 骨架代码 + 关键提示,但不直接给答案
- 自检答案用 `<details><summary>展开</summary>...</details>` 折叠,鼓励先思考
- "与 Agent 项目的关联"段必须明确说 "Week X 的 Y 任务会复用今天的 Z 能力"

### Fact-check 原则

- **宁可不写,不可写错**:无把握的细节改成 "在 X 搜 Y" 或引官方文档链接
- **不臆造 URL**:仅用有把握的 (nodejs.org / 知名 GitHub 仓库 / 主流博客平台首页),否则只写资源描述
- **历史/版本变化必加注释**:讲 API 行为时如果在某版本改过,必须在原理段加 `> ⚠️ 历史变化` 标注
- **报告比偷偷改重要**:用户明确说过"学习错误的知识不如不学",发现错误**显式列表报告 + 修正**,让用户知道你做了什么

---

## 项目目录约定

```
/
├── CLAUDE.md           # 本文件:AI 助手上下文
├── SYLLABUS.md         # 8 周总大纲
├── lessons/
│   ├── week-01/        # 已生成
│   ├── week-02/        # 后续生成
│   └── ...
└── playground/         # 用户每日练习代码 (git 跟踪)
    └── week-N/
        └── day-N/
```

## 已完成内容

- [SYLLABUS.md](SYLLABUS.md) — 8 周总路线
- [lessons/week-01/](lessons/week-01/) — Node 运行时与工程化 (7 文件)

## 工作记忆 (本机 ~/.claude/ 的 auto-memory 已被本文件取代)

新设备拉取代码后,Claude Code 在本目录打开会自动加载这个 CLAUDE.md。无需额外配置。
