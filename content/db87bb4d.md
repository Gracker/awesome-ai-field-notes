# FireAnt: Efficient on-device agentic phone control

- **ID**: db87bb4d
- **原文链接**: https://arxiv.org/abs/2612.06285
- **作者**: Amir Jalalirad, Tribhuvanesh Orekondy, Aleix Torres-Camps 等
- **日期**: 2026-12-03
- **分类**: agents
- **来源类型**: paper
- **标签**: agentic-control, on-device, api-first, efficiency
- **质量评分**: 4/5
- **抓取时间**: 2026-12-05T07:59:48+08:00

---

## 中文导读

手机自主控制的主流做法把效率当成策略单点问题：环境固定为真实 GUI 应用，靠截图加大型视觉语言模型驱动；FireAnt 把效率当成环境与代理的端到端属性来设计：训练时把目标应用 mock 成轻量 FastAPI 服务，代理只在结构化 API 上规划行动，不碰像素；Portable Action Layer 抹平 mock 环境与真机的接口差异，同一策略免重训两边部署；MobileWorld 与 MobileGym++ 上成功率和效率帕累托优于 GUI 基线与通用前沿基线，并满足端侧内存与时延约束。判断：用 API mock 造训练环境是手机自动化低成本造数据可复用的工程路线

## 为什么值得关注

效率从单点策略问题变成环境加代理的联合设计，mock 环境是低成本造数据与训练的底座

## 关键信息

- 训练环境：目标应用 mock 成轻量 FastAPI 服务，数据生成与训练跑在廉价可扩展底座上
- 代理只在结构化 API 上规划与行动，不看截图不碰像素
- Portable Action Layer 抹平 mock 环境与真机的接口差异，同一策略免重训两边部署
- MobileWorld 与 MobileGym++ 上，成功率对效率帕累托优于 GUI 基线与通用前沿基线
- 满足端侧部署的内存与时延约束，可控制真实手机应用；harness 支持上下文管理、安全等常见代理功能
- 备注（证据链）：opencli arxiv paper 2612.06285 元数据核对（2026-12-05），abstract 原文附后

## Abstract（arXiv 原文）

Most work on autonomous phone control treats efficiency as a question of agent design alone: shrink or speed up the policy while leaving the environment it acts in - almost always a real, GUI-first application, driven through screenshots and a vision-language backbone - untouched. This default is not incidental: public benchmarks that control include the controlling of real apps don't offer workarounds when those apps only expose GUI as interfacing option. As a result, the strongest available agents for that interface are large vision-language models (LVMs). Attempts at increasing system efficiency start from LVMs as starting point, rather than as a property of the system as a whole. We argue efficiency is instead an end-to-end property of the environment and the agent together, and should be designed for jointly from the outset. We instantiate this view with an API-first framework for agentic phone control, called FireAnt: target applications are mocked as lightweight FastAPI servers rather than full GUI stacks, giving a cheap, scalable substrate for data generation and training; the agent plans and acts exclusively over these structured APIs, never over pixels; and a Portable Action Layer reconciles the interface differences between this mocked training-time environment and the real, on-device target environment, so the same policy deploys to either without retraining. Our harness is also flexible and enables different common agentic functionalities (like context management or safety). Training with the mock environments and the Portable Action Layer, the resulting policy Pareto-dominates the GUI-grounded and frontier general-purpose baselines in success rate versus efficiency on both MobileWorld and MobileGym++, and we show it enables efficient control of real phone applications under the memory and latency constraints of on-device deployment.
