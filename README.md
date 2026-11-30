# nuxtui-template

Vue 3 项目模版：TypeScript + Vite+ + Nuxt UI + Pinia + Vue Router + ky。
面向 AI coding 场景做了约定与工程化配置，开箱即用。

## 快速开始

```bash
vp install
vp dev
```

环境要求：Node.js `>=22.12`、pnpm 12.21（`devEngines` 已声明，`vp install` 会自动下载）。

## 命令

| 命令               | 作用                           |
| ------------------ | ------------------------------ |
| `vp dev`           | 启动开发服务器                 |
| `vp run build`     | 类型检查 + 生产构建            |
| `vp run build:app` | 只构建，不做类型检查           |
| `vp run typecheck` | 类型检查                       |
| `vp check`         | 格式化 + lint 检查（不改文件） |
| `vp check --fix`   | 格式化 + lint + 自动修复       |
| `vp preview`       | 预览构建产物                   |

> ⚠️ `vp <name>` 优先匹配内置命令，`vp build` 只构建不检查类型。跑 npm script
> 必须加 `run`：`vp run build`。

## 目录

```
src/
├── api/            # ky 封装与领域接口，业务代码只从这里请求
├── components/     # 跨页面复用组件
├── composables/    # useXxx 组合式函数
├── layouts/        # 布局壳
├── pages/          # 页面，后缀 Page
├── router/         # 手写路由表（非文件约定式）
├── stores/         # Pinia store
├── styles/         # main.css 入口 + tokens.css 设计变量
├── types/          # 共享类型
└── utils/          # 纯函数
```

详细约定（分层规则、样式规范、加页面/接口/store 的步骤）见 [AGENTS.md](./AGENTS.md)。

## 给 AI 助手

项目根目录的 [AGENTS.md](./AGENTS.md) 是本模版的约定入口，其中「动手前先查 llms.txt」
一节列出了每个依赖面向 LLM 的文档地址（Vite+ / Vite / Vue / Vue Router / Pinia /
Nuxt UI / Oxc / Tabler）。用 Claude Code、Codex、Cursor 等工具时无需额外配置，
它们会读取 AGENTS.md；其他工具可把它当作 system prompt 的补充。

## 技术决策记录

- **路由手写**：不用 `vue-router/vite` 的文件约定式路由。页面少、需要 AI 生成时，
  显式路由表更可控，不会出现「建了页面忘记注册」。
- **业务图标用组件**：统一 `import { IconXxx } from '@tabler/icons-vue'`，随构建 tree-shake，
  无运行时请求。不写 `i-tabler-xxx` 字符串——那会走 Iconify 运行时去查数据，
  而项目没装 `@iconify-json/tabler`。
- **UI 库内部图标不手工映射**：Nuxt UI 组件自带的图标（下拉箭头、关闭、loading）默认是
  `i-lucide-*`。装上 `@iconify-json/lucide` 后，这些图标由 Nuxt UI 自动内联进产物，
  无需配置。手工映射成 tabler 会导致 Nuxt UI 升级后映射表失效。
- **ky 封装在 `src/api`**：`client.ts` 提供泛型方法、统一超时/重试/token 注入，
  `error.ts` 把 ky 的各类错误归一成 `ApiError`。
- **样式双轨**：Tailwind 工具类做原子布局，SCSS Modules 做有语义的组件样式，两者不混写。

## 已知限制

`vp check`（Oxlint）当前不分析 `.vue` 文件内部，类型错误和未使用变量都检查不到。
因此：

- 类型问题以 `vp run typecheck` 为准；
- pre-commit 钩子在 `vp staged` 之后额外跑一次 `vue-tsc`；
- `.vue` 里不要依赖 Nuxt UI 的隐式自动导入，`useToast` 等要显式 import
  （`auto-imports.d.ts` 只在 vite 跑过之后才生成，clean checkout 上没有）。
