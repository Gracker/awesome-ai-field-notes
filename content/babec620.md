# Introducing Nano Banana 3

- **ID**: babec620
- **原文链接**: https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3
- **作者**: Google DeepMind (Bea Alessio, Nicole Segaran)
- **日期**: 2026-12-08
- **分类**: models
- **来源类型**: article
- **标签**: image-generation, google, gemini, editing, layers, product
- **质量评分**: 4/5
- **抓取时间**: 2026-12-09T20:22:36Z

---

## 中文导读

Google DeepMind 于 2026-12-08 发布 Gemini 家族新图像模型 Nano Banana 3，主打精确的创作控制。能力核心是空间理解：从点选、涂鸦或提示描述中识别并隔离物体的像素边界，编辑单个物体时场景其余部分完全不动；可以把平面图片拆成背景、物体、文字多个独立图层，并自动补全每层背后被遮挡的内容，逐层修改互不干扰。精确控制包括按 hex 码重上色、按字体名重排版文字、透明背景导出（贴纸、图标、素材抠图）。

API 与 Google Flow 可请求 SVG 输出，从静态图层升级为可实时编辑的文字与场景感知特效：阴影动态变化、标签贴合曲面、反射随水面等背景元素反应。改进项覆盖多轮编辑一致性（跟随演进的请求而构图稳定）、角色与产品跨场景可辨、文字渲染与图内翻译本地化、原生 1K/2K 输出可放大至 4K/8K、多参考图统一品牌风格，并依托 Gemini 的现实世界知识与网络搜索更准确渲染真实主题。当日全球铺开：Gemini app、Google Search、AI Studio/Gemini API、Google Flow、Gemini for business，并进入 Adobe、Figma Weave、Comfy、Unreal Engine 等创意工具；每张生成或编辑的图都带 SynthID 水印与 C2PA Content Credentials，可在 Gemini app、Google Search、Chrome 内查验来源。

## 为什么值得关注

图像生成正在变成图层化的编辑工作流：选区隔离、图层拆分、hex 级调色、SVG 可编辑文字，生成模型在设计工具的工作方式上又推进一步。对做创意工具或内容生产管线的人，这是短期内需要对齐的能力清单；对关注内容溯源的人，SynthID + C2PA 全量覆盖是可查验的配套样本。

## 关键信息

- 发布：2026-12-08，Google DeepMind
- 空间理解选区：点选/涂鸦/提示隔离物体像素边界，单物编辑不动其余场景
- 图层拆分：平面图拆成背景/物体/文字图层，自动补全被遮挡内容
- 精确控制：hex 码重上色、字体名重排版、透明背景导出
- SVG 输出（API/Google Flow）：可实时编辑文字 + 场景感知特效
- 改进：多轮一致性、角色跨场景一致、文字渲染与图内翻译、1K/2K 原生输出放大至 4K/8K、多参考图风格统一
- 可用性：Gemini app / Search / AI Studio / Gemini API / Flow / Workspace；Adobe、Figma Weave、Comfy、Unreal Engine 集成
- 溯源：每张图带 SynthID 水印 + C2PA Content Credentials，SynthID Detector 可上传查验

## English Summary

Google introduces Nano Banana 3, its newest image generation and editing model in the Gemini family, built around spatial understanding of scenes: it isolates object pixel boundaries from a tap, doodle, or prompt; splits flat images into editable background/object/text layers, filling in hidden content behind each piece; and supports exact hex recoloring, transparent-background exports, and SVG outputs with live editable text and scene-aware effects via the API and Google Flow. Multi-turn consistency follows evolving requests while keeping composition stable; subject consistency keeps characters recognizable across scenes; text rendering and localization improve; native 1K/2K outputs upscale to 4K and 8K. It is rolling out across Google tools, Adobe, and Figma, with integrations in Adobe, Figma Weave, Comfy, and Unreal Engine.

## 依据与本地证据

- 抓取方式: opencli web read（blog.google，返回全文 markdown 约 18.6KB）
- 抓取核对: Fetched 2026-12-10；页面署名 Dec 08, 2026，Bea Alessio / Nicole Segaran (Google DeepMind)；能力清单、合作伙伴引语与 SynthID/C2PA 段落均在正文内核对
- 原文: https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3
