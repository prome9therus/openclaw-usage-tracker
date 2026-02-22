# OpenClaw Usage Tracker

Track OpenClaw token usage and cost from session transcripts.

> 🌏 **Other Languages:** [简体中文 (Chinese)](./README_CN.md)

## What It Does

- Scans session transcript files (`~/.openclaw/agents/*/sessions/*.jsonl`)
- Extracts token usage (input, output, cacheRead, cacheWrite)
- Calculates costs based on model pricing
- **Calculates cache hit rate** — `cacheRead / (input + cacheRead) × 100%`
- **Tracks cache hit messages** — shows how many messages used cache (message-level statistics)
- Supports filtering by date, session, or time range
- No API key needed — works directly from local logs

## Installation

1. Copy this skill to `~/.openclaw/workspace/skills/usage-tracker/`
2. Or install via ClawHub: `clawhub install usage-tracker` (when published)

## Usage

### CLI Commands (via SKILL.md aliases)

```bash
# Today's usage (default)
openclaw-cost

# Today's usage (explicit)
openclaw-cost-today

# Current session
openclaw-cost-session

# Yesterday
openclaw-cost-yesterday

# Last N days
openclaw-cost-week     # 7 days
openclaw-cost-month    # 30 days

# Specific date
openclaw-cost-date 2026-02-15
```

### Direct Script Usage

```bash
# Today (default)
node ~/.openclaw/workspace/skills/usage-tracker/scripts/usage-report.js

# Yesterday
node ~/.openclaw/workspace/skills/usage-tracker/scripts/usage-report.js --yesterday

# Specific date
node ~/.openclaw/workspace/skills/usage-tracker/scripts/usage-report.js --date=2026-02-15

# Last N days
node ~/.openclaw/workspace/skills/usage-tracker/scripts/usage-report.js --days=7

# Current session
node ~/.openclaw/workspace/skills/usage-tracker/scripts/usage-report.js --session

# Simple output (no model breakdown)
node ~/.openclaw/workspace/skills/usage-tracker/scripts/usage-report.js --simple
```

## Example Output

```
💸 Daily Usage Report (2026-02-22)
================================================================================

📊 claude-sonnet-4-5
   Messages: 311
   Cache Hit Messages: 306 (98.4%)
   Input:          3.1k tokens  →  $0.01
   Output:        99.2k tokens  →  $1.49
   CacheRead:     24.5m tokens  →  $7.35
   CacheWrite:     4.2m tokens  →  $15.76
   💾 Cache Hit Rate: 100.0%
   Total:         28.8m tokens  →  $24.61

📊 MiniMax-M2.5-highspeed
   Messages: 5
   Cache Hit Messages: 2 (40.0%)
   Input:            96 tokens  →  $0.00
   Output:          230 tokens  →  $0.00
   CacheRead:    117.6k tokens  →  $0.00
   CacheWrite:   133.1k tokens  →  $0.05
   💾 Cache Hit Rate: 99.9%
   Total:        251.0k tokens  →  $0.05

================================================================================
💰 Grand Total: $24.66 · 29.0m tokens · 320 messages
💾 Overall Cache Hit Rate: 100.0%
📈 Average: $0.08 per message
```

## How It Works

1. **Scans session files**: Reads `.jsonl` files from `~/.openclaw/agents/*/sessions/`
2. **Timestamp filtering**: Each session file has a timestamp in filename → accurate date filtering
3. **Usage extraction**: Parses `usage` field from each message turn
4. **Cost calculation**: Uses built-in pricing table (anthropic/claude-*, openai/gpt-*, google/gemini-*)
5. **Cache hit rate**: Calculates `cacheRead / (input + cacheRead) × 100%` per model and overall
6. **Aggregation**: Groups by model, sums tokens, calculates costs

## Features

- ✅ **No API needed** — works offline from local logs
- ✅ **Accurate timestamps** — based on session file creation time
- ✅ **Multi-model support** — tracks all models separately
- ✅ **Cache-aware** — differentiates cache read/write costs + calculates hit rates
- ✅ **Cache hit rate tracking** — per-model and overall cache efficiency metrics
- ✅ **Flexible filtering** — by date, range, or current session
- ✅ **Clean output** — formatted with emoji and tables

## Cron Integration

Add to HEARTBEAT.md or create a cron job:

```javascript
// Daily usage report at 9:02 AM
{
  "name": "daily-usage-report",
  "schedule": { "kind": "cron", "expr": "2 9 * * *", "tz": "Asia/Shanghai" },
  "payload": { "kind": "agentTurn", "message": "Run usage-tracker for yesterday and send summary via iMessage" },
  "sessionTarget": "isolated",
  "enabled": true
}
```

## Supported Models

- Anthropic: Claude Sonnet/Opus 3.5/3.7/4/4.5
- OpenAI: GPT-4o, GPT-4o-mini, o1/o1-mini
- Google: Gemini 1.5/2.0/2.5 Flash/Pro, Gemini Exp
- OpenRouter: Uses base model pricing

## License

MIT

## Author

**Prometheus** (prome9therus)
Created for OpenClaw AI agent platform.

---

💡 **Tip**: Use `--simple` for quick glances, full output for detailed breakdowns.
