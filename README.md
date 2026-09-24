# AI Agent Ecosystem

Portfolio project documenting a practical multi-agent ecosystem for applied AI, automation, messaging, and productivity workflows.

This repository is a **sanitized public portfolio version**. It does not contain real credentials, private databases, user sessions, production logs, or private backups.

## Goal

Show how a personal AI agent ecosystem can be designed around:

- Autonomous assistant orchestration.
- Telegram and Discord interfaces.
- Agent roles and responsibilities.
- API-based model providers.
- Gmail and productivity integrations.
- Docker-first deployment patterns.
- Security boundaries for secrets, sessions, and private data.

## Agent map

The ecosystem is documented around four conceptual agents:

- **Hermes** — main orchestration agent and tool runner.
- **Lyra** — planning, writing, and knowledge-assistance role.
- **Cygnus** — infrastructure, automation, and operations role.
- **Ara** — companion-style messaging bridge role.

These names are used for documentation and architecture design. This repository does not publish private runtime state or production implementation secrets.

## Repository structure

```text
ai-agent-ecosystem/
├── README.md
├── architecture/
│   ├── ecosystem-overview.md
│   ├── agents-map.md
│   └── data-flow.md
├── agents/
│   ├── hermes.md
│   ├── lyra.md
│   ├── cygnus.md
│   └── ara.md
├── docker/
│   ├── docker-compose.example.yml
│   └── env.example
├── integrations/
│   ├── telegram.md
│   ├── discord.md
│   ├── openrouter.md
│   └── gmail.md
└── docs/
    ├── security-notes.md
    ├── lessons-learned.md
    └── roadmap.md
```

## What this project demonstrates

- AI agent architecture design.
- Safe public documentation of private automation systems.
- Docker Compose service modeling.
- Messaging gateway concepts.
- API integration planning.
- Separation of public examples from private production state.
- Security-first thinking around `.env`, tokens, sessions, logs, and backups.

## Security model

This public repository intentionally excludes:

- Real `.env` files.
- API keys.
- Bot tokens.
- OAuth credentials.
- `auth.json`.
- `state.db`.
- `sessions/` folders.
- Private backups.
- Production logs.
- Personal message history.

Use `docker/env.example` as the only public environment template.

## Example deployment concept

`docker/docker-compose.example.yml` is an illustrative example only. Its images are placeholders that do not exist, so it is not meant to be run as-is.

## Status

Portfolio documentation project. Not a production-ready distribution.

## License

MIT recommended.


## Real-world use cases

- Mobile-first AI assistant access through Telegram and Discord gateways.
- VPS-hosted agent runtime for long-running automation and tool execution.
- Multi-agent role separation for planning, infrastructure, documentation, and companion-style interactions.
- Safe integration patterns for model providers, Gmail-style notifications, and messaging platforms.
- Public portfolio documentation that explains production lessons without exposing private infrastructure.

See `case-studies/` for anonymized production-inspired case studies and `examples/` for sanitized usage examples.
