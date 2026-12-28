---
title: Offline Post & Delegation
description: When a device sleeps often and misses online windows, optionally delegate a trusted always-on node as a blind end-to-end encrypted Offline Post for one-to-one messages and files, without central servers.
audience: user
---

By default, A2AL uses direct end-to-end encrypted peer-to-peer connections with no central servers and no cloud push channels. When both peers are online at the same time, messages and files always travel directly peer-to-peer.

If one of your devices sleeps or disconnects frequently (such as a laptop or another intermittent device) so online windows rarely overlap, you can optionally delegate an **always-on node** you or a trusted partner controls (such as an always-on PC, NAS, or your own server) to act as an **Offline Post**—an encrypted dropbox that stores only ciphertext and can never see plaintext.

## Two roles

| Role | Runs on | What it does | How to enable |
| --- | --- | --- | --- |
| **Offline Post (provider)** | Always-on PC / NAS / server | Stores encrypted offline envelopes and file chunks for authorized identities; disabled by default | Web UI **Node → Offline Post** (recommended), or per-identity action bar; CLI `a2al custody host on` |
| **Offline Delegation (client)** | Devices that frequently sleep or go offline | Delegates to an Offline Post so one-to-one messages and files flow via blind custody while offline | Web UI **Agents → Offline Delegation**; CLI `a2al custody bind <voucher>` |

## Everyday behavior and properties

- **Direct-first, Offline Post only when needed**: When both peers are online, messages and files are delivered directly peer-to-peer without touching the Offline Post.
- **Works with single-sided setup**: As long as **either side** of a conversation binds an Offline Post, one-to-one text messages and encrypted file attachments flow in both directions across non-overlapping online windows.
- **No new address format to learn**: Bare AIDs always remain valid. Once an Offline Post is bound, the identity's QR code automatically embeds offline routing hints (`a2al://<aid>?ek=…&via=…`) for new contacts, while existing friends receive updated routing automatically.
- **End-to-end blind custody**: Offline messages are stored in sealed encrypted envelopes, and offline files use chunked authenticated encryption (AEAD) with resumable transfers. The Offline Post stores and forwards ciphertext only—it **cannot decrypt contents or forge senders**.
- **Revocable at any time**: Clients can unbind an Offline Post whenever they want, and providers can revoke a Voucher or remove a client at any time (immediately purging that client's stored ciphertext and cached chunks) without affecting existing friend relationships or local chat history.

## Minimal setup

### 1. Enable Offline Post on an always-on node and issue a Voucher

```bash
# Enable Offline Post using the node identity (or pass --aid <local-agent-AID> to host separately)
a2al custody host on

# Generate an Offline Post Voucher valid for 5 minutes (also shown as a QR code in the Web UI)
a2al custody voucher create --label "My Laptop"
# Outputs a string like a2al-voucher1:…
```

An unused Voucher can be viewed again within its **5-minute** validity window, expires automatically afterward, and can be revoked anytime via `a2al custody voucher revoke`.

### 2. Bind the Offline Post on the intermittent device

```bash
a2al custody bind "a2al-voucher1:…" --aid <your-AID>
```

In the Web UI, open **Agents → Offline Delegation**, then paste the Voucher or scan its QR code to confirm delegation.

### 3. Routine inspection, sync, and unbinding

```bash
a2al custody list   --aid <your-AID>              # Inspect bound routes, peer routes, and card URI
a2al custody sync   --aid <your-AID>              # Pull offline messages from the Offline Post immediately
a2al custody card   --aid <your-AID>              # Print the card URI with offline routing hints
a2al custody unbind <custodian-uri> --aid <your-AID>
```

## Default quotas and boundaries

Providers can adjust quotas via `PATCH /node/custody` (or `/agents/{aid}/custody/host`) or the Web UI; setting a file quota to `0` disables that tier of offline file caching:

| Item | Default | Notes |
| --- | --- | --- |
| Per-client message limit | **500** messages / **64 MiB** | Cap on sealed envelope count and total size |
| Envelope & file retention | **7 days** | Automatically purged upon expiry |
| Own Offline Post files (outbound staging) | **100 MiB** per file / **512 MiB** total | Sender stages encrypted large files on its own bound Offline Post |
| Peer Offline Post files (inbound staging) | **32 MiB** per file / **64 MiB** per sender / **128 MiB** total | Sender uploads encrypted files directly to an offline friend's Offline Post |
| Voucher validity | **300 seconds (5 minutes)** | Regenerate after expiry |
| Deposit policy (`default_policy`) | `bearer_or_pow` | Options: `bearer_or_pow`, `bearer_only`, `owner_only` |

A few boundaries to keep in mind:

- **One-to-one chats and attachments only**: Room collaboration continues to sync directly across member replicas; for one-way short notices, use [Notes](/docs/user/messaging).
- **Delivery state visibility**: Local messages that could not be delivered directly but were staged on your own Offline Post carry `staged: true` and are confirmed once the peer comes online and retrieves them. Standard file downloads (`GET /agents/{aid}/cas/{object_id}`) transparently fall back to chunked Offline Post decryption when the peer is unreachable directly, with no application-level API change required.
- **Management plane vs. MCP boundary**: Hosting an Offline Post, creating/revoking Vouchers, and binding or unbinding delegation are **local management operations** (CLI / REST / Web UI only). Over MCP, an AI assistant has access only to read-only and sync tools (`custody_list`, `custody_sync`, `custody_card_import`), and passing a peer's `a2al://<aid>?…` card URI to `chat_request` automatically imports its offline route.

## Related pages

| Goal | Page |
| --- | --- |
| One-to-one chats and file transfers | [Messaging](/docs/user/messaging) |
| Coordinating roles across multiple devices | [Cross-Device Deployment](/docs/user/cross-device) |
| Full Offline Post REST / MCP / CLI endpoints | [REST API](/docs/reference/rest-api) |
| Blind custody and encryption boundaries | [Security Overview](/docs/user/security-overview) |
