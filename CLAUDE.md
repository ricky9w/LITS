# CLAUDE.md

## 项目概述

LITS (Leave It to Scripts) — 自动化实用脚本集合，消除重复性工作。MIT 协议。

## 通用开发规范

### 文档驱动开发

在使用任何框架、库或 API 时，**必须**先通过 WebFetch 或 WebSearch 查阅官方文档，确认当前最新版本和推荐用法，**严禁凭记忆编写可能过时的代码**。

具体要求：
- 开始编码前，先用 WebSearch 搜索 `<框架名> documentation <当前年份>` 确认最新稳定版本号
- 用 WebFetch 访问官方文档页面，获取当前版本的 API 签名、推荐模式和迁移指南
- 如果项目已有 `package.json` 或类似依赖文件，先读取已锁定的版本，基于该版本查阅对应文档，而非盲目使用最新版
- 当框架有多种范式时（如 Next.js App Router vs Pages Router、Vue Options API vs Composition API），优先采用官方当前推荐的范式，除非项目中已有明确的既有模式
- 遇到不确定的 API 行为时，查文档验证，不要猜测

### 常用文档速查

| 技术 | 文档地址 |
|------|---------|
| React | https://react.dev |
| Next.js | https://nextjs.org/docs |
| Vue 3 | https://vuejs.org/guide/introduction |
| Tailwind CSS | https://tailwindcss.com/docs |
| TypeScript | https://www.typescriptlang.org/docs/ |
| MDN Web API | https://developer.mozilla.org/en-US/docs/Web/API |

使用其他框架/库时，自行搜索并访问其官方文档。

## Web 前端开发

### 设计与审美

编写前端页面时，遵循现代 Web 设计原则：

- **视觉层次**：通过字号、字重、颜色对比建立清晰的信息层次；标题醒目，正文舒适，辅助信息弱化
- **间距与呼吸感**：充足的 padding 和 margin，避免元素拥挤；使用一致的间距系统（如 4px/8px 倍数）
- **配色**：使用协调的色板，主色不超过 3 种；推荐从 Tailwind CSS 默认色板中选取；注意文字与背景的对比度满足 WCAG AA 标准
- **排版**：中文正文 16px 起步，行高 1.6-1.8；英文正文 14-16px，行高 1.5-1.7；段落最大宽度 65-75 字符
- **响应式**：Mobile-first，确保在 320px-1920px 范围内布局合理
- **微交互**：合理使用 transition/animation，hover 状态、loading 态、空状态都要处理
- **一致性**：同一页面内组件风格统一，圆角、阴影、按钮样式保持一致

### 模仿参考网页

当用户提供参考网页 URL 时：
1. 用 WebFetch 获取目标页面内容，分析其布局结构、配色方案、字体选择、间距规律
2. 识别关键设计模式（如 hero section、card grid、sidebar layout 等）
3. 用现代 CSS（Tailwind / CSS Grid / Flexbox）复现视觉效果，不要逐像素复制，而是抓住设计精髓
4. 如果用户同时提供了截图，结合截图分析视觉细节

### 技术选型默认值

除非用户另有指定，前端项目默认使用：
- 样式：Tailwind CSS
- 类型：TypeScript（strict 模式）
- 组件：函数式组件 + Hooks
- 状态管理：优先使用框架内置方案（React Context、Vue Composables），复杂场景再引入 Zustand/Pinia

## 代码质量保障

### 自验证工作流

完成功能实现后，**必须**执行以下验证步骤：

1. **静态检查**：运行项目配置的 linter 和 type checker（`npm run lint`、`npm run typecheck` 或等效命令）
2. **构建验证**：确保 `npm run build` 或等效构建命令能成功通过
3. **运行已有测试**：执行 `npm test` 确保没有破坏现有功能
4. **手动审查**：重新阅读自己写的代码，检查边界情况、错误处理、类型安全

如果项目没有配置上述命令，跳过对应步骤即可，但要告知用户建议补充。

### 测试策略

根据场景选择合适的测试方式：

**适合 TDD 的场景**（先写测试）：
- 纯函数、工具函数、数据转换逻辑
- API 路由处理
- 状态管理逻辑（reducers、stores）
- 有明确输入输出的业务规则

**不适合严格 TDD 但仍需测试的场景**（先实现，后补测试）：
- 复杂 UI 组件 — 先实现视觉效果和交互，稳定后补充组件测试
- 页面布局与样式 — 通过浏览器预览验证，不需要单元测试
- 快速原型 — 先验证想法，确认方向后再补测试

**前端代码质量的替代保障方式**：
- **TypeScript 严格模式**：让编译器捕获大量潜在错误，这是性价比最高的质量保障
- **ESLint + 严格规则集**：使用框架推荐的 ESLint 配置（如 `eslint-config-next`）
- **组件级 Storybook 验证**：如果项目使用 Storybook，用它来隔离测试组件的各种状态
- **E2E 关键路径测试**：用 Playwright/Cypress 覆盖核心用户流程，比大量单元测试更有效
- **代码自审清单**：检查是否有未处理的 error/loading/empty 状态、是否有 XSS 风险、是否有内存泄漏（事件监听未清理）

### 迭代改进

当实现效果不理想时：
- 如果是视觉效果问题：让用户截图反馈，基于截图调整
- 如果是逻辑 bug：先写一个能复现 bug 的测试用例，再修复，确保测试通过
- 如果是性能问题：先用 Profiler 或 Lighthouse 定位瓶颈，再有针对性地优化
- 每次迭代只改一个方面，避免同时改多处导致难以定位问题

## 通用规则

- 优先编辑已有文件，不要随意创建新文件
- 代码风格与项目已有代码保持一致
- Commit message 用英文，简洁描述变更意图
- 不要过度工程化：只实现用户明确要求的功能，不添加"以防万一"的抽象
