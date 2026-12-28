---
title: Optional TURN Relay
description: A2AL ships with no centralized relays and connects directly over QUIC and ICE in most environments; configure your own external TURN server with live reload when symmetric NAT or strict firewalls block UDP.
audience: user
---

By default, A2AL **includes no built-in TURN servers** (`turn_servers` is empty). The vast majority of network combinations connect directly peer-to-peer using QUIC, UPnP, or ICE hole punching without passing through any relay.

You only need to configure your own external TURN relay when every direct and hole-punched path is physically blocked—typically when **both peers sit behind symmetric NAT** (for example, certain mobile 5G networks) or when a corporate firewall or VPN drops UDP traffic outright.

## Default principle: Caller-Pays

Under the default policy, **only the side initiating a connection needs to configure TURN**. The callee accepts inbound connections forwarded through the caller's TURN relay by default (`inbound_relay = "accept"`), without buying or configuring TURN itself and without allocating local TURN quota to visitors.

## Privacy and zero-relay boundaries

- **Direct-first, relay as fallback only**: A2AL falls back to TURN only after direct and hole-punched paths fail and only when local policy allows relaying.
- **End-to-end encrypted throughout**: Traffic traversing TURN remains mutually authenticated TLS 1.3 QUIC ciphertext, with both endpoints verified by their AID keys. A TURN server **cannot read, tamper with, or impersonate your application data** (like any network relay, it can observe outer transport metadata: peer IP/port, timing, traffic volume, and the default `node_aid` username in `hmac` mode when `username` is omitted).
- **Opt out of third-party forwarding completely**: If your security policy forbids traffic from ever touching a third-party relay, set both:
  - `disable_relay = true` (globally or per request) to prevent outbound connections from using TURN;
  - `inbound_relay = "reject"` to refuse any inbound connection relayed via a peer's TURN server.
  With both enabled, paths that physically require a relay fail explicitly rather than falling back silently.
- **No silent background relay usage**: Background actions such as automatic attachment prefetching and speculative warmup always run in `direct_only` mode and never quietly burn TURN bandwidth. Only explicit user connections and downloads follow your TURN policy.

## Configuration and live reload

You can configure TURN in any of three ways; changes to `turn_servers`, `disable_relay`, and `inbound_relay` **take effect immediately with no `a2ald` restart**:

- **Web UI**: **Node → Config → Edit → `+ TURN`**;
- **REST API**: `PATCH /config`;
- **Config file**: edit `[[turn_servers]]` in `<data-dir>/config.toml`.

### Three credential modes

| Mode (`credential_type`) | Use case | Key fields |
| --- | --- | --- |
| **`http`** (alias `rest_api`) | Commercial TURN credential APIs (Cloudflare Calls, Metered, Twilio, etc.) or a custom `a2al-http-v1` credential gateway | `credential_url`, `method` (`GET` / `POST`), optional `credential` (`Authorization` header), `headers`, `body`. Compatible with standard W3C `RTCIceServer` responses; local `urls` may be omitted when the API returns them. Enable `sign_aid = true` only when talking to an `a2al-http-v1` gateway that verifies the node AID |
| **`hmac`** | Self-hosted `coturn` (`use-auth-secret`, recommended) | `urls` (list both `?transport=udp` and `?transport=tcp` so TCP takes over when firewalls block UDP), `credential` (shared secret), optional `ttl_seconds` (default `3600`); omitting `username` defaults to the local `node_aid` |
| **`static`** | TURN services with fixed username and password | `urls` (or `url`), `username`, `credential` |

```toml
# Example: self-hosted coturn (hmac mode)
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

## Policy options, secret redaction, and error codes

- **Three `inbound_relay` policies**:
  - `accept` (default): accept peers connecting through their own TURN server without allocating local TURN;
  - `provide`: also allocate locally configured TURN for inbound visitors (callee-pays);
  - `reject`: allow direct inbound connections only and reject all relayed inbound connections.
- **Credentials stay local**: TURN credentials are never published to the DHT. `GET /config` and the Web UI redact secrets as `***` (and `credential_url` query strings as `?***`). When editing non-secret fields (such as `ttl_seconds` or adding/removing a `tcp` port), keep `***` intact to preserve the existing secret; submitting `***` for a new or ambiguously matched entry returns HTTP `400`.
- **Related error codes**:
  - `HTTP 412 relay_required`: direct connection failed while configuration or the request set `disable_relay` / `direct_only=1`;
  - `HTTP 402 relay_quota_exceeded`: the TURN credential gateway reported exhausted quota (direct paths remain unaffected).

## Related pages

| Goal | Page |
| --- | --- |
| Complete config options and live-reloadable fields | [Configuration](/docs/ops/config) |
| Encrypted direct connections and privacy boundaries | [Security Overview](/docs/user/security-overview) |
| Diagnosing connection failures and error codes | [Troubleshooting](/docs/user/troubleshooting) |
| `TURNServers` and live reload in the Go SDK | [Go SDK](/docs/integration/go-sdk) |
