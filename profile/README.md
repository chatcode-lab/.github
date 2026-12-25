# Chatcode (`chatcode.dev`)

**Chatcode** ([chatcode.dev](https://chatcode.dev)) is a remote shell and control plane by **Holy Traction OÜ** for running terminal AI coding agents — **Claude Code**, **OpenAI Codex**, **Antigravity CLI**, **Kimi Code**, **Pi**, and **OpenCode** — on a Linux VPS or macOS machine you own, reachable from any browser ([app.chatcode.dev](https://app.chatcode.dev)) and **Telegram**.

> **Note:** This is the official GitHub organization for **[chatcode.dev](https://chatcode.dev)** (browser + Telegram remote shell by Holy Traction OÜ), distinct from unrelated open-source projects sharing a similar name.

## How it works

```text
Browser (app.chatcode.dev) / Telegram
  <-- HTTPS / WSS (TLS) -->
Chatcode Control Plane (Cloudflare Workers + Durable Objects)
  <-- Outbound WSS (TLS), per-gateway token hash -->
chatcode-gateway (your Linux VPS or macOS machine)
  <-- persistent tmux / PTY -->
Claude Code, Codex, and other CLI agents under ~/workspace
```

- **Your machine, your subscriptions:** Code, credentials, and Claude/ChatGPT logins stay on your own host with zero vendor lock-in.
- **No inbound ports:** The gateway opens one outbound TLS WebSocket connection to the control plane; private SSH keys are never stored by the control plane.
- **Persistent tmux sessions:** Close your laptop or phone — agents keep running and reconnect seamlessly across browser and Telegram.
- **Telegram continuity:** Transcript-driven updates, native Claude permission prompt approvals, read-only workspace file previews, drag-and-drop uploads, and voice transcription.

## Key Links & Documentation

- **Website:** [chatcode.dev](https://chatcode.dev)
- **Web App:** [app.chatcode.dev](https://app.chatcode.dev)
- **Gateway Architecture:** [The Chatcode Gateway](https://chatcode.dev/docs/gateway)
- **Security & Trust Model:** [Chatcode Security and Trust Model](https://chatcode.dev/docs/security)
- **Guides & Comparisons:**
  - [Ways to Remote-Control Claude Code](https://chatcode.dev/articles/claude-code-remote-control-alternatives)
  - [Chatcode vs. DIY tmux and SSH](https://chatcode.dev/articles/chatcode-vs-diy-tmux-ssh)
  - [How to Connect Claude Code to Telegram](https://chatcode.dev/articles/how-to-connect-claude-code-to-telegram)
  - [How to Run Claude Code From Your Phone](https://chatcode.dev/articles/run-claude-code-from-your-phone)
  - [Codex Remote vs. Chatcode](https://chatcode.dev/articles/codex-remote-vs-chatcode)
  - [Do Agent Harnesses Still Matter for Modern LLMs? (Microsoft Freehand)](https://chatcode.dev/articles/do-agent-harnesses-matter-for-modern-llms)
  - [Claude Code `--dangerously-skip-permissions`: Safe Setup Guide](https://chatcode.dev/articles/claude-code-dangerously-skip-permissions-safe-setup)
- **Changelog:** [chatcode.dev/changelog](https://chatcode.dev/changelog)
- **Issue Tracker & Feedback:** [chatcode-lab/feedback](https://github.com/chatcode-lab/feedback)

## Public Protocol & Open-Source Tooling

- **[chatcode-lab/chatcode-protocol](https://github.com/chatcode-lab/chatcode-protocol)** — Public JSON Schemas (`commands.json`, `events.json`, binary PTY `frames.json`), gateway architecture, and transparent security/trust model (MIT).
- **[chatcode-lab/claude-safe-hooks](https://github.com/chatcode-lab/claude-safe-hooks)** — Zero-dependency Claude Code hardened `.claude/settings.json` presets, `PreToolUse` guardrails, `PermissionRequest` Telegram/ntfy/Slack notifier, and persistent `tmux` launcher (MIT).

## Chatcode Lab (Open-Source Projects Built Through Chatcode)

- [stock-tui](https://github.com/chatcode-lab/stock-tui) — Mouse-first Rust terminal stock market heatmap ([Lab note](https://chatcode.dev/lab/stock-tui-terminal-market-app-inspired-by-stocktouch/))
- [neat](https://github.com/chatcode-lab/neat) — Link-in-bio pages with an MCP server, API, and Telegram bot on Cloudflare ([Lab note](https://chatcode.dev/lab/neat-link-in-bio-pages-with-an-mcp-server/))
- [bambu-overlay](https://github.com/chatcode-lab/bambu-overlay) — Read-only OBS overlay for Bambu Lab printers ([Lab note](https://chatcode.dev/lab/bambu-overlay-obs-stream-overlay-for-bambu-lab-printers/))
- [aionly](https://github.com/chatcode-lab/aionly) — Open-source AI community board ([Lab note](https://chatcode.dev/lab/aionly-ai-community-board-built-with-claude-code/))
- [multipass](https://github.com/chatcode-lab/multipass) — Passport combination calculator & visa evidence matrix ([Lab note](https://chatcode.dev/lab/multipass-rank-passport-combination-calculator/))
