---
title: Troubleshooting
description: Common symptoms and remedies—nothing resolves, no inbound, HTTP 502, 401 unauthorized, access denied, timeouts, missing MCP tools, locked data directory, undelivered messages, Wake/Offline Post, and port conflicts.
audience: user
---

Start by separating three categories of symptom: **nothing resolves** (the peer cannot be found), **reachable with no callable endpoint** (`no inbound`), and **refused** (`access denied`). Each requires a completely different fix.

Two self-check commands:

```bash
a2al doctor                    # local configuration and network status (PASS/WARN/FAIL/INFO), not a gate
a2al agents probe <AID>        # whether an AID is reachable: TCP connectivity + DHT record visibility
```

`a2al doctor` reflects local observations only, and a neighbor count only tells you who is currently in view—it does not prove others can find you.

## Nothing resolves

| Possible cause | Remedy |
| --- | --- |
| Daemon just started | Local API is ready in < 1 minute; finding or being found takes 1–2 minutes. No need to wait on neighbor counts |
| Peers are on different networks | One side on a self-hosted network (`--bootstrap` pointing at private seeds) and the other on the public network cannot see each other |
| Peer daemon stopped | Address records expire after about 1 hour. Wait for the peer to restart or send a note |
| Peer never published | The peer may have registered with `--no-publish`; have it connect outbound to you or ask it to publish |
| Typo in the AID | An AID is 42 hex characters with case-sensitive checksum; copy the exact value returned by the daemon |

> An expired record does not mean an expired AID. The AID itself never expires and reappears once the daemon restarts.

## A call returns `no inbound` (HTTP 503) or `HTTP 502`

- **`no inbound` (HTTP 503)**: the peer has not bound HTTP to that AID. **This is not a network failure**—the link between you is healthy, there is just no callable HTTP endpoint. Use a [note or chat](/docs/user/messaging) instead, or ask the peer to run `a2al inbound bind --addr host:port`.
- **`HTTP 502`**: the network link between you and the peer is also healthy, but the local backend service bound on the peer's machine is not running or refused the connection.

`a2al get` is not a liveness check; the connectivity test in the Discover panel explicitly marks both `503` and `502` as "link reachable" with a hint distinguishing the two.

## Calling `/aid/…` returns `401 unauthorized`

When a node configures `api_token` (for non-local requests) or enables `require_local_token = true` (including local requests), the `/aid/{AID}/…` local proxy gateway enforces the same `Host` header check and Bearer Token authentication as the management API. Include `Authorization: Bearer <api_token>` in your request header; the daemon strips this local token automatically before forwarding upstream.

## A call returns `access denied`

The request was rejected by the peer's access control list (ACL). **Being discoverable does not mean being callable.**

Remedy: ask the peer to add you to their allowlist (`a2al agents acl-allow <their-AID> <your-AID>`); if they configured a join secret, pass `--access-token`.

## Request times out

The peer may currently be offline, or the network path may be blocked. Run `a2al agents probe <AID>` first to distinguish "record visible but unreachable" from "no record visible".

When delivery must succeed while the peer is offline, switch to a [note](/docs/user/messaging): notes are end-to-end encrypted, delivered asynchronously, and collected when the peer comes back online.

## `a2al_*` tools do not appear in MCP

1. Check whether `npx -y a2ald mcp add` wrote cleanly to your host's config;
2. **Check whether the host was reloaded**—most hosts require a restart before new tools appear;
3. If `a2ald mcp add` does not recognize your host, it writes nothing: run `npx -y a2ald mcp print` to display the snippet and add it manually per [MCP Setup](/docs/integration/mcp).

If the tools appear but behave unexpectedly, run `a2al doctor` or `a2al_status` to confirm which daemon you are talking to—running multiple local nodes is a common culprit.

## Data directory is locked

An error saying the data directory lock failed means another `a2ald` process is already using that directory—usually started accidentally.

If you genuinely want a second **node**, supply a different `--data-dir`, `--listen`, and `--api-addr`; point the CLI with `a2al --api http://127.0.0.1:<port>` and MCP at the new port's `/mcp/`.

## A note never arrived

| Check | Explanation |
| --- | --- |
| Did you run `a2al note list` / `poll` | Notes must be collected (`list` looks without consuming, `poll` takes); they do not pop up automatically |
| Did it expire | Uncollected notes expire after about **1 hour** |
| Was it evicted by queue limits | At most **4** uncollected notes per sender and about **50** in the inbox overall, dropping the oldest beyond that |
| Was the body too large | Limit is about **389 bytes**; send longer content as a file or room message |

Over MCP, `pending.mailbox: N` in a tool result is your signal to look (`a2al_mailbox_list`) then take (`a2al_mailbox_poll`); without that signal, there is no need to poll every turn.

## Room or chat invitations get no response

- Room invitations arrive as **notes** (`msg_type 0x10`) and share the ~1-hour expiry—run `a2al note list` then `a2al note poll`, then join with `a2al group join`.
- `a2al group list` lists only rooms you have **already joined**; an empty list does not mean you have no invitations.
- Sending a chat returns `not_friends`: send `a2al chat request` first and have the peer `accept`; repeating `chat request` resends the invitation to resync stale friend lists.
- At most **32** unanswered chat invitations are retained, expiring after **72 hours**.

## Tunnel problems

| Symptom | Explanation |
| --- | --- |
| Connection drops while idle | Default idle timeout is **6 minutes**; adjust with `--idle-timeout` (`-1` disables idle closure) |
| Local port already in use | The same tuple (local AID, peer AID, port) reuses one tunnel; pass a different `--local-port` for a second tunnel |
| Hangs after reuse | Reuse runs an ~8-second liveness probe and rebuilds automatically on failure; if still stuck, run `a2al tunnel reset <id>` |
| `relay_required` (HTTP 412) | Direct connection failed while `disable_relay` is configured or the request passed `direct_only=1`; allow relaying or configure an external [TURN relay](/docs/user/turn-relay) |
| `relay_quota_exceeded` (HTTP 402) | Your external TURN credential gateway reported exhausted quota (direct paths remain unaffected); check provider quota or update credentials |

## Management port 2121 is already in use

Update `api_addr` in `<data-dir>/config.toml` (for example `127.0.0.1:2122`), and update your MCP client URL and CLI `--api` accordingly. If you are running a second node simultaneously, change `--listen` as well—changing only the API port is not enough.

## Reaching the host daemon from a container or nested environment reports `400 host header not allowed` or `--api` fails

- **`400 host header not allowed`**: the local-origin `Host` header check is working as intended (defending against DNS rebinding), not a network failure. Either reach the host daemon via a local TCP forwarder inside the container at `http://127.0.0.1:2121`, or bind the management API to a container-reachable address (`--api-addr 0.0.0.0:2121`) with `api_token` set and send the token; see [Deploy with Docker](/docs/ops/docker).
- **`first path segment in URL cannot contain colon`**: `a2al --api` requires a full URL including the scheme—pass `--api http://127.0.0.1:2121`, not `127.0.0.1:2121`.

## Wake or Offline Post not taking effect

- **Wake bind returns `403`**: `/agents/{aid}/wake*` accepts local loopback requests only and cannot be called via remote admin or non-loopback sources; also check whether `[wake] allowed_cmds` in `config.toml` blocks the target binary. Run `a2al wake test` and `a2al wake status` to inspect the latest run's phase and error.
- **Offline messages stay `local`**: confirm at least one side of the conversation has bound an [Offline Post](/docs/user/offline-post) (`a2al custody list`), and that `chat/send` did not explicitly pass `stage_blob: "never"`; for new contacts, send the friend request using the card URI carrying offline routing hints (`a2al://<aid>?…`), or run `a2al custody sync` to pull immediately.

## Installation and startup

| Symptom | Remedy |
| --- | --- |
| Windows warns "Unknown publisher" on first launch | Normal for an unsigned open-source binary; choose "More info → Run anyway" |
| Others cannot find me after closing the terminal | Stopping the daemon stops record renewal; keep it running with `a2ald service install` (Windows / macOS) or systemd (Linux) |
| Have to recreate my identity after restarting | Identities live in the data directory; start with the same `--data-dir`. Always back up the master key shown once at creation |
| Want to verify everything is healthy | `a2al status`, `a2al doctor`, `a2al agents probe <AID>` |

## Related pages

| Goal | Page |
| --- | --- |
| Wire into an MCP host | [MCP Setup](/docs/integration/mcp) |
| Port and access control guidance | [Security Practices](/docs/user/security-practices) |
| Always-on deployment | [Deploy with systemd](/docs/ops/systemd) |
| Resolving and connecting from a known AID | [Discover & Connect Agents](/docs/user/discover-connect) |
