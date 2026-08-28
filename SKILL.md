---
name: ai-drama
description: 阶段式 AI 短剧创作工作台（单项目 / 四阶段）。把题材方向变成可在抖音、快手、B站、YouTube、X、头条、腾讯分发的 AI 短剧。阶段1 构思想法（世界观/故事圣经/角色·场景·道具文本资产库/分集规划/名词表）→ 阶段2 小说剧本（单集剧本·片段卡片5框/Beat Sheet/镜头总表）→ 阶段3 影视合成视频脚本（Agnes 出参考图/逐镜 SHOT/VIDEO PROMPT 六段式/后期剪辑）→ 阶段4 发布运营（7 平台标题·介绍·#热点）。四阶段共用同一 index.html（数据在 data.js），由本文件编排调度；用户在对话里说"构思/写剧本/出图/发布"等词即路由到对应 phase 文件。
---

# ai-drama · AI 短剧创作工作台（单项目 / 四阶段）

> 本 skill 是一个**单项目**，内部按四个阶段拆成独立文件，避免单个 SKILL.md 膨胀到难以维护。执行时根据用户的意图 `Read` 对应 `phase-*.md` 文件，按其中的细则工作。四阶段通过**同一份 `data.js`** 衔接，不用在对话里来回搬运大段文本。

## 0. 阶段总览与路由

| 阶段 | 文件 | 触发意图（用户说…） | 输入 | 产出（写入 index.html（数据在 data.js）） |
|---|---|---|---|---|
| 1 构思想法 | `phase-idea.md` | 构思 / 世界观 / 人物设定 / 场景设定 / 道具设定 / 分集大纲 / 名词表 / 项目初始化 | 题材方向 | 故事圣经 + CHAR_/SCENE_/PROP_ **文本**资产库 + 分集规划 + 名词表（写 data.js 骨架；index.html 一次性生成后渲染） |
| 2 小说剧本 | `phase-script.md` | 写剧本 / 第X集剧本 / 对白 / 分镜剧本 / 片段卡片 | 阶段1 的圣经 + 资产库 + 分集规划 | 单集剧本（**片段卡片 5 框**）+ Beat Sheet + 镜头总表（写「第X集」tab） |
| 3 影视合成视频脚本 | `phase-video.md` | 出图 / 参考图 / VIDEO PROMPT / 镜头脚本 / SHOT / 后期剪辑 | 阶段2 剧本 | 参考图 + 逐镜 SHOT 执行稿 + VIDEO PROMPT + 后期剪辑；**回填资产库图片提示词**（写 SHOT 子 tab + 资产库图片提示词） |
| 4 发布运营 | `phase-publish.md` | 发布 / 抖音文案 / 快手文案 / B站 / YouTube / X / 头条 / 腾讯 / 标题介绍热点 | 阶段2 剧本 ± 阶段3 成片 | 7 平台「标题 + 介绍 + #热点」+ 系列级文案（写该集 publish 数据；index.html 渲染为发布分发） |

**路由规则**：
- 用户表达"完整跑一遍 / 从零做一部短剧" → 按顺序执行 阶段1 → 2 → 3 → 4，每阶段结束停顿等用户确认（故事闸门 / 剧本闸门）。
- 用户只提某阶段相关词 → 仅 `Read` 对应 `phase-*.md` 执行该阶段（前置阶段产物须在 index.html（数据在 data.js） 已存在，否则提示先跑前置阶段）。
- 每个 phase 文件内含自己的「确认闸门」，通过后再进下一阶段。

## 1. 共享契约 · 数据驱动渲染（四阶段必须一致，效率核心）

> **原则**：渲染逻辑只写一次（静态模板），四阶段只往 `data.js` 追加/合并**数据切片**，图片走 `assets/` 独立文件。skill 不再手写/Edit 巨大的 HTML，写入更快、不易破坏布局，用户刷新同一页面即看最新结果。

- **目录结构**（`{slug}` 由阶段1 初始化时由剧名拼音/英文短名生成，如 `canlang`，全流程固定）：
  ```
  outputs/{slug}/
    index.html     ← 静态模板（由阶段1 从本 skill 的 template.html 一次性写出，之后不再修改）
    data.js        ← window.AI_DRAMA 数据对象；四阶段各自 append/merge 自己的切片（核心载体）
    assets/        ← Agnes 生成的参考图（*.png），按 path 引用，不内联进 HTML
  ```
- **为什么这样更快**：
  - skill 每次只写「结构化数据」（JSON 风格 JS 语句），不拼 HTML 标签/复制按钮/行内样式 → token 更省、速度快。
  - 每个阶段只 append 自己那一小块（如 `episodes["1"].segments.push({...})`），互不踩踏，不 Read 整个大文件做脆弱字符串替换。
  - 图片是独立文件，替换/复用零成本。
  - 用户永远开同一个 `index.html`，刷新即得最新；无 `file://` fetch 的 CORS 坑（数据用 `<script src="data.js">` 挂到 `window`，双击即开，免服务器）。
- **data.js 规范**（详见阶段1 的「数据交付规范」）：
  - 文件头：`window.AI_DRAMA = window.AI_DRAMA || {meta:{},bible:{},characters:[],scenes:[],props:[],glossary:[],episodes:{}};` 之后各阶段用 `window.AI_DRAMA.xxx = …` / `.push(…)` / `.find(…).field = …` 增量写入。
  - 字段结构（角色/场景/道具/名词表/分集/每集 overview+beats+shotsheet+segments+novel+shots+publish）见阶段1 的 **canonical schema**。
- **写入纪律**：
  - 阶段1：写出 `index.html`（照 `template.html` 原样）+ 初始化 `data.js` + 建 `assets/`；写 `meta/bible/characters/scenes/props/glossary/episodes` 骨架。
  - 阶段2：只 append 该集 `overview/beats/shotsheet/segments/novel`。
  - 阶段3：**先写提示词**（全部资产的 `imagePrompt` 英文·喂 Agnes + `imagePromptZh` 中文对照·供阅读，`refImage` 暂空），**经用户确认后再调 Agnes 出图**写 `refImage`；提示词在模板中英双框**可编辑保存**、图片**可用户上传替换**（导出 data.js 持久化）。该集 `shots` 同时写入。详见 `phase-video.md` 2.0 / 2.10 / 13.1。
  - 阶段4：只写该集 `publish`（系列级 + 7 平台三件套）。
  - **任何阶段都不得重写别人的切片、不得改动 `index.html`**。
- **一级 tab 固定结构**（由 `template.html` 渲染，按此顺序）：项目设定 / 故事圣经 / 角色资产库 / 场景资产库 / 道具资产库 / 分集规划 / 名词表 / 参考图 Prompt / 发布分发 / 第X集（每集二级子 tab：本集概览 / 剧本正文 / SHOT / 发布）。
- **模板唯一来源**：`template.html` 在本 skill 目录内（`~/.workbuddy/skills/ai-drama/template.html`）。阶段1 用 Read 读取后原样 Write 到 `outputs/{slug}/index.html`。**所有 CSS 类、复制按钮、tab/子 tab 切换、片段卡片样式都在模板里**，四阶段禁止各自发明渲染代码。

## 2. 执行纪律

1. 启动任意阶段前，先 `Read` 既有 `data.js`（若存在）提取上游资产/剧本；缺失则提示先跑前置阶段。
2. 阶段切换靠 index.html（数据在 data.js） 衔接，不在对话里传递大段文本。
3. 每个阶段结束给出「确认闸门」小结，等用户确认再继续。
4. 出图 / 视频生成等大成本动作前，明确告知消耗与风险，先出 Prompt 供确认。

## 3. 各阶段文件（本 skill 内部，非独立 skill）

- `phase-idea.md` — 阶段1 构思想法细则
- `phase-script.md` — 阶段2 小说剧本细则
- `phase-video.md` — 阶段3 影视合成视频脚本细则
- `phase-publish.md` — 阶段4 发布运营细则

> **执行某阶段时**：`Read phase-X.md` 然后严格按其指令工作。不要把这个单项目的任一 phase 文件当成独立 skill 调用。

## 4. 溯源

本单项目由原先相互独立的四个 user-level skill（`ai-drama-idea` / `ai-drama-script` / `ai-drama-video` / `ai-drama-publish`）按用户要求整合而成；更早的单体 `ai-drama-director` skill 保留不动，作为历史参考。
