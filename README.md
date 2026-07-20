# glassmorphism-ui

通用 **Glassmorphism + Fluent Soft UI** 设计系统 Skill。  
适用于 App、小程序、官网、落地页、网站、后台管理、仪表盘、桌面应用等。

[![View on skills.sh](https://img.shields.io/badge/skills.sh-glassmorphism--ui-0a0a0a?logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9Ii01IC01IDM0IDM0Ij48cGF0aCBmaWxsPSJ3aGl0ZSIgZD0iTTI0IDIyLjUyNUgwTDEyIDEuNDc1bDEyIDIxLjA1eiIvPjwvc3ZnPg==)](https://www.skills.sh/xueyongxin/glassmorphism-ui/glassmorphism-ui)

Skill 主页：https://www.skills.sh/xueyongxin/glassmorphism-ui/glassmorphism-ui

遵循 [Agent Skills](https://agentskills.io/) 规范，可用 [skills CLI](https://github.com/vercel-labs/skills) 一键安装到 Cursor、Claude Code、Codex 等代理。

## 安装

在项目目录执行：

```bash
npx skills add xueyongxin/glassmorphism-ui
```

或使用完整 URL：

```bash
npx skills add https://github.com/xueyongxin/glassmorphism-ui
```

全局安装（对本机所有项目可用）：

```bash
npx skills add xueyongxin/glassmorphism-ui -g
```

仅安装到 Cursor：

```bash
npx skills add xueyongxin/glassmorphism-ui --agent cursor
```

### 手动安装

把本仓库克隆后，将含有 `SKILL.md` 的目录复制到：

| 代理 | 项目级 | 用户级 |
|------|--------|--------|
| Cursor | `.cursor/skills/glassmorphism-ui/` | `~/.cursor/skills/glassmorphism-ui/` |
| Claude Code | `.claude/skills/glassmorphism-ui/` | `~/.claude/skills/glassmorphism-ui/` |
| 通用 | `.agents/skills/glassmorphism-ui/` | — |

## 使用

安装后，在对话里提到例如：

- 「按 glassmorphism-ui 做官网 / 落地页」
- 「用毛玻璃风格做仪表盘」
- 「Glassmorphism 后台管理界面」

Agent 会读取 `SKILL.md`，并按需加载 `tokens.css`、`reference.md`。

也可直接复制 `tokens.css` 到你的前端项目作为设计变量。

## 仓库结构

```
SKILL.md       # 主说明（风格、色板、场景、控件、清单）
reference.md   # 组件与场景细节
tokens.css     # 可复用 CSS 变量
LICENSE        # MIT
```

## 包含内容

- 毛玻璃表面层级与 blur / 圆角 / 阴影规格
- 单一主强调色 + 点缀色用法
- 主按钮（白底强调色字）、开关、导航等控件通则
- 分场景布局：App / 小程序 / 官网 / 落地页 / 后台 / 仪表盘 / 桌面应用
- 交付清单与反模式

## 发现与徽章

Skill 详情页（可访问）：

https://www.skills.sh/xueyongxin/glassmorphism-ui/glassmorphism-ui

安装量进入 [skills.sh](https://skills.sh/) 统计后，官方安装量徽章也会逐步可用。当前可先用：

```markdown
[![View on skills.sh](https://img.shields.io/badge/skills.sh-glassmorphism--ui-0a0a0a)](https://www.skills.sh/xueyongxin/glassmorphism-ui/glassmorphism-ui)
```

浏览生态：https://skills.sh/

## License

[MIT](./LICENSE)
