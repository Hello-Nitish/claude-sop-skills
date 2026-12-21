# Security

## What was checked before publishing

- **Secrets:** GitHub, OpenAI/Anthropic, AWS, Slack and Google key patterns, JWTs, private key headers, and `.env`, `.pem`, `.key`, `.enc` files. None found.
- **Personal data:** email addresses, phone patterns, usernames, and absolute local paths. Only placeholder values (for example `user@example.com`) remain.
- **Scripts:** `eval`/`exec`, `shell=True`, `os.system`, network calls and obfuscation in every `.py`, `.ps1`, `.sh` and `.js` file. Outside the security scanner (see below), no network or obfuscation patterns were found. One test fixture decodes a bundled base64 blob.

## Notes on the security skill

- `security/modules/agent-skill-antivirus` is a scanner. Its source contains detection patterns for secrets, exfiltration and dangerous commands, so a naive grep of this repo for words like `sk-ant-` will match those patterns. They are rules, not leaked values.
- That scanner can download a skill from a URL or GitHub when you ask it to scan one. It does not fetch anything on its own.

- The `designer` skill's `hallmark` and `design-impeccable` modules ship Node scripts that capture screenshots, call an image-generation API when you configure one, or run a local preview server. Read `scripts/` in those modules before running them.

- The `ppt`, `hyperframes` and `ffmpeg-skill` scripts call outside services only with API keys you set yourself (image and speech generation, stock media search, HeyGen). They read keys from environment variables. `.env.example` files contain placeholders only. `ffmpeg-skill` runs the local FFmpeg binary, and `manim-skill`'s subtitle linter runs Python from the file you point it at.
- `ppt/modules/infographic/install.sh` mentions a `curl ... | bash` install line in a comment. Do not run it unread.

## Your responsibility

Skills and their hook scripts run with your agent's permissions. Read them before installing, and keep your own secrets out of any skill folder.

## Reporting a problem

Open a [GitHub issue](../../issues) for anything that should not be in this repo, such as a leaked value or an unsafe script. Do not post the sensitive value itself in the issue.
