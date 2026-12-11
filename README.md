# mirroir-mcp: letting AI agents use a real iPhone

> As of December 11, 2026. Based on the [jfarcand/mirroir-mcp](https://github.com/jfarcand/mirroir-mcp) repository and its docs. The project changes quickly, so check upstream for current details.

- **Repository:** [github.com/jfarcand/mirroir-mcp](https://github.com/jfarcand/mirroir-mcp)
- **Website:** [mirroir.dev](https://mirroir.dev)
- **License:** Apache 2.0

## What it is

[mirroir-mcp](https://github.com/jfarcand/mirroir-mcp) is an open-source MCP (Model Context Protocol) server that lets AI agents such as Claude Code, Codex, Cursor, or any other MCP client control a **real iPhone** through macOS **iPhone Mirroring**. Nothing gets installed on the phone: the agent works with the apps that are already signed in on it.

## How it works

1. The agent calls one of mirroir's MCP tools, for example `tap`, `type_text` or `describe_screen`.
2. mirroir captures the mirrored iPhone screen on the Mac.
3. It runs Apple's Vision OCR to find UI elements and work out where to tap. This is needed because iOS exposes no accessibility tree through mirroring, only one opaque `AXHostingView`.
4. It sends input to the mirrored phone through a Karabiner DriverKit virtual keyboard and mouse.
5. The agent looks at the new screen and decides what to do next.

This repeats as an **observe, reason, act** loop:

```mermaid
flowchart LR
    A[AI agent<br/>Claude Code, Codex, Cursor, any MCP client] -- MCP tool call --> B[mirroir-mcp server]
    B -- capture mirrored screen --> C[iPhone Mirroring window on macOS]
    C -- screenshot --> D[Apple Vision OCR<br/>find UI elements and coordinates]
    D -- screen description --> A
    B -- virtual keyboard and mouse<br/>Karabiner DriverKit --> C
    C -- mirroring --> E[Real iPhone]
    E -. screen updates .-> C
```

## Requirements

- macOS 15 Sequoia or later
- An iPhone on iOS 18 or later
- The same Apple ID signed in on the Mac and the iPhone
- iPhone Mirroring set up and working
- Screen Recording and Accessibility permissions granted on the Mac
- One phone at a time

## Install

Homebrew, or the npm installer:

```bash
brew tap jfarcand/tap && brew install mirroir-mcp
npx -y mirroir-mcp install
```

Or the curl one-liner from the website:

```bash
/bin/bash -c "$(curl -fsSL https://mirroir.dev/get-mirroir.sh)"
```

`npx -y mirroir-mcp doctor` reports anything left to fix.

**Claude Code.** Inside a Claude Code session, add the marketplace and install the plugin:

```
/plugin marketplace add jfarcand/mirroir-mcp
/plugin install mirroir@mirroir
/plugin install skills@mirroir   # optional: the community skill library
```

**Claude Desktop.** Download the MCP bundle (`mirroir-mcp.mcpb`) from the [latest release](https://github.com/jfarcand/mirroir-mcp/releases/latest) and double-click it.

Other clients, including OpenClaw, Hermes Agent and VS Code, are covered in the upstream [install guide](https://github.com/jfarcand/mirroir-mcp/blob/main/docs/install.md).

## What it can do

- **47 MCP tools**, including `tap`, `double_tap`, `long_press`, `type_text`, `press_key`, `launch_app`, `swipe`, `scroll_to`, `screenshot`, `describe_screen`, `reset_app`, `set_network`, `measure`, `press_back` and `press_home`. See the full [tool list](https://github.com/jfarcand/mirroir-mcp/blob/main/docs/tools.md).
- **Explore and learn:** explore an app to generate `SKILL.md` files that describe how to do tasks in it.
- **Replay without a model:** compile skills into replays that need no LLM, for CI checks.
- **Games:** it beat Chess.com's strongest bot in tap games.
- **VNC support:** clients that can't speak MCP can see and drive the phone over the standard VNC protocol.

## Safety

- **Read-only by default.** Only the 14 read-only tools are exposed until `permissions.json` allows more.
- **Blocked apps.** A `blockedApps` list stops mirroir from opening listed apps, such as Wallet, or tapping their icons.
- **Passwords stay yours.** mirroir never answers the Mac's password or Touch ID prompts.
- **Kill switches.** Quit iPhone Mirroring, pick up or unlock the phone, lock the Mac screen, or end the server.
- **Pause and resume.** `mirroir pause` stops further input from reaching the phone, and `mirroir resume` turns it back on.

## Known issues (from GitHub)

- On macOS 27.0.1, Spotlight won't open, and an HID swipe can't move between Home Screen pages (a mouse drag can).
- `type_text` intermittently loses Cmd+A and the capital letter typed after Delete.
- Alternating capital letters is an Apple bug in the mirroring compositor.
- On macOS 27.3, tap and key window events are accepted and then dropped, so nothing reaches the phone ([#84](https://github.com/jfarcand/mirroir-mcp/issues/84)).
- Unreliable scrolling and swiping in iPhone Mirroring is a complaint on Apple's side that has gone unresolved for about 5 months.
- Clipboard paste doesn't work programmatically.

## Community usage

One user runs a dedicated "agent phone", with its own Apple ID and its own phone number, connected to a Mac mini. They drive it from Claude Code and from local open models running on DGX Sparks. Their rules block taps on payment buttons, allow only one password try, and stop when a captcha appears.

## Project status

About 527 stars, 6 open issues, and actively maintained. The latest commit was on December 11, 2026 at 8:33 AM CST.

## Attribution

This is an unofficial explainer. mirroir-mcp is created by [jfarcand](https://github.com/jfarcand) and contributors and is licensed under [Apache 2.0](https://github.com/jfarcand/mirroir-mcp/blob/main/LICENSE). All credit for the software goes to the upstream project. This page is not affiliated with or endorsed by the mirroir-mcp authors or Apple.
