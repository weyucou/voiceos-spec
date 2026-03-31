# CLAUDE.md — voiceos-spec

This is the specification repository for VoiceOS — a voice-first Linux desktop OS distribution. It contains intent, architecture decisions, and design documents.

## Project Overview

VoiceOS is a voice-first Linux desktop environment where an always-on AI agent is the primary interface. The user speaks; the agent acts. A heads-up display surfaces context, status, and agent actions.

**Parent issue:** [task-management#3](https://github.com/weyucou/task-management/issues/3)

## Key Files

| File | Purpose |
|------|---------|
| `docs/vision.md` | Goals, non-goals, customer journey, project phases |
| `docs/architecture.md` | System diagram, tech stack, component map |
| `docs/architecture-decisions.md` | All Architecture Decision Records |

## Conventions

- All architecture decisions go in `docs/architecture-decisions.md` as ADR entries
- Phase gate criteria live in `docs/validation/phase{N}-gate.md`
- Research notes go in `docs/research/`
- This repo contains **intent** only — implementation lives in component repos (voiceos-distro, voiceos-agent, etc.)

## Do Not

- Do not commit OS build artifacts or binaries here
- Do not start implementation work before Phase 0 gate is signed off
