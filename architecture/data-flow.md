# Data Flow

## High-level flow

```text
User
  ↓
Telegram / Discord
  ↓
Messaging Gateway
  ↓
Agent Runtime
  ↓
Tools and Integrations
  ↓
Final Response
```

## Example task flow

1. User sends a request in Telegram or Discord.
2. Gateway validates the sender and channel policy.
3. Agent receives the task.
4. Agent chooses tools or skills.
5. Integrations are called only when required.
6. Result is summarized back to the original channel.

## Sensitive data boundaries

Sensitive data must remain outside public repositories:

- Credentials stay in private `.env` files.
- Runtime sessions stay in ignored folders.
- State databases stay private.
- Logs must be redacted before sharing.
- Backups must never be committed.
