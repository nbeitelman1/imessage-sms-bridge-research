# iMessage / SMS Bridge Projects — Research

**Can an AI assistant actually read your texts?** On iPhone, the answer is yes — but the route you pick decides whether it takes ten minutes or an always-on Mac.

This repository publishes a September 2026 survey of open-source projects that give programs access to iMessage and SMS on Apple devices, so an assistant can be notified of incoming messages — prescription-ready alerts, delivery notices, one-time codes — and triage them automatically.

## The problem

Apple does not offer a public API for reading Messages. Every bridge therefore works around one of three doors:

1. **On the phone itself** — iOS Shortcuts' "Message" automation trigger, which fires on incoming messages (including SMS) and can POST them to a webhook.
2. **On a Mac** — reading `~/Library/Messages/chat.db`, the SQLite database behind Messages.app. Every Mac-side tool lives or dies by this file.
3. **Through a full server** — BlueBubbles, which wraps `chat.db` plus AppleScript (and an optional Private API helper) into a REST API + webhook service.

## What was surveyed

- **BlueBubbles** — the richest bridge: REST API, webhooks, reactions, typing indicators, read receipts, group management.
- **ranaroussi/imsg-relay** — a native menu-bar app that watches `chat.db` and pushes webhook events, with a REST API, an MCP server, and a built-in tunnel.
- **openclaw/imsg** — the lightest option: a CLI that streams new `chat.db` rows as newline-delimited JSON.
- **iOS Shortcuts automation** — no Mac, no install; the trigger fires on the phone and calls your webhook directly.
- **BlueBubbles satellites** — `bluebubbles-relay` (agent CLI) and `bluebubbles-mcp` (MCP server) layered on top of a BlueBubbles install.
- **grokbot-imessage-skill** — a pull-based read/triage helper (useful, but not a notifier).

Full comparison table, requirements, maintenance status, and sources are in **[REPORT.md](REPORT.md)**.

## The core trade-off

> **Richness lives on the Mac. Simplicity lives on the phone.**

Every Mac-based approach inherits the same two constraints: SMS only reaches `chat.db` if the iPhone has **Text Message Forwarding** enabled to that Mac, and the Mac must be **on and awake** to receive anything. All readers also need **Full Disk Access**; sending additionally needs **Automation → Messages** permission.

The Shortcuts route skips all of that — it sees SMS natively on the phone — but gives you a trigger, not a conversation: no history search, no reactions, no rich two-way iMessage.

## Conclusions

Ranked by practicality for a technical user with a Mac and an iPhone who wants an assistant notified of incoming texts:

1. **iOS Shortcuts → webhook** — simplest path for notification-only, SMS-focused use. Zero infrastructure, no Mac dependency.
2. **imsg-relay** — best Mac-based option: purpose-built webhooks, REST, and MCP with minimal glue code.
3. **openclaw/imsg** — best for tinkerers who prefer a composable CLI and writing their own forwarder.
4. **BlueBubbles** — pick it when the assistant also needs full two-way iMessage behavior; accept the heaviest setup and the slowest release cadence.
5. **bluebubbles-relay** — only makes sense on top of an existing BlueBubbles install.

## Companion project

This research is the companion to a hands-on SMS relay toolkit release — the survey here is what informed which bridge architecture was worth building on.

## License

MIT — see [LICENSE](LICENSE). Research compiled September 2026; project maintenance status reflects that snapshot.
