---
title: 可选 TURN 中继
description: A2AL 默认不设中心化中继，大多数场景经 QUIC 与 ICE 直连；当双端对称 NAT 或企业防火墙阻断 UDP 时，可按需自配 TURN 并支持热重载。
audience: user
---

A2AL 默认**不内置任何 TURN 服务器**（`turn_servers` 为空）。绝大多数网络组合通过直连 QUIC、UPnP 或 ICE 打洞即可点对点连通，全程不经过中继。

只有当所有直连与打洞路径都物理受阻时——典型场景是**双端均处于对称 NAT 之后**（例如部分移动 5G 网络），或企业防火墙 / VPN 直接丢弃 UDP 流量——才需要自行配置外部 TURN 中继。

## 默认原则：调用方付费（Caller-Pays）

默认策略下，**只需要主动发起连接的一方配置 TURN**。被调用端默认接受对端通过 TURN 转发来的入站连接（`inbound_relay = "accept"`），无需自己购买或配置 TURN，也不会为访客分配本机 TURN 额度。

## 隐私与零中继边界

- **直连优先，仅兜底使用**：只有直连与打洞均失败、且本端允许使用中继时，才会回退到 TURN。
- **全程端到端加密**：经过 TURN 转发的仍是带双向 TLS 1.3 的 QUIC 加密数据包，两端身份由各自 AID 密钥验证。TURN 服务器**无法读取、篡改或冒充你的应用数据**（与所有网络中继一样，它只能看到外层传输元数据：对端 IP/端口、时间、流量体积，以及 `hmac` 模式未显式指定 `username` 时默认使用的 `node_aid`）。
- **彻底关闭第三方转发**：如果安全策略要求任何流量都绝不经过第三方中继，可同时设置：
  - `disable_relay = true`（全局或按次请求）：禁止出站连接使用 TURN；
  - `inbound_relay = "reject"`：拒绝任何经由对端 TURN 转发的入站连接。
  两者同时启用后，物理上必须走中继的路径会直接失败，而不是静默回退。
- **后台无静默中继流量**：自动附件预取与投机性预热等后台动作固定为直连模式（`direct_only`），不会在背后悄悄消耗 TURN 流量；只有显式的用户连接与下载才按策略使用 TURN。

## 配置方式与热重载

可通过三种方式配置，修改 `turn_servers`、`disable_relay`、`inbound_relay` 后**立即热生效，无需重启 `a2ald`**：

- **Web 面板**：**Node → 配置 → 编辑 → `+ TURN`**；
- **REST API**：`PATCH /config`；
- **配置文件**：编辑 `<数据目录>/config.toml` 中的 `[[turn_servers]]`。

### 三种凭据模式

| 模式（`credential_type`） | 适用场景 | 关键字段 |
| --- | --- | --- |
| **`http`**（别名 `rest_api`） | 商业 TURN 凭据接口（Cloudflare Calls、Metered、Twilio 等）或自定义 `a2al-http-v1` 凭据网关 | `credential_url`、`method`（`GET` / `POST`），按需填 `credential`（`Authorization` 头）、`headers`、`body`。兼容标准 W3C `RTCIceServer` 响应，接口返回 `urls` 时可省略本地 `urls`。仅在对接校验节点 AID 的 `a2al-http-v1` 网关时开启 `sign_aid = true` |
| **`hmac`** | 自建 `coturn`（`use-auth-secret`，推荐） | `urls`（建议同时列出 `?transport=udp` 与 `?transport=tcp`，以便防火墙禁 UDP 时切到 TCP）、`credential`（共享密钥）、可选 `ttl_seconds`（默认 `3600`）；省略 `username` 时默认用本节点 `node_aid` |
| **`static`** | 固定用户名与密码的 TURN 服务 | `urls`（或 `url`）、`username`、`credential` |

```toml
# 示例：自建 coturn（hmac 模式）
[[turn_servers]]
urls = [
  "turn:coturn.example.com:3478?transport=udp",
  "turn:coturn.example.com:3478?transport=tcp",
]
credential_type = "hmac"
credential = "<coturn-static-auth-secret>"
ttl_seconds = 3600

disable_relay = false
inbound_relay = "accept"   # accept | provide | reject
```

## 策略选项、密钥保护与错误码

- **`inbound_relay` 三档取值**：
  - `accept`（默认）：接受对方走其自有 TURN 连入，本端不分配 TURN；
  - `provide`：本端也为入站访客分配本地配置的 TURN（被叫方付费）；
  - `reject`：仅允许直连入站，拒绝所有经中继的入站连接。
- **凭据只留在本机**：TURN 凭据绝不发布到 DHT。`GET /config` 与面板会将密钥脱敏显示为 `***`（`credential_url` 查询串脱敏为 `?***`）。编辑非密钥字段（如调整 `ttl_seconds` 或增删 `tcp` 端口）时，保持 `***` 不变即可保留原密钥；对新建或无法唯一匹配的条目提交 `***` 会返回 HTTP `400`。
- **相关错误码**：
  - `HTTP 412 relay_required`：直连失败，但配置或本次调用设置了 `disable_relay` / `direct_only=1`；
  - `HTTP 402 relay_quota_exceeded`：TURN 凭据网关返回配额用尽（直连路径不受影响）。

## 相关页面

| 目标 | 页面 |
| --- | --- |
| 完整配置项与热改字段清单 | [配置](/zh/docs/ops/config) |
| 加密直连与隐私边界 | [安全性综述](/zh/docs/user/security-overview) |
| 连通失败与错误码排查 | [故障排查](/zh/docs/user/troubleshooting) |
| Go SDK 中的 `TURNServers` 与热重载 | [Go SDK](/zh/docs/integration/go-sdk) |
