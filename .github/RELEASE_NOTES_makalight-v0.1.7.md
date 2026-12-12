# MakaLight v0.1.7

## Highlights

Functionality release for **Maka Studio Light**: clickability fixes, relay encode sync, stream metadata, scene persistence, tray while live, startup/console polish, and WASAPI hardening.

## What's new

- **Studio clickability** — onboarding no longer blocks clicks; addon RTMP settings wired; scene menu null-safety (#111).
- **Startup performance** — `MAKALIGHT_STARTUP_LOG=1` phased timings; relay auto-start tuning (#109).
- **No console flashes** — hidden subprocesses for PowerShell/taskkill/node on Windows (#110).
- **WASAPI window/game audio** — worker backpressure, handshake timeouts, Go reap on stop (#112).
- **Active scene persistence** — last scene restored on relaunch (#114).
- **Relay `/config` sync** — encode, GPU, audio bitrates pushed from settings (#116).
- **Relay verify UX** — per-check hints and clearer failure copy (#115).
- **Stream title/category** — editable sidebar fields persisted to settings (#117).
- **Minimize to tray while live** — Windows systray + hide-on-close when streaming (#113).

## Install

Download **MakaLight-amd64-installer.exe** from this release. Portable `MakaLight.exe` alone does not install relay, Node, or window-audio helpers.