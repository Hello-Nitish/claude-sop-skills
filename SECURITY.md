# Security

## What was checked before publishing

- **Secrets:** GitHub, OpenAI/Anthropic, AWS, Slack and Google key patterns, JWTs, private key headers, and `.env`, `.pem`, `.key`, `.enc` files. None found.
- **Personal data:** email addresses, phone patterns, usernames, and absolute local paths. Only placeholder values (for example `user@example.com`) remain.
- **Scripts:** `eval`/`exec`, `shell=True`, `os.system`, network calls and obfuscation in every `.py`, `.ps1`, `.sh` and `.js` file. No network or obfuscation patterns found. One test fixture decodes a bundled base64 blob.

## Your responsibility

Skills and their hook scripts run with your agent's permissions. Read them before installing, and keep your own secrets out of any skill folder.

## Reporting a problem

Open a [GitHub issue](../../issues) for anything that should not be in this repo, such as a leaked value or an unsafe script. Do not post the sensitive value itself in the issue.
