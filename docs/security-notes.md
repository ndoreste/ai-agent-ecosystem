# Security Notes

## Never commit

- `.env`
- API keys
- Bot tokens
- Passwords
- `auth.json`
- `state.db`
- `sessions/`
- Backups
- Logs with private content

## Public repo approach

- Use placeholders.
- Use `env.example`.
- Redact real IDs when not needed.
- Keep architecture public and runtime state private.

## Recommended checks before push

```bash
git status --short
git diff --check
grep -R "TOKEN\|PASSWORD\|API_KEY\|SECRET" -n . --exclude-dir=.git
```
