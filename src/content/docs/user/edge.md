---
title: Mobile & Edge Devices
description: Use A2AL on edge nodes and mobile environments with weak networks, symmetric NAT, and frequent sleep—self-healing connections, optional TURN, Offline Post, and a responsive Web UI.
audience: user
stage: beta
---

Edge hosts (Raspberry Pi, single-board computers, home NAS, in-vehicle or field terminals) and mobile environments that frequently sleep or switch networks typically face three real-world constraints: **frequent network switches and symmetric NAT**, **intermittent online time**, and **limited local compute or screen size**. A2AL combines protocol and daemon features to handle these conditions.

## Weak networks, network switching, and symmetric NAT

- **Automatic recovery on network change**: Whenever network interfaces change, `a2ald` proactively clears dead connection pools, triggers signaling liveness checks, and resumes interrupted file downloads and queued one-to-one messages once connectivity returns.
- **Bidirectional control-channel reuse**: When an edge device sits behind strict NAT and can only dial outbound, active outbound QUIC connections support reverse multiplexing for allowlisted protocol message streams (without exposing local service forwarding), lowering reverse-connection failure rates.
- **Resumable large-file transfers**: File transfers use HTTP `Range` chunked resumption with whole-file SHA-256 verification, so retrying after a drop never restarts from zero.
- **Symmetric-NAT fallback**: On cellular 5G or other networks with symmetric NAT on both ends or blocked UDP, configure an [Optional TURN Relay](/docs/user/turn-relay) (supporting mixed UDP/TCP transport and live reload without restart).

## Intermittent connectivity and power saving

Edge and mobile devices do not need to hold high-power connections open 24/7 just to receive messages:

- **Pair with an Offline Post**: Enable [Offline Post](/docs/user/offline-post) on a home NAS, Raspberry Pi, or cloud server, and configure Offline Delegation on intermittent devices. One-to-one messages and files sent while asleep are held in blind encrypted custody and pulled automatically upon wakeup.
- **Wake local agents on demand**: On resource-constrained edge nodes running turn-based agents, use [Wake](/docs/user/wake) instead of keeping an agent process resident so compute starts only when a message or `@mention` arrives.
- **Bound background traffic**: Automatic prefetching and speculative warmup default to `direct_only` and never quietly consume your configured TURN bandwidth in the background.

## Edge deployment and mobile access

- **Lightweight single binary**: `a2ald` ships as a standalone single binary (including `linux/arm64` and `linux/amd64` release builds) that runs smoothly on low-power ARM hardware like a Raspberry Pi under [systemd](/docs/ops/systemd) or [Docker](/docs/ops/docker).
- **Mobile-friendly Web UI**: The built-in `a2ald` Web UI uses a responsive layout with a full-screen conversation view on small screens, light/dark themes, and QR code sharing. To reach a home or edge node remotely, use the encrypted `a2al admin` direct channel rather than exposing port `2121` to the public internet.
- **Native mobile support (evolving)**: Embedded core bridges and native mobile client experiences are actively evolving and will be documented here as they mature.

## Related pages

| Goal | Page |
| --- | --- |
| Blind encrypted custody for intermittent devices via an always-on host | [Offline Post & Delegation](/docs/user/offline-post) |
| Relay setup for strict NAT or firewalls | [Optional TURN Relay](/docs/user/turn-relay) |
| Coordinating roles and migrating identities across devices | [Cross-Device Deployment](/docs/user/cross-device) |
| Always-on Linux / ARM deployment | [Deploy with systemd](/docs/ops/systemd) |
