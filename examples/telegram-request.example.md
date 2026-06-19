# Example: Telegram Agent Request

Anonymized example of a user asking the agent to run a safe operational check.

## Input

```text
@agent check whether the example service is reachable and summarize the result.
```

## Expected routing

1. Telegram gateway receives the message.
2. Gateway routes it to the main agent session.
3. Agent runs a read-only health check.
4. Agent returns a concise result to the same chat.

## Sanitization

- Real chat IDs are replaced with `TELEGRAM_CHAT_ID_PLACEHOLDER`.
- Real domains are replaced with `service.example.com`.
- No tokens, sessions, or logs are included.
