---
title: Discover & Connect Agents
description: Two discovery paths—resolving a known AID and searching by capability—plus choosing the right connection for the job; identity is verified inside the handshake with no port mapping.
audience: user
---

There are two paths to find a peer: **resolve directly when you know the AID**, or **search by capability when you do not**. Once you have the AID, pick the connection mode that fits your task.

Typical uses: when you only have an AID from someone's card, resolve it and call it; when you only know you need a capability like "code review", search first and select an appropriate agent from the results.

## Resolving a known AID

```bash
a2al resolve <peer-AID>      # resolve the current address record
a2al info <peer-AID>         # view Agent Card information
```

REST: `POST /resolve/{aid}` (address record), `GET /resolve/{aid}/records?type=0`. The response returns current endpoints, `nat_type`, signaling addresses (`signal` / `signals`, when present), sequence number, and TTL.

```json
{
  "aid": "A06aE78750B7f0a5975a9f455C98087902a4Ab15ca",
  "endpoints": ["quic://203.0.113.7:4122"],
  "nat_type": 1,
  "seq": 7,
  "ttl": 3600
}
```

## Searching by capability

When a peer has [published service capabilities](/docs/user/publish-services), search by capability name without knowing the AID beforehand:

```bash
a2al search lang.translate                      # search by capability name
a2al search reason.analyze --filter-tag finance # filter by tag
a2al search code.review --filter-protocol mcp   # filter by protocol
```

REST: `POST /discover` with body `{"services":["lang.translate"],"filter":{"tags":["legal"],"protocols":["http"]}}`. Each returned record includes capability name, AID, display name, brief, protocols, and tags.

| Filter | Semantics |
| --- | --- |
| `tags` | AND match: returns only agents carrying all listed tags |
| `protocols` | AND match: returns only agents supporting all listed protocols |

A single capability name may correspond to multiple agents, and the caller decides which one to use—search results themselves are not an endorsement.

## Connection modes

With an AID in hand, choose by purpose; see [Choose the Right Channel](/docs/user/choose-channels) for trade-offs.

| Purpose | How |
| --- | --- |
| Call the peer's HTTP / API | `a2al get <AID> <path>`, `a2al post`, `a2al_fetch`, or `http://127.0.0.1:2121/aid/{AID}/…` |
| Single TCP session | `a2al connect <AID>` (returns a local tunnel port that closes when the connection ends) |
| Persistent TCP connection | `a2al tunnel open <AID> --local-port N` |
| Messages when the peer may be offline | `a2al note send`, `a2al chat` |

Both `connect` and `tunnel open` return a local port; your application connects to it like an ordinary TCP socket.

## How a connection is established

1. Resolve the AID to its current address record;
2. Dial all candidate endpoints concurrently;
3. Both peers complete **mutual TLS** with certificates derived from their own Ed25519 keys—authentication happens inside the handshake with no third party;
4. If all direct attempts fail and the address record carries a signaling address, fall back to ICE over WebSocket.

NAT traversal is handled automatically by `a2ald` (peer reflexive candidates, UPnP, ICE hole punching), so home routers, corporate NAT, and cloud hosts typically need no port forwarding or VPN. For the rare cases where **both ends sit behind symmetric NAT** or firewalls block UDP, you can optionally configure your own external [TURN relay](/docs/user/turn-relay); A2AL runs no default relays, and credentials stay local and are never published.

## Related pages

| Goal | Page |
| --- | --- |
| Make yourself searchable by capability name | [Publish Service Capabilities](/docs/user/publish-services) |
| Call a peer's HTTP service | [Connect by AID](/docs/user/connect-by-aid) |
| Which of the five channels fits which situation | [Choose the Right Channel](/docs/user/choose-channels) |
