# Ara

Ara represents a lightweight companion bridge for messaging-driven interaction.

## Responsibilities

- Receive short messages.
- Forward approved tasks to the main agent.
- Return concise replies.
- Keep the public bridge separate from private runtime state.

## Security note

A companion bridge must not publish tokens, chat history, sessions, or private queue state.
