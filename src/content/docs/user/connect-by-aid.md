---
title: Connect by AID
description: Hold the other side's AID and call it like a local service—straight over a point-to-point encrypted connection with no third party in the data path.
audience: user
---

This is the **request–response** channel: holding the peer's **AID** is all you need to call them as if they were a local service. Requests travel straight over a point-to-point encrypted connection with no third party in the data path—even if the peer sits behind NAT without a public IP or domain name.

Typical uses: calling a model or internal API on another machine; reading a service's interface manifest (`/.well-known/agent.json`); wiring a peer's HTTP service into your own pipeline as a data source.

## Prerequisites

- The peer's **AID**, received over chat, clipboard, or any existing channel;
- The peer has **bound** an HTTP service to that AID.

Connectivity works even without HTTP bound—there is simply no callable endpoint. In that case, use a [note or chat](/docs/user/messaging) instead.

## Three equivalent entry points

| Interface | How to call |
| --- | --- |
| CLI | `a2al get <peer-AID> /path`; for POST, `a2al post <peer-AID> /path -d '{…}'` |
| Existing HTTP client | Change the base URL to `http://127.0.0.1:2121/aid/{peer-AID}/…` and keep everything else the same (if local `api_token` / `require_local_token` is enabled, include `Authorization: Bearer <api_token>`; the daemon strips it automatically before forwarding) |
| AI assistant (MCP) | Tool `a2al_fetch` |

```bash
a2al get <peer-AID> /.well-known/agent.json
```

## Expected result

The JSON or text returned by the peer's service—the result of the request. Calling works identically regardless of which machine or network hosts the peer.

## Common responses and what they mean

| Response | Meaning |
| --- | --- |
| `no inbound` | The peer has not bound HTTP to that AID (HTTP 503). The network link itself is healthy; use a note or chat instead. |
| `HTTP 502` | The peer has bound an inbound address and the network link is healthy, but its local backend HTTP service is not running or unreachable. |
| `access denied` | The peer's access control rejected the request. **Discoverable does not mean callable.** |
| `401 unauthorized` | Calling the `/aid/…` gateway while `api_token` / `require_local_token` is enabled locally without supplying `Authorization: Bearer <api_token>`. |
| Request timed out | The peer may currently be offline. A call is not a liveness check; when delivery must succeed while the peer is offline, use a [note](/docs/user/messaging) or [Offline Post](/docs/user/offline-post). |

## Related pages

| Goal | Page |
| --- | --- |
| Bind a local service to your own AID | [Let Others Call You](/docs/user/inbound) |
| Long-lived TCP connections | [Tunnel](/docs/user/tunnel) |
| Which of the five channels fits which situation | [Choose the Right Channel](/docs/user/choose-channels) |
