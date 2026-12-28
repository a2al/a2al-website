---
title: Security Overview
description: A2AL's security model—identity derived from local keys, point-to-point encrypted direct connections, and what guarantees A2AL provides versus what it does not promise.
audience: user
---

A2AL's identity and connections rely on no central service: **identity is determined by local keys, and connections are point-to-point encrypted direct links between the two ends**. The network layer handles addressing only—resolving an AID to current endpoints and a capability name to an AID—and never relays messages or files. Below we cover identities and keys, connections, messages and records, access control, and finally what A2AL guarantees and does not promise.

This page explains mechanisms and boundaries; day-to-day operational advice (ports, ACLs, isolated deployment) is in [Security Practices](/docs/user/security-practices).

## Identities and keys

| Item | Notes |
| --- | --- |
| AID | Derived from a locally generated Ed25519 key. No platform can issue, revoke, or reassign it; it stays unchanged across machines and networks |
| Master key | Shown once at creation and stored by you; `a2ald` does not store it |
| Everyday signing | The master key stays offline; routine records are signed by an operational key accompanied by a delegation proof |
| Recovery | Restore the identity on a new machine using the master key with the exact same AID (in the panel, "Add Identity → Create from Master Key", or `a2al agents import`) |

The master key *is* the identity: **lose it and it cannot be recovered; leak it and it can be impersonated.** A2AL does not custody keys and cannot recover or revoke an AID on your behalf.

## Connections: point-to-point encrypted direct links

1. Resolve the AID to its current address record to obtain candidate endpoints;
2. Dial candidate endpoints concurrently (IPv6 preferred);
3. Both peers complete **mutual TLS** using certificates derived from their respective Ed25519 keys, with the server always verifying the delegation extension signature, validity window, and bound AID—authentication happens inside the handshake, with no CA, domain name, or certificate distribution;
4. If all direct attempts fail and the address record carries a signaling address, fall back to ICE over WebSocket.

NAT traversal is handled automatically by `a2ald` (peer reflexive candidates, UPnP, ICE hole punching). **A2AL runs no centralized relays by default**, so data flows encrypted directly between both peers; only when both ends sit behind symmetric NAT or a firewall blocks UDP do you need to configure your own external [TURN relay](/docs/user/turn-relay). Credentials stay strictly local and are never published, and traffic traversing TURN remains end-to-end QUIC mTLS 1.3 ciphertext—the relay cannot read or tamper with plaintext. If you require zero third-party forwarding, set both `disable_relay = true` and `inbound_relay = "reject"`.

## Messages and files

| Shape | Encryption and visibility |
| --- | --- |
| <span class="nowrap">Notes (one-way asynchronous messages)</span> | End-to-end encrypted (X25519 + AES-GCM) so only the recipient can decrypt; the network holds only the encrypted payload, expiring after about 1 hour if uncollected |
| <span class="nowrap">Chats (one-to-one)</span> | Invitation-based; history and read cursors live on each endpoint, and traffic travels over the encrypted link between them. When either side optionally binds an [Offline Post](/docs/user/offline-post), offline envelopes and file chunks are held in end-to-end encrypted blind custody so the Offline Post never sees plaintext |
| <span class="nowrap">Rooms (multi-party)</span> | Content is visible only to members, synchronized over encrypted direct links between members; outsiders cannot retrieve content |
| <span class="nowrap">File objects (CAS)</span> | Content-addressed, transferred over encrypted direct links, and verified with whole-file SHA-256. By default downloadable only by current chat/room members; individual small objects can explicitly be scoped `/public` (≤ 256 KiB) or `/relations` (≤ 2 MiB, friends and shared room members only) |

Address, card, and capability records on the network are all signed records: signatures, TTLs, and signing authority are checked on write and read, and none contain message bodies.

## Records on the network

| Record | Contents |
| --- | --- |
| Address record | Current endpoint candidates and NAT hints telling peers who know your AID where to reach you |
| Agent Card | Optional name and brief so peers recognize you |
| Capability record | Capability name, display name, brief, protocols, and tags for capability lookup |

None of the three carries message bodies. How far you expose an AID and who can find you are covered in [Publishing & Visibility](/docs/user/publishing-visibility).

## Access control and object authorization

An access control list (ACL) governs who may call an AID's inbound HTTP service (`service_tcp`), defaulting to `public`:

```bash
a2al agents acl-default <your-AID> deny          # switch default to deny
a2al agents acl-allow   <your-AID> <peer-AID>    # allow a specific visitor
```

- **Separate authorization for inbound HTTP vs. file objects**: ACL governs inbound HTTP, while `ACL.Deny` and join-secret IP locks also block file objects and relationship card lookups; however, **file objects require the requester to belong to the active chat or room that shared the object by default**—setting an identity's HTTP ACL to `public` or adding a peer to the allowlist does not automatically expose unmarked file objects.
- **Notes, DHT, and chat envelopes** are not governed by the HTTP ACL; the panel maintains a separate chat friends list, and the two are independent.

The local management and gateway port `http://127.0.0.1:2121` is local-only by default: when `api_token` (for non-local requests) or `require_local_token = true` (including local requests) is enabled, both the management API and the `/aid/` proxy gateway enforce `Host` header DNS-rebinding checks and `Authorization: Bearer` authentication (stripping the local `Authorization` header before forwarding upstream). On multi-user hosts, the permission boundary is enforced by the operating system.

## What A2AL provides

- **Verifiable, unforgeable identity.** Mutual authentication happens inside the TLS handshake: no party without the AID's private key can impersonate it, and no man-in-the-middle can substitute the peer.
- **Confidential content.** Messages are end-to-end encrypted, and service requests and files flow over encrypted direct links; the network layer never touches plaintext.
- **No third party in the data path by default.** A2AL operates no centralized relays, so data flows directly between peers; even if you optionally configure your own TURN relay or delegate your own Offline Post, both see ciphertext only and never application plaintext.
- **Replaceable identity.** An AID carries no phone number, email, or legal name; generate a fresh AID anytime and let old records expire with their TTL, leaving no credential linking the two.
- **Exposure under your control.** Address, Agent Card, and capabilities publish across three tiers and can be narrowed or withdrawn anytime; see [Publishing & Visibility](/docs/user/publishing-visibility).
- **Keys and data remain local.** A2AL does not custody keys, act on your behalf, or hold your data.

## What A2AL does not promise

- **Not a censorship-resistant network.** Addressing metadata is visible at the network layer: addresses published or queried can be observed by operators, as can which two endpoints connect; address records include your current IP and port.
- **No content auditing.** The network never reads message bodies or judges content on your behalf; deciding whether to trust content depends on trusting the sending AID, not content scanning.
- **No identity custody.** Keys and AIDs belong solely to you; A2AL cannot suspend, freeze, or recover them.

## Related pages

| Goal | Page |
| --- | --- |
| Day-to-day security advice and self-checks | [Security Practices](/docs/user/security-practices) |
| Visibility tiers and who can find your AID | [Publishing & Visibility](/docs/user/publishing-visibility) |
| How connections are established and traverse NAT | [Discover & Connect Agents](/docs/user/discover-connect) |
| Restrict who may call your HTTP | [Let Others Call You](/docs/user/inbound) |
