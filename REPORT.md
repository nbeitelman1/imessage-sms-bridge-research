# iMessage/SMS → AI Assistant Bridges: Research Report

Compiled: September 2026. Sources: GitHub repositories and project documentation, verified live or via search index as noted per section. This is a scrubbed public edition of private research notes: it covers bridge architectures and project comparisons only — no personal numbers, accounts, message content, or device addresses are included.

## Summary

The goal: an AI assistant notified of incoming texts (for example, pharmacy prescription-ready alerts), for a technical user with a Mac and an iPhone. Several open-source options serve this well. **Recommended ranking by practicality:**

1. **iOS Shortcuts "Message" automation → webhook** — simplest, no Mac needed, fires directly on incoming SMS. iOS 17+ allows silent "Run Immediately".
2. **ranaroussi/imsg-relay** — best Mac-based option: purpose-built native menu-bar app that watches `chat.db` and POSTs `message.received` webhooks, plus a REST API, an MCP server, and a built-in Cloudflare Tunnel. MIT, actively maintained.
3. **openclaw/imsg** — lightest Mac option: `brew install`, then `imsg watch --json | <your forwarder>`. MIT, actively maintained, agent-focused.
4. **BlueBubbles** — richest feature set (REST API + webhooks, reactions, typing, read receipts) but heaviest setup and slower maintenance cadence. Best if the assistant also needs full two-way iMessage behavior.
5. **ausboss/bluebubbles-relay** — thin Python CLI over the BlueBubbles REST API for agents; only makes sense if already running BlueBubbles.

**Key caveat for all Mac-based approaches:** SMS messages only appear in `~/Library/Messages/chat.db` (and thus to any Mac reader) if the iPhone has **Text Message Forwarding** enabled to the Mac, and the Mac must be on and awake to receive them. All readers require **Full Disk Access**; sending requires **Automation → Messages** permission. Pharmacy-style alerts arrive as SMS, so the iPhone-native Shortcuts route (#1) bypasses this caveat entirely.

## Findings

### 1. BlueBubbles

Open-source macOS server that bridges iMessage to any device via a REST API + webhooks.

- Repos: server https://github.com/BlueBubblesApp/bluebubbles-server ; clients https://github.com/BlueBubblesApp/bluebubbles-app
- How it works: an Electron/TypeScript server app on a Mac reads the native `chat.db` (polling for new messages), uses AppleScript for basic send/create, and an optional Private API helper bundle for richer behavior (typing indicators, tapbacks, mark-read, replies, effects, edit/unsend, group management).
- Incoming messages: yes — webhooks (server ≥ 1.0.0) push new-message events; a REST API (≥ 0.2.0) supports polling and querying (`GET /api/v1/message`, `GET /api/v1/chat`, `POST /api/v1/message/text`, `GET /api/v1/ping`). Authentication is a `password` query parameter per request.
- Requirements: a Mac signed into Messages.app with an Apple ID (macOS Sierra or newer); Full Disk Access for the server app; SMS only if iPhone Text Message Forwarding to the Mac is on. An Apple ID is required (it is the iMessage identity).
- Maintenance (September 2026 snapshot): alive but slow. Latest stable was v1.9.9, whose notes acknowledged a long gap between stable updates. Known issues at survey time: message edit broken on macOS Tahoe; the Private API increasingly limited on newer macOS releases; the server certificate had been flagged by Apple at one point (unsigned DMG, right-click → Open needed).
- Bottom line: most feature-rich, heaviest to run, maintenance cadence the weakest of the options surveyed.

### 2. chat.db watchers / forwarders

**ranaroussi/imsg-relay** — https://github.com/ranaroussi/imsg-relay

- Native Swift macOS menu-bar app (macOS 14+): watches `~/Library/Messages/chat.db` and pushes `message.received` / `message.sent` / `message.reaction` events to your HTTPS webhook the moment rows land; crash-safe SQLite retry queue with backoff and dead-letter handling; a queryable REST API; a 7-tool MCP server (stdio + HTTP); a built-in Cloudflare Tunnel (free or named); attachments in both directions; sender allowlist/blocklist; contact name resolution; a local disk archive. Signed and notarized DMG with Sparkle auto-updates. Bearer-token authentication.
- License: MIT. Maintenance at survey time: active (README updated ~11 days before the survey).

**openclaw/imsg** — https://github.com/openclaw/imsg

- Swift CLI: `brew install steipete/tap/imsg`; `imsg watch --json` streams every new `chat.db` row as newline-delimited JSON (filesystem-event trigger + polling fallback, `--since-rowid` cursor for resumable consumers); JSON-RPC stdio mode; sends via Messages.app AppleScript. macOS 14+, MIT, actively maintained at survey time. Used natively by the OpenClaw project's iMessage channel.
- No built-in webhook; you pipe the stream to a small forwarder script. The lightest-weight Mac option.

**jeffhuber/grokbot-imessage-skill** — https://github.com/jeffhuber/grokbot-imessage-skill

- macOS launchd helper (Python) exposing read/triage/search over a JSON request-file protocol; sends only after a native macOS confirmation dialog. MIT, macOS 13+, maintained at survey time. **Pull-based** (on-demand read/triage), not a push notifier — a poor fit for "notify me of incoming texts" on its own.

### 3. iOS Shortcuts auto-forwarding

Confirmed via multiple independent how-tos: the Shortcuts app's personal automation trigger **"Message"** ("When I receive a message") fires on incoming messages in the Messages app, including **SMS** (used in guides for SMS short-code senders such as utility bills and one-time codes). iOS 17+ supports **"Run Immediately"** so it runs silently without per-message confirmation; older iOS versions show a notification requiring a tap.

- Pattern: Automation → trigger Message (filter by sender or "Message Contains") → action "Get Contents of URL" POSTing JSON `{sender, body}` to the assistant's webhook. The sender can be obtained via Find Messages → Get Details → Sender/Phone Number.
- Pros: no Mac required, works directly on the iPhone, sees SMS natively (best for pharmacy-style alerts), free, no jailbreak.
- Cons: needs a publicly reachable HTTPS webhook (or a VPN/tunnel); reliability depends on iOS background automation (occasional missed runs reported); iOS 17+ needed for silent operation.
- Commercial wrapper using the same pattern: ForwardSMS — paid, not open-source; reference only.

### 4. Other gateways

- **ausboss/bluebubbles-relay** — https://github.com/ausboss/bluebubbles-relay — thin Python CLI over the BlueBubbles REST API with draft-then-confirm send gating and a JSON-over-stdout contract for agents (plus a SKILL.md). Requires a BlueBubbles server. Updated ~57 days before the survey.
- **kleinpanic/bluebubbles-mcp** — https://github.com/kleinpanic/bluebubbles-mcp — MCP server (20 tools) over the BlueBubbles REST API. Requires BlueBubbles. Updated ~188 days before the survey.
- **Twilio-based agents** — require a separate Twilio number; they cannot intercept SMS sent to an existing iPhone number. Not applicable.
- **claritylabs-inc/imessage-bridge** — a Bun + Hono server polling `chat.db` every 2 seconds with HMAC-signed webhooks; a project-specific example rather than a packaged tool.

### 5. Project comparison + ranking

| Project | Repo | One-liner | Requirements / limitations | Actively maintained? (Sep 2026) |
|---|---|---|---|---|
| iOS Shortcuts automation | (built into iOS) | "Message" automation trigger POSTs incoming SMS to your webhook | iOS 17+ for silent run; needs a public HTTPS webhook; iOS background-automation reliability | Yes (Apple platform feature) |
| imsg-relay | https://github.com/ranaroussi/imsg-relay | Native menu-bar app: chat.db watcher → webhook events, REST, MCP, tunnel | Mac (14+), signed into Messages, Full Disk Access; SMS needs Text Message Forwarding; MIT | Yes — updated ~11 days before survey |
| openclaw/imsg | https://github.com/openclaw/imsg | CLI: `imsg watch --json` streams chat.db rows as NDJSON | Mac (14+), Full Disk Access; you write the forwarder; SMS needs Text Message Forwarding; MIT | Yes — updated ~7 days before survey |
| BlueBubbles | https://github.com/BlueBubblesApp/bluebubbles-server | macOS server: REST API + webhooks for iMessage/SMS, rich features | Mac + Apple ID signed into Messages, Full Disk Access; heaviest setup; SMS needs Text Message Forwarding | Slow — latest stable v1.9.9 |
| bluebubbles-relay | https://github.com/ausboss/bluebubbles-relay | Python CLI over the BlueBubbles REST API for agents | Requires a BlueBubbles server already running | Moderately — ~57 days before survey |
| grokbot-imessage-skill | https://github.com/jeffhuber/grokbot-imessage-skill | launchd helper: on-demand read/triage/search of iMessage | Pull-based, not a push notifier; macOS 13+, Full Disk Access; MIT | Yes — verified Sep 2026 |

**Ranking for the stated goal** (technical user, Mac + iPhone, wants an assistant notified of incoming texts such as pharmacy alerts):

1. **iOS Shortcuts → webhook** if notification-only and SMS-focused: simplest, zero infrastructure, no Mac dependency.
2. **imsg-relay** if the assistant runs near the Mac, or iMessage + SMS with a real webhook/MCP/REST surface and minimal glue code is wanted.
3. **openclaw/imsg** if a composable CLI and a hand-written forwarder are preferred.
4. **BlueBubbles** if the assistant also needs rich two-way iMessage (reactions, typing, read receipts, group management) — accept heavier setup and slower updates.
5. **bluebubbles-relay** only on top of an existing BlueBubbles install.

## Could not verify

- The exact latest-release date of the BlueBubbles server (the releases page rendered release notes without visible dates in the fetched text; the "alive but slow" assessment rests on the maintainer's own release notes).
- The real-world reliability rate of iOS 17+ "Run Immediately" Message automations (missed runs); sources agree it works silently on 17+, but edge-case reliability is anecdotal.
- Whether a given sender's alerts arrive as SMS vs. another channel — assumed SMS (green-bubble short-code sender), standard for US pharmacy alerts; if they arrive via iMessage/RCS, the Mac `chat.db` route covers them, and the Shortcuts trigger covers both.

## Sources

- https://github.com/BlueBubblesApp/bluebubbles-server/releases — release notes, v1.9.9, maintenance cadence
- https://github.com/BlueBubblesApp — repository update dates
- https://github.com/ranaroussi/imsg-relay — features, install, architecture
- https://github.com/openclaw/imsg — CLI capabilities, watch semantics
- https://github.com/jeffhuber/grokbot-imessage-skill — pull-based helper details
- https://github.com/ausboss/bluebubbles-relay — Python CLI over the BlueBubbles REST API
- https://github.com/kleinpanic/bluebubbles-mcp — BlueBubbles MCP server
- https://forwardsmsapp.com/blog/2024-11-06-how-to-set-up-shortcuts-automation-on-ios/ — Shortcuts Message automation setup, iOS 17+ silent run

*Research compiled September 2026. Maintenance status, versions, and feature claims reflect that snapshot and may have changed since.*
