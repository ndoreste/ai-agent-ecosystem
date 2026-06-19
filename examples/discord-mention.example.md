# Example: Discord Mention Routing

Anonymized example of a Discord channel request.

## Input

```text
@hermes summarize the deployment checklist for the example automation service.
```

## Expected routing

1. Discord gateway validates that the message mentions the bot.
2. The channel/user allowlist is checked.
3. The message is routed to the agent.
4. The agent answers in the channel or thread according to configuration.

## Sanitization

- Real guild IDs, channel IDs, and user IDs are replaced with placeholders.
- No private messages or real logs are included.
