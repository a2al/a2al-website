---
title: Web UI
description: The responsive light/dark local web interface built into a2ald—manage identities and tiered cards, Offline Post and Offline Delegation, discovery and calls, QR code sharing, one-to-one chats, and rooms.
audience: user
---

`a2ald` ships with a responsive local web interface (the panel) featuring **light/dark theme switching** (in the top bar), a **mobile full-screen conversation view**, and built-in **QR code sharing**. Start the daemon and open <http://localhost:2121> in a browser—there is nothing extra to install and no account to register.

The panel, the CLI, and MCP are different views of the same daemon: identities created here, capabilities published here, and rooms joined here are immediately available from the other interfaces.

## Three tabs

| Tab | What you can do |
| --- | --- |
| **Agents** | Create identities (configure **Service Address**, restore from a master key, or use an Ethereum identity), import and export, publish and update publishing, manage **Nickname and public Agent Card** independently (supporting **Publish Card / Withdraw Card** with status indicators), 5×5 deterministic Identicon avatars, access control (ACL), **Offline Post & Offline Delegation**, probe connectivity, collect notes, demo mode, **QR code sharing**, delete an identity; each identity includes a conversation entry for one-to-one chats and rooms (create, join, post, `@mentions` / quote replies, send files, share room QR code, leave) |
| **Discover** | Look up by AID, search by capability, keep favorites and local aliases; collapsible network details view; connectivity test (clearly distinguishing `503` unbound inbound service and `502` local service unreachable as "link reachable" with guidance); fetch (HTTP call), inline tunnel controls, send a note; enter a join secret when required |
| **Node** | Node and network status (**Visible Peers** 24-hour visible peer estimate, NAT type, observed external address, DHT and QUIC state, `auto_publish`), **Offline Post** hosting toggle and 5-minute Voucher (with QR code), configuration read/write (including a **live-reload TURN config form**, with fields requiring a restart clearly marked), API token, remote administration |

> **Nickname vs. public Agent Card**: In the panel, your **Nickname** (`Local only` / `Friends & groups` encrypted relationship card) and your public **Agent Card** (the `0x02` card written to the public DHT) are decoupled. When editing your Nickname, you can optionally publish or sync your public Agent Card at the same time, or **Withdraw Card** independently at any time without affecting how friends see you or service skill fields configured via CLI.

## Common tasks

1. **Create an identity and publish it**: Agents → add a new identity. The master key is shown once, so save it immediately.
2. **Add friends or join rooms across devices via QR code**: Open **QR Code** from an identity card or the top-right corner of a room; the other device can scan or paste to add a contact (when an Offline Post is bound, the QR code automatically carries offline routing hints) or join the room.
3. **Call someone else**: Discover → look up by AID → select the target → fetch or test connectivity. You can also search by capability first and pick from the AIDs returned.
4. **Let others call you**: Point the identity's **Service Address** at your local service (the `service_tcp` field in the identity record), then publish. To verify how it looks first, use **demo mode** on the identity card: it temporarily serves a demo service other nodes can discover and call, and can be stopped at any time.
5. **Send messages and transfer files**: Discover → send a note; or open an identity's conversation panel for one-to-one chats (with 3-state delivery indicators and resumable file transfers), creating rooms, or joining existing rooms (with `@mentions` and quote replies).
6. **Reach a machine that is not next to you**: Discover → select the target → **inline tunnel controls** to map its port onto your machine, then connect with your local client—SSH, remote desktop, databases, and more.
7. **Configure Offline Post or TURN**: On an always-on machine, enable hosting and issue a 5-minute Voucher under **Node → Offline Post**; for strict symmetric NAT networks, configure a relay without restarting under **Node → Config → Edit → `+ TURN`**.

> `a2ald update`, `a2al inbound bind`, and `a2al wake bind` are CLI / local management operations and are not exposed in the Web UI.

## Local only

By default, the panel and management API listen on `127.0.0.1:2121` only, so no port needs to be exposed and neither NAT nor a firewall gets in the way.

To administer this node from another machine, use **Node → remote administration**: it authorizes a specific AID over A2AL's own encrypted channel rather than opening `2121` to the public internet. See [Security Practices](/docs/user/security-practices) for the trade-offs.

## Related pages

| Goal | Page |
| --- | --- |
| Your first connection in three minutes | [Getting Started](/docs/user/getting-started) |
| Configure Offline Post for intermittent devices | [Offline Post & Delegation](/docs/user/offline-post) |
| Public Agent Cards, relationship cards, and visibility tiers | [Publishing & Visibility](/docs/user/publishing-visibility) |
| Advice on ports, ACLs, and isolation | [Security Practices](/docs/user/security-practices) |
| Every endpoint and the local gateway | [REST API](/docs/reference/rest-api) |
