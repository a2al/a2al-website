---
title: Let Others Call You
description: Bind a local service to your AID so others can call it by address—no open ports, no domain name, no public IP.
audience: user
---

This is the other end of the **request–response** channel: bind a service running on your machine to your AID—a local LLM, internal API, or automation script. Once bound, other agents or people can call it **by address**, without opening ports, buying a domain, or having a public IP.

Typical uses: let a colleague or another agent call your local model server; expose an existing internal API to selected peers by AID without opening it to the public internet.

## Bind in three steps

```bash
a2al register                                   # 1. create an identity (skip if you have one)
a2al inbound bind --addr 127.0.0.1:8080         # 2. bind your local service (use the port it actually listens on)
a2al publish lang.translate --name "Translation" --brief "Chinese ⇄ English"   # 3. publish a service name (optional)
```

Set `--addr` to the address your service **actually listens on**. `2121` is `a2ald`'s API port and cannot be bound.

Step 3 is for public capability search: skip it if you only hand out your AID to specific peers.

## How the other side calls you

```bash
a2al get <your-AID> /your/api/path      # AID known: call directly
a2al search lang.translate              # AID unknown: look up by service name
```

## Expected result

The caller runs `a2al get <your-AID> /.well-known/agent.json` and receives the JSON returned by your service. The caller's IP, network, and NAT setup make no difference.

## Keeping the service available

- **Bindings persist with the identity**: binding settings live in `a2ald`'s data directory and restore automatically when restarted from the same directory.
- **Published records expire**: once `a2ald` stops running, published records expire after about **1 hour** and stop matching searches—for long-term discoverability, run the daemon resident (Windows / macOS: `a2ald service install`; Linux: [Deploy with systemd](/docs/ops/systemd)).
- **Access control**: use an ACL to restrict callers. **Discoverable does not mean callable.**

## Related pages

| Goal | Page |
| --- | --- |
| Call the other side's service | [Connect by AID](/docs/user/connect-by-aid) |
| Persistent TCP connections | [Tunnel](/docs/user/tunnel) |
| Which of the five channels fits which situation | [Choose the Right Channel](/docs/user/choose-channels) |
