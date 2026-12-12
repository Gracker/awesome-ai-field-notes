# Amazon's Ergo Open Weights Model - The Batch #383

> Source: https://www.deeplearning.ai/the-batch/issue-383/
> Author: DeepLearning.AI (The Batch)
> Date: 2026-12-11
> 分类: models / 评分: 4 / 抓取: 2026-12-12 (evening intake)

## 核心内容

Amazon 开源 Ergo：为 coding agent 打造的 MoE，总参 1.1T 每 token 激活 55B，上下文至约 1M，五档常开推理加工具调用与结构化输出。Artificial Analysis 加权 intelligence index 约 38，开源权重中第二，仅次于 Kimi K3.1 Pro 的 47；任务完成时间约为 Kimi 五分之一，成本不足一半，另有 Trainium3 的 Turbo 预览约 2200 tok/s。权重挂 Hugging Face，自定义开放权重许可证，多数商业可用而大型托管商需另议。同期还收录 NSA 加速后量子迁移（OpenAI 与 Anthropic 独立发现经典 ECC 攻击路径并通报）与 Meta Muse Charm 硬件。

## Obsidian 证据摘录 (来源笔记: Hermes 定时任务/AI-前沿一手源/2026-12-12-AI前沿一手源_GPT63-Astra-Ergo-TRACE.md, 23284 bytes)

### News · Amazon Ergo（开源权重）
- **Ergo**：为 coding agents 打造的 MoE，**总参 1.1T / 每 token 激活 55B**；上下文至约 1,048,576；输出至 131,072；AA 页述约 338 tok/s。
- **AA Intelligence Index v5.0.2 加权约 38**：开源权重中第二，仅次 **Kimi K3.1 Pro（47）**，略高于 Tencent Hy4（35）；任务完成时间约 Kimi 的 1/5、成本不足一半。
- 能力：五档常开推理（low…max）、工具调用、结构化输出、prompt cache、Bedrock Web search；**Turbo** 预览（Trainium3 + SRAM 芯片页述可达 ~2200 tok/s 输出）。
- 权重：Hugging Face；自定义 **Amazon Ergo Open-Weights License**（多数商业可用；大型托管服务商需另协议）。

同期 The Batch #383 还收录：NSA 敦促加速 post-quantum 迁移，OpenAI 与 Anthropic 称在未发布模型测试中独立发现现有密码学弱点并已向 NSA 披露（集中在 ECC，非量子）；Meta Muse Charm $299 设备；KAIST WikiTrace 代理记忆（gain 65% / regression 5% 分开统计）。

---
Grounding: full original article archived in the vault note above (fetched 2026-12-12); summary and excerpt quote that note verbatim.
