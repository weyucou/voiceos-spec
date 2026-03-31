# Vision — VoiceOS

## Problem Statement

Developers increasingly interact with AI agents, yet the desktop OS remains keyboard/mouse-centric. Voice interaction with agents is possible (STT/TTS is mature), but no cohesive Linux desktop experience exists that treats voice as the primary input. Current setups require manual integration of STT, TTS, agent frameworks, and display layers — friction that discourages adoption.

## Customer Journey

```
Wake Word → STT Capture → Agent Processing → TTS Response → HUD Display
```

1. **Wake** — user speaks wake word; system activates listening
2. **Capture** — STT converts speech to text command/query
3. **Process** — AI agent interprets intent, executes action (file ops, web search, code, etc.)
4. **Respond** — TTS vocalises agent response
5. **Display** — HUD surfaces relevant context (status, code, web results)

## Goals

| # | Goal | Phase |
|---|------|-------|
| G1 | Voice-activated AI agent as primary desktop interface | Phase 0 |
| G2 | Always-on listening with low-latency STT (< 500ms) | Phase 1 |
| G3 | Agent can execute system commands, file operations, web search | Phase 1 |
| G4 | Heads-up display (HUD) for visual context | Phase 2 |
| G5 | Bootable ISO / installable distribution | Phase 3 |
| G6 | Multi-agent support (specialised agents for coding, research, etc.) | Phase 4 |

## Non-Goals (v1)

- No GUI application framework (no Electron, no Qt apps)
- No mobile / ARM support in Phase 0–1
- No cloud-hosted agent (all local inference in Phase 0–1)
- No commercial distribution or support contracts

## Project Phases

| Phase | Focus | Gate Criteria |
|-------|-------|---------------|
| 0 | Discovery & Research | Stack decisions made; ADRs written; Phase 0 gate signed |
| 1 | Core Voice Agent | STT → agent → TTS loop working end-to-end locally |
| 2 | HUD & Desktop Integration | X11/Wayland overlay; agent can control desktop |
| 3 | Distribution Build | Bootable ISO with installer; tested on 1 hardware target |
| 4 | Multi-agent & Ecosystem | Tool profiles, specialised agents, plugin system |
