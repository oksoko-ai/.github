<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/oksoko-ai/oksoko/main/docs/brand/oksoko-mark-light.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/oksoko-ai/oksoko/main/docs/brand/oksoko-mark-dark.svg">
    <img alt="Oksoko" src="https://raw.githubusercontent.com/oksoko-ai/oksoko/main/docs/brand/oksoko-icon.svg" width="96">
  </picture>

  <h1>Oksoko</h1>
  <p><strong>Many minds. One will.</strong></p>
  <p><em>Your AI subscriptions. Your team. Your rules.</em></p>
</div>

**Oksoko** is a self-hosted, provider-independent, quota-aware multi-agent orchestration platform written in pure Python 3.11+ with zero external runtime dependencies.

It lets you coordinate **Claude Code**, **OpenAI Codex**, and **Google Antigravity** (plus local OpenAI-compatible models such as Ollama and extensible SDK adapters) from a single conversation, CLI, local MCP/ACP server, Web Panel, or Telegram — without paying for duplicate API keys or letting agents run unchecked.

### Key Capabilities (`v0.5.0`)
- **Multi-agent workflows:** `TEAM` (isolated worktree writes with line-by-line diff preview & SHA-256 digest approval), `Auto`, `Council`, `Court`, anonymous 2–4 candidate `Tournament`, `Shadow`, and `Autopilot`.
- **Quota & billing safety:** Fail-closed subscription/free billing checks, zero-overage guardrails, shared quota pool awareness, per-agent reserves, optional hard quota cutoffs, and live mid-task handover.
- **Full transparency:** Expandable *"Who did the work?"* subtask attribution (profile, model, effort, token counts, quota observations), Flight Recorder traces, and `shell=False` acceptance-criteria verification.
- **Cross-platform:** Native user-local installers and verified updaters for **Linux**, **macOS** (`scripts/install.sh`), and **Windows** (`scripts/install.ps1`).

### Start Here
- **Repository:** [oksoko-ai/oksoko](https://github.com/oksoko-ai/oksoko)
- **Latest Release:** [v0.5.0](https://github.com/oksoko-ai/oksoko/releases/latest)
- **AI-Assisted Setup (EN/TR):** [AI_INSTALL.md](https://github.com/oksoko-ai/oksoko/blob/main/AI_INSTALL.md)
- **Installation & Rollback:** [docs/INSTALLATION.md](https://github.com/oksoko-ai/oksoko/blob/main/docs/INSTALLATION.md)
- **Roadmap:** [ROADMAP.md](https://github.com/oksoko-ai/oksoko/blob/main/ROADMAP.md)
