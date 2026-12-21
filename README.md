# Pushary for Windows

Pushary for Windows shows your AI agents' questions in an island at the top of your screen. When Claude Code, Codex or Cursor stops to ask you something, you answer with one shortcut and the agent keeps going. When you step away, the same question reaches your phone.

**[Get Pushary for Windows](https://pushary.com/download?utm_source=github&utm_medium=oss-adapter&utm_campaign=pushary-windows&utm_content=readme#windows)** · [Windows app guide](https://pushary.com/docs/agents/windows-app?utm_source=github&utm_medium=oss-adapter&utm_campaign=pushary-windows&utm_content=readme)

## Install

1. Download the installer for your PC: [x64](https://github.com/Pushary/pushary-windows/releases/latest/download/Pushary-win-x64-Setup.exe) or [ARM64](https://github.com/Pushary/pushary-windows/releases/latest/download/Pushary-win-arm64-Setup.exe).
2. Run it. Pushary installs for your Windows user only, so it needs no administrator rights.
3. Sign in, or create an account.
4. Click **Connect my agents** if it asks. Pushary sets up the agents it finds on your PC.

You need 64-bit Windows 10 (version 2004 or later) or Windows 11. You don't need Node.js.

If Windows SmartScreen says it protected your PC, click **More info**, then **Run anyway**. SmartScreen shows this for new apps it has not seen often yet.

## Answer from any app

| Shortcut | What it does |
| --- | --- |
| `Ctrl+Alt+Y` | Approve |
| `Ctrl+Alt+N` | Deny |
| `Ctrl+Alt+P` | Open the island and give it the keyboard |

## Agents it sets up

Claude Code, Codex, Cursor, Gemini CLI, Antigravity CLI, VS Code, OpenCode, Grok Build, OpenHands, Qwen Code, CodeBuddy, Qoder, Droid and Devin CLI.

Agents inside WSL need their own setup. Run `npx -y pushary@latest setup` inside WSL.

## Plans

The Windows app is included in every agent plan. New accounts start with a 3-day free trial, then $9.99 a month. See [pricing](https://pushary.com/pricing?utm_source=github&utm_medium=oss-adapter&utm_campaign=pushary-windows&utm_content=readme), or [Pushary for Teams](https://pushary.com/teams?utm_source=github&utm_medium=oss-adapter&utm_campaign=pushary-windows&utm_content=readme) for shared approval rules.

## About this repository

This repository holds the releases and the update feed for the app. The source code is not here.
