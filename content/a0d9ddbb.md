# Taku OS: An Android System Built for Agents

- **ID**: a0d9ddbb
- **原文链接**: https://github.com/Taku-OS/taku-os
- **作者**: Taku-OS
- **日期**: 2026-11-18
- **分类**: agents
- **来源类型**: repo
- **标签**: agents, android, open-source, on-device, aosp
- **质量评分**: 3/5
- **抓取时间**: 2026-12-09T15:41:37Z

---

## 中文导读

Taku OS 是一个把 agent 做进系统层的 Android 发行版，11 月 18 日建仓、本周仍在活跃提交，现在以 Apache-2.0 开源了系统组件、agent UI、SDK、插件宿主与 ROM 集成工具（782 stars）。它基于 Android 17，可以运行常规应用；与停在单个应用里等问题的普通手机助手不同，Taku 的 agent 作为系统的一部分，直接使用标准 Android 接口、后台显示与硬件服务，任务可以跨应用、相机输入与系统设置。

架构上最值得注意的一条是：GUI 暴露的每个设置，agent 都能通过同一数据源（source of truth）触达——这把权限边界从 API 方法面收窄到设置面。模型侧支持 BYOK 或 ChatGPT 订阅登录。上手路径包括 Pixel 9（tokay）真机 ROM 与 ARM64 模拟器镜像（Apple Silicon M1+ 可跑），另有 30 秒的本地 SDK 快速开始。Research Preview 是 userdebug 测试签名构建，文档明确警告：刷入后绝不要重锁 bootloader，不要装在主力工作机或银行手机上。

## 为什么值得关注

这是端侧 agent 权限上限的少见公开样本：系统级 agent、跨应用执行、与 GUI 共享设置源，比普通 assistant 沙箱激进得多。对研究 Android agent 形态与权限设计的人，这个仓库是可读源码的一手材料；对普通用户，它仍是 Research Preview，只适合实验机。

## 关键信息

- Apache-2.0 开源：系统组件、agent UI、SDK、插件宿主、ROM 集成工具（782 stars）
- 基于 Android 17，agent 在系统层使用标准接口、后台显示与硬件服务
- GUI 暴露的每个设置 agent 都可通过同一 source of truth 触达
- BYOK 或 ChatGPT 订阅两种模型接入
- Pixel 9 (tokay) ROM + ARM64 模拟器镜像 + 30 秒本地 SDK
- Research Preview 警告：勿重锁 bootloader，勿装主力机

## English Summary

Taku OS open-sources an agent-first Android system layer (Apache-2.0, 782 stars): built on Android 17 and running regular apps, the on-device agent lives inside the system, using standard Android interfaces, background displays and hardware services directly; tasks can span apps, camera input and system settings, and every setting exposed to the GUI is reachable by the agent through the same source of truth; bring your own model API key or sign in with a ChatGPT subscription; the repo ships system components, agent UI, SDK, plugin host and ROM integration tooling, while the full AOSP/LineageOS tree and hosted services stay separate; it targets a Pixel 9 (tokay) research preview plus ARM64 emulator images, ships userdebug test-key builds, and the docs warn never to re-lock the bootloader or flash it on a primary phone.

## 依据与本地证据

- 抓取方式: curl 直连（本 cron 环境 opencli web read 不可用）
- 抓取核对: Fetched 2026-12-09 via GitHub API + raw README (stars 782, created 2026-11-18, pushed 2026-12-09, license Apache-2.0, docs.taku.ai).
- 原文: https://github.com/Taku-OS/taku-os
