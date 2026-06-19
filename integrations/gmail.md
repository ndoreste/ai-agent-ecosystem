# Gmail Integration

Gmail integration can support email search, summaries, and alert workflows.

## Configuration

Use app passwords or OAuth depending on the toolchain.

```env
GMAIL_ACCOUNT=replace_with_email_address
GMAIL_APP_PASSWORD=YOUR_GMAIL_APP_PASSWORD_OPTIONAL
```

## Security notes

Never commit app passwords, OAuth tokens, cached mailbox content, or private email summaries.
