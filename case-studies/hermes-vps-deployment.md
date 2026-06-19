# Case Study: Hermes VPS Deployment

> Public portfolio case study. All names, IDs, domains, tokens, chat identifiers, email addresses, workflow data, logs, and infrastructure details are anonymized or replaced with placeholders.

## Problem

Run a personal AI assistant reliably outside a local laptop, keeping messaging interfaces, background jobs, and tool execution available from a VPS-style environment.

## Architecture

A containerized agent runtime receives messages through gateway adapters, loads a default agent profile, executes tools inside an isolated workspace, and persists only approved non-secret configuration. Public documentation uses example Docker Compose files and placeholder environment variables.

## Tools used

- Linux VPS
- Docker / Docker Compose
- Hermes Agent
- Messaging gateway
- Environment-variable based configuration
- GitHub for public documentation

## Difficulties encountered

- Separating production state from portfolio-safe documentation.
- Avoiding accidental exposure of tokens, session files, OAuth state, local databases, and logs.
- Designing restart and verification procedures without depending on local-only assumptions.
- Keeping examples useful while fully anonymized.

## Solution applied

Created a sanitized deployment model with `docker-compose.example.yml`, `env.example`, security notes, and architecture documents. The public repo documents the pattern, not the private deployment. Real domains, chat IDs, tokens, state files, and logs are excluded by `.gitignore` and replaced with placeholders.

## Lessons learned

- Treat `.env`, sessions, databases, and logs as production secrets.
- Public portfolio repos should explain architecture without mirroring private infrastructure.
- A useful deployment case study can show decisions, trade-offs, and verification steps without exposing operational data.
