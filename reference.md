# Glassmorphism UI — Component Reference

配合 [SKILL.md](SKILL.md)。组件规格通用；按场景微调密度与 blur。

---

## Scenario notes

| 场景 | 组件侧重点 |
|------|------------|
| App | 底 Tab 半透明；列表卡全宽；主按钮固定底栏时仍用白底强调色字 |
| 小程序 | `page` 设氛围渐变；卡用高不透明白；`backdrop-filter` 作 progressive enhancement |
| 官网 / 网站 | 顶栏 sticky 玻璃；区块间距大；页脚玻璃条 |
| 落地页 | Hero 一屏；功能卡 3–4 列；底部 CTA 玻璃面板 |
| 后台管理 | 侧栏 + 顶栏；`Table`/`Form` 外包 `--glass-strong`；筛选条 pill 按钮 |
| 仪表盘 | KPI 卡（大数字强调色）；图表卡留白；点缀色作图例 |
| 桌面应用 | 圆角主窗；可选侧栏；底状态栏分割线 + 细进度 |

---

## Atmosphere（氛围层）

- `position: fixed/absolute; inset: 0; z-index: 0`（小程序可用 page 背景代替）
- 多层 `radial-gradient` + 3–4 个模糊 blob
- 色：珊瑚 / 暖橙 / 天蓝 / 淡紫（`--blob-*`）
- 后台 / 表格页：减弱饱和或缩小 blob，避免干扰数据

---

## Glass Shell（主面板 / 顶栏）

```css
background: var(--glass-mid);
backdrop-filter: blur(var(--blur-window)) saturate(160%);
border: 1px solid var(--glass-border);
box-shadow: var(--shadow-window);
border-radius: var(--radius-window); /* 顶栏可用更小圆角 */
```

入场：`translateY(12–18px) scale(0.97)` → 复位，`0.5–0.6s`，`cubic-bezier(0.22, 1, 0.36, 1)`。

---

## Sidebar（桌面 / 后台）

| 区块 | 规格 |
|------|------|
| 背景 | `--glass-soft` + 右边框 `--glass-border-dim` |
| 品牌 | Logo + 主名 + 可选副标 |
| 导航 | 线宽 ~1.8 图标；激活白底 + `--accent` |
| 底部主操作 | 白底、强调色图标与文字、圆角 14 |
| 状态行 | 图标 + 文案 + **仅开关**（默认） |
| 弱链接 | 纵向；无白底卡片 |

---

## Card（内容 / KPI / 功能）

| 元素 | 规格 |
|------|------|
| 表面 | 更高不透明白 + 可选 `blur(10px)` + 细白边 |
| 图标 | 40×40、圆角 ~11、点缀色底 |
| 元信息 | 右上角 muted |
| 标题 / 说明 | 粗标题 + secondary |
| 底栏 | 左文字操作；右开关 →（可选）设置 |
| 悬停 | `translateY(-2~-3px)`（触控端用按压态） |

---

## Admin Table / Form

- 外层：`--glass-strong`、圆角 18、细白边
- 表头：secondary、字重 600；行分割 `--glass-border-dim`
- 输入框：半透明白底、圆角 12、focus 边框 `--accent`
- 主/次按钮遵循 SKILL 控件通则

---

## Status / Meter Bar

- 顶部分割：`1px solid rgba(255,255,255,0.35)`
- 进度 / 分段条用 `--accent` 或 `--tint-3`
- 关键数字强调色；在线点可轻微 pulse

---

## Buttons & Toggle

**Primary：** 白底 + `color: var(--accent)` + radius 14 + 轻阴影  
**Ghost / Pill：** 半透明白 + pill  
**Toggle：** 关灰 / 开 `--accent`；白滑块 ~0.25s

---

## Motion Presets

```css
@keyframes shellIn {
  from { opacity: 0; transform: translateY(18px) scale(0.97); }
  to   { opacity: 1; transform: none; }
}

.card { animation: cardIn 0.5s cubic-bezier(0.22, 1, 0.36, 1) both; }
.card { animation-delay: calc(var(--i, 0) * 0.05s); }
```

小程序：可用简易 `opacity` + `translateY`；避免过重动画抢性能。

---

## Pattern Cheat Sheet

```
✅ 先选场景再定 blur / 密度
✅ 主按钮 = 白底 + 强调色字
✅ 后台表格更实、氛围更弱
✅ 小程序准备半透明降级

❌ 落地页首屏信息过载
❌ 后台强氛围导致数据发花
❌ 彩色实心主按钮
❌ 无场景差异的同一套间距
```
