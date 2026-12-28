---
title: Private (Self-Hosted) Network
description: Point --bootstrap at your own seed node so a group of machines discovers and connects only inside your own directory—the same protocol, with traffic never entering or leaving the public network.
audience: user
---

By default, `a2ald` joins the public network (the Tangled Network), where public nodes handle addressing. Once you point `bootstrap` at your own seed nodes, **addressing happens strictly among your machines**—the protocol is unchanged, so identities, notes, chats, rooms, and calls all work identically, just with your own directory.

Best for: internal team networks, home labs, isolated test environments, air-gapped networks, or any deployment that must not exchange addressing traffic with the public directory.

> "Private" here means **the addressing directory belongs to you**, unrelated to LAN addresses like `192.168.x.x`: a machine behind NAT on a private IP can join the public network just fine, and geographically dispersed machines can form a self-hosted network.

## Building a private (self-hosted) network

**First machine (seed node)**:

```bash
a2ald --listen :4121 --bootstrap 127.0.0.1:4121 --data-dir /var/lib/a2al/node-a
```

Note its reachable address, e.g., `192.168.1.10`.

**Remaining machines**:

```bash
a2ald --bootstrap 192.168.1.10:4121 --data-dir /var/lib/a2al/node-b
```

`--bootstrap` accepts a comma-separated list of `host:port` addresses (not multiaddrs). **A non-empty list skips public DNS and beacons completely**; you can also configure `bootstrap = [...]` in `config.toml`—see [Configuration](/docs/ops/config).

Any machine joining later can point at the `--listen` address of any node already running, growing the network organically without central coordination.

## Two essential points

| Point | Why |
| --- | --- |
| Use a **fresh data directory** | An old `peers.cache` may still contain public nodes, causing the node to dial the public network alongside your self-hosted one |
| The first machine can run standalone | The seed node needs no peers to start; other nodes bootstrap against it when they come up |

## Running two nodes on one machine

When testing a self-hosted network (or verifying cross-version interoperability), run two data directories on separate ports:

```bash
# Node A
a2ald --data-dir ./node-a --listen :4121 --bootstrap 127.0.0.1:4121 --fallback-host 127.0.0.1

# Node B
a2ald --data-dir ./node-b --listen :4122 --api-addr 127.0.0.1:2122 \
      --fallback-host 127.0.0.1 --bootstrap 127.0.0.1:4121

# Verify from Node B: resolve an AID registered on Node A
a2al --api http://127.0.0.1:2122 resolve <AID>
```

A single data directory can only be held by one `a2ald` process at a time; each additional node requires its own `--data-dir`, `--listen`, and `--api-addr`.

## Optional: pinning bootstrap peers

If you do not want a node to accept arbitrary bootstrap peers, pin acceptable bootstrap NodeIDs:

```toml
bootstrap_node_ids = ["<hex>"]
```

Only bootstrap peers whose NodeID matches the list will be accepted.

## Differences between private (self-hosted) and public networks

| Item | Private (self-hosted) network |
| --- | --- |
| Addressing scope | Limited to the seed nodes you specify and their downstream peers |
| Address records | Still published and renewed, but stored only in your own network's DHT |
| Capability search | Returns only nodes inside the same self-hosted network |
| Identity | Identical to the public network: AIDs derive from local keys and can move between networks anytime |

Networks do not resolve across one another: an AID in a self-hosted network is invisible on the public network and vice versa. If one host must participate in both, run two nodes with separate data directories.

## Related pages

| Goal | Page |
| --- | --- |
| Full build-and-verify recipe | [Recipes](/docs/user/recipes) |
| Network and bootstrap configuration options | [Configuration](/docs/ops/config) |
| Advice on ports, ACLs, and isolation | [Security Practices](/docs/user/security-practices) |
