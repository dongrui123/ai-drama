# ai-drama · AI 短剧创作工作台

> 阶段式 AI 短剧创作工作台：把一句话题材，变成可在 **抖音 / 快手 / B站 / YouTube / X / 头条 / 腾讯** 分发的 AI 短剧——故事、剧本、参考图、逐镜视频提示词、发布文案，全链路产出，一个 HTML 页面承载。

**这是什么**：一组面向 AI 助手（如 WorkBuddy）的 skill 文件 + 一个静态渲染模板。AI 按「构思 → 剧本 → 视频脚本 → 发布」四个阶段工作，所有产出写入同一份 `data.js`，由 `index.html` 渲染成可视化工作台。人类用户通过对话指挥，随时刷新页面查看最新进度。

---

## ✨ 特性

- **四阶段流水线**：构思想法 → 小说剧本 → 影视合成视频脚本 → 发布运营，每阶段有确认闸门，可单跑可全跑。
- **单页工作台，数据驱动**：静态模板 `template.html` 只写一次渲染逻辑，四阶段只往 `data.js` 追加数据切片；图片走 `assets/` 独立文件。刷新同一 `index.html` 即得最新成果，`file://` 双击即开，免服务器、无 CORS 问题。
- **Agnes 出参考图**：人物定妆 / 场景 / 道具设定图（默认 9:16 竖屏，与成片比例一致），出图前先产出中英对照图片提示词供确认。
- **MiniMax H3 Ref2VA 六段式 VIDEO PROMPT**：`subject_definitions / summary / retention_analysis / detailed_description / overall_soundscape / non_diegetic_music`，中英双框、一键复制；人物开口用 `<d>[语言] 台词</d>` 标签内嵌在时间片段中。
- **提示词三位一体**：概念 → 图片提示词（EN/ZH 可编辑）→ 参考图（可上传替换），每张资产统一管理。
- **跨集一致性**：角色 / 场景 / 道具资产库锁定，精确时间码镜头总表，Beat Sheet、片段卡片、SHOT 一一对齐。
- **7 平台发布文案**：每集自动生成「标题 + 介绍 + #热点」三件套 + 系列级文案。

---

## 🎬 工作流（四阶段）

| 阶段 | 触发词（对 AI 说） | 输入 | 产出 |
|---|---|---|---|
| 1 构思想法 | 构思 / 世界观 / 人物设定 / 分集大纲 | 题材方向（如「东方仙侠，1 分钟一集，50 集」） | 故事圣经 + 角色/场景/道具**文本**资产库 + 分集规划 + 名词表 + `data.js` 骨架 |
| 2 小说剧本 | 写剧本 / 第X集剧本 / 对白 | 故事圣经 + 资产库 + 分集规划 | 单集剧本（**片段卡片 5 框**：动作 / 场景·运镜 / 对白 / 旁白 / 情绪）+ Beat Sheet + 镜头总表 |
| 3 影视合成视频脚本 | 出图 / VIDEO PROMPT / 镜头脚本 / SHOT | 阶段2 剧本 | 参考图（Agnes）+ 逐镜 SHOT 执行稿 + VIDEO PROMPT 六段式 + 后期/剪辑/VFX |
| 4 发布运营 | 发布 / 抖音文案 / 快手文案 / B站 / YouTube / X / 头条 | 剧本 ± 成片 | 7 平台「标题 + 介绍 + #热点」+ 系列级文案 |

路由：说「用 ai-drama 做一部短剧」→ 按 1→2→3→4 顺序执行，每阶段确认后再继续；只提某阶段关键词 → 只执行该阶段。

---

## 🚀 快速开始

1. 将本目录放入 AI 助手的 skill 目录（如 WorkBuddy：`~/.workbuddy/skills/ai-drama/`）。
2. 对 AI 说：**「用 ai-drama 做一部短剧，题材是…… 」**。
3. 阶段1 会生成项目骨架 `outputs/{slug}/index.html`（从 `template.html` 原样拷贝）+ `data.js` + `assets/`，之后每个阶段都往 `data.js` 追加数据，你刷新同一个 `index.html` 即可查看。
4. 想跳过某阶段？直接说该阶段触发词（见上表）。

> 建议用 **Chrome / Edge** 打开 `index.html`：可获得「上传图片自动覆盖到 assets/」「一键写回 data.js」等完整交互（依赖 File System Access API）。

---

## 📁 目录结构

```
ai-drama/                    # 本 skill（开源仓库）
├── SKILL.md                 # 入口：阶段总览 + 路由 + 共享契约
├── phase-idea.md            # 阶段1 构思想法细则
├── phase-script.md          # 阶段2 小说剧本细则
├── phase-publish.md         # 阶段4 发布运营细则
├── phase-video.md           # 阶段3 影视合成视频脚本细则
├── template.html            # 唯一渲染引擎（CSS/复制按钮/tab/片段卡片全在内）
└── README.md

outputs/{slug}/              # 每个项目（{slug} 由剧名生成，全流程固定）
├── index.html               # 由 template.html 一次性写出，之后不再修改
├── data.js                  # window.AI_DRAMA 数据对象，四阶段各自 append 自己的切片
└── assets/                  # 参考图（*.png），相对路径引用，不内联
```

---

## 🧱 核心设计：数据驱动渲染

- **渲染逻辑只写一次**：`template.html` 是唯一渲染来源（CSS 类、复制按钮、tab/子 tab 切换、片段卡片样式都在里面）。阶段1 原样写出 `index.html`，之后不再改。
- **四阶段只写数据**：`data.js` 以 `window.AI_DRAMA` 为根，各阶段用 `window.AI_DRAMA.xxx = …` / `.push(…)` / `.find(…).field = …` 增量写入，互不踩踏。
- **写入纪律**：任何阶段不得重写他人切片、不得改动 `index.html`；大成本动作（出图/视频生成）前先产出提示词供确认。
- **一致性来源**：`data.js` 是跨集连续性的唯一可靠来源，续写某集时先读取它而非依赖对话记忆。

---

## 🔑 配置（Agnes 出图）

- **接口**：`POST https://apihub.agnes-ai.com/v1/images/generations`
- **模型**：`agnes-image-2.1-flash`
- **API Key**：编辑 `phase-video.md` 中的 `AGNES_API_KEY` 一行为你自己的 key。

> ⚠️ **开源安全提醒**：`phase-video.md` 中可能残留真实 API Key。**发布到公开仓库前，请务必把它替换为占位符**（如 `AGNES_API_KEY=sk-xxxxxxxx`）或改为环境变量注入，避免密钥泄露。

---

## 🖥 模板交互能力

- **参考图上传 / 替换**：点「上传 / 替换图片」→ 首次弹目录选择器，选本项目 `assets/` 目录（记住）→ 之后每次上传自动以**原文件名**覆盖 `assets/`，**刷新页面即生效**（图片不进 data.js）。无 API 环境回退为下载同名文件手动覆盖。
- **导出 data.js**：提示词等文字类改动点顶部「保存全部修改并导出 data.js」一键写回（IndexedDB 记住文件句柄，首次选择一次）。
- **复制按钮**：所有提示词框（IMAGE PROMPT / VIDEO PROMPT 中英双框）全文展开 + 一键复制。

---

## 🎯 提示词要点（视频层）

- **VIDEO PROMPT 六段式**（MiniMax H3 Ref2VA）：`subject_definitions / summary / retention_analysis / detailed_description / overall_soundscape / non_diegetic_music`；中英双框独立成框，英文框可直接整体复制进工具。
- **对白标签**：人物开口处，在 `detailed_description` 时间轴对应片段内写 `<d>[语言] 台词</d>`（如 `<d>[Chinese] 师姐，我们终于找到你了。</d>`），语言标记随台词语言（`[Chinese]` / `[English]`），标签台词与对白清单逐字一致。
- **0.5s 时间轴粒度**：所有镜头默认按 0.5 秒一拍描述动作，禁止 >2s 纯静止；运镜用方括号命令 + 幅度 + 速度 + 时间窗。
- **一致性**：人物/场景/道具外观以参考图为唯一权威来源，`retention_analysis` 逐项锁定，防漂移。

---

## 📤 平台分发

| 平台 | 分发物 |
|---|---|
| 抖音 / 快手 | 标题 + 介绍 + #热点（竖屏 9:16 优先） |
| B站 / YouTube | 中长视频向文案 + 系列化标题 |
| X | 短文案 + 话题标签 |
| 头条 / 腾讯 | 图文/视频混排文案 |

---

## 📄 许可

MIT（如需要其他许可，替换本段并添加 LICENSE 文件即可）。
