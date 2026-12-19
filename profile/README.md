<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/oksoko-ai/.github/main/profile/oksoko-lockup-dark-bg.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/oksoko-ai/.github/main/profile/oksoko-lockup-transparent.svg">
    <img alt="Oksoko" src="https://raw.githubusercontent.com/oksoko-ai/.github/main/profile/oksoko-lockup-transparent.svg" width="220">
  </picture>

  <p><strong>Many minds. One will.</strong></p>
  <p><em>Your AI subscriptions. Your team. Your rules.</em></p>
</div>

[![Latest Oksoko release](https://img.shields.io/github/v/release/oksoko-ai/oksoko?label=Latest%20release&color=16765d)](https://github.com/oksoko-ai/oksoko/releases/latest) · [Release notes](https://github.com/oksoko-ai/oksoko/releases/latest) · [Changelog](https://github.com/oksoko-ai/oksoko/blob/main/CHANGELOG.md)

**Oksoko** is a self-hosted platform for coordinating AI agents across providers. Its core runs on Python 3.11+ with no third-party runtime dependencies.

Ask Claude Code to plan a change, let Codex implement it in an isolated Git worktree, then ask another agent to review the diff. You choose which providers can work on each project and when to apply the changes.

### What you can do

- **Coordinate a team.** Define dependencies between TEAM subtasks. Independent branches can run in parallel. Compare proposals in a Council or Tournament, or hand work to another agent using a saved checkpoint.
- **Manage agent profiles.** Verify named Claude, Codex and Antigravity accounts, choose a profile for a task and remove its Oksoko registration.
- **Manage quotas.** Set reserves and usage limits for your accounts. Check whether a Claude subscription accepts a request, inspect routing decisions, and see which profile, model and effort each subtask used.
- **Review changes before applying them.** Preview diffs and approve specific excluded files. Oksoko checks the approved content before applying the delivery.
- **Keep control of your projects.** Archive a registration with `oksoko forget` while keeping the project files on disk.

Use the CLI, Web Panel, Telegram or local MCP and ACP interfaces. Connect Claude Code, OpenAI Codex, Google Antigravity, OpenCode (including tested releases on Apple Silicon) or a local OpenAI-compatible model such as Ollama. [Adapter capabilities](https://github.com/oksoko-ai/oksoko/blob/main/docs/ADAPTERS.md)

### Get started

- [Oksoko repository](https://github.com/oksoko-ai/oksoko) · [Türkçe](https://github.com/oksoko-ai/oksoko/blob/main/docs/tr/README.md)
- [Install on Linux, macOS or Windows](https://github.com/oksoko-ai/oksoko/blob/main/docs/INSTALLATION.md) · [AI-assisted setup in English and Turkish](https://github.com/oksoko-ai/oksoko/blob/main/AI_INSTALL.md)
- [Roadmap](https://github.com/oksoko-ai/oksoko/blob/main/ROADMAP.md) · [Known limitations](https://github.com/oksoko-ai/oksoko/blob/main/KNOWN_LIMITATIONS.md)
