<div align="center">

<img width="1200" alt="OpenCognit — The ADE for your coding agents." src="assets/banner.jpg" />

# OpenCognit Desktop

**The ADE for your coding agents.**

Run Claude Code, Codex, Gemini, Kimi and more side by side, as conversations or in real terminals — locally, with the subscriptions you already have.

[![Latest release](https://img.shields.io/github/v/release/OpenCognitOS/opencognit-releases?color=d8b46a&label=release)](https://github.com/OpenCognitOS/opencognit-releases/releases/latest)
[![Downloads](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fopencognit.com%2Fstats.json&query=%24.downloads&label=downloads&color=d8b46a)](https://github.com/OpenCognitOS/opencognit-releases/releases)
[![Website](https://img.shields.io/badge/website-opencognit.com-d8b46a)](https://opencognit.com)
[![Discord](https://img.shields.io/badge/Discord-join%20us-5865F2?logo=discord&logoColor=white)](https://discord.gg/tETGphzjwF)

**[⬇ Download for Linux](https://github.com/OpenCognitOS/opencognit-releases/releases/latest/download/OpenCognit-linux-x86_64.AppImage)** · **[⬇ Download for Windows](https://github.com/OpenCognitOS/opencognit-releases/releases/latest/download/OpenCognit-windows-setup.exe)** · [.deb](https://github.com/OpenCognitOS/opencognit-releases/releases/latest/download/OpenCognit-linux-amd64.deb) · [All releases](https://github.com/OpenCognitOS/opencognit-releases/releases)

**macOS** (Apple Silicon, beta) — in Terminal: `curl -fsSL https://opencognit.com/mac.sh | sh`


⭐ **Like it? [Star OpenCognit on GitHub](https://github.com/OpenCognit/OpenCognit)** — it helps others find it.

</div>

---

<p align="center">
  <img src="assets/screens/neurons.webp" width="820" alt="Neurons: your code as a map, agents working on it" />
  <br />
  <sub><b>Neurons</b> — your code as a map, grouped by imports; agents show up where they work, and you see two of them on the same file before it becomes a conflict</sub>
</p>

## One harness for every agent

<p align="center">
  <img src="assets/screens/harness.jpg" width="900" alt="Harness: what flows into every agent, graded A to D" />
</p>

Every coding CLI brings its own instructions, tools and approvals. OpenCognit puts **one harness** on top:
the same `AGENTS.md`, the same MCP servers and the same guardrails for every agent — and a **grade from A to D**
that tells you when something is off: an `AGENTS.md` that's too large, references to files that no longer exist,
a tool missing in one CLI, outdated decisions in the project memory. One click hands the cleanup to an agent.

<table>
  <tr>
    <td width="50%"><img src="assets/screens/grid.jpg" alt="Grid" /><br /><b>Grid</b> — every agent in a real terminal, side by side</td>
    <td width="50%"><img src="assets/screens/orchestrator.jpg" alt="Orchestrator" /><br /><b>Orchestrator</b> — describe a goal, it hands out the work</td>
  </tr>
  <tr>
    <td><img src="assets/screens/chat.jpg" alt="Conversation" /><br /><b>Conversations</b> — change a message and go on from there, queue the next one, see what the agent has touched</td>
    <td><img src="assets/screens/live-board.jpg" alt="Live board" /><br /><b>Live board</b> — who works on what, who is free and who waits for you</td>
  </tr>
  <tr>
    <td><img src="assets/screens/tasks.jpg" alt="Task board with autopilot" /><br /><b>Task board with autopilot</b> — the cards you choose get done, each in its own copy, checked with your tests</td>
    <td><img src="assets/screens/guardrails.jpg" alt="Guardrails" /><br /><b>Guardrails</b> — risky commands wait for your OK, or run in autonomous mode</td>
  </tr>
  <tr>
    <td><img src="assets/screens/architecture.jpg" alt="Architecture" /><br /><b>Architecture</b> — your modules as a map, with the agents where they work</td>
    <td><img src="assets/screens/globe.jpg" alt="Globe" /><br /><b>Globe</b> — the code of your project as a globe you can turn</td>
  </tr>
  <tr>
    <td><img src="assets/screens/control-room.jpg" alt="Control room" /><br /><b>Control room</b> — what needs you, running work, results and conflicts at a glance</td>
    <td><img src="assets/screens/preview.jpg" alt="Live preview" /><br /><b>Live preview</b> — the result right next to your agents</td>
  </tr>
  <tr>
    <td><img src="assets/screens/usage.jpg" alt="Usage" /><br /><b>Usage</b> — tokens of every CLI from local logs, with API value</td>
    <td><img src="assets/screens/setup.jpg" alt="Setup" /><br /><b>Setup</b> — install agents and sign in with a click; five styles</td>
  </tr>
</table>

## About

Installers and release notes for **OpenCognit Desktop**, the command center for AI coding agents:
run **Claude Code, Codex, Gemini CLI, Kimi and Hermes side by side** in one window — on your
machine, with the subscriptions you already have.

## Download

Grab the latest version from **[Releases](../../releases/latest)**:

| System | File |
|---|---|
| Linux (any distro) | `OpenCognit-<version>-x86_64.AppImage` — make it executable, then run it |
| Debian / Ubuntu | `OpenCognit-<version>-amd64.deb` — `sudo apt install ./OpenCognit-<version>-amd64.deb` |
| Windows 10/11 | `OpenCognit-Setup-<version>.exe` — not signed yet: on a SmartScreen warning click „More info“ → „Run anyway“ |
| macOS (Apple Silicon, beta) | In Terminal: `curl -fsSL https://opencognit.com/mac.sh \| sh` — checks the download and puts OpenCognit into Applications; run it again to update |

The app checks this page for new versions and offers updates itself — nothing else is sent.

## Requirements

- **Linux or Windows 10/11, 64-bit (x86_64)**, or **macOS on Apple Silicon** (M1 or newer, beta) — Intel Macs and Linux/Windows on ARM not yet supported
- **At least one coding CLI**: Claude Code, Codex, Gemini CLI, Kimi Code, Hermes and more. The setup installs them
  with a click, with Node.js where it is missing, and leads on to the sign-in
- **Git** — recommended for snapshots, worktrees, variants and the review card. The setup offers it if it is missing
  (the `.deb` installs it for you)
- Optional: GitHub CLI (`gh`) for pull requests

> [!TIP]
> **AppImage won't start?** Newer Ubuntu versions don't ship FUSE 2 anymore:
> `sudo apt install libfuse2t64` (Ubuntu 24.04) or `sudo apt install libfuse2` (22.04).
> The `.deb` doesn't need it.

## Feedback & bugs

- **Bug report:** [open an issue](https://github.com/OpenCognit/OpenCognit/issues/new/choose) with what you
  did, what you expected, your OS, CLI and OpenCognit version.
- **Questions and ideas:** [Discussions](https://github.com/OpenCognit/OpenCognit/discussions) or the
  [Discord](https://discord.gg/tETGphzjwF).

---

OpenCognit Desktop is proprietary software. This repository only contains release files, not the
source code.
