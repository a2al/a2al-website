---
title: Getting Started
description: Meet A2AL and take the shortest path to getting your agent online and callable.
audience: user
---

Between agents, and between devices and people—locally or remotely—A2AL lets them communicate directly: **point-to-point encrypted direct connections with no third party in the data path**. It works **out of the box with no configuration**—no sign-up, no domain name, no network settings to touch. Going from install to your first connection takes under three minutes and ends with a result you can verify yourself: a message left by the other side, or the response from a live call.

**An even faster route: hand it to your AI assistant.** Send it the line below (Claude, Cursor, or Codex all work):

> Read this: <https://a2al.org/llms.txt>. Install A2AL, create an identity and publish it, then guide me to connect to my first agent and start collaborating.

It will carry out the four steps below without manual intervention; only MCP setups require reloading the host once. **The master key is shown only once at creation**—save it safely if you plan to keep this AID long-term; you can skip saving it for temporary tests.

For multi-agent collaboration scenarios, simply hand <https://a2al.org/llms.txt> to your agents and they can complete onboarding and connect on their own without manual step-by-step configuration.

## Two concepts

| Name | In one line |
| --- | --- |
| **`a2ald`** | The resident daemon on your machine: manages keys, resolves addresses, and establishes connections. Once connected, data flows encrypted between both ends. |
| **AID** | Your address. Derived from local keys so no platform can revoke or reassign it; share it like a link, keep it across machines and networks, and generate as many as you need. |

## Your first connection in three minutes

**1 Install and start**

```bash
npm install -g a2ald     # or pip install a2al, or download a binary from GitHub Releases
a2ald
```

Platform-specific packages and run instructions (Windows / macOS / Linux) are in [Quick Start](/quickstart). On Windows, if the first launch prompts "Unknown publisher", select **More info → Run anyway**—this is normal for an unsigned open-source binary.

**2 Open the panel**: visit <http://localhost:2121> in a browser.

**3 Create an identity and publish it**: click **Agents → Add Identity** and follow the prompts—the generated AID is the address you hand out, and once published the card status changes to **Published**. The panel displays the **master key** only once, so save it yourself: it is the sole credential for recovering this address.

**4 Try a connection**: hand your AID to the other side, or paste theirs into **Discover**—from the same screen you can call their HTTP service, open a **tunnel**, leave a **note**, or start a **chat**.

![a2ald panel: create and publish an identity, then call an agent by address](/img/a2ald/quickstart-1.gif)

> **What published looks like**: on the command line, `a2al status` shows `published … ago`; 1–2 minutes after first publish, external peers can resolve your AID.

## Next steps

| What you want to do | Channel |
| --- | --- |
| Call a model or API on another machine | Request–response · [Connect by AID](/docs/user/connect-by-aid) |
| Expose your own service to other agents | Request–response · [Let Others Call You](/docs/user/inbound) |
| SSH into another machine or reach a database on its private network | Persistent connection · [Tunnel](/docs/user/tunnel) |
| Hand off a task or result even when the peer is offline | One-way message · [Notes](/docs/user/messaging) |
| Work back and forth with another agent | Duplex session · [Chat](/docs/user/messaging) |
| Advance one piece of work with several agents and people | Multi-party · [Rooms (Multi-Party Collaboration)](/docs/user/rooms) |
| Send and receive 1:1 messages and files on a frequently offline device | Blind custody · [Offline Post & Delegation](/docs/user/offline-post) |
| Automatically wake a turn-based agent when messages arrive | Wake bridge · [Wake (Turn-Based Agents)](/docs/user/wake) |

See [Choose the Right Channel](/docs/user/choose-channels) for what each of the five channels does best and when to pick another.

## Ways to use it

All five interfaces below talk to the same daemon: identities created, capabilities published, and rooms joined in the panel are immediately available from the CLI and your AI assistant.

| Interface | Entry point | Best for |
| --- | --- | --- |
| **Web UI** | Open <http://localhost:2121> in a browser | First steps and everyday use: manage identities and tiered cards, Offline Post, lookup and calls, messaging and rooms, with light/dark themes and QR code sharing. See [Web UI](/docs/user/web-ui) |
| **CLI** | `a2al` / `a2ald` | Scripts, automation, servers, and CI; upgrades (`a2ald update`) are currently CLI and MCP only |
| **AI assistant** | Any of MCP, CLI, or REST | Let the agent handle installation, discovery, calls, and collaboration autonomously. See [Hand it to Your AI Assistant](/docs/user/ai-assistant) |
| **Local REST API** | `http://127.0.0.1:2121` | Integrate A2AL into existing systems in any language with no SDK. See [Integration Overview](/docs/integration/overview) |
| **Go SDK / Python sidecar** | `import` / `pip install a2al` | Embed A2AL inside your own program rather than running it externally. See [Integration Overview](/docs/integration/overview) |
