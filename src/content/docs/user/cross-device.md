---
title: Cross-Device Deployment
description: Run and coordinate agents across multiple devices—separate identities vs. migration, cross-device QR pairing, always-on nodes with Offline Post for intermittent devices, and remote administration.
audience: user
---

An A2AL address (AID) is derived from cryptographic keys rather than tied to a specific machine or IP address. You can run separate identities across multiple devices that collaborate with one another, or migrate the same AID when replacing a machine.

## Common cross-device topologies

| Topology | Approach | Best for |
| --- | --- | --- |
| **Separate AID per device** (recommended) | Run `a2ald` with its own AID on each machine and collaborate via friends, rooms, or capability calls | Desktop, workstation, laptop, and cloud server each playing distinct roles |
| **Always-on host + intermittent device** | Enable [Offline Post](/docs/user/offline-post) on an always-on host/NAS and configure Offline Delegation on laptops or other intermittent devices | Devices that frequently sleep or go offline while still needing reliable one-to-one messages and files |
| **Multi-node isolation** | When running multiple independent nodes on one machine, give each its own `--data-dir`, `--listen`, and `--api-addr` | Test isolation, separating work and personal identities, or joining both public and private networks |
| **Cross-machine remote admin** | Enable `a2al admin on` on the managed node and allowlist only your admin AID, then operate over an encrypted direct link | Headless servers, NAS boxes, or remote workstations without exposing port `2121` |

> **Avoid publishing the same AID from two online devices at once**: both devices will concurrently write their own endpoint records to the DHT and overwrite each other's resolution state. When multiple devices stay online concurrently, give each device its own AID.

## Identity backup and cross-device migration

When moving an existing AID from an old machine to a new one, you have two equivalent options:

1. **Recover from master key (recommended)**: On the new device's Web UI, click **Agents → Add Identity → Create from Master Key** (signed locally in the browser; the master key is never uploaded) to issue a fresh operational key and restore the exact same AID.
2. **Encrypted export and import of operational credentials**:

```bash
# Encrypted export on the old device (local loopback only)
a2al agents export <AID> -o identity.enc --password

# Import on the new device
a2al agents import identity.enc --password
```

Chat history tracks a per-peer `epoch` and contiguous sequence numbers, so resuming conversations with existing contacts after migrating or reinstalling will not cause sequence conflicts.

## Quick cross-device pairing (QR codes)

The Web UI includes built-in **QR code modals**:

- Generate an identity QR code in the **Agents** tab (when an Offline Post is bound, the QR code automatically carries offline routing hints while bare AIDs remain compatible);
- Generate a room invite QR code under **Sessions → Rooms** so another device can scan or paste to join;
- Generate a 5-minute Offline Post Voucher QR code under **Node → Offline Post** on your always-on node so an intermittent device can bind directly.

## Network changes and connection recovery

When a laptop switches Wi-Fi networks or hotspots, or reconnects after sleep, `a2ald` automatically evicts stale connection pools, re-probes its reflexive external address, refreshes endpoint publishing in order, and flushes any locally queued one-to-one messages once connectivity returns.

## Related pages

| Goal | Page |
| --- | --- |
| Let an always-on host hold encrypted messages and files for offline devices | [Offline Post & Delegation](/docs/user/offline-post) |
| Weak networks, edge hardware, and mobile scenarios | [Mobile & Edge Devices](/docs/user/edge) |
| Build a self-hosted directory across multiple machines | [Private (Self-Hosted) Network](/docs/user/private-network) |
| Always-on headless servers and containers | [Deploy with systemd](/docs/ops/systemd) · [Deploy with Docker](/docs/ops/docker) |
