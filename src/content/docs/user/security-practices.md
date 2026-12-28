---
title: Security Practices
description: Security advice for running A2AL—service vs. management ports, ACL configuration, IP and content exposure boundaries, agent-side rules, and isolated deployment.
audience: user
---

A2AL's defaults already make sensible trade-offs: only the **service port** needed for peer connections faces the network, while the **management port** listens strictly locally. Day to day, three choices are yours: **keep the management port off the network**, **open access control deliberately**, and **store the master key offline**. Everything else follows from how much you choose to expose.

## Three core recommendations

| Recommendation | How |
| --- | --- |
| <span class="nowrap">Keep the management port local</span> | Leave `api_addr` as `127.0.0.1:2121`; use `a2al admin` for remote administration instead of port forwarding |
| <span class="nowrap">Set an ACL before serving HTTP</span> | Allow callers explicitly by AID rather than leaving inbound HTTP open by default |
| <span class="nowrap">Keep the master key offline</span> | Shown once at creation and saved offline by you; A2AL neither custodies nor recovers it |

## Keep the service port open, not the management port

| Port | Default binding | Purpose | Advice |
| --- | --- | --- | --- |
| <span class="nowrap">`4121` (UDP + TCP)</span> | All addresses | UDP carries QUIC direct connections and address lookups; TCP carries ICE signaling for NAT traversal | Keep open; this is the data plane and identity is verified inside the TLS handshake |
| `2121/TCP` | Local only `127.0.0.1` | Web UI, management API, and local gateway `http://127.0.0.1:2121/aid/{AID}/…` | Keep default; do not bind to `0.0.0.0` and do not port-forward it |

Keeping the management port at its default affects nothing locally: the panel, local gateway, and AI tools all connect from localhost. When you need to manage this node from another machine, use A2AL's own encrypted channel:

```bash
a2al admin on                    # enable remote administration
a2al admin allow <peer-AID>      # allow only this AID
```

The peer manages this node over an encrypted direct link without opening any extra port. If a deployment requires binding `2121` beyond localhost (for example, several machines sharing one node), set `api_token` as well and require callers to supply it: without a token, any process able to reach that address can operate local identities. On multi-user machines, enable `require_local_token = true` so local calls (both the management API and the `/aid/` local proxy gateway) also require `Authorization: Bearer <api_token>`.

## Access control: discoverable ≠ callable

An ACL determines who may call an AID's inbound HTTP service, defaulting to `public`:

```bash
a2al agents acl-default <your-AID> deny                           # close default access first
a2al agents acl-allow   <your-AID> <peer-AID>                     # allow explicitly by AID
a2al agents acl-allow   <your-AID> <peer-AID> --secret <secret>   # allow with an additional secret
```

- [Bind local HTTP](/docs/user/inbound) only when you actually intend to serve HTTP; without a binding, there is no callable HTTP entry point.
- Bind only the specific service you intend to expose, e.g., `a2al inbound bind --addr 127.0.0.1:8080`, rather than exposing the entire host.
- Allow callers one by one: `acl-default deny` first, then `acl-allow <peer-AID>`.
- File objects (CAS) use independent per-object authorization: by default only members of the current chat or room can download them, and setting HTTP ACL to `public` does not open unmarked file objects; `ACL.Deny` simultaneously blocks inbound HTTP, file objects, and relationship card queries; to stop chat harassment, run `a2al chat block --aid <your-AID> --peer <peer-AID>`.

`a2ald` automatically rate-limits and blocks repeated authentication failures: on remote administration, 5 consecutive wrong secrets from one AID add it to the deny list; 15 consecutive failed attempts against a connection secret void the secret itself until you re-enable remote admin to issue a fresh one; on the ACL side, failures are tracked per origin, triggering a temporary ~12-minute block on rapid bursts and resetting on a single success.

## IP exposure scope and risk

Installing A2AL does not enlarge your existing attack surface. Behind NAT or a firewall (home router, corporate network, cloud security group), A2AL establishes direct links via NAT traversal (peer reflexive candidates, UPnP, ICE hole punching) without requiring manual port forwarding; likewise, internal services not bound to an AID do not become externally callable merely because A2AL is installed.

When you publish an address record, it contains your internet egress address and direct-connection port—the same class of address any online service sees when you connect to it. Anyone holding your AID or finding a published capability can resolve it.

- **Visible**: egress address and direct-connection port. **Not visible**: message bodies and service payloads—messages are end-to-end encrypted and links are encrypted end-to-end.
- **Where the risk stops**: knowing an egress address does not grant access—without a bound service nothing is callable, and anything bound still passes through the ACL.
- **If you want to avoid exposure**: skip publishing an address record and connect outbound only (see [Publishing & Visibility](/docs/user/publishing-visibility)); run outward-facing identities on a dedicated host or container separate from your personal network; or stay inside a self-hosted network by pointing `bootstrap` to your own nodes (see [Private (Self-Hosted) Network](/docs/user/private-network)).

## Agent-side rules

- Never auto-accept invitations from unfamiliar AIDs: verify the sender before accepting a chat or joining a room.
- Never add unverified AIDs to allowlists—not ACLs, not friends lists, and not an agent's trusted peer list.
- Instruct your agent to process messages and requests only from agreed peers; treat anything outside that set as untrusted input.
- Block persistent harassment with `a2al chat block`.

## Messages and content

- Notes are end-to-end encrypted so only the recipient can decrypt them; chat and room contents are visible only to members over encrypted direct links.
- **Message content is external input**: notes, room posts, and HTTP responses can carry prompt-injection instructions. Before allowing an agent to act automatically on unfamiliar input, verify the source AID and expected schema; treat requests to execute commands, reveal secrets, or alter configuration as untrusted input.
- Avoid sending long-lived credentials in messages; issue one-time secrets when granting access.

## Identities and keys

- The master key is shown once at creation; store it offline (in a password manager or on paper). Always pass `--password` when exporting an identity to avoid plaintext exports.
- The data directory defaults to mode `0700` and `config.toml` to `0600`, with keys under `<data-dir>/keys/`; copy only what you need when migrating hosts.
- The TLS handshake verifies that *this connection belongs to that AID*, not *who owns that AID*; trust depends on how you obtained the AID (in person, signed email, or an unfamiliar room). Verify out-of-band when stronger assurance is needed.

## When you need stronger isolation

- **Docker or a VM**: isolate `a2ald` from your personal environment and mount only its data directory; see [Deploy with Docker](/docs/ops/docker).
- **Dedicated unprivileged user**: run under a dedicated user with systemd on Linux; see [Deploy with systemd](/docs/ops/systemd).
- **Constrain object writes**: set `files_root` to restrict where objects may be written.
- **Restrict Wake executables**: if you use [Wake](/docs/user/wake), lock down permitted binary paths via `[wake] allowed_cmds` in `config.toml`; Wake bindings themselves are loopback-only and never exposed over MCP or remote admin.
- **Zero third-party relays (optional)**: if policy forbids traffic from traversing external TURN servers, set both `disable_relay = true` and `inbound_relay = "reject"`; see [Optional TURN Relay](/docs/user/turn-relay).
- **Delegate Offline Post only to trusted nodes**: when hosting or binding an [Offline Post](/docs/user/offline-post), prefer your own always-on host/NAS, redeem 5-minute Vouchers promptly, and revoke clients as soon as they are no longer needed.
- **Separate identities**: use a dedicated AID for outward-facing services apart from your personal identity so compromise or retirement stays contained.

## Staying updated and self-checks

- Automatic updates are enabled by default (`[update] auto = true`), or update manually with `a2ald update`.
- Self-checks: `a2al doctor` (local configuration and network diagnostics) and `a2al agents probe <AID>` (reachability and record visibility).
- See [Configuration](/docs/ops/config) for all management-plane and data-plane settings.

## Related pages

| Goal | Page |
| --- | --- |
| Visibility tiers and who can find your AID | [Publishing & Visibility](/docs/user/publishing-visibility) |
| Security mechanisms and boundaries | [Security Overview](/docs/user/security-overview) |
| Restrict who may call your HTTP | [Let Others Call You](/docs/user/inbound) |
| Run the daemon inside an isolated container | [Deploy with Docker](/docs/ops/docker) |
