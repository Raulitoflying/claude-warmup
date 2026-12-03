# Claude Warm-up

Tiny manual and scheduled warm-up for Claude Code usage windows.

The goal is to send one minimal Claude Code request before or during work so the 5-hour usage window is already active when you need it.

## Important

This uses your Claude Code subscription login token, not an Anthropic API key, when `CLAUDE_CODE_OAUTH_TOKEN` is set. Using an API key would use API billing instead and may not affect the Claude Code subscription window.

## Schedule

The workflow runs every day (including weekends) at:

- 8:30 AM Vancouver → anchors a window until ~1:30 PM
- 1:30 PM Vancouver → anchors a window until ~6:30 PM
- 6:30 PM Vancouver → anchors a window until ~11:30 PM

GitHub Actions uses UTC. B.C. now keeps Pacific Time year-round at UTC-7 (no November fall-back), so these crons stay fixed:

```yaml
- cron: "30 15 * * *" # 8:30 AM PCT
- cron: "30 20 * * *" # 1:30 PM PCT
- cron: "30 1 * * *" # 6:30 PM PCT
```

Each successful run starts (or restarts) your ~5-hour Claude Code session for the same subscription account as `CLAUDE_CODE_OAUTH_TOKEN`. It does not keep Current session permanently “on” in Settings — after ~5 hours the UI goes back to “Starts when a message is sent” until the next counted message.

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
