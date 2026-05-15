# Day 5 · TS + ESM + pnpm 工程化模板

> 时长:1h (阅读 25 min + 实战 30 min + 自检 5 min)

## 1. 引子

你前端用 Vite / Next 时,工具链是黑盒 —— 大佬封装好了。Node 项目没这个待遇,你得自己组合:
- **跑 TS 用什么**?tsx / ts-node / bun / swc-node / Node 原生 loader
- **打包用什么**?tsup / unbuild / vite-node / 不打包 (Node 直接跑 ESM)
- **测试用什么**?vitest / jest / node:test (Node 20+ 内置)
- **包管理用什么**?pnpm / npm / yarn / bun
- **monorepo 怎么搭**?pnpm workspace / turborepo / nx / lerna

每种组合都有取舍。今天给你一个**当下主流的最佳实践组合** (2026 视角):
- 运行 TS:**tsx** (dev) + Node 原生 (prod 跑编译后)
- 打包:**tsup** (基于 esbuild,零配置)
- 测试:**vitest** (ESM 友好,API 兼容 jest)
- 包管理:**pnpm** + workspace

这套模板 Week 2 NestJS 项目、Week 6 Agent 项目都会复用。

## 2. 原理:Node 跑 TS 的几种方式

Node 自己不认识 `.ts` 文件,需要某种"加载器"做即时转换。

| 方案 | 原理 | 启动速度 | 兼容性 | 备注 |
|---|---|---|---|---|
| **tsx** | esbuild + 注册 Node loader | 极快 | ESM/CJS 都行 | **推荐** |
| ts-node | tsc 编译,完整 TS 类型检查 | 慢 | ESM 配置麻烦 | 老项目还在用 |
| @swc-node | swc 编译,无类型检查 | 极快 | ESM 较新 | 性能党 |
| Node 原生 loader | `node --experimental-loader` + 自写 loader | - | 实验性 | 不建议 |
| bun | bun 运行时直接跑 TS | 极快 | 部分 npm 包不兼容 | 生态正在追赶 |

**推荐 tsx 的理由**:
- esbuild 内核,启动 <100ms
- 零配置,装了就能用
- watch 模式比 nodemon 还快
- ESM/CJS 都自动处理
- **不做类型检查** (这是优点) —— 类型检查交给 `tsc --noEmit` 或 IDE,运行时不重复

### tsx 用法

```bash
pnpm add -D tsx
```
```bash
# 直接跑
pnpm tsx src/index.ts

# watch 模式
pnpm tsx watch src/index.ts

# package.json
"scripts": {
  "dev": "tsx watch src/index.ts",
  "typecheck": "tsc --noEmit"
}
```

### Node 22+ 原生 TS 支持

Node 22 加了实验性的 `--experimental-strip-types`,Node 23+ 进入默认开启。**但**:
- 只支持去类型注解 ("type stripping"),不支持 enum、namespace、装饰器等需要转换的语法
- 不做类型检查
- 生态成熟还需要时间

短期内 (1-2 年) tsx 仍是务实选择,长期可能迁移到原生。

## 3. 原理:ESM 在 Node 里的现状

Node 同时支持两套模块系统:
- **CommonJS** (`require/module.exports`):2009 年来的老格式
- **ESM** (`import/export`):Node 12+ 支持,2026 年是默认推荐

判断一个文件用哪种格式:
- `.mjs` → ESM
- `.cjs` → CJS
- `.js` → 看最近 `package.json` 里 `"type"` 字段:`"module"` 是 ESM,`"commonjs"` 或缺省是 CJS

**新项目无脑 ESM**,`package.json` 里加:
```json
{
  "type": "module"
}
```

ESM 与 CJS 的几个实操坑:
- ESM 里没有 `__dirname` / `__filename` / `require`,用 `import.meta.url` 替代:
  ```js
  import { fileURLToPath } from 'node:url';
  import path from 'node:path';
  const __filename = fileURLToPath(import.meta.url);
  const __dirname = path.dirname(__filename);
  ```
- ESM import 必须**带后缀**:`import foo from './foo.js'`,不能省略 `.js` (TS 里也是这么写,tsx/tsc 都会处理)
- ESM 是**异步**的 (顶层可以 await),CJS 是同步的 → 你能在 ESM 顶层用 await

### 双格式发包 (写库才需要)

应用代码用纯 ESM。如果你发一个 npm 包,可能需要同时给 ESM 和 CJS 用户:
```json
{
  "exports": {
    ".": {
      "import": "./dist/index.mjs",
      "require": "./dist/index.cjs",
      "types": "./dist/index.d.ts"
    }
  }
}
```

tsup 一行配置就帮你产这两份。

## 4. 原理:tsup 打包

tsup 是 esbuild 的轻量封装,**只关注库/CLI 打包**,不像 webpack 那么重。

```js
// tsup.config.ts
import { defineConfig } from 'tsup';

export default defineConfig({
  entry: ['src/index.ts'],
  format: ['esm', 'cjs'],     // 双格式输出
  dts: true,                   // 生成 .d.ts
  clean: true,                 // 构建前清 dist
  splitting: false,            // 库一般不分包
  external: ['react'],         // 不打包某些依赖
  target: 'node20',            // 目标 Node 版本
});
```

常用场景:
- **CLI 工具**:`format: ['esm']`,加 shebang,发 npm
- **库**:`format: ['esm', 'cjs']` + `dts: true`
- **应用** (NestJS / FastAPI 这种):不一定要 tsup,可以直接用 `tsc` 或 `tsx` 跑生产 (取决于团队习惯)

## 5. 原理:vitest

vitest 是 vite 团队做的测试框架,**API 几乎和 jest 一样**,但:
- 原生 ESM,无需 babel/ts-jest 这堆配置
- 比 jest 快 2-5 倍 (esbuild + 并行)
- 内置 watch、UI、coverage、snapshot
- 跟 vite 共用配置,前端后端都能用

```js
// 简单测试
import { expect, test } from 'vitest';
import { sum } from '../src/sum.js';

test('sum', () => {
  expect(sum(1, 2)).toBe(3);
});
```

```json
"scripts": {
  "test": "vitest",
  "test:run": "vitest run",
  "test:coverage": "vitest run --coverage"
}
```

如果你前端用过 jest,迁移成本几乎是 0。

## 6. 原理:pnpm 的 node_modules 结构

npm/yarn 的扁平 node_modules 有两个老问题:
- **幽灵依赖**:你代码 `import lodash` 能用,但 package.json 没声明 lodash —— 因为某个间接依赖装了 lodash 提到了根目录
- **磁盘占用**:每个项目装一份 node_modules

pnpm 用**硬链接 + 符号链接**解决:
```
node_modules/
├── .pnpm/                    ← 真实物理位置 (硬链接到全局 store)
│   ├── lodash@4.17.21/
│   │   └── node_modules/
│   │       └── lodash/       ← 真实文件,硬链接到 ~/.pnpm-store
│   └── react@18.2.0/
│       └── node_modules/
│           ├── react/
│           └── loose-envify/  ← react 的依赖,放在 react 的 node_modules
└── react -> .pnpm/react@18.2.0/node_modules/react   ← 符号链接
```

效果:
- 你只能 import 在 package.json 声明的包 (符号链接里只有声明过的) → 杜绝幽灵依赖
- 全局 store 共享,新项目几乎瞬间装好,磁盘节省 70%+

**实际工作中你感受到的差异**:
- `pnpm install` 比 `npm install` 快 3-5 倍
- 偶尔遇到不规范的库 (假设了扁平结构) 会出问题,加 `.npmrc` 配置 `shamefully-hoist=true` 兼容

## 7. 原理:workspace 协议

monorepo 里多个包互相依赖:
```
my-project/
├── pnpm-workspace.yaml
├── apps/
│   ├── api/
│   └── cli/
└── packages/
    └── core/
```

`pnpm-workspace.yaml`:
```yaml
packages:
  - 'apps/*'
  - 'packages/*'
```

`apps/cli/package.json`:
```json
{
  "dependencies": {
    "@my/core": "workspace:*"
  }
}
```

`workspace:*` 协议表示"用 monorepo 里同名包的当前版本"。pnpm install 时会把 `@my/core` 符号链接到 `packages/core/`,你在 cli 改 core 代码立刻生效。

**发布时**:`pnpm publish` 会把 `workspace:*` 自动替换成 `@my/core: "^1.2.3"` 的具体版本,使用者拿到的 package.json 是干净的。

## 8. 实战练习 (30 min):从零搭模板

```bash
mkdir -p /Users/sam/learn/full-lesson/playground/week1/day-5
cd /Users/sam/learn/full-lesson/playground/week1/day-5
```

目标:搭一个 monorepo,有 `packages/core` (库) 和 `apps/cli` (CLI 应用),cli 用 workspace 协议依赖 core。

### Step 1:初始化 (5 min)

```bash
pnpm init
```
编辑根 `package.json`:
```json
{
  "name": "week1-monorepo",
  "private": true,
  "type": "module",
  "scripts": {
    "build": "pnpm -r build",
    "dev": "pnpm --filter cli dev",
    "test": "vitest run",
    "typecheck": "pnpm -r typecheck"
  },
  "devDependencies": {
    "typescript": "^5.5.0",
    "tsx": "^4.7.0",
    "tsup": "^8.0.0",
    "vitest": "^2.0.0",
    "@types/node": "^22.0.0"
  }
}
```

创建 `pnpm-workspace.yaml`:
```yaml
packages:
  - 'apps/*'
  - 'packages/*'
```

```bash
pnpm install
```

### Step 2:创建 core 包 (10 min)

```bash
mkdir -p packages/core/src
```

`packages/core/package.json`:
```json
{
  "name": "@week1/core",
  "version": "0.1.0",
  "type": "module",
  "main": "./dist/index.cjs",
  "module": "./dist/index.js",
  "types": "./dist/index.d.ts",
  "exports": {
    ".": {
      "import": "./dist/index.js",
      "require": "./dist/index.cjs",
      "types": "./dist/index.d.ts"
    }
  },
  "scripts": {
    "build": "tsup",
    "typecheck": "tsc --noEmit"
  }
}
```

`packages/core/tsup.config.ts`:
```ts
import { defineConfig } from 'tsup';

export default defineConfig({
  entry: ['src/index.ts'],
  format: ['esm', 'cjs'],
  dts: true,
  clean: true,
  target: 'node20',
});
```

`packages/core/tsconfig.json`:
```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "ESNext",
    "moduleResolution": "Bundler",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "noEmit": true
  },
  "include": ["src"]
}
```

`packages/core/src/index.ts`:
```ts
export function sum(a: number, b: number): number {
  return a + b;
}

export function greet(name: string): string {
  return `Hello, ${name}!`;
}
```

`packages/core/src/index.test.ts`:
```ts
import { expect, test } from 'vitest';
import { sum, greet } from './index.js';

test('sum', () => {
  expect(sum(2, 3)).toBe(5);
});

test('greet', () => {
  expect(greet('Sam')).toBe('Hello, Sam!');
});
```

### Step 3:创建 cli 应用 (10 min)

```bash
mkdir -p apps/cli/src
```

`apps/cli/package.json`:
```json
{
  "name": "@week1/cli",
  "version": "0.1.0",
  "type": "module",
  "bin": {
    "week1-cli": "./dist/index.js"
  },
  "scripts": {
    "dev": "tsx watch src/index.ts",
    "build": "tsup",
    "start": "node dist/index.js",
    "typecheck": "tsc --noEmit"
  },
  "dependencies": {
    "@week1/core": "workspace:*"
  }
}
```

`apps/cli/tsup.config.ts`:
```ts
import { defineConfig } from 'tsup';
export default defineConfig({
  entry: ['src/index.ts'],
  format: ['esm'],
  clean: true,
  target: 'node20',
  banner: { js: '#!/usr/bin/env node' },  // CLI 需要 shebang
});
```

`apps/cli/tsconfig.json`:
```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "ESNext",
    "moduleResolution": "Bundler",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "noEmit": true
  },
  "include": ["src"]
}
```

`apps/cli/src/index.ts`:
```ts
import { greet, sum } from '@week1/core';

const name = process.argv[2] ?? 'World';
console.log(greet(name));
console.log('1 + 2 =', sum(1, 2));
```

### Step 4:跑起来 (5 min)

```bash
pnpm install   # 让符号链接生效
pnpm dev Sam   # 应该看到 "Hello, Sam!" + "1 + 2 = 3"
pnpm test      # 应该跑两个测试通过
pnpm build     # 应该看到 packages/core/dist 和 apps/cli/dist 生成
```

把 `packages/core/src/index.ts` 改一下,**保存** —— `pnpm dev` 的 tsx watch 模式会自动重启。

观察:
- `ls -la node_modules/@week1/` → 看到是符号链接到 packages/core
- `cat apps/cli/dist/index.js | head -1` → 看到 shebang
- `pnpm why @week1/core` → 看依赖关系

## 9. 与 Agent 项目的关联

- **周末 repo-stat**:用这套模板,`apps/repo-stat` + `packages/scanner` (核心扫描) + `packages/git-helper` (git 命令封装)
- **Week 2 NestJS**:同样的 monorepo 结构,加 `apps/api` 用 NestJS 起服务,与 cli 共享 packages
- **Week 6 整体项目**:apps/web (Next.js) + apps/api (NestJS) + services/indexer (Python,独立目录) + packages/shared-types

## 10. 推荐进阶资源

- 📖 [Anthony Fu · Why I Don't Use ts-node Anymore](https://antfu.me/posts/why-not-use-ts-node) —— Vue/Nuxt/UnoCSS 核心成员的工具链选型博客,他选 tsx 的理由跟课程一致
- 📖 [pnpm 官方 · Motivation](https://pnpm.io/motivation) —— pnpm 解决了 npm 哪些问题,看完不想再用 npm
- 📖 [esbuild · Architecture](https://github.com/evanw/esbuild/blob/main/docs/architecture.md) —— Evan Wallace 写的 esbuild 设计文档,理解 Go 写的工具为啥这么快
- 📖 [Node 官方 · Modules: TypeScript](https://nodejs.org/api/typescript.html) —— Node 原生 TS 支持的现状跟进,版本演进快得关注一下
- 💻 [tsx](https://github.com/privatenumber/tsx) 和 [tsup](https://github.com/egoist/tsup) 源码 —— 都不长 (各 < 5000 行),看完知道现代 TS 工具链怎么组装的
- 📖 [Total TypeScript · TS Library Cheatsheet](https://www.totaltypescript.com/tsconfig-cheat-sheet) —— Matt Pocock 的 tsconfig 速查,新建项目时配 tsconfig 不再瞎试
- 🔧 [pnpm 调试](https://pnpm.io/cli/why) —— `pnpm why <pkg>` 看为啥安装了这个包

## 11. 自检题

1. tsx 和 ts-node 最大的差别是什么?为什么 tsx 启动更快?
2. ESM 里没有 `__dirname`,正确替代是什么?
3. 为什么 pnpm 能解决"幽灵依赖"问题?
4. `workspace:*` 在 `pnpm publish` 时会被替换成什么?
5. 你需要发一个能被 ESM 和 CJS 都用的 npm 包,tsup 配置要怎么写?

## 12. 答案

<details>
<summary>展开</summary>

1. tsx 用 esbuild (Go 写的) 做转换,不做类型检查,启动 <100ms。ts-node 用 tsc (TS 自己),做完整类型检查,启动 1-3 秒。tsx 把"类型检查"从运行时剥离 (交给 `tsc --noEmit` 或 IDE)。
2. `import { fileURLToPath } from 'node:url'; const __filename = fileURLToPath(import.meta.url);` 或更新写法 `import.meta.dirname` (Node 20.11+)。
3. pnpm 用符号链接结构,顶层 node_modules 只放在 package.json 里声明过的包。没声明就找不到,自然杜绝幽灵依赖。
4. 替换成 `^x.y.z` 形式的具体版本号 (基于该包当前 version)。发出去的 tarball 里看不到 workspace: 协议。
5. `format: ['esm', 'cjs']`,package.json 配 `exports` 字段:`{".": {"import": "./dist/index.js", "require": "./dist/index.cjs", "types": "./dist/index.d.ts"}}`,并加 `"dts: true"` 生成类型。

</details>
