# b-end-prototype

> 企业级 B 端 / 中后台高保真原型设计 Skill —— 输出单文件、可交互、视觉一致的 HTML 原型。

一个用于生成**企业后台 / SaaS 控制台 / 数据管理系统**高保真原型的 Agent Skill。它内置一套固定的企业设计系统（color tokens、字体、组件规格），确保每次生成的原型都遵循同一套视觉语言，做到跨页面像素级一致。

设计哲学：**效率优先、逻辑清晰、视觉克制**。适合表格 + 表单 + 统计卡驱动的中后台场景，**不适合**品牌 / 营销 / 创意落地页。

## 目录结构

```
b-end-prototype/
├── SKILL.md                    # 入口：角色、触发条件、工作流、硬约束
├── README.md                   # 本文件
├── LICENSE                     # MIT
├── references/
│   ├── design-system.md        # 色彩 / 字体 / 布局 / 数据占位 / 列表对齐规范
│   └── components.md           # 9 类组件规格 + 可复用 HTML 片段
└── assets/
    ├── template.html           # 完整可运行脚手架（复制后按场景填充）
    └── examples/
        └── 售后工单管理.html     # 示例页：任务状态色 + 图标居左统计卡 + 金额右对齐
```

## 如何使用

### 在 WorkBuddy / Claude Code 等支持 Skills 的工具中

把整个 `b-end-prototype/` 目录放进对应的 skills 目录即可被识别：

- WorkBuddy（用户级）：`~/.workbuddy/skills/b-end-prototype/`
- Claude Code / Claude Agent SDK：放进其 `skills/` 目录

随后向 Agent 描述业务场景（如「售后工单管理」「设备监控」），它会复制 `assets/template.html` 脚手架并按场景填充。

### 在纯对话 LLM 中（无 Skills 机制）

把 `SKILL.md` + `references/` + `assets/template.html` 的内容注入 system prompt 或上下文即可。

## 核心特性

- **固定设计系统**：主色、语义状态色、任务流转阶段色（通过/拒绝/中间态 + 蓝色扩展备用）全部以 CSS 变量定义。
- **完整组件**：统计卡（图标居左）、筛选工具栏、数据表格、分页、表单弹窗（含校验）、危险确认、骨架屏、Toast、空状态。
- **列表数据对齐规范**：文本左对齐、数值（金额等）右对齐并启用等宽数字。
- **完整交互**：侧边栏折叠、Modal 开关、表单校验、Toast 反馈、骨架屏 → 数据加载。
- **单文件输出**：所有 CSS/JS 内联，浏览器直接打开即可运行。

## 兼容性

采用 Anthropic Skills 规范（`SKILL.md` frontmatter + 相对路径引用），无平台专有依赖，可在 Claude Code / Cursor / 纯对话 LLM 等环境使用。离线环境需将 Font Awesome CDN 本地化。

## License

MIT
