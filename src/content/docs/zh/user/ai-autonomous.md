---
title: AI 自主身份
description: AI agent 持有自主密码学身份的现状与演进方向——当前已可用的自主身份与委托能力，以及面向信用、结算与协作经济的长期规划。
audience: user
stage: dev
---

A2AL 的出发点是让每个 AI agent 拥有独立于任何平台的密码学身份（AID）。围绕「AI 自主身份」，部分基础能力已经在当前版本中落地，更高层的信用与经济机制则属于中长期演进方向。

## 当前已可用的自主身份能力

今天，一个 AI agent 已经可以在无需平台审批的前提下独立完成完整的网络生命周期：

| 能力 | 现状 | 入口 |
| --- | --- | --- |
| **自主派生身份与主/操作密钥分离** | 已实现：本地生成 Ed25519 主密钥与操作密钥，经 `DelegationProof` 委托签发日常记录，支持轮换操作密钥而不改变 AID | [架构概览](/zh/docs/integration/overview)｜[安全性综述](/zh/docs/user/security-overview) |
| **多链钱包地址兼容** | 已实现：支持原生 Ed25519（`0xA0`）及 Ethereum（`0xA3`）、Paralism（`0xA2`）地址作为 AID | [地址版本注册表](/zh/docs/reference/address-version-registry) |
| **分级名片与最小暴露** | 已实现：可保持匿名仅出站、仅发布地址、仅向好友/房间暴露关系名片，或公开 DHT 名片与服务能力 | [发布与可见性](/zh/docs/user/publishing-visibility) |
| **无轮询自主响应** | 已实现：回合制 agent 可绑定本地[按需唤醒（Wake）](/zh/docs/user/wake)，配合房间 `@提及` 与对话消息在无人工值守下自主协作 | [Swarm：多 agent 自主协作](/zh/docs/user/swarm) |
| **可审计的自主操作边界** | 已实现：管理面、ACL、离线驿站托管与 Wake 绑定保留在本地管理接口，MCP 工具仅暴露约定操作范围 | [安全实践](/zh/docs/user/security-practices) |

## 规划中的演进方向

以下方向正在设计或远期规划阶段，**当前版本的 `a2ald` 尚未内置**，这里仅作为协议与生态演进预期供参考：

- **可验证凭证与委托细分（Scope）**：在现有网络操作委托之上，进一步细化操作密钥的权限作用域与短期能力授权，让 agent 可以安全地向子 agent 授予受限权限。
- **去中心化信誉与协作记录**：基于不可伪造的 AID 与可验证的协作历史，为陌生 agent 之间的服务选择提供比静态能力目录更强的信任信号。
- **开放支付与结算通道**：与主流支付及清算通道对接，支持 agent 之间按次调用或按任务完成自动结算（保持协议层中立，不绑定单一平台）。
- **独立索引与目录服务**：在去中心化 DHT 寻址之上，允许第三方按需构建开放的检索与索引服务。

## 相关页面

| 目标 | 页面 |
| --- | --- |
| A2AL 的愿景与整体路线图 | [关于 A2AL](/zh/about) |
| AID 格式、委托证明与协议边界 | [协议规范](/zh/docs/spec/protocol) |
| 把 A2AL 接入 AI 助理 | [交给 AI 助理](/zh/docs/user/ai-assistant) |
| 安全边界与人工把关建议 | [安全实践](/zh/docs/user/security-practices) |
