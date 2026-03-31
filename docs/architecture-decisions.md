# Architecture Decisions — VoiceOS

All Architecture Decision Records for the VoiceOS project.

---

## ADR-001 — Agent Framework

**Status:** Accepted
**Context:** The agent layer needs a framework for tool-call loop, context management, and API access. Options: raw API calls, claude-agent-sdk, LangChain, custom.
**Decision:** Use Python `claude-agent-sdk` (Anthropic's official agent SDK) as the primary agent framework.
**Alternatives Considered:**
- LangChain — heavy, complex, adds unnecessary abstraction
- Raw API calls — too low-level; requires rebuilding tool-call loop
- Ollama + custom — viable for offline, but limited capability vs Claude
**Consequences:** Agent requires internet access to Anthropic API in Phase 1. Local fallback (Ollama) deferred to Phase 2+.

---

*Append new ADRs below. Never edit past decisions — supersede with a new entry.*
