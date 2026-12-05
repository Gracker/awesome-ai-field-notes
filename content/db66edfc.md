# Afterglow: Test-Time Detection of Visually Triggered Backdoors in GUI Agents

- **ID**: db66edfc
- **URL**: https://arxiv.org/abs/2612.05190
- **Author**: Zhifang Zhang et al. (7 authors)
- **Date**: 2026-12-03
- **Category**: agents
- **Type**: paper
- **Tags**: gui-agents, backdoor-detection, security, test-time
- **Score**: 4/5
- **Fetched**: 2026-12-05T23:40:00+08:00

---

## 中文导读

GUI agent 直接在用户设备上执行，视觉触发的后门能让它执行攻击者指定的动作，而干净步和触发步在扰动稳定性、注意力集中度上都分不开。作者量的是视觉证据持续性（VEP）：把截图注意力强压之后，后门动作的证据还在（对无截图基线的对数似然增益为正），正常动作的证据会消退。Afterglow 据此做测试时检测：不重训、不需要有毒样本，对预测的动作类型和点击在多个抑制因子下算 VEP，用一小撮无标注干净步定参考界、标准化分数并校准阈值，异常高的步在执行前标记给人审。多基准、多攻击、多架构多规模上比现有检测器更可靠。判断：GUI agent 部署前的安检第一次有了不动权重方案，VEP 值得记下。

## 为什么值得关注

GUI agent 部署前的安检第一次有了不重训、不要毒样本的测试时方案，VEP（视觉证据持续性）是值得记下的新度量。

## 原文/证据

### 4. Afterglow：GUI agent 后门的测试时检测

Zhifang Zhang 等 7 人 12 月 3 日发布。GUI agent 直接在用户设备上执行，视觉触发的后门能让它执行攻击者指定的动作，而干净步和触发步在扰动稳定性、注意力集中度上都分不开。作者量的是视觉证据持续性（VEP）：把截图注意力强压之后，后门动作的证据还在（对无截图基线的对数似然增益为正），正常动作的证据会消退。Afterglow 据此做测试时检测：不重训、不需要有毒样本，对预测的动作类型和点击在多个抑制因子下算 VEP，用一小撮无标注干净步定参考界、标准化分数并校准阈值，异常高的步在执行前标记给人审。多基准、多攻击、多架构多规模上比现有检测器更可靠。判断：部署 GUI agent 前的安检第一次有了不动权重的方案，VEP 这个量值得记下。
https://arxiv.org/abs/2612.05190

---

> 备注（证据链）: OpenClaw定时任务/论文流水线/2026-12-05-论文流水线.md（digest 正文经 opencli arxiv paper 核对作者/日期/URL/摘要） | https://arxiv.org/abs/2612.05190
