# Claude Warm-up

Tiny dispatched warm-up for Claude Code usage windows.

The goal is to send one minimal Claude Code request before or during work so the 5-hour usage window is already active when you need it.

## Important

This uses your Claude Code subscription login token, not an Anthropic API key, when `CLAUDE_CODE_OAUTH_TOKEN` is set. Using an API key would use API billing instead and may not affect the Claude Code subscription window.

## Schedule

GitHub Actions has no cron. A late scheduled run still counts as a message, and once the previous window has closed it opens a new 5-hour window at the wrong time. The on-time run then lands inside that window and cannot move the reset.

A Cursor Automation dispatches this workflow every day (including weekends) at:

- 8:30 AM Vancouver → anchors a window until ~1:30 PM
- 1:30 PM Vancouver → anchors a window until ~6:30 PM
- 6:30 PM Vancouver → anchors a window until ~11:30 PM

Times are Pacific, UTC-7 year-round. A run anchors the window only when it is the first counted message after the previous window has closed. A run while a window is already open only spends a little usage; the reset time stays where that first message put it. After about 5 hours, Settings goes back to “Starts when a message is sent” until the next counted message.

You can also run it manually from GitHub Actions with `Run workflow`.

## Prepare the secret

From your local machine:

```bash
cd /Users/rauloptix/OptixHelp/claude-warmup
./scripts/print-auth-secret.sh
claude setup-token
```

Copy the token into your private GitHub repo as:

```text
CLAUDE_CODE_OAUTH_TOKEN
```

Keep this secret private. It contains your Claude Code subscription login token.

## Local test

```bash
CLAUDE_CODE_OAUTH_TOKEN="token-from-claude-setup-token" ./scripts/warmup.sh
```

Expected output is just:

```text
OK
```
