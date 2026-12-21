# Runners and debugging

## Runner commands

```bash
rtk npm test -- --run          # Vitest / Jest
rtk pytest -v --cov            # Python
rtk cargo test                 # Rust
rtk npx playwright test        # E2E (save large snapshots/logs to file per /context-mode)
```

## Browser debugging

Open one row. These are separate installed skills and need the Chrome DevTools MCP tools.

| Symptom | Skill |
|---|---|
| General page debugging, console and network | `chrome-devtools` |
| Accessibility audit, focus, ARIA, tap targets | `a11y-debugging` |
| 401/403, cookies, sessions, consent | `cookie-debugging` |
| Slow Largest Contentful Paint | `debug-optimize-lcp` |
| Memory leak, heap snapshots, OOM | `memory-leak-debugging` |
| DevTools cannot connect to a page | `troubleshooting` |

## Android

| Job | Skill |
|---|---|
| Create, build and run projects with the `android` CLI | `android-cli` |
| Render Compose `@Preview` functions | `compose-preview` |
| Emulators and connected devices | `android-device-hub` |
