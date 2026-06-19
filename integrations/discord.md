# Discord Integration

Discord can be used for server/channel-based interaction with the agent.

## Typical configuration

- Bot token in private `.env`.
- Allowed users and channels.
- Mention requirement for public channels.
- Slash commands or message listeners depending on gateway support.

## Security notes

Do not publish bot tokens, guild IDs if private, message logs, or channel exports.
