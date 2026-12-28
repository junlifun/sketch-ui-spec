# 手绘 UI 规范库 · Sketch UI Spec

一套可直接给设计师、前端与 AI 阅读的手绘风格 UI 规范演示集。每套规范都是**单文件 HTML、零外部依赖**，内置设计变量、组件状态矩阵、交互动效、可复制 CSS 包与面向 AI 的交接手册。

## 在线预览

GitHub Pages 开启后地址：`https://junlifun.github.io/sketch-ui-spec/`

也可直接打开本地 `index.html`，无需构建、无需服务器。

## 规范清单

| 规范 | 版本 | 入口 | 亮点 |
|---|---|---|---|
| 手绘可爱风 · UI 组件库与设计系统 | v2.8 | [`demos/handdrawn-cute/index.html`](demos/handdrawn-cute/index.html) | 17 个章节、25 枚内联手绘 SVG 图标、8 个 CSS 导出包、23 个关键帧、浅/深双主题、AI Brief 与交接手册 |

更多 UI 规范演示页会持续补充到 `demos/` 下，入口在本表与本页根目录 `index.html` 同步登记。

## 目录结构

```
.
├── index.html                       # 规范库索引页（入口）
├── demos/
│   └── handdrawn-cute/
│       └── index.html               # 手绘可爱风 v2.8 单文件规范
├── docs/screenshots/                # 预览截图（概览 / 图标画廊 / 深色星级 / 信息流）
├── LICENSE                          # MIT
└── README.md
```

## 怎么用

1. **随时查看**：打开 GitHub Pages 链接，或本地双击 `index.html`。
2. **交给团队或 AI 复刻**：把对应规范页发给设计师、前端或任意 AI。页面顶部有机器可读 Brief，末尾有组件索引、交互契约、Do / Don't、动效规格与验收清单，读一遍即可对齐实现。
3. **取用样式**：在规范页 §16 可一键复制完整包、6 个分层包或精简基础包；全部走 CSS 变量，浅色 / 深色只切变量，组件样式零改动。

## 手绘风格核心约定

- **手绘三笔法**：24×24 内联 SVG、安全区 3–21px；2.1px 圆头墨线；0.4–0.9px 控制点微抖（不用滤镜）；0.9px / opacity .42 错位复描；四档尺寸 20 / 24 / 32 / 44px；禁 Emoji 与图标库。
- **视觉语言**：不规则圆角、2.5px 墨描边、贴纸硬阴影、点阵纸纹、弹性缓动 `cubic-bezier(.34,1.56,.64,1)`。
- **可访问性**：WCAG AA 对比度、44×44 触控目标、键盘可达、清晰的 focus-visible、尊重 `prefers-reduced-motion`。

## 新增一套规范

1. 在 `demos/<规范名>/index.html` 放入新的单文件演示页。
2. 在根目录 `index.html` 的「已发布规范」区新增一张卡片，指向新页面。
3. 在本 README 的「规范清单」增加一行，并按需补充截图到 `docs/screenshots/`。

目录按规范名隔离，历史链接保持稳定，方便长期沉淀。

## 协议

[MIT](LICENSE) —— 可自由使用、修改与二次分发，请保留版权声明。
