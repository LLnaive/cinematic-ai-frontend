# cinematic-ai-frontend

**面向 AI / RAG / 医疗与科技类 Web 应用的「去 AI 廉价感 · 电影级高质感前端」开源 Agent Skill。**

[English](./README.md) | [简体中文](./README.zh-CN.md)

[![Agent Skill](https://img.shields.io/badge/Agent-Skill-111827?style=flat-square)](./SKILL.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-2563EB?style=flat-square)](./LICENSE)
[![支持平台](https://img.shields.io/badge/支持平台-Grok%20Build%20%7C%20Antigravity%20%7C%20Claude%20Code%20%7C%20Codex%20%7C%20Gemini%20CLI-059669?style=flat-square)](#安装方式)

---

## 为什么做这个 Skill？

AI 生成的前端界面通常容易滑向两个极端：

1. **廉价“AI 味”**：发光圆点状态标签、高饱和青紫霓虹描边、点阵底纹、多层嵌套卡片、满屏免责小字。
2. **过度极简的“简陋感”**：把所有材质与光影一刀切删光，只剩死黑底色加一个单薄输入框，毫无产品高级感。

**`cinematic-ai-frontend`** 沉淀自真实医疗 RAG 产品前端 6 轮审美打磨与性能调优的完整实战经验。它教会编码 Agent：**在保持极简信息架构的同时，用真实摄影级循环视频背景、克制液态玻璃材质、60fps 纯 GPU 动效、板正双语粗体排版和 Playwright 真机实景验收，做出接近 SpaceX / Apple Pro 级别的科技官网前端。**

---

## 核心规范与避坑能力

| 维度 | 常见翻车点 | 本 Skill 强制执行的标准 |
| :--- | :--- | :--- |
| **三幕信息架构** | 首屏塞满面板、徽章与免责小字 | **Act I 单框聚焦（`680px`）** → **Act II 宽屏实时 SSE 推演（`964–1020px`）** → **Act III 管线平滑折叠 + 循证报告与抽屉** |
| **全屏动态背景** | 直接上低画质 `.gif`、误用带水印付费图库、子页背景糊成死黑 | 本地免版权 **1080p MP4 + 首帧封面**（兼容一键换 `.gif`），所有素材必须先抽帧/看图筛选；子页保留清晰暗调视频，拒绝糊成黑块 |
| **分场景调色公式** | 对真实人物强行去色导致肤色发灰，或对蓝紫 CGI 大角度旋转色相变土褐 | **日景实拍**保留自然肤色低曝光压光（`saturate(0.84) contrast(1.06) brightness(0.76)`）；**暗底 CGI**小幅偏移色相降饱和，零偏色 |
| **60fps 流畅动效** | 在播放中的 1080p 视频上动画 `blur()`，或在 `backdrop-filter` 上叠加 `clip-path` | **纯 GPU 合成**：视频滤镜静态固定 + 独立暗幕层纯 `opacity` 过渡；显式控时 `<Transition :duration="{ enter: 240, leave: 160 }">`；CSS Grid `0fr ↔ 1fr` 平滑折叠 |
| **排版与空间细节** | 英文细长衬线体发飘、`overflow: hidden` 裁出矩形黑影、大屏卡片过窄 | **板正双语粗体**（`Plus Jakarta Sans` + `Inter` + `Noto Sans SC` 700 Bold）；投影挂在遮罩外层防裁切；桌面工作区放宽至 `964–1020px` |
| **真机实景验收门禁** | 只看 `vite build` 通过就交付，肉眼问题全靠用户踩 | 强制通过 **Playwright（开启 GPU）实景截图**：验证中英文桌面首页、过程页、回答页与移动端 `390×844`，校验视频播放态与控制台 `0 Error / 0 Warning` |

---

## 目录结构

```text
cinematic-ai-frontend/
├── SKILL.md                           # 主指令与 5 阶段执行流（75 行精简规范）
├── references/
│   └── patterns-and-pitfalls.md       # 可直接复用的 CSS/Vue 配方、调色参数与验收清单
├── README.md                          # 英文文档
├── README.zh-CN.md                    # 简体中文文档
└── LICENSE                            # MIT 开源协议
```

采用 **渐进式披露（Progressive Disclosure）** 设计：对话启动时仅加载轻量 YAML 元数据，命中场景才读取精简主文档 `SKILL.md`，真正写代码时再按需读取 `references/patterns-and-pitfalls.md`，极大节省上下文 Token。

---

## 安装方式

### Antigravity 2.0（全局安装，所有项目自动生效）

**Windows（PowerShell）：**

```powershell
git clone https://github.com/LLnaive/cinematic-ai-frontend.git "$env:USERPROFILE\.gemini\config\skills\cinematic-ai-frontend"
```

**macOS / Linux：**

```bash
git clone https://github.com/LLnaive/cinematic-ai-frontend.git ~/.gemini/config/skills/cinematic-ai-frontend
```

### 其他 Agent 工具 / 项目级安装

将本仓库克隆或复制到对应工具的 `skills/` 目录即可自动发现：

| 工具 | 全局路径 | 项目级路径 |
| :--- | :--- | :--- |
| **Grok Build** | `~/.grok/skills/cinematic-ai-frontend` | `.agents/skills/cinematic-ai-frontend` |
| **Antigravity 2.0** | `~/.gemini/config/skills/cinematic-ai-frontend` | `.agents/skills/cinematic-ai-frontend` |
| **Claude Code** | `~/.claude/skills/cinematic-ai-frontend` | `.claude/skills/cinematic-ai-frontend` |
| **Codex** | `~/.agents/skills/cinematic-ai-frontend` | `.agents/skills/cinematic-ai-frontend` |
| **Gemini CLI** | `~/.gemini/skills/cinematic-ai-frontend` | `.gemini/skills/cinematic-ai-frontend` |
| **OpenCode** | `~/.config/opencode/skills/cinematic-ai-frontend` | `.opencode/skills/cinematic-ai-frontend` |

---

## 使用示例

安装后，新建对话即可自动触发，也可以在提示词中直接点名调用：

```text
请使用 cinematic-ai-frontend skill，帮我重构这个 AI 问答前端：
首页做成 SpaceX 风格的全屏实拍循环视频 + 磨砂玻璃单输入框，
检索过程用 SSE 实时展示管线与路由，保证 60fps 切页流畅，并用 Playwright 截图验收。
```

```text
把现在前端里的“AI 廉价霓虹味”去掉，但保留高级材质感：
换成板正粗体英文字体、放大详情页框体，并优化页面切换掉帧问题。
```

---

## 推荐搭配的生态 Skill（可选）

本 Skill 可独立运行，若环境中同时安装以下组件则会自动协同复用：

- `design-taste-frontend` — 视觉克制与文案排版规范
- `gsap-core` & `gsap-performance` — 动效时间轴与 GPU 性能纪律
- `ponytail` — 精简代码改动，避免过度工程化
- **Playwright MCP** — 用于自动打开真实浏览器并截屏验收

---

## 开源协议

本项目基于 [MIT License](./LICENSE) 开源。
