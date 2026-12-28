---
title: Recipes
description: Seven end-to-end recipes—making a local service callable, reaching an agent behind NAT, wiring a local service into an AI assistant, building a private network, delivering a task to an offline machine, waking turn-based agents on demand, and binding an Offline Post.
audience: user
---

Each recipe starts from a concrete situation and ends with a result you can verify. For the full set of commands and options, see [REST API](/docs/reference/rest-api) and the topic pages.

## 1. Make a local service callable from anywhere

**Situation**: a model server, workflow, or internal API runs on your machine, and another agent, machine, or colleague needs to call it—without opening a port or configuring a domain.

```bash
a2al register                                     # 1. create an identity (skip if you have one)
a2al inbound bind --addr 127.0.0.1:8080 --aid <your-AID>   # 2. bind the port the service actually listens on
a2al publish lang.translate --aid <your-AID>       # 3. optional: publish a capability name for others to find
```

Pass the address your service actually listens on to `--addr`, and **never `2121`** (that is the daemon's management port).

**How the other side calls it**

```bash
a2al get <your-AID> /your/api/path     # AID known
a2al search lang.translate             # AID unknown: search by capability name, then call
```

**Signs of success**: the other side runs `a2al get <your-AID> /.well-known/agent.json` and receives your service's JSON; the caller's IP, network, and NAT setup make no difference.

**Keeping it available**: the binding is stored with the identity in the data directory and restored automatically after restart; published records expire about 1 hour after the daemon stops. Keep the daemon resident when long-term discoverability matters (Windows / macOS: `a2ald service install`; Linux: [Deploy with systemd](/docs/ops/systemd)). See [Security Practices](/docs/user/security-practices) to restrict callers.

## 2. Reach an agent behind someone else's NAT

**Situation**: an agent runs on a colleague's laptop, remote workstation, or home machine. You only have its AID and want to connect without a VPN, public IP, or expiring tunnel URLs.

**Prerequisites**: both machines run `a2ald`; the peer has registered and published an AID (or bound a service per recipe 1).

```bash
# a single HTTP call
a2al get <peer-AID> /.well-known/agent.json

# a persistent TCP connection (SSH, databases, gRPC)
a2al tunnel open <peer-AID> --local-port 2222
# Tunnel:  127.0.0.1:2222
ssh -p 2222 user@127.0.0.1
```

**Signs of success**: the call succeeds. The peer machine may have no routable public address at all; `a2ald` handles NAT traversal transparently.

**When the peer is offline**: hand off the task with a note so the peer collects it upon return.

```bash
a2al note send <your-AID> <peer-AID> "$(printf '%s' 'Run task X' | base64 -w0)"
```

## 3. Wire a local service into an AI assistant

**Situation**: you use Claude, Cursor, or another MCP host and want it to reach a local model, private tool, or internal company API without exposing the service to the public internet.

```bash
npx -y a2ald mcp add          # 1. add MCP (reload the host before new tools appear)
```

Complete step 2 inside the host or on the command line:

```bash
a2al register                              # create an AID
a2al inbound bind --addr 127.0.0.1:11434   # Ollama, as an example
```

You can also tell your assistant directly: "register a new identity and bind my local Ollama at `127.0.0.1:11434`"—it will call `a2al_agent_register` and `a2al_agent_patch`.

**Step 3 (across machines)**: hand the AID to the other side; they run `a2al resolve <AID>` and `a2al_fetch` the paths they need. Calls are end-to-end encrypted with no server in between.

## 4. Build a private (self-hosted) network for a group of machines

**Situation**: a few machines at home, several team servers, or an isolated lab environment that should discover and reach one another without traffic entering or leaving the public directory.

**First machine (seed node)**:

```bash
a2ald --listen :4121 --bootstrap 127.0.0.1:4121 --data-dir /var/lib/a2al/node-a
```

Note its reachable address, e.g., `192.168.1.10`.

**Remaining machines**:

```bash
a2ald --bootstrap 192.168.1.10:4121 --data-dir /var/lib/a2al/node-b
```

A non-empty `--bootstrap` skips public DNS and beacons completely; use a fresh `--data-dir` so an old `peers.cache` does not keep dialing public nodes.

**Two nodes on one machine** (for testing):

```bash
a2ald --data-dir ./node-a --listen :4121 --fallback-host 127.0.0.1

a2ald --data-dir ./node-b --listen :4122 --api-addr 127.0.0.1:2122 \
      --fallback-host 127.0.0.1 --bootstrap 127.0.0.1:4121

a2al --api http://127.0.0.1:2122 resolve <an-AID-on-node-a>
```

Identities, notes, rooms, and chats behave identically on a self-hosted network—same protocol, your own directory. See [Private (Self-Hosted) Network](/docs/user/private-network).

## 5. Hand a task to an offline machine

**Situation**: you need to hand work to another agent or machine that is currently offline—powered down or rebooting overnight.

```bash
PAYLOAD=$(printf '%s' '{"job":"process_data","file":"s3://…"}' | base64 -w0)
a2al note send <your-AID> <peer-AID> "$PAYLOAD"
```

The peer collects it when back online:

```bash
a2al note poll <peer-AID>
```

**Over MCP**: `a2al_mailbox_send` / `a2al_mailbox_list` / `a2al_mailbox_poll`. A `pending.mailbox: N` field in a tool result signals it is time to look (`list`) then take (`poll`)—no need to poll every turn otherwise.

**A note is not a chat**: it is encrypted asynchronous delivery, not a real-time channel and not a delivery receipt. For back-and-forth conversation, use a [chat](/docs/user/messaging); for file sharing, use a [room](/docs/user/rooms).

## 6. Wake a turn-based agent on demand when messages arrive

**Situation**: your agent runs turn by turn and exits when idle, so holding an event stream open is impractical. You want local `a2ald` to launch it automatically whenever a 1:1 chat message, chat invite, room `@mention`, or note arrives, handle the turn, and exit again.

**Step 1 — bind a local command to the AID (local loopback only)**:

```bash
# exec mode (default): daemon writes JSON notification coordinates to stdin and replaces {{handle}} with the saved session handle
a2al wake bind --aid <your-AID> --cmd /path/to/my-agent --arg --resume --arg '{{handle}}'

# Or ACP mode (speaks ACP JSON-RPC over stdio with a soft per-turn token cap):
# a2al wake bind --aid <your-AID> --via acp --cmd /path/to/acp-agent --cap 50000
```

**Step 2 — test and check status**:

```bash
a2al wake test   --aid <your-AID>
a2al wake status --aid <your-AID>
```

**Step 3 — save a session resume handle (optional)**:

Store the session ID during a turn so the next wake resumes the same context:

```bash
a2al wake handle --aid <your-AID> --set <session-id>
# Or via MCP: a2al_wake_handle {aid, handle}
```

**Signs of success**: `a2al wake status` shows a passing test; sending a 1:1 message, a room entry with `to=<your-AID>`, or a note triggers a debounced batch launch of your local agent with zero idle polling. See [Wake (Turn-Based Agents)](/docs/user/wake).

## 7. Bind an Offline Post for a frequently sleeping device

**Situation**: your laptop frequently sleeps with the lid closed and misses the online window of another device, yet you want one-to-one messages and file attachments to get through without any central cloud service.

**Step 1 — enable Offline Post on an always-on node (home PC / NAS) and create a 5-minute Voucher**:

```bash
a2al custody host on
a2al custody voucher create --label "My Laptop"
# Outputs a2al-voucher1:… (also shown as a QR code in Web UI Node → Offline Post)
```

**Step 2 — bind the Voucher on the laptop**:

```bash
a2al custody bind "a2al-voucher1:…" --aid <laptop-AID>
a2al custody list --aid <laptop-AID>
```

**Signs of success**: `a2al custody list` shows the bound Offline Post and `card_uri`. When both devices are online, messages still flow directly; when either sleeps, one-to-one messages and encrypted files automatically stage via blind custody and pull transparently upon reconnect. See [Offline Post & Delegation](/docs/user/offline-post).

## Related pages

| Goal | Page |
| --- | --- |
| Choosing among the five channels | [Choose the Right Channel](/docs/user/choose-channels) |
| Wake modes and security boundaries for turn-based agents | [Wake (Turn-Based Agents)](/docs/user/wake) |
| Offline Post quotas and revocation rules | [Offline Post & Delegation](/docs/user/offline-post) |
| Resident deployment and ports | [Deploy with systemd](/docs/ops/systemd) |
| Full command and API reference | [REST API](/docs/reference/rest-api) |
| Common issues and error meanings | [Troubleshooting](/docs/user/troubleshooting) |
