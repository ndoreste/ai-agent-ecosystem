# Agents Map

## Hermes

Primary orchestrator.

Responsibilities:

- Receive user tasks.
- Select tools.
- Run commands when approved.
- Coordinate integrations.
- Return final user-facing results.

## Lyra

Planning and writing assistant role.

Responsibilities:

- Draft content.
- Improve documentation.
- Prepare structured plans.
- Help with profile, CV, and portfolio writing.

## Cygnus

Infrastructure and operations role.

Responsibilities:

- Docker planning.
- VPS operations.
- Deployment checklists.
- Monitoring and troubleshooting workflows.

## Ara

Messaging companion bridge role.

Responsibilities:

- Receive lightweight Telegram-style messages.
- Forward approved tasks to the agent runtime.
- Return concise responses.

## Design principle

Each agent role has a clear responsibility boundary to avoid mixing personal messaging, infrastructure actions, and content generation.
