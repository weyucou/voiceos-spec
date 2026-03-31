# Architecture — VoiceOS

## System Overview

```mermaid
graph TD
    subgraph Input
        WW[Wake Word Detector<br/>e.g. Porcupine/openWakeWord]
        MIC[Microphone Input]
    end

    subgraph Speech["Speech Layer"]
        STT[STT Engine<br/>e.g. Whisper / Vosk]
        TTS[TTS Engine<br/>e.g. Piper / Coqui]
    end

    subgraph Agent["Agent Layer"]
        AGENT[AI Agent<br/>Claude / local LLM]
        TOOLS[Tool Registry<br/>shell, fs, web, code]
    end

    subgraph Display["Display Layer"]
        HUD[Heads-Up Display<br/>X11/Wayland Overlay]
    end

    subgraph OS["OS Layer"]
        KERNEL[Linux Kernel]
        DE[Minimal Desktop Env<br/>e.g. i3 / Sway]
    end

    MIC --> WW
    WW -->|wake| STT
    STT -->|text command| AGENT
    AGENT -->|tool calls| TOOLS
    TOOLS -->|results| AGENT
    AGENT -->|response text| TTS
    AGENT -->|context/status| HUD
    TTS -->|audio| MIC
```

## Technology Stack

| Layer | Technology | Notes |
|-------|-----------|-------|
| Wake Word | openWakeWord / Porcupine | Low-power always-on detection |
| STT | OpenAI Whisper (local) / Vosk | Whisper for accuracy; Vosk for low-latency |
| TTS | Piper / Coqui TTS | Local, fast, good quality |
| Agent | Claude API / Ollama (local) | Claude for capability; Ollama for offline |
| Agent Framework | Python + claude-agent-sdk | Consistent with weyucou tooling |
| HUD | PyQt6 overlay / Eww widget | Wayland-compatible overlay |
| Desktop | Sway (Wayland) / i3 (X11) | Minimal tiling WM |
| Base OS | Arch Linux / NixOS | Reproducible builds; minimal footprint |
| Build | live-build / mkosi | ISO generation |

## Repository Structure

| Repository | Purpose |
|------------|---------|
| [voiceos-spec](https://github.com/weyucou/voiceos-spec) | This spec — intent, architecture, decisions |
| *(Phase 1)* voiceos-agent | Voice agent service (STT → agent → TTS loop) |
| *(Phase 2)* voiceos-hud | HUD overlay for desktop context display |
| *(Phase 3)* voiceos-distro | OS build system (ISO generation, packages) |

## Key Design Decisions

See [Architecture Decisions](architecture-decisions.md) for full ADR history.

| Decision | Choice | ADR |
|----------|--------|-----|
| Agent framework | Python claude-agent-sdk | ADR-001 |
| Desktop environment | Sway (Wayland) | *(pending)* |
| STT engine | Whisper (accuracy) vs Vosk (speed) | *(pending)* |
| OS base | Arch vs NixOS | *(pending)* |
